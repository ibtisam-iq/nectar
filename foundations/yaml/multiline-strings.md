# Multi-Line Strings in YAML

YAML provides two block scalar styles for multi-line text: **literal (`|`)** and **folded (`>`)**, plus **chomping indicators** (`-` and `+`) that control trailing newlines.

---

## 1. Literal Block Style (`|`)

Preserves every line break exactly as written. Use `|` for shell scripts, embedded config files, and Kubernetes ConfigMaps.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  app.env: |
    DB_HOST=postgres.default.svc.cluster.local
    DB_PORT=5432
    LOG_LEVEL=info
```

Resulting string:

```text
DB_HOST=postgres.default.svc.cluster.local
DB_PORT=5432
LOG_LEVEL=info
```

---

## 2. Folded Block Style (`>`)

Replaces single line breaks with spaces so long paragraphs wrap cleanly in source files while parsing as a single line. Blank lines are preserved as actual newlines.

```yaml
summary: >
  This description wraps across
  multiple lines in the YAML file
  for readability.

  A blank line starts a new paragraph.
```

Resulting string:

```text
This description wraps across multiple lines in the YAML file for readability.
A blank line starts a new paragraph.
```

---

## 3. Chomping Indicators (`|-`, `|+`, `>-`, `>+`)

By default, both `|` and `>` keep **one** trailing newline at the end of the string ("clip" mode). You can override that behavior with `-` (strip) or `+` (keep all):

| Indicator | Mode | Trailing Newlines Kept | Common Use Case |
|---|---|---|---|
| `|` or `>` | Clip (default) | Exactly 1 trailing newline | Standard config files and shell scripts |
| `|-` or `>-` | Strip | **0** trailing newlines | Secret values, tokens, single-line URLs, certificates where a trailing `\n` breaks parsing |
| `|+` or `>+` | Keep | **All** trailing blank lines preserved | Rare; exact whitespace-sensitive templates |

```yaml
# Strip trailing newline (safe for tokens or single-line commands)
api_endpoint: >-
  https://api.example.com/v1/health

# Keep single trailing newline (standard for shell scripts)
deploy_script: |
  set -euo pipefail
  kubectl rollout status deployment/web -n production
```

> [!TIP]
> When storing base64 values or secrets in templates, use `|-` so no accidental trailing newline gets encoded into the secret.

---

## 4. Special Characters Inside Block Scalars

Characters like `:`, `#`, and quotes are treated as literal text inside `|` and `>` blocks, which makes them ideal for embedding shell scripts with `#` comments in GitHub Actions or Ansible:

```yaml
- name: Verify cluster health
  run: |
    # This '#' is a bash comment inside the string, not a YAML comment
    kubectl get nodes -o wide
    kubectl get pods -A --field-selector=status.phase!=Running
```
