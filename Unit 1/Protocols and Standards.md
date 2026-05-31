---
tags: [unit-1, protocols, standards]
created: 2025-05-21
---

# Protocols and Standards

## Protocol

> A **protocol** is a set of rules that govern data communication between devices.

### Key Elements of a Protocol

| Element | Description | Example |
|---------|-------------|---------|
| **Syntax** | Structure/format of data | Header format, packet structure |
| **Semantics** | Meaning of each section | What a SYN flag means in TCP |
| **Timing** | When data should be sent & how fast | Speed matching, sequencing |

### Why Protocols are Needed
1. **Formatting** — Both sides must understand the data format
2. **Error handling** — Detect and recover from errors
3. **Flow control** — Prevent fast sender from overwhelming slow receiver
4. **Addressing** — Identify source and destination
5. **Sequencing** — Reorder packets that arrive out of order

## Standards

> **Standards** are agreed-upon specifications that ensure interoperability between different vendors' equipment.

### Types of Standards

| Type | Description | Examples |
|------|-------------|---------|
| **De jure** | Formal, legal standards approved by recognized bodies | IEEE 802.3 (Ethernet), ISO/OSI |
| **De facto** | Standards that emerged through market dominance | TCP/IP, HTTP, Windows |

### Standards Organizations

| Organization | Full Name | Focus Area |
|-------------|-----------|------------|
| **ISO** | International Organization for Standardization | OSI Model, quality standards |
| **IEEE** | Institute of Electrical and Electronics Engineers | 802.x LAN standards (Ethernet, WiFi) |
| **IETF** | Internet Engineering Task Force | Internet protocols (TCP/IP, HTTP) |
| **ITU-T** | International Telecommunication Union | Telecom standards (V-series, X-series) |
| **ANSI** | American National Standards Institute | US standards, FDDI |

---

## Related Notes
- [[OSI Model]]
- [[OSI Model vs TCP IP]]
- [[Data Communication Components]]
