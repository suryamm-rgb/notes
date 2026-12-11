# React Custom Hooks

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Is a Custom Hook](#1-what-is-a-custom-hook)
2. [Rules of Hooks](#2-rules-of-hooks)
3. [Extracting Logic Step by Step](#3-extracting-logic-step-by-step)
4. [Naming and API Design](#4-naming-and-api-design)
5. [State Is Not Shared Between Callers](#5-state-is-not-shared-between-callers)
6. [useToggle](#6-usetoggle)
7. [useLocalStorage](#7-uselocalstorage)
8. [useFetch](#8-usefetch)
9. [useDebounce](#9-usedebounce)
10. [useMediaQuery](#10-usemediaquery)
11. [usePrevious](#11-useprevious)
12. [More Handy Hooks](#12-more-handy-hooks)
13. [Composing Hooks](#13-composing-hooks)
14. [Passing Arguments and Callbacks](#14-passing-arguments-and-callbacks)
15. [Returning Values Tuple vs Object](#15-returning-values-tuple-vs-object)
16. [Custom Hooks and TypeScript](#16-custom-hooks-and-typescript)
17. [Testing Custom Hooks](#17-testing-custom-hooks)
18. [Custom Hooks vs Other Patterns](#18-custom-hooks-vs-other-patterns)
19. [Common Mistakes](#19-common-mistakes)
20. [Organizing and Sharing Hooks](#20-organizing-and-sharing-hooks)
21. [Quick Cheat Sheet](#quick-cheat-sheet)
22. [Practice Questions](#practice-questions)

---

## 1. What Is a Custom Hook

A custom hook is a **JavaScript function whose name starts with `use` and that calls other hooks**. It lets you extract reusable **stateful logic** from components. It does not share state between components; it shares the *logic* (each caller gets its own independent state).

```jsx
// A custom hook: a plain function that uses built-in hooks
function useWindowWidth() {
  const [width, setWidth] = useState(window.innerWidth);

  useEffect(() => {
    const onResize = () => setWidth(window.innerWidth);
    window.addEventListener("resize", onResize);
    return () => window.removeEventListener("resize", onResize);
  }, []);

  return width;
}

// Used by any component
function Header() {
  const width = useWindowWidth();
  return <h1>{width < 600 ? "Mobile" : "Desktop"} layout</h1>;
}

function Sidebar() {
  const width = useWindowWidth(); // separate state and subscription from Header
  return width >= 900 ? <nav>...</nav> : null;
}
```

### Why custom hooks exist

Before hooks, sharing logic needed higher-order components or render props, causing wrapper hell and indirection. Hooks let you compose logic with ordinary function calls:

| Technique | Problem |
| --- | --- |
| Copy and paste | Duplicate bugs, drift |
| Higher-order components | Prop name collisions, deep wrapper trees, harder typing |
| Render props | Nesting ("callback hell" in JSX) |
| **Custom hooks** | Flat, composable, easy to test, easy to type |

### What a custom hook can do

- Use any built-in hooks (`useState`, `useEffect`, `useRef`, `useContext`, `useReducer`, `useMemo`, `useCallback`, and others).
- Call other custom hooks.
- Return anything: a value, a tuple, an object, a function, or nothing.
- Take any arguments.

---

## 2. Rules of Hooks

These apply to built-in hooks and custom hooks alike. React relies on **call order** to match each hook call with its stored state between renders.

### Rule 1: Only call hooks at the top level

Not inside conditions, loops, nested functions, `try/catch/finally`, or after an early `return`.

```jsx
function Bad({ isLoggedIn }) {
  if (isLoggedIn) {
    const [name, setName] = useState(""); // WRONG: conditional hook
  }
  for (const x of list) {
    useEffect(() => {});                  // WRONG: hook in a loop
  }
  function handleClick() {
    useState(0);                          // WRONG: hook in an event handler
  }
  if (!isLoggedIn) return null;
  const memo = useMemo(() => 1, []);      // WRONG: after an early return
}
```

Why: React stores hook state in an ordered list per component. If the order changes between renders, state is attached to the wrong hook.

```text
Render 1: useState (slot 0), useEffect (slot 1), useRef (slot 2)
Render 2 with a conditional skipping useState:
          useEffect now reads slot 0 -> mismatch -> bugs or crashes
```

Fix by moving the condition **inside** the hook:

```jsx
function Good({ isLoggedIn }) {
  const [name, setName] = useState("");
  useEffect(() => {
    if (!isLoggedIn) return;          // condition inside
    loadProfile();
  }, [isLoggedIn]);
  if (!isLoggedIn) return null;       // early return AFTER all hooks
  return <p>{name}</p>;
}
```

### Rule 2: Only call hooks from React functions

- Function components, or
- Other custom hooks (functions starting with `use`).

Not from regular JavaScript functions, class components, or event handlers.

```jsx
function getUser() {
  const [u] = useState(null); // WRONG: not a component or hook
}
```

### The `use` prefix is a convention the tooling enforces

The `eslint-plugin-react-hooks` package checks both rules and the dependency arrays. A function **must** be named `useSomething` for the linter to treat it as a hook (and to let it call other hooks). Install the plugin and keep `react-hooks/rules-of-hooks` and `react-hooks/exhaustive-deps` enabled.

```json
{
  "plugins": ["react-hooks"],
  "rules": {
    "react-hooks/rules-of-hooks": "error",
    "react-hooks/exhaustive-deps": "warn"
  }
}
```

### Exception: `use` API in React 19

`use(promiseOrContext)` is a special API (not a classic hook) that **can** be called conditionally and in loops, though still only inside components or hooks during render.

```jsx
function Message({ messagePromise, show }) {
  if (!show) return null;
  const message = use(messagePromise); // allowed after a condition
  return <p>{message}</p>;
}
```

### Rules for the hook's own purity

- Do not mutate arguments.
- Do not read or write refs during render, except to initialize lazily.
- Keep render logic pure: side effects go in effects or event handlers.

---

## 3. Extracting Logic Step by Step

The process: notice duplicated or tangled logic, then move it into a function named `useX`.

### Step 1: Start with a component that has mixed concerns

```jsx
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    let ignore = false;
    setLoading(true);
    setError(null);
    fetch(`/api/users/${userId}`)
      .then((r) => {
        if (!r.ok) throw new Error(`HTTP ${r.status}`);
        return r.json();
      })
      .then((data) => { if (!ignore) setUser(data); })
      .catch((e) => { if (!ignore) setError(e); })
      .finally(() => { if (!ignore) setLoading(false); });
    return () => { ignore = true; };
  }, [userId]);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error.message}</p>;
  return <h1>{user.name}</h1>;
}
```

Same code would be copied into `PostList`, `ProductPage`, and so on.

### Step 2: Cut the logic into a function with a `use` name

```jsx
function useUser(userId) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    let ignore = false;
    setLoading(true);
    setError(null);
    fetch(`/api/users/${userId}`)
      .then((r) => {
        if (!r.ok) throw new Error(`HTTP ${r.status}`);
        return r.json();
      })
      .then((data) => { if (!ignore) setUser(data); })
      .catch((e) => { if (!ignore) setError(e); })
      .finally(() => { if (!ignore) setLoading(false); });
    return () => { ignore = true; };
  }, [userId]);

  return { user, loading, error };
}
```

### Step 3: Replace the original logic with the hook call

```jsx
function UserProfile({ userId }) {
  const { user, loading, error } = useUser(userId);
  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error.message}</p>;
  return <h1>{user.name}</h1>;
}
```

### Step 4: Generalize only when a second use case appears

`useUser` is specific. When a second endpoint needs the same pattern, generalize it into `useFetch(url)` (see section 8). Do not over-engineer the abstraction before duplication exists.

### Signs that logic should become a custom hook

- The same `useState` + `useEffect` combination appears in several components.
- A component has several unrelated effects and states; each cluster deserves a named hook.
- You want to give a **name** to an intention: `useOnlineStatus` explains more than six lines of event listeners.
- You want to test logic separately from markup.
- You need to hide a browser API behind a React-friendly interface.

### When not to extract

- The logic is used once and is two lines.
- The hook would only wrap a single built-in hook with no added meaning (`useMyState = () => useState()`).
- The abstraction mixes unrelated concerns just to reduce line count.

---

## 4. Naming and API Design

### Naming

- Always start with `use` followed by a capital letter: `useToggle`, not `usetoggle` or `toggle`.
- Name by **what it provides**, not how: `useOnlineStatus`, not `useNavigatorOnlineEventListener`.
- Be specific enough to describe behaviour: `useDebouncedValue` vs `useDebouncedCallback` are different things.
- Avoid lifecycle-flavoured names such as `useMount` or `useUpdateEffect` as wrappers that encourage thinking in lifecycles. Prefer names that describe an **effect** or **purpose**: `useDocumentTitle`, `useEventListener`.
- A function that does not use any hook inside should **not** start with `use` (it is a plain utility): `getSorted(items)`, not `useSorted(items)`.
- A function that calls hooks should start with `use`, even if you think it is "just a helper".

```jsx
// Not a hook: no hooks inside. Keep as a utility.
function formatPrice(n) { return `$${n.toFixed(2)}`; }

// A hook: uses useMemo
function useFormattedTotal(items) {
  return useMemo(() => formatPrice(items.reduce((s, i) => s + i.price, 0)), [items]);
}
```

### API design principles

1. **Take what you need, return what callers need.** Do not leak internals.
2. **Follow conventions of built-ins.** `useState` returns `[value, setter]`; mirror it for similar hooks (`useLocalStorage`, `useToggle`).
3. **Stable function identities.** Return functions wrapped in `useCallback` so consumers can use them in dependency arrays and with `memo` children.
4. **Do not require callers to memoize arguments.** If options are objects, avoid effects that depend on the object identity, or document it.
5. **Make it idempotent and Strict Mode safe.** Effects should clean up completely (setup, cleanup, setup works).
6. **Single responsibility.** A hook that fetches, caches, retries, formats, and logs should be split.
7. **Do not hide the effect's reactive inputs.** Everything that can change should flow in via arguments.
8. **Provide sensible defaults** for optional arguments.
9. **SSR safety.** Guard browser-only APIs (`window`, `localStorage`) or use `useSyncExternalStore` with a server snapshot.

---

## 5. State Is Not Shared Between Callers

Custom hooks share **logic**, not **state**. Every call has its own independent `useState`, `useRef`, and effects.

```jsx
function useCounter() {
  const [count, setCount] = useState(0);
  return [count, () => setCount((c) => c + 1)];
}

function A() {
  const [count, inc] = useCounter(); // own state
  return <button onClick={inc}>A: {count}</button>;
}

function B() {
  const [count, inc] = useCounter(); // different state
  return <button onClick={inc}>B: {count}</button>;
}
// Clicking A does not affect B.
```

Calling a hook twice in the same component also creates two independent states:

```jsx
function Form() {
  const firstName = useFormInput("");
  const lastName = useFormInput(""); // independent from firstName
  return (
    <>
      <input {...firstName} />
      <input {...lastName} />
    </>
  );
}

function useFormInput(initial) {
  const [value, setValue] = useState(initial);
  return { value, onChange: (e) => setValue(e.target.value) };
}
```

### Sharing actual state

If you need the same state in several components, use one of:

| Approach | When |
| --- | --- |
| Lift state up to a common parent | Few components, close in the tree |
| Context (provider + a `useThing()` hook that reads it) | App-wide or subtree-wide state |
| An external store with `useSyncExternalStore` | Cross-tree state, browser APIs, libraries |
| A state library (Zustand, Redux Toolkit, Jotai) | Larger apps |
| A server-state library (TanStack Query, SWR) | Cached remote data shared by key |

A common pattern combines context and a custom hook:

```jsx
const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const value = useMemo(
    () => ({ user, login: setUser, logout: () => setUser(null) }),
    [user]
  );
  return <AuthContext value={value}>{children}</AuthContext>;
}

export function useAuth() {
  const ctx = useContext(AuthContext);
  if (ctx === null) throw new Error("useAuth must be used inside <AuthProvider>");
  return ctx;
}
```

(In React 19 you can render `<AuthContext value={...}>` directly; before, use `<AuthContext.Provider value={...}>`.)

---

## 6. useToggle

The simplest useful custom hook: a boolean with convenience actions.

```jsx
import { useCallback, useState } from "react";

function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);

  const toggle = useCallback(() => setValue((v) => !v), []);
  const setTrue = useCallback(() => setValue(true), []);
  const setFalse = useCallback(() => setValue(false), []);

  return { value, toggle, setTrue, setFalse, setValue };
}
```

Usage:

```jsx
function Disclosure({ title, children }) {
  const { value: open, toggle } = useToggle(false);
  return (
    <section>
      <button onClick={toggle} aria-expanded={open}>{title}</button>
      {open && <div>{children}</div>}
    </section>
  );
}

function Modal() {
  const { value: isOpen, setTrue: open, setFalse: close } = useToggle();
  return (
    <>
      <button onClick={open}>Open</button>
      {isOpen && (
        <dialog open>
          <p>Hello</p>
          <button onClick={close}>Close</button>
        </dialog>
      )}
    </>
  );
}
```

### Why the functional updater

`setValue((v) => !v)` reads the latest state, so `toggle` needs no dependency and keeps a stable identity. Writing `setValue(!value)` would require `value` in the dependencies and recreate the callback on each change.

### Tuple variant (mirrors `useState`)

```jsx
function useToggleTuple(initial = false) {
  const [value, setValue] = useState(initial);
  const toggle = useCallback(() => setValue((v) => !v), []);
  return [value, toggle, setValue];
}

const [isDark, toggleDark] = useToggleTuple();
```

---

## 7. useLocalStorage

Persist state in `localStorage` and keep it in sync across tabs. Requirements to handle: JSON serialization, missing/corrupt values, SSR (no `window`), updating from other tabs, and a `useState`-like API (including functional updates).

### Straightforward version

```jsx
import { useCallback, useEffect, useState } from "react";

function useLocalStorage(key, initialValue) {
  // Lazy initializer: reads storage once on mount
  const [value, setValue] = useState(() => {
    try {
      const raw = window.localStorage.getItem(key);
      return raw !== null ? JSON.parse(raw) : initialValue;
    } catch {
      return initialValue;   // corrupt JSON, storage blocked, etc.
    }
  });

  // Write through on change
  useEffect(() => {
    try {
      window.localStorage.setItem(key, JSON.stringify(value));
    } catch {
      // quota exceeded or private mode: ignore silently
    }
  }, [key, value]);

  // Sync from other tabs
  useEffect(() => {
    function onStorage(e) {
      if (e.storageArea === window.localStorage && e.key === key) {
        try {
          setValue(e.newValue !== null ? JSON.parse(e.newValue) : initialValue);
        } catch {
          setValue(initialValue);
        }
      }
    }
    window.addEventListener("storage", onStorage);
    return () => window.removeEventListener("storage", onStorage);
    // initialValue intentionally not a dependency; see note below
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [key]);

  return [value, setValue];
}
```

Usage:

```jsx
function Settings() {
  const [theme, setTheme] = useLocalStorage("theme", "light");
  const [prefs, setPrefs] = useLocalStorage("prefs", { notifications: true });

  return (
    <>
      <button onClick={() => setTheme((t) => (t === "light" ? "dark" : "light"))}>
        Theme: {theme}
      </button>
      <label>
        <input
          type="checkbox"
          checked={prefs.notifications}
          onChange={(e) => setPrefs({ ...prefs, notifications: e.target.checked })}
        />
        Notifications
      </label>
    </>
  );
}
```

### Production version with `useSyncExternalStore`

The version above has issues: server rendering crashes on `window`, same-tab components using the same key do not sync with each other, and there is an extra write on mount. `useSyncExternalStore` solves these cleanly.

```jsx
import { useCallback, useMemo, useSyncExternalStore } from "react";

// Notify same-tab subscribers; the native "storage" event only fires in OTHER tabs
const listeners = new Set();
function emit() {
  listeners.forEach((l) => l());
}

function subscribe(callback) {
  listeners.add(callback);
  window.addEventListener("storage", callback);
  return () => {
    listeners.delete(callback);
    window.removeEventListener("storage", callback);
  };
}

function useLocalStorage(key, initialValue) {
  // The snapshot is the RAW string; strings compare by value, so it is stable
  const getSnapshot = () => window.localStorage.getItem(key);
  const getServerSnapshot = () => null; // no storage on the server

  const raw = useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot);

  // Parse derived from the raw string; memoize so the object identity is stable
  const value = useMemo(() => {
    if (raw === null) return initialValue;
    try {
      return JSON.parse(raw);
    } catch {
      return initialValue;
    }
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [raw]);

  const setValue = useCallback(
    (next) => {
      const current = (() => {
        const r = window.localStorage.getItem(key);
        try { return r !== null ? JSON.parse(r) : initialValue; } catch { return initialValue; }
      })();
      const resolved = typeof next === "function" ? next(current) : next;
      window.localStorage.setItem(key, JSON.stringify(resolved));
      emit();   // tell same-tab subscribers
    },
    // eslint-disable-next-line react-hooks/exhaustive-deps
    [key]
  );

  return [value, setValue];
}
```

Notes:

- The raw string is a primitive: `getSnapshot` returns a stable value whenever storage has not changed.
- `initialValue` objects created inline (`useLocalStorage("k", { a: 1 })`) produce a new identity each render; the memo only recalculates when `raw` changes, but the fallback is used when raw is null. Consider hoisting default objects to module constants.
- During hydration the server snapshot (`null`) yields `initialValue`, matching server HTML; then React re-renders with the stored value, avoiding a hydration mismatch.
- Add `sessionStorage` support by parameterizing the storage object.

### Considerations

- Storage is synchronous and limited (~5 MB). Do not store large or frequently changing data.
- Never store secrets or tokens in `localStorage` (readable by any script on the page, including XSS).
- Validate parsed data if its shape matters (for example with a schema library), since users or older app versions may have written different shapes.

---

## 8. useFetch

A reusable data-fetching hook with loading, error, and **race-condition protection** via `AbortController`.

```jsx
import { useCallback, useEffect, useReducer } from "react";

function fetchReducer(state, action) {
  switch (action.type) {
    case "start":
      return { ...state, status: "loading", error: null };
    case "success":
      return { status: "success", data: action.data, error: null };
    case "error":
      return { ...state, status: "error", error: action.error };
    default:
      return state;
  }
}

function useFetch(url, options) {
  const [state, dispatch] = useReducer(fetchReducer, {
    status: "idle",
    data: null,
    error: null,
  });

  // Needed to allow manual refetching
  const run = useCallback(
    async (signal) => {
      dispatch({ type: "start" });
      try {
        const res = await fetch(url, { ...options, signal });
        if (!res.ok) throw new Error(`Request failed: ${res.status}`);
        const data = await res.json();
        dispatch({ type: "success", data });
      } catch (error) {
        if (error.name === "AbortError") return; // ignore: component moved on
        dispatch({ type: "error", error });
      }
    },
    // options is read here; callers should pass a stable object or primitives
    // eslint-disable-next-line react-hooks/exhaustive-deps
    [url]
  );

  useEffect(() => {
    if (!url) return;                      // allow conditional fetching
    const controller = new AbortController();
    run(controller.signal);
    return () => controller.abort();       // cancel on url change or unmount
  }, [url, run]);

  const refetch = useCallback(() => run(undefined), [run]);

  return {
    ...state,
    isLoading: state.status === "loading",
    refetch,
  };
}
```

Usage:

```jsx
function UserCard({ id }) {
  const { data: user, isLoading, error, refetch } = useFetch(`/api/users/${id}`);

  if (isLoading) return <p>Loading...</p>;
  if (error) return (
    <p>
      Error: {error.message} <button onClick={refetch}>Retry</button>
    </p>
  );
  if (!user) return null;
  return <h2>{user.name}</h2>;
}
```

### Why each piece matters

| Piece | Reason |
| --- | --- |
| `AbortController` + cleanup | Cancels the in-flight request when `url` changes or the component unmounts. Prevents race conditions where a slow old response overwrites a newer one |
| `AbortError` check | Cancellation is not a real error |
| `useReducer` | State transitions (`idle`, `loading`, `success`, `error`) stay consistent; one dispatch per transition |
| `if (!url) return` | Supports "dependent" fetches (wait until an id exists) |
| Stable `refetch` | Safe in dependency arrays and as a prop |
| Dependencies | `url` drives refetch; options changes are intentionally not tracked to avoid loops with inline objects |

### Strict Mode behaviour

In development, effects run setup, cleanup, setup on mount, so two requests may be issued (the first aborted). This is expected and exposes missing cleanup bugs. It does not happen in production.

### When to stop hand-rolling

Hand-written fetch hooks lack caching, deduplication, revalidation, retries, pagination, and optimistic updates. For real applications prefer **TanStack Query**, **SWR**, **RTK Query**, or framework data loading (Next.js, React Router loaders, Server Components with `use`). A custom `useFetch` is still great for learning, small apps, or specific integrations.

---

## 9. useDebounce

Debouncing delays reacting to a rapidly changing value until it has been stable for some time. Typical use: search-as-you-type so a request is not sent on every keystroke.

### useDebounce (value)

```jsx
import { useEffect, useState } from "react";

function useDebounce(value, delay = 300) {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id); // reset the timer if value or delay changes first
  }, [value, delay]);

  return debounced;
}
```

Usage:

```jsx
function Search() {
  const [text, setText] = useState("");
  const debouncedText = useDebounce(text, 400);
  const { data } = useFetch(
    debouncedText ? `/api/search?q=${encodeURIComponent(debouncedText)}` : null
  );

  return (
    <>
      <input value={text} onChange={(e) => setText(e.target.value)} />
      {/* `text` updates instantly; the request fires after 400ms of no typing */}
      <ul>{data?.results.map((r) => <li key={r.id}>{r.title}</li>)}</ul>
    </>
  );
}
```

Timeline for typing "react" quickly: `text` becomes r, re, rea, reac, react immediately, but `debouncedText` stays at its previous value until 400 ms after the last keystroke, then becomes "react", so only one request is made.

### useDebouncedCallback (function)

Debounce an action (such as autosave) rather than a value.

```jsx
import { useCallback, useEffect, useRef } from "react";

function useDebouncedCallback(callback, delay = 300) {
  const callbackRef = useRef(callback);
  const timerRef = useRef(null);

  // Always call the latest callback without changing the returned function identity
  useEffect(() => {
    callbackRef.current = callback;
  });

  // Clear any pending call on unmount
  useEffect(() => () => clearTimeout(timerRef.current), []);

  return useCallback(
    (...args) => {
      clearTimeout(timerRef.current);
      timerRef.current = setTimeout(() => callbackRef.current(...args), delay);
    },
    [delay]
  );
}

function Editor() {
  const save = useDebouncedCallback((text) => api.save(text), 1000);
  return <textarea onChange={(e) => save(e.target.value)} />;
}
```

The **latest ref pattern** is the key: the returned function is stable (good for dependency arrays) but always invokes the freshest callback with up-to-date closures.

### Debounce vs throttle vs useDeferredValue

| Tool | Behaviour | Best for |
| --- | --- | --- |
| Debounce | Wait for quiet period, then run once | Search requests, autosave, resize end |
| Throttle | At most once per interval | Scroll and mousemove handlers |
| `useDeferredValue` | Lower priority re-render, no fixed delay | Keeping UI responsive during heavy renders |

---

## 10. useMediaQuery

React to CSS media queries in JavaScript: viewport size, dark mode, reduced motion, pointer type.

```jsx
import { useCallback, useSyncExternalStore } from "react";

function useMediaQuery(query) {
  const subscribe = useCallback(
    (onChange) => {
      const mql = window.matchMedia(query);
      mql.addEventListener("change", onChange);
      return () => mql.removeEventListener("change", onChange);
    },
    [query]
  );

  const getSnapshot = () => window.matchMedia(query).matches;
  const getServerSnapshot = () => false; // unknown on the server

  return useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot);
}
```

Usage:

```jsx
function Layout({ children }) {
  const isMobile = useMediaQuery("(max-width: 640px)");
  const prefersDark = useMediaQuery("(prefers-color-scheme: dark)");
  const reduceMotion = useMediaQuery("(prefers-reduced-motion: reduce)");

  return (
    <div className={prefersDark ? "dark" : "light"} data-motion={reduceMotion ? "off" : "on"}>
      {isMobile ? <MobileNav /> : <DesktopNav />}
      {children}
    </div>
  );
}

// Derived convenience hooks built by composition
const useIsMobile = () => useMediaQuery("(max-width: 640px)");
const usePrefersDark = () => useMediaQuery("(prefers-color-scheme: dark)");
```

### Older `useState` + `useEffect` version (for comparison)

```jsx
function useMediaQueryBasic(query) {
  const [matches, setMatches] = useState(() => window.matchMedia(query).matches); // crashes on server
  useEffect(() => {
    const mql = window.matchMedia(query);
    const onChange = (e) => setMatches(e.matches);
    setMatches(mql.matches); // sync in case query changed
    mql.addEventListener("change", onChange);
    return () => mql.removeEventListener("change", onChange);
  }, [query]);
  return matches;
}
```

It works, but the `useSyncExternalStore` version is SSR-safe, tear-free, and shorter.

### Server rendering and layout shift

On the server there is no screen size, so the server snapshot is a guess (`false`). A client with a mobile viewport will hydrate and then re-render, potentially causing a visible layout shift. When possible, prefer **CSS media queries** for layout and use the JavaScript hook only when you need to change behaviour or render different component trees.

---

## 11. usePrevious

Return the value from the **previous render**. Useful for comparing (did a number go up?), animations, and detecting transitions.

```jsx
import { useEffect, useRef } from "react";

function usePrevious(value) {
  const ref = useRef(undefined);

  useEffect(() => {
    ref.current = value; // runs AFTER render, so the next render sees this value
  }, [value]);

  return ref.current;    // during this render: still the old value
}
```

Usage:

```jsx
function PriceTag({ price }) {
  const prev = usePrevious(price);
  const trend = prev === undefined ? "" : price > prev ? "up" : price < prev ? "down" : "same";

  return (
    <p>
      ${price} {trend === "up" && "(up)"} {trend === "down" && "(down)"}
    </p>
  );
}
```

### How it works

1. Render 1: `value = 10`. Returns `ref.current` (`undefined`). After commit, the effect stores 10.
2. Render 2: `value = 12`. Returns `ref.current` (10). After commit, stores 12.

Reading the ref during render and writing in an effect keeps render pure (no mutation during render) while still reaching the "previous" value.

### Caveats

- Returns the previous **render's** value, not the previous **distinct** value. If the component re-renders for another reason with the same `value`, `prev` equals the current value afterward. Because the effect only runs when `value` changes (dependency array), `ref.current` actually stays the previous distinct value between renders, which is usually what you want. Without the dependency array it would record the previous render's value instead.
- The first render returns `undefined` (or an initial value you pass in).
- Prefer storing the previous value in **state** when you can derive things during render. The React docs describe adjusting state during render:

```jsx
function CountLabel({ count }) {
  const [prevCount, setPrevCount] = useState(count);
  const [trend, setTrend] = useState(null);
  if (prevCount !== count) {
    setPrevCount(count);
    setTrend(count > prevCount ? "increasing" : "decreasing");
  }
  return <>{trend && <p>The count is {trend}</p>}</>;
}
```

---

## 12. More Handy Hooks

### useEventListener

```jsx
function useEventListener(eventName, handler, element = window) {
  const handlerRef = useRef(handler);
  useEffect(() => { handlerRef.current = handler; });

  useEffect(() => {
    const target = element?.current ?? element;
    if (!target?.addEventListener) return;
    const listener = (e) => handlerRef.current(e);
    target.addEventListener(eventName, listener);
    return () => target.removeEventListener(eventName, listener);
  }, [eventName, element]);
}

// Usage
useEventListener("keydown", (e) => { if (e.key === "Escape") close(); });
```

### useOnClickOutside

```jsx
function useOnClickOutside(ref, handler) {
  const handlerRef = useRef(handler);
  useEffect(() => { handlerRef.current = handler; });

  useEffect(() => {
    function onPointerDown(e) {
      if (!ref.current || ref.current.contains(e.target)) return;
      handlerRef.current(e);
    }
    document.addEventListener("pointerdown", onPointerDown);
    return () => document.removeEventListener("pointerdown", onPointerDown);
  }, [ref]);
}
```

### useInterval

```jsx
function useInterval(callback, delay) {
  const cbRef = useRef(callback);
  useEffect(() => { cbRef.current = callback; });

  useEffect(() => {
    if (delay === null) return; // pass null to pause
    const id = setInterval(() => cbRef.current(), delay);
    return () => clearInterval(id);
  }, [delay]);
}

// Usage: a ticking clock
function Clock() {
  const [now, setNow] = useState(() => new Date());
  useInterval(() => setNow(new Date()), 1000);
  return <p>{now.toLocaleTimeString()}</p>;
}
```

### useDocumentTitle

```jsx
function useDocumentTitle(title) {
  useEffect(() => {
    const previous = document.title;
    document.title = title;
    return () => { document.title = previous; };
  }, [title]);
}
```

### useIsMounted / useIsClient

```jsx
function useIsClient() {
  return useSyncExternalStore(() => () => {}, () => true, () => false);
}
```

### useOnlineStatus (a single, well-named intention)

```jsx
function useOnlineStatus() {
  return useSyncExternalStore(
    (cb) => {
      window.addEventListener("online", cb);
      window.addEventListener("offline", cb);
      return () => {
        window.removeEventListener("online", cb);
        window.removeEventListener("offline", cb);
      };
    },
    () => navigator.onLine,
    () => true
  );
}
```

---

## 13. Composing Hooks

Hooks are just functions, so they compose. Build small, focused hooks and combine them into larger ones.

### Example: a searchable, debounced, persistent query

```jsx
function useSearch(endpoint) {
  const [query, setQuery] = useLocalStorage("lastQuery", "");   // persistence
  const debouncedQuery = useDebounce(query, 300);                 // timing
  const url = debouncedQuery
    ? `${endpoint}?q=${encodeURIComponent(debouncedQuery)}`
    : null;
  const result = useFetch(url);                                   // data
  const isStale = query !== debouncedQuery;

  return { query, setQuery, isStale, ...result };
}

function SearchBox() {
  const { query, setQuery, data, isLoading, isStale } = useSearch("/api/products");
  return (
    <>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <ul style={{ opacity: isStale || isLoading ? 0.5 : 1 }}>
        {data?.items.map((p) => <li key={p.id}>{p.name}</li>)}
      </ul>
    </>
  );
}
```

Each piece is independently reusable and testable: `useLocalStorage`, `useDebounce`, and `useFetch` know nothing about each other.

### Passing the output of one hook into another

Reactive values flow through just like props: when `debouncedQuery` changes, `url` changes, `useFetch` re-runs its effect. Data flow is explicit.

### Layers

A healthy structure often has layers:

```text
Primitive hooks    useToggle, useDebounce, useEventListener, useLocalStorage
      |
Capability hooks   useOnClickOutside, useMediaQuery, useFetch, useInterval
      |
Feature hooks      useSearch, useCart, useAuthForm   (domain specific)
      |
Components         render UI using feature hooks
```

### Composition with context

```jsx
function useCart() {
  const { items, dispatch } = useCartContext();
  const total = useMemo(() => items.reduce((s, i) => s + i.price * i.qty, 0), [items]);
  const add = useCallback((product) => dispatch({ type: "add", product }), [dispatch]);
  const remove = useCallback((id) => dispatch({ type: "remove", id }), [dispatch]);
  return { items, total, add, remove };
}
```

### Hooks that call hooks conditionally via configuration

If you want optional features, add an option and keep the hook calls unconditional:

```jsx
function useForm({ initialValues, persistKey }) {
  const [stored, setStored] = useLocalStorage(persistKey ?? "__unused__", initialValues);
  const [memory, setMemory] = useState(initialValues);
  // Both hooks always run; pick which one to use
  const values = persistKey ? stored : memory;
  const setValues = persistKey ? setStored : setMemory;
  return [values, setValues];
}
```

(When this feels clumsy, split into two hooks or separate components instead of switching internally.)

---

## 14. Passing Arguments and Callbacks

Arguments are **reactive**: when they change, the hook re-runs the relevant effects, just as props do.

```jsx
function useChatRoom({ serverUrl, roomId, onMessage }) {
  // Keep onMessage fresh without making it a reactive dependency of the connection
  const onMessageRef = useRef(onMessage);
  useEffect(() => { onMessageRef.current = onMessage; });

  useEffect(() => {
    const connection = createConnection(serverUrl, roomId);
    connection.on("message", (msg) => onMessageRef.current(msg));
    connection.connect();
    return () => connection.disconnect();
  }, [serverUrl, roomId]);   // reconnect only when the room changes
}

function ChatRoom({ roomId }) {
  const [messages, setMessages] = useState([]);
  useChatRoom({
    serverUrl: "wss://chat.example.com",
    roomId,
    onMessage: (msg) => setMessages((m) => [...m, msg]), // inline function is fine
  });
  return <ul>{messages.map((m) => <li key={m.id}>{m.text}</li>)}</ul>;
}
```

In React 19.2 you can use `useEffectEvent` for the same purpose instead of the ref pattern:

```jsx
import { useEffect, useEffectEvent } from "react";

function useChatRoom({ serverUrl, roomId, onMessage }) {
  const handleMessage = useEffectEvent(onMessage);
  useEffect(() => {
    const connection = createConnection(serverUrl, roomId);
    connection.on("message", handleMessage);
    connection.connect();
    return () => connection.disconnect();
  }, [serverUrl, roomId]);
}
```

### Options objects

Passing an inline options object (`useThing({ a: 1 })`) creates a new reference each render. If the hook uses the object itself as a dependency, effects re-run every render. Either:

1. Destructure options into primitives and depend on those.
2. Hold the object in a ref if it need not be reactive.
3. Document that callers must memoize it.

Option 1 is the friendliest to callers.

```jsx
function useThing(options) {
  const { interval = 1000, immediate = true } = options ?? {};
  useEffect(() => { /* uses interval, immediate */ }, [interval, immediate]);
}
```

---

## 15. Returning Values Tuple vs Object

| Return style | Example | Good when |
| --- | --- | --- |
| Single value | `const width = useWindowWidth()` | One piece of data |
| Tuple (array) | `const [value, setValue] = useLocalStorage(...)` | 2 (maybe 3) values, callers rename freely, mirrors `useState` |
| Object | `const { data, error, isLoading } = useFetch(...)` | Many values, callers pick what they need, order does not matter |
| Function | `const save = useDebouncedCallback(...)` | A single action |
| Nothing | `useEventListener(...)`, `useDocumentTitle(...)` | Pure side effect |

Tuple strengths: easy renaming (`const [theme, setTheme] = ...`), consistent with `useState`. Tuple weakness: positional, hard to extend without breaking callers.

Object strengths: self-documenting, extendable without breaking, only destructure what is needed. Weakness: renaming requires `{ data: user }`.

Rule of thumb: **two items that mimic `useState` use a tuple; everything else uses an object.**

Return stable references: memoize the returned object if it is passed down to memoized children or used in dependency arrays.

```jsx
function useCounter(initial = 0) {
  const [count, setCount] = useState(initial);
  const increment = useCallback(() => setCount((c) => c + 1), []);
  const decrement = useCallback(() => setCount((c) => c - 1), []);
  const reset = useCallback(() => setCount(initial), [initial]);

  // memoized: consumers can pass `counter` to memo children safely
  return useMemo(
    () => ({ count, increment, decrement, reset }),
    [count, increment, decrement, reset]
  );
}
```

---

## 16. Custom Hooks and TypeScript

Use generics so hooks work with any value type and callers keep type safety.

```tsx
import { Dispatch, SetStateAction, useCallback, useEffect, useState } from "react";

function useLocalStorage<T>(
  key: string,
  initialValue: T
): [T, Dispatch<SetStateAction<T>>] {
  const [value, setValue] = useState<T>(() => {
    try {
      const raw = window.localStorage.getItem(key);
      return raw !== null ? (JSON.parse(raw) as T) : initialValue;
    } catch {
      return initialValue;
    }
  });

  useEffect(() => {
    window.localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}

// Inference: [string, Dispatch<SetStateAction<string>>]
const [name, setName] = useLocalStorage("name", "Ada");
// Explicit generic for unions or null
const [user, setUser] = useLocalStorage<User | null>("user", null);
```

### Typing the fetch hook with a discriminated union

```tsx
type FetchState<T> =
  | { status: "idle"; data: null; error: null }
  | { status: "loading"; data: null; error: null }
  | { status: "success"; data: T; error: null }
  | { status: "error"; data: null; error: Error };

function useFetch<T>(url: string | null): FetchState<T> & { refetch: () => void } {
  // implementation as before
  throw new Error("see section 8");
}

const result = useFetch<User[]>("/api/users");
if (result.status === "success") {
  result.data.map((u) => u.name); // data is narrowed to User[]
}
```

### Typing a hook that returns a ref

```tsx
function useOnClickOutside<T extends HTMLElement>(
  ref: React.RefObject<T | null>,
  handler: (e: PointerEvent) => void
) {
  useEffect(() => {
    const listener = (e: PointerEvent) => {
      if (!ref.current || ref.current.contains(e.target as Node)) return;
      handler(e);
    };
    document.addEventListener("pointerdown", listener);
    return () => document.removeEventListener("pointerdown", listener);
  }, [ref, handler]);
}
```

---

## 17. Testing Custom Hooks

Hooks can only run inside a component. Two approaches:

1. **`renderHook`** from React Testing Library (recommended for hooks in isolation).
2. **A tiny test component** that uses the hook and renders its outputs (tests it as a user would).

### renderHook

```jsx
import { act, renderHook } from "@testing-library/react";
import { useToggle } from "./useToggle";

test("toggles value", () => {
  const { result } = renderHook(() => useToggle(false));

  expect(result.current.value).toBe(false);

  act(() => {
    result.current.toggle();
  });

  expect(result.current.value).toBe(true);
});

test("setTrue and setFalse", () => {
  const { result } = renderHook(() => useToggle());
  act(() => result.current.setTrue());
  expect(result.current.value).toBe(true);
  act(() => result.current.setFalse());
  expect(result.current.value).toBe(false);
});
```

Notes:

- `result.current` always holds the **latest** returned value; read it after each `act`.
- State changes must be wrapped in `act(...)` so React flushes updates before assertions.

### Testing with changing arguments: `rerender`

```jsx
test("usePrevious returns the previous value", () => {
  const { result, rerender } = renderHook(({ value }) => usePrevious(value), {
    initialProps: { value: 1 },
  });

  expect(result.current).toBeUndefined();

  rerender({ value: 2 });
  expect(result.current).toBe(1);

  rerender({ value: 3 });
  expect(result.current).toBe(2);
});
```

### Testing timers (useDebounce)

```jsx
import { act, renderHook } from "@testing-library/react";
import { vi } from "vitest"; // or jest

test("useDebounce delays updates", () => {
  vi.useFakeTimers();
  const { result, rerender } = renderHook(({ v }) => useDebounce(v, 300), {
    initialProps: { v: "a" },
  });

  rerender({ v: "ab" });
  expect(result.current).toBe("a");          // not yet

  act(() => { vi.advanceTimersByTime(299); });
  expect(result.current).toBe("a");          // still not

  act(() => { vi.advanceTimersByTime(1); });
  expect(result.current).toBe("ab");         // now updated

  vi.useRealTimers();
});
```

### Testing hooks that need a provider

```jsx
const wrapper = ({ children }) => <AuthProvider>{children}</AuthProvider>;

test("useAuth login", () => {
  const { result } = renderHook(() => useAuth(), { wrapper });
  act(() => result.current.login({ name: "Ada" }));
  expect(result.current.user.name).toBe("Ada");
});

test("useAuth outside a provider throws", () => {
  const spy = vi.spyOn(console, "error").mockImplementation(() => {});
  expect(() => renderHook(() => useAuth())).toThrow(/AuthProvider/);
  spy.mockRestore();
});
```

### Testing fetch hooks

Mock `fetch` (or use MSW), then wait for async state:

```jsx
import { renderHook, waitFor } from "@testing-library/react";

test("useFetch loads data", async () => {
  global.fetch = vi.fn().mockResolvedValue({
    ok: true,
    json: async () => ({ name: "Ada" }),
  });

  const { result } = renderHook(() => useFetch("/api/user"));

  expect(result.current.isLoading).toBe(true);
  await waitFor(() => expect(result.current.data).toEqual({ name: "Ada" }));
  expect(fetch).toHaveBeenCalledWith("/api/user", expect.anything());
});
```

### Testing cleanup

```jsx
test("removes listener on unmount", () => {
  const add = vi.spyOn(window, "addEventListener");
  const remove = vi.spyOn(window, "removeEventListener");
  const { unmount } = renderHook(() => useWindowWidth());
  expect(add).toHaveBeenCalledWith("resize", expect.any(Function));
  unmount();
  expect(remove).toHaveBeenCalledWith("resize", expect.any(Function));
});
```

### What to test

| Aspect | Example |
| --- | --- |
| Initial value | Default and provided initial values |
| Updates | Actions change the returned state |
| Argument changes | `rerender` with new props triggers re-computation |
| Cleanup | Listeners, timers, requests released on unmount |
| Stable identities | Returned functions keep identity across renders |
| Error and edge cases | Corrupt storage, failed requests, missing providers |
| Strict Mode | Wrap in `<StrictMode>` to expose double-invocation problems |

---

## 18. Custom Hooks vs Other Patterns

| Need | Best tool |
| --- | --- |
| Reuse **stateful logic** (state + effects) | Custom hook |
| Reuse **pure computations** | Plain utility function |
| Reuse **UI structure** | Component |
| Share **state** across distant components | Context, store, or lifting state |
| Inject cross-cutting behaviour into many components | Custom hook (previously HOC) |
| Customize rendering by the consumer | Props, children, or render props |
| Server data with caching | TanStack Query, SWR, framework loaders |
| Sync with an external system | Effect (inside a custom hook if reused) |
| Respond to a user event | Event handler, not an effect |

### Do you need an effect at all?

Many "hook ideas" are really derived values or event handlers:

```jsx
// Unnecessary effect: derive during render instead
function useFullName(first, last) {
  const [full, setFull] = useState("");
  useEffect(() => setFull(`${first} ${last}`), [first, last]);  // avoid
  return full;
}

// Better
function useFullName2(first, last) {
  return `${first} ${last}`;    // (and then it probably does not need to be a hook at all)
}
```

If the function uses **no** hooks, make it a normal function.

### React Compiler

With React Compiler enabled, hooks you write are memoized automatically where safe, so manual `useCallback` / `useMemo` inside custom hooks becomes optional. Keep following the Rules of React (pure render, no mutation, no conditional hooks) because the compiler depends on them.

---

## 19. Common Mistakes

### Mistake 1: Forgetting the `use` prefix

```jsx
function toggle() {            // linter will not check hook rules here
  const [v, setV] = useState(false);
}
```

### Mistake 2: Calling a hook conditionally

```jsx
function useThing(enabled) {
  if (enabled) useEffect(() => {}); // WRONG
}

// RIGHT: condition inside
function useThing2(enabled) {
  useEffect(() => {
    if (!enabled) return;
    // ...
  }, [enabled]);
}
```

### Mistake 3: Expecting shared state

Two components calling `useCounter()` do not share a counter. Use context or a store.

### Mistake 4: Missing effect cleanup

```jsx
useEffect(() => {
  window.addEventListener("resize", handler);   // never removed: leak and duplicate handlers
}, []);
```

### Mistake 5: Unstable returned functions

```jsx
function useThing() {
  const [x, setX] = useState(0);
  const reset = () => setX(0);   // new identity each render
  return { x, reset };
}
// Consumers using `reset` in an effect dependency re-run every render.
```

Wrap in `useCallback`.

### Mistake 6: Stale closures

```jsx
function useInterval(cb, delay) {
  useEffect(() => {
    const id = setInterval(cb, delay);      // `cb` captured from the first render
    return () => clearInterval(id);
  }, [delay]);                              // missing `cb`: calls an old callback
}
// Fix: latest-ref pattern or useEffectEvent
```

### Mistake 7: Accessing browser APIs during render on the server

```jsx
const [w] = useState(window.innerWidth);   // ReferenceError during SSR
```

Guard with `typeof window !== "undefined"`, use `useSyncExternalStore` with a server snapshot, or read in an effect.

### Mistake 8: Race conditions in async effects

Not ignoring or aborting stale responses lets an older request overwrite a newer result. Use `AbortController` or an `ignore` flag.

### Mistake 9: Putting JSX in the wrong place

Hooks should manage logic and return data/handlers. If you find yourself returning JSX from a hook, it is probably a component.

### Mistake 10: Over-abstracting

A hook with ten options and flags to cover every conceivable use is harder to understand than two small hooks. Prefer composition and duplication over a wrong abstraction.

### Mistake 11: Wrapping lifecycle semantics

```jsx
function useMount(fn) { useEffect(fn, []); }   // encourages lifecycle thinking and hides dependencies
```

Prefer hooks named by purpose.

### Mistake 12: Not treating Strict Mode seriously

If a hook breaks when its effect runs twice (setup, cleanup, setup), it has a bug that would show up in other real scenarios (for example fast navigation, Offscreen/Activity, or HMR).

---

## 20. Organizing and Sharing Hooks

### File structure

```text
src/
  hooks/
    useToggle.js
    useLocalStorage.js
    useFetch.js
    useDebounce.js
    useMediaQuery.js
    usePrevious.js
    index.js              // re-exports for convenient imports
  features/
    cart/
      useCart.js          // feature hooks live with their feature
      CartProvider.jsx
```

Guidelines:

- One hook per file, named exactly like the hook (`useToggle.js`).
- Keep generic hooks in a shared folder and feature-specific hooks next to the feature.
- Barrel files (`index.js`) are convenient but can hurt tree shaking in some setups; import directly when bundle size matters.
- Add tests next to the hook (`useToggle.test.js`).
- Document the signature and caveats in a short comment or JSDoc.

```jsx
/**
 * Debounces a value.
 * @template T
 * @param {T} value - the rapidly changing value
 * @param {number} [delay=300] - milliseconds of stability required
 * @returns {T} the debounced value
 */
export function useDebounce(value, delay = 300) { /* ... */ }
```

### Use existing libraries when appropriate

Before writing your own, check well-tested collections: `usehooks-ts`, `react-use`, `@uidotdev/usehooks`, `ahooks`, `@mantine/hooks`. Reading their source is also an excellent way to learn edge cases. Copy what you need if adding a dependency feels heavy.

### Versioning and breaking changes

If hooks are shared across projects as a package, treat signatures like public APIs: semantic versioning, changelogs, deprecation periods, and typed exports.

---

## Quick Cheat Sheet

```jsx
function useThing(arg) {
  const [state, setState] = useState(...);
  useEffect(() => { /* sync with outside world */ return cleanup; }, [arg]);
  const action = useCallback(() => { /* ... */ }, []);
  return { state, action };
}
```

| Topic | Remember |
| --- | --- |
| Definition | A function named `useX` that calls other hooks |
| Shares | Logic, not state; each call has its own state |
| Rules | Top level only; only in components or other hooks; no conditions, loops, nested functions, or after early returns |
| Lint | `react-hooks/rules-of-hooks` and `exhaustive-deps` enabled |
| `use` prefix | Required if the function calls hooks; do not use for plain utilities |
| Extract when | Logic is duplicated or tangled; name an intention |
| Return style | Tuple for `useState`-like pairs; object for many values; stable function identities |
| Arguments | Reactive; changing them re-runs effects |
| Callbacks as args | Use latest-ref or `useEffectEvent` so they do not re-trigger effects |
| `useToggle` | Functional updater `setValue(v => !v)`, `useCallback` actions |
| `useLocalStorage` | Lazy init, JSON try/catch, `storage` event for other tabs; prefer `useSyncExternalStore` for SSR and same-tab sync |
| `useFetch` | `AbortController`, ignore `AbortError`, `useReducer` states, stable refetch; prefer TanStack Query for real apps |
| `useDebounce` | `setTimeout` in effect, clear in cleanup; value vs callback variants |
| `useMediaQuery` | `matchMedia` + `useSyncExternalStore`; server snapshot is a guess |
| `usePrevious` | Ref written in effect, read during render |
| Composition | Small hooks combined into feature hooks; data flows through arguments |
| Testing | `renderHook`, `act`, `rerender`, fake timers, `wrapper` for providers |
| Strict Mode | Effects run setup, cleanup, setup in dev; cleanups must be correct |
| Sharing state | Context, store, or lift state up (not the hook alone) |
| React Compiler | Manual memoization optional; rules of React still mandatory |

---

## Practice Questions

**1. What makes a function a custom hook, and what are the two Rules of Hooks?**

<details>
<summary>Answer</summary>

A custom hook is a function whose name starts with `use` and that calls other hooks. The rules: (1) only call hooks at the top level of a component or hook (no conditions, loops, nested functions, or after early returns), and (2) only call hooks from React function components or other custom hooks.

</details>

**2. Two components both call `useCounter()`. Do they share the count? Why or why not?**

<details>
<summary>Answer</summary>

No. Custom hooks share logic, not state. Each call creates its own `useState` slot attached to the calling component instance. To share state, use context, a store, or lift state to a common parent.

</details>

**3. Why does React require hooks to be called in the same order on every render?**

<details>
<summary>Answer</summary>

React stores hook state in an ordered list per component and matches each hook call to its slot by position. If the order changes between renders (for example through a conditional hook), state gets attached to the wrong hook, causing incorrect behaviour or errors. Conditions should go inside the hook, not around it.

</details>

**4. In `useToggle`, why is `setValue((v) => !v)` used instead of `setValue(!value)`?**

<details>
<summary>Answer</summary>

The functional updater reads the latest state without capturing `value` in a closure, so the `toggle` callback has no dependencies and keeps a stable identity across renders. It also avoids stale values when multiple updates are batched.

</details>

**5. What problems does the simple `useState` + `useEffect` version of `useLocalStorage` have, and how does `useSyncExternalStore` help?**

<details>
<summary>Answer</summary>

It crashes during server rendering (`window` undefined), does not sync between components using the same key in one tab (the `storage` event fires only in other tabs), and can cause hydration mismatches. `useSyncExternalStore` takes a `getServerSnapshot` for SSR/hydration, subscribes safely, and supports a custom same-tab notification mechanism so all consumers stay consistent.

</details>

**6. Why does `useFetch` use `AbortController` in the effect cleanup?**

<details>
<summary>Answer</summary>

To cancel the in-flight request when the URL changes or the component unmounts, preventing race conditions where a slow, outdated response overwrites a newer one and avoiding state updates for stale requests. The resulting `AbortError` should be ignored rather than treated as a failure.

</details>

**7. How does `useDebounce` produce a debounced value, and what does the cleanup function do?**

<details>
<summary>Answer</summary>

An effect starts a `setTimeout` that copies the latest `value` into state after `delay` ms. The cleanup clears the timer whenever `value` or `delay` changes (or on unmount), so only a value that has stayed unchanged for the full delay is committed.

</details>

**8. Why is `useMediaQuery` best implemented with `useSyncExternalStore`, and what is a drawback on the server?**

<details>
<summary>Answer</summary>

`matchMedia` is an external, subscribable source; `useSyncExternalStore` reads it synchronously, subscribes to `change` events, avoids tearing in concurrent rendering, and provides a server snapshot for hydration. The drawback is that the server does not know the viewport, so the server snapshot is a guess and the client may re-render after hydration, causing layout shift. CSS media queries are preferable for pure layout.

</details>

**9. How does `usePrevious` return the previous value if it reads a ref during render?**

<details>
<summary>Answer</summary>

The effect that writes `ref.current = value` runs after the render is committed. During the next render, the hook returns `ref.current`, which still holds the value stored after the earlier commit (the old value), before the new effect updates it. Render stays pure because the write occurs in an effect.

</details>

**10. How would you test a hook that depends on timers and one that requires a context provider?**

<details>
<summary>Answer</summary>

Use `renderHook` from React Testing Library. For timers, enable fake timers, trigger updates with `rerender`, advance time inside `act`, and assert on `result.current`. For context, pass a `wrapper` option that renders the provider around the hook, and also test that it throws a helpful error when used outside the provider.

</details>
