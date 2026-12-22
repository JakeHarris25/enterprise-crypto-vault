**What it is:** An X.509 certificate binds a public key to an identity via a **CSR** (self-signed for Proof of Possession), **SAN** (the hostnames/IPs TLS actually checks, not `CN`), and `critical` extensions that verifiers must enforce or reject.

**Connects to:** [PKI](PKI.md) · [TLS-1.3](TLS-1.3.md) · [00-Crypto-MOC](../00-Crypto-MOC.md) · [OpenSSL-Cheatsheet](OpenSSL-Cheatsheet.md) · [Lab-01-Local-CA](../Labs/Lab-01-Local-CA.md)

### How I proved it ([Lab-01-Local-CA](../Labs/Lab-01-Local-CA.md))
```powershell
openssl req -new -key .\leaf.key -subj "/CN=localhost" `
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1" -out leaf.csr

openssl x509 -req -in .\leaf.csr -CA .\rootCA.crt -CAkey .\rootCA.key `
  -days 365 -copy_extensions copy -extfile .\leaf.ext -out leaf.crt
```
- **Pass:** `Certificate request self-signature ok`; `openssl x509 -text -noout` showed `CA:FALSE`, `TLS Web Server Authentication`, and `DNS:localhost, IP Address:127.0.0.1`.

### Failure I saw
- `missing equal sign` (`extendedKeyUsage:serverAuth` in `leaf.ext`) → use `=` in `.ext` files.
- `v2i_BASIC_CONSTRAINTS:invalid name` (`CA=TRUE`) → use a colon (`CA:TRUE`).
- Omitting `-key` on `openssl req -new` silently generated a default RSA `privkey.pem` → always pass `-key`.

```mermaid
flowchart LR
    Key["leaf.key (stays private)"] --> CSR["leaf.csr (Public Key + SAN + Self-Sig)"]
    CSR --> Sign["CA signs with rootCA.crt + rootCA.key"]
    Sign --> Cert["leaf.crt (Issuer=Root CA, CA:FALSE, SAN)"]
```
