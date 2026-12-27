# SDLC and How DevOps Fits In

The **Software Development Life Cycle (SDLC)** is the repeatable process that takes a software change from an idea on a developer's laptop to a running, monitored service serving real users.

---

## 1. Stages of the Modern SDLC

```mermaid
flowchart LR
    P["1. Plan"] --> C["2. Code\n(Git)"]
    C --> B["3. Build & Test\n(CI)"]
    B --> S["4. Security Scan\n(Trivy / Sonar)"]
    S --> PKG["5. Package\n(Docker / Registry)"]
    PKG --> D["6. Deploy\n(GitOps / K8s)"]
    D --> M["7. Monitor & Operate\n(Prometheus / Logs)"]
    M -. "Feedback & Incidents" .-> P
```

| Stage | What Happens | Typical Tools |
|---|---|---|
| **1. Plan** | Define features, bug fixes, and architecture trade-offs | Jira, Linear, GitHub Issues |
| **2. Code** | Write application and infrastructure code on feature branches; review via Pull Requests | Git, GitHub, GitLab |
| **3. Build & Test (CI)** | Compile code, install dependencies, run unit and integration tests automatically on every commit | GitHub Actions, GitLab CI, Jenkins, Maven, `pytest`, Jest |
| **4. Security & Quality** | Static code analysis (SAST), dependency CVE scanning, secret scanning, and quality gates | SonarQube, Trivy, Hadolint |
| **5. Package** | Build an immutable artifact (`.jar`, container image tagged with Git SHA) and push to a registry | Docker, Nexus, GHCR, AWS ECR |
| **6. Deploy (CD / GitOps)** | Roll out the exact tested artifact across environments with health checks and rollback safety | Argo CD, Helm, Kustomize, Kubernetes, Terraform |
| **7. Monitor & Operate** | Track metrics, logs, alerts, SLOs, and respond to production incidents | Prometheus, Grafana, OpenTelemetry, Elastic/Loki |

---

## 2. Environments (`dev` -> `staging` -> `production`)

Teams do not push untested code straight to live users. Changes promote through isolated environments:

- **Development (`dev`):** Fast feedback for engineers; frequent deployments, synthetic test data.
- **Staging / QA (`staging`):** Production-like mirror used for integration testing, database migration rehearsals, and release sign-off.
- **Production (`prod`):** Live customer traffic; strict change control, automated rollbacks, monitoring, and on-call ownership.

---

## 3. Why DevOps Exists

Historically, developers wrote code and threw it "over the wall" to a separate operations team to deploy manually. That caused slow releases, configuration drift ("it worked on my machine"), and finger-pointing during outages.

**DevOps** bridges development and operations through three practices:
1. **Automation (CI/CD):** Every commit is built, tested, and scanned identically by a pipeline, not by hand.
2. **Infrastructure as Code (IaC):** Servers, networks, and clusters are declared in versioned code (Terraform, Kubernetes YAML), making environments reproducible.
3. **Observability and Feedback:** Metrics, logs, and alerts surface failures quickly so teams fix root causes rather than guessing.

> [!NOTE]
> **From DevOps to Platform Engineering:** As organizations grow, platform teams package these CI/CD, IaC, security, and Kubernetes practices into reusable self-service "golden paths" so product developers can ship safely without filing manual infrastructure tickets.

## Next Step

Continue to [Reading CLI Commands](cli-fundamentals.md).
