# Advanced YAML and Production Pitfalls

Beyond basic scalars, lists, and mappings, four YAML features and edge cases show up constantly in production Kubernetes manifests, Docker Compose files, and CI/CD pipelines.

---

## 1. Multi-Document Streams (`---` and `...`)

A single YAML file can contain multiple independent documents separated by `---` (document start) and optionally closed by `...` (document end). Kubernetes uses this heavily to bundle related resources in one manifest:

```yaml
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-config
data:
  APP_ENV: production
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 8080
```

---

## 2. Anchors (`&`), Aliases (`*`), and Merge Keys (`<<`)

Anchors let you define a block once and reuse it across the same file to avoid repetition (widely used in Docker Compose and GitLab CI):

```yaml
x-common-env: &common_env
  LOG_LEVEL: info
  TZ: UTC

services:
  api:
    image: my-org/api:1.4.0
    environment:
      <<: *common_env
      PORT: "8080"

  worker:
    image: my-org/worker:1.4.0
    environment:
      <<: *common_env
      QUEUE: jobs
```

- `&common_env` creates an **anchor** naming the block.
- `*common_env` is an **alias** referencing that anchor.
- `<<: *common_env` **merges** all keys from the anchored mapping into the current mapping (local keys override merged keys).

> [!NOTE]
> Merge keys (`<<`) are part of YAML 1.1 and supported by Docker Compose, GitLab CI, and most popular parsers, though they are not part of the strict YAML 1.2 core schema. In Kubernetes manifests, prefer **Kustomize** or **Helm** templates over YAML anchors.

---

## 3. Production Pitfalls (YAML 1.1 vs. 1.2)

### The Norway Problem (Unquoted Booleans)
In YAML 1.1 parsers, unquoted `NO`, `no`, `yes`, `on`, `off`, `y`, and `n` evaluate to booleans:

```yaml
# Pitfall in YAML 1.1: NO becomes false!
countries:
  - PK
  - DE
  - NO      # Parsed as boolean false in YAML 1.1

# Safe: quote ambiguous strings
countries:
  - "PK"
  - "DE"
  - "NO"
```

### Version Numbers Parsed as Floats
Unquoted `3.10` parses as float `3.1`, silently stripping the trailing zero (breaking Python `3.10` CI matrices):

```yaml
# Wrong: parsed as float 3.1
python_version: 3.10

# Correct: preserved as string "3.10"
python_version: "3.10"
```

### Leading Zeros (Octal Numbers)
In YAML 1.1, integers starting with `0` (such as file permissions `0644` or postal codes) can be interpreted as octal numbers. Always quote strings with leading zeros:

```yaml
file_mode: "0644"
postal_code: "04400"
```

### Explicit Type Tags
When you need to force a parser to treat a value as a specific type, use explicit tags (`!!str`, `!!int`, `!!float`):

```yaml
build_id: !!str 00123
```

---

## 4. Local Validation and Inspection (`yamllint` and `yq`)

> [!CAUTION]
> Never paste company Kubernetes manifests, CI configs, or files containing internal hostnames/secrets into public online validators like `yamllint.com`. Always validate locally.

```bash
# Lint syntax, indentation, duplicate keys, and line length
yamllint .

# Inspect or convert YAML to JSON to verify exact parsed structure
yq -o=json deployment.yaml

# Validate Kubernetes schema without applying to the cluster
kubectl apply --dry-run=client -f deployment.yaml
```
