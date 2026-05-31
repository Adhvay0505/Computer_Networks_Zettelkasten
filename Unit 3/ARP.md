---
tags: [unit-3, network-layer, address-mapping, arp]
created: 2025-05-21
---

# ARP (Address Resolution Protocol)

> **Maps IP addresses (logical) to MAC addresses (physical)** — so a device can actually send a frame on the local network. Without ARP, you can talk to "192.168.1.1" but you don't know which physical device that is.

## The Problem ARP Solves

```
You know:  Destination IP = 192.168.1.1
You need:  Destination MAC = ??

┌─────────────────────────────┐
│ "I know your IP, but what  │
│  is your MAC address?"     │
└─────────────────────────────┘
```

## How ARP Works

```
Host A (192.168.1.5, MAC: AA:AA:AA:AA:AA:AA)
  wants to send to Host B (192.168.1.10)
  
  Step 1: ARP Request (Broadcast)
  A → Everyone: "Who has 192.168.1.10? Tell AA:AA:AA:AA:AA:AA"
  
  Step 2: ARP Reply (Unicast)
  B → A: "192.168.1.10 is at BB:BB:BB:BB:BB:BB"
```

## ARP Packet Format

```
┌────────────────────────────────────────────────┐
│         ARP PACKET (28 bytes for IPv4)          │
├────────────────┬───────────────────────────────┤
│ Hardware Type  │ Protocol Type                 │
│ (1=Ethernet)   │ (0x0800=IPv4)                 │
├────────────────┼───────────────────────────────┤
│ HW Len(6)│Proto(4)│    Operation               │
│          │       │  (1=Request, 2=Reply)        │
├────────────────┴───────────────────────────────┤
│ Sender MAC Address (6 bytes)                    │
├────────────────────────────────────────────────┤
│ Sender IP Address (4 bytes)                     │
├────────────────────────────────────────────────┤
│ Target MAC Address (4 bytes for request)        │
├────────────────────────────────────────────────┤
│ Target IP Address (4 bytes)                     │
└────────────────────────────────────────────────┘
```

## ARP Cache

> Devices maintain a **cache** of IP→MAC mappings to avoid broadcasting for every packet.

```
> arp -a
Interface: 192.168.1.5
  192.168.1.1     aa-bb-cc-dd-ee-ff     dynamic
  192.168.1.10    bb-cc-dd-ee-ff-aa     dynamic
  192.168.1.100   cc-dd-ee-ff-aa-bb     static
```

| Entry Type | Lifetime | Set by |
|-----------|----------|--------|
| **Dynamic** | 2–20 minutes | ARP request/reply |
| **Static** | Permanent (until reboot) | Administrator |
| **Invalid** | ~1 minute | Failed resolution |

## Proxy ARP

> When a router answers ARP requests on behalf of another device (bridging two subnets together).

```
Host A (192.168.1.5) wants to reach Host B (192.168.2.10)
Host A broadcasts ARP request → Router answers with its own MAC
Router forwards packets to actual Host B
```

## Gratuitous ARP

> A host broadcasts an ARP reply **without being asked** — used to:
> - Announce IP address change
> - Check for duplicate IP (before using an address)
> - Update ARP caches of other devices

---

## Related Notes
- [[RARP]]
- [[BOOTP and DHCP]]
- [[Logical Addressing IPv4]]
