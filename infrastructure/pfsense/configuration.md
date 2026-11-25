# FW01 — pfSense Configuration

[Project overview](../../README.md) · [Deployment](installation.md) · [IP addressing](../../architecture/ip-addressing.md) · [Firewall policy](../../architecture/firewall-policy.md)

**Baseline:** Phase 1 — 25 November 2026  
**Status:** IPv4 interfaces, outbound NAT and baseline filtering configured; selected DMZ and management flows validated.

## 1. Configuration objectives

Provide predictable routing and shared network services while enforcing explicit permissions between the lab zones. Preserve management access during changes, restrict unnecessary exposure and collect useful firewall evidence for future SIEM ingestion.

This document records the implemented interface and policy baseline and the intended service settings used during configuration. Where exact GUI values have not been captured, they are identified as rebuild targets rather than verified runtime values. The [firewall policy](../../architecture/firewall-policy.md) is the authoritative rule inventory.

## 2. Initial system settings

Run **System > Setup Wizard** (or configure the corresponding settings manually). Use the following agreed settings for a rebuild.

| Setting | Target value |
|---|---|
| Hostname | `fw01` |
| Domain | `corp.example.test` |
| System DNS servers | `1.1.1.1`, `9.9.9.9` |
| DNS server override from WAN DHCP | Disabled |
| Time zone | `Europe/Paris` |
| Initial upstream NTP pool | `2.pfsense.pool.ntp.org` |
| WAN type | DHCP |
| WAN block RFC1918 private networks | Disabled |
| WAN block bogon networks | Enabled |
| LAN IPv4 | `10.10.30.1/24` |
| Management protocol | HTTPS, TCP 443 |
| Administrative password | Strong, unique; never recorded here |

WAN is deliberately connected to VMware's private NAT network. Disable the automatic WAN RFC1918 block to accommodate that upstream design; this is not a general inbound pass rule. WAN remains subject to the firewall policy. Keep SSH disabled unless a specific management requirement justifies enabling it.

The DNS server entries in System > General Setup are not the DNS Resolver's upstream servers when Unbound runs in recursive mode. Record exact system settings, including NTP pools and SSH status, from the GUI before treating all target values as verified.

## 3. Interface assignments and IPv4 configuration

Open **Interfaces > Assignments**. Preserve WAN and the internal LAN assignment; add OPT1, OPT2 and OPT3 for the other virtual NICs. Rename descriptions to SOC, USERS, DMZ and RED.

| Description | Internal ID | NIC | VMware network | IPv4 address | Upstream gateway |
|---|---|---|---|---|---|
| WAN | wan | em0 | VMnet8 | DHCP; observed 192.168.51.128/24 | DHCP; observed 192.168.51.2 |
| SOC | lan | em1 | VMnet4 | 10.10.30.1/24 | None |
| USERS | opt1 | em2 | VMnet2 | 10.10.10.1/24 | None |
| DMZ | opt2 | em3 | VMnet3 | 10.10.20.1/24 | None |
| RED | opt3 | em4 | VMnet5 | 10.10.40.1/24 | None |

For each internal interface:

- Enable the interface and select **Static IPv4** with prefix length 24.
- Use **None** for IPv6 configuration in the IPv4-first baseline.
- Set no IPv4 upstream gateway: FW01 is the gateway for the attached subnet.
- Leave MAC overrides, MTU and MSS at defaults unless a documented requirement exists.
- Do not enable the private-network or bogon block options on internal interfaces.
- Save and apply changes. Verify **Status > Interfaces**.

All five interfaces were observed up, using the specified IPv4 addresses and MTU 1500, with no reported interface errors. IPv6 link-local addresses (`fe80::/10`) remained visible. Their presence does not prove IPv6 Internet access or isolation; review IPv6 forwarding and filtering separately.

VMware DHCP is disabled on the four internal segments. The baseline uses static endpoint addressing, not an internal DHCP pool. Verify that no pfSense DHCPv4 scope remains enabled inadvertently before adding endpoints.

### Troubleshooting: disabling IPv6 on the original LAN

