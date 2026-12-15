# Next.js Server and Client Components

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [The Problem Server Components Solve](#1-the-problem-server-components-solve)
2. [The React Server Components Model](#2-the-react-server-components-model)
3. [Server Components by Default](#3-server-components-by-default)
4. [What Server Components Can and Cannot Do](#4-what-server-components-can-and-cannot-do)
5. [Client Components and use client](#5-client-components-and-use-client)
6. [The Client Boundary](#6-the-client-boundary)
7. [Choosing Between Server and Client](#7-choosing-between-server-and-client)
8. [How the Rendering Pipeline Works](#8-how-the-rendering-pipeline-works)
9. [Composition Rules](#9-composition-rules)
10. [Passing Server Components as Children](#10-passing-server-components-as-children)
11. [Passing Props Across the Boundary](#11-passing-props-across-the-boundary)
12. [Context Providers in Client Components](#12-context-providers-in-client-components)
13. [use server and Server Actions](#13-use-server-and-server-actions)
14. [The server-only and client-only Packages](#14-the-server-only-and-client-only-packages)
15. [Third-Party Libraries](#15-third-party-libraries)
16. [Data Fetching Patterns Across the Boundary](#16-data-fetching-patterns-across-the-boundary)
17. [Bundle Impact](#17-bundle-impact)
18. [Pushing the Client Boundary Down](#18-pushing-the-client-boundary-down)
19. [Streaming, Suspense and the use Hook](#19-streaming-suspense-and-the-use-hook)
20. [Security Considerations](#20-security-considerations)
21. [Hydration and Mismatches](#21-hydration-and-mismatches)
22. [Common Mistakes](#22-common-mistakes)
23. [Quick Cheat Sheet](#quick-cheat-sheet)
24. [Practice Questions](#practice-questions)

---

## 1. The Problem Server Components Solve

In a traditional React app every component is sent to the browser as JavaScript, executed there, and often fetches its data from the browser too. This leads to:

- **Large bundles**: libraries used to render static content (markdown parsers, date formatters, syntax highlighters) are downloaded by every visitor.
- **Waterfalls**: HTML, then JS, then API call, then render.
- **Exposed logic**: anything in the bundle is visible to the user, so secrets cannot live there.
- **Extra API layer**: you need an API just so the browser can ask the server for data the server already had access to.

**React Server Components (RSC)** let components run **only on the server**. They can read a database directly, use secrets, and render to a compact description. Their code is never sent to the browser.

Next.js App Router is the main production implementation of RSC. Compare with the companion note `../React-hooks/27-react-nextjs-ssr-and-server-components.md` for the React-side view.

---

## 2. The React Server Components Model

The component tree is split into two kinds:

| | Server Component | Client Component |
| --- | --- | --- |
| Runs on | Server only | Server (initial HTML) **and** browser |
| JavaScript sent to browser | **None** for itself | Yes, plus hydration |
| Can be `async` | Yes | No |
| Hooks `useState`, `useEffect`, etc. | No | Yes |
| Event handlers (`onClick`) | No | Yes |
| Browser APIs (`window`, `localStorage`) | No | Yes (in effects/handlers) |
| Can access DB, files, secrets | Yes | No |
| Can import Client Components | Yes | Yes |
| Can import Server Components | Yes | **No**, but can receive them as `children`/props |
| Default in `app/` | **Yes** | Needs `"use client"` |

Remember: "Client Component" does **not** mean "renders only in the browser". Client Components are also pre-rendered to HTML on the server for the first load; they just additionally ship JavaScript so they can become interactive (hydrate).

---

## 3. Server Components by Default

Everything in the `app/` directory is a Server Component unless marked otherwise. There is nothing to import or configure.

```tsx
// app/page.tsx - a Server Component
import { db } from "@/lib/db";

export default async function Home() {
  const posts = await db.post.findMany({ orderBy: { createdAt: "desc" }, take: 5 });

  return (
    <main>
      <h1>Recent posts</h1>
      <ul>
        {posts.map((p) => (
          <li key={p.id}>{p.title}</li>
        ))}
      </ul>
    </main>
  );
}
```

No `useEffect`, no loading state management, no API route. The database call runs on the server, and the browser receives only the resulting HTML/payload.

### Why this is powerful

1. **Direct backend access** inside components.
2. **Zero client JavaScript** for that component and for any imports used only by it.
3. **Secrets stay safe**: `process.env.DB_URL` is available, but never shipped.
4. **Better initial load**: HTML contains the data.
5. **Colocated data and UI**: no prop drilling from a distant fetch.

---

## 4. What Server Components Can and Cannot Do

### They can

```tsx
import fs from "node:fs/promises";
import { cookies, headers } from "next/headers";
import { db } from "@/lib/db";

export default async function Page() {
  const file = await fs.readFile("./data/info.txt", "utf8");     // filesystem
  const user = await db.user.findFirst();                         // database
  const token = process.env.API_SECRET;                           // secrets
  const cookieStore = await cookies();                            // request data
  const ua = (await headers()).get("user-agent");                 // headers
  const res = await fetch("https://api.example.com/data", {       // fetch
    headers: { Authorization: `Bearer ${token}` },
  });
  const data = await res.json();

  return <pre>{JSON.stringify({ file, user, ua, data }, null, 2)}</pre>;
}
```

### They cannot

```tsx
export default function Bad() {
  const [n, setN] = useState(0);                    // error: hooks with state
  useEffect(() => {}, []);                          // error: effects
  return <button onClick={() => setN(n + 1)}>{n}</button>; // error: event handlers
}
```

Using these in a Server Component produces a build/runtime error like:

```
You're importing a component that needs `useState`. This React Hook only works
in a Client Component. To fix, mark the file (or its parent) with the
"use client" directive.
```

Also not allowed in Server Components:

- `useContext`, `createContext` (context is a client feature), `useReducer`, `useRef` for DOM, `useLayoutEffect`.
- Browser-only APIs: `window`, `document`, `localStorage`, `navigator`.
- Class components with lifecycle (use function components).
- Custom hooks that depend on any of the above.

### What hooks are OK on the server?

Hooks that do not need client features, such as `use` (for promises), and `cache()` from React. Most hooks are client-only.

---

## 5. Client Components and use client

Add the directive `"use client"` **at the very top of the file**, before any imports, to mark a module as a client boundary.

```tsx
// src/components/Counter.tsx
"use client";

import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount((c) => c + 1)}>
      Count: {count}
    </button>
  );
}
```

Use it from a Server Component like any other component:

```tsx
// app/page.tsx (Server Component)
import Counter from "@/components/Counter";

export default function Home() {
  return (
    <main>
      <h1>Server-rendered heading</h1>
      <Counter />
    </main>
  );
}
```

### The directive rules

- It must be the **first statement** in the file (comments are allowed above it, imports are not).
- Use single or double quotes; backticks do not work.
- It applies to the **module** and everything it imports. You do not need `"use client"` in files imported by a client file; they become part of the client bundle automatically.
- It is **not** needed in files that are only imported by Client Components, but adding it is harmless.
- It does not mean "browser only". The component is still pre-rendered on the server.

### When you need it

You need a Client Component whenever you use:

| Need | Example |
| --- | --- |
| State | `useState`, `useReducer` |
| Effects | `useEffect`, `useLayoutEffect` |
| Event handlers | `onClick`, `onChange`, `onSubmit` |
| Browser APIs | `window`, `localStorage`, `IntersectionObserver`, geolocation |
| Refs to DOM | `useRef`, `useImperativeHandle` |
| Context consumption | `useContext` |
| Client-only hooks/libraries | `useRouter`, `usePathname`, Zustand, React Query |
| Interactivity libs | drag and drop, charts needing DOM, rich text editors |

---

## 6. The Client Boundary

`"use client"` creates a **boundary** in the module graph. The file with the directive and **everything it imports** is in the client bundle.

```
app/page.tsx                      Server
 ├── Header.tsx                   Server
 ├── ProductList.tsx              Server
 │     └── AddToCart.tsx          "use client"   <-- boundary
 │           ├── Button.tsx       client (imported by a client module)
 │           └── lodash           client bundle!
 └── Footer.tsx                   Server
```

Consequences:

- `Button.tsx` has no directive but is a client module because `AddToCart` imports it.
- The same `Button.tsx` imported from a Server Component runs as a Server Component. **Context decides**, not the file.
- `lodash` imported inside `AddToCart` goes to the browser. Imported in a Server Component it would not.

### Shared components

A component without hooks (a pure presentational one) can be imported from both worlds:

```tsx
// src/components/Badge.tsx - no directive, no hooks
export function Badge({ children }: { children: React.ReactNode }) {
  return <span className="badge">{children}</span>;
}
```

Imported in a server file it is a Server Component; imported in a client file it is part of the client bundle. This flexibility is intentional.

---

## 7. Choosing Between Server and Client

A simple decision guide:

| What you need | Use |
| --- | --- |
| Fetch data, access backend resources directly | Server |
| Keep secrets (tokens, API keys) off the client | Server |
| Reduce client JavaScript | Server |
| Render static, content-heavy UI | Server |
| Use heavy dependencies only for rendering | Server |
| Add interactivity (clicks, input, toggles) | Client |
| Use state or lifecycle effects | Client |
| Use browser-only APIs | Client |
| Use custom hooks relying on state/effects | Client |
| Use React context | Client |

### Rule of thumb

> Start with a Server Component. Add `"use client"` only to the **smallest** component that really needs interactivity.

### Example: a product card

```tsx
// ProductCard.tsx (Server): static markup, data
import { AddToCartButton } from "./AddToCartButton";

export function ProductCard({ product }: { product: { id: string; name: string; price: number } }) {
  return (
    <article>
      <h2>{product.name}</h2>
      <p>${product.price}</p>
      <AddToCartButton productId={product.id} />   {/* only this is client */}
    </article>
  );
}
```

```tsx
// AddToCartButton.tsx (Client): the only interactive part
"use client";

import { useState } from "react";

export function AddToCartButton({ productId }: { productId: string }) {
  const [added, setAdded] = useState(false);
  return (
    <button onClick={() => setAdded(true)} disabled={added}>
      {added ? "Added" : "Add to cart"}
    </button>
  );
}
```

---

## 8. How the Rendering Pipeline Works

Understanding the flow makes the rules logical.

### On the server

1. **React renders Server Components** into a special streamed format: the **RSC payload**. It contains the rendered output of Server Components, placeholders ("holes") where Client Components go, with references to their JS chunks, and the serialized props passed to them.
2. **Next.js uses the payload plus Client Components** to produce **HTML** for a fast non-interactive preview.

### On the client (first load)

3. The browser shows the **HTML** immediately.
4. The **RSC payload** reconciles the Server and Client trees.
5. **JavaScript for Client Components** loads and React **hydrates** them: attaches event handlers and state.

### On subsequent navigations

- Client Components are rendered **entirely on the client** (no server HTML step).
- Next.js fetches only a new RSC payload for the changed segments; no HTML is built again.
- Server Component output is merged into the existing React tree without losing client state.

```
Server:  Server Components --> RSC payload --> HTML (with Client Components pre-rendered)
Browser: HTML shown --> payload reconciles --> JS loads --> hydration --> interactive
```

### What the payload looks like (conceptually)

```
1:I["app/components/Counter.js", ["chunks/counter.js"], "default"]
0:["$","main",null,{"children":[["$","h1",null,{"children":"Server heading"}],
   ["$","$L1",null,{}]]}]
```

`$L1` is a reference to Client Component number 1 to be loaded and hydrated.

---

## 9. Composition Rules

### Rule 1: Server can import Client

```tsx
// Server
import Counter from "./Counter";            // client
export default function Page() { return <Counter />; }
```

### Rule 2: Client cannot import Server (directly)

```tsx
"use client";
import ServerThing from "./ServerThing";    // this becomes a CLIENT component now!

export default function Wrapper() {
  return <ServerThing />;
}
```

If `ServerThing` does `await db.query()` it will break. Once imported by a client module, a module is bundled for the client, with all its restrictions.

### Rule 3: Client can render Server Components passed as props

Pass them as `children` (or any prop) from a Server Component that owns the composition. See the next section.

### Rule 4: Props crossing the boundary must be serializable

Details in section 11.

### Rule 5: Once on the client, always on the client

Everything a Client Component imports is in the client bundle, and anything a Client Component renders by import is a Client Component. Only the "children" slot trick lets server-rendered content pass through.

### Visual summary

```
Server  -> Server    OK (import)
Server  -> Client    OK (import, render as child; pass serializable props)
Client  -> Client    OK
Client  -> Server    NOT via import
Client  -> Server    OK via props/children passed from a Server parent
```

---

## 10. Passing Server Components as Children

This is the **donut pattern**. A Client Component wraps content, and Server Components are slotted in from a parent that is a Server Component.

```tsx
// src/components/Modal.tsx
"use client";

import { useState } from "react";

export function Modal({ children }: { children: React.ReactNode }) {
  const [open, setOpen] = useState(false);

  return (
    <>
      <button onClick={() => setOpen(true)}>Open</button>
      {open && (
        <div role="dialog">
          {children}
          <button onClick={() => setOpen(false)}>Close</button>
        </div>
      )}
    </>
  );
}
```

```tsx
// src/components/Cart.tsx (Server Component)
import { db } from "@/lib/db";

export async function Cart() {
  const items = await db.cartItem.findMany();
  return (
    <ul>
      {items.map((i) => (
        <li key={i.id}>{i.name}</li>
      ))}
    </ul>
  );
}
```

```tsx
// app/page.tsx (Server Component) - composes them
import { Modal } from "@/components/Modal";
import { Cart } from "@/components/Cart";

export default function Page() {
  return (
    <Modal>
      <Cart />  {/* rendered on the server, passed as an already-rendered slot */}
    </Modal>
  );
}
```

Why it works: `page.tsx` renders `<Cart />` on the server **before** handing it to `Modal`. `Modal` receives it as opaque rendered output and just places it in the DOM. `Modal` never imports `Cart`, so `Cart` remains a Server Component and its code is never in the client bundle.

### Other slot props

Any prop can carry server-rendered elements:

```tsx
<Tabs
  tabs={[
    { label: "Overview", content: <Overview /> },   // Server Components
    { label: "Reviews", content: <Reviews /> },
  ]}
/>
```

As long as the Client Component receives elements (not functions or classes), this works.

### Layout example

A client layout shell with server pages inside:

```tsx
// app/dashboard/layout.tsx (Server)
import { Sidebar } from "@/components/Sidebar";   // Client (collapsible)

export default function Layout({ children }: { children: React.ReactNode }) {
  return <Sidebar>{children}</Sidebar>;           // pages stay Server Components
}
```

---

## 11. Passing Props Across the Boundary

Props passed from a Server Component to a Client Component are **serialized** and sent in the RSC payload. So they must be serializable.

### Allowed

| Type | Notes |
| --- | --- |
| Primitives: `string`, `number`, `boolean`, `null`, `undefined`, `bigint` | |
| Plain objects and arrays | of serializable values |
| `Date` | Becomes a `Date` on the client |
| `Map`, `Set`, `FormData`, typed arrays | Supported by React's serializer |
| `Promise` | Can be unwrapped with `use()` on the client |
| JSX elements (server-rendered) | As `children`/slot props |
| Server Actions (functions marked `"use server"`) | Passed as references |

### Not allowed

| Type | Why |
| --- | --- |
| Regular functions / callbacks | Cannot be serialized (code does not cross the boundary) |
| Class instances (custom classes) | Prototype and methods are lost |
| `Symbol` (non-registered), DOM nodes | Not serializable |
| Objects with circular references | Not serializable |

```tsx
// Server Component
export default function Page() {
  const handleClick = () => console.log("hi");
  return <ClientButton onClick={handleClick} />;   // error: functions cannot be passed
}
```

Error message pattern:

```
Error: Event handlers cannot be passed to Client Component props.
  <button onClick={function}> ...
If you need interactivity, consider converting part of this to a Client Component.
```

### Fix 1: define the handler in the Client Component

```tsx
"use client";
export function ClientButton({ label }: { label: string }) {
  return <button onClick={() => console.log("hi")}>{label}</button>;
}
```

### Fix 2: pass a Server Action

```tsx
// actions.ts
"use server";
export async function logClick() {
  console.log("clicked on the server");
}
```

```tsx
// Server Component
import { logClick } from "./actions";
import { ClientButton } from "./ClientButton";

export default function Page() {
  return <ClientButton action={logClick} />;   // allowed: Server Action reference
}
```

### Data minimization

Everything you pass as props is **visible** in the payload sent to the browser. Pass only what the client needs:

```tsx
// bad: leaks passwordHash and internal fields to the browser
const user = await db.user.findUnique({ where: { id } });
return <Profile user={user} />;

// good: select and map only public fields
return <Profile user={{ name: user.name, avatarUrl: user.avatarUrl }} />;
```

### Passing a Promise (streaming data to the client)

```tsx
// Server Component
import { Suspense } from "react";
import { Posts } from "./Posts";

export default function Page() {
  const postsPromise = getPosts();           // do NOT await
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Posts promise={postsPromise} />
    </Suspense>
  );
}
```

```tsx
// Posts.tsx (Client)
"use client";

import { use } from "react";

export function Posts({ promise }: { promise: Promise<{ id: number; title: string }[]> }) {
  const posts = use(promise);                 // suspends until resolved
  return (
    <ul>
      {posts.map((p) => (
        <li key={p.id}>{p.title}</li>
      ))}
    </ul>
  );
}
```

---

## 12. Context Providers in Client Components

React context requires client features (`createContext` and `useContext` do not work in Server Components). The standard approach is a **provider Client Component** that wraps `children`.

```tsx
// src/providers/ThemeProvider.tsx
"use client";

import { createContext, useContext, useState } from "react";

type Theme = "light" | "dark";
type ThemeCtx = { theme: Theme; toggle: () => void };

const ThemeContext = createContext<ThemeCtx | null>(null);

export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<Theme>("light");
  const toggle = () => setTheme((t) => (t === "light" ? "dark" : "light"));

  return (
    <ThemeContext.Provider value={{ theme, toggle }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error("useTheme must be used within ThemeProvider");
  return ctx;
}
```

```tsx
// app/layout.tsx (Server Component)
import { ThemeProvider } from "@/providers/ThemeProvider";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <ThemeProvider>{children}</ThemeProvider>
      </body>
    </html>
  );
}
```

```tsx
// src/components/ThemeButton.tsx (Client)
"use client";

import { useTheme } from "@/providers/ThemeProvider";

export function ThemeButton() {
  const { theme, toggle } = useTheme();
  return <button onClick={toggle}>Theme: {theme}</button>;
}
```

### Important points

- Render providers **as deep as possible** in the tree to let Next.js optimize static parts. Wrapping only `{children}` in the root layout is fine; Server Components passed as children stay Server Components.
- A Server Component **cannot read** context. If a server component needs a value (like the current user), fetch it with a cached function instead.
- Multiple providers can be combined in one `Providers` component:

```tsx
"use client";

import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { useState } from "react";
import { ThemeProvider } from "./ThemeProvider";

export function Providers({ children }: { children: React.ReactNode }) {
  const [client] = useState(() => new QueryClient());   // one client per browser session
  return (
    <QueryClientProvider client={client}>
      <ThemeProvider>{children}</ThemeProvider>
    </QueryClientProvider>
  );
}
```

- Do not create a module-level singleton store on the server that stores per-request data. Module state is shared across requests on the server, so that would leak data between users. Create per-request state in the client provider or use `cache()`.

### Seeding a provider from server data

```tsx
// app/layout.tsx
import { getSession } from "@/lib/session";
import { SessionProvider } from "@/providers/SessionProvider";

export default async function RootLayout({ children }: { children: React.ReactNode }) {
  const session = await getSession();            // runs on the server
  return (
    <html lang="en">
      <body>
        <SessionProvider initialSession={session}>{children}</SessionProvider>
      </body>
    </html>
  );
}
```

---

## 13. use server and Server Actions

`"use server"` marks **server functions** that a client can call, not Server Components. This is a very common confusion:

| Directive | Meaning |
| --- | --- |
| *(none)* | Server Component (default in `app/`) |
| `"use client"` | Marks a client module boundary |
| `"use server"` | Marks **Server Actions**: async functions that run on the server and can be called from the client |

### At file level

```ts
// app/actions.ts
"use server";

import { revalidatePath } from "next/cache";

export async function addTodo(formData: FormData) {
  const title = String(formData.get("title") ?? "");
  await db.todo.create({ data: { title } });
  revalidatePath("/todos");
}
```

All exports of the file become Server Actions. A `"use server"` file may export **only async functions**.

### Inline inside a Server Component

```tsx
export default function Page() {
  async function addTodo(formData: FormData) {
    "use server";
    await db.todo.create({ data: { title: String(formData.get("title")) } });
  }

  return (
    <form action={addTodo}>
      <input name="title" />
      <button type="submit">Add</button>
    </form>
  );
}
```

### Use from a Client Component

Import the action from a `"use server"` file (client files cannot define inline actions):

```tsx
"use client";

import { addTodo } from "@/app/actions";

export function TodoForm() {
  return (
    <form action={addTodo}>
      <input name="title" required />
      <button type="submit">Add</button>
    </form>
  );
}
```

Under the hood, Next.js creates an **HTTP POST endpoint** for each action. Actions are **public** endpoints: always validate input and check authorization inside them. Full coverage is in `07-nextjs-server-actions-and-forms.md`.

---

## 14. The server-only and client-only Packages

Because the same module can be imported accidentally from the wrong side, use marker packages to fail the build when it happens.

```bash
npm install server-only client-only
```

### server-only

```ts
// src/lib/data.ts
import "server-only";

export async function getSecretReport() {
  const res = await fetch("https://internal.example.com/report", {
    headers: { Authorization: `Bearer ${process.env.INTERNAL_TOKEN}` },
  });
  return res.json();
}
```

If a Client Component (directly or transitively) imports `data.ts`, the build fails with:

```
You're importing a component that imports server-only. It only works in a Server Component...
```

### client-only

```ts
// src/lib/analytics.ts
import "client-only";

export function track(event: string) {
  window.dispatchEvent(new CustomEvent("track", { detail: event }));
}
```

Importing this from a Server Component fails the build.

### Environment variables and the NEXT_PUBLIC_ prefix

- Variables **without** `NEXT_PUBLIC_` are available only on the server. In Client Components they are replaced with an empty string.
- Variables with `NEXT_PUBLIC_` are inlined into the client bundle at build time.

```ts
process.env.DATABASE_URL            // server only
process.env.NEXT_PUBLIC_SITE_URL    // available everywhere
```

### Taint APIs (experimental)

React's `experimental_taintObjectReference` and `experimental_taintUniqueValue` (enabled by `experimental.taint: true`) can block sensitive values from ever being passed to a Client Component. Treat them as a safety net, not a primary defense.

### Recommended structure

Put all database and secret-touching code in a `data-access` layer starting with `import "server-only"`. Server Components call it; Client Components never can.

---

## 15. Third-Party Libraries

Many libraries were written before Server Components and use hooks or browser APIs internally without a `"use client"` directive. Importing them directly in a Server Component produces an error like "createContext only works in Client Components".

### Fix: wrap in your own Client Component

```tsx
// src/components/Carousel.tsx
"use client";

import { Carousel } from "acme-carousel";

export default Carousel;
```

```tsx
// app/page.tsx (Server)
import Carousel from "@/components/Carousel";

export default function Page() {
  return <Carousel />;
}
```

Now the library lives on the client side and your page stays on the server.

### Libraries that work well on the server

Pure data/formatting libraries: `date-fns`, `zod`, markdown parsers (`marked`, `remark`), `lodash`-style utilities, syntax highlighters (`shiki`). Using them in Server Components keeps them out of the client bundle.

### Context providers from libraries

Libraries that need providers (theme, query, i18n, auth) must be wrapped in a Client Component provider, as shown in section 12.

### CSS-in-JS

Runtime CSS-in-JS (styled-components, Emotion) needs client rendering and extra registry setup for SSR; Server Components do not support them directly. Prefer CSS Modules, Tailwind or zero-runtime solutions. Covered in `10-nextjs-styling-fonts-and-images.md`.

### transpilePackages and serverExternalPackages

```ts
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  transpilePackages: ["some-esm-only-ui-lib"],       // compile node_modules code
  serverExternalPackages: ["sharp", "@prisma/client"], // do not bundle for the server
};

export default nextConfig;
```

`serverExternalPackages` replaced `experimental.serverComponentsExternalPackages` in 15.

---

## 16. Data Fetching Patterns Across the Boundary

### Preferred: fetch on the server, pass to the client

```tsx
// app/products/page.tsx (Server)
import { ProductFilter } from "./ProductFilter";

export default async function Products() {
  const products = await getProducts();
  return <ProductFilter products={products} />;
}
```

```tsx
// ProductFilter.tsx (Client)
"use client";

import { useState } from "react";

type Product = { id: string; name: string };

export function ProductFilter({ products }: { products: Product[] }) {
  const [q, setQ] = useState("");
  const visible = products.filter((p) => p.name.toLowerCase().includes(q.toLowerCase()));

  return (
    <>
      <input value={q} onChange={(e) => setQ(e.target.value)} />
      <ul>
        {visible.map((p) => (
          <li key={p.id}>{p.name}</li>
        ))}
      </ul>
    </>
  );
}
```

### Request deduplication

If a layout and a page both call the same `fetch` (same URL and options) or the same `cache()`-wrapped function, it only runs once per request:

```ts
import { cache } from "react";

export const getUser = cache(async (id: string) => {
  return db.user.findUnique({ where: { id } });
});
```

### When the client must fetch

For data that depends on client-side interaction (live search suggestions, polling, infinite scroll) use a Client Component with TanStack Query or SWR, or call a Route Handler or Server Action. See `05-nextjs-data-fetching-and-caching.md`.

### Parallel fetching

Avoid sequential awaits when queries are independent:

```tsx
export default async function Page() {
  const [user, posts] = await Promise.all([getUser(), getPosts()]);
  return <Dashboard user={user} posts={posts} />;
}
```

---

## 17. Bundle Impact

Server Components reduce the JavaScript users download because their code and server-only dependencies never ship.

### Example

```tsx
// Server Component: marked and sanitize-html stay on the server
import { marked } from "marked";
import sanitizeHtml from "sanitize-html";

export default async function Article({ markdown }: { markdown: string }) {
  const html = sanitizeHtml(await marked.parse(markdown));
  return <div dangerouslySetInnerHTML={{ __html: html }} />;
}
```

If this was a Client Component, both libraries (tens of KB) would be sent to every visitor.

### What costs client bytes

- Every `"use client"` file and **everything it imports**.
- The React runtime and Next.js client runtime (shared baseline, about 100 kB First Load JS in a fresh app, which we saw in a real build: `+ First Load JS shared by all 103 kB`).
- Hydration work on the main thread for each Client Component.

### Measuring

```bash
npm run build           # route table shows First Load JS per route
```

For detailed analysis use the bundle analyzer:

```bash
npm install -D @next/bundle-analyzer
```

```ts
// next.config.ts
import type { NextConfig } from "next";
import bundleAnalyzer from "@next/bundle-analyzer";

const withBundleAnalyzer = bundleAnalyzer({ enabled: process.env.ANALYZE === "true" });

const nextConfig: NextConfig = {};

export default withBundleAnalyzer(nextConfig);
```

```bash
ANALYZE=true npm run build
```

In Next.js 15.x with Turbopack there is also `next experimental-analyze` in newer releases. Check the docs for your version.

### Lazy loading Client Components

Defer heavy client code until needed:

```tsx
"use client";

import dynamic from "next/dynamic";

const Chart = dynamic(() => import("./Chart"), {
  loading: () => <p>Loading chart...</p>,
  ssr: false,   // skip server pre-render for browser-only libs
});

export function Report() {
  return <Chart />;
}
```

Notes:

- In Next.js 15, `ssr: false` is only allowed inside a **Client Component**; using it in a Server Component is an error.
- `React.lazy` with `<Suspense>` also works.
- Loading libraries on demand (`await import("big-lib")` inside an event handler) keeps them out of the initial bundle.

---

## 18. Pushing the Client Boundary Down

A common mistake is marking a large component (or an entire layout) with `"use client"` because **one small piece** needs state. That pulls everything it imports into the client bundle.

### Before

```tsx
// Page.tsx
"use client";   // whole page is client now

import { useState } from "react";
import { HeavyMarkdown } from "./HeavyMarkdown";   // big dependency now shipped
import { getPosts } from "./data";                  // cannot use server data

export default function Page() {
  const [liked, setLiked] = useState(false);
  return (
    <>
      <HeavyMarkdown />
      <button onClick={() => setLiked(!liked)}>Like</button>
    </>
  );
}
```

### After

```tsx
// Page.tsx (Server)
import { HeavyMarkdown } from "./HeavyMarkdown";   // stays on the server
import { LikeButton } from "./LikeButton";

export default function Page() {
  return (
    <>
      <HeavyMarkdown />
      <LikeButton />
    </>
  );
}
```

```tsx
// LikeButton.tsx
"use client";

import { useState } from "react";

export function LikeButton() {
  const [liked, setLiked] = useState(false);
  return <button onClick={() => setLiked(!liked)}>{liked ? "Liked" : "Like"}</button>;
}
```

### Other techniques

- **Extract leaf interactions** into tiny Client Components (buttons, inputs, toggles).
- **Use children/slot props** so client wrappers do not own static content.
- **Move state down** next to the part of the UI that uses it.
- **Use URL state** (search params) instead of client state when feasible; the server can render from it with no client JS.
- **Use native HTML** where possible: `<details>`, `<dialog>`, `<form action>`, CSS `:has`, no JS required.

---

## 19. Streaming, Suspense and the use Hook

Server Components can be slow because of data. Suspense lets you ship the rest of the page first.

```tsx
import { Suspense } from "react";

export default function Page() {
  return (
    <>
      <h1>Dashboard</h1>
      <Suspense fallback={<Skeleton />}>
        <SlowStats />
      </Suspense>
    </>
  );
}

async function SlowStats() {
  const stats = await getStats();    // maybe 2 seconds
  return <p>{stats.total}</p>;
}
```

### Client Components and Suspense

Client Components are rendered on the server first and can suspend as well. Use the React 19 `use()` hook to read a Promise or context:

```tsx
"use client";

import { use } from "react";

export function Comments({ commentsPromise }: { commentsPromise: Promise<string[]> }) {
  const comments = use(commentsPromise);
  return (
    <ul>
      {comments.map((c, i) => (
        <li key={i}>{c}</li>
      ))}
    </ul>
  );
}
```

`use()` can be called conditionally (unlike other hooks) and works with `<Suspense>` and error boundaries.

### Which Promise to pass?

Create the Promise in a **Server Component** and pass it down. Creating a new Promise inside a Client Component on each render causes an infinite loop of suspensions, so do not do that.

---

## 20. Security Considerations

Because the boundary decides what is sent to the browser, treat it as a **trust boundary**.

1. **Do not pass secrets or whole DB rows as props.** Props are visible in the payload.
2. **Use `server-only`** in modules that read secrets or perform privileged queries.
3. **Server Actions are public endpoints.** Validate inputs, authenticate and authorize every action; never trust arguments, even if your UI only passes certain values.
4. **Do not rely on layouts for authorization**: a layout does not re-run on every child navigation.
5. **Environment variables**: only `NEXT_PUBLIC_*` reach the browser. Never prefix a secret with `NEXT_PUBLIC_`.
6. **Do not store per-user data in module-level variables** on the server; they are shared across requests.
7. **Sanitize HTML** before `dangerouslySetInnerHTML`, on the server or client.
8. **Encoded closure variables in inline Server Actions**: variables captured by an inline action are encrypted before being sent to the client, but do not capture secrets anyway.

A pattern that centralizes safety is the **Data Access Layer (DAL)**:

```ts
// src/lib/dal.ts
import "server-only";
import { cache } from "react";
import { getSession } from "./session";
import { db } from "./db";

export const getCurrentUser = cache(async () => {
  const session = await getSession();
  if (!session) return null;
  const user = await db.user.findUnique({ where: { id: session.userId } });
  if (!user) return null;
  // return a DTO: only safe fields
  return { id: user.id, name: user.name, role: user.role };
});
```

See `12-nextjs-authentication.md` and `21-nextjs-best-practices-and-architecture.md`.

---

## 21. Hydration and Mismatches

**Hydration** attaches interactivity to server HTML. React expects the first client render of a Client Component to produce **exactly** the same markup as the server HTML. Differences cause a **hydration mismatch** warning and may re-render the whole tree.

### Common causes

| Cause | Example |
| --- | --- |
| Time or random values | `new Date().toLocaleTimeString()`, `Math.random()` in render |
| Browser-only branches | `typeof window !== "undefined" ? a : b` in render |
| Reading `localStorage` during render | Server has no storage |
| Invalid HTML nesting | `<div>` inside `<p>`, `<a>` inside `<a>` |
| Browser extensions modifying the DOM | Often harmless; shows in dev |
| Locale/timezone differences between server and browser | `toLocaleString()` |

### Fixes

```tsx
"use client";

import { useEffect, useState } from "react";

export function Clock() {
  const [now, setNow] = useState<string | null>(null);

  useEffect(() => {
    setNow(new Date().toLocaleTimeString());     // runs only on the client, after hydration
  }, []);

  return <time>{now ?? "..."}</time>;             // server and first client render match
}
```

Alternatives:

- `suppressHydrationWarning` on an element whose text intentionally differs (timestamps).
- `next/dynamic` with `ssr: false` for browser-only widgets.
- `useSyncExternalStore` with a `getServerSnapshot` for subscribed external values.

---

## 22. Common Mistakes

### 1. Adding `"use client"` to everything

You lose the benefits of Server Components. Start on the server and push the boundary down.

### 2. Using hooks or event handlers in a Server Component

Move the interactive part into a Client Component.

### 3. Importing a Server Component into a Client Component

It becomes a Client Component and breaks on server-only code. Pass it as `children` or a prop from a Server parent.

### 4. Passing functions as props from server to client

Not serializable. Define handlers on the client, or pass a Server Action.

### 5. Leaking sensitive data via props

Everything passed to a Client Component is in the browser payload. Map to a DTO.

### 6. Making a Client Component `async`

Not supported. Fetch on the server and pass data, or use `use()` / a data library.

### 7. `"use client"` not at the top

Placed after imports it is ignored. It must be the first statement.

### 8. Forgetting `"use server"` file exports must be async functions

Exporting constants or sync functions from a `"use server"` file fails.

### 9. Using `window` in a Server Component

`ReferenceError: window is not defined`. Use a Client Component and effects.

### 10. Context in a Server Component

`createContext` and `useContext` are not available. Use a Client provider or pass props.

### 11. Using `ssr: false` with `next/dynamic` in a Server Component

Error in Next.js 15. Move the dynamic call into a Client Component.

### 12. Module-level mutable state on the server

Shared among all users. Keep per-request state in function scope, `cache()`, or the client.

### 13. Third-party component without `"use client"`

Wrap it in your own client file.

### 14. Expecting `useState` to survive in a Server Component re-render

Server Components have no state. Persist via URL, DB, cookies or client state.

---

## Quick Cheat Sheet

```tsx
// Server Component (default): async, direct data access, no hooks/events
export default async function Page() {
  const data = await getData();
  return <ClientPart initial={data} />;
}

// Client Component
"use client";
import { useState } from "react";
export function ClientPart({ initial }: { initial: Data }) { /* hooks, events */ }

// Server Action
"use server";
export async function save(formData: FormData) { /* validate, authorize, mutate */ }

// Server-only guard
import "server-only";

// Slot pattern
<ClientShell><ServerContent /></ClientShell>

// Provider
<Providers>{children}</Providers>   // Providers is "use client"
```

| Question | Answer |
| --- | --- |
| Default type in `app/` | Server Component |
| Need state, effects, events, browser APIs | Client Component (`"use client"`) |
| Where does `"use client"` go | First line of the file, before imports |
| What is bundled for the client | The client file and everything it imports |
| Server imports Client | Allowed |
| Client imports Server | Not allowed (becomes client); pass as `children`/props instead |
| Props server -> client | Must be serializable; no plain functions |
| Functions you can pass | Server Actions |
| `"use server"` means | Server Actions (async functions), not Server Components |
| Context | Providers must be Client Components; Server Components cannot use context |
| Keep code server-only | `import "server-only"` |
| Secrets | Never `NEXT_PUBLIC_`; keep in server code |
| Third-party lib without directive | Wrap in a `"use client"` file |
| Reduce bundle | Push boundary down; use `next/dynamic`; keep heavy libs in Server Components |
| Async components | Only Server Components (or use `use()` in client) |

---

## Practice Questions

**1. What are the main differences between Server and Client Components in the App Router?**

<details>
<summary>Answer</summary>

Server Components run only on the server, can be `async`, can access databases, secrets and the filesystem, and send no JavaScript for themselves. Client Components (`"use client"`) are pre-rendered on the server then hydrated in the browser; they can use state, effects, event handlers and browser APIs, but cannot be async or access server-only resources.

</details>

**2. Where must `"use client"` be placed and what does it affect?**

<details>
<summary>Answer</summary>

It must be the first statement in the file, above all imports. It marks that module as a client boundary: the module and everything it imports (that is not already client) is included in the client bundle.

</details>

**3. Can a Client Component import a Server Component? What can you do instead?**

<details>
<summary>Answer</summary>

Not by import: an imported module becomes part of the client bundle and runs as a Client Component, which breaks server-only code. Instead, have a Server Component parent render both and pass the Server Component as `children` or another prop to the Client Component.

</details>

**4. Why does passing an `onClick` function from a Server Component to a Client Component fail, and what are two fixes?**

<details>
<summary>Answer</summary>

Props crossing the boundary must be serializable and plain functions are not (their code cannot be sent). Fixes: define the handler inside the Client Component, or pass a Server Action (a function in a `"use server"` module), which is serializable as a reference.

</details>

**5. How do you provide React context (such as a theme) in the App Router?**

<details>
<summary>Answer</summary>

Create a Client Component provider (`"use client"`) that renders `Context.Provider` and accepts `children`. Render it in a Server Component layout wrapping `{children}`. Server Components cannot consume context; Client Components below the provider can use `useContext`.

</details>

**6. What does `import "server-only"` do and why use it?**

<details>
<summary>Answer</summary>

It makes the build fail if the module (or something importing it) ends up in the client bundle. It protects modules that read secrets or do privileged data access from being imported into Client Components by accident.

</details>

**7. A third-party carousel uses `useState` but has no `"use client"`. How do you use it in a Server Component page?**

<details>
<summary>Answer</summary>

Create your own wrapper file with `"use client"` that imports and re-exports the carousel (or renders it), then import the wrapper in the Server Component page. The library now runs on the client while the rest of the page stays on the server.

</details>

**8. How do Server Components reduce bundle size, and how do you avoid enlarging it accidentally?**

<details>
<summary>Answer</summary>

Their code and dependencies used only for rendering (markdown parsers, formatters, DB clients) are never sent to the browser. To avoid enlarging the bundle, keep `"use client"` on the smallest leaf components that need interactivity, pass server content through `children`, lazy-load heavy client code with `next/dynamic`, and check First Load JS in the build output.

</details>

**9. What is the difference between `"use client"` and `"use server"`?**

<details>
<summary>Answer</summary>

`"use client"` marks a module as a client boundary for components that run in the browser (after pre-rendering). `"use server"` marks async functions as Server Actions: they execute on the server and can be called from the client as network requests. `"use server"` does not mean "Server Component"; Server Components are the default and need no directive.

</details>

**10. Why might a Client Component trigger a hydration mismatch, and how do you fix it?**

<details>
<summary>Answer</summary>

The first client render must match the server HTML. Using values that differ between server and browser during render (`Date.now()`, `Math.random()`, `window`, `localStorage`, locale formatting) or invalid HTML nesting breaks that. Fix by deferring client-only values to `useEffect` (render a stable placeholder first), using `suppressHydrationWarning` for intentional differences, or loading the widget with `next/dynamic` and `ssr: false` from a Client Component.

</details>
