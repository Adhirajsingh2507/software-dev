# 13.02 — Cryptography

> **Domain:** [13 — Cybersecurity and Application Security](../README.md)
>
> **Status:** 📝 Outline — the full mentor-template lesson (Goal → Why → Intuition → Theory → Example → Implementation → Mistakes → Performance → Applications → Interview → Research → Summary → Quiz → Challenge) is written when you start this group.

## Learning objectives
- Use cryptographic primitives correctly — never invent them.

## Topic map

| Topic | What you must understand |
|---|---|
| **Symmetric Encryption** | AES-GCM (authenticated encryption), ChaCha20-Poly1305; key and nonce management. |
| **Asymmetric Encryption** | RSA, elliptic curves; public/private keys; slow — used for key exchange and signatures. |
| **Hashing** | SHA-256 for integrity; password hashing (Argon2id) is different; HMAC for keyed integrity. |
| **Digital Signatures** | Ed25519, ECDSA, RSA-PSS; integrity + authenticity + non-repudiation. |
| **Key Exchange** | Diffie-Hellman/ECDHE; forward secrecy. |
| **PKI** | Certificate authorities, chains of trust, revocation (CRL, OCSP), certificate transparency. |
| **Certificates** | X.509 fields, SANs, validity, private CAs, mTLS. |
| **TLS** | The TLS 1.3 handshake; cipher suites; why TLS 1.0/1.1 are deprecated. |
| **Key Management** | KMS/HSM, envelope encryption, rotation, crypto-shredding. |

## Practice
- Encrypt and decrypt with AES-GCM in Node's `crypto`, then show what goes wrong when a nonce is reused.
- Run your own private CA with `openssl` and set up mTLS between two services.

## Quiz — answer *before* studying, then again after (no answers here: bring them to a session)
1. Why must a GCM nonce never be reused with the same key?
2. What does forward secrecy protect against?
3. Why is SHA-256 alone wrong for storing passwords?

## Resources
- *Serious Cryptography* — Aumasson; *Cryptography Engineering* — Ferguson, Schneier, Kohno.

## Mastery checklist (tick only with evidence: code, lab, or explanation given without notes)
- [ ] **Symmetric Encryption** — I can explain it from first principles and apply it.
- [ ] **Asymmetric Encryption** — I can explain it from first principles and apply it.
- [ ] **Hashing** — I can explain it from first principles and apply it.
- [ ] **Digital Signatures** — I can explain it from first principles and apply it.
- [ ] **Key Exchange** — I can explain it from first principles and apply it.
- [ ] **PKI** — I can explain it from first principles and apply it.
- [ ] **Certificates** — I can explain it from first principles and apply it.
- [ ] **TLS** — I can explain it from first principles and apply it.
- [ ] **Key Management** — I can explain it from first principles and apply it.
