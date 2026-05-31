---
tags: [unit-1, network-topologies, physical-layer]
created: 2025-05-21
---

# Network Topologies

> The physical or logical arrangement of devices (nodes) in a network.

## Types of Topologies

### 1. Bus Topology
```
    ┌───┐   ┌───┐   ┌───┐   ┌───┐
    │ A │   │ B │   │ C │   │ D │
    └─┬─┘   └─┬─┘   └─┬─┘   └─┬─┘
      └───────┴───────┴───────┘   ← Backbone cable
                 Terminator
```
- **Pros:** Cheap, easy to install, good for small networks
- **Cons:** Single point of failure (backbone fails → entire network down), limited cable length
- **Used in:** Early Ethernet (10Base2, 10Base5)

### 2. Star Topology
```
               ┌───┐
               │ A │
               └─┬─┘
                 │
    ┌───┐    ┌───┴───┐    ┌───┐
    │ B │────│ Hub/  │────│ C │
    └───┘    │ Switch│    └───┘
             └───┬───┘
                 │
               ┌─┴─┐
               │ D │
               └───┘
```
- **Pros:** Easy to manage, fault-tolerant (one cable fails → only that node affected)
- **Cons:** Hub/switch is single point of failure, more cabling
- **Used in:** Most modern LANs (Ethernet)

### 3. Ring Topology
```
    ┌───┐         ┌───┐
    │ A │─────────│ B │
    └─┬─┘         └─┬─┘
      │             │
      │             │
    ┌─┴─┐         ┌─┴─┐
    │ D │─────────│ C │
    └───┘         └───┘
```
- **Pros:** Predictable performance, no collisions
- **Cons:** Unidirectional → failure of one node breaks the ring (unless dual ring)
- **Used in:** Token Ring, FDDI (Fiber Distributed Data Interface)

### 4. Mesh Topology
```
    ┌───┐     ───     ┌───┐
    │ A │───────     ──│ B │
    └─┬─┘     ───     └─┬─┘
      │   ──     ──     │
      │     ────       │
    ┌─┴─┐     ───     ┌─┴─┐
    │ D │───────     ──│ C │
    └───┘     ───     └───┘
```
- **Full Mesh:** Every node connected to every other node
  - \# connections = n(n-1)/2 (for n nodes)
- **Partial Mesh:** Some nodes have multiple connections
- **Pros:** Extremely fault-tolerant, no traffic congestion
- **Cons:** Expensive, complex cabling

### 5. Tree (Hybrid) Topology
```
            ┌───────┐
            │ Root  │
            └───┬───┘
                │
        ┌───────┼───────┐
        │       │       │
    ┌───┴───┐ ┌─┴─┐ ┌───┴───┐
    │ Node  │ │ → ←─┤ Node  │
    └───────┘ └───┘ └───────┘
```
- Combination of star and bus topologies
- **Pros:** Scalable, hierarchical
- **Cons:** Root node is critical

## Comparison Table

| Feature | Bus | Star | Ring | Mesh |
|---------|-----|------|------|------|
| Cabling Cost | Low | Medium | Medium | Very High |
| Fault Tolerance | Low | High | Low (single ring) | Very High |
| Scalability | Low | High | Medium | Low |
| Performance | Degrades with nodes | Consistent | Consistent | Excellent |
| Installation | Easy | Easy | Moderate | Complex |

---

## Related Notes
- [[Data Communication Components]]
- [[Access Networks]]
- [[Physical Media]]
