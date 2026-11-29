# Windows Group Policy and Security Telemetry

[Identity architecture](../../architecture/active-directory.md) · [AD acceptance](../../validation/ad-acceptance-tests.md) · [Telemetry acceptance](../../validation/windows-telemetry-acceptance-tests.md)

**Baseline:** 29 November 2026. Configure policies on DC01 with the GroupPolicy module and validate effective state on each endpoint. Native Windows logging only; Sysmon/Wazuh not yet installed.

## 1. Scope and policy inventory

| GPO | Link scope | Purpose |
|---|---|---|
| Default Domain Policy | Domain root | Domain password and lockout policy |
| Default Domain Controllers Policy | Domain Controllers | Native DC policy |
| GPO-WS-Local-Admins | Corporate/Workstations | Add delegated admin group |
| GPO-WS-Advanced-Audit | Corporate/Workstations | Endpoint security audit |
| GPO-DC-Advanced-Audit | Domain Controllers | Identity and DC audit |
| GPO-WIN-PowerShell-Logging | Both OUs | Common PowerShell telemetry |

All four custom GPO links are enabled, not enforced. The applied computer GPO lists on each machine confirm the intended scope. Use New-GPO and New-GPLink on a fresh build, not to recreate existing objects.

## 2. Delegated administration

GPMC → edit GPO-WS-Local-Admins → Computer Configuration → Preferences → Control Panel Settings → Local Users and Groups → New Local Group.

- Action: Update. Select **Administrators (built-in)** from the actual drop-down (not typed as a literal); target SID S-1-5-32-544.
- Add CORP\GG-WS-Admins using the object picker and Check Names. Preserve both delete-all checkboxes unchecked.
- No item-level targeting is required. Link only to Workstations.
- Apply `gpupdate /target:computer /force`, check `gpresult /r /scope computer`, then `Get-LocalGroupMember -SID S-1-5-32-544`.
- Sign out and obtain a fresh token. Check `whoami` and WindowsPrincipal.IsInRole(Administrator) for the elevated dedicated admin and standard user. Never grant the ordinary user admin privileges to make a test pass.

The observed failure and correction are documented in [GPP incident analysis](../../validation/ad-acceptance-tests.md#investigation-gpp-target-sid).

## 3. Domain account policy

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

## 4. Advanced audit policy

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

## 5. Shared Windows PowerShell logging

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

## 6. Local event retention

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

## 7. Targeted directory auditing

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

## 8. Native security checks

Both machines: Defender AV, real-time, behavior and IOAV enabled; all three firewall profiles enabled (inbound Block/outbound Allow); SMB1 disabled, SMB2/3 enabled, SMB client/server signing required, insecure guest logons disabled, RDP denied, UAC enabled with admin consent setting 5 and secure desktop. These are observed native controls, not additional hardening GPOs.

References: [Microsoft audit policy recommendations](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/audit-policy-recommendations), [PowerShell logging](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging?view=powershell-5.1), [wevtutil](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wevtutil).
