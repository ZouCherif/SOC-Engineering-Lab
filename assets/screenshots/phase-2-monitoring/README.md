# Phase 2 — Monitoring evidence

Images selected from the operator-provided `SOC.zip` (100 PNG files; 31 from 4–6 December 2026). The 69 November captures belong to the earlier infrastructure/AD milestone and are not duplicated here. IDs follow chronological order of the December captures; gaps indicate omitted redundant or low-value intermediate screenshots. Timestamps are from filenames and are not forensic timestamps. Original images are copied byte-for-byte except the explicitly redacted images. The source archive is not included.

**Security:** M06 contains an opaque redaction of the installer password. Rotate that credential if it is still active; never commit the original screenshot. M01/M04 mask local system identifiers; M17 masks the device identifier. No claim is made that the screenshot evidence establishes every configuration value.

| ID | Capture | Original filename | Scope | Treatment |
|---|---|---|---|---|
| M01 | [M01-soc01-initial-os.png](M01-soc01-initial-os.png) | Capture d'écran 2026-12-04 224936.png | Initial Ubuntu 26.04.1 deployment; superseded by Ubuntu 24.04.5. | Redacted |
| M04 | [M04-soc01-network.png](M04-soc01-network.png) | Capture d'écran 2026-12-04 232139.png | Final SOC01 OS, IPv4, route and DNS. | Redacted |
| M05 | [M05-soc01-package-reachability.png](M05-soc01-package-reachability.png) | Capture d'écran 2026-12-04 232248.png | DNS lookup and HTTPS response 403 from package repository root; transport, not repository authorization. | Original |
| M06 | [M06-wazuh-installation.png](M06-wazuh-installation.png) | Capture d'écran 2026-12-04 235719.png | Installer completed; administrator credential permanently redacted. | Redacted |
| M07 | [M07-wazuh-dashboard.png](M07-wazuh-dashboard.png) | Capture d'écran 2026-12-05 000453.png | Dashboard accessible at SOC01; no remote agents registered at this point. | Original |
| M08 | [M08-host-memory-pressure.png](M08-host-memory-pressure.png) | Capture d'écran 2026-12-05 001656.png | Host memory use at 25.6/31.3 GiB (82%); point-in-time measurement. | Original |
| M12 | [M12-users-agent-firewall-rules.png](M12-users-agent-firewall-rules.png) | Capture d'écran 2026-12-05 195502.png | USERS-06 and USERS-07 inserted before USERS-04. | Original |
| M13 | [M13-windows-alerts.png](M13-windows-alerts.png) | Capture d'écran 2026-12-05 202456.png | DC01 and WS01 alerts including logon, logoff, process and Defender events. | Original |
| M14 | [M14-web01-platform.png](M14-web01-platform.png) | Capture d'écran 2026-12-05 214831.png | WEB01 OS and IPv4 address before agent work. | Original |
| M15 | [M15-offload-settings.png](M15-offload-settings.png) | Capture d'écran 2026-12-06 003302.png | TSO and LRO disable options checked; checksum disable option unchecked at capture time. Final value not established. | Original |
| M16 | [M16-suricata-package.png](M16-suricata-package.png) | Capture d'écran 2026-12-06 003336.png | pfSense package 7.0.10, engine dependency 8.0.7. | Original |
| M17 | [M17-fw01-platform.png](M17-fw01-platform.png) | Capture d'écran 2026-12-06 003406.png | pfSense CE 2.9.2-RELEASE and BIOS; device identifier redacted. | Redacted |
| M18 | [M18-et-open-selection.png](M18-et-open-selection.png) | Capture d'écran 2026-12-06 004229.png | ET Open selected and 12-hour interval; intermediate global settings. | Original |
| M22 | [M22-ids-engine-settings.png](M22-ids-engine-settings.png) | Capture d'écran 2026-12-06 004533.png | IDS blocking unchecked, AutoFP and default engine settings in editor. | Original |
| M24 | [M24-eve-editor-initial.png](M24-eve-editor-initial.png) | Capture d'écran 2026-12-06 005206.png | EVE file output enabled in editor; payload and protocol settings are intermediate, not final. | Original |
| M25 | [M25-anomaly-editor.png](M25-anomaly-editor.png) | Capture d'écran 2026-12-06 005333.png | Anomaly logging enabled in editor; application-layer only at time of capture. | Original |
| M26 | [M26-home-net-editor-initial.png](M26-home-net-editor-initial.png) | Capture d'écran 2026-12-06 010550.png | Pass-list editor before setting custom HOME_NET; not proof of final list. | Original |
| M27 | [M27-native-signatures.png](M27-native-signatures.png) | Capture d'écran 2026-12-06 011513.png | Six native app-layer event rules enabled by default. | Original |
| M28 | [M28-custom-rule-editor.png](M28-custom-rule-editor.png) | Capture d'écran 2026-12-06 150527.png | Custom HTTP rule entered; line truncated in screenshot. | Original |
| M29 | [M29-server-variables.png](M29-server-variables.png) | Capture d'écran 2026-12-06 151707.png | Default server variable editor, fields blank. | Original |
| M30 | [M30-port-variables.png](M30-port-variables.png) | Capture d'écran 2026-12-06 151717.png | Default port variables editor, fields blank. | Original |
| M31 | [M31-suricata-running.png](M31-suricata-running.png) | Capture d'écran 2026-12-06 151856.png | DMZ em3 running, blocking disabled; final observed state. | Original |

## Integrity

SHA-256 hashes of the published files (not the source originals when redacted) are recorded in [SHA256SUMS](SHA256SUMS). These hashes establish package integrity only.
