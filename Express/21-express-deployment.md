# Express Deployment

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Deployment Overview](#1-deployment-overview)
2. [Environment Configuration](#2-environment-configuration)
3. [Production Ready App Skeleton](#3-production-ready-app-skeleton)
4. [Trust Proxy](#4-trust-proxy)
5. [Graceful Shutdown](#5-graceful-shutdown)
6. [Docker Basics and Dockerfile](#6-docker-basics-and-dockerfile)
7. [Multi-Stage Dockerfile](#7-multi-stage-dockerfile)
8. [Docker Compose](#8-docker-compose)
9. [Nginx Reverse Proxy](#9-nginx-reverse-proxy)
10. [HTTPS and TLS](#10-https-and-tls)
11. [Running Without Docker: PM2 and systemd](#11-running-without-docker-pm2-and-systemd)
12. [Cloud Options: Render, Railway, AWS](#12-cloud-options-render-railway-aws)
13. [CI/CD with GitHub Actions](#13-cicd-with-github-actions)
14. [Zero-Downtime Deployments](#14-zero-downtime-deployments)
15. [Logging, Monitoring and Health Checks](#15-logging-monitoring-and-health-checks)
16. [Pre-Launch Checklist](#16-pre-launch-checklist)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. Deployment Overview

"Deploying" means taking code from your laptop and running it somewhere reliable, reachable by users, restartable, observable, and secure.

```
Developer -> git push -> CI (test, build) -> Image/Artifact -> Server/Cloud
                                                         |
Users -> DNS -> (CDN) -> HTTPS reverse proxy/Load balancer -> Express app(s) -> DB / Redis
```

### 1.1 Deployment models

| Model | Examples | You manage | Good for |
|---|---|---|---|
| PaaS | Render, Railway, Heroku, Fly.io | Just code + config | Fast start, small teams |
| Containers on managed service | AWS ECS Fargate, Cloud Run, App Runner | Image + config | Scalable, portable |
| Kubernetes | EKS, GKE | Cluster-level config | Large, many services |
| VM | EC2, DigitalOcean droplet | OS, Node, nginx, patching | Full control, cheapest |
| Serverless | Lambda (with adapter) | Function code | Spiky traffic |

### 1.2 Twelve-factor essentials

1. One codebase in git, many deploys.
2. Dependencies declared explicitly (`package.json` + lockfile).
3. Config in environment variables.
4. Backing services (DB, Redis) as attached resources via URLs.
5. Strict separation of build, release, run.
6. Stateless processes.
7. Bind to a port from `PORT` env.
8. Disposable processes: fast start, graceful stop.
9. Logs as event streams to stdout.

---

## 2. Environment Configuration

Never hard-code secrets or environment-specific values. Read them from `process.env`.

### 2.1 Loading `.env` in development

Node 20.6+ can load env files natively, no `dotenv` required:

```bash
node --env-file=.env src/server.js
```

```
# .env  (NEVER commit this; add to .gitignore)
NODE_ENV=development
PORT=3000
DATABASE_URL=postgres://app:secret@localhost:5432/app
REDIS_URL=redis://localhost:6379
JWT_SECRET=change-me-in-dev
```

Commit a template without real values:

```
# .env.example
NODE_ENV=development
PORT=3000
DATABASE_URL=
REDIS_URL=
JWT_SECRET=
```

```
# .gitignore
node_modules
.env
.env.*
!.env.example
dist
```

(`dotenv` still works: `import 'dotenv/config';` as the first import.)

### 2.2 Validate config at startup (fail fast)

A missing variable should crash the app at boot, not at 3 a.m. when a route is first hit.

```js
// src/config.js
import { z } from 'zod';

const schema = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),
  PORT: z.coerce.number().int().positive().default(3000),
  DATABASE_URL: z.string().url(),
  REDIS_URL: z.string().url().optional(),
  JWT_SECRET: z.string().min(32, 'JWT_SECRET must be at least 32 characters'),
  CORS_ORIGINS: z.string().default('').transform((s) => s.split(',').filter(Boolean)),
  LOG_LEVEL: z.enum(['debug', 'info', 'warn', 'error']).default('info'),
});

const parsed = schema.safeParse(process.env);

if (!parsed.success) {
  console.error('Invalid environment configuration:');
  console.error(parsed.error.flatten().fieldErrors);
  process.exit(1);
}

export const config = Object.freeze(parsed.data);
export const isProd = config.NODE_ENV === 'production';
```

Output when something is missing:

```
Invalid environment configuration:
{ DATABASE_URL: [ 'Required' ], JWT_SECRET: [ 'JWT_SECRET must be at least 32 characters' ] }
```

### 2.3 `NODE_ENV=production`

Set it in production. Effects:

- Express caches view templates and compiled CSS.
- Express error responses omit stack traces (the default error handler hides them).
- Many libraries switch to optimized code paths.
- Install with `npm ci --omit=dev` to skip dev dependencies.

### 2.4 Where secrets live in production

| Place | Notes |
|---|---|
| Platform env vars (Render, Railway dashboards) | Simple; encrypted at rest |
| AWS Secrets Manager / SSM Parameter Store | Injected into ECS tasks, rotation support |
| GitHub Actions secrets | For CI/CD credentials only |
| Docker/Kubernetes secrets | Mounted as env or files |
| Never | Git, Docker image layers, logs, client bundles |

An image built with `ENV SECRET=...` or `COPY .env` leaks the secret to anyone who can pull the image. Pass secrets at runtime.

---

## 3. Production Ready App Skeleton

Separate the Express app from the server startup. This helps testing and graceful shutdown.

```js
// src/app.js
import express from 'express';
import helmet from 'helmet';
import compression from 'compression';
import cors from 'cors';
import rateLimit from 'express-rate-limit';
import { config, isProd } from './config.js';

export function createApp() {
  const app = express();

  app.disable('x-powered-by');
  app.set('trust proxy', 1); // see section 4

  app.use(helmet());
  app.use(cors({ origin: config.CORS_ORIGINS, credentials: true }));
  app.use(compression());
  app.use(express.json({ limit: '100kb' }));
  app.use(rateLimit({ windowMs: 60_000, limit: 120, standardHeaders: 'draft-7' }));

  // Health endpoints for load balancers / orchestrators
  app.get('/healthz', (req, res) => res.json({ status: 'ok' }));

  app.get('/', (req, res) => res.json({ message: 'Hello from Express', env: config.NODE_ENV }));

  // 404
  app.use((req, res) => res.status(404).json({ error: 'Not found' }));

  // Error handler (4 args)
  app.use((err, req, res, next) => {
    console.error(err);
    const status = err.status ?? 500;
    res.status(status).json({
      error: status === 500 && isProd ? 'Internal Server Error' : err.message,
    });
  });

  return app;
}
```

```js
// src/server.js
import { createApp } from './app.js';
import { config } from './config.js';

const app = createApp();
const server = app.listen(config.PORT, '0.0.0.0', () => {
  console.log(`Server listening on :${config.PORT} (${config.NODE_ENV})`);
});
// Server listening on :3000 (production)

export { server };
```

Notes:

- Bind to `0.0.0.0` inside containers; `127.0.0.1` would make the app unreachable from outside the container.
- Read `PORT` from the environment: PaaS platforms assign it.

`package.json` scripts:

```json
{
  "type": "module",
  "engines": { "node": ">=22" },
  "scripts": {
    "dev": "node --watch --env-file=.env src/server.js",
    "start": "node src/server.js",
    "test": "node --test"
  }
}
```

---

## 4. Trust Proxy

In production, your Express app almost always sits behind a proxy (nginx, a cloud load balancer, Cloudflare). The TCP connection Express sees comes from the **proxy**, not the user. Without configuration:

- `req.ip` is the proxy IP, so rate limiting punishes everyone together.
- `req.protocol` is `http` even when the user used HTTPS, so `secure` cookies are not set and redirects are wrong.
- `req.hostname` can be wrong.

The proxy passes real information in headers: `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Host`. Express only trusts these headers if you opt in:

```js
app.set('trust proxy', 1); // trust exactly 1 hop (the nearest proxy)
```

### 4.1 Values

| Setting | Meaning |
|---|---|
| `false` (default) | Do not trust forwarded headers |
| `true` | Trust the leftmost value of `X-Forwarded-For`. **Unsafe** if clients can reach the app directly: they can spoof it |
| `1`, `2`, ... | Trust that many proxy hops from the app |
| `'loopback'` | Trust requests from 127.0.0.1 / ::1 (nginx on same host) |
| `'10.0.0.0/8'` or list | Trust specific addresses/subnets |
| function | Custom `(ip) => boolean` |

Pick the exact number of proxies. Example: Client -> Cloudflare -> AWS ALB -> Express means 2 hops.

### 4.2 Demonstration

```js
app.set('trust proxy', 1);

app.get('/whoami', (req, res) => {
  res.json({ ip: req.ip, protocol: req.protocol, secure: req.secure, host: req.hostname });
});
```

```bash
curl -H "X-Forwarded-For: 203.0.113.7" -H "X-Forwarded-Proto: https" http://localhost:3000/whoami
# { "ip": "203.0.113.7", "protocol": "https", "secure": true, "host": "localhost" }
```

With `trust proxy` unset, the same request returns `ip: "::1"`, `protocol: "http"`.

### 4.3 Secure cookies require it

```js
app.use(session({
  secret: config.JWT_SECRET,
  cookie: { secure: true, httpOnly: true, sameSite: 'lax' },
  resave: false,
  saveUninitialized: false,
}));
// Without trust proxy, Express thinks the connection is HTTP and refuses to set the secure cookie.
```

### 4.4 Make the proxy overwrite, not append, the headers

Nginx must set `X-Forwarded-For $proxy_add_x_forwarded_for` and `X-Forwarded-Proto $scheme` (see section 9). Also ensure the app port is not reachable from the public internet, only from the proxy (firewall/security group), otherwise attackers bypass the proxy and spoof headers.

---

## 5. Graceful Shutdown

On deploy, scale-down, or crash recovery, the platform sends **SIGTERM**, waits a grace period (Docker: 10 s, Kubernetes: 30 s, ECS: 30 s), then sends **SIGKILL**. A graceful shutdown:

1. Stops accepting new connections.
2. Lets in-flight requests finish.
3. Closes DB/Redis/queue connections.
4. Exits with code 0.

### 5.1 Implementation

```js
// src/server.js
import { createApp } from './app.js';
import { config } from './config.js';
import { pool } from './db.js';

const app = createApp();
const server = app.listen(config.PORT, '0.0.0.0', () => {
  console.log(`listening on ${config.PORT}`);
});

// Keep-alive timeouts must exceed the load balancer's idle timeout (ALB default: 60s)
server.keepAliveTimeout = 65_000;
server.headersTimeout = 66_000;

let shuttingDown = false;

async function shutdown(signal) {
  if (shuttingDown) return;
  shuttingDown = true;
  console.log(`${signal} received: shutting down gracefully`);

  // Safety net: force exit if we hang
  const force = setTimeout(() => {
    console.error('Forced shutdown after timeout');
    process.exit(1);
  }, 25_000);
  force.unref();

  // Stop accepting new connections; callback fires when all existing ones end
  server.close(async (err) => {
    if (err) {
      console.error(err);
      process.exit(1);
    }
    try {
      await pool.end();            // close DB pool
      // await redis.quit();
      // await queue.close();
      console.log('Cleanup complete');
      process.exit(0);
    } catch (e) {
      console.error('Cleanup failed', e);
      process.exit(1);
    }
  });

  // Node 18.2+: close idle keep-alive connections immediately so close() can finish
  server.closeIdleConnections();
}

process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));

process.on('unhandledRejection', (reason) => {
  console.error('Unhandled rejection', reason);
  shutdown('unhandledRejection');
});
process.on('uncaughtException', (err) => {
  console.error('Uncaught exception', err);
  shutdown('uncaughtException'); // state may be corrupt: exit, let the supervisor restart
});
```

Output when stopping:

```
SIGTERM received: shutting down gracefully
Cleanup complete
```

### 5.2 Tell the load balancer first

Readiness should flip to failing as soon as shutdown begins, so the balancer stops routing new traffic.

```js
app.get('/readyz', (req, res) => {
  if (shuttingDown) return res.status(503).json({ status: 'shutting down' });
  res.json({ status: 'ready' });
});
```

In Kubernetes, a short `preStop` sleep (5 s) or delaying `server.close` by a few seconds avoids a race where the endpoint is still in rotation.

### 5.3 PID 1 and signals in Docker

Signals only reach your app if Node is PID 1 (or an init process forwards them).

```dockerfile
# GOOD: exec form, Node receives SIGTERM
CMD ["node", "dist/server.js"]

# BAD: shell form wraps in /bin/sh -c; Node may never see SIGTERM
CMD node dist/server.js

# BAD: npm does not forward signals reliably
CMD ["npm", "start"]
```

Use `docker run --init` or `tini` when your app spawns child processes.

---

## 6. Docker Basics and Dockerfile

Docker packages your app and its runtime into an **image**; running an image gives a **container**. "Works on my machine" becomes "works in the image".

### 6.1 A simple Dockerfile

```dockerfile
FROM node:22-alpine
WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev

COPY . .

ENV NODE_ENV=production
EXPOSE 3000
CMD ["node", "src/server.js"]
```

Why this ordering? Docker caches each layer. `package*.json` changes rarely, so dependency installation is cached; only source changes rebuild the last layers.

### 6.2 `.dockerignore`

Keep the build context small and exclude secrets.

```
node_modules
npm-debug.log
.git
.gitignore
.env
.env.*
Dockerfile
docker-compose*.yml
dist
coverage
*.md
.vscode
```

### 6.3 Build and run

```bash
docker build -t my-api:1.0.0 .
docker run --rm -p 3000:3000 \
  -e DATABASE_URL=postgres://... \
  -e JWT_SECRET=$(openssl rand -hex 32) \
  my-api:1.0.0
# Server listening on :3000 (production)

curl localhost:3000/healthz
# {"status":"ok"}
```

`-p 3000:3000` maps host port -> container port.

### 6.4 Useful commands

```bash
docker ps                      # running containers
docker logs -f <container>     # follow logs
docker exec -it <container> sh # shell inside
docker stop <container>        # sends SIGTERM, then SIGKILL after 10s
docker images
docker image prune
```

### 6.5 Base image choices

| Image | Size | Notes |
|---|---|---|
| `node:22` | ~1 GB | Full Debian, many tools |
| `node:22-slim` | ~200 MB | Debian minimal; good default for native modules |
| `node:22-alpine` | ~150 MB | musl libc; occasionally trouble with native addons |
| `gcr.io/distroless/nodejs22-debian12` | ~130 MB | No shell, smallest attack surface |

Pin versions (`node:22.11-alpine3.20`) for reproducible builds.

---

## 7. Multi-Stage Dockerfile

A multi-stage build uses several `FROM` stages. Build tools (TypeScript compiler, dev dependencies) stay in earlier stages; only what you need to run is copied into the final stage. The result is smaller, faster to pull, and has less attack surface.

### 7.1 Example for a TypeScript project

```dockerfile
# syntax=docker/dockerfile:1

# ---------- Stage 1: install all deps (cached) ----------
FROM node:22-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci

# ---------- Stage 2: build ----------
FROM node:22-alpine AS build
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build          # tsc -> dist/

# ---------- Stage 3: production dependencies only ----------
FROM node:22-alpine AS prod-deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci --omit=dev

# ---------- Stage 4: final runtime image ----------
FROM node:22-alpine AS runtime
ENV NODE_ENV=production
WORKDIR /app

# Run as non-root (the node image ships a 'node' user)
COPY --from=prod-deps --chown=node:node /app/node_modules ./node_modules
COPY --from=build     --chown=node:node /app/dist ./dist
COPY --chown=node:node package.json ./

USER node
EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:3000/healthz').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"

CMD ["node", "dist/server.js"]
```

Image size comparison (typical):

```
single stage with devDependencies + src : 620 MB
multi-stage runtime                     : 160 MB
```

### 7.2 Build specific stages

```bash
docker build --target build -t my-api:build .      # stop after the build stage
docker build -t my-api:1.2.0 .                     # all stages; last one is the image
docker image ls my-api
# REPOSITORY   TAG     SIZE
# my-api       1.2.0   158MB
```

### 7.3 Security and hygiene

- Run as a non-root user (`USER node`).
- Do not copy `.env` or secrets; use runtime env/secrets.
- Scan images: `docker scout cves my-api:1.2.0` or `trivy image my-api:1.2.0`.
- Use `npm ci` (exact lockfile versions), never `npm install`, in builds.
- Order layers from least to most frequently changing for caching.
- Read-only filesystem when possible: `docker run --read-only --tmpfs /tmp ...`.

### 7.4 Multi-arch builds

Building on an Apple Silicon Mac but deploying to x86 servers:

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t registry.example.com/my-api:1.2.0 --push .
```

---

## 8. Docker Compose

Compose describes several containers (app, database, cache) in one YAML file, great for local development and small single-host deployments.

### 8.1 Local development stack

```yaml
# docker-compose.yml
services:
  api:
    build:
      context: .
      target: runtime
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: production
      PORT: 3000
      DATABASE_URL: postgres://app:secret@db:5432/app
      REDIS_URL: redis://cache:6379
      JWT_SECRET: ${JWT_SECRET:?JWT_SECRET must be set}
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://127.0.0.1:3000/healthz').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]
      interval: 15s
      timeout: 3s
      retries: 3

  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: app
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 10

  cache:
    image: redis:7-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redisdata:/data

volumes:
  pgdata:
  redisdata:
```

Key idea: containers on the same Compose network reach each other by **service name** (`db`, `cache`), not `localhost`.

```bash
JWT_SECRET=$(openssl rand -hex 32) docker compose up -d --build
docker compose ps
# NAME        SERVICE  STATUS                  PORTS
# app-api-1   api      Up (healthy)            0.0.0.0:3000->3000/tcp
# app-db-1    db       Up (healthy)            5432/tcp
# app-cache-1 cache    Up                      6379/tcp
docker compose logs -f api
docker compose down            # stop (keeps volumes)
docker compose down -v         # stop AND delete volumes (data loss!)
```

### 8.2 Development override with hot reload

```yaml
# docker-compose.override.yml  (loaded automatically in dev)
services:
  api:
    build:
      target: build
    command: npx tsx watch src/server.ts
    volumes:
      - ./src:/app/src
    environment:
      NODE_ENV: development
    ports:
      - "3000:3000"
      - "9229:9229"   # debugger
```

For production, use only the base file explicitly:

```bash
docker compose -f docker-compose.yml up -d
```

### 8.3 Compose with nginx in front

```yaml
services:
  nginx:
    image: nginx:1.27-alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
      - ./certs:/etc/letsencrypt:ro
    depends_on:
      - api
  api:
    build: .
    expose:
      - "3000"          # reachable by other containers, NOT published to the host
```

### 8.4 Running migrations

Run as a one-off command before starting the new version:

```bash
docker compose run --rm api node dist/migrate.js
```

---

## 9. Nginx Reverse Proxy

A reverse proxy sits in front of Node and handles things Node should not: TLS termination, static files, compression, buffering slow clients, rate limiting, and load balancing.

```
Browser --HTTPS:443--> nginx --HTTP:3000--> Express (private network)
```

### 9.1 Basic configuration

```nginx
# /etc/nginx/conf.d/api.conf
upstream express_app {
    server 127.0.0.1:3000;
    keepalive 32;
}

server {
    listen 80;
    server_name api.example.com;

    client_max_body_size 5m;

    # gzip here, so Node does not spend CPU on it
    gzip on;
    gzip_types application/json text/plain text/css application/javascript;
    gzip_min_length 1024;

    location / {
        proxy_pass http://express_app;
        proxy_http_version 1.1;

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Connection        "";   # needed for upstream keepalive

        proxy_connect_timeout 5s;
        proxy_read_timeout    60s;
        proxy_send_timeout    60s;
    }
}
```

```bash
sudo nginx -t              # test config
# nginx: configuration file /etc/nginx/nginx.conf test is successful
sudo systemctl reload nginx
```

With this in place, set `app.set('trust proxy', 1)` in Express.

### 9.2 WebSocket support

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

location /socket.io/ {
    proxy_pass http://express_app;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
    proxy_set_header Host $host;
    proxy_read_timeout 3600s;   # long-lived connections
}
```

### 9.3 Serving static files directly and caching

```nginx
location /assets/ {
    root /var/www/app/public;
    expires 1y;
    add_header Cache-Control "public, immutable";
    access_log off;
}
```

### 9.4 Rate limiting at the edge

```nginx
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

server {
    location /api/ {
        limit_req zone=api burst=20 nodelay;
        proxy_pass http://express_app;
    }
}
```

### 9.5 Security headers and hiding version

```nginx
server_tokens off;
add_header X-Content-Type-Options nosniff always;
add_header X-Frame-Options DENY always;
add_header Referrer-Policy strict-origin-when-cross-origin always;
```

(Helmet in Express sets most of these as well; set them in one place to avoid duplicates.)

### 9.6 Load balancing several Node instances

```nginx
upstream express_app {
    least_conn;
    server 10.0.1.10:3000;
    server 10.0.1.11:3000;
    server 10.0.1.12:3000 backup;
}
```

---

## 10. HTTPS and TLS

HTTPS encrypts traffic, authenticates the server, and is required for HTTP/2, secure cookies, service workers, and most browser APIs. Always terminate TLS in production.

### 10.1 Terminate TLS at the proxy (recommended)

Node stays plain HTTP on a private network; nginx or the cloud load balancer handles certificates.

### 10.2 Free certificates with Let's Encrypt and Certbot

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d api.example.com -d www.api.example.com
# Successfully deployed certificate for api.example.com to /etc/nginx/conf.d/api.conf
sudo certbot renew --dry-run   # verify auto renewal works
# Congratulations, all simulated renewals succeeded
```

Certbot installs a systemd timer for renewal (certs last 90 days).

### 10.3 Resulting nginx config

```nginx
# Redirect HTTP -> HTTPS
server {
    listen 80;
    server_name api.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    http2 on;
    server_name api.example.com;

    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1d;

    # HSTS: tell browsers to always use HTTPS (only enable once HTTPS works everywhere)
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains" always;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 10.4 Redirecting to HTTPS in Express (when behind a platform proxy)

```js
app.set('trust proxy', 1);

app.use((req, res, next) => {
  if (isProd && !req.secure) {
    return res.redirect(301, `https://${req.headers.host}${req.originalUrl}`);
  }
  next();
});
```

`req.secure` is only correct when `trust proxy` is configured and the proxy sends `X-Forwarded-Proto`. Exempt the health check path, since internal probes often use HTTP.

### 10.5 HTTPS directly in Node (rare: local testing)

```js
import https from 'node:https';
import fs from 'node:fs';

https
  .createServer(
    { key: fs.readFileSync('./certs/key.pem'), cert: fs.readFileSync('./certs/cert.pem') },
    app
  )
  .listen(8443, () => console.log('HTTPS on 8443'));
```

Generate a local certificate with `mkcert localhost`.

### 10.6 Cloud-managed certificates

AWS ACM + ALB/CloudFront, Cloudflare, Render, Railway and Fly.io issue and renew certificates for you. Prefer these where available.

---

## 11. Running Without Docker: PM2 and systemd

Direct VM deployment (for example an EC2 or DigitalOcean server).

### 11.1 Server preparation

```bash
# Ubuntu: install Node 22 via NodeSource or nvm
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs nginx
node -v   # v22.x.x

# Dedicated, unprivileged user
sudo adduser --system --group --home /srv/api apiuser
```

### 11.2 PM2

```bash
sudo npm i -g pm2
cd /srv/api/current
npm ci --omit=dev
pm2 start ecosystem.config.cjs --env production
pm2 save
pm2 startup systemd -u apiuser --hp /srv/api    # prints a command to run with sudo
```

```js
// ecosystem.config.cjs
module.exports = {
  apps: [{
    name: 'api',
    script: 'dist/server.js',
    instances: 'max',
    exec_mode: 'cluster',
    max_memory_restart: '400M',
    kill_timeout: 10000,
    wait_ready: true,
    listen_timeout: 10000,
    env_production: { NODE_ENV: 'production', PORT: 3000 },
  }],
};
```

Signal readiness from your app: `if (process.send) process.send('ready')` after `listen`.

Deploy a new release with zero downtime: `pm2 reload api`.

### 11.3 systemd alternative (no PM2)

systemd already supervises, restarts, and logs. Use it plus `node --env-file` if you do not need cluster mode.

```ini
# /etc/systemd/system/api.service
[Unit]
Description=Express API
After=network.target

[Service]
User=apiuser
WorkingDirectory=/srv/api/current
EnvironmentFile=/etc/api.env
ExecStart=/usr/bin/node dist/server.js
Restart=always
RestartSec=3
KillSignal=SIGTERM
TimeoutStopSec=30
# Hardening
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ReadWritePaths=/srv/api/current/uploads

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now api
sudo systemctl status api
# Active: active (running) since ...
journalctl -u api -f           # logs
```

### 11.4 Firewall

```bash
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'    # 80 and 443
sudo ufw enable
# Port 3000 is NOT opened: only nginx on localhost can reach the app
```

---

## 12. Cloud Options: Render, Railway, AWS

### 12.1 Render

1. Push code to GitHub.
2. Create **New > Web Service**, connect the repo.
3. Set **Build Command**: `npm ci && npm run build`; **Start Command**: `node dist/server.js`.
4. Add env vars in the dashboard; Render injects `PORT` (default 10000), so use `process.env.PORT`.
5. Set **Health Check Path**: `/healthz`.
6. Auto-deploy on push to `main`. Add a managed Postgres and use its internal URL.

Infrastructure as code with `render.yaml`:

```yaml
services:
  - type: web
    name: api
    runtime: node
    plan: starter
    buildCommand: npm ci && npm run build
    startCommand: node dist/server.js
    healthCheckPath: /healthz
    autoDeploy: true
    envVars:
      - key: NODE_ENV
        value: production
      - key: DATABASE_URL
        fromDatabase:
          name: appdb
          property: connectionString
      - key: JWT_SECRET
        generateValue: true
databases:
  - name: appdb
    plan: basic-256mb
```

Free tiers may sleep after inactivity (first request is slow); paid plans stay on.

### 12.2 Railway

```bash
npm i -g @railway/cli
railway login
railway init
railway add --database postgres      # provision a DB
railway up                           # deploy current directory
railway variables set JWT_SECRET=...
railway domain                       # generate public URL
```

Railway detects Node via Nixpacks/Railpack, runs `npm run build` and `npm start`, and injects `PORT` and database variables (`DATABASE_URL`). Or point it at your Dockerfile. Reference other services' variables with `${{Postgres.DATABASE_URL}}`.

Make sure `package.json` has `"start": "node dist/server.js"`.

### 12.3 AWS options

| Service | Description | When to choose |
|---|---|---|
| Elastic Beanstalk | PaaS on EC2 | Quick start, classic apps |
| App Runner | Managed container/source service, auto HTTPS and scaling | Simplest AWS container path |
| ECS on Fargate | Containers without managing servers, behind ALB | Production standard |
| EC2 | Raw VMs | Full control, cost tuning |
| EKS | Kubernetes | Large multi-service platforms |
| Lambda | Functions (with `@vendia/serverless-express` or Lambda Web Adapter) | Spiky, low-volume APIs |

Typical production architecture on AWS:

```
Route 53 -> CloudFront (optional) -> ALB (HTTPS, ACM cert)
                                       |
                           ECS Fargate service (2+ tasks, multi-AZ)
                                       |
                    RDS Postgres (Multi-AZ)   ElastiCache Redis
```

Push an image to ECR:

```bash
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com

docker build -t my-api .
docker tag my-api:latest 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-api:1.2.0
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-api:1.2.0
```

Notes for ECS/ALB:

- Target group health check path `/healthz`.
- ALB idle timeout is 60 s, so set Node `keepAliveTimeout` above it (65 s) to avoid sporadic 502s.
- Store secrets in Secrets Manager and reference them in the task definition (`secrets` block), not in plain env.
- `trust proxy` = 1 (ALB), or 2 if CloudFront is also in front.
- Set `stopTimeout` in the task definition to match your graceful shutdown window.

### 12.4 Choosing

| Need | Choice |
|---|---|
| Side project, fastest | Render or Railway |
| Startup, growing, want AWS | App Runner or ECS Fargate |
| Maximum control and lowest cost at scale | EC2 / own VMs |
| Many microservices | Kubernetes |

---

## 13. CI/CD with GitHub Actions

**CI** (continuous integration): every push is automatically linted, tested, and built. **CD** (continuous delivery/deployment): passing builds are automatically released.

### 13.1 CI workflow

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
  push:
    branches: [main]

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:17-alpine
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
          POSTGRES_DB: test
        ports: ["5432:5432"]
        options: >-
          --health-cmd "pg_isready -U test"
          --health-interval 5s --health-timeout 5s --health-retries 10
    env:
      NODE_ENV: test
      DATABASE_URL: postgres://test:test@localhost:5432/test
      JWT_SECRET: test-secret-test-secret-test-secret-0000
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npx tsc --noEmit
      - run: npm test
      - run: npm run build
      - run: npm audit --omit=dev --audit-level=high
```

### 13.2 Build and push a Docker image, then deploy

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

permissions:
  contents: read
  packages: write

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    outputs:
      image: ${{ steps.meta.outputs.tags }}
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
          images: ghcr.io/${{ github.repository }}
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
    needs: build-and-push
    runs-on: ubuntu-latest
    environment: production        # can require manual approval
    steps:
      - name: Deploy over SSH
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SERVER_SSH_KEY }}
          script: |
            cd /srv/api
            docker compose pull api
            docker compose up -d --no-deps api
            docker image prune -f
```

For AWS ECS, use OIDC instead of long-lived keys:

```yaml
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-deploy
          aws-region: us-east-1
      - uses: aws-actions/amazon-ecr-login@v2
      - run: |
          docker build -t $ECR_REPO:${{ github.sha }} .
          docker push $ECR_REPO:${{ github.sha }}
      - run: |
          aws ecs update-service --cluster prod --service api --force-new-deployment
          aws ecs wait services-stable --cluster prod --services api
```

For Render/Railway the platform auto-deploys on push; gate it by only deploying after CI (Render: "After CI checks pass"; Railway: "Wait for CI").

### 13.3 Good practices

- Pin action versions (`@v4`), consider pinning by commit SHA for security.
- Store secrets in GitHub **Secrets**; protect the `production` environment with required reviewers.
- Tag images with the commit SHA so you can roll back to a known version.
- Run database migrations as a separate, explicit step before the app rollout.
- Keep deploys small and frequent; add a post-deploy smoke test:

```yaml
      - name: Smoke test
        run: |
          for i in {1..10}; do
            curl -fsS https://api.example.com/healthz && exit 0
            sleep 5
          done
          echo "Smoke test failed" && exit 1
```

---

## 14. Zero-Downtime Deployments

Goal: users never see errors while a new version is rolled out.

### 14.1 Requirements

1. At least 2 instances.
2. Readiness checks so traffic only reaches ready instances.
3. Graceful shutdown (section 5).
4. Backward-compatible database changes.
5. Ability to roll back quickly.

### 14.2 Strategies

| Strategy | How it works | Pros | Cons |
|---|---|---|---|
| Rolling | Replace instances one by one | Cheap, default on ECS/K8s/Render | Two versions run at once |
| Blue/green | Full new environment, switch traffic atomically | Instant rollback | Double capacity during deploy |
| Canary | Send 5% of traffic to new version, then increase | Catches issues early | More tooling |
| PM2 reload | Restart cluster workers sequentially | No extra infra | Single host only |

### 14.3 Rolling update in Compose (single host with nginx)

```bash
docker compose up -d --no-deps --scale api=2 --no-recreate api   # add a second instance
docker compose up -d --no-deps --build api                       # recreate
```

Compose lacks true rolling updates by default; for real zero downtime on one host use PM2 reload, or a proxy such as Traefik/Caddy with health checks, or an orchestrator.

### 14.4 Expand and contract database migrations

Because old and new code run simultaneously, migrations must work with both.

Renaming a column `name` -> `full_name` safely:

1. **Expand**: add `full_name` (nullable), write to both columns in code. Deploy.
2. **Backfill**: copy existing data in batches.
3. Switch reads to `full_name`. Deploy.
4. **Contract**: drop `name` in a later release.

Never ship "drop column" in the same release that stops using it.

### 14.5 Rollback

```bash
# With immutable SHA-tagged images
docker compose pull   # after editing the image tag back to the previous SHA
docker compose up -d api

# ECS
aws ecs update-service --cluster prod --service api --task-definition api:41
```

Keep the last several images and make rollback a one-command, practiced operation.

### 14.6 Avoid 502s during deploys: checklist

- `keepAliveTimeout` of Node greater than the proxy/LB idle timeout.
- New instance passes readiness before receiving traffic.
- Old instance is deregistered from the LB (connection draining) before SIGTERM, or readiness flips to 503 on SIGTERM.
- Termination grace period longer than your slowest request.

---

## 15. Logging, Monitoring and Health Checks

### 15.1 Structured logs to stdout

```js
import pino from 'pino';
import pinoHttp from 'pino-http';
import { randomUUID } from 'node:crypto';

export const logger = pino({
  level: process.env.LOG_LEVEL ?? 'info',
  redact: ['req.headers.authorization', 'req.headers.cookie', '*.password'],
});

app.use(pinoHttp({ logger, genReqId: (req) => req.headers['x-request-id'] ?? randomUUID() }));

app.get('/ping', (req, res) => {
  req.log.info({ userId: 42 }, 'ping handled');
  res.send('pong');
});
// {"level":30,"time":1733900000000,"req":{"id":"b1c...","method":"GET","url":"/ping"},"userId":42,"msg":"ping handled"}
```

Containers and PaaS collect stdout; ship to Loki, Datadog, CloudWatch, etc. Avoid writing log files inside containers.

### 15.2 Metrics and errors

- **Prometheus** metrics via `prom-client` (`/metrics`, restricted to internal network).
- **Sentry** for exception tracking with release tags.
- Alert on: error rate, p95 latency, restarts, memory growth, event loop lag, queue depth.

```js
import client from 'prom-client';
client.collectDefaultMetrics();
app.get('/metrics', async (req, res) => {
  res.set('Content-Type', client.register.contentType);
  res.end(await client.register.metrics());
});
```

### 15.3 Liveness vs readiness

- **Liveness** `/healthz`: process is running. Failure means restart. Keep it trivial (do not check the DB, or a DB blip restarts all your pods).
- **Readiness** `/readyz`: dependencies reachable and not shutting down. Failure means remove from rotation, not restart.

---

## 16. Pre-Launch Checklist

**App**

- `NODE_ENV=production`; config validated at startup.
- `helmet`, CORS allow-list, body size limits, rate limiting.
- `trust proxy` set to the correct hop count.
- Centralized error handler; no stack traces to clients.
- Graceful shutdown and unhandled rejection handling.
- Health and readiness endpoints.

**Build and image**

- `npm ci --omit=dev`; lockfile committed.
- Multi-stage Docker image, non-root user, `.dockerignore`, no secrets baked in.
- Image scanned and tagged with commit SHA.

**Infra**

- HTTPS everywhere, HTTP redirects, HSTS.
- App port not publicly exposed; only proxy/LB can reach it.
- At least 2 instances; autoscaling and multi-AZ where it matters.
- Backups for the database, and a tested restore.
- Secrets in a secret manager; least-privilege IAM roles.

**Operations**

- CI runs lint, types, tests, audit on every PR.
- Deploy is automated, with rollback tested.
- Logs, metrics, error tracking, alerts configured.
- Runbook for common incidents.

---

## Quick Cheat Sheet

| Task | Command / Snippet |
|---|---|
| Load env (Node 22) | `node --env-file=.env src/server.js` |
| Validate config | `schema.safeParse(process.env)` with Zod, `process.exit(1)` on failure |
| Read port | `process.env.PORT` and bind `0.0.0.0` |
| Behind one proxy | `app.set('trust proxy', 1)` |
| Graceful stop | handle `SIGTERM`, `server.close()`, close DB, `process.exit(0)` |
| Keep-alive vs LB | `server.keepAliveTimeout = 65_000` |
| Dockerfile install | `npm ci --omit=dev` |
| Exec-form CMD | `CMD ["node","dist/server.js"]` |
| Multi-stage | `FROM ... AS build` then `COPY --from=build` |
| Non-root | `USER node` |
| Build image | `docker build -t api:1.0.0 .` |
| Run image | `docker run -p 3000:3000 -e KEY=val api:1.0.0` |
| Compose up | `docker compose up -d --build` |
| Compose logs | `docker compose logs -f api` |
| Nginx test/reload | `nginx -t && systemctl reload nginx` |
| Cert | `certbot --nginx -d example.com` |
| PM2 cluster | `pm2 start app.js -i max`, `pm2 reload app` |
| Render/Railway | Build `npm ci && npm run build`, start `node dist/server.js`, health `/healthz` |
| CI essentials | checkout, setup-node (cache), `npm ci`, lint, test, build |
| Rollback | redeploy previous SHA-tagged image |

Key reminders:

- Config in env, secrets never in git or images.
- Terminate TLS at the proxy and set `trust proxy` correctly.
- SIGTERM means stop accepting, finish in-flight work, close resources, exit.
- Deploy with at least 2 instances and backward-compatible migrations for zero downtime.

---

## Practice Questions

**1. Why should the Dockerfile use `CMD ["node", "dist/server.js"]` instead of `CMD npm start`?**

<details>
<summary>Answer</summary>

Exec form makes Node PID 1, so it directly receives SIGTERM from `docker stop` and can shut down gracefully. Shell form and `npm start` insert intermediate processes that may not forward signals, so Docker waits the timeout and sends SIGKILL, dropping in-flight requests.
</details>

**2. What problem does `app.set('trust proxy', 1)` solve, and what is the risk of `true`?**

<details>
<summary>Answer</summary>

Behind a reverse proxy, Express would otherwise report the proxy's IP and `http` protocol. Trusting one hop makes `req.ip`, `req.protocol` and `req.secure` reflect `X-Forwarded-*` headers from the nearest proxy. With `true`, Express trusts the leftmost `X-Forwarded-For` value, which a client can forge if it can reach the app directly, undermining IP-based rate limiting and logging.
</details>

**3. Describe what a multi-stage build gives you and what ends up in the final image.**

<details>
<summary>Answer</summary>

Build tools and dev dependencies stay in earlier stages. The final stage copies only production `node_modules` and compiled output (`dist`), producing a smaller, faster, more secure image running as a non-root user.
</details>

**4. In Docker Compose, why does the API use `db:5432` instead of `localhost:5432`?**

<details>
<summary>Answer</summary>

Each container has its own network namespace, so `localhost` is the API container itself. Compose creates a shared network where each service name resolves to that container's IP, so `db` reaches the Postgres container.
</details>

**5. What are the steps of a graceful shutdown?**

<details>
<summary>Answer</summary>

On SIGTERM: mark the app as not ready, stop accepting new connections with `server.close()`, let in-flight requests finish (close idle keep-alive connections), close DB/Redis/queue connections, then exit 0. Add a forced-exit timer shorter than the platform's kill timeout.
</details>

**6. Users sometimes get sporadic 502 errors from an AWS ALB. What setting in Express is a common cause?**

<details>
<summary>Answer</summary>

Node's default `keepAliveTimeout` (5 s) is shorter than the ALB idle timeout (60 s). Node closes an idle connection just as the ALB reuses it. Set `server.keepAliveTimeout` above the load balancer's idle timeout (for example 65 s) and `headersTimeout` slightly higher.
</details>

**7. Why validate environment variables at startup?**

<details>
<summary>Answer</summary>

Failing fast with a clear message at boot prevents the app from running in a half-configured state that fails later at runtime, and lets the platform's health checks catch a bad release before it receives traffic.
</details>

**8. Explain the difference between liveness and readiness checks, and why liveness should not query the database.**

<details>
<summary>Answer</summary>

Liveness answers "is the process alive?" and failure triggers a restart. Readiness answers "can it serve traffic now?" and failure removes it from the load balancer. If liveness checks the DB, a temporary DB outage would make the orchestrator restart every instance, making recovery slower.
</details>

**9. How do you rename a database column with zero downtime?**

<details>
<summary>Answer</summary>

Use expand and contract: add the new column and write to both, backfill old rows, switch reads to the new column, then drop the old column in a later release. This keeps old and new app versions compatible while a rolling deploy runs.
</details>

**10. Why use OIDC rather than stored access keys for GitHub Actions deploying to AWS?**

<details>
<summary>Answer</summary>

OIDC lets the workflow assume an IAM role with short-lived credentials issued per run, so there are no long-lived secrets to leak or rotate, and the role's trust policy can restrict which repo, branch, and environment can deploy.
</details>
