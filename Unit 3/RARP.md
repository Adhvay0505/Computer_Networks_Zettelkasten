---
tags: [unit-3, network-layer, address-mapping, rarp]
created: 2025-05-21
---

# RARP (Reverse Address Resolution Protocol)

> The reverse of [[ARP]]: **Maps MAC addresses to IP addresses**. A device knows its MAC but needs to discover its IP.

## The Problem RARP Solves

```
A diskless workstation boots up:
  ✓ I know my MAC (built-in hardware)
  ✗ I don't know my IP address

RARP asks: "Given my MAC, what is my IP?"
```

## How RARP Works

```
Diskless Client (MAC: AA:AA:AA:AA:AA:AA)
  wants to know its IP address
  
  Step 1: RARP Request (Broadcast)
  Client → Everyone: "My MAC is AA:AA:AA:AA:AA:AA, what is my IP?"
  
  Step 2: RARP Reply (Unicast)
  RARP Server → Client: "Your IP is 192.168.1.10"
```

## RARP Packet

> RARP uses the same packet format as [[ARP]] but with different **operation codes**:

| Field | ARP | RARP |
|-------|-----|------|
| Operation | 1 (Request), 2 (Reply) | 3 (Request), 4 (Reply) |

## Limitations of RARP

| Limitation | Explanation |
|-----------|-------------|
| **IP address only** | Cannot provide subnet mask, gateway, DNS |
| **Link-layer dependent** | Works only on the same physical network |
| **Manual configuration** | RARP table must be maintained manually |
| **No dynamic updates** | Client configuration is static |
| **Limited functionality** | No lease/renewal mechanism |

## RARP vs ARP

| Feature | [[ARP]] | RARP |
|---------|--------|------|
| **Maps** | IP → MAC | MAC → IP |
| **Who sends request** | Any device sending data | **Diskless client** at boot |
| **Who responds** | **Target device itself** | **RARP server** (not the target) |
| **Purpose** | Resolve address for communication | Discover own IP address |
| **Current use** | **Heavily used** | **Obsolete** (replaced by [[BOOTP and DHCP\|BOOTP/DHCP]]) |

## Why RARP Became Obsolete

> [[BOOTP and DHCP|BOOTP]] and [[BOOTP and DHCP|DHCP]] replaced RARP because they provide:
> - Full IP configuration (IP, mask, gateway, DNS)
> - Support for multiple subnets (via relay agents)
> - Dynamic allocation and lease management
> - Automatic configuration without server table maintenance

---

## Related Notes
- [[ARP]]
- [[BOOTP and DHCP]]
- [[Logical Addressing IPv4]]
