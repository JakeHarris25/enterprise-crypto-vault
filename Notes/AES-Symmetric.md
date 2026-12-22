**What it is:** Symmetric encryption using one shared key for confidentiality — raw `AES-256-CBC` uses PKCS#7 block padding with no integrity check (vulnerable to malleability and padding oracles), while `AES-256-GCM` (AEAD) combines encryption + auth tag with no padding.

**Connects to:** [HMAC](HMAC.md) · [TLS-1.3](TLS-1.3.md) · [00-Crypto-MOC](../00-Crypto-MOC.md) · [OpenSSL-Cheatsheet](OpenSSL-Cheatsheet.md) · [Lab-00-Primitives](../Labs/Lab-00-Primitives.md)

### How I proved it ([Lab-00-Primitives](../Labs/Lab-00-Primitives.md))
```powershell
openssl enc -aes-256-cbc -e -pbkdf2 -salt -in .\hello1.txt -out hello1.enc
openssl enc -aes-256-cbc -d -pbkdf2 -salt -in .\hello1.enc -out .\hello1.dec
```
- **Pass:** 9B plaintext → 32B ciphertext (`Salted__` + 8B salt + 16B padded block) and decrypted cleanly back to `hello1.txt`.

### Failure I saw
- `ossl_cipher_unpadblock:bad decrypt` (omitted `-pbkdf2` on decrypt) → match KDF flags on encrypt and decrypt.
- `enc: AEAD ciphers not supported` (tried `-aes-256-gcm` in `openssl enc`) → use AEAD via TLS/CMS/libraries, not `openssl enc`.

```mermaid
flowchart LR
    P["Plaintext + Shared Key"] --> CBC["AES-256-CBC (PKCS#7 Padding, No Integrity)"]
    P --> GCM["AES-256-GCM (AEAD: Ciphertext + Auth Tag)"]
```
