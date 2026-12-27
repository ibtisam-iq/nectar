# Reading Any CLI Command

Whether you are using Linux (`ls`, `grep`), Git (`git commit`), Docker (`docker run`), or Kubernetes (`kubectl get`), almost every Command-Line Interface (CLI) tool follows one consistent grammar:

```text
<PROGRAM> [SUBCOMMAND] [ARGUMENTS] [FLAGS] [OPTIONS]
```

Understanding these four parts lets you read unfamiliar commands accurately without memorizing them blindly.

---

## 1. Command and Subcommand

The **program** is the tool you invoke; the **subcommand** specifies the action to perform.

```bash
git commit
kubectl create deployment
docker run
```

---

## 2. Arguments (Positional Targets)

**Arguments** are the required targets that the command acts on (a folder name, filename, container image, or Kubernetes resource name). They are positional, meaning their order matters.

```bash
mkdir reports                         # "reports" is the argument
kubectl create deployment web-app     # "web-app" is the argument
```

> [!NOTE]
> Omitting a required argument returns a usage error because the tool does not know *what* to act on.

---

## 3. Flags (Boolean Switches, No Value)

**Flags** turn a behavior on or off without taking a separate value. They use a single hyphen (`-d`) for short form or a double hyphen (`--all-namespaces`) for long form.

```bash
ls -la                                # -l (long format) and -a (show hidden files)
docker run -d nginx                   # -d runs the container in detached (background) mode
kubectl get pods --all-namespaces     # lists pods across every namespace
```

---

## 4. Options (Key-Value Parameters)

**Options** look like flags (`-m`, `--image`), but they **require a value** immediately after a space or `=` sign.

```bash
git commit -m "fix: tighten nginx timeout"
kubectl create deployment web-app --image=nginx:1.27-alpine --dry-run=client -o yaml
docker run -d --name api-server -p 8080:80 nginx:1.27-alpine
```

| Part | Role | Example |
|---|---|---|
| **Program / Subcommand** | Tool and action | `kubectl create deployment` |
| **Argument** | Positional target | `web-app` |
| **Flag** | Boolean switch (no value) | `-d`, `--all-namespaces` |
| **Option** | Named parameter with a value | `--image=nginx:1.27-alpine`, `-m "..."`, `--dry-run=client` |

> [!TIP]
> Whenever you encounter an unfamiliar tool, append `--help` (for example, `kubectl create deployment --help`) or run `man <command>` to inspect its exact subcommands, flags, and options directly in the terminal.

## Where to Go Next

- For hands-on Linux shell mechanics (streams, pipes, exit codes, quoting, and environment variables), continue into [Linux Shell and CLI](../linux/01-shell-and-cli/README.md).
- To learn how real application repositories are structured before you write Dockerfiles or CI pipelines, continue into [Codebase Structures](../codebase-structures/README.md).
