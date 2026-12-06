# Changelog

Notable changes to the lab are recorded here. Git history contains detailed edits. No versioned release has been declared yet.

## Unreleased

### Added

- Phase 2 closure (6 December 2026): repeated native pfSense 87702 detection after rotation, 20/20 HTTPS attempts denied, fresh endpoint alerts and active services confirmed. Recorded the selected regression evidence and initial false-positive investigation candidates.

- Suricata DMZ IDS (6 December 2026): ET Open, custom HTTP test signature SID 1000001, EVE JSON forwarding via Syslog-ng TCP 5514 and dedicated Rsyslog input; indexed native Wazuh rule 86601 verified.
- EVE rotation on FW01 and SOC01; verified automatic collection continuity and a second manager alert after both rotations. Restored temporary HTTP exceptions and validated the firewall denial, five active services, three active agents and a 100-line valid JSON sample.

- Phase 2 checkpoint (4–6 December 2026): SOC01 Ubuntu 24.04.5 LTS, Wazuh all-in-one installation, restricted management and agent enrollment; service and index health reported.
- Three per-host agent access exceptions, Windows native/Sysmon collection, WEB01 Auditd, FIM and Nginx log monitoring; selected positive and negative telemetry tests recorded.
- FW01 remote firewall logging via Rsyslog normalization; native repeated-block alert verified and local log rotation configured.
- Selected end-to-end monitoring tests: eight matched Sysmon records, six FIM alerts, Nginx and Auditd ingestion, and firewall correlation evidence.
- Monitoring walkthrough, deployed configuration reference, validation register and selected screenshot and terminal evidence.

- DC01: Windows Server 2025 AD DS forest, DNS forwarding, domain time hierarchy, HQ-SITE and USERS subnet mapping.
- Identity architecture: 12 custom OUs, seven security groups, nine enabled accounts and validated AGDLP nesting in a user token.
- WS01 domain join, secure channel, Kerberos and scoped workstation administration; corrected GPP target SID and removed the unintended local group.
- Four custom GPOs, domain password/lockout policy, role-specific advanced audit policies, command-line capture and PowerShell logging.
- Circular Windows event log sizing, targeted AD SACLs, 11 telemetry scenarios covering 15 event IDs, and native security baseline checks.
- AD deployment, policy and acceptance documentation; correlated event evidence and DFSR investigation.

- VMware network segmentation: four internal security zones and one NAT uplink.
- FW01: five active interfaces, automatic outbound NAT, internal DNS/NTP and 16 custom IPv4 interface rules.
- WEB01: Ubuntu Server 26.04.1 LTS, static addressing and Chrony using FW01.
- Nine WEB01 network acceptance tests with a dated report, five original screenshots.
- WS01: Windows 11 Pro, native security controls, static IPv4, VMware Tools and internal NTP.
- Ten WS01 network acceptance tests with firewall log correlation.
- Recovery snapshots for FW01, WEB01 and WS01 (creation reported; restoration not tested).
- Editable network topology and SVG export, architecture and component documentation.
- Dedicated roadmap, lightweight architecture decision IDs and documentation workflow.

### Changed

- Deferred automatic Wazuh index deletion/retention to Phase 6 after inspecting the current index inventory; no ISM policy deployed. Closed the monitoring baseline and made Detection Engineering the next milestone.

- Increased Rsyslog maximum message size to 64 KiB after identifying split EVE statistics records; isolated and compressed the mixed pre-fix log locally. Added Suricata reference, selected original JSON and screenshots.

- Added dashboard evidence of three active agents, six file integrity alerts and the indexed firewall correlation alert; confirmed DMZ rule ordering and preserved the original normalized firewall messages.

- Added restricted agent access without relaxing the inter-zone policy; separated endpoint collection from firewall Syslog reception.
- Extended WEB01 with Nginx, Auditd and real-time file monitoring; verified the selected Windows and Linux monitoring flows.
- Aligned the README and chapter structure with the original project documentation; separated implementation, configuration reference and evidence. Deferred unfinished network IDS documentation.

- Reorganized the documentation into two chronological walkthroughs and two optional technical references, preserving configuration recipes, historical test evidence and all original screenshots.
- Simplified the project overview, explained technical terms in context, embedded relevant evidence beside implementation steps, and added chapter navigation.

- Updated the architecture and inventory for the domain-joined workstation and deployed DC01.
- Reorganized the README around demonstrated results, architecture and reproduction.
- Centralized the detailed firewall inventory and test evidence; reduced duplicate instructions and low-value troubleshooting narrative.

### Known limitations

- Additional USERS/SOC/RED/WAN and IPv6 validation, backup verification and recovery tests remain pending.
- DFSREvent still reports historical initialization warnings; current SYSVOL state and functional checks pass. Coordinated snapshots are proposed, not confirmed; AD restore is untested.
- The selected monitoring regression and firewall-specific post-rotation detection are complete. Effective endpoint configuration exports, wider detection coverage and index lifecycle management remain future work. Suricata is validated on the selected HTTP test; loss-free delivery, TLS transport, wider IDS coverage and restart recovery are not established. See the roadmap and validation register for scope.

See the [roadmap](ROADMAP.md) for remaining work and the [WEB01 report](docs/reference/network.md#ref-web-tests), [WS01 report](docs/reference/network.md#ref-workstation-tests) and [monitoring validation register](docs/reference/security-monitoring.md#ref-tests) for the exact test scope.
