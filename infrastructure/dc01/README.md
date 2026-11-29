# DC01 — Active Directory Domain Services

[Identity architecture](../../architecture/active-directory.md) · [Addressing](../../architecture/ip-addressing.md) · [GPOs](../windows/group-policy.md) · [AD acceptance](../../validation/ad-acceptance-tests.md)

**Baseline:** 29 November 2026. Windows Server 2025 Standard Evaluation (Desktop Experience), build 26100. UEFI Secure Boot and virtual TPM verified; VMware Tools running. Single NIC on VMnet2. Use official installation media and a locally retained, strong DSRM password.

## 1. Network and pre-promotion baseline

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

## 2. Promote the first DC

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

## 3. DNS and authoritative time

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

## 4. Site and identity objects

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

Create the OU and group layout in [identity architecture](../../architecture/active-directory.md). The following is a fresh-build recipe; do not run it over existing objects.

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

For adm.a.miller, use Privileged Accounts OU, a separate password and AccountNotDelegated True. Add only to GG-WS-Admins (not Domain Admins). Verify each account's Enabled, PasswordLastSet, PasswordNotRequired, group membership and administrative scope. The original password complexity failures left disabled objects; reset passwords and enable existing objects instead of recreating them. All nine accounts were subsequently verified enabled with PasswordNotRequired False.

## 5. Finish

Join [WS01](../ws01/README.md), configure [GPOs and telemetry](../windows/group-policy.md), and run the [AD acceptance checks](../../validation/ad-acceptance-tests.md). DC01 passed connectivity, advertising, SYSVOL and NetLogons checks; DFSREvent still reports historical warnings. No multi-DC replication or restore has been tested. Keep credentials, DSRM secrets and system-state backup outside Git.
