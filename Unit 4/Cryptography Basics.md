---
tags: [unit-4, security, cryptography]
created: 2025-05-21
---

# Cryptography Basics

> **Cryptography** is the practice of securing communication by encoding data so that only authorized parties can understand it. Foundation of network security.

## Key Concepts

| Term | Definition |
|------|-----------|
| **Plaintext** | Original readable message |
| **Ciphertext** | Encrypted (unreadable) message |
| **Encryption** | Plaintext → Ciphertext |
| **Decryption** | Ciphertext → Plaintext |
| **Cipher** | Algorithm that performs encryption/decryption |
| **Key** | Secret value used in encryption/decryption |

## Symmetric Key Cryptography

> Same key used for **both encryption and decryption**.

```
                    Shared Key (K)
                    ┌────────┐
                    │   K    │
                    └───┬────┘
                        │
    ┌──────┐    ┌───────▼───────┐    ┌──────┐
    │Hello │───▶│  Encryption   │───▶│#@$% │───▶
    │(Plain│    │  (AES, DES)   │    │(Ciph)│    │
    └──────┘    └───────────────┘    └──────┘    │
                        │                        │
    ┌──────┐    ┌───────▼───────┐    ┌──────┐    │
    │Hello │◀───│  Decryption   │◀───│#@$% │◀───┘
    │(Plain│    │  (AES, DES)   │    │(Ciph)│
    └──────┘    └───────────────┘    └──────┘
```

### Algorithms
| Algorithm | Key Size | Block Size | Security |
|-----------|:--------:|:----------:|:--------:|
| **DES** | 56 bits | 64 bits | ❌ (broken) |
| **3DES** | 112/168 bits | 64 bits | ⚠️ (aging) |
| **AES** | 128/192/256 bits | 128 bits | ✅ (secure) |

### Pros and Cons
| Pros | Cons |
|------|------|
| Fast (efficient for bulk data) | Key distribution problem |
| Well-studied algorithms | Both parties need same key |
| Less computational overhead | N parties → N² keys needed |

## Asymmetric Key Cryptography (Public Key)

> Uses **two keys**: Public key (encrypt) and Private key (decrypt).

```
                          ┌────────────────┐
                          │  Bob's Keys    │
                          │ Public: PK_Bob │
                          │ Private: SK_Bob│
                          └────────────────┘
```

### Encryption Process

```
Alice                                Bob
┌──────┐              ┌──────┐
│Hello │──▶Encrypt──▶│#@$% │──▶Decrypt──▶│Hello│
│Plain │   PK_Bob    │Ciph │   SK_Bob   │Plain│
└──────┘              └──────┘           └──────┘
```

### Algorithms
| Algorithm | Key Size | Use |
|-----------|:--------:|-----|
| **RSA** | 1024–4096 bits | Encryption, Digital signatures |
| **ECC** | 224–521 bits | Same security as RSA with smaller keys |
| **Diffie-Hellman** | Variable | Key exchange (not encryption) |

### Pros and Cons
| Pros | Cons |
|------|------|
| Solves key distribution | Much slower than symmetric |
| N parties → N key pairs | Larger key sizes needed |
| Enables digital signatures | Limited message size (RSA) |

## Hybrid Cryptography (Best of Both)

> Use **asymmetric** to exchange a **symmetric key**, then use **symmetric** for bulk data.

```
1. Alice gets Bob's public key (PK_Bob)
2. Alice generates random symmetric key (K_sym)
3. Alice encrypts K_sym with PK_Bob → send
4. Bob decrypts K_sym with SK_Bob
5. Both use K_sym for AES encryption (fast!)
```

**Used in:** TLS/SSL (HTTPS), SSH, PGP

## Digital Signature

> Proves **authenticity** and **integrity** — verifies that a message is really from the claimed sender.

```
Sender:                             Receiver:
1. Hash message (SHA-256)           1. Receive message + signature
2. Encrypt hash with PRIVATE key    2. Decrypt hash with PUBLIC key
   → This is the SIGNATURE            → Get hash from sender
3. Send message + signature         3. Hash message locally
                                    4. Compare hashes
                                       Match? → Authentic ✓
```

## Hash Functions

> One-way functions that produce a fixed-size output (digest) from any input.

| Algorithm | Output | Security |
|-----------|:------:|:--------:|
| **MD5** | 128 bits | ❌ (collision found) |
| **SHA-1** | 160 bits | ❌ (collision found) |
| **SHA-256** | 256 bits | ✅ (secure) |
| **SHA-3** | Variable | ✅ (newest standard) |

**Properties:**
- **Deterministic:** Same input → same output
- **One-way:** Cannot reverse hash to get input
- **Collision-resistant:** Hard to find two inputs with same hash

## Digital Certificate

> Binds a **public key** to an **identity** (person, organization). Issued by a **Certificate Authority (CA)**.

```
Certificate Contents:
┌─────────────────────────────────┐
│ Serial Number: 123456          │
│ Subject: example.com           │
│ Issuer: Let's Encrypt          │
│ Valid From: Jan 1 2025         │
│ Valid Until: Apr 1 2025        │
│ Public Key: 04:AB:CD:...       │
│ Digital Signature: (CA signs)  │
└─────────────────────────────────┘
```

**Chain of Trust:** Root CA → Intermediate CA → Server Certificate

---

## Related Notes
- [[Firewalls]]
- [[WWW and HTTP]]
- [[FTP]]
- [[TELNET]]
