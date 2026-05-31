---
tags: [unit-3, transport-layer, process-communication]
created: 2025-05-21
---

# Process to Process Communication

> The [[Transport Layer]] provides communication between **processes** (applications) running on different hosts — not just between hosts.

## Network Layer vs Transport Layer

```
Network Layer (Host-to-Host):    Transport Layer (Process-to-Process):
    A.device ──▶ B.device          A.device:App1 ──▶ B.device:App2

  ┌────┐                           ┌────┐  ┌────┐
  │App1│  │App2│                    │App1│  │App2│
  └─┬──┘  └─┬──┘                    └─┬──┘  └─┬──┘
    │      │                          │      │   ← Transport
    └──┬───┘                          └──┬───┘     (multiplexing)
       │  Network                         │
    ┌──▼──┐                           ┌──▼──┐
    │Host │                           │Host │
    │  A  │                           │  B  │
    └─────┘                           └─────┘
```

## Port Numbers

> **Port numbers** identify specific processes/applications on a host.

| Range | Category | Description |
|-------|----------|-------------|
| 0–1023 | **Well-known ports** | System services (HTTP=80, FTP=21, etc.) |
| 1024–49151 | **Registered ports** | User applications or services |
| 49152–65535 | **Dynamic/Private** | Temporary (client-side) ports |

### Important Ports

| Port | Protocol | Transport |
|:----:|:--------:|:---------:|
| 20 | FTP (Data) | TCP |
| 21 | FTP (Control) | TCP |
| 23 | TELNET | TCP |
| 25 | SMTP | TCP |
| 53 | DNS | UDP/TCP |
| 67, 68 | DHCP | UDP |
| 80 | HTTP | TCP |
| 110 | POP3 | TCP |
| 143 | IMAP | TCP |
| 161, 162 | SNMP | UDP |
| 443 | HTTPS | TCP |

## Socket

> **Socket = IP Address + Port Number**

```
Socket:  192.168.1.5:55000
          ↑           ↑
        IP Addr    Port No.
```

A **connection** is uniquely identified by: `(Source IP, Source Port, Dest IP, Dest Port)`

## Multiplexing and Demultiplexing

```
Multiplexing (Sender):             Demultiplexing (Receiver):
  ┌────┐  ┌────┐  ┌────┐           ┌────┐  ┌────┐  ┌────┐
  │App1│  │App2│  │App3│           │App1│  │App2│  │App3│
  └─┬──┘  └─┬──┘  └─┬──┘           └─┬──┘  └─┬──┘  └─┬──┘
    └───┬───┘      │                  └───┬───┘      │
        │          │    Demultiplex      │          │
        ▼          ▼     (use port       ▼          ▼
    Merge multiple   ───▶ numbers to ──▶ Separate
    data streams     │  deliver data     streams
    onto network     │  to correct app)
                     │
              Transport Layer
```

### Connectionless Demultiplexing ([[UDP]])
- Uses only **destination port number**
- Same socket can receive from multiple senders

### Connection-Oriented Demultiplexing ([[TCP]])
- Uses **all four** values (src IP, src port, dst IP, dst port)
- Each connection is a unique 4-tuple

---

## Related Notes
- [[UDP]]
- [[TCP]]
- [[SCTP]]
