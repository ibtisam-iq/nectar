# Nginx Configuration and Reverse Proxy Guide

Nginx sits in front of application backends as an event-driven web server, TLS terminator, and reverse proxy. Clients talk only to Nginx on ports 80 and 443, while Nginx either serves static assets directly from disk or forwards dynamic traffic to upstream application processes (Node.js, Python, Java, Jenkins).

## 1. Directory Layouts and Default Web Roots

Directory structure and web roots differ depending on whether Nginx is installed from Ubuntu/Debian distribution packages, RHEL/Rocky packages, or the official `nginx.org` upstream repository (including official Docker images).

| Distribution / Source | Main Config | Active Site Configs | Default Web Root | Worker User |
|---|---|---|---|---|
| **Ubuntu / Debian (`apt` distro repo)** | `/etc/nginx/nginx.conf` | `/etc/nginx/sites-enabled/*` (symlinks to `sites-available/`) and `/etc/nginx/conf.d/*.conf` | `/var/www/html` | `www-data` |
| **RHEL / Rocky / Amazon Linux (`dnf`)** | `/etc/nginx/nginx.conf` | `/etc/nginx/conf.d/*.conf` | `/usr/share/nginx/html` | `nginx` |
| **Official `nginx.org` repo / Docker image** | `/etc/nginx/nginx.conf` | `/etc/nginx/conf.d/*.conf` (no `sites-available/` directory) | `/usr/share/nginx/html` | `nginx` |

> [!NOTE]
> Verify the active `root` directive directly on any host instead of guessing:
> ```bash
> sudo nginx -T | grep -E "^\s*(root|include)\s+"
> ```

### Avoiding Port 80 Conflicts on Ubuntu Bare Metal

Ubuntu's distro package enables `/etc/nginx/sites-enabled/default`, which listens on port 80 with `default_server`. When placing a custom site config in `/etc/nginx/conf.d/`, remove the default symlink to prevent port 80 collisions:

```bash
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

In containers built from the official `nginx` image, there is no `sites-enabled/` directory; copying your file to `/etc/nginx/conf.d/default.conf` replaces the default cleanly.

> [!TIP]
> When writing files into root-owned web roots via shell redirection, use `sudo tee` instead of `sudo echo > ...`. The shell evaluates `>` as your unprivileged user before `sudo` executes, causing `Permission denied`.
> ```bash
> echo "ok" | sudo tee /var/www/html/index.html > /dev/null
> ```

---

## 2. Master Configuration (`/etc/nginx/nginx.conf`)

`/etc/nginx/nginx.conf` defines global worker, logging, and HTTP settings, then loads site-specific `server {}` blocks via `include`.

```nginx
user www-data;
worker_processes auto;

error_log /var/log/nginx/error.log warn;
pid /run/nginx.pid;

