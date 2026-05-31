---
tags: [moc, unit-2, data-link-layer]
created: 2025-05-21
---

# 🗺️ Unit 2: Data Link Layer Design Issues

> **Hours:** 12 | **Exam Weight:** ⭐⭐⭐⭐  
> **Focus:** Error detection/correction, flow control, MAC protocols — **heaviest numerical section**.

---

## 📋 Syllabus Breakdown

| Topic | Key Concepts |
|-------|-------------|
| Error Detection & Correction | Parity bits, Checksum, CRC, Hamming Code |
| Block Coding | 4B/5B, 8B/10B encoding |
| Hamming Distance | Minimum Hamming distance, d_min for detection/correction |
| CRC | Polynomial division, Generator, Checksum |
| Stop & Wait | Sender waits for ACK, utilization formula |
| Go-Back-N ARQ | Sliding window, cumulative ACK, retransmit all |
| Selective Repeat ARQ | Individual ACK, retransmit only lost frame |
| Sliding Window | Sender/Receiver window, sequence numbers |
| Piggybacking | Combining data + ACK in same frame |
| Pure ALOHA | Vulnerable time = 2×T_fr, throughput = G×e^(-2G) |
| Slotted ALOHA | Vulnerable time = T_fr, throughput = G×e^(-G) |
| CSMA/CD | Listen before talk, detect collision, exponential backoff |
| CSMA/CA | Used in WiFi, avoids collision via RTS/CTS |

---

## 🔗 Atomic Notes

### Error Detection & Correction
- [[Error Detection and Correction]]
- [[Block Coding]]
- [[Hamming Distance]]
- [[Cyclic Redundancy Check]]

### Flow Control Protocols
- [[Flow Control and Error Control]]
- [[Stop and Wait Protocol]]
- [[Go-Back-N ARQ]]
- [[Selective Repeat ARQ]]
- [[Sliding Window Protocol]]
- [[Piggybacking]]

### Multiple Access Protocols
- [[Random Access Protocols]]
- [[Pure ALOHA]]
- [[Slotted ALOHA]]
- [[CSMA CD]]
- [[CSMA CA]]

---

## 📝 Key Formulas to Remember

| Formula | For |
|---------|-----|
| d_min ≥ e+1 | Detect *e* errors |
| d_min ≥ 2t+1 | Correct *t* errors |
| Hamming code: 2^r ≥ m+r+1 | Redundant bits *r* for data bits *m* |
| U = 1 / (1 + 2a) | Stop & Wait utilization (a = T_p / T_t) |
| G × e^(-2G) | Pure ALOHA throughput |
| G × e^(-G) | Slotted ALOHA throughput (max 0.368) |
| T_t = L/B | Transmission time |
| T_p = d/v | Propagation time |

---

## 📝 Likely Questions

1. Explain CRC with an example. Compute CRC for a given dataword and divisor. (8 marks)
2. Explain Hamming code. Find the redundant bits and show error correction. (6 marks)
3. Differentiate Go-Back-N and Selective Repeat ARQ. (6 marks)
4. Derive the throughput of Pure ALOHA and Slotted ALOHA. (6 marks)
5. Explain CSMA/CD with a diagram. (6 marks)
6. Calculate efficiency of Stop-and-Wait protocol given bandwidth and distance. (4 marks)

---

## 🔗 Navigation
- [[_MOC Unit 1]] ← Previous Unit
- [[_MOC Unit 3]] → Continue to Unit 3
- [[_Index]] ← Back to main hub
