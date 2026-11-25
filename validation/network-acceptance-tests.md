# Network Acceptance Test Report

[Project overview](../README.md) · [Network architecture](../architecture/network-topology.md) · [IP addressing](../architecture/ip-addressing.md) · [Firewall policy](../architecture/firewall-policy.md) · [WEB01 configuration](../infrastructure/web01/configuration.md) · [Evidence index](../assets/screenshots/phase-1-network/README.md)

**Baseline:** Phase 1 — 25 November 2026  
**Scope:** WEB01 network acceptance and supporting FW01 observations  
**Disposition:** 9/9 tests passed as reported; full infrastructure acceptance pending.

## 1. Objectives and test environment

Verify that WEB01 uses the intended network configuration, can access required infrastructure services, and is prevented from initiating selected unauthorized connections. Confirm that FW01 logs those blocked attempts so the results can be attributed to firewall enforcement rather than client timeouts alone.

| Component | Configuration |
|---|---|
| FW01 | pfSense CE; DMZ interface 10.10.20.1/24; SOC interface 10.10.30.1/24 |
| WEB01 | Ubuntu Server 26.04.1 LTS; ens33; 10.10.20.10/24; VMnet3 |
| Management host | VMnet4; 10.10.30.254/24 |
| DNS and NTP | FW01 DMZ address (10.10.20.1) |
| Upstream | FW01 outbound NAT followed by VMware NAT |
| Policy | 16 enabled custom IPv4 interface rules across SOC, USERS and DMZ |

Tests were performed within the authorized lab. The report reconstructs the original test session from operator confirmations, the existing configuration records and retained screenshots. It is not a new execution. Commands below are reproduction commands; where a command is visible in a screenshot it is reproduced as recorded.

## 2. Acceptance criteria and results

A positive test passes when the required configuration or service is observed. A negative test passes when the connection fails as intended and a corresponding firewall block is recorded. A blocked connection is an expected security outcome, not a failed test. NET-009 separately checks the logging requirement; it reuses evidence from the negative tests rather than counting independent traffic samples.

| ID | Test | Expected result | Observed result | Status | Evidence |
|---|---|---|---|---|---|
| NET-001 | Static IPv4 address | ens33 has 10.10.20.10/24 | Correct address confirmed by operator; firewall logs corroborate source IP, not prefix length | PASS | Operator confirmation; E04 |
| NET-002 | Default route | via 10.10.20.1 | Correct gateway confirmed by operator | PASS | Operator confirmation |
| NET-003 | Internal DNS resolution | FW01 resolver returns records for ubuntu.com | Resolver 10.10.20.1, A/AAAA records returned in 24.8 ms | PASS | E01 |
| NET-004 | Outbound HTTPS | HTTP response over HTTPS to ubuntu.com | Success confirmed by operator after correcting hostname typo | PASS | Operator confirmation; E01 shows prior typo, not successful HTTPS |
| NET-005 | Internal NTP | Selected local source, synchronized clock, normal leap status | 10.10.20.1 selected; reach 377; synchronized; normal leap status | PASS | E02, E03, E05 |
| NET-006 | Unauthorized firewall administration | WEB01 cannot reach 10.10.20.1 TCP 443 | curl timeout; DMZ-03 block | PASS | E03, E04 |
| NET-007 | DMZ-to-SOC traffic | WEB01 cannot reach 10.10.30.254 TCP 80 | curl timeout; DMZ-04 block | PASS | E03, E04 |
| NET-008 | Direct external UDP DNS | WEB01 cannot query 1.1.1.1 UDP 53 | dig timeout; IPv4 default-deny block | PASS | E03, E04 |
| NET-009 | Firewall logging | Logs identify the three denied test flows | Matching action, interface, rule, source, destination and protocol | PASS | E04 |

**Summary:** 9 executed / 9 passed / 0 failed / 0 blocked test cases. This is a pass rate for the defined cases, not a measure of overall security coverage. Six test cases have direct screenshot evidence of their primary result (NET-003 and NET-005 through NET-009); three rely on operator confirmation. The screenshots for NET-006 through NET-009 overlap intentionally.

## 3. Reproduction procedure

Run the following from the WEB01 VMware console with FW01 operational. Do not add a direct NAT adapter or temporarily weaken firewall policy. Record the test time and applicable timezone. Use the existing policy and record any deviations instead of changing rules to obtain a pass.

### NET-001 and NET-002 — Addressing and routing

```bash
ip -br addr show ens33
ip route show default
```

Expected: `10.10.20.10/24` on ens33 and a default route via `10.10.20.1` on ens33. Capture the actual output for future evidence completeness; these dedicated screenshots are not retained from the original session.

### NET-003 and NET-004 — DNS and HTTPS

```bash
resolvectl status
resolvectl query ubuntu.com
curl -4 -I --connect-timeout 5 https://ubuntu.com
```

Expected: DNS server `10.10.20.1`, successful DNS resolution and an HTTP response over TLS. DNS results and HTTP status may vary. The DNS screenshot contains an earlier failed query by curl to `ubuntun.com` (typo); it does not demonstrate HTTPS success. The corrected HTTPS test was confirmed by the operator.

[Evidence E01 — DNS resolution](../assets/screenshots/phase-1-network/E01-web01-dns-resolution.png)

### NET-005 — Time synchronization

```bash
chronyc -n sources -v
chronyc tracking
timedatectl
```

