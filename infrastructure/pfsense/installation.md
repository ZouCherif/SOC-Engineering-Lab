# FW01 — pfSense Deployment

[Project overview](../../README.md) · [Virtualization infrastructure](../vmware/virtual-networks.md) · [Firewall configuration](configuration.md) · [Firewall policy](../../architecture/firewall-policy.md)

**Baseline:** Phase 1 — 25 November 2026  
**Status:** Deployed; all five interfaces operational; selected network flows validated.

## 1. Purpose and design choices

FW01 is the central routing and security boundary of the SOC Engineering Lab. It provides stateful IPv4 filtering, outbound NAT, internal DNS resolution and time synchronization. Future network intrusion detection and centralized log collection will extend this baseline; neither is deployed at this stage.

pfSense Community Edition (CE), based on FreeBSD, was selected to provide these services in a single virtual appliance. VMware NAT supplies the upstream connection without directly bridging lab endpoints to the physical network. Separate virtual NICs provide distinct Layer 2 segments without requiring a VLAN trunk in the initial design.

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

The following procedure records the agreed rebuild settings. The original installer screens were not retained, so individual installer selections such as the disk partition scheme and filesystem are not independently confirmed.

1. Obtain the official AMD64 Netgate Installer ISO, mount it in the FW01 virtual CD/DVD drive and start the VM.
2. Accept the installer terms and choose the installation option. The network-based installer requires outbound connectivity to Netgate's servers.
3. Assign the WAN NIC connected to VMnet8. Select DHCP for IPv4 and do not configure VLAN tagging.
4. Assign the initial LAN NIC connected to VMnet4. Set its IPv4 address to `10.10.30.1/24` and disable the LAN DHCP server. Export the installer network configuration if that option is offered. The additional internal interfaces can be assigned after installation.
5. Confirm network connectivity, select pfSense CE and choose an available stable release rather than a development snapshot.
6. Select the 20 GB virtual disk. The proposed lab filesystem was UFS to keep the initial deployment lightweight, with the installer-managed partitioning (GPT where offered). Confirm the actual filesystem before documenting it as deployed. ZFS is an alternative with additional filesystem and recovery features; resource use and recovery requirements should be evaluated when selecting it.
7. Finish installation, reboot and disconnect the ISO so the VM boots from its virtual disk.

If the installer cannot reach Netgate, first verify that VMnet8 uses NAT and DHCP, that the WAN adapter is connected, and that the correct NIC was assigned. Do not attach lab endpoints directly to the upstream network as a workaround.

## 5. First boot and management access

At the pfSense console, verify the WAN and LAN assignments. The initial LAN assignment is deliberately placed on the SOC segment. If its address is not `10.10.30.1/24`, use console option **2 — Set interface(s) IP address** to configure it, without an upstream gateway or DHCP server on the SOC interface. Retain HTTPS for management.

From the physical host, open `https://10.10.30.1`. Verify that the address corresponds to the local lab firewall before accepting the initial self-signed certificate warning. Use the initial administrative credentials according to the installed release's instructions and replace the default password immediately. Never store the password in Git.

The LAN assignment initially benefits from pfSense's anti-lockout protection. Once an explicit source-restricted administration rule is in place and working, disable anti-lockout and the broad factory LAN rules. The internal assignment stays `lan` even after its displayed description changes to `SOC`.

Continue with [Firewall configuration](configuration.md) for the Setup Wizard, additional interfaces and services. The [firewall policy](../../architecture/firewall-policy.md) records the final baseline rules and their order.

## 6. Deployment evidence and outstanding checks

| Check | Status / evidence |
|---|---|
| FW01 VM created with five NICs | VMware configuration reviewed |
| pfSense CE booted and management GUI reachable | Confirmed by subsequent configuration and firewall logs |
| WAN DHCP lease | Observed `192.168.51.128/24`; gateway `192.168.51.2` |
| Interface assignments | em0 through em4 observed; all five interfaces reported up |
| Initial management IP conflict | Resolved on Windows host before deployment |
| Firewall baseline snapshot | Operator confirmed creation of `FW01-01-Network-Firewall-Baseline` |
| Exact pfSense release, boot mode and installed filesystem | Not independently recorded |
| Independent XML backup and restore exercise | Backup creation not confirmed in available evidence; restore not tested |

The firewall is operational. This does not imply that every possible flow, IPv6 path or recovery procedure has been tested.

## 7. References

- Netgate — [Netgate Installer](https://docs.netgate.com/pfsense/en/latest/install/netinstaller.html)
- Netgate — [Download installation media](https://docs.netgate.com/pfsense/en/latest/install/download-installer-image.html)
- Netgate — [Installation walkthrough](https://docs.netgate.com/pfsense/en/latest/install/install-walkthrough.html)
- Netgate — [UFS installation](https://docs.netgate.com/pfsense/en/latest/install/install-ufs.html)
- Netgate — [Installation troubleshooting](https://docs.netgate.com/pfsense/en/latest/troubleshooting/installation.html)
- Netgate — [Console menu](https://docs.netgate.com/pfsense/en/latest/config/console-menu.html)
