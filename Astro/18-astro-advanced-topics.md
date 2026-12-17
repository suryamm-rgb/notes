# Astro Advanced Topics

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [How Astro Renders a Page](#1-how-astro-renders-a-page)
2. [The Build Pipeline Step by Step](#2-the-build-pipeline-step-by-step)
3. [Container API Deep Dive](#3-container-api-deep-dive)
4. [Custom Content Loaders](#4-custom-content-loaders)
5. [Live Content Collections](#5-live-content-collections)
6. [Middleware Patterns and Rewrites](#6-middleware-patterns-and-rewrites)
7. [Route Caching, Sessions and the Composable Fetch Pipeline](#7-route-caching-sessions-and-the-composable-fetch-pipeline)
8. [Headless CMS Integration Patterns](#8-headless-cms-integration-patterns)
9. [Database Access with Drizzle and PostgreSQL](#9-database-access-with-drizzle-and-postgresql)
10. [Prisma and Astro DB](#10-prisma-and-astro-db)
11. [Monorepos](#11-monorepos)
12. [Migrating from Gatsby and Next.js](#12-migrating-from-gatsby-and-nextjs)
13. [Upgrading Older Astro Versions](#13-upgrading-older-astro-versions)
14. [Debugging Techniques](#14-debugging-techniques)
15. [Common Pitfalls](#15-common-pitfalls)
16. [Quick Cheat Sheet](#quick-cheat-sheet)
17. [Practice Questions](#practice-questions)

---

## 1. How Astro Renders a Page

Knowing what happens to a request (or a build step) helps you debug and design.

### From `.astro` to HTML

1. The **compiler** (in Astro 7 a native Rust compiler, `@astrojs/compiler-rs`, present in the installed `node_modules/@astrojs`) turns each `.astro` file into a JavaScript module. The frontmatter becomes the body of an async function; the template becomes calls to a render helper that yields chunks of HTML.
2. At request/build time Astro looks up the matching **route**, runs the **middleware chain**, then renders the page component.
3. Components render as **async iterables** and the HTML is **streamed**: bytes go out as soon as a component finishes, so an `await` in a child component does not block siblings that were already emitted.
4. Framework components (React and so on) are rendered by their **renderer** (`@astrojs/react/server.js`) into an HTML string; for `client:*` components Astro wraps the output in an `<astro-island>` custom element carrying `component-url`, `renderer-url`, serialized `props` and the directive (verified output in note 14).
5. Scoped CSS and scripts are collected per page and injected into `<head>` (inlined or linked depending on `build.inlineStylesheets`).
6. For prerendered routes the final HTML is written to disk; for on-demand routes it is sent as the response.

### Props, slots and `Astro` object

`Astro.props`, `Astro.slots`, `Astro.params`, `Astro.url`, `Astro.cookies`, `Astro.locals`, `Astro.request`, `Astro.redirect()`, `Astro.rewrite()`, `Astro.response`, `Astro.cache` (7.0+), `Astro.session` are populated per render from a **render context**. The same shape (`APIContext`) is what endpoints and middleware receive; that is why the Container API can fake it for tests.

### Static versus on-demand

| | Prerendered | On demand |
|---|---|---|
| When | `astro build` | Every request |
| Needs a server | No | Yes (adapter) |
| `Astro.request.headers`, `cookies` | Not usable (empty at build time) | Available |
| `getStaticPaths` | Required for dynamic routes | Not used (read `Astro.params`) |
| Failure mode | Build fails | Runtime 500 |

A real example from the capstone log: `[build] output: "static"` and `[build] mode: "server"` appear together because pages are prerendered by default but the adapter produces a server for the opt-out pages.

### Islands and hydration

An island is HTML (rendered on the server) plus an instruction for the browser. The runtime is the tiny `astro-island` web component script (inlined once per page, its source visible in the Container API output earlier). It imports the component and renderer modules according to the directive and calls the framework's `hydrate`. Everything outside an island never gets a framework runtime.

---

## 2. The Build Pipeline Step by Step

`astro build` printed (condensed, real output from the capstone):

```text
[@astrojs/node] Enabling sessions with filesystem storage
[content] Syncing content
[content] Synced content
[types] Generated 508ms
[build] output: "static"
[build] mode: "server"
[build] directory: .../dist/
[build] adapter: @astrojs/node
[build] Collecting build info...
[build] ✓ Completed in 551ms.
[build] Building server entrypoints...
[vite] ✓ built in 630ms
[vite] ✓ built in 172ms
[vite] ✓ built in 82ms
 prerendering static routes
  ├─ /404.html (+28ms)
  ├─ /blog/index.html (+23ms)
  ├─ /blog/hello-astro/index.html (+3ms)
  ...
[build] Rearranging server assets...
[@astrojs/sitemap] `sitemap-index.xml` created at `dist/client`
[build] Server built in 1.91s
[build] Complete!
```

| Phase | What happens | Where you can hook in |
|---|---|---|
| Content sync | Content loaders run and fill the data store; `.astro/` types regenerate | `astro:collections:resolved`, loaders |
| Collecting build info | Routes are discovered from `src/pages` (and `injectRoute`), `getStaticPaths` is evaluated for static routes, rendering modes resolved | `astro:route:setup`, `astro:routes:resolved` |
| Server build | Vite (Vite 8 on Rolldown) bundles the server entry and prerender entry; `astro:build:ssr` receives the manifest | `astro:build:setup`, `astro:build:ssr` |
| Client build | Hydrated component scripts and `<script>` tags are bundled with hashed names | `astro:build:setup` (Vite config) |
| Prerender | The bundled app renders each static route to HTML and writes it | `astro:build:generated` |
| Post-processing | Assets moved into `dist/client`, integrations run (sitemap) | `astro:build:done` |

### Observations

- **Everything shares Vite.** That is why Vite plugins, `import.meta.glob`, aliases and CSS preprocessors work in all contexts.
- The server bundle is a self-contained set of chunks in `dist/server/chunks/`. Names such as `BaseLayout_BRSgimqb.mjs`, `login_CNKH-luk.mjs` show that pages and layouts become chunks.
- Dependencies like `sharp` stay external; the `dist` folder is not fully standalone, which is why the runtime needs `node_modules` (note 17).
- The tooling versions of this install: `vite@8.4.4`, `rolldown@1.5.1`, `@astrojs/vite-plugin-astro@0.1.6`.

### Composable request pipeline (`astro/fetch`, `astro/hono`)

`astro@7.5.2` exports two more entry points: `astro/fetch` and `astro/hono`. Their type declarations show that Astro's request handling is now a set of composable steps you can assemble into your own server entry: `astro(state)`, `trailingSlash(state)`, `middleware(state, next)`, `pages(state)`, `redirects(state)`, `sessions(state)`, plus (for Hono) wrappers such as `astro()`, `actions()`, `cache()`, `i18n()`, `notFound()`, and `getFetchState(context)`. A `FetchState` is constructible from a bare `Request`.

This is a low-level extension point aimed at people who need to run Astro inside Hono or another fetch-based framework. I only read the type declarations; the wiring (how to tell the build to use your entry) was **not run** here, so consult the current Astro docs before using it. For almost every site, the Node adapter's `standalone` or `middleware` mode is the right choice.

---

## 3. Container API Deep Dive

Section 5 of note 15 covers testing. The Container API is also a **production tool** whenever you need Astro's renderer outside a request: generating HTML emails, PDF source, RSS item content, static fragments for a CMS, snapshots.

```ts
import { experimental_AstroContainer as AstroContainer } from "astro/container";
import Footer from "../components/Footer.astro";

const container = await AstroContainer.create();
const html = await container.renderToString(Footer);
```

(The name is still `experimental_AstroContainer` in 7.5.2.)

### API surface verified in the installed package

`AstroContainer.create(options)`, `renderToString(component, options)`, `renderToResponse(component, options)`, `addServerRenderer`, `addClientRenderer`, `insertPageRoute`. `ContainerRenderOptions` has `slots`, `request`, `params`, `locals`, `routeType`, `props`, `partial`.

### Rendering an endpoint

```ts
import * as statsEndpoint from "../src/pages/api/stats";
const res = await container.renderToResponse(statsEndpoint as any, {
  routeType: "endpoint",
  request: new Request("http://localhost/api/stats"),
});
// real output: 200 {"likes":0,"messages":0}
```

### Rendering a layout with a full document

```ts
const html = await container.renderToString(BaseLayout, {
  props: { title: "Home" },
  slots: { default: "<h1>Hi</h1>" },
  request: new Request("https://example.com/"),
  partial: false,
});
// real output begins: <!DOCTYPE html><html lang="en"><head><meta charset="utf-8">...
```

### With framework renderers

```ts
import { getContainerRenderer } from "@astrojs/react/container-renderer";
import { loadRenderers } from "astro:container";

const renderers = await loadRenderers([getContainerRenderer()]);
const container = await AstroContainer.create({ renderers });
```

`astro:container` only exists inside a Vite/Astro pipeline (Vitest through `getViteConfig`, or an Astro page/endpoint). In a plain Node script you must register renderers manually:

```ts
import reactRenderer from "@astrojs/react/server.js";
container.addServerRenderer({ name: "@astrojs/react", renderer: reactRenderer });
container.addClientRenderer({ name: "@astrojs/react", entrypoint: "@astrojs/react/client.js" });
```

(The manual path matches the documented API shape; it was not run here.)

### Using it inside an endpoint

```ts
// src/pages/email/[id].html.ts  (on demand)
import type { APIRoute } from "astro";
import { experimental_AstroContainer as AstroContainer } from "astro/container";
import Receipt from "../../emails/Receipt.astro";

export const prerender = false;
export const GET: APIRoute = async ({ params }) => {
  const container = await AstroContainer.create();
  const html = await container.renderToString(Receipt, { props: { id: params.id } });
  return new Response(html, { headers: { "Content-Type": "text/html; charset=utf-8" } });
};
```

Tips for HTML emails: inline critical CSS (email clients ignore `<style>` in many cases), use tables for layout, and render with `partial: false` only when you really need `<html>`.

### Limits to remember (observed)

- Content collections are empty in the container: `The collection "blog" does not exist or is empty`.
- `Astro.site` is `undefined` unless you pass `astroConfig.site`.
- React adds `<!-- -->` separators in text; strip them in assertions.
- Middleware is not run for you; call your middleware yourself or test separately.
- Creating a container is async and not free; create one per test file, not per assertion.

---

## 4. Custom Content Loaders

Since Astro 5 a **content collection** is just a name, a schema and a **loader**. Built-in loaders: `glob` and `file` (both from `astro/loaders`). A loader is any object `{ name, load, schema? }`.

### Verified inline loader

```ts
// src/content.config.ts
import { defineCollection } from "astro:content";
import { z } from "astro/zod";
import type { Loader } from "astro/loaders";

const quotes = defineCollection({
  loader: {
    name: "inline-quotes",
    load: async ({ store, logger, generateDigest }) => {
      logger.info("loading quotes");
      store.clear();
      for (const [i, text] of ["Ship it.", "Measure first."].entries()) {
        const data = { text, n: i + 1 };
        store.set({ id: String(i + 1), data, digest: generateDigest(data) });
      }
    },
    schema: z.object({ text: z.string(), n: z.number() }),
  } satisfies Loader,
});

export const collections = { quotes };
```

The build printed `[inline-quotes] loading quotes` and `getCollection("quotes")` returned the two entries (rendered as `Ship it. / Measure first.`).

### The `LoaderContext` (from the installed types)

| Member | Use |
|---|---|
| `collection` | Name of the collection |
| `store` | `DataStore`: `set`, `get`, `delete`, `clear`, `entries`, `keys`, `values`, `has` |
| `meta` | A small key-value store that persists between syncs (for example `lastSync`) |
| `logger` | Integration-style logger (`logger.info(...)`) |
| `config` | The resolved Astro config |
| `parseData({ id, data })` | Validate and transform `data` with the collection schema |
| `renderMarkdown(content)` | Render a Markdown string to HTML and headings; assign to `rendered` |
| `generateDigest(data)` | Stable hash; Astro uses it to skip unchanged entries |
| `watcher` | Vite file watcher (dev) to reload when files change |
| `refreshContextData` | Data passed to `astro:server:setup` refresh calls (for CMS webhooks in dev) |

### A realistic remote loader with validation and incremental sync

```ts
// src/loaders/cms-loader.ts
import type { Loader } from "astro/loaders";

interface Options { endpoint: string; token?: string }

export function cmsLoader({ endpoint, token }: Options): Loader {
  return {
    name: "cms-loader",
    load: async ({ store, meta, parseData, renderMarkdown, generateDigest, logger }) => {
      const since = meta.get("lastSync");
      const url = new URL(endpoint);
      if (since) url.searchParams.set("updated_after", since);

      const res = await fetch(url, { headers: token ? { Authorization: `Bearer ${token}` } : {} });
      if (!res.ok) {
        logger.error(`CMS responded ${res.status}`);
        return; // keep the previously stored entries
      }
      const items: Array<{ id: string; title: string; body: string; updatedAt: string; deleted?: boolean }> = await res.json();

      for (const item of items) {
        if (item.deleted) { store.delete(item.id); continue; }
        const data = await parseData({ id: item.id, data: { title: item.title, updatedAt: item.updatedAt } });
        store.set({
          id: item.id,
          data,
          body: item.body,
          rendered: await renderMarkdown(item.body),
          digest: generateDigest(item),
        });
      }
      meta.set("lastSync", new Date().toISOString());
      logger.info(`synced ${items.length} items`);
    },
  };
}
```

```ts
const articles = defineCollection({
  loader: cmsLoader({ endpoint: "https://cms.example.com/api/articles", token: import.meta.env.CMS_TOKEN }),
  schema: z.object({ title: z.string(), updatedAt: z.coerce.date() }),
});
```

(This loader follows the verified `LoaderContext` shape; it was not run against a real CMS.)

Design rules:

1. **Idempotent**: running twice must give the same store. Use `store.clear()` for full refreshes or deletes for incremental syncs.
2. **Fail soft**: on network errors keep old data (return) instead of throwing, unless you want builds to fail.
3. **Use `digest`** so unchanged entries do not rebuild pages.
4. **Never import secrets into client code**; loaders run at build time on the server only.
5. Provide `schema` (or `createSchema` for generated schemas and types) so `getCollection` is typed.
6. For dev refresh, expose a route or integration hook that calls the collection refresh when your CMS fires a webhook (via `refreshContextData`).

### The built-in loaders' options

```ts
glob({ pattern: "**/*.md", base: "./src/content/blog" })               // files -> entries, id = path without extension
glob({ pattern: "**/*.md", base: "./src/content/blog", generateId: ({ entry }) => entry.replace(/\.md$/, "") })
file("src/content/projects/projects.json")                              // one file, array or object -> entries
```

The capstone uses both; the `file` loader requires each item to have an `id` (see `projects.json`).

### Packaging loaders

Publish as an npm package exporting a function that returns a `Loader`. Declare `astro` as a peer dependency, type the `LoaderContext` import from `astro/loaders`, and test with a fake context (`store` implemented with a `Map`).

---

## 5. Live Content Collections

Normal collections are loaded at **build time** into a data store. **Live collections** fetch data at **request time** with the same typed API surface, intended for data that changes constantly (stock, inventory, prices, social feeds). They need an adapter and on-demand rendering.

### Verified example

```ts
// src/live.config.ts
import { defineLiveCollection } from "astro:content";
import type { LiveLoader } from "astro/loaders";

const clock: LiveLoader<{ now: string }> = {
  name: "clock",
  loadCollection: async () => ({ entries: [{ id: "now", data: { now: new Date().toISOString() } }] }),
  loadEntry: async ({ filter }) => ({ id: filter.id, data: { now: new Date().toISOString() } }),
};

export const collections = { clock: defineLiveCollection({ loader: clock }) };
```

```astro
---
import { getLiveCollection, getLiveEntry } from "astro:content";
export const prerender = false;

const { entries, error } = await getLiveCollection("clock");
const { entry } = await getLiveEntry("clock", { id: "now" });
---
```

The scratch project built and ran with this config; the page rendered the live timestamp together with a build-time collection in the same request.

### The `LiveLoader` interface

| Member | Purpose |
|---|---|
| `name` | Identifier |
| `loadCollection({ filter })` | Return `{ entries }` or `{ error }` |
| `loadEntry({ filter })` | Return one entry, `undefined` (not found) or `{ error }` |
| Optional schema/descriptors | Typing of data |

Errors are **returned** (`{ error }`), not thrown, so one failing data source does not crash the page: check `error` and render a fallback.

### Combining with route caching

Live data plus Astro 7's route caching gives "fresh within N seconds" behavior:

```astro
---
const { entries } = await getLiveCollection("products");
Astro.cache.set({ maxAge: 60, swr: 300, tags: ["products"] });
---
```

Types for `Astro.cache.set` accept a `LiveDataEntry` too, so cache hints that come back with the data (tags, `maxAge`) are applied automatically. In the verified lab, the first request returned `x-astro-cache: MISS` and the second `HIT` with the identical timestamp.

### When to use which

| Data | Choice |
|---|---|
| Changes on deploy (blog, docs) | Build-time collection |
| Changes hourly, many pages | Build-time collection + rebuild webhook |
| Changes per minute/per request, small set | Live collection (+ route caching) |
| Per-user | Neither: query inside the page/endpoint with the user's session |

---

## 6. Middleware Patterns and Rewrites

### Reminder of the basics

`src/middleware.ts` exports `onRequest`; `sequence(a, b, c)` composes. Each function receives `(context, next)`, may mutate `context.locals`, may return a `Response` instead of calling `next()`, and may modify the response after `next()`.

### Pattern: timing header and auth (verified)

The capstone's middleware (`logger` then `auth`) produced:

```text
HTTP/1.1 302 Found
location: /admin/login/
server-timing: app;dur=0.1
```

### Rewrites versus redirects

| | Redirect | Rewrite |
|---|---|---|
| URL in browser | Changes | Stays |
| Status | 301/302/307/308 | Status of the target route |
| Extra round trip | Yes | No |
| Use for | Moved content, canonicalization, login redirects | A/B tests, maintenance pages, serving different content at one URL, custom 404 rendering |

`context.rewrite(target)` accepts a path string, a `URL` or a `Request`, and the target route is rendered **through the whole middleware chain again**.

### Verified: A/B test with a cookie

```ts
const abTest = defineMiddleware((context, next) => {
  if (context.url.pathname === "/") {
    const variant = context.cookies.get("ab")?.value ?? (Math.random() < 0.5 ? "a" : "b");
    context.cookies.set("ab", variant, { path: "/" });
    if (variant === "b") return context.rewrite("/home-b/");
  }
  return next();
});
```

Real results from a server on port 4403:

```text
curl -b "ab=b" /   -> <h1 id="page">home-b (url: /home-b/)</h1>
curl -b "ab=a" /   -> <h1 id="page">index (url: /)</h1>
curl -i /          -> set-cookie: ab=a; Path=/
```

Notice that inside the rewritten page `Astro.url.pathname` is `/home-b/`, the rewrite target, not the original URL. Use `Astro.originPathname` (declared in the installed `APIContext` types) to read the original path, or store it in `locals`.

### Verified pitfall: rewrite loops (HTTP 508)

A maintenance-mode middleware rewrote every request to `/maintenance/`:

```ts
if (process.env.MAINTENANCE === "1" && !context.url.pathname.startsWith("/api/")) {
  return context.rewrite("/maintenance/");
}
```

Because the rewritten request runs the middleware again, `/maintenance/` itself matched the condition and rewrote again, and Astro answered:

```text
HTTP/1.1 508 Astro detected a loop where you tried to call the rewriting logic more than four times.
```

The fix is to exempt the target:

```ts
const { pathname } = context.url;
if (process.env.MAINTENANCE === "1" && !pathname.startsWith("/api/") && pathname !== "/maintenance/") {
  return context.rewrite("/maintenance/");
}
```

After the fix: `HTTP/1.1 200 OK` with the maintenance page. For a real maintenance page set `Astro.response.status = 503` and a `Retry-After` header in the target page so search engines do not index it.

### Other patterns

| Pattern | Sketch |
|---|---|
| Per-request ID | `context.locals.requestId = crypto.randomUUID()`; add to logs and an `X-Request-Id` response header |
| Security headers | After `next()`: `response.headers.set("X-Content-Type-Options", "nosniff")` |
| Feature flags | Read a cookie/header, put flags into `locals`, branch in pages |
| Locale detection | Redirect `/` based on `Accept-Language` (note 13) |
| Cache control | Set `Cache-Control` for whole sections in one place |
| Auth | Verify session cookie, `locals.user`, redirect or 401 for API paths |
| Error boundary | `try { return await next() } catch { return new Response("...", { status: 500 }) }` |

### Gotchas

- Middleware runs for **on-demand** routes at request time and for prerendered routes only at build time (cookies/headers do not exist then). Never rely on request data for prerendered pages.
- Order matters: put logging first, auth before anything that needs `locals.user`.
- Return the `Response` from `next()` (or a new one). Forgetting `return` yields an empty response.
- Rewriting to a prerendered page works; rewriting to a non-existent path renders your 404.
- `context.locals` values must be serializable only if you pass them to client islands; otherwise any object is fine.

---

## 7. Route Caching, Sessions and the Composable Fetch Pipeline

### Route caching (7.0+)

Covered in note 14 with a verified `MISS` then `HIT`. In an advanced setting:

- Provide the same `tags` on pages and live data, then purge when your CMS fires a webhook: `await Astro.cache.invalidate({ tags: ["products"] })` from an endpoint.
- `Astro.cache.set(false)` opts out for personalized responses.
- `routeRules` accepts `[param]` and `[...rest]` patterns and per-route `maxAge`, `swr`, `tags`.
- Adapters can supply CDN-backed providers; the memory provider is per process.

### Sessions

`Astro.session` (and `context.session` in endpoints/actions) stores server-side data keyed by a cookie. The Node adapter enables a filesystem store by default (real log line). Type the data:

```ts
// src/env.d.ts
declare namespace App {
  interface SessionData {
    userId: string;
    cart: string[];
  }
}
```

```ts
const userId = await Astro.session?.get("userId");
Astro.session?.set("cart", ["sku-1"]);
```

For multiple instances use a shared driver from `sessionDrivers` (`astro/config`), for example `sessionDrivers.redis({ url })`. Sessions were not exercised beyond the adapter's log line.

### Server islands

`server:defer` renders a component on demand while the page itself can be cached. Encryption of island props uses `ASTRO_KEY` (generate with `astro create-key`; real output in note 17). Island requests go to the configured `serverIslands.routePrefix` (default `/_server-islands/`).

---

## 8. Headless CMS Integration Patterns

Whatever the CMS, the architecture is the same:

```text
 CMS (content editors)  ->  API  ->  Astro loader / endpoint  ->  pages
        |                                   ^
        └── webhook -> rebuild or cache invalidation
```

### Decision matrix

| Need | Approach |
|---|---|
| Content changes a few times a day, SEO matters | Build-time loader + webhook triggers a rebuild |
| Content changes constantly | Live collection or on-demand page with route caching |
| Editors need preview of drafts | A preview route (SSR) that uses the draft API with a secret token |
| Images from the CMS | Allow the CDN in `image.domains`/`remotePatterns` and use `<Image>` |
| Rich text | Convert to HTML on the server (Portable Text, Contentful rich text, Markdown) |

All examples below are **illustrative patterns that were not run** against real services (no accounts or tokens). They use plain `fetch` so no SDK version assumptions are needed.

### Contentful

```ts
// src/lib/contentful.ts
const base = `https://cdn.contentful.com/spaces/${import.meta.env.CONTENTFUL_SPACE}/environments/master`;

export async function getEntries(contentType: string) {
  const url = `${base}/entries?content_type=${contentType}&include=2`;
  const res = await fetch(url, { headers: { Authorization: `Bearer ${import.meta.env.CONTENTFUL_TOKEN}` } });
  if (!res.ok) throw new Error(`Contentful ${res.status}`);
  return res.json() as Promise<{ items: any[]; includes?: { Asset?: any[] } }>;
}
```

Use `cdn.contentful.com` for published content and `preview.contentful.com` with a separate token for drafts. Resolve linked assets from `includes.Asset`. Render rich text with `@contentful/rich-text-html-renderer`.

### Sanity

```ts
const query = encodeURIComponent(`*[_type == "post"]|order(publishedAt desc){title, "slug": slug.current, body}`);
const res = await fetch(`https://${PROJECT_ID}.apicdn.sanity.io/v2025-01-01/data/query/production?query=${query}`);
const { result } = await res.json();
```

GROQ lets you shape exactly the fields you need. Convert Portable Text with `@portabletext/to-html` or the community `astro-portabletext` component. Use `useCdn: false` and a token for previews.

### Strapi

```ts
const res = await fetch(`${STRAPI_URL}/api/articles?populate=*&sort=publishedAt:desc&pagination[pageSize]=100`, {
  headers: { Authorization: `Bearer ${STRAPI_TOKEN}` },
});
const { data, meta } = await res.json();
```

Remember to `populate` relations and media. Strapi paginates (default 25); loop over pages or raise `pageSize`. Image URLs may be relative (`/uploads/...`): prefix with the Strapi host and allow it in `image.domains`.

### WordPress (REST API)

```ts
const res = await fetch(`${WP_URL}/wp-json/wp/v2/posts?per_page=100&_embed`);
const posts = await res.json();           // title.rendered, content.rendered, _embedded["wp:featuredmedia"]
const total = Number(res.headers.get("X-WP-TotalPages"));
```

`content.rendered` is HTML: output with `set:html`, **only** because you trust your own CMS (otherwise sanitize). WPGraphQL is an alternative with typed queries.

### A common wrapper loader

Wrap each CMS in a loader (section 4) so pages use `getCollection("articles")` and do not know the CMS exists; swapping CMSs then only changes the loader. Validate with Zod to catch editor mistakes at build time.

### Webhooks and preview

```ts
// src/pages/api/revalidate.ts   (on demand)
export const POST: APIRoute = async ({ request, cache }) => {
  if (request.headers.get("x-webhook-secret") !== import.meta.env.WEBHOOK_SECRET) {
    return new Response("forbidden", { status: 403 });
  }
  const { tag } = await request.json();
  await cache.invalidate({ tags: [tag] }); // route caching (Astro 7), needs a provider
  return Response.json({ ok: true });
};
```

(Endpoints receive the same `cache` object as `context.cache`; the installed types describe `cache.invalidate()` as purging entries by tag or path. The sketch was not run.) For static sites the webhook should instead call your host's **build hook URL** (Netlify, Vercel, Cloudflare) or trigger a GitHub Actions `repository_dispatch`.

Security reminders: tokens in `import.meta.env`/`astro:env/server` secrets only; never expose preview tokens to the client; verify webhook signatures.

---

## 9. Database Access with Drizzle and PostgreSQL

On-demand routes and endpoints run on a server, so they can talk to a database. This section is **fully verified**: Drizzle ORM with the `postgres` driver against a real PostgreSQL 18.4 server (started in a scratch directory with a Unix socket only), reached from Astro 7.5.2 endpoints running on the Node adapter.

### Setup

```bash
npm i drizzle-orm postgres @astrojs/node
npm i -D drizzle-kit
```

```js
// astro.config.mjs
import { defineConfig } from "astro/config";
import node from "@astrojs/node";
export default defineConfig({ output: "server", adapter: node({ mode: "standalone" }) });
```

```ts
// src/db/schema.ts
import { pgTable, serial, text, timestamp, integer } from "drizzle-orm/pg-core";

export const posts = pgTable("posts", {
  id: serial("id").primaryKey(),
  title: text("title").notNull(),
  likes: integer("likes").notNull().default(0),
  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
});
```

```ts
// src/db/index.ts
import { drizzle } from "drizzle-orm/postgres-js";
import postgres from "postgres";
import * as schema from "./schema";

// One client per process (module singleton), reused across requests.
const url = process.env.DATABASE_URL ?? import.meta.env.DATABASE_URL;
const client = postgres(url, { max: 5 });
export const db = drizzle(client, { schema });
```

```ts
// drizzle.config.ts
import { defineConfig } from "drizzle-kit";
export default defineConfig({
  dialect: "postgresql",
  schema: "./src/db/schema.ts",
  out: "./drizzle",
  dbCredentials: { url: process.env.DATABASE_URL! },
});
```

`drizzle-kit push` created the table (real `\d posts`):

```text
 Column   |           Type           | Nullable |              Default
 id         | integer                  | not null | nextval('posts_id_seq'::regclass)
 title      | text                     | not null |
 likes      | integer                  | not null | 0
 created_at | timestamp with time zone | not null | now()
Indexes: "posts_pkey" PRIMARY KEY, btree (id)
```

For production prefer `drizzle-kit generate` (SQL migration files in version control) and `drizzle-kit migrate` in your deploy pipeline over `push`.

### Endpoint

```ts
// src/pages/api/posts.ts
import type { APIRoute } from "astro";
import { desc, eq, sql } from "drizzle-orm";
import { db } from "../../db";
import { posts } from "../../db/schema";

export const prerender = false;

export const GET: APIRoute = async () => {
  const rows = await db.select().from(posts).orderBy(desc(posts.id)).limit(20);
  return Response.json(rows);
};

export const POST: APIRoute = async ({ request }) => {
  const body = await request.json().catch(() => null);
  if (!body?.title || typeof body.title !== "string") {
    return Response.json({ error: "title is required" }, { status: 400 });
  }
  const [row] = await db.insert(posts).values({ title: body.title }).returning();
  return Response.json(row, { status: 201 });
};

export const PATCH: APIRoute = async ({ url }) => {
  const id = Number(url.searchParams.get("id"));
  const [row] = await db.update(posts).set({ likes: sql`${posts.likes} + 1` }).where(eq(posts.id, id)).returning();
  return row ? Response.json(row) : Response.json({ error: "not found" }, { status: 404 });
};
```

Real session against the built server (`node dist/server/entry.mjs` on port 4403):

```text
POST {"title":"First post"} -> {"id":1,"title":"First post","likes":0,"createdAt":"2026-12-17T12:23:19.718Z"} [201]
POST {"title":"Second"}     -> {"id":2,"title":"Second","likes":0,...}
POST {}                     -> {"error":"title is required"} [400]
PATCH ?id=1                 -> {"id":1,"title":"First post","likes":1,...}
PATCH ?id=99                -> {"error":"not found"} [404]
GET                         -> [{"id":2,...,"likes":0},{"id":1,...,"likes":1}]
```

The `likes + 1` update is done **in SQL** (`sql\`${posts.likes} + 1\``), so concurrent requests cannot lose updates, unlike reading, adding in JavaScript and writing back.

### Design points

| Topic | Guidance |
|---|---|
| Connection pooling | Create the client once at module scope (as above). A new client per request exhausts connections. For serverless platforms use a pooler (PgBouncer, Neon/Supabase pooler) and a small `max` |
| Secrets | `DATABASE_URL` as a server secret (`astro:env/server`, `access: "secret"`) rather than `import.meta.env` so it is read at runtime |
| Input validation | Validate with Zod before touching the DB. Actions already do this (note 11) |
| SQL injection | Drizzle parameterizes values. Never concatenate strings into `sql` templates; interpolate **values** with `${}` |
| Transactions | `await db.transaction(async (tx) => { ... })` for multi-step writes |
| Build time vs runtime | Pages with `prerender = true` that query the DB run at **build** time. If the database is unavailable in CI the build fails; use `prerender = false` for live data |
| Migrations | Run in the deploy pipeline before the new version receives traffic |
| Testing | Use a throwaway schema or a Docker Postgres in CI; reset between tests |
| Edge runtimes | Cloudflare Workers cannot open raw TCP; use HTTP drivers (Neon serverless, Hyperdrive) |

### Using the DB from Actions

```ts
import { defineAction } from "astro:actions";
import { z } from "astro/zod";
import { db } from "../db";
import { posts } from "../db/schema";

export const server = {
  createPost: defineAction({
    accept: "form",
    input: z.object({ title: z.string().min(3) }),
    handler: async ({ title }) => (await db.insert(posts).values({ title }).returning())[0],
  }),
};
```

(Shape verified with the capstone's actions; this exact action was not run.)

---

## 10. Prisma and Astro DB

### Prisma (not run here)

Prisma works in on-demand routes on Node. The common pitfalls with Astro:

- Generate the client in `postinstall` (`"postinstall": "prisma generate"`) so Docker/CI have it.
- Create a singleton client to survive Vite's dev reloads:

```ts
// src/lib/prisma.ts
import { PrismaClient } from "@prisma/client";
const globalForPrisma = globalThis as unknown as { prisma?: PrismaClient };
export const prisma = globalForPrisma.prisma ?? new PrismaClient();
if (import.meta.env.DEV) globalForPrisma.prisma = prisma;
```

- Ensure the generated client and query engine are available in the **runtime** image (`npm ci --omit=dev` must still include `@prisma/client` and the generated files).
- Check your Prisma version's current guidance for Astro/Vite (the generator output location and ESM settings changed across major versions).

### Astro DB (`@astrojs/db`, not run here)

An integration (0.21.3 on npm) that provides a typed schema (`defineDb`, `defineTable`, `column`), a seed file and a Drizzle-based query API on top of libSQL (SQLite), with a hosted option. Use it for small apps and prototypes where you want zero database administration:

```ts
// db/config.ts
import { defineDb, defineTable, column } from "astro:db";
const Comment = defineTable({ columns: { id: column.number({ primaryKey: true }), body: column.text() } });
export default defineDb({ tables: { Comment } });
```

```astro
---
import { db, Comment } from "astro:db";
const comments = await db.select().from(Comment);
---
```

Because the package version `0.21.x` is pre-1.0 and I did not run it against Astro 7.5.2, treat these snippets as the documented shape and check the integration's changelog and Astro compatibility before adopting it. For PostgreSQL, Drizzle or Prisma directly (as in section 9) is the safer, verified path.

### Choosing

| Situation | Choice |
|---|---|
| Existing PostgreSQL/MySQL | Drizzle or Prisma |
| Tiny site, no DB ops | Astro DB or SQLite via libSQL |
| Serverless/edge | HTTP-based driver and a pooler |
| Mostly static | A CMS plus a loader, not a database from pages |

---

## 11. Monorepos

Astro works in npm, pnpm and Yarn workspaces. A typical layout:

```text
repo/
  package.json            workspaces: ["apps/*", "packages/*"]
  apps/
    web/                  Astro site
    admin/                another Astro or React app
  packages/
    ui/                   shared components (.astro, .tsx)
    config/               shared tsconfig, ESLint and Astro presets
    utils/                plain TypeScript
```

### Consuming a shared package that contains `.astro` files

Node cannot import `.astro` from `node_modules`; Astro/Vite must process it. When the package is **TypeScript/`.astro` source** (not prebuilt), tell Vite to bundle it instead of treating it as external:

```js
// apps/web/astro.config.mjs
export default defineConfig({
  vite: { ssr: { noExternal: ["@acme/ui"] } },
});
```

Package `exports` should expose source files:

```json
{
  "name": "@acme/ui",
  "exports": { "./Button.astro": "./src/Button.astro", "./*": "./src/*" },
  "peerDependencies": { "astro": "^7.0.0" }
}
```

```astro
---
import Button from "@acme/ui/Button.astro";
---
```

### Shared config

```json
// apps/web/tsconfig.json
{ "extends": "@acme/config/tsconfig.astro.json" }
```

```json
// packages/config/tsconfig.astro.json
{ "extends": "astro/tsconfigs/strict", "compilerOptions": { "jsx": "react-jsx" } }
```

### Tooling

| Need | Tool |
|---|---|
| Run scripts across packages with caching | Turborepo, Nx |
| Strict dependency graph | pnpm workspaces |
| Run only what changed in CI | `turbo run build --filter=...[origin/main]` |
| Version publishing | Changesets |

Build the whole repo with `turbo run build`, test with `turbo run test`, and use `--filter=web` to deploy only one app. In Docker use `turbo prune --scope=web --docker` to copy only the needed packages into the build context.

### Pitfalls

| Problem | Fix |
|---|---|
| Two copies of `astro` or `react` (duplicate dependency) | One version at the root, or `pnpm` with `overrides`; `npm ls astro` |
| `Cannot find module` for workspace package types | Add the package to `dependencies` of the app (`"@acme/ui": "workspace:*"`) |
| Changes in the shared package do not hot-reload | Use source exports and `noExternal` |
| Styles of the shared package missing | Import its CSS from the component or the layout |
| Slow `npm ci` in Docker | Copy only manifests first, use `turbo prune` |

(This section is design guidance; a multi-package monorepo was not built in these notes.)

---

## 12. Migrating from Gatsby and Next.js

### Concept map

| Gatsby/Next.js | Astro |
|---|---|
| Pages in `src/pages` / `app` or `pages` | Pages in `src/pages` (`.astro`, `.md`, `.mdx`, endpoints) |
| React everywhere | `.astro` components; React as islands with `client:*` |
| GraphQL data layer (Gatsby) | Content collections + loaders |
| `gatsby-node` `createPages` | `getStaticPaths()` |
| `getStaticProps` / server components | Frontmatter `await` |
| `getServerSideProps` | `prerender = false` page + `Astro.request` |
| API routes / route handlers | Endpoints in `src/pages/api/*.ts` |
| `next/image`, `gatsby-plugin-image` | `<Image />`, `<Picture />` from `astro:assets` |
| `next/link` | Plain `<a>`; prefetch via `data-astro-prefetch` |
| `next/head`, `react-helmet` | `<head>` in layouts, an SEO component |
| `_app`, layouts | Layout components with `<slot />` |
| Middleware | `src/middleware.ts` |
| Server Actions | Astro Actions (`astro:actions`) |
| `.env` `NEXT_PUBLIC_` | `PUBLIC_` or `astro:env` schema |
| `next.config.js` | `astro.config.mjs` |
| `gatsby-plugin-sitemap`, `next-sitemap` | `@astrojs/sitemap` |
| RSS plugins | `@astrojs/rss` |
| ISR | Route caching (7.0), `s-maxage`, or rebuild hooks |

### Migration strategy

1. **Inventory** pages, data sources and interactive features. Classify pages: static content, interactive app screens, authenticated areas.
2. **Create the Astro project** in a new folder (do not convert in place). Add the integrations you need (`react`, `mdx`, `sitemap`).
3. **Move content first.** Markdown/MDX files drop into a content collection; write a Zod schema from your existing frontmatter. Replace Gatsby GraphQL queries with `getCollection`.
4. **Recreate layouts** as `.astro` layouts. This is where most JavaScript disappears: header, footer, article layout have no state.
5. **Port interactive components** as React islands unchanged, choosing a directive for each. Remove router hooks (`useRouter`, `Link`), context providers that wrapped the whole app (use nanostores or a smaller provider per island) and `window` usage during render (`client:only` if needed).
6. **Replace data fetching**: `getStaticProps` becomes top-level `await` in the frontmatter; `getServerSideProps` becomes an on-demand page.
7. **Port API routes** to endpoints and Server Actions to Astro Actions.
8. **Handle URLs**: keep identical URLs (`trailingSlash`, `build.format`) or add `redirects`.
9. **SEO parity**: titles, canonicals, sitemap, RSS, structured data (note 13). Crawl old and new sites and diff the URL lists.
10. **Compare performance** with Lighthouse before and after (note 14).
11. **Cut over** with DNS or a proxy rule, and keep the old site for rollback.

### Incremental migration: run both

Serve Astro for content routes and keep the existing app for the dashboard behind the same domain with a reverse proxy rule (`/app/*` goes to Next.js, everything else to Astro). This gets you the performance wins early with little risk.

### Things that do not translate directly

| Feature | Alternative |
|---|---|
| Next.js React Server Components tree | `.astro` components (server-only by nature) |
| Client-side routing as the default | Multi-page navigation, optionally `<ClientRouter />` |
| Global React context for the whole site | Nanostores/URL state; islands are separate React roots |
| Gatsby plugin ecosystem | Vite plugins, loaders, integrations |
| Next.js image CDN on Vercel | `astro:assets` (build-time) or a CDN image service |
| `useEffect` data fetching in components | Fetch on the server in `.astro`, or keep it in a `client:visible` island |

### Typical results

Content-heavy sites usually remove most or all of their JavaScript; the capstone's content pages ship only the router script (5 KB gzip) and none when `<ClientRouter />` is dropped. Always measure your own site; results depend on how much interactivity remains.

---

## 13. Upgrading Older Astro Versions

The tool: `npx @astrojs/upgrade` upgrades `astro` and the official integrations together (the package is 0.8.1 on npm). Alternatively upgrade manually and read each major's changelog. The notes below come from the **installed 7.5.2 packages**, which makes them reliable about the *current* state; for the exact version in which a thing changed, read `CHANGELOG.md` of `astro`.

### Checklist for jumping to Astro 7

| Area | Then | Now (verified in 7.5.2) |
|---|---|---|
| Node | Node 18 or 20 | `>=22.23.4` (Node 22.22.3 is refused: `Node.js v22.22.3 is not supported by Astro!`) |
| Bundler | Vite 5/6 | Vite 8.4 (Rolldown). Vite plugins may need updates |
| Compiler | Go/WASM `@astrojs/compiler` | Rust `@astrojs/compiler-rs` |
| Content config | `src/content/config.ts`, implicit loaders, `entry.slug`, `entry.render()` | `src/content.config.ts`, explicit `loader`, `entry.id`, `render(entry)` from `astro:content`. Temporary escape: `legacy.collectionsBackwardsCompat: true` |
| `z` | `import { z } from "astro:content"` | `import { z } from "astro/zod"` (Zod 4: `z.email()`, `z.url()`; `z.string().email()` is flagged deprecated by `astro check`) |
| Rendering modes | `output: "hybrid"` | `output: "static"` (default) with `export const prerender = false` on dynamic pages; `"server"` to flip the default |
| View transitions | `<ViewTransitions />` | `<ClientRouter />` from `astro:transitions` (only `ClientRouter.astro` exists in the package's `components` folder) |
| `Astro.glob()` | Supported | Not in the context types anymore: use `import.meta.glob` or content collections |
| Fonts | Manual `@font-face` or `<link>` | `fonts` config + `<Font />` (6.0+) |
| Env | `import.meta.env` only | `env.schema` and `astro:env/*` (typed, secret vs public) |
| Security | Manual CSRF handling | `security.checkOrigin` default on; `security.csp`; `allowedDomains` |
| Sessions | Cookie libraries | `Astro.session` with drivers (`sessionDrivers`; string drivers deprecated) |
| Caching | Headers only | `cache` + `routeRules` + `Astro.cache` (7.0) |
| Markdown | remark/rehype only | Sätteri default processor; `markdown.processor`; top-level `remarkPlugins` deprecated |
| Tailwind | `@astrojs/tailwind` | `@tailwindcss/vite` |
| React integration | `getContainerRenderer` from `@astrojs/react` | `@astrojs/react/container-renderer` |
| Dev preview | `astro preview` in the foreground | Node adapter preview runs in the background with `status`, `stop`, `logs` |
| `astro check` | Bundled | Requires `@astrojs/check` and `typescript` installed |

### Upgrade procedure

1. Create a branch. Commit a clean working tree.
2. Read the upgrade guide and `CHANGELOG.md` for each major you cross. Upgrade **one major at a time** if you are several behind (for example 3 to 4 to 5 and so on) so errors map to one change set.
3. `npx @astrojs/upgrade` or `npm i astro@latest @astrojs/react@latest ...` (all official integrations together).
4. Update Node in `.nvmrc`, CI and Dockerfile first.
5. `npx astro sync` then `npx astro check`; fix type errors (they point at removed APIs).
6. `npx astro build`; read every warning (for example `legacy` flag notices, deprecated option notices).
7. Run the tests (unit, container, e2e) and compare the sitemap URL list and HTML of key pages between the old and new build (`diff -r dist-old dist-new` on stable pages).
8. Remove temporary `legacy` flags in a follow-up PR.
9. Pin versions you are unsure about, and enable Dependabot/Renovate grouped updates for `astro` plus integrations.

### Reading warnings as a migration tool

During the work for these notes, real feedback came from tools rather than docs: `astro check` flagged `z.string().email()` as deprecated, `getContainerRenderer` printed a deprecation warning pointing at the new import path, and the Shiki/CSP combination produced a warning. Treat deprecation warnings as a to-do list for the next upgrade.

---

## 14. Debugging Techniques

### Where does the log go?

| Code | Output location |
|---|---|
| `.astro` frontmatter, endpoints, middleware | The **terminal** running `astro dev`/the server (they run in Node) |
| `<script>` tags and islands | The **browser console** |

Beginners often look for a frontmatter `console.log` in the browser. It is in the terminal.

### Tools

| Tool | Use |
|---|---|
| `<Debug {value} />` from `astro/components` | Pretty-prints a value into the page HTML (the component exists in `astro/components`) |
| `astro dev --verbose` | Detailed logs |
| `DEBUG=astro:* astro dev` | Namespaced debug logs (supported by the logger) |
| `astro info` | Versions of Astro, Vite, Node, adapter and integrations to paste in bug reports |
| `astro check` | Type and `.astro` template errors |
| `astro sync` | Regenerate types when imports from `astro:content`/`astro:env` are red |
| Dev toolbar Audit | Accessibility and performance hints on the current page |
| Dev toolbar Islands | Inspect hydrated islands and their props |
| "View source" | See the real server HTML vs what hydration changed |
| Network tab | Verify which `_astro/*.js` files load and their sizes |
| `curl -si` | Inspect status, headers, redirects, cookies of on-demand routes |

### Debugging hydration

Symptoms and causes:

| Symptom | Cause |
|---|---|
| Button visible but dead | No `client:*` directive on the island |
| `Hydration failed` or text mismatch | Server and client render different output (dates, `Math.random`, `window` checks). Make first render deterministic or use `client:only` |
| `window is not defined` | Component uses browser APIs while rendering on the server; guard with `typeof window` or use `client:only` |
| Props missing | Non-serializable prop (functions, class instances). Pass plain data |
| Island never hydrates | `client:visible` element has zero height, or `client:media` query never matches |
| Imports fail only in production | Case-sensitive path or dev-only module; build and run `astro preview`/`start` |

### Debugging on-demand routes

```bash
curl -si http://127.0.0.1:4403/admin/ | head
curl -si -X POST -H "Origin: http://localhost:4403" -F password=nope http://127.0.0.1:4403/_actions/login/
```

(Real outputs for these appear in notes 11, 12 and 19.) If you see `Cross-site POST form submissions are forbidden`, it is the origin check (note 17).

### Debugging builds

- A page failing in `getStaticPaths` stops the build with the file and line; check that every param is a string and that required props exist.
- `[WARN] [content] The collection "x" does not exist or is empty` points to a wrong `base`/`pattern` in a loader or a missing `src/content.config.ts`.
- A hanging command in CI is usually an interactive prompt (`astro check` asking to install `@astrojs/check`, or `astro add`). Run with `--yes`/install dependencies first.
- A route conflict warning (`Could not render /fr from route /fr/ ...`) means two routes produce the same path; `prerenderConflictBehavior: "error"` makes it fail.

### Source maps and stack traces

Server stack traces in dev point at your `.astro` lines (the vitest failure earlier showed `src/components/SEO.astro:4:1`). For production, set `vite.build.sourcemap: true` and run Node with `--enable-source-maps`.

### Reproduce in isolation

Create a minimal project (`npm create astro@latest -- --template minimal --no-git --yes`), copy only the failing component, and check whether the bug remains. Most issues turn out to be config interactions.

---

## 15. Common Pitfalls

| Pitfall | Why it happens | Fix |
|---|---|---|
| Treating `.astro` like React | Frontmatter runs **once** on the server; there is no state or re-render | Use islands for interactivity |
| Reading `Astro.cookies`/`request.headers` on a prerendered page | No request at build time | `export const prerender = false` |
| Using the `site` in dev and forgetting it in prod | Absolute URLs differ | Set `site` per environment (`--site`) |
| Blocking the page with sequential `await`s | Each await delays all following HTML | `Promise.all`, move slow parts into child components or server islands |
| Module-level state in SSR | Shared across all users in the process | Keep user data in `locals`/session; module singletons only for caches and clients |
| In-memory demo state in production | Resets on deploy, differs per replica | Database/Redis |
| Mutating `Astro.props` | Props are per render, but objects are shared with the caller | Treat as read-only |
| Rewrite loops | The rewritten route runs the middleware again | Exempt the target path (verified HTTP 508) |
| Calling an action as a function in tests | It needs an action context | Extract logic or fake the context (note 15) |
| Huge `getCollection` calls in many components | Re-reads the whole collection | Query once in the page and pass data down |
| Importing server-only modules into islands | Bundles secrets or Node APIs into the client | Keep DB/secrets in `.astro`, endpoints and actions |
| CSP with Shiki | Inline styles violate `style-src` | Prism or no highlighting |
| `trailingSlash` mismatches | Duplicate URLs and 404s on hosts | Align `trailingSlash`, `build.format` and host rules |
| `Origin` mismatch behind a proxy | Astro ignores `X-Forwarded-Host` until allowed | `security.allowedDomains`, correct `site` |
| Node version drift | Dev laptop vs CI vs Docker | `.nvmrc`, `engines`, one version everywhere (Astro 7.5.2 needs `>=22.23.4`) |
| Assuming experimental flags are stable | They change between minors | Pin versions, read changelogs |

---

## Quick Cheat Sheet

| Topic | Snippet |
|---|---|
| Render a component to a string | `await (await AstroContainer.create()).renderToString(Comp, { props, slots })` |
| Render an endpoint | `container.renderToResponse(module, { routeType: "endpoint", request })` |
| Custom loader | `defineCollection({ loader: { name, load: async ({ store, meta, parseData, generateDigest }) => {} }, schema })` |
| Store an entry | `store.set({ id, data, body?, rendered?, digest })` |
| Incremental sync | `meta.get("lastSync")` / `meta.set(...)` |
| Live collection | `src/live.config.ts` with `defineLiveCollection({ loader })`, read with `getLiveCollection`/`getLiveEntry` |
| Rewrite | `return context.rewrite("/other/")` (exempt the target to avoid 508) |
| Redirect | `return context.redirect("/login/", 302)` |
| Route cache | `cache: { provider: memoryCache() }`, `Astro.cache.set({ maxAge, swr, tags })` |
| Typed session data | `declare namespace App { interface SessionData { ... } }` |
| CMS pattern | Loader per CMS, webhook to rebuild or invalidate |
| DB (verified) | `drizzle(postgres(url, { max: 5 }), { schema })` in a module singleton |
| Atomic counter | `.set({ likes: sql\`${posts.likes} + 1\` })` |
| Migrations | `drizzle-kit generate` and `drizzle-kit migrate` (use `push` only for prototypes) |
| Monorepo shared `.astro` | `vite.ssr.noExternal: ["@acme/ui"]` |
| Upgrade | `npx @astrojs/upgrade`, then `astro sync`, `astro check`, build, tests |
| Print a value | `<Debug value={x} />` from `astro/components` |
| Debug logs | `DEBUG=astro:* astro dev`, `astro dev --verbose` |
| Env report | `npx astro info` |

---

## Practice Questions

**Q1. Describe what happens between a request arriving at an on-demand Astro page and the HTML reaching the browser.**

<details><summary>Answer</summary>

The server matches the route, builds a render context, runs the middleware chain (which can short-circuit, rewrite or add `locals`), then renders the page. The compiled `.astro` component runs its frontmatter, then yields HTML chunks that are streamed to the client as soon as each component finishes. Framework components are rendered by their renderer and wrapped in `<astro-island>` if they have a `client:*` directive. Styles/scripts are injected in the head, and middleware can post-process the response (headers) on the way out.

</details>

**Q2. When would you use the Container API in production code rather than tests?**

<details><summary>Answer</summary>

Whenever you need Astro's renderer outside a normal page request: generating HTML emails or PDF source from `.astro` templates, rendering fragments inside an endpoint, producing static snippets for a CMS, or building RSS item content. You create a container, render with props/slots, and return the string or `Response`. Remember that content collections are empty in it and that you must supply `site` and framework renderers yourself.

</details>

**Q3. Write the skeleton of a content loader that does incremental sync and explain why `digest` matters.**

<details><summary>Answer</summary>

A loader is `{ name, load, schema }`; `load({ store, meta, parseData, renderMarkdown, generateDigest, logger })` reads `meta.get("lastSync")`, fetches only items changed since then, deletes removed items with `store.delete(id)`, validates with `parseData`, stores entries with `store.set({ id, data, body, rendered, digest: generateDigest(item) })` and finally calls `meta.set("lastSync", now)`. Astro compares digests to skip unchanged entries, so unchanged content does not invalidate rendered output and rebuilds stay fast.

</details>

**Q4. How do live collections differ from normal collections and from fetching in a page?**

<details><summary>Answer</summary>

Normal collections are loaded at build time into the data store; live collections are defined in `src/live.config.ts` with `defineLiveCollection` and a `LiveLoader` (`loadCollection`, `loadEntry`) and queried at request time with `getLiveCollection`/`getLiveEntry`. They need on-demand rendering and return `{ error }` instead of throwing. Compared to ad-hoc `fetch` in a page they give a uniform typed API, standard error handling and integration with `Astro.cache` hints, so they combine well with route caching.

</details>

**Q5. Why did the maintenance-mode middleware return HTTP 508, and how do you fix it?**

<details><summary>Answer</summary>

`context.rewrite("/maintenance/")` renders the target route through the middleware chain again, so the same middleware matched `/maintenance/` and rewrote again, exceeding Astro's limit of four rewrites ("Astro detected a loop where you tried to call the rewriting logic more than four times"). Exempt the target path (and any paths that must stay available, such as `/api/`) in the condition, and for a real maintenance page set status 503 and `Retry-After` in the target page.

</details>

**Q6. Compare redirect and rewrite for an A/B test.**

<details><summary>Answer</summary>

A rewrite serves variant B's content at the original URL without an extra round trip and without changing the address bar, and it keeps one canonical URL for SEO. A redirect would change the URL, add latency and create two indexable URLs. In the verified test a cookie `ab=b` made `/` render the `home-b` page while the page code saw `/home-b/` as its pathname, and `ab=a` rendered the normal index.

</details>

**Q7. How should you manage database connections in an Astro Node server, and what did the Drizzle example do for atomic updates?**

<details><summary>Answer</summary>

Create the client once at module scope (for example `postgres(url, { max: 5 })`) and reuse it across requests; use a pooler for serverless. The example updated likes with `sql\`${posts.likes} + 1\`` inside the `UPDATE`, so the increment happens in the database atomically and concurrent requests cannot overwrite each other. Values are parameterized by Drizzle, and validation happens before the query (400 for missing `title`, 404 for an unknown id).

</details>

**Q8. In a pnpm/npm monorepo a shared package exports `.astro` components and the app fails to build. What is the usual fix?**

<details><summary>Answer</summary>

Vite treats the workspace package as an external dependency and Node cannot import `.astro`. Set `vite.ssr.noExternal: ["@acme/ui"]` in the app's Astro config so Vite processes the source, export the source files from the package's `exports`, list the package in the app's dependencies (`workspace:*`), declare `astro` as a peer dependency, and make sure there is only one copy of `astro`/`react` in the tree.

</details>

**Q9. List five things that must change when upgrading a 4.x project to Astro 7.5.2.**

<details><summary>Answer</summary>

Node must be `>=22.23.4`; content collections move to `src/content.config.ts` with explicit loaders and `render(entry)`/`entry.id` (or temporarily `legacy.collectionsBackwardsCompat`); `z` is imported from `astro/zod` (Zod 4); `<ViewTransitions />` becomes `<ClientRouter />`; `output: "hybrid"` becomes `"static"` with `prerender = false`; `Astro.glob()` is replaced by `import.meta.glob` or collections; `@astrojs/tailwind` is replaced by `@tailwindcss/vite`; `astro check` needs `@astrojs/check` and `typescript` installed. Others include the React container renderer import path and session driver configuration.

</details>

**Q10. Where does a `console.log` in a `.astro` frontmatter appear, and how do you debug a hydration mismatch?**

<details><summary>Answer</summary>

Frontmatter runs on the server, so the log appears in the terminal running `astro dev` or the production server, not in the browser console. For a hydration mismatch, find what differs between server and client renders (dates, random values, `window`/`localStorage` checks), make the first render deterministic, move browser-only code into `useEffect`, or use `client:only`. Use view-source to see the server HTML, the dev toolbar Islands inspector and the browser console to see the hydration error.

</details>
