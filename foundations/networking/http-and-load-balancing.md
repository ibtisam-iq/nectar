# HTTP Protocols and Load Balancing (Layer 7)

HTTP (Hypertext Transfer Protocol) is the application-layer protocol powering web browsers, REST APIs, webhooks, and Kubernetes API traffic.

---

## 1. HTTP/1.1 vs. HTTP/2 vs. HTTP/3

| Version | Transport | Key Architecture | Operational Impact |
|---|---|---|---|
| **HTTP/1.1** | TCP | Text-based; persistent keep-alive connections, but **head-of-line (HOL) blocking** (one request at a time per connection) | Browsers open 6 parallel TCP connections per domain; still standard for simple internal upstream proxies (`proxy_http_version 1.1`). |
| **HTTP/2** | TCP + TLS | Binary framing; **multiplexing** many concurrent streams over a single TCP connection + HPACK header compression | Much faster web/API loading and required by **gRPC**; still suffers TCP-level HOL blocking on packet loss. |
| **HTTP/3** | **UDP (QUIC)** | Built-in TLS 1.3 over UDP; independent streams eliminate TCP HOL blocking; faster connection migration (Wi-Fi -> 5G) | Requires **UDP port 443** open on firewalls/edge proxies (Cloudflare, CloudFront, Envoy). |

---

## 2. Forward Proxy vs. Reverse Proxy

- **Forward Proxy:** Sits in front of **clients** (outbound). Hides client IPs, enforces corporate egress filtering, or caches outbound downloads.
- **Reverse Proxy:** Sits in front of **servers** (inbound). Clients think they are talking directly to the application, while the reverse proxy (Nginx, Envoy, HAProxy, AWS ALB) handles TLS termination, compression, path routing, rate limiting, and backend health checks.

---

## 3. L4 vs. L7 Load Balancing

| Feature | Layer 4 Load Balancer (e.g., AWS NLB) | Layer 7 Load Balancer (e.g., AWS ALB, Nginx, Envoy / Gateway API) |
|---|---|---|
| Inspects | IP address and TCP/UDP port only | Full HTTP/HTTPS request (Host, path, headers, cookies, methods) |
| Routing capability | Forwards raw TCP/UDP streams to target pool | Host-based (`api.example.com`) and path-based (`/api/v2/*`) routing |
| TLS termination | Optional (can pass encrypted TLS straight through to backend) | Terminates TLS at the load balancer (requires certificate on LB) |
| Latency & throughput | Ultra-low latency, millions of RPS, static IPs | Slightly higher overhead, rich application awareness and WAF support |

---

## 4. Health Checks, WebSockets, and CORS

- **Health checks:** Load balancers periodically probe a lightweight endpoint (such as `GET /healthz`) and automatically stop sending traffic to unhealthy instances or pods.
- **WebSockets (`ws://` / `wss://`):** Starts as an HTTP/1.1 request with `Upgrade: websocket` and `Connection: upgrade`, then switches the same TCP connection into a persistent, full-duplex bidirectional stream (used for live logs, chat, and `kubectl exec`).
- **CORS (Cross-Origin Resource Sharing):** A browser security policy that blocks JavaScript on `https://app.example.com` from calling `https://api.example.com` unless the backend responds with matching `Access-Control-Allow-Origin` headers. Note that CORS is enforced by **browsers**, not by `curl` or server-to-server calls.

## Next Step

Continue to [SSL/TLS Certificates Guide](ssl-tls-certificates-guide.md).
