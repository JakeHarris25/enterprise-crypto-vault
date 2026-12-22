**What it is:** Public Key Infrastructure — the hierarchy of Certificate Authorities (CAs), X.509 certificates, and trust stores that bind public keys to identities.

**Connects to:** [X509-CSR-SAN](X509-CSR-SAN.md) · [Two-Tier-PKI](Two-Tier-PKI.md) · [Ed25519](Ed25519.md) · [TLS-1.3](TLS-1.3.md) · [PQC-Hybrid](PQC-Hybrid.md) · [Lab-01-Local-CA](../Labs/Lab-01-Local-CA.md) · [Lab-02-Two-Tier-PKI](../Labs/Lab-02-Two-Tier-PKI.md)

### How I proved it ([Lab-01-Local-CA](../Labs/Lab-01-Local-CA.md))
```powershell
openssl verify -CAfile .\rootCA.crt .\leaf.crt
```
- **Pass:** `.\leaf.crt: OK` (ECDSA P-256 `rootCA.crt` verified `leaf.crt` signed with `CA:FALSE`, `SAN`, and `serverAuth`).

### Failure I saw
- `error 20 at 0 depth lookup: unable to get local issuer certificate` → verifier didn't trust `rootCA.crt` (or `-CAfile` came after `leaf.crt`).
- **Fix:** Pass `-CAfile .\rootCA.crt` **before** the leaf cert (or add `rootCA.crt` to the OS trust store).

```mermaid
flowchart LR
    CA["Root CA (CA:TRUE, Self-Signed)"] -- "Signs CSR with rootCA.key" --> Leaf["Leaf Cert (CA:FALSE, SAN, serverAuth)"]
    Leaf --> Verify["openssl verify -CAfile rootCA.crt → OK"]
```
