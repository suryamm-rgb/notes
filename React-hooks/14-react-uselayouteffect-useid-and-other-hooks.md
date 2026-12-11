# React useLayoutEffect, useId and Other Hooks

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Overview of the Specialized Hooks](#1-overview-of-the-specialized-hooks)
2. [The Render and Commit Timeline](#2-the-render-and-commit-timeline)
3. [useLayoutEffect Basics](#3-uselayouteffect-basics)
4. [useLayoutEffect Use Cases](#4-uselayouteffect-use-cases)
5. [useLayoutEffect Pitfalls and Server Rendering](#5-uselayouteffect-pitfalls-and-server-rendering)
6. [useId Basics](#6-useid-basics)
7. [useId in Practice](#7-useid-in-practice)
8. [useId Rules and Limits](#8-useid-rules-and-limits)
9. [useImperativeHandle Basics](#9-useimperativehandle-basics)
10. [useImperativeHandle Patterns](#10-useimperativehandle-patterns)
11. [useSyncExternalStore Basics](#11-usesyncexternalstore-basics)
12. [useSyncExternalStore Patterns](#12-usesyncexternalstore-patterns)
13. [useDebugValue](#13-usedebugvalue)
14. [useInsertionEffect](#14-useinsertioneffect)
15. [Choosing Between Effect Hooks](#15-choosing-between-effect-hooks)
16. [Common Mistakes](#16-common-mistakes)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. Overview of the Specialized Hooks

Besides the everyday hooks (`useState`, `useEffect`, `useRef`, `useContext`, `useReducer`, `useMemo`, `useCallback`), React provides a handful of specialized hooks. You will not use them daily, but each solves a problem nothing else solves cleanly.

| Hook | One line purpose | Typical user |
| --- | --- | --- |
| `useLayoutEffect` | Run code after DOM updates but **before the browser paints** | App code measuring layout |
| `useId` | Generate a unique, SSR-stable id | App code, accessible forms |
| `useImperativeHandle` | Customize what a `ref` exposes to a parent | Reusable component authors |
| `useSyncExternalStore` | Subscribe to a non-React store safely | Library authors, store integrations |
| `useDebugValue` | Show a label for a custom hook in DevTools | Custom hook authors |
| `useInsertionEffect` | Inject styles before layout effects read the DOM | CSS-in-JS library authors |

Each is covered in its own section below. Sections 2 and 15 explain how the effect hooks differ in timing.

---

## 2. The Render and Commit Timeline

To understand the effect hooks you need the lifecycle of one update.

```text
1. Trigger        setState, props change, context change, initial render
2. Render phase   React calls your components (pure; may be paused or repeated)
3. Commit phase   React applies changes to the DOM (synchronous, atomic)
     a. useInsertionEffect callbacks run  (before DOM mutations are read)
     b. DOM mutations happen
     c. refs are attached/detached
     d. useLayoutEffect callbacks run     (DOM is updated, screen NOT yet painted)
4. Browser paint  Pixels appear on screen
5. useEffect callbacks run (usually after paint, asynchronously)
```

Key consequences:

- `useLayoutEffect` code runs **synchronously** and blocks painting. If it calls `setState`, React re-renders synchronously before the browser paints, so the user never sees the in-between state.
- `useEffect` runs after paint, so the user may see an intermediate frame (a flicker) if the effect adjusts visuals.
- Cleanup functions run before the next effect of the same kind (and on unmount): layout effect cleanups before layout effects, passive effect cleanups before passive effects.

---

## 3. useLayoutEffect Basics

```jsx
import { useLayoutEffect } from "react";

useLayoutEffect(setup, dependencies?);
```

The signature is identical to `useEffect`:

- `setup`: function that runs after the DOM is updated. It may return a cleanup function.
- `dependencies`: optional array of reactive values.

The only difference is **timing**: `useLayoutEffect` fires before the browser repaints.

### The classic flicker demonstration

```jsx
import { useEffect, useLayoutEffect, useRef, useState } from "react";

function TooltipWithEffect() {
  const ref = useRef(null);
  const [top, setTop] = useState(0);

  useEffect(() => {
    const { height } = ref.current.getBoundingClientRect();
    setTop(-height - 8);          // runs AFTER paint
  }, []);
  // The user sees the tooltip at top=0 for one frame, then it jumps: flicker.

  return <div ref={ref} style={{ position: "absolute", top }}>Tooltip</div>;
}

function TooltipWithLayoutEffect() {
  const ref = useRef(null);
  const [top, setTop] = useState(0);

  useLayoutEffect(() => {
    const { height } = ref.current.getBoundingClientRect();
    setTop(-height - 8);          // runs BEFORE paint
  }, []);
  // React re-renders synchronously with the new top; only the final position is painted.

  return <div ref={ref} style={{ position: "absolute", top }}>Tooltip</div>;
}
```

### What happens step by step with `useLayoutEffect`

1. First render outputs the tooltip with `top: 0`. DOM is updated.
2. Layout effect runs: it measures the real DOM height and calls `setTop`.
3. React notices the state update from a layout effect, and re-renders **synchronously** before yielding to the browser.
4. The browser paints once, with the corrected position.

### Cleanup and order

```jsx
useLayoutEffect(() => {
  console.log("layout setup");
  return () => console.log("layout cleanup");
}, [value]);
```

- On each dependency change: cleanup (old values) then setup (new values).
- On unmount: cleanup.
- Order within a single commit: children's layout effects run before parents'; layout effects run before passive effects (`useEffect`).

---

## 4. useLayoutEffect Use Cases

Use it when you must **read layout from the DOM and synchronously adjust** before the user sees anything.

### 1. Measuring an element and positioning another

```jsx
function Popover({ anchorRef, children }) {
  const popRef = useRef(null);
  const [coords, setCoords] = useState({ top: 0, left: 0 });

  useLayoutEffect(() => {
    const anchor = anchorRef.current.getBoundingClientRect();
    const pop = popRef.current.getBoundingClientRect();
    let top = anchor.bottom + 8;
    // Flip above the anchor if there is no room below
    if (top + pop.height > window.innerHeight) top = anchor.top - pop.height - 8;
    setCoords({ top, left: anchor.left });
  }, [anchorRef]);

  return (
    <div
      ref={popRef}
      style={{ position: "fixed", top: coords.top, left: coords.left }}
    >
      {children}
    </div>
  );
}
```

### 2. Restoring or preserving scroll position

```jsx
function ChatLog({ messages }) {
  const listRef = useRef(null);

  useLayoutEffect(() => {
    const el = listRef.current;
    el.scrollTop = el.scrollHeight; // jump to the bottom before paint: no visible scroll jump
  }, [messages]);

  return (
    <ul ref={listRef} style={{ height: 300, overflow: "auto" }}>
      {messages.map((m) => <li key={m.id}>{m.text}</li>)}
    </ul>
  );
}
```

### 3. Synchronizing a DOM-measured value for animations (FLIP)

Measure the "first" position in one render, the "last" in the next, and apply an inverse transform before paint.

```jsx
function useFlip(ref, key) {
  const prev = useRef(null);

  useLayoutEffect(() => {
    const el = ref.current;
    const next = el.getBoundingClientRect();
    if (prev.current) {
      const dx = prev.current.left - next.left;
      const dy = prev.current.top - next.top;
      el.animate(
        [{ transform: `translate(${dx}px, ${dy}px)` }, { transform: "none" }],
        { duration: 250, easing: "ease-out" }
      );
    }
    prev.current = next;
  }, [key, ref]);
}
```

### 4. Auto-resizing a textarea

```jsx
function AutoTextarea({ value, onChange }) {
  const ref = useRef(null);

  useLayoutEffect(() => {
    const el = ref.current;
    el.style.height = "auto";                 // reset so shrinking works
    el.style.height = `${el.scrollHeight}px`; // fit content before paint
  }, [value]);

  return <textarea ref={ref} value={value} onChange={onChange} rows={1} />;
}
```

### 5. Truncation or fitting logic

Measure text width and decide whether to show an ellipsis or a "more" button before the first paint.

### 6. Integrating libraries that measure the DOM immediately

For example, initializing a layout library that reads sizes right after mount, where a one-frame flash of an unstyled layout would be visible.

### When useEffect is the better choice

If the work does not affect what is painted (analytics, subscriptions, network requests, logging, timers), use `useEffect`. It does not block painting and keeps the UI fast.

---

## 5. useLayoutEffect Pitfalls and Server Rendering

### It blocks painting

Anything slow in a layout effect delays the first visible frame. Keep it fast: measurements, a few style writes, a state update. Do not do network requests or heavy calculation.

```jsx
useLayoutEffect(() => {
  heavyWork();            // freezes the UI before paint: avoid
}, []);
```

### Reading layout forces reflow

Calls such as `getBoundingClientRect`, `offsetHeight`, and `scrollHeight` force the browser to compute layout synchronously. Interleaving reads and writes causes **layout thrashing**:

```jsx
// Slow: read, write, read, write ...
items.forEach((el) => {
  const h = el.offsetHeight;       // read (forces layout)
  el.style.height = h + 10 + "px"; // write (invalidates layout)
});

// Better: batch reads, then batch writes
const heights = items.map((el) => el.offsetHeight);
items.forEach((el, i) => { el.style.height = heights[i] + 10 + "px"; });
```

### Server-side rendering warning

Layout effects never run on the server (there is no DOM). In older React versions, using `useLayoutEffect` while rendering on the server logged a warning ("useLayoutEffect does nothing on the server"). Current React versions (19) removed that warning, but the underlying behaviour is the same: the effect only runs in the browser after hydration, so the server HTML does not include its adjustments, and users may see a pre-adjusted frame during hydration.

Common solutions:

1. **Render the measured UI only on the client**, using a mounted flag.

```jsx
function useIsClient() {
  return useSyncExternalStore(
    () => () => {},        // no subscription needed
    () => true,            // client snapshot
    () => false            // server snapshot
  );
}

function Measured() {
  const isClient = useIsClient();
  if (!isClient) return <Skeleton />; // same on server and during hydration
  return <MeasuredContent />;
}
```

2. **An isomorphic layout effect** for shared hook code (silences warnings in older versions and behaves like `useEffect` on the server).

```jsx
import { useEffect, useLayoutEffect } from "react";

const useIsomorphicLayoutEffect =
  typeof window !== "undefined" ? useLayoutEffect : useEffect;
```

3. **Use CSS** when possible (for example CSS `position-anchor`, container queries, `aspect-ratio`, `scroll-snap`). If CSS can do it, no effect is needed.

### Avoid setState chains

Each `setState` inside a layout effect causes a synchronous re-render before paint. A chain of updates multiplies the blocking time. Combine values into one update.

### Strict Mode

In development, Strict Mode runs layout effects twice on mount (setup, cleanup, setup) to check that cleanups are correct. Make sure setup/cleanup are symmetrical.

---

## 6. useId Basics

```jsx
import { useId } from "react";

const id = useId();
```

`useId` returns a **unique string** that is stable across the server and the client for a given position in the component tree. It takes no arguments.

```jsx
function EmailField() {
  const id = useId();            // e.g. ":r1:" (React 18) or "«r1»" / "_r_1_" depending on version
  return (
    <>
      <label htmlFor={id}>Email</label>
      <input id={id} type="email" />
    </>
  );
}
```

The exact format is an implementation detail and has changed between React versions. Never parse it or depend on its shape.

### The problem it solves

Accessible forms require unique `id` values to link `<label htmlFor>`, `aria-describedby`, `aria-labelledby`, `aria-controls`, and similar attributes.

Hardcoded ids break when a component is rendered more than once:

```jsx
function Field() {
  return (
    <>
      <label htmlFor="email">Email</label>   {/* duplicate ids when used twice! */}
      <input id="email" />
    </>
  );
}
<Field /> <Field />  // Two elements with id="email": invalid HTML, the second label targets the first input
```

Common but flawed solutions:

```jsx
// Math.random(): different on server vs client -> hydration mismatch
const id = "field-" + Math.random();

// A global counter: server and client counters can diverge -> mismatch;
// also not safe with concurrent rendering and multiple requests
let counter = 0;
const id2 = "field-" + counter++;
```

`useId` generates ids deterministically based on the component's position in the tree, so server-rendered HTML and client hydration agree.

---

## 7. useId in Practice

### One component, multiple instances

```jsx
function PasswordField() {
  const passwordId = useId();
  const hintId = `${passwordId}-hint`; // derive related ids by suffixing

  return (
    <>
      <label htmlFor={passwordId}>Password</label>
      <input
        id={passwordId}
        type="password"
        aria-describedby={hintId}
      />
      <p id={hintId}>The password must contain at least 18 characters.</p>
    </>
  );
}

export default function Signup() {
  return (
    <>
      <h2>Choose password</h2>
      <PasswordField />
      <h2>Confirm password</h2>
      <PasswordField />   {/* gets its own unique id automatically */}
    </>
  );
}
```

### Reusable form field with labels

```jsx
function TextField({ label, error, ...inputProps }) {
  const id = useId();
  const errorId = `${id}-error`;

  return (
    <div>
      <label htmlFor={id}>{label}</label>
      <input
        id={id}
        aria-invalid={error ? "true" : undefined}
        aria-describedby={error ? errorId : undefined}
        {...inputProps}
      />
      {error && <p id={errorId} role="alert">{error}</p>}
    </div>
  );
}
```

### Radio group and grouped controls

```jsx
function RadioGroup({ legend, options, name }) {
  const groupId = useId(); // one id, many suffixes
  return (
    <fieldset>
      <legend>{legend}</legend>
      {options.map((opt) => {
        const optId = `${groupId}-${opt.value}`;
        return (
          <div key={opt.value}>
            <input id={optId} type="radio" name={name ?? groupId} value={opt.value} />
            <label htmlFor={optId}>{opt.label}</label>
          </div>
        );
      })}
    </fieldset>
  );
}
```

### Tabs, accordions, and ARIA relationships

```jsx
function Accordion({ title, children }) {
  const [open, setOpen] = useState(false);
  const id = useId();
  const buttonId = `${id}-button`;
  const panelId = `${id}-panel`;

  return (
    <section>
      <h3>
        <button
          id={buttonId}
          aria-expanded={open}
          aria-controls={panelId}
          onClick={() => setOpen((o) => !o)}
        >
          {title}
        </button>
      </h3>
      <div id={panelId} role="region" aria-labelledby={buttonId} hidden={!open}>
        {children}
      </div>
    </section>
  );
}
```

### Multiple React roots on one page

If you render several React apps into one page, pass `identifierPrefix` to `createRoot` / `hydrateRoot` so ids from different roots do not collide.

```jsx
import { createRoot } from "react-dom/client";

createRoot(document.getElementById("root1"), { identifierPrefix: "app1-" }).render(<App1 />);
createRoot(document.getElementById("root2"), { identifierPrefix: "app2-" }).render(<App2 />);
```

The prefix must match between the server and client for the same root.

---

## 8. useId Rules and Limits

1. **Not for list keys.** Keys should come from your data, not generated per render. `useId` is called per component instance, not per item.

```jsx
// WRONG
{items.map((item) => <li key={useId()}>{item.text}</li>)} // hook in a loop: violates rules

// RIGHT
{items.map((item) => <li key={item.id}>{item.text}</li>)}
```

2. **Do not use as a database or data id.** It is only guaranteed unique within a React root render; it is not persisted or globally unique, and it changes across tree positions.

3. **Hooks rules apply.** Call `useId` at the top level of a component or custom hook, never in loops or conditions.

4. **CSS selectors.** Generated ids may contain characters such as `:` (React 18) which are special in CSS selectors. Avoid using the raw id in `querySelector("#" + id)`. Use `CSS.escape(id)`, or prefer refs.

```jsx
document.querySelector(`#${CSS.escape(id)}`);
```

5. **Not a sufficient security token or random value.** It is deterministic.

6. **Stable across re-renders.** The same component instance keeps the same id until it unmounts (a remount, such as changing `key`, yields a new one).

7. **One id, many derived ids.** Call `useId` once per component and append suffixes, rather than calling it multiple times.

---

## 9. useImperativeHandle Basics

React is declarative: parents control children through props. Sometimes a parent needs to **imperatively** tell a child to do something: focus an input, scroll to an item, play a video, open a dialog. Refs enable this, but by default a ref to a component would expose the raw DOM node, which leaks implementation details.

`useImperativeHandle` lets a component **choose exactly what its ref exposes**.

```jsx
useImperativeHandle(ref, createHandle, dependencies?);
```

- `ref`: the ref passed to the component (in React 19, just a regular `ref` prop; in React 18 and earlier, the second argument of `forwardRef`).
- `createHandle`: function returning the object to expose.
- `dependencies`: optional array; the handle is recreated when they change.

### React 19: ref as a prop

```jsx
import { useImperativeHandle, useRef } from "react";

function FancyInput({ ref, placeholder }) {
  const inputRef = useRef(null);

  useImperativeHandle(ref, () => ({
    focus() {
      inputRef.current.focus();
    },
    clear() {
      inputRef.current.value = "";
    },
  }), []);

  return <input ref={inputRef} placeholder={placeholder} />;
}

function Form() {
  const fancyRef = useRef(null);

  return (
    <>
      <FancyInput ref={fancyRef} placeholder="Name" />
      <button onClick={() => fancyRef.current.focus()}>Focus</button>
      <button onClick={() => fancyRef.current.clear()}>Clear</button>
      {/* fancyRef.current has ONLY focus() and clear(): no access to the raw <input> */}
    </>
  );
}
```

### React 18 and earlier: forwardRef

```jsx
import { forwardRef, useImperativeHandle, useRef } from "react";

const FancyInput = forwardRef(function FancyInput({ placeholder }, ref) {
  const inputRef = useRef(null);

  useImperativeHandle(ref, () => ({
    focus: () => inputRef.current.focus(),
    clear: () => { inputRef.current.value = ""; },
  }), []);

  return <input ref={inputRef} placeholder={placeholder} />;
});
```

In React 19, `forwardRef` is no longer needed for function components (it still works but is expected to be deprecated in the future).

### Why not just forward the DOM node?

Exposing only a narrow API:

- Protects encapsulation (the parent cannot depend on your internal DOM structure).
- Lets you rename or restructure internals without breaking parents.
- Prevents misuse such as the parent mutating styles or attributes directly.

---

## 10. useImperativeHandle Patterns

### Prefer props and state first

Imperative handles are an **escape hatch**. If something can be done through props or state, do that. Use refs for things that have no declarative equivalent: focus, scroll, text selection, media playback, triggering animations, measuring.

```jsx
// Declarative alternative (preferred when possible)
<Modal isOpen={open} />

// Imperative (necessary for <dialog> methods, etc.)
modalRef.current.showModal();
```

### Exposing multiple operations

```jsx
function VideoPlayer({ ref, src }) {
  const videoRef = useRef(null);

  useImperativeHandle(ref, () => ({
    play: () => videoRef.current.play(),
    pause: () => videoRef.current.pause(),
    seek: (seconds) => { videoRef.current.currentTime = seconds; },
    get currentTime() {
      return videoRef.current.currentTime;
    },
  }), []);

  return <video ref={videoRef} src={src} controls />;
}
```

### Dependencies matter when the handle reads props or state

```jsx
function Counter({ ref, step }) {
  const [count, setCount] = useState(0);

  useImperativeHandle(ref, () => ({
    increment: () => setCount((c) => c + step), // reads `step`
    reset: () => setCount(0),
  }), [step]); // recreate handle when step changes, otherwise it uses a stale step

  return <p>{count}</p>;
}
```

Use functional updates (as above) so you do not also need `count` in the dependencies.

### Scrolling to items in a list

```jsx
function MessageList({ ref, messages }) {
  const containerRef = useRef(null);
  const itemRefs = useRef(new Map());

  useImperativeHandle(ref, () => ({
    scrollToMessage(id) {
      itemRefs.current.get(id)?.scrollIntoView({ behavior: "smooth", block: "center" });
    },
    scrollToBottom() {
      const el = containerRef.current;
      el.scrollTo({ top: el.scrollHeight });
    },
  }), []);

  return (
    <div ref={containerRef} style={{ height: 300, overflow: "auto" }}>
      {messages.map((m) => (
        <div
          key={m.id}
          ref={(node) => {
            if (node) itemRefs.current.set(m.id, node);
            else itemRefs.current.delete(m.id);
          }}
        >
          {m.text}
        </div>
      ))}
    </div>
  );
}
```

### Do not mirror state through a handle

```jsx
// Anti-pattern: parent calls ref.current.setValue("x") to control the input.
// Make it a controlled component with value/onChange props instead.
```

### Handle can be null

`ref.current` is `null` before mount and after unmount. Guard with optional chaining in parents when the call timing is uncertain (`fancyRef.current?.focus()`).

### Do not call during render

Read or call imperative handles in event handlers or effects, never during render.

### TypeScript

```tsx
import { useImperativeHandle, useRef, type Ref } from "react";

interface FancyInputHandle {
  focus: () => void;
  clear: () => void;
}

function FancyInput({ ref }: { ref?: Ref<FancyInputHandle> }) {
  const inputRef = useRef<HTMLInputElement>(null);
  useImperativeHandle(ref, () => ({
    focus: () => inputRef.current?.focus(),
    clear: () => { if (inputRef.current) inputRef.current.value = ""; },
  }), []);
  return <input ref={inputRef} />;
}

function Parent() {
  const ref = useRef<FancyInputHandle>(null);
  return <FancyInput ref={ref} />;
}
```

---

## 11. useSyncExternalStore Basics

Not all state lives in React. Browser APIs (`navigator.onLine`, `window.matchMedia`, `localStorage`, `window.innerWidth`) and third-party stores (Redux, Zustand, custom event emitters) hold state **outside** React. Reading them naively during render can cause **tearing**: in concurrent rendering, different parts of the UI may read different versions of the store during one render, yielding an inconsistent screen.

`useSyncExternalStore` subscribes a component to an external store in a way that is safe with concurrent rendering.

```jsx
import { useSyncExternalStore } from "react";

const snapshot = useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot?);
```

- `subscribe(callback)`: registers `callback` to be invoked when the store changes; returns an **unsubscribe** function.
- `getSnapshot()`: returns the current value of the store. It must return the **same value** (by `Object.is`) if the store has not changed. React calls it during render and after each notification.
- `getServerSnapshot()` (optional): returns the initial value during server rendering and hydration. Required if the component renders on the server.

### Minimal example: online status

```jsx
function subscribe(callback) {
  window.addEventListener("online", callback);
  window.addEventListener("offline", callback);
  return () => {
    window.removeEventListener("online", callback);
    window.removeEventListener("offline", callback);
  };
}

function getSnapshot() {
  return navigator.onLine;       // primitive: stable by value
}

function getServerSnapshot() {
  return true;                   // assume online during SSR
}

function useOnlineStatus() {
  return useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot);
}

function StatusBar() {
  const isOnline = useOnlineStatus();
  return <p>{isOnline ? "Online" : "Offline (changes will be saved later)"}</p>;
}
```

### Why not `useState` + `useEffect`?

```jsx
// Works in simple cases, but:
function useOnlineStatusNaive() {
  const [online, setOnline] = useState(true); // wrong initial value on client
  useEffect(() => {
    setOnline(navigator.onLine);               // extra render after mount
    const on = () => setOnline(true);
    const off = () => setOnline(false);
    window.addEventListener("online", on);
    window.addEventListener("offline", off);
    return () => {
      window.removeEventListener("online", on);
      window.removeEventListener("offline", off);
    };
  }, []);
  return online;
}
```

Problems: an initial render with a wrong value, an extra re-render, a window of time between render and subscription during which updates could be missed, and possible tearing under concurrent rendering. `useSyncExternalStore` handles these correctly: the snapshot is read synchronously, and it re-checks it after subscribing.

---

## 12. useSyncExternalStore Patterns

### Snapshot must be cached

React compares snapshots with `Object.is`. If `getSnapshot` returns a **new object each call**, React sees a change on every check and loops infinitely.

```jsx
// WRONG: new object every time -> infinite re-renders
function getSnapshot() {
  return { width: window.innerWidth, height: window.innerHeight };
}

// RIGHT: cache and only create a new object when the data changes
let cached = { width: window.innerWidth, height: window.innerHeight };
function getSnapshot2() {
  const { innerWidth: w, innerHeight: h } = window;
  if (cached.width !== w || cached.height !== h) {
    cached = { width: w, height: h };
  }
  return cached;
}
// Or: return primitives from separate hooks (`useWindowWidth`, `useWindowHeight`).
```

### Subscribe function must be stable

If `subscribe` is a new function every render, React resubscribes every render. Define it at module level or wrap in `useCallback`.

```jsx
// Defined inside the component: wrap with useCallback when it depends on props
function useStorageValue(key) {
  const subscribe = useCallback(
    (cb) => {
      const handler = (e) => { if (e.key === key || e.key === null) cb(); };
      window.addEventListener("storage", handler);
      return () => window.removeEventListener("storage", handler);
    },
    [key]
  );
  const getSnapshot = () => localStorage.getItem(key);
  return useSyncExternalStore(subscribe, getSnapshot, () => null);
}
```

Note: the `storage` event fires only in **other** tabs. For same-tab updates, dispatch a custom event or use your own emitter.

### A tiny custom store

```jsx
function createStore(initialState) {
  let state = initialState;
  const listeners = new Set();

  return {
    getState: () => state,
    setState(update) {
      const next = typeof update === "function" ? update(state) : update;
      if (Object.is(next, state)) return;
      state = next;                    // immutable replacement
      listeners.forEach((l) => l());
    },
    subscribe(listener) {
      listeners.add(listener);
      return () => listeners.delete(listener);
    },
  };
}

const counterStore = createStore({ count: 0 });

function useStore(store, selector = (s) => s) {
  return useSyncExternalStore(
    store.subscribe,
    () => selector(store.getState()),         // selector result must be stable
    () => selector(store.getState())
  );
}

function Counter() {
  const count = useStore(counterStore, (s) => s.count); // primitive: safe
  return (
    <button onClick={() => counterStore.setState((s) => ({ count: s.count + 1 }))}>
      {count}
    </button>
  );
}
```

Because the selector returns a primitive, re-renders happen only when `count` itself changes.

### Media queries

```jsx
function useMediaQuery(query) {
  const subscribe = useCallback(
    (cb) => {
      const mql = window.matchMedia(query);
      mql.addEventListener("change", cb);
      return () => mql.removeEventListener("change", cb);
    },
    [query]
  );
  return useSyncExternalStore(
    subscribe,
    () => window.matchMedia(query).matches,
    () => false // server: assume no match
  );
}
```

### Hydration

During hydration, React uses `getServerSnapshot` first to match server HTML, then, if the client snapshot differs, re-renders with it. It must return the same value on server and during hydration or you get a mismatch error. Do not read browser-only APIs inside it.

### Notes and limits

- Updates triggered by `useSyncExternalStore` are **synchronous** and cannot be marked as transitions. If the store changes drive a very heavy render, consider `useDeferredValue` on the value you read.
- Use it for subscriptions to **mutable external sources**. For data that React owns, prefer state and context.
- Libraries (Redux `useSelector`, Zustand, Jotai, Valtio) use it internally. Application code rarely needs it directly, but it is the right tool for browser API subscriptions you do not want an effect-based hook for.
- If the thing you want is not subscribable, you cannot use it; polling in an effect is an alternative.

---

## 13. useDebugValue

```jsx
import { useDebugValue } from "react";

useDebugValue(value, format?);
```

`useDebugValue` adds a label next to a **custom hook** in React DevTools. It has no effect on app behaviour and renders nothing.

```jsx
function useOnlineStatus() {
  const isOnline = useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot);
  useDebugValue(isOnline ? "Online" : "Offline"); // DevTools: OnlineStatus: "Online"
  return isOnline;
}
```

In DevTools, selecting a component that uses `useOnlineStatus` shows the hook with the value `"Online"` next to it, instead of an opaque list of internal states.

### Deferring expensive formatting

The optional second argument is a formatter, called **only when DevTools inspects the hook**. Use it when computing the display value is expensive.

```jsx
function useDate(timestamp) {
  const date = new Date(timestamp);
  useDebugValue(date, (d) => d.toISOString()); // formatting happens only in DevTools
  return date;
}
```

Without the formatter, `useDebugValue(expensive())` evaluates `expensive()` on every render.

### Guidelines

- Add it to **shared custom hooks** (libraries, widely used internal hooks) where the internal state is hard to read in DevTools.
- Do not add it to every custom hook; it is noise in application code.
- It only works inside custom hooks; calling it directly in a component has no useful effect.
- It must follow the Rules of Hooks (top level, unconditional).

```jsx
function useFormField(name) {
  const [value, setValue] = useState("");
  const [touched, setTouched] = useState(false);
  useDebugValue({ name, value, touched }); // DevTools can show objects too
  return { value, setValue, touched, setTouched };
}
```

---

## 14. useInsertionEffect

```jsx
import { useInsertionEffect } from "react";

useInsertionEffect(setup, dependencies?);
```

`useInsertionEffect` fires **before any DOM mutations** and **before layout effects**, so it is the right place to inject `<style>` tags or modify the stylesheet so that layout effects (and the browser's first layout) read correct styles.

### Purpose

It exists for **CSS-in-JS library authors**. Libraries that generate class names and rules at render time need to insert the CSS before React reads layout in `useLayoutEffect`. Inserting styles in `useLayoutEffect` would force an extra, expensive style recalculation, and inserting in `useEffect` would produce a flash of unstyled content.

```jsx
let isInserted = new Set();

function useCSS(rule) {
  useInsertionEffect(() => {
    // Inject the rule once, before any layout effects read computed styles
    if (!isInserted.has(rule)) {
      isInserted.add(rule);
      document.head.appendChild(getStyleForRule(rule));
    }
  });
  return rule;
}

function Button() {
  const className = useCSS("button { color: hotpink; }");
  return <button className={className}>Click</button>;
}
```

### Restrictions

1. **Cannot update state** inside it. It runs while React is committing; scheduling renders from it is not allowed.
2. **Refs are not attached yet.** `ref.current` is not populated when it runs.
3. **Does not run on the server**, so the server must collect and inline styles separately (the library's SSR integration handles this).
4. It runs after the render phase, so it can read the latest props and state of the committed render.
5. Order within a commit: `useInsertionEffect` then (DOM updated) `useLayoutEffect` then (paint) `useEffect`.

### Should you use it?

Almost certainly not directly. If you are building an application:

- Prefer CSS Modules, plain CSS, utility CSS, or a zero-runtime solution.
- If you use a runtime CSS-in-JS library (Emotion, styled-components, and so on), the library calls this hook for you; many have updated to use it to cooperate with concurrent rendering.
- If you are writing your own style injection, you probably want `useInsertionEffect`; for anything else, you want `useEffect` or `useLayoutEffect`.

---

## 15. Choosing Between Effect Hooks

| Hook | When it runs | Blocks paint? | Runs on server? | Use for |
| --- | --- | --- | --- | --- |
| `useInsertionEffect` | Before DOM mutations in commit | Yes | No | Injecting CSS rules (library authors) |
| `useLayoutEffect` | After DOM mutations, before paint | Yes | No | Measuring and adjusting layout |
| `useEffect` | After paint (usually) | No | No | Subscriptions, fetch, analytics, timers |

Decision guide:

```text
Does the code need to affect what the first painted frame looks like?
  |-- No  -> useEffect
  |-- Yes -> Is it injecting styles/CSS rules?
        |-- Yes -> useInsertionEffect (library code)
        |-- No  -> Does it read layout (size/position/scroll)?
              |-- Yes -> useLayoutEffect
              |-- No  -> Can it be derived during render or done in CSS? Prefer that.
```

Related reminders:

- Prefer **derived values during render** to effects that sync state (see "You Might Not Need an Effect" in the React docs).
- For event-triggered behaviour, use **event handlers**, not effects.
- For external subscriptions, prefer **`useSyncExternalStore`** over `useState` + `useEffect`.

---

## 16. Common Mistakes

### useLayoutEffect

```jsx
// Mistake: using it by default "to be safe"
useLayoutEffect(() => { trackPageView(); }, []);
// It blocks paint for no benefit. Use useEffect.

// Mistake: network calls or heavy loops
useLayoutEffect(() => { fetch("/api"); }, []);
```

### useId

```jsx
// Mistake: using it as a key or data id
<li key={useId()}> ...            // violates Rules of Hooks and generates unstable keys

// Mistake: calling several times where one suffices
const a = useId(); const b = useId(); // fine, but prefer `${id}-a`, `${id}-b`
```

### useImperativeHandle

```jsx
// Mistake: exposing the whole DOM node anyway
useImperativeHandle(ref, () => inputRef.current); // defeats the purpose

// Mistake: forgetting dependencies when the handle reads props/state
useImperativeHandle(ref, () => ({ log: () => console.log(value) }), []); // stale `value`

// Mistake: using it instead of props for things that are really state
```

### useSyncExternalStore

```jsx
// Mistake: getSnapshot returns a new object each call -> infinite loop
useSyncExternalStore(subscribe, () => ({ ...store.state }));

// Mistake: subscribe created inline without useCallback -> resubscribes every render
useSyncExternalStore((cb) => store.subscribe(cb), store.get);

// Mistake: omitting getServerSnapshot in an SSR app -> error during server rendering
```

### useDebugValue

```jsx
// Mistake: expensive computation without formatter
useDebugValue(JSON.stringify(hugeObject));            // runs every render
useDebugValue(hugeObject, (o) => JSON.stringify(o));  // only when inspected
```

### useInsertionEffect

```jsx
// Mistake: setting state inside it
useInsertionEffect(() => { setReady(true); }, []);   // not allowed

// Mistake: reading refs or measuring layout (DOM not updated yet)
useInsertionEffect(() => { ref.current.getBoundingClientRect(); }, []);
```

### General

- Reaching for a specialized hook when `useEffect` or plain props would do.
- Forgetting that all of them follow the Rules of Hooks (top level, only in components and custom hooks).
- Forgetting Strict Mode double invocation (setup, cleanup, setup) when writing subscriptions and insertion code.

---

## Quick Cheat Sheet

```jsx
useLayoutEffect(() => { /* measure + adjust DOM before paint */ return cleanup; }, [deps]);

const id = useId();                 // unique SSR-safe id; derive with `${id}-suffix`

useImperativeHandle(ref, () => ({ focus() {} }), [deps]); // limit what ref exposes

const value = useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot);

useDebugValue(value, (v) => format(v));   // DevTools label for custom hooks

useInsertionEffect(() => { /* inject CSS */ }, [deps]);   // library authors
```

| Hook | Remember |
| --- | --- |
| `useLayoutEffect` | Same API as `useEffect`; runs before paint; blocks painting; no effect on server |
| Flicker fix | Measure and `setState` in `useLayoutEffect` so users see only the final frame |
| `useId` | No args; returns a string; call once and suffix; not for keys or data ids |
| `useId` in SSR | Matches server and client; use `identifierPrefix` for multiple roots |
| `useImperativeHandle` | Expose a narrow API; React 19 accepts `ref` as a prop; list dependencies |
| Imperative handles | Escape hatch for focus, scroll, media, not for state |
| `useSyncExternalStore` | `subscribe` returns unsubscribe; `getSnapshot` must be cached/stable |
| Snapshot rule | Same store state yields the same (`Object.is`) value |
| `getServerSnapshot` | Needed for SSR and hydration; must match server HTML |
| Store updates | Always synchronous; cannot be transitions |
| `useDebugValue` | Custom hooks only; formatter runs only when inspected |
| `useInsertionEffect` | Before DOM mutation; no state updates; no refs; for CSS-in-JS libs |
| Order in commit | insertion effect, DOM mutations, layout effect, paint, passive effect |
| Default choice | `useEffect` unless you can prove you need one of the others |

---

## Practice Questions

**1. What is the difference in timing between `useEffect` and `useLayoutEffect`?**

<details>
<summary>Answer</summary>

`useLayoutEffect` runs synchronously after React updates the DOM but before the browser paints, so it blocks painting. `useEffect` runs after the browser has painted (generally asynchronously), so it does not block visuals. Use layout effects only when you must read layout and adjust before the user sees the frame.

</details>

**2. A tooltip jumps from the wrong position to the right one for a single frame. What hook change likely fixes it and why?**

<details>
<summary>Answer</summary>

Move the measurement and `setState` from `useEffect` into `useLayoutEffect`. The layout effect runs before paint, and the state update it triggers re-renders synchronously before the browser draws, so only the final position is ever painted.

</details>

**3. Why is `Math.random()` or a global counter a bad way to generate ids for form labels in a server-rendered app?**

<details>
<summary>Answer</summary>

The server and the client will generate different values, causing hydration mismatches. A global counter can also diverge between server requests and client renders and is unsafe under concurrent rendering. `useId` produces ids derived from the component's tree position, which are identical on both sides.

</details>

**4. Can you use `useId` to generate keys for list items?**

<details>
<summary>Answer</summary>

No. Keys should come from the data (a stable item id). `useId` is per component instance, would be called in a loop (violating the Rules of Hooks), and is not meant for identifying data. It is meant for linking DOM attributes like `htmlFor` and `aria-describedby`.

</details>

**5. What does `useImperativeHandle` do, and why is it preferred over forwarding a raw DOM ref?**

<details>
<summary>Answer</summary>

It customizes the value a parent receives through a `ref`, letting a component expose a small API (for example `focus` and `clear`) instead of the entire DOM node. This preserves encapsulation and lets the component change internals without breaking parents. In React 19 the `ref` arrives as a regular prop; before that, `forwardRef` was needed.

</details>

**6. Why do you need a dependency array on `useImperativeHandle` when the handle reads props?**

<details>
<summary>Answer</summary>

The handle object is only recreated when dependencies change. If a method reads a prop or state value that is not listed, the parent keeps calling an old method closed over stale values. List what the methods read, or use functional updates and refs to avoid the dependency.

</details>

**7. What problem does `useSyncExternalStore` solve that `useState` plus `useEffect` does not?**

<details>
<summary>Answer</summary>

It reads and subscribes to external mutable stores safely with concurrent rendering, avoiding tearing (different components seeing different store versions in one render), wrong initial values, a gap between render and subscription, and extra renders after mount. It also supports server snapshots for hydration consistency.

</details>

**8. Your `getSnapshot` returns `{ ...store.state }` and the component loops forever. Why?**

<details>
<summary>Answer</summary>

`getSnapshot` must return the same value (by `Object.is`) when the store has not changed. A new object per call looks like a change each time, so React keeps re-rendering. Return the cached state object itself or a primitive, and only create a new object when the data actually changes.

</details>

**9. What is the second argument of `useDebugValue` for?**

<details>
<summary>Answer</summary>

It is an optional formatting function that React calls only when DevTools displays the hook's value. Use it to avoid computing an expensive display string on every render, since `useDebugValue(expensive())` would evaluate `expensive()` each time.

</details>

**10. Who should use `useInsertionEffect`, and what can it not do?**

<details>
<summary>Answer</summary>

CSS-in-JS library authors who inject style rules at render time, so the styles exist before layout effects read the DOM. It cannot update state, refs are not yet attached, and it does not run on the server. Application developers should normally use `useEffect` or `useLayoutEffect` instead.

</details>
