
# SOC Engineering Lab

> Enterprise Security Monitoring, Detection Engineering & Automated Incident Response

![Status](https://img.shields.io/badge/Status-In%20Development-orange)
![Infrastructure](https://img.shields.io/badge/Infrastructure-VMware-blue)
![Firewall](https://img.shields.io/badge/Firewall-pfSense-red)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh%20(Planned)-lightgrey)
![License](https://img.shields.io/badge/Environment-Private%20Lab-lightgrey)

## Overview

This project aims to design, implement, and validate an enterprise-like
Security Operations Center (SOC) within a controlled virtual environment.

Rather than simply deploying security tools, the project focuses on
building a functional security architecture, engineering reliable
detections, investigating security incidents, and automating defensive
operations.

The infrastructure is developed incrementally, with each implementation
phase supported by technical documentation, security considerations,
and measurable validation tests.

## Objectives

- Design a segmented and secure enterprise network.
- Centralize network, endpoint, and application telemetry.
- Develop and validate custom detection rules.
- Map detection capabilities to MITRE ATT&CK.
- Evaluate security controls through controlled adversary simulations.
- Perform threat hunting and incident investigations.
- Automate alert enrichment and incident response.
- Implement Detection as Code with automated testing and CI/CD.
- Ensure infrastructure reproducibility and maintainability.

## Architecture

The laboratory is organized into four internal security zones,
connected through a centralized pfSense firewall.

| Zone | Network | Purpose |
|---|---|---|
| USERS | 10.10.10.0/24 | Workstations and Active Directory |
| DMZ | 10.10.20.0/24 | Application servers |
| SOC | 10.10.30.0/24 | Security monitoring and administration |
| RED | 10.10.40.0/24 | Controlled adversary simulation |
| WAN | 192.168.51.0/24 | Internet access through VMware NAT |

All inter-zone traffic is routed and filtered through pfSense.
Internet access is restricted according to each zone's operational
requirements.

![Network Architecture](assets/diagrams/network-topology.svg)

*Figure 1 — Segmented network architecture and planned
security infrastructure.*

## Infrastructure

| Host | Operating System | Role | Status |
|---|---|---|---|
| FW01 | pfSense CE | Firewall and routing | Operational |
| WEB01 | Ubuntu Server 26.04 LTS | Application server | Operational |
| WS01 | Windows 11 Pro | User workstation | Planned |
| DC01 | Windows Server | Active Directory | Planned |
| SOC01 | Ubuntu Server 24.04 LTS | SIEM and security monitoring | Planned |
| RED01 | Kali Linux | Adversary simulation | Planned |

## Technology Stack

### Infrastructure and Network Security

- VMware Workstation Pro
- pfSense
- Ubuntu Server
- Windows 11
- Active Directory (planned)

### Security Monitoring and Detection (planned)

- Wazuh
- Suricata
- Sysmon
- Auditd
- Sigma
- MITRE ATT&CK

### Validation and Automation (planned)

- Atomic Red Team
- Python
- REST APIs
- GitHub Actions
- Ansible

## Project Roadmap

### Phase 1 - Network Infrastructure

- [x] Infrastructure design and resource allocation
- [x] Virtual network configuration
- [x] Firewall deployment
- [x] Network segmentation and filtering
- [x] NAT, DNS and NTP configuration
- [x] Linux server deployment
- [x] DMZ network acceptance tests
- [ ] Windows workstation deployment
- [ ] Active Directory deployment
- [ ] Full infrastructure validation

### Phase 2 - Security Monitoring

- [ ] Wazuh deployment
- [ ] Endpoint telemetry collection
- [ ] Network telemetry collection
- [ ] Log retention and normalization

### Phase 3 - Detection Engineering

- [ ] Custom detection rules
- [ ] MITRE ATT&CK mapping
- [ ] False positive analysis
- [ ] Controlled adversary simulations
- [ ] Detection coverage assessment

### Phase 4 - Security Operations

- [ ] Threat hunting
- [ ] Incident investigation
- [ ] Alert enrichment
- [ ] Automated response playbooks

### Phase 5 - Detection as Code

- [ ] Detection validation framework
- [ ] Automated regression testing
- [ ] CI/CD pipeline
- [ ] Controlled detection deployment

### Phase 6 - Hardening and Reproducibility

- [ ] Infrastructure hardening
- [ ] Deployment automation
- [ ] Backup and recovery validation
- [ ] Final security assessment

## Current Results

The initial network infrastructure has been implemented
and partially validated.

| Metric | Result |
|---|---|
| Configured security zones | 4 |
| Active firewall interfaces | 5 |
| Custom firewall rules | 16 |
| Operational virtual machines | 2 |
| WEB01 network acceptance tests | 9/9 passed |

Validated security controls include:

- Restricted firewall administration.
- Blocking of tested DMZ-to-SOC connections.
- Internal DNS resolution.
- External DNS blocking over UDP port 53.
- Controlled outbound HTTPS access.
- Centralized NTP synchronization.
- Firewall event logging.

These results apply to the current infrastructure baseline.
Full inter-zone validation will be performed as additional
systems are deployed.


## Documentation

The project documentation is maintained alongside the implementation,
providing technical details, architecture decisions, security considerations,
and validation results.

### Network Architecture

| Document | Description |
|---|---|
| [Network Architecture](architecture/network-topology.md) | Network design, trust boundaries, architecture decisions and security limitations |
| [IP Addressing Plan](architecture/ip-addressing.md) | Network allocation, interface assignments, endpoint inventory, DNS and NTP configuration |
| [Firewall Policy](architecture/firewall-policy.md) | Firewall rules, traffic flow matrix, security controls and validation evidence |



### Infrastructure

| Document | Description |
|---|---|
| [Virtualization Infrastructure](infrastructure/vmware/virtual-networks.md) | VMware configuration, resource allocation, virtual networks, isolation and snapshot strategy |
| [pfSense Deployment](infrastructure/pfsense/installation.md) | Firewall installation, resource allocation and initial deployment |
| [pfSense Configuration](infrastructure/pfsense/configuration.md) | Interface configuration, NAT, DNS, NTP, management hardening and troubleshooting |
| [WEB01 Deployment](infrastructure/web01/installation.md) | Ubuntu Server installation, virtual machine specification and deployment |
| [WEB01 Configuration](infrastructure/web01/configuration.md) | Static networking, Chrony synchronization, troubleshooting and security validation |


### Validation and Testing

| Document | Description |
|---|---|
| [Network Acceptance Tests](validation/network-acceptance-tests.md) | Test procedures, acceptance criteria, observed results and firewall event correlation |
| [Network Test Evidence](assets/screenshots/phase-1-network/README.md) | Original screenshots, evidence inventory and SHA-256 checksums |

## Security and Ethics

All security experiments are conducted exclusively within
an isolated, authorized laboratory environment.

No production systems or third-party infrastructure are targeted.

Sensitive configuration files, credentials, and private data
are excluded from this repository.

## Project Status

Currently in Phase 1 - Network Infrastructure.

This project is under active development.
