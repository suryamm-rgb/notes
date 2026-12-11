# React `useContext` Hook

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [The Problem Context Solves](#1-the-problem-context-solves)
2. [createContext](#2-createcontext)
3. [Providing a Value](#3-providing-a-value)
4. [Consuming with useContext](#4-consuming-with-usecontext)
5. [Default Values](#5-default-values)
6. [Updating Context Values](#6-updating-context-values)
7. [Custom Hook and Provider Component Pattern](#7-custom-hook-and-provider-component-pattern)
8. [Nested Providers and Overriding](#8-nested-providers-and-overriding)
9. [Theme Example](#9-theme-example)
10. [Auth Example](#10-auth-example)
11. [Re-render Costs](#11-re-render-costs)
12. [Splitting Contexts](#12-splitting-contexts)
13. [Context with useReducer](#13-context-with-usereducer)
14. [React 19 Changes and Other Patterns](#14-react-19-changes-and-other-patterns)
15. [When Not to Use Context](#15-when-not-to-use-context)
16. [Testing Components That Use Context](#16-testing-components-that-use-context)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. The Problem Context Solves

Props flow from parent to child. When a deeply nested component needs data from a distant ancestor, you must pass the prop through every component in between. This is called **prop drilling**.

```jsx
function App() {
  const [user, setUser] = useState({ name: "Ada" });
  return <Layout user={user} />;
}
function Layout({ user }) {
  return <Sidebar user={user} />;       // does not use user, just forwards
}
function Sidebar({ user }) {
  return <Profile user={user} />;       // forwards again
}
function Profile({ user }) {
  return <p>{user.name}</p>;            // finally uses it
}
```

Intermediate components become coupled to data they do not care about, and every change to the data shape touches every layer.

**Context** lets a component make some data available to **everything below it in the tree**, without passing props through each level.

```
          <ThemeContext.Provider value="dark">
                       |
           ---------------------------
           |                         |
        <Header />               <Content />
                                      |
                                  <Button />   <-- useContext(ThemeContext) = "dark"
```

Typical use cases: theme, current user, locale/language, router state, feature flags, a shared store, toast notifications.

---

## 2. createContext

```jsx
import { createContext } from "react";

const ThemeContext = createContext("light"); // "light" is the default value
```

- Creates a context object. Call it at **module level**, usually in its own file, not inside components.
- The argument is the **default value**, used only when no matching Provider exists above.
- The returned object has a `Provider` (in React 19 you can render the context itself as the provider, see section 14) and is passed to `useContext`.

```jsx
// theme-context.js
import { createContext } from "react";

export const ThemeContext = createContext("light");
```

The context object itself holds no data; it is an identifier connecting providers and consumers.

You can create as many contexts as you like (theme, auth, locale), each independent.

---

## 3. Providing a Value

Wrap part of the tree with a Provider and give it a `value`.

```jsx
import { ThemeContext } from "./theme-context";

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Page />
    </ThemeContext.Provider>
  );
}
```

All components inside `<Page />` (at any depth) can read `"dark"`.

### Providing state

Providers usually hold state and provide it:

```jsx
function App() {
  const [theme, setTheme] = useState("light");

  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      <Page />
    </ThemeContext.Provider>
  );
}
```

Whenever `App` re-renders and the `value` is a new object, all consumers re-render (see section 11).

### Provider placement

Place the Provider as **low as practical** and as high as necessary:

- App-wide data (theme, auth): at the root.
- Feature data (a checkout wizard): around that feature only, so it is created and discarded with it.

---

## 4. Consuming with useContext

```jsx
import { useContext } from "react";
import { ThemeContext } from "./theme-context";

function Button({ children }) {
  const theme = useContext(ThemeContext); // "dark"
  const className = "btn btn-" + theme;
  return <button className={className}>{children}</button>;
}
```

### How it resolves

React looks **up the tree from the calling component** to find the **closest** matching Provider and returns its `value`. If none exists, it returns the default value from `createContext`.

### Properties

- `useContext` must be called at the top level of a component or custom hook (same Rules of Hooks).
- It reads only from Providers **above** the component. A Provider rendered by the same component does not affect that component's own `useContext` call.

```jsx
function Bad() {
  const theme = useContext(ThemeContext); // reads from ABOVE, not from the Provider below
  return (
    <ThemeContext.Provider value="dark">
      <Child /> {/* Child sees "dark", Bad itself does not */}
    </ThemeContext.Provider>
  );
}
```

- A component that calls `useContext(X)` **re-renders whenever the value of X changes**, even if a parent component is memoized with `React.memo`.
- React 19 adds `use(Context)`, which can also be called conditionally (see section 14).

### Passing data without the hook (legacy)

`<Context.Consumer>` with a render prop exists, but `useContext` is simpler and preferred.

```jsx
<ThemeContext.Consumer>
  {(theme) => <p>{theme}</p>}
</ThemeContext.Consumer>
```

---

## 5. Default Values

```jsx
const CountContext = createContext(0);

function Display() {
  const count = useContext(CountContext);
  return <p>{count}</p>;
}

<Display />; // no Provider above -> renders 0
```

### Why defaults exist

- Allow components to render in isolation (storybook, tests).
- Serve as a fallback for optional context.

### Choosing a default

| Strategy | Example | Effect |
|---|---|---|
| Sensible static default | `createContext("light")` | Works without Provider |
| `null` | `createContext(null)` | Signals "no Provider"; consumer checks it |
| `undefined` | `createContext(undefined)` | Same, often used with a guard hook |
| Default object with no-op functions | `createContext({ user: null, login() {} })` | Safe but silently does nothing |

### The "throw if missing" pattern

Silent defaults hide bugs, like forgetting a Provider. Prefer failing loudly for required context:

```jsx
const AuthContext = createContext(null);

function useAuth() {
  const ctx = useContext(AuthContext);
  if (ctx === null) {
    throw new Error("useAuth must be used within an <AuthProvider>");
  }
  return ctx;
}
```

### Default value is not reactive

The default is **only** used when there is no Provider. It never changes when state changes. It is not a place to put state.

### Explicit `undefined` value

```jsx
<ThemeContext.Provider value={undefined}>
  {/* useContext gives undefined here, NOT the default "light" */}
</ThemeContext.Provider>
```

A Provider with an explicit `value={undefined}` passes `undefined`; the default is not used. Defaults apply only when there is no Provider at all.

### TypeScript

```tsx
type Theme = "light" | "dark";
type ThemeCtx = { theme: Theme; toggle: () => void };

const ThemeContext = createContext<ThemeCtx | null>(null);
```

---

## 6. Updating Context Values

Context itself has no setter. To make data changeable, put **state** in a component above and provide both the value and the way to update it.

```jsx
const CounterContext = createContext(null);

function CounterProvider({ children }) {
  const [count, setCount] = useState(0);

  return (
    <CounterContext.Provider value={{ count, setCount }}>
      {children}
    </CounterContext.Provider>
  );
}

function Increment() {
  const { setCount } = useContext(CounterContext);
  return <button onClick={() => setCount((c) => c + 1)}>+1</button>;
}

function Show() {
  const { count } = useContext(CounterContext);
  return <p>Count: {count}</p>;
}

function App() {
  return (
    <CounterProvider>
      <Show />
      <Increment />
    </CounterProvider>
  );
}
```

### Why `{children}`

The Provider component receives `children` as a prop. When `CounterProvider` state changes, React re-renders `CounterProvider`, but `children` elements are the **same references** created by `App`, so they are not re-rendered unless they consume the context. This is the key optimization for provider components.

```jsx
// Good: children passed in from outside
function CounterProvider({ children }) { /* ... */ }

// Less good: rendering <Page /> inside the provider recreates the element when the provider re-renders
function CounterProvider() {
  const [count, setCount] = useState(0);
  return <Ctx.Provider value={...}><Page /></Ctx.Provider>;
}
```

### Provide stable objects

```jsx
function CounterProvider({ children }) {
  const [count, setCount] = useState(0);

  const increment = useCallback(() => setCount((c) => c + 1), []);

  const value = useMemo(() => ({ count, increment }), [count, increment]);

  return <CounterContext.Provider value={value}>{children}</CounterContext.Provider>;
}
```

Without `useMemo`, a new `{ count, increment }` object is created every time the provider component renders (for any reason, such as a parent re-render), causing all consumers to re-render.

> Tip: with the React Compiler (stable in React 19 era toolchains) many of these memoizations are applied automatically, but understanding them remains important.

---

## 7. Custom Hook and Provider Component Pattern

The standard, tidy way to ship context:

```jsx
// cart-context.jsx
import { createContext, useContext, useMemo, useState, useCallback } from "react";

const CartContext = createContext(null);

export function CartProvider({ children }) {
  const [items, setItems] = useState([]);

  const addItem = useCallback((item) => {
    setItems((prev) => {
      const existing = prev.find((i) => i.id === item.id);
      if (existing) {
        return prev.map((i) => (i.id === item.id ? { ...i, qty: i.qty + 1 } : i));
      }
      return [...prev, { ...item, qty: 1 }];
    });
  }, []);

  const removeItem = useCallback((id) => {
    setItems((prev) => prev.filter((i) => i.id !== id));
  }, []);

  const total = useMemo(
    () => items.reduce((sum, i) => sum + i.price * i.qty, 0),
    [items]
  );

  const value = useMemo(
    () => ({ items, total, addItem, removeItem }),
    [items, total, addItem, removeItem]
  );

  return <CartContext.Provider value={value}>{children}</CartContext.Provider>;
}

export function useCart() {
  const ctx = useContext(CartContext);
  if (!ctx) throw new Error("useCart must be used inside <CartProvider>");
  return ctx;
}
```

```jsx
// usage
function ProductCard({ product }) {
  const { addItem } = useCart();
  return <button onClick={() => addItem(product)}>Add {product.name}</button>;
}

function CartBadge() {
  const { items } = useCart();
  return <span>{items.length}</span>;
}

// main.jsx
createRoot(document.getElementById("root")).render(
  <CartProvider>
    <App />
  </CartProvider>
);
```

### Benefits

- Consumers never import the context object directly, only `useCart`.
- You can change the implementation (switch to a reducer, add persistence) without touching consumers.
- Misuse (missing Provider) is caught with a clear error.
- Easy to mock in tests by wrapping with the Provider.

### File organization

```
src/
  contexts/
    theme-context.jsx    // ThemeProvider + useTheme
    auth-context.jsx     // AuthProvider + useAuth
    cart-context.jsx
```

Export only the Provider and the hook (not the raw context) for a clean public API. Note for Fast Refresh: files that export both components and hooks/non-components may trigger lint warnings (`react-refresh/only-export-components`); this is a dev-experience concern, not a runtime one.

---

## 8. Nested Providers and Overriding

The nearest Provider wins, so you can override context for a subtree.

```jsx
const LevelContext = createContext(1);

function Heading({ children }) {
  const level = useContext(LevelContext);
  const Tag = `h${Math.min(level, 6)}`;
  return <Tag>{children}</Tag>;
}

function Section({ children }) {
  const level = useContext(LevelContext);
  return (
    <section>
      <LevelContext.Provider value={level + 1}>{children}</LevelContext.Provider>
    </section>
  );
}

function Page() {
  return (
    <Section>
      <Heading>Title</Heading>            {/* h2 (level 1 + 1) */}
      <Section>
        <Heading>Subtitle</Heading>       {/* h3 */}
        <Section>
          <Heading>Sub-subtitle</Heading> {/* h4 */}
        </Section>
      </Section>
    </Section>
  );
}
```

Components read context **relative to their position in the tree**, not relative to who rendered them.

### Overriding a theme for one area

```jsx
<ThemeContext.Provider value="light">
  <Page />
  <ThemeContext.Provider value="dark">
    <Footer />   {/* Footer sees "dark" */}
  </ThemeContext.Provider>
</ThemeContext.Provider>
```

### Contexts do not "merge"

An inner Provider **replaces** the value, it does not combine it with outer values. To extend, read the outer one and spread:

```jsx
function ExtendedFlags({ children }) {
  const outer = useContext(FlagsContext);
  const value = useMemo(() => ({ ...outer, betaUI: true }), [outer]);
  return <FlagsContext.Provider value={value}>{children}</FlagsContext.Provider>;
}
```

### Different contexts are independent

Multiple providers can be stacked. A common "provider pyramid":

```jsx
function AppProviders({ children }) {
  return (
    <AuthProvider>
      <ThemeProvider>
        <LocaleProvider>
          <ToastProvider>{children}</ToastProvider>
        </LocaleProvider>
      </ThemeProvider>
    </AuthProvider>
  );
}
```

Order matters when one provider depends on another (for example, `ToastProvider` using `useTheme` must be inside `ThemeProvider`).

---

## 9. Theme Example

A complete, practical theme system with persistence and system preference.

```jsx
// theme-context.jsx
import {
  createContext, useContext, useEffect, useMemo, useState, useCallback,
} from "react";

const ThemeContext = createContext(null);
const STORAGE_KEY = "theme";

function getInitialTheme() {
  const saved = localStorage.getItem(STORAGE_KEY);
  if (saved === "light" || saved === "dark") return saved;
  return window.matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light";
}

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState(getInitialTheme); // lazy initializer runs once

  // Synchronize React state with the DOM and storage (external systems)
  useEffect(() => {
    document.documentElement.dataset.theme = theme;
    localStorage.setItem(STORAGE_KEY, theme);
  }, [theme]);

  const toggle = useCallback(
    () => setTheme((t) => (t === "light" ? "dark" : "light")),
    []
  );

  const value = useMemo(() => ({ theme, toggle }), [theme, toggle]);

  return <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>;
}

export function useTheme() {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error("useTheme must be used within ThemeProvider");
  return ctx;
}
```

```jsx
// ThemeToggle.jsx
function ThemeToggle() {
  const { theme, toggle } = useTheme();
  return (
    <button onClick={toggle} aria-label="Toggle color theme">
      {theme === "dark" ? "Switch to light" : "Switch to dark"}
    </button>
  );
}

// Card.jsx
function Card({ title, children }) {
  const { theme } = useTheme();
  return (
    <div className={`card card--${theme}`}>
      <h3>{title}</h3>
      {children}
    </div>
  );
}
```

```css
/* CSS can react to the data attribute: no React re-render needed for styling */
:root[data-theme="light"] { --bg: #fff; --fg: #111; }
:root[data-theme="dark"]  { --bg: #111; --fg: #eee; }
body { background: var(--bg); color: var(--fg); }
```

### Design note

If theming is purely CSS, you often only need context for the **toggle UI**; most components can style with CSS variables and never subscribe to context, avoiding re-renders when the theme changes.

SSR note: `localStorage` and `window` do not exist on the server. In server-rendered apps, read the theme in a safe way (cookie, inline script before hydration) to avoid hydration mismatch.

---

## 10. Auth Example

```jsx
// auth-context.jsx
import { createContext, useContext, useEffect, useMemo, useReducer, useCallback } from "react";

const AuthContext = createContext(null);

const initialState = { status: "loading", user: null, error: null };

function authReducer(state, action) {
  switch (action.type) {
    case "LOADED":
      return { status: action.user ? "authenticated" : "anonymous", user: action.user, error: null };
    case "LOGIN_SUCCESS":
      return { status: "authenticated", user: action.user, error: null };
    case "LOGIN_FAILURE":
      return { status: "anonymous", user: null, error: action.error };
    case "LOGOUT":
      return { status: "anonymous", user: null, error: null };
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

export function AuthProvider({ children }) {
  const [state, dispatch] = useReducer(authReducer, initialState);

  // On startup, restore the session
  useEffect(() => {
    const controller = new AbortController();
    fetch("/api/me", { signal: controller.signal, credentials: "include" })
      .then((r) => (r.ok ? r.json() : null))
      .then((user) => dispatch({ type: "LOADED", user }))
      .catch((e) => {
        if (e.name !== "AbortError") dispatch({ type: "LOADED", user: null });
      });
    return () => controller.abort();
  }, []);

  const login = useCallback(async (email, password) => {
    try {
      const res = await fetch("/api/login", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        credentials: "include",
        body: JSON.stringify({ email, password }),
      });
      if (!res.ok) throw new Error("Invalid credentials");
      dispatch({ type: "LOGIN_SUCCESS", user: await res.json() });
    } catch (e) {
      dispatch({ type: "LOGIN_FAILURE", error: e.message });
    }
  }, []);

  const logout = useCallback(async () => {
    await fetch("/api/logout", { method: "POST", credentials: "include" });
    dispatch({ type: "LOGOUT" });
  }, []);

  const value = useMemo(() => ({ ...state, login, logout }), [state, login, logout]);

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
}

export function useAuth() {
  const ctx = useContext(AuthContext);
  if (!ctx) throw new Error("useAuth must be used within AuthProvider");
  return ctx;
}
```

### Using it: protected routes and UI

```jsx
function RequireAuth({ children }) {
  const { status } = useAuth();

  if (status === "loading") return <p>Checking session...</p>;
  if (status === "anonymous") return <LoginPage />;
  return children;
}

function Navbar() {
  const { user, logout } = useAuth();
  return user ? (
    <nav>
      Hello {user.name} <button onClick={logout}>Log out</button>
    </nav>
  ) : (
    <nav>Welcome, guest</nav>
  );
}

function App() {
  return (
    <AuthProvider>
      <Navbar />
      <RequireAuth>
        <Dashboard />
      </RequireAuth>
    </AuthProvider>
  );
}
```

### Security reminders

Context is client-side state. Hiding UI based on `user.role` is only for user experience; **always enforce authorization on the server**. Do not put secrets (tokens in JS-readable storage) in context casually; prefer HttpOnly cookies.

---

## 11. Re-render Costs

### The rule

> When the `value` of a Provider changes (compared with `Object.is`), **every component that calls `useContext` for that context re-renders**, regardless of which part of the value it actually uses.

```jsx
function App() {
  const [count, setCount] = useState(0);
  const [theme, setTheme] = useState("light");

  // New object every render -> all consumers re-render, whichever field changed
  return (
    <AppContext.Provider value={{ count, theme }}>
      <Counter />        {/* uses count only */}
      <ThemeLabel />     {/* uses theme only, still re-renders when count changes */}
    </AppContext.Provider>
  );
}
```

### What triggers re-render and what does not

| Situation | Consumers re-render? |
|---|---|
| Provider's parent re-renders, `value` is a **new object** | Yes |
| Provider's parent re-renders, `value` is the **same reference** (memoized) | No |
| `value` is a primitive that did not change | No |
| A component between Provider and consumer re-renders | Only if it re-renders its consumer child (memo can stop that; context change still reaches the consumer) |
| `value` changes | All consumers re-render, even those under `React.memo` |

### Memoize to avoid accidental re-renders

```jsx
const value = useMemo(() => ({ count, theme }), [count, theme]);
```

This prevents re-renders when the Provider re-renders for **unrelated reasons**. It does **not** prevent re-renders when `count` or `theme` actually change.

### `React.memo` and context

`React.memo` skips re-renders caused by a parent's re-render, but **context updates bypass it** for components that consume that context.

```jsx
const Heavy = React.memo(function Heavy() {
  const theme = useContext(ThemeContext); // re-renders on theme change anyway
  return <ExpensiveTree theme={theme} />;
});
```

### No selector support

`useContext` cannot subscribe to a slice of the value. You cannot say "only re-render me if `count` changes". Options:

1. **Split** the context (section 12).
2. Pass the slice down as a prop to a memoized component:

```jsx
function Parent() {
  const { theme } = useContext(AppContext);       // Parent re-renders on any change
  return <ThemedList theme={theme} />;            // memo stops further propagation if theme is the same
}
const ThemedList = React.memo(function ThemedList({ theme }) { /* ... */ });
```

3. Use a store with selectors (Zustand, Redux, Jotai) or `useSyncExternalStore` for fine-grained subscriptions.

### High-frequency updates

Do not put values that update many times per second (mouse position, scroll, animation, typed input in a huge form) in a broad context. Every consumer re-renders each time.

### Measure before optimizing

Context re-renders are usually cheap. Use the React DevTools Profiler ("Highlight updates", flamegraph) to find real problems before adding complexity.

---

## 12. Splitting Contexts

### 12.1 Split by domain

Separate unrelated data so each consumer subscribes only to what it needs.

```jsx
// Instead of a single AppContext with { user, theme, locale, cart }
<AuthProvider>
  <ThemeProvider>
    <LocaleProvider>
      <CartProvider>{children}</CartProvider>
    </LocaleProvider>
  </ThemeProvider>
</AuthProvider>
```

### 12.2 Split state from actions (dispatch)

State changes often; setters/dispatch **never change identity**. Components that only trigger updates should not re-render when the state changes.

```jsx
const CountStateContext = createContext(null);
const CountActionsContext = createContext(null);

function CountProvider({ children }) {
  const [count, setCount] = useState(0);

  // actions object is stable: created once
  const actions = useMemo(
    () => ({
      increment: () => setCount((c) => c + 1),
      decrement: () => setCount((c) => c - 1),
      reset: () => setCount(0),
    }),
    []
  );

  return (
    <CountActionsContext.Provider value={actions}>
      <CountStateContext.Provider value={count}>
        {children}
      </CountStateContext.Provider>
    </CountActionsContext.Provider>
  );
}

export const useCount = () => useContext(CountStateContext);
export const useCountActions = () => useContext(CountActionsContext);

// This button never re-renders when count changes
const IncrementButton = React.memo(function IncrementButton() {
  const { increment } = useCountActions();
  console.log("IncrementButton render");
  return <button onClick={increment}>+</button>;
});

function Display() {
  const count = useCount();
  return <p>{count}</p>;
}
```

`React.memo` is used so the button is skipped when its parent re-renders; without `memo`, it would re-render with its parent anyway. The key point is that **context updates** do not reach it.

### 12.3 Split by update frequency

Fast-changing and slow-changing data live in different contexts (for example `UserContext` rarely changes, `NotificationsContext` changes often).

### 12.4 Split by consumer: wrapper components

Create a narrow context at the point where the data is needed:

```jsx
function ProductPage({ product }) {
  return (
    <ProductContext.Provider value={product}>
      <Gallery />
      <Details />
      <Reviews />
    </ProductContext.Provider>
  );
}
```

Local contexts avoid global re-renders and keep data scoped.

### Trade-offs

More contexts means more providers (pyramid), more files and more naming. Split when you measure a problem or when domains are clearly independent, not by default.

---

## 13. Context with useReducer

`useReducer` (see the `useReducer` notes) organizes complex state transitions. Combined with context it forms a lightweight global store without extra libraries.

### Full example: todo store

```jsx
// todos-context.jsx
import { createContext, useContext, useReducer, useMemo } from "react";

const TodosStateContext = createContext(null);
const TodosDispatchContext = createContext(null);

function todosReducer(todos, action) {
  switch (action.type) {
    case "added":
      return [...todos, { id: action.id, text: action.text, done: false }];
    case "toggled":
      return todos.map((t) => (t.id === action.id ? { ...t, done: !t.done } : t));
    case "deleted":
      return todos.filter((t) => t.id !== action.id);
    case "cleared_completed":
      return todos.filter((t) => !t.done);
    default:
      throw new Error("Unknown action: " + action.type);
  }
}

export function TodosProvider({ children, initialTodos = [] }) {
  const [todos, dispatch] = useReducer(todosReducer, initialTodos);

  return (
    <TodosStateContext.Provider value={todos}>
      <TodosDispatchContext.Provider value={dispatch}>
        {children}
      </TodosDispatchContext.Provider>
    </TodosStateContext.Provider>
  );
}

export function useTodos() {
  const ctx = useContext(TodosStateContext);
  if (ctx === null) throw new Error("useTodos must be used within TodosProvider");
  return ctx;
}

export function useTodosDispatch() {
  const ctx = useContext(TodosDispatchContext);
  if (ctx === null) throw new Error("useTodosDispatch must be used within TodosProvider");
  return ctx;
}
```

```jsx
// components
let nextId = 1;

function AddTodo() {
  const [text, setText] = useState("");
  const dispatch = useTodosDispatch(); // does not re-render when todos change

  function handleSubmit(e) {
    e.preventDefault();
    if (!text.trim()) return;
    dispatch({ type: "added", id: nextId++, text });
    setText("");
  }

  return (
    <form onSubmit={handleSubmit}>
      <input value={text} onChange={(e) => setText(e.target.value)} />
      <button>Add</button>
    </form>
  );
}

function TodoList() {
  const todos = useTodos();
  const dispatch = useTodosDispatch();

  return (
    <ul>
      {todos.map((t) => (
        <li key={t.id}>
          <label style={{ textDecoration: t.done ? "line-through" : "none" }}>
            <input
              type="checkbox"
              checked={t.done}
              onChange={() => dispatch({ type: "toggled", id: t.id })}
            />
            {t.text}
          </label>
          <button onClick={() => dispatch({ type: "deleted", id: t.id })}>x</button>
        </li>
      ))}
    </ul>
  );
}

function App() {
  return (
    <TodosProvider>
      <AddTodo />
      <TodoList />
    </TodosProvider>
  );
}
```

### Why two contexts?

`dispatch` identity is stable for the component lifetime. Putting it in its own context means components that only dispatch never re-render on state changes, and the reducer logic stays in one place.

### Single-context variant (simpler)

```jsx
const value = useMemo(() => ({ todos, dispatch }), [todos]);
// dispatch is stable, so deps are effectively [todos]
```

Fine for small apps; consumers re-render on every state change.

### Benefits of this combo

- Business logic is centralized and testable (pure reducer).
- No prop drilling for state or setters.
- Easy to extend with new actions.
- Easy to replace with a library later if scale demands it.

---

## 14. React 19 Changes and Other Patterns

### 14.1 `<Context>` as a provider (React 19)

```jsx
const ThemeContext = createContext("light");

function App({ children }) {
  return <ThemeContext value="dark">{children}</ThemeContext>;
}
```

`<ThemeContext.Provider>` still works in 19 and will be deprecated later. A codemod will be provided.

### 14.2 The `use` API

`use(Context)` reads context like `useContext`, but can be called **conditionally** and inside loops (after early returns).

```jsx
import { use } from "react";

function Heading({ children, showTheme }) {
  if (!showTheme) return <h1>{children}</h1>; // early return before reading context is allowed

  const theme = use(ThemeContext);            // conditional call: not possible with useContext
  return <h1 className={theme}>{children}</h1>;
}
```

Both subscribe to context in the same way, so re-render behaviour is identical.

### 14.3 Context in Server Components

Context (and `useContext`) works only in **Client Components**. Server Components cannot create or consume context. Put Providers in a file marked with `"use client"` and render them from the server layout:

```jsx
// providers.jsx
"use client";
export function Providers({ children }) {
  return <ThemeProvider><AuthProvider>{children}</AuthProvider></ThemeProvider>;
}

// layout.jsx (Server Component)
import { Providers } from "./providers";
export default function Layout({ children }) {
  return <html><body><Providers>{children}</Providers></body></html>;
}
```

`children` passed through the client Provider can still be Server Components.

### 14.4 Context for dependency injection

```jsx
const ApiClientContext = createContext(defaultApiClient);

function useApi() {
  return useContext(ApiClientContext);
}

// Tests or Storybook inject a mock
<ApiClientContext.Provider value={mockApiClient}>
  <UserList />
</ApiClientContext.Provider>
```

### 14.5 Context-bound compound components

```jsx
const TabsContext = createContext(null);

function Tabs({ defaultValue, children }) {
  const [active, setActive] = useState(defaultValue);
  const value = useMemo(() => ({ active, setActive }), [active]);
  return <TabsContext.Provider value={value}><div>{children}</div></TabsContext.Provider>;
}

function Tab({ value, children }) {
  const { active, setActive } = useContext(TabsContext);
  return (
    <button aria-selected={active === value} onClick={() => setActive(value)}>
      {children}
    </button>
  );
}

function TabPanel({ value, children }) {
  const { active } = useContext(TabsContext);
  return active === value ? <div role="tabpanel">{children}</div> : null;
}

Tabs.Tab = Tab;
Tabs.Panel = TabPanel;

// Usage
<Tabs defaultValue="a">
  <Tabs.Tab value="a">A</Tabs.Tab>
  <Tabs.Tab value="b">B</Tabs.Tab>
  <Tabs.Panel value="a">Panel A</Tabs.Panel>
  <Tabs.Panel value="b">Panel B</Tabs.Panel>
</Tabs>
```

This is how many component libraries (menus, accordions, form fields) share implicit state between parts.

### 14.6 Debugging

Give contexts display names so DevTools show something useful:

```jsx
ThemeContext.displayName = "ThemeContext";
```

---

## 15. When Not to Use Context

Context is convenient but often overused.

| Situation | Better option |
|---|---|
| Passing props through 1 to 2 layers | Just pass props |
| Avoiding drilling by restructuring | Pass JSX as `children` or a slot prop (composition) |
| Server data (fetching, caching, refetching) | TanStack Query, SWR, framework loaders |
| Large, frequently changing global state with selectors | Zustand, Redux Toolkit, Jotai |
| Form state | A form library or local state |
| Data that only matters to one component tree branch | Local state lifted to the nearest common parent |
| Values needed outside React | A module-level store with `useSyncExternalStore` |

### Composition instead of context

```jsx
// Drilling a user to Avatar through Layout and Sidebar
<Layout user={user} />

// Compose: build the leaf in the parent and pass it down
function App() {
  const user = useCurrentUser();
  return <Layout avatar={<Avatar user={user} />} />;
}
function Layout({ avatar }) {
  return <Sidebar avatar={avatar} />;
}
```

The intermediates still pass something along but know nothing about `user`, and data flow remains explicit. Start with props and composition; reach for context when the drilling is real, deep and annoying.

### Signs you should consider something else

- The Provider `value` changes very often and many components consume it.
- You are re-implementing selectors, middleware, devtools or persistence by hand.
- Several reducers, contexts and async flows are tangled together.

---

## 16. Testing Components That Use Context

Wrap the component under test with a Provider (or your real Provider).

```jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

function renderWithTheme(ui, { theme = "light" } = {}) {
  return render(
    <ThemeContext.Provider value={{ theme, toggle: vi.fn() }}>{ui}</ThemeContext.Provider>
  );
}

test("renders the dark class", () => {
  renderWithTheme(<Card title="Hi" />, { theme: "dark" });
  expect(screen.getByRole("heading", { name: "Hi" }).parentElement).toHaveClass("card--dark");
});

test("toggle changes theme using the real provider", async () => {
  render(
    <ThemeProvider>
      <ThemeToggle />
    </ThemeProvider>
  );
  await userEvent.click(screen.getByRole("button", { name: /toggle color theme/i }));
  expect(document.documentElement.dataset.theme).toBe("dark");
});

test("throws outside provider", () => {
  const spy = vi.spyOn(console, "error").mockImplementation(() => {});
  expect(() => render(<ThemeToggle />)).toThrow(/ThemeProvider/);
  spy.mockRestore();
});
```

Export the raw context only if you need to inject mock values in tests, or accept an `initial...` prop in the Provider for seeding state.

---

## Quick Cheat Sheet

```text
CREATE        const Ctx = createContext(defaultValue)      module level
PROVIDE       <Ctx.Provider value={v}>...</Ctx.Provider>   React 19: <Ctx value={v}>
CONSUME       const v = useContext(Ctx)                    React 19 also: use(Ctx)

RESOLUTION
  nearest Provider above wins; no Provider -> default value
  inner Provider replaces (does not merge) outer value

RE-RENDERS
  value changes (Object.is) -> every consumer re-renders (even under React.memo)
  no selectors -> split contexts or use a store library
  memoize object values with useMemo; functions with useCallback
  pass {children} into Provider components

PATTERNS
  Provider component + useX hook that throws if missing
  split state context and dispatch/actions context
  context + useReducer for app-level state
  local contexts for feature subtrees, compound components

AVOID
  broad contexts with fast-changing values
  using context for server cache (use a data library)
  creating contexts inside components
```

---

## Practice Questions

**1. What problem does context solve, and what is prop drilling?**

<details>
<summary>Answer</summary>

Prop drilling is passing a prop through many intermediate components that do not use it, just to reach a deeply nested consumer. Context lets an ancestor make a value available to any descendant, which reads it with `useContext` without intermediate components handling it.

</details>

**2. When is the default value passed to `createContext` used?**

<details>
<summary>Answer</summary>

Only when a component calls `useContext` and there is no matching Provider above it in the tree. A Provider with `value={undefined}` still provides `undefined`; the default is not used then. The default is never updated by state.

</details>

**3. How does `useContext` decide which value to return?**

<details>
<summary>Answer</summary>

It searches upward from the calling component for the nearest Provider of that same context object and returns its `value`. Providers rendered by the component itself (below it) do not count.

</details>

**4. Why does this cause every consumer to re-render whenever `App` renders, and how do you fix it?**

```jsx
function App() {
  const [user, setUser] = useState(null);
  return <UserContext.Provider value={{ user, setUser }}>...</UserContext.Provider>;
}
```

<details>
<summary>Answer</summary>

A new object literal is created on every render, so `Object.is` sees a changed value. Memoize it: `const value = useMemo(() => ({ user, setUser }), [user]);` (`setUser` is stable). Also keep `App`'s children passed as `children` so they are not recreated.

</details>

**5. Does `React.memo` prevent a context consumer from re-rendering when the context value changes?**

<details>
<summary>Answer</summary>

No. `React.memo` only compares props. A component that calls `useContext` re-renders whenever the context value changes, regardless of memoization.

</details>

**6. How can you stop components that only need to dispatch updates from re-rendering on state changes?**

<details>
<summary>Answer</summary>

Split the context into a state context and a dispatch (or actions) context. Dispatch and memoized actions have stable identity, so components that only use the actions context are not notified when state changes.

</details>

**7. Write the custom hook pattern that gives a clear error when the Provider is missing.**

<details>
<summary>Answer</summary>

```jsx
const AuthContext = createContext(null);

function useAuth() {
  const ctx = useContext(AuthContext);
  if (ctx === null) throw new Error("useAuth must be used within <AuthProvider>");
  return ctx;
}
```

</details>

**8. How do nested Providers of the same context behave?**

<details>
<summary>Answer</summary>

The nearest Provider above a consumer determines its value. An inner Provider overrides the outer one for its subtree; values are not merged. To extend an outer value, read it with `useContext` in a wrapper and provide a combined object.

</details>

**9. How do you read context conditionally in React 19, and what does the Provider syntax look like?**

<details>
<summary>Answer</summary>

Use the `use` API: `const theme = use(ThemeContext)` can be called after an early return or inside conditions. In React 19 you can also render `<ThemeContext value={...}>` directly instead of `<ThemeContext.Provider value={...}>`.

</details>

**10. Give two cases where context is not the best tool, with alternatives.**

<details>
<summary>Answer</summary>

(a) Server data caching and syncing: use TanStack Query, SWR or framework loaders. (b) Large, frequently changing global state needing selectors and devtools: use Zustand, Redux Toolkit or Jotai (or `useSyncExternalStore`). Also: for shallow drilling, plain props or component composition (passing JSX as `children`) is simpler.

</details>
