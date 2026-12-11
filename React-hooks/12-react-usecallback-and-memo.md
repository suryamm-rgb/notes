# React useCallback and React.memo

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Functions Cause Re-renders](#1-why-functions-cause-re-renders)
2. [How React Decides to Re-render](#2-how-react-decides-to-re-render)
3. [React.memo Basics](#3-reactmemo-basics)
4. [The Problem With Function Props](#4-the-problem-with-function-props)
5. [useCallback Syntax and Basics](#5-usecallback-syntax-and-basics)
6. [useCallback Is useMemo for Functions](#6-usecallback-is-usememo-for-functions)
7. [Using useCallback and React.memo Together](#7-using-usecallback-and-reactmemo-together)
8. [Dependencies and Stale Closures](#8-dependencies-and-stale-closures)
9. [Functional Updates to Keep Callbacks Stable](#9-functional-updates-to-keep-callbacks-stable)
10. [The Latest Ref Pattern and useEffectEvent](#10-the-latest-ref-pattern-and-useeffectevent)
11. [Custom Comparators in React.memo](#11-custom-comparators-in-reactmemo)
12. [useCallback in Custom Hooks and Effects](#12-usecallback-in-custom-hooks-and-effects)
13. [memo With Children and Context](#13-memo-with-children-and-context)
14. [Common Mistakes](#14-common-mistakes)
15. [Profiling to Find Real Problems](#15-profiling-to-find-real-problems)
16. [When to Skip All of This](#16-when-to-skip-all-of-this)
17. [React Compiler Note](#17-react-compiler-note)
18. [Full Example Optimized Todo App](#18-full-example-optimized-todo-app)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. Why Functions Cause Re-renders

In JavaScript, every time a function expression is evaluated, a brand new function object is created.

```js
const a = () => {};
const b = () => {};
a === b; // false: two different function objects, even with identical code

function makeHandler() {
  return () => console.log("hi");
}
makeHandler() === makeHandler(); // false
```

A React function component is just a function that runs on **every render**. Every function declared inside its body is recreated each time.

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  // A new function object on every render of Parent
  const handleSave = () => {
    console.log("saved");
  };

  return <Child onSave={handleSave} />;
}
```

From `Child`'s point of view, `onSave` is a different value on every render of `Parent`. For plain children this is harmless. It only becomes a problem when something downstream compares props by reference, which is exactly what `React.memo`, `useEffect` dependency arrays, and `useMemo` do.

---

## 2. How React Decides to Re-render

Understanding the default behaviour is the foundation of everything in this note.

**Rule: when a component renders, React renders all of its children recursively, regardless of whether their props changed.**

```jsx
function Parent() {
  const [count, setCount] = useState(0);
  return (
    <>
      <button onClick={() => setCount(count + 1)}>{count}</button>
      <Child />  {/* re-renders every time Parent does, even with no props */}
    </>
  );
}

function Child() {
  console.log("Child rendered");
  return <p>I take no props</p>;
}
```

A component re-renders when:

1. Its own state changes (`setState`, `dispatch`).
2. Its parent re-renders (default behaviour, props are not even compared).
3. A context it consumes changes value.
4. A store it subscribes to via `useSyncExternalStore` changes.

"Re-render" means React **calls the component function again** and diffs the output. It does not mean the DOM is touched. If the output is identical, no DOM updates happen. Re-rendering is usually fast; it is only a problem when a component is expensive or when there are thousands of them.

`React.memo` changes rule 2 for a given component: it adds a prop comparison before re-rendering.

---

## 3. React.memo Basics

`memo` wraps a component and tells React: **skip re-rendering this component if its props are shallowly equal to the previous props.**

```jsx
import { memo } from "react";

const Child = memo(function Child({ name }) {
  console.log("Child rendered:", name);
  return <p>Hello {name}</p>;
});

function Parent() {
  const [count, setCount] = useState(0);
  return (
    <>
      <button onClick={() => setCount((c) => c + 1)}>Clicked {count}</button>
      {/* name is the string "Ada" each time: shallow-equal, so Child is skipped */}
      <Child name="Ada" />
    </>
  );
}
```

### Shallow comparison

Each prop is compared with `Object.is`:

```js
// prev props: { name: "Ada", user: userObj, onSave: fnA }
// next props: { name: "Ada", user: userObj, onSave: fnB }
// name: equal. user: equal (same reference). onSave: different reference -> re-render
```

| Prop type | Compared by | Stable across parent renders when... |
| --- | --- | --- |
| string, number, boolean | value | value is the same |
| object, array | reference | same reference (state, memoized, or module constant) |
| function | reference | same reference (`useCallback`, module function, setState) |
| JSX element (`children`) | reference | the parent that created it did not re-render |

### Important properties of memo

- It is a **performance optimization only**. React may still re-render a memoized component in some cases (and may in future skip even more). Do not depend on it for correctness.
- A memoized component **still re-renders when its own state changes** or when a context it uses changes. Props comparison only gates re-renders caused by the parent.
- It does nothing for components whose props always change.
- It has a small cost: the comparison on every parent render. Wrap components where skipping is likely and meaningful.

### Syntax variants

```jsx
// 1. Wrapping a named function (preferred: good name in DevTools)
const Row = memo(function Row({ item }) {
  return <li>{item.name}</li>;
});

// 2. Wrapping an arrow function (name inferred from the variable in many toolchains)
const Row2 = memo(({ item }) => <li>{item.name}</li>);

// 3. Wrapping an existing component at export
function Row3({ item }) {
  return <li>{item.name}</li>;
}
export default memo(Row3);
```

---

## 4. The Problem With Function Props

Combine `memo` with a function prop and the memoization silently fails.

```jsx
const Button = memo(function Button({ onClick, label }) {
  console.log("Button render:", label);
  return <button onClick={onClick}>{label}</button>;
});

function Toolbar() {
  const [count, setCount] = useState(0);
  const [text, setText] = useState("");

  // New function every render of Toolbar
  const handleClick = () => setCount((c) => c + 1);

  return (
    <>
      <input value={text} onChange={(e) => setText(e.target.value)} />
      {/* Every keystroke re-renders Toolbar, creates a new handleClick,
          and Button re-renders even though it is memoized. */}
      <Button onClick={handleClick} label={`Count ${count}`} />
    </>
  );
}
```

The memo check sees `onClick` changed (`fnOld !== fnNew`) and decides to re-render. The memoization wrapper is wasted work.

To fix this, the function needs a **stable identity** across renders. That is what `useCallback` provides.

---

## 5. useCallback Syntax and Basics

```jsx
import { useCallback } from "react";

const memoizedFn = useCallback(fn, dependencies);
```

- `fn`: the function you want to cache. It can take any arguments and return anything.
- `dependencies`: the array of reactive values the function reads.
- Returns: during the first render, the `fn` you passed. On later renders, either the same cached function (if dependencies are unchanged) or the new `fn` you passed in this render (if they changed).

Note carefully: `useCallback` does **not call** the function. It returns the function (cached or new).

```jsx
function Toolbar() {
  const [count, setCount] = useState(0);
  const [text, setText] = useState("");

  const handleClick = useCallback(() => {
    setCount((c) => c + 1);
  }, []); // setCount is stable; the updater form needs no `count`

  return (
    <>
      <input value={text} onChange={(e) => setText(e.target.value)} />
      {/* Typing re-renders Toolbar, but handleClick keeps the same reference,
          so the memoized Button is skipped. */}
      <Button onClick={handleClick} label={`Count ${count}`} />
    </>
  );
}
```

The `label` prop changes when `count` changes, so Button re-renders then (correctly), but not while typing.

---

## 6. useCallback Is useMemo for Functions

These two lines are equivalent:

```jsx
const fn1 = useCallback(() => doSomething(a), [a]);
const fn2 = useMemo(() => () => doSomething(a), [a]);
```

`useCallback(fn, deps)` is a convenience for `useMemo(() => fn, deps)`. Both:

- Cache the **result** between renders (`useMemo` caches a value, `useCallback` caches the function itself).
- Compare dependencies with `Object.is`.
- Store only the latest entry.
- Can be discarded by React in some situations. Use them as optimizations only.

Simplified implementation:

```js
function useCallback(fn, deps) {
  const hook = getHookSlot();
  if (hook.deps && depsEqual(deps, hook.deps)) return hook.fn;
  hook.fn = fn;
  hook.deps = deps;
  return fn;
}
```

An important consequence: the function **is still created on every render** (the arrow function expression is evaluated). `useCallback` does not avoid creation; it avoids *passing a new identity* to children and hooks. The savings come from downstream skipping, not from cheaper creation.

---

## 7. Using useCallback and React.memo Together

Neither tool is useful alone for this scenario. Together they form the standard pattern.

| Combination | Effect |
| --- | --- |
| `useCallback` without `memo` on the child | No benefit for child re-renders (child re-renders with parent anyway) |
| `memo` child with an inline function prop | memo is defeated (new function each render) |
| `memo` child with a `useCallback` prop | Child is skipped when other props are equal |

```jsx
import { memo, useCallback, useState } from "react";

const Item = memo(function Item({ item, onToggle }) {
  console.log("Item render:", item.id);
  return (
    <li
      onClick={() => onToggle(item.id)}
      style={{ textDecoration: item.done ? "line-through" : "none" }}
    >
      {item.text}
    </li>
  );
});

export default function TodoList() {
  const [todos, setTodos] = useState([
    { id: 1, text: "Learn memo", done: false },
    { id: 2, text: "Learn useCallback", done: false },
    { id: 3, text: "Profile first", done: false },
  ]);
  const [filter, setFilter] = useState("");

  // Stable identity: uses the functional updater so it needs no dependencies
  const handleToggle = useCallback((id) => {
    setTodos((prev) =>
      prev.map((t) => (t.id === id ? { ...t, done: !t.done } : t))
    );
  }, []);

  return (
    <>
      <input value={filter} onChange={(e) => setFilter(e.target.value)} />
      <ul>
        {todos.map((t) => (
          // Toggling one todo: setTodos produces a new array but only the
          // changed todo has a new object; other Items receive the same
          // `item` reference and the same `onToggle`, so they are skipped.
          <Item key={t.id} item={t} onToggle={handleToggle} />
        ))}
      </ul>
    </>
  );
}
```

What each action causes:

| Action | TodoList renders | Items that render |
| --- | --- | --- |
| Type into filter | yes | none (props unchanged) |
| Toggle todo 2 | yes | only Item 2 |

Notice the pattern: the callback takes an **id argument** instead of being created per item (`() => toggle(t.id)` inside the map would be a new function per item per render and defeat memo). The child calls `onToggle(item.id)` itself.

---

## 8. Dependencies and Stale Closures

A cached function **closes over** the values from the render in which it was created. If a dependency is missing, the function keeps using old values forever.

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  // BUG: empty deps. `count` inside is always 0 (the value from the first render).
  const logCount = useCallback(() => {
    console.log("count is", count); // always logs 0
  }, []);

  // CORRECT
  const logCountFixed = useCallback(() => {
    console.log("count is", count);
  }, [count]); // new function whenever count changes

  return (
    <>
      <button onClick={() => setCount(count + 1)}>+</button>
      <button onClick={logCount}>Log (stale)</button>
      <button onClick={logCountFixed}>Log (fresh)</button>
    </>
  );
}
```

Rules:

- List every reactive value used in the function: props, state, and any variable or function declared in the component body.
- Do not disable `react-hooks/exhaustive-deps`. If the lint rule fights you, restructure code.
- If a dependency is itself an unstable function, it propagates: the parent callback changes every render too, unless that dependency is also stabilized.

```jsx
function Form({ userId }) {
  const validate = (v) => v.length > 3;            // new each render

  // Because `validate` is unstable, `submit` is recreated every render:
  const submit = useCallback(
    (value) => {
      if (validate(value)) save(userId, value);
    },
    [userId, validate]
  );
}

// Fix: move `validate` out of the component (it uses no props/state)
const validate = (v) => v.length > 3;
function FormFixed({ userId }) {
  const submit = useCallback(
    (value) => {
      if (validate(value)) save(userId, value);
    },
    [userId] // module-level function is not a dependency
  );
}
```

---

## 9. Functional Updates to Keep Callbacks Stable

A frequent reason callbacks change identity is that they read state. If the callback only needs the state to compute the next state, use the **updater form** and drop the dependency.

```jsx
// Unstable: depends on todos, new callback whenever todos changes
const addTodo = useCallback(
  (text) => {
    setTodos([...todos, { id: crypto.randomUUID(), text, done: false }]);
  },
  [todos]
);

// Stable: reads latest state through the updater
const addTodoStable = useCallback((text) => {
  setTodos((prev) => [...prev, { id: crypto.randomUUID(), text, done: false }]);
}, []);
```

The same idea applies to `useReducer`: `dispatch` is stable, so callbacks built only from dispatch never need to change.

```jsx
function reducer(state, action) {
  switch (action.type) {
    case "add":
      return [...state, action.todo];
    case "toggle":
      return state.map((t) => (t.id === action.id ? { ...t, done: !t.done } : t));
    default:
      return state;
  }
}

function App() {
  const [todos, dispatch] = useReducer(reducer, []);
  const onToggle = useCallback((id) => dispatch({ type: "toggle", id }), []); // stable
  return <TodoList todos={todos} onToggle={onToggle} />;
}
```

Reducers are an excellent tool here: moving logic into the reducer removes dependencies from callbacks.

---

## 10. The Latest Ref Pattern and useEffectEvent

Sometimes a callback must read the **latest** values but you do not want its identity to change. For example, a stable listener that calls the newest handler.

### Latest ref pattern

```jsx
import { useCallback, useEffect, useRef } from "react";

function useLatest(value) {
  const ref = useRef(value);
  useEffect(() => {
    ref.current = value; // update after commit
  });
  return ref;
}

function Tracker({ onMove }) {
  const onMoveRef = useLatest(onMove);

  // Identity never changes, but always calls the freshest onMove
  const stableMove = useCallback((e) => {
    onMoveRef.current(e);
  }, [onMoveRef]);

  useEffect(() => {
    window.addEventListener("mousemove", stableMove);
    return () => window.removeEventListener("mousemove", stableMove);
  }, [stableMove]); // subscribes once
  return null;
}
```

Never write to `ref.current` during render for this purpose in concurrent React; doing it in an effect (or layout effect) is the safe choice.

### useEffectEvent

React provides `useEffectEvent` (stable as of React 19.2) for exactly this need: a function that always sees the latest props and state but is **not reactive**, so it is excluded from effect dependencies.

```jsx
import { useEffect, useEffectEvent } from "react";

function Page({ url, cart }) {
  // Always reads the latest cart, but does not re-trigger the effect
  const onVisit = useEffectEvent((visitedUrl) => {
    logVisit(visitedUrl, cart.length);
  });

  useEffect(() => {
    onVisit(url);
  }, [url]); // only url is reactive
}
```

Use effect events only from inside effects. Do not pass them to child components or call them during render. (If your React version predates this API, use the latest ref pattern above. Check the docs for the version you target.)

---

## 11. Custom Comparators in React.memo

`memo` accepts an optional second argument: a function `(prevProps, nextProps) => boolean`. Return **true** if the props are considered equal (skip render), **false** if they differ (re-render). Note this is the **opposite** convention of `shouldComponentUpdate`.

```jsx
const Chart = memo(
  function Chart({ data, onHover }) {
    return <canvas /* ... */ />;
  },
  (prev, next) => {
    // Compare only what matters; ignore onHover identity
    return prev.data.id === next.data.id && prev.data.version === next.data.version;
  }
);
```

### Valid uses

- A prop is a large object but you only care about a version/id field.
- Ignoring function props whose identity changes but whose behaviour does not.

### Dangers

```jsx
// DANGER 1: ignoring a prop that affects output -> stale UI
const Bad = memo(Comp, (prev, next) => prev.id === next.id); // ignores `label`!

// DANGER 2: deep equality on large objects can cost more than just re-rendering
const Slow = memo(Comp, (prev, next) => JSON.stringify(prev) === JSON.stringify(next));

// DANGER 3: skipping function props means the child may call an old closure
const Stale = memo(Comp, (prev, next) => prev.value === next.value); // onChange ignored
```

React's documentation warns that if you write a custom comparator you should make sure it checks **every prop, including functions**, unless you are sure a function's changes do not matter. A stale function prop captures old state and causes subtle bugs.

If you do a deep comparison, make sure it is fast and bounded. Prefer restructuring data (immutable updates with stable references, version numbers) so that the shallow default works.

### Custom comparator helper

```jsx
function propsAreEqual(keys) {
  return (prev, next) => keys.every((k) => Object.is(prev[k], next[k]));
}

const Row = memo(RowImpl, propsAreEqual(["id", "title", "selected"]));
```

### Immutable updates make shallow comparison work

```jsx
// Good: only the changed item is a new object, siblings keep their reference
setItems((prev) =>
  prev.map((it) => (it.id === id ? { ...it, selected: true } : it))
);

// Bad: mutating and re-setting the same array breaks everything
items[0].selected = true;
setItems(items); // same reference: React bails out entirely
```

---

## 12. useCallback in Custom Hooks and Effects

### Returning stable functions from custom hooks

If you write a hook that returns functions, wrap them in `useCallback` so consumers can safely put them in dependency arrays or pass them to memoized children.

```jsx
function useToggle(initial = false) {
  const [on, setOn] = useState(initial);
  const toggle = useCallback(() => setOn((v) => !v), []);
  const setTrue = useCallback(() => setOn(true), []);
  const setFalse = useCallback(() => setOn(false), []);
  return { on, toggle, setTrue, setFalse };
}
```

Consumers can now write `useEffect(() => { ... toggle() ... }, [toggle])` without effect loops.

### Functions as effect dependencies

```jsx
function Results({ query }) {
  const [data, setData] = useState(null);

  // Without useCallback, `fetchData` is new every render, and an effect listing
  // it as a dependency would run on every render (possibly an infinite loop).
  const fetchData = useCallback(async () => {
    const res = await fetch(`/api/search?q=${encodeURIComponent(query)}`);
    setData(await res.json());
  }, [query]);

  useEffect(() => {
    fetchData();
  }, [fetchData]);

  return <pre>{JSON.stringify(data)}</pre>;
}
```

Often simpler: define the function **inside the effect**, which removes the need for `useCallback` entirely.

```jsx
useEffect(() => {
  let ignore = false;
  async function load() {
    const res = await fetch(`/api/search?q=${encodeURIComponent(query)}`);
    const json = await res.json();
    if (!ignore) setData(json);
  }
  load();
  return () => {
    ignore = true; // avoid race conditions when query changes quickly
  };
}, [query]);
```

Use `useCallback` here only when the function is also needed elsewhere (for example passed to a child or called from an event handler).

### Callback refs

A `ref` passed as a function is called with the element on mount and with `null` on unmount. If the function identity changes between renders, React calls the old one with `null` and the new one with the element, every render. Stabilize with `useCallback`.

```jsx
function MeasuredBox() {
  const [height, setHeight] = useState(0);

  const measuredRef = useCallback((node) => {
    if (node !== null) setHeight(node.getBoundingClientRect().height);
  }, []);

  return (
    <>
      <div ref={measuredRef}>Hello</div>
      <p>Height: {height}px</p>
    </>
  );
}
```

In React 19, callback refs may also return a cleanup function, called on unmount instead of calling the ref with `null`:

```jsx
const ref = useCallback((node) => {
  const observer = new ResizeObserver(() => { /* ... */ });
  observer.observe(node);
  return () => observer.disconnect(); // React 19 ref cleanup
}, []);
```

---

## 13. memo With Children and Context

### The children prop defeats memo

`children` is a JSX element, which is a new object every time the parent creates it inline.

```jsx
const Card = memo(function Card({ children }) {
  return <div className="card">{children}</div>;
});

function Page() {
  const [n, setN] = useState(0);
  return (
    <>
      <button onClick={() => setN(n + 1)}>{n}</button>
      {/* <p> element is created anew each render, so Card re-renders every time */}
      <Card>
        <p>Static text</p>
      </Card>
    </>
  );
}
```

Fixes: hoist the element outside the component (`const content = <p>Static text</p>;` at module level), memoize it with `useMemo`, or restructure so the state lives in a child component.

### Context bypasses memo

`memo` does not block updates caused by context. A memoized component that calls `useContext(X)` re-renders when the context value changes, regardless of props.

```jsx
const Panel = memo(function Panel() {
  const theme = useContext(ThemeContext); // re-renders when theme value changes
  return <div className={theme}>...</div>;
});
```

Conversely, if a context value is an unstable object (inline `value={{ a, b }}`), every consumer re-renders on every provider render. Memoize provider values with `useMemo` (see the useMemo note), and split contexts so that rarely-changing data is separate from often-changing data.

### State inside a memoized component

Memoization does not freeze the component. Its own state updates still re-render it:

```jsx
const Counter = memo(function Counter({ label }) {
  const [n, setN] = useState(0);
  return <button onClick={() => setN(n + 1)}>{label}: {n}</button>; // works fine
});
```

---

## 14. Common Mistakes

### Mistake 1: useCallback without a memoized consumer

```jsx
const onClick = useCallback(() => doIt(), []);
return <button onClick={onClick}>Go</button>; // DOM button: nothing to skip
```

`<button>` and other host elements do not benefit. This adds code without gain.

### Mistake 2: Wrapping a component in memo but passing an inline object or function

```jsx
<MemoChild style={{ margin: 8 }} onSelect={() => select(id)} />
// Both props are fresh each render, memo never skips.
```

Either stabilize **all** non-primitive props, or do not memoize.

### Mistake 3: Memoizing a cheap component

If a component renders three elements, the prop comparison can cost as much as the render. Memoize components that are expensive (big trees, heavy calculations) or numerous (long lists).

### Mistake 4: Wrong or missing dependencies

Already discussed: leads to stale closures. A particularly nasty case is an empty array on a callback that reads props.

### Mistake 5: Creating callbacks per item inside a loop with useCallback

```jsx
{items.map((item) => {
  // WRONG: hook inside a loop/callback violates the Rules of Hooks
  const onClick = useCallback(() => select(item.id), [item.id]);
  return <Row key={item.id} onClick={onClick} />;
})}
```

Instead, pass a single stable callback and the id, as in section 7, or extract a child component that builds its own handler.

### Mistake 6: Mutating state

```jsx
const add = useCallback((x) => {
  list.push(x);       // mutation
  setList(list);      // same reference: React sees no change and skips the update
}, [list]);

// Correct
const addOk = useCallback((x) => setList((prev) => [...prev, x]), []);
```

### Mistake 7: Expecting memo to prevent re-renders from the component's own state or context

It only controls re-renders triggered by parent renders.

### Mistake 8: Stale closures through a custom comparator that ignores function props

See section 11.

### Mistake 9: Using index as key then memoizing rows

```jsx
{items.map((item, i) => <Row key={i} item={item} />)}
// When items reorder, keys map to different items; memo may skip rows
// that should update, or remount unexpectedly. Use stable ids as keys.
```

### Mistake 10: Premature everything

Wrapping every component in `memo` and every function in `useCallback` makes code noisy, adds comparison cost, and often fails silently because one unstable prop slips through. Profile first.

---

## 15. Profiling to Find Real Problems

### React DevTools Profiler

1. Install React Developer Tools; open the **Profiler** tab.
2. Click record, perform the slow interaction, stop.
3. Look at the flame graph or ranked chart: gray components did not render; colored ones did, from cool (fast) to warm (slow).
4. Use the settings (cog) > Profiler > **"Record why each component rendered while profiling"**. The tooltip says things like "Props changed: onSave", "Hooks changed", or "The parent component rendered".
5. Use settings > General > **"Highlight updates when components render"** to visually flash re-rendering components.

### Reading the "why did this render" output

| Message | What to do |
| --- | --- |
| The parent component rendered | Consider `memo` on this component, if it is costly |
| Props changed: onClick | Stabilize with `useCallback` (and make sure a `memo` wrapper exists) |
| Props changed: style / config / items | Stabilize with `useMemo` or hoist constants |
| Hooks changed | Its own state/context changed; memo will not help |
| Context changed | Split or memoize the context value |

### Programmatic Profiler component

```jsx
import { Profiler } from "react";

function onRender(id, phase, actualDuration, baseDuration, startTime, commitTime) {
  console.log(`${id} ${phase}: ${actualDuration.toFixed(2)}ms (base ${baseDuration.toFixed(2)}ms)`);
}

<Profiler id="TodoList" onRender={onRender}>
  <TodoList />
</Profiler>
```

- `phase`: `"mount"`, `"update"`, or `"nested-update"`.
- `actualDuration`: time spent rendering this update with memoization in effect.
- `baseDuration`: estimated cost to render the whole subtree without any memoization. A large gap between the two means memoization is paying off.

The `<Profiler>` is disabled in production builds unless you use the special profiling build, so it is a development tool.

### Quick counting trick

```jsx
function useRenderCount(name) {
  const count = useRef(0);
  count.current += 1;
  console.log(`${name} rendered ${count.current} times`);
}
```

(Logging during render is acceptable for debugging, but remove it afterwards. Strict Mode double-renders in development, so counts are doubled.)

### Make a before/after comparison

Record the same interaction before and after the change. Keep the change only if there is a measurable improvement. Optimizations that do not show up in a profile should be deleted.

---

## 16. When to Skip All of This

Optimize the **structure** first. These often remove the need for memoization entirely.

1. **Move state down** to the component that actually uses it.
2. **Lift content up** and pass it as `children` so it is not re-rendered by local state.
3. **Avoid prop drilling of rapidly changing values**; keep them local.
4. **Virtualize long lists** (`react-window`, `@tanstack/react-virtual`).
5. **Debounce / defer** expensive updates (`useDeferredValue`, `useTransition`, covered in the next note).
6. **Colocate** derived state; compute during render rather than syncing with effects.

```jsx
// Before: typing re-renders the heavy chart
function Screen() {
  const [text, setText] = useState("");
  return (
    <>
      <input value={text} onChange={(e) => setText(e.target.value)} />
      <HeavyChart />
    </>
  );
}

// After: no memo needed
function Screen() {
  return (
    <>
      <TextBox />
      <HeavyChart />
    </>
  );
}
```

Memoize when a profile shows that:

- A component is expensive to render, and
- It re-renders often with props that did not actually change, and
- Restructuring is impractical.

---

## 17. React Compiler Note

React Compiler (a build-time optimizer used with React 19 and compatible with 18) automatically memoizes components and hooks. When it is enabled it can:

- Skip re-rendering children whose inputs did not change (equivalent to wrapping everything in `memo` where safe).
- Cache callbacks and values (equivalent to `useCallback` / `useMemo`).
- Do so at finer granularity than manual hooks, including pieces of JSX.

Consequences for this note:

| Situation | Guidance |
| --- | --- |
| New code with the compiler on | Write plain functions and components; add manual memoization only if profiling demands it |
| Existing code with `useCallback` / `memo` | Leave it. The compiler works alongside it |
| Code without the compiler | Everything in this note applies |
| Effect dependencies that must stay stable | Manual `useCallback` remains a valid, explicit tool |

The compiler assumes your code follows the Rules of React (pure render, no mutation of props/state, hooks at top level). Code that violates those rules is skipped by the compiler rather than optimized. Understanding referential equality remains useful because it explains both what the compiler does and why a manual fix sometimes still matters.

```jsx
// With React Compiler, this is typically optimized without any hooks:
function TodoList({ todos, onToggle }) {
  return todos.map((t) => (
    <Item key={t.id} item={t} onToggle={() => onToggle(t.id)} />
  ));
}
```

---

## 18. Full Example Optimized Todo App

Putting everything together: a reducer, stable callbacks, memoized rows, and an input that does not slow anything down.

```jsx
import { memo, useCallback, useMemo, useReducer, useState } from "react";

function reducer(state, action) {
  switch (action.type) {
    case "add":
      return [...state, { id: crypto.randomUUID(), text: action.text, done: false }];
    case "toggle":
      return state.map((t) => (t.id === action.id ? { ...t, done: !t.done } : t));
    case "remove":
      return state.filter((t) => t.id !== action.id);
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

// Row: memoized. Props are: todo (stable object unless changed), 2 stable callbacks
const TodoRow = memo(function TodoRow({ todo, onToggle, onRemove }) {
  console.log("TodoRow render:", todo.text);
  return (
    <li>
      <label>
        <input
          type="checkbox"
          checked={todo.done}
          onChange={() => onToggle(todo.id)}
        />
        <span style={{ textDecoration: todo.done ? "line-through" : "none" }}>
          {todo.text}
        </span>
      </label>
      <button onClick={() => onRemove(todo.id)}>Remove</button>
    </li>
  );
});

// Form: owns its own text state so typing never re-renders the list
const AddTodoForm = memo(function AddTodoForm({ onAdd }) {
  const [text, setText] = useState("");
  return (
    <form
      onSubmit={(e) => {
        e.preventDefault();
        if (!text.trim()) return;
        onAdd(text.trim());
        setText("");
      }}
    >
      <input value={text} onChange={(e) => setText(e.target.value)} />
      <button type="submit">Add</button>
    </form>
  );
});

export default function TodoApp() {
  const [todos, dispatch] = useReducer(reducer, []);
  const [showDone, setShowDone] = useState(true);

  // dispatch is stable, so these callbacks have empty deps and never change
  const handleAdd = useCallback((text) => dispatch({ type: "add", text }), []);
  const handleToggle = useCallback((id) => dispatch({ type: "toggle", id }), []);
  const handleRemove = useCallback((id) => dispatch({ type: "remove", id }), []);

  // Derived list: memoized so its identity only changes when inputs do
  const visible = useMemo(
    () => (showDone ? todos : todos.filter((t) => !t.done)),
    [todos, showDone]
  );

  return (
    <main>
      <AddTodoForm onAdd={handleAdd} />
      <label>
        <input
          type="checkbox"
          checked={showDone}
          onChange={(e) => setShowDone(e.target.checked)}
        />
        Show completed
      </label>
      <ul>
        {visible.map((t) => (
          <TodoRow
            key={t.id}
            todo={t}
            onToggle={handleToggle}
            onRemove={handleRemove}
          />
        ))}
      </ul>
    </main>
  );
}
```

Behaviour:

- Typing in the form: only `AddTodoForm` renders (its own state).
- Toggling a todo: the reducer creates a new object for that todo only. `TodoApp` renders, but only the changed `TodoRow` re-renders; others have the same `todo`, `onToggle`, `onRemove`.
- Adding a todo: the new row mounts; existing rows are skipped.
- Toggling "Show completed": rows that remain visible are skipped.

---

## Quick Cheat Sheet

```jsx
const Child = memo(function Child(props) { /* ... */ });
const fn = useCallback((arg) => { /* ... */ }, [deps]);
const Custom = memo(Comp, (prev, next) => /* true = skip render */ true);
```

| Topic | Remember |
| --- | --- |
| Default rendering | Parent render re-renders all children |
| `memo(Component)` | Skip re-render if props shallow-equal |
| Comparison | `Object.is` per prop; objects, arrays, functions by reference |
| `useCallback(fn, deps)` | Returns cached function; same as `useMemo(() => fn, deps)` |
| Function still created each render | Yes; the benefit is stable identity downstream |
| `useCallback` alone | Useless unless a memoized child or a hook dependency consumes it |
| `memo` alone with inline functions | Defeated by new function identity |
| Stale closure | Missing dependency; use the lint rule |
| Keep callbacks stable | Functional updates `setX(prev => ...)`, `useReducer` dispatch, refs |
| Latest value without identity change | Latest-ref pattern or `useEffectEvent` |
| Custom comparator | Return `true` to skip; compare ALL relevant props including functions |
| Not covered by memo | Own state changes, context changes |
| `children` JSX | New reference per parent render; defeats memo |
| Per-item handlers | Pass id to a single stable callback, do not create per item |
| Find problems | Profiler with "why did this render", then measure again |
| First try | Move state down, lift content up, virtualize |
| React Compiler | Auto-memoizes; manual hooks still valid as escape hatch |

---

## Practice Questions

**1. Why does a `memo`-wrapped child still re-render when the parent passes `onClick={() => doIt()}`?**

<details>
<summary>Answer</summary>

The inline arrow function is a new function object on each parent render. `memo` compares props with `Object.is`, sees `onClick` changed, and re-renders. Wrap the handler in `useCallback` (or use a module-level or otherwise stable function) so the reference stays the same.

</details>

**2. What does `useCallback(fn, [])` return on subsequent renders?**

<details>
<summary>Answer</summary>

The same function object that was cached during the first render, because the empty dependency array never changes. The new `fn` passed in later renders is ignored (but still created). If `fn` reads props or state, it will see stale values.

</details>

**3. How is `useCallback` related to `useMemo`?**

<details>
<summary>Answer</summary>

`useCallback(fn, deps)` is equivalent to `useMemo(() => fn, deps)`. `useMemo` caches the return value of a function; `useCallback` caches the function itself.

</details>

**4. Does `useCallback` prevent the function from being created on every render?**

<details>
<summary>Answer</summary>

No. The function expression is still evaluated each render. `useCallback` only decides which function object React returns: the previous cached one or the new one. The benefit is a stable reference for children and effect dependencies.

</details>

**5. When does `React.memo` NOT prevent a re-render?**

<details>
<summary>Answer</summary>

When the component's own state changes, when a context it consumes changes, when a subscribed external store changes (`useSyncExternalStore`), or when any prop changes by shallow comparison (including inline objects, arrays, functions, or JSX children). Also, React may re-render it for reasons internal to the framework, so it must not be relied on for correctness.

</details>

**6. What does the second argument of `memo` return, and how does it differ from `shouldComponentUpdate`?**

<details>
<summary>Answer</summary>

It returns `true` if the props are equal (skip re-render) and `false` if they differ (re-render). `shouldComponentUpdate` is inverted: returning `true` means "update". Remember: comparator = "are equal".

</details>

**7. How can you keep a `handleAdd` callback stable even though it appends to a list held in state?**

<details>
<summary>Answer</summary>

Use the functional updater: `useCallback((x) => setList((prev) => [...prev, x]), [])`. It reads the latest state from React rather than from the closure, so `list` does not need to be a dependency. Alternatively use `useReducer` and call the stable `dispatch`.

</details>

**8. Why can an empty dependency array on a callback produce a bug?**

<details>
<summary>Answer</summary>

The callback closes over values from the render in which it was created. If it reads props or state and the array is empty, it will keep using those initial values forever (a stale closure). Include all reactive values it reads, or use functional updates, refs, or `useEffectEvent`.

</details>

**9. A list of 1,000 rows re-renders fully each time the user types in an unrelated search box in the same component. Name two fixes that do not involve `useCallback`.**

<details>
<summary>Answer</summary>

Move the search state into its own child component so typing does not re-render the list (state colocation), or pass the list as `children`/a prop created higher up. Other options: wrap `Row` in `memo` with stable props, virtualize the list, or use `useDeferredValue` for the filtered results.

</details>

**10. How does React Compiler change the recommendation for `useCallback` and `memo`?**

<details>
<summary>Answer</summary>

With React Compiler enabled, the build step automatically memoizes components, values, and callbacks that follow the Rules of React, so new code rarely needs manual `useCallback`/`memo`. Existing manual memoization still works and is kept. Manual hooks remain useful as an explicit escape hatch (for example to guarantee a stable effect dependency), and understanding referential equality is still required to reason about behaviour.

</details>
