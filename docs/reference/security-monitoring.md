# Technical reference — Security monitoring

[Home](../../README.md) · [Monitoring walkthrough](../03-security-monitoring.md) · [Network reference](network.md) · [Windows reference](windows.md) · [Evidence index](../../assets/screenshots/phase-2-monitoring/README.md)

**Checkpoint:** 6 December 2026 — Phase 2 monitoring baseline closed within the selected validation scope. This reference contains deployed settings, selected evidence and read-only verification commands. Values marked reported were recorded during implementation but are not independently confirmed by the available exports. The reference is not a full system backup.

## Reference index

- [SOC01 platform and Wazuh health](#ref-platform)
- [Access policy, firewall rules and agent inventory](#ref-access)
- [Windows telemetry and Sysmon](#ref-windows)
- [Linux, Auditd, FIM and web logs](#ref-linux)
- [pfSense Syslog normalization and detection](#ref-firewall-logs)
- [Suricata DMZ IDS and EVE transport](#ref-suricata)
- [Log retention](#ref-retention)
- [Validation register](#ref-tests)
- [Configuration and evidence closure](#ref-closure)

<a name="ref-platform"></a>
## 1. SOC01 platform and Wazuh health

| Item | Recovered value | Basis |
|---|---|---|
| Host | `soc01`, VMware, amd64 | M04 |
| OS | Ubuntu 24.04.5 LTS, amd64 | M04 |
| NIC / IPv4 | `ens33`, `10.10.30.10/24` | M04 |
| Default route / DNS | `10.10.30.1` | M04 |
| Search domain | `corp.example.test` | M04 |
| NTP / time zone | `10.10.30.1`, Europe/Paris | Operator record |
| Time offset | +1.061 ms at the reported sample | Operator record; not continuous measurement |
| Allocation | 4 vCPU, 120 GB disk, 6 GiB RAM | Implementation record |
| Wazuh | 4.14.11 all-in-one | Operator record |
| Filebeat | 7.10.2 | Operator record |
| Installation completion | 4 December 2026, 23:54:29 displayed | M06 |
| Dashboard | `https://10.10.30.10` from management host | M07; browser did not demonstrate trusted TLS |
| Services | manager, indexer, dashboard active | Operator record |
| Filebeat output | Successful, TLS 1.2 | Operator record |
| Indexer | Green; single node, 23/23 active shards | Operator record; not HA |

The final deployment uses Ubuntu 24.04 LTS. The earlier OS and installation troubleshooting are not required to reproduce the deployed platform. The installer command itself was not recovered.

### Verification recipe (SOC01, administrator)

```bash
hostnamectl; ip -br addr; ip route; resolvectl status
free -h; lsblk; nproc; timedatectl
chronyc tracking
chronyc -n sources -v
sudo systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard filebeat
sudo dpkg-query -W wazuh-manager wazuh-indexer wazuh-dashboard filebeat
sudo filebeat test output
sudo ss -lntup
sudo ufw status numbered
sudo /var/ossec/bin/agent_control -l
```

Verify indexer health through an authenticated administrative session. TLS certificate trust and resource use under load remain outside the selected validation.

<a name="ref-access"></a>
## 2. Access policy, firewall rules and agent inventory

### pfSense changes since the Phase 1 baseline

The existing rule inventory in [Network reference](network.md#ref-firewall-policy) is historical. The following additions are the Phase 2 delta; no blanket private-network exception was introduced.

| Alias | Type | Value |
|---|---|---|
| `WAZUH_AGENT_PORTS` | Port | `1514`, `1515` |

| Rule | Action / IP / protocol | Source | Destination | Port | Position |
|---|---|---|---|---|---|
| USERS-06 Allow WS01 Wazuh communication | Pass / IPv4 / TCP | 10.10.10.100 | 10.10.30.10 | WAZUH_AGENT_PORTS | Before USERS-04 |
| USERS-07 Allow DC01 Wazuh communication | Pass / IPv4 / TCP | 10.10.10.10 | 10.10.30.10 | WAZUH_AGENT_PORTS | Before USERS-04 |
| DMZ-06 Allow WEB01 Wazuh communication | Pass / IPv4 / TCP | 10.10.20.10 | 10.10.30.10 | WAZUH_AGENT_PORTS | Before DMZ-04 (M33) |

Source ports unrestricted. M12 directly shows the USERS rule order: USERS-01 DNS, USERS-02 NTP, USERS-03 block firewall, USERS-06, USERS-07, USERS-04 block private, USERS-05 outbound web. The new rules do not change DNS/NTP or the explicit management restrictions. M33 independently confirms the DMZ-06 source, destination, TCP protocol, port alias and rule position. Its logging indicator is enabled. The numerical contents of the alias are reported in the implementation notes, not visible in these screenshots. State table entries can survive a rule change; verify fresh connections.

### SOC01 host firewall

Recovered inbound policy (UFW):

| Source | Destination port/protocol | Function |
|---|---|---|
| 10.10.30.254 | 22/tcp | SSH administration |
| 10.10.30.254 | 443/tcp | HTTPS dashboard |
| 10.10.10.100 | 1514/tcp, 1515/tcp | WS01 agent/enrollment |
| 10.10.10.10 | 1514/tcp, 1515/tcp | DC01 agent/enrollment |
| 10.10.20.10 | 1514/tcp, 1515/tcp | WEB01 agent/enrollment |
| 10.10.30.1 | 514/udp | pfSense logs |
| 10.10.30.1 | 5514/tcp | Suricata EVE JSON |

The operator's 6 December `ufw status numbered` output confirms UFW active and the six original allow entries above (before Suricata) (1514:1515/tcp for each endpoint). The 6 December `ufw status verbose` export confirms default deny incoming, allow outgoing, disabled routed policy, logging on (low), and new profiles skipped. The later Suricata setup added the seventh allow entry using `ufw allow from 10.10.30.1 to 10.10.30.10 port 5514 proto tcp`; the command returned Rule added and the TCP listener was observed. Port 1514 is the communication channel; 1515 is the enrollment channel. Do not open indexer/API or management ports broadly for enrollment. Same-segment connections from the host bypass the routed firewall. Check IPv6 policy separately.

### Agent inventory and grouping

| Host | ID | Groups recovered | Observed state |
|---|---|---|---|
| WS01 | 001 | default, windows-common, windows-workstations | Active (M32) |
| DC01 | 002 | default, windows-common, windows-domain-controllers | Active (M32) |
| WEB01 | 003 | default, linux-common, linux-web-servers | Active (M32) |

M32 confirms all three remote agents active simultaneously on 6 December and agent version 4.14.11 for each. All three belong to the default group; the Windows common group contains two agents and the Linux common group one. The UI collapses the third per-agent group, so full role-specific membership and effective per-agent settings remain based on implementation records. An earlier listing showed WS01 disconnected; M32 is a later point-in-time observation.

### Connectivity verification recipe

On WS01 and DC01, PowerShell:

```powershell
1514,1515,443,55000 | ForEach-Object {
    Test-NetConnection -ComputerName 10.10.30.10 -Port $_ |
      Select-Object ComputerName,RemotePort,TcpTestSucceeded
}
Get-Service WazuhSvc
```

On WEB01, a prospective TCP check (Bash, no additional package required):

```bash
for p in 1514 1515 443 55000; do
  if timeout 4 bash -c "</dev/tcp/10.10.30.10/$p" 2>/dev/null; then
    printf '%s open\n' "$p"
  else
    printf '%s not reachable\n' "$p"
  fi
done
sudo systemctl is-active wazuh-agent
```

The selected Windows connectivity checks reported 1514/1515 reachable and 443/55000 unreachable. WEB01 agent traffic is confirmed by its central records; the WEB01 TCP 443 denial is independently correlated with a firewall alert in section 5. The WEB01 command above is a proposed check, not an observed full port matrix.

<a name="ref-windows"></a>
## 3. Windows telemetry and Sysmon

The Phase 1 AD chapter remains the authority for GPOs, local audit policy, time, identity and native event generation. Phase 2 configures forwarding and additional telemetry, not a second set of GPOs.

| Channel | Format | Evidence scope |
|---|---|---|
| Application | eventchannel | Recovered configuration record |
| Security | eventchannel | M13 logon/logoff/process alerts; native validation record |
| System | eventchannel | Recovered configuration record |
| Microsoft-Windows-PowerShell/Operational | eventchannel | 4103, 4104 reported received |
| Microsoft-Windows-Windows Defender/Operational | eventchannel | 1000/1001 reported; M13 rule 62108 |
| Microsoft-Windows-Sysmon/Operational | eventchannel | Eight matching records recovered from manager archive |

The manager temporarily used `logall_json` to inspect raw events and then reverted it to `no`. Do not conflate an archive entry with an alert or an indexed event. Selected original Sysmon archive fields are now included; original native Windows archive records remain uncollected.

### Centralized group configuration — exported 6 December 2026

The operator exported `/var/ossec/etc/shared/windows-common/agent.conf` on 6 December. The following is its complete functional content (comments and formatting omitted). The `windows-workstations`, `windows-domain-controllers` and `default` group files contain only an empty `agent_config` with a placeholder comment. Application/Security/System collection is not defined in these group files; inspect local and effective merged policies before adding duplicate inputs.

```xml
<agent_config>
  <localfile>
    <location>Microsoft-Windows-PowerShell/Operational</location>
    <log_format>eventchannel</log_format>
  </localfile>
  <localfile>
    <location>Microsoft-Windows-Windows Defender/Operational</location>
    <log_format>eventchannel</log_format>
  </localfile>
  <localfile>
    <location>Microsoft-Windows-Sysmon/Operational</location>
    <log_format>eventchannel</log_format>
  </localfile>
</agent_config>
```

### Recorded validation

| Native event | Meaning | Hosts | Basis |
|---|---|---|---|
| 4688 | Process creation | WS01, DC01 | Reported archive validation |
| 4103 | PowerShell module logging | WS01, DC01 | Reported archive validation |
| 4104 | PowerShell script block | WS01, DC01 | Reported archive validation |
| 1000 / 1001 | Defender scan start/end | WS01, DC01 | Reported archive validation; M13 end alert |

| Sysmon ID | Purpose | WS01 RecordId | DC01 RecordId |
|---|---|---:|---:|
| 1 | Process creation | 895 | 2297 |
| 3 | Network connection | 901 | 2304 |
| 11 | File creation | 914 | 2318 |
| 22 | DNS query | 918 | 2323 |

M13 (5 December) independently shows Wazuh dashboard alerts for DC01 and WS01, including rules 60106 (Windows logon success), 60137 (logoff), 67027 (process creation) and 62108 (Defender scan finished). Do not use these Wazuh rule IDs as Windows event IDs.

### Sysmon baseline — 6 December exports

- Service `Sysmon` running; driver `SysmonDrv`; binary `C:\WINDOWS\system32\sysmon.exe`.
- Active configuration path `C:\SOC-Lab\Sysmon\sysmon-baseline.xml`; schema 4.91; SHA-256 hashing; CRL checking enabled.
- Active configuration hash displayed by Sysmon: `17271818818E907A8EC880B245D798102977D770A9422E6E878DB172791CC0C8`. This is the displayed configuration hash, not an independently verified hash of the repository copy. The XML was transcribed from the operator's Get-Content output; file encoding and line endings are not established.
- [DC01 exported XML](../../assets/evidence/phase-2-monitoring/sysmon-baseline.xml). WS01 displays the same active filters and path, but its configuration hash is `59229A76137BBF91CD206D8AF9C4EE5F5C022EE0EE1CEA09F430FF46ED9BE665`. The cause of the difference and original WS01 XML bytes are unverified. The binary versions are also unverified.

| Event | Policy | Scope / rationale |
|---|---|---|
| 1, 6, 8 | Empty exclude | Process creation, driver loading, remote threads without explicit exclusions |
| 3 | OR include | Destination IP begins with 10.10. or image ends with one of eight selected executable names; not restricted to connections satisfying both |
| 10 | OR include | Target image ends with lsass.exe, winlogon.exe or csrss.exe |
| 11 | OR include | Temp, Downloads, Startup paths or five executable/script suffixes |
| 12–14 | OR include | Selected Run, Winlogon, Services, IFEO and TaskCache registry paths |
| 17–22, 25 | Empty exclude for configured event groups | Named pipes, WMI subscriptions, DNS and process tampering without explicit exclusions |
| 2, 5, 7, 9, 15, 23, 24, 26 | Empty include | Suppressed in this baseline |

The filters balance collection scope and storage, rather than asserting detection coverage. Broad categories can be noisy; the network filter can miss external traffic from other programs, and the registry/file filters omit paths outside the listed criteria. Event 7 DLL loading is explicitly disabled. No advanced category is considered validated solely because its filter is configured.

### Local event evidence

The four expected local records on each host are preserved in [DC01 evidence](../../assets/evidence/phase-2-monitoring/dc01-sysmon-events.md) and [WS01 evidence](../../assets/evidence/phase-2-monitoring/ws01-sysmon-events.md). The PowerShell process GUID links the network, file and DNS events and identifies the parent of the test command. The TCP/53 connection is not proof that it carried the displayed DNS query.

### End-to-end Sysmon collection — original manager archive

On 6 December the operator recovered the eight historical records from `/var/ossec/logs/archives/2026/Dec/ossec-archive-05.json.gz`. The archive contains raw collected events from the earlier temporary JSON archiving window; this is distinct from the daily alerts archive. The matching key is agent ID + channel + RecordId + Event ID; process GUIDs and selected payload fields were also compared with the local Windows evidence.

| Host | Event ID | RecordId | Sysmon UTC time (5 Dec) | Manager timestamp (CET, 5 Dec) | Observed difference |
|---|---:|---:|---|---|---:|
| DC01 | 1 | 2297 | 20:18:37.938 | 21:18:38.975 | 1.037 s |
| DC01 | 3 | 2304 | 20:18:38.070 | 21:18:40.400 | 2.330 s |
| DC01 | 11 | 2318 | 20:18:48.314 | 21:18:48.766 | 0.452 s |
| DC01 | 22 | 2323 | 20:18:51.793 | 21:18:54.713 | 2.920 s |
| WS01 | 1 | 895 | 20:18:59.966 | 21:19:01.034 | 1.068 s |
| WS01 | 3 | 901 | 20:19:00.117 | 21:19:02.183 | 2.066 s |
| WS01 | 11 | 914 | 20:19:10.431 | 21:19:10.740 | 0.309 s |
| WS01 | 22 | 918 | 20:19:10.417 | 21:19:11.862 | 1.445 s |

All eight records match the expected source, channel, decoder and local record. Timestamp differences (0.309–2.920 s; mean 1.453 s) are retained for evidence comparison only, not as a performance or detection-latency claim.

[Selected original manager archive fields](../../assets/evidence/phase-2-monitoring/sysmon-manager-events.json). The published selection preserves original field values, omits unrelated session metadata and does not include full raw messages.

### Verification recipe (Windows hosts; administrative PowerShell)

```powershell
Get-Service WazuhSvc,Sysmon,Sysmon64 -ErrorAction SilentlyContinue
$log = 'Microsoft-Windows-Sysmon/Operational'
Get-WinEvent -FilterHashtable @{LogName=$log; Id=1,3,11,22} -MaxEvents 40 |
  Select-Object TimeCreated,Id,RecordId,ProviderName
Get-WinEvent -ListLog 'Microsoft-Windows-PowerShell/Operational',
  'Microsoft-Windows-Windows Defender/Operational' |
  Select-Object LogName,IsEnabled,RecordCount
```

Locate the installed Sysmon executable from its service path, then run its configuration display option (`-c` without an XML argument) to inspect active settings. Retrieve the original deployment XML from the operator's installation files if present. The displayed configuration may not reproduce the original XML exactly. On SOC01, group configuration is under `/var/ossec/etc/shared/<group>/agent.conf`; use read-only inspection. Do not publish agent authentication keys, enrollment passwords, or raw logs containing credentials.

<a name="ref-linux"></a>
## 4. Linux, Auditd, FIM and web logs

WEB01 is Ubuntu Server 26.04.1 LTS at `10.10.20.10/24` (M14). The shared Linux policy adds Auditd, while the web-server policy adds Nginx logs and FIM. Other local sources were reported; exact effective local settings remain unverified.

### Auditd

| Item | Recovered value |
|---|---|
| Service | Active |
| Output | `/var/log/audit/audit.log` |
| Format | ENRICHED |
| `max_log_file` | 8 MiB |
| `num_logs` | 5 |
| Lost / backlog | 0 / 0 at the reported inspection |

The 6 December exports of `auditctl -l` and `/etc/audit/rules.d/*.rules` confirm 14 loaded baseline rules matching the persistent definitions. Only two audit keys are used in this baseline: `audit-wazuh-c` for command execution and `audit-wazuh-w` for writes/attribute changes. Other Wazuh audit key conventions are not active rules in this export.

**Persistent configuration — `/etc/audit/rules.d/audit.rules`** (functional directives, original comments omitted):

```text
-D
-b 8192
--backlog_wait_time 60000
-f 1
```

**Persistent configuration — `/etc/audit/rules.d/50-soc-baseline.rules`** (operator export):

```text
# SOC Engineering Lab
# Linux Audit Baseline v1

# Privileged command execution from authenticated sessions
-a always,exit -F arch=b64 -S execve,execveat -F euid=0 -F auid!=unset -k audit-wazuh-c
-a always,exit -F arch=b32 -S execve,execveat -F euid=0 -F auid!=unset -k audit-wazuh-c

# User and group management
-a always,exit -F arch=b64 -F path=/etc/passwd -F perm=wa -k audit-wazuh-w
-a always,exit -F arch=b64 -F path=/etc/shadow -F perm=wa -k audit-wazuh-w
-a always,exit -F arch=b64 -F path=/etc/group -F perm=wa -k audit-wazuh-w
-a always,exit -F arch=b64 -F path=/etc/gshadow -F perm=wa -k audit-wazuh-w

# Privilege management
-a always,exit -F arch=b64 -F path=/etc/sudoers -F perm=wa -k audit-wazuh-w
-a always,exit -F arch=b64 -F dir=/etc/sudoers.d/ -F perm=wa -k audit-wazuh-w

# SSH configuration
-a always,exit -F arch=b64 -F dir=/etc/ssh/ -F perm=wa -k audit-wazuh-w

# Systemd persistence
-a always,exit -F arch=b64 -F dir=/etc/systemd/system/ -F perm=wa -k audit-wazuh-w

# Audit configuration integrity
-a always,exit -F arch=b64 -F dir=/etc/audit/ -F perm=wa -k audit-wazuh-w

# Scheduled tasks
-a always,exit -F arch=b64 -F path=/etc/crontab -F perm=wa -k audit-wazuh-w
-a always,exit -F arch=b64 -F dir=/etc/cron.d -F perm=wa -k audit-wazuh-w
-a always,exit -F arch=b64 -F dir=/var/spool/cron -F perm=wa -k audit-wazuh-w
```

The 14 loaded rules match the persistent baseline: two execution rules with effective UID 0 and a set login UID, and twelve b64 file/directory rules with write and attribute permissions. This does not cover all root daemon activity, reads or 32-bit file operations. Current immutable/enabled status requires `auditctl -s`. The `-D` directive clears rules when applied; do not apply the file blindly to a running host.

### FIM configuration

| Item | Value |
|---|---|
| Frequency | 43200 seconds (12 hours) |
| Scan on start | yes |
| `/var/www/corp-web` | realtime=yes, check_all=yes, report_changes=yes |
| `/etc/nginx` | realtime=yes, check_all=yes, report_changes=no |

The scan interval and startup scan were reported in the implementation notes; they are not in the exported shared policy below.

Recovered alert fields confirm 554 added (level 5), 550 modified (level 7), 553 deleted (level 7) for each of the two test files. All six expected lifecycle alerts are present. A report_changes diff may contain sensitive application data; only use harmless lab content for this feature. Actual exclusion lists and merged `syscheck` settings need confirmation.

### Nginx telemetry

| Item | Recovered value |
|---|---|
| Web root | `/var/www/corp-web` |
| Access log | `/var/log/nginx/access.log` |
| Error log | `/var/log/nginx/error.log` |
| Access decoder | `web-accesslog` |
| Error decoder | `nginx-errorlog` |
| Reported response tests | 200, 403, 404 from local WEB01 |
| Reported alert rules | 31101 (403/404 access); 31301 (403 error) |

The 6 December export confirms `syslog` for both Nginx logs and the two realtime FIM directories in `linux-web-servers/agent.conf`. The `linux-common/agent.conf` contains a single `localfile` for `/var/log/audit/audit.log` with format `audit`. The exact Nginx site is now confirmed by the 6 December export; the effective merged agent configuration remains pending.

**Deployed Nginx site — `/etc/nginx/sites-available/corp-web`** (enabled via `/etc/nginx/sites-enabled/corp-web`):

```nginx
server {
    listen 10.10.20.10:80 default_server;
    server_name web01.corp.example.test;

    root /var/www/corp-web;
    index index.html;

    server_tokens off;
    autoindex off;

    access_log /var/log/nginx/access.log combined;
    error_log /var/log/nginx/error.log warn;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

The explicit address binds this server block to the DMZ IPv4 address; it does not grant inter-zone access or prove the DNS name resolves. `server_tokens off` suppresses the version, not all server identification; `autoindex off` prevents directory listings by this module. The combined access log records request and response metadata; the error log uses the warn threshold. HTTP has no TLS in this site block. The operator ran `systemctl is-active nginx auditd wazuh-agent` on 6 December and received three active statuses. A listening socket check and central alert evidence are separate validation steps.

```xml
<!-- linux-common/agent.conf: functional content -->
<agent_config>
  <localfile>
    <log_format>audit</log_format>
    <location>/var/log/audit/audit.log</location>
  </localfile>
</agent_config>
```

```xml
<!-- linux-web-servers/agent.conf: functional content -->
<agent_config>
  <localfile>
    <log_format>syslog</log_format>
    <location>/var/log/nginx/access.log</location>
  </localfile>
  <localfile>
    <log_format>syslog</log_format>
    <location>/var/log/nginx/error.log</location>
  </localfile>
  <syscheck>
    <directories realtime="yes" check_all="yes" report_changes="yes">/var/www/corp-web</directories>
    <directories realtime="yes" check_all="yes" report_changes="no">/etc/nginx</directories>
  </syscheck>
</agent_config>
```

The group configuration above is the exported policy, not a reconstruction of the effective agent settings.

### Original alert recovery and validation

Nine matching records were recovered from `/var/ossec/logs/alerts/2026/Dec/ossec-alerts-05.json.gz`. The [JSON evidence](../../assets/evidence/phase-2-monitoring/web01-fim-nginx.json) preserves selected original fields.

| Test | Timestamp (CET, 5 December 2026) | Rule | Level | Object |
|---|---|---:|---:|---|
| Error log | 23:28:25.105 | 31301 | 3 | /var/log/nginx/error.log |
| Access log (two records) | 23:28:25.151 | 31101 | 5 | /var/log/nginx/access.log |
| Add | 23:35:03.900 | 554 | 5 | /var/www/corp-web/SOC-FIM-TEST.html |
| Modify | 23:35:13.376 | 550 | 7 | /var/www/corp-web/SOC-FIM-TEST.html |
| Delete | 23:35:17.709 | 553 | 7 | /var/www/corp-web/SOC-FIM-TEST.html |
| Add | 23:38:43.080 | 554 | 5 | /etc/nginx/SOC-FIM-CONFIG-TEST.txt |
| Modify | 23:39:01.705 | 550 | 7 | /etc/nginx/SOC-FIM-CONFIG-TEST.txt |
| Delete | 23:39:18.306 | 553 | 7 | /etc/nginx/SOC-FIM-CONFIG-TEST.txt |

All records identify WEB01, agent 003, IP 10.10.20.10. Both 31101 records share a timestamp and have different firedtimes values; without raw requests do not count them as distinct attacks. HTTP 200/403/404 status-specific checks remain historical reports. The current-file [alert inventory](../../assets/evidence/phase-2-monitoring/web01-alert-inventory.md) confirms 107 rule 80792 command alerts and 237 rule 80730 alerts; it does not independently verify every monitored path or the precise underlying audit records. Native MITRE and vulnerability labels are not proof of adversarial activity or independent remediations.

### Verification recipe (WEB01; administrator)

```bash
sudo systemctl is-active wazuh-agent auditd nginx
sudo auditctl -s
sudo auditctl -l
sudo grep -E '^[[:space:]]*(log_file|log_format|max_log_file|num_logs|max_log_file_action)[[:space:]]*=' /etc/audit/auditd.conf
sudo ls -l /etc/audit/rules.d/
sudo nginx -t
sudo ss -lntp
sudo ls -l /var/log/nginx/access.log /var/log/nginx/error.log /var/log/audit/audit.log
```

Inspect `/etc/audit/rules.d/`, the applicable Nginx site file and the agent's effective local/centralized configuration. Sanitize Nginx upstream authentication headers, API keys, certificate private-key locations and any embedded credentials before exporting. Use new harmless marker tests only if a missing historical result requires fresh evidence.

<a name="ref-firewall-logs"></a>
## 5. pfSense Syslog normalization and detection

### Collection stages

| Setting | Recovered value |
|---|---|
| Source FW01 | `10.10.30.1` (SOC interface) |
| Destination SOC01 | `10.10.30.10:514/udp` |
| Source type | pfSense firewall `filterlog` messages |
| Initial receiver | Wazuh remote Syslog; failed expected decoding |
| Initial format | RFC3164, hostname mismatch/absence reported |
| Attempted alternative | RFC5424, decoding still failed |
| Final receiver | Rsyslog on SOC01 |
| Normalized file | `/var/log/pfsense/filter.log` |
| Consumer | Wazuh `localfile` |
| Native decoder path | `/var/ossec/ruleset/decoders/0455-pfsense_decoders.xml` |

The initial direct listener was replaced by Rsyslog; do not enable both on UDP 514.

### Deployed Rsyslog configuration (6 December export)

File: `/etc/rsyslog.d/30-pfsense.conf`. The operator supplied the exact content:

```conf
# SOC Engineering Lab - pfSense log normalization

module(load="imudp")

template(name="PfSenseNormalized" type="string"
    string="%timereported:::date-rfc3164% %hostname% %app-name%[%procid%]:%msg:::sp-if-no-1st-sp%%msg%\n"
)

ruleset(name="PfSenseRemote") {
    if $fromhost-ip == "10.10.30.1" and $programname == "filterlog" then {
        action(
            type="omfile"
            file="/var/log/pfsense/filter.log"
            template="PfSenseNormalized"
            fileOwner="syslog"
            fileGroup="adm"
            fileCreateMode="0640"
        )
    }
    stop
}

input(
    type="imudp"
    address="10.10.30.10"
    port="514"
    ruleset="PfSenseRemote"
)
```

The dedicated ruleset selects only filterlog from FW01's SOC address, writes a reconstructed header and original message body, and stops further processing of input assigned to this ruleset. The source-IP check is not cryptographic authentication. Wazuh consumes the normalized file without owning UDP 514; agent TCP 1514 remains separate. The 6 December export confirms the following exact Wazuh input in `/var/ossec/etc/ossec.conf` (lines 41–44):

```xml
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/pfsense/filter.log</location>
</localfile>
```

The indexed alert now provides an actual normalized log sample and its decoded fields (section 5 below). A corresponding pre-normalization packet/message capture is not available. Do not modify the vendor decoder to reproduce this design.

### Native Wazuh rule chain

| Rule | Recovered semantics |
|---|---|
| 87700 | Base grouping for pfSense events |
| 87701 | Firewall block, level 5, `no_log` reported |
| 87702 | Repeated block alert; level 10; frequency 18; timeframe 45 seconds; ignore 240 seconds |

The installed `/var/ossec/ruleset/rules/0540-pfsense_rules.xml` confirms the native rule chain. Rule 87702 correlates repeated 87701 blocks by source IP. Rule 87701 uses `no_log`, so individual events need not appear as standalone alerts. The vendor's MITRE ATT&CK T1110 mapping does not establish credential brute force in this test. Severity 10 is the rule's assigned severity, not measured attack impact.

### End-to-end test (5–6 December; alert export verified)

| Field | Observation |
|---|---|
| Source | WEB01 10.10.20.10 |
| Destination | SOC01 10.10.30.10 TCP 443 |
| Action | block |
| Interface | em3 |
| Tracker | 1795623733 |
| Wazuh alert | Rule 87702, level 10 |
| Threshold recorded | 18 events in 45 seconds; ignore 240 seconds |

The [original alert fields](../../assets/evidence/phase-2-monitoring/pfsense-87702.json) identify the manager as agent 000, decoder `pf`, timestamp `2026-12-06T00:24:59.260+0100` and the normalized log path. M35 independently confirms that the alert is indexed and visible in Threat Hunting.

The [indexed message export](../../assets/evidence/phase-2-monitoring/pfsense-87702-indexed-messages.json) adds the actual normalized `full_log`, predecoder fields and 11 lines in `previous_output`. All 12 visible messages identify em3, tracker 1795623733, action block and TCP traffic from WEB01 to SOC01:443. Their source ports differ. This is stronger evidence of repeated blocked traffic, but the export is not the full set of 18 events used by the rule and does not establish 18 distinct sessions. The index date is 5 December because the event's UTC timestamp is 23:24:59.260Z; its local timestamp is 6 December 00:24:59.260 CET.

### Verification recipe (SOC01; administrator)

```bash
sudo systemctl is-active rsyslog wazuh-manager
sudo ss -lunp | grep ':514'
sudo rsyslogd -N1
sudo ls -l /var/log/pfsense/filter.log
sudo grep -R -nE 'filterlog|/var/log/pfsense|514' /etc/rsyslog.conf /etc/rsyslog.d
sudo grep -n -B 3 -A 4 '/var/log/pfsense/filter.log' /var/ossec/etc/ossec.conf
sudo grep -R -nE 'id="8770[012]"' /var/ossec/ruleset/rules /var/ossec/etc/rules
```

Inspect one sanitized recent `filter.log` line and use `/var/ossec/bin/wazuh-logtest` interactively to verify decoder and rule matching. An offline rule test does not prove live ingestion, so compare a fresh controlled denial with the normalized file and the actual alert. Do not disclose raw unrelated events, passwords or tokens. Inspect configured remote log settings on FW01; no configuration export of the full firewall should be published without sanitization.

<a name="ref-suricata"></a>
## 6. Suricata DMZ IDS and EVE transport

### Sensor configuration (6 December 2026)

| Setting | Implementation record |
|---|---|
| Package / engine | pfSense Suricata 7.0.10 / Suricata 8.0.7 RELEASE |
| Interface | DMZ, em3, description DMZ — NIDS |
| Mode | IDS; Block Offenders off |
| HOME_NET | HOME_NET_DMZ, custom 10.10.20.0/24; automatic address selections disabled |
| EXTERNAL_NET | Default; expected !$HOME_NET; generated variable not exported |
| Rules | ET Open, updates every 12h; native protocol/anomaly categories; flowbit resolution enabled |
| Capture | AutoFP, promiscuous mode enabled, snaplen 1518 |
| EVE output | FILE; alerts, HTTP/TLS extended metadata, DNS, HTTP2, QUICv1, flow, SSH, tracked files, statistics and anomalies selected |
| Rule categories | 30 ET Open categories and 11 native Suricata categories; complete selection below |
| Payload / packet dump | Disabled; no packet capture or file-store enabled |
| EVE path | /var/log/suricata/suricata_em361772/eve.json (observed) |

The full generated YAML, precise active rule count, and complete effective configuration are not exported. The path is specific to this interface instance; confirm it again following reconfiguration or reinstall. EVE records contain network metadata, including IP and MAC addresses; access should remain restricted.

Custom rule (SID 1000001, rev 1):

```text
alert http $EXTERNAL_NET any -> $HOME_NET any (msg:"SOC LAB - HTTP Detection Test"; flow:established,to_server; http.uri; content:"/soc-test"; sid:1000001; rev:1;)
```

This tests a marker substring in HTTP URI on an established client-to-server flow. It is not a malicious-traffic signature or a test of encrypted HTTPS visibility. IDS observes the DMZ interface; traffic denied before reaching it, intra-zone traffic, and other interfaces are outside this test. Selected categories in the implementation record:

- Native: app-layer-events, decoder-events, dns-events, files, http-events, http2-events, quic-events, ssh-events, stream-events, tls-events, websocket-events.
- ET Open: attack_response, botcc.portgrouped, botcc, coinminer, compromised, current_events, dns, dos, drop, dshield, dyn_dns, exploit, exploit_kit, hunting, info, ja3, malware, phishing, remote_access, scan, shellcode, sql, ta_abused_services, threatview_CS_c2, tor, user_agents, web_client, web_server, web_specific_apps, worm.

### Syslog-ng forwarding on FW01

Package 1.16.5, dependency syslog-ng 4.11.0_2. General UI settings used SOC interface, enabled service, UDP 5140 default listener, /var/syslog-ng/default.log, daily archives, gzip, seven archives, SCL unchecked. UDP 5140 is the package's unrelated default receiver; no firewall opening was added for it. Do not confuse that listener with outgoing TCP 5514. These settings and objects are implementation instructions followed by a successful syntax/startup and transport test, not a byte-for-byte export of the generated Syslog-ng configuration.

Advanced objects:

```conf
source s_suricata {
    file(
        "/var/log/suricata/suricata_em361772/eve.json"
        follow-freq(1)
        flags(no-parse)
    );
};

destination d_soc01_suricata {
    network(
        "10.10.30.10"
        transport("tcp")
        port(5514)
        localip("10.10.30.1")
        template("${MESSAGE}\n")
    );
};

log {
    source(s_suricata);
    destination(d_soc01_suricata);
    flags(flow-control);
};
```

The log object was named l_suricata in the UI. The template sends the original message body and newline framing. Flow control is enabled; persistent disk buffering, TLS and outage/restart recovery were not validated. Source-IP restrictions are not cryptographic authentication.

### SOC01 Rsyslog receiver — exported configuration

File: /etc/rsyslog.d/40-suricata.conf:

```conf
# SOC Engineering Lab - Suricata EVE collection

module(load="imtcp")

template(name="SuricataRawJSON" type="string"
    string="%rawmsg%\n"
)

ruleset(name="SuricataRemote") {
    if $fromhost-ip == "10.10.30.1" then {
        action(
            type="omfile"
            file="/var/log/suricata/eve.json"
            template="SuricataRawJSON"
            fileOwner="syslog"
            fileGroup="adm"
            fileCreateMode="0640"
        )
    }
    stop
}

input(
    type="imtcp"
    address="10.10.30.10"
    port="5514"
    ruleset="SuricataRemote"
)
```

The directory /var/log/suricata was created with mode 0750 and syslog:adm ownership. On the first test, the receiver split statistics messages into 8,096 and 884 character lines; 946 of the latest 1,000 lines failed independent JSON parsing. The following global directive was added before module loading in /etc/rsyslog.conf (confirmed by operator export):

```conf
global(maxMessageSize="64k")
```

After syntax validation and restart, 8,981-character stats lines parsed as JSON. This fixes the observed messages, not all possible payload lengths. The old mixed file was renamed to eve-before-fix.json; HUP caused Rsyslog to reopen the active file. The old file was eventually compressed to 217 KiB and is not included in the automatic rotation stanza.

### Wazuh manager collection

The following localfile was added to /var/ossec/etc/ossec.conf, within ossec_config, after the pfSense input; a pre-change backup was created locally. The collector syntax check produced no errors and the manager logged that it was analyzing the new file at 19:48:18.

```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>
```

Native Wazuh rule 86601, level 3, groups ids/suricata, decoder json, was observed; no custom Wazuh rule or decoder was needed. Agent 000 identifies the local collector, not the original network endpoint. The original source and destination are in data.src_ip and data.dest_ip.

### Rotation and test results

On FW01, automatic log management was enabled with EVE limit 10 MB and retention 7 days; global directory size limit and remove-on-uninstall disabled. Other configured limits from the implementation: alert/block 500 KB and 14 days; http 1 MB and 7 days; sid_changes 250 KB and 14 days; stats 500 KB and 7 days; tls 500 KB and 14 days. The cron check runs every five minutes, not continuously. At 20:05 an EVE file of 15 MiB was archived and the active inode changed from 241703 to 241744; the 10 MB threshold is not a hard cap. No manual service restart was used during this rotation. SOC01 received stats spanning the boundary. Full retention expiry and loss-free delivery have not been tested.

SOC01 /etc/logrotate.d/suricata (configured stanza; forced rotation verified):

```conf
/var/log/suricata/eve.json {
    daily
    maxsize 100M
    rotate 7
    missingok
    notifempty
    compress
    delaycompress
    create 0640 syslog adm
    postrotate
        systemctl kill -s HUP --kill-who=main rsyslog.service
    endscript
}
```

At 19:56 the archive eve.json.1 (539 KiB) and new active file were observed, with valid new stats and active logrotate.timer. The later HTTP marker at 20:07 generated another manager alert after both rotations.

| Test | Result |
|---|---|
| Initial local HTTP | WEB01: 200; WS01 timed out until scoped UFW exception added |
| Routed ordinary request | HTTP 200; no matching custom alert observed in test sequence |
| Routed marker request | HTTP 404; SID 1000001 and native Wazuh rule 86601 observed |
| Indexing | First alert indexed, M37 and original indexed JSON |
| Post-rotation marker | New EVE at 20:07:24.918350, manager alert 20:07:25.983; index not independently rechecked |
| Segmentation restoration | WS01 timed out with WEB01 UFW exception still in place; em2 block logged at 20:11:39, tracker 1795620933; UFW exception then deleted |
| Point-in-time regression | 5/5 services active, 3/3 agents active, firewall logs fresh, 100/100 sampled EVE lines valid |

The normal policy was restored; do not retain the temporary WS01 → WEB01 TCP 80 pass on USERS or WEB01 UFW. A repeat positive test requires a fresh, authorized and time-limited exception in both places, removed immediately after testing. No requirement to reopen HTTP permanently.

Evidence: [EVE records](../../assets/evidence/phase-2-monitoring/suricata-eve-alerts.json), [indexed alert](../../assets/evidence/phase-2-monitoring/suricata-86601-indexed.json), [manager alert excerpts](../../assets/evidence/phase-2-monitoring/suricata-86601-manager-alerts.json), [terminal evidence](../../assets/evidence/phase-2-monitoring/suricata-validation.md), M36 and M37.

Read-only checks on SOC01:

```bash
sudo rsyslogd -N1
sudo ss -lntup | grep -E ':514\b|:5514\b'
sudo tail -n 100 /var/log/suricata/eve.json |
  jq -Rrc 'try (fromjson | .event_type) catch "INVALID_JSON"' |
  sort | uniq -c
sudo jq -c 'select(.data.alert.signature_id == "1000001") | {timestamp,rule,location}' /var/ossec/logs/alerts/alerts.json | tail -n 2
systemctl is-active logrotate.timer
```

On FW01, confirm the EVE path, inode, Syslog-ng syntax and process, and Suricata status using read-only UI/shell checks. Keep configuration exports sanitized. Do not force additional log rotation or generate test traffic solely for a screenshot.

<a name="ref-retention"></a>
## 7. Log retention and rotation

The normalized pfSense file is rotated by Logrotate. The recovered result records `filter.log.1`, a recreated active file with mode `0640` and ownership `syslog:adm`, and an active `logrotate.timer`.

The 6 December export confirms the complete deployed `/etc/logrotate.d/pfsense` stanza:

```conf
/var/log/pfsense/filter.log {
    daily
    maxsize 20M
    rotate 7
    missingok
    notifempty
    compress
    delaycompress
    create 0640 syslog adm
    postrotate
        systemctl kill -s HUP --kill-who=main rsyslog.service
    endscript
}
```

This keeps seven rotations (not necessarily seven days), allows size-triggered rotation when Logrotate is invoked, delays compression of the newest rotated file and signals Rsyslog to reopen logs. The 20M threshold is not a continuous hard cap. A successful rename/recreate alone does not demonstrate that Rsyslog reopens its file or that Wazuh resumes reading. Fresh normalized firewall logs were observed after the reported historical rotation, including the 20:11:39 restored segmentation denial. At 20:38 the active file and filter.log.1 were present. Twenty controlled HTTPS attempts from WEB01 to SOC01 returned timeout code 28; the normalized file contained the blocks and the manager generated rule 87702 at 20:39:16.041 CET (level 10, tracker 1795623733). This confirms detection after the historical rotation, not loss-free delivery or indexing of the second alert. See [closure evidence](../../assets/evidence/phase-2-monitoring/monitoring-closure.md). Avoid forcing another rotation merely for a screenshot.

| Storage class | State at checkpoint |
|---|---|
| Auditd local logs | 8 MiB/file, 5 files reported; rotation action needs confirmation |
| pfSense normalized logs | Archive present; daily, maxsize 20M, seven rotations and delayed compression; fresh post-rotation 87702 manager alert observed |
| Suricata source EVE | 10 MB rotation trigger, 7-day retention configured; scheduled rotation and continuity observed |
| Suricata received EVE | Daily, maxsize 100M, seven rotations; forced rotation and subsequent manager alert observed |
| Suricata historical pre-fix gzip | 217 KiB, outside rotation policy; review/remove when no longer needed |
| Wazuh JSON archives | Temporarily enabled for validation, then disabled (`logall_json=no`) |
| Wazuh alerts/indexer | Three daily alert indexes (10,808 documents, approximately 21.7 MB at inspection); no ISM policy; lifecycle deferred to Phase 6 |

**Verification recipe (SOC01):**

```bash
systemctl status logrotate.timer --no-pager
sudo ls -l /var/log/pfsense/
sudo grep -R -n '/var/log/pfsense' /etc/logrotate.conf /etc/logrotate.d
sudo logrotate --debug /etc/logrotate.conf
```

Debug mode previews the configuration without rotating logs. Capture only the applicable stanza, not the entire machine's logs or backup files. Verify Wazuh's index lifecycle separately rather than treating OS rotation as index retention. On 6 December the dashboard showed no state management policies and the three daily alert indexes were unmanaged. With 87G available at the earlier disk sample, automatic deletion was intentionally deferred to Phase 6 to preserve investigation history. Review storage growth in the meantime; the proposed 90-day policy was not deployed.

<a name="ref-tests"></a>
## 8. Validation register

Stable IDs below are assigned during documentation to identify historical observations and pending tests; they were not necessarily used during execution. **Observed** means screenshot or original terminal/JSON evidence; **Reported** means implementation observations without corresponding primary evidence in the package; **Pending** means no result is claimed. IDs MON-024–026 and MON-029–032 record the Suricata implementation and validation.

| ID | Test | Expected | Result | Evidence |
|---|---|---|---|---|
| MON-001 | SOC01 addressing and DNS | Static IP, FW01 route/resolver | Observed | M04 |
| MON-002 | Repository reachability | DNS resolves, HTTPS response | Observed (403 at root) | M05 |
| MON-003 | Time sync | FW01 selected, comparable timestamps | Reported (+1.061 ms sample) | Operator record |
| MON-004 | Wazuh install/dashboard | Installer completes; dashboard opens | Observed | M06, M07 |
| MON-005 | Wazuh service and index health | Active services, Filebeat output, green indexer | Reported | 23/23 shards; TLS 1.2 |
| MON-006 | USERS and DMZ firewall exceptions | Specific hosts allowed before private block | Observed | M12, M33; alias numeric contents reported |
| MON-007 | Windows endpoint TCP 1514 and 1515 | Reachable from authorized agents | Reported | WS01, DC01 |
| MON-008 | Windows endpoint TCP 443 and 55000 | Unreachable from endpoint networks | Reported | WS01, DC01 |
| MON-009 | Agent enrollment | Three agents enrolled and transmitting | Observed | M32 shows all three active; manager records identify agents 001–003 |
| MON-010 | Windows alert ingestion | WS01 and DC01 alerts in SIEM | Observed | M13 |
| MON-011 | Native Windows archive events | 4688, 4103, 4104, 1000/1001 received | Reported | Both hosts; archives reset to no |
| MON-012 | Sysmon event collection | 1, 3, 11, 22 generated and received | Observed end to end (8/8 selected records) | Eight local and matching manager archive records |
| MON-013 | Auditd running and central ingestion | Active rules; lost/backlog checked; audit alerts | Observed (service, rules and alert inventory); historical 0/0 reported | 6 December terminal exports; 107 command and 237 permission-check alerts |
| MON-014 | FIM file creation | Rule 554 | Observed | Two marker paths; M34a/M34b and archived JSON |
| MON-015 | FIM file modification | Rule 550 | Observed | Two marker paths; M34a/M34b and archived JSON |
| MON-016 | FIM file deletion | Rule 553 | Observed | Two marker paths; M34a/M34b and archived JSON |
| MON-017 | Local HTTP 200 | Benign success recorded | Reported | WEB01 |
| MON-018 | Local HTTP 403 | Access/error records; expected alert | Alert ingestion observed; status reported | 31101/31301 archived JSON omits HTTP status |
| MON-019 | Local HTTP 404 | Access record; expected alert | Alert ingestion observed; status reported | 31101 archived JSON omits HTTP status |
| MON-020 | Firewall Syslog direct decoding | Parse received message | Reported failed | RFC3164 and RFC5424 attempts |
| MON-021 | Normalized firewall ingestion | Native decoder processes normalized event | Observed | Exact configuration and indexed normalized message |
| MON-022 | Repeated WEB01 → SOC01:443 deny | Rule 87702 alert | Observed | M35, [decoded alert](../../assets/evidence/phase-2-monitoring/pfsense-87702.json) and [normalized messages](../../assets/evidence/phase-2-monitoring/pfsense-87702-indexed-messages.json) |
| MON-023 | Logrotate | Rotated file, correct permissions | Reported | filter.log.1, 0640 syslog:adm |
| MON-024 | DMZ IDS signature | Ordinary URI no matching SID; marker triggers SID 1000001 | Observed within test sequence | M36; HTTP 200/404; EVE |
| MON-025 | EVE transport and SIEM | Valid JSON, native 86601 alert indexed | Observed | Transport fragmentation corrected; M37, indexed JSON |
| MON-026 | EVE rotation both collectors | Continued collection and new manager alert | Observed | Source inode change, receiver archive/reopen, second EVE and manager alert |
| MON-027 | Firewall-specific post-rotation detection | Fresh native 87702 alert | Observed | Archive present, 20/20 denied, new level-10 alert at 20:39:16.041 |
| MON-028 | Final scoped endpoint regression | Active services/agents, fresh endpoint alerts | Observed | Both Windows services running on each host, WEB01 services active and local HTTP 200; three endpoints with fresh manager alerts at 20:47–20:49 |
| MON-029 | Restore segmentation | WS01 → WEB01 HTTP denied; temporary host exception removed | Observed | Timeout, em2 tracker 1795620933, UFW deletion |
| MON-030 | EVE integrity | New sampled lines parse | Observed | 100/100 valid; not loss audit |
| MON-031 | Service and endpoint health | Five services and three agents active | Observed | Terminal evidence, fresh firewall logs |
| MON-032 | Mixed historical EVE cleanup | Isolated archive compressed | Observed | 217 KiB gzip, outside rotation |
| MON-033 | Index lifecycle inventory | Inspect current indices and policies | Observed; ISM deferred | Three daily alert indexes green and unmanaged, no existing policies; Phase 6 retention task |

Do not sum mixed observations into an unqualified pass percentage; these rows include repeated stages, an initial failed design, and outstanding work.

<a name="ref-closure"></a>
## 9. Remaining checks and evidence

The implementation is supported by original screenshots and selected terminal/JSON exports. See the [screenshot index](../../assets/screenshots/phase-2-monitoring/README.md) and [terminal evidence](../../assets/evidence/phase-2-monitoring/README.md).

| Remaining check | Purpose |
|---|---|
| Port alias numeric contents and full group assignment | Improve exact reproducibility; M32/M33 confirm the active agents and firewall rule |
| Exact WS01 XML and effective endpoint settings | Improve reproducibility; displayed Sysmon filters match DC01 but hashes differ |
| HTTP status fields, selected Auditd raw event and original pre-normalization Syslog message | Optional supporting detail; the normalized message and alert are now available |
| Wazuh retention and capacity (Phase 6) | Index lifecycle management and expiry verification; both firewall and Suricata post-rotation manager detections confirmed |
| Suricata effective configuration and resilience | Generated config export optional; validate larger events, TLS/outage/restart recovery and full loss accounting if required |
| Extended regression, IPv6 and recovery | Wider coverage and recovery tracked in the [roadmap](../../ROADMAP.md); final scoped endpoint regression complete |

Keep dates and evidence scope when adding new validation. The selected monitoring baseline is closed. The final regression proves fresh alert receipt from all three endpoints, not exact matching of every test process or comprehensive coverage. The observed SMB and Microsoft Defender LSASS alerts are investigation candidates for Phase 3, not confirmed false positives. Extended effective configuration, resilience and retention checks are deferred to Phase 6; see the roadmap.

[← Monitoring walkthrough](../03-security-monitoring.md) · [Roadmap](../../ROADMAP.md)
