---
tags: [unit-3, qos, traffic-shaping, leaky-bucket, token-bucket]
created: 2025-05-21
---

# Leaky Bucket and Token Bucket

> Two **traffic shaping** algorithms used for [[Quality of Service]]. They control the rate at which traffic is sent into the network.

## Leaky Bucket Algorithm

> **Concept:** Like a bucket with a hole at the bottom. Water pours in at any rate, but drips out at a constant rate.

```
        ┌─────────────┐
  Incoming ──▶│             │
  (bursty)    │   Water    │
              │  (packets) │
              │            │
              └──────────┬──┘
                         │   Leak (constant rate)
                         ▼
  Outgoing (smooth, constant rate)
```

### How It Works

```
1. When a packet arrives:
   - If bucket not full → add packet to bucket
   - If bucket is full → discard packet (overflow)

2. At regular intervals:
   - Remove one packet from bucket
   - Transmit it on the network
```

### Characteristics

| Property | Value |
|----------|-------|
| Output rate | **Constant** (leak rate R) |
| Burst handling | Absorbs bursts up to bucket size |
| Overflow | Packets are **dropped** if bucket full |
| Traffic type | **Shaping** (smoothers traffic) |

### Example Problem

**Given:** Bucket capacity = 1 MB, Leak rate = 100 Kbps.  
**Q:** Can we send a 500 KB burst? How long to drain?

**Solution:**
- Bucket holds up to 1 MB → 500 KB fits ✓
- Time to drain = 500 × 8 × 10^3 / (100 × 10^3) = **40 seconds**

## Token Bucket Algorithm

> **Concept:** Tokens are added at a constant rate. Each packet needs one token to be transmitted. Allows **bursts** up to bucket size.

```
  Tokens added
  at rate R ──▶  ┌─────────────┐
                  │   Token     │
                  │   Bucket    │
  Packet ───────▶├──────┬──────┤
  needs token     │  ✓   │      │──▶ Outgoing
  to be sent      └──────┴──────┘
```

### How It Works

```
Tokens are generated at rate R (token/sec)
Max bucket size = B tokens

When packet arrives:
  if (tokens in bucket ≥ packet size) {
      remove tokens equal to packet size
      transmit packet
  } else {
      buffer packet or drop (if bucket empty)
  }
```

### Characteristics

| Property | Value |
|----------|-------|
| Average output rate | **R** (token generation rate) |
| Maximum burst | **B** (bucket size) bytes |
| Burst handling | Allows bursts up to B bytes |
| Traffic type | **Policing or Shaping** |

### Example Problem

**Given:** Token rate R = 1 Mbps, Bucket size B = 500 KB.  
**Q:** What's max burst size? How long can we burst at 2 Mbps?

**Solution:**
- Max burst = B = **500 KB**
- During burst: Tokens consumed at 2 Mbps, generated at 1 Mbps
- Net drain rate = 2 - 1 = 1 Mbps
- Time to drain B tokens = (500 × 8) / 1 = **4000 seconds**

## Comparison

| Feature | Leaky Bucket | Token Bucket |
|---------|-------------|--------------|
| **Output rate** | **Always constant** | Average rate R, can burst |
| **Burst handling** | Absorbs bursts (smoothes) | **Explicitly allows bursts** |
| **If bucket full** | **Packets dropped** | Tokens discarded (OK) |
| **If bucket empty** | Packets wait (shaped) | **Packets dropped** (policing) |
| **Flow characteristic** | Smooth, no bursts | Smooth average, allows bursts |
| **Implementation** | Simple | Slightly more complex |
| **Use case** | Smooth traffic | Allow bursts within limits |

## Graphical Comparison

```
Leaky Bucket Output:               Token Bucket Output:
Rate                                  Rate
  │ ┌─┐             ┌─┐               │   ┌─┐         ┌─┐
  │ │ │  Burst!     │ │               │   │ │  Burst!  │ │
  │ │ │ ┌─┐         │ │               │ ┌─┤ │ ┌─┐     │ │
  │─┼─┼─┤ ├─────────┼─┼──▶           │─┼─┼─┼─┤ ├─────┼─┼──▶
  │ │ │ │ │         │ │               │ │ │ │ │ │     │ │
  └─┴─┴─┴─┴─────────┴─┴─▶           └─┴─┴─┴─┴─┴─────┴─┴─▶
    Time                                Time
```

---

## Related Notes
- [[Quality of Service]]
- [[Congestion Control]]
- [[Packet Delay and Loss]]
