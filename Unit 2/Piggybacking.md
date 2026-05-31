---
tags: [unit-2, data-link-layer, piggybacking, flow-control]
created: 2025-05-21
---

# Piggybacking

> A technique where a data frame carries an **acknowledgment for the previously received frame** along with its own data — like two birds with one stone.

## The Problem Piggybacking Solves

```
Without Piggybacking:
A → B: [Data: Seq=1]
B → A: [ACK: Seq=1]
B → A: [Data: Seq=0]    ← separate ACK & data frames
A → B: [ACK: Seq=0]

With Piggybacking:
A → B: [Data: Seq=1]
B → A: [Data: Seq=0, Ack=1]  ← ACK carried WITH data
A → B: [Data: Seq=1, Ack=0]  ← ACK carried WITH data
```

## How It Works

```
Host A                            Host B
  │                                │
  ├── [Data:1, Ack:0] ───────────▶│ Data[1], ACK for A's previous data
  │                                │
  │◀── [Data:0, Ack:1] ───────────┤ Data[0], ACK for B's received data
  │                                │
  ├── [Data:1, Ack:0] ───────────▶│
  │                                │
```

## Advantages

| Benefit | Explanation |
|---------|-------------|
| **Efficiency** | Reduces the number of frames on the network |
| **Bandwidth** | No separate ACK frames needed |
| **Lower overhead** | Fewer headers/trailers transmitted |
| **Better utilization** | Less channel time wasted on control frames |

## Disadvantage

- **Waiting delay:** If B has no data to send, it must wait before sending the ACK (or send a separate ACK after timeout)
- **Solution:** Use a **timeout** — if no data frame to piggyback on within the timeout, send a separate ACK

## Piggybacking in [[Sliding Window Protocol]]

In sliding window, each data frame has both:
- **Sequence number** (seq) — for the data it carries
- **Acknowledgment number** (ack) — acknowledging received data

```
Frame format: [ Type | Seq | Ack | Data | CRC ]
                   │     │     │
                   │     │     └─ ACK for received frame
                   │     └─── Sequence number of this data
                   └───── Type: Data or ACK
```

---

## Related Notes
- [[Sliding Window Protocol]]
- [[Go-Back-N ARQ]]
- [[Selective Repeat ARQ]]
- [[Flow Control and Error Control]]
