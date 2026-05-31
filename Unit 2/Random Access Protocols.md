---
tags: [unit-2, mac-sublayer, multiple-access, random-access]
created: 2025-05-21
---

# Random Access Protocols

> In **random access** (or contention-based) protocols, no single station controls who transmits. Any station can transmit whenever it has data, leading to possible **collisions**.

## The Basic Problem

```
Time: ──▶
Stations: A, B, C sharing same channel

A: ──[Data]──────────────────────────
B: ────────[Data]────────────────────
C: ──[Data]─────────[Data]───────────
      ↑ Collision!     ↑ No collision
```

## Types of Random Access Protocols

```
                RANDOM ACCESS
                      │
        ┌─────────────┼─────────────┐
        ▼             ▼             ▼
   ┌─────────┐  ┌───────────┐  ┌────────┐
   │ ALOHA   │  │ CSMA      │  │ CSMA/  │
   ├─────────┤  ├───────────┤  │ CD &   │
   │• Pure   │  │• 1-persist│  │ CSMA/  │
   │• Slotted│  │• Non-pers │  │ CA     │
   └─────────┘  │• p-persist│  └────────┘
                └───────────┘
```

## The Protocols

### 1. [[Pure ALOHA]]
- Transmit whenever you have data
- If collision → wait random time → retransmit
- **Max throughput:** 18.4%

### 2. [[Slotted ALOHA]]
- Transmit only at slot boundaries
- Less vulnerable time → better throughput
- **Max throughput:** 36.8%

### 3. CSMA (Carrier Sense Multiple Access)
- **Listen before talking!** Check if channel is idle before transmitting
- **Variants:**
  - **1-persistent:** Listen, if busy keep listening → transmit as soon as idle
  - **Non-persistent:** Listen, if busy wait random time then try again
  - **p-persistent:** Listen, if idle transmit with probability p; defer with probability (1-p)

### 4. [[CSMA CD]] (Collision Detection)
- **Listen while talking!** Detect collisions as they happen
- Stop transmission immediately on collision → jam signal → backoff
- **Used in:** Ethernet (wired LANs)

### 5. [[CSMA CA]] (Collision Avoidance)
- Avoid collisions rather than detect them
- Uses RTS/CTS handshake
- **Used in:** WiFi (wireless LANs)

## Comparison

| Protocol | Listen Before Talk? | Listen While Talk? | Throughput | Use Case |
|----------|:---:|:---:|:----------:|----------|
| Pure ALOHA | No | No | ~18% | Early radio, satellite |
| Slotted ALOHA | No | No | ~37% | Satellite |
| CSMA (1-persistent) | Yes | No | ~53% | Simple LANs |
| CSMA (non-persistent) | Yes | No | ~65% | Low-load networks |
| CSMA/CD | Yes | Yes | ~70-90% | **Wired Ethernet** |
| CSMA/CA | Yes | No (avoid) | ~50-60% | **Wireless (WiFi)** |

## The Collision Problem

```
Carrier sensing is NOT enough!

A: ──[Frame]────────────▶
                          ┌───┐
         A                │   │ B
         │ Signal takes   │   │
         │ time to travel │   │
         └────────────────┘   │
B: ───────────────[Frame start]───▶
                  B senses idle
                  (A's signal hasn't arrived yet)
```

This is why collision detection ([[CSMA CD]]) and collision avoidance ([[CSMA CA]]) are needed.

---

## Related Notes
- [[Pure ALOHA]]
- [[Slotted ALOHA]]
- [[CSMA CD]]
- [[CSMA CA]]
