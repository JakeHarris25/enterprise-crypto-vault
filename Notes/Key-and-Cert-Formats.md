**What it is:** Standard encodings and containers for keys and X.509 certs — **DER** (raw binary), **PEM** (Base64 DER with `-----BEGIN/END-----` delimiters so chains can be concatenated), **PKCS#8** (modern private key wrapper, plaintext or encrypted), and **PKCS#12** (`.p12`/`.pfx`, password-encrypted + HMAC-protected archive bundling private key + leaf + intermediate chain).

**Connects to:** [PKI](PKI.md) · [X509-CSR-SAN](X509-CSR-SAN.md) · [Two-Tier-PKI](Two-Tier-PKI.md) · [AES-Symmetric](AES-Symmetric.md) · [00-Crypto-MOC](../00-Crypto-MOC.md) · [OpenSSL-Cheatsheet](OpenSSL-Cheatsheet.md) · [Lab-04-Keystores-and-Formats](../Labs/Lab-04-Keystores-and-Formats.md)

### How I proved it ([Lab-04-Keystores-and-Formats](../Labs/Lab-04-Keystores-and-Formats.md))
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
- **Pass:** `leaf.crt` (`610 B`) → `leaf.der` (`401 B`); `leaf-enc.key` header became `BEGIN ENCRYPTED PRIVATE KEY`; `app.pfx` verified PBES2/PBKDF2/AES-256-CBC + HMAC-SHA256 and round-tripped back to `CN=app.internal.local`.

### Failure I saw
- `Could not find or decode certificate from .\leaf.der` → used `-inform PEM` on binary DER; fix: pass `-inform DER`.
- `PKCS12_pbe_crypt_ex:pkcs12 cipherfinal error: ... maybe wrong password` → wrong passphrase unlocking PKCS#8 `leaf-enc.key`.

```mermaid
flowchart LR
    DER["DER (Raw Binary)"] <-->|"Base64 + BEGIN/END"| PEM["PEM (.crt / .pem / fullchain)"]
    Key["leaf.key"] -->|"pkcs8 -topk8"| P8["Encrypted PKCS#8"]
    PEM --> P12["PKCS#12 (.pfx / .p12: Key + Cert + Chain + MAC)"]
    Key --> P12
```
