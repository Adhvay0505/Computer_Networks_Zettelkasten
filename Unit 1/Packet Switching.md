---
tags: [unit-1, switching, packet-switching]
created: 2025-05-21
---

# Packet Switching

> Data is divided into **packets**, routed independently through the network. The dominant switching method in the Internet.

## How It Works

```
Sender                                           Receiver
┌─────┐    ┌──────┐    ┌──────┐    ┌──────┐    ┌─────┐
│Host ▏───▶│Router│───▶│Router│───▶│Router│───▶│Host │
│ A   │    │  1   │    │  2   │    │  3   │    │ B   │
└─────┘    └──────┘    └──────┘    └──────┘    └─────┘
Packet 1 ──────────▶──────────▶──── Route A
Packet 2 ─────▶──────────▶──────────── Route B
Packet 3 ──────────▶───────────────▶── Route A
```

## Two Types

### 1. Datagram (Connectionless)
| Property | Value |
|----------|-------|
| Path | Each packet may take different routes |
| Order | Packets may arrive out of order |
| Setup | No setup required |
| State | Router has **no per-flow state** |
| Used in | **IP networks** (the Internet) |

**Analogy:** Mailing letters — each letter goes independently.

### 2. Virtual Circuit (Connection-Oriented)
| Property | Value |
|----------|-------|
| Path | All packets follow same pre-established path |
| Order | Packets arrive in order |
| Setup | Requires call setup (connection establishment) |
| State | Router maintains **per-flow state** |
| Used in | **ATM, MPLS, Frame Relay** |

**Analogy:** Making a phone call — path is established before conversation.

## Comparison Table

| Feature | Datagram | Virtual Circuit |
|---------|----------|-----------------|
| Connection setup | Not needed | Required |
| Routing decision | Per packet | Per session |
| Packet ordering | Out-of-order possible | In-order guaranteed |
| Router state | Stateless | Stateful |
| Fault tolerance | High (reroute around failures) | Low (VC must be re-established) |
| Bandwidth utilization | Efficient (statistical multiplexing) | Less efficient (reserved resources) |
| Delay | Variable | Predictable |

## Store-and-Forward

> A packet switch must receive the **entire packet** before forwarding it.

**Delay formula:**
- Store-and-forward delay = (Packet size in bits) / (Link bit rate)

**Example:**
- Packet = 10,000 bits, Link = 1 Mbps → Delay = 10 ms per hop

---

## Related Notes
- [[Circuit Switching]]
- [[Forwarding and Routing]]
- [[Packet Delay and Loss]]
