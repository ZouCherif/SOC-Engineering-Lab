# Project Roadmap

[Project overview](README.md) · [Changelog](CHANGELOG.md)

Implementation backlog, not a list of delivered capabilities. Phase 1 operational baseline is documented; remaining closure checks are tracked below. The Phase 2 monitoring baseline is validated and documented; Phase 3 is the next milestone. Deferred hardening and reproducibility checks remain visible. Check an item only after implementation, validation and documentation.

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

[Chapter 03 — Security monitoring](docs/03-security-monitoring.md) · [Technical reference and validation register](docs/reference/security-monitoring.md) · [Evidence](assets/screenshots/phase-2-monitoring/README.md)

- [x] Wazuh deployment (all-in-one stack; dashboard observed)
- [x] Enroll three endpoints and centralize selected Windows and Linux security events (8/8 Sysmon records, 6/6 FIM alerts, Auditd and Nginx ingestion)
- [x] Integrate pfSense firewall logs and validate a native repeated-block alert
- [x] Configure local log normalization and rotation (rotation reported; configuration exported)
- [x] Deploy Suricata DMZ IDS; validate custom HTTP signature, EVE TCP transport, native Wazuh rule 86601 and indexed alert
- [x] Validate EVE rotation on FW01 and SOC01, repeat detection after rotation, restore temporary HTTP access policy and check service/agent health
- [x] Verify firewall detection after rotation (20/20 HTTPS attempts denied; new native 87702 alert)
- [x] Verify final endpoint and collector regression within the selected scope (fresh alerts from all three endpoints, active services and restored network policy)
- [x] Document and close the monitoring baseline ([validation register](docs/reference/security-monitoring.md#ref-tests))

Scope closed on 6 December 2026. Index lifecycle and extended configuration/recovery checks are deferred to Phase 6; wider detection coverage and false-positive analysis belong to Phase 3.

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
- [ ] Wazuh index lifecycle management (ISM), capacity review and retention/expiry validation; no policy deployed in Phase 2
- [ ] Extended monitoring configuration and resilience checks (effective agent policies, IDS transport security, restart/outage recovery and loss accounting)
- [ ] Deployment automation
- [ ] Backup and recovery validation
- [ ] Final security assessment

## Exit criteria

Chapter numbers follow the chronological reading path; implementation phases retain the original project numbering. Each phase requires a documented scope, verified configuration, positive and negative tests where applicable, evidence, known limitations and recovery considerations. Update the architecture and README as implementation changes. See the [documentation and change workflow](CONTRIBUTING.md).

Planned technologies: Wazuh, Sysmon, auditd, Suricata, Sigma (rule translation or equivalent implementation as needed), MITRE ATT&CK, Atomic Red Team, Python, REST APIs, GitHub Actions and Ansible (if useful). Active Directory, native Windows logging and Wazuh are operational within the documented scope. Sysmon and Linux monitoring are deployed and validated within the selected documented scope. Suricata IDS is deployed and validated within the selected DMZ test scope. Comprehensive detection engineering, automated response and CI remain pending.
