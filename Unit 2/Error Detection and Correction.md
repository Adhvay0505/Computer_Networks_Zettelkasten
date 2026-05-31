---
tags: [unit-2, data-link-layer, error-detection, error-correction]
created: 2025-05-21
---

# Error Detection and Correction

> Data can be corrupted during transmission due to noise, interference, or signal attenuation. Error detection and correction techniques help ensure data integrity.

## Types of Errors

```
Normal:   0 1 0 1 1 0 0 1 0 1
Corrupted: 0 1 0 0 1 0 0 1 0 1  ← one bit flipped
                     ↑ error
```

### 1. Single-Bit Error
- Only **one bit** in the data unit is changed
- Example: 0100 **1** 001 → 0100 **0** 001

### 2. Burst Error
- Multiple consecutive bits are changed
- **Length of burst** = number of bits from first to last corrupted bit
- Example: 0100 **100**1 → 0101 **011**1 (burst of length 3)

## Error Detection vs Correction

| Aspect | Detection | Correction |
|--------|-----------|------------|
| **Goal** | Know that an error occurred | Know which bit(s) are wrong AND fix them |
| **Overhead** | Lower (fewer redundant bits) | Higher (more redundant bits) |
| **Mechanism** | Checksum, CRC, Parity | Hamming Code, Forward Error Correction (FEC) |
| **Retransmission** | Required if error detected | Not required (if corrected) |

## General Principle

```
Sender:                Receiver:
Data → [Encoder] → Data + Redundancy → [Decoder] → Data (or error)
           ↑                              ↓
       Redundancy                    Check if error
         bits                         using same rule

If no error → accept data
If error → reject and request retransmission (or correct if possible)
```

## Key Terminology

- **Code:** The complete set of valid data+redundancy combinations
- **Codeword:** A specific valid combination
- **Redundancy:** Extra bits added for error checking
- **d_min:** Minimum [[Hamming Distance]] between any two codewords

### Detection/Correction Capability

> With minimum Hamming distance d_min:
> - Max errors that can be **detected** = d_min − 1
> - Max errors that can be **corrected** = ⌊(d_min − 1)/2⌋

## Three Main Error Detection/Correction Methods

1. [[Block Coding]] — Adding parity/redundant bits in blocks
2. [[Hamming Distance]] — Measure of dissimilarity between codewords
3. [[Cyclic Redundancy Check]] — Polynomial division for robust detection

---

## Related Notes
- [[Block Coding]]
- [[Hamming Distance]]
- [[Cyclic Redundancy Check]]
- [[Flow Control and Error Control]]
