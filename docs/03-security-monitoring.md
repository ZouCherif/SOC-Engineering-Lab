# 03 — Security monitoring

[Home](../README.md) | [← 02 — Active Directory](02-active-directory.md) | **03 — Security monitoring**

**Goal:** Centralize security events from the corporate network so that activity on Windows, Linux and the firewall can be investigated from one place without weakening network segmentation.

**Milestone:** Endpoint, firewall and DMZ network IDS monitoring implemented and tested on 4–6 December 2026. Phase 2 monitoring baseline closed after the final scoped regression.

## Contents

1. [Monitoring architecture](#1-monitoring-architecture)
2. [Deploy and secure Wazuh](#2-deploy-and-secure-wazuh)
3. [Enroll the endpoints without weakening segmentation](#3-enroll-the-endpoints-without-weakening-segmentation)
4. [Collect Windows security telemetry](#4-collect-windows-security-telemetry)
5. [Collect Linux and web server telemetry](#5-collect-linux-and-web-server-telemetry)
6. [Integrate firewall logs](#6-integrate-firewall-logs)
7. [Validate firewall detection and log rotation](#7-validate-firewall-detection-and-log-rotation)
8. [Integrate Suricata network intrusion detection](#8-integrate-suricata-network-intrusion-detection)
9. [Results and next milestone](#9-results-and-next-milestone)

## 1. Monitoring architecture

In the previous chapters, I built a segmented network and configured security policies on Windows. The next step was to centralize the events produced by these systems and make them useful for security operations.

I deployed SOC01 in the dedicated SOC network and selected Wazuh as the Security Information and Event Management (SIEM) platform. I use agents on the three endpoints to collect local events and separate collection paths for firewall logs and network IDS events.

```mermaid
flowchart LR
    W["WS01 — Windows 11<br/>Windows events and Sysmon"] -->|TCP 1514| M
    D["DC01 — Domain controller<br/>Windows events and Sysmon"] -->|TCP 1514| M
    L["WEB01 — Linux server<br/>Auditd, FIM, Nginx"] -->|TCP 1514| M
    F["FW01 — pfSense<br/>Firewall logs"] -->|UDP 514| R
    N["FW01 — Suricata DMZ IDS<br/>EVE JSON + Syslog-ng"] -->|TCP 5514| R
    subgraph S["SOC01 — Central monitoring"]
        R["Rsyslog"] --> M["Wazuh manager"]
        M -->|Filebeat| I["Wazuh indexer"]
        I --> V["Wazuh dashboard"]
    end
```

The arrows show logical collection paths, not direct network links or unrestricted access. Agent connections between zones pass through FW01.

Wazuh Manager decodes the incoming events and evaluates detection rules. Filebeat forwards alerts to the indexer, where they can be searched through the dashboard. A collected event does not necessarily trigger an alert.

## 2. Deploy and secure Wazuh

I installed the Wazuh components on a single virtual machine. This all-in-one deployment is appropriate for the size of my lab and avoids the resource overhead of a distributed cluster.

| Setting | Configuration |
|---|---|
| System | Ubuntu Server 24.04.5 LTS |
| Network | SOC — 10.10.30.10/24 |
| Gateway, DNS and time source | FW01 — 10.10.30.1 |
| Resources | 4 vCPU, 6 GiB RAM, 120 GB disk |
| Monitoring stack | Wazuh 4.14.11 (manager, indexer and dashboard) |

I verified that the dashboard was accessible from the management host and checked the monitoring services and indexer health. At this stage the dashboard was running, but no remote agents had been enrolled.

![Initial Wazuh dashboard](../assets/screenshots/phase-2-monitoring/M07-wazuh-dashboard.png)

*Evidence M07 — dashboard accessible before remote agent enrollment.*

I configured UFW, the Ubuntu host firewall, to deny incoming connections by default. Only the management host can access SSH and the dashboard; only the designated endpoints can access the agent ports; and only FW01's SOC address can send firewall and network IDS events on their respective collector ports.

This is important because the management host and SOC01 share a virtual network. Their direct traffic does not pass through pfSense. UFW provides a second layer of access control at SOC01 itself.

The [platform configuration](reference/security-monitoring.md#ref-platform) and [host firewall policy](reference/security-monitoring.md#ref-access) contain the detailed settings.

## 3. Enroll the endpoints without weakening segmentation

The existing firewall policy blocks unauthorized connections between private networks. Rather than relaxing this policy for monitoring, I added three rules that allow only the individual endpoints to reach SOC01 on the required ports.

| Rule | Source | Destination | Service |
|---|---|---|---|
| USERS-06 | WS01 (10.10.10.100) | SOC01 | TCP 1514, 1515 |
| USERS-07 | DC01 (10.10.10.10) | SOC01 | TCP 1514, 1515 |
| DMZ-06 | WEB01 (10.10.20.10) | SOC01 | TCP 1514, 1515 |

TCP 1514 carries agent events; TCP 1515 is used for enrollment. I placed these exceptions before the private-network block. Other restrictions remain in place.

![USERS firewall policy with two Wazuh exceptions](../assets/screenshots/phase-2-monitoring/M12-users-agent-firewall-rules.png)

*Evidence M12 — WS01 and DC01 have individual access rules ahead of the general block.*

![DMZ firewall policy with restricted WEB01 agent access](../assets/screenshots/phase-2-monitoring/M33-dmz-agent-firewall-rule.png)

*Evidence M33 — DMZ-06 allows WEB01 to reach SOC01 using the Wazuh port alias, before DMZ-04 blocks private-network access.*

The selected Windows connectivity tests confirmed access to the agent ports while dashboard and API access remained blocked. I enrolled all three machines and assigned monitoring groups according to their roles.

![Three active endpoint agents in Wazuh](../assets/screenshots/phase-2-monitoring/M32-wazuh-active-agents.png)

*Evidence M32 — WS01, DC01 and WEB01 are active simultaneously, all running agent version 4.14.11 (6 December).*

| Group | Purpose |
|---|---|
| windows-common | Shared Windows event collection, including Sysmon |
| windows-workstations / windows-domain-controllers | Separate groups for future role-specific policies |
| linux-common | Auditd log collection |
| linux-web-servers | Web server logs and file integrity monitoring |

The Windows role-specific groups are currently placeholders, not additional implemented policies. The shared configuration allows me to maintain collection settings centrally rather than editing each agent separately.

See the [access matrix and agent inventory](reference/security-monitoring.md#ref-access) for the full policy and test scope.

## 4. Collect Windows security telemetry

I reused the native Windows auditing and PowerShell logging configured in Chapter 02. Wazuh collects Windows event channels including Security, System, Application, PowerShell and Windows Defender.

![Windows alerts in Wazuh](../assets/screenshots/phase-2-monitoring/M13-windows-alerts.png)

*Evidence M13 — logon, logoff, process and Defender alerts from both WS01 and DC01 appear in the central dashboard.*

### Extend visibility with Sysmon

Sysmon (System Monitor) adds detailed information about process execution, network connections and changes on Windows. I created a baseline to collect security-relevant activity while limiting unnecessary event volume.

| Activity | Collection decision |
|---|---|
| Process creation and DNS queries | Collect broadly to provide investigation context |
| Network connections | Collect internal destinations or selected executables such as PowerShell |
| Process access | Focus on sensitive processes such as LSASS |
| File and registry changes | Focus on selected paths, file types and persistence-related registry keys |
| DLL loading | Disable this high-volume source for the initial baseline |

Both hosts display the same active filters. The original XML from DC01 and the precise filter conditions are available in the [Windows reference](reference/security-monitoring.md#ref-windows).

### Test — follow a process across multiple events

I ran a harmless command, initiated a network connection, created a temporary file and performed a DNS lookup on each Windows host. I temporarily enabled JSON event archiving on SOC01 to check whether the same events reached the manager, then disabled it again to limit disk use.

| Sysmon event | Activity | WS01 | DC01 |
|---|---|---|---|
| 1 | Process creation | Received | Received |
| 3 | Network connection | Received | Received |
| 11 | File creation | Received | Received |
| 22 | DNS query | Received | Received |

**Result: 8/8 expected records generated locally and received by Wazuh.**

I matched the event identifiers, agent identifiers and process GUIDs between Windows and the manager archive. A ProcessGuid identifies a process instance; it lets an analyst relate several types of activity to the same process, even when the events are recorded separately.

For example, the PowerShell process on DC01 is the parent of the test command and is also associated with the network, file and DNS events. The same relationship is present on WS01.

[Local Windows records and matching manager evidence](reference/security-monitoring.md#ref-windows) establish the collection path, not eight security alerts or eight detected attacks.

## 5. Collect Linux and web server telemetry

I extended WEB01 into a monitored application server. The Wazuh agent collects Linux system events and the following additional sources.

### Monitor privileged activity with Auditd

Auditd is the Linux auditing service. I wrote a 14-rule baseline to record privileged commands from authenticated sessions and monitor writes or attribute changes to sensitive identity, SSH, sudo, system service, audit and scheduled-task configuration.

I added the audit log to the shared Linux agent policy. The loaded rules match the persistent configuration, and the Wazuh alert inventory confirms receipt of privileged command and other audit events from WEB01. This establishes central ingestion, not coverage of every watched path.

[Auditd rules and validation](reference/security-monitoring.md#ref-linux).

### Detect file changes with FIM

File Integrity Monitoring (FIM) records changes to files and directories. I enabled real-time monitoring for the web content and Nginx configuration. I enabled content differences for web files to help investigate changes, but disabled them for Nginx configuration to avoid exposing potentially sensitive configuration content.

I created, modified and deleted a harmless test file in each monitored directory.

| Action | Wazuh rule | Web content | Nginx configuration |
|---|---:|---|---|
| Create | 554 | Passed | Passed |
| Modify | 550 | Passed | Passed |
| Delete | 553 | Passed | Passed |

**Result: 6/6 expected alerts received and visible in the dashboard.**

![WEB01 web content file creation, modification and deletion in Wazuh](../assets/screenshots/phase-2-monitoring/M34a-fim-web-content.png)

*Evidence M34a — the three web-content test alerts. [M34b shows the three Nginx configuration test alerts](../assets/screenshots/phase-2-monitoring/M34b-fim-nginx-config.png). The [original alert fields](../assets/evidence/phase-2-monitoring/web01-fim-nginx.json) identify both paths and all six events.*

A file change is an investigation signal, not automatically malicious.

### Collect application logs

I deployed Nginx on WEB01 at 10.10.20.10:80 and configured the agent to collect its access and error logs. These sources show how clients interact with the application and provide context for investigating web activity.

Local tests produced normal and error HTTP responses. The manager archive confirms two access-log alerts (31101) and one Nginx error-log alert (31301). The exported alert fields do not include the exact response codes, so the individual HTTP 200/403/404 outcomes remain reported rather than independently confirmed here.

These requests were made locally on WEB01; they validate application logging, not inspection of routed traffic.

## 6. Integrate firewall logs

Endpoint events show activity inside systems. Firewall logs add the network perspective: which connections the security policy allowed or denied.

I configured FW01 to send firewall events to SOC01 using UDP Syslog on port 514.

### Investigation — why received logs were not decoded

The initial Wazuh Syslog listener received messages but did not decode them as expected. I traced the issue to the message format: the received header did not match the decoder's expectations. Changing the Syslog format on pfSense did not solve the problem.

I separated reception from analysis by using Rsyslog to normalize the header and write the messages into a dedicated file. Wazuh then reads that file using its local log collector.

```mermaid
flowchart LR
    F["FW01 firewall logs"] -->|UDP 514| R["Rsyslog"]
    R -->|Normalize header| L["filter.log"]
    L --> W["Wazuh manager"]
    W --> D["Native pfSense decoder and rules"]
```

I restricted the Rsyslog input to the SOC interface of FW01 and filtered for firewall messages. This preserves the separate Wazuh agent listener and makes received firewall records available for troubleshooting. UDP Syslog is not authenticated or guaranteed to deliver every message; the source restriction reduces exposure but does not replace secure transport.

The [firewall integration reference](reference/security-monitoring.md#ref-firewall-logs) contains the deployed Rsyslog and Wazuh settings.

## 7. Validate firewall detection and log rotation

I tested the existing segmentation policy by attempting an unauthorized HTTPS connection from WEB01 to SOC01. The firewall blocked the traffic, the normalized logs reached Wazuh and the native repeated-block rule generated an alert.

| Field | Observation |
|---|---|
| Source | WEB01 — 10.10.20.10 |
| Destination | SOC01 — 10.10.30.10:443 |
| Firewall action | Block |
| Wazuh decoder | pf |
| Wazuh rule | 87702 — level 10 |
| Rule condition | Repeated blocks from the same source, frequency 18 in 45 seconds |

**Result: the expected firewall decision was correlated with a central alert.**

![Native pfSense repeated-block alert in Wazuh Threat Hunting](../assets/screenshots/phase-2-monitoring/M35-pfsense-correlated-alert.png)

*Evidence M35 — the indexed level-10 alert at 00:24:59 on 6 December. The [decoded alert fields](../assets/evidence/phase-2-monitoring/pfsense-87702.json) and [original normalized messages from the indexed alert](../assets/evidence/phase-2-monitoring/pfsense-87702-indexed-messages.json) confirm the blocked traffic, interface em3 and source/destination addresses.*

This is a native Wazuh rule, not a custom detection I authored. Multiple blocked packets can belong to a single connection attempt, so the alert is not proof of 18 attacks or a credential brute-force attempt.

To prevent the normalized firewall log from growing indefinitely, I configured Logrotate with daily rotation, an additional size trigger and seven retained rotations. A later controlled test confirmed continued ingestion after rotation: all 20 HTTPS attempts from WEB01 to SOC01 timed out, the firewall logged the blocks, and rule 87702 generated a fresh level-10 alert at 20:39:16 CET. Index retention is a separate lifecycle concern deferred to Phase 6. See the [retention reference](reference/security-monitoring.md#ref-retention).

## 8. Integrate Suricata network intrusion detection

Firewall logs describe policy decisions but do not inspect application-layer content. I deployed Suricata on FW01 to add network intrusion detection (NIDS) and protocol-level visibility to the existing endpoint and firewall monitoring.

### Configure the sensor and detection scope

I selected the DMZ interface (em3) because it carries routed traffic to WEB01, the lab's application server. I configured Suricata 8.0.7 in IDS mode and kept Block Offenders disabled. This separates detection from enforcement: pfSense continues to enforce segmentation, while Suricata inspects traffic reaching the monitored interface.

| Configuration | Decision and purpose |
|---|---|
| HOME_NET | Dedicated `HOME_NET_DMZ` definition covering 10.10.20.0/24, rather than automatically including all local networks |
| Rule source | Emerging Threats Open (ET Open), with automatic updates every 12 hours |
| Detection baseline | 30 ET Open categories and 11 native Suricata categories selected; flowbit dependency resolution enabled |
| Capture | AutoFP run mode, promiscuous mode enabled, 1518-byte snap length; initial performance settings retained |
| Enforcement | IDS only; no automatic blocking |

The selected rules cover threats such as exploits, web attacks, malware, command-and-control indicators, reconnaissance and suspicious DNS activity. Native rules add protocol, decoder and stream anomaly detection. This selection establishes the initial detection baseline; it does not demonstrate that every category detects its intended threats.

### Define the network telemetry

I configured EVE JSON output to retain structured events that support both alert triage and later investigation, rather than exporting only short alert messages.

| Event family | Investigation value |
|---|---|
| Alerts and anomalies | Signature matches and unusual protocol or stream behavior |
| DNS, HTTP, HTTP/2, TLS, SSH and QUIC | Requests, responses and available protocol metadata |
| Flows and tracked files | Network endpoints, traffic direction, volume and available file metadata |
| Statistics | Sensor health and packet-processing indicators |

I enabled extended HTTP and TLS metadata and disabled payload dumps, packet capture and file extraction for this initial baseline. This limits storage and unnecessary content collection while preserving useful network context. Encrypted application payloads are not made visible by this configuration.

The sensor observes traffic on the DMZ interface, not every internal connection. The [technical reference](reference/security-monitoring.md#ref-suricata) records the exact selected rule categories, configured options and scope limitations.

The following custom rule is a controlled acceptance test of this baseline and the SIEM integration, not the primary detection capability of the sensor.

### Validate a controlled HTTP signature

I created a harmless application-layer rule to verify that an HTTP request to WEB01 could be distinguished from ordinary traffic:

```text
alert http $EXTERNAL_NET any -> $HOME_NET any (msg:"SOC LAB - HTTP Detection Test"; flow:established,to_server; http.uri; content:"/soc-test"; sid:1000001; rev:1;)
```

The normal inter-zone policy blocks WS01 from reaching WEB01. I temporarily authorized only WS01 → WEB01 TCP 80 on pfSense. The connection still timed out: Nginx was active and responded locally, but WEB01's UFW policy denied incoming HTTP. I added a matching temporary host firewall exception rather than disabling UFW.

| Request from WS01 | HTTP result | Test signature |
|---|---|---|
| GET / | 200 | No matching alert observed |
| GET /soc-test | 404 | SID 1000001 triggered |

![Suricata custom HTTP signature on DMZ](../assets/screenshots/phase-2-monitoring/M36-suricata-http-alert.png)

*Evidence M36 — initial IDS alert, WS01 to WEB01:80. The rule detects the request URI, not the 404 response or malicious behavior.*

### Transport the original EVE JSON

I chose a separate TCP collection channel rather than forwarding alerts through the existing firewall Syslog path. Syslog-ng reads the Suricata EVE file and sends the JSON message body to Rsyslog on SOC01. Rsyslog writes one event per line to a dedicated file; Wazuh reads it as JSON and uses its native Suricata rules.

```mermaid
flowchart LR
    subgraph F["FW01 — pfSense"]
        S["Suricata DMZ IDS"] --> E["eve.json"] --> N["Syslog-ng"]
    end
    N -->|TCP 5514| R["SOC01 Rsyslog"]
    R --> J["eve.json"] --> W["Wazuh manager"]
    W -->|Filebeat| I["Indexer / dashboard"]
```

I restricted the collector to the SOC address of FW01 and kept the existing firewall input on UDP 514. TCP improves transport reliability but this connection is not encrypted or authenticated, and loss-free delivery during outages has not been demonstrated.

### Investigation — invalid JSON at the receiver

The initial transfer produced a growing file, but statistics events could not be decoded. I compared the received line lengths and found repeated 8,096-character prefixes followed by 884-character fragments. Raising Rsyslog's maximum message size to 64 KiB resolved the observed splitting: subsequent statistics events were approximately 8,981 characters on one line and parsed successfully with jq.

I isolated the old mixed file rather than sending corrupted records to Wazuh. This separates a successful network connection from successful telemetry ingestion: both must be tested. The last 100 lines in the final regression sample were valid JSON.

### Validate the SIEM and rotation

| Field | Observation |
|---|---|
| Source / destination | 10.10.10.100 → 10.10.20.10:80 |
| Suricata signature | 1000001, severity 3, allowed |
| HTTP | GET /soc-test, 404 |
| Wazuh decoder / rule | json / 86601, level 3 |
| First EVE / manager timestamp (CET) | 19:50:39.282460 / 19:50:40.430 |
| Post-rotation EVE / manager timestamp (CET) | 20:07:24.918350 / 20:07:25.983 |

![Indexed Suricata alert in Wazuh](../assets/screenshots/phase-2-monitoring/M37-suricata-wazuh-alert.png)

*Evidence M37 — the first native Wazuh Suricata alert is indexed in Threat Hunting. The [indexed document](../assets/evidence/phase-2-monitoring/suricata-86601-indexed.json), [received EVE records](../assets/evidence/phase-2-monitoring/suricata-eve-alerts.json) and [manager alert excerpts](../assets/evidence/phase-2-monitoring/suricata-86601-manager-alerts.json) preserve the observed fields.*

The observed EVE-to-manager timestamp differences are 1.148 and 1.065 seconds, respectively; these are two samples, not a latency benchmark. The second alert was verified at the manager, not independently in the index.

I configured rotation on SOC01 and enabled Suricata log management on FW01. I observed a successful rename and reopen on SOC01, followed by a scheduled source rotation on FW01 (new inode). Statistics continued arriving without manually restarting Syslog-ng. A fresh HTTP marker generated the second Wazuh alert after both rotations.

I removed the temporary pfSense rule, verified the WS01 timeout and matching firewall block on em2, then removed the temporary WEB01 UFW exception. All five SOC01 services and all three endpoint agents remained active. The firewall collector continued receiving logs and the last 100 EVE lines were valid.

The [technical reference](reference/security-monitoring.md#ref-suricata) contains the deployed transport and rotation settings, and the [terminal evidence](../assets/evidence/phase-2-monitoring/suricata-validation.md) records the troubleshooting, rotation and rollback observations.

## 9. Results and next milestone

| Test | Result |
|---|---|
| Wazuh deployment | Dashboard accessible |
| Agent enrollment | Three endpoints enrolled and active simultaneously |
| Endpoint access restrictions | Selected permitted and denied connections tested |
| Native Windows alerts | Visible for both Windows hosts |
| Sysmon collection | 8/8 matching local and manager records |
| Auditd | 14 loaded rules; central alert ingestion confirmed |
| File integrity | 6/6 expected alerts across two monitored directories |
| Nginx | Access and error alerts received |
| Firewall logging | Normalization and native repeated-block alert confirmed |
| Firewall log rotation | Archive present; 20/20 attempts denied; new 87702 alert observed |
| Suricata IDS and SIEM | Custom signature, native 86601 alert indexed; manager detection repeated after both rotations |
| EVE and segmentation | 100/100 sampled lines valid; temporary rules removed and denial confirmed |

### Final regression and scope closure

I checked both Windows hosts: Wazuh and Sysmon were running, and a harmless `whoami.exe /all` command completed on each. WEB01's agent, Auditd and Nginx were active; `sudo whoami` returned root and a local HTTP request returned 200. All three remote agents were active and fresh Wazuh alerts were present between 20:47 and 20:49 CET. The Windows process alert on WS01 and Auditd `whoami` alert on WEB01 provide useful activity evidence; the available DC01 summary confirms fresh events but does not identify the exact test process. I did not repeat every original telemetry scenario.

The native rules also surfaced possible administrative-share access and LSASS access by Microsoft Defender. These are investigation candidates, not confirmed attacks or confirmed false positives. I will examine their underlying telemetry during detection engineering.

I inspected the index inventory: three daily alert indexes held 10,808 documents and approximately 21.7 MB, with no ISM policy. Given the available disk capacity and the value of retaining investigation history, I deferred automatic index deletion until Phase 6. OS log rotation remains active. I did not deploy an ISM policy.

See the [closure evidence](../assets/evidence/phase-2-monitoring/monitoring-closure.md) and [validation register](reference/security-monitoring.md#ref-tests) for observed evidence, limitations and deferred checks. This milestone provides an operational foundation for security monitoring; it is not comprehensive detection coverage or a production-ready SOC.

Next I will move to **Detection Engineering**: author and validate custom rules, investigate native alert quality, map detections to observed behavior and conduct controlled adversary simulations. Extended monitoring resilience, index lifecycle and recovery remain tracked in the [roadmap](../ROADMAP.md).

[← 02 — Active Directory](02-active-directory.md) | [Technical reference](reference/security-monitoring.md) | [Screenshot evidence](../assets/screenshots/phase-2-monitoring/README.md) | [Terminal evidence](../assets/evidence/phase-2-monitoring/README.md)
