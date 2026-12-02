# 10.03 — Authentication

> **Domain:** [10 — Advanced Backend Engineering](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.
>
> 📘 **Full deep dive already written:** [T07 — Security engineering](../../13-cybersecurity-and-application-security/deep-dives/T07-security-engineering.md)

## Learning objectives
- Implement and reason about every mainstream authentication mechanism securely.

## Topic map

| Topic | What you must understand |
|---|---|
| **Password Authentication** | Argon2id/bcrypt, breached-password checks, rate limiting, reset flows. |
| **Session-Based Authentication** | Server-side sessions, secure cookies, rotation on login, revocation. |
| **JWT** | Structure, signature algorithms, `exp`/`aud`/`iss` validation, short-lived access + rotating refresh tokens. |
| **OAuth 2.0** | Delegated authorisation; roles; Authorization Code + PKCE; scopes. |
| **OpenID Connect** | The identity layer on OAuth; ID tokens; discovery; userinfo. |
| **Multi-Factor Authentication** | TOTP, push, WebAuthn; recovery codes; step-up auth. |
| **Passkeys** | WebAuthn/FIDO2 public-key credentials; phishing resistance; synced vs device-bound. |
| **Single Sign-On** | One login across apps via an IdP (OIDC/SAML). |

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why is OAuth 2.0 alone not an authentication protocol?
2. How do you revoke a JWT before it expires?
3. What makes passkeys phishing-resistant?

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Password Authentication** — I can explain it from first principles and apply it.
- [ ] **Session-Based Authentication** — I can explain it from first principles and apply it.
- [ ] **JWT** — I can explain it from first principles and apply it.
- [ ] **OAuth 2.0** — I can explain it from first principles and apply it.
- [ ] **OpenID Connect** — I can explain it from first principles and apply it.
- [ ] **Multi-Factor Authentication** — I can explain it from first principles and apply it.
- [ ] **Passkeys** — I can explain it from first principles and apply it.
- [ ] **Single Sign-On** — I can explain it from first principles and apply it.
