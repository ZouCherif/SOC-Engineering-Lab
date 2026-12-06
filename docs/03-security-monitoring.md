# 03 — Security monitoring

[Home](../README.md) | [← 02 — Active Directory](02-active-directory.md) | **03 — Security monitoring**

**Goal:** Turn the segmented corporate network into a monitored environment by centralizing endpoint and firewall events, validating telemetry at its source and at the SIEM, and deploying a passive network intrusion detection sensor.

**Milestone:** 4–6 December 2026. Wazuh and endpoint monitoring are operational within the observed test scope; pfSense log ingestion and a repeated-block alert were reported working. Suricata is running on the DMZ, but its detection and SIEM transport have not yet been validated. Phase 2 remains in progress.

The main chapter describes the work and its results. The [technical reference](reference/security-monitoring.md) contains recovered settings, test records, reproduction checks and missing configuration exports. [Evidence index](../assets/screenshots/phase-2-monitoring/README.md).

## Contents

1. [Monitoring architecture](#1-monitoring-architecture)
2. [Deploy and secure Wazuh](#2-deploy-and-secure-wazuh)
3. [Enroll the endpoints without weakening segmentation](#3-enroll-the-endpoints-without-weakening-segmentation)
4. [Collect Windows security telemetry](#4-collect-windows-security-telemetry)
5. [Collect Linux and web server telemetry](#5-collect-linux-and-web-server-telemetry)
6. [Integrate firewall logs](#6-integrate-firewall-logs)
7. [Validate firewall detection and log rotation](#7-validate-firewall-detection-and-log-rotation)
8. [Deploy the Suricata network sensor](#8-deploy-the-suricata-network-sensor)
9. [Results and next milestone](#9-results-and-next-milestone)

## 1. Monitoring architecture

I extended the existing network and identity baseline with SOC01, a dedicated monitoring server. I kept the original four security zones and the rule that new inter-zone connections are denied unless explicitly authorized. Monitoring therefore required a small number of narrowly scoped firewall exceptions, not a flat network.

![Monitoring architecture, showing endpoint and firewall telemetry and the pending Suricata transfer](../assets/diagrams/monitoring-topology.svg)

| Source | Telemetry | Collection path | Status |
|---|---|---|---|
| WS01 / DC01 | Windows event channels and Sysmon | Wazuh agents → SOC01 TCP 1514 | Observed / reported validated |
| WEB01 | Linux system, Auditd, file integrity and Nginx | Wazuh agent → SOC01 TCP 1514 | Selected FIM, web and audit alert ingestion confirmed |
| FW01 | Firewall decisions (`filterlog`) | UDP 514 → Rsyslog → local file → Wazuh | Reported validated |
| FW01 / Suricata | Network alerts and EVE JSON telemetry | Local DMZ sensor; transport to SOC01 pending | Sensor running; events not yet validated |

SOC01 runs the Wazuh manager, indexer and dashboard on the same VM. Agents produce and forward events; the manager decodes and evaluates rules; Filebeat ships alerts to the indexer; the dashboard provides the analyst interface. Raw event archives are not equivalent to indexed alerts. Not every collected event necessarily becomes an alert.

## 2. Deploy and secure Wazuh

I deployed SOC01 on VMnet4 (SOC) with a static address. I first installed Ubuntu 26.04.1, then rebuilt SOC01 on Ubuntu 24.04.5 LTS before the Wazuh installation. The captures show both deployments, so the first must not be mistaken for the final monitoring platform.

| Setting | Final value |
|---|---|
| OS | Ubuntu Server 24.04.5 LTS, amd64 |
| Hostname | `soc01` |
| IPv4 / interface | `10.10.30.10/24`, `ens33` |
| Gateway, DNS and NTP | `10.10.30.1` (FW01) |
| DNS search suffix | `corp.example.test` |
| Time zone | Europe/Paris |
| Resources (operator record) | 4 vCPU, 120 GB disk, RAM reduced from 8 to 6 GiB |
| Monitoring stack (operator record) | Wazuh 4.14.11 all-in-one; Filebeat 7.10.2 |

![SOC01 operating system, static address, route and DNS](../assets/screenshots/phase-2-monitoring/M04-soc01-network.png)

*Evidence M04 — final platform and network settings; machine and boot identifiers redacted.*

I checked repository DNS resolution and HTTPS reachability before installation. The package repository root returned HTTP 403, which confirms an HTTPS response, not access to a particular package. The installer subsequently reported completion at 23:54 on 4 December.

![Completed Wazuh installer, credential redacted](../assets/screenshots/phase-2-monitoring/M06-wazuh-installation.png)

*Evidence M06 — successful installer completion. The generated administrator password is permanently redacted.*

After installation, I verified access to the dashboard from the management host (`10.10.30.254`). At this initial point no remote agents were registered. The reported health checks showed active manager, indexer and dashboard services, a successful Filebeat output test using TLS 1.2 and a green single-node indexer (23/23 active shards). These are point-in-time checks, not a high-availability claim.

![Wazuh dashboard before agent enrollment](../assets/screenshots/phase-2-monitoring/M07-wazuh-dashboard.png)

*Evidence M07 — dashboard reachable on the lab network; certificate trust is not yet demonstrated.*

**Resource decision:** The host has 32 GB RAM. A capture showed 25.6 of 31.3 GB usable memory occupied (82%). I reduced SOC01's allocation from 8 to 6 GiB according to the operator record. This was a laboratory resource trade-off, not a production sizing recommendation; the sustained impact on indexer performance has not been measured. See [platform and service checks](reference/security-monitoring.md#ref-platform).

### Restrict administration and ingestion

I used UFW on SOC01 to limit inbound services to the required sources. The exported verbose status confirms default-deny incoming, default-allow outgoing, routed policy disabled and low-level logging enabled. SSH (TCP 22) and the HTTPS dashboard (TCP 443) are restricted to the physical management host. TCP 1514 (agent communication) and 1515 (enrollment) are allowed from the three monitored endpoints. UDP 514 is restricted to the SOC-side address of FW01 for firewall logging. The indexer and Wazuh API are not exposed to USERS or DMZ by these exceptions.

The firewall and UFW provide complementary controls. The management host shares the SOC segment with SOC01; its direct traffic does not traverse pfSense, making host-level filtering particularly important. See the [access matrix](reference/security-monitoring.md#ref-access).

## 3. Enroll the endpoints without weakening segmentation

The Phase 1 `PRIVATE_NETWORKS` block intentionally prevents USERS and DMZ from initiating arbitrary connections into other private segments. I added a port alias, `WAZUH_AGENT_PORTS` (TCP 1514 and 1515), and per-host exceptions before the private-destination block.

| Rule | Ingress | Source | Destination | Service |
|---|---|---|---|---|
| USERS-06 | USERS | WS01 `10.10.10.100` | SOC01 `10.10.30.10` | TCP 1514, 1515 |
| USERS-07 | USERS | DC01 `10.10.10.10` | SOC01 `10.10.30.10` | TCP 1514, 1515 |
| DMZ-06 | DMZ | WEB01 `10.10.20.10` | SOC01 `10.10.30.10` | TCP 1514, 1515 |

![USERS firewall policy with two per-host Wazuh exceptions before the private destination block](../assets/screenshots/phase-2-monitoring/M12-users-agent-firewall-rules.png)

*Evidence M12 — both USERS exceptions in the intended order. DMZ-06 is recorded in the historical operator notes, but its final screenshot is absent.*

The exceptions authorize telemetry and enrollment only. For the selected endpoint checks, 1514/1515 were reachable while 443/55000 remained unreachable. This establishes that agent access does not require opening the dashboard or API to employees or application servers.

| Agent | Host | Address | Enrollment ID |
|---|---|---|---|
| Windows workstation | WS01 | 10.10.10.100 | 001 |
| Domain controller | DC01 | 10.10.10.10 | 002 |
| Linux web server | WEB01 | 10.10.20.10 | 003 (recovered record) |

All three were reported active following deployment. A fresh agent_control listing on 6 December confirms SOC01 (000) Active/Local, DC01 (002) Active, WEB01 (003) Active and WS01 (001) Disconnected. WS01 was previously reported powered off; the listing itself does not establish the reason for disconnection. Central group policies separate common telemetry from workstation, domain-controller and web-server-specific settings. This avoids applying an identical monitoring policy to machines with different roles.

## 4. Collect Windows security telemetry

The preceding AD chapter established native security auditing and PowerShell logging. In Phase 2 I connected those existing events to Wazuh rather than recreating the domain policies. Common Windows collection includes Application, Security, System, PowerShell Operational and Windows Defender Operational channels. The group structure uses `windows-common`, `windows-workstations` and `windows-domain-controllers`.

![Wazuh alert view showing DC01 and WS01 logon, process and Defender events](../assets/screenshots/phase-2-monitoring/M13-windows-alerts.png)

*Evidence M13 — indexed alerts from both Windows endpoints. Visible rules include 60106 (successful logon), 60137 (logoff), 67027 (process creation) and 62108 (Defender scan completed). This is direct evidence of central alert ingestion, not of all audit event types.*

I temporarily enabled JSON archives on the manager to confirm raw reception of selected native events: process creation (4688), PowerShell module and script-block logging (4103, 4104), and Defender scan start and completion (1000, 1001). I disabled JSON archives again after validation to limit storage growth. Alert retention and raw-event retention are separate concerns.

### Extend visibility with Sysmon

Sysmon (System Monitor) adds structured endpoint telemetry beyond the default Windows logs. I deployed it on WS01 and DC01 and configured Wazuh to read `Microsoft-Windows-Sysmon/Operational`. The original local event exports now confirm four event types on each endpoint:

| Sysmon Event ID | Activity | WS01 record ID | DC01 record ID |
|---|---|---:|---:|
| 1 | Process creation | 895 | 2297 |
| 3 | Network connection | 901 | 2304 |
| 11 | File creation | 914 | 2318 |
| 22 | DNS query | 918 | 2323 |

Record IDs identify local Windows event records; they are not Wazuh rule IDs. On 6 December I recovered the original DC01 configuration and all four local events from 5 December. The [baseline XML](../assets/evidence/phase-2-monitoring/sysmon-baseline.xml) uses schema 4.91 and SHA-256, with broad process creation and DNS collection and selective network, file, registry and sensitive-process access monitoring. Empty include filters deliberately suppress selected categories, including image loading, to limit event volume.

The [DC01](../assets/evidence/phase-2-monitoring/dc01-sysmon-events.md) and [WS01](../assets/evidence/phase-2-monitoring/ws01-sysmon-events.md) event exports confirm eight expected local records: process creation, TCP connection to the gateway DNS port, temporary marker file creation and a DNS query on each endpoint. Within each host, the three PowerShell events share the parent process GUID from the command process. Both active configuration displays show the same listed filter categories and conditions, but their displayed configuration hashes differ; identical XML bytes are not established. All eight matching records were subsequently recovered from the Wazuh manager's 5 December JSON archive on SOC01. The [central evidence](../assets/evidence/phase-2-monitoring/sysmon-manager-events.json) matches agent ID, channel, Event ID, RecordId and process GUID. This confirms end-to-end collection of the selected events, from both Windows endpoints through Wazuh agents to the manager archive. It does not imply eight security alerts or eight indexed dashboard records. See the [Windows reference](reference/security-monitoring.md#ref-windows).

## 5. Collect Linux and web server telemetry

I extended WEB01 from the Phase 1 Ubuntu host into a monitored application server. It retains its DMZ address, `10.10.20.10`, and Ubuntu 26.04.1 LTS. The Wazuh agent uses the `default`, `linux-common` and `linux-web-servers` groups according to the recovered deployment record.

![WEB01 platform and interface address](../assets/screenshots/phase-2-monitoring/M14-web01-platform.png)

*Evidence M14 — platform and network identity prior to the agent configuration.*

### System and audit activity

The agent's recovered local configuration collects system events from Journald and selected local sources; the exported `linux-common` group adds the Auditd input. I enabled Auditd, the Linux auditing daemon, and loaded rules to monitor privileged command execution and changes to sensitive identity, SSH, sudo, system service, audit and scheduled-task configuration. The persistent baseline (`50-soc-baseline.rules`) contains 14 rules: two for privileged command execution across b64/b32 and 12 b64 rules for writes and attribute changes to sensitive files or directories. I use `audit-wazuh-c` and `audit-wazuh-w` to classify these events. The command rules require effective UID 0 and a set audit login UID; they do not capture every root daemon or every execution. On 6 December, the loaded rules and persistent definitions were both exported, confirming the selected scope.

The 6 December current-alert inventory for agent 003 confirms 107 rule 80792 command alerts and 237 rule 80730 alerts labeled `Auditd: SELinux permission check`. These counts establish central audit alert ingestion, not that SELinux is enforcing, every command was malicious, or all baseline file-watch rules were tested. The inventory also contains native package, authentication and vulnerability lifecycle alerts (308 rule 23502 entries labeled resolved due to agent or feed updates; not necessarily distinct CVEs or manual fixes). The recovered Auditd status reported zero lost events and zero backlog at the time of inspection. That is a point-in-time observation; it does not demonstrate that every audit event is delivered under load. The [Linux reference](reference/security-monitoring.md#ref-linux) records the known audit paths and retention settings.

### File integrity monitoring

I configured Wazuh File Integrity Monitoring (FIM) to monitor `/var/www/corp-web` and `/etc/nginx` in real time. Web-content changes can include a diff for investigation; Nginx configuration is monitored without content diffs to limit disclosure. I also retained a periodic scan (43,200 seconds) and scan on start, as recorded during the session.

Controlled create/modify/delete sequences in both monitored directories generated the following alerts:

| Action | Wazuh rule |
|---|---:|
| Create a monitored file | 554 |
| Modify a monitored file | 550 |
| Delete a monitored file | 553 |

The original [selected alert fields](../assets/evidence/phase-2-monitoring/web01-fim-nginx.json) recovered from the 5 December daily archive confirm all six expected events: three for `/var/www/corp-web/SOC-FIM-TEST.html` (23:35:03–23:35:17 CET) and three for `/etc/nginx/SOC-FIM-CONFIG-TEST.txt` (23:38:43–23:39:18 CET). The rules and paths match the expected lifecycle. This validates the selected FIM lifecycle, not malicious intent; legitimate deployments can generate the same alerts. Content diffs and change-to-alert latency were not included in the export.

### Application logging with Nginx

I installed Nginx and deployed web content under `/var/www/corp-web`. The exported site configuration binds HTTP to `10.10.20.10:80`, disables server version disclosure through `server_tokens` and directory listing through `autoindex`, and writes combined access logs and warning-or-higher error logs. The endpoint remains HTTP-only in the documented configuration. Nginx, Auditd and Wazuh Agent were all confirmed active on 6 December; this is a service check, not an additional end-to-end alert test. The agent collects `/var/log/nginx/access.log` and `/var/log/nginx/error.log`. Local requests on WEB01 produced HTTP 200, 403 and 404 responses; Wazuh processed events through the `web-accesslog` and `nginx-errorlog` decoders. The recovered archive confirms two rule 31101 access-log alerts and one rule 31301 error-log alert at 23:28:25 CET on 5 December. The selected fields omit HTTP status and raw requests, so the exact 200/403/404 outcomes remain historical operator observations.

These tests show application-level visibility. HTTP 403/404 responses alone are not proof of an attack, and the 200 response is a benign baseline rather than evidence of a security alert. The requests were local to WEB01, so they do not validate routed DMZ traffic or the Suricata sensor.

## 6. Integrate firewall logs

Endpoint telemetry describes activity on the hosts, while the firewall records permitted or denied network flows according to logging policy. To make denied inter-zone traffic visible to the SOC, I configured FW01 to send firewall messages from its SOC interface (`10.10.30.1`) to SOC01 over UDP 514.

The initial approach used Wazuh's remote Syslog listener. Messages arrived but did not decode as expected: the recovered record indicates an RFC3164 message without the expected hostname, and switching to RFC5424 did not resolve the decoder mismatch. A received datagram is therefore not sufficient proof of usable SIEM data.

```mermaid
flowchart LR
    F[FW01 filterlog] -->|UDP 514| R[Rsyslog on SOC01]
    R -->|Normalize header| L[/var/log/pfsense/filter.log/]
    L -->|Wazuh localfile| W[Wazuh manager]
    W --> D[pfSense decoder and rules]
    D --> A[Indexed alerts]
```

I moved UDP reception to Rsyslog and wrote normalized firewall records to `/var/log/pfsense/filter.log`. Wazuh reads that file through `localfile`, preserving its separate secure agent listener on TCP 1514. The recovered record identifies the native decoder file `/var/ossec/ruleset/decoders/0455-pfsense_decoders.xml`.

This separates transport and normalization from detection. It also retains local evidence for troubleshooting. The 6 December configuration export confirms a dedicated UDP listener bound to SOC01, source and program-name filtering, and an RFC3164-style template that reconstructs the header while retaining the message payload. The [technical reference](reference/security-monitoring.md#ref-firewall-logs) records the exact stanza. The exported Wazuh configuration confirms a `syslog` localfile for `/var/log/pfsense/filter.log`. A sanitized before/after message pair remains to be collected. UDP Syslog is unauthenticated and may lose messages. Source filtering and the dedicated segment reduce exposure but do not provide cryptographic authenticity or guaranteed delivery.

See the [firewall ingestion reference](reference/security-monitoring.md#ref-firewall-logs) for the architecture, recovered rule parameters and verification commands.

## 7. Validate firewall detection and log rotation

The end-to-end validation used WEB01 to attempt a connection to SOC01 on TCP 443, which is not authorized by DMZ-06. FW01 logged the denied traffic on em3, Rsyslog normalized it, and Wazuh raised a repeated-block alert.

| Field | Observation |
|---|---|
| Source / destination | `10.10.20.10` → `10.10.30.10:443` |
| pfSense action / interface | Block / em3 |
| Tracker | `1795623733` |
| Wazuh rule | `87702`, level 10 |
| Alert timestamp | 6 December 2026, 00:24:59.260 CET |
| Decoder / collector | `pf` / SOC01 (agent `000`) |
| Recorded source port | `39088` |
| Correlation settings | Frequency 18, timeframe 45 s, ignore 240 s |

The original [alert field export](../assets/evidence/phase-2-monitoring/pfsense-87702.json) confirms the rule, decoder, source, destination, action, tracker and normalized log path. The interface em3 is from the earlier test record, not from the exported JSON. The test links a firewall decision to an analyst-visible detection. The rule identifier belongs to the recovered pfSense rule chain (87700/87701/87702); the installed vendor XML, exported on 6 December, confirms this is a native Wazuh correlation rule, not a custom-authored signature. It matches repeated blocks from the same source IP and has a 240-second ignore setting. The vendor MITRE T1110 mapping does not establish that the denial test was credential brute force. Multiple blocked packets can be TCP SYN retransmissions from a single connection attempt. The threshold therefore represents recorded events, not 18 distinct attacks or necessarily 18 sessions.

I also configured log rotation for the normalized firewall file. The reported test produced `filter.log.1` and a new file owned by `syslog:adm` with mode `0640`; the Logrotate timer was active. This verifies selected rotation behavior, but the installed configuration confirms daily rotation, an additional 20 MiB size trigger when Logrotate runs, seven retained rotations, delayed compression and an Rsyslog HUP after rotation. Continued ingestion after rotation remains to be demonstrated. Auditd has a separate local rotation policy; Wazuh index lifecycle is another separate concern.

## 8. Deploy the Suricata network sensor

I installed Suricata on FW01 to add network intrusion detection alongside firewall logs. The package screen shows pfSense Suricata package **7.0.10** and engine dependency **8.0.7**; the reported engine version is `8.0.7 RELEASE`. FW01 runs pfSense CE 2.9.2-RELEASE in this lab. Package and engine versions are distinct.

I selected the DMZ interface `em3` because it is the routed boundary of WEB01. The sensor is configured for intrusion detection (IDS), not prevention (IPS): it observes traffic and can generate alerts without automatically blocking hosts. This preserves the existing pfSense policy and allows tuning before any preventive action.

| Setting | Intended configuration |
|---|---|
| Interface / mode | DMZ (em3), IDS, Block Offenders disabled |
| Rules | ET Open plus selected native protocol rules; flowbit resolution enabled |
| HOME_NET | `10.10.20.0/24` (`HOME_NET_DMZ`) |
| EXTERNAL_NET | Default complement of HOME_NET; verify generated YAML |
| Output | Local EVE JSON file, alerts and selected protocol/flow metadata |
| Payload | No raw alert payload or packet dump intended |
| Engine | AutoFP, Hash scheduler, Medium profile, other defaults retained |

A DMZ-specific HOME_NET allows signatures using external-to-home direction to consider other zones external to the protected segment. It is not a firewall rule or an allowlist. It does not expand the capture interface: traffic blocked on another ingress or exchanged within a virtual segment without crossing FW01 may not be visible on em3. Encrypted application payloads are not generally inspectable without decryption.

I added a harmless custom HTTP marker signature in `custom.rules` to validate the sensor without executing an exploit:

```suricata
alert http $EXTERNAL_NET any -> $HOME_NET any (msg:"SOC LAB - HTTP Detection Test"; flow:established,to_server; http.uri; content:"/soc-test"; sid:1000001; rev:1;)
```

The screenshot shows the beginning of the rule in the editor; the full line above comes from the working conversation. Its actual load and alert generation remain to be verified. The exact final global settings and EVE options are recorded as agreed targets, not proven by intermediate GUI captures. See [sensor settings and validation plan](reference/security-monitoring.md#ref-suricata).

![Suricata running on DMZ with blocking disabled](../assets/screenshots/phase-2-monitoring/M31-suricata-running.png)

*Evidence M31 — the DMZ sensor is running with blocking disabled on 6 December. This does not yet prove the custom rule fired, EVE events were written, or alerts reached Wazuh.*

## 9. Results and next milestone

| Capability | Result at this checkpoint | Evidence |
|---|---|---|
| Wazuh deployment | Installed; dashboard accessible | M04, M06, M07; health checks reported |
| Restricted agent access | USERS exceptions visible; selected positive and negative port checks reported | M12; operator records |
| Windows alert ingestion | Observed on both Windows endpoints | M13 |
| Native and Sysmon raw telemetry | 8/8 selected Sysmon records generated and received; native raw event tests historically reported | [DC01](../assets/evidence/phase-2-monitoring/dc01-sysmon-events.md), [WS01](../assets/evidence/phase-2-monitoring/ws01-sysmon-events.md), [manager archive](../assets/evidence/phase-2-monitoring/sysmon-manager-events.json) |
| Linux monitoring | Six FIM lifecycle alerts, three Nginx alerts and central Auditd alert ingestion confirmed | M14 platform; [original selected fields](../assets/evidence/phase-2-monitoring/web01-fim-nginx.json) and [alert inventory](../assets/evidence/phase-2-monitoring/web01-alert-inventory.md) |
| Firewall log integration | Rsyslog normalization and level-10 alert validated | Exact configuration and [original alert field export](../assets/evidence/phase-2-monitoring/pfsense-87702.json) |
| Log rotation | Rotated file and permissions reported | Recovered operator result |
| Suricata | Running in passive IDS mode | M31; detection and transport pending |

The checkpoint demonstrates an operational monitoring foundation with host and firewall sources. It does not claim complete event coverage, an operational Suricata-to-Wazuh pipeline, adversary detection coverage, or production-ready retention and recovery.

Next I will validate the custom Suricata rule through routed, authorized lab traffic; confirm EVE output and then integrate it into Wazuh. The existing policy blocks WS01-to-WEB01 HTTP, so a local WEB01 request or a blocked USERS request is not a valid positive sensor test. The next test must use a narrowly scoped, explicitly authorized path and preserve the original segmentation afterward. Remaining Phase 1 closure checks and Phase 2 configuration exports stay visible in the [roadmap](../ROADMAP.md).

[← 02 — Active Directory](02-active-directory.md) | [Technical reference](reference/security-monitoring.md) | [Evidence index](../assets/screenshots/phase-2-monitoring/README.md)
