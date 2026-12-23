> **Artifacts (keys, certs, CSRs, configs):** `C:\Users\jmh00\crypto-labs` (never inside OneDrive)  
> **Toolkit:** OpenSSL 4.1.1 on Windows 11 PowerShell  
> **Quick Reference:** [OpenSSL-Cheatsheet](Notes/OpenSSL-Cheatsheet.md)

## Curriculum & Labs
- [x] [Lab-00-Primitives](Labs/Lab-00-Primitives.md) — Hashing, HMAC, AES-256-GCM, RSA/ECDSA/Ed25519, KDFs
- [x] [Lab-01-Local-CA](Labs/Lab-01-Local-CA.md) — Root CA, X.509 SANs, `openssl verify`, first TLS 1.3 handshake
- [x] [Lab-02-Two-Tier-PKI](Labs/Lab-02-Two-Tier-PKI.md) — Offline Root → Intermediate CA, `pathlen`, fullchain ordering
- [x] [Lab-03-Revocation](Labs/Lab-03-Revocation.md) — CRLs (`-crl_check`), local OCSP responder, OCSP stapling
- [x] [Lab-04-Keystores-and-Formats](Labs/Lab-04-Keystores-and-Formats.md) — PEM, DER, PKCS#8, PKCS#12 (`.p12`/`.pfx`), trust stores
- [ ] Lab-05-TLS-1.3-Deep-Dive — `s_server`/`s_client`, cipher suites, SNI, ALPN, key shares
- [ ] Lab-06-mTLS — Client certificates (`clientAuth`), mutual auth enforcement
- [ ] Lab-07-PQC-Hybrid — `X25519MLKEM768` hybrid TLS 1.3, `ML-DSA` / `SLH-DSA`
- [ ] Lab-08-Enterprise-Ops — `openssl.cnf` automation, cert rotation, outage triage

## Concept Notes (`Notes/`)
### PKI & Certificates
- [PKI](Notes/PKI.md)
- [X509-CSR-SAN](Notes/X509-CSR-SAN.md)
- [Two-Tier-PKI](Notes/Two-Tier-PKI.md)
- [Revocation-CRL-OCSP](Notes/Revocation-CRL-OCSP.md)
- [Key-and-Cert-Formats](Notes/Key-and-Cert-Formats.md)

### Transport Security
- [TLS-1.3](Notes/TLS-1.3.md)

### Post-Quantum Cryptography
- [PQC-Hybrid](Notes/PQC-Hybrid.md)

### Primitives
- [SHA-256](Notes/SHA-256.md)
- [HMAC](Notes/HMAC.md)
- [AES-Symmetric](Notes/AES-Symmetric.md)
- [Ed25519](Notes/Ed25519.md)
- [HKDF](Notes/HKDF.md)
