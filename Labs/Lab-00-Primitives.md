**Related notes:** [00-Crypto-MOC](../00-Crypto-MOC.md) · [OpenSSL-Cheatsheet](../Notes/OpenSSL-Cheatsheet.md) · [SHA-256](../Notes/SHA-256.md) · [HMAC](../Notes/HMAC.md) · [AES-Symmetric](../Notes/AES-Symmetric.md) · [Ed25519](../Notes/Ed25519.md) · [HKDF](../Notes/HKDF.md)

## Goal
Prove core cryptographic primitives with OpenSSL 4.1.1 in `C:\Users\jmh00\crypto-labs\lab-00`: hashing, HMAC, symmetric encryption (`AES-256-CBC` vs AEAD), asymmetric signing (`Ed25519`), and key derivation (`HKDF`). Trigger and log real integrity/verification failures.

## Checklist
- [x] Create working folder `C:\Users\jmh00\crypto-labs\lab-00` and confirm `openssl version`
- [x] **Hashing:** Compute a `SHA-256` digest of a file, flip 1 byte, and observe the avalanche effect
- [x] **MAC:** Generate an `HMAC-SHA256` with a random 32-byte key (`openssl rand -hex -n 32`) and verify tamper detection
- [x] **Symmetric (CBC vs AEAD):** Encrypt/decrypt with `AES-256-CBC` (`-pbkdf2`), attempt `-aes-256-gcm` in `openssl enc`, and trigger `bad decrypt`
- [x] **Asymmetric (Signing & Verification):** Generate `Ed25519` keypair, sign a file, verify with the public key, and tamper with the file to trigger failure
- [x] **Key Derivation (KDF):** Derive independent subkeys using `HKDF` (`openssl kdf`) with different `info:` labels
- [x] Create concept notes in `Notes/` for each proven primitive and update [OpenSSL-Cheatsheet](../Notes/OpenSSL-Cheatsheet.md)

## Proven Commands
```powershell
# 1) SHA-256
openssl sha256 .\hello1.txt
openssl sha256 .\hello2.txt

# 2) HMAC-SHA256
$key = openssl rand -hex -n 32
openssl mac -macopt hexkey:$key -digest SHA256 -in .\hello1.txt HMAC

# 3) Symmetric (AES-256-CBC + PBKDF2)
openssl enc -aes-256-cbc -e -pbkdf2 -salt -in .\hello1.txt -out hello1.enc
openssl enc -aes-256-cbc -d -pbkdf2 -salt -in .\hello1.enc -out .\hello1.dec

# 4) Asymmetric (Ed25519)
openssl genpkey -algorithm ed25519 -out ed25519.key
openssl pkey -in .\ed25519.key -pubout -out ed25519.pub
openssl pkeyutl -sign -rawin -inkey .\ed25519.key -in .\hello1.txt -out hello1.sig
openssl pkeyutl -verify -pubin -rawin -inkey .\ed25519.pub -in .\hello1.txt -sigfile .\hello1.sig

# 5) HKDF
openssl kdf -digest SHA256 -kdfopt salt:lab00-salt -kdfopt info:encryption-key -kdfopt hexkey:$key -keylen 32 HKDF
openssl kdf -digest SHA256 -kdfopt salt:lab00-salt -kdfopt info:mac-key -kdfopt hexkey:$key -keylen 32 HKDF
```

## Failures Observed
| Error (Verbatim) | Cause | Fix |
|---|---|---|
| Identical digests on two files | Both were `0`-byte empty files | Check `Get-ChildItem`; write bytes with `Set-Content -NoNewline` |
| `Invalid MAC name HMAC256` / `inner_evp_generic_fetch:unsupported` | Wrong MAC algorithm name | Use `HMAC` + `-digest SHA256` |
| `openssl mac` hung on prompt | Omitted `-in <file>` (read stdin) | Pass `-in <file>` |
| `ossl_cipher_unpadblock:bad decrypt` | Omitted `-pbkdf2` on decrypt | Match KDF flags on encrypt and decrypt |
| `enc: AEAD ciphers not supported` | Tried `-aes-256-gcm` in `openssl enc` | Use AEAD in TLS/CMS/libraries, not `enc` |
| `Could not find or decode private key from .\ed25519.pub` | Passed public key to `-inkey` without `-pubin` | Add `-pubin` flag alongside `-inkey` |
| `Signature Verification Failure` (`EVP_DigestVerify:provider signature failure`) | Verified `hello1.sig` against tampered `hello2.txt` | Expected tamper detection |
| `Derived key length is mandatory!` | Omitted `-keylen` on `openssl kdf` | Pass `-keylen 32` |
