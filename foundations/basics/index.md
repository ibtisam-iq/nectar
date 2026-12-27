# Foundations: Day-0 Computing Basics

This section is written for engineers transitioning into DevOps and Cloud from a non-computer-science background. It covers the core software and computing mental models that every technical tutorial assumes you already know: what a server is, how languages and frameworks differ, what JSON and APIs do, how databases fit in, and how code moves from a laptop to production.

```mermaid
flowchart LR
    U["Browser / Mobile App\n(Client)"] -->|"HTTP / HTTPS (JSON)"| S["Web Server / Reverse Proxy\n(Nginx)"]
    S -->|"Forwards API calls"| A["Backend App\n(Language + Framework)"]
    A -->|"SQL / Queries"| D[("Database\n(DBMS: Postgres / MongoDB)")]
```

## Recommended Reading Order

| Step | Guide | What You Will Understand |
|---|---|---|
| 1 | [Clients, Servers, and Web Apps](client-server-and-web-apps.md) | Host vs. client vs. server, frontend/backend/database tiers, ports, and CPU architectures (`amd64` vs. `arm64`) |
| 2 | [Programming Languages and Runtimes](programming-and-runtimes.md) | Compiled vs. bytecode vs. interpreted code, runtimes (JVM, Node.js, Python), and why this matters for Docker |
| 3 | [Frameworks and APIs](frameworks-and-apis.md) | Language vs. runtime vs. library vs. framework, REST APIs, HTTP methods, and status codes |
| 4 | [Data Formats (JSON, YAML, XML, ENV)](data-formats.md) | How JSON, YAML, XML, TOML, and `.env` files structure configuration and API payloads |
| 5 | [Databases and DBMS](databases-concepts.md) | Data vs. information vs. database vs. DBMS, SQL vs. NoSQL, and how apps connect to databases |
| 6 | [SDLC and DevOps](sdlc-and-devops.md) | How software moves from commit to production (CI/CD), environments (`dev`/`staging`/`prod`), and why DevOps exists |
| 7 | [Reading CLI Commands](cli-fundamentals.md) | How to read any terminal command (`command`, `argument`, `flag`, `option`) across Linux, Git, Docker, and `kubectl` |

## Where to Go Next

These guides intentionally avoid duplicating deeper sections in Nectar. Once the Day-0 mental model is clear, continue into:

- **[Codebase Structures](../codebase-structures/README.md):** How real Java, Node.js, Python, and .NET repositories are laid out on disk.
- **[YAML Course](../yaml/README.md):** Complete guide to YAML syntax, nesting, multi-line strings, and production pitfalls.
- **[Networking](../networking/Networking.md):** IP addressing, subnets, DNS resolution, OSI layers, and TLS certificates.
- **[Linux](../linux/README.md):** Full 20-module Linux systems and shell curriculum.
