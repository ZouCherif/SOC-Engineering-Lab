# Phase 2 — Final monitoring validation

6 December 2026, CET unless specified. Selected terminal excerpts and summarized observations from the operator; not a full transcript.

## Firewall detection after rotation

At 20:38:30 the operator observed:

```text
5251382 -rw-r----- 1 syslog adm 75K Dec  6 20:34 filter.log
5251440 -rw-r----- 1 syslog adm 987 Dec  6 00:18 filter.log.1
```

The previous last rule 87702 alert was at 18:47:56.722, from WS01 to an external IP. A new controlled test on WEB01 ran 20 curl attempts to https://10.10.30.10/ with a one-second timeout, all returning exit code 28. No new firewall exceptions or forced rotation were required. The normalized log showed 21 block lines between 20:38:58 and 20:39:18, including a retransmission with the same source port and sequence number. This is not 21 separate connections or attacks.

Selected nearby block line (not the triggering source port):

```text
Dec  6 20:39:16 fw01.corp.example.test filterlog[16647]: 1,114,,1795623733,em3,match,block,in,4,0x0,,64,46129,0,DF,6,tcp,60,10.10.20.10,10.10.30.10,55828,443,0,S,691591458,,64240,,mss;sackOK;TS;nop;wscale
```

The new manager alert export reports timestamp 2026-12-06T20:39:16.041+0100, rule 87702, level 10, frequency 18, firedtimes 1, source 10.10.20.10:55816, destination 10.10.30.10:443, action block, protocol tcp, tracker/id 1795623733, location /var/log/pfsense/filter.log. The matching source-port line in the normalized output is at 20:39:15:

```text
Dec  6 20:39:15 fw01.corp.example.test filterlog[16647]: 1,114,,1795623733,em3,match,block,in,4,0x0,,64,55122,0,DF,6,tcp,60,10.10.20.10,10.10.30.10,55816,443,0,S,3876825878,,64240,,mss;sackOK;TS;nop;wscale
```

Native T1110 mapping does not establish brute-force authentication. The test validates live manager detection after the historical rotation, not loss-free collection or indexing of this second alert.

## Final endpoint regression

- WS01 and DC01: Get-Service WazuhSvc,Sysmon returned Running for both services on both machines. whoami.exe /all completed on each, with expected administrative account context. Full tokens omitted.
- WEB01: wazuh-agent, auditd, nginx each active; sudo whoami returned root; local curl -I http://10.10.20.10/ returned HTTP/1.1 200 OK at 19:48:38 GMT.
- SOC01: agent_control -l showed all three remote agents 001 WS01, 002 DC01 and 003 WEB01 Active; manager 000 Active/Local.

Selected original alert summary fields:

| Time CET | Agent | Rule | Description |
|---|---|---|---|
| 20:47:40.720 | WS01 | 92106 | Windows System process activity over SMB port - Possible suspicious access to Windows admin shares |
| 20:47:40.724 | WS01 | 92105 | Possible suspicious access to Windows admin shares |
| 20:47:51.025 | WS01 | 67027 | A process was created. |
| 20:48:00.203 | WS01 | 67027 | A process was created. |
| 20:49:04.971 | DC01 | 60106 | Windows Logon Success |
| 20:49:04.980 | DC01 | 60137 | Windows User Logoff |
| 20:49:04.987 | DC01 | 92900 | LSASS read access by Microsoft Defender MsMpEng.exe (possible credential dump, native description summarized) |
| 20:48:39.219 | WEB01 | 80792 | Audit: Command: /usr/bin/systemctl. |
| 20:48:39.275 | WEB01 | 80792 | Audit: Command: /usr/lib/cargo/bin/coreutils/whoami. |

The WEB01 jq scan of the active alerts.json reported "Unfinished string at EOF at line 5302, column 475" after emitting complete records, consistent with a possible concurrent write; persistence was not rechecked. This does not invalidate the complete preceding records. These summaries prove fresh central alert receipt, not exact matching of every test process or full telemetry coverage. Windows SMB and Defender LSASS alerts are investigation candidates, not established false positives.

## Index inventory and retention decision

Dashboard inspection showed 23 indexes total, three daily alert indexes green and unmanaged by policy, and no existing State Management policies:

| Index | Documents | Displayed size |
|---|---:|---:|
| wazuh-alerts-4.x-2026.12.04 | 295 | 1mb |
| wazuh-alerts-4.x-2026.12.05 | 5800 | 10.8mb |
| wazuh-alerts-4.x-2026.12.06 | 4713 | 9.9mb |

Total: 10,808 documents and approximately 21.7 MB at inspection. Earlier same-session disk output: 87G available, 23% used. I deferred ISM to Phase 6 rather than enable automatic deletion now. No policy was deployed as part of this milestone. Local firewall and EVE rotation remain operational. Capacity and index retention must be reviewed as the lab grows.
