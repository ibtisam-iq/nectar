# SSL/TLS Certificates Guide

**TLS (Transport Layer Security)** (commonly still referred to by its deprecated predecessor name, SSL) provides three guarantees over untrusted networks: **encryption** (eavesdroppers cannot read traffic), **integrity** (data cannot be altered in transit), and **authentication** (you verify you are talking to the real server, not an impersonator).

> [!NOTE]
> For Linux host commands (`openssl x509`, `openssl s_client`, updating system trust stores on RHEL and Ubuntu), see [Linux Module 15: OpenSSL and Trust Store](../linux/15-security/openssl-and-trust-store.md).

---

## 1. Asymmetric vs. Symmetric Encryption in TLS

TLS combines **both** cryptographic models to get security and speed:

1. **Asymmetric encryption (public/private key pairs, e.g., ECDSA / RSA) during the handshake:** Proves the server's identity and safely derives a shared ephemeral session key (via ECDHE, providing **Forward Secrecy** so compromising the private key later cannot decrypt past recorded traffic).
2. **Symmetric encryption (single shared session key, e.g., AES-256-GCM / ChaCha20-Poly1305) for bulk data:** Fast enough to encrypt gigabytes of HTTP traffic with minimal CPU cost.

### TLS 1.3 Handshake (1-RTT)

```text
Client                                          Server
  |  ---- ClientHello (SNI, ciphers, key_share) ---->  |
  |  <--- ServerHello + Encrypted Certificate +        |
  |       CertificateVerify + Finished --------------  |
  |  ---- Finished + Encrypted HTTP Request -------->  |
```

TLS 1.3 cuts handshake latency to **1 round trip** (down from 2 RTTs in TLS 1.2) and removes weak legacy ciphers and static RSA key exchange.

---

## 2. X.509 Certificate Anatomy and Chain of Trust

An X.509 certificate binds a **domain name** (`SAN`, Subject Alternative Name) to a **public key**, cryptographically signed by a **Certificate Authority (CA)**.

```text
Root CA (pre-installed in OS / browser trust store, e.g., ISRG Root X1)
   └── signs -> Intermediate CA (e.g., Let's Encrypt E5 / R10)
          └── signs -> Leaf Certificate (ibtisam-iq.com, *.ibtisam-iq.com)
```

When a client connects, it walks the signature chain from the server's **Leaf certificate** through the **Intermediate CA** up to a trusted **Root CA** installed on the client OS.

### Common PEM Files Explained (Let's Encrypt / Certbot)

| File | Contents | Who Sees It? |
|---|---|---|
| `cert.pem` | Leaf certificate only (missing intermediates) | Public (incomplete on its own) |
| `chain.pem` | Intermediate CA certificate(s) | Public |
| **`fullchain.pem`** | Leaf + Intermediate(s) concatenated (**always configure this in Nginx/Envoy**) | Public |
| **`privkey.pem`** | Your private key (must stay `chmod 600`, root-owned) | **Server only (NEVER share or commit)** |

> [!WARNING]
> Configuring `ssl_certificate` with `cert.pem` instead of `fullchain.pem` often looks fine in desktop browsers (which cache intermediates) but fails with `unable to verify the first certificate` in `curl`, Go, Python, and mobile clients.

---

## 3. SNI, mTLS, and ACME Automation

- **SNI (Server Name Indication):** Sent in the plaintext `ClientHello` so a single IP address (such as an ALB, Nginx server, or Cloudflare edge) hosting 50 domains knows **which** domain's TLS certificate to present before HTTP headers are decrypted.
- **mTLS (Mutual TLS):** Standard TLS authenticates only the server. **mTLS** requires **both** server and client to present valid certificates signed by a trusted CA (standard in Kubernetes control-plane components, Cilium/Istio service meshes, and zero-trust microservice architectures).
- **ACME / Let's Encrypt Challenge Types:**
  - **HTTP-01:** CA fetches a token over public HTTP port 80 (`/.well-known/acme-challenge/`). Simple, requires public port 80; does **not** support wildcard (`*.example.com`) certs.
  - **DNS-01:** Certbot or `cert-manager` creates a temporary `_acme-challenge.<domain>` `TXT` record via DNS API (Cloudflare, Route 53). Works for **private/internal** clusters with zero open ports and supports **wildcard certificates**.

---

## 4. Common TLS Errors and Root Causes

| Error | Root Cause | Fix |
|---|---|---|
| `certificate has expired` | Certbot / `cert-manager` auto-renewal failed or Nginx was never reloaded after renewal | Renew cert and run `systemctl reload nginx` |
| `unable to verify the first certificate` | Missing Intermediate CA (used `cert.pem` instead of `fullchain.pem`) or private internal CA not in trust store | Switch to `fullchain.pem` or install internal Root CA into OS trust store |
| `Hostname mismatch` / `IP SAN` error | Certificate SAN does not include the domain (or IP) being requested | Issue cert with matching SAN or use `curl --resolve` with the real hostname |
| `x509: certificate signed by unknown authority` | Self-signed cert or corporate proxy MITM CA not trusted by the client runtime | Add the CA certificate to the container/OS trust store |

## Next Step

Continue to [Custom Domain HTTPS Setup](ssl-custom-domain-setup.md).
