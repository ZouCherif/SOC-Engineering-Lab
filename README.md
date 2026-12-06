# SOC Engineering Lab

**Building a security operations environment, from network design to detection engineering.**

![Project status](https://img.shields.io/badge/Status-In%20development-orange)
![Infrastructure](https://img.shields.io/badge/Infrastructure-VMware-blue)
![Identity](https://img.shields.io/badge/Identity-Active%20Directory-blue)
![Monitoring](https://img.shields.io/badge/Monitoring-Wazuh%20%2B%20Suricata-blue)

I am building a virtual enterprise network to understand how security controls, endpoint activity and network events can be turned into useful security detections. The project starts with a working corporate environment, then moves toward centralized monitoring, controlled attack simulations, incident investigation and automated response.

## Start here

| Chapter | What I built | Status |
|---|---|---|
| [01 — Network infrastructure](docs/01-network-infrastructure.md) | Segmented network, pfSense firewall, Linux server and Windows workstation | Operational baseline |
| [02 — Active Directory and Windows security](docs/02-active-directory.md) | Corporate identities, domain join, delegated administration, security policies and event logging | Operational baseline |
| [03 — Security monitoring](docs/03-security-monitoring.md) | Wazuh, Windows and Linux agents, firewall log normalization, passive Suricata sensor | In progress — documented checkpoint |
| 04 — Detection engineering | Custom rules, controlled simulations and detection validation | Planned |
| 05 — Security operations | Threat hunting, investigations and response playbooks | Planned |
| 06 — Detection as code | Python validation framework, regression tests and CI/CD | Planned |
| 07 — Hardening and recovery | Final isolation review, deployment automation and recovery tests | Planned |

Read the chapters in order. Each explains the goal, the configuration, the reason behind the decision and the observed result. Detailed commands and historical evidence are available in the optional [network](docs/reference/network.md), [Windows](docs/reference/windows.md) and [monitoring](docs/reference/security-monitoring.md) references.

## Architecture

![Current monitoring architecture](assets/diagrams/monitoring-topology.svg)

The lab runs on a Windows host using VMware Workstation Pro. Four separate virtual networks organize employees, application servers, security monitoring and future attack simulations. A pfSense firewall controls traffic between those networks. The monitoring architecture distinguishes working endpoint/firewall collection paths from the pending Suricata integration. See the [original topology](assets/diagrams/network-topology.svg) for the Phase 1 baseline.

| System | Purpose | Status |
|---|---|---|
| FW01 | Firewall, routing, DNS, NTP and Suricata DMZ sensor | Deployed; IDS validation pending |
| WEB01 | Ubuntu server in the DMZ, Nginx, Auditd and Wazuh agent | Deployed |
| WS01 | Windows 11 corporate workstation, Sysmon and Wazuh agent | Deployed |
| DC01 | Windows Server 2025 domain controller, Sysmon and Wazuh agent | Deployed |
| SOC01 | Wazuh all-in-one, Rsyslog and centralized monitoring | Deployed |
| RED01 | Kali Linux attack simulation workstation | Planned |

## Results so far

| Result | Verified scope |
|---|---|
| **4 network zones, 16 baseline custom firewall rules** | Restricted administration, essential services and selected blocked connections; Phase 2 adds three narrow Wazuh exceptions |
| **19/19 initial network checks passed** | Linux and standalone Windows tests, including firewall log correlation |
| **12 organizational units, 7 groups, 9 active employee/admin accounts** | Structured identities and separation of privileges |
| **4 custom Group Policy Objects** | Workstation administration, role-specific auditing and PowerShell logging |
| **11/11 Windows logging scenarios passed** | 15 distinct event IDs, including logons, process execution and directory changes |
| **Central Windows alert ingestion observed** | Dashboard shows alerts from WS01 and DC01; three endpoint agents enrolled according to recovered deployment records |
| **Linux and firewall telemetry reported validated** | FIM lifecycle, web logs and native pfSense repeated-block alert 87702; Rsyslog, Logrotate and central group configurations exported; primary alert evidence and remaining exports pending |
| **Suricata DMZ sensor running** | Passive IDS on em3, blocking disabled; signature and EVE integration not yet validated |

For example, I diagnosed an incorrect local administrator group configuration, traced it to a missing target identifier in the Group Policy configuration, corrected it and verified both administrator and standard-user access. See the [investigation](docs/02-active-directory.md#6-delegate-workstation-administration). During monitoring integration, I also separated Syslog transport from decoding by introducing Rsyslog normalization after direct Wazuh decoding failed; see [firewall integration](docs/03-security-monitoring.md#6-integrate-firewall-logs).

## Skills demonstrated

- Network design: virtual networks, stateful filtering, NAT, DNS and time synchronization.
- Identity and access management: Active Directory, security groups, Kerberos authentication and least privilege.
- Windows security: centralized configuration, account lockout, endpoint protection, targeted audit rules and Sysmon telemetry.
- Security monitoring: Wazuh deployment, scoped agent connectivity, host telemetry, Auditd, file integrity monitoring, web logs, Syslog normalization and passive NIDS deployment.
- Security operations: controlled tests, firewall and Windows event analysis, cross-host correlation and troubleshooting.

## Scope and next milestone

The infrastructure and selected host/firewall monitoring flows are operational within the documented test scope. Phase 2 is not closed: Suricata's custom marker signature, local EVE JSON output and transport to Wazuh still need validation; exact installed configuration exports, retention and broader telemetry regression also remain pending. The [monitoring validation register](docs/reference/security-monitoring.md#ref-tests) distinguishes screenshot evidence, reported results and unfinished tests. Remaining infrastructure checks include post-domain network regression, historical DFSR diagnostics, full RED/WAN/IPv6 isolation and recovery verification.

No comprehensive attack detection coverage, automated response or CI/CD pipeline is claimed. All tests are performed on authorized lab assets. This is a segmented environment, not an air gap or a production security certification.

[Roadmap](ROADMAP.md) · [Changelog](CHANGELOG.md) · [Documentation conventions](CONTRIBUTING.md)
