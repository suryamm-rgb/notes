# Next.js Deployment

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Deployment Options at a Glance](#1-deployment-options-at-a-glance)
2. [Understanding `next build` Output](#2-understanding-next-build-output)
3. [Deploying to Vercel](#3-deploying-to-vercel)
4. [Preview Deployments and Environments](#4-preview-deployments-and-environments)
5. [Environment Variables](#5-environment-variables)
6. [Self-Hosting with `next start`](#6-self-hosting-with-next-start)
7. [Docker with `output: 'standalone'`](#7-docker-with-output-standalone)
8. [Reverse Proxy with nginx](#8-reverse-proxy-with-nginx)
9. [Node Server vs Static Export](#9-node-server-vs-static-export)
10. [ISR, Caching, and Cache Handlers on Self-Host](#10-isr-caching-and-cache-handlers-on-self-host)
11. [CDN and Asset Delivery](#11-cdn-and-asset-delivery)
12. [CI/CD Pipelines](#12-cicd-pipelines)
13. [Monitoring, Logging, and Health Checks](#13-monitoring-logging-and-health-checks)
14. [Deployment Adapters and Other Platforms](#14-deployment-adapters-and-other-platforms)
15. [Production Checklist and Troubleshooting](#15-production-checklist-and-troubleshooting)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

---

## 1. Deployment Options at a Glance

A Next.js app can run in several ways, depending on which features you use.

| Option | What runs | Supports | Typical hosts |
|--------|-----------|----------|---------------|
| Managed platform | Serverless and edge functions plus CDN | Everything, zero config | Vercel, Netlify, Cloudflare (via adapters), AWS Amplify |
| Node.js server | `next start` process | Everything | VPS, EC2, bare metal, PaaS (Render, Railway, Fly.io) |
| Docker container | Same Node server in an image | Everything | Kubernetes, ECS, Cloud Run, Fly.io, any container host |
| Static export | Plain HTML, CSS, JS files | Subset: no server features | S3 + CloudFront, GitHub Pages, any static host |

### 1.1 Feature support matrix

| Feature | Vercel | Node/Docker | Static export |
|---------|:------:|:-----------:|:-------------:|
| Static pages (SSG) | Yes | Yes | Yes |
| Server rendering (SSR) | Yes | Yes | No |
| Route Handlers | Yes | Yes | GET only, static |
| Server Actions | Yes | Yes | No |
| Middleware | Yes | Yes | No |
| ISR / revalidation | Yes | Yes | No |
| Image optimization | Built in | Built in (needs `sharp`) | Needs custom loader |
| Streaming | Yes | Yes (needs proxy care) | No |
| `cookies()`/`headers()` | Yes | Yes | No |

Pick the simplest option that supports your features. Most apps with a backend, auth, or personalization need a server runtime.

---

## 2. Understanding `next build` Output

### 2.1 Build and start

```bash
npm run build   # next build
npm run start   # next start (production server)
```

`next build` compiles, type-checks, lints (depending on config), generates static pages, and writes everything to `.next/`.

### 2.2 The route table

```text
Route (app)                              Size     First Load JS
┌ ○ /                                    1.2 kB         105 kB
├ ○ /about                               142 B          104 kB
├ ƒ /dashboard                           2.1 kB         110 kB
├ ● /blog/[slug]                         180 B          104 kB
├   ├ /blog/hello
├   └ /blog/world
└ ƒ /api/users                           0 B               0 B

○  (Static)   prerendered as static content
●  (SSG)      prerendered as static HTML (uses generateStaticParams)
ƒ  (Dynamic)  server-rendered on demand
```

Read it before every release. A page you expected to be static showing `ƒ` means it uses request-time data.

### 2.3 What is in `.next/`

| Path | Purpose |
|------|---------|
| `.next/server/` | Server code and prerendered HTML/RSC payloads |
| `.next/static/` | Client JS, CSS, media (immutable, hashed names) |
| `.next/cache/` | Build cache, image cache, fetch cache (persist between builds when possible) |
| `.next/standalone/` | Created when `output: 'standalone'` is set |

### 2.4 Build ID and skew

Each build has a build ID. If client assets from an old build talk to a server from a new build, you get version skew (missing chunks, failed Server Action IDs). Mitigate with:

- Keeping old static assets available for some time after a deploy.
- Using atomic deployments (Vercel does) or blue/green rollouts.
- Setting `deploymentId` in `next.config.ts` so the client can detect mismatch and fetch with the right version.

```ts
// next.config.ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  generateBuildId: async () => process.env.GIT_SHA ?? 'dev',
}

export default nextConfig
```

For multi-instance deploys, use the same build ID everywhere (build once, deploy the same artifact to every instance).

---

## 3. Deploying to Vercel

Vercel is built by the creators of Next.js and supports all features with zero configuration.

### 3.1 The flow

1. Push your code to GitHub, GitLab, or Bitbucket.
2. In the Vercel dashboard choose "Add New Project" and import the repository.
3. Vercel detects Next.js and fills in the build command (`next build`), output directory, and install command.
4. Add environment variables.
5. Deploy. You get a production URL (`your-app.vercel.app`).
6. Every push to the production branch deploys to production; every other branch or pull request gets a preview.

### 3.2 CLI deploys

```bash
npm install -g vercel
vercel login
vercel          # preview deployment
vercel --prod   # production deployment
vercel env pull .env.local   # download env vars for local development
```

### 3.3 What Vercel does with your build

| Next.js output | Becomes |
|----------------|---------|
| Static pages and assets | Served from the global CDN |
| Dynamic routes, Route Handlers, Server Actions | Serverless functions (Node.js runtime) |
| Middleware, `runtime = 'edge'` routes | Edge functions |
| ISR pages | CDN cache with background regeneration |
| `next/image` | Image optimization service |

### 3.4 `vercel.json`

Most projects need none. Common options:

```json
{
  "regions": ["iad1"],
  "functions": {
    "app/api/report/route.ts": { "maxDuration": 60 }
  },
  "crons": [{ "path": "/api/cron/cleanup", "schedule": "0 3 * * *" }]
}
```

Prefer to set route-level config in code when possible:

```ts
// app/api/report/route.ts
export const maxDuration = 60
export const runtime = 'nodejs'
export const preferredRegion = 'iad1'
```

Place functions in the same region as your database to avoid cross-region latency on every query.

### 3.5 Domains, redirects, and headers

Domains are set in the dashboard. Redirects and headers can live in `next.config.ts`, which works on every host:

```ts
const nextConfig: NextConfig = {
  async redirects() {
    return [{ source: '/old-blog/:slug', destination: '/blog/:slug', permanent: true }]
  },
  async headers() {
    return [
      {
        source: '/(.*)',
        headers: [
          { key: 'X-Content-Type-Options', value: 'nosniff' },
          { key: 'X-Frame-Options', value: 'DENY' },
          { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
        ],
      },
    ]
  },
}
```

### 3.6 Platform features worth knowing

- Rollbacks: promote an earlier deployment to production instantly.
- Analytics and Speed Insights: first-party web vitals reporting.
- Function logs and runtime logs in the dashboard.
- Cron jobs, KV/Blob/Postgres storage integrations.
- Skew Protection: keeps old clients on matching server versions.
- Costs scale with usage (function time, bandwidth, image optimizations). Watch dynamic rendering and image counts.

---

## 4. Preview Deployments and Environments

### 4.1 What they are

Every branch and pull request gets its own immutable URL such as `my-app-git-feature-x-team.vercel.app`. Reviewers can click it, test it, and comment on it before merging.

### 4.2 Three environments

| Environment | Triggered by | Typical use |
|-------------|--------------|-------------|
| Production | Pushes or merges to the production branch | Real users |
| Preview | Other branches and PRs | Review, QA, e2e tests |
| Development | `vercel dev` / `next dev` locally | Local work |

Environment variables are scoped per environment, so previews can use a staging database while production uses the real one.

### 4.3 Protecting previews

- Enable Deployment Protection (password or Vercel authentication) so previews are not public.
- Use `robots` headers for previews: `X-Robots-Tag: noindex` when `VERCEL_ENV !== 'production'`.

```ts
// app/robots.ts
import type { MetadataRoute } from 'next'

export default function robots(): MetadataRoute.Robots {
  if (process.env.VERCEL_ENV !== 'production') {
    return { rules: { userAgent: '*', disallow: '/' } }
  }
  return {
    rules: { userAgent: '*', allow: '/' },
    sitemap: 'https://example.com/sitemap.xml',
  }
}
```

### 4.4 Useful system variables

| Variable | Meaning |
|----------|---------|
| `VERCEL_ENV` | `production`, `preview`, or `development` |
| `VERCEL_URL` | Deployment domain without protocol |
| `VERCEL_GIT_COMMIT_SHA` | Commit hash |
| `VERCEL_GIT_COMMIT_REF` | Branch name |

Do not use `VERCEL_URL` as your canonical site URL; it changes per deployment. Use a stable `NEXT_PUBLIC_SITE_URL` for production.

### 4.5 Preview databases

A common pattern is database branching (Neon, PlanetScale, Supabase branches) so each preview gets isolated data. Wire it through a build step or integration that sets `DATABASE_URL` for the preview.

### 4.6 Running e2e against previews

In CI, wait for the deployment URL, then run Playwright with `baseURL` set to it. This tests the real platform with real env vars.

---

## 5. Environment Variables

### 5.1 File precedence

Next.js loads these files, later ones win for the matching mode:

| File | When |
|------|------|
| `.env` | Always |
| `.env.local` | Always except test, git-ignored |
| `.env.development`, `.env.production`, `.env.test` | Per mode |
| `.env.development.local`, `.env.production.local` | Per mode, git-ignored |

Real process environment variables always override files. Commit `.env` with safe defaults only; never commit `.env.local` or secrets.

### 5.2 Public vs server-only

```bash
# .env.local
DATABASE_URL=postgres://user:pass@localhost:5432/app
STRIPE_SECRET_KEY=sk_test_xxx
NEXT_PUBLIC_API_BASE=https://api.example.com
```

- Variables prefixed `NEXT_PUBLIC_` are inlined into the browser bundle at build time. Anyone can read them.
- All others are available only in server code.

```ts
// server only
const db = process.env.DATABASE_URL

// in client code this is replaced by the literal string at build time
const base = process.env.NEXT_PUBLIC_API_BASE
```

### 5.3 Build-time vs run-time

`NEXT_PUBLIC_*` values are frozen into the JavaScript at **build** time. Changing them later on the server does nothing for already-built client code. This matters for Docker: building one image and promoting it across environments means public values must be identical, or you need runtime configuration.

Server-side values read from `process.env` at request time work at runtime, but only if the code runs dynamically. In statically generated pages, the value was read at build time.

### 5.4 Runtime config for one image, many environments

Options:

1. Fetch public config from a server endpoint at runtime:

```ts
// app/api/config/route.ts
export const dynamic = 'force-dynamic'

export function GET() {
  return Response.json({
    apiBase: process.env.API_BASE,
    featureFlags: process.env.FEATURE_FLAGS?.split(',') ?? [],
  })
}
```

2. Read variables in a Server Component and pass them as props. Mark the route dynamic (call `await connection()` from `next/server`, or use `cookies()`) so it reads env at request time:

```tsx
import { connection } from 'next/server'

export default async function Page() {
  await connection() // opt into dynamic rendering
  const apiBase = process.env.API_BASE
  return <ClientApp apiBase={apiBase!} />
}
```

3. Rebuild per environment (simple, but breaks "build once").

### 5.5 Validate at startup

```ts
// lib/env.ts
import { z } from 'zod'

const schema = z.object({
  DATABASE_URL: z.string().url(),
  AUTH_SECRET: z.string().min(32),
  NEXT_PUBLIC_SITE_URL: z.string().url(),
})

export const env = schema.parse(process.env)
```

Import it from `instrumentation.ts` so a missing variable fails the process at boot instead of at the first request:

```ts
// instrumentation.ts
export async function register() {
  if (process.env.NEXT_RUNTIME === 'nodejs') {
    await import('./lib/env')
  }
}
```

### 5.6 Secrets management

- Never put secrets in `NEXT_PUBLIC_*`, in client components, or in Git.
- On Vercel use the dashboard or `vercel env`; on Kubernetes use Secrets; on AWS use Secrets Manager or Parameter Store; on Docker pass at runtime with `--env-file` or orchestrator secrets, never bake into the image with `ARG` or `ENV`.
- Rotate secrets that were ever exposed.

### 5.7 Loading env outside Next

For scripts (migrations, seed) use `@next/env`:

```ts
import { loadEnvConfig } from '@next/env'
loadEnvConfig(process.cwd())
```

---

## 6. Self-Hosting with `next start`

### 6.1 Minimal steps on a Linux server

```bash
# on the server
git clone <repo> app && cd app
npm ci
npm run build
NODE_ENV=production PORT=3000 npm run start
```

`next start` runs a Node HTTP server that serves the prerendered pages, runs dynamic routes, handles image optimization, and executes middleware.

### 6.2 Keep it running with systemd

```ini
# /etc/systemd/system/nextapp.service
[Unit]
Description=Next.js app
After=network.target

[Service]
Type=simple
User=nextapp
WorkingDirectory=/srv/nextapp
EnvironmentFile=/etc/nextapp.env
Environment=NODE_ENV=production
Environment=PORT=3000
Environment=HOSTNAME=127.0.0.1
ExecStart=/usr/bin/node node_modules/next/dist/bin/next start
Restart=always
RestartSec=5
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now nextapp
journalctl -u nextapp -f
```

PM2 is an alternative:

```bash
npm install -g pm2
pm2 start npm --name nextapp -- start
pm2 save && pm2 startup
```

### 6.3 Port and host

```bash
next start -p 4000 -H 0.0.0.0
```

Bind to `127.0.0.1` when behind a reverse proxy on the same machine.

### 6.4 Things you must handle yourself

| Concern | What to do |
|---------|-----------|
| TLS | Terminate at a reverse proxy or load balancer |
| Compression | Next compresses by default; if your proxy compresses, set `compress: false` |
| Caching of static assets | Serve `/_next/static` with long immutable headers (Next sets them), put a CDN in front |
| Multiple instances | Shared cache for ISR and image cache (section 10) |
| Zero-downtime deploys | Start new instance, health check, switch proxy, drain old |
| Graceful shutdown | Handle `SIGTERM`; Next handles it, set `NEXT_MANUAL_SIG_HANDLE=true` to manage it yourself |
| Log collection | stdout to journald or a log shipper |
| Memory limits | Set `--max-old-space-size` appropriately for the container size |

### 6.5 Custom server

You can embed Next in your own Node HTTP server, but it disables some optimizations (and is unsupported on Vercel). Prefer middleware, Route Handlers, and rewrites; use a custom server only when you must.

---

## 7. Docker with `output: 'standalone'`

### 7.1 What standalone does

`output: 'standalone'` makes `next build` trace the files each page actually needs and copy only those, plus a minimal `server.js`, into `.next/standalone`. This shrinks images from over 1 GB to roughly 100-200 MB because `node_modules` is pruned to what is used.

```ts
// next.config.ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  output: 'standalone',
}

export default nextConfig
```

After the build:

```text
.next/standalone/
├── server.js
├── package.json
├── node_modules/   (only traced dependencies)
└── .next/          (server build output)
```

You must copy `public/` and `.next/static/` yourself; they are not included in standalone, because the CDN is expected to serve them (but your Node server can serve them too, as below).

### 7.2 Multi-stage Dockerfile

```dockerfile
# syntax=docker/dockerfile:1

ARG NODE_VERSION=22-alpine

# ---------- deps: install dependencies ----------
FROM node:${NODE_VERSION} AS deps
RUN apk add --no-cache libc6-compat
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci

# ---------- builder: compile the app ----------
FROM node:${NODE_VERSION} AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

# Public variables are inlined at build time
ARG NEXT_PUBLIC_API_BASE
ENV NEXT_PUBLIC_API_BASE=$NEXT_PUBLIC_API_BASE
ENV NEXT_TELEMETRY_DISABLED=1

RUN npm run build

# ---------- runner: minimal runtime image ----------
FROM node:${NODE_VERSION} AS runner
WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1
ENV PORT=3000
ENV HOSTNAME=0.0.0.0

RUN addgroup --system --gid 1001 nodejs \
 && adduser --system --uid 1001 nextjs

# Static files, served by the standalone server
COPY --from=builder /app/public ./public

# Standalone output, with correct ownership
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

# Writable cache directory for ISR and image optimization
RUN mkdir -p .next/cache && chown -R nextjs:nodejs .next

USER nextjs
EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=3s --start-period=20s --retries=3 \
  CMD wget -qO- http://127.0.0.1:3000/api/health || exit 1

CMD ["node", "server.js"]
```

Key details:

- `HOSTNAME=0.0.0.0` is needed so the server listens on all interfaces inside the container. Without it, the standalone server may bind to the container hostname and be unreachable through the port mapping.
- The non-root user limits damage if the app is compromised.
- Secrets are **not** baked in; pass them at runtime.
- `libc6-compat` helps some native modules on Alpine; if you hit compatibility problems with `sharp` or other binaries, use a `-slim` Debian-based image.

### 7.3 `.dockerignore`

```text
node_modules
.next
.git
.env*
Dockerfile
docker-compose*.yml
npm-debug.log
README.md
coverage
e2e
playwright-report
```

Ignoring `.env*` prevents local secrets from entering the build context.

### 7.4 Build and run

```bash
docker build -t myapp:1.0 --build-arg NEXT_PUBLIC_API_BASE=https://api.example.com .
docker run -d --name myapp -p 3000:3000 --env-file .env.production myapp:1.0
docker logs -f myapp
```

### 7.5 docker-compose with a database

```yaml
# docker-compose.yml
services:
  web:
    build:
      context: .
      args:
        NEXT_PUBLIC_API_BASE: https://api.example.com
    ports: ['3000:3000']
    environment:
      DATABASE_URL: postgres://app:secret@db:5432/app
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: app
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U app']
      interval: 5s
      retries: 5

volumes:
  pgdata:
```

The credentials here are for a local example; in real deployments use secrets from your orchestrator.

### 7.6 Monorepos and file tracing

In a monorepo, set the tracing root so files outside the app folder are included:

```ts
import path from 'node:path'

const nextConfig: NextConfig = {
  output: 'standalone',
  outputFileTracingRoot: path.join(__dirname, '../../'),
}
```

If a dependency is missing at runtime, add it explicitly:

```ts
outputFileTracingIncludes: {
  '/api/pdf': ['./fonts/**/*'],
},
```

### 7.7 Image size tips

- Use Alpine or distroless runtime stages.
- Keep `devDependencies` out of the final image (standalone does this).
- Order Dockerfile layers so dependency installation caches well.
- Use BuildKit cache mounts.
- Pin the Node major version to match development.

### 7.8 Health endpoint

```ts
// app/api/health/route.ts
export const dynamic = 'force-dynamic'

export function GET() {
  return Response.json({ status: 'ok', time: new Date().toISOString() })
}
```

For readiness checks, also ping the database; keep liveness checks cheap.

### 7.9 Container platforms

- Cloud Run, ECS Fargate, Azure Container Apps, Fly.io, and Kubernetes all run this image as-is.
- Remember that `NEXT_PUBLIC_*` was baked at build time.
- Use a shared cache handler if you run more than one replica (section 10).

---

## 8. Reverse Proxy with nginx

### 8.1 Why a proxy

TLS termination, HTTP/2 or HTTP/3, compression, rate limiting, static-asset caching, and routing multiple apps on one host.

### 8.2 Basic configuration

```nginx
# /etc/nginx/conf.d/nextapp.conf
upstream nextapp {
    server 127.0.0.1:3000;
    keepalive 32;
}

server {
    listen 80;
    server_name example.com www.example.com;
    return 301 https://example.com$request_uri;
}

server {
    listen 443 ssl http2;
    server_name example.com;

    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    # Security headers (or set them in next.config.ts)
    add_header Strict-Transport-Security "max-age=63072000; includeSubDomains" always;

    # Long-lived cache for hashed build assets
    location /_next/static/ {
        proxy_pass http://nextapp;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        add_header Cache-Control "public, max-age=31536000, immutable";
    }

    # Streaming and SSE need buffering off
    location / {
        proxy_pass http://nextapp;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_buffering off;          # lets Suspense streaming reach the browser
        proxy_read_timeout 60s;
    }
}
```

### 8.3 Streaming caveat

With default `proxy_buffering on`, nginx collects the whole upstream response before sending it, which defeats React streaming. Turn it off (as above) or send `X-Accel-Buffering: no` from the app:

```ts
// next.config.ts
async headers() {
  return [{ source: '/:path*{/}?', headers: [{ key: 'X-Accel-Buffering', value: 'no' }] }]
}
```

### 8.4 Compression

If nginx gzips or brotli-compresses responses, disable Next's compression to avoid double work:

```ts
const nextConfig: NextConfig = { compress: false }
```

Some setups prefer compressing in Next and letting nginx pass through. Choose one place.

### 8.5 WebSockets

Next itself does not serve WebSockets for Route Handlers, but if you proxy a socket service or use HMR in dev behind nginx:

```nginx
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
```

### 8.6 Rate limiting

```nginx
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

location /api/ {
    limit_req zone=api burst=20 nodelay;
    proxy_pass http://nextapp;
}
```

### 8.7 Forwarded headers and trust

Next.js reads `X-Forwarded-*` headers to compute the public URL. Make sure your proxy sets them and that direct access to the Node port is blocked by a firewall so clients cannot spoof them.

### 8.8 Alternatives

Caddy (automatic HTTPS with a tiny config), Traefik (Docker/Kubernetes aware), HAProxy, or cloud load balancers (ALB, GCLB).

```text
# Caddyfile
example.com {
    reverse_proxy 127.0.0.1:3000
}
```

---

## 9. Node Server vs Static Export

### 9.1 Static export

Setting `output: 'export'` makes `next build` produce plain files in `out/` with no Node server needed.

```ts
// next.config.ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  output: 'export',
  trailingSlash: true,          // /about/index.html (friendlier on static hosts)
  images: { unoptimized: true }, // or use a custom image loader
  // basePath: '/my-repo',       // for GitHub Pages project sites
}

export default nextConfig
```

```bash
npm run build   # creates ./out
npx serve out   # preview locally
```

### 9.2 What works and what does not

Works:

- Server Components (rendered at build time).
- `generateStaticParams` for dynamic routes (every param must be listed; unknown routes 404 on the host).
- Client Components, client-side data fetching, `next/link` navigation.
- `GET` Route Handlers that produce static output (e.g. `sitemap.xml`, JSON).
- `next/font`, `next/script`, metadata.

Does not work (build error or no effect):

- Dynamic functions: `cookies()`, `headers()`, uncached `searchParams` in Server Components.
- Server Actions.
- Middleware, rewrites, redirects, and custom headers from `next.config.ts` (the static host must provide them).
- ISR and on-demand revalidation.
- Default image optimization (needs a loader such as Cloudinary or imgix).
- `dynamicParams = true` with unknown params.

### 9.3 Deploying static output

- S3 + CloudFront, Cloudflare Pages, Netlify, GitHub Pages, Firebase Hosting, nginx serving `out/`.
- Configure the host for clean URLs and a custom 404 (`out/404.html`).

```nginx
server {
    listen 80;
    root /var/www/out;
    location / {
        try_files $uri $uri.html $uri/ =404;
    }
    error_page 404 /404.html;
    location /_next/static/ {
        add_header Cache-Control "public, max-age=31536000, immutable";
    }
}
```

### 9.4 Choosing

| Question | Static export | Node server |
|----------|---------------|-------------|
| Content changes only on rebuild? | Fits | Overkill |
| Need auth, personalization, forms with server logic? | No | Yes |
| Want cheapest, simplest hosting? | Yes | More ops |
| Need ISR or revalidation? | No | Yes |
| Need middleware or redirects based on request? | No | Yes |
| Want SSR for fresh data per request? | No | Yes |

### 9.5 Hybrid approach

Host the marketing site as a static export and a separate backend API (any language) elsewhere. The static site calls the API from the browser. This is simple but loses the server-first advantages of the App Router.

---

## 10. ISR, Caching, and Cache Handlers on Self-Host

### 10.1 What ISR needs

Incremental Static Regeneration (revalidate on a timer or on demand) works with `next start` and in Docker. Next stores rendered pages and fetch results on disk in `.next/cache` (and in memory). On Vercel this is a managed distributed cache.

### 10.2 The multi-instance problem

With one instance everything is consistent. With several replicas (Kubernetes, autoscaling) each has its own local disk cache:

- `revalidatePath` or `revalidateTag` on instance A does not purge instance B.
- Users may see stale or inconsistent content depending on which replica serves them.
- Image optimization caches are duplicated per replica.

### 10.3 Custom cache handler

Next.js lets you plug in your own cache storage so all replicas share it (Redis, S3, DynamoDB, etc.).

```ts
// next.config.ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  cacheHandler: require.resolve('./cache-handler.js'),
  cacheMaxMemorySize: 0, // disable the default in-memory cache so only the shared one is used
}

export default nextConfig
```

```js
// cache-handler.js  (shape of a handler; use a maintained library in production)
const { createClient } = require('redis')

const client = createClient({ url: process.env.REDIS_URL })
client.connect().catch(console.error)

module.exports = class CacheHandler {
  constructor(options) {
    this.options = options
  }

  async get(key) {
    const raw = await client.get(`next:${key}`)
    return raw ? JSON.parse(raw) : null
  }

  async set(key, data, ctx) {
    const entry = { value: data, lastModified: Date.now(), tags: ctx.tags ?? [] }
    await client.set(`next:${key}`, JSON.stringify(entry))
    for (const tag of entry.tags) await client.sAdd(`next:tag:${tag}`, key)
  }

  async revalidateTag(tags) {
    const list = [tags].flat()
    for (const tag of list) {
      const keys = await client.sMembers(`next:tag:${tag}`)
      if (keys.length) await client.del(keys.map((k) => `next:${k}`))
      await client.del(`next:tag:${tag}`)
    }
  }

  resetRequestCache() {}
}
```

The exact interface has changed across versions (and newer releases add handlers for the `use cache` directive), so base a real implementation on the current docs or a maintained package such as `@neshca/cache-handler`. Treat the code above as an illustration of the concepts: `get`, `set`, tag-based invalidation.

### 10.4 Alternatives to a shared cache

- Run one instance (vertical scale) if traffic allows.
- Make pages fully dynamic or fully static and avoid ISR on multi-instance deployments.
- Put a CDN with purge APIs in front and trigger purges from your webhook after `revalidatePath`.
- Use sticky sessions (a weak solution; avoid).

### 10.5 Persisting `.next/cache` between builds

A cold CI build re-does work. Cache `.next/cache` in CI (see section 12) and, for Docker, use BuildKit cache mounts so build time and image optimization cache survive.

### 10.6 On-demand revalidation endpoints

```ts
// app/api/revalidate/route.ts
import { revalidateTag } from 'next/cache'
import { timingSafeEqual } from 'node:crypto'

export async function POST(request: Request) {
  const token = request.headers.get('x-revalidate-token') ?? ''
  const expected = process.env.REVALIDATE_TOKEN ?? ''
  const ok =
    token.length === expected.length &&
    expected.length > 0 &&
    timingSafeEqual(Buffer.from(token), Buffer.from(expected))
  if (!ok) return Response.json({ error: 'Unauthorized' }, { status: 401 })

  const { tag } = await request.json()
  revalidateTag(String(tag))
  return Response.json({ revalidated: true })
}
```

Call it from your CMS webhook. With multiple replicas, this only works across all of them with a shared cache handler.

### 10.7 `stale-while-revalidate` headers

Next.js sets `Cache-Control: s-maxage=N, stale-while-revalidate` on ISR pages so a CDN can serve stale content while the origin regenerates. Check that your CDN respects it.

---

## 11. CDN and Asset Delivery

### 11.1 What to cache where

| Content | Cache-Control | Notes |
|---------|---------------|-------|
| `/_next/static/**` | `public, max-age=31536000, immutable` | Filenames are content-hashed, set by Next |
| `/public/**` files | Default short; set long caching in `headers()` for versioned files | Not hashed, so use careful TTLs |
| Static HTML (SSG/ISR) | `s-maxage=...`, `stale-while-revalidate` | Safe to cache at the edge |
| Dynamic HTML | `private, no-store` | Do not cache personalized output |
| `/_next/image` | Cache TTL from `minimumCacheTTL` | Make sure the CDN caches by full query string |
| API JSON | You decide, explicit headers | |

### 11.2 `assetPrefix`

Serve static assets from a CDN domain while HTML comes from the origin:

```ts
const nextConfig: NextConfig = {
  assetPrefix: process.env.NODE_ENV === 'production' ? 'https://cdn.example.com' : undefined,
}
```

Upload `.next/static` to the CDN under `/_next/static` and `public/` as needed. Simpler: put the CDN in front of the whole origin and let it pull.

### 11.3 CDN in front of the whole site

Cloudflare, CloudFront, Fastly, or Akamai pointing at your origin:

- Respect origin `Cache-Control`.
- Vary properly (`Accept-Encoding`, and `Vary: RSC, Next-Router-State-Tree, Next-Router-Prefetch, Next-Url` for App Router responses that can be HTML or RSC at the same URL). Wrong `Vary` handling can cause the CDN to serve an RSC payload where HTML was expected.
- Bypass cache for requests carrying auth cookies when pages are personalized.

### 11.4 Image optimization behind a CDN

Image optimization is CPU-heavy. A CDN in front of `/_next/image` absorbs repeated requests. Alternatively use a loader for a dedicated image service:

```ts
// next.config.ts
images: {
  loader: 'custom',
  loaderFile: './lib/image-loader.ts',
}
```

```ts
// lib/image-loader.ts
export default function loader({ src, width, quality }: { src: string; width: number; quality?: number }) {
  return `https://img.example.com/${src}?w=${width}&q=${quality ?? 75}`
}
```

### 11.5 Compression and protocols

Enable HTTP/2 or HTTP/3 and brotli at the CDN. Preconnect to third-party origins in the document head.

### 11.6 Cache purge

After a deploy, hashed assets need no purge. HTML needs purge only if you cache it with long TTLs and rely on external invalidation; prefer short TTL plus `stale-while-revalidate`.

---

## 12. CI/CD Pipelines

### 12.1 Pipeline stages

1. Install: `npm ci`.
2. Static checks: lint and typecheck.
3. Unit tests.
4. Build: `next build`.
5. e2e tests (against the built app or a preview).
6. Build and push a Docker image (or deploy to Vercel).
7. Deploy to staging, smoke test, promote to production.
8. Notify and monitor.

### 12.2 GitHub Actions: build and push a container

```yaml
# .github/workflows/deploy.yml
name: Build and deploy
on:
  push:
    branches: [main]

permissions:
  contents: read
  packages: write

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npm run lint
      - run: npx tsc --noEmit
      - run: npm test -- --run
      - uses: actions/cache@v4
        with:
          path: .next/cache
          key: nextjs-${{ runner.os }}-${{ hashFiles('package-lock.json') }}-${{ github.sha }}
          restore-keys: nextjs-${{ runner.os }}-${{ hashFiles('package-lock.json') }}-
      - run: npm run build

  image:
    needs: test
    runs-on: ubuntu-latest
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
          context: .
          push: true
          tags: |
            ghcr.io/${{ github.repository }}:${{ github.sha }}
            ghcr.io/${{ github.repository }}:latest
          build-args: |
            NEXT_PUBLIC_API_BASE=${{ vars.NEXT_PUBLIC_API_BASE }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    needs: image
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Roll out
        run: echo "Trigger your platform here (kubectl set image, fly deploy, ssh and docker pull, ...)"
```

### 12.3 Deploying to Vercel from CI (optional)

Usually the Git integration is enough. If you need control (for example, only deploy after tests pass):

```yaml
- run: npm i -g vercel
- run: vercel pull --yes --environment=production --token=${{ secrets.VERCEL_TOKEN }}
- run: vercel build --prod --token=${{ secrets.VERCEL_TOKEN }}
- run: vercel deploy --prebuilt --prod --token=${{ secrets.VERCEL_TOKEN }}
```

### 12.4 Good practices

- Build once, deploy the same artifact to staging and production (set runtime config per environment).
- Tag images with the Git SHA, not only `latest`.
- Use environment protection rules (manual approval) for production.
- Keep secrets in the CI secret store; use short-lived cloud credentials via OIDC instead of long-lived keys.
- Run database migrations as a separate, explicit step, and make them backward compatible with the previous app version.
- Smoke test after deploy (`/api/health`, one critical page).
- Make rollbacks easy: keep the previous image, roll back by re-deploying it.

### 12.5 Release strategies

| Strategy | How |
|----------|-----|
| Rolling | Replace instances gradually; needs asset retention for skew |
| Blue/green | Run both, switch traffic at the proxy or load balancer |
| Canary | Send a percentage of traffic to the new version |
| Feature flags | Deploy dark, enable gradually |

---

## 13. Monitoring, Logging, and Health Checks

### 13.1 What to watch

- Availability and latency (synthetic checks on key pages).
- Error rate (server and client).
- Core Web Vitals from real users.
- Resource use (CPU, memory, event-loop lag) of the Node process.
- Cache hit rate at the CDN.
- Build and deploy duration and failure rate.

### 13.2 `instrumentation.ts`

Next.js calls this file once at server start. It is the supported place to set up OpenTelemetry, error tracking, and env validation.

```ts
// instrumentation.ts
export async function register() {
  if (process.env.NEXT_RUNTIME === 'nodejs') {
    await import('./instrumentation-node')
  }
}

export async function onRequestError(
  err: unknown,
  request: { path: string; method: string; headers: Record<string, string | string[] | undefined> },
  context: { routerKind: string; routePath: string; routeType: string; renderSource?: string }
) {
  // Called for server-side errors in Server Components, Route Handlers, Server Actions, and middleware
  console.error(
    JSON.stringify({
      level: 'error',
      message: err instanceof Error ? err.message : String(err),
      path: request.path,
      method: request.method,
      routePath: context.routePath,
      routeType: context.routeType,
    })
  )
}
```

### 13.3 OpenTelemetry

```bash
npm install @vercel/otel @opentelemetry/api
```

```ts
// instrumentation.ts
import { registerOTel } from '@vercel/otel'

export function register() {
  registerOTel({ serviceName: 'my-next-app' })
}
```

Next.js emits spans for rendering, fetches, and route handling. Export them to Jaeger, Grafana Tempo, Honeycomb, Datadog, or New Relic via the OTLP endpoint (`OTEL_EXPORTER_OTLP_ENDPOINT`).

### 13.4 Error tracking

Sentry, Datadog, Bugsnag, and others provide Next.js SDKs that hook into `instrumentation.ts`, `global-error.tsx`, and source maps.

```tsx
// app/global-error.tsx
'use client'

import { useEffect } from 'react'

export default function GlobalError({ error, reset }: { error: Error & { digest?: string }; reset: () => void }) {
  useEffect(() => {
    // report error.digest and message to your tracker
    console.error(error)
  }, [error])

  return (
    <html>
      <body>
        <h2>Something went wrong</h2>
        <button onClick={reset}>Try again</button>
      </body>
    </html>
  )
}
```

The `digest` links the browser-visible error to the full server log, since production hides server error messages from clients.

Upload source maps to your tracker but do not serve them publicly unless you intend to (`productionBrowserSourceMaps` is off by default).

### 13.5 Structured logging

Next has no built-in logger. Log JSON to stdout and let the platform collect it.

```ts
// lib/logger.ts
import pino from 'pino'

export const logger = pino({
  level: process.env.LOG_LEVEL ?? 'info',
  redact: ['req.headers.authorization', 'req.headers.cookie', '*.password', '*.token'],
})
```

```ts
// app/api/orders/route.ts
import { logger } from '@/lib/logger'

export async function POST(req: Request) {
  const requestId = req.headers.get('x-request-id') ?? crypto.randomUUID()
  const log = logger.child({ requestId, route: '/api/orders' })
  log.info('creating order')
  // ...
}
```

Never log secrets, tokens, or full personal data. `pino` works in the Node runtime; use `console` in the Edge runtime.

### 13.6 Fetch logging in dev

```ts
const nextConfig: NextConfig = {
  logging: { fetches: { fullUrl: true, hmrRefreshes: true } },
}
```

### 13.7 Health, readiness, and liveness

- Liveness: process is up (`/api/health` returns 200).
- Readiness: dependencies reachable (database, cache); fail while warming up or when the database is down so traffic is routed elsewhere.

```ts
// app/api/ready/route.ts
import { db } from '@/lib/db'

export const dynamic = 'force-dynamic'

export async function GET() {
  try {
    await db.$queryRaw`SELECT 1`
    return Response.json({ ready: true })
  } catch {
    return Response.json({ ready: false }, { status: 503 })
  }
}
```

### 13.8 Web Vitals and analytics

- Vercel Analytics or Speed Insights if on Vercel.
- `useReportWebVitals` to forward metrics to your own endpoint on other hosts.
- Google Analytics or Plausible through `@next/third-parties` or `next/script`.

### 13.9 Telemetry from Next itself

Next.js collects anonymous usage telemetry by default. Opt out with `npx next telemetry disable` or `NEXT_TELEMETRY_DISABLED=1` (set in CI and Docker).

---

## 14. Deployment Adapters and Other Platforms

### 14.1 The adapter idea

Next.js builds an output that a platform must understand: which routes are static, which are functions, where the cache lives, how middleware runs. Each host translates that output into its own primitives. Historically this relied on internal, undocumented build output, which made third-party support fragile.

The Next.js team has been working on a **Build Adapters API**, a documented, stable contract so any platform can implement Next.js support consistently, while the Vercel adapter would use the same public API. Its exact status depends on your Next.js version (it was introduced as experimental in the 15.x line and is intended to become stable later). Check the official "Deploying" and "Adapters" pages for the version you use rather than relying on this note for specifics.

### 14.2 Today's practical options

| Platform | How Next.js runs | Notes |
|----------|------------------|-------|
| Vercel | Native | All features, managed cache |
| Netlify | Netlify's Next.js runtime/adapter | Most features supported, check release notes |
| Cloudflare | OpenNext Cloudflare adapter (Workers) | Some Node APIs limited; check compatibility |
| AWS | OpenNext (Lambda, CloudFront, S3, DynamoDB) or Amplify, or containers on ECS/Fargate | OpenNext is a popular open-source adapter; SST uses it |
| Google Cloud | Cloud Run with Docker, or Firebase App Hosting | |
| Azure | Container Apps or Static Web Apps (hybrid) | |
| Render, Railway, Fly.io | Docker or Node build | Straightforward `next start` model |
| DigitalOcean App Platform | Node build | |
| VPS | `next start` behind nginx | Full control, full responsibility |

### 14.3 Choosing a platform

| Priority | Lean toward |
|----------|-------------|
| Fastest path, best feature parity | Vercel |
| Cost control and portability | Containers (Docker) |
| Already invested in AWS or Cloudflare | OpenNext adapters |
| Simple content site | Static export on any CDN |
| Data residency constraints | Self-host in your region |

### 14.4 Portability checklist

- Avoid platform-specific APIs in app code; wrap them (for example, cache or storage) behind your own interface.
- Keep `runtime = 'edge'` usage deliberate, since edge runtimes differ across providers.
- Do not depend on a platform's implicit image optimization or cache; know what you would replace it with.
- Test with `next build && next start` as the baseline behavior.

### 14.5 Edge vs Node runtime

```ts
export const runtime = 'edge' // or 'nodejs'
```

Edge: fast cold starts, global distribution, limited Node APIs, smaller bundles. Node: full APIs and library compatibility. Choose Node unless there is a latency reason, particularly when the database is in one region.

---

## 15. Production Checklist and Troubleshooting

### 15.1 Checklist

- [ ] `npm run build` passes locally and in CI with the same Node version as production.
- [ ] Route table reviewed: static where expected, dynamic where needed.
- [ ] Environment variables set per environment; no secrets in `NEXT_PUBLIC_*`.
- [ ] Env validated at boot.
- [ ] `metadataBase`, canonical URLs, `robots`, and sitemap correct; previews are `noindex`.
- [ ] Security headers configured (CSP, HSTS, X-Content-Type-Options, frame protections).
- [ ] Images: remote patterns restricted; `sharp` available on self-host.
- [ ] Health and readiness endpoints exist.
- [ ] Logging structured; errors tracked with source maps.
- [ ] Multi-instance: shared cache handler or single instance.
- [ ] Reverse proxy buffering off for streaming; forwarded headers set.
- [ ] Container runs as non-root with `HOSTNAME=0.0.0.0`.
- [ ] Rollback procedure tested.
- [ ] Backups and migration plan for the database.
- [ ] Telemetry and alerts: uptime, error rate, latency, memory.

### 15.2 Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Container starts but unreachable | Binding to container hostname | `ENV HOSTNAME=0.0.0.0` |
| CSS/JS 404 in standalone | Forgot to copy `.next/static` and `public` | Add the `COPY` lines |
| `Cannot find module` in standalone | File tracing missed a dependency | `outputFileTracingIncludes` or fix imports |
| Client uses old env value | `NEXT_PUBLIC_*` baked at build | Rebuild or use runtime config |
| Page unexpectedly dynamic | `cookies()`, `headers()`, `searchParams`, uncached fetch | Read the build route table and trace |
| Stale pages across replicas | Local ISR cache per instance | Shared cache handler |
| Streaming appears all at once | Proxy buffering | `proxy_buffering off` or `X-Accel-Buffering: no` |
| `sharp` errors on Alpine | Missing native binary | Use a Debian slim base image or ensure `libc6-compat` |
| Chunk load errors after deploy | Version skew | Keep old assets, skew protection, atomic deploys |
| Redirect loop behind proxy | Wrong forwarded protocol | Set `X-Forwarded-Proto` |
| Out-of-memory kills | Node heap or container limit too small | Raise limits, tune `--max-old-space-size`, check for leaks |
| Slow image optimization | CPU-bound on small instance | CDN in front, pre-optimize, external loader |

### 15.3 Debug commands

```bash
NODE_ENV=production next start --inspect       # attach a debugger
npx next info                                  # environment and versions
DEBUG=* npm start                              # verbose runtime logs (noisy)
docker run --rm -it myapp:1.0 sh               # poke inside the image
docker run --rm myapp:1.0 ls .next/static      # verify assets were copied
```

---

## Quick Cheat Sheet

| Task | Command or setting |
|------|--------------------|
| Build / run | `next build`, `next start -p 3000 -H 0.0.0.0` |
| Vercel deploy | `vercel`, `vercel --prod`, `vercel env pull` |
| Docker output | `output: 'standalone'` in `next.config.ts` |
| Standalone runtime | `node server.js` with `HOSTNAME=0.0.0.0`, copy `public/` and `.next/static` |
| Static export | `output: 'export'`, `images: { unoptimized: true }`, deploy `out/` |
| Public env | `NEXT_PUBLIC_*`, baked at build time |
| Server env | Any other name, read at runtime in dynamic code |
| Opt into runtime env | `await connection()` in the Server Component |
| Shared cache | `cacheHandler` plus `cacheMaxMemorySize: 0` |
| Streaming behind nginx | `proxy_buffering off` |
| Disable duplicate gzip | `compress: false` if proxy compresses |
| Health endpoint | `app/api/health/route.ts` with `force-dynamic` |
| Hooks for telemetry | `instrumentation.ts` with `register` and `onRequestError` |
| Cache static assets | `/_next/static` immutable for 1 year |
| Skew mitigation | Atomic deploys, retain old assets, build once |
| Disable telemetry | `NEXT_TELEMETRY_DISABLED=1` |
| Edge or Node | `export const runtime = 'edge' (or 'nodejs')` |

---

## Practice Questions

**1. What does `output: 'standalone'` do and what must you copy manually in a Dockerfile?**

<details>
<summary>Answer</summary>

It traces the files needed at runtime and writes a minimal server (`server.js`) with a pruned `node_modules` to `.next/standalone`, greatly shrinking Docker images. It does not copy `public/` or `.next/static/`, so the Dockerfile must copy them into the runner image (or have a CDN serve them).
</details>

**2. Why do you set `HOSTNAME=0.0.0.0` in a container running the standalone server?**

<details>
<summary>Answer</summary>

The standalone server binds to the `HOSTNAME` value. In a container it can otherwise bind to a hostname or interface that is not reachable through the published port, so the app appears down. `0.0.0.0` listens on all interfaces.
</details>

**3. When is a `NEXT_PUBLIC_` variable read, and what is the consequence for Docker images?**

<details>
<summary>Answer</summary>

It is inlined into the client bundle at build time. A single image promoted between environments will carry the same public values, so either pass them as build args per environment, rebuild per environment, or deliver runtime configuration through a server-rendered prop or endpoint.
</details>

**4. Which Next.js features are unavailable with `output: 'export'`?**

<details>
<summary>Answer</summary>

Anything needing a server at request time: Server Actions, middleware, ISR and on-demand revalidation, dynamic rendering with `cookies()` or `headers()`, request-based redirects and headers from config, default image optimization, and unknown dynamic params. Static Server Components, `generateStaticParams`, client components, and static GET route handlers work.
</details>

**5. Why does ISR need extra setup when you run several replicas of a self-hosted app?**

<details>
<summary>Answer</summary>

Each instance stores rendered pages and fetch data in its own local `.next/cache`, so revalidation on one replica does not update the others and users can see inconsistent content. Configure a shared `cacheHandler` (for example backed by Redis or object storage), or run a single instance, or use CDN purging.
</details>

**6. Why might Suspense streaming appear to work in `next dev` but arrive all at once in production behind nginx?**

<details>
<summary>Answer</summary>

nginx buffers upstream responses by default and sends them only when complete. Disable buffering for the location (`proxy_buffering off`) or have the app send `X-Accel-Buffering: no`, and avoid compression layers that buffer.
</details>

**7. What are preview deployments and how do environment variables relate to them?**

<details>
<summary>Answer</summary>

Each branch or pull request gets its own immutable deployment URL for review and testing. Environment variables are scoped per environment (production, preview, development), so previews can point at staging services and databases and should be protected and marked `noindex`.
</details>

**8. What is `instrumentation.ts` used for?**

<details>
<summary>Answer</summary>

It exports `register()`, run once when the server starts, for setting up OpenTelemetry, error trackers, and env validation, and optionally `onRequestError()`, called when server-side errors occur in rendering, route handlers, actions, or middleware so you can log or report them.
</details>

**9. How do you mitigate version skew during rolling deployments?**

<details>
<summary>Answer</summary>

Keep previous static assets available for a while, deploy atomically or use blue/green or provider skew protection, build one artifact with a single build ID shared by all instances, and handle chunk-load errors with a reload or fallback.
</details>

**10. What is the purpose of the adapters concept in Next.js deployment?**

<details>
<summary>Answer</summary>

An adapter translates Next.js build output (static assets, server functions, middleware, cache behavior) into a specific platform's primitives. The Build Adapters API effort aims to give every platform, including Vercel, a documented, stable contract instead of relying on internal build output, improving portability. Verify its stability level for your Next.js version.
</details>
