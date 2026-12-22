> **Artifacts (keys, certs, CSRs, configs):** `C:\Users\jmh00\crypto-labs` (never inside OneDrive)  
> **Toolkit:** OpenSSL 4.1.1 on Windows 11 PowerShell  
> **Quick Reference:** [[OpenSSL-Cheatsheet]]

## Curriculum & Labs
- [x] [[Lab-00-Primitives]] — Hashing, HMAC, AES-256-GCM, RSA/ECDSA/Ed25519, KDFs
- [x] [[Lab-01-Local-CA]] — Root CA, X.509 SANs, `openssl verify`, first TLS 1.3 handshake
- [x] [[Lab-02-Two-Tier-PKI]] — Offline Root → Intermediate CA, `pathlen`, fullchain ordering
- [ ] Lab-03-Revocation — CRLs (`-crl_check`), local OCSP responder, OCSP stapling
- [ ] Lab-04-Keystores-and-Formats — PEM, DER, PKCS#8, PKCS#12 (`.p12`/`.pfx`), trust stores
- [ ] Lab-05-TLS-1.3-Deep-Dive — `s_server`/`s_client`, cipher suites, SNI, ALPN, key shares
- [ ] Lab-06-mTLS — Client certificates (`clientAuth`), mutual auth enforcement
- [ ] Lab-07-PQC-Hybrid — `X25519MLKEM768` hybrid TLS 1.3, `ML-DSA` / `SLH-DSA`
- [ ] Lab-08-Enterprise-Ops — `openssl.cnf` automation, cert rotation, outage triage

## Concept Notes (`Notes/`)
### PKI & Certificates
- [[PKI]]
- [[X509-CSR-SAN]]
- [[Two-Tier-PKI]]

### Transport Security
- [[TLS-1.3]]

### Post-Quantum Cryptography
- [[PQC-Hybrid]]

### Primitives
- [[SHA-256]]
- [[HMAC]]
- [[AES-Symmetric]]
- [[Ed25519]]
- [[HKDF]]
