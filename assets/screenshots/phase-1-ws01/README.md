# WS01 — Evidence index

[Acceptance report](../../../docs/reference/network.md#ref-workstation-tests) · [WS01 configuration](../../../docs/reference/network.md#ref-workstation)

Eight original screenshots from 26 November 2026, copied without pixel changes. The SHA-256 checksums identify the included files. Review them before public release; internal addresses and background traffic are visible.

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

## SHA-256

```text
32d5f4f89cdd4f1ad8ca6a38ff7482c0910ba6efefc104c4bb45c7fcf6e83a6d  WS-E01-addressing-routing.png
11165d16e1e457c322222fbc49f4265d9818afe1191e1f943f62380d8049a59f  WS-E02-dns-https.png
06ab6f4049382bae843bf9757682322e790eeebfb3cc2c1f656c8602f1b29850  WS-E03-ntp-status.png
44c8592f0fd0cad7365bacfbb36eceeb24f937d272866ec10f8f7dc20c140351  WS-E04-negative-tests.png
fb142b7f6fd06a9640e10e1574b99cd1be2a883e2234378c15e59c26a086d883  WS-E05-firewall-events.png
a17cc5a36ad72051815e0a309ed80e8bbbc6050cb5b8721c28eeeb95d42e2736  WS-E06-defender-tpm.png
7d78c00adc892edc4d135d45dc3997f97aace304a1abfe80edc69186c16d79e2  WS-E07-firewall-profiles.png
dec8eb0335a0ffa0eeff172e164aa52b588fdb300aa57388e3b294cf16eefca7  WS-E08-uac.png
```

Secure Boot returned True and snapshot creation was confirmed by the operator. No screenshot or restore test is claimed for those checks.
