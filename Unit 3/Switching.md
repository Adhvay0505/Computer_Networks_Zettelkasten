---
tags: [unit-3, network-layer, switching]
created: 2025-05-21
---

# Switching — Network Layer

> The [[Network Layer]] is responsible for moving packets from source to destination across multiple networks (internetwork). **Switching** refers to how packets travel through intermediate nodes.

## Types of Switching at Network Layer

### 1. Datagram Switching (Connectionless)
See [[Packet Switching]] for details.

- **Each packet** is routed independently
- No setup phase
- Packets may take different paths
- **Used by:** IP (Internet Protocol)

```
Packet 1: A → R1 → R3 → R5 → B
Packet 2: A → R1 → R2 → R4 → B
Packet 3: A → R1 → R3 → R4 → B
```

### 2. Virtual Circuit Switching (Connection-Oriented)
- Path established **before** data transfer
- All packets follow same path
- Requires setup and teardown phases
- **Used by:** ATM, MPLS, Frame Relay

```
Setup:  A → R1 → R2 → R4 → B  (VC established)
Data:   A → R1 → R2 → R4 → B  (all use same path)
Teardown: A → R1 → R2 → R4 → B (release resources)
```

## Comparison

| Feature | Datagram | Virtual Circuit |
|---------|----------|----------------|
| Connection setup | Not needed | Required |
| State in routers | No per-flow state | Yes (VC tables) |
| Routing decision | Per packet | Per session (at setup) |
| Addressing | Destination address in every packet | VC number in every packet |
| Fault tolerance | High (reroute around failure) | Low (VC must be re-established) |
| Ordering | Not guaranteed | Guaranteed |
| Delay variation | High | Low |

## Switching Fabrics in Routers

```
┌─────────────────────────────────────┐
│          ROUTER ARCHITECTURE        │
├─────────────────────────────────────┤
│                                     │
│  Input   ───┐               ┌───    │
│  Ports      │   Switching   │       │
│             ├── Fabric ─────┤       │
│  Output     │               │       │
│  Ports   ───┘               └───    │
│                                     │
└─────────────────────────────────────┘
```

### Switching Fabric Types
1. **Memory-based** — Packet copied to memory, processed by CPU (slow)
2. **Bus-based** — Shared bus (medium speed)
3. **Crossbar/Interconnection** — Dedicated paths (high speed, used in modern routers)

---

## Related Notes
- [[Packet Switching]]
- [[Circuit Switching]]
- [[Forwarding and Routing]]
- [[Delivery Forwarding and Unicast Routing]]
