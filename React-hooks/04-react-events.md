# React Events

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Are Events in React](#1-what-are-events-in-react)
2. [Adding Event Handlers](#2-adding-event-handlers)
3. [Handler Naming Conventions](#3-handler-naming-conventions)
4. [The Event Object and Synthetic Events](#4-the-event-object-and-synthetic-events)
5. [Passing Arguments to Handlers](#5-passing-arguments-to-handlers)
6. [Props as Event Handlers](#6-props-as-event-handlers)
7. [Event Propagation: Bubbling and Capturing](#7-event-propagation-bubbling-and-capturing)
8. [stopPropagation and preventDefault](#8-stoppropagation-and-preventdefault)
9. [Event Delegation in React](#9-event-delegation-in-react)
10. [Common Events: Mouse and Pointer](#10-common-events-mouse-and-pointer)
11. [Common Events: Keyboard](#11-common-events-keyboard)
12. [Common Events: Form and Input](#12-common-events-form-and-input)
13. [Common Events: Focus, Clipboard, Drag, Scroll and Others](#13-common-events-focus-clipboard-drag-scroll-and-others)
14. [Handlers That Update State](#14-handlers-that-update-state)
15. [Async Handlers and Errors](#15-async-handlers-and-errors)
16. [Native Listeners with useEffect](#16-native-listeners-with-useeffect)
17. [Debouncing, Throttling and Performance](#17-debouncing-throttling-and-performance)
18. [Accessibility and Events](#18-accessibility-and-events)
19. [Events with TypeScript](#19-events-with-typescript)
20. [Common Mistakes](#20-common-mistakes)
21. [Quick Cheat Sheet](#quick-cheat-sheet)
22. [Practice Questions](#practice-questions)

---

## 1. What Are Events in React

Events are things that happen in the UI: a click, a key press, typing in an input, submitting a form. In React you respond to them by passing a **handler function** to a JSX attribute.

```jsx
function Button() {
  function handleClick() {
    alert("You clicked me!");
  }

  return <button onClick={handleClick}>Click me</button>;
}
```

Differences from plain HTML:

| HTML | React JSX |
| --- | --- |
| `onclick="doIt()"` (lowercase, string) | `onClick={doIt}` (camelCase, function) |
| `return false` to prevent default | call `e.preventDefault()` |
| attribute value is code in a string | attribute value is a function reference |

Handlers run **only in response to user actions** (or other events), never during rendering.

---

## 2. Adding Event Handlers

### Step 1: define a function

```jsx
function handleClick() {
  console.log("clicked");
}
```

### Step 2: pass it, do not call it

```jsx
// RIGHT: pass the function itself
<button onClick={handleClick}>Click</button>

// WRONG: calls handleClick during render and passes its return value (undefined)
<button onClick={handleClick()}>Click</button>
```

### Inline arrow functions

Fine for short logic, and necessary when you want to pass arguments.

```jsx
<button onClick={() => alert("Hello")}>Say hello</button>

// WRONG: this is again a call, executed at render time
<button onClick={alert("Hello")}>Say hello</button>
```

### Where to define handlers

Inside the component, so they can read props and state through closure:

```jsx
function Counter({ step }) {
  const [count, setCount] = useState(0);

  function handleIncrement() {
    setCount(count + step); // reads this render's count and step
  }

  return <button onClick={handleIncrement}>Count: {count}</button>;
}
```

### Handlers are plain functions: they can have side effects

Unlike render code, which must be pure, event handlers may change state, call APIs, navigate, mutate the DOM, and so on.

---

## 3. Handler Naming Conventions

| Role | Convention | Example |
| --- | --- | --- |
| Function defined in a component | `handle` + event | `handleClick`, `handleSubmit`, `handleNameChange` |
| Prop that receives a handler | `on` + event | `onClick`, `onSelect`, `onDelete` |
| Custom event props | `on` + domain word | `onPlay`, `onUserAdded` |

```jsx
function Player({ onPlay }) {
  function handleClick() {
    // internal logic, then notify the parent
    onPlay();
  }
  return <button onClick={handleClick}>Play</button>;
}

function App() {
  function handlePlay() {
    console.log("playing");
  }
  return <Player onPlay={handlePlay} />;
}
```

Built-in DOM components (`<button>`, `<input>`, ...) only accept the standard event prop names. Your own components may name event props anything, but `onSomething` is the convention.

---

## 4. The Event Object and Synthetic Events

Every handler receives an **event object** as its first argument.

```jsx
function Demo() {
  function handleClick(event) {
    console.log(event.type);          // "click"
    console.log(event.target);        // the element that was actually clicked
    console.log(event.currentTarget); // the element the handler is attached to
  }
  return <button onClick={handleClick}>Click</button>;
}
```

### SyntheticEvent

React wraps the browser's native event in a `SyntheticEvent`, a cross-browser wrapper with the same interface as the native event:

- Same properties: `type`, `target`, `currentTarget`, `clientX`, `key`, `preventDefault()`, `stopPropagation()`, and more.
- Behaves identically across browsers.
- Access the raw native event through `event.nativeEvent` if needed.

```jsx
function handleClick(e) {
  console.log(e.nativeEvent instanceof MouseEvent); // true
}
```

### Event pooling is gone

In React 16 and earlier, synthetic events were pooled and their properties were nullified after the handler. Since React 17 there is no pooling, so you can read `e.target` inside an async callback without `e.persist()`.

```jsx
function handleChange(e) {
  setTimeout(() => {
    console.log(e.target.value); // works in React 17+, no e.persist() needed
  }, 100);
}
```

### target vs currentTarget

| Property | Meaning |
| --- | --- |
| `e.target` | The deepest element where the event originated (could be a child). |
| `e.currentTarget` | The element on which this handler was attached (always the same). |

```jsx
<div onClick={(e) => {
  console.log(e.target.tagName);        // "SPAN" if you clicked the span
  console.log(e.currentTarget.tagName); // always "DIV"
}}>
  <span>Click me</span>
</div>
```

Prefer `currentTarget` when you need the element your handler belongs to.

### Useful event properties

```jsx
function handleMouse(e) {
  e.clientX; e.clientY;       // viewport coordinates
  e.pageX; e.pageY;           // document coordinates
  e.shiftKey; e.ctrlKey; e.altKey; e.metaKey; // modifiers
  e.button;                   // 0 left, 1 middle, 2 right
}

function handleKey(e) {
  e.key;     // "Enter", "a", "ArrowDown"
  e.code;    // physical key: "KeyA"
  e.repeat;  // true while held
}
```

### Reading values from the event

```jsx
<input onChange={(e) => setText(e.target.value)} />
<input type="checkbox" onChange={(e) => setChecked(e.target.checked)} />
<input type="file" onChange={(e) => setFile(e.target.files[0])} />
```

---

## 5. Passing Arguments to Handlers

You often need to tell the handler *which* item triggered it.

### Wrap with an arrow function

```jsx
function List({ items, onDelete }) {
  return (
    <ul>
      {items.map((item) => (
        <li key={item.id}>
          {item.name}
          <button onClick={() => onDelete(item.id)}>Delete</button>
        </li>
      ))}
    </ul>
  );
}
```

The arrow function is called on click, and it calls `onDelete(item.id)`.

### Arguments plus the event

The arrow function receives the event; forward it if you need it.

```jsx
<button onClick={(e) => handleDelete(item.id, e)}>Delete</button>

function handleDelete(id, e) {
  e.stopPropagation();
  // ...
}
```

### A function that returns a handler (currying)

```jsx
function makeHandler(id) {
  return function (e) {
    console.log("clicked", id, e.type);
  };
}

<button onClick={makeHandler(item.id)}>Go</button>
// makeHandler runs at render and returns the actual handler
```

This works but allocates a closure per render, the same as an inline arrow.

### bind

```jsx
<button onClick={handleDelete.bind(null, item.id)}>Delete</button>
// handleDelete receives (id, event)
```

Rare in modern React.

### Data attributes

Handy when one handler serves many elements.

```jsx
function Tabs() {
  function handleClick(e) {
    const tab = e.currentTarget.dataset.tab; // "home" | "about"
    console.log(tab);
  }

  return (
    <>
      <button data-tab="home" onClick={handleClick}>Home</button>
      <button data-tab="about" onClick={handleClick}>About</button>
    </>
  );
}
```

### Do not call the handler in JSX with arguments directly

```jsx
// WRONG: invoked during render, returns undefined
<button onClick={handleDelete(item.id)}>Delete</button>

// RIGHT
<button onClick={() => handleDelete(item.id)}>Delete</button>
```

### Are inline arrows a performance problem?

Rarely. Creating a function is cheap. It matters only when the handler is passed to a memoised child (`React.memo`) that would otherwise skip re-rendering. Do not optimise prematurely.

---

## 6. Props as Event Handlers

Child components do not know what should happen on a click. The parent passes the behaviour as a prop.

```jsx
function Button({ onClick, children }) {
  return <button onClick={onClick}>{children}</button>;
}

function Toolbar() {
  return (
    <>
      <Button onClick={() => alert("Playing")}>Play</Button>
      <Button onClick={() => alert("Uploading")}>Upload</Button>
    </>
  );
}
```

### Forwarding all handler props

```jsx
function FancyButton({ children, ...rest }) {
  // rest contains onClick, onMouseEnter, disabled, type, aria-*, etc.
  return <button className="fancy" {...rest}>{children}</button>;
}
```

### Children notifying parents with data

```jsx
function SearchBox({ onSearch }) {
  const [text, setText] = useState("");

  function handleSubmit(e) {
    e.preventDefault();
    onSearch(text); // child sends data up
  }

  return (
    <form onSubmit={handleSubmit}>
      <input value={text} onChange={(e) => setText(e.target.value)} />
      <button>Search</button>
    </form>
  );
}

function Page() {
  const [results, setResults] = useState([]);
  async function handleSearch(query) {
    const res = await fetch(`/api/search?q=${encodeURIComponent(query)}`);
    setResults(await res.json());
  }
  return <SearchBox onSearch={handleSearch} />;
}
```

### Do not confuse a component's `onClick` with a DOM listener

On a custom component `<Card onClick={...} />`, nothing happens unless `Card` wires `props.onClick` to a DOM element. The prop is just a prop.

---

## 7. Event Propagation: Bubbling and Capturing

When an event happens on an element, it goes through three phases:

1. **Capture phase**: from the root down to the target.
2. **Target phase**: at the element itself.
3. **Bubble phase**: from the target back up to the root.

React handlers such as `onClick` run in the **bubble** phase. Add `Capture` to the name (`onClickCapture`) to run during the capture phase.

```jsx
function Demo() {
  return (
    <div onClickCapture={() => console.log("1 div capture")}
         onClick={() => console.log("4 div bubble")}>
      <button onClickCapture={() => console.log("2 button capture")}
              onClick={() => console.log("3 button bubble")}>
        Click
      </button>
    </div>
  );
}
// Clicking the button logs: 1, 2, 3, 4
```

### Bubbling example

```jsx
function Toolbar() {
  return (
    <div onClick={() => alert("Toolbar clicked")}>
      <button onClick={() => alert("Play")}>Play</button>
      <button onClick={() => alert("Upload")}>Upload</button>
    </div>
  );
}
// Clicking Play alerts "Play" first, then "Toolbar clicked"
```

### Which events bubble?

Most do (`click`, `keydown`, `input`, `submit`). Historically `focus` and `blur` did not bubble in the DOM, but React's `onFocus` and `onBlur` DO bubble (they use `focusin`/`focusout` internally). `mouseenter`/`mouseleave` do not bubble in React either (`onMouseEnter` fires only for the element itself).

### How React attaches listeners

React does not attach a listener to each element. Since React 17 it attaches one listener per event type to the **root container** (the element passed to `createRoot`) and dispatches to your handlers by simulating the capture and bubble phases. That is **event delegation** done by React (see section 9).

Consequences:

- Native listeners on `document` or `body` run after React handlers for bubbling events. Native listeners on elements inside the root run before React handlers.
- `e.stopPropagation()` in a React handler stops React propagation, and also calls the native stopPropagation (which stops the event from reaching ancestors above the root container).

---

## 8. stopPropagation and preventDefault

These two are often confused.

| Method | Stops what |
| --- | --- |
| `e.stopPropagation()` | the event from continuing up (or down) the tree to other handlers |
| `e.preventDefault()` | the browser's default action (form submit navigation, link following, checkbox toggle, context menu) |

They are independent: you can call either, both, or neither.

### stopPropagation

```jsx
function Toolbar() {
  return (
    <div onClick={() => alert("Toolbar")}>
      <button
        onClick={(e) => {
          e.stopPropagation(); // the div's onClick will NOT run
          alert("Play");
        }}
      >
        Play
      </button>
    </div>
  );
}
```

Use it sparingly. It makes behaviour harder to reason about, and breaks analytics or "click outside" detection that relies on events reaching the top. Often better: check `e.target` in the parent or restructure.

### preventDefault

```jsx
function SignupForm() {
  function handleSubmit(e) {
    e.preventDefault(); // stops the page reload
    console.log("submitting via JS");
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="email" />
      <button type="submit">Sign up</button>
    </form>
  );
}
```

```jsx
<a href="https://example.com" onClick={(e) => { e.preventDefault(); navigate("/home"); }}>
  Home
</a>
```

### return false does nothing

In React returning `false` from a handler does not prevent defaults. Call `preventDefault()` explicitly.

### Order of operations

```jsx
function handleClick(e) {
  e.preventDefault();   // still lets the event bubble
  e.stopPropagation();  // still lets the default action happen unless prevented
}
```

### Checking if default was prevented

```jsx
if (e.defaultPrevented) return;
```

Useful in a parent handler to respect a child's decision.

### Passive listeners caveat

`onWheel`, `onTouchStart`, `onTouchMove` are registered as passive in React (since 17). You cannot call `preventDefault()` on them to stop scrolling. For that, attach a native non-passive listener in an effect:

```jsx
useEffect(() => {
  const el = ref.current;
  const handler = (e) => e.preventDefault();
  el.addEventListener("wheel", handler, { passive: false });
  return () => el.removeEventListener("wheel", handler);
}, []);
```

---

## 9. Event Delegation in React

Event delegation: instead of attaching a handler to each child, attach one to a parent and figure out which child triggered it from `e.target`.

React already does this internally at the root. You can also use it in your own markup for big lists.

```jsx
function ColorPicker({ colors, onPick }) {
  function handleClick(e) {
    // closest handles clicks on inner elements (icon, span) too
    const button = e.target.closest("button[data-color]");
    if (!button || !e.currentTarget.contains(button)) return;
    onPick(button.dataset.color);
  }

  return (
    <div onClick={handleClick}>
      {colors.map((c) => (
        <button key={c} data-color={c} style={{ background: c }}>
          <span className="sr-only">{c}</span>
        </button>
      ))}
    </div>
  );
}
```

### Why bother in React?

- One handler function rather than N closures: slightly less memory for thousands of items.
- Works for items added dynamically without re-binding.

### When not to

For most lists, per-item `onClick={() => onSelect(id)}` is simpler, typed, and clear. Delegation shines in very large lists or when mixing in third-party DOM.

### A lesson about the root container

All React events flow through the root container. If you render multiple React roots on a page, each handles events in its own subtree. Portals are a special case: events from a portal bubble through the **React tree**, not the DOM tree.

```jsx
import { createPortal } from "react-dom";

function Modal({ children }) {
  return createPortal(<div className="modal">{children}</div>, document.body);
}

// A click inside <Modal> still bubbles to a React ancestor's onClick,
// even though the DOM node lives under document.body.
<div onClick={() => console.log("parent saw click")}>
  <Modal><button>Inside modal</button></Modal>
</div>
```

---

## 10. Common Events: Mouse and Pointer

| Prop | Fires when |
| --- | --- |
| `onClick` | primary button click (also Enter/Space on buttons, via keyboard) |
| `onDoubleClick` | two quick clicks |
| `onContextMenu` | right-click / long-press menu |
| `onMouseDown` / `onMouseUp` | button pressed / released |
| `onMouseEnter` / `onMouseLeave` | pointer enters/leaves the element (no bubbling) |
| `onMouseOver` / `onMouseOut` | enters/leaves element or its children (bubbles) |
| `onMouseMove` | pointer moves |
| `onPointerDown` / `Move` / `Up` / `Cancel` | unified mouse, touch and pen input |

```jsx
function Hover() {
  const [hover, setHover] = useState(false);
  return (
    <div
      onMouseEnter={() => setHover(true)}
      onMouseLeave={() => setHover(false)}
      style={{ background: hover ? "gold" : "white" }}
    >
      Hover me
    </div>
  );
}
```

### Tracking the mouse

```jsx
function Tracker() {
  const [pos, setPos] = useState({ x: 0, y: 0 });

  function handleMove(e) {
    // coordinates relative to the element:
    const rect = e.currentTarget.getBoundingClientRect();
    setPos({ x: e.clientX - rect.left, y: e.clientY - rect.top });
  }

  return (
    <div onPointerMove={handleMove} style={{ height: 200, border: "1px solid" }}>
      {pos.x}, {pos.y}
    </div>
  );
}
```

### Prefer pointer events for new code

`onPointerDown` and friends handle mouse, touch, and stylus with one API. `setPointerCapture` keeps receiving events while dragging outside the element:

```jsx
<div
  onPointerDown={(e) => e.currentTarget.setPointerCapture(e.pointerId)}
  onPointerMove={(e) => { if (e.buttons === 1) drag(e); }}
/>
```

### Click vs double click

A double click also fires two `onClick` events first. Distinguish them with a timer, or just use `e.detail` (click count):

```jsx
<button onClick={(e) => { if (e.detail === 2) console.log("double"); }}>Go</button>
```

---

## 11. Common Events: Keyboard

| Prop | Notes |
| --- | --- |
| `onKeyDown` | fires on press, repeats when held, use for shortcuts and navigation |
| `onKeyUp` | fires on release |
| `onKeyPress` | **deprecated**, do not use |

```jsx
function SearchInput({ onSearch }) {
  const [value, setValue] = useState("");

  function handleKeyDown(e) {
    if (e.key === "Enter") {
      onSearch(value);
    } else if (e.key === "Escape") {
      setValue("");
    }
  }

  return (
    <input
      value={value}
      onChange={(e) => setValue(e.target.value)}
      onKeyDown={handleKeyDown}
    />
  );
}
```

### Modifier combinations

```jsx
function handleKeyDown(e) {
  if ((e.ctrlKey || e.metaKey) && e.key === "s") {
    e.preventDefault();  // stop the browser "Save page"
    save();
  }
}
```

### Use e.key, not keyCode

`e.keyCode` and `e.which` are deprecated. `e.key` gives readable names; `e.code` identifies the physical key (independent of layout).

### IME composition

For languages like Japanese or Chinese, pressing Enter may confirm a composition rather than submit. Check:

```jsx
if (e.key === "Enter" && !e.nativeEvent.isComposing) submit();
```

### Global shortcuts

`onKeyDown` only fires when the element (or a descendant) has focus. For application-wide shortcuts, attach a listener to `document` in an effect (section 16).

### Keyboard navigation for custom widgets

```jsx
function Menu({ items }) {
  const [active, setActive] = useState(0);

  function handleKeyDown(e) {
    if (e.key === "ArrowDown") {
      e.preventDefault();
      setActive((i) => (i + 1) % items.length);
    } else if (e.key === "ArrowUp") {
      e.preventDefault();
      setActive((i) => (i - 1 + items.length) % items.length);
    }
  }

  return (
    <ul role="menu" tabIndex={0} onKeyDown={handleKeyDown}>
      {items.map((item, i) => (
        <li key={item} role="menuitem" aria-current={i === active}>{item}</li>
      ))}
    </ul>
  );
}
```

---

## 12. Common Events: Form and Input

| Prop | Fires when |
| --- | --- |
| `onChange` | the value changes (React: on **every keystroke**, like native `input`) |
| `onInput` | native input event (rarely needed in React) |
| `onSubmit` | form submitted (Enter or submit button) |
| `onReset` | form reset |
| `onInvalid` | validation failed |
| `onSelect` | text selected |
| `onBeforeInput` | before text input is applied |

### onChange differs from the DOM

In plain HTML the `change` event fires on blur. React's `onChange` fires on every edit, which makes controlled inputs possible.

```jsx
function NameField() {
  const [name, setName] = useState("");
  return (
    <>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <p>Hello, {name || "stranger"}</p>
    </>
  );
}
```

### onSubmit on the form, not onClick on the button

```jsx
<form onSubmit={handleSubmit}>
  <input name="q" />
  <button>Go</button>   {/* type defaults to "submit" inside a form */}
</form>
```

This handles both the button click and pressing Enter in a field.

### Reading all fields at once

```jsx
function handleSubmit(e) {
  e.preventDefault();
  const data = new FormData(e.currentTarget);
  const values = Object.fromEntries(data.entries());
  console.log(values); // { q: "react" }
}
```

(See the forms notes for a full treatment.)

### Buttons inside forms

A `<button>` without `type` inside a `<form>` submits it. Use `type="button"` for buttons that should not submit.

```jsx
<form onSubmit={handleSubmit}>
  <button type="button" onClick={addRow}>Add row</button>
  <button type="submit">Save</button>
</form>
```

---

## 13. Common Events: Focus, Clipboard, Drag, Scroll and Others

### Focus

```jsx
<input
  onFocus={(e) => e.target.select()}
  onBlur={() => validate()}
/>
```

Because React's focus events bubble, a wrapper can detect focus leaving a group:

```jsx
function Group({ onLeave, children }) {
  return (
    <div
      onBlur={(e) => {
        // relatedTarget is the element receiving focus
        if (!e.currentTarget.contains(e.relatedTarget)) onLeave();
      }}
    >
      {children}
    </div>
  );
}
```

### Clipboard

```jsx
<input
  onCopy={(e) => console.log("copied")}
  onPaste={(e) => {
    const text = e.clipboardData.getData("text");
    console.log("pasted", text);
  }}
/>
```

### Drag and drop (HTML5)

```jsx
function DropZone({ onFiles }) {
  const [over, setOver] = useState(false);

  return (
    <div
      onDragOver={(e) => { e.preventDefault(); setOver(true); }} // required to allow dropping
      onDragLeave={() => setOver(false)}
      onDrop={(e) => {
        e.preventDefault();
        setOver(false);
        onFiles([...e.dataTransfer.files]);
      }}
      style={{ border: over ? "2px solid blue" : "2px dashed gray", padding: 40 }}
    >
      Drop files here
    </div>
  );
}
```

### Scroll and wheel

```jsx
<div onScroll={(e) => {
  const el = e.currentTarget;
  const atBottom = el.scrollTop + el.clientHeight >= el.scrollHeight - 1;
  if (atBottom) loadMore();
}} style={{ height: 300, overflow: "auto" }}>
  ...
</div>
```

`onScroll` does not bubble in React 17+ (matches the DOM). Throttle expensive work, or use `IntersectionObserver`.

### Touch

`onTouchStart`, `onTouchMove`, `onTouchEnd`, `onTouchCancel`. Prefer pointer events unless you need multi-touch details.

### Media and other element events

```jsx
<video onPlay={...} onPause={...} onEnded={...} onTimeUpdate={...} />
<img src={url} onLoad={() => setLoaded(true)} onError={() => setFailed(true)} alt="" />
<details onToggle={(e) => setOpen(e.currentTarget.open)} />
<dialog onClose={...} onCancel={...} />
<div onAnimationEnd={...} onAnimationStart={...} onTransitionEnd={...} />
```

### Animation events

```jsx
<div className="fade" onTransitionEnd={() => setVisible(false)} />
```

### Capture variants

Every event has a `Capture` version (`onClickCapture`, `onKeyDownCapture`, ...), useful to intercept before children, for example to block clicks in a disabled region:

```jsx
<fieldset onClickCapture={(e) => { if (busy) { e.stopPropagation(); e.preventDefault(); } }}>
  ...
</fieldset>
```

---

## 14. Handlers That Update State

State setters called in a handler schedule a re-render. Multiple updates in a single event are **batched**.

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
    setCount(count + 1);
    setCount(count + 1);
    // All three use the SAME snapshot of count (e.g. 0), so the result is 1, not 3.
  }

  function handleClickFixed() {
    setCount((c) => c + 1);
    setCount((c) => c + 1);
    setCount((c) => c + 1);
    // Updater functions queue up: result is 3.
  }

  return (
    <>
      <p>{count}</p>
      <button onClick={handleClick}>+1 (buggy)</button>
      <button onClick={handleClickFixed}>+3</button>
    </>
  );
}
```

### Reading state right after setting it

```jsx
function handleClick() {
  setCount(count + 1);
  console.log(count); // still the OLD value: state is a snapshot for this render
}
```

### Event handlers see the render they were created in

```jsx
function Alerter() {
  const [msg, setMsg] = useState("hello");

  function handleClick() {
    setMsg("bye");
    setTimeout(() => alert(msg), 2000); // alerts "hello": closure captured that render's value
  }
  return <button onClick={handleClick}>Go</button>;
}
```

### Batching across async boundaries

Since React 18 with `createRoot`, updates inside timeouts, promises, and native handlers are batched too ("automatic batching").

```jsx
async function handleClick() {
  const res = await fetch("/api");
  setData(await res.json());
  setLoading(false);
  // one re-render, not two
}
```

To force a synchronous DOM update (rare), use `flushSync` from `react-dom`.

---

## 15. Async Handlers and Errors

Handlers can be `async`.

```jsx
function SaveButton({ data }) {
  const [saving, setSaving] = useState(false);
  const [error, setError] = useState(null);

  async function handleClick() {
    setSaving(true);
    setError(null);
    try {
      const res = await fetch("/api/save", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(data),
      });
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
    } catch (err) {
      setError(err.message);
    } finally {
      setSaving(false);
    }
  }

  return (
    <>
      <button onClick={handleClick} disabled={saving}>
        {saving ? "Saving..." : "Save"}
      </button>
      {error && <p role="alert">{error}</p>}
    </>
  );
}
```

### Errors in handlers are not caught by Error Boundaries

Error boundaries catch errors during rendering, lifecycle and effects, **not** errors thrown in event handlers or async code. Handle those with `try/catch` and store the error in state.

```jsx
function handleClick() {
  try {
    riskyThing();
  } catch (e) {
    setError(e);
    // To escalate to an error boundary, rethrow during render:
    // setState(() => { throw e; });
  }
}
```

### Double-click and double submit

Disable the button while pending, or ignore re-entrant calls.

```jsx
if (saving) return; // guard at the top of the handler
```

### Race conditions

If a user fires events faster than responses return, older responses can overwrite newer ones. Use `AbortController`, or compare a request id before applying the result.

```jsx
const latest = useRef(0);

async function handleSearch(q) {
  const id = ++latest.current;
  const res = await fetch(`/api?q=${q}`);
  const data = await res.json();
  if (id === latest.current) setResults(data); // ignore stale responses
}
```

---

## 16. Native Listeners with useEffect

Use `addEventListener` for things React props cannot cover: `window`/`document` events, `resize`, `online`/`offline`, global keyboard shortcuts, click-outside, non-passive wheel handlers, and third-party library events.

```jsx
import { useEffect, useState } from "react";

function WindowSize() {
  const [size, setSize] = useState({ w: window.innerWidth, h: window.innerHeight });

  useEffect(() => {
    function onResize() {
      setSize({ w: window.innerWidth, h: window.innerHeight });
    }
    window.addEventListener("resize", onResize);
    return () => window.removeEventListener("resize", onResize); // cleanup
  }, []);

  return <p>{size.w} x {size.h}</p>;
}
```

### Click outside

```jsx
function useClickOutside(ref, onOutside) {
  useEffect(() => {
    function handle(e) {
      if (ref.current && !ref.current.contains(e.target)) onOutside();
    }
    document.addEventListener("pointerdown", handle);
    return () => document.removeEventListener("pointerdown", handle);
  }, [ref, onOutside]);
}
```

### Global shortcut

```jsx
useEffect(() => {
  const onKey = (e) => {
    if (e.key === "/" && document.activeElement.tagName !== "INPUT") {
      e.preventDefault();
      searchRef.current?.focus();
    }
  };
  document.addEventListener("keydown", onKey);
  return () => document.removeEventListener("keydown", onKey);
}, []);
```

### Always clean up

A missing `removeEventListener` leaks listeners and can call stale closures. In React Strict Mode (development) effects run, clean up, and run again, which exposes missing cleanups.

### Stable handler with useEffectEvent

The newer `useEffectEvent` (React 19.2) lets an effect call the latest handler without re-subscribing:

```jsx
import { useEffect, useEffectEvent } from "react";

function useWindowEvent(name, handler) {
  const onEvent = useEffectEvent(handler); // always sees latest props/state
  useEffect(() => {
    window.addEventListener(name, onEvent);
    return () => window.removeEventListener(name, onEvent);
  }, [name]); // handler is not a dependency
}
```

---

## 17. Debouncing, Throttling and Performance

### Debounce: wait until the user stops

```jsx
function useDebouncedValue(value, delay = 300) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const t = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(t);
  }, [value, delay]);
  return debounced;
}

function Search() {
  const [q, setQ] = useState("");
  const debouncedQ = useDebouncedValue(q);

  useEffect(() => {
    if (!debouncedQ) return;
    const ctrl = new AbortController();
    fetch(`/api/search?q=${debouncedQ}`, { signal: ctrl.signal });
    return () => ctrl.abort();
  }, [debouncedQ]);

  return <input value={q} onChange={(e) => setQ(e.target.value)} />;
}
```

### Throttle: at most once per interval

Good for `scroll`, `mousemove`, `resize`. Libraries such as `lodash.throttle` work; keep the throttled function stable with `useMemo`/`useRef`, because recreating it each render defeats throttling.

```jsx
const throttled = useMemo(() => throttle((pos) => send(pos), 100), []);
```

### Cheaper alternatives to scroll handlers

- `IntersectionObserver` for lazy loading and infinite scroll.
- `ResizeObserver` for element size changes.
- CSS `position: sticky`, scroll-snap, and container queries for layout-driven effects.

### Transitions for heavy updates

Mark the heavy part as non-urgent so typing stays responsive:

```jsx
import { useTransition } from "react";

const [isPending, startTransition] = useTransition();

function handleChange(e) {
  setText(e.target.value);                       // urgent
  startTransition(() => setFilter(e.target.value)); // can be interrupted
}
```

### Avoid heavy work directly in mousemove handlers

Update refs or CSS variables rather than state when the value changes on every pixel and you do not need re-rendering:

```jsx
onPointerMove={(e) => {
  e.currentTarget.style.setProperty("--x", `${e.clientX}px`);
}}
```

---

## 18. Accessibility and Events

- Use semantic elements: `<button>` for actions, `<a href>` for navigation. They provide keyboard focus and Enter/Space activation for free.
- Avoid `<div onClick>`; if unavoidable, add `role="button"`, `tabIndex={0}`, and a key handler for Enter and Space.
- Do not rely on hover only. Provide focus and click alternatives.
- Do not trap focus or cancel default key behaviours without reason.

```jsx
// Accessible fake button (prefer a real <button>)
<div
  role="button"
  tabIndex={0}
  onClick={activate}
  onKeyDown={(e) => {
    if (e.key === "Enter" || e.key === " ") {
      e.preventDefault();
      activate();
    }
  }}
>
  Activate
</div>
```

- Tooltips and menus opened on hover should also open on focus (`onFocus`/`onBlur`).
- Announce results of actions using live regions (`role="status"`, `aria-live="polite"`).
- Keep touch targets large enough (about 44px).

---

## 19. Events with TypeScript

```tsx
import type { ChangeEvent, FormEvent, MouseEvent, KeyboardEvent } from "react";

function Form() {
  function handleChange(e: ChangeEvent<HTMLInputElement>) {
    console.log(e.target.value);
  }

  function handleSubmit(e: FormEvent<HTMLFormElement>) {
    e.preventDefault();
  }

  function handleClick(e: MouseEvent<HTMLButtonElement>) {
    console.log(e.currentTarget.name);
  }

  function handleKey(e: KeyboardEvent<HTMLInputElement>) {
    if (e.key === "Enter") {}
  }

  return (
    <form onSubmit={handleSubmit}>
      <input onChange={handleChange} onKeyDown={handleKey} />
      <button name="ok" onClick={handleClick}>OK</button>
    </form>
  );
}
```

Shorthand: you can type the handler itself: `const onClick: React.MouseEventHandler<HTMLButtonElement> = (e) => {...}`.

When you write the handler inline, TypeScript infers the event type for you, so annotations are needed only for extracted functions.

---

## 20. Common Mistakes

| Mistake | Problem | Fix |
| --- | --- | --- |
| `onClick={doIt()}` | runs during render, may loop | `onClick={doIt}` or `() => doIt(x)` |
| `onclick` / `onclick=""` | HTML syntax, ignored/error | `onClick={...}` |
| Forgetting `preventDefault` on submit | page reloads | `e.preventDefault()` |
| Reading state right after `setState` | old value | use the new value variable or an effect |
| `setCount(count + 1)` three times | only +1 | `setCount(c => c + 1)` |
| `stopPropagation` everywhere | broken outside-click, analytics | restructure, check `e.target` |
| Adding native listener without cleanup | leaks, duplicates | return a cleanup function |
| `onKeyPress` | deprecated | `onKeyDown` / `onKeyUp` |
| Using `keyCode` | deprecated | `e.key` |
| Expecting error boundary to catch handler errors | uncaught error | `try/catch` in the handler |
| Custom component with `onClick` not wired | click does nothing | pass `onClick` to a DOM element inside |
| Index as handler argument in changing list | wrong item affected | pass item id |
| `e.target` for the element you attached to | may be a child | use `e.currentTarget` |
| Heavy work in `onMouseMove` | jank | throttle, refs, transitions |

---

## Quick Cheat Sheet

```jsx
// Basics
<button onClick={handleClick} />          // pass function
<button onClick={() => doIt(id)} />       // with argument
<button onClick={(e) => doIt(id, e)} />   // with argument and event

// Event object
e.target            // where it happened
e.currentTarget     // where handler is attached
e.nativeEvent       // raw DOM event
e.preventDefault()  // stop browser default
e.stopPropagation() // stop bubbling

// Phases
onClick         // bubble
onClickCapture  // capture

// Forms
<form onSubmit={(e) => { e.preventDefault(); ... }}>
<input value={v} onChange={(e) => setV(e.target.value)} />
<button type="button" />   // does not submit

// Keyboard
onKeyDown={(e) => e.key === "Enter" && submit()}

// Native listener
useEffect(() => {
  window.addEventListener("resize", fn);
  return () => window.removeEventListener("resize", fn);
}, []);

// State from handlers
setCount((c) => c + 1);   // safe when several updates happen
```

Rules of thumb:

- Pass handlers, do not call them.
- Name them `handleX`, name props `onX`.
- Handlers see the render where they were created (snapshot).
- Prefer `onSubmit` for forms, `onKeyDown` for keys, pointer events for pointer input.
- Handler errors need `try/catch`; error boundaries will not catch them.
- Clean up native listeners in effects.

---

## Practice Questions

**1. What is the difference between `onClick={handleClick}` and `onClick={handleClick()}`?**

<details>
<summary>Answer</summary>

The first passes the function reference so React calls it on click. The second calls `handleClick` immediately during render and passes its return value (usually `undefined`) as the handler, so nothing happens on click (and state updates inside it can cause an infinite render loop).

</details>

**2. What is a SyntheticEvent, and do you still need `e.persist()`?**

<details>
<summary>Answer</summary>

A cross-browser wrapper around the native event with the same interface (and `nativeEvent` for the raw one). Since React 17 events are no longer pooled, so `e.persist()` is not needed and you can read properties asynchronously.

</details>

**3. Explain the difference between `e.target` and `e.currentTarget`.**

<details>
<summary>Answer</summary>

`target` is the innermost element on which the event originated (it may be a child of the element with the handler). `currentTarget` is the element to which the running handler is attached, and it stays constant during propagation.

</details>

**4. How do you pass an argument to an event handler for each item in a list?**

<details>
<summary>Answer</summary>

Wrap the call in an arrow function: `onClick={() => handleDelete(item.id)}`. Alternatives are a handler factory or reading a `data-*` attribute from `e.currentTarget.dataset`. Do not write `onClick={handleDelete(item.id)}`, which executes immediately.

</details>

**5. In what order do handlers run for a click on a button inside a div when both have `onClick` and `onClickCapture`?**

<details>
<summary>Answer</summary>

div capture, button capture, button bubble (`onClick`), div bubble (`onClick`). Capture runs from the outside in, bubbling from the inside out.

</details>

**6. What do `stopPropagation()` and `preventDefault()` each do?**

<details>
<summary>Answer</summary>

`stopPropagation` prevents the event from reaching other handlers further along its propagation path. `preventDefault` cancels the browser's default behaviour (form submission, link navigation, etc.). They are independent; neither implies the other, and `return false` does neither in React.

</details>

**7. Why does `setCount(count + 1)` called three times in a handler increase the count by only one, and what is the fix?**

<details>
<summary>Answer</summary>

`count` is a snapshot from the current render, so each call computes `snapshot + 1` and queues the same value. Use updater functions: `setCount((c) => c + 1)` three times, which are applied in sequence to give +3.

</details>

**8. How does React attach event listeners, and why does it matter?**

<details>
<summary>Answer</summary>

It uses event delegation: one listener per event type on the root container (since React 17), dispatching to the relevant component handlers by simulating capture and bubble. This is efficient and handles dynamic children, but it affects ordering relative to native listeners and means native `stopPropagation` interplay must be considered. Portal events bubble through the React tree.

</details>

**9. Why will an error boundary not catch an exception thrown inside an `onClick` handler, and what should you do?**

<details>
<summary>Answer</summary>

Error boundaries only catch errors thrown during rendering, in lifecycle methods and in effects. Event handlers run outside rendering. Wrap risky code in `try/catch`, store the error in state, and render an error UI (or deliberately rethrow during render to reach a boundary).

</details>

**10. You need a keyboard shortcut that works anywhere on the page. How do you implement it correctly?**

<details>
<summary>Answer</summary>

Add a `keydown` listener to `document` (or `window`) inside `useEffect`, and return a cleanup function that removes it. An `onKeyDown` prop would only fire when the element has focus. In React 19.2 you can use `useEffectEvent` so the listener always reads the latest state without re-subscribing.

</details>
