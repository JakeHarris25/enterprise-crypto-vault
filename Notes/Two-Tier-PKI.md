**What it is:** An enterprise PKI hierarchy where an **offline Root CA** signs an **Intermediate CA** (`CA:TRUE, pathlen:0`), which issues day-to-day **leaf certs** (`CA:FALSE`) — containing breaches without replacing the Root CA on every endpoint.

**Connects to:** [PKI](PKI.md) · [X509-CSR-SAN](X509-CSR-SAN.md) · [TLS-1.3](TLS-1.3.md) · [00-Crypto-MOC](../00-Crypto-MOC.md) · [OpenSSL-Cheatsheet](OpenSSL-Cheatsheet.md) · [Lab-02-Two-Tier-PKI](../Labs/Lab-02-Two-Tier-PKI.md)

### How I proved it ([Lab-02-Two-Tier-PKI](../Labs/Lab-02-Two-Tier-PKI.md))
```powershell
# Verify 3-tier chain (client trusts only rootCA.crt; server sends interCA.crt)
openssl verify -CAfile .\rootCA.crt -untrusted .\interCA.crt .\leaf.crt

# Serve full chain over TLS 1.3 (s_server needs -cert_chain; nginx uses fullchain.pem)
openssl s_server -accept 8443 -cert .\leaf.crt -cert_chain .\interCA.crt -key .\leaf.key
openssl s_client -connect localhost:8443 -CAfile .\rootCA.crt -verify_hostname app.internal.local -brief
```
- **Pass:** `.\leaf.crt: OK` and `Verification: OK` / `Verified peername: app.internal.local`.

### Failure I saw
- `error 20: unable to get local issuer certificate` / `num=21: unable to verify the first certificate` → server omitted `interCA.crt`; fix: send `interCA.crt` via `-cert_chain` (or `fullchain.pem`: leaf first, intermediate second, never root).
- `error 25 at 2 depth lookup: path length constraint exceeded` → `interCA` (`pathlen:0`) signed `subCA` which signed `badleaf.crt`; verifier enforced `pathlen:0` and rejected the chain.

```mermaid
flowchart LR
    Root["Offline Root CA (CA:TRUE)"] --> Inter["Intermediate CA (CA:TRUE, pathlen:0)"]
    Inter --> Leaf["Leaf Cert (CA:FALSE) → OK"]
    Inter -. "Rogue Sub-CA" .-> Sub["Sub-CA"] -. "badleaf.crt" .-> Fail["error 25: path length exceeded"]
```
