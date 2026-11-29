# SOC Engineering Lab

> Enterprise-like security monitoring, detection engineering and automated incident response.

![Status](https://img.shields.io/badge/Status-In%20Development-orange)
![Infrastructure](https://img.shields.io/badge/Infrastructure-VMware-blue)
![Identity](https://img.shields.io/badge/Identity-Active%20Directory-blue)

A hands-on cybersecurity engineering project that builds a segmented enterprise network, validates security controls, and incrementally adds centralized telemetry, detection rules, threat hunting, incident response and detection-as-code automation. All testing takes place on authorized lab assets in VMware Workstation Pro.

**Current milestone (29 November 2026):** Active Directory and native Windows security telemetry are operational. The next engineering milestone is Wazuh deployment. Final infrastructure checks and recovery verification remain open.

## Demonstrated results

| Metric | Result |
|---|---:|
| Internal security zones / active firewall interfaces | 4 / 5 |
| Custom enabled IPv4 firewall rules | 16 |
| Deployed VMs | 4 of 6 |
| Initial network acceptance tests | 19/19 |
| Custom organizational units / security groups / enabled user accounts | 12 / 7 / 9 |
| Custom GPOs | 4 |
| Effective advanced audit subcategories | WS01: 11; DC01: 17 |
| Windows telemetry validation scenarios | 11/11 |
| Distinct Windows event IDs observed in those scenarios | 15 |

- Segmented networking, stateful filtering, outbound NAT, DNS/NTP and firewall log correlation.
- Windows Server 2025 AD DS forest, domain DNS, Kerberos authentication, domain time hierarchy and Windows 11 domain membership.
- Role-based identity design, AGDLP group nesting and delegated workstation administration; standard and administrative tokens tested.
- Centralized Group Policy, password and lockout controls, native Windows hardening, process command lines and PowerShell telemetry.
- Controlled validation of authentication failures, account lockout/unlock, group lifecycle and directory attribute changes; event correlation across WS01 and DC01.
- Root-cause analysis of a GPP local-group SID configuration error, using event logs, SYSVOL XML and effective membership checks.

Read the [Windows telemetry report](validation/windows-telemetry-acceptance-tests.md) and [AD acceptance report](validation/ad-acceptance-tests.md) for precise evidence and limitations. The 19 initial network checks cover selected pre-domain DMZ/USERS flows, not the full network. Local event generation is validated; SIEM ingestion, detection accuracy and automated response are not yet implemented.

## Architecture

![Network architecture showing deployed and planned systems](assets/diagrams/network-topology.svg)

Four internal Layer 2 networks connect to FW01: USERS (workstations and AD), DMZ (application services), SOC (monitoring and administration), RED (controlled simulations). VMware NAT provides upstream connectivity. Direct same-segment traffic does not traverse pfSense.

| Host | Role / platform | Status |
|---|---|---|
| FW01 | pfSense CE — firewall, routing, NAT, DNS, NTP | Deployed |
| WEB01 | Ubuntu Server 26.04.1 LTS — DMZ server baseline | Deployed |
| WS01 | Windows 11 Pro 26H2 — domain workstation | Deployed |
| DC01 | Windows Server 2025 — AD DS, DNS, KDC | Deployed |
| SOC01 | Ubuntu Server 24.04 LTS — Wazuh | Planned |
| RED01 | Kali Linux — adversary simulation | Planned |

[Network design](architecture/network-topology.md) · [IP addressing](architecture/ip-addressing.md) · [Firewall policy](architecture/firewall-policy.md) · [Identity architecture](architecture/active-directory.md)

## Reproduce the baseline

| Order | Guide | Purpose |
|---|---|---|
| 1 | [VMware infrastructure](infrastructure/vmware/virtual-networks.md) | Virtual networks, resource inventory and recovery |
| 2 | [FW01 installation](infrastructure/pfsense/installation.md) · [configuration](infrastructure/pfsense/configuration.md) | Routing and infrastructure services |
| 3 | [WEB01 installation](infrastructure/web01/installation.md) · [configuration](infrastructure/web01/configuration.md) | Linux endpoint |
| 4 | [WS01 deployment](infrastructure/ws01/README.md) | Windows baseline and domain join (after DC01) |
| 5 | [DC01 deployment](infrastructure/dc01/README.md) | AD DS, DNS, NTP and identities |
| 6 | [Group Policy and security telemetry](infrastructure/windows/group-policy.md) | Delegation, audit policy, logging, SACLs |
| 7 | [Network tests](validation/network-acceptance-tests.md) · [WS01 tests](validation/ws01-network-acceptance-tests.md) · [AD tests](validation/ad-acceptance-tests.md) · [Telemetry tests](validation/windows-telemetry-acceptance-tests.md) | Verify controls and evidence |

The guides distinguish observed configuration from rebuild targets. Use official installation media and keep credentials outside Git. See the [resource inventory](infrastructure/vmware/virtual-networks.md) before deploying additional VMs.

## Roadmap

| Phase | Objective | Status |
|---|---|---|
| 1 | Segmentation, endpoints, Active Directory and native telemetry | Operational baseline; closure checks pending |
| 2 | Wazuh, Sysmon, auditd, Suricata and telemetry collection | Next |
| 3 | Custom detections, MITRE ATT&CK, controlled simulations and false-positive analysis | Planned |
| 4 | Threat hunting, incident investigation, enrichment and response | Planned |
| 5 | Python detection validation, regression tests and CI/CD | Planned |
| 6 | Hardening, reproducibility and recovery validation | Planned |

[Detailed roadmap](ROADMAP.md) · [Changelog](CHANGELOG.md) · [Documentation workflow](CONTRIBUTING.md)

## Security and scope

The lab is segmented, not air-gapped. Full RED/WAN/IPv6 policy checks, post-domain network regression, AD backup/restore and the historical DFSREvent check remain open. No vulnerable service or public inbound exposure is required. Review [firewall limitations](architecture/firewall-policy.md) before simulations.

Do not commit credentials, raw configuration backups, private data or unsanitized event exports. Review evidence and Git history before changing repository visibility.
