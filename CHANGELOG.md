# Changelog

Notable changes to the lab are recorded here. Git history contains detailed edits. No versioned release has been declared yet.

## Unreleased

### Added

- Phase 2 checkpoint (4–6 December 2026): SOC01 Ubuntu 24.04.5 LTS, Wazuh all-in-one installation, restricted management and agent enrollment; service and index health reported.
- Three per-host agent access exceptions, Windows native/Sysmon collection, WEB01 Auditd, FIM and Nginx log monitoring; selected positive and negative telemetry tests recorded.
- FW01 remote firewall logging via Rsyslog normalization to `/var/log/pfsense/filter.log`, reported native rule 87702 alert and log rotation validation.
- Suricata package 7.0.10 / engine 8.0.7 on DMZ em3, passive IDS running; custom HTTP marker rule prepared, detection and SIEM transport pending.
- Monitoring walkthrough, technical reference, validation register, editable topology and selected dated screenshots with SHA-256 integrity index and explicit redactions.

- DC01: Windows Server 2025 AD DS forest, DNS forwarding, domain time hierarchy, HQ-SITE and USERS subnet mapping.
- Identity architecture: 12 custom OUs, seven security groups, nine enabled accounts and validated AGDLP nesting in a user token.
- WS01 domain join, secure channel, Kerberos and scoped workstation administration; corrected GPP target SID and removed the unintended local group.
- Four custom GPOs, domain password/lockout policy, role-specific advanced audit policies, command-line capture and PowerShell logging.
- Circular Windows event log sizing, targeted AD SACLs, 11 telemetry scenarios covering 15 event IDs, and native security baseline checks.
- AD deployment, policy and acceptance documentation; correlated event evidence and DFSR investigation.

- VMware network segmentation: four internal security zones and one NAT uplink.
- FW01: five active interfaces, automatic outbound NAT, internal DNS/NTP and 16 custom IPv4 interface rules.
- WEB01: Ubuntu Server 26.04.1 LTS, static addressing and Chrony using FW01.
- Nine WEB01 network acceptance tests with a dated report, five original screenshots and SHA-256 evidence index.
- WS01: Windows 11 Pro, native security controls, static IPv4, VMware Tools and internal NTP.
- Ten WS01 network acceptance tests with firewall log correlation.
- Recovery snapshots for FW01, WEB01 and WS01 (creation reported; restoration not tested).
- Editable network topology and SVG export, architecture and component documentation.
- Dedicated roadmap, lightweight architecture decision IDs and documentation workflow.

### Changed

- Recovered all eight matching Sysmon records from the 5 December manager JSON archive; confirmed selected Windows telemetry collection end to end and recorded sample event-to-archive timestamp differences, not detection latency.

- Recovered WS01's active Sysmon configuration display and four original local records, confirming all eight historical local tests across both Windows endpoints. Recorded different configuration hashes without assuming their cause.

- Recovered and published the DC01 Sysmon baseline (schema 4.91) and original selected event fields for process creation, network connection, file creation and DNS; distinguished local validation from manager-side receipt.

- Restored the original simple topology layout for the README, with SOC01 marked operational; detailed telemetry flow diagram remains in Chapter 03. Preserved the historical Phase 1 topology.
- Added the original selected JSON fields for pfSense alert 87702 and confirmed the localfile input and UFW defaults.
- Documented WEB01's exact persistent Auditd baseline (14 loaded rules), Nginx site and active status of the three monitoring/application services from 6 December terminal exports; subsequent archive recovery confirmed six FIM and three Nginx alerts and the current Auditd alert inventory.

- Updated README, roadmap and architecture to distinguish the Phase 1 baseline from the Phase 2 monitoring checkpoint. Kept historical tests and the first two chapters unchanged.
- Reorganized the documentation into two chronological walkthroughs and two optional technical references, preserving configuration recipes, historical test evidence and all original screenshots.
- Simplified the project overview, explained technical terms in context, embedded relevant evidence beside implementation steps, and added chapter navigation.

- Updated the architecture and inventory for the domain-joined workstation and deployed DC01.
- Reorganized the README around demonstrated results, architecture and reproduction.
- Centralized the detailed firewall inventory and test evidence; reduced duplicate instructions and low-value troubleshooting narrative.

### Known limitations

- Additional USERS/SOC/RED/WAN and IPv6 validation, backup verification and recovery tests remain pending.
- DFSREvent still reports historical initialization warnings; current SYSVOL state and functional checks pass. Coordinated snapshots are proposed, not confirmed; AD restore is untested.
- Several Phase 2 configuration files and primary alert/log evidence were not recovered. The reference explicitly distinguishes historical operator reports, screenshot observations and proposed verification recipes. Rsyslog, Logrotate, six central agent group files and native pfSense rule definitions were recovered from 6 December terminal exports. Wazuh localfile, UFW defaults and original pfSense alert fields were subsequently confirmed. DC01 Sysmon XML, matching displayed WS01 filters and eight local event records were recovered; the displayed configuration hashes differ and WS01 XML, effective endpoint settings, exact HTTP status fields and selected raw Auditd records remain pending.
- Suricata running does not establish a successful signature match, EVE output or SIEM transport. Comprehensive detection engineering and response automation remain planned.

See the [roadmap](ROADMAP.md) for remaining work and the [WEB01 report](docs/reference/network.md#ref-web-tests), [WS01 report](docs/reference/network.md#ref-workstation-tests) and [monitoring validation register](docs/reference/security-monitoring.md#ref-tests) for the exact test scope.
