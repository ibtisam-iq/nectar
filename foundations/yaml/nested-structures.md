# Nested Structures: Combining Lists and Mappings

Most YAML errors in Kubernetes and CI/CD come from confusing where a hyphen (`-`) belongs when lists and mappings are nested together.

---

## 1. Core Rule

| Structure | Syntax Rule |
|---|---|
| **List item** | Always starts with `- ` |
| **Mapping key-value pair** | Never uses `- `; written as `key: value` |
| **List of mappings** | Put `- ` **once** at the first key of each object; align all remaining keys of that object directly under the first key (no extra hyphens) |

---

## 2. Correct vs. Incorrect List of Mappings

### Correct (Two User Objects)

```yaml
users:
  - name: admin
    role: superuser
  - name: viewer
    role: read-only
```

Parsed structure (JSON equivalent):

```json
{
  "users": [
    { "name": "admin", "role": "superuser" },
    { "name": "viewer", "role": "read-only" }
  ]
}
```

### Common Mistake (Hyphen on Every Line)

```yaml
# WRONG: creates two separate 1-key objects instead of one 2-key object
users:
  - name: admin
  - role: superuser
```

Parsed structure (JSON equivalent):

```json
{
  "users": [
    { "name": "admin" },
    { "role": "superuser" }
  ]
}
```

> [!WARNING]
> Putting a hyphen before every attribute splits one object into multiple broken single-field objects. In Kubernetes (for example, under `spec.containers` or `env`), this causes immediate schema validation errors.

---

## 3. Mental Model

Think of a shopping list where each bullet point is one item:
- The `-` marks **a new item** in the list.
- Every indented `key: value` line beneath it without `-` describes **attributes of that same item**.

```text
users (list)
├── item 1 (mapping)
│   ├── name: admin
│   └── role: superuser
└── item 2 (mapping)
    ├── name: viewer
    └── role: read-only
```

---

## 4. Validating Nested YAML Locally

Instead of pasting work or cluster manifests into public web validators, validate locally with `yamllint` or `yq`:

```bash
yamllint manifest.yaml
yq -o=json manifest.yaml
```

Converting YAML to JSON with `yq -o=json` immediately reveals whether your hyphens and indentation produced the exact object hierarchy you intended.
