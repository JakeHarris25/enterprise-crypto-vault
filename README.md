# Enterprise Cryptography Second Brain (Obsidian Vault)

Hands-on enterprise cryptography lab logs, atomic concept notes, Mermaid diagrams, and a battle-tested OpenSSL 4.1.1 cheatsheet.

> **Security hygiene:** No private keys, certificates, CSRs, or `.obsidian/` plugin configs/tokens are stored in this repository. All lab artifacts stay local and gitignored.

## Structure
- `00-Crypto-MOC.md` — Map of Content & curriculum progress tracker
- `Notes/` — Concise, proven concept cards (with verbatim OpenSSL errors & Mermaid diagrams)
  - `OpenSSL-Cheatsheet.md` — Quick-reference command lookup
- `Labs/` — Numbered hands-on lab checklists, proven commands, and `Failures Observed` tables
- `Templates/` — Note templates

## Curriculum Progress
- [x] **Lab-00-Primitives** — SHA-256, HMAC-SHA256, AES-256-CBC vs AEAD, Ed25519, HKDF
- [x] **Lab-01-Local-CA** — ECDSA P-256 Root CA, CSR/SANs, `openssl verify`, TLS 1.3 (`X25519MLKEM768`)
- [x] **Lab-02-Two-Tier-PKI** — Offline Root → Intermediate CA (`pathlen:0`) → Leaf, `fullchain.pem`, chain failures
- [ ] **Lab-03-Revocation** — CRLs, `-crl_check`, OCSP
- [ ] **Lab-04-Keystores-and-Formats** — PEM, DER, PKCS#8, PKCS#12
- [ ] **Lab-05-TLS-1.3-Deep-Dive** — Cipher suites, SNI, ALPN, key shares, session resumption
- [ ] **Lab-06-mTLS** — Mutual TLS (`clientAuth`)
- [ ] **Lab-07-PQC-Hybrid** — `X25519MLKEM768`, `ML-DSA` / `SLH-DSA`
- [ ] **Lab-08-Enterprise-Ops** — `openssl.cnf` automation, cert rotation, outage triage
