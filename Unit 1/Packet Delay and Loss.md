---
tags: [unit-1, performance, delay, packet-loss]
created: 2025-05-21
---

# Packet Delay and Loss

## The Four Sources of Delay

```
                          ◀─────── Nodal Delay ────────▶
┌─────────┐  ┌─────────┐  ┌────────────┐  ┌──────────────┐
│Proc.    │  │Queuing  │  │Transmission│  │Propagation   │
│Delay    │  │Delay    │  │Delay       │  │Delay         │
└─────────┘  └─────────┘  └────────────┘  └──────────────┘
    ▼            ▼              ▼               ▼
  Check      Wait in         Push bits     Travel through
  errors     buffer         onto link        the wire
```

### 1. Processing Delay (d_proc)
- Time to examine packet header, check bit errors, determine output link
- Typically **microseconds** — negligible for most calculations

### 2. Queuing Delay (d_queue)
- Time waiting in the router's buffer before transmission
- **Variable** — depends on congestion level
- **Critical:** When traffic intensity > 1, queue grows without bound → **packet loss**

### 3. Transmission Delay (d_trans)
- Time to push all packet **bits onto the link**
- **Formula:** d_trans = L / R
  - L = Packet length (bits)
  - R = Link bandwidth (bps)
- **Example:** 10,000 bit packet on 1 Mbps link → 10 ms

### 4. Propagation Delay (d_prop)
- Time for the signal to **travel through the medium**
- **Formula:** d_prop = d / s
  - d = Distance (meters)
  - s = Speed of signal (~2×10^8 m/s in copper/fiber)
- **Example:** 1000 km fiber → 5 ms

## Total Nodal Delay

> **d_nodal = d_proc + d_queue + d_trans + d_prop**

## Traffic Intensity & Queuing Delay

> **Traffic Intensity = (L × a) / R**
> - L = packet length
> - a = average packet arrival rate
> - R = link bandwidth

| Traffic Intensity | Queuing Behavior |
|-------------------|------------------|
| ≈ 0 | Very small delay |
| → 1 | Delay grows rapidly |
| > 1 | Infinite delay → **packet loss** |

## Packet Loss

```
    ┌────────────────┐
    │    Router      │
    │ ┌─────┐ ┌───┐ │
    │ │ buf │ │ ← ──▶ overflow → packet dropped
    │ └─────┘ └───┘ │
    └────────────────┘
```

- When buffer is full, arriving packets are **dropped**
- Lost packets may be **retransmitted** by higher layers (TCP)

## Delay Types Summary (Numerical Problem)

**Problem:** Send a 1500-byte packet over a 1000 km link at 10 Mbps. Speed of signal = 2×10^8 m/s. Find total delay (neglect proc & queue).

**Solution:**
- L = 1500 bytes × 8 = 12,000 bits
- d_trans = 12,000 / 10×10^6 = **1.2 ms**
- d_prop = 1000×10^3 / 2×10^8 = **5 ms**
- **Total = 6.2 ms**

---

## Related Notes
- [[End-to-End Throughput]]
- [[Packet Switching]]
- [[Forwarding and Routing]]
