---
tags: [unit-3, network-layer, address-mapping, dhcp]
created: 2025-05-21
---

# BOOTP and DHCP

> Protocols that allow a device to obtain its **IP configuration automatically** when booting on a network. DHCP is the modern successor to BOOTP.

## BOOTP (Bootstrap Protocol)

> BOOTP (RFC 951, 1985) replaced [[RARP]]. Provides more information than just an IP address.

**What BOOTP provides:**
- IP address
- Subnet mask
- Default gateway
- DNS server address

**Limitations:**
- **Static mapping** — one-to-one MAC-to-IP mapping (no dynamic allocation)
- Administrator must pre-configure the BOOTP table with MAC addresses
- No lease mechanism — once assigned, always assigned

## DHCP (Dynamic Host Configuration Protocol)

> DHCP (RFC 2131, 1997) extends BOOTP with **dynamic allocation** and **lease management**.

### DORA Process

```
DHCP Client                    DHCP Server
    │                              │
    │  1. DHCP DISCOVER (Broadcast │
    ├────── "Is there a DHCP ──────▶
    │        server available?"     │
    │                              │
    │  2. DHCP OFFER (Unicast)     │
    │◀───── "Here's an IP ─────────┤
    │        address you can use"   │
    │                              │
    │  3. DHCP REQUEST (Broadcast  │
    ├────── "I'd like to use ──────▶
    │        that IP address"       │
    │                              │
    │  4. DHCP ACK (Unicast)       │
    │◀───── "It's yours! Here's ───┤
    │        the config details"    │
    │                              │
```

## DHCP Lease

> IP addresses are **leased** for a specific period, not permanently assigned.

| Lease State | Description |
|------------|-------------|
| **INIT** | Client has no IP, sends DISCOVER |
| **SELECTING** | Client received OFFER(s), chooses one |
| **REQUESTING** | Client sent REQUEST, waiting for ACK |
| **BOUND** | Client has valid lease, timer running |
| **RENEWING** | 50% elapsed → unicast REQUEST to original server |
| **REBINDING** | 87.5% elapsed → broadcast REQUEST to any server |

## DHCP Message Format

```
┌───────────────────────────────┐
│ Op (1=Req,2=Reply)│ HW Type  │
├──────────┬────────────────────┤
│ HW Len   │ Hops              │
├──────────┴────────────────────┤
│ Transaction ID (xid)          │
├───────────────────────────────┤
│ Seconds Elapsed    │  Flags   │
├───────────────────────────────┤
│ Client IP Address (ciaddr)    │
├───────────────────────────────┤
│ Your IP Address (yiaddr)      │
├───────────────────────────────┤
│ Server IP Address (siaddr)    │
├───────────────────────────────┤
│ Gateway IP Address (giaddr)   │
├───────────────────────────────┤
│ Client MAC (chaddr) — 16 bytes│
├───────────────────────────────┤
│ Options (variable)            │
│  - Subnet Mask, Router, DNS   │
│  - Lease Time, Server ID      │
│  - etc.                       │
└───────────────────────────────┘
```

## DHCP Relay Agent

> Allows DHCP to work across **different subnets** (when client and server are on different networks).

```
Client (Subnet A) → Router (DHCP Relay) → DHCP Server (Subnet B)
```

The relay agent forwards DHCP broadcasts as unicasts to the configured DHCP server.

## DHCP vs BOOTP

| Feature | BOOTP | DHCP |
|---------|-------|------|
| IP allocation | **Static** (fixed mapping) | **Dynamic** (leased) |
| Configuration | Manual table | Automatic |
| Reuse of IPs | No | Yes (via leases) |
| Lease time | Permanent | Configurable |
| Additional options | Limited | Extensive |
| Port | UDP 67/68 | UDP 67/68 |
| Current use | Legacy | **Modern networks** |

---

## Related Notes
- [[ARP]]
- [[RARP]]
- [[Logical Addressing IPv4]]
