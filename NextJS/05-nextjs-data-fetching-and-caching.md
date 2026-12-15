# Next.js Data Fetching and Caching

### Concepts explained step by step, from the basics to advanced

---

> Target: Next.js 15 App Router, React 19, TypeScript. Next.js 15 changed several caching defaults compared with Next.js 14, so read the sections on defaults carefully.

## Table of Contents

1. [Where Data Fetching Happens in the App Router](#1-where-data-fetching-happens-in-the-app-router)
2. [Fetching in Server Components](#2-fetching-in-server-components)
3. [Async Components, Loading and Errors](#3-async-components-loading-and-errors)
4. [Fetching Without fetch (Databases and ORMs)](#4-fetching-without-fetch-databases-and-orms)
5. [Sequential vs Parallel Fetching](#5-sequential-vs-parallel-fetching)
6. [Request Memoization](#6-request-memoization)
7. [The Four Caches at a Glance](#7-the-four-caches-at-a-glance)
8. [The Data Cache and fetch Options](#8-the-data-cache-and-fetch-options)
9. [Next 15 Default Change: no-store vs force-cache](#9-next-15-default-change-no-store-vs-force-cache)
10. [Time-Based Revalidation and ISR](#10-time-based-revalidation-and-isr)
11. [On-Demand Revalidation: revalidatePath and revalidateTag](#11-on-demand-revalidation-revalidatepath-and-revalidatetag)
12. [Full Route Cache](#12-full-route-cache)
13. [Router Cache (Client Side)](#13-router-cache-client-side)
14. [Route Segment Config](#14-route-segment-config)
15. [unstable_cache and the use cache Directive](#15-unstable_cache-and-the-use-cache-directive)
16. [Client-Side Fetching: SWR and TanStack Query](#16-client-side-fetching-swr-and-tanstack-query)
17. [Passing Server Data to Client Components](#17-passing-server-data-to-client-components)
18. [Common Pitfalls and Debugging](#18-common-pitfalls-and-debugging)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. Where Data Fetching Happens in the App Router

In the Pages Router you used `getServerSideProps` or `getStaticProps`. In the App Router there are no such functions. Instead, components are **Server Components by default**, and they can simply be `async` and `await` data.

There are three places you fetch data:

| Where | Typical use | Tool |
|---|---|---|
| Server Components | Initial page data, SEO content | `fetch`, ORM, SDKs |
| Server Actions and Route Handlers | Mutations, webhooks, public APIs | `fetch`, ORM |
| Client Components | Live data, polling, user-driven filters | SWR, TanStack Query, `use()` |

The golden rule: **fetch on the server whenever you can**. The data stays close to the database, secrets never reach the browser, and no extra JavaScript is shipped.

## 2. Fetching in Server Components

The simplest example is an async server component:

```tsx
// app/posts/page.tsx
type Post = { id: number; title: string };

export default async function PostsPage() {
  const res = await fetch("https://jsonplaceholder.typicode.com/posts");
  if (!res.ok) throw new Error("Failed to load posts");
  const posts: Post[] = await res.json();

  return (
    <ul>
      {posts.slice(0, 10).map((p) => (
        <li key={p.id}>{p.title}</li>
      ))}
    </ul>
  );
}
```

Things to notice:

- No `useEffect`, no `useState`, no loading flag. The server waits for the data and sends finished HTML.
- Throwing an error is picked up by the nearest `error.tsx` boundary.
- `fetch` returns a standard `Response`; you must check `res.ok` yourself because `fetch` does not reject on 404 or 500.

### Fetching in layouts, pages and nested components

Any server component can fetch its own data. You do not need to pass everything down from the page. This is called **colocating** data with the component that uses it.

```tsx
// app/dashboard/Stats.tsx
export async function Stats() {
  const res = await fetch("https://api.example.com/stats");
  const stats: { users: number; revenue: number } = await res.json();
  return <p>{stats.users} users, ${stats.revenue}</p>;
}
```

```tsx
// app/dashboard/page.tsx
import { Stats } from "./Stats";

export default function Dashboard() {
  return (
    <main>
      <h1>Dashboard</h1>
      <Stats />
    </main>
  );
}
```

Because of request memoization (section 6), two components asking for the same URL do not cause two network calls.

### Using params and searchParams (Next 15)

In Next.js 15, `params` and `searchParams` are **Promises** and must be awaited:

```tsx
// app/blog/[slug]/page.tsx
type Props = {
  params: Promise<{ slug: string }>;
  searchParams: Promise<{ [key: string]: string | string[] | undefined }>;
};

export default async function BlogPost({ params, searchParams }: Props) {
  const { slug } = await params;
  const { preview } = await searchParams;

  const post = await fetch(`https://api.example.com/posts/${slug}`).then((r) => r.json());
  return <article>{preview ? "Preview: " : null}{post.title}</article>;
}
```

Reading `searchParams` makes the page **dynamic** (rendered per request). Reading only `params` combined with `generateStaticParams` keeps it static.

## 3. Async Components, Loading and Errors

An async component pauses rendering until its promise resolves. Next.js gives you two file conventions to handle that gracefully.

```tsx
// app/posts/loading.tsx
export default function Loading() {
  return <p>Loading posts...</p>;
}
```

`loading.tsx` wraps the page in a `<Suspense>` boundary automatically, so the user sees the fallback instantly while the server streams the rest.

```tsx
// app/posts/error.tsx
"use client";

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <div>
      <p>Something went wrong: {error.message}</p>
      <button onClick={reset}>Try again</button>
    </div>
  );
}
```

`error.tsx` must be a Client Component. For missing data call `notFound()` from `next/navigation`, which renders `not-found.tsx`.

```tsx
import { notFound } from "next/navigation";

export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const res = await fetch(`https://api.example.com/items/${id}`);
  if (res.status === 404) notFound();
  const item = await res.json();
  return <h1>{item.name}</h1>;
}
```

### Finer-grained loading with Suspense

`loading.tsx` covers the whole route segment. For a single slow widget use Suspense directly, so the rest of the page is not blocked:

```tsx
import { Suspense } from "react";
import { Stats } from "./Stats";
import { Feed } from "./Feed";

export default function Dashboard() {
  return (
    <>
      <h1>Dashboard</h1>
      <Suspense fallback={<p>Loading stats...</p>}>
        <Stats />
      </Suspense>
      <Suspense fallback={<p>Loading feed...</p>}>
        <Feed />
      </Suspense>
    </>
  );
}
```

Each boundary streams in independently as its data arrives.

## 4. Fetching Without fetch (Databases and ORMs)

Server Components can call your database directly. There is no API layer in the middle.

```tsx
// app/users/page.tsx
import { db } from "@/lib/db"; // Prisma, Drizzle, etc.

export default async function UsersPage() {
  const users = await db.user.findMany({ orderBy: { createdAt: "desc" }, take: 20 });
  return (
    <ul>
      {users.map((u) => (
        <li key={u.id}>{u.name}</li>
      ))}
    </ul>
  );
}
```

Important: Next.js can only cache and memoize **`fetch`** automatically. ORM calls are not patched. Consequences:

- No automatic request memoization. Wrap the function in React `cache()` (see below).
- No automatic Data Cache. Use `unstable_cache` or `use cache` (section 15).
- Reading cookies or headers elsewhere in the tree makes the route dynamic; otherwise the page may be statically rendered at build time and your query runs only once. To force fresh data use `export const dynamic = "force-dynamic"` or call `await connection()`.

### React cache() for memoizing non-fetch calls

```ts
// lib/data.ts
import { cache } from "react";
import { db } from "@/lib/db";

export const getUser = cache(async (id: string) => {
  return db.user.findUnique({ where: { id } });
});
```

Now `getUser("1")` called from the layout, the page and a nested component in the **same render pass** runs the query once.

### Keep server-only code off the client

```ts
import "server-only";
```

Add this at the top of data modules. If a Client Component accidentally imports it the build fails, which protects secrets.

## 5. Sequential vs Parallel Fetching

### Sequential (request waterfall)

```tsx
export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const artist = await getArtist(id);      // waits
  const albums = await getAlbums(id);      // starts only after artist finished
  return <Albums artist={artist} albums={albums} />;
}
```

Sequential fetching is right only when the second request **depends** on the first one (for example you need `artist.id` to request albums). Otherwise it is a waterfall that wastes time: total time = A + B.

### Parallel with Promise.all

```tsx
export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;

  const [artist, albums] = await Promise.all([getArtist(id), getAlbums(id)]);
  return <Albums artist={artist} albums={albums} />;
}
```

Total time is max(A, B). Downside: if one rejects, `Promise.all` rejects immediately. Use `Promise.allSettled` when partial results are acceptable.

### Parallel by starting promises early

```tsx
export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;

  const artistPromise = getArtist(id); // start, do not await
  const albumsPromise = getAlbums(id); // start, do not await

  const artist = await artistPromise;
  return (
    <>
      <h1>{artist.name}</h1>
      <Suspense fallback={<p>Loading albums...</p>}>
        <Albums promise={albumsPromise} />
      </Suspense>
    </>
  );
}

async function Albums({ promise }: { promise: Promise<Album[]> }) {
  const albums = await promise;
  return <ul>{albums.map((a) => <li key={a.id}>{a.title}</li>)}</ul>;
}
```

The heading renders as soon as the artist arrives, while albums stream later.

### Sequential on purpose, with streaming

When requests are dependent, put the dependent component under Suspense so only that part waits:

```tsx
export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const artist = await getArtist(id);
  return (
    <>
      <h1>{artist.name}</h1>
      <Suspense fallback={<p>Loading playlists...</p>}>
        <Playlists artistId={artist.id} />
      </Suspense>
    </>
  );
}
```

### Layouts and pages fetch in parallel

Next.js renders a layout and its page concurrently, so data fetched in a layout and in a page does not form a waterfall by itself. Waterfalls come from nesting `await` calls inside a single component chain (parent awaits, then renders child that awaits).

### Preload pattern

```ts
// lib/data.ts
import { cache } from "react";
import "server-only";

export const getItem = cache(async (id: string) => { /* ... */ });
export const preload = (id: string) => { void getItem(id); };
```

Call `preload(id)` early (for instance before an auth check) so the request is already in flight when the real `await getItem(id)` happens.

## 6. Request Memoization

React extends `fetch` so that **identical GET requests during one server render pass are deduplicated**.

```tsx
// Both components call the same URL; only one network request is made.
async function getUser() {
  const res = await fetch("https://api.example.com/me");
  return res.json();
}

async function Header() {
  const user = await getUser();
  return <p>{user.name}</p>;
}

async function Sidebar() {
  const user = await getUser();
  return <p>{user.email}</p>;
}
```

Key facts:

- Applies to `GET` (and `HEAD`) `fetch` calls with the same URL and options.
- Lives only for the duration of **one request** to your server. It is not shared between users or requests.
- Only works in the React component tree: Server Components, `generateMetadata`, `generateStaticParams`, layouts, pages. It does **not** apply to Route Handlers or Server Actions.
- Opt out with an `AbortController` signal if you really need two separate requests:

```ts
const { signal } = new AbortController();
fetch(url, { signal });
```

- For non-`fetch` data, use React `cache()` as shown above.

Request memoization is what lets you fetch where you need the data without prop drilling and without paying for duplicate calls.

## 7. The Four Caches at a Glance

| Cache | What it stores | Where | Lifetime | Purpose |
|---|---|---|---|---|
| Request Memoization | Return values of functions/fetch | Server (memory) | One request | Dedupe repeated calls in a render |
| Data Cache | Results of `fetch` (and `unstable_cache`) | Server (persistent) | Persists across requests and deployments until revalidated | Avoid hitting the data source |
| Full Route Cache | HTML and RSC payload of static routes | Server | Until revalidated or redeployed | Avoid re-rendering static routes |
| Router Cache | RSC payload of visited and prefetched segments | Browser (memory) | Session, or short time-based | Instant back and forward navigation |

Mental model: request comes in, Router Cache (browser) is checked first, then Full Route Cache (server), then the render runs and each `fetch` consults the Data Cache, with memoization deduping within the render.

## 8. The Data Cache and fetch Options

Next.js extends `fetch` with a `cache` option and a `next` option.

```ts
// Cache indefinitely (until revalidated)
fetch(url, { cache: "force-cache" });

// Never cache
fetch(url, { cache: "no-store" });

// Cache, but revalidate after 60 seconds
fetch(url, { next: { revalidate: 60 } });

// Cache with tags for on-demand invalidation
fetch(url, { next: { tags: ["posts"] } });

// Combine
fetch(url, { next: { revalidate: 3600, tags: ["posts", "post-42"] } });
```

How it works: when a `fetch` marked cacheable runs, Next.js looks in the Data Cache. A hit returns the stored response without calling the origin. A miss calls the origin and stores the result.

The Data Cache is **persistent** across requests and even across redeploys (on self-hosted it is in `.next/cache`; on Vercel it is managed). This is different from request memoization.

### What the Data Cache does not do

- It does not cache non-`fetch` calls.
- It does not cache `POST` requests by default (`POST` fetches are cached only when they are in a static context and not using cookies or authorization headers, but you should not rely on it).
- Using `cache: "no-store"` or `revalidate: 0` makes the route dynamic.

## 9. Next 15 Default Change: no-store vs force-cache

This is the most important behaviour change between versions.

| | Next.js 14 | Next.js 15 |
|---|---|---|
| `fetch` with no options | `force-cache` (cached) | **not cached** (same as `no-store` when no other caching signal is present) |
| `GET` Route Handlers | Cached by default | **Not cached** by default |
| Router Cache for page segments | 30 s dynamic, 5 min static | `staleTime` of **0** for Page segments |

So in Next.js 15:

```ts
await fetch("https://api.example.com/data");              // fresh on every request
await fetch("https://api.example.com/data", { cache: "force-cache" }); // cached
await fetch("https://api.example.com/data", { next: { revalidate: 60 } }); // cached, 60 s
```

To restore the old default for a whole route you can write:

```ts
// app/some/page.tsx
export const fetchCache = "default-cache";
```

Segment-level `fetchCache` options:

| Value | Effect |
|---|---|
| `auto` (default) | Normal behaviour described above |
| `default-cache` | `fetch` without options behaves as `force-cache` |
| `only-cache` | Every `fetch` must be cacheable, otherwise error |
| `force-cache` | All fetches become `force-cache` |
| `default-no-store` | `fetch` without options behaves as `no-store` |
| `only-no-store` | Every fetch must be uncached |
| `force-no-store` | All fetches become `no-store` |

Practical advice: **be explicit**. Write `cache: "force-cache"` or `next: { revalidate }` on every fetch that you want cached, and `cache: "no-store"` where freshness is critical. Do not rely on the defaults when reading code written for another version.

Next.js 15 caveat: a page with no dynamic API and all fetches uncached can still be statically prerendered at build time if nothing signals dynamic. Uncached `fetch` calls are executed at build for static pages, and the result is baked in. If you want truly per-request data, signal it with `cache: "no-store"` in the fetch, `export const dynamic = "force-dynamic"`, or use a dynamic API (`cookies`, `headers`, `searchParams`, `connection`).

## 10. Time-Based Revalidation and ISR

**Incremental Static Regeneration (ISR)** lets static pages update after build without a full redeploy.

### Per fetch

```tsx
// app/products/page.tsx
export default async function Products() {
  const res = await fetch("https://api.example.com/products", {
    next: { revalidate: 60 },
  });
  const products: { id: number; name: string }[] = await res.json();
  return <ul>{products.map((p) => <li key={p.id}>{p.name}</li>)}</ul>;
}
```

### Per route segment

```tsx
export const revalidate = 60; // seconds; applies to the whole page, layout or route
```

### Stale-while-revalidate flow

1. First visit after build: the cached static page is served.
2. After 60 seconds the entry is **stale** but is still served instantly.
3. That first stale request triggers a background regeneration.
4. Once the new version is ready the cache is replaced; the next visitor gets fresh content.
5. If regeneration fails, the last good page keeps being served.

When one route has several `fetch` calls with different `revalidate` values, the **lowest** value wins for the route.

### ISR with dynamic routes

```tsx
// app/blog/[slug]/page.tsx
export const revalidate = 3600;
export const dynamicParams = true; // default: unknown slugs rendered on demand then cached

export async function generateStaticParams() {
  const posts: { slug: string }[] = await fetch("https://api.example.com/posts").then((r) => r.json());
  return posts.map((p) => ({ slug: p.slug }));
}

export default async function Post({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const post = await fetch(`https://api.example.com/posts/${slug}`).then((r) => r.json());
  return <article><h1>{post.title}</h1></article>;
}
```

- `generateStaticParams` pre-builds known pages at build time.
- `dynamicParams = true` allows new slugs on first request (generated, then cached like ISR).
- `dynamicParams = false` returns 404 for slugs not listed.

ISR needs a server that can run Next.js (Node server, Vercel, containers). It does not work with `output: "export"`.

## 11. On-Demand Revalidation: revalidatePath and revalidateTag

Time is a blunt tool. Usually you want to refresh data **right after something changes**.

### revalidatePath

```ts
import { revalidatePath } from "next/cache";

revalidatePath("/blog");                 // one specific URL
revalidatePath("/blog/[slug]", "page");  // every page matching the dynamic route
revalidatePath("/blog", "layout");       // that layout and everything beneath it
revalidatePath("/", "layout");           // the whole app (use sparingly)
```

### revalidateTag

First tag the fetch calls:

```ts
const posts = await fetch("https://api.example.com/posts", {
  next: { tags: ["posts"] },
}).then((r) => r.json());
```

Then invalidate in a Server Action or Route Handler:

```ts
"use server";

import { revalidateTag } from "next/cache";

export async function publishPost(formData: FormData) {
  await savePost(formData);
  revalidateTag("posts");
}
```

Everything tagged `posts` in the Data Cache is marked stale and refetched on the next request. Tag strings are limited to 256 characters.

### In a Route Handler (webhook)

```ts
// app/api/revalidate/route.ts
import { revalidateTag } from "next/cache";
import { NextRequest, NextResponse } from "next/server";

export async function POST(req: NextRequest) {
  const secret = req.headers.get("x-revalidate-secret");
  if (secret !== process.env.REVALIDATE_SECRET) {
    return NextResponse.json({ message: "Unauthorized" }, { status: 401 });
  }
  const { tag } = await req.json();
  revalidateTag(tag);
  return NextResponse.json({ revalidated: true, now: Date.now() });
}
```

### Which to choose

| Situation | Use |
|---|---|
| You know the page URL affected | `revalidatePath` |
| Many pages share the same data | `revalidateTag` |
| Data changes on a schedule | `revalidate: n` |
| After a mutation the user should see changes immediately | revalidate then optionally `redirect` |

### What revalidation also does

Calling `revalidatePath` or `revalidateTag` from a **Server Action** also clears the client Router Cache for the affected routes, so the user sees the update without a manual refresh. Called from a Route Handler it invalidates the server side caches; the browser's Router Cache refreshes on its own schedule.

### Tag-based revalidation is a Data Cache feature

`revalidatePath` purges both the Data Cache entries used by that route and the Full Route Cache for it. `revalidateTag` purges the tagged Data Cache entries and any routes depending on them.

### updateTag and refresh note

Newer releases (15.x canary and 16) introduce additional APIs such as `updateTag` (immediate read-your-own-writes inside Server Actions) and a changed signature for `revalidateTag` with a cache life profile. In plain Next.js 15 stable, `revalidateTag(tag)` with one argument is what you use. Check your exact version's docs before using the newer forms.

## 12. Full Route Cache

At **build time**, Next.js renders every static route and stores two things on the server:

1. The **HTML** (for the fast first paint).
2. The **RSC Payload** (the serialized React Server Component tree, used for client navigation and hydration).

A route is cached in the Full Route Cache only if it is **static**. It becomes dynamic (and is rendered per request, not stored) when it uses:

- Dynamic APIs: `cookies()`, `headers()`, `searchParams`, `connection()`, `draftMode()`
- `cache: "no-store"` or `revalidate: 0` on a fetch
- `export const dynamic = "force-dynamic"`
- A Route Handler using the `Request` object (non-GET, or reading the request)

Invalidation:

- Revalidating the Data Cache (time or on-demand) invalidates the Full Route Cache entries that depend on it, so the route is re-rendered.
- A redeploy clears the Full Route Cache. (The Data Cache survives redeploys.)

Opting out: use a dynamic API, `dynamic = "force-dynamic"`, or make every fetch uncached.

## 13. Router Cache (Client Side)

The browser keeps an in-memory cache of RSC payloads, split by route segment (layouts, pages, loading states).

- **Prefetching**: `<Link>` prefetches routes when they enter the viewport. For static routes the full route is prefetched; for dynamic routes only down to the nearest `loading.tsx` (shared layout part).
- **Reuse**: back and forward navigation and revisits reuse cached payloads for instant transitions. Layouts are kept and not refetched on navigation between sibling pages (partial rendering).

### Next 15 defaults

| Segment type | Next 14 | Next 15 |
|---|---|---|
| Page segments | 30 s (dynamic) / 5 min (static) | **0 seconds** (always refetched on navigation, except back/forward which still restore) |
| Layouts and loading states | cached | still cached (reused for shared layouts) |
| Back and forward | restore from cache | restore from cache |

You can opt back into client caching:

```ts
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  experimental: {
    staleTimes: {
      dynamic: 30, // seconds
      static: 180,
    },
  },
};

export default nextConfig;
```

### Invalidating the Router Cache

- A Server Action that calls `revalidatePath` / `revalidateTag`, or sets/deletes a cookie, clears it.
- `router.refresh()` from `useRouter` refetches the current route from the server and keeps client state.
- `<Link prefetch={false}>` disables prefetching.

```tsx
"use client";
import { useRouter } from "next/navigation";

export function RefreshButton() {
  const router = useRouter();
  return <button onClick={() => router.refresh()}>Refresh data</button>;
}
```

## 14. Route Segment Config

Exports you can add to `page.tsx`, `layout.tsx` or `route.ts`:

```ts
export const dynamic = "auto";        // "auto" | "force-dynamic" | "error" | "force-static"
export const revalidate = false;      // false | 0 | number (seconds)
export const fetchCache = "auto";     // see section 9
export const runtime = "nodejs";      // "nodejs" | "edge"
export const preferredRegion = "auto";
export const maxDuration = 30;        // seconds, platform dependent
export const dynamicParams = true;
```

`dynamic` values:

- `auto`: let Next.js decide (static where possible).
- `force-dynamic`: render at request time, equivalent to `no-store` for every fetch and `revalidate = 0`.
- `force-static`: force static; `cookies()` and `headers()` return empty values.
- `error`: build fails if the route would become dynamic. Useful as a guard.

Note: these are static analysis exports, so values must be literals (not computed expressions).

## 15. unstable_cache and the use cache Directive

### Caching non-fetch work with unstable_cache

```ts
// lib/queries.ts
import { unstable_cache } from "next/cache";
import { db } from "@/lib/db";

export const getCachedPosts = unstable_cache(
  async (authorId: string) => db.post.findMany({ where: { authorId } }),
  ["posts-by-author"],                      // extra cache key parts
  { revalidate: 300, tags: ["posts"] }      // options
);
```

- Arguments are part of the key automatically.
- Tags work with `revalidateTag` exactly like fetch tags.
- You cannot read `cookies()` or `headers()` inside the cached function; read them outside and pass values in as arguments.
- Despite the name it is usable in production for Next 15; it is a candidate to be replaced by `use cache`.

### The use cache directive (experimental)

Next.js is moving toward an explicit, opt-in caching model. The `"use cache"` directive is available behind an experimental flag in Next.js 15 canary builds (and is the direction taken by later versions):

```ts
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  experimental: {
    dynamicIO: true, // enables "use cache" in 15.x canary; flag names changed in later versions
  },
};

export default nextConfig;
```

```tsx
import { unstable_cacheLife as cacheLife, unstable_cacheTag as cacheTag } from "next/cache";

export async function getProducts() {
  "use cache";
  cacheLife("hours");
  cacheTag("products");
  return db.product.findMany();
}
```

Ideas to remember:

- You mark a function, a component or a whole file with `"use cache"`; its result is cached and arguments are part of the key.
- `cacheLife` sets how long (profiles like `seconds`, `minutes`, `hours`, `days`, or custom).
- `cacheTag` attaches tags for `revalidateTag`.
- With this model **nothing is cached unless you ask for it**, which fixes the surprises of the older implicit model.
- Treat it as experimental when targeting stable Next.js 15; APIs and flag names have shifted between releases.

## 16. Client-Side Fetching: SWR and TanStack Query

Use client fetching when the data is user-specific and live, changes frequently while the page is open, depends on client-only state, or needs polling, infinite scroll or optimistic UI.

### Plain useEffect (works but is limited)

```tsx
"use client";
import { useEffect, useState } from "react";

export function Clock() {
  const [data, setData] = useState<{ time: string } | null>(null);
  useEffect(() => {
    fetch("/api/time").then((r) => r.json()).then(setData);
  }, []);
  return <p>{data?.time ?? "..."}</p>;
}
```

It lacks caching, deduping, retries, race-condition protection and revalidation on focus. Prefer a library.

### SWR

```tsx
"use client";
import useSWR from "swr";

const fetcher = (url: string) => fetch(url).then((r) => {
  if (!r.ok) throw new Error("Request failed");
  return r.json();
});

export function Profile() {
  const { data, error, isLoading, mutate } = useSWR<{ name: string }>("/api/profile", fetcher, {
    refreshInterval: 10_000,
    revalidateOnFocus: true,
  });

  if (isLoading) return <p>Loading...</p>;
  if (error) return <p>Error</p>;
  return (
    <div>
      <p>{data?.name}</p>
      <button onClick={() => mutate()}>Reload</button>
    </div>
  );
}
```

SWR means stale-while-revalidate: show cached data immediately, then revalidate. It is made by the Next.js team and is small.

### TanStack Query

Install: `npm i @tanstack/react-query`. Create a provider (a Client Component):

```tsx
// app/providers.tsx
"use client";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { useState } from "react";

export function Providers({ children }: { children: React.ReactNode }) {
  const [client] = useState(() => new QueryClient({
    defaultOptions: { queries: { staleTime: 60_000 } },
  }));
  return <QueryClientProvider client={client}>{children}</QueryClientProvider>;
}
```

```tsx
// app/layout.tsx
import { Providers } from "./providers";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body><Providers>{children}</Providers></body>
    </html>
  );
}
```

```tsx
"use client";
import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query";

type Todo = { id: number; title: string };

export function Todos() {
  const qc = useQueryClient();
  const { data, isPending, error } = useQuery<Todo[]>({
    queryKey: ["todos"],
    queryFn: () => fetch("/api/todos").then((r) => r.json()),
  });

  const add = useMutation({
    mutationFn: (title: string) =>
      fetch("/api/todos", { method: "POST", body: JSON.stringify({ title }) }),
    onSuccess: () => qc.invalidateQueries({ queryKey: ["todos"] }),
  });

  if (isPending) return <p>Loading...</p>;
  if (error) return <p>Error</p>;
  return (
    <>
      <ul>{data.map((t) => <li key={t.id}>{t.title}</li>)}</ul>
      <button onClick={() => add.mutate("New todo")}>Add</button>
    </>
  );
}
```

### Prefetching on the server and hydrating TanStack Query

```tsx
// app/todos/page.tsx (Server Component)
import { dehydrate, HydrationBoundary, QueryClient } from "@tanstack/react-query";
import { Todos } from "./Todos";

export default async function Page() {
  const qc = new QueryClient();
  await qc.prefetchQuery({
    queryKey: ["todos"],
    queryFn: () => fetch("https://api.example.com/todos").then((r) => r.json()),
  });
  return (
    <HydrationBoundary state={dehydrate(qc)}>
      <Todos />
    </HydrationBoundary>
  );
}
```

The first paint already contains data, and the client library takes over for refetching and mutations.

### SWR vs TanStack Query

| | SWR | TanStack Query |
|---|---|---|
| Size | Smaller | Larger, more features |
| Mutations | Basic `useSWRMutation` | First-class `useMutation` |
| Devtools | Community | Official devtools |
| Infinite and paginated | `useSWRInfinite` | `useInfiniteQuery` |
| Best for | Simple reads, quick start | Complex apps |

### The React 19 use() hook

You can start a promise on the server and pass it to a Client Component, which unwraps it with `use()`:

```tsx
// Server Component
import { Suspense } from "react";
import { Posts } from "./Posts";

export default function Page() {
  const postsPromise = getPosts(); // not awaited
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Posts promise={postsPromise} />
    </Suspense>
  );
}
```

```tsx
// Posts.tsx
"use client";
import { use } from "react";

export function Posts({ promise }: { promise: Promise<{ id: number; title: string }[]> }) {
  const posts = use(promise);
  return <ul>{posts.map((p) => <li key={p.id}>{p.title}</li>)}</ul>;
}
```

## 17. Passing Server Data to Client Components

- Props from server to client must be **serializable**: strings, numbers, booleans, plain objects, arrays, Dates, Maps, Sets, Promises, and React elements. Functions (except Server Actions) and class instances are not allowed.
- Do not pass the whole database row if it contains secrets. Select only what the UI needs (a data access layer with DTOs is a good pattern).
- Use the React taint APIs (`experimental_taintObjectReference`) if you want a hard guard, as an additional safety net.

```tsx
// Server
const user = await getUser();
return <ProfileCard name={user.name} avatar={user.avatarUrl} />; // not the full user
```

## 18. Common Pitfalls and Debugging

| Symptom | Likely cause | Fix |
|---|---|---|
| Data never updates in production | Static page prerendered at build time | Use `revalidate`, tags, or `dynamic = "force-dynamic"` |
| Stale data after mutation | Forgot to revalidate | Call `revalidatePath` or `revalidateTag` in the action |
| Page is slow, requests in sequence | Waterfall | `Promise.all` or Suspense per component |
| ORM query runs once at build | Static rendering, no `fetch` | `connection()`, `force-dynamic`, or a dynamic API |
| Duplicate requests | Different URLs or options | Normalize params; use React `cache()` |
| Works in dev, differs in prod | Dev disables many caches | Test with `next build && next start` |
| `fetch` fails at build | API not reachable at build | Make the page dynamic or handle the error |

Debugging aid: in `next.config.ts` enable fetch logging:

```ts
const nextConfig: NextConfig = {
  logging: { fetches: { fullUrl: true } },
};
```

It prints each fetch with `HIT`/`MISS`/`SKIP` cache status in the dev server terminal.

Remember: `next dev` behaves differently from production. Always check caching behaviour with `npm run build && npm start`.

## Quick Cheat Sheet

```ts
// Fetch options
fetch(url)                                   // Next 15: not cached
fetch(url, { cache: "force-cache" })         // cached until revalidated
fetch(url, { cache: "no-store" })            // dynamic, never cached
fetch(url, { next: { revalidate: 60 } })     // ISR style, 60 s
fetch(url, { next: { tags: ["a"] } })        // taggable

// Revalidation
revalidatePath("/blog");  revalidatePath("/blog/[slug]", "page");  revalidatePath("/", "layout");
revalidateTag("posts");

// Segment config
export const revalidate = 60;
export const dynamic = "force-dynamic";      // or "force-static" | "error" | "auto"
export const fetchCache = "default-cache";
export const dynamicParams = true;

// Parallel
const [a, b] = await Promise.all([getA(), getB()]);

// Memoize non-fetch
export const getUser = cache(async (id: string) => db.user.find(id));

// Cache non-fetch persistently
unstable_cache(fn, ["key"], { revalidate: 300, tags: ["t"] });
```

| Cache | Scope | Cleared by |
|---|---|---|
| Request Memoization | One render | End of request |
| Data Cache | Server, persistent | revalidate, tags, path, no-store |
| Full Route Cache | Server, static routes | Revalidation, redeploy |
| Router Cache | Browser | `router.refresh()`, Server Action revalidation, staleTime |

Defaults in Next 15: fetch uncached, GET handlers uncached, Router Cache page `staleTime` 0.

## Practice Questions

**1. Why can a Server Component be declared `async` and what does it replace from the Pages Router?**

<details>
<summary>Answer</summary>

Server Components run only on the server and React can await promises while rendering them, so you can `await fetch(...)` or a DB call directly. This replaces `getServerSideProps`, `getStaticProps` and `getInitialProps`.
</details>

**2. Two components both call `fetch("https://api.example.com/me")` in the same render. How many network calls are made, and which cache is responsible?**

<details>
<summary>Answer</summary>

One. Request Memoization deduplicates identical GET fetches during a single server render pass.
</details>

**3. How would you fetch an artist and their albums in parallel, and when is sequential fetching correct?**

<details>
<summary>Answer</summary>

Use `Promise.all([getArtist(id), getAlbums(id)])` or start both promises before awaiting. Sequential is correct only when the second request needs data from the first. Even then, wrap the dependent part in Suspense so it streams.
</details>

**4. What changed about the default `fetch` caching between Next.js 14 and 15?**

<details>
<summary>Answer</summary>

In 14, fetch defaulted to `force-cache`. In 15, a fetch with no cache option is not cached. The same shift applies to GET Route Handlers, and to the Router Cache where page segments now have `staleTime` 0. Be explicit with `cache` or `next.revalidate`.
</details>

**5. Explain the difference between the Data Cache and the Full Route Cache.**

<details>
<summary>Answer</summary>

The Data Cache stores individual `fetch` responses (the data) and persists across requests and deploys. The Full Route Cache stores the rendered HTML and RSC payload of static routes and is cleared on redeploy or when its dependent data is revalidated.
</details>

**6. A product page uses `next: { revalidate: 60 }`. Describe what a visitor sees 90 seconds after the last regeneration.**

<details>
<summary>Answer</summary>

The stale cached page is served immediately and a background regeneration starts. Once it finishes the cache is replaced, and later visitors see the new version. This is stale-while-revalidate ISR.
</details>

**7. When would you choose `revalidateTag` over `revalidatePath`?**

<details>
<summary>Answer</summary>

When the same data appears on many pages or when you do not know every affected URL. Tag the fetches (or `unstable_cache` entries) and invalidate the tag once. Use `revalidatePath` when you know the specific page or layout.
</details>

**8. Why might a Prisma query inside a page run only at build time, and how do you fix it?**

<details>
<summary>Answer</summary>

ORM calls are not instrumented by Next.js, so nothing marks the page dynamic and it is statically prerendered. Fix with `export const dynamic = "force-dynamic"`, `await connection()`, a dynamic API such as `cookies()`, or caching with `unstable_cache` plus revalidation as intended.
</details>

**9. How do you clear the client Router Cache after a mutation?**

<details>
<summary>Answer</summary>

Call `revalidatePath` or `revalidateTag` (or set or delete cookies) inside a Server Action, or call `router.refresh()` on the client.
</details>

**10. When should you use SWR or TanStack Query instead of fetching in a Server Component?**

<details>
<summary>Answer</summary>

When data is user-interactive or live: polling, refetch on focus, infinite scroll, client-side filters, optimistic updates, or data that depends on client-only state. For initial SEO-relevant content, prefer server fetching, and you can combine both by prefetching on the server and hydrating with `HydrationBoundary`.
</details>
