# Next.js State Management and Client State

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Rethinking State in the App Router](#1-rethinking-state-in-the-app-router)
2. [The URL as State](#2-the-url-as-state)
3. [useState and useReducer in Client Components](#3-usestate-and-usereducer-in-client-components)
4. [Context Providers and Where to Place Them](#4-context-providers-and-where-to-place-them)
5. [Zustand](#5-zustand)
6. [TanStack Query and Hydration](#6-tanstack-query-and-hydration)
7. [Server State vs Client State](#7-server-state-vs-client-state)
8. [Form State](#8-form-state)
9. [Cookies and localStorage](#9-cookies-and-localstorage)
10. [Hydration Mismatches and Common Pitfalls](#10-hydration-mismatches-and-common-pitfalls)
11. [Choosing the Right Tool](#11-choosing-the-right-tool)
12. [Quick Cheat Sheet](#quick-cheat-sheet)
13. [Practice Questions](#practice-questions)

---

## 1. Rethinking State in the App Router

In a classic single-page app almost everything is client state: you fetch data into `useState` or Redux and keep it in memory. In the App Router, most of your "state" is just **data rendered on the server**. Server Components have no state, no effects, and no event handlers: they take props, fetch data, and return markup.

That removes a large amount of state management. What remains falls into a few buckets:

| Kind of state | Lives in | Tool |
|---|---|---|
| Data from the database or API | The server (and cache) | Server Components, `fetch`, ORM, TanStack Query for client-driven needs |
| Which page, filter, sort, tab, page number | The URL | `searchParams`, `useSearchParams`, route segments |
| Ephemeral UI (is the modal open, input text) | Component memory | `useState`, `useReducer` |
| UI shared across many components (cart drawer, theme) | Client store | Context, Zustand |
| Form fields, pending, validation errors | Form / action | `useActionState`, `useFormStatus`, `useOptimistic`, React Hook Form |
| Preferences that survive reload | Browser or server storage | Cookies, `localStorage` |
| Session / identity | Cookie (server verified) | See note 12 |

The guiding principle: **put state in the least powerful place that works**. Start with the URL or the server; move to a client store only when the need is truly client-side.

### What Server Components cannot do

- No `useState`, `useReducer`, `useEffect`, `useContext`, no browser APIs.
- No event handlers (`onClick`).
- They also cannot read React context created by a client provider.

Anything needing these goes into a Client Component (a file with `"use client"` at the top, or imported by one).

### Props are the bridge

A Server Component can pass serializable props down to Client Components (strings, numbers, plain objects, arrays, Dates, Promises in React 19, Server Actions). It cannot pass functions or class instances (other than Server Actions).

---

## 2. The URL as State

The URL is the most underused state container. It is shareable, bookmarkable, works with the back button, survives refresh, and is visible to Server Components so the server can render the right data.

Good candidates: search text, filters, sort order, pagination, selected tab, selected item id, a modal that should be linkable.

### Reading in a Server Component

```tsx
// app/products/page.tsx
type Props = {
  searchParams: Promise<{ q?: string; sort?: "price" | "name"; page?: string }>;
};

export default async function ProductsPage({ searchParams }: Props) {
  const { q = "", sort = "name", page = "1" } = await searchParams;
  const products = await getProducts({ q, sort, page: Number(page) });

  return (
    <>
      <SearchBox />
      <ProductList products={products} />
    </>
  );
}
```

In Next.js 15, `searchParams` is a Promise. Reading it makes the page dynamic (rendered per request).

### Reading in a Client Component

```tsx
"use client";
import { useSearchParams, usePathname, useRouter } from "next/navigation";
```

Wrap components that call `useSearchParams` in `<Suspense>`; otherwise a statically rendered page bails out to client rendering for the whole page and the build can fail.

### Updating the URL: a search box

```tsx
// app/products/SearchBox.tsx
"use client";

import { useSearchParams, usePathname, useRouter } from "next/navigation";
import { useDebouncedCallback } from "use-debounce";

export function SearchBox() {
  const searchParams = useSearchParams();
  const pathname = usePathname();
  const { replace } = useRouter();

  const handleSearch = useDebouncedCallback((term: string) => {
    const params = new URLSearchParams(searchParams);
    params.set("page", "1"); // reset page when the query changes
    if (term) params.set("q", term);
    else params.delete("q");
    replace(`${pathname}?${params.toString()}`);
  }, 300);

  return (
    <input
      placeholder="Search..."
      defaultValue={searchParams.get("q") ?? ""}
      onChange={(e) => handleSearch(e.target.value)}
    />
  );
}
```

Details:

- Use `defaultValue` (uncontrolled) so the URL stays the source of truth and the input is not fought over.
- Debounce so each keystroke does not trigger a server render.
- `replace` rather than `push` for incremental typing so Back does not step through every character.
- `router.replace` and `push` perform a soft navigation: layouts stay mounted, the server re-renders the page and streams a new RSC payload.

### Updating the URL with a Link

For discrete choices, no JavaScript state is needed:

```tsx
import Link from "next/link";

export function SortLinks({ current }: { current: string }) {
  return (
    <nav>
      <Link href="?sort=name" aria-current={current === "name"}>Name</Link>
      <Link href="?sort=price" aria-current={current === "price"}>Price</Link>
    </nav>
  );
}
```

This component works as a Server Component.

### Route segments as state

Dynamic segments such as `/products/[id]` and `/dashboard/[tab]` are state too. Prefer them for "what resource am I looking at".

### Type-safe search params

Use `nuqs` for typed, ergonomic URL state in Client Components:

```bash
npm i nuqs
```

```tsx
"use client";
import { useQueryState, parseAsInteger } from "nuqs";

export function Pager() {
  const [page, setPage] = useQueryState("page", parseAsInteger.withDefault(1));
  return <button onClick={() => setPage((p) => p + 1)}>Page {page}</button>;
}
```

It requires its adapter in the layout in recent versions (`NuqsAdapter`); check its docs.

### Pending UI during URL changes

```tsx
"use client";
import { useTransition } from "react";
import { useRouter } from "next/navigation";

export function Filter() {
  const router = useRouter();
  const [isPending, startTransition] = useTransition();

  return (
    <select
      onChange={(e) => startTransition(() => router.push(`?category=${e.target.value}`))}
      style={{ opacity: isPending ? 0.5 : 1 }}
    >
      <option value="all">All</option>
      <option value="books">Books</option>
    </select>
  );
}
```

Alternatively, a `loading.tsx` file shows a Suspense fallback during server re-render (but not for search param changes on the same route segment unless you key a Suspense boundary by the params).

### Cautions

- Do not put sensitive data in the URL.
- URLs have length limits and are strings; complex objects are better in a store.
- Validate and default every param; users can type anything.

---

## 3. useState and useReducer in Client Components

### useState

```tsx
"use client";

import { useState } from "react";

export function LikeButton({ initialLikes }: { initialLikes: number }) {
  const [likes, setLikes] = useState(initialLikes);
  const [liked, setLiked] = useState(false);

  return (
    <button
      aria-pressed={liked}
      onClick={() => {
        setLiked((l) => !l);
        setLikes((n) => (liked ? n - 1 : n + 1));
      }}
    >
      {likes} likes
    </button>
  );
}
```

```tsx
// Server Component parent passes the server-fetched value
export default async function Page() {
  const post = await getPost();
  return <LikeButton initialLikes={post.likes} />;
}
```

Notes:

- `initialLikes` seeds the state **once**. If the server value changes after `router.refresh()`, the client state does not update automatically (the component keeps its state). Re-key the component (`key={post.updatedAt}`) or avoid copying props into state.
- Use the functional form `setX(prev => ...)` when the new value depends on the old.
- Lazy initializer for expensive work: `useState(() => compute())`.

### Do not duplicate server data into state

```tsx
// Anti-pattern
const [items, setItems] = useState(serverItems); // now two sources of truth
```

Prefer: mutate on the server (Server Action), `revalidatePath`, and let the new props flow down. Use `useOptimistic` for instant feedback (section 8).

### useReducer: for state with several related transitions

```tsx
"use client";

import { useReducer } from "react";

type Item = { id: string; name: string; qty: number };
type State = { items: Item[]; coupon: string | null };
type Action =
  | { type: "add"; item: Omit<Item, "qty"> }
  | { type: "remove"; id: string }
  | { type: "setQty"; id: string; qty: number }
  | { type: "applyCoupon"; code: string }
  | { type: "clear" };

const initial: State = { items: [], coupon: null };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case "add": {
      const existing = state.items.find((i) => i.id === action.item.id);
      return existing
        ? { ...state, items: state.items.map((i) => (i.id === existing.id ? { ...i, qty: i.qty + 1 } : i)) }
        : { ...state, items: [...state.items, { ...action.item, qty: 1 }] };
    }
    case "remove":
      return { ...state, items: state.items.filter((i) => i.id !== action.id) };
    case "setQty":
      return {
        ...state,
        items: state.items.map((i) => (i.id === action.id ? { ...i, qty: Math.max(1, action.qty) } : i)),
      };
    case "applyCoupon":
      return { ...state, coupon: action.code };
    case "clear":
      return initial;
  }
}

export function Cart() {
  const [state, dispatch] = useReducer(reducer, initial);

  return (
    <div>
      <button onClick={() => dispatch({ type: "add", item: { id: "1", name: "Mug" } })}>Add mug</button>
      <ul>
        {state.items.map((i) => (
          <li key={i.id}>
            {i.name} x {i.qty}
            <button onClick={() => dispatch({ type: "remove", id: i.id })}>Remove</button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

Choose `useReducer` when the next state depends on complex rules, there are many actions, or you want logic testable as a pure function. TypeScript discriminated unions give exhaustive checking.

### Keep Client Components small

Mark only the interactive leaf as `"use client"`. A server page can render mostly static content and drop in a small `<LikeButton />`. This keeps JavaScript bundles small.

```tsx
// Good: server page, small client island
export default async function Page() {
  const post = await getPost();
  return (
    <article>
      <h1>{post.title}</h1>
      <div>{post.body}</div>
      <LikeButton initialLikes={post.likes} />
    </article>
  );
}
```

### Passing Server Components as children

A Client Component can render Server Components passed in as `children` (or any prop) because the server renders them first:

```tsx
// Modal.tsx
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
// page.tsx (server)
<Modal>
  <ExpensiveServerRenderedContent />  {/* stays server-rendered */}
</Modal>
```

---

## 4. Context Providers and Where to Place Them

React context is a client-side feature. `createContext` cannot be called in a Server Component, so providers must be Client Components.

### Create a provider component

```tsx
// app/providers/ThemeProvider.tsx
"use client";

import { createContext, useContext, useState, useMemo } from "react";

type Theme = "light" | "dark";
type Ctx = { theme: Theme; toggle: () => void };

const ThemeContext = createContext<Ctx | null>(null);

export function ThemeProvider({
  children,
  initialTheme = "light",
}: {
  children: React.ReactNode;
  initialTheme?: Theme;
}) {
  const [theme, setTheme] = useState<Theme>(initialTheme);

  const value = useMemo<Ctx>(
    () => ({
      theme,
      toggle: () => {
        const next = theme === "light" ? "dark" : "light";
        setTheme(next);
        document.cookie = `theme=${next}; path=/; max-age=31536000; samesite=lax`;
        document.documentElement.dataset.theme = next;
      },
    }),
    [theme]
  );

  return <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>;
}

export function useTheme() {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error("useTheme must be used within ThemeProvider");
  return ctx;
}
```

### Use in the root layout (Server Component)

```tsx
// app/layout.tsx
import { cookies } from "next/headers";
import { ThemeProvider } from "./providers/ThemeProvider";

export default async function RootLayout({ children }: { children: React.ReactNode }) {
  const theme = ((await cookies()).get("theme")?.value as "light" | "dark") ?? "light";

  return (
    <html lang="en" data-theme={theme}>
      <body>
        <ThemeProvider initialTheme={theme}>{children}</ThemeProvider>
      </body>
    </html>
  );
}
```

Because `children` is passed through, the pages below are still Server Components. Wrapping the app in a client provider does **not** turn the whole app into client code; only the provider file and its own imports are client.

### Placement rules

1. **Render providers as deep as possible.** A provider needed only in `/dashboard` belongs in `app/dashboard/layout.tsx`, not the root. This keeps the rest of the app from being re-rendered by its changes and limits scope.
2. **Combine global providers in one `Providers` component** to keep the root layout tidy.

```tsx
// app/providers.tsx
"use client";

import { ThemeProvider } from "./providers/ThemeProvider";
import { QueryProvider } from "./providers/QueryProvider";

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <QueryProvider>
      <ThemeProvider>{children}</ThemeProvider>
    </QueryProvider>
  );
}
```

3. **Third-party providers** that lack `"use client"` in their package must be wrapped in your own client component file.
4. **Layouts persist across navigations**, so provider state (and context values) survive moving between child routes. This is a feature: a cart drawer stays open, a media player keeps playing. If you need state to reset per page, use `template.tsx` or a `key`.

### Performance of context

Every consumer re-renders when the context value changes. Mitigate:

- Memoize the value (`useMemo`).
- Split contexts: one for state, one for dispatch/actions.
- Keep rapidly changing state (mouse position, typed text) out of context; use local state or a store with selectors (Zustand).

```tsx
const StateCtx = createContext<State | null>(null);
const DispatchCtx = createContext<React.Dispatch<Action> | null>(null);
```

### Data from server to context

Fetch in the layout (server), pass as a prop to the provider:

```tsx
export default async function DashboardLayout({ children }: { children: React.ReactNode }) {
  const user = await getUserDTO();
  return <UserProvider user={user}>{children}</UserProvider>;
}
```

React 19 also lets you pass a **promise** to the provider and read it with `use()` in clients, which streams the data:

```tsx
// layout (server)
const userPromise = getUser(); // do not await
return <UserProvider userPromise={userPromise}>{children}</UserProvider>;

// client
"use client";
import { use } from "react";
const user = use(userPromise);
```

Wrap consumers in `<Suspense>`.

### React 19 context syntax

You can render the context directly as a provider: `<ThemeContext value={...}>` instead of `<ThemeContext.Provider value={...}>`. Both work.

---

## 5. Zustand

Zustand is a tiny store (about 1 KB) with a hook API, selectors, and no provider required. It suits shared client state: cart, UI panels, multi-step wizards, editor state.

```bash
npm i zustand
```

### Basic store

```ts
// stores/cart-store.ts
import { create } from "zustand";
import { persist, createJSONStorage } from "zustand/middleware";

export type CartItem = { id: string; name: string; price: number; qty: number };

type CartState = {
  items: CartItem[];
  add: (item: Omit<CartItem, "qty">) => void;
  remove: (id: string) => void;
  clear: () => void;
};

export const useCartStore = create<CartState>()(
  persist(
    (set) => ({
      items: [],
      add: (item) =>
        set((s) => {
          const found = s.items.find((i) => i.id === item.id);
          return {
            items: found
              ? s.items.map((i) => (i.id === item.id ? { ...i, qty: i.qty + 1 } : i))
              : [...s.items, { ...item, qty: 1 }],
          };
        }),
      remove: (id) => set((s) => ({ items: s.items.filter((i) => i.id !== id) })),
      clear: () => set({ items: [] }),
    }),
    { name: "cart", storage: createJSONStorage(() => localStorage) }
  )
);
```

### Use with selectors (re-render only for what you read)

```tsx
"use client";

import { useCartStore } from "@/stores/cart-store";

export function CartBadge() {
  const count = useCartStore((s) => s.items.reduce((n, i) => n + i.qty, 0));
  return <span>{count}</span>;
}
```

### The Next.js problem with global stores

A module-level store (`create(...)` at the top of a file) is a **singleton shared between all requests on the server**. During SSR of Client Components, two users' requests would share the same store instance, leaking state between users. Rules:

1. Do not write to a global store during server rendering (no setting state in render).
2. Better: create a store **per request/per provider** and put it in context.

### Recommended: store factory plus provider

```ts
// stores/counter-store.ts
import { createStore } from "zustand/vanilla";

export type CounterState = { count: number };
export type CounterActions = { inc: () => void; dec: () => void };
export type CounterStore = CounterState & CounterActions;

export const createCounterStore = (init: CounterState = { count: 0 }) =>
  createStore<CounterStore>()((set) => ({
    ...init,
    inc: () => set((s) => ({ count: s.count + 1 })),
    dec: () => set((s) => ({ count: s.count - 1 })),
  }));
```

```tsx
// providers/counter-store-provider.tsx
"use client";

import { createContext, useContext, useRef } from "react";
import { useStore, type StoreApi } from "zustand";
import { createCounterStore, type CounterStore, type CounterState } from "@/stores/counter-store";

const Ctx = createContext<StoreApi<CounterStore> | null>(null);

export function CounterStoreProvider({
  children,
  initialState,
}: {
  children: React.ReactNode;
  initialState?: CounterState;
}) {
  const ref = useRef<StoreApi<CounterStore> | null>(null);
  if (ref.current === null) ref.current = createCounterStore(initialState);

  return <Ctx.Provider value={ref.current}>{children}</Ctx.Provider>;
}

export function useCounterStore<T>(selector: (s: CounterStore) => T): T {
  const store = useContext(Ctx);
  if (!store) throw new Error("useCounterStore must be used within CounterStoreProvider");
  return useStore(store, selector);
}
```

Each request gets its own store, and a Server Component can pass server data as `initialState`.

### Hydration with persist

`persist` reads `localStorage` on the client, so the first client render differs from the server HTML (empty vs saved cart), causing a hydration mismatch. Solutions:

```ts
persist(..., { name: "cart", skipHydration: true })
```

```tsx
"use client";
import { useEffect } from "react";
useEffect(() => { useCartStore.persist.rehydrate(); }, []);
```

Or render store-dependent UI only after mount (section 10).

### Redux Toolkit

Redux also works: create the store inside a provider with `useRef` (per request), same reasoning. For most new Next.js apps, Zustand or context plus server state is lighter.

### Jotai

Atom-based state, also needs a provider per request in SSR contexts (`<Provider>`). Fine-grained updates.

---

## 6. TanStack Query and Hydration

TanStack Query (React Query) manages **server state on the client**: caching, background refetching, deduping, retries, pagination, infinite scroll, mutations with optimistic updates. In the App Router, you do not need it for data that can be fetched in Server Components. Use it when:

- The client must refetch or poll (dashboards, live data).
- Infinite scroll or "load more".
- Mutations with complex optimistic updates and cache sync.
- Data shared across many client components that update independently.
- You must call APIs from client interactions (search-as-you-type against an API).

```bash
npm i @tanstack/react-query
```

### The provider (client)

```tsx
// app/providers/QueryProvider.tsx
"use client";

import { QueryClient, QueryClientProvider, isServer } from "@tanstack/react-query";

function makeQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: {
        // With SSR, set a staleTime above 0 to avoid refetching immediately on the client
        staleTime: 60 * 1000,
      },
    },
  });
}

let browserQueryClient: QueryClient | undefined;

function getQueryClient() {
  if (isServer) {
    // Server: always a new client (never share between requests)
    return makeQueryClient();
  }
  // Browser: reuse so React suspending during the initial render does not recreate it
  return (browserQueryClient ??= makeQueryClient());
}

export function QueryProvider({ children }: { children: React.ReactNode }) {
  // Do NOT use useState here if there is no Suspense boundary between this and the suspending code
  const queryClient = getQueryClient();
  return <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>;
}
```

### Client-only usage (simplest)

```tsx
"use client";
import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query";

export function Todos() {
  const qc = useQueryClient();

  const { data, isPending, error } = useQuery({
    queryKey: ["todos"],
    queryFn: () => fetch("/api/todos").then((r) => r.json() as Promise<{ id: string; title: string }[]>),
  });

  const add = useMutation({
    mutationFn: (title: string) =>
      fetch("/api/todos", { method: "POST", body: JSON.stringify({ title }) }).then((r) => r.json()),
    onSuccess: () => qc.invalidateQueries({ queryKey: ["todos"] }),
  });

  if (isPending) return <p>Loading...</p>;
  if (error) return <p>Failed to load</p>;

  return (
    <>
      <ul>{data.map((t) => <li key={t.id}>{t.title}</li>)}</ul>
      <button onClick={() => add.mutate("New")}>Add</button>
    </>
  );
}
```

The downside: the list is fetched after the JS loads, so the first paint shows "Loading". Prefetching on the server removes this.

### Prefetch and hydrate (server -> client)

```tsx
// app/todos/page.tsx (Server Component)
import { dehydrate, HydrationBoundary, QueryClient } from "@tanstack/react-query";
import { getTodos } from "@/lib/data/todos";
import { Todos } from "./Todos";

export default async function TodosPage() {
  const queryClient = new QueryClient();

  await queryClient.prefetchQuery({
    queryKey: ["todos"],
    queryFn: getTodos, // call the data function directly on the server
  });

  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <Todos />
    </HydrationBoundary>
  );
}
```

The `Todos` client component (same `queryKey: ["todos"]`) finds the data already in the cache: no loading state, and later it refetches according to `staleTime` and gets all Query features.

Rules:

- Query keys must match exactly between prefetch and client.
- `queryFn` data must be serializable (dates become strings in dehydrated JSON unless you configure serialization).
- Create a new `QueryClient` per request on the server (do not reuse a module-level one: it would leak data between users).
- Prefetch only what the page needs immediately; do not `await` slow, non-critical queries.

### Streaming prefetch (React 19 / Query v5)

You can prefetch without `await` and let the promise stream; the client resolves it with Suspense:

```tsx
// QueryClient config
dehydrate: { shouldDehydrateQuery: (q) => defaultShouldDehydrateQuery(q) || q.state.status === "pending" }
```

```tsx
// server: do not await
queryClient.prefetchQuery({ queryKey: ["slow"], queryFn: getSlow });
return (
  <HydrationBoundary state={dehydrate(queryClient)}>
    <Suspense fallback={<p>Loading...</p>}>
      <SlowClientComponent /> {/* uses useSuspenseQuery */}
    </Suspense>
  </HydrationBoundary>
);
```

Requires `useSuspenseQuery` in the client component. Check the TanStack docs for the exact current setup.

### Infinite scroll

```tsx
const { data, fetchNextPage, hasNextPage, isFetchingNextPage } = useInfiniteQuery({
  queryKey: ["posts"],
  queryFn: ({ pageParam }) => fetch(`/api/posts?cursor=${pageParam}`).then((r) => r.json()),
  initialPageParam: "",
  getNextPageParam: (last) => last.nextCursor ?? undefined,
});
```

### Alternatives

- **SWR** (from Vercel): lighter API (`useSWR(key, fetcher)`), supports server-provided `fallback` data.
- **Server Actions + `revalidatePath`** for most mutations when you do not need client caches.

---

## 7. Server State vs Client State

This distinction decides your architecture.

| | Server state | Client state |
|---|---|---|
| Owner | Backend / database | Browser |
| Asynchronous | Yes | Usually synchronous |
| Can be stale | Yes (others change it) | No |
| Examples | Posts, users, orders, inventory | Modal open, selected tab, draft input, theme toggle |
| Tools | Server Components, `fetch` cache, ORM, TanStack Query, SWR | `useState`, `useReducer`, context, Zustand |

Mistakes to avoid:

1. **Copying server state into client state** (`useState(props.items)`). You now have to synchronize. Use the server as the single source of truth.
2. **Using a client store for fetched data** (Redux with thunks for GET). Use Server Components or Query.
3. **Treating everything as global.** Most state is local to one component or one route.

### The data flow in the App Router

```
Browser event -> Server Action (mutate DB) -> revalidatePath/Tag -> server re-renders -> new RSC payload -> UI updates
```

No client store needed. Example:

```tsx
// Server Component
export default async function Page() {
  const todos = await db.todo.findMany();
  return (
    <>
      <TodoForm />
      <ul>{todos.map((t) => <li key={t.id}>{t.title}</li>)}</ul>
    </>
  );
}
```

```ts
// actions.ts
"use server";
import { revalidatePath } from "next/cache";

export async function addTodo(formData: FormData) {
  await db.todo.create({ data: { title: String(formData.get("title")) } });
  revalidatePath("/todos");
}
```

```tsx
// TodoForm.tsx (can even be a Server Component!)
import { addTodo } from "./actions";

export function TodoForm() {
  return (
    <form action={addTodo}>
      <input name="title" required />
      <button>Add</button>
    </form>
  );
}
```

### Refreshing the server data

```tsx
"use client";
import { useRouter } from "next/navigation";

const router = useRouter();
router.refresh(); // re-fetch Server Component data for the current route; preserves client state
```

### Caching on the client: the Router Cache

Next.js keeps visited RSC payloads in an in-memory router cache for fast back/forward and prefetching. In Next.js 15 the default `staleTimes` for dynamic pages is 0 (always fresh), while static prefetches are cached for 5 minutes. Server Actions that call `revalidatePath` or `revalidateTag`, and `router.refresh()`, invalidate it.

```ts
// next.config.ts
experimental: { staleTimes: { dynamic: 30, static: 180 } }
```

---

## 8. Form State

### Plain uncontrolled forms with Server Actions

The simplest "form state" is none: let the browser hold the input values, and read them from `FormData` in the action.

### useActionState (React 19)

Holds the **result** of the last action (errors, messages) and exposes `pending`.

```tsx
"use client";

import { useActionState } from "react";
import { subscribe } from "./actions";

type State = { ok: boolean; message: string; errors?: { email?: string[] } };
const initial: State = { ok: false, message: "" };

export function NewsletterForm() {
  const [state, formAction, pending] = useActionState(subscribe, initial);

  return (
    <form action={formAction}>
      <input name="email" type="email" aria-invalid={!!state.errors?.email} />
      {state.errors?.email && <p role="alert">{state.errors.email[0]}</p>}
      <button disabled={pending}>{pending ? "Subscribing..." : "Subscribe"}</button>
      {state.ok && <p>{state.message}</p>}
    </form>
  );
}
```

```ts
// actions.ts
"use server";
import { z } from "zod";

export async function subscribe(prev: { ok: boolean; message: string }, formData: FormData) {
  const parsed = z.object({ email: z.string().email() }).safeParse({ email: formData.get("email") });
  if (!parsed.success) return { ok: false, message: "", errors: parsed.error.flatten().fieldErrors };

  await saveEmail(parsed.data.email);
  return { ok: true, message: "Thanks for subscribing!" };
}
```

Note: React 19 **resets uncontrolled form fields** after a successful action. To keep the user's input after an error, return the submitted values in the state and use them as `defaultValue`:

```tsx
<input name="email" defaultValue={state.values?.email} />
```

### useFormStatus

Reads the pending state of the **parent** `<form>` from a child component (must be rendered inside the form, from `react-dom`):

```tsx
"use client";
import { useFormStatus } from "react-dom";

export function SubmitButton({ children }: { children: React.ReactNode }) {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? "Saving..." : children}</button>;
}
```

### useOptimistic

Show the expected result immediately; React reverts to the real state when the action finishes or fails.

```tsx
"use client";

import { useOptimistic } from "react";
import { addComment } from "./actions";

type Comment = { id: string; text: string; sending?: boolean };

export function Comments({ comments }: { comments: Comment[] }) {
  const [optimistic, addOptimistic] = useOptimistic(
    comments,
    (state, text: string) => [...state, { id: `tmp-${state.length}`, text, sending: true }]
  );

  async function action(formData: FormData) {
    const text = String(formData.get("text"));
    addOptimistic(text);
    await addComment(text); // Server Action; calls revalidatePath
  }

  return (
    <>
      <ul>
        {optimistic.map((c) => (
          <li key={c.id} style={{ opacity: c.sending ? 0.5 : 1 }}>{c.text}</li>
        ))}
      </ul>
      <form action={action}>
        <input name="text" />
        <button>Post</button>
      </form>
    </>
  );
}
```

### Controlled forms and React Hook Form

When you need instant client-side validation, dependent fields, or complex arrays, use React Hook Form with Zod (`@hookform/resolvers`), and still validate again on the server in the action.

```tsx
"use client";

import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";
import { createUser } from "./actions";

const schema = z.object({ name: z.string().min(2), age: z.coerce.number().min(18) });
type Values = z.infer<typeof schema>;

export function UserForm() {
  const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm<Values>({
    resolver: zodResolver(schema),
  });

  return (
    <form onSubmit={handleSubmit(async (values) => { await createUser(values); })}>
      <input {...register("name")} />
      {errors.name && <p>{errors.name.message}</p>}
      <input type="number" {...register("age")} />
      <button disabled={isSubmitting}>Save</button>
    </form>
  );
}
```

Shared Zod schema in a module without `server-only` so both client and server can import it. **Never skip server validation**; client validation is UX only.

### Multi-step forms

Options: keep steps in the URL (`?step=2`) for deep links and refresh survival, and the accumulated data in a Zustand store (per-request) or in the database as a draft.

---

## 9. Cookies and localStorage

### Where each is visible

| Storage | Server can read | Client JS can read | Size | Lifetime | Use for |
|---|---|---|---|---|---|
| Cookie | Yes (sent every request) | Yes unless `HttpOnly` | about 4 KB | Configurable | Sessions, theme, locale, consent |
| `localStorage` | No | Yes | about 5 MB | Until cleared | Client-only drafts, UI prefs the server does not need |
| `sessionStorage` | No | Yes | about 5 MB | Per tab | Temporary wizard data |
| IndexedDB | No | Yes | Large | Persistent | Offline data, big caches |

### Cookies in Server Components, Actions, Route Handlers

```ts
import { cookies } from "next/headers";

// Read (async in Next.js 15)
const theme = (await cookies()).get("theme")?.value ?? "light";
```

```ts
// Set in a Server Action
"use server";
import { cookies } from "next/headers";

export async function setLocale(locale: "en" | "de") {
  (await cookies()).set("locale", locale, { path: "/", maxAge: 60 * 60 * 24 * 365, sameSite: "lax" });
}
```

Reading `cookies()` in a layout or page makes that route dynamic. If a tiny preference forces your whole site to be dynamic, consider reading it on the client instead, or put it in a segment where dynamic is acceptable.

### Reading cookies on the client

```ts
document.cookie; // string "a=1; b=2"
```

Libraries such as `js-cookie` simplify parsing. Or the Cookie Store API (`cookieStore.get`) in modern browsers.

### localStorage and hydration

Server rendering cannot see `localStorage`. Reading it during render causes a mismatch (server HTML != client render). Use an effect after mount:

```tsx
"use client";

import { useEffect, useState } from "react";

export function useLocalStorage<T>(key: string, initial: T) {
  const [value, setValue] = useState<T>(initial);
  const [ready, setReady] = useState(false);

  useEffect(() => {
    const raw = localStorage.getItem(key);
    if (raw) setValue(JSON.parse(raw) as T);
    setReady(true);
  }, [key]);

  useEffect(() => {
    if (ready) localStorage.setItem(key, JSON.stringify(value));
  }, [key, value, ready]);

  return [value, setValue, ready] as const;
}
```

Or `useSyncExternalStore` with a server snapshot for tear-free reads.

### Theme without flash

The flash happens because the server does not know the user's `localStorage` preference. Options:

1. **Cookie** (best with Next.js): set `data-theme` from `cookies()` on the server as shown in section 4; update the cookie on toggle.
2. **Inline script** in `<head>` that sets the attribute before paint, with `suppressHydrationWarning` on `<html>`. `next-themes` does exactly this.

```bash
npm i next-themes
```

```tsx
// providers
"use client";
import { ThemeProvider } from "next-themes";
export function Providers({ children }: { children: React.ReactNode }) {
  return <ThemeProvider attribute="data-theme" defaultTheme="system" enableSystem>{children}</ThemeProvider>;
}
```

```tsx
<html lang="en" suppressHydrationWarning>
```

### Security

- Never store tokens or secrets in `localStorage` (readable by any script on the page, XSS-exfiltratable). Use `HttpOnly` cookies.
- Cookies are sent on every request: keep them small.
- Respect consent laws for non-essential cookies.

### Cross-tab sync

`localStorage` fires a `storage` event in other tabs; Zustand `persist` and `BroadcastChannel` can use it.

---

## 10. Hydration Mismatches and Common Pitfalls

### What hydration is

The server sends HTML. The browser then "hydrates": React attaches event handlers and expects its first client render to produce **the same markup**. If not, you get a hydration error (React 19 shows a diff).

### Typical causes

| Cause | Fix |
|---|---|
| `Date.now()`, `Math.random()` in render | Compute in `useEffect` or pass from server |
| Reading `window`, `localStorage` in render | Move to `useEffect`; use `typeof window` only for non-visual logic |
| Locale/timezone formatting differing between server and client | Format with an explicit `timeZone` and `locale`, or format on the server |
| Invalid HTML nesting (`<div>` in `<p>`) | Fix markup |
| Browser extensions modifying DOM | `suppressHydrationWarning` on the affected element (one level deep) |
| Persisted store reading storage on first render | `skipHydration` and rehydrate in effect |

### The mounted pattern

```tsx
"use client";
import { useEffect, useState } from "react";

export function ClientOnly({ children, fallback = null }: { children: React.ReactNode; fallback?: React.ReactNode }) {
  const [mounted, setMounted] = useState(false);
  useEffect(() => setMounted(true), []);
  return mounted ? <>{children}</> : <>{fallback}</>;
}
```

Or dynamic import without SSR (must be used inside a Client Component in Next.js 15):

```tsx
"use client";
import dynamic from "next/dynamic";
const Chart = dynamic(() => import("./Chart"), { ssr: false, loading: () => <p>Loading chart...</p> });
```

### Other pitfalls

1. **Context in Server Components**: calling `useContext` there errors. Move to a client file.
2. **Stale props copied into state** (section 3).
3. **Store singletons on the server** leaking between users (section 5).
4. **Functions as props** from server to client: not allowed unless they are Server Actions.
5. **Putting large objects in props**: all serialized into HTML; pass IDs and fetch where needed.
6. **Layout state persists** across navigation: surprising if you expected a reset. Use `template.tsx` or `key`.
7. **`useSearchParams` without Suspense** breaks static builds.
8. **Overusing `"use client"`** at high levels increases JavaScript sent.
9. **`useEffect` for data fetching** in new code: prefer Server Components or TanStack Query.
10. **Forgetting `router.refresh()`** after a client-side mutation via a Route Handler (Server Actions with `revalidatePath` handle it for you).

---

## 11. Choosing the Right Tool

Decision walk-through:

1. **Is it data from my database/API?** Fetch in a Server Component. Mutate with a Server Action, then revalidate.
2. **Should it be shareable or survive a refresh?** Put it in the URL (search params or segments).
3. **Is it only needed by one component?** `useState` / `useReducer`.
4. **Needed by a handful of nearby components?** Lift state up, or a small context provider placed at the nearest common layout.
5. **Needed across many distant components, updated often?** Zustand (per-request store) with selectors.
6. **Client-driven data fetching, polling, infinite scroll, optimistic cache?** TanStack Query or SWR.
7. **Form results and pending?** `useActionState`, `useFormStatus`, `useOptimistic`.
8. **Remembered preference?** Cookie if the server needs it for rendering; `localStorage` otherwise.

### Example: e-commerce product page

| State | Where |
|---|---|
| Product details, stock | Server Component fetch |
| Selected variant (`?color=red&size=m`) | URL |
| Image gallery current index | `useState` in the gallery |
| Cart contents | Server (DB) for logged-in users, Zustand + localStorage for guests |
| Cart drawer open | Zustand / context |
| "Add to cart" pending/errors | `useActionState` |
| Reviews list "load more" | TanStack Query `useInfiniteQuery` |
| Currency/locale | Cookie |
| Theme | Cookie or `next-themes` |

---

## Quick Cheat Sheet

| Need | Use |
|---|---|
| Server data | `await` in Server Component; `cache()` to dedupe |
| After mutation | Server Action + `revalidatePath` / `revalidateTag`; `router.refresh()` |
| Filters, search, page | URL: `searchParams` (server), `useSearchParams` + `router.replace` (client) |
| Typed URL state | `nuqs` |
| Local UI state | `useState` / `useReducer` |
| Providers | `"use client"` wrapper, accept `children`, place as deep as practical |
| Shared client state | Zustand store factory + provider (per request) |
| Cached client fetching | TanStack Query; server `prefetchQuery` + `HydrationBoundary` |
| Form result | `useActionState(action, initial)` -> `[state, formAction, pending]` |
| Pending inside form | `useFormStatus()` in a child |
| Instant feedback | `useOptimistic` |
| Server-read prefs | Cookie via `(await cookies()).set/get` |
| Client-only prefs | `localStorage` read in `useEffect` |
| Theme without flash | Cookie on `<html>` or `next-themes` + `suppressHydrationWarning` |
| Client-only widget | `dynamic(() => import(...), { ssr: false })` inside a Client Component |
| Hydration mismatch | No `Date.now()`, `Math.random()`, `window` during render |

Rule of thumb: URL first, server second, local state third, global store last.

---

## Practice Questions

**1. Why does the App Router reduce the need for global client state?**

<details>
<summary>Answer</summary>

Most data is fetched and rendered in Server Components, which have no state and send only HTML/RSC output. Mutations go through Server Actions followed by revalidation, so the server remains the source of truth, leaving client state mainly for ephemeral UI concerns.
</details>

**2. Give three benefits of storing filter/search state in the URL.**

<details>
<summary>Answer</summary>

It is shareable and bookmarkable, it survives refresh and works with back/forward, and Server Components can read `searchParams` to render the right data on the server without any client state.
</details>

**3. Why should a search input use `defaultValue` plus a debounced `router.replace` instead of `push` on every keystroke?**

<details>
<summary>Answer</summary>

Debouncing avoids a server render per keystroke; `replace` prevents polluting history with one entry per character; `defaultValue` keeps the input uncontrolled so the URL does not fight with the field while typing.
</details>

**4. Does wrapping `{children}` in a client `ThemeProvider` make every page a Client Component?**

<details>
<summary>Answer</summary>

No. The provider is a Client Component, but `children` are passed as a prop and remain whatever they were (usually Server Components rendered on the server). Only the provider module and what it imports are client code.
</details>

**5. Where should a provider be placed and why?**

<details>
<summary>Answer</summary>

As deep in the tree as practical, such as a section's layout, to limit scope and re-renders and keep the rest of the app unaffected. Layouts persist across navigation so provider state survives route changes; use `template.tsx` or a `key` if state should reset.
</details>

**6. Why is a module-level Zustand store risky with SSR, and what is the safer pattern?**

<details>
<summary>Answer</summary>

A module-level store is a singleton shared by all requests in the server process, so state could leak between users. Use a store factory (`createStore`) and create a store per provider instance (in a `useRef`), supplying it through context; optionally pass initial state from the server.
</details>

**7. How does prefetch plus `HydrationBoundary` work in TanStack Query?**

<details>
<summary>Answer</summary>

A Server Component creates a new `QueryClient`, awaits `prefetchQuery` with a given key, and wraps the client component in `<HydrationBoundary state={dehydrate(queryClient)}>`. The client's `useQuery` with the same key finds the data already cached, so the first render has content and Query continues to manage refetching.
</details>

**8. What is the difference between `useActionState`, `useFormStatus` and `useOptimistic`?**

<details>
<summary>Answer</summary>

`useActionState` stores the returned value of an action (errors, messages) and gives a `pending` flag and a wrapped action. `useFormStatus` lets a child of a form read that form's pending status. `useOptimistic` shows a temporary, expected state immediately while an action runs and reverts to real data afterward.
</details>

**9. Why does reading `localStorage` during render cause a hydration error, and how do you fix it?**

<details>
<summary>Answer</summary>

The server cannot access `localStorage`, so server HTML is rendered with a default, but the first client render uses the stored value, producing different markup. Read it in `useEffect` after mount, render a placeholder until mounted, use `skipHydration`/rehydrate for persisted stores, or use a cookie so the server knows the value.
</details>

**10. When would you still choose TanStack Query in an App Router project?**

<details>
<summary>Answer</summary>

When the client needs to fetch repeatedly or on demand: polling/live dashboards, infinite scroll, search-as-you-type against an API, complex optimistic updates, or many distant client components sharing and invalidating the same fetched data. Prefetch on the server with `HydrationBoundary` to avoid loading spinners.
</details>
