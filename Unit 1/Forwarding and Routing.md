---
tags: [unit-1, network-layer, routing, forwarding]
created: 2025-05-21
---

# Forwarding and Routing

> Two fundamental functions of the **Network Layer**. Often confused — understand the distinction.

## Forwarding vs Routing

| Aspect | Forwarding | Routing |
|--------|-----------|---------|
| **Definition** | Moving a packet from router's input to output | Determining the path a packet should take |
| **Scope** | Per-packet (local action) | Network-wide (global decision) |
| **Data structure** | Forwarding table (FIB) | Routing table (RIB) |
| **Time scale** | Nanoseconds (hardware) | Seconds–minutes (software) |
| **Mechanism** | Table lookup, switching fabric | Routing algorithms/protocols |

```
                    ┌─────────┐
          Packet ──▶│  Router │──▶ Packet (forwarded to next hop)
                    └────┬────┘
                         │
              ┌──────────┴──────────┐
              │     Routing          │
              │  (RIP, OSPF, BGP)    │
              │  builds the table    │
              └─────────────────────┘
```

## Forwarding Table

A simplified forwarding table:

| Destination Network | Next Hop | Output Interface |
|--------------------|----------|------------------|
| 192.168.1.0/24 | Direct | eth0 |
| 10.0.0.0/8 | 192.168.1.1 | eth0 |
| 172.16.0.0/16 | 10.0.0.1 | eth1 |
| 0.0.0.0/0 | 192.168.1.254 | eth0 (default) |

**Key:** The **default route** (0.0.0.0/0) is used when no specific match is found.

## Routing Algorithms (Overview)

### 1. Link State (e.g., OSPF)
- Router knows **complete network topology** using flooding
- Uses **Dijkstra's algorithm** to find shortest path
- **Pros:** Converges quickly, loop-free
- **Cons:** High memory/CPU usage, flooding overhead

### 2. Distance Vector (e.g., RIP)
- Routers know only **distance to destination** via neighbors
- Uses **Bellman-Ford algorithm**
- **Pros:** Simple, low overhead
- **Cons:** Slow convergence, count-to-infinity problem

---

## Key Formulas

- **Hop count:** Number of routers traversed
- **Metric in RIP:** Hop count (max 15 hops)
- **Metric in OSPF:** Cost (based on link bandwidth)
- **Metric in BGP:** Path attributes (AS path, local preference, etc.)

---

## Related Notes
- [[Packet Switching]]
- [[Packet Delay and Loss]]
- [[Delivery Forwarding and Unicast Routing]]
