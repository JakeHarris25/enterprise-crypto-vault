**Related notes:** [00-Crypto-MOC](../00-Crypto-MOC.md) · [PKI](../Notes/PKI.md) · [Two-Tier-PKI](../Notes/Two-Tier-PKI.md) · [OpenSSL-Cheatsheet](../Notes/OpenSSL-Cheatsheet.md)

## Goal
Build a working OpenSSL CA database in `C:\Users\jmh00\crypto-labs\lab-03`, issue two leaf certificates (`good.crt` and `revoked.crt`), revoke `revoked.crt`, generate a **CRL** (Certificate Revocation List), verify both certs with `-crl_check`, and run a live local **OCSP** responder (`openssl ocsp`) to query `good` vs. `revoked` status in real time.

## Checklist
- [x] Create `C:\Users\jmh00\crypto-labs\lab-03` with minimal `ca.cnf`, `index.txt`, `serial`, and `crlnumber`
- [x] Generate CA key + self-signed cert (`ca.key` / `ca.crt`) with `CA:TRUE` and `keyCertSign,cRLSign`
- [x] Issue two leaf certs (`good.crt` and `revoked.crt`) via `openssl ca` so their serial numbers are tracked in `index.txt`
- [x] Generate an initial empty CRL (`ca.crl`) and confirm both certs pass `openssl verify -CAfile ca.crt -CRLfile ca.crl -crl_check`
- [x] Revoke `revoked.crt` (`openssl ca -revoke`), regenerate `ca.crl`, inspect it (`openssl crl -text -noout`), and trigger `error 23: certificate revoked`
- [x] Run a local OCSP responder (`openssl ocsp -port 8888`) and query both `good.crt` (`good`) and `revoked.crt` (`revoked`)
- [x] Trigger a real revocation failure (e.g., `-crl_check` without `-CRLfile` → `error 3: unable to get certificate CRL`)
- [x] Create `Notes/Revocation-CRL-OCSP.md` (with Mermaid diagram) and update [OpenSSL-Cheatsheet](../Notes/OpenSSL-Cheatsheet.md)

## Proven Commands
```powershell
# 1) Stateful CA database + issue two tracked leaf certs (serials 1000 & 1001)
openssl ca -config .\ca.cnf -extensions leaf_ext -batch -in .\good.csr -out good.crt
openssl ca -config .\ca.cnf -extensions leaf_ext -batch -in .\revoked.csr -out revoked.crt
cat .\index.txt

# 2) Revoke serial 1001 + publish updated CRL
openssl ca -config .\ca.cnf -revoke .\revoked.crt -crl_reason keyCompromise
openssl ca -config .\ca.cnf -gencrl -out ca.crl
openssl crl -in .\ca.crl -text -noout

# 3) Enforce CRL checks
openssl verify -CAfile .\ca.crt -CRLfile .\ca.crl -crl_check .\good.crt
openssl verify -CAfile .\ca.crt -CRLfile .\ca.crl -crl_check .\revoked.crt

# 4) Live OCSP responder (Tab 1) & client queries (Tab 2)
openssl ocsp -index .\index.txt -port 8888 -CA .\ca.crt -rsigner .\ca.crt -rkey .\ca.key -text
openssl ocsp -url http://localhost:8888 -CAfile .\ca.crt -issuer .\ca.crt -cert .\good.crt -respout .\good.ocsp
openssl ocsp -url http://localhost:8888 -CAfile .\ca.crt -issuer .\ca.crt -cert .\revoked.crt

# 5) Live OCSP Stapling over TLS 1.3 (with OCSP responder stopped)
openssl s_server -accept 8443 -cert .\good.crt -key .\good.key -status_file .\good.ocsp
openssl s_client -connect localhost:8443 -CAfile .\ca.crt -verify_hostname good.local -status
```

## Failures Observed
| Error (Verbatim) | Cause | Fix |
|---|---|---|
| `error 23 at 0 depth lookup: certificate revoked` | Verified `revoked.crt` (serial `1001`) against updated `ca.crl` with `-crl_check` | Expected revocation block |
| `error 3 at 0 depth lookup: unable to get certificate CRL` | Passed `-crl_check` without `-CRLfile .\ca.crl` | Supply `-CRLfile .\ca.crl` (case-sensitive) |
| `verify: Unknown option: -crlfile` | Wrong capitalization | Use `-CRLfile` |

## Key Takeaways
- Revocation targets **serial numbers**, never hostnames, so a replacement cert for the same domain stays valid.
- `openssl ca -revoke` only updates `index.txt`; you must re-run `-gencrl` to publish an updated `ca.crl` snapshot.
- OCSP reads `index.txt` live and returns a signed `good`/`revoked` response with an anti-replay `OCSP Nonce`; **OCSP Stapling** lets the server cache and staple that response in TLS for better latency and client privacy.
