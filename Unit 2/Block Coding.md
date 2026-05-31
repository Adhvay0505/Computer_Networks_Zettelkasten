---
tags: [unit-2, data-link-layer, error-detection, block-coding]
created: 2025-05-21
---

# Block Coding

> A method of error detection where data is divided into blocks, and redundant bits are added to each block.

## How Block Coding Works

```
k bits (Data)   →   Encoder   →   n bits (Codeword)
                                    ↑
                                r = n - k redundant bits

k = number of data bits
n = number of total bits in codeword
r = n - k = number of redundant/parity bits
```

## 4B/5B Encoding (Example)

- **Input:** 4 bits of data
- **Output:** 5 bits
- **Efficiency:** 4/5 = 80%
- **Purpose:** Ensures enough transitions for clock synchronization (used in 100BASE-TX Fast Ethernet)

| 4-bit Data | 5-bit Code |
|:----------:|:----------:|
| 0000 | 11110 |
| 0001 | 01001 |
| 0010 | 10100 |
| 0011 | 10101 |
| ... | ... |
| 1111 | 11101 |

**Special codes:** Used for control (Idle, Start of Stream, End of Stream, Error)

## 8B/10B Encoding
- **Input:** 8 bits → **Output:** 10 bits
- **Efficiency:** 80%
- **Used in:** Gigabit Ethernet, Fibre Channel, USB 3.0
- **Purpose:** DC-balance, clock recovery, error detection

## Parity Check (Simple Block Code)

### Even Parity
```  
Data: 1 0 1 1 0 0 1
Parity bit: (1+0+1+1+0+0+1) = 4 (even) → parity = 0
Codeword: 1 0 1 1 0 0 1 0
```

### Odd Parity
```  
Data: 1 0 1 1 0 0 1
Parity bit: (1+0+1+1+0+0+1) = 4 (even) → parity = 1 (to make odd)
Codeword: 1 0 1 1 0 0 1 1
```

**Limitation:** Parity can detect **odd number** of errors only. Even number of errors → parity passes.

## Two-Dimensional Parity (Longitudinal Redundancy Check)

```
Data bits:          Row parity
1 0 1 1 0 0 1  |   0
0 1 0 1 1 0 0  |   1
1 1 0 0 1 1 0  |   0
────────────────┼───
Col parity:       ↓
0 0 1 0 0 1 1      1
```

- Adds parity for **both rows and columns**
- Can detect and **correct** single-bit errors!
- More robust than simple parity

---

## Related Notes
- [[Error Detection and Correction]]
- [[Hamming Distance]]
- [[Cyclic Redundancy Check]]
