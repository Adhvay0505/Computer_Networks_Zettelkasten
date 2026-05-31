---
tags: [unit-4, application-layer, telnet, remote-access]
created: 2025-05-21
---

# TELNET

> **TELNET** (Telecommunication Network) is a protocol that allows a user to **log into a remote computer** over the Internet. Port **23**, TCP.

## How TELNET Works

```
Client (Local)                     Server (Remote)
    │                                    │
    │──── TCP Connection (Port 23) ─────▶│
    │                                    │
    │◀────Login: Prompt──────────────────┤
    ├────username───────────────────────▶│
    │◀────Password: Prompt───────────────┤
    ├────password───────────────────────▶│
    │◀────Shell Access───────────────────┤
    │                                    │
    ├────ls -la ────────────────────────▶│  (user types command)
    │◀─── file1.txt file2.txt ───────────┤  (server sends output)
    │                                    │
    ├────exit───────────────────────────▶│
    │◀───Connection Closed───────────────┤
```

## NVT (Network Virtual Terminal)

> TELNET defines a **virtual terminal** (NVT) as an intermediate representation — client and server convert between their local format and NVT.

```
Local Format                     NVT                  Local Format
(Client Char Set) ─────▶  (Universal Char Set) ───▶  (Server Char Set)
     ↑                                                      ↑
   Client                                                     Server
   Encoding                                                  Encoding

Key feature: Client and server negotiate options and encoding
```

## TELNET Options Negotiation

> Client and server can negotiate features like echo mode, terminal type, etc.

| Option Code | Meaning |
|:-----------:|---------|
| WILL/WON'T | Client suggests/refuses an option |
| DO/DON'T | Server requests/refuses an option |
| **Echo** | Whether to echo characters locally or remotely |
| **Terminal Type** | VT100, xterm, etc. |
| **Window Size** | Client tells server its terminal dimensions |

## TELNET Commands

| Command | Code | Meaning |
|:-------:|:----:|---------|
| SE | 240 | End of subnegotiation |
| NOP | 241 | No operation |
| DM | 242 | Data Mark (Synchronization) |
| BRK | 243 | Break |
| IP | 244 | Interrupt Process |
| AO | 245 | Abort Output |
| AYT | 246 | Are You There? |
| EC | 247 | Erase Character |
| EL | 248 | Erase Line |
| GA | 249 | Go Ahead |
| SB | 250 | Subnegotiation |

## Security Issues

| Issue | Problem | Solution |
|-------|---------|----------|
| **No encryption** | All data (incl. passwords) sent in **plain text** | Use **SSH** instead |
| **No authentication** | Only password-based, no certificate | SSH (public key) |
| **No integrity** | Can be modified in transit | SSH (HMAC) |
| **Port 23** | Commonly scanned by attackers | Disable TELNET, use SSH (port 22) |

## TELNET vs SSH

| Feature | TELNET | SSH |
|---------|--------|-----|
| Port | **23** | **22** |
| Encryption | **None (plain text)** | **Yes** (AES, 3DES, etc.) |
| Authentication | Password only | Password + Public Key |
| Integrity | None | Yes (HMAC) |
| File transfer | No | Yes (SFTP, SCP) |
| Current use | Legacy/debugging | **Standard remote access** |

---

## Related Notes
- [[FTP]]
- [[EMAIL]]
- [[Cryptography Basics]]
