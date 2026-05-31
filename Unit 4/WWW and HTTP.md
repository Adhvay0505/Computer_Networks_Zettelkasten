---
tags: [unit-4, application-layer, http, www]
created: 2025-05-21
---

# WWW and HTTP

> The **World Wide Web (WWW)** is a system of interlinked hypertext documents accessed via the Internet. **HTTP** (Hypertext Transfer Protocol) is the protocol that powers the web.

## HTTP Basics

| Property | Value |
|----------|-------|
| **Port** | **80** (HTTP), **443** (HTTPS) |
| **Transport** | TCP |
| **Model** | Client-Server (Request-Response) |
| **Stateless** | Each request is independent |
| **Version** | HTTP/1.0, HTTP/1.1, HTTP/2.0, HTTP/3.0 |

## HTTP Request Message

```
Request Line:  GET /index.html HTTP/1.1
Headers:       Host: www.example.com
               User-Agent: Mozilla/5.0
               Accept: text/html
               Accept-Language: en-US

Body:          (empty for GET, data for POST)
```

### Request Methods

| Method | Description | Idempotent? |
|--------|-------------|:-----------:|
| **GET** | Retrieve resource | ✅ |
| **HEAD** | Get headers only (no body) | ✅ |
| **POST** | Submit data (creates resource) | ❌ |
| **PUT** | Update/replace resource | ✅ |
| **DELETE** | Delete resource | ✅ |
| **PATCH** | Partial update | ❌ |
| **OPTIONS** | Check available methods | ✅ |

## HTTP Response Message

```
Status Line:   HTTP/1.1 200 OK
Headers:       Content-Type: text/html
               Content-Length: 1234
               Date: Mon, 21 May 2025 10:00:00 GMT
               Server: Apache/2.4.1
               Set-Cookie: session_id=abc123

Body:          <html><body>Hello World!</body></html>
```

### Status Codes

| Code Range | Category | Examples |
|:----------:|----------|----------|
| **1xx** | Informational | 100 Continue |
| **2xx** | **Success** | **200 OK**, 201 Created, 204 No Content |
| **3xx** | Redirection | **301 Moved Permanently**, 302 Found, 304 Not Modified |
| **4xx** | **Client Error** | **400 Bad Request**, **401 Unauthorized**, **403 Forbidden**, **404 Not Found** |
| **5xx** | **Server Error** | **500 Internal Server Error**, 502 Bad Gateway, 503 Service Unavailable |

## HTTP Evolution

### HTTP/1.0 (1996)
- **Non-persistent connections** — one TCP connection per request
- Each object (HTML, images, CSS) needs separate connection

### HTTP/1.1 (1999)
- **Persistent connections** — multiple requests over one TCP connection
- **Pipelining** — send multiple requests without waiting for responses
- **Host header** — required (virtual hosting)
- **Chunked transfer encoding**

### HTTP/2.0 (2015)
- **Binary protocol** — not text-based like 1.x
- **Multiplexing** — multiple streams over single connection
- **Header compression** — HPACK (reduces overhead)
- **Server push** — server sends resources client might need
- **Stream prioritization**

### HTTP/3.0 (2022)
- Uses **QUIC** (UDP-based) instead of TCP
- Faster connection establishment (0-RTT)
- Better performance on lossy networks

## HTTP vs HTTPS

| Feature | HTTP | HTTPS |
|---------|------|-------|
| Port | **80** | **443** |
| Encryption | **None** | **SSL/TLS** |
| Authentication | None | Server certificate |
| Integrity | None | Message authentication |
| Performance | Faster | Slightly slower (encryption overhead) |

## Cookies

> HTTP is **stateless** — cookies enable **stateful** sessions.

```
Server: Set-Cookie: session_id=abc123; Max-Age=3600; HttpOnly
Client: Cookie: session_id=abc123

Uses: Session management, Personalization, Tracking
```

## Caching

> Reduces server load and improves response time.

| Cache Type | Location | Example |
|-----------|----------|---------|
| **Browser cache** | Client | Images, CSS cached locally |
| **Proxy cache** | Intermediate | ISP or corporate proxy |
| **CDN cache** | Edge servers | Cloudflare, Akamai |

**Caching headers:** `Cache-Control: max-age=3600`, `ETag: "abc123"`, `Last-Modified`

---

## Related Notes
- [[DNS and DDNS]]
- [[FTP]]
- [[EMAIL]]
- [[Cryptography Basics]]
