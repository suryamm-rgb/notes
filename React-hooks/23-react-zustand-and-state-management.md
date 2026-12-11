# React Zustand and State Management

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Counts as State](#1-what-counts-as-state)
2. [The Four Kinds of State](#2-the-four-kinds-of-state)
3. [Local State First](#3-local-state-first)
4. [Lifting State Up and Composition](#4-lifting-state-up-and-composition)
5. [Context for Shared Values](#5-context-for-shared-values)
6. [The Limits of Context](#6-the-limits-of-context)
7. [Choosing the Right Tool](#7-choosing-the-right-tool)
8. [Zustand Basics](#8-zustand-basics)
9. [Selectors and Re-render Control](#9-selectors-and-re-render-control)
10. [Updating State and Async Actions](#10-updating-state-and-async-actions)
11. [Zustand Outside React](#11-zustand-outside-react)
12. [Middleware: devtools, persist, immer](#12-middleware-devtools-persist-immer)
13. [Slices Pattern for Large Stores](#13-slices-pattern-for-large-stores)
14. [Zustand with TypeScript](#14-zustand-with-typescript)
15. [Zustand with Server State](#15-zustand-with-server-state)
16. [Testing Zustand Stores](#16-testing-zustand-stores)
17. [Jotai Overview](#17-jotai-overview)
18. [Other Options at a Glance](#18-other-options-at-a-glance)
19. [State Management Patterns](#19-state-management-patterns)
20. [Common Mistakes](#20-common-mistakes)
21. [Quick Cheat Sheet](#quick-cheat-sheet)
22. [Practice Questions](#practice-questions)

---

## 1. What Counts as State

State is any data that **changes over time and affects what the UI shows**. If it never changes, it is a constant. If it can be computed from other data, it is not state, it is **derived data**.

Before adding any state, ask three questions:

1. Does it change? If not, use a constant.
2. Can it be computed from props or other state? If yes, compute it during render.
3. Is it needed to render? If not (for example a timer id), use a `ref`.

```jsx
// Anti-pattern: derived value stored as state
const [items, setItems] = useState([]);
const [count, setCount] = useState(0); // must be kept in sync manually: bug magnet

// Better: derive it
const count2 = items.length;
```

Most state management trouble comes from **too much state** or state stored **in the wrong place**, not from a lack of libraries.

---

## 2. The Four Kinds of State

Different kinds of state have different best tools.

| Kind | Examples | Typical tool |
| --- | --- | --- |
| **Local UI state** | Input text, open dropdown, selected tab, hover | `useState`, `useReducer` |
| **Shared UI state** | Sidebar open, theme, current modal, toasts | Lifting up, Context, or a global store |
| **Server state** | Users, products, orders fetched from an API | TanStack Query, RTK Query, SWR |
| **URL state** | Page number, filters, search term, selected item id | Router (`useSearchParams`, route params) |
| **Form state** | Field values, validation, touched, submitting | React Hook Form, Formik, or `useState` |

Why URL state matters: putting filters and pagination in the URL makes pages **shareable, bookmarkable and back-button friendly**, and removes a whole category of "store sync" bugs.

```jsx
import { useSearchParams } from "react-router-dom";

function Products() {
  const [params, setParams] = useSearchParams();
  const category = params.get("category") ?? "all";
  const page = Number(params.get("page") ?? 1);

  return (
    <select
      value={category}
      onChange={(e) => setParams({ category: e.target.value, page: "1" })}
    >
      <option value="all">All</option>
      <option value="books">Books</option>
    </select>
  );
}
```

Pushing server data into a global store (Redux or Zustand) is the most common architectural mistake. Server state is a **cache** of someone else's data, and it needs invalidation, refetching and de-duplication. See note 21.

---

## 3. Local State First

Start every piece of state as local. Move it up or out only when you feel real pain.

```jsx
function SearchBox() {
  const [query, setQuery] = useState(""); // only this component cares
  return <input value={query} onChange={(e) => setQuery(e.target.value)} />;
}
```

When the next state depends on several related values or complex transitions, use `useReducer`:

```jsx
const initial = { status: "idle", data: null, error: null };

function reducer(state, action) {
  switch (action.type) {
    case "start":
      return { status: "loading", data: null, error: null };
    case "success":
      return { status: "success", data: action.data, error: null };
    case "failure":
      return { status: "error", data: null, error: action.error };
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

const [state, dispatch] = useReducer(reducer, initial);
```

`useReducer` makes impossible states impossible (you cannot be `loading` and `error` at once), gathers transitions in one place and is easy to test.

Colocation principle: **keep state as close as possible to where it is used.** State placed too high causes unnecessary re-renders and makes components harder to reuse.

---

## 4. Lifting State Up and Composition

When two siblings need the same state, move it to their closest common parent and pass it down.

```jsx
function Parent() {
  const [selectedId, setSelectedId] = useState(null);
  return (
    <>
      <List selectedId={selectedId} onSelect={setSelectedId} />
      <Details id={selectedId} />
    </>
  );
}
```

If the props pass through many layers that do not use them (**prop drilling**), try **composition** before Context. Passing components as `children` or props avoids threading data through the middle.

```jsx
// Instead of passing `user` through Layout -> Header -> Avatar
function Page({ user }) {
  return (
    <Layout header={<Header avatar={<Avatar user={user} />} />}>
      <Content />
    </Layout>
  );
}
// Layout and Header never see `user`; they only render slots
```

Moving state down or restructuring with `children` is cheaper and simpler than adding a global store.

---

## 5. Context for Shared Values

Context lets any descendant read a value without passing props through each level. It is a **dependency injection** mechanism, ideal for values that rarely change: theme, locale, current user, feature flags.

```jsx
import { createContext, useContext, useMemo, useState } from "react";

const ThemeContext = createContext(null);

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");

  // Memoise the value so consumers do not re-render when the provider re-renders for unrelated reasons
  const value = useMemo(
    () => ({ theme, toggle: () => setTheme((t) => (t === "light" ? "dark" : "light")) }),
    [theme]
  );

  return <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>;
}

export function useTheme() {
  const ctx = useContext(ThemeContext);
  if (ctx === null) throw new Error("useTheme must be used inside <ThemeProvider>");
  return ctx;
}
```

```jsx
function ThemeButton() {
  const { theme, toggle } = useTheme();
  return <button onClick={toggle}>Theme: {theme}</button>;
}
```

Always wrap `useContext` in a custom hook that throws a helpful error when the provider is missing.

Context with `useReducer` gives a mini store:

```jsx
const CartStateContext = createContext(null);
const CartDispatchContext = createContext(null);

export function CartProvider({ children }) {
  const [state, dispatch] = useReducer(cartReducer, { items: [] });
  return (
    <CartStateContext.Provider value={state}>
      <CartDispatchContext.Provider value={dispatch}>{children}</CartDispatchContext.Provider>
    </CartStateContext.Provider>
  );
}
// Splitting state and dispatch means components that only dispatch never re-render on state changes
```

---

## 6. The Limits of Context

**Every component that calls `useContext(X)` re-renders whenever the value of X changes**, even if it only uses a small part of that value. There is no selector mechanism.

```jsx
const AppContext = createContext(null);
// value = { user, theme, cart, notifications }
// A change in notifications re-renders every consumer, including those that only read theme
```

Mitigations:

- **Split contexts** by update frequency and concern (`ThemeContext`, `AuthContext`, `CartContext`).
- **Memoise the value** with `useMemo` and callbacks with `useCallback`.
- Separate **state** and **dispatch** contexts.
- Put frequently changing values (mouse position, timers, form input) elsewhere.
- Use `React.memo` on expensive children.

Context also does not give you devtools, middleware, persistence or an easy way to read or write state outside components. When these needs appear, a store library is the next step.

---

## 7. Choosing the Right Tool

A practical decision path:

```text
Is the data from a server?
  Yes -> TanStack Query / RTK Query / SWR            (server state)
  No  -> Should it live in the URL (shareable, filterable)?
           Yes -> Router search params / route params
           No  -> Used by one component?
                    Yes -> useState / useReducer
                    No  -> Used by a small subtree (parent + children)?
                             Yes -> Lift state up (+ composition)
                             No  -> Changes rarely (theme, auth, locale)?
                                      Yes -> Context
                                      No  -> Global store (Zustand, Jotai, Redux Toolkit)
```

Comparison of the global options:

| | Context | Zustand | Jotai | Redux Toolkit |
| --- | --- | --- | --- | --- |
| Boilerplate | Medium | Very low | Very low | Medium to high |
| Provider needed | Yes | No | Optional | Yes |
| Selective re-renders | No | Yes (selectors) | Yes (atoms) | Yes (selectors) |
| Access outside React | No | Yes | Yes (via store) | Yes |
| Devtools | No | Redux DevTools via middleware | Devtools package | Excellent |
| Mental model | Dependency injection | One store, selectors | Many small atoms | Events and reducers |
| Best for | Theme, auth, config | Medium app-wide UI state | Fine-grained derived state | Large teams, complex logic |

Rules of thumb:

- Reach for **Zustand** when you want global state with the least ceremony.
- Reach for **Jotai** when state is naturally many small independent pieces with dependencies between them.
- Reach for **Redux Toolkit** when you need strict conventions, rich tooling and complex flows (note 22).
- Do not use any of them for server data; that is TanStack Query's job.

---

## 8. Zustand Basics

Zustand ("state" in German) is a small, fast store with a hook-based API. No providers, no reducers, no action types.

```bash
npm install zustand
```

Create a store with `create`. The callback receives `set` (to update) and `get` (to read current state) and returns the initial state together with actions.

```js
// stores/useCounterStore.js
import { create } from "zustand";

export const useCounterStore = create((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
  reset: () => set({ count: 0 }),
}));
```

Use it as a hook in any component. No `<Provider>` required.

```jsx
import { useCounterStore } from "./stores/useCounterStore";

function Counter() {
  const count = useCounterStore((state) => state.count);
  const increment = useCounterStore((state) => state.increment);

  return <button onClick={increment}>Clicked {count} times</button>;
}

function ResetButton() {
  const reset = useCounterStore((state) => state.reset);
  return <button onClick={reset}>Reset</button>; // does not re-render when count changes
}
```

Key behaviours:

- `set` **merges** the partial object into the state (shallow merge). You do not spread the old state.
- `set((state) => ...)` gives you the latest state, use it when the new value depends on the old.
- `set(newState, true)` as a second argument **replaces** the whole state instead of merging.
- Actions live in the store beside the data. They are stable functions, so selecting them never triggers a re-render.

```js
set({ count: 5 });               // merge
set((s) => ({ count: s.count + 1 })); // functional update
set({ count: 0 }, true);         // replace (removes the action functions too, so be careful)
```

---

## 9. Selectors and Re-render Control

A component re-renders when **the value its selector returns changes** (compared with `Object.is`). Selecting the whole store re-renders on any change.

```jsx
// Bad: subscribes to everything
const store = useCounterStore();

// Good: subscribes to one value
const count = useCounterStore((s) => s.count);
```

### Selecting multiple values

Returning a new object from a selector creates a new reference every time. In Zustand v5 this causes an infinite loop error or continuous re-renders. Options:

```jsx
// 1. Select individually (simple, recommended)
const name = useUserStore((s) => s.name);
const email = useUserStore((s) => s.email);

// 2. useShallow compares the returned object's top-level fields
import { useShallow } from "zustand/react/shallow";

const { name, email } = useUserStore(
  useShallow((s) => ({ name: s.name, email: s.email }))
);

// 3. Array form
const [a, b] = useUserStore(useShallow((s) => [s.a, s.b]));
```

### Derived values in selectors

```jsx
const total = useCartStore((s) => s.items.reduce((sum, i) => sum + i.price * i.qty, 0));
// Returns a number: only re-renders when the total changes

const expensive = useCartStore((s) => s.items.filter((i) => i.price > 100));
// Returns a new array each time: must wrap with useShallow, or compute in the component with useMemo
```

### Parameterised selectors

```jsx
const todo = useTodoStore((s) => s.todos.find((t) => t.id === id)); // returns an existing object reference: fine
```

Export small custom hooks per slice of state to keep component code tidy and the store implementation private:

```js
export const useCount = () => useCounterStore((s) => s.count);
export const useCounterActions = () => useCounterStore((s) => s.actions); // keep actions grouped in an object
```

Grouping actions under one `actions` key is a popular pattern, because the `actions` object never changes and you can read all of them without extra renders.

---

## 10. Updating State and Async Actions

### Immutable updates

Zustand does not use Immer by default. Update nested state immutably:

```js
export const useTodoStore = create((set) => ({
  todos: [],
  addTodo: (text) =>
    set((s) => ({ todos: [...s.todos, { id: crypto.randomUUID(), text, done: false }] })),
  toggleTodo: (id) =>
    set((s) => ({
      todos: s.todos.map((t) => (t.id === id ? { ...t, done: !t.done } : t)),
    })),
  removeTodo: (id) => set((s) => ({ todos: s.todos.filter((t) => t.id !== id) })),
  clearDone: () => set((s) => ({ todos: s.todos.filter((t) => !t.done) })),
}));
```

Nested objects need nested spreads (or the immer middleware, see section 12):

```js
updateAddress: (city) =>
  set((s) => ({ user: { ...s.user, address: { ...s.user.address, city } } })),
```

### Async actions

Actions can simply be async. No thunks or special middleware.

```js
export const useUserStore = create((set, get) => ({
  user: null,
  status: "idle", // "idle" | "loading" | "success" | "error"
  error: null,

  login: async (credentials) => {
    if (get().status === "loading") return; // guard against double submit using get()
    set({ status: "loading", error: null });
    try {
      const res = await fetch("/api/login", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(credentials),
      });
      if (!res.ok) throw new Error("Invalid credentials");
      const user = await res.json();
      set({ user, status: "success" });
    } catch (err) {
      set({ error: err.message, status: "error" });
    }
  },

  logout: () => set({ user: null, status: "idle" }),
}));
```

Use `get()` to read current state inside actions without subscribing. This is fine for session-like data (the logged-in user). For lists fetched from the API use TanStack Query instead (section 15).

---

## 11. Zustand Outside React

A Zustand store is a plain JavaScript object. You can read and write it from anywhere: utilities, interceptors, event listeners, tests.

```js
// Read
const { count } = useCounterStore.getState();

// Write (calling an action or using setState)
useCounterStore.getState().increment();
useCounterStore.setState({ count: 10 });

// Subscribe to changes
const unsubscribe = useCounterStore.subscribe((state, prevState) => {
  console.log("count changed", prevState.count, "->", state.count);
});
unsubscribe();
```

Typical use: an axios interceptor needing the auth token.

```js
api.interceptors.request.use((config) => {
  const token = useAuthStore.getState().token; // no hooks needed outside React
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});
```

Do not call `useCounterStore()` (the hook) outside a component. Use `.getState()`.

Subscribing to a specific part of state: wrap with `subscribeWithSelector`:

```js
import { subscribeWithSelector } from "zustand/middleware";

const useStore = create(subscribeWithSelector((set) => ({ count: 0, name: "" })));

useStore.subscribe(
  (s) => s.count,
  (count) => console.log("count is now", count) // runs only when count changes
);
```

---

## 12. Middleware: devtools, persist, immer

Middleware wraps the store creator function. Zustand ships several.

### devtools: Redux DevTools integration

```js
import { create } from "zustand";
import { devtools } from "zustand/middleware";

export const useCounterStore = create(
  devtools(
    (set) => ({
      count: 0,
      increment: () => set((s) => ({ count: s.count + 1 }), false, "counter/increment"),
      // 3rd argument gives the action a readable name in DevTools
    }),
    { name: "CounterStore", enabled: import.meta.env.DEV }
  )
);
```

### persist: save to localStorage

```js
import { persist, createJSONStorage } from "zustand/middleware";

export const useSettingsStore = create(
  persist(
    (set) => ({
      theme: "light",
      language: "en",
      sessionOnlyValue: 0,
      setTheme: (theme) => set({ theme }),
    }),
    {
      name: "settings-storage",                       // storage key
      storage: createJSONStorage(() => localStorage), // default; use sessionStorage if needed
      partialize: (state) => ({ theme: state.theme, language: state.language }), // what to save
      version: 1,                                     // bump when the shape changes
      migrate: (persisted, version) => {
        if (version === 0) return { ...persisted, language: "en" };
        return persisted;
      },
    }
  )
);
```

Persist details:

- Hydration from storage is **synchronous** for localStorage, but for async storage there is a window when the state is still the initial one. Use `useStore.persist.hasHydrated()` and `onFinishHydration`.
- With server-side rendering, the server cannot read localStorage, which can cause a hydration mismatch. Render persisted values after mount or use `skipHydration`.
- Functions are not stored; only data. Use `partialize` to leave out transient state.

### immer: write mutating-looking updates

```bash
npm install immer
```

```js
import { immer } from "zustand/middleware/immer";

export const useTodoStore = create(
  immer((set) => ({
    todos: [],
    toggleTodo: (id) =>
      set((state) => {
        const todo = state.todos.find((t) => t.id === id);
        if (todo) todo.done = !todo.done; // allowed inside the immer middleware
      }),
  }))
);
```

### Combining middleware

Order matters: the outermost runs first. A common stack is `devtools(persist(immer(...)))`.

```js
export const useAppStore = create()(
  devtools(
    persist(
      immer((set) => ({ /* state and actions */ })),
      { name: "app" }
    )
  )
);
```

(When using TypeScript the curried `create<State>()(...)` form is required.)

---

## 13. Slices Pattern for Large Stores

One store can grow large. Split it into **slices**: functions that each return part of the state, then combine them. This keeps one store (one subscription surface, one devtools tree) with modular files.

```js
// stores/slices/authSlice.js
export const createAuthSlice = (set) => ({
  user: null,
  login: (user) => set({ user }),
  logout: () => set({ user: null }),
});

// stores/slices/cartSlice.js
export const createCartSlice = (set, get) => ({
  items: [],
  addItem: (item) => set((s) => ({ items: [...s.items, item] })),
  total: () => get().items.reduce((sum, i) => sum + i.price, 0),
  // slices can reach other slices through get()
  checkout: () => {
    const { user } = get();
    if (!user) throw new Error("Please log in");
    set({ items: [] });
  },
});

// stores/useBoundStore.js
import { create } from "zustand";
import { createAuthSlice } from "./slices/authSlice";
import { createCartSlice } from "./slices/cartSlice";

export const useBoundStore = create((...args) => ({
  ...createAuthSlice(...args),
  ...createCartSlice(...args),
}));
```

Alternative: several small independent stores (`useAuthStore`, `useCartStore`). This is perfectly fine and often simpler. Zustand does not require a single store. Choose based on whether the pieces interact.

### Resetting stores

```js
const initialState = { items: [], filter: "all" };

export const useListStore = create((set) => ({
  ...initialState,
  reset: () => set(initialState), // merges all initial values back
}));
```

---

## 14. Zustand with TypeScript

Use the curried form `create<T>()(...)`. It is required so TypeScript can infer middleware types.

```ts
import { create } from "zustand";
import { devtools, persist } from "zustand/middleware";

interface Todo {
  id: string;
  text: string;
  done: boolean;
}

interface TodoState {
  todos: Todo[];
  addTodo: (text: string) => void;
  toggleTodo: (id: string) => void;
}

export const useTodoStore = create<TodoState>()(
  devtools(
    persist(
      (set) => ({
        todos: [],
        addTodo: (text) =>
          set((s) => ({ todos: [...s.todos, { id: crypto.randomUUID(), text, done: false }] })),
        toggleTodo: (id) =>
          set((s) => ({
            todos: s.todos.map((t) => (t.id === id ? { ...t, done: !t.done } : t)),
          })),
      }),
      { name: "todos" }
    )
  )
);
```

Selectors get full inference: `useTodoStore((s) => s.todos)` is typed as `Todo[]`.

Slices in TypeScript use `StateCreator<FullState, [], [], SliceType>`:

```ts
import { type StateCreator } from "zustand";

interface AuthSlice { user: string | null; login: (u: string) => void }
interface CartSlice { items: string[]; add: (i: string) => void }
type AppState = AuthSlice & CartSlice;

const createAuthSlice: StateCreator<AppState, [], [], AuthSlice> = (set) => ({
  user: null,
  login: (user) => set({ user }),
});
```

---

## 15. Zustand with Server State

A clean split keeps both tools doing what they do best:

- **TanStack Query** owns anything that comes from the server.
- **Zustand** owns client-only state: UI preferences, wizards, selected ids, filters, drafts.

```jsx
// Zustand holds the selection; TanStack Query loads the data for it
const selectedId = useSelectionStore((s) => s.selectedId);

const { data: project } = useQuery({
  queryKey: ["project", selectedId],
  queryFn: () => fetchProject(selectedId),
  enabled: selectedId != null,
});
```

Anti-pattern:

```js
// Do NOT do this: duplicating the fetch cache in a store
useProjectStore.setState({ projects: await fetchProjects() });
// You now own staleness, refetching, dedupe, error and loading logic yourself
```

If you must copy server data into a store (for example, an editable draft), copy it **once** as the starting point of the draft, and keep the original in the query cache.

---

## 16. Testing Zustand Stores

Stores persist between tests because they are module-level singletons. Reset them in `beforeEach`.

```js
import { act } from "@testing-library/react";
import { useCounterStore } from "./useCounterStore";

const initial = useCounterStore.getState();

beforeEach(() => {
  useCounterStore.setState(initial, true); // replace with the original state, actions included
});

test("increments", () => {
  act(() => useCounterStore.getState().increment());
  expect(useCounterStore.getState().count).toBe(1);
});
```

Component tests: render the component, interact with the UI and assert on the output. Seed a state first with `useStore.setState({ ... })` before rendering. Avoid mocking Zustand; the real store is lightweight.

A common helper is the automatic reset mock from the Zustand docs, which wraps `create` to register every store's initial state and resets all after each test.

---

## 17. Jotai Overview

Jotai takes a **bottom-up** approach. State is built from small independent units called **atoms**. Components subscribe to exactly the atoms they use, so re-renders are naturally fine-grained. Derived atoms recompute when their dependencies change.

```bash
npm install jotai
```

### Primitive atoms

```jsx
import { atom, useAtom, useAtomValue, useSetAtom } from "jotai";

const countAtom = atom(0); // atom config; the value lives in a store, not in the atom

function Counter() {
  const [count, setCount] = useAtom(countAtom); // like useState
  return <button onClick={() => setCount((c) => c + 1)}>{count}</button>;
}

function Display() {
  const count = useAtomValue(countAtom); // read only: subscribes to value
  return <p>{count}</p>;
}

function Reset() {
  const setCount = useSetAtom(countAtom); // write only: does NOT re-render on value change
  return <button onClick={() => setCount(0)}>Reset</button>;
}
```

No provider is required for a default global store (a `<Provider>` is available for scoping, SSR and tests).

### Derived atoms

A **read-only** derived atom receives a `get` function. Dependencies are tracked automatically.

```js
const priceAtom = atom(10);
const quantityAtom = atom(2);

const totalAtom = atom((get) => get(priceAtom) * get(quantityAtom));
// Components using totalAtom re-render only when the total changes
```

A **writable** derived atom adds a `write` function:

```js
const celsiusAtom = atom(20);

const fahrenheitAtom = atom(
  (get) => (get(celsiusAtom) * 9) / 5 + 32,
  (get, set, newF) => set(celsiusAtom, ((newF - 32) * 5) / 9)
);
// useAtom(fahrenheitAtom) reads and writes through to celsiusAtom
```

An action-only atom (write-only) is the Jotai way to build actions:

```js
const todosAtom = atom([]);
const addTodoAtom = atom(null, (get, set, text) => {
  set(todosAtom, [...get(todosAtom), { id: crypto.randomUUID(), text, done: false }]);
});
// const addTodo = useSetAtom(addTodoAtom); addTodo("Learn Jotai");
```

### Async atoms

```jsx
const userIdAtom = atom(1);
const userAtom = atom(async (get) => {
  const id = get(userIdAtom);
  const res = await fetch(`/api/users/${id}`);
  return res.json();
});

function Profile() {
  const user = useAtomValue(userAtom); // suspends until resolved
  return <h1>{user.name}</h1>;
}

// <Suspense fallback="Loading..."><Profile /></Suspense>
```

### Utilities

```js
import { atomWithStorage } from "jotai/utils"; // persisted to localStorage
const themeAtom = atomWithStorage("theme", "light");

import { atomFamily } from "jotai/utils";      // one atom per parameter
const todoAtomFamily = atomFamily((id) => atom({ id, done: false }));
```

### Zustand versus Jotai

| | Zustand | Jotai |
| --- | --- | --- |
| Shape | One store (or a few) of objects | Many tiny atoms |
| Re-render control | Selectors | Automatic by atom |
| Derived state | Selectors in components | First-class derived atoms |
| Feels like | Redux without ceremony | `useState` made global |
| Good for | App settings, auth, carts | Complex dependency graphs, forms, canvases, spreadsheets |

Both are excellent and small. Many apps pick one and stay with it.

---

## 18. Other Options at a Glance

- **Redux Toolkit**: conventions, devtools, middleware, RTK Query (note 22).
- **Valtio**: proxy-based, you mutate a state object and components update automatically.
- **XState**: finite state machines and statecharts, great for complex flows (checkout, wizards, media players).
- **Recoil**: archived by Meta; do not start new projects with it. Jotai is the modern replacement.
- **MobX**: observable-based, reactive, popular with class-based and OOP teams.
- **SWR**: lightweight server-state library, a sibling to TanStack Query.
- **React 19 and the `use` API, Actions, `useOptimistic`, `useActionState`**: built-in tools covering form actions and some optimistic cases, without a store.

You rarely need more than: `useState`, a server-state library, Context for a few values, and at most one global store library.

---

## 19. State Management Patterns

### Finite status instead of boolean flags

```js
// Fragile: 8 combinations, most of them impossible
{ isLoading: true, isError: true, isSuccess: false }

// Clear: exactly one state
{ status: "loading" }   // "idle" | "loading" | "success" | "error"
```

### Single source of truth

Store a value in one place and derive the rest. Store `selectedId`, not the whole selected object; the object could become stale when the list updates.

```jsx
const selectedId = useStore((s) => s.selectedId);
const selected = items.find((i) => i.id === selectedId); // always up to date
```

### Normalise relational data

Instead of nesting (`posts[].author`), keep tables by id:

```js
{ users: { 1: {...} }, posts: { 10: { authorId: 1 } } }
```

This avoids duplicated copies that drift apart.

### Keep actions near the state

Actions defined inside the store (Zustand) or slice (Redux) mean components just call `addTodo(text)` and do not need to know how the state is shaped.

### Reset state on key change

To reset a component's local state when an id changes, give it a **key** instead of writing an effect:

```jsx
<ProfileForm key={userId} userId={userId} /> // new key = fresh instance with fresh state
```

### Do not sync state with effects

```jsx
// Anti-pattern: an effect to keep two states in sync
useEffect(() => { setFiltered(items.filter(match)); }, [items]);

// Correct: derive during render (and useMemo only if profiling shows a cost)
const filtered = items.filter(match);
```

### Event handlers over effects

Respond to user actions in the handler that caused them. Use effects only to synchronise with something outside React.

### Optimistic or draft state

For a form editing server data, keep a local draft in `useState` initialised from the query result, and send it on save. Do not write every keystroke into the global store.

### Persisting and hydrating

Persist only what you must (preferences, auth tokens if required, cart). Version the persisted data and migrate it, because users keep old data in their browsers.

---

## 20. Common Mistakes

| Mistake | Fix |
| --- | --- |
| Reaching for a global store for everything | Start local, lift up, then Context, then store |
| Putting API data in Zustand or Redux | Use TanStack Query or RTK Query |
| `const store = useStore()` without a selector | Select the specific fields |
| Selector returns a new object or array each time | Select primitives individually or use `useShallow` |
| One giant Context with changing values | Split contexts and memoise the value |
| Forgetting to memoise the Context `value` object | `useMemo` the value |
| Mutating Zustand state directly (`state.items.push`) | Use immutable updates or the immer middleware |
| Not resetting stores between tests | Reset in `beforeEach` |
| Calling the store hook outside a component | Use `useStore.getState()` |
| Storing derived data | Compute it |
| Storing the selected object instead of its id | Store the id and derive the object |
| Persisting everything | Use `partialize` and versioning |
| Mixing Zustand `set(state, true)` replacement by accident | Remember `true` wipes actions too |

---

## Quick Cheat Sheet

```text
Which tool?
  server data               -> TanStack Query / RTK Query
  shareable filters/page    -> URL (search params)
  one component             -> useState / useReducer
  parent + children         -> lift state up, composition
  rarely changing global    -> Context (split + memoise value)
  frequent / app-wide       -> Zustand, Jotai or Redux Toolkit

Zustand
  create:     const useStore = create((set, get) => ({ count: 0, inc: () => set(s => ({ count: s.count + 1 })) }))
  read:       const count = useStore((s) => s.count)
  multiple:   useStore(useShallow((s) => ({ a: s.a, b: s.b })))
  outside:    useStore.getState() / .setState() / .subscribe()
  middleware: devtools, persist(partialize, version, migrate), immer, subscribeWithSelector
  slices:     create((...a) => ({ ...sliceA(...a), ...sliceB(...a) }))
  TS:         create<State>()(...)
  tests:      useStore.setState(initial, true) in beforeEach

Jotai
  atom(0)                              primitive
  atom((get) => get(a) * 2)            derived read
  atom(null, (get, set, v) => ...)     write-only action
  useAtom / useAtomValue / useSetAtom
  atomWithStorage, atomFamily
```

Golden rules:

1. Keep state as local as possible.
2. Never store what you can compute.
3. Server state is a cache, treat it with a cache library.
4. Subscribe to as little as you can.
5. One reliable tool per kind of state beats one tool for everything.

---

## Practice Questions

**1.** Name the five kinds of state discussed and a tool for each.

<details>
<summary>Answer</summary>

Local UI state (`useState`/`useReducer`), shared UI state (lifting, Context or a global store such as Zustand), server state (TanStack Query, RTK Query, SWR), URL state (router search params and route params), form state (React Hook Form or `useState`).
</details>

**2.** Why is `const [count, setCount] = useState(items.length)` kept in sync with an effect a bad idea?

<details>
<summary>Answer</summary>

It is derived data. Storing it duplicates the source of truth, needs an effect to synchronise, causes extra renders and risks drifting out of sync. Compute `items.length` during render instead.
</details>

**3.** What is the main performance limitation of Context compared with Zustand selectors?

<details>
<summary>Answer</summary>

Every consumer of a Context re-renders whenever the context value changes, even if it uses only part of it. There are no selectors. Zustand components subscribe to a selected slice and re-render only when that selected value changes.
</details>

**4.** How does `set` behave in Zustand, and how do you replace the entire state?

<details>
<summary>Answer</summary>

`set` shallow-merges the partial object into the existing state. Passing `true` as the second argument (`set(newState, true)`) replaces the state entirely, which would also remove actions that are not included.
</details>

**5.** What is wrong with `const { a, b } = useStore((s) => ({ a: s.a, b: s.b }))` and how do you fix it?

<details>
<summary>Answer</summary>

The selector returns a new object each time, so the comparison always fails, causing re-renders (and in Zustand v5, an infinite loop error). Select each value separately or wrap the selector with `useShallow`.
</details>

**6.** How can non-React code, such as an axios interceptor, read a Zustand store?

<details>
<summary>Answer</summary>

Call `useStore.getState()` to read, `useStore.setState()` to write and `useStore.subscribe()` to listen. The store is a plain object, so no hooks are needed.
</details>

**7.** What do `partialize`, `version` and `migrate` do in the persist middleware?

<details>
<summary>Answer</summary>

`partialize` chooses which parts of the state are saved. `version` labels the stored data format. `migrate` upgrades old stored data to the current shape when the version number changes.
</details>

**8.** Describe the slices pattern.

<details>
<summary>Answer</summary>

Each feature defines a function `(set, get) => ({ ...state, ...actions })`. The main store spreads all slice creators into one object, so you get modular files with a single combined store. Slices can read each other through `get`.
</details>

**9.** In Jotai, what is the difference between `useAtom`, `useAtomValue` and `useSetAtom`?

<details>
<summary>Answer</summary>

`useAtom` returns `[value, setter]` and subscribes to the value. `useAtomValue` returns only the value (subscribed). `useSetAtom` returns only the setter and does not subscribe, so the component does not re-render when the atom changes.
</details>

**10.** A list page has filters, pagination and fetched products. Where should each piece live?

<details>
<summary>Answer</summary>

Filters and page number in the URL (search params) so the page is shareable. The fetched products in TanStack Query (or RTK Query) keyed by the filters and page. Purely visual state, such as whether the filter panel is open, in local `useState` (or Zustand if it must be shared widely).
</details>
