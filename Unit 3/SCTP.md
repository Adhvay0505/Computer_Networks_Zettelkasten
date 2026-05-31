---
tags: [unit-3, transport-layer, sctp]
created: 2025-05-21
---

# SCTP (Stream Control Transmission Protocol)

> A **message-oriented**, **reliable** transport protocol that combines the best features of [[TCP]] and [[UDP]]. Designed for telephony signaling (SS7 over IP).

## Why SCTP?

| [[TCP]] limitation | [[UDP]] limitation | SCTP solution |
|-------------------|--------------------|---------------|
| Head-of-line blocking | No reliability | **Multi-streaming** (independent streams) |
| No message boundaries | Unordered delivery | **Message-oriented** (preserves boundaries) |
| Single path only | No flow/congestion control | **Multihoming** (multiple paths) |
| Vulnerable to SYN flood | No security | **4-way handshake** (anti-SYN flood) |

## SCTP Key Features

### 1. Multi-Streaming
```
TCP (one stream):  ──[1][2][3][4]──────[3][4]── (loss of 3 blocks 4)
                              ↑ loss
SCTP (multi-stream):
Stream 1: ──[A1][A2][A4][A5]── (independent, no blocking)
Stream 2: ──[B1][B2][B3]──     (continues regardless)
                    ↑ loss of A3 only affects stream 1
```

### 2. Multihoming
> SCTP can use **multiple IP addresses** (network interfaces) for redundancy.

```
                ┌───[Path 1]───┐
  SCTP Host A ──┤              ├── SCTP Host B
                └───[Path 2]───┘
                
  Primary: Path 1 (fast)
  Backup:  Path 2 (redundant, used if Path 1 fails)
```

### 3. 4-Way Handshake (Anti-SYN Flood)
```
Client                   Server
  │                        │
  ├───INIT────────────────▶│
  │◀──INIT-ACK (cookie)────┤  (Server sends cookie, no state)
  │                        │
  ├───COOKIE-ECHO─────────▶│  (Client echoes cookie)
  │                        │
  │◀──COOKIE-ACK───────────┤  (Connection established)
  │                        │
```

### 4. Message-Oriented
> Unlike TCP's byte stream, SCTP preserves message boundaries (like UDP but with reliability).

## SCTP Chunk Format

```
┌─────────────────────────────────┐
│  Chunk Type     │  Flags         │
├─────────────────────────────────┤
│  Chunk Length    │               │
├─────────────────────────────────┤
│  Data                           │
└─────────────────────────────────┘
```

## SCTP vs TCP vs UDP

| Feature | TCP | UDP | SCTP |
|---------|-----|-----|------|
| Connection | Connection-oriented | Connectionless | Connection-oriented |
| Reliability | Yes | No | Yes |
| Message boundaries | No (byte stream) | Yes | Yes |
| Ordering | In-order | No | Per-stream ordering |
| Head-of-line blocking | Yes | No | **No** (multi-stream) |
| Multihoming | No | No | **Yes** |
| Handshake | 3-way | None | **4-way** (anti-SYN flood) |
| SYN flood protection | No | N/A | **Yes** (cookie mechanism) |
| Use case | Web, email, FTP | DNS, VoIP, gaming | **Telephony, signaling** |

---

## Related Notes
- [[TCP]]
- [[UDP]]
- [[Process to Process Communication]]
