# Next.js Routing

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [File-System Routing Basics](#1-file-system-routing-basics)
2. [Nested Routes](#2-nested-routes)
3. [Dynamic Segments](#3-dynamic-segments)
4. [params and searchParams Are Promises in Next.js 15](#4-params-and-searchparams-are-promises-in-nextjs-15)
5. [Catch-All Segments](#5-catch-all-segments)
6. [Optional Catch-All Segments](#6-optional-catch-all-segments)
7. [Route Matching Priority](#7-route-matching-priority)
8. [Route Groups](#8-route-groups)
9. [generateStaticParams](#9-generatestaticparams)
10. [Typing Params](#10-typing-params)
11. [Parallel Routes](#11-parallel-routes)
12. [Intercepting Routes](#12-intercepting-routes)
13. [Modal Pattern with Parallel and Intercepting Routes](#13-modal-pattern-with-parallel-and-intercepting-routes)
14. [Route Handlers in the Route Tree](#14-route-handlers-in-the-route-tree)
15. [Redirects and Rewrites in Configuration](#15-redirects-and-rewrites-in-configuration)
16. [Linking to Dynamic Routes](#16-linking-to-dynamic-routes)
17. [Route Segment Config](#17-route-segment-config)
18. [Common Mistakes](#18-common-mistakes)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. File-System Routing Basics

In the App Router, **the folder structure is the route table**. A route exists when a folder contains `page.tsx`.

```
app/
├── page.tsx                  /
├── about/
│   └── page.tsx              /about
└── contact/
    └── page.tsx              /contact
```

```tsx
// app/about/page.tsx
export default function About() {
  return <h1>About us</h1>;
}
```

Visit `http://localhost:3000/about` and the component renders. No router configuration, no imports, no registration.

Steps to add any new page:

1. Create a folder named after the URL segment.
2. Add `page.tsx` that default-exports a component.
3. Done.

Trailing slashes are not significant by default: `/about/` redirects to `/about` (configurable with `trailingSlash` in `next.config`).

---

## 2. Nested Routes

Nest folders to nest URL segments. Each folder is one **segment**.

```
app/
└── dashboard/
    ├── page.tsx                      /dashboard
    ├── settings/
    │   ├── page.tsx                  /dashboard/settings
    │   └── profile/
    │       └── page.tsx              /dashboard/settings/profile
    └── analytics/
        └── page.tsx                  /dashboard/analytics
```

Terminology:

- **Segment**: one part of the URL path (`dashboard`, `settings`).
- **Leaf segment**: the last segment, usually containing `page.tsx`.
- **Root segment**: `app/` itself.

Each segment can have its own `layout.tsx`, `loading.tsx`, `error.tsx` and `not-found.tsx`, and they compose from the root down (see `03-nextjs-layouts-templates-and-navigation.md`).

An intermediate folder without `page.tsx` is not itself a URL:

```
app/dashboard/settings/page.tsx   exists
app/dashboard/page.tsx            missing  ->  /dashboard returns 404
```

---

## 3. Dynamic Segments

When you do not know segment names ahead of time (a blog slug, a user id), wrap the folder name in **square brackets**: `[slug]`.

```
app/
└── blog/
    └── [slug]/
        └── page.tsx          /blog/hello, /blog/anything-else
```

```tsx
// app/blog/[slug]/page.tsx
export default async function BlogPost({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;
  return <h1>Post: {slug}</h1>;
}
```

| URL | `params` |
| --- | --- |
| `/blog/hello` | `{ slug: "hello" }` |
| `/blog/2025-roadmap` | `{ slug: "2025-roadmap" }` |
| `/blog` | no match (needs its own `page.tsx`) |
| `/blog/a/b` | no match (only one segment captured) |

### Multiple dynamic segments

```
app/shop/[category]/[productId]/page.tsx
```

```tsx
export default async function Product({
  params,
}: {
  params: Promise<{ category: string; productId: string }>;
}) {
  const { category, productId } = await params;
  return (
    <p>
      {category} / {productId}
    </p>
  );
}
```

`/shop/shoes/42` gives `{ category: "shoes", productId: "42" }`.

### Values are always strings

A segment value is always a `string`. Convert when needed:

```tsx
const id = Number((await params).id);
if (Number.isNaN(id)) notFound();
```

### URL decoding

Special characters arrive percent-encoded. For `/blog/caf%C3%A9`, `params.slug` is `"caf%C3%A9"`. Use `decodeURIComponent` if you need the decoded form.

### Dynamic segments in layouts

A layout receives the params for its own segment and parents:

```tsx
// app/shop/[category]/layout.tsx
export default async function CategoryLayout({
  children,
  params,
}: {
  children: React.ReactNode;
  params: Promise<{ category: string }>;
}) {
  const { category } = await params;
  return (
    <section>
      <h2>Category: {category}</h2>
      {children}
    </section>
  );
}
```

### Client Components

A Client Component cannot be async, so it cannot `await params`. Either read params in a Server Component and pass them down as props, or use the `useParams` hook:

```tsx
"use client";

import { useParams } from "next/navigation";

export default function ProductBadge() {
  const params = useParams<{ category: string; productId: string }>();
  return <span>{params.productId}</span>;
}
```

React 19's `use()` can also unwrap the params Promise in a Client Component:

```tsx
"use client";

import { use } from "react";

export default function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = use(params);
  return <p>{id}</p>;
}
```

---

## 4. params and searchParams Are Promises in Next.js 15

This is the most visible breaking change in Next.js 15. In 14, `params` and `searchParams` were plain objects. In 15 they are **Promises** so Next.js can start rendering before request data is known.

```tsx
// Next.js 14 (synchronous) - still works in 15 with a warning, removed later
export default function Page({ params }: { params: { id: string } }) {
  return <p>{params.id}</p>;
}

// Next.js 15 (asynchronous) - the correct form
export default async function Page({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  return <p>{id}</p>;
}
```

### searchParams

`searchParams` holds the query string. Using it makes the page **dynamic** (rendered per request), since query strings are unknown at build time.

```tsx
// app/products/page.tsx   ->  /products?category=shoes&sort=price&tag=a&tag=b
export default async function Products({
  searchParams,
}: {
  searchParams: Promise<{ [key: string]: string | string[] | undefined }>;
}) {
  const { category, sort, tag } = await searchParams;
  // category: "shoes"   sort: "price"   tag: ["a", "b"]
  return (
    <pre>{JSON.stringify({ category, sort, tag }, null, 2)}</pre>
  );
}
```

Points to remember:

- A repeated key becomes an **array**; a single key is a `string`; a missing key is `undefined`.
- `searchParams` is available in `page.tsx` only (not layouts).
- Because using it opts into dynamic rendering, a route like `/docs/[[...parts]]` that reads `searchParams` shows as `ƒ` (dynamic) in the build table. This was verified in a real `next build`.

### Both together

```tsx
export default async function Page({
  params,
  searchParams,
}: {
  params: Promise<{ slug: string }>;
  searchParams: Promise<{ q?: string }>;
}) {
  const [{ slug }, { q }] = await Promise.all([params, searchParams]);
  return (
    <p>
      {slug} - {q}
    </p>
  );
}
```

### Migrating with a codemod

```bash
npx @next/codemod@latest next-async-request-api .
```

### Related async APIs

`cookies()`, `headers()` and `draftMode()` from `next/headers` are asynchronous in 15 as well:

```tsx
import { cookies, headers } from "next/headers";

export default async function Page() {
  const cookieStore = await cookies();
  const headerList = await headers();
  return <p>{cookieStore.get("token")?.value} {headerList.get("user-agent")}</p>;
}
```

### Why the change?

When request data is a Promise, Next.js can prerender the static parts of a route while waiting for request-specific data. It is a foundation for Partial Prerendering and caching improvements.

---

## 5. Catch-All Segments

A **catch-all** segment matches one or more segments. Prefix the name with three dots: `[...slug]`.

```
app/
└── docs/
    └── [...slug]/
        └── page.tsx
```

```tsx
// app/docs/[...slug]/page.tsx
export default async function Docs({
  params,
}: {
  params: Promise<{ slug: string[] }>;
}) {
  const { slug } = await params;
  return <p>Path: {slug.join(" / ")}</p>;
}
```

| URL | `params.slug` |
| --- | --- |
| `/docs/intro` | `["intro"]` |
| `/docs/guide/setup` | `["guide", "setup"]` |
| `/docs/a/b/c` | `["a", "b", "c"]` |
| `/docs` | **no match** (404) |

The value is **always an array** of strings.

Typical uses: documentation trees, CMS paths, file browsers, proxies.

### Looking up content by path

```tsx
import { notFound } from "next/navigation";

const pages: Record<string, string> = {
  "guide/setup": "Setup instructions",
  "guide/usage": "How to use it",
};

export default async function Docs({
  params,
}: {
  params: Promise<{ slug: string[] }>;
}) {
  const { slug } = await params;
  const content = pages[slug.join("/")];
  if (!content) notFound();
  return <article>{content}</article>;
}
```

---

## 6. Optional Catch-All Segments

Double the brackets to make the catch-all **optional**: `[[...slug]]`. It also matches the route **without** any segment.

```
app/
└── docs/
    └── [[...slug]]/
        └── page.tsx
```

| URL | `params.slug` |
| --- | --- |
| `/docs` | `undefined` |
| `/docs/intro` | `["intro"]` |
| `/docs/a/b` | `["a", "b"]` |

```tsx
export default async function Docs({
  params,
}: {
  params: Promise<{ slug?: string[] }>;
}) {
  const { slug } = await params;

  if (!slug) return <h1>Docs home</h1>;
  return <h1>Docs: {slug.join("/")}</h1>;
}
```

Type it as `slug?: string[]`, because it is `undefined` when absent.

### Catch-all vs optional catch-all

| Feature | `[...slug]` | `[[...slug]]` |
| --- | --- | --- |
| Matches `/docs` | No | Yes (`slug` undefined) |
| Matches `/docs/a` | Yes | Yes |
| Value type | `string[]` | `string[] \| undefined` |
| Needs a separate `docs/page.tsx` for the index | Yes | No |

### Constraint

A catch-all must be the **last** segment. `app/[...slug]/edit/page.tsx` is invalid.

---

## 7. Route Matching Priority

When multiple routes could match a URL, Next.js uses the **most specific** one:

1. Static segments (`/blog/new`)
2. Dynamic segments (`/blog/[slug]`)
3. Catch-all segments (`/blog/[...rest]`)
4. Optional catch-all (`/blog/[[...rest]]`)

```
app/blog/new/page.tsx           /blog/new      matches this one
app/blog/[slug]/page.tsx        /blog/hello    matches this one
app/blog/[...rest]/page.tsx     /blog/a/b/c    matches this one
```

Notes:

- You cannot have two different dynamic names at the same level: `[id]` and `[slug]` as siblings are an error. Pick one name.
- Do not mix a required catch-all and an optional catch-all at the same level.
- Static paths always win over dynamic ones, so special pages like `/blog/new` need no extra configuration.

---

## 8. Route Groups

A folder name in **parentheses** `(name)` is a **route group**: it organizes the file system without adding a segment to the URL.

```
app/
├── (marketing)/
│   ├── layout.tsx            marketing layout
│   ├── about/page.tsx        /about
│   └── pricing/page.tsx      /pricing
├── (shop)/
│   ├── layout.tsx            shop layout
│   ├── cart/page.tsx         /cart
│   └── checkout/page.tsx     /checkout
└── layout.tsx                shared root layout
```

Build output from a real project containing `app/(shop)/cart/page.tsx`:

```
├ ○ /cart
```

The `(shop)` part is absent from the URL.

### Uses

1. **Different layouts for different sections** while sharing the same URL level.
2. **Organizing by team or feature** without affecting URLs.
3. **Multiple root layouts**: remove the top-level `layout.tsx` and give each group its own `<html>` and `<body>`.
4. **Opting specific routes into a layout** while leaving siblings out.

### Multiple root layouts

```
app/
├── (marketing)/
│   ├── layout.tsx        <html><body> ...marketing nav...
│   └── page.tsx          /
└── (app)/
    ├── layout.tsx        <html><body> ...app shell...
    └── dashboard/
        └── page.tsx      /dashboard
```

Navigating between two different root layouts triggers a **full page load** instead of a client-side transition. There must be no `app/layout.tsx` when each group defines its own.

### Conflicts

Two groups must not resolve to the same URL:

```
app/(a)/about/page.tsx
app/(b)/about/page.tsx      error: both resolve to /about
```

A top-level `app/page.tsx` also cannot coexist with `app/(group)/page.tsx`.

### Route group with loading

Groups can scope `loading.tsx` to some routes only:

```
app/dashboard/
├── (overview)/
│   ├── loading.tsx       applies only to the overview page
│   └── page.tsx          /dashboard
└── customers/
    └── page.tsx          /dashboard/customers (no loading skeleton from the group)
```

This is a well-known trick: a `loading.tsx` placed directly in `dashboard/` would also cover `customers`, but inside a group it covers only the group's pages.

---

## 9. generateStaticParams

By default a dynamic route is rendered on demand. `generateStaticParams` tells Next.js which param values to **pre-render at build time**, producing static HTML for each (SSG).

```tsx
// app/blog/[slug]/page.tsx
export async function generateStaticParams() {
  return [{ slug: "a" }, { slug: "b" }];
}

export default async function Post({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;
  return <h1>{slug}</h1>;
}
```

Real build output with this exact code:

```
├ ● /blog/[slug]                           130 B         103 kB
├   ├ /blog/a
├   └ /blog/b
```

The `●` means SSG with `generateStaticParams`, and the two listed paths were generated.

### Fetching the list from data

```tsx
type Post = { slug: string };

export async function generateStaticParams() {
  const posts: Post[] = await fetch("https://example.com/api/posts").then((r) =>
    r.json()
  );
  return posts.map((post) => ({ slug: post.slug }));
}
```

`fetch` calls inside `generateStaticParams` are automatically memoized with the same calls in the page.

### Multiple dynamic segments

Return every combination, or build children from parents:

```tsx
// app/shop/[category]/[productId]/page.tsx
export async function generateStaticParams() {
  return [
    { category: "shoes", productId: "1" },
    { category: "shoes", productId: "2" },
    { category: "hats", productId: "9" },
  ];
}
```

Top-down generation with a parent route's `generateStaticParams`:

```tsx
// app/shop/[category]/layout.tsx
export async function generateStaticParams() {
  return [{ category: "shoes" }, { category: "hats" }];
}

// app/shop/[category]/[productId]/page.tsx
export async function generateStaticParams({
  params,
}: {
  params: { category: string };
}) {
  const products = await getProducts(params.category);
  return products.map((p) => ({ productId: p.id }));
}
```

### Catch-all

For `[...slug]` return arrays:

```tsx
export function generateStaticParams() {
  return [{ slug: ["a", "b"] }, { slug: ["a", "c"] }];
}
```

### What about params that were not generated?

Controlled by `dynamicParams`:

```tsx
export const dynamicParams = true;   // default: unknown params render on demand, then cached
// export const dynamicParams = false; // unknown params return 404
```

| `dynamicParams` | Unlisted param behavior |
| --- | --- |
| `true` (default) | Rendered on first request, then cached (ISR-like) |
| `false` | 404 |

### Static params plus revalidation

```tsx
export const revalidate = 3600; // regenerate generated pages at most hourly
```

### Notes

- Using `generateStaticParams` with `output: "export"` (static export) is required for dynamic routes, since there is no server.
- Reading `cookies()` or `headers()` in the page makes it dynamic and defeats static generation.
- A page that reads `searchParams` cannot be statically generated; it becomes dynamic.

---

## 10. Typing Params

### Per-page inline typing

```tsx
type Props = { params: Promise<{ id: string }> };

export default async function Page({ params }: Props) {
  const { id } = await params;
  return <p>{id}</p>;
}
```

### Reusable helper type

```ts
// src/types/next.ts
export type PageProps<
  P extends Record<string, string | string[] | undefined> = {},
  S extends Record<string, string | string[] | undefined> = {}
> = {
  params: Promise<P>;
  searchParams: Promise<S>;
};
```

```tsx
import type { PageProps } from "@/types/next";

export default async function Page({
  params,
  searchParams,
}: PageProps<{ slug: string }, { page?: string }>) {
  const { slug } = await params;
  const { page = "1" } = await searchParams;
  return <p>{slug} page {page}</p>;
}
```

### Generated route types

With `typedRoutes: true` in `next.config.ts`, `Link href` values are type-checked against real routes. Newer Next.js versions also expose globally available `PageProps<"/blog/[slug]">` and `LayoutProps<"/">` helpers produced by `next typegen` (16.x). In 15, write the types yourself as above.

### Validating params at runtime

Params are user input. Validate them:

```tsx
import { z } from "zod";
import { notFound } from "next/navigation";

const schema = z.object({ id: z.coerce.number().int().positive() });

export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const parsed = schema.safeParse(await params);
  if (!parsed.success) notFound();
  return <p>User {parsed.data.id}</p>;
}
```

---

## 11. Parallel Routes

**Parallel routes** let you render **multiple pages simultaneously** in the same layout, each with its own loading and error states. You define them with **slots**: folders prefixed with `@`.

```
app/
└── dashboard/
    ├── layout.tsx
    ├── page.tsx
    ├── @analytics/
    │   ├── page.tsx
    │   └── loading.tsx
    └── @team/
        ├── page.tsx
        └── error.tsx
```

Slots are **not URL segments**. `@analytics` does not appear in the URL. Each slot is passed to the parent layout as a prop with the slot's name.

```tsx
// app/dashboard/layout.tsx
export default function DashboardLayout({
  children,
  analytics,
  team,
}: {
  children: React.ReactNode;   // implicit slot: dashboard/page.tsx
  analytics: React.ReactNode;  // @analytics
  team: React.ReactNode;       // @team
}) {
  return (
    <div>
      <main>{children}</main>
      <aside>{analytics}</aside>
      <aside>{team}</aside>
    </div>
  );
}
```

`children` is itself an implicit slot equal to `app/dashboard/page.tsx`.

### Benefits

- **Independent streaming**: each slot loads on its own. A slow analytics query does not block the team panel.
- **Independent error handling**: an error in `@team` shows `@team/error.tsx` while the rest works.
- **Conditional rendering by role**:

```tsx
export default function Layout({
  admin,
  user,
}: {
  admin: React.ReactNode;
  user: React.ReactNode;
}) {
  const role = getRole(); // from session, cookies...
  return role === "admin" ? admin : user;
}
```

### Navigation behavior and default.tsx

- On **soft navigation** (client-side links), Next.js keeps each slot's active state even if the new URL does not match the slot.
- On a **hard navigation** (full reload) Next.js cannot recover the active state of unmatched slots. It looks for `default.tsx` in that slot to use as a fallback; if it is missing, you get a **404**.

```tsx
// app/dashboard/@analytics/default.tsx
export default function Default() {
  return null; // render nothing when there is no matching content
}
```

Create `default.tsx` for every slot (and for `children` if needed) to avoid unexpected 404s.

### Sub-navigation inside a slot

Slots can have their own nested routes:

```
app/dashboard/@analytics/
├── page.tsx           /dashboard
└── views/
    └── page.tsx       /dashboard/views
```

At `/dashboard/views`, the `@analytics` slot shows `views/page.tsx`, while the `@team` slot (no `views`) keeps its last active content on soft navigation or uses `default.tsx` on a hard reload.

### Tabs in a layout using slots

```tsx
import Link from "next/link";

export default function Layout({
  children,
  tabs,
}: {
  children: React.ReactNode;
  tabs: React.ReactNode;
}) {
  return (
    <>
      <nav>
        <Link href="/settings">General</Link>
        <Link href="/settings/billing">Billing</Link>
      </nav>
      {tabs}
      {children}
    </>
  );
}
```

### Reading the active slot segment

In a Client Component use `useSelectedLayoutSegment("analytics")`:

```tsx
"use client";

import { useSelectedLayoutSegment } from "next/navigation";

export default function SlotLabel() {
  const segment = useSelectedLayoutSegment("analytics");
  return <p>Active: {segment ?? "default"}</p>;
}
```

---

## 12. Intercepting Routes

An **intercepting route** loads another route's UI **inside the current layout** during a soft navigation, while keeping the URL of the target route. If the user reloads or shares the URL, the full page renders instead.

Classic example: clicking a photo in a feed opens a modal; the URL is `/photo/42`; refreshing shows the full photo page.

### Convention: `(.)` notation based on route segments

| Syntax | Intercepts |
| --- | --- |
| `(.)name` | Same level |
| `(..)name` | One level up |
| `(..)(..)name` | Two levels up |
| `(...)name` | From the root `app` directory |

Important: the levels refer to **route segments, not file-system folders**. Slots (`@modal`) and route groups (`(group)`) do not count as segments.

```
app/
├── feed/
│   ├── page.tsx
│   └── (..)photo/[id]/page.tsx    intercepts /photo/[id] from /feed (one segment up)
└── photo/
    └── [id]/
        └── page.tsx               the real page
```

Behavior:

| Action | Result |
| --- | --- |
| Click a `<Link href="/photo/42">` from `/feed` | Intercepted: `(..)photo/[id]` renders inside the feed |
| Visit `/photo/42` directly or reload | Real `photo/[id]/page.tsx` renders |
| Share the link | Recipient sees the full page |

### Which prefix to choose

Think relative to the route (not folder) where the interceptor lives:

```
app/
├── @modal/
│   └── (.)login/page.tsx         at root level, intercepts /login   -> (.)
├── login/page.tsx
└── feed/
    └── @modal/
        └── (..)login/page.tsx    one segment up from /feed          -> (..)
```

For a deeply nested interceptor wanting a root route, `(...)login` always starts from `app`.

---

## 13. Modal Pattern with Parallel and Intercepting Routes

Combining both gives modals that are **linkable, refresh-safe and back-button friendly**.

### Structure

```
app/
├── layout.tsx
├── page.tsx                          home with login link
├── @modal/
│   ├── default.tsx                   returns null when no modal
│   └── (.)login/
│       └── page.tsx                  modal version of /login
└── login/
    └── page.tsx                      full-page version of /login
```

### Root layout renders the slot

```tsx
// app/layout.tsx
export default function RootLayout({
  children,
  modal,
}: {
  children: React.ReactNode;
  modal: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        {children}
        {modal}
      </body>
    </html>
  );
}
```

### default.tsx for no modal

```tsx
// app/@modal/default.tsx
export default function Default() {
  return null;
}
```

### The intercepted modal

```tsx
// app/@modal/(.)login/page.tsx
import { Modal } from "@/components/Modal";
import LoginForm from "@/components/LoginForm";

export default function LoginModal() {
  return (
    <Modal>
      <LoginForm />
    </Modal>
  );
}
```

### The Modal client component

Close with `router.back()`, which pops the intercepted entry and restores the previous URL:

```tsx
// src/components/Modal.tsx
"use client";

import { useRouter } from "next/navigation";

export function Modal({ children }: { children: React.ReactNode }) {
  const router = useRouter();

  return (
    <div
      role="dialog"
      aria-modal="true"
      style={{
        position: "fixed",
        inset: 0,
        background: "rgba(0,0,0,0.5)",
        display: "grid",
        placeItems: "center",
      }}
      onClick={() => router.back()}
    >
      <div
        style={{ background: "#fff", padding: 24, borderRadius: 8 }}
        onClick={(e) => e.stopPropagation()}
      >
        {children}
        <button onClick={() => router.back()}>Close</button>
      </div>
    </div>
  );
}
```

### Full page version

```tsx
// app/login/page.tsx
import LoginForm from "@/components/LoginForm";

export default function LoginPage() {
  return (
    <main>
      <h1>Log in</h1>
      <LoginForm />
    </main>
  );
}
```

### Catch-all default for closing the modal

When navigating away from `/login` to other pages, the `@modal` slot may keep the modal open. A catch-all in the slot returns null for any other URL:

```tsx
// app/@modal/[...catchAll]/page.tsx
export default function CatchAll() {
  return null;
}
```

### Link in the page

```tsx
import Link from "next/link";

export default function Home() {
  return <Link href="/login">Open login</Link>;
}
```

Soft navigation shows the modal; a hard refresh at `/login` shows the full page. Same URL, two presentations.

---

## 14. Route Handlers in the Route Tree

A `route.ts` file defines an endpoint at its folder's URL. It participates in routing exactly like `page.tsx`, but cannot coexist with it.

```
app/
├── api/
│   ├── users/
│   │   ├── route.ts              /api/users
│   │   └── [id]/
│   │       └── route.ts          /api/users/:id
│   └── health/route.ts           /api/health
```

```ts
// app/api/users/[id]/route.ts
import { NextResponse } from "next/server";

export async function GET(
  _req: Request,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params;
  return NextResponse.json({ id });
}
```

The second argument's `params` is also a Promise in Next.js 15. See `08-nextjs-route-handlers-and-apis.md`.

---

## 15. Redirects and Rewrites in Configuration

Not everything needs a file. `next.config.ts` can define static redirects and rewrites.

```ts
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  async redirects() {
    return [
      { source: "/old-blog/:slug", destination: "/blog/:slug", permanent: true },
      {
        source: "/docs",
        destination: "/docs/getting-started",
        permanent: false,
      },
    ];
  },
  async rewrites() {
    return [
      { source: "/api/:path*", destination: "https://backend.example.com/:path*" },
    ];
  },
};

export default nextConfig;
```

| Feature | Visible URL changes? | Status |
| --- | --- | --- |
| Redirect | Yes, browser goes to new URL | 307 (temporary) / 308 (permanent) |
| Rewrite | No, content is served from another path | 200 |

Programmatic redirects use `redirect()` in Server Components or middleware (see note 03 and 09).

---

## 16. Linking to Dynamic Routes

```tsx
import Link from "next/link";

type Post = { slug: string; title: string };

export default function PostList({ posts }: { posts: Post[] }) {
  return (
    <ul>
      {posts.map((post) => (
        <li key={post.slug}>
          <Link href={`/blog/${post.slug}`}>{post.title}</Link>
        </li>
      ))}
    </ul>
  );
}
```

Object form for query strings:

```tsx
<Link href={{ pathname: "/products", query: { category: "shoes", sort: "price" } }}>
  Shoes by price
</Link>
```

Encode user input in URLs:

```tsx
<Link href={`/search/${encodeURIComponent(term)}`}>{term}</Link>
```

Full coverage of `Link` and navigation hooks is in `03-nextjs-layouts-templates-and-navigation.md`.

---

## 17. Route Segment Config

Segment-level exports from `page.tsx`, `layout.tsx` or `route.ts` configure rendering for that segment:

```tsx
export const dynamic = "auto";        // "auto" | "force-dynamic" | "error" | "force-static"
export const dynamicParams = true;    // allow params not returned by generateStaticParams
export const revalidate = false;      // false | 0 | number (seconds)
export const fetchCache = "auto";     // advanced fetch caching control
export const runtime = "nodejs";      // "nodejs" | "edge"
export const preferredRegion = "auto";
export const maxDuration = 30;        // seconds, platform-dependent
```

Example: force a page to render per request:

```tsx
export const dynamic = "force-dynamic";

export default function Page() {
  return <p>{new Date().toISOString()}</p>;
}
```

The values must be statically analyzable literals; you cannot compute them. Rendering behavior details live in `06-nextjs-rendering-strategies.md`.

---

## 18. Common Mistakes

### 1. Not awaiting `params` (Next.js 15)

```tsx
// wrong
const { id } = params;
// right
const { id } = await params;
```

Make the component `async`.

### 2. Making a Client Component `async`

Client Components cannot be async. Use `use(params)` or `useParams()`.

### 3. Forgetting that a catch-all `[...slug]` does not match the bare path

`/docs` is a 404 with `[...slug]`; use `[[...slug]]` or add `docs/page.tsx`.

### 4. Two different dynamic names at the same level

`app/[id]` and `app/[slug]` conflict.

### 5. Assuming params are numbers

All params are strings. Convert and validate.

### 6. Expecting `searchParams` in a layout

Not available; use a page or `useSearchParams`.

### 7. Using `useSearchParams` without Suspense in a static page

The build errors ("Missing Suspense boundary with useSearchParams"). Wrap the client component in `<Suspense>`.

### 8. Missing `default.tsx` for parallel route slots

Causes 404s on hard reload when a slot has no match for the URL.

### 9. Wrong intercepting prefix

`(..)` counts route segments, not folders. Slots and groups are ignored when counting.

### 10. Conflicting route groups

Two groups resolving to the same URL cause a build error.

### 11. Relying on `generateStaticParams` while also reading cookies/headers

Dynamic APIs force per-request rendering; static generation is lost.

### 12. Putting `page.tsx` inside a slot folder and expecting a URL

`@slot` never appears in a URL; the page belongs to the parent route.

---

## Quick Cheat Sheet

| Folder name | Meaning | Example URL |
| --- | --- | --- |
| `about` | Static segment | `/about` |
| `[id]` | Dynamic segment | `/users/42` |
| `[...slug]` | Catch-all (1+ segments) | `/docs/a/b` |
| `[[...slug]]` | Optional catch-all (0+ segments) | `/docs`, `/docs/a` |
| `(group)` | Route group, not in URL | `(shop)/cart` -> `/cart` |
| `@slot` | Parallel route slot, not in URL | passed as prop to layout |
| `_folder` | Private folder, not routable | none |
| `(.)x` | Intercept same level | modal for `/x` |
| `(..)x` | Intercept one level up | modal for `/x` |
| `(...)x` | Intercept from root | modal for `/x` |

```tsx
// Next.js 15 page props
export default async function Page({
  params,
  searchParams,
}: {
  params: Promise<{ id: string }>;
  searchParams: Promise<{ q?: string }>;
}) {
  const { id } = await params;
  const { q } = await searchParams;
}

// Static generation of dynamic routes
export async function generateStaticParams() {
  return [{ id: "1" }, { id: "2" }];
}
export const dynamicParams = true; // false => 404 for unlisted

// Client Component access
// const params = useParams<{ id: string }>();
// const { id } = use(params);   // when params prop is a Promise
```

| Rule | Detail |
| --- | --- |
| Match priority | Static, dynamic, catch-all, optional catch-all |
| `params` in 15 | `Promise`, must `await` (or `use()` in client) |
| `searchParams` | Promise; page only; makes route dynamic |
| Catch-all value | `string[]`; optional one may be `undefined` |
| Slots | Need `default.tsx` to survive hard navigation |
| Intercepting | Soft nav shows modal, hard nav shows full page |
| Build symbol for generateStaticParams | `●` (SSG) |

---

## Practice Questions

**1. Which file turns a folder into a publicly accessible route?**

<details>
<summary>Answer</summary>

`page.tsx` (or a `route.ts` for an API endpoint). A folder alone is just a segment and has no public URL.

</details>

**2. How do you read the `id` in `app/users/[id]/page.tsx` in Next.js 15?**

<details>
<summary>Answer</summary>

Make the component async, type `params` as `Promise<{ id: string }>`, and use `const { id } = await params;`. In a Client Component use `useParams()` or React's `use(params)`.

</details>

**3. What are the values of `slug` for `/docs`, `/docs/a` and `/docs/a/b` with `[[...slug]]`? And with `[...slug]`?**

<details>
<summary>Answer</summary>

With `[[...slug]]`: `undefined`, `["a"]`, `["a","b"]`. With `[...slug]`: `/docs` does not match (404), then `["a"]` and `["a","b"]`.

</details>

**4. What is the match order when `/blog/new`, `/blog/[slug]` and `/blog/[...rest]` all exist and the URL is `/blog/new`?**

<details>
<summary>Answer</summary>

`/blog/new` matches the static route. Specificity order is static, then dynamic, then catch-all, then optional catch-all.

</details>

**5. What does a route group do, and what does it not do?**

<details>
<summary>Answer</summary>

It organizes routes and lets you apply different layouts (including multiple root layouts) without affecting the URL: `(shop)/cart` becomes `/cart`. It does not add a URL segment, and two groups must not resolve to the same URL.

</details>

**6. What does `generateStaticParams` do and what does `dynamicParams = false` change?**

<details>
<summary>Answer</summary>

It returns the param values to pre-render at build time, giving static pages (marked `●` in the build output). With `dynamicParams = false`, any param not returned by it results in a 404; the default `true` renders unknown params on demand and caches them.

</details>

**7. What does a parallel route slot look like, and how does the layout consume it?**

<details>
<summary>Answer</summary>

A folder prefixed with `@`, such as `@analytics`. It is not part of the URL. The parent layout receives it as a prop with the same name (`analytics`), alongside `children`, and renders it wherever needed.

</details>

**8. Why can a parallel-route app produce a 404 after a hard refresh, and how do you prevent it?**

<details>
<summary>Answer</summary>

On soft navigation Next.js remembers each slot's previous active state, but on a full reload it can only match slots against the current URL. If a slot has no match, it needs `default.tsx` as a fallback; without it the result is a 404. Add `default.tsx` to each slot (often returning `null`).

</details>

**9. Explain how intercepting routes plus parallel routes create a modal that survives refresh.**

<details>
<summary>Answer</summary>

An `@modal/(.)login/page.tsx` intercepts navigations to `/login` and renders a modal inside the current layout via the `modal` slot, keeping the URL as `/login`. A direct visit or refresh of `/login` bypasses interception and renders the full `login/page.tsx`. `router.back()` closes the modal, and `default.tsx` returns `null` when no modal is active.

</details>

**10. Why does a page that reads `searchParams` show as dynamic in the build output, and how can you keep a mostly static page that uses query params?**

<details>
<summary>Answer</summary>

Query strings are only known at request time, so reading `searchParams` opts the route into dynamic rendering (`ƒ`). To keep the page static, read the query on the client with `useSearchParams` inside a Client Component wrapped in `<Suspense>`, so the static shell is prerendered and the query-dependent part fills in on the client.

</details>
