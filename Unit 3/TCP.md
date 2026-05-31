---
tags: [unit-3, transport-layer, tcp]
created: 2025-05-21
---

# TCP (Transmission Control Protocol)

> A **connection-oriented**, **reliable** transport protocol. The backbone of most Internet applications (web, email, file transfer).

## TCP Characteristics

| Feature | Value |
|---------|-------|
| Connection | **Connection-oriented** (3-way handshake) |
| Reliability | **Reliable** (ACK + retransmission on timeout) |
| Ordering | **In-order delivery** (sequence numbers) |
| Flow control | **Sliding window** (receiver-advertised window) |
| Congestion control | **Yes** (AIMD, slow start, fast retransmit) |
| Header size | **20–60 bytes** (variable with options) |
| Data model | **Byte stream** (no message boundaries) |
| Duplex | **Full-duplex** (bidirectional data flow) |

## TCP Header (20 bytes minimum)

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
┌─────────────────────────────────────────────────────────────────┐
│          Source Port (16)        │      Dest Port (16)          │
├─────────────────────────────────────────────────────────────────┤
│                    Sequence Number (32)                         │
├─────────────────────────────────────────────────────────────────┤
│                 Acknowledgment Number (32)                      │
├────────────┬────┬───────────────┬───────────────────────────────┤
│ Data Offse │Rsv │ Flags (9)     │      Window Size (16)         │
│ (4)        │ (3)│               │                               │
├────────────┴────┴───────────────┼───────────────────────────────┤
│         Checksum (16)           │      Urgent Pointer (16)      │
├─────────────────────────────────┴───────────────────────────────┤
│                     Options (variable, 0-40 bytes)              │
├─────────────────────────────────────────────────────────────────┤
│                         DATA                                     │
└─────────────────────────────────────────────────────────────────┘
```

### Flags (9 bits)

| Flag | Name | Meaning |
|:----:|------|---------|
| **URG** | Urgent | Urgent pointer field is valid |
| **ACK** | Acknowledgment | ACK number field is valid |
| **PSH** | Push | Push data to application immediately |
| **RST** | Reset | Reset the connection |
| **SYN** | Synchronize | Initiate connection (1st step) |
| **FIN** | Finish | Terminate connection |

## Three-Way Handshake (Connection Establishment)

```
Client                              Server
  │                                    │
  │  1. SYN (seq=x)                    │
  ├───────────────────────────────────▶│
  │                                    │
  │  2. SYN+ACK (seq=y, ack=x+1)       │
  │◀───────────────────────────────────┤
  │                                    │
  │  3. ACK (seq=x+1, ack=y+1)         │
  ├───────────────────────────────────▶│
  │                                    │
  │  ─── Connection Established ───▶   │
```

**Why three-way?** To prevent old duplicate connection initiations from causing confusion (the "old SYN" problem).

## Connection Termination (Four-Way Handshake)

```
Client                              Server
  │                                    │
  │  1. FIN (seq=x)                    │
  ├───────────────────────────────────▶│   (Client half-closes)
  │                                    │
  │  2. ACK (ack=x+1)                  │
  │◀───────────────────────────────────┤
  │                                    │
  │  3. FIN (seq=y)                    │
  │◀───────────────────────────────────┤   (Server half-closes)
  │                                    │
  │  4. ACK (ack=y+1)                  │
  ├───────────────────────────────────▶│
  │                                    │
  │  ─── Connection Closed ───────▶    │
```

## TCP Flow Control (Sliding Window)

> Receiver advertises a **window size** — how much data it can accept.

```
Sender window:
◀───────────── W_s ───────────────▶
┌──────┬──────┬──────┬──────┬──────┬──────┐
│ Sent │ Sent │ Sent │ Can  │ Can  │ Can't│
│ ACK'd│ wait │ wait │ Send │ Send │ Send │
│      │ ACK  │ ACK  │      │      │      │
└──────┴──────┴──────┴──────┴──────┴──────┘
         ▲                        ▲
    Window slides           RWND (receiver
    as ACK arrives         advertised window)
```

**Receiver Window (rwnd) = how much buffer space receiver has left**

## TCP Sequence & ACK Numbers

- **Sequence number:** Byte position of first byte in segment
- **ACK number:** Next expected byte (cumulative ACK)

**Example:**
- Host A sends bytes 0–999 (seq=0)
- Host B sends ACK=1000 (meaning: "I received up to byte 999, expect byte 1000")

---

## Related Notes
- [[UDP]]
- [[SCTP]]
- [[Congestion Control]]
- [[Process to Process Communication]]
