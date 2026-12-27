# Lists (Sequences) in YAML

A YAML list (officially called a **sequence**) is an ordered collection of items. Each item in a block-style list starts with a hyphen followed by a space (`- `).

---

## 1. Single-Level Lists

```yaml
fruits:
  - apple
  - banana
  - orange

versions:
  - 1.0
  - 2.1
  - 3.4
```

Both indented (`  - item`) and zero-indented (`- item`) sequences under a parent key are valid YAML, though **2-space indentation** is the standard convention in Kubernetes and Helm.

---

## 2. Lists of Mappings (Most Common DevOps Pattern)

Each list item can be a full mapping (dictionary) with multiple key-value pairs and its own nested lists:

```yaml
servers:
  - name: nginx
    version: "1.27"
    ports:
      - 80
      - 443
  - name: haproxy
    version: "3.0"
    ports:
      - 8080
```

How to read this structure from the outside in:
1. `servers` is a key whose value is a **list** (items begin with `-`).
2. Each list item is a **mapping** with keys `name`, `version`, and `ports`.
3. Inside each mapping, `ports` holds a nested **list** of integers.

---

## 3. Deeply Nested Lists and Mappings

```yaml
webapp:
  name: Payment Portal
  environments:
    - name: staging
      servers:
        - name: staging-web-1
          port: 3000
        - name: staging-web-2
          port: 3001
    - name: production
      servers:
        - name: prod-web-1
          port: 80
        - name: prod-web-2
          port: 443
```

| Level | Key / Item | Type |
|---|---|---|
| 1 | `webapp` | Mapping (`name`, `environments`) |
| 2 | `environments` | List of environment mappings |
| 3 | `servers` | List of server mappings inside each environment |
| 4 | `name`, `port` | String and integer scalars |

---

## 4. Flow (Inline) Lists

Short lists can be written inline using JSON-style square brackets (`[]`):

```yaml
colors: [red, blue, green]
empty_list: []
```

Use inline syntax for short values or empty defaults (`[]`), and block syntax for multi-item production manifests so Git diffs remain clean line by line.

---

## 5. Real-World DevOps Examples

### Kubernetes Pod Containers

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-cache
spec:
  containers:
    - name: nginx
      image: nginx:1.27-alpine
    - name: redis
      image: redis:7.4-alpine
```

### Ansible Playbook Tasks

```yaml
- name: Configure web servers
  hosts: web
  become: true
  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present
    - name: Ensure Nginx is running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```
