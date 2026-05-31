---
tags: [unit-2, data-link-layer, flow-control, arq]
created: 2025-05-21
---

# Selective Repeat ARQ

> A sliding window protocol where only **lost/corrupted frames** are retransmitted, not the entire window. Receiver can buffer out-of-order frames.

## How It Works

```
Window size = 4, Sequence numbers = mod 8

Sender                           Receiver
  │                                │
  ├───Frame 0─────────────────────▶│ ✓ Buffered
  ├───Frame 1─────────────────────▶│ ✓ Buffered
  ├───Frame 2─X (corrupted)───────▶│ ✗ Lost!
  ├───Frame 3─────────────────────▶│ ✓ Buffered (out of order)
  │                                │
  │ (Timer expires for Frame 2)    │
  │                                │
  ├───Frame 2 (ONLY THIS!)────────▶│ ✓ Received
  │                                │ ✓ Frames 0,1,2,3 now in order
  │◀───ACK 3───────────────────────┤ ✓ Deliver all 4 to upper layer
  │                                │ Advance window
```

## Key Characteristics

| Feature | Value |
|---------|-------|
| **Window size (sender)** | W_s ≤ 2^(m-1) |
| **Window size (receiver)** | W_r = W_s |
| **Buffer (receiver)** | Can buffer out-of-order frames |
| **Strategy on loss** | Retransmit **only** the lost frame |
| **ACK type** | Individual ACK (NAK for missing frame) |
| **Sequence numbers needed** | At least 2 × W_s |

## Why W_s ≤ 2^(m-1)?

> To avoid ambiguity between old and new frames when sequence numbers wrap around.

**Example:** m = 3 (seq no: 0-7). If W_s = 5 > 4, ACK loss can cause confusion between old and new frames with same seq number.

## Sender Algorithm

```
while (true) {
    if (window not full) {
        send frame;
        start individual timer;
    }
    if (ACK received) {
        mark frame as ACKed;
        advance window if possible;
    }
    if (NAK received) {
        retransmit ONLY that specific frame;
    }
    if (timer expires for a frame) {
        retransmit ONLY that frame;
        restart timer;
    }
}
```

## Receiver Algorithm

```
while (true) {
    if (frame in window && error-free) {
        if (frame is expected) {
            deliver sequentially buffered frames to upper layer;
        } else {
            buffer it (out-of-order);
            send NAK for missing frame;
        }
        send ACK;
    }
}
```

## Comparison: Go-Back-N vs Selective Repeat

| Feature | [[Go-Back-N ARQ]] | Selective Repeat ARQ |
|---------|------------------|---------------------|
| Retransmission | All from lost frame | Only lost frame |
| Receiver buffer | None (discard out-of-order) | Full window size |
| ACK type | Cumulative | Individual |
| NAK | Not needed | Used |
| Efficiency (error-prone) | Lower | Higher |
| Complexity | Simple sender, very simple receiver | More complex both sides |
| Window limit | W_s ≤ 2^m − 1 | W_s ≤ 2^(m-1) |

## Pros & Cons

| Pros | Cons |
|------|------|
| Much better **bandwidth utilization** in high error rate | More complex buffer management |
| Only retransmits damaged frames | Receiver needs full window buffer |
| Efficient for satellite links | Larger sequence number space needed |

---

## Related Notes
- [[Stop and Wait Protocol]]
- [[Go-Back-N ARQ]]
- [[Sliding Window Protocol]]
- [[Flow Control and Error Control]]
