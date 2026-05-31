---
tags: [unit-3, network-layer, ipv4, addressing]
created: 2025-05-21
---

# Logical Addressing — IPv4

> Every device on the Internet needs a **unique logical address** (IP address). IPv4 uses 32-bit addresses, written in **dotted decimal** notation.

## IPv4 Address Format

> **32 bits** → 4 octets (bytes) → **Dotted Decimal**: `192.168.1.1`

```
Binary:   11000000.10101000.00000001.00000001
Decimal:  192    .168     .1       .1
Hex:      C0     .A8     .01      .01
```

**Total IPv4 Address Space:** 2^32 = 4,294,967,296 (~4.3 billion)

## Classful Addressing (Legacy)

| Class | First Bits | Range | Net/Parts | Networks | Hosts/Network | Usage |
|-------|-----------|-------|-----------|----------|---------------|-------|
| **A** | 0 | 0.0.0.0 – 127.255.255.255 | N.H.H.H | 128 | 16,777,214 | Large orgs |
| **B** | 10 | 128.0.0.0 – 191.255.255.255 | N.N.H.H | 16,384 | 65,534 | Medium orgs |
| **C** | 110 | 192.0.0.0 – 223.255.255.255 | N.N.N.H | 2,097,152 | 254 | Small orgs |
| **D** | 1110 | 224.0.0.0 – 239.255.255.255 | Multicast | — | — | Multicast |
| **E** | 1111 | 240.0.0.0 – 255.255.255.255 | Reserved | — | — | Experimental |

**Problem:** Wastes addresses (Class A too large, Class C too small)

## Classless Addressing (CIDR)

> **CIDR** = Classless Inter-Domain Routing  
> Notation: `192.168.1.0/24` (first 24 bits = network prefix)

**Format:** A.B.C.D / n (n = number of network prefix bits)

```
192.168.1.0/24:
  - Network prefix: 192.168.1 (24 bits)
  - Host portion: last 8 bits
  - Hosts: 2^8 - 2 = 254 usable addresses
```

## Subnetting

> Dividing a network into smaller subnetworks.

**Example:** 192.168.1.0/24 → 4 subnets (borrow 2 host bits)
```
Original:  192.168.1.0/24  → 192.168.1.0 – 192.168.1.255
Subnet 0:  192.168.1.0/26  → 192.168.1.0 – 192.168.1.63
Subnet 1:  192.168.1.64/26 → 192.168.1.64 – 192.168.1.127
Subnet 2:  192.168.1.128/26→ 192.168.1.128 – 192.168.1.191
Subnet 3:  192.168.1.192/26→ 192.168.1.192 – 192.168.1.255
```

## Special IP Addresses

| Address | Purpose |
|---------|---------|
| 0.0.0.0/8 | "This network" (default route) |
| 127.0.0.0/8 | Loopback (localhost) |
| 10.0.0.0/8 | Private (Class A) |
| 172.16.0.0/12 | Private (Class B) |
| 192.168.0.0/16 | Private (Class C) |
| 255.255.255.255 | Limited broadcast |
| 169.254.0.0/16 | Link-local (APIPA) |

## NAT (Network Address Translation)

> Maps **private IPs** (in internal network) to **one public IP** (at router).

```
Private: 192.168.1.5:55000  ─┐
Private: 192.168.1.6:55001  ─┤── Router (NAT) ──▶ Public: 203.0.113.1:50000
Private: 192.168.1.7:55002  ─┘
```

**NAT Table:**
| Private | Public |
|---------|--------|
| 192.168.1.5:55000 | 203.0.113.1:50000 |
| 192.168.1.6:55001 | 203.0.113.1:50001 |

---

## Related Notes
- [[IPv6]]
- [[ARP]]
- [[BOOTP and DHCP]]
- [[Delivery Forwarding and Unicast Routing]]
