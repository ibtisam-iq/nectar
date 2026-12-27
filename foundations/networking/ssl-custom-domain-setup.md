# Custom Domain HTTPS Architecture: Public vs. Private Environments

Exposing a web service on a custom domain (`https://app.example.com`) depends on one architectural question: **does your host have a direct public IP with ports 80/443 reachable, or is it trapped behind NAT/CGNAT?**

---

## 1. Pattern A: Public Cloud Host (AWS EC2 / ALB / Public VPS)

When your infrastructure has a public IP or cloud Load Balancer:

1. **DNS:** Point an `A` (or Route 53 `Alias`) record from `app.example.com` to the public IP or ALB DNS name.
2. **Firewall / Security Group:** Allow inbound TCP `80` (for HTTP-to-HTTPS redirect) and `443` from `0.0.0.0/0` (or restrict to Cloudflare edge IPs if proxied behind Cloudflare).
3. **TLS Termination:**
   - **On AWS ALB / CloudFront:** Provision a free, auto-renewing **AWS ACM** certificate validated via Route 53 DNS-01.
   - **On bare-metal / EC2 Nginx:** Terminate TLS on Nginx using **Certbot + Let's Encrypt** (`fullchain.pem` + `privkey.pem`) and proxy locally to `http://127.0.0.1:<app-port>`.

---

## 2. Pattern B: Private / Ephemeral / CGNAT Host (iximiuz Labs, Home Lab, Private Subnet)

When the server has **no public IP** and no inbound port forwarding is possible:

1. Run a lightweight outbound daemon (**`cloudflared`** for Cloudflare Tunnel) inside the private host or Kubernetes cluster.
2. `cloudflared` initiates an **outbound** encrypted connection to Cloudflare's edge on port `443` (requires **zero open inbound ports**).
3. Cloudflare terminates public HTTPS for `app.example.com` using its Universal SSL certificate and forwards requests over the tunnel to your local Nginx (`http://127.0.0.1:80`).

```text
Browser -> HTTPS (443) -> Cloudflare Edge (TLS termination)
                              |
                   [Outbound Encrypted Tunnel]
                              |
              cloudflared -> Nginx (:80) -> App (:8080)
```

> [!TIP]
> This outbound-tunnel pattern is how SilverStack exposes Jenkins, SonarQube, and Nexus on custom HTTPS domains from inside NAT'd microVMs without static public IPs or manual Certbot renewals.

---

## 3. Choosing the Right Approach

| Criterion | AWS ALB + ACM | Self-Managed Nginx + Certbot | Cloudflare Tunnel (`cloudflared`) |
|---|---|---|---|
| Needs public IP / open inbound ports? | Yes (ALB) | Yes (`80`/`443`) | **No (outbound only)** |
| Certificate renewal | Automatic (ACM) | Cron / systemd timer (`certbot renew`) | Automatic (Cloudflare Edge) |
| Best for | Production AWS/EKS workloads | Standalone VPS / bare metal | Private labs, CGNAT, zero-trust internal tools |

## Next Step

Continue to [Accessing Private Machines](accessing-private-machines.md).
