---
tags: [unit-2, data-link-layer, flow-control, error-control]
created: 2025-05-21
---

# Flow Control and Error Control

> Mechanisms to ensure reliable data transmission between sender and receiver.

## Flow Control

> Prevents a **fast sender** from overwhelming a **slow receiver**.

### Why Flow Control is Needed
```
Sender (Fast) ───▶▶▶▶▶───▶ Receiver (Slow)
                    ↑
              Buffer overflow!
```

### Flow Control Techniques

| Technique | Mechanism | Used In |
|-----------|-----------|---------|
| Stop-and-Wait | Send 1 frame → wait for ACK | [[Stop and Wait Protocol]] |
| Sliding Window | Send multiple frames → adjust window size | [[Sliding Window Protocol]] |
| Credit-based | Receiver grants credits to sender | ATM, SCTP |

## Error Control

> Detecting and recovering from lost or damaged frames.

### Types of Errors Handled
1. **Damaged frame** — bits corrupted in transmission
2. **Lost frame** — frame never arrives at receiver
3. **Lost ACK** — acknowledgment is lost
4. **Damaged ACK** — acknowledgment is corrupted

### Error Control Mechanisms

### 1. Automatic Repeat reQuest (ARQ)
- **Basic idea:** Timeout + Retransmission
- **Three types:**
  - [[Stop and Wait Protocol|Stop-and-Wait ARQ]]
  - [[Go-Back-N ARQ]]
  - [[Selective Repeat ARQ]]

### 2. Timer Management
- Sender starts a timer when sending a frame
- If no ACK received before timeout → retransmit
- **Timeout value:** Must be longer than typical RTT (Round Trip Time)

### 3. Sequence Numbers
- Each frame has a sequence number (modulo m)
- Used to detect duplicates and out-of-order frames

## Combined Framework

```
                FLOW CONTROL & ERROR CONTROL
                         │
            ┌────────────┴────────────┐
            ▼                         ▼
      Flow Control              Error Control
  (Prevent overflow)          (Recover from loss)
            │                         │
    ┌───────┴───────┐        ┌────────┴────────┐
    ▼               ▼        ▼                 ▼
Stop-and-Wait   Sliding    Stop-and-Wait    Go-Back-N
                Window       ARQ             ARQ
                                        Selective
                                        Repeat ARQ
```

## Performance Metrics

- **Throughput:** Number of successful frames delivered per unit time
- **Utilization (U):** Fraction of time the sender is actually transmitting
- **Efficiency:** Useful data bits / Total bits transmitted

---

## Related Notes
- [[Stop and Wait Protocol]]
- [[Go-Back-N ARQ]]
- [[Selective Repeat ARQ]]
- [[Sliding Window Protocol]]
- [[Piggybacking]]
