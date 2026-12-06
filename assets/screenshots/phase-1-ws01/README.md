# WS01 — Evidence index

[Acceptance report](../../../docs/reference/network.md#ref-workstation-tests) · [WS01 configuration](../../../docs/reference/network.md#ref-workstation)

Eight original screenshots from 26 November 2026, copied without pixel changes. Review them before public release; internal addresses and background traffic are visible.

| ID | Screenshot | Source filename | Evidence |
|---|---|---|---|
| WS-E01 | [WS-E01-addressing-routing.png](WS-E01-addressing-routing.png) | `image(20261126-102143).png` | Static address and default route |
| WS-E02 | [WS-E02-dns-https.png](WS-E02-dns-https.png) | `image(20261126-102156).png` | DNS and HTTPS 200 response |
| WS-E03 | [WS-E03-ntp-status.png](WS-E03-ntp-status.png) | `image(20261126-102205).png` | W32Time status and stripchart samples |
| WS-E04 | [WS-E04-negative-tests.png](WS-E04-negative-tests.png) | `image(20261126-102322).png` | Three TCP timeouts and external DNS timeout |
| WS-E05 | [WS-E05-firewall-events.png](WS-E05-firewall-events.png) | `image(20261126-102421).png` | Matching USERS block events and SOC management passes |
| WS-E06 | [WS-E06-defender-tpm.png](WS-E06-defender-tpm.png) | `image(20261126-101754).png` | Defender and TPM state |
| WS-E07 | [WS-E07-firewall-profiles.png](WS-E07-firewall-profiles.png) | `image(20261126-100418).png` | Effective firewall profile defaults |
| WS-E08 | [WS-E08-uac.png](WS-E08-uac.png) | `image(20261126-101803).png` | UAC registry policy |

Secure Boot returned True and snapshot creation was confirmed by the operator. No screenshot or restore test is claimed for those checks.
