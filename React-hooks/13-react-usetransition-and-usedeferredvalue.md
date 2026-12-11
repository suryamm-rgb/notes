# React useTransition and useDeferredValue

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [The Problem Blocking Renders](#1-the-problem-blocking-renders)
2. [Concurrent Rendering Explained](#2-concurrent-rendering-explained)
3. [Urgent vs Non-Urgent Updates](#3-urgent-vs-non-urgent-updates)
4. [useTransition Basics](#4-usetransition-basics)
5. [How a Transition Behaves](#5-how-a-transition-behaves)
6. [The isPending Flag and Pending UI](#6-the-ispending-flag-and-pending-ui)
7. [Standalone startTransition](#7-standalone-starttransition)
8. [Transitions for Tab Navigation](#8-transitions-for-tab-navigation)
9. [useDeferredValue Basics](#9-usedeferredvalue-basics)
10. [Showing Stale Content While Deferred](#10-showing-stale-content-while-deferred)
11. [useTransition vs useDeferredValue](#11-usetransition-vs-usedeferredvalue)
12. [Suspense Interaction](#12-suspense-interaction)
13. [Transitions and Routing](#13-transitions-and-routing)
14. [Async Transitions in React 19](#14-async-transitions-in-react-19)
15. [useDeferredValue Initial Value in React 19](#15-usedeferredvalue-initial-value-in-react-19)
16. [Limitations and Rules](#16-limitations-and-rules)
17. [Transitions vs Debounce and Throttle](#17-transitions-vs-debounce-and-throttle)
18. [Common Mistakes](#18-common-mistakes)
19. [Testing and Debugging](#19-testing-and-debugging)
20. [Full Example Searchable Heavy List](#20-full-example-searchable-heavy-list)
21. [Quick Cheat Sheet](#quick-cheat-sheet)
22. [Practice Questions](#practice-questions)

---

## 1. The Problem Blocking Renders

Before React 18, a render was **synchronous and uninterruptible**. Once React started rendering a tree, nothing could interrupt it until it finished. If the render took 300 ms, the browser could not process clicks, key presses, or paint for 300 ms. The page felt frozen.

```jsx
function SlowItem({ text }) {
  // Artificially slow: busy-wait 1 ms per item
  const start = performance.now();
  while (performance.now() - start < 1) {}
  return <li>{text}</li>;
}

function FilteredList({ query }) {
  const items = [];
  for (let i = 0; i < 500; i++) {
    items.push(<SlowItem key={i} text={`Item ${i} matches ${query}`} />);
  }
  return <ul>{items}</ul>; // roughly 500 ms to render
}

function App() {
  const [query, setQuery] = useState("");
  return (
    <>
      {/* Every keystroke triggers a 500ms render: the input lags badly */}
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <FilteredList query={query} />
    </>
  );
}
```

The user types a character. The input value is part of the same state update that drives the heavy list, so the browser cannot show the typed character until the list finishes rendering. Typing feels sluggish.

Memoization (`useMemo`, `memo`) helps only if the work can be skipped. When the work **genuinely must happen** (the query really changed), you need a way to say: "this expensive update is less important than the user's typing, so do the typing first and the heavy part when there is time."

That is what transitions and deferred values do.

---

## 2. Concurrent Rendering Explained

React 18 introduced **concurrent rendering**: React can start rendering, pause, handle something more urgent, and resume or even abandon the in-progress render. It is not multithreading; it is cooperative scheduling on the same JavaScript thread. React renders in small units and checks whether it should yield to the browser between them.

Key properties:

1. **Rendering is interruptible.** A low priority render can be paused for a high priority update (like a keystroke).
2. **Rendering can be abandoned.** If new input makes an in-progress render obsolete, React throws it away and restarts with the latest state.
3. **Commits are still atomic.** The DOM is updated in one go once a render completes; users never see half-rendered UI.
4. **Render must be pure.** Because React may call components multiple times, or throw away results, side effects during render are forbidden (the reason Strict Mode double-invokes in development).

Concurrent features are **opt-in by usage**. With `createRoot`, React can render concurrently, but updates are urgent unless you mark them as transitions (or use Suspense, `useDeferredValue`, etc.).

```jsx
import { createRoot } from "react-dom/client";

// React 18+ entry point: enables concurrent features
createRoot(document.getElementById("root")).render(<App />);

// The legacy `ReactDOM.render` (React 17 API) does NOT support them.
```

### Priority lanes (conceptual)

| Update type | Examples | Priority |
| --- | --- | --- |
| Discrete user input | click, key press, `setState` in an event handler | Highest (sync / user-blocking) |
| Continuous input | scroll, mousemove, drag | High |
| Default | `setState` from timers, fetch callbacks | Normal |
| Transition | `startTransition(() => setState(...))` | Low, interruptible |
| Idle / offscreen | hidden content preparation | Lowest |

Higher priority work can preempt lower priority work that is in progress.

---

## 3. Urgent vs Non-Urgent Updates

Think about what the user expects to see immediately.

- **Urgent**: reflects direct interaction. Typing in an input, pressing a button, toggling a checkbox, hovering. The UI must respond instantly or it feels broken.
- **Non-urgent (transition)**: the result of the interaction, which can take a moment. Filtering a big list, switching a heavy tab, navigating to a new page, rendering a chart.

```jsx
function SearchPage() {
  const [text, setText] = useState("");      // URGENT: the input value
  const [query, setQuery] = useState("");    // NON-URGENT: what drives results

  function handleChange(e) {
    setText(e.target.value);                 // render immediately
    startTransition(() => {
      setQuery(e.target.value);              // render when React has time
    });
  }
  // ...
}
```

Splitting one piece of information into an urgent copy and a non-urgent copy is the central idea. `useTransition` lets **you** mark the state update; `useDeferredValue` lets you mark the **value** (when you do not control the state update, for example, props from a parent).

---

## 4. useTransition Basics

```jsx
import { useTransition } from "react";

const [isPending, startTransition] = useTransition();
```

- `isPending` (boolean): `true` while the transition is in progress. Useful for showing pending feedback.
- `startTransition(callback)`: runs `callback` immediately; any state updates **scheduled synchronously inside it** are marked as transitions (low priority, interruptible).

Both identities are stable across renders (safe in dependency arrays).

```jsx
import { useState, useTransition } from "react";

function SearchPage() {
  const [text, setText] = useState("");
  const [query, setQuery] = useState("");
  const [isPending, startTransition] = useTransition();

  function handleChange(e) {
    const next = e.target.value;
    setText(next); // urgent: input stays responsive

    startTransition(() => {
      setQuery(next); // non-urgent: results update when ready
    });
  }

  return (
    <>
      <input value={text} onChange={handleChange} />
      {isPending && <p>Updating results...</p>}
      <ResultsList query={query} /> {/* heavy; ideally wrapped in memo */}
    </>
  );
}
```

For the interruption to help, `ResultsList` should be wrapped in `memo` so it does not re-render for the urgent `text` update:

```jsx
const ResultsList = memo(function ResultsList({ query }) {
  // heavy render
});
```

Without `memo`, the urgent update (new `text`) would re-render `ResultsList` anyway (with the old `query`), doing wasted heavy work during the urgent render. With `memo`, the urgent render is cheap because `ResultsList` props (`query`) are unchanged.

---

## 5. How a Transition Behaves

Walkthrough of typing "ab" quickly:

1. Keystroke "a": `setText("a")` is urgent; React renders and commits the input with "a" immediately. `setQuery("a")` (transition) starts rendering `ResultsList` in the background.
2. Keystroke "b" arrives while the background render is in progress. The urgent `setText("ab")` **interrupts** the transition render. The input updates immediately.
3. The obsolete transition render (for "a") is **abandoned**. React starts a new transition render with `query = "ab"`.
4. When it finishes, React commits the new results. The user never sees results for "a" if they typed fast enough.

Result: typing is never blocked, and React does the minimum necessary heavy work.

```text
time ->
urgent:     [text=a]      [text=ab]
transition:   [render q=a ...x abandoned]  [render q=ab ........][commit]
```

Properties worth remembering:

- Transition updates **never** show an intermediate fallback for already-visible content. If a transition would suspend (see Suspense section), React keeps the old UI visible instead.
- A transition does not delay by a fixed amount (that would be debounce). It just yields to higher priority work. On a fast machine, the transition may complete so quickly that no one notices.
- Multiple transitions started close together are batched; the latest state wins.

---

## 6. The isPending Flag and Pending UI

`isPending` is true from the moment the transition starts until its result is committed. Use it to give feedback without hiding the old content.

```jsx
function Tabs() {
  const [tab, setTab] = useState("home");
  const [isPending, startTransition] = useTransition();

  function select(next) {
    startTransition(() => {
      setTab(next);
    });
  }

  return (
    <>
      <nav>
        {["home", "posts", "contact"].map((t) => (
          <button
            key={t}
            onClick={() => select(t)}
            aria-current={tab === t}
          >
            {t}
          </button>
        ))}
      </nav>

      {/* Dim the old content instead of replacing it with a spinner */}
      <section style={{ opacity: isPending ? 0.6 : 1, transition: "opacity 0.2s 0.1s" }}>
        {tab === "home" && <Home />}
        {tab === "posts" && <SlowPosts />}
        {tab === "contact" && <Contact />}
      </section>
    </>
  );
}
```

### Pending UI design patterns

| Pattern | How | Notes |
| --- | --- | --- |
| Dim old content | `opacity: isPending ? 0.5 : 1` | Subtle; keeps context |
| Inline spinner next to the control | `{isPending && <Spinner />}` | Local and clear |
| Disable the control | `disabled={isPending}` | Prevents double-submits |
| Global progress bar | Lift `isPending` or use a router-level indicator | Good for navigation |
| Delay the indicator | CSS `transition-delay` | Avoids flicker when fast |

Use a small CSS delay for pending indicators so that fast transitions do not flash a spinner:

```css
.dim { transition: opacity 0.2s 0.15s; } /* waits 150ms before dimming */
```

### Why isPending beats a manual loading flag

Manually: `setLoading(true); doWork(); setLoading(false);` can leave state inconsistent on errors or interruptions. `isPending` is managed by React with the transition, including abandoned renders.

---

## 7. Standalone startTransition

When a component does not need `isPending`, or you are outside a component (a store, a router, a utility), import `startTransition` directly.

```jsx
import { startTransition } from "react";

// Anywhere: no hook required
function onSearch(value) {
  startTransition(() => {
    setResults(compute(value)); // marked non-urgent
  });
}
```

The standalone version has no `isPending`. Use the hook version when you need feedback.

Typical uses:

- Libraries (routers, state managers) marking their updates as transitions.
- Event handlers where pending UI is not required.
- Updating state from a store subscription.

```jsx
store.subscribe(() => {
  startTransition(() => {
    setSnapshot(store.getState());
  });
});
```

(For external stores, prefer `useSyncExternalStore`, but note that its updates are always synchronous and cannot be marked as transitions.)

---

## 8. Transitions for Tab Navigation

A classic case: switching to a tab whose content is slow to render. Without a transition, the click renders the slow tab synchronously and the **button feels stuck**. Worse, if the slow tab suspends, the whole tab area is replaced by a fallback.

```jsx
import { memo, useState, useTransition } from "react";

const SlowPosts = memo(function SlowPosts() {
  const items = [];
  for (let i = 0; i < 500; i++) items.push(<SlowPost key={i} index={i} />);
  return <ul>{items}</ul>;
});

function SlowPost({ index }) {
  const start = performance.now();
  while (performance.now() - start < 1) {} // 1ms of fake work per post
  return <li>Post #{index + 1}</li>;
}

export default function App() {
  const [tab, setTab] = useState("about");
  const [isPending, startTransition] = useTransition();

  function selectTab(nextTab) {
    startTransition(() => setTab(nextTab));
  }

  return (
    <>
      <TabButton active={tab === "about"} onClick={() => selectTab("about")}>About</TabButton>
      <TabButton active={tab === "posts"} onClick={() => selectTab("posts")}>Posts (slow)</TabButton>
      <TabButton active={tab === "contact"} onClick={() => selectTab("contact")}>Contact</TabButton>
      <hr />
      <div style={{ opacity: isPending ? 0.7 : 1 }}>
        {tab === "about" && <p>About us</p>}
        {tab === "posts" && <SlowPosts />}
        {tab === "contact" && <p>Contact us</p>}
      </div>
    </>
  );
}

function TabButton({ active, onClick, children }) {
  return (
    <button onClick={onClick} style={{ fontWeight: active ? "bold" : "normal" }}>
      {children}
    </button>
  );
}
```

Behaviour:

- Click "Posts": React starts rendering `SlowPosts` in the background. The old tab remains interactive. `isPending` becomes true, so the content dims.
- Click "Contact" while Posts is still rendering: the in-progress Posts render is **interrupted and abandoned**; Contact renders immediately.

This responsiveness comes for free; the slow tab itself did not get faster, but it stopped blocking the user.

---

## 9. useDeferredValue Basics

```jsx
import { useDeferredValue } from "react";

const deferredValue = useDeferredValue(value);
```

- During the **initial render**, `deferredValue` equals `value` (in React 18; React 19 adds an optional initial value, covered later).
- On **updates**, React first re-renders with the **old** `deferredValue` (a cheap, urgent render), then schedules a background re-render with the **new** value. That background render is interruptible, and if `value` changes again meanwhile, it restarts with the latest value.

```jsx
import { memo, useDeferredValue, useState } from "react";

const SlowList = memo(function SlowList({ text }) {
  const items = [];
  for (let i = 0; i < 250; i++) {
    items.push(<SlowItem key={i} text={text} />);
  }
  return <ul>{items}</ul>;
});

function SlowItem({ text }) {
  const start = performance.now();
  while (performance.now() - start < 1) {}
  return <li>Text: {text}</li>;
}

export default function App() {
  const [text, setText] = useState("");
  const deferredText = useDeferredValue(text);

  return (
    <>
      <input value={text} onChange={(e) => setText(e.target.value)} />
      {/* Input shows `text` instantly; the list catches up using `deferredText` */}
      <SlowList text={deferredText} />
    </>
  );
}
```

### Timeline

1. User types "a". Urgent render: `text = "a"`, `deferredText = ""` (old). Input updates; `SlowList` receives the same prop (`""`) so `memo` skips it. Cheap.
2. React then starts a low-priority render with `deferredText = "a"`.
3. User types "b" mid-way: urgent render `text = "ab"`, `deferredText` still `""` (or the last committed one). The in-flight background render is abandoned and restarted with `"ab"`.

### The memo requirement

As with transitions, wrap the slow child in `memo`. Otherwise it re-renders during the urgent render too, receiving the same stale deferred value but still doing the wasted heavy work.

### Deferring objects

```jsx
const deferredFilters = useDeferredValue(filters);
```

Pass **primitive values or stable references** created outside render. If you create a new object during render and pass it to `useDeferredValue`, a new object is created every time and React will keep trying to re-render in the background indefinitely.

```jsx
// BAD: new object each render -> deferred value always "changes"
const deferred = useDeferredValue({ query });

// GOOD: defer the primitive, build objects from deferred primitives
const deferredQuery = useDeferredValue(query);
const options = useMemo(() => ({ query: deferredQuery }), [deferredQuery]);
```

---

## 10. Showing Stale Content While Deferred

A deferred value that has not caught up means the UI is momentarily **stale**. Tell the user.

```jsx
function Search() {
  const [query, setQuery] = useState("");
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;

  return (
    <>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <div
        style={{
          opacity: isStale ? 0.5 : 1,
          transition: isStale
            ? "opacity 0.2s 0.2s linear"  // delay before dimming
            : "opacity 0s 0s linear",      // snap back instantly
        }}
      >
        <Results query={deferredQuery} />
      </div>
    </>
  );
}
```

`query !== deferredQuery` is the canonical "pending" check for deferred values. It is true while React is working on the background render and false once it has caught up.

### With Suspense and data fetching

```jsx
function Search() {
  const [query, setQuery] = useState("");
  const deferredQuery = useDeferredValue(query);

  return (
    <>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <Suspense fallback={<p>Loading...</p>}>
        <Results query={deferredQuery} />
      </Suspense>
    </>
  );
}
```

On the first load, the fallback appears. On later queries, the old results remain visible (stale) while the new ones load in the background; the fallback does **not** re-appear because React treats the deferred update like a transition. This works with Suspense-enabled data sources: `use()` with a cached promise, Relay, Next.js, `lazy()` components, and similar. It does not work with plain `useEffect` fetching, because React cannot see those as suspending.

---

## 11. useTransition vs useDeferredValue

They accomplish similar results through different entry points.

| Aspect | `useTransition` | `useDeferredValue` |
| --- | --- | --- |
| What you wrap | The **state update** (`setState`) | The **value** (read-only) |
| Needs access to the setter | Yes | No (just the value) |
| Typical source of change | Your own event handlers | Props from a parent, or your own state |
| Pending signal | `isPending` | `value !== deferredValue` |
| Works when you do not own the update | No | Yes (library hook values, props) |
| Mental model | "Run this update at low priority" | "Lag behind this value when it changes" |
| Multiple state updates in one go | Wrap several `setX` calls in one transition | Defer each value separately |

### When to choose which

- You write the event handler and own the state: **`useTransition`** (also gives `isPending` directly).
- The value arrives from elsewhere (props, a library's hook, context): **`useDeferredValue`**.
- Navigation or multi-state updates (tabs, pages): **`useTransition`**.
- A single heavy child derived from one frequently changing value: either works; **`useDeferredValue`** is often shorter.

### Side by side

```jsx
// useTransition version
function A() {
  const [text, setText] = useState("");
  const [query, setQuery] = useState("");
  const [isPending, startTransition] = useTransition();
  return (
    <>
      <input
        value={text}
        onChange={(e) => {
          setText(e.target.value);
          startTransition(() => setQuery(e.target.value));
        }}
      />
      <Heavy query={query} dim={isPending} />
    </>
  );
}

// useDeferredValue version (one state variable)
function B() {
  const [text, setText] = useState("");
  const query = useDeferredValue(text);
  return (
    <>
      <input value={text} onChange={(e) => setText(e.target.value)} />
      <Heavy query={query} dim={query !== text} />
    </>
  );
}
```

Both need `Heavy` to be wrapped in `memo` (or otherwise skip rendering on equal props) to get the benefit.

---

## 12. Suspense Interaction

Transitions and Suspense are designed to work together.

### Without a transition: fallback replaces content

```jsx
function App() {
  const [id, setId] = useState(1);
  return (
    <>
      <button onClick={() => setId(id + 1)}>Next</button>
      <Suspense fallback={<Spinner />}>
        <Profile id={id} /> {/* suspends while loading new id */}
      </Suspense>
    </>
  );
}
// Clicking Next hides the existing Profile and shows <Spinner /> every time.
```

### With a transition: old content stays

```jsx
function App() {
  const [id, setId] = useState(1);
  const [isPending, startTransition] = useTransition();

  return (
    <>
      <button
        disabled={isPending}
        onClick={() => startTransition(() => setId((i) => i + 1))}
      >
        Next
      </button>
      <Suspense fallback={<Spinner />}>
        <div style={{ opacity: isPending ? 0.6 : 1 }}>
          <Profile id={id} />
        </div>
      </Suspense>
    </>
  );
}
// Clicking Next keeps the old profile visible (dimmed) until the new one is ready.
// The Spinner is only shown on the very first load.
```

### Rules for how Suspense and transitions combine

1. **A transition never shows a fallback for content that is already revealed.** If the new render would suspend a boundary that is already visible, React keeps showing the old UI and waits.
2. **New Suspense boundaries mounted by the transition can show fallbacks.** If the transition adds a new boundary that suspends, its fallback is shown (the transition does not wait for it forever). This prevents hiding all content because of one slow part.
3. **Nested boundaries**: React reveals content in as consistent an order as possible; use nested Suspense for progressive reveal (shell first, details after).
4. **Errors** thrown inside a transition render are handled by the nearest error boundary, same as normal renders.

### Suspense with `use()` (React 19)

```jsx
import { Suspense, use, useState, useTransition } from "react";

const cache = new Map();
function fetchUser(id) {
  if (!cache.has(id)) {
    cache.set(id, fetch(`/api/users/${id}`).then((r) => r.json()));
  }
  return cache.get(id); // the SAME promise for the same id
}

function User({ id }) {
  const user = use(fetchUser(id)); // suspends until the promise resolves
  return <h2>{user.name}</h2>;
}

export default function App() {
  const [id, setId] = useState(1);
  const [isPending, startTransition] = useTransition();

  return (
    <>
      <button onClick={() => startTransition(() => setId(id + 1))}>Next user</button>
      {isPending && <small>Loading next user...</small>}
      <Suspense fallback={<p>Loading...</p>}>
        <User id={id} />
      </Suspense>
    </>
  );
}
```

Note: promises used with `use` during render must come from a cache or a Suspense-aware framework, not be created fresh during each render, or React would loop. Frameworks (Next.js, Remix/React Router, Relay, TanStack Query with suspense) handle this for you.

### Fallback flash and `startTransition` + `lazy`

```jsx
const Settings = lazy(() => import("./Settings"));

function App() {
  const [open, setOpen] = useState(false);
  const [isPending, startTransition] = useTransition();
  return (
    <>
      <button onClick={() => startTransition(() => setOpen(true))}>
        {isPending ? "Loading..." : "Open settings"}
      </button>
      <Suspense fallback={null}>{open && <Settings />}</Suspense>
    </>
  );
}
```

The chunk loads in the background; the page stays interactive and the button shows progress.

---

## 13. Transitions and Routing

Navigation is the most natural transition. Modern routers (React Router v6.4+/v7, Next.js App Router, TanStack Router) wrap navigations in transitions so that the current page stays visible while the next page loads data or code.

```jsx
// Roll-your-own illustration of what routers do
function Router() {
  const [path, setPath] = useState(window.location.pathname);
  const [isPending, startTransition] = useTransition();

  function navigate(url) {
    startTransition(() => {
      history.pushState(null, "", url);
      setPath(url);
    });
  }

  return (
    <RouterContext value={{ path, navigate }}>
      {isPending && <TopProgressBar />}
      <Suspense fallback={<PageSkeleton />}>
        <Page path={path} />
      </Suspense>
    </RouterContext>
  );
}
```

Benefits:

- Back/forward and link clicks do not blank the screen.
- The old page can stay interactive until the new one is ready.
- A global `isPending` (or the router's own `useNavigation` / `useLinkStatus` style indicators) drives progress bars.

Caveat: **do not** wrap a text input's controlled `setState` in a transition. Controlled inputs must update synchronously or the cursor will jump and typing will lag.

---

## 14. Async Transitions in React 19

React 19 allows the function passed to `startTransition` to be **async**. React keeps `isPending` true for the whole duration of the async work and handles the resulting state updates as transitions. This is the foundation of Actions.

```jsx
import { useState, useTransition } from "react";

function RenameForm({ initialName }) {
  const [name, setName] = useState(initialName);
  const [error, setError] = useState(null);
  const [isPending, startTransition] = useTransition();

  function handleSubmit(e) {
    e.preventDefault();
    const form = new FormData(e.currentTarget);
    startTransition(async () => {
      const error = await updateName(form.get("name")); // network request
      if (error) {
        setError(error);
        return;
      }
      setName(form.get("name"));
      setError(null);
    });
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="name" defaultValue={name} />
      <button disabled={isPending}>{isPending ? "Saving..." : "Save"}</button>
      {error && <p role="alert">{error}</p>}
    </form>
  );
}
```

### Important caveat about state updates after `await`

`startTransition` only marks state updates that run **synchronously inside** the callback. In the async form, updates that occur **after an `await`** are not automatically part of the transition in the same way. The React docs recommend wrapping them in another `startTransition` call:

```jsx
startTransition(async () => {
  await somethingAsync();

  // Updates after an await lose the transition context:
  startTransition(() => {
    setPage("/done");   // wrap again to keep it a transition
  });
});
```

This is a known limitation of JavaScript's lack of async context tracking; check the current docs, as it is expected to improve over time.

### Related React 19 APIs

- `useActionState`: manages state returned from an async action plus a pending flag.
- `useOptimistic`: shows an optimistic value during an async transition, which reverts if the action fails.
- `useFormStatus`: pending state for a parent `<form>`.
- Form `action={fn}` props automatically run inside a transition.

```jsx
import { useOptimistic, useTransition } from "react";

function Likes({ likes, sendLike }) {
  const [optimisticLikes, addOptimistic] = useOptimistic(likes, (cur, delta) => cur + delta);
  const [isPending, startTransition] = useTransition();

  function onLike() {
    startTransition(async () => {
      addOptimistic(1);          // UI updates immediately
      await sendLike();          // if this throws, optimistic value reverts
    });
  }

  return <button onClick={onLike} disabled={isPending}>Likes: {optimisticLikes}</button>;
}
```

---

## 15. useDeferredValue Initial Value in React 19

React 19 adds an optional second argument: an **initial value** used for the very first render.

```jsx
const deferredValue = useDeferredValue(value, initialValue);
```

On the first render the component renders with `initialValue`, then immediately schedules a background re-render with `value`. This lets you show something cheap first (for example an empty or placeholder state) and compute the real content afterwards, which helps first paint for heavy components.

```jsx
function Search({ query }) {
  // First paint uses "" (cheap, no results). Then React renders with the real query.
  const deferredQuery = useDeferredValue(query, "");

  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Results query={deferredQuery} />
    </Suspense>
  );
}
```

Without the second argument, the first render uses `value` directly (no deferral on mount), which is the React 18 behaviour.

---

## 16. Limitations and Rules

### Transition rules

1. `startTransition` callback must run its `setState` calls **synchronously** (apart from the async form discussed above).
2. Only **state updates** can be marked; you cannot "transition" a plain variable change or a DOM mutation.
3. You cannot use a transition to control text input value updates (they need to be synchronous).
4. A transition update can be interrupted and **thrown away**, so the code that produces it must be pure and cheap to restart.
5. If the same transition's state updates depend on a different state that updates urgently, make sure your logic can handle both versions being briefly out of sync (`text` vs `query`).
6. Transitions do not make a component faster; they only keep the UI responsive.
7. Transitions cannot be used inside `useSyncExternalStore` subscriptions: external store updates are always synchronous.

### useDeferredValue rules

1. Pass **primitive values** or objects that are created **outside of render** (or are stable). Fresh objects defeat deferral.
2. It does not debounce or add a fixed delay. It reduces priority of the re-render.
3. It does not reduce network requests: if the deferred value triggers a fetch in an effect, a request is made for each distinct deferred value React commits (fewer than the raw input, but not debounced).
4. The background render is interruptible but, once it commits, it is a normal render. If a component is very slow, it still takes that long, just not blocking typing.
5. It has no effect on a component that is not memoized or does not skip work; you need something that avoids re-rendering the heavy part during urgent updates.

### Both

- Both are no-ops on the server for transitions' pending semantics; during SSR the initial HTML contains the committed values.
- Both require React 18 or newer, with `createRoot`.

---

## 17. Transitions vs Debounce and Throttle

| Technique | How it works | Strength | Weakness |
| --- | --- | --- | --- |
| **Debounce** | Wait N ms of silence, then run | Reduces network calls and work | Adds fixed latency; slow devices still block when it finally runs |
| **Throttle** | Run at most once per N ms | Smooths continuous events | Fixed cadence, still blocks while running |
| **Transition / deferred value** | Run immediately at low priority, yield to urgent work | Adapts to device speed; interruptible | Does not reduce the amount of work or network calls |

Guidelines:

- **Rendering cost** (slow components): prefer transitions / deferred values.
- **Network cost** (requests per keystroke): debounce (and cancel stale requests), possibly combined with a deferred value.
- Combine them when appropriate: debounce the request, defer the heavy render.

```jsx
function useDebouncedValue(value, delay = 300) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id);
  }, [value, delay]);
  return debounced;
}

function Search() {
  const [text, setText] = useState("");
  const debounced = useDebouncedValue(text, 300);  // limits requests
  const deferred = useDeferredValue(debounced);    // keeps rendering responsive
  const results = useSearch(deferred);             // data hook
  return /* ... */;
}
```

---

## 18. Common Mistakes

### Mistake 1: Using a transition for a controlled input

```jsx
// WRONG: text update is deferred, input lags and the caret jumps
onChange={(e) => startTransition(() => setText(e.target.value))}

// RIGHT: keep input state urgent; transition only the derived state
onChange={(e) => {
  setText(e.target.value);
  startTransition(() => setQuery(e.target.value));
}}
```

### Mistake 2: Forgetting `memo` on the slow child

Without `memo`, the heavy child re-renders during the urgent update too, so typing remains slow. The expensive render must be skippable when props are unchanged.

### Mistake 3: Awaiting before the update in a non-async transition

```jsx
// WRONG: runs after startTransition returned; not part of the transition
startTransition(() => {
  setTimeout(() => setTab("posts"), 0);
});

// RIGHT: update synchronously, or use the async form (React 19)
startTransition(() => setTab("posts"));
```

### Mistake 4: Passing a new object to useDeferredValue

Creates infinite "catch-up" renders. Defer primitives or stable references.

### Mistake 5: Expecting data fetching in `useEffect` to work with Suspense behaviour

Transitions "wait" only for things that **suspend** (lazy components, `use`, Suspense-enabled data libraries). An effect that fetches data does not participate. Use a Suspense-capable data source or track loading state manually.

### Mistake 6: Using `isPending` for unrelated loading UI

`isPending` reflects that particular `useTransition` instance's transition, not general loading state.

### Mistake 7: Wrapping everything in a transition

Transitions are for non-urgent UI updates that are noticeably slow. Wrapping fast updates adds scheduling overhead and delays, and can cause visible lag between related pieces of UI. Use them to fix a measured problem.

### Mistake 8: Reading `isPending` as "done" or "not started"

`isPending` is true only while the transition is queued or rendering; between interrupted restarts it stays true until a commit. Do not use it as a lock for business logic.

### Mistake 9: Putting side effects in the transition callback

```jsx
startTransition(() => {
  analytics.track("tab_changed"); // runs immediately, not low priority; unrelated to the transition
  setTab(next);
});
```

Only the state updates inside are low priority; other code runs synchronously as normal. Keep side effects outside or in effects.

### Mistake 10: Expecting deferred work to reduce CPU time

Total CPU work is the same (or slightly more, because of abandoned renders). You gain responsiveness, not efficiency.

---

## 19. Testing and Debugging

### React DevTools Profiler

Record an interaction. Transition renders are labelled with their priority/lanes in newer DevTools builds. Check that the urgent render is short (input updated) and the heavy render is separate.

### Simulate a slow device

Chrome DevTools > Performance > CPU throttling 4x or 6x slowdown. Transitions matter most on slower hardware.

### Unit tests with Testing Library

```jsx
import { render, screen, act } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

test("input stays responsive while results update", async () => {
  const user = userEvent.setup();
  render(<SearchPage />);

  await user.type(screen.getByRole("textbox"), "abc");

  // Input reflects typing immediately
  expect(screen.getByRole("textbox")).toHaveValue("abc");

  // Results eventually reflect the query once the transition commits
  expect(await screen.findByText(/results for abc/i)).toBeInTheDocument();
});
```

For manual control, wrap updates in `act`:

```jsx
await act(async () => {
  fireEvent.click(screen.getByText("Posts"));
});
```

In tests, React flushes transitions inside `act`, so the assertion usually sees the final state. Use `findBy*`/`waitFor` for async work.

### Strict Mode

In development, Strict Mode renders components twice. If a transition render is abandoned and restarted, your render function runs even more times. This is expected; keep render pure.

### Logging

```jsx
function Heavy({ query }) {
  console.log("Heavy render with", query);
  // Under a transition or deferred value, intermediate values (e.g. "a")
  // are often skipped entirely when typing quickly.
}
```

---

## 20. Full Example Searchable Heavy List

A realistic combined example: a large dataset, an input that must stay responsive, stale-state feedback, Suspense for a detail panel, and a transition for selecting items.

```jsx
import {
  memo,
  Suspense,
  use,
  useDeferredValue,
  useMemo,
  useState,
  useTransition,
} from "react";

const ALL_ITEMS = Array.from({ length: 20000 }, (_, i) => ({
  id: i,
  name: `Product ${i} ${["alpha", "beta", "gamma"][i % 3]}`,
}));

const detailCache = new Map();
function loadDetail(id) {
  if (!detailCache.has(id)) {
    detailCache.set(
      id,
      new Promise((resolve) =>
        setTimeout(() => resolve({ id, description: `Details for #${id}` }), 600)
      )
    );
  }
  return detailCache.get(id);
}

const ResultList = memo(function ResultList({ query, onSelect, selectedId }) {
  // Expensive: filtering 20k items and rendering up to 200 rows
  const rows = useMemo(() => {
    const q = query.toLowerCase();
    return ALL_ITEMS.filter((it) => it.name.toLowerCase().includes(q)).slice(0, 200);
  }, [query]);

  return (
    <ul>
      {rows.map((it) => (
        <li
          key={it.id}
          onClick={() => onSelect(it.id)}
          style={{ fontWeight: it.id === selectedId ? "bold" : "normal", cursor: "pointer" }}
        >
          {it.name}
        </li>
      ))}
    </ul>
  );
});

function Detail({ id }) {
  const detail = use(loadDetail(id)); // suspends until resolved
  return <aside>{detail.description}</aside>;
}

export default function App() {
  const [text, setText] = useState("");
  const deferredText = useDeferredValue(text);           // lag-behind value for the list
  const isStale = text !== deferredText;

  const [selectedId, setSelectedId] = useState(null);
  const [isSelecting, startTransition] = useTransition(); // transition for detail

  function handleSelect(id) {
    startTransition(() => setSelectedId(id)); // keep old detail visible while loading
  }

  return (
    <main>
      <input
        value={text}
        onChange={(e) => setText(e.target.value)} // urgent; never in a transition
        placeholder="Search products..."
      />

      <div style={{ display: "flex", gap: 24 }}>
        <div style={{ opacity: isStale ? 0.5 : 1, transition: "opacity 0.2s 0.15s" }}>
          <ResultList
            query={deferredText}
            onSelect={handleSelect}
            selectedId={selectedId}
          />
        </div>

        <div style={{ opacity: isSelecting ? 0.6 : 1 }}>
          <Suspense fallback={<p>Loading details...</p>}>
            {selectedId !== null ? <Detail id={selectedId} /> : <p>Select an item</p>}
          </Suspense>
        </div>
      </div>
    </main>
  );
}
```

What happens:

- Typing: the input updates instantly; the list dims slightly (after a short delay) and updates when React has finished filtering the deferred value.
- Clicking an item: `selectedId` changes in a transition. The old detail panel stays visible and dims until the new detail resolves, instead of flashing the `Loading details...` fallback. The fallback appears only for the first selection.
- `handleSelect` is a new function per render; `ResultList` receives a changing `onSelect` and so re-renders on urgent updates. Wrapping `handleSelect` in `useCallback` (or relying on the React Compiler) restores the benefit of `memo`:

```jsx
const handleSelect = useCallback((id) => {
  startTransition(() => setSelectedId(id));
}, []); // startTransition and setSelectedId are stable
```

---

## Quick Cheat Sheet

```jsx
const [isPending, startTransition] = useTransition();
startTransition(() => setState(next));      // low priority update

const deferred = useDeferredValue(value);   // lags behind value
const deferred2 = useDeferredValue(value, initialValue); // React 19: initial render value

import { startTransition } from "react"; // no isPending; usable anywhere
```

| Topic | Remember |
| --- | --- |
| Concurrent rendering | Interruptible, abandonable rendering; commits remain atomic |
| Entry point | `createRoot` (React 18+) |
| Urgent updates | Typing, clicking, hovering; keep synchronous |
| Transition updates | Results, navigation, heavy views; interruptible |
| `useTransition` | Wraps a state update; gives `isPending` |
| `startTransition` import | Same without `isPending` |
| `useDeferredValue` | Wraps a value; the deferred copy lags |
| Pending check for deferred | `value !== deferredValue` |
| Needs `memo`? | Yes, the slow child must skip rendering on unchanged props |
| Controlled input in a transition | Never |
| Suspense | Transitions keep already-shown content instead of showing fallbacks |
| New boundaries | May still show a fallback |
| Async functions | React 19 supports async transitions; wrap updates after `await` in another `startTransition` |
| Pass to deferred | Primitives or stable references only |
| Debounce vs transition | Debounce reduces calls; transition reduces blocking |
| Not a speedup | Same total CPU work; better responsiveness |
| `isPending` UI | Dim old content, spinner with a short CSS delay |
| `useSyncExternalStore` | Updates cannot be transitions |

---

## Practice Questions

**1. What is concurrent rendering, and does it use multiple threads?**

<details>
<summary>Answer</summary>

Concurrent rendering lets React pause, resume, or abandon an in-progress render to handle more urgent updates first. It runs on the single main JavaScript thread using cooperative scheduling (yielding to the browser between units of work). It is not multithreading, and the final commit to the DOM is still atomic.

</details>

**2. Why should typing into a text input never be wrapped in `startTransition`?**

<details>
<summary>Answer</summary>

Controlled inputs must update synchronously. If the value update is low priority, the displayed text lags behind keystrokes and the caret can jump. Keep the input state urgent and put only the derived, expensive state in the transition.

</details>

**3. What do `isPending` and `startTransition` do in `const [isPending, startTransition] = useTransition()`?**

<details>
<summary>Answer</summary>

`startTransition(fn)` runs `fn` immediately and marks the state updates made synchronously inside as low-priority, interruptible transitions. `isPending` is a boolean that is `true` while that transition is in progress, useful for showing pending UI such as dimming content or a spinner.

</details>

**4. Why does the heavy child need to be wrapped in `memo` when you use `useDeferredValue`?**

<details>
<summary>Answer</summary>

During the urgent render, `deferredValue` still holds the old value. If the child is not memoized, it re-renders anyway (as a child of a re-rendered parent), doing the expensive work for no reason. With `memo`, its props are unchanged during the urgent render, so it is skipped, and only the background render with the new deferred value does the heavy work.

</details>

**5. How do you detect that a deferred value is stale?**

<details>
<summary>Answer</summary>

Compare the original value with the deferred one: `const isStale = value !== deferredValue;`. It is true while React is still working on the background render and false after it commits.

</details>

**6. When would you choose `useDeferredValue` over `useTransition`?**

<details>
<summary>Answer</summary>

When you do not control the state update, for example, the value arrives as a prop from a parent or from a third-party hook, so you cannot wrap its setter in `startTransition`. `useDeferredValue` only needs the value. When you own the event handler and setter, `useTransition` (which also gives `isPending`) is usually more direct.

</details>

**7. How does a transition interact with an existing visible Suspense boundary?**

<details>
<summary>Answer</summary>

If the transition's render suspends a boundary that is already showing content, React does not replace that content with the fallback. It keeps the old UI on screen (with `isPending` true) until the new content is ready. Newly mounted boundaries can still show their fallbacks.

</details>

**8. Is debouncing the same as using `useDeferredValue`? When might you use both?**

<details>
<summary>Answer</summary>

No. Debounce waits for a fixed period of inactivity and reduces how often work or network requests happen. `useDeferredValue` runs the update immediately at lower priority and adapts to device speed, but does not reduce the number of requests. Combine them by debouncing the value that triggers requests and deferring the heavy rendering that depends on it.

</details>

**9. In React 19, what changes about the callback you pass to `startTransition`, and what caveat remains?**

<details>
<summary>Answer</summary>

It may be an async function; `isPending` stays true for the entire async operation, which underpins Actions. The caveat is that state updates made after an `await` are not automatically tracked as part of the transition, so they should be wrapped in another `startTransition` call.

</details>

**10. Why can `useDeferredValue({ query })` cause problems, and how do you fix it?**

<details>
<summary>Answer</summary>

The object literal is a new reference on every render, so React always sees the deferred value as different and keeps scheduling background re-renders. Defer the primitive instead (`useDeferredValue(query)`) and build any needed object from it, memoizing if necessary.

</details>
