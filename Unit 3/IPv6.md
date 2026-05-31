---
tags: [unit-3, network-layer, ipv6, addressing]
created: 2025-05-21
---

# IPv6 (Internet Protocol version 6)

> The successor to [[Logical Addressing IPv4|IPv4]]. Designed to solve the address exhaustion problem. Uses **128-bit** addresses — 340 undecillion addresses (enough for every grain of sand on Earth).

## IPv6 Address Format

> **128 bits** → 8 groups of 16 bits → **Hexadecimal notation**

```
Full:      2001:0DB8:0000:0000:0000:8A2E:0370:7334
Shortened: 2001:DB8::8A2E:370:7334
```

**Shortening Rules:**
1. Leading zeros in each group can be omitted
2. Consecutive groups of zeros replaced with `::` (use only once)

## IPv6 Address Types

| Type | Prefix | Purpose |
|------|--------|---------|
| **Unicast** | varies | One-to-one (single interface) |
| **Multicast** | FF00::/8 | One-to-many |
| **Anycast** | varies | One-to-nearest (closest interface) |
| **Link-local** | FE80::/10 | Communication within same link (auto-configuration) |
| **Unique local** | FC00::/7 | Similar to IPv4 private addresses |
| **Global unicast** | 2000::/3 | Internet-routable addresses |

## IPv6 Header Format

```
IPv4 Header (20-60 bytes):          IPv6 Header (40 bytes fixed):
┌─────────────────────┐            ┌─────────────────────┐
│ Version (4) │ IHL   │            │ Version (6) │ TC    │
├─────────────┬───────┤            ├─────────────┬───────┤
│ Type of Svc │  Total Len         │ Flow Label         │
├─────────────┴───────┤            ├─────────────────────┤
│  Identification     │            │  Payload Length     │
├─────────┬───────────┤            ├──────────┬──────────┤
│ Flags   │ Frag Off │             │ Next Hdr │ Hop Limit│
├─────────┴───────────┤            ├──────────┴──────────┤
│  Time to Live       │            │                     │
├─────────────────────┤            │   Source Address    │
│  Protocol           │            │     (128 bits)      │
├─────────────────────┤            │                     │
│  Header Checksum    │            │                     │
├─────────────────────┤            ├─────────────────────┤
│                     │            │                     │
│  Source Address     │            │  Destination Addr   │
│    (32 bits)        │            │    (128 bits)       │
│                     │            │                     │
│                     │            └─────────────────────┘
│  Destination Addr   │
│    (32 bits)        │
│                     │
└─────────────────────┘
```

## IPv4 vs IPv6 Comparison

| Feature | IPv4 | IPv6 |
|---------|------|------|
| **Address size** | 32 bits | **128 bits** |
| **Address format** | Dotted decimal | Hexadecimal |
| **Header size** | 20–60 bytes (variable) | **40 bytes (fixed)** |
| **Checksum** | Yes (in header) | **No** (delegated to upper layers) |
| **Fragmentation** | By routers | **By sender only** (Path MTU Discovery) |
| **Security** | Optional (IPSec) | **Built-in (IPSec mandatory)** |
| **DHCP** | Required for auto-config | **Stateless auto-config (SLAAC)** |
| **NAT** | Common (address shortage) | **Rarely needed** (huge address space) |
| **Broadcast** | Supported | **Replaced by multicast** |
| **Transition** | — | Dual stack, tunneling, translation |

## IPv6 Transition Mechanisms

1. **Dual Stack:** Run both IPv4 and IPv6 simultaneously
2. **Tunneling:** Encapsulate IPv6 packets inside IPv4 packets
3. **Translation:** NAT-PT (NAT Protocol Translation) — convert IPv6 to IPv4

## Why IPv6 Adoption is Slow
- NAT extends IPv4's life
- Huge infrastructure upgrade needed
- Backward compatibility issues
- Many ISPs and enterprises still on IPv4

---

## Related Notes
- [[Logical Addressing IPv4]]
- [[ARP]]
- [[BOOTP and DHCP]]
