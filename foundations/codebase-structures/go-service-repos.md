# Go (Golang) Service Codebases (`go mod`, Static Binaries)

Go is the primary language of the cloud-native ecosystem (Kubernetes, Docker, Terraform, Prometheus, Argo CD, Crossplane, and custom K8s Operators). Because Go compiles directly into a single statically linked native binary, its production containers are among the smallest and most secure in infrastructure engineering.

---

## 1. Standard Go Repository Anatomy

```text
go-service/
├── go.mod                  # Module path, Go version, and direct dependencies
├── go.sum                  # Cryptographic checksums locking every dependency
├── cmd/
│   └── server/
│       └── main.go         # Application entry point
├── internal/               # Private packages usable only inside this module
├── pkg/                    # Reusable public packages (optional)
└── Dockerfile
```

---

## 2. Build Lifecycle: Download, Test, Compile

```bash
# 1. Download dependencies pinned in go.mod / go.sum
go mod download

# 2. Run all tests with race detector
go test -race ./...

# 3. Build a static Linux binary (CGO_ENABLED=0 removes libc runtime dependency)
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath -ldflags="-s -w" -o bin/server ./cmd/server

# 4. Run the binary directly (no VM, no interpreter, no external runtime)
./bin/server
```

- `CGO_ENABLED=0`: Produces a pure static binary that runs without `glibc` or `musl`.
- `-ldflags="-s -w"`: Strips debug symbols and DWARF tables to reduce binary size.

---

## 3. What Goes Into a Production Dockerfile

```dockerfile
# Stage 1: Compile static binary with Go SDK
FROM golang:1.23-alpine AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /out/server ./cmd/server

# Stage 2: Distroless runtime (single binary, zero shell, minimal CVE surface)
FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=builder /out/server /server
USER nonroot:nonroot
EXPOSE 8080
ENTRYPOINT ["/server"]
```

> [!TIP]
> Because `gcr.io/distroless/static-debian12` has no shell (`/bin/sh`), package manager, or curl binary, use `kubectl debug` with an ephemeral diagnostic container (such as DebugBox) when troubleshooting live pods in Kubernetes.
