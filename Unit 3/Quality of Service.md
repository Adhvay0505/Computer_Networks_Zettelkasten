---
tags: [unit-3, network-layer, qos]
created: 2025-05-21
---

# Quality of Service (QoS)

> **QoS** refers to the ability to provide different priority levels to different applications, data flows, or users — guaranteeing a certain level of performance.

## Why QoS Matters

| Application | Needs | Without QoS |
|------------|-------|-------------|
| **VoIP** | Low delay (< 150ms) | Choppy audio, echo |
| **Video streaming** | Low jitter, consistent bandwidth | Buffering, pixelation |
| **Online gaming** | Low latency, minimal jitter | Lag, rubber-banding |
| **File download** | High throughput | Slower, but tolerable |

## QoS Parameters

| Parameter | Definition | Good for |
|-----------|-----------|----------|
| **Bandwidth** | Minimum data rate guaranteed | Streaming |
| **Delay (Latency)** | Upper bound on packet delay | VoIP, gaming |
| **Jitter** | Variation in delay | Real-time applications |
| **Packet loss** | Maximum acceptable loss rate | All applications |

## QoS Techniques

### Integrated Services (IntServ) — "Fine-grained"
- **Resource Reservation Protocol (RSVP)** — reserves resources per flow
- **Per-flow** state in routers
- **Pros:** Guaranteed QoS for each flow
- **Cons:** Doesn't scale (too much state)

### Differentiated Services (DiffServ) — "Coarse-grained"
- **Traffic classes** — packets marked with DSCP (Differentiated Services Code Point)
- **Per-class** state in routers
- **Pros:** Scalable (aggregates traffic)
- **Pros Cons:** No per-flow guarantees

## Traffic Shaping vs Policing

| Technique | Location | Action on violation |
|-----------|----------|-------------------|
| **Traffic Shaping** | Sender/Edge | **Buffer** packets and smooth output |
| **Traffic Policing** | Router | **Drop** or **mark** packets that exceed limit |

## QoS Mechanisms

### 1. Scheduling
```
┌────────────┐
│   Packets  │
│ ┌─┐ ┌─┐   │
│ │H│ │L│   │  ← High priority queue (served first)
│ ├─┤ ├─┤   │
│ │M│ │M│   │  ← Medium priority
│ ├─┤ ├─┤   │
│ │L│ │L│   │  ← Low priority (served last)
│ └─┘ └─┘   │
└────────────┘
```

- **FIFO:** First In First Out (no priority)
- **Priority Queuing:** High priority always served first
- **Weighted Fair Queuing (WFQ):** Each queue gets weighted share

### 2. Traffic Shaping — [[Leaky Bucket and Token Bucket]]
- Smooth out traffic bursts
- Ensure traffic conforms to agreed parameters

### 3. Admission Control
- Refuse new flows if resources are insufficient
- Used in IntServ/RSVP

### 4. Packet Marking
- IP header has ToS/DSCP field for marking priority
- Edge routers mark, core routers act on marks

---

## Related Notes
- [[Leaky Bucket and Token Bucket]]
- [[Congestion Control]]
- [[Packet Delay and Loss]]
