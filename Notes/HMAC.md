**What it is:** Hash-based Message Authentication Code — combines a hash ([SHA-256](SHA-256.md)) with a shared secret key for **integrity** and **authentication**, but **not** confidentiality or non-repudiation (any key holder can forge the same tag).

**Connects to:** [SHA-256](SHA-256.md) · [HKDF](HKDF.md) · [00-Crypto-MOC](../00-Crypto-MOC.md) · [OpenSSL-Cheatsheet](OpenSSL-Cheatsheet.md) · [Lab-00-Primitives](../Labs/Lab-00-Primitives.md)

### How I proved it ([Lab-00-Primitives](../Labs/Lab-00-Primitives.md))
```powershell
$key = openssl rand -hex -n 32
openssl mac -macopt hexkey:$key -digest SHA256 -in .\hello1.txt HMAC
```
- **Pass:** 256-bit keyed tags differed completely for a 1-byte change (`92BF67...BE50` vs `FCED3D...0640`).

### Failure I saw
- `Invalid MAC name HMAC256` (`inner_evp_generic_fetch:unsupported`) → MAC name is `HMAC` with `-digest SHA256`.
- Command hung waiting on stdin when `-in` was omitted → always pass `-in <file>` and `hexkey:` for hex keys.

```mermaid
flowchart LR
    M["Message"] --> H["HMAC-SHA256"]
    K["Shared Secret Key"] --> H
    H --> T["Auth Tag (Integrity + Auth, No Non-Repudiation)"]
```
