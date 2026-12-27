# Clients, Servers, and Web Applications

Before learning Docker, Kubernetes, or AWS, you need a clear picture of what a "server" actually is and how a normal website or mobile app works behind the scenes.

---

## 1. Host, Client, and Server

These three words are used constantly in infrastructure work:

- **Host:** Any computer, virtual machine, or container connected to a network with an IP address.
- **Client:** Software that **initiates** a request for data or an action (a web browser like Chrome, a mobile app, or a CLI tool like `curl`).
- **Server:** Used in two related ways:
  1. **Hardware / Machine:** A computer (often a Linux VM in AWS EC2 or a data center) that stays powered on 24/7 to run software.
  2. **Software Process:** A program running on that machine that **listens** on a network port and responds to client requests (such as Nginx, PostgreSQL, or a Node.js API).

> [!NOTE]
> The same machine can act as both a server and a client at the same time. For example, your backend API is a **server** to the user's browser, and simultaneously a **client** when it queries PostgreSQL.

---

## 2. The Three Layers of a Web Application

Almost every modern web application is split into three distinct responsibilities:

| Layer | Also Called | What It Does | Typical Examples |
|---|---|---|---|
| **Presentation** | Frontend / UI | Renders screens, buttons, and forms in the user's browser | HTML/CSS/JavaScript, React, Vue, Angular |
| **Application Logic** | Backend / API | Authenticates users, enforces business rules, processes payments, calls external services | Java (Spring Boot), Python (FastAPI/Flask/Django), Node.js (Express), Go |
| **Data** | Database / Persistence | Stores and retrieves application state permanently on disk | PostgreSQL, MySQL, MongoDB, Redis |

### 2-Tier vs. 3-Tier and Monolith vs. Microservices
- **2-Tier Architecture:** The frontend talks directly to a backend or database with minimal separation (common in simple internal tools or early prototypes).
- **3-Tier Architecture:** Presentation (Nginx serving React), Application Logic (Express/Spring Boot API), and Data (PostgreSQL) run as separate layers that can be scaled and secured independently.
- **Monolith:** All backend features (users, orders, payments) live inside **one** codebase and deploy as **one** unit. Simpler to operate for small teams.
- **Microservices:** Each domain (users, orders, payments) is split into its own independent service and deployment unit, communicating over HTTP/gRPC or message queues. Adds operational complexity and usually requires container orchestration (Kubernetes).

---

## 3. Ports and Protocols (High-Level View)

An IP address identifies **which machine** to reach; a **port number** (`1` to `65535`) identifies **which program** on that machine should receive the traffic.

| Port | Protocol / Service | Typical Role |
|---|---|---|
| `22` | SSH | Encrypted remote terminal access to Linux servers |
| `80` | HTTP | Unencrypted web traffic (usually redirected to `443`) |
| `443` | HTTPS | Encrypted web traffic (HTTP over TLS) |
| `3306` | MySQL / MariaDB | Relational database connections |
| `5432` | PostgreSQL | Relational database connections |
| `6379` | Redis | In-memory cache and key-value store |
| `8080` / `3000` / `5000` | Custom HTTP | Common internal ports for backend apps behind a reverse proxy |

> [!TIP]
> For deep coverage of IPv4/CIDR, public vs. private IPs, DNS resolution, OSI layers, and TLS certificates, see [Networking](../networking/Networking.md).

---

## 4. CPU Architectures (`amd64` vs. `arm64`)

Compiled software and container images target a specific CPU instruction set:

- **`amd64` (`x86_64`):** Standard 64-bit Intel and AMD processors used in most servers and Windows/Linux laptops.
- **`arm64` (`aarch64`):** 64-bit ARM processors used in Apple Silicon Macs (M1/M2/M3/M4), AWS Graviton EC2 instances, and Raspberry Pi.

This matters in DevOps because a Docker image built on an Apple Silicon Mac (`arm64`) will fail with `exec format error` on an Intel/AMD cloud server (`amd64`) unless you build a multi-architecture image with `docker buildx`.

## Next Step

Continue to [Programming Languages and Runtimes](programming-and-runtimes.md).
