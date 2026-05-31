---
tags: [unit-1, access-networks, physical-layer]
created: 2025-05-21
---

# Access Networks

> The physical links that connect end-systems (hosts) to the first router (edge router) on the Internet.

## Types of Access Networks

### 1. Digital Subscriber Line (DSL)
```
      ┌─────────┐      ┌─────────┐      ┌───────────┐
      │ Home    │──────│ DSL     │──────│ Telephone │
      │ Phone   │      │ Modem   │      │ Exchange  │
      └─────────┘      └─────────┘      └───────────┘
                              │                  │
      ┌─────────┐            │                  │
      │ Computer│────────────┘                  │
      └─────────┘                               │
                                          ┌─────┴──────┐
                                          │ DSL Access │
                                          │ Multiplexer│
                                          │ (DSLAM)    │
                                          └─────┬──────┘
                                                │
                                          ┌─────▼──────┐
                                          │  Internet  │
                                          └────────────┘
```
- **Technology:** Uses existing telephone lines → carries data + voice simultaneously
- **Speeds:** Up to 24 Mbps (downstream), 3.5 Mbps (upstream) — ADSL
- **Symmetric variant:** SDSL (same speed both ways)

### 2. Cable Internet (HFC)
- **Technology:** Uses cable TV network (Hybrid Fiber-Coaxial)
- **Speeds:** Up to 1 Gbps (shared among users)
- **Requires:** Cable modem, CMTS at head-end

### 3. Fiber-to-the-Home (FTTH)
- **Technology:** Optical fiber directly to the home
- **Variants:** FTTH, FTTB (Building), FTTC (Curb)
- **Speeds:** 100 Mbps – 10 Gbps
- **Standards:** GPON, EPON

### 4. Wireless (WiFi)
- **Technology:** IEEE 802.11 (a/b/g/n/ac/ax)
- **Range:** ~30-100m indoors
- **Speeds:** 11 Mbps (802.11b) to 9.6 Gbps (802.11ax/WiFi 6)

### 5. Cellular (3G/4G/5G)
| Generation | Technology | Speed |
|------------|-----------|-------|
| 3G | UMTS, CDMA2000 | ~2 Mbps |
| 4G LTE | LTE-A | ~100 Mbps – 1 Gbps |
| 5G NR | New Radio | 1–20 Gbps |

### 6. Ethernet (Enterprise/Institutional)
- **Technology:** IEEE 802.3 — twisted pair copper or fiber
- **Speeds:** 100 Mbps, 1 Gbps, 10 Gbps, 40 Gbps, 100 Gbps
- **Used in:** Offices, universities, data centers

---

## Related Notes
- [[Physical Media]]
- [[Network of Networks]]
- [[OSI Model]]
