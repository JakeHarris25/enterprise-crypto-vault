**Related notes:** [00-Crypto-MOC](../00-Crypto-MOC.md) · [PKI](../Notes/PKI.md) · [X509-CSR-SAN](../Notes/X509-CSR-SAN.md) · [TLS-1.3](../Notes/TLS-1.3.md) · [PQC-Hybrid](../Notes/PQC-Hybrid.md)

## Goal
Stand up a local Root CA in `C:\Users\jmh00\crypto-labs\lab-01`, issue a leaf certificate with Subject Alternative Names (SANs), verify the certificate chain, run a local TLS 1.3 handshake, and trigger verification failures.

## Checklist
- [x] Create a working directory for CA keys, certificates, and configs
- [x] Generate a Root CA private key (`rootCA.key`, ECDSA P-256)
- [x] Self-sign the Root CA certificate with `basicConstraints=critical,CA:TRUE` and `keyUsage=critical,keyCertSign,cRLSign`
- [x] Generate a leaf private key and Certificate Signing Request (`leaf.csr`)
- [x] Sign `leaf.csr` with the Root CA, including `subjectAltName` (`DNS:localhost,IP:127.0.0.1`) and `extendedKeyUsage=serverAuth`
- [x] Inspect `leaf.crt` (`openssl x509 -text -noout`) and confirm issuer, validity, and SANs
- [x] Verify `leaf.crt` against `rootCA.crt` (`openssl verify -CAfile rootCA.crt leaf.crt`)
- [x] Test a local [TLS-1.3](../Notes/TLS-1.3.md) connection (`openssl s_server` / `openssl s_client`)
- [x] Trigger and document verification failures (untrusted issuer + hostname mismatch)

## Proven Commands
```powershell
# 1) Root CA (ECDSA P-256)
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out rootCA.key
openssl req -x509 -new -key .\rootCA.key -days 3650 -subj "/CN=Lab-01 Local Root CA" `
  -addext basicConstraints=critical,CA:TRUE `
  -addext keyUsage=critical,keyCertSign,cRLSign -out rootCA.crt

# 2) Leaf key + CSR with SANs
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out leaf.key
openssl req -new -key .\leaf.key -subj "/CN=localhost" `
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1" -out leaf.csr

# 3) Sign leaf CSR with Root CA (leaf.ext: CA:FALSE + serverAuth)
openssl x509 -req -in .\leaf.csr -CA .\rootCA.crt -CAkey .\rootCA.key `
  -days 365 -copy_extensions copy -extfile .\leaf.ext -out leaf.crt

# 4) Inspect & Verify
openssl x509 -in .\leaf.crt -text -noout
openssl verify -CAfile .\rootCA.crt .\leaf.crt

# 5) Local TLS 1.3 handshake (two tabs)
openssl s_server -accept 8443 -cert leaf.crt -key leaf.key
openssl s_client -connect localhost:8443 -CAfile .\rootCA.crt -verify_hostname localhost -brief
```
- **Negotiated:** `TLSv1.3`, `TLS_AES_256_GCM_SHA384`, `ecdsa_secp256r1_sha256`, `X25519MLKEM768`, `Verification: OK`.

## Failures Observed
| Error (Verbatim) | Cause | Fix |
|---|---|---|
| Silent RSA `privkey.pem` created | Omitted `-key .\rootCA.key` on `openssl req -new` | Always pass `-key` |
| `v2i_BASIC_CONSTRAINTS:invalid name` (`CA=TRUE`) | Used `=` instead of `:` | Use `basicConstraints=critical,CA:TRUE` |
| `def_load_bio:missing equal sign` (`extendedKeyUsage:serverAuth`) | Used `:` instead of `=` in `leaf.ext` | Use `extendedKeyUsage=serverAuth` |
| `error 20 at 0 depth lookup: unable to get local issuer certificate` | Verified `leaf.crt` without trusting `rootCA.crt` (or wrong arg order) | Put `-CAfile .\rootCA.crt` **before** `.\leaf.crt` |
| `verify error:num=62:hostname mismatch` | Passed `-verify_hostname evil.com` (not in SAN) | Hostname must match `X509v3 Subject Alternative Name` |

## Key Takeaways
- CSR self-signature proves Proof of Possession without ever sharing `leaf.key`.
- `-CA` stamps the `Issuer` identity; `-CAkey` computes the CA signature.
- Modern TLS clients check **SAN**, not `CN`.
