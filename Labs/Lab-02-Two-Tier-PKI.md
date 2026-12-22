**Related notes:** [00-Crypto-MOC](../00-Crypto-MOC.md), [PKI](../Notes/PKI.md), [X509-CSR-SAN](../Notes/X509-CSR-SAN.md), [TLS-1.3](../Notes/TLS-1.3.md)

## Goal
Build a real enterprise **two-tier PKI** in `C:\Users\jmh00\crypto-labs\lab-02`: an **Offline Root CA** signs an **Intermediate CA** (`CA:TRUE, pathlen:0`), which signs a **Leaf server cert** (`CA:FALSE`). Verify the full chain, build `fullchain.pem` in the correct order, test over TLS 1.3, and trigger broken-chain & `pathlen` failures.

## Checklist
- [x] Create working directory `C:\Users\jmh00\crypto-labs\lab-02`
- [x] Generate Offline Root CA (`rootCA.key` + `rootCA.crt`, `basicConstraints=critical,CA:TRUE`)
- [x] Generate Intermediate CA key + CSR (`interCA.key` + `interCA.csr`) and sign with Root CA (`basicConstraints=critical,CA:TRUE,pathlen:0`, `keyUsage=critical,keyCertSign,cRLSign`)
- [x] Generate Leaf server key + CSR (`leaf.key` + `leaf.csr` with SAN `DNS:app.internal.local`) and sign with **Intermediate CA** (`CA:FALSE`, `serverAuth`)
- [x] Verify the 3-tier chain (`openssl verify -CAfile rootCA.crt -untrusted interCA.crt leaf.crt`) and trigger a **missing intermediate** failure (`error 20`)
- [x] Build `fullchain.pem` (`leaf.crt` + `interCA.crt` — **never** include `rootCA.crt`) and verify a live TLS 1.3 connection (`s_server` / `s_client`)
- [x] Trigger a `pathlen:0` violation (attempt to have `interCA` sign a 2nd-level sub-CA and verify the chain)
- [x] Create 6-line concept note(s) in `Notes/` (with Mermaid diagram) and update [OpenSSL-Cheatsheet](../Notes/OpenSSL-Cheatsheet.md)

## Proven Commands
```powershell
# 1) Offline Root CA (10y)
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out rootCA.key
openssl req -x509 -new -key .\rootCA.key -days 3650 -subj "/CN=Lab-02 Offline Root CA" `
  -addext basicConstraints=critical,CA:TRUE `
  -addext keyUsage=critical,keyCertSign,cRLSign -out rootCA.crt

# 2) Intermediate CA (5y, pathlen:0)
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out interCA.key
openssl req -new -key .\interCA.key -subj "/CN=Lab-02 Issuing Intermediate CA" -out interCA.csr
openssl x509 -req -in .\interCA.csr -CA .\rootCA.crt -CAkey .\rootCA.key `
  -days 1825 -extfile inter.ext -out interCA.crt

openssl verify -CAfile .\rootCA.crt .\interCA.crt

# 3) Leaf cert signed by Intermediate CA (1y, CA:FALSE, serverAuth, SAN)
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out leaf.key
openssl req -new -key .\leaf.key -subj "/CN=app.internal.local" `
  -addext "subjectAltName=DNS:app.internal.local" -out leaf.csr
openssl x509 -req -in .\leaf.csr -CA .\interCA.crt -CAkey .\interCA.key `
  -days 365 -copy_extensions copy -extfile leaf.ext -out leaf.crt

# 4) Verify 3-tier chain
openssl verify -CAfile .\rootCA.crt -untrusted .\interCA.crt .\leaf.crt

# 5) Fullchain + Live TLS 1.3 test (two tabs)
Get-Content .\leaf.crt, .\interCA.crt | Set-Content .\fullchain.pem
openssl s_server -accept 8443 -cert .\leaf.crt -cert_chain .\interCA.crt -key .\leaf.key
openssl s_client -connect localhost:8443 -CAfile .\rootCA.crt -verify_hostname app.internal.local -brief

# 6) Trigger pathlen:0 violation (interCA -> subCA -> badleaf)
openssl x509 -req -in .\subCA.csr -CA .\interCA.crt -CAkey .\interCA.key -extfile inter.ext -out subCA.crt
openssl x509 -req -in .\leaf.csr -CA .\subCA.crt -CAkey .\subCA.key -copy_extensions copy -extfile leaf.ext -out badleaf.crt
Get-Content .\subCA.crt, .\interCA.crt | Set-Content .\badchain.pem
openssl verify -CAfile .\rootCA.crt -untrusted .\badchain.pem .\badleaf.crt
```

## Failures Observed
| Error (Verbatim) | Cause | Fix |
|---|---|---|
| `do_ext_nconf:unknown extension name` (`name=basicContraints`) | Typo in extension name | Spell `basicConstraints` |
| `def_load_bio:missing equal sign` (`CA:FALSE` in `leaf.ext`) | Omitted `basicConstraints=` prefix | Use `basicConstraints=critical,CA:FALSE` |
| `error 20 at 0 depth lookup: unable to get local issuer certificate` | Ran `openssl verify -CAfile rootCA.crt leaf.crt` without `-untrusted interCA.crt` | Pass `-untrusted .\interCA.crt` |
| `verify error:num=20` + `num=21:unable to verify the first certificate` | `s_server -cert` sent only `leaf.crt` without the intermediate | Pass `-cert_chain .\interCA.crt` to `s_server` (or configure `fullchain.pem` in nginx/Apache) |
| `error 25 at 2 depth lookup: path length constraint exceeded` | `interCA` (`pathlen:0`) signed `subCA` which issued `badleaf.crt` | Expected RFC 5280 enforcement by verifier |

## Key Takeaways
- Keep Root CA offline; an Intermediate CA breach can be revoked without replacing the Root CA on every endpoint.
- `-untrusted` means "not pre-installed in the trust store" — bridge certs must be verified back to a trusted Root CA.
- `fullchain.pem` order: **leaf first, intermediate second, never root**.
- `pathlen:0` is enforced by the verifying client, blocking any leaf cert issued under a rogue sub-CA.
