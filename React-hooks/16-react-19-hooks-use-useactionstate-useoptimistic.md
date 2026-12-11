# React 19 Hooks: use, useActionState, useOptimistic, useFormStatus

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Changed in React 19](#1-what-changed-in-react-19)
2. [The use() API](#2-the-use-api)
3. [use() with Promises and Suspense](#3-use-with-promises-and-suspense)
4. [use() with Context](#4-use-with-context)
5. [Form Actions](#5-form-actions)
6. [useActionState](#6-useactionstate)
7. [useFormStatus](#7-useformstatus)
8. [useOptimistic](#8-useoptimistic)
9. [Combining the Form Hooks](#9-combining-the-form-hooks)
10. [useTransition and Actions](#10-usetransition-and-actions)
11. [Ref as a Prop and Ref Cleanup Functions](#11-ref-as-a-prop-and-ref-cleanup-functions)
12. [Document Metadata Tags](#12-document-metadata-tags)
13. [Other React 19 Improvements](#13-other-react-19-improvements)
14. [Common Mistakes](#14-common-mistakes)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

---

## 1. What Changed in React 19

React 19 makes asynchronous work a first-class citizen. The big ideas:

- **Actions**: functions (sync or async) that you pass to `<form action={...}>` or run inside a transition. React tracks pending state, errors, and optimistic updates for you.
- **`use`**: a new API to read a resource (a Promise or a Context) during render.
- **`useActionState`**, **`useFormStatus`**, **`useOptimistic`**: hooks that make forms and mutations declarative.
- **Ref improvements**: `ref` is a normal prop for function components; ref callbacks can return a cleanup function.
- **Document metadata**: `<title>`, `<meta>`, `<link>` can be rendered anywhere and React hoists them into `<head>`.

Before React 19 you wrote this boilerplate by hand for every form:

```jsx
// React 18 style: manual pending/error/data state
function OldForm() {
  const [name, setName] = useState("");
  const [error, setError] = useState(null);
  const [isPending, setIsPending] = useState(false);

  async function handleSubmit(e) {
    e.preventDefault();
    setIsPending(true);
    const err = await saveName(name);
    setIsPending(false);
    if (err) setError(err);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <button disabled={isPending}>Save</button>
      {error && <p>{error}</p>}
    </form>
  );
}
```

React 19 reduces this to a few declarative lines (shown in later sections).

Install: `npm install react@19 react-dom@19`.

---

## 2. The use() API

`use` reads the value of a resource during render. It is not technically a hook, because (unlike hooks) it **can be called inside conditions and loops**. It can still only be called inside a component or a hook.

```jsx
import { use } from "react";

const value = use(resource); // resource: a Promise or a Context
```

| Resource | Behaviour |
|----------|-----------|
| Promise | Suspends the component until the promise resolves; throws to the nearest error boundary if it rejects |
| Context | Reads the context value, like `useContext`, but can be called conditionally |

Rules:

- `use` must be called during render of a component or custom hook.
- Unlike `useState` etc. it can appear after an early `return`, inside `if`, or inside `for`.
- It cannot be called inside `try/catch`. Use an error boundary or `.catch()` on the promise instead.
- It cannot be used in event handlers or effects.

---

## 3. use() with Promises and Suspense

### 3.1 The basic idea

```jsx
import { use, Suspense } from "react";

function Message({ messagePromise }) {
  // If the promise is pending, this component suspends.
  // React shows the nearest <Suspense> fallback.
  // When resolved, the component re-renders with the value.
  const message = use(messagePromise);
  return <p>{message}</p>;
}

export default function App() {
  const messagePromise = fetch("/api/message").then((r) => r.text());
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Message messagePromise={messagePromise} />
    </Suspense>
  );
}
```

Warning: creating a promise inside a Client Component render creates a new promise on every render, which causes an infinite suspend loop. Promises must be **stable**.

### 3.2 Stable promises

Valid sources for a stable promise:

1. **Created in a Server Component** and passed to a Client Component as a prop (React serializes it).
2. **Created by a cache** or a Suspense-compatible library (TanStack Query, Relay, Next.js).
3. **Created once** and stored (module level cache, `useMemo`, `useState` initializer, or `useRef`).

```jsx
// Module-level cache keyed by id
const cache = new Map();

function fetchUser(id) {
  if (!cache.has(id)) {
    cache.set(id, fetch(`/api/users/${id}`).then((r) => r.json()));
  }
  return cache.get(id);
}

function Profile({ id }) {
  const user = use(fetchUser(id)); // same promise for same id: no loop
  return <h2>{user.name}</h2>;
}
```

### 3.3 Server Component to Client Component

```jsx
// app/page.jsx  (Server Component)
import { Suspense } from "react";
import Comments from "./Comments";

export default function Page() {
  const commentsPromise = getComments(); // NOT awaited
  return (
    <Suspense fallback={<p>Loading comments...</p>}>
      <Comments commentsPromise={commentsPromise} />
    </Suspense>
  );
}
```

```jsx
// Comments.jsx
"use client";
import { use } from "react";

export default function Comments({ commentsPromise }) {
  const comments = use(commentsPromise); // suspends until resolved
  return comments.map((c) => <p key={c.id}>{c.text}</p>);
}
```

The page shell streams immediately; the comments appear when the promise resolves. In Server Components prefer `async/await`; in Client Components use `use`.

### 3.4 Handling rejection

```jsx
import { use, Suspense } from "react";
import { ErrorBoundary } from "react-error-boundary";

function Data({ promise }) {
  const data = use(promise); // rejected promise: throws to ErrorBoundary
  return <pre>{JSON.stringify(data)}</pre>;
}

<ErrorBoundary fallback={<p>Something went wrong</p>}>
  <Suspense fallback={<p>Loading...</p>}>
    <Data promise={promise} />
  </Suspense>
</ErrorBoundary>;
```

Alternative: provide a fallback value by catching on the promise.

```jsx
const safePromise = fetchData().catch(() => ({ items: [] }));
```

### 3.5 Conditional use()

```jsx
function Details({ show, detailsPromise }) {
  if (!show) return null;
  // Legal with use(), illegal with useContext/useState
  const details = use(detailsPromise);
  return <p>{details.text}</p>;
}
```

### 3.6 Re-suspending and transitions

When the promise prop changes to a new pending promise, the component suspends again and the fallback re-appears. To keep the old UI visible while the new data loads, wrap the state update in `startTransition`:

```jsx
function Search() {
  const [promise, setPromise] = useState(() => search(""));
  const [isPending, startTransition] = useTransition();

  function onChange(e) {
    startTransition(() => setPromise(search(e.target.value)));
  }

  return (
    <>
      <input onChange={onChange} />
      <div style={{ opacity: isPending ? 0.5 : 1 }}>
        <Suspense fallback="Loading...">
          <Results promise={promise} />
        </Suspense>
      </div>
    </>
  );
}
```

On first load the fallback shows; on later searches the old results stay (dimmed) until the new ones are ready.

---

## 4. use() with Context

```jsx
import { createContext, use } from "react";

const ThemeContext = createContext("light");

function Button({ show }) {
  if (show) {
    const theme = use(ThemeContext); // allowed after a condition
    return <button className={theme}>Click</button>;
  }
  return null;
}

<ThemeContext value="dark">
  <Button show />
</ThemeContext>;
```

Notes:

- `use(Context)` behaves like `useContext` for re-rendering: when the context value changes, consumers re-render.
- In React 19 you can render `<Context value={...}>` directly instead of `<Context.Provider value={...}>`. `.Provider` still works and will be deprecated later.
- `use` finds the provider the same way: the closest provider above the calling component.

```jsx
// Reading a context inside a loop is also fine
function List({ items }) {
  const rows = [];
  for (const item of items) {
    const theme = use(ThemeContext);
    rows.push(<li key={item.id} className={theme}>{item.name}</li>);
  }
  return <ul>{rows}</ul>;
}
```

---

## 5. Form Actions

React 19 lets you pass a **function** to the `action` prop of `<form>`. React calls it with a `FormData` object when the form submits, and automatically resets uncontrolled fields after the action succeeds.

### 5.1 Basic form action

```jsx
function SearchForm() {
  async function search(formData) {
    const query = formData.get("query"); // value of <input name="query">
    console.log("Searching for", query);
    await fetch(`/api/search?q=${encodeURIComponent(query)}`);
  }

  return (
    <form action={search}>
      <input name="query" />
      <button type="submit">Search</button>
    </form>
  );
}
```

- No `e.preventDefault()` needed; React handles it.
- Inputs must have a `name` to be included in `FormData`.
- After the action completes, uncontrolled inputs are reset (use `defaultValue` plus state if you need them to persist).
- The action runs inside a **transition**, so the UI stays responsive.

### 5.2 Per-button actions with formAction

```jsx
function Editor() {
  async function save(formData) { /* ... */ }
  async function publish(formData) { /* ... */ }

  return (
    <form action={save}>
      <textarea name="body" />
      <button type="submit">Save draft</button>
      <button type="submit" formAction={publish}>Publish</button>
    </form>
  );
}
```

### 5.3 Server Functions

With a framework supporting Server Components (Next.js, etc.), `action` can be a Server Function marked `"use server"`.

```jsx
// actions.js
"use server";
export async function createTodo(formData) {
  const title = formData.get("title");
  await db.todo.create({ data: { title } });
}
```

```jsx
import { createTodo } from "./actions";

export default function NewTodo() {
  return (
    <form action={createTodo}>
      <input name="title" />
      <button>Add</button>
    </form>
  );
}
```

Progressive enhancement: with Server Functions in a Server Component, the form works even before JavaScript loads.

### 5.3.1 Binding extra arguments

```jsx
async function deleteTodo(id, formData) { /* ... */ }

<form action={deleteTodo.bind(null, todo.id)}>
  <button>Delete</button>
</form>
```

### 5.4 Resetting and requestSubmit

```jsx
const formRef = useRef(null);
formRef.current.requestSubmit(); // triggers the action like a user submit
formRef.current.reset();         // manual reset if needed
```

---

## 6. useActionState

`useActionState` wraps an action and gives you its **latest result**, a wrapped action to pass to the form, and a **pending flag**.

```jsx
const [state, formAction, isPending] = useActionState(actionFn, initialState, permalink?);
```

| Part | Meaning |
|------|---------|
| `actionFn(previousState, formData)` | Your function. Its return value becomes the next `state` |
| `initialState` | State before the first submit |
| `state` | Last returned value from the action |
| `formAction` | Pass to `<form action>` or `<button formAction>` |
| `isPending` | `true` while the action is running |
| `permalink` | Optional URL for progressive enhancement with Server Functions |

This hook was called `useFormState` in `react-dom` Canary releases; use `useActionState` from `react`.

### 6.1 A first example

```jsx
import { useActionState } from "react";

async function signup(prevState, formData) {
  const email = formData.get("email");
  if (!email.includes("@")) {
    return { ok: false, message: "Invalid email" }; // becomes new state
  }
  await api.signup(email);
  return { ok: true, message: "Welcome!" };
}

export default function Signup() {
  const [state, formAction, isPending] = useActionState(signup, null);

  return (
    <form action={formAction}>
      <input name="email" type="email" />
      <button disabled={isPending}>
        {isPending ? "Signing up..." : "Sign up"}
      </button>
      {state && <p className={state.ok ? "ok" : "err"}>{state.message}</p>}
    </form>
  );
}
```

The first argument of the action is the **previous state** (first call: `initialState`), the second is `FormData`. This differs from a plain form action which receives only `FormData`.

### 6.2 Counter example (state across calls)

```jsx
async function increment(prev, formData) {
  const by = Number(formData.get("by") ?? 1);
  return prev + by; // prev is the last returned value
}

function Counter() {
  const [count, formAction] = useActionState(increment, 0);
  return (
    <form action={formAction}>
      <input name="by" defaultValue="1" />
      <button>Add</button>
      <p>Count: {count}</p>
    </form>
  );
}
```

### 6.3 Preserving user input after an error

Because forms reset after a successful action, return the submitted values on error so you can re-populate the fields:

```jsx
async function login(prev, formData) {
  const email = formData.get("email");
  const password = formData.get("password");
  const res = await api.login(email, password);
  if (!res.ok) {
    return { error: "Wrong credentials", email }; // keep email
  }
  redirect("/dashboard");
}

function LoginForm() {
  const [state, action, pending] = useActionState(login, { error: null, email: "" });
  return (
    <form action={action}>
      <input name="email" defaultValue={state.email} />
      <input name="password" type="password" />
      <button disabled={pending}>Log in</button>
      {state.error && <p role="alert">{state.error}</p>}
    </form>
  );
}
```

### 6.4 Field-level validation errors

```jsx
async function register(prev, formData) {
  const values = Object.fromEntries(formData);
  const errors = {};
  if (values.username.length < 3) errors.username = "At least 3 characters";
  if (values.password.length < 8) errors.password = "At least 8 characters";
  if (Object.keys(errors).length) return { errors, values };

  await api.register(values);
  return { errors: {}, values: {}, done: true };
}

function Register() {
  const [state, action, pending] = useActionState(register, { errors: {}, values: {} });
  return (
    <form action={action}>
      <input name="username" defaultValue={state.values.username} aria-invalid={!!state.errors.username} />
      {state.errors.username && <small>{state.errors.username}</small>}
      <input name="password" type="password" aria-invalid={!!state.errors.password} />
      {state.errors.password && <small>{state.errors.password}</small>}
      <button disabled={pending}>Register</button>
    </form>
  );
}
```

### 6.5 Queued calls

If the action is triggered again while the previous one is still pending, React **queues** the calls and runs them in order; each receives the state returned by the previous one. This keeps `prevState` consistent.

### 6.6 Using outside of a form

```jsx
const [state, action, pending] = useActionState(updateCount, 0);

function handleClick() {
  startTransition(() => action()); // must be inside a transition when not using a form
}
```

When calling the action manually, wrap it in `startTransition`, otherwise React warns and `isPending` will not be tracked correctly.

### 6.7 Throwing inside an action

If the action throws, the error propagates to the nearest error boundary. Prefer **returning** expected errors (validation, bad credentials) and only **throw** for unexpected failures.

### 6.8 Server Functions and progressive enhancement

```jsx
"use client";
import { useActionState } from "react";
import { updateName } from "./actions"; // "use server" function

function Name() {
  const [state, action] = useActionState(updateName, null, "/profile/name");
  return <form action={action}>...</form>;
}
```

With the `permalink` argument and a Server Function, the form submits via a regular HTTP POST to that URL when JavaScript has not hydrated yet.

---

## 7. useFormStatus

`useFormStatus` (from `react-dom`) lets a **child** component read the status of its **parent** `<form>` without prop drilling.

```jsx
import { useFormStatus } from "react-dom";

const { pending, data, method, action } = useFormStatus();
```

| Field | Meaning |
|-------|---------|
| `pending` | `true` while the parent form is submitting |
| `data` | The `FormData` being submitted (or `null`) |
| `method` | `"get"` or `"post"` |
| `action` | The function passed to the form's `action` |

### 7.1 Reusable submit button

```jsx
import { useFormStatus } from "react-dom";

function SubmitButton({ children }) {
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending} aria-busy={pending}>
      {pending ? "Please wait..." : children}
    </button>
  );
}

function ContactForm() {
  async function send(formData) {
    await new Promise((r) => setTimeout(r, 1000));
  }
  return (
    <form action={send}>
      <input name="message" />
      <SubmitButton>Send</SubmitButton>
    </form>
  );
}
```

### 7.2 Important rule

`useFormStatus` must be called from a component **rendered inside** the `<form>`. It does **not** work in the same component that renders the `<form>`:

```jsx
// WRONG: pending is always false; this component renders the form, it is not inside it
function Bad() {
  const { pending } = useFormStatus();
  return <form action={doIt}><button disabled={pending}>Go</button></form>;
}

// RIGHT: extract the button
function Good() {
  return <form action={doIt}><SubmitButton>Go</SubmitButton></form>;
}
```

When you own the component that renders the form and uses `useActionState`, prefer `isPending` from that hook. Use `useFormStatus` for design-system components (buttons, spinners) that live deep in a form.

### 7.3 Showing what is being submitted

```jsx
function Status() {
  const { pending, data } = useFormStatus();
  if (!pending) return null;
  return <p>Saving "{data.get("title")}"...</p>;
}
```

---

## 8. useOptimistic

`useOptimistic` shows an **expected result immediately** while an async action is still running. When the action finishes, React throws away the optimistic value and uses the real state (success or rollback on failure).

```jsx
const [optimisticState, addOptimistic] = useOptimistic(state, updateFn?);
```

| Part | Meaning |
|------|---------|
| `state` | The real value (source of truth). Optimistic state reverts to this when the action ends |
| `updateFn(currentState, optimisticValue)` | Optional reducer that returns the optimistic state |
| `optimisticState` | What to render |
| `addOptimistic(value)` | Triggers an optimistic update; must be called **inside an action or transition** |

### 8.1 Simple example: like button

```jsx
import { useOptimistic, useTransition } from "react";

function LikeButton({ liked, onToggle }) {
  const [optimisticLiked, setOptimisticLiked] = useOptimistic(liked);
  const [, startTransition] = useTransition();

  function handleClick() {
    startTransition(async () => {
      setOptimisticLiked(!optimisticLiked); // instant UI flip
      await onToggle();                      // real server call
      // after this resolves and the parent updates `liked`,
      // optimisticLiked becomes the real value again
    });
  }

  return <button onClick={handleClick}>{optimisticLiked ? "Liked" : "Like"}</button>;
}
```

If `onToggle` throws, the transition ends, the optimistic value is discarded, and the UI reverts to the real `liked` automatically (rollback for free).

### 8.2 List example with a reducer function

```jsx
import { useOptimistic, useState } from "react";

function Todos({ initialTodos }) {
  const [todos, setTodos] = useState(initialTodos);

  const [optimisticTodos, addOptimisticTodo] = useOptimistic(
    todos,
    (current, newTitle) => [
      ...current,
      { id: crypto.randomUUID(), title: newTitle, sending: true },
    ]
  );

  async function addTodo(formData) {
    const title = formData.get("title");
    addOptimisticTodo(title);            // shows immediately with sending: true
    const saved = await api.createTodo(title);
    setTodos((prev) => [...prev, saved]); // real state replaces optimistic one
  }

  return (
    <>
      <form action={addTodo}>
        <input name="title" />
        <button>Add</button>
      </form>
      <ul>
        {optimisticTodos.map((t) => (
          <li key={t.id} style={{ opacity: t.sending ? 0.5 : 1 }}>
            {t.title}
          </li>
        ))}
      </ul>
    </>
  );
}
```

A form `action` already runs inside a transition, so `addOptimisticTodo` is valid there without `startTransition`.

### 8.3 Chat messages example

```jsx
function Chat({ messages, sendMessageAction }) {
  const [optimisticMessages, addOptimisticMessage] = useOptimistic(
    messages,
    (state, text) => [{ text, sending: true }, ...state]
  );

  async function formAction(formData) {
    const text = formData.get("message");
    addOptimisticMessage(text);
    await sendMessageAction(text); // parent updates `messages` when done
  }

  return (
    <>
      {optimisticMessages.map((m, i) => (
        <div key={i}>
          {m.text}
          {m.sending && <small> (Sending...)</small>}
        </div>
      ))}
      <form action={formAction}>
        <input name="message" placeholder="Hello!" />
        <button>Send</button>
      </form>
    </>
  );
}
```

### 8.4 Key behaviours to remember

1. **Temporary**: the optimistic value lasts only while the action/transition is pending.
2. **Rebased on real state**: if `state` changes meanwhile, the update function is re-applied on top of the new state.
3. **Not a rollback tool by itself**: if you want to show an error, you must also set error state.
4. **Call inside an action**: calling `addOptimistic` outside a transition triggers a dev warning and the update will not behave as expected.
5. **Keys**: give optimistic items a temporary unique id and make sure the real item replaces it (or use the same client generated id on the server).

### 8.5 Showing failure

```jsx
async function addTodo(formData) {
  const title = formData.get("title");
  addOptimisticTodo(title);
  try {
    const saved = await api.createTodo(title);
    setTodos((p) => [...p, saved]);
  } catch {
    setError("Could not save: " + title); // optimistic item disappears automatically
  }
}
```

---

## 9. Combining the Form Hooks

A complete comment form using all four ideas: form action, `useActionState`, `useOptimistic`, `useFormStatus`.

```jsx
import { useActionState, useOptimistic } from "react";
import { useFormStatus } from "react-dom";

function Submit() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? "Posting..." : "Post"}</button>;
}

export default function Comments({ initialComments }) {
  const [state, formAction] = useActionState(
    async (prev, formData) => {
      const text = formData.get("text")?.toString().trim();
      if (!text) return { ...prev, error: "Write something" };

      addOptimistic(text); // inside action: allowed
      try {
        const saved = await api.postComment(text);
        return { comments: [...prev.comments, saved], error: null };
      } catch {
        return { ...prev, error: "Network error" };
      }
    },
    { comments: initialComments, error: null }
  );

  const [optimistic, addOptimistic] = useOptimistic(
    state.comments,
    (current, text) => [...current, { id: "tmp-" + text, text, pending: true }]
  );

  return (
    <section>
      <ul>
        {optimistic.map((c) => (
          <li key={c.id} style={{ opacity: c.pending ? 0.6 : 1 }}>{c.text}</li>
        ))}
      </ul>
      <form action={formAction}>
        <input name="text" />
        <Submit />
        {state.error && <p role="alert">{state.error}</p>}
      </form>
    </section>
  );
}
```

Note: the `addOptimistic` identifier is used inside the action, which is defined before the `useOptimistic` call textually but runs later, so it is available at call time. To make it clearer, you can declare `useOptimistic` first using a separate state source.

---

## 10. useTransition and Actions

In React 19, `startTransition` accepts **async functions**. These are called **Actions**. `isPending` stays `true` for the whole async duration.

```jsx
function UpdateName() {
  const [name, setName] = useState("");
  const [error, setError] = useState(null);
  const [isPending, startTransition] = useTransition();

  function handleSubmit() {
    startTransition(async () => {
      const err = await updateName(name);
      if (err) {
        setError(err);
        return;
      }
      redirect("/path");
    });
  }

  return (
    <div>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <button onClick={handleSubmit} disabled={isPending}>Update</button>
      {error && <p>{error}</p>}
    </div>
  );
}
```

Caveats:

- State updates made **after** an `await` inside `startTransition` are not automatically marked as transitions. Wrap them in another `startTransition`:

```jsx
startTransition(async () => {
  await somethingAsync();
  startTransition(() => {
    setValue("x"); // keeps transition semantics after await
  });
});
```

- The standalone `startTransition` imported from `react` also supports async actions but has no `isPending`.

---

## 11. Ref as a Prop and Ref Cleanup Functions

### 11.1 ref is a regular prop

In React 19, function components receive `ref` as a normal prop. `forwardRef` is no longer needed for new code.

```jsx
// React 19
function MyInput({ placeholder, ref }) {
  return <input placeholder={placeholder} ref={ref} />;
}

function Parent() {
  const inputRef = useRef(null);
  return (
    <>
      <MyInput ref={inputRef} placeholder="Type..." />
      <button onClick={() => inputRef.current.focus()}>Focus</button>
    </>
  );
}
```

`forwardRef` still works (a codemod exists) and will be deprecated in a future release. Class components still do not receive `ref` as a prop (it refers to the instance).

### 11.2 Cleanup functions for ref callbacks

A ref callback may now **return a function**. React calls it when the element is removed or the ref changes. This mirrors `useEffect` cleanup.

```jsx
<div
  ref={(node) => {
    // setup: node is attached
    const observer = new ResizeObserver(() => console.log("resized"));
    observer.observe(node);

    return () => {
      // cleanup: node is detached
      observer.disconnect();
    };
  }}
/>
```

Before React 19, React called the ref callback with `null` on unmount. With a cleanup function, React **does not** call the callback with `null`; it calls the cleanup instead.

### 11.3 Implicit return gotcha

```jsx
// Now an error in TypeScript, and a bug at runtime:
<div ref={(node) => (instance = node)} />   // returns node: React thinks it's a cleanup fn!

// Fix: use a block body
<div ref={(node) => { instance = node; }} />
```

### 11.4 Stable callback refs

An inline arrow function is a new function each render, so React re-runs cleanup and setup each render. For expensive setup, memoize:

```jsx
const attach = useCallback((node) => {
  const obs = new IntersectionObserver(handle);
  obs.observe(node);
  return () => obs.disconnect();
}, []);

return <div ref={attach} />;
```

### 11.5 Practical example: measuring an element

```jsx
function Measured() {
  const [size, setSize] = useState({ w: 0, h: 0 });

  const ref = useCallback((el) => {
    const ro = new ResizeObserver(([entry]) => {
      const { width, height } = entry.contentRect;
      setSize({ w: width, h: height });
    });
    ro.observe(el);
    return () => ro.disconnect();
  }, []);

  return <div ref={ref}>{size.w} x {size.h}</div>;
}
```

---

## 12. Document Metadata Tags

React 19 supports rendering `<title>`, `<meta>`, and `<link>` **inside any component**. React automatically **hoists** them into the document `<head>`.

```jsx
function BlogPost({ post }) {
  return (
    <article>
      <title>{post.title}</title>
      <meta name="author" content={post.author} />
      <meta name="description" content={post.summary} />
      <link rel="canonical" href={`https://example.com/blog/${post.slug}`} />
      <h1>{post.title}</h1>
      <p>{post.body}</p>
    </article>
  );
}
```

Details:

- Works in client-only apps, with streaming SSR, and with Server Components.
- If multiple components render `<title>`, the last rendered one wins (typically the deepest/most specific route).
- Third-party libraries such as `react-helmet` are no longer required for simple cases.
- Use `<meta>` with `itemProp` for tags inside the body (microdata) which are not hoisted.

### 12.1 Stylesheets with precedence

```jsx
function Widget() {
  return (
    <Suspense fallback="Loading...">
      <link rel="stylesheet" href="/widget.css" precedence="default" />
      <div className="widget">Content</div>
    </Suspense>
  );
}
```

- `precedence` tells React how to order stylesheets and de-duplicate them.
- Suspense waits for the stylesheet to load before revealing the content (prevents a flash of unstyled content).

### 12.2 Async scripts

```jsx
function Map() {
  return (
    <>
      <script async src="https://example.com/map.js" />
      <div id="map" />
    </>
  );
}
```

React de-duplicates identical `async` scripts rendered by many components.

### 12.3 Resource preloading APIs (react-dom)

```jsx
import { prefetchDNS, preconnect, preload, preinit } from "react-dom";

function App() {
  prefetchDNS("https://api.example.com");
  preconnect("https://fonts.gstatic.com");
  preload("https://example.com/font.woff2", { as: "font" });
  preinit("https://example.com/script.js", { as: "script" });
  return <Page />;
}
```

These can be called from anywhere (components, event handlers) and React emits the hints at the best time.

---

## 13. Other React 19 Improvements

### 13.1 Context as a provider

```jsx
const ThemeContext = createContext("");

function App({ children }) {
  return <ThemeContext value="dark">{children}</ThemeContext>;
}
```

### 13.2 Better error reporting

- Hydration mismatch errors now show a single diff message instead of several vague ones.
- New root options: `onCaughtError`, `onUncaughtError`, `onRecoverableError`.

```jsx
createRoot(document.getElementById("root"), {
  onCaughtError: (error, info) => console.error("Caught by boundary", error, info.componentStack),
  onUncaughtError: (error, info) => reportToService(error, info),
}).render(<App />);
```

### 13.3 Custom Elements

React 19 fully supports Web Components: props that exist as properties on the element are set as properties, otherwise as attributes.

### 13.4 Cleanup of useDeferredValue with initial value

```jsx
const deferred = useDeferredValue(value, "");  // initialValue is rendered first, then value
```

### 13.5 Removed APIs (selected)

| Removed | Use instead |
|---------|-------------|
| `propTypes` checks, `defaultProps` on function components | TypeScript or default parameters |
| `ReactDOM.render`, `ReactDOM.hydrate` | `createRoot`, `hydrateRoot` |
| String refs | Callback / object refs |
| `ReactDOM.findDOMNode` | DOM refs |
| `react-test-renderer/shallow` | `@testing-library/react` |

---

## 14. Common Mistakes

1. **Creating a promise inside render for `use`**
   ```jsx
   // Infinite suspend loop in a Client Component
   const data = use(fetch("/api").then((r) => r.json()));
   ```
   Create it outside, cache it, or pass it from a Server Component.

2. **Wrapping `use` in `try/catch`**: it does not work. Use an error boundary or `.catch`.

3. **Calling `useFormStatus` in the form's own component**: `pending` stays `false`.

4. **Forgetting `name` attributes**: `FormData` will be empty.

5. **Expecting `useActionState` action to get only FormData**: its first parameter is `prevState`.

6. **Calling `addOptimistic` outside a transition or action**: it will warn and not work as intended.

7. **Relying on optimistic state as truth**: it reverts as soon as the action settles. Persist the real result in real state.

8. **Using controlled inputs and expecting auto reset**: form reset only affects uncontrolled inputs. Controlled inputs must be reset by your state.

9. **Implicit-return ref callbacks**: `ref={(n) => (x = n)}` returns a value React treats as cleanup.

10. **Mutating state inside the reducer passed to `useOptimistic`**: always return a new value.

11. **Using `useFormStatus` expecting it to read a form in a parent component or sibling**: it only reads the closest ancestor `<form>`.

12. **Conditional hook confusion**: only `use` may be conditional. All other hooks keep the Rules of Hooks.

---

## Quick Cheat Sheet

| API | Import | Purpose | Key point |
|-----|--------|---------|-----------|
| `use(promise)` | `react` | Read a promise during render | Suspends; promise must be stable |
| `use(Context)` | `react` | Read context | Can be conditional |
| `<form action={fn}>` | built in | Run function on submit | Receives `FormData`; auto reset |
| `useActionState(fn, init)` | `react` | State + action + pending | `fn(prev, formData)` |
| `useFormStatus()` | `react-dom` | Parent form status | Must be in a child component |
| `useOptimistic(state, reducer)` | `react` | Instant UI before server confirms | Call inside action/transition |
| `startTransition(async ...)` | `react` | Async Actions | Wrap state updates after `await` |
| `ref` prop | built in | Refs for function components | No `forwardRef` needed |
| Ref cleanup | built in | `return () => ...` from callback ref | Avoid implicit returns |
| `<title>/<meta>/<link>` | built in | Document metadata | Hoisted to `<head>` |
| `<Ctx value>` | built in | Provider shorthand | Replaces `<Ctx.Provider>` |

```jsx
// The canonical modern form
const [state, action, pending] = useActionState(async (prev, fd) => {
  /* validate, mutate */
  return { ok: true };
}, { ok: false });

<form action={action}>
  <input name="x" />
  <SubmitButton />   {/* uses useFormStatus */}
</form>
```

---

## Practice Questions

1. How does `use` differ from other hooks regarding where it can be called?
2. Why does `use(fetch(...))` inside a Client Component render cause problems, and how do you fix it?
3. What arguments does an action passed to `useActionState` receive, and what happens to its return value?
4. Why does `useFormStatus` return `pending: false` when used in the same component that renders the `<form>`?
5. What happens to the optimistic value when the async action finishes or fails?
6. How do you keep the previous UI visible while a new promise is loading with `use`?
7. What happens to uncontrolled inputs after a form action completes, and how can you preserve typed values on a validation error?
8. How does a ref callback cleanup function work, and what bug can an arrow function with an implicit return cause?
9. How does React 19 decide which `<title>` to show when several components render one?
10. In `useActionState`, how are rapid repeated submissions handled?

<details>
<summary>Answers</summary>

1. `use` can be called conditionally and inside loops (after early returns too), while regular hooks must follow the Rules of Hooks. It must still be called during render in a component or custom hook, never in event handlers, effects, or inside `try/catch`.

2. Every render creates a new promise, so React suspends, the promise resolves, the component re-renders, creates yet another new promise, and loops. Fix it by creating the promise in a Server Component and passing it down, using a cache or Suspense-aware library, or storing it with `useMemo`/`useState`/a module-level cache keyed by input.

3. It receives `(previousState, formData)`. The value it returns (or resolves to) becomes the new `state`. The first call receives the `initialState`.

4. The hook reads the status of a form that is an **ancestor** of the calling component. The component that renders the form is not inside it, so there is no parent form to observe. Extract the button into a child component, or use `isPending` from `useActionState`.

5. When the action or transition settles (success or failure), React discards the optimistic value and renders the real `state` passed as the first argument. On success the real state should already include the saved data; on failure the UI reverts automatically, and you should show an error separately.

6. Update the promise state inside `startTransition` (or `useTransition`). React keeps showing the old content, and `isPending` can be used for a dim/spinner effect, instead of re-showing the Suspense fallback.

7. Uncontrolled inputs are reset automatically after a successful action. To preserve typed values after an error, return the submitted values from the action (via `useActionState`) and use them as `defaultValue`s; controlled inputs are unaffected by the reset.

8. The callback runs when the node attaches and may return a function that React runs when it detaches (or the ref changes), similar to effect cleanup; React then no longer calls the ref with `null`. An arrow function such as `(n) => (x = n)` implicitly returns the node, which React would treat as a cleanup function and attempt to call; use a block body.

9. It renders them all but hoists them to `<head>`, and the last one rendered (usually the most deeply nested, most specific component) wins.

10. React queues the calls and runs them sequentially; each one receives the state returned by the previous call, so `prevState` is always consistent.

</details>
