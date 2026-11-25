# Changelog

Notable changes to the lab are recorded here. Git history contains detailed edits. No versioned release has been declared yet.

## Unreleased

### Added

- VMware network segmentation: four internal security zones and one NAT uplink.
- FW01: five active interfaces, automatic outbound NAT, internal DNS/NTP and 16 custom IPv4 interface rules.
- WEB01: Ubuntu Server 26.04.1 LTS, static addressing and Chrony using FW01.
- Nine WEB01 network acceptance tests with a dated report, five original screenshots and SHA-256 evidence index.
- Recovery snapshots for FW01 and WEB01 (creation reported; restoration not tested).
- Editable network topology and SVG export, architecture and component documentation.
- Dedicated roadmap, lightweight architecture decision IDs and documentation workflow.

### Changed

- Reorganized the README around demonstrated results, architecture and reproduction.
- Centralized the detailed firewall inventory and test evidence; reduced duplicate instructions and low-value troubleshooting narrative.

### Known limitations

- Full USERS/SOC/RED/WAN and IPv6 validation, backup verification and recovery tests remain pending.
- Wazuh, Active Directory, detection engineering and response automation are planned, not deployed.

See the [roadmap](ROADMAP.md) for remaining work and the [acceptance report](validation/network-acceptance-tests.md) for the exact test scope.
