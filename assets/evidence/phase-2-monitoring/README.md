# Phase 2 — Terminal evidence

- [pfSense rule 87702 alert](pfsense-87702.json): selected original fields exported from SOC01 `/var/ossec/logs/alerts/alerts.json` by the operator using `jq` on 6 December 2026. JSON reformatted for readability; field values preserved. This is not a full raw alert or a forensic acquisition. The native MITRE mapping is not proof of brute force.

- [pfSense indexed normalized messages](pfsense-87702-indexed-messages.json): selected original fields from the dashboard JSON detail of the same alert, including the triggering message and 11 previous messages. This is a selection, not the full index document or all 18 rule matches.

- [WEB01 FIM and Nginx alert fields](web01-fim-nginx.json): nine selected original records from the 5 December compressed Wazuh alert archive, recovered on 6 December. Re-formatted as a JSON array, with values preserved; no raw messages or sensitive file contents included.
- [WEB01 current alert inventory](web01-alert-inventory.md): counts aggregated from the operator's 6 December terminal output for agent 003; evidence of ingestion, not attack frequency.

- [DC01 Sysmon baseline XML](sysmon-baseline.xml): original configuration text exported on 6 December, transcribed without claiming byte-for-byte identity.
- [DC01 Sysmon local events](dc01-sysmon-events.md): selected original fields from four local Windows event records; matching manager records are linked below.

- [WS01 Sysmon local events](ws01-sysmon-events.md): selected original fields from four local Windows event records and active configuration summary; matching manager records are linked below.

- [Sysmon manager archive evidence](sysmon-manager-events.json): selected original fields from eight records in `ossec-archive-05.json.gz`, recovered on 6 December. Matches the local records from both Windows hosts. Omitted unrelated fields; not a full raw archive or alert export.

See the [validation register](../../../docs/reference/security-monitoring.md#ref-tests).
