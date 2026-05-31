---
tags: [unit-1, physical-layer, transmission-media]
created: 2025-05-21
---

# Physical Media

> The physical medium is the path through which data travels from sender to receiver.

## Classification

```
                    ┌──────────────────────────────┐
                    │      TRANSMISSION MEDIA      │
                    └──────────────────────────────┘
                                    │
                ┌───────────────────┴───────────────────┐
                │                                       │
        ┌───────┴───────┐                       ┌───────┴───────┐
        │    GUIDED     │                       │   UNGUIDED    │
        │ (Wired/Copper)│                       │ (Wireless)    │
        └───────────────┘                       └───────────────┘
                │                                       │
    ┌───────┬───┴────┬───────┐              ┌───────────┼───────────┐
    │       │        │       │              │           │           │
┌───┴───┐ ┌─┴──┐ ┌───┴───┐ ┌─┴──┐   ┌─────┴────┐ ┌────┴────┐ ┌───┴───┐
│Twisted│ │Cohx│ │Fiber │ │Pwr │   │ Radio    │ │Microwave│ │Infra- │
│ Pair  │ │axl │ │Optic │ │Line│   │ Waves    │ │         │ │red    │
└───────┘ └────┘ └──────┘ └────┘   └──────────┘ └─────────┘ └───────┘
```

## Guided (Wired) Media

### 1. Twisted Pair Cable
| Type | Speed | Max Length | Use |
|------|-------|------------|-----|
| Cat 5e | 1 Gbps | 100m | Ethernet (100BASE-TX, 1000BASE-T) |
| Cat 6 | 10 Gbps | 55m | Gigabit Ethernet |
| Cat 7 | 10 Gbps | 100m | High-speed LANs |

- **Shielding:** UTP (unshielded) vs STP (shielded)
- **Connector:** RJ-45
- **Pros:** Cheap, flexible, easy to install
- **Cons:** Susceptible to interference, distance limited

### 2. Coaxial Cable
- **Structure:** Inner copper conductor → insulation → braided shield → outer jacket
- **Impedance:** 50Ω (data), 75Ω (TV/video)
- **Speed:** 10–100 Mbps (older Ethernet), TV (up to several GHz)
- **Connector:** BNC, F-type
- **Used in:** Cable TV, older Ethernet (10BASE2, 10BASE5)

### 3. Fiber Optic Cable
```
┌──────────────┐
│ Core (Glass)  │  ← Light travels through this
├──────────────┤
│ Cladding      │  ← Reflects light back into core
├──────────────┤
│ Buffer        │  ← Protection
├──────────────┤
│ Jacket        │  ← Outer cover
└──────────────┘
```
- **Types:**
  - **Multimode:** Shorter distance (~2km), LED source, cheaper
  - **Single-mode:** Long distance (~100km), laser source, expensive
- **Speed:** 100 Mbps – 400 Gbps+
- **Pros:** Huge bandwidth, immune to EM interference, secure, long distance
- **Cons:** Expensive, difficult to splice, fragile

## Unguided (Wireless) Media

### 1. Radio Waves
- **Frequency:** 3 kHz – 1 GHz
- **Characteristics:** Omnidirectional, penetrate walls, susceptible to interference
- **Used by:** WiFi, Bluetooth, Cellular, Radio broadcast

### 2. Microwaves
- **Frequency:** 1 GHz – 300 GHz
- **Characteristics:** Directional, line-of-sight, requires parabolic dishes
- **Used by:** Satellite communication, point-to-point links, radar

### 3. Infrared
- **Frequency:** 300 GHz – 400 THz
- **Characteristics:** Short range, line-of-sight, cannot penetrate walls
- **Used by:** Remote controls, short-range device communication

## Comparison

| Property | Twisted Pair | Coaxial | Fiber Optic | Wireless |
|----------|-------------|---------|-------------|----------|
| Bandwidth | Medium | Medium | Very High | Medium |
| Distance | Short (100m) | Medium (500m) | Very Long (100km) | Varies |
| Cost | Low | Medium | High | Medium |
| Security | Low | Medium | High | Low |
| EMI Immunity | Low | Medium | Excellent | Low |

---

## Related Notes
- [[Access Networks]]
- [[OSI Model]]
- [[Data Communication Components]]
