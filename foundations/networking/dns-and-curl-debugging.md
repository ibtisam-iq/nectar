# DNS Resolution and cURL Debugging

**DNS (Domain Name System)** translates human-readable hostnames (`api.example.com`) into IP addresses (`203.0.113.10`). DNS runs primarily on **UDP port 53** (falling back to TCP port 53 for large responses and zone transfers).

---

## 1. How a DNS Lookup Works End-to-End

When you open `https://ibtisam-iq.com`, resolution checks local caches before traversing the global hierarchy:

1. **Browser DNS cache** -> **OS resolver cache** -> **`/etc/hosts`** (static local overrides checked first on Linux per `/etc/nsswitch.conf`).
2. **Recursive Resolver** (your ISP, `1.1.1.1`, `8.8.8.8`, or VPC DNS at `.2`): If uncached, it performs iterative queries on your behalf:
   - Asks a **Root Nameserver (`.`)**: *"Who manages `.com`?"* -> returns `.com` TLD servers.
   - Asks a **TLD Nameserver (`.com`)**: *"Who is authoritative for `ibtisam-iq.com`?"* -> returns the domain's authoritative NS records (for example, Cloudflare or Route 53).
   - Asks the **Authoritative Nameserver**: *"What is the `A` record for `ibtisam-iq.com`?"* -> returns the IP address and **TTL (Time To Live)**.
3. The recursive resolver caches the answer for `TTL` seconds and returns it to your OS.

---

## 2. Essential DNS Record Types

| Record | Purpose | Example |
|---|---|---|
| **`A`** | Maps hostname -> IPv4 address | `api.example.com -> 203.0.113.10` |
| **`AAAA`** | Maps hostname -> IPv6 address | `api.example.com -> 2001:db8::1` |
| **`CNAME`** | Alias from one hostname to another canonical hostname (cannot be used at the zone apex `example.com` per RFC 1034) | `www.example.com -> example.com` |
| **`ALIAS` / Route 53 Alias** | Provider-level apex alias that resolves to an AWS ALB, CloudFront, or S3 endpoint at the root domain | `example.com -> d111111.cloudfront.net` |
| **`NS`** | Delegates a domain or subdomain to authoritative nameservers | `example.com -> ns1.cloudflare.com` |
| **`MX`** | Mail servers responsible for receiving email for the domain (with priority) | `10 mail.example.com` |
| **`TXT`** | Arbitrary text (domain verification, SPF, DKIM, DMARC, ACME DNS-01 challenges) | `v=spf1 include:_spf.google.com ~all` |
| **`PTR`** | Reverse DNS (IP -> hostname; used for email reputation and audit logs) | `10.113.0.203.in-addr.arpa -> mail.example.com` |
| **`SRV`** | Service discovery (hostname + port, used inside Kubernetes CoreDNS) | `_http._tcp.web.default.svc.cluster.local` |
| **`SOA`** | Start of Authority (primary NS, serial number, refresh/retry/negative-cache TTLs) | Zone metadata |

> [!TIP]
> **Inspecting DNS with `dig`:**
> ```bash
> dig +short A ibtisam-iq.com           # Fast IP lookup
> dig +trace ibtisam-iq.com             # Watch full Root -> TLD -> Authoritative chain
> dig @1.1.1.1 NS ibtisam-iq.com        # Query a specific resolver directly
> ```

---

## 3. Debugging Routing & TLS with `curl --resolve` vs. `-H "Host:"`

When testing a new Nginx virtual host, AWS ALB, or Kubernetes Gateway API `HTTPRoute` **before** public DNS points to it, engineers use either `-H "Host:"` or `--resolve`. They behave very differently over HTTPS.

| Technique | Command | Works on HTTP? | Works on HTTPS (SNI + Cert)? |
|---|---|---|---|
| **Host header only** | `curl -H "Host: app.example.com" https://203.0.113.10` | Yes | **Fails** (TLS SNI sends `203.0.113.10`, wrong cert returned, hostname mismatch) |
| **`--resolve` (Recommended)** | `curl --resolve app.example.com:443:203.0.113.10 https://app.example.com` | Yes | **Works cleanly** (overrides DNS in memory, sends correct SNI + `Host` header, validates real TLS certificate) |

```bash
# Test a Kubernetes Gateway / ALB endpoint before switching live Route 53 DNS
curl -v --resolve api.example.com:443:203.0.113.10 https://api.example.com/health
```

> [!IMPORTANT]
> `--resolve` acts like a temporary, per-command `/etc/hosts` entry without requiring `sudo` or polluting system DNS. Always prefer `curl --resolve` over `curl -k -H "Host:"` so you verify **both** HTTP routing and real TLS certificate validation at the same time.

## Next Step

Continue to [HTTP and Load Balancing](http-and-load-balancing.md).
