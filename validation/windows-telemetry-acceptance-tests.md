# Windows Security Telemetry Acceptance Report

[Overview](../README.md) · [Policy implementation](../infrastructure/windows/group-policy.md) · [AD acceptance](ad-acceptance-tests.md)

**Execution:** 29 November 2026, local lab time (Europe/Paris configuration).  
**Scope:** native Security and Windows PowerShell Operational channels on WS01 and DC01, before SIEM collection.  
**Evidence:** selected values transcribed from operator-provided command outputs. Original raw EVTX exports and screenshot files for this milestone are not committed here. No fabricated screenshots or independent test execution are claimed.

## Summary

| Scenario | Event IDs | Host | Result |
|---|---|---|---|
| TEL-01 Process creation and command line | 4688 | WS01, DC01 | PASS |
| TEL-02 PowerShell module logging | 4103 | WS01, DC01 | PASS |
| TEL-03 PowerShell script block logging | 4104 | WS01, DC01 | PASS |
| TEL-04 Successful logon | 4624 | WS01 | PASS |
| TEL-05 Failed logon | 4625 | WS01 | PASS |
| TEL-06 Kerberos TGT | 4768 | DC01 | PASS |
| TEL-07 Kerberos service tickets | 4769 | DC01 | PASS |
| TEL-08 Kerberos pre-auth failure | 4771 | DC01 | PASS |
| TEL-09 Lockout and admin unlock | 4740, 4767 | DC01 | PASS |
| TEL-10 Global security group lifecycle | 4727, 4728, 4729, 4730 | DC01 | PASS |
| TEL-11 AD description write and restoration | 5136 | DC01 | PASS |

11/11 scenarios; 15 distinct event IDs. These are event-generation tests, not detection rules, attack simulations or proof of coverage across every event variant.

## TEL-01–03: process and PowerShell activity

| Host | Time | Event | Observed fields |
|---|---|---:|---|
| WS01 | 23:02:39 | 4688 | CORP\e.davis; cmd.exe PID 0x2440; parent powershell.exe PID 0x44c; Medium integrity S-1-16-8192; command line contains SOC-AUDIT-TEST-001 |
| WS01 | 23:06:56 | 4104 | Write-Output "SOC-PS-TEST-001"; script block 93eb103e-2763-41dc-87c3-6b48fdd3f0ea |
| WS01 | 23:06:57 | 4103 | CORP\e.davis; Write-Output and Out-Default; InputObject SOC-PS-TEST-001 |
| DC01 | 23:11:42 | 4688 | CORP\Administrator; powershell.exe PID 0x880, parent PID 0x1e94; High integrity S-1-16-12288; command line contains SOC-DC-TEST-001 |
| DC01 | 23:11:42 | 4104 | Write-Output 'SOC-DC-TEST-001'; script block 0a3eb9b8-89b0-49d2-9c1e-fa0596c71d0e |
| DC01 | 23:11:43 | 4103 | CORP\Administrator; Write-Output and Out-Default; InputObject SOC-DC-TEST-001 |

Reproduce using standard user PowerShell on WS01:

```powershell
cmd.exe /c "echo SOC-AUDIT-TEST-001"
Write-Output "SOC-PS-TEST-001"
```

On DC01, run `powershell.exe -NoProfile -Command "Write-Output 'SOC-DC-TEST-001'"`. Query 4688 in Security and 4103/4104 in Microsoft-Windows-PowerShell/Operational using a bounded start/end interval covering only the test. Search from a privileged session after the interval to avoid logging the search marker itself. Inspect actor, parent, command line, integrity and script content. TokenElevationTypeDefault (1) alone is not evidence of admin privileges.

## TEL-04–08: cross-host authentication correlation

One incorrect password, then a successful sign-in with e.davis and access to DC01 SYSVOL. Both event channels queried by named XML fields.

| Time | Host | Event | Record ID | Evidence |
|---|---|---:|---:|---|
| 23:13:48 | WS01 | 4625 | 12662 | e.davis, interactive type 2; 127.0.0.1; Status 0xc000006d / SubStatus 0xc000006a |
| 23:13:48 | DC01 | 4771 | 33685 | e.davis; ::ffff:10.10.10.100; 0x18 |
| 23:14:08 | WS01 | 4624 | 12666 | e.davis, type 11 (CachedInteractive), 127.0.0.1 |
| 23:14:08 | WS01 | 4624 | 12669 | e.davis, type 7 (Unlock) |
| 23:14:08 | DC01 | 4768 | 33689 | e.davis; krbtgt; 0x0; source WS01 |
| 23:14:08–23:14:20 | DC01 | 4769 | 33690, 33691, 33699, 33700, 33702 | e.davis@CORP.EXAMPLE.TEST; WS01$, DC01$, krbtgt; 0x0 |

