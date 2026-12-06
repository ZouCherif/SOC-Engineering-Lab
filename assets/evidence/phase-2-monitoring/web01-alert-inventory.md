# WEB01 — Current alert inventory (6 December 2026)

Source: operator terminal output on SOC01, querying `/var/ossec/logs/alerts/alerts.json` for agent 003, grouping by rule ID and description. Counts below aggregate the description groups by rule ID. This is a point-in-time current-file inventory, not the complete deployment history.

| Rule ID | Count | Observed description or category |
|---|---:|---|
| 23502 | 308 | Vulnerability reported resolved due to agent or feed update |
| 2902 | 78 | New dpkg package installed |
| 2904 | 131 | Dpkg package half configured |
| 510 | 20 | Host-based anomaly detection event (rootcheck) |
| 5402 | 5 | Successful sudo to ROOT executed |
| 5501 | 6 | PAM login session opened |
| 5502 | 6 | PAM login session closed |
| 5715 | 1 | sshd authentication success |
| 5742 | 1 | sshd connection timed out |
| 80730 | 237 | Auditd: SELinux permission check |
| 80792 | 107 | Audit: Command (various executable paths) |

The two Auditd rule counts confirm central alert ingestion. They do not establish that SELinux is enforcing, that the command executions were malicious, or that each file-watch rule was tested. Vulnerability alert counts may repeat CVEs across packages and reflect feed changes; no manual remediation count is inferred. Rootcheck alerts are not confirmed compromises.

The selected historical FIM and Nginx alerts were absent from the current file but recovered in the 5 December archive: [original selected alert fields](web01-fim-nginx.json). The archive was listed at 787K compressed, with a corresponding checksum file. Checksum verification was not performed on the source system.
