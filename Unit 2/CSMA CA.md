---
tags: [unit-2, mac-sublayer, csma-ca, wifi, wireless]
created: 2025-05-21
---

# CSMA/CA (Collision Avoidance)

> The protocol used in **wireless networks (WiFi — IEEE 802.11)**. Unlike wired Ethernet, wireless cannot detect collisions easily (hidden/exposed terminal problem), so it **avoids** collisions instead.

## Why Not CSMA/CD for Wireless?

Wireless cannot use [[CSMA CD|CSMA/CD]] because of:

1. **Hidden Terminal Problem:** Station A can't hear Station C, but B can hear both
2. **Exposed Terminal Problem:** Station B defers unnecessarily even though it could transmit
3. **Signal strength:** Transmitted signal drowns out incoming signals (can't listen while talking)

## How CSMA/CA Works

### Main Technique: RTS/CTS Handshake

```
    ┌───┐          ┌───┐          ┌───┐
    │ A │          │ B │          │ C │
    └─┬─┘          └─┬─┘          └─┬─┘
      │              │              │
      ├──RTS───────▶│              │
      │  (Request to │              │
      │   Send)      │              │
      │              │              │
      │◀───CTS───────┤              │
      │  (Clear to   │              │
      │   Send)      │              │
      │              │  ──CTS─────▶│ (C defers)
      │              │              │
      ├──[DATA]──────▶              │
      │              │              │
      │◀───ACK───────┤              │
      │              │              │
```

### Steps

1. **Listen:** Carrier sense to check if channel is idle
2. **IF idle:** Wait for DIFS (Distributed Inter-Frame Space) period
3. **Send RTS** (Request to Send) — small control frame to destination
4. **Receive CTS** (Clear to Send) — from destination (if idle)
5. **Send DATA** frame
6. **Receive ACK** from destination

**Other stations hearing CTS defer transmission (NAV — Network Allocation Vector)**

## Inter-Frame Spaces (IFS)

```
        DIFS           SIFS            DIFS
│    ───┤├───    │    ──┤├──    │    ───┤├───    │
│  Busy │ RTS(CA)│       │ CTS   │       │ DATA   │
│       │        │       │       │       │        │
◀─────── DIFS ────────▶ ◀─ SIFS ▶
         ^^^                       ^^^
    Longer than SIFS           Short inter-frame
    (for regular data)         (for control frames)
```

- **SIFS** (Short IFS): Used for ACK, CTS — highest priority
- **DIFS** (DCF IFS): Used for regular data frames
- **PIFS** (PCF IFS): Used for polling (between SIFS and DIFS)

## CSMA/CA vs CSMA/CD

| Feature | [[CSMA CD]] (Ethernet) | CSMA/CA (WiFi) |
|---------|----------------------|----------------|
| **Approach** | Detect collisions | Avoid collisions |
| **Medium** | Wired (copper/fiber) | Wireless (radio) |
| **Listen while talk?** | Yes | No (can't) |
| **Collision handling** | Jam signal + backoff | RTS/CTS + backoff |
| **ACK** | Not needed (collision detection works) | Mandatory (receiver sends ACK) |
| **Efficiency** | Higher (~70-90%) | Lower (~50-60%) |
| **Hidden terminal** | Not an issue | Major problem (solved by RTS/CTS) |

## IEEE 802.11 (WiFi) MAC Layer

```
┌────────────────────────────────────┐
│          802.11 MAC Frame          │
├────────┬──────┬──────┬──────┬──────┤
│Frame   │Durat │Addr1 │Addr2 │...   │
│Control │ion   │(RA)  │(TA)  │      │
└────────┴──────┴──────┴──────┴──────┘
```

**Frame Control fields:** Protocol version, Type (Management/Control/Data), To/From DS, More Fragments, Retry, Power Mgmt, More Data, WEP, Order

---

## Related Notes
- [[CSMA CD]]
- [[Random Access Protocols]]
- [[Pure ALOHA]]
- [[Slotted ALOHA]]
