# Active Directory Architecture

[Overview](../README.md) · [Addressing](ip-addressing.md) · [Deployment](../infrastructure/dc01/README.md) · [Policies](../infrastructure/windows/group-policy.md) · [Validation](../validation/ad-acceptance-tests.md)

**Baseline:** 29 November 2026. Single forest, single domain, single writable DC. Identity is deployed; centralized monitoring is not.

| Component | Configuration |
|---|---|
| Forest / domain | corp.example.test |
| NetBIOS | CORP |
| Forest and domain functional levels | Windows Server 2025 |
| DC / GC / all five FSMO roles | DC01.corp.example.test (10.10.10.10) |
| Site / subnet | HQ-SITE / 10.10.10.0/24 |
| DNS | AD-integrated forward zones, secure dynamic updates; FW01 external forwarder |
| PDC time source | FW01 10.10.10.1 |
| Domain workstation | WS01.corp.example.test (10.10.10.100) |

```mermaid
flowchart LR
    W["WS01 — 10.10.10.100"] -->|"DNS / Kerberos / LDAP / SMB / NTP"| D["DC01 — 10.10.10.10"]
    D -->|"External DNS / NTP"| F["FW01 — 10.10.10.1"]
    F --> U["Upstream DNS / time"]
    D -.->|"Future event collection"| S["SOC01 — planned"]
    W -.->|"Future event collection"| S
```

WS01 and DC01 share USERS/VMnet2; their direct traffic bypasses routed firewall filtering. No inter-zone AD exception was added. Windows Firewall remains enabled. No secondary public DNS on domain clients.

## Organizational model

```text
corp.example.test
├── Domain Controllers (native; DC01)
└── Corporate
    ├── Users
    │   ├── IT
    │   ├── Finance
    │   ├── HR
    │   └── Security
    ├── Workstations (WS01)
    ├── Servers
    ├── Groups
    ├── Service Accounts
    ├── Privileged Accounts
    └── Disabled Accounts
```

All twelve custom OUs are protected against accidental deletion. An OU is an administrative/GPO scope, not a privilege or disablement mechanism.

| Department | Standard accounts | Global security group |
|---|---|---|
| IT | a.miller, s.wilson | GG-IT |
| Finance | e.davis, j.brown | GG-Finance |
| HR | o.taylor, l.martin | GG-HR |
| Security | e.clark, s.white | GG-Security |

The ninth account, `adm.a.miller`, is separate from the employee identity, placed in Privileged Accounts and marked AccountNotDelegated. It is the only member of GG-WS-Admins. The only recursive Domain Admins member observed is Administrator.

## Authorization model

Accounts → Global groups → Domain Local groups → Permissions (AGDLP).

- GG-Finance → DL-Finance-RW; GG-HR → DL-HR-RW. Both domain local groups exist; business resource ACLs are not yet implemented.
- Emma Davis's WS01 token contains GG-Finance and DL-Finance-RW, validating nested membership, not actual file permissions.
- GG-WS-Admins is added to the built-in local Administrators group via a workstation-scoped GPP. Domain Admins and existing local accounts are preserved. The dedicated admin's elevated token is verified; Emma's normal token is non-administrative.
- DC01 stays in the native Domain Controllers OU, outside the local-admin GPO. No separate privileged tier or comprehensive AD permission review is claimed.

## Decisions and limitations

| Decision | Rationale / limitation |
|---|---|
| Single DC on USERS | Simplicity; no replication partner, redundancy or tested disaster recovery. |
| AD DNS and domain time | Reliable service discovery and Kerberos; no custom reverse zone deployed. |
| Role-specific audit GPOs, shared PowerShell GPO | Separate DC identity telemetry from workstation telemetry while avoiding duplicated common settings. |
| Targeted SACL | Limit audit volume: only member and description writes on GG-WS-Admins explicitly configured; description test passed. |
| Local event log retention | Circular logs keep collection running; older events may be overwritten before SIEM deployment. |

See [Windows policies](../infrastructure/windows/group-policy.md) and [telemetry acceptance](../validation/windows-telemetry-acceptance-tests.md) for evidence, scope and future detection inputs.
