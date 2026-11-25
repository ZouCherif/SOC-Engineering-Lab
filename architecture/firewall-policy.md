# Firewall Policy & Security Controls

[Project overview](../README.md) · [Network architecture](network-topology.md) · [IP addressing plan](ip-addressing.md)

**Baseline:** Phase 1 — 25 November 2026  
**Status:** Implemented on FW01; selected DMZ and management flows validated.

## 1. Security objectives and scope

FW01 (pfSense CE) is the central IPv4 routing and filtering boundary between the USERS, DMZ, SOC, RED and WAN networks. The initial policy provides the minimum services required to deploy and maintain endpoints while denying unnecessary routed connections. It is not intended to provide complete endpoint isolation or application-layer egress control.

The baseline contains 16 enabled custom interface rules: six on SOC, five on USERS and five on DMZ. Disabled factory rules, generated system rules, implicit default-deny rules and NAT rules are not included in this count. Wazuh collection, Active Directory cross-zone access and controlled simulation exceptions are not yet configured.

## 2. Filtering model

The policy uses inbound, stateful filtering on the source zone's interface. For a new connection, the first matching rule on the interface tab determines its disposition, subject to earlier system, floating or interface-group rules. Return traffic for an established permitted connection is handled by the state table. Unmatched traffic is denied by the default policy.

The ordering is intentional:

1. Permit narrowly scoped administration and infrastructure services.
2. Deny other access to firewall-owned addresses.
3. Deny access to RFC1918 destination networks.
4. Permit outbound TCP 80/443 for maintenance and web access.
5. Leave other traffic to the implicit default deny.

A future inter-zone exception must be placed before the relevant deny rule on the initiating interface. No reverse pass rule is required solely for stateful return traffic.

## 3. Firewall aliases

