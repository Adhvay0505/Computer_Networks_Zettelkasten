---
tags: [unit-4, security, firewalls]
created: 2025-05-21
---

# Firewalls

> A **firewall** is a network security device that monitors and controls incoming and outgoing network traffic based on predetermined security rules. Acts as a barrier between trusted (internal) and untrusted (external) networks.

## Firewall Concept

```
Untrusted Network          Firewall          Trusted Network
   (Internet)                                  (Internal)
┌──────────────┐       ┌────────────┐       ┌──────────────┐
│              │       │  Filter    │       │              │
│  Attacker    │──────▶│  Traffic   │──────▶│  Safe        │
│  Public      │       │  Block X   │       │  Private     │
│  Traffic     │       │  Allow Y   │       │  Network     │
└──────────────┘       └────────────┘       └──────────────┘
```

## Types of Firewalls

### 1. Packet Filter Firewall (Stateless)
> Examines each packet individually — checks **header fields** only.

**Criteria:**
- Source IP, Destination IP
- Source Port, Destination Port
- Protocol type (TCP, UDP, ICMP)
- Flags (SYN, ACK, etc.)

```
Rules:
1. ALLOW inbound TCP 80 (HTTP)
2. ALLOW inbound TCP 443 (HTTPS)
3. ALLOW outbound TCP ephemeral ports (responses)
4. DENY ALL ELSE
```

**Pros:** Fast, simple, low overhead  
**Cons:** No context, can't detect application-layer attacks, no state tracking

### 2. Stateful Firewall
> Maintains **connection state** — tracks ongoing connections.

**How it works:**
- Creates **state table** entry when connection starts (e.g., SYN)
- Automatically allows **return traffic** for established connections
- Removes entry when connection ends

```
State Table:
┌────────┬──────────┬────────┬──────────┬──────┐
│ Src IP │ Src Port │ Dst IP │ Dst Port │State │
├────────┼──────────┼────────┼──────────┼──────┤
│10.0.0.5│ 55000    │ 93.184.│ 80       │ESTAB │
│        │          │ 216.34 │          │      │
└────────┴──────────┴────────┴──────────┴──────┘
```

**Pros:** Better security (understands connection context), automated return traffic  
**Cons:** Slightly more overhead, more complex

### 3. Application Gateway (Proxy Firewall)
> Intercepts and inspects traffic at the **application layer**.

**How it works:**
- Client connects to **proxy** (not directly to server)
- Proxy inspects application data
- If valid, proxy creates a new connection to server

```
Client ──▶ Proxy (inspects HTTP body) ──▶ Server
                ↑                      ↑
         "GET /index.html"     "GET /index.html"
         Block if SQL injection   Forward if OK
```

**Pros:** Deep inspection, can block specific application attacks  
**Cons:** Slower, resource-intensive, per-application support needed

## Comparison

| Feature | Packet Filter | Stateful | Application Gateway |
|---------|:------------:|:--------:|:------------------:|
| **Speed** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ |
| **Security** | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **State tracking** | ❌ | ✅ | ✅ |
| **App-layer inspection** | ❌ | ❌ | ✅ |
| **Complexity** | Low | Medium | High |
| **Transparent to users** | ✅ | ✅ | ❌ (needs proxy config) |

## Firewall Deployment Types

### Network Firewall
- Deployed at network perimeter
- Protects entire network
- Hardware or software appliance

### Host-Based Firewall
- Runs on individual hosts (Windows Firewall, iptables)
- Protects only that device
- Software-based

## Common Firewall Rules

```
# Block specific IP
DENY from 203.0.113.5 to any

# Allow web traffic
ALLOW from any to server:80 (HTTP)
ALLOW from any to server:443 (HTTPS)

# Block outgoing to risky ports
DENY from any to any:23 (TELNET)

# Allow SSH from admin subnet only
ALLOW from 10.0.0.0/24 to server:22 (SSH)

# Default: deny all
DENY any → any (last rule)
```

## Firewall Limitations
- Cannot block attacks that don't pass through it (internal threats)
- Cannot protect against **insider threats** or social engineering
- Cannot block attacks exploiting **authorized** protocols
- Cannot protect against **zero-day** vulnerabilities not yet known
- Firewalls are just **one layer** of defense (defense-in-depth)

---

## Related Notes
- [[Cryptography Basics]]
- [[TELNET]]
- [[SNMP]]
