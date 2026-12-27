# Programming Languages and Runtimes

DevOps and Platform engineers do not need to master every programming language, but they must understand **how** each language builds and executes code. That single distinction determines how you write Dockerfiles, CI pipelines, and Kubernetes resource limits.

---

## 1. Compiled vs. Bytecode vs. Interpreted

| Execution Model | How Code Runs | Examples | What It Means for Containers / CI |
|---|---|---|---|
| **Compiled (Native Binary)** | Source code is compiled ahead of time into a single machine-code binary for a specific OS + CPU (`linux/amd64`). | Go, Rust, C, C++ | **Multi-stage Docker builds** compile in a large SDK image and copy only the tiny binary into `scratch` or `distroless` (10 to 30 MB). |
| **Compiled to Bytecode (VM Runtime)** | Source code is compiled into intermediate bytecode (`.jar`, `.dll`), then executed by a virtual machine runtime. | Java (JVM), C# (.NET) | CI builds an immutable artifact (`.jar` via Maven/Gradle); production container needs a **JRE** (not the full JDK) and JVM memory alignment with Kubernetes limits. |
| **Interpreted (Source + Runtime)** | Source code is read and executed directly by an interpreter at runtime. | Python, JavaScript (Node.js), Bash | Production container ships the interpreter runtime + installed packages (`node_modules`, Python venv) + source files (or compiled JS bundle for React). |

---

## 2. What Is a Runtime Environment?

A **runtime environment** is the software layer that actually executes a program and connects it to the operating system (files, network, memory):

- **Node.js** is **not** a programming language and **not** a framework. It is a **JavaScript runtime** (built on Google's V8 engine) that lets JavaScript run on a server outside a web browser.
- **JVM (Java Virtual Machine)** is the runtime that executes compiled Java bytecode (`.jar` / `.class` files).
- **CPython** is the standard Python interpreter runtime that executes `.py` files.

---

## 3. Modern Language & Build Reference for DevOps

| Language | Model | Standard Runtime | Package / Build Tool | Common Slim Base Image |
|---|---|---|---|---|
| **Java (21 LTS)** | Bytecode (VM) | JVM (`jre`) | Maven (`pom.xml`), Gradle | `eclipse-temurin:21-jre-alpine` |
| **Python (3.12+)** | Interpreted | CPython | `pip`, `uv`, `poetry` (`requirements.txt` / `pyproject.toml`) | `python:3.12-slim` |
| **JavaScript / TypeScript** | Interpreted / Transpiled | Node.js (22 LTS) | `npm`, `pnpm`, `yarn` (`package.json`) | `node:22-alpine` |
| **Go (1.23+)** | Native Binary | None (statically linked) | `go mod` (`go.mod`) | `golang:1.23-alpine` (build) -> `gcr.io/distroless/static` (run) |
| **C# / .NET (8 LTS)** | Bytecode (VM) | .NET Runtime | `dotnet` (`.csproj`) | `mcr.microsoft.com/dotnet/aspnet:8.0` |
| **Bash** | Interpreted | `/bin/bash` | OS packages (`apt`/`dnf`) | Included in most Linux images (Alpine uses `/bin/sh` / `ash`) |

> [!IMPORTANT]
> **Why DevOps engineers care about SDK vs. Runtime images:** Never ship a full build toolchain (`maven`, `gcc`, `jdk`, `golang`) into a production container. Build the artifact in Stage 1 (builder image), then copy only the compiled output into a minimal runtime image in Stage 2. This cuts image size by 60 to 90% and shrinks the CVE attack surface.

## Next Step

Continue to [Frameworks and APIs](frameworks-and-apis.md).
