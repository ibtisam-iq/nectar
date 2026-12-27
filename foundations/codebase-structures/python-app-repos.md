# Python Web and API Codebases (`venv`, `pip`, WSGI/ASGI)

Python is an interpreted language: it does not compile to a standalone binary like Go or a `.jar` like Java. Instead, running a Python repository reliably depends on **dependency isolation (`venv`)** and a **production WSGI/ASGI application server**.

---

## 1. Why Python Uses Virtual Environments (`venv`)

Linux operating systems rely on system Python packages for OS utilities. Installing application packages globally with `sudo pip install` creates version conflicts between projects and can break OS tools.

A **virtual environment (`venv`)** creates an isolated `.venv/` folder inside your project containing its own Python interpreter symlink and `site-packages/` directory:

```bash
python3 -m venv .venv
source .venv/bin/activate     # Activates the isolated environment
pip install -r requirements.txt
deactivate                    # Exits the environment
```

> [!NOTE]
> Always add `.venv/` and `__pycache__/` to `.gitignore` and `.dockerignore`. Inside a Docker container, the container filesystem itself provides isolation, though creating a virtualenv in a multi-stage builder is still a clean way to copy installed packages into a slim runtime image.

---

## 2. Standard Python Repository Anatomy

```text
python-api/
├── requirements.txt        # Pinned dependencies (or pyproject.toml + uv.lock / poetry.lock)
├── .env.example            # Template of required environment variables (never commit real .env)
├── app/
│   ├── __init__.py
│   ├── main.py             # Flask or FastAPI application entry point
│   └── routes/
├── tests/
│   └── test_health.py      # pytest unit & API tests
└── wsgi.py                 # Production entry point (for Gunicorn)
```

---

## 3. Local Development vs. Production Servers

| Stage | Command | Purpose |
|---|---|---|
| Install dependencies | `pip install -r requirements.txt` (or `uv sync`) | Installs declared Python packages |
| Lint & security scan | `ruff check .` / `bandit -r app/` / `pip-audit` | Static checks and dependency CVE audit |
| Run tests | `pytest` | Executes unit and integration test suite |
| Run locally (dev only) | `flask run --debug` or `uvicorn app.main:app --reload` | Auto-reloads on code edits; **never use in production** |
| Run in production | `gunicorn -w 4 -b 0.0.0.0:8000 wsgi:app` (Flask/Django) or `uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4` (FastAPI) | Multi-worker production WSGI/ASGI server |

> [!WARNING]
> Flask's built-in `flask run` / `app.run()` server is single-threaded and unhardened. Always serve Python web apps in production behind **Gunicorn** (WSGI for Flask/Django) or **Uvicorn** (ASGI for FastAPI).

---

## 4. What Goes Into a Production Dockerfile

```dockerfile
FROM python:3.12-slim
WORKDIR /app

# Copy dependency manifest first so Docker caches pip install across code edits
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app ./app
COPY wsgi.py .

RUN useradd --create-home appuser
USER appuser

EXPOSE 8000
CMD ["gunicorn", "--workers", "4", "--bind", "0.0.0.0:8000", "wsgi:app"]
```
