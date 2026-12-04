# 01 — Network infrastructure

[Home](../README.md) | **01 — Network** | [02 — Active Directory →](02-active-directory.md)

**Goal:** Build a segmented company network where endpoints can reach required services, unnecessary traffic is blocked, and security events can later be collected by a Security Operations Center (SOC).

**Milestone:** Initial network tests performed on 25–26 November 2026. FW01, WEB01 and WS01 were deployed during this chapter; DC01 was added in the next chapter.

## Contents

1. [Design the network](#1-design-the-network)
2. [Create the VMware networks](#2-create-the-vmware-networks)
3. [Deploy and configure the firewall](#3-deploy-and-configure-the-firewall)
4. [Implement the firewall policy](#4-implement-the-firewall-policy)
5. [Deploy the Linux application server](#5-deploy-the-linux-application-server)
6. [Deploy the Windows workstation](#6-deploy-the-windows-workstation)
7. [Validate the security controls](#7-validate-the-security-controls)
8. [Recovery and remaining checks](#8-recovery-and-remaining-checks)

## 1. Design the network

I designed four internal network zones to represent the different trust levels of a company. The firewall is the only intended routed path between the zones. This lets me authorize individual services rather than allowing every machine to communicate freely.

![Network topology including the later DC01 deployment](../assets/diagrams/network-topology.svg)

*Current topology. DC01 was added after the initial network tests; SOC01 and RED01 remain planned.*

| Zone | Network | Gateway | Purpose |
|---|---|---|---|
| USERS | 10.10.10.0/24 | 10.10.10.1 | Employee workstation and domain controller |
| DMZ | 10.10.20.0/24 | 10.10.20.1 | Application server |
| SOC | 10.10.30.0/24 | 10.10.30.1 | Security monitoring and management |
| RED | 10.10.40.0/24 | 10.10.40.1 | Future controlled attack simulations |
| WAN | 192.168.51.0/24 | 192.168.51.2 (VMware) | Internet access through VMware NAT |

A DMZ (demilitarized zone) separates application services from employee machines. It does not imply public Internet exposure in this lab.

Each internal network uses a /24 subnet and a fixed gateway ending in .1. I reserved addresses for the planned systems and used static IPs to make firewall rules and event correlation predictable.

| Endpoint | IP address | Network | Current state |
|---|---|---|---|
| WEB01 | 10.10.20.10 | DMZ | Deployed |
| WS01 | 10.10.10.100 | USERS | Deployed |
| DC01 | 10.10.10.10 | USERS | Deployed in chapter 02 |
| SOC01 | 10.10.30.10 | SOC | Planned |
| RED01 | 10.10.40.10 | RED | Planned |
| Host management adapter | 10.10.30.254 | SOC | Configured |

**Design decision:** Machines in the same virtual network can communicate directly. pfSense controls routed traffic between networks, not traffic between two machines in the same segment. Host and endpoint security therefore remain important.

## 2. Create the VMware networks

In VMware Workstation Pro, I opened **Edit → Virtual Network Editor → Change Settings** and created four custom host-only networks. A host-only network provides a private virtual Ethernet segment; guests can still communicate through the firewall.

| VMware network | Assignment | DHCP | Host adapter |
|---|---|---|---|
| VMnet2 | USERS | Off | Off |
| VMnet3 | DMZ | Off | Off |
| VMnet4 | SOC | Off | On |
| VMnet5 | RED | Off | Off |
| VMnet8 | WAN / NAT | On | Retained |

Disabling VMware DHCP on the internal networks gives me control over address assignments. I kept a host adapter only on SOC so the physical computer can administer pfSense without directly joining the employee, application or simulation networks.

**Issue and solution:** VMware initially assigned the SOC host adapter 10.10.30.1, the address reserved for the firewall. I changed the adapter to 10.10.30.254/24 without a gateway. The physical host keeps its existing Internet route.

<details>
<summary>Host adapter configuration and verification</summary>

Run on the physical Windows host in an elevated PowerShell or Command Prompt.

```powershell
netsh interface ipv4 set address name="VMware Network Adapter VMnet4" source=static address=10.10.30.254 mask=255.255.255.0 gateway=none
Get-NetIPAddress -InterfaceAlias "*VMnet4*" -AddressFamily IPv4
```

The observed address was 10.10.30.254, prefix 24, state Preferred.

See the [VMware reference](reference/network.md#ref-virtualization) for machine allocations and network attachment details.

</details>

## 3. Deploy and configure the firewall

I installed pfSense CE on FW01 using the official Netgate installer and connected five virtual network adapters. The initial LAN interface was assigned to SOC, which provided a management path during setup.

| Adapter | VMware network | pfSense interface | IPv4 address |
|---|---|---|---|
| 1 | VMnet8 | WAN / em0 | DHCP (192.168.51.128 observed) |
| 2 | VMnet4 | SOC / em1 (LAN) | 10.10.30.1/24 |
| 3 | VMnet2 | USERS / em2 (OPT1) | 10.10.10.1/24 |
| 4 | VMnet3 | DMZ / em3 (OPT2) | 10.10.20.1/24 |
| 5 | VMnet5 | RED / em4 (OPT3) | 10.10.40.1/24 |

In **Interfaces → Assignments**, I added the internal interfaces, enabled them and assigned the static addresses. Each internal interface has no upstream gateway; it acts as the gateway for its own subnet. All five interfaces were observed up.

### Infrastructure services

| Service | Configuration | Why |
|---|---|---|
| NAT (network address translation) | Automatic outbound NAT on WAN | Allows authorized internal connections to reach the Internet |
| DNS (name resolution) | pfSense DNS Resolver, port 53 | Centralizes name resolution for standalone endpoints |
| NTP (network time protocol) | pfSense time server, UDP 123 | Keeps event timestamps comparable across systems |
| Administration | HTTPS from the SOC host adapter | Limits access to the firewall management interface |

I used **Firewall → NAT → Outbound** to retain automatic translation for the four internal subnets. VMware performs a second translation on VMnet8. NAT does not itself permit traffic: the firewall rules still decide which connections are allowed.

In **Services → DNS Resolver** and **Services → NTP**, I configured the shared services. The standalone machines use the firewall address in their own network; domain members later use DC01. Exact resolver listener and upstream time settings are rebuild targets where GUI evidence was not retained.

During interface configuration, I disabled DHCPv6 and router advertisements before setting the original LAN IPv6 configuration to None. This was required because those services depended on the removed IPv6 configuration. IPv6 link-local addresses can still exist; complete IPv6 isolation has not been tested.

[Detailed firewall setup](reference/network.md#ref-firewall-services) · [Installation settings](reference/network.md#ref-firewall-deployment)

## 4. Implement the firewall policy

My objective was to permit only the services required for the initial build, while denying unwanted connections between zones. pfSense evaluates new incoming connections against ordered rules; replies to permitted connections are handled by its state table.

I created three aliases under **Firewall → Aliases** to avoid repeating values:

| Alias | Contents |
|---|---|
| PRIVATE_NETWORKS | 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 |
| SOC_ADMIN | 10.10.30.254 |
| WEB_PORTS | TCP destination ports 80 and 443 (port alias) |

Then, in **Firewall → Rules**, I created the following 16 custom IPv4 rules. The same five-rule pattern applies to USERS and DMZ; SOC has one additional administration rule.

| Action (top to bottom on each interface) | SOC | USERS | DMZ |
|---|---|---|---|
| Allow management host HTTPS | SOC-01 | — | — |
| Allow DNS to own gateway | SOC-02 | USERS-01 | DMZ-01 |
| Allow NTP to own gateway | SOC-03 | USERS-02 | DMZ-02 |
| Block other firewall access | SOC-04 | USERS-03 | DMZ-03 |
| Block private destinations | SOC-05 | USERS-04 | DMZ-04 |
| Allow outbound web traffic | SOC-06 | USERS-05 | DMZ-05 |

Unmatched traffic is denied. The administration pass and explicit block rules are logged. The other pass rules are not explicitly logged, so this is not complete network visibility.

<details>
<summary>Exact rule parameters and order</summary>

| Rule pattern | Protocol | Source | Destination | Port | Log |
|---|---|---|---|---|---|
| SOC-01 | TCP | SOC_ADMIN | SOC address | 443 | Yes |
| DNS | TCP/UDP | Source zone subnet | Own firewall interface | 53 | No |
| NTP | UDP | Source zone subnet | Own firewall interface | 123 | No |
| Block firewall | Any | Source zone subnet | This Firewall (self) | Any | Yes |
| Block private | Any | Source zone subnet | PRIVATE_NETWORKS | Any | Yes |
| Web | TCP | Source zone subnet | Any | WEB_PORTS | No |

Source ports unrestricted; all rules use IPv4 and normal routing. The three DNS, NTP, and web rows are Pass; the two Block rows are Block. Rules are evaluated in the order shown, with the SOC administration rule first on SOC.

The [complete rule inventory and flow matrix](reference/network.md#ref-firewall-policy) includes the full rule descriptions, aliases and security limitations.

</details>

I verified HTTPS management from the designated host before disabling the factory LAN allow-any rules and the automatic anti-lockout rule. This preserved management access while removing the broad permissions that existed during installation.

**Result:** only the designated SOC host is explicitly allowed to administer FW01; selected unauthorized management and inter-zone connections were blocked and logged in later tests. RED/WAN default-deny and no inbound port forwarding are design requirements whose final audit remains pending.

## 5. Deploy the Linux application server

I installed Ubuntu Server 26.04.1 LTS on WEB01, connected only to VMnet3. At this stage the machine represents an application server without a deployed web application or security agent.

| Setting | Value |
|---|---|
| Interface | ens33 |
| IPv4 | 10.10.20.10/24 |
| Gateway and DNS | 10.10.20.1 |
| DNS search suffix | corp.example.test |
| Time source | 10.10.20.1 (Chrony) |

I entered the static address during installation and checked name resolution and outbound HTTPS. The exact generated Netplan file was not retained; an equivalent example is in the [Linux configuration reference](reference/network.md#ref-linux-configuration).

For time synchronization, Ubuntu used Chrony rather than the expected systemd-timesyncd service. I configured the existing service to use FW01, instead of installing another daemon. The source entry in /etc/chrony/sources.d/lab.sources is:

```conf
server 10.10.20.1 iburst
```

I disabled the vendor pool source in the configuration procedure and restarted Chrony. With further polling, the internal source was selected and the initial unstable estimates improved.

![WEB01 successful DNS resolution through the internal resolver](../assets/screenshots/phase-1-network/E01-web01-dns-resolution.png)

*Evidence E01 — WEB01 resolves names through FW01.*

![WEB01 final Chrony synchronization measurements](../assets/screenshots/phase-1-network/E05-web01-ntp-final-tracking.png)

*Evidence E05 — selected internal time source; final leap status Normal, root dispersion about 6.5 ms. This is a point-in-time uncertainty estimate, not guaranteed long-term clock accuracy.*

**Investigation:** pfSense also logged outbound TCP 4460 blocks during setup. These were consistent with Chrony's default Network Time Security (NTS) traffic, although no process-level evidence established the source. I retained the restrictive firewall rules and verified internal time synchronization without opening that port.

**Result:** static addressing, local DNS, outbound HTTPS and synchronized time were confirmed within the original test scope.

## 6. Deploy the Windows workstation

I installed Windows 11 Pro on WS01 with Secure Boot, a virtual TPM and VMware Tools. It represents an employee computer, initially standalone, before joining the company domain in chapter 02.

| Setting | Initial value |
|---|---|
| Network | VMnet2 / Ethernet0 |
| IPv4 | 10.10.10.100/24 |
| Gateway, DNS and NTP | 10.10.10.1 |
| Network profile | Public (pre-domain) |

I configured the static IPv4 settings through Windows and used the Windows Time service to synchronize with FW01. I kept Defender, User Account Control (UAC) and all three Windows Firewall profiles enabled.

![WS01 IPv4 addressing and default route](../assets/screenshots/phase-1-ws01/WS-E01-addressing-routing.png)

*Evidence WS-E01 — fixed address and default route through FW01.*

![WS01 DNS and successful HTTPS request](../assets/screenshots/phase-1-ws01/WS-E02-dns-https.png)

*Evidence WS-E02 — name resolution and an HTTP 200 response over HTTPS.*

The initial time resynchronization failed, but subsequent synchronization succeeded without changing the firewall policy. The final observed offset was approximately -344 ms. More sampling would be needed to establish sustained precision.

**Result:** the workstation was operational and its initial network and native security controls were verified. It later switched DNS and time to DC01 when it joined the domain.

<details>
<summary>Additional workstation evidence</summary>

- [Windows Time status](../assets/screenshots/phase-1-ws01/WS-E03-ntp-status.png)
- [Defender and TPM](../assets/screenshots/phase-1-ws01/WS-E06-defender-tpm.png)
- [Windows Firewall profiles](../assets/screenshots/phase-1-ws01/WS-E07-firewall-profiles.png)
- [UAC configuration](../assets/screenshots/phase-1-ws01/WS-E08-uac.png)

See [workstation configuration](reference/network.md#ref-workstation) for the setup commands.

</details>

## 7. Validate the security controls

I tested both permitted and denied connections. A failed connection alone is not sufficient evidence of firewall enforcement: I also checked the corresponding firewall log.

| Test | WEB01 | WS01 |
|---|---|---|
| Correct static IP | Pass | Pass |
| Correct default gateway | Pass | Pass |
| DNS through FW01 | Pass | Pass |
| Outbound HTTPS | Pass | Pass |
| Internal NTP synchronization | Pass | Pass |
| Unauthorized firewall HTTPS blocked | Pass | Pass |
| Access to DMZ server TCP 80 blocked | Not applicable | Pass |
| Access to SOC host TCP 80 blocked | Pass | Pass |
| Direct external UDP DNS blocked | Pass | Pass |
| Matching firewall log entries | Pass | Pass |
| **Total** | **9/9** | **10/10** |

The workstation tests were performed before domain join. A blocked connection is a successful test when the expected policy is deny.

### Example: an unauthorized connection from USERS to DMZ

I attempted to reach WEB01 on TCP port 80 from WS01. The client timed out. In **Status → System Logs → Firewall**, I found the matching block from 10.10.10.100 to 10.10.20.10:80, attributed to USERS-04.

![WS01 negative connection tests](../assets/screenshots/phase-1-ws01/WS-E04-negative-tests.png)

*Evidence WS-E04 — attempts to reach unauthorized destinations fail.*

![Firewall log evidence for WS01 denied flows](../assets/screenshots/phase-1-ws01/WS-E05-firewall-events.png)

*Evidence WS-E05 — firewall records the denied traffic. Matching the source, destination, port and rule establishes the link between the test and firewall decision.*

The same approach was used on WEB01:

![WEB01 negative connectivity tests](../assets/screenshots/phase-1-network/E03-web01-negative-tests-and-ntp-source.png)

*Evidence E03 — denied firewall administration, SOC access and direct external UDP DNS.*

![FW01 firewall log correlation for the DMZ tests](../assets/screenshots/phase-1-network/E04-fw01-firewall-events.png)

*Evidence E04 — corresponding DMZ blocks and authorized SOC management traffic.*

**Result:** 19/19 initial network checks passed. Six WEB01 checks and all ten WS01 checks have primary screenshot evidence; three WEB01 checks were confirmed by the operator without dedicated screenshots. Repeated TCP SYN records are retransmissions, not separate incidents. The tests cover selected IPv4 flows, not every port or possible route.

[Full WEB01 test procedure and timeline](reference/network.md#ref-web-tests) · [Full WS01 report](reference/network.md#ref-workstation-tests) · [WEB01 evidence index](../assets/screenshots/phase-1-network/README.md) · [WS01 evidence index](../assets/screenshots/phase-1-ws01/README.md)

## 8. Recovery and remaining checks

I preserved three named recovery snapshots for FW01, WEB01 and the standalone WS01 baseline. Snapshots are rollback points, not independent backups; restoration has not been tested.

The planned six-machine allocation is 22 GB RAM on a 32 GB host (4 GB target each for DC01 and WS01, 8 GB for SOC01, 2 GB each for FW01, WEB01 and RED01). Final Windows allocation is not yet confirmed; these are planning values rather than measured resource usage. See the [resource and recovery inventory](reference/network.md#ref-virtualization).

Before enabling attack simulations, I still need to review RED/WAN, floating rules, inbound port forwards, host/VPN routes, guest integration and IPv6. TCP DNS and DNS-over-HTTPS are not covered by the external UDP DNS test. The complete firewall policy cannot enforce direct traffic within the same virtual segment.

The network is ready for the next implementation milestone within the tested scope: adding centralized corporate identity, access control and Windows event logging.

[← Home](../README.md) | [Technical reference](reference/network.md) | [02 — Active Directory →](02-active-directory.md)
