# 02 — Active Directory and Windows security

[Home](../README.md) | [← 01 — Network](01-network-infrastructure.md) | **02 — Active Directory**

**Goal:** Build a corporate identity environment where employee access is managed centrally, administrative privileges are limited and security-relevant activity leaves usable evidence for the future SOC.

**Milestone:** DC01 and WS01 domain integration, policies and local Windows event generation validated on 29 November 2026.

## Contents

1. [Understand the identity architecture](#1-understand-the-identity-architecture)
2. [Deploy the domain controller](#2-deploy-the-domain-controller)
3. [Configure DNS, time and the AD site](#3-configure-dns-time-and-the-ad-site)
4. [Organize employee identities](#4-organize-employee-identities)
5. [Join the Windows workstation](#5-join-the-windows-workstation)
6. [Delegate workstation administration](#6-delegate-workstation-administration)
7. [Apply security policies](#7-apply-security-policies)
8. [Configure Windows event logging](#8-configure-windows-event-logging)
9. [Monitor changes to Active Directory](#9-monitor-changes-to-active-directory)
10. [Validate the telemetry](#10-validate-the-telemetry)
11. [Check domain health and close the milestone](#11-check-domain-health-and-close-the-milestone)

## 1. Understand the identity architecture

Active Directory Domain Services (AD DS) is a Windows directory service that stores user accounts, computers and groups. It provides centralized authentication and administration. In a corporate environment it is security-critical: compromised identities or administrative rights can affect many machines.

I deployed one domain controller (DC01) and joined the employee workstation (WS01) to its domain.

```mermaid
flowchart LR
    W["WS01<br/>Windows 11<br/>10.10.10.100"] -->|"Authentication, DNS, policy, time"| D["DC01<br/>Active Directory<br/>10.10.10.10"]
    D -->|"External DNS and NTP"| F["FW01<br/>10.10.10.1"]
    W -.->|"Future event collection"| S["SOC01<br/>Wazuh — planned"]
    D -.->|"Future event collection"| S
```

Both Windows machines are attached to VMnet2 (USERS). They communicate within the same virtual network, so no additional inter-zone firewall rule was needed for domain join. Windows Firewall remains active on both machines.

| Component | Configuration |
|---|---|
| Forest and domain | corp.example.test |
| Short domain name (NetBIOS) | CORP |
| Forest and domain functional levels | Windows Server 2025 |
| Domain controller | DC01.corp.example.test |
| Workstation | WS01.corp.example.test |
| AD site | HQ-SITE, subnet 10.10.10.0/24 |

A forest is the top-level AD structure; a domain contains accounts and computers sharing directory and policy services. This lab uses a single forest and single domain. A functional level determines which AD capabilities are available.

## 2. Deploy the domain controller

I installed Windows Server 2025 Standard Evaluation (Desktop Experience) on DC01, attached it to VMnet2 and set a static address of 10.10.10.10/24 with gateway 10.10.10.1. Before promotion, I verified network connectivity, time synchronization, Secure Boot, TPM and endpoint protection.

I installed the AD DS role using PowerShell and promoted the server to the first domain controller of a new forest. During promotion, I also installed the DNS role and set a secure Directory Services Restore Mode (DSRM) password for recovery. No credentials are stored in the repository.

<details>
<summary>Essential promotion commands (fresh server only)</summary>

Run on DC01 as administrator; only proceed after the prerequisite check succeeds.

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
# Proceed only after checking the prerequisite result.
Install-ADDSForest @Params -ErrorAction Stop
```

A parent DNS delegation warning was expected for this private test namespace. See [DC01 deployment details](reference/windows.md#ref-domain-controller).

</details>

After reboot, I verified that DC01 was a writable domain controller and Global Catalog (a directory index used to locate objects), and that it held all five Flexible Single Master Operations (FSMO) roles. These roles coordinate operations that require a designated controller, such as schema changes and domain-level identity management.

**Result:** the domain was created, essential services were running and the SYSVOL and NETLOGON shares were available. SYSVOL stores domain policy files and scripts; NETLOGON provides access to logon scripts.

## 3. Configure DNS, time and the AD site

### DNS: locate the domain services

Active Directory relies on DNS to locate its domain controllers and authentication services. A normal public DNS resolver does not know the private domain records.

I configured DC01 to use itself for DNS (10.10.10.10) and forward external queries to FW01 (10.10.10.1). Root-hint fallback was disabled so the intended external resolution path goes through FW01. The domain DNS zones were AD-integrated with secure dynamic updates.

On WS01, I later replaced the firewall DNS address with DC01. I did not configure a public secondary DNS server on the domain member.

| DNS check | Observed result |
|---|---|
| dc01.corp.example.test (A record) | 10.10.10.10 |
| LDAP service (SRV record) | DC01, port 389 |
| Kerberos service (SRV record) | DC01, port 88 |
| External name resolution | Successful through the configured forwarder |

An A record maps a name to an IPv4 address; an SRV record tells a client which server and port provide a particular service. LDAP is the protocol used to query directory objects; Kerberos provides ticket-based authentication.

### Time: maintain a shared clock

Kerberos authentication depends on reasonably synchronized clocks. Consistent timestamps are also essential when investigating activity across multiple systems.

I configured DC01, which holds the PDC Emulator role, to synchronize with FW01. WS01 uses the domain time hierarchy after joining.

```mermaid
flowchart LR
    A["Upstream time"] --> B["FW01<br/>Internal NTP"]
    B --> C["DC01<br/>PDC Emulator"]
    C --> D["WS01<br/>Domain time"]
    B --> E["WEB01<br/>Chrony"]
```

**Result:** DC01 reported FW01 as its selected source at stratum 3; WS01 reported DC01 at stratum 4 after joining. Stratum describes the number of synchronization levels from a reference clock, not a direct measurement of accuracy.

### Site: map the network to AD

I renamed Default-First-Site-Name to HQ-SITE and associated the subnet 10.10.10.0/24 with it using Active Directory Sites and Services. Sites help clients locate an appropriate domain controller and help AD manage replication across networks.

**Result:** DC01 and WS01 both identified HQ-SITE, and the site's LDAP service record resolved to DC01. Only one DC is deployed, so replication between controllers was not tested.

[DNS, time and site configuration commands](reference/windows.md#ref-domain-controller)

## 4. Organize employee identities

I created a fictitious company with four departments and separated ordinary accounts, administrative accounts, computers and groups. An organizational unit (OU) is a container that organizes directory objects and provides a scope for configuration policies.

```text
corp.example.test
├── Domain Controllers           DC01 (built-in OU)
└── Corporate
    ├── Users
    │   ├── IT                   Adam, Sarah
    │   ├── Finance              Emma, James
    │   ├── HR                   Olivia, Lucas
    │   └── Security             Ethan, Sophia
    ├── Workstations             WS01
    ├── Servers                  Reserved
    ├── Groups                   7 security groups
    ├── Service Accounts         Reserved
    ├── Privileged Accounts      adm.a.miller
    └── Disabled Accounts        Reserved
```

I created 12 custom OUs, all protected against accidental deletion. DC01 remains in the built-in Domain Controllers OU so workstation policies cannot accidentally target it.

### Users and groups

| Department | Accounts | Global security group |
|---|---|---|
| IT | a.miller, s.wilson | GG-IT |
| Finance | e.davis, j.brown | GG-Finance |
| HR | o.taylor, l.martin | GG-HR |
| Security | e.clark, s.white | GG-Security |
| Workstation administration | adm.a.miller | GG-WS-Admins |

The OU determines where an object is stored and which OU-linked policies can apply. A security group determines membership used for authorization. Moving an account into IT does not add it to GG-IT or grant administrator rights. A user can belong to several groups at once.

I also created two Domain Local groups, DL-Finance-RW and DL-HR-RW, and nested the corresponding Global group inside each. This follows the AGDLP model: Accounts → Global groups → Domain Local groups → Permissions.

```mermaid
flowchart TD
    A["e.davis / j.brown"] --> B["GG-Finance<br/>Role: Finance"]
    B --> C["DL-Finance-RW<br/>Resource access group"]
    C -.-> D["Finance share<br/>Read/write permissions — planned"]
    E["o.taylor / l.martin"] --> F["GG-HR<br/>Role: HR"]
    F --> G["DL-HR-RW<br/>Resource access group"]
    G -.-> H["HR share<br/>Read/write permissions — planned"]
```

Separating roles from resource access makes permissions easier to manage: add an employee to the relevant role group, then assign resource permissions to the access group. The group name alone does not grant rights.

**Implementation:** I used the ActiveDirectory PowerShell module to create OUs, groups, accounts and memberships, with passwords entered as secure strings. Initial password complexity failures left the nine newly created account objects disabled. I reset the intended accounts with compliant passwords, enabled them and checked their final state instead of assuming that creation succeeded.

**Result:** 12 protected OUs, 7 security groups and 9 enabled accounts (8 ordinary employees and one separate administrator). The Finance group nesting was later verified in Emma's security token. Business file shares and their access permissions are not yet implemented.

[Identity structure and creation commands](reference/windows.md#ref-identity-design) · [Account and OU setup](reference/windows.md#ref-domain-controller)

## 5. Join the Windows workstation

I changed WS01's DNS server to DC01, checked domain discovery and verified access to the required AD services. I joined the computer to corp.example.test and placed its computer object directly in Corporate/Workstations.

<details>
<summary>Domain join and verification commands</summary>

Run on WS01 with local administrative rights. Use an authorized domain-join credential; in this lab the initial join used CORP\Administrator.

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses "10.10.10.10"
Resolve-DnsName _ldap._tcp.dc._msdcs.corp.example.test -Type SRV
$Credential = Get-Credential -UserName "CORP\Administrator" -Message "Lab domain join"
Add-Computer -DomainName "corp.example.test" -OUPath "OU=Workstations,OU=Corporate,DC=corp,DC=example,DC=test" -Credential $Credential -Restart -ErrorAction Stop
```

After restart, verify the secure channel and site; configure the domain time hierarchy as recorded in the [workstation reference](reference/network.md#ref-workstation).

```powershell
Test-ComputerSecureChannel -Verbose
Get-NetConnectionProfile
nltest /dsgetsite
w32tm /query /source
```

</details>

A domain join establishes a trusted relationship between the computer and the domain. The computer can authenticate domain users and receive policies from the controller.

I signed in as e.davis and verified the group membership with whoami /groups and Kerberos tickets with klist. Kerberos first issues a Ticket Granting Ticket (TGT); the client can then obtain service tickets for specific services without transmitting the user's password to those services.

| Verification | Observed result |
|---|---|
| Domain membership | True |
| Secure channel | True |
| Network profile | DomainAuthenticated |
| Site | HQ-SITE |
| Time source | DC01.corp.example.test |
| Computer object | Corporate/Workstations/WS01 |
| Emma's group token | GG-Finance and DL-Finance-RW |
| Kerberos tickets | TGT and service tickets, AES-256 observed |

The observed AES tickets do not establish that every weaker encryption method is disabled. The nested group token proves membership, not access to a file share that has not been created.

## 6. Delegate workstation administration

I wanted a workstation administrator to install software and manage employee computers without receiving control of the entire domain. I created a separate account, adm.a.miller, and made it the only member of GG-WS-Admins. The ordinary a.miller account remains a separate IT employee identity. The dedicated administrator also has AccountNotDelegated enabled to prevent its credentials from being delegated through Kerberos.

I created a Group Policy Object (GPO), named GPO-WS-Local-Admins, and linked it to the Workstations OU. A GPO is a collection of Windows configuration settings; it is linked to a site, domain or OU, rather than directly to a security group. Security groups can filter application or be used as values inside a policy.

```mermaid
flowchart TD
    P["GPO-WS-Local-Admins"] --> O["OU: Workstations"]
    O --> W["WS01"]
    W --> L["Built-in local Administrators"]
    G["CORP: GG-WS-Admins"] --> L
    A["adm.a.miller"] --> G
    DC["DC01 / Domain Controllers"] -.-> X["Not targeted by this GPO"]
```

In Group Policy Management, I used **Computer Configuration → Preferences → Control Panel Settings → Local Users and Groups**. A Group Policy Preference (GPP) lets Windows configure local settings such as group membership.

- Action: Update (preserves existing membership).
- Target: the built-in Administrators group selected from the menu.
- Member to add: CORP\GG-WS-Admins.

### Investigation: why an applied policy did not grant the expected rights

At first, gpupdate completed successfully and gpresult showed the correct GPO, but the delegated account still did not have administrator access.

I checked the Group Policy operational log, the policy's XML file in SYSVOL and the local group list on WS01. This revealed that the target group had no built-in identifier in the policy. Windows had created another local group with the literal name "Administrators (built-in)", rather than updating the genuine administrators group.

I corrected the selection in the GPP editor, verified the genuine built-in group's identifier (SID S-1-5-32-544), applied the policy again and removed only the unintended group. A SID is Windows' security identifier for an identity or group; here it was essential to distinguish two similarly named groups.

| Test | Observed result |
|---|---|
| GG-WS-Admins in the real local Administrators group | Present |
| Existing local administrative members | Preserved |
| adm.a.miller in an elevated session on WS01 | Administrator |
| e.davis in a normal session on WS01 | Not administrator |
| Recursive Domain Admins membership | Only CORP\Administrator |

The delegated group was not added to Domain Admins and its GPO is not linked to the Domain Controllers OU. This validates the intended privilege separation, not a complete audit of every possible AD permission.

**Lesson learned:** an applied policy is not proof that the intended configuration is effective. Verify the actual state and test the behavior of different identities.

[Full investigation and evidence](reference/windows.md#ref-ad-tests-investigation-gpp-target-sid)

## 7. Apply security policies

### Account policy

I edited the existing Default Domain Policy under **Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies**. Domain account policies are applied at the domain level rather than independently assigning passwords to each employee.

| Setting | Effective value |
|---|---|
| Minimum password length | 14 characters (previously 7) |
| Complexity and history | Enabled; 24 previous passwords |
| Minimum / maximum password age | 1 / 42 days |
| Lockout threshold | 10 failures (previously disabled) |
| Lockout duration and reset window | 15 minutes each |
| Reversible encryption | Disabled |

The longer minimum applies to password changes, not retroactively to existing passwords. The expiry settings are lab choices, not a universal production recommendation.

**Validation:** I confirmed the effective policy with Get-ADDefaultDomainPasswordPolicy and verified a real lockout after ten failed attempts with a dedicated standard user. The administrator unlock also generated an event; automatic unlock after 15 minutes was not tested.

### Group Policy scope

I created four custom GPOs and kept the two default domain policies. The custom settings are computer-side, so the machine's OU determines which configurations it receives.

| Policy | Linked to | WS01 | DC01 |
|---|---|---|---|
| Default Domain Policy | Domain root | Yes | Yes |
| Default Domain Controllers Policy | Domain Controllers | No | Yes |
| GPO-WS-Local-Admins | Workstations | Yes | No |
| GPO-WS-Advanced-Audit | Workstations | Yes | No |
| GPO-DC-Advanced-Audit | Domain Controllers | No | Yes |
| GPO-WIN-PowerShell-Logging | Workstations and Domain Controllers | Yes | Yes |

All four custom GPOs were observed in their intended scopes, using gpresult /r /scope computer. The local-admin group is a value configured by GPO-WS-Local-Admins, not the OU receiving the policy.

### Native Windows security baseline

I retained existing endpoint protection and verified the following controls on both systems:

| Control | Observed state |
|---|---|
| Microsoft Defender | Antivirus, real-time, behavior and downloaded-content (IOAV) protection enabled |
| Windows Firewall | Domain, Private and Public enabled; inbound Block, outbound Allow |
| SMB (Windows file sharing) | SMBv1 disabled; SMBv2/3 enabled; signing required on client and server |
| Insecure guest file-sharing logons | Disabled |
| Remote Desktop | Disabled |
| User Account Control (UAC) | Enabled, with administrator consent and secure desktop |

SMB signing protects message integrity and helps prevent tampering; UAC requires approval for elevated operations. These are configuration checks, not a comprehensive hardening assessment. No separate security-baseline GPO was created for these checks.

## 8. Configure Windows event logging

Security controls are not sufficient on their own: the future SOC must be able to observe what happens on each machine. I configured the operating system to record security-relevant activity before deploying the monitoring server.

### Advanced audit policy

I created separate GPOs for workstation and domain controller auditing because the machines have different responsibilities.

In each GPO, I enabled **Advanced Audit Policy Configuration**, which lets me select specific categories of activity instead of recording everything. I enabled the setting that gives advanced audit subcategories precedence over legacy category settings.

| Common audit area (11 subcategories) | Why it matters |
|---|---|
| Logon, logoff, account lockout and special logon | Identify sessions, failures and elevated logons |
| Credential validation, user and security group management | Track authentication and identity changes |
| Process creation | Identify launched programs |
| Audit policy change | Track changes to monitoring settings |
| System integrity and security system extension | Observe selected security-related system activity |

DC01 also records six additional subcategories: Kerberos authentication and service-ticket operations, computer account management, authentication policy changes, directory service access and directory service changes.

I configured success and/or failure auditing according to the purpose of each category. The complete 17-row policy matrix and individual Success/Failure settings are in the [audit reference](reference/windows.md#ref-policies-4-advanced-audit-policy).

I also enabled **Include command line in process creation events**. Instead of seeing only the name cmd.exe, Windows can record the arguments used to run it.

**Validation:** auditpol /get /category:* showed 11 active subcategories on WS01 and 17 on DC01. The command-line registry setting was enabled on both, and Event ID 4688 contained actual test command lines.

### PowerShell logging

I created one shared GPO-WIN-PowerShell-Logging and linked it to both computer OUs. Reusing the policy avoids maintaining duplicate settings.

| Setting | Configuration and purpose |
|---|---|
| Module Logging | Enabled for all modules; records command invocations and parameters (4103) |
| Script Block Logging | Enabled; records processed script content (4104) |
| Script Block Invocation Logging | Disabled to limit additional log volume |

I tested Windows PowerShell 5.1 on both machines. PowerShell 7 behavior was not tested. Scripts and command lines can contain sensitive values, so avoid entering secrets into logged commands.

### Local event log storage

I increased the local maximum sizes to retain more evidence before central collection begins.

| Channel | WS01 | DC01 |
|---|---:|---:|
| Security | 256 MiB | 512 MiB |
| System | 64 MiB | 64 MiB |
| Application | 64 MiB | 64 MiB |
| Windows PowerShell Operational | 128 MiB | 128 MiB |

All channels were enabled in circular mode, meaning older events can be overwritten when the maximum size is reached. This does not guarantee a fixed retention period. The settings were applied locally, not through GPO.

**Result:** both machines produce native process and PowerShell telemetry. Central collection and long-term retention remain future work.

[Exact policy settings and commands](reference/windows.md#ref-policies)

## 9. Monitor changes to Active Directory

A change to the membership of a privileged group can grant elevated access. I wanted to make changes to GG-WS-Admins observable.

A Windows security descriptor can contain two access-control lists (ACLs): a DACL, which defines who is allowed or denied access, and a SACL, which specifies operations to audit. An individual rule is called an Access Control Entry (ACE).

I enabled Directory Service Changes auditing on DC01 and configured two explicit SACL entries on the GG-WS-Admins group: successful writes to its member and description attributes by Everyone. This does not give Everyone permission to modify the group.

```mermaid
flowchart TD
    A["DC01 audit policy<br/>Directory Service Changes"] --> C["Successful matching directory write"]
    B["SACL on GG-WS-Admins<br/>member and description"] --> C
    C --> D["Security event 5136<br/>Object, actor, attribute, value"]
```

I retrieved the group security descriptor with PowerShell ADSI, selected only the SACL for the intended modification and read it back from AD. The initial attempt failed because the adapted PowerShell object did not expose the security-mask property; accessing the underlying object via PSBase corrected it.

I then changed the description to SOC-AD-TEST-001 and restored the original value. The domain controller recorded both the removal and addition of the values (event 5136). The matching audit entries were verified. Membership-specific event generation has not yet been tested, and the earlier unsuccessful descriptor write was not compared to a pre-change descriptor.

**Result:** a successful targeted description change is observable without modifying group membership or granting access rights.

[Detailed SACL configuration](reference/windows.md#ref-policies-7-targeted-directory-auditing)

## 10. Validate the telemetry

I generated known, benign activities and inspected their Windows event records. This verifies that the expected data exists before investing time in centralized collection and detection rules.

An Event ID identifies an event type, not a unique occurrence. A Record ID identifies an occurrence within its event log; correlation uses context such as host, time, account and event fields.

| Scenario | Event IDs | Host | Result |
|---|---|---|---|
| Process creation and command line | 4688 | WS01, DC01 | Pass |
| PowerShell module activity | 4103 | WS01, DC01 | Pass |
| PowerShell script content | 4104 | WS01, DC01 | Pass |
| Successful logon | 4624 | WS01 | Pass |
| Failed logon | 4625 | WS01 | Pass |
| Kerberos TGT request | 4768 | DC01 | Pass |
| Kerberos service-ticket request | 4769 | DC01 | Pass |
| Kerberos pre-authentication failure | 4771 | DC01 | Pass |
| Account lockout and administrator unlock | 4740, 4767 | DC01 | Pass |
| Security group creation, membership changes and deletion | 4727–4730 | DC01 | Pass |
| Directory description change and restoration | 5136 | DC01 | Pass |

### Test A — process execution and PowerShell

On WS01 I executed harmless marker commands as Emma. I repeated a similar test on DC01 with the domain administrator.

```powershell
cmd.exe /c "echo SOC-AUDIT-TEST-001"
Write-Output "SOC-PS-TEST-001"
```

Windows recorded the process, command line, parent process and user. PowerShell Operational recorded the module invocation and script block content.

| Evidence | Observed result |
|---|---|
| WS01, 23:02:39, event 4688 | cmd.exe, parent PowerShell, Emma's standard session, test command |
| WS01, 23:06:56–57, events 4104 / 4103 | PowerShell marker and invocation |
| DC01, 23:11:42–43, events 4688 / 4104 / 4103 | Administrator process and PowerShell marker |

This demonstrates the data needed to investigate suspicious command execution. A script block record alone does not prove that every line ran.

### Test B — correlate authentication across hosts

I attempted a sign-in as e.davis with an incorrect password, then a correct one and accessed SYSVOL. I searched WS01 and DC01 security logs for the relevant events.

| Local time | WS01 | DC01 |
|---|---|---|
| 23:13:48 | 4625: failed interactive logon | 4771: Kerberos pre-authentication failure from WS01 |
| 23:14:08 | 4624: cached interactive logon / unlock | 4768: successful TGT request |
| 23:14:08–20 | — | 4769: successful service-ticket requests |

The username, time and DC-side source address (10.10.10.100) link the events. The cached interactive logon record does not prove that the DC was offline; the successful TGT is independently observed. This is contextual correlation, not an exact shared transaction ID.

### Test C — account lockout and recovery

I used s.wilson, a standard account, to test the ten-failure lockout threshold. Windows delayed further attempts after six failures; the first run stopped before lockout. In the repeated test, the account became locked at ten failures, then I unlocked it as the domain administrator.

| Local time | Event | Result |
|---|---|---|
| 23:26:19 | 4740 | Account s.wilson locked; caller WS01 |
| 23:26:59 | 4767 | Administrator unlocked s.wilson |

I verified that the account was enabled, unlocked and its bad-password count was zero. Automatic expiry of the lockout was not tested.

### Test D — group lifecycle and directory auditing

I created an unprivileged temporary group GG-SOC-Audit-Test, added and removed s.wilson, then deleted the temporary group. DC01 logged events 4727, 4728, 4729 and 4730, proving that it recorded the group lifecycle without changing privileged memberships.

For the targeted audit test described above, all four 5136 records were generated at 23:32:27:

| Operation | Attribute | Value |
|---|---|---|
| Value deleted | description | Dedicated workstation administrators |
| Value added | description | SOC-AD-TEST-001 |
| Value deleted | description | SOC-AD-TEST-001 |
| Value added | description | Dedicated workstation administrators |

Two correlation identifiers paired the old and new values for each modification. The final description matched the original. The [full telemetry report](reference/windows.md#ref-telemetry-tests) retains exact record IDs, times, correlation identifiers, reproduction notes and evidence limitations.

**Result:** 11/11 defined scenarios passed, covering 15 distinct Event IDs. These are locally generated events, not verified Wazuh alerts or detection coverage. New AD screenshots and raw EVTX exports are not currently stored in the repository; the tables transcribe the original operator-provided output.

## 11. Check domain health and close the milestone

I checked the domain controller's services, SYSVOL availability, group membership and diagnostic results.

| Check | Result |
|---|---|
| Connectivity, Advertising, SysVolCheck and NetLogons | Pass |
| DFSR, DNS, Netlogon and NTDS | Running, automatic |
| SYSVOL and NETLOGON | Available |
| SYSVOL replication state | 4 (Normal) |
| Domain Admins and GG-WS-Admins membership | Expected accounts only |
| DFSREvent diagnostic | Pending final recheck |

### Investigation: historical DFSR warnings

Distributed File System Replication (DFSR) manages SYSVOL replication between domain controllers. During promotion, DC01 reported that it could not contact the domain for configuration (event 1202), followed by an update warning (6016). Both referenced error 1355. The final 24-hour query found only those two earlier events.

The current SYSVOL state was normal, the shares were available, domain join worked and policies were applied. I therefore avoided resetting DFSR or clearing logs just to make the diagnostic pass. The exact historical cause is not established; dcdiag /q still reported DFSREvent at the last recorded check.

[Detailed AD acceptance and diagnostic evidence](reference/windows.md#ref-ad-tests)

### Remaining work and next step

The domain and native Windows telemetry are operational within the tested scope. I still need to confirm the final DFSREvent check, repeat impacted network tests after domain join, verify coordinated recovery snapshots and establish a supported AD backup. There is no second DC, so inter-DC replication and failover cannot be tested. The business-share ACLs and group-member-specific SACL test are also pending.

The next milestone is **Security Monitoring with Wazuh**. I will collect the existing events from the Windows machines, verify the parsed fields and add Linux and network telemetry before claiming any detection capability.

[← 01 — Network](01-network-infrastructure.md) | [Home](../README.md) | [Technical reference](reference/windows.md) · [03 — Security monitoring →](03-security-monitoring.md)
