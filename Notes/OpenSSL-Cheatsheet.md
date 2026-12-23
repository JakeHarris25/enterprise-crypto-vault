**Connected:** [00-Crypto-MOC](../00-Crypto-MOC.md)

> Commands are added here **only after being proven** in a lab. Every entry includes what to verify.

## Environment Check
```powershell
openssl version -a
```
- **Pass:** Shows `OpenSSL 4.1.1` and active providers.

## Hashing & MACs
```powershell
openssl sha256 .\hello1.txt
```
- **Pass:** Outputs a 64-hex-char (256-bit) digest; changing 1 byte changes the entire digest ([SHA-256](SHA-256.md)).

```powershell
$key = openssl rand -hex -n 32
openssl mac -macopt hexkey:$key -digest SHA256 -in .\hello1.txt HMAC
```
- **Pass:** Outputs a 64-hex-char (256-bit) keyed tag; use `hexkey:` for hex keys and `-in` so OpenSSL doesn't block on stdin ([HMAC](HMAC.md)).

## Symmetric Encryption (AEAD / Ciphers)
```powershell
openssl enc -aes-256-cbc -e -pbkdf2 -salt -in .\hello1.txt -out hello1.enc
openssl enc -aes-256-cbc -d -pbkdf2 -salt -in .\hello1.enc -out .\hello1.dec
```
- **Pass:** Round-trips plaintext identically; `openssl enc` rejects AEAD (`enc: AEAD ciphers not supported`), so never use `enc` for authenticated encryption ([AES-Symmetric](AES-Symmetric.md)).

## Asymmetric Keys & Signatures
```powershell
openssl genpkey -algorithm ed25519 -out ed25519.key
openssl pkey -in .\ed25519.key -pubout -out ed25519.pub
openssl pkeyutl -sign -rawin -inkey .\ed25519.key -in .\hello1.txt -out hello1.sig
openssl pkeyutl -verify -pubin -rawin -inkey .\ed25519.pub -in .\hello1.txt -sigfile .\hello1.sig
```
- **Pass:** Prints `Signature Verified Successfully`; tampered input prints `Signature Verification Failure` ([Ed25519](Ed25519.md)). `-pubin` is a flag (no filename) telling `-inkey` to read a public key.

## Key Derivation (KDFs)
```powershell
openssl kdf -digest SHA256 -kdfopt salt:lab00-salt -kdfopt info:encryption-key -kdfopt hexkey:$key -keylen 32 HKDF
```
- **Pass:** Outputs a colon-separated 32-byte hex key; changing only `info:` derives a completely independent key ([HKDF](HKDF.md)).

## X.509 Certificates & PKI
```powershell
# Generate ECDSA P-256 Root CA key + self-signed cert
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out rootCA.key
openssl req -x509 -new -key .\rootCA.key -days 3650 -subj "/CN=Lab-01 Local Root CA" -addext basicConstraints=critical,CA:TRUE -addext keyUsage=critical,keyCertSign,cRLSign -out rootCA.crt

# Generate leaf key + CSR with SANs
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out leaf.key
openssl req -new -key .\leaf.key -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost,IP:127.0.0.1" -out leaf.csr

# Sign CSR with Root CA (leaf.ext has basicConstraints=critical,CA:FALSE and extendedKeyUsage=serverAuth)
openssl x509 -req -in .\leaf.csr -CA .\rootCA.crt -CAkey .\rootCA.key -days 365 -copy_extensions copy -extfile .\leaf.ext -out leaf.crt

# Inspect any X.509 certificate
openssl x509 -in .\leaf.crt -text -noout

# Verify leaf cert against Root CA (-CAfile MUST come before leaf cert)
openssl verify -CAfile .\rootCA.crt .\leaf.crt

# Verify 3-tier chain (Root -> Intermediate -> Leaf)
openssl verify -CAfile .\rootCA.crt -untrusted .\interCA.crt .\leaf.crt
```
- **Pass:** `.\leaf.crt: OK`; missing `-CAfile` or `-untrusted` fails with `error 20 at 0 depth lookup: unable to get local issuer certificate`; violating `pathlen:0` fails with `error 25: path length constraint exceeded` ([PKI](PKI.md), [X509-CSR-SAN](X509-CSR-SAN.md), [Two-Tier-PKI](Two-Tier-PKI.md)).

