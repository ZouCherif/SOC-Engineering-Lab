# WEB01 — Ubuntu Server Deployment

[Project overview](../../README.md) · [Network architecture](../../architecture/network-topology.md) · [Virtualization infrastructure](../vmware/virtual-networks.md) · [Server configuration](configuration.md)

**Baseline:** Phase 1 — 25 November 2026  
**Status:** Deployed; network acceptance tests passed (9/9).

## 1. Purpose and scope

WEB01 represents an enterprise application server in the DMZ. Its initial role is to validate routing, DNS, time synchronization, controlled outbound connectivity and firewall isolation before introducing application services and security agents.

Ubuntu Server was chosen to provide a lightweight, headless Linux environment. Nginx, Auditd, Wazuh and intentionally vulnerable applications are future additions, not part of this baseline. No inbound public exposure is required.

## 2. Virtual machine specification

| Parameter | Value |
|---|---|
| VM name | WEB01 |
| Hypervisor | VMware Workstation Pro |
| Guest OS | Ubuntu Server 26.04.1 LTS (Resolute Raccoon) |
| Architecture | x86-64 |
| vCPU allocation | 2 |
| RAM allocation | 2 GB |
| Nominal disk capacity | 40 GB, growable disk planned |
| Network adapters | One |
| Network | VMnet3 — DMZ |
| Guest interface | ens33 |

Resource values follow the agreed virtualization baseline; the exact disk provisioning and partition layout have not been independently inspected. The originally planned Ubuntu 24.04 LTS was replaced by the installed Ubuntu 26.04.1 LTS, as identified from `/etc/os-release`. This change requires future agent compatibility checks. SOC01 remains planned on Ubuntu 24.04 LTS.

## 3. Installation procedure

1. Obtain an official Ubuntu Server AMD64 ISO. To reproduce this baseline, select the 26.04 LTS release and verify the downloaded image against the vendor checksum.
2. Create a new VM in VMware using **I will install the operating system later**, with Linux / Ubuntu 64-bit as the guest type.
3. Apply the resource allocation above and attach the ISO to the virtual CD/DVD drive.
4. Set the single NIC to **Custom: Specific virtual network → VMnet3**, with **Connect at power on** enabled. Do not add a NAT or bridged adapter.
5. Start the VM and select **Try or Install Ubuntu Server**. Use the installer network configuration below.
6. Complete storage and local account setup. Reboot from the virtual disk and disconnect the ISO.

The following were the selected rebuild targets in the installation plan; the exact installer selections were not all captured:

| Installer option | Rebuild target |
|---|---|
| Language / keyboard | English / French AZERTY |
| Installation type | Ubuntu Server |
| Proxy | None |
| Archive mirror | Default |
| Storage | Entire virtual disk, without LVM or disk encryption for this baseline |
| Hostname | web01 |
| Local administration | Dedicated local account with a unique password |
| OpenSSH server | Not selected initially |
| Optional snaps / Ubuntu Pro | No additional selections initially |

The unencrypted disk and console-only management are intentional lab simplifications, not general production hardening recommendations. Verify actual disk layout and listening services before relying on these assumptions.

## 4. Static network configuration during installation

VMware DHCP is disabled on VMnet3. Configure the detected interface using **Edit IPv4 → Manual** rather than connecting the VM to another network.

| Installer field | Value |
|---|---|
| IPv4 method | Manual |
| Subnet | 10.10.20.0/24 |
| Address | 10.10.20.10 |
| Gateway | 10.10.20.1 |
| Name servers | 10.10.20.1 |
| Search domains | corp.example.test |

The DNS search suffix is a planned namespace; Active Directory is not deployed yet. IPv4 is the baseline protocol. Any IPv6 link-local behavior requires separate validation.

FW01 must be running and its DMZ DNS and HTTP/HTTPS rules must be active for package downloads. The installation and maintenance path is WEB01 → FW01 → VMware NAT → Internet. The firewall does not require inbound port forwarding.

## 5. Post-installation checks and packages

Run from the VMware console:

```bash
cat /etc/os-release
hostnamectl
ip -br addr
ip route
resolvectl status
sudo apt update
sudo apt upgrade -y
sudo apt install -y curl dnsutils
```

The installed Ubuntu version was verified in console output. The operator confirmed the address, default gateway and outbound HTTPS; successful DNS resolution and use of the diagnostic tools were also observed. The package commands are provided for reproduction; the full installed-package and update inventory has not been captured.

For network configuration and time synchronization, see [WEB01 configuration](configuration.md). For the firewall rules, see [Firewall policy](../../architecture/firewall-policy.md).

## 6. Recovery milestone

After the nine network acceptance tests passed, a clean snapshot named `WEB01-01-Clean-Network-Validated` was created, according to the operator. It provides a rollback point before deploying additional services. Restore behavior has not been tested, and snapshots do not replace independent backups.

See [Virtualization infrastructure](../vmware/virtual-networks.md) for the snapshot procedure and limitations.

## 7. References

- Canonical: [Install Ubuntu Server](https://ubuntu.com/tutorials/install-ubuntu-server)
- Canonical: [Ubuntu 26.04 LTS release notes](https://documentation.ubuntu.com/release-notes/26.04/)
- Local design records: [IP addressing](../../architecture/ip-addressing.md), [Firewall policy](../../architecture/firewall-policy.md).
