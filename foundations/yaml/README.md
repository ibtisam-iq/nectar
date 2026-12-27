# YAML: Overview and Scalars

YAML (YAML Ain't Markup Language) is a human-readable data serialization format used across Kubernetes manifests, GitHub Actions workflows, Docker Compose files, Helm values, Ansible playbooks, and Crossplane definitions. Every YAML document is built from three primitives: **scalars** (single values), **lists** (ordered sequences), and **mappings** (key-value dictionaries).

![YAML in DevOps Tools](YAML%20in%20DevOps%20Tools.png)

---

## 1. Scalars (Single Values)

### Strings and When Quotes Are Actually Needed

Plain (unquoted) strings in YAML **can contain spaces** without quotes. Quotes are only required when a string could be misparsed as YAML syntax or another data type:

- Contains `: ` (colon followed by space) or ` #` (space followed by hash).
- Starts with YAML indicator characters (`-`, `?`, `:`, `,`, `[`, `]`, `{`, `}`, `#`, `&`, `*`, `!`, `|`, `>`, `'`, `"`, `%`, `@`).
- Matches a boolean, null, or numeric literal that you want treated as text (`"true"`, `"null"`, `"1.0"`, `"0644"`, `"NO"`, `"yes"`, `"on"`).

```yaml
app_name: Payment Gateway Service          # Spaces are valid without quotes
quoted_colon: "Warning: disk space low"    # Quotes required due to ": "
quoted_hash: 'Keep # literal inside text'  # Single quotes prevent comment parsing
string_port: "8080"                        # Forced to string instead of integer
```

> [!NOTE]
> **Single quotes vs. double quotes:** Double quotes (`"..."`) interpret escape sequences such as `\n` and `\t`. Single quotes (`'...'`) treat almost every character literally (to include a literal apostrophe inside single quotes, double it: `'it''s'`).

### Numbers (Integers and Floats)

Write numeric fields without quotes so parsers treat them as integers or floats rather than strings.

```yaml
replicas: 3
cpu_limit: 2.5
offset: -15
avogadro: 6.02e23
```

> [!TIP]
> In Kubernetes manifests, fields such as `replicas` and `containerPort` expect unquoted integers. Quoting `replicas: "3"` causes schema validation failures.

### Booleans

Standard cloud-native convention is lowercase `true` and `false`:

```yaml
enabled: true
debug: false
```

> [!WARNING]
> In YAML 1.1 parsers (still used by some older tools), unquoted `yes`, `no`, `on`, `off`, and `NO` are parsed as booleans. Always quote country codes, feature names, or version strings that might trigger implicit type conversion. See [Advanced and Production Pitfalls](advanced-and-pitfalls.md).

### Null Values

Represent an explicit empty or unset value with `null`, `~`, or an empty value after the colon:

```yaml
optional_note: null
fallback_path: ~
unset_field:
```

---

## 2. Comments

Comments start with `#` (preceded by whitespace if inline) and run to the end of the line:

```yaml
# Full-line comment
environment: production  # Inline comment
```

---

## 3. Choosing Lists vs. Mappings

- **Use a [List](lists.md)** when order matters or you have multiple items of the same kind without individual field names (for example, container args, pipeline steps, or allowed ports).
- **Use a [Mapping (Dictionary)](mappings.md)** when each value needs a named key and lookup by name matters more than order (for example, `metadata`, `env`, or service settings).
- **Combine them in [Nested Structures](nested-structures.md)** when you have a list of structured objects (such as Kubernetes `spec.containers`).

---

## 4. Course Map

| Topic | Covers |
|---|---|
| [Lists (Sequences)](lists.md) | Single-level, nested, inline, and list-of-mappings patterns |
| [Mappings (Dictionaries)](mappings.md) | Key-value pairs, nested maps, inline maps, and Kubernetes/Ansible examples |
| [Nested Structures](nested-structures.md) | Mental model and common mistakes when combining lists and mappings |
| [Multi-Line Strings](multiline-strings.md) | Literal (`|`), folded (`>`), and chomping indicators (`|-`, `|+`, `>-`, `>+`) |
| [Key Flexibility Walkthrough](key-flexibility-walkthrough.md) | One key (`fruit`) modeled as direct scalar, top-level mapping, and nested list |
| [Advanced and Production Pitfalls](advanced-and-pitfalls.md) | Multi-document streams (`---`), anchors/aliases (`&`, `*`, `<<`), YAML 1.1 vs. 1.2, `yamllint`, and `yq` |

## References

- [YAML 1.2.2 Official Specification](https://yaml.org/spec/1.2.2/)
