# Technical reference — Security monitoring

[Home](../../README.md) · [Monitoring walkthrough](../03-security-monitoring.md) · [Network reference](network.md) · [Windows reference](windows.md) · [Evidence index](../../assets/screenshots/phase-2-monitoring/README.md)

**Checkpoint:** 6 December 2026. This appendix consolidates settings recovered from the implementation conversation and the supplied screenshots. It is not a full export of the live lab. Commands marked **verification recipe** are proposed read-only checks, not a claim that the commands were executed during implementation. XML fragments marked **reconstruction** show the documented intent, not byte-for-byte copies. Do not overwrite an installed configuration using these fragments.

## Reference index

- [SOC01 platform and Wazuh health](#ref-platform)
- [Access policy, firewall rules and agent inventory](#ref-access)
- [Windows telemetry and Sysmon](#ref-windows)
- [Linux, Auditd, FIM and web logs](#ref-linux)
- [pfSense Syslog normalization and detection](#ref-firewall-logs)
- [Log retention](#ref-retention)
- [Suricata sensor](#ref-suricata)
- [Validation register](#ref-tests)
- [Configuration and evidence closure](#ref-closure)

<a name="ref-platform"></a>
## 1. SOC01 platform and Wazuh health

| Item | Recovered value | Basis |
|---|---|---|
| Host | `soc01`, VMware, amd64 | M04 |
| First OS | Ubuntu 26.04.1 LTS, kernel 7.0.0-44 | M01 (superseded) |
| Final OS | Ubuntu 24.04.5 LTS, kernel 6.8.0-151-generic | M04 |
| NIC / IPv4 | `ens33`, `10.10.30.10/24` | M04 |
| Default route / DNS | `10.10.30.1` | M04 |
| Search domain | `corp.example.test` | M04 |
| NTP / time zone | `10.10.30.1`, Europe/Paris | Operator record |
| Time offset | +1.061 ms at the reported sample | Operator record; not continuous measurement |
| Allocation | 4 vCPU, 120 GB disk, 8 → 6 GiB RAM | Operator record; unit of disk capacity not independently measured |
| Wazuh | 4.14.11 all-in-one | Operator record |
| Filebeat | 7.10.2 | Operator record |
| Installer | `wazuh-install.sh`, download reported (212 KiB) | Operator record; exact invocation not recovered |
| Installation completion | 4 December 2026, 23:54:29 displayed | M06 |
| Dashboard | `https://10.10.30.10` from management host | M07; browser did not demonstrate trusted TLS |
| Services | manager, indexer, dashboard active | Operator record |
| Filebeat output | Successful, TLS 1.2 | Operator record |
| Indexer | Green; single node, 23/23 active shards | Operator record; not HA |

The initial Ubuntu version was replaced before Wazuh deployment. Do not reinstall the running system simply to repeat this sequence. The screenshots do not prove the reason for the OS replacement; the final platform is the reproducible target. The root URL `https://packages.wazuh.com` returned HTTP 403 both before and after the OS replacement, so that status alone is not evidence that the first OS was incompatible or that package installation failed.

### Commands observed in evidence

On SOC01, as `labadmin`:

```bash
hostnamectl
ip -br addr
ip route
resolvectl status
resolvectl query packages.wazuh.com
curl -I --connect-timeout 5 https://packages.wazuh.com
```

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

Run the authenticated indexer health check through the dashboard or a trusted administrative session; do not save credentials in a command, shell history, screenshot or repository. A current health result cannot retroactively replace the original observation. Confirm certificate trust, disk pressure and memory use under simultaneous agent activity. The M08 capture establishes host memory pressure at one point, not the memory footprint of Wazuh alone.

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
| DMZ-06 | Pass / IPv4 / TCP | 10.10.20.10 | 10.10.30.10 | WAZUH_AGENT_PORTS | Before DMZ-04 (reported) |

Source ports unrestricted. M12 directly shows the USERS rule order: USERS-01 DNS, USERS-02 NTP, USERS-03 block firewall, USERS-06, USERS-07, USERS-04 block private, USERS-05 outbound web. The new rules do not change DNS/NTP or the explicit management restrictions. Capture the DMZ rule and alias contents in the live firewall before treating the entire delta as screenshot-verified. Log settings for each new rule were not recovered. State table entries can survive a rule change; verify fresh connections.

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

The operator's 6 December `ufw status numbered` output confirms UFW active and exactly the six allow entries above (1514:1515/tcp for each endpoint). The 6 December `ufw status verbose` export confirms default deny incoming, allow outgoing, disabled routed policy, logging on (low), and new profiles skipped. Port 1514 is the communication channel; 1515 is the enrollment channel. Do not open indexer/API or management ports broadly for enrollment. Same-segment connections from the host bypass the routed firewall. Check IPv6 policy separately.

### Agent inventory and grouping

| Host | ID | Groups recovered | Observed state |
|---|---|---|---|
| WS01 | 001 | windows-common, windows-workstations | Active after enrollment; later powered off |
| DC01 | 002 | windows-common, windows-domain-controllers | Active; common policy synchronized |
| WEB01 | 003 (recovered record) | default, linux-common, linux-web-servers | Reported active, groups synchronized |

Windows `windows-common` contained two agents. Default-group membership for the Windows machines and precise assignment order are not asserted; verify actual group memberships. The agent packages and manager version should be recorded separately; exact endpoint installer command lines and package versions were not recovered.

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

The reported expected/observed matrix is 1514/1515 reachable, 443/55000 unreachable. An unreachable port is not by itself proof of a firewall decision; correlate a fresh denial with FW01 logs if auditing the policy.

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

### DC01 deployed Sysmon baseline — 6 December export

- Service `Sysmon` running; driver `SysmonDrv`; binary `C:\WINDOWS\system32\sysmon.exe`.
- Active configuration path `C:\SOC-Lab\Sysmon\sysmon-baseline.xml`; schema 4.91; SHA-256 hashing; CRL checking enabled.
- Active configuration hash displayed by Sysmon: `17271818818E907A8EC880B245D798102977D770A9422E6E878DB172791CC0C8`. This is the displayed configuration hash, not an independently verified hash of the repository copy. The XML was transcribed from the operator's Get-Content output; file encoding and line endings are not established.
- [Complete exported XML](../../assets/evidence/phase-2-monitoring/sysmon-baseline.xml). The installed binary version remains unverified. WS01's active configuration display matches the listed DC01 filters, but the displayed configuration hashes differ.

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

### DC01 original local events

The four historical RecordIds were recovered via Get-WinEvent. See [selected original fields](../../assets/evidence/phase-2-monitoring/dc01-sysmon-events.md).

| ID / RecordId | UTC time on 5 December 2026 | Observed |
|---|---|---|
| 1 / 2297 | 20:18:37.938 | cmd.exe with harmless echo marker; PowerShell parent; SHA256 present |
| 3 / 2304 | 20:18:38.070 | PowerShell TCP connection 10.10.10.10:55751 to 10.10.10.1:53 |
| 11 / 2318 | 20:18:48.314 | PowerShell creates SOC-SYSMON-E2E-DC01.txt in Temp |
| 22 / 2323 | 20:18:51.793 | PowerShell queries packages.wazuh.com, status 0 |

All four local event types are confirmed. The network event and DNS query are different observations, not proof that the TCP connection was the same DNS lookup. The file event matches the Temp filter; the network event satisfies both the internal destination prefix and PowerShell image filter. Central Wazuh receipt of these exact records is corroborated by the separate manager archive export below.

### WS01 active configuration and original local events

The 6 December `sysmon.exe -c` export shows service Sysmon running, driver SysmonDrv, the same configuration path, schema 4.91, SHA256, network and DNS enabled, image loading disabled and CRL checking enabled. The displayed filters and group relations match the DC01 output. The WS01 displayed configuration hash is `59229A76137BBF91CD206D8AF9C4EE5F5C022EE0EE1CEA09F430FF46ED9BE665`, different from DC01. The cause of the difference has not been established; the original WS01 XML and file encoding/line endings were not exported. No binary or byte-level parity is claimed and no reconfiguration was performed.

| ID / RecordId | UTC time on 5 December 2026 | Observed |
|---|---|---|
| 1 / 895 | 20:18:59.966 | cmd.exe with harmless echo marker; PowerShell parent; SHA256 present |
| 3 / 901 | 20:19:00.117 | PowerShell TCP connection 10.10.10.100:56829 to 10.10.10.1:53 |
| 11 / 914 | 20:19:10.431 | PowerShell creates SOC-SYSMON-E2E-WS01.txt in Temp |
| 22 / 918 | 20:19:10.417 | PowerShell queries packages.wazuh.com, status 0 |

See [selected original WS01 fields](../../assets/evidence/phase-2-monitoring/ws01-sysmon-events.md). The file and DNS timestamps are retained as emitted, without inferring an exact causal order. The three PowerShell events share the parent ProcessGuid from Event 1. Across both hosts, 8/8 expected local event records and their matching manager archive records are confirmed. The local events do not prove the TCP/53 connection carried the displayed DNS query.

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

All eight records identify the expected source agent, Sysmon Operational channel and `windows_eventchannel` decoder. Observed timestamp differences range from 0.309 to 2.920 seconds (mean 1.453 seconds, n=8), after converting the manager timestamps to UTC. These are sample event-to-archive timestamp differences, subject to clock offsets and processing semantics, not an SLA, benchmark of network latency or detection/alert latency. No claim is made that every generated event is retained or that each record generated an alert.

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

WEB01 is Ubuntu Server 26.04.1 LTS, amd64, `10.10.20.10/24`, interface `ens33` (M14). The Wazuh agent uses groups `default`, `linux-common`, `linux-web-servers`. The recovered common sources include Journald, Wazuh active-response logs, `dpkg.log`, and outputs of `netstat` and `last`. Their exact localfile schedules, command syntax and filters were not recovered; collection of an active-response log file is not proof of an implemented response playbook.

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

The loaded output expands the permission-based rules into syscall lists and displays `auid!=-1` for `auid!=unset`. The two execution rules cover `execve` and `execveat` with effective UID 0 and a set login UID. The 12 file/directory rules are restricted to b64 and `perm=wa`; they do not audit reads or cover all possible persistence paths or 32-bit file operations. No `success=1` filter appears. The persistent export contains no `-e 2` directive; current runtime enable/immutable status requires `auditctl -s`. The first file clears existing rules when applied and sets an 8192-event backlog limit, backlog wait value 60000 and failure mode 1 (kernel logging); do not apply it blindly to a running host.

| Category | Observed monitored paths |
|---|---|
| Identity | `/etc/passwd`, `/etc/shadow`, `/etc/group`, `/etc/gshadow` |
| Privilege configuration | `/etc/sudoers`, `/etc/sudoers.d/` |
| SSH and service configuration | `/etc/ssh/`, `/etc/systemd/system/` |
| Audit configuration | `/etc/audit/` |
| Scheduled tasks | `/etc/crontab`, `/etc/cron.d`, `/var/spool/cron` |

The monitored paths are configuration metadata, not permission to read or publish sensitive file contents. Do not export `/etc/shadow` or any credential material. An Auditd service status and zero backlog do not independently establish a Wazuh audit alert. Preserve that distinction in the validation register.

### FIM recovered configuration

| Item | Value |
|---|---|
| Frequency | 43200 seconds (12 hours) |
| Scan on start | yes |
| `/var/www/corp-web` | realtime=yes, check_all=yes, report_changes=yes |
| `/etc/nginx` | realtime=yes, check_all=yes, report_changes=no |

**Historical local/merged settings reconstruction — not the exported group XML:**

```xml
<agent_config>
  <syscheck>
    <frequency>43200</frequency>
    <scan_on_start>yes</scan_on_start>
    <directories realtime="yes" check_all="yes" report_changes="yes">/var/www/corp-web</directories>
    <directories realtime="yes" check_all="yes" report_changes="no">/etc/nginx</directories>
  </syscheck>
</agent_config>
```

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

The 43200-second scan frequency and scan-on-start are historical settings, not present in the exported group file. The local HTTP tests demonstrate server logging, not network IDS inspection. Exact HTTP URLs, response bodies and status fields are not present in the selected alert export; FIM marker paths are now confirmed.

### Original alert recovery and validation

The current alerts file on 6 December did not contain the five selected FIM/Nginx rule IDs for agent 003. The daily archive `/var/ossec/logs/alerts/2026/Dec/ossec-alerts-05.json.gz` contained nine matching records. This was an alert-retention boundary, not a reason to reconfigure the agent. The [JSON evidence](../../assets/evidence/phase-2-monitoring/web01-fim-nginx.json) preserves the selected original fields (not full raw events).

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

Initial listener block proposed in the implementation conversation (historical, not final; do not enable it alongside Rsyslog on the same socket):

```xml
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>udp</protocol>
  <allowed-ips>10.10.30.1/32</allowed-ips>
  <local_ip>10.10.30.10</local_ip>
</remote>
```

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

Raw before/after samples remain pending. Do not modify the vendor decoder to reproduce this design.

### Rule chain recovered from the installed ruleset discussion

| Rule | Recovered semantics |
|---|---|
| 87700 | Base grouping for pfSense events |
| 87701 | Firewall block, level 5, `no_log` reported |
| 87702 | Repeated block alert; level 10; frequency 18; timeframe 45 seconds; ignore 240 seconds |

The 6 December export from `/var/ossec/ruleset/rules/0540-pfsense_rules.xml` confirms native vendor rules: 87700 matches decoder `pf` and program `filterlog`; 87701 depends on 87700, matches action `block`, and uses `no_log`; 87702 depends on prior 87701 matches via `if_matched_sid` and `same_source_ip`, with level 10, frequency 18, timeframe 45 and ignore 240. The vendor assigns MITRE ATT&CK T1110; this is not proof of brute-force activity in the controlled denial test. The recursive grep found these IDs only in the vendor file, not in the local rules directory. The local rule and decoder files exist but their content has not yet been inspected. No custom pfSense correlation rule is claimed. `no_log` can suppress standalone alert output; it does not mean the source file contains no firewall logs. A level 10 rule is a SIEM severity assignment, not measured attack impact.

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

The original selected alert fields were exported from `/var/ossec/logs/alerts/alerts.json` on 6 December with `jq`; see [the JSON evidence](../../assets/evidence/phase-2-monitoring/pfsense-87702.json). The timestamp is `2026-12-06T00:24:59.260+0100`; agent `000` (`soc01`), decoder `pf`, source port `39088`, `firedtimes: 1`, `length: 0`, and location `/var/log/pfsense/filter.log` are present. The exported fields do not include an interface, original raw event or preceding 18 records; em3 is retained from the historical test record. This corroborates the alert rather than establishing a new live test. Do not construct a fictitious `filterlog` sample or claim that 18 events were 18 distinct connections. TCP SYN retransmissions may raise the counter. This is a controlled denial test, not an attack simulation or a coverage assessment.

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

<a name="ref-retention"></a>
## 6. Log retention and rotation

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

This keeps seven rotations (not necessarily seven days), allows size-triggered rotation when Logrotate is invoked, delays compression of the newest rotated file and signals Rsyslog to reopen logs. The 20M threshold is not a continuous hard cap. A successful rename/recreate alone does not demonstrate that Rsyslog reopens its file or that Wazuh resumes reading. The next verification should compare a controlled log event before and after a normal rotation; avoid forcing a second rotation just to obtain a screenshot.

| Storage class | State at checkpoint |
|---|---|
| Auditd local logs | 8 MiB/file, 5 files reported; rotation action needs confirmation |
| pfSense normalized logs | Rotation reported; daily, maxsize 20M, seven rotations and delayed compression confirmed by export |
| Wazuh JSON archives | Temporarily enabled for validation, then disabled (`logall_json=no`) |
| Wazuh alerts/indexer | Retention and storage lifecycle not yet validated |
| Suricata EVE | Local file configured as target; log management and disk use pending validation |

**Verification recipe (SOC01):**

```bash
systemctl status logrotate.timer --no-pager
sudo ls -l /var/log/pfsense/
sudo grep -R -n '/var/log/pfsense' /etc/logrotate.conf /etc/logrotate.d
sudo logrotate --debug /etc/logrotate.conf
```

Debug mode previews the configuration without rotating logs. Capture only the applicable stanza, not the entire machine's logs or backup files. Verify Wazuh's index lifecycle separately rather than treating OS rotation as index retention.

<a name="ref-suricata"></a>
## 7. Suricata sensor — configuration and pending validation

### Platform and deployment evidence

| Item | Value | Evidence |
|---|---|---|
| FW01 | pfSense CE 2.9.2-RELEASE, amd64, BIOS | M17 |
| Package version | 7.0.10 | M16 |
| Engine version | 8.0.7 RELEASE | M16 dependency and operator output |
| NIC | DMZ em3 (10.10.20.1/24) | M31, Phase 1 architecture |
| Blocking | Disabled | M31 |
| Status | Running | M31 |
| Offloads | TSO and LRO disable checked; hardware checksum disable unchecked in M15 | Intermediate capture; final offload state unknown |

Offload settings can affect packet visibility and checksum validation; verify the final NIC configuration and capture statistics if packets are missed. No performance benchmark is claimed.

### Global and interface configuration

The following is the **agreed target** after the configuration walkthrough. M18, M22, M24–M26 are intermediate editor captures. They do not prove all final changes were saved. The running instance and disabled blocking are directly established by M31.

| Section | Agreed target |
|---|---|
| Rule source | ET Open; ETPro/Snort/other sources off initially |
| Update | 12 hours; live rule swap intended; deprecated categories hidden; GeoLite2 off |
| Global housekeeping | Keep settings and clear blocked hosts on uninstall; system log enabled for engine messages; blocked-host removal 1 hour (no effect in IDS) |
| Interface logging | Stats collection on; separate HTTP/TLS logs, File-Store, PCAP, verbose logging and interface alerts-to-syslog off |
| EVE output | FILE; XFF off; Ethernet MAC on; alerts on |
| Alert detail | Payload NO; packet dump off; additional HTTP data and application metadata on; final action and tagged packet logging off |
| EVE drops | Off in passive IDS |
| EVE anomalies | On; decode, stream and app-layer events intended; packet header off |
| EVE traffic | DNS, HTTP, HTTP2, QUICv1 |
| EVE information | Flows, performance stats, SSH and TLS handshakes, tracked files |
| Extended info | HTTP and TLS on; DHCP and SMTP off; no extra header/field selection intended |
| Tracked files | Magic on; SHA256 if available; file extraction remains disabled |
| Engine | AutoFP, Hash scheduler, 1024 pending packets, Medium profile, automatic pattern matching/context, recursion limit 3000 |
| Capture | Delayed detection off; promiscuous mode on; PCAP snaplen 1518 |
| Flow/Stream, App Parsers | Defaults retained by decision; verify generated configuration |
| Variables | Default server/port variables; HTTP_PORTS 80, SSH_PORTS 22; no custom variable entries (M29/M30) |
| IP reputation | Not configured |

Disabling a particular EVE log type does not disable protocol inspection or associated signatures. TLS metadata is not decrypted application data. The local EVE file is preferred over forwarding truncated messages via the interface's legacy system-log export.

### Address groups

Target `HOME_NET_DMZ`: one explicit subnet `10.10.20.0/24`, all auto-generated lists unchecked. Assign it to Home Net on DMZ; keep External Net default. M26 shows the editor **before** the custom subnet was entered, so the final generated YAML must be checked.

```yaml
# Intended effective variables, not an exported suricata.yaml.
vars:
  address-groups:
    HOME_NET: "[10.10.20.0/24]"
    EXTERNAL_NET: "!$HOME_NET"
```

A list object is used for the HOME_NET variable, not as a bypass/pass policy. This permits direction-based signatures to classify other networks as external to the DMZ while not changing firewall access. Intra-DMZ traffic that does not traverse the firewall remains outside the sensor's guaranteed capture scope.

### Agreed ruleset selection

Resolve Flowbits enabled so dependent rules can be loaded. Native categories (11): `app-layer-events`, `decoder-events`, `dns-events`, `files`, `http-events`, `http2-events`, `quic-events`, `ssh-events`, `stream-events`, `tls-events`, `websocket-events` (`.rules`). M27 shows six default-enabled native app-layer signatures, not the full enabled policy.

ET Open categories (30 agreed; prefix `emerging-`, suffix `.rules`):

| Focus | Categories |
|---|---|
| Web and exploitation | exploit, exploit_kit, sql, web_client, web_server, web_specific_apps |
| Reconnaissance and DoS | scan, dos |
| Malware and post-exploitation | attack_response, coinminer, malware, shellcode, worm |
| C2 and remote access | botcc.portgrouped, botcc, dns, dyn_dns, remote_access, threatview_CS_c2, tor |
| Threat intelligence and emerging threats | compromised, current_events, drop, dshield, phishing |
| Hunting/context | hunting, info, ja3, ta_abused_services, user_agents |

The final list and count of active signatures are pending export; the count above is of category selections, not loaded rules. Dependency resolution may enable additional signatures and some signatures are disabled by their maintainers. `info` and `hunting` can be noisy. Tune only after measuring baseline activity. Mapping these categories to a tactic is not evidence that the tactic is detected.

### Custom signature

Editor path: Services → Suricata → Interfaces → DMZ Rules → `custom.rules`.

```suricata
alert http $EXTERNAL_NET any -> $HOME_NET any (msg:"SOC LAB - HTTP Detection Test"; flow:established,to_server; http.uri; content:"/soc-test"; sid:1000001; rev:1;)
```

The signature uses the normalized HTTP URI of an established request to a server. It is a substring marker, not a vulnerability detector, and has no automatic blocking behavior. The screenshot M28 truncates the text; the full signature is recovered from the working conversation. Verify SID uniqueness and actual rule loading. A 404 response is compatible with a request-based match if the request crosses the sensor and is parsed as HTTP.

### Pending validation (not performed)

1. On FW01, inspect the generated Suricata instance configuration and rules, confirm the intended address groups, local EVE path and active SID. In a shell, `suricata -V` reports the binary version; locate the instance-specific YAML using process arguments or package paths rather than guessing its path. `suricata -T -c <actual-config-path>` is a proposed syntax/config check, not an observed test result; do not run a second capture instance.
2. The documented Phase 1 USERS-04 rule denies WS01 → WEB01 TCP 80, and the Phase 2 Wazuh exceptions do not change this. For a positive test, authorize only a controlled source-to-WEB01 TCP 80 path for the duration of the test; place it before the private-destination block and log it. Do not open the entire subnet or change the default policy. Confirm Nginx listens on the intended interface.
3. From the authorized source, request `http://10.10.20.10/soc-test` and a benign URI not containing the marker. Verify SID 1000001 for the positive case and no SID 1000001 for the negative case. Check the actual EVE record and source/destination fields as well as the GUI alert. This demonstrates sensor detection, not an attack.
4. Remove the temporary exception and any test-specific existing states, confirm the original deny policy, and preserve the positive/negative evidence. No temporary rule is claimed to have been created as of this checkpoint.
5. Choose a reliable transport for EVE JSON without truncation. Validate one complete JSON line arriving at SOC01, then Wazuh decoding/alerting and retention. Keep this as pending until tested.

<a name="ref-tests"></a>
## 8. Validation register

Stable IDs below are assigned during documentation to identify historical observations and pending tests; they were not necessarily used during execution. **Observed** means direct screenshot or original terminal/JSON evidence (identified per row); **Reported** means a recovered operator observation with no corresponding primary image in this package; **Pending** means no result is claimed. A screenshot can support only the scope described.

| ID | Test | Expected | Result | Evidence |
|---|---|---|---|---|
| MON-001 | SOC01 addressing and DNS | Static IP, FW01 route/resolver | Observed | M04 |
| MON-002 | Repository reachability | DNS resolves, HTTPS response | Observed (403 at root) | M05 |
| MON-003 | Time sync | FW01 selected, comparable timestamps | Reported (+1.061 ms sample) | Operator record |
| MON-004 | Wazuh install/dashboard | Installer completes; dashboard opens | Observed | M06, M07 |
| MON-005 | Wazuh service and index health | Active services, Filebeat output, green indexer | Reported | 23/23 shards; TLS 1.2 |
| MON-006 | USERS firewall exceptions | Specific hosts allowed before private block | Observed | M12 |
| MON-007 | Endpoint TCP 1514 and 1515 | Reachable from authorized agents | Reported | WS01, DC01, WEB01 |
| MON-008 | Endpoint TCP 443 and 55000 | Unreachable from endpoint networks | Reported | Selected endpoint tests |
| MON-009 | Agent enrollment | Three agents connected | Reported | IDs 001–003; point-in-time state |
| MON-010 | Windows alert ingestion | WS01 and DC01 alerts in SIEM | Observed | M13 |
| MON-011 | Native Windows archive events | 4688, 4103, 4104, 1000/1001 received | Reported | Both hosts; archives reset to no |
| MON-012 | Sysmon event collection | 1, 3, 11, 22 generated and received | Observed end to end (8/8 selected records) | Eight local and matching manager archive records |
| MON-013 | Auditd running and central ingestion | Active rules; lost/backlog checked; audit alerts | Observed (service, rules and alert inventory); historical 0/0 reported | 6 December terminal exports; 107 command and 237 permission-check alerts |
| MON-014 | FIM file creation | Rule 554 | Observed | Two marker paths; archived JSON |
| MON-015 | FIM file modification | Rule 550 | Observed | Two marker paths; archived JSON |
| MON-016 | FIM file deletion | Rule 553 | Observed | Two marker paths; archived JSON |
| MON-017 | Local HTTP 200 | Benign success recorded | Reported | WEB01 |
| MON-018 | Local HTTP 403 | Access/error records; expected alert | Alert ingestion observed; status reported | 31101/31301 archived JSON omits HTTP status |
| MON-019 | Local HTTP 404 | Access record; expected alert | Alert ingestion observed; status reported | 31101 archived JSON omits HTTP status |
| MON-020 | Firewall Syslog direct decoding | Parse received message | Reported failed | RFC3164 and RFC5424 attempts |
| MON-021 | Normalized firewall ingestion | Native decoder processes normalized event | Observed | Exact configuration and 87702 JSON; raw sample missing |
| MON-022 | Repeated WEB01 → SOC01:443 deny | Rule 87702 alert | Observed | [Original alert fields](../../assets/evidence/phase-2-monitoring/pfsense-87702.json); level 10, tracker 1795623733 |
| MON-023 | Logrotate | Rotated file, correct permissions | Reported | filter.log.1, 0640 syslog:adm |
| MON-024 | Suricata startup | DMZ running, no blocking | Observed | M31 |
| MON-025 | Suricata marker + benign control | Positive/negative SID behavior | Pending | No alert evidence |
| MON-026 | EVE output + SIEM transport | Complete JSON, live alert ingestion | Pending | No event evidence |
| MON-027 | Post-rotation ingestion / retention | Continued ingestion and verified policies | Pending | Stanza exported; live continuity and index retention pending |
| MON-028 | Comprehensive telemetry regression | All required sources, positive/negative tests | Pending | Scope to define before Phase 2 exit |

Do not sum mixed observations into an unqualified pass percentage; these rows include repeated stages, an initial failed design, and outstanding work.

<a name="ref-closure"></a>
## 9. Configuration and evidence closure

The 100-image source archive includes 31 December captures. No primary December screenshot showing the exact Sysmon XML, Auditd/FIM test alerts, Rsyslog template, rule 87702 alert or Logrotate output was present. Recovered operator reports are retained as such unless independently supported by original terminal or JSON exports. The rule 87702 alert, Wazuh localfile block, UFW defaults, six FIM alerts, three Nginx alerts, central audit alert inventory and eight matching Sysmon archive records are now confirmed by the operator's 6 December exports; no screenshot has been fabricated. The existing November evidence remains untouched. See the [evidence index](../../assets/screenshots/phase-2-monitoring/README.md).

| Priority | Needed export | Where / scope |
|---|---|---|
| Medium | Sanitized raw and normalized firewall message pair | SOC01/FW01; Rsyslog, localfile, native rules and alert JSON already exported |
| High | Actual group memberships and effective agent settings | SOC01 and agents; six central group files already exported; omit authentication secrets |
| Medium | WS01 original XML and installed versions | Both active filter displays and eight matched local/manager records recovered; configuration hashes differ |
| Medium | HTTP status fields, selected raw audit event and effective local/merged agent settings | WEB01 and Wazuh; FIM/Nginx alert fields and audit alert counts recovered; do not copy sensitive file contents |
| High | Final generated Suricata address groups, enabled categories, EVE and actual loaded custom rule | FW01; export only relevant sanitized portions |
| Medium | DMZ-06 and port alias | FW01; UFW numbered rules and defaults confirmed |
| Medium | Postrotate ingestion and Wazuh index lifecycle | SOC01; Logrotate stanza confirmed; preserve original and current test dates |
| Medium | Resource and package/service snapshots | SOC01/agents; distinguish installed versions from targets |
| Medium | Recovery and remaining Phase 1 checks | All hosts; no raw backups in public repository |

When a configuration export is recovered later, retain the original date of the reported test and label the export with the collection date. Do not silently substitute new evidence for historical observations. The live lab is the source of truth for exact deployed settings. No changes to the lab were executed as part of this documentation checkpoint. Additional 6 December terminal exports confirm the six shared group files, Rsyslog and Logrotate stanzas, native pfSense rule chain, UFW numbered rules and agent inventory; they do not constitute fresh end-to-end alert tests. The original rule 87702 alert fields, Wazuh localfile and UFW defaults have also been exported and are documented above.

[← Monitoring walkthrough](../03-security-monitoring.md) · [Roadmap](../../ROADMAP.md)