## Revocation (CRL & OCSP)
```powershell
# Revoke a cert & regenerate CRL
openssl ca -config .\ca.cnf -revoke .\revoked.crt -crl_reason keyCompromise
openssl ca -config .\ca.cnf -gencrl -out ca.crl
openssl crl -in .\ca.crl -text -noout

# Verify with CRL enforcement (-CRLfile is case-sensitive)
openssl verify -CAfile .\ca.crt -CRLfile .\ca.crl -crl_check .\revoked.crt

# Local OCSP responder (Tab 1) & live status query + save DER staple (Tab 2)
openssl ocsp -index .\index.txt -port 8888 -CA .\ca.crt -rsigner .\ca.crt -rkey .\ca.key -text
openssl ocsp -url http://localhost:8888 -CAfile .\ca.crt -issuer .\ca.crt -cert .\good.crt -respout .\good.ocsp

# OCSP Stapling over TLS 1.3
openssl s_server -accept 8443 -cert .\good.crt -key .\good.key -status_file .\good.ocsp
openssl s_client -connect localhost:8443 -CAfile .\ca.crt -verify_hostname good.local -status
```
- **Pass:** Revoked cert fails CRL check with `error 23: certificate revoked` and returns `Response verify OK` / `revoked` on OCSP ([Revocation-CRL-OCSP](Revocation-CRL-OCSP.md), [Lab-03-Revocation](../Labs/Lab-03-Revocation.md)). Omitting `-CRLfile` fails with `error 3: unable to get certificate CRL`.

## Formats & Keystores (PEM / DER / PKCS#8 / PKCS#12)
```powershell
# PEM <-> DER
openssl x509 -in .\leaf.crt -outform DER -out leaf.der
openssl x509 -in .\leaf.der -inform DER -text -noout

# Encrypt private key into PKCS#8
openssl pkcs8 -topk8 -in .\leaf.key -out .\leaf-enc.key

# Bundle & extract PKCS#12 (.pfx / .p12)
openssl pkcs12 -export -inkey .\leaf.key -in .\leaf.crt -certfile .\interCA.crt -out app.pfx
openssl pkcs12 -in .\app.pfx -info -noout
openssl pkcs12 -nokeys -in .\app.pfx -out extracted-chain.pem
openssl pkcs12 -nocerts -in .\app.pfx -out extracted.key
```
- **Pass:** `-info -noout` shows PBES2/PBKDF2/AES-256-CBC + HMAC-SHA256 + cert/key bags; wrong `-inform` fails with `Could not find or decode certificate` ([Key-and-Cert-Formats](Key-and-Cert-Formats.md), [Lab-04-Keystores-and-Formats](../Labs/Lab-04-Keystores-and-Formats.md)).

## TLS / mTLS Debugging
```powershell
# Start local test TLS server (use -cert_chain for intermediate CAs)
openssl s_server -accept 8443 -cert .\leaf.crt -cert_chain .\interCA.crt -key .\leaf.key

# Test TLS handshake, trust chain, and SAN hostname match
openssl s_client -connect localhost:8443 -CAfile .\rootCA.crt -verify_hostname app.internal.local -brief
```
- **Pass:** `Protocol version: TLSv1.3`, `Verification: OK`, `Verified peername: app.internal.local` ([TLS-1.3](TLS-1.3.md), [Two-Tier-PKI](Two-Tier-PKI.md)). Missing intermediate triggers `num=20` + `num=21`; wrong hostname triggers `num=62:hostname mismatch`.
