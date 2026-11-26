# SOC Engineering Lab

> Enterprise-like security monitoring, detection engineering and automated incident response.

![Status](https://img.shields.io/badge/Status-In%20Development-orange)
![Infrastructure](https://img.shields.io/badge/Infrastructure-VMware-blue)
![Firewall](https://img.shields.io/badge/Firewall-pfSense-red)

A hands-on cybersecurity engineering project that builds a segmented enterprise network, validates security controls, and incrementally adds centralized telemetry, detection rules, threat hunting, incident response and detection-as-code automation. The lab uses VMware Workstation Pro and is developed and tested in a controlled environment.

**Current milestone:** Phase 1 — network infrastructure. FW01, WEB01 and WS01 are deployed. Next: DC01 (Active Directory). Wazuh is planned.

## Current results

| Metric | Result |
|---|---:|
| Configured internal security zones | 4 |
| Active firewall interfaces | 5 |
| Enabled custom IPv4 firewall rules | 16 |
| Deployed VMs | 3 |
| Network acceptance tests | 19/19 passed (WEB01: 9; WS01: 10) |

**Demonstrated engineering work**

- Designed separate virtual network segments, centralized routing and stateful least-privilege filtering.
- Configured outbound NAT, internal DNS and NTP, and source-restricted HTTPS administration.
- Validated DNS, HTTPS, NTP and selected denied flows from Linux and Windows endpoints, including inter-zone access and direct external UDP DNS.
- Verified Windows security controls: Secure Boot, TPM, Defender, UAC and all three firewall profiles.
- Correlated client-side failures with pfSense logs and rule identifiers; investigated unexpected NTS traffic without weakening the firewall policy.
- Established named recovery snapshots, versioned architecture and reproducible acceptance procedures.

See the [WEB01 acceptance report](validation/network-acceptance-tests.md) and [WS01 acceptance report](validation/ws01-network-acceptance-tests.md). The 19 tests cover selected DMZ and USERS flows, not the entire lab.

## Architecture

![Network architecture showing deployed and planned systems](assets/diagrams/network-topology.svg)

Four internal Layer 2 segments connect to FW01: USERS (workstations and Active Directory), DMZ (application services), SOC (monitoring and administration), and RED (controlled adversary simulation). VMware NAT supplies WAN connectivity. The intended routed paths traverse pfSense; same-segment traffic does not.

| Host | Role / platform | Status |
|---|---|---|
| FW01 | pfSense CE — firewall, routing, NAT, DNS, NTP | Deployed |
| WEB01 | Ubuntu Server 26.04.1 LTS — DMZ server baseline | Deployed |
| WS01 | Windows 11 Pro 26H2 — standalone workstation | Deployed |
| DC01 | Windows Server — Active Directory | Planned |
| SOC01 | Ubuntu Server 24.04 LTS — Wazuh | Planned |
| RED01 | Kali Linux — adversary simulation | Planned |

[Design and decisions](architecture/network-topology.md) · [IP addressing](architecture/ip-addressing.md) · [Firewall rules and flow matrix](architecture/firewall-policy.md)

## Reproduce the current baseline

A Windows host running VMware Workstation Pro, official installation media and sufficient CPU, RAM and disk capacity are required. The full six-VM target allocates 16 vCPUs, 24 GB RAM and 360 GB nominal virtual disk capacity; the current three-VM allocation is smaller. See the sizing and isolation requirements before deployment.

| Order | Guide | Purpose |
|---|---|---|
| 1 | [VMware infrastructure](infrastructure/vmware/virtual-networks.md) | Create networks, allocate resources and configure the host adapter |
| 2 | [FW01 installation](infrastructure/pfsense/installation.md) · [configuration](infrastructure/pfsense/configuration.md) | Deploy the firewall and infrastructure services |
| 3 | [WEB01 installation](infrastructure/web01/installation.md) · [configuration](infrastructure/web01/configuration.md) | Deploy and configure the Linux endpoint |
| 4 | [WS01 deployment and configuration](infrastructure/ws01/README.md) | Configure Windows networking, time and security controls |
| 5 | [WEB01 tests](validation/network-acceptance-tests.md) · [WS01 tests](validation/ws01-network-acceptance-tests.md) | Verify allowed and denied flows and correlate firewall logs |

The guides record lab-specific settings and link to vendor installation instructions. Values not captured from the running environment are marked as rebuild targets.

## Roadmap

| Phase | Engineering objective | Status |
|---|---|---|
| 1 | Segmentation, endpoint deployment, Active Directory | In progress |
| 2 | Wazuh, Sysmon, auditd, Suricata and telemetry | Planned |
| 3 | Custom detections, MITRE ATT&CK, controlled simulations, false-positive analysis | Planned |
| 4 | Threat hunting, incident investigation, alert enrichment and response | Planned |
| 5 | Python detection validation, regression tests and CI/CD | Planned |
| 6 | Hardening, reproducibility and recovery validation | Planned |

[Detailed roadmap](ROADMAP.md) · [Changelog](CHANGELOG.md) · [Documentation and change workflow](CONTRIBUTING.md)

## Security and scope

All security testing is limited to authorized lab assets. The environment is segmented, not air-gapped. Full inter-zone and IPv6 validation, the RED/WAN policy audit, endpoint hardening and backup restoration are pending. Review [firewall limitations](architecture/firewall-policy.md) before enabling vulnerable services or simulations.

Do not commit credentials, raw configuration backups, private data or unsanitized captures. Review evidence and Git history before changing repository visibility.
