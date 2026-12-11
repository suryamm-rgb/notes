# React `useReducer` Hook

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Is useReducer](#1-what-is-usereducer)
2. [The Reducer Pattern](#2-the-reducer-pattern)
3. [Actions and Dispatch](#3-actions-and-dispatch)
4. [Your First useReducer Component](#4-your-first-usereducer-component)
5. [Initial State and Lazy Init](#5-initial-state-and-lazy-init)
6. [Immutability in Reducers](#6-immutability-in-reducers)
7. [Updating Nested and Array State](#7-updating-nested-and-array-state)
8. [useReducer vs useState](#8-usereducer-vs-usestate)
9. [Modeling Complex State](#9-modeling-complex-state)
10. [Async Work and Side Effects](#10-async-work-and-side-effects)
11. [useReducer with Context](#11-usereducer-with-context)
12. [Reducer Rules and Strict Mode](#12-reducer-rules-and-strict-mode)
13. [Testing Reducers](#13-testing-reducers)
14. [TypeScript Typing](#14-typescript-typing)
15. [Common Mistakes and Best Practices](#15-common-mistakes-and-best-practices)
16. [Quick Cheat Sheet](#quick-cheat-sheet)
17. [Practice Questions](#practice-questions)

---

## 1. What Is useReducer

`useReducer` is a hook for managing state through a **reducer function**: a pure function that takes the current state and an action, and returns the next state.

```jsx
import { useReducer } from "react";

const [state, dispatch] = useReducer(reducer, initialState);
```

- `state`: the current state.
- `dispatch`: a function you call with an **action** to request a state change.
- `reducer(state, action)`: pure function that computes the next state.
- `initialState`: the starting state.

The idea: instead of scattering many `setState` calls across event handlers, you **describe what happened** (`dispatch({ type: "added" })`) and keep **all the logic for how state changes** in one place (the reducer).

```
 event handler -- dispatch(action) --> reducer(state, action) --> new state --> re-render
```

The name comes from `Array.prototype.reduce`: you "reduce" a list of actions into a single state.

```js
const actions = [{ type: "inc" }, { type: "inc" }, { type: "dec" }];
const final = actions.reduce(reducer, { count: 0 }); // { count: 1 }
```

---

## 2. The Reducer Pattern

A reducer has this shape:

```js
function reducer(state, action) {
  switch (action.type) {
    case "increment":
      return { ...state, count: state.count + 1 };
    case "decrement":
      return { ...state, count: state.count - 1 };
    case "reset":
      return { ...state, count: 0 };
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}
```

### Characteristics

1. **Pure**: same `(state, action)` always returns the same result. No API calls, timers, random numbers, `Date.now()`, or DOM access.
2. **No mutation**: never modify `state` or `action`; return a **new** object when something changes.
3. **Always returns state**: every branch must return a value (the unchanged state, if the action does not apply).
4. **Single source of truth**: all transitions live in one function, making behavior predictable.

### Returning the same state

If the reducer returns the **same reference** (`Object.is` equal), React skips re-rendering children and effects:

```js
case "set_name":
  if (state.name === action.name) return state; // nothing changes, no re-render
  return { ...state, name: action.name };
```

### Switch vs lookup table vs if/else

Style is a choice. The common convention is `switch`, with a block scope per case when declaring variables:

```js
case "added": {
  const todo = { id: action.id, text: action.text, done: false };
  return [...state, todo];
}
```

Alternative (handler map):

```js
const handlers = {
  increment: (s) => ({ ...s, count: s.count + 1 }),
  add: (s, a) => ({ ...s, count: s.count + a.amount }),
};

function reducer(state, action) {
  const handler = handlers[action.type];
  if (!handler) throw new Error(`Unknown action: ${action.type}`);
  return handler(state, action);
}
```

---

## 3. Actions and Dispatch

### What is an action

An action is a plain object describing **what happened** (not what to do). By convention it has a `type` string and optional extra data (the "payload").

```js
dispatch({ type: "added", text: "Buy milk" });
dispatch({ type: "toggled", id: 3 });
dispatch({ type: "deleted", id: 3 });
```

### Naming actions

| Style | Example | Notes |
|---|---|---|
| Event-style (past tense) | `"todo_added"`, `"form_submitted"` | Recommended: describes the user interaction, not the implementation |
| Command-style | `"ADD_TODO"`, `"SET_NAME"` | Common in Redux codebases, works fine |
| Too generic | `"SET_STATE"` | Defeats the purpose of reducers |

Prefer describing the **event** and let the reducer decide the consequences. One user event may touch several state fields; a single action can update them all atomically:

```js
case "form_reset":
  return initialState; // one action, many fields
```

### Action creators and constants (optional)

```js
const ADD = "added";

const addTodo = (text) => ({ type: ADD, id: crypto.randomUUID(), text });

dispatch(addTodo("Learn useReducer"));
```

> Generate IDs and timestamps **before** dispatching (in the handler or action creator), not inside the reducer, so the reducer stays pure.

### dispatch behavior

- `dispatch` has a **stable identity** across renders. It is safe to omit from dependency arrays (the linter knows).
- It does not return anything and does not change `state` in the current render. The new state is visible on the **next render**.

```jsx
function handleClick() {
  dispatch({ type: "increment" });
  console.log(state.count); // still the OLD value (state is a snapshot for this render)
}
```

- Multiple dispatches in one event are **batched** into one re-render, and are applied in order:

```jsx
function handleClick() {
  dispatch({ type: "increment" });
  dispatch({ type: "increment" });
  dispatch({ type: "increment" });
  // one render, count increased by 3
}
```

Each action is processed with the result of the previous, unlike `setCount(count + 1)` repeated (which would only add 1 because `count` is the same snapshot).

---

## 4. Your First useReducer Component

```jsx
import { useReducer } from "react";

const initialState = { count: 0, step: 1 };

function reducer(state, action) {
  switch (action.type) {
    case "incremented":
      return { ...state, count: state.count + state.step };
    case "decremented":
      return { ...state, count: state.count - state.step };
    case "step_changed":
      return { ...state, step: action.step };
    case "reset":
      return initialState;
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

export default function Counter() {
  const [state, dispatch] = useReducer(reducer, initialState);

  return (
    <div>
      <p>Count: {state.count}</p>

      <label>
        Step:
        <input
          type="number"
          value={state.step}
          onChange={(e) => dispatch({ type: "step_changed", step: Number(e.target.value) })}
        />
      </label>

      <button onClick={() => dispatch({ type: "decremented" })}>-</button>
      <button onClick={() => dispatch({ type: "incremented" })}>+</button>
      <button onClick={() => dispatch({ type: "reset" })}>Reset</button>
    </div>
  );
}
```

### Walk-through

1. First render: `state = initialState` = `{ count: 0, step: 1 }`.
2. User clicks "+": handler calls `dispatch({ type: "incremented" })`.
3. React calls `reducer(currentState, action)` and gets `{ count: 1, step: 1 }`.
4. React re-renders `Counter` with the new `state`.

Note `reducer` and `initialState` are defined **outside** the component, so they are not recreated every render.

---

## 5. Initial State and Lazy Init

### Plain initial state

```jsx
const [state, dispatch] = useReducer(reducer, { count: 0 });
```

`initialState` is used only on the first render.

### Lazy initialization with the third argument

```jsx
function init(initialCount) {
  // can compute from props, read localStorage, etc.
  return { count: initialCount, history: [] };
}

function Counter({ initialCount }) {
  const [state, dispatch] = useReducer(reducer, initialCount, init);
  // first render state = init(initialCount)
}
```

Why use `init`:

- Avoid running expensive work on every render (it is called once).
- Reuse `init` to **reset** the state:

```jsx
function reducer(state, action) {
  switch (action.type) {
    case "reset":
      return init(action.payload); // reuse the same logic
    // ...
  }
}

<button onClick={() => dispatch({ type: "reset", payload: initialCount })}>Reset</button>
```

### Reading storage lazily

```jsx
function init() {
  try {
    const saved = localStorage.getItem("todos");
    return saved ? JSON.parse(saved) : [];
  } catch {
    return [];
  }
}

const [todos, dispatch] = useReducer(todosReducer, undefined, init);
// passing `undefined` as the 2nd argument when init takes none
```

### Careful: a call vs a reference

```jsx
useReducer(reducer, createInitialState(username));     // runs EVERY render (result is ignored after the first)
useReducer(reducer, username, createInitialState);     // runs once
```

### Persist state with an effect

```jsx
useEffect(() => {
  localStorage.setItem("todos", JSON.stringify(todos));
}, [todos]);
```

Persisting is a side effect (synchronizing with an external system), so it belongs in an effect, never in the reducer.

---

## 6. Immutability in Reducers

React decides whether state changed with `Object.is`. If you mutate the old object and return it, React sees the same reference and **skips the update**.

```js
// BUG: mutation
function reducer(state, action) {
  switch (action.type) {
    case "incremented":
      state.count++;           // mutates the existing state object
      return state;            // same reference -> React bails out, UI does not update
  }
}

// CORRECT
function reducer(state, action) {
  switch (action.type) {
    case "incremented":
      return { ...state, count: state.count + 1 };
  }
}
```

Also, in Strict Mode (development) React calls reducers **twice** with the same inputs. A mutating reducer would apply the change twice, producing visible bugs (counts going up by 2), which is how Strict Mode helps you detect impurity.

### Immutable update cheat table

| Task | Mutating (avoid) | Immutable (use) |
|---|---|---|
| Add to array | `push`, `unshift`, `splice` | `[...arr, item]`, `[item, ...arr]`, `arr.toSpliced(...)` (ES2023) |
| Remove from array | `splice`, `pop`, `shift` | `arr.filter(...)`, `arr.toSpliced(i, 1)` |
| Replace item | `arr[i] = x` | `arr.map(...)`, `arr.with(i, x)` (ES2023) |
| Sort / reverse | `arr.sort()`, `arr.reverse()` | `[...arr].sort()`, `arr.toSorted()`, `arr.toReversed()` |
| Update object field | `obj.a = 1` | `{ ...obj, a: 1 }` |
| Delete object key | `delete obj.a` | `const { a, ...rest } = obj` |

### Immer for deep updates

[Immer](https://immerjs.github.io/immer/) lets you write "mutating" code that produces immutable results. The `use-immer` package provides `useImmerReducer`:

```jsx
import { useImmerReducer } from "use-immer";

function reducer(draft, action) {
  switch (action.type) {
    case "toggled": {
      const todo = draft.find((t) => t.id === action.id);
      todo.done = !todo.done;   // safe: operates on a draft
      break;                    // no return needed
    }
    case "added":
      draft.push({ id: action.id, text: action.text, done: false });
      break;
  }
}

const [todos, dispatch] = useImmerReducer(reducer, []);
```

---

## 7. Updating Nested and Array State

### Nested object

```js
const initial = {
  user: { name: "Ada", address: { city: "London", zip: "N1" } },
  settings: { theme: "light" },
};

function reducer(state, action) {
  switch (action.type) {
    case "city_changed":
      return {
        ...state,
        user: {
          ...state.user,
          address: { ...state.user.address, city: action.city },
        },
      };
    case "theme_changed":
      return { ...state, settings: { ...state.settings, theme: action.theme } };
    default:
      return state;
  }
}
```

Deep spreading gets verbose; normalize state or use Immer when nesting becomes painful.

### Array of objects (todos)

```js
function todosReducer(todos, action) {
  switch (action.type) {
    case "added":
      return [...todos, { id: action.id, text: action.text, done: false }];

    case "toggled":
      return todos.map((t) => (t.id === action.id ? { ...t, done: !t.done } : t));

    case "edited":
      return todos.map((t) => (t.id === action.id ? { ...t, text: action.text } : t));

    case "deleted":
      return todos.filter((t) => t.id !== action.id);

    case "moved_up": {
      const i = todos.findIndex((t) => t.id === action.id);
      if (i <= 0) return todos;
      const next = [...todos];
      [next[i - 1], next[i]] = [next[i], next[i - 1]];
      return next;
    }

    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}
```

### Normalized shape (by id)

Instead of nested arrays, store entities in a map plus an order list. Updates become O(1) and shallow:

```js
const initial = {
  byId: {
    a1: { id: "a1", text: "Write notes", done: false },
    b2: { id: "b2", text: "Review", done: true },
  },
  order: ["a1", "b2"],
};

function reducer(state, action) {
  switch (action.type) {
    case "added":
      return {
        byId: { ...state.byId, [action.id]: { id: action.id, text: action.text, done: false } },
        order: [...state.order, action.id],
      };
    case "toggled": {
      const todo = state.byId[action.id];
      return { ...state, byId: { ...state.byId, [action.id]: { ...todo, done: !todo.done } } };
    }
    case "deleted": {
      const { [action.id]: _removed, ...byId } = state.byId;
      return { byId, order: state.order.filter((id) => id !== action.id) };
    }
    default:
      return state;
  }
}
```

---

## 8. useReducer vs useState

`useState` is built on the same ideas; `useReducer` is the more structured sibling. Either can express anything the other can.

| Aspect | `useState` | `useReducer` |
|---|---|---|
| Code size for simple state | Less | More boilerplate |
| Many handlers touching the same state | Logic scattered across handlers | Logic centralized in the reducer |
| Related fields changing together | Several `setX` calls (risk inconsistent intermediate states) | One action, one atomic transition |
| Next state depends on previous | Updater function `setX(x => ...)` | Natural (reducer receives previous) |
| Testing logic | Need to render a component or hook | Test the pure function directly |
| Debugging | Log in each setter | Log every action in one place |
| Passing updates to deep children | Pass several setters | Pass one stable `dispatch` |
| Invalid states | Easy to create | Easier to prevent (transitions are explicit) |

### Same feature written both ways

```jsx
// useState
function FormState() {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [submitting, setSubmitting] = useState(false);
  const [error, setError] = useState(null);

  async function handleSubmit() {
    setSubmitting(true);
    setError(null);
    try {
      await save({ name, email });
      setName("");
      setEmail("");
    } catch (e) {
      setError(e.message);
    } finally {
      setSubmitting(false);
    }
  }
}

// useReducer
const initial = { name: "", email: "", status: "idle", error: null };

function reducer(state, action) {
  switch (action.type) {
    case "field_changed":
      return { ...state, [action.field]: action.value };
    case "submit_started":
      return { ...state, status: "submitting", error: null };
    case "submit_succeeded":
      return { ...initial, status: "success" };
    case "submit_failed":
      return { ...state, status: "error", error: action.error };
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}
```

### Guidance

- Start with `useState`. Move to `useReducer` when you notice: many state variables changing together, update logic duplicated across handlers, hard-to-follow bug-prone transitions, or the need to unit test logic in isolation.
- Mixing is normal: a component can use both (`useReducer` for the form, `useState` for a modal toggle).
- `useReducer` does not magically make performance better; its strength is organization and predictability. One performance perk: stable `dispatch` identity avoids needing `useCallback` for handlers passed down.

---

## 9. Modeling Complex State

### 9.1 Status as a state machine instead of booleans

```js
// Boolean soup: impossible combinations are possible
{ isLoading: true, isError: true, data: [...] }

// Explicit status
{ status: "idle" | "loading" | "success" | "error", data, error }
```

```jsx
const initial = { status: "idle", data: null, error: null };

function fetchReducer(state, action) {
  switch (state.status) {
    case "idle":
      if (action.type === "fetch") return { status: "loading", data: null, error: null };
      return state;
    case "loading":
      if (action.type === "resolve") return { status: "success", data: action.data, error: null };
      if (action.type === "reject") return { status: "error", data: null, error: action.error };
      return state;
    case "success":
    case "error":
      if (action.type === "fetch") return { status: "loading", data: null, error: null };
      return state; // ignore unexpected actions in this state
    default:
      return state;
  }
}
```

Switching on the **current status first** makes illegal transitions impossible.

### 9.2 Data fetching hook with reducer

```jsx
function useFetch(url) {
  const [state, dispatch] = useReducer(fetchReducer, initial);

  useEffect(() => {
    if (!url) return;
    const controller = new AbortController();
    dispatch({ type: "fetch" });

    fetch(url, { signal: controller.signal })
      .then((res) => {
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        return res.json();
      })
      .then((data) => dispatch({ type: "resolve", data }))
      .catch((error) => {
        if (error.name !== "AbortError") dispatch({ type: "reject", error: error.message });
      });

    return () => controller.abort();
  }, [url]); // dispatch is stable: not needed in deps

  return state;
}
```

### 9.3 Multi-step form (wizard)

```jsx
const initial = {
  step: 0,
  values: { name: "", email: "", plan: "free" },
  errors: {},
};

function wizardReducer(state, action) {
  switch (action.type) {
    case "field_changed":
      return {
        ...state,
        values: { ...state.values, [action.field]: action.value },
        errors: { ...state.errors, [action.field]: undefined },
      };
    case "next": {
      const errors = validate(state.step, state.values);
      if (Object.keys(errors).length) return { ...state, errors };
      return { ...state, step: Math.min(state.step + 1, 2), errors: {} };
    }
    case "back":
      return { ...state, step: Math.max(state.step - 1, 0) };
    case "reset":
      return initial;
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

function validate(step, v) {
  const errors = {};
  if (step === 0 && !v.name.trim()) errors.name = "Name is required";
  if (step === 1 && !/^\S+@\S+\.\S+$/.test(v.email)) errors.email = "Invalid email";
  return errors;
}
```

All validation rules live with the transitions: no scattered `if`s in components.

### 9.4 Undo and redo (history)

```jsx
const initial = { past: [], present: { text: "" }, future: [] };

function historyReducer(state, action) {
  const { past, present, future } = state;
  switch (action.type) {
    case "edit":
      return { past: [...past, present], present: { text: action.text }, future: [] };
    case "undo":
      if (past.length === 0) return state;
      return {
        past: past.slice(0, -1),
        present: past[past.length - 1],
        future: [present, ...future],
      };
    case "redo":
      if (future.length === 0) return state;
      return {
        past: [...past, present],
        present: future[0],
        future: future.slice(1),
      };
    default:
      return state;
  }
}
```

### 9.5 Shopping cart

```js
function cartReducer(cart, action) {
  switch (action.type) {
    case "item_added": {
      const existing = cart.find((i) => i.id === action.item.id);
      if (existing) {
        return cart.map((i) => (i.id === existing.id ? { ...i, qty: i.qty + 1 } : i));
      }
      return [...cart, { ...action.item, qty: 1 }];
    }
    case "qty_set":
      return action.qty <= 0
        ? cart.filter((i) => i.id !== action.id)
        : cart.map((i) => (i.id === action.id ? { ...i, qty: action.qty } : i));
    case "cleared":
      return [];
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

// Derived values are computed, not stored
const total = cart.reduce((sum, i) => sum + i.price * i.qty, 0);
```

Derive what you can (totals, counts, filtered lists) instead of storing it, to prevent inconsistency.

---

## 10. Async Work and Side Effects

Reducers must be pure, so **async logic lives outside**. Common approaches:

### 10.1 In event handlers: dispatch before, after

```jsx
async function handleSave() {
  dispatch({ type: "save_started" });
  try {
    const saved = await api.save(state.draft);
    dispatch({ type: "save_succeeded", saved });
  } catch (e) {
    dispatch({ type: "save_failed", error: e.message });
  }
}
```

### 10.2 In effects, reacting to state

```jsx
useEffect(() => {
  if (state.status !== "submitting") return;
  const controller = new AbortController();
  api.submit(state.values, controller.signal)
    .then(() => dispatch({ type: "submit_succeeded" }))
    .catch((e) => e.name !== "AbortError" && dispatch({ type: "submit_failed", error: e.message }));
  return () => controller.abort();
}, [state.status, state.values]);
```

### 10.3 Wrapping dispatch ("thunk-like" helper)

```jsx
function useThunkReducer(reducer, initial) {
  const [state, dispatch] = useReducer(reducer, initial);
  const stateRef = useRef(state);
  stateRef.current = state; // acceptable here for a helper: used only inside callbacks

  const thunkDispatch = useCallback((action) => {
    if (typeof action === "function") {
      return action(dispatch, () => stateRef.current);
    }
    return dispatch(action);
  }, []);

  return [state, thunkDispatch];
}

// usage
dispatch(async (dispatch, getState) => {
  dispatch({ type: "loading" });
  const data = await fetchSomething(getState().query);
  dispatch({ type: "loaded", data });
});
```

(Writing a ref during render is normally discouraged; here it's a pragmatic pattern. For production use consider a library such as `use-reducer-async` or Redux Toolkit.)

### Rules

- Never call `fetch`, `setTimeout`, `localStorage`, `console.log` (for logic), `Math.random()`, or `Date.now()` in a reducer.
- Put IDs, timestamps and random values **in the action** when dispatching.

```jsx
dispatch({ type: "added", id: crypto.randomUUID(), createdAt: Date.now(), text });
```

---

## 11. useReducer with Context

Passing `state` and `dispatch` through many levels is exactly the situation context helps with. Because `dispatch` is stable, it pairs nicely.

### Pattern: two contexts (state and dispatch)

```jsx
// tasks-context.jsx
import { createContext, useContext, useReducer } from "react";

const TasksContext = createContext(null);
const TasksDispatchContext = createContext(null);

const initialTasks = [
  { id: 0, text: "Philosopher's Path", done: true },
  { id: 1, text: "Visit the temple", done: false },
];

function tasksReducer(tasks, action) {
  switch (action.type) {
    case "added":
      return [...tasks, { id: action.id, text: action.text, done: false }];
    case "changed":
      return tasks.map((t) => (t.id === action.task.id ? action.task : t));
    case "deleted":
      return tasks.filter((t) => t.id !== action.id);
    default:
      throw new Error("Unknown action: " + action.type);
  }
}

export function TasksProvider({ children }) {
  const [tasks, dispatch] = useReducer(tasksReducer, initialTasks);

  return (
    <TasksContext.Provider value={tasks}>
      <TasksDispatchContext.Provider value={dispatch}>
        {children}
      </TasksDispatchContext.Provider>
    </TasksContext.Provider>
  );
}

export function useTasks() {
  const tasks = useContext(TasksContext);
  if (tasks === null) throw new Error("useTasks must be used within TasksProvider");
  return tasks;
}

export function useTasksDispatch() {
  const dispatch = useContext(TasksDispatchContext);
  if (dispatch === null) throw new Error("useTasksDispatch must be used within TasksProvider");
  return dispatch;
}
```

```jsx
// App.jsx
import { TasksProvider } from "./tasks-context";

export default function App() {
  return (
    <TasksProvider>
      <h1>Day off in Kyoto</h1>
      <AddTask />
      <TaskList />
    </TasksProvider>
  );
}

// AddTask.jsx
let nextId = 3;
function AddTask() {
  const [text, setText] = useState("");
  const dispatch = useTasksDispatch(); // no re-render on task list changes

  return (
    <>
      <input value={text} onChange={(e) => setText(e.target.value)} />
      <button
        onClick={() => {
          dispatch({ type: "added", id: nextId++, text });
          setText("");
        }}
      >
        Add
      </button>
    </>
  );
}

// TaskList.jsx
function TaskList() {
  const tasks = useTasks();
  return (
    <ul>
      {tasks.map((task) => (
        <li key={task.id}><Task task={task} /></li>
      ))}
    </ul>
  );
}

function Task({ task }) {
  const dispatch = useTasksDispatch();
  return (
    <label>
      <input
        type="checkbox"
        checked={task.done}
        onChange={(e) => dispatch({ type: "changed", task: { ...task, done: e.target.checked } })}
      />
      {task.text}
      <button onClick={() => dispatch({ type: "deleted", id: task.id })}>Delete</button>
    </label>
  );
}
```

### Why this scales

- Components deep in the tree dispatch actions without receiving callbacks as props.
- Only components reading `TasksContext` re-render on state changes.
- The reducer is a single, testable unit; the Provider and hooks are a stable public API.

### Caveats

Every consumer of the state context re-renders on any state change (no selectors). If many components read different slices of a large, frequently-updated state, split contexts or use a store library (Zustand, Redux Toolkit).

---

## 12. Reducer Rules and Strict Mode

### Reducers must be pure

React may call a reducer more than once for the same action:

- In development with Strict Mode, to expose impurities.
- During rendering when React computes eagerly or re-renders (the update queue is replayed during render).
- In concurrent rendering when a render is discarded and restarted.

Therefore never put side effects in a reducer.

```js
// Wrong: impure
function reducer(state, action) {
  console.log("saving");            // side effect (just noise here, but typical of the problem)
  localStorage.setItem("s", "x");   // side effect
  return { ...state, id: Math.random() }; // non-deterministic
}
```

### Bailout

If the new state is identical (`Object.is`) to the current one, React skips rendering children and firing effects. React may still call the component function once more before bailing out; it will not go deeper in the tree.

### Dispatch during render

Do not call `dispatch` while rendering (except the specific "adjust state during render with a guard" pattern, which is for the same component). Dispatch from event handlers and effects.

### Updates are queued, not immediate

```jsx
dispatch({ type: "increment" });
console.log(state);  // old state
```

If you need the result immediately, compute it:

```jsx
const next = reducer(state, action);
dispatch(action);
doSomethingWith(next);
```

---

## 13. Testing Reducers

A big advantage: reducers are pure functions, so tests need **no rendering**.

```js
// todos-reducer.js
export function todosReducer(todos, action) { /* ... */ }
```

```js
// todos-reducer.test.js (Vitest or Jest)
import { describe, it, expect } from "vitest";
import { todosReducer } from "./todos-reducer";

describe("todosReducer", () => {
  it("adds a todo", () => {
    const result = todosReducer([], { type: "added", id: 1, text: "Test" });
    expect(result).toEqual([{ id: 1, text: "Test", done: false }]);
  });

  it("toggles a todo without mutating the input", () => {
    const state = Object.freeze([Object.freeze({ id: 1, text: "A", done: false })]);
    const result = todosReducer(state, { type: "toggled", id: 1 });

    expect(result[0].done).toBe(true);
    expect(state[0].done).toBe(false); // original unchanged
    expect(result).not.toBe(state);    // new reference
  });

  it("returns the same state for unknown ids", () => {
    const state = [{ id: 1, text: "A", done: false }];
    expect(todosReducer(state, { type: "deleted", id: 99 })).toEqual(state);
  });

  it("throws on unknown actions", () => {
    expect(() => todosReducer([], { type: "nope" })).toThrow("Unknown action");
  });
});
```

Tips:

- Use `Object.freeze` (deeply, or via a helper) to catch accidental mutation: mutating a frozen object throws in strict mode.
- Test sequences of actions with `reduce`:

```js
it("handles a sequence", () => {
  const actions = [
    { type: "added", id: 1, text: "A" },
    { type: "added", id: 2, text: "B" },
    { type: "toggled", id: 1 },
    { type: "deleted", id: 2 },
  ];
  const final = actions.reduce(todosReducer, []);
  expect(final).toEqual([{ id: 1, text: "A", done: true }]);
});
```

- Test illegal transitions in state machines (for example `resolve` while `idle` should be ignored).
- For components, test behavior with Testing Library (click, assert text); you generally do not need to test that `dispatch` was called.

```jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

test("adds a task via the UI", async () => {
  render(<TasksProvider><App /></TasksProvider>);
  await userEvent.type(screen.getByRole("textbox"), "Buy milk");
  await userEvent.click(screen.getByRole("button", { name: "Add" }));
  expect(screen.getByText("Buy milk")).toBeInTheDocument();
});
```

---

## 14. TypeScript Typing

Use a **discriminated union** for actions so each `case` narrows the payload type.

```ts
type Todo = { id: number; text: string; done: boolean };

type State = { todos: Todo[]; filter: "all" | "active" | "done" };

type Action =
  | { type: "added"; id: number; text: string }
  | { type: "toggled"; id: number }
  | { type: "deleted"; id: number }
  | { type: "filter_changed"; filter: State["filter"] };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case "added":
      return { ...state, todos: [...state.todos, { id: action.id, text: action.text, done: false }] };
    case "toggled":
      return {
        ...state,
        todos: state.todos.map((t) => (t.id === action.id ? { ...t, done: !t.done } : t)),
      };
    case "deleted":
      return { ...state, todos: state.todos.filter((t) => t.id !== action.id) };
    case "filter_changed":
      return { ...state, filter: action.filter };
    default: {
      // Exhaustiveness check: compile error if a case is missing
      const _exhaustive: never = action;
      return state;
    }
  }
}

const [state, dispatch] = useReducer(reducer, { todos: [], filter: "all" });
// dispatch: React.Dispatch<Action>

dispatch({ type: "toggled", id: 1 });    // OK
// dispatch({ type: "toggled" });        // Error: missing id
// dispatch({ type: "unknown" });        // Error
```

Typing contexts:

```tsx
const TodosContext = createContext<State | null>(null);
const TodosDispatchContext = createContext<React.Dispatch<Action> | null>(null);
```

---

## 15. Common Mistakes and Best Practices

### Common mistakes

| Mistake | Why it is a problem | Fix |
|---|---|---|
| Mutating state in the reducer | No re-render, double-apply in Strict Mode | Return new objects/arrays |
| Forgetting `return state` in default or a case | Returns `undefined`, state is lost | Always return; throw in `default` |
| Missing `break`/`return` causing fall-through | Wrong transitions | Return in each case |
| Side effects (fetch, storage, random, Date) in the reducer | Impure; runs more than once | Do it in handlers/effects, pass results via actions |
| Reading `state` right after `dispatch` | Stale snapshot | Use the computed next state or an effect |
| Calling `useReducer(reducer, init())` | `init()` runs every render | `useReducer(reducer, arg, init)` |
| Defining the reducer inside the component with closures over props | Recreated each render; can read props, which is allowed but hides inputs | Define outside; pass props in actions |
| One giant action `SET_STATE` | No benefit over `useState` | Name events, put logic in reducer |
| Storing derived data | Gets out of sync | Compute during render |
| Dispatching during render | Infinite loops/warnings | Dispatch in handlers/effects |

### Reducers may read props (but be careful)

The reducer is called during render, so it **can** close over props. It still must stay pure:

```jsx
function Counter({ step }) {
  const [count, dispatch] = useReducer((c, action) => {
    if (action === "inc") return c + step; // reads the step from props
    return c;
  }, 0);
}
```

Prefer passing the value in the action when it matters, to keep the reducer a stand-alone, testable unit.

### Best practices

- Define reducer and initial state **outside** the component (or in a separate file).
- Model state as a **single object or array** with explicit shapes; use a `status` field instead of multiple booleans.
- Name actions after **events** ("form_submitted"), not setters ("SET_LOADING").
- Throw on unknown action types to catch typos early.
- Keep reducers small; extract helper functions for complex branches (`toggleTodo(todos, id)`).
- Keep one reducer per **domain** (cart, auth, form). Compose several reducers by combining them in a root reducer or by using separate `useReducer` calls.
- Derive values during render; do not store them.
- Write unit tests for reducers, particularly state machines and edge cases.

### Combining reducers manually

```js
function rootReducer(state, action) {
  return {
    cart: cartReducer(state.cart, action),
    ui: uiReducer(state.ui, action),
  };
}
```

Each slice reducer ignores actions it does not know and returns its slice unchanged.

---

## Quick Cheat Sheet

```text
SIGNATURE
  const [state, dispatch] = useReducer(reducer, initialArg, init?)

REDUCER
  (state, action) => nextState         pure, no mutation, always returns state
  switch (action.type) { ... default: throw new Error(...) }

ACTIONS
  { type: "event_name", ...payload }   describe WHAT happened
  generate ids/dates BEFORE dispatching

DISPATCH
  stable identity (omit from deps)
  state updates on next render; multiple dispatches are batched and applied in order

INIT
  useReducer(reducer, arg, init)       init(arg) runs once (lazy)
  do not call init() yourself in the argument

IMMUTABILITY
  objects: { ...state, field }       arrays: map / filter / [...arr, x] / toSorted
  deep updates: spread chain, normalize, or Immer (useImmerReducer)
  same reference returned -> React bails out

CHOOSE
  few independent values           -> useState
  related fields, many transitions -> useReducer
  share across tree                -> useReducer + two contexts (state, dispatch)

TEST
  call reducer directly: expect(reducer(state, action)).toEqual(next)
  freeze inputs to catch mutation; replay action sequences with reduce
```

---

## Practice Questions

**1. What are the two values returned by `useReducer` and what does each do?**

<details>
<summary>Answer</summary>

`state` (the current state for this render) and `dispatch` (a function that sends an action to the reducer to request a state change). `dispatch` has a stable identity.

</details>

**2. What properties must a reducer have?**

<details>
<summary>Answer</summary>

It must be pure (same inputs give the same output, no side effects), must not mutate its arguments, and must return the next state for every action (returning the same state if nothing changes). It typically throws for unknown action types.

</details>

**3. Why does this reducer fail to update the UI?**

```js
case "added":
  state.items.push(action.item);
  return state;
```

<details>
<summary>Answer</summary>

It mutates the existing state and returns the same reference. React compares with `Object.is`, sees no change, and bails out. Strict Mode would also run it twice, pushing duplicates. Fix: `return { ...state, items: [...state.items, action.item] };`.

</details>

**4. What is the difference between `useReducer(reducer, createState(x))` and `useReducer(reducer, x, createState)`?**

<details>
<summary>Answer</summary>

The first calls `createState(x)` on every render (the result is ignored after the first render, wasting work). The second passes `createState` as the lazy initializer, which React calls once, only for the initial state.

</details>

**5. After `dispatch({ type: "increment" })`, `console.log(state.count)` prints the old value. Why?**

<details>
<summary>Answer</summary>

State is a snapshot for the current render. `dispatch` queues the action; React re-renders afterwards with the new state. Use the next-state computation (`reducer(state, action)`) if you need the value immediately, or read it in the next render or an effect.

</details>

**6. Name three situations where `useReducer` is preferable to `useState`.**

<details>
<summary>Answer</summary>

(1) Several related state fields that change together in one transition. (2) The same update logic is repeated across many handlers and should be centralized. (3) The next state depends on complex rules or the previous state, or you want to unit test the logic in isolation. Also: passing a single stable `dispatch` down instead of many setters.

</details>

**7. Where should an API call go when using `useReducer`?**

<details>
<summary>Answer</summary>

Outside the reducer: in event handlers (dispatch `started`, await the call, dispatch `succeeded` or `failed`) or in an effect that reacts to state (with cleanup for cancellation). The reducer only computes the next state from actions.

</details>

**8. Why combine `useReducer` with two contexts instead of one?**

<details>
<summary>Answer</summary>

`dispatch` is stable while `state` changes. If both are in one context value, components that only dispatch will re-render on every state change. Separate state and dispatch contexts let dispatch-only components skip those re-renders, and consumers get hooks like `useTasks()` and `useTasksDispatch()`.

</details>

**9. How would you test a reducer, and how do you detect accidental mutation?**

<details>
<summary>Answer</summary>

Import the reducer and call it directly with a state and an action, asserting on the returned value with no component rendering. Freeze the input state with `Object.freeze` (or compare it with a clone after the call) so mutation throws or shows up; replay action sequences with `actions.reduce(reducer, initial)`.

</details>

**10. How do you model a fetch with `useReducer` so impossible states cannot happen?**

<details>
<summary>Answer</summary>

Use a single `status` field (`idle | loading | success | error`) instead of separate booleans, and switch on the current status first in the reducer so only valid transitions are handled (for example `resolve` is accepted only while `loading`). Store `data` and `error` alongside, resetting them on each transition.

</details>
