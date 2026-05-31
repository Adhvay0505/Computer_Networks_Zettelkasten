---
tags: [unit-2, error-detection, error-correction, hamming]
created: 2025-05-21
---

# Hamming Distance

> The **Hamming Distance** between two codewords is the **number of bit positions** in which they differ. Named after Richard Hamming.

## Definition

> **d(x, y) = number of positions where bits differ**

**Example:**
```
Codeword A: 1 0 1 1 0
Codeword B: 1 1 0 1 0
              ↑ ↑
              Positions 2 and 3 differ → d(A, B) = 2
```

## Minimum Hamming Distance (d_min)

> **d_min** = the smallest Hamming distance between **any two valid codewords** in a coding scheme.

**Example — Simple Parity Check:**
```
Valid codewords (even parity, 4 data bits):
00000  00011  00101  00110  ...
                 ↑
Any two valid codewords differ in at least 2 bits
→ d_min = 2
```

## Error Detection and Correction Capability

### Detection
> Maximum number of errors that can be **detected** = **d_min − 1**

**Example:** If d_min = 4, we can detect up to 3 errors.

### Correction
> Maximum number of errors that can be **corrected** = **⌊(d_min − 1)/2⌋**

**Example:** If d_min = 4, we can correct up to 1 error.

### Visual Representation

```
d_min = 3:
Valid A    Invalid   Valid B
  ●────────○────────●
   ◀── 1 ──▶◀── 1 ──▶
   errors     errors
```

## Hamming Code

> A method to achieve d_min = 3 with minimum redundant bits.

**Formula:**
> **2^r ≥ m + r + 1**
> - m = number of data bits
> - r = number of redundant bits

**Example — (7,4) Hamming Code:**
- m = 4 data bits, r = 3 redundant bits
- 2^3 = 8 ≥ 4 + 3 + 1 = 8 ✓

### Redundant Bit Positions (Powers of 2)
```
Bit position:  7  6  5  4  3  2  1
              ┌──┬──┬──┬──┬──┬──┬──┐
              │D7│D6│D5│R4│D3│R2│R1│
              └──┴──┴──┴──┴──┴──┴──┘
```
- R1 (position 1): checks positions 1, 3, 5, 7
- R2 (position 2): checks positions 2, 3, 6, 7
- R4 (position 4): checks positions 4, 5, 6, 7

### Error Correction with Hamming Code
1. Calculate check bits at receiver
2. If check bits ≠ 0, the value indicates the **bit position with error**
3. Flip that bit to correct

**Problem:** Data = 1011, find Hamming code.
**Solution:**
- Bits: D7=1, D6=0, D5=1, D3=1
- R1 = D7⊕D5⊕D3 = 1⊕1⊕1 = 1
- R2 = D7⊕D6⊕D3 = 1⊕0⊕1 = 0
- R4 = D7⊕D6⊕D5 = 1⊕0⊕1 = 0
- Codeword: 1 0 1 0 1 0 1

---

## Related Notes
- [[Error Detection and Correction]]
- [[Block Coding]]
- [[Cyclic Redundancy Check]]
