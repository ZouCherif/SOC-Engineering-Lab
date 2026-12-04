# SOC Engineering Lab

**Building a security operations environment, from network design to detection engineering.**

![Project status](https://img.shields.io/badge/Status-In%20development-orange)
![Infrastructure](https://img.shields.io/badge/Infrastructure-VMware-blue)
![Identity](https://img.shields.io/badge/Identity-Active%20Directory-blue)

I am building a virtual enterprise network to understand how security controls, endpoint activity and network events can be turned into useful security detections. The project starts with a working corporate environment, then moves toward centralized monitoring, controlled attack simulations, incident investigation and automated response.

## Start here

| Chapter | What I built | Status |
|---|---|---|
| [01 — Network infrastructure](docs/01-network-infrastructure.md) | Segmented network, pfSense firewall, Linux server and Windows workstation | Operational baseline |
| [02 — Active Directory and Windows security](docs/02-active-directory.md) | Corporate identities, domain join, delegated administration, security policies and event logging | Operational baseline |
| 03 — Security monitoring | Wazuh, Windows and Linux agents, network telemetry | Next |
| 04 — Detection engineering | Custom rules, controlled simulations and detection validation | Planned |
| 05 — Security operations | Threat hunting, investigations and response playbooks | Planned |
| 06 — Detection as code | Python validation framework, regression tests and CI/CD | Planned |
| 07 — Hardening and recovery | Final isolation review, deployment automation and recovery tests | Planned |

Read the chapters in order. Each explains the goal, the configuration, the reason behind the decision and the observed result. Detailed commands and historical evidence are available in optional [technical references](docs/reference/network.md) and [Windows reference](docs/reference/windows.md).

## Architecture

![Current network architecture with four operational VMs and two planned endpoints](assets/diagrams/network-topology.svg)

The lab runs on a Windows host using VMware Workstation Pro. Four separate virtual networks organize employees, application servers, security monitoring and future attack simulations. A pfSense firewall controls traffic between those networks.

| System | Purpose | Status |
|---|---|---|
| FW01 | Firewall, routing, DNS and time synchronization | Deployed |
| WEB01 | Ubuntu server in the DMZ (application zone) | Deployed |
| WS01 | Windows 11 corporate workstation | Deployed |
| DC01 | Windows Server 2025 domain controller | Deployed |
| SOC01 | Wazuh security monitoring server | Planned |
| RED01 | Kali Linux attack simulation workstation | Planned |

## Results so far

| Result | Verified scope |
|---|---|
| **4 network zones, 16 custom firewall rules** | Restricted administration, essential services and selected blocked connections |
| **19/19 initial network checks passed** | Linux and standalone Windows tests, including firewall log correlation |
| **12 organizational units, 7 groups, 9 active employee/admin accounts** | Structured identities and separation of privileges |
| **4 custom Group Policy Objects** | Workstation administration, role-specific auditing and PowerShell logging |
| **11/11 Windows logging scenarios passed** | 15 distinct event IDs, including logons, process execution and directory changes |

For example, I diagnosed an incorrect local administrator group configuration, traced it to a missing target identifier in the Group Policy configuration, corrected it and verified both administrator and standard-user access. See the [investigation](docs/02-active-directory.md#6-delegate-workstation-administration).

## Skills demonstrated

- Network design: virtual networks, stateful filtering, NAT, DNS and time synchronization.
- Identity and access management: Active Directory, security groups, Kerberos authentication and least privilege.
- Windows security: centralized configuration, account lockout, endpoint protection and targeted audit rules.
- Security operations: controlled tests, firewall and Windows event analysis, cross-host correlation and troubleshooting.

## Scope and next milestone

The infrastructure and native Windows event generation are operational within the tested scope. Wazuh is not installed yet; no central ingestion, custom detections or automated response are claimed. Remaining checks include post-domain network regression, historical DFSR diagnostics, full RED/WAN/IPv6 isolation and recovery verification.

All tests are performed on authorized lab assets. This is a segmented environment, not an air gap or a production security certification.

[Roadmap](ROADMAP.md) · [Changelog](CHANGELOG.md) · [Documentation conventions](CONTRIBUTING.md)
