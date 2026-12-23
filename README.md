# Enterprise Cryptography Second Brain (Obsidian Vault)

Hands-on enterprise cryptography lab logs, atomic concept notes, Mermaid diagrams, and a battle-tested OpenSSL 4.1.1 cheatsheet.

> **Security hygiene:** No private keys, certificates, CSRs, or `.obsidian/` plugin configs/tokens are stored in this repository. All lab artifacts stay local and gitignored.

## Structure
- [00-Crypto-MOC.md](00-Crypto-MOC.md) — Map of Content & curriculum progress tracker
- `Notes/` — Concise, proven concept cards (with verbatim OpenSSL errors & Mermaid diagrams)
  - [OpenSSL-Cheatsheet.md](Notes/OpenSSL-Cheatsheet.md) — Quick-reference command lookup
- `Labs/` — Numbered hands-on lab checklists, proven commands, and `Failures Observed` tables
- `Templates/` — Note templates

## Curriculum Progress
- [x] [Lab-00-Primitives](Labs/Lab-00-Primitives.md) — [SHA-256](Notes/SHA-256.md), [HMAC](Notes/HMAC.md), [AES-Symmetric](Notes/AES-Symmetric.md), [Ed25519](Notes/Ed25519.md), [HKDF](Notes/HKDF.md)
- [x] [Lab-01-Local-CA](Labs/Lab-01-Local-CA.md) — [PKI](Notes/PKI.md), [X509-CSR-SAN](Notes/X509-CSR-SAN.md), [TLS-1.3](Notes/TLS-1.3.md) (`X25519MLKEM768`)
- [x] [Lab-02-Two-Tier-PKI](Labs/Lab-02-Two-Tier-PKI.md) — [Two-Tier-PKI](Notes/Two-Tier-PKI.md) (Offline Root → Intermediate CA `pathlen:0` → Leaf, `fullchain.pem`)
- [x] [Lab-03-Revocation](Labs/Lab-03-Revocation.md) — [Revocation-CRL-OCSP](Notes/Revocation-CRL-OCSP.md) (CRLs, `-crl_check`, live OCSP responder)
- [x] [Lab-04-Keystores-and-Formats](Labs/Lab-04-Keystores-and-Formats.md) — [Key-and-Cert-Formats](Notes/Key-and-Cert-Formats.md) (PEM, DER, PKCS#8, PKCS#12 `.pfx`/`.p12`)
- [ ] **Lab-05-TLS-1.3-Deep-Dive** — Cipher suites, SNI, ALPN, key shares, session resumption
- [ ] **Lab-06-mTLS** — Mutual TLS (`clientAuth`)
- [ ] **Lab-07-PQC-Hybrid** — [PQC-Hybrid](Notes/PQC-Hybrid.md), `ML-DSA` / `SLH-DSA`
- [ ] **Lab-08-Enterprise-Ops** — `openssl.cnf` automation, cert rotation, outage triage
