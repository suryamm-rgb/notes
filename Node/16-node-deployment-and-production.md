# Node.js Deployment and Production

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [From laptop to production](#1-from-laptop-to-production)
2. [NODE_ENV](#2-node_env)
3. [Configuration and environment variables](#3-configuration-and-environment-variables)
4. [Preparing the application](#4-preparing-the-application)
5. [Running as a service: systemd and pm2](#5-running-as-a-service-systemd-and-pm2)
6. [Docker basics for Node](#6-docker-basics-for-node)
7. [Docker multi-stage builds](#7-docker-multi-stage-builds)
8. [Docker Compose for local and small deployments](#8-docker-compose-for-local-and-small-deployments)
9. [Health checks](#9-health-checks)
10. [Graceful shutdown](#10-graceful-shutdown)
11. [Logging in production](#11-logging-in-production)
12. [Reverse proxy with nginx](#12-reverse-proxy-with-nginx)
13. [TLS and domains](#13-tls-and-domains)
14. [CI/CD pipelines](#14-cicd-pipelines)
15. [Deployment strategies](#15-deployment-strategies)
16. [Monitoring and alerting](#16-monitoring-and-alerting)
17. [Scaling and resilience](#17-scaling-and-resilience)
18. [Security and hardening](#18-security-and-hardening)
19. [Production readiness checklist](#19-production-readiness-checklist)
20. [Quick Cheat Sheet](#quick-cheat-sheet)
21. [Practice Questions](#practice-questions)

---

## 1. From laptop to production

On your laptop you run `node app.js` and watch the terminal. In production the same program must:

- **Start automatically** and **restart** after crashes or reboots.
- Run with **production configuration** and secrets that are not in the code.
- Serve over **HTTPS** through a stable domain and survive traffic spikes.
- Be **deployed repeatedly** without downtime and be easy to roll back.
- Be **observable**: logs, metrics, alerts, and health checks.
- Shut down **gracefully** during deploys.

A common modern architecture:

```text
Client -> CDN / Load balancer (TLS) -> nginx (reverse proxy) -> Node container(s) -> Database / Redis
                                                  |
                                         logs + metrics -> monitoring
```

The pieces in this note map onto that diagram. The principles come from the **Twelve-Factor App**: config in the environment, stateless processes, logs as streams to stdout, disposable processes with fast startup and graceful shutdown, dev and prod parity.

---

## 2. NODE_ENV

`NODE_ENV` is a convention (not a Node feature) read by many libraries: `development`, `test`, `production`.

```js
const isProd = process.env.NODE_ENV === 'production';
```

What it changes:

- **Express** caches view templates, uses less verbose errors, and is up to several times faster in `production` mode.
- Many libraries disable debug logging, extra checks, and hot reload.
- `npm install` skips `devDependencies` when `NODE_ENV=production` (also `npm ci --omit=dev`).
- Your own code: log level, error detail in responses, pretty versus JSON logs.

Rules:

1. Set `NODE_ENV=production` in every production environment, also staging (staging should mirror production).
2. Do **not** invent other values like `staging` for NODE_ENV and then expect libraries to behave. Use a separate variable such as `APP_ENV=staging` for environment specific behaviour, and keep `NODE_ENV=production`.
3. Do not branch heavily on `NODE_ENV` in your code; it makes environments diverge. Prefer configuration values.

Set it:

```bash
NODE_ENV=production node app.js            # Linux and macOS
```

In Dockerfiles: `ENV NODE_ENV=production`. In systemd: `Environment=NODE_ENV=production`.

---

## 3. Configuration and environment variables

Config (database URL, API keys, ports) changes between environments, code does not. Keep **config in environment variables**, not in files committed to git.

```js
// config.js
const required = (name) => {
  const v = process.env[name];
  if (!v) throw new Error(`Missing required env var ${name}`);
  return v;
};

export const config = Object.freeze({
  env: process.env.NODE_ENV ?? 'development',
  port: Number(process.env.PORT ?? 3000),
  databaseUrl: required('DATABASE_URL'),
  logLevel: process.env.LOG_LEVEL ?? 'info',
  jwtSecret: required('JWT_SECRET'),
});
```

Good practices:

- **Fail fast**: validate all config at startup, with types, and crash with a clear message if something is missing. Libraries: `zod`, `envalid`, `env-var`.
- Environment variables are always strings. Convert: `Number('3000')`, `process.env.FLAG === 'true'`.
- Provide defaults only for non-secret, safe values.
- Do not log the config object (secrets).
- Keep a committed `.env.example` listing every variable with fake values, and a `.gitignore` entry for `.env`.

### Loading .env files

Node 20.6+ loads files natively, no `dotenv` needed:

```bash
node --env-file=.env app.js
node --env-file=.env --env-file=.env.local app.js      # later files override
```

Or in code (Node 21.7+): `process.loadEnvFile('.env')`. Use `.env` files for **local development**. In production inject variables through the platform (Docker `-e` or `--env-file`, Kubernetes ConfigMaps and Secrets, systemd `EnvironmentFile=`, cloud console).

### Secrets

Environment variables are visible to anyone who can read the process environment or the container inspection. For high sensitivity use a secrets manager (AWS Secrets Manager or SSM, GCP Secret Manager, HashiCorp Vault, Doppler) and mount secrets as files or fetch them at startup. In Kubernetes, use `Secret` objects (ideally encrypted at rest or via an external secrets operator).

### Layering

Typical precedence from lowest to highest: built-in defaults, config file for non-secret defaults, environment variables, command line flags. `util.parseArgs` handles flags without dependencies.

Never commit `.env`. If a secret is committed, **rotate it**; removing it from history is not sufficient.

---

## 4. Preparing the application

Before deployment:

1. **Pin the Node version** in `package.json`:

```json
{
  "engines": { "node": ">=22 <23" },
  "scripts": {
    "start": "node src/index.js",
    "build": "tsc -p tsconfig.build.json",
    "test": "node --test"
  }
}
```

and a `.nvmrc` or `.node-version` file. Use an **LTS** release (even numbered, active or maintenance) in production.

2. **Commit the lockfile** and install with `npm ci` (clean, reproducible, fails when the lock file is out of sync).
3. **Install only production dependencies** in the runtime: `npm ci --omit=dev`.
4. If you use TypeScript or a bundler, **build at deploy time** and run compiled JavaScript: `node dist/index.js` (with `--enable-source-maps` for readable stack traces).
5. **Do not run with `nodemon`, `ts-node`, or watch mode** in production.
6. Make the app **stateless**: no local files for sessions or uploads (use Redis, a database, S3). Local disk may disappear when a container restarts.
7. Listen on `process.env.PORT` and, in containers, on `0.0.0.0` (not `127.0.0.1`):

```js
server.listen(config.port, '0.0.0.0');
```

8. Run database **migrations** as a separate, controlled step (a one-off job before the new version starts), not inside every app instance at boot.
9. Handle `SIGTERM` (section 10).

---

## 5. Running as a service: systemd and pm2

If you deploy to a plain VM (no containers), you need a **process manager** to start Node at boot, restart it on crashes, capture logs, and optionally use all CPU cores.

### systemd (built into most Linux distributions)

`/etc/systemd/system/myapp.service`:

```ini
[Unit]
Description=My Node App
After=network.target

[Service]
Type=simple
User=nodeapp
WorkingDirectory=/opt/myapp
EnvironmentFile=/etc/myapp.env
Environment=NODE_ENV=production
ExecStart=/usr/bin/node src/index.js
Restart=on-failure
RestartSec=3
KillSignal=SIGTERM
TimeoutStopSec=30
LimitNOFILE=65535
NoNewPrivileges=true
ProtectSystem=full
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp
sudo systemctl status myapp
journalctl -u myapp -f          # follow logs
sudo systemctl reload-or-restart myapp
```

### pm2

pm2 is a popular Node process manager.

```bash
npm install -g pm2
pm2 start src/index.js --name api -i max        # cluster mode, one process per core
pm2 list                                        # status table
pm2 logs api                                    # tail logs
pm2 monit                                       # live CPU and memory dashboard
pm2 reload api                                  # zero downtime restart (cluster mode)
pm2 restart api
pm2 stop api && pm2 delete api
pm2 save                                        # remember the process list
pm2 startup                                     # print the command that enables start on boot
```

An ecosystem file keeps settings in version control, `ecosystem.config.cjs`:

```js
module.exports = {
  apps: [{
    name: 'api',
    script: './src/index.js',
    instances: 'max',               // or a number
    exec_mode: 'cluster',
    max_memory_restart: '500M',     // restart if memory exceeds this (leak safety net)
    kill_timeout: 10000,            // ms to wait after SIGINT before SIGKILL
    wait_ready: true,               // wait for process.send('ready')
    listen_timeout: 8000,
    env: { NODE_ENV: 'production', PORT: 3000 },
    error_file: '/var/log/api/err.log',
    out_file: '/var/log/api/out.log',
    time: true,                     // timestamp log lines
  }],
};
```

```bash
pm2 start ecosystem.config.cjs
```

For `wait_ready`, signal readiness from the app: `if (process.send) process.send('ready');` after `listen`.

Log rotation: `pm2 install pm2-logrotate`.

### Which one

| | systemd | pm2 | Containers + orchestrator |
|---|---|---|---|
| Install | Already there | npm package | Docker, Kubernetes, ECS |
| Cluster across cores | No (run multiple units) | Yes (`-i max`) | Replicas |
| Logs | journald | Files | stdout to log driver |
| Best for | Simple VM, single process | Single VM with Node-only stack | Cloud, teams, scaling |

Do not run Node containers under pm2 by default. The container runtime already restarts containers. If you want pm2 features inside Docker use `pm2-runtime`, but a simple one process per container model is usually better.

---

## 6. Docker basics for Node

A **container image** packages your app, Node runtime, and dependencies into a reproducible unit that runs the same everywhere.

A naive Dockerfile:

```dockerfile
FROM node:22
WORKDIR /app
COPY . .
RUN npm install
CMD ["node", "src/index.js"]
```

Problems: huge image (full Debian with build tools), rebuilds all dependencies whenever any file changes (poor cache), includes dev dependencies, tests, `.git`, and `.env`, and runs as root.

Improved:

```dockerfile
FROM node:22-slim
ENV NODE_ENV=production
WORKDIR /app

COPY package.json package-lock.json ./       # copy manifests first for layer caching
RUN npm ci --omit=dev

COPY . .
USER node                                    # built-in non-root user
EXPOSE 3000
CMD ["node", "src/index.js"]
```

**Layer caching**: Docker caches each instruction. Because `package*.json` is copied and installed before the source, changing a source file does not trigger `npm ci` again.

`.dockerignore` (always provide):

```text
node_modules
npm-debug.log
.git
.env
.env.*
Dockerfile
docker-compose*.yml
coverage
dist
*.md
```

Image choices:

| Base | Size | Notes |
|---|---|---|
| `node:22` | ~1 GB | Full Debian, build tools |
| `node:22-slim` | ~200 MB | Debian minimal, glibc, best compatibility |
| `node:22-alpine` | ~150 MB | musl libc, small; native modules sometimes need extra work |
| `gcr.io/distroless/nodejs22-debian12` | ~130 MB | No shell or package manager, smaller attack surface |

Tips:

- Use a **specific tag** (`node:22.12-slim`) or a digest for repeatability, not `latest`.
- Run as **non-root** (`USER node`).
- Use `CMD ["node", "file.js"]` (exec form) rather than `CMD npm start`. With `npm start`, npm becomes PID 1 and may not forward `SIGTERM` to Node, which breaks graceful shutdown. Likewise exec form instead of shell form.
- Containers have PID 1 quirks: PID 1 does not get default signal handlers, so Node must handle `SIGTERM` itself (section 10), and zombie processes are not reaped. Add `--init` (`docker run --init`) or use `tini` for apps spawning children.
- Never bake secrets into the image (`ENV SECRET=...`, `COPY .env`). Layers keep history.
- One main process per container. Logs go to stdout and stderr.

Build and run:

```bash
docker build -t myapp:1.0.0 .
docker run --rm -p 3000:3000 -e DATABASE_URL=... --name myapp myapp:1.0.0
docker logs -f myapp
docker stop myapp          # sends SIGTERM, waits 10 s, then SIGKILL
```

Memory in containers: Node reads the container memory limit and sizes the heap accordingly, but set `--max-old-space-size` explicitly to about 75 percent of the limit (`NODE_OPTIONS=--max-old-space-size=384` for a 512 MB container).

---

## 7. Docker multi-stage builds

A **multi-stage build** uses several `FROM` stages. Build tools and dev dependencies live in early stages, and only the artifacts needed to **run** are copied into the final, small image.

TypeScript service example:

```dockerfile
# syntax=docker/dockerfile:1

# ---------- Stage 1: install all dependencies ----------
FROM node:22-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci

# ---------- Stage 2: build ----------
FROM deps AS build
COPY tsconfig*.json ./
COPY src ./src
RUN npm run build && npm prune --omit=dev      # leaves only production node_modules

# ---------- Stage 3: runtime ----------
FROM node:22-slim AS runtime
ENV NODE_ENV=production
ENV NODE_OPTIONS=--enable-source-maps
WORKDIR /app

COPY --from=build --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/dist ./dist
COPY --chown=node:node package.json ./

USER node
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:3000/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"
CMD ["node", "dist/index.js"]
```

Why it is better:

- The final image contains **no** TypeScript compiler, test frameworks, `.git`, or source files. It is smaller and has a **smaller attack surface**.
- Dependencies are cached in their own layer and reused until the lock file changes.
- A single Dockerfile serves development (`--target build`) and production.
- `npm prune --omit=dev` removes dev packages after the build.

Variant for **native modules** (bcrypt, sharp) when using alpine or distroless: compile in a stage with build tools (`python3 make g++`), then copy `node_modules` to the runtime stage (same OS and libc).

Variant with a **bundled single file** (esbuild): the runtime image needs only `dist/index.js` and no `node_modules` at all.

Another variant, **Node single executable applications** (SEA) or `pkg`, produce one binary, usable with `FROM scratch` or distroless static bases, although less common.

Useful commands:

```bash
docker build --target build -t myapp:build .          # build only up to a stage
docker image ls myapp                                  # compare sizes
docker history myapp:1.0.0                             # inspect layers
docker scout cves myapp:1.0.0                          # vulnerability scan (or trivy image myapp:1.0.0)
```

---

## 8. Docker Compose for local and small deployments

Compose describes multiple containers (app, database, cache) in one file.

```yaml
# compose.yaml
services:
  api:
    build:
      context: .
      target: runtime
    ports: ["3000:3000"]
    environment:
      NODE_ENV: production
      DATABASE_URL: postgres://app:secret@db:5432/app
      REDIS_URL: redis://cache:6379
    depends_on:
      db: { condition: service_healthy }
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://127.0.0.1:3000/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]
      interval: 15s
      timeout: 3s
      retries: 3
    stop_grace_period: 30s
    deploy:
      resources:
        limits: { memory: 512M, cpus: "1.0" }

  db:
    image: postgres:16
    environment: { POSTGRES_USER: app, POSTGRES_PASSWORD: secret, POSTGRES_DB: app }
    volumes: [dbdata:/var/lib/postgresql/data]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app"]
      interval: 5s
      retries: 10

  cache:
    image: redis:7-alpine

volumes:
  dbdata:
```

```bash
docker compose up -d --build
docker compose logs -f api
docker compose ps
docker compose down
```

For development add an override file mounting source code and running `node --watch`. Compose is excellent for one server deployments, previews, and CI integration tests. For multi-node scaling and self-healing move to Kubernetes, ECS, Nomad, or a platform (Fly.io, Render, Railway, Cloud Run).

---

## 9. Health checks

A **health check** is an endpoint (or command) that tells the platform whether your app works. Orchestrators and load balancers use it to restart broken instances and to route traffic only to ready ones.

Two (sometimes three) different questions:

| Probe | Question | Failure action | Typical path |
|---|---|---|---|
| **Liveness** | Is the process alive and not stuck? | Restart the container | `/healthz` |
| **Readiness** | Can it serve traffic right now? | Remove from load balancer, do not restart | `/readyz` |
| **Startup** | Has it finished starting? | Delay other probes | `/startupz` |

Implementation:

```js
let ready = false;
let shuttingDown = false;

const server = http.createServer(async (req, res) => {
  if (req.url === '/healthz') {                 // liveness: cheap, no dependencies
    res.writeHead(200, { 'Content-Type': 'application/json' });
    return res.end('{"status":"ok"}');
  }
  if (req.url === '/readyz') {                  // readiness: dependencies OK and not shutting down
    if (!ready || shuttingDown) { res.writeHead(503); return res.end('{"status":"unavailable"}'); }
    try {
      await Promise.race([
        db.query('SELECT 1'),
        new Promise((_, rej) => setTimeout(() => rej(new Error('db timeout')), 1000)),
      ]);
      res.writeHead(200); return res.end('{"status":"ready"}');
    } catch {
      res.writeHead(503); return res.end('{"status":"db down"}');
    }
  }
  // ... real routes
});

await db.connect();
ready = true;
```

Guidelines:

- **Liveness must not check external dependencies.** If the database is down and liveness fails, the orchestrator restarts all your instances, which makes an outage worse (a restart storm). Liveness should only fail if the process itself is broken (for example the event loop is blocked, which naturally makes the endpoint time out).
- Readiness may check critical dependencies, with short timeouts and caching of the result for a second or two to avoid overloading the dependency.
- Readiness returns **503 during shutdown** so the load balancer drains traffic.
- Keep responses small, unauthenticated (but not exposed publicly: restrict via network rules), and fast.
- Return useful details only on an internal endpoint, not to the public internet.

Kubernetes example:

```yaml
livenessProbe:
  httpGet: { path: /healthz, port: 3000 }
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
readinessProbe:
  httpGet: { path: /readyz, port: 3000 }
  periodSeconds: 5
startupProbe:
  httpGet: { path: /healthz, port: 3000 }
  failureThreshold: 30
  periodSeconds: 2
```

Docker `HEALTHCHECK` (in the Dockerfile above) marks a container `healthy` or `unhealthy`; Compose can make dependent services wait for it. Avoid installing `curl` just for this: use a short Node script, as shown.

---

## 10. Graceful shutdown

When you deploy a new version or scale down, the platform sends **SIGTERM**, waits a grace period (Docker 10 s, Kubernetes 30 s, systemd `TimeoutStopSec`), then sends **SIGKILL**. A graceful shutdown finishes in-flight work within that time.

Sequence:

1. Receive `SIGTERM`.
2. Mark **not ready** (readiness returns 503) so the load balancer stops sending new requests. Optionally wait a few seconds for it to notice.
3. **Stop accepting** new connections (`server.close()`), and close idle keep-alive connections.
4. Wait for in-flight requests to finish, up to a deadline.
5. Close other resources: database pools, Redis, message consumers, flush logs.
6. Exit with code 0 (or 1 if forced).

```js
import http from 'node:http';

const server = http.createServer(handler);
server.listen(config.port, '0.0.0.0');

let shuttingDown = false;

async function shutdown(signal) {
  if (shuttingDown) return;
  shuttingDown = true;
  log.info({ signal }, 'shutdown started');

  const force = setTimeout(() => {
    log.error('forced exit after timeout');
    server.closeAllConnections();
    process.exit(1);
  }, 25_000);
  force.unref();                                   // do not keep the process alive for the timer

  await new Promise((r) => setTimeout(r, 5_000));  // let the load balancer notice readiness fail

  server.close(async (err) => {                    // runs after all connections end
    try {
      await db.end();
      await redis.quit();
      await queueConsumer.stop();
      log.info('shutdown complete');
      process.exit(err ? 1 : 0);
    } catch (e) {
      log.error({ err: e }, 'error during shutdown');
      process.exit(1);
    }
  });
  server.closeIdleConnections();
}

process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
```

Key points:

- Make the grace period **longer** than your slowest normal request, and your force timeout **shorter** than the platform's `SIGKILL` timer.
- Background consumers (queues, cron) must stop **pulling new jobs** first and finish the current one.
- WebSocket and SSE connections never end by themselves: notify clients and close them (`ws.close(1001)`), and have clients reconnect.
- Ensure the signal reaches Node: use exec form `CMD ["node", ...]`, not `npm start` or a shell wrapper. Test: `docker stop` should show your shutdown logs within seconds, not wait the full 10 s.
- On pm2 the signal is `SIGINT` by default for reload; handle both.
- A **crash** (uncaught exception) should also exit and be restarted by the supervisor. See note 11.

Test it: start the app, start a slow request (`curl localhost:3000/slow`), send `kill -TERM <pid>`, and verify the request completes and the process then exits 0.

---

## 11. Logging in production

Follow the twelve-factor rule: **write logs to stdout as a stream of events** and let the platform route them (Docker logging drivers, Kubernetes node agents, journald, CloudWatch).

Use **structured JSON** with levels:

```js
import pino from 'pino';

export const log = pino({
  level: process.env.LOG_LEVEL ?? 'info',
  base: { service: 'api', version: process.env.APP_VERSION },
  redact: ['req.headers.authorization', 'req.headers.cookie', '*.password', '*.token'],
  timestamp: pino.stdTimeFunctions.isoTime,
});

log.info({ userId: 42, orderId: 'o-1' }, 'order created');
```

Output (single line): `{"level":30,"time":"2025-01-01T10:00:00.000Z","service":"api","version":"1.4.2","userId":42,"orderId":"o-1","msg":"order created"}`

Guidelines:

- **Levels**: `error` (needs attention), `warn` (odd but handled), `info` (business events, one line per request), `debug` (off in production, switch on temporarily with `LOG_LEVEL`).
- Add a **request id** to every line (header `X-Request-Id`, propagated using `AsyncLocalStorage`, passed to downstream services) so one request can be traced across logs and services. Standards: W3C `traceparent` with OpenTelemetry.
- Log **one access log line per request** with method, route (the pattern, not the raw URL with ids), status, duration, and bytes.
- **Never** log secrets, passwords, tokens, full card numbers, or personal data. Use `redact`.
- Log **errors with stack and cause** (`{ err }` serializer).
- Avoid logging in hot loops. Logging is synchronous-ish and costs CPU; pino is async-friendly and fast.
- Do not manage log files in the app. If you must write files (VM without journald), rotate them (`logrotate`, `pm2-logrotate`) to avoid filling the disk.
- Centralize: ship to ELK/OpenSearch, Loki, Datadog, CloudWatch, Splunk, and build **alerts** on error rates.
- Docker logs grow without bound by default; configure `max-size` and `max-file` for the `json-file` driver:

```yaml
logging:
  driver: json-file
  options: { max-size: "10m", max-file: "3" }
```

Pretty printing for development only: `node app.js | pino-pretty`.

---

## 12. Reverse proxy with nginx

Do not expose Node directly on port 80 or 443. Put a **reverse proxy** in front. It terminates TLS, serves static files efficiently, compresses, buffers slow clients, applies rate limits, load balances across instances, and hides the application.

Minimal config, `/etc/nginx/conf.d/myapp.conf`:

```nginx
upstream node_app {
    least_conn;
    server 127.0.0.1:3000;
    server 127.0.0.1:3001;
    keepalive 32;                          # reuse connections to Node
}

# redirect HTTP to HTTPS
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

    client_max_body_size 10m;              # request body limit (413 if exceeded)

    gzip on;
    gzip_types text/plain text/css application/json application/javascript image/svg+xml;

    # static files served directly by nginx
    location /static/ {
        root /var/www/myapp;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    location / {
        proxy_pass http://node_app;
        proxy_http_version 1.1;
        proxy_set_header Connection "";                       # needed for upstream keepalive
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 5s;
        proxy_read_timeout    60s;
        proxy_send_timeout    60s;
    }

    # WebSockets
    location /ws/ {
        proxy_pass http://node_app;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 3600s;
    }
}
```

Rate limiting:

```nginx
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;
location /api/ {
    limit_req zone=api burst=20 nodelay;
    proxy_pass http://node_app;
}
```

Test and reload: `sudo nginx -t && sudo nginx -s reload`.

### Telling Node it is behind a proxy

Behind a proxy, `req.socket.remoteAddress` is nginx. Read the client IP from `X-Forwarded-For`, but **only trust it if the proxy set it**. In Express: `app.set('trust proxy', 1)` (number of trusted hops). Likewise for `X-Forwarded-Proto` to know if the original request was HTTPS (for secure cookies and redirects).

### Keep-alive alignment

nginx closes idle upstream connections too. As noted in the HTTP note, set Node's `server.keepAliveTimeout` **higher** than the proxy's idle timeout (for an AWS ALB at 60 s use 65 s) to avoid sporadic 502 errors.

Alternatives: **Caddy** (automatic HTTPS, very simple config), **Traefik** (container aware), **HAProxy**, cloud load balancers (ALB, GCLB), and CDNs (Cloudflare, CloudFront) in front for caching and DDoS protection.

---

## 13. TLS and domains

- Obtain free certificates from **Let's Encrypt** with `certbot` (`sudo certbot --nginx -d example.com`), or use Caddy which does it automatically. Certificates last 90 days and must **auto-renew** (certbot installs a timer). Monitor expiry.
- Managed platforms and cloud load balancers (ACM on AWS, Cloudflare, Cloud Run) provide certificates for you.
- Point DNS (`A` or `AAAA` for IPs, `CNAME` for aliases) at your load balancer. Lower the TTL before migrations.
- Redirect HTTP to HTTPS and enable **HSTS**.
- Terminate TLS at the proxy and speak plain HTTP over a private network to Node, or enable mTLS for zero trust environments.
- Test the configuration with SSL Labs or `testssl.sh`.

---

## 14. CI/CD pipelines

**Continuous Integration** builds and tests every change. **Continuous Delivery or Deployment** ships passing builds to environments automatically (or after approval).

Pipeline stages:

1. **Checkout** and set up Node (with dependency cache).
2. **Install**: `npm ci`.
3. **Lint and format**, **type-check** (`tsc --noEmit`).
4. **Test** with coverage, including integration tests with service containers.
5. **Security**: `npm audit --omit=dev`, secret scanning, container image scan (Trivy).
6. **Build** the Docker image, tag with the **git SHA** (immutable) and a semantic version.
7. **Push** to a registry (GHCR, ECR, Docker Hub).
8. **Deploy** to staging, run **smoke tests**, then promote to production (manual approval gate for production if desired).
9. **Notify** and keep the ability to **roll back** (redeploy the previous image tag).

GitHub Actions example:

```yaml
name: ci-cd
on:
  push: { branches: [main] }
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env: { POSTGRES_PASSWORD: test }
        ports: ["5432:5432"]
        options: >-
          --health-cmd pg_isready --health-interval 5s --health-retries 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version-file: .nvmrc, cache: npm }
      - run: npm ci
      - run: npm run lint
      - run: npm test
        env: { DATABASE_URL: postgres://postgres:test@localhost:5432/postgres }
      - run: npm audit --omit=dev --audit-level=high

  build-and-push:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions: { contents: read, packages: write }
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v6
        with:
          push: true
          tags: ghcr.io/${{ github.repository }}:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    environment: production            # can require manual approval
    steps:
      - name: Deploy over SSH
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.HOST }}
          username: deploy
          key: ${{ secrets.SSH_KEY }}
          script: |
            docker pull ghcr.io/${{ github.repository }}:${{ github.sha }}
            IMAGE_TAG=${{ github.sha }} docker compose up -d
            curl --fail --retry 10 --retry-delay 3 http://localhost:3000/readyz
```

Principles:

- **Build once, deploy the same artifact** to every environment. Differences come only from configuration.
- Keep **secrets** in the CI secret store, scoped per environment. Prefer short-lived credentials via OIDC to long-lived keys.
- Run **database migrations** as an explicit step before switching traffic, and make them **backward compatible** (expand then contract: add a column first, deploy code that uses both, then remove the old column later) so old and new versions run together during a rollout.
- **Smoke test** after deploy and **auto-rollback** if the health check fails.
- Cache `node_modules` or the npm cache and Docker layers for speed.
- Tag images with the commit SHA; avoid redeploying a mutable `latest`.
- Use branch protection: required reviews and passing checks before merging to `main`.

---

## 15. Deployment strategies

| Strategy | How | Downtime | Rollback | Cost |
|---|---|---|---|---|
| Recreate | Stop old, start new | Yes | Redeploy old | Lowest |
| **Rolling** | Replace instances gradually, keeping some old serving | None | Roll forward or back gradually | Low |
| **Blue/green** | Run full new environment (green) next to old (blue), switch traffic at once | None | Switch back instantly | Double capacity during deploy |
| **Canary** | Send a small percentage (1 to 5 percent) of traffic to new version, watch metrics, then ramp up | None | Route traffic away | Medium, needs traffic splitting |
| Feature flags | Deploy code dark, enable per user or percent at runtime | None | Flip the flag | Needs flag system |

Zero downtime rules:

1. Health checks gate traffic (readiness).
2. Graceful shutdown drains old instances.
3. Database changes are backward compatible.
4. Sessions are stored outside the instance.

On a single VM, a simple approach is **pm2 reload** (cluster mode) or two containers behind nginx, restarting one at a time. On Kubernetes, a `Deployment` does rolling updates natively (`maxUnavailable: 0`, `maxSurge: 1`) and `kubectl rollout undo deployment/api` rolls back. Serverless and PaaS (Cloud Run, Heroku, Render, Fly.io) offer these out of the box.

---

## 16. Monitoring and alerting

Logs explain *what happened*. **Metrics** show *trends and health*, **traces** show *where time went* across services. Together: **observability**.

### The signals to watch

**RED** method for services: **R**ate (requests per second), **E**rrors (error percentage), **D**uration (latency percentiles p50, p95, p99).

**USE** method for resources: **U**tilization, **S**aturation, **E**rrors for CPU, memory, disk, network.

Node specific metrics:

| Metric | Why |
|---|---|
| Event loop delay (p99) and utilization | Blocked loop, saturation |
| Heap used and RSS over time | Leaks, OOM risk |
| GC pause time | Latency spikes |
| Active handles and requests | Leaked sockets or timers |
| Open file descriptors | `EMFILE` risk |
| Process restarts | Crash loops |
| HTTP status counts per route | Error rate |
| Database pool usage and wait time | Pool exhaustion |
| Queue depth and age | Backlog |

### Prometheus with prom-client

```js
import client from 'prom-client';
client.collectDefaultMetrics();      // CPU, memory, event loop lag, GC, handles

const httpDuration = new client.Histogram({
  name: 'http_request_duration_seconds',
  help: 'Request duration',
  labelNames: ['method', 'route', 'status'],
  buckets: [0.01, 0.05, 0.1, 0.3, 0.5, 1, 2, 5],
});

// in the request handler
const end = httpDuration.startTimer();
res.on('finish', () => end({ method: req.method, route: routePattern, status: res.statusCode }));

// metrics endpoint, restrict to internal network
if (req.url === '/metrics') {
  res.setHeader('Content-Type', client.register.contentType);
  return res.end(await client.register.metrics());
}
```

Careful with **label cardinality**: never label with user ids, raw URLs, or error messages. Millions of series crash Prometheus and cause leaks in your process too. Use the route *pattern* (`/users/:id`).

Visualize with Grafana, and alert with Alertmanager.

### Tracing

**OpenTelemetry** (`@opentelemetry/sdk-node` with auto-instrumentations) creates spans for HTTP, database, and Redis calls and exports to Jaeger, Tempo, or a vendor. Start the SDK before importing your app: `node --import ./otel.js app.js`.

### Error tracking and APM

Sentry, Datadog, New Relic, Elastic APM, and Honeycomb group exceptions, capture stack traces with context (release version, user, request), and notify you. Upload **source maps** privately to resolve TypeScript traces. Tag releases with `APP_VERSION`.

### Alerts that work

- Alert on **symptoms users feel** (error rate above 2 percent for 5 minutes, p95 latency above 1 s, health check failing), not on every CPU blip.
- Tie each alert to a **runbook**: what it means and what to do.
- Avoid alert fatigue: page for urgent, ticket for the rest.
- Define **SLOs** (for example 99.9 percent of requests succeed within 500 ms) and alert on error budget burn.
- Add **external uptime checks** (UptimeRobot, Pingdom, Better Stack, a cloud canary) that test from outside your network.
- Monitor **certificate expiry**, **disk usage**, and **dependency health** (database, queues).

Diagnostics during an incident: check dashboards for what changed (deploy? traffic?), recent logs for the request ids, then profile or take heap snapshots (note 15) and use `--report` or the inspector (note 11).

---

## 17. Scaling and resilience

- **Vertical**: bigger machine (more memory, faster CPU). Simple but limited, and a single process uses one core, so pair with cluster or workers (note 12).
- **Horizontal**: more instances behind a load balancer. Requires **stateless** services. Use autoscaling on CPU, requests per instance, queue depth, or event loop utilization (CPU often hides event loop saturation in I/O heavy apps).
- **Database**: connection pooling and a pooler (PgBouncer), read replicas, caching with Redis.
- **Timeouts and retries with backoff and jitter** for every outbound call; set budgets so retries do not multiply load.
- **Circuit breakers** (`opossum`) stop calling a failing dependency and fail fast.
- **Bulkheads**: isolate pools so one slow dependency does not consume all capacity.
- **Rate limiting** per client and **load shedding** (503 early) when overloaded.
- **Idempotency keys** so retries do not double charge or double create.
- **Queues** decouple slow work and absorb spikes.
- **Backups and disaster recovery**: automate, **test restores**, and define RPO and RTO.
- **Chaos and failure testing**: kill an instance during load and confirm users do not notice.
- Raise file descriptor limits (`ulimit -n`, `LimitNOFILE`) for services with many connections.

---

## 18. Security and hardening

(See note 13 for depth.) The deployment specific items:

- Run as a **non-root user**, with a read-only root filesystem (`--read-only`, `readOnlyRootFilesystem: true`) and `tmpfs` for temp files. Drop capabilities (`--cap-drop ALL`), `no-new-privileges`.
- Keep the **Node version and base images patched**; rebuild images regularly and scan them (Trivy, Docker Scout).
- Use `npm ci --omit=dev`, lock files, and audit in CI.
- **Do not expose** the inspector port (9229), `/metrics`, admin routes, or the database to the internet. Use security groups, private networks, and network policies.
- Set security headers in nginx or with `helmet`.
- Limit request size, header size, and timeouts; rate limit.
- Keep secrets out of images and logs; rotate regularly; least privilege IAM roles instead of static keys.
- Use `--permission` flags where compatible to restrict file and process access.
- Separate environments (accounts, networks, credentials) for dev, staging, and production.
- Enable audit logging for deployments and access.

---

## 19. Production readiness checklist

**Application**
- [ ] `NODE_ENV=production`, LTS Node pinned (`engines`, `.nvmrc`, Docker tag)
- [ ] Config from environment, validated at startup, no secrets in git or images
- [ ] Listens on `0.0.0.0` and `PORT`; stateless
- [ ] Handles `SIGTERM` with graceful shutdown and a force timeout
- [ ] `unhandledRejection` and `uncaughtException` handlers log and exit
- [ ] Timeouts on server, database, and outbound calls; body size limits
- [ ] Keep-alive timeout above the load balancer's

**Packaging**
- [ ] Multi-stage Dockerfile, small base, non-root user, `.dockerignore`
- [ ] Exec-form `CMD`, `HEALTHCHECK`, `--max-old-space-size` set from the memory limit
- [ ] Images tagged by commit SHA, scanned for vulnerabilities

**Runtime platform**
- [ ] Automatic restart (systemd, pm2, orchestrator), start on boot
- [ ] Liveness and readiness probes (liveness has no external dependencies)
- [ ] Reverse proxy or load balancer with TLS, HSTS, compression, rate limits
- [ ] Resource requests and limits, autoscaling rules
- [ ] Migrations run as a controlled, backward compatible step

**Observability**
- [ ] Structured JSON logs to stdout with request ids and redaction
- [ ] Metrics (RED plus event loop and memory), dashboards
- [ ] Error tracking with releases and source maps
- [ ] Alerts with runbooks, uptime checks, certificate expiry monitoring

**Delivery**
- [ ] CI runs lint, tests, audit, build; main branch protected
- [ ] Same artifact promoted staging to production, with smoke tests
- [ ] Rollback tested, deployment history recorded
- [ ] Backups taken and restores tested

---

## Quick Cheat Sheet

```bash
# Run
NODE_ENV=production node --env-file=.env dist/index.js
node --max-old-space-size=384 --enable-source-maps dist/index.js

# pm2
pm2 start ecosystem.config.cjs && pm2 save && pm2 startup
pm2 reload api        pm2 logs api        pm2 monit

# systemd
systemctl enable --now myapp     journalctl -u myapp -f

# Docker
docker build -t myapp:$(git rev-parse --short HEAD) .
docker run --rm -p 3000:3000 --env-file .env --init myapp
docker compose up -d --build     docker compose logs -f api
docker stop myapp                # SIGTERM, then SIGKILL after 10 s

# nginx
sudo nginx -t && sudo nginx -s reload
```

```dockerfile
FROM node:22-slim AS deps    # deps: npm ci
FROM deps AS build           # build: npm run build && npm prune --omit=dev
FROM node:22-slim            # runtime: COPY --from=build ..., USER node, CMD ["node","dist/index.js"]
```

| Topic | Remember |
|---|---|
| NODE_ENV | `production` everywhere real; use `APP_ENV` for finer environments |
| Config | Env vars, validated at boot, secrets from a manager |
| Process manager | systemd or pm2 on VMs; orchestrator for containers |
| Docker | Multi-stage, slim base, non-root, exec-form CMD, layer caching |
| Probes | Liveness (alive, no dependencies); readiness (can serve, 503 when draining) |
| Shutdown | SIGTERM, fail readiness, `server.close()`, drain, close pools, exit, force timer |
| Proxy | nginx: TLS, gzip, limits, `X-Forwarded-*`, keep-alive tuning |
| Logs | JSON to stdout, levels, request ids, redaction |
| CI/CD | Build once, tag by SHA, smoke tests, rollback |
| Monitoring | RED plus event loop lag, heap, restarts; alert on symptoms |

---

## Practice Questions

**1. What does `NODE_ENV=production` change and what should you not do with the variable?**

<details>
<summary>Answer</summary>

Libraries such as Express enable caching and skip debug work, and `npm install` skips dev dependencies. Avoid inventing other values (like `staging`) for it and avoid branching widely on it in your own code; use separate config variables (for example `APP_ENV`) for environment specific behaviour.
</details>

**2. Why validate configuration at startup, and how are secrets best supplied in production?**

<details>
<summary>Answer</summary>

Failing fast with a clear message prevents running half-configured and failing mysteriously later. Secrets should come from the platform (secrets manager, orchestrator secrets, injected environment) and never from committed files or image layers.
</details>

**3. Why prefer `CMD ["node", "server.js"]` over `CMD npm start` in Docker?**

<details>
<summary>Answer</summary>

With exec form Node is PID 1 and receives `SIGTERM` directly, enabling graceful shutdown. `npm start` (and shell form) can leave npm or a shell as PID 1, which may not forward signals, so the container is killed with `SIGKILL` after the timeout, dropping in-flight requests.
</details>

**4. What does a multi-stage build buy you?**

<details>
<summary>Answer</summary>

A small final image containing only runtime files (compiled code and production dependencies) without compilers, dev dependencies, tests, or source, so it is smaller, faster to pull, and has a smaller attack surface, while still benefiting from layer caching and a single Dockerfile.
</details>

**5. Explain the difference between liveness and readiness probes, and why liveness should not check the database.**

<details>
<summary>Answer</summary>

Liveness asks whether the process is alive (failure causes restart); readiness asks whether it can serve traffic now (failure removes it from the load balancer without restart). If liveness depended on the database, a database outage would make the orchestrator restart every healthy instance, causing a restart storm and prolonging the outage.
</details>

**6. List the steps of a graceful shutdown for an HTTP service.**

<details>
<summary>Answer</summary>

On SIGTERM: fail readiness (503), optionally wait for the balancer to notice, call `server.close()` and close idle connections, let in-flight requests finish within a deadline, close database and cache connections and stop queue consumers, flush logs, exit 0; a timer forces exit before the platform's SIGKILL.
</details>

**7. Why put nginx (or another reverse proxy) in front of Node, and what must Node know about it?**

<details>
<summary>Answer</summary>

It terminates TLS, serves static files, compresses, buffers slow clients, rate limits, and load balances. Node must trust the proxy headers (`X-Forwarded-For`, `X-Forwarded-Proto`, via `trust proxy` in Express) to see the real client IP and scheme, and its keep-alive timeout should exceed the proxy's to avoid 502 errors.
</details>

**8. Compare rolling, blue/green, and canary deployments.**

<details>
<summary>Answer</summary>

Rolling replaces instances gradually with no extra environment. Blue/green runs a full duplicate environment and switches all traffic at once, giving instant rollback at double cost. Canary routes a small share of traffic to the new version first and ramps up as metrics stay healthy, limiting blast radius.
</details>

**9. Why must database migrations be backward compatible in zero downtime deploys?**

<details>
<summary>Answer</summary>

During a rollout old and new application versions run at the same time against the same schema. Use expand and contract: add new columns or tables first, deploy code compatible with both, and remove old structures in a later release, so neither version breaks and rollbacks stay possible.
</details>

**10. Which metrics would you alert on for a Node API and why?**

<details>
<summary>Answer</summary>

User-facing symptoms: error rate, p95 or p99 latency, and failing health checks or uptime probes; plus Node-specific saturation signals such as event loop delay, memory trending toward the limit, restart counts, and database pool wait times. Alert on sustained symptoms with runbooks, not on every transient CPU spike.
</details>
