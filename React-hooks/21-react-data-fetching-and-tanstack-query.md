# React Data Fetching and TanStack Query

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Data Fetching Needs Care](#1-why-data-fetching-needs-care)
2. [Fetching with fetch Inside useEffect](#2-fetching-with-fetch-inside-useeffect)
3. [Loading, Error and Empty States](#3-loading-error-and-empty-states)
4. [Cancelling Requests with AbortController](#4-cancelling-requests-with-abortcontroller)
5. [Race Conditions](#5-race-conditions)
6. [Axios Basics and Instances](#6-axios-basics-and-instances)
7. [A Reusable useFetch Hook](#7-a-reusable-usefetch-hook)
8. [Why Server State Is Different](#8-why-server-state-is-different)
9. [Setting Up TanStack Query](#9-setting-up-tanstack-query)
10. [useQuery in Depth](#10-usequery-in-depth)
11. [Caching with staleTime and gcTime](#11-caching-with-staletime-and-gctime)
12. [Query Keys](#12-query-keys)
13. [Mutations with useMutation](#13-mutations-with-usemutation)
14. [Invalidation and Refetching](#14-invalidation-and-refetching)
15. [Optimistic Updates](#15-optimistic-updates)
16. [Pagination](#16-pagination)
17. [Infinite Queries](#17-infinite-queries)
18. [Dependent and Parallel Queries](#18-dependent-and-parallel-queries)
19. [Prefetching, Suspense and Error Boundaries](#19-prefetching-suspense-and-error-boundaries)
20. [Organising Query Code in a Real Project](#20-organising-query-code-in-a-real-project)
21. [Common Mistakes](#21-common-mistakes)
22. [Quick Cheat Sheet](#quick-cheat-sheet)
23. [Practice Questions](#practice-questions)

---

## 1. Why Data Fetching Needs Care

Almost every real app loads data from a server. In React that sounds simple ("call an API, show the result") but there are many details hiding behind that sentence:

- The data is not available on the first render, so the UI needs a **loading** state.
- The request can fail, so the UI needs an **error** state.
- The request can return nothing, so the UI needs an **empty** state.
- The user can navigate away before the request finishes, so you may need to **cancel**.
- The user can trigger two requests quickly, and the responses can arrive **out of order**.
- Many components may need the same data, so you want to **share and cache** it instead of fetching again.
- Data on the server changes, so cached copies go **stale**.

The first half of this note shows how to handle these by hand using `fetch`, `useEffect` and `useState`. The second half shows how TanStack Query (formerly React Query) solves them for you. Learning the manual way first explains why the library exists.

Where can data fetching happen in React?

| Place | Notes |
| --- | --- |
| Inside `useEffect` | Client-side only, runs after render. Most manual code lives here. |
| Event handlers | For actions such as clicking "Save". Not for loading data on mount. |
| A data library (TanStack Query, SWR, RTK Query) | Recommended for most client-rendered apps. |
| Framework loaders or Server Components (Next.js, Remix, React Router) | Fetch before or during render on the server. Covered by the framework docs. |

---

## 2. Fetching with fetch Inside useEffect

The simplest possible version:

```jsx
import { useEffect, useState } from "react";

function UserList() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    fetch("https://jsonplaceholder.typicode.com/users")
      .then((res) => res.json())
      .then((data) => setUsers(data));
  }, []); // [] means: run once after the first render

  return (
    <ul>
      {users.map((u) => (
        <li key={u.id}>{u.name}</li>
      ))}
    </ul>
  );
}
```

Things to understand:

1. The component renders first with `users = []`, then the effect runs, then the data arrives, then `setUsers` triggers a second render.
2. The effect callback itself must not be `async`. An async function returns a Promise, but React expects either nothing or a cleanup function. Define an inner async function instead.
3. In development with `<StrictMode>`, React mounts, unmounts and mounts again on purpose, so this effect runs **twice**. That is a feature: it reveals missing cleanup.

The same code with `async/await`:

```jsx
useEffect(() => {
  async function load() {
    const res = await fetch("/api/users");
    const data = await res.json();
    setUsers(data);
  }
  load();
}, []);
```

### A critical fetch detail: it does not reject on HTTP errors

`fetch` only rejects when the network itself fails (no connection, DNS error, CORS block). A `404` or `500` response is a **successful** promise with `res.ok === false`. You must check it yourself.

```js
const res = await fetch("/api/users/999");
console.log(res.ok);     // false
console.log(res.status); // 404
// No exception was thrown. You must do this:
if (!res.ok) {
  throw new Error(`Request failed with status ${res.status}`);
}
```

A small helper that you can reuse everywhere:

```js
export async function fetchJson(url, options) {
  const res = await fetch(url, options);

  if (!res.ok) {
    // Try to read an error message from the server body, fall back to status text
    let message = res.statusText;
    try {
      const body = await res.json();
      message = body.message ?? message;
    } catch {
      /* body was not JSON, ignore */
    }
    const error = new Error(message);
    error.status = res.status; // attach extra info for callers
    throw error;
  }

  // 204 No Content has no body to parse
  if (res.status === 204) return null;
  return res.json();
}
```

### Sending data with fetch

```js
const res = await fetch("/api/todos", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ title: "Learn React", done: false }),
});
const created = await res.json();
```

`fetch` does not stringify objects for you. If you forget `JSON.stringify`, the body becomes the text `[object Object]`.

---

## 3. Loading, Error and Empty States

A fetch has at least three outcomes. A flag-based approach with three separate booleans is easy to get wrong (for example `loading = false` and `error = null` and `data = null` at the same time). A **status string** makes impossible states impossible.

```jsx
import { useEffect, useState } from "react";
import { fetchJson } from "./fetchJson";

function UserList() {
  const [users, setUsers] = useState([]);
  const [status, setStatus] = useState("loading"); // "loading" | "success" | "error"
  const [error, setError] = useState(null);

  useEffect(() => {
    let cancelled = false; // see section 5 for why this exists

    async function load() {
      setStatus("loading");
      try {
        const data = await fetchJson("/api/users");
        if (!cancelled) {
          setUsers(data);
          setStatus("success");
        }
      } catch (err) {
        if (!cancelled) {
          setError(err);
          setStatus("error");
        }
      }
    }

    load();
    return () => {
      cancelled = true;
    };
  }, []);

  if (status === "loading") return <p>Loading users...</p>;
  if (status === "error") return <p role="alert">Something went wrong: {error.message}</p>;
  if (users.length === 0) return <p>No users found.</p>;

  return (
    <ul>
      {users.map((u) => (
        <li key={u.id}>{u.name}</li>
      ))}
    </ul>
  );
}
```

Guidelines for a good loading experience:

- **Show something useful.** Skeleton placeholders feel faster than spinners.
- **Do not flash spinners** for very fast requests. Delay the spinner by 150-300 ms or keep old data visible.
- **Distinguish the first load from a refresh.** On a refresh, keep showing the old data and show a subtle indicator.
- **Make errors actionable.** Add a "Try again" button that re-runs the request.
- **Treat empty as a real state**, not as an error.

Retrying manually by adding a counter to the dependencies:

```jsx
const [attempt, setAttempt] = useState(0);

useEffect(() => {
  // ...fetch...
}, [attempt]);

return <button onClick={() => setAttempt((n) => n + 1)}>Retry</button>;
```

---

## 4. Cancelling Requests with AbortController

If a component unmounts (or its inputs change) while a request is in flight, the request keeps running and its result is useless. `AbortController` lets you cancel the underlying network request.

```jsx
useEffect(() => {
  const controller = new AbortController();

  async function load() {
    try {
      const res = await fetch(`/api/users/${userId}`, {
        signal: controller.signal, // connect the request to the controller
      });
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      setUser(await res.json());
    } catch (err) {
      if (err.name === "AbortError") return; // cancelled on purpose, not a real error
      setError(err);
    }
  }

  load();

  return () => controller.abort(); // cleanup: runs on unmount and before re-running the effect
}, [userId]);
```

Key facts:

- Aborting makes the pending `fetch` promise **reject** with a `DOMException` whose `name` is `"AbortError"`. You must ignore it.
- One controller can only be used once. Create a new one per effect run.
- The same `signal` can be shared by several requests to cancel them together.
- You can also abort after a timeout: `AbortSignal.timeout(5000)` creates a signal that aborts after 5 seconds, and `AbortSignal.any([a, b])` merges signals.

```js
// Abort automatically after 5 seconds
const res = await fetch("/api/slow", { signal: AbortSignal.timeout(5000) });
// On timeout the rejection has name "TimeoutError"
```

Aborting does not undo work the server has already done. Cancelling a `POST` that already reached the server does not cancel the creation. It only stops the browser from waiting for the response.

---

## 5. Race Conditions

A race condition occurs when two requests are started and the **older one finishes last**.

Example: a search box. The user types "re" then "react". The request for "re" is slow and finishes after "react". Without protection the UI ends up showing results for "re" while the input says "react".

```jsx
// BUGGY
useEffect(() => {
  fetch(`/api/search?q=${query}`)
    .then((r) => r.json())
    .then(setResults); // whichever response arrives last wins, even if it is old
}, [query]);
```

Two fixes. The ignore flag works even if you cannot cancel the request:

```jsx
useEffect(() => {
  let ignore = false;

  fetch(`/api/search?q=${encodeURIComponent(query)}`)
    .then((r) => r.json())
    .then((data) => {
      if (!ignore) setResults(data); // ignore stale responses
    });

  return () => {
    ignore = true; // when query changes, the previous effect's flag flips to true
  };
}, [query]);
```

Or combine with `AbortController` so the old request is cancelled as well (preferred since it also saves bandwidth). The cleanup function of the previous effect always runs before the next effect, so only the latest request can ever update state.

Additional search-box techniques:

- **Debounce** the query so you do not fire a request on every keystroke.
- **Skip** empty queries: `if (!query) return;`.
- **useDeferredValue** or **useTransition** (React 18+) to keep typing responsive while results update.

```jsx
function useDebouncedValue(value, delay = 300) {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id); // restart the timer if value changes again
  }, [value, delay]);

  return debounced;
}
```

---

## 6. Axios Basics and Instances

Axios is a popular HTTP client. Compared with plain `fetch` it offers:

| Feature | fetch | axios |
| --- | --- | --- |
| Rejects on 4xx / 5xx | No (check `res.ok`) | Yes, by default |
| Parses JSON | Manual `res.json()` | Automatic, result in `res.data` |
| Stringifies request body | Manual | Automatic for objects |
| Interceptors | No (write a wrapper) | Built in |
| Base URL, default headers | Manual | `axios.create` |
| Request timeout | `AbortSignal.timeout` | `timeout` option |
| Upload progress | Not directly | `onUploadProgress` |
| Bundle size | 0 (built in) | Extra dependency |

Install and use:

```bash
npm install axios
```

```js
import axios from "axios";

const { data } = await axios.get("/api/users", { params: { page: 2 } });
// Request URL: /api/users?page=2
// data is already parsed JSON

await axios.post("/api/todos", { title: "Write notes" });
// Content-Type: application/json is set automatically
```

### Creating an instance

```js
// api/client.js
import axios from "axios";

export const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL, // e.g. https://api.example.com
  timeout: 10_000,
  headers: { Accept: "application/json" },
});
```

### Interceptors

Interceptors run for every request or response. They are the right place for auth headers and global error handling.

```js
// Attach a token to every request
api.interceptors.request.use((config) => {
  const token = localStorage.getItem("token");
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

// Handle errors in one place
api.interceptors.response.use(
  (response) => response, // pass successful responses through
  (error) => {
    if (error.response?.status === 401) {
      // token expired: redirect to login, clear session, etc.
      window.location.assign("/login");
    }
    return Promise.reject(error); // let callers still handle it
  }
);
```

### Axios errors

```js
try {
  await api.get("/users/999");
} catch (err) {
  if (axios.isAxiosError(err)) {
    if (err.response) {
      // The server answered with a non-2xx status
      console.log(err.response.status, err.response.data);
    } else if (err.request) {
      // Request was sent but no response (network down, timeout)
      console.log("No response received");
    } else {
      console.log("Setup error", err.message);
    }
  }
}
```

### Cancelling with axios

Modern axios supports the same `signal` option as `fetch`:

```js
const controller = new AbortController();
api.get("/users", { signal: controller.signal });
controller.abort();
// Detect with axios.isCancel(err)
```

---

## 7. A Reusable useFetch Hook

If you repeat the loading, error and cancel logic in every component you will make mistakes. A custom hook removes the repetition.

```jsx
import { useEffect, useState } from "react";

export function useFetch(url) {
  const [state, setState] = useState({ status: "idle", data: null, error: null });

  useEffect(() => {
    if (!url) return; // allows conditional fetching by passing null

    const controller = new AbortController();
    setState((s) => ({ ...s, status: "loading", error: null }));

    fetch(url, { signal: controller.signal })
      .then((res) => {
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        return res.json();
      })
      .then((data) => setState({ status: "success", data, error: null }))
      .catch((error) => {
        if (error.name === "AbortError") return;
        setState({ status: "error", data: null, error });
      });

    return () => controller.abort();
  }, [url]);

  return state;
}

// Usage
function Profile({ id }) {
  const { status, data, error } = useFetch(id ? `/api/users/${id}` : null);

  if (status === "loading") return <p>Loading...</p>;
  if (status === "error") return <p>{error.message}</p>;
  if (status === "success") return <h1>{data.name}</h1>;
  return null; // idle
}
```

Limitations of this hand-written hook (and of all hand-written versions):

- No cache. Two components using the same URL fetch twice.
- No de-duplication of simultaneous requests.
- No background refresh when the window regains focus.
- No retries, no pagination helpers, no mutation support.
- Cannot invalidate data after a write.
- Flashes loading state every time the URL changes.

Building all of that correctly is a big job. That is exactly what a server-state library provides.

---

## 8. Why Server State Is Different

There are two very different kinds of state in a React app:

| | Client (UI) state | Server state |
| --- | --- | --- |
| Examples | Is the modal open, current tab, form draft | Users, products, orders |
| Owner | Your app | The server (the source of truth) |
| Synchronous | Yes | No, requires async fetching |
| Can become outdated | No | Yes, anyone can change it at any time |
| Shared | Usually local | Often needed in many places |

Server state is **a cached snapshot of remote data**. It has problems that `useState` was never designed for: caching, invalidation, deduplication, background updates, pagination, retries, garbage collection and so on.

TanStack Query manages exactly this. A common mistake is copying fetched data into `useState` or Redux. Do not do that. Let the query cache be the single source for server data, and keep `useState` for UI-only state.

---

## 9. Setting Up TanStack Query

This note targets TanStack Query v5 (package `@tanstack/react-query`).

```bash
npm install @tanstack/react-query
npm install -D @tanstack/react-query-devtools
```

Create one `QueryClient` and provide it at the top of the app:

```jsx
// main.jsx
import React from "react";
import ReactDOM from "react-dom/client";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { ReactQueryDevtools } from "@tanstack/react-query-devtools";
import App from "./App";

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60 * 1000,        // data is fresh for 1 minute
      retry: 1,                    // retry failed queries once
      refetchOnWindowFocus: false, // optional: disable if too chatty
    },
  },
});

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <QueryClientProvider client={queryClient}>
      <App />
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  </React.StrictMode>
);
```

Create the `QueryClient` **outside** components (or inside `useState(() => new QueryClient())`). Creating it in the render body would throw away the cache on every render.

The devtools panel (visible only in development) shows each query, its status, its data, when it was last fetched and whether it is stale. It is the best way to understand caching.

---

## 10. useQuery in Depth

`useQuery` reads data. The two required pieces are a **query key** (identity for the cache) and a **query function** (returns a promise).

```jsx
import { useQuery } from "@tanstack/react-query";
import { fetchJson } from "./fetchJson";

function UserList() {
  const { data, isPending, isError, error, isFetching, refetch } = useQuery({
    queryKey: ["users"],
    queryFn: () => fetchJson("/api/users"),
  });

  if (isPending) return <p>Loading...</p>;
  if (isError) return <p role="alert">{error.message}</p>;

  return (
    <>
      <button onClick={() => refetch()} disabled={isFetching}>
        {isFetching ? "Refreshing..." : "Refresh"}
      </button>
      <ul>
        {data.map((u) => (
          <li key={u.id}>{u.name}</li>
        ))}
      </ul>
    </>
  );
}
```

Compare that to section 3. The loading, error, race and cache logic has disappeared.

### Status versus fetchStatus

Two independent dimensions:

| Field | Values | Meaning |
| --- | --- | --- |
| `status` | `pending`, `error`, `success` | Do we have data? |
| `fetchStatus` | `fetching`, `paused`, `idle` | Is the query function running right now? |

So a query can be `success` and `fetching` at the same time (a background refresh). Derived flags:

- `isPending`: no data yet (v5 name; v4 called it `isLoading`).
- `isLoading`: `isPending && isFetching`, the first load actually in flight.
- `isFetching`: any fetch in flight, including background ones.
- `isError`, `isSuccess`: obvious.
- `isPlaceholderData`: showing placeholder rather than real data.

### Passing parameters and the AbortSignal

The query function receives a context object containing the `queryKey` and a `signal`.

```jsx
function useUser(id) {
  return useQuery({
    queryKey: ["user", id],
    queryFn: ({ signal }) => fetchJson(`/api/users/${id}`, { signal }),
    enabled: Boolean(id), // do not run until we have an id
  });
}
```

When a query becomes unused or its key changes, TanStack Query aborts the signal if you passed it to `fetch`, so cancellation comes for free.

### Important options

| Option | Purpose |
| --- | --- |
| `enabled` | Turn the query on or off (dependent queries) |
| `staleTime` | How long data counts as fresh |
| `gcTime` | How long unused data stays in memory |
| `retry`, `retryDelay` | Retry behaviour (default 3 retries with exponential backoff) |
| `refetchInterval` | Poll every N ms |
| `refetchOnWindowFocus`, `refetchOnReconnect`, `refetchOnMount` | Automatic refetch triggers |
| `select` | Transform or pick part of the data without extra state |
| `placeholderData` | Temporary data shown while loading |
| `initialData` | Real data used as the starting cache value |
| `throwOnError` | Throw to an Error Boundary |

### select: derive data cheaply

```jsx
const { data: count } = useQuery({
  queryKey: ["todos"],
  queryFn: fetchTodos,
  select: (todos) => todos.filter((t) => !t.done).length,
});
// The component re-renders only when the selected result changes
```

### Polling

```jsx
useQuery({
  queryKey: ["job", jobId],
  queryFn: () => fetchJob(jobId),
  // Poll every 2s while running, stop when finished
  refetchInterval: (query) => (query.state.data?.status === "running" ? 2000 : false),
});
```

---

## 11. Caching with staleTime and gcTime

These two options confuse almost everyone. They control different things.

- **staleTime** (default `0`): how long fetched data is considered **fresh**. Fresh data is served from the cache with no network request. Stale data is still served instantly, but a background refetch is triggered on certain events.
- **gcTime** (default 5 minutes; was `cacheTime` in v4): how long a query with **no active observers** stays in memory before being garbage collected.

Timeline example with `staleTime: 30_000` and `gcTime: 300_000`:

```
t=0s     Component A mounts, no cache  -> fetch, show spinner
t=1s     Data arrives, cached, fresh
t=10s    Component B mounts with same key -> served from cache, NO request
t=40s    Data is stale (30s passed)
t=45s    Component C mounts -> shown instantly from cache, background refetch starts
t=50s    All components unmounted -> query becomes inactive
t=350s   gcTime elapsed (5 minutes without observers) -> removed from cache
```

When are stale queries refetched automatically?

1. A new component mounts using the query (`refetchOnMount`).
2. The window regains focus (`refetchOnWindowFocus`).
3. The network reconnects (`refetchOnReconnect`).
4. An interval is configured (`refetchInterval`).
5. The query is invalidated manually.

With the default `staleTime: 0`, everything is stale immediately, which means a refetch on each mount and focus. That is safe but chatty. For data that rarely changes (countries, config) use a large `staleTime`, even `Infinity`.

```js
useQuery({
  queryKey: ["countries"],
  queryFn: fetchCountries,
  staleTime: Infinity, // never goes stale unless invalidated
});
```

Rule of thumb: `gcTime` should be greater than or equal to `staleTime`, otherwise the cache is deleted before it could ever be reused.

---

## 12. Query Keys

The query key is the cache identity. TanStack Query hashes it deterministically, so object key order does not matter.

```js
["todos"]                                  // all todos
["todos", { status: "done" }]              // filtered list
["todos", 5]                               // single todo with id 5
["todos", 5, "comments"]                   // nested resource
```

Rules:

1. **Anything the query function depends on must be in the key.** Think of the key as the dependency array of `useEffect`.
2. Keys are arrays, ordered from general to specific, so you can invalidate by prefix.
3. Values must be JSON-serialisable.
4. Different shapes should not collide: `["todo", 5]` and `["todos", 5]` are different caches. Pick one convention.

When a variable in the key changes, the hook switches to another cache entry automatically, loads it if missing and aborts the previous request if possible. This eliminates the race conditions from section 5.

```jsx
function SearchResults({ term, page }) {
  const { data } = useQuery({
    queryKey: ["search", term, page], // change term or page -> new query
    queryFn: ({ signal }) => search(term, page, { signal }),
    enabled: term.length > 2,
  });
  // ...
}
```

A **query key factory** keeps keys consistent and typo-free:

```js
export const todoKeys = {
  all: ["todos"],
  lists: () => [...todoKeys.all, "list"],
  list: (filters) => [...todoKeys.lists(), filters],
  details: () => [...todoKeys.all, "detail"],
  detail: (id) => [...todoKeys.details(), id],
};

// Invalidate every todo query:       invalidateQueries({ queryKey: todoKeys.all })
// Invalidate only lists:             invalidateQueries({ queryKey: todoKeys.lists() })
// Invalidate one todo:               invalidateQueries({ queryKey: todoKeys.detail(5) })
```

---

## 13. Mutations with useMutation

Queries read. **Mutations** write (create, update, delete). Unlike queries they do not run automatically; you call `mutate` yourself.

```jsx
import { useMutation, useQueryClient } from "@tanstack/react-query";

function AddTodo() {
  const queryClient = useQueryClient();
  const [title, setTitle] = useState("");

  const mutation = useMutation({
    mutationFn: (newTodo) =>
      fetchJson("/api/todos", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(newTodo),
      }),
    onSuccess: () => {
      // Mark the cached list as outdated so it refetches
      queryClient.invalidateQueries({ queryKey: ["todos"] });
      setTitle("");
    },
  });

  function handleSubmit(e) {
    e.preventDefault();
    mutation.mutate({ title, done: false });
  }

  return (
    <form onSubmit={handleSubmit}>
      <input value={title} onChange={(e) => setTitle(e.target.value)} />
      <button disabled={mutation.isPending || !title.trim()}>
        {mutation.isPending ? "Saving..." : "Add"}
      </button>
      {mutation.isError && <p role="alert">{mutation.error.message}</p>}
    </form>
  );
}
```

### mutate versus mutateAsync

- `mutate(vars, { onSuccess, onError })` returns nothing and never throws. Preferred in event handlers.
- `mutateAsync(vars)` returns a promise (rejects on failure). Use it when you need `await`, and wrap it in `try/catch`.

```js
try {
  const created = await mutation.mutateAsync({ title: "x" });
  navigate(`/todos/${created.id}`);
} catch (err) {
  // handle failure
}
```

### Lifecycle callbacks

```js
useMutation({
  mutationFn,
  onMutate: (variables) => {},          // before the request; return a context value
  onSuccess: (data, variables, ctx) => {},
  onError: (error, variables, ctx) => {},
  onSettled: (data, error, variables, ctx) => {}, // always runs, like finally
});
```

Callbacks passed to `useMutation` run even if the component unmounted. Callbacks passed to `mutate(vars, { onSuccess })` only run if the component is still mounted. Put critical logic (cache updates) in `useMutation` and UI logic (navigation, closing a modal) in `mutate`.

Mutation state: `isPending`, `isError`, `isSuccess`, `data`, `error`, `variables`, `reset()`.

---

## 14. Invalidation and Refetching

After a write, cached data is likely outdated. You have three strategies.

### Strategy 1: invalidate (simple and most common)

```js
queryClient.invalidateQueries({ queryKey: ["todos"] });
```

This marks every query whose key **starts with** `["todos"]` as stale. Queries currently on screen refetch immediately. Others refetch the next time they are used. It costs one extra request but guarantees correctness.

Options:

```js
queryClient.invalidateQueries({ queryKey: ["todos"], exact: true });   // only exactly ["todos"]
queryClient.invalidateQueries({ predicate: (q) => q.queryKey[0] === "todos" });
```

### Strategy 2: write the response into the cache

When the mutation response already contains the new data, skip the refetch:

```js
const updateTodo = useMutation({
  mutationFn: (todo) => api.put(`/todos/${todo.id}`, todo).then((r) => r.data),
  onSuccess: (updated) => {
    // Replace the single-item cache
    queryClient.setQueryData(["todos", updated.id], updated);
    // Patch the list cache immutably
    queryClient.setQueryData(["todos"], (old) =>
      old ? old.map((t) => (t.id === updated.id ? updated : t)) : old
    );
  },
});
```

Always update cached data **immutably**; never mutate the old array in place.

### Strategy 3: remove or reset

```js
queryClient.removeQueries({ queryKey: ["todo", id] }); // after deleting a todo
queryClient.resetQueries({ queryKey: ["todos"] });      // back to initial state
```

### Waiting for the refetch

Return the promise from `onSuccess` and the mutation stays in the `pending` state until the refetch finishes, which prevents UI flicker:

```js
onSuccess: () => queryClient.invalidateQueries({ queryKey: ["todos"] }),
// returning the promise makes isPending stay true until the list is fresh
```

### Reading and manual refetch

```js
queryClient.getQueryData(["todos"]);        // read cache without subscribing
await queryClient.refetchQueries({ queryKey: ["todos"] }); // force a fetch now
await queryClient.cancelQueries({ queryKey: ["todos"] });  // cancel in-flight fetches
```

---

## 15. Optimistic Updates

An optimistic update shows the expected result **immediately**, before the server confirms, then rolls back if the request fails. It makes the UI feel instant.

### Simple version using the mutation variables (v5)

Because `mutation.variables` is available while pending, you can render the pending item directly without touching the cache:

```jsx
const addTodo = useMutation({
  mutationFn: createTodo,
  onSettled: () => queryClient.invalidateQueries({ queryKey: ["todos"] }),
});

return (
  <ul>
    {todos.map((t) => <li key={t.id}>{t.title}</li>)}
    {addTodo.isPending && (
      <li style={{ opacity: 0.5 }}>{addTodo.variables.title}</li>
    )}
  </ul>
);
```

This is the least error-prone approach for adding items. When the server responds and the list refetches, the temporary row is replaced by the real one.

### Cache-based version with rollback

Use this when several components display the data or when toggling and editing existing items.

```jsx
const toggleTodo = useMutation({
  mutationFn: ({ id, done }) => api.patch(`/todos/${id}`, { done }),

  onMutate: async ({ id, done }) => {
    // 1. Cancel outgoing refetches so they cannot overwrite our optimistic value
    await queryClient.cancelQueries({ queryKey: ["todos"] });

    // 2. Snapshot the previous value for rollback
    const previous = queryClient.getQueryData(["todos"]);

    // 3. Optimistically update the cache
    queryClient.setQueryData(["todos"], (old = []) =>
      old.map((t) => (t.id === id ? { ...t, done } : t))
    );

    // 4. Return a context object containing the snapshot
    return { previous };
  },

  onError: (_err, _vars, context) => {
    // Roll back to the snapshot
    queryClient.setQueryData(["todos"], context.previous);
  },

  onSettled: () => {
    // Success or failure: resync with the server truth
    queryClient.invalidateQueries({ queryKey: ["todos"] });
  },
});
```

Why each step matters:

| Step | Reason |
| --- | --- |
| `cancelQueries` | A slower in-flight GET could land after your optimistic write and erase it |
| Snapshot | Needed for rollback |
| `setQueryData` immutable update | Triggers re-render instantly |
| Return context | Passed to `onError` and `onSettled` |
| `invalidateQueries` in `onSettled` | Makes sure the cache matches the server regardless of outcome |

When not to use optimistic updates: payments, irreversible actions, or operations whose result depends heavily on server logic (for example server-generated totals). Show a pending state instead.

---

## 16. Pagination

### Page-number pagination

Put the page in the key. Use `placeholderData: keepPreviousData` so the old page stays on screen while the new one loads, avoiding a flash of loading UI.

```jsx
import { useQuery, keepPreviousData } from "@tanstack/react-query";

function Projects() {
  const [page, setPage] = useState(1);

  const { data, isPending, isError, isFetching, isPlaceholderData } = useQuery({
    queryKey: ["projects", page],
    queryFn: () => fetchJson(`/api/projects?page=${page}&limit=10`),
    placeholderData: keepPreviousData,
  });

  if (isPending) return <p>Loading...</p>;
  if (isError) return <p>Error</p>;

  return (
    <div>
      <ul style={{ opacity: isPlaceholderData ? 0.6 : 1 }}>
        {data.items.map((p) => (
          <li key={p.id}>{p.name}</li>
        ))}
      </ul>

      <button onClick={() => setPage((p) => Math.max(1, p - 1))} disabled={page === 1}>
        Previous
      </button>
      <span> Page {page} </span>
      <button
        onClick={() => setPage((p) => p + 1)}
        // do not advance while showing placeholder, or if the server says no more
        disabled={isPlaceholderData || !data.hasMore}
      >
        Next
      </button>
      {isFetching && <span> Updating...</span>}
    </div>
  );
}
```

Prefetching the next page makes navigation feel instant:

```jsx
useEffect(() => {
  if (data?.hasMore) {
    queryClient.prefetchQuery({
      queryKey: ["projects", page + 1],
      queryFn: () => fetchJson(`/api/projects?page=${page + 1}&limit=10`),
    });
  }
}, [data, page, queryClient]);
```

### Cursor pagination

Many APIs return a `nextCursor` instead of page numbers. The same approach works: store the cursor in state and put it in the key. For endless scrolling use the next section.

---

## 17. Infinite Queries

`useInfiniteQuery` accumulates pages for "Load more" buttons and infinite scroll. Everything lives under one cache entry as `data.pages`.

```jsx
import { useInfiniteQuery } from "@tanstack/react-query";

function Feed() {
  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
    isPending,
    isError,
  } = useInfiniteQuery({
    queryKey: ["feed"],
    queryFn: ({ pageParam, signal }) =>
      fetchJson(`/api/feed?cursor=${pageParam}&limit=20`, { signal }),
    initialPageParam: 0, // required in v5: the pageParam for the first request
    getNextPageParam: (lastPage) => lastPage.nextCursor ?? undefined,
    // returning undefined means "no more pages": hasNextPage becomes false
  });

  if (isPending) return <p>Loading...</p>;
  if (isError) return <p>Error</p>;

  return (
    <>
      {data.pages.map((page, i) => (
        <Fragment key={i}>
          {page.items.map((post) => (
            <article key={post.id}>{post.title}</article>
          ))}
        </Fragment>
      ))}

      <button
        onClick={() => fetchNextPage()}
        disabled={!hasNextPage || isFetchingNextPage}
      >
        {isFetchingNextPage ? "Loading more..." : hasNextPage ? "Load more" : "Nothing more"}
      </button>
    </>
  );
}
```

Remember to import `Fragment` from React if you use it by name.

### Automatic loading with IntersectionObserver

```jsx
function useInfiniteScrollTrigger(onVisible, enabled) {
  const ref = useRef(null);

  useEffect(() => {
    if (!enabled || !ref.current) return;
    const observer = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting) onVisible();
      },
      { rootMargin: "200px" } // start loading a bit before the sentinel is on screen
    );
    observer.observe(ref.current);
    return () => observer.disconnect();
  }, [onVisible, enabled]);

  return ref;
}

// In the component:
const sentinelRef = useInfiniteScrollTrigger(fetchNextPage, hasNextPage && !isFetchingNextPage);
// ...
<div ref={sentinelRef} /> {/* placed after the last item */}
```

Notes:

- `getPreviousPageParam` and `fetchPreviousPage` exist for bidirectional lists such as chats.
- `maxPages` limits memory by dropping the oldest pages.
- Refetching an infinite query refetches **all** loaded pages sequentially, so keep pages reasonably sized.
- Flatten with `data.pages.flatMap((p) => p.items)` if a flat array is easier to render.

---

## 18. Dependent and Parallel Queries

### Dependent queries

Use `enabled` when query B needs a value produced by query A.

```jsx
const { data: user } = useQuery({
  queryKey: ["user", email],
  queryFn: () => getUserByEmail(email),
});

const userId = user?.id;

const { data: projects } = useQuery({
  queryKey: ["projects", userId],
  queryFn: () => getProjects(userId),
  enabled: !!userId, // stays idle (fetchStatus "idle", status "pending") until userId exists
});
```

Be careful: a disabled query has `isPending === true` but `isLoading === false`. Do not show a spinner forever for disabled queries.

### Parallel queries

Two `useQuery` calls in the same component run in parallel automatically. For a dynamic number of queries use `useQueries`:

```jsx
import { useQueries } from "@tanstack/react-query";

function Users({ ids }) {
  const results = useQueries({
    queries: ids.map((id) => ({
      queryKey: ["user", id],
      queryFn: () => fetchUser(id),
    })),
    combine: (results) => ({
      data: results.map((r) => r.data),
      pending: results.some((r) => r.isPending),
    }),
  });

  if (results.pending) return <p>Loading...</p>;
  return <ul>{results.data.map((u) => <li key={u.id}>{u.name}</li>)}</ul>;
}
```

Avoid request waterfalls. If component A loads data, then renders child B which loads more data, B's request only starts after A finishes. Prefetch or hoist queries to the parent so independent requests start together.

---

## 19. Prefetching, Suspense and Error Boundaries

### Prefetching on hover

```jsx
function UserLink({ id }) {
  const queryClient = useQueryClient();

  return (
    <Link
      to={`/users/${id}`}
      onMouseEnter={() =>
        queryClient.prefetchQuery({
          queryKey: ["user", id],
          queryFn: () => fetchUser(id),
          staleTime: 30_000, // do not prefetch again if cached data is recent
        })
      }
    >
      View
    </Link>
  );
}
```

### initialData versus placeholderData

| | `initialData` | `placeholderData` |
| --- | --- | --- |
| Written to cache | Yes, treated as real data | No, shown only while loading |
| Affects staleness | Yes (uses `staleTime`) | No, always fetches |
| Typical use | You already have the real item (from a list) | Show a skeleton or a previous result |

Seed a detail query from the list cache:

```jsx
useQuery({
  queryKey: ["todo", id],
  queryFn: () => fetchTodo(id),
  initialData: () => queryClient.getQueryData(["todos"])?.find((t) => t.id === id),
});
```

### Suspense

`useSuspenseQuery` never returns a pending state. The component suspends until data is ready, so `data` is always defined. Loading is handled by the nearest `<Suspense>` boundary, errors by an error boundary.

```jsx
import { Suspense } from "react";
import { useSuspenseQuery, useQueryErrorResetBoundary } from "@tanstack/react-query";
import { ErrorBoundary } from "react-error-boundary";

function Todos() {
  const { data } = useSuspenseQuery({ queryKey: ["todos"], queryFn: fetchTodos });
  return <ul>{data.map((t) => <li key={t.id}>{t.title}</li>)}</ul>;
}

function Page() {
  const { reset } = useQueryErrorResetBoundary();
  return (
    <ErrorBoundary
      onReset={reset}
      fallbackRender={({ resetErrorBoundary }) => (
        <button onClick={resetErrorBoundary}>Failed. Try again</button>
      )}
    >
      <Suspense fallback={<p>Loading todos...</p>}>
        <Todos />
      </Suspense>
    </ErrorBoundary>
  );
}
```

Suspense queries inside the same component run **sequentially** (a waterfall), so use `useSuspenseQueries` for parallel loading.

### Global error handling

```js
import { QueryCache, MutationCache, QueryClient } from "@tanstack/react-query";

const queryClient = new QueryClient({
  queryCache: new QueryCache({
    onError: (error, query) => {
      // Only toast for background refetch failures where we already show data
      if (query.state.data !== undefined) toast.error(`Refresh failed: ${error.message}`);
    },
  }),
  mutationCache: new MutationCache({
    onError: (error) => toast.error(error.message),
  }),
});
```

---

## 20. Organising Query Code in a Real Project

Keep three layers separate:

1. **API functions**: plain async functions that talk to the server. They know nothing about React.
2. **Query hooks**: wrap `useQuery` / `useMutation` with keys and options.
3. **Components**: call the hooks and render.

```js
// features/todos/api.js
import { api } from "../../api/client";

export const getTodos = (filters, signal) =>
  api.get("/todos", { params: filters, signal }).then((r) => r.data);
export const createTodo = (todo) => api.post("/todos", todo).then((r) => r.data);
export const removeTodo = (id) => api.delete(`/todos/${id}`);
```

```js
// features/todos/hooks.js
import { queryOptions, useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { getTodos, createTodo, removeTodo } from "./api";
import { todoKeys } from "./keys";

// queryOptions gives type-safe, reusable option objects (also usable for prefetching)
export const todosQueryOptions = (filters) =>
  queryOptions({
    queryKey: todoKeys.list(filters),
    queryFn: ({ signal }) => getTodos(filters, signal),
  });

export function useTodos(filters) {
  return useQuery(todosQueryOptions(filters));
}

export function useCreateTodo() {
  const qc = useQueryClient();
  return useMutation({
    mutationFn: createTodo,
    onSuccess: () => qc.invalidateQueries({ queryKey: todoKeys.lists() }),
  });
}

export function useDeleteTodo() {
  const qc = useQueryClient();
  return useMutation({
    mutationFn: removeTodo,
    onSuccess: (_data, id) => {
      qc.removeQueries({ queryKey: todoKeys.detail(id) });
      return qc.invalidateQueries({ queryKey: todoKeys.lists() });
    },
  });
}
```

Components then stay tiny:

```jsx
function TodoPage() {
  const { data: todos = [], isPending } = useTodos({ status: "open" });
  const create = useCreateTodo();
  // ...
}
```

Pair queries with form libraries (React Hook Form) by calling `mutate` in the submit handler, and use the `reset()` function of the mutation to clear error state when the user edits the form.

---

## 21. Common Mistakes

| Mistake | Fix |
| --- | --- |
| Forgetting `res.ok` check with `fetch` | Throw on `!res.ok`, or use axios, or a shared helper |
| `async` function passed directly to `useEffect` | Declare an inner async function |
| No cleanup, causing races | Abort or use an ignore flag |
| Copying query data into `useState` | Use the data directly, or derive with `select` |
| Missing variables in `queryKey` | Include everything the query function reads |
| `new QueryClient()` created in render | Create it once outside the component |
| Query function that returns `undefined` | Always return data; errors must throw or reject |
| Swallowing errors inside `queryFn` with `try/catch` | Let errors propagate so the query enters the error state |
| Mutating cache data in place | Return new objects and arrays in `setQueryData` |
| Using `isLoading` of v4 in v5 code | Use `isPending` for "no data yet" |
| `staleTime: 0` everywhere and surprise refetches | Choose a realistic `staleTime` per query type |
| Forgetting to invalidate after a mutation | Invalidate in `onSuccess` or `onSettled` |
| Infinite query without `initialPageParam` (v5) | Provide it, it is required |

---

## Quick Cheat Sheet

```text
Manual fetching
  fetch does NOT reject on 404/500           -> check res.ok
  useEffect callback cannot be async         -> inner async function
  cleanup: controller.abort() or ignore flag -> prevents races and unmounted updates
  AbortError is expected                     -> ignore it in catch
  axios: rejects on non-2xx, data in res.data, interceptors, axios.create

TanStack Query v5
  Provider:     <QueryClientProvider client={queryClient}>
  Read:         useQuery({ queryKey, queryFn, enabled, staleTime, select })
  Status:       isPending / isError / isSuccess, isFetching for background
  Write:        useMutation({ mutationFn, onSuccess, onError, onSettled })
  Cache:        staleTime = freshness, gcTime = memory lifetime for unused data
  Invalidate:   queryClient.invalidateQueries({ queryKey })   (prefix match)
  Set cache:    queryClient.setQueryData(key, updater)        (immutable)
  Optimistic:   onMutate (cancel, snapshot, set) -> onError (rollback) -> onSettled (invalidate)
  Pagination:   key includes page + placeholderData: keepPreviousData
  Infinite:     useInfiniteQuery + initialPageParam + getNextPageParam
  Dependent:    enabled: !!value
  Dynamic list: useQueries
  Suspense:     useSuspenseQuery + <Suspense> + ErrorBoundary
```

Decision guide:

| Need | Choose |
| --- | --- |
| One-off call in an event handler | `fetch` / axios directly |
| Loading data for a screen | `useQuery` |
| Saving data | `useMutation` |
| Shared UI flags (modal open) | `useState`, context or a store, not Query |
| Very simple script or demo | `useEffect` + `fetch` with cleanup |

---

## Practice Questions

**1.** Why does `fetch("/api/missing")` not enter the `catch` block when the server returns 404? How do you handle it?

<details>
<summary>Answer</summary>

`fetch` only rejects on network-level failures. An HTTP error status still resolves the promise. Check `res.ok` (or `res.status`) and throw an error manually, or use a shared helper such as `fetchJson`, or use axios which rejects on non-2xx statuses.
</details>

**2.** Why can you not write `useEffect(async () => { ... }, [])`? What is the fix?

<details>
<summary>Answer</summary>

An async function returns a Promise, but React expects the effect to return either nothing or a cleanup function. Declare an async function inside the effect and call it, for example `async function load() {...} load();`.
</details>

**3.** A search box shows results for an older query. What is happening and how do you fix it?

<details>
<summary>Answer</summary>

A race condition: an older, slower request resolved after a newer one. Fix it by cancelling the previous request in the effect cleanup using `AbortController` (and ignoring `AbortError`), or by using an `ignore` flag. With TanStack Query, putting the query in the `queryKey` handles it automatically.
</details>

**4.** What is the difference between `staleTime` and `gcTime`?

<details>
<summary>Answer</summary>

`staleTime` is how long data is considered fresh (no refetch needed while fresh). `gcTime` is how long inactive (unused) query data is kept in memory before being removed. A query can be stale but still cached, and stale data is still shown instantly while a background refetch runs.
</details>

**5.** What belongs in a query key and why?

<details>
<summary>Answer</summary>

Everything the query function depends on (ids, filters, page, search term). The key identifies the cache entry, similar to a dependency array. When a value in the key changes, a different cache entry is used, which loads automatically and avoids stale or mixed-up data.
</details>

**6.** Name the difference between `isPending`, `isLoading` and `isFetching` in v5.

<details>
<summary>Answer</summary>

`isPending` means there is no data yet. `isFetching` means a request is currently running (including background refreshes). `isLoading` is `isPending && isFetching`, meaning the first load is in flight. A disabled query is pending but not loading.
</details>

**7.** After creating a todo with `useMutation`, how do you make the list show it?

<details>
<summary>Answer</summary>

In `onSuccess` (or `onSettled`) call `queryClient.invalidateQueries({ queryKey: ["todos"] })` so the list refetches. Alternatively, write the returned item into the cache with `setQueryData` using an immutable update.
</details>

**8.** List the four steps of a cache-based optimistic update with rollback.

<details>
<summary>Answer</summary>

In `onMutate`: cancel outgoing queries with `cancelQueries`, snapshot the old data with `getQueryData`, optimistically write with `setQueryData`, and return the snapshot as context. In `onError`: restore the snapshot. In `onSettled`: `invalidateQueries` to sync with the server.
</details>

**9.** How do you keep the previous page visible while the next page loads in paginated queries?

<details>
<summary>Answer</summary>

Include the page number in the `queryKey` and set `placeholderData: keepPreviousData`. Use `isPlaceholderData` to dim the list or disable the "Next" button while the new page loads.
</details>

**10.** What does `useInfiniteQuery` require in v5 and what does returning `undefined` from `getNextPageParam` mean?

<details>
<summary>Answer</summary>

It requires `initialPageParam` and `getNextPageParam`. The query function receives `pageParam`. Returning `undefined` (or `null`) from `getNextPageParam` signals that there are no more pages, so `hasNextPage` becomes `false`.
</details>
