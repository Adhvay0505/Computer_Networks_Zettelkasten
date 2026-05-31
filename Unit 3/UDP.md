---
tags: [unit-3, transport-layer, udp]
created: 2025-05-21
---

# UDP (User Datagram Protocol)

> A **connectionless**, **unreliable** transport protocol. The simplest transport protocol — just adds multiplexing and error checking to IP.

## UDP Characteristics

| Feature | Value |
|---------|-------|
| Connection | **Connectionless** (no handshake) |
| Reliability | **Unreliable** (no ACK, no retransmission) |
| Ordering | **No ordering** (packets may arrive out of order) |
| Flow control | **None** |
| Congestion control | **None** |
| Header size | **8 bytes** (fixed) |
| Data boundary | Message-oriented (preserves boundaries) |
| Speed | **Very fast** |

## UDP Header

```
┌────────────────┬────────────────┐
│ Source Port    │ Dest Port      │
│ (16 bits)      │ (16 bits)      │
├────────────────┼────────────────┤
│ Length         │ Checksum       │
│ (16 bits)      │ (16 bits)      │
├────────────────┴────────────────┤
│          DATA                    │
│          (variable)              │
└─────────────────────────────────┘
```

**Total header: 8 bytes**

| Field | Size | Purpose |
|-------|------|---------|
| Source Port | 16 bits | Sender's application port |
| Destination Port | 16 bits | Receiver's application port |
| Length | 16 bits | Total length (header + data) in bytes |
| Checksum | 16 bits | Error detection (optional in IPv4, mandatory in IPv6) |

## When to Use UDP

```
✓ Streaming video/audio (can tolerate some loss)
✓ DNS lookups (simple query-response)
✓ VoIP (low latency required)
✓ Online gaming (speed over reliability)
✓ DHCP (broadcast-based)
✓ SNMP (network management)
✓ Real-time applications

✗ File transfer (needs reliability)
✗ Email (needs guaranteed delivery)
✗ Web browsing (needs ordered, reliable delivery)
```

## UDP vs TCP

| Feature | UDP | [[TCP]] |
|---------|-----|--------|
| **Connection** | Connectionless | Connection-oriented |
| **Reliability** | Unreliable | Reliable (ACK + retransmission) |
| **Ordering** | No ordering | In-order delivery |
| **Header size** | **8 bytes** | 20–60 bytes |
| **Flow control** | None | Sliding window |
| **Congestion control** | None | Yes (AIMD, slow start) |
| **Speed** | **Fast** | Slower (overhead) |
| **Data boundary** | Message boundaries preserved | Byte stream (no boundaries) |

## UDP Applications

| Application | Why UDP? |
|------------|---------|
| **DNS** | Simple query-response, one packet each |
| **DHCP** | Broadcast, no connection setup |
| **VoIP** | Low latency > reliability |
| **Live streaming** | Lost frame → just continue |
| **Online games** | Real-time updates |
| **SNMP** | Network monitoring queries |

---

## Related Notes
- [[TCP]]
- [[SCTP]]
- [[Process to Process Communication]]
