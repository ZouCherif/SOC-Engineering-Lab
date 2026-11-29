# WS01 — Windows workstation

[Project overview](../../README.md) · [IP addressing](../../architecture/ip-addressing.md) · [Firewall policy](../../architecture/firewall-policy.md) · [Acceptance tests](../../validation/ws01-network-acceptance-tests.md)

**Baseline:** 29 November 2026 · Deployed, domain joined. The initial standalone setup below is retained for reproduction.

WS01 represents an employee workstation. Windows 11 Pro is joined to `corp.example.test` and receives Group Policy. Native security controls remain enabled to provide a realistic endpoint for future telemetry and detection testing.

## Deployment

| Parameter | Value |
|---|---|
| OS | Windows 11 Pro 26H2, build 26300.9457 (winver) |
| CPU / RAM | 4 vCPUs / 4 GB target (final RAM setting unconfirmed) |
| Virtual disk | 80 GB (target allocation) |
| Firmware | UEFI with Secure Boot |
| TPM | Virtual TPM; present, ready, enabled, activated |
| Network | VMnet2 (USERS), one NIC by design |
| Hostname / account | WS01 / local administrator |
| VMware Tools | 13.1.5.0.25544008; VMTools running |

Use the official Windows 11 x64 ISO, enable the virtual TPM and Secure Boot, and attach only VMnet2. Select Pro and the organizational setup option **Domain join instead** to create a local account. Install VMware Tools and applicable security updates. Keep credentials and VMware encryption passwords outside Git.

Keep native security controls enabled.

## Initial network configuration (pre-domain)

| Setting | Value |
|---|---|
| Adapter | Ethernet0 |
| IPv4 | 10.10.10.100/24 (manual) |
| Gateway / DNS | 10.10.10.1 (FW01) |
| Network profile | Public (pre-domain) |

VMware DHCP is disabled on USERS. During initial setup, open the command prompt with Shift+F10 if Internet access is required. Identify the adapter and run in WS01 (adapt its name as needed):

```cmd
netsh interface show interface
netsh interface ipv4 set address name="Ethernet0" static 10.10.10.100 255.255.255.0 10.10.10.1
netsh interface ipv4 set dnsservers name="Ethernet0" static 10.10.10.1 primary
```

Do not attach a second NAT adapter. Retain Public until Windows authenticates to the domain.

## Initial time synchronization (pre-domain)

Run in elevated PowerShell to configure FW01 as the shared NTP reference:

```powershell
Set-Service -Name W32Time -StartupType Automatic
Start-Service W32Time
w32tm /config /manualpeerlist:"10.10.10.1,0x8" /syncfromflags:manual /update
Restart-Service W32Time
w32tm /resync /rediscover
Set-TimeZone -Id "Romance Standard Time"
```

The flag `0x8` selects NTP client mode; USERS-02 permits UDP 123. The first resync failed despite stripchart replies. A later resync succeeded without a firewall change; the exact initial cause was not established. See WS-NET-005 for measurements and remaining accuracy checks. Disable periodic VMware host-time synchronization as a configuration target (actual setting not captured). After domain join, use domain DNS and the domain time hierarchy.

## Windows security baseline

Verify in elevated PowerShell:

```powershell
Confirm-SecureBootUEFI
Get-Tpm | Select-Object TpmPresent,TpmReady,TpmEnabled,TpmActivated
Get-MpComputerStatus | Select-Object AntivirusEnabled,AMServiceEnabled,RealTimeProtectionEnabled,BehaviorMonitorEnabled,IoavProtectionEnabled,AntivirusSignatureLastUpdated
Get-NetFirewallProfile -PolicyStore ActiveStore | Select-Object Name,Enabled,DefaultInboundAction,DefaultOutboundAction
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" | Select-Object EnableLUA,ConsentPromptBehaviorAdmin,PromptOnSecureDesktop
```

| Control | Observed state |
|---|---|
| Secure Boot | True (operator-provided output) |
| TPM | All four queried properties True |
| Defender | Antivirus, service, real-time, behavior and IOAV protection enabled; signatures updated 26 November |
| Firewall | Domain, Private and Public enabled; default inbound Block, outbound Allow |
| UAC | EnableLUA 1; ConsentPromptBehaviorAdmin 5; PromptOnSecureDesktop 1 |

These are configuration checks, not a complete hardening audit. See the [evidence index](../../assets/screenshots/phase-1-ws01/README.md). Verify patch status and VMware guest isolation settings before simulations.

## Domain integration

After [DC01 deployment](../dc01/README.md), run on WS01 as local administrator. Keep the existing static IP and gateway.

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses "10.10.10.10"
Clear-DnsClientCache
Resolve-DnsName dc01.corp.example.test -Type A
Resolve-DnsName _ldap._tcp.dc._msdcs.corp.example.test -Type SRV
Resolve-DnsName microsoft.com -Type A
nltest /dsgetdc:corp.example.test /force
w32tm /stripchart /computer:10.10.10.10 /dataonly /samples:5
$Credential = Get-Credential -UserName "CORP\Administrator" -Message "Lab domain join"
Add-Computer -DomainName "corp.example.test" -OUPath "OU=Workstations,OU=Corporate,DC=corp,DC=example,DC=test" -Credential $Credential -Restart -ErrorAction Stop
```

The lab uses a domain administrator for initial join only; delegate this operation narrowly in production. After reboot, use the local administrator or delegated workstation admin for privileged tasks.

```powershell
Test-ComputerSecureChannel -Verbose
Get-NetConnectionProfile
nltest /dsgetsite
w32tm /config /syncfromflags:domhier /update
Restart-Service W32Time
w32tm /resync /rediscover
w32tm /query /source
```

Observed: secure channel True, DomainAuthenticated, HQ-SITE, DC01 as NTP source (stratum 4), AD computer object in Workstations OU. Sign in as a standard domain user and verify with `whoami /groups`, `klist` and `gpresult /r /scope user`. See [AD acceptance](../../validation/ad-acceptance-tests.md) and [GPO and telemetry](../windows/group-policy.md).

## Recovery and next steps

The operator confirmed the pre-domain snapshot `WS01-01-Clean-Security-Network-Validated`; see the [snapshot inventory](../vmware/virtual-networks.md). Restoration has not been tested. The proposed post-domain snapshot is `WS01-02-Domain-Joined-Security-Validated` (creation not confirmed). Repeat impacted network tests. Sysmon and Wazuh are not installed yet.

References: [Windows installation media](https://www.microsoft.com/software-download/windows11), [Windows Time tools](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings), [Windows Firewall](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/).
