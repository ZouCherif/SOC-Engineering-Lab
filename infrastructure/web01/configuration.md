# WEB01 — Network and Time Synchronization Configuration

[Project overview](../../README.md) · [Server deployment](installation.md) · [IP addressing](../../architecture/ip-addressing.md) · [Firewall policy](../../architecture/firewall-policy.md)

**Baseline:** Phase 1 — 25 November 2026  
**Status:** Static network connectivity, local time synchronization and selected DMZ security controls validated.

## 1. Configuration objectives

Use FW01 as the only routed path from WEB01, allow essential maintenance traffic and establish an accurate time source for future log correlation. Do not introduce security agents or application services until the network baseline is validated.

## 2. Network settings

| Parameter | Value |
|---|---|
| Interface | ens33 |
| IPv4 address | 10.10.20.10/24 |
| Default route | via 10.10.20.1 |
| DNS resolver | 10.10.20.1 |
| DNS search suffix | corp.example.test |
| DHCP | Disabled (static configuration) |
| Virtual segment | VMnet3 (DMZ) |

The network was configured in the Ubuntu installer. The exact generated Netplan YAML has not been collected. For a rebuild, the following is an equivalent example, not a copy of the deployed file:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    ens33:
      dhcp4: false
      dhcp6: false
      addresses:
        - 10.10.20.10/24
      routes:
        - to: default
          via: 10.10.20.1
      nameservers:
        addresses: [10.10.20.1]
        search: [corp.example.test]
```

Inspect `sudo netplan get` before making changes. If rebuilding manually, adapt the existing configuration instead of creating conflicting definitions; use `sudo netplan try` from the VMware console before applying persistent changes. Disabling DHCPv6 alone does not disable IPv6 or router advertisements.

## 3. DNS and outbound connectivity

The local resolver is FW01. DNS and web access use the DMZ-01 and DMZ-05 rules, respectively; prior deny rules prevent access to firewall services and private networks outside the permitted exceptions. No additional network adapter is required.

```bash
ip -br addr
ip route
resolvectl status
resolvectl query ubuntu.com
curl -4 -I --connect-timeout 5 https://ubuntu.com
```

The operator confirmed the correct IPv4 address, gateway and HTTPS access. DNS output showed the expected resolver and search suffix. An HTTP response demonstrates application-level connectivity; ICMP is not authorized by the baseline and a failed ping is not necessarily a connectivity failure.

## 4. Internal NTP with Chrony

Accurate timestamps are important for future incident timelines and correlation across firewall, endpoint and application logs. WEB01 uses Chrony and FW01's DMZ interface (`10.10.20.1`) as its NTP reference. DMZ-02 permits UDP 123 to that address.

### Configuration procedure

Check the service and existing sources:

```bash
systemctl status chrony --no-pager
sudo ls -l /etc/chrony/sources.d/
```

If Chrony is absent, install it using `sudo apt install chrony`. The baseline procedure disabled the vendor source snippet by renaming it, preserving its contents locally:

```bash
sudo mv /etc/chrony/sources.d/ubuntu-ntp-pools.sources \
  /etc/chrony/sources.d/ubuntu-ntp-pools.sources.bak
```

Only run the rename if that file exists. A `.bak` file is not loaded as a `.sources` snippet. Inspect other active sources and include directives; do not blindly overwrite unrelated configuration.

Create `/etc/chrony/sources.d/lab.sources` with:

```conf
server 10.10.20.1 iburst
```

`iburst` accelerates initial measurement collection. Restart the service and configure the local timezone:

```bash
sudo timedatectl set-timezone Europe/Paris
sudo systemctl enable --now chrony
sudo systemctl restart chrony
```

The local NTP exchange is ordinary NTP, not authenticated NTS. The baseline relies on the isolated network and firewall access policy; authenticated time sources can be evaluated in later hardening.

### Verification

```bash
chronyc -n sources -v
chronyc tracking
timedatectl
```

| Indicator | Observed result |
|---|---|
| Selected source | `^* 10.10.20.1` |
| Reach register | 377 (octal; last eight polls successful) |
| Clock synchronized | yes |
| NTP service | active |
| Leap status | Normal |
| Final skew | 0.613 ppm |
| Final root dispersion | approximately 6.49 ms |

These measurements represent one observed baseline, not a guaranteed long-term accuracy or performance bound. Root dispersion is an estimate of accumulated uncertainty, not a direct measurement of the current clock offset. Local time is displayed in Europe/Paris; future incident records should use UTC or include explicit offsets.

## 5. Troubleshooting records

### TR-WEB-01 — Incorrect hostname in connectivity test

**Symptom:** curl could not resolve `ubuntun.com`, while the resolver successfully resolved `ubuntu.com`.

**Cause:** a typo in the target hostname, rather than a demonstrated firewall or DNS resolver failure.

**Resolution:** use `curl -4 -I https://ubuntu.com`. The operator subsequently confirmed HTTPS connectivity. No firewall change was required.

