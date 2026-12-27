# Key Flexibility Walkthrough: One Key in Three Shapes

The same YAML key can hold a scalar, a mapping, a list, or a deeply nested structure depending on how much detail you need to model. This walkthrough uses one key (`fruit`) across three progressive shapes.

---

## Case 1: `fruit` Mapped Directly to a Value

### Scalar (String or Number)
```yaml
fruit: apple
```
```yaml
fruit: 10
```

### List (Multiple Values Without Attributes)
```yaml
fruit:
  - apple
  - orange
  - banana
```

### Mapping (Key-Value Pairs)
```yaml
fruit:
  apple: 10
  orange: 15
  banana: 20
```

---

## Case 2: `fruit` as a Top-Level Mapping with Nested Fields

Group multiple attributes of a single entity under `fruit`:

```yaml
fruit:
  name: apple
  price: 0.5
  colors:
    - red
    - green
    - yellow
  details:
    origin: "IHS, UAF"
    weight_grams: 182
    organic: true
```

Here, `fruit` is a mapping containing scalar fields (`name`, `price`), a nested list (`colors`), and a nested mapping (`details`).

---

## Case 3: `fruit` as a List of Structured Objects

When modeling multiple distinct entities that each carry their own attributes and lists, make `fruit` a list of mappings:

```yaml
fruit:
  - type: apple
    weight_grams: 182
    colors:
      - red
      - green
  - type: orange
    weight_grams: 200
    colors:
      - orange
```

Reading from outside in:
1. `fruit` is a **list** (each item starts with `-`).
2. Each list item is a **mapping** (`type`, `weight_grams`, `colors`).
3. `colors` inside each mapping is a nested **list** of strings.

---

## Summary

- **Direct value:** Best when one key maps to one value or a simple flat list.
- **Top-level mapping:** Best when describing attributes of one object (like a single Kubernetes `metadata` block).
- **List of mappings:** Best when describing multiple objects with shared schema (like `spec.containers` or `spec.rules` in Kubernetes).
