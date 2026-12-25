# Nginx

Operational reference for Nginx as a reverse proxy, static file server, TLS terminator, and load balancer across bare metal, virtual machines, and containers.

## Current Notes

- [Configuration and Reverse Proxy](configuration-and-reverse-proxy.md): Master `nginx.conf`, Ubuntu vs. RHEL/`nginx.org` directory layouts, `location` matching priority, SPA `try_files`, reverse-proxy headers, `upstream` pools, WebSocket `map`, streaming/buffering, security headers, TLS/Certbot, and health probes.

## Planned Expansion (Blueprint v2)

When expanded into a full four-layer Nectar tool folder (`plan/nginx/`), Nginx will split into dedicated modules:

- `00-architecture/`: Master/worker process model, event-driven I/O, `worker_processes`, `worker_connections`, and `ulimit`.
- `01-reverse-proxy-and-routing/`: `location` precedence, `upstream` load balancing, keepalive pools, WebSockets, and gRPC proxying.
- `02-tls-and-security/`: Modern TLS 1.2/1.3, OCSP stapling, Certbot/ACME automation, rate limiting, and security headers.
- `03-caching-and-tuning/`: Static asset caching, microcaching, gzip/brotli compression, buffering, and timeouts.
- `reference/`, `interview/`, `labs/`: Cheatsheet, L1 to L4 interview checkpoints, and break-fix drills.
