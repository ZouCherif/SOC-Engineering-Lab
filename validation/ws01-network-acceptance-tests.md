# WS01 — Network acceptance tests

[Project overview](../README.md) · [WS01 configuration](../infrastructure/ws01/README.md) · [Firewall policy](../architecture/firewall-policy.md) · [Evidence index](../assets/screenshots/phase-1-ws01/README.md) · [WEB01 baseline](network-acceptance-tests.md)

**Date:** 26 November 2026 · **Result:** 10/10 passed · **Scope:** standalone WS01, selected IPv4 flows.

WS01 (10.10.10.100/24, VMnet2/USERS) uses FW01 (10.10.10.1) for routing, DNS and NTP. Results were recorded from the original console and firewall captures, not a new execution.

## Results

| ID | Expected | Observed | Result | Evidence |
|---|---|---|---|---|
| WS-NET-001 | Static IPv4 10.10.10.100/24 | Manual, /24 | PASS | WS-E01 |
| WS-NET-002 | Default gateway 10.10.10.1 | Active default route via .1 | PASS | WS-E01 |
| WS-NET-003 | DNS via FW01 | A and AAAA answers for ubuntu.com | PASS | WS-E02 |
| WS-NET-004 | Outbound HTTPS | HTTP/1.1 200 OK from www.microsoft.com | PASS | WS-E02 |
| WS-NET-005 | NTP sync via FW01 | Source .1, stratum 3, leap 0, error 0 | PASS | WS-E03 |
| WS-NET-006 | Deny firewall HTTPS | Timeout + USERS-03 | PASS | WS-E04, WS-E05 |
| WS-NET-007 | Deny DMZ TCP 80 | Timeout + USERS-04 | PASS | WS-E04, WS-E05 |
| WS-NET-008 | Deny SOC TCP 80 | Timeout + USERS-04 | PASS | WS-E04, WS-E05 |
| WS-NET-009 | Deny external UDP DNS | Timeout + default deny IPv4 | PASS | WS-E04, WS-E05 |
| WS-NET-010 | Log all four denied flows | Matching source, destination, protocol, action and rule | PASS | WS-E05 |

All ten primary results were observed in screenshots. WS-NET-010 reuses negative-test evidence; it is a logging requirement, not a separate attack or independent traffic sample.

## Reproduce the tests

Run in WS01 PowerShell with FW01 operational. Use an elevated session for administrative queries. Do not change firewall rules to obtain a pass.

```powershell
# WS-NET-001 and 002
Get-NetIPAddress -InterfaceAlias "Ethernet0" -AddressFamily IPv4 | Select-Object IPAddress,PrefixLength,PrefixOrigin
Get-NetRoute -DestinationPrefix "0.0.0.0/0"

# WS-NET-003 and 004
nslookup ubuntu.com
curl.exe -I --connect-timeout 5 https://www.microsoft.com

# WS-NET-005
w32tm /query /status /verbose
w32tm /stripchart /computer:10.10.10.1 /dataonly /samples:5

# WS-NET-006 through 009
curl.exe -kI --connect-timeout 5 https://10.10.10.1
curl.exe -I --connect-timeout 5 http://10.10.20.10
curl.exe -I --connect-timeout 5 http://10.10.30.254
nslookup -timeout=3 -retry=1 ubuntu.com 1.1.1.1
```

The `-k` flag is limited to the controlled negative management test. A timeout alone is not proof of firewall enforcement.

## Firewall correlation — WS-NET-010

In FW01, open **Status > System Logs > Firewall**. Filter by source 10.10.10.100; match destination, protocol, port and test window.

| Displayed time | Source port | Destination | Protocol | Rule / action |
|---|---|---|---|---|
| 11:22:25–28 | 61171 | 10.10.10.1:443 | TCP SYN | USERS-03 (1795620893), Block |
| 11:22:36–39 | 61172 | 10.10.20.10:80 | TCP SYN | USERS-04 (1795620933), Block |
| 11:22:49–53 | 61173 | 10.10.30.254:80 | TCP SYN | USERS-04 (1795620933), Block |
| 11:22:57–11:23:09 | 50829–50833 | 1.1.1.1:53 | UDP | Default deny IPv4 (1000000103), Block |

All four rows refer to WS01 (10.10.10.100), interface USERS. The three TCP sequences contain retransmissions with identical connection tuples, not nine independent connections. Five UDP requests with distinct source ports were logged. At 11:23:29, SOC-01 also logged permitted management traffic from 10.10.30.254 to 10.10.30.1:443 (supporting evidence, not an extra test). Times are as displayed by FW01; its display timezone was not independently verified.

## NTP quality — WS-NET-005

| Metric | Observation |
|---|---|
| Selected source | 10.10.10.1,0x8 |
| Last successful sync | 26 November, 11:14:27 (WS01 local time) |
| Stratum / leap indicator | 3 / 0 |
| Last sync error | 0 |
| Root delay / dispersion | 17.43 ms / 8.147 s |
| Poll interval | 1024 s |
| Final stripchart | Five replies, offset approximately -344 ms |

Initial stripchart offsets were approximately -363 to -375 ms. The first resync failed; a later resync succeeded without changing firewall rules. The last successful sync time remained unchanged in the final check. Initial sync passes; sustained convergence and accuracy require further sampling. Root dispersion is an uncertainty estimate, not the measured clock offset.

## Scope and acceptance

The tested USERS flows meet their acceptance criteria. This does not establish complete segmentation, IPv6 filtering, TCP DNS or DNS-over-HTTPS blocking, or detection coverage. Repeat impacted tests after domain join and changes to DNS, NTP, policy or telemetry. Retain this dated report as the pre-domain baseline.
