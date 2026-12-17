# Astro Data Fetching and Environment Variables

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Where Data Fetching Happens](#1-where-data-fetching-happens)
2. [fetch in the Frontmatter with Top-Level Await](#2-fetch-in-the-frontmatter-with-top-level-await)
3. [Build-Time Data vs Request-Time Data](#3-build-time-data-vs-request-time-data)
4. [Error Handling and Timeouts](#4-error-handling-and-timeouts)
5. [Calling REST APIs](#5-calling-rest-apis)
6. [GraphQL and Headless CMS](#6-graphql-and-headless-cms)
7. [Fetching from a Database](#7-fetching-from-a-database)
8. [Dynamic Routes and getStaticPaths](#8-dynamic-routes-and-getstaticpaths)
9. [Caching Strategies](#9-caching-strategies)
10. [API Endpoints](#10-api-endpoints)
11. [Environment Variables with import.meta.env](#11-environment-variables-with-importmetaenv)
12. [Type-Safe Environment Variables with astro:env](#12-type-safe-environment-variables-with-astroenv)
13. [Secrets Deployment and Runtime Behaviour](#13-secrets-deployment-and-runtime-behaviour)
14. [Fetching on the Client](#14-fetching-on-the-client)
15. [Real-World Patterns and Checklist](#15-real-world-patterns-and-checklist)
16. [Quick Cheat Sheet](#quick-cheat-sheet)
17. [Practice Questions](#practice-questions)

---

> **Version notes.** Verified with **astro 7.5.2** and `@astrojs/node` 11.2.1 on Node 24.16 (Astro 7 needs Node 22.23.4 or newer, and Node 22.22.3 was rejected with `Node.js v22.22.3 is not supported by Astro!`). Features by version: `astro:env` stable since 5.0.0; `Astro.cache` and `routeRules` (route caching) 7.0.0; sessions 5.7.0; `output: 'hybrid'` no longer exists (only `'static'` and `'server'`, with per-route `prerender`). Import Zod from `astro/zod`; the old `astro:schema` import still exists but is marked deprecated and scheduled for removal in Astro 8.

---

## 1. Where Data Fetching Happens

An Astro component's frontmatter is plain server-side JavaScript or TypeScript, so you fetch data directly in it. The same code runs at different moments depending on how the route is rendered:

| Route type | When the frontmatter runs | Data freshness |
|---|---|---|
| Prerendered (static) | Once during `astro build` | Frozen until the next build |
| On-demand (SSR) | On every request | Fresh per request (unless cached) |
| Server island (`server:defer`) | On a separate request after the page shell | Fresh, but does not block the page |
| Client script or island | In the browser | Fresh per user interaction |

The first design decision for every page: **can this data be old?** If yes (blog posts, docs, marketing pages), prerender it. If it depends on the user, the time, a cookie or a query string, render on demand (or fetch it client-side).

```astro
---
// Runs on the server only. This never ships to the browser.
const res = await fetch('https://api.example.com/products');
const products = await res.json();
---
<ul>
  {products.map((p) => <li>{p.name}</li>)}
</ul>
```

---

## 2. fetch in the Frontmatter with Top-Level Await

`await` works at the top level of frontmatter. Astro uses the standard `fetch` available in Node 18+ (the Node adapter runs on your Node version; Workers use their own).

```astro
---
interface Post { id: number; title: string; body: string }

const response = await fetch('https://jsonplaceholder.typicode.com/posts?_limit=5');
const posts: Post[] = await response.json();
---
<h1>Latest posts</h1>
{posts.map((post) => (
  <article>
    <h2>{post.title}</h2>
    <p>{post.body}</p>
  </article>
))}
```

### Parallel vs sequential

Awaiting one call after another adds the latencies. Start independent requests together:

```astro
---
// Slow: 300 ms + 300 ms
const user = await getUser();
const orders = await getOrders();

// Fast: about 300 ms
const [user2, orders2] = await Promise.all([getUser(), getOrders()]);
---
```

In the scratch project, `Promise.all` of two calls to a local API returned both results in one render.

### Using `Astro.url`, `Astro.params` and `Astro.request`

On-demand pages can use request data to shape the query:

```astro
---
export const prerender = false;
const page = Number(Astro.url.searchParams.get('page') ?? 1);
const { slug } = Astro.params;
const res = await fetch(`https://api.example.com/items?slug=${encodeURIComponent(slug!)}&page=${page}`);
const data = await res.json();
---
```

Always `encodeURIComponent` or use `URLSearchParams` for user-controlled values.

### Streaming: do not block the whole page

A slow call in the frontmatter blocks **everything** that comes after it, because HTML is streamed only after the frontmatter finishes. Two fixes:

1. Move slow, non-critical sections into a child component so the rest of the page streams first. Components render in order and Astro flushes HTML as soon as it can.
2. Use a server island (`server:defer`) for personalised or slow parts.

Verified streaming behaviour: a page that renders `<h1>`, then awaits a 1.5 second promise inside the template, then renders more, delivered two chunks:

```text
26 ms   "<!DOCTYPE html><html><body><h1>head first</h1>"
1524 ms "<p>slow part</p><p>tail</p></body></html>"
```

Promises used inside the template (`{promise.then(v => <p>{v}</p>)}`) are awaited at that position while earlier HTML is already on the wire. This is Astro's built-in HTML streaming, and it works with the Node adapter (you can turn it off with the adapter's `experimentalDisableStreaming` option).

### Common mistakes

- Thinking the frontmatter code also runs in the browser (it does not).
- Awaiting requests sequentially when they are independent.
- Forgetting `res.ok` checks and trying to parse an error page as JSON.
- Using `fetch` against your own `localhost` API during the build: the server is not running yet. Call your own functions directly instead.

---

## 3. Build-Time Data vs Request-Time Data

### Proof from the scratch project

A prerendered endpoint returned a timestamp:

```ts
// src/pages/data.json.ts
export const prerender = true;
export function GET() {
  return Response.json({ builtAt: new Date().toISOString() });
}
```

Two requests one second apart against the built Node server returned the same value:

```text
{"builtAt":"2026-12-17T12:03:51.212Z"}
{"builtAt":"2026-12-17T12:03:51.212Z"}
```

while an on-demand route that reports `Date.now()` changes on every call (unless cached, see section 9).

### Choosing per route

```astro
---
// src/pages/blog/index.astro in an output: 'server' project
export const prerender = true; // built once, served as a static file
---
```

```astro
---
// src/pages/dashboard.astro in an output: 'static' project
export const prerender = false; // needs an adapter, rendered per request
---
```

| Project `output` | Default | Opt in to the other with |
|---|---|---|
| `'static'` (default) | Every page prerendered | `export const prerender = false` per route (needs an adapter) |
| `'server'` | Every page on demand | `export const prerender = true` per route |

### Decision table

| Data | Choice |
|---|---|
| Blog posts, docs, product catalogue that changes a few times a day | Prerender, rebuild via webhook from the CMS |
| Prices that change every minute | On demand with route caching (`maxAge` 60) |
| Per-user data (cart, profile) | On demand, or a server island, never cached publicly |
| Search results | On demand or client-side fetch to an API endpoint |
| Rarely changing data from a slow API | Prerender and cache the API response on disk during build |

### Rebuild on content change

For static sites, wire your CMS to a deploy hook (Vercel, Netlify, Cloudflare Pages and GitHub Actions all offer one) so publishing a post triggers a rebuild. For many pages, consider `experimental.incrementalBuild` (7.2) or content collections with live loaders; both are described in the content notes.

### Build-time failures are a feature

If the API is down during a static build, an uncaught error **fails the build**, which keeps stale-but-working HTML online. Do not swallow all errors in prerendered pages just to get a green build, or you will publish an empty page.

---

## 4. Error Handling and Timeouts

Network calls fail. Handle each category deliberately.

### A reusable helper

This helper was run against the real server in the scratch project:

```astro
---
import { API_BASE } from 'astro:env/server';

async function getJson<T>(path: string): Promise<{ data?: T; error?: string }> {
  try {
    const res = await fetch(new URL(path, API_BASE), { signal: AbortSignal.timeout(2000) });
    if (!res.ok) return { error: `HTTP ${res.status}` };
    return { data: (await res.json()) as T };
  } catch (e) {
    return { error: e instanceof Error ? e.name + ': ' + e.message : 'unknown' };
  }
}

const ok = await getJson<{ hello: string }>('/api/hello?name=Astro');
const bad = await getJson('/api/nope');
const down = await getJson('http://127.0.0.1:9/x');
---
```

Real output of those three calls (JSON-stringified into the page):

| Call | Result |
|---|---|
| Existing endpoint | `{"data":{"hello":"Astro","requestId":"cdb31015"}}` |
| Missing endpoint | `{"error":"HTTP 404"}` |
| Nothing listening on the port | `{"error":"TypeError: fetch failed"}` |

`AbortSignal.timeout(ms)` is the simplest way to stop slow upstreams from hanging your page.

### Set the response status for failures (on-demand pages)

```astro
---
const { data, error } = await getJson('/api/products');
if (!data) {
  Astro.response.status = 502;
  Astro.response.statusText = 'Bad Gateway';
}
---
```

### Not found: return a 404 Response from the page

A page can return a `Response` directly from the frontmatter. Verified with this dynamic route:

```astro
---
// src/pages/posts/[id].astro
const { id } = Astro.params;
const post = id === '1' ? { title: 'First' } : undefined;
if (!post) {
  return new Response(null, { status: 404, statusText: 'Not found' });
}
---
<h1>{post.title}</h1>
```

`/posts/1` returned `HTTP/1.1 200 OK` and `/posts/9` returned `HTTP/1.1 404 Not found`. Alternatively `return Astro.rewrite('/404')` serves your 404 page content while keeping the URL.

### Retries and backoff (when it is safe)

```ts
// src/lib/http.ts
export async function fetchRetry(url: string, init: RequestInit = {}, tries = 3) {
  let lastError: unknown;
  for (let i = 0; i < tries; i++) {
    try {
      const res = await fetch(url, { ...init, signal: AbortSignal.timeout(3000) });
      if (res.status < 500) return res;       // do not retry 4xx
      lastError = new Error(`HTTP ${res.status}`);
    } catch (e) {
      lastError = e;
    }
    await new Promise((r) => setTimeout(r, 200 * 2 ** i)); // 200, 400, 800 ms
  }
  throw lastError;
}
```

Only retry idempotent requests (GET). A POST that created an order must not be blindly repeated.

### Validate the shape of external data

Do not trust JSON from outside. Parse with Zod so a changed upstream fails loudly:

```ts
import { z } from 'astro/zod';

const Product = z.object({ id: z.number(), name: z.string(), price: z.number().nonnegative() });
const Products = z.array(Product);

const raw = await (await fetch('https://api.example.com/products')).json();
const products = Products.parse(raw); // throws a ZodError with a clear message
```

### Error pages

Add `src/pages/404.astro` and `src/pages/500.astro` (on-demand adapters serve `500.astro` for uncaught errors). Keep them dependency-free so they cannot fail themselves.

### Common mistakes

- No timeout on upstream calls, so one slow vendor takes your site down.
- Returning 200 with an error message instead of a proper status.
- Logging secrets: never print request headers that contain `Authorization`.
- Catching an error in a prerendered page and silently building an empty page.

---

## 5. Calling REST APIs

### Authenticated calls

```astro
---
import { CMS_URL, CMS_TOKEN } from 'astro:env/server';

const res = await fetch(`${CMS_URL}/articles?status=published`, {
  headers: {
    Authorization: `Bearer ${CMS_TOKEN}`,
    Accept: 'application/json',
  },
});
if (!res.ok) throw new Error(`CMS request failed: ${res.status}`);
const articles = await res.json();
---
```

Secrets used in frontmatter stay on the server. Do not pass the token into client scripts or component props that are serialised for hydration.

### Pagination

```ts
// src/lib/api.ts
export async function fetchAll<T>(url: string): Promise<T[]> {
  const out: T[] = [];
  for (let page = 1; ; page++) {
    const res = await fetch(`${url}?page=${page}&per_page=100`);
    const batch: T[] = await res.json();
    out.push(...batch);
    if (batch.length < 100) return out;
  }
}
```

For static sites that need every record to build `getStaticPaths`, loop until the last page. For SSR pages, fetch only the page the user asked for.

### Passing the visitor's cookies upstream

When your API shares a domain, forward the cookie header, which is available on on-demand pages:

```astro
---
export const prerender = false;
const res = await fetch('https://api.example.com/me', {
  headers: { cookie: Astro.request.headers.get('cookie') ?? '' },
});
---
```

Never do this for prerendered pages: there is no request at build time. Real warning from the scratch build when a middleware read cookies while a prerendered route was rendered:

```text
[WARN] `Astro.request.headers` was used when rendering the route `src/pages/static.astro'`. `Astro.request.headers` is not available on prerendered pages.
```

The fix is to guard such middleware code with `if (!context.isPrerendered)`.

### Typed API clients

For larger apps, put calls in `src/lib/` and return typed results. The same module can be imported by pages, endpoints and actions:

```ts
// src/lib/products.ts
export type Product = { id: number; name: string; price: number };

export async function listProducts(): Promise<Product[]> {
  const res = await fetch(`${import.meta.env.API_URL}/products`);
  if (!res.ok) throw new Error('products failed');
  return res.json();
}
```

### Common mistakes

- Hard-coding `http://localhost:3000` in code that also runs in production.
- Forwarding the user's `Authorization` or cookies to third parties.
- Re-implementing a client in every page instead of one `src/lib` module.

---

## 6. GraphQL and Headless CMS

GraphQL is just a POST with a query string. No client library is required for simple reads.

```ts
// src/lib/graphql.ts
import { CMS_GRAPHQL_URL, CMS_TOKEN } from 'astro:env/server';

export async function gql<T>(query: string, variables: Record<string, unknown> = {}): Promise<T> {
  const res = await fetch(CMS_GRAPHQL_URL, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', Authorization: `Bearer ${CMS_TOKEN}` },
    body: JSON.stringify({ query, variables }),
    signal: AbortSignal.timeout(5000),
  });
  if (!res.ok) throw new Error(`GraphQL HTTP ${res.status}`);
  const json = await res.json();
  if (json.errors?.length) throw new Error(json.errors.map((e: any) => e.message).join('; '));
  return json.data as T;
}
```

```astro
---
import { gql } from '../lib/graphql';

const { posts } = await gql<{ posts: { slug: string; title: string }[] }>(`
  query { posts(first: 20) { slug title } }
`);
---
<ul>{posts.map((p) => <li><a href={`/blog/${p.slug}`}>{p.title}</a></li>)}</ul>
```

Note that GraphQL returns HTTP 200 even for query errors, so check `json.errors`.

### Content Layer loaders

For content you want to treat as a **collection** (typed, queryable with `getCollection()`, cached between builds), write a loader instead of fetching in each page. A loader loads data into Astro's data store at build time, and live collections (`defineLiveCollection`) fetch at request time; their entries can carry a cache hint that `Astro.cache.set()` accepts. Choose by freshness need.

```ts
// src/content.config.ts
import { defineCollection } from 'astro:content';
import { z } from 'astro/zod';

const products = defineCollection({
  loader: async () => {
    const res = await fetch('https://api.example.com/products');
    const items = await res.json();
    return items.map((p: any) => ({ id: String(p.id), ...p })); // each entry needs a string id
  },
  schema: z.object({ name: z.string(), price: z.number() }),
});

export const collections = { products };
```

### Official CMS integrations

Most headless CMS vendors (Contentful, Sanity, Storyblok, Strapi, Hygraph, Payload, WordPress via REST or WPGraphQL) publish an Astro guide or SDK, and many offer visual preview. Common architecture:

1. Static site on a CDN.
2. CMS webhook calls a deploy hook after publish.
3. Preview environment: an SSR route or a separate deployment with `prerender = false` using the CMS preview token (read from `astro:env` as a secret).

### Images from a CMS

Pass width and height, and allow the CMS host in `image.domains` (see the images notes).

### Common mistakes

- Treating a GraphQL `200` as success.
- Querying the entire schema in every page. Select only needed fields to keep builds fast and responses small.
- Using a CMS delivery token with write permission in the build environment.

---

## 7. Fetching from a Database

Astro itself does not bundle an ORM, but frontmatter, endpoints and actions run on the server, so any Node-compatible client works.

```astro
---
export const prerender = false;
import { db } from '../lib/db';        // Drizzle, Prisma, Kysely, pg, etc.
import { products } from '../lib/schema';
import { desc } from 'drizzle-orm';

const latest = await db.select().from(products).orderBy(desc(products.createdAt)).limit(10);
---
<ul>{latest.map((p) => <li>{p.name}</li>)}</ul>
```

| Option | Good for | Caveat |
|---|---|---|
| Postgres with `pg`, Drizzle or Prisma | Normal servers (Node adapter, containers) | Serverless needs pooling (PgBouncer, Neon, Supabase pooler) |
| Turso or libSQL | Edge and serverless | HTTP based, works on Workers |
| Cloudflare D1, KV | Workers | Access through the adapter's bindings (check the Cloudflare adapter docs for the current accessor; unverified locally) |
| Astro DB (`@astrojs/db`) | Small apps, Turso-backed | Check the current status in the docs before choosing |
| MongoDB | Documents | Reuse the client across requests |

### Reuse connections

Create the client once per process, not per request:

```ts
// src/lib/db.ts
import { Pool } from 'pg';
import { DATABASE_URL } from 'astro:env/server';

export const pool = new Pool({ connectionString: DATABASE_URL, max: 10 });
```

Module-level code runs once per server process on the Node adapter. In serverless functions each cold start creates a new pool, so keep `max` small or use an external pooler.

### Prerender safe vs unsafe

- Prerendered pages that query the DB need the database to be reachable **during the build** (CI needs credentials and network access).
- On-demand pages only need it at runtime.

### Never put the database client in client code

Files imported from a client `<script>` or a framework island ship to the browser. Keep database modules server-only; `astro:env/server` makes this explicit because importing a server variable from client code is a build error.

### Common mistakes

- One connection per request in serverless, exhausting the database.
- Running migrations inside request handlers.
- Building a static page from a database that the CI runner cannot reach.

---

## 8. Dynamic Routes and getStaticPaths

For prerendered dynamic routes you must tell Astro which pages to build.

```astro
---
// src/pages/products/[id].astro
export async function getStaticPaths() {
  const res = await fetch('https://api.example.com/products');
  const products: { id: number; name: string }[] = await res.json();

  return products.map((product) => ({
    params: { id: String(product.id) },
    props: { product },   // avoids a second fetch inside the page
  }));
}

const { product } = Astro.props;
---
<h1>{product.name}</h1>
```

### Key rules

| Rule | Detail |
|---|---|
| `params` values are strings | `String(id)` |
| `props` can be any serialisable data | Passed from the function to the page without refetching |
| `getStaticPaths` runs once at build time | It runs separately from the page, so it cannot see local variables of the frontmatter |
| It is ignored when the route is on demand | With `prerender = false` read `Astro.params` instead |
| Rest params | `[...slug].astro` with `params: { slug: undefined }` for the root |

### Pagination helper

```astro
---
export async function getStaticPaths({ paginate }) {
  const posts = await fetchAll('https://api.example.com/posts');
  return paginate(posts, { pageSize: 10 });
}
const { page } = Astro.props;
---
{page.data.map((post) => <h2>{post.title}</h2>)}
<a href={page.url.prev}>Previous</a> <a href={page.url.next}>Next</a>
```

### Sharing a fetch between getStaticPaths and the page

Each build step executes separately, so use `props`, or memoise the call in a module:

```ts
// src/lib/cache.ts
let cached: Promise<Product[]> | undefined;
export const products = () => (cached ??= fetch('https://api.example.com/products').then((r) => r.json()));
```

Module-level memoisation lasts for the build process, so two pages share one request.

### Hybrid-style routes

A single project can have static `/blog/[slug]` pages (with `getStaticPaths`) and dynamic `/dashboard` pages. Use `output: 'server'` and `export const prerender = true` on the blog route.

### Common mistakes

- Returning numbers for `params`.
- Calling `getStaticPaths` on an on-demand route and wondering why it is ignored.
- Fetching the same list in every page instead of passing `props`.

---

## 9. Caching Strategies

Caching can happen at five layers. Use the cheapest that fits.

| Layer | Tool | Use for |
|---|---|---|
| 1. Build output | `prerender = true` | Data that changes per deployment |
| 2. In-memory per process | Module-level `Map` or LRU | Expensive lookups on a long-running Node server |
| 3. Route caching (Astro 7) | `cache` config, `routeRules`, `Astro.cache.set()` | Caching rendered responses |
| 4. HTTP headers | `Cache-Control` set on responses | Browser and CDN caching |
| 5. External cache | Redis, KV | Shared across servers |

### HTTP headers on a page

Verified with the real server: setting a header from the frontmatter reached the browser.

```astro
---
Astro.response.headers.set('Cache-Control', 'public, max-age=0, s-maxage=60, stale-while-revalidate=300');
---
```

```text
HTTP/1.1 200 OK
cache-control: public, max-age=0, s-maxage=60, stale-while-revalidate=300
```

`s-maxage` is for shared caches (CDNs); `max-age=0` keeps browsers revalidating; `stale-while-revalidate` serves slightly old content while fetching a new copy.

### Route caching (Astro 7)

Route caching is a platform-neutral API introduced in 7.0.0. Configure a provider and optionally rules:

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

`routeRules` use the same `[param]` and `[...rest]` syntax as file routing. Per request you can refine the cache from a page, endpoint or middleware:

```astro
---
Astro.cache.set({ maxAge: 120, swr: 60, tags: ['products'] });
// Astro.cache.set(false) opts this response out
---
```

```ts
// Invalidate after a write (for example in an action or webhook endpoint)
await context.cache.invalidate({ tags: 'products' });
await context.cache.invalidate({ path: '/products/42' });
```

`CacheOptions` in this version are `maxAge`, `swr`, `tags`, `lastModified` and `etag`. `Astro.cache.enabled` is `false` when no provider is configured **and in dev**, so test caching with `astro build` plus the real server.

Real result from the scratch project with `memoryCache()` and a rule of `maxAge: 60` on `/cached-page`, requesting it twice:

```text
x-astro-cache: MISS
x-astro-cache: HIT
```

The memory provider is per process: with several instances or serverless functions each has its own cache, and cache is lost on restart. Adapters can offer their own providers; use the platform provider in production if you scale horizontally.

### Memoising upstream calls in memory

```ts
// src/lib/memo.ts
const store = new Map<string, { value: unknown; expires: number }>();

export async function memo<T>(key: string, ttlMs: number, load: () => Promise<T>): Promise<T> {
  const hit = store.get(key);
  if (hit && hit.expires > Date.now()) return hit.value as T;
  const value = await load();
  store.set(key, { value, expires: Date.now() + ttlMs });
  return value;
}
```

This is fine for a single Node server. It does not work across serverless invocations.

### Cache safety rules

1. Never cache responses that depend on cookies or `Authorization` in a **shared** cache without `Vary` or a private directive. Use `Cache-Control: private` for user pages.
2. Do not set `public` caching for pages that set cookies (a shared cache could store another user's `Set-Cookie`).
3. Tag content and invalidate by tag when the CMS publishes.

### Common mistakes

- Testing caches in `astro dev` and concluding they do not work (they are disabled in dev).
- Caching an authenticated page publicly.
- Forgetting that `memoryCache()` is not shared between instances.

---

## 10. API Endpoints

Any file in `src/pages/` that ends with `.ts` or `.js` becomes an endpoint. The file name decides the URL (`api/hello.ts` becomes `/api/hello`, `data.json.ts` becomes `/data.json`). Export a function per HTTP method (uppercase) that returns a `Response`.

```ts
// src/pages/api/hello.ts
import type { APIRoute } from 'astro';

export const GET: APIRoute = ({ url, locals }) =>
  Response.json({ hello: url.searchParams.get('name') ?? 'world', requestId: locals.requestId });

export const POST: APIRoute = async ({ request }) => {
  const body = await request.json().catch(() => null);
  if (!body?.name) return Response.json({ error: 'name required' }, { status: 400 });
  return Response.json({ created: body.name }, { status: 201 });
};

// ALL is a fallback for any method you did not export
export const ALL: APIRoute = ({ request }) =>
  new Response(`method ${request.method} not supported`, { status: 405 });
```

Real results against the built Node server:

| Request | Response |
|---|---|
| `GET /api/hello?name=Ann` | `200` JSON with `hello` set to the name and a `requestId` from middleware |
| `POST /api/hello` with `{"name":"x"}` | `201 Created`, `{"created":"x"}` |
| `POST /api/hello` with `{}` | `400`, `{"error":"name required"}` |
| `DELETE /api/hello` | `405`, `method DELETE not supported` |

### The context object

Endpoints receive the same `APIContext` as middleware:

| Property | Use |
|---|---|
| `request` | Standard `Request` (headers, `json()`, `formData()`, `text()`) |
| `url` | `URL` of the request |
| `params` | Dynamic route parameters |
| `cookies` | Read and write cookies |
| `locals` | Per-request data from middleware |
| `redirect(path, status)` | Returns a redirect `Response` |
| `clientAddress` | Client IP (adapter dependent) |
| `session` | Session API, when configured |
| `cache` | Route cache controls |
| `isPrerendered` | `true` while building a static endpoint |
| `routePattern` | The matched route pattern, like `/api/whoami` |

### Validating input with Zod

Verified end to end:

```ts
// src/pages/api/search.ts
import type { APIRoute } from 'astro';
import { z } from 'astro/zod';

const Query = z.object({
  q: z.string().min(1),
  limit: z.coerce.number().int().min(1).max(50).default(10),
});

export const GET: APIRoute = ({ url }) => {
  const parsed = Query.safeParse(Object.fromEntries(url.searchParams));
  if (!parsed.success) {
    return Response.json({ errors: parsed.error.flatten().fieldErrors }, { status: 400 });
  }
  return Response.json({ results: [], ...parsed.data }, { headers: { 'Cache-Control': 'public, s-maxage=30' } });
};

export const POST: APIRoute = async ({ request }) => {
  let body: unknown;
  try { body = await request.json(); } catch { return Response.json({ error: 'invalid json' }, { status: 400 }); }
  return Response.json({ received: body }, { status: 201, headers: { Location: '/api/items/1' } });
};
```

| Request | Real response |
|---|---|
| `GET /api/search?q=&limit=500` | `{"errors":{"q":["Too small: expected string to have >=1 characters"],"limit":["Too big: expected number to be <=50"]}}` |
| `GET /api/search?q=astro` | `{"results":[],"q":"astro","limit":10}` |
| `POST` with body `{bad` | `400 Bad Request`, `{"error":"invalid json"}` |
| `POST` with `{"a":1}` | `201 Created` with a `location: /api/items/1` header |

### Static endpoints and dynamic endpoints

- On a static site, endpoints run at **build time** and write a file (`data.json.ts` produced `/data.json`). Only `GET` is meaningful there.
- On an on-demand route they run per request and support every method.
- A dynamic static endpoint needs `getStaticPaths`, exactly like a page.

### Returning other content types

```ts
export const GET: APIRoute = () =>
  new Response('User-agent: *\nDisallow:\n', { headers: { 'Content-Type': 'text/plain' } });
```

```ts
// Redirect
export const GET: APIRoute = ({ redirect }) => redirect('/new-location', 301);
```

```ts
// Stream a file or a large response
export const GET: APIRoute = async () => {
  const upstream = await fetch('https://example.com/big.csv');
  return new Response(upstream.body, { headers: { 'Content-Type': 'text/csv' } });
};
```

### Endpoint or Action?

Use an endpoint when you need a stable public URL, a non-JSON format, a webhook receiver or a third-party client. Use Astro Actions (see the actions notes) for your own forms and UI with typed inputs and errors.

### CORS

Endpoints do not add CORS headers. To allow another origin, respond to `OPTIONS` and add headers:

```ts
const cors = {
  'Access-Control-Allow-Origin': 'https://app.example.com',
  'Access-Control-Allow-Methods': 'GET,POST,OPTIONS',
  'Access-Control-Allow-Headers': 'Content-Type, Authorization',
};
export const OPTIONS: APIRoute = () => new Response(null, { status: 204, headers: cors });
export const GET: APIRoute = () => Response.json({ ok: true }, { headers: cors });
```

Never use `*` together with credentialed requests.

### Common mistakes

- Exporting lowercase `get` (it must be `GET`).
- Returning a plain object instead of a `Response`.
- Forgetting that `request.json()` throws on invalid JSON.
- Using the file extension incorrectly: `data.json.ts` gives `/data.json`, while `data.ts` gives `/data`.

---

## 11. Environment Variables with import.meta.env

Astro uses Vite's mechanism. Put values in `.env` files at the project root:

| File | Loaded when |
|---|---|
| `.env` | Always |
| `.env.local` | Always, ignored by git (never commit) |
| `.env.development`, `.env.production` | In the matching mode |
| `.env.[mode].local` | Matching mode, local override |

```bash
# .env
DB_URL=postgres://user:pass@localhost/db
PUBLIC_SITE_NAME=Notes Site
```

```astro
---
const db = import.meta.env.DB_URL;                 // server only
const name = import.meta.env.PUBLIC_SITE_NAME;     // available everywhere
---
<script>
  console.log(import.meta.env.PUBLIC_SITE_NAME);   // works
  console.log(import.meta.env.DB_URL);             // undefined in client code
</script>
```

### The rules

1. Variables prefixed with `PUBLIC_` are exposed to client code and **inlined at build time**.
2. All other variables are available only in server code.
3. Built-in values: `import.meta.env.MODE`, `PROD`, `DEV`, `BASE_URL`, `SITE`, `ASSETS_PREFIX`.
4. In the Node adapter, `import.meta.env` for server code reads real environment variables at runtime for non-public values (the scratch page printed `typeof import.meta.env.SESSION_SECRET` as `string` when the server was started with the variable set).

### Typing import.meta.env

```ts
// src/env.d.ts
interface ImportMetaEnv {
  readonly DB_URL: string;
  readonly PUBLIC_SITE_NAME: string;
}
interface ImportMeta {
  readonly env: ImportMetaEnv;
}
```

### Limits of import.meta.env

- Everything is a string. `"false"` is truthy; parse explicitly.
- No validation. A missing variable is `undefined` until it breaks something later.
- Public variables are **baked into the build**. Changing them on the server later does nothing; rebuild instead.
- Secrets in non-`PUBLIC_` variables might still be inlined into server bundles by the bundler if used at build time. Treat build artefacts as sensitive.

That is why Astro 5 introduced `astro:env`, covered next.

### Common mistakes

- Using `PUBLIC_` for something secret. Anyone can read it in the browser bundle.
- Committing `.env` with real credentials.
- Expecting `.env` to be read by the production server. The built Node server does not load `.env` files; it reads real environment variables (see section 13).

---

## 12. Type-Safe Environment Variables with astro:env

`astro:env` (stable since 5.0.0) lets you declare each variable in config with a type, a **context** and an **access level**. Astro validates it, generates TypeScript types and enforces where it may be imported.

```js
// astro.config.mjs
import { defineConfig, envField } from 'astro/config';

export default defineConfig({
  env: {
    schema: {
      PUBLIC_SITE_NAME: envField.string({ context: 'client', access: 'public', default: 'Astro Notes' }),
      API_BASE:         envField.string({ context: 'server', access: 'public', default: 'http://localhost:4402' }),
      SESSION_SECRET:   envField.string({ context: 'server', access: 'secret', min: 8 }),
      MAX_ITEMS:        envField.number({ context: 'server', access: 'public', default: 5, int: true, min: 1, max: 20 }),
    },
    validateSecrets: true,
  },
});
```

### The three dimensions

| Dimension | Values | Meaning |
|---|---|---|
| `context` | `client` or `server` | Where the variable can be imported |
| `access` | `public` or `secret` | Whether it is baked in at build time (public) or read at runtime (secret) |
| Type | `string`, `number`, `boolean`, `enum` | With constraints such as `min`, `max`, `gt`, `lt`, `int` (numbers) and `min`, `max`, `length`, `url`, `includes`, `startsWith`, `endsWith` (strings) |

| Combination | Allowed? | Behaviour |
|---|---|---|
| `client` + `public` | Yes | In the browser bundle and the server. Use for site name, public API keys |
| `server` + `public` | Yes | Server only, inlined at build time. Use for non-secret config |
| `server` + `secret` | Yes | Server only, read at **runtime** from the environment. Use for tokens, passwords |
| `client` + `secret` | **No** | Rejected: a secret cannot be sent to the browser |

### Using the variables

```astro
---
import { SESSION_SECRET, API_BASE, MAX_ITEMS } from 'astro:env/server';
import { PUBLIC_SITE_NAME } from 'astro:env/client';
---
<p>site={PUBLIC_SITE_NAME} base={API_BASE} max={MAX_ITEMS} secretLength={SESSION_SECRET.length}</p>
```

Real output of that page: `site=Notes Site base=http://localhost:4402 max=5 secretLen=16`. `PUBLIC_SITE_NAME` came from `.env`, `API_BASE` and `MAX_ITEMS` used their defaults, and `MAX_ITEMS` was a real `number`.

Generated types (from `.astro/env.d.ts`):

```ts
declare module 'astro:env/client' {
  export const PUBLIC_SITE_NAME: string;
}
declare module 'astro:env/server' {
  export const API_BASE: string;
  export const SESSION_SECRET: string;
  export const MAX_ITEMS: number;
}
```

### Importing in client code

Client scripts and islands can import only `astro:env/client`. Importing `astro:env/server` from them is rejected at build time.

### getSecret for dynamic access

Secrets are read at runtime. For names not known statically use the helper:

```ts
import { getSecret } from 'astro:env/server';
const token = getSecret('PAYMENT_TOKEN'); // string | undefined
```

### Validation at build time and at runtime

| Variable kind | When validated |
|---|---|
| Public (client or server) | At dev server start and at build |
| Secret | At runtime on first use, **or** at build and dev too when `validateSecrets: true` |

Real failure outputs from the scratch project:

```text
# Build with SESSION_SECRET too short and MAX_ITEMS too big (validateSecrets: true)
[EnvInvalidVariables] The following environment variables defined in `env.schema` are invalid:

- The following constraints for SESSION_SECRET are not met: min
- The following constraints for MAX_ITEMS are not met: max
```

```text
# Starting the built server without SESSION_SECRET in the real environment, then requesting a page that imports it
[ERROR] EnvInvalidVariables: The following environment variables defined in `env.schema` are invalid:

- SESSION_SECRET is missing
```

The second case returned HTTP 500 for that request. Also, with `.env` removed and no real variable, the **build** itself failed (because of `validateSecrets: true`), which is what you want in CI.

### Enum, boolean, optional

```js
schema: {
  LOG_LEVEL: envField.enum({ context: 'server', access: 'public', values: ['debug', 'info', 'warn'], default: 'info' }),
  FEATURE_BETA: envField.boolean({ context: 'client', access: 'public', default: false }),
  SENTRY_DSN: envField.string({ context: 'server', access: 'secret', optional: true }),
  API_URL: envField.string({ context: 'client', access: 'public', url: true }),
}
```

Booleans accept `true`/`false` strings; numbers are parsed. `optional: true` yields `T | undefined`; a variable that is neither optional nor has a `default` is required.

### astro:env vs import.meta.env

| Aspect | `import.meta.env` | `astro:env` |
|---|---|---|
| Types | Only if you hand-write them | Generated from the schema |
| Validation | None | Zod-based, with constraints |
| Secrets | Mixed up with other variables | `access: 'secret'`, read at runtime |
| Client/server separation | Naming convention (`PUBLIC_`) | Enforced by imports |
| Works outside Astro (CLI scripts) | Partly | Only inside the Astro build |

You can keep using `import.meta.env` for built-ins such as `MODE` and `BASE_URL`.

### Common mistakes

- Reading a secret at module top level of a file imported during the build in a serverless environment where it is not set yet. Use it inside request handlers.
- Defining `client` + `secret` (not allowed).
- Forgetting that `public` server variables are fixed at build time.

---

## 13. Secrets Deployment and Runtime Behaviour

### Local development

Put values in `.env` (not committed) and add a safe `.env.example` that lists names without values:

```bash
# .env.example
SESSION_SECRET=
DATABASE_URL=
PUBLIC_SITE_NAME=
```

### Production

| Host | Where to set variables |
|---|---|
| Node server or Docker | Real environment variables (`SESSION_SECRET=... node dist/server/entry.mjs`), a secrets manager, or `--env-file` |
| Vercel, Netlify | Project settings, scoped by environment (production, preview) |
| Cloudflare Workers | `wrangler secret put` or the dashboard; bindings are read from the adapter runtime |

The built Node server **does not read `.env`**. In the scratch project the server was started as:

```bash
SESSION_SECRET=super-secret-123 PORT=4402 HOST=127.0.0.1 node dist/server/entry.mjs
```

and without the variable, pages importing it returned 500 with the `SESSION_SECRET is missing` error shown above. Node 20.6+ also supports `node --env-file=.env dist/server/entry.mjs` for convenience.

### Host and port for the Node adapter

The standalone server reads `HOST` and `PORT` from the environment (`PORT=4402 HOST=127.0.0.1` above). Behind a reverse proxy remember that URL generation uses the forwarded headers only if you configured `security.allowedDomains`.

### Public vs private data in the HTML

Everything in rendered HTML or a client bundle is public. Inspect your build output (`dist/client`) for accidental secrets before deploying: search for a token prefix such as `sk_live_`.

### Rotating secrets

Because secret variables are read at runtime, rotating one needs a restart or redeploy, not a rebuild. Public variables need a rebuild.

### Preview deployments

Use separate values (test API keys, sandbox payment keys) for preview deployments. Never share production secrets with branches that anyone can open.

### Common mistakes

- Expecting `.env.production` to be loaded by the production server at runtime.
- Printing `process.env` in logs.
- Sharing one database between preview and production.

---

## 14. Fetching on the Client

Not all data belongs in the frontmatter: user-triggered searches, polling, infinite scroll and live widgets fetch in the browser.

```astro
<input id="q" placeholder="Search" />
<ul id="results"></ul>

<script>
  const input = document.getElementById('q') as HTMLInputElement;
  const list = document.getElementById('results')!;
  let controller: AbortController | undefined;

  input.addEventListener('input', async () => {
    controller?.abort();                       // cancel the previous request
    controller = new AbortController();
    const q = input.value.trim();
    if (!q) { list.replaceChildren(); return; }
    try {
      const res = await fetch(`/api/search?q=${encodeURIComponent(q)}`, { signal: controller.signal });
      if (!res.ok) throw new Error(String(res.status));
      const { results } = await res.json();
      list.replaceChildren(...results.map((r: string) => Object.assign(document.createElement('li'), { textContent: r })));
    } catch (e) {
      if ((e as Error).name !== 'AbortError') list.textContent = 'Search failed';
    }
  });
</script>
```

Points to copy:

- Debounce typing events in real apps (about 200 ms).
- Use `AbortController` to avoid out-of-order results.
- Build DOM with `textContent` (not `innerHTML`) so API data cannot inject markup.
- Call your **own** endpoint (same origin) so no CORS or secrets are involved.

### Server islands for slow personalised blocks

```astro
---
import UserMenu from '../components/UserMenu.astro';
---
<UserMenu server:defer>
  <span slot="fallback">Loading...</span>
</UserMenu>
```

The page shell is served (and can be cached) immediately; the island is fetched separately and can use cookies. It requires an adapter and is the idiomatic Astro answer to "mostly static page with one dynamic corner".

### Framework data libraries

React Query, SWR or TanStack Query work inside framework islands for client data. Provide `initialData` from the server (pass props from the frontmatter) to avoid a loading flash.

### Common mistakes

- Fetching from the browser to a third-party API with a secret key.
- Building lists with `innerHTML` from API data.
- Not handling `AbortError`.

---

## 15. Real-World Patterns and Checklist

### Layered structure

```text
src/
  lib/
    http.ts        fetch wrapper with timeout and retry
    cms.ts         CMS queries, returns typed domain objects
    db.ts          database client (server only)
  pages/
    api/           endpoints for webhooks and public JSON
    products/[id].astro
  middleware.ts
astro.config.mjs   env schema, cache rules
```

### Webhook-driven revalidation

```ts
// src/pages/api/revalidate.ts
import type { APIRoute } from 'astro';
import { REVALIDATE_TOKEN } from 'astro:env/server';

export const prerender = false;

export const POST: APIRoute = async ({ request, cache }) => {
  if (request.headers.get('x-webhook-token') !== REVALIDATE_TOKEN) {
    return new Response('forbidden', { status: 403 });
  }
  const { slug } = await request.json();
  await cache.invalidate({ path: `/blog/${slug}` });
  return Response.json({ revalidated: true });
};
```

Compare tokens with a constant-time check in real systems (`crypto.timingSafeEqual`).

### Checklist

1. Each route has an explicit freshness decision (prerender or on demand).
2. Every external call has a timeout and an `ok` check.
3. Third-party JSON is validated before use.
4. Secrets are declared with `access: 'secret'`, and `validateSecrets: true` is on in CI.
5. Public keys use the `client` context only when truly needed in the browser.
6. Responses carry deliberate `Cache-Control` headers.
7. Webhook endpoints verify signatures or tokens.
8. A `.env.example` documents every variable.

### Common mistakes (summary)

| Mistake | Better |
|---|---|
| Fetching the same data in layout, page and components | Fetch once in `src/lib` and pass props, or memoise |
| Blocking the whole page on a slow widget | Server island or a client fetch |
| Treating `import.meta.env` values as typed | Use `astro:env` with a schema |
| Hitting your own API over HTTP during the build | Import the function directly |
| Using `fetch` without handling non-2xx | Check `res.ok` |

---

## Quick Cheat Sheet

| Task | Code |
|---|---|
| Fetch in a page | `const data = await (await fetch(url)).json()` in frontmatter |
| Parallel calls | `await Promise.all([a(), b()])` |
| Timeout | `fetch(url, { signal: AbortSignal.timeout(3000) })` |
| Not found | `return new Response(null, { status: 404 })` or `return Astro.rewrite('/404')` |
| Failure status | `Astro.response.status = 502` |
| Prerender one route | `export const prerender = true` |
| On-demand one route | `export const prerender = false` (needs an adapter) |
| Static paths | `export async function getStaticPaths() { return [{ params: { id: '1' }, props: {...} }] }` |
| Endpoint | `export const GET: APIRoute = (ctx) => Response.json(...)` |
| Fallback method | `export const ALL: APIRoute = ...` |
| Validate input | `Schema.safeParse(Object.fromEntries(url.searchParams))` with `import { z } from 'astro/zod'` |
| Cache header | `Astro.response.headers.set('Cache-Control', 'public, s-maxage=60')` |
| Route cache | `cache: { provider: memoryCache() }` plus `routeRules` or `Astro.cache.set({ maxAge })` |
| Invalidate | `await cache.invalidate({ tags: 'products' })` |
| Public env var | `PUBLIC_NAME` in `.env`, read with `import.meta.env.PUBLIC_NAME` |
| Typed env | `env.schema` with `envField.string/number/boolean/enum` |
| Server secret | `envField.string({ context: 'server', access: 'secret' })` then `import { X } from 'astro:env/server'` |
| Fail CI on missing secrets | `env: { validateSecrets: true }` |
| Dynamic secret name | `getSecret('NAME')` |
| Run built server with a secret | `SESSION_SECRET=... node dist/server/entry.mjs` |

| Context | Access | Imported from | Resolved |
|---|---|---|---|
| client | public | `astro:env/client` (and server) | Build time |
| server | public | `astro:env/server` | Build time |
| server | secret | `astro:env/server` | Runtime |
| client | secret | not allowed | n/a |

---

## Practice Questions

**1. When does code in an `.astro` frontmatter run for a prerendered page vs an on-demand page?**

<details>
<summary>Answer</summary>

For a prerendered page it runs once during `astro build`, and the resulting HTML is served as a static file, so the data is frozen until the next build (the scratch `data.json` endpoint returned the same `builtAt` timestamp on repeated requests). For an on-demand page it runs on every request. In both cases it runs on the server and never in the browser.
</details>

**2. Two independent `await fetch` calls take 300 ms each. How do you make the page render in about 300 ms?**

<details>
<summary>Answer</summary>

Start them together and await once: `const [a, b] = await Promise.all([fetchA(), fetchB()])`. Sequential awaits add the latencies. For slow, non-critical parts also consider moving them into a server island (`server:defer`) or a client-side fetch so the rest of the page streams first.
</details>

**3. How should you handle an upstream API that returns 404, returns 500 or is unreachable?**

<details>
<summary>Answer</summary>

Wrap `fetch` in `try/catch`, set a timeout with `AbortSignal.timeout(ms)`, check `res.ok` and return a structured error. In the scratch run a missing endpoint gave `HTTP 404` and a closed port gave `TypeError: fetch failed`. On on-demand pages set `Astro.response.status` (for example 502) or return `new Response(null, { status: 404 })`; on prerendered pages let the build fail rather than publishing an empty page. Retry only idempotent requests and only on 5xx or network errors.
</details>

**4. What is the difference between `export const prerender = true` and `false`, and how do the project `output` values relate to it?**

<details>
<summary>Answer</summary>

`prerender` chooses per route whether a page or endpoint is rendered at build time (`true`) or on each request (`false`). `output: 'static'` (default) prerenders everything unless a route sets `prerender = false`, which requires an adapter. `output: 'server'` renders everything on demand unless a route sets `prerender = true`. The old `output: 'hybrid'` value no longer exists in Astro 7; `'server'` plus per-route `prerender = true` replaces it.
</details>

**5. Write the shape of an API endpoint that supports GET and POST and rejects other methods.**

<details>
<summary>Answer</summary>

Create `src/pages/api/thing.ts` exporting uppercase functions typed as `APIRoute`: `export const GET: APIRoute = ({ url }) => Response.json(...)`, `export const POST: APIRoute = async ({ request }) => { ... return Response.json(data, { status: 201 }) }`, and `export const ALL: APIRoute = ({ request }) => new Response('Method not allowed', { status: 405 })`. Each handler must return a `Response`. In the scratch project a `DELETE` hit `ALL` and returned `405`. Invalid JSON should be caught (`request.json()` throws) and answered with `400`.
</details>

**6. Explain `context` and `access` in `envField` and which combinations are valid.**

<details>
<summary>Answer</summary>

`context` is where the variable may be used (`client` or `server`); `access` is `public` (value known at build time and inlined) or `secret` (read from the real environment at runtime, never sent to the client). Valid combinations: client+public, server+public, server+secret. client+secret is rejected because a secret cannot be shipped to the browser. Client code may import only `astro:env/client`; server code uses `astro:env/server`.
</details>

**7. Your deployed Node server returns 500 and logs "SESSION_SECRET is missing", although `.env` contains it. Why?**

<details>
<summary>Answer</summary>

The built server (`node dist/server/entry.mjs`) does not load `.env` files. `.env` is read by the Astro/Vite tooling at dev and build time. Secret variables declared with `access: 'secret'` are read from the process environment at runtime, so you must provide them in the real environment (`SESSION_SECRET=... node ...`, container env, host dashboard, or `node --env-file=.env`). Turning on `env.validateSecrets: true` makes the build and dev server fail early when a secret is invalid or missing.
</details>

**8. How does Astro 7 route caching work, and why does it not appear to work in `astro dev`?**

<details>
<summary>Answer</summary>

Configure a provider (`cache: { provider: memoryCache() }` or an adapter provider) and optionally `routeRules` such as `'/blog/[...path]': { maxAge: 300, swr: 60 }`, then refine per request with `Astro.cache.set({ maxAge, swr, tags })` (or `set(false)`) and purge with `cache.invalidate({ tags })` or `{ path }`. Responses are marked with headers such as `x-astro-cache: MISS` then `HIT` (seen in the scratch run). In dev `Astro.cache.enabled` is false and nothing is cached, so test against `astro build` and the real server. `memoryCache()` is per process, so it does not share between instances.
</details>

**9. A prerendered `[id].astro` page needs the product list in both `getStaticPaths` and the page. How do you avoid fetching twice?**

<details>
<summary>Answer</summary>

Return the data as `props` from `getStaticPaths` (`props: { product }`) and read `Astro.props` in the page; `getStaticPaths` runs separately from the frontmatter, so local variables are not shared. Alternatively memoise the fetch in a module (`let cached; export const products = () => (cached ??= fetch(...).then(r => r.json()))`), which lasts for the whole build process. Remember `params` values must be strings.
</details>

**10. Which of these is safe: (a) `PUBLIC_API_KEY` for a payment secret key, (b) fetching a third-party API with a secret from a client `<script>`, (c) importing `astro:env/server` into a React island? Explain what to do instead.**

<details>
<summary>Answer</summary>

None is safe. (a) `PUBLIC_` variables are inlined into the browser bundle, so anyone can read them; use `envField.string({ context: 'server', access: 'secret' })`. (b) Anything a client script sends exposes the key; call your own endpoint or action, which uses the secret on the server. (c) Server variables cannot be imported into client code and Astro rejects it at build time; pass the needed non-secret data as props from the server, or use `astro:env/client` for genuinely public values.
</details>
