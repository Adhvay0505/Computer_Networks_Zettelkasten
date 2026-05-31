---
tags: [unit-2, mac-sublayer, aloha, random-access]
created: 2025-05-21
---

# Slotted ALOHA

> An improvement over [[Pure ALOHA]] where time is divided into **fixed slots** equal to frame transmission time. Stations can only transmit at the **beginning of a slot**.

## How It Works

```
Slot boundaries: │     │     │     │     │
                 ▼     ▼     ▼     ▼     ▼
Station A: ─────────[Data]─────[Data]──────────
Station B: ─────────────[Data]────────────────
Station C: ────────────────────────[Data]────
                              (collision)
                 │     │     │     │     │
                 ◀─── Time is divided into slots
```

**Rules:**
1. Time is divided into discrete slots (each slot = 1 frame transmission time)
2. Station can **only transmit at the start of a slot**
3. If collision → wait random number of slots → retransmit at slot boundary

## Vulnerable Time

```
                  ◀── Vulnerable Time ──▶
                  ───────────────────────
Slot boundary:    ▼                      ▼
Station A: ───────┴─────[Frame]──────────┴───────
                          ↑ A starts at slot boundary
                          
Only transmissions in THIS slot can collide with A.
Vulnerable time = T_fr (half of Pure ALOHA!)
```

**Vulnerable time for Slotted ALOHA = T_fr** (one slot)

## Throughput Analysis

**Probability of no collision (no other transmission in the slot) = e^(-G)**

> **S = G × e^(-G)**

### Maximum Throughput

```
dS/dG = e^(-G) - G×e^(-G) = 0
→ 1 - G = 0
→ G = 1

S_max = 1 × e^(-1) = 0.368
```

> **Slotted ALOHA maximum throughput = 36.8%**

## Pure vs Slotted ALOHA

| Feature | Pure ALOHA | Slotted ALOHA |
|---------|------------|---------------|
| Transmission | Anytime | Start of slot |
| Vulnerable time | 2 × T_fr | T_fr |
| Max throughput | 18.4% | **36.8%** |
| Max at G | 0.5 | 1 |
| Synchronization | None needed | Required |
| Complexity | Simple | Moderate (synchronization) |

## Comparison Graph

```
S (Throughput)
│
0.368 ──○── Slotted ALOHA: S = G·e^(-G)
│    ╱│
0.184 ──●─ Pure ALOHA: S = G·e^(-2G)
│  ╱  │
└───────────────────▶ G
 0    1    2    3
```

---

## Related Notes
- [[Pure ALOHA]]
- [[CSMA CD]]
- [[Random Access Protocols]]
