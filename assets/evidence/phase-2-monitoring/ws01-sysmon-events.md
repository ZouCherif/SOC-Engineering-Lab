# WS01 — Sysmon local event evidence

Selected original fields from the operator's 6 December Get-WinEvent export of Microsoft-Windows-Sysmon/Operational. Events occurred on 5 December 2026. UTC timestamps below are the original UtcTime values; the export displays local time separately. This is a transcribed selection, not raw EVTX or proof of manager ingestion. Unnecessary logon/session fields and external DNS result addresses are omitted.

## Active configuration

Sysmon is running. Driver: SysmonDrv. Configuration file: C:\SOC-Lab\Sysmon\sysmon-baseline.xml. Schema: 4.91. Displayed configuration hash: SHA256=59229A76137BBF91CD206D8AF9C4EE5F5C022EE0EE1CEA09F430FF46ED9BE665. The listed active filters match DC01; its displayed hash differs. Original WS01 XML and the cause of the difference are not established.

## Event 1 — ProcessCreate (RecordId 895)

~~~text
TimeCreated : 12/5/2026 9:18:59 PM
UtcTime: 2026-12-05 20:18:59.966
ProcessGuid: {0ef02020-71b3-6b14-c908-000000000b00}
ProcessId: 4424
Image: C:\Windows\System32\cmd.exe
CommandLine: "C:\WINDOWS\system32\cmd.exe" /c "echo SOC-SYSMON-E2E-WS01"
IntegrityLevel: High
Hashes: SHA256=CCD79A7568EA9240CCD6FE124807B9D3E4DBC3A4CF92954299AC3029F4A91D02
ParentProcessGuid: {0ef02020-5b6d-6b14-7105-000000000b00}
ParentProcessId: 8280
ParentImage: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
~~~

## Event 3 — NetworkConnect (RecordId 901)

~~~text
TimeCreated : 12/5/2026 9:19:01 PM
RuleName: Network monitoring
UtcTime: 2026-12-05 20:19:00.117
ProcessGuid: {0ef02020-5b6d-6b14-7105-000000000b00}
ProcessId: 8280
Image: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
Protocol: tcp
Initiated: true
SourceIp: 10.10.10.100
SourcePort: 56829
DestinationIp: 10.10.10.1
DestinationPort: 53
DestinationPortName: domain
~~~

## Event 11 — FileCreate (RecordId 914)

~~~text
TimeCreated : 12/5/2026 9:19:10 PM
RuleName: File monitoring
UtcTime: 2026-12-05 20:19:10.431
ProcessGuid: {0ef02020-5b6d-6b14-7105-000000000b00}
ProcessId: 8280
Image: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
TargetFilename: C:\Users\adm.a.miller\AppData\Local\Temp\SOC-SYSMON-E2E-WS01.txt
~~~

## Event 22 — DnsQuery (RecordId 918)

~~~text
TimeCreated : 12/5/2026 9:19:11 PM
UtcTime: 2026-12-05 20:19:10.417
ProcessGuid: {0ef02020-5b6d-6b14-7105-000000000b00}
ProcessId: 8280
QueryName: packages.wazuh.com
QueryStatus: 0
Image: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
~~~

The three PowerShell events share the parent process GUID from Event 1. This demonstrates a local correlation pivot, not a malicious sequence or a measured detection latency.
