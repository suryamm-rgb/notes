# React Suspense and Lazy Loading

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Suspense Is](#1-what-suspense-is)
2. [React.lazy and Dynamic import](#2-reactlazy-and-dynamic-import)
3. [Suspense Boundaries and Fallbacks](#3-suspense-boundaries-and-fallbacks)
4. [Code Splitting Strategies](#4-code-splitting-strategies)
5. [Named Exports and lazy](#5-named-exports-and-lazy)
6. [Preloading and Prefetching](#6-preloading-and-prefetching)
7. [Handling Load Failures](#7-handling-load-failures)
8. [Data Fetching with Suspense](#8-data-fetching-with-suspense)
9. [Transitions and Suspense](#9-transitions-and-suspense)
10. [Nested Boundaries and Reveal Order](#10-nested-boundaries-and-reveal-order)
11. [Server Rendering and Streaming](#11-server-rendering-and-streaming)
12. [Selective Hydration](#12-selective-hydration)
13. [Bundle Analysis and Tuning](#13-bundle-analysis-and-tuning)
14. [Common Mistakes](#14-common-mistakes)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

---

## 1. What Suspense Is

`<Suspense>` lets a part of the UI **wait** for something (code, data, a stylesheet) and show a **fallback** in the meantime.

```jsx
import { Suspense } from "react";

<Suspense fallback={<p>Loading...</p>}>
  <SomethingThatMightWait />
</Suspense>
```

How it works conceptually:

1. A child component "suspends" (it signals that it cannot render yet).
2. React stops rendering that subtree and shows the closest ancestor `<Suspense>` fallback.
3. When the awaited thing is ready, React retries rendering the subtree and replaces the fallback.

What can suspend today:

| Source | Example |
|--------|---------|
| Lazy-loaded components | `React.lazy(() => import("./Page"))` |
| Data with Suspense-enabled libraries/frameworks | TanStack Query (`useSuspenseQuery`), Relay, Next.js, SWR with `suspense: true` |
| Reading a promise | `use(promise)` |
| Stylesheets with `precedence`, and some resources | `<link rel="stylesheet" precedence="...">` |

What does **not** trigger Suspense: data fetched in `useEffect` or in event handlers. Suspense only knows about things that suspend during render.

---

## 2. React.lazy and Dynamic import

`React.lazy` defers loading a component's code until it is first rendered.

```jsx
import { lazy, Suspense } from "react";

// 1. The import() call returns a Promise for the module
// 2. The module must have a default export that is a React component
const Settings = lazy(() => import("./Settings"));

function App() {
  const [show, setShow] = useState(false);
  return (
    <>
      <button onClick={() => setShow(true)}>Open settings</button>
      {show && (
        <Suspense fallback={<p>Loading settings...</p>}>
          <Settings />
        </Suspense>
      )}
    </>
  );
}
```

Behaviour:

- The Settings chunk is **not** downloaded until `<Settings />` is rendered for the first time.
- While downloading, the nearest Suspense shows its fallback.
- Once loaded, the component is cached; later renders are instant.
- The bundler (Vite, webpack, Rspack, Next.js) turns `import()` into a separate **chunk** file.

### 2.1 Rules

1. Call `lazy` at the **top level of a module**, never inside a component (it would create a new lazy component every render and reset state).

```jsx
// WRONG
function Parent() {
  const Lazy = lazy(() => import("./X")); // new type each render: state lost, reload
  return <Lazy />;
}

// RIGHT
const Lazy = lazy(() => import("./X"));
function Parent() { return <Lazy />; }
```

2. A lazy component **must be rendered under a Suspense boundary** (anywhere above it). Without one, React throws an error.
3. The loader function is called only once; the result is cached.

### 2.2 Props and refs

Lazy components behave like normal components:

```jsx
const Chart = lazy(() => import("./Chart"));
<Chart data={data} onSelect={handleSelect} />
```

### 2.3 Dynamic import beyond components

You can lazy-load any module on demand, not only components:

```jsx
async function exportPdf() {
  const { jsPDF } = await import("jspdf"); // heavy library loaded only on click
  const doc = new jsPDF();
  doc.text("Hello", 10, 10);
  doc.save("file.pdf");
}

<button onClick={exportPdf}>Export PDF</button>
```

This is not Suspense related but achieves the same goal: keeping rarely used code out of the main bundle.

---

## 3. Suspense Boundaries and Fallbacks

### 3.1 Where the fallback appears

The fallback shows in place of the **entire Suspense subtree**, not just the suspending component.

```jsx
<Suspense fallback={<Skeleton />}>
  <Header />      {/* ready */}
  <Feed />        {/* suspends */}
  <Sidebar />     {/* ready */}
</Suspense>
// While Feed suspends: only <Skeleton /> shows; Header and Sidebar are hidden too.
```

To avoid hiding unrelated parts, use **multiple, smaller boundaries**:

```jsx
<Header />
<Suspense fallback={<FeedSkeleton />}>
  <Feed />
</Suspense>
<Suspense fallback={<SidebarSkeleton />}>
  <Sidebar />
</Suspense>
```

### 3.2 Fallback design

Good fallbacks:

- Match the **layout** of the real content (skeletons) to reduce layout shift.
- Are lightweight (do not lazy-load the fallback itself).
- Can be `null` for tiny, non-critical pieces.

```jsx
function PostSkeleton() {
  return (
    <div aria-busy="true" aria-live="polite">
      <div className="skeleton title" />
      <div className="skeleton line" />
      <div className="skeleton line short" />
    </div>
  );
}
```

### 3.3 Granularity: how many boundaries?

| Placement | Effect |
|-----------|--------|
| One boundary at the app root | Whole app is replaced by a spinner (simple, jarring) |
| Boundary per route | Navigation shows a page-level loader; layout stays |
| Boundary per widget | Independent loading; the page fills in progressively |
| Boundary around a modal or tab content | Only the new piece shows a loader |

A good default: a boundary per **route** plus boundaries around slow, independent **widgets**.

### 3.4 Fallback state is thrown away

When a component suspends **for the first time** (during initial mount), its not-yet-committed state is discarded. When it suspends **again** after having been shown, React keeps the already-rendered state of the already mounted components (they are hidden with `display: none`, effects are cleaned up and re-run when shown again).

### 3.5 Suspense and Error handling together

```jsx
<ErrorBoundary fallback={<p>Could not load.</p>}>
  <Suspense fallback={<Spinner />}>
    <Page />
  </Suspense>
</ErrorBoundary>
```

Suspense handles **waiting**; an error boundary handles **failure**. You usually need both (see the error boundaries note).

---

## 4. Code Splitting Strategies

Code splitting divides the bundle into pieces loaded on demand, reducing the initial JavaScript the browser must download, parse and run.

### 4.1 Route-based splitting (most effective)

```jsx
import { lazy, Suspense } from "react";
import { BrowserRouter, Routes, Route } from "react-router-dom";

const Home = lazy(() => import("./pages/Home"));
const Dashboard = lazy(() => import("./pages/Dashboard"));
const Admin = lazy(() => import("./pages/Admin"));

export default function App() {
  return (
    <BrowserRouter>
      <Suspense fallback={<p>Loading page...</p>}>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/dashboard" element={<Dashboard />} />
          <Route path="/admin" element={<Admin />} />
        </Routes>
      </Suspense>
    </BrowserRouter>
  );
}
```

Users only download code for the page they visit.

### 4.2 Component-based splitting

Split heavy components that are rarely seen: modals, rich text editors, charts, maps, code editors, PDF viewers.

```jsx
const RichEditor = lazy(() => import("./RichEditor"));

function PostForm() {
  const [editing, setEditing] = useState(false);
  return (
    <>
      <button onClick={() => setEditing(true)}>Write</button>
      {editing && (
        <Suspense fallback={<EditorSkeleton />}>
          <RichEditor />
        </Suspense>
      )}
    </>
  );
}
```

### 4.3 Feature or role-based splitting

```jsx
const AdminPanel = lazy(() => import("./AdminPanel"));

function Layout({ user }) {
  return (
    <>
      <MainContent />
      {user.isAdmin && (
        <Suspense fallback={null}>
          <AdminPanel />
        </Suspense>
      )}
    </>
  );
}
```

Non-admin users never download the admin code.

### 4.4 Library splitting and vendor chunks

Vite example with manual chunks:

```js
// vite.config.js
export default {
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          react: ["react", "react-dom"],
          charts: ["recharts"],
        },
      },
    },
  },
};
```

Splitting stable vendor code into its own chunk improves long-term browser caching: app code changes do not invalidate the vendor chunk.

### 4.5 Viewport or interaction based loading

```jsx
function LazyOnVisible({ loader, fallback }) {
  const [Component, setComponent] = useState(null);
  const ref = useRef(null);

  useEffect(() => {
    const io = new IntersectionObserver(([entry]) => {
      if (entry.isIntersecting) {
        loader().then((m) => setComponent(() => m.default));
        io.disconnect();
      }
    });
    io.observe(ref.current);
    return () => io.disconnect();
  }, [loader]);

  return <div ref={ref}>{Component ? <Component /> : fallback}</div>;
}

<LazyOnVisible loader={() => import("./HeavyChart")} fallback={<ChartSkeleton />} />
```

(`setComponent(() => m.default)` uses a function so React does not treat the component as an updater.)

### 4.6 What not to split

- Tiny components (the extra request costs more than it saves).
- Above the fold content needed for the first paint.
- Components used on nearly every page.

---

## 5. Named Exports and lazy

`React.lazy` requires the module's **default** export. For named exports, adapt the promise:

```jsx
// UserCard.jsx
export function UserCard() { /* ... */ }

// App.jsx
const UserCard = lazy(() =>
  import("./UserCard").then((module) => ({ default: module.UserCard }))
);
```

Alternative: add a re-export file.

```jsx
// UserCard.lazy.js
export { UserCard as default } from "./UserCard";

// App.jsx
const UserCard = lazy(() => import("./UserCard.lazy"));
```

A tiny helper:

```jsx
function lazyNamed(loader, name) {
  return lazy(() => loader().then((m) => ({ default: m[name] })));
}

const UserCard = lazyNamed(() => import("./UserCard"), "UserCard");
```

Note: with tree shaking, importing a named export by `.then` still keeps the chunk small as long as the module only contains what it needs.

---

## 6. Preloading and Prefetching

Lazy loading saves initial bytes but can delay the moment the user needs the code. Preloading hides that delay.

### 6.1 Preload on hover or focus

```jsx
const loadDashboard = () => import("./pages/Dashboard");
const Dashboard = lazy(loadDashboard);

function Nav() {
  return (
    <Link
      to="/dashboard"
      onMouseEnter={loadDashboard}   // start downloading early
      onFocus={loadDashboard}
    >
      Dashboard
    </Link>
  );
}
```

Calling `loadDashboard()` twice is harmless: the bundler's module cache returns the same promise.

### 6.2 Preload when idle

```jsx
useEffect(() => {
  const id = requestIdleCallback(() => {
    import("./pages/Settings");
    import("./pages/Profile");
  });
  return () => cancelIdleCallback(id);
}, []);
```

### 6.3 Bundler hints

```js
// webpack magic comments
const Reports = lazy(() => import(/* webpackChunkName: "reports" */ "./Reports"));
const Help = lazy(() => import(/* webpackPrefetch: true */ "./Help"));   // load during idle
const Login = lazy(() => import(/* webpackPreload: true */ "./Login"));  // load in parallel now
```

Vite generates `<link rel="modulepreload">` for statically known dependencies automatically.

### 6.4 Preload helper attached to lazy component

```jsx
function lazyWithPreload(factory) {
  const Component = lazy(factory);
  Component.preload = factory;
  return Component;
}

const Chart = lazyWithPreload(() => import("./Chart"));

<button onMouseEnter={() => Chart.preload()} onClick={open}>Show chart</button>
```

### 6.5 React DOM resource hints

```jsx
import { preload, preinit } from "react-dom";

preload("/fonts/inter.woff2", { as: "font", type: "font/woff2", crossOrigin: "anonymous" });
preinit("/analytics.js", { as: "script" });
```

---

## 7. Handling Load Failures

Dynamic imports can fail: offline users, flaky networks, or a new deployment that deleted old chunk files ("ChunkLoadError").

### 7.1 Error boundary around lazy components

```jsx
import { ErrorBoundary } from "react-error-boundary";

function LoadError({ error, resetErrorBoundary }) {
  return (
    <div role="alert">
      <p>Failed to load this section.</p>
      <button onClick={resetErrorBoundary}>Try again</button>
    </div>
  );
}

<ErrorBoundary FallbackComponent={LoadError}>
  <Suspense fallback={<Spinner />}>
    <Reports />
  </Suspense>
</ErrorBoundary>
```

A caveat: a rejected `lazy` promise is cached, so "Try again" re-rendering the same lazy component will fail again. Use a retry wrapper:

### 7.2 Retry with backoff

```jsx
function retry(fn, retries = 3, delay = 500) {
  return new Promise((resolve, reject) => {
    fn().then(resolve).catch((err) => {
      if (retries === 0) return reject(err);
      setTimeout(() => {
        retry(fn, retries - 1, delay * 2).then(resolve, reject);
      }, delay);
    });
  });
}

const Reports = lazy(() => retry(() => import("./Reports")));
```

### 7.3 Reload on stale deployment

```jsx
const Page = lazy(() =>
  import("./Page").catch((err) => {
    // chunk 404 after deploy: reload once to get new index.html
    if (!sessionStorage.getItem("chunk-reloaded")) {
      sessionStorage.setItem("chunk-reloaded", "1");
      window.location.reload();
    }
    throw err;
  })
);
```

Vite also dispatches a `vite:preloadError` event on window you can use to reload.

---

## 8. Data Fetching with Suspense

### 8.1 The mental model

With Suspense the component **reads** data as if it were synchronous. If the data is not ready it suspends. This replaces:

```jsx
// Effect-based: loading and error states in every component, waterfalls, race conditions
const [data, setData] = useState(null);
const [loading, setLoading] = useState(true);
useEffect(() => { /* fetch... */ }, []);
if (loading) return <Spinner />;
```

with:

```jsx
function Profile({ id }) {
  const user = useSuspenseQuery(userQuery(id)).data; // always defined here
  return <h1>{user.name}</h1>;
}
```

### 8.2 Using use(promise)

```jsx
import { use, Suspense, useMemo } from "react";

const cache = new Map();
function getUser(id) {
  if (!cache.has(id)) cache.set(id, fetch(`/api/users/${id}`).then((r) => r.json()));
  return cache.get(id);
}

function Profile({ id }) {
  const user = use(getUser(id));
  return <h1>{user.name}</h1>;
}

function Page({ id }) {
  return (
    <Suspense fallback={<ProfileSkeleton />}>
      <Profile id={id} />
    </Suspense>
  );
}
```

The promise **must be stable** between renders (cached). Creating a new promise inside the rendering component produces an infinite loop.

### 8.3 TanStack Query

```jsx
import { useSuspenseQuery, QueryClient, QueryClientProvider } from "@tanstack/react-query";

const queryClient = new QueryClient();

function Todos() {
  const { data } = useSuspenseQuery({
    queryKey: ["todos"],
    queryFn: () => fetch("/api/todos").then((r) => r.json()),
  });
  return <ul>{data.map((t) => <li key={t.id}>{t.title}</li>)}</ul>;
}

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <Suspense fallback={<p>Loading todos...</p>}>
        <Todos />
      </Suspense>
    </QueryClientProvider>
  );
}
```

`useSuspenseQuery` guarantees `data` is defined; errors are thrown to the nearest error boundary. Pair with `QueryErrorResetBoundary` for retry.

### 8.4 Avoiding waterfalls

A waterfall happens when a child only starts fetching after the parent finished.

```jsx
// Waterfall: Comments does not start fetching until Post has rendered
function Post({ id }) {
  const post = use(getPost(id));
  return (
    <>
      <h1>{post.title}</h1>
      <Suspense fallback="Loading comments..."><Comments id={id} /></Suspense>
    </>
  );
}
```

Fixes:

1. **Start fetches early** (route loader, event handler, or parent) and pass the promises down:

```jsx
function PostPage({ id }) {
  const postPromise = getPost(id);       // both start now, in parallel
  const commentsPromise = getComments(id);
  return (
    <>
      <Suspense fallback="Loading post..."><Post promise={postPromise} /></Suspense>
      <Suspense fallback="Loading comments..."><Comments promise={commentsPromise} /></Suspense>
    </>
  );
}
```

2. Use sibling Suspense boundaries so independent pieces load concurrently.
3. Use router loaders (React Router, TanStack Router, Next.js) that fetch before render.

### 8.5 Render-as-you-fetch vs fetch-on-render

| Pattern | Description | Result |
|---------|-------------|--------|
| Fetch-on-render | Fetch in effects after component renders | Waterfalls, flicker |
| Fetch-then-render | Wait for all data before rendering anything | Slow first paint |
| Render-as-you-fetch | Start fetch immediately, render as data arrives, Suspense for gaps | Best |

### 8.6 Caching and cache invalidation

React's `cache` function (Server Components) memoizes per request:

```jsx
import { cache } from "react";

export const getUser = cache(async (id) => {
  return db.user.findUnique({ where: { id } });
});
// getUser(1) called from many components in one request: one DB query
```

On the client, rely on a data library (TanStack Query, SWR, Apollo, Relay) for caching, deduplication, refetching and invalidation.

---

## 9. Transitions and Suspense

By default, if a component that is already visible suspends again (for example, the route changed), React replaces the content with the fallback. This causes "loading flashes". **Transitions** prevent that: React keeps the old UI on screen until the new one is ready.

```jsx
function App() {
  const [tab, setTab] = useState("home");
  const [isPending, startTransition] = useTransition();

  function selectTab(next) {
    startTransition(() => setTab(next)); // old tab stays until new tab is ready
  }

  return (
    <>
      <nav>
        {["home", "posts", "contact"].map((t) => (
          <button key={t} onClick={() => selectTab(t)} disabled={isPending && t === tab}>
            {t}
          </button>
        ))}
      </nav>
      <div style={{ opacity: isPending ? 0.6 : 1 }}>
        <Suspense fallback={<Spinner />}>
          {tab === "home" && <Home />}
          {tab === "posts" && <Posts />}   {/* lazy and/or data suspending */}
          {tab === "contact" && <Contact />}
        </Suspense>
      </div>
    </>
  );
}
```

Facts:

- A transition **does not show** fallbacks for boundaries that are already visible; it only shows the fallback for **newly mounting** boundaries.
- `isPending` lets you show subtle inline feedback.
- Router libraries use transitions internally for navigation (React Router v7 and Next.js).
- `useDeferredValue` is the equivalent for values: the UI keeps showing the old results while the deferred (new) value suspends.

```jsx
function Search() {
  const [query, setQuery] = useState("");
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;

  return (
    <>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <Suspense fallback={<p>Searching...</p>}>
        <div style={{ opacity: isStale ? 0.5 : 1 }}>
          <Results query={deferredQuery} />
        </div>
      </Suspense>
    </>
  );
}
```

### 9.1 Preventing already revealed content from hiding

Use the `key` prop carefully: changing `key` remounts the subtree and, with a non-transition update, would show the fallback again. Prefer passing new props and updating inside a transition.

---

## 10. Nested Boundaries and Reveal Order

### 10.1 Nearest boundary wins

```jsx
<Suspense fallback={<PageSpinner />}>
  <Layout>
    <Suspense fallback={<WidgetSpinner />}>
      <Widget />     {/* suspends: WidgetSpinner shows */}
    </Suspense>
  </Layout>
</Suspense>
```

Only the nearest ancestor boundary reacts.

### 10.2 Progressive reveal

When siblings are wrapped in separate boundaries, React reveals each as soon as it is ready. React also **throttles reveals** slightly (a few hundred ms) to avoid a chaotic stream of changes.

### 10.3 SuspenseList-like coordination

`<SuspenseList>` (experimental, not stable) was meant to coordinate order. Without it, coordinate by nesting:

```jsx
// Show Sidebar only after Main is revealed: nest the boundary
<Suspense fallback={<MainSkeleton />}>
  <Main />
  <Suspense fallback={<SidebarSkeleton />}>
    <Sidebar />
  </Suspense>
</Suspense>
```

Here Sidebar's own fallback appears only after Main has loaded.

### 10.4 Boundaries and layout shift

Reserve space in fallbacks (fixed heights or aspect-ratio) so content does not jump when it appears.

---

## 11. Server Rendering and Streaming

### 11.1 The problem Suspense solves on the server

Without Suspense, SSR is all-or-nothing: the server must fetch **all** data for the page, render **all** HTML, send it, and the client must hydrate **all** JS before anything is interactive.

With Suspense:

1. The server sends the HTML shell with fallbacks immediately.
2. When slow data resolves, the server streams extra HTML and a tiny inline script that swaps the fallback with the real content, with no JS bundle required for that swap.
3. The client hydrates each Suspense boundary independently.

### 11.2 Streaming APIs

```jsx
// Node.js streaming
import { renderToPipeableStream } from "react-dom/server";

app.get("/", (req, res) => {
  const { pipe, abort } = renderToPipeableStream(<App />, {
    bootstrapScripts: ["/main.js"],
    onShellReady() {
      // Shell (everything outside suspended boundaries) is ready
      res.statusCode = 200;
      res.setHeader("Content-Type", "text/html");
      pipe(res);                       // start streaming
    },
    onShellError(error) {
      res.statusCode = 500;
      res.send("<h1>Something went wrong</h1>");
    },
    onError(error) {
      console.error(error);            // errors inside boundaries (client will retry)
    },
  });
  setTimeout(abort, 10000);            // give up after 10 seconds
});
```

```jsx
// Web Streams (edge runtimes, Deno, Bun, Cloudflare)
import { renderToReadableStream } from "react-dom/server";

const stream = await renderToReadableStream(<App />, {
  bootstrapScripts: ["/main.js"],
});
return new Response(stream, { headers: { "Content-Type": "text/html" } });
```

| Option | Purpose |
|--------|---------|
| `onShellReady` | Send early for the fastest first byte and best user experience |
| `onAllReady` | Wait for everything; use for crawlers and static generation |
| `onShellError` | Failure before anything could be sent: respond with an error page |
| `onError` | Log any error, including inside Suspense boundaries |

### 11.3 Out of order streaming in action

```jsx
export default function Page() {
  return (
    <>
      <Header />
      <Suspense fallback={<PostsSkeleton />}>
        <Posts />          {/* slow: streamed later */}
      </Suspense>
      <Footer />
    </>
  );
}
```

Browser receives: Header + PostsSkeleton + Footer first. Later the server pushes the `<Posts />` HTML and React swaps it in.

### 11.4 Errors while streaming

- If a component **inside** a Suspense boundary throws on the server, React sends the fallback and lets the **client** retry rendering that boundary (you may see the real error there or get it to succeed).
- If an error occurs in the **shell**, nothing has been sent yet, so you can respond with a proper 500 page.
- Once streaming has started, the HTTP status code (200) cannot be changed.

### 11.5 Server Components and Suspense

In Server Components frameworks (Next.js App Router), an `async` component can `await` directly. A `loading.js` file creates an automatic Suspense boundary around a route segment.

```jsx
// app/posts/page.jsx
export default async function Posts() {
  const posts = await getPosts();     // suspends on the server
  return <ul>{posts.map((p) => <li key={p.id}>{p.title}</li>)}</ul>;
}

// app/posts/loading.jsx
export default function Loading() { return <PostsSkeleton />; }
```

---

## 12. Selective Hydration

Suspense also enables **selective hydration** on the client:

- The client can hydrate boundaries independently and in any order.
- Hydration of one boundary does not block hydration of others, nor does it block the browser's main thread for too long (React yields).
- **Interaction priority**: if the user clicks inside a not-yet-hydrated boundary, React prioritizes hydrating that boundary first, replays the click event, and the UI responds.

```jsx
<Layout>
  <NavBar />
  <Suspense fallback={<Spinner />}>
    <Sidebar />     {/* hydrates independently */}
  </Suspense>
  <Suspense fallback={<Spinner />}>
    <MainContent /> {/* if user clicks here first, this hydrates first */}
  </Suspense>
</Layout>
```

Lazy components work with SSR too: with `React.lazy`, the server streams the lazy component's HTML, and the client loads the chunk during hydration of that boundary. For SSR-heavy apps, ensure the chunk is preloaded (frameworks such as Next.js and Remix/React Router do this through manifest data).

---

## 13. Bundle Analysis and Tuning

Measure before and after splitting.

```bash
# Vite
npm i -D rollup-plugin-visualizer
```

```js
// vite.config.js
import { visualizer } from "rollup-plugin-visualizer";
export default { plugins: [visualizer({ open: true })] };
```

```bash
# webpack
npx webpack --profile --json > stats.json   # upload to webpack.github.io/analyse
# or use webpack-bundle-analyzer

# Source map explorer for any bundler
npx source-map-explorer dist/assets/*.js
```

Checklist:

1. Find the largest dependencies (moment, lodash full import, icon packs, chart libraries).
2. Replace with lighter ones or import specific modules (`import debounce from "lodash/debounce"`).
3. Split routes and heavy features using `lazy`.
4. Ensure tree shaking works: ES modules, `"sideEffects": false` in libraries.
5. Compress (Brotli/gzip) and serve with HTTP/2 or HTTP/3 and long-lived cache headers for hashed files.
6. Track Core Web Vitals: LCP, INP, CLS. A good split should improve LCP and TBT without increasing CLS.

Budget guideline: aim for less than roughly 150-200 KB (gzipped) of JavaScript on the critical path for the initial route.

---

## 14. Common Mistakes

1. **Declaring `lazy` inside a component**: the component type changes each render, state is reset, and the chunk may be re-requested.
2. **No Suspense boundary above lazy component**: React throws "A React component suspended while rendering, but no fallback UI was specified".
3. **One giant boundary at the root**: any suspension blanks the whole app. Use per-route and per-widget boundaries.
4. **Creating a new promise on every render with `use`**: infinite suspending loop.
5. **Expecting Suspense to detect `useEffect` fetches**: it cannot. Use `use`, a Suspense-capable library, or a framework.
6. **Importing the lazy module statically elsewhere**: a static `import` of the same file anywhere in the main graph puts it back in the main bundle and defeats splitting.
7. **Lazy loading tiny or critical components**: adds latency without savings.
8. **Forgetting error boundaries**: a failed chunk or fetch crashes the tree.
9. **Ignoring transitions**: navigating produces flashes of spinners on already visible UI.
10. **Fallbacks that cause layout shift**: use skeletons with fixed dimensions.
11. **Named export with `lazy`** without mapping to `default`: error "Element type is invalid".
12. **Waterfalls**: nested components fetching sequentially. Hoist and parallelize fetches.
13. **Awaiting everything in an SSR shell**: place slow data behind Suspense so the shell can flush quickly.

---

## Quick Cheat Sheet

```jsx
// Lazy component
const Page = lazy(() => import("./Page"));                       // default export
const Named = lazy(() => import("./M").then((m) => ({ default: m.Named })));

// Boundary
<Suspense fallback={<Skeleton />}>
  <Page />
</Suspense>

// Error + Suspense
<ErrorBoundary fallback={<Oops />}>
  <Suspense fallback={<Spinner />}><Page /></Suspense>
</ErrorBoundary>

// Avoid flashes
startTransition(() => setRoute(next));
const deferred = useDeferredValue(value);

// Preload
const load = () => import("./Page");
<a onMouseEnter={load} />
```

| Topic | Remember |
|-------|----------|
| `lazy` | Top level only, default export, needs Suspense above |
| Fallback | Replaces the whole boundary subtree; use skeletons |
| Boundaries | One per route plus per slow widget |
| Data | Use `use(stableProvider)`, `useSuspenseQuery`, framework loaders |
| Waterfalls | Start fetches early, parallel boundaries |
| Transitions | Keep old UI while new suspends |
| Streaming | `renderToPipeableStream` / `renderToReadableStream`, `onShellReady` |
| Hydration | Selective: boundaries hydrate independently, clicks get priority |
| Failures | Error boundary + retry strategy for chunk errors |
| Tools | Bundle visualizer, Lighthouse, Web Vitals |

---

## Practice Questions

1. What are the requirements for a module passed to `React.lazy`, and how do you lazy load a named export?
2. Why should `lazy()` never be called inside a component body?
3. What exactly does a Suspense fallback replace: only the suspending component or the whole boundary?
4. Name three kinds of things that can trigger Suspense and one that cannot.
5. How can you avoid showing the fallback again when navigating between tabs in an already displayed boundary?
6. What is a data fetching waterfall and how does Suspense-friendly code avoid it?
7. How do you reduce the delay of lazy loaded routes without loading everything upfront?
8. What happens when a lazy chunk fails to load, and how would you handle it?
9. How does streaming SSR with Suspense improve time to first byte and interactivity?
10. What is selective hydration?

<details>
<summary>Answers</summary>

1. The function must return a promise of a module whose **default export** is a React component (usually `() => import("./X")`). For a named export, map it: `import("./X").then((m) => ({ default: m.Name }))`, or add a re-export file with `export { Name as default }`.

2. Each render would create a new lazy component type. React sees a different component, unmounts the old one and loses state, and the loader may be triggered again, causing repeated suspending. Declare it once at module scope.

3. The whole boundary subtree is replaced by the fallback (including siblings that were ready). Use smaller boundaries to limit the effect.

4. Lazy components (`React.lazy`), `use(promise)`, Suspense-enabled data libraries/frameworks (TanStack Query, Relay, Next.js), and stylesheets with `precedence`. Data fetched in `useEffect` or event handlers cannot trigger Suspense.

5. Wrap the state update in `startTransition` (or use `useDeferredValue`). React keeps the old UI visible until the new one is ready and gives you `isPending` for subtle feedback.

6. A waterfall is when requests run sequentially because each child starts fetching only after its parent has rendered. Avoid by starting all fetches early (loaders, parent/event handler) and passing promises or using sibling Suspense boundaries so they load in parallel (render-as-you-fetch).

7. Preload: call the dynamic import on hover/focus of links, during idle time (`requestIdleCallback`), or with bundler hints such as `webpackPrefetch`. The second import call reuses the same cached module promise.

8. The lazy promise rejects, React throws during render, and the nearest error boundary catches it. Show a retry UI, retry the import with backoff (note that a rejected lazy is cached, so wrap the loader in a retry), and for stale deployments reload the page once to fetch fresh assets.

9. The server sends the shell (with fallbacks) immediately, so the first byte and first paint are early. Slow parts stream later as HTML plus a small swap script, without waiting for all data. Hydration then proceeds per boundary rather than all at once.

10. It is the ability of React to hydrate Suspense boundaries independently, in priority order. If the user interacts with a not-yet-hydrated boundary, React hydrates it first and replays the event, so the page does not need to be fully hydrated before parts are usable.

</details>
