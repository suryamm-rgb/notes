# React Conditional Rendering and Lists

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Is Conditional Rendering](#1-what-is-conditional-rendering)
2. [Using if and else Statements](#2-using-if-and-else-statements)
3. [The Ternary Operator](#3-the-ternary-operator)
4. [The Logical AND Operator](#4-the-logical-and-operator)
5. [Rendering null and Other Empty Values](#5-rendering-null-and-other-empty-values)
6. [Conditional Props, Classes and Styles](#6-conditional-props-classes-and-styles)
7. [Multiple Conditions and Lookup Objects](#7-multiple-conditions-and-lookup-objects)
8. [Rendering Lists with map](#8-rendering-lists-with-map)
9. [Keys and Why They Matter](#9-keys-and-why-they-matter)
10. [Choosing Good Keys](#10-choosing-good-keys)
11. [Filtering Lists](#11-filtering-lists)
12. [Sorting Lists](#12-sorting-lists)
13. [Empty States, Loading and Error States](#13-empty-states-loading-and-error-states)
14. [Nested Lists and Fragments](#14-nested-lists-and-fragments)
15. [Extracting List Item Components](#15-extracting-list-item-components)
16. [Performance Notes for Lists](#16-performance-notes-for-lists)
17. [Common Mistakes](#17-common-mistakes)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. What Is Conditional Rendering

Conditional rendering means a component returns different JSX depending on some value (props, state, context, or any plain JavaScript expression).

React has no special template syntax such as `v-if` or `*ngIf`. A component is a JavaScript function, so you use ordinary JavaScript: `if`, `?:`, `&&`, `switch`, and lookup objects.

```jsx
function Greeting({ isLoggedIn }) {
  // The component re-runs whenever isLoggedIn changes,
  // and React updates the DOM to match the returned JSX.
  if (isLoggedIn) {
    return <h1>Welcome back!</h1>;
  }
  return <h1>Please sign in.</h1>;
}
```

Key idea: the UI is a function of data. You do not "show" or "hide" elements imperatively; you describe what should exist for the current data.

### Where conditions can live

| Place | Works for |
| --- | --- |
| Before `return` (statements) | `if/else`, `switch`, early returns |
| Inside JSX `{ }` (expressions only) | ternary, `&&`, `??`, function calls |
| Outside the component | lookup objects, helper functions |

JSX braces accept only expressions, never statements. `{ if (x) {...} }` is a syntax error.

---

## 2. Using if and else Statements

### Early return

The clearest option for whole-component branches.

```jsx
function Profile({ user }) {
  if (!user) {
    return <p>No user found.</p>; // early return, rest does not run
  }

  return (
    <section>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
    </section>
  );
}
```

### Assigning JSX to a variable

Good when only a part of the output changes.

```jsx
function Toolbar({ isAdmin }) {
  let adminPanel = null; // null renders nothing

  if (isAdmin) {
    adminPanel = <button>Open admin panel</button>;
  }

  return (
    <header>
      <h1>Dashboard</h1>
      {adminPanel}
    </header>
  );
}
```

### Rules of Hooks and early returns

Hooks must run in the same order on every render. Never put a hook after a conditional early return.

```jsx
// WRONG: useState is skipped when user is null
function Bad({ user }) {
  if (!user) return null;
  const [open, setOpen] = useState(false); // Error: hook called conditionally
  return <div>{open ? "Open" : "Closed"}</div>;
}

// RIGHT: call hooks first, then branch
function Good({ user }) {
  const [open, setOpen] = useState(false);
  if (!user) return null;
  return <div>{open ? "Open" : "Closed"}</div>;
}
```

### Guard clauses keep nesting flat

```jsx
function Order({ order, isLoading, error }) {
  if (isLoading) return <Spinner />;
  if (error) return <ErrorMessage error={error} />;
  if (!order) return <p>Order not found.</p>;

  return <OrderDetails order={order} />;
}
```

Each guard handles one failure case, so the "happy path" stays at the bottom without deep nesting.

---

## 3. The Ternary Operator

`condition ? a : b` is an expression, so it works directly inside JSX.

```jsx
function Status({ online }) {
  return <p>User is {online ? "online" : "offline"}</p>;
}
```

### Choosing between elements

```jsx
function AuthButton({ isLoggedIn, onLogin, onLogout }) {
  return isLoggedIn ? (
    <button onClick={onLogout}>Log out</button>
  ) : (
    <button onClick={onLogin}>Log in</button>
  );
}
```

### Ternary with null

```jsx
{isError ? <ErrorBanner /> : null}
```

This is equivalent to `isError && <ErrorBanner />` when `isError` is a real boolean.

### Different component types in the same position

```jsx
function Panel({ editing, user }) {
  return (
    <div>
      {editing ? <EditForm user={user} /> : <ProfileView user={user} />}
    </div>
  );
}
```

When the branch changes, React unmounts one component and mounts the other, so their state is lost. If both branches render the same component type at the same position, React keeps state.

```jsx
// Same type, same position: state of <Counter /> is PRESERVED when isFancy changes
{isFancy ? <Counter className="fancy" /> : <Counter />}
```

### Avoid nested ternaries

```jsx
// Hard to read
{a ? <A /> : b ? <B /> : c ? <C /> : <D />}

// Better: early returns, a helper, or a lookup object
```

Use at most one level of ternary in JSX. Beyond that, extract.

---

## 4. The Logical AND Operator

`cond && <El />` renders `<El />` when `cond` is truthy, and renders `cond` itself when it is falsy. React ignores `true`, `false`, `null` and `undefined`, so these render nothing.

```jsx
function Mailbox({ unreadCount }) {
  return (
    <div>
      <h1>Inbox</h1>
      {unreadCount > 0 && <p>You have {unreadCount} unread messages.</p>}
    </div>
  );
}
```

### The famous 0 pitfall

`0` is falsy, but React DOES render the number `0`.

```jsx
// BUG: when messages.length is 0, the page shows a literal "0"
{messages.length && <MessageList messages={messages} />}

// FIX 1: make it a real boolean
{messages.length > 0 && <MessageList messages={messages} />}

// FIX 2: coerce
{Boolean(messages.length) && <MessageList messages={messages} />}

// FIX 3: ternary
{messages.length ? <MessageList messages={messages} /> : null}
```

The same issue applies to `NaN` (renders "NaN"). The empty string `""` renders nothing visible, but is still best avoided.

### Do not put && around the whole logic

```jsx
// Fine
{isAdmin && <AdminTools />}

// Accessing properties on possibly-null values
{user && user.isAdmin && <AdminTools />}
{user?.isAdmin && <AdminTools />} // optional chaining is shorter
```

Using `user?.isAdmin` is safe: if `user` is `undefined`, the expression becomes `undefined`, which renders nothing.

### Nullish coalescing for fallback values

```jsx
<p>{user.nickname ?? "Anonymous"}</p>
```

`??` only falls back on `null` and `undefined` (unlike `||`, which also falls back on `0` and `""`).

---

## 5. Rendering null and Other Empty Values

A component may return `null` to render nothing.

```jsx
function Banner({ message }) {
  if (!message) return null; // nothing is added to the DOM
  return <div className="banner">{message}</div>;
}
```

### What React renders

| Value | Rendered output |
| --- | --- |
| `null` | nothing |
| `undefined` | nothing (in components, returning it is allowed since React 18) |
| `true` / `false` | nothing |
| `""` | nothing visible (empty text) |
| `0` | `0` |
| `NaN` | `NaN` |
| `"text"` / numbers | text |
| arrays | each item rendered in order |
| objects (plain) | **error**: objects are not valid as a React child |

```jsx
<p>{true}</p>      // <p></p>
<p>{0}</p>         // <p>0</p>
<p>{[1, 2, 3]}</p> // <p>123</p>
```

To print a boolean, convert it: `{String(flag)}` or `{flag ? "yes" : "no"}`.

### null does not unmount the parent

Returning `null` from a component means that component outputs nothing, but the component itself is still mounted and its hooks still run.

```jsx
function Tooltip({ visible, children }) {
  const [count, setCount] = useState(0); // still alive even when hidden
  if (!visible) return null;
  return <div>{children}</div>;
}
```

### Hiding with CSS versus not rendering

| Approach | DOM element exists | State preserved | Use when |
| --- | --- | --- | --- |
| Not rendering (`&&`, `null`) | no | lost if the component unmounts | content is rarely shown, or heavy |
| CSS `display: none` / `hidden` attribute | yes | kept | toggling is frequent, state must stay |
| `<Activity>` (newer React) | hidden | kept | preserving state of hidden UI, with deferred work |

```jsx
// Keeps the input value and the DOM node, only hides it visually
<div hidden={!open}>
  <SearchBox />
</div>
```

---

## 6. Conditional Props, Classes and Styles

Conditions are not just for elements. They also decide attributes.

### Conditional attributes

```jsx
<button disabled={isSubmitting}>Save</button>
<input readOnly={!canEdit} />
<a href={url} target={external ? "_blank" : undefined} rel={external ? "noreferrer" : undefined}>Link</a>
```

When a prop is `undefined` (or `false` for boolean attributes), React omits the attribute entirely.

### Conditional class names

```jsx
function Tab({ active, children }) {
  return (
    <button className={active ? "tab tab--active" : "tab"}>
      {children}
    </button>
  );
}
```

Template strings for more classes:

```jsx
const className = `btn ${primary ? "btn-primary" : ""} ${large ? "btn-lg" : ""}`.trim();
```

For several conditions, a tiny helper such as `clsx` keeps code clean:

```jsx
import clsx from "clsx";

<button className={clsx("btn", { "btn-primary": primary, "btn-lg": large }, className)} />
```

### Conditional inline styles

```jsx
<li style={{ textDecoration: done ? "line-through" : "none", opacity: done ? 0.6 : 1 }}>
  {text}
</li>
```

### Conditional spread

```jsx
<Input {...(hasError ? { "aria-invalid": true, "aria-describedby": "err" } : {})} />
```

Alternatively, pass `aria-invalid={hasError}` directly, since React stringifies `aria-*` booleans.

---

## 7. Multiple Conditions and Lookup Objects

### switch inside a helper

```jsx
function StatusIcon({ status }) {
  switch (status) {
    case "loading":
      return <Spinner />;
    case "success":
      return <CheckIcon />;
    case "error":
      return <ErrorIcon />;
    default:
      return null;
  }
}
```

### Lookup object

Often neater than a long `if` chain, and easy to extend.

```jsx
const icons = {
  loading: <Spinner />,
  success: <CheckIcon />,
  error: <ErrorIcon />,
};

function StatusIcon({ status }) {
  return icons[status] ?? null; // unknown status renders nothing
}
```

Mapping to components (not elements) lets you pass props:

```jsx
const views = {
  list: ListView,
  grid: GridView,
  table: TableView,
};

function Items({ mode, items }) {
  const View = views[mode] ?? ListView; // capitalised variable: it is a component
  return <View items={items} />;
}
```

### Discriminated union style state

A single `status` string avoids impossible combinations of booleans like `isLoading && isError`.

```jsx
function Data({ state }) {
  // state: { status: "idle" } | { status: "loading" } | { status: "error", error } | { status: "success", data }
  switch (state.status) {
    case "loading":
      return <Spinner />;
    case "error":
      return <p role="alert">{state.error.message}</p>;
    case "success":
      return <Table rows={state.data} />;
    default:
      return null;
  }
}
```

### Conditional wrapping

```jsx
function MaybeLink({ href, children }) {
  return href ? <a href={href}>{children}</a> : <>{children}</>;
}
```

---

## 8. Rendering Lists with map

Arrays of data become arrays of elements with `Array.prototype.map`. React can render an array of elements directly.

```jsx
const fruits = ["Apple", "Banana", "Cherry"];

function FruitList() {
  return (
    <ul>
      {fruits.map((fruit) => (
        <li key={fruit}>{fruit}</li>
      ))}
    </ul>
  );
}
```

### Lists of objects

```jsx
const people = [
  { id: 1, name: "Asha", role: "Engineer" },
  { id: 2, name: "Ben", role: "Designer" },
  { id: 3, name: "Chen", role: "Manager" },
];

function People() {
  return (
    <ul>
      {people.map((p) => (
        <li key={p.id}>
          <strong>{p.name}</strong> - {p.role}
        </li>
      ))}
    </ul>
  );
}
```

### Arrow function: parentheses vs braces

```jsx
// Implicit return (parentheses or a single expression)
{items.map((i) => <li key={i.id}>{i.name}</li>)}

// Block body requires an explicit return
{items.map((i) => {
  const label = i.name.toUpperCase();
  return <li key={i.id}>{label}</li>; // forgetting return renders nothing
})}
```

### forEach does not work

`forEach` returns `undefined`, so nothing renders. Use `map`.

### Rendering ranges of numbers

```jsx
{Array.from({ length: 5 }, (_, i) => (
  <Star key={i} filled={i < rating} />
))}
```

Here the index key is fine because the list is static and never reorders.

### Rendering objects and Maps

```jsx
const scores = { alice: 90, bob: 75 };

<ul>
  {Object.entries(scores).map(([name, score]) => (
    <li key={name}>{name}: {score}</li>
  ))}
</ul>

const lookup = new Map([["a", 1], ["b", 2]]);
{[...lookup].map(([k, v]) => <li key={k}>{k}={v}</li>)}
```

### Rendering Sets

```jsx
const tags = new Set(["react", "js"]);
{[...tags].map((t) => <span key={t}>{t}</span>)} // convert to an array first
```

---

## 9. Keys and Why They Matter

React needs a way to identify each item between renders so it can tell which items were added, removed, moved, or changed. That identifier is the `key` prop.

```jsx
<li key={todo.id}>{todo.text}</li>
```

### What React does without stable identity

When list items have no keys, React falls back to comparing by position (index). If you insert an item at the top, every following item appears "changed", and the DOM nodes and their component state are reused for the wrong data.

Warning from React if keys are missing:

```
Warning: Each child in a list should have a unique "key" prop.
```

### The reconciliation picture

Before: `[A(key=a), B(key=b), C(key=c)]`

After removing A: `[B(key=b), C(key=c)]`

- With keys: React sees `a` is gone, `b` and `c` still exist, so it removes only A's DOM node and keeps B and C (with their state, focus, input text).
- With index keys: React sees position 0 changed from A to B, position 1 from B to C, and position 2 vanished. It updates the first two and removes the last. State attached to position 0 (e.g., a checkbox) now belongs to B's data.

### Demonstration of the bug

```jsx
function Demo() {
  const [items, setItems] = useState(["a", "b", "c"]);

  return (
    <>
      <button onClick={() => setItems(["new", ...items])}>Prepend</button>
      <ul>
        {items.map((text, index) => (
          // BAD key: after prepending, typed text in each input shifts to the wrong row
          <li key={index}>
            {text} <input />
          </li>
        ))}
      </ul>
    </>
  );
}
```

Switch to `key={text}` (unique here) and the typed value follows its row.

### Where the key goes

The key goes on the outermost element returned inside `map`, not on a nested child and not inside the item component's own JSX root.

```jsx
// RIGHT
{items.map((item) => <Item key={item.id} item={item} />)}

// WRONG: key is inside Item, the map's returned element has no key
function Item({ item }) {
  return <li key={item.id}>{item.name}</li>;
}
```

### Keys are not props

`key` is consumed by React. The component never receives `props.key`. If you need the value, pass it as another prop (e.g. `id`).

```jsx
<Item key={item.id} id={item.id} />
```

### Keys only need to be unique among siblings

Two different lists can reuse the same keys. Keys must be unique only within the same array.

---

## 10. Choosing Good Keys

A good key is **stable**, **unique among siblings**, and **tied to the data item**.

| Source | Verdict |
| --- | --- |
| Database id (`user.id`) | best |
| Client-generated id at creation time (`crypto.randomUUID()`) | good |
| Unique natural value (`email`, `slug`) | good if truly unique and not editable |
| Array index | OK only for static lists that never reorder, insert, or delete |
| `Math.random()` during render | terrible: new key every render, so everything remounts |

### Generate ids when creating data, not when rendering

```jsx
// RIGHT: id assigned once
function addTodo(text) {
  setTodos((prev) => [...prev, { id: crypto.randomUUID(), text, done: false }]);
}

// WRONG: new random key on each render forces remounting every item
{todos.map((t) => <Todo key={Math.random()} todo={t} />)}
```

`crypto.randomUUID()` requires a secure context (HTTPS or localhost). Alternative: an incrementing counter in a `useRef`, or a library such as `nanoid`.

### Using key to deliberately reset state

Changing a component's key tells React it is a different component, so it remounts with fresh state.

```jsx
<Chat key={contactId} contact={contact} />
// switching contactId resets the draft message inside Chat
```

### Fragments with keys

The short `<>` syntax cannot take a key. Use `Fragment` explicitly.

```jsx
import { Fragment } from "react";

{terms.map((t) => (
  <Fragment key={t.id}>
    <dt>{t.term}</dt>
    <dd>{t.definition}</dd>
  </Fragment>
))}
```

### Duplicate keys

Two siblings with the same key cause warnings and unpredictable updates (items can be duplicated or omitted). Fix your data, or combine fields: `key={`${row.type}-${row.id}`}`.

---

## 11. Filtering Lists

Use `filter` to derive the list you display, then `map` it.

```jsx
function ActiveUsers({ users }) {
  const active = users.filter((u) => u.isActive);
  return (
    <ul>
      {active.map((u) => <li key={u.id}>{u.name}</li>)}
    </ul>
  );
}
```

Chaining is fine too: `users.filter(...).map(...)`.

### Search box with filtering

```jsx
import { useState } from "react";

const allProducts = [
  { id: 1, name: "Laptop", category: "tech" },
  { id: 2, name: "Lamp", category: "home" },
  { id: 3, name: "Phone", category: "tech" },
];

function ProductSearch() {
  const [query, setQuery] = useState("");
  const [category, setCategory] = useState("all");

  // Derived data: calculated during render, NOT stored in state
  const q = query.trim().toLowerCase();
  const visible = allProducts.filter(
    (p) =>
      (category === "all" || p.category === category) &&
      p.name.toLowerCase().includes(q)
  );

  return (
    <>
      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search products"
      />
      <select value={category} onChange={(e) => setCategory(e.target.value)}>
        <option value="all">All</option>
        <option value="tech">Tech</option>
        <option value="home">Home</option>
      </select>

      {visible.length === 0 ? (
        <p>No products match your search.</p>
      ) : (
        <ul>
          {visible.map((p) => <li key={p.id}>{p.name}</li>)}
        </ul>
      )}
    </>
  );
}
```

Only `query` and `category` are state. The filtered list is **derived**, so it can never go out of sync.

### Memoising expensive filtering

Only when profiling shows a cost:

```jsx
import { useMemo } from "react";

const visible = useMemo(
  () => allProducts.filter((p) => p.name.toLowerCase().includes(q)),
  [q]
);
```

With React Compiler enabled, manual `useMemo` is rarely needed.

### Deferring work while typing

```jsx
import { useDeferredValue } from "react";

const deferredQuery = useDeferredValue(query);
const visible = allProducts.filter((p) => p.name.toLowerCase().includes(deferredQuery));
// Input stays responsive; the big list updates at lower priority
```

### Removing an item (filter as the delete operation)

```jsx
function removeTodo(id) {
  setTodos((prev) => prev.filter((t) => t.id !== id)); // returns a NEW array
}
```

---

## 12. Sorting Lists

`Array.prototype.sort` **mutates** the array. Never sort a prop or state array in place.

```jsx
// BUG: mutates the props/state array
const sorted = users.sort((a, b) => a.name.localeCompare(b.name));

// RIGHT: copy first
const sorted = [...users].sort((a, b) => a.name.localeCompare(b.name));

// Modern alternatives that return a new array (ES2023)
const sorted2 = users.toSorted((a, b) => a.name.localeCompare(b.name));
const reversed = users.toReversed();
```

### Sortable table

```jsx
function UserTable({ users }) {
  const [sortKey, setSortKey] = useState("name");
  const [direction, setDirection] = useState("asc");

  const sorted = [...users].sort((a, b) => {
    const result =
      typeof a[sortKey] === "number"
        ? a[sortKey] - b[sortKey]
        : String(a[sortKey]).localeCompare(String(b[sortKey]));
    return direction === "asc" ? result : -result;
  });

  function handleSort(key) {
    if (key === sortKey) {
      setDirection((d) => (d === "asc" ? "desc" : "asc"));
    } else {
      setSortKey(key);
      setDirection("asc");
    }
  }

  return (
    <table>
      <thead>
        <tr>
          <th onClick={() => handleSort("name")}>Name</th>
          <th onClick={() => handleSort("age")}>Age</th>
        </tr>
      </thead>
      <tbody>
        {sorted.map((u) => (
          <tr key={u.id}>
            <td>{u.name}</td>
            <td>{u.age}</td>
          </tr>
        ))}
      </tbody>
    </table>
  );
}
```

### Filter, then sort, then paginate

Order matters for cost: filter first (reduces size), then sort, then slice.

```jsx
const pageSize = 10;
const filtered = items.filter(matches);
const sorted = filtered.toSorted(compare);
const pageItems = sorted.slice(page * pageSize, (page + 1) * pageSize);
```

### Stable sorting

Since ES2019, `sort` is stable (equal elements keep their relative order), so multi-level sorting by repeated sort or a combined comparator is dependable.

```jsx
people.toSorted((a, b) => a.lastName.localeCompare(b.lastName) || a.firstName.localeCompare(b.firstName));
```

---

## 13. Empty States, Loading and Error States

A real list UI has at least four states: loading, error, empty, and data.

```jsx
function TodoList({ todos, isLoading, error }) {
  if (isLoading) return <p aria-busy="true">Loading todos...</p>;
  if (error) return <p role="alert">Something went wrong: {error.message}</p>;
  if (todos.length === 0) {
    return (
      <div className="empty">
        <p>You have nothing to do. Add your first task!</p>
        <button>Add task</button>
      </div>
    );
  }

  return (
    <ul>
      {todos.map((t) => <li key={t.id}>{t.text}</li>)}
    </ul>
  );
}
```

### Distinguish "empty" from "no results"

```jsx
function Results({ items, query }) {
  if (items.length === 0) {
    return query
      ? <p>No results for "{query}". Try another search.</p>
      : <p>No items yet.</p>;
  }
  return <List items={items} />;
}
```

### Handling undefined data from a fetch

```jsx
function Posts({ posts }) {
  // posts may be undefined until data arrives
  const list = posts ?? [];
  return list.length ? <PostList posts={list} /> : <EmptyPosts />;
}
```

### Using Suspense for loading

With a Suspense-enabled data source (frameworks, or `use()` with a promise), loading UI is declared by a boundary rather than flags:

```jsx
import { Suspense } from "react";

<Suspense fallback={<p>Loading posts...</p>}>
  <Posts />
</Suspense>
```

### Skeletons

Showing a placeholder shaped like the content avoids layout jumping.

```jsx
{isLoading
  ? Array.from({ length: 5 }, (_, i) => <SkeletonRow key={i} />)
  : rows.map((r) => <Row key={r.id} row={r} />)}
```

### Accessibility of empty and status messages

- Use `role="status"` for polite announcements, `role="alert"` for errors.
- Provide a call to action in empty states when possible.

---

## 14. Nested Lists and Fragments

### Nested map

```jsx
const categories = [
  { id: "fruit", name: "Fruit", items: [{ id: 1, name: "Apple" }, { id: 2, name: "Pear" }] },
  { id: "veg", name: "Vegetables", items: [{ id: 3, name: "Carrot" }] },
];

function Catalogue() {
  return (
    <>
      {categories.map((cat) => (
        <section key={cat.id}>
          <h2>{cat.name}</h2>
          <ul>
            {cat.items.map((item) => (
              <li key={item.id}>{item.name}</li>
            ))}
          </ul>
        </section>
      ))}
    </>
  );
}
```

Each `map` has its own keys. Inner keys need to be unique only inside that inner list.

### Grouping data first

```jsx
const grouped = Object.groupBy(products, (p) => p.category); // ES2024 (check browser support)

// Portable alternative
const groupedFallback = products.reduce((acc, p) => {
  (acc[p.category] ??= []).push(p);
  return acc;
}, {});

Object.entries(grouped).map(([category, items]) => (
  <section key={category}>
    <h3>{category}</h3>
    {items.map((i) => <Item key={i.id} item={i} />)}
  </section>
));
```

### Rendering recursive structures (tree)

```jsx
function TreeNode({ node }) {
  return (
    <li>
      {node.label}
      {node.children?.length > 0 && (
        <ul>
          {node.children.map((child) => (
            <TreeNode key={child.id} node={child} />
          ))}
        </ul>
      )}
    </li>
  );
}
```

Notice `node.children?.length > 0 &&` avoids the `0` pitfall and the undefined case at once.

### Inserting separators between items

```jsx
{items.map((item, i) => (
  <Fragment key={item.id}>
    {i > 0 && <hr />}
    <Item item={item} />
  </Fragment>
))}
```

---

## 15. Extracting List Item Components

Large inline JSX inside `map` becomes hard to read. Extract an item component and keep the `key` on the usage site.

```jsx
function TodoItem({ todo, onToggle, onDelete }) {
  return (
    <li className={todo.done ? "done" : ""}>
      <label>
        <input
          type="checkbox"
          checked={todo.done}
          onChange={() => onToggle(todo.id)}
        />
        {todo.text}
      </label>
      <button onClick={() => onDelete(todo.id)} aria-label={`Delete ${todo.text}`}>
        x
      </button>
    </li>
  );
}

function TodoApp() {
  const [todos, setTodos] = useState([
    { id: 1, text: "Learn JSX", done: true },
    { id: 2, text: "Learn lists", done: false },
  ]);

  const toggle = (id) =>
    setTodos((prev) => prev.map((t) => (t.id === id ? { ...t, done: !t.done } : t)));

  const remove = (id) => setTodos((prev) => prev.filter((t) => t.id !== id));

  return (
    <ul>
      {todos.map((t) => (
        <TodoItem key={t.id} todo={t} onToggle={toggle} onDelete={remove} />
      ))}
    </ul>
  );
}
```

Observe the patterns:

- `map` to update one item immutably: replace only the matching object with a copy.
- `filter` to remove an item.
- Spread `[...prev, newItem]` to add.
- Pass the `id` to the handler, not the index (indexes change as the list changes).

### Passing a stable callback

Handlers that receive the id (`onToggle(todo.id)`) let you pass the same function reference to every row, which works well with `React.memo`.

---

## 16. Performance Notes for Lists

### Re-rendering behaviour

When parent state changes, every child in the list re-renders by default, even if its props did not change. For small lists this is fine. Measure before optimising.

### React.memo for rows

```jsx
import { memo } from "react";

const TodoItem = memo(function TodoItem({ todo, onToggle }) {
  console.log("render", todo.id);
  return <li onClick={() => onToggle(todo.id)}>{todo.text}</li>;
});
```

`memo` only helps if props are referentially stable. Inline callbacks and objects create new references each render and defeat `memo` unless stabilised (`useCallback`, or React Compiler).

### Virtualisation for very large lists

Rendering thousands of DOM nodes is slow no matter how clever the React code. Windowing libraries render only visible rows:

- `react-window`
- `@tanstack/react-virtual`
- `react-virtuoso`

```jsx
import { FixedSizeList } from "react-window";

<FixedSizeList height={400} width="100%" itemCount={10000} itemSize={35}>
  {({ index, style }) => <div style={style}>Row {index}</div>}
</FixedSizeList>
```

### Avoid work inside render

```jsx
// Sorting and filtering on every render of a huge list: consider useMemo
const visible = useMemo(() => expensiveFilter(items, q), [items, q]);
```

### Stable keys are a performance feature

Good keys let React move existing DOM nodes instead of destroying and recreating them. Random or changing keys cause full remounts, losing focus and state, and costing time.

### Pagination and infinite scroll

Loading a slice at a time is often better than rendering everything:

```jsx
const visibleItems = items.slice(0, page * PAGE_SIZE);
<button onClick={() => setPage((p) => p + 1)}>Load more</button>
```

---

## 17. Common Mistakes

| Mistake | Symptom | Fix |
| --- | --- | --- |
| `{count && <X />}` with `count = 0` | stray `0` on screen | `count > 0 &&` or ternary |
| Missing `key` | console warning, odd updates | add stable key on the mapped element |
| `key={index}` on dynamic list | state jumps between rows | use item id |
| `key={Math.random()}` | remount every render, lost focus | stable id |
| Key put inside child component | warning persists | put key where `map` returns the element |
| `array.sort()` on state/props | mutated state, bugs | `[...arr].sort()` or `toSorted()` |
| `forEach` in JSX | nothing renders | use `map` |
| Block-bodied arrow without `return` | nothing renders | add `return` or use parentheses |
| Hook after early `return` | "Rendered fewer hooks" error | move hooks above the return |
| Rendering an object `{obj}` | "Objects are not valid as a React child" | render `obj.field` or `JSON.stringify` |
| Storing filtered list in state | list goes stale | derive during render |
| Duplicate keys | duplicated/missing rows | ensure uniqueness |
| Mutating state array via `push` | UI does not update | create a new array |

### Example: the mutation bug

```jsx
function bad() {
  todos.push(newTodo);   // mutates the existing array
  setTodos(todos);       // same reference: React bails out, no re-render
}

function good() {
  setTodos([...todos, newTodo]); // new reference: re-render
}
```

---

## Quick Cheat Sheet

```jsx
// 1. Early return
if (!user) return <Login />;

// 2. Ternary: choose between two outputs
{isOpen ? <Menu /> : <Button />}

// 3. AND: show or nothing (guard against 0!)
{items.length > 0 && <List items={items} />}

// 4. Render nothing
return null;

// 5. Fallback value
{name ?? "Guest"}

// 6. Lookup object
const View = views[mode] ?? Default;

// 7. List
{items.map((i) => <Item key={i.id} item={i} />)}

// 8. Filter, sort (copy first), then map
[...items].filter(f).sort(c).map(render)
items.filter(f).toSorted(c).map(render)

// 9. Empty state
{items.length === 0 ? <Empty /> : <List />}

// 10. Keyed fragment
<Fragment key={id}>...</Fragment>

// 11. Reset component state by key
<Form key={userId} />

// 12. Immutable list updates
add:    [...prev, item]
remove: prev.filter((x) => x.id !== id)
update: prev.map((x) => (x.id === id ? { ...x, done: true } : x))
```

Rules of thumb:

- Keys: stable, unique among siblings, from data, never random, avoid index for dynamic lists.
- Never mutate arrays held in state or props.
- Derive filtered/sorted lists during render; store only the inputs (query, sort key).
- Handle loading, error, empty, and data states explicitly.
- Hooks always run before any conditional return.

---

## Practice Questions

**1. Why does `{messages.length && <List />}` show `0` when the array is empty, and how do you fix it?**

<details>
<summary>Answer</summary>

`messages.length` is `0`, which is falsy, so `&&` returns `0` itself. React renders the number `0` (only `false`, `true`, `null`, `undefined` render nothing). Fix with a real boolean: `messages.length > 0 && <List />`, or use a ternary with `null`.

</details>

**2. What does a component that returns `null` render, and does it still run its hooks?**

<details>
<summary>Answer</summary>

It renders nothing to the DOM. The component is still mounted and its hooks (state, effects) still run; only its visual output is absent. Return `null` after calling all hooks, never before.

</details>

**3. What is the purpose of the `key` prop?**

<details>
<summary>Answer</summary>

It gives each list item a stable identity so React's reconciliation can match items between renders, move/insert/remove the right DOM nodes, and preserve each item's state. Without identity, React compares by position, which causes wrong state reuse when the list changes.

</details>

**4. When is it acceptable to use the array index as the key?**

<details>
<summary>Answer</summary>

Only when the list is static: items are never reordered, inserted, deleted, or filtered, and the items hold no state. Otherwise use a stable unique id from the data.

</details>

**5. Why is `key={Math.random()}` harmful?**

<details>
<summary>Answer</summary>

A new key is generated on every render, so React sees every item as new, unmounts the old ones and mounts new ones. This destroys state and focus and hurts performance. Assign ids once when the data is created.

</details>

**6. What is wrong with `const sorted = users.sort(compare)` inside a component?**

<details>
<summary>Answer</summary>

`sort` mutates the original array, which may be state or props. Mutating them breaks React's immutability expectations and can cause subtle bugs. Copy first (`[...users].sort(compare)`) or use `users.toSorted(compare)`.

</details>

**7. Where must the `key` be placed in `items.map((item) => <Row item={item} />)` and where is it wrong to put it?**

<details>
<summary>Answer</summary>

On the element returned from `map`: `<Row key={item.id} item={item} />`. Putting it on the root element inside `Row`'s own JSX does not help, because the array React sees contains `<Row>` elements without keys.

</details>

**8. How do you add a key to a Fragment in a list?**

<details>
<summary>Answer</summary>

Use the explicit form: `import { Fragment } from "react"` then `<Fragment key={id}>...</Fragment>`. The short `<>` syntax does not accept props.

</details>

**9. Should the filtered list be stored in state? Explain.**

<details>
<summary>Answer</summary>

No. Store only the source data and the filter inputs (for example the query). Compute the filtered list during render. Storing derived data duplicates the source of truth and can go stale when the source or the filter changes.

</details>

**10. Two branches render `<Counter />` in the same position, one with a className and one without. Is the state kept when the condition toggles? What if one branch is `<Counter />` and the other `<Timer />`?**

<details>
<summary>Answer</summary>

With the same component type at the same position, React preserves the state, because it is the same component instance with changed props. With different types (`Counter` vs `Timer`), React unmounts one and mounts the other, so state is reset. You can also force a reset of same-type components by giving them different `key`s.

</details>
