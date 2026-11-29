# Virtualization Infrastructure — VMware Workstation Pro

[Project overview](../../README.md) · [Network architecture](../../architecture/network-topology.md) · [IP addressing](../../architecture/ip-addressing.md) · [Firewall policy](../../architecture/firewall-policy.md)

**Baseline:** Phase 1 — 29 November 2026  
**Status:** Virtual networks configured; FW01, WEB01, WS01 and DC01 deployed; SOC01 and RED01 planned.

## 1. Design objectives

VMware Workstation Pro runs the lab on a single Windows physical host. The virtualization layer must provide separate Layer 2 segments, controlled upstream connectivity, predictable resource allocation and recoverable configuration milestones. The hypervisor is not a replacement for the firewall or endpoint security controls.

## 2. Host capacity and resource allocation

The host has 32 GB of RAM and more than 650 GB of free disk space at the start of the project. The CPU model, logical processor count and exact Workstation version are not recorded in this baseline.

| VM | Operating system | vCPU | RAM (GB) | Virtual disk (GB) | Status |
|---|---|---:|---:|---:|---|
| FW01 | pfSense CE | 2 | 2 | 20 | Deployed |
| WEB01 | Ubuntu Server 26.04.1 LTS | 2 | 2 | 40 | Deployed |
| WS01 | Windows 11 Pro 26H2 | 4 | 4* | 80 | Deployed |
| DC01 | Windows Server 2025 | 2* | 4* | 60 | Deployed |
| SOC01 | Ubuntu Server 24.04 LTS | 4 | 8 | 120 | Planned |
| RED01 | Kali Linux | 2 | 2 | 40 | Planned |
| **Target total** | | **16*** | **22** | **360** | |

*RAM target is 4 GB each for WS01/DC01; the operator requested this allocation but the final settings were not independently confirmed. DC01 vCPU allocation is a rebuild target, not a verified current value. The four-VM target uses 12 GB RAM and 200 GB nominal disk capacity. The six-VM target leaves 10 GB of nominal host RAM headroom. These are planning figures, not measured runtime consumption. Hypervisor overhead, host workloads, ISO files, snapshots and log growth require additional capacity.

Use growable virtual disks rather than preallocating their entire capacity. The configured maximum is not the current physical file size; snapshot delta files can grow separately. Monitor memory pressure, host disk space and SIEM indexing load before increasing the number of simultaneously running VMs. The optional dedicated administration VM is not included in this budget.

## 3. Virtual network configuration

Open **Edit → Virtual Network Editor → Change Settings** on the Windows host. Preserve the existing default networks; reuse a custom VMnet only if it is not needed by another lab.

| VMnet | Zone | Type | Subnet | VMware DHCP | Host adapter |
|---|---|---|---|---|---|
| VMnet8 | WAN | NAT | 192.168.51.0/24 | Enabled | Retained |
| VMnet2 | USERS | Host-only | 10.10.10.0/24 | Disabled | Disabled |
| VMnet3 | DMZ | Host-only | 10.10.20.0/24 | Disabled | Disabled |
| VMnet4 | SOC | Host-only | 10.10.30.0/24 | Disabled | Enabled |
| VMnet5 | RED | Host-only | 10.10.40.0/24 | Disabled | Disabled |

For each custom internal network, use subnet mask `255.255.255.0`. Select **Host-only**, set the subnet, clear **Use local DHCP service to distribute IP address to VMs**, and set **Connect a host virtual adapter to this network** according to the table. Apply changes.

The custom networks operate as separate virtual Ethernet segments. Removing the host adapter removes the host's direct attachment to that segment; it does not prevent communication between guests on that segment. FW01 connects these segments and enforces the routed traffic policy.

VMnet8 retains VMware NAT and its upstream gateway (`192.168.51.2` in this environment). Only FW01 uses VMnet8 among the lab VMs. Existing VMnet0 and VMnet1 are outside the project scope. No bridged connection is required.

## 4. Host management adapter

The host adapter on VMnet4 permits access to the pfSense web interface and, later, the SOC dashboard. The host is a management client, not the SIEM server.

During setup, VMware assigned `10.10.30.1` to this adapter, conflicting with the address reserved for FW01. The conflict was resolved before deploying pfSense by assigning `10.10.30.254/24` to the Windows adapter without a default gateway.

Run PowerShell as administrator:

```powershell
Get-NetIPAddress -InterfaceAlias "*VMnet4*" -AddressFamily IPv4
netsh interface ipv4 set address name="VMware Network Adapter VMnet4" source=static address=10.10.30.254 mask=255.255.255.0 gateway=none
Get-NetIPAddress -InterfaceAlias "*VMnet4*" -AddressFamily IPv4
```

The final output confirmed `IPAddress: 10.10.30.254`, `PrefixLength: 24` and `AddressState: Preferred`. The host retains its normal Internet default route on its regular network connection. The management adapter is not an additional Internet gateway.

The SOC management host is represented by the `SOC_ADMIN` firewall alias. Direct host-to-SOC01 communication on VMnet4 will not traverse FW01; endpoint access controls remain necessary. A dedicated management VM or segment may be evaluated later.

## 5. Virtual machine network attachment

In **VM → Settings → Network Adapter**, select **Custom: Specific virtual network** and the appropriate VMnet. Enable **Connect at power on**. When creating FW01, reuse its original NAT adapter and add four additional adapters.

