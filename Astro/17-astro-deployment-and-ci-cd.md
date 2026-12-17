# Astro Deployment and CI/CD

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What a Build Produces](#1-what-a-build-produces)
2. [Choosing a Deployment Target](#2-choosing-a-deployment-target)
3. [Static Hosting: GitHub Pages](#3-static-hosting-github-pages)
4. [Static Hosting: Netlify and Cloudflare Pages](#4-static-hosting-netlify-and-cloudflare-pages)
5. [Vercel and Other Adapters](#5-vercel-and-other-adapters)
6. [The Node Adapter in Depth](#6-the-node-adapter-in-depth)
7. [Docker Multi-Stage Build](#7-docker-multi-stage-build)
8. [Docker Compose](#8-docker-compose)
9. [Reverse Proxy with nginx](#9-reverse-proxy-with-nginx)
10. [Environment Variables and Secrets in Production](#10-environment-variables-and-secrets-in-production)
11. [GitHub Actions: Build, Test and Deploy](#11-github-actions-build-test-and-deploy)
12. [Preview Deployments](#12-preview-deployments)
13. [Zero-Downtime Releases and Rollbacks](#13-zero-downtime-releases-and-rollbacks)
14. [Monitoring, Logging and Health Checks](#14-monitoring-logging-and-health-checks)
15. [Security Checklist for Production](#15-security-checklist-for-production)
16. [Common Mistakes and Troubleshooting](#16-common-mistakes-and-troubleshooting)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. What a Build Produces

`astro build` writes the deployable output. What it contains depends on whether you use an adapter.

### No adapter: a static site

```text
dist/
  index.html
  about/index.html
  _astro/             hashed CSS/JS
  sitemap-index.xml
```

Upload `dist/` to any static host or object storage. No server code runs.

### With the Node adapter

Real output of the capstone (`output: "static"`, `adapter: node({ mode: "standalone" })`, a few pages with `prerender = false`):

```text
dist/client/404.html
dist/client/blog/hello-astro/index.html
dist/client/blog/index.html
dist/client/projects/index.html
dist/client/robots.txt
dist/client/rss.xml
dist/client/sitemap-0.xml
dist/client/sitemap-index.xml
dist/client/_astro/*.js            (hashed assets)
dist/server/entry.mjs               (the server)
dist/server/chunks/*.mjs
```

The build log tells you which mode was used:

```text
[build] output: "static"
[build] mode: "server"
[build] adapter: @astrojs/node
 prerendering static routes
  ├─ /404.html (+28ms)
  ├─ /blog/index.html (+23ms)
  ...
[@astrojs/sitemap] `sitemap-index.xml` created at `dist/client`
```

Prerendered pages (the `/blog/*`, `/projects`, `rss.xml`) are plain files; on-demand pages (`/`, `/contact`, `/admin`, `/api/*`) are handled by `entry.mjs`.

### The three questions that choose your hosting

1. Do any pages need a server (cookies, per-user data, database, API endpoints, actions)? If no, static hosting is enough.
2. Do you want to run and patch your own servers/containers? If yes, Node adapter + Docker. If no, a platform adapter (Vercel, Netlify, Cloudflare).
3. How do you roll back and preview? The platforms give you this for free; with Docker you build it yourself (sections 12 and 13).

Version facts used in this note: `astro@7.5.2` (requires Node `>=22.23.4`; Node 22.22.3 was rejected on the test machine, builds ran on 24.16.0), `@astrojs/node@11.2.1`, `@astrojs/vercel@12.0.2`, `@astrojs/netlify@8.2.15`, `@astrojs/cloudflare@15.0.0` (these last three read from npm; not deployed from here).

---

## 2. Choosing a Deployment Target

| Target | Rendering | Setup | Good for | Watch out for |
|---|---|---|---|---|
| GitHub Pages | Static only | GitHub Action | Docs, portfolios | `base` path for project pages; no server features |
| Netlify (static) | Static | `netlify.toml` | Marketing, blogs | Build minutes |
| Cloudflare Pages | Static (or Workers with the adapter) | Dashboard/Wrangler | Global edge, free tier | Node APIs are limited on Workers |
| Vercel | Static, SSR, ISR-like caching | `@astrojs/vercel` | Teams already on Vercel | Per-function limits |
| Netlify (SSR) | Functions | `@astrojs/netlify` | Forms, identity | Cold starts |
| Node server | Anything | `@astrojs/node` + Docker/PM2 | Full control, databases, WebSockets via other services | You operate it |

Rule: **start static, add on-demand rendering only for the pages that need it**, and choose the adapter at that point.

---

## 3. Static Hosting: GitHub Pages

### Configuration

For a project page at `https://USER.github.io/REPO/`:

```js
// astro.config.mjs
import { defineConfig } from "astro/config";

export default defineConfig({
  site: "https://USER.github.io",
  base: "/REPO",
});
```

For a user/organization page at `https://USER.github.io/` or a custom domain, set only `site` (and no `base`).

With `base`, your own links must include it:

```astro
<a href={`${import.meta.env.BASE_URL}about/`}>About</a>
<img src={`${import.meta.env.BASE_URL}logo.svg`} alt="" />
```

### Workflow

Official action `withastro/action` builds and uploads the Pages artifact; a second job deploys it:

```yaml
# .github/workflows/deploy.yml
name: Deploy to GitHub Pages
on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: withastro/action@v3
        with:
          node-version: 24
          package-manager: npm
  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
```

In the repository: Settings, Pages, Source: **GitHub Actions**. (Not run here. Check the action's README for the current major version and inputs.)

### Custom domain

Add `public/CNAME` containing the domain, set DNS, and set `site` to the custom domain; remove `base`.

### 404 page

`src/pages/404.astro` becomes `404.html`, which GitHub Pages serves for unknown paths.

### Limits

No redirects rules or headers (use the `redirects` config for HTML redirects), no server features. Only static output.

---

## 4. Static Hosting: Netlify and Cloudflare Pages

### Netlify (static)

```toml
# netlify.toml
[build]
  command = "npm run build"
  publish = "dist"

[build.environment]
  NODE_VERSION = "24"

[[headers]]
  for = "/_astro/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"

[[headers]]
  for = "/*"
  [headers.values]
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"

[[redirects]]
  from = "/old"
  to = "/new"
  status = 301
```

Deploy by connecting the repository (each push builds), or with the CLI: `npx netlify deploy --build --prod`. Pull requests get deploy previews automatically. Set `NODE_VERSION` (or a `.nvmrc`) because Astro 7 needs Node `>=22.23.4`; an old default Node version makes the build fail with "Node.js ... is not supported by Astro!" (the CLI itself prints a link to Netlify's docs for this case).

A `public/_headers` file does the same as `[[headers]]`; `public/_redirects` replaces `[[redirects]]`.

### Cloudflare Pages (static)

Dashboard: connect the repository, **Framework preset: Astro**, build command `npm run build`, output directory `dist`, environment variable `NODE_VERSION=24`.

CLI:

```bash
npm run build
npx wrangler pages deploy dist --project-name my-site
```

`public/_headers` and `public/_redirects` use the same syntax as Netlify:

```text
/_astro/*
  Cache-Control: public, max-age=31536000, immutable
```

### On-demand rendering on Cloudflare

Use `@astrojs/cloudflare` (15.0.0; peer `astro@^7.5.0`):

```bash
npx astro add cloudflare
```

```js
import cloudflare from "@astrojs/cloudflare";
export default defineConfig({ adapter: cloudflare() });
```

Code runs on the Workers runtime, not Node: no `fs`, limited Node APIs, and bindings (KV, D1, R2) are accessed from the request context instead of `process.env`. That affects libraries such as `sharp` and many ORMs. Verify every dependency against Workers before choosing it. (None of the Cloudflare steps were run here.)

---

## 5. Vercel and Other Adapters

### Vercel

```bash
npx astro add vercel
```

```js
import vercel from "@astrojs/vercel";
export default defineConfig({ output: "static", adapter: vercel() });
```

Connect the repository on vercel.com (Astro is auto-detected) or run `npx vercel`. Pages with `prerender = false` become serverless/edge functions; static pages go to the CDN. Vercel provides preview URLs for every pull request. Headers can be set in `vercel.json`:

```json
{
  "headers": [
    { "source": "/_astro/(.*)", "headers": [{ "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }] }
  ]
}
```

Set the Node version in project settings (24.x). The adapter is at 12.0.2 on npm with peer `astro@^7.0.0`. Not deployed here.

### Netlify SSR

`@astrojs/netlify` 8.2.15 (peer `^7.0.0`): `adapter: netlify()`; on-demand routes become Netlify Functions or Edge Functions.

### How adapters differ

| Adapter | Server runtime | Env vars | File system | Sessions default |
|---|---|---|---|---|
| Node | Node.js process | `process.env` | Yes | Filesystem (real log: `Enabling sessions with filesystem storage`) |
| Vercel | Serverless/edge functions | Platform env | Read-only | Needs a driver (KV, Redis) |
| Netlify | Functions | Platform env | Read-only | Netlify Blobs |
| Cloudflare | Workers | Bindings | None | KV |

Because serverless instances are ephemeral, in-memory state such as the capstone's `stats` object would not persist. Use a database for real data.

### Adapter checklist

1. Install with `astro add` (or `npm i` and edit the config).
2. Run `astro build` locally and inspect the log (`adapter: @astrojs/...`).
3. Confirm the platform's Node version satisfies Astro's `engines`.
4. Set `security.allowedDomains` if the platform forwards the host with `X-Forwarded-Host` and you rely on `Astro.url` for absolute links.

---

## 6. The Node Adapter in Depth

```bash
npm i @astrojs/node
```

```js
import node from "@astrojs/node";

export default defineConfig({
  output: "static",                       // or "server"
  adapter: node({ mode: "standalone" }),  // or "middleware"
});
```

| Mode | Result | Use when |
|---|---|---|
| `standalone` | `dist/server/entry.mjs` starts an HTTP server itself | Docker, VPS, PM2/systemd |
| `middleware` | Exports a handler for Express/Fastify/Connect | You already have a Node server and want Astro as part of it |

Other options from the installed types: `experimentalDisableStreaming` and `staticHeaders` (put the headers of prerendered pages into response headers; read the adapter README before using).

### Running the built server

```bash
HOST=0.0.0.0 PORT=4403 node dist/server/entry.mjs
```

| Variable | Default | Effect |
|---|---|---|
| `HOST` | `localhost` | Interface to bind. Use `0.0.0.0` inside containers |
| `PORT` | `8080` (read from `@astrojs/node` 11.2.1 `standalone.js`; the `astro dev` default of 4321 does not apply) | Port |

Real run (capstone):

```text
17:26:25 [@astrojs/node] Server listening on http://127.0.0.1:4403
```

and with `HOST=0.0.0.0`:

```text
[@astrojs/node] Server listening on
  local: http://localhost:4403
  network: http://172.16.16.29:4403
```

### What the server does for you (verified)

| Behavior | Observed |
|---|---|
| Serves hashed assets with long cache | `Cache-Control: public, max-age=31536000, immutable` |
| Serves prerendered HTML with validators | `Cache-Control: public, max-age=0`, `ETag: W/"158a-..."`, `Last-Modified` |
| Handles 404 | `404` status for unknown paths, using your `404.astro` |
| Compression | **None.** The request with `Accept-Encoding: gzip` came back uncompressed (211,945 bytes). Compress at nginx or a CDN |
| Origin checks | Rejects cross-site form POSTs (`Cross-site POST form submissions are forbidden`) |

### `astro preview`

In Astro 7, `astro preview` with the Node adapter starts the production server **in the background**:

```text
{"message":"Preview server running at http://127.0.0.1:4403 (pid 80133)\n  Stop:   astro preview stop\n  Status: astro preview status\n  Logs:   astro preview logs", ...}
```

It returned control to the shell immediately, and `astro preview stop` ended it (`Stopped preview server (pid 80133).`). Use `astro preview status` and `astro preview logs` to inspect it. This is a change from older versions where preview ran in the foreground.

### What you must deploy

`dist/client` and `dist/server`, plus production `node_modules`. The capstone's runtime check (simulating a clean container) copied only `package.json`, `package-lock.json` and `dist/`, ran `npm ci --omit=dev` (229 MB of `node_modules`) and started `node dist/server/entry.mjs`. The result:

```text
{"status":"ok","time":"2026-12-17T12:19:13.462Z"}
200 10986
```

So the build output does not need devDependencies (Vitest, Playwright, TypeScript, jsdom). In this project `astro`, `react`, and the adapters were in `dependencies`; moving build-only packages to `devDependencies` (astro and integrations are only needed at build when everything is bundled; confirm with your own `--omit=dev` test) shrinks the image.

---

## 7. Docker Multi-Stage Build

Three stages: install dependencies, build, and a slim runtime. The Dockerfile used by the capstone:

```dockerfile
# syntax=docker/dockerfile:1
FROM node:24-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

FROM node:24-alpine AS build
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM node:24-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production HOST=0.0.0.0 PORT=4403
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY --from=build /app/dist ./dist
USER node
EXPOSE 4403
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://127.0.0.1:4403/api/health || exit 1
CMD ["node", "dist/server/entry.mjs"]
```

```text
# .dockerignore
node_modules
dist
.git
.astro
test-results
```

> **Unverified locally.** The Docker daemon was not running on the machine used for these notes (`failed to connect to the docker API at unix:///Users/.../docker.sock`), so `docker build` was never executed. What *was* verified: the equivalent runtime stage steps outside Docker (`npm ci --omit=dev` plus `node dist/server/entry.mjs`, see section 6) and the Compose file syntax (section 8).

### Why each decision

| Line | Reason |
|---|---|
| `node:24-alpine` | Satisfies Astro 7's Node requirement (`>=22.23.4`); Alpine is small. `sharp` ships musl prebuilt binaries |
| Separate `deps` stage | Layer cache: dependencies only reinstall when `package*.json` changes |
| `npm ci` | Reproducible install from the lockfile |
| Build in its own stage | Dev dependencies and source never reach the final image |
| `npm ci --omit=dev` in runtime | Only production dependencies |
| `USER node` | Do not run as root |
| `HOST=0.0.0.0` | Without it the server listens on localhost inside the container and is unreachable |
| `HEALTHCHECK` | Lets Docker/Compose/Swarm restart unhealthy containers (Alpine's BusyBox `wget` is available) |

### Build-time variables

`astro:env` **public** values and `import.meta.env` are baked in at build. Pass them as build arguments:

```dockerfile
ARG PUBLIC_API_URL
ENV PUBLIC_API_URL=$PUBLIC_API_URL
RUN npm run build
```

```bash
docker build --build-arg PUBLIC_API_URL=https://api.example.com -t cap:1.0.0 .
```

**Secrets** declared with `access: "secret"` are read at runtime, so never `ARG` them; pass them with `docker run -e`.

### Server islands and actions across builds

Server islands encrypt props with a key generated at build time. Running more than one container built at different times needs a shared key: generate it with `astro create-key` (real output below) and provide `ASTRO_KEY` to the build and runtime.

```text
$ npx astro create-key
[crypto] Generated a key to encrypt props passed to server islands. To reuse the same key across builds, set this value as ASTRO_KEY in an environment variable on your build server.

ASTRO_KEY=xIrL0n1ixjOeYPWP3mMg3sVv6QKjaf4tmdgvJtHhzec=
```

(That sample key is for illustration; generate your own and keep it secret.)

### Image hygiene

- Pin tags (`node:24.16-alpine`) or digests for reproducibility; update on a schedule.
- Scan with `docker scout cves` or Trivy in CI.
- Use BuildKit cache mounts for npm: `RUN --mount=type=cache,target=/root/.npm npm ci`.
- Keep the image small: check with `docker images` and `docker history`.

---

## 8. Docker Compose

```yaml
# docker-compose.yml
services:
  web:
    build: .
    ports:
      - "4403:4403"
    environment:
      ADMIN_PASSWORD: ${ADMIN_PASSWORD:?set ADMIN_PASSWORD}
    restart: unless-stopped
```

The `:?` syntax makes Compose refuse to start without the variable. Verified with `docker compose config` (which only parses and interpolates; no daemon needed):

```text
$ ADMIN_PASSWORD=secret docker compose config
name: cap
services:
  web:
    restart: unless-stopped
    environment:
      ADMIN_PASSWORD: secret
    build:
      context: /private/tmp/.../cap
      dockerfile: Dockerfile
    ports:
      - mode: ingress
        target: 4403
        published: "4403"
        protocol: tcp

$ docker compose config          # without the variable
error while interpolating services.web.environment.ADMIN_PASSWORD: required variable ADMIN_PASSWORD is missing a value: set ADMIN_PASSWORD
```

### A fuller stack with nginx and PostgreSQL

```yaml
services:
  web:
    build: .
    environment:
      ADMIN_PASSWORD: ${ADMIN_PASSWORD:?}
      DATABASE_URL: postgres://app:${DB_PASSWORD:?}@db:5432/app
    depends_on:
      db:
        condition: service_healthy
    expose:
      - "4403"
    restart: unless-stopped

  nginx:
    image: nginx:1.27-alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - web
    restart: unless-stopped

  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${DB_PASSWORD:?}
      POSTGRES_DB: app
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app"]
      interval: 5s
      retries: 10

volumes:
  pgdata:
```

(Illustrative; not run. The `web` service uses `expose` so only nginx is reachable from outside.)

Commands:

```bash
docker compose up -d --build
docker compose logs -f web
docker compose ps
docker compose down            # keeps volumes
docker compose down -v         # also deletes the database volume (destructive)
```

---

## 9. Reverse Proxy with nginx

Put nginx (or Caddy, Traefik) in front of the Node server for TLS, compression, HTTP/2 and caching.

```nginx
# nginx.conf (conf.d/default.conf)
upstream astro {
  server web:4403;
  keepalive 16;
}

server {
  listen 80;
  server_name example.com;

  gzip on;
  gzip_comp_level 5;
  gzip_min_length 512;
  gzip_types text/css application/javascript application/json image/svg+xml text/plain application/xml;

  location /_astro/ {
    proxy_pass http://astro;
    proxy_set_header Host $host;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    expires 1y;
    add_header Cache-Control "public, max-age=31536000, immutable";
  }

  location / {
    proxy_pass http://astro;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $host;
  }
}
```

> **Unverified locally**: nginx is not installed on the test machine, so this config was not syntax-checked with `nginx -t`. Run `nginx -t` in the container before relying on it.

### Make Astro trust the proxy

Astro ignores `X-Forwarded-Host` unless the host matches `security.allowedDomains` (documented since 5.14.2; "when not configured, X-Forwarded-Host headers are not trusted"). Without it, absolute URLs and the `checkOrigin` comparison use the server's own idea of the host. In the capstone test the origin was `http://localhost:4403` even though the request used `127.0.0.1`; behind nginx a browser at `https://example.com` would send `Origin: https://example.com`, which would be rejected for forms until you configure:

```js
export default defineConfig({
  site: "https://example.com",
  security: {
    allowedDomains: [{ hostname: "example.com", protocol: "https" }],
  },
});
```

Also forward `X-Forwarded-Proto` so the scheme is right. (A pattern without `port` allows any port in the host; check the installed `config.d.ts` for the full semantics.)

### TLS

Terminate TLS in nginx with certificates from Let's Encrypt (Certbot or the `acme` support in Caddy/Traefik). Caddy is the least work:

```text
example.com {
  encode gzip zstd
  reverse_proxy web:4403
}
```

(Not run here.)

### Brotli and caching static HTML

Add the `ngx_brotli` module for Brotli, or let a CDN (Cloudflare) compress. For prerendered HTML you can let nginx cache with `proxy_cache`, but remember on-demand pages are personalized; only cache the paths you know are public.

---

## 10. Environment Variables and Secrets in Production

| Kind | Declared as | Available when | Set it |
|---|---|---|---|
| Public client values | `envField.string({ context: "client", access: "public" })` or `PUBLIC_*` | Build time (inlined) | In the build environment/`--build-arg` |
| Public server values | `context: "server", access: "public"` | Build time | Build environment |
| Secrets | `context: "server", access: "secret"` | **Runtime** | `docker run -e`, Compose `environment:`, platform secret store |

Example from the capstone: `ADMIN_PASSWORD` is a server secret with a development default (`letmein`). In production there must be **no default**; remove `default` and the app will fail on first use when the variable is missing (or use `validateSecrets: true` to validate at build time).

```js
env: {
  schema: {
    ADMIN_PASSWORD: envField.string({ context: "server", access: "secret" }),
  },
  validateSecrets: true,
},
```

### Where secrets live

| Platform | Mechanism |
|---|---|
| GitHub Actions | Repository/Environment secrets, referenced as `${{ secrets.NAME }}` |
| Docker Compose | `.env` file next to the compose file (not committed) or `docker compose --env-file` |
| Docker Swarm / Kubernetes | Secrets / `Secret` objects mounted as env or files |
| Vercel/Netlify/Cloudflare | Project environment variables UI/CLI |
| VPS with systemd | `EnvironmentFile=/etc/myapp.env` with mode `600` |

Rules: never commit secrets, never `ARG` or `ENV` a secret in a Dockerfile (it persists in image layers), rotate regularly, give each environment its own values.

### Cookies and `Secure`

Set cookies with `secure: true` in production. In the capstone's login action the cookie was `httpOnly`, `sameSite: "lax"`; add `secure: import.meta.env.PROD` once you serve over HTTPS.

### The session value is a demo

The capstone's `session=ok` cookie is intentionally trivial (a demo). In production sign a token or use `Astro.session` with a shared driver; see the security note.

---

## 11. GitHub Actions: Build, Test and Deploy

### The CI workflow shipped with the capstone

```yaml
name: CI
on:
  push: { branches: [main] }
  pull_request:
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 24, cache: npm }
      - run: npm ci
      - run: npx astro check
      - run: npm test
      - run: npm run build
      - run: npx playwright install --with-deps chromium
      - run: npm run test:e2e
  docker:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions: { contents: read, packages: write }
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with: { registry: ghcr.io, username: "${{ github.actor }}", password: "${{ secrets.GITHUB_TOKEN }}" }
      - uses: docker/build-push-action@v6
        with: { context: ., push: true, tags: "ghcr.io/${{ github.repository }}:latest" }
```

Verified: the YAML parses (PyYAML loaded it and listed the jobs `test` and `docker` with the steps above) and each command it runs locally succeeded on this machine: `astro check` (0 errors), `vitest run` (all tests passed), `astro build`, and the Playwright suite against the built server. **The workflow itself was not run on GitHub**, so action versions (`@v4`, `@v3`, `@v6`) are as of writing; check the marketplace for current majors.

### A deploy job via SSH

Pushing an image and pulling it on a VPS:

```yaml
  deploy:
    needs: docker
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          key: ${{ secrets.SSH_KEY }}
          script: |
            cd /srv/app
            docker compose pull web
            docker compose up -d web
            docker image prune -f
```

(Illustrative; not run.) Use a GitHub **Environment** named `production` with required reviewers to add a manual approval gate and environment-scoped secrets.

### Pipeline design principles

| Principle | How |
|---|---|
| Fail fast | `astro check` and unit tests before the slow e2e job |
| Same Node as production | `node-version: 24` in CI and `node:24-alpine` in Docker |
| Cache | `setup-node` with `cache: npm`; Docker `cache-from: type=gha` |
| Reproducible | `npm ci` and a committed lockfile |
| Least privilege | `permissions:` per workflow/job |
| One artifact | Build once, promote the same image to staging and production |
| Concurrency | `concurrency: group: deploy, cancel-in-progress: false` so two deploys never overlap |

### Caching Playwright browsers

```yaml
      - uses: actions/cache@v4
        id: pw-cache
        with:
          path: ~/.cache/ms-playwright
          key: pw-${{ runner.os }}-${{ hashFiles('package-lock.json') }}
      - run: npx playwright install --with-deps chromium
```

### Lighthouse CI (optional)

Add a step running `npx @lhci/cli autorun` against the built server (performance note, section 15). Not run locally.

### Dependency updates

Enable Dependabot or Renovate for npm and GitHub Actions. Group the `astro` and `@astrojs/*` updates in one PR so peer ranges stay consistent.

---

## 12. Preview Deployments

A preview deployment gives every pull request its own URL so reviewers can try the change.

| Platform | How |
|---|---|
| Vercel, Netlify, Cloudflare Pages | Automatic for each PR/branch |
| GitHub Pages | Not built in; publish PR builds to a `pr-123/` path (set `base`) or use a third-party action |
| Docker/VPS | Deploy each PR to a subdomain with Compose project names |

A DIY preview using Compose and a unique project name:

```yaml
  preview:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: |
          docker build -t app:pr-${{ github.event.number }} .
          # ship to the server and run: docker compose -p pr-${{ github.event.number }} up -d
```

Preview checklist:

- Use a different `site` per preview or `--site` on the CLI so canonical URLs and sitemaps match.
- **Block indexing** on previews: `<meta name="robots" content="noindex">` or the `X-Robots-Tag: noindex` header, and disallow in `robots.txt` (the capstone's `robots.txt.ts` can read an environment flag).
- Use separate secrets and data (never production data) for previews.
- Clean up preview resources when the PR closes.

---

## 13. Zero-Downtime Releases and Rollbacks

### Static hosts

Atomic deploys are built in: the new version is switched when fully uploaded; rollback is one click (Netlify, Vercel, Cloudflare). Hashed filenames keep old HTML working while the cache refreshes.

### Node containers

- Tag images with the git SHA (`ghcr.io/org/app:abc1234`), not only `latest`, so you can roll back by redeploying the previous tag.
- Use a rolling update: start the new container, wait for the health check, switch traffic, stop the old one. Compose alone restarts a container (short downtime); for real zero downtime use two replicas behind nginx/Traefik, Docker Swarm, Kubernetes, or a platform such as Fly.io/Render.
- Version skew: users with an old page open may request old hashed assets that no longer exist. Keep the previous `_astro` assets for a short time, or put the assets on a CDN (`build.assetsPrefix`) that retains old files.
- **State**: the capstone keeps counters in memory, which resets on every release. Anything that must survive a deploy belongs in a database or Redis.
- With several instances, use a shared session driver (`sessionDrivers.redis(...)`) and the same `ASTRO_KEY`.

### Database migrations

Run migrations as a separate step before switching traffic, and make them backwards compatible (expand, migrate, contract) so the old and new versions can run side by side.

---

## 14. Monitoring, Logging and Health Checks

### Health endpoint

The capstone exposes `/api/health`:

```ts
// src/pages/api/health.ts
import type { APIRoute } from "astro";
export const prerender = false;
export const GET: APIRoute = () => Response.json({ status: "ok", time: new Date().toISOString() });
```

Real output:

```text
$ curl -si http://127.0.0.1:4403/api/health
HTTP/1.1 200 OK
content-type: application/json
server-timing: app;dur=1.5
...
{"status":"ok","time":"2026-12-17T11:56:26.977Z"}
```

Use it for Docker `HEALTHCHECK`, load balancer checks and uptime monitors. For a deeper check (database reachable) add a `/api/ready` endpoint that queries the database; keep `/api/health` shallow so a slow database does not make the load balancer kill healthy containers.

### Server-Timing

The capstone's `logger` middleware adds a `Server-Timing: app;dur=...` header to every response (`app;dur=18.7` for the home page). Browsers show it in DevTools and RUM tools can collect it. It costs nothing.

### Logs

Astro's server logs to stdout/stderr, which Docker collects:

```bash
docker compose logs -f web
```

For structured logs use the `logger` config (`astro/logger/json`, exported by the installed package) or log JSON lines from your middleware:

```ts
console.log(JSON.stringify({ level: "info", path: context.url.pathname, status: response.status, ms }));
```

Ship logs with your platform's driver (Loki, CloudWatch, Datadog).

### Error tracking

Sentry (and similar) work from middleware and endpoints; capture exceptions in a top-level `try/catch` middleware:

```ts
const errors = defineMiddleware(async (context, next) => {
  try { return await next(); }
  catch (err) { /* Sentry.captureException(err) */ throw err; }
});
```

(Sentry itself was not integrated here.)

### Metrics and alerts

| What | Tool |
|---|---|
| Uptime and status codes | UptimeRobot, Better Stack, Pingdom against `/api/health` |
| Real-user Core Web Vitals | `web-vitals` library to an endpoint, or Cloudflare/Vercel analytics |
| Container CPU/memory | `docker stats`, Prometheus + cAdvisor |
| Synthetic checks | Scheduled Playwright or `curl` GitHub Action hitting key pages |
| Deployment markers | Annotate your monitoring tool from the deploy job |

A one-line smoke test usable in CI after a deploy:

```bash
curl -fsS https://example.com/api/health | grep '"status":"ok"'
```

---

## 15. Security Checklist for Production

| Item | Action |
|---|---|
| HTTPS everywhere | TLS at the proxy, HSTS header |
| Security headers | `Content-Security-Policy` (via `security.csp`), `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`, frame protection |
| Secrets | Runtime env only, none in the repo or image layers |
| `security.checkOrigin` | Keep it `true` (default) |
| `allowedDomains` | Configure behind proxies |
| Cookies | `httpOnly`, `secure`, `sameSite`, short `maxAge` |
| Rate limiting | At nginx (`limit_req`) or middleware for login/contact |
| Dependencies | `npm audit`, Dependabot; the capstone's `npm i` reported audit findings (run `npm audit` and review them) |
| Container | Non-root user, read-only filesystem where possible, no `latest` base tags in production |
| Admin areas | Auth in middleware **and** `noindex` |
| Action body size | `security.actionBodySizeLimit` (default 1 MB) |

CSP in practice: with `security.csp` Astro emitted a `<meta http-equiv="content-security-policy">` containing per-page script/style hashes, and warned that Shiki's inline styles are incompatible, so combine CSP with `markdown.syntaxHighlight: "prism"`. For header-based CSP on a static host, configure the host's headers instead.

---

## 16. Common Mistakes and Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Node.js v22.22.3 is not supported by Astro!` in CI/host | Platform default Node is older than `>=22.23.4` | Set `NODE_VERSION`/`node-version` to 24 |
| GitHub Pages site has no CSS | Missing `base` | Set `base: "/REPO"` and use `BASE_URL` |
| Container starts but is unreachable | Bound to `localhost` | `HOST=0.0.0.0` |
| Forms return 403 `Cross-site POST form submissions are forbidden` behind a proxy | Origin mismatch | Set `site`, `security.allowedDomains`, forward `X-Forwarded-Host`/`Proto` |
| Env var change has no effect | It was a public/build-time value | Rebuild, or make it a server secret |
| `astro check` hangs in CI | `@astrojs/check` and `typescript` not installed | Add them to devDependencies |
| 404 for assets after deploy | Old HTML cached with old hashed asset names | Long cache only for hashed files; HTML revalidates; keep old assets briefly |
| Memory grows | In-memory caches (`memoryCache`, module maps) | Bound them or move to Redis |
| Sessions lost on deploy | Filesystem session driver inside an ephemeral container | Use a shared driver (Redis) |
| Playwright cannot find the browser in CI | Browsers not installed | `npx playwright install --with-deps chromium` |
| Build works locally, fails in Docker | Different Node, missing system libs, case-sensitive file names | Match Node versions; test on Linux |
| Large image | Dev dependencies in the runtime stage | Multi-stage build, `--omit=dev` |

---

## Quick Cheat Sheet

| Task | Command or config |
|---|---|
| Build | `npm run build` (`astro build`) |
| Run the Node server | `HOST=0.0.0.0 PORT=4403 node dist/server/entry.mjs` |
| Preview locally | `npx astro preview` (background in Astro 7), `astro preview status|stop|logs` |
| GitHub Pages | `site` + `base: "/REPO"`, `withastro/action`, `actions/deploy-pages` |
| Netlify | `netlify.toml` with `command`, `publish = "dist"`, `NODE_VERSION` |
| Cloudflare Pages | Preset Astro, output `dist`, `NODE_VERSION`; `wrangler pages deploy dist` |
| Vercel | `@astrojs/vercel` (adapter) or auto-detect for static |
| Node adapter | `adapter: node({ mode: "standalone" })` |
| Docker | Multi-stage: `deps`, `build`, `runtime` with `npm ci --omit=dev`, `USER node`, `HOST=0.0.0.0` |
| Compose secret check | `${VAR:?message}`; verify with `docker compose config` |
| Reverse proxy | nginx `proxy_pass`, forward `Host`, `X-Forwarded-*`; gzip/brotli at the proxy |
| Trust the proxy | `security.allowedDomains: [{ hostname, protocol }]` |
| Secrets | `envField.string({ context: "server", access: "secret" })`, set at runtime |
| Shared key across builds | `astro create-key`, `ASTRO_KEY` |
| CI order | `npm ci`, `astro check`, tests, `build`, e2e, docker build/push, deploy |
| Smoke test | `curl -fsS $URL/api/health` |
| Rollback | Redeploy the previous image tag or the platform's previous deployment |

---

## Practice Questions

**Q1. What do `dist/client` and `dist/server` contain after building with `@astrojs/node`, and what must a container include to run the app?**

<details><summary>Answer</summary>

`dist/client` holds prerendered pages (HTML, `rss.xml`, `robots.txt`, sitemaps) and the hashed `_astro` assets; `dist/server` holds `entry.mjs` and the server chunks that handle on-demand routes. The container needs both directories plus production `node_modules` (and `package.json`). The capstone ran with only `dist/`, the lockfile and `npm ci --omit=dev`.

</details>

**Q2. Your GitHub project page loads without CSS. What is wrong and how do you fix it?**

<details><summary>Answer</summary>

The site is served under `https://USER.github.io/REPO/` but the config has no `base`, so absolute paths like `/_astro/...` point to the domain root. Set `site: "https://USER.github.io"` and `base: "/REPO"`, and build your own links and image URLs with `import.meta.env.BASE_URL`.

</details>

**Q3. Why does the container's `Dockerfile` use `ENV HOST=0.0.0.0`?**

<details><summary>Answer</summary>

The Node adapter binds to `localhost` by default (the log said `Server listening on http://127.0.0.1:...` or `localhost`), which inside a container is not reachable from outside the container's network namespace. `HOST=0.0.0.0` binds all interfaces so Docker port mapping or an nginx upstream can connect.

</details>

**Q4. Which values are fixed at build time and which are read at runtime, and how does that affect a Docker image?**

<details><summary>Answer</summary>

Public values (`client`/`public` and `server`/`public` fields, `PUBLIC_*`, `import.meta.env`) are inlined at build time, so they must be supplied as build arguments and change only by rebuilding. `server`/`secret` fields from `astro:env/server` are read at runtime, so one image can be promoted through environments with different `-e` values. Never bake secrets into the image with `ARG` or `ENV`.

</details>

**Q5. A form `POST` works on `localhost` but returns `Cross-site POST form submissions are forbidden` behind nginx. Why, and what do you configure?**

<details><summary>Answer</summary>

Astro's `checkOrigin` compares the request `Origin` header with the origin it computes for itself. Without `security.allowedDomains`, Astro ignores `X-Forwarded-Host`, so behind a proxy it computes the internal host and the browser's `Origin: https://example.com` does not match. Configure `security.allowedDomains: [{ hostname: "example.com", protocol: "https" }]`, set `site`, and make nginx forward `Host`, `X-Forwarded-Host` and `X-Forwarded-Proto`.

</details>

**Q6. Why can the Node adapter alone not meet your performance goals, and where do you add the missing piece?**

<details><summary>Answer</summary>

It sets good caching headers (immutable for hashed assets, ETag revalidation for HTML) but does not compress responses (a gzip request returned the uncompressed 211,945-byte JS file). Add compression (gzip/Brotli) at nginx, Caddy or a CDN, and optionally cache static paths at the proxy.

</details>

**Q7. What is the purpose of each stage in the multi-stage Dockerfile?**

<details><summary>Answer</summary>

`deps` installs all dependencies from the lockfile and is cached until `package*.json` changes. `build` copies the source and node_modules and runs `npm run build`. `runtime` starts from a clean base, installs only production dependencies, copies only `dist` from the build stage, drops root (`USER node`), sets `HOST/PORT`, defines a `HEALTHCHECK` and runs `node dist/server/entry.mjs`. Dev tools and source never ship in the final image.

</details>

**Q8. How did the notes verify the Docker and CI pieces despite no Docker daemon and no GitHub runner, and what remains unverified?**

<details><summary>Answer</summary>

The runtime stage steps were reproduced outside Docker (clean directory, `npm ci --omit=dev`, `node dist/server/entry.mjs`, `/api/health` returned 200), `docker compose config` validated the Compose file including the required-variable error, PyYAML parsed the CI workflow, and each command in it was run locally. Unverified: `docker build`, container health checks, nginx configuration (`nginx -t`), the GitHub Actions workflow itself, and any cloud deployment.

</details>

**Q9. How do you design a rollback strategy for the Node deployment?**

<details><summary>Answer</summary>

Tag every image with the commit SHA and keep previous tags in the registry; the deploy job pulls a specific tag so rollback is redeploying the previous one. Keep database migrations backward compatible, keep old hashed assets available briefly (or serve them from a CDN) so open pages still work, use a shared session store and a shared `ASTRO_KEY`, and gate the switch on the `/api/health` check.

</details>

**Q10. What belongs in a smoke test after deployment and what makes a good health endpoint?**

<details><summary>Answer</summary>

A smoke test calls the health endpoint and a few key pages (home, a blog post, login redirect) and fails the pipeline on non-200 responses or missing text, for example `curl -fsS $URL/api/health | grep '"status":"ok"'`. A health endpoint is cheap, unauthenticated, returns a small JSON body and status 200 when the process can serve requests; keep a separate readiness endpoint for dependency checks such as the database.

</details>
