---
tags: [moc, unit-3, network-layer, transport-layer]
created: 2025-05-21
---

# 🗺️ Unit 3: Network Layer & Transport Services

> **Hours:** 12 | **Exam Weight:** ⭐⭐⭐⭐  
> **Focus:** IPv4/IPv6, ARP/DHCP, TCP/UDP, Congestion Control — **most theory-heavy unit**.

---

## 📋 Syllabus Breakdown

| Topic | Key Concepts |
|-------|-------------|
| Switching | Datagram, Virtual Circuit |
| IPv4 Addressing | Classful, Classless (CIDR), Subnetting, NAT |
| IPv6 | 128-bit, Header format, vs IPv4 |
| ARP | IP→MAC resolution, ARP cache |
| RARP | MAC→IP resolution (reverse) |
| BOOTP & DHCP | Dynamic IP assignment, DORA process |
| Delivery & Routing | Direct vs Indirect, Unicast protocols (RIP, OSPF, BGP) |
| Process-to-Process | Port numbers, Socket, Multiplexing/Demultiplexing |
| UDP | Connectionless, Header, Checksum |
| TCP | Connection-oriented, Header, 3-way handshake, Flow control |
| SCTP | Stream Control, Multihoming |
| Congestion Control | Slow Start, Congestion Avoidance, Fast Retransmit, Fast Recovery |
| QoS | Traffic shaping, Leaky Bucket, Token Bucket |

---

## 🔗 Atomic Notes

### Network Layer
- [[Switching]]
- [[Logical Addressing IPv4]]
- [[IPv6]]
- [[ARP]]
- [[RARP]]
- [[BOOTP and DHCP]]
- [[Delivery Forwarding and Unicast Routing]]

### Transport Layer
- [[Process to Process Communication]]
- [[UDP]]
- [[TCP]]
- [[SCTP]]
- [[Congestion Control]]
- [[Quality of Service]]
- [[Leaky Bucket and Token Bucket]]

---

## 📝 Important Comparisons

| Comparison | Key Points |
|-----------|------------|
| IPv4 vs IPv6 | 32 vs 128 bit, header format, security, address space |
| TCP vs UDP | Connection-oriented vs connectionless, reliable vs unreliable, header size |
| Leaky vs Token Bucket | Constant output vs burst handling, traffic shaping vs policing |
| Datagram vs Virtual Circuit | Connectionless vs connection-oriented, routing per packet vs per session |

---

## 📝 Likely Questions

1. Explain TCP header format with a diagram. (8 marks)
2. Differentiate between IPv4 and IPv6. (6 marks)
3. Explain TCP 3-way handshake and connection termination. (6 marks)
4. Explain Congestion Control mechanisms in TCP. (8 marks)
5. Explain Leaky Bucket and Token Bucket algorithms with diagrams. (6 marks)
6. Explain ARP and DHCP protocols. (6 marks)
7. Numerical: Given data, calculate TCP throughput, window size, etc. (4 marks)

---

## 🔗 Navigation
- [[_MOC Unit 2]] ← Previous Unit
- [[_MOC Unit 4]] → Continue to Unit 4
- [[_Index]] ← Back to main hub
