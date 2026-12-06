# Phase 2 — Monitoring screenshot evidence

Selected original screenshots from 4–6 December 2026 supporting the endpoint, firewall and network IDS monitoring milestone. IDs retain their original chronological numbering. Intermediate and superseded screenshots are not part of this walkthrough. Terminal and JSON proof of the actual monitoring tests is available in the [terminal evidence index](../../evidence/phase-2-monitoring/README.md).

**Security:** M06 masks the installer password permanently; rotate the credential if still active. M04 masks local system identifiers. Never publish the unredacted originals.

| ID | Capture | Original filename | Scope | Treatment |
|---|---|---|---|---|
| M04 | [M04-soc01-network.png](M04-soc01-network.png) | Capture d'écran 2026-12-04 232139.png | Final SOC01 OS, IPv4, route and DNS. | Redacted |
| M05 | [M05-soc01-package-reachability.png](M05-soc01-package-reachability.png) | Capture d'écran 2026-12-04 232248.png | DNS lookup and HTTPS response 403 from package repository root; transport, not repository authorization. | Original |
| M06 | [M06-wazuh-installation.png](M06-wazuh-installation.png) | Capture d'écran 2026-12-04 235719.png | Installer completed; administrator credential permanently redacted. | Redacted |
| M07 | [M07-wazuh-dashboard.png](M07-wazuh-dashboard.png) | Capture d'écran 2026-12-05 000453.png | Dashboard accessible at SOC01; no remote agents registered at this point. | Original |
| M12 | [M12-users-agent-firewall-rules.png](M12-users-agent-firewall-rules.png) | Capture d'écran 2026-12-05 195502.png | USERS-06 and USERS-07 inserted before USERS-04. | Original |
| M13 | [M13-windows-alerts.png](M13-windows-alerts.png) | Capture d'écran 2026-12-05 202456.png | DC01 and WS01 alerts including logon, logoff, process and Defender events. | Original |
| M14 | [M14-web01-platform.png](M14-web01-platform.png) | Capture d'écran 2026-12-05 214831.png | WEB01 OS and IPv4 address before agent work. | Original |
| M32 | [M32-wazuh-active-agents.png](M32-wazuh-active-agents.png) | image(20261206-162555).png | Three agents active, agent versions and visible group membership. | Original |
| M33 | [M33-dmz-agent-firewall-rule.png](M33-dmz-agent-firewall-rule.png) | image(20261206-162611).png | DMZ-06 before DMZ-04; scoped WEB01 agent access. | Original |
| M34a | [M34a-fim-web-content.png](M34a-fim-web-content.png) | image(20261206-162808).png | Three WEB01 web content lifecycle alerts. | Original |
| M34b | [M34b-fim-nginx-config.png](M34b-fim-nginx-config.png) | image(20261206-162821).png | Three WEB01 Nginx configuration lifecycle alerts; unrelated Windows events also visible. | Original |
| M35 | [M35-pfsense-correlated-alert.png](M35-pfsense-correlated-alert.png) | image(20261206-163106).png | Indexed rule 87702, level 10, matching historical timestamp. | Original |
| M36 | [M36-suricata-http-alert.png](M36-suricata-http-alert.png) | image(20261206-175937).png | Initial DMZ IDS HTTP marker alert, SID 1000001. | Original |
| M37 | [M37-suricata-wazuh-alert.png](M37-suricata-wazuh-alert.png) | image(20261206-185241).png | Indexed native Wazuh alert 86601, custom Suricata SID 1000001. | Original |
