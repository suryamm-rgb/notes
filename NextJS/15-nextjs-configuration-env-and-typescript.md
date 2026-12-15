# Next.js Configuration, Environment Variables and TypeScript

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [next.config.ts Basics](#1-nextconfigts-basics)
2. [Environment Files and NEXT_PUBLIC_](#2-environment-files-and-next_public_)
3. [Build-Time vs Runtime Environment Variables](#3-build-time-vs-runtime-environment-variables)
4. [Redirects](#4-redirects)
5. [Rewrites](#5-rewrites)
6. [Custom Headers and Security Headers](#6-custom-headers-and-security-headers)
7. [Images Configuration](#7-images-configuration)
8. [Output Modes and Standalone Deployment](#8-output-modes-and-standalone-deployment)
9. [Other Useful next.config Options](#9-other-useful-nextconfig-options)
10. [TypeScript and tsconfig](#10-typescript-and-tsconfig)
11. [Typed Routes](#11-typed-routes)
12. [Absolute Imports and Path Aliases](#12-absolute-imports-and-path-aliases)
13. [ESLint](#13-eslint)
14. [Bundle Analyzer](#14-bundle-analyzer)
15. [Instrumentation](#15-instrumentation)
16. [Quick Cheat Sheet](#quick-cheat-sheet)
17. [Practice Questions](#practice-questions)

---

## 1. next.config.ts Basics

`next.config` is the central configuration file at the project root. It is read by Node.js when you run `next dev`, `next build` and `next start`, so it is **not** part of your app bundle and cannot import browser-only code or use TypeScript path aliases (`@/...`).

Supported formats:

| File | Notes |
|---|---|
| `next.config.ts` | TypeScript, supported from Next.js 15 (ESM syntax) |
| `next.config.mjs` | ES modules |
| `next.config.js` | CommonJS (`module.exports`) |
| `next.config.cjs` | Explicit CommonJS |

### Minimal file

```ts
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  reactStrictMode: true,
};

export default nextConfig;
```

### Function form (per phase)

```ts
import type { NextConfig } from "next";
import { PHASE_DEVELOPMENT_SERVER } from "next/constants";

export default (phase: string): NextConfig => {
  if (phase === PHASE_DEVELOPMENT_SERVER) {
    return { reactStrictMode: true };
  }
  return { reactStrictMode: true, poweredByHeader: false };
};
```

Async functions work too (for example to load remote configuration at build time).

### Important rules

- **Restart `next dev`** after changing `next.config.*`. It is not hot reloaded.
- Config is evaluated **once** at startup. Anything computed there is fixed for the process.
- Keep it fast: it runs on every `next` command.
- Unknown keys are reported as warnings.
- You cannot use `@/` aliases inside it. Use relative imports or `path`.

### Frequently used top-level options

| Option | Purpose |
|---|---|
| `reactStrictMode` | Extra development checks (on by default in the App Router) |
| `poweredByHeader` | Set `false` to remove `X-Powered-By: Next.js` |
| `trailingSlash` | `true` to redirect `/about` to `/about/` |
| `basePath` | Serve the app under a sub-path (`/docs`) |
| `assetPrefix` | CDN prefix for static assets |
| `compress` | gzip responses (default true; turn off if a proxy does it) |
| `generateBuildId` | Custom build id (for multi-server deployments) |
| `pageExtensions` | Which file extensions count as pages |
| `distDir` | Custom build output folder (default `.next`) |
| `env` | Inline values at build time (legacy; prefer env files) |
| `typescript.ignoreBuildErrors` | Skip type errors at build (avoid) |
| `eslint.ignoreDuringBuilds` | Skip lint at build (avoid) |
| `transpilePackages` | Compile packages from `node_modules` (monorepos, ESM-only libs) |
| `serverExternalPackages` | Packages not bundled on the server (native modules like `sharp`, `bcrypt`) |
| `experimental` | Unstable features (`typedRoutes` moved to stable in newer versions, `ppr`, `staleTimes`, ...) |

---

## 2. Environment Files and NEXT_PUBLIC_

### Files and loading order

Next.js loads `.env*` files automatically into `process.env` on the server.

| File | When loaded | Commit to git? |
|---|---|---|
| `.env` | Always | Yes if no secrets (defaults) |
| `.env.development` | `next dev` | Yes (non-secret) |
| `.env.production` | `next build` / `next start` | Yes (non-secret) |
| `.env.test` | `NODE_ENV=test` | Yes (non-secret) |
| `.env.local` | Everything **except** test | **No** (secrets) |
| `.env.development.local` / `.env.production.local` / `.env.test.local` | Per environment, local overrides | **No** |

Priority (first match wins): `process.env` already set by the shell/host, then `.env.$(NODE_ENV).local`, then `.env.local` (not read for `test`), then `.env.$(NODE_ENV)`, then `.env`.

Real environment variables set by your host or shell always override files.

`create-next-app` adds `.env*.local` to `.gitignore`. Confirm this before putting secrets in files.

### Reading values

```ts
const dbUrl = process.env.DATABASE_URL; // string | undefined
```

TypeScript types `process.env.X` as `string | undefined`. You can declare names:

```ts
// env.d.ts
declare namespace NodeJS {
  interface ProcessEnv {
    DATABASE_URL: string;
    SESSION_SECRET: string;
    NEXT_PUBLIC_SITE_URL: string;
  }
}
```

(Put it in a file included by `tsconfig`. Remember this is only a type promise, not validation.)

### Variable expansion

```bash
# .env
HOSTNAME=localhost
PORT=3000
NEXT_PUBLIC_URL=http://$HOSTNAME:$PORT
# Escape a literal dollar sign
PASSWORD=pa\$\$word
```

### NEXT_PUBLIC_: exposing to the browser

By default environment variables are **server-only**. Any variable prefixed with `NEXT_PUBLIC_` is **inlined into the JavaScript bundle at build time**, meaning it becomes a hardcoded string in client code and is visible to anyone.

```bash
# .env.local
DATABASE_URL="postgresql://..."            # server only
STRIPE_SECRET_KEY="sk_live_..."            # server only
NEXT_PUBLIC_ANALYTICS_ID="G-ABC123"        # visible in the browser
NEXT_PUBLIC_API_URL="https://api.example.com"
```

```tsx
"use client";
export function Analytics() {
  // Replaced at build time with the literal "G-ABC123"
  return <Script src={`https://example.com/t.js?id=${process.env.NEXT_PUBLIC_ANALYTICS_ID}`} />;
}
```

Rules:

- **Never** put secrets behind `NEXT_PUBLIC_`.
- Access must be written literally as `process.env.NEXT_PUBLIC_X`. Dynamic access like `process.env[name]` is **not** inlined in the browser (it is `undefined`).
- Destructuring (`const { NEXT_PUBLIC_X } = process.env`) also may not be replaced reliably in client code; use the dotted form.
- Publishable keys (Stripe publishable key, Supabase anon key, Maps keys restricted by domain) are fine as `NEXT_PUBLIC_`.

### Different values per environment

Put development values in `.env.development`, production values in `.env.production` or the host's dashboard. For preview deployments (Vercel Preview), set Preview-scoped variables.

### Loading env outside Next.js

Scripts, seeds and tests are not run by Next.js. Use `@next/env`:

```ts
import { loadEnvConfig } from "@next/env";
loadEnvConfig(process.cwd());
```

Or `dotenv`, or Node 22's `node --env-file=.env.local script.js`.

### Validating env

Validate at startup with Zod (see note 13) or `@t3-oss/env-nextjs`, which separates `server`, `client` and `runtimeEnv` and errors when a required variable is missing.

```ts
// env.ts
import { createEnv } from "@t3-oss/env-nextjs";
import { z } from "zod";

export const env = createEnv({
  server: { DATABASE_URL: z.string().url() },
  client: { NEXT_PUBLIC_SITE_URL: z.string().url() },
  runtimeEnv: {
    DATABASE_URL: process.env.DATABASE_URL,
    NEXT_PUBLIC_SITE_URL: process.env.NEXT_PUBLIC_SITE_URL,
  },
});
```

---

## 3. Build-Time vs Runtime Environment Variables

This is a frequent source of confusion, especially with Docker.

| Kind | When the value is read | Changes after build? |
|---|---|---|
| `NEXT_PUBLIC_*` | **Build time**: inlined into client JS | **No.** Rebuild required |
| Server variables in code that is **statically rendered** | Build time (the HTML is generated once) | No, until the page is regenerated |
| Server variables in **dynamic** code (Server Actions, route handlers, dynamic pages) | **Request time** (`process.env` read on each request) | Yes: restart with new env |
| `next.config` `env` key | Build time | No |
| `next.config` values computed from `process.env` | When the config is loaded (build, and start) | Depends |

### The Docker scenario

A single image built once and promoted from staging to production will have the staging `NEXT_PUBLIC_API_URL` baked in. Options:

1. **Build per environment** (pass build args).

```dockerfile
ARG NEXT_PUBLIC_API_URL
ENV NEXT_PUBLIC_API_URL=$NEXT_PUBLIC_API_URL
RUN npm run build
```

2. **Runtime config via the server**: read the value in a Server Component and pass it down as a prop (or via a provider).

```tsx
// app/layout.tsx (Server Component, dynamic)
import { connection } from "next/server";
import { Providers } from "./providers";

export default async function RootLayout({ children }: { children: React.ReactNode }) {
  await connection(); // opts into dynamic rendering so env is read per request
  const publicConfig = { apiUrl: process.env.API_URL! }; // NOT prefixed
  return (
    <html lang="en">
      <body>
        <Providers config={publicConfig}>{children}</Providers>
      </body>
    </html>
  );
}
```

3. **Fetch config from an endpoint** at runtime (`/api/config`).

### Making server code read env at runtime

In Next.js 15, code using dynamic APIs (`cookies()`, `headers()`, `searchParams`, `await connection()`, `export const dynamic = "force-dynamic"`) executes per request, so `process.env` is read at runtime. A fully static page reads env at build time only.

```ts
// Force runtime reading
export const dynamic = "force-dynamic";
```

### Build needing secrets

`next build` pre-renders static pages and runs `generateStaticParams`, so it may query your database or APIs. Provide build-time variables (use a read-only/staging DB), or make those pages dynamic.

### Standalone output and env

With `output: "standalone"`, `.env` files are not copied into `.next/standalone` automatically. Provide variables via the process environment at runtime.

---

## 4. Redirects

`redirects` runs **before** the filesystem/route matching and sends an HTTP redirect (the browser URL changes).

```ts
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async redirects() {
    return [
      // Permanent (308): old URL to new URL
      { source: "/old-blog", destination: "/blog", permanent: true },

      // Temporary (307)
      { source: "/maintenance", destination: "/", permanent: false },

      // Path parameters
      { source: "/posts/:slug", destination: "/blog/:slug", permanent: true },

      // Wildcard (zero or more segments)
      { source: "/docs/:path*", destination: "/documentation/:path*", permanent: true },

      // One or more segments
      { source: "/legacy/:path+", destination: "/new/:path", permanent: true },

      // Regex in the parameter
      { source: "/post/:id(\\d{1,})", destination: "/blog/:id", permanent: true },

      // Header, cookie, query and host matching
      {
        source: "/dashboard",
        has: [{ type: "cookie", key: "authorized", value: "true" }],
        destination: "/app",
        permanent: false,
      },
      {
        source: "/:path*",
        has: [{ type: "host", value: "www.example.com" }],
        destination: "https://example.com/:path*",
        permanent: true,
      },

      // Negative matching
      {
        source: "/private/:path*",
        missing: [{ type: "cookie", key: "session" }],
        destination: "/login",
        permanent: false,
      },

      // External
      { source: "/github", destination: "https://github.com/me", permanent: false },
    ];
  },
};

export default nextConfig;
```

### Details

- `permanent: true` sends **308** (keeps the method); `permanent: false` sends **307**. Browsers and search engines cache permanent redirects aggressively; test with temporary ones first.
- Order matters: the first match is used.
- `basePath: false` on an entry opts it out of the global `basePath`.
- Redirects in `next.config` are evaluated at build/start and are static. For per-request logic (auth, A/B tests, geo), use middleware or `redirect()` / `permanentRedirect()` in pages and actions.
- Up to a few thousand redirects work; for very large lists, handle them in middleware with a lookup (Edge Config, Redis).

```tsx
import { redirect, permanentRedirect } from "next/navigation";

export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const post = await getPost(id);
  if (!post) redirect("/blog");               // 307
  if (post.movedTo) permanentRedirect(post.movedTo); // 308
  // ...
}
```

SEO: a redirect chain (A to B to C) loses efficiency; point old URLs directly at the final URL.

---

## 5. Rewrites

A rewrite maps an incoming path to a different destination **without changing the URL** in the browser. It acts like a proxy.

```ts
async rewrites() {
  return [
    // Simple alias
    { source: "/about-us", destination: "/about" },

    // Proxy to an external API (also avoids CORS)
    { source: "/api/proxy/:path*", destination: "https://api.example.com/:path*" },

    // Pass the user to a different app (micro-frontends)
    { source: "/blog/:path*", destination: "https://blog.example.com/:path*" },
  ];
},
```

### Three phases

Returning an object lets you control when rewrites apply relative to the filesystem:

```ts
async rewrites() {
  return {
    beforeFiles: [
      // Checked before pages/public files; can override existing routes
      { source: "/some-page", destination: "/somewhere-else", has: [{ type: "query", key: "overrideMe" }] },
    ],
    afterFiles: [
      // After pages and public files, before dynamic routes (this is the default for an array)
      { source: "/old-path", destination: "/new-path" },
    ],
    fallback: [
      // After everything else: useful for gradually migrating a legacy site
      { source: "/:path*", destination: "https://legacy.example.com/:path*" },
    ],
  };
},
```

### Redirect vs rewrite

| | Redirect | Rewrite |
|---|---|---|
| Browser URL | Changes | Stays the same |
| HTTP | 307/308 response | Transparent |
| Use for | Moved content, canonical URLs | Aliases, API proxying, migrations |
| SEO | Passes signals to new URL | Content appears at the original URL |

### Hiding API keys with a proxy

```ts
{ source: "/api/weather/:path*", destination: "https://weather.example.com/:path*" }
```

You cannot attach secret headers in a rewrite. For authenticated upstream calls, write a Route Handler that adds the key server-side.

### Middleware rewrites

```ts
// middleware.ts
import { NextResponse, type NextRequest } from "next/server";

export function middleware(req: NextRequest) {
  if (req.nextUrl.pathname.startsWith("/shop") && req.geo?.country === "DE") {
    return NextResponse.rewrite(new URL("/de/shop", req.url));
  }
}
```

---

## 6. Custom Headers and Security Headers

`headers()` in config attaches response headers to matching paths.

```ts
async headers() {
  return [
    {
      source: "/(.*)", // all routes
      headers: [
        { key: "X-Content-Type-Options", value: "nosniff" },
        { key: "X-Frame-Options", value: "DENY" },
        { key: "Referrer-Policy", value: "strict-origin-when-cross-origin" },
        { key: "Permissions-Policy", value: "camera=(), microphone=(), geolocation=()" },
        { key: "Strict-Transport-Security", value: "max-age=63072000; includeSubDomains; preload" },
      ],
    },
    {
      // Long-term caching for your own hashed assets (Next already does this for /_next/static)
      source: "/fonts/:path*",
      headers: [{ key: "Cache-Control", value: "public, max-age=31536000, immutable" }],
    },
    {
      // CORS for an API route
      source: "/api/public/:path*",
      headers: [
        { key: "Access-Control-Allow-Origin", value: "https://partner.example.com" },
        { key: "Access-Control-Allow-Methods", value: "GET,OPTIONS" },
        { key: "Access-Control-Allow-Headers", value: "Content-Type" },
      ],
    },
  ];
},
```

### Content Security Policy (CSP)

A CSP restricts where scripts, styles, images and connections may come from, reducing XSS impact.

Static CSP (no nonces):

```ts
const csp = [
  "default-src 'self'",
  "script-src 'self' 'unsafe-inline' https://www.googletagmanager.com", // 'unsafe-eval' needed in dev only
  "style-src 'self' 'unsafe-inline'",
  "img-src 'self' blob: data: https:",
  "font-src 'self'",
  "connect-src 'self' https://api.example.com",
  "frame-ancestors 'none'",
  "base-uri 'self'",
  "form-action 'self'",
].join("; ");

// in headers(): { key: "Content-Security-Policy", value: csp }
```

Nonce-based CSP (stricter) is generated per request in middleware, set on the request and response headers, and read in layouts to pass `nonce` to `<Script>`. It forces **dynamic rendering** for pages, since a static page cannot have a per-request nonce.

```ts
// middleware.ts (sketch)
const nonce = Buffer.from(crypto.randomUUID()).toString("base64");
const csp = `script-src 'self' 'nonce-${nonce}' 'strict-dynamic'; object-src 'none'; base-uri 'none'`;
const requestHeaders = new Headers(req.headers);
requestHeaders.set("x-nonce", nonce);
requestHeaders.set("Content-Security-Policy", csp);
const res = NextResponse.next({ request: { headers: requestHeaders } });
res.headers.set("Content-Security-Policy", csp);
return res;
```

### Notes

- Headers in config are static; use middleware for dynamic ones (nonce, per-user).
- Matching supports `has`/`missing` like redirects.
- Headers from config **merge** across matches; later entries override the same key.
- Use the browser console and securityheaders.com to test.
- `X-Frame-Options` is superseded by CSP `frame-ancestors`; sending both is common.

---

## 7. Images Configuration

(Component usage is in note 10. This section is the config side.)

```ts
images: {
  remotePatterns: [
    { protocol: "https", hostname: "images.unsplash.com" },
    { protocol: "https", hostname: "**.cloudfront.net", pathname: "/my-bucket/**" },
  ],
  formats: ["image/avif", "image/webp"],
  deviceSizes: [640, 750, 828, 1080, 1200, 1920, 2048, 3840],
  imageSizes: [16, 32, 48, 64, 96, 128, 256, 384],
  minimumCacheTTL: 60 * 60 * 24, // seconds the optimized image is cached
  dangerouslyAllowSVG: false,    // leave off unless you set a CSP for images
  contentDispositionType: "attachment",
  loader: "default",             // or "custom" with loaderFile
  // loaderFile: "./lib/image-loader.ts",
  unoptimized: false,            // true disables optimization globally (e.g. static export)
},
```

| Option | Meaning |
|---|---|
| `remotePatterns` | Allowlist for remote hosts (protocol, hostname, port, pathname) |
| `localPatterns` | Allowlist for local paths (and query strings) in Next.js 15 |
| `formats` | Output formats in preference order |
| `deviceSizes` / `imageSizes` | Widths used to build `srcset` |
| `minimumCacheTTL` | How long optimized images are cached (increase to reduce re-optimization) |
| `loader` / `loaderFile` | Use a CDN service instead of the built-in optimizer |
| `unoptimized` | Skip optimization everywhere |

With `output: "export"` there is no image server, so use `unoptimized: true` or a custom loader.

---

## 8. Output Modes and Standalone Deployment

```ts
output: "standalone" | "export" | undefined
```

### Default (no `output`)

`next build` then `next start` runs a Node.js server that supports all features (SSR, ISR, route handlers, middleware, image optimization).

### `output: "standalone"`

Produces a minimal, self-contained server in `.next/standalone`, tracing only the files needed (a trimmed `node_modules`). Perfect for Docker.

```ts
const nextConfig: NextConfig = { output: "standalone" };
```

After `next build`:

```
.next/standalone/
  server.js
  package.json
  node_modules/ (only what is used)
  .next/        (server build)
```

You must copy `public/` and `.next/static` yourself (they are expected to be served by a CDN, but the standalone server can serve them if present):

```dockerfile
# Dockerfile
FROM node:22-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

FROM node:22-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM node:22-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
ENV PORT=3000
ENV HOSTNAME=0.0.0.0
RUN addgroup -S nodejs && adduser -S nextjs -G nodejs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs
EXPOSE 3000
CMD ["node", "server.js"]
```

Notes:

- Start with `node server.js` (not `next start`). Control it with `PORT` and `HOSTNAME`.
- Monorepos: set `outputFileTracingRoot` to the repo root so files from other packages are traced.
- Add native/extra files with `outputFileTracingIncludes` / `outputFileTracingExcludes`.
- Image optimization in Alpine needs `sharp` (it is installed automatically for `next start` in recent versions; for standalone add `sharp` to dependencies).
- Cache handlers: with multiple instances, ISR and the data cache are per instance by default; configure a shared `cacheHandler` (Redis) for consistency.

### `output: "export"` (static HTML export)

```ts
const nextConfig: NextConfig = {
  output: "export",
  images: { unoptimized: true },
  trailingSlash: true, // often helpful on static hosts
};
```

`next build` writes plain HTML/CSS/JS into `out/`, deployable to any static host (S3, GitHub Pages, Netlify). Limitations: no server features. Not supported: dynamic rendering with `cookies`/`headers`, route handlers that read the request, middleware, rewrites/redirects/headers config, ISR, image optimization, Server Actions. Dynamic routes need `generateStaticParams` with `dynamicParams = false` semantic (all params known at build).

### Choosing

| Goal | Output |
|---|---|
| Vercel / Node host | Default |
| Docker / Kubernetes / small images | `standalone` |
| Pure static hosting | `export` |

---

## 9. Other Useful next.config Options

```ts
const nextConfig: NextConfig = {
  // Serve under a subpath: /docs/... ; also affects Link and Image src
  basePath: "/docs",

  // CDN
  assetPrefix: process.env.NODE_ENV === "production" ? "https://cdn.example.com" : undefined,

  // Compile ESM or workspace packages
  transpilePackages: ["@acme/ui", "some-esm-only-lib"],

  // Do not bundle these on the server (native modules)
  serverExternalPackages: ["sharp", "bcrypt", "@node-rs/argon2"],

  // Reduce barrel-file import cost (many libs are auto-optimized already)
  experimental: {
    optimizePackageImports: ["lucide-react", "@mui/icons-material", "date-fns"],
    // Server Actions
    serverActions: { bodySizeLimit: "5mb", allowedOrigins: ["app.example.com"] },
    // Client router cache lifetimes (seconds)
    staleTimes: { dynamic: 30, static: 180 },
  },

  // Log fetch calls in dev
  logging: { fetches: { fullUrl: true } },

  // Strip console.* in production (keep errors)
  compiler: { removeConsole: process.env.NODE_ENV === "production" ? { exclude: ["error", "warn"] } : false },

  // Server external fetch cache folder, etc. are advanced
  poweredByHeader: false,
  trailingSlash: false,
};
```

### Server Actions body size

Server Actions have a default body limit of 1 MB. Raise it with `experimental.serverActions.bodySizeLimit` when uploading files through actions (large uploads are better sent directly to object storage via presigned URLs).

### Turbopack

In Next.js 15, `next dev --turbopack` uses Turbopack for development (stable for dev). Configure with the top-level/`experimental.turbo` options such as `rules` for loaders and `resolveAlias`. `next build --turbopack` is newer and still maturing in 15; later versions make Turbopack the default. Webpack customization via `webpack(config)` is ignored by Turbopack, so prefer loaders compatible with both.

```ts
// Webpack customization (not used by Turbopack)
webpack(config, { isServer }) {
  config.resolve.fallback = { ...config.resolve.fallback, fs: false };
  return config;
},
```

### Partial Prerendering (experimental in 15)

```ts
experimental: { ppr: "incremental" }
```

Then opt in per route with `export const experimental_ppr = true;`. Check the current docs for the state of this feature in your version.

### Config for monorepos

`transpilePackages`, `outputFileTracingRoot: path.join(__dirname, "../../")`, and workspace-aware `tsconfig` paths.

---

## 10. TypeScript and tsconfig

Next.js has first-class TypeScript support: create `tsconfig.json` (or answer yes in `create-next-app`) and Next.js generates missing pieces on `next dev` / `next build`.

### What `create-next-app` generates

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2017",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [{ "name": "next" }],
    "paths": { "@/*": ["./*"] }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

| Option | Why |
|---|---|
| `strict` | Turn on all strict checks. Keep it on. |
| `noEmit` | Next.js (SWC) compiles; `tsc` only type-checks |
| `moduleResolution: "bundler"` | Matches how bundlers resolve modules |
| `isolatedModules` | Each file must be compilable alone (required by SWC); forces `export type` for re-exported types |
| `jsx: "preserve"` | Next.js transforms JSX itself |
| `incremental` | Faster repeated checks |
| `plugins: [{ "name": "next" }]` | The Next.js TypeScript plugin for the editor (checks `"use client"` props, metadata exports, segment config) |
| `paths` | Path aliases |
| `include` `.next/types/**/*.ts` | Generated types for routes, layouts and pages |

### Files you should not edit

- `next-env.d.ts`: references Next.js types (image imports, CSS modules). Auto-generated; **do not commit changes**, though it is typically committed. It is regenerated by `next dev`/`build`.

### Type checking

- `next build` runs the TypeScript check and **fails on type errors**.
- `next dev` does not type check for you in the terminal (SWC strips types); rely on the editor or run:

```bash
npx tsc --noEmit
```

Add it as a script: `"typecheck": "tsc --noEmit"` and run it in CI.

### Helpful types

```tsx
import type { Metadata, Viewport, NextConfig } from "next";
import type { NextRequest } from "next/server";

// Page and layout props (Next.js 15: params is a Promise)
export default async function Page({
  params,
  searchParams,
}: {
  params: Promise<{ slug: string }>;
  searchParams: Promise<{ [key: string]: string | string[] | undefined }>;
}) {}
```

Next.js 15.5+ also generates global helper types `PageProps<'/blog/[slug]'>`, `LayoutProps`, and `RouteContext` via `next typegen`, which infer params from your route path:

```tsx
export default async function Page(props: PageProps<"/blog/[slug]">) {
  const { slug } = await props.params;
}
```

(Available in newer 15.x/16 versions. If your version lacks it, type the props manually.)

### Codemod for the async params change

```bash
npx @next/codemod@canary next-async-request-api .
```

### Route handler types

```ts
export async function GET(
  req: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params;
  return Response.json({ id });
}
```

### Incremental adoption

`allowJs: true` lets `.js` and `.ts` coexist during migration. Add `// @ts-check` or convert files gradually.

### Avoid disabling errors

`typescript: { ignoreBuildErrors: true }` hides real bugs; use only as a temporary measure.

### Stricter options worth enabling

```json
{
  "compilerOptions": {
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "forceConsistentCasingInFileNames": true,
    "verbatimModuleSyntax": false
  }
}
```

`noUncheckedIndexedAccess` makes `arr[0]` typed `T | undefined`, catching many runtime errors.

---

## 11. Typed Routes

Typed routes make `<Link href>` and `router.push()` check that the URL matches a real route in your `app/` directory, catching typos at compile time.

### Enable

```ts
// next.config.ts
const nextConfig: NextConfig = {
  typedRoutes: true, // Next.js 15.5+ (stable)
  // In earlier 15.x: experimental: { typedRoutes: true }
};
```

Next.js then generates route types in `.next/types` during `next dev` / `next build`, and the `include` entry in `tsconfig` picks them up.

### Behavior

```tsx
import Link from "next/link";

<Link href="/about">About</Link>               // OK: route exists
<Link href="/blog/hello-world">Post</Link>      // OK: matches /blog/[slug]
<Link href="/abuot">Typo</Link>                 // Type error
```

For dynamic strings that TypeScript cannot verify, cast with `Route`:

```tsx
import type { Route } from "next";

const href = `/blog/${slug}` as Route;
<Link href={href}>Post</Link>

// Or use the object form with pathname + query
<Link href={{ pathname: "/blog/[slug]", query: { slug } }}>Post</Link>
```

```tsx
import { useRouter } from "next/navigation";

const router = useRouter();
router.push("/dashboard");                 // type-checked
router.push(`/blog/${id}` as Route);
```

Notes:

- Typing works for static routes and dynamic segments that match patterns. External URLs are accepted.
- Pairs well with a `routes.ts` helper:

```ts
// lib/routes.ts
export const routes = {
  home: "/",
  blog: (slug: string) => `/blog/${slug}` as const,
} as const;
```

- Works with both Webpack and Turbopack in recent versions.
- The route manifest regenerates as you add files; if types seem stale, restart `next dev`.

---

## 12. Absolute Imports and Path Aliases

Avoid `../../../components/Button` by using aliases.

### Default alias

`create-next-app` sets:

```json
"paths": { "@/*": ["./*"] }   // or ["./src/*"] if you use a src folder
```

```tsx
import { Button } from "@/components/Button";
import { db } from "@/lib/db";
```

### baseUrl

```json
{ "compilerOptions": { "baseUrl": "." } }
```

With `baseUrl: "."`, `import { db } from "lib/db"` also works (module paths resolve from the root). Many teams prefer the explicit `@/` prefix because bare names can be confused with npm packages.

### Multiple aliases

```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"],
      "@components/*": ["./src/components/*"],
      "@lib/*": ["./src/lib/*"],
      "@styles/*": ["./src/styles/*"]
    }
  }
}
```

Next.js reads `paths` and `baseUrl` automatically for both Webpack and Turbopack, so no extra bundler config is needed.

### Limits

- `next.config.ts` itself cannot use aliases (it is loaded by Node, not the bundler).
- Jest/Vitest need matching configuration (`moduleNameMapper` or `vite-tsconfig-paths`).
- ESLint import plugins need the TypeScript resolver for alias checks.
- Scripts run with `tsx`/`ts-node` need `tsconfig-paths` or relative imports.

### The src directory

You may place `app/`, `components/`, `lib/` inside `src/`. Then `middleware.ts` and `instrumentation.ts` also go in `src/`. If both `app/` in root and `src/app/` exist, root `app/` is ignored. Config files (`next.config.ts`, `tsconfig.json`, `.env*`) stay at the project root.

---

## 13. ESLint

### Next.js 15 setup

`create-next-app` includes ESLint with flat config:

```js
// eslint.config.mjs
import { dirname } from "path";
import { fileURLToPath } from "url";
import { FlatCompat } from "@eslint/eslintrc";

const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);

const compat = new FlatCompat({ baseDirectory: __dirname });

const eslintConfig = [
  ...compat.extends("next/core-web-vitals", "next/typescript"),
  {
    rules: {
      "@typescript-eslint/no-unused-vars": ["warn", { argsIgnorePattern: "^_" }],
      "react/no-unescaped-entities": "off",
    },
  },
  { ignores: ["node_modules/**", ".next/**", "out/**", "next-env.d.ts"] },
];

export default eslintConfig;
```

(Older projects use `.eslintrc.json` with `{ "extends": ["next/core-web-vitals", "next/typescript"] }`. ESLint 9 uses flat config by default.)

### Presets

| Config | Includes |
|---|---|
| `next` | Base rules for Next.js and React |
| `next/core-web-vitals` | `next` plus stricter rules that affect Core Web Vitals (recommended) |
| `next/typescript` | TypeScript-specific rules |

### What it catches

- `@next/next/no-img-element`: use `next/image` instead of `<img>`.
- `@next/next/no-html-link-for-pages`: use `<Link>` rather than `<a href="/...">` for internal links.
- `@next/next/no-sync-scripts`, `no-page-custom-font`, `google-font-display`.
- React Hooks rules: `react-hooks/rules-of-hooks`, `exhaustive-deps`.
- `jsx-a11y` accessibility rules (a subset).

### Scripts

```json
{
  "scripts": {
    "lint": "next lint",
    "lint:fix": "next lint --fix"
  }
}
```

In Next.js 15 `next lint` exists; later versions deprecate it in favor of calling ESLint directly (`eslint .`). `next build` runs lint and **fails on ESLint errors** (warnings pass) unless `eslint.ignoreDuringBuilds` is set.

### Prettier

```bash
npm i -D prettier eslint-config-prettier prettier-plugin-tailwindcss
```

Add `"prettier"` last in `extends` so formatting rules do not conflict. Keep formatting and linting as separate tools.

### Monorepo

Tell the plugin where the Next.js app lives:

```js
{ settings: { next: { rootDir: ["apps/web/"] } } }
```

### CI

```bash
npm run lint && npx tsc --noEmit && npm run build
```

### Alternatives

Biome (single fast tool for lint and format) works with Next.js; the Next-specific rules are limited, so many teams still keep ESLint for `next/core-web-vitals`.

---

## 14. Bundle Analyzer

Large JavaScript bundles slow down hydration. The bundle analyzer visualizes what is in each chunk.

```bash
npm i -D @next/bundle-analyzer
```

```ts
// next.config.ts
import type { NextConfig } from "next";
import withBundleAnalyzer from "@next/bundle-analyzer";

const analyze = withBundleAnalyzer({ enabled: process.env.ANALYZE === "true" });

const nextConfig: NextConfig = {
  reactStrictMode: true,
};

export default analyze(nextConfig);
```

```json
{ "scripts": { "analyze": "ANALYZE=true next build" } }
```

(On Windows use `cross-env ANALYZE=true next build`.)

`npm run analyze` opens three reports (client, server, edge) as treemaps. Newer versions of Next.js also ship an experimental built-in analyzer (`next experimental-analyze`) for Turbopack.

### What to look for

- A big library imported into a Client Component (moment, lodash, chart libs). Replace with smaller alternatives (`date-fns`, `dayjs`, `lodash-es` with named imports).
- The same dependency duplicated in multiple chunks.
- Server-only code leaking into client chunks (a sign you need `server-only` or a boundary fix).
- Heavy components that could load lazily.

### Fixes

```tsx
// Lazy load heavy client components
import dynamic from "next/dynamic";
const Editor = dynamic(() => import("@/components/Editor"), { ssr: false, loading: () => <p>Loading...</p> });
```

```ts
// Import only what you use
import { format } from "date-fns";          // OK (tree-shakeable)
import debounce from "lodash/debounce";     // not: import _ from "lodash"
```

- Move logic to Server Components so its dependencies never reach the browser (for example markdown rendering with `remark`, syntax highlighting, date formatting).
- `experimental.optimizePackageImports` for icon/UI libraries.
- Check the "First Load JS" column in the `next build` output: it shows shared JS and per-route JS sizes.

### Budgets

Aim for under about 100-150 KB gzipped first-load JS for key pages. Track in CI with `size-limit` or Lighthouse CI.

---

## 15. Instrumentation

`instrumentation.ts` runs code **once when the server starts**. It is the official hook for observability (OpenTelemetry, Sentry, logging) and one-time setup.

Place it at the project root (or inside `src/`), next to `app/`. In Next.js 15 it is stable (no `experimental.instrumentationHook` flag needed; that flag was required in 14).

```ts
// instrumentation.ts
export async function register() {
  // Runs once per server instance, in each runtime that starts
  if (process.env.NEXT_RUNTIME === "nodejs") {
    await import("./instrumentation-node");
  }
  if (process.env.NEXT_RUNTIME === "edge") {
    await import("./instrumentation-edge");
  }
}
```

```ts
// instrumentation-node.ts
import { NodeSDK } from "@opentelemetry/sdk-node";
import { OTLPTraceExporter } from "@opentelemetry/exporter-trace-otlp-http";

const sdk = new NodeSDK({
  serviceName: "my-next-app",
  traceExporter: new OTLPTraceExporter({ url: process.env.OTEL_EXPORTER_OTLP_ENDPOINT }),
});
sdk.start();
```

Using dynamic `import()` guarded by `NEXT_RUNTIME` stops Node-only code from being bundled for the Edge runtime.

### Shortcut: `@vercel/otel`

```ts
import { registerOTel } from "@vercel/otel";

export function register() {
  registerOTel({ serviceName: "my-next-app" });
}
```

### Capturing request errors

```ts
// instrumentation.ts
import type { Instrumentation } from "next";

export const onRequestError: Instrumentation.onRequestError = async (err, request, context) => {
  await fetch("https://errors.example.com/ingest", {
    method: "POST",
    headers: { "content-type": "application/json" },
    body: JSON.stringify({
      message: (err as Error).message,
      digest: (err as { digest?: string }).digest,
      path: request.path,
      method: request.method,
      routePath: context.routePath,
      routeType: context.routeType,      // "render" | "route" | "action" | "middleware"
      renderSource: context.renderSource,
    }),
  });
};
```

`onRequestError` (Next.js 15) is called for server errors across Server Components, route handlers, actions and middleware, so you can forward them to Sentry or any logger. Sentry's SDK hooks into this.

### Client-side instrumentation

`instrumentation-client.ts` (Next.js 15.3+) runs before the app's frontend code, handy for analytics or error tracking initialization in the browser:

```ts
// instrumentation-client.ts
console.log("Client bootstrapped");
```

### Typical uses

| Use | Example |
|---|---|
| Tracing | OpenTelemetry to Datadog, Honeycomb, Grafana |
| Error reporting | Sentry init, `onRequestError` |
| One-time setup | Warm a cache, validate env vars, connect to a queue |
| Metrics | Prometheus exporter |

### Cautions

- `register` is called once per server process (and per runtime). In serverless each cold start calls it.
- Keep it fast; a slow `register` delays startup.
- Do not rely on it for per-request logic: that is for middleware.
- Env validation here fails fast on boot:

```ts
export async function register() {
  const { env } = await import("./lib/env"); // throws if invalid
}
```

---

## Quick Cheat Sheet

| Topic | Key points |
|---|---|
| Config file | `next.config.ts`, `export default nextConfig` typed as `NextConfig`; restart dev after edits; no `@/` imports |
| Env files | `.env`, `.env.local` (secrets, gitignored), `.env.development/production/test` |
| Priority | Shell/host env > `.env.$NODE_ENV.local` > `.env.local` > `.env.$NODE_ENV` > `.env` |
| `NEXT_PUBLIC_` | Inlined into client JS at build time; never for secrets; use dotted access |
| Runtime env | Server code that runs per request reads at runtime; static pages and `NEXT_PUBLIC_` are build-time |
| Redirects | `async redirects()` with `source`, `destination`, `permanent` (308) / temporary (307) |
| Rewrites | `async rewrites()`; URL unchanged; `beforeFiles` / `afterFiles` / `fallback` |
| Headers | `async headers()`; security headers; CSP (nonce needs middleware and dynamic rendering) |
| Images | `remotePatterns`, `formats`, `minimumCacheTTL`, `loaderFile`, `unoptimized` |
| Output | `standalone` for Docker (`node server.js`); `export` for static (`out/`) |
| TypeScript | `strict`, `moduleResolution: bundler`, `isolatedModules`, `plugins: [{ name: "next" }]` |
| Type check | `next build` fails on type errors; `npx tsc --noEmit` in CI |
| Typed routes | `typedRoutes: true` then `Link href` checked; cast with `Route` |
| Aliases | `"paths": { "@/*": ["./*"] }` |
| ESLint | `next/core-web-vitals` + `next/typescript`; flat config `eslint.config.mjs` |
| Analyzer | `@next/bundle-analyzer`, `ANALYZE=true next build` |
| Instrumentation | `instrumentation.ts` -> `register()`, `onRequestError`; guard with `NEXT_RUNTIME` |

---

## Practice Questions

**1. Why can't `next.config.ts` use the `@/` path alias, and why do changes require a restart?**

<details>
<summary>Answer</summary>

The config is loaded directly by Node.js when the `next` CLI starts, before any bundler resolves aliases, so only relative or package imports work. It is evaluated once at startup and not hot reloaded, so you must restart `next dev` after editing it.
</details>

**2. In what order are `.env` files resolved, and which should hold secrets?**

<details>
<summary>Answer</summary>

Real environment variables win, then `.env.$(NODE_ENV).local`, `.env.local` (skipped in test), `.env.$(NODE_ENV)`, and finally `.env`. Secrets belong in `.env.local` (or host-provided variables) which are gitignored; committed files should contain only non-secret defaults.
</details>

**3. What exactly does the `NEXT_PUBLIC_` prefix do, and what are its risks?**

<details>
<summary>Answer</summary>

It makes Next.js inline the variable's value as a literal string into the client JavaScript at build time. Anyone can read it, so it must never hold secrets. It is also fixed at build time, so changing the value requires a rebuild, and it must be referenced as `process.env.NEXT_PUBLIC_NAME` (not dynamically).
</details>

**4. Your Docker image built in CI shows the staging API URL in production. Why, and what are the fixes?**

<details>
<summary>Answer</summary>

`NEXT_PUBLIC_` values were inlined during `next build` with the staging value. Fix by building per environment (pass build args), or by not using `NEXT_PUBLIC_` for it: read a normal server variable at request time in a dynamic Server Component and pass it to client code via props or a provider, or serve it from a config endpoint.
</details>

**5. What is the difference between a redirect and a rewrite in `next.config`?**

<details>
<summary>Answer</summary>

A redirect sends a 307/308 response and the browser URL changes; use it for moved content. A rewrite maps the request to another destination internally (even to an external host) and keeps the URL the same; use it for aliases, proxying APIs, or gradual migrations. Rewrites have `beforeFiles`, `afterFiles` and `fallback` phases.
</details>

**6. How do you add security headers, and what makes a nonce-based CSP different?**

<details>
<summary>Answer</summary>

Use `async headers()` in `next.config` with entries such as `X-Content-Type-Options`, `Referrer-Policy`, `Strict-Transport-Security`, and a CSP. Config headers are static; a nonce-based CSP needs a unique nonce per request generated in middleware, passed to scripts, and forces pages to render dynamically because static HTML cannot contain a per-request nonce.
</details>

**7. When would you use `output: "standalone"` versus `output: "export"`?**

<details>
<summary>Answer</summary>

`standalone` creates a minimal Node server bundle (`node .next/standalone/server.js`) with all features, ideal for Docker/Kubernetes. `export` generates purely static files in `out/` for static hosting but disables server features (dynamic rendering, middleware, Server Actions, image optimization, ISR, redirects/rewrites/headers config).
</details>

**8. What do `strict`, `isolatedModules` and the `next` TypeScript plugin do?**

<details>
<summary>Answer</summary>

`strict` enables TypeScript's full strict checks. `isolatedModules` ensures each file can be compiled independently, as required by SWC (so type re-exports need `export type`). The `next` plugin adds editor-time checks specific to Next.js, such as invalid `"use client"` props, wrong metadata exports and segment config values.
</details>

**9. How do typed routes help, and how do you handle a dynamically built URL?**

<details>
<summary>Answer</summary>

With `typedRoutes: true`, `Link href` and router methods are checked against routes generated from the `app/` directory, so typos fail at compile time. For strings TypeScript cannot verify, cast with `as Route` (from `next`) or use the object form with `pathname` and `query`.
</details>

**10. What is `instrumentation.ts` for and how do you avoid bundling Node-only code for the Edge runtime?**

<details>
<summary>Answer</summary>

It exports `register()` which runs once at server startup (and optionally `onRequestError` for reporting server errors), used for OpenTelemetry, Sentry and one-time setup. Check `process.env.NEXT_RUNTIME` and dynamically `import()` runtime-specific files (for example only when it equals `"nodejs"`) so Node-only modules are not bundled for Edge.
</details>
