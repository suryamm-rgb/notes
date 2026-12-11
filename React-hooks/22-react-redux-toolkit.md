# React Redux Toolkit

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Redux Is and Why It Exists](#1-what-redux-is-and-why-it-exists)
2. [The Core Ideas: Store, Action, Reducer](#2-the-core-ideas-store-action-reducer)
3. [Plain Redux Without Toolkit](#3-plain-redux-without-toolkit)
4. [Installing Redux Toolkit and Creating the Store](#4-installing-redux-toolkit-and-creating-the-store)
5. [Slices with createSlice](#5-slices-with-createslice)
6. [Immutability and Immer](#6-immutability-and-immer)
7. [Using Redux in Components](#7-using-redux-in-components)
8. [Action Payloads and prepare Callbacks](#8-action-payloads-and-prepare-callbacks)
9. [Selectors and Memoization](#9-selectors-and-memoization)
10. [Normalised State with createEntityAdapter](#10-normalised-state-with-createentityadapter)
11. [Async Logic with createAsyncThunk](#11-async-logic-with-createasyncthunk)
12. [Middleware and Listener Middleware](#12-middleware-and-listener-middleware)
13. [RTK Query](#13-rtk-query)
14. [RTK Query Mutations, Tags and Cache Invalidation](#14-rtk-query-mutations-tags-and-cache-invalidation)
15. [Advanced RTK Query Patterns](#15-advanced-rtk-query-patterns)
16. [Redux DevTools](#16-redux-devtools)
17. [TypeScript Setup](#17-typescript-setup)
18. [Project Structure and Best Practices](#18-project-structure-and-best-practices)
19. [Testing Redux Code](#19-testing-redux-code)
20. [When to Use Redux and When Not To](#20-when-to-use-redux-and-when-not-to)
21. [Common Mistakes](#21-common-mistakes)
22. [Quick Cheat Sheet](#quick-cheat-sheet)
23. [Practice Questions](#practice-questions)

---

## 1. What Redux Is and Why It Exists

Redux is a **predictable state container**. All shared application state lives in one object tree inside a single **store**. Components read from the store and describe changes by sending plain objects called **actions**. A pure function called a **reducer** computes the next state.

Why would you want that?

- **One source of truth.** Many distant components need the same data (current user, cart, theme, notifications). Prop drilling gets painful and context can cause wide re-renders.
- **Predictability.** State changes only through actions, so you can log, replay and time-travel them.
- **Debuggability.** The DevTools show every action and the state diff it caused.
- **Testability.** Reducers are pure functions: input state plus action in, new state out.
- **Ecosystem.** Middleware, persistence, RTK Query, devtools.

**Redux Toolkit (RTK)** is the official, recommended way to write Redux. It removes the boilerplate of classic Redux:

| Classic Redux problem | RTK solution |
| --- | --- |
| Verbose store setup | `configureStore` (devtools, thunk, checks included) |
| Action type constants and creators | `createSlice` generates them |
| Manual immutable updates with spreads | Immer lets you write "mutating" code safely |
| Hand-written async flows | `createAsyncThunk` |
| Hand-written data fetching and caching | RTK Query |

Never start a new project with the legacy `createStore`. Use Redux Toolkit.

---

## 2. The Core Ideas: Store, Action, Reducer

The data flow is **one-way**:

```text
        +-----------------------------+
        v                             |
   UI (view) --dispatch(action)--> Store --reducer--> new state
        ^                                              |
        +------------- subscribe / select -------------+
```

1. The UI renders from state.
2. Something happens (click, response). The UI **dispatches** an action.
3. The store runs the **reducer** with the current state and the action.
4. The reducer returns a **new** state object.
5. Subscribers (your components) are notified and re-render if the data they selected changed.

Definitions:

- **State**: a plain JavaScript object or value, for example `{ todos: [], filter: "all" }`.
- **Action**: a plain object with a `type` string and optional `payload`, for example `{ type: "todos/added", payload: { id: 1, text: "Learn" } }`. The convention is `"domain/eventName"`, written in past tense because actions describe **what happened**.
- **Reducer**: `(state, action) => newState`. It must be pure: no API calls, no `Math.random()`, no `Date.now()`, no mutation of the arguments.
- **Dispatch**: `store.dispatch(action)` is the only way to trigger a state change.
- **Selector**: a function that reads a piece of state, `(state) => state.todos`.

Think of Redux like a bank ledger. You never edit the balance directly; you submit a transaction, and a clerk (the reducer) calculates the new balance.

---

## 3. Plain Redux Without Toolkit

Seeing the old way explains what Toolkit automates.

```js
// action creators
const added = (text) => ({ type: "todos/added", payload: text });
const toggled = (id) => ({ type: "todos/toggled", payload: id });

// reducer
function todosReducer(state = [], action) {
  switch (action.type) {
    case "todos/added":
      return [...state, { id: Date.now(), text: action.payload, done: false }];
    case "todos/toggled":
      return state.map((t) => (t.id === action.payload ? { ...t, done: !t.done } : t));
    default:
      return state; // always return the current state for unknown actions
  }
}
```

Problems: lots of ceremony, easy to forget the `default` case, easy to accidentally mutate state, and `Date.now()` inside a reducer breaks purity. Toolkit improves all of this.

---

## 4. Installing Redux Toolkit and Creating the Store

```bash
npm install @reduxjs/toolkit react-redux
```

Create the store:

```js
// app/store.js
import { configureStore } from "@reduxjs/toolkit";
import counterReducer from "../features/counter/counterSlice";
import todosReducer from "../features/todos/todosSlice";

export const store = configureStore({
  reducer: {
    // Each key becomes a slice of the global state: state.counter, state.todos
    counter: counterReducer,
    todos: todosReducer,
  },
});
```

`configureStore` automatically:

- Combines slice reducers (`combineReducers`).
- Adds the **redux-thunk** middleware for async functions.
- Enables **Redux DevTools**.
- Adds development-only checks that throw when you mutate state outside a reducer or put non-serialisable values (functions, class instances, Promises) into state or actions.

Provide the store to the React tree:

```jsx
// main.jsx
import { createRoot } from "react-dom/client";
import { Provider } from "react-redux";
import { store } from "./app/store";
import App from "./App";

createRoot(document.getElementById("root")).render(
  <Provider store={store}>
    <App />
  </Provider>
);
```

Any component inside `<Provider>` can now read state and dispatch actions through hooks.

---

## 5. Slices with createSlice

A **slice** is the reducer logic and actions for one feature of the state. `createSlice` takes a name, an initial state and an object of **case reducers**.

```js
// features/counter/counterSlice.js
import { createSlice } from "@reduxjs/toolkit";

const initialState = {
  value: 0,
};

const counterSlice = createSlice({
  name: "counter", // prefix for generated action types: "counter/increment"
  initialState,
  reducers: {
    increment(state) {
      state.value += 1; // looks like a mutation, but Immer makes it immutable
    },
    decrement(state) {
      state.value -= 1;
    },
    incrementByAmount(state, action) {
      state.value += action.payload;
    },
    reset: () => initialState, // returning a new value replaces the state
  },
});

// Action creators generated from the reducer names
export const { increment, decrement, incrementByAmount, reset } = counterSlice.actions;

// The reducer function for the store
export default counterSlice.reducer;
```

What was generated:

```js
increment();                 // { type: "counter/increment", payload: undefined }
incrementByAmount(5);        // { type: "counter/incrementByAmount", payload: 5 }
increment.type;              // "counter/increment"
increment.match(action);     // type guard: true if action is an increment
```

A slice owns one slice of state. Keep slice files named `xxxSlice.js` and co-locate them with the feature that uses them.

### A more realistic example: todos

```js
// features/todos/todosSlice.js
import { createSlice } from "@reduxjs/toolkit";

const todosSlice = createSlice({
  name: "todos",
  initialState: {
    items: [],
    filter: "all", // "all" | "active" | "done"
  },
  reducers: {
    todoAdded(state, action) {
      state.items.push(action.payload); // push is fine inside Immer
    },
    todoToggled(state, action) {
      const todo = state.items.find((t) => t.id === action.payload);
      if (todo) todo.done = !todo.done;
    },
    todoRemoved(state, action) {
      state.items = state.items.filter((t) => t.id !== action.payload);
    },
    filterChanged(state, action) {
      state.filter = action.payload;
    },
  },
});

export const { todoAdded, todoToggled, todoRemoved, filterChanged } = todosSlice.actions;
export default todosSlice.reducer;
```

Naming tip: name reducers after **what happened** (`todoAdded`), not as setters (`setTodos`). It keeps the action log readable and puts logic in the reducer instead of the component.

### Responding to actions from other slices: extraReducers

A slice can react to actions it did not define (for example, when the user logs out, clear the cart).

```js
import { createSlice } from "@reduxjs/toolkit";
import { loggedOut } from "../auth/authSlice";

const cartSlice = createSlice({
  name: "cart",
  initialState: { items: [] },
  reducers: {},
  extraReducers: (builder) => {
    builder
      .addCase(loggedOut, () => ({ items: [] })) // reset on logout
      .addMatcher(
        (action) => action.type.endsWith("/rejected"),
        (state, action) => {
          // runs for any rejected thunk, useful for generic handling
        }
      );
  },
});
```

The builder callback form is the recommended one and has the best TypeScript support.

---

## 6. Immutability and Immer

Redux needs reducers to return **new** objects rather than modifying old ones. Reasons: change detection becomes a cheap reference comparison (`oldState !== newState`), React knows what to re-render, and DevTools can keep history.

Writing immutable updates by hand is noisy:

```js
// Hand-written immutable update of state.user.profile.address.city
return {
  ...state,
  user: {
    ...state.user,
    profile: {
      ...state.user.profile,
      address: { ...state.user.profile.address, city: "Paris" },
    },
  },
};
```

RTK uses **Immer**. Inside `createSlice` reducers the `state` argument is a **draft**, a proxy that records your changes and produces a new immutable object afterwards.

```js
state.user.profile.address.city = "Paris"; // allowed only inside a createSlice reducer
```

Immer rules:

1. Either **mutate the draft** or **return a new value**, never both in one reducer.
2. Mutating is only safe on the draft. Outside reducers (in components or thunks) the state is frozen in development, so `state.items.push()` throws.
3. Returning `undefined` means "use my mutations". To replace the whole state, return the new value.
4. Do not put drafts in async callbacks; finish synchronously.
5. Need to log a draft? Use `import { current } from "@reduxjs/toolkit"` then `console.log(current(state))`. Printing the raw proxy is unreadable.

```js
// Wrong: both mutates and returns a different value (throws an error)
bad(state) {
  state.count++;
  return { count: 0 };
}
```

Unchanged parts of the tree keep their old references (structural sharing), which is why selectors and `React.memo` work well.

---

## 7. Using Redux in Components

Two hooks cover nearly everything:

- `useSelector(selectorFn)` reads data and subscribes to changes.
- `useDispatch()` returns `dispatch`.

```jsx
import { useDispatch, useSelector } from "react-redux";
import { increment, decrement, incrementByAmount } from "./counterSlice";

export function Counter() {
  const count = useSelector((state) => state.counter.value);
  const dispatch = useDispatch();

  return (
    <div>
      <button onClick={() => dispatch(decrement())}>-</button>
      <span>{count}</span>
      <button onClick={() => dispatch(increment())}>+</button>
      <button onClick={() => dispatch(incrementByAmount(5))}>+5</button>
    </div>
  );
}
```

How `useSelector` re-renders:

- After every dispatched action the selector runs again.
- The component re-renders only if the **returned value is different** by reference (`===`).
- Select the **smallest** piece of state you need.

```jsx
// Good: returns a primitive, re-renders only when it changes
const name = useSelector((s) => s.user.name);

// Bad: returns a brand-new object every time, so it re-renders on EVERY action
const data = useSelector((s) => ({ name: s.user.name, email: s.user.email }));
// Fix: select twice, or use shallowEqual, or write a memoised selector
const name2 = useSelector((s) => s.user.name);
const email = useSelector((s) => s.user.email);
```

```jsx
import { shallowEqual } from "react-redux";
const { name, email } = useSelector(
  (s) => ({ name: s.user.name, email: s.user.email }),
  shallowEqual
);
```

In recent versions of React Redux, a selector that returns a different reference for the same state also logs a dev-mode warning. Treat that warning as a real signal.

### Dispatching with data from a form

```jsx
function AddTodo() {
  const [text, setText] = useState("");
  const dispatch = useDispatch();

  function onSubmit(e) {
    e.preventDefault();
    if (!text.trim()) return;
    dispatch(todoAdded({ id: crypto.randomUUID(), text, done: false }));
    setText("");
  }

  return (
    <form onSubmit={onSubmit}>
      <input value={text} onChange={(e) => setText(e.target.value)} />
      <button>Add</button>
    </form>
  );
}
```

Note that the id is generated **outside** the reducer (in the component) because reducers must be pure. If you want the id generated in the action creation step, use `prepare` (next section).

---

## 8. Action Payloads and prepare Callbacks

Every generated action creator accepts one argument which becomes `payload`. If you need to pass several values or compute things such as ids and timestamps, use a `prepare` callback. It runs **before** the action is created, so impurity is allowed there.

```js
import { createSlice, nanoid } from "@reduxjs/toolkit";

const todosSlice = createSlice({
  name: "todos",
  initialState: [],
  reducers: {
    todoAdded: {
      reducer(state, action) {
        state.push(action.payload);
      },
      prepare(text) {
        return {
          payload: { id: nanoid(), text, done: false, createdAt: Date.now() },
        };
      },
    },
  },
});

// dispatch(todoAdded("Buy milk"))
// action => { type: "todos/todoAdded", payload: { id: "x7F...", text: "Buy milk", ... } }
```

Keep actions **serialisable**. Do not put `Date` objects (use ISO strings or timestamps), `Map`, `Set`, functions, class instances or Promises into actions or state. The serialisability middleware will warn you.

---

## 9. Selectors and Memoization

A **selector** is a function that takes state and returns data. Define selectors next to the slice so components do not depend on the state shape.

```js
// features/todos/todosSlice.js (continued)
export const selectTodos = (state) => state.todos.items;
export const selectFilter = (state) => state.todos.filter;
export const selectTodoById = (state, id) => state.todos.items.find((t) => t.id === id);
```

If the state shape changes later, you only fix selectors, not every component.

### Derived data and createSelector

Selectors that compute new arrays or objects (filtering, sorting, mapping) return a **new reference every call**, causing wasted re-renders. `createSelector` (from Reselect, re-exported by RTK) memoises the result: it recomputes only when its input selectors return different values.

```js
import { createSelector } from "@reduxjs/toolkit";

export const selectVisibleTodos = createSelector(
  [selectTodos, selectFilter], // input selectors
  (todos, filter) => {
    // result function: runs only when todos or filter changed by reference
    switch (filter) {
      case "active":
        return todos.filter((t) => !t.done);
      case "done":
        return todos.filter((t) => t.done);
      default:
        return todos;
    }
  }
);

export const selectStats = createSelector([selectTodos], (todos) => ({
  total: todos.length,
  done: todos.filter((t) => t.done).length,
}));
```

```jsx
const visible = useSelector(selectVisibleTodos); // stable reference until inputs change
```

### Selectors with arguments

A memoised selector built with `createSelector` caches only the **last** call by default. If you call it with different arguments from several components, the cache thrashes. Create one selector instance per component, or pass the argument as an input selector:

```js
const selectTodosByStatus = createSelector(
  [selectTodos, (state, status) => status], // second input selector reads the argument
  (todos, status) => todos.filter((t) => t.done === status)
);

// Component usage with useMemo to get one instance per component if needed
const doneTodos = useSelector((s) => selectTodosByStatus(s, true));
```

Guidelines:

- Simple property access does not need `createSelector`.
- Use it when the selector **derives** something new from state.
- Keep state minimal and compute everything derivable (counts, filtered lists, totals) in selectors, not in the store.

---

## 10. Normalised State with createEntityAdapter

For collections of items with ids, store them as `{ ids: [], entities: {} }` rather than arrays. Lookups by id become O(1) and updates do not require scanning the list. `createEntityAdapter` generates the reducers and selectors for you.

```js
import { createEntityAdapter, createSlice } from "@reduxjs/toolkit";

const usersAdapter = createEntityAdapter({
  // selectId: (user) => user.userId,   // only if the id field is not "id"
  sortComparer: (a, b) => a.name.localeCompare(b.name),
});

const usersSlice = createSlice({
  name: "users",
  initialState: usersAdapter.getInitialState({ status: "idle" }), // add extra fields
  reducers: {
    userAdded: usersAdapter.addOne,
    usersReceived: usersAdapter.setAll,
    userUpdated: usersAdapter.updateOne, // payload: { id, changes: { name: "New" } }
    userRemoved: usersAdapter.removeOne, // payload: id
  },
});

export const { userAdded, usersReceived, userUpdated, userRemoved } = usersSlice.actions;
export default usersSlice.reducer;

// Prebuilt selectors, mapped to the correct slice of state
export const {
  selectAll: selectAllUsers,
  selectById: selectUserById,
  selectIds: selectUserIds,
  selectTotal: selectTotalUsers,
} = usersAdapter.getSelectors((state) => state.users);
```

State shape:

```js
{
  users: {
    status: "idle",
    ids: [3, 1, 2],                       // sorted ids
    entities: { 1: {...}, 2: {...}, 3: {...} }
  }
}
```

Other adapter methods: `addMany`, `upsertOne`, `upsertMany`, `setOne`, `setMany`, `updateMany`, `removeMany`, `removeAll`.

---

## 11. Async Logic with createAsyncThunk

Reducers must be synchronous and pure, so async work (API calls) lives in **thunks**: functions that receive `dispatch` and `getState`. `createAsyncThunk` wraps a promise-returning function and dispatches three lifecycle actions automatically:

- `typePrefix/pending`
- `typePrefix/fulfilled` (payload is the return value)
- `typePrefix/rejected` (error info)

```js
import { createAsyncThunk, createSlice } from "@reduxjs/toolkit";

export const fetchPosts = createAsyncThunk(
  "posts/fetchPosts", // action type prefix
  async (userId, thunkAPI) => {
    // 1st arg: whatever you pass to dispatch(fetchPosts(arg))
    // 2nd arg: { dispatch, getState, signal, rejectWithValue, extra, requestId }
    const res = await fetch(`/api/users/${userId}/posts`, { signal: thunkAPI.signal });
    if (!res.ok) {
      // Provide a typed payload for the rejected action
      return thunkAPI.rejectWithValue({ status: res.status, message: "Failed to load" });
    }
    return res.json(); // becomes action.payload of fulfilled
  },
  {
    // Skip duplicate requests while one is running
    condition: (userId, { getState }) => getState().posts.status !== "loading",
  }
);

const postsSlice = createSlice({
  name: "posts",
  initialState: { items: [], status: "idle", error: null },
  reducers: {},
  extraReducers: (builder) => {
    builder
      .addCase(fetchPosts.pending, (state) => {
        state.status = "loading";
        state.error = null;
      })
      .addCase(fetchPosts.fulfilled, (state, action) => {
        state.status = "succeeded";
        state.items = action.payload;
      })
      .addCase(fetchPosts.rejected, (state, action) => {
        state.status = "failed";
        // payload exists if rejectWithValue was used; otherwise error.message
        state.error = action.payload?.message ?? action.error.message;
      });
  },
});

export default postsSlice.reducer;
```

Using it:

```jsx
function Posts({ userId }) {
  const dispatch = useDispatch();
  const { items, status, error } = useSelector((s) => s.posts);

  useEffect(() => {
    const promise = dispatch(fetchPosts(userId));
    return () => promise.abort(); // cancels via thunkAPI.signal when userId changes or on unmount
  }, [dispatch, userId]);

  if (status === "loading") return <p>Loading...</p>;
  if (status === "failed") return <p>{error}</p>;
  return <ul>{items.map((p) => <li key={p.id}>{p.title}</li>)}</ul>;
}
```

Facts to know:

- The promise returned by `dispatch(thunk)` **never rejects**. It resolves with the fulfilled or rejected action. To use `try/catch`, call `.unwrap()`:

```js
try {
  const posts = await dispatch(fetchPosts(1)).unwrap(); // returns payload or throws
} catch (err) {
  // err is the rejectWithValue payload or a serialised error
}
```

- `thunkAPI.getState()` reads current state inside the thunk, handy for auth tokens.
- Do not put non-serialisable things (such as the raw `Response`) into the returned payload.
- `createAsyncThunk` is fine for custom flows (login, multi-step processes). For ordinary fetch-and-cache needs, **RTK Query** (section 13) is less code and more capable.

### Writing a plain thunk

Any function `(dispatch, getState) => ...` can be dispatched:

```js
export const incrementIfOdd = (amount) => (dispatch, getState) => {
  const current = getState().counter.value;
  if (current % 2 === 1) dispatch(incrementByAmount(amount));
};
// dispatch(incrementIfOdd(5))
```

---

## 12. Middleware and Listener Middleware

Middleware sits between `dispatch` and the reducer. It can inspect, delay, replace or log actions. Thunk is itself a middleware.

```js
const logger = (storeAPI) => (next) => (action) => {
  console.log("dispatching", action.type);
  const result = next(action); // pass along to the next middleware / reducer
  console.log("next state", storeAPI.getState());
  return result;
};

export const store = configureStore({
  reducer,
  middleware: (getDefaultMiddleware) => getDefaultMiddleware().concat(logger),
});
```

Always use `getDefaultMiddleware().concat(...)`; passing a plain array drops thunk and the safety checks.

### Listener middleware for side effects

RTK includes a listener middleware that runs code **in response to actions**, a lightweight alternative to sagas and epics.

```js
import { createListenerMiddleware, isAnyOf } from "@reduxjs/toolkit";
import { todoAdded, todoToggled } from "../features/todos/todosSlice";

export const listenerMiddleware = createListenerMiddleware();

listenerMiddleware.startListening({
  matcher: isAnyOf(todoAdded, todoToggled),
  effect: async (action, listenerApi) => {
    // Persist after any todo change
    const { items } = listenerApi.getState().todos;
    localStorage.setItem("todos", JSON.stringify(items));

    // Debounce style: cancel earlier runs of this effect, wait 500ms
    listenerApi.cancelActiveListeners();
    await listenerApi.delay(500);
    // ...sync to server
  },
});

// In configureStore:
// middleware: (gdm) => gdm().prepend(listenerMiddleware.middleware)
```

Use listeners for analytics, persistence, reacting to login or logout, and chained workflows.

---

## 13. RTK Query

RTK Query is a data-fetching and caching tool built into Redux Toolkit. Think of it as TanStack Query that stores its cache inside the Redux store. You describe endpoints, and it generates hooks that handle loading, errors, caching, de-duplication, polling and invalidation.

### Step 1: define an API slice

```js
// services/api.js
import { createApi, fetchBaseQuery } from "@reduxjs/toolkit/query/react";

export const api = createApi({
  reducerPath: "api", // key in the store
  baseQuery: fetchBaseQuery({
    baseUrl: "/api",
    prepareHeaders: (headers, { getState }) => {
      const token = getState().auth.token;
      if (token) headers.set("authorization", `Bearer ${token}`);
      return headers;
    },
  }),
  tagTypes: ["Post"], // declare cache tags (section 14)
  endpoints: (builder) => ({
    getPosts: builder.query({
      query: () => "/posts", // GET /api/posts
      providesTags: ["Post"],
    }),
    getPost: builder.query({
      query: (id) => `/posts/${id}`,
      providesTags: (result, error, id) => [{ type: "Post", id }],
    }),
  }),
});

// Auto-generated hooks: use + EndpointName + Query
export const { useGetPostsQuery, useGetPostQuery } = api;
```

### Step 2: add it to the store

```js
import { configureStore } from "@reduxjs/toolkit";
import { setupListeners } from "@reduxjs/toolkit/query";
import { api } from "../services/api";

export const store = configureStore({
  reducer: {
    [api.reducerPath]: api.reducer,
    // ...other slices
  },
  middleware: (getDefault) => getDefault().concat(api.middleware), // required for caching and polling
});

setupListeners(store.dispatch); // enables refetchOnFocus and refetchOnReconnect
```

### Step 3: use the hooks

```jsx
function PostList() {
  const {
    data: posts = [],
    isLoading,   // first load, no data yet
    isFetching,  // any request in flight, including refetch
    isError,
    error,
    refetch,
  } = useGetPostsQuery(undefined, {
    pollingInterval: 30_000,       // optional polling
    refetchOnFocus: true,
    skip: false,                   // set true to not run (conditional fetching)
  });

  if (isLoading) return <p>Loading...</p>;
  if (isError) return <p>Error: {"status" in error ? error.status : error.message}</p>;

  return (
    <>
      <button onClick={refetch}>Refresh</button>
      <ul>{posts.map((p) => <li key={p.id}>{p.title}</li>)}</ul>
    </>
  );
}
```

Features you get without writing code:

- Components requesting the same endpoint with the same arguments share one cache entry and **one network request**.
- Cache entries are removed after `keepUnusedDataFor` seconds (default 60) without subscribers.
- Request status, errors and data live in Redux, visible in DevTools.

Useful query hook options: `skip`, `pollingInterval`, `refetchOnMountOrArgChange`, `refetchOnFocus`, `refetchOnReconnect`, `selectFromResult`.

```jsx
// selectFromResult limits re-renders by picking only what the component needs
const { post } = useGetPostsQuery(undefined, {
  selectFromResult: ({ data }) => ({ post: data?.find((p) => p.id === id) }),
});
```

---

## 14. RTK Query Mutations, Tags and Cache Invalidation

Endpoints that change data are **mutations**. Cache refresh is driven by **tags**:

- Queries **provide** tags (`providesTags`): "this cached data represents Post 5".
- Mutations **invalidate** tags (`invalidatesTags`): "Post 5 changed". Any query that provides that tag refetches automatically.

```js
export const api = createApi({
  reducerPath: "api",
  baseQuery: fetchBaseQuery({ baseUrl: "/api" }),
  tagTypes: ["Post"],
  endpoints: (builder) => ({
    getPosts: builder.query({
      query: () => "/posts",
      providesTags: (result) =>
        result
          ? [
              ...result.map(({ id }) => ({ type: "Post", id })), // one tag per item
              { type: "Post", id: "LIST" },                       // tag for the list itself
            ]
          : [{ type: "Post", id: "LIST" }],
    }),

    addPost: builder.mutation({
      query: (body) => ({ url: "/posts", method: "POST", body }),
      invalidatesTags: [{ type: "Post", id: "LIST" }], // list refetches, single posts do not
    }),

    updatePost: builder.mutation({
      query: ({ id, ...patch }) => ({ url: `/posts/${id}`, method: "PATCH", body: patch }),
      invalidatesTags: (result, error, { id }) => [{ type: "Post", id }],
    }),

    deletePost: builder.mutation({
      query: (id) => ({ url: `/posts/${id}`, method: "DELETE" }),
      invalidatesTags: (result, error, id) => [{ type: "Post", id }],
    }),
  }),
});

export const {
  useGetPostsQuery,
  useAddPostMutation,
  useUpdatePostMutation,
  useDeletePostMutation,
} = api;
```

Using a mutation:

```jsx
function NewPost() {
  const [addPost, { isLoading, error }] = useAddPostMutation();
  const [title, setTitle] = useState("");

  async function onSubmit(e) {
    e.preventDefault();
    try {
      await addPost({ title }).unwrap(); // unwrap to get a real promise that rejects on failure
      setTitle("");
    } catch (err) {
      // error also available through the hook result
    }
  }

  return (
    <form onSubmit={onSubmit}>
      <input value={title} onChange={(e) => setTitle(e.target.value)} />
      <button disabled={isLoading}>{isLoading ? "Saving..." : "Save"}</button>
      {error && <p role="alert">Could not save</p>}
    </form>
  );
}
```

How the tag system works in practice:

1. `getPosts` fetches and its cache entry gets tags `Post:1`, `Post:2`, `Post:LIST`.
2. `addPost` finishes and invalidates `Post:LIST`.
3. RTK Query sees that `getPosts` provides `Post:LIST`, and refetches it if any component is subscribed.

---

## 15. Advanced RTK Query Patterns

### Optimistic updates with onQueryStarted

```js
updatePost: builder.mutation({
  query: ({ id, ...patch }) => ({ url: `/posts/${id}`, method: "PATCH", body: patch }),
  async onQueryStarted({ id, ...patch }, { dispatch, queryFulfilled }) {
    // Immediately patch the cached result of getPost(id)
    const patchResult = dispatch(
      api.util.updateQueryData("getPost", id, (draft) => {
        Object.assign(draft, patch); // draft is an Immer proxy
      })
    );
    try {
      await queryFulfilled; // wait for the server
    } catch {
      patchResult.undo(); // roll back on failure
    }
  },
}),
```

### transformResponse and transformErrorResponse

```js
getUsers: builder.query({
  query: () => "/users",
  transformResponse: (response) => response.data.users, // unwrap an envelope
}),
```

### Streaming updates and cache lifecycle

```js
getMessages: builder.query({
  query: (room) => `/rooms/${room}/messages`,
  async onCacheEntryAdded(room, { updateCachedData, cacheDataLoaded, cacheEntryRemoved }) {
    const ws = new WebSocket(`wss://example.com/rooms/${room}`);
    try {
      await cacheDataLoaded; // wait for the initial fetch
      ws.onmessage = (e) => {
        updateCachedData((draft) => {
          draft.push(JSON.parse(e.data));
        });
      };
    } catch {}
    await cacheEntryRemoved; // runs when no component uses this entry any more
    ws.close();
  },
}),
```

### Infinite scroll and pagination

Pagination by arguments works like any other query: put `page` into the argument.

```js
getPosts: builder.query({ query: ({ page }) => `/posts?page=${page}` })
// const { data, isFetching } = useGetPostsQuery({ page });
```

For accumulating pages use the `infiniteQuery` endpoint type (available in recent RTK versions) or merge results with `serializeQueryArgs`, `merge` and `forceRefetch`.

### Lazy queries and prefetching

```jsx
const [trigger, { data, isFetching }] = useLazyGetPostQuery(); // runs only when you call trigger
<button onClick={() => trigger(5)}>Load post 5</button>;

// Prefetch on hover
const prefetchPost = api.usePrefetch("getPost");
<Link onMouseEnter={() => prefetchPost(5)} to="/posts/5" />;
```

### Re-authentication with a wrapped baseQuery

```js
const baseQuery = fetchBaseQuery({ baseUrl: "/api" });

const baseQueryWithReauth = async (args, api, extraOptions) => {
  let result = await baseQuery(args, api, extraOptions);
  if (result.error?.status === 401) {
    const refresh = await baseQuery({ url: "/auth/refresh", method: "POST" }, api, extraOptions);
    if (refresh.data) {
      api.dispatch(tokenReceived(refresh.data));
      result = await baseQuery(args, api, extraOptions); // retry original request
    } else {
      api.dispatch(loggedOut());
    }
  }
  return result;
};
```

### RTK Query versus TanStack Query

| | RTK Query | TanStack Query |
| --- | --- | --- |
| Where cache lives | Redux store | Own query cache |
| Best fit | Apps already on Redux, want one DevTools | Any app, no Redux needed |
| Invalidation | Declarative tags | Query key prefixes |
| Codegen from OpenAPI | Yes | Third party |
| Bundle | Part of RTK | Separate |

Both solve the same problem. Choose RTK Query if you already use Redux. Do not mix both for the same data.

---

## 16. Redux DevTools

`configureStore` enables the browser extension automatically in development. Install "Redux DevTools" for Chrome, Firefox or Edge.

What you can do:

- **Action list**: every dispatched action with its payload and the time it took.
- **State tab**: full tree at any point in the history.
- **Diff tab**: exactly what changed due to an action.
- **Time travel**: click an earlier action to jump back, replay or skip actions.
- **Dispatcher**: manually dispatch actions to test UI states.
- **Trace**: stack trace showing where an action was dispatched (enable via `devTools: { trace: true }`).
- **Import and export** state to reproduce bugs.

Configuration:

```js
export const store = configureStore({
  reducer,
  devTools: process.env.NODE_ENV !== "production", // default behaviour
  // or with options:
  // devTools: { name: "My App", maxAge: 50, trace: true },
});
```

Sensitive data (tokens, personal details) is visible in DevTools. Disable it in production or sanitise with `actionSanitizer` and `stateSanitizer` options.

---

## 17. TypeScript Setup

Typed hooks are the standard pattern, so every component gets correct types without repetition.

```ts
// app/store.ts
import { configureStore } from "@reduxjs/toolkit";
import counterReducer from "../features/counter/counterSlice";

export const store = configureStore({ reducer: { counter: counterReducer } });

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

```ts
// app/hooks.ts
import { useDispatch, useSelector } from "react-redux";
import type { RootState, AppDispatch } from "./store";

export const useAppDispatch = useDispatch.withTypes<AppDispatch>();
export const useAppSelector = useSelector.withTypes<RootState>();
```

```ts
// features/counter/counterSlice.ts
import { createSlice, type PayloadAction } from "@reduxjs/toolkit";

interface CounterState {
  value: number;
}
const initialState: CounterState = { value: 0 };

const counterSlice = createSlice({
  name: "counter",
  initialState,
  reducers: {
    incrementByAmount(state, action: PayloadAction<number>) {
      state.value += action.payload;
    },
  },
});
```

Typed async thunks:

```ts
export const fetchUser = createAsyncThunk<
  User,                                     // return type
  string,                                   // argument type
  { rejectValue: { message: string } }      // thunkAPI config
>("users/fetch", async (id, { rejectWithValue }) => {
  const res = await fetch(`/api/users/${id}`);
  if (!res.ok) return rejectWithValue({ message: "Not found" });
  return (await res.json()) as User;
});
```

In older versions where `.withTypes` is unavailable, define the hooks as `export const useAppDispatch: () => AppDispatch = useDispatch;` and `export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;`.

---

## 18. Project Structure and Best Practices

Recommended "feature folder" layout:

```text
src/
  app/
    store.js
    hooks.js
  features/
    auth/
      authSlice.js
      LoginForm.jsx
    todos/
      todosSlice.js
      TodoList.jsx
      TodoItem.jsx
  services/
    api.js          // RTK Query API slice
```

Official style guidance, summarised:

1. **Put only shared state in Redux.** Form input drafts, hover state and toggles used by one component belong in `useState`.
2. **Do not put server data in plain slices** when RTK Query can manage it.
3. **Keep state minimal and normalised.** Derive everything else with selectors.
4. **Model actions as events** (`orderPlaced`) rather than setters (`setOrder`).
5. **Put as much logic as possible in reducers**, keeping components thin.
6. **Reducers must be pure.** No API calls, no random values, no dates.
7. **Do not store non-serialisable values** (class instances, Promises, functions, `Date`, `Map`).
8. **One store per app.**
9. **Use `useSelector` with small selectors** and memoise derived ones.
10. **Write unit tests for reducers and selectors.**

Persisting state (for example the cart) is done with `redux-persist` or a listener middleware writing to `localStorage`. Keep persisted shapes versioned so old data does not break new code.

---

## 19. Testing Redux Code

### Reducers and slices are plain functions

```js
import reducer, { todoAdded, todoToggled } from "./todosSlice";

test("adds a todo", () => {
  const state = reducer({ items: [], filter: "all" }, todoAdded({ id: 1, text: "a", done: false }));
  expect(state.items).toHaveLength(1);
});

test("toggles a todo", () => {
  const start = { items: [{ id: 1, text: "a", done: false }], filter: "all" };
  const state = reducer(start, todoToggled(1));
  expect(state.items[0].done).toBe(true);
  expect(start.items[0].done).toBe(false); // original untouched
});
```

### Selectors

```js
test("selectVisibleTodos filters done todos", () => {
  const state = {
    todos: { items: [{ id: 1, done: true }, { id: 2, done: false }], filter: "done" },
  };
  expect(selectVisibleTodos(state)).toEqual([{ id: 1, done: true }]);
});
```

### Components with a real store

Render with a fresh store per test to avoid leaking state:

```jsx
import { render } from "@testing-library/react";
import { Provider } from "react-redux";
import { configureStore } from "@reduxjs/toolkit";
import todosReducer from "../features/todos/todosSlice";

export function renderWithStore(ui, { preloadedState, store } = {}) {
  const testStore =
    store ?? configureStore({ reducer: { todos: todosReducer }, preloadedState });

  return {
    store: testStore,
    ...render(<Provider store={testStore}>{ui}</Provider>),
  };
}
```

Test behaviour through the UI rather than mocking `useSelector`. For RTK Query, mock the network with MSW instead of mocking hooks.

---

## 20. When to Use Redux and When Not To

Redux is a tool with a cost: concepts, files and indirection. Use it when the benefits are real.

Good reasons to choose Redux Toolkit:

- Many parts of the app read and update the **same client state**.
- State updates follow **complex logic** (many transitions, rules).
- You need **debugging power**: action history, time travel, reproducible bug reports.
- The app is **large** and worked on by a team that benefits from strict, shared conventions.
- You already use Redux, or want RTK Query integrated with global state.
- You want middleware for cross-cutting behaviour (analytics, persistence, undo).

Probably do **not** use it when:

- State is local to a component or a small subtree: use `useState` or `useReducer`.
- You only need to avoid prop drilling for something that rarely changes (theme, locale): use Context.
- The shared state is mostly **server data**: use TanStack Query or RTK Query without extra slices.
- It is a small app or prototype where simpler tools such as Zustand are enough (see note 23).

A useful test: if you can describe your global state in a couple of values and a few setters, you probably do not need Redux.

| Tool | Best at | Cost |
| --- | --- | --- |
| `useState` / `useReducer` | Local state | None |
| Context | Rarely-changing values for a subtree | Re-renders all consumers on change |
| Zustand / Jotai | Lightweight global state | Fewer conventions |
| Redux Toolkit | Large, complex, team-scale state with tooling | More structure and files |
| TanStack Query / RTK Query | Server state | A library |

---

## 21. Common Mistakes

| Mistake | Why it is a problem | Fix |
| --- | --- | --- |
| Mutating state outside reducers (`state.items.push` in a component) | Frozen in dev, throws; breaks change detection | Dispatch an action |
| Mutating and returning in the same reducer | Immer throws | Pick one style |
| Selecting a new object or array in `useSelector` | Re-renders on every action | Select primitives or use `createSelector` |
| Putting everything in Redux | Needless complexity | Keep local UI state local |
| Storing fetched server data in slices manually | Reimplements caching badly | Use RTK Query |
| Non-serialisable values in state (`Date`, `Map`) | Warnings, broken devtools and persistence | Use ISO strings, plain objects |
| Doing side effects in reducers (fetch, random id, `Date.now()`) | Impure, unpredictable | Use thunks, `prepare`, listeners |
| Forgetting `api.middleware` in the store | RTK Query caching and polling silently break | Add `getDefault().concat(api.middleware)` |
| Not using `.unwrap()` and wondering why `catch` never runs | Thunk promises always resolve | Call `.unwrap()` |
| Using one memoised selector instance with different arguments in many components | Cache thrashing | One instance per component or argument-aware selectors |
| Setter-style actions (`setX`) for everything | Logic leaks into components | Name events and put logic in reducers |

---

## Quick Cheat Sheet

```js
// Store
const store = configureStore({ reducer: { todos: todosReducer, [api.reducerPath]: api.reducer },
  middleware: (gdm) => gdm().concat(api.middleware) });

// Provider
<Provider store={store}><App /></Provider>

// Slice
const slice = createSlice({
  name: "todos",
  initialState,
  reducers: { added(state, action) { state.items.push(action.payload) } },
  extraReducers: (builder) => builder.addCase(thunk.fulfilled, (s, a) => { /* ... */ }),
});
export const { added } = slice.actions;
export default slice.reducer;

// Components
const value = useSelector((s) => s.todos.items);
const dispatch = useDispatch();
dispatch(added({ id: 1 }));

// Memoised derived data
const selectX = createSelector([selectA, selectB], (a, b) => compute(a, b));

// Async thunk
const load = createAsyncThunk("x/load", async (arg, { rejectWithValue }) => { /* ... */ });
await dispatch(load(1)).unwrap();

// Normalised data
const adapter = createEntityAdapter();   // addOne, setAll, updateOne, removeOne, getSelectors

// RTK Query
createApi({ baseQuery, tagTypes, endpoints: (b) => ({
  getX: b.query({ query, providesTags }),
  setX: b.mutation({ query, invalidatesTags }),
}) });
const { data, isLoading, isFetching, error } = useGetXQuery(arg, { skip, pollingInterval });
const [setX, { isLoading }] = useSetXMutation();
```

Remember:

- Reducers are **pure**. Immer allows "mutation" only inside `createSlice`.
- Actions describe **events**. Keep them serialisable.
- Select **small** pieces. Memoise **derived** data.
- Thunk promises **never reject** unless you use `.unwrap()`.
- Server data belongs to **RTK Query**; client state belongs to slices.
- Redux is for shared, complex state. Not for everything.

---

## Practice Questions

**1.** What are the three core pieces of Redux, and what is the one-way data flow?

<details>
<summary>Answer</summary>

Store (holds state), actions (plain objects describing what happened) and reducers (pure functions computing the next state). The UI dispatches an action, the store runs the reducer, the new state is saved, and subscribed components re-render from the selected state.
</details>

**2.** Why can you write `state.value += 1` inside `createSlice` but not in a normal function?

<details>
<summary>Answer</summary>

Inside `createSlice` reducers, `state` is an Immer draft. Immer tracks the changes and produces a new immutable state. Outside, state is real and frozen in development, and mutating it would break change detection.
</details>

**3.** What does `configureStore` set up automatically?

<details>
<summary>Answer</summary>

It combines the slice reducers, adds the thunk middleware, enables Redux DevTools, and adds development checks for state mutation and non-serialisable values.
</details>

**4.** Why does `useSelector((s) => ({ a: s.a, b: s.b }))` cause unnecessary re-renders, and how do you fix it?

<details>
<summary>Answer</summary>

It returns a new object each time, so the reference differs after every action and forces a re-render. Select values individually, pass `shallowEqual` as the equality function, or use a memoised `createSelector`.
</details>

**5.** When do you use a `prepare` callback in `createSlice`?

<details>
<summary>Answer</summary>

When the action needs more than a single argument or needs impure work such as generating an id (`nanoid()`) or a timestamp. The `prepare` function builds the payload before the action is dispatched, keeping the reducer pure.
</details>

**6.** What three actions does `createAsyncThunk` dispatch, and why does `await dispatch(thunk())` not throw on failure?

<details>
<summary>Answer</summary>

`pending`, `fulfilled` and `rejected`. The returned promise always resolves with the final action. Use `.unwrap()` on the promise to get the payload on success or throw on failure.
</details>

**7.** What does `createSelector` do and when should you use it?

<details>
<summary>Answer</summary>

It memoises a derived-data selector so the result function reruns only when its input selectors return new references. Use it for computed values (filtering, sorting, totals) that would otherwise create a new array or object every time.
</details>

**8.** In RTK Query, how do `providesTags` and `invalidatesTags` work together?

<details>
<summary>Answer</summary>

Queries declare which tags their cached data represents (`providesTags`). Mutations declare which tags they make outdated (`invalidatesTags`). When a mutation succeeds, every active query that provides an invalidated tag is refetched automatically.
</details>

**9.** What breaks if you forget `api.middleware` in `configureStore` when using RTK Query?

<details>
<summary>Answer</summary>

Caching lifecycle, subscription tracking, polling, invalidation and refetch behaviour stop working properly (often with a console warning), because the middleware drives those features.
</details>

**10.** Give two reasons to avoid Redux for a given piece of state.

<details>
<summary>Answer</summary>

It is only used by one component or a small subtree (use `useState` or Context), or it is server data (use TanStack Query or RTK Query). More generally, if the app is small and the global state is simple, a lighter store such as Zustand may be enough.
</details>
