**Related notes:** [00-Crypto-MOC](../00-Crypto-MOC.md) · [PKI](../Notes/PKI.md) · [X509-CSR-SAN](../Notes/X509-CSR-SAN.md) · [OpenSSL-Cheatsheet](../Notes/OpenSSL-Cheatsheet.md)

## Goal
Master real-world enterprise certificate and key formats in `C:\Users\jmh00\crypto-labs\lab-04`: convert between **PEM** and **DER**, inspect & password-protect **PKCS#8** private keys, bundle a leaf key + cert + intermediate chain into a **PKCS#12** (`.p12` / `.pfx`) keystore (Windows/IIS/Java/macOS standard), extract them back cleanly, and trigger real format-mismatch errors.

## Checklist
- [x] Create `C:\Users\jmh00\crypto-labs\lab-04` and copy `leaf.key`, `leaf.crt`, `interCA.crt`, and `rootCA.crt` from `lab-02`
- [x] **PEM ↔ DER:** Convert `leaf.crt` (PEM) → `leaf.der` (binary DER) and back; trigger a format-mismatch error (`-inform PEM` on a DER file)
- [x] **PKCS#8 (Encrypted Private Key):** Encrypt `leaf.key` into password-protected PKCS#8 (`leaf-enc.key`) using `openssl pkcs8`, inspect the PEM header (`BEGIN ENCRYPTED PRIVATE KEY`), and trigger a wrong-password decrypt error
- [x] **PKCS#12 (`.p12` / `.pfx`):** Bundle `leaf.key` + `leaf.crt` + `interCA.crt` into `app.pfx` with `openssl pkcs12 -export`
- [x] **Inspect & Extract PKCS#12:** Inspect `app.pfx` (`openssl pkcs12 -info -noout`), then extract the private key (`-nocerts`) and certs (`-nokeys`) back out cleanly
- [x] Create `Notes/Key-and-Cert-Formats.md` (with Mermaid diagram) and update [OpenSSL-Cheatsheet](../Notes/OpenSSL-Cheatsheet.md)

## Proven Commands
```powershell
# 1) PEM -> DER conversion & inspection
openssl x509 -in .\leaf.crt -outform DER -out leaf.der
openssl x509 -in .\leaf.der -inform DER -text -noout

# 2) Encrypt private key into PKCS#8 & verify passphrase
openssl pkcs8 -topk8 -in .\leaf.key -out .\leaf-enc.key
openssl pkey -in .\leaf-enc.key -noout

# 3) Bundle key + leaf + intermediate into PKCS#12 (.pfx)
openssl pkcs12 -export -inkey .\leaf.key -in .\leaf.crt -certfile .\interCA.crt -out app.pfx
openssl pkcs12 -in .\app.pfx -info -noout

# 4) Extract certs and private key back to PEM
openssl pkcs12 -nokeys -in .\app.pfx -out extracted-chain.pem
openssl pkcs12 -nocerts -in .\app.pfx -out extracted.key
openssl x509 -in .\extracted-chain.pem -subject -issuer -noout
```

## Failures Observed
| Error (Verbatim) | Cause | Fix |
|---|---|---|
| `Could not find or decode certificate from .\leaf.der` | Passed `-inform PEM` when reading a binary DER cert | Pass `-inform DER` |
| `PKCS12_pbe_crypt_ex:pkcs12 cipherfinal error: ... maybe wrong password` (`ossl_cipher_unpadblock:bad decrypt`) | Wrong passphrase when unlocking PKCS#8 `leaf-enc.key` | Enter the correct passphrase |
| `pkcs12: Unknown option or cipher: text` | Used `-text` (x509 flag) instead of `-info` on `pkcs12` | Use `openssl pkcs12 -in app.pfx -info -noout` |

## Key Takeaways
- PEM is just Base64-encoded DER with `-----BEGIN/END-----` delimiters — those delimiters are why multiple PEM certs can be concatenated into `fullchain.pem` while DER files cannot.
- PKCS#12 (`.pfx` / `.p12`) protects private keys + cert chains in transit with PBKDF2 + AES-256-CBC + HMAC-SHA256; always transmit the export password over a separate channel.