### TR-WEB-02 — systemd-timesyncd service missing

**Symptom:** `Unit systemd-timesyncd.service could not be found.`

**Cause:** the installed release was Ubuntu 26.04.1 LTS, rather than the initially planned 24.04 LTS. Recent Ubuntu Server releases use Chrony by default.

**Resolution:** configure the existing Chrony service with the internal pfSense source as described above, rather than installing a competing time synchronization daemon. The selected source and synchronized clock were verified.

### TR-WEB-03 — Initial time estimates not yet stable

**Symptom:** initial `chronyc tracking` output showed skew of 1,000,000 ppm and root dispersion of approximately 54.72 seconds, despite a selected source.

**Analysis:** the initial estimate was consistent with a newly restarted service that had not accumulated enough observations.

**Resolution:** allow further polling and recheck the measurements. Reach increased to 377, skew decreased to 0.613 ppm, and root dispersion decreased to approximately 6.49 ms. No firewall modification was made.

### TR-WEB-04 — Unexpected outbound TCP 4460 traffic

**Observation:** pfSense logged blocked connections from WEB01 to public IP addresses on TCP port 4460 during initial setup.

**Hypothesis:** Chrony's vendor-default Network Time Security (NTS) key establishment traffic, consistent with the port, configuration and timing. No process-level network capture was available to prove attribution.

**Action:** preserve the outbound deny policy, use the local NTP source and inspect source configuration. No TCP 4460 exception was created. Later observations confirmed internal NTP synchronization; the available logs do not establish that every external NTS attempt ceased.

## 6. Security validation

| Test | Expected / observed |
|---|---|
| Address and default route | Correct, operator confirmed |
| DNS through FW01 | Successful |
| Outbound HTTPS | Successful, operator confirmed |
| Internal NTP | Synchronized |
| DMZ → firewall HTTPS | Blocked; DMZ-03 log |
| DMZ → SOC host TCP 80 | Blocked; DMZ-04 log |
| DMZ → external UDP DNS 53 | Blocked; default-deny log |
| Firewall logging | Matching events observed |

Reproduce the negative tests from WEB01:

```bash
curl -kI --connect-timeout 5 https://10.10.20.1
curl -I --connect-timeout 5 http://10.10.30.254
dig @1.1.1.1 ubuntu.com +time=3 +tries=1
```

In pfSense, open **Status → System Logs → Firewall** and filter by source `10.10.20.10` and each destination/port. Correlate the client timeout with a matching block entry. Do not treat retransmitted TCP SYN packets as independent incidents without additional evidence.

The nine-test baseline counts addressing and routing separately. The detailed acceptance report will be maintained under `validation/`. These checks do not demonstrate complete inter-zone isolation, IPv6 filtering or blocking of DNS-over-HTTPS.

## 7. Remaining work

- Record the exact deployed Netplan configuration, package inventory and listening services; review endpoint firewall and SSH exposure.
- Verify VMware guest time synchronization settings if host clock corrections interfere with Chrony.
- Confirm Wazuh agent support for Ubuntu 26.04 before integrating WEB01 into SOC01.
- Introduce application and audit services incrementally, with explicit firewall exceptions and validation tests.
- Review outbound web access before introducing vulnerable applications; check host/VPN routes and isolation controls before simulations.
- Preserve sanitized test evidence and maintain independent backups. Snapshot restoration remains untested.

## 8. References

- Canonical: [Ubuntu 25.10 release notes](https://documentation.ubuntu.com/release-notes/25.10/) (Chrony default transition).
- Canonical: [Ubuntu 24.10 release notes](https://documentation.ubuntu.com/release-notes/24.10/) (vendor NTP source snippets).
- Canonical: [Ubuntu 26.04 LTS release notes](https://documentation.ubuntu.com/release-notes/26.04/).
- Chrony project: [Documentation](https://chrony-project.org/documentation.html).
- Netplan: [Documentation](https://netplan.readthedocs.io/en/stable/).
