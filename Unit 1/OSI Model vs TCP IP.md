---
tags: [unit-1, osi-model, tcp-ip, comparison]
created: 2025-05-21
---

# OSI Model vs TCP/IP Model

## Comparison Diagram

```
OSI Model                         TCP/IP Model
┌─────────────────┐              ┌─────────────────┐
│ Application     │              │                 │
├─────────────────┤              │   Application   │
│ Presentation    │              │                 │
├─────────────────┤              │                 │
│ Session         │              │                 │
├─────────────────┤              ├─────────────────┤
│ Transport       │              │   Transport     │
├─────────────────┤              ├─────────────────┤
│ Network         │              │   Internet      │
├─────────────────┤              ├─────────────────┤
│ Data Link       │              │                 │
├─────────────────┤              │  Network Access │
│ Physical        │              │                 │
└─────────────────┘              └─────────────────┘
```

## Key Differences

| Parameter | OSI Model | TCP/IP Model |
|-----------|-----------|--------------|
| **Layers** | 7 layers | 4 layers |
| **Approach** | Conceptual/theoretical | Practical/implementation |
| **Development** | Developed by ISO | Developed by ARPANET (US DoD) |
| **Protocols** | Protocol-independent | Built around TCP/IP |
| **Transport** | Reliable (connection-oriented) | Both TCP (reliable) & UDP (unreliable) |
| **Network Layer** | Connectionless & connection-oriented | Connectionless (IP) |
| **Upper Layers** | Session & Presentation separate | Combined into Application |
| **Lower Layers** | Data Link & Physical separate | Combined into Network Access |
| **Adoption** | Reference model only | De facto standard (the Internet) |

## Similarities
1. Both are **layered architectures**
2. Both have **Transport** and **Network (Internet)** layers with similar functions
3. Both use **packet switching**
4. Both have **application layers** (though scope differs)

## Why TCP/IP Won
- **Open standard** — free to implement
- **Rugged** — designed for unreliable networks (nuclear attack resilience)
- **Practical** — built through real implementation, not theory
- **Growth** — scaled with the Internet

---

## Related Notes
- [[OSI Model]]
- [[Protocols and Standards]]
- [[TCP]]
