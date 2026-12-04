# Technical reference — Network and endpoint baseline

[Home](../../README.md) · [Network walkthrough](../01-network-infrastructure.md) · [Active Directory walkthrough](../02-active-directory.md) · [Windows reference](windows.md)

This optional appendix consolidates the lab's original configuration records and dated test procedures. Start with the walkthrough; use this page when reproducing a setting or checking evidence. Historical pre-domain tests retain their original scope; the current DNS and time inventory reflects the domain join. Values marked as targets are not independently verified. Do not execute every code block against a running lab.

## Reference index

- [Network Architecture](#ref-network-design)
- [IP Addressing Plan](#ref-addressing)
- [Virtualization Infrastructure — VMware Workstation Pro](#ref-virtualization)
- [FW01 — pfSense Deployment](#ref-firewall-deployment)
- [FW01 — pfSense Configuration](#ref-firewall-services)
- [Firewall Policy & Security Controls](#ref-firewall-policy)
- [WEB01 — Ubuntu Server Deployment](#ref-linux-deployment)
- [WEB01 — Network and Time Synchronization Configuration](#ref-linux-configuration)
- [WS01 — Windows workstation](#ref-workstation)
- [Network Acceptance Test Report](#ref-web-tests)
- [WS01 — Network acceptance tests](#ref-workstation-tests)

---

<a name="ref-network-design"></a>
## Network Architecture

**Baseline:** 29 November 2026 — network and identity baseline operational.

<a name="ref-network-design-1-design-objectives"></a>
### 1. Design objectives

Separate trust zones, centralize routing and filtering, restrict administration and provide consistent DNS and time services. The design must support future telemetry, incident investigation and controlled adversary simulation without bypassing the firewall.

<a name="ref-network-design-2-logical-topology"></a>
### 2. Logical topology

![Network topology](../../assets/diagrams/network-topology.svg)

*Figure 1 — Network topology, including deployed infrastructure and planned endpoints. Logical links represent connectivity, not permission to initiate traffic.*

The four internal security zones are separate virtual Layer 2 segments. Each segment connects to a dedicated pfSense interface. Traffic between these segments must traverse FW01 under the intended single-homed VM design.

| Zone | VMware network | pfSense interface | Purpose |
|---|---|---|---|
| WAN | VMnet8 | em0 (wan) | Upstream connectivity through VMware NAT |
| USERS | VMnet2 | em2 (opt1) | Employee workstations and Active Directory services |
| DMZ | VMnet3 | em3 (opt2) | Application servers and future controlled web security scenarios |
| SOC | VMnet4 | em1 (lan) | Security monitoring and administration |
| RED | VMnet5 | em4 (opt3) | Dedicated adversary simulation environment |

The DMZ is a logical server zone inside the lab. No public exposure or inbound port forwarding is required by the baseline design.

<a name="ref-network-design-3-architecture-decisions"></a>
### 3. Architecture decisions

This lightweight decision register records accepted design choices, their rationale and consequences. Extend it when significant decisions change. Preserve superseded decisions and link to their replacements.

| ID | Decision | Rationale | Trade-off or limitation |
|---|---|---|---|
| ADR-001 | Separate VMware networks instead of a shared internal segment | Establish distinct Layer 2 boundaries without requiring VLAN trunks for the initial build. | Additional virtual NICs are required; VLAN-based segmentation may be evaluated later. |
| ADR-002 | Dedicated pfSense firewall | Centralize inter-zone policy, routing, NAT and firewall logging. | FW01 is a single point of failure; high availability is outside the baseline scope. |
| ADR-003 | VMware NAT on WAN only | Provide Internet connectivity without bridging lab endpoints directly to the physical network. | Double NAT complicates certain protocols; NAT alone is not a security boundary. |
| ADR-004 | Single network adapter per endpoint | Prevent direct NAT or multi-homed paths from bypassing FW01. | Maintenance traffic must be explicitly allowed through the firewall. |
| ADR-005 | No host adapter on USERS, DMZ and RED | Avoid direct attachment of the physical host to these internal segments. | Initial administration of those VMs uses their VMware console. |
| ADR-006 | Host adapter on SOC | Allow the physical host to access the management interface without an additional administration VM. | The physical host and future SOC01 share a segment; their direct traffic does not traverse FW01. A dedicated management workstation or zone is a possible future improvement. |
| ADR-007 | Internal pfSense LAN assignment used for SOC | Place the initial anti-lockout protection on the management segment during setup. | The internal identifier remains `lan`; the displayed description is `SOC`. The anti-lockout rule was subsequently disabled in favor of explicit HTTPS access control. |
| ADR-008 | IPv4-first deployment | Reduce initial configuration complexity and make filtering tests easier to interpret. | IPv6 link-local addresses may still exist; IPv6 isolation must be checked separately. |

<a name="ref-network-design-4-trust-boundaries-and-baseline-security-policy"></a>
### 4. Trust boundaries and baseline security policy

The intended policy denies new inter-zone connections unless explicitly authorized. SOC, USERS and DMZ receive local DNS/NTP and restricted outbound web access; only the designated SOC administration host is permitted firewall HTTPS access. RED and WAN have no authorized new transit traffic in the baseline design, pending final policy audit.

See the [firewall policy](#ref-firewall-policy) for ordered rules, aliases, the flow matrix and exceptions. Same-segment traffic is outside FW01's routed filtering scope.

<a name="ref-network-design-5-internet-access-path"></a>
### 5. Internet access path

For a permitted outbound connection from WEB01, the logical path is:

`WEB01 -> FW01 (DMZ) -> FW01 (WAN / outbound NAT) -> VMware NAT -> Internet`

pfSense translates the internal source address to its WAN address. VMware then translates the traffic through the physical host's upstream connection. This double NAT design is intentional for the laboratory.

No endpoint requires an additional NAT adapter. Outbound NAT provides address translation; firewall rules determine whether a connection is permitted.

<a name="ref-network-design-6-deployment-status"></a>
### 6. Deployment status

FW01, WEB01, WS01 and DC01 are deployed. SOC01 and RED01 are planned. See the [identity architecture](windows.md#ref-identity-design) for DNS, Kerberos and Group Policy. The [IP addressing plan](#ref-addressing) tracks allocation and status; the [WEB01](#ref-web-tests) and [WS01](#ref-workstation-tests) reports record tested flows and evidence.

<a name="ref-network-design-7-security-limitations"></a>
### 7. Security limitations

FW01 is a single point of failure and does not filter intra-segment Layer 2 traffic. The physical host shares SOC with the future SIEM; a separate management zone is a potential improvement. Host-only networking is not an air gap. See [firewall limitations](#ref-firewall-policy) and [VMware isolation checks](#ref-virtualization) for IPv6, egress and host-side risks.

<a name="ref-network-design-8-change-management"></a>
### 8. Change management

The diagram source (`network-topology.drawio`) and its SVG export are maintained under `assets/diagrams/`. Both must be updated when topology or endpoint status changes. Git history and milestone tags preserve previous versions.

Follow the [documentation and change workflow](../../CONTRIBUTING.md) for significant changes, including tests and decision updates.

---

<a name="ref-addressing"></a>
## IP Addressing Plan

<a name="ref-addressing-1-addressing-strategy"></a>
### 1. Addressing strategy

The laboratory reserves the private address block `10.10.0.0/16` as a planning range. Four individual `/24` networks are allocated to the internal security zones; the entire `/16` is not configured as a single subnet or interface.

The design assigns `.1` as the default gateway in each internal zone, uses fixed addresses for infrastructure services, and reserves `.100` for the initial user workstation. The physical host's SOC adapter uses `.254` to avoid a conflict with the firewall.

All internal subnets use `/24` (`255.255.255.0`), with usable addresses `.1`–`.254`.

<a name="ref-addressing-2-network-allocation"></a>
### 2. Network allocation

| Zone | VMware network | Subnet | Gateway | Broadcast |
|---|---|---|---|---|
| USERS | VMnet2 | 10.10.10.0/24 | 10.10.10.1 | 10.10.10.255 |
| DMZ | VMnet3 | 10.10.20.0/24 | 10.10.20.1 | 10.10.20.255 |
| SOC | VMnet4 | 10.10.30.0/24 | 10.10.30.1 | 10.10.30.255 |
| RED | VMnet5 | 10.10.40.0/24 | 10.10.40.1 | 10.10.40.255 |
| WAN | VMnet8 | 192.168.51.0/24 | 192.168.51.2 | 192.168.51.255 |

The WAN subnet and upstream gateway are supplied by the existing VMware NAT configuration. They are environment-specific and may differ on another host.

<a name="ref-addressing-3-firewall-interface-assignments"></a>
### 3. Firewall interface assignments

| Interface description | Internal identifier | NIC | IPv4 address | Assignment |
|---|---|---|---|---|
| WAN | wan | em0 | 192.168.51.128/24 | VMware DHCP; observed lease |
| SOC | lan | em1 | 10.10.30.1/24 | Static |
| USERS | opt1 | em2 | 10.10.10.1/24 | Static |
| DMZ | opt2 | em3 | 10.10.20.1/24 | Static |
| RED | opt3 | em4 | 10.10.40.1/24 | Static |

All five interfaces were reported as `up`. Only WAN uses an upstream gateway. Internal interfaces act as gateways for their respective networks.

The observed WAN lease (`192.168.51.128`) is not a fixed address and may change. Internal addressing remains independent of the WAN lease.

<a name="ref-addressing-4-endpoint-inventory"></a>
### 4. Endpoint inventory

| Endpoint | Zone | IPv4 address | Default gateway | Status |
|---|---|---|---|---|
| WEB01 | DMZ | 10.10.20.10/24 | 10.10.20.1 | Configured and validated |
| Physical host (VMnet4) | SOC | 10.10.30.254/24 | None on this adapter | Configured |
| WS01 | USERS | 10.10.10.100/24 | 10.10.10.1 | Configured and validated |
| DC01 | USERS | 10.10.10.10/24 | 10.10.10.1 | Configured and validated |
| SOC01 | SOC | 10.10.30.10/24 | 10.10.30.1 | Planned |
| RED01 | RED | 10.10.40.10/24 | 10.10.40.1 | Planned |

Planned endpoint addresses are reservations in this design, not evidence of deployed hosts.

The host retains its normal Internet gateway. See the [VMnet4 address-conflict resolution](#ref-virtualization) for the `.254` assignment.

<a name="ref-addressing-5-address-assignment-policy"></a>
### 5. Address assignment policy

- VMware DHCP remains enabled on VMnet8 for pfSense WAN connectivity.
- VMware DHCP is disabled on VMnet2, VMnet3, VMnet4 and VMnet5.
- WEB01, WS01, DC01 and the management adapter use static IPv4 addresses. Fixed addressing is planned for the remaining infrastructure endpoints.
- A future DHCP service for USERS may be introduced when needed. Its scope must exclude gateway addresses, static hosts and any reserved addresses. No DHCP pool is allocated at this stage.

<a name="ref-addressing-6-dns-and-time-synchronization"></a>
### 6. DNS and time synchronization

| Endpoint | DNS | NTP / time source | State |
|---|---|---|---|
| WEB01 | 10.10.20.1 | 10.10.20.1 (Chrony) | Validated |
| WS01 | 10.10.10.10 (DC01) | DC01.corp.example.test (domain hierarchy, stratum 4 observed) | Validated |
| DC01 | 10.10.10.10 (self; IPv6 loopback also observed) | 10.10.10.1 (PDC emulator, stratum 3 observed) | Validated |
| SOC01 | 10.10.30.1 | 10.10.30.1 | Planned |
| RED01 | 10.10.40.1 if maintenance access is enabled | 10.10.40.1 if allowed | Planned |

The internal AD namespace is `corp.example.test`. DC01 hosts AD-integrated DNS zones with secure dynamic updates and forwards external queries to FW01 (10.10.10.1), with root-hint fallback disabled. WEB01 continues to use its DMZ gateway for DNS and time. WS01 uses DC01 exclusively for IPv4 DNS and follows domain time. The PDC emulator synchronizes with FW01. See [identity architecture](windows.md#ref-identity-design).

<a name="ref-addressing-7-verification"></a>
### 7. Verification

The [WEB01](#ref-web-tests) and [WS01](#ref-workstation-tests) reports record addressing, routing, DNS and NTP evidence. All five FW01 interfaces matched the planned IPv4 addresses; the host VMnet4 address was verified in PowerShell.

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

---

<a name="ref-virtualization"></a>
## Virtualization Infrastructure — VMware Workstation Pro

**Baseline:** Phase 1 — 29 November 2026  
**Status:** Virtual networks configured; FW01, WEB01, WS01 and DC01 deployed; SOC01 and RED01 planned.

<a name="ref-virtualization-1-design-objectives"></a>
### 1. Design objectives

VMware Workstation Pro runs the lab on a single Windows physical host. The virtualization layer must provide separate Layer 2 segments, controlled upstream connectivity, predictable resource allocation and recoverable configuration milestones. The hypervisor is not a replacement for the firewall or endpoint security controls.

<a name="ref-virtualization-2-host-capacity-and-resource-allocation"></a>
### 2. Host capacity and resource allocation

The host has 32 GB of RAM and more than 650 GB of free disk space at the start of the project. The CPU model, logical processor count and exact Workstation version are not recorded in this baseline.

| VM | Operating system | vCPU | RAM (GB) | Virtual disk (GB) | Status |
|---|---|---:|---:|---:|---|
| FW01 | pfSense CE | 2 | 2 | 20 | Deployed |
| WEB01 | Ubuntu Server 26.04.1 LTS | 2 | 2 | 40 | Deployed |
| WS01 | Windows 11 Pro 26H2 | 4 | 4* | 80 | Deployed |
| DC01 | Windows Server 2025 | 2* | 4* | 60 | Deployed |
| SOC01 | Ubuntu Server 24.04 LTS | 4 | 8 | 120 | Planned |
| RED01 | Kali Linux | 2 | 2 | 40 | Planned |
| **Target total** | | **16 (target)** | **22** | **360** | |

*RAM target is 4 GB each for WS01/DC01; the operator requested this allocation but the final settings were not independently confirmed. DC01 vCPU allocation is a rebuild target, not a verified current value. The four-VM target uses 12 GB RAM and 200 GB nominal disk capacity. The six-VM target leaves 10 GB of nominal host RAM headroom. These are planning figures, not measured runtime consumption. Hypervisor overhead, host workloads, ISO files, snapshots and log growth require additional capacity.

Use growable virtual disks rather than preallocating their entire capacity. The configured maximum is not the current physical file size; snapshot delta files can grow separately. Monitor memory pressure, host disk space and SIEM indexing load before increasing the number of simultaneously running VMs. The optional dedicated administration VM is not included in this budget.

<a name="ref-virtualization-3-virtual-network-configuration"></a>
### 3. Virtual network configuration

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

<a name="ref-virtualization-4-host-management-adapter"></a>
### 4. Host management adapter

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

<a name="ref-virtualization-5-virtual-machine-network-attachment"></a>
### 5. Virtual machine network attachment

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

<a name="ref-virtualization-6-snapshot-and-recovery-strategy"></a>
### 6. Snapshot and recovery strategy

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

<a name="ref-virtualization-7-security-considerations"></a>
### 7. Security considerations

- The four internal networks are distinct Layer 2 segments; pfSense governs inter-segment IPv4 traffic, not direct same-segment communication.
- Host-only networking is not equivalent to an air gap. Host adapters, routing, shared folders, clipboard, drag-and-drop and guest integration features are additional exposure paths.
- Before introducing vulnerable services or simulation VMs, verify host/VPN routes, VMware NAT port forwarding, Windows Internet Connection Sharing and forwarding settings. Ensure lab networks do not overlap existing networks.
- Disable unnecessary shared folders, clipboard and drag-and-drop on simulation endpoints; these restrictions remain to be verified before RED deployment.
- No public inbound exposure is required. Review both VMware NAT and pfSense port-forwarding configuration before enabling simulations.
- Review IPv6 link-local behavior and forwarding separately. The baseline IPv4 tests do not prove IPv6 isolation.

<a name="ref-virtualization-8-verification-and-remaining-work"></a>
### 8. Verification and remaining work

All four internal VMnets and five FW01 interfaces were reviewed during setup. The management adapter's `.254/24` address was verified. See the [WEB01](#ref-web-tests) and [WS01](#ref-workstation-tests) reports for connectivity and isolation results.

Before RED deployment, verify host routing and integration controls, NAT port forwarding and IPv6. Adjust allocations as operational needs evolve. Snapshot restoration remains untested.

<a name="ref-virtualization-9-references"></a>
### 9. References

- Broadcom: [Using the Virtual Network Editor in VMware Workstation (KB 339371)](https://knowledge.broadcom.com/external/article/339371/using-the-virtual-network-editor-in-vmwa.html)
- Broadcom: [Create virtual machines in VMware Workstation (KB 315434)](https://knowledge.broadcom.com/external/article/315434/create-virtual-machines-in-vmware-workst.html)
- Broadcom: [Understanding networking types in hosted products (KB 309842)](https://knowledge.broadcom.com/external/article?articleNumber=309842)
- Local design records: [Network architecture](#ref-network-design), [IP addressing plan](#ref-addressing), [Firewall policy](#ref-firewall-policy).

---

<a name="ref-firewall-deployment"></a>
## FW01 — pfSense Deployment

**Baseline:** Phase 1 — 25 November 2026  
**Status:** Deployed; all five interfaces operational; selected network flows validated.

<a name="ref-firewall-deployment-1-purpose-and-prerequisites"></a>
### 1. Purpose and prerequisites

FW01 provides stateful IPv4 filtering, routing, outbound NAT, DNS and NTP. Prepare the [VMware networks](#ref-virtualization) and obtain the official AMD64 Netgate Installer ISO. See [architecture decisions](#ref-network-design) for the rationale.

<a name="ref-firewall-deployment-2-virtual-machine-specification"></a>
### 2. Virtual machine specification

| Parameter | Baseline |
|---|---|
| VM name | FW01 |
| Hypervisor | VMware Workstation Pro |
| Guest OS family | FreeBSD 64-bit |
| Firewall edition | pfSense CE |
| Release | Exact installed release not yet recorded |
| vCPU | 2 (one virtual processor, two cores) |
| Memory | 2 GB |
| Virtual disk | 20 GB |
| Virtual NICs | 5 |
| Installation media | AMD64 Netgate Installer ISO |

The initial allocation is intended for routing and firewall services. Reassess memory, CPU and storage before adding Suricata and increasing log volume. Record the installed version from the **System Information** widget on the pfSense dashboard before relying on version-specific behavior.

<a name="ref-firewall-deployment-3-network-preparation"></a>
### 3. Network preparation

Create the virtual networks and resolve the management adapter address conflict before starting the installer, as described in [Virtualization infrastructure](#ref-virtualization). The Windows host management adapter must use `10.10.30.254/24`, with no default gateway on VMnet4.

| Virtual adapter | VMware network | Observed guest NIC | Intended role |
|---|---|---|---|
| 1 | VMnet8 | em0 | WAN |
| 2 | VMnet4 | em1 | SOC (internal LAN assignment) |
| 3 | VMnet2 | em2 | USERS (OPT1) |
| 4 | VMnet3 | em3 | DMZ (OPT2) |
| 5 | VMnet5 | em4 | RED (OPT3) |

Configure each adapter to connect at power on. The guest NIC names above were observed after deployment; on a rebuild, compare the MAC addresses in VMware with those displayed by the installer rather than relying solely on adapter order.

<a name="ref-firewall-deployment-4-installation-procedure"></a>
### 4. Installation procedure

Follow Netgate's [installation walkthrough](https://docs.netgate.com/pfsense/en/latest/install/install-walkthrough.html). Apply these lab-specific settings; installer screens were not retained, so filesystem and partitioning are rebuild targets, not observed values.

1. Boot from the AMD64 installer ISO; the network installer requires outbound access via VMnet8.
2. Assign WAN to VMnet8 with IPv4 DHCP; do not configure VLAN tagging.
3. Assign initial LAN to VMnet4, use `10.10.30.1/24` and disable LAN DHCP. Assign OPT interfaces after installation.
4. Select pfSense CE and an available stable release. Use the 20 GB disk; UFS and installer-managed GPT (where offered) were proposed. ZFS is an alternative if resource and recovery requirements warrant it.
5. Reboot and disconnect the ISO.

If the installer cannot reach Netgate, verify VMnet8 NAT/DHCP, adapter connectivity and WAN NIC assignment. Do not bypass FW01 by attaching lab endpoints to NAT.

<a name="ref-firewall-deployment-5-first-boot-and-management-access"></a>
### 5. First boot and management access

At the pfSense console, verify the WAN and LAN assignments. The initial LAN assignment is deliberately placed on the SOC segment. If its address is not `10.10.30.1/24`, use console option **2 — Set interface(s) IP address** to configure it, without an upstream gateway or DHCP server on the SOC interface. Retain HTTPS for management.

From the physical host, open `https://10.10.30.1`. Verify that the address corresponds to the local lab firewall before accepting the initial self-signed certificate warning. Use the initial administrative credentials according to the installed release's instructions and replace the default password immediately. Never store the password in Git.

The LAN assignment initially benefits from pfSense's anti-lockout protection. Once an explicit source-restricted administration rule is in place and working, disable anti-lockout and the broad factory LAN rules. The internal assignment stays `lan` even after its displayed description changes to `SOC`.

Continue with [Firewall configuration](#ref-firewall-services) for the Setup Wizard, additional interfaces and services. The [firewall policy](#ref-firewall-policy) records the final baseline rules and their order.

<a name="ref-firewall-deployment-6-deployment-verification"></a>
### 6. Deployment verification

The GUI is reachable, WAN DHCP was observed, and all five interfaces matched the [IP addressing plan](#ref-addressing). See the [acceptance report](#ref-web-tests) and [snapshot inventory](#ref-virtualization).

Record the exact installed pfSense release, boot mode and filesystem; confirm the independent XML backup and test recovery before claiming backup readiness.

<a name="ref-firewall-deployment-7-references"></a>
### 7. References

- Netgate — [Netgate Installer](https://docs.netgate.com/pfsense/en/latest/install/netinstaller.html)
- Netgate — [Download installation media](https://docs.netgate.com/pfsense/en/latest/install/download-installer-image.html)
- Netgate — [Installation walkthrough](https://docs.netgate.com/pfsense/en/latest/install/install-walkthrough.html)
- Netgate — [UFS installation](https://docs.netgate.com/pfsense/en/latest/install/install-ufs.html)
- Netgate — [Installation troubleshooting](https://docs.netgate.com/pfsense/en/latest/troubleshooting/installation.html)
- Netgate — [Console menu](https://docs.netgate.com/pfsense/en/latest/config/console-menu.html)

---

<a name="ref-firewall-services"></a>
## FW01 — pfSense Configuration

**Baseline:** Phase 1 — 25 November 2026  
**Status:** IPv4 interfaces, outbound NAT and baseline filtering configured; selected DMZ and management flows validated.

<a name="ref-firewall-services-1-scope"></a>
### 1. Scope

Configure FW01's interfaces, NAT, DNS, NTP and restricted management. Values not captured from the GUI are marked as rebuild targets. The [firewall policy](#ref-firewall-policy) is the authoritative rule inventory.

<a name="ref-firewall-services-2-initial-system-settings"></a>
### 2. Initial system settings

Run **System > Setup Wizard** (or configure the corresponding settings manually). Use the following agreed settings for a rebuild.

| Setting | Target value |
|---|---|
| Hostname | `fw01` |
| Domain | `corp.example.test` |
| System DNS servers | `1.1.1.1`, `9.9.9.9` |
| DNS server override from WAN DHCP | Disabled |
| Time zone | `Europe/Paris` |
| Initial upstream NTP pool | `2.pfsense.pool.ntp.org` |
| WAN type | DHCP |
| WAN block RFC1918 private networks | Disabled |
| WAN block bogon networks | Enabled |
| LAN IPv4 | `10.10.30.1/24` |
| Management protocol | HTTPS, TCP 443 |
| Administrative password | Strong, unique; never recorded here |

WAN is deliberately connected to VMware's private NAT network. Disable the automatic WAN RFC1918 block to accommodate that upstream design; this is not a general inbound pass rule. WAN remains subject to the firewall policy. Keep SSH disabled unless a specific management requirement justifies enabling it.

The DNS server entries in System > General Setup are not the DNS Resolver's upstream servers when Unbound runs in recursive mode. Record exact system settings, including NTP pools and SSH status, from the GUI before treating all target values as verified.

<a name="ref-firewall-services-3-interface-assignments-and-ipv4-configuration"></a>
### 3. Interface assignments and IPv4 configuration

Open **Interfaces > Assignments**. Preserve WAN and the internal LAN assignment; add OPT1, OPT2 and OPT3 for the other virtual NICs. Rename descriptions to SOC, USERS, DMZ and RED.

| Description | Internal ID | NIC | VMware network | IPv4 address | Upstream gateway |
|---|---|---|---|---|---|
| WAN | wan | em0 | VMnet8 | DHCP; observed 192.168.51.128/24 | DHCP; observed 192.168.51.2 |
| SOC | lan | em1 | VMnet4 | 10.10.30.1/24 | None |
| USERS | opt1 | em2 | VMnet2 | 10.10.10.1/24 | None |
| DMZ | opt2 | em3 | VMnet3 | 10.10.20.1/24 | None |
| RED | opt3 | em4 | VMnet5 | 10.10.40.1/24 | None |

For each internal interface:

- Enable the interface and select **Static IPv4** with prefix length 24.
- Use **None** for IPv6 configuration in the IPv4-first baseline.
- Set no IPv4 upstream gateway: FW01 is the gateway for the attached subnet.
- Leave MAC overrides, MTU and MSS at defaults unless a documented requirement exists.
- Do not enable the private-network or bogon block options on internal interfaces.
- Save and apply changes. Verify **Status > Interfaces**.

All five interfaces were observed up, using the specified IPv4 addresses and MTU 1500, with no reported interface errors. IPv6 link-local addresses (`fe80::/10`) remained visible. Their presence does not prove IPv6 Internet access or isolation; review IPv6 forwarding and filtering separately.

VMware DHCP is disabled on the four internal segments. The baseline uses static endpoint addressing, not an internal DHCP pool. Verify that no pfSense DHCPv4 scope remains enabled inadvertently before adding endpoints.

<a name="ref-firewall-services-troubleshooting-disabling-ipv6-on-the-original-lan"></a>
#### Troubleshooting: disabling IPv6 on the original LAN

When saving the new SOC description and changing IPv6 Configuration Type to None, pfSense rejected the change because the DHCPv6 server and Router Advertisements were still active on that interface. Both services depended on an IPv6 configuration that the new settings would remove.

Resolution:

1. Open **Services > DHCPv6 Server**, select the original LAN/SOC tab, disable the DHCPv6 service and save.
2. Open **Services > Router Advertisement**, select the same interface, choose Disabled for Router Mode and save. The exact menu placement may vary with release.
3. Return to the interface settings, set IPv6 Configuration Type to None and apply the change.

The interface configuration was subsequently saved and all five interfaces were reported active. This resolved a service dependency rather than a problem with the SOC naming convention.

<a name="ref-firewall-services-4-outbound-nat-and-routing"></a>
### 4. Outbound NAT and routing

Under **Firewall > NAT > Outbound**, retain **Automatic outbound NAT rule generation**. The observed automatic rules cover the four internal IPv4 networks through WAN; a generated IPsec-related UDP 500 rule preserves source ports, alongside general outbound translation.

Outbound traffic follows this path:

`Endpoint -> FW01 ingress interface -> firewall policy -> WAN outbound NAT -> VMware NAT -> Internet`

FW01 translates a permitted internal source to its WAN address; VMware supplies the second NAT layer. Translation does not grant permission: RED remains subject to default deny unless explicitly authorized. No direct NAT adapter is attached to WEB01.

Do not add inbound port forwards for the baseline. Audit WAN, RED, Floating rules, port forwards and the host's VMware NAT settings before deploying simulation services; that final audit has not yet been evidenced.

<a name="ref-firewall-services-5-dns-resolver"></a>
### 5. DNS Resolver

In **Services > DNS Resolver > General Settings**, the rebuild target is:

| Setting | Value |
|---|---|
| Enable DNS Resolver (Unbound) | Enabled |
| Listen port | 53 |
| Network interfaces | All |
| Outgoing network interfaces | All |
| DNS Query Forwarding | Disabled (recursive mode) |

With this configuration, Unbound resolves client queries using the DNS hierarchy rather than relying on the forwarding server list. Interface pass rules restrict clients to DNS on their own gateway (TCP/UDP 53). Review resolver access controls and listener scope if the topology changes; the WAN-facing listener must not be publicly reachable.

Verify DNS through NET-003 and direct external UDP DNS blocking through NET-008 in the [acceptance report](#ref-web-tests).

<a name="ref-firewall-services-6-ntp-service"></a>
### 6. NTP service

The baseline uses pfSense as an internal time source to support later correlation of distributed security events. In **Services > NTP**, verify upstream sources, listener configuration and daemon status. The intended upstream pool entries are `0.pfsense.pool.ntp.org`, `1.pfsense.pool.ntp.org` and `2.pfsense.pool.ntp.org`; use the actual configured entries when auditing the firewall. Leaving the interface selector empty uses the default all-interface behavior, subject to access policy and firewall rules. Do not expose an unrestricted NTP service to WAN.

Local NTP is permitted on UDP 123 from SOC, USERS and DMZ to their own firewall addresses. RED is not authorized in the initial design.

Verification:

- **Status > Services:** confirm that `ntpd` is running.
- **Status > NTP:** verify a selected upstream peer and synchronization health.
- From the Windows management host, test without changing its system clock:

```powershell
w32tm /stripchart /computer:10.10.30.1 /dataonly /samples:5
```

- From WEB01, verify the configured Chrony source:

```bash
chronyc -n sources -v
chronyc tracking
```

The Windows NTP check was reported working; WEB01 synchronization is documented in NET-005 in the [acceptance report](#ref-web-tests). WS01 now follows the Active Directory time hierarchy; the original standalone test is historical.

<a name="ref-firewall-services-7-management-hardening-and-firewall-rules"></a>
### 7. Management hardening and firewall rules

The `SOC_ADMIN` alias identifies the physical host management adapter (`10.10.30.254`). Under **Firewall > Rules > SOC**, the explicit rule `SOC-01 Allow firewall administration` permits only that source to the SOC interface on TCP 443, with logging.

Apply the complete rule set from [Firewall Policy & Security Controls](#ref-firewall-policy): six SOC rules, five USERS rules and five DMZ rules. The document also defines aliases, exact rule order, logging and the intended WAN/RED default-deny policy. Do not maintain a second independent copy of the rule inventory here.

Disable the broad factory LAN IPv4/IPv6 pass rules once the replacements are active. Under **System > Advanced > Admin Access**, disable the webConfigurator anti-lockout rule only after verifying the explicit HTTPS management rule. Test a fresh HTTPS session from the trusted management host. The firewall log subsequently showed SOC-01 passing management traffic.

The IP restriction is not a substitute for authentication. Keep management credentials protected, plan trusted TLS certificates and verify that unnecessary administrative services remain disabled. Direct same-segment traffic between the management host and future SOC01 does not traverse FW01.

If management access is lost, use the VMware console. Console option 2 can restore the LAN address and anti-lockout protection; configuration history or a known-good backup may also be used. Reapply the restrictive management policy after recovery. Inspect existing states when testing rule changes, as existing sessions can survive a ruleset update.

<a name="ref-firewall-services-8-verification"></a>
### 8. Verification

Verify **Status > Interfaces** (all five reported up), automatic outbound NAT (four subnets observed), and the firewall log after opening a fresh management session. Run the [network acceptance tests](#ref-web-tests) from the endpoints for service access and policy enforcement.

Use **Diagnostics > Ping** and **Diagnostics > DNS Lookup** for firewall-originated connectivity. These do not validate client transit traffic. The baseline does not permit general endpoint ICMP. Selected USERS flows are validated in the [WS01 report](#ref-workstation-tests). Additional USERS, SOC01, RED, WAN and IPv6 validation remains pending.

<a name="ref-firewall-services-9-backup-and-recovery"></a>
### 9. Backup and recovery

Before major changes, export the configuration from **Diagnostics > Backup & Restore**, selecting the complete configuration and encrypting it where appropriate. Store the export outside the repository, with restricted access and a separately protected encryption password. A raw XML file may include secrets and must not be published.

The operator reported creating the VMware snapshot `FW01-01-Network-Firewall-Baseline`. Its restore behavior has not been tested. Independent XML backup creation remains to be confirmed; a snapshot is not a substitute for it. Record backup dates, verify recovery procedures and update the configuration record with each meaningful change.

<a name="ref-firewall-services-10-references"></a>
### 10. References

- Netgate — [Setup Wizard](https://docs.netgate.com/pfsense/en/latest/config/setup-wizard.html)
- Netgate — [Interface configuration](https://docs.netgate.com/pfsense/en/latest/config/interface-configuration.html)
- Netgate — [Outbound NAT](https://docs.netgate.com/pfsense/en/latest/nat/outbound.html)
- Netgate — [DNS Resolver configuration](https://docs.netgate.com/pfsense/en/latest/services/dns/resolver-config.html)
- Netgate — [NTP server configuration](https://docs.netgate.com/pfsense/en/latest/services/ntpd/server.html)
- Netgate — [Console menu](https://docs.netgate.com/pfsense/en/latest/config/console-menu.html)
- Netgate — [Configuration backups](https://docs.netgate.com/pfsense/en/latest/backup/configuration.html)
- Netgate — [Restoring from backups](https://docs.netgate.com/pfsense/en/latest/backup/restore.html)

---

<a name="ref-firewall-policy"></a>
## Firewall Policy & Security Controls

**Baseline:** Phase 1 — 25 November 2026  
**Status:** Implemented on FW01; selected DMZ and management flows validated.

<a name="ref-firewall-policy-1-security-objectives-and-scope"></a>
### 1. Security objectives and scope

FW01 (pfSense CE) is the central IPv4 routing and filtering boundary between the USERS, DMZ, SOC, RED and WAN networks. The initial policy provides the minimum services required to deploy and maintain endpoints while denying unnecessary routed connections. It is not intended to provide complete endpoint isolation or application-layer egress control.

The baseline contains 16 enabled custom interface rules: six on SOC, five on USERS and five on DMZ. Disabled factory rules, generated system rules, implicit default-deny rules and NAT rules are not included in this count. Wazuh collection, Active Directory cross-zone access and controlled simulation exceptions are not yet configured.

<a name="ref-firewall-policy-2-filtering-model"></a>
### 2. Filtering model

The policy uses inbound, stateful filtering on the source zone's interface. For a new connection, the first matching rule on the interface tab determines its disposition, subject to earlier system, floating or interface-group rules. Return traffic for an established permitted connection is handled by the state table. Unmatched traffic is denied by the default policy.

The ordering is intentional:

1. Permit narrowly scoped administration and infrastructure services.
2. Deny other access to firewall-owned addresses.
3. Deny access to RFC1918 destination networks.
4. Permit outbound TCP 80/443 for maintenance and web access.
5. Leave other traffic to the implicit default deny.

A future inter-zone exception must be placed before the relevant deny rule on the initiating interface. No reverse pass rule is required solely for stateful return traffic.

<a name="ref-firewall-policy-3-firewall-aliases"></a>
### 3. Firewall aliases

| Alias | Type | Members | Purpose |
|---|---|---|---|
| `PRIVATE_NETWORKS` | Network | `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | Deny routed access to RFC1918 destinations, including the lab zones and VMware's upstream private network. |
| `SOC_ADMIN` | Host(s) | `10.10.30.254` | Identify the physical host's designated management adapter. |
| `WEB_PORTS` | Port(s) | `80`, `443` | Reuse the HTTP/HTTPS destination port set. |

Aliases centralize address and port definitions, reducing duplication and simplifying policy reviews. `SOC_ADMIN` is an IP-based restriction, not a substitute for authentication or a dedicated management network. `PRIVATE_NETWORKS` is not a comprehensive list of locally reachable destinations.

<a name="ref-firewall-policy-4-configured-interface-rules"></a>
### 4. Configured interface rules

The following tables record the active custom rules in evaluation order, using their pfSense descriptions as stable documentation identifiers. All use IPv4, unrestricted source ports where applicable, and normal routing (default gateway selection). `Any` in the destination-port column means unrestricted or not applicable for the selected protocol. Logging refers to the per-rule option, not to all system logging.

<a name="ref-firewall-policy-41-soc--vmnet4--em1-lan"></a>
#### 4.1 SOC — VMnet4 / em1 (lan)

Gateway: `10.10.30.1/24`. This is the management and future security monitoring network.

| ID / description | Action | Protocol | Source | Destination | Destination port | Log |
|---|---|---|---|---|---|---|
| SOC-01 Allow firewall administration | Pass | TCP | SOC_ADMIN | SOC address | 443 | Yes |
| SOC-02 Allow DNS resolution | Pass | TCP/UDP | SOC subnets | SOC address | 53 | No |
| SOC-03 Allow NTP synchronization | Pass | UDP | SOC subnets | SOC address | 123 | No |
| SOC-04 Block unauthorized firewall access | Block | Any | SOC subnets | This Firewall (self) | Any | Yes |
| SOC-05 Block private network access | Block | Any | SOC subnets | PRIVATE_NETWORKS | Any | Yes |
| SOC-06 Allow outbound web traffic | Pass | TCP | SOC subnets | Any | WEB_PORTS | No |

SOC-01 authorizes HTTPS administration from the designated host. SOC-02 and SOC-03 permit the local resolver and time service. SOC-04 prevents other routed or local IP access to firewall services not explicitly permitted above it. SOC-05 precedes SOC-06 so the broad web-port allowance cannot authorize connections to RFC1918 destinations.

The factory IPv4 and IPv6 LAN-to-any rules were disabled. The anti-lockout rule was disabled after the explicit administrative rule was created. Access from the administration host was subsequently observed in the firewall log. The negative administration test from SOC01 is pending because that endpoint is not yet deployed.

<a name="ref-firewall-policy-42-users--vmnet2--em2-opt1"></a>
#### 4.2 USERS — VMnet2 / em2 (opt1)

Gateway: `10.10.10.1/24`. This zone contains WS01 and DC01.

| ID / description | Action | Protocol | Source | Destination | Destination port | Log |
|---|---|---|---|---|---|---|
| USERS-01 Allow DNS resolution | Pass | TCP/UDP | USERS subnets | USERS address | 53 | No |
| USERS-02 Allow NTP synchronization | Pass | UDP | USERS subnets | USERS address | 123 | No |
| USERS-03 Block unauthorized firewall access | Block | Any | USERS subnets | This Firewall (self) | Any | Yes |
| USERS-04 Block private network access | Block | Any | USERS subnets | PRIVATE_NETWORKS | Any | Yes |
| USERS-05 Allow outbound web traffic | Pass | TCP | USERS subnets | Any | WEB_PORTS | No |

WS01 initially used pfSense for DNS and NTP; after domain join it uses DC01 (10.10.10.10) for both. DC01 forwards external DNS and synchronizes its PDC clock with the USERS gateway. Connections between domain members on VMnet2 do not traverse FW01; no new firewall rule was required. See [identity architecture](windows.md#ref-identity-design).

<a name="ref-firewall-policy-43-dmz--vmnet3--em3-opt2"></a>
#### 4.3 DMZ — VMnet3 / em3 (opt2)

Gateway: `10.10.20.1/24`. This zone contains WEB01, an application server without public exposure in the baseline.

| ID / description | Action | Protocol | Source | Destination | Destination port | Log |
|---|---|---|---|---|---|---|
| DMZ-01 Allow DNS resolution | Pass | TCP/UDP | DMZ subnets | DMZ address | 53 | No |
| DMZ-02 Allow NTP synchronization | Pass | UDP | DMZ subnets | DMZ address | 123 | No |
| DMZ-03 Block unauthorized firewall access | Block | Any | DMZ subnets | This Firewall (self) | Any | Yes |
| DMZ-04 Block private network access | Block | Any | DMZ subnets | PRIVATE_NETWORKS | Any | Yes |
| DMZ-05 Allow outbound web traffic | Pass | TCP | DMZ subnets | Any | WEB_PORTS | No |

WEB01 can install packages and synchronize with internal infrastructure services while its new connections to other private networks are denied. Application-specific and telemetry exceptions will be introduced as the project evolves. Outbound web access should be reviewed before vulnerable services are deployed.

<a name="ref-firewall-policy-44-red-and-wan"></a>
#### 4.4 RED and WAN

The intended baseline is to leave RED without user-defined pass rules and WAN without unsolicited inbound service exposure or port forwards. RED will receive temporary maintenance and narrowly scoped simulation permissions only when required. Automatic NAT coverage of RED does not grant it Internet access.

The final audit of RED, WAN, Floating rules and port-forward configuration is still pending in the available evidence. These are policy requirements, not independently verified configurations. No inbound service publication is required at this stage.

<a name="ref-firewall-policy-5-baseline-flow-matrix"></a>
### 5. Baseline flow matrix

This matrix describes intended new IPv4 connections through FW01, not every possible Layer 2 or system-generated flow. `Allow` is limited to the specified service and source conditions; `Deny` means no permission in the baseline. RED and WAN policy checks remain pending.

| Flow / destination | Protocol / port | SOC | USERS | DMZ | RED |
|---|---|---|---|---|---|
| HTTPS to own firewall interface | TCP 443 | SOC_ADMIN only | Deny | Deny | Deny |
| DNS to own firewall interface | TCP/UDP 53 | Allow | Allow | Allow | Deny |
| NTP to own firewall interface | UDP 123 | Allow | Allow | Allow | Deny |
| Other firewall services | Any | Deny | Deny | Deny | Deny |
| Other internal zones | Any | Deny | Deny | Deny | Deny |
| Other RFC1918 destinations | Any | Deny | Deny | Deny | Deny |
| Outbound web to remaining destinations | TCP 80/443 | Allow | Allow | Allow | Deny |
| Direct external DNS on port 53 | TCP/UDP 53 | Deny | Deny | Deny | Deny |
| Direct external NTP | UDP 123 | Deny | Deny | Deny | Deny |
| Other new routed traffic | Any | Deny | Deny | Deny | Deny |

Unsolicited inbound WAN connections to internal endpoints are denied by design. The matrix excludes traffic originated by FW01 itself (e.g., recursive DNS, upstream NTP and firewall maintenance) and stateful responses. Same-segment traffic is outside the routed firewall's enforcement scope.

<a name="ref-firewall-policy-6-nat-and-infrastructure-services"></a>
### 6. NAT and infrastructure services

Automatic outbound NAT covers the four internal IPv4 subnets. DNS and NTP are permitted to each authorized zone's gateway. NAT and service settings are recorded in [FW01 configuration](#ref-firewall-services). Translation does not grant permission.

<a name="ref-firewall-policy-7-validation"></a>
### 7. Validation

The [network acceptance report](#ref-web-tests) contains the authoritative test procedures, results and firewall event timeline.

| Control | Test / evidence |
|---|---|
| SOC-01 — authorized administration | E04, supporting management pass event |
| DMZ-01 — local DNS | NET-003 |
| DMZ-02 — local NTP | NET-005 |
| DMZ-05 — outbound HTTPS | NET-004 |
| DMZ-03 — unauthorized firewall management | NET-006 |
| DMZ-04 — private network blocking | NET-007 |
| Implicit IPv4 default deny | NET-008 |
| Firewall log attribution | NET-009 |

The [WS01 acceptance report](#ref-workstation-tests) also confirms behavior consistent with USERS-01 (DNS), USERS-02 (NTP), USERS-05 (HTTPS), and logged blocks by USERS-03 (management), USERS-04 (DMZ/SOC) and the implicit default deny (external UDP DNS). The tests apply to selected WEB01, WS01 and management flows. The negative administration check from a second SOC endpoint and full RED/WAN/IPv6 validation remain pending. See [WEB01 configuration](#ref-linux-configuration) for the unexpected TCP 4460 traffic investigation.

<a name="ref-firewall-policy-8-security-limitations-and-planned-improvements"></a>
### 8. Security limitations and planned improvements

- **Local destinations:** RFC1918 coverage is incomplete as a general isolation boundary. Review host routes, VPN routes, shared-address space, IPv6 and other locally reachable destinations before vulnerable services or adversary simulations are enabled.
- **Layer 2 visibility:** pfSense cannot enforce direct same-segment communication. The host adapter and SOC01 will share VMnet4; endpoint firewalls and a dedicated management segment or workstation can improve separation.
- **Application-layer control:** TCP 80/443 permissions are not domain or application allowlists. HTTPS can carry DNS-over-HTTPS or other tunneled traffic. The observed UDP DNS block does not prove all external DNS mechanisms are blocked.
- **IPv6:** disabling IPv6 configuration on interfaces does not eliminate link-local traffic. Validate routed IPv6 policy and endpoint controls separately.
- **Administration:** IP-based source restriction must be combined with strong credentials and secure management transport. A same-segment attacker could potentially spoof a trusted IP. Verify that SSH and other unintended management services remain unavailable.
- **Existing states:** policy changes may not immediately invalidate established connections; inspect and selectively clear affected states when testing changes.
- **Telemetry:** selected blocks and administrative access are logged; DNS, NTP and web pass rules are not explicitly logged. No SIEM ingestion or comprehensive traffic recording is claimed yet.
- **Availability:** FW01 is a single point of failure. High availability is outside the baseline.

<a name="ref-firewall-policy-9-change-control-and-recovery"></a>
### 9. Change control and recovery

For each new permitted flow, record its source, destination, protocol, port, purpose, duration (if temporary), rule placement and expected tests. Prefer exact endpoint aliases and required ports over broad zone-to-zone permissions. Enable logging where it provides useful evidence, considering noise and storage costs.

Before modifying management access or applying substantial changes, preserve a local pfSense configuration backup. Keep raw XML, credentials and other sensitive exports outside the public repository. See [VMware recovery strategy](#ref-virtualization) for the baseline snapshot and its limitations.

After a change, test both the newly authorized path and related paths that must remain blocked. Confirm the matching rule in firewall logs when applicable. Update this document, the acceptance report and relevant architecture records in the same Git change. Revisit temporary allowances and remove them when the task is complete.

<a name="ref-firewall-policy-10-references"></a>
### 10. References

- Netgate — [Firewall fundamentals](https://docs.netgate.com/pfsense/en/latest/firewall/fundamentals.html)
- Netgate — [Rule methodology](https://docs.netgate.com/pfsense/en/latest/firewall/rule-methodology.html)
- Netgate — [Firewall rule best practices](https://docs.netgate.com/pfsense/en/latest/firewall/best-practices.html)
- Netgate — [Configuring firewall rules](https://docs.netgate.com/pfsense/en/latest/firewall/configure.html)
- Netgate — [Alias configuration](https://docs.netgate.com/pfsense/en/latest/firewall/aliases-config.html)
- Netgate — [Outbound NAT](https://docs.netgate.com/pfsense/en/latest/nat/outbound.html)
- Netgate — [Troubleshooting firewall rules](https://docs.netgate.com/pfsense/en/latest/troubleshooting/firewall.html)

---

<a name="ref-linux-deployment"></a>
## WEB01 — Ubuntu Server Deployment

**Baseline:** Phase 1 — 25 November 2026  
**Status:** Deployed; network acceptance tests passed (9/9).

<a name="ref-linux-deployment-1-purpose-and-scope"></a>
### 1. Purpose and scope

WEB01 represents an enterprise application server in the DMZ. Its initial role is to validate routing, DNS, time synchronization, controlled outbound connectivity and firewall isolation before introducing application services and security agents.

Ubuntu Server was chosen to provide a lightweight, headless Linux environment. Nginx, Auditd, Wazuh and intentionally vulnerable applications are future additions, not part of this baseline. No inbound public exposure is required.

<a name="ref-linux-deployment-2-virtual-machine-specification"></a>
### 2. Virtual machine specification

| Parameter | Value |
|---|---|
| VM name | WEB01 |
| Hypervisor | VMware Workstation Pro |
| Guest OS | Ubuntu Server 26.04.1 LTS (Resolute Raccoon) |
| Architecture | x86-64 |
| vCPU allocation | 2 |
| RAM allocation | 2 GB |
| Nominal disk capacity | 40 GB, growable disk planned |
| Network adapters | One |
| Network | VMnet3 — DMZ |
| Guest interface | ens33 |

Resource values follow the agreed virtualization baseline; the exact disk provisioning and partition layout have not been independently inspected. The originally planned Ubuntu 24.04 LTS was replaced by the installed Ubuntu 26.04.1 LTS, as identified from `/etc/os-release`. This change requires future agent compatibility checks. SOC01 remains planned on Ubuntu 24.04 LTS.

<a name="ref-linux-deployment-3-installation-procedure"></a>
### 3. Installation procedure

Follow Canonical's [Ubuntu Server installation guide](https://ubuntu.com/tutorials/install-ubuntu-server) using official AMD64 media and verify its checksum. Create the VM with the specification above and connect its single adapter to VMnet3 before booting. FW01 must be operational.

Lab-specific installer choices (rebuild targets where the exact selections were not captured):

| Setting | Rebuild target |
|---|---|
| Hostname | web01 |
| Storage | Entire virtual disk, without LVM or disk encryption |
| Local administration | Dedicated account with unique password |
| OpenSSH server | Not selected initially; console administration |
| Optional packages | No additional snaps or Ubuntu Pro selection |

The storage and administration choices are lab simplifications, not production hardening recommendations. Verify actual disk layout and listening services. Reboot from the virtual disk and disconnect the ISO.

<a name="ref-linux-deployment-4-static-network-configuration-during-installation"></a>
### 4. Static network configuration during installation

VMware DHCP is disabled on VMnet3. Configure the detected interface using **Edit IPv4 → Manual** rather than connecting the VM to another network.

| Installer field | Value |
|---|---|
| IPv4 method | Manual |
| Subnet | 10.10.20.0/24 |
| Address | 10.10.20.10 |
| Gateway | 10.10.20.1 |
| Name servers | 10.10.20.1 |
| Search domains | corp.example.test |

The DNS search suffix is a planned namespace; Active Directory is not deployed yet. IPv4 is the baseline protocol. Any IPv6 link-local behavior requires separate validation.

FW01 must be running and its DMZ DNS and HTTP/HTTPS rules must be active for package downloads. The installation and maintenance path is WEB01 → FW01 → VMware NAT → Internet. The firewall does not require inbound port forwarding.

<a name="ref-linux-deployment-5-post-installation-checks-and-packages"></a>
### 5. Post-installation checks and packages

Run from the VMware console:

```bash
cat /etc/os-release
hostnamectl
ip -br addr
ip route
resolvectl status
sudo apt update
sudo apt upgrade -y
sudo apt install -y curl dnsutils
```

The release was verified in console output. Package commands are for reproduction; the full package inventory was not captured. See the [acceptance report](#ref-web-tests) for observed connectivity.

For network configuration and time synchronization, see [WEB01 configuration](#ref-linux-configuration). For the firewall rules, see [Firewall policy](#ref-firewall-policy).

<a name="ref-linux-deployment-6-recovery-milestone"></a>
### 6. Recovery milestone

The WEB01 clean-network snapshot is recorded in the [snapshot inventory](#ref-virtualization). Run the [acceptance tests](#ref-web-tests) after configuration and before introducing additional services.

<a name="ref-linux-deployment-7-references"></a>
### 7. References

- Canonical: [Install Ubuntu Server](https://ubuntu.com/tutorials/install-ubuntu-server)
- Canonical: [Ubuntu 26.04 LTS release notes](https://documentation.ubuntu.com/release-notes/26.04/)
- Local design records: [IP addressing](#ref-addressing), [Firewall policy](#ref-firewall-policy).

---

<a name="ref-linux-configuration"></a>
## WEB01 — Network and Time Synchronization Configuration

**Baseline:** Phase 1 — 25 November 2026  
**Status:** Static network connectivity, local time synchronization and selected DMZ security controls validated.

<a name="ref-linux-configuration-1-configuration-objectives"></a>
### 1. Configuration objectives

Use FW01 as the only routed path from WEB01, allow essential maintenance traffic and establish an accurate time source for future log correlation. Do not introduce security agents or application services until the network baseline is validated.

<a name="ref-linux-configuration-2-network-settings"></a>
### 2. Network settings

| Parameter | Value |
|---|---|
| Interface | ens33 |
| IPv4 address | 10.10.20.10/24 |
| Default route | via 10.10.20.1 |
| DNS resolver | 10.10.20.1 |
| DNS search suffix | corp.example.test |
| DHCP | Disabled (static configuration) |
| Virtual segment | VMnet3 (DMZ) |

The network was configured in the Ubuntu installer. The exact generated Netplan YAML has not been collected. For a rebuild, the following is an equivalent example, not a copy of the deployed file:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens33:
      dhcp4: false
      dhcp6: false
      addresses:
        - 10.10.20.10/24
      routes:
        - to: default
          via: 10.10.20.1
      nameservers:
        addresses: [10.10.20.1]
        search: [corp.example.test]
```

Inspect `sudo netplan get` before making changes. If rebuilding manually, adapt the existing configuration instead of creating conflicting definitions; use `sudo netplan try` from the VMware console before applying persistent changes. Disabling DHCPv6 alone does not disable IPv6 or router advertisements.

<a name="ref-linux-configuration-3-dns-and-outbound-connectivity"></a>
### 3. DNS and outbound connectivity

WEB01 uses FW01 for DNS and routed maintenance traffic (DMZ-01 and DMZ-05). Verify addressing, routing, DNS and HTTPS with NET-001–NET-004 in the [acceptance report](#ref-web-tests). ICMP is not explicitly permitted in the baseline.

<a name="ref-linux-configuration-4-internal-ntp-with-chrony"></a>
### 4. Internal NTP with Chrony

Accurate timestamps are important for future incident timelines and correlation across firewall, endpoint and application logs. WEB01 uses Chrony and FW01's DMZ interface (`10.10.20.1`) as its NTP reference. DMZ-02 permits UDP 123 to that address.

<a name="ref-linux-configuration-configuration-procedure"></a>
#### Configuration procedure

Check the service and existing sources:

```bash
systemctl status chrony --no-pager
sudo ls -l /etc/chrony/sources.d/
```

If Chrony is absent, install it using `sudo apt install chrony`. The baseline procedure disabled the vendor source snippet by renaming it, preserving its contents locally:

```bash
sudo mv /etc/chrony/sources.d/ubuntu-ntp-pools.sources \
  /etc/chrony/sources.d/ubuntu-ntp-pools.sources.bak
```

Only run the rename if that file exists. A `.bak` file is not loaded as a `.sources` snippet. Inspect other active sources and include directives; do not blindly overwrite unrelated configuration.

Create `/etc/chrony/sources.d/lab.sources` with:

```conf
server 10.10.20.1 iburst
```

`iburst` accelerates initial measurement collection. Restart the service and configure the local timezone:

```bash
sudo timedatectl set-timezone Europe/Paris
sudo systemctl enable --now chrony
sudo systemctl restart chrony
```

The local NTP exchange is ordinary NTP, not authenticated NTS. The baseline relies on the isolated network and firewall access policy; authenticated time sources can be evaluated in later hardening.

<a name="ref-linux-configuration-verification"></a>
#### Verification

Run `chronyc -n sources -v`, `chronyc tracking` and `timedatectl`. The expected selected source is `^* 10.10.20.1`. NET-005 in the [acceptance report](#ref-web-tests) contains the observed initial and final measurements, including reach, skew and root dispersion. Use UTC or explicit offsets in future incident timelines.

<a name="ref-linux-configuration-5-technical-troubleshooting"></a>
### 5. Technical troubleshooting

<a name="ref-linux-configuration-tr-web-02--systemd-timesyncd-service-missing"></a>
#### TR-WEB-02 — systemd-timesyncd service missing

**Symptom:** `Unit systemd-timesyncd.service could not be found.`

**Cause:** Ubuntu 26.04.1 LTS uses Chrony for time synchronization in this installation, rather than the previously expected systemd-timesyncd.

**Resolution:** configure the existing Chrony service with the internal pfSense source as described above, rather than installing a competing time synchronization daemon. The selected source and synchronized clock were verified.

<a name="ref-linux-configuration-tr-web-03--initial-time-estimates-not-yet-stable"></a>
#### TR-WEB-03 — Initial time estimates not yet stable

**Symptom:** initial `chronyc tracking` output showed skew of 1,000,000 ppm and root dispersion of approximately 54.72 seconds, despite a selected source.

**Analysis:** the initial estimate was consistent with a newly restarted service that had not accumulated enough observations.

**Resolution:** allow further polling and verify convergence using the NET-005 measurements. No firewall modification was needed.

<a name="ref-linux-configuration-tr-web-04--unexpected-outbound-tcp-4460-traffic"></a>
#### TR-WEB-04 — Unexpected outbound TCP 4460 traffic

**Observation:** pfSense logged blocked connections from WEB01 to public IP addresses on TCP port 4460 during initial setup.

**Hypothesis:** Chrony's vendor-default Network Time Security (NTS) key establishment traffic, consistent with the port, configuration and timing. No process-level network capture was available to prove attribution.

**Action:** preserve the outbound deny policy, use the local NTP source and inspect source configuration. No TCP 4460 exception was created. Later observations confirmed internal NTP synchronization; the available logs do not establish that every external NTS attempt ceased.

<a name="ref-linux-configuration-6-acceptance"></a>
### 6. Acceptance

The nine WEB01 network tests passed within the documented scope. See the [acceptance report](#ref-web-tests) for reproduction commands, observed results, firewall log attribution and original evidence. Full inter-zone and IPv6 validation remains pending.

<a name="ref-linux-configuration-7-remaining-work"></a>
### 7. Remaining work

- Record the exact deployed Netplan configuration, package inventory and listening services; review endpoint firewall and SSH exposure.
- Verify VMware guest time synchronization settings if host clock corrections interfere with Chrony.
- Confirm Wazuh agent support for Ubuntu 26.04 before integrating WEB01 into SOC01.
- Introduce application and audit services incrementally, with explicit firewall exceptions and validation tests.
- Review outbound web access before introducing vulnerable applications; check host/VPN routes and isolation controls before simulations.
- Confirm independent backups and snapshot recovery before major changes.

<a name="ref-linux-configuration-8-references"></a>
### 8. References

- Canonical: [Ubuntu 25.10 release notes](https://documentation.ubuntu.com/release-notes/25.10/) (Chrony default transition).
- Canonical: [Ubuntu 24.10 release notes](https://documentation.ubuntu.com/release-notes/24.10/) (vendor NTP source snippets).
- Canonical: [Ubuntu 26.04 LTS release notes](https://documentation.ubuntu.com/release-notes/26.04/).
- Chrony project: [Documentation](https://chrony-project.org/documentation.html).
- Netplan: [Documentation](https://netplan.readthedocs.io/en/stable/).

---

<a name="ref-workstation"></a>
## WS01 — Windows workstation

**Baseline:** 29 November 2026 · Deployed, domain joined. The initial standalone setup below is retained for reproduction.

WS01 represents an employee workstation. Windows 11 Pro is joined to `corp.example.test` and receives Group Policy. Native security controls remain enabled to provide a realistic endpoint for future telemetry and detection testing.

<a name="ref-workstation-deployment"></a>
### Deployment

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

<a name="ref-workstation-initial-network-configuration-pre-domain"></a>
### Initial network configuration (pre-domain)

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

<a name="ref-workstation-initial-time-synchronization-pre-domain"></a>
### Initial time synchronization (pre-domain)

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

<a name="ref-workstation-windows-security-baseline"></a>
### Windows security baseline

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

<a name="ref-workstation-domain-integration"></a>
### Domain integration

After [DC01 deployment](windows.md#ref-domain-controller), run on WS01 as local administrator. Keep the existing static IP and gateway.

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

Observed: secure channel True, DomainAuthenticated, HQ-SITE, DC01 as NTP source (stratum 4), AD computer object in Workstations OU. Sign in as a standard domain user and verify with `whoami /groups`, `klist` and `gpresult /r /scope user`. See [AD acceptance](windows.md#ref-ad-tests) and [GPO and telemetry](windows.md#ref-policies).

<a name="ref-workstation-recovery-and-next-steps"></a>
### Recovery and next steps

The operator confirmed the pre-domain snapshot `WS01-01-Clean-Security-Network-Validated`; see the [snapshot inventory](#ref-virtualization). Restoration has not been tested. The proposed post-domain snapshot is `WS01-02-Domain-Joined-Security-Validated` (creation not confirmed). Repeat impacted network tests. Sysmon and Wazuh are not installed yet.

References: [Windows installation media](https://www.microsoft.com/software-download/windows11), [Windows Time tools](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings), [Windows Firewall](https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/).

---

<a name="ref-web-tests"></a>
## Network Acceptance Test Report

**Baseline:** Phase 1 — 25 November 2026  
**Scope:** WEB01 network acceptance and supporting FW01 observations  
**Disposition:** 9/9 tests passed as reported; full infrastructure acceptance pending.

<a name="ref-web-tests-1-objectives-and-test-environment"></a>
### 1. Objectives and test environment

Verify that WEB01 uses the intended network configuration, can access required infrastructure services, and is prevented from initiating selected unauthorized connections. Confirm that FW01 logs those blocked attempts so the results can be attributed to firewall enforcement rather than client timeouts alone.

| Component | Configuration |
|---|---|
| FW01 | pfSense CE; DMZ interface 10.10.20.1/24; SOC interface 10.10.30.1/24 |
| WEB01 | Ubuntu Server 26.04.1 LTS; ens33; 10.10.20.10/24; VMnet3 |
| Management host | VMnet4; 10.10.30.254/24 |
| DNS and NTP | FW01 DMZ address (10.10.20.1) |
| Upstream | FW01 outbound NAT followed by VMware NAT |
| Policy | 16 enabled custom IPv4 interface rules across SOC, USERS and DMZ |

Tests were performed within the authorized lab. The report reconstructs the original test session from operator confirmations, the existing configuration records and retained screenshots. It is not a new execution. Commands below are reproduction commands; where a command is visible in a screenshot it is reproduced as recorded.

<a name="ref-web-tests-2-acceptance-criteria-and-results"></a>
### 2. Acceptance criteria and results

A positive test passes when the required configuration or service is observed. A negative test passes when the connection fails as intended and a corresponding firewall block is recorded. A blocked connection is an expected security outcome, not a failed test. NET-009 separately checks the logging requirement; it reuses evidence from the negative tests rather than counting independent traffic samples.

| ID | Test | Expected result | Observed result | Status | Evidence |
|---|---|---|---|---|---|
| NET-001 | Static IPv4 address | ens33 has 10.10.20.10/24 | Correct address confirmed by operator; firewall logs corroborate source IP, not prefix length | PASS | Operator confirmation; E04 |
| NET-002 | Default route | via 10.10.20.1 | Correct gateway confirmed by operator | PASS | Operator confirmation |
| NET-003 | Internal DNS resolution | FW01 resolver returns records for ubuntu.com | Resolver 10.10.20.1, A/AAAA records returned in 24.8 ms | PASS | E01 |
| NET-004 | Outbound HTTPS | HTTP response over HTTPS to ubuntu.com | Successful HTTPS confirmed by operator | PASS | Operator confirmation only |
| NET-005 | Internal NTP | Selected local source, synchronized clock, normal leap status | 10.10.20.1 selected; reach 377; synchronized; normal leap status | PASS | E02, E03, E05 |
| NET-006 | Unauthorized firewall administration | WEB01 cannot reach 10.10.20.1 TCP 443 | curl timeout; DMZ-03 block | PASS | E03, E04 |
| NET-007 | DMZ-to-SOC traffic | WEB01 cannot reach 10.10.30.254 TCP 80 | curl timeout; DMZ-04 block | PASS | E03, E04 |
| NET-008 | Direct external UDP DNS | WEB01 cannot query 1.1.1.1 UDP 53 | dig timeout; IPv4 default-deny block | PASS | E03, E04 |
| NET-009 | Firewall logging | Logs identify the three denied test flows | Matching action, interface, rule, source, destination and protocol | PASS | E04 |

**Summary:** 9 executed / 9 passed / 0 failed / 0 blocked test cases. This is a pass rate for the defined cases, not a measure of overall security coverage. Six test cases have direct screenshot evidence of their primary result (NET-003 and NET-005 through NET-009); three rely on operator confirmation. The screenshots for NET-006 through NET-009 overlap intentionally.

<a name="ref-web-tests-3-reproduction-procedure"></a>
### 3. Reproduction procedure

Run the following from the WEB01 VMware console with FW01 operational. Do not add a direct NAT adapter or temporarily weaken firewall policy. Record the test time and applicable timezone. Use the existing policy and record any deviations instead of changing rules to obtain a pass.

<a name="ref-web-tests-net-001-and-net-002--addressing-and-routing"></a>
#### NET-001 and NET-002 — Addressing and routing

```bash
ip -br addr show ens33
ip route show default
```

Expected: `10.10.20.10/24` on ens33 and a default route via `10.10.20.1` on ens33. Capture the actual output for future evidence completeness; these dedicated screenshots are not retained from the original session.

<a name="ref-web-tests-net-003-and-net-004--dns-and-https"></a>
#### NET-003 and NET-004 — DNS and HTTPS

```bash
resolvectl status
resolvectl query ubuntu.com
curl -4 -I --connect-timeout 5 https://ubuntu.com
```

Expected: DNS server `10.10.20.1`, successful DNS resolution and an HTTP response over TLS. DNS results and HTTP status may vary. E01 documents successful DNS resolution, not a successful HTTPS response. The HTTPS result was confirmed by the operator.

[Evidence E01 — DNS resolution](../../assets/screenshots/phase-1-network/E01-web01-dns-resolution.png)

<a name="ref-web-tests-net-005--time-synchronization"></a>
#### NET-005 — Time synchronization

```bash
chronyc -n sources -v
chronyc tracking
timedatectl
```

Expected: `^* 10.10.20.1`, a nonzero reach register, normal leap status and a synchronized system clock. Allow sufficient polling after a restart; `377` is the observed stable reach value, not an immediate startup requirement.

| Metric | Initial observation | Final observation |
|---|---|---|
| Reach (octal) | 17 | 377 |
| Source stratum | 3 | 2 |
| WEB01 stratum | 4 | 3 |
| Skew | 1,000,000.000 ppm | 0.613 ppm |
| Root dispersion | 54.727066040 s | 0.006488553 s |
| Last offset | -0.000022338 s | +0.000017545 s |
| Leap status | Normal | Normal |

The initial `timedatectl` output also showed `System clock synchronized: yes` and `NTP service: active`. The final reach register indicates the last eight polls were successful. Root dispersion is an uncertainty estimate, not measured clock offset; these observations do not guarantee long-term precision.

[Evidence E02 — Initial synchronization](../../assets/screenshots/phase-1-network/E02-web01-ntp-initial.png) · [Evidence E03 — Selected source](../../assets/screenshots/phase-1-network/E03-web01-negative-tests-and-ntp-source.png) · [Evidence E05 — Final tracking](../../assets/screenshots/phase-1-network/E05-web01-ntp-final-tracking.png)

<a name="ref-web-tests-net-006-to-net-008--negative-security-tests"></a>
#### NET-006 to NET-008 — Negative security tests

```bash
curl -kI --connect-timeout 5 https://10.10.20.1
curl -I --connect-timeout 5 http://10.10.30.254
dig @1.1.1.1 ubuntu.com +time=3 +tries=1
```

Both curl attempts returned error 28 after approximately 5003 ms. The dig query timed out and reported that no servers could be reached. The `-k` option is used only in the controlled negative management-connectivity test to avoid certificate trust masking the result; it is not recommended for normal HTTPS validation.

![WEB01 negative tests and selected NTP source](../../assets/screenshots/phase-1-network/E03-web01-negative-tests-and-ntp-source.png)

<a name="ref-web-tests-net-009--firewall-log-attribution"></a>
#### NET-009 — Firewall log attribution

In pfSense, navigate to **Status → System Logs → Firewall**. Filter by source `10.10.20.10` and correlate the test destination, destination port, protocol and time window. The recorded events are summarized below. Times are transcribed as displayed by FW01 on 25 November; the firewall display timezone was not independently established in this capture. Do not assume these are UTC or directly align them with WEB01 timestamps without checking offsets.

| Displayed time | Interface | Source | Destination | Protocol | Rule / action |
|---|---|---|---|---|---|
| 17:43:00–17:43:04 | DMZ | 10.10.20.10:58376 | 10.10.20.1:443 | TCP SYN | DMZ-03 (1795623692) / Block |
| 17:44:32–17:44:36 | DMZ | 10.10.20.10:51896 | 10.10.30.254:80 | TCP SYN | DMZ-04 (1795623733) / Block |
| 17:45:22 | DMZ | 10.10.20.10:46663 | 1.1.1.1:53 | UDP | Default deny IPv4 (1000000103) / Block |
| 17:50:04 | SOC | 10.10.30.254 (multiple source ports) | 10.10.30.1:443 | TCP SYN | SOC-01 (1795615473) / Pass |

![FW01 matching firewall events](../../assets/screenshots/phase-1-network/E04-fw01-firewall-events.png)

The two repeated TCP SYN sequences share their respective connection tuples and are consistent with retransmissions. They should not be treated as ten independent security incidents. The SOC-01 pass entries corroborate permitted management traffic from the designated host; this is supporting evidence, not an additional WEB01 acceptance test. See [WEB01 troubleshooting](#ref-linux-configuration) for the separate TCP 4460 investigation.

<a name="ref-web-tests-4-evidence-quality-and-limitations"></a>
### 4. Evidence quality and limitations

The [evidence index](../../assets/screenshots/phase-1-network/README.md) identifies the five original screenshots, renamed without changing their pixels, and lists their SHA-256 checksums. This is a historical engineering record, not a forensic acquisition. The source files show internal lab addresses and a local username; review them again before public release.

- NET-001, NET-002 and NET-004 lack dedicated positive-result screenshots. Retain their reported PASS results and collect fresh evidence when the baseline is rerun. Do not fabricate terminal output.
- NET-007 demonstrates one blocked DMZ-to-SOC TCP flow, not all inter-zone combinations or ports. No firewall can enforce direct Layer 2 traffic within a single segment in this design.
- NET-008 demonstrates one direct external UDP DNS query being blocked. TCP DNS, DNS-over-HTTPS and IPv6 require separate checks.
- DNS, NTP and web pass rules do not all have per-rule logging enabled; this report does not demonstrate complete traffic visibility or SIEM ingestion.
- RED, WAN, Floating rules, port forwarding, full USERS/SOC/RED connectivity, IPv6 and snapshot restoration remain pending verification.

<a name="ref-web-tests-5-acceptance-decision-and-follow-up"></a>
### 5. Acceptance decision and follow-up

The defined WEB01 IPv4 baseline is accepted for continuing lab deployment, with the evidence limitations above. No claim is made that the entire infrastructure is hardened or ready for adversary simulation. Retain the existing FW01 and WEB01 snapshots; obtain independent backups before major changes. Do not use snapshot rollback as a substitute for configuration change records.

The subsequent WS01 deployment and USERS tests are recorded separately in the [WS01 acceptance report](#ref-workstation-tests). Repeat impacted tests when Active Directory, Wazuh, network telemetry or simulation permissions change. Expand the test inventory rather than silently overwriting this historical baseline.

---

<a name="ref-workstation-tests"></a>
## WS01 — Network acceptance tests

**Date:** 26 November 2026 · **Result:** 10/10 passed · **Scope:** standalone WS01, selected IPv4 flows.

WS01 (10.10.10.100/24, VMnet2/USERS) uses FW01 (10.10.10.1) for routing, DNS and NTP. Results were recorded from the original console and firewall captures, not a new execution.

<a name="ref-workstation-tests-results"></a>
### Results

| ID | Expected | Observed | Result | Evidence |
|---|---|---|---|---|
| WS-NET-001 | Static IPv4 10.10.10.100/24 | Manual, /24 | PASS | WS-E01 |
| WS-NET-002 | Default gateway 10.10.10.1 | Active default route via .1 | PASS | WS-E01 |
| WS-NET-003 | DNS via FW01 | A and AAAA answers for ubuntu.com | PASS | WS-E02 |
| WS-NET-004 | Outbound HTTPS | HTTP/1.1 200 OK from www.microsoft.com | PASS | WS-E02 |
| WS-NET-005 | NTP sync via FW01 | Source .1, stratum 3, leap 0, error 0 | PASS | WS-E03 |
| WS-NET-006 | Deny firewall HTTPS | Timeout + USERS-03 | PASS | WS-E04, WS-E05 |
| WS-NET-007 | Deny DMZ TCP 80 | Timeout + USERS-04 | PASS | WS-E04, WS-E05 |
| WS-NET-008 | Deny SOC TCP 80 | Timeout + USERS-04 | PASS | WS-E04, WS-E05 |
| WS-NET-009 | Deny external UDP DNS | Timeout + default deny IPv4 | PASS | WS-E04, WS-E05 |
| WS-NET-010 | Log all four denied flows | Matching source, destination, protocol, action and rule | PASS | WS-E05 |

All ten primary results were observed in screenshots. WS-NET-010 reuses negative-test evidence; it is a logging requirement, not a separate attack or independent traffic sample.

<a name="ref-workstation-tests-reproduce-the-tests"></a>
### Reproduce the tests

Run in WS01 PowerShell with FW01 operational. Use an elevated session for administrative queries. Do not change firewall rules to obtain a pass.

```powershell
# WS-NET-001 and 002
Get-NetIPAddress -InterfaceAlias "Ethernet0" -AddressFamily IPv4 | Select-Object IPAddress,PrefixLength,PrefixOrigin
Get-NetRoute -DestinationPrefix "0.0.0.0/0"

# WS-NET-003 and 004
nslookup ubuntu.com
curl.exe -I --connect-timeout 5 https://www.microsoft.com

# WS-NET-005
w32tm /query /status /verbose
w32tm /stripchart /computer:10.10.10.1 /dataonly /samples:5

# WS-NET-006 through 009
curl.exe -kI --connect-timeout 5 https://10.10.10.1
curl.exe -I --connect-timeout 5 http://10.10.20.10
curl.exe -I --connect-timeout 5 http://10.10.30.254
nslookup -timeout=3 -retry=1 ubuntu.com 1.1.1.1
```

The `-k` flag is limited to the controlled negative management test. A timeout alone is not proof of firewall enforcement.

<a name="ref-workstation-tests-firewall-correlation--ws-net-010"></a>
### Firewall correlation — WS-NET-010

In FW01, open **Status > System Logs > Firewall**. Filter by source 10.10.10.100; match destination, protocol, port and test window.

| Displayed time | Source port | Destination | Protocol | Rule / action |
|---|---|---|---|---|
| 11:22:25–28 | 61171 | 10.10.10.1:443 | TCP SYN | USERS-03 (1795620893), Block |
| 11:22:36–39 | 61172 | 10.10.20.10:80 | TCP SYN | USERS-04 (1795620933), Block |
| 11:22:49–53 | 61173 | 10.10.30.254:80 | TCP SYN | USERS-04 (1795620933), Block |
| 11:22:57–11:23:09 | 50829–50833 | 1.1.1.1:53 | UDP | Default deny IPv4 (1000000103), Block |

All four rows refer to WS01 (10.10.10.100), interface USERS. The three TCP sequences contain retransmissions with identical connection tuples, not nine independent connections. Five UDP requests with distinct source ports were logged. At 11:23:29, SOC-01 also logged permitted management traffic from 10.10.30.254 to 10.10.30.1:443 (supporting evidence, not an extra test). Times are as displayed by FW01; its display timezone was not independently verified.

<a name="ref-workstation-tests-ntp-quality--ws-net-005"></a>
### NTP quality — WS-NET-005

| Metric | Observation |
|---|---|
| Selected source | 10.10.10.1,0x8 |
| Last successful sync | 26 November, 11:14:27 (WS01 local time) |
| Stratum / leap indicator | 3 / 0 |
| Last sync error | 0 |
| Root delay / dispersion | 17.43 ms / 8.147 s |
| Poll interval | 1024 s |
| Final stripchart | Five replies, offset approximately -344 ms |

Initial stripchart offsets were approximately -363 to -375 ms. The first resync failed; a later resync succeeded without changing firewall rules. The last successful sync time remained unchanged in the final check. Initial sync passes; sustained convergence and accuracy require further sampling. Root dispersion is an uncertainty estimate, not the measured clock offset.

<a name="ref-workstation-tests-scope-and-acceptance"></a>
### Scope and acceptance

The tested USERS flows meet their acceptance criteria. This does not establish complete segmentation, IPv6 filtering, TCP DNS or DNS-over-HTTPS blocking, or detection coverage. Repeat impacted tests after domain join and changes to DNS, NTP, policy or telemetry. Retain this dated report as the pre-domain baseline.

