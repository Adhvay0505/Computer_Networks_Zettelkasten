---
tags: [unit-1, fundamentals, data-communication]
created: 2025-05-21
---

# Data Communication Components

## The Five Basic Components

Any data communication system has **5 essential components**:

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│ Message  │───▶│ Sender   │───▶│ Medium   │───▶│ Receiver │───▶│ Message  │
│ (Data)   │    │ (Source) │    │ (Channel)│    │ (Dest.)  │    │ (Output) │
└──────────┘    └──────────┘    └──────────┘    └──────────┘    └──────────┘
                                      │
                                      ▼
                               ┌──────────┐
                               │ Protocol │
                               │ (Rules)  │
                               └──────────┘
```

1. **Message** — The information/data to be communicated
2. **Sender** — The device that sends the message (computer, phone, etc.)
3. **Medium** — The physical path (cable, air, fiber) through which the message travels
4. **Receiver** — The device that receives the message
5. **Protocol** — A set of rules governing the communication

## Effectiveness Criteria
- **Delivery:** Data must reach the correct destination
- **Accuracy:** Data must be free from errors
- **Timeliness:** Data must be delivered within acceptable delay
- **Jitter:** Variation in packet arrival time — must be minimal for real-time apps

---

## Related Notes
- [[Data Representation and Flow]]
- [[Protocols and Standards]]
- [[Network Topologies]]
