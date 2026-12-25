# Trivy: Vulnerability, Misconfiguration, and SBOM Scanning

Trivy is an open-source security scanner by Aqua Security that scans container images, filesystems, Git repositories, IaC manifests, and Kubernetes clusters for vulnerabilities (CVEs), misconfigurations, exposed secrets, and license issues.

## 1. Targets and Scanners

Trivy separates **what** you scan (targets) from **what** it checks for (scanners).

| Targets (`trivy <target>`) | Scanners (`--scanners`) |
|---|---|
| `image` (OCI container images and tarballs) | `vuln` (OS packages and language dependencies) |
| `fs` (local filesystems and project directories) | `misconfig` (Terraform, Kubernetes YAML, Dockerfiles, Helm) |
| `repo` (remote Git repositories) | `secret` (hardcoded API keys, tokens, private keys) |
| `k8s` (live Kubernetes cluster resources and workloads) | `license` (OSS license compliance) |
| `config` (dedicated IaC misconfiguration scan) | SBOM generation (`--format cyclonedx` / `spdx-json`) |

> [!NOTE]
> Modern Trivy versions use `--scanners` (for example, `--scanners vuln,misconfig,secret`). The older `--security-checks` flag and `config` scanner name are deprecated.

---

## 2. Installation

### Ubuntu / Debian (Official APT Repository)

```bash
sudo apt-get update
sudo apt-get install -y wget apt-transport-https gnupg
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | gpg --dearmor | sudo tee /usr/share/keyrings/trivy.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main" | sudo tee /etc/apt/sources.list.d/trivy.list
sudo apt-get update
sudo apt-get install -y trivy
trivy --version
```

### Container Execution (No Host Install)

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  -v "$HOME/.cache/trivy:/root/.cache" \
  aquasec/trivy:latest image alpine:3.20
```

Mounting a host cache directory prevents Trivy from re-downloading its vulnerability database on every container run.

---

## 3. Core Scanning Workflows

### Container Image Scans

```bash
# Basic image scan for HIGH and CRITICAL CVEs with fixes available
trivy image --severity HIGH,CRITICAL --ignore-unfixed python:3.12-alpine

# Fail a CI build (exit code 1) when blocking findings exist
trivy image --severity CRITICAL --exit-code 1 --ignore-unfixed my-registry/app:1.2.0

# Export JSON or SARIF (for GitHub Code Scanning / Security tab)
trivy image --format sarif --output trivy-results.sarif my-registry/app:1.2.0

# Generate a CycloneDX SBOM
trivy image --format cyclonedx --output sbom.cdx.json my-registry/app:1.2.0
```

### Splitting CI Gates by Fix Ownership (`--vuln-type`)

Failing builds indiscriminately on base-image OS CVEs blocks releases on upstream Linux distribution patch cadences that application teams do not control. Split scanning by ownership:

```bash
# Hard-fail on application dependencies your team declared and owns
trivy image --vuln-type library --severity CRITICAL --ignore-unfixed --exit-code 1 my-app:1.2.0

# Advisory report on base OS packages (exit code 0, tracked separately)
trivy image --vuln-type os --severity HIGH,CRITICAL --exit-code 0 my-app:1.2.0
```

> [!TIP]
> Pairing `--vuln-type library --exit-code 1` with `--vuln-type os --exit-code 0` enforces strict supply-chain gates on dependencies you control without halting deployments for unpatched upstream distro packages.

### Filesystem, IaC, and Repository Scans

```bash
# Scan a local repository for CVEs, IaC misconfigurations, and leaked secrets
trivy fs --scanners vuln,misconfig,secret .

# Scan Terraform or Kubernetes manifests specifically for misconfigurations
trivy config ./terraform

# Scan a remote Git repository
trivy repo --scanners vuln,misconfig,secret https://github.com/org/repo.git
```

### Kubernetes Cluster Scans

```bash
# Summary compliance and vulnerability report across the active kubeconfig context
trivy k8s --report summary

# Scope scan to a specific namespace
trivy k8s -n production --scanners vuln,misconfig,secret --report summary
```

> [!WARNING]
> For continuous in-cluster scanning, prefer the **Trivy Operator** (which stores `VulnerabilityReport` and `ConfigAuditReport` CRDs and exposes Prometheus metrics) rather than running ad-hoc `trivy k8s` CLI scans manually.

---

## 4. Configuration File (`trivy.yaml`)

Store repeatable CI defaults in a versioned `trivy.yaml` file and load it with `trivy --config trivy.yaml image <name>`:

```yaml
severity:
  - HIGH
  - CRITICAL

scan:
  scanners:
    - vuln
    - misconfig
    - secret

vulnerability:
  ignore-unfixed: true

exit-code: 1
```

---

## 5. High-Value CLI Flags

| Flag | Purpose |
|---|---|
| `--scanners <list>` | Select scanners: `vuln`, `misconfig`, `secret`, `license` |
| `--severity <list>` | Filter severities: `UNKNOWN`, `LOW`, `MEDIUM`, `HIGH`, `CRITICAL` |
| `--vuln-type <list>` | Scope vulnerability checks to `os` and/or `library` |
| `--ignore-unfixed` | Suppress CVEs that have no upstream fix available yet |
| `--exit-code <n>` | Exit with non-zero code (typically `1`) when findings match, gating CI |
| `-f, --format <fmt>` | Output format: `table`, `json`, `sarif`, `cyclonedx`, `spdx-json`, `github` |
| `-o, --output <file>` | Write output to a file instead of stdout |
| `-c, --config <path>` | Load configuration from a `trivy.yaml` file |

## References

- [Trivy Documentation](https://trivy.dev/latest/docs/)
- [Trivy GitHub Repository](https://github.com/aquasecurity/trivy)
- [Trivy Operator for Kubernetes](https://aquasecurity.github.io/trivy-operator/)
