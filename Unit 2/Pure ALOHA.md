---
tags: [unit-2, mac-sublayer, aloha, random-access]
created: 2025-05-21
---

# Pure ALOHA

> The simplest random access protocol. A station transmits **whenever it has data**. If collision occurs, wait random time and retransmit. Developed at the University of Hawaii (1970).

## How It Works

```
Station A: ────[Data]────────────[Data]─────────────────
Station B: ────────[Data]────────────────────[Data]─────
Station C: ────────────[Data]───[Data]─────────────────
                        ↑
                    Collision!

Steps:
1. Transmit whenever frame is ready
2. If ACK received → done ✓
3. If no ACK (timeout) → collision assumed
4. Wait random time (backoff) → go to step 1
```

## Vulnerable Time

> The time period during which a transmission can collide with another.

```
                    ◀── Vulnerable Time ──▶
                    ───────────────────────
                    │                      │
Station A: ─────────┴─────[Frame]──────────┴───────────
                        ↑ A starts sending
                        
            Any transmission started during this 2×T_fr
            window will collide with A's frame.
```

**Vulnerable time for Pure ALOHA = 2 × T_fr** (frame transmission time)

## Throughput Analysis

**Assumptions:**
- Frames arrive as a **Poisson process**
- G = average number of frames generated per frame transmission time
- S = throughput (successful frames per frame time)

**Probability of no collision in vulnerable time = e^(-2G)**

> **S = G × e^(-2G)**

### Maximum Throughput

```
dS/dG = e^(-2G) - 2G×e^(-2G) = 0
→ 1 - 2G = 0
→ G = 0.5

S_max = 0.5 × e^(-2×0.5) = 0.5 × e^(-1)
      = 0.5 × 0.368 = 0.184
```

> **Pure ALOHA maximum throughput = 18.4%**

```
Throughput curve:
S = G × e^(-2G)

S
│
0.184 ──●──
      │  ╲
      │   ╲
      │    ╲
      └───────────▶ G
      0   0.5
```

## Key Formula

| Parameter | Formula |
|-----------|---------|
| Vulnerable time | 2 × T_fr |
| Throughput (S) | G × e^(-2G) |
| Maximum S | 0.184 (at G = 0.5) |
| Efficiency | 18.4% |

---

## Related Notes
- [[Slotted ALOHA]]
- [[CSMA CD]]
- [[CSMA CA]]
- [[Random Access Protocols]]
