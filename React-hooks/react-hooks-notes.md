# React Hooks Overview

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What are Hooks](#1-what-are-hooks)
2. [Why Hooks Exist](#2-why-hooks-exist)
3. [Hook Learning Order](#3-hook-learning-order)
4. [All Built-in Hooks at a Glance](#4-all-built-in-hooks-at-a-glance)
5. [useState](#5-usestate)
6. [useEffect](#6-useeffect)
7. [useRef](#7-useref)
8. [useContext](#8-usecontext)
9. [useReducer](#9-usereducer)
10. [useMemo](#10-usememo)
11. [useCallback](#11-usecallback)
12. [useImperativeHandle](#12-useimperativehandle)
13. [useLayoutEffect](#13-uselayouteffect)
14. [useTransition](#14-usetransition)
15. [useDeferredValue](#15-usedeferredvalue)
16. [useSyncExternalStore](#16-usesyncexternalstore)
17. [useInsertionEffect](#17-useinsertioneffect)
18. [useActionState](#18-useactionstate)
19. [useFormState](#19-useformstate)
20. [Other Built-in Hooks](#20-other-built-in-hooks)
21. [Custom Hooks](#21-custom-hooks)
22. [Choosing the Right Hook](#22-choosing-the-right-hook)
23. [Note Files in This Folder](#23-note-files-in-this-folder)
24. [Quick Cheat Sheet](#quick-cheat-sheet)
25. [Practice Questions](#practice-questions)

---

## 1. What are Hooks

**Hooks** are special functions (introduced in React 16.8) that let function components "hook into" React features such as state, lifecycle behaviour, context, and refs, without writing a class.

```jsx
import { useState, useEffect } from "react";

function Timer() {
  const [seconds, setSeconds] = useState(0);        // state

  useEffect(() => {                                  // side effect
    const id = setInterval(() => setSeconds((s) => s + 1), 1000);
    return () => clearInterval(id);                  // cleanup
  }, []);

  return <p>{seconds}s elapsed</p>;
}
```

Key facts:

- Hook names start with `use` (`useState`, `useEffect`, and your own `useAuth`).
- Hooks can only be called at the **top level of a function component or another hook** (see `react-rules-of-hooks.md`).
- React remembers hook values between renders by the **order** in which hooks are called.
- Each component instance has its own hook data. Two `<Timer />` elements do not share state.
- Hooks that run code (`useEffect`, `useLayoutEffect`) run **after** render, not during it.

How React stores hooks (simplified): each component instance has a linked list of hook "slots". The first `useState` call reads slot 1, the second reads slot 2, and so on. This is why the order must never change.

```
Render 1:  useState(0) -> slot 1    useEffect(...) -> slot 2
Render 2:  useState(0) -> slot 1    useEffect(...) -> slot 2   (same order: values match)
```

---

## 2. Why Hooks Exist

Before hooks, only classes could have state and lifecycle methods. Problems with classes:

| Class problem                                             | Hook solution                                             |
| --------------------------------------------------------- | --------------------------------------------------------- |
| Reusing stateful logic needed HOCs and render props (wrapper hell) | Custom hooks share logic with plain functions     |
| Related logic split across lifecycle methods (`componentDidMount`, `componentDidUpdate`, `componentWillUnmount`) | One `useEffect` holds setup and cleanup together |
| Confusing `this` binding                                  | No `this` in functions                                    |
| Harder to optimise and compile                            | Plain functions are easier to analyse                     |

Lifecycle mapping:

| Class lifecycle                | Hook equivalent                                            |
| ------------------------------ | ---------------------------------------------------------- |
| `constructor` / `this.state`   | `useState`, `useReducer`                                   |
| `componentDidMount`            | `useEffect(fn, [])`                                        |
| `componentDidUpdate`           | `useEffect(fn, [deps])`                                    |
| `componentWillUnmount`         | cleanup function returned from `useEffect`                 |
| `getSnapshotBeforeUpdate`      | `useLayoutEffect` (partially)                              |
| `createRef`                    | `useRef`                                                   |
| `static contextType`           | `useContext`                                               |
| `shouldComponentUpdate`        | `memo`, `useMemo`                                          |

Error boundaries (`componentDidCatch`, `getDerivedStateFromError`) still require a class component.

---

## 3. Hook Learning Order

A recommended order that goes from the most common hooks to the specialised ones:

1.  useState
2.  useEffect
3.  useRef
4.  useContext
5.  useReducer
6.  useMemo
7.  useCallback
8.  useLayoutEffect
9.  useTransition
10. useDeferredValue
11. useSyncExternalStore
12. useImperativeHandle
13. useInsertionEffect
14. useActionState
15. useFormState

Why this order:

- Steps 1 to 5 cover almost everything in everyday applications (state, effects, DOM access, shared data, structured state).
- Steps 6 and 7 are performance tools. Learn them after you understand why components re-render.
- Steps 8 to 11 deal with rendering timing, responsiveness, and external data sources.
- Steps 12 and 13 are specialised (library and component API authors).
- Steps 14 and 15 are for form actions (React 19 and server actions).

---

## 4. All Built-in Hooks at a Glance

| Hook                   | One line purpose                                        | Detailed note                                              |
| ---------------------- | ------------------------------------------------------- | ---------------------------------------------------------- |
| `useState`             | Manage component state                                  | [05-react-usestate.md](05-react-usestate.md)               |
| `useEffect`            | Handle side effects after rendering                     | [07-react-useeffect.md](07-react-useeffect.md)             |
| `useRef`               | Store values between renders without causing re-render  | [08-react-useref.md](08-react-useref.md)                   |
| `useContext`           | Share data between components without prop drilling     | [09-react-usecontext.md](09-react-usecontext.md)           |
| `useReducer`           | Manage complex state logic                              | [10-react-usereducer.md](10-react-usereducer.md)           |
| `useMemo`              | Cache expensive calculations                            | [11-react-usememo.md](11-react-usememo.md)                 |
| `useCallback`          | Memoize functions                                       | [12-react-usecallback-and-memo.md](12-react-usecallback-and-memo.md)         |
| `useImperativeHandle`  | Customize values exposed through refs                   | [14-react-uselayouteffect-useid-and-other-hooks.md](14-react-uselayouteffect-useid-and-other-hooks.md) |
| `useLayoutEffect`      | Run effects before browser paint                        | [14-react-uselayouteffect-useid-and-other-hooks.md](14-react-uselayouteffect-useid-and-other-hooks.md) |
| `useInsertionEffect`   | Run before DOM mutations (CSS in JS libraries)          | [14-react-uselayouteffect-useid-and-other-hooks.md](14-react-uselayouteffect-useid-and-other-hooks.md) (covered together) |
| `useTransition`        | Mark updates as non-urgent                              | [13-react-usetransition-and-usedeferredvalue.md](13-react-usetransition-and-usedeferredvalue.md)     |
| `useDeferredValue`     | Delay updating non-critical values                      | [13-react-usetransition-and-usedeferredvalue.md](13-react-usetransition-and-usedeferredvalue.md) |
| `useSyncExternalStore` | Subscribe to external stores                            | [14-react-uselayouteffect-useid-and-other-hooks.md](14-react-uselayouteffect-useid-and-other-hooks.md) |
| `useActionState`       | Manage action-based state updates                       | [16-react-19-hooks-use-useactionstate-useoptimistic.md](16-react-19-hooks-use-useactionstate-useoptimistic.md)   |
| `useFormState`         | Manage form state with actions (older name)             | [16-react-19-hooks-use-useactionstate-useoptimistic.md](16-react-19-hooks-use-useactionstate-useoptimistic.md) (covered together) |

Foundation notes that come before the hooks:

- [00-react-introduction-and-setup.md](00-react-introduction-and-setup.md): what React is, Vite setup, StrictMode, React 19.
- [01-react-jsx.md](01-react-jsx.md): JSX syntax, expressions, and compiled output.
- [02-react-components-and-props.md](02-react-components-and-props.md): components, props, composition, rendering.
- [react-rules-of-hooks.md](react-rules-of-hooks.md): the rules every hook call must follow.

Grouping by job:

| Job                              | Hooks                                                        |
| -------------------------------- | ------------------------------------------------------------ |
| Remember data                    | `useState`, `useReducer`, `useRef`                           |
| Share data                       | `useContext`, `useSyncExternalStore`                         |
| Synchronise with outside systems | `useEffect`, `useLayoutEffect`, `useInsertionEffect`         |
| Avoid repeated work              | `useMemo`, `useCallback`                                     |
| Keep the UI responsive           | `useTransition`, `useDeferredValue`                          |
| Expose component APIs            | `useImperativeHandle`                                        |
| Forms and actions                | `useActionState`, `useFormState` (old), `useFormStatus`, `useOptimistic` |

---

## 5. useState

**Purpose:** Manage component state.

**Syntax:**

```jsx
const [state, setState] = useState(initialValue);
```

**Use cases:**

- Forms
- Counters
- UI state

Details and behaviour:

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  return (
    <>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>+1</button>
      <button onClick={() => setCount((c) => c + 1)}>+1 (safe updater form)</button>
    </>
  );
}
```

- Calling the setter schedules a re-render with the new value; the variable `count` in the current render does not change (state is a snapshot).
- Use the updater form `setCount((c) => c + 1)` when the new value depends on the previous one.
- State must be treated as immutable: replace objects and arrays instead of mutating them.
- Lazy initialisation avoids repeating expensive work: `useState(() => readFromStorage())`.
- If the new value is identical (`Object.is`) to the current one, React skips the re-render.

Full note: [05-react-usestate.md](05-react-usestate.md)

---

## 6. useEffect

**Purpose:** Handle side effects after rendering.

**Syntax:**

```jsx
useEffect(() => {}, [dependency]);
```

**Use cases:**

- API calls
- Timers
- Event listeners

Details and behaviour:

```jsx
function Title({ name }) {
  useEffect(() => {
    document.title = `Hello ${name}`;   // runs after the render is committed
    return () => {
      document.title = "App";           // cleanup: runs before the next effect and on unmount
    };
  }, [name]);                           // re-run only when name changes

  return <h1>{name}</h1>;
}
```

| Dependency array     | When the effect runs                         |
| -------------------- | -------------------------------------------- |
| Not provided         | After every render                           |
| `[]`                 | After the first render only (mount)          |
| `[a, b]`             | After the first render and whenever `a` or `b` change |

- Effects run after paint. Use them to synchronise with something outside React, not to compute data for rendering.
- In development StrictMode runs mount, cleanup, mount to test your cleanup.

Full note: [07-react-useeffect.md](07-react-useeffect.md)

---

## 7. useRef

**Purpose:** Store values between renders without causing re-render.

**Syntax:**

```jsx
const ref = useRef(initialValue);
```

**Use cases:**

- DOM access
- Previous values
- Timers

Details and behaviour:

```jsx
function FocusInput() {
  const inputRef = useRef(null);       // { current: null }

  return (
    <>
      <input ref={inputRef} />
      <button onClick={() => inputRef.current.focus()}>Focus</button>
    </>
  );
}
```

- `ref.current` is mutable and changing it does **not** trigger a render.
- React sets `ref.current` to the DOM node after commit when you pass the ref to an element.
- Do not read or write `ref.current` during render (except for initialisation), only in handlers and effects.

Full note: [08-react-useref.md](08-react-useref.md)

---

## 8. useContext

**Purpose:** Share data between components without prop drilling.

**Use cases:**

- Authentication
- Theme
- Global settings

Syntax and behaviour:

```jsx
const ThemeContext = createContext("light");          // default value

function App() {
  return (
    <ThemeContext value="dark">                       {/* React 19; use ThemeContext.Provider in 18 */}
      <Toolbar />
    </ThemeContext>
  );
}

function Toolbar() {
  const theme = useContext(ThemeContext);             // "dark"
  return <div className={theme}>Toolbar</div>;
}
```

- Every consumer re-renders when the provided value changes (compared with `Object.is`).
- Memoise object values (`useMemo`) to avoid needless updates.

Full note: [09-react-usecontext.md](09-react-usecontext.md)

---

## 9. useReducer

**Purpose:** Manage complex state logic.

**Syntax:**

```jsx
const [state, dispatch] = useReducer(reducer, initialState);
```

**Use cases:**

- Complex forms
- Large state management

Details and behaviour:

```jsx
function reducer(state, action) {
  switch (action.type) {
    case "increment":
      return { count: state.count + 1 };
    case "reset":
      return { count: 0 };
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, { count: 0 });
  return (
    <>
      <p>{state.count}</p>
      <button onClick={() => dispatch({ type: "increment" })}>+</button>
      <button onClick={() => dispatch({ type: "reset" })}>Reset</button>
    </>
  );
}
```

- The reducer must be pure and must return a new state object.
- Prefer it over `useState` when several values change together or the next state depends on a named action.

Full note: [10-react-usereducer.md](10-react-usereducer.md)

---

## 10. useMemo

**Purpose:** Cache expensive calculations.

**Use cases:**

- Performance optimization

Syntax and behaviour:

```jsx
const visibleTodos = useMemo(
  () => todos.filter((t) => t.text.includes(query)),
  [todos, query]                       // recalculated only when these change
);
```

- It is a performance hint, not a semantic guarantee: React may discard cached values.
- Use it for measurably slow calculations, or to keep an object or array reference stable for a memoised child or effect dependency.

Full note: [11-react-usememo.md](11-react-usememo.md)

---

## 11. useCallback

**Purpose:** Memoize functions.

**Use cases:**

- Prevent unnecessary child renders

Syntax and behaviour:

```jsx
const handleSelect = useCallback((id) => {
  setSelectedId(id);
}, []);                                 // same function reference across renders

<Row onSelect={handleSelect} />         // effective when Row is wrapped in memo
```

- `useCallback(fn, deps)` is equivalent to `useMemo(() => fn, deps)`.
- Only useful together with `memo`, or when the function is an effect dependency.

Full note: [12-react-usecallback-and-memo.md](12-react-usecallback-and-memo.md)

---

## 12. useImperativeHandle

**Purpose:** Customize values exposed through refs.

**Use cases:**

- Custom component APIs

Syntax and behaviour:

```jsx
function FancyInput({ ref }) {                       // React 19: ref is a prop
  const inputRef = useRef(null);

  useImperativeHandle(ref, () => ({
    focus() {
      inputRef.current.focus();
    },
    clear() {
      inputRef.current.value = "";
    },
  }), []);

  return <input ref={inputRef} />;
}
// Parent: ref.current.focus() and ref.current.clear() only; the raw DOM node stays hidden
```

- Prefer props and state for communication; use this only for imperative actions like focus, scroll, or play.
- In React 18 and earlier wrap the component in `forwardRef`.

Full note: [14-react-uselayouteffect-useid-and-other-hooks.md](14-react-uselayouteffect-useid-and-other-hooks.md)

---

## 13. useLayoutEffect

**Purpose:** Run effects before browser paint.

**Use cases:**

- DOM measurements
- Layout changes

Syntax and behaviour:

```jsx
function Tooltip({ children }) {
  const ref = useRef(null);
  const [height, setHeight] = useState(0);

  useLayoutEffect(() => {
    setHeight(ref.current.getBoundingClientRect().height); // measured before the user sees a frame
  }, [children]);

  return <div ref={ref} style={{ marginTop: -height }}>{children}</div>;
}
```

- Same signature as `useEffect`, but it runs synchronously after DOM mutations and **blocks painting**. Keep the work small.
- It does not run on the server (warns during server rendering in older versions).

Full note: [14-react-uselayouteffect-useid-and-other-hooks.md](14-react-uselayouteffect-useid-and-other-hooks.md)

---

## 14. useTransition

**Purpose:** Mark updates as non-urgent.

**Use cases:**

- Keep UI responsive
- Heavy rendering

Syntax and behaviour:

```jsx
const [isPending, startTransition] = useTransition();

function handleTab(next) {
  startTransition(() => {
    setTab(next);                       // low priority: can be interrupted by urgent updates like typing
  });
}

return <div style={{ opacity: isPending ? 0.6 : 1 }}>{/* ... */}</div>;
```

- Urgent updates (typing, clicking) interrupt transition renders.
- In React 19 the function passed to `startTransition` can be `async` (Actions).

Full note: [13-react-usetransition-and-usedeferredvalue.md](13-react-usetransition-and-usedeferredvalue.md)

---

## 15. useDeferredValue

**Purpose:** Delay updating non-critical values.

**Use cases:**

- Search optimization
- Large lists

Syntax and behaviour:

```jsx
function Search() {
  const [query, setQuery] = useState("");
  const deferredQuery = useDeferredValue(query);   // lags behind during fast typing

  return (
    <>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <SlowList filter={deferredQuery} />          {/* memo-wrapped so it skips urgent renders */}
    </>
  );
}
```

- Use it when you receive a value but do not control the state update. Use `useTransition` when you control the setter.

Full note: [13-react-usetransition-and-usedeferredvalue.md](13-react-usetransition-and-usedeferredvalue.md)

---

## 16. useSyncExternalStore

**Purpose:** Subscribe to external stores.

**Use cases:**

- Redux
- Zustand
- Custom state stores

Syntax and behaviour:

```jsx
function useOnline() {
  return useSyncExternalStore(
    (callback) => {                              // subscribe
      window.addEventListener("online", callback);
      window.addEventListener("offline", callback);
      return () => {
        window.removeEventListener("online", callback);
        window.removeEventListener("offline", callback);
      };
    },
    () => navigator.onLine,                      // getSnapshot (client)
    () => true                                   // getServerSnapshot (server rendering)
  );
}
```

- Prevents "tearing" (different parts of the UI showing different store values) in concurrent rendering.
- `getSnapshot` must return a cached, referentially stable value when nothing changed.

Full note: [14-react-uselayouteffect-useid-and-other-hooks.md](14-react-uselayouteffect-useid-and-other-hooks.md)

---

## 17. useInsertionEffect

**Purpose:** Run before DOM mutations.

**Use cases:**

- CSS-in-JS libraries

Syntax and behaviour:

```jsx
useInsertionEffect(() => {
  const style = document.createElement("style");
  style.textContent = css;                      // inject <style> before layout effects read the DOM
  document.head.appendChild(style);
  return () => style.remove();
}, [css]);
```

- Runs before `useLayoutEffect` and `useEffect`; refs are not attached yet and you cannot schedule state updates inside it.
- Intended for library authors (styled-components, Emotion). Application code almost never needs it.

Order of effects in one commit: `useInsertionEffect` then DOM mutation then `useLayoutEffect` then paint then `useEffect`.

Full note: covered with [14-react-uselayouteffect-useid-and-other-hooks.md](14-react-uselayouteffect-useid-and-other-hooks.md)

---

## 18. useActionState

**Purpose:** Manage action-based state updates.

**Use cases:**

- Server actions
- Form submissions

Syntax and behaviour (React 19):

```jsx
import { useActionState } from "react";

async function signup(previousState, formData) {
  const email = formData.get("email");
  if (!email.includes("@")) return { error: "Invalid email" };
  await api.signup(email);
  return { error: null };
}

function SignupForm() {
  const [state, formAction, isPending] = useActionState(signup, { error: null });

  return (
    <form action={formAction}>
      <input name="email" type="email" />
      <button disabled={isPending}>Sign up</button>
      {state.error && <p role="alert">{state.error}</p>}
    </form>
  );
}
```

- The action receives the previous state and the `FormData`; its return value becomes the next state.
- The form resets automatically after a successful action in React 19.

Full note: [16-react-19-hooks-use-useactionstate-useoptimistic.md](16-react-19-hooks-use-useactionstate-useoptimistic.md)

---

## 19. useFormState

**Purpose:** Manage form state with actions.

**Use cases:**

- Form validation
- Server-side forms

Syntax and behaviour:

```jsx
import { useFormState } from "react-dom";          // older, from react-dom (React 18 canary / early 19)

const [state, formAction] = useFormState(action, initialState);
```

- `useFormState` was renamed to `useActionState` and moved to the `react` package. It is deprecated in React 19: prefer `useActionState`, which also returns `isPending`.
- Both are paired with `useFormStatus` (from `react-dom`) to read a parent form's pending state in a child button.

```jsx
import { useFormStatus } from "react-dom";

function SubmitButton() {
  const { pending } = useFormStatus();          // must be rendered INSIDE the <form>
  return <button disabled={pending}>{pending ? "Saving..." : "Save"}</button>;
}
```

Full note: covered with [16-react-19-hooks-use-useactionstate-useoptimistic.md](16-react-19-hooks-use-useactionstate-useoptimistic.md)

---

## 20. Other Built-in Hooks

Hooks beyond the learning list that you will meet:

| Hook                    | Purpose                                                                  |
| ----------------------- | ------------------------------------------------------------------------ |
| `useId`                 | Generate stable unique ids for accessibility attributes (SSR safe)       |
| `useDebugValue`         | Label a custom hook in React DevTools                                    |
| `useOptimistic`         | Show an optimistic value while an async action runs (React 19)           |
| `useFormStatus`         | Read the pending state of the parent form (`react-dom`)                  |
| `use`                   | Read a promise or context during render; can be called conditionally (React 19) |
| `useEffectEvent`        | Extract non-reactive logic out of effects (stable in recent React versions)  |

```jsx
function Field({ label }) {
  const id = useId();                           // e.g. ":r0:", consistent on server and client
  return (
    <>
      <label htmlFor={id}>{label}</label>
      <input id={id} />
    </>
  );
}
```

```jsx
import { use, Suspense } from "react";

function Comments({ commentsPromise }) {
  const comments = use(commentsPromise);        // suspends until resolved; may be called inside if / loops
  return comments.map((c) => <p key={c.id}>{c.text}</p>);
}
```

---

## 21. Custom Hooks

A **custom hook** is a function whose name starts with `use` and that calls other hooks. It lets you reuse stateful logic, not state itself: each call gets independent state.

```jsx
function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    const saved = localStorage.getItem(key);
    return saved !== null ? JSON.parse(saved) : initialValue;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}

function Settings() {
  const [theme, setTheme] = useLocalStorage("theme", "light");
  return <button onClick={() => setTheme(theme === "light" ? "dark" : "light")}>{theme}</button>;
}
```

Guidelines:

- Name starts with `use` so linters and React can check the Rules of Hooks inside it.
- Return whatever fits: a value, an array (like `useState`), or an object.
- Keep a hook focused on one concern (`useDebounce`, `useFetch`, `useOnClickOutside`).
- Custom hooks that share data must still go through a shared source (context, store); calling the hook twice does not share state.

---

## 22. Choosing the Right Hook

```
Need to remember something between renders?
  |-- It affects what is shown (must re-render)?
  |     |-- simple value ............................ useState
  |     |-- several related values / named actions .. useReducer
  |     `-- comes from outside React ................ useSyncExternalStore
  `-- It does not affect the output (timer id, DOM node, previous value) .. useRef

Need data deep in the tree? ........................... useContext

Need to sync with something outside React (network, timers, subscriptions, DOM API)? .. useEffect
  |-- must measure or change layout before paint ..... useLayoutEffect
  `-- injecting CSS rules (library code) ............. useInsertionEffect

Slow rendering?
  |-- expensive calculation ........................... useMemo
  |-- unstable function prop to memoised child ........ useCallback
  |-- you own the state update ........................ useTransition
  `-- you only receive the value ...................... useDeferredValue

Form submission with async work ....................... useActionState (+ useFormStatus, useOptimistic)
Expose imperative methods from a child ................ useImperativeHandle
```

Before reaching for an effect, check whether you can compute the value during render, or run the logic in an event handler. Most bugs with hooks come from effects that should not exist.

---

## 23. Note Files in This Folder

| File                                        | Topic                                                    |
| ------------------------------------------- | -------------------------------------------------------- |
| `00-react-introduction-and-setup.md`        | What React is, virtual DOM, Vite, StrictMode, React 19   |
| `01-react-jsx.md`                           | JSX                                                      |
| `02-react-components-and-props.md`          | Components and props                                     |
| `react-rules-of-hooks.md`                   | Rules of Hooks                                           |
| `05-react-usestate.md`                      | useState                                                 |
| `07-react-useeffect.md`                     | useEffect                                                |
| `08-react-useref.md`                        | useRef                                                   |
| `09-react-usecontext.md`                    | useContext                                               |
| `10-react-usereducer.md`                    | useReducer                                               |
| `11-react-usememo.md`                       | useMemo                                                  |
| `12-react-usecallback-and-memo.md`                   | useCallback                                              |
| `14-react-uselayouteffect-useid-and-other-hooks.md`           | useImperativeHandle                                      |
| `14-react-uselayouteffect-useid-and-other-hooks.md`               | useLayoutEffect and useInsertionEffect                   |
| `13-react-usetransition-and-usedeferredvalue.md`                 | useTransition                                            |
| `13-react-usetransition-and-usedeferredvalue.md`              | useDeferredValue                                         |
| `14-react-uselayouteffect-useid-and-other-hooks.md`          | useSyncExternalStore                                     |
| `16-react-19-hooks-use-useactionstate-useoptimistic.md`                | useActionState and useFormState                          |

---

## Quick Cheat Sheet

| Hook                   | Signature                                                  | Re-renders on change? |
| ---------------------- | ---------------------------------------------------------- | --------------------- |
| `useState`             | `const [s, setS] = useState(init)`                         | Yes                   |
| `useReducer`           | `const [s, dispatch] = useReducer(reducer, init)`          | Yes                   |
| `useRef`               | `const ref = useRef(init)`                                 | No                    |
| `useContext`           | `const v = useContext(Ctx)`                                | Yes (when value changes) |
| `useEffect`            | `useEffect(() => { return cleanup }, [deps])`              | n/a (after paint)     |
| `useLayoutEffect`      | `useLayoutEffect(() => {}, [deps])`                        | n/a (before paint)    |
| `useInsertionEffect`   | `useInsertionEffect(() => {}, [deps])`                     | n/a (before DOM changes) |
| `useMemo`              | `const v = useMemo(() => compute(), [deps])`               | n/a                   |
| `useCallback`          | `const fn = useCallback(() => {}, [deps])`                 | n/a                   |
| `useImperativeHandle`  | `useImperativeHandle(ref, () => api, [deps])`              | n/a                   |
| `useTransition`        | `const [pending, start] = useTransition()`                 | n/a                   |
| `useDeferredValue`     | `const d = useDeferredValue(value)`                        | Yes (low priority)    |
| `useSyncExternalStore` | `useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot)` | Yes            |
| `useActionState`       | `const [state, action, pending] = useActionState(fn, init)` | Yes                  |
| `useFormState`         | `const [state, action] = useFormState(fn, init)` (older)   | Yes                   |

Three golden rules: call hooks at the top level, only from components or custom hooks, and keep the order identical on every render.

---

## Practice Questions

**1. What is a hook, and why must hook names start with `use`?**

<details>
<summary>Answer</summary>

A hook is a special function that lets a function component use React features (state, effects, context, refs). The `use` prefix lets React tooling and the ESLint plugin recognise hooks and enforce the Rules of Hooks inside custom hooks.

</details>

**2. How does React know which `useState` value belongs to which call?**

<details>
<summary>Answer</summary>

By call order. React keeps an ordered list of hook slots per component instance; the nth hook call reads the nth slot. That is why hooks cannot be called conditionally or in loops.

</details>

**3. What is the difference between `useState` and `useRef`?**

<details>
<summary>Answer</summary>

Changing state triggers a re-render and the new value appears in the UI. Changing `ref.current` does not re-render. Use state for values shown on screen and refs for DOM nodes, timer ids, and other values the output does not depend on.

</details>

**4. When does `useEffect(fn, [])` run compared with `useEffect(fn)`?**

<details>
<summary>Answer</summary>

With `[]` the effect runs after the first render only (and its cleanup on unmount; in development StrictMode runs it twice). Without a dependency array it runs after every render.

</details>

**5. When would you choose `useReducer` over `useState`?**

<details>
<summary>Answer</summary>

When state is an object with several related fields, when many different events update it, or when next state logic is complex. A reducer centralises the logic in a pure function, makes transitions explicit through actions, and is easy to test.

</details>

**6. What is the difference between `useMemo` and `useCallback`?**

<details>
<summary>Answer</summary>

`useMemo` caches the **result** of calling a function; `useCallback` caches the **function itself**. `useCallback(fn, deps)` equals `useMemo(() => fn, deps)`.

</details>

**7. How do `useLayoutEffect` and `useEffect` differ in timing?**

<details>
<summary>Answer</summary>

`useLayoutEffect` runs synchronously after DOM mutations but before the browser paints, so it can measure and adjust layout without flicker (and blocks painting). `useEffect` runs after the browser has painted and is the right default.

</details>

**8. `useTransition` or `useDeferredValue`: which do you use when you do not control the state setter?**

<details>
<summary>Answer</summary>

`useDeferredValue`, because it wraps a value you receive (for example a prop). `useTransition` wraps the state update itself, so you need access to the setter.

</details>

**9. What does `useSyncExternalStore` solve?**

<details>
<summary>Answer</summary>

It subscribes components to data held outside React (Redux, Zustand, browser APIs) in a way that is safe with concurrent rendering, preventing tearing, and supports server rendering through `getServerSnapshot`.

</details>

**10. What replaced `useFormState`, and what extra value does the replacement return?**

<details>
<summary>Answer</summary>

`useActionState` (imported from `react`) replaced `useFormState` (from `react-dom`). It returns a third item, `isPending`, in addition to the state and the wrapped action.

</details>