The failed and successful operations align by account, time and DC-side source IP. IPv4-mapped IPv6 addresses should be normalized during ingestion. The 4624 type 11 record is not proof of offline operation; a successful TGT request is independently visible. Correlation is temporal/contextual, not a globally shared transaction identifier. An isolated incorrect password is benign in this test.

## TEL-09: lockout and administrative unlock

Controlled lab account s.wilson, non-privileged. Initial count 0. WS01 delayed subsequent attempts at count 6; the first run stopped there and did not generate 4740. In the repeated run, the counter reached 9 (unlocked), then 10 (LockedOut True). No policy was weakened. Event evidence:

| Time | Event | Record ID | Fields |
|---|---:|---:|---|
| 23:26:19 | 4740 | 33923 | Target s.wilson, caller WS01, actor DC01$ / SYSTEM |
| 23:26:59 | 4767 | 33927 | Target s.wilson, actor CORP\Administrator |

Final AD state: Enabled True, LockedOut False, badPwdCount 0. Administrative unlock verified, automatic 15-minute unlock not tested. No repeated guesses against any external system.

## TEL-10: security group lifecycle

Created a temporary unprivileged global security group GG-SOC-Audit-Test, added and removed s.wilson, then deleted the group. No production-like group rights were changed.

| Time | Event | Record ID | Operation |
|---|---:|---:|---|
| 23:28:40 | 4727 | 33934 | Create group |
| 23:28:40 | 4728 | 33936 | Add Sarah Wilson |
| 23:28:41 | 4729 | 33938 | Remove Sarah Wilson |
| 23:28:42 | 4730 | 33939 | Delete group |

All four identify CORP\Administrator, same group SID ending -1120, and the member SID ending -1111 in the membership events. Group removal confirmed by the deletion event. For reuse, use a unique temporary group and remove it only if created by the current test.

## TEL-11: directory attribute modification

A targeted SACL on GG-WS-Admins was read back successfully; explicit Everyone/WriteProperty/Success for member and description. The initial ADSI adapted-property attempt failed; PSBase corrected retrieval. Test replaced the description and restored it using try/finally. No membership change was required.

All records occurred at 23:32:27 on DC01, actor CORP\Administrator, object GUID 04e53557-2b65-4dc0-940c-3fcd543404bc, LDAP attribute description.

| Record ID | Operation | Value | Correlation ID |
|---:|---|---|---|
| 33982 | Value Deleted | Dedicated workstation administrators | 36050241-5a21-4e93-a7bc-4b91ae68dcc9 |
| 33983 | Value Added | SOC-AD-TEST-001 | same |
| 33984 | Value Deleted | SOC-AD-TEST-001 | 3ed5e7a7-5f23-4532-9826-ea7f75dea249 |
| 33985 | Value Added | Dedicated workstation administrators | same |

Final description equals original: True. This proves the description SACL path, not member-specific event generation or broad AD coverage.

## Collection readiness and future detection design

| Data source | Channel | Future use (not implemented) |
|---|---|---|
| Process and PowerShell | Security / PowerShell Operational | T1059.001 execution context, process lineage, script inspection |
| Authentication | Security on workstation and DC | T1110 repeated failures, account/source correlation |
| Group changes | Security on DC | Account manipulation context and privileged group membership changes |
| Directory writes | Security on DC | Attribute-specific monitoring; correlate paired changes |

These are candidate analytic use cases, not ATT&CK coverage claims. The benign markers are test fixtures, not malicious indicators. Central collection must preserve provider, channel, host, timestamp, record ID and named event data; record IDs are channel-local. Test ingestion and parsing, positive and benign cases, latency and false positives before claiming working detections.

At validation, Security logs held 12,615 WS01 and 24,970 DC01 records; PowerShell Operational held 525 and 519. These are counts at one point in time, not measured daily rates or retention periods. Circular logs can overwrite events. Sysmon, Linux telemetry, Wazuh, central retention and regression automation are pending.
