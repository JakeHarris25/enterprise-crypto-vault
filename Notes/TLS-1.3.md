**What it is:** Transport Layer Security 1.3 (RFC 8446) — a cryptographic transport protocol providing authenticated, forward-secret encryption in a 1-RTT handshake using X.509 certs, ephemeral key exchange, [HKDF](HKDF.md), and AEAD ([AES-Symmetric](AES-Symmetric.md)).

**Connects to:** [PKI](PKI.md) · [X509-CSR-SAN](X509-CSR-SAN.md) · [AES-Symmetric](AES-Symmetric.md) · [HKDF](HKDF.md) · [PQC-Hybrid](PQC-Hybrid.md) · [Lab-01-Local-CA](../Labs/Lab-01-Local-CA.md)

### How I proved it ([Lab-01-Local-CA](../Labs/Lab-01-Local-CA.md))
```powershell
# Tab 1 — Server
openssl s_server -accept 8443 -cert leaf.crt -key leaf.key

# Tab 2 — Client
openssl s_client -connect localhost:8443 -CAfile .\rootCA.crt -verify_hostname localhost -brief
```
- **Pass:** `Protocol version: TLSv1.3`, `Ciphersuite: TLS_AES_256_GCM_SHA384`, `Negotiated TLS1.3 group: X25519MLKEM768`, `Verification: OK`.

### Failure I saw
- `verify error:num=62:hostname mismatch` when passing `-verify_hostname evil.com`.
- **Fix:** Ensure the target hostname/IP is listed in `X509v3 Subject Alternative Name` (SAN), not just `CN`.

```mermaid
sequenceDiagram
    participant C as s_client (trusts rootCA.crt)
    participant S as s_server (leaf.crt + leaf.key)
    C->>S: ClientHello (TLS 1.3 + X25519MLKEM768 key share)
    S->>C: ServerHello + leaf.crt + CertVerify + Finished
    C->>C: Verify chain (rootCA.crt) + SAN (localhost)
    C->>S: Finished → Encrypted Traffic (TLS_AES_256_GCM_SHA384)
```
