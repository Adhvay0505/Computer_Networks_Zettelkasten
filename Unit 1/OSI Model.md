---
tags: [unit-1, osi-model, network-models]
created: 2025-05-21
---

# OSI Model

> **Open Systems Interconnection** — A conceptual 7-layer framework by ISO (1984) to standardize network communication.

## The 7 Layers (Top to Bottom)

```
┌─────────────────────────────────────────────────────────┐
│  7. APPLICATION LAYER                                   │
│  ─────────────────────────────────────────────────────── │
│  Interface between user applications and the network    │
│  Protocols: HTTP, FTP, SMTP, DNS, TELNET, SNMP          │
├─────────────────────────────────────────────────────────┤
│  6. PRESENTATION LAYER                                  │
│  ─────────────────────────────────────────────────────── │
│  Data translation, encryption, compression, encoding    │
│  Formats: ASCII, JPEG, MPEG, SSL/TLS                    │
├─────────────────────────────────────────────────────────┤
│  5. SESSION LAYER                                       │
│  ─────────────────────────────────────────────────────── │
│  Session management: establish, maintain, terminate     │
│  Dialog control: simplex, half-duplex, full-duplex      │
│  Protocols: NetBIOS, RPC, PPTP                          │
├─────────────────────────────────────────────────────────┤
│  4. TRANSPORT LAYER                                     │
│  ─────────────────────────────────────────────────────── │
│  End-to-end delivery, segmentation, flow control        │
│  Error recovery, multiplexing                           │
│  Protocols: TCP (reliable), UDP (unreliable)           │
├─────────────────────────────────────────────────────────┤
│  3. NETWORK LAYER                                       │
│  ─────────────────────────────────────────────────────── │
│  Logical addressing (IP), routing, packet forwarding    │
│  Protocols: IP, ARP, ICMP, Routing protocols (RIP,OSPF) │
├─────────────────────────────────────────────────────────┤
│  2. DATA LINK LAYER                                     │
│  ─────────────────────────────────────────────────────── │
│  Framing, physical addressing (MAC), error detection    │
│  Sublayers: LLC (Logical Link Control), MAC (Media Access) │
│  Protocols: Ethernet, PPP, HDLC, MAC protocols          │
├─────────────────────────────────────────────────────────┤
│  1. PHYSICAL LAYER                                      │
│  ─────────────────────────────────────────────────────── │
│  Bit transmission over physical medium                  │
│  Defines: voltage levels, timing, cable types, connectors │
│  Standards: RS-232, V.35, 100BASE-TX, USB               │
└─────────────────────────────────────────────────────────┘
```

## Key Mnemonic: **Please Do Not Throw Sausage Pizza Away**

| Letter | Layer | P'spective |
|--------|-------|------------|
| P | Physical | Bottom-Up: **P**hysical, **D**ata Link, **N**etwork, **T**ransport, **S**ession, **P**resentation, **A**pplication |
| D | Data Link | |
| N | Network | Top-Down: **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing |
| T | Transport | |
| S | Session | |
| P | Presentation | |
| A | Application | |

## Data Flow Through Layers (Encapsulation)

```
Sender Side:                                    Receiver Side:
┌─────────┐                                     ┌─────────┐
│ Data ▲  │  Application                        │ Data ▼  │  Application
├─────────┤                                     ├─────────┤
│ AH+Data │  Presentation                       │ AH+Data │  Presentation
├─────────┤                                     ├─────────┤
│ SH+...  │  Session                            │ SH+...  │  Session
├─────────┤                                     ├─────────┤
│ TH+...  │  Transport (Segments)               │ TH+...  │  Transport
├─────────┤                                     ├─────────┤
│ NH+...  │  Network (Packets)                  │ NH+...  │  Network
├─────────┤                                     ├─────────┤
│ DH+...  │  Data Link (Frames)                 │ DH+...  │  Data Link
├─────────┤                                     ├─────────┤
│ Bits ▶  │  Physical                           │ Bits    │  Physical
└─────────┘                                     └─────────┘

AH = Application Header, SH = Session Header, TH = Transport Header
NH = Network Header, DH = Data Link Header (includes Trailer)
```

**Key Concept:** Each layer adds a **header** (and sometimes a trailer) — this is called **encapsulation**.

## Layer Functions Summary

| Layer | Function | Data Unit | Device |
|-------|----------|-----------|--------|
| Application | Network services to apps | Data | Gateway |
| Presentation | Encryption, compression | Data | Gateway |
| Session | Dialog management | Data | Gateway |
| Transport | End-to-end delivery | Segment | Gateway |
| Network | Routing, logical addressing | Packet | Router |
| Data Link | Framing, MAC addressing | Frame | Switch/Bridge |
| Physical | Bit transmission | Bits | Hub/Repeater |

---

## Related Notes
- [[OSI Model vs TCP IP]]
- [[Protocols and Standards]]
- [[Data Communication Components]]
- [[Forwarding and Routing]]
