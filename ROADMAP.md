# Project Roadmap

[Project overview](README.md) · [Changelog](CHANGELOG.md)

Implementation backlog, not a list of delivered capabilities. Phase 1 operational baseline is documented; remaining closure checks are tracked below. Next engineering milestone: Wazuh. Check an item only after implementation, validation and documentation.

## Phase 1 — Network infrastructure and Active Directory

[Chapter 01 — Network](docs/01-network-infrastructure.md) · [Chapter 02 — Active Directory](docs/02-active-directory.md)

- [x] Infrastructure design and resource allocation
- [x] Virtual network configuration
- [x] Firewall deployment
- [x] Baseline IPv4 segmentation and filtering (selected flows validated)
- [x] NAT, DNS and NTP configuration
- [x] Linux server deployment
- [x] DMZ network acceptance tests
- [x] Windows workstation deployment and USERS acceptance tests
- [x] Active Directory deployment, DNS, domain join and Group Policy
- [x] Native Windows security baseline, advanced auditing and PowerShell logging
- [x] Eleven controlled Windows telemetry validation scenarios (15 event IDs)
- [ ] Repeat impacted network checks after domain join; verify DFSREvent after historical warnings age out
- [ ] Confirm coordinated DC01/WS01 recovery snapshots and supported AD backup
- [ ] Full infrastructure validation, including RED, WAN, floating rules, port forwards and IPv6

## Phase 2 - Security Monitoring

- [ ] Wazuh deployment
- [ ] Endpoint telemetry collection
- [ ] Network telemetry collection
- [ ] Log retention and normalization

## Phase 3 - Detection Engineering

- [ ] Custom detection rules
- [ ] MITRE ATT&CK mapping
- [ ] False positive analysis
- [ ] RED01 deployment and controlled adversary simulations
- [ ] Detection coverage assessment

## Phase 4 - Security Operations

- [ ] Threat hunting
- [ ] Incident investigation
- [ ] Alert enrichment
- [ ] Automated response playbooks

## Phase 5 - Detection as Code

- [ ] Python detection validation framework (positive and benign test cases, API integration)
- [ ] Automated regression testing
- [ ] CI/CD pipeline
- [ ] Controlled detection deployment

## Phase 6 - Hardening and Reproducibility

- [ ] Infrastructure hardening
- [ ] Deployment automation
- [ ] Backup and recovery validation
- [ ] Final security assessment

## Exit criteria

Chapter numbers follow the chronological reading path; implementation phases retain the original project numbering. Each phase requires a documented scope, verified configuration, positive and negative tests where applicable, evidence, known limitations and recovery considerations. Update the architecture and README as implementation changes. See the [documentation and change workflow](CONTRIBUTING.md).

Planned technologies: Wazuh, Sysmon, auditd, Suricata, Sigma (rule translation or equivalent implementation as needed), MITRE ATT&CK, Atomic Red Team, Python, REST APIs, GitHub Actions and Ansible (if useful). Active Directory and native Windows logging are operational. No SIEM, detections, automated response or CI pipeline is operational yet.
