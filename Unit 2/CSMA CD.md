---
tags: [unit-2, mac-sublayer, csma-cd, ethernet]
created: 2025-05-21
---

# CSMA/CD (Carrier Sense Multiple Access with Collision Detection)

> The protocol used in **wired Ethernet** networks. Stations **listen before talking** (CSMA) and **listen while talking** (CD) to detect collisions. When a collision is detected, transmission stops immediately.

## How It Works

```
1. LISTEN: Is channel idle?
   ├── Yes → Start transmitting
   └── No  → Continue listening (1-persistent)

2. TRANSMIT: Send data while listening for collision

3. COLLISION DETECTED?
   ├── Yes → Stop transmission immediately
   │        Send JAM signal (32-bit)
   │        Wait random time (Exponential Backoff)
   │        Go to step 1
   └── No  → Transmission complete ✓
```

## The Process in Detail

```
Time: ──▶
                          Collision detected!
                              ↓
A: ──[Data┄┄X───────────────┘
B: ──────[Data┄┄X───────────────┘
         ↑
    Both start transmitting
    (channel appeared idle due to propagation delay)

    ┌────────────┐
    │ JAM signal │ ← Both send 32-bit jam signal
    └────────────┘
    
    │ Backoff timer │ ← Random wait (exponential backoff)
    └────────────────┘
    
A: ────────────────────────[Data]────────────  ← A retransmits first
B: ────────────────────────────────────[Data]─  ← B retransmits later
```

## Minimum Frame Size

> **Critical concept:** Frame length must be ≥ 2 × τ (twice the propagation delay) so that the sender can detect collisions while still transmitting.

**Minimum frame length = 2 × T_p × Bandwidth**

**Example (Ethernet):**
- Max distance: 2500m
- Signal speed: ~2×10^8 m/s
- Round trip: 2 × 2500 / 2×10^8 = 25 μs
- At 10 Mbps: Minimum bits = 10×10^6 × 25×10^-6 = **250 bits** (~32 bytes)
- **Ethernet minimum frame = 64 bytes** (to be safe)

## Binary Exponential Backoff

> After k-th collision, station chooses random backoff time from {0, 1, 2, ..., 2^k - 1} slot times.

```
Collision 1: random(0, 1) × slot_time
Collision 2: random(0, 1, 2, 3) × slot_time
Collision 3: random(0, ... 7) × slot_time
...
Collision 10: random(0, ... 1023) × slot_time  ← max (truncated)
Collision 16: Abort transmission (error)
```

**Slot time:** Minimum time for collision detection = 2×T_prop (≈ 51.2 μs for Ethernet)

## Performance

| Parameter | Value |
|-----------|-------|
| Maximum efficiency | ~70–90% at full load |
| Under light load | Near 100% (no collisions) |
| Under heavy load | Degrades (more collisions) |
| Slot time (Ethernet) | 51.2 μs |
| Max attempts | 16 |

## Important Formulas

```
1. Minimum frame length = 2 × T_p × B
   T_p = propagation delay, B = bandwidth

2. Slot time = 2 × T_p

3. Efficiency = 1 / (1 + 6.44a)  (approximately)
   where a = propagation_delay / transmission_time
```

---

## Related Notes
- [[CSMA CA]]
- [[Random Access Protocols]]
- [[Pure ALOHA]]
- [[Slotted ALOHA]]
