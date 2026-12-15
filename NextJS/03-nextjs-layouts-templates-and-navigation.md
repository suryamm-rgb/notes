# Next.js Layouts, Templates and Navigation

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What a Layout Is](#1-what-a-layout-is)
2. [The Root Layout](#2-the-root-layout)
3. [Nested Layouts](#3-nested-layouts)
4. [Layout Rules and Limitations](#4-layout-rules-and-limitations)
5. [Sharing Data Between Layouts and Pages](#5-sharing-data-between-layouts-and-pages)
6. [Templates](#6-templates)
7. [Layout versus Template](#7-layout-versus-template)
8. [The Link Component](#8-the-link-component)
9. [Prefetching](#9-prefetching)
10. [Link Props in Detail](#10-link-props-in-detail)
11. [Active Links with usePathname](#11-active-links-with-usepathname)
12. [useRouter](#12-userouter)
13. [useSearchParams](#13-usesearchparams)
14. [Other Navigation Hooks](#14-other-navigation-hooks)
15. [redirect and permanentRedirect](#15-redirect-and-permanentredirect)
16. [notFound](#16-notfound)
17. [Loading UI and Streaming](#17-loading-ui-and-streaming)
18. [Error Boundaries with error.tsx](#18-error-boundaries-with-errortsx)
19. [global-error.tsx](#19-global-errortsx)
20. [not-found.tsx in Depth](#20-not-foundtsx-in-depth)
21. [How Navigation Works Internally](#21-how-navigation-works-internally)
22. [Scroll, History and Router Cache](#22-scroll-history-and-router-cache)
23. [Common Mistakes](#23-common-mistakes)
24. [Quick Cheat Sheet](#quick-cheat-sheet)
25. [Practice Questions](#practice-questions)

---

## 1. What a Layout Is

A **layout** is UI shared by multiple pages. It wraps its children (pages or deeper layouts), and on navigation it **preserves state, stays interactive and does not re-render** between sibling pages.

```tsx
// app/dashboard/layout.tsx
export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div className="shell">
      <aside>Sidebar</aside>
      <main>{children}</main>
    </div>
  );
}
```

Everything under `app/dashboard/` (every `page.tsx` and every nested layout) is rendered inside `{children}`.

A layout is the right place for:

- Navigation bars, footers, sidebars.
- Global providers (theme, auth context, toast container).
- Fonts and global styles (root layout).
- Anything that should not flash or reset when moving between child pages.

---

## 2. The Root Layout

`app/layout.tsx` is **required**. It is the top of every route and **must** render `<html>` and `<body>`.

```tsx
// app/layout.tsx
import type { Metadata } from "next";
import { Inter } from "next/font/google";
import "./globals.css";

const inter = Inter({ subsets: ["latin"] });

export const metadata: Metadata = {
  title: { default: "Acme", template: "%s | Acme" },
  description: "The Acme application",
};

export default function RootLayout({
  children,
}: Readonly<{ children: React.ReactNode }>) {
  return (
    <html lang="en" className={inter.className}>
      <body>
        <header>
          <nav>...</nav>
        </header>
        {children}
        <footer>(c) Acme</footer>
      </body>
    </html>
  );
}
```

Facts:

- It is a **Server Component** by default and cannot be removed.
- Only the root layout may render `<html>` and `<body>`.
- Do not manually add `<head>` tags like `<title>`; use the Metadata API. `<head>` content is managed by Next.js.
- If a root layout is missing, `next dev` creates one for you.
- It is not re-mounted when navigating between routes that share it.

### Providers in the root layout

Context providers need `"use client"`, so wrap them in a small Client Component and render it in the Server layout:

```tsx
// app/providers.tsx
"use client";

import { ThemeProvider } from "next-themes";

export function Providers({ children }: { children: React.ReactNode }) {
  return <ThemeProvider attribute="class">{children}</ThemeProvider>;
}
```

```tsx
// app/layout.tsx
import { Providers } from "./providers";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" suppressHydrationWarning>
      <body>
        <Providers>{children}</Providers>
      </body>
    </html>
  );
}
```

Passing Server Components as `children` into a Client Component provider is allowed and keeps them as Server Components (see `04-nextjs-server-and-client-components.md`).

---

## 3. Nested Layouts

Every segment folder may have its own `layout.tsx`. Layouts nest automatically from the root down.

```
app/
├── layout.tsx                       RootLayout
├── page.tsx                         /
└── dashboard/
    ├── layout.tsx                   DashboardLayout
    ├── page.tsx                     /dashboard
    └── settings/
        ├── layout.tsx               SettingsLayout
        └── page.tsx                 /dashboard/settings
```

For `/dashboard/settings`, the tree is:

```tsx
<RootLayout>
  <DashboardLayout>
    <SettingsLayout>
      <SettingsPage />
    </SettingsLayout>
  </DashboardLayout>
</RootLayout>
```

```tsx
// app/dashboard/layout.tsx
import Link from "next/link";

export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div style={{ display: "flex" }}>
      <nav>
        <Link href="/dashboard">Overview</Link>
        <Link href="/dashboard/settings">Settings</Link>
      </nav>
      <section>{children}</section>
    </div>
  );
}
```

```tsx
// app/dashboard/settings/layout.tsx
export default function SettingsLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div>
      <h2>Settings</h2>
      {children}
    </div>
  );
}
```

When the user goes from `/dashboard/settings` to `/dashboard`:

- `RootLayout` and `DashboardLayout` are **preserved** (no re-render, state kept).
- `SettingsLayout` unmounts.
- `page.tsx` for `/dashboard` mounts.

This is called **partial rendering**: only the segments that changed are re-rendered.

### Selecting layouts with route groups

Different sections can have different layouts at the same URL depth:

```
app/
├── (marketing)/
│   ├── layout.tsx       marketing layout
│   └── about/page.tsx   /about
└── (app)/
    ├── layout.tsx       app layout with sidebar
    └── dashboard/page.tsx  /dashboard
```

---

## 4. Layout Rules and Limitations

| Rule | Why |
| --- | --- |
| Must accept and render `children` | Otherwise nested content never appears |
| Cannot read `searchParams` | Layouts do not re-render on query changes, so values would be stale |
| Can read `params` of its own segment and parents (Promise in Next.js 15) | Not the params of deeper segments |
| Cannot pass data to `children` via props | Children are opaque; Next.js renders them separately |
| Cannot read the current pathname on the server | Use `usePathname` in a Client Component |
| State persists across child navigation | A `useState` in a Client Component inside a layout keeps its value |
| Same `fetch` request used in layout and page is deduplicated | Safe to fetch in both |
| Can export `metadata` / `generateMetadata` | Not both from the same file |

### Layout props (Next.js 15)

```tsx
export default async function Layout({
  children,
  params,
}: {
  children: React.ReactNode;
  params: Promise<{ teamId: string }>;
}) {
  const { teamId } = await params;
  return (
    <div data-team={teamId}>
      {children}
    </div>
  );
}
```

### Layout does not re-run on sibling navigation

```tsx
// app/dashboard/layout.tsx
export default async function Layout({ children }: { children: React.ReactNode }) {
  console.log("layout rendered");   // logs on first visit, NOT on every child navigation
  return <div>{children}</div>;
}
```

Do not put request-specific logic that must run every navigation (like permission checks) **only** in a layout. A user can navigate between child pages without the layout running again. Check permissions in each page or data-access function too, or in middleware. This is a major security point; see `12-nextjs-authentication.md`.

---

## 5. Sharing Data Between Layouts and Pages

Because a layout cannot pass props to its children, you have three clean options.

### Option 1: fetch where needed (deduplicated)

```tsx
// src/lib/user.ts
import { cache } from "react";

export const getUser = cache(async (id: string) => {
  const res = await fetch(`https://example.com/api/users/${id}`);
  return res.json() as Promise<{ id: string; name: string }>;
});
```

```tsx
// layout.tsx
const user = await getUser("1");
// page.tsx
const user = await getUser("1");   // same render pass: only one request runs
```

React's `cache()` memoizes the call within one request render. `fetch` requests with the same URL and options are deduplicated automatically too.

### Option 2: React context in a Client Component provider

```tsx
// src/components/UserProvider.tsx
"use client";

import { createContext, useContext } from "react";

type User = { id: string; name: string };
const UserContext = createContext<User | null>(null);

export function UserProvider({
  user,
  children,
}: {
  user: User;
  children: React.ReactNode;
}) {
  return <UserContext.Provider value={user}>{children}</UserContext.Provider>;
}

export function useUser() {
  const ctx = useContext(UserContext);
  if (!ctx) throw new Error("useUser must be used inside UserProvider");
  return ctx;
}
```

```tsx
// app/dashboard/layout.tsx  (Server Component)
import { UserProvider } from "@/components/UserProvider";
import { getUser } from "@/lib/user";

export default async function Layout({ children }: { children: React.ReactNode }) {
  const user = await getUser("1");
  return <UserProvider user={user}>{children}</UserProvider>;
}
```

Client Components anywhere below can call `useUser()`.

### Option 3: URL as state

Pass information through route params or search params, which both layouts (params only) and pages can read.

---

## 6. Templates

A **template** (`template.tsx`) looks like a layout, wraps children the same way, but **creates a fresh instance for each child on navigation**:

- State is **reset**.
- DOM elements are **re-created**.
- Effects **re-run**.

```tsx
// app/dashboard/template.tsx
"use client";

import { useEffect } from "react";
import { usePathname } from "next/navigation";

export default function Template({ children }: { children: React.ReactNode }) {
  const pathname = usePathname();

  useEffect(() => {
    console.log("page view", pathname); // runs on every navigation
  }, [pathname]);

  return <div className="fade-in">{children}</div>;
}
```

Order when both exist in a segment:

```tsx
<Layout>
  {/* template gets a unique key per route, so it re-mounts */}
  <Template key={routeParam}>{children}</Template>
</Layout>
```

### When to use a template

- Enter/exit animations on every page change (CSS animation that must replay).
- Per-page analytics in `useEffect` without wiring into `usePathname` in a layout.
- Resetting a Client Component's state (a feedback form, a scroll position) for every page.
- Features that depend on `useState` being fresh per page.

### Example: replaying a CSS animation

```css
/* globals.css */
@keyframes fade-in {
  from { opacity: 0; transform: translateY(4px); }
  to   { opacity: 1; transform: none; }
}
.fade-in { animation: fade-in 200ms ease-out; }
```

Because the template re-mounts, the animation plays on every navigation. In a layout it would play only once.

### Rule of thumb

Use a **layout** by default. Use a **template** only when you need re-mount behavior.

---

## 7. Layout versus Template

| Aspect | `layout.tsx` | `template.tsx` |
| --- | --- | --- |
| Persists across child navigation | Yes | No, re-created |
| State preserved | Yes | Reset |
| Effects re-run on navigation | No | Yes |
| DOM re-created | No | Yes |
| Typical use | Nav, sidebars, providers | Animations, per-page effects |
| Required | Root layout only | Never |
| Position | Outer | Inside the layout, outside error/loading |
| Performance | Best (no re-render) | Costlier |

You can have both in the same segment.

---

## 8. The Link Component

`<Link>` from `next/link` is the primary way to navigate. It extends the HTML `<a>` element with:

- **Client-side navigation**: no full page reload; only the changed segments render.
- **Prefetching**: loads the target route in the background when the link is visible.
- **Scroll handling** and **history** control.

```tsx
import Link from "next/link";

export default function Nav() {
  return (
    <nav>
      <Link href="/">Home</Link>
      <Link href="/about">About</Link>
      <Link href="/blog/hello-world">A post</Link>
    </nav>
  );
}
```

### Do not use plain `<a>` for internal routes

A plain `<a href="/about">` triggers a full page reload, loses client state and skips prefetch. ESLint's `@next/next/no-html-link-for-pages` warns about it. Use `<a>` for external sites.

### Linking to external URLs

```tsx
<a href="https://nextjs.org" target="_blank" rel="noopener noreferrer">
  Next.js
</a>
```

`Link` also works for external hrefs but adds no benefit.

### Object href

```tsx
<Link
  href={{
    pathname: "/products",
    query: { category: "shoes", page: 2 },
  }}
>
  Shoes page 2
</Link>
```

Resulting URL: `/products?category=shoes&page=2`.

### Hash links

```tsx
<Link href="/docs#installation">Installation</Link>
```

### Wrapping custom components

```tsx
<Link href="/profile" passHref legacyBehavior>
  <MyButton />
</Link>
```

`legacyBehavior` is deprecated. In modern Next.js, `Link` renders an `<a>` itself, so style it via `className`.

---

## 9. Prefetching

Prefetching loads a route's data and code **before** the user clicks, making navigation feel instant.

### Default behavior

| Environment | Behavior |
| --- | --- |
| Development | **No prefetching** (so dev behavior differs from production) |
| Production | Prefetches when the `<Link>` enters the viewport |

### What is prefetched

- **Static routes**: the whole route (layouts, page, payload) is prefetched.
- **Dynamic routes**: only the shared layout down to the first `loading.tsx` boundary is prefetched. This is why having a `loading.tsx` makes dynamic navigation feel instant: the loading shell is already there.

### Controlling it

```tsx
<Link href="/dashboard" prefetch={false}>Dashboard</Link>   // disable prefetch
<Link href="/dashboard" prefetch>Dashboard</Link>           // prefetch the full route even if dynamic
```

| `prefetch` value | Meaning (Next.js 15) |
| --- | --- |
| omitted / `null` (default) | Static routes fully; dynamic routes up to the nearest `loading.tsx` |
| `true` | Prefetch the full route (including dynamic data) |
| `false` | Never prefetch (not even on hover) |

Disable prefetching on huge lists of links (thousands of rows in a table) to save bandwidth, or prefetch on hover manually:

```tsx
"use client";

import Link from "next/link";
import { useState } from "react";

export function HoverPrefetchLink({
  href,
  children,
}: {
  href: string;
  children: React.ReactNode;
}) {
  const [active, setActive] = useState(false);
  return (
    <Link
      href={href}
      prefetch={active ? null : false}
      onMouseEnter={() => setActive(true)}
    >
      {children}
    </Link>
  );
}
```

### Programmatic prefetch

```tsx
"use client";

import { useRouter } from "next/navigation";
import { useEffect } from "react";

export default function Warmup() {
  const router = useRouter();
  useEffect(() => {
    router.prefetch("/checkout");
  }, [router]);
  return null;
}
```

### Router Cache

Prefetched and visited routes are stored in an in-memory **Client-side Router Cache** for the session. In Next.js 15 pages are no longer cached by default when revisited (`staleTimes.page` defaults to 0), while layouts and loading states are reused. You can opt in:

```ts
// next.config.ts
const nextConfig = {
  experimental: {
    staleTimes: { dynamic: 30, static: 180 },
  },
};
export default nextConfig;
```

---

## 10. Link Props in Detail

| Prop | Type | Purpose |
| --- | --- | --- |
| `href` | `string \| UrlObject` | Destination (required) |
| `replace` | `boolean` | Replace the history entry instead of pushing (default `false`) |
| `scroll` | `boolean` | Scroll to top of the new page (default `true`) |
| `prefetch` | `boolean \| null` | Prefetch control, see above |
| `onNavigate` | `(e) => void` | Called during client navigation; can `e.preventDefault()` (15.3+) |
| `className`, `style`, `target`, `rel`, `aria-*` | standard | Passed through to the `<a>` |

### replace

```tsx
<Link href="/login" replace>Log in</Link>
```

The back button will skip the current page.

### scroll

```tsx
<Link href="/dashboard?tab=2" scroll={false}>Tab 2</Link>
```

Useful for tabs or filters where jumping to the top is annoying.

### Typed routes

Enable compile-time checks of link targets:

```ts
// next.config.ts
const nextConfig = {
  typedRoutes: true,   // moved out of experimental in 15.5
};
export default nextConfig;
```

```tsx
<Link href="/aboutt">Typo</Link>   // TypeScript error: not a known route
```

### Styling the active link

See the next section.

---

## 11. Active Links with usePathname

`usePathname` returns the current URL path (without the query string). It is a **Client Component** hook, so the nav that uses it needs `"use client"`.

```tsx
// src/components/NavLink.tsx
"use client";

import Link from "next/link";
import { usePathname } from "next/navigation";

export function NavLink({
  href,
  children,
}: {
  href: string;
  children: React.ReactNode;
}) {
  const pathname = usePathname();
  const isActive = href === "/" ? pathname === "/" : pathname.startsWith(href);

  return (
    <Link
      href={href}
      aria-current={isActive ? "page" : undefined}
      className={isActive ? "font-bold underline" : "text-gray-600"}
    >
      {children}
    </Link>
  );
}
```

Use it in a Server Component layout:

```tsx
// app/layout.tsx (Server Component)
import { NavLink } from "@/components/NavLink";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <nav>
          <NavLink href="/">Home</NavLink>
          <NavLink href="/dashboard">Dashboard</NavLink>
        </nav>
        {children}
      </body>
    </html>
  );
}
```

Only the tiny `NavLink` is a Client Component; the layout stays on the server.

### useSelectedLayoutSegment

A simpler way for navs in layouts: it returns the active child segment one level below the layout.

```tsx
"use client";

import Link from "next/link";
import { useSelectedLayoutSegment } from "next/navigation";

export function Tab({ slug, label }: { slug: string; label: string }) {
  const segment = useSelectedLayoutSegment();
  return (
    <Link href={`/blog/${slug}`} className={segment === slug ? "active" : ""}>
      {label}
    </Link>
  );
}
```

`useSelectedLayoutSegments()` returns all active segments below the layout as an array.

---

## 12. useRouter

`useRouter` from **`next/navigation`** (not `next/router`) lets you navigate imperatively from Client Components, for example after a form submit or a timeout.

```tsx
"use client";

import { useRouter } from "next/navigation";

export default function LoginButton() {
  const router = useRouter();

  async function handleLogin() {
    await fakeLogin();
    router.push("/dashboard");
  }

  return <button onClick={handleLogin}>Log in</button>;
}

async function fakeLogin() {
  return new Promise((r) => setTimeout(r, 500));
}
```

### Methods

| Method | Behavior |
| --- | --- |
| `router.push(href, { scroll })` | Navigate and add a history entry |
| `router.replace(href, { scroll })` | Navigate and replace the current entry |
| `router.back()` | Go back one entry |
| `router.forward()` | Go forward |
| `router.refresh()` | Re-fetch server data for the current route, keeping client state |
| `router.prefetch(href)` | Prefetch a route |

### refresh

`router.refresh()` re-runs the **Server Components** of the current route on the server and merges the result into the page without losing client state (like input text or scroll). Typical use after a mutation made outside Server Actions:

```tsx
"use client";

import { useRouter } from "next/navigation";

export function DeleteButton({ id }: { id: string }) {
  const router = useRouter();

  async function remove() {
    await fetch(`/api/items/${id}`, { method: "DELETE" });
    router.refresh();
  }

  return <button onClick={remove}>Delete</button>;
}
```

### Pending navigation state

`useRouter` has no loading flag. Use `useTransition` to track it:

```tsx
"use client";

import { useRouter } from "next/navigation";
import { useTransition } from "react";

export function GoButton() {
  const router = useRouter();
  const [isPending, startTransition] = useTransition();

  return (
    <button
      disabled={isPending}
      onClick={() => startTransition(() => router.push("/reports"))}
    >
      {isPending ? "Loading..." : "Open reports"}
    </button>
  );
}
```

For `Link`, React 19's `useLinkStatus` (from `next/link`, 15.3+) exposes pending state from inside a link:

```tsx
"use client";

import { useLinkStatus } from "next/link";

export function Spinner() {
  const { pending } = useLinkStatus();
  return pending ? <span aria-label="loading">...</span> : null;
}
```

It must be rendered as a **child of** a `<Link>`.

### Differences from `next/router` (Pages Router)

| Feature | `next/router` (Pages) | `next/navigation` (App) |
| --- | --- | --- |
| Import | `import { useRouter } from "next/router"` | `import { useRouter } from "next/navigation"` |
| `router.pathname`, `router.query` | Available | Not available; use `usePathname`, `useSearchParams`, `useParams` |
| Events (`routeChangeStart`) | Available | Not available; use `usePathname` + effects |
| `router.isReady` | Needed | Not needed |

---

## 13. useSearchParams

`useSearchParams` reads the **query string** in a Client Component. It returns a read-only `URLSearchParams`.

```tsx
"use client";

import { useSearchParams } from "next/navigation";

export default function SearchSummary() {
  const searchParams = useSearchParams();
  const q = searchParams.get("q");               // string | null
  const tags = searchParams.getAll("tag");       // string[]
  const hasSort = searchParams.has("sort");

  return (
    <p>
      q = {q ?? "none"}, tags = {tags.join(", ") || "none"}, sort? {String(hasSort)}
    </p>
  );
}
```

### The Suspense requirement

In a **statically rendered** page, `useSearchParams` forces client-side rendering up to the nearest `<Suspense>` boundary. If there is none, `next build` fails with "useSearchParams() should be wrapped in a suspense boundary".

```tsx
// app/search/page.tsx
import { Suspense } from "react";
import SearchSummary from "./SearchSummary";

export default function SearchPage() {
  return (
    <Suspense fallback={<p>Loading filters...</p>}>
      <SearchSummary />
    </Suspense>
  );
}
```

Dynamically rendered pages do not have this requirement, but the Suspense wrapper is still best practice.

### Updating the query string

`searchParams` is read-only. To change it, create a new `URLSearchParams` and navigate.

```tsx
"use client";

import { usePathname, useRouter, useSearchParams } from "next/navigation";
import { useDebouncedCallback } from "use-debounce";

export function SearchInput() {
  const searchParams = useSearchParams();
  const pathname = usePathname();
  const { replace } = useRouter();

  const handleSearch = useDebouncedCallback((term: string) => {
    const params = new URLSearchParams(searchParams);
    if (term) params.set("q", term);
    else params.delete("q");
    params.delete("page"); // reset pagination on a new search
    replace(`${pathname}?${params.toString()}`);
  }, 300);

  return (
    <input
      defaultValue={searchParams.get("q") ?? ""}
      onChange={(e) => handleSearch(e.target.value)}
      placeholder="Search..."
    />
  );
}
```

The page then reads `searchParams` as a Promise on the server and fetches the matching data. This **URL-as-state** pattern makes filters shareable and back-button friendly.

### Server alternative

In `page.tsx`, use the `searchParams` prop (a Promise in 15), not the hook. The hook is only for Client Components.

---

## 14. Other Navigation Hooks

All from `next/navigation`, all for Client Components:

| Hook | Returns |
| --- | --- |
| `usePathname()` | Current path, for example `/dashboard/settings` |
| `useSearchParams()` | Read-only `URLSearchParams` |
| `useParams<T>()` | Dynamic route params `{ slug: "hello" }` |
| `useRouter()` | Router object with push/replace/refresh/back/prefetch |
| `useSelectedLayoutSegment(slot?)` | Active child segment name |
| `useSelectedLayoutSegments(slot?)` | All active child segments |
| `useServerInsertedHTML(cb)` | Inject HTML during SSR (CSS-in-JS libraries) |

```tsx
"use client";

import { useParams, usePathname, useSearchParams } from "next/navigation";

export function Debug() {
  const pathname = usePathname();      // "/blog/hello"
  const params = useParams<{ slug: string }>(); // { slug: "hello" }
  const search = useSearchParams();    // ?ref=x
  return (
    <pre>
      {JSON.stringify({ pathname, params, ref: search.get("ref") }, null, 2)}
    </pre>
  );
}
```

Remember that the pathname does **not** include the query string; build the full URL with `${pathname}?${search}`.

---

## 15. redirect and permanentRedirect

Use `redirect()` from `next/navigation` to send the user elsewhere from **Server Components, Route Handlers and Server Actions**.

```tsx
// app/dashboard/page.tsx
import { redirect } from "next/navigation";
import { getSession } from "@/lib/session";

export default async function Dashboard() {
  const session = await getSession();
  if (!session) redirect("/login");

  return <h1>Welcome {session.name}</h1>;
}
```

Facts:

- `redirect()` **throws** a special error to stop rendering, so code after it never runs. Do not wrap it in `try/catch` (or rethrow the error if you must).
- It returns `never`.
- Default status: **307** (temporary) in Server Components and Route Handlers; **303** (see other) in Server Actions, which suits post-form redirects.
- `permanentRedirect("/new-path")` uses **308**.
- It accepts relative and absolute URLs.
- In Client Components, `redirect()` can be used during rendering, but not in event handlers; use `router.push()` there.

### The try/catch trap

```tsx
// wrong: the redirect error is swallowed
try {
  redirect("/login");
} catch (e) {
  console.error(e);
}

// right: call redirect outside try/catch, or rethrow
let ok = false;
try {
  await doWork();
  ok = true;
} catch {
  /* handle */
}
if (ok) redirect("/done");
```

### Redirect in a Server Action

```tsx
"use server";

import { redirect } from "next/navigation";
import { revalidatePath } from "next/cache";

export async function createPost(formData: FormData) {
  const title = String(formData.get("title"));
  const post = await db.post.create({ data: { title } });
  revalidatePath("/posts");
  redirect(`/posts/${post.id}`); // call last, after revalidation
}
```

### Redirect in middleware

```ts
// middleware.ts
import { NextResponse, type NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  if (!request.cookies.get("token")) {
    return NextResponse.redirect(new URL("/login", request.url));
  }
}
```

See `09-nextjs-middleware.md`.

---

## 16. notFound

`notFound()` from `next/navigation` renders the nearest `not-found.tsx` and sends a **404** status.

```tsx
import { notFound } from "next/navigation";

export default async function ProductPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  const product = await db.product.findUnique({ where: { id } });

  if (!product) notFound();

  return <h1>{product.name}</h1>;
}
```

Like `redirect`, it **throws** and returns `never`, so TypeScript narrows `product` to non-null afterwards.

### Which not-found renders?

- The nearest `not-found.tsx` walking **up** from the segment that called `notFound()`.
- For URLs matching no route at all, the **root** `app/not-found.tsx` is used.
- A Route Handler cannot call `notFound()`; return `new Response(null, { status: 404 })` instead.

---

## 17. Loading UI and Streaming

### loading.tsx

A `loading.tsx` file creates an **instant loading state** for the segment: Next.js wraps `page.tsx` (and children) in `<Suspense fallback={<Loading />}>`.

```tsx
// app/dashboard/loading.tsx
export default function Loading() {
  return (
    <div role="status" aria-busy="true">
      <div className="skeleton h-8 w-1/3" />
      <div className="skeleton h-40 w-full" />
    </div>
  );
}
```

```tsx
// app/dashboard/page.tsx
export default async function Dashboard() {
  const data = await slowQuery();       // 2 seconds
  return <Chart data={data} />;
}
```

Behavior:

1. User clicks a link to `/dashboard`.
2. The layout and `loading.tsx` appear immediately (prefetched).
3. The server streams the page when its data resolves.
4. React swaps the skeleton for the real content.

The shared layout stays interactive during loading.

### Granular loading with Suspense

`loading.tsx` blocks the **whole page** until the page's data is ready. For finer control, wrap slow components in their own `<Suspense>`:

```tsx
import { Suspense } from "react";

export default function Dashboard() {
  return (
    <>
      <h1>Dashboard</h1>              {/* shows instantly */}
      <Suspense fallback={<p>Loading revenue...</p>}>
        <Revenue />                   {/* slow, streams in */}
      </Suspense>
      <Suspense fallback={<p>Loading orders...</p>}>
        <Orders />                    {/* independent, streams in */}
      </Suspense>
    </>
  );
}

async function Revenue() {
  const r = await getRevenue();
  return <p>Revenue: {r}</p>;
}

async function Orders() {
  const o = await getOrders();
  return <p>Orders: {o}</p>;
}
```

The `<h1>` and fallbacks arrive in the first chunk; each async component streams in separately as its data resolves.

### Loading with route groups

Place `loading.tsx` inside a route group to scope it, as shown in `02-nextjs-routing.md`.

### SEO note

Streaming returns status 200 even if a later error happens, because headers are sent first. Use `notFound()` and `redirect()` before any streamed content when you need the proper status code (data fetching at the top of `page.tsx`, not deep inside Suspense).

---

## 18. Error Boundaries with error.tsx

An `error.tsx` file defines the UI for **unexpected runtime errors** in a segment. It must be a **Client Component**.

```tsx
// app/dashboard/error.tsx
"use client";

import { useEffect } from "react";

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  useEffect(() => {
    // report to monitoring (Sentry, Datadog...)
    console.error(error);
  }, [error]);

  return (
    <div role="alert">
      <h2>Something went wrong!</h2>
      <p>Reference: {error.digest}</p>
      <button onClick={() => reset()}>Try again</button>
    </div>
  );
}
```

### What it catches

| Catches | Does not catch |
| --- | --- |
| Errors during rendering of the segment's page and children | Errors in the layout/template **of the same segment** |
| Errors in Server Components (shown generically in prod) | Errors in event handlers (handle with `try/catch`) |
| Errors thrown in nested segments without their own `error.tsx` | Errors in asynchronous code outside rendering (timeouts) |
| | Errors in the **root layout** (use `global-error.tsx`) |

### Production masking

For security, errors thrown in Server Components are **replaced** in production by a generic message, plus a `digest` property you can look up in your server logs. In development you see the real message.

### reset()

`reset()` re-renders the segment's content. If the error was transient, it recovers without a page reload. For errors caused by server data, combine with a refresh:

```tsx
import { useRouter } from "next/navigation";
import { startTransition } from "react";

// inside the component
const router = useRouter();
function retry() {
  startTransition(() => {
    router.refresh(); // re-fetch server components
    reset();          // reset the boundary
  });
}
```

### Nested boundaries

```
app/
├── error.tsx                   catches errors in anything except app/layout.tsx
└── dashboard/
    ├── error.tsx               catches errors inside dashboard/page.tsx and deeper
    ├── layout.tsx              errors here bubble UP to app/error.tsx
    └── page.tsx
```

Place `error.tsx` close to the failure-prone region so the rest of the UI keeps working.

### Expected errors versus unexpected errors

Do not throw for ordinary validation failures. Return them as values:

```tsx
"use server";

export async function signup(_: unknown, formData: FormData) {
  const email = String(formData.get("email") ?? "");
  if (!email.includes("@")) return { error: "Enter a valid email" };  // expected
  await createUser(email);
  return { error: null };
}
```

Reserve `error.tsx` for **unexpected** exceptions (bugs, outages).

---

## 19. global-error.tsx

`global-error.tsx` catches errors in the **root layout** (and the root template). It replaces the root layout, so it must define its own `<html>` and `<body>`.

```tsx
// app/global-error.tsx
"use client";

export default function GlobalError({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <html lang="en">
      <body>
        <h2>The application crashed</h2>
        <button onClick={() => reset()}>Reload</button>
      </body>
    </html>
  );
}
```

- Must be a Client Component.
- Only used in **production**; in development the error overlay shows instead.
- Cannot rely on layout styles, fonts or providers, since the root layout failed. Keep it self-contained.
- It is a last resort; most apps rarely trigger it.

---

## 20. not-found.tsx in Depth

```tsx
// app/not-found.tsx - global 404 for unmatched URLs and notFound() calls
import Link from "next/link";

export default function NotFound() {
  return (
    <main>
      <h1>404</h1>
      <p>We could not find that page.</p>
      <Link href="/">Back to home</Link>
    </main>
  );
}
```

### Segment-specific not-found

```tsx
// app/blog/not-found.tsx
export default function BlogNotFound() {
  return <p>That article does not exist. Browse all posts instead.</p>;
}
```

It renders when `notFound()` is called from a page under `app/blog/`. Unmatched URLs outside `blog` still use the root one.

### Reading request info

A not-found file is a Server Component by default, and you can use `headers()` to display the requested URL. Do not rely on `params`; none are passed.

### Status codes and streaming

- `notFound()` before streaming starts produces a real **404** status.
- After streaming begins, the status is already 200; Next.js adds `<meta name="robots" content="noindex">`.

### The default 404

Without a custom file, Next.js shows its built-in page. We observed a generated `/_not-found` route in the build output of the starter app.

### Unmatched URLs inside nested segments

In Next.js 15, **only the root `app/not-found.tsx`** handles URLs that match no route. A nested `not-found.tsx` is triggered by `notFound()` calls, not by unmatched paths. To get a localized 404 for unknown paths under a section, add a catch-all route that calls `notFound()`:

```tsx
// app/blog/[...rest]/page.tsx
import { notFound } from "next/navigation";

export default function CatchAll() {
  notFound(); // renders app/blog/not-found.tsx
}
```

---

## 21. How Navigation Works Internally

When a user clicks a `<Link>`:

1. **Prefetch (earlier):** in production, when the link became visible, Next.js fetched the **RSC payload** (a compact description of the Server Component tree) for static routes, or up to the first `loading.tsx` for dynamic ones, and stored it in the Router Cache.
2. **Navigate:** React starts a transition. If the destination is in the cache it renders instantly; otherwise it requests the RSC payload from the server.
3. **Partial rendering:** only segments that differ between the old and new routes are swapped; shared layouts are kept.
4. **Streaming:** if a `loading.tsx` exists, it shows immediately while the server streams the rest.
5. **History:** the browser URL is updated with the History API (`pushState`, or `replaceState` if `replace`).
6. **Scroll:** the page scrolls to the top (or to the changed segment) unless `scroll={false}`.

### Soft versus hard navigation

| Type | Trigger | Behavior |
| --- | --- | --- |
| **Soft** | `Link`, `router.push`, back/forward within the app | No document reload; client state of preserved layouts kept |
| **Hard** | Typing a URL, reload, `<a href>`, crossing different root layouts | Full document load; all client state lost |

Back/forward use the Router Cache to restore the page and scroll position.

### The RSC payload

You can see it in the Network tab as a request to the same URL with `?_rsc=...` or the header `RSC: 1`. Its content is a streamed format that describes server-rendered elements and placeholders for Client Components (with references to their JavaScript chunks).

---

## 22. Scroll, History and Router Cache

### Scroll behavior

- Navigating to a new page scrolls to the **top of the first element of the new page segment** if it is not in the viewport.
- Disable it with `scroll={false}` on Link or `{ scroll: false }` on `router.push`.
- Layouts are not scroll targets, since they persist.

### History

- `Link` and `router.push` add history entries.
- `Link replace` and `router.replace` swap the current entry.
- The browser Back button restores the previous page from the Router Cache when possible.
- With the native History API (Next.js 14.1+), `window.history.pushState` and `replaceState` integrate with `usePathname` and `useSearchParams`, which is handy for sorting or filtering without a server round trip:

```tsx
"use client";

import { useSearchParams } from "next/navigation";

export function SortButtons() {
  const searchParams = useSearchParams();

  function updateSort(sortOrder: "asc" | "desc") {
    const params = new URLSearchParams(searchParams.toString());
    params.set("sort", sortOrder);
    window.history.pushState(null, "", `?${params.toString()}`);
  }

  return (
    <>
      <button onClick={() => updateSort("asc")}>Asc</button>
      <button onClick={() => updateSort("desc")}>Desc</button>
    </>
  );
}
```

### Router Cache invalidation

- `router.refresh()` clears the cache for the current route and refetches.
- `revalidatePath` / `revalidateTag` called in a Server Action also invalidate the client cache for affected routes.
- Setting or deleting cookies in a Server Action invalidates the cache.
- The cache lives in memory and is cleared on a full reload.

### Disabling smooth-scroll surprises

If you use `scroll-behavior: smooth` in CSS, Next.js scroll-to-top can look odd on navigation. Add `data-scroll-behavior="smooth"` to `<html>` (Next 15.x) so Next.js temporarily disables smooth scrolling during route changes.

---

## 23. Common Mistakes

### 1. Importing `useRouter` from `next/router`

In the App Router it must be `next/navigation`.

### 2. Using hooks in a layout without `"use client"`

`usePathname` and friends need a Client Component. Extract the tiny part that needs them.

### 3. Expecting a layout to re-render on navigation

It will not. Put per-navigation behavior in the page, a template, or a client hook.

### 4. Doing authorization only in a layout

Navigation between children does not re-run the layout. Verify permissions where data is accessed.

### 5. Wrapping `redirect()` in `try/catch`

It throws a control-flow error. Call it outside the `try`, or rethrow.

### 6. `error.tsx` without `"use client"`

Required. Same for `global-error.tsx`.

### 7. `global-error.tsx` without `<html>` and `<body>`

It replaces the root layout, so it must render both.

### 8. `useSearchParams` without Suspense in static pages

Fails the production build. Wrap in `<Suspense>`.

### 9. Using `<a>` for internal links

Triggers a full page load and skips prefetch.

### 10. Calling `router.push` during render

Navigation must happen in event handlers or effects. During render use `redirect()`.

### 11. Forgetting prefetch does not run in dev

Navigation feels slower in `next dev`. Test with `next build` + `next start`.

### 12. Throwing for validation errors

Return error values from actions instead; reserve `error.tsx` for unexpected failures.

### 13. Placing `loading.tsx` too high

It then shows for routes where it is not wanted. Scope it with route groups or local Suspense.

---

## Quick Cheat Sheet

```tsx
// Layout
export default function Layout({ children }: { children: React.ReactNode }) {
  return <div>{children}</div>;
}

// Template (re-mounts every navigation)
export default function Template({ children }: { children: React.ReactNode }) {
  return <div>{children}</div>;
}

// Link
<Link href="/x" prefetch={false} replace scroll={false}>X</Link>

// Client hooks (next/navigation)
const router = useRouter();       // push, replace, back, forward, refresh, prefetch
const pathname = usePathname();   // "/a/b"
const search = useSearchParams(); // URLSearchParams (wrap in Suspense)
const params = useParams();       // { id: "1" }
const seg = useSelectedLayoutSegment();

// Server-side navigation
import { redirect, permanentRedirect, notFound } from "next/navigation";
redirect("/login");               // 307 (303 in Server Actions)
permanentRedirect("/new");        // 308
notFound();                       // 404 + nearest not-found.tsx
```

| File | Purpose | Client? |
| --- | --- | --- |
| `layout.tsx` | Persistent shared UI | Server by default |
| `template.tsx` | Re-mounting shared UI | Server by default |
| `loading.tsx` | Suspense fallback for the segment | Either |
| `error.tsx` | Error boundary for the segment's children | **Must be Client** |
| `global-error.tsx` | Root layout error boundary (needs html/body) | **Must be Client** |
| `not-found.tsx` | 404 UI for `notFound()` / unmatched URLs | Either |

| Topic | Remember |
| --- | --- |
| Prefetch | Production only; viewport-triggered; dynamic routes up to `loading.tsx` |
| Layout limits | No `searchParams`, no prop passing, does not re-render on child navigation |
| Hooks import | `next/navigation`, never `next/router` in `app/` |
| `redirect` | Throws; never inside `try/catch`; 307/303; `permanentRedirect` 308 |
| `error.tsx` scope | Children only; not same-segment layout |
| `useSearchParams` | Needs `<Suspense>` for static pages |
| `router.refresh()` | Re-fetches server components, keeps client state |
| Pending state | `useTransition` with `router.push`, or `useLinkStatus` inside `Link` |

---

## Practice Questions

**1. What is the difference between a layout and a template?**

<details>
<summary>Answer</summary>

A layout persists across navigation between its child routes: state is kept, the DOM is not re-created and it does not re-render. A template wraps children like a layout but creates a new instance on each navigation, so state resets, effects re-run and DOM is re-created. Use layouts by default, templates for animations or per-navigation effects.

</details>

**2. Why can't a layout read `searchParams`, and what should you do instead?**

<details>
<summary>Answer</summary>

Layouts are not re-rendered when only the query string changes, so the value would be stale. Read `searchParams` in `page.tsx` (a Promise in Next.js 15) or use the `useSearchParams` hook in a Client Component.

</details>

**3. How do you highlight the active navigation link?**

<details>
<summary>Answer</summary>

Create a small Client Component that uses `usePathname()` (or `useSelectedLayoutSegment()`), compares it to the link's `href`, and applies an active class or `aria-current`. Render it inside the Server Component layout so only that tiny piece is client-side.

</details>

**4. When does Next.js prefetch a `<Link>`, and what does it prefetch for dynamic routes?**

<details>
<summary>Answer</summary>

In production only, when the link enters the viewport (not in development). Static routes are fully prefetched; for dynamic routes it prefetches the shared layouts down to the nearest `loading.tsx` boundary. `prefetch={false}` disables it and `prefetch` (true) prefetches the full route.

</details>

**5. Which `useRouter` should you import in the App Router and which methods does it have?**

<details>
<summary>Answer</summary>

The one from `next/navigation`. Methods: `push`, `replace`, `back`, `forward`, `refresh` and `prefetch`. It has no `pathname`, `query` or route events; use `usePathname`, `useSearchParams`, `useParams` instead.

</details>

**6. Why does a build fail with `useSearchParams` and how do you fix it?**

<details>
<summary>Answer</summary>

On a statically rendered page the hook forces client-side rendering up to the nearest Suspense boundary; without one, the build errors. Wrap the component that calls `useSearchParams` in `<Suspense fallback={...}>`.

</details>

**7. What is wrong with this code?**

```tsx
try {
  const user = await getUser();
  if (!user) redirect("/login");
} catch (e) {
  console.error(e);
}
```

<details>
<summary>Answer</summary>

`redirect()` works by throwing a special control-flow error. Because it is inside `try`, the `catch` swallows it and the redirect never happens. Call `redirect` outside the `try/catch` (or rethrow errors that Next.js recognizes).

</details>

**8. Which errors does `error.tsx` catch and which does it miss?**

<details>
<summary>Answer</summary>

It catches render errors from the segment's page and children (and nested segments without their own boundary). It misses errors from the `layout.tsx`/`template.tsx` in the same segment (those bubble to a parent boundary), errors in event handlers, async errors outside rendering, and errors in the root layout, which need `global-error.tsx`.

</details>

**9. What are the requirements for `global-error.tsx`?**

<details>
<summary>Answer</summary>

It must be a Client Component (`"use client"`), and because it replaces the root layout it must render its own `<html>` and `<body>`. It is only used in production and should be self-contained, not relying on layout styles or providers.

</details>

**10. How would you show a segment-specific 404 for unknown paths under `/blog` in Next.js 15?**

<details>
<summary>Answer</summary>

Add `app/blog/not-found.tsx` for the custom UI, and a catch-all route `app/blog/[...rest]/page.tsx` that calls `notFound()`. Unmatched URLs are otherwise handled only by the root `app/not-found.tsx`, while nested `not-found.tsx` files respond to explicit `notFound()` calls.

</details>
