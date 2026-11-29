# Network Architecture

[Project overview](../README.md) · [IP addressing plan](ip-addressing.md) · [Firewall policy](firewall-policy.md) · [Validation](../validation/network-acceptance-tests.md)

**Baseline:** 29 November 2026 — network and identity baseline operational.

## 1. Design objectives

Separate trust zones, centralize routing and filtering, restrict administration and provide consistent DNS and time services. The design must support future telemetry, incident investigation and controlled adversary simulation without bypassing the firewall.

## 2. Logical topology

![Network topology](../assets/diagrams/network-topology.svg)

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

## 3. Architecture decisions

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

## 4. Trust boundaries and baseline security policy

The intended policy denies new inter-zone connections unless explicitly authorized. SOC, USERS and DMZ receive local DNS/NTP and restricted outbound web access; only the designated SOC administration host is permitted firewall HTTPS access. RED and WAN have no authorized new transit traffic in the baseline design, pending final policy audit.

See the [firewall policy](firewall-policy.md) for ordered rules, aliases, the flow matrix and exceptions. Same-segment traffic is outside FW01's routed filtering scope.

## 5. Internet access path

For a permitted outbound connection from WEB01, the logical path is:

`WEB01 -> FW01 (DMZ) -> FW01 (WAN / outbound NAT) -> VMware NAT -> Internet`

pfSense translates the internal source address to its WAN address. VMware then translates the traffic through the physical host's upstream connection. This double NAT design is intentional for the laboratory.

No endpoint requires an additional NAT adapter. Outbound NAT provides address translation; firewall rules determine whether a connection is permitted.

## 6. Deployment status

FW01, WEB01, WS01 and DC01 are deployed. SOC01 and RED01 are planned. See the [identity architecture](active-directory.md) for DNS, Kerberos and Group Policy. The [IP addressing plan](ip-addressing.md) tracks allocation and status; the [WEB01](../validation/network-acceptance-tests.md) and [WS01](../validation/ws01-network-acceptance-tests.md) reports record tested flows and evidence.

## 7. Security limitations

FW01 is a single point of failure and does not filter intra-segment Layer 2 traffic. The physical host shares SOC with the future SIEM; a separate management zone is a potential improvement. Host-only networking is not an air gap. See [firewall limitations](firewall-policy.md) and [VMware isolation checks](../infrastructure/vmware/virtual-networks.md) for IPv6, egress and host-side risks.

## 8. Change management

The diagram source (`network-topology.drawio`) and its SVG export are maintained under `assets/diagrams/`. Both must be updated when topology or endpoint status changes. Git history and milestone tags preserve previous versions.

Follow the [documentation and change workflow](../CONTRIBUTING.md) for significant changes, including tests and decision updates.
