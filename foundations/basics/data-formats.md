# Configuration and Data Formats (JSON, YAML, XML, TOML, ENV)

Applications, APIs, and cloud infrastructure tools constantly exchange structured settings and payloads. Instead of inventing a custom text format for every tool, software relies on a small set of standard data formats.

---

## 1. Format Comparison at a Glance

| Format | Primary Use in DevOps & Cloud | Supports Comments? |
|---|---|---|
| **JSON** | REST API request/response bodies, AWS IAM policies, Terraform state files, `package.json`, structured logs | No (standard JSON) |
| **YAML** | Kubernetes manifests, Helm values, GitHub Actions, Docker Compose, Ansible, Argo CD, Crossplane | Yes (`#`) |
| **`.env` / INI** | Environment variables for local dev and 12-factor apps, systemd unit files, `wg0.conf`, MySQL/PHP configs | Yes (`#` or `;`) |
| **XML** | Java Maven (`pom.xml`), `.NET` (`.csproj`), legacy SOAP APIs, Tomcat configs | Yes (`<!-- -->`) |
| **TOML** | Python packaging (`pyproject.toml`), Rust (`Cargo.toml`), Hugo, Traefik | Yes (`#`) |

---

## 2. The Same Configuration in Three Formats

All three snippets below represent the exact same application configuration:

### JSON
```json
{
  "service": "orders-api",
  "port": 8080,
  "debug": false,
  "allowed_origins": [
    "https://app.example.com",
    "https://admin.example.com"
  ]
}
```
- Strict punctuation: double quotes around all keys and strings, curly braces `{}` for objects, square brackets `[]` for arrays, and **no trailing commas**.

### YAML
```yaml
service: orders-api
port: 8080
debug: false
allowed_origins:
  - https://app.example.com
  - https://admin.example.com
```
- Indentation-based (2 spaces, never tabs); actually a superset of JSON (any valid JSON is valid YAML 1.2). See the full [YAML Course](../yaml/README.md).

### `.env` (Environment Variables)
```ini
SERVICE=orders-api
PORT=8080
DEBUG=false
ALLOWED_ORIGINS=https://app.example.com,https://admin.example.com
```
- Flat `KEY=VALUE` pairs injected into a process at runtime so the **same application artifact** can run in `dev`, `staging`, and `production` without code changes.

> [!CAUTION]
> Never commit `.env` files containing real database passwords or API keys to Git. Commit a `.env.example` template with placeholder values and add `.env` to `.gitignore`.

---

## 3. CLI Tools for Inspecting Formats

- **`jq`** queries and formats JSON from the command line (`curl -s https://api.example.com/health | jq .`).
- **`yq`** queries, edits, and converts YAML/JSON (`yq -o=json deployment.yaml`).

## Next Step

Continue to [Databases and DBMS](databases-concepts.md).
