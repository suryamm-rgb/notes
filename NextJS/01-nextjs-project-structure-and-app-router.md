# Next.js Project Structure and the App Router

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [The Big Picture](#1-the-big-picture)
2. [Top-Level Files and Folders](#2-top-level-files-and-folders)
3. [The app Directory](#3-the-app-directory)
4. [Folders Are Routes, page.tsx Makes Them Public](#4-folders-are-routes-pagetsx-makes-them-public)
5. [Special Files Overview](#5-special-files-overview)
6. [page.tsx](#6-pagetsx)
7. [layout.tsx](#7-layouttsx)
8. [loading.tsx](#8-loadingtsx)
9. [error.tsx](#9-errortsx)
10. [not-found.tsx](#10-not-foundtsx)
11. [route.ts](#11-routets)
12. [template.tsx, default.tsx and Other Conventions](#12-templatetsx-defaulttsx-and-other-conventions)
13. [Component Hierarchy and Rendering Order](#13-component-hierarchy-and-rendering-order)
14. [The src Directory](#14-the-src-directory)
15. [The public Folder and Static Assets](#15-the-public-folder-and-static-assets)
16. [Colocation](#16-colocation)
17. [Private Folders](#17-private-folders)
18. [Route Groups in Brief](#18-route-groups-in-brief)
19. [Path Aliases](#19-path-aliases)
20. [Project Organization Strategies](#20-project-organization-strategies)
21. [Pages Router versus App Router](#21-pages-router-versus-app-router)
22. [Metadata Files and Other Reserved Names](#22-metadata-files-and-other-reserved-names)
23. [Common Mistakes](#23-common-mistakes)
24. [Quick Cheat Sheet](#quick-cheat-sheet)
25. [Practice Questions](#practice-questions)

---

## 1. The Big Picture

Next.js uses **file-system conventions**. Instead of writing a router configuration, you create folders and files with special names, and Next.js builds the application from them.

```
You write:                         Next.js builds:
app/page.tsx                  ->   route "/"
app/about/page.tsx            ->   route "/about"
app/blog/[slug]/page.tsx      ->   route "/blog/anything"
app/api/users/route.ts        ->   endpoint "/api/users"
```

Two rules explain almost everything in this note:

1. **Folders define route segments.** Nesting folders nests URL segments.
2. **Special file names define behavior.** `page`, `layout`, `loading`, `error`, `not-found`, `route` and a few others each have a fixed meaning. Any other file you put in a folder is just a file.

---

## 2. Top-Level Files and Folders

Here is a typical project root (verified from `create-next-app@15 --src-dir`):

```
my-app/
├── .next/                   build output (generated, gitignored)
├── node_modules/
├── public/                  static assets served from "/"
├── src/                     application source (optional folder)
│   └── app/                 App Router
├── .env                     environment variables (shared defaults)
├── .env.local               local secrets (gitignored)
├── .gitignore
├── eslint.config.mjs        lint configuration
├── next-env.d.ts            Next.js types (generated, do not edit)
├── next.config.ts           framework configuration
├── package.json
├── tsconfig.json
└── middleware.ts            optional, request interception (see note 09)
```

| Item | Purpose |
| --- | --- |
| `app/` | App Router routes, layouts and UI |
| `pages/` | Pages Router (legacy; can coexist with `app/`) |
| `public/` | Static files: images, `robots.txt`, `favicon` fallbacks |
| `src/` | Optional wrapper for `app/`, `pages/`, components, lib |
| `next.config.ts` | Framework config |
| `middleware.ts` | Runs before requests (at project root or inside `src/`) |
| `instrumentation.ts` | Hook for monitoring/OpenTelemetry at server startup |
| `.env*` | Environment variables |
| `next-env.d.ts` | Type references; regenerated automatically |
| `tsconfig.json` | TypeScript config with path aliases |

---

## 3. The app Directory

The `app/` directory is the heart of the App Router. Everything under it participates in routing.

```
app/
├── layout.tsx          root layout (required)
├── page.tsx            "/"
├── globals.css
├── favicon.ico
├── about/
│   └── page.tsx        "/about"
├── blog/
│   ├── page.tsx        "/blog"
│   └── [slug]/
│       └── page.tsx    "/blog/:slug"
└── api/
    └── health/
        └── route.ts    "/api/health"
```

Key characteristics:

- **Server Components by default.** Every file in `app/` is a Server Component unless it has `"use client"` at the top.
- **Nested by folder.** A folder = a URL segment.
- **Required root layout.** `app/layout.tsx` must exist and must render `<html>` and `<body>`.
- **Coexists with `pages/`.** A migration can happen route by route. The same URL must not be defined in both.

---

## 4. Folders Are Routes, page.tsx Makes Them Public

A folder alone does **not** create a public URL. A route becomes accessible only when the folder contains a `page.tsx` (or a `route.ts`).

```
app/
├── dashboard/
│   ├── page.tsx           "/dashboard"       public
│   ├── settings/
│   │   └── page.tsx       "/dashboard/settings"  public
│   └── components/
│       └── Chart.tsx      NOT a route, just a file
```

This is the foundation of **colocation**: you can safely put components, tests and helpers beside the route they belong to, because only `page` and `route` files are exposed.

A folder with `page.tsx` **and** `route.ts` at the same level is an error. Both would answer the same URL for GET.

---

## 5. Special Files Overview

| File | Purpose | Component type |
| --- | --- | --- |
| `layout.tsx` | Shared UI wrapping a segment and its children | Server (can be Client) |
| `page.tsx` | Unique UI for a route; makes it public | Server (can be Client) |
| `loading.tsx` | Instant loading UI shown via Suspense | Server (can be Client) |
| `error.tsx` | Error boundary UI for a segment | **Client** (required) |
| `global-error.tsx` | Error boundary for the root layout | **Client** (required) |
| `not-found.tsx` | UI for `notFound()` and unmatched URLs | Server (can be Client) |
| `template.tsx` | Like layout but re-mounts on navigation | Server (can be Client) |
| `default.tsx` | Fallback for parallel routes | Server |
| `route.ts` | HTTP endpoint (Route Handler) | n/a (no UI) |
| `middleware.ts` | Request interception (root level) | n/a |

All of these accept `.js`, `.jsx`, `.ts` or `.tsx` (except `route` and `middleware`, which are `.js`/`.ts`).

---

## 6. page.tsx

A `page` file exports a React component as its **default export**. This is the UI users see at that URL.

```tsx
// app/page.tsx  ->  "/"
export default function HomePage() {
  return <h1>Home</h1>;
}
```

### Props a page receives

In Next.js 15 a page receives `params` and `searchParams` **as Promises**:

```tsx
// app/blog/[slug]/page.tsx
type Props = {
  params: Promise<{ slug: string }>;
  searchParams: Promise<{ [key: string]: string | string[] | undefined }>;
};

export default async function BlogPost({ params, searchParams }: Props) {
  const { slug } = await params;
  const { ref } = await searchParams;
  return (
    <article>
      <h1>Post: {slug}</h1>
      <p>Referrer: {ref}</p>
    </article>
  );
}
```

This was verified in a real build: a page with `params: Promise<{ slug: string }>` compiled and rendered correctly.

### Other exports from a page file

Pages can also export configuration and helper functions:

```tsx
export const metadata = { title: "Blog" };               // static metadata
export async function generateMetadata() { /* ... */ }   // dynamic metadata
export async function generateStaticParams() { /* ... */ } // build-time params
export const dynamic = "force-dynamic";                  // rendering behavior
export const revalidate = 60;                            // ISR interval, seconds
```

**Only the default export is a component.** Exporting arbitrary other names (like a helper function) from `page.tsx` can fail the build because Next.js validates which exports are allowed there. Keep helpers in separate files.

### A page must return UI

A page file must have a default export. Without one, the route is invalid and the build errors.

---

## 7. layout.tsx

A layout is UI shared by a route segment and everything beneath it. It receives a `children` prop, which is the nested page or nested layout.

```tsx
// app/dashboard/layout.tsx
export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <section>
      <nav>Dashboard navigation</nav>
      <div>{children}</div>
    </section>
  );
}
```

Important behavior:

- **Persistent.** When you navigate between pages under the same layout, the layout does **not** re-render or lose state.
- **Nested.** Layouts wrap each other from the root down.
- **No access to its own child segments' params.** A layout cannot read the URL segment below it, only its own and its parents' params.
- **Cannot read `searchParams`.** Because it does not re-render on navigation, it would show stale values. Read them in a page or a Client Component using `useSearchParams`.
- **Cannot pass data to children via props.** Share data by fetching again (requests are deduplicated), or via React context in a Client Component provider.

### The root layout

```tsx
// app/layout.tsx
import type { Metadata } from "next";
import "./globals.css";

export const metadata: Metadata = {
  title: { default: "My Site", template: "%s | My Site" },
  description: "Learning Next.js",
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

Rules for the root layout:

1. Required.
2. Must define `<html>` and `<body>`.
3. Is a Server Component by default.
4. Does not re-mount across navigations.
5. Multiple root layouts are possible using route groups (see `02-nextjs-routing.md`).

Layout details, templates and navigation are expanded in `03-nextjs-layouts-templates-and-navigation.md`.

---

## 8. loading.tsx

`loading.tsx` creates an **instant loading state** for a segment. Behind the scenes Next.js wraps the page in a React `<Suspense>` boundary whose fallback is your loading component.

```tsx
// app/dashboard/loading.tsx
export default function Loading() {
  return <p>Loading dashboard...</p>;
}
```

```tsx
// app/dashboard/page.tsx
async function getStats() {
  await new Promise((r) => setTimeout(r, 2000)); // simulate slow query
  return { users: 42 };
}

export default async function Dashboard() {
  const stats = await getStats();
  return <p>Users: {stats.users}</p>;
}
```

What happens when a user navigates to `/dashboard`:

1. The layout and `loading.tsx` render immediately.
2. The server streams the real page content when `getStats()` resolves.
3. The loading UI is replaced.

Structure the effective tree looks like this:

```tsx
<Layout>
  <Suspense fallback={<Loading />}>
    <Page />
  </Suspense>
</Layout>
```

Because the layout sits **outside** the Suspense boundary, shared navigation stays interactive during loading.

---

## 9. error.tsx

`error.tsx` is a React **error boundary** for a segment. If anything in that segment's page or children throws, the error UI renders instead, while layouts above it stay intact.

It **must be a Client Component** because error boundaries rely on class component lifecycles and the reset callback.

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
    console.error(error); // send to your logging service
  }, [error]);

  return (
    <div>
      <h2>Something went wrong</h2>
      <button onClick={() => reset()}>Try again</button>
    </div>
  );
}
```

- `error`: the thrown error. In production, server errors are replaced with a generic message and a `digest` hash so sensitive details never reach the browser. Use the digest to find the real log on the server.
- `reset`: re-renders the segment to try recovering.

### Scope

```
app/
├── layout.tsx
├── error.tsx           catches errors from page.tsx and children, but NOT from layout.tsx beside it
├── page.tsx
└── dashboard/
    ├── layout.tsx
    ├── error.tsx       catches errors from dashboard/page.tsx and deeper
    └── page.tsx
```

An `error.tsx` does not catch errors thrown by the `layout.tsx` in the **same** segment, because the boundary sits inside that layout. To catch root layout errors use `global-error.tsx`.

### global-error.tsx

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
    // global-error replaces the root layout, so it must define html and body
    <html>
      <body>
        <h2>Something went very wrong</h2>
        <button onClick={() => reset()}>Try again</button>
      </body>
    </html>
  );
}
```

`global-error.tsx` replaces the **root layout** when triggered, so it must include `<html>` and `<body>`. It is only active in production builds.

---

## 10. not-found.tsx

Used in two situations:

1. You call `notFound()` from `next/navigation`.
2. A URL matches no route (the root-level `app/not-found.tsx` handles that).

```tsx
// app/not-found.tsx
import Link from "next/link";

export default function NotFound() {
  return (
    <div>
      <h2>404 - Page not found</h2>
      <Link href="/">Return home</Link>
    </div>
  );
}
```

```tsx
// app/blog/[slug]/page.tsx
import { notFound } from "next/navigation";

async function getPost(slug: string) {
  const res = await fetch(`https://example.com/api/posts/${slug}`);
  if (!res.ok) return null;
  return res.json();
}

export default async function Post({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;
  const post = await getPost(slug);
  if (!post) notFound(); // renders the nearest not-found.tsx, status 404

  return <h1>{post.title}</h1>;
}
```

- `notFound()` throws a special error; code after it does not run.
- The nearest `not-found.tsx` up the tree is used. A segment-level one (`app/blog/not-found.tsx`) can customize the message for that section.
- Status code is `404`. Streaming caveat: if headers were already sent, Next.js injects a `noindex` meta tag instead.
- Without a custom file, Next.js shows a default 404 page (we saw `/_not-found` in the build output).

---

## 11. route.ts

A **Route Handler** defines an HTTP endpoint using the Web `Request` and `Response` APIs. It replaces `pages/api` from the Pages Router.

```ts
// app/api/health/route.ts
import { NextResponse } from "next/server";

export async function GET() {
  return NextResponse.json({ status: "ok", time: new Date().toISOString() });
}

export async function POST(request: Request) {
  const body = await request.json();
  return NextResponse.json({ received: body }, { status: 201 });
}
```

Rules:

- Supported methods: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`.
- A `route.ts` cannot live in the same folder as a `page.tsx`.
- It has no UI and no layout.
- In Next.js 15, `GET` handlers are **not cached** by default (they were in 14).
- Dynamic params are a Promise: `{ params }: { params: Promise<{ id: string }> }`.

Deep dive: `08-nextjs-route-handlers-and-apis.md`.

---

## 12. template.tsx, default.tsx and Other Conventions

### template.tsx

Works like a layout but **creates a new instance on every navigation**: state resets, effects re-run, DOM is re-created.

```tsx
// app/template.tsx
export default function Template({ children }: { children: React.ReactNode }) {
  return <div className="animate-in">{children}</div>;
}
```

When both exist, the order is `layout > template > page`. Use templates for enter/exit animations, per-page analytics logging in `useEffect`, or resetting state per navigation. Covered in `03-nextjs-layouts-templates-and-navigation.md`.

### default.tsx

A fallback for **parallel routes** (`@slot` folders) when Next.js cannot recover the slot's active state, for instance after a hard reload. Covered in `02-nextjs-routing.md`.

### Other reserved names

| File | Purpose |
| --- | --- |
| `instrumentation.ts` | Runs once at server start (monitoring) |
| `middleware.ts` | Runs per request before routing (renamed `proxy.ts` in v16) |
| `opengraph-image.tsx`, `twitter-image.tsx` | Generate social images |
| `icon.tsx`, `apple-icon.tsx`, `favicon.ico` | Generate icons |
| `sitemap.ts`, `robots.ts`, `manifest.ts` | Generate SEO files |

---

## 13. Component Hierarchy and Rendering Order

For a given route segment, Next.js composes the special files in a fixed order, from outermost to innermost:

```
layout.tsx
  template.tsx
    error.tsx            (ErrorBoundary)
      loading.tsx        (Suspense)
        not-found.tsx    (ErrorBoundary for notFound)
          page.tsx  or  nested layout.tsx
```

As JSX:

```tsx
<Layout>
  <Template>
    <ErrorBoundary fallback={<Error />}>
      <Suspense fallback={<Loading />}>
        <ErrorBoundary fallback={<NotFound />}>
          <Page />
        </ErrorBoundary>
      </Suspense>
    </ErrorBoundary>
  </Template>
</Layout>
```

For nested segments, the entire stack repeats inside the parent's `Page` slot:

```
app/layout            -> wraps everything
  app/dashboard/layout    -> wraps dashboard/*
    app/dashboard/settings/page
```

Memorize this order. It explains why an `error.tsx` cannot catch errors from the layout beside it (the layout is outside the boundary) and why a `loading.tsx` does not hide the layout.

---

## 14. The src Directory

`src/` is an **optional** wrapper. It separates application code from configuration at the project root.

```
my-app/
├── src/
│   ├── app/
│   ├── components/
│   ├── lib/
│   └── hooks/
├── public/
├── next.config.ts
├── package.json
└── tsconfig.json
```

Rules:

- If you use `src/`, then `app/` (and `pages/`) must be **inside** `src/`. If both `app/` at root and `src/app` exist, the root one is ignored.
- Config files stay at the root: `next.config.ts`, `package.json`, `tsconfig.json`, `.env*`.
- `public/` stays at the root, not in `src/`.
- `middleware.ts` goes in `src/` if you use `src/`, otherwise at the root.
- The `@/*` alias should point to `./src/*`.

Whether to use `src/` is a matter of preference. It helps tooling and reading, since root-level clutter is mostly config.

---

## 15. The public Folder and Static Assets

Files in `public/` are served from the site root at the URL `/filename`. Next.js does no processing on them.

```
public/
├── logo.svg          -> /logo.svg
├── robots.txt        -> /robots.txt
└── images/
    └── hero.jpg      -> /images/hero.jpg
```

```tsx
import Image from "next/image";

export default function Hero() {
  return <Image src="/images/hero.jpg" alt="Hero" width={1200} height={600} priority />;
}
```

Rules:

- **Do not include `public` in the URL.** It is `/images/hero.jpg`, not `/public/images/hero.jpg`.
- **No file with the same name as a route.** A `public/about` file and `app/about/page.tsx` conflict.
- Only assets present at **build time** are guaranteed to be served in production. Files added to `public/` while the server runs are not picked up. Use a CDN or object storage for user uploads.
- Files are cached aggressively only if you add headers; hash-named files in `.next/static` are cached automatically.

### Importing assets instead

You can also import images from inside `src/`, which gives Next.js the dimensions at build time:

```tsx
import Image from "next/image";
import logo from "@/assets/logo.png";

export default function Header() {
  return <Image src={logo} alt="Logo" placeholder="blur" />;
}
```

---

## 16. Colocation

**Colocation** means keeping files that belong together near each other. Because only `page` and `route` files create URLs, you can safely place related files inside route folders.

```
app/
└── dashboard/
    ├── page.tsx
    ├── loading.tsx
    ├── DashboardChart.tsx      component used only here
    ├── data.ts                 data helpers only for this route
    ├── actions.ts              Server Actions for this route
    └── page.test.tsx           test next to the code
```

None of `DashboardChart.tsx`, `data.ts`, `actions.ts` become routes. This is a significant difference from the Pages Router, where every file in `pages/` became a route.

### Benefits

- Feature code stays together; deleting a route deletes its helpers.
- Imports are short (`./DashboardChart`).
- Easy to see what belongs to what.

### Trade-off

Deep nesting can make shared code hard to find. A good rule: **colocate until two routes need it, then move it to a shared folder** (`components/`, `lib/`).

---

## 17. Private Folders

Prefix a folder name with an **underscore** to mark it **private**. Next.js excludes it and all its children from routing.

```
app/
├── _components/          private: not routable
│   └── Button.tsx
├── _lib/
│   └── format.ts
├── dashboard/
│   ├── _parts/
│   │   └── Sidebar.tsx
│   └── page.tsx
└── page.tsx
```

Use cases:

- Clearly separating UI logic from routing logic.
- Consistent organization in a project and across a team.
- Avoiding future naming conflicts with Next.js file conventions.
- Grouping files in an editor (underscore folders sort to the top).

If you need a URL segment that actually begins with an underscore, encode it: `%5Ffolder` -> `/_folder`.

Private folders are optional. Since only `page` and `route` are routable, a plain `components/` folder inside `app/` is also safe. Private folders just make the intent explicit.

---

## 18. Route Groups in Brief

Wrap a folder name in **parentheses** to organize routes without changing the URL.

```
app/
├── (marketing)/
│   ├── about/page.tsx        "/about"
│   └── pricing/page.tsx      "/pricing"
├── (shop)/
│   ├── layout.tsx            layout for shop pages only
│   └── cart/page.tsx         "/cart"
└── layout.tsx
```

The `(marketing)` and `(shop)` names do not appear in URLs. Verified in a real build: `app/(shop)/cart/page.tsx` appeared as `/cart` in the route table.

Uses: different layouts for different sections, organizing by team or feature, multiple root layouts. Full detail in `02-nextjs-routing.md`.

---

## 19. Path Aliases

Deep relative imports like `../../../components/Button` are fragile. Path aliases let you import from a stable root.

### Default alias

`create-next-app` configures `@/*` in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

Usage:

```tsx
import Button from "@/components/Button";
import { formatDate } from "@/lib/format";
```

`baseUrl` is optional in modern TypeScript with `moduleResolution: "bundler"`; the generated tsconfig omits it and paths resolve relative to the tsconfig.

### Multiple aliases

```json
{
  "compilerOptions": {
    "paths": {
      "@/components/*": ["./src/components/*"],
      "@/lib/*": ["./src/lib/*"],
      "@/hooks/*": ["./src/hooks/*"],
      "@/styles/*": ["./src/styles/*"]
    }
  }
}
```

Or the simpler `"~/*": ["./src/*"]` if you prefer `~`.

### Notes

- Aliases work in both `tsconfig.json` and `jsconfig.json`. Next.js reads them automatically; no Webpack/Turbopack config required.
- Restart the dev server after editing paths.
- If you do not use `src/`, set `"@/*": ["./*"]`.
- ESLint's import plugin may need a resolver to understand aliases.
- Aliases are for **your** code. Packages still import by name.

### Absolute imports from baseUrl

Without aliases you can set `"baseUrl": "src"` and write `import Button from "components/Button"`. This is less explicit than `@/` and can clash with package names, so aliases are preferred.

---

## 20. Project Organization Strategies

Next.js is unopinionated about organization beyond routing files. Three common strategies:

### Strategy 1: Everything outside app

Keep `app/` purely for routing; put code in sibling folders.

```
src/
├── app/                routes only
├── components/
├── lib/
├── hooks/
└── types/
```

Good for: small to medium apps, easy mental model.

### Strategy 2: Shared folders inside app

Keep reusable code in a top-level folder inside `app/`, and route-specific code near the routes.

```
src/app/
├── _components/        shared UI
├── _lib/               shared helpers
├── dashboard/
│   ├── page.tsx
│   └── _components/    only for dashboard
└── page.tsx
```

### Strategy 3: Feature-based (split by feature)

`app/` holds thin route files that import from feature folders.

```
src/
├── app/
│   └── dashboard/page.tsx      imports from features/dashboard
├── features/
│   ├── dashboard/
│   │   ├── components/
│   │   ├── actions.ts
│   │   ├── queries.ts
│   │   └── types.ts
│   └── auth/
│       └── ...
└── shared/
    ├── ui/
    └── lib/
```

```tsx
// src/app/dashboard/page.tsx  (thin route file)
import { DashboardView } from "@/features/dashboard/components/DashboardView";

export default function Page() {
  return <DashboardView />;
}
```

Good for: large apps and teams. Architectural patterns are expanded in `21-nextjs-best-practices-and-architecture.md`.

### Naming conventions that are common

- Folders for routes: `kebab-case` (`user-settings`).
- Component files: `PascalCase.tsx`.
- Utility files: `camelCase.ts` or `kebab-case.ts`.
- Special files: always lowercase (`page.tsx`, `layout.tsx`).

---

## 21. Pages Router versus App Router

Both routers exist in Next.js 15. The App Router is recommended for all new work.

| Topic | Pages Router (`pages/`) | App Router (`app/`) |
| --- | --- | --- |
| Introduced | Next.js 1 | Next.js 13 (stable in 13.4) |
| Route file | Any file in `pages/` | `page.tsx` inside a folder |
| Components | Client-rendered with SSR (all hydrate) | Server Components by default |
| Data fetching | `getServerSideProps`, `getStaticProps`, `getInitialProps` | `async` components + `fetch`, Server Actions |
| Layouts | `_app.tsx` and `_document.tsx`, per-page `getLayout` | Nested `layout.tsx` files |
| Loading UI | Manual | `loading.tsx` + Suspense streaming |
| Error UI | `_error.tsx`, `404.tsx`, `500.tsx` | `error.tsx`, `not-found.tsx` |
| API | `pages/api/*.ts` | `route.ts` Route Handlers |
| Head/metadata | `next/head` | Metadata API |
| Colocation | Not possible (every file is a route) | Safe: only `page`/`route` are routable |
| Streaming | Limited | First class |
| React features | React 18 | React 19 (Server Components, Actions, `use`) |
| Router hooks import | `next/router` | `next/navigation` |

### Side-by-side example

Pages Router:

```tsx
// pages/posts/[id].tsx
import type { GetServerSideProps } from "next";

export const getServerSideProps: GetServerSideProps = async ({ params }) => {
  const res = await fetch(`https://example.com/api/posts/${params?.id}`);
  return { props: { post: await res.json() } };
};

export default function Post({ post }: { post: { title: string } }) {
  return <h1>{post.title}</h1>;
}
```

App Router:

```tsx
// app/posts/[id]/page.tsx
export default async function Post({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  const res = await fetch(`https://example.com/api/posts/${id}`);
  const post: { title: string } = await res.json();
  return <h1>{post.title}</h1>;
}
```

### Coexistence

You can have both `pages/` and `app/` in one project during migration. Rules:

- The same URL must not be handled by both.
- They have separate layout systems; moving between them causes a hard navigation.
- `next/router` only works in `pages/`; `next/navigation` only in `app/`.

Full coverage in `20-nextjs-pages-router.md`.

---

## 22. Metadata Files and Other Reserved Names

Files that Next.js picks up automatically, when placed in `app/` (or inside a segment to scope them):

| File | Effect |
| --- | --- |
| `favicon.ico` | Site icon (root of `app/`) |
| `icon.png` / `icon.tsx` | Icon for the segment |
| `apple-icon.png` | Apple touch icon |
| `opengraph-image.png` / `.tsx` | Open Graph social image |
| `twitter-image.png` / `.tsx` | Twitter card image |
| `robots.txt` / `robots.ts` | Crawler rules |
| `sitemap.xml` / `sitemap.ts` | Sitemap |
| `manifest.json` / `manifest.ts` | PWA manifest |

Example generated robots file:

```ts
// app/robots.ts
import type { MetadataRoute } from "next";

export default function robots(): MetadataRoute.Robots {
  return {
    rules: { userAgent: "*", allow: "/", disallow: "/private/" },
    sitemap: "https://example.com/sitemap.xml",
  };
}
```

More in `11-nextjs-metadata-and-seo.md`.

---

## 23. Common Mistakes

### 1. Forgetting `page.tsx`

A folder without `page.tsx` is not a route. `app/about/About.tsx` does nothing.

### 2. Wrong casing of special files

`Page.tsx` or `Layout.tsx` will not work. Special files are lowercase.

### 3. Putting `page.tsx` and `route.ts` together

They conflict. Put API handlers under an `api/` folder or a separate segment.

### 4. Using `error.tsx` without `"use client"`

Error boundaries must be Client Components; Next.js will error without the directive.

### 5. Expecting `error.tsx` to catch layout errors in the same folder

Move it one level up, or use `global-error.tsx` for the root.

### 6. Missing `<html>` and `<body>` in the root layout

Required. The root layout is the only place to render them.

### 7. Using `next/router` in the App Router

Use `next/navigation`: `useRouter`, `usePathname`, `useSearchParams`, `redirect`, `notFound`.

### 8. Adding extra exports to `page.tsx`

Exporting helper functions or constants not recognized by Next.js can fail the build. Put them in separate modules.

### 9. Putting `public` in asset URLs

Use `/logo.svg`, never `/public/logo.svg`.

### 10. Same URL in `app/` and `pages/`

They conflict and the build fails. Migrate a URL entirely.

### 11. Reading `searchParams` in a layout

Layouts do not receive `searchParams`. Use a page, or a Client Component with `useSearchParams`.

### 12. Treating `.next/` as source

It is output. Never commit it and never edit it.

---

## Quick Cheat Sheet

```
app/
├── layout.tsx              root layout (html + body) - required
├── page.tsx                "/"
├── loading.tsx             Suspense fallback for the segment
├── error.tsx               "use client" error boundary
├── global-error.tsx        root-level error boundary (html + body)
├── not-found.tsx           404 UI
├── template.tsx            layout that re-mounts per navigation
├── default.tsx             parallel route fallback
├── _private/               excluded from routing
├── (group)/                organizes routes, not in URL
├── [id]/                   dynamic segment
└── api/x/route.ts          HTTP endpoint
public/                     static files at "/"
src/                        optional wrapper; app/ goes inside
```

| Rule | Detail |
| --- | --- |
| Public route | Needs `page.tsx` or `route.ts` |
| Default component type | Server Component |
| Nesting order | layout > template > error > loading > not-found > page |
| `error.tsx` | Client Component; catches children, not same-segment layout |
| `global-error.tsx` | Must render `html` and `body` |
| `route.ts` | Cannot coexist with `page.tsx` in the same folder |
| Colocation | Safe; only `page` and `route` are routable |
| Private folder | `_name`, excluded from routing |
| Route group | `(name)`, not in URL |
| Alias | `@/*` maps to `./src/*` in tsconfig `paths` |
| Router hooks | `next/navigation` (App) vs `next/router` (Pages) |
| Public assets | `/file.png`, never `/public/file.png` |

---

## Practice Questions

**1. What two conditions must hold for a folder in `app/` to be a publicly accessible URL?**

<details>
<summary>Answer</summary>

The folder must be inside `app/` (nested segments map to URL parts) and must contain a `page.tsx` (or a `route.ts`). Without one of those, the folder is only a segment/organizational folder and is not routable.

</details>

**2. What is the render nesting order of the special files within one segment?**

<details>
<summary>Answer</summary>

layout, then template, then error boundary (`error.tsx`), then Suspense (`loading.tsx`), then not-found boundary, then `page.tsx` (or nested layout). Memorizing this explains which files can catch which errors.

</details>

**3. Why must `error.tsx` be a Client Component?**

<details>
<summary>Answer</summary>

It is a React error boundary and it receives a `reset` function that re-renders the segment on the client. Those features need client-side React, so the file must start with `"use client"`.

</details>

**4. An error is thrown inside `app/dashboard/layout.tsx`. Which files can catch it?**

<details>
<summary>Answer</summary>

Not `app/dashboard/error.tsx`, because that boundary sits inside the dashboard layout. The error bubbles up to the nearest `error.tsx` in a parent segment, such as `app/error.tsx`. An error in the root layout can only be caught by `app/global-error.tsx`.

</details>

**5. What happens when `page.tsx` and `route.ts` exist in the same folder?**

<details>
<summary>Answer</summary>

They conflict because both would handle requests to the same URL; Next.js reports an error. Put the API handler under a different segment such as `app/api/...`.

</details>

**6. What is the difference between a private folder and a route group?**

<details>
<summary>Answer</summary>

A private folder (`_name`) is excluded from routing entirely: nothing inside it is routable. A route group (`(name)`) is still part of the route tree but its name is omitted from the URL; it is used to organize routes and apply different layouts.

</details>

**7. You use `src/`. Where do `app/`, `public/` and `next.config.ts` go?**

<details>
<summary>Answer</summary>

`app/` goes inside `src/`. `public/` and `next.config.ts` stay at the project root, next to `package.json` and `tsconfig.json`.

</details>

**8. How do you define and use the alias `@/*` for a `src/` project?**

<details>
<summary>Answer</summary>

In `tsconfig.json`, set `"paths": { "@/*": ["./src/*"] }` under `compilerOptions`. Then import with `import Button from "@/components/Button"`. Restart the dev server after changing it.

</details>

**9. List four differences between the Pages Router and the App Router.**

<details>
<summary>Answer</summary>

Pages uses `getServerSideProps`/`getStaticProps` while App uses async Server Components; Pages has `_app`/`_document` while App has nested layouts; Pages can't colocate non-route files while App can; Pages uses `next/router` and `next/head` while App uses `next/navigation` and the Metadata API; App supports streaming, Server Components and React 19 features natively.

</details>

**10. Why does a layout not receive `searchParams`, and what do you do instead?**

<details>
<summary>Answer</summary>

Layouts persist across navigations and are not re-rendered when only the query string changes, so their `searchParams` would be stale. Read search parameters in `page.tsx` (where `searchParams` is a Promise in Next.js 15) or in a Client Component using the `useSearchParams` hook.

</details>
