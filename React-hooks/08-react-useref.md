# React `useRef` Hook

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Is a Ref](#1-what-is-a-ref)
2. [Basic Syntax and the Ref Object](#2-basic-syntax-and-the-ref-object)
3. [Mutable Refs as Instance Variables](#3-mutable-refs-as-instance-variables)
4. [Refs vs State](#4-refs-vs-state)
5. [DOM Refs](#5-dom-refs)
6. [Refs for Lists and Multiple Elements](#6-refs-for-lists-and-multiple-elements)
7. [Passing Refs to Child Components](#7-passing-refs-to-child-components)
8. [forwardRef and Ref as a Prop in React 19](#8-forwardref-and-ref-as-a-prop-in-react-19)
9. [Callback Refs](#9-callback-refs)
10. [useImperativeHandle](#10-useimperativehandle)
11. [Storing Timers and Other Handles](#11-storing-timers-and-other-handles)
12. [Previous Value Pattern](#12-previous-value-pattern)
13. [Latest Value and Other Patterns](#13-latest-value-and-other-patterns)
14. [Pitfalls and Best Practices](#14-pitfalls-and-best-practices)
15. [Quick Cheat Sheet](#quick-cheat-sheet)
16. [Practice Questions](#practice-questions)

---

## 1. What Is a Ref

State is how a component remembers values that affect what is displayed. But sometimes a component needs to remember something that **does not affect the screen**, or needs to reach a **DOM node** directly.

`useRef` gives you a container that:

- Survives re-renders (the same object is returned every render).
- Can be changed freely (`ref.current = ...`).
- Does **not** trigger a re-render when changed.

```jsx
import { useRef } from "react";

function Example() {
  const ref = useRef(0);
  // ref is { current: 0 }
}
```

Two main uses:

1. **A mutable box** for values that are not part of rendering output (timer IDs, previous values, flags, instances).
2. **A handle to a DOM element** (focus, scroll, measure, play a video).

---

## 2. Basic Syntax and the Ref Object

```jsx
const ref = useRef(initialValue);
```

- Returns a plain object `{ current: initialValue }`.
- The **same object** is returned on every render of that component instance.
- `initialValue` is only used on the first render; later values are ignored.
- Mutating `ref.current` does not cause a re-render.

```jsx
function Counter() {
  const countRef = useRef(0);

  function handleClick() {
    countRef.current += 1;
    console.log("clicked", countRef.current); // value updates immediately
  }

  console.log("render"); // does NOT log again after clicking
  return <button onClick={handleClick}>Click (UI never updates)</button>;
}
```

Clicking updates `countRef.current` but the screen does not change because React is not told to re-render.

### Under the hood (conceptually)

`useRef` is like:

```jsx
function useRef(initialValue) {
  const [ref] = useState({ current: initialValue });
  return ref; // same object forever
}
```

### Lazy initialization

If creating the initial value is expensive, do not do it on every render:

```jsx
// Bad: `new Player()` is constructed every render (result discarded after the first)
const playerRef = useRef(new Player());

// Better: initialize lazily
const playerRef = useRef(null);
function getPlayer() {
  if (playerRef.current === null) {
    playerRef.current = new Player();
  }
  return playerRef.current;
}
// Call getPlayer() in event handlers or effects, not during render logic that matters for output.
```

### TypeScript note

```tsx
const inputRef = useRef<HTMLInputElement>(null);   // DOM ref: React sets .current
const timerRef = useRef<number | null>(null);      // mutable value
const countRef = useRef(0);                        // inferred as MutableRefObject / RefObject<number>
```

In React 19 types, `useRef` requires an argument (`useRef(null)`), and all refs are mutable `{ current: T }`.

---

## 3. Mutable Refs as Instance Variables

In class components you used `this.something = ...` for data that is not state. Refs play that role in function components.

```jsx
function Stopwatch() {
  const [now, setNow] = useState(null);
  const [startTime, setStartTime] = useState(null);
  const intervalRef = useRef(null); // handle, not displayed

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

`startTime` and `now` are state because they change what is shown. `intervalRef` is a ref because the interval ID is never displayed.

### Good candidates for refs

| Value | Why a ref |
|---|---|
| Timeout / interval IDs | Needed for cleanup, never rendered |
| `AbortController` for a request | Used to cancel, not shown |
| WebSocket / third-party instance | Long-lived object, not UI |
| "Has already run" flags | Internal bookkeeping |
| Previous prop/state value | Read-only history |
| Latest callback / value for async code | Avoid stale closures |
| Scroll position, drag start coordinates | Changes at high frequency, no render needed |

---

## 4. Refs vs State

| | `useState` | `useRef` |
|---|---|---|
| Returns | `[value, setValue]` | `{ current }` |
| Changing it triggers a re-render | Yes | No |
| Mutable in place | No (treat as immutable, call setter) | Yes (`ref.current = x`) |
| Value read during render is reliable | Yes (snapshot) | Avoid (can be out of sync with UI) |
| Updates are batched and take effect next render | Yes | Immediate |
| Use for | Anything shown on screen | Anything not shown, plus DOM handles |

### Rule of thumb

> If changing the value should change what the user sees, use state.
> If it is "behind the scenes" bookkeeping, use a ref.

### Wrong: using a ref for UI data

```jsx
function BadCounter() {
  const count = useRef(0);
  return (
    <button onClick={() => (count.current += 1)}>
      {count.current} {/* stuck: no re-render, so it shows stale 0 */}
    </button>
  );
}
```

### Do not read or write `ref.current` during render

React expects render to be pure. Reading or writing `ref.current` in the render body makes behaviour depend on hidden mutable data, which breaks under concurrent rendering and Strict Mode (render may run twice or be discarded).

```jsx
function Bad() {
  const renders = useRef(0);
  renders.current += 1;           // write during render: impure
  return <p>Rendered {renders.current} times</p>; // read during render: unreliable
}
```

Allowed places to touch `ref.current`: **event handlers** and **effects**. (The only render-time exception is lazy initialization, shown in section 2.)

### Why `setState` batching differs from refs

```jsx
const [n, setN] = useState(0);
const nRef = useRef(0);

function handle() {
  setN(n + 1);
  console.log(n);            // still the OLD value (snapshot)

  nRef.current = nRef.current + 1;
  console.log(nRef.current); // NEW value immediately
}
```

---

## 5. DOM Refs

Pass the ref to the `ref` attribute of a host element (`<div>`, `<input>`, ...). React sets `ref.current` to the DOM node after commit, and back to `null` when the element is removed.

```jsx
import { useRef } from "react";

function TextInputWithFocus() {
  const inputRef = useRef(null);

  function handleClick() {
    inputRef.current.focus(); // DOM method
  }

  return (
    <>
      <input ref={inputRef} />
      <button onClick={handleClick}>Focus the input</button>
    </>
  );
}
```

### Timeline

| Moment | `inputRef.current` |
|---|---|
| During first render | `null` (DOM does not exist yet) |
| After commit | the `<input>` DOM node |
| After the element unmounts | `null` |

So in render you cannot use it. Use it in event handlers and effects.

### Autofocus on mount

```jsx
function SearchBox() {
  const ref = useRef(null);

  useEffect(() => {
    ref.current.focus(); // DOM exists by the time effects run
  }, []);

  return <input ref={ref} placeholder="Search..." />;
}
```

### Scrolling into view

```jsx
function Messages({ messages }) {
  const bottomRef = useRef(null);

  useEffect(() => {
    bottomRef.current?.scrollIntoView({ behavior: "smooth" });
  }, [messages.length]);

  return (
    <ul>
      {messages.map((m) => <li key={m.id}>{m.text}</li>)}
      <li ref={bottomRef} />
    </ul>
  );
}
```

### Measuring

```jsx
function Box() {
  const ref = useRef(null);
  const [width, setWidth] = useState(0);

  useLayoutEffect(() => {
    setWidth(ref.current.getBoundingClientRect().width);
  }, []);

  return <div ref={ref}>I am {width}px wide</div>;
}
```

### Media control

```jsx
function VideoPlayer({ src }) {
  const videoRef = useRef(null);
  const [playing, setPlaying] = useState(false);

  function toggle() {
    const video = videoRef.current;
    if (video.paused) {
      video.play();
      setPlaying(true);
    } else {
      video.pause();
      setPlaying(false);
    }
  }

  return (
    <>
      <video ref={videoRef} src={src} width="300" />
      <button onClick={toggle}>{playing ? "Pause" : "Play"}</button>
    </>
  );
}
```

### When to use DOM refs

Use refs for things React's declarative model cannot express: focus, text selection, scrolling, measuring, media playback, triggering animations, integrating third-party DOM libraries.

Avoid using refs to change things React manages (adding/removing nodes, setting text content, editing class names). That fights React and gets overwritten on the next render.

```jsx
// Do not do this: React will lose track of the node
ref.current.remove();

// Do this
{show && <div>...</div>}
```

Safe case: calling non-destructive methods (`focus`, `scrollIntoView`) is fine.

---

## 6. Refs for Lists and Multiple Elements

You cannot call `useRef` in a loop. Options:

### 6.1 One ref holding a Map (with callback refs)

```jsx
function Gallery({ items }) {
  const nodesRef = useRef(null);

  function getMap() {
    if (!nodesRef.current) nodesRef.current = new Map();
    return nodesRef.current;
  }

  function scrollTo(id) {
    getMap().get(id)?.scrollIntoView({ behavior: "smooth", inline: "center" });
  }

  return (
    <>
      <nav>
        {items.map((item) => (
          <button key={item.id} onClick={() => scrollTo(item.id)}>{item.title}</button>
        ))}
      </nav>
      <ul>
        {items.map((item) => (
          <li
            key={item.id}
            ref={(node) => {
              const map = getMap();
              if (node) map.set(item.id, node);   // attached
              else map.delete(item.id);            // detached
            }}
          >
            <img src={item.src} alt={item.title} />
          </li>
        ))}
      </ul>
    </>
  );
}
```

### 6.2 Array of refs collected through a callback

```jsx
const itemsRef = useRef([]);

{items.map((item, i) => (
  <li key={item.id} ref={(el) => { itemsRef.current[i] = el; }}>{item.text}</li>
))}
```

Remember that entries can be `null` for removed nodes.

### 6.3 Extract a child component

Often simplest: give each item its own component, which owns its own ref.

```jsx
function Row({ item }) {
  const ref = useRef(null);
  // each Row has its own ref
  return <li ref={ref}>{item.text}</li>;
}
```

---

## 7. Passing Refs to Child Components

By default, you cannot attach a ref to a **custom component** in React 18 and earlier: the `ref` prop is not passed down.

```jsx
// React 18: warning, ref is null
function MyInput(props) {
  return <input {...props} />;
}

const ref = useRef(null);
<MyInput ref={ref} />; // ref.current stays null
```

Reason: React protects components from reaching into each other's DOM by accident. A parent must have an explicit opt-in from the child.

Two ways to opt in:

1. `forwardRef` (React 18 and earlier; still works in 19 but deprecated for new code).
2. **Receive `ref` as a regular prop** (React 19).

---

## 8. forwardRef and Ref as a Prop in React 19

### React 19: `ref` is a normal prop for function components

```jsx
// React 19
function MyInput({ placeholder, ref }) {
  return <input placeholder={placeholder} ref={ref} />;
}

function Form() {
  const inputRef = useRef(null);
  return (
    <>
      <MyInput ref={inputRef} placeholder="Name" />
      <button onClick={() => inputRef.current.focus()}>Focus</button>
    </>
  );
}
```

No wrapper is required. `forwardRef` will be deprecated in a future release; a codemod exists to migrate.

### React 18 and earlier: `forwardRef`

```jsx
import { forwardRef } from "react";

const MyInput = forwardRef(function MyInput({ placeholder }, ref) {
  return <input placeholder={placeholder} ref={ref} />;
});
```

`forwardRef` takes a render function with `(props, ref)`. The `ref` is the second argument, not part of props.

### Comparison

| | React 18 `forwardRef` | React 19 ref as prop |
|---|---|---|
| Declaration | `forwardRef((props, ref) => ...)` | `function C({ ref, ...props })` |
| Where `ref` lives | Second argument | `props.ref` |
| Class components | Not applicable | Do not receive `ref` as a prop (ref points to the instance) |
| Status | Works, to be deprecated | Recommended |

### Forwarding to a nested element, with other props

```jsx
function FancyInput({ label, ref, ...rest }) {
  return (
    <label>
      {label}
      <input ref={ref} {...rest} />
    </label>
  );
}
```

### Forwarding through several layers

```jsx
function Outer({ ref, ...props }) {
  return <Inner ref={ref} {...props} />; // simply pass it on
}
```

### Cleanup function in ref callbacks (React 19)

Ref callbacks can now return a cleanup function; see the next section.

---

## 9. Callback Refs

Instead of a ref object, `ref` accepts a **function**. React calls it with the DOM node when the element is attached and with `null` when detached.

```jsx
function MeasureExample() {
  const [height, setHeight] = useState(0);

  const measuredRef = useCallback((node) => {
    if (node !== null) {
      setHeight(node.getBoundingClientRect().height);
    }
  }, []);

  return (
    <>
      <h1 ref={measuredRef}>Hello, world</h1>
      <h2>The above header is {Math.round(height)}px tall</h2>
    </>
  );
}
```

### Why callback refs are useful

- You need to run code **the moment** a node appears (a `useRef` plus `useEffect` waits for effect timing and does not notice if a conditionally rendered node appears later).
- Dynamic lists (see section 6).
- Observing a node with a third-party observer.

```jsx
// Conditional node: useEffect with [] would miss it, a callback ref does not
function Panel() {
  const [open, setOpen] = useState(false);

  const focusOnMount = useCallback((node) => {
    node?.focus();
  }, []);

  return (
    <>
      <button onClick={() => setOpen(true)}>Open</button>
      {open && <input ref={focusOnMount} />}
    </>
  );
}
```

### Cleanup return value (React 19)

```jsx
<div
  ref={(node) => {
    const observer = new ResizeObserver(([entry]) => console.log(entry.contentRect));
    observer.observe(node);

    return () => observer.disconnect(); // called when the node is detached
  }}
/>
```

With a cleanup function, React will not call the callback with `null`. (In React 19 TypeScript, ref callbacks returning anything other than a function or nothing are errors, to avoid accidental implicit returns such as `ref={(el) => (x = el)}`; use braces.)

### Callback identity matters

An inline arrow function is a **new function each render**, so React detaches (calls with `null` or cleanup) and re-attaches the old and new callbacks on every render. For cheap work that is fine. For work with side effects (observers, subscriptions), memoize with `useCallback` or define it outside.

### Merging multiple refs

```jsx
function mergeRefs(...refs) {
  return (node) => {
    refs.forEach((ref) => {
      if (typeof ref === "function") ref(node);
      else if (ref != null) ref.current = node;
    });
  };
}

function Input({ ref: forwardedRef }) {
  const localRef = useRef(null);
  return <input ref={mergeRefs(forwardedRef, localRef)} />;
}
```

---

## 10. useImperativeHandle

By default, a parent that gets a ref to a child's element can call **any** DOM method on it. `useImperativeHandle` lets the child expose a **limited, custom API** instead.

```jsx
import { useImperativeHandle, useRef } from "react";

// React 19: ref as prop
function FancyInput({ ref, ...props }) {
  const inputRef = useRef(null);

  useImperativeHandle(ref, () => ({
    focus() {
      inputRef.current.focus();
    },
    clear() {
      inputRef.current.value = "";
    },
    // Not exposed: style, remove(), etc.
  }), []);

  return <input ref={inputRef} {...props} />;
}

function Parent() {
  const fancyRef = useRef(null);

  return (
    <>
      <FancyInput ref={fancyRef} />
      <button onClick={() => fancyRef.current.focus()}>Focus</button>
      <button onClick={() => fancyRef.current.clear()}>Clear</button>
    </>
  );
}
```

With React 18: wrap in `forwardRef` and use `(props, ref)`.

### Signature

```jsx
useImperativeHandle(ref, createHandle, dependencies?)
```

- `ref`: the ref passed from the parent.
- `createHandle`: returns the object that becomes `ref.current` for the parent.
- `dependencies`: like effect dependencies; recreate the handle when they change. Omit only if you intend to recreate every render.

### When to use it

Imperative APIs are an escape hatch. Prefer props when possible:

```jsx
// Imperative (use sparingly)
modalRef.current.open();

// Declarative (preferred)
<Modal isOpen={isOpen} />
```

Legitimate cases: `focus()`, `scrollTo()`, `play()/pause()`, `reset()` of uncontrolled components, wrapping third-party widgets, form libraries.

### Rule

Do not expose the whole internal state. Expose a small set of imperative actions (verbs), not data to be mutated.

---

## 11. Storing Timers and Other Handles

### Debounce with a ref

```jsx
function SearchInput({ onSearch }) {
  const timeoutRef = useRef(null);

  function handleChange(e) {
    const value = e.target.value;
    clearTimeout(timeoutRef.current);
    timeoutRef.current = setTimeout(() => onSearch(value), 400);
  }

  useEffect(() => {
    return () => clearTimeout(timeoutRef.current); // cleanup on unmount
  }, []);

  return <input onChange={handleChange} />;
}
```

A plain `let timeoutId` inside the component would reset on every render and lose the previous ID. A ref persists it.

### Cancelling an in-flight request

```jsx
function Search() {
  const controllerRef = useRef(null);
  const [results, setResults] = useState([]);

  async function search(query) {
    controllerRef.current?.abort(); // cancel previous
    const controller = new AbortController();
    controllerRef.current = controller;

    try {
      const res = await fetch(`/api/search?q=${query}`, { signal: controller.signal });
      setResults(await res.json());
    } catch (e) {
      if (e.name !== "AbortError") throw e;
    }
  }

  useEffect(() => () => controllerRef.current?.abort(), []);

  // ...
}
```

### Keeping a WebSocket

```jsx
function Chat({ url }) {
  const socketRef = useRef(null);
  const [messages, setMessages] = useState([]);

  useEffect(() => {
    const socket = new WebSocket(url);
    socketRef.current = socket;
    socket.onmessage = (e) => setMessages((m) => [...m, e.data]);
    return () => socket.close();
  }, [url]);

  function send(text) {
    socketRef.current?.send(text);
  }

  // ...
}
```

### requestAnimationFrame loop

```jsx
function Spinner() {
  const elRef = useRef(null);
  const frameRef = useRef(0);

  useEffect(() => {
    let angle = 0;
    function tick() {
      angle = (angle + 2) % 360;
      elRef.current.style.transform = `rotate(${angle}deg)`; // no re-render at 60fps
      frameRef.current = requestAnimationFrame(tick);
    }
    frameRef.current = requestAnimationFrame(tick);
    return () => cancelAnimationFrame(frameRef.current);
  }, []);

  return <div ref={elRef} className="spinner" />;
}
```

High-frequency updates that bypass React's rendering are a good use of refs; but keep them small and local.

### Tracking "is mounted" or "first render"

```jsx
function useIsFirstRender() {
  const first = useRef(true);
  useEffect(() => {
    first.current = false;
  }, []);
  return first.current; // true only for the first render
}
```

Under Strict Mode the effect setup/cleanup/setup cycle can make "run only once" tricks unreliable. Prefer designs that do not depend on them.

---

## 12. Previous Value Pattern

You often want the value a prop or state had on the **previous render**.

```jsx
function usePrevious(value) {
  const ref = useRef(undefined);

  useEffect(() => {
    ref.current = value; // runs after render, so during the next render ref holds the old value
  }, [value]);

  return ref.current; // returns the value from before this effect ran
}
```

### Usage

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  const prevCount = usePrevious(count);

  return (
    <>
      <p>Now: {count}, before: {prevCount ?? "n/a"}</p>
      <button onClick={() => setCount((c) => c + 1)}>+1</button>
    </>
  );
}
```

### How it works

| Render | `ref.current` when returned | Effect then sets to |
|---|---|---|
| 1 (count 0) | `undefined` | 0 |
| 2 (count 1) | 0 | 1 |
| 3 (count 2) | 1 | 2 |

The return statement runs during render, before the effect updates the ref, so you always get the older value.

### Caveat: render-time ref reading

This pattern reads `ref.current` during render, which violates the "do not read refs during render" guideline. It works but can be inconsistent in concurrent rendering if a render is discarded. A state-based alternative that is fully render-safe:

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  const [prevCount, setPrevCount] = useState(null);

  if (count !== prevCount) {
    setPrevCount(count);   // allowed: set state during render with a guard
    // here, `prevCount` (before this call) is the older value
  }
}
```

For most apps `usePrevious` is accepted for display/diff purposes. Do not use it to drive critical logic where a discarded render could leave stale data.

### Using the previous value to detect direction

```jsx
function ScrollDirection() {
  const [y, setY] = useState(0);
  const prevY = usePrevious(y);

  useEffect(() => {
    const onScroll = () => setY(window.scrollY);
    window.addEventListener("scroll", onScroll, { passive: true });
    return () => window.removeEventListener("scroll", onScroll);
  }, []);

  const direction = prevY === undefined ? "none" : y > prevY ? "down" : "up";
  return <p style={{ position: "fixed" }}>Scrolling {direction}</p>;
}
```

---

## 13. Latest Value and Other Patterns

### 13.1 Latest value ref (avoid stale closures)

```jsx
function useLatest(value) {
  const ref = useRef(value);
  useEffect(() => {
    ref.current = value;
  });
  return ref;
}

function Poller({ onTick }) {
  const onTickRef = useLatest(onTick);

  useEffect(() => {
    const id = setInterval(() => onTickRef.current(), 1000); // always the newest callback
    return () => clearInterval(id);
  }, [onTickRef]); // interval is not restarted when onTick changes
}
```

In React 19.2+, `useEffectEvent` is the official alternative for effect-only usage.

### 13.2 Interval hook (Dan Abramov style)

```jsx
function useInterval(callback, delay) {
  const savedCallback = useRef(callback);

  useEffect(() => {
    savedCallback.current = callback;
  }, [callback]);

  useEffect(() => {
    if (delay === null) return;
    const id = setInterval(() => savedCallback.current(), delay);
    return () => clearInterval(id);
  }, [delay]);
}

// Usage
useInterval(() => setCount((c) => c + 1), isRunning ? 1000 : null);
```

### 13.3 Click outside

```jsx
function useClickOutside(onOutside) {
  const ref = useRef(null);

  useEffect(() => {
    function handle(e) {
      if (ref.current && !ref.current.contains(e.target)) onOutside();
    }
    document.addEventListener("mousedown", handle);
    return () => document.removeEventListener("mousedown", handle);
  }, [onOutside]);

  return ref;
}

function Dropdown() {
  const [open, setOpen] = useState(true);
  const ref = useClickOutside(() => setOpen(false));
  return open ? <div ref={ref}>Menu</div> : null;
}
```

### 13.4 Uncontrolled form inputs

```jsx
function Form() {
  const nameRef = useRef(null);

  function handleSubmit(e) {
    e.preventDefault();
    console.log(nameRef.current.value); // read on demand, no state per keystroke
  }

  return (
    <form onSubmit={handleSubmit}>
      <input ref={nameRef} defaultValue="" />
      <button>Save</button>
    </form>
  );
}
```

Controlled (state) inputs are the default; uncontrolled (ref) inputs are simpler when you only need the value at submit time or the form is huge.

### 13.5 Keeping instances (non-React objects)

```jsx
function Chart({ data }) {
  const canvasRef = useRef(null);
  const chartRef = useRef(null);

  useEffect(() => {
    chartRef.current = new ChartLib(canvasRef.current, { data });
    return () => chartRef.current.destroy();
  }, []);

  useEffect(() => {
    chartRef.current.update(data);
  }, [data]);

  return <canvas ref={canvasRef} />;
}
```

### 13.6 Counting renders (debugging only)

```jsx
function useRenderCount() {
  const count = useRef(0);
  useEffect(() => {
    count.current += 1;
    console.log("committed render #", count.current);
  });
}
```

Write refs in effects, not during render.

---

## 14. Pitfalls and Best Practices

### Common mistakes

| Mistake | Problem | Fix |
|---|---|---|
| Expecting UI to update when `ref.current` changes | No re-render | Use state |
| Reading/writing `ref.current` in render | Impure; unreliable in concurrent mode | Use handlers/effects |
| Accessing DOM ref during first render | It is `null` | Use effect or event handler |
| Forgetting `?.` on a ref that may be null | Crash when element not mounted | `ref.current?.focus()` |
| Attaching `ref` to a custom component in React 18 | Ref is `null` | `forwardRef` (or upgrade to 19 and use `ref` prop) |
| Calling `useRef` in a loop or condition | Breaks the Rules of Hooks | Map of refs / callback refs / child components |
| Mutating DOM React manages | React overwrites or loses nodes | Declarative JSX |
| Forgetting to clear timers stored in refs | Leaks and updates after unmount | Cleanup in effect |
| Using refs to pass data between components | Not reactive | State, context |
| Using `ref.current` in dependency arrays | Mutating it does not trigger the effect | Use state, or a callback ref |

### Dependency array rule

`ref` objects are stable, so you may omit them from dependency arrays. The linter knows about refs created by `useRef` in the same component. If you receive a ref through props, include it in the dependency list (the prop could change).

```jsx
useEffect(() => {
  ref.current.focus();
}, []); // fine for a useRef from the same component
```

### Why `ref.current` in deps is misleading

```jsx
useEffect(() => {
  console.log("never fires when the DOM node changes");
}, [ref.current]); // value is read during render, effect does not re-run on later mutation
```

If you need to react to a node appearing, use a callback ref that stores the node in state:

```jsx
const [node, setNode] = useState(null);
<div ref={setNode} />   // setState as callback ref: re-renders when the node attaches

useEffect(() => {
  if (!node) return;
  const observer = new ResizeObserver(/* ... */);
  observer.observe(node);
  return () => observer.disconnect();
}, [node]);
```

### Cleanup caveat for DOM refs in effects cleanup

```jsx
useEffect(() => {
  const node = ref.current;           // copy to a local variable
  node.addEventListener("scroll", onScroll);
  return () => node.removeEventListener("scroll", onScroll); // ref.current may be null by now
}, []);
```

### `flushSync` with refs

State updates are batched, so reading the DOM right after `setState` shows the old DOM. If you must read the updated DOM immediately (e.g., scroll to a newly added item), use `flushSync`:

```jsx
import { flushSync } from "react-dom";

function handleAdd() {
  flushSync(() => {
    setTodos([...todos, newTodo]);
  });
  listRef.current.lastChild.scrollIntoView(); // DOM already updated
}
```

Use it rarely; it forces synchronous rendering.

### Guidelines

- Prefer state; reach for refs for non-visual data and DOM access.
- Treat refs as an **escape hatch** out of React's data flow.
- Keep ref-based imperative code inside effects/handlers.
- Name refs with a `Ref` suffix (`inputRef`, `timerRef`).
- Combine with `useEffect` cleanup when the ref holds anything that must be torn down.

---

## Quick Cheat Sheet

```text
CREATE
  const ref = useRef(initial)        -> { current: initial }, stable identity

PROPERTIES
  ref.current = x                    no re-render
  read/write in handlers and effects, not during render

DOM
  <input ref={ref} />                ref.current = node after commit, null on unmount
  ref.current?.focus() / scrollIntoView() / getBoundingClientRect()

CUSTOM COMPONENT
  React 19:  function C({ ref }) { return <input ref={ref} /> }
  React 18:  forwardRef((props, ref) => <input ref={ref} />)

CALLBACK REF
  ref={(node) => { ...attach; return () => ...detach (React 19) }}
  use useCallback for stable identity

EXPOSE API
  useImperativeHandle(ref, () => ({ focus, clear }), [deps])

COMMON PATTERNS
  timers / abort controllers / sockets / instances
  previous value:  ref.current = value in an effect; return ref.current
  latest callback: savedCallback.current = callback in an effect

STATE vs REF
  affects UI  -> useState
  hidden bookkeeping / DOM handle -> useRef
```

---

## Practice Questions

**1. What does `useRef(0)` return and what happens when you assign to `.current`?**

<details>
<summary>Answer</summary>

It returns the same object `{ current: 0 }` on every render. Assigning to `.current` mutates it immediately and does not trigger a re-render.

</details>

**2. When should you use a ref instead of state?**

<details>
<summary>Answer</summary>

When the value does not affect what is rendered (timer IDs, previous values, instances, flags) or when you need a handle to a DOM node. If changing the value must update the UI, use state.

</details>

**3. Why is `ref.current` `null` during the first render of a DOM ref, and where can you safely use it?**

<details>
<summary>Answer</summary>

React creates the DOM node after rendering, during commit, and only then assigns it to `ref.current`. Use it in event handlers and effects (and layout effects), not during render.

</details>

**4. Why does this log nothing useful and how would you fix it?**

```jsx
function Bad() {
  const ref = useRef(null);
  console.log(ref.current.value);
  return <input ref={ref} />;
}
```

<details>
<summary>Answer</summary>

During render `ref.current` is `null`, so `.value` throws. Read it in an event handler or effect (`ref.current?.value`), for example inside `onSubmit` or `useEffect`.

</details>

**5. How do you pass a ref to a custom component in React 19 versus React 18?**

<details>
<summary>Answer</summary>

React 19: declare `ref` as a normal prop (`function MyInput({ ref }) { return <input ref={ref} /> }`). React 18: wrap the component with `forwardRef((props, ref) => ...)`. Without one of these, the parent's ref is not delivered to the child in React 18.

</details>

**6. What are callback refs useful for, and what does React 19 add?**

<details>
<summary>Answer</summary>

They run code exactly when a node is attached or detached: conditional nodes, dynamic lists, observers. React 19 lets a ref callback return a cleanup function that runs on detach (instead of being called with `null`). Memoize callbacks with `useCallback` if they have side effects, because inline functions are re-invoked every render.

</details>

**7. What does `useImperativeHandle` do and why is it considered an escape hatch?**

<details>
<summary>Answer</summary>

It customizes the value a parent receives through a ref, exposing a restricted imperative API (like `focus` and `clear`) instead of the raw DOM node. It is an escape hatch because it bypasses declarative props, so prefer props unless the action is inherently imperative.

</details>

**8. Implement `usePrevious` and explain why it returns the old value.**

<details>
<summary>Answer</summary>

```jsx
function usePrevious(value) {
  const ref = useRef(undefined);
  useEffect(() => { ref.current = value; }, [value]);
  return ref.current;
}
```

The function returns `ref.current` during render, before the effect has run for this render. The effect then stores the current value, which becomes "previous" on the next render.

</details>

**9. Why store an interval ID in a ref rather than in a normal variable or in state?**

<details>
<summary>Answer</summary>

A normal variable is recreated every render and loses the ID. State would work but triggers an unnecessary re-render when set, and the ID is never displayed. A ref persists across renders without re-rendering.

</details>

**10. Why is `useEffect(() => {...}, [ref.current])` a bad idea, and what is an alternative?**

<details>
<summary>Answer</summary>

Mutating `ref.current` does not cause a render, so the effect is only re-evaluated when something else re-renders; the dependency is read at render time and can be stale or `null`. Use a callback ref that stores the node in state (`ref={setNode}`) and depend on `node`, or run the logic inside the callback ref itself.

</details>
