---
tags: [unit-3, network-layer, routing, forwarding, delivery]
created: 2025-05-21
---

# Delivery, Forwarding, and Unicast Routing

> How packets actually get from source to destination across the Internet.

## Delivery Types

### 1. Direct Delivery
- Source and destination are on the **same physical network**
- No router needed — uses [[ARP]] to get MAC address
- **Example:** Two devices on same WiFi network

### 2. Indirect Delivery
- Source and destination are on **different networks**
- Packet must go through one or more routers
- **Example:** Sending email to a friend in another country

```
Direct:    A ────────── B  (same LAN)
Indirect:  A ── Router ── C  (different networks)
```

## Forwarding Techniques

| Technique | Description | Used In |
|-----------|-------------|---------|
| **Next-hop forwarding** | Router only knows next hop, not full path | IP routing |
| **Network-specific** | One entry for entire network prefix | Most routing tables |
| **Host-specific** | Separate entry for each host | Security, VPN |
| **Default routing** | Catch-all entry (0.0.0.0/0) | Stub networks |

## Unicast Routing Protocols

> Protocols that determine the **best path** from source to destination for unicast traffic.

### 1. RIP (Routing Information Protocol)

| Property | Value |
|----------|-------|
| Type | Distance Vector |
| Metric | Hop count (max 15) |
| Updates | Every 30 seconds |
| Full update | Yes (entire routing table) |
| Convergence | Slow |
| Standard | RFC 1058 |
| Port | UDP 520 |

**Algorithm:** [[Bellman-Ford]]

### 2. OSPF (Open Shortest Path First)

| Property | Value |
|----------|-------|
| Type | Link State |
| Metric | Cost (based on bandwidth) |
| Updates | When topology changes |
| Full update | No (only changes — LSA) |
| Convergence | Fast |
| Standard | RFC 2328 |
| Hierarchy | Areas (backbone + areas) |

**Algorithm:** [[Dijkstra's Algorithm]]

### 3. BGP (Border Gateway Protocol)

| Property | Value |
|----------|-------|
| Type | Path Vector |
| Metric | Path attributes (AS path, local pref, etc.) |
| Updates | Incremental updates |
| Convergence | Slow (but stable) |
| Standard | RFC 4271 |
| Used in | **Between** Autonomous Systems |
| Port | TCP 179 |

### Hierarchy

```
┌──────────────────────────────────┐
│      BGP (between ASes)          │
│  Inter-domain / Exterior Gateway │
├──────────────────────────────────┤
│       OSPF / RIP (within AS)     │
│  Intra-domain / Interior Gateway │
└──────────────────────────────────┘
```

## Routing Algorithm Comparison

| Feature | RIP | OSPF | BGP |
|---------|-----|------|-----|
| Type | Distance Vector | Link State | Path Vector |
| Metric | Hop count | Cost | Path attrs |
| Scope | Intra-AS | Intra-AS | Inter-AS |
| Convergence | Slow | Fast | Moderate |
| Scalability | Small networks | Enterprise | Internet-wide |
| V loops | Count-to-infinity | None (SPF) | Policy-based |

---

## Related Notes
- [[Forwarding and Routing]]
- [[Switching]]
- [[Logical Addressing IPv4]]
