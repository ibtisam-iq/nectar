# Frameworks, Libraries, and APIs

Beginners often mix up programming languages, runtimes, libraries, frameworks, and APIs. Keeping these five layers distinct makes reading any codebase or architecture diagram straightforward.

---

## 1. Language vs. Runtime vs. Library vs. Framework

| Concept | What It Is | Example |
|---|---|---|
| **Language** | Syntax and rules for writing instructions | JavaScript, Python, Java |
| **Runtime** | Engine that executes the language on a machine | Node.js, CPython, JVM |
| **Library** | Reusable code **you call** for a specific job | React (UI components), `boto3` (AWS SDK), `requests` (HTTP) |
| **Framework** | A structured skeleton that **calls your code** and enforces conventions for routing, auth, and config | Spring Boot (Java), Django / FastAPI / Flask (Python), Express / Next.js (Node.js) |
| **API Design Style** | A protocol/pattern for how software talks over a network (language-agnostic) | REST, gRPC, GraphQL |

> [!NOTE]
> **Quick test:** JavaScript is the **language**, Node.js is the **runtime**, Express is a **backend framework**, and REST is the **API design pattern** you implement using Express.

---

## 2. Main Framework Categories You Will Encounter

| Category | Purpose | Common Examples |
|---|---|---|
| **Frontend (UI)** | Build interactive browser interfaces (often compiled to static HTML/JS/CSS served by Nginx or CloudFront) | React, Vue, Angular, Svelte |
| **Backend / Web API** | Handle HTTP requests, auth, business logic, and database queries | Spring Boot (Java), FastAPI / Flask / Django (Python), Express / NestJS (Node.js), Gin (Go) |
| **Full-Stack** | Combine server-rendered UI and backend logic in one framework | Next.js (Node.js), Django (Python), Ruby on Rails, Laravel (PHP) |
| **Testing** | Run automated unit and integration tests inside CI pipelines | JUnit (Java), `pytest` (Python), Jest / Vitest (JS/TS) |
| **AI / ML** | Model training and inference workloads (run on GPU infrastructure) | PyTorch, TensorFlow, vLLM |

---

## 3. What Is a REST API?

An **API (Application Programming Interface)** is a defined contract that lets one program talk to another. A **REST API** is the most common style for web services: it runs over HTTP/HTTPS, exchanges structured payloads (usually **JSON**), and is **stateless** (every request carries its own authentication and context).

### Core HTTP Methods

| Method | Meaning | Example |
|---|---|---|
| `GET` | Read data (no side effects) | `GET /api/orders/42` |
| `POST` | Create a new resource | `POST /api/orders` |
| `PUT` / `PATCH` | Replace (`PUT`) or partially update (`PATCH`) a resource | `PATCH /api/orders/42` |
| `DELETE` | Delete a resource | `DELETE /api/orders/42` |

### HTTP Status Code Families (Essential for Debugging)

| Range | Meaning | Common Codes |
|---|---|---|
| `2xx` | Success | `200 OK`, `201 Created`, `204 No Content` |
| `3xx` | Redirect | `301 Moved Permanently` (HTTP -> HTTPS), `302 Found` |
| `4xx` | Client error (caller sent bad input or lacks auth) | `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `429 Too Many Requests` |
| `5xx` | Server / infrastructure error (backend crashed or proxy timed out) | `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout` |

> [!TIP]
> When debugging an outage behind Nginx or an AWS ALB, `502 Bad Gateway` means the proxy reached nothing listening on the upstream port (backend crashed or wrong port), while `504 Gateway Timeout` means the backend accepted the connection but failed to respond before the proxy timeout.

## Next Step

Continue to [Data Formats (JSON, YAML, XML, ENV)](data-formats.md).
