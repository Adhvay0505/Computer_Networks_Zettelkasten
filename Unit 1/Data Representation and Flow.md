---
tags: [unit-1, fundamentals, data-flow]
created: 2025-05-21
---

# Data Representation and Flow

## Data Representation

Data can be represented in different forms depending on the medium:

| Form | Examples | Used In |
|------|----------|---------|
| **Text** | ASCII, Unicode (UTF-8, UTF-16) | Emails, documents |
| **Numbers** | Binary integers, floating-point | Databases, computations |
| **Images** | Bitmap (BMP, PNG), Vector (SVG) | Graphics, photos |
| **Audio** | WAV, MP3, AAC | Voice calls, music |
| **Video** | MPEG, H.264, H.265 | Streaming, video calls |

## Data Flow Modes

The direction of data transmission between two devices:

```
Simplex:     ────▶  One direction only (e.g., TV broadcast)
Half-Duplex: ◀───▶  Both directions, one at a time (e.g., Walkie-talkie)
Full-Duplex: ◀═══▶  Both directions simultaneously (e.g., Telephone)
```

### 1. Simplex
- **Direction:** Unidirectional
- **Example:** Keyboard → Computer, TV/Radio broadcast
- **Pros:** Simple, no need for coordination
- **Cons:** No feedback channel

### 2. Half-Duplex
- **Direction:** Bidirectional, but one at a time
- **Example:** Walkie-talkie, CB radio
- **Pros:** Efficient use of single channel
- **Cons:** Turnaround time overhead

### 3. Full-Duplex
- **Direction:** Bidirectional, simultaneous
- **Example:** Telephone, Ethernet (with twisted pair)
- **Pros:** Highest throughput, no turnaround delay
- **Cons:** Requires separate channels or echo cancellation

---

## Related Notes
- [[Data Communication Components]]
- [[Physical Media]]
- [[Packet Switching]]
