# Active Directory Acceptance Report

[Identity architecture](../architecture/active-directory.md) · [DC01](../infrastructure/dc01/README.md) · [WS01](../infrastructure/ws01/README.md) · [Policies](../infrastructure/windows/group-policy.md) · [Telemetry report](windows-telemetry-acceptance-tests.md)

**Date:** 29 November 2026. Evidence: operator-supplied PowerShell output and UI captures during lab build; selected observed values transcribed here. Not an independent rerun or full penetration test.

## Functional and security acceptance

| ID | Check | Observed result |
|---|---|---|
| AD-01 | Forest/domain, GC/FSMO | corp.example.test; CORP; Windows2025Forest/Domain; DC01 writable GC and all five FSMO |
| AD-02 | DNS A/SRV and forwarding | DC01 .10, LDAP 389, Kerberos 88, external resolution successful |
| AD-03 | Domain time | PDC source FW01; WS01 source DC01, stratum 4; pre-join offset ~210 ms |
| AD-04 | AD site/subnet | HQ-SITE; 10.10.10.0/24; site SRV resolves |
| AD-05 | OU layout | 12 custom OUs, protected |
| AD-06 | Accounts and groups | 9 enabled, PasswordNotRequired False; 7 security groups; AGDLP nesting |
| AD-07 | WS01 pre-join service access | DNS A/SRV, DC Locator and TCP 53/88/135/389/445/464 all True |
| AD-08 | Domain join | PartOfDomain True; secure channel True; DomainAuthenticated; correct Workstations OU |
| AD-09 | Kerberos and group token | e.davis TGT and service tickets using AES-256; GG-Finance and DL-Finance-RW in token |
| AD-10 | Delegated admin GPO | GG-WS-Admins added to real local Administrators; existing accounts retained |
| AD-11 | Least privilege | adm.a.miller elevated Administrator True; e.davis normal token False; Domain Admins only Administrator |
| AD-12 | Account policy | 14-character minimum; threshold 10; lockout/unlock observed |
| AD-13 | Policy processing | Four custom GPOs present in their intended computer scopes |
| AD-14 | Native security baseline | Both machines: Defender, firewall, SMB signing, RDP denied, UAC and secure desktop |
| AD-15 | Operational DC health | Connectivity, Advertising, SysVolCheck and NetLogons pass; SYSVOL DFSR state 4 |
| AD-16 | Historical DFSREvent diagnostic | **Pending** — historical warnings still in 24-hour window |

AD-01–15 passed within the stated scope. AD-16 is open. No inter-DC replication test is possible with a single DC.

## Investigation: GPP target SID

**Symptom:** gpupdate succeeded and gpresult listed GPO-WS-Local-Admins, but GG-WS-Admins was absent from the real local Administrators group. UAC requested an administrator credential for the intended dedicated admin.

**Evidence and diagnosis:**

1. GroupPolicy/Operational 4016 and 5016 showed Local Users and Groups extension processing completed (e.g. 22:07:26, 250 ms). No matching Application GPP errors were found.
2. SYSVOL Groups.xml contained action U, deleteAllUsers/Groups 0, member CORP\GG-WS-Admins with its SID, but target groupSid empty and groupName "Administrators (built-in)".
3. WS01 Get-LocalGroup showed a separate non-built-in group named literally Administrators (built-in), machine SID ending -1002, alongside the true Administrators alias S-1-5-32-544. This confirms mis-targeting rather than an extension execution failure.
4. An attempted SYSVOL read from a local-account session failed; this alone does not establish a machine-account access issue. The local group creation and corrected policy application show that the extension processed the setting.

**Correction:** selected the real built-in group from the GPP drop-down; reread Groups.xml and confirmed groupSid S-1-5-32-544. Refreshed policy. The expected four members appeared: CORP\Domain Admins, CORP\GG-WS-Admins, WS01\Administrator, WS01\labadmin. Removed only the unintended -1002 group by its exact SID. Elevated adm.a.miller returned True; e.davis returned False. No manual addition to the real Administrators group was used.

**Lesson:** policy presence and extension success do not establish effective configuration. Validate SID-based targets and actual membership.

## DFSR health investigation

| Time (local) | Event | Observation |
|---|---:|---|
| 17:03:17 | 1202 | Could not contact domain controller for configuration; error 1355 |
| 19:24:29 | 6016 | Could not update msDFSR-LocalSettings; error 1355 |
| Final check | — | No newer warning/error in the queried 24-hour window |

DC01 later reported DFSR replicated folder SYSVOL Share state 4 (Normal). DFSR, DNS, Netlogon and NTDS were Running/Automatic. SYSVOL and NETLOGON shares present. DCDiag Connectivity, Advertising, SysVolCheck and NetLogons passed; dcdiag /q still failed DFSREvent only. Earlier SystemLog failure no longer appeared. The historical initialization issue is plausible, but exact cause not established.

Repeat `dcdiag /q` after 30 November 19:24:29 local time if no new errors occur. Do not clear logs or reset DFSR to hide a historical check. Replication between DCs and restoration remain untested.

## Remaining scope

No broad business-resource ACL, post-domain network regression, automated lockout expiry, all-domain ACL audit or complete hardening compliance assessment is claimed. Final coordinated DC01/WS01 snapshot creation and supported AD backup remain unconfirmed. See [recovery inventory](../infrastructure/vmware/virtual-networks.md).
