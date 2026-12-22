**What it is:** HMAC-based Key Derivation Function — a one-way KDF that splits one master secret into independent, purpose-bound subkeys using a `salt` and context label (`info`) so a leaked subkey cannot expose the master secret or sibling keys.

**Connects to:** [HMAC](HMAC.md) · [TLS-1.3](TLS-1.3.md) · [00-Crypto-MOC](../00-Crypto-MOC.md) · [OpenSSL-Cheatsheet](OpenSSL-Cheatsheet.md) · [Lab-00-Primitives](../Labs/Lab-00-Primitives.md)

### How I proved it ([Lab-00-Primitives](../Labs/Lab-00-Primitives.md))
```powershell
openssl kdf -digest SHA256 -kdfopt salt:lab00-salt -kdfopt info:encryption-key -kdfopt hexkey:$key -keylen 32 HKDF
openssl kdf -digest SHA256 -kdfopt salt:lab00-salt -kdfopt info:mac-key -kdfopt hexkey:$key -keylen 32 HKDF
```
- **Pass:** Changing only `info:` derived two completely unrelated 32-byte keys (`8C:F3...4B:B9` vs `C2:7A...39:E8`).

### Failure I saw
- `Derived key length is mandatory!` → always pass `-keylen <bytes>`.
- `kdf: Use -help for summary.` → always put `HKDF` as the final positional argument.

```mermaid
flowchart LR
    IKM["Master Secret + Salt"] --> HKDF["HKDF-SHA256"]
    HKDF -- "info: encryption-key" --> K1["32-byte Enc Key"]
    HKDF -- "info: mac-key" --> K2["32-byte MAC Key"]
```
