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

Follow Canonical's [Ubuntu Server installation guide](https://ubuntu.com/tutorials/install-ubuntu-server) using official AMD64 media and verify its checksum. Create the VM with the specification above and connect its single adapter to VMnet3 before booting. FW01 must be operational.

Lab-specific installer choices (rebuild targets where the exact selections were not captured):

| Setting | Rebuild target |
|---|---|
| Hostname | web01 |
| Storage | Entire virtual disk, without LVM or disk encryption |
| Local administration | Dedicated account with unique password |
| OpenSSH server | Not selected initially; console administration |
| Optional packages | No additional snaps or Ubuntu Pro selection |

The storage and administration choices are lab simplifications, not production hardening recommendations. Verify actual disk layout and listening services. Reboot from the virtual disk and disconnect the ISO.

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

The release was verified in console output. Package commands are for reproduction; the full package inventory was not captured. See the [acceptance report](../../validation/network-acceptance-tests.md) for observed connectivity.

For network configuration and time synchronization, see [WEB01 configuration](configuration.md). For the firewall rules, see [Firewall policy](../../architecture/firewall-policy.md).

## 6. Recovery milestone

The WEB01 clean-network snapshot is recorded in the [snapshot inventory](../vmware/virtual-networks.md). Run the [acceptance tests](../../validation/network-acceptance-tests.md) after configuration and before introducing additional services.

## 7. References

- Canonical: [Install Ubuntu Server](https://ubuntu.com/tutorials/install-ubuntu-server)
- Canonical: [Ubuntu 26.04 LTS release notes](https://documentation.ubuntu.com/release-notes/26.04/)
- Local design records: [IP addressing](../../architecture/ip-addressing.md), [Firewall policy](../../architecture/firewall-policy.md).
