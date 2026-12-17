# Astro SSR, Adapters and Rendering Modes

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Static vs On-Demand Rendering](#1-static-vs-on-demand-rendering)
2. [Choosing the Output Mode and Per-Route Prerender](#2-choosing-the-output-mode-and-per-route-prerender)
3. [Adapters Overview](#3-adapters-overview)
4. [The Node Adapter](#4-the-node-adapter)
5. [Vercel Netlify and Cloudflare](#5-vercel-netlify-and-cloudflare)
6. [The Request Context in Pages and Endpoints](#6-the-request-context-in-pages-and-endpoints)
7. [Cookies](#7-cookies)
8. [Response Headers and Status](#8-response-headers-and-status)
9. [Streaming and Server Islands](#9-streaming-and-server-islands)
10. [Sessions](#10-sessions)
11. [Route Caching](#11-route-caching)
12. [Redirects and Rewrites](#12-redirects-and-rewrites)
13. [On-Demand Rendering Gotchas](#13-on-demand-rendering-gotchas)
14. [Deploying and Operating a Node Server](#14-deploying-and-operating-a-node-server)
15. [Quick Cheat Sheet](#quick-cheat-sheet)
16. [Practice Questions](#practice-questions)

---

> **Version notes.** Verified with **astro 7.5.2** on Node 24.16 (Astro 7 requires Node 22.23.4 or newer; Node 22.22.3 was refused with `Node.js v22.22.3 is not supported by Astro!`). Adapter versions installed and built in the scratch projects: `@astrojs/node` 11.2.1, `@astrojs/vercel` 12.0.2, `@astrojs/netlify` 8.2.15, `@astrojs/cloudflare` 15.0.0. Corrections to old tutorials: **`output: 'hybrid'` was removed** (only `'static'` and `'server'` exist; per-route `prerender` gives the hybrid behaviour); sessions arrived in 5.7.0 and in 7.x are configured with `sessionDrivers` from `astro/config`; route caching (`cache`, `routeRules`, `Astro.cache`) arrived in 7.0.0; `session: false` (7.2.0) disables sessions entirely; `Astro.locals` must be typed with `App.Locals` in `src/env.d.ts`.

---

## 1. Static vs On-Demand Rendering

Astro can produce HTML in two moments.

| Mode | HTML is created | Needs a server? | Good for |
|---|---|---|---|
| Static (prerendered) | During `astro build` | No (CDN or any file host) | Marketing pages, docs, blogs, product catalogues |
| On-demand (SSR) | On each request | Yes (an adapter) | Personalisation, authentication, forms, fresh data, APIs |

A single project can mix both. Everything in section 1 to 3 is about choosing and enabling them.

What you gain from on-demand rendering:

- Access to the request: headers, cookies, query string, client address.
- Per-user pages, authentication, A/B tests.
- API endpoints with any HTTP method.
- Actions and sessions.
- Fresh data without rebuilding.

What it costs: a runtime to host, cold starts on serverless, a need to think about caching, and every bug is now a production bug rather than a build failure.

---

## 2. Choosing the Output Mode and Per-Route Prerender

There are only two values for `output` in Astro 7 (the config type is `'static' | 'server'`):

```js
// astro.config.mjs
import { defineConfig } from 'astro/config';
import node from '@astrojs/node';

export default defineConfig({
  output: 'server',                      // render on demand by default
  adapter: node({ mode: 'standalone' }),
});
```

| Setting | Default for each route | Opt out per route |
|---|---|---|
| `output: 'static'` (default) | Prerendered | `export const prerender = false` |
| `output: 'server'` | On demand | `export const prerender = true` |

Adding an adapter alone does not make pages dynamic. A static project with an adapter still prerenders everything, except routes that say `prerender = false`.

### Per-route examples

```astro
---
// src/pages/static.astro in an output: 'server' project
export const prerender = true;
const t = new Date().toISOString();
---
<p>built at {t} prerendered={String(Astro.isPrerendered)}</p>
```

Verified: the server returned the same timestamp (`built at 2026-12-17T11:51:49.020Z prerendered=true`) on two requests one second apart, because the file was produced at build time and served from `dist/client`.

```astro
---
// src/pages/dashboard.astro in an output: 'static' project
export const prerender = false;
---
```

The same flag works in endpoints (`export const prerender = true` in `data.json.ts` produced a static `/data.json` file).

### Rules for the prerender export

- It must be a **literal** `true` or `false` (the compiler reads it statically). You cannot compute it from an environment variable in the file; instead set `output` in config.
- It can be placed in `.astro`, `.md`/`.mdx` (frontmatter), and `.ts` endpoint files.

### What happens without an adapter

A real error from a static project with one `prerender = false` route and no adapter:

```text
[NoAdapterInstalled] Cannot use server-rendered pages without an adapter. Please install and configure the appropriate server adapter for your final deployment.
  Hint:
    See https://docs.astro.build/en/guides/on-demand-rendering/ for more information.
```

Install an adapter with `npx astro add node` (or `vercel`, `netlify`, `cloudflare`), which edits `astro.config.mjs` and `package.json` for you.

### Static pages that need some dynamic bits

You do not always need SSR:

| Need | Static-friendly solution |
|---|---|
| A little personalisation | Client script reading a cookie or fetching JSON |
| A dynamic widget on a cached page | Server island (`server:defer`), section 9 |
| Rebuild on CMS change | Deploy hook and `getStaticPaths` |
| Form handling | Endpoint or Action on a single on-demand route |

### Common mistakes

- Setting `prerender = false` without an adapter.
- Expecting `Astro.request.headers` to contain real headers on prerendered pages. At build time there is no real request, and Astro logs a warning (shown in the next section's gotchas).
- Using `output: 'hybrid'` from an old tutorial. It is not a valid value in this version.

---

## 3. Adapters Overview

An adapter converts Astro's server bundle into whatever the target platform expects. Without it, `astro build` can only produce static files.

| Adapter | Target | Build output (seen in the scratch builds) |
|---|---|---|
| `@astrojs/node` | Any Node server, Docker, VPS | `dist/server/entry.mjs` plus `dist/client/` |
| `@astrojs/vercel` | Vercel (serverless or edge-compatible) | `.vercel/output/` with `config.json`, `static/`, `functions/_render.func` |
| `@astrojs/netlify` | Netlify Functions | `.netlify/v1/functions/ssr`, `.netlify/build/entry.mjs`, a generated `_redirects` |
| `@astrojs/cloudflare` | Cloudflare Workers with static assets | `.cloudflare/output/v1/` with `workers/default/` and `workers/prerender/`, bindings in `worker.config.json` |

Community adapters exist for Deno, Bun, AWS Lambda and others. The adapter also provides default **session** and **image** integrations, which the later sections cover.

### How to add one

```bash
npx astro add node
# or install manually
npm i @astrojs/node
```

```js
import { defineConfig } from 'astro/config';
import node from '@astrojs/node';

export default defineConfig({ output: 'server', adapter: node({ mode: 'standalone' }) });
```

### What the adapter changes at build time

1. The build creates a server entry that renders your routes.
2. Prerendered pages are written into the client folder as static files.
3. Static files and hashed assets are copied to the platform's static layout.
4. Platform config is generated (redirect rules, headers, function manifests).

### Adapter hooks and custom adapters

An adapter is an Astro integration that calls `setAdapter()` in the `astro:config:done` hook, naming an entrypoint that exports a `createExports(manifest)` function. Features it can declare include static output support, session driver defaults, and `getSecret()` support for `astro:env`. Most developers never write one, but knowing this explains why `astro:env` secrets and `Astro.session` work differently per platform.

### Common mistakes

- Installing two adapters.
- Developing on Node but deploying to Cloudflare, then using a Node-only API (`fs`, `child_process`) in code that runs on Workers.
- Forgetting to re-run the build after changing adapter options.

---

## 4. The Node Adapter

The Node adapter has two modes, set with `mode`.

| Mode | What you get | Use when |
|---|---|---|
| `standalone` | A ready-to-run HTTP server in `dist/server/entry.mjs` that also serves `dist/client` static files | Containers, VPS, PaaS (Fly.io, Railway, Render) |
| `middleware` | Exports a `handler(req, res, next, locals)` for use inside Express, Fastify, Connect or Hono's Node adapter | You already have a Node server and want Astro in it |

### Standalone

```js
adapter: node({ mode: 'standalone' })
```

```bash
npm run build
PORT=4402 HOST=127.0.0.1 node dist/server/entry.mjs
```

Real startup log:

```text
[@astrojs/node] Enabling sessions with filesystem storage
...
[@astrojs/node] Server listening on http://127.0.0.1:4402
```

Runtime environment variables read by the standalone server (from the adapter source): `PORT` (default 8080 when not set in config), `HOST` (`localhost` by default; use `0.0.0.0` in containers), `ASTRO_NODE_AUTOSTART` (set to `disabled` to import without listening), `ASTRO_NODE_LOGGING` (`disabled` silences the startup log), and `SERVER_CERT_PATH` plus `SERVER_KEY_PATH` for HTTPS.

The standalone server serves the static files from `dist/client` first and falls back to Astro for everything else. In the scratch project the prerendered `/static` page and the hashed `/_astro/*` files came from the static handler, while `/info` came from the SSR handler.

### Middleware mode with Express (verified)

```js
// astro.config.mjs
adapter: node({ mode: 'middleware' })
```

```js
// server.mjs
import express from 'express';
import { handler as ssrHandler } from './dist/server/entry.mjs';

const app = express();
app.use(express.static('dist/client/'));          // serve built assets
app.get('/health', (req, res) => res.send('ok'));
// The 4th argument becomes Astro.locals
app.use((req, res, next) => ssrHandler(req, res, next, { fromExpress: 'express-user' }));
app.listen(4403);
```

With a page that prints `Astro.locals.fromExpress`, the real results were:

```text
GET /        -> <p>hello express-user</p>
GET /health  -> ok
GET /nope    -> HTTP/1.1 404 Not Found
```

So you can pass data from Express (a session user, a database handle) into Astro through `locals`. Order matters: put Astro last, because it answers every unmatched path. In middleware mode, **you** must serve static files.

### Adapter options worth knowing

| Option | Meaning |
|---|---|
| `mode` | `'standalone'` or `'middleware'` (required) |
| `staticHeaders` | Save CSP headers for static pages in the framework headers file |
| `bodySizeLimit` | Maximum request body size in bytes (default 1 GB; set a smaller value for public apps) |
| `experimentalDisableStreaming` | Turn off HTML streaming if a proxy cannot handle it |

### Docker example

```dockerfile
FROM node:24-slim AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:24-slim
WORKDIR /app
COPY --from=build /app/dist ./dist
COPY --from=build /app/node_modules ./node_modules
COPY package.json ./
ENV HOST=0.0.0.0 PORT=4321
EXPOSE 4321
CMD ["node", "./dist/server/entry.mjs"]
```

Run `npm ci` inside the image (as above) so native packages such as `sharp` match the container's platform.

### `astro preview`

`astro preview` serves the built output through the adapter's preview entrypoint. It is for checking a build locally, not for production.

### Common mistakes

- Binding to `localhost` inside Docker, so the container port is unreachable. Set `HOST=0.0.0.0`.
- Forgetting that the built server does not read `.env` files.
- In middleware mode, putting Astro before static or other routes.
- Running the server with a Node version below Astro's minimum.

---

## 5. Vercel Netlify and Cloudflare

All three were built successfully in the scratch projects with a minimal server-rendered page. **Deploying and running them on the real platforms was not done**, so runtime behaviour below that is not locally verified is marked as such.

### Vercel

```js
import { defineConfig } from 'astro/config';
import vercel from '@astrojs/vercel';

export default defineConfig({
  output: 'server',
  adapter: vercel({
    // webAnalytics, imageService, isr, maxDuration, skewProtection, staticHeaders, middlewareMode ... (see the package types)
  }),
});
```

Build log (real):

```text
[@astrojs/vercel] Bundling function ../../../../dist/server/entry.mjs
[@astrojs/vercel] Copying static files to .vercel/output/static
```

The Build Output API structure appeared: `.vercel/output/config.json` (with a rule giving `/_astro/*` the header `cache-control: public, max-age=31536000, immutable`, and routes sending `/_image` and `/_server-islands/...` to the function), `.vercel/output/static`, and `.vercel/output/functions/_render.func`. Options visible in the type definitions include `imageService`, `devImageService`, `imagesConfig`, `isr`, `maxDuration`, `skewProtection`, `edgeMiddleware` and `middlewareMode`.

Deploy with `vercel` CLI or Git integration; environment variables are set per environment in the dashboard.

### Netlify

```js
import netlify from '@astrojs/netlify';
export default defineConfig({ output: 'server', adapter: netlify() });
```

Real log lines:

```text
[@astrojs/netlify] Emitted _redirects
[@astrojs/netlify] Bundling function ../../../build/entry.mjs
[@astrojs/netlify] Generated SSR Function
```

Output went to `.netlify/v1/functions/ssr` and `.netlify/build/`. The type definitions show an `imageCDN` option and a `devFeatures` option (environment variables, images, edge functions in local development). Netlify also offers sessions with Netlify Blobs by default.

### Cloudflare

```js
import cloudflare from '@astrojs/cloudflare';
export default defineConfig({ output: 'server', adapter: cloudflare() });
```

In adapter 15.0.0 the build produced `.cloudflare/output/v1/` containing:

- `workers/default/` (the SSR worker with `bundle/entry.mjs`) and `workers/prerender/`,
- `workers/default/assets/_headers` (the log said: `Injected immutable Cache-Control for /_astro/* into _headers`),
- `worker.config.json` with bindings the adapter created automatically:

```json
{"name":"ad-cloudflare","compatibilityDate":"2026-12-10","env":{"SESSION":{"type":"kv"},"IMAGES":{"type":"images"},"ASSETS":{"type":"assets"}}}
```

That shows the default **sessions** binding (`SESSION`, a KV namespace), an **Images** binding and the static **ASSETS** binding. Cloudflare Workers is not Node: code that relies on `fs` or other Node APIs may fail unless compatibility flags are enabled. Details of reading bindings (KV, D1, R2, secrets) changed between adapter majors, so check the adapter's README for the current accessor (unverified locally).

### Comparison

| Concern | Node | Vercel | Netlify | Cloudflare |
|---|---|---|---|---|
| Runtime | Long-running process | Serverless functions | Serverless functions | Workers (V8 isolates) |
| Cold starts | None | Possible | Possible | Very small |
| Filesystem | Yes | Read-only, temporary | Read-only, temporary | No |
| In-memory state across requests | Yes (single process) | Not reliable | Not reliable | Not reliable |
| Default sessions | Filesystem (dev-friendly) | Needs a driver such as Redis or Upstash | Netlify Blobs | KV binding |
| Image optimisation | Sharp in-process | Vercel Image Optimization if enabled | Netlify Image CDN if enabled | Images binding or passthrough |

### Choosing

- **Need WebSockets, background jobs, long requests, a database on the same network:** Node on a VPS or container platform.
- **Git-push deploys with previews and a global CDN:** Vercel or Netlify.
- **Edge latency and cheap scale, willing to follow Workers constraints:** Cloudflare.

### Common mistakes

- Using module-level variables as a cache on serverless hosts and assuming they persist.
- Writing uploaded files to disk on serverless platforms.
- Adding Node-only dependencies to a Workers project.

---

## 6. The Request Context in Pages and Endpoints

The same set of properties exists on `Astro` in `.astro` files and on the context argument in endpoints, actions and middleware (`APIContext`).

| Property | Type | Notes |
|---|---|---|
| `request` | `Request` | Standard web `Request`: `headers`, `method`, `json()`, `formData()`, `signal` |
| `url` | `URL` | Parsed URL of the request |
| `params` | object | Dynamic route params |
| `props` | object | Props from `getStaticPaths` |
| `cookies` | `AstroCookies` | Section 7 |
| `locals` | `App.Locals` | Per-request storage shared with middleware |
| `clientAddress` | string | Visitor IP (needs adapter support) |
| `session` | `AstroSession` or undefined | Section 10 |
| `cache` | `CacheLike` | Section 11 |
| `redirect(path, status)` / `rewrite(path)` | functions | Section 12 |
| `isPrerendered` | boolean | True during a static build |
| `routePattern` | string | For example `/api/whoami` |
| `currentLocale`, `preferredLocale` | string | With i18n routing |
| `site`, `generator` | URL, string | From config and the Astro version |
| `csp` | helpers | Insert CSP directives and hashes (when CSP is enabled) |
| `getActionResult`, `callAction` | functions | Actions |
| `logger` | `AstroRuntimeLogger` | `info`, `warn`, `error` |

Only pages (`.astro` files) additionally have `Astro.response` (to set status and headers) and `Astro.slots`.

### A tour page

The scratch project had this page:

```astro
---
// src/pages/info.astro (output: 'server')
const ua = Astro.request.headers.get('user-agent');
Astro.cookies.set('seen', '1', { path: '/' });
Astro.response.headers.set('x-from-page', 'info');
---
<p>ua={ua}</p>
<p>addr={Astro.clientAddress}</p>
<p>prerendered={String(Astro.isPrerendered)} route={Astro.routePattern}</p>
```

Real response (trimmed):

```text
HTTP/1.1 200 OK
content-type: text/html
set-cookie: seen=1; Path=/
x-from-page: info

<p>ua=curl/8.7.1</p><p>addr=127.0.0.1</p><p>prerendered=false route=/info</p>
```

### clientAddress and proxies

The IP is taken from the connection. With the Node adapter, an `X-Forwarded-For: 203.0.113.9` header sent by curl did **not** change `clientAddress` (it stayed `127.0.0.1`). Behind a reverse proxy or load balancer you will see the proxy's address unless the adapter or platform maps the forwarded address for you. For rate limiting and audit logs, read the header that **your** trusted proxy sets (and strip client-supplied copies at the proxy), for example `request.headers.get('x-forwarded-for')`. Never trust it when requests can reach Astro directly.

### URL and origin

`Astro.url.origin` in the scratch server reported `http://localhost:4402` even when the request was made to `127.0.0.1:4402`. Astro does not trust the `Host` or `X-Forwarded-Host` headers by default. To make Astro honour forwarded hosts from your proxy, configure allowed hosts:

```js
export default defineConfig({
  security: {
    allowedDomains: [{ hostname: '**.example.com', protocol: 'https' }],
  },
});
```

Without it, `Astro.url` and the CSRF origin check use Astro's own idea of the origin. This is the first thing to configure when you deploy behind a proxy and see wrong absolute URLs or `Cross-site POST form submissions are forbidden` errors for legitimate users (section 13).

### locals

```ts
// src/env.d.ts
declare namespace App {
  interface Locals {
    user?: { id: string; role: 'admin' | 'user' };
    requestId: string;
  }
  interface SessionData {
    cartCount: number;
  }
}
```

Middleware fills `locals`; pages, endpoints and actions read it. The Node middleware mode also fills it from the fourth argument of the handler.

### Reading the body

```ts
const json = await request.json();
const form = await request.formData();    // fields and File objects
const text = await request.text();
```

A request body can be read only once; clone (`request.clone()`) if two pieces of code need it.

### Common mistakes

- Using `Astro.request.headers` on prerendered pages.
- Trusting `clientAddress` behind a proxy without configuring it.
- Forgetting to extend `App.Locals`, so `locals.user` is a type error.

---

## 7. Cookies

`Astro.cookies` (and `context.cookies`) reads cookies from the request and queues `Set-Cookie` headers for the response.

| Method | Purpose |
|---|---|
| `get(name)` | Returns a cookie object with `.value`, `.json()`, `.number()`, `.boolean()`, or `undefined` |
| `has(name)` | Whether it exists in the request or was set in this response |
| `set(name, value, options)` | Queue a `Set-Cookie`; objects are JSON-serialised |
| `delete(name, options)` | Queue an expiring cookie; `path` and `domain` must match the original |
| `headers()` / `consume()` | Iterate the queued `Set-Cookie` header strings (rarely needed) |

```ts
// src/pages/api/sess.ts
import type { APIRoute } from 'astro';

export const GET: APIRoute = ({ cookies }) => {
  cookies.set('theme', JSON.stringify({ dark: true }), {
    path: '/', maxAge: 60, httpOnly: true, sameSite: 'strict',
  });
  cookies.delete('old', { path: '/' });
  return Response.json({ has: cookies.has('theme'), theme: cookies.get('theme')?.json() });
};
```

Verified headers sent by the real server:

```text
set-cookie: theme=%7B%22dark%22%3Atrue%7D; Max-Age=60; Path=/; HttpOnly; SameSite=Strict
set-cookie: old=deleted; Path=/; Expires=Thu, 01 Jan 1970 00:00:00 GMT
```

Note how the value was URL-encoded and how `delete` is implemented by setting an expired date.

### Cookie options

| Option | Effect |
|---|---|
| `httpOnly` | Not readable from JavaScript; use for session and auth cookies |
| `secure` | Only sent over HTTPS (in dev on `http://localhost` browsers still allow it for `localhost`) |
| `sameSite` | `'lax'` (good default), `'strict'`, `'none'` (needs `secure`) |
| `path`, `domain` | Scope |
| `maxAge`, `expires` | Lifetime in seconds or a `Date` |
| `encode` | Custom encoder |

### Security habits

- Auth and session cookies: `httpOnly: true`, `secure: true` in production, `sameSite: 'lax'` at minimum.
- Do not store sensitive data in the cookie itself unless it is signed or encrypted. Prefer a random session id.
- Set the cookie **before** returning a redirect in an endpoint: Astro attaches queued cookies to the response automatically, including redirects.

### Cookies on prerendered pages

Cookies are request-time data. Reading them in prerendered code gives nothing and prints the warning from section 13. Move that logic to an on-demand route, middleware guarded by `isPrerendered`, or client JavaScript.

### Common mistakes

- Deleting a cookie without the same `path`, so the browser keeps it.
- Setting `secure: true` and testing over plain HTTP on a non-localhost host.
- Storing JSON without `.json()` when reading it back (the value is a string).

---

## 8. Response Headers and Status

### In pages

```astro
---
Astro.response.status = 404;
Astro.response.statusText = 'Not Found';
Astro.response.headers.set('Cache-Control', 'public, max-age=0, s-maxage=60, stale-while-revalidate=300');
Astro.response.headers.set('X-Robots-Tag', 'noindex');
---
```

The scratch server returned `cache-control: public, max-age=0, s-maxage=60, stale-while-revalidate=300` for a page that set it this way, and `x-from-page: info` for the custom header.

### In endpoints

Construct the `Response` with exactly what you need:

```ts
export const GET: APIRoute = () =>
  new Response(JSON.stringify({ ok: true }), {
    status: 200,
    headers: { 'Content-Type': 'application/json', 'Cache-Control': 'no-store' },
  });
```

`Response.json(data, init)` sets the content type for you.

### In middleware (all responses)

```ts
export const onRequest = defineMiddleware(async (context, next) => {
  const res = await next();
  res.headers.set('x-content-type-options', 'nosniff');
  return res;
});
```

Real result: every response (pages, endpoints, redirects) carried `x-content-type-options: nosniff` and a `x-request-id` added this way.

### Returning a Response from a page

A page can short-circuit with a `Response`:

```astro
---
const post = await getPost(Astro.params.id);
if (!post) return new Response(null, { status: 404, statusText: 'Not found' });
---
```

Verified: `HTTP/1.1 404 Not found`. This works because the frontmatter is the body of a function.

### Headers that deserve attention

| Header | Why |
|---|---|
| `Cache-Control` | Browser and CDN behaviour; mark user-specific pages `private, no-store` |
| `Content-Security-Policy` | XSS protection (section 4 of the security notes); Astro can also emit it as a `<meta>` |
| `Strict-Transport-Security` | Usually set at the proxy or platform |
| `Set-Cookie` | Prefer the `cookies` API over manual headers |
| `Vary` | Required when a cached response differs by header such as `Accept-Language` |
| `X-Request-Id` | Correlate logs |

### Static headers for prerendered files

A static file is served by the platform's file server, so your code cannot set headers per request. Use the platform's headers file: Netlify and Cloudflare read `_headers` (the Cloudflare adapter wrote one with the immutable `/_astro/*` rule), Vercel uses `vercel.json` or the Build Output config, and the Node adapter has a `staticHeaders` option aimed at emitting the CSP header of static pages when CSP is enabled (not exercised locally).

### Common mistakes

- Setting headers on `Astro.response` in a component other than the page (only the page object counts; child components should use `Astro.response` carefully, as it is shared).
- Returning HTML pages with `Cache-Control: public` while the page reads cookies.
- Putting security headers only in dev.

---

## 9. Streaming and Server Islands

### HTML streaming

On-demand pages are streamed: Astro flushes HTML as soon as parts are ready, and awaits asynchronous expressions at their position in the template. Real measurement from the Node adapter, for a page that renders a heading, then an expression that resolves after 1.5 seconds, then more markup:

```text
26 ms    "<!DOCTYPE html><html><body><h1>head first</h1>"
1524 ms  "<p>slow part</p><p>tail</p></body></html>"
```

The first chunk arrived immediately and the rest 1.5 seconds later. The page code:

```astro
---
const slow = async (ms: number, label: string) => { await new Promise(r => setTimeout(r, ms)); return label; };
---
<html><body>
<h1>head first</h1>
{slow(1500, 'slow part').then(v => <p>{v}</p>)}
<p>tail</p>
</body></html>
```

Rules of thumb:

- Anything awaited in the **frontmatter** delays the first byte. Anything awaited in the **template** (or in child components) allows the earlier markup to stream.
- Components render in order; a slow component blocks later siblings, not earlier ones.
- Response status and headers must be decided before streaming starts, so you cannot change the status from a late component.
- Some proxies buffer responses; disable buffering for streamed pages (`X-Accel-Buffering: no` for nginx) or use the adapter's `experimentalDisableStreaming`.

### Server islands

A **server island** defers a component to a separate request while the surrounding page is served immediately (and can be cached):

```astro
---
import Avatar from '../components/Avatar.astro';
---
<header>
  <Avatar server:defer>
    <span slot="fallback">...</span>
  </Avatar>
</header>
```

The island's HTML is fetched from a route under `/_server-islands/` (the Vercel and Netlify builds included rules for it). Props are encrypted into the request body and bounded by `security.serverIslandBodySizeLimit` (1 MB default, since 6.0.0). Use islands for personalised fragments (cart count, user menu) in otherwise cacheable pages. They require an adapter.

| Technique | Blocks first byte? | Needs a server? | Use |
|---|---|---|---|
| `await` in frontmatter | Yes | If on demand | Data required for the page |
| `await` in template/child | Partly | If on demand | Slow below-the-fold data |
| `server:defer` | No | Yes | Personalised or slow fragments in cached pages |
| Client fetch | No | No | Interactions |

### Common mistakes

- Awaiting a slow API in the layout frontmatter and blocking every page.
- Expecting to set response headers after streaming started.
- Using server islands for data that is needed for SEO (the island loads after the shell).

---

## 10. Sessions

The sessions API (5.7.0) stores per-visitor data on the server keyed by a session cookie, so you do not put the data itself in a cookie. `Astro.session` / `context.session` is `undefined` when sessions are not configured.

### Configuration

The Node adapter enables sessions automatically (the build printed `[@astrojs/node] Enabling sessions with filesystem storage`). Netlify defaults to Netlify Blobs and Cloudflare to a KV binding. For other adapters, or to override, choose a driver:

```js
import { defineConfig, sessionDrivers } from 'astro/config';

export default defineConfig({
  adapter: vercel(),
  session: {
    driver: sessionDrivers.redis({ url: process.env.REDIS_URL }),
    cookie: { name: 'sid', sameSite: 'lax', secure: true },
    ttl: 3600, // default expiry for values, in seconds
  },
});
```

`sessionDrivers` offers many unstorage-based drivers (`fs`, `fsLite`, `redis`, `upstash`, `cloudflareKVBinding`, `netlifyBlobs`, `mongodb`, `s3`, `db0`, `lruCache` and more). Defaults for the cookie: `{ name: "astro-session", sameSite: "lax", httpOnly: true, secure: true }`. Session drivers are configured at build time, so environment values used in the config are inlined; create your own driver entrypoint if you need runtime configuration. Setting `session: false` (7.2.0) removes the session runtime from the SSR bundle, which helps serverless cold starts.

The older `driver: 'redis', options: {...}` string form is deprecated and scheduled for removal in Astro 8; use the `sessionDrivers` helpers.

### Using the session

Type your data once:

```ts
// src/env.d.ts
declare namespace App {
  interface SessionData {
    cartCount: number;
    user?: { id: string; name: string };
  }
}
```

```ts
// src/pages/api/sess.ts
export const GET: APIRoute = async ({ session, url }) => {
  const act = url.searchParams.get('a');
  if (act === 'inc') {
    const n = ((await session!.get('cartCount')) ?? 0) + 1;
    session!.set('cartCount', n, { ttl: 60 });
    return Response.json({ n, id: session!.sessionID });
  }
  if (act === 'regen')   { await session!.regenerate(); return Response.json({ id: session!.sessionID }); }
  if (act === 'destroy') { session!.destroy();          return Response.json({ destroyed: true }); }
  return Response.json({ n: await session!.get('cartCount') });
};
```

Real behaviour from the scratch server (using a cookie jar):

| Call | Response |
|---|---|
| `?a=inc` | `{"n":1,"id":"62dc6b54-..."}` |
| `?a=inc` again | `{"n":2,"id":"62dc6b54-..."}` (same id, value persisted) |
| `?a=regen` | `{"id":"70c174ff-..."}` (new id after `regenerate()`, data kept: the next read returned `n: 2`) |
| `?a=destroy` then `?a=inc` | `{"destroyed":true}` then `{"n":1,"id":"94528bed-..."}` (everything reset, new id) |

### API summary

| Method | Purpose |
|---|---|
| `await session.get(key)` | Read a value (typed through `App.SessionData`) |
| `session.set(key, value, { ttl })` | Write a value (serialised; synchronous call, persisted at the end of the request) |
| `await session.has(key)`, `keys()`, `values()`, `entries()` | Inspect |
| `session.delete(key)` | Remove one value |
| `session.destroy()` | Delete the session and cookie |
| `await session.regenerate()` | New id with the same data (use after login to prevent fixation) |
| `session.sessionID` | Current id (getter) |
| `await session.load(id)` | Load a session by id (advanced, for custom flows) |

Values must be serialisable by the session driver (strings, numbers, booleans, plain objects and arrays are safe). Do not store class instances or functions.

### Sessions vs cookies vs JWT

| Need | Pick |
|---|---|
| Shopping cart, flash messages, login state with server-side revocation | Session |
| Small non-sensitive preferences | Plain cookie |
| Stateless API tokens across services | Signed token (JWT), with the usual caveats (the security notes cover them) |

### Common mistakes

- Using the default filesystem driver on a platform with an ephemeral or read-only disk or with several instances.
- Not regenerating the session id at login.
- Storing large objects (the whole user record) rather than an id.
- Reading `Astro.session` on a prerendered page.

---

## 11. Route Caching

Route caching (Astro 7.0.0) caches **rendered responses** of on-demand routes behind a provider. It is separate from `Cache-Control` headers but cooperates with them: the provider decides how responses are stored and what headers go out.

```js
// astro.config.mjs
import { defineConfig, memoryCache } from 'astro/config';
import node from '@astrojs/node';

export default defineConfig({
  output: 'server',
  adapter: node({ mode: 'standalone' }),
  cache: { provider: memoryCache() },
  routeRules: {
    '/cached-page': { maxAge: 60, swr: 30, tags: ['demo'] },
    '/blog/[...path]': { maxAge: 300, swr: 60 },
  },
});
```

```astro
---
// src/pages/cached-page.astro
Astro.cache.set({ tags: ['extra'] });
---
<p>now {Date.now()} enabled={String(Astro.cache.enabled)}</p>
```

Two requests against the built server one second apart:

```text
x-astro-cache: MISS
x-astro-cache: HIT
```

The second response came from the cache (the timestamp in the body did not change).

### API

| API | Meaning |
|---|---|
| `cache.provider` | `memoryCache()` or a provider config (`{ entrypoint, config }`) supplied by an adapter or library |
| `routeRules` | Route pattern to `{ maxAge, swr, tags }` |
| `Astro.cache.set({ maxAge, swr, tags, lastModified, etag })` | Per-request additions; options merge across calls |
| `Astro.cache.set(false)` | Opt this response out |
| `Astro.cache.tags`, `Astro.cache.options` | Read the accumulated state |
| `Astro.cache.enabled` | `false` when there is no provider and in dev |
| `await cache.invalidate({ tags })` / `{ path }` | Purge entries (needs a provider) |

The same `cache` object exists on `context` in endpoints and middleware.

### Rules and cautions

- In `astro dev` nothing is cached (`enabled` is `false`). Test with a build and the real server.
- `memoryCache()` is **per process**: not shared between instances, lost on restart. For horizontal scaling choose a provider backed by your platform or CDN when available (unverified locally), or rely on `Cache-Control` and a CDN.
- Never cache personalised or authenticated pages in a shared cache. Opt them out with `Astro.cache.set(false)` or leave them out of `routeRules`.
- Tags let you invalidate related pages after a CMS publish: `await cache.invalidate({ tags: 'products' })`.

### Cache-Control headers still matter

If you only need browser and CDN caching, `Astro.response.headers.set('Cache-Control', ...)` (verified in section 8) is simpler and portable. Route caching is for caching the **server render** itself, saving CPU and upstream calls.

### Common mistakes

- Expecting dev mode to show cache hits.
- Caching a route that reads cookies.
- Believing `memoryCache()` works across several Node instances.

---

## 12. Redirects and Rewrites

### Redirect from a page or endpoint

```astro
---
// src/pages/go.astro
return Astro.redirect('/about', 301);
---
```

Verified: `HTTP/1.1 301 Moved Permanently` with `location: /about`. The default status is 302. Valid redirect statuses are 301, 302, 303, 307, 308 (and 300, 304 in the types). After a POST use **303 See Other** so the browser follows with a GET:

```ts
export const POST: APIRoute = async ({ request, cookies, redirect }) => {
  const form = await request.formData();
  if (form.get('password') !== 'letmein') return new Response('bad credentials', { status: 401 });
  cookies.set('token', 'admin-token', { httpOnly: true, sameSite: 'lax', path: '/', maxAge: 3600 });
  return redirect('/dashboard', 303);
};
```

Real result: `HTTP/1.1 303 See Other`, `location: /dashboard`, `set-cookie: token=admin-token; Max-Age=3600; Path=/; HttpOnly; SameSite=Lax`.

### Config-level redirects

```js
export default defineConfig({
  redirects: {
    '/old-blog': '/blog',
    '/posts/[slug]': '/blog/[slug]',
    '/docs': { status: 302, destination: 'https://docs.example.com' },
  },
});
```

Static builds turn these into HTML redirect pages (or platform redirect files); on-demand routes respond with real `Location` headers.

### Rewrite

A rewrite serves a different route's content **without** changing the URL:

```ts
// middleware
if (context.url.pathname === '/old-about') return context.rewrite('/about');
```

```astro
---
return Astro.rewrite('/404');
---
```

Verified: `GET /old-about` returned `200` with the About page body. Rewrites are useful for A/B tests, locale fallbacks and custom 404s. `rewrite()` accepts a path string, a `URL` or a `Request`.

### Redirect or rewrite?

| Want | Use |
|---|---|
| Change the address bar, SEO redirect | `redirect` |
| Keep the URL, show other content | `rewrite` |
| After a form POST | `redirect(..., 303)` |
| Auth gate | `redirect('/login')` (middleware) |

### Common mistakes

- Redirect loops (login page requiring login).
- Using 301 for temporary redirects, which browsers cache aggressively.
- Using `redirect` after a POST with 302 and re-submitting data in some clients.

---

## 13. On-Demand Rendering Gotchas

### 1. Prerendered pages have no request

During the build, `Astro.request.headers`, cookies and `clientAddress` are not real. Astro warns. The scratch build printed:

```text
[WARN] `Astro.request.headers` was used when rendering the route `src/pages/static.astro'`. `Astro.request.headers` is not available on prerendered pages. If you need access to request headers, make sure that the page is server-rendered using `export const prerender = false;` ...
```

The cause was **middleware** that read `context.cookies` for every route. Fix: skip request-dependent work when `context.isPrerendered` is true.

### 2. Origin check (CSRF) on form posts

`security.checkOrigin` defaults to `true`. For on-demand routes, unsafe requests (`POST`, `PUT`, `PATCH`, `DELETE`) with a form-like content type (`application/x-www-form-urlencoded`, `multipart/form-data`, `text/plain`) or no content type are rejected with 403 if they are cross-origin. From the real source: it uses `Sec-Fetch-Site` when present (`same-origin` and `none` pass, anything else is blocked) and otherwise compares `Origin` with the request URL's origin; with neither header the request is allowed.

Observed results against the Node server:

| Request | Result |
|---|---|
| POST form without `Origin` or `Sec-Fetch-Site` (curl) | 303 (allowed) |
| POST form with `Origin: http://evil.com` | 403 `Cross-site POST form submissions are forbidden` |
| POST form with `Sec-Fetch-Site: cross-site` | 403 |
| POST form with `Sec-Fetch-Site: same-origin` | 303 (allowed) |
| POST form with `Origin: http://localhost:4402` | allowed (Astro's origin was `http://localhost:4402`) |
| POST form with `Origin: http://127.0.0.1:4402` | **403**, because Astro's idea of the origin was `localhost` |
| POST with `application/json` and a hostile `Origin` | 200 (JSON bodies are not checked; browsers need CORS preflight for them) |

The last two rows matter: a legitimate request through a **different hostname than Astro believes it has** (a proxy, an alias, an IP) fails. Configure `security.allowedDomains` for your real hosts, and make your proxy forward the host headers. A `403` on every form after deploying behind nginx or a CDN is almost always this.

Do not turn `checkOrigin` off to "fix" it; fix the host configuration.

### 3. Server state and serverless

Module-level variables live per instance. Counters, caches and rate-limit maps are fine on one Node process and wrong on serverless or many instances. Use Redis, a database or the session driver for shared state.

### 4. The 500 for a missing secret

`astro:env` secrets are read at runtime. When one was missing in the scratch server, the page that imported it returned a 500 and logged `SESSION_SECRET is missing`. Make sure production exports every secret before the first request, and enable `env.validateSecrets` so CI catches it.

### 5. Request body limits

Actions have `security.actionBodySizeLimit` (default 1 MB) and server islands `serverIslandBodySizeLimit` (1 MB). The Node adapter has `bodySizeLimit` (1 GB default). Increase deliberately for uploads and consider direct-to-storage uploads (presigned URLs).

### 6. Trailing slashes and base paths

`trailingSlash` and `base` affect on-demand route matching and redirects. Test deploys that use a sub-path.

### 7. Long-running work

Serverless platforms cap request duration. Queue slow work (emails, image processing) and return quickly. Some platforms expose `waitUntil` for background work (Cloudflare, Vercel); the route cache provider API receives a `waitUntil` hook too.

### 8. Error pages

Create `src/pages/404.astro` and `src/pages/500.astro`. On-demand 404s render the custom page; uncaught exceptions render `500.astro`.

### 9. `Astro.cookies` and cached pages

Never cache a route that sets cookies in a shared cache.

### Checklist before going to production

1. `HOST=0.0.0.0` and `PORT` set (Node).
2. All secrets present in the real environment.
3. `security.allowedDomains` configured for the public hostnames.
4. Cache headers decided for HTML, `/_astro/*`, `/_image`.
5. Sessions use a shared driver if you run more than one instance.
6. Error pages exist and do not depend on external services.
7. Health endpoint (`/health`) for the orchestrator.
8. Logs do not contain secrets or full cookies.

---

## 14. Deploying and Operating a Node Server

### Process management

Run the standalone server under a supervisor: systemd, Docker with a restart policy, PM2, or your PaaS. Example systemd unit:

```ini
[Unit]
Description=Astro app
After=network.target

[Service]
Environment=HOST=127.0.0.1 PORT=4321
EnvironmentFile=/etc/astro-app.env
WorkingDirectory=/srv/app
ExecStart=/usr/bin/node dist/server/entry.mjs
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

### Reverse proxy (nginx) with streaming

```nginx
location / {
  proxy_pass http://127.0.0.1:4321;
  proxy_http_version 1.1;
  proxy_set_header Host $host;
  proxy_set_header X-Forwarded-For $remote_addr;
  proxy_set_header X-Forwarded-Proto $scheme;
  proxy_buffering off;          # keeps HTML streaming working
}
location /_astro/ {
  proxy_pass http://127.0.0.1:4321;
  add_header Cache-Control "public, max-age=31536000, immutable";
}
```

Pair this with `security.allowedDomains` so `Astro.url` and the origin check use your public host.

### Health and readiness

```ts
// src/pages/health.ts
export const prerender = false;
export const GET = () => new Response('ok', { headers: { 'Cache-Control': 'no-store' } });
```

### Graceful shutdown

In middleware mode the surrounding Express app controls it. In standalone mode, send `SIGTERM` and let your orchestrator stop routing before killing; keep requests short.

### Logging

The default logger prints to stdout. Astro 7 also supports a custom logger entrypoint through the `logger` config (7.0.0) so you can output JSON for log aggregators.

### Testing a build locally

```bash
npm run build
SESSION_SECRET=test-secret-123 PORT=4402 HOST=127.0.0.1 node dist/server/entry.mjs &
curl -si http://localhost:4402/api/hello
```

Use the process id of the server you started to stop it (`kill $PID`), never `pkill node`.

### Full-stack tips

- Keep business logic in `src/lib` modules shared by pages, endpoints and actions.
- Use one place (middleware) to build the request context (user, locale, request id).
- Prefer `prerender = true` for everything that can be static; make on-demand the exception.
- Treat the standalone server like any Node service: set resource limits, a health check and structured logs.

---

## Quick Cheat Sheet

| Task | Code |
|---|---|
| Render everything on demand | `output: 'server'` plus an adapter |
| One static page in a server project | `export const prerender = true` |
| One dynamic page in a static project | `export const prerender = false` (needs adapter) |
| Add an adapter | `npx astro add node` |
| Node standalone | `adapter: node({ mode: 'standalone' })`, run `node dist/server/entry.mjs` with `HOST` and `PORT` |
| Node inside Express | `mode: 'middleware'`, `handler(req, res, next, locals)` |
| Read a header | `Astro.request.headers.get('user-agent')` |
| Set cookie / delete cookie | `Astro.cookies.set(name, value, opts)` / `Astro.cookies.delete(name, { path })` |
| Set status or header | `Astro.response.status = 404`, `Astro.response.headers.set(...)` |
| Return early | `return new Response(null, { status: 404 })` in frontmatter |
| Redirect | `return Astro.redirect('/x', 301)` or `redirect('/x', 303)` after POST |
| Rewrite | `return Astro.rewrite('/404')` |
| Session | `await Astro.session?.get('k')`, `session.set('k', v)`, `regenerate()`, `destroy()` |
| Session driver | `session: { driver: sessionDrivers.redis({ url }) }` |
| Disable sessions | `session: false` (7.2.0) |
| Route cache | `cache: { provider: memoryCache() }`, `routeRules`, `Astro.cache.set({ maxAge })` |
| Deferred fragment | `<Comp server:defer />` |
| Type locals | `declare namespace App { interface Locals { ... } }` |
| Trust forwarded host | `security: { allowedDomains: [{ hostname, protocol }] }` |

| Platform | Output folder |
|---|---|
| Node | `dist/server/entry.mjs` + `dist/client` |
| Vercel | `.vercel/output` |
| Netlify | `.netlify/v1/functions/ssr` and `.netlify/build` |
| Cloudflare | `.cloudflare/output/v1` (adapter 15.0.0) |

---

## Practice Questions

**1. What are the valid values of `output` in Astro 7 and how do you get a "hybrid" site?**

<details>
<summary>Answer</summary>

`'static'` (default) and `'server'`. The old `'hybrid'` value no longer exists. Use `output: 'static'` and mark dynamic routes with `export const prerender = false`, or use `output: 'server'` and mark static routes with `export const prerender = true`; an adapter is needed whenever any route is rendered on demand. Without an adapter the build fails with `NoAdapterInstalled`.
</details>

**2. What is the difference between the Node adapter's `standalone` and `middleware` modes?**

<details>
<summary>Answer</summary>

`standalone` builds `dist/server/entry.mjs`, a complete HTTP server that serves the built static files and falls back to Astro SSR; you start it with `node` and configure `HOST` and `PORT`. `middleware` exports a `handler(req, res, next, locals)` to plug into Express or similar; you must serve static files yourself, mount Astro last, and the fourth argument becomes `Astro.locals` (verified: `{ fromExpress: 'express-user' }` rendered `hello express-user`).
</details>

**3. Your Node server runs fine locally but a container is unreachable from outside. What do you check?**

<details>
<summary>Answer</summary>

The standalone server listens on `localhost` by default, so inside Docker set `HOST=0.0.0.0` (and `PORT` to the exposed port). Also check that real environment variables (not `.env`) are provided, that dependencies were installed inside the image so native modules match, and that the proxy forwards host headers with `security.allowedDomains` configured.
</details>

**4. What does the scratch run show about `clientAddress` and `X-Forwarded-For`?**

<details>
<summary>Answer</summary>

With the Node adapter, sending `X-Forwarded-For: 203.0.113.9` directly did not change `Astro.clientAddress`, which stayed `127.0.0.1` (the socket address). Behind a proxy you see the proxy's address unless the platform adapter maps the forwarded IP. If you need the real client IP for rate limiting or logs, read the header your trusted proxy sets and ensure the proxy overwrites client-supplied values; never trust it when clients can connect to Astro directly.
</details>

**5. Describe how Astro's session API works and what you must do after login.**

<details>
<summary>Answer</summary>

`Astro.session` (or `context.session`) stores data server-side under a session id carried by a cookie (`astro-session`, `httpOnly`, `secure`, `sameSite: lax` by default). The Node adapter defaults to filesystem storage; other platforms use a configured driver from `sessionDrivers` (Redis, KV, Netlify Blobs, and so on). Use `await session.get(key)`, `session.set(key, value, { ttl })`, `delete`, `destroy()` and `regenerate()`. After login call `await session.regenerate()` to issue a new id and prevent session fixation (the scratch run showed a new id with the data kept). Type values through `App.SessionData`.
</details>

**6. A form POST to your Astro app returns `Cross-site POST form submissions are forbidden` only in production behind a reverse proxy. Why and how do you fix it?**

<details>
<summary>Answer</summary>

`security.checkOrigin` compares the browser's `Origin` (or `Sec-Fetch-Site`) with the origin Astro believes the request has. Behind a proxy Astro may see a different host (in the scratch server it reported `http://localhost:4402` for a request to `127.0.0.1`, so a form with `Origin: http://127.0.0.1:4402` got 403). Fix it by configuring `security.allowedDomains` with the public hostname and protocol and making the proxy forward `Host`/`X-Forwarded-Host` and `X-Forwarded-Proto`. Do not disable `checkOrigin`.
</details>

**7. Which requests does the origin check cover, and which does it ignore?**

<details>
<summary>Answer</summary>

Only on-demand routes, and only unsafe methods (not GET, HEAD, OPTIONS) whose content type is form-like (`application/x-www-form-urlencoded`, `multipart/form-data`, `text/plain`) or absent. `application/json` requests are not checked because browsers require a CORS preflight for them (the scratch run returned 200 for a JSON action call with a hostile `Origin`). Requests with `Sec-Fetch-Site` `same-origin` or `none` pass, other values are blocked, and requests with neither header are allowed.
</details>

**8. How does streaming work, and how can a slow component hurt your page?**

<details>
<summary>Answer</summary>

Astro flushes HTML as soon as it can and awaits asynchronous expressions at their position. In the scratch run the heading arrived after 26 ms and the rest after about 1.5 s. Work awaited in the frontmatter delays everything because nothing is sent before it finishes, so keep frontmatter fast, move slow data into child components or server islands (`server:defer`), and remember that status and headers must be set before the first chunk is sent. Proxies that buffer can break streaming (`proxy_buffering off` for nginx).
</details>

**9. How do you enable route caching and why might it appear not to work?**

<details>
<summary>Answer</summary>

Configure `cache: { provider: memoryCache() }` (or an adapter-provided provider) and optionally `routeRules` such as `'/blog/[...path]': { maxAge: 300, swr: 60 }`, then refine per request with `Astro.cache.set({ maxAge, swr, tags })` and purge with `cache.invalidate({ tags })`. Responses show `x-astro-cache: MISS` then `HIT`. It appears broken in `astro dev` because caching is disabled there (`Astro.cache.enabled` is false), on routes that opt out with `set(false)`, and across multiple instances because `memoryCache()` is per process.
</details>

**10. Compare what the Vercel, Netlify and Cloudflare adapters produce, and what was and was not verified locally.**

<details>
<summary>Answer</summary>

Vercel (12.0.2) writes the Build Output API folder `.vercel/output` with `config.json`, `static/` and `functions/_render.func`; Netlify (8.2.15) writes `.netlify/v1/functions/ssr`, `.netlify/build` and a `_redirects` file; Cloudflare (15.0.0) writes `.cloudflare/output/v1` with default and prerender workers, a `_headers` file giving `/_astro/*` an immutable cache header, and a worker config that includes `SESSION` (KV), `IMAGES` and `ASSETS` bindings. All three built successfully with a minimal on-demand page. Actually running the output on the real platforms (cold starts, sessions drivers, image services, bindings) was not tested, so treat platform runtime behaviour as unverified locally.
</details>
