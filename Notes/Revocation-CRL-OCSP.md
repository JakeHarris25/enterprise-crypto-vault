**What it is:** Mechanisms to kill compromised certificates *before* they expire by **serial number** (not hostname, so replacement certs stay valid) — **CRL** is a static CA-signed list of revoked serials rebuilt from `index.txt`, while **OCSP** answers live per-cert queries (`good`/`revoked`), ideally delivered via **OCSP Stapling** inside the TLS handshake for speed and privacy.

**Connects to:** [PKI](PKI.md) · [Two-Tier-PKI](Two-Tier-PKI.md) · [TLS-1.3](TLS-1.3.md) · [00-Crypto-MOC](../00-Crypto-MOC.md) · [OpenSSL-Cheatsheet](OpenSSL-Cheatsheet.md) · [Lab-03-Revocation](../Labs/Lab-03-Revocation.md)

### How I proved it ([Lab-03-Revocation](../Labs/Lab-03-Revocation.md))
```powershell
# Revoke serial 1001 & publish updated CRL
openssl ca -config .\ca.cnf -revoke .\revoked.crt -crl_reason keyCompromise
openssl ca -config .\ca.cnf -gencrl -out ca.crl
openssl verify -CAfile .\ca.crt -CRLfile .\ca.crl -crl_check .\good.crt

# Live OCSP responder (Tab 1) & query + cache DER response (Tab 2)
openssl ocsp -index .\index.txt -port 8888 -CA .\ca.crt -rsigner .\ca.crt -rkey .\ca.key -text
openssl ocsp -url http://localhost:8888 -CAfile .\ca.crt -issuer .\ca.crt -cert .\good.crt -respout .\good.ocsp

# OCSP Stapling over TLS 1.3 (OCSP responder stopped!)
openssl s_server -accept 8443 -cert .\good.crt -key .\good.key -status_file .\good.ocsp
openssl s_client -connect localhost:8443 -CAfile .\ca.crt -verify_hostname good.local -status
```
- **Pass:** `good.crt` → `OK` / `good` (stapled inside TLS 1.3 with `OCSP Response Status: successful (0x0)` while `:8888` was offline); `revoked.crt` → `error 23: certificate revoked` (CRL) and `Response verify OK` / `revoked` (`Reason: keyCompromise`) (OCSP).

### Failure I saw
- `error 23 at 0 depth lookup: certificate revoked` → CRL enforcement worked on serial `1001`.
- `error 3 at 0 depth lookup: unable to get certificate CRL` → passed `-crl_check` without `-CRLfile .\ca.crl` (case-sensitive; `-crlfile` fails with `Unknown option`).

```mermaid
flowchart LR
    DB["CA index.txt (V / R ledger)"] -- "openssl ca -gencrl" --> CRL["ca.crl (Signed Snapshot)"]
    DB -- "Live Read" --> OCSP["OCSP Responder (:8888)"]
    CRL --> V1["openssl verify -crl_check → error 23"]
    OCSP --> V2["Signed Status: good / revoked (Stapled in TLS)"]
```
