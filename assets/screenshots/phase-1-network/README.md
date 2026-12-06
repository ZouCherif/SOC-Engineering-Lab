# Phase 1 — Network Test Evidence

Original operator screenshots from 25 November 2026, copied without pixel modifications and renamed for stable references. Review again before making the repository public. No credentials were visible in the selected captures; lab usernames and network addresses remain visible.

| ID | Screenshot | Original filename | Description |
|---|---|---|---|
| E01 | [E01-web01-dns-resolution.png](E01-web01-dns-resolution.png) | `image(20261125-173122).png` | Resolver configuration and successful DNS query; does not establish HTTPS success. |
| E02 | [E02-web01-ntp-initial.png](E02-web01-ntp-initial.png) | `image(20261125-174105).png` | Initial Chrony measurements and timedatectl synchronized status. |
| E03 | [E03-web01-negative-tests-and-ntp-source.png](E03-web01-negative-tests-and-ntp-source.png) | `image(20261125-175157).png` | Three negative connection tests and final selected NTP source with reach 377. |
| E04 | [E04-fw01-firewall-events.png](E04-fw01-firewall-events.png) | `image(20261125-175147).png` | Matching deny events, SOC-01 management pass events, and earlier TCP 4460 blocks. |
| E05 | [E05-web01-ntp-final-tracking.png](E05-web01-ntp-final-tracking.png) | `image(20261125-175459).png` | Final Chrony tracking values and normal leap status. |

The IPv4 address, default route and successful HTTPS response were confirmed by the operator during the original tests; dedicated screenshots of these positive checks are not included. See the [acceptance report](../../../docs/reference/network.md#ref-web-tests) for limitations and reproduction steps.
