---
tags: [unit-2, data-link-layer, sliding-window, flow-control]
created: 2025-05-21
---

# Sliding Window Protocol

> A **generalized flow control** mechanism that allows multiple frames to be in transit simultaneously. The sender and receiver maintain "windows" of sequence numbers.

## Core Concept

```
Sender's view of sequence numbers:

...│ 0 │ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │ 7 │ 0 │ 1 │...
        ▲               ▲
     Sent &       Can send
     ACKed        (window)

Window "slides" forward as ACKs arrive:

...│ 0 │ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │ 7 │ 0 │ 1 │...
              ▲               ▲
           Sent &           Can send
           ACKed            (window moved)
```

## Window Structure

```
┌─────────────────────────────────────────┐
│           SENDER WINDOW                  │
├──────────┬──────────┬────────────────────┤
│  Sent &  │   Sent   │  Can be sent      │
│  ACKed   │ (no ACK) │  (window space)   │
├──────────┴──────────┴────────────────────┤
│            ◀── W_s ──▶                   │
└──────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│          RECEIVER WINDOW                 │
├────────────┬──────────┬──────────────────┤
│  Received  │  Can     │  Cannot accept   │
│  (Deliver) │  accept  │  (out of window) │
├────────────┴──────────┴──────────────────┤
│               ◀── W_r ──▶                │
└──────────────────────────────────────────┘
```

## Window Size Rules

| Protocol | Sender Window (W_s) | Receiver Window (W_r) | Seq # Space |
|----------|-------------------|--------------------|-------------|
| [[Stop and Wait Protocol\|Stop-and-Wait]] | 1 | 1 | mod 2 |
| [[Go-Back-N ARQ]] | 1 to 2^m − 1 | 1 | mod (2^m) |
| [[Selective Repeat ARQ]] | ≤ 2^(m-1) | = W_s | mod (2^m) |

## Key Parameters

- **m** = number of bits for sequence number
- **Sequence number space** = 0 to 2^m − 1
- **W_s** = Sender window size (maximum outstanding frames)
- **W_r** = Receiver window size

## Sliding Window Efficiency

> **Maximum throughput = W_s × Frame_Size / (T_t + 2T_p)**

For optimum performance:
- **W_s ≥ 1 + 2a** (where a = T_p / T_t) → 100% utilization
- **Bandwidth-Delay Product:** BDP = R × 2T_p (bits in flight)

## Piggybacking

> When both sides need to send data, ACKs are "piggybacked" onto data frames instead of sending separate ACK frames.

See [[Piggybacking]] for details.

## Numerical Example

**Given:** 100 Mbps link, 1000 km distance, frame = 1250 bytes, window size = 10

**Find:** Throughput

**Solution:**
- T_t = 1250×8 / 100×10^6 = 100 μs
- T_p = 1000×10^3 / 2×10^8 = 5000 μs
- a = 5000/100 = 50
- 1+2a = 101
- W_s = 10 < 101 → Not fully pipelined
- U = W_s / (1+2a) = 10/101 = 9.9%
- Throughput = 9.9 Mbps

---

## Related Notes
- [[Go-Back-N ARQ]]
- [[Selective Repeat ARQ]]
- [[Stop and Wait Protocol]]
- [[Piggybacking]]
- [[Flow Control and Error Control]]
