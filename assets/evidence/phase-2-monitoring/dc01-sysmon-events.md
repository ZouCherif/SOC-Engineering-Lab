# DC01 — Sysmon local event evidence

Selected original fields from the operator's 6 December Get-WinEvent export of `Microsoft-Windows-Sysmon/Operational`. Events occurred on 5 December 2026. UTC timestamps below are the original `UtcTime` values; the export displays local time separately. This is a transcribed selection, not raw EVTX or proof of manager ingestion. Unnecessary logon/session fields and external DNS result addresses are omitted.

## Event 1 — ProcessCreate (RecordId 2297)

~~~text
TimeCreated : 05/12/2026 21:18:37
UtcTime: 2026-12-05 20:18:37.938
ProcessGuid: {ba3b6add-719d-6b14-2706-000000000c00}
ProcessId: 1596
Image: C:\Windows\System32\cmd.exe
CommandLine: "C:\WINDOWS\system32\cmd.exe" /c "echo SOC-SYSMON-E2E-DC01"
IntegrityLevel: High
Hashes: SHA256=64AFC6DB3AAD1289533662E2D79E27DD55C7DCDB8CD918B08E145AD82AD5ACB4
ParentProcessGuid: {ba3b6add-6958-6b14-eb04-000000000c00}
ParentProcessId: 3600
ParentImage: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
~~~

## Event 3 — NetworkConnect (RecordId 2304)

~~~text
TimeCreated : 05/12/2026 21:18:39
RuleName: Network monitoring
UtcTime: 2026-12-05 20:18:38.070
ProcessGuid: {ba3b6add-6958-6b14-eb04-000000000c00}
ProcessId: 3600
Image: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
Protocol: tcp
Initiated: true
SourceIp: 10.10.10.10
SourcePort: 55751
DestinationIp: 10.10.10.1
DestinationPort: 53
DestinationPortName: domain
~~~

## Event 11 — FileCreate (RecordId 2318)

~~~text
TimeCreated : 05/12/2026 21:18:48
RuleName: File monitoring
UtcTime: 2026-12-05 20:18:48.314
ProcessGuid: {ba3b6add-6958-6b14-eb04-000000000c00}
ProcessId: 3600
Image: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
TargetFilename: C:\Users\Administrator\AppData\Local\Temp\SOC-SYSMON-E2E-DC01.txt
~~~

## Event 22 — DnsQuery (RecordId 2323)

~~~text
TimeCreated : 05/12/2026 21:18:53
UtcTime: 2026-12-05 20:18:51.793
ProcessGuid: {ba3b6add-6958-6b14-eb04-000000000c00}
ProcessId: 3600
QueryName: packages.wazuh.com
QueryStatus: 0
Image: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
~~~

The three PowerShell events share the parent process GUID from Event 1. This demonstrates a local correlation pivot, not a malicious sequence or a measured detection latency.
