# Toolkit: Containers, Web Servers, Observability, Data Formats & APIs

*A friendly, textbook-ish (maybe) guide. Seven tools, one coherent...*

## Table of Contents

0. [How they fit together](#0-the-big-picture-how-these-tools-fit-together)
1. [YAML & JSON](#1-yaml--json)
2. [FastAPI](#2-fastapi)
3. [Docker](#3-docker)
4. [Podman](#4-podman)
5. [Nginx](#5-nginx)
6. [Prometheus](#6-prometheus)
7. [Grafana](#7-grafana)
8. [The Capstone Project: Tying It All Together](#8-the-capstone-project-tying-it-all-together)
9. [Suggested Learning Roadmap](#9-suggested-learning-roadmap)
10. [Cheat Sheets](#10-cheat-sheets)

---

## 0. How These Tools Fit Together

Before diving into each tool, here's the mental model. These seven tools are not random. They form the skeleton of a **modern backend stack**:

```
                         ┌────────────────────────────┐
   Browser / Client ───► │   Nginx (reverse proxy)    │  ← the front door
                         └─────────────┬──────────────┘
                                       │
                         ┌─────────────▼──────────────┐
                         │  FastAPI app (Python)      │  ← your application logic
                         │  speaks JSON               │
                         └─────────────┬──────────────┘
                                       │ exposes /metrics
                         ┌─────────────▼──────────────┐
                         │  Prometheus (scrapes)      │  ← collects numbers
                         └─────────────┬──────────────┘
                                       │
                         ┌─────────────▼──────────────┐
                         │  Grafana (dashboards)      │  ← shows nice graphs
                         └────────────────────────────┘

   Everything above runs inside containers (Docker or Podman),
   and is described/configured with YAML files.
```

| Layer | Tool | One-line role |
|---|---|---|
| Data format | **JSON** | How services talk to each other |
| Config format | **YAML** | How you *describe* your infrastructure |
| Application | **FastAPI** | Your Python web API |
| Packaging | **Docker / Podman** | Ship your app + dependencies as a portable box |
| Traffic | **Nginx** | Route, secure, and balance incoming requests |
| Metrics | **Prometheus** | Collect and store time-series numbers |
| Visualization | **Grafana** | Turn those numbers into dashboards and alerts |

**Learning tip:** You'll learn fastest if you treat them as *one project* rather than seven separate topics. The final section has a capstone that does exactly that.

---

## 1. YAML & JSON

### 1.1 What They Are

Both are **text-based formats for representing structured data** (think: dictionaries, lists, strings, numbers, booleans, null).

- **JSON** (JavaScript Object Notation): strict, compact, machine-friendly. The lingua franca of web APIs.
- **YAML** (YAML Ain't Markup Language): human-friendly superset-ish of JSON, uses indentation, allows comments. The lingua franca of *configuration*.

Same data, both ways:

**JSON**
```json
{
  "name": "my-service",
  "port": 8000,
  "debug": false,
  "tags": ["api", "python"],
  "database": {
    "host": "localhost",
    "port": 5432
  }
}
```

**YAML**
```yaml
# This is a comment (JSON can't do this!)
name: my-service
port: 8000
debug: false
tags:
  - api
  - python
database:
  host: localhost
  port: 5432
```

### 1.2 Why Use Them

| | JSON | YAML |
|---|---|---|
| **Best for** | API request/response bodies, data exchange, storage | Config files (Docker Compose, Prometheus, Kubernetes, CI/CD) |
| **Comments** | ❌ No | ✅ Yes |
| **Readability** | Okay | Great (but whitespace-sensitive) |
| **Strictness** | Very strict, easy to parse | Flexible, easier to make subtle mistakes |
| **Parsing speed** | Fast | Slower |
| **Python support** | Built in (`json`) | Library (`pyyaml`) |

**Rule of thumb:** *Machines talk in JSON, humans configure in YAML.*

### 1.3 Main Use Cases

- **JSON:** REST API payloads, config for JS tooling (`package.json`), logging (structured logs), NoSQL documents, saving app state.
- **YAML:** `docker-compose.yml`, `prometheus.yml`, GitHub Actions workflows, Kubernetes manifests, Ansible playbooks, OpenAPI specs.

### 1.4 Python Essentials

#### JSON (standard library, no install needed)

```python
import json

# Python dict -> JSON string  ("serialize" / "dump")
data = {"name": "Ada", "langs": ["python", "c"], "active": True, "score": None}
text = json.dumps(data, indent=2)
print(text)

# JSON string -> Python dict  ("deserialize" / "load")
parsed = json.loads(text)
print(parsed["name"])

# Read/write files: note the 's' difference
with open("data.json", "w") as f:
    json.dump(data, f, indent=2)      # dump  = to file

with open("data.json") as f:
    loaded = json.load(f)              # load  = from file
```

>**Memory trick:** the **`s`** in `dumps`/`loads` stands for **string**. No `s` = file.

**Type mapping** (things that trip people up):

| Python | JSON |
|---|---|
| `dict` | object |
| `list`, `tuple` | array |
| `str` | string |
| `int`, `float` | number |
| `True` / `False` | `true` / `false` |
| `None` | `null` |

Things JSON **can't** natively serialize: `datetime`, `set`, `Decimal`, custom classes. Use a custom encoder or `default=str`:

```python
from datetime import datetime
json.dumps({"now": datetime.now()}, default=str)
```

#### YAML

```bash
pip install pyyaml
```

```python
import yaml

# ALWAYS use safe_load, never plain yaml.load() on untrusted input!
with open("config.yml") as f:
    config = yaml.safe_load(f)

print(config["database"]["host"])

# Write YAML
with open("out.yml", "w") as f:
    yaml.safe_dump(config, f, sort_keys=False)
```

#### YAML gotchas (learn these early, save hours later)

1. **Indentation is syntax.** Use **spaces, never tabs**. Two spaces is the convention.
2. **The "Norway problem":** in YAML 1.1, unquoted `no`, `NO`, `off`, `yes` become booleans. A country code list `[SE, NO, DK]` silently turns `NO` into `False`. **Quote strings that could be misread:** `"NO"`.
3. **Numbers that look like other things:** `version: 3.10` parses as the float `3.1`. Quote it: `version: "3.10"`.
4. **Multiline strings:**
   ```yaml
   description: |      # keeps newlines
     line one
     line two
   summary: >          # folds newlines into spaces
     this becomes
     one long line
   ```
5. **Anchors & aliases** (DRY your config):
   ```yaml
   defaults: &defaults
     restart: always
     logging: json-file

   service_a:
     <<: *defaults
     image: a:latest
   ```

### 1.5 How to Learn

1. Write the same small data structure in both formats by hand. Do it a few times.
2. Use an online validator/linter (yamllint, jsonlint) or the `yamllint` CLI.
3. Get comfortable with `jq` on the command line: it's like `grep`/`sed` for JSON.
   ```bash
   curl -s https://api.github.com/repos/python/cpython | jq '.stargazers_count'
   ```
4. Read real config files (Docker Compose examples, GitHub Actions workflows) and predict what they do before Googling.

### 1.6 Project Ladder

| Level | Project | What you'll learn |
|---|---|---|
| **Beginner** | **JSON <-> YAML converter CLI.** Read a file, detect the format from the extension, write the other one. | `json`, `pyyaml`, `argparse`, file I/O |
| **Beginner** | **Personal contacts book** saved as `contacts.json` (add / list / search / delete). | Persistence, dict/list manipulation |
| **Intermediate** | **Config loader with validation.** Load `config.yml`, merge with environment variable overrides, validate with **Pydantic**, and fail with clear error messages. | Pydantic models, env vars, layered config (a *real-world* pattern) |
| **Intermediate** | **Log analyzer.** Emit structured JSON logs (one JSON object per line, "JSON Lines"), then write a script that summarizes errors per hour. | Structured logging, `logging` module, aggregation |
| **Advanced** | **Schema-driven config linter.** Define a **JSON Schema**, validate both YAML and JSON configs against it using `jsonschema`, and print line-numbered errors. | JSON Schema, `ruamel.yaml` (preserves line numbers), custom tooling |
| **Advanced** | **Config templating tool** (mini-Helm): render YAML from templates using **Jinja2** plus a `values.yml`. | Templating, how Kubernetes/Ansible tooling actually works |

---

## 2. FastAPI

### 2.1 What It Is

**FastAPI** is a modern, high-performance Python web framework for building **APIs**. It's built on:
- **Starlette** (the async web toolkit)
- **Pydantic** (data validation using Python type hints)

Its superpower: you write normal Python with **type hints**, and FastAPI gives you validation, serialization, and **automatic interactive documentation** for free.

### 2.2 Why Use It

- **Fast**: on par with Node.js/Go for many workloads thanks to async (ASGI).
- **Less code, fewer bugs**: type hints drive validation, so bad input gets rejected automatically with helpful errors.
- **Auto docs**: visit `/docs` (Swagger UI) and `/redoc` with zero effort.
- **Dependency injection** built in, which makes auth, DB sessions, and testing clean.
- **Async native**, but plain `def` functions work too.
- **Very testable** via `TestClient`.

**FastAPI vs. Flask vs. Django (quick take):**

| | FastAPI | Flask | Django |
|---|---|---|---|
| Best for | APIs, microservices | Small apps, flexibility | Full-stack sites, admin, ORM |
| Validation | Built in (Pydantic) | Add-ons | Forms/serializers |
| Async | First-class | Limited | Improving |
| Auto docs | ✅ | ❌ | ❌ (DRF has some) |
| "Batteries" | Few | Few | Many |

### 2.3 Main Use Cases

- REST/JSON APIs for web or mobile frontends
- Microservices
- ML model serving (wrap a scikit-learn/PyTorch model in an endpoint)
- Webhook receivers
- Internal tools & dashboards' backends
- Anything that needs `/metrics` for Prometheus (spoiler: this guide's capstone)

### 2.4 Getting Started

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install "fastapi[standard]"  # includes uvicorn + extras
```

**`main.py`**
```python
from fastapi import FastAPI

app = FastAPI(title="Hello API", version="0.1.0")

@app.get("/")
def read_root():
    return {"message": "Hello, world!"}

@app.get("/items/{item_id}")
def read_item(item_id: int, q: str | None = None):
    return {"item_id": item_id, "q": q}
```

Run it:
```bash
fastapi dev main.py            # dev mode w/ auto-reload
# or the classic way:
uvicorn main:app --reload
```

Then open:
- http://127.0.0.1:8000/docs → interactive Swagger UI
- http://127.0.0.1:8000/redoc → alternative docs
- http://127.0.0.1:8000/openapi.json → the raw OpenAPI spec (JSON!)

### 2.5 Core Concepts, Step by Step

#### a) Path, query, and body parameters

```python
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI()

class Item(BaseModel):
    name: str = Field(min_length=1, max_length=50)
    price: float = Field(gt=0)
    in_stock: bool = True

@app.post("/items", status_code=201)
def create_item(item: Item):          # body parsed & validated automatically
    return {"created": item}

@app.get("/search")
def search(q: str, limit: int = 10):  # query params: /search?q=foo&limit=5
    return {"q": q, "limit": limit}
```

Send bad data (`price: -5`) and FastAPI returns a detailed `422` error, and you wrote **zero** validation code.

#### b) Response models (control what leaves your API)

```python
class UserIn(BaseModel):
    username: str
    password: str

class UserOut(BaseModel):
    username: str          # note: no password!

@app.post("/users", response_model=UserOut)
def create_user(user: UserIn):
    return user            # password is stripped from the response
```

#### c) Async vs. sync

```python
import httpx

@app.get("/async-example")
async def fetch_something():
    async with httpx.AsyncClient() as client:
        r = await client.get("https://api.github.com")
    return r.json()

@app.get("/sync-example")
def blocking_thing():
    # regular def -> FastAPI runs it in a threadpool, so it won't block the loop
    return {"ok": True}
```

> Rule: use `async def` when you `await` async libraries. Use plain `def` for blocking code (e.g., classic DB drivers). **Never** call blocking code inside `async def`; it freezes the whole server.

#### d) Dependency injection

```python
from fastapi import Depends, Header, HTTPException

def require_api_key(x_api_key: str = Header()):
    if x_api_key != "secret":
        raise HTTPException(status_code=401, detail="Bad API key")

@app.get("/private", dependencies=[Depends(require_api_key)])
def private():
    return {"secret": "data"}
```

Dependencies are reusable and composable: perfect for DB sessions, current-user lookup, pagination params.

#### e) Routers (organize a growing app)

```python
# routers/items.py
from fastapi import APIRouter
router = APIRouter(prefix="/items", tags=["items"])

@router.get("/")
def list_items(): ...

# main.py
from routers import items
app.include_router(items.router)
```

#### f) Background tasks, lifespan, middleware

```python
from contextlib import asynccontextmanager
from fastapi import BackgroundTasks

@asynccontextmanager
async def lifespan(app: FastAPI):
    print("startup: connect to DB, load ML model...")
    yield
    print("shutdown: cleanup")

app = FastAPI(lifespan=lifespan)

def send_email(to: str):
    ...

@app.post("/signup")
def signup(email: str, bg: BackgroundTasks):
    bg.add_task(send_email, email)   # runs after the response is sent
    return {"status": "ok"}
```

#### g) Testing

```python
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)

def test_root():
    r = client.get("/")
    assert r.status_code == 200
    assert r.json() == {"message": "Hello, world!"}
```
```bash
pip install pytest httpx
pytest
```

### 2.6 How to Learn (in order)

1. **Official tutorial** at fastapi.tiangolo.com. Genuinely one of the best docs in Python. Do the *Tutorial - User Guide* top to bottom.
2. Learn **Pydantic** a bit on its own (models, validators, `Field`, `model_validate`).
3. Understand **HTTP basics**: verbs, status codes, headers, JSON bodies. (Use `curl` and browser DevTools.)
4. Learn **async/await** conceptually (`asyncio` basics).
5. Add a database with **SQLModel** or **SQLAlchemy**.
6. Learn auth: API keys → OAuth2 password flow with JWT (FastAPI has a great built-in tutorial).
7. Learn **pytest** and dependency overrides for testing.

### 2.7 Project Ladder

| Level | Project | Skills practiced |
|---|---|---|
| **Beginner** | **Todo API** with in-memory storage (a Python list/dict): create, read, update, delete. | CRUD, path/body params, Pydantic, status codes |
| **Beginner** | **Unit converter / utility API** (`/convert?from=km&to=mi&value=10`, `/uuid`, `/hash`). | Query params, validation, simple logic |
| **Intermediate** | **Todo API v2:** persist to **SQLite** via SQLModel, add filtering + pagination, split into routers. | DB integration, dependency injection, project structure |
| **Intermediate** | **URL shortener** (`POST /shorten`, `GET /{code}` → redirect) with click counting. | Redirects, unique ID generation, DB writes on reads |
| **Intermediate** | **Auth'd notes app:** register, login (JWT), users only see *their own* notes. | Password hashing (`passlib`/`argon2`), OAuth2, security dependencies |
| **Advanced** | **ML model server:** load a trained scikit-learn model at startup (`lifespan`), expose `/predict`, batch endpoint, input validation, model version header. | Lifespan, performance, real-world serving |
| **Advanced** | **Real-time chat/notifications** with **WebSockets** + Redis pub/sub. | WebSockets, async, scaling concerns |
| **Advanced** | **Production-grade service:** PostgreSQL + Alembic migrations, background workers (Celery/ARQ), rate limiting, structured logging, full test suite w/ >80% coverage, `/health` and `/metrics` endpoints. | Everything, a portfolio-quality project |

---

## 3. Docker

### 3.1 What It Is

**Docker** packages an application **and everything it needs** (Python version, system libraries, dependencies, config) into a **container image**. Run that image anywhere Docker runs and you get the *same* behavior.

Key vocabulary:

| Term | Meaning | Analogy |
|---|---|---|
| **Image** | A read-only template (built in layers) | A class / a recipe |
| **Container** | A running instance of an image | An object / the cooked meal |
| **Dockerfile** | Text instructions to build an image | The recipe card |
| **Registry** | A place to store/share images (Docker Hub, GHCR) | GitHub, for images |
| **Volume** | Persistent storage outside the container's lifecycle | An external hard drive |
| **Network** | Virtual network so containers can talk to each other | A private LAN |
| **Compose** | Tool to define multi-container apps in YAML | A conductor for the orchestra |

**Containers vs. VMs:** a VM virtualizes *hardware* and runs a full OS (heavy, slow to boot, GBs). A container shares the host's kernel and isolates just the process (light, starts in milliseconds, MBs).

### 3.2 Why Use It

- **"Works on my machine" → "works everywhere."** Dev, CI, and prod are identical.
- **Dependency isolation.** Project A needs Python 3.9 + old libs, project B needs 3.12. No conflict.
- **Instant onboarding.** New teammate runs `docker compose up` and is productive in minutes.
- **Easy infrastructure.** Need PostgreSQL, Redis, Kafka to test something? One command, and it's gone when you're done. No polluting your machine.
- **Deployment standard.** Nearly every cloud/orchestrator (Kubernetes, ECS, Cloud Run, Fly.io) runs containers.
- **Reproducible builds and easy rollbacks** via image tags.

### 3.3 Main Use Cases

- Packaging and deploying web apps and APIs
- Local dev environments (databases, message queues, full stacks)
- CI/CD pipelines (build and test in clean containers)
- Running third-party software without installing it (Prometheus, Grafana, Nginx...)
- Microservices architectures
- Reproducible data science / ML environments

### 3.4 Install & First Commands

Install **Docker Desktop** (Windows/macOS) or **Docker Engine** (Linux) from docs.docker.com.

```bash
docker --version
docker run hello-world                 # sanity check

docker run -d -p 8080:80 --name web nginx   # run Nginx in background, map port
# visit http://localhost:8080
docker ps                              # list running containers
docker logs web                        # view output
docker exec -it web bash               # shell into the container
docker stop web && docker rm web       # stop and remove

docker images                          # list local images
docker rmi nginx                       # remove an image
docker system prune                    # clean up unused stuff (careful!)
```

`-p HOST:CONTAINER` maps ports. `-d` = detached (background). `-it` = interactive terminal.

### 3.5 Your First Dockerfile (for a FastAPI app)

Project layout:
```
myapi/
├── app/
│   └── main.py
├── requirements.txt
├── Dockerfile
└── .dockerignore
```

**`requirements.txt`**
```
fastapi==0.115.*
uvicorn[standard]==0.32.*
```

**`Dockerfile`**
```dockerfile
# 1. Start from an official slim Python image
FROM python:3.12-slim

# 2. Sensible Python defaults for containers
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

# 3. Set working directory inside the container
WORKDIR /code

# 4. Copy ONLY requirements first -> better layer caching!
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 5. Now copy the app code (changes often, so it goes last)
COPY app ./app

# 6. Document the port and set the start command
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**`.dockerignore`** (keeps junk out of your image)
```
.venv
__pycache__
*.pyc
.git
.env
```

Build and run:
```bash
docker build -t myapi:1.0 .
docker run -d -p 8000:8000 --name myapi myapi:1.0
```

> **Why `--host 0.0.0.0`?** Inside a container, `127.0.0.1` means "only inside this container." `0.0.0.0` makes the server reachable from outside.

> **Why copy `requirements.txt` first?** Docker caches each layer. If only your code changed, the slow `pip install` layer is reused. Build times drop from minutes to seconds.

### 3.6 Core Concepts, Step by Step

#### a) Volumes (persist data)

```bash
docker volume create pgdata
docker run -d --name db -e POSTGRES_PASSWORD=pw -v pgdata:/var/lib/postgresql/data postgres:16
```
Delete and recreate the container: your data survives. **Bind mounts** (`-v $(pwd):/code`) sync a host folder into the container, which is great for live-reload in development.

#### b) Networks

Containers on the same user-defined network can reach each other **by name**:
```bash
docker network create mynet
docker run -d --network mynet --name db postgres:16 ...
docker run -d --network mynet --name api myapi:1.0   # can connect to host "db"
```

#### c) Environment variables & secrets

```bash
docker run -e DATABASE_URL=postgresql://... myapi:1.0
docker run --env-file .env myapi:1.0
```
Never bake secrets into images. Inject them at runtime.

#### d) Multi-stage builds (smaller, safer images)

```dockerfile
# ---- builder stage ----
FROM python:3.12-slim AS builder
WORKDIR /build
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# ---- final stage ----
FROM python:3.12-slim
WORKDIR /code
COPY --from=builder /install /usr/local
COPY app ./app

# run as non-root (security best practice!)
RUN useradd -m appuser
USER appuser

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

#### e) Healthchecks

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')" || exit 1
```

### 3.7 Docker Compose: The Real Power Tool

Compose describes a **multi-container app in one YAML file**. This is where YAML and Docker meet.

**`docker-compose.yml`**
```yaml
services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgresql://app:secret@db:5432/appdb
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:16
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: appdb
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d appdb"]
      interval: 5s
      retries: 5

volumes:
  pgdata:
```

```bash
docker compose up -d            # start everything
docker compose logs -f api      # follow logs of one service
docker compose ps               # status
docker compose down             # stop & remove containers
docker compose down -v          # ...and delete volumes too (wipes data!)
docker compose up -d --build    # rebuild images then start
```

### 3.8 Best Practices Checklist

- ✅ Use **slim/alpine** base images and **pin versions** (`python:3.12-slim`, not `latest`)
- ✅ Order Dockerfile lines from *least* to *most* frequently changing
- ✅ Use `.dockerignore`
- ✅ Run as a **non-root** user
- ✅ **One process per container**
- ✅ Log to **stdout/stderr** (Docker collects it)
- ✅ Keep secrets out of images
- ✅ Scan images (`docker scout`, `trivy`)

### 3.9 How to Learn

1. Do Docker's official **"Get Started"** guide.
2. Containerize a tiny Python script, then a FastAPI app. Break things on purpose.
3. Learn to read `docker logs` and `docker exec`. **Debugging skill = the real skill.**
4. Move to Compose. Run a full stack.
5. Learn image optimization (multi-stage, caching).
6. Later: CI builds (GitHub Actions), registries, then Kubernetes concepts.

### 3.10 Project Ladder

| Level | Project | Skills practiced |
|---|---|---|
| **Beginner** | **Dockerize a "hello world" Python script** that prints the date. Build, run, then pass an argument or env var. | Dockerfile, build/run basics |
| **Beginner** | **Dockerize your Todo FastAPI app** from section 2. Access it from your browser through a mapped port. | Ports, `CMD`, `.dockerignore`, layer caching |
| **Intermediate** | **API + PostgreSQL + Adminer** in Compose. Data survives `docker compose down`. | Compose, volumes, networks, healthchecks |
| **Intermediate** | **API + Redis cache**: cache expensive endpoint results, show the speedup. | Service-to-service networking, env config |
| **Intermediate** | **Dev vs. prod configs:** `compose.yml` + `compose.override.yml`, with bind mounts and hot reload in dev, optimized image in prod. | Override files, multi-stage builds |
| **Advanced** | **Slim it down:** shrink your image from ~1 GB to <150 MB; run non-root, read-only filesystem, drop capabilities, scan with Trivy. | Security hardening, optimization |
| **Advanced** | **CI pipeline:** GitHub Actions builds your image on every push, runs tests inside it, pushes to GHCR. | CI/CD, registries, tagging strategy |
| **Advanced** | **Local mini-cloud:** API (2 replicas) + worker + Postgres + Redis + Nginx + monitoring stack, all in one Compose file. | Architecture, the capstone precursor |

---

## 4. Podman

### 4.1 What It Is

**Podman** ("POD MANager") is a **daemonless, rootless container engine** that is CLI-compatible with Docker. Made by Red Hat, it's the default container tool on Fedora/RHEL and widely used elsewhere.

Most of what you learned for Docker applies **directly**. In fact:

```bash
alias docker=podman     # this genuinely works for most commands!
```

### 4.2 Podman vs. Docker: The Real Differences

| | Docker | Podman |
|---|---|---|
| **Architecture** | Client → **daemon** (`dockerd`, runs as root) → containers | **No daemon.** Each container is a normal child process (fork/exec) |
| **Root privileges** | Daemon typically root (rootless mode exists) | **Rootless by default** |
| **Security** | A daemon compromise = big trouble | Smaller attack surface; container root ≠ host root (user namespaces) |
| **Compose** | `docker compose` (built in) | `podman compose` / `podman-compose` (works with Compose files) |
| **Pods** | ❌ (Swarm/K8s instead) | ✅ First-class **pods** (like Kubernetes pods) |
| **Kubernetes YAML** | Not native | `podman generate kube` / `podman play kube` |
| **systemd integration** | Meh | ✅ Excellent (**Quadlet**) for running containers as services |
| **Ecosystem/polish** | Larger ecosystem, Docker Desktop UX | Catching up fast; Podman Desktop exists |
| **Licensing** | Docker Desktop has paid tiers for larger companies | Fully open source |

### 4.3 Why Use It

- **Security-first**: rootless containers by default; no always-on root daemon.
- **Lightweight**: no background service eating resources when idle.
- **Kubernetes bridge**: pods + `generate kube` let you prototype locally, then move to K8s.
- **Licensing clarity**: no Docker Desktop subscription concerns in companies.
- **Linux-native**: pairs beautifully with systemd for production-ish single-host deployments.
- **Learning bonus**: knowing both makes you understand *containers* rather than just *Docker*. Both use the **OCI standard**, so images are interchangeable.

### 4.4 Main Use Cases

- Running containers on RHEL/Fedora/CentOS/Rocky/Alma in production
- Security-sensitive or multi-tenant dev machines (rootless)
- Running services with **systemd** (auto-start on boot)
- Local Kubernetes-flavored development (pods)
- CI environments where a privileged daemon is undesirable
- Anyone who wants a Docker-compatible tool without the daemon

### 4.5 Install & First Commands

```bash
# Fedora/RHEL:        sudo dnf install podman
# Debian/Ubuntu:      sudo apt install podman
# macOS/Windows:      brew install podman  (or Podman Desktop), then:
podman machine init && podman machine start   # runs a lightweight Linux VM
```

```bash
podman --version
podman run --rm hello-world
podman run -d -p 8080:80 --name web docker.io/library/nginx
podman ps
podman logs web
podman exec -it web bash
podman stop web && podman rm web
```

> **Small gotcha:** Podman likes **fully-qualified image names** (`docker.io/library/nginx`). Short names may prompt you to choose a registry. You can configure `registries.conf` to make short names work.

Build with the *same Dockerfile* (Podman also understands `Containerfile`):
```bash
podman build -t myapi:1.0 .
podman run -d -p 8000:8000 myapi:1.0
```

### 4.6 What's Unique to Podman

#### a) Rootless mode

Run as your normal user, no `sudo`, no `docker` group. Inside the container you may appear as root, but on the host you're just your user. Note: rootless can't bind ports below 1024 by default (use `8080` instead of `80`, or adjust `net.ipv4.ip_unprivileged_port_start`).

#### b) Pods

A **pod** is a group of containers sharing a network namespace (they reach each other on `localhost`), just like in Kubernetes.

```bash
podman pod create --name mystack -p 8000:8000 -p 5432:5432
podman run -d --pod mystack --name db  -e POSTGRES_PASSWORD=pw docker.io/library/postgres:16
podman run -d --pod mystack --name api myapi:1.0
# the API reaches Postgres at localhost:5432 (same pod!)
podman pod ps
podman pod stop mystack
```

#### c) Generate Kubernetes YAML from what's running

```bash
podman generate kube mystack > mystack.yaml   # export as K8s manifest
podman play kube mystack.yaml                 # run a K8s manifest locally
```
This is a fantastic way to *learn Kubernetes YAML* by example.

#### d) systemd services with Quadlet

Quadlet lets you define a container as a systemd unit in a simple declarative file:

**`~/.config/containers/systemd/myapi.container`**
```ini
[Unit]
Description=My FastAPI service

[Container]
Image=localhost/myapi:1.0
PublishPort=8000:8000
Environment=APP_ENV=prod

[Service]
Restart=always

[Install]
WantedBy=default.target
```
```bash
systemctl --user daemon-reload
systemctl --user start myapi.service
systemctl --user enable myapi.service     # start at login/boot
loginctl enable-linger $USER              # keep user services running after logout
```

#### e) Compose with Podman

```bash
pip install podman-compose        # or use the `podman compose` wrapper
podman-compose up -d
```
Your existing `docker-compose.yml` mostly works unchanged.

### 4.7 How to Learn

1. **Learn Docker first** (or simultaneously). The concepts transfer 1:1.
2. Repeat one of your Docker projects with Podman, using `alias docker=podman` and noting what breaks.
3. Explore what's *different*: rootless, pods, `generate kube`, Quadlet.
4. Read Red Hat's Podman docs and the `podman` man pages (`man podman-run` is excellent).
5. Try **Podman Desktop** for a GUI to see pods/images/containers.

### 4.8 Project Ladder

| Level | Project | Skills practiced |
|---|---|---|
| **Beginner** | **Swap-in test:** take your Dockerized FastAPI app and build/run it with Podman only. Write down every difference you hit. | Compatibility, fully-qualified names |
| **Beginner** | **Rootless exploration:** run a container, then find its process on the host with `ps`, and compare user IDs inside vs. outside. | Understanding user namespaces |
| **Intermediate** | **A pod:** FastAPI + Postgres in one pod communicating over `localhost`. | Pods, shared networking |
| **Intermediate** | **Export to Kubernetes:** run `podman generate kube` on your pod and read the YAML line by line. | K8s manifests |
| **Intermediate** | **Compose on Podman:** run your Docker Compose stack via `podman-compose`. | Compose compatibility |
| **Advanced** | **Quadlet deployment:** run FastAPI + Postgres as systemd user services that auto-start on boot and restart on failure. | systemd, production-style ops |
| **Advanced** | **Auto-updating containers:** configure `podman auto-update` so a newly pushed image tag gets pulled and the service restarts itself. | Labels, systemd timers, CD |
| **Advanced** | **Hardened rootless setup:** read-only rootfs, dropped capabilities, SELinux labels (`:Z`), and a resource-limited container. | Real-world container security |

---

## 5. Nginx

### 5.1 What It Is

**Nginx** (pronounced "engine-x") is a high-performance **web server, reverse proxy, load balancer, and HTTP cache**. It's event-driven and handles tens of thousands of concurrent connections with very low memory.

Think of Nginx as the **receptionist** of your backend: it stands at the front door, greets every visitor, and directs them to the right room (or turns them away).

### 5.2 Why Use It (especially with Python apps)

Python servers like Uvicorn/Gunicorn are great at running Python but **not designed to face the raw internet**. Nginx sits in front and provides:

- **Reverse proxy**: one public entrance, many private backends
- **Load balancing**: spread traffic over multiple app instances
- **TLS/HTTPS termination**: handle certificates in one place (with Let's Encrypt)
- **Static file serving**: extremely fast; take that load off Python
- **Compression (gzip/brotli)**, **caching**, **buffering**
- **Rate limiting**, request size limits, IP allow/deny
- **Multiple sites/apps on one server** via virtual hosts
- **Buffers slow clients** so your app workers aren't tied up

### 5.3 Main Use Cases

1. **Reverse proxy** in front of FastAPI/Flask/Django
2. **Static file/website hosting** (SPAs, docs, assets)
3. **Load balancer** across containers/servers
4. **HTTPS termination**
5. **API gateway-lite**: routing `/api/users` → service A, `/api/orders` → service B
6. **Caching layer** for expensive, cacheable responses
7. **Rate limiting & basic protection**

### 5.4 Key Concepts

- **Directives**: settings, e.g. `listen 80;` (end with `;`)
- **Contexts/blocks**: `http { server { location { } } }` (nesting)
- **`server` block**: a virtual host (one site/domain)
- **`location` block**: rules for a URL path
- **`upstream` block**: a named group of backend servers

Config lives in `/etc/nginx/nginx.conf` and usually `/etc/nginx/conf.d/*.conf`.

### 5.5 Getting Started (with containers)

The easiest way to experiment: run Nginx in a container, no installation on your machine.

```bash
docker run -d --name nginx-test -p 8080:80 nginx
# visit http://localhost:8080  -> "Welcome to nginx!"
```

Serve your own static site:
```bash
mkdir site && echo "<h1>Hello from my Nginx!</h1>" > site/index.html
docker run -d -p 8080:80 -v $(pwd)/site:/usr/share/nginx/html:ro nginx
```

### 5.6 Reverse Proxy to FastAPI (the classic setup)

**`nginx.conf`**
```nginx
events {}

http {
    upstream fastapi_backend {
        server api:8000;          # "api" = Compose service name
    }

    server {
        listen 80;
        server_name localhost;

        # Proxy everything under /api/ to FastAPI
        location /api/ {
            proxy_pass http://fastapi_backend/;    # trailing slash strips /api/
            proxy_set_header Host              $host;
            proxy_set_header X-Real-IP         $remote_addr;
            proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        # Serve static files directly (no Python involved)
        location /static/ {
            alias /var/www/static/;
            expires 7d;
        }

        # Health endpoint answered by Nginx itself
        location = /nginx-health {
            return 200 "ok\n";
        }
    }
}
```

**`docker-compose.yml`**
```yaml
services:
  api:
    build: ./api
    expose:
      - "8000"                 # reachable by other containers, NOT published to host

  nginx:
    image: nginx:1.27
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - api
```

Now the only public door is Nginx on port 80; the API is hidden behind it.

> **Trailing slash gotcha:** `proxy_pass http://backend;` (no slash) forwards the *full original path*; `proxy_pass http://backend/;` (with slash) *replaces* the matched `location` prefix. This confuses everyone at least once.

### 5.7 More Essential Recipes

#### Load balancing

```nginx
upstream fastapi_backend {
    least_conn;                       # or default round-robin, or ip_hash
    server api1:8000;
    server api2:8000;
    server api3:8000 backup;          # only used if others are down
}
```

#### Rate limiting

```nginx
http {
    limit_req_zone $binary_remote_addr zone=perip:10m rate=5r/s;

    server {
        location /api/ {
            limit_req zone=perip burst=10 nodelay;
            proxy_pass http://fastapi_backend/;
        }
    }
}
```

#### Gzip compression

```nginx
gzip on;
gzip_types application/json text/css application/javascript;
gzip_min_length 1024;
```

#### HTTPS (TLS)

```nginx
server {
    listen 443 ssl;
    server_name example.com;
    ssl_certificate     /etc/nginx/certs/fullchain.pem;
    ssl_certificate_key /etc/nginx/certs/privkey.pem;
    ...
}

server {                        # redirect HTTP -> HTTPS
    listen 80;
    return 301 https://$host$request_uri;
}
```
For free real certs, use **Let's Encrypt** with **Certbot** (or **Caddy**/**Traefik** if you want auto-TLS with less effort).

#### WebSocket proxying

```nginx
location /ws/ {
    proxy_pass http://fastapi_backend;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}
```

#### Micro-caching an expensive endpoint

```nginx
proxy_cache_path /tmp/cache levels=1:2 keys_zone=api_cache:10m max_size=100m inactive=60s;

location /api/expensive {
    proxy_cache api_cache;
    proxy_cache_valid 200 10s;      # even 10s of caching absorbs traffic spikes
    proxy_pass http://fastapi_backend;
}
```

### 5.8 Debugging & Operating Nginx

```bash
nginx -t                      # TEST config syntax (always do this before reload!)
nginx -s reload               # apply changes without dropping connections
docker exec nginx nginx -t    # same, in a container
docker logs nginx             # access + error logs
```
Common errors: `502 Bad Gateway` (backend down/wrong host or port), `504 Gateway Timeout` (backend too slow), `413 Request Entity Too Large` (raise `client_max_body_size`).

### 5.9 How to Learn

1. Start with **serving a static page** in a container. Change the config, reload, see the effect.
2. Learn the **mental model**: server → location → directive, and how location matching priority works (`=`, `^~`, regex, prefix).
3. Put it in front of FastAPI with Compose (section 5.6). This is the single most valuable exercise.
4. Add one feature at a time: gzip → rate limit → load balancing → HTTPS.
5. Always read the **error log** first when something breaks.
6. Reference: nginx.org docs, plus the "Nginx Beginner's Guide."

### 5.10 Project Ladder

| Level | Project | Skills practiced |
|---|---|---|
| **Beginner** | **Host a static portfolio page** with Nginx in a container using a mounted folder. Add a custom 404 page. | Server/location, volumes, `error_page` |
| **Beginner** | **Reverse-proxy FastAPI:** browser → Nginx (:80) → FastAPI. Confirm the API port isn't publicly exposed. | `proxy_pass`, headers, Compose networking |
| **Intermediate** | **Path-based routing:** `/` → static frontend, `/api/` → FastAPI, `/docs` → FastAPI docs. | Multiple locations, prefix stripping |
| **Intermediate** | **Load balancer demo:** run 3 FastAPI replicas that return their container hostname; watch requests rotate. Kill one and watch failover. | `upstream`, algorithms, health/failover |
| **Intermediate** | **Rate limiter:** protect an endpoint and prove it with a Python script (`httpx`) hammering it; observe `503`/`429`. | `limit_req`, testing behavior |
| **Advanced** | **HTTPS locally:** generate a self-signed cert (or use `mkcert`), terminate TLS, redirect HTTP→HTTPS, add security headers (HSTS, CSP). | TLS, security headers |
| **Advanced** | **Caching + compression tuning:** micro-cache an endpoint, benchmark with `wrk`/`hey`/`locust` before and after. | Performance measurement |
| **Advanced** | **Observable Nginx:** enable `stub_status`, run **nginx-prometheus-exporter**, and chart requests/sec in Grafana. (Ties into sections 6 and 7!) | Monitoring integration |

---

## 6. Prometheus

### 6.1 What It Is

**Prometheus** is an open-source **monitoring and alerting system** built around a **time-series database (TSDB)**. It periodically **scrapes** (pulls) numeric metrics from HTTP endpoints, stores them with timestamps, and lets you query them with a powerful language called **PromQL**.

> A **time series** = a metric's values over time. Example: "requests per second, sampled every 15 seconds, for the last week."

### 6.2 Why Use It

- **Answer "what's happening in my system?"** with real numbers, not vibes.
- **Alert before users complain** (error rate up, latency spiking, disk filling).
- **Capacity planning & trends**: how does traffic grow week over week?
- **Debug performance issues** by correlating metrics.
- **Labels** make the data multi-dimensional (slice by endpoint, status code, instance...).
- **De-facto standard** in the cloud-native/Kubernetes world.
- **Huge ecosystem** of exporters for databases, servers, hardware, and more.

### 6.3 Main Use Cases

- Monitoring **application metrics**: request count, latency, error rate
- **Infrastructure monitoring**: CPU, memory, disk, network (via Node Exporter)
- **Container monitoring** (cAdvisor)
- **Database monitoring** (Postgres/MySQL/Redis exporters)
- **Alerting** (via Alertmanager to Slack/email/PagerDuty)
- **SLO/SLA tracking**
- Kubernetes cluster monitoring (auto-discovery)

### 6.4 Core Concepts

| Concept | Meaning |
|---|---|
| **Scrape / pull model** | Prometheus *asks* your app for metrics on a schedule (usually 15s). Your app just exposes `/metrics`. |
| **Target** | An endpoint being scraped |
| **Exporter** | A helper process that exposes metrics for something that can't do it itself (e.g., Postgres, Linux host) |
| **Job / instance** | A *job* is a group of targets; an *instance* is one specific target |
| **Labels** | Key-value tags on a metric: `http_requests_total{method="GET",status="200"}` |
| **PromQL** | The query language |
| **Alertmanager** | Separate component that dedupes/routes alerts |
| **Retention** | How long data is kept (default 15 days) |

#### The four metric types

| Type | What it is | Example | Rule |
|---|---|---|---|
| **Counter** | Only goes **up** (resets on restart) | `http_requests_total` | Use `rate()` on it |
| **Gauge** | Goes up **and down** | `memory_usage_bytes`, `queue_size` | Read directly |
| **Histogram** | Counts observations in **buckets** | request duration | Use `histogram_quantile()` for percentiles |
| **Summary** | Like histogram, computes quantiles client-side | rarely needed | Prefer histograms |

What `/metrics` looks like (plain text):
```
# HELP http_requests_total Total HTTP requests
# TYPE http_requests_total counter
http_requests_total{method="GET",path="/items",status="200"} 1027
http_requests_total{method="POST",path="/items",status="500"} 3
```

### 6.5 Getting Started: Run Prometheus in a Container

**`prometheus.yml`** (YAML!)
```yaml
global:
  scrape_interval: 15s          # how often to scrape
  evaluation_interval: 15s      # how often to evaluate rules

scrape_configs:
  - job_name: prometheus        # Prometheus monitors itself
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: fastapi
    metrics_path: /metrics
    static_configs:
      - targets: ["api:8000"]   # Compose service name
```

```bash
docker run -d --name prometheus -p 9090:9090 \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml:ro \
  prom/prometheus
```
Open **http://localhost:9090** → **Status → Targets** to check that scraping works (should say `UP`), then use the **Graph** tab to run queries.

### 6.6 Instrumenting FastAPI with Python

#### Option A: the easy way (auto-metrics)

```bash
pip install prometheus-fastapi-instrumentator
```
```python
from fastapi import FastAPI
from prometheus_fastapi_instrumentator import Instrumentator

app = FastAPI()
Instrumentator().instrument(app).expose(app)   # adds /metrics with request count, latency, etc.
```
Three lines and you have request counts, latencies, and in-progress requests, broken down by handler and status.

#### Option B: custom business metrics with `prometheus_client`

```bash
pip install prometheus-client
```
```python
import random, time
from fastapi import FastAPI
from prometheus_client import Counter, Gauge, Histogram, make_asgi_app

app = FastAPI()

ORDERS = Counter("orders_created_total", "Orders created", ["payment_method"])
QUEUE  = Gauge("jobs_in_queue", "Jobs waiting in queue")
LATENCY = Histogram(
    "checkout_duration_seconds", "Checkout duration",
    buckets=(0.05, 0.1, 0.25, 0.5, 1, 2.5, 5),
)

@app.post("/checkout")
def checkout(method: str = "card"):
    with LATENCY.time():                       # times the block automatically
        time.sleep(random.uniform(0.01, 0.6))  # pretend work
    ORDERS.labels(payment_method=method).inc()
    return {"ok": True}

@app.post("/enqueue")
def enqueue():
    QUEUE.inc()
    return {"queued": True}

app.mount("/metrics", make_asgi_app())         # expose the metrics endpoint
```

> ⚠️ **Cardinality warning:** every unique label combination creates a *new time series*. Never use unbounded values (user IDs, emails, full URLs with IDs) as labels. It will blow up memory. Use `path="/items/{id}"` (the route template), not `/items/48291`.

### 6.7 PromQL: Learn by Example

Type these in the Prometheus **Graph** tab:

```promql
# 1. Simple selector: current value(s)
http_requests_total

# 2. Filter by label
http_requests_total{status="500"}

# 3. Requests per second over the last 5 minutes (THE bread-and-butter function)
rate(http_requests_total[5m])

# 4. Total request rate, summed across all label combos
sum(rate(http_requests_total[5m]))

# 5. Request rate broken down by endpoint
sum by (handler) (rate(http_requests_total[5m]))

# 6. Error ratio (fraction of requests that are 5xx)
sum(rate(http_requests_total{status=~"5.."}[5m]))
  /
sum(rate(http_requests_total[5m]))

# 7. 95th percentile latency from a histogram
histogram_quantile(
  0.95,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m]))
)

# 8. Gauge math: memory used in MB
process_resident_memory_bytes / 1024 / 1024

# 9. Is anything down?
up == 0
```

Key ideas: `[5m]` is a **range vector**, `rate()` turns counters into per-second rates, `sum by (label)` aggregates, and `=~` is regex match.

### 6.8 Alerting (a taste)

**`alert_rules.yml`**
```yaml
groups:
  - name: api-alerts
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m]))
            / sum(rate(http_requests_total[5m])) > 0.05
        for: 2m                         # must be true for 2 min before firing
        labels:
          severity: critical
        annotations:
          summary: "Error rate above 5% for 2 minutes"

      - alert: TargetDown
        expr: up == 0
        for: 1m
        labels:
          severity: warning
```
Reference it in `prometheus.yml` under `rule_files:` and connect **Alertmanager** to route notifications to Slack/email/webhooks.

### 6.9 Handy Exporters

| Exporter | Monitors |
|---|---|
| **node_exporter** | Linux host: CPU, RAM, disk, network |
| **cAdvisor** | Container resource usage |
| **postgres_exporter** | PostgreSQL |
| **redis_exporter** | Redis |
| **nginx-prometheus-exporter** | Nginx (`stub_status`) |
| **blackbox_exporter** | Probing endpoints from outside (HTTP/ping/TCP, TLS expiry) |

### 6.10 How to Learn

1. Run Prometheus and let it scrape **itself**; explore its own metrics in the UI.
2. Instrument a tiny FastAPI app (Option A), then generate traffic with a script/`hey`/`locust`.
3. **Master `rate()`, `sum by`, and `histogram_quantile`.** That's ~80% of daily PromQL.
4. Add custom metrics (Option B) for something you actually care about.
5. Learn **RED** (Rate, Errors, Duration) for services and **USE** (Utilization, Saturation, Errors) for resources. These are the standard mental models for *which* metrics to track.
6. Add alerting last. Bad alerts are worse than none (alert fatigue!).
7. Reference: prometheus.io docs; the "PromQL cheat sheet" from PromLabs.

### 6.11 Project Ladder

| Level | Project | Skills practiced |
|---|---|---|
| **Beginner** | **Monitor Prometheus itself.** Run it, browse targets, run 5 PromQL queries on its built-in metrics. | UI, scrape config, basic queries |
| **Beginner** | **Instrument FastAPI** with `prometheus-fastapi-instrumentator`; generate traffic with a Python `httpx` loop; graph request rate. | `/metrics`, `rate()` |
| **Intermediate** | **Custom business metrics:** counters, gauges and histograms in your app (orders, queue size, checkout time). Compute the p95 latency. | `prometheus_client`, histograms, cardinality awareness |
| **Intermediate** | **Host & container monitoring:** add `node_exporter` and `cAdvisor` to your Compose stack. | Exporters, multiple jobs |
| **Intermediate** | **Chaos & alerts:** add an endpoint that randomly returns 500s / sleeps; write an alert for error rate and latency; watch it fire. | Alert rules, `for:` clause |
| **Advanced** | **Alertmanager pipeline:** route alerts to a Slack/Discord webhook (or a tiny FastAPI receiver you write!), with grouping and silences. | Alertmanager config, webhooks |
| **Advanced** | **SLO dashboard:** define an SLO ("99.5% of requests succeed and are <300ms") and compute the error budget burn rate with **recording rules**. | Recording rules, SRE thinking |
| **Advanced** | **Write your own exporter** in Python that reads something (e.g., weather API, your home server's temperature, GitHub stars, crypto prices) and exposes it as metrics. | Custom exporters, `prometheus_client` |

---

## 7. Grafana

### 7.1 What It Is

**Grafana** is an open-source **visualization and observability platform**. It connects to **data sources** (Prometheus, Loki, PostgreSQL, Elasticsearch, InfluxDB, CloudWatch, and many more), lets you query them, and turns results into **dashboards** with graphs, gauges, tables, heatmaps, maps, and more. It also does **alerting**.

> **Prometheus = collects & stores numbers. Grafana = makes them beautiful, explorable, and shareable.**

### 7.2 Why Use It

- **Instant visibility**: see the health of your whole system on one screen.
- **Far better visualization** than Prometheus's basic graph UI.
- **Unified view** of many data sources (metrics + logs + traces + SQL) in one place.
- **Alerting** with notification channels (Slack, email, PagerDuty, webhooks).
- **Sharing & collaboration**: teams, folders, permissions, snapshots.
- **Huge library of ready-made dashboards** (grafana.com/dashboards): import one in seconds.
- **Dashboards as code**: provision from YAML/JSON in version control.

### 7.3 Main Use Cases

- Application performance dashboards (RED metrics)
- Infrastructure/server/container dashboards
- Business/KPI dashboards (from SQL databases)
- IoT & sensor data
- Log exploration (with **Loki**), tracing (with **Tempo**)
- Wall-mounted "NOC" screens 😎
- Alerting on any query result

### 7.4 Core Concepts

| Concept | Meaning |
|---|---|
| **Data source** | A connection to a backend (Prometheus, SQL, ...) |
| **Panel** | One visualization (time series, stat, gauge, table, bar chart...) |
| **Dashboard** | A page of panels, stored as JSON |
| **Query** | What a panel asks the data source (e.g., a PromQL expression) |
| **Variable** | A dropdown that parameterizes a dashboard (`$instance`, `$env`) |
| **Annotation** | Event markers on graphs (deploys, incidents) |
| **Folder / Org / Team** | Organization & permissions |
| **Provisioning** | Configuring data sources & dashboards from files (YAML/JSON) |
| **Explore** | Ad-hoc query playground |

### 7.5 Getting Started

```bash
docker run -d --name grafana -p 3000:3000 grafana/grafana
```
Open **http://localhost:3000** → login `admin` / `admin` (you'll be asked to change it).

**Step-by-step first dashboard:**
1. **Connections → Data sources → Add data source → Prometheus**
2. URL: `http://prometheus:9090` (if both are on the same Compose/Docker network; from your host browser it'd be `http://localhost:9090`, but *Grafana's server* makes the request, so use the container name)
3. Click **Save & test** → should say ✅ success
4. **Dashboards → New → New dashboard → Add visualization**
5. Pick the Prometheus data source, enter a query like `sum(rate(http_requests_total[5m]))`
6. Choose a visualization type (Time series), set a title, **Save**

### 7.6 The Full Monitoring Stack in One Compose File

```yaml
services:
  api:
    build: ./api
    ports: ["8000:8000"]

  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
    ports: ["9090:9090"]

  grafana:
    image: grafana/grafana:latest
    ports: ["3000:3000"]
    environment:
      GF_SECURITY_ADMIN_PASSWORD: change-me
    volumes:
      - grafana-data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
    depends_on: [prometheus]

volumes:
  grafana-data:
```

### 7.7 Provisioning: Grafana as Code

Instead of clicking, define things in files so your setup is **reproducible**.

**`grafana/provisioning/datasources/prometheus.yml`**
```yaml
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
```

**`grafana/provisioning/dashboards/dashboards.yml`**
```yaml
apiVersion: 1
providers:
  - name: default
    folder: My Dashboards
    type: file
    options:
      path: /etc/grafana/provisioning/dashboards   # JSON dashboard files live here
```
Build a dashboard in the UI, then **Share → Export → JSON**, drop that JSON in the folder, commit it to Git. Now your dashboards are versioned, reviewable, and rebuildable. (YAML *and* JSON, both formats, in one workflow! 🎉)

### 7.8 Building a Great RED Dashboard

For any web service, start with these panels:

| Panel | Type | PromQL |
|---|---|---|
| **Request rate** | Time series | `sum(rate(http_requests_total[5m]))` |
| **Error %** | Stat / gauge | `sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m])) * 100` |
| **p95 latency** | Time series | `histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))` |
| **Rate by endpoint** | Bar / time series | `sum by (handler) (rate(http_requests_total[5m]))` |
| **Targets up** | Stat | `up` |

**Dashboard design tips:**
- Put the most important panels (golden signals) at the **top**.
- Use **thresholds/colors** (green/yellow/red) on stat panels.
- Set sensible **units** (seconds, bytes, percent); it makes graphs readable.
- Use **variables** so one dashboard serves many services.
- Don't cram 40 panels in. A dashboard that tells a story beats one that shows everything.
- Import community dashboards first (e.g., ID **1860** for Node Exporter Full), then customize.

### 7.9 Variables (make dashboards reusable)

Create a variable `instance` with query `label_values(up, instance)`, then use it in panels:
```promql
rate(http_requests_total{instance="$instance"}[5m])
```
Now a dropdown at the top switches the entire dashboard between targets.

### 7.10 Alerting in Grafana

1. Write a query on a panel (or in **Alerting → Alert rules**).
2. Define a **condition** (e.g., "error rate > 5%").
3. Set **evaluation interval** and **pending period** (`for`).
4. Create a **contact point** (Slack, email, Discord, webhook).
5. Route it with **notification policies**.

### 7.11 How to Learn

1. Run Grafana + Prometheus in Compose. Get *anything* on a graph.
2. **Import** a popular community dashboard, then dissect how each panel is built.
3. Build your own RED dashboard from scratch.
4. Learn **variables** and **provisioning** to graduate from "clicker" to "engineer."
5. Add a **second data source** (PostgreSQL or Loki) to see the multi-source power.
6. Explore **Loki** (logs) and **Tempo** (traces) for the full observability trio: *metrics, logs, traces*.
7. Reference: grafana.com/docs and Grafana's free tutorials/"Grafana Fundamentals" workshops.

### 7.12 Project Ladder

| Level | Project | Skills practiced |
|---|---|---|
| **Beginner** | **First dashboard:** connect Prometheus, graph request rate and memory of your FastAPI app. | Data sources, panels, queries |
| **Beginner** | **Import & explore:** import Node Exporter Full (ID 1860) and identify what 5 different panels are telling you about your machine. | Reading dashboards, community content |
| **Intermediate** | **RED dashboard** for your API with thresholds, units, and a `$handler` variable. | Variables, thresholds, layout |
| **Intermediate** | **Personal-data dashboard:** write a Python script that logs something you care about (daily steps, expenses, mood, study hours) into **PostgreSQL/SQLite**, then chart it in Grafana with SQL queries. | SQL data source, non-Prometheus use |
| **Intermediate** | **Provisioned setup:** delete Grafana's volume, run `compose up`, and have your data source and dashboards appear automatically. | Provisioning, dashboards-as-code |
| **Advanced** | **Logs + metrics together:** add **Loki + Promtail** (or Alloy) so you can jump from a latency spike to the matching logs. | Loki, correlation, Explore |
| **Advanced** | **Alerting workflow:** Grafana alert → contact point → your own FastAPI webhook receiver that posts to Discord/Telegram. | Alert rules, webhooks, notification policies |
| **Advanced** | **Generate dashboards from Python:** use `grafanalib` or the Grafana HTTP API to programmatically create/update dashboards for each new service. | API automation, IaC mindset |

---

## 8. The Capstone Project: Tying It All Together

**Project: "Pulse", a monitored URL-shortener platform.**

You'll use *all seven tools* in one coherent build. Do it in phases; each phase is a working, demoable milestone.

### Architecture

```
Client ─► Nginx :80 ─► FastAPI (x2 replicas) ─► PostgreSQL
                          │
                          └─ /metrics ◄── Prometheus ◄── Grafana :3000
                                             ▲
                            node_exporter, cAdvisor, nginx exporter
```

### Suggested Folder Structure

```
pulse/
├── api/
│   ├── app/
│   │   ├── main.py
│   │   ├── models.py
│   │   ├── routers/
│   │   └── metrics.py
│   ├── tests/
│   ├── requirements.txt
│   └── Dockerfile
├── nginx/
│   └── nginx.conf
├── prometheus/
│   ├── prometheus.yml
│   └── alert_rules.yml
├── grafana/
│   └── provisioning/
│       ├── datasources/prometheus.yml
│       └── dashboards/
│           ├── dashboards.yml
│           └── pulse-red.json
├── config.yml                 # app config (YAML)
├── docker-compose.yml
└── README.md
```

### Phases

| Phase | Goal | Tools used |
|---|---|---|
| **1. The API** | Build `POST /shorten` and `GET /{code}` with SQLite. Add tests. Config loaded from `config.yml`. | FastAPI, JSON, YAML |
| **2. Containerize** | Write the Dockerfile (multi-stage, non-root). Run it. | Docker (or Podman) |
| **3. Real database** | Compose: API + PostgreSQL with a volume and healthcheck. | Docker Compose, YAML |
| **4. The front door** | Add Nginx as a reverse proxy; run 2 API replicas and load-balance; add rate limiting. | Nginx |
| **5. Metrics** | Instrument the API (auto + custom: `links_created_total`, `redirects_total`, `redirect_latency_seconds`). Add Prometheus. | Prometheus |
| **6. Dashboards** | Provision Grafana with a RED dashboard + a business panel ("top short links"). Export dashboard JSON to Git. | Grafana, JSON |
| **7. Alerts** | Alert on error rate, p95 latency, and `up == 0`. Kill a replica to test. | Prometheus rules, Alertmanager/Grafana alerting |
| **8. Podman port** | Re-run the whole stack with Podman (rootless) and/or convert to Quadlet units. | Podman |
| **9. Stress test** | Use `locust` (Python!) to load-test; watch dashboards react; find and fix a bottleneck. | Everything |

Write a `README.md` with an architecture diagram and screenshots of your Grafana dashboard, and you've got a **genuinely impressive portfolio piece**.

---

## 9. Suggested Learning Roadmap

You don't need to learn these in the order listed at the top. Here's a path that minimizes frustration:

```
Week 1-2   ► JSON/YAML basics ─► FastAPI fundamentals (Todo API)
Week 3     ► FastAPI + database, tests, routers
Week 4     ► Docker: containerize your API ─► Compose with Postgres
Week 5     ► Nginx: reverse proxy + static + load balancing
Week 6     ► Prometheus: instrument the API, learn PromQL
Week 7     ► Grafana: dashboards, variables, provisioning
Week 8     ► Podman: repeat the stack, explore rootless/pods/Quadlet
Week 9+    ► Capstone "Pulse", then extras (CI/CD, Loki, Kubernetes)
```

### Learning strategies that actually work

1. **Build first, read second.** Get something running in 30 minutes, then read docs to understand *why* it worked.
2. **Break things deliberately.** Kill a container, misconfigure Nginx, send garbage to your API. Debugging *is* the education.
3. **Read logs before Googling.** `docker logs`, `nginx -t`, the Prometheus Targets page tell you 90% of what's wrong.
4. **Keep a "lab notebook"** (a Markdown file like this one!) of commands and gotchas.
5. **Version-control everything**, including configs and dashboards.
6. **Explain it to a rubber duck.** If you can't explain what a `location` block does, you don't know it yet.
7. **Use official docs as your primary source.** All seven tools have excellent ones.
8. **Do one small project per tool before combining them.**

### Where to go next

- **CI/CD**: GitHub Actions to build, test, and push images
- **Kubernetes**: the natural successor once you're comfortable with containers
- **Loki/Tempo**: logs and tracing, completing observability
- **Traefik/Caddy**: modern alternatives to Nginx with auto-HTTPS
- **Terraform/Ansible**: infrastructure as code
- **Celery/ARQ + Redis**: background jobs for FastAPI

---

## 10. Cheat Sheets

### Docker / Podman (commands are interchangeable)

| Task | Command |
|---|---|
| Build image | `docker build -t name:tag .` |
| Run (background, port map) | `docker run -d -p 8000:8000 --name app name:tag` |
| Run and auto-remove | `docker run --rm -it name:tag bash` |
| List running / all | `docker ps` / `docker ps -a` |
| Logs (follow) | `docker logs -f app` |
| Shell inside | `docker exec -it app bash` |
| Stop / remove | `docker stop app` / `docker rm app` |
| List / remove images | `docker images` / `docker rmi name:tag` |
| Compose up / down | `docker compose up -d` / `docker compose down` |
| Clean unused | `docker system prune` |
| Resource usage | `docker stats` |
| Inspect details | `docker inspect app` |

### Nginx

| Task | Command / Snippet |
|---|---|
| Test config | `nginx -t` |
| Reload | `nginx -s reload` |
| Proxy | `proxy_pass http://backend/;` |
| Serve files | `root /path;` or `alias /path/;` |
| Redirect | `return 301 https://$host$request_uri;` |
| Upload limit | `client_max_body_size 20M;` |

### Prometheus / PromQL

| Task | Query |
|---|---|
| Request rate | `rate(metric_total[5m])` |
| Sum over everything | `sum(rate(metric_total[5m]))` |
| Group by label | `sum by (label) (rate(...))` |
| Error ratio | `sum(rate(m{status=~"5.."}[5m])) / sum(rate(m[5m]))` |
| p95 latency | `histogram_quantile(0.95, sum by (le) (rate(x_bucket[5m])))` |
| Targets down | `up == 0` |

### FastAPI

| Task | Snippet |
|---|---|
| Run dev server | `fastapi dev main.py` |
| Path param | `@app.get("/items/{id}")` + `def f(id: int)` |
| Query param | `def f(q: str = None)` |
| Body | `def f(item: ItemModel)` |
| Status code | `@app.post("/x", status_code=201)` |
| Raise error | `raise HTTPException(status_code=404, detail="Not found")` |
| Dependency | `def f(user = Depends(get_user))` |
| Test | `TestClient(app).get("/")` |

### YAML / JSON in Python

| Task | Code |
|---|---|
| JSON → dict | `json.loads(s)` / `json.load(f)` |
| dict → JSON | `json.dumps(d, indent=2)` / `json.dump(d, f)` |
| YAML → dict | `yaml.safe_load(f)` |
| dict → YAML | `yaml.safe_dump(d, f, sort_keys=False)` |
| Pretty-print JSON in shell | `cat file.json \| jq .` |

---

## Final Words

Every one of these tools looks intimidating from the outside and turns out to be a **small set of core ideas** once you touch it:

- **JSON/YAML**: structured text; strictness vs. readability
- **FastAPI**: type hints → validation + docs
- **Docker/Podman**: image → container; layers; volumes; networks
- **Nginx**: server → location → proxy_pass
- **Prometheus**: expose `/metrics` → scrape → `rate()`
- **Grafana**: data source → query → panel → dashboard

Learn the core idea, build a tiny project, break it, fix it, and move to the next. By the time you finish the capstone, you'll have hands-on experience with a stack that powers a huge fraction of real-world production systems.

Now go build something, and have fun with it !