| FW01 virtual NIC | VMnet | Observed guest NIC | pfSense identifier / zone |
|---|---|---|---|
| 1 | VMnet8 | em0 | wan / WAN |
| 2 | VMnet4 | em1 | lan / SOC |
| 3 | VMnet2 | em2 | opt1 / USERS |
| 4 | VMnet3 | em3 | opt2 / DMZ |
| 5 | VMnet5 | em4 | opt3 / RED |

The guest NIC names were observed on this deployment; do not assume they are identical on a rebuilt VM. Compare MAC addresses in VMware and pfSense before assigning interfaces.

| Endpoint | Network | Number of NICs | Status |
|---|---|---:|---|
| WEB01 | VMnet3 | 1 | Deployed |
| WS01 | VMnet2 | 1 | Deployed |
| DC01 | VMnet2 | 1 | Deployed |
| SOC01 | VMnet4 | 1 | Planned |
| RED01 | VMnet5 | 1 | Planned |

Use a single NIC per endpoint to avoid alternate paths around FW01. Do not add a direct NAT or bridged adapter for package installation: authorize the necessary traffic through pfSense instead. The upstream path uses pfSense outbound NAT followed by VMware NAT. DNS and NTP are provided by pfSense for standalone endpoints; WS01 follows DC01 after domain join. RED has no authorized routed access until needed.

## 6. Snapshot and recovery strategy

Take named snapshots at stable milestones, before major configuration changes or security simulations. Prefer a clean guest shutdown for infrastructure baselines to avoid saving live memory and reduce consistency risks. A snapshot is a rollback point dependent on the VM's underlying files, not an independent backup.

To create a snapshot:

1. Shut down the guest cleanly (`sudo shutdown -h now` on WEB01; console option `6) Halt system` on FW01, then power off if required).
2. In Workstation, select the VM and open **VM → Snapshot → Take Snapshot**.
3. Enter a descriptive name and record the configuration state, validation scope and purpose.
4. Verify its presence in **VM → Snapshot → Snapshot Manager**.

| VM | Snapshot name | Purpose |
|---|---|---|
| FW01 | `FW01-01-Network-Firewall-Baseline` | Interface configuration, routing, NAT, DNS, NTP and baseline rules |
| WEB01 | `WEB01-01-Clean-Network-Validated` | Clean Ubuntu installation, static network configuration, Chrony and 9/9 network tests |
| WS01 | `WS01-01-Clean-Security-Network-Validated` | Standalone Windows security baseline and 10/10 network tests |

The three snapshots above were reported created by the operator. Additional proposed recovery points (creation not confirmed): `DC01-02-AD-Security-Telemetry-Validated` and `WS01-02-Domain-Joined-Security-Validated`. Capture both after clean shutdown at the same milestone; use supported AD system-state backup and recovery procedures. The earlier proposed DC01 pre-AD snapshot is unconfirmed. The names above are the agreed naming convention; the Snapshot Manager inventory and actual restore behavior have not been independently verified.

To restore, select the desired snapshot in Snapshot Manager and use **Go To**. Preserve any current changes needed before reverting. A revert may discard later changes to the guest, including logs and configuration; it does not roll back the entire multi-VM environment. For dependent services, notably domain controllers, coordinate recovery with supported guest-level backup and restore procedures instead of treating individual snapshots as sufficient.

Keep independent, access-controlled backups of important configurations outside the VM directories (including pfSense XML exports). Check available disk space and avoid long-lived chains of unnecessary snapshots. Use Snapshot Manager rather than manually deleting delta files. Do not commit VM files, raw backups, or credentials to Git.

## 7. Security considerations

- The four internal networks are distinct Layer 2 segments; pfSense governs inter-segment IPv4 traffic, not direct same-segment communication.
- Host-only networking is not equivalent to an air gap. Host adapters, routing, shared folders, clipboard, drag-and-drop and guest integration features are additional exposure paths.
- Before introducing vulnerable services or simulation VMs, verify host/VPN routes, VMware NAT port forwarding, Windows Internet Connection Sharing and forwarding settings. Ensure lab networks do not overlap existing networks.
- Disable unnecessary shared folders, clipboard and drag-and-drop on simulation endpoints; these restrictions remain to be verified before RED deployment.
- No public inbound exposure is required. Review both VMware NAT and pfSense port-forwarding configuration before enabling simulations.
- Review IPv6 link-local behavior and forwarding separately. The baseline IPv4 tests do not prove IPv6 isolation.

## 8. Verification and remaining work

All four internal VMnets and five FW01 interfaces were reviewed during setup. The management adapter's `.254/24` address was verified. See the [WEB01](../../validation/network-acceptance-tests.md) and [WS01](../../validation/ws01-network-acceptance-tests.md) reports for connectivity and isolation results.

Before RED deployment, verify host routing and integration controls, NAT port forwarding and IPv6. Adjust allocations as operational needs evolve. Snapshot restoration remains untested.

## 9. References

- Broadcom: [Using the Virtual Network Editor in VMware Workstation (KB 339371)](https://knowledge.broadcom.com/external/article/339371/using-the-virtual-network-editor-in-vmwa.html)
- Broadcom: [Create virtual machines in VMware Workstation (KB 315434)](https://knowledge.broadcom.com/external/article/315434/create-virtual-machines-in-vmware-workst.html)
- Broadcom: [Understanding networking types in hosted products (KB 309842)](https://knowledge.broadcom.com/external/article?articleNumber=309842)
- Local design records: [Network architecture](../../architecture/network-topology.md), [IP addressing plan](../../architecture/ip-addressing.md), [Firewall policy](../../architecture/firewall-policy.md).
