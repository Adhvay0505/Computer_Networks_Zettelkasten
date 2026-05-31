---
tags: [unit-3, transport-layer, tcp, congestion-control]
created: 2025-05-21
---

# Congestion Control

> **Congestion** occurs when too many packets are in the network, causing performance degradation. TCP uses several algorithms to detect and respond to congestion.

## Congestion vs Flow Control

| Aspect | Flow Control | Congestion Control |
|--------|-------------|-------------------|
| **Scope** | Receiver ↔ Sender (end-to-end) | Network (all routers/switches) |
| **Problem** | Receiver too slow | Network too loaded |
| **Controlled by** | Receiver's advertised window (rwnd) | Sender's congestion window (cwnd) |
| **TCP window** | min(rwnd, cwnd) = actual window |

## TCP Congestion Control Algorithms

TCP uses **additive increase, multiplicative decrease (AIMD)**:

```
Window Size
    │
 16 │            ┌─────────────┐
    │           ╱│            ╱│
 12 │         ╱  │          ╱  │
    │       ╱    │   Loss!╱    │  ← Multiplicative Decrease
  8 │     ╱      ├───────      │    (cut window in half)
    │   ╱       │↓             │
  4 │ ╱         │              │
    │╱          │              │
  0 └───────────┴──────────────▶ Time
```

### 1. Slow Start

```
cwnd starts at 1 MSS (Maximum Segment Size)
Doubles every RTT (exponential growth) until:
- ssthresh (slow start threshold) reached → Congestion Avoidance
- Packet loss detected → Set ssthresh = cwnd/2, cwnd = 1

Window
   │
 16 │                  ┌──
   │               ┌──┘
 8 │            ┌──┘
   │         ┌──┘
 4 │      ┌──┘
   │   ┌──┘
 2 │───┘
   │
   └──────────────────── RTT
   Exponential growth
```

### 2. Congestion Avoidance

```
After reaching ssthresh:
cwnd increases linearly (Additive Increase):
  cwnd += 1 MSS per RTT
  (or increase by 1/cwnd for each ACK received)

On triple duplicate ACK (3 DUPACKs):
  - Set ssthresh = cwnd/2
  - cwnd = ssthresh + 3
  - Enter Fast Recovery
```

### 3. Fast Retransmit

```
Sender sends segments 1, 2, 3, 4, 5
  Segment 3 is lost!
Receiver sends ACK 2, ACK 2, ACK 2 (duplicate)
After 3 DUPACKs → sender retransmits segment 3 immediately
  (without waiting for timeout!)
```

### 4. Fast Recovery

```
After Fast Retransmit:
  cwnd = ssthresh (half of original)
  Continue Congestion Avoidance (linear increase)
```

## TCP Tahoe vs Reno vs NewReno

| Version | Loss Detection | Behavior |
|---------|---------------|----------|
| **Tahoe** | 3 DUPACK + timeout | cwnd = 1 **Slow Start** |
| **Reno** | 3 DUPACK | cwnd = cwnd/2 **Fast Recovery** |
| **NewReno** | 3 DUPACK | Improved Fast Recovery (handles multiple losses) |
| **CUBIC** | Optimized for high-BDP networks | Linux default |

## TCP State Diagram

```
                    ┌───────────┐
                    │  Slow     │
                    │  Start    │
                    └─────┬─────┘
                          │ cwnd ≥ ssthresh
                          ▼
                    ┌───────────┐
         ┌─────────▶│Congestion │◀──────────────────┐
         │          │ Avoidance │                    │
         │          └─────┬─────┘                    │
         │                │ 3 DUPACKs                │
         │                ▼                          │
         │          ┌───────────┐                    │
         │          │   Fast    │                    │
         └──────────│ Recovery  │────────────────────┘
                    └───────────┘  Partial ACK → Fast Recovery
                    
Timeout → Slow Start (cwnd = 1)
```

## Key Formulas

| Parameter | Formula |
|-----------|---------|
| **Throughput (steady)** | ≈ (MSS × √(3/2)) / (RTT × √p) where p = loss rate |
| **Slow Start** | cwnd doubles every RTT |
| **AIMD** | +1 per RTT, ÷2 on loss |
| **Max window size** | W_max = min(rwnd, cwnd) |

---

## Related Notes
- [[TCP]]
- [[Quality of Service]]
- [[Leaky Bucket and Token Bucket]]
