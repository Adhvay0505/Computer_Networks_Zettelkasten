---
tags: [unit-2, data-link-layer, flow-control, arq]
created: 2025-05-21
---

# Go-Back-N ARQ

> A **sliding window** protocol where the sender can transmit multiple frames before waiting for ACK. On error, it **goes back N frames** and retransmits all from the error point.

## How It Works

```
Window size = 4, Sequence numbers = mod 8

Sender: [0│1│2│3│4│5│6│7]  → sends frames 0,1,2,3
          ▲    ▲
        N(S)  Window

Sender                           Receiver
  │                                │
  ├───Frame 0─────────────────────▶│ ACK 0
  ├───Frame 1─────────────────────▶│ ACK 1
  ├───Frame 2─X (corrupted)───────▶│ Error!
  ├───Frame 3─────────────────────▶│ Discarded (out of order)
  │                                │
  │ (Timer expires for Frame 2)    │
  │                                │
  ├───Frame 2 (retransmit)────────▶│
  ├───Frame 3 (retransmit)────────▶│
  │◀───ACK 3───────────────────────┤
  │                                │
```

## Key Characteristics

| Feature | Value |
|---------|-------|
| **Window size (sender)** | 1 < W_s ≤ 2^m − 1 |
| **Buffer (receiver)** | Always 1 frame (can't buffer out-of-order) |
| **Strategy on loss** | Retransmit all frames from lost one onward |
| **ACK type** | Cumulative ACK (ACK n = all up to n-1 received) |
| **Sequence numbers needed** | At least W_s + 1 |

## Sender Algorithm

```
while (true) {
    if (window not full) {
        send frame;
        start timer (if first frame in window);
    }
    if (ACK received) {
        advance window;
        restart timer;
    }
    if (timeout) {
        retransmit ALL frames in current window;
        restart timer;
    }
}
```

## Receiver Algorithm

```
while (true) {
    if (frame expected && frame error-free) {
        deliver to upper layer;
        send ACK;
        advance expected_seq_no;
    } else {
        discard frame (send ACK for last good frame);
    }
}
```

## Efficiency (Utilization)

> **For error-free case: U = W_s / (1 + 2a)** when W_s > 1+2a

Where:
- W_s = Sender window size
- a = T_p / T_t

**Key insight:** Maximum utilization = 1 (100%) when **W_s ≥ 1 + 2a** (pipeline full)

## Pros & Cons

| Pros | Cons |
|------|------|
| Simple receiver (no buffering needed) | **Wastes bandwidth** on retransmissions |
| Higher throughput than [[Stop and Wait Protocol|Stop-and-Wait]] | Bad for high error rates |
| Cumulative ACK is efficient | Receiver can't handle out-of-order frames |

## Numerical Problem

**Given:** Bandwidth = 1 Mbps, Frame size = 1000 bytes, Distance = 2000 km, Signal speed = 2×10^8 m/s, Window size = 7. Find utilization.

**Solution:**
- T_t = 8000/10^6 = 8 ms
- T_p = 2000×10^3/2×10^8 = 10 ms
- a = 10/8 = 1.25
- 1+2a = 1+2.5 = 3.5
- W_s = 7 ≥ 3.5 → **U = 1 (100%)** — pipe is always full!

---

## Related Notes
- [[Stop and Wait Protocol]]
- [[Selective Repeat ARQ]]
- [[Sliding Window Protocol]]
- [[Flow Control and Error Control]]
