# React useMemo

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Is Memoization](#1-what-is-memoization)
2. [The Problem useMemo Solves](#2-the-problem-usememo-solves)
3. [Syntax and Basic Usage](#3-syntax-and-basic-usage)
4. [How useMemo Works Internally](#4-how-usememo-works-internally)
5. [The Dependency Array](#5-the-dependency-array)
6. [Referential Equality](#6-referential-equality)
7. [Memoizing Expensive Calculations](#7-memoizing-expensive-calculations)
8. [Stabilizing Objects and Arrays for Children](#8-stabilizing-objects-and-arrays-for-children)
9. [Stabilizing Dependencies of Other Hooks](#9-stabilizing-dependencies-of-other-hooks)
10. [When useMemo Is Worth It](#10-when-usememo-is-worth-it)
11. [When useMemo Is Not Worth It](#11-when-usememo-is-not-worth-it)
12. [Measuring Before Optimizing](#12-measuring-before-optimizing)
13. [Common Mistakes](#13-common-mistakes)
14. [Alternatives to useMemo](#14-alternatives-to-usememo)
15. [useMemo with TypeScript](#15-usememo-with-typescript)
16. [React Compiler and Automatic Memoization](#16-react-compiler-and-automatic-memoization)
17. [Real World Example Putting It Together](#17-real-world-example-putting-it-together)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. What Is Memoization

Memoization is an optimization technique: **remember the result of a function call for a given input, and return the remembered result when the same input shows up again** instead of recomputing.

```js
// A plain JavaScript memoizer (not React)
function memoize(fn) {
  const cache = new Map();
  return function (arg) {
    if (cache.has(arg)) return cache.get(arg); // cache hit: no work
    const result = fn(arg);                    // cache miss: do the work
    cache.set(arg, result);
    return result;
  };
}

const slowSquare = (n) => {
  for (let i = 0; i < 1e8; i++) {} // pretend this is expensive
  return n * n;
};

const fastSquare = memoize(slowSquare);
fastSquare(9); // slow the first time
fastSquare(9); // instant, comes from the cache
```

Memoization only makes sense for **pure functions**: the same input must always produce the same output, and the function must not cause side effects. React components and the calculations inside them are expected to be pure, which is why memoization fits so well.

React's `useMemo` is a memoization tool built into the rendering model. It differs from the generic memoizer above in one important way: it remembers only the **most recent** result, not every result ever computed.

---

## 2. The Problem useMemo Solves

A React function component re-runs **from top to bottom on every render**. Everything declared inside the component body is recreated each time.

```jsx
function ProductList({ products, query }) {
  console.log("render");

  // This runs on EVERY render, even if only an unrelated state changed
  const visible = products.filter((p) =>
    p.name.toLowerCase().includes(query.toLowerCase())
  );

  return (
    <ul>
      {visible.map((p) => (
        <li key={p.id}>{p.name}</li>
      ))}
    </ul>
  );
}
```

Two different costs arise from this:

1. **Computation cost.** If `filter` over 50,000 products is slow, repeating it on every keystroke elsewhere in the tree wastes time.
2. **Identity cost.** Each render creates a brand new array/object. If that value is passed to a memoized child or used in a dependency array, the new identity looks like a change, triggering extra work even though the content is the same.

`useMemo` addresses both: it caches a computed value between renders and only recomputes when its inputs change.

---

## 3. Syntax and Basic Usage

```jsx
import { useMemo } from "react";

const cachedValue = useMemo(calculateValue, dependencies);
```

- `calculateValue`: a **pure** function with **no arguments** that returns the value to cache. React calls it during rendering.
- `dependencies`: an array of every reactive value (props, state, variables declared in the component) that `calculateValue` reads.
- Returns: the cached value. On the first render it is the result of calling `calculateValue()`. On later renders it is either the previous result (if dependencies are unchanged) or a freshly computed one.

```jsx
import { useMemo, useState } from "react";

function SearchableList({ items }) {
  const [query, setQuery] = useState("");
  const [theme, setTheme] = useState("light");

  const filtered = useMemo(() => {
    console.log("filtering...");
    return items.filter((item) =>
      item.toLowerCase().includes(query.toLowerCase())
    );
  }, [items, query]);

  return (
    <div className={theme}>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      {/* Toggling theme re-renders, but "filtering..." does NOT log
          because items and query did not change. */}
      <button onClick={() => setTheme(theme === "light" ? "dark" : "light")}>
        Toggle theme
      </button>
      <ul>
        {filtered.map((i) => (
          <li key={i}>{i}</li>
        ))}
      </ul>
    </div>
  );
}
```

Behaviour summary:

| Render trigger | Dependencies changed? | `calculateValue` runs? |
| --- | --- | --- |
| First render | n/a | Yes |
| `theme` changes | No | No (cached value returned) |
| `query` changes | Yes | Yes |
| `items` prop gets a new array | Yes | Yes |

---

## 4. How useMemo Works Internally

Conceptually React stores, per `useMemo` call site in a component instance, a pair: `[lastDeps, lastValue]`.

```js
// Simplified mental model, NOT the real source
function useMemo(calculate, deps) {
  const hook = getCurrentHookSlot();
  if (hook.deps !== undefined && areDepsEqual(deps, hook.deps)) {
    return hook.value;             // reuse
  }
  const value = calculate();       // recompute
  hook.deps = deps;
  hook.value = value;
  return value;
}

function areDepsEqual(next, prev) {
  if (next.length !== prev.length) return false;
  for (let i = 0; i < next.length; i++) {
    if (!Object.is(next[i], prev[i])) return false;
  }
  return true;
}
```

Key facts that follow from this model:

- **Only one entry is stored.** If the dependencies flip between A and B, every flip recomputes. It is not an LRU cache.
- **Comparison uses `Object.is`**, not deep equality. Two different arrays with the same contents are different dependencies.
- **The cache belongs to the component instance.** Two instances of the same component do not share it. When a component unmounts, its cache is gone.
- **React may throw the cache away.** The docs state that React may discard cached values in some situations (for example during development with Strict Mode, or if a component suspends during its initial mount). Treat `useMemo` as a performance hint, never as a semantic guarantee. Your code must still be correct if the value is recomputed.
- **In development with Strict Mode**, React calls your calculation function twice on mount to help you detect impurities. One result is discarded.

---

## 5. The Dependency Array

The dependency array tells React when the cached value is stale.

```jsx
useMemo(() => compute(a, b), [a, b]);   // recompute when a or b changes
useMemo(() => compute(), []);           // compute once per component instance
useMemo(() => compute(a, b));           // no array: recompute EVERY render (useless)
```

### The rule

Every reactive value read inside the calculation must be listed. Reactive values are props, state, and any variable or function declared directly in the component body.

```jsx
function Total({ prices, taxRate }) {
  // WRONG: taxRate is read but not listed, so a tax change shows a stale total
  const total = useMemo(
    () => prices.reduce((s, p) => s + p, 0) * (1 + taxRate),
    [prices]
  );

  // RIGHT
  const correct = useMemo(
    () => prices.reduce((s, p) => s + p, 0) * (1 + taxRate),
    [prices, taxRate]
  );
  return <p>{correct.toFixed(2)}</p>;
}
```

The `react-hooks/exhaustive-deps` ESLint rule catches this. Do not silence it. If the rule is annoying, that is usually a sign the code needs restructuring, not that the rule is wrong.

### Values that are NOT dependencies

- Module-level constants and imports (they never change between renders).
- Values returned from `useRef` (the ref object is stable; reading `ref.current` is not reactive).
- The `set` function returned from `useState`, and `dispatch` from `useReducer` (guaranteed stable).

### Dependencies are compared by `Object.is`

```jsx
function Report({ rows }) {
  const options = { sort: "asc" };              // new object every render

  // Recomputes every render, because `options` is a new object each time
  const result = useMemo(() => build(rows, options), [rows, options]);
}
```

Fix by moving the object out of the component, memoizing it, or depending on primitive fields:

```jsx
const sortOrder = "asc"; // primitive: stable
const result = useMemo(() => build(rows, { sort: sortOrder }), [rows, sortOrder]);
```

---

## 6. Referential Equality

Referential equality means two values are the *same object in memory*, checked with `===` / `Object.is`.

```js
const a = { id: 1 };
const b = { id: 1 };

a === b;      // false: different objects, same content
a === a;      // true: same reference
[] === [];    // false
(() => {}) === (() => {}); // false: each function expression is a new function

1 === 1;      // true: primitives compare by value
"a" === "a";  // true
```

Objects, arrays, and functions are compared by **reference**. Primitives (numbers, strings, booleans, `null`, `undefined`) are compared by **value**.

### Why this matters in React

Every render creates fresh objects, arrays, and functions:

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  const style = { color: "red" };     // new object each render
  const list = [1, 2, 3];             // new array each render
  const onClick = () => {};           // new function each render

  return <Child style={style} list={list} onClick={onClick} />;
}
```

Even though the content never changes, `Child` receives props whose references differ on each render. Three things then react to that change:

1. `React.memo(Child)` sees changed props and re-renders anyway (see the next note on `useCallback` and `React.memo`).
2. `useEffect(..., [style])` inside `Child` re-runs the effect every time.
3. `useMemo(..., [list])` inside `Child` recomputes every time.

`useMemo` can keep the reference stable between renders as long as the inputs are unchanged:

```jsx
const style = useMemo(() => ({ color: "red" }), []);
const list = useMemo(() => [1, 2, 3], []);
// Same references across renders -> the above three problems disappear
```

(For truly constant values, a module-level constant is simpler and needs no hook at all.)

### Derived references

A subtle but common case: `filter`, `map`, `slice`, and spread always return **new** arrays.

```jsx
const [todos, setTodos] = useState([...]);
const active = todos.filter((t) => !t.done);
// `active` is a new array every render, even if no todo changed.
// Pass `active` to a memoized child and the memoization is defeated.

const activeStable = useMemo(() => todos.filter((t) => !t.done), [todos]);
// Same reference until `todos` changes.
```

---

## 7. Memoizing Expensive Calculations

The classic use case: a calculation that is measurably slow.

```jsx
import { useMemo, useState } from "react";

function isPrime(n) {
  if (n < 2) return false;
  for (let i = 2; i * i <= n; i++) if (n % i === 0) return false;
  return true;
}

function PrimeCounter({ limit }) {
  const [dark, setDark] = useState(false);

  // Counting primes up to a big limit is slow.
  const count = useMemo(() => {
    let c = 0;
    for (let i = 0; i <= limit; i++) if (isPrime(i)) c++;
    return c;
  }, [limit]);

  return (
    <div style={{ background: dark ? "#111" : "#fff" }}>
      <p>Primes up to {limit}: {count}</p>
      {/* Toggling dark mode re-renders but does not recount primes */}
      <button onClick={() => setDark((d) => !d)}>Toggle</button>
    </div>
  );
}
```

### Sorting and grouping large lists

```jsx
function Leaderboard({ players }) {
  const ranked = useMemo(
    () => [...players].sort((a, b) => b.score - a.score), // copy first: never mutate props
    [players]
  );
  return (
    <ol>
      {ranked.map((p) => (
        <li key={p.id}>{p.name}: {p.score}</li>
      ))}
    </ol>
  );
}
```

Note `[...players].sort(...)`. `Array.prototype.sort` mutates in place. Mutating a prop or state array breaks React's assumptions. In modern runtimes `toSorted` is available and non-mutating:

```jsx
const ranked = useMemo(() => players.toSorted((a, b) => b.score - a.score), [players]);
```

### Grouping and indexing

```jsx
const byCategory = useMemo(() => {
  const map = new Map();
  for (const item of items) {
    const list = map.get(item.category) ?? [];
    list.push(item);
    map.set(item.category, list);
  }
  return map;
}, [items]);
```

### Deciding what is "expensive"

A rough guide from the React docs: if `console.time` / `console.timeEnd` around the calculation shows **1 ms or more** in aggregate on a realistic dataset, memoization may help. Anything faster than that is normally not worth the added code. Test on a slow device (use browser CPU throttling at 4x or 6x) because your development machine is likely much faster than your users' phones.

```jsx
console.time("filter");
const visible = filterTodos(todos, tab);
console.timeEnd("filter");
// filter: 0.15ms   -> do NOT memoize
// filter: 12.4ms   -> candidate for useMemo
```

---

## 8. Stabilizing Objects and Arrays for Children

When a child is wrapped in `React.memo`, props are compared shallowly. A parent that creates new object props defeats it.

```jsx
import { memo, useMemo, useState } from "react";

const Chart = memo(function Chart({ config, data }) {
  console.log("Chart render");
  return <canvas /* draws using config and data */ />;
});

function Dashboard({ rawData }) {
  const [filter, setFilter] = useState("");
  const [sidebarOpen, setSidebarOpen] = useState(true);

  // Without useMemo, `config` is new every render and Chart re-renders
  // whenever sidebarOpen toggles.
  const config = useMemo(
    () => ({ type: "bar", filter, animate: false }),
    [filter]
  );

  const data = useMemo(
    () => rawData.filter((d) => d.label.includes(filter)),
    [rawData, filter]
  );

  return (
    <>
      <button onClick={() => setSidebarOpen((o) => !o)}>Toggle sidebar</button>
      <input value={filter} onChange={(e) => setFilter(e.target.value)} />
      {/* Toggling the sidebar re-renders Dashboard but NOT Chart,
          because config and data keep the same references. */}
      <Chart config={config} data={data} />
    </>
  );
}
```

Remember that `useMemo` alone does nothing for the child unless the child is memoized (`React.memo`), or unless the child uses the value in a dependency array. A normal child re-renders whenever its parent re-renders, no matter what props it gets.

### Memoizing JSX elements

`useMemo` can also cache a React element. If the element reference is identical, React skips re-rendering that subtree.

```jsx
function Page({ list, theme }) {
  const listElement = useMemo(() => <HeavyList items={list} />, [list]);
  return <div className={theme}>{listElement}</div>;
}
```

This works because React bails out when it sees the exact same element object. It is a legitimate technique, but `React.memo` is usually clearer.

---

## 9. Stabilizing Dependencies of Other Hooks

Sometimes a value is memoized not for its calculation cost but because it appears in another hook's dependency array.

```jsx
function ChatRoom({ roomId, serverUrl }) {
  // Without useMemo, `options` is a new object every render, so the effect below
  // would disconnect and reconnect on EVERY render.
  const options = useMemo(() => ({ roomId, serverUrl }), [roomId, serverUrl]);

  useEffect(() => {
    const connection = createConnection(options);
    connection.connect();
    return () => connection.disconnect();
  }, [options]);

  return <h1>Room {roomId}</h1>;
}
```

A cleaner and often better fix is to avoid the object altogether and depend on the primitives:

```jsx
function ChatRoom({ roomId, serverUrl }) {
  useEffect(() => {
    const connection = createConnection({ roomId, serverUrl }); // object created INSIDE the effect
    connection.connect();
    return () => connection.disconnect();
  }, [roomId, serverUrl]); // primitives: stable and simple
  return <h1>Room {roomId}</h1>;
}
```

General principle: **prefer moving object creation into the place that uses it** (the effect, the event handler) over memoizing it in the component body.

### Memoized values and context

A context provider whose `value` is an inline object re-renders **every consumer** on each provider render.

```jsx
const ThemeContext = createContext(null);

function ThemeProvider({ children }) {
  const [mode, setMode] = useState("light");

  // BAD: new object every render -> all consumers re-render each time
  // return <ThemeContext.Provider value={{ mode, setMode }}>{children}</ThemeContext.Provider>;

  // GOOD
  const value = useMemo(() => ({ mode, setMode }), [mode]);
  return <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>;
}
```

`setMode` is stable and is omitted from the dependencies. This is one of the highest-value places for `useMemo` in real applications, because consumers can be numerous and distant.

---

## 10. When useMemo Is Worth It

Use `useMemo` when at least one of these is true and you can justify it.

1. **A measurably slow calculation** (roughly 1 ms or more) that runs on renders where its inputs did not change.
2. **The result is passed as a prop to a component wrapped in `React.memo`**, and you want that component to skip re-renders.
3. **The result is used as a dependency** of `useEffect`, `useMemo`, `useCallback`, or `useLayoutEffect`, and an unstable identity would cause unwanted re-execution.
4. **A context provider value** that is an object or array.
5. **Large derived data** (filtering, sorting, grouping, building indexes) that the UI re-derives while an unrelated high-frequency state (such as text input) updates.

A decision flow:

```text
Is the calculation slow (>= ~1ms) or is the identity important to something downstream?
  |-- No  -> do not use useMemo
  |-- Yes -> is the inputs-changed frequency low relative to the render frequency?
        |-- No  (inputs change on nearly every render) -> useMemo cannot help
        |-- Yes -> useMemo is a good fit
```

If the inputs change nearly every render, the cache never hits and you only add overhead.

---

## 11. When useMemo Is Not Worth It

Memoization is not free. It costs memory (the old value and dependency array are retained), CPU (comparing dependencies each render), and readability (extra wrapper code and the burden of keeping dependencies correct).

Skip it for:

```jsx
// Cheap arithmetic: the hook costs more than the work
const total = useMemo(() => price * quantity, [price, quantity]); // overkill
const total = price * quantity;                                    // better

// Simple string formatting
const label = useMemo(() => `${first} ${last}`, [first, last]);   // overkill
const label = `${first} ${last}`;                                  // better

// Primitive results: a primitive has no identity problem
const isAdult = useMemo(() => age >= 18, [age]);                   // overkill
```

Also skip it when:

- The calculation is cheap and the component renders rarely.
- The memoized value is passed to ordinary (non-memoized) children and never to dependency arrays. The child re-renders regardless.
- The dependencies change on essentially every render.
- You are doing it "just in case". Premature memoization clutters code and hides real issues.

### Fix the structure first

Often a re-render problem is cured by restructuring rather than memoizing.

**Move state down.** Keep state close to where it is used so fewer components re-render.

```jsx
// Before: typing in the input re-renders ExpensiveTree
function App() {
  const [text, setText] = useState("");
  return (
    <>
      <input value={text} onChange={(e) => setText(e.target.value)} />
      <ExpensiveTree />
    </>
  );
}

// After: state lives in its own component; ExpensiveTree is untouched
function SearchBox() {
  const [text, setText] = useState("");
  return <input value={text} onChange={(e) => setText(e.target.value)} />;
}
function App() {
  return (
    <>
      <SearchBox />
      <ExpensiveTree />
    </>
  );
}
```

**Lift content up (children as props).** A component that receives `children` does not re-render those children when its own state changes, because the children elements were created by the parent.

```jsx
function ColorPicker({ children }) {
  const [color, setColor] = useState("red");
  return (
    <div style={{ color }}>
      <input value={color} onChange={(e) => setColor(e.target.value)} />
      {children} {/* same element reference: not re-rendered by color changes */}
    </div>
  );
}

function App() {
  return (
    <ColorPicker>
      <ExpensiveTree />
    </ColorPicker>
  );
}
```

---

## 12. Measuring Before Optimizing

Do not guess. Measure.

### console.time

```jsx
const visible = useMemo(() => {
  console.time("filter todos");
  const result = filterTodos(todos, tab);
  console.timeEnd("filter todos");
  return result;
}, [todos, tab]);
```

Try it with realistic data sizes. Remember that development builds are slower than production builds; measure relative improvements and verify with a production build when it matters.

### React DevTools Profiler

1. Open the Profiler tab and click record.
2. Interact with the app (type, toggle, scroll).
3. Stop and inspect the flame graph. Slow components appear wide and colored. Hover to see render durations.
4. Enable "Record why each component rendered while profiling" in settings to see which prop or hook changed.
5. Apply `useMemo` where the profile shows a heavy render, record again, and **compare**. If the number did not improve, remove the memoization.

### Throttle the CPU

In Chrome DevTools, Performance tab, set CPU throttling to 4x or 6x slowdown. A 2 ms calculation on your laptop can easily be 10 ms on a mid-range phone.

### The "does it hit" test

```jsx
const value = useMemo(() => {
  console.log("computing"); // if this logs on every render, the cache is not working
  return compute(a, b);
}, [a, b]);
```

If the log appears on every render, one of the dependencies is unstable (a new object or function per render). Find which one and stabilize it.

---

## 13. Common Mistakes

### Mistake 1: Using useMemo for side effects

```jsx
// WRONG: side effects belong in useEffect or event handlers
const data = useMemo(() => {
  fetch("/api/data");          // side effect during render
  localStorage.setItem("a", 1); // side effect during render
  return 1;
}, []);
```

The calculation function must be pure. React may call it twice in development and may discard its result.

### Mistake 2: Relying on it as a semantic guarantee

```jsx
// WRONG: assumes the id is generated only once, forever
const id = useMemo(() => crypto.randomUUID(), []);
```

React may drop the cached value, so the id could change. Use `useId` for stable ids or `useRef` / `useState(() => ...)` for values that must persist.

```jsx
const [id] = useState(() => crypto.randomUUID()); // lazy initializer: truly kept
```

### Mistake 3: Missing or wrong dependencies

```jsx
// Stale closure: `filter` is not listed
const visible = useMemo(() => items.filter((i) => i.type === filter), [items]);
```

### Mistake 4: Unstable dependencies that nullify the cache

```jsx
function List({ items }) {
  const config = { sort: true };                       // new each render
  const result = useMemo(() => process(items, config), [items, config]); // never hits
}
```

### Mistake 5: Mutating the cached value or inputs

```jsx
const sorted = useMemo(() => items.sort(byDate), [items]); // mutates `items`!
// Always copy: [...items].sort(byDate)  or  items.toSorted(byDate)
```

### Mistake 6: Calling useMemo conditionally or in loops

```jsx
// WRONG: violates the Rules of Hooks
if (show) {
  const v = useMemo(() => compute(), []);
}

// WRONG: hook in a loop or callback
items.map((i) => useMemo(() => format(i), [i]));
```

To memoize per item, extract a child component and call `useMemo` inside it.

### Mistake 7: Memoizing a function with useMemo

```jsx
// Works but awkward
const handler = useMemo(() => () => doThing(id), [id]);

// Idiomatic equivalent: useCallback (covered in the next note)
const handler = useCallback(() => doThing(id), [id]);
```

### Mistake 8: Putting the whole component output in useMemo to "skip" rendering, then forgetting that hooks inside still run

Memoizing JSX avoids re-rendering the subtree but does not skip hooks in the current component. Use `React.memo` for subtree skipping when possible.

### Mistake 9: Returning a new object from the calculation but reading it as if it were identity-stable across dependency changes

When a dependency changes, a new object is created. Downstream consumers will treat it as new. That is correct behaviour; just do not expect identity to persist across real input changes.

---

## 14. Alternatives to useMemo

### Plain constants outside the component

```jsx
const DEFAULT_OPTIONS = { sort: "asc", pageSize: 20 }; // created once per module load

function Table() {
  // no hook needed; always the same reference
  return <Grid options={DEFAULT_OPTIONS} />;
}
```

### useRef for values you compute once and never update

```jsx
function Canvas() {
  const ctxRef = useRef(null);
  if (ctxRef.current === null) {
    ctxRef.current = createExpensiveThing(); // lazy once-only initialization
  }
}
```

### useState with a lazy initializer

```jsx
const [index] = useState(() => buildSearchIndex(items)); // runs once on mount
```

Use this when you want exactly one computation and do not want it to react to changes.

### Computing in an event handler

If the result is only needed when the user does something, compute it in the handler.

```jsx
function Exporter({ rows }) {
  function handleClick() {
    const csv = toCsv(rows); // computed only on click, not on each render
    download(csv);
  }
  return <button onClick={handleClick}>Export</button>;
}
```

### Moving work out of render entirely

- Precompute on the server (Server Components, API).
- Use a Web Worker for heavy CPU work.
- Use virtualization (for example `react-window`) so only visible rows are rendered.
- Use `useDeferredValue` / `useTransition` so expensive updates do not block typing (covered in a later note).
- Debounce input if the computation is triggered by typing.

### Selector libraries

For derived data from global stores, selector tools (for example Reselect, Zustand selectors, or Redux Toolkit `createSelector`) memoize outside React and can share caches between components.

---

## 15. useMemo with TypeScript

The return type is inferred from the calculation function. Add an explicit generic when inference is too loose.

```tsx
import { useMemo } from "react";

interface User {
  id: number;
  name: string;
  age: number;
}

function UserStats({ users }: { users: User[] }) {
  // Inferred: number
  const averageAge = useMemo(
    () => users.reduce((s, u) => s + u.age, 0) / Math.max(users.length, 1),
    [users]
  );

  // Explicit generic helps with empty-literal initial shapes
  const byId = useMemo<Record<number, User>>(() => {
    const map: Record<number, User> = {};
    for (const u of users) map[u.id] = u;
    return map;
  }, [users]);

  // Inferred: Map<string, User[]>
  const byInitial = useMemo(() => {
    const map = new Map<string, User[]>();
    for (const u of users) {
      const key = u.name[0].toUpperCase();
      map.set(key, [...(map.get(key) ?? []), u]);
    }
    return map;
  }, [users]);

  return (
    <p>
      {users.length} users, average age {averageAge.toFixed(1)},
      {Object.keys(byId).length} indexed, {byInitial.size} groups
    </p>
  );
}
```

---

## 16. React Compiler and Automatic Memoization

React 19 ships alongside **React Compiler** (a build-time tool, installed separately via a Babel/SWC/Vite plugin and the `babel-plugin-react-compiler` package; it reached a stable release in the React 19 era). It analyzes your components and **automatically inserts memoization** equivalent to `useMemo`, `useCallback`, and `React.memo` where it is safe and beneficial.

```jsx
// You write this:
function Todos({ todos, tab }) {
  const visible = todos.filter((t) => matches(t, tab));
  return <List items={visible} />;
}

// The compiler outputs code that caches `visible` keyed on [todos, tab]
// and also caches the JSX, with no useMemo in your source.
```

### What this changes

- **You write less manual memoization.** New code can be written plainly. The compiler memoizes at a finer granularity than manual hooks can (it can even memoize values after an early return, which hooks cannot because of the Rules of Hooks).
- **Existing `useMemo` / `useCallback` keep working.** The compiler respects them. The React team recommends leaving them in existing code (removing them may change compilation output) and, in new code, relying on the compiler by default.
- **Manual memoization is still useful as an escape hatch**, for example when you need precise control over when an effect re-fires, where a memoized value is a dependency of `useEffect`.

### What the compiler requires

Your code must follow the Rules of React: pure render, no mutation of props or state, hooks called unconditionally. The compiler skips (bails out on) components that break these rules, and the `eslint-plugin-react-compiler` / React Compiler ESLint rules help find them.

```jsx
// The compiler cannot safely optimize this: it mutates a value created outside render
let counter = 0;
function Bad() {
  counter++;               // impure render
  return <p>{counter}</p>;
}
```

### Practical advice

1. Learn `useMemo` anyway. Lots of code exists without the compiler, and the mental model (referential equality, dependencies) is what the compiler automates.
2. Do not add memoization everywhere "because the compiler exists"; also do not rip it out of working code.
3. When enabling the compiler on a codebase, adopt incrementally (per directory or per component with the `"use memo"` directive in opt-in mode) and verify with the Profiler.
4. Components can opt out with the `"use no memo"` directive when debugging.

```jsx
function Experimental() {
  "use no memo"; // compiler skips this component
  // ...
}
```

Check the current React documentation for the exact installation and configuration steps, since the tooling evolves quickly.

---

## 17. Real World Example Putting It Together

A product table with search, category filter, sorting, and a chart summary. State changes frequently (typing), data is large, and a memoized child renders the chart.

```jsx
import { memo, useMemo, useState } from "react";

const SummaryChart = memo(function SummaryChart({ totals }) {
  console.log("SummaryChart render");
  return (
    <ul>
      {Object.entries(totals).map(([cat, sum]) => (
        <li key={cat}>
          {cat}: {sum}
        </li>
      ))}
    </ul>
  );
});

export default function ProductTable({ products }) {
  const [query, setQuery] = useState("");
  const [category, setCategory] = useState("all");
  const [sortKey, setSortKey] = useState("name");
  const [selectedId, setSelectedId] = useState(null); // frequent, unrelated

  // Step 1: filter (depends on products, query, category)
  const filtered = useMemo(() => {
    const q = query.trim().toLowerCase();
    return products.filter(
      (p) =>
        (category === "all" || p.category === category) &&
        p.name.toLowerCase().includes(q)
    );
  }, [products, query, category]);

  // Step 2: sort (depends on filtered and sortKey). Layered memoization keeps
  // each step recomputed only when ITS inputs change.
  const sorted = useMemo(
    () =>
      filtered.toSorted((a, b) =>
        a[sortKey] > b[sortKey] ? 1 : a[sortKey] < b[sortKey] ? -1 : 0
      ),
    [filtered, sortKey]
  );

  // Step 3: aggregate totals for the memoized chart
  const totals = useMemo(() => {
    const t = {};
    for (const p of filtered) t[p.category] = (t[p.category] ?? 0) + p.price;
    return t;
  }, [filtered]);

  return (
    <section>
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search..."
      />
      <select value={category} onChange={(e) => setCategory(e.target.value)}>
        <option value="all">All</option>
        <option value="books">Books</option>
        <option value="games">Games</option>
      </select>
      <select value={sortKey} onChange={(e) => setSortKey(e.target.value)}>
        <option value="name">Name</option>
        <option value="price">Price</option>
      </select>

      {/* Selecting a row changes selectedId only:
          - filtered, sorted, totals all keep their cached values
          - SummaryChart sees the same `totals` reference and is skipped */}
      <SummaryChart totals={totals} />

      <table>
        <tbody>
          {sorted.map((p) => (
            <tr
              key={p.id}
              onClick={() => setSelectedId(p.id)}
              style={{ fontWeight: p.id === selectedId ? "bold" : "normal" }}
            >
              <td>{p.name}</td>
              <td>{p.category}</td>
              <td>{p.price}</td>
            </tr>
          ))}
        </tbody>
      </table>
    </section>
  );
}
```

What each interaction recomputes:

| Interaction | filtered | sorted | totals | SummaryChart renders |
| --- | --- | --- | --- | --- |
| Type in search | yes | yes | yes | yes (totals changed) |
| Change sort key | no | yes | no | no |
| Click a row | no | no | no | no |
| Parent passes same `products` ref | no | no | no | no |

---

## Quick Cheat Sheet

```jsx
const value = useMemo(() => compute(a, b), [a, b]);
```

| Topic | Remember |
| --- | --- |
| Purpose | Cache a computed value between renders |
| Cache size | Only the most recent result |
| Comparison | `Object.is` on each dependency (shallow, by reference) |
| `[]` deps | Computed once per mount (but React may discard; not a guarantee) |
| No deps array | Recomputes every render (pointless) |
| Must be | Pure, no side effects, no mutation of inputs |
| Dependencies | Every reactive value read inside; trust `exhaustive-deps` |
| Not dependencies | Module constants, refs, `setState`, `dispatch` |
| Worth it for | Calculations over about 1 ms, props to `memo` children, effect/hook deps, context values |
| Not worth it for | Cheap math, string formatting, primitives, rarely rendering components |
| Does not help | Children that are not memoized, deps that change every render |
| Measure with | `console.time`, React DevTools Profiler, CPU throttling |
| Alternatives | Move state down, lift content up, module constants, lazy `useState`, event handlers |
| Functions | Use `useCallback` instead of `useMemo(() => fn)` |
| React Compiler | Auto-memoizes safe code; keep manual hooks as escape hatch |
| Strict Mode | Calculation runs twice in dev; result of one is discarded |

Reference identity table:

| Value | `a === b` when created twice with same content |
| --- | --- |
| number, string, boolean | true |
| object `{}` | false |
| array `[]` | false |
| function `() => {}` | false |

---

## Practice Questions

**1. What does `useMemo` return and when does it recompute?**

<details>
<summary>Answer</summary>

It returns the cached result of the calculation function. It recomputes during render only when at least one value in the dependency array differs (by `Object.is`) from the previous render. On the first render it always computes.

</details>

**2. Why does `useMemo(() => compute(a), [])` risk being wrong if `compute` reads `a`?**

<details>
<summary>Answer</summary>

The empty array means the value is never recomputed after mount, so when `a` changes the component keeps showing a stale result (a stale closure). Every reactive value read inside the calculation must be in the dependency array.

</details>

**3. What is referential equality, and which JavaScript types are compared by reference?**

<details>
<summary>Answer</summary>

Two values are referentially equal when they are the same object in memory (`===` / `Object.is` returns true). Objects, arrays, and functions are compared by reference, so `{} === {}` is false. Primitives are compared by value.

</details>

**4. A parent passes `config={{ a: 1 }}` to a `React.memo` child, and the child still re-renders each time. Why, and how do you fix it?**

<details>
<summary>Answer</summary>

The inline object literal is a new reference on every parent render, so the shallow prop comparison sees a change. Fix it with `useMemo(() => ({ a: 1 }), [])` or, better for a constant, hoist it to a module-level constant.

</details>

**5. Is `useMemo(() => a + b, [a, b])` a good use of the hook for numbers?**

<details>
<summary>Answer</summary>

Generally no. Adding two numbers is far cheaper than the hook's bookkeeping, and a primitive result has no identity problem. Compute it directly.

</details>

**6. How many previous results does `useMemo` remember?**

<details>
<summary>Answer</summary>

Just one: the most recent value and its dependencies. If dependencies alternate between two sets, it recomputes each time. For multi-entry caching, use an external memoizer or a Map in a ref.

</details>

**7. Why should you write `[...items].sort(...)` or `items.toSorted(...)` inside `useMemo`?**

<details>
<summary>Answer</summary>

`sort` mutates the array in place. Mutating props or state violates React's purity expectations and can cause stale or inconsistent UI. Copying first (or using `toSorted`) keeps inputs untouched.

</details>

**8. Give two reasons a context provider's `value` is often memoized.**

<details>
<summary>Answer</summary>

An inline object creates a new reference each provider render, which re-renders every consumer even if the content is identical. Memoizing with `useMemo(() => ({ state, actions }), [state])` keeps the reference stable until real changes occur, reducing needless consumer renders. (Optionally also: it avoids retriggering effects in consumers that depend on the context value.)

</details>

**9. Can you rely on `useMemo` to guarantee a value is computed only once for the lifetime of a component?**

<details>
<summary>Answer</summary>

No. React may discard cached values (for example when a component suspends during mount, or during development features like Strict Mode double invocation and Fast Refresh). Use it purely as a performance optimization. For a guaranteed one-time value use `useState(() => init())` or `useRef`.

</details>

**10. How does React Compiler change how you use `useMemo`?**

<details>
<summary>Answer</summary>

The compiler automatically adds memoization at build time for components that follow the Rules of React, so new code usually does not need manual `useMemo`/`useCallback`. Existing manual memoization is still respected and remains useful as an escape hatch (for example controlling when an effect fires). Understanding `useMemo` is still valuable because the compiler automates the same concepts: dependencies and referential equality.

</details>
