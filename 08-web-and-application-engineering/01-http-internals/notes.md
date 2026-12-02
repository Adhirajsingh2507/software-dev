# 08.01 — HTTP Internals

> **Domain:** [08 — Web and Application Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T06 — API design (methods, status codes, caching)](../deep-dives/T06-api-design-and-integration.md)

## Learning objectives
- Explain an HTTP request end to end, including caching and TLS.

## Topic map

| Topic | What you must understand |
|---|---|
| **Request / Response Lifecycle** | DNS → TCP → TLS → request → server processing → response → rendering. |
| **HTTP Methods** | Safe and idempotent semantics; GET/POST/PUT/PATCH/DELETE. |
| **Headers** | Content negotiation, `Authorization`, `Cache-Control`, CORS headers, security headers. |
| **Cookies** | Attributes (`HttpOnly`, `Secure`, `SameSite`, `Domain`, `Path`); third-party cookie restrictions. |
| **Status Codes** | 2xx–5xx semantics; honest status codes drive retries and monitoring. |
| **Caching** | Freshness (`max-age`) vs validation (`ETag`/`If-None-Match`); `private` vs `public`; CDN caching. |
| **HTTP/1.1, HTTP/2 and HTTP/3** | Head-of-line blocking at each layer; multiplexing; QUIC over UDP. |
| **TLS and Certificates** | Handshake, SNI, chains of trust, ACME automation, HSTS. |

## Practice
- Use `curl -v` and browser devtools to trace one request to your Sajawat storefront; explain every header.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Which response header lets a CDN cache a page for 60 seconds but forbids browsers from caching it?
2. What does `SameSite=Lax` change about cross-site requests?
3. What does HTTP/2 not fix about head-of-line blocking?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Request / Response Lifecycle** — I can explain it from first principles and apply it.
- [ ] **HTTP Methods** — I can explain it from first principles and apply it.
- [ ] **Headers** — I can explain it from first principles and apply it.
- [ ] **Cookies** — I can explain it from first principles and apply it.
- [ ] **Status Codes** — I can explain it from first principles and apply it.
- [ ] **Caching** — I can explain it from first principles and apply it.
- [ ] **HTTP/1.1, HTTP/2 and HTTP/3** — I can explain it from first principles and apply it.
- [ ] **TLS and Certificates** — I can explain it from first principles and apply it.
