# Mappings (Dictionaries) in YAML

A YAML mapping (commonly called a **dictionary** or **map**) stores unordered key-value pairs. Every key is separated from its value by a colon and at least one space (`key: value`).

---

## 1. Basic and Nested Mappings

```yaml
server:
  name: nginx
  config:
    port: 80
    tls: true
    root: /var/www/html
```

- `server` maps to a nested dictionary containing `name` and `config`.
- `config` maps to three scalar fields: `port` (integer), `tls` (boolean), and `root` (string).

---

## 2. Flow (Inline) Mappings

Compact mappings use JSON-style curly braces (`{}`):

```yaml
server: { name: nginx, port: 80, tls: true }
empty_map: {}
```

Block style is preferred for almost all production manifests because it produces cleaner Git diffs and is easier to review. Use `{}` primarily for explicit empty defaults (such as `resources: {}` in Helm `values.yaml`).

---

## 3. Combining Mappings and Lists

```yaml
database:
  engine: postgresql
  version: "16"
  connection:
    host: 127.0.0.1
    port: 5432
    ssl_mode: require
  roles:
    - name: app_rw
      privilege: read-write
    - name: app_ro
      privilege: read-only
```

> [!TIP]
> Quote version strings like `"16"` or `"3.10"` when downstream tools expect a string. Unquoted `3.10` is parsed as the float `3.1`, silently dropping the trailing zero.

---

## 4. Real-World DevOps Example: Kubernetes Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: orders-api
  labels:
    app.kubernetes.io/name: orders-api
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: orders-api
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 8080
```

Here, `metadata`, `labels`, `spec`, and `selector` are mappings, while `ports` is a list of port mappings.

---

## 5. Best Practices

- **Consistent key casing:** Match the schema of the target tool (Kubernetes uses `camelCase`, Ansible and Terraform variables typically use `snake_case`).
- **Avoid duplicate keys:** YAML parsers overwrite earlier keys silently when the same key appears twice in one mapping. Always run `yamllint` to catch duplicate keys before deploying.
- **Avoid tabs:** Use 2 spaces per indentation level everywhere.
