# Next.js Rendering Strategies

### Concepts explained step by step, from the basics to advanced

---

> Target: Next.js 15 App Router, React 19, TypeScript. In the App Router you do not pick a strategy with a function like `getStaticProps`. Instead, Next.js infers it from what your code uses.

## Table of Contents

1. [What Rendering Means](#1-what-rendering-means)
2. [Client-Side Rendering (CSR)](#2-client-side-rendering-csr)
3. [Server-Side Rendering (SSR)](#3-server-side-rendering-ssr)
4. [Static Site Generation (SSG)](#4-static-site-generation-ssg)
5. [Incremental Static Regeneration (ISR)](#5-incremental-static-regeneration-isr)
6. [Static vs Dynamic Rendering in the App Router](#6-static-vs-dynamic-rendering-in-the-app-router)
7. [Dynamic APIs: cookies, headers and Friends](#7-dynamic-apis-cookies-headers-and-friends)
8. [Server Components and Client Components](#8-server-components-and-client-components)
9. [Hydration](#9-hydration)
10. [Streaming with Suspense](#10-streaming-with-suspense)
11. [Partial Prerendering (PPR)](#11-partial-prerendering-ppr)
12. [Controlling Rendering with Route Segment Config](#12-controlling-rendering-with-route-segment-config)
13. [generateStaticParams and Static Export](#13-generatestaticparams-and-static-export)
14. [Choosing a Strategy](#14-choosing-a-strategy)
15. [Observing What Your Build Did](#15-observing-what-your-build-did)
16. [Performance Considerations](#16-performance-considerations)
17. [Common Pitfalls](#17-common-pitfalls)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. What Rendering Means

Rendering is turning your React components into HTML (and the data React needs to make that HTML interactive). Two questions define a strategy:

1. **Where** does it happen: in the browser (client) or on a server?
2. **When** does it happen: at build time, or at request time?

| Strategy | Where | When | Output served |
|---|---|---|---|
| CSR | Browser | After JS loads | Empty shell, then JS builds the UI |
| SSR | Server | Every request | Fresh HTML |
| SSG | Server | Build time | Pre-built HTML file |
| ISR | Server | Build time, then refreshed in background | Cached HTML, regenerated over time |
| PPR | Server | Static shell at build, dynamic holes per request | Shell instantly, holes streamed |

## 2. Client-Side Rendering (CSR)

The server sends minimal HTML and JavaScript. The browser downloads the JS, runs it, fetches data and builds the UI.

In the App Router, a Client Component (`"use client"`) is still **prerendered to HTML on the server** for the first paint. So "pure CSR" only happens for the parts you deliberately render after mount:

```tsx
"use client";
import { useEffect, useState } from "react";

export function Weather() {
  const [data, setData] = useState<{ temp: number } | null>(null);

  useEffect(() => {
    fetch("/api/weather").then((r) => r.json()).then(setData);
  }, []);

  if (!data) return <p>Loading...</p>;   // what the server HTML contains
  return <p>{data.temp} C</p>;           // appears only in the browser
}
```

Pros: rich interactivity, user-specific data without server work, works well behind login.
Cons: slower first meaningful content, poor SEO for the fetched part, loading spinners, JS required.

### Skipping the server prerender entirely

For a component that cannot run on the server (it touches `window` at render time, for example a charting library):

```tsx
"use client";
import dynamic from "next/dynamic";

const Chart = dynamic(() => import("./Chart"), {
  ssr: false,
  loading: () => <p>Loading chart...</p>,
});

export function Dashboard() {
  return <Chart />;
}
```

Note: in Next.js 15, `ssr: false` is only allowed inside Client Components. In a Server Component it produces an error.

## 3. Server-Side Rendering (SSR)

HTML is generated on the server on every request. The page always reflects the latest data and the current user.

```tsx
// app/orders/page.tsx
import { cookies } from "next/headers";

export default async function Orders() {
  const cookieStore = await cookies();           // dynamic API -> dynamic rendering
  const token = cookieStore.get("session")?.value;

  const res = await fetch("https://api.example.com/orders", {
    headers: { Authorization: `Bearer ${token}` },
    cache: "no-store",
  });
  const orders: { id: number; total: number }[] = await res.json();

  return (
    <ul>
      {orders.map((o) => <li key={o.id}>#{o.id}: {o.total}</li>)}
    </ul>
  );
}
```

Pros: fresh data, good SEO, personalised content, secrets stay on the server.
Cons: each request costs server time (TTFB depends on your slowest data), cannot be served from a pure CDN cache.

Mitigation: stream the slow parts with Suspense (section 10).

## 4. Static Site Generation (SSG)

HTML is generated once at **build time** and served as a static file, usually from a CDN. This is the fastest option.

The App Router makes a route static automatically when it does not use any dynamic feature:

```tsx
// app/about/page.tsx  -> static
export default function About() {
  return <h1>About us</h1>;
}
```

A static page can still fetch data; the data is fetched once during the build:

```tsx
// app/changelog/page.tsx  -> static if the fetch is cacheable
export default async function Changelog() {
  const entries: { id: number; text: string }[] = await fetch(
    "https://api.example.com/changelog",
    { cache: "force-cache" }
  ).then((r) => r.json());

  return <ul>{entries.map((e) => <li key={e.id}>{e.text}</li>)}</ul>;
}
```

Pros: fastest, cheapest, great SEO, resilient.
Cons: data is frozen until the next build or revalidation; not suitable for per-user content.

### Static routes with dynamic segments

```tsx
// app/blog/[slug]/page.tsx
export async function generateStaticParams() {
  const posts: { slug: string }[] = await fetch("https://api.example.com/posts").then((r) => r.json());
  return posts.map((p) => ({ slug: p.slug }));
}

export default async function Post({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  return <h1>{slug}</h1>;
}
```

At build, one HTML file is created per returned slug.

## 5. Incremental Static Regeneration (ISR)

ISR combines static speed with updatable content: a page is built statically, then **regenerated in the background** after a time window or on demand.

```tsx
// app/products/page.tsx
export const revalidate = 60; // seconds

export default async function Products() {
  const products = await fetch("https://api.example.com/products").then((r) => r.json());
  return <pre>{JSON.stringify(products, null, 2)}</pre>;
}
```

Flow: serve cached page, after 60 s the next request still gets the cached page and triggers regeneration, later requests get the new page (stale-while-revalidate).

On-demand ISR uses `revalidatePath` / `revalidateTag` from Server Actions or Route Handlers (see note 05).

Pages not returned by `generateStaticParams` are generated at first request when `dynamicParams` is `true` (the default) and then cached.

Caveats:
- Needs a running Next.js server (or Vercel-like platform); not available with `output: "export"`.
- With several `fetch` calls in one route the lowest `revalidate` value wins.
- In a multi-instance self-hosted deployment you need a shared cache handler, otherwise each instance has its own cache.

## 6. Static vs Dynamic Rendering in the App Router

The App Router has only two route-level modes: **static** and **dynamic**. Which one a route gets is decided automatically.

A route is **dynamic** if during render it uses any of:

- `cookies()`, `headers()`, `draftMode()`, `connection()`
- the `searchParams` prop of a page
- `fetch` with `cache: "no-store"` or `next: { revalidate: 0 }`
- `export const dynamic = "force-dynamic"`
- `unstable_noStore()`

Otherwise it is **static** and is prerendered at build (and may be refreshed by ISR).

Dynamic and static are decided **per route**, not per component, unless you use Partial Prerendering (section 11) which lets a route be both.

Important detail in Next.js 15: because `fetch` is no longer cached by default, an uncached fetch alone does not always make a route dynamic at build; it just executes at build time for a static route. To guarantee per-request rendering, use a dynamic API or set `dynamic = "force-dynamic"`.

### A table of triggers

| You wrote | Result |
|---|---|
| Plain component, no data | Static |
| `await fetch(url, { cache: "force-cache" })` | Static |
| `await fetch(url, { next: { revalidate: 60 } })` | Static with ISR |
| `await cookies()` | Dynamic |
| `await searchParams` | Dynamic |
| `export const dynamic = "force-dynamic"` | Dynamic |
| `export const dynamic = "force-static"` | Static (cookies and headers read as empty) |
| `export const dynamic = "error"` | Static, build fails if anything dynamic is used |

## 7. Dynamic APIs: cookies, headers and Friends

In Next.js 15 the request-bound APIs are **asynchronous**.

```tsx
import { cookies, headers, draftMode } from "next/headers";
import { connection } from "next/server";

export default async function Page({
  params,
  searchParams,
}: {
  params: Promise<{ id: string }>;
  searchParams: Promise<{ q?: string }>;
}) {
  const { id } = await params;
  const { q } = await searchParams;

  const cookieStore = await cookies();
  const theme = cookieStore.get("theme")?.value ?? "light";

  const headerList = await headers();
  const ua = headerList.get("user-agent");

  const { isEnabled } = await draftMode();

  await connection(); // explicitly opt into dynamic rendering without reading anything
  return <p>{id} {q} {theme} {ua} {String(isEnabled)}</p>;
}
```

| API | Purpose |
|---|---|
| `cookies()` | Read request cookies (read-only in components; set in Server Actions and Route Handlers) |
| `headers()` | Read request headers (read-only) |
| `draftMode()` | Preview mode for CMS content |
| `connection()` | Wait for an incoming request, opting out of prerender |
| `searchParams` | Query string (page prop) |
| `params` | Route params (async in 15; dynamic unless `generateStaticParams` provides them) |

A synchronous access still works in Next.js 15 for compatibility but logs a warning; it will be removed. Codemod: `npx @next/codemod@canary next-async-request-api .`

### Isolate the dynamic part

Reading `cookies()` at the top of a page makes the whole page dynamic. If only one small widget needs it, move the read into that widget and wrap it in Suspense so the rest can be prerendered with PPR:

```tsx
import { Suspense } from "react";

export default function Page() {
  return (
    <>
      <StaticHero />
      <Suspense fallback={<p>...</p>}>
        <UserGreeting /> {/* reads cookies() inside */}
      </Suspense>
    </>
  );
}
```

## 8. Server Components and Client Components

Rendering strategy interacts with the component boundary.

| | Server Component (default) | Client Component (`"use client"`) |
|---|---|---|
| Runs on | Server only (build or request) | Server for first HTML, then browser |
| Can be async | Yes | No |
| Hooks (`useState`, `useEffect`) | No | Yes |
| Browser APIs | No | Yes |
| JS sent to browser | None | Yes |
| Direct DB and secrets | Yes | No |

```tsx
// Server Component composing a Client Component
import { LikeButton } from "./LikeButton"; // "use client"

export default async function Post() {
  const post = await getPost();
  return (
    <article>
      <h1>{post.title}</h1>
      <LikeButton initialLikes={post.likes} />
    </article>
  );
}
```

Rules to remember:

- `"use client"` marks a **boundary**: that file and everything it imports becomes client code.
- Pass Server Components to Client Components as `children` to keep them on the server:

```tsx
"use client";
export function Modal({ children }: { children: React.ReactNode }) {
  /* children can be server-rendered */
  return <div className="modal">{children}</div>;
}
```

- Push `"use client"` as far down the tree as possible to keep bundles small.
- Context providers must be Client Components; put them close to where they are needed.

### What the server actually sends: the RSC payload

Server Components render into a compact format called the **RSC Payload**. It includes rendered output, placeholders for Client Components with references to their JS, and the props passed to them. The browser uses it (with the HTML) to reconcile the tree and hydrate, and again on client navigations.

## 9. Hydration

The HTML from the server is just markup. **Hydration** is React attaching event handlers and state to that existing DOM in the browser, making it interactive.

Steps on first load:

1. The server sends HTML, so the user sees content immediately (fast First Contentful Paint).
2. The browser downloads the JS for Client Components.
3. React hydrates: it walks the HTML, matches it with the component tree and attaches listeners.
4. The page is now interactive (Time To Interactive).

Only Client Components are hydrated. Server Components have no JS and need no hydration, which is a main benefit of the App Router.

### Hydration mismatch

If the HTML React renders in the browser differs from the server's HTML, React warns and may re-render on the client. Typical causes:

```tsx
"use client";
// BAD: differs between server and client
export function Time() {
  return <p>{new Date().toLocaleTimeString()}</p>;
}
```

Other causes: `Math.random()`, `typeof window !== "undefined"` branches in render, locale and timezone differences, invalid HTML nesting (`<p>` inside `<p>`, `<div>` inside `<p>`), browser extensions modifying the DOM.

Fixes:

```tsx
"use client";
import { useEffect, useState } from "react";

// Render the dynamic part only after mount
export function Time() {
  const [now, setNow] = useState<string | null>(null);
  useEffect(() => setNow(new Date().toLocaleTimeString()), []);
  return <p>{now ?? "..."}</p>;
}
```

Or add `suppressHydrationWarning` to the one element where a difference is expected and harmless (a timestamp):

```tsx
<time suppressHydrationWarning>{new Date().toISOString()}</time>
```

### Selective hydration

With Suspense, React 18+ hydrates boundaries independently and prioritises the one the user interacts with first. A slow component does not block hydration of the rest.

## 10. Streaming with Suspense

Without streaming, SSR is all-or-nothing: the server must finish all data fetching before sending any HTML. Streaming sends HTML **in chunks** as each part becomes ready.

### loading.tsx

```tsx
// app/dashboard/loading.tsx
export default function Loading() {
  return <div className="skeleton">Loading dashboard...</div>;
}
```

Next.js wraps `page.tsx` in `<Suspense fallback={<Loading />}>`. The layout and the fallback are sent right away.

### Granular Suspense

```tsx
import { Suspense } from "react";

export default function Page() {
  return (
    <>
      <h1>Analytics</h1>                         {/* immediate */}
      <Suspense fallback={<p>Loading revenue...</p>}>
        <Revenue />                              {/* streams in later */}
      </Suspense>
      <Suspense fallback={<p>Loading visitors...</p>}>
        <Visitors />                             {/* independent */}
      </Suspense>
    </>
  );
}

async function Revenue() {
  await new Promise((r) => setTimeout(r, 2000)); // simulate slow query
  return <p>Revenue: $12,000</p>;
}

async function Visitors() {
  await new Promise((r) => setTimeout(r, 500));
  return <p>Visitors: 3,400</p>;
}
```

Visitors appears after about 0.5 s, revenue after about 2 s. Each Suspense boundary is an independent streaming unit. Under the hood, the browser receives the fallback in the initial HTML, and later small inline `<script>` chunks that swap in the real content.

Benefits: better TTFB and FCP, no single slow query blocks the page, SEO crawlers still receive the final content (the streamed HTML is part of the same response).

Caveats:

- Once streaming has begun the HTTP status code (200) and headers are already sent. If a later component throws or calls `notFound()`, the status code cannot change for a streamed response (Next.js handles `notFound` before streaming only when it is thrown before the shell flushes; use `loading.tsx` with care for pages that must return real 404 status codes).
- Streaming does not work with static export, and some proxies buffer responses. Configure your proxy not to buffer (for example nginx: `X-Accel-Buffering: no`).

### Passing a promise to a client component

Start the fetch on the server, do not await it, and let the client unwrap with `use()` inside a Suspense boundary (see note 05, section 16).

## 11. Partial Prerendering (PPR)

PPR lets a single route contain both a **static shell** and **dynamic holes**.

- At build time Next.js prerenders everything outside Suspense boundaries that does not use dynamic APIs: the static shell.
- At request time the shell is served immediately from the CDN/edge, and dynamic parts (the Suspense boundaries that read cookies, uncached data, etc.) are streamed into the same HTTP response.

So you get the speed of static and the freshness of dynamic **in a single request**, without two round trips.

### Enabling (Next.js 15)

PPR is experimental in Next.js 15 and requires a canary release:

```ts
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  experimental: {
    ppr: "incremental", // opt in per route
  },
};

export default nextConfig;
```

```tsx
// app/product/[id]/page.tsx
import { Suspense } from "react";

export const experimental_ppr = true;

export default async function Product({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  return (
    <>
      <ProductInfo id={id} />            {/* static shell */}
      <Suspense fallback={<p>Loading cart...</p>}>
        <Cart />                         {/* dynamic hole: reads cookies() */}
      </Suspense>
    </>
  );
}
```

```tsx
// Cart.tsx (Server Component)
import { cookies } from "next/headers";

export async function Cart() {
  const cart = (await cookies()).get("cart")?.value;
  return <p>Cart: {cart ?? "empty"}</p>;
}
```

Key points:

- The Suspense fallback becomes part of the static shell.
- Without a Suspense boundary around a dynamic API, Next.js raises an error at build, telling you to wrap it or to opt the route out.
- In later Next.js versions the same idea is folded into the `cacheComponents` model with `"use cache"`. The core mental model (static shell plus streamed dynamic holes) stays the same. Always check the docs for your exact version because the flag names have changed.

## 12. Controlling Rendering with Route Segment Config

```ts
export const dynamic = "force-dynamic";   // always SSR
export const dynamic = "force-static";    // always static
export const dynamic = "error";           // fail the build if dynamic
export const revalidate = 3600;           // ISR window (seconds)
export const dynamicParams = false;       // 404 for params not pre-generated
export const runtime = "nodejs";          // or "edge"
```

Only one `dynamic` export can exist per file; the examples above show alternatives.

Use these exports sparingly. Prefer structural solutions (what you read, Suspense placement) because they leave more optimisation to Next.js.

## 13. generateStaticParams and Static Export

### generateStaticParams

Tells Next.js which values of a dynamic segment to prerender.

```tsx
// app/[lang]/blog/[slug]/page.tsx
export async function generateStaticParams() {
  return [
    { lang: "en", slug: "hello" },
    { lang: "fr", slug: "bonjour" },
  ];
}
```

Nested example: a parent `generateStaticParams` for `[lang]` and a child one for `[slug]`; the child receives the parent's `params`.

### Full static export

```ts
// next.config.ts
const nextConfig: NextConfig = {
  output: "export",
};
```

`next build` emits plain HTML, CSS and JS in `out/`, deployable to any static host. Not supported in this mode: Route Handlers using the Request, dynamic APIs (cookies, headers), ISR, Server Actions, middleware, the default image optimizer (use a custom loader), and `dynamicParams` set to true.

## 14. Choosing a Strategy

Ask these questions in order:

1. **Is the content the same for everyone?** If yes, go static (SSG).
2. **Does it change over time but not per user?** Use ISR (time based or on-demand via tags).
3. **Is it per user or per request (auth, cookies, search params, geolocation)?** Use dynamic rendering (SSR), and stream slow parts.
4. **Does a page mix a big static part with a small personalised part?** Use PPR or Suspense with dynamic holes.
5. **Is it behind login and highly interactive, with no SEO need?** Client-side fetching (SWR or TanStack Query) inside Client Components is fine.

| Page type | Recommended |
|---|---|
| Marketing, docs, About | SSG |
| Blog posts, product catalogue | SSG or ISR with on-demand revalidation |
| News front page | ISR with short revalidate, or PPR |
| Dashboard behind login | Dynamic with Suspense streaming, plus client fetching for live widgets |
| Search results | Dynamic (`searchParams`), cache underlying fetches |
| Product page with user cart | PPR: static product info, dynamic cart |
| Real-time chat, stock ticker | Client Components with WebSocket, SSE or polling |
| Admin tools | Dynamic, `noindex` |

Guidelines: default to static, add dynamism only where required; stream instead of blocking; keep dynamic holes small.

## 15. Observing What Your Build Did

Run:

```bash
npm run build
```

The route table in the output uses symbols:

```
Route (app)                              Size     First Load JS
┌ ○ /                                    ...
├ ○ /about                               ...
├ ƒ /orders                              ...
├ ● /blog/[slug]                         ...
└   ├ /blog/hello
   ...
○  (Static)   prerendered as static content
●  (SSG)      prerendered as static HTML (uses generateStaticParams)
ƒ  (Dynamic)  server-rendered on demand
```

If a route you expected to be static shows `ƒ`, search for `cookies()`, `headers()`, `searchParams` or `no-store`. Use `export const dynamic = "error"` while debugging to make the build point at the culprit.

Also verify at runtime with `npm run build && npm start`: `next dev` renders everything on demand and shows a static indicator in the corner, so it is not a good measure of production behaviour.

Response headers help: `x-nextjs-cache: HIT | MISS | STALE` indicates ISR cache status for static routes in self-hosted production.

## 16. Performance Considerations

- **TTFB**: static is fastest; dynamic depends on data latency; streaming improves perceived speed.
- **LCP**: ensure the largest element is in the static shell or the first streamed chunk; use `next/image` with `priority` for the hero image.
- **INP and TBT**: less client JS means faster interactivity; keep Client Components small.
- **Bundle size**: avoid importing big libraries in Client Components; use `next/dynamic` for heavy, rarely-used UI.
- **CLS**: give Suspense fallbacks the same dimensions as the final content (skeletons).
- **Colocated data**: fetch in the component that needs it and let memoization dedupe; use Suspense so each part streams.

## 17. Common Pitfalls

| Pitfall | Explanation | Fix |
|---|---|---|
| Whole page dynamic because of one cookie read | Dynamic APIs affect the route | Move into a small component under Suspense, use PPR |
| Hydration mismatch warnings | Non-deterministic render output | Render client-only values after mount |
| `window is not defined` | Browser API in server render | Use `useEffect` or `dynamic(..., { ssr: false })` in a Client Component |
| Stale static page | Data frozen at build | Add `revalidate` or on-demand tags |
| Importing a server module in a Client Component | Leaks code or errors | Use `server-only` package |
| Context provider in a Server Component | Not allowed | Create a `"use client"` provider and import it |
| Expecting `loading.tsx` to change HTTP status | Status is sent first | Use `notFound()` before streaming or validate earlier |
| Tested only with `next dev` | Dev is not production | Build and start for real behaviour |

## Quick Cheat Sheet

```text
CSR  = browser builds UI after JS loads           ("use client" + useEffect/SWR)
SSR  = HTML per request                           (cookies/headers/searchParams/no-store/force-dynamic)
SSG  = HTML at build                              (default when nothing dynamic is used)
ISR  = SSG + background regeneration              (revalidate = n | revalidateTag/Path)
PPR  = static shell + streamed dynamic holes      (experimental_ppr + Suspense)
```

```ts
export const dynamic = "auto" | "force-dynamic" | "force-static" | "error";
export const revalidate = 60;
export const dynamicParams = true;
export async function generateStaticParams() { return [{ slug: "a" }]; }

const c = await cookies();   const h = await headers();   const { id } = await params;
await connection();          // opt into dynamic
```

Streaming: `loading.tsx` for the route, `<Suspense fallback>` for parts.
Hydration: only Client Components hydrate; avoid server/client output differences.
Build output symbols: `○` static, `●` SSG with params, `ƒ` dynamic.
Decide: same for all, static; changes over time, ISR; per user, dynamic and streaming; mixed, PPR.

## Practice Questions

**1. What two questions define a rendering strategy?**

<details>
<summary>Answer</summary>

Where the rendering happens (browser or server) and when (build time or request time).
</details>

**2. How does the App Router decide whether a route is static or dynamic?**

<details>
<summary>Answer</summary>

It infers it from what is used during render. Dynamic APIs (`cookies`, `headers`, `searchParams`, `connection`, `draftMode`), uncached fetches with `no-store` or `revalidate: 0`, or `dynamic = "force-dynamic"` make a route dynamic. Otherwise it is prerendered statically.
</details>

**3. Describe stale-while-revalidate ISR with `revalidate = 60`.**

<details>
<summary>Answer</summary>

Visitors get the cached page. After 60 s the next request still receives the cached (stale) page and triggers a background regeneration. When it completes, the cache is replaced and later visitors get the new page. If regeneration fails the old page stays.
</details>

**4. In Next.js 15, how do you read cookies and route params?**

<details>
<summary>Answer</summary>

Both are asynchronous: `const store = await cookies();` and `const { id } = await params;` where `params` is typed as `Promise<{ id: string }>`. Sync access is deprecated.
</details>

**5. What is hydration and which components are hydrated?**

<details>
<summary>Answer</summary>

Hydration is React attaching event handlers and state to server-generated HTML in the browser. Only Client Components are hydrated; Server Components send no JavaScript.
</details>

**6. Name three causes of hydration mismatches and a fix.**

<details>
<summary>Answer</summary>

Using `Date.now()` or `Math.random()` in render, branching on `typeof window`, locale/timezone formatting differences, or invalid HTML nesting. Fix by rendering client-only values after mount with `useEffect`, using `suppressHydrationWarning` for harmless single differences, or fixing the markup.
</details>

**7. How does streaming with Suspense improve user experience?**

<details>
<summary>Answer</summary>

The server sends the shell and fallbacks immediately and streams each part as its data resolves, so one slow query does not block the whole page. Boundaries also hydrate independently.
</details>

**8. What is Partial Prerendering?**

<details>
<summary>Answer</summary>

A model where one route has a static prerendered shell served instantly, and dynamic parts inside Suspense boundaries are streamed into the same response at request time. In Next.js 15 it is experimental (`experimental.ppr: "incremental"` with `experimental_ppr = true`).
</details>

**9. Which strategy would you pick for a product page that shows a shared description and a per-user cart?**

<details>
<summary>Answer</summary>

PPR: static product information in the shell and the cart component (reading cookies) in a Suspense boundary. Without PPR, render the page dynamically but stream the cart, or cache the product data and fetch the cart on the client.
</details>

**10. What does `output: "export"` give up?**

<details>
<summary>Answer</summary>

Anything needing a server at runtime: dynamic APIs, ISR and revalidation, Server Actions, middleware, request-based Route Handlers and the default image optimiser. You get plain static files.
</details>