When saving the new SOC description and changing IPv6 Configuration Type to None, pfSense rejected the change because the DHCPv6 server and Router Advertisements were still active on that interface. Both services depended on an IPv6 configuration that the new settings would remove.

Resolution:

1. Open **Services > DHCPv6 Server**, select the original LAN/SOC tab, disable the DHCPv6 service and save.
2. Open **Services > Router Advertisement**, select the same interface, choose Disabled for Router Mode and save. The exact menu placement may vary with release.
3. Return to the interface settings, set IPv6 Configuration Type to None and apply the change.

The interface configuration was subsequently saved and all five interfaces were reported active. This resolved a service dependency rather than a problem with the SOC naming convention.

## 4. Outbound NAT and routing

Under **Firewall > NAT > Outbound**, retain **Automatic outbound NAT rule generation**. The observed automatic rules cover the four internal IPv4 networks through WAN; a generated IPsec-related UDP 500 rule preserves source ports, alongside general outbound translation.

Outbound traffic follows this path:

`Endpoint -> FW01 ingress interface -> firewall policy -> WAN outbound NAT -> VMware NAT -> Internet`

FW01 translates a permitted internal source to its WAN address; VMware supplies the second NAT layer. Translation does not grant permission: RED remains subject to default deny unless explicitly authorized. No direct NAT adapter is attached to WEB01.

Do not add inbound port forwards for the baseline. Audit WAN, RED, Floating rules, port forwards and the host's VMware NAT settings before deploying simulation services; that final audit has not yet been evidenced.

## 5. DNS Resolver

In **Services > DNS Resolver > General Settings**, the rebuild target is:

| Setting | Value |
|---|---|
| Enable DNS Resolver (Unbound) | Enabled |
| Listen port | 53 |
| Network interfaces | All |
| Outgoing network interfaces | All |
| DNS Query Forwarding | Disabled (recursive mode) |

With this configuration, Unbound resolves client queries using the DNS hierarchy rather than relying on the forwarding server list. Interface pass rules restrict clients to DNS on their own gateway (TCP/UDP 53). Review resolver access controls and listener scope if the topology changes; the WAN-facing listener must not be publicly reachable.

Validated behavior: WEB01 used `10.10.20.1` as its DNS server and successfully resolved external names. Direct UDP DNS to `1.1.1.1:53` timed out and was logged as blocked. This is not proof of blocking DNS-over-HTTPS or all other DNS transports.

## 6. NTP service

The baseline uses pfSense as an internal time source to support later correlation of distributed security events. In **Services > NTP**, verify upstream sources, listener configuration and daemon status. The intended upstream pool entries are `0.pfsense.pool.ntp.org`, `1.pfsense.pool.ntp.org` and `2.pfsense.pool.ntp.org`; use the actual configured entries when auditing the firewall. Leaving the interface selector empty uses the default all-interface behavior, subject to access policy and firewall rules. Do not expose an unrestricted NTP service to WAN.

Local NTP is permitted on UDP 123 from SOC, USERS and DMZ to their own firewall addresses. RED is not authorized in the initial design.

Verification:

- **Status > Services:** confirm that `ntpd` is running.
- **Status > NTP:** verify a selected upstream peer and synchronization health.
- From the Windows management host, test without changing its system clock:

```powershell
w32tm /stripchart /computer:10.10.30.1 /dataonly /samples:5
```

- From WEB01, verify the configured Chrony source:

```bash
chronyc -n sources -v
chronyc tracking
```

The operator confirmed the pfSense NTP checks. WEB01 later reported selected source `10.10.20.1`, reach `377` (octal, eight successful recent polls), normal leap status and root dispersion of approximately 6.49 ms. These are point-in-time observations, not continuous time-quality guarantees. Future Active Directory members will follow the domain time hierarchy.

## 7. Management hardening and firewall rules

The `SOC_ADMIN` alias identifies the physical host management adapter (`10.10.30.254`). Under **Firewall > Rules > SOC**, the explicit rule `SOC-01 Allow firewall administration` permits only that source to the SOC interface on TCP 443, with logging.

