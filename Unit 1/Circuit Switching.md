---
tags: [unit-1, switching, circuit-switching]
created: 2025-05-21
---

# Circuit Switching

> A dedicated **physical path** is established between sender and receiver for the entire duration of communication.

## How It Works — 3 Phases

```
Phase 1: Circuit Establishment
┌──────┐     ┌──────┐     ┌──────┐     ┌──────┐
│ Host ├─────┤ Sw 1 ├─────┤ Sw 2 ├─────┤ Host │
│  A   │◄────┤      ├─────┤      ├─────┤  B   │
└──────┘     └──────┘     └──────┘     └──────┘
   └─── Setup request ──────────────▶
   ◀─── Circuit acknowledgment ─────

Phase 2: Data Transfer (dedicated path)
┌──────┐     ┌──────┐     ┌──────┐     ┌──────┐
│ Host ├═════┤ Sw 1 ├═════┤ Sw 2 ├═════┤ Host │
│  A   │     │      │     │      │     │  B   │
└──────┘     └──────┘     └──────┘     └──────┘
        Data flows in dedicated circuit

Phase 3: Circuit Teardown
┌──────┐     ┌──────┐     ┌──────┐     ┌──────┐
│ Host ├─────┤ Sw 1 ├─────┤ Sw 2 ├─────┤ Host │
│  A   │◄────┤      ├─────┤      ├─────┤  B   │
└──────┘     └──────┘     └──────┘     └──────┘
        Resources released
```

## Multiplexing in Circuit Switching

### 1. Frequency Division Multiplexing (FDM)
- Each connection gets a **frequency band**
- Analog signals, guard bands prevent interference
- **Example:** Radio stations, analog TV

### 2. Time Division Multiplexing (TDM)
- Each connection gets a **time slot** in a repeating cycle
- Digital signals, slots are fixed
- **Example:** Telephone network (T1/E1 lines)

```
TDM Frame:
┌────┬────┬────┬────┬────┬────┬────┬────┐
│Slot│Slot│Slot│Slot│Slot│Slot│Slot│Slot│
│ 1  │ 2  │ 3  │ 4  │ 1  │ 2  │ 3  │ 4  │
└────┴────┴────┴────┴────┴────┴────┴────┘
     ◀─────── Frame ────────▶
```

## Comparison with [[Packet Switching]]

| Feature | Circuit Switching | Packet Switching |
|---------|-----------------|------------------|
| Path | Dedicated, fixed | Shared, dynamic |
| Resource allocation | Reserved upfront | On-demand |
| Delay | Constant (no queuing) | Variable (queuing possible) |
| Setup delay | High (connection setup) | None (datagram) |
| Utilization | Low (idle slots wasted) | High (statistical multiplexing) |
| Call blocking | Possible (no resources) | No blocking |
| Ideal for | Real-time (voice, video) | Bursty data (web, email) |

**Real-world example:** The traditional **telephone network (PSTN)** uses circuit switching. The **Internet** uses packet switching.

---

## Related Notes
- [[Packet Switching]]
- [[Switching]]
- [[Packet Delay and Loss]]
