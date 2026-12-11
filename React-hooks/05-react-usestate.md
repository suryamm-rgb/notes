# React useState

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why State Exists](#1-why-state-exists)
2. [useState Basics](#2-usestate-basics)
3. [How State Works Internally](#3-how-state-works-internally)
4. [State Is a Snapshot](#4-state-is-a-snapshot)
5. [Batching Updates](#5-batching-updates)
6. [Functional Updates](#6-functional-updates)
7. [Lazy Initialization](#7-lazy-initialization)
8. [Immutability and Why It Matters](#8-immutability-and-why-it-matters)
9. [Updating Objects in State](#9-updating-objects-in-state)
10. [Updating Arrays in State](#10-updating-arrays-in-state)
11. [Nested and Complex State with Immer](#11-nested-and-complex-state-with-immer)
12. [Multiple State Variables](#12-multiple-state-variables)
13. [Choosing the State Structure](#13-choosing-the-state-structure)
14. [Derived State: Do Not Duplicate](#14-derived-state-do-not-duplicate)
15. [Lifting State Up](#15-lifting-state-up)
16. [Preserving and Resetting State](#16-preserving-and-resetting-state)
17. [Storing Previous Values and Adjusting State on Props Change](#17-storing-previous-values-and-adjusting-state-on-props-change)
18. [State Versus Refs and Other Tools](#18-state-versus-refs-and-other-tools)
19. [Strict Mode and Purity](#19-strict-mode-and-purity)
20. [Common Mistakes](#20-common-mistakes)
21. [Quick Cheat Sheet](#quick-cheat-sheet)
22. [Practice Questions](#practice-questions)

---

## 1. Why State Exists

A component's local variables do not survive between renders and changing them does not trigger a re-render.

```jsx
function Broken() {
  let count = 0;           // reset to 0 on every render

  function handleClick() {
    count = count + 1;     // changes the local variable, but...
    console.log(count);    // ...React does not know, so the screen never updates
  }

  return <button onClick={handleClick}>Clicked {count}</button>;
}
```

Two problems:

1. **Local variables do not persist** between renders.
2. **Changing them does not trigger a render.**

`useState` solves both: it **remembers** a value across renders and **schedules a re-render** when you change it.

---

## 2. useState Basics

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Clicked {count} times
    </button>
  );
}
```

### The anatomy

```jsx
const [state, setState] = useState(initialValue);
```

| Part | Meaning |
| --- | --- |
| `state` | the current value for this render |
| `setState` | function that updates the value and asks React to re-render |
| `initialValue` | value used only on the **first** render, ignored afterwards |

The array destructuring names are your choice, by convention `[thing, setThing]`.

### Any value can be state

```jsx
const [n, setN] = useState(0);                 // number
const [name, setName] = useState("");          // string
const [on, setOn] = useState(false);           // boolean
const [user, setUser] = useState(null);        // null until loaded
const [tags, setTags] = useState([]);          // array
const [form, setForm] = useState({ a: 1 });    // object
const [fn, setFn] = useState(() => myFunction);// function (wrap it, see lazy init)
```

### The render cycle

1. **Trigger**: initial render, or a state setter was called.
2. **Render**: React calls your component function. `useState` returns the current value.
3. **Commit**: React updates the DOM to match the returned JSX.

```jsx
function Demo() {
  console.log("render");
  const [on, setOn] = useState(false);
  return <button onClick={() => setOn(!on)}>{on ? "ON" : "OFF"}</button>;
}
// Every click logs "render" once and the label flips
```

### Setting the same value

If you set state to a value identical (`Object.is`) to the current one, React bails out: it skips re-rendering children and effects (the component function itself may still run once more before bailing out).

```jsx
setCount(5); // when count is already 5: no visible update
```

### Each component instance has its own state

```jsx
<>
  <Counter />   {/* count 0 */}
  <Counter />   {/* separate count, independent */}
</>
```

State is local and private to a component instance; it is not shared unless you lift it up.

### Rules of Hooks

- Call hooks only at the **top level** of a component or custom hook (not inside loops, conditions, or nested functions).
- Call hooks only from React functions.

React identifies each `useState` by the **order** of calls, so the order must be identical on every render.

---

## 3. How State Works Internally

React stores state **outside** your function, attached to the component's position in the tree.

A simplified mental model:

```js
// React keeps, per component instance, an ordered list of "slots"
let componentHooks = [];
let hookIndex = 0;

function useState(initial) {
  const i = hookIndex;
  if (componentHooks[i] === undefined) componentHooks[i] = initial; // first render only
  function setState(next) {
    componentHooks[i] = next;
    rerender();
  }
  hookIndex++;
  return [componentHooks[i], setState];
}
```

Real React is more elaborate (queues, priorities, concurrent rendering), but this shows why:

- Hooks must be called in the same order each render (slot index).
- The initial value is only used the first time.
- State lives as long as the component stays mounted in the same tree position.

### Identity: position in the tree

State is tied to **where** a component sits in the render tree (plus its `key`), not to the function. If the component is removed from the tree, its state is destroyed.

---

## 4. State Is a Snapshot

A state variable is not a mutable variable. During a given render it is a constant snapshot. Calling the setter does not change the variable in the code that is already running; it requests a **new render** with a new snapshot.

```jsx
function Snapshot() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
    console.log(count);   // still 0 in this call
    setCount(count + 1);  // sets to 0 + 1 again
    setCount(count + 1);  // still 0 + 1
  }
  // After the click: count is 1, not 3
  return <button onClick={handleClick}>{count}</button>;
}
```

### The handler "captures" the render

```jsx
function Timer() {
  const [number, setNumber] = useState(0);

  return (
    <button
      onClick={() => {
        setNumber(number + 5);
        setTimeout(() => {
          alert(number); // alerts the value from the render when you clicked (0 first time)
        }, 3000);
      }}
    >
      +5
    </button>
  );
}
```

Even if state changes during the 3-second wait, the alert shows the value from the **render in which the handler was created**. This is a feature: it keeps each render consistent.

### Rendering is a pure function of props and state

For one render, JSX, handlers, and effects all see the same values. React then produces the next snapshot when state changes.

### Needing the latest value

Use functional updates (section 6) for state-based calculations, or a ref (section 18) for "latest value" reading in async code.

---

## 5. Batching Updates

React groups several state updates in the same event into **one re-render** for performance.

```jsx
function Profile() {
  const [first, setFirst] = useState("");
  const [last, setLast] = useState("");

  function handleReset() {
    setFirst("");
    setLast("");
    // Only ONE render happens after the handler finishes
  }

  return <button onClick={handleReset}>Reset</button>;
}
```

### Automatic batching (React 18+)

Before React 18, only updates inside React event handlers were batched. With `createRoot`, updates in promises, `setTimeout`, and native handlers are batched too.

```jsx
setTimeout(() => {
  setCount((c) => c + 1);
  setFlag((f) => !f);
  // React 18: one render. React 17: two renders.
}, 1000);
```

### React waits until the handler finishes

Setters do not render synchronously. Like a waiter taking a whole table's order before going to the kitchen, React processes the queue after the event handler's code completes.

### Each event is a separate batch

Two clicks cause two renders. Batching is per event (per tick), never across separate user events, so a state update from click 1 is always applied before click 2 is handled.

### flushSync

Rarely, you need the DOM updated immediately (for example, to scroll to a newly added element).

```jsx
import { flushSync } from "react-dom";

flushSync(() => setTodos([...todos, newTodo]));
listRef.current.lastChild.scrollIntoView(); // DOM already updated
```

Use sparingly: it opts out of batching.

---

## 6. Functional Updates

Pass a function to the setter to compute the next state from the **latest pending** state: an **updater function**.

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount((c) => c + 1);
    setCount((c) => c + 1);
    setCount((c) => c + 1);
    // c is 0 -> 1 -> 2 -> 3 : final count is 3
  }

  return <button onClick={handleClick}>{count}</button>;
}
```

### How React processes the queue

For `setCount(count + 5); setCount(n => n + 1);` starting at 0:

| Queued update | `n` | returns |
| --- | --- | --- |
| "replace with 5" | 0 | 5 |
| `n => n + 1` | 5 | 6 |

The next state is 6. A "replace with value" update is just an updater that ignores its argument.

### When to use which

| Situation | Use |
| --- | --- |
| New value does not depend on old (`setName(e.target.value)`) | direct value |
| New value depends on previous state (`count + 1`, toggles, append) | updater function |
| Updating inside async callbacks, timers, intervals | updater function |
| Several updates in one event | updater function |

```jsx
// Interval that does not need `count` as a dependency
useEffect(() => {
  const id = setInterval(() => setCount((c) => c + 1), 1000);
  return () => clearInterval(id);
}, []); // no stale closure
```

### Updater rules

- Must be **pure**: no side effects, no mutation, same result for the same input.
- Strict Mode calls updaters twice in development to expose impurities.
- Naming convention: first letter of the state variable (`c`, `t`, `prev`) or `prev` + name.

```jsx
setTodos((prev) => [...prev, newTodo]);
setUser((prevUser) => ({ ...prevUser, age: prevUser.age + 1 }));
setOpen((wasOpen) => !wasOpen);
```

### Updaters and state that is a function

If your state value is itself a function, `setFn(myFn)` would call `myFn` as an updater. Wrap it: `setFn(() => myFn)`.

---

## 7. Lazy Initialization

The argument to `useState` is used only on the first render, but an **expression** you pass is evaluated every render.

```jsx
// BAD: loadTodos() runs on EVERY render (result is thrown away after the first)
const [todos, setTodos] = useState(loadTodos());

// GOOD: pass the function; React calls it once, only on the first render
const [todos, setTodos] = useState(() => loadTodos());
const [todos2, setTodos2] = useState(loadTodos); // also fine: pass reference, do not call
```

### Typical uses

```jsx
// Reading from localStorage
const [theme, setTheme] = useState(() => {
  return localStorage.getItem("theme") ?? "light";
});

// Expensive computation
const [grid, setGrid] = useState(() => createInitialGrid(100, 100));

// Parsing
const [filters, setFilters] = useState(() => parseQuery(window.location.search));
```

### Initializer rules

- Must be pure and take no arguments.
- In Strict Mode it may be called twice in development; the second result is discarded.
- Not needed for cheap values: `useState(0)`, `useState([])`, `useState({})` are all fine.

### Persisting state to localStorage

```jsx
function useLocalStorage(key, initial) {
  const [value, setValue] = useState(() => {
    try {
      const saved = localStorage.getItem(key);
      return saved !== null ? JSON.parse(saved) : initial;
    } catch {
      return initial;
    }
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}

const [name, setName] = useLocalStorage("name", "");
```

On the server (SSR), `localStorage` does not exist. Guard with `typeof window !== "undefined"`, or read it in an effect to avoid hydration mismatches.

---

## 8. Immutability and Why It Matters

JavaScript values: primitives (number, string, boolean, null, undefined, bigint, symbol) are immutable. Objects and arrays are **mutable**, but in React state you must treat them as **read-only**.

```jsx
const [position, setPosition] = useState({ x: 0, y: 0 });

// WRONG: mutation; React sees the same object reference and does not re-render
position.x = 100;

// RIGHT: replace with a new object
setPosition({ x: 100, y: 0 });
```

### Why not mutate?

1. **Change detection**: React compares by reference (`Object.is`). A mutated object has the same reference, so React thinks nothing changed and may skip the render.
2. **Memoisation**: `React.memo`, `useMemo`, `useEffect` dependencies rely on reference changes.
3. **Snapshots and time travel**: previous renders hold references to old state; mutating corrupts them.
4. **Concurrent features**: React may render multiple versions of the UI; shared mutable state causes tearing.
5. **Predictability and debugging**: easy undo/redo, simple comparisons.

### Local mutation is fine

Mutating an object you just created in the same function is harmless:

```jsx
function handleAdd() {
  const next = [...items]; // new array, not yet shared
  next.push(newItem);      // mutating our own copy is fine
  setItems(next);
}
```

### Shallow copy: spread

Spread copies one level. Nested objects are still shared by reference.

```jsx
const a = { name: "A", address: { city: "X" } };
const b = { ...a };
b.address.city = "Y";  // also changes a.address.city, the same nested object
```

For nested updates, copy **each level** on the path (section 9) or use Immer (section 11). `structuredClone(obj)` makes a deep copy but is wasteful for large state.

---

## 9. Updating Objects in State

### Replace properties with spread

```jsx
function Form() {
  const [person, setPerson] = useState({ firstName: "Ada", lastName: "Lovelace", age: 36 });

  function handleFirstNameChange(e) {
    setPerson({
      ...person,                  // copy the other fields
      firstName: e.target.value,  // override this one (later keys win)
    });
  }
  // ...
}
```

### One handler for many fields

Computed property names `[e.target.name]` plus matching `name` attributes:

```jsx
function handleChange(e) {
  const { name, value } = e.target;
  setPerson((prev) => ({ ...prev, [name]: value }));
}

<input name="firstName" value={person.firstName} onChange={handleChange} />
<input name="lastName" value={person.lastName} onChange={handleChange} />
```

### Nested objects

```jsx
const [person, setPerson] = useState({
  name: "Niki",
  artwork: { title: "Blue Nana", city: "Hamburg" },
});

function handleCityChange(e) {
  setPerson({
    ...person,
    artwork: {
      ...person.artwork,         // copy the nested object too
      city: e.target.value,
    },
  });
}
```

Objects are not truly "nested"; `person.artwork` is just another object that `person` points to. Every object on the path from the root to the changed value needs a new copy. Unchanged branches keep their references (structural sharing), which keeps memoisation effective.

### Removing a property

```jsx
const { age, ...rest } = person; // rest is a copy without age
setPerson(rest);
```

### Updating after async work

Use an updater so you do not overwrite changes made in the meantime:

```jsx
async function loadAvatar() {
  const url = await fetchAvatar();
  setUser((prev) => ({ ...prev, avatar: url }));
}
```

### Objects as a single piece of state?

Group values that always change together (`{x, y}`); separate values that change independently (section 12).

---

## 10. Updating Arrays in State

Avoid mutating methods; use methods that return new arrays.

| Action | Avoid (mutates) | Prefer (new array) |
| --- | --- | --- |
| add | `push`, `unshift` | `[...arr, item]`, `[item, ...arr]` |
| remove | `pop`, `shift`, `splice` | `filter`, `toSpliced`, `slice` |
| replace | `arr[i] = x`, `splice` | `map`, `with` |
| sort | `sort`, `reverse` | copy first, or `toSorted`, `toReversed` |

### Adding

```jsx
setTodos((prev) => [...prev, { id: crypto.randomUUID(), text, done: false }]);   // end
setTodos((prev) => [{ id: crypto.randomUUID(), text, done: false }, ...prev]);   // start
```

### Removing

```jsx
setTodos((prev) => prev.filter((t) => t.id !== id));
```

### Transforming / replacing one item

```jsx
setTodos((prev) =>
  prev.map((t) => (t.id === id ? { ...t, done: !t.done } : t))
);
```

Note that the changed item needs a new object too: `{ ...t, done: !t.done }`.

### Replace by index with `with` (ES2023)

```jsx
setList((prev) => prev.with(2, "new value"));
```

### Inserting in the middle

```jsx
setList((prev) => [...prev.slice(0, index), newItem, ...prev.slice(index)]);
```

### Reversing and sorting

```jsx
setList((prev) => prev.toReversed());
setList((prev) => prev.toSorted((a, b) => a.n - b.n));
// older runtimes: [...prev].reverse(), [...prev].sort(...)
```

### Arrays inside objects inside arrays

```jsx
setArtList((prev) =>
  prev.map((artwork) =>
    artwork.id === id ? { ...artwork, seen: nextSeen } : artwork
  )
);
```

### Updating nested array items

```jsx
setProject((prev) => ({
  ...prev,
  tasks: prev.tasks.map((t) => (t.id === taskId ? { ...t, done: true } : t)),
}));
```

### Remember: object copies in arrays are shallow

```jsx
const copy = [...todos];
copy[0].done = true; // still MUTATES the object shared with state!
```

Copying the array is not enough if you mutate the objects inside.

---

## 11. Nested and Complex State with Immer

When state is deeply nested, spread syntax is verbose. **Immer** lets you write "mutating" code that produces immutable updates on a draft.

```bash
npm install immer use-immer
```

```jsx
import { useImmer } from "use-immer";

function Profile() {
  const [person, updatePerson] = useImmer({
    name: "Niki",
    artwork: { title: "Blue Nana", city: "Hamburg" },
    tags: ["a", "b"],
  });

  function handleCity(e) {
    updatePerson((draft) => {
      draft.artwork.city = e.target.value; // looks like mutation, safe under Immer
    });
  }

  function addTag(tag) {
    updatePerson((draft) => {
      draft.tags.push(tag);
    });
  }
}
```

Or with plain `produce`:

```jsx
import { produce } from "immer";

setState((prev) =>
  produce(prev, (draft) => {
    draft.artwork.city = "Lagos";
  })
);
```

### Why it works

Immer records changes on a proxy "draft", then creates a new immutable object that copies only the changed path. The original is untouched.

### When to use

- Deeply nested updates.
- Many different update shapes in one component.
- Consider `useReducer` for complex state transitions (the two pair well).

---

## 12. Multiple State Variables

You may call `useState` many times in one component.

```jsx
function Form() {
  const [name, setName] = useState("");
  const [age, setAge] = useState(0);
  const [agree, setAgree] = useState(false);
  // ...
}
```

### When one object is better

Combine state that **changes together** so you never forget to update both:

```jsx
// Two variables updated together on every move
const [x, setX] = useState(0);
const [y, setY] = useState(0);

// Better as one
const [position, setPosition] = useState({ x: 0, y: 0 });
```

### When to split

If the variables are independent, keep them separate; it is simpler to update.

### When many variables get messy

If updates need several variables changed together according to rules (loading, error, data), switch to `useReducer`:

```jsx
function reducer(state, action) {
  switch (action.type) {
    case "fetch":   return { status: "loading", data: null, error: null };
    case "success": return { status: "success", data: action.data, error: null };
    case "error":   return { status: "error", data: null, error: action.error };
    default: throw new Error("Unknown action");
  }
}
const [state, dispatch] = useReducer(reducer, { status: "idle", data: null, error: null });
```

---

## 13. Choosing the State Structure

Good structure makes components easier to modify and debug.

### Principle 1: group related state

If you always update two variables together, merge them into one.

### Principle 2: avoid contradictions

```jsx
// BAD: isSending and isSent can both be true by mistake
const [isSending, setIsSending] = useState(false);
const [isSent, setIsSent] = useState(false);

// GOOD: one status, impossible states are impossible
const [status, setStatus] = useState("typing"); // "typing" | "sending" | "sent"
const isSending = status === "sending"; // derived
const isSent = status === "sent";
```

### Principle 3: avoid redundant state

If a value can be calculated from props or other state, **do not store it** (section 14).

```jsx
// BAD
const [firstName, setFirstName] = useState("");
const [lastName, setLastName] = useState("");
const [fullName, setFullName] = useState(""); // redundant

// GOOD
const fullName = `${firstName} ${lastName}`;
```

### Principle 4: avoid duplication

Do not store the same data in several places, especially copies of objects.

```jsx
// BAD: selectedItem is a COPY of an object in items; edits to items go stale
const [items, setItems] = useState(initialItems);
const [selectedItem, setSelectedItem] = useState(items[0]);

// GOOD: store the id
const [selectedId, setSelectedId] = useState(items[0].id);
const selectedItem = items.find((i) => i.id === selectedId);
```

### Principle 5: avoid deeply nested state

Normalise (flatten) relational data, like a database:

```jsx
// Deeply nested tree: awkward to update
{ id: 0, children: [{ id: 1, children: [{ id: 2, children: [] }] }] }

// Normalised: lookup by id
const [plan, setPlan] = useState({
  0: { id: 0, title: "(Root)", childIds: [1, 2] },
  1: { id: 1, title: "Earth",  childIds: [3] },
  2: { id: 2, title: "Moon",   childIds: [] },
  3: { id: 3, title: "Africa", childIds: [] },
});

function handleDelete(parentId, childId) {
  setPlan((prev) => {
    const parent = prev[parentId];
    return {
      ...prev,
      [parentId]: { ...parent, childIds: parent.childIds.filter((id) => id !== childId) },
    };
  });
}
```

### Principle 6: keep UI state minimal

What actually needs to be remembered? Selected id, text typed, open/closed, current page. Not "the list of visible results" (derive it).

### Questions to decide whether something is state

1. Does it change over time? If no, it is a constant.
2. Is it passed from a parent via props? If yes, not state here.
3. Can you compute it from other state or props? If yes, do not store it.

---

## 14. Derived State: Do Not Duplicate

**Derived state** is a value computed from props or other state. Compute it during rendering, do not mirror it in state.

### Anti-pattern: copying props into state

```jsx
function Message({ messageColor }) {
  // BUG: color is initialised only once; later prop changes are ignored
  const [color, setColor] = useState(messageColor);
  return <p style={{ color }}>Hi</p>;
}

// FIX: use the prop directly
function Message({ messageColor }) {
  return <p style={{ color: messageColor }}>Hi</p>;
}
```

If you intend the prop to be only an initial value, name it so: `initialColor` or `defaultColor`.

### Anti-pattern: syncing with an effect

```jsx
// BAD: extra render, flicker, bugs
const [fullName, setFullName] = useState("");
useEffect(() => {
  setFullName(first + " " + last);
}, [first, last]);

// GOOD
const fullName = first + " " + last;
```

### Expensive derivations

```jsx
const visibleTodos = useMemo(() => getFilteredTodos(todos, filter), [todos, filter]);
```

`useMemo` caches the calculation; it does not change the rule that the value is derived. With the React Compiler it is often automatic.

### Resetting state when a prop changes

Instead of an effect, use a `key` (section 16), or adjust state during render (section 17).

---

## 15. Lifting State Up

When two components need to share state or stay in sync, move the state to their **closest common parent** and pass it down via props. Data flows down; events flow up.

### Step 1: independent state (the problem)

```jsx
function Panel({ title, children }) {
  const [isActive, setIsActive] = useState(false); // each Panel has its own
  return (
    <section>
      <h3>{title}</h3>
      {isActive ? <p>{children}</p> : <button onClick={() => setIsActive(true)}>Show</button>}
    </section>
  );
}
```

Both panels can be open at the same time. We want an accordion: only one open.

### Step 2: make the child controlled

```jsx
function Panel({ title, children, isActive, onShow }) {
  return (
    <section>
      <h3>{title}</h3>
      {isActive ? <p>{children}</p> : <button onClick={onShow}>Show</button>}
    </section>
  );
}
```

### Step 3: parent owns the state

```jsx
function Accordion() {
  const [activeIndex, setActiveIndex] = useState(0);

  return (
    <>
      <Panel title="About" isActive={activeIndex === 0} onShow={() => setActiveIndex(0)}>
        Almaty has about 2 million people.
      </Panel>
      <Panel title="Etymology" isActive={activeIndex === 1} onShow={() => setActiveIndex(1)}>
        The name comes from the word for apple.
      </Panel>
    </>
  );
}
```

### Controlled vs uncontrolled components

| | Controlled | Uncontrolled |
| --- | --- | --- |
| Source of truth | parent props | own local state |
| Flexibility | high | low |
| Configuration | needs props | zero config |

It is common to support both: a `value` + `onChange` pair for controlled mode and `defaultValue` for uncontrolled mode.

### Single source of truth

Every piece of state should live in exactly one component. Do not copy it into children; pass it down.

### Temperature converter example

```jsx
function TemperatureInput({ scale, value, onChange }) {
  return (
    <label>
      {scale === "c" ? "Celsius" : "Fahrenheit"}:
      <input value={value} onChange={(e) => onChange(e.target.value)} />
    </label>
  );
}

function Calculator() {
  const [temp, setTemp] = useState({ value: "", scale: "c" });

  const celsius = temp.scale === "f" ? toCelsius(temp.value) : temp.value;
  const fahrenheit = temp.scale === "c" ? toFahrenheit(temp.value) : temp.value;

  return (
    <>
      <TemperatureInput scale="c" value={celsius} onChange={(v) => setTemp({ value: v, scale: "c" })} />
      <TemperatureInput scale="f" value={fahrenheit} onChange={(v) => setTemp({ value: v, scale: "f" })} />
    </>
  );
}
```

The state records only the last edited value and its scale; the other value is derived.

### When lifting gets painful

Passing props through many layers (prop drilling): use composition (`children`), Context, or a state library (Zustand, Redux Toolkit, Jotai).

---

## 16. Preserving and Resetting State

### State is tied to position in the tree

```jsx
{isFancy ? <Counter isFancy={true} /> : <Counter isFancy={false} />}
// Same component, same position: state is PRESERVED when isFancy toggles
```

React preserves state as long as the same component type renders at the same position.

### State is lost when the component is removed or its type changes

```jsx
{showA ? <Counter /> : null}       // unmounts, state lost when hidden
{isPaused ? <p>Paused</p> : <Counter />} // different type: state resets
```

### Resetting with different positions

```jsx
{isPlayerA && <Counter person="Taylor" />}
{!isPlayerA && <Counter person="Sarah" />}
// Different "slots" (the false value occupies a slot), so each gets separate state
```

### Resetting with a key

Give the component a `key` that identifies the thing the state belongs to. When the key changes, React discards the old instance and creates a new one with fresh state.

```jsx
function App() {
  const [to, setTo] = useState(contacts[0]);
  return (
    <>
      <ContactList contacts={contacts} onSelect={setTo} />
      {/* Without key: the draft message stays when you switch contacts */}
      <Chat key={to.id} contact={to} />
    </>
  );
}

function Chat({ contact }) {
  const [text, setText] = useState(""); // reset whenever the key changes
  return <textarea value={text} onChange={(e) => setText(e.target.value)} />;
}
```

### Preserving state for hidden UI

Not rendering destroys state. To keep it:

- Render all and hide with CSS (`hidden`).
- Lift the state up so it lives in a parent that stays mounted.
- Persist to `localStorage` or a URL param.
- Use `<Activity mode="hidden">` in newer React versions: UI is hidden but state is preserved.

### Do not define components inside components

```jsx
function Parent() {
  // BAD: a new Child type on every render, so its state resets each time
  function Child() {
    const [n, setN] = useState(0);
    return <button onClick={() => setN(n + 1)}>{n}</button>;
  }
  return <Child />;
}
```

Define components at the top level of the module.

---

## 17. Storing Previous Values and Adjusting State on Props Change

Sometimes state must react to a prop change. Prefer, in order:

1. Derive it (no state).
2. Reset with a `key`.
3. Adjust state during rendering (below).
4. As a last resort an effect (causes an extra render pass).

### Adjusting state during render

```jsx
function List({ items }) {
  const [isReverse, setIsReverse] = useState(false);
  const [selection, setSelection] = useState(null);

  // Reset selection when items change, without an effect
  const [prevItems, setPrevItems] = useState(items);
  if (items !== prevItems) {
    setPrevItems(items);
    setSelection(null);   // allowed: setting state of THIS component during its render
  }
  // ...
}
```

React re-runs the component immediately with the updated state, before rendering children, so there is no flash of stale UI. The condition is essential: without it, an infinite loop results.

An even better design here is to store `selectedId` and derive the selection from `items`:

```jsx
const selection = items.find((i) => i.id === selectedId) ?? null;
```

### Previous value with state

```jsx
function usePrevious(value) {
  const [current, setCurrent] = useState(value);
  const [previous, setPrevious] = useState(null);
  if (value !== current) {
    setPrevious(current);
    setCurrent(value);
  }
  return previous;
}
```

(An alternative uses `useRef` updated in an effect; reading refs during render is discouraged.)

---

## 18. State Versus Refs and Other Tools

| Need | Tool |
| --- | --- |
| Value shown on screen, change must re-render | `useState` |
| Complex transitions, many related fields | `useReducer` |
| Value that must persist but should NOT trigger render (timer id, previous value, DOM node) | `useRef` |
| Shared across distant components | Context, or a store |
| Server data with caching | TanStack Query, SWR, framework loaders |
| Value in URL (filters, page) | router search params |
| Computed from state | plain variable / `useMemo` |
| Form state | `useState`, `useActionState`, form libraries |

### Ref example: timer id

```jsx
function Stopwatch() {
  const [now, setNow] = useState(null);
  const [startTime, setStartTime] = useState(null);
  const intervalRef = useRef(null); // changing it does not re-render

  function handleStart() {
    setStartTime(Date.now());
    setNow(Date.now());
    clearInterval(intervalRef.current);
    intervalRef.current = setInterval(() => setNow(Date.now()), 10);
  }

  function handleStop() {
    clearInterval(intervalRef.current);
  }

  const secondsPassed = startTime != null && now != null ? (now - startTime) / 1000 : 0;

  return (
    <>
      <h1>Time passed: {secondsPassed.toFixed(3)}</h1>
      <button onClick={handleStart}>Start</button>
      <button onClick={handleStop}>Stop</button>
    </>
  );
}
```

### Server state is not UI state

Data fetched from a server is a cache of remote data. Libraries manage loading, errors, refetching, deduplication far better than manual `useState + useEffect`.

### Context as state transport

```jsx
const ThemeContext = createContext("light");

function App() {
  const [theme, setTheme] = useState("light");
  return (
    <ThemeContext value={{ theme, setTheme }}> {/* React 19: <Context> works as provider */}
      <Page />
    </ThemeContext>
  );
}
```

In React 18 write `<ThemeContext.Provider value={...}>`.

---

## 19. Strict Mode and Purity

In development with `<StrictMode>`, React deliberately double-invokes:

- component function bodies,
- state initializers (`useState(() => ...)`),
- updater functions,
- reducers.

If your code is pure, you will not notice. If it has side effects, they show up twice, revealing bugs.

```jsx
// IMPURE updater: mutates outside state and external counter
setCount((c) => {
  externalLog.push(c);   // side effect: runs twice in dev
  return c + 1;
});
```

Also in Strict Mode, effects run mount -> cleanup -> mount again once, to validate cleanup logic.

Rules:

- Render and updater functions: compute only, do not mutate.
- Do side effects in event handlers or effects.

---

## 20. Common Mistakes

| Mistake | Why wrong | Fix |
| --- | --- | --- |
| `count++` or `count = count + 1` | local variable change, no render | `setCount(c => c + 1)` |
| `state.x = 1; setState(state)` | same reference, no re-render | `setState({ ...state, x: 1 })` |
| `arr.push(x); setArr(arr)` | mutation, same reference | `setArr([...arr, x])` |
| Expecting the new value right after `setX` | state is a snapshot | use a local variable or effect |
| Three `setCount(count + 1)` | all use the same snapshot | updater functions |
| `useState(expensive())` | runs every render | `useState(() => expensive())` or `useState(expensive)` |
| Copying props into state | ignores later prop changes | use props directly, or key to reset |
| Storing derived data | gets out of sync | compute during render |
| Hooks in `if` / loops | order changes, error | hooks at top level |
| Updating state in render body unconditionally | infinite loop | move to handler/effect or guard condition |
| Storing a function with `setFn(fn)` | called as updater | `setFn(() => fn)` |
| Components defined inside components | state resets every render | define at module level |
| Using index as key for stateful list items | state sticks to position | stable ids |
| Shallow copy but mutate nested | nested mutation | copy every level or Immer |
| `setState` in `useEffect` without deps | infinite loop | add deps / remove need |

### Example: infinite loop

```jsx
function Bad() {
  const [n, setN] = useState(0);
  setN(n + 1); // "Too many re-renders": setting state unconditionally while rendering
  return <p>{n}</p>;
}
```

---

## Quick Cheat Sheet

```jsx
// Declare
const [value, setValue] = useState(initial);
const [value, setValue] = useState(() => expensive());   // lazy

// Update
setValue(next);                    // replace
setValue((prev) => prev + 1);      // based on previous

// Object
setObj((p) => ({ ...p, key: val }));
setObj((p) => ({ ...p, nested: { ...p.nested, key: val } }));

// Array
setArr((p) => [...p, item]);                              // add
setArr((p) => p.filter((x) => x.id !== id));              // remove
setArr((p) => p.map((x) => x.id === id ? { ...x, k: v } : x)); // update
setArr((p) => p.toSorted(cmp));                           // sort

// Reset subtree state
<Form key={id} />

// Derived, not stored
const total = items.reduce((s, i) => s + i.price, 0);

// Lift state: parent holds state, children get value + onChange
<Child value={value} onChange={setValue} />
```

Key facts:

- State is a snapshot per render; setters schedule the next render.
- Updates are batched (React 18+: everywhere).
- Updater functions when new state depends on old state.
- Never mutate; always create new objects/arrays.
- Initial value used once; use a function for expensive init.
- Store the minimum, derive the rest.
- Same position and type preserves state; `key` resets it.
- Share state by lifting it to the nearest common parent.

---

## Practice Questions

**1. Why does a plain `let count = 0` variable not work for UI that changes?**

<details>
<summary>Answer</summary>

Local variables are re-created on each render, so changes do not persist, and changing them does not tell React to re-render. `useState` preserves the value between renders and its setter triggers a re-render.

</details>

**2. What is logged and what is displayed after one click?**

```jsx
const [count, setCount] = useState(0);
function handleClick() {
  setCount(count + 1);
  setCount(count + 1);
  console.log(count);
}
```

<details>
<summary>Answer</summary>

It logs `0` (state is a snapshot for this render) and, after the re-render, displays `1`, because both calls queue "set to 0 + 1". With `setCount(c => c + 1)` twice, the display would be 2.

</details>

**3. What does batching mean, and what changed in React 18?**

<details>
<summary>Answer</summary>

React collects all state updates made during an event and applies them with a single re-render. In React 18 (using `createRoot`) automatic batching also covers updates inside promises, timeouts and native event handlers, not only React event handlers.

</details>

**4. When must you use the functional form of the setter?**

<details>
<summary>Answer</summary>

When the next value depends on the previous state, especially with multiple updates in one event, in async callbacks, intervals, or any closure that could hold a stale value: `setCount(c => c + 1)`.

</details>

**5. What is the difference between `useState(compute())` and `useState(() => compute())`?**

<details>
<summary>Answer</summary>

The first calls `compute()` on every render (its result is only used the first time). The second passes an initializer that React calls once, on the initial render. Use lazy initialization for expensive or I/O work such as parsing or reading `localStorage`.

</details>

**6. Why is `user.name = "Bo"; setUser(user);` wrong?**

<details>
<summary>Answer</summary>

It mutates the existing object and passes the same reference, so React's `Object.is` comparison sees no change and may skip rendering. It also corrupts earlier snapshots and breaks memoisation. Use `setUser({ ...user, name: "Bo" })` or `setUser(u => ({ ...u, name: "Bo" }))`.

</details>

**7. Write the immutable updates to add, remove, and toggle a todo item.**

<details>
<summary>Answer</summary>

```jsx
setTodos((p) => [...p, newTodo]);
setTodos((p) => p.filter((t) => t.id !== id));
setTodos((p) => p.map((t) => (t.id === id ? { ...t, done: !t.done } : t)));
```

</details>

**8. Why is `const [full, setFull] = useState(first + " " + last)` plus an effect to keep it updated a bad idea?**

<details>
<summary>Answer</summary>

`full` is derived state. Storing it duplicates data, requires an extra render when the effect runs, and can briefly show stale values. Compute it during render: `const full = first + " " + last`.

</details>

**9. How can you reset a component's state when a prop such as `userId` changes, without an effect?**

<details>
<summary>Answer</summary>

Give the component a key: `<Profile key={userId} userId={userId} />`. A different key makes React unmount the old instance and mount a new one with fresh state. (Another option is storing the previous prop and adjusting state during render, but `key` is usually best.)

</details>

**10. Two sibling components must show the same selected item. Where should the state live and how do they use it?**

<details>
<summary>Answer</summary>

In their closest common parent (lifting state up). The parent holds `selectedId` with `useState`, passes the value down as props, and passes a setter or `onSelect` callback so children can request changes. This keeps a single source of truth. If the passing becomes too deep, consider Context or a store.

</details>
