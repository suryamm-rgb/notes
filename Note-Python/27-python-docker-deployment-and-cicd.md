# Python Docker, Deployment and CI/CD

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [The Twelve-Factor App](#1-the-twelve-factor-app)
2. [Configuration via Environment Variables](#2-configuration-via-environment-variables)
3. [Production Application Servers: gunicorn and uvicorn](#3-production-application-servers-gunicorn-and-uvicorn)
4. [A First Dockerfile for a Python App](#4-a-first-dockerfile-for-a-python-app)
5. [Production Dockerfile: Slim, Multi-Stage, Non-Root and uv](#5-production-dockerfile-slim-multi-stage-non-root-and-uv)
6. [Docker Compose: App, Postgres and Redis](#6-docker-compose-app-postgres-and-redis)
7. [nginx Reverse Proxy](#7-nginx-reverse-proxy)
8. [HTTPS with Caddy and Let's Encrypt](#8-https-with-caddy-and-lets-encrypt)
9. [Database Migrations on Deploy](#9-database-migrations-on-deploy)
10. [Static Files and WhiteNoise](#10-static-files-and-whitenoise)
11. [Hosting Options](#11-hosting-options)
12. [Zero-Downtime Deploys and Rollbacks](#12-zero-downtime-deploys-and-rollbacks)
13. [GitHub Actions CI: Lint, Test, Build](#13-github-actions-ci-lint-test-build)
14. [GitHub Actions CD: Push Image and Deploy](#14-github-actions-cd-push-image-and-deploy)
15. [Secrets Management in Delivery](#15-secrets-management-in-delivery)
16. [Logging and Monitoring in Production](#16-logging-and-monitoring-in-production)
17. [Backups and Disaster Recovery](#17-backups-and-disaster-recovery)
18. [Production Checklist](#18-production-checklist)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

Verification note: the local interpreter is Python 3.9.6 and the Docker daemon was not running on the authoring machine (the Docker CLI and `docker compose` v5.6.1 were installed). The main `compose.yaml` in section 6 was validated with `docker compose config` (compose v5.6.1, no daemon needed) and the two GitHub Actions workflows were confirmed to parse as valid YAML; **no image was built and no container was run**, so every Dockerfile, nginx, Caddy, systemd and GitHub Actions snippet is unverified locally. Treat versions (base image tags, action versions) as examples to update to current releases.

## 1. The Twelve-Factor App

The twelve-factor methodology (from Heroku engineers) describes portable, scalable cloud applications. The factors that matter most for Python web apps:

| Factor | Meaning | Python practice |
|---|---|---|
| I. Codebase | One repo, many deploys (staging, prod) | One repo; deploy the same commit to every environment |
| II. Dependencies | Declare and isolate explicitly | `pyproject.toml` + lock file (`uv.lock`, `poetry.lock`) or pinned `requirements.txt`; never rely on system packages |
| III. Config | Store config in the environment | Env vars, not code or committed files (section 2) |
| IV. Backing services | Treat DB, cache, queue, mail as attached resources | `DATABASE_URL`, `REDIS_URL`; swap by changing a URL |
| V. Build, release, run | Strictly separate stages | Build an immutable image once; release = image + config; run it |
| VI. Processes | Stateless, share-nothing | No local session/file state; use Redis/S3/DB |
| VII. Port binding | App exports services via a port | `gunicorn --bind 0.0.0.0:8000` |
| VIII. Concurrency | Scale out via the process model | More containers/workers, separate `web`, `worker`, `beat` process types |
| IX. Disposability | Fast start, graceful shutdown | Handle `SIGTERM`; short boot; idempotent jobs |
| X. Dev/prod parity | Keep environments similar | Same Postgres in dev (compose) and prod; not SQLite vs Postgres |
| XI. Logs | Treat logs as event streams | Log to stdout/stderr; the platform collects them |
| XII. Admin processes | Run one-offs in the same environment | `python manage.py migrate`, scripts in the same image |

Process types map directly to containers built from the **same image** with different commands:

```
image: myapp:1.4.2
  web     -> gunicorn app.main:app ...
  worker  -> celery -A app.celery worker
  beat    -> celery -A app.celery beat     (exactly one)
  release -> alembic upgrade head          (one-off)
```

## 2. Configuration via Environment Variables

Anything that differs between environments (or is secret) comes from the environment: database URL, secret keys, API keys, allowed hosts, debug flag, CORS origins, log level.

```python
# settings.py for a Django project (plain os.environ; django-environ and python-decouple also work)
import os

DEBUG = os.environ.get("DJANGO_DEBUG", "0") == "1"
SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]            # KeyError at startup if missing: fail fast
ALLOWED_HOSTS = os.environ.get("ALLOWED_HOSTS", "").split(",")
```

Typed, validated settings for FastAPI or any app (unverified locally):

```python
# pip install pydantic-settings
from pydantic import PostgresDsn, RedisDsn, SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

    env: str = "development"
    database_url: PostgresDsn
    redis_url: RedisDsn = "redis://localhost:6379/0"
    secret_key: SecretStr
    cors_origins: list[str] = ["http://localhost:3000"]
    log_level: str = "INFO"

settings = Settings()      # raises a clear validation error listing missing/invalid variables
```

Rules:

- `.env` files are for **local development only**; add `.env` to `.gitignore` and `.dockerignore`, commit `.env.example` with fake values.
- Never bake secrets into the image (`ENV SECRET=...`, `COPY .env`); image layers are readable by anyone who can pull the image. Inject at runtime.
- Order of precedence typically: real environment variables override `.env` values.
- Maintain one settings module with the *same code* across environments and different values, rather than `settings_dev.py`/`settings_prod.py` branching on hostnames. (Django projects sometimes keep `base/dev/prod` modules; keep prod differences minimal and env-driven.)
- Parse booleans and lists explicitly (`"0"` is a truthy string in Python).

`DATABASE_URL` format: `postgresql://user:password@host:5432/dbname` (SQLAlchemy needs a driver suffix like `postgresql+psycopg://`; `dj-database-url` converts the URL for Django). Percent-encode special characters in the password.

## 3. Production Application Servers: gunicorn and uvicorn

Never run `flask run`, `manage.py runserver` or `uvicorn --reload` in production: they are single-process, unhardened development servers.

| App type | Interface | Production server |
|---|---|---|
| Django (sync), Flask | WSGI | `gunicorn myproj.wsgi:application` |
| FastAPI, Starlette, async Django | ASGI | `uvicorn app.main:app` or `gunicorn -k uvicorn_worker.UvicornWorker app.main:app` |

```bash
# WSGI app
gunicorn myproj.wsgi:application \
  --bind 0.0.0.0:8000 --workers 4 --timeout 30 --graceful-timeout 30 \
  --max-requests 1000 --max-requests-jitter 100 \
  --access-logfile - --error-logfile -

# ASGI app, uvicorn directly (its own multi-process supervisor)
uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4 \
  --proxy-headers --forwarded-allow-ips="*"

# ASGI app, gunicorn managing uvicorn workers (richer process management; requires: pip install uvicorn-worker)
gunicorn app.main:app -k uvicorn_worker.UvicornWorker --workers 4 --bind 0.0.0.0:8000
```

Module path for the Uvicorn worker class: the standalone `uvicorn-worker` package provides `uvicorn_worker.UvicornWorker` (the older `uvicorn.workers.UvicornWorker` shipped with uvicorn is deprecated in recent versions); check the version you install.

A `gunicorn.conf.py` keeps settings out of the command line:

```python
# gunicorn.conf.py
import multiprocessing, os

bind = f"0.0.0.0:{os.environ.get('PORT', '8000')}"
workers = int(os.environ.get("WEB_CONCURRENCY", multiprocessing.cpu_count() * 2 + 1))
worker_tmp_dir = "/dev/shm"          # avoids heartbeat file I/O stalls in containers
timeout = 30
graceful_timeout = 30
keepalive = 5
max_requests = 1000
max_requests_jitter = 100
accesslog = "-"
errorlog = "-"
```

Key points:

- Workers: sync apps about `2 x cores + 1`; async apps about one per core (details in file 26). In containers, `cpu_count()` reports host cores, not the container's CPU limit, so set `WEB_CONCURRENCY` explicitly.
- `--proxy-headers` / `forwarded-allow-ips` make the app honour `X-Forwarded-For/Proto` from the reverse proxy; restrict the allowed IPs to your proxy when possible.
- `--max-requests` recycles workers to contain slow memory leaks; jitter prevents all restarting at once.
- On `SIGTERM` gunicorn finishes in-flight requests within `graceful-timeout`; make sure your platform's stop timeout is at least that long.
- PORT: PaaS platforms inject a `PORT` variable; bind to it.
- Other ASGI servers: Hypercorn (HTTP/2, HTTP/3), Granian (Rust), Daphne (Channels).

## 4. A First Dockerfile for a Python App

Docker packages your app and its dependencies into an **image**; a running instance is a **container**. A minimal working Dockerfile for a FastAPI app (unverified locally):

```dockerfile
FROM python:3.13-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

```bash
docker build -t myapp:dev .
docker run --rm -p 8000:8000 --env-file .env myapp:dev
```

Why the order matters: Docker caches each layer. `requirements.txt` is copied and installed **before** the source code, so editing code does not invalidate the (slow) dependency layer. Always add a `.dockerignore`:

```
.git
.venv
__pycache__/
*.pyc
.env
.env.*
node_modules
tests/
.pytest_cache
.mypy_cache
.ruff_cache
Dockerfile
docker-compose*.yml
```

Without it, secrets, the virtualenv and git history get sent in the build context and bake into layers.

Useful environment variables for Python in containers:

| Variable | Effect |
|---|---|
| `PYTHONDONTWRITEBYTECODE=1` | No `.pyc` files written (smaller image, no useless writes) |
| `PYTHONUNBUFFERED=1` | stdout/stderr are not buffered so logs appear immediately |
| `PIP_NO_CACHE_DIR=1`, `PIP_DISABLE_PIP_VERSION_CHECK=1` | Smaller layers, less noise |
| `PYTHONFAULTHANDLER=1` | Dump tracebacks on fatal signals |

## 5. Production Dockerfile: Slim, Multi-Stage, Non-Root and uv

Goals: small image, fast rebuilds, reproducible dependencies, no build tools or secrets in the final image, non-root runtime, proper signal handling.

Base image choices:

| Image | Size | Notes |
|---|---|---|
| `python:3.13` | ~1 GB | Full Debian with compilers; avoid for runtime |
| `python:3.13-slim` | ~120 MB | Debian slim; the best general default (glibc, wheels just work) |
| `python:3.13-alpine` | ~50 MB | musl libc: many binary wheels (numpy, psycopg, cryptography) are unavailable or slow to compile; usually not worth it |
| Distroless / Chainguard Python | Small | Minimal attack surface; harder to debug |

Pin by version tag (and optionally by digest) rather than `latest`.

### Multi-stage with uv (unverified locally)

[uv](https://docs.astral.sh/uv/) is a fast Python package/project manager. The builder stage installs dependencies from the lock file into a virtualenv; the runtime stage copies only that venv and the code.

```dockerfile
# syntax=docker/dockerfile:1.7

# ---------- builder ----------
FROM python:3.13-slim AS builder

COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

ENV UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy \
    UV_PYTHON_DOWNLOADS=never

WORKDIR /app

# 1) dependencies only (cached until pyproject/uv.lock change)
RUN --mount=type=cache,target=/root/.cache/uv \
    --mount=type=bind,source=uv.lock,target=uv.lock \
    --mount=type=bind,source=pyproject.toml,target=pyproject.toml \
    uv sync --frozen --no-install-project --no-dev

# 2) project code
COPY . /app
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --no-dev

# ---------- runtime ----------
FROM python:3.13-slim AS runtime

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/app/.venv/bin:$PATH"

RUN groupadd --system --gid 10001 app \
 && useradd  --system --uid 10001 --gid app --home-dir /app --shell /usr/sbin/nologin app

WORKDIR /app
COPY --from=builder --chown=app:app /app /app

USER app
EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=3s --start-period=20s --retries=3 \
  CMD python -c "import urllib.request,sys; sys.exit(0 if urllib.request.urlopen('http://127.0.0.1:8000/healthz', timeout=2).status == 200 else 1)"

CMD ["gunicorn", "app.main:app", "-k", "uvicorn_worker.UvicornWorker", "--bind", "0.0.0.0:8000", "--workers", "2"]
```

What each part does:

- `uv sync --frozen`: install exactly what `uv.lock` pins, failing if the lock is out of date; `--no-dev` skips test/lint tools; `--no-install-project` in the first step caches the dependency layer separately from your code.
- `--mount=type=cache` (BuildKit): persists the uv download cache between builds without leaving it in the image layer.
- Multi-stage: compilers and build headers (if needed for some wheels) stay in the builder; the runtime image has only the venv and code.
- **Non-root user** with a fixed numeric UID: limits damage from a container breakout or app compromise, and Kubernetes policies (`runAsNonRoot`) can verify numeric IDs.
- **Exec-form `CMD`** (a JSON array) makes gunicorn PID 1 so it receives `SIGTERM` directly for graceful shutdown. The shell form (`CMD gunicorn ...`) wraps it in `/bin/sh -c` and may swallow signals. If your app spawns children, add `--init` to `docker run` (or `init: true` in compose) or use `tini`.
- `HEALTHCHECK` lets Docker/compose mark the container healthy; orchestrators like Kubernetes use their own probes instead.

### Same with plain pip (no uv)

```dockerfile
FROM python:3.13-slim AS builder
ENV PIP_NO_CACHE_DIR=1 PIP_DISABLE_PIP_VERSION_CHECK=1
WORKDIR /build
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY requirements.txt .
RUN pip install -r requirements.txt

FROM python:3.13-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 PATH="/opt/venv/bin:$PATH"
RUN useradd --system --uid 10001 --create-home app
COPY --from=builder /opt/venv /opt/venv
WORKDIR /app
COPY --chown=app:app . .
USER app
CMD ["gunicorn", "myproj.wsgi:application", "--bind", "0.0.0.0:8000"]
```

For reproducible installs generate `requirements.txt` with hashes (`uv pip compile --generate-hashes`, `pip-compile --generate-hashes`) and install with `--require-hashes`.

### System libraries and extras

Packages needing native libs (psycopg2 from source, Pillow codecs, WeasyPrint's Pango) need `apt-get`:

```dockerfile
RUN apt-get update \
 && apt-get install -y --no-install-recommends libpq5 \
 && rm -rf /var/lib/apt/lists/*
```

Install `libpq5` in the runtime stage and `libpq-dev gcc` only in the builder; or use `psycopg[binary]` to avoid it. Combine `apt-get update` and install in one `RUN` and clean the lists to keep layers small.

### Image hygiene

- Keep the image immutable: one image built once, promoted through environments, tagged with the git SHA (`myapp:3f9a1c2`), not only `latest`.
- Scan images (`docker scout`, `trivy image myapp:tag`) in CI and rebuild regularly for base-image patches.
- Sign and generate SBOMs (`cosign`, `docker buildx build --sbom=true --provenance=true`) in mature pipelines.
- `docker image ls` / `docker history` and tools like `dive` show what makes layers large.

## 6. Docker Compose: App, Postgres and Redis

Compose describes a multi-container stack in one YAML file for local development and simple single-host deployments. The file below is structurally validated with `docker compose config` in the verification step.

```yaml
# compose.yaml
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?set POSTGRES_PASSWORD}
      POSTGRES_DB: app
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 10
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redisdata:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 10
    restart: unless-stopped

  migrate:
    build: .
    command: ["alembic", "upgrade", "head"]
    environment: &appenv
      DATABASE_URL: postgresql+psycopg://app:${POSTGRES_PASSWORD}@db:5432/app
      REDIS_URL: redis://redis:6379/0
      SECRET_KEY: ${SECRET_KEY:?set SECRET_KEY}
    depends_on:
      db:
        condition: service_healthy
    restart: "no"

  web:
    build: .
    ports:
      - "8000:8000"
    environment: *appenv
    depends_on:
      migrate:
        condition: service_completed_successfully
      redis:
        condition: service_healthy
    restart: unless-stopped

  worker:
    build: .
    command: ["celery", "-A", "app.celery_app", "worker", "--loglevel=INFO", "--concurrency=2"]
    environment: *appenv
    depends_on:
      migrate:
        condition: service_completed_successfully
      redis:
        condition: service_healthy
    restart: unless-stopped

volumes:
  pgdata:
  redisdata:
```

Run it:

```bash
cp .env.example .env          # POSTGRES_PASSWORD=..., SECRET_KEY=...
docker compose up --build -d
docker compose logs -f web
docker compose exec web python -c "print('inside the container')"
docker compose down            # keep volumes
docker compose down -v         # also delete data volumes (destructive)
```

Concepts:

- **Service discovery**: containers on the same compose network reach each other by service name (`db`, `redis`), so the DB host is `db`, not `localhost` (inside the `web` container `localhost` is the container itself).
- **`depends_on` with conditions**: plain `depends_on` only orders startup; `condition: service_healthy` waits for the healthcheck; `service_completed_successfully` waits for a one-shot job (migration) to exit 0.
- **Volumes**: named volumes (`pgdata`) persist data across container recreation. Without one, the database is lost when the container is removed.
- **Variable substitution**: `${VAR:?message}` makes compose fail with a clear message when the variable is missing. Compose reads `.env` in the project directory automatically.
- **YAML anchors** (`&appenv`, `*appenv`) share the environment block.
- Publishing `ports:` exposes a service on the host; leave DB and Redis **without** `ports` in production so only the compose network can reach them.
- Development override file `compose.override.yaml` (loaded automatically) can add bind mounts and reload:

```yaml
# compose.override.yaml (dev only)
services:
  web:
    command: ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
    volumes:
      - ./app:/app/app
    ports:
      - "8000:8000"
```

- Production uses an explicit file: `docker compose -f compose.yaml -f compose.prod.yaml up -d`.
- Compose is fine for a single VPS. For multiple hosts, autoscaling and rolling deploys, use a managed platform, ECS, Nomad or Kubernetes.

## 7. nginx Reverse Proxy

A reverse proxy sits in front of the Python server to terminate TLS, serve static files efficiently, buffer slow clients, limit request sizes, route paths, compress, and cache. gunicorn is not designed to face the raw internet directly.

```nginx
# /etc/nginx/conf.d/app.conf (unverified locally)
upstream app_backend {
    server web:8000;                 # compose service name; use 127.0.0.1:8000 on a VPS
    keepalive 32;
}

server {
    listen 80;
    server_name example.com www.example.com;
    return 301 https://example.com$request_uri;
}

server {
    listen 443 ssl;
    http2 on;
    server_name example.com;

    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Content-Type-Options nosniff always;

    client_max_body_size 10m;        # reject big uploads at the proxy (default is only 1m)

    location /static/ {
        alias /srv/app/staticfiles/;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    location / {
        proxy_pass http://app_backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";                 # needed for upstream keepalive
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 60s;
    }

    location /ws/ {                                     # WebSockets
        proxy_pass http://app_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade    $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host       $host;
        proxy_read_timeout 3600s;
    }

    location /events/ {                                 # Server-Sent Events
        proxy_pass http://app_backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_buffering off;
        proxy_read_timeout 3600s;
    }
}
```

Notes:

- The app must trust the forwarded headers (`X-Forwarded-Proto`) so it knows requests were HTTPS: Django `SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")`, uvicorn `--proxy-headers`, gunicorn `--forwarded-allow-ips`. Without this you get redirect loops and `http://` links on HTTPS pages.
- Test config before reload: `nginx -t`; reload without downtime with `nginx -s reload`.
- Rate limiting at the proxy: `limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;` plus `limit_req zone=api burst=20 nodelay;`.
- A Python-only deployment can skip nginx if a platform load balancer already terminates TLS (Render, Fly.io, Cloud Run), though a proxy remains useful for static files and buffering slow clients when you manage your own server.

## 8. HTTPS with Caddy and Let's Encrypt

Browsers and APIs require HTTPS. **Let's Encrypt** issues free certificates automatically via the ACME protocol (valid 90 days, renewed automatically). Two common ways:

### Caddy (simplest: automatic HTTPS)

Caddy obtains and renews certificates itself, redirects HTTP to HTTPS and enables HTTP/2 and HTTP/3 with zero TLS config (unverified locally):

```
# Caddyfile
example.com {
    encode gzip zstd

    handle /static/* {
        root * /srv/app
        file_server
    }

    reverse_proxy web:8000
}
```

```yaml
# added to compose.yaml
  caddy:
    image: caddy:2
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data           # certificates live here: persist them or you hit rate limits
      - caddy_config:/config
    depends_on:
      - web
    restart: unless-stopped
```

Requirements: DNS `A`/`AAAA` records for the domain point at the server, and ports 80 and 443 are reachable (ACME HTTP challenge). Add `volumes: caddy_data:` and `caddy_config:` at the top level. Test with Let's Encrypt's staging CA first to avoid rate limits.

### nginx + certbot

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d example.com -d www.example.com     # edits nginx config, installs the cert
sudo certbot renew --dry-run                                # verify automatic renewal works
```

Certbot installs a systemd timer or cron that renews certs about 30 days before expiry, and reload hooks can restart nginx. Wildcard certificates require the DNS challenge.

### Platforms

Render, Railway, Fly.io, Heroku-style PaaS, Cloud Run and load balancers (ALB with ACM) provision TLS certificates for custom domains for you: you set a DNS record and the platform handles issuance.

After enabling HTTPS: redirect HTTP, enable HSTS, set `Secure` cookies, `SECURE_SSL_REDIRECT` (Django), and verify with `curl -I https://example.com` and an SSL Labs test.

## 9. Database Migrations on Deploy

Schema changes must be applied in step with the code. Tools: Alembic (SQLAlchemy), Django migrations (`manage.py migrate`).

Strategies:

| Strategy | How | Notes |
|---|---|---|
| Release/one-off job | CI/CD or platform release phase runs `alembic upgrade head` once before new instances take traffic | Recommended; Heroku `release:` process, Render "pre-deploy command", ECS one-off task, Kubernetes Job or Helm hook, compose `migrate` service (section 6) |
| Entrypoint on start | Container runs migrations then starts the server | Simple but racy with several replicas starting at once (use an advisory lock) and slows startup |
| Manual | An operator runs it | Error-prone |

Backward-compatible migrations are the key to zero downtime (see section 12): during a rolling deploy, old and new code run **simultaneously against the new schema**, so use the **expand, migrate, contract** pattern:

```
1. Expand:   add new nullable column / new table (old code ignores it)
2. Deploy:   new code writes both (or new) and reads the new column
3. Backfill: copy data in batches (not one giant UPDATE)
4. Contract: later release removes the old column once nothing uses it
```

Dangerous operations on large tables: adding a column with a volatile default (older PostgreSQL rewrote the table), `NOT NULL` without a default on existing rows, creating an index without `CONCURRENTLY` (locks writes), renaming or dropping a column still used by the old version, long transactions holding locks. Set `lock_timeout` and `statement_timeout` for migrations so a blocked migration fails fast rather than stalling traffic.

```python
# Alembic: create an index without blocking writes (PostgreSQL)
from alembic import op

def upgrade():
    with op.get_context().autocommit_block():
        op.create_index("ix_orders_user_id", "orders", ["user_id"],
                        postgresql_concurrently=True, if_not_exists=True)
```

Other practices: test migrations on a copy of production data; keep migrations small and reviewed; commit them with the code; never edit an already-applied migration; take a backup (or snapshot) before risky ones; rollbacks of data migrations are often impossible, so prefer forward fixes. Django: `python manage.py migrate --noinput`, plus `makemigrations --check --dry-run` in CI to catch missing migrations.

## 10. Static Files and WhiteNoise

Django's `collectstatic` gathers static files from all apps into `STATIC_ROOT`. Something must serve them: nginx, a CDN/object storage, or **WhiteNoise** straight from the Python process (good for PaaS where you have no nginx).

```bash
pip install whitenoise
```

```python
# settings.py (unverified locally)
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "whitenoise.middleware.WhiteNoiseMiddleware",     # directly after SecurityMiddleware
    # ...
]
STATIC_URL = "static/"
STATIC_ROOT = BASE_DIR / "staticfiles"
STORAGES = {
    "default": {"BACKEND": "django.core.files.storage.FileSystemStorage"},
    "staticfiles": {"BACKEND": "whitenoise.storage.CompressedManifestStaticFilesStorage"},
}
```

`CompressedManifestStaticFilesStorage` gzip/brotli-compresses files and appends content hashes (`app.3f9a1c.css`), allowing far-future `Cache-Control` headers. Run `collectstatic` at **build time** in the Dockerfile (needs dummy env values for settings) or in the release step:

```dockerfile
RUN SECRET_KEY=build-only DATABASE_URL=sqlite:///tmp.db python manage.py collectstatic --noinput
```

For FastAPI, `StaticFiles` serves a directory, but production setups prefer nginx/CDN for static assets. Put a CDN (CloudFront, Cloudflare) in front of WhiteNoise for heavy traffic. **User-uploaded media** must not live in the container filesystem (ephemeral): use S3-compatible storage (`django-storages`), as covered in file 24.

## 11. Hosting Options

| Option | Model | Strengths | Trade-offs |
|---|---|---|---|
| **VPS** (Hetzner, DigitalOcean, Linode, EC2) | You manage a Linux server; Docker Compose or systemd | Cheapest, full control, predictable | You own patching, TLS, backups, monitoring, scaling |
| **Render** | PaaS: connect GitHub; web services, workers, cron, managed Postgres/Redis | Simple, TLS and deploys from git automatic, pre-deploy command for migrations | Cost grows; less control; cold starts on free tier |
| **Railway** | PaaS with usage-based pricing and templates | Very fast to start, easy databases | Pricing vigilance at scale |
| **Fly.io** | Run containers close to users in microVMs; `fly deploy` | Multi-region, good for Docker apps, `release_command` for migrations | More operational concepts (volumes, regions) |
| **Heroku-style PaaS** (Heroku, Dokku, CapRover, Coolify) | `Procfile`: `web: gunicorn ...`, `release: python manage.py migrate` | Mature workflow, buildpacks | Heroku cost; self-hosted ones need a server |
| **AWS ECS/Fargate** | Managed containers, ALB, RDS, ElastiCache, task roles | Scales, deep AWS integration, no servers | Setup complexity (VPC, IAM, ALB, task definitions) |
| **AWS Lambda** (+ API Gateway/Function URL; Mangum for ASGI) | Serverless functions | Scale to zero, pay per request | Cold starts, 15-minute limit, connection management (use RDS Proxy), packaging limits |
| **AWS App Runner / Elastic Beanstalk / Lightsail** | Simpler AWS options | Less setup than ECS | Fewer features / aging (Beanstalk) |
| **Azure** (App Service, Container Apps, Functions) | Managed web apps and containers | Good for Microsoft shops, Entra ID integration | Azure-specific concepts |
| **GCP Cloud Run** | Serverless containers: any container listening on `$PORT`, autoscale to zero | Very simple container deploys, per-request billing, revisions with traffic splitting | Stateless only, cold starts, connection limits to DB (use Cloud SQL connector/pooler) |
| **Kubernetes** (EKS, GKE, AKS) | Orchestrate containers at scale | Flexible, ecosystem | Operational overhead; overkill for small apps |

Heroku-style files:

```
# Procfile
web: gunicorn myproj.wsgi:application --bind 0.0.0.0:$PORT --workers ${WEB_CONCURRENCY:-3}
worker: celery -A myproj worker --loglevel=INFO
release: python manage.py migrate --noinput
```

Fly.io (`fly.toml`, abridged):

```toml
app = "myapp"
primary_region = "ams"

[deploy]
  release_command = "alembic upgrade head"

[http_service]
  internal_port = 8000
  force_https = true
  auto_stop_machines = "stop"
  auto_start_machines = true
  min_machines_running = 1

  [[http_service.checks]]
    path = "/healthz"
    interval = "15s"
    timeout = "2s"
```

Cloud Run deploy:

```bash
gcloud run deploy myapp --source . --region europe-west1 \
  --set-env-vars ENV=production --set-secrets DATABASE_URL=db-url:latest \
  --min-instances 1 --max-instances 10 --allow-unauthenticated
```

Lambda for FastAPI (adapter; unverified locally):

```python
from mangum import Mangum
from app.main import app
handler = Mangum(app, lifespan="off")
```

Choosing: start with a PaaS (Render/Railway/Fly/Cloud Run) for the least operational work; a single VPS with Compose and Caddy is the cheapest for side projects and small teams that accept ops duty; ECS/Cloud Run/Kubernetes when you need scaling, compliance, or tight cloud integration. Always use a **managed database** with backups unless you are prepared to operate PostgreSQL. Keep the container the unit of deployment so you can move between these options.

## 12. Zero-Downtime Deploys and Rollbacks

Deployment strategies:

| Strategy | How | Notes |
|---|---|---|
| **Rolling** | Replace instances gradually; load balancer only routes to ready ones | Default in Kubernetes/ECS; old and new versions coexist (so compatible schema and APIs are mandatory) |
| **Blue/green** | Run a full new environment (green), switch traffic at once, keep blue for rollback | Fast rollback; double capacity during switch |
| **Canary** | Send 1 to 10% of traffic to the new version, watch metrics, then expand | Catches problems with limited blast radius |
| **Recreate** | Stop old, start new | Causes downtime; fine for dev |

What makes it work:

1. **Readiness checks** so traffic is not sent to an instance until it is warm (file 26, section 16).
2. **Graceful shutdown**: on `SIGTERM` stop accepting new connections, finish in-flight requests (`graceful-timeout`), drain; ensure the platform terminationGracePeriod/stop timeout is longer. Long WebSockets/SSE should be told to reconnect.
3. **Backward-compatible database changes** (expand, migrate, contract; section 9) and backward-compatible API changes (additive, versioned).
4. **Idempotent background jobs and tolerant task signatures**, since old workers and new code share the queue (file 24).
5. **Immutable, versioned images** so a rollback means "deploy the previous tag", not "rebuild".
6. Feature flags to decouple deploy from release and turn off a bad feature without redeploying.

Rollback procedure:

```bash
# Compose on a VPS: keep the previous tag
IMAGE_TAG=3f9a1c2 docker compose up -d web worker        # roll back = redeploy old tag

# Kubernetes
kubectl rollout undo deployment/web
# Cloud Run
gcloud run services update-traffic myapp --to-revisions=myapp-00042-abc=100
# Fly.io
fly releases && fly deploy --image registry.fly.io/myapp:deployment-<previous>
```

Rollbacks fail if the new release already ran a destructive migration or wrote data in a new format. Hence: never drop columns in the same release that stops using them; deploy the code that no longer needs the column first; keep migrations reversible where practical; and take a backup before risky releases. After deploy run **smoke tests** (hit `/healthz` and a couple of key endpoints) and **automatically roll back** if error rate or latency alarms trip.

Compose on a single VPS can get near zero downtime with a second replica behind Caddy/nginx (`docker compose up -d --scale web=2 --no-recreate`, then replace one at a time), or tools like Kamal that automate rolling container deploys over SSH with a proxy.

## 13. GitHub Actions CI: Lint, Test, Build

Continuous integration runs on every push/PR to catch problems before merge: lint, type check, tests with real services, security scans, and build.

```yaml
# .github/workflows/ci.yml (unverified locally)
name: CI

on:
  push:
    branches: [main]
  pull_request:

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 15

    services:
      postgres:
        image: postgres:17
        env:
          POSTGRES_USER: app
          POSTGRES_PASSWORD: test-only-password
          POSTGRES_DB: app_test
        ports: ["5432:5432"]
        options: >-
          --health-cmd "pg_isready -U app -d app_test"
          --health-interval 5s --health-timeout 5s --health-retries 10
      redis:
        image: redis:7
        ports: ["6379:6379"]
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 5s --health-timeout 5s --health-retries 10

    env:
      DATABASE_URL: postgresql+psycopg://app:test-only-password@localhost:5432/app_test
      REDIS_URL: redis://localhost:6379/0
      SECRET_KEY: ci-only-not-a-real-secret

    strategy:
      matrix:
        python-version: ["3.12", "3.13"]

    steps:
      - uses: actions/checkout@v4

      - uses: astral-sh/setup-uv@v5
        with:
          enable-cache: true

      - name: Install Python and dependencies
        run: |
          uv python install ${{ matrix.python-version }}
          uv sync --frozen --python ${{ matrix.python-version }}

      - name: Lint and format check
        run: |
          uv run ruff check .
          uv run ruff format --check .

      - name: Type check
        run: uv run mypy app

      - name: Migrations apply cleanly
        run: uv run alembic upgrade head

      - name: Tests
        run: uv run pytest -q --cov=app --cov-report=xml --cov-fail-under=80

      - name: Dependency and code security scan
        run: |
          uv run pip-audit
          uv run bandit -q -r app

      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: coverage-${{ matrix.python-version }}
          path: coverage.xml
```

Concepts:

- `services:` starts real PostgreSQL and Redis containers for the job, so tests run against the same engine as production (not SQLite). Health options make the job wait until they are ready.
- `concurrency` cancels superseded runs on the same branch.
- `permissions: contents: read` applies least privilege to the automatic `GITHUB_TOKEN`; grant more only to jobs that need it.
- `matrix` tests multiple Python versions in parallel.
- Cache dependencies (`setup-uv` cache, or `actions/setup-python` with `cache: pip`) to speed up runs.
- Use `uv sync --frozen` (or `pip install -r requirements.txt` with pinned versions) so CI installs exactly the locked versions.
- Keep CI fast (target under 10 minutes): run unit tests first, split slow suites, use `pytest-xdist` (`-n auto`) for parallelism.
- Pin third-party actions to a full commit SHA for supply-chain safety (tags can move), and let Dependabot update them.
- Docker build check (optional job) ensures the Dockerfile still builds on every PR:

```yaml
  docker-build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/build-push-action@v6
        with:
          context: .
          push: false
          tags: myapp:ci
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

Add a Postgres-backed test database fixture in your tests (for example a `conftest.py` that reads `DATABASE_URL`, creates tables or runs migrations, and wraps each test in a rolled-back transaction); see file 14 for pytest patterns.

## 14. GitHub Actions CD: Push Image and Deploy

Continuous delivery builds the image once on merge to `main`, pushes it to a registry (GitHub Container Registry, Docker Hub, ECR, GCR/Artifact Registry), then deploys that exact image.

```yaml
# .github/workflows/deploy.yml (unverified locally)
name: Deploy

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  packages: write
  id-token: write         # for OIDC to a cloud provider (no long-lived cloud keys)

env:
  IMAGE: ghcr.io/${{ github.repository }}

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      tag: ${{ steps.meta.outputs.version }}
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.IMAGE }}
          tags: |
            type=sha,format=long
            type=raw,value=latest
      - uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment: production          # enables required reviewers and environment-scoped secrets
    steps:
      - name: Deploy over SSH to a VPS running compose
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.DEPLOY_HOST }}
          username: ${{ secrets.DEPLOY_USER }}
          key: ${{ secrets.DEPLOY_SSH_KEY }}
          script: |
            cd /srv/myapp
            export IMAGE_TAG=sha-${{ github.sha }}
            docker compose pull
            docker compose run --rm migrate
            docker compose up -d --remove-orphans web worker
            curl -fsS https://example.com/healthz
```

Alternatives to the SSH step, by platform:

```yaml
      # Cloud Run via OIDC (no stored key)
      - uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: ${{ vars.WIF_PROVIDER }}
          service_account: ${{ vars.DEPLOY_SA }}
      - uses: google-github-actions/deploy-cloudrun@v2
        with:
          service: myapp
          image: us-docker.pkg.dev/${{ vars.GCP_PROJECT }}/myapp/app:${{ github.sha }}

      # Fly.io
      - uses: superfly/flyctl-actions/setup-flyctl@master
      - run: flyctl deploy --remote-only
        env:
          FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}

      # Render: trigger a deploy hook
      - run: curl -fsS -X POST "${{ secrets.RENDER_DEPLOY_HOOK_URL }}"
```

Pipeline design:

```
PR:        lint -> type check -> tests -> scans -> docker build (no push)
merge:     build image -> push (tag = git SHA) -> deploy staging -> smoke test
promote:   manual approval (environment protection) -> deploy production -> smoke test -> auto-rollback on failure
```

Practices: deploy **the image that was tested** (tagged by SHA), never rebuild per environment; require passing CI and reviews on `main` (branch protection); use GitHub **Environments** for approvals and scoped secrets; prefer **OIDC federation** to clouds instead of long-lived keys; run deploys serially (`concurrency: production`) so two deploys cannot race; keep a record of what version is live (image tag exposed at `/version` or a `release` label in Sentry).

## 15. Secrets Management in Delivery

| Layer | Practice |
|---|---|
| Git | No secrets in the repo; `.env` ignored; secret scanning (GitHub push protection, `gitleaks`) |
| CI | GitHub Actions **secrets** (repo/environment/org), masked in logs; never `echo` them; pass via `env:`; forks' PRs do not receive secrets |
| Cloud auth from CI | OIDC federation (AWS `aws-actions/configure-aws-credentials` with a role, GCP workload identity) instead of access keys |
| Build | Do not pass secrets with `ARG`/`ENV` (they persist in image history). Use BuildKit secrets: `RUN --mount=type=secret,id=pip_token ...` and `docker build --secret id=pip_token,src=./token.txt` |
| Runtime | Platform secret stores (Render env groups, Fly `fly secrets set`, Cloud Run `--set-secrets` from Secret Manager, ECS task definition `secrets` from AWS Secrets Manager/SSM, Kubernetes Secrets with encryption at rest or External Secrets Operator) |
| Compose on a VPS | `.env` file with `chmod 600` owned by the deploy user, or Docker secrets (`secrets:` mounted at `/run/secrets/...`) |
| Rotation | Document and rehearse rotating DB passwords, `SECRET_KEY` (Django: `SECRET_KEY_FALLBACKS` for graceful rotation), JWT signing keys (publish new key id, keep old for verification), API keys |
| Access | Least privilege and separate credentials per environment; developers do not need production secrets |

If a secret leaks: revoke and rotate immediately, then purge history if desired; assume it is compromised regardless.

Reading mounted secret files in the app:

```python
from pathlib import Path

def secret(name: str, default: str | None = None) -> str | None:
    p = Path("/run/secrets") / name
    return p.read_text().strip() if p.exists() else os.environ.get(name.upper(), default)
```

(`pydantic-settings` supports this with `secrets_dir="/run/secrets"`.)

## 16. Logging and Monitoring in Production

### Logging

- Log to **stdout/stderr** in a structured format (JSON); the platform collects it (Docker logging driver, CloudWatch, Cloud Logging, Loki, Datadog, Papertrail). Do not write log files inside containers.
- Include timestamp, level, logger, message, request id/trace id, user id (not PII), and duration for requests.
- Configure gunicorn/uvicorn access logs to stdout; set application log level through `LOG_LEVEL`.
- Never log secrets, tokens, full request bodies or personal data.

```python
# stdlib JSON logging via dictConfig (unverified locally; pip install python-json-logger)
import logging.config, os

logging.config.dictConfig({
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {"json": {"()": "pythonjsonlogger.json.JsonFormatter",
                            "format": "%(asctime)s %(levelname)s %(name)s %(message)s"}},
    "handlers": {"stdout": {"class": "logging.StreamHandler", "formatter": "json", "stream": "ext://sys.stdout"}},
    "root": {"level": os.environ.get("LOG_LEVEL", "INFO"), "handlers": ["stdout"]},
})
```

(The formatter's import path differs between python-json-logger versions, `pythonjsonlogger.jsonlogger.JsonFormatter` in older ones; check the version you install.) `structlog` is a popular alternative with contextual binding (`bind(request_id=...)`).

Docker log rotation matters on a VPS or the disk fills:

```yaml
services:
  web:
    logging:
      driver: json-file
      options: { max-size: "10m", max-file: "5" }
```

### Monitoring and alerting

Layers to monitor, with the tools introduced in file 26:

| Layer | What | Tool |
|---|---|---|
| Uptime | External probe of `/healthz` and a key user flow | UptimeRobot, Better Stack, Pingdom, cloud monitors |
| Errors | Unhandled exceptions with context and release | Sentry |
| Metrics | Request rate, error rate, latency percentiles, queue depth, DB connections, CPU/memory | Prometheus + Grafana, Datadog, CloudWatch |
| Traces | Slow requests broken down by DB/HTTP calls | OpenTelemetry + Jaeger/Tempo/vendor |
| Infrastructure | Disk, memory, container restarts, certificate expiry | node_exporter, cAdvisor, cloud agents |
| Jobs | Failed/dead tasks, stuck queues, beat heartbeat | Flower, queue metrics, "dead man's switch" (Healthchecks.io) |
| Business | Signups, payments, key conversions | Product analytics, custom metrics |

Alert on user-visible symptoms (error rate above threshold, p95 latency, failing health, queue age) with routing to on-call and a runbook link; avoid noisy alerts. Tag Sentry events and metrics with the deployed release (git SHA) to correlate spikes with deploys. Retain logs long enough for incident analysis and compliance, and set cost limits.

## 17. Backups and Disaster Recovery

A backup you have never restored is a hope, not a backup.

| Data | Approach |
|---|---|
| PostgreSQL | Managed service automated backups + point-in-time recovery (RDS, Cloud SQL, Neon, Supabase); for self-hosted: base backups + WAL archiving (pgBackRest, WAL-G) |
| Logical dumps | `pg_dump` for portability and per-database restore |
| Redis | Mostly a cache: persistence optional; if it holds a queue or sessions you need to keep, enable AOF/RDB and understand loss windows |
| Object storage | Versioning + cross-region replication; lifecycle rules |
| Config and infra | In git (infrastructure as code); secrets in a secret manager with documented recovery |
| Images | Registry retention; reproducible builds |

Simple scheduled dump to object storage (unverified locally):

```bash
#!/usr/bin/env bash
set -euo pipefail
STAMP=$(date -u +%Y%m%dT%H%M%SZ)
docker compose exec -T db pg_dump -U app -Fc app > /tmp/app-$STAMP.dump
aws s3 cp /tmp/app-$STAMP.dump s3://myapp-backups/postgres/app-$STAMP.dump --sse AES256
rm /tmp/app-$STAMP.dump
```

```
# crontab -e
15 2 * * *  /srv/myapp/scripts/backup.sh >> /var/log/backup.log 2>&1
```

Restore test:

```bash
createdb app_restore
pg_restore --no-owner -d app_restore app-20250101T021500Z.dump
psql app_restore -c "SELECT count(*) FROM users;"
```

Guidelines:

- Define **RPO** (how much data you can lose, e.g. 5 minutes) and **RTO** (how long you can be down, e.g. 1 hour); they drive the backup frequency and design.
- Follow the 3-2-1 idea: 3 copies, 2 media/accounts, 1 offsite; keep backups in a **different account/region** so one compromise does not delete everything; enable object lock/immutability against ransomware.
- **Encrypt** backups; restrict access; monitor that backups ran (dead man's switch alerts when one is missing).
- **Rehearse restores regularly** and time them; document the runbook.
- Volumes on a VPS are not backups. Snapshots help but are not point-in-time consistent without care.
- Remember compliance: deletion requests (GDPR) versus backup retention.

## 18. Production Checklist

Application and config
- [ ] `DEBUG` off; `ALLOWED_HOSTS`/CORS/CSRF trusted origins set explicitly; `manage.py check --deploy` clean
- [ ] All config from environment variables; app fails fast on missing config; no secrets in the repo or image
- [ ] Production server (gunicorn/uvicorn), workers sized, `--max-requests` set, behind a reverse proxy or platform LB
- [ ] Forwarded headers trusted correctly; HTTPS enforced, HSTS enabled, secure cookies
- [ ] Rate limiting, request size limits and timeouts at proxy and app; outbound calls have timeouts
- [ ] Security headers set; dependencies audited (`pip-audit`); see file 23

Docker and build
- [ ] Slim base image pinned by version, multi-stage, non-root user, exec-form `CMD`, `.dockerignore`
- [ ] Lock file used (`uv sync --frozen` or hashed requirements); image tagged by git SHA; scanned for CVEs
- [ ] Health endpoints (`/healthz` liveness, `/readyz` readiness) wired to the platform

Data
- [ ] Managed or properly operated PostgreSQL; connection pooling sized below `max_connections`
- [ ] Migrations run as a release step, backward compatible (expand, migrate, contract)
- [ ] Automated backups with tested restores; RPO/RTO defined
- [ ] User uploads in object storage; no state on container disks; sessions/cache in Redis

Delivery
- [ ] CI runs lint, types, tests on real Postgres/Redis, security scans; branch protection on `main`
- [ ] CD deploys the tested image, with approvals, smoke tests and a rehearsed rollback
- [ ] OIDC or scoped credentials for deploys; secrets in a secret manager and rotated

Operations
- [ ] JSON logs to stdout, centralised; no secrets/PII in logs; log rotation if on a VPS
- [ ] Sentry (or equivalent) with release tags; metrics and dashboards; alerts with runbooks; uptime monitor
- [ ] Background workers/beat deployed (one beat only), dead-letter handling, queue-depth alerts
- [ ] Graceful shutdown tested; zero-downtime deploy rehearsed; load test done on staging
- [ ] TLS certificate renewal monitored; DNS and domain renewals tracked
- [ ] Incident process and on-call, plus a documented disaster recovery runbook

## Quick Cheat Sheet

| Topic | Command / pattern |
|---|---|
| 12-factor | Config in env; stateless processes; logs to stdout; one image, many process types |
| Settings | `pydantic-settings` `BaseSettings`; `os.environ["KEY"]` fails fast; `.env` for dev only |
| WSGI prod | `gunicorn myproj.wsgi:application -w 4 --bind 0.0.0.0:8000 --max-requests 1000` |
| ASGI prod | `uvicorn app.main:app --workers 4 --proxy-headers` or gunicorn + `uvicorn_worker.UvicornWorker` |
| Dockerfile order | Base -> deps (cached) -> code; `.dockerignore`; `PYTHONUNBUFFERED=1` |
| Production image | `python:3.13-slim`, multi-stage, `uv sync --frozen --no-dev`, non-root `USER`, exec-form `CMD` |
| Build/run | `docker build -t app:sha .`; `docker run --rm -p 8000:8000 --env-file .env app:sha` |
| Compose | `services: db (volume, healthcheck), redis, migrate (one-shot), web, worker`; `depends_on: condition: service_healthy` |
| Compose commands | `docker compose up --build -d`, `logs -f`, `exec web sh`, `down` (`-v` deletes data) |
| Containers talk by name | `db:5432`, `redis:6379`, never `localhost` |
| nginx | `proxy_pass`, forwarded headers, `client_max_body_size`, `Upgrade` for WS, `proxy_buffering off` for SSE |
| HTTPS | Caddy automatic certs (persist `/data`), or nginx + certbot; HSTS after it works |
| Migrations | Release step (`alembic upgrade head` / `migrate --noinput`), backward compatible, `CONCURRENTLY` indexes |
| Static | `collectstatic` + WhiteNoise (`CompressedManifestStaticFilesStorage`) or CDN; media on S3 |
| Hosting | PaaS (Render, Railway, Fly) / Cloud Run / ECS / VPS+Compose / Lambda (Mangum) / Kubernetes |
| Deploy safety | Rolling/blue-green/canary, readiness probes, graceful `SIGTERM`, rollback = previous image tag |
| CI | Actions: checkout -> setup-uv -> lint (ruff) -> types (mypy) -> pytest with Postgres/Redis services -> pip-audit/bandit |
| CD | Build once, tag with SHA, push to registry, deploy same image, smoke test, environments + approvals, OIDC |
| Secrets | Never in git/image; CI secrets; BuildKit secret mounts; cloud secret managers; rotate |
| Logs | JSON to stdout; request id; rotate Docker logs; ship centrally |
| Backups | Automated + PITR, offsite and encrypted, test restores, define RPO/RTO |

## Practice Questions

**1. List five twelve-factor principles and show how each appears in a containerized FastAPI deployment.**

<details>
<summary>Answer</summary>

Config in the environment (`DATABASE_URL`, `SECRET_KEY` injected at runtime); backing services as attached resources (DB and Redis addressed by URL); stateless processes (sessions in Redis, uploads in S3); logs as streams (JSON to stdout collected by the platform); build/release/run separation (one immutable image tagged by SHA, released with config, run as `web`/`worker` process types); also port binding, disposability (graceful `SIGTERM`) and dev/prod parity (Postgres via compose locally).

</details>

**2. Why copy `requirements.txt` and install dependencies before copying the application code in a Dockerfile?**

<details>
<summary>Answer</summary>

Docker caches layers in order and invalidates a layer and all later ones when its inputs change. Dependencies change rarely and are slow to install; code changes constantly. Installing from the dependency file first means code edits reuse the cached dependency layer and rebuilds are fast.

</details>

**3. Give four concrete reasons a production Dockerfile uses multi-stage builds, a non-root user and exec-form `CMD`.**

<details>
<summary>Answer</summary>

Multi-stage: compilers and build caches stay out of the final image, making it smaller and with a smaller attack surface. Non-root user: limits what an attacker or a bug can do in the container and satisfies `runAsNonRoot` policies. Exec-form `CMD` (JSON array): the server becomes PID 1 and receives `SIGTERM` directly, enabling graceful shutdown, whereas the shell form wraps the process in `/bin/sh -c`. Also pin base tags, use `.dockerignore` so secrets and `.git` never enter the build context.

</details>

**4. In compose, your app container connects to `localhost:5432` and fails, though Postgres is running in another service. Why and how do you fix it, and how do you make the app wait until the database is ready?**

<details>
<summary>Answer</summary>

Each container has its own network namespace, so `localhost` inside the app container is the app container itself. Services on the compose network are reachable by service name: use `db:5432`. To wait for readiness, give the DB a `healthcheck` (`pg_isready`) and use `depends_on: db: condition: service_healthy` (and `service_completed_successfully` for a one-shot migration service), and keep retry logic in the app for resilience.

</details>

**5. Why is it wrong to bake `SECRET_KEY` into a Docker image with `ENV` or `COPY .env`, and what should you do instead?**

<details>
<summary>Answer</summary>

Image layers and history are readable by anyone who can pull the image, and secrets in images are hard to rotate and leak through registries and caches. Inject secrets at runtime via environment variables from the platform secret store (Cloud Run secrets, Fly secrets, ECS from Secrets Manager, Kubernetes Secrets, compose `.env` with strict permissions), and use BuildKit `--mount=type=secret` if a build step needs one.

</details>

**6. Explain the expand, migrate, contract pattern and why rolling deploys require it.**

<details>
<summary>Answer</summary>

During a rolling deploy the old and new code run at the same time against one database, so each schema version must work with both. Expand: add new nullable columns/tables (old code ignores them). Deploy new code that uses them and backfill data in batches. Contract: in a later release remove the old structures once no running version uses them. This avoids errors and enables rollbacks without data loss. Also use `CREATE INDEX CONCURRENTLY` and lock timeouts for safety.

</details>

**7. A user behind your nginx/Caddy gets redirected endlessly (HTTPS to HTTPS) or sees `http://` links. What is the likely cause?**

<details>
<summary>Answer</summary>

TLS terminates at the proxy, so the app sees plain HTTP. If the app does not trust `X-Forwarded-Proto`, it thinks every request is insecure, redirects to HTTPS repeatedly (Django `SECURE_SSL_REDIRECT`) and builds `http://` URLs. Pass `X-Forwarded-Proto` from the proxy and configure the app to trust it (Django `SECURE_PROXY_SSL_HEADER`, uvicorn `--proxy-headers --forwarded-allow-ips`, gunicorn `--forwarded-allow-ips`).

</details>

**8. Describe a GitHub Actions CI job that tests a FastAPI app against real PostgreSQL, and name three speed or safety features.**

<details>
<summary>Answer</summary>

The job uses `services:` to start a `postgres` container with health options, sets `DATABASE_URL` for tests, checks out the code, installs locked dependencies (`uv sync --frozen`), runs ruff, mypy, migrations and pytest. Features: dependency caching, `concurrency` with `cancel-in-progress`, a Python version matrix, `permissions: contents: read` least privilege, pinned action versions or SHAs, `timeout-minutes`, security scans (`pip-audit`, `bandit`), and `pytest-xdist` for parallel runs.

</details>

**9. Why should CD deploy the image that CI tested, tagged by git SHA, and how do you roll back?**

<details>
<summary>Answer</summary>

Rebuilding per environment can produce different artifacts (changed base image or dependencies), so what runs in production would not be what was tested. Building once and promoting an immutable SHA-tagged image guarantees identity and traceability. Rolling back is redeploying the previous tag (`kubectl rollout undo`, Cloud Run traffic to the prior revision, compose with the old `IMAGE_TAG`), provided database migrations were backward compatible.

</details>

**10. Define RPO and RTO and describe a minimum viable backup strategy for a small PostgreSQL-backed app.**

<details>
<summary>Answer</summary>

RPO is the maximum acceptable data loss measured in time; RTO is the maximum acceptable time to restore service. A minimal strategy: use a managed database with automated daily backups and point-in-time recovery (or `pg_dump`/WAL archiving to object storage on a schedule), encrypt copies, keep them in a separate account or region, monitor that jobs ran, and regularly restore into a scratch database to verify the data and measure the restore time against the RTO.

</details>