Expected: `^* 10.10.20.1`, a nonzero reach register, normal leap status and a synchronized system clock. Allow sufficient polling after a restart; `377` is the observed stable reach value, not an immediate startup requirement.

| Metric | Initial observation | Final observation |
|---|---|---|
| Reach (octal) | 17 | 377 |
| Source stratum | 3 | 2 |
| WEB01 stratum | 4 | 3 |
| Skew | 1,000,000.000 ppm | 0.613 ppm |
| Root dispersion | 54.727066040 s | 0.006488553 s |
| Last offset | -0.000022338 s | +0.000017545 s |
| Leap status | Normal | Normal |

The initial `timedatectl` output also showed `System clock synchronized: yes` and `NTP service: active`. The final reach register indicates the last eight polls were successful. Root dispersion is an uncertainty estimate, not measured clock offset; these observations do not guarantee long-term precision.

[Evidence E02 — Initial synchronization](../assets/screenshots/phase-1-network/E02-web01-ntp-initial.png) · [Evidence E03 — Selected source](../assets/screenshots/phase-1-network/E03-web01-negative-tests-and-ntp-source.png) · [Evidence E05 — Final tracking](../assets/screenshots/phase-1-network/E05-web01-ntp-final-tracking.png)

### NET-006 to NET-008 — Negative security tests

```bash
curl -kI --connect-timeout 5 https://10.10.20.1
curl -I --connect-timeout 5 http://10.10.30.254
dig @1.1.1.1 ubuntu.com +time=3 +tries=1
```

Both curl attempts returned error 28 after approximately 5003 ms. The dig query timed out and reported that no servers could be reached. The `-k` option is used only in the controlled negative management-connectivity test to avoid certificate trust masking the result; it is not recommended for normal HTTPS validation.

![WEB01 negative tests and selected NTP source](../assets/screenshots/phase-1-network/E03-web01-negative-tests-and-ntp-source.png)

### NET-009 — Firewall log attribution

In pfSense, navigate to **Status → System Logs → Firewall**. Filter by source `10.10.20.10` and correlate the test destination, destination port, protocol and time window. The recorded events are summarized below. Times are transcribed as displayed by FW01 on 25 November; the firewall display timezone was not independently established in this capture. Do not assume these are UTC or directly align them with WEB01 timestamps without checking offsets.

| Displayed time | Interface | Source | Destination | Protocol | Rule / action |
|---|---|---|---|---|---|
| 17:43:00–17:43:04 | DMZ | 10.10.20.10:58376 | 10.10.20.1:443 | TCP SYN | DMZ-03 (1795623692) / Block |
| 17:44:32–17:44:36 | DMZ | 10.10.20.10:51896 | 10.10.30.254:80 | TCP SYN | DMZ-04 (1795623733) / Block |
| 17:45:22 | DMZ | 10.10.20.10:46663 | 1.1.1.1:53 | UDP | Default deny IPv4 (1000000103) / Block |
| 17:50:04 | SOC | 10.10.30.254 (multiple source ports) | 10.10.30.1:443 | TCP SYN | SOC-01 (1795615473) / Pass |

![FW01 matching firewall events](../assets/screenshots/phase-1-network/E04-fw01-firewall-events.png)

The two repeated TCP SYN sequences share their respective connection tuples and are consistent with retransmissions. They should not be treated as ten independent security incidents. The SOC-01 pass entries corroborate permitted management traffic from the designated host; this is supporting evidence, not an additional WEB01 acceptance test. Earlier outbound TCP 4460 denies are consistent with Chrony NTS key establishment, but process attribution was not established.

## 4. Evidence quality and limitations

The [evidence index](../assets/screenshots/phase-1-network/README.md) identifies the five original screenshots, renamed without changing their pixels, and lists their SHA-256 checksums. This is a historical engineering record, not a forensic acquisition. The source files show internal lab addresses and a local username; review them again before public release.

- NET-001, NET-002 and NET-004 lack dedicated positive-result screenshots. Retain their reported PASS results and collect fresh evidence when the baseline is rerun. Do not fabricate terminal output.
- NET-007 demonstrates one blocked DMZ-to-SOC TCP flow, not all inter-zone combinations or ports. No firewall can enforce direct Layer 2 traffic within a single segment in this design.
- NET-008 demonstrates one direct external UDP DNS query being blocked. TCP DNS, DNS-over-HTTPS and IPv6 require separate checks.
- DNS, NTP and web pass rules do not all have per-rule logging enabled; this report does not demonstrate complete traffic visibility or SIEM ingestion.
- RED, WAN, Floating rules, port forwarding, full USERS/SOC/RED connectivity, IPv6 and snapshot restoration remain pending verification.

## 5. Acceptance decision and follow-up

The defined WEB01 IPv4 baseline is accepted for continuing lab deployment, with the evidence limitations above. No claim is made that the entire infrastructure is hardened or ready for adversary simulation. Retain the existing FW01 and WEB01 snapshots; obtain independent backups before major changes. Do not use snapshot rollback as a substitute for configuration change records.

Next, deploy WS01 on VMnet2, validate its address, routing, DNS, HTTPS, time synchronization and selected negative flows, and record those results separately. Repeat impacted tests when Active Directory, Wazuh, network telemetry or simulation permissions change. Expand the test inventory rather than silently overwriting this historical baseline.
