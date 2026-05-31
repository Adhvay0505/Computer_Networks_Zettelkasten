---
tags: [unit-2, data-link-layer, flow-control, stop-and-wait]
created: 2025-05-21
---

# Stop and Wait Protocol

> The simplest flow control protocol: send one frame, wait for acknowledgment, then send the next.

## How It Works

```
Sender                             Receiver
  │                                   │
  ├─────── Frame 0 ──────────────────▶│
  │                                   ├── Process frame
  │                                   │   Send ACK
  │◀─────────── ACK 0 ───────────────┤
  │                                   │
  │─────── Frame 1 ──────────────────▶│
  │                                   ├── Process frame
  │                                   │   Send ACK
  │◀─────────── ACK 1 ───────────────┤
  │                                   │
  │─────── Frame 0 ──────────────────▶│
  │              ...                  │
```

## Three Variants

### 1. Stop-and-Wait (No Error Control)
- Simplest: send → wait for empty buffer → send next
- **Assumes** error-free channel

### 2. Stop-and-Wait ARQ (Automatic Repeat reQuest)
- Adds **error control** to basic Stop-and-Wait
- Uses **timeout** and **retransmission**

### 3. Stop-and-Wait with Sequence Numbers
- Sequence number (0 or 1) to handle **duplicate frames** from lost ACKs
- 1-bit sequence number (mod 2) is sufficient

## Handling Error Cases

```
Case 1: Damaged Frame                       Case 2: Lost ACK
Sender         Receiver                     Sender         Receiver
  │               │                           │               │
  ├──X (corrupted)│                           ├──Frame 0──────▶│
  │ (Timeout)     │                           │               │
  ├──Frame 0──────▶│ (RTO expires)            │   (Timeout)   │
  │  (retransmit)  │                           ├──Frame 0──────▶│
  │◀────ACK────────┤                           │  (retransmit)  │
  │               │                           │   [Duplicate]  │
```

## Efficiency (Utilization) Formula

> **U = 1 / (1 + 2a)**

Where:
- **a = T_p / T_t** (propagation delay / transmission time)
- **T_p** = Propagation delay = Distance / Speed of signal
- **T_t** = Transmission time = Frame size / Bandwidth

### Derivation
```
Total cycle time = T_t + 2×T_p + T_proc (T_proc ≈ 0)
Utilization = T_t / (T_t + 2×T_p) = 1 / (1 + 2T_p/T_t) = 1 / (1 + 2a)
```

### Numerical Problem
**Given:** 1 Mbps link, distance = 2000 km, frame size = 1000 bytes, signal speed = 2×10^8 m/s. Find efficiency.

**Solution:**
- T_t = (1000×8) / 10^6 = 8 ms
- T_p = 2000×10^3 / 2×10^8 = 10 ms
- a = 10/8 = 1.25
- U = 1 / (1 + 2×1.25) = 1/3.5 = **28.6%**

**Problem:** At 1 Gbps over 2000 km → a = 1.25×10^3 = 1250 → U ≈ 0.04%!  
**This is why Stop-and-Wait is terrible for high-speed long-distance links.**

## Advantages & Disadvantages

| Pros | Cons |
|------|------|
| Very simple to implement | Very **low utilization** on long/fast links |
| Only 1-bit sequence number needed | Inefficient for high bandwidth-delay product |
| Minimal buffer requirement | Only one frame in flight at a time |

---

## Related Notes
- [[Go-Back-N ARQ]]
- [[Selective Repeat ARQ]]
- [[Sliding Window Protocol]]
- [[Flow Control and Error Control]]
