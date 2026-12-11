# React `useEffect` Hook

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Is an Effect](#1-what-is-an-effect)
2. [Render vs Commit](#2-render-vs-commit)
3. [Basic Syntax and Execution Timing](#3-basic-syntax-and-execution-timing)
4. [The Dependency Array](#4-the-dependency-array)
5. [Cleanup Functions](#5-cleanup-functions)
6. [Common Effect Use Cases](#6-common-effect-use-cases)
7. [Fetching Data in Effects](#7-fetching-data-in-effects)
8. [Race Conditions and AbortController](#8-race-conditions-and-abortcontroller)
9. [Stale Closures and Dependency Pitfalls](#9-stale-closures-and-dependency-pitfalls)
10. [Strict Mode Double Run](#10-strict-mode-double-run)
11. [You Might Not Need an Effect](#11-you-might-not-need-an-effect)
12. [useLayoutEffect and useInsertionEffect](#12-uselayouteffect-and-useinsertioneffect)
13. [useEffectEvent](#13-useeffectevent)
14. [Debugging and Best Practices](#14-debugging-and-best-practices)
15. [Quick Cheat Sheet](#quick-cheat-sheet)
16. [Practice Questions](#practice-questions)

---

## 1. What Is an Effect

A React component should be a **pure function of its props and state**: given the same inputs, it returns the same JSX. Rendering must not have side effects such as network calls, subscriptions, timers or manual DOM changes.

But real apps need to talk to things outside React:

- Fetch data from a server
- Subscribe to a WebSocket or browser event
- Start a timer
- Update `document.title`
- Control a non-React widget (a map, a video player, a chart library)

`useEffect` is the hook for **synchronizing a component with an external system**.

```jsx
import { useEffect, useState } from "react";

function Title() {
  const [count, setCount] = useState(0);

  // Synchronize the browser tab title with React state.
  useEffect(() => {
    document.title = `Clicked ${count} times`;
  }, [count]);

  return <button onClick={() => setCount(count + 1)}>Click ({count})</button>;
}
```

The right mental model:

> An effect does not mean "run this on mount" or "run this when X changes".
> An effect means "keep this external thing **in sync** with the current props and state."

### Effects vs event handlers

| | Event handler | Effect |
|---|---|---|
| Triggered by | A specific user action (click, submit) | Rendering itself (the component appeared or its values changed) |
| Question it answers | "What should happen when the user does X?" | "What must stay synchronized while this component is on screen?" |
| Example | Send a form POST on submit | Connect to a chat room while the chat screen is visible |

If code runs because of a user action, put it in the handler, not in an effect.

---

## 2. Render vs Commit

Understanding when effects run requires knowing the phases React goes through.

### The three phases

1. **Trigger**: something schedules a render (initial mount, `setState`, parent re-render, context change).
2. **Render**: React calls your component function to compute the JSX. This phase is pure, can be paused, repeated or thrown away (concurrent rendering).
3. **Commit**: React applies the minimal DOM changes, then runs layout effects, lets the browser paint, and finally runs passive effects (`useEffect`).

```
 trigger -> render (call component) -> commit (update DOM) -> browser paints -> useEffect runs
                 pure, no DOM             DOM mutated          user sees UI      side effects
```

### Key consequences

```jsx
function Demo() {
  console.log("1. render");              // runs during render (can run more than once)

  useEffect(() => {
    console.log("3. effect");            // runs after commit and paint
    return () => console.log("4. cleanup of previous effect");
  });

  return <p ref={(el) => el && console.log("2. DOM ref attached")}>Hi</p>;
}
// Mount order: 1. render -> 2. DOM ref attached -> 3. effect
```

- The effect function **does not run during render**. It runs after React has updated the DOM.
- Effects see the props and state **from the render that created them** (they close over those values).
- `useEffect` is **deferred**: the browser usually paints first, so the user sees the UI before the effect runs. This keeps the page responsive.
- Exception: if the render was caused by a discrete user event (like a click), React may flush effects synchronously before the next event so state stays consistent.

### Each render has its own effect

Every render produces its own props, state, event handlers and effects. React compares the dependency array of the new render with the previous one to decide whether the new effect should run.

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    // `count` here is the value from the render that scheduled this effect.
    const id = setTimeout(() => console.log("count was", count), 3000);
    return () => clearTimeout(id);
  }, [count]);

  return <button onClick={() => setCount((c) => c + 1)}>{count}</button>;
}
```

---

## 3. Basic Syntax and Execution Timing

```jsx
useEffect(setup, dependencies?)
```

- `setup`: a function containing the effect logic. It may return a **cleanup function**.
- `dependencies` (optional): an array of reactive values the setup uses.

### Three forms

```jsx
// 1. No dependency array: runs after EVERY render
useEffect(() => {
  console.log("after every render");
});

// 2. Empty array: runs after the first render only (setup on mount, cleanup on unmount)
useEffect(() => {
  console.log("mount only");
  return () => console.log("unmount");
}, []);

// 3. With dependencies: runs after first render and whenever a dependency changes
useEffect(() => {
  console.log("roomId changed:", roomId);
}, [roomId]);
```

### Timeline for a component with deps `[roomId]`

| Event | What React does |
|---|---|
| Mount | Run setup with `roomId = "a"` |
| Re-render, `roomId` still `"a"` | Nothing |
| Re-render, `roomId = "b"` | Run cleanup (closing over `"a"`), then run setup with `"b"` |
| Unmount | Run cleanup (closing over `"b"`) |

### The effect callback cannot be `async`

```jsx
// WRONG: an async function returns a Promise, not a cleanup function
useEffect(async () => {
  const data = await fetchData();
}, []);

// RIGHT: define an async function inside and call it
useEffect(() => {
  async function load() {
    const data = await fetchData();
    setData(data);
  }
  load();
}, []);
```

---

## 4. The Dependency Array

### Rule: the array describes what the effect reads

Dependencies are **not a choice**. Every reactive value used inside the effect (props, state, variables or functions declared in the component body) must be listed. You do not "pick" them; the code determines them.

```jsx
function ChatRoom({ roomId, serverUrl }) {
  const [muted, setMuted] = useState(false);

  useEffect(() => {
    const connection = createConnection(serverUrl, roomId);
    connection.connect();
    return () => connection.disconnect();
  }, [serverUrl, roomId]); // both are read inside, so both are listed
  // `muted` is not read, so it is not a dependency.
}
```

### What counts as reactive

| Reactive (must be a dep) | Not reactive (omit) |
|---|---|
| Props | Imports and module-level constants |
| State | `setState` functions (stable identity) |
| Context values | `dispatch` from `useReducer` (stable) |
| Variables/functions declared inside the component | Refs' `.current` container (the ref object itself is stable) |
| Values derived from the above | Values from outside React (`window.innerWidth`, mutable globals) |

### Comparison uses `Object.is`

React compares each dependency with its previous value using `Object.is`.

```jsx
function Bad({ id }) {
  const options = { id };            // NEW object every render

  useEffect(() => {
    fetchStuff(options);
  }, [options]);                     // effect re-runs after EVERY render
}

function Good({ id }) {
  useEffect(() => {
    const options = { id };          // created inside the effect
    fetchStuff(options);
  }, [id]);                          // primitive dependency, stable comparison
}
```

Ways to avoid unstable dependencies:

1. Move object/function creation **inside** the effect.
2. Depend on primitives (`id`) instead of the object (`options`).
3. Move constants **outside** the component.
4. Memoize with `useMemo` / `useCallback` when the value must be shared (see the hooks notes on memoization).

### Never lie to the linter

```jsx
useEffect(() => {
  doSomething(count);
  // eslint-disable-next-line react-hooks/exhaustive-deps   <-- do not do this
}, []);
```

Suppressing the rule creates **stale closures** (the effect keeps using an old `count`). Instead, change the code so the dependency is not needed (updater functions, `useReducer`, moving logic into the effect, `useEffectEvent`).

### Removing dependencies the right way

```jsx
// Problem: the interval effect depends on `count`, so it restarts every second
useEffect(() => {
  const id = setInterval(() => setCount(count + 1), 1000);
  return () => clearInterval(id);
}, [count]);

// Fix: use an updater function, so `count` is not read in the effect
useEffect(() => {
  const id = setInterval(() => setCount((c) => c + 1), 1000);
  return () => clearInterval(id);
}, []); // valid: nothing reactive is read
```

### Objects and arrays as deps

```jsx
// Parent passes a new array literal each render: effect re-runs every time
<Child ids={[1, 2, 3]} />

// Stabilize at the source
const IDS = [1, 2, 3];              // module constant
<Child ids={IDS} />

// Or derive a primitive
const key = ids.join(",");
useEffect(() => { /* ... */ }, [key]);
```

---

## 5. Cleanup Functions

If the setup returns a function, React calls it:

- **Before re-running the effect** because dependencies changed (cleanup with the old values).
- **When the component unmounts**.

```jsx
useEffect(() => {
  const connection = createConnection(serverUrl, roomId);
  connection.connect();                  // setup

  return () => {
    connection.disconnect();             // cleanup: mirror of setup
  };
}, [serverUrl, roomId]);
```

### Cleanup is the mirror of setup

| Setup | Cleanup |
|---|---|
| `addEventListener` | `removeEventListener` |
| `setTimeout` / `setInterval` | `clearTimeout` / `clearInterval` |
| `socket.connect()` | `socket.disconnect()` |
| `observer.observe(el)` | `observer.disconnect()` |
| `subscribe(cb)` | `unsubscribe()` |
| Start a fetch | Abort the fetch or ignore its result |
| `map.addLayer(...)` | `map.removeLayer(...)` |

### Event listener example

```jsx
function WindowWidth() {
  const [width, setWidth] = useState(window.innerWidth);

  useEffect(() => {
    function handleResize() {
      setWidth(window.innerWidth);
    }
    window.addEventListener("resize", handleResize);
    return () => window.removeEventListener("resize", handleResize);
  }, []);

  return <p>Window width: {width}px</p>;
}
```

### Order of cleanup and setup

When deps change:

```
render N   -> effect setup (values from render N)
render N+1 -> cleanup (values from render N) -> setup (values from render N+1)
unmount    -> cleanup (values from render N+1)
```

The cleanup runs with the values **captured by the effect that is being cleaned up**, not the latest ones. That is exactly what you want: it undoes what that specific setup did.

### Timers example

```jsx
function Clock() {
  const [time, setTime] = useState(() => new Date());

  useEffect(() => {
    const id = setInterval(() => setTime(new Date()), 1000);
    return () => clearInterval(id); // without this the interval leaks after unmount
  }, []);

  return <time>{time.toLocaleTimeString()}</time>;
}
```

### Not every effect needs cleanup

An effect that only sets `document.title` is idempotent; there is nothing to undo (although you may restore the old title if you want).

```jsx
useEffect(() => {
  const previous = document.title;
  document.title = title;
  return () => {
    document.title = previous; // optional polish
  };
}, [title]);
```

---

## 6. Common Effect Use Cases

### 6.1 Subscribing to an external store

```jsx
useEffect(() => {
  const unsubscribe = store.subscribe(() => setSnapshot(store.getSnapshot()));
  return unsubscribe;
}, []);
```

For this exact case React provides `useSyncExternalStore`, which is safer (no tearing with concurrent rendering). Prefer it for subscribing to external data.

### 6.2 Connecting to a non-React widget

```jsx
import { useEffect, useRef } from "react";
import L from "leaflet";

function Map({ lat, lng, zoom }) {
  const containerRef = useRef(null);
  const mapRef = useRef(null);

  // Create the map once.
  useEffect(() => {
    mapRef.current = L.map(containerRef.current);
    return () => {
      mapRef.current.remove();
      mapRef.current = null;
    };
  }, []);

  // Keep the map view in sync with props.
  useEffect(() => {
    mapRef.current.setView([lat, lng], zoom);
  }, [lat, lng, zoom]);

  return <div ref={containerRef} style={{ height: 300 }} />;
}
```

Splitting into two effects is intentional: **one effect per independent synchronization process**.

### 6.3 Logging analytics on display

```jsx
useEffect(() => {
  logVisit(url); // "page was shown" is caused by displaying, not by a click
}, [url]);
```

### 6.4 Keyboard shortcuts

```jsx
useEffect(() => {
  function onKeyDown(e) {
    if (e.key === "Escape") onClose();
  }
  document.addEventListener("keydown", onKeyDown);
  return () => document.removeEventListener("keydown", onKeyDown);
}, [onClose]);
```

If `onClose` changes every render this resubscribes every render; see `useEffectEvent` in section 13 for the clean fix.

### 6.5 Controlling a dialog or media element

```jsx
function Modal({ isOpen, children }) {
  const dialogRef = useRef(null);

  useEffect(() => {
    const dialog = dialogRef.current;
    if (isOpen) {
      dialog.showModal();
    } else {
      dialog.close();
    }
  }, [isOpen]);

  return <dialog ref={dialogRef}>{children}</dialog>;
}
```

### 6.6 Using IntersectionObserver

```jsx
function LazyImage({ src, alt }) {
  const ref = useRef(null);
  const [visible, setVisible] = useState(false);

  useEffect(() => {
    const el = ref.current;
    const observer = new IntersectionObserver(([entry]) => {
      if (entry.isIntersecting) {
        setVisible(true);
        observer.disconnect();
      }
    });
    observer.observe(el);
    return () => observer.disconnect();
  }, []);

  return <img ref={ref} src={visible ? src : undefined} alt={alt} />;
}
```

---

## 7. Fetching Data in Effects

Fetching in an effect works, but you must handle loading, errors, cancellation and race conditions yourself.

### Naive version (has a bug)

```jsx
function User({ userId }) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then((res) => res.json())
      .then(setUser);
  }, [userId]);

  return <h1>{user?.name}</h1>;
}
```

Problems: no loading state, no error handling, and an old response may overwrite a newer one.

### Complete version with status

```jsx
function User({ userId }) {
  const [state, setState] = useState({ status: "loading", user: null, error: null });

  useEffect(() => {
    const controller = new AbortController();
    setState({ status: "loading", user: null, error: null });

    async function load() {
      try {
        const res = await fetch(`/api/users/${userId}`, { signal: controller.signal });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const user = await res.json();
        setState({ status: "success", user, error: null });
      } catch (error) {
        if (error.name === "AbortError") return; // expected on cleanup, not a failure
        setState({ status: "error", user: null, error });
      }
    }

    load();
    return () => controller.abort(); // cancel when userId changes or on unmount
  }, [userId]);

  if (state.status === "loading") return <p>Loading...</p>;
  if (state.status === "error") return <p>Error: {state.error.message}</p>;
  return <h1>{state.user.name}</h1>;
}
```

### Extract into a custom hook

```jsx
function useFetch(url) {
  const [state, setState] = useState({ status: "loading", data: null, error: null });

  useEffect(() => {
    const controller = new AbortController();
    setState({ status: "loading", data: null, error: null });

    fetch(url, { signal: controller.signal })
      .then((res) => {
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        return res.json();
      })
      .then((data) => setState({ status: "success", data, error: null }))
      .catch((error) => {
        if (error.name !== "AbortError") {
          setState({ status: "error", data: null, error });
        }
      });

    return () => controller.abort();
  }, [url]);

  return state;
}

// Usage
const { status, data, error } = useFetch(`/api/users/${id}`);
```

### Drawbacks of effect-based fetching

- Requests start only **after** the component renders and commits: "fetch waterfalls" when nested components each fetch.
- No caching: navigating back refetches.
- No deduplication of identical requests.
- Nothing is fetched on the server, so server-rendered HTML lacks data.
- Lots of boilerplate (loading, error, abort, retry).

Production alternatives: a data library (TanStack Query, SWR), framework data loaders (Next.js, Remix, React Router), or in React 19 the `use` hook with Suspense and a cached promise.

```jsx
// React 19 style: read a promise created outside render (e.g., in a loader or a Server Component)
import { use, Suspense } from "react";

function Profile({ userPromise }) {
  const user = use(userPromise); // suspends until resolved
  return <h1>{user.name}</h1>;
}

<Suspense fallback={<p>Loading...</p>}>
  <Profile userPromise={fetchUser(id)} />
</Suspense>;
```

(Create the promise in a stable place such as a cache or route loader, not freshly inside a client component's render.)

---

## 8. Race Conditions and AbortController

### The problem

```
User picks id=1  -> request A starts (slow, 3s)
User picks id=2  -> request B starts (fast, 0.5s)
B returns -> UI shows user 2
A returns -> UI shows user 1  <-- WRONG, stale response wins
```

Responses can return in a different order than requests were sent.

### Fix 1: an `ignore` flag

```jsx
useEffect(() => {
  let ignore = false;

  async function load() {
    const res = await fetch(`/api/users/${userId}`);
    const data = await res.json();
    if (!ignore) {
      setUser(data); // only the latest effect is allowed to set state
    }
  }
  load();

  return () => {
    ignore = true; // runs when userId changes or on unmount
  };
}, [userId]);
```

Each effect run has its own `ignore` variable. When `userId` changes, cleanup sets the previous run's flag to `true`, so its late response is discarded.

### Fix 2: `AbortController` (also cancels the network work)

```jsx
useEffect(() => {
  const controller = new AbortController();

  fetch(`/api/search?q=${encodeURIComponent(query)}`, { signal: controller.signal })
    .then((r) => r.json())
    .then(setResults)
    .catch((e) => {
      if (e.name !== "AbortError") setError(e);
    });

  return () => controller.abort();
}, [query]);
```

Aborting saves bandwidth and prevents stale updates. The `AbortError` is expected; ignore it.

### Fix 3: debounce for typing

```jsx
function Search() {
  const [text, setText] = useState("");
  const [debounced, setDebounced] = useState(text);

  useEffect(() => {
    const id = setTimeout(() => setDebounced(text), 300);
    return () => clearTimeout(id); // typing again cancels the pending update
  }, [text]);

  useEffect(() => {
    if (!debounced) return;
    const controller = new AbortController();
    fetch(`/api/search?q=${debounced}`, { signal: controller.signal })
      .then((r) => r.json())
      .then(setResults)
      .catch(() => {});
    return () => controller.abort();
  }, [debounced]);

  return <input value={text} onChange={(e) => setText(e.target.value)} />;
}
```

### Setting state after unmount

In React 18+ there is no warning for "state update on an unmounted component", and the update is simply ignored. Still, cleanup is important for correctness (stale data) and resource use (open requests).

### Comparing approaches

| Technique | Prevents stale state | Cancels network | Notes |
|---|---|---|---|
| `ignore` flag | Yes | No | Works with any promise |
| `AbortController` | Yes | Yes | Needs API that accepts a signal |
| Debounce | Reduces requests | No | Combine with one of the above |
| Data library | Yes | Yes | Also caches and dedupes |

---

## 9. Stale Closures and Dependency Pitfalls

An effect closes over the values of its render. If dependencies are wrong, it keeps using old values.

```jsx
function Bad() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      console.log(count); // always logs 0: closure captured the first render's count
    }, 1000);
    return () => clearInterval(id);
  }, []); // missing dependency: count
}
```

### Fix options

```jsx
// Option A: include the dependency (effect restarts whenever count changes)
useEffect(() => {
  const id = setInterval(() => console.log(count), 1000);
  return () => clearInterval(id);
}, [count]);

// Option B: keep the latest value in a ref when you only need to READ it
const countRef = useRef(count);
useEffect(() => {
  countRef.current = count;
});
useEffect(() => {
  const id = setInterval(() => console.log(countRef.current), 1000);
  return () => clearInterval(id);
}, []);

// Option C: updater function when you are SETTING state from previous state
setCount((c) => c + 1);
```

### Infinite loops

```jsx
// Infinite loop: sets state on every run, which re-renders, which re-runs the effect
useEffect(() => {
  setCount(count + 1);
}); // no deps

// Infinite loop through object dependency
const [data, setData] = useState({});
useEffect(() => {
  setData({ ...data, loaded: true }); // new object each time, and data is a dep
}, [data]);
```

Fixes: add a guard, use an updater function, or derive the value during render instead of storing it.

### Functions as dependencies

```jsx
function Page({ query }) {
  // Re-created every render
  function load() {
    return fetch(`/api?q=${query}`);
  }

  useEffect(() => {
    load();
  }, [load]); // runs every render
}

// Better: move the function inside the effect
useEffect(() => {
  function load() {
    return fetch(`/api?q=${query}`);
  }
  load();
}, [query]);
```

---

## 10. Strict Mode Double Run

In development, `<StrictMode>` intentionally stresses your components and effects:

- Components render **twice** (to find impure rendering).
- Effects run an extra **setup, cleanup, setup** cycle on mount (to find missing cleanup).

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

```jsx
function Demo() {
  useEffect(() => {
    console.log("setup");
    return () => console.log("cleanup");
  }, []);
}
// Dev + StrictMode on mount:  setup -> cleanup -> setup
// Production:                 setup
```

### Why does it exist

Future React features (Offscreen / Activity, fast refresh, reusable state) may unmount and remount parts of the UI while keeping state. An effect must therefore be **resilient to being stopped and restarted**. If it is not, you have a bug that the double-run reveals.

### Typical bugs it exposes

```jsx
// Bug: the listener is never removed, so two listeners exist after the double run
useEffect(() => {
  window.addEventListener("scroll", onScroll);
}, []);

// Fix
useEffect(() => {
  window.addEventListener("scroll", onScroll);
  return () => window.removeEventListener("scroll", onScroll);
}, []);
```

```jsx
// Bug: connection opened twice
useEffect(() => {
  const connection = createConnection();
  connection.connect();
}, []);

// Fix: cleanup closes it
useEffect(() => {
  const connection = createConnection();
  connection.connect();
  return () => connection.disconnect();
}, []);
```

### Things people do the wrong way

- Using a ref flag such as `didInit` to skip the second run. This hides bugs and breaks in real remount scenarios.
- Disabling Strict Mode. Do not; fix the effect.

### What about things that should happen only once?

| Need | Where it belongs |
|---|---|
| App-level initialization (analytics SDK, auth check) | Module scope (outside components), or guarded with a module-level variable |
| One-time action caused by user | Event handler |
| Purchase / mutation / POST | Event handler, never an effect |
| Logging a visit | Effect is fine: a duplicate dev log is harmless (and production runs once) |

```jsx
// Runs once per page load, not per mount
if (typeof window !== "undefined") {
  checkAuthToken();
  loadFromLocalStorage();
}
```

### Fetching in dev appears to run twice

With Strict Mode you will see two requests in the Network tab in development. That is expected. With a correct cleanup (`AbortController`) the first request is canceled and only the second is used. Production sends one.

---

## 11. You Might Not Need an Effect

Many effects are unnecessary and cause extra renders, flicker and bugs. Before writing one, ask: "Is this synchronizing with an external system?" If not, there is probably a better way.

### 11.1 Derived state: compute during render

```jsx
// Unnecessary effect and extra render
const [firstName, setFirstName] = useState("Ada");
const [lastName, setLastName] = useState("Lovelace");
const [fullName, setFullName] = useState("");

useEffect(() => {
  setFullName(`${firstName} ${lastName}`);
}, [firstName, lastName]);

// Just calculate it
const fullName = `${firstName} ${lastName}`;
```

### 11.2 Expensive calculations: `useMemo`

```jsx
// Not an effect
const visibleTodos = useMemo(() => getFilteredTodos(todos, filter), [todos, filter]);
```

### 11.3 Reset state when a prop changes: use `key`

```jsx
// Effect that resets state: renders once with stale state, then again
useEffect(() => {
  setComment("");
}, [userId]);

// Give the component a key: React creates a fresh instance (fresh state) per user
<Profile userId={userId} key={userId} />
```

### 11.4 Adjust some state when a prop changes

Prefer restructuring so you do not need it. If you must, set state **during render** with a guard (a documented pattern), rather than in an effect.

```jsx
function List({ items }) {
  const [selectedId, setSelectedId] = useState(null);

  // Better: derive. Store the ID, compute the object.
  const selection = items.find((i) => i.id === selectedId) ?? null;
  // ...
}
```

### 11.5 Event-specific logic belongs in handlers

```jsx
// Effect reacting to state set by a click: runs on mount too, can double fire
useEffect(() => {
  if (product.isInCart) showNotification(`Added ${product.name}`);
}, [product]);

// Do it where the event happens
function handleBuyClick() {
  addToCart(product);
  showNotification(`Added ${product.name}`);
}
```

```jsx
// POST on form submit: handler, not effect
function handleSubmit(e) {
  e.preventDefault();
  post("/api/register", { name, email });
}
```

### 11.6 Chains of effects

```jsx
// Chain: each effect sets state to trigger the next, causing many renders
useEffect(() => { if (card?.gold) setGoldCount((c) => c + 1); }, [card]);
useEffect(() => { if (goldCount > 3) { setRound((r) => r + 1); setGoldCount(0); } }, [goldCount]);

// Calculate what you can during render and do the rest in the event handler
const isGameOver = round > 5;
function handlePlaceCard(nextCard) {
  setCard(nextCard);
  // compute all next values here and set them together (batched into one render)
}
```

### 11.7 Notify parent about changes

```jsx
// Effect to inform parent: extra render pass, parent updates later
useEffect(() => {
  onChange(isOn);
}, [isOn, onChange]);

// Update both in the same event
function updateToggle(nextIsOn) {
  setIsOn(nextIsOn);
  onChange(nextIsOn);
}
// Or make the child controlled and lift state up.
```

### 11.8 Pass data to the parent

Data flows down. If a child fetches data the parent needs, move the fetching to the parent and pass the result down.

### 11.9 Subscribing to an external store

Use `useSyncExternalStore`:

```jsx
import { useSyncExternalStore } from "react";

function useOnlineStatus() {
  return useSyncExternalStore(
    (callback) => {
      window.addEventListener("online", callback);
      window.addEventListener("offline", callback);
      return () => {
        window.removeEventListener("online", callback);
        window.removeEventListener("offline", callback);
      };
    },
    () => navigator.onLine, // client snapshot
    () => true              // server snapshot
  );
}
```

### 11.10 Initialization that runs once per app load

Do it at module scope or in the entry point, not in an effect.

### Decision guide

| Situation | Do this |
|---|---|
| Value computed from props/state | Calculate in render |
| Expensive calculation | `useMemo` |
| Reset all state on prop change | `key` |
| Response to user action | Event handler |
| Subscribe to external store | `useSyncExternalStore` |
| Fetch data | Framework loader, data library, or `use` + Suspense; effect with cleanup as last resort |
| Synchronize with a non-React system | `useEffect` |

---

## 12. useLayoutEffect and useInsertionEffect

### `useLayoutEffect`

Same signature as `useEffect`, but it runs **synchronously after DOM mutations and before the browser paints**.

```jsx
import { useLayoutEffect, useRef, useState } from "react";

function Tooltip({ children, targetRect }) {
  const ref = useRef(null);
  const [height, setHeight] = useState(0);

  useLayoutEffect(() => {
    // Measure before paint, then re-render before the user sees anything.
    setHeight(ref.current.getBoundingClientRect().height);
  }, [children]);

  const top = targetRect ? targetRect.top - height : 0;
  return (
    <div ref={ref} style={{ position: "absolute", top }}>
      {children}
    </div>
  );
}
```

Use it when you must **measure the DOM and adjust layout without a visible flicker** (tooltips, popovers, scroll restoration). Because it blocks painting, keep it fast and use it rarely.

| | `useEffect` | `useLayoutEffect` |
|---|---|---|
| Runs | After paint | Before paint (blocks it) |
| Typical use | Almost everything | Measure and position DOM |
| Server rendering | No warning (does not run) | Warns in older React; avoid in SSR-only paths |

### `useInsertionEffect`

Runs before React makes DOM changes. Meant for CSS-in-JS library authors to inject `<style>` rules. Application code should not use it.

---

## 13. useEffectEvent

Sometimes an effect needs to read the **latest** props/state but should **not re-run** when they change. That is the problem `useEffectEvent` solves.

> Note: `useEffectEvent` was introduced in React 19.2. Check your installed React version; it is part of the stable release from 19.2 onward. In older versions it is unavailable (and users imitate it with a ref).

### The problem

```jsx
function ChatRoom({ roomId, theme }) {
  useEffect(() => {
    const connection = createConnection(roomId);
    connection.on("connected", () => {
      showNotification("Connected!", theme); // reads theme
    });
    connection.connect();
    return () => connection.disconnect();
  }, [roomId, theme]); // theme in deps: changing the theme reconnects to the chat!
}
```

Changing `theme` should not reconnect. Connecting is a reaction to `roomId` (reactive logic); showing a notification with the current theme is an event (non-reactive logic).

### The solution

```jsx
import { useEffect, useEffectEvent } from "react";

function ChatRoom({ roomId, theme }) {
  // Always sees the latest `theme`. Not reactive: excluded from dependencies.
  const onConnected = useEffectEvent(() => {
    showNotification("Connected!", theme);
  });

  useEffect(() => {
    const connection = createConnection(roomId);
    connection.on("connected", () => onConnected());
    connection.connect();
    return () => connection.disconnect();
  }, [roomId]); // only roomId: no reconnect when theme changes
}
```

### Rules

- Declare it in the same component (or custom hook) as the effect that uses it.
- Call it **only from inside effects** (or other effect events). Do not call it during render and do not pass it to other components or hooks as a prop or dependency.
- Do not use it to silence the linter for values that actually should trigger re-synchronization. If changing the value should re-run the effect, keep it as a dependency.
- Effect Events are not listed in dependency arrays and are not stable references to hand around.

### Pre-19.2 workaround with a ref

```jsx
function useLatest(value) {
  const ref = useRef(value);
  useEffect(() => {
    ref.current = value; // update after commit
  });
  return ref;
}

function ChatRoom({ roomId, theme }) {
  const themeRef = useLatest(theme);
  useEffect(() => {
    const connection = createConnection(roomId);
    connection.on("connected", () => showNotification("Connected!", themeRef.current));
    connection.connect();
    return () => connection.disconnect();
  }, [roomId, themeRef]);
}
```

### Another example: logging with the cart size

```jsx
function Page({ url }) {
  const { items } = useContext(CartContext);

  const onVisit = useEffectEvent((visitedUrl) => {
    logVisit(visitedUrl, items.length); // latest items, but not a trigger
  });

  useEffect(() => {
    onVisit(url); // logs only when url changes
  }, [url]);
}
```

---

## 14. Debugging and Best Practices

### Debug checklist

1. **Effect runs too often?** Look for unstable dependencies (objects, arrays, functions created in render). Log them and compare with `Object.is`.
2. **Effect does not run?** The dependencies did not change, or the component did not re-render. Remember `ref.current` changes do not trigger renders.
3. **Stale values?** Missing dependency; fix the code, not the linter.
4. **Runs twice in dev?** Strict Mode; verify cleanup is correct.
5. **Memory leak or duplicate listeners?** Missing or wrong cleanup.
6. **Flicker?** The effect sets state that changes layout; consider computing during render or `useLayoutEffect`.

```jsx
// Find which dependency changed
function useWhyDidYouUpdate(name, deps) {
  const prev = useRef(deps);
  useEffect(() => {
    deps.forEach((d, i) => {
      if (!Object.is(d, prev.current[i])) {
        console.log(`[${name}] dep #${i} changed`, prev.current[i], "->", d);
      }
    });
    prev.current = deps;
  });
}
```

### Best practices

- One effect = one synchronization process. Split unrelated logic into separate effects.
- Always write cleanup for anything that subscribes, connects or schedules.
- Write the effect as if it could stop and start at any time.
- Keep the dependency list honest, and enable `eslint-plugin-react-hooks` (`exhaustive-deps`). React Compiler's linter also catches many problems.
- Prefer derived values, event handlers, `key`, `useMemo` and `useSyncExternalStore` before reaching for an effect.
- Move reusable effects into custom hooks (`useOnlineStatus`, `useEventListener`, `useFetch`).
- Treat effects that call `setState` unconditionally with suspicion.

### Custom hook that wraps an effect

```jsx
function useEventListener(target, type, handler) {
  const onEvent = useEffectEvent(handler); // React 19.2+

  useEffect(() => {
    const el = target ?? window;
    el.addEventListener(type, onEvent);
    return () => el.removeEventListener(type, onEvent);
  }, [target, type]);
}

// Usage
useEventListener(window, "resize", () => setWidth(window.innerWidth));
```

---

## Quick Cheat Sheet

```text
SIGNATURE
  useEffect(setup, deps?)       setup may return cleanup

WHEN IT RUNS
  no deps        after every render
  []             after mount; cleanup on unmount
  [a, b]         after mount and whenever a or b changes (Object.is)

ORDER
  render -> commit DOM -> (layout effects) -> paint -> useEffect
  on update: previous cleanup -> new setup

CLEANUP
  undo what setup did: remove listeners, clear timers, disconnect, abort fetches

RULES
  - effect callback is not async; define an async fn inside
  - list every reactive value read inside the effect
  - never suppress exhaustive-deps; restructure instead
  - one effect per synchronization concern
  - Strict Mode dev: setup -> cleanup -> setup (your effect must survive it)

FETCHING
  AbortController or an `ignore` flag to avoid race conditions
  prefer data library / framework loader / use() + Suspense

NOT AN EFFECT
  derived values      -> compute in render
  expensive compute   -> useMemo
  reset on prop change-> key
  user actions        -> event handlers
  external store      -> useSyncExternalStore

RELATED
  useLayoutEffect   measure DOM before paint
  useEffectEvent    non-reactive logic inside effects (React 19.2+)
```

---

## Practice Questions

**1. What is the difference between rendering and committing, and when does `useEffect` run relative to them?**

<details>
<summary>Answer</summary>

Rendering is React calling your component to compute JSX (pure, no side effects). Committing is applying the resulting changes to the DOM. `useEffect` runs after the commit, typically after the browser has painted. Effects never run during render.

</details>

**2. What do the three forms of the dependency array (omitted, `[]`, `[a]`) mean?**

<details>
<summary>Answer</summary>

Omitted: run after every render. `[]`: run after the first render, with cleanup on unmount. `[a]`: run after the first render and again whenever `a` changes (compared with `Object.is`).

</details>

**3. Why is this code wrong, and how do you fix it?**

```jsx
useEffect(async () => {
  const res = await fetch(url);
  setData(await res.json());
}, [url]);
```

<details>
<summary>Answer</summary>

An `async` function returns a Promise, but React expects either nothing or a cleanup function. Define an async function inside the effect and call it (and add `AbortController` or an `ignore` flag for cancellation):

```jsx
useEffect(() => {
  const controller = new AbortController();
  async function load() {
    const res = await fetch(url, { signal: controller.signal });
    setData(await res.json());
  }
  load().catch(() => {});
  return () => controller.abort();
}, [url]);
```

</details>

**4. Explain the race condition in effect-based fetching and two ways to prevent it.**

<details>
<summary>Answer</summary>

When the dependency changes quickly, multiple requests are in flight and an older, slower response can arrive last and overwrite newer data. Prevent it with an `ignore` flag set in the cleanup (only the latest effect may set state) or with `AbortController` to cancel the previous request. Data libraries handle this automatically.

</details>

**5. Why does the effect below run on every render?**

```jsx
function Comp({ id }) {
  const options = { id };
  useEffect(() => { fetchStuff(options); }, [options]);
}
```

<details>
<summary>Answer</summary>

`options` is a new object each render, so `Object.is` sees a changed dependency every time. Create the object inside the effect and depend on `id`, or memoize it.

</details>

**6. What happens to an effect with cleanup under Strict Mode in development, and why?**

<details>
<summary>Answer</summary>

On mount React runs setup, then cleanup, then setup again. This verifies that the effect can be stopped and restarted safely (needed for features that remount components while preserving state). It does not happen in production. The fix for any visible problem is to add or correct the cleanup, not to skip the second run.

</details>

**7. Rewrite this without an effect.**

```jsx
const [fullName, setFullName] = useState("");
useEffect(() => { setFullName(first + " " + last); }, [first, last]);
```

<details>
<summary>Answer</summary>

```jsx
const fullName = first + " " + last;
```

Derived values should be computed during render; storing them in state plus an effect causes an extra render and can show stale values.

</details>

**8. How do you reset a component's state when a prop like `userId` changes without using an effect?**

<details>
<summary>Answer</summary>

Pass the prop as a `key`: `<Profile userId={userId} key={userId} />`. React treats a changed key as a different component instance and creates fresh state.

</details>

**9. When would you choose `useLayoutEffect` over `useEffect`?**

<details>
<summary>Answer</summary>

When you must read layout (e.g., `getBoundingClientRect`) and update state or DOM before the browser paints, to avoid a visible flicker (tooltips, popovers, scroll position adjustments). It blocks painting, so use it sparingly. For everything else use `useEffect`.

</details>

**10. What problem does `useEffectEvent` solve, and what are its restrictions?**

<details>
<summary>Answer</summary>

It lets an effect read the latest props/state in non-reactive logic (such as showing a themed notification) without making them dependencies, so the effect does not re-run needlessly. It is available from React 19.2. Restrictions: call it only inside effects (or other Effect Events), declare it in the same component or hook, do not pass it to other components, and do not use it to hide values that should legitimately re-trigger the effect.

</details>
