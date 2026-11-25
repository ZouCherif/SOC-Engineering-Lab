# Network Architecture

[Project overview](../README.md) · [IP addressing plan](ip-addressing.md)

## 1. Design objectives

The SOC Engineering Lab models a small enterprise network in a controlled VMware Workstation Pro environment. The initial architecture provides a foundation for security monitoring, detection engineering, incident investigation and controlled adversary simulation.

The design objectives are to:

- Separate endpoints with different trust levels and operational roles.
- Centralize inter-zone routing and filtering at a dedicated firewall.
- Provide controlled Internet access for installation and maintenance.
- Restrict management access to a designated administration endpoint.
- Establish consistent DNS and time services for future event correlation.
- Allow new security capabilities to be introduced without redesigning the entire network.

## 2. Logical topology

![Network topology](../assets/diagrams/network-topology.svg)

*Figure 1 — Network topology, including deployed infrastructure and planned endpoints. Logical links represent connectivity, not permission to initiate traffic.*

The four internal security zones are separate virtual Layer 2 segments. Each segment connects to a dedicated pfSense interface. Traffic between these segments must traverse FW01 under the intended single-homed VM design.

| Zone | VMware network | pfSense interface | Purpose |
|---|---|---|---|
| WAN | VMnet8 | em0 (wan) | Upstream connectivity through VMware NAT |
| USERS | VMnet2 | em2 (opt1) | Employee workstations and future Active Directory services |
| DMZ | VMnet3 | em3 (opt2) | Application servers and future controlled web security scenarios |
| SOC | VMnet4 | em1 (lan) | Security monitoring and administration |
| RED | VMnet5 | em4 (opt3) | Dedicated adversary simulation environment |

The DMZ is a logical server zone inside the lab. No public exposure or inbound port forwarding is required by the baseline design.

## 3. Architecture decisions

| Decision | Rationale | Trade-off or limitation |
|---|---|---|
| Separate VMware networks instead of a shared internal segment | Establish distinct Layer 2 boundaries without requiring VLAN trunks for the initial build. | Additional virtual NICs are required; VLAN-based segmentation may be evaluated later. |
| Dedicated pfSense firewall | Centralize inter-zone policy, routing, NAT and firewall logging. | FW01 is a single point of failure; high availability is outside the baseline scope. |
| VMware NAT on WAN only | Provide Internet connectivity without bridging lab endpoints directly to the physical network. | Double NAT complicates certain protocols; NAT alone is not a security boundary. |
| Single network adapter per endpoint | Prevent direct NAT or multi-homed paths from bypassing FW01. | Maintenance traffic must be explicitly allowed through the firewall. |
| No host adapter on USERS, DMZ and RED | Avoid direct attachment of the physical host to these internal segments. | Initial administration of those VMs uses their VMware console. |
| Host adapter on SOC | Allow the physical host to access the management interface without an additional administration VM. | The physical host and future SOC01 share a segment; their direct traffic does not traverse FW01. A dedicated management workstation or zone is a possible future improvement. |
| Internal pfSense LAN assignment used for SOC | Place the initial anti-lockout protection on the management segment during setup. | The internal identifier remains `lan`; the displayed description is `SOC`. The anti-lockout rule was subsequently disabled in favor of explicit HTTPS access control. |
| IPv4-first deployment | Reduce initial configuration complexity and make filtering tests easier to interpret. | IPv6 link-local addresses may still exist; IPv6 isolation must be checked separately. |

## 4. Trust boundaries and baseline security policy

All new inter-zone connections are denied unless explicitly authorized. Stateful filtering permits return traffic for authorized sessions.

| Zone | Baseline policy |
|---|---|
| USERS | Local DNS and NTP; outbound TCP 80/443 to destinations not covered by preceding block rules; no general inter-zone access. |
| DMZ | Same baseline services as USERS; application access and telemetry exceptions will be introduced only when needed. |
| SOC | Local DNS and NTP; controlled outbound TCP 80/443; pfSense HTTPS administration restricted to the SOC_ADMIN alias. |
| RED | No authorized routed traffic in the baseline design; temporary maintenance and simulation-specific rules will be added later. |
| WAN | No unsolicited inbound connections required by the baseline design. |

The firewall currently uses aliases for RFC1918 private networks, the designated administration host and standard web ports. Detailed rule ordering, logging and exceptions will be maintained in the firewall policy document.

DNS queries from internal endpoints are directed to pfSense during the initial deployment. Time synchronization also uses pfSense as an internal reference, reducing the need for direct external NTP access.

## 5. Internet access path

For a permitted outbound connection from WEB01, the logical path is:

`WEB01 -> FW01 (DMZ) -> FW01 (WAN / outbound NAT) -> VMware NAT -> Internet`

pfSense translates the internal source address to its WAN address. VMware then translates the traffic through the physical host's upstream connection. This double NAT design is intentional for the laboratory.

No endpoint requires an additional NAT adapter. Outbound NAT provides address translation; firewall rules determine whether a connection is permitted.

## 6. Deployment status

Baseline recorded on 25 November 2026.

| Component | State | Role |
|---|---|---|
| FW01 | Deployed | Firewall, routing, NAT, DNS and NTP |
| WEB01 | Deployed | Ubuntu Server 26.04.1 LTS; network baseline validated |
| WS01 | Planned | Windows 11 Pro workstation |
| DC01 | Planned | Windows Server / Active Directory |
| SOC01 | Planned | Ubuntu Server 24.04 LTS / Wazuh |
| RED01 | Planned | Kali Linux simulation workstation |

WEB01 passed the nine baseline network acceptance tests, based on console outputs, firewall logs and operator confirmation. These tests establish selected DMZ flows and service availability, not complete coverage of every network or protocol.

The WAN, USERS, DMZ, SOC and RED firewall interfaces are configured. Monitoring, detection and response components are not yet deployed.

## 7. Security limitations and follow-up work

- Same-segment traffic does not traverse pfSense. Endpoint firewalls and future telemetry are necessary for visibility and enforcement within a zone.
- The private-network alias covers RFC1918 ranges only. Host/VPN routes and other locally reachable ranges must be reviewed before introducing vulnerable applications or adversary simulations.
- Outbound HTTP/HTTPS rules are port-based, not application-aware; HTTPS can carry DNS-over-HTTPS and other protocols. Direct UDP DNS blocking is not proof that all external DNS mechanisms are blocked.
- IPv6 link-local connectivity and any unintended IPv6 forwarding require separate validation.
- Full inter-zone testing, including RED and WAN policy checks, remains pending. Firewall rules and existing connection states must be reviewed when the policy changes.
- Future telemetry, Active Directory, management and application flows require narrow, documented exceptions above the corresponding deny rules.

## 8. Change management

The diagram source (`network-topology.drawio`) and its SVG export are maintained under `assets/diagrams/`. Both must be updated when topology or endpoint status changes. Git history and milestone tags preserve previous versions.

New services are introduced incrementally. Each meaningful change should include an updated configuration record, its security rationale and appropriate positive and negative validation tests.
