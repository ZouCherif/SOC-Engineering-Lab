# IP Addressing Plan

[Project overview](../README.md) · [Network architecture](network-topology.md)

## 1. Addressing strategy

The laboratory reserves the private address block `10.10.0.0/16` as a planning range. Four individual `/24` networks are allocated to the internal security zones; the entire `/16` is not configured as a single subnet or interface.

The design assigns `.1` as the default gateway in each internal zone, uses fixed addresses for infrastructure services, and reserves `.100` for the initial user workstation. The physical host's SOC adapter uses `.254` to avoid a conflict with the firewall.

All internal subnets use `/24` (`255.255.255.0`), with usable addresses `.1`–`.254`.

## 2. Network allocation

| Zone | VMware network | Subnet | Gateway | Broadcast |
|---|---|---|---|---|
| USERS | VMnet2 | 10.10.10.0/24 | 10.10.10.1 | 10.10.10.255 |
| DMZ | VMnet3 | 10.10.20.0/24 | 10.10.20.1 | 10.10.20.255 |
| SOC | VMnet4 | 10.10.30.0/24 | 10.10.30.1 | 10.10.30.255 |
| RED | VMnet5 | 10.10.40.0/24 | 10.10.40.1 | 10.10.40.255 |
| WAN | VMnet8 | 192.168.51.0/24 | 192.168.51.2 | 192.168.51.255 |

The WAN subnet and upstream gateway are supplied by the existing VMware NAT configuration. They are environment-specific and may differ on another host.

## 3. Firewall interface assignments

| Interface description | Internal identifier | NIC | IPv4 address | Assignment |
|---|---|---|---|---|
| WAN | wan | em0 | 192.168.51.128/24 | VMware DHCP; observed lease |
| SOC | lan | em1 | 10.10.30.1/24 | Static |
| USERS | opt1 | em2 | 10.10.10.1/24 | Static |
| DMZ | opt2 | em3 | 10.10.20.1/24 | Static |
| RED | opt3 | em4 | 10.10.40.1/24 | Static |

All five interfaces were reported as `up`. Only WAN uses an upstream gateway. Internal interfaces act as gateways for their respective networks.

The observed WAN lease (`192.168.51.128`) is not a fixed address and may change. Internal addressing remains independent of the WAN lease.

## 4. Endpoint inventory

| Endpoint | Zone | IPv4 address | Default gateway | Status |
|---|---|---|---|---|
| WEB01 | DMZ | 10.10.20.10/24 | 10.10.20.1 | Configured and validated |
| Physical host (VMnet4) | SOC | 10.10.30.254/24 | None on this adapter | Configured |
| WS01 | USERS | 10.10.10.100/24 | 10.10.10.1 | Configured and validated |
| DC01 | USERS | 10.10.10.10/24 | 10.10.10.1 | Configured and validated |
| SOC01 | SOC | 10.10.30.10/24 | 10.10.30.1 | Planned |
| RED01 | RED | 10.10.40.10/24 | 10.10.40.1 | Planned |

Planned endpoint addresses are reservations in this design, not evidence of deployed hosts.

The host retains its normal Internet gateway. See the [VMnet4 address-conflict resolution](../infrastructure/vmware/virtual-networks.md) for the `.254` assignment.

## 5. Address assignment policy

- VMware DHCP remains enabled on VMnet8 for pfSense WAN connectivity.
- VMware DHCP is disabled on VMnet2, VMnet3, VMnet4 and VMnet5.
- WEB01, WS01, DC01 and the management adapter use static IPv4 addresses. Fixed addressing is planned for the remaining infrastructure endpoints.
- A future DHCP service for USERS may be introduced when needed. Its scope must exclude gateway addresses, static hosts and any reserved addresses. No DHCP pool is allocated at this stage.

## 6. DNS and time synchronization

| Endpoint | DNS | NTP / time source | State |
|---|---|---|---|
| WEB01 | 10.10.20.1 | 10.10.20.1 (Chrony) | Validated |
| WS01 | 10.10.10.10 (DC01) | DC01.corp.example.test (domain hierarchy, stratum 4 observed) | Validated |
| DC01 | 10.10.10.10 (self; IPv6 loopback also observed) | 10.10.10.1 (PDC emulator, stratum 3 observed) | Validated |
| SOC01 | 10.10.30.1 | 10.10.30.1 | Planned |
| RED01 | 10.10.40.1 if maintenance access is enabled | 10.10.40.1 if allowed | Planned |

The internal AD namespace is `corp.example.test`. DC01 hosts AD-integrated DNS zones with secure dynamic updates and forwards external queries to FW01 (10.10.10.1), with root-hint fallback disabled. WEB01 continues to use its DMZ gateway for DNS and time. WS01 uses DC01 exclusively for IPv4 DNS and follows domain time. The PDC emulator synchronizes with FW01. See [identity architecture](active-directory.md).

## 7. Verification

The [WEB01](../validation/network-acceptance-tests.md) and [WS01](../validation/ws01-network-acceptance-tests.md) reports record addressing, routing, DNS and NTP evidence. All five FW01 interfaces matched the planned IPv4 addresses; the host VMnet4 address was verified in PowerShell.

Useful verification commands on Linux:

```bash
ip -br addr
ip route
resolvectl status
chronyc -n sources -v
chronyc tracking
```

Useful verification command on the Windows host (PowerShell):

```powershell
Get-NetIPAddress -InterfaceAlias "*VMnet4*" -AddressFamily IPv4
```

Before deploying new endpoints, verify address uniqueness and check for overlapping physical, VPN or virtual network routes. Update this inventory when a reservation becomes a deployed address or when the network plan changes.