Apply the complete rule set from [Firewall Policy & Security Controls](../../architecture/firewall-policy.md): six SOC rules, five USERS rules and five DMZ rules. The document also defines aliases, exact rule order, logging and the intended WAN/RED default-deny policy. Do not maintain a second independent copy of the rule inventory here.

Disable the broad factory LAN IPv4/IPv6 pass rules once the replacements are active. Under **System > Advanced > Admin Access**, disable the webConfigurator anti-lockout rule only after verifying the explicit HTTPS management rule. Test a fresh HTTPS session from the trusted management host. The firewall log subsequently showed SOC-01 passing management traffic.

The IP restriction is not a substitute for authentication. Keep management credentials protected, plan trusted TLS certificates and verify that unnecessary administrative services remain disabled. Direct same-segment traffic between the management host and future SOC01 does not traverse FW01.

If management access is lost, use the VMware console. Console option 2 can restore the LAN address and anti-lockout protection; configuration history or a known-good backup may also be used. Reapply the restrictive management policy after recovery. Inspect existing states when testing rule changes, as existing sessions can survive a ruleset update.

## 8. Validation and evidence

| Check | Result / evidence |
|---|---|
| Interface status and assignments | 5/5 up; expected IPv4 configuration observed |
| Automatic outbound NAT | Screenshot reviewed; four lab subnets covered |
| WEB01 routing and Internet HTTPS | Confirmed by operator |
| DNS through pfSense | WEB01 resolver output observed |
| NTP through pfSense | Windows check reported working; WEB01 Chrony output observed |
| SOC management HTTPS | SOC-01 pass log observed after anti-lockout removal |
| DMZ access to firewall HTTPS | Blocked; DMZ-03 log matched client timeout |
| DMZ access to SOC management host | Blocked; DMZ-04 log matched client timeout |
| External UDP DNS from DMZ | Blocked; default-deny log matched dig timeout |
| Rule logging | Matching events recorded for the tested blocked flows |

Use **Diagnostics > Ping** and **Diagnostics > DNS Lookup** to troubleshoot firewall-originated connectivity. These tests alone do not validate client transit traffic. Use endpoint tests and **Status > System Logs > Firewall** together to attribute routed traffic outcomes to the actual firewall policy. ICMP from endpoints is not explicitly permitted in the baseline, so ping failure alone is not evidence of broken Internet access.

Full USERS, RED, SOC01, WAN and IPv6 validation remains pending. No detection engine, centralized log collector or automated response is claimed operational.

## 9. Backup and recovery

Before major changes, export the configuration from **Diagnostics > Backup & Restore**, selecting the complete configuration and encrypting it where appropriate. Store the export outside the repository, with restricted access and a separately protected encryption password. A raw XML file may include secrets and must not be published.

The operator reported creating the VMware snapshot `FW01-01-Network-Firewall-Baseline`. Its restore behavior has not been tested. Independent XML backup creation remains to be confirmed; a snapshot is not a substitute for it. Record backup dates, verify recovery procedures and update the configuration record with each meaningful change.

## 10. References

- Netgate — [Setup Wizard](https://docs.netgate.com/pfsense/en/latest/config/setup-wizard.html)
- Netgate — [Interface configuration](https://docs.netgate.com/pfsense/en/latest/config/interface-configuration.html)
- Netgate — [Outbound NAT](https://docs.netgate.com/pfsense/en/latest/nat/outbound.html)
- Netgate — [DNS Resolver configuration](https://docs.netgate.com/pfsense/en/latest/services/dns/resolver-config.html)
- Netgate — [NTP server configuration](https://docs.netgate.com/pfsense/en/latest/services/ntpd/server.html)
- Netgate — [Console menu](https://docs.netgate.com/pfsense/en/latest/config/console-menu.html)
- Netgate — [Configuration backups](https://docs.netgate.com/pfsense/en/latest/backup/configuration.html)
- Netgate — [Restoring from backups](https://docs.netgate.com/pfsense/en/latest/backup/restore.html)
