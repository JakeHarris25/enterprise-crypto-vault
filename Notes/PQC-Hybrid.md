
- **What it is:** Post-Quantum Cryptography hybrid key exchange — combining a classical algorithm (e.g., X25519) with a post-quantum KEM (e.g., ML-KEM-768) so security holds if either primitive remains unbroken.
- **Connects to:** [TLS-1.3](TLS-1.3.md), [PKI](PKI.md)
- **How I proved it:** `openssl s_client -connect localhost:8443 -CAfile .\rootCA.crt -verify_hostname localhost -brief` negotiated `Negotiated TLS1.3 group: X25519MLKEM768` by default in OpenSSL 4.1.1 ([Lab-01-Local-CA](../Labs/Lab-01-Local-CA.md)).
- **Failure I saw:** TODO — record an unsupported group fallback, ClientHello size/fragmentation issue, or peer rejection.
