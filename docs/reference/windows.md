# Technical reference — Active Directory and Windows telemetry

[Home](../../README.md) · [Active Directory walkthrough](../02-active-directory.md) · [Network walkthrough](../01-network-infrastructure.md) · [Network reference](network.md)

This optional appendix consolidates the lab's configuration recipes and dated acceptance reports. The walkthrough is the normal reading path. Use this reference to reproduce settings or inspect evidence; commands are not a script to rerun blindly. Reported validation is based on the original operator-provided outputs, not a fresh execution.

## Reference index

- [Active Directory Architecture](#ref-identity-design)
- [DC01 — Active Directory Domain Services](#ref-domain-controller)
- [Windows Group Policy and Security Telemetry](#ref-policies)
- [Active Directory Acceptance Report](#ref-ad-tests)
- [Windows Security Telemetry Acceptance Report](#ref-telemetry-tests)

---

<a name="ref-identity-design"></a>
## Active Directory Architecture

**Baseline:** 29 November 2026. Single forest, single domain, single writable DC. Identity is deployed; centralized monitoring is not.

| Component | Configuration |
|---|---|
| Forest / domain | corp.example.test |
| NetBIOS | CORP |
| Forest and domain functional levels | Windows Server 2025 |
| DC / GC / all five FSMO roles | DC01.corp.example.test (10.10.10.10) |
| Site / subnet | HQ-SITE / 10.10.10.0/24 |
| DNS | AD-integrated forward zones, secure dynamic updates; FW01 external forwarder |
| PDC time source | FW01 10.10.10.1 |
| Domain workstation | WS01.corp.example.test (10.10.10.100) |

```mermaid
flowchart LR
    W["WS01 — 10.10.10.100"] -->|"DNS / Kerberos / LDAP / SMB / NTP"| D["DC01 — 10.10.10.10"]
    D -->|"External DNS / NTP"| F["FW01 — 10.10.10.1"]
    F --> U["Upstream DNS / time"]
    D -.->|"Future event collection"| S["SOC01 — planned"]
    W -.->|"Future event collection"| S
```

WS01 and DC01 share USERS/VMnet2; their direct traffic bypasses routed firewall filtering. No inter-zone AD exception was added. Windows Firewall remains enabled. No secondary public DNS on domain clients.

<a name="ref-identity-design-organizational-model"></a>
### Organizational model

```text
corp.example.test
├── Domain Controllers (native; DC01)
└── Corporate
    ├── Users
    │   ├── IT
    │   ├── Finance
    │   ├── HR
    │   └── Security
    ├── Workstations (WS01)
    ├── Servers
    ├── Groups
    ├── Service Accounts
    ├── Privileged Accounts
    └── Disabled Accounts
```

All twelve custom OUs are protected against accidental deletion. An OU is an organizational and policy scope, not a privilege or disablement mechanism.

| Department | Standard accounts | Global security group |
|---|---|---|
| IT | a.miller, s.wilson | GG-IT |
| Finance | e.davis, j.brown | GG-Finance |
| HR | o.taylor, l.martin | GG-HR |
| Security | e.clark, s.white | GG-Security |

The ninth account, `adm.a.miller`, is separate from the employee identity, placed in Privileged Accounts and marked AccountNotDelegated. It is the only member of GG-WS-Admins. The only recursive Domain Admins member observed is Administrator.

<a name="ref-identity-design-authorization-model"></a>
### Authorization model

Accounts → Global groups → Domain Local groups → Permissions (AGDLP).

- GG-Finance → DL-Finance-RW; GG-HR → DL-HR-RW. Both domain local groups exist; business resource ACLs are not yet implemented.
- Emma Davis's WS01 token contains GG-Finance and DL-Finance-RW, validating nested membership, not actual file permissions.
- GG-WS-Admins is added to the built-in local Administrators group via a workstation-scoped GPP. Domain Admins and existing local accounts are preserved. The dedicated admin's elevated token is verified; Emma's normal token is non-administrative.
- DC01 stays in the native Domain Controllers OU, outside the local-admin GPO. No separate privileged tier or comprehensive AD permission review is claimed.

<a name="ref-identity-design-decisions-and-limitations"></a>
### Decisions and limitations

| Decision | Rationale / limitation |
|---|---|
| Single DC on USERS | Simplicity; no replication partner, redundancy or tested disaster recovery. |
| AD DNS and domain time | Reliable service discovery and Kerberos; no custom reverse zone deployed. |
| Role-specific audit GPOs, shared PowerShell GPO | Separate DC identity telemetry from workstation telemetry while avoiding duplicated common settings. |
| Targeted SACL | Limit audit volume: only member and description writes on GG-WS-Admins explicitly configured; description test passed. |
| Local event log retention | Circular logs keep collection running; older events may be overwritten before SIEM deployment. |

See [Windows policies](#ref-policies) and [telemetry acceptance](#ref-telemetry-tests) for evidence, scope and future detection inputs.

---

<a name="ref-domain-controller"></a>
## DC01 — Active Directory Domain Services

**Baseline:** 29 November 2026. Windows Server 2025 Standard Evaluation (Desktop Experience), build 26100. UEFI Secure Boot and virtual TPM verified; VMware Tools running. Single NIC on VMnet2. Use official installation media and a locally retained, strong DSRM password.

<a name="ref-domain-controller-1-network-and-pre-promotion-baseline"></a>
### 1. Network and pre-promotion baseline

Hostname DC01; Ethernet0, static 10.10.10.10/24, gateway 10.10.10.1; initially DNS 10.10.10.1. Set the hostname and restart if needed, configure addressing from the console, verify DNS and HTTPS, install updates and retain Defender/Firewall. No second NAT NIC.

```powershell
# For a fresh guest; identify the NIC and ensure the IP is unused.
New-NetIPAddress -InterfaceAlias "Ethernet0" -IPAddress 10.10.10.10 -PrefixLength 24 -DefaultGateway 10.10.10.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 10.10.10.1
Set-TimeZone -Id "Romance Standard Time"
Set-Service W32Time -StartupType Automatic
Start-Service W32Time
w32tm /config /manualpeerlist:"10.10.10.1,0x8" /syncfromflags:manual /update
Restart-Service W32Time
w32tm /resync /rediscover
```

Do not repeat New-NetIPAddress on an already configured interface. Verify Secure Boot and TPM using selected properties only (never export OwnerAuth). Before promotion, preserve a recovery point; creation of the proposed pre-AD snapshot was not confirmed.

<a name="ref-domain-controller-2-promote-the-first-dc"></a>
### 2. Promote the first DC

Elevated Windows PowerShell, on a fresh non-domain server:

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
$DSRM = Read-Host "DSRM password" -AsSecureString
$Params = @{
    DomainName = "corp.example.test"
    DomainNetbiosName = "CORP"
    ForestMode = "Win2025"
    DomainMode = "Win2025"
    InstallDns = $true
    CreateDnsDelegation = $false
    SafeModeAdministratorPassword = $DSRM
}
Test-ADDSForestInstallation @Params
# Proceed only after successful prerequisites.
Install-ADDSForest @Params -ErrorAction Stop
```

A parent DNS delegation warning is expected in this private, isolated namespace. After restart verify the forest, domain, DC and services:

```powershell
Get-ADForest
Get-ADDomain
Get-ADDomainController -Identity DC01
Get-Service ADWS,DFSR,DNS,KDC,Netlogon,NTDS,W32Time
Get-SmbShare -Name SYSVOL,NETLOGON
```

<a name="ref-domain-controller-3-dns-and-authoritative-time"></a>
### 3. DNS and authoritative time

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 10.10.10.10
Set-DnsServerForwarder -IPAddress 10.10.10.1 -UseRootHint $false
Get-DnsServerZone
Get-DnsServerForwarder
Resolve-DnsName dc01.corp.example.test -Type A
Resolve-DnsName _ldap._tcp.dc._msdcs.corp.example.test -Type SRV
Resolve-DnsName _kerberos._tcp.corp.example.test -Type SRV
Resolve-DnsName microsoft.com -Type A
w32tm /config /manualpeerlist:"10.10.10.1,0x8" /syncfromflags:manual /reliable:yes /update
Restart-Service W32Time
w32tm /resync /rediscover
w32tm /query /status
```

Both AD zones are primary, AD-integrated with secure dynamic updates. DC01 is the PDC emulator and was observed at stratum 3. IPv6 loopback DNS was also observed on DC01; do not disable IPv6 solely to simplify the lab.

<a name="ref-domain-controller-4-site-and-identity-objects"></a>
### 4. Site and identity objects

```powershell
Get-ADReplicationSite -Identity "Default-First-Site-Name" |
    Rename-ADObject -NewName "HQ-SITE"
New-ADReplicationSubnet -Name "10.10.10.0/24" -Site "HQ-SITE" `
    -Location "Headquarters - USERS Network" `
    -Description "Corporate workstations and domain services"
nltest /dsregdns
nltest /dsgetsite
Resolve-DnsName _ldap._tcp.HQ-SITE._sites.dc._msdcs.corp.example.test -Type SRV
```

Create the OU and group layout in [identity architecture](#ref-identity-design). The following is a fresh-build recipe; do not run it over existing objects.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $DN = (Get-ADDomain).DistinguishedName
    New-ADOrganizationalUnit -Name Corporate -Path $DN -ProtectedFromAccidentalDeletion $true
    $Corporate = "OU=Corporate,$DN"
    foreach ($OU in @('Users','Workstations','Servers','Groups','Service Accounts','Privileged Accounts','Disabled Accounts')) {
        New-ADOrganizationalUnit -Name $OU -Path $Corporate -ProtectedFromAccidentalDeletion $true
    }
    foreach ($Dept in @('IT','Finance','HR','Security')) {
        New-ADOrganizationalUnit -Name $Dept -Path "OU=Users,$Corporate" -ProtectedFromAccidentalDeletion $true
        New-ADGroup -Name "GG-$Dept" -GroupScope Global -GroupCategory Security -Path "OU=Groups,$Corporate"
    }
    New-ADGroup -Name GG-WS-Admins -GroupScope Global -GroupCategory Security -Path "OU=Groups,$Corporate" -Description "Dedicated workstation administrators"
    foreach ($Dept in @('Finance','HR')) {
        New-ADGroup -Name "DL-$Dept-RW" -GroupScope DomainLocal -GroupCategory Security -Path "OU=Groups,$Corporate"
        Add-ADGroupMember -Identity "DL-$Dept-RW" -Members "GG-$Dept"
    }
}
```

Create standard accounts from the architecture table under their department OU. Use prompted secure strings; use distinct compliant passwords, never literals in source. Example for one standard account:

```powershell
$DN = (Get-ADDomain).DistinguishedName
$Password = Read-Host "Password for a.miller" -AsSecureString
New-ADUser -Name "Adam Miller" -GivenName Adam -Surname Miller -SamAccountName a.miller `
    -UserPrincipalName a.miller@corp.example.test -Department IT -Company CORP `
    -Path "OU=IT,OU=Users,OU=Corporate,$DN" -AccountPassword $Password `
    -Enabled $true -ErrorAction Stop
Add-ADGroupMember GG-IT -Members a.miller -ErrorAction Stop
Remove-Variable Password
```

For adm.a.miller, use Privileged Accounts OU, a separate password and AccountNotDelegated True. Add only to GG-WS-Admins (not Domain Admins). Verify each account's Enabled, PasswordLastSet, PasswordNotRequired, group membership and administrative scope. The original password complexity failures left disabled objects; after confirming those objects were the intended accounts, reset their passwords and enable them instead of recreating them. All nine accounts were subsequently verified enabled with PasswordNotRequired False.

<a name="ref-domain-controller-5-finish"></a>
### 5. Finish

Join [WS01](network.md#ref-workstation), configure [GPOs and telemetry](#ref-policies), and run the [AD acceptance checks](#ref-ad-tests). DC01 passed connectivity, advertising, SYSVOL and NetLogons checks; DFSREvent still reports historical warnings. No multi-DC replication or restore has been tested. Keep credentials, DSRM secrets and system-state backup outside Git.

---

<a name="ref-policies"></a>
## Windows Group Policy and Security Telemetry

**Baseline:** 29 November 2026. Configure policies on DC01 with the GroupPolicy module and validate effective state on each endpoint. Native Windows logging only; Sysmon/Wazuh not yet installed.

<a name="ref-policies-1-scope-and-policy-inventory"></a>
### 1. Scope and policy inventory

| GPO | Link scope | Purpose |
|---|---|---|
| Default Domain Policy | Domain root | Domain password and lockout policy |
| Default Domain Controllers Policy | Domain Controllers | Native DC policy |
| GPO-WS-Local-Admins | Corporate/Workstations | Add delegated admin group |
| GPO-WS-Advanced-Audit | Corporate/Workstations | Endpoint security audit |
| GPO-DC-Advanced-Audit | Domain Controllers | Identity and DC audit |
| GPO-WIN-PowerShell-Logging | Both OUs | Common PowerShell telemetry |

All four custom GPO links are enabled, not enforced. The applied computer GPO lists on each machine confirm the intended scope. Use New-GPO and New-GPLink on a fresh build, not to recreate existing objects.

<a name="ref-policies-2-delegated-administration"></a>
### 2. Delegated administration

GPMC → edit GPO-WS-Local-Admins → Computer Configuration → Preferences → Control Panel Settings → Local Users and Groups → New Local Group.

- Action: Update. Select **Administrators (built-in)** from the actual drop-down (not typed as a literal); target SID S-1-5-32-544.
- Add CORP\GG-WS-Admins using the object picker and Check Names. Preserve both delete-all checkboxes unchecked.
- No item-level targeting is required. Link only to Workstations.
- Apply `gpupdate /target:computer /force`, check `gpresult /r /scope computer`, then `Get-LocalGroupMember -SID S-1-5-32-544`.
- Sign out and obtain a fresh token. Check `whoami` and WindowsPrincipal.IsInRole(Administrator) for the elevated dedicated admin and standard user. Never grant the ordinary user admin privileges to make a test pass.

The observed failure and correction are documented in [GPP incident analysis](#ref-ad-tests-investigation-gpp-target-sid).

<a name="ref-policies-3-domain-account-policy"></a>
### 3. Domain account policy

Edit Default Domain Policy → Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies.

| Setting | Effective value |
|---|---|
| Minimum password length | 14 (previously 7) |
| Complexity / history | Enabled / 24 |
| Minimum / maximum password age | 1 / 42 days |
| Lockout threshold | 10 (previously disabled) |
| Lockout duration / observation window | 15 / 15 minutes |
| Reversible encryption | Disabled |

These are lab policy choices, not a claim of compliance with a particular standard. Existing passwords are not retroactively made longer. Verify with `Get-ADDefaultDomainPasswordPolicy`. Actual ten-failure lockout and administrator unlock were tested; automatic expiry was not.

<a name="ref-policies-4-advanced-audit-policy"></a>
### 4. Advanced audit policy

Create separate WS and DC GPOs. In both, enable Security Options → Audit: Force audit policy subcategory settings (Windows Vista or later) to override audit policy category settings.

Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration → Audit Policies:

| Category | Subcategory | WS01 | DC01 |
|---|---|---|---|
| System | Security System Extension | S | S |
| System | System Integrity | S/F | S/F |
| Logon/Logoff | Logon | S/F | S/F |
| Logon/Logoff | Logoff | S | S |
| Logon/Logoff | Account Lockout | F | F |
| Logon/Logoff | Special Logon | S | S |
| Detailed Tracking | Process Creation | S | S |
| Policy Change | Audit Policy Change | S/F | S/F |
| Policy Change | Authentication Policy Change | — | S |
| Account Management | Computer Account Management | — | S |
| Account Management | Security Group Management | S/F | S/F |
| Account Management | User Account Management | S/F | S/F |
| DS Access | Directory Service Access | — | S/F |
| DS Access | Directory Service Changes | — | S |
| Account Logon | Credential Validation | S/F | S/F |
| Account Logon | Kerberos Authentication Service | — | S/F |
| Account Logon | Kerberos Service Ticket Operations | — | S/F |

S = Success, F = Failure, — = not configured in this GPO. Effective auditpol output showed exactly 11 WS and 17 DC subcategories enabled. Other subcategories were No Auditing at validation. This is a selected telemetry baseline, not a full vendor security baseline.

In both GPOs enable Administrative Templates → System → Audit Process Creation → Include command line in process creation events. Verify:

```powershell
gpupdate /target:computer /force
gpresult /r /scope computer
auditpol /get /category:*
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\Audit" -Name ProcessCreationIncludeCmdLine_Enabled
```

Both registry checks returned 1; event 4688 includes command line on each machine.

<a name="ref-policies-5-shared-windows-powershell-logging"></a>
### 5. Shared Windows PowerShell logging

On DC01 (fresh build):

```powershell
$Name = "GPO-WIN-PowerShell-Logging"
$DN = (Get-ADDomain).DistinguishedName
New-GPO -Name $Name -Comment "PowerShell telemetry for SOC monitoring"
New-GPLink -Name $Name -Target "OU=Workstations,OU=Corporate,$DN"
New-GPLink -Name $Name -Target "OU=Domain Controllers,$DN"
$Base = "HKLM\SOFTWARE\Policies\Microsoft\Windows\PowerShell"
Set-GPRegistryValue -Name $Name -Key "$Base\ScriptBlockLogging" -ValueName EnableScriptBlockLogging -Type DWord -Value 1
Set-GPRegistryValue -Name $Name -Key "$Base\ScriptBlockLogging" -ValueName EnableScriptBlockInvocationLogging -Type DWord -Value 0
Set-GPRegistryValue -Name $Name -Key "$Base\ModuleLogging" -ValueName EnableModuleLogging -Type DWord -Value 1
Set-GPRegistryValue -Name $Name -Key "$Base\ModuleLogging\ModuleNames" -ValueName "*" -Type String -Value "*"
```

Refresh computer policy and start a fresh Windows PowerShell 5.1 session. Module logging (4103) records invocation and parameter binding; script block logging (4104) records processed script content. Invocation logging is disabled to reduce noise. All modules are enabled as a lab choice; measure volume when collecting centrally. These settings target Windows PowerShell, not necessarily PowerShell 7. Never put secrets in command lines or scripts.

<a name="ref-policies-6-local-event-retention"></a>
### 6. Local event retention

| Channel | WS01 MiB | DC01 MiB |
|---|---:|---:|
| Security | 256 | 512 |
| System | 64 | 64 |
| Application | 64 | 64 |
| Microsoft-Windows-PowerShell/Operational | 128 | 128 |

All eight channels enabled, Circular. Local configuration (not enforced by GPO):

```powershell
$SecuritySize = if ($env:COMPUTERNAME -eq "DC01") { 512MB } else { 256MB }
$Logs = @{Security=$SecuritySize;System=64MB;Application=64MB;"Microsoft-Windows-PowerShell/Operational"=128MB}
foreach ($Log in $Logs.Keys) {
    $Size = [Math]::Max((Get-WinEvent -ListLog $Log).MaximumSizeInBytes,$Logs[$Log])
    wevtutil sl $Log "/ms:$Size" /rt:false /ab:false
    if ($LASTEXITCODE -ne 0) { throw "Failed to configure $Log" }
}
Get-WinEvent -ListLog @($Logs.Keys) | Select-Object LogName,IsEnabled,LogMode,MaximumSizeInBytes,RecordCount
```

Circular overwrite avoids unbounded archive growth; it is not guaranteed retention for a fixed period. Central storage, access control and retention are future work.

<a name="ref-policies-7-targeted-directory-auditing"></a>
### 7. Targeted directory auditing

Audit Directory Service Changes is enabled on DC01. Add explicit Success/WriteProperty audit ACEs for Everyone (S-1-1-0) on only the member and description attributes of GG-WS-Admins. This SACL does not grant access. Use elevated Windows PowerShell; preserve other ACEs. Fresh-build recipe with fail-fast behavior and duplicate check:

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $Group = Get-ADGroup GG-WS-Admins
    $SchemaDN = (Get-ADRootDSE).schemaNamingContext
    $Entry = [ADSI]"LDAP://DC01.corp.example.test/$($Group.DistinguishedName)"
    try {
        $Entry.PSBase.Options.SecurityMasks = [System.DirectoryServices.SecurityMasks]::Sacl
        $Entry.PSBase.RefreshCache()
        $ACL = $Entry.PSBase.ObjectSecurity
        $Everyone = [System.Security.Principal.SecurityIdentifier]::new("S-1-1-0")
        foreach ($Attribute in @("member","description")) {
            $Schema = Get-ADObject -SearchBase $SchemaDN -LDAPFilter "(lDAPDisplayName=$Attribute)" -Properties schemaIDGUID
            $Guid = [Guid]::new([byte[]]$Schema.schemaIDGUID)
            $Existing = $ACL.GetAuditRules($true,$false,[System.Security.Principal.SecurityIdentifier]) |
                Where-Object { $_.IdentityReference -eq $Everyone -and $_.ObjectType -eq $Guid -and
                    $_.ActiveDirectoryRights -eq [System.DirectoryServices.ActiveDirectoryRights]::WriteProperty -and
                    $_.AuditFlags -eq [System.Security.AccessControl.AuditFlags]::Success -and
                    $_.InheritanceType -eq [System.DirectoryServices.ActiveDirectorySecurityInheritance]::None }
            if (-not $Existing) {
                $Rule = [System.DirectoryServices.ActiveDirectoryAuditRule]::new($Everyone,
                    [System.DirectoryServices.ActiveDirectoryRights]::WriteProperty,
                    [System.Security.AccessControl.AuditFlags]::Success,$Guid)
                $ACL.AddAuditRule($Rule)
            }
        }
        $Entry.PSBase.ObjectSecurity = $ACL
        $Entry.PSBase.CommitChanges()
    } finally { $Entry.PSBase.Dispose() }
}
```

Read back with a new ADSI object, set PSBase.Options.SecurityMasks to Sacl before accessing PSBase.ObjectSecurity, and call GetAuditRules(true,false,SecurityIdentifier). Observed explicit GUIDs: bf967950-0de6-11d0-a285-00aa003049e2 (description) and bf9679c0-0de6-11d0-a285-00aa003049e2 (member). The original ADSI adapted property access failed; PSBase resolved it. A previous CommitChanges ran after failures; no pre-change descriptor comparison exists. No new access rights were intended. Description change and restoration generated four 5136 events; member-specific auditing is not yet exercised.

<a name="ref-policies-8-native-security-checks"></a>
### 8. Native security checks

Both machines: Defender AV, real-time, behavior and IOAV enabled; all three firewall profiles enabled (inbound Block/outbound Allow); SMB1 disabled, SMB2/3 enabled, SMB client/server signing required, insecure guest logons disabled, RDP denied, UAC enabled with admin consent setting 5 and secure desktop. These are observed native controls, not additional hardening GPOs.

References: [Microsoft audit policy recommendations](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/audit-policy-recommendations), [PowerShell logging](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging?view=powershell-5.1), [wevtutil](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wevtutil).

---

<a name="ref-ad-tests"></a>
## Active Directory Acceptance Report

**Date:** 29 November 2026. Evidence: operator-supplied PowerShell output and UI captures during lab build; selected observed values transcribed here. Not an independent rerun or full penetration test.

<a name="ref-ad-tests-functional-and-security-acceptance"></a>
### Functional and security acceptance

| ID | Check | Observed result |
|---|---|---|
| AD-01 | Forest/domain, GC/FSMO | corp.example.test; CORP; Windows2025Forest/Domain; DC01 writable GC and all five FSMO |
| AD-02 | DNS A/SRV and forwarding | DC01 .10, LDAP 389, Kerberos 88, external resolution successful |
| AD-03 | Domain time | PDC source FW01; WS01 source DC01, stratum 4; pre-join offset ~210 ms |
| AD-04 | AD site/subnet | HQ-SITE; 10.10.10.0/24; site SRV resolves |
| AD-05 | OU layout | 12 custom OUs, protected |
| AD-06 | Accounts and groups | 9 enabled, PasswordNotRequired False; 7 security groups; AGDLP nesting |
| AD-07 | WS01 pre-join service access | DNS A/SRV, DC Locator and TCP 53/88/135/389/445/464 all True |
| AD-08 | Domain join | PartOfDomain True; secure channel True; DomainAuthenticated; correct Workstations OU |
| AD-09 | Kerberos and group token | e.davis TGT and service tickets using AES-256; GG-Finance and DL-Finance-RW in token |
| AD-10 | Delegated admin GPO | GG-WS-Admins added to real local Administrators; existing accounts retained |
| AD-11 | Least privilege | adm.a.miller elevated Administrator True; e.davis normal token False; Domain Admins only Administrator |
| AD-12 | Account policy | 14-character minimum; threshold 10; lockout/unlock observed |
| AD-13 | Policy processing | Four custom GPOs present in their intended computer scopes |
| AD-14 | Native security baseline | Both machines: Defender, firewall, SMB signing, RDP denied, UAC and secure desktop |
| AD-15 | Operational DC health | Connectivity, Advertising, SysVolCheck and NetLogons pass; SYSVOL DFSR state 4 |
| AD-16 | Historical DFSREvent diagnostic | **Pending** — historical warnings still in 24-hour window |

AD-01–15 passed within the stated scope. AD-16 is open. No inter-DC replication test is possible with a single DC.

<a name="ref-ad-tests-investigation-gpp-target-sid"></a>
### Investigation: GPP target SID

**Symptom:** gpupdate succeeded and gpresult listed GPO-WS-Local-Admins, but GG-WS-Admins was absent from the real local Administrators group. UAC requested an administrator credential for the intended dedicated admin.

**Evidence and diagnosis:**

1. GroupPolicy/Operational 4016 and 5016 showed Local Users and Groups extension processing completed (e.g. 22:07:26, 250 ms). No matching Application GPP errors were found.
2. SYSVOL Groups.xml contained action U, deleteAllUsers/Groups 0, member CORP\GG-WS-Admins with its SID, but target groupSid empty and groupName "Administrators (built-in)".
3. WS01 Get-LocalGroup showed a separate non-built-in group named literally Administrators (built-in), machine SID ending -1002, alongside the true Administrators alias S-1-5-32-544. This confirms mis-targeting rather than an extension execution failure.
4. An attempted SYSVOL read from a local-account session failed; this alone does not establish a machine-account access issue. The local group creation and corrected policy application show that the extension processed the setting.

**Correction:** selected the real built-in group from the GPP drop-down; reread Groups.xml and confirmed groupSid S-1-5-32-544. Refreshed policy. The expected four members appeared: CORP\Domain Admins, CORP\GG-WS-Admins, WS01\Administrator, WS01\labadmin. Removed only the unintended -1002 group by its exact SID. Elevated adm.a.miller returned True; e.davis returned False. No manual addition to the real Administrators group was used.

**Lesson:** policy presence and extension success do not establish effective configuration. Validate SID-based targets and actual membership.

<a name="ref-ad-tests-dfsr-health-investigation"></a>
### DFSR health investigation

| Time (local) | Event | Observation |
|---|---:|---|
| 17:03:17 | 1202 | Could not contact domain controller for configuration; error 1355 |
| 19:24:29 | 6016 | Could not update msDFSR-LocalSettings; error 1355 |
| Final check | — | No newer warning/error in the queried 24-hour window |

DC01 later reported DFSR replicated folder SYSVOL Share state 4 (Normal). DFSR, DNS, Netlogon and NTDS were Running/Automatic. SYSVOL and NETLOGON shares present. DCDiag Connectivity, Advertising, SysVolCheck and NetLogons passed; dcdiag /q still failed DFSREvent only. Earlier SystemLog failure no longer appeared. The historical initialization issue is plausible, but exact cause not established.

Repeat `dcdiag /q` after 30 November 19:24:29 local time if no new errors occur. Do not clear logs or reset DFSR to hide a historical check. Replication between DCs and restoration remain untested.

<a name="ref-ad-tests-remaining-scope"></a>
### Remaining scope

No broad business-resource ACL, post-domain network regression, automated lockout expiry, all-domain ACL audit or complete hardening compliance assessment is claimed. Final coordinated DC01/WS01 snapshot creation and supported AD backup remain unconfirmed. See [recovery inventory](network.md#ref-virtualization).

---

<a name="ref-telemetry-tests"></a>
## Windows Security Telemetry Acceptance Report

**Execution:** 29 November 2026, local lab time (Europe/Paris configuration).  
**Scope:** native Security and Windows PowerShell Operational channels on WS01 and DC01, before SIEM collection.  
**Evidence:** selected values transcribed from operator-provided command outputs. Original raw EVTX exports and screenshot files for this milestone are not committed here. No fabricated screenshots or independent test execution are claimed.

<a name="ref-telemetry-tests-summary"></a>
### Summary

| Scenario | Event IDs | Host | Result |
|---|---|---|---|
| TEL-01 Process creation and command line | 4688 | WS01, DC01 | PASS |
| TEL-02 PowerShell module logging | 4103 | WS01, DC01 | PASS |
| TEL-03 PowerShell script block logging | 4104 | WS01, DC01 | PASS |
| TEL-04 Successful logon | 4624 | WS01 | PASS |
| TEL-05 Failed logon | 4625 | WS01 | PASS |
| TEL-06 Kerberos TGT | 4768 | DC01 | PASS |
| TEL-07 Kerberos service tickets | 4769 | DC01 | PASS |
| TEL-08 Kerberos pre-auth failure | 4771 | DC01 | PASS |
| TEL-09 Lockout and admin unlock | 4740, 4767 | DC01 | PASS |
| TEL-10 Global security group lifecycle | 4727, 4728, 4729, 4730 | DC01 | PASS |
| TEL-11 AD description write and restoration | 5136 | DC01 | PASS |

11/11 scenarios; 15 distinct event IDs. These are event-generation tests, not detection rules, attack simulations or proof of coverage across every event variant.

<a name="ref-telemetry-tests-tel-0103-process-and-powershell-activity"></a>
### TEL-01–03: process and PowerShell activity

| Host | Time | Event | Observed fields |
|---|---|---:|---|
| WS01 | 23:02:39 | 4688 | CORP\e.davis; cmd.exe PID 0x2440; parent powershell.exe PID 0x44c; Medium integrity S-1-16-8192; command line contains SOC-AUDIT-TEST-001 |
| WS01 | 23:06:56 | 4104 | Write-Output "SOC-PS-TEST-001"; script block 93eb103e-2763-41dc-87c3-6b48fdd3f0ea |
| WS01 | 23:06:57 | 4103 | CORP\e.davis; Write-Output and Out-Default; InputObject SOC-PS-TEST-001 |
| DC01 | 23:11:42 | 4688 | CORP\Administrator; powershell.exe PID 0x880, parent PID 0x1e94; High integrity S-1-16-12288; command line contains SOC-DC-TEST-001 |
| DC01 | 23:11:42 | 4104 | Write-Output 'SOC-DC-TEST-001'; script block 0a3eb9b8-89b0-49d2-9c1e-fa0596c71d0e |
| DC01 | 23:11:43 | 4103 | CORP\Administrator; Write-Output and Out-Default; InputObject SOC-DC-TEST-001 |

Reproduce using standard user PowerShell on WS01:

```powershell
cmd.exe /c "echo SOC-AUDIT-TEST-001"
Write-Output "SOC-PS-TEST-001"
```

On DC01, run `powershell.exe -NoProfile -Command "Write-Output 'SOC-DC-TEST-001'"`. Query 4688 in Security and 4103/4104 in Microsoft-Windows-PowerShell/Operational using a bounded start/end interval covering only the test. Search from a privileged session after the interval to avoid logging the search marker itself. Inspect actor, parent, command line, integrity and script content. TokenElevationTypeDefault (1) alone is not evidence of admin privileges.

<a name="ref-telemetry-tests-tel-0408-cross-host-authentication-correlation"></a>
### TEL-04–08: cross-host authentication correlation

One incorrect password, then a successful sign-in with e.davis and access to DC01 SYSVOL. Both event channels queried by named XML fields.

| Time | Host | Event | Record ID | Evidence |
|---|---|---:|---:|---|
| 23:13:48 | WS01 | 4625 | 12662 | e.davis, interactive type 2; 127.0.0.1; Status 0xc000006d / SubStatus 0xc000006a |
| 23:13:48 | DC01 | 4771 | 33685 | e.davis; ::ffff:10.10.10.100; 0x18 |
| 23:14:08 | WS01 | 4624 | 12666 | e.davis, type 11 (CachedInteractive), 127.0.0.1 |
| 23:14:08 | WS01 | 4624 | 12669 | e.davis, type 7 (Unlock) |
| 23:14:08 | DC01 | 4768 | 33689 | e.davis; krbtgt; 0x0; source WS01 |
| 23:14:08–23:14:20 | DC01 | 4769 | 33690, 33691, 33699, 33700, 33702 | e.davis@CORP.EXAMPLE.TEST; WS01$, DC01$, krbtgt; 0x0 |

The failed and successful operations align by account, time and DC-side source IP. IPv4-mapped IPv6 addresses should be normalized during ingestion. The 4624 type 11 record is not proof of offline operation; a successful TGT request is independently visible. Correlation is temporal/contextual, not a globally shared transaction identifier. An isolated incorrect password is benign in this test.

<a name="ref-telemetry-tests-tel-09-lockout-and-administrative-unlock"></a>
### TEL-09: lockout and administrative unlock

Controlled lab account s.wilson, non-privileged. Initial count 0. WS01 delayed subsequent attempts at count 6; the first run stopped there and did not generate 4740. In the repeated run, the counter reached 9 (unlocked), then 10 (LockedOut True). No policy was weakened. Event evidence:

| Time | Event | Record ID | Fields |
|---|---:|---:|---|
| 23:26:19 | 4740 | 33923 | Target s.wilson, caller WS01, actor DC01$ / SYSTEM |
| 23:26:59 | 4767 | 33927 | Target s.wilson, actor CORP\Administrator |

Final AD state: Enabled True, LockedOut False, badPwdCount 0. Administrative unlock verified, automatic 15-minute unlock not tested. No repeated guesses against any external system.

<a name="ref-telemetry-tests-tel-10-security-group-lifecycle"></a>
### TEL-10: security group lifecycle

Created a temporary unprivileged global security group GG-SOC-Audit-Test, added and removed s.wilson, then deleted the group. No production-like group rights were changed.

| Time | Event | Record ID | Operation |
|---|---:|---:|---|
| 23:28:40 | 4727 | 33934 | Create group |
| 23:28:40 | 4728 | 33936 | Add Sarah Wilson |
| 23:28:41 | 4729 | 33938 | Remove Sarah Wilson |
| 23:28:42 | 4730 | 33939 | Delete group |

All four identify CORP\Administrator, same group SID ending -1120, and the member SID ending -1111 in the membership events. Group removal confirmed by the deletion event. For reuse, use a unique temporary group and remove it only if created by the current test.

<a name="ref-telemetry-tests-tel-11-directory-attribute-modification"></a>
### TEL-11: directory attribute modification

A targeted SACL on GG-WS-Admins was read back successfully; explicit Everyone/WriteProperty/Success for member and description. The initial ADSI adapted-property attempt failed; PSBase corrected retrieval. Test replaced the description and restored it using try/finally. No membership change was required.

All records occurred at 23:32:27 on DC01, actor CORP\Administrator, object GUID 04e53557-2b65-4dc0-940c-3fcd543404bc, LDAP attribute description.

| Record ID | Operation | Value | Correlation ID |
|---:|---|---|---|
| 33982 | Value Deleted | Dedicated workstation administrators | 36050241-5a21-4e93-a7bc-4b91ae68dcc9 |
| 33983 | Value Added | SOC-AD-TEST-001 | same |
| 33984 | Value Deleted | SOC-AD-TEST-001 | 3ed5e7a7-5f23-4532-9826-ea7f75dea249 |
| 33985 | Value Added | Dedicated workstation administrators | same |

Final description equals original: True. This proves the description SACL path, not member-specific event generation or broad AD coverage.

<details>
<summary>Reproduce the description change and restore it</summary>

Run on DC01 in elevated Windows PowerShell, only against the lab group after confirming the SACL exists. Do not run during another administrator's change.

```powershell
$Group = "GG-WS-Admins"
$Original = (Get-ADGroup $Group -Properties Description).Description
$Start = Get-Date
try {
    Set-ADGroup -Identity $Group -Description "SOC-AD-TEST-001" -ErrorAction Stop
    Get-ADGroup $Group -Properties Description | Select-Object Name,Description
} finally {
    if ([string]::IsNullOrEmpty($Original)) {
        Set-ADGroup -Identity $Group -Clear description -ErrorAction Stop
    } else {
        Set-ADGroup -Identity $Group -Description $Original -ErrorAction Stop
    }
}
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=5136; StartTime=$Start} |
    Where-Object {$_.Message -match 'GG-WS-Admins'} |
    Sort-Object TimeCreated |
    Format-List TimeCreated,Id,RecordId,Message
(Get-ADGroup $Group -Properties Description).Description -eq $Original
```

Expected: the previous and new values appear in event 5136, and the final comparison is True. This procedure does not change group membership.

</details>

<a name="ref-telemetry-tests-collection-readiness-and-future-detection-design"></a>
### Collection readiness and future detection design

| Data source | Channel | Future use (not implemented) |
|---|---|---|
| Process and PowerShell | Security / PowerShell Operational | T1059.001 execution context, process lineage, script inspection |
| Authentication | Security on workstation and DC | T1110 repeated failures, account/source correlation |
| Group changes | Security on DC | Account manipulation context and privileged group membership changes |
| Directory writes | Security on DC | Attribute-specific monitoring; correlate paired changes |

These are candidate analytic use cases, not ATT&CK coverage claims. The benign markers are test fixtures, not malicious indicators. Central collection must preserve provider, channel, host, timestamp, record ID and named event data; record IDs are channel-local. Test ingestion and parsing, positive and benign cases, latency and false positives before claiming working detections.

At validation, Security logs held 12,615 WS01 and 24,970 DC01 records; PowerShell Operational held 525 and 519. These are counts at one point in time, not measured daily rates or retention periods. Circular logs can overwrite events. Sysmon, Linux telemetry, Wazuh, central retention and regression automation are pending.

