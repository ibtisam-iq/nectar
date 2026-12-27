# Codebase Anatomy: How to Read Any Repository Before Writing a Dockerfile or CI Pipeline

You cannot write a reliable Dockerfile, CI pipeline, or Kubernetes Deployment for an application until you understand how its repository is built, tested, packaged, and started. This section breaks down real application repositories from an infrastructure engineer's point of view (not as a programming course).

> [!NOTE]
> If terms like compiled vs. interpreted, runtime, framework, or REST API are still new, read [Foundations: Basics](../basics/index.md) first.

---

## 1. The 5-Step DevOps Repository Audit

Whenever a team hands you an unfamiliar Git repository to containerize or automate, answer these five questions in order:

1. **Language and exact runtime version:** Check `pom.xml` (`java.version`), `package.json` (`engines`), `.python-version` / `pyproject.toml`, `*.csproj` (`TargetFramework`), or `go.mod`.
2. **Dependency manifest and lockfile:** Identify what declares dependencies and what pins exact versions (`package-lock.json`, `poetry.lock`, `uv.lock`, `go.sum`, `pom.xml`).
3. **Lifecycle commands (local -> CI):** Identify the exact commands for **install/restore**, **compile/build**, **test**, **lint/scan**, and **start**.
4. **Build output (artifact vs. source):** Determine whether the build produces a standalone compiled artifact (`.jar`, static binary, `publish/`, `dist/`) or runs source files directly inside an interpreter.
5. **Runtime contract:** Identify the listening port, required environment variables (DB URL, API keys), health-check path (`/health`, `/actuator/health`), and external dependencies (PostgreSQL, Redis, Kafka).

---

## 2. Source Code vs. Artifact vs. Container Image

Beginners often blur these three stages together:

| Stage | What It Is | Example | Where It Lives |
|---|---|---|---|
| **Source Code** | Human-readable files written by developers | `src/`, `pom.xml`, `package.json`, `app.py` | Git repository (GitHub / GitLab) |
| **Build Artifact** | Compiled or bundled output created by a build tool | `target/app-1.0.0.jar`, `dist/` static files, `/app/server` Go binary, `publish/App.dll` | Build runner -> Artifact Registry (Nexus, Artifactory) or next Docker stage |
| **Container Image** | Immutable OCI package bundling the runtime + artifact + OS libraries | `ghcr.io/org/orders-api:1.4.2-a1b2c3d` | Container Registry (GHCR, ECR, Docker Hub, Nexus) |

> [!IMPORTANT]
> **Multi-stage Docker rule:** Always separate the **build stage** (which needs compilers, Maven, npm, or Go SDKs) from the **runtime stage** (which runs only the final artifact on a minimal JRE, Nginx, slim Python, or distroless image). Never ship source code or build tools into production containers unless the runtime requires them.

---

## 3. Repository Layouts: Monolith, Multi-Tier, and Microservices

- **Single-service Monolith:** One manifest (`pom.xml` or `requirements.txt`) at repo root -> one build pipeline, one Dockerfile, one Deployment.
- **3-Tier Web App (`client/` + `server/`):** Two separate subdirectories with independent dependency files (for example, React in `client/package.json` served by Nginx, Express in `server/package.json` talking to PostgreSQL) -> two Dockerfiles and two services.
- **Microservices (Monorepo vs. Polyrepo):**
  - **Monorepo:** Multiple services in one Git repo (`services/auth/`, `services/orders/`, `services/payments/`). CI uses path-change detection so only modified services rebuild.
  - **Polyrepo:** Each microservice has its own Git repo and CI pipeline.
  - **How microservices connect:** Services never hardcode IP addresses; they talk over internal DNS names (Compose service name or Kubernetes Service DNS like `http://orders.default.svc.cluster.local:8080`) injected via environment variables.

---

## 4. Language-by-Language Repository Guides

| Ecosystem | Build & Dependency Tool | Output Artifact | Guide |
|---|---|---|---|
| **Java / Spring Boot** | Maven (`mvn`) / Gradle | Fat `.jar` in `target/` | [Java & Spring (Maven)](java-maven-repos.md) |
| **Node.js / Express / React** | `npm` / `pnpm` / `yarn` | Static `dist/` (SPA) or JS + `node_modules/` (API) | [Node.js, Express & React](nodejs-web-repos.md) |
| **Python / Flask / FastAPI** | `pip` / `uv` + `venv` | Source + installed packages + Gunicorn/Uvicorn | [Python Web & APIs](python-app-repos.md) |
| **.NET / ASP.NET Core** | `dotnet` CLI (NuGet) | Published `.dll` bundle in `publish/` | [.NET & C# Apps](dotnet-app-repos.md) |
| **Go (Golang)** | `go` toolchain (`go mod`) | Single static binary | [Go Services](go-service-repos.md) |
