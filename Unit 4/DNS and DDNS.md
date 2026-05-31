---
tags: [unit-4, application-layer, dns]
created: 2025-05-21
---

# DNS (Domain Name System) and DDNS

> DNS translates **domain names** (google.com) to **IP addresses** (142.250.195.78). It's the "phonebook of the Internet."

## The Problem DNS Solves

```
Without DNS: "Visit http://142.250.195.78"
With DNS:    "Visit http://www.google.com"

Users remember names, not numbers!
```

## DNS Hierarchy

```
                    ┌──────────┐
                    │   Root   │
                    │    .     │
                    └────┬─────┘
                         │
              ┌──────────┼──────────┐
              ▼          ▼          ▼
        ┌────────┐  ┌────────┐  ┌────────┐
        │  .com  │  │  .org  │  │  .in   │  ← Top-Level Domains (TLDs)
        └───┬────┘  └────────┘  └────────┘
            │
     ┌──────┼──────┐
     ▼             ▼
  ┌──────┐     ┌──────┐
  │google│     │amazon│               ← Second-Level Domains
  └──┬───┘     └──────┘
     │
     ▼
  ┌──────┐
  │  www  │                           ← Subdomain (host)
  └──────┘
```

**Fully Qualified Domain Name (FQDN):** `www.google.com.`
- `www` = Host name
- `google` = Second-level domain
- `com` = Top-level domain (TLD)
- `.` = Root (usually omitted)

## DNS Name Servers

| Server Type | Stores | Role |
|------------|--------|------|
| **Root Server** | Root zone | Points to TLD servers (13 logical roots) |
| **TLD Server** | .com, .org, .in, etc. | Points to authoritative servers for domains |
| **Authoritative Server** | DNS records for domain | Provides actual IP address |
| **Local/Recursive Server** | Cache of queries | Resolves on behalf of clients |

## DNS Resolution Process

```
Client (PC)                  Local DNS                 Root DNS
    │                          │                          │
    ├── www.google.com ───────▶│                          │
    │                          ├── www.google.com ───────▶│
    │                          │◀───── .com TLD ──────────┤
    │                          │      server address      │
    │                          │                          │
    │                          ├── www.google.com ───────▶│
    │                          │   (to .com TLD server)   │
    │                          │◀─ google.com auth ───────┤
    │                          │    server address         │
    │                          │                          │
    │                          ├── www.google.com ───────▶│
    │                          │   (to authoritative)     │
    │                          │◀──── 142.250.195.78 ─────┤
    │                          │                          │
    │◀─── 142.250.195.78 ──────┤                          │
    │    (cached)              │                          │
```

## Types of DNS Records

| Record | Purpose | Example |
|--------|---------|---------|
| **A** | Maps hostname → IPv4 | google.com → 142.250.195.78 |
| **AAAA** | Maps hostname → IPv6 | google.com → 2607:f8b0::... |
| **CNAME** | Alias (name → name) | www → @ (canonical name) |
| **MX** | Mail server | Mail directed to mail.google.com |
| **NS** | Name server for domain | ns1.google.com |
| **PTR** | Reverse lookup (IP → name) | 78.195.250.142 → google.com |

## DDNS (Dynamic DNS)

> Automatically updates DNS records when an IP address changes — useful for devices with dynamic IPs (home networks, IoT).

**How it works:**
1. Client runs DDNS software
2. When IP changes, client notifies DDNS provider
3. DDNS provider updates DNS record
4. `myhome.ddns.net` → **always** points to current IP

## DNS Port

- **Port 53** — UDP for queries (most cases)
- **Port 53** — TCP for zone transfers (large responses)

---

## Related Notes
- [[Logical Addressing IPv4]]
- [[WWW and HTTP]]
- [[EMAIL]]
