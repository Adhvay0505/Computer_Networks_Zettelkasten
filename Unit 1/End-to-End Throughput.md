---
tags: [unit-1, performance, throughput]
created: 2025-05-21
---

# End-to-End Throughput

> **Throughput** = rate (bits/sec) at which data is successfully delivered from source to destination.

## Definition

- **Throughput ≠ Bandwidth**
  - Bandwidth = maximum possible rate
  - Throughput = actual achieved rate

## Bottleneck Link

> The **bottleneck link** is the link with the **lowest capacity** along the end-to-end path.

```
Source → [1 Gbps] → Router → [10 Mbps] → Router → [100 Mbps] → Dest.
                           ↑
                      BOTTLENECK (10 Mbps)
```

The end-to-end throughput **cannot exceed** the bottleneck link's capacity.

> **Throughput = min(R₁, R₂, R₃, ..., Rₙ)**
> Where Rᵢ = capacity of the i-th link in the path

## Example Calculation

**Scenario:** A file of size F = 10 MB is transferred over a network path:
- Link 1: 100 Mbps
- Link 2: 50 Mbps (bottleneck)
- Link 3: 1 Gbps

**Throughput:** min(100, 50, 1000) = **50 Mbps**

**Transfer time:** F / Throughput = 10 × 8 × 10⁶ / 50 × 10⁶ = **1.6 seconds**

## Throughput vs Bandwidth vs Goodput

| Term | Definition |
|------|-----------|
| **Bandwidth** | Maximum theoretical capacity of a link |
| **Throughput** | Actual data transfer rate achieved |
| **Goodput** | Useful data throughput (excludes headers/retransmissions) |

## Factors Affecting Throughput
- Bottleneck link capacity
- Number of competing flows
- Protocol overhead (TCP ACKs, headers)
- Packet loss and retransmissions
- Window size (in TCP)

---

## Related Notes
- [[Packet Delay and Loss]]
- [[Packet Switching]]
- [[Congestion Control]]
