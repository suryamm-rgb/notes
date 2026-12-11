# Rules of Hooks (React)

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why There Are Rules](#1-why-there-are-rules)
2. [Call Hooks at the Top Level](#2-call-hooks-at-the-top-level)
3. [Call Hooks Before Any Early Returns](#3-call-hooks-before-any-early-returns)
4. [Do Not Call Hooks Inside Loops](#4-do-not-call-hooks-inside-loops)
5. [Do Not Call Hooks Inside Conditions](#5-do-not-call-hooks-inside-conditions)
6. [Do Not Call Hooks Inside Nested Functions](#6-do-not-call-hooks-inside-nested-functions)
7. [Only Call Hooks From React Functions](#7-only-call-hooks-from-react-functions)
8. [Custom Hooks Must Start With use](#8-custom-hooks-must-start-with-use)
9. [Keep Hook Order Same Between Renders](#9-keep-hook-order-same-between-renders)
10. [Do Not Call Hooks Based on Props or State](#10-do-not-call-hooks-based-on-props-or-state)
11. [Keep Hooks Easy to Find](#11-keep-hooks-easy-to-find)
12. [The use API Exception](#12-the-use-api-exception)
13. [Enforcing the Rules with ESLint](#13-enforcing-the-rules-with-eslint)
14. [Related Rules of React](#14-related-rules-of-react)
15. [Summary](#15-summary)
16. [Quick Cheat Sheet](#quick-cheat-sheet)
17. [Practice Questions](#practice-questions)

---

## 1. Why There Are Rules

Hooks look like ordinary functions, but React depends on how and where you call them. React does not know the **names** of your state variables. It identifies each hook by its **position in the call order** during a render.

Simplified model: each component instance owns an ordered list of hook slots.

```jsx
function Profile() {
  const [name, setName] = useState("Asha");   // slot 0
  const [age, setAge] = useState(29);         // slot 1
  useEffect(() => { /* ... */ }, [name]);     // slot 2
  const ref = useRef(null);                   // slot 3
  return <p>{name}</p>;
}
```

```
Render 1                       Render 2 (same order)
slot 0: useState  -> "Asha"    slot 0: useState  -> returns stored "Asha"
slot 1: useState  -> 29        slot 1: useState  -> returns stored 29
slot 2: useEffect              slot 2: useEffect -> compares deps with stored deps
slot 3: useRef                 slot 3: useRef    -> returns the same ref object
```

If the order changes between renders, React hands the wrong stored value to the wrong hook (a state value ends up in an effect slot, and so on), which causes crashes or silently wrong data. All the rules below exist to guarantee **the same hooks, called in the same order, on every render**.

There are two core ideas:

1. **Only call hooks at the top level** (not inside loops, conditions, or nested functions).
2. **Only call hooks from React functions** (components and custom hooks).

The ten rules below are the practical consequences.

---

## 2. Call Hooks at the Top Level

Hooks should always be called at the top level of a React component.

Do not place hooks inside conditions, loops, or nested functions.

```jsx
// Correct: all hooks at the top level of the component body
function Cart({ items }) {
  const [open, setOpen] = useState(false);
  const total = useMemo(() => items.reduce((s, i) => s + i.price, 0), [items]);

  useEffect(() => {
    document.title = `Cart (${items.length})`;
  }, [items.length]);

  return <button onClick={() => setOpen(!open)}>{total}</button>;
}
```

"Top level" means the outermost scope of the component or custom hook function, before any `if`, `for`, `try`, callback, or other block that could change how many hooks run.

```jsx
// Wrong: hook hidden in a block
function Bad({ show }) {
  if (show) {
    const [x, setX] = useState(0); // not top level
  }
}
```

---

## 3. Call Hooks Before Any Early Returns

Hooks must run before any return statement.

Wrong:

```jsx
if(!user){
 return <Login />
}

const [name,setName] = useState("");
```

Correct:

```jsx
const [name,setName] = useState("");

if(!user){
 return <Login />
}
```

Why: on a render where `user` is missing the component returns early and `useState` is never called, so the hook count differs from a render where `user` exists. React reports "Rendered fewer hooks than expected" (or "more hooks than during the previous render").

A complete example:

```jsx
function Account({ user }) {
  // 1. All hooks first
  const [name, setName] = useState(user?.name ?? "");
  const [editing, setEditing] = useState(false);

  useEffect(() => {
    setName(user?.name ?? "");
  }, [user]);

  // 2. Early returns after all hooks
  if (!user) {
    return <Login />;
  }

  // 3. Normal rendering
  return editing ? (
    <input value={name} onChange={(e) => setName(e.target.value)} />
  ) : (
    <p onClick={() => setEditing(true)}>{name}</p>
  );
}
```

Alternative design: split the component so each part has its own unconditional hooks.

```jsx
function Account({ user }) {
  if (!user) return <Login />;
  return <AccountDetails user={user} />;   // hooks live here, always called when this renders
}

function AccountDetails({ user }) {
  const [name, setName] = useState(user.name);
  return <input value={name} onChange={(e) => setName(e.target.value)} />;
}
```

---

## 4. Do Not Call Hooks Inside Loops

Never call hooks inside for loops, while loops, or array methods like map.

```jsx
// Wrong: number of hooks depends on the array length
function Bad({ items }) {
  const states = [];
  for (let i = 0; i < items.length; i++) {
    states.push(useState(false)); // hook count changes when items changes
  }
}

// Wrong: inside map
{items.map((item) => {
  const [liked, setLiked] = useState(false); // not allowed
  return <li key={item.id}>{item.name}</li>;
})}
```

Fix: extract the repeated part into its own component. Each component instance has its own hook list.

```jsx
function Item({ item }) {
  const [liked, setLiked] = useState(false);    // allowed: top level of Item
  return (
    <li>
      {item.name}
      <button onClick={() => setLiked(!liked)}>{liked ? "Liked" : "Like"}</button>
    </li>
  );
}

function List({ items }) {
  return <ul>{items.map((item) => <Item key={item.id} item={item} />)}</ul>;
}
```

Alternative when the state is one structure: store everything in a single state value.

```jsx
function List({ items }) {
  const [likedIds, setLikedIds] = useState(() => new Set());

  function toggle(id) {
    setLikedIds((prev) => {
      const next = new Set(prev);
      next.has(id) ? next.delete(id) : next.add(id);
      return next;
    });
  }
  // ...
}
```

---

## 5. Do Not Call Hooks Inside Conditions

Do not use hooks inside if, else, or switch blocks.

This includes the ternary operator, `&&`, `||`, and `??` short circuits that decide whether a hook runs.

```jsx
// Wrong
function Bad({ enabled }) {
  if (enabled) {
    useEffect(() => {});            // sometimes called, sometimes not
  }

  const value = enabled ? useContext(ThemeContext) : null;  // also conditional
  const other = enabled && useMemo(() => compute(), []);    // also conditional
}

// Wrong: switch
switch (type) {
  case "a":
    useState(0);
    break;
}
```

Fixes:

```jsx
// 1. Always call the hook, branch on the result
function Good({ enabled }) {
  const theme = useContext(ThemeContext);       // always called
  const value = enabled ? theme : null;         // condition applied afterwards
}

// 2. Put the condition INSIDE the hook callback
useEffect(() => {
  if (!enabled) return;
  const id = setInterval(tick, 1000);
  return () => clearInterval(id);
}, [enabled]);

// 3. Render different components for different cases (each has its own hooks)
return type === "a" ? <TypeA /> : <TypeB />;
```

---

## 6. Do Not Call Hooks Inside Nested Functions

Hooks should not be inside event handlers or inner functions.

```jsx
// Wrong: hook called inside an event handler
function Bad() {
  function handleClick() {
    const [count, setCount] = useState(0);   // invalid: runs only when clicked
  }
  return <button onClick={handleClick}>Go</button>;
}

// Wrong: inside a callback passed to another function
useEffect(() => {
  const x = useRef(null);                    // invalid: effect callbacks are nested functions
}, []);

// Wrong: inside setTimeout, promise callbacks, array callbacks
setTimeout(() => {
  useContext(ThemeContext);                  // invalid
}, 1000);

// Wrong: inside useMemo or useCallback callbacks
const value = useMemo(() => useContext(Ctx), []);  // invalid
```

Correct: call the hook at the top level and use its result inside the nested function.

```jsx
function Good() {
  const [count, setCount] = useState(0);        // top level
  const theme = useContext(ThemeContext);       // top level

  function handleClick() {
    setCount((c) => c + 1);                     // using the setter is fine
    console.log(theme);                         // using the value is fine
  }

  return <button onClick={handleClick}>{count}</button>;
}
```

Remember the distinction: you **call** hooks at the top level, but you can **use their results** (state values, setters, refs, dispatch) anywhere.

Class components also cannot use hooks: hooks inside `render()` or class methods throw an error.

---

## 7. Only Call Hooks From React Functions

Hooks can only be used inside:

-   Functional components
-   Custom hooks

```jsx
// Wrong: ordinary helper function
function getUser() {
  const [user] = useState(null);      // not a component or custom hook
  return user;
}

// Correct: make it a custom hook (name starts with "use")
function useUser() {
  const [user] = useState(null);
  return user;
}
```

Not allowed:

- Regular JavaScript functions and utility modules.
- Class components (`render`, lifecycle methods).
- Event handlers, timers, or callbacks (see section 6).
- Module top level, outside any function.
- Inside `try`/`catch`/`finally` blocks is discouraged (and the `use` API cannot be used in try/catch).

A component must be called by React (as `<Comp />`), not invoked manually:

```jsx
// Wrong: calling a component as a plain function merges its hooks into the caller's list
return <div>{Child()}</div>;

// Correct
return <div><Child /></div>;
```

Likewise, never pass a hook as a value to be called later (`const h = useState; h(0)` inside conditions, or storing hooks in objects): the linter cannot track it and it usually breaks the call order.

---

## 8. Custom Hooks Must Start With "use"

Example:

```jsx
function useAuth(){

}
```

React recognizes custom hooks using the use prefix.

More precisely: the **linter** (and humans reading the code) recognise hooks by the prefix. React itself only cares that built-in hooks are called in a stable order, but without the prefix the ESLint plugin cannot check your function, and other developers cannot tell that it is unsafe to call conditionally.

A realistic custom hook:

```jsx
function useAuth() {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const unsubscribe = authService.onChange((u) => {
      setUser(u);
      setLoading(false);
    });
    return unsubscribe;
  }, []);

  return { user, loading };
}

function Navbar() {
  const { user, loading } = useAuth();      // a custom hook obeys the same rules
  if (loading) return <Spinner />;
  return <p>{user ? user.name : "Guest"}</p>;
}
```

Naming guidance:

| Name                 | Is it a hook?                                                               |
| -------------------- | --------------------------------------------------------------------------- |
| `useAuth`            | Yes: calls hooks, starts with `use`                                         |
| `useOnlineStatus`    | Yes                                                                         |
| `getAuth`            | No: it must not call hooks                                                  |
| `useFormatDate(d)`   | Avoid: if it calls no hooks, name it `formatDate` so callers may use it anywhere |
| `UseAuth`            | Wrong casing: uppercase names are treated as components                     |

Capitalised names are components (`<Profile />`), `use` + capital letter names are hooks (`useProfile`).

---

## 9. Keep Hook Order Same Between Renders

React tracks hooks by their order.

Do not add or remove hooks conditionally.

```jsx
// Render 1 (loggedIn = true)         // Render 2 (loggedIn = false)
useState("a")  -> slot 0              useState("a")  -> slot 0
useEffect(...) -> slot 1              (skipped)
useState("b")  -> slot 2              useState("b")  -> slot 1  <- React gives it the effect's slot
```

The result is an error such as:

- "React has detected a change in the order of Hooks called by Component."
- "Rendered fewer hooks than expected. This may be caused by an accidental early return statement."
- "Rendered more hooks than during the previous render."

Things that quietly break the order:

1. Early `return` before a hook (section 3).
2. Hooks inside `if`, loops, or `try` (sections 4 and 5).
3. Hooks called a different number of times depending on props (for example `Array(n).fill().map(useX)`).
4. Dynamically choosing which hook to call (`const useX = flag ? useA : useB; useX();`). If the two hooks call different built-ins internally, the order differs.

The rule applies to the **sequence of calls**, not to the values. Changing dependency arrays, state values, or props between renders is fine. Changing **which hooks are called** is not.

Fix pattern: keep the call, move the decision inside.

```jsx
function Good({ loggedIn }) {
  const [a] = useState("a");
  useEffect(() => {
    if (!loggedIn) return;
    /* only when logged in */
  }, [loggedIn]);
  const [b] = useState("b");
}
```

When a whole different set of hooks is needed, change the component identity so React starts a new instance with its own list:

```jsx
return loggedIn ? <MemberView /> : <GuestView />;  // each has its own stable hook list
// or force a fresh instance: <Form key={mode} mode={mode} />
```

---

## 10. Do Not Call Hooks Based on Props or State

Wrong:

```jsx
if(isLoggedIn){
 useEffect(()=>{})
}
```

Correct:

```jsx
useEffect(()=>{

 if(isLoggedIn){

 }

},[isLoggedIn])
```

The condition belongs **inside** the effect, and the variable it uses is listed in the dependency array so the effect re-runs when it changes.

More examples of moving the condition inside:

```jsx
// Fetch only when an id exists
useEffect(() => {
  if (!userId) return;                         // condition inside
  let ignore = false;
  fetch(`/api/users/${userId}`)
    .then((r) => r.json())
    .then((data) => { if (!ignore) setUser(data); });
  return () => { ignore = true; };
}, [userId]);

// Memo with a conditional result, not a conditional hook
const filtered = useMemo(() => {
  if (!query) return items;
  return items.filter((i) => i.name.includes(query));
}, [items, query]);

// Event listener only while a modal is open
useEffect(() => {
  if (!open) return;
  const onKey = (e) => e.key === "Escape" && setOpen(false);
  window.addEventListener("keydown", onKey);
  return () => window.removeEventListener("keydown", onKey);
}, [open]);
```

Props or state may change the **result** of hooks and the **behaviour inside** callbacks, but never **whether** a hook is called.

---

## 11. Keep Hooks Easy to Find

Prefer keeping hooks near the top of the component.

Example:

```jsx
function App(){

 const [user,setUser] = useState(null);
 const [loading,setLoading] = useState(false);

 useEffect(()=>{

 },[])

 return <div />

}
```

This is a style guideline rather than an error condition, but it makes the other rules easy to follow and verify at a glance.

Suggested layout inside a component:

```jsx
function Dashboard({ id }) {
  // 1. Context and router hooks
  const theme = useContext(ThemeContext);
  // 2. State
  const [data, setData] = useState(null);
  const [error, setError] = useState(null);
  // 3. Refs
  const containerRef = useRef(null);
  // 4. Derived values (memo)
  const title = useMemo(() => formatTitle(data), [data]);
  // 5. Callbacks
  const refresh = useCallback(() => load(id), [id]);
  // 6. Effects
  useEffect(() => { refresh(); }, [refresh]);

  // 7. Early returns (after ALL hooks)
  if (error) return <ErrorView error={error} />;

  // 8. Event handlers and render helpers, then JSX
  return <section ref={containerRef} className={theme}>{title}</section>;
}
```

Extract groups of related hooks into custom hooks when the component grows:

```jsx
function Dashboard({ id }) {
  const { data, error, refresh } = useDashboardData(id);
  // ...
}
```

---

## 12. The use API Exception

React 19 adds `use`, which reads a promise or a context during render. Unlike hooks, `use` **can** be called inside conditions and loops, and after early returns. It still must be called inside a component or a hook, and not inside `try`/`catch`.

```jsx
import { use } from "react";

function Theme({ show }) {
  if (!show) return null;
  const theme = use(ThemeContext);           // allowed after an early return
  return <p>{theme}</p>;
}
```

All other hooks (`useState`, `useEffect`, `useContext`, and so on) keep the rules in this note.

---

## 13. Enforcing the Rules with ESLint

The official plugin catches violations while you type.

```bash
npm install -D eslint-plugin-react-hooks
```

```js
// eslint.config.js (flat config)
import reactHooks from "eslint-plugin-react-hooks";

export default [
  {
    plugins: { "react-hooks": reactHooks },
    rules: {
      "react-hooks/rules-of-hooks": "error",   // enforces everything in this note
      "react-hooks/exhaustive-deps": "warn",   // checks dependency arrays
    },
  },
];
```

| Rule                              | Checks                                                                  |
| --------------------------------- | ----------------------------------------------------------------------- |
| `react-hooks/rules-of-hooks`      | Hooks only at the top level, only in components or custom hooks         |
| `react-hooks/exhaustive-deps`     | Every reactive value used inside an effect, memo, or callback is a dependency |

Vite's React template enables both. Do not disable the rules with `// eslint-disable-next-line`; restructure the code instead.

Typical error messages:

- "React Hook "useState" is called conditionally. React Hooks must be called in the exact same order in every component render."
- "React Hook "useState" is called in function "getUser" that is neither a React function component nor a custom React Hook function."
- "React Hook "useEffect" may be executed more than once. Possibly because it is called in a loop."
- "React Hook "useState" is called in function "handleClick"... "

---

## 14. Related Rules of React

Rules of Hooks are one part of the broader "Rules of React":

1. **Components and hooks must be pure**: same inputs give the same output; no side effects during render.
2. **React calls components and hooks**: never call component functions directly, never pass hooks around as regular values.
3. **Rules of Hooks**: the rules in this note.
4. **Do not mutate props, state, or values returned from hooks.** Treat them as immutable snapshots.
5. **Side effects live in event handlers or effects**, not in the render body.

Following them lets the React Compiler and concurrent features optimise your code safely.

---

## 15. Summary

| Rule                           | Reason                           |
| ------------------------------ | -------------------------------- |
| Top level only                 | Keeps hook order stable          |
| Before return                  | Hooks run every render           |
| No loops                       | Prevents different hook counts   |
| No conditions                  | Prevents changing order          |
| No nested functions            | Keeps React lifecycle control    |
| Only components/custom hooks   | React manages hooks              |
| Custom hooks use use prefix    | React identifies hooks           |
| Same order every render        | React tracks state correctly     |

Mental checklist before writing a hook call:

1. Am I inside a component or a custom hook?
2. Is this call at the very top level of that function?
3. Are all earlier lines hooks, plain declarations, or code that never returns early?
4. Would the same hooks run, in the same order, on every render?

---

## Quick Cheat Sheet

```jsx
// Allowed
function Comp() {
  const [a, setA] = useState(0);        // top level
  const ref = useRef(null);             // top level
  useEffect(() => {
    if (a > 0) { /* condition INSIDE */ }
  }, [a]);
  if (a > 100) return null;             // early return AFTER all hooks
  return <div ref={ref} />;
}

function useThing() { return useState(0); }   // custom hook: "use" prefix

// Not allowed
// if (x) useState(0);                  // condition
// for (...) useEffect(...);            // loop
// items.map(() => useRef());           // callback
// function handler() { useState(); }   // nested function
// class A { render() { useState(); } } // class component
// function helper() { useState(); }    // not a component or hook
// if (!user) return null; useState();  // after an early return
```

| Question                                  | Answer                                   |
| ----------------------------------------- | ---------------------------------------- |
| Where can hooks be called?                | Top level of components and custom hooks |
| Can I put a condition around a hook?      | No: put the condition inside the hook's callback |
| Hook needed per list item?                | Extract an `Item` component              |
| Hook after early return?                  | No: move all hooks above the return      |
| Exception?                                | `use` (React 19) may be conditional      |
| Tool that enforces it?                    | `eslint-plugin-react-hooks`              |

---

## Practice Questions

**1. Why does React require hooks to be called in the same order every render?**

<details>
<summary>Answer</summary>

React stores hook data in an ordered list per component instance and matches each call to a slot by position, not by name. If the order or count changes, calls receive the wrong stored values, which corrupts state or throws an error.

</details>

**2. What is wrong with this code and how do you fix it?**

```jsx
function Profile({ user }) {
  if (!user) return <Login />;
  const [name, setName] = useState(user.name);
  return <p>{name}</p>;
}
```

<details>
<summary>Answer</summary>

`useState` is skipped on renders where `user` is falsy, so the hook count changes. Either move the `useState` above the early return (using `user?.name ?? ""`), or split into `Profile` (does the check) and `ProfileDetails` (owns the hooks).

</details>

**3. How do you give each item in a list its own state if hooks cannot be called in `map`?**

<details>
<summary>Answer</summary>

Extract the item into its own component and call `useState` at its top level, then render `<Item key={id} />` in the `map`. Each component instance has its own hook list. Alternatively keep one state value (such as a Set or object keyed by id) in the parent.

</details>

**4. How should you run an effect only when `isLoggedIn` is true?**

<details>
<summary>Answer</summary>

Always call `useEffect`, and put the condition inside the callback: `useEffect(() => { if (!isLoggedIn) return; ... }, [isLoggedIn]);`.

</details>

**5. Can a hook be called inside an event handler such as `onClick`? What can you do there instead?**

<details>
<summary>Answer</summary>

No, handlers are nested functions that run outside rendering. Call the hook at the top level of the component and use its result (value, setter, dispatch, ref) inside the handler.

</details>

**6. Where can hooks legally be called?**

<details>
<summary>Answer</summary>

Only in function components and in custom hooks (functions whose names start with `use`), always at their top level. Not in regular functions, classes, handlers, timers, or at module level.

</details>

**7. Why must custom hooks start with `use`?**

<details>
<summary>Answer</summary>

The prefix lets the ESLint plugin and developers identify the function as a hook, so the Rules of Hooks are checked inside it and callers know not to call it conditionally. A function that calls hooks but lacks the prefix escapes these checks.

</details>

**8. Which error message signals an early return before hooks?**

<details>
<summary>Answer</summary>

"Rendered fewer hooks than expected. This may be caused by an accidental early return statement." (and "Rendered more hooks than during the previous render" for the opposite case).

</details>

**9. Is calling `use(promise)` inside an `if` allowed in React 19? Why is it different from `useContext`?**

<details>
<summary>Answer</summary>

Yes. `use` is a special API that does not rely on a fixed slot order, so it may be called conditionally or in loops (but not in try/catch, and still only inside components or hooks). `useContext` and the other hooks must follow the Rules of Hooks.

</details>

**10. Which two ESLint rules come with `eslint-plugin-react-hooks` and what does each check?**

<details>
<summary>Answer</summary>

`react-hooks/rules-of-hooks` (error) enforces where and how hooks are called. `react-hooks/exhaustive-deps` (warning) checks that every reactive value used in `useEffect`, `useMemo`, and `useCallback` appears in the dependency array.

</details>
