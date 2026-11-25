# FW01 — pfSense Deployment

[Project overview](../../README.md) · [Virtualization infrastructure](../vmware/virtual-networks.md) · [Firewall configuration](configuration.md) · [Firewall policy](../../architecture/firewall-policy.md)

**Baseline:** Phase 1 — 25 November 2026  
**Status:** Deployed; all five interfaces operational; selected network flows validated.

## 1. Purpose and prerequisites

FW01 provides stateful IPv4 filtering, routing, outbound NAT, DNS and NTP. Prepare the [VMware networks](../vmware/virtual-networks.md) and obtain the official AMD64 Netgate Installer ISO. See [architecture decisions](../../architecture/network-topology.md) for the rationale.

## 2. Virtual machine specification

| Parameter | Baseline |
|---|---|
| VM name | FW01 |
| Hypervisor | VMware Workstation Pro |
| Guest OS family | FreeBSD 64-bit |
| Firewall edition | pfSense CE |
| Release | Exact installed release not yet recorded |
| vCPU | 2 (one virtual processor, two cores) |
| Memory | 2 GB |
| Virtual disk | 20 GB |
| Virtual NICs | 5 |
| Installation media | AMD64 Netgate Installer ISO |

The initial allocation is intended for routing and firewall services. Reassess memory, CPU and storage before adding Suricata and increasing log volume. Record the installed version from the **System Information** widget on the pfSense dashboard before relying on version-specific behavior.

## 3. Network preparation

Create the virtual networks and resolve the management adapter address conflict before starting the installer, as described in [Virtualization infrastructure](../vmware/virtual-networks.md). The Windows host management adapter must use `10.10.30.254/24`, with no default gateway on VMnet4.

| Virtual adapter | VMware network | Observed guest NIC | Intended role |
|---|---|---|---|
| 1 | VMnet8 | em0 | WAN |
| 2 | VMnet4 | em1 | SOC (internal LAN assignment) |
| 3 | VMnet2 | em2 | USERS (OPT1) |
| 4 | VMnet3 | em3 | DMZ (OPT2) |
| 5 | VMnet5 | em4 | RED (OPT3) |

Configure each adapter to connect at power on. The guest NIC names above were observed after deployment; on a rebuild, compare the MAC addresses in VMware with those displayed by the installer rather than relying solely on adapter order.

## 4. Installation procedure

Follow Netgate's [installation walkthrough](https://docs.netgate.com/pfsense/en/latest/install/install-walkthrough.html). Apply these lab-specific settings; installer screens were not retained, so filesystem and partitioning are rebuild targets, not observed values.

1. Boot from the AMD64 installer ISO; the network installer requires outbound access via VMnet8.
2. Assign WAN to VMnet8 with IPv4 DHCP; do not configure VLAN tagging.
3. Assign initial LAN to VMnet4, use `10.10.30.1/24` and disable LAN DHCP. Assign OPT interfaces after installation.
4. Select pfSense CE and an available stable release. Use the 20 GB disk; UFS and installer-managed GPT (where offered) were proposed. ZFS is an alternative if resource and recovery requirements warrant it.
5. Reboot and disconnect the ISO.

If the installer cannot reach Netgate, verify VMnet8 NAT/DHCP, adapter connectivity and WAN NIC assignment. Do not bypass FW01 by attaching lab endpoints to NAT.

## 5. First boot and management access

At the pfSense console, verify the WAN and LAN assignments. The initial LAN assignment is deliberately placed on the SOC segment. If its address is not `10.10.30.1/24`, use console option **2 — Set interface(s) IP address** to configure it, without an upstream gateway or DHCP server on the SOC interface. Retain HTTPS for management.

From the physical host, open `https://10.10.30.1`. Verify that the address corresponds to the local lab firewall before accepting the initial self-signed certificate warning. Use the initial administrative credentials according to the installed release's instructions and replace the default password immediately. Never store the password in Git.

The LAN assignment initially benefits from pfSense's anti-lockout protection. Once an explicit source-restricted administration rule is in place and working, disable anti-lockout and the broad factory LAN rules. The internal assignment stays `lan` even after its displayed description changes to `SOC`.

Continue with [Firewall configuration](configuration.md) for the Setup Wizard, additional interfaces and services. The [firewall policy](../../architecture/firewall-policy.md) records the final baseline rules and their order.

## 6. Deployment verification

The GUI is reachable, WAN DHCP was observed, and all five interfaces matched the [IP addressing plan](../../architecture/ip-addressing.md). See the [acceptance report](../../validation/network-acceptance-tests.md) and [snapshot inventory](../vmware/virtual-networks.md).

Record the exact installed pfSense release, boot mode and filesystem; confirm the independent XML backup and test recovery before claiming backup readiness.

## 7. References

- Netgate — [Netgate Installer](https://docs.netgate.com/pfsense/en/latest/install/netinstaller.html)
- Netgate — [Download installation media](https://docs.netgate.com/pfsense/en/latest/install/download-installer-image.html)
- Netgate — [Installation walkthrough](https://docs.netgate.com/pfsense/en/latest/install/install-walkthrough.html)
- Netgate — [UFS installation](https://docs.netgate.com/pfsense/en/latest/install/install-ufs.html)
- Netgate — [Installation troubleshooting](https://docs.netgate.com/pfsense/en/latest/troubleshooting/installation.html)
- Netgate — [Console menu](https://docs.netgate.com/pfsense/en/latest/config/console-menu.html)
