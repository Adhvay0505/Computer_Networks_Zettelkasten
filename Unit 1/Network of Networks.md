---
tags: [unit-1, internet, hierarchy]
created: 2025-05-21
---

# Network of Networks

> The Internet is not a single network — it is a **network of networks** connected through a hierarchical structure.

## Internet Hierarchy

```
                    ┌─────────────────────────────────┐
                    │        TIER 1 PROVIDERS          │
                    │   (National/Global Backbone)     │
                    │   AT&T, Verizon, NTT, Level 3    │
                    │   Peering with each other (free) │
                    └──────────┬──────────────────┬───┘
                               │                  │
                    ┌──────────▼──┐         ┌─────▼────────┐
                    │  TIER 2 ISPs│         │  TIER 2 ISPs │
                    │  (Regional) │         │  (Regional)  │
                    │  Pay Tier 1 │         │  Pay Tier 1  │
                    └──────────┬──┘         └──────┬───────┘
                               │                   │
                    ┌──────────▼───────────────────▼───────┐
                    │          TIER 3 ISPs (Local)          │
                    │  Provide last-mile connectivity       │
                    │  Pay Tier 2 or Tier 1                  │
                    └──────────────────┬────────────────────┘
                                       │
                    ┌──────────────────▼────────────────────┐
                    │       END USERS & ACCESS NETWORKS      │
                    │  Homes, businesses, mobile devices     │
                    └───────────────────────────────────────┘
```

## Peering vs Transit

| Aspect | Peering | Transit |
|--------|---------|---------|
| **Relationship** | Mutual exchange of traffic | Customer pays provider |
| **Payment** | No money exchanged (bilateral) | Customer pays for connectivity |
| **Scope** | Both benefit equally | Provider gives access to full Internet |

## Points of Presence (PoPs)
- Physical location where ISP has routers/switches
- End users connect to ISP via PoP
- Large ISPs have multiple PoPs in different cities

## Internet Exchange Points (IXPs)
- Physical infrastructure where multiple ISPs interconnect
- **Example:** AMS-IX (Amsterdam), DE-CIX (Frankfurt)

---

## Related Notes
- [[Access Networks]]
- [[Forwarding and Routing]]
- [[Packet Switching]]
