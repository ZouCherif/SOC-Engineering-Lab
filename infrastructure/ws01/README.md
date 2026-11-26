# WS01 — Windows workstation

[Project overview](../../README.md) · [IP addressing](../../architecture/ip-addressing.md) · [Firewall policy](../../architecture/firewall-policy.md) · [Acceptance tests](../../validation/ws01-network-acceptance-tests.md)

**Baseline:** 26 November 2026 · Deployed, standalone (pre-domain).

WS01 represents an employee workstation. Windows 11 Pro supports the planned Active Directory domain join and Group Policy. Native security controls remain enabled to provide a realistic endpoint for future telemetry and detection testing.

## Deployment

| Parameter | Value |
|---|---|
| OS | Windows 11 Pro 26H2, build 26300.9457 (winver) |
| CPU / RAM | 4 vCPUs / 6 GB (verified in guest) |
| Virtual disk | 80 GB (target allocation) |
| Firmware | UEFI with Secure Boot |
| TPM | Virtual TPM; present, ready, enabled, activated |
| Network | VMnet2 (USERS), one NIC by design |
| Hostname / account | WS01 / local administrator |
| VMware Tools | 13.1.5.0.25544008; VMTools running |

Use the official Windows 11 x64 ISO, enable the virtual TPM and Secure Boot, and attach only VMnet2. Select Pro and the organizational setup option **Domain join instead** to create a local account. Install VMware Tools and applicable security updates. Keep credentials and VMware encryption passwords outside Git.

Initial allocation (2 vCPUs/4 GB) showed 98% CPU and 80% RAM use in one observation. The new allocation is verified; performance improvement has not been measured. Do not disable security controls for performance.

## Network configuration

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

## Time synchronization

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

## Recovery and next steps

The operator confirmed the pre-domain snapshot `WS01-01-Clean-Security-Network-Validated`; see the [snapshot inventory](../vmware/virtual-networks.md). Restoration has not been tested. Next: deploy DC01, join the domain and repeat impacted tests. Sysmon and Wazuh are not installed yet.

References: [Windows installation media](https://www.microsoft.com/software-download/windows11), [Windows Time tools](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings), [Windows Firewall](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/).
