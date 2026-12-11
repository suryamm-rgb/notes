# React Router

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What React Router Is and Which Version to Use](#1-what-react-router-is-and-which-version-to-use)
2. [Installation and Router Setup](#2-installation-and-router-setup)
3. [Routes and Links](#3-routes-and-links)
4. [Nested Routes and Outlet](#4-nested-routes-and-outlet)
5. [Dynamic Segments and useParams](#5-dynamic-segments-and-useparams)
6. [Search Params](#6-search-params)
7. [Programmatic Navigation](#7-programmatic-navigation)
8. [Location and State](#8-location-and-state)
9. [Loaders](#9-loaders)
10. [Actions and Forms](#10-actions-and-forms)
11. [Fetchers and Non Navigating Mutations](#11-fetchers-and-non-navigating-mutations)
12. [Pending UI and Navigation State](#12-pending-ui-and-navigation-state)
13. [Deferred Data and Streaming](#13-deferred-data-and-streaming)
14. [Protected Routes](#14-protected-routes)
15. [Lazy Routes and Code Splitting](#15-lazy-routes-and-code-splitting)
16. [errorElement and Error Handling](#16-errorelement-and-error-handling)
17. [Route Configuration Options](#17-route-configuration-options)
18. [Framework Mode in React Router v7](#18-framework-mode-in-react-router-v7)
19. [Testing and Best Practices](#19-testing-and-best-practices)
20. [Common Mistakes](#20-common-mistakes)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

---

## 1. What React Router Is and Which Version to Use

React Router is the standard routing library for React: it maps the **URL** to **UI**, enables client side navigation without full page reloads, and (in newer versions) coordinates data loading and mutations with navigation.

Version overview:

| Version | Notes |
|---------|-------|
| v5 | `Switch`, `component` prop, `useHistory`. Legacy |
| v6 | `Routes`, `element` prop, `useNavigate`, relative routes, nested routes. v6.4 added **data APIs** (loaders, actions, `createBrowserRouter`) |
| v7 | The successor of v6 and Remix. Same API in **library mode**, import from `react-router` (the separate `react-router-dom` package re-exports it). Adds **framework mode** (Vite plugin, typegen, SSR, file or config based routes) |

Upgrade path: v6 to v7 is mostly non-breaking if you enabled the v7 future flags; imports change to `react-router`.

Three ways to use it:

1. **Declarative mode**: `<BrowserRouter>`, `<Routes>`, `<Route>`. Routing only.
2. **Data mode**: `createBrowserRouter` plus `<RouterProvider>`. Adds loaders, actions, fetchers, `errorElement`.
3. **Framework mode** (v7): full framework with SSR, code splitting, type safety.

These notes mainly use **data mode**, since it is the recommended approach for SPAs, and mention declarative equivalents.

---

## 2. Installation and Router Setup

```bash
npm install react-router          # v7 (react-router-dom still works and re-exports)
# v6: npm install react-router-dom
```

### 2.1 Declarative router

```jsx
import { BrowserRouter, Routes, Route } from "react-router";

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}
```

### 2.2 Data router (recommended)

```jsx
import { createBrowserRouter, RouterProvider } from "react-router";
import { createRoot } from "react-dom/client";

const router = createBrowserRouter([
  { path: "/", element: <Home /> },
  { path: "/about", element: <About /> },
  { path: "*", element: <NotFound /> },
]);

createRoot(document.getElementById("root")).render(<RouterProvider router={router} />);
```

### 2.3 Router types

| Router | Use for |
|--------|---------|
| `createBrowserRouter` / `BrowserRouter` | Web apps with clean URLs (`/about`). Server must serve `index.html` for unknown paths |
| `createHashRouter` / `HashRouter` | Static hosts without rewrite support (`/#/about`) |
| `createMemoryRouter` / `MemoryRouter` | Tests, React Native, embedded widgets |
| `StaticRouter` / `createStaticHandler` | Server side rendering |

### 2.4 Server fallback for SPAs

A refresh at `/users/5` asks the server for that path. Configure rewrites to `index.html`:

```nginx
location / { try_files $uri /index.html; }
```

Vite dev server and `vite preview` handle this automatically.

### 2.5 JSX style data routes

```jsx
import { createRoutesFromElements, createBrowserRouter, Route } from "react-router";

const router = createBrowserRouter(
  createRoutesFromElements(
    <Route path="/" element={<Root />}>
      <Route index element={<Home />} />
      <Route path="about" element={<About />} />
    </Route>
  )
);
```

The object syntax and the JSX syntax are equivalent; objects are easier to type and manipulate.

---

## 3. Routes and Links

### 3.1 Route matching

- Paths are matched by **ranking** (specificity), not by order (unlike v5).
- `path="*"` is a catch-all.
- `index` routes render in the parent's `<Outlet />` when the URL matches the parent exactly.
- Trailing slashes are ignored by default; matching is case insensitive unless `caseSensitive` is set.

```jsx
{ path: "/users", element: <Users /> },
{ path: "/users/new", element: <NewUser /> },     // beats /users/:id
{ path: "/users/:id", element: <User /> },
```

### 3.2 Link

```jsx
import { Link } from "react-router";

<Link to="/about">About</Link>                          // absolute
<Link to="team">Team</Link>                             // relative to the current route
<Link to="..">Up one route</Link>                       // route-relative parent
<Link to="/search?q=react#results">Search</Link>
<Link to={{ pathname: "/users", search: "?page=2" }}>Page 2</Link>
<Link to="/profile" state={{ from: "home" }}>Profile</Link>
<Link to="/old" replace>Replace history entry</Link>
<Link to="/docs" reloadDocument>Full page load</Link>
<Link to="/next" viewTransition>Animated (View Transitions API)</Link>
<Link to="/inbox" prefetch="intent">Prefetch on hover</Link>   {/* framework mode */}
```

`Link` renders an `<a href>`; Ctrl/Cmd+click, open in new tab and right click all work. Do **not** use plain `<a href="/about">` for internal navigation (it reloads the page).

### 3.3 NavLink

`NavLink` knows whether it is active, for menus.

```jsx
import { NavLink } from "react-router";

<NavLink
  to="/messages"
  className={({ isActive, isPending }) =>
    isActive ? "link active" : isPending ? "link pending" : "link"
  }
  style={({ isActive }) => ({ fontWeight: isActive ? "bold" : "normal" })}
>
  {({ isActive }) => <span>Messages {isActive && "(here)"}</span>}
</NavLink>
```

- Adds `aria-current="page"` and an `active` class automatically.
- `end` prop: by default `/messages` is active also for `/messages/5`. With `end` it matches only the exact path. The root link `to="/"` is always `end`.

### 3.4 Navigate (redirect element)

```jsx
<Route path="/old-path" element={<Navigate to="/new-path" replace />} />
```

---

## 4. Nested Routes and Outlet

Routes can be nested so that URL segments map to nested **layouts**. A parent route renders shared UI, and `<Outlet />` marks where the matching child renders.

```jsx
const router = createBrowserRouter([
  {
    path: "/",
    element: <RootLayout />,
    children: [
      { index: true, element: <Home /> },                  // "/"
      { path: "about", element: <About /> },               // "/about"
      {
        path: "dashboard",
        element: <DashboardLayout />,
        children: [
          { index: true, element: <Overview /> },          // "/dashboard"
          { path: "settings", element: <Settings /> },     // "/dashboard/settings"
          { path: "reports/:reportId", element: <Report /> },
        ],
      },
    ],
  },
]);
```

```jsx
import { Outlet, NavLink } from "react-router";

function RootLayout() {
  return (
    <>
      <header>
        <NavLink to="/">Home</NavLink>
        <NavLink to="/dashboard">Dashboard</NavLink>
      </header>
      <main>
        <Outlet />        {/* child route renders here */}
      </main>
      <footer>(c) 2026</footer>
    </>
  );
}

function DashboardLayout() {
  return (
    <div className="dash">
      <aside>
        <NavLink to="." end>Overview</NavLink>
        <NavLink to="settings">Settings</NavLink>
      </aside>
      <section><Outlet /></section>
    </div>
  );
}
```

### 4.1 Layout routes without a path

A route with no `path` groups children under a layout without adding a URL segment:

```jsx
{
  element: <MarketingLayout />,          // no path
  children: [
    { path: "pricing", element: <Pricing /> },   // "/pricing"
    { path: "contact", element: <Contact /> },   // "/contact"
  ],
},
{
  element: <AppLayout />,
  children: [{ path: "app", element: <App /> }],
},
```

### 4.2 Passing context to child routes

```jsx
function DashboardLayout() {
  const [filter, setFilter] = useState("all");
  return <Outlet context={{ filter, setFilter }} />;
}

function Overview() {
  const { filter } = useOutletContext();
  return <p>Filter: {filter}</p>;
}
```

### 4.3 Relative links and paths

- `to="settings"` is relative to the **route hierarchy**, not just the URL string.
- `to=".."` goes up one **route** (parent), `relative="path"` makes `..` strip one URL **segment**.

```jsx
<Link to=".." relative="path">Up one URL segment</Link>
```

### 4.4 Optional segments and splats

```jsx
{ path: "files/*", element: <FileBrowser /> }       // /files/a/b/c -> params["*"] = "a/b/c"
{ path: "products/:category?", element: <Products /> } // optional segment
```

---

## 5. Dynamic Segments and useParams

A segment starting with `:` is a **dynamic parameter**.

```jsx
{ path: "users/:userId", element: <User /> }
{ path: "users/:userId/posts/:postId", element: <Post /> }
```

```jsx
import { useParams } from "react-router";

function User() {
  const { userId } = useParams();      // always a string (or undefined)
  return <h1>User {userId}</h1>;
}
```

Notes:

- Params are **strings**; convert with `Number(userId)` when needed and validate.
- A splat gives `params["*"]`.
- Params are available to **loaders and actions** too through the `params` argument.
- Match nested params: `useParams` returns params from **all** matched ancestors.

```jsx
function Post() {
  const { userId, postId } = useParams();
  const id = Number(postId);
  if (Number.isNaN(id)) throw new Response("Bad id", { status: 400 });
  return <p>User {userId}, post {id}</p>;
}
```

### 5.1 Building links with params

```jsx
import { generatePath } from "react-router";

generatePath("/users/:id/posts/:postId", { id: 5, postId: 9 }); // "/users/5/posts/9"
```

### 5.2 useMatches and handle

Attach metadata to routes (breadcrumbs, page titles) with `handle`:

```jsx
{ path: "users/:id", element: <User />, handle: { crumb: (data) => data.user.name } }

function Breadcrumbs() {
  const matches = useMatches();
  return (
    <nav>
      {matches
        .filter((m) => m.handle?.crumb)
        .map((m) => <span key={m.id}>{m.handle.crumb(m.data)}</span>)}
    </nav>
  );
}
```

---

## 6. Search Params

The query string (`?page=2&sort=asc`) is state stored in the URL: shareable, bookmarkable, and preserved on refresh.

```jsx
import { useSearchParams } from "react-router";

function ProductList() {
  const [searchParams, setSearchParams] = useSearchParams();

  const page = Number(searchParams.get("page") ?? 1);
  const sort = searchParams.get("sort") ?? "name";
  const tags = searchParams.getAll("tag");          // ?tag=a&tag=b -> ["a", "b"]

  function goToPage(next) {
    setSearchParams((prev) => {
      const params = new URLSearchParams(prev);     // keep other params
      params.set("page", String(next));
      return params;
    });
  }

  return (
    <>
      <select
        value={sort}
        onChange={(e) => setSearchParams({ sort: e.target.value, page: "1" })}  // replaces ALL params
      >
        <option value="name">Name</option>
        <option value="price">Price</option>
      </select>

      <button onClick={() => goToPage(page + 1)}>Next</button>
      <p>Page {page}, sorting by {sort}</p>
    </>
  );
}
```

Facts:

- `searchParams` is a standard `URLSearchParams`. Values are strings.
- `setSearchParams(obj)` **replaces** the entire query; use the functional form to merge.
- By default each call pushes a history entry; pass `{ replace: true }` for typing-based filters:

```jsx
setSearchParams({ q: value }, { replace: true });
```

- Changing search params **re-runs loaders** of matched routes (unless `shouldRevalidate` says otherwise).

### 6.1 Search params in loaders

```jsx
export async function loader({ request }) {
  const url = new URL(request.url);
  const q = url.searchParams.get("q") ?? "";
  const page = Number(url.searchParams.get("page") ?? 1);
  return { results: await search(q, page), q, page };
}
```

### 6.2 A GET form that drives the URL

```jsx
import { Form } from "react-router";

<Form method="get" action="/search">
  <input name="q" defaultValue={q} />
  <button>Search</button>
</Form>
// Submitting navigates to /search?q=... and runs the loader. No state needed.
```

### 6.3 Typed, validated params

Treat the URL as untrusted input: parse and validate (for example with Zod).

```jsx
const schema = z.object({
  page: z.coerce.number().int().min(1).catch(1),
  sort: z.enum(["name", "price"]).catch("name"),
});
const { page, sort } = schema.parse(Object.fromEntries(searchParams));
```

---

## 7. Programmatic Navigation

### 7.1 useNavigate

```jsx
import { useNavigate } from "react-router";

function LoginForm() {
  const navigate = useNavigate();

  async function handleSubmit(e) {
    e.preventDefault();
    await login();
    navigate("/dashboard");                       // push
    // navigate("/dashboard", { replace: true }); // replace (cannot go back to login)
    // navigate(-1);                              // back
    // navigate(1);                               // forward
    // navigate("/x", { state: { from: "login" } });
  }
  return <form onSubmit={handleSubmit}>...</form>;
}
```

Use it in **event handlers and effects**, not during render. For redirects in render use `<Navigate>` or `redirect()` in loaders/actions.

### 7.2 redirect in loaders and actions

```jsx
import { redirect } from "react-router";

export async function loader() {
  const user = await getUser();
  if (!user) throw redirect("/login");      // or return redirect("/login")
  return user;
}

export async function action({ request }) {
  const form = await request.formData();
  const post = await createPost(form);
  return redirect(`/posts/${post.id}`);
}
```

Redirects from loaders happen **before** rendering: no flash of protected content.

### 7.3 Navigating with the Form component

`<Form method="post">` submits to a route action and then navigates/revalidates (see section 10).

### 7.4 Blocking navigation

```jsx
import { useBlocker } from "react-router";

function Editor() {
  const [dirty, setDirty] = useState(false);
  const blocker = useBlocker(({ currentLocation, nextLocation }) =>
    dirty && currentLocation.pathname !== nextLocation.pathname
  );

  return (
    <>
      {/* editor UI */}
      {blocker.state === "blocked" && (
        <div role="alertdialog">
          <p>Discard unsaved changes?</p>
          <button onClick={() => blocker.proceed()}>Leave</button>
          <button onClick={() => blocker.reset()}>Stay</button>
        </div>
      )}
    </>
  );
}
```

`useBlocker` works with data routers; it does not stop a browser tab close (use `beforeunload` for that).

### 7.5 Scroll restoration

```jsx
import { ScrollRestoration } from "react-router";

function Root() {
  return (
    <>
      <Outlet />
      <ScrollRestoration />   {/* restores scroll on back/forward, resets on new navigation */}
    </>
  );
}
```

---

## 8. Location and State

```jsx
import { useLocation } from "react-router";

function Page() {
  const location = useLocation();
  // { pathname: "/users", search: "?page=2", hash: "#top", state: {...}, key: "abc123" }
  return <code>{location.pathname}{location.search}</code>;
}
```

### 8.1 Location state

Hidden, transient data attached to a navigation entry. Survives refresh (stored in history state) but is not part of the URL and is not shareable.

```jsx
// Sender
<Link to="/checkout" state={{ coupon: "SAVE10" }}>Checkout</Link>

// Receiver
const { state } = useLocation();
const coupon = state?.coupon;   // may be undefined if user opened the URL directly
```

Always handle `undefined`: deep linking and new tabs do not carry state.

### 8.2 Common usage: return to the original page after login

```jsx
// Guard sends user to /login remembering the target
<Navigate to="/login" state={{ from: location }} replace />

// Login success
const from = location.state?.from?.pathname ?? "/";
navigate(from, { replace: true });
```

### 8.3 Effects on location change

```jsx
useEffect(() => {
  analytics.page(location.pathname);
}, [location.pathname]);
```

---

## 9. Loaders

A **loader** is a function attached to a route that fetches the data the route needs **before** it renders, in parallel for all matched nested routes. This solves fetch-on-render waterfalls and removes loading state boilerplate.

```jsx
// Route definition
{
  path: "users/:userId",
  loader: async ({ params, request }) => {
    const res = await fetch(`/api/users/${params.userId}`, { signal: request.signal });
    if (res.status === 404) throw new Response("Not Found", { status: 404 });
    if (!res.ok) throw new Response("Server error", { status: res.status });
    return res.json();                  // returned data is available to the component
  },
  element: <User />,
  errorElement: <UserError />,
}
```

```jsx
import { useLoaderData } from "react-router";

function User() {
  const user = useLoaderData();        // already loaded: no loading state needed
  return <h1>{user.name}</h1>;
}
```

### 9.1 Loader arguments

| Argument | Meaning |
|----------|---------|
| `params` | Dynamic segments (`params.userId`) |
| `request` | Standard `Request`; read URL, headers; has an `AbortSignal` (`request.signal`) that aborts if the user navigates away |
| `context` | Optional app context (framework or `createBrowserRouter(routes, { ... })` options) |

### 9.2 Return values

- Any JSON serializable value, plain objects, `Response`, or promises (see deferred data).
- `Response.json(data, { status })` or `new Response(...)` for custom status.
- `redirect(url)` to redirect.
- Throwing a `Response` or `Error` goes to the nearest `errorElement`.

### 9.3 Parallel loading

All matching routes' loaders run **in parallel** when navigating:

```
/dashboard/reports/7  -> Root loader || Dashboard loader || Report loader  (concurrently)
```

The page renders when all are done (or with deferred data, as they stream in).

### 9.4 useRouteLoaderData: data from ancestor routes

```jsx
{ id: "root", path: "/", loader: rootLoader, element: <Root />, children: [...] }

function Navbar() {
  const { user } = useRouteLoaderData("root");   // read data of a route by id
  return <span>{user.name}</span>;
}
```

### 9.5 Revalidation

After actions, and when the URL's search params or params change, React Router **revalidates** (re-runs) loaders so the UI stays in sync. Control it with `shouldRevalidate`:

```jsx
{
  path: "projects/:id",
  loader: projectLoader,
  shouldRevalidate: ({ currentParams, nextParams, formMethod, defaultShouldRevalidate }) => {
    if (formMethod === "GET" && currentParams.id === nextParams.id) return false; // same project
    return defaultShouldRevalidate;
  },
}
```

Manually: `const revalidator = useRevalidator(); revalidator.revalidate();`.

### 9.6 Using with a data library

Combine loaders with TanStack Query: the loader calls `queryClient.ensureQueryData(query)`; components use `useSuspenseQuery`/`useQuery` with the same query. You get route-level preloading plus caching.

```jsx
export const loader = (queryClient) => async ({ params }) => {
  await queryClient.ensureQueryData(userQuery(params.userId));
  return null;
};
```

### 9.7 Client loaders in framework mode

```jsx
export async function clientLoader({ params }) { /* runs in the browser */ }
export async function loader({ params }) { /* runs on the server */ }
```

---

## 10. Actions and Forms

An **action** handles **mutations**: non-GET form submissions (`POST`, `PUT`, `PATCH`, `DELETE`). After the action completes, loaders are automatically revalidated, so the UI shows fresh data.

### 10.1 Complete example

```jsx
import { Form, redirect, useActionData, useNavigation } from "react-router";

// Route
{ path: "contacts/new", element: <NewContact />, action: newContactAction }

export async function newContactAction({ request }) {
  const formData = await request.formData();
  const name = formData.get("name")?.toString().trim();
  const email = formData.get("email")?.toString().trim();

  const errors = {};
  if (!name) errors.name = "Name is required";
  if (!email?.includes("@")) errors.email = "Valid email required";
  if (Object.keys(errors).length) return { errors };        // returned to component

  const contact = await createContact({ name, email });
  return redirect(`/contacts/${contact.id}`);               // success: navigate
}

function NewContact() {
  const actionData = useActionData();       // data returned by the last action
  const navigation = useNavigation();
  const submitting = navigation.state === "submitting";

  return (
    <Form method="post">
      <input name="name" />
      {actionData?.errors?.name && <p>{actionData.errors.name}</p>}
      <input name="email" type="email" />
      {actionData?.errors?.email && <p>{actionData.errors.email}</p>}
      <button disabled={submitting}>{submitting ? "Saving..." : "Create"}</button>
    </Form>
  );
}
```

### 10.2 How it flows

1. `<Form method="post">` submits (no page reload) to the **closest route's action** (or `action` prop path).
2. The action runs; React Router sets `navigation.state` to `"submitting"`.
3. On return: if it returns `redirect`, navigation occurs; if it returns data, `useActionData()` gets it.
4. All active route loaders **revalidate** (`navigation.state === "loading"`).
5. UI updates.

### 10.3 Multiple intents in one action

```jsx
export async function action({ request, params }) {
  const form = await request.formData();
  const intent = form.get("intent");

  switch (intent) {
    case "update": return updateContact(params.id, Object.fromEntries(form));
    case "delete":
      await deleteContact(params.id);
      return redirect("/contacts");
    default: throw new Response("Unknown intent", { status: 400 });
  }
}

<Form method="post">
  <button name="intent" value="update">Save</button>
  <button name="intent" value="delete">Delete</button>
</Form>
```

### 10.4 Form props

```jsx
<Form method="post" action="/contacts/5/destroy" replace
      onSubmit={(e) => { if (!confirm("Sure?")) e.preventDefault(); }}>
```

- Relative `action` resolves relative to the route.
- `method="delete"|"put"|"patch"` are supported for actions (the library simulates them via fetch).
- `encType="multipart/form-data"` for file uploads.
- `navigate={false}` and `fetcherKey` exist for fetcher style forms.

### 10.5 Submitting programmatically

```jsx
import { useSubmit } from "react-router";

const submit = useSubmit();
submit({ theme: "dark" }, { method: "post", action: "/settings" });
submit(formRef.current);                         // submit a form element
submit(JSON.stringify(data), { method: "post", encType: "application/json" });
```

### 10.6 Actions with React 19 actions

React Router's `<Form>` actions are routing-level; React 19 `<form action={fn}>` is component-level. Use router actions when the mutation affects routes/loaders (revalidation, redirect); use React 19 form actions with `useActionState` for self-contained forms.

---

## 11. Fetchers and Non Navigating Mutations

`useFetcher` calls loaders/actions **without navigation**: like buttons, inline edits, newsletter signups, comboboxes, polling.

```jsx
import { useFetcher } from "react-router";

function FavoriteButton({ contact }) {
  const fetcher = useFetcher();

  // optimistic UI: use the submitted value while pending
  const favorite = fetcher.formData
    ? fetcher.formData.get("favorite") === "true"
    : contact.favorite;

  return (
    <fetcher.Form method="post" action={`/contacts/${contact.id}/favorite`}>
      <button name="favorite" value={favorite ? "false" : "true"}>
        {favorite ? "Remove favorite" : "Add favorite"}
      </button>
    </fetcher.Form>
  );
}
```

Fetcher API:

| Member | Meaning |
|--------|---------|
| `fetcher.Form` | Form that submits via the fetcher, no navigation |
| `fetcher.state` | `"idle"`, `"submitting"`, `"loading"` |
| `fetcher.data` | Data returned by the action/loader |
| `fetcher.formData` | Submitted data while pending (optimistic UI) |
| `fetcher.submit(data, opts)` | Programmatic submit |
| `fetcher.load(href)` | Call a route loader without navigating |

```jsx
// Load data for a combobox from a route loader
const fetcher = useFetcher();
<input onChange={(e) => fetcher.load(`/search?q=${encodeURIComponent(e.target.value)}`)} />
{fetcher.data?.results.map((r) => <li key={r.id}>{r.name}</li>)}
```

Multiple concurrent fetchers are independent. After a fetcher action completes, loaders revalidate as with navigation actions.

---

## 12. Pending UI and Navigation State

```jsx
import { useNavigation } from "react-router";

function Root() {
  const navigation = useNavigation();
  // navigation.state: "idle" | "loading" | "submitting"
  // navigation.location: where we are going; navigation.formData: submitted data
  const busy = navigation.state !== "idle";

  return (
    <>
      <div className={`progress ${busy ? "active" : ""}`} />
      <div style={{ opacity: navigation.state === "loading" ? 0.6 : 1 }}>
        <Outlet />
      </div>
    </>
  );
}
```

- While navigating, the **old UI stays** until loaders finish (similar to a React transition). Show a top progress bar or dim the content.
- Per link pending state: `NavLink` `isPending`, or `<Link>` with `useNavigation`/`useLinkClickHandler`.
- `useIsFetching`-like global state: combine `navigation.state` and `useFetchers()`.

```jsx
function SearchBox() {
  const navigation = useNavigation();
  const searching =
    navigation.location && new URLSearchParams(navigation.location.search).has("q");
  return <input className={searching ? "loading" : ""} name="q" />;
}
```

---

## 13. Deferred Data and Streaming

If one piece of data is slow, do not block the whole page. Return **promises** from the loader and render them with `<Await>` (or React 19 `use`).

### 13.1 v7 style: return promises directly

```jsx
export async function loader({ params }) {
  const critical = await getPost(params.id);       // awaited: needed immediately
  const comments = getComments(params.id);         // NOT awaited: promise streamed
  return { critical, comments };
}

import { Await, useLoaderData } from "react-router";
import { Suspense } from "react";

function Post() {
  const { critical, comments } = useLoaderData();
  return (
    <article>
      <h1>{critical.title}</h1>
      <Suspense fallback={<p>Loading comments...</p>}>
        <Await resolve={comments} errorElement={<p>Could not load comments</p>}>
          {(list) => list.map((c) => <p key={c.id}>{c.text}</p>)}
        </Await>
      </Suspense>
    </article>
  );
}
```

React 19 alternative inside the child component:

```jsx
function Comments({ commentsPromise }) {
  const comments = use(commentsPromise);
  return comments.map((c) => <p key={c.id}>{c.text}</p>);
}
```

### 13.2 v6.4 style

```jsx
import { defer } from "react-router-dom";
export async function loader({ params }) {
  return defer({ critical: await getPost(params.id), comments: getComments(params.id) });
}
```

`defer` was removed in v7 in favor of returning promises (still supported through `react-router-dom` v6).

### 13.3 Why this helps

The shell and critical data render immediately; slow data streams in with a local fallback. This combines routing with Suspense streaming (see the Suspense note).

---

## 14. Protected Routes

Goal: only authenticated (or authorized) users reach certain routes; others are redirected to login and returned afterwards.

### 14.1 Auth context

```jsx
const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const [ready, setReady] = useState(false);

  useEffect(() => {
    fetch("/api/me", { credentials: "include" })
      .then((r) => (r.ok ? r.json() : null))
      .then(setUser)
      .finally(() => setReady(true));
  }, []);

  const value = useMemo(
    () => ({
      user,
      ready,
      login: async (creds) => setUser(await api.login(creds)),
      logout: async () => { await api.logout(); setUser(null); },
    }),
    [user, ready]
  );
  return <AuthContext value={value}>{children}</AuthContext>;
}

export const useAuth = () => use(AuthContext);
```

### 14.2 Wrapper component with an Outlet (declarative or data mode)

```jsx
import { Navigate, Outlet, useLocation } from "react-router";

function RequireAuth({ roles }) {
  const { user, ready } = useAuth();
  const location = useLocation();

  if (!ready) return <FullPageSpinner />;                         // avoid flash redirect
  if (!user) return <Navigate to="/login" state={{ from: location }} replace />;
  if (roles && !roles.includes(user.role)) return <Navigate to="/403" replace />;

  return <Outlet />;
}

const router = createBrowserRouter([
  { path: "/login", element: <Login /> },
  {
    element: <RequireAuth />,                  // layout route (no path)
    children: [
      { path: "/dashboard", element: <Dashboard /> },
      { path: "/profile", element: <Profile /> },
    ],
  },
  {
    element: <RequireAuth roles={["admin"]} />,
    children: [{ path: "/admin", element: <Admin /> }],
  },
]);
```

Login page returning to the origin:

```jsx
function Login() {
  const { login } = useAuth();
  const navigate = useNavigate();
  const location = useLocation();
  const from = location.state?.from?.pathname ?? "/dashboard";

  async function onSubmit(e) {
    e.preventDefault();
    await login(Object.fromEntries(new FormData(e.currentTarget)));
    navigate(from, { replace: true });
  }
  return <form onSubmit={onSubmit}>...</form>;
}
```

### 14.3 Loader based protection (preferred with data routers)

Redirect **before** rendering and before child loaders run on the server or client.

```jsx
import { redirect } from "react-router";

export async function requireUser(request) {
  const user = await getSessionUser();
  if (!user) {
    const url = new URL(request.url);
    const redirectTo = url.pathname + url.search;
    throw redirect(`/login?redirectTo=${encodeURIComponent(redirectTo)}`);
  }
  return user;
}

const router = createBrowserRouter([
  {
    path: "/",
    loader: async ({ request }) => ({ user: await requireUser(request) }),   // runs for all children
    element: <AppShell />,
    children: [
      { path: "dashboard", element: <Dashboard /> },
      { path: "settings", element: <Settings /> },
    ],
  },
  { path: "/login", element: <Login />, action: loginAction },
]);
```

Caution: in React Router, **child loaders run in parallel with the parent loader**, so a parent's redirect does not stop sibling loaders from starting. **Call the auth check in every protected loader** (or a shared helper), and remember client side checks are only UX. **Real authorization must happen on the server/API.**

### 14.4 Public-only routes (redirect away when logged in)

```jsx
function GuestOnly() {
  const { user } = useAuth();
  return user ? <Navigate to="/dashboard" replace /> : <Outlet />;
}
```

### 14.5 Role based UI

```jsx
function Can({ perform, children, fallback = null }) {
  const { user } = useAuth();
  return user?.permissions.includes(perform) ? children : fallback;
}
```

### 14.6 Security notes

- Never rely on hiding routes for security; data comes from the API and must be authorized there.
- Do not store tokens in `localStorage` if you can use HttpOnly cookies.
- Handle token expiry: API 401 responses should trigger logout and redirect.

---

## 15. Lazy Routes and Code Splitting

Load a route's code only when it is visited.

### 15.1 With React.lazy (works in all modes)

```jsx
import { lazy, Suspense } from "react";

const Reports = lazy(() => import("./pages/Reports"));

const router = createBrowserRouter([
  {
    path: "/reports",
    element: (
      <Suspense fallback={<PageSkeleton />}>
        <Reports />
      </Suspense>
    ),
  },
]);
```

Drawback: the chunk is requested **after** the route renders, and loader and component code load in sequence.

### 15.2 The route `lazy` property (data routers, recommended)

```jsx
{
  path: "reports/:id",
  lazy: async () => {
    // Loads the module in parallel with matching; can provide loader, action, Component, ErrorBoundary...
    const { loader, action, Component, ErrorBoundary } = await import("./pages/Report");
    return { loader, action, Component, ErrorBoundary };
  },
}
```

```jsx
// pages/Report.jsx
export async function loader({ params }) { /* ... */ }
export function Component() {
  const data = useLoaderData();
  return <h1>{data.title}</h1>;
}
export function ErrorBoundary() { /* error UI */ }
```

Why better: React Router **starts downloading the module as part of navigation**, resolves it together with data, and keeps the old page visible until ready, with no Suspense fallback flicker. Lazy-loaded properties may be any route property **except** `path`, `index`, `children`, `caseSensitive`, and `id` (those must be defined statically for matching).

v7.5+ adds granular lazy:

```jsx
{
  path: "reports",
  lazy: {
    loader: async () => (await import("./reports.loader")).loader,     // small, loaded first
    Component: async () => (await import("./Reports")).default,        // big, loaded in parallel
  },
}
```

### 15.3 Lazy discovery of routes ("fog of war", framework mode)

React Router v7 can lazily discover route manifests as the user navigates (`patchRoutesOnNavigation`) for very large apps:

```jsx
createBrowserRouter(routes, {
  async patchRoutesOnNavigation({ path, patch }) {
    if (path.startsWith("/admin")) {
      const adminRoutes = await import("./adminRoutes").then((m) => m.default);
      patch(null, adminRoutes);         // add children at the root
    }
  },
});
```

### 15.4 Preloading

- Framework mode: `<Link prefetch="intent">` loads module and data on hover.
- Manual: call the `import()` on `onMouseEnter` (see the Suspense note).

---

## 16. errorElement and Error Handling

Data routers give every route an **error boundary**. If something throws during **render, loader, or action**, the nearest `errorElement` (or `ErrorBoundary`/`hasErrorBoundary`) renders **in place of the route**, while ancestor layouts stay intact. If no route has one, a default (ugly) boundary is shown, so always define at least a root one.

```jsx
import { useRouteError, isRouteErrorResponse, Link } from "react-router";

function RouteError() {
  const error = useRouteError();

  if (isRouteErrorResponse(error)) {
    // Thrown Response from loader/action or 404 from no match
    if (error.status === 404) return <NotFound />;
    if (error.status === 401) return <p>Please sign in. <Link to="/login">Login</Link></p>;
    if (error.status === 403) return <p>Not allowed.</p>;
    return <p>{error.status} {error.statusText}: {error.data}</p>;
  }

  if (error instanceof Error) {
    return (
      <div role="alert">
        <h1>Unexpected error</h1>
        <pre>{import.meta.env.DEV ? error.stack : error.message}</pre>
      </div>
    );
  }
  return <p>Unknown error</p>;
}

const router = createBrowserRouter([
  {
    path: "/",
    element: <Root />,
    errorElement: <RouteError />,          // catches errors of all children without their own
    children: [
      { index: true, element: <Home /> },
      {
        path: "users/:id",
        loader: userLoader,
        element: <User />,
        errorElement: <UserError />,       // more specific boundary for this route
      },
    ],
  },
]);
```

Equivalent property for components: `ErrorBoundary: RouteError` (the `Component`/`ErrorBoundary` capitalised props accept a component rather than an element, and are what lazy routes use).

### 16.1 Throwing responses

```jsx
export async function loader({ params }) {
  const user = await getUser(params.id);
  if (!user) throw new Response("User not found", { status: 404, statusText: "Not Found" });
  return user;
}
```

Throw for **unexpected or "cannot continue" situations** (not found, forbidden, server errors). **Return** data for expected validation errors in actions.

### 16.2 404 pages

- Unmatched URLs produce a 404 `ErrorResponse` rendered by the root `errorElement`.
- Or add an explicit `{ path: "*", element: <NotFound /> }` to keep your layout.
- In a loader for a missing record, throw a 404 `Response` so the nearest `errorElement` handles it.

### 16.3 Error bubbling

Errors bubble from a route to the nearest ancestor with an error boundary. The layout of the route that handles the error remains, so users still see navigation. Put an `errorElement` on the **layout** route to keep the header/sidebar, and on specific child routes for tighter scoping.

### 16.4 Reset and retry

```jsx
function RouteError() {
  const revalidator = useRevalidator();
  return <button onClick={() => revalidator.revalidate()}>Retry</button>;
}
```

Navigating away to another route also clears the error state.

### 16.5 Reporting

```jsx
function RouteError() {
  const error = useRouteError();
  useEffect(() => { reportError(error); }, [error]);
  ...
}
```

### 16.6 Combine with component error boundaries

Route `errorElement` covers navigation level failures; use `react-error-boundary` for widget-level isolation inside a page (see the Error Boundaries note).

---

## 17. Route Configuration Options

```jsx
{
  id: "project",                     // used by useRouteLoaderData
  path: "projects/:projectId",
  index: false,
  caseSensitive: false,
  element: <Project />,              // or Component: Project
  errorElement: <ProjectError />,    // or ErrorBoundary: ProjectError
  loader, action,
  shouldRevalidate,
  handle: { crumb: "Project" },
  lazy,
  hydrateFallbackElement: <Spinner />, // shown during initial loader run on first load
  children: [],
}
```

`hydrateFallbackElement` (v6.4+) / `HydrateFallback` is displayed while the initial loaders run on the very first page load, replacing the default blank screen.

### 17.1 Router creation options

```jsx
createBrowserRouter(routes, {
  basename: "/app",                  // app served under a sub path
  future: { /* opt in to upcoming v7 behaviours in v6 */ },
});
```

### 17.2 Useful hooks summary

| Hook | Returns |
|------|---------|
| `useNavigate` | Function for imperative navigation |
| `useParams` | Dynamic params |
| `useSearchParams` | `[URLSearchParams, setter]` |
| `useLocation` | Current location object |
| `useMatch(pattern)` | Match info or `null` |
| `useMatches` | All matched routes with data and handle |
| `useLoaderData` / `useRouteLoaderData(id)` | Loader data |
| `useActionData` | Result of last action |
| `useNavigation` | Global pending navigation state |
| `useFetcher` / `useFetchers` | Non navigating interactions |
| `useRevalidator` | Manually reload data |
| `useRouteError` | Error in an error boundary |
| `useOutletContext` | Context from parent `<Outlet context>` |
| `useBlocker` | Block navigation |
| `useSubmit` | Programmatic form submit |
| `useHref`, `useResolvedPath`, `useLinkClickHandler` | Low level helpers |

---

## 18. Framework Mode in React Router v7

v7 merges Remix into React Router. With the Vite plugin you get SSR, file/config based routes, automatic code splitting, type safe route modules, and server `loader`/`action`.

```bash
npm create react-router@latest
```

```ts
// app/routes.ts  (config based routes)
import { type RouteConfig, index, route, layout, prefix } from "@react-router/dev/routes";

export default [
  index("./home.tsx"),
  route("about", "./about.tsx"),
  layout("./auth/layout.tsx", [
    route("login", "./auth/login.tsx"),
    route("register", "./auth/register.tsx"),
  ]),
  ...prefix("projects", [
    index("./projects/list.tsx"),
    route(":projectId", "./projects/project.tsx"),
  ]),
] satisfies RouteConfig;
```

```tsx
// app/projects/project.tsx  (route module)
import type { Route } from "./+types/project";    // generated types from your route config

export async function loader({ params }: Route.LoaderArgs) {
  return { project: await db.project.find(params.projectId) };   // server only
}

export async function action({ request }: Route.ActionArgs) {
  const form = await request.formData();
  await db.project.update(form);
  return { ok: true };
}

export default function Project({ loaderData, actionData }: Route.ComponentProps) {
  return <h1>{loaderData.project.name}</h1>;      // data arrives as props, fully typed
}

export function ErrorBoundary({ error }: Route.ErrorBoundaryProps) { /* ... */ }
export function meta({ data }: Route.MetaArgs) { return [{ title: data.project.name }]; }
```

Highlights:

- Data as **props** (`loaderData`, `actionData`, `params`) in addition to hooks.
- `meta`, `links`, `headers` exports for document metadata.
- Rendering strategies: SSR, SPA mode (`ssr: false`), pre-rendering (`prerender` config).
- `clientLoader`/`clientAction` for browser only logic; `HydrateFallback` for initial render.
- Sessions, cookies, and middleware helpers.

---

## 19. Testing and Best Practices

### 19.1 Testing with a memory router

```jsx
import { createMemoryRouter, RouterProvider } from "react-router";
import { render, screen } from "@testing-library/react";

test("renders user from loader", async () => {
  const router = createMemoryRouter(
    [{ path: "/users/:id", loader: () => ({ name: "Ada" }), element: <User /> }],
    { initialEntries: ["/users/1"] }
  );
  render(<RouterProvider router={router} />);
  expect(await screen.findByText("Ada")).toBeInTheDocument();
});
```

For components that only use hooks/links, wrap in `<MemoryRouter initialEntries={["/x"]}>`. Libraries such as `createRoutesStub` (v7) help stub routes.

### 19.2 Best practices

1. Use a **data router** for new apps; keep route config in one place.
2. Put **data requirements in loaders**, **mutations in actions**; avoid `useEffect` fetching for route data.
3. Keep the URL as the source of truth for filters, pagination, sorting and selected tabs.
4. Use **layout routes** to share UI and `errorElement` at the layout level.
5. Always define a root `errorElement` and a 404 path.
6. Lazy load routes with the route `lazy` property.
7. Validate all params and search params.
8. Enforce authorization on the server; client guards are for UX.
9. Use `NavLink` for navigation menus and `Link` elsewhere; avoid raw `<a>` for internal links.
10. Prefer `redirect` in loaders/actions over `navigate` in effects.
11. Use `replace` for redirects and non-history filter updates.
12. Add `<ScrollRestoration />` and focus management for accessibility on navigation.
13. Give `id`s to routes whose data is used elsewhere with `useRouteLoaderData`.

---

## 20. Common Mistakes

1. **Using `<a href>` instead of `<Link>`**: full reload, state lost.
2. **Forgetting `<Outlet />`** in a layout: children never render.
3. **Calling `navigate` during render**: use `<Navigate>` or loader `redirect`.
4. **Treating params as numbers**: they are always strings; convert and validate.
5. **`setSearchParams({ a })` dropping other params**: use the functional form to merge.
6. **Relying on location state** for essential data: it disappears on deep links.
7. **Putting auth checks only in a parent loader**: children's loaders run in parallel; guard each or use a shared helper, and always enforce on the server.
8. **Flashing a login redirect** before session loads: show a spinner until `ready`.
9. **Defining routes or `createBrowserRouter` inside a component**: creates a new router each render. Create it once at module scope (or memoize).
10. **Mixing v5 patterns** (`Switch`, `component=`, `useHistory`, `exact`) with v6/v7.
11. **Not configuring server rewrites** for BrowserRouter: refresh gives 404.
12. **Using `useLoaderData` for data from a different route**: use `useRouteLoaderData(id)`.
13. **Importing `lazy` component without a Suspense boundary** when using `React.lazy` in routes.
14. **Throwing for validation errors** in actions: return them for `useActionData`; throw only for unexpected failures.
15. **Index route confusion**: `index` routes cannot have children and have no `path`.
16. **Wrong relative links** inside nested routes: remember `to="x"` is relative to the route, not the URL string; use `relative="path"` or absolute paths when unsure.

---

## Quick Cheat Sheet

```jsx
// Setup
const router = createBrowserRouter([
  {
    path: "/",
    element: <Root />,                 // has <Outlet />
    errorElement: <RouteError />,      // useRouteError()
    children: [
      { index: true, element: <Home /> },
      {
        path: "users/:id",             // useParams()
        loader: ({ params, request }) => getUser(params.id),   // useLoaderData()
        action: async ({ request }) => { /* formData */ return redirect("/"); },
        lazy: () => import("./user"),  // code split (Component, loader, ...)
      },
      { path: "*", element: <NotFound /> },
    ],
  },
]);
<RouterProvider router={router} />

// Navigation
<Link to="/a" /> <NavLink to="/a" end /> <Navigate to="/a" replace />
const navigate = useNavigate(); navigate("/a", { replace: true, state }); navigate(-1);

// URL state
const [sp, setSp] = useSearchParams(); sp.get("q"); setSp((p) => { p.set("page", "2"); return p; });
const location = useLocation();       // pathname, search, hash, state

// Data
<Form method="post" />                // -> action -> revalidate loaders
const fetcher = useFetcher();         // no navigation
const navigation = useNavigation();   // "idle" | "loading" | "submitting"
```

| Task | API |
|------|-----|
| Layout with children | `<Outlet />`, nested `children` |
| Route params | `useParams`, `params` in loader |
| Query string | `useSearchParams`, `new URL(request.url)` |
| Fetch before render | `loader` + `useLoaderData` |
| Mutations | `action` + `<Form>` / `useFetcher` |
| Redirect | `redirect()` in loader/action, `<Navigate>` in render |
| Protect routes | Layout route with `<Outlet>` guard + loader auth check + server authorization |
| Lazy routes | `lazy` property (or `React.lazy` + Suspense) |
| Error UI | `errorElement` / `ErrorBoundary`, `useRouteError`, `isRouteErrorResponse` |
| Pending UI | `useNavigation`, `fetcher.state`, `NavLink isPending` |
| Slow data | return promises, `<Await>` or `use()` |
| v7 imports | `react-router` (also via `react-router-dom`) |

---

## Practice Questions

1. What is the difference between `Link`, `NavLink`, and `Navigate`?
2. How do nested routes and `<Outlet />` work together? What is an index route?
3. How do you read a dynamic segment and a query string value, and what types do they have?
4. Why does `setSearchParams({ sort: "price" })` sometimes lose other parameters, and how do you avoid that?
5. What is a loader, when does it run, and how is it different from fetching in `useEffect`?
6. Describe the lifecycle of a `<Form method="post">` submission with an action.
7. When would you use `useFetcher` instead of `<Form>`?
8. How would you implement protected routes, and what is the caveat about parent loaders?
9. What is the advantage of the route `lazy` property over wrapping a component in `React.lazy`?
10. How do `errorElement` and `useRouteError` work, and when should you throw a `Response` versus return data from an action?

<details>
<summary>Answers</summary>

1. `Link` renders an anchor that navigates client side without reloading. `NavLink` is a `Link` that knows whether it matches the current URL (active/pending), adding `aria-current` and class/style callbacks, so it suits menus. `Navigate` is a component that triggers navigation when rendered (a declarative redirect), usually with `replace`.

2. A parent route lists `children`; the parent's element renders shared layout and places `<Outlet />` where the matching child renders. An index route (`index: true`, no path) is the default child rendered in the parent's outlet when the URL matches the parent exactly.

3. `useParams()` (or `params` in a loader/action) returns dynamic segment values; `useSearchParams()` returns a `URLSearchParams` (or `new URL(request.url).searchParams` in loaders). All values are strings (or `undefined`/`null`), so convert and validate numbers.

4. The object form replaces the whole query string. Use the functional form, copying previous params: `setSearchParams((prev) => { const p = new URLSearchParams(prev); p.set("sort", "price"); return p; })`.

5. A loader is a function on a route that fetches data before the route renders; it runs on navigation, in parallel with other matched routes' loaders, and again on revalidation. Unlike `useEffect` fetching, there are no render-then-fetch waterfalls, no manual loading state, and navigation can keep the old UI visible until data is ready; the aborted `request.signal` also handles race conditions.

6. The form submits via fetch to the route action (no reload), `navigation.state` becomes `"submitting"`, the action runs and returns data or a redirect, then all active loaders revalidate (`"loading"`), and finally the UI updates; returned data is available through `useActionData`.

7. When the interaction should not navigate or change the URL: like/favorite buttons, inline edits, multiple independent mutations on a page, loading data for popovers/comboboxes via `fetcher.load`, and for optimistic UI via `fetcher.formData`.

8. Create a layout route whose element checks auth (using context) and renders `<Outlet />` or `<Navigate to="/login" state={{ from: location }} replace />`; or check in loaders and `throw redirect("/login")`. The caveat is that loaders of parent and child run in parallel, so a parent loader's redirect does not prevent child loaders from running; check auth in each protected loader or shared helper, and always enforce authorization on the server.

9. The route `lazy` function runs as part of navigation, so the module (loader, action, component, error boundary) downloads in parallel with matching, and the router waits for it while keeping the old UI, avoiding a Suspense fallback flash and component/loader waterfalls. `React.lazy` only starts downloading after the route renders.

10. When a render, loader, or action throws, the nearest route `errorElement` (or `ErrorBoundary`) renders in place of the route while parent layouts stay; `useRouteError` gives the thrown value, and `isRouteErrorResponse` identifies thrown `Response`s (status, data). Throw a `Response` for cases where the route cannot continue (404, 401, 403, server errors); return data (such as field errors) from an action for expected validation problems so the form can show them via `useActionData`.

</details>