| Alias | Type | Members | Purpose |
|---|---|---|---|
| `PRIVATE_NETWORKS` | Network | `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | Deny routed access to RFC1918 destinations, including the lab zones and VMware's upstream private network. |
| `SOC_ADMIN` | Host(s) | `10.10.30.254` | Identify the physical host's designated management adapter. |
| `WEB_PORTS` | Port(s) | `80`, `443` | Reuse the HTTP/HTTPS destination port set. |

Aliases centralize address and port definitions, reducing duplication and simplifying policy reviews. `SOC_ADMIN` is an IP-based restriction, not a substitute for authentication or a dedicated management network. `PRIVATE_NETWORKS` is not a comprehensive list of locally reachable destinations.

## 4. Configured interface rules

The following tables record the active custom rules in evaluation order, using their pfSense descriptions as stable documentation identifiers. All use IPv4, unrestricted source ports where applicable, and normal routing (default gateway selection). `Any` in the destination-port column means unrestricted or not applicable for the selected protocol. Logging refers to the per-rule option, not to all system logging.

### 4.1 SOC — VMnet4 / em1 (lan)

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

### 4.2 USERS — VMnet2 / em2 (opt1)

Gateway: `10.10.10.1/24`. This zone will contain workstations and the domain controller.

| ID / description | Action | Protocol | Source | Destination | Destination port | Log |
|---|---|---|---|---|---|---|
| USERS-01 Allow DNS resolution | Pass | TCP/UDP | USERS subnets | USERS address | 53 | No |
| USERS-02 Allow NTP synchronization | Pass | UDP | USERS subnets | USERS address | 123 | No |
| USERS-03 Block unauthorized firewall access | Block | Any | USERS subnets | This Firewall (self) | Any | Yes |
| USERS-04 Block private network access | Block | Any | USERS subnets | PRIVATE_NETWORKS | Any | Yes |
| USERS-05 Allow outbound web traffic | Pass | TCP | USERS subnets | Any | WEB_PORTS | No |

The initial workstation will use pfSense for DNS and NTP. After domain deployment, domain-member DNS and time configuration will follow the Active Directory design. Connections between domain members on the same virtual segment do not traverse FW01.

### 4.3 DMZ — VMnet3 / em3 (opt2)

Gateway: `10.10.20.1/24`. This zone contains WEB01, an application server without public exposure in the baseline.

| ID / description | Action | Protocol | Source | Destination | Destination port | Log |
|---|---|---|---|---|---|---|
| DMZ-01 Allow DNS resolution | Pass | TCP/UDP | DMZ subnets | DMZ address | 53 | No |
| DMZ-02 Allow NTP synchronization | Pass | UDP | DMZ subnets | DMZ address | 123 | No |
| DMZ-03 Block unauthorized firewall access | Block | Any | DMZ subnets | This Firewall (self) | Any | Yes |
| DMZ-04 Block private network access | Block | Any | DMZ subnets | PRIVATE_NETWORKS | Any | Yes |
| DMZ-05 Allow outbound web traffic | Pass | TCP | DMZ subnets | Any | WEB_PORTS | No |

WEB01 can install packages and synchronize with internal infrastructure services while its new connections to other private networks are denied. Application-specific and telemetry exceptions will be introduced as the project evolves. Outbound web access should be reviewed before vulnerable services are deployed.

### 4.4 RED and WAN

The intended baseline is to leave RED without user-defined pass rules and WAN without unsolicited inbound service exposure or port forwards. RED will receive temporary maintenance and narrowly scoped simulation permissions only when required. Automatic NAT coverage of RED does not grant it Internet access.

The final audit of RED, WAN, Floating rules and port-forward configuration is still pending in the available evidence. These are policy requirements, not independently verified configurations. No inbound service publication is required at this stage.

## 5. Baseline flow matrix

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

## 6. NAT and infrastructure services

Automatic outbound NAT is configured on FW01 and covers the four internal IPv4 subnets. The VMware NAT network (VMnet8) provides a second translation layer. A NAT rule changes addresses; it does not authorize a flow.

Internal clients use pfSense as their initial DNS resolver and NTP server. Local service pass rules are deliberately placed above the firewall-address and private-network blocks. The observed WEB01 time source is `10.10.20.1`. The management host retains its normal physical-network Internet connection and does not use FW01 as its default gateway.

## 7. Validation evidence

Evidence recorded on 25 November 2026 consists of operator-provided console outputs, screenshots, firewall logs and confirmations. The tests are limited to the deployed WEB01 and administration host; they do not demonstrate exhaustive policy coverage.

| Test | Source | Destination | Expected / observed disposition | Evidence |
|---|---|---|---|---|
| Firewall management access | 10.10.30.254 | 10.10.30.1 TCP 443 | Pass — SOC-01 | Firewall pass log and working web administration |
| Local DNS | WEB01 | 10.10.20.1 port 53 | Pass — resolution successful | `resolvectl` output |
| Local NTP | WEB01 | 10.10.20.1 UDP 123 | Pass — synchronized | `chronyc` selected source, reach 377 |
| Internet HTTPS | WEB01 | ubuntu.com TCP 443 | Pass — HTTP response | Operator confirmation |
| Unauthorized management | WEB01 | 10.10.20.1 TCP 443 | Block — DMZ-03 | curl timeout and matching firewall log |
| DMZ-to-SOC access | WEB01 | 10.10.30.254 TCP 80 | Block — DMZ-04 | curl timeout and matching firewall log |
| Direct external DNS | WEB01 | 1.1.1.1 UDP 53 | Block — default deny | dig timeout and matching firewall log |

Reproduction commands for the negative tests (run from WEB01):

```bash
curl -kI --connect-timeout 5 https://10.10.20.1
curl -I --connect-timeout 5 http://10.10.30.254
dig @1.1.1.1 ubuntu.com +time=3 +tries=1
```

Filter **Status > System Logs > Firewall** by source `10.10.20.10` and the corresponding destination and port. A client timeout alone does not prove a firewall block; the matching log supplies attribution. Multiple TCP SYN retransmissions with the same connection tuple should not automatically be counted as separate connections or security incidents.

WEB01 passed nine network acceptance tests in total. The detailed acceptance report and supporting evidence will be maintained separately. Tests from USERS, SOC01 and RED, inbound WAN tests, and IPv6 policy checks remain pending.

### Observation: unexpected background traffic

During initial WEB01 setup, the firewall logged denied TCP connections to external destinations on port 4460. These were consistent with Ubuntu's default Chrony NTS configuration (NTS key establishment). The observed entries preceded the later internal NTP validation. WEB01 subsequently selected the local pfSense source and reached eight successful recent polls (octal reach register `377`). No new external NTS allowance was added. The attribution is consistent with the configuration and timing, not proven by process-level network telemetry.

## 8. Security limitations and planned improvements

- **Local destinations:** RFC1918 coverage is incomplete as a general isolation boundary. Review host routes, VPN routes, shared-address space, IPv6 and other locally reachable destinations before vulnerable services or adversary simulations are enabled.
- **Layer 2 visibility:** pfSense cannot enforce direct same-segment communication. The host adapter and SOC01 will share VMnet4; endpoint firewalls and a dedicated management segment or workstation can improve separation.
- **Application-layer control:** TCP 80/443 permissions are not domain or application allowlists. HTTPS can carry DNS-over-HTTPS or other tunneled traffic. The observed UDP DNS block does not prove all external DNS mechanisms are blocked.
- **IPv6:** disabling IPv6 configuration on interfaces does not eliminate link-local traffic. Validate routed IPv6 policy and endpoint controls separately.
- **Administration:** IP-based source restriction must be combined with strong credentials and secure management transport. A same-segment attacker could potentially spoof a trusted IP. Verify that SSH and other unintended management services remain unavailable.
- **Existing states:** policy changes may not immediately invalidate established connections; inspect and selectively clear affected states when testing changes.
- **Telemetry:** selected blocks and administrative access are logged; DNS, NTP and web pass rules are not explicitly logged. No SIEM ingestion or comprehensive traffic recording is claimed yet.
- **Availability:** FW01 is a single point of failure. High availability is outside the baseline.

## 9. Change control and recovery

For each new permitted flow, record its source, destination, protocol, port, purpose, duration (if temporary), rule placement and expected tests. Prefer exact endpoint aliases and required ports over broad zone-to-zone permissions. Enable logging where it provides useful evidence, considering noise and storage costs.

Before modifying management access or applying substantial changes, preserve a local pfSense configuration backup. Keep raw XML, credentials and other sensitive exports outside the public repository. A VMware recovery snapshot named `FW01-01-Network-Firewall-Baseline` was created after initial firewall validation; a snapshot is not an independent backup.

After a change, test both the newly authorized path and related paths that must remain blocked. Confirm the matching rule in firewall logs when applicable. Update this document, the acceptance report and relevant architecture records in the same Git change. Revisit temporary allowances and remove them when the task is complete.

## 10. References

- Netgate — [Firewall fundamentals](https://docs.netgate.com/pfsense/en/latest/firewall/fundamentals.html)
- Netgate — [Rule methodology](https://docs.netgate.com/pfsense/en/latest/firewall/rule-methodology.html)
- Netgate — [Firewall rule best practices](https://docs.netgate.com/pfsense/en/latest/firewall/best-practices.html)
- Netgate — [Configuring firewall rules](https://docs.netgate.com/pfsense/en/latest/firewall/configure.html)
- Netgate — [Alias configuration](https://docs.netgate.com/pfsense/en/latest/firewall/aliases-config.html)
- Netgate — [Outbound NAT](https://docs.netgate.com/pfsense/en/latest/nat/outbound.html)
- Netgate — [Troubleshooting firewall rules](https://docs.netgate.com/pfsense/en/latest/troubleshooting/firewall.html)
