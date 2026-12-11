# React with Next.js: SSR and Server Components

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Rendering Strategies: CSR, SSR, SSG, ISR](#1-rendering-strategies-csr-ssr-ssg-isr)
2. [Why Next.js](#2-why-nextjs)
3. [Creating a Next.js App and the App Router](#3-creating-a-nextjs-app-and-the-app-router)
4. [Routing: Pages, Dynamic Segments and Navigation](#4-routing-pages-dynamic-segments-and-navigation)
5. [Layouts, Templates and Special Files](#5-layouts-templates-and-special-files)
6. [Server Components vs Client Components](#6-server-components-vs-client-components)
7. [Data Fetching in Server Components](#7-data-fetching-in-server-components)
8. [Streaming, Suspense and Loading States](#8-streaming-suspense-and-loading-states)
9. [Server Actions and Forms](#9-server-actions-and-forms)
10. [Hydration](#10-hydration)
11. [Caching and Revalidation](#11-caching-and-revalidation)
12. [Route Handlers, Middleware and Metadata](#12-route-handlers-middleware-and-metadata)
13. [Static vs Dynamic Rendering and Rendering Modes](#13-static-vs-dynamic-rendering-and-rendering-modes)
14. [Images, Fonts and Performance Helpers](#14-images-fonts-and-performance-helpers)
15. [Environment Variables and Security](#15-environment-variables-and-security)
16. [Deployment](#16-deployment)
17. [Common Mistakes](#17-common-mistakes)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. Rendering Strategies: CSR, SSR, SSG, ISR

"Rendering" here means: where and when does your React code turn into HTML?

### Client-Side Rendering (CSR)

The server sends an almost empty HTML file plus a JavaScript bundle. The browser downloads JS, runs React, fetches data and builds the page.

```html
<!-- What the server sends in a classic SPA (Vite, Create React App) -->
<body>
  <div id="root"></div>
  <script src="/assets/app.js"></script>
</body>
```

- Pros: simple hosting (static files), rich interactivity, cheap server.
- Cons: blank page until JS loads, slower first paint, weaker SEO (crawlers may not wait), waterfalls (HTML, then JS, then data).

### Server-Side Rendering (SSR)

On every request the server runs React, produces full HTML and sends it. The browser shows content immediately, then JavaScript "hydrates" it to make it interactive.

- Pros: fast first content, good SEO, always fresh data, can use cookies and headers.
- Cons: server work per request, slower time to first byte (TTFB) than a static file, needs a running server.

### Static Site Generation (SSG)

The HTML is generated once at build time and served from a CDN.

- Pros: fastest possible, cheapest, very scalable.
- Cons: data is as old as the last build; changing content requires a rebuild; not suitable for per-user pages.

### Incremental Static Regeneration (ISR)

SSG plus a refresh timer. A page is static, but after N seconds the next request triggers regeneration in the background while the old page is still served.

- Pros: static speed with data that stays reasonably fresh without full rebuilds.
- Cons: a visitor may see stale content for up to one regeneration cycle.

### Comparison

| Strategy | HTML built | Fresh data | Speed | Good for |
|---|---|---|---|---|
| CSR | In the browser | Yes (client fetch) | Slow first paint | Dashboards behind login |
| SSR | Per request on the server | Always | Medium | Personalised or frequently changing pages |
| SSG | At build time | Only at build | Fastest | Docs, blogs, marketing pages |
| ISR | Build time + timed refresh | Fresh within an interval | Fast | Product catalogues, news lists |

### Mixing strategies

In Next.js you do not pick one strategy for the whole app. You pick per route, and in the App Router even per component. A product page can be static (ISR) while the cart badge is rendered on the client.

---

## 2. Why Next.js

React is a UI library. It does not give you routing, a server, bundling rules or data loading. Next.js is a framework that adds:

- File-system routing.
- Server rendering and static generation out of the box.
- React Server Components and Server Actions.
- Built-in optimisation for images, fonts and scripts.
- API endpoints (route handlers) in the same project.
- Caching and streaming.
- A deployment story (Vercel, Node server, Docker, static export).

Alternatives that solve similar problems: Remix / React Router framework mode, TanStack Start, Astro (content sites). The ideas in this note (server rendering, hydration, server vs client code) apply across all of them.

---

## 3. Creating a Next.js App and the App Router

```bash
npx create-next-app@latest my-app
# Choose: TypeScript, ESLint, Tailwind (optional), src/ directory, App Router, import alias
cd my-app
npm run dev        # http://localhost:3000
```

Scripts in `package.json`:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  }
}
```

### Two routers

| | App Router | Pages Router |
|---|---|---|
| Folder | `app/` | `pages/` |
| Components | Server Components by default | Client components only |
| Data | `async` components, `fetch` | `getServerSideProps`, `getStaticProps` |
| Layouts | Nested `layout.tsx` | `_app.tsx` / manual |
| Status | Recommended for new projects | Still supported |

These notes focus on the App Router.

### Typical structure

```text
my-app/
  app/
    layout.tsx          # root layout (required)
    page.tsx            # route "/"
    globals.css
    about/
      page.tsx          # route "/about"
    blog/
      page.tsx          # route "/blog"
      [slug]/
        page.tsx        # route "/blog/some-post"
    api/
      health/
        route.ts        # GET /api/health
  components/
  lib/
  public/               # static assets served from "/"
  next.config.ts
```

### A first page

```tsx
// app/page.tsx  -> route "/"
export default function HomePage() {
  return (
    <main>
      <h1>Welcome</h1>
      <p>This was rendered on the server.</p>
    </main>
  );
}
```

There is no `"use client"` here, so this is a Server Component: its code never ships to the browser and it can do server-only work.

---

## 4. Routing: Pages, Dynamic Segments and Navigation

### File conventions

- A folder is a URL segment.
- A folder becomes a public route only if it contains `page.tsx`.
- `route.ts` defines an HTTP endpoint instead of a page.

### Dynamic segments

```tsx
// app/blog/[slug]/page.tsx  -> /blog/hello-world
type Props = {
  params: Promise<{ slug: string }>;           // params is a Promise in Next.js 15+
  searchParams: Promise<{ [key: string]: string | string[] | undefined }>;
};

export default async function BlogPost({ params, searchParams }: Props) {
  const { slug } = await params;               // "hello-world"
  const { preview } = await searchParams;      // from ?preview=true
  return <h1>Post: {slug} {preview && "(preview)"}</h1>;
}
```

Reading `searchParams` makes the page dynamic (rendered per request) because the values are only known at request time.

### Other segment types

| Folder name | Meaning | Example URL |
|---|---|---|
| `[id]` | One dynamic segment | `/users/42` |
| `[...slug]` | Catch-all | `/docs/a/b/c` |
| `[[...slug]]` | Optional catch-all | `/docs` and `/docs/a/b` |
| `(marketing)` | Route group: organises files without changing the URL | `/about` |
| `_private` | Private folder, not routable | none |
| `@modal` | Parallel route slot | advanced layouts |

### Navigation

```tsx
import Link from "next/link";

export function Nav() {
  return (
    <nav>
      <Link href="/">Home</Link>
      <Link href="/blog/hello-world" prefetch>Post</Link>   {/* prefetches in the viewport */}
    </nav>
  );
}
```

Client Components can navigate programmatically:

```tsx
"use client";

import { useRouter, usePathname, useSearchParams } from "next/navigation";

export function Controls() {
  const router = useRouter();
  const pathname = usePathname();                // "/blog/hello-world"
  const searchParams = useSearchParams();        // read-only URLSearchParams

  return (
    <button onClick={() => router.push(`${pathname}?tab=2`)}>
      Go to tab 2 (now: {searchParams.get("tab") ?? "1"})
    </button>
  );
}
```

Server-side redirects and 404s:

```tsx
import { redirect, notFound } from "next/navigation";

export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const user = await getUser(id);
  if (!user) notFound();                         // renders the closest not-found.tsx
  if (!user.active) redirect("/inactive");       // sends an HTTP redirect
  return <p>{user.name}</p>;
}
```

### Static params (SSG for dynamic routes)

```tsx
// app/blog/[slug]/page.tsx
export async function generateStaticParams() {
  const posts = await fetch("https://api.example.com/posts").then((r) => r.json());
  return posts.map((p: { slug: string }) => ({ slug: p.slug }));
}
// These slugs are pre-rendered at build time.
```

---

## 5. Layouts, Templates and Special Files

### Root layout

Required. It wraps every page and must contain `<html>` and `<body>`.

```tsx
// app/layout.tsx
import type { Metadata } from "next";
import "./globals.css";

export const metadata: Metadata = {
  title: { default: "My Site", template: "%s | My Site" },
  description: "A Next.js app",
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <header>My Site</header>
        {children}
        <footer>(c) 2026</footer>
      </body>
    </html>
  );
}
```

### Nested layouts

A layout wraps its segment and everything below. Layouts preserve state and do not re-render when you navigate between their child pages.

```tsx
// app/dashboard/layout.tsx -> wraps /dashboard and /dashboard/settings
export default function DashboardLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="grid">
      <aside><Sidebar /></aside>
      <section>{children}</section>
    </div>
  );
}
```

### Templates

`template.tsx` is like a layout but is re-mounted on each navigation (state resets, effects re-run). Use it for enter animations or per-page analytics.

### Special files

| File | Purpose |
|---|---|
| `page.tsx` | The UI of a route |
| `layout.tsx` | Shared UI wrapper that persists |
| `template.tsx` | Wrapper that re-mounts on navigation |
| `loading.tsx` | Instant loading UI (wraps the page in `<Suspense>`) |
| `error.tsx` | Error boundary for the segment (must be a Client Component) |
| `global-error.tsx` | Error boundary for the root layout |
| `not-found.tsx` | UI for `notFound()` and unknown URLs |
| `route.ts` | HTTP endpoint |
| `middleware.ts` | Runs before a request completes (at the project root or `src/`) |
| `default.tsx` | Fallback for parallel routes |

### Component tree produced by the conventions

```text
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

### error.tsx

```tsx
// app/dashboard/error.tsx
"use client";                                    // required: error boundaries are class-based under the hood

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <div role="alert">
      <h2>Something went wrong</h2>
      <button onClick={() => reset()}>Try again</button>   {/* re-renders the segment */}
    </div>
  );
}
```

### loading.tsx

```tsx
// app/dashboard/loading.tsx
export default function Loading() {
  return <p>Loading dashboard...</p>;            // shown instantly while page.tsx awaits data
}
```

---

## 6. Server Components vs Client Components

This is the central idea of the App Router.

### Server Components (default)

- Run only on the server (at build time or per request).
- Their JavaScript is not sent to the browser, so bundles stay small.
- Can be `async`, can `await` data, read the database, the file system, secrets.
- Cannot use state, effects, refs-for-DOM, browser APIs, or event handlers.

```tsx
// app/products/page.tsx  (Server Component)
import { db } from "@/lib/db";

export default async function ProductsPage() {
  const products = await db.product.findMany();       // direct database access, never ships to the browser
  return (
    <ul>
      {products.map((p) => (
        <li key={p.id}>{p.name} - ${p.price}</li>
      ))}
    </ul>
  );
}
```

### Client Components

Add the `"use client"` directive at the very top of the file. The component and everything it imports become part of the client bundle. They are still pre-rendered to HTML on the server, then hydrated.

```tsx
// components/AddToCart.tsx
"use client";

import { useState } from "react";

export function AddToCart({ productId }: { productId: string }) {
  const [qty, setQty] = useState(1);                  // hooks work here
  return (
    <div>
      <input
        type="number"
        min={1}
        value={qty}
        onChange={(e) => setQty(Number(e.target.value))}
      />
      <button onClick={() => console.log("add", productId, qty)}>Add</button>
    </div>
  );
}
```

### When to use which

| Need | Use |
|---|---|
| Fetch data, access backend, secrets | Server |
| Keep large dependencies off the client (markdown parser, date library) | Server |
| `useState`, `useEffect`, `useReducer` | Client |
| `onClick`, `onChange` and other handlers | Client |
| Browser APIs (`localStorage`, `window`, geolocation) | Client |
| Context providers | Client |
| Custom hooks that use state or effects | Client |

### The boundary

`"use client"` marks a boundary: that file and all modules it imports are client code. You do not need to add it in every file below the boundary.

### Composition: pass Server Components as children

A Client Component cannot import a Server Component (it would become client code). But a Server Component can pass another Server Component as `children` or a prop.

```tsx
// components/Modal.tsx
"use client";
import { useState } from "react";

export function Modal({ children }: { children: React.ReactNode }) {
  const [open, setOpen] = useState(false);
  return (
    <>
      <button onClick={() => setOpen(true)}>Open</button>
      {open && <div role="dialog">{children}</div>}
    </>
  );
}
```

```tsx
// app/page.tsx  (Server Component)
import { Modal } from "@/components/Modal";
import { ServerContent } from "@/components/ServerContent";   // stays on the server

export default function Page() {
  return (
    <Modal>
      <ServerContent />        {/* rendered on the server, passed into the client Modal */}
    </Modal>
  );
}
```

### Keep client boundaries small

Push `"use client"` down to the leaves. Do not mark a whole page as client just because one button needs `onClick`.

```tsx
// Good: page stays on the server; only <LikeButton> is client code
export default async function Post({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const post = await getPost(id);
  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.body}</p>
      <LikeButton postId={id} />
    </article>
  );
}
```

### Props crossing the boundary must be serialisable

You can pass strings, numbers, booleans, arrays, plain objects, Dates, Maps, Sets, Promises and Server Actions. You cannot pass plain functions, class instances or JSX-returning callbacks from server to client.

```tsx
// Not allowed: server passes a plain function to a client component
<ClientButton onClick={() => console.log("hi")} />      // error

// Allowed: pass a Server Action instead (a function marked "use server")
<ClientButton action={saveAction} />
```

### Context providers

Context needs a Client Component. Wrap `children` inside it in the layout.

```tsx
// app/providers.tsx
"use client";
import { ThemeProvider } from "next-themes";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { useState } from "react";

export function Providers({ children }: { children: React.ReactNode }) {
  const [client] = useState(() => new QueryClient());   // one client per browser session
  return (
    <QueryClientProvider client={client}>
      <ThemeProvider attribute="class">{children}</ThemeProvider>
    </QueryClientProvider>
  );
}
```

```tsx
// app/layout.tsx
import { Providers } from "./providers";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" suppressHydrationWarning>
      <body><Providers>{children}</Providers></body>
    </html>
  );
}
```

### Keeping server-only code on the server

```bash
npm install server-only
```

```ts
// lib/secrets.ts
import "server-only";                  // importing this from a Client Component fails the build
export const apiKey = process.env.PAYMENT_SECRET_KEY!;
```

---

## 7. Data Fetching in Server Components

Server Components are `async` functions. Fetch right where the data is needed.

```tsx
// app/posts/page.tsx
type Post = { id: number; title: string };

export default async function PostsPage() {
  const res = await fetch("https://jsonplaceholder.typicode.com/posts");
  if (!res.ok) throw new Error("Failed to load posts");   // caught by error.tsx
  const posts: Post[] = await res.json();

  return (
    <ul>
      {posts.slice(0, 10).map((p) => <li key={p.id}>{p.title}</li>)}
    </ul>
  );
}
```

### Parallel fetching (avoid waterfalls)

```tsx
export default async function Dashboard() {
  // Sequential (slow): second request waits for the first
  // const user = await getUser();
  // const stats = await getStats();

  // Parallel: both start immediately
  const [user, stats] = await Promise.all([getUser(), getStats()]);

  return <Overview user={user} stats={stats} />;
}
```

### Fetching where it is used

Several components can fetch the same URL; Next.js de-duplicates identical `fetch` calls within a single render. For non-fetch sources (database, ORM) wrap with React's `cache`:

```tsx
import { cache } from "react";
import { db } from "@/lib/db";

export const getUser = cache(async (id: string) => {
  return db.user.findUnique({ where: { id } });           // runs once per request even if called 5 times
});
```

### Passing a promise to a Client Component

```tsx
// Server
export default function Page() {
  const commentsPromise = getComments();                   // not awaited
  return (
    <Suspense fallback={<p>Loading comments...</p>}>
      <Comments promise={commentsPromise} />
    </Suspense>
  );
}
```

```tsx
// Client
"use client";
import { use } from "react";

export function Comments({ promise }: { promise: Promise<Comment[]> }) {
  const comments = use(promise);                           // suspends until the promise resolves
  return <ul>{comments.map((c) => <li key={c.id}>{c.text}</li>)}</ul>;
}
```

### Client-side fetching still has a place

Use TanStack Query or SWR in Client Components for data that depends on user interaction after load: live search, infinite scroll, polling, optimistic mutation.

---

## 8. Streaming, Suspense and Loading States

Instead of waiting for the slowest query before showing anything, the server streams HTML in chunks. Fast parts appear first; slow parts fill in later.

```tsx
// app/dashboard/page.tsx
import { Suspense } from "react";

export default function Dashboard() {
  return (
    <main>
      <h1>Dashboard</h1>                                   {/* sent immediately */}
      <Suspense fallback={<p>Loading revenue...</p>}>
        <Revenue />                                        {/* slow: streams in later */}
      </Suspense>
      <Suspense fallback={<p>Loading orders...</p>}>
        <Orders />                                         {/* independent: streams when ready */}
      </Suspense>
    </main>
  );
}

async function Revenue() {
  const data = await slowRevenueQuery();                   // 2 seconds
  return <p>Revenue: {data.total}</p>;
}
```

### loading.tsx vs manual Suspense

- `loading.tsx` wraps the whole page: simple, but the whole route shows the fallback.
- Manual `<Suspense>` boundaries give fine-grained control: show the shell, stream each section.

### What users see

1. HTML shell and fallbacks arrive immediately.
2. As each async component finishes, the server sends a small script plus the HTML, and React swaps the fallback for the content.
3. Hydration proceeds selectively: interactive parts that are ready hydrate first.

### Streaming and status codes

Headers (including the status code) are sent first. If a streamed component fails after streaming begins, the status code is already 200; the error boundary handles the UI instead.

---

## 9. Server Actions and Forms

Server Actions are async functions that run on the server and can be called from forms or event handlers on the client. They replace many hand-written API endpoints for mutations.

### Defining an action

```tsx
// app/actions.ts
"use server";                                      // every export in this file is a Server Action

import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";
import { z } from "zod";
import { db } from "@/lib/db";

const schema = z.object({
  title: z.string().min(3, "Title must be at least 3 characters"),
});

export type FormState = { error?: string } | undefined;

export async function createPost(prevState: FormState, formData: FormData): Promise<FormState> {
  const parsed = schema.safeParse({ title: formData.get("title") });
  if (!parsed.success) {
    return { error: parsed.error.issues[0].message };   // returned to the client, no throw
  }

  await db.post.create({ data: { title: parsed.data.title } });

  revalidatePath("/posts");                              // refresh cached /posts
  redirect("/posts");                                    // navigate after success
}
```

### Using it in a form

```tsx
// app/posts/new/page.tsx
import { db } from "@/lib/db";
import { revalidatePath } from "next/cache";

export default function NewPost() {
  // Inline Server Action in a Server Component.
  // Works even with JavaScript disabled: this is a real form post (progressive enhancement)
  async function save(formData: FormData) {
    "use server";
    await db.post.create({ data: { title: String(formData.get("title")) } });
    revalidatePath("/posts");
  }

  return (
    <form action={save}>
      <input name="title" />
      <button type="submit">Save</button>
    </form>
  );
}
```

### Pending state and errors with useActionState

```tsx
"use client";

import { useActionState } from "react";
import { useFormStatus } from "react-dom";
import { createPost, type FormState } from "@/app/actions";

function SubmitButton() {
  const { pending } = useFormStatus();                    // must be rendered inside the <form>
  return <button disabled={pending}>{pending ? "Saving..." : "Save"}</button>;
}

export function PostForm() {
  const [state, formAction] = useActionState<FormState, FormData>(createPost, undefined);

  return (
    <form action={formAction}>
      <input name="title" aria-describedby="title-error" />
      {state?.error && <p id="title-error" role="alert">{state.error}</p>}
      <SubmitButton />
    </form>
  );
}
```

### Calling an action from an event handler

```tsx
"use client";

import { useTransition } from "react";
import { deletePost } from "@/app/actions";

export function DeleteButton({ id }: { id: string }) {
  const [isPending, startTransition] = useTransition();

  return (
    <button
      disabled={isPending}
      onClick={() => startTransition(async () => { await deletePost(id); })}
    >
      {isPending ? "Deleting..." : "Delete"}
    </button>
  );
}
```

### Binding extra arguments

```tsx
// Server component
<form action={deletePost.bind(null, post.id)}>
  <button>Delete</button>
</form>

// actions.ts
export async function deletePost(id: string) {
  "use server";
  await db.post.delete({ where: { id } });
  revalidatePath("/posts");
}
```

### Security rules for Server Actions

A Server Action is a public HTTP endpoint. Treat it like an API route:

1. Always check authentication and authorisation inside the action.
2. Always validate input (Zod). `FormData` values are untrusted.
3. Never trust values from hidden inputs or bound arguments for permission decisions.
4. Do not return secrets or whole database rows; return only what the UI needs.

```tsx
"use server";
import { auth } from "@/lib/auth";

export async function deletePost(id: string) {
  const session = await auth();
  if (!session) throw new Error("Unauthorized");
  const post = await db.post.findUnique({ where: { id } });
  if (post?.authorId !== session.user.id) throw new Error("Forbidden");
  await db.post.delete({ where: { id } });
  revalidatePath("/posts");
}
```

---

## 10. Hydration

### What hydration is

1. The server renders components to HTML. The user sees a page (not yet interactive).
2. The browser downloads the JavaScript for Client Components.
3. React "hydrates": it walks the existing HTML, attaches event handlers and sets up state, reusing the existing DOM instead of rebuilding it.

```tsx
// Client side entry point (done for you by Next.js)
import { hydrateRoot } from "react-dom/client";
hydrateRoot(document.getElementById("root")!, <App />);
```

### Server Components are not hydrated

Only Client Components hydrate. Server Components produce an output (the RSC payload) that React uses to build the tree but they ship no component code to the browser. That is where the bundle savings come from.

### Hydration mismatch

If the HTML React produced on the client differs from what the server sent, React warns "Hydration failed because the server rendered HTML didn't match the client" and may discard the server HTML.

Typical causes:

```tsx
// 1. Values that differ between server and client
function Clock() {
  return <p>{new Date().toLocaleTimeString()}</p>;       // server time is not client time
}

// 2. Random values
<p>{Math.random()}</p>

// 3. Reading browser-only data during render
const theme = typeof window !== "undefined" ? localStorage.getItem("theme") : "light";

// 4. Invalid HTML nesting: <p><div>..</div></p> or <a> inside <a>
```

### Fixes

```tsx
"use client";
import { useEffect, useState } from "react";

// Render a stable value first, switch after mount
function Clock() {
  const [now, setNow] = useState<string | null>(null);

  useEffect(() => {
    setNow(new Date().toLocaleTimeString());              // effects run only on the client, after hydration
  }, []);

  return <p>{now ?? "--:--:--"}</p>;
}
```

```tsx
// useId produces the same id on server and client: use it instead of Math.random
const id = useId();

// For intentional differences on one element (dates, theme class)
<time suppressHydrationWarning>{new Date().toISOString()}</time>

// Skip server rendering of a browser-only widget
import dynamic from "next/dynamic";
const Map = dynamic(() => import("@/components/Map"), { ssr: false });   // inside a Client Component
```

### Selective hydration

With Suspense boundaries, React can hydrate parts of the page independently and prioritise the part the user interacts with. A click on a not-yet-hydrated area causes that area to hydrate first.

### Reducing hydration cost

- Keep Client Components small and leaf-like.
- Move static content into Server Components.
- Lazy-load heavy client widgets with `next/dynamic` or `React.lazy`.
- Avoid passing huge props from server to client (they are serialised into the page).

---

## 11. Caching and Revalidation

Next.js has several caching layers. Their defaults changed between versions (Next.js 15 made `fetch` and GET route handlers uncached by default, while older 13/14 projects cached them). Always check the docs for your version and opt in explicitly.

### Layers

| Layer | What it stores | Where | Purpose |
|---|---|---|---|
| Request memoization | Results of identical `fetch` calls in one render | Server, per request | Avoid duplicate requests in a tree |
| Data cache | Results of `fetch` / `unstable_cache` / `use cache` | Server, persistent | Avoid hitting the data source |
| Full route cache | Rendered HTML and RSC payload of static routes | Server, persistent | Serve static pages instantly |
| Router cache | RSC payloads of visited/prefetched routes | Browser, in memory | Instant back/forward navigation |

### Time-based revalidation (ISR)

```tsx
// Per fetch
const res = await fetch("https://api.example.com/products", {
  next: { revalidate: 3600 },          // cache for 1 hour, then refresh in the background
});

// Whole route segment
export const revalidate = 3600;        // top level of page.tsx or layout.tsx
```

### Opt out of caching

```tsx
await fetch(url, { cache: "no-store" });        // always fresh
export const dynamic = "force-dynamic";         // render the route per request
```

### On-demand revalidation

```tsx
// Tag the data when fetching
const res = await fetch("https://api.example.com/products", {
  next: { tags: ["products"] },
});

// Later, in a Server Action or route handler
import { revalidateTag, revalidatePath } from "next/cache";

export async function addProduct(data: FormData) {
  "use server";
  await saveProduct(data);
  revalidateTag("products");            // every fetch tagged "products" is refreshed
  revalidatePath("/products");          // or refresh a specific path
}
```

### Caching non-fetch data

```tsx
import { unstable_cache } from "next/cache";

const getCachedUsers = unstable_cache(
  async () => db.user.findMany(),
  ["users"],                            // cache key parts
  { revalidate: 60, tags: ["users"] }
);
```

Newer versions also provide the `"use cache"` directive (behind a flag at the time of writing) that marks a function or component as cacheable with `cacheLife` and `cacheTag`. Check the current Next.js documentation before adopting it.

### Router cache and `router.refresh()`

```tsx
"use client";
import { useRouter } from "next/navigation";

export function RefreshButton() {
  const router = useRouter();
  return <button onClick={() => router.refresh()}>Refresh</button>;  // re-fetch Server Components for this route
}
```

### Rules of thumb

- Public, rarely changing data: cache and revalidate by time or tag.
- Per-user data (cookies, headers, session): dynamic. Using `cookies()` or `headers()` opts the route into dynamic rendering.
- After every mutation, revalidate the affected tags or paths.
- When data looks stale in development or production, suspect caching first.

---

## 12. Route Handlers, Middleware and Metadata

### Route handlers

```ts
// app/api/todos/route.ts
import { NextResponse, type NextRequest } from "next/server";

export async function GET(request: NextRequest) {
  const q = request.nextUrl.searchParams.get("q") ?? "";
  const todos = await db.todo.findMany({ where: { title: { contains: q } } });
  return NextResponse.json(todos);
}

export async function POST(request: NextRequest) {
  const body = await request.json();
  const todo = await db.todo.create({ data: { title: String(body.title) } });
  return NextResponse.json(todo, { status: 201 });
}
```

Dynamic handler:

```ts
// app/api/todos/[id]/route.ts
export async function DELETE(
  _req: Request,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params;
  await db.todo.delete({ where: { id: Number(id) } });
  return new Response(null, { status: 204 });
}
```

Use route handlers for webhooks, third-party integrations and public APIs. For your own forms and mutations, Server Actions are usually simpler.

### Middleware

Runs before the request reaches a route. Good for redirects, auth gating, locale, headers.

```ts
// middleware.ts (project root or src/)
import { NextResponse, type NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const token = request.cookies.get("session")?.value;
  if (!token && request.nextUrl.pathname.startsWith("/dashboard")) {
    return NextResponse.redirect(new URL("/login", request.url));
  }
  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*"],         // only run for these paths
};
```

Middleware is a coarse gate. Still re-check authorisation in Server Components and actions that read data.

### Metadata and SEO

```tsx
// Static
export const metadata = {
  title: "About us",
  description: "Who we are",
  openGraph: { title: "About us", images: ["/og.png"] },
};

// Dynamic
import type { Metadata } from "next";

export async function generateMetadata(
  { params }: { params: Promise<{ slug: string }> }
): Promise<Metadata> {
  const { slug } = await params;
  const post = await getPost(slug);         // memoized with the page's own fetch
  return { title: post.title, description: post.excerpt };
}
```

Special metadata files: `app/sitemap.ts`, `app/robots.ts`, `app/opengraph-image.tsx`, `app/icon.png`.

---

## 13. Static vs Dynamic Rendering and Rendering Modes

In the App Router, each route is either rendered at build time (static) or per request (dynamic). Next.js decides automatically.

### What makes a route dynamic

- Using `cookies()`, `headers()` or `searchParams`.
- `fetch` with `cache: "no-store"` or `revalidate: 0`.
- `export const dynamic = "force-dynamic"`.
- A dynamic segment without `generateStaticParams` (rendered on demand, then cached if possible).

### Route segment config

```tsx
export const dynamic = "force-dynamic";      // or "auto" | "force-static" | "error"
export const revalidate = 60;                // seconds; or false (cache forever) | 0 (never)
export const dynamicParams = true;           // allow params not returned by generateStaticParams
export const runtime = "nodejs";             // or "edge"
```

### Reading the build output

```text
Route (app)                Size     First Load JS
┌ ○ /                      1.2 kB   95 kB        ○  static
├ ƒ /dashboard             3.4 kB   102 kB       ƒ  dynamic (server-rendered on demand)
├ ● /blog/[slug]           1.1 kB   94 kB        ●  SSG with generateStaticParams
```

### Partial Prerendering (PPR)

An evolving feature: a route has a static shell (served instantly from the CDN) and dynamic holes wrapped in `<Suspense>` that stream in per request. It combines the best of SSG and SSR. Check the Next.js docs for its current status in your version.

### Edge vs Node runtime

| | Node.js runtime | Edge runtime |
|---|---|---|
| APIs | Full Node API | Web-standard subset |
| Startup | Slower cold starts | Very fast |
| Location | Region | Close to the user |
| Use when | ORM, file system, heavy libs | Middleware, simple personalisation |

---

## 14. Images, Fonts and Performance Helpers

### next/image

```tsx
import Image from "next/image";

<Image
  src="/hero.jpg"
  alt="A mountain at sunrise"      // always provide meaningful alt
  width={1200}
  height={600}                     // reserves space: no layout shift
  priority                         // preload the LCP image only
  sizes="(max-width: 768px) 100vw, 1200px"
/>
```

Benefits: automatic resizing, modern formats (WebP/AVIF), lazy loading by default, layout shift prevention. Remote images need `images.remotePatterns` in `next.config.ts`.

### next/font

```tsx
// app/layout.tsx
import { Inter } from "next/font/google";

const inter = Inter({ subsets: ["latin"], display: "swap" });  // self-hosted at build time

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" className={inter.className}>
      <body>{children}</body>
    </html>
  );
}
```

### next/script

```tsx
import Script from "next/script";

<Script src="https://example.com/analytics.js" strategy="afterInteractive" />
```

### Dynamic imports

```tsx
import dynamic from "next/dynamic";

const Chart = dynamic(() => import("@/components/Chart"), {
  loading: () => <p>Loading chart...</p>,
});
```

### Bundle analysis

```bash
npm install -D @next/bundle-analyzer
```

Use it to find large client dependencies; consider moving their usage to Server Components.

---

## 15. Environment Variables and Security

```bash
# .env.local  (never commit)
DATABASE_URL="postgres://..."
PAYMENT_SECRET_KEY="sk_live_..."
NEXT_PUBLIC_SITE_URL="https://example.com"
```

- Variables without a prefix are available only on the server.
- Variables starting with `NEXT_PUBLIC_` are inlined into the client bundle at build time and are public to everyone.
- Never put secrets in `NEXT_PUBLIC_` variables.
- Variable values are read at build time for statically rendered pages; changing them on the host requires a rebuild for client-inlined values.

### Validate configuration at startup

```ts
// lib/env.ts
import { z } from "zod";

const schema = z.object({
  DATABASE_URL: z.string().url(),
  NEXT_PUBLIC_SITE_URL: z.string().url(),
});

export const env = schema.parse(process.env);   // fails fast with a readable error
```

### Security checklist

1. Authenticate and authorise in every Server Action and route handler.
2. Validate all input with a schema.
3. Use `server-only` for modules that touch secrets.
4. Send cookies with `httpOnly`, `secure`, `sameSite`.
5. Set security headers (CSP, `X-Content-Type-Options`) in `next.config.ts` or middleware.
6. Do not render user HTML with `dangerouslySetInnerHTML` unless it is sanitised.
7. Keep dependencies updated; framework security patches matter.

---

## 16. Deployment

### Build and run

```bash
npm run build        # compiles, pre-renders static routes, prints the route table
npm run start        # starts the production Node server on port 3000
```

### Deployment options

| Option | How | Notes |
|---|---|---|
| Vercel | Connect the Git repo | Zero-config; all features (ISR, middleware, image optimisation) work |
| Node server / VM | `next build` + `next start` behind a reverse proxy | Full feature support; you manage scaling |
| Docker | Use `output: "standalone"` | Small image; runs anywhere containers run |
| Static export | `output: "export"` | Only static features; no Server Actions, no per-request SSR, no image optimiser by default |
| Other platforms | Netlify, Cloudflare, AWS (adapters or OpenNext) | Feature parity varies; read the adapter docs |

### Standalone Docker example

```ts
// next.config.ts
import type { NextConfig } from "next";

const config: NextConfig = {
  output: "standalone",
};
export default config;
```

```dockerfile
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
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public
EXPOSE 3000
CMD ["node", "server.js"]
```

### Production checklist

- Set all environment variables on the host (server-only and `NEXT_PUBLIC_`).
- Run `npm run build` in CI; fail the pipeline on type or lint errors.
- Configure a shared cache handler if you run several instances (the default ISR cache is on local disk).
- Add health checks (`/api/health`).
- Monitor errors (Sentry or similar) and Web Vitals (`useReportWebVitals`).
- Set a CDN in front of static assets (`/_next/static` are immutable and fingerprinted).

---

## 17. Common Mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Using `useState` in a Server Component | Build error: hooks only in Client Components | Add `"use client"` to a small leaf component |
| Marking the entire app `"use client"` | Large bundles, no server benefits | Push the directive to the leaves |
| Importing a Server Component into a Client Component | It silently becomes client code (and may fail on server-only imports) | Pass it as `children` |
| Secrets in `NEXT_PUBLIC_` variables | Secret visible in browser | Remove prefix; read on the server only |
| Accessing `window` during render | `window is not defined` on the server | Move to `useEffect` or `dynamic(..., { ssr: false })` |
| Hydration mismatch from dates or random values | Console warning, flicker | Render stable value first; update in effect |
| Sequential `await` calls | Slow pages (waterfall) | `Promise.all` or Suspense boundaries |
| Forgetting `await params` in Next.js 15+ | Type error or warning | `const { id } = await params;` |
| Not revalidating after mutation | Stale list after saving | `revalidatePath` / `revalidateTag` |
| Skipping auth in a Server Action | Anyone can call it with a crafted request | Check session and ownership inside the action |
| Passing functions as props to Client Components from the server | Serialisation error | Use Server Actions or move the function into the client file |
| `redirect()` inside `try/catch` | Redirect swallowed | `redirect` throws internally; call it outside `try` or rethrow |

---

## Quick Cheat Sheet

```text
Rendering
  CSR  -> browser builds the page      SSR -> server builds per request
  SSG  -> built at deploy time         ISR -> static + timed refresh (revalidate)

App Router files
  page.tsx layout.tsx template.tsx loading.tsx error.tsx not-found.tsx route.ts middleware.ts

Components
  default            -> Server Component (async, secrets, DB, zero client JS)
  "use client" top   -> Client Component (state, effects, events, browser APIs)
  Pass Server Components into Client Components via children

Data
  const data = await fetch(url, { next: { revalidate: 60, tags: ["x"] } });
  const [a, b] = await Promise.all([getA(), getB()]);
  <Suspense fallback={...}><SlowAsync /></Suspense>

Mutations
  "use server" function(formData) -> validate -> auth -> write -> revalidatePath/Tag
  Client: useActionState(action, initial)  useFormStatus()  useTransition()

Navigation
  <Link href>  useRouter().push  redirect()  notFound()  usePathname()  useSearchParams()

Caching
  revalidateTag("x")  revalidatePath("/p")  cache: "no-store"  export const dynamic = "force-dynamic"

Hydration
  Same HTML on server and client; use effects for browser-only values; suppressHydrationWarning only for known differences

Env
  secret -> server only;  NEXT_PUBLIC_* -> public in the browser

Deploy
  next build && next start | Vercel | Docker (output: "standalone") | static export (output: "export")
```

---

## Practice Questions

1. What is the difference between SSR and SSG, and when would you choose ISR instead?
2. What makes a component a Server Component in the App Router, and what can it do that a Client Component cannot?
3. Why can a Client Component not import a Server Component, and how do you combine them anyway?
4. What is hydration, and what causes a hydration mismatch?
5. How do you fetch two independent resources in a Server Component without creating a waterfall?
6. What does `loading.tsx` do, and how does it relate to `<Suspense>`?
7. Why must a Server Action always check authentication and validate input?
8. After a Server Action creates a record, how do you make a cached list page show it?
9. What is the difference between `NEXT_PUBLIC_API_URL` and `API_SECRET` in an environment file?
10. Why does `error.tsx` need `"use client"`, and what is `reset` for?

<details>
<summary>Answers</summary>

1. SSR renders HTML on the server for every request (always fresh, costs server time). SSG renders once at build time (fastest, can go stale). ISR is SSG with a revalidate interval or on-demand revalidation, so pages stay static and fast but refresh without a full rebuild; choose it for content that changes occasionally, such as product lists.
2. Any component without `"use client"` is a Server Component. It can be `async`, read databases, files and secrets directly, and ships no JavaScript to the browser. It cannot use state, effects, event handlers or browser APIs.
3. Importing it into a client file makes it part of the client bundle, so it would lose its server-only abilities. Instead, render both in a Server Component and pass the Server Component as `children` (or another prop) to the Client Component.
4. Hydration is React attaching event handlers and state to HTML that the server already rendered. A mismatch happens when the client render produces different markup than the server HTML, for example from `Date.now()`, `Math.random()`, `window`-dependent values, or invalid HTML nesting.
5. Start both promises together with `Promise.all([getA(), getB()])`, or put each in its own async component wrapped in `<Suspense>` so they load in parallel and stream independently.
6. `loading.tsx` is an instant fallback UI for a segment; Next.js automatically wraps the segment's `page` in a `<Suspense>` boundary using it. Manual `<Suspense>` gives finer control over individual sections.
7. A Server Action is exposed as a public HTTP endpoint and its arguments come from the client, so anyone can call it with crafted data. Check the session and ownership, and validate input (for example with Zod) inside the action.
8. Call `revalidatePath("/list")` or `revalidateTag("tag")` in the action after the write (and optionally `redirect`), so the next request regenerates the cached data.
9. `NEXT_PUBLIC_` variables are inlined into the browser bundle and are public. `API_SECRET` is only available in server code and never reaches the client.
10. Error boundaries rely on client-side state and lifecycle behaviour, so the file must be a Client Component. `reset()` asks React to re-render the segment, giving the user a way to retry after a transient error.

</details>
