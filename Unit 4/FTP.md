---
tags: [unit-4, application-layer, ftp, file-transfer]
created: 2025-05-21
---

# FTP (File Transfer Protocol)

> FTP is used to **transfer files** between a client and server over a network. It uses **two separate connections** — one for control, one for data.

## FTP Architecture

```
┌───────────┐          Control Connection        ┌───────────┐
│           ├───────────────Port 21─────────────▶│           │
│  FTP      │          (TCP, persistent)         │   FTP     │
│  Client   │◀───────────────────────────────────┤   Server  │
│           │                                    │           │
│           │          Data Connection           │           │
│           ├───────────────Port 20─────────────▶│           │
│           │          (TCP, per transfer)       │           │
└───────────┘                                    └───────────┘
```

- **Control Connection:** Port 21 — sends commands and receives responses
- **Data Connection:** Port 20 — transfers actual file data

## Active vs Passive Mode

### Active Mode (Default)
```
Client: "I'm listening on port X"
Server: Connects FROM port 20 TO client:port X
Problem: Client may be behind firewall/NAT
```

```
Client(1025) ◀─────────── Server(20)
     │                        │
     ├──PORT 1025───────────▶│
     │◀──Data connection─────┤
```

### Passive Mode
```
Client: "I'll connect to your data port"
Server: "OK, connect to port Y"
Solution: Works through client firewalls
```

```
Client(1025)                  Server(2020)
     │                        │
     ├──PASV─────────────────▶│
     │◀──227 (192.168.1.1,2020)
     ├──Data connection──────▶│
```

## FTP Commands

| Command | Description |
|---------|-------------|
| `USER username` | Login |
| `PASS password` | Password |
| `LIST` | List files in directory |
| `RETR filename` | Download file |
| `STOR filename` | Upload file |
| `DELE filename` | Delete file |
| `PWD` | Print working directory |
| `CWD dirname` | Change directory |
| `QUIT` | End session |
| `PASV` | Enter passive mode |
| `PORT a,b,c,d,x,y` | Specify client IP:Port |

## FTP Response Codes

| Code | Meaning |
|:----:|---------|
| 1xx | Positive preliminary |
| 2xx | Positive completion |
| 3xx | Positive intermediate |
| 4xx | Transient negative |
| 5xx | Permanent negative |

| Common | Meaning |
|:------:|---------|
| 220 | Service ready |
| 221 | Service closing |
| 230 | User logged in |
| 331 | User OK, need password |
| 425 | Can't open data connection |

## Anonymous FTP

> Allows anyone to download files without a personal account.

```
Login: anonymous
Password: (your email address)
```

## FTP vs Other Transfer Methods

| Feature | FTP | HTTP (download) | SCP/SFTP |
|---------|-----|----------------|----------|
| Authentication | User/password | URL-based | SSH key |
| Encryption | **None (plain text)** | HTTPS (SSL) | **SSH (encrypted)** |
| Directory browsing | Yes | Limited | Yes |
| Resume transfers | Yes | Yes | Yes |
| Two-way | Upload + Download | Download only | Upload + Download |
| Port(s) | **21 + 20** (or dynamic) | **80/443** | **22** |

**Security note:** Like [[TELNET]], FTP sends passwords in **plain text** — use FTPS (FTP over SSL) or SFTP (SSH File Transfer Protocol) when possible.

---

## Related Notes
- [[TELNET]]
- [[EMAIL]]
- [[WWW and HTTP]]
- [[Cryptography Basics]]
