---
tags: [unit-2, error-detection, crc, data-link-layer]
created: 2025-05-21
---

# Cyclic Redundancy Check (CRC)

> A powerful error-detection technique based on **binary polynomial division**. Widely used in Ethernet, Wi-Fi, and storage devices.

## How CRC Works

```
Sender:
Data → Append r zeros → Divide by Generator → Compute Remainder (CRC)
                                                       ↓
Data + Remainder (codeword) ──────────────────────────▶ Transmitted

Receiver:
Received Codeword → Divide by same Generator → Remainder = 0? → No error
                                                    ≠ 0? → Error detected
```

## Step-by-Step Example

**Data:** 10110 (m = 5 bits)
**Generator (divisor):** 1101 (r+1 = 4 bits → r = 3 CRC bits)

### Step 1: Append r zeros
Data with zeros: `10110 000` (appended 3 zeros)

### Step 2: Binary Division (XOR, not subtraction)

```
            11001        ← Quotient (discarded)
          ┌────────
1101 │ 10110000
       1101             ← XOR
       ────
        1100
        1101
        ────
         0010
         0000
         ────
          0100
          0000
          ────
           1000
           1101
           ────
            101         ← Remainder = CRC code
```

### Step 3: Transmit
Codeword = Data + CRC = `10110 101`

### Step 4: Receiver checks
Receiver divides **received codeword** by the same generator (1101):
- If remainder = 0 → No error
- If remainder ≠ 0 → Error detected (request retransmission)

## CRC in Polynomial Form

Generator `1101` → Polynomial = **x³ + x² + 1**

**Standard CRC Polynomials:**

| Name | Polynomial | Width | Used In |
|------|-----------|-------|---------|
| CRC-8 | x⁸ + x² + x + 1 | 8 | ATM, Bluetooth |
| CRC-16-IBM | x¹⁶ + x¹⁵ + x² + 1 | 16 | Modbus, USB |
| CRC-32 | x³² + x²⁶ + x²³ + x²² + x¹⁶ + x¹² + x¹¹ + x¹⁰ + x⁸ + x⁷ + x⁵ + x⁴ + x² + x + 1 | 32 | **Ethernet**, WiFi, ZIP |

## Properties of CRC

- **All single-bit errors** detected if generator has ≥ 2 terms
- **All double-bit errors** detected if generator is primitive polynomial
- **Any odd number of errors** detected if generator has factor (x+1)
- **Any burst error of length ≤ r** detected
- **Burst errors of length r+1** detected with probability 1 - (1/2)^(r-1)

## CRC vs Other Methods

| Method | Bits Added | Error Detection | Implementation |
|--------|-----------|----------------|----------------|
| Parity | 1 | Odd # of errors only | Very simple (XOR) |
| Checksum | 16 | Moderate | Simple (1's complement sum) |
| **CRC** | **r (custom)** | **Excellent** | **Hardware-efficient (shift registers)** |

---

## Related Notes
- [[Error Detection and Correction]]
- [[Block Coding]]
- [[Hamming Distance]]
