---
tags: [unit-4, application-layer, email, smtp]
created: 2025-05-21
---

# EMAIL (Electronic Mail)

> One of the oldest and most used Internet applications. Uses multiple protocols: **SMTP** for sending, **POP3/IMAP** for receiving.

## Email Architecture

```
                     ┌──────────────┐
                     │   Mail       │
                     │   Server     │
                     │  (SMTP)      │
                     └──────┬───────┘
                            │
          ┌─────────────────┼─────────────────┐
          │                 │                 │
          ▼                 ▼                 ▼
   ┌────────────┐    ┌────────────┐    ┌────────────┐
   │  User A    │    │  User B    │    │  User C    │
   │ (Sender)   │    │(Receiver)  │    │(Receiver)  │
   │  MUA       │    │   MUA      │    │   MUA      │
   └────────────┘    └────────────┘    └────────────┘
         │                 │                 │
         │  SMTP          │  POP3/IMAP      │  POP3/IMAP
         │                 │                 │
         ▼                 ▼                 ▼
   ┌────────────┐    ┌────────────┐    ┌────────────┐
   │  Sender's  │    │ Receiver's │    │ Receiver's │
   │  Mail      │───▶│  Mail      │    │  Mail      │
   │  Server    │    │  Server    │    │  Server    │
   └────────────┘    └────────────┘    └────────────┘
```

**MUA** = Mail User Agent (Outlook, Thunderbird, Gmail web)  
**MTA** = Mail Transfer Agent (SMTP server)  
**MDA** = Mail Delivery Agent (delivers to mailbox)

## SMTP (Simple Mail Transfer Protocol)

| Property | Value |
|----------|-------|
| **Port** | **25** (default), 587 (submission) |
| **Transport** | TCP |
| **Direction** | Push (sender → server → receiver server) |
| **Format** | ASCII commands/responses |

### SMTP Commands

| Command | Description |
|---------|-------------|
| `HELO` | Identify sender |
| `MAIL FROM:` | Sender's email address |
| `RCPT TO:` | Recipient's email address |
| `DATA` | Begin message content |
| `QUIT` | End session |

### SMTP Session Example

```
S: 220 mail.example.com SMTP
C: HELO client.example.com
S: 250 Hello client.example.com
C: MAIL FROM:<alice@example.com>
S: 250 OK
C: RCPT TO:<bob@test.com>
S: 250 OK
C: DATA
S: 354 Start mail input; end with <CRLF>.<CRLF>
C: From: Alice <alice@example.com>
C: To: Bob <bob@test.com>
C: Subject: Hello
C:
C: This is the email body.
C: .
S: 250 OK: message accepted
C: QUIT
```

## POP3 (Post Office Protocol v3)

| Property | Value |
|----------|-------|
| **Port** | **110** (plain), 995 (SSL) |
| **Transport** | TCP |
| **Direction** | Pull (download from server) |
| **Model** | **Download-and-delete** (by default) |

**Typical POP3 flow:**
1. Client connects → server sends greeting
2. Authentication (USER + PASS)
3. Client lists and downloads messages
4. Messages are deleted from server

## IMAP (Internet Message Access Protocol)

| Property | Value |
|----------|-------|
| **Port** | **143** (plain), 993 (SSL) |
| **Transport** | TCP |
| **Direction** | Pull (read from server) |
| **Model** | **Keep messages on server** |

**IMAP features POP3 lacks:**
- **Server-side folders** — organize mail on server
- **Partial fetch** — read headers first, body later
- **Multiple clients** — consistent view from phone, laptop, etc.
- **Search on server** — no need to download everything

## POP3 vs IMAP

| Feature | POP3 | IMAP |
|---------|------|------|
| Storage | **Download to client** | Keep on **server** |
| Multiple devices | ❌ (messages deleted from server) | ✅ (sync across devices) |
| Server folders | ❌ | ✅ |
| Partial download | ❌ (download entire) | ✅ (headers first) |
| Offline access | ✅ (downloaded) | Limited (cached) |
| Server storage | Low | **High** |
| Best for | **Single device, small storage** | **Multiple devices, webmail** |

## MIME (Multipurpose Internet Mail Extensions)

> Extends SMTP to support non-ASCII data (attachments, images, etc.).

```
Before MIME: Only ASCII text (7-bit)
With MIME: Images, audio, video, multi-part messages
```

**MIME Headers:**
- `MIME-Version: 1.0`
- `Content-Type: multipart/mixed; boundary="boundary123"`
- `Content-Transfer-Encoding: base64`

**Content Types:**
| Type | Examples |
|------|----------|
| `text/plain` | Plain text |
| `text/html` | HTML email |
| `image/jpeg`, `image/png` | Images |
| `application/pdf` | Attachments |
| `multipart/mixed` | Mixed content |

## Email Flow Summary

```
Sender MUA ──SMTP──▶ Sender MTA ──SMTP──▶ Receiver MDA
                                              │
                                              │ POP3/IMAP
                                              ▼
                                         Receiver MUA
```

---

## Related Notes
- [[DNS and DDNS]]
- [[FTP]]
- [[TELNET]]
- [[WWW and HTTP]]