events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    access_log /var/log/nginx/access.log;

    sendfile on;
    keepalive_timeout 65;
    server_tokens off;

    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
}
```

- **`worker_processes auto`:** Spawns one worker process per available CPU core.
- **`worker_connections 1024`:** Maximum simultaneous connections per worker (total theoretical connections = `worker_processes * worker_connections`, bounded by OS file descriptor limits).
- **`server_tokens off`:** Suppresses the Nginx version number in HTTP response headers and default error pages.

---

## 3. Core Virtual Host and Routing Directives

The example below serves a built Single-Page Application (SPA) from disk while reverse-proxying `/api/` requests to an upstream backend.

```nginx
server {
    listen 80;
    server_name _;

    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://server:5000;
        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### `listen` and `server_name`
- `listen 80;` / `listen 443 ssl;` binds the socket port. Adding `default_server` designates the fallback `server {}` block when no `Host` header matches.
- `server_name` matches the incoming HTTP `Host` header:
  - Exact domain: `server_name example.com www.example.com;`
  - Catch-all (standard inside containers): `server_name _;`

### `location` Matching Priority

Nginx evaluates `location` blocks in strict precedence order, not file order:

| Modifier | Match Type | Priority |
|---|---|---|
| `location = /path` | Exact match (stops searching immediately) | 1 (Highest) |
| `location ^~ /prefix` | Longest prefix match; skips regex checks if selected | 2 |
| `location ~ regex` | Case-sensitive regex (first match in file wins) | 3 |
| `location ~* regex` | Case-insensitive regex (first match in file wins) | 3 |
| `location /prefix` | Standard longest prefix match | 4 |
| `location /` | Catch-all fallback | 5 (Lowest) |

### `try_files` for Single-Page Applications (React, Vue, Angular)

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

For a request such as `/dashboard/users`, Nginx checks whether a file (`$uri`) or directory (`$uri/`) exists on disk. If neither exists, it serves `/index.html` so client-side routing handles the path instead of returning a `404`.

### `proxy_pass` and Forwarded Headers

Because Nginx opens a new HTTP connection to the backend, the upstream sees Nginx's IP and hostname unless headers are explicitly forwarded:

- **`Host $host`:** Preserves the original domain requested by the client.
- **`X-Real-IP $remote_addr`:** Passes the client's IP address.
- **`X-Forwarded-For $proxy_add_x_forwarded_for`:** Appends the client IP to the proxy chain.
- **`X-Forwarded-Proto $scheme`:** Tells the backend whether the original request arrived over `http` or `https`.
- **`proxy_http_version 1.1`:** Uses HTTP/1.1 instead of Nginx's default HTTP/1.0 upstream protocol, enabling persistent keepalive connections and WebSocket upgrades.

> [!IMPORTANT]
> Watch trailing slashes on `proxy_pass`:
> - `proxy_pass http://server:5000;` (no URI path) forwards `/api/users` as `/api/users`.
> - `proxy_pass http://server:5000/;` (with trailing slash) strips the matched location prefix `/api/` and forwards `/users`.

---

## 4. Production Reverse-Proxy Patterns (Upstream, WebSockets, Streaming)

Used in production backends such as Jenkins, SonarQube, and long-running APIs:

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

upstream app_backend {
    server 127.0.0.1:8080 fail_timeout=0;
    keepalive 32;
}

server {
    listen 80 default_server;
    server_name _;

    ignore_invalid_headers off;

    location /health {
        access_log off;
        default_type text/plain;
        return 200 "healthy\n";
    }

    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2)$ {
        proxy_pass http://app_backend;
        expires 1d;
        add_header Cache-Control "public, immutable" always;
    }

    location / {
        proxy_pass http://app_backend;
        proxy_http_version 1.1;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade           $http_upgrade;
        proxy_set_header Connection        $connection_upgrade;

        proxy_redirect          off;
        proxy_buffering         off;
        proxy_request_buffering off;

        proxy_connect_timeout   150s;
        proxy_send_timeout      100s;
        proxy_read_timeout      100s;
    }
}
```

### Key Directives Explained
- **`upstream` + `keepalive 32`:** Pools up to 32 idle TCP connections per worker to the backend and allows scaling out to multiple backend servers. Pair with `proxy_http_version 1.1;` and `proxy_set_header Connection "";` (or the `map` above) so keepalive connections are not closed on standard requests.
- **`map $http_upgrade $connection_upgrade`:** Supports both standard HTTP requests and WebSocket upgrades (used for live build log streaming in Jenkins or real-time apps).
- **`proxy_buffering off` and `proxy_request_buffering off`:** Streams backend responses (such as live logs) immediately without waiting for full buffering in Nginx memory, and streams large uploads directly to the backend.
- **`proxy_redirect off`:** Prevents Nginx from rewriting backend `Location` redirect headers when the backend already constructs its own external URLs.
- **`/health` endpoint:** Responds directly from Nginx with `200 healthy` and `access_log off` so load balancer and Kubernetes probes do not pollute access logs or hit the backend.

---

## 5. TLS Termination and Modern Security Headers

### HTTP-to-HTTPS Redirect and TLS Block

```nginx
server {
    listen 80;
    server_name example.com www.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    http2 on;
    server_name example.com www.example.com;

    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options           "SAMEORIGIN"                          always;
    add_header X-Content-Type-Options    "nosniff"                             always;
    add_header Referrer-Policy           "strict-origin-when-cross-origin"     always;

    location / {
        proxy_pass http://app_backend;
        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

> [!WARNING]
> Do **not** include the legacy `X-XSS-Protection: 1; mode=block` header. Modern browsers and OWASP deprecated it because legacy XSS auditors could introduce side-channel vulnerabilities. Use `Content-Security-Policy` (CSP) instead when enforcing XSS controls.

### Issuing Certificates with Certbot

When configuring TLS on a fresh host before certificate files exist on disk, `nginx -t` will fail if `ssl_certificate` already references `/etc/letsencrypt/live/...`. Issue the certificate first (using `--nginx` against an HTTP-only block, or `--standalone` while Nginx is temporarily stopped), then enable the `443 ssl` block:

```bash
sudo certbot --nginx -d example.com -d www.example.com
sudo certbot renew --dry-run
```

---

## 6. Safe Validation and Reload Workflow

Always validate syntax before reloading so a typo never takes down active traffic:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

`systemctl reload nginx` performs a graceful reload (spawning new workers with the updated config and draining existing connections) rather than dropping active requests with `restart`.

### Bare Metal vs. Container Summary

| Setting | Bare Metal / VM | Container (Docker / Kubernetes) |
|---|---|---|
| `root` | Host build path (e.g., `/var/www/app/dist`) | `/usr/share/nginx/html` |
| `proxy_pass` | `http://127.0.0.1:<port>` | `http://<service-name>:<port>` |
| `server_name` | Real domain or `localhost` | `_` (catch-all) |
| Config file location | `/etc/nginx/conf.d/*.conf` or `sites-enabled/` | `/etc/nginx/conf.d/default.conf` |
| Reload | `sudo nginx -t && sudo systemctl reload nginx` | `nginx -t && nginx -s reload` |
