---
tags: [unit-4, application-layer, snmp, network-management]
created: 2025-05-21
---

# SNMP (Simple Network Management Protocol)

> SNMP is used for **monitoring and managing** network devices (routers, switches, servers, printers). It collects statistics, detects failures, and configures devices.

## SNMP Architecture

```
┌─────────────┐         SNMP Queries         ┌─────────────┐
│  Network    │◀──────────────────────────────│   Managed   │
│  Management │───────Traps/Alerts───────────▶│   Device    │
│  Station    │                               │  (Agent)    │
│  (Manager)  │                               └─────────────┘
└─────────────┘                                     │
                                               ┌────┴────┐
                                               │   MIB   │
                                               │ (OIDs)  │
                                               └─────────┘
```

**Manager** — Central monitoring system  
**Agent** — Software running on managed device  
**MIB** — Management Information Base (database of variables)

## SNMP Operations

| Operation | Direction | Description |
|-----------|-----------|-------------|
| **GET** | Manager → Agent | Retrieve a specific variable |
| **GET-NEXT** | Manager → Agent | Retrieve next variable (walk through MIB tree) |
| **GET-BULK** | Manager → Agent | Retrieve large amounts of data (SNMPv2+) |
| **SET** | Manager → Agent | Modify a variable (configure device) |
| **TRAP** | Agent → Manager | **Unsolicited alert** (interface down, etc.) |
| **INFORM** | Agent → Manager | Like TRAP but with acknowledgment (SNMPv2+) |

## MIB (Management Information Base)

> A **tree-structured** database of managed objects, identified by **OIDs** (Object Identifiers).

```
Root
 ├─ iso (1)
 │   └─ org (3)
 │       └─ dod (6)
 │           └─ internet (1)
 │               ├─ mgmt (2)
 │               │   └─ mib-2 (1)
 │               │       ├─ system (1)
 │               │       │   ├─ sysDescr (1)
 │               │       │   ├─ sysUpTime (3)
 │               │       │   └─ sysName (5)
 │               │       ├─ interfaces (2)
 │               │       │   ├─ ifNumber (1)
 │               │       │   └─ ifTable (2)
 │               │       ├─ ip (4)
 │               │       └─ tcp (5)
 │               └─ private (4)
 │                   └─ enterprises (1)
 │                       └─ cisco (9)
 └─ ...
```

**Example OID:** `1.3.6.1.2.1.1.5.0` = sysName (system name)

## SNMP Versions

| Version | Features | Security |
|---------|----------|----------|
| **SNMPv1** | Basic GET, SET, TRAP | **Community string** (plain text password) |
| **SNMPv2c** | GET-BULK, INFORM | Community string (still weak) |
| **SNMPv3** | All v2 features | **Encryption + Authentication** (USM, VACM) |

## SNMP Ports

| Port | Protocol | Description |
|:----:|:--------:|-------------|
| **161** | UDP | SNMP queries (GET, SET, GET-NEXT) |
| **162** | UDP | SNMP traps (alerts from agent to manager) |

## Common SNMP Uses

```
Monitoring:
- CPU utilization (OID: 1.3.6.1.2.1.25.3.3.1.2)
- Interface bandwidth usage
- Memory usage
- Temperature sensors

Alerts:
- Link down/up (linkDown/linkUp traps)
- Authentication failures
- High utilization threshold crossing
```

---

## Related Notes
- [[Cryptography Basics]]
- [[Firewalls]]
- [[DNS and DDNS]]
