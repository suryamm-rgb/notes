# React Components and Props

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What is a Component](#1-what-is-a-component)
2. [Function Components](#2-function-components)
3. [Props Basics](#3-props-basics)
4. [Destructuring Props](#4-destructuring-props)
5. [Default Props Values](#5-default-props-values)
6. [Children Prop](#6-children-prop)
7. [Props are Read Only: Immutability](#7-props-are-read-only-immutability)
8. [Passing Functions as Props](#8-passing-functions-as-props)
9. [Prop Drilling](#9-prop-drilling)
10. [Composition over Inheritance](#10-composition-over-inheritance)
11. [Pure Components and Pure Functions](#11-pure-components-and-pure-functions)
12. [Key Concepts of Rendering](#12-key-concepts-of-rendering)
13. [Preventing Unneeded Re-renders](#13-preventing-unneeded-re-renders)
14. [Validating Props: PropTypes and TypeScript](#14-validating-props-proptypes-and-typescript)
15. [Component Patterns](#15-component-patterns)
16. [Common Mistakes](#16-common-mistakes)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. What is a Component

A **component** is a reusable, self contained piece of UI. In modern React a component is a **JavaScript function** that:

1. Accepts one argument: a **props** object (inputs from the parent).
2. Returns **JSX** (a description of the UI).

```jsx
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

<Welcome name="Asha" /> // renders <h1>Hello, Asha</h1>
```

Why components:

- **Reuse**: write once, use many times with different props.
- **Isolation**: each component has its own logic and (optionally) state.
- **Composition**: build complex screens from small parts.
- **Testability**: given the same props, a component gives the same output.

### Class components (legacy)

Before hooks (React 16.8), stateful components were classes. They still work, but all new code uses function components and hooks. Error boundaries are the one case that still requires a class (or a library such as `react-error-boundary`).

```jsx
class WelcomeClass extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```

---

## 2. Function Components

### Declaration styles

```jsx
// Function declaration (hoisted, easy to read in stack traces)
function Greeting({ name }) {
  return <p>Hi, {name}</p>;
}

// Arrow function assigned to a const (not hoisted)
const Greeting2 = ({ name }) => <p>Hi, {name}</p>;

// Arrow function with a body
const Greeting3 = ({ name }) => {
  const message = `Hi, ${name}`;
  return <p>{message}</p>;
};
```

### Exports

```jsx
// Named export
export function Button() {}
import { Button } from "./Button";

// Default export (one per file)
export default function Card() {}
import Card from "./Card";
```

### What a component may return

JSX, strings, numbers, arrays, Fragments, `null` (render nothing), `false`, portals. `undefined` is allowed in React 18 and later (earlier versions threw an error).

```jsx
function Maybe({ show }) {
  if (!show) return null; // renders nothing; the component still exists in the tree
  return <p>Visible</p>;
}
```

### Rules

1. **Name with an uppercase first letter.**
2. **Call hooks only at the top level** (see `react-rules-of-hooks.md`).
3. **Do not call components as functions** (`Greeting({ name })`). Use JSX `<Greeting name="..." />`, so React can give each its own state and hooks.

```jsx
// Wrong: Greeting runs as part of the parent, its hooks join the parent's hooks
return <div>{Greeting({ name: "A" })}</div>;

// Right
return <div><Greeting name="A" /></div>;
```

4. **Do not define a component inside another component** (remounts every render and loses state). Define at module scope.

### Components in the tree

```jsx
function App() {
  return (
    <Layout>
      <Header />
      <Page />
    </Layout>
  );
}
// Layout, Header and Page are all component instances; each has its own state and hooks
```

Each use of `<Counter />` creates an **independent instance** with its own state:

```jsx
<Counter />
<Counter /> {/* separate state from the first */}
```

### Component identity and state position

State is tied to a component's **position in the tree**, not to the function itself.

```jsx
{isFancy ? <Counter isFancy /> : <Counter />}
// Same type at the same position: React keeps the state (only props change)

{isFancy ? <div><Counter /></div> : <section><Counter /></section>}
// Different parent types: the Counter is destroyed and a new one is created, state lost
```

---

## 3. Props Basics

**Props** (properties) are the inputs of a component. They are passed like HTML attributes and received as one object.

```jsx
function UserCard(props) {
  return (
    <div>
      <h2>{props.name}</h2>
      <p>Age: {props.age}</p>
    </div>
  );
}

<UserCard name="Asha" age={29} />
// props = { name: "Asha", age: 29 }
```

### Any JavaScript value can be a prop

```jsx
<Demo
  text="string"
  count={5}
  active={true}
  tags={["a", "b"]}
  user={{ id: 1, name: "Asha" }}
  onSave={() => console.log("saved")}
  icon={<StarIcon />}      // JSX as a prop
  Component={Avatar}        // a component itself as a prop
/>
```

### Strings use quotes, everything else uses braces

```jsx
<Product title="Shoes" price={59.99} inStock />  // inStock is shorthand for inStock={true}
```

### Passing JSX as a prop (slots)

```jsx
function Layout({ header, sidebar, children }) {
  return (
    <div className="layout">
      <header>{header}</header>
      <aside>{sidebar}</aside>
      <main>{children}</main>
    </div>
  );
}

<Layout
  header={<NavBar />}
  sidebar={<Menu items={menuItems} />}
>
  <Dashboard />
</Layout>
```

### Passing a component as a prop

```jsx
function List({ items, ItemComponent }) {
  return (
    <ul>
      {items.map((item) => (
        <li key={item.id}><ItemComponent {...item} /></li>
      ))}
    </ul>
  );
}

<List items={users} ItemComponent={UserRow} />
```

### Props flow one way

Data flows **down** from parent to child. A child cannot change what the parent passed; it can only call a function the parent provided (section 8).

### Special props: `key` and `ref`

- `key` is used by React for identity and is **not** passed to the component (`props.key` is not available).
- `ref` was also special until React 18. In **React 19** function components receive `ref` as a normal prop.

```jsx
// React 19
function TextInput({ ref, ...props }) {
  return <input ref={ref} {...props} />;
}
```

### Props are the same object each render until the parent re-renders

Every time a parent renders, it creates a new props object for the child, even with identical values. That is why a child re-renders when its parent does (section 13).

---

## 4. Destructuring Props

Destructuring pulls the values you need out of the props object in the parameter list.

```jsx
// Without destructuring
function Product(props) {
  return <p>{props.title}: ${props.price}</p>;
}

// With destructuring (preferred)
function Product({ title, price }) {
  return <p>{title}: ${price}</p>;
}
```

### Renaming

```jsx
function Item({ name: itemName, price: cost }) {
  return <li>{itemName} - {cost}</li>;
}
```

### Nested destructuring

```jsx
function Profile({ user: { name, address: { city } } }) {
  return <p>{name} lives in {city}</p>;
}
// Throws if user or user.address is undefined, so use it only when the shape is guaranteed
```

### Rest properties

```jsx
function Button({ variant, children, ...rest }) {
  // rest contains onClick, disabled, type, aria-*, and so on
  return (
    <button className={`btn btn-${variant}`} {...rest}>
      {children}
    </button>
  );
}

<Button variant="primary" onClick={save} disabled={saving}>Save</Button>
```

### Destructuring inside the body

```jsx
function Card(props) {
  const { title, subtitle = "No subtitle", onClose } = props;
  return (
    <div>
      <h3>{title}</h3>
      <p>{subtitle}</p>
      <button onClick={onClose}>Close</button>
    </div>
  );
}
```

### Destructuring arrays passed as props

```jsx
function Point({ coords: [x, y] }) {
  return <span>({x}, {y})</span>;
}
<Point coords={[10, 20]} />
```

### Gotcha: always accept a single props object

```jsx
function Bad(name, age) {}      // wrong: React passes (props, undefined) in React 19; props is the first argument
function Good({ name, age }) {} // correct
```

---

## 5. Default Props Values

### Default parameter values (modern approach)

```jsx
function Avatar({ size = 48, shape = "circle", alt = "User avatar" }) {
  return <img width={size} height={size} className={shape} alt={alt} src="/user.png" />;
}

<Avatar />            // size 48, circle
<Avatar size={96} />  // size 96
```

### When defaults apply

A default applies only when the value is `undefined` (missing or explicitly `undefined`). It does **not** apply for `null`, `0`, `""`, or `false`.

```jsx
function Counter({ start = 10 }) {
  return <p>{start}</p>;
}

<Counter />                 // 10
<Counter start={undefined}/> // 10
<Counter start={null} />    // null (renders nothing)
<Counter start={0} />       // 0
```

### Defaults for objects and arrays

```jsx
function Chart({ options = { legend: true }, data = [] }) {
  // a NEW default object/array is created each render, which can break memoisation
  return <canvas />;
}

// Stable defaults: define once outside the component
const DEFAULT_OPTIONS = { legend: true };
const EMPTY = [];
function Chart2({ options = DEFAULT_OPTIONS, data = EMPTY }) {
  return <canvas />;
}
```

### `defaultProps` (removed for function components in React 19)

```jsx
// Legacy: worked up to React 18 for function components, removed in React 19
Avatar.defaultProps = { size: 48 };
```

Use default parameters instead. Class components still support `static defaultProps`.

### Required props

JavaScript does not enforce required props; use TypeScript, or throw/validate:

```jsx
function Email({ address }) {
  if (!address) throw new Error("Email requires an address");
  return <a href={`mailto:${address}`}>{address}</a>;
}
```

---

## 6. Children Prop

Anything nested between a component's tags is passed as `props.children`.

```jsx
function Card({ title, children }) {
  return (
    <section className="card">
      <h2>{title}</h2>
      <div className="card-body">{children}</div>
    </section>
  );
}

<Card title="Profile">
  <Avatar />
  <p>Software developer</p>
</Card>
```

### Building wrapper components

```jsx
function Page({ children }) {
  return (
    <>
      <Header />
      <main>{children}</main>
      <Footer />
    </>
  );
}
```

Wrappers let the parent decide **what** goes inside, while the wrapper controls **how** it is framed. This avoids passing data through many layers.

### Children utilities

`children` can be a single node, an array, text, or a function. The `Children` helpers deal with the shape, but they make code harder to follow and are discouraged for new code (prefer explicit props or composition).

```jsx
import { Children, cloneElement, isValidElement } from "react";

function Toolbar({ children }) {
  return (
    <div className="toolbar">
      {Children.map(children, (child, index) =>
        isValidElement(child) ? cloneElement(child, { index }) : child
      )}
    </div>
  );
}

Children.count(children);   // number of children
Children.toArray(children); // flat array with keys assigned
```

### Render props: children as a function

```jsx
function MouseTracker({ children }) {
  const [pos, setPos] = useState({ x: 0, y: 0 });
  return (
    <div onMouseMove={(e) => setPos({ x: e.clientX, y: e.clientY })}>
      {children(pos)}
    </div>
  );
}

<MouseTracker>
  {({ x, y }) => <p>Mouse at {x}, {y}</p>}
</MouseTracker>
```

Custom hooks have replaced most render prop use cases.

### Named slots through props

```jsx
<Modal
  title={<h2>Delete item?</h2>}
  footer={<><button>Cancel</button><button>Delete</button></>}
>
  This action cannot be undone.
</Modal>
```

### Children and re-renders

If a wrapper has state and re-renders, the `children` prop elements were created by the **parent** and are the same objects, so React can skip re-rendering them.

```jsx
function Clock({ children }) {
  const [time, setTime] = useState(new Date());
  useEffect(() => {
    const id = setInterval(() => setTime(new Date()), 1000);
    return () => clearInterval(id);
  }, []);
  return (
    <div>
      <p>{time.toLocaleTimeString()}</p>
      {children} {/* not re-rendered every second: same element reference from the parent */}
    </div>
  );
}
```

---

## 7. Props are Read Only: Immutability

A component must **never modify its own props**. Props are a snapshot owned by the parent.

```jsx
// Wrong: mutating a prop
function Bad({ user }) {
  user.name = user.name.toUpperCase(); // mutates the parent's object
  return <p>{user.name}</p>;
}

// Right: compute a new value
function Good({ user }) {
  const displayName = user.name.toUpperCase();
  return <p>{displayName}</p>;
}
```

React freezes props objects in development (`Object.freeze`), so reassigning `props.x = 1` throws in strict mode code.

### Why immutability matters

1. **Predictability**: the parent is the single owner of data.
2. **Change detection**: React and `memo` compare by reference (`Object.is`). Mutating in place keeps the same reference, so React may skip updates.
3. **Concurrent rendering**: React may render a component multiple times or pause it; mutations during render cause inconsistent results.
4. **Debugging and time travel**: old snapshots remain valid.

### Arrays and objects: copy, do not mutate

```jsx
function SortedList({ items }) {
  // Wrong: items.sort() would mutate the parent's array
  const sorted = [...items].sort((a, b) => a.localeCompare(b));
  // Also fine: items.toSorted(...)
  return <ul>{sorted.map((i) => <li key={i}>{i}</li>)}</ul>;
}
```

| Instead of (mutating) | Use (non mutating)                       |
| --------------------- | ---------------------------------------- |
| `arr.push(x)`         | `[...arr, x]`                            |
| `arr.pop()`           | `arr.slice(0, -1)`                       |
| `arr.splice(i, 1)`    | `arr.filter((_, idx) => idx !== i)`      |
| `arr.sort()`          | `[...arr].sort()` or `arr.toSorted()`    |
| `arr.reverse()`       | `[...arr].reverse()` or `arr.toReversed()` |
| `arr[i] = x`          | `arr.map((v, idx) => idx === i ? x : v)` or `arr.with(i, x)` |
| `obj.a = 1`           | `{ ...obj, a: 1 }`                       |
| `delete obj.a`        | `const { a, ...rest } = obj`             |

Spread is shallow: nested objects still share references. For deep updates copy each level or use Immer.

### Changing what a component shows over time

If a component needs different output after user interaction, it should use **state** (owned by itself), or ask the parent to change the props:

```jsx
function Child({ value, onChange }) {   // parent owns the value
  return <input value={value} onChange={(e) => onChange(e.target.value)} />;
}
```

### Props versus state

| Aspect           | Props                                | State                                 |
| ---------------- | ------------------------------------ | ------------------------------------- |
| Owner            | Parent                               | The component itself                  |
| Mutable by child | No                                   | Yes, via setter                       |
| Purpose          | Configure a component                | Remember data that changes over time  |
| Change triggers  | Parent re-render with new props      | `setState` call                       |

### Do not copy props into state without a reason

```jsx
// Anti-pattern: state initialised from props does not follow later prop changes
function Bad({ initialName }) {
  const [name, setName] = useState(initialName); // only the first render's value is used
}

// If intentional, name it initialX or defaultX; or reset with a key:
<Editor key={user.id} initialName={user.name} />

// Otherwise derive directly in render
function Good({ firstName, lastName }) {
  const fullName = `${firstName} ${lastName}`; // not state
  return <p>{fullName}</p>;
}
```

---

## 8. Passing Functions as Props

Children communicate upward by calling callbacks received as props. By convention, props are named `onSomething` and handlers `handleSomething`.

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  function handleIncrement(amount) {
    setCount((c) => c + amount);
  }

  return (
    <>
      <p>Total: {count}</p>
      <IncrementButton amount={5} onIncrement={handleIncrement} />
    </>
  );
}

function IncrementButton({ amount, onIncrement }) {
  return <button onClick={() => onIncrement(amount)}>+{amount}</button>;
}
```

### Lifting state up

When two siblings need the same data, move state to their closest common parent and pass it down along with setters.

```jsx
function TemperatureConverter() {
  const [celsius, setCelsius] = useState(0);

  return (
    <>
      <TempInput label="Celsius" value={celsius} onChange={setCelsius} />
      <TempInput
        label="Fahrenheit"
        value={(celsius * 9) / 5 + 32}
        onChange={(f) => setCelsius(((f - 32) * 5) / 9)}
      />
    </>
  );
}

function TempInput({ label, value, onChange }) {
  return (
    <label>
      {label}
      <input type="number" value={value} onChange={(e) => onChange(Number(e.target.value))} />
    </label>
  );
}
```

### Passing the function reference, not the call

```jsx
<Button onClick={handleClick} />          // correct
<Button onClick={handleClick()} />        // wrong: runs during render
<Button onClick={() => handleClick(id)} /> // correct with arguments
```

### Naming props that carry callbacks

- `onChange`, `onSelect`, `onClose`, `onSubmit` describe events (what happened).
- The parent handler: `handleChange`, `handleSelect`.

### Callbacks and memoisation

A new inline arrow function is created every render, so a memoised child (`memo`) sees a changed prop. Use `useCallback` only when it matters (the child is memoised and expensive). See `12-react-usecallback-and-memo.md`.

---

## 9. Prop Drilling

**Prop drilling** is passing props through several intermediate components that do not use them, just to reach a deeply nested child.

```jsx
function App() {
  const [user, setUser] = useState({ name: "Asha", theme: "dark" });
  return <Layout user={user} />;
}

function Layout({ user }) {            // does not use user
  return <Sidebar user={user} />;
}

function Sidebar({ user }) {           // does not use user
  return <Profile user={user} />;
}

function Profile({ user }) {           // finally uses it
  return <p>{user.name}</p>;
}
```

### Why it hurts

- Boilerplate in every intermediate component.
- Renaming or changing a prop touches many files.
- Intermediate components are coupled to data they do not care about.

### Solutions, from lightest to heaviest

1. **Do nothing** for two or three levels. Drilling is explicit and easy to trace.
2. **Composition: pass children or elements** so the data is consumed at the top level.

```jsx
function App() {
  const [user] = useState({ name: "Asha" });
  return (
    <Layout sidebar={<Sidebar profile={<Profile user={user} />} />} />
  );
}
// Layout and Sidebar just render slots and never see user
```

3. **Context** (`useContext`) for data needed by many components at different levels (theme, current user, locale). See `09-react-usecontext.md`.

```jsx
const UserContext = createContext(null);

function App() {
  const [user] = useState({ name: "Asha" });
  return (
    <UserContext value={user}>   {/* React 19; use <UserContext.Provider> in 18 */}
      <Layout />
    </UserContext>
  );
}

function Profile() {
  const user = useContext(UserContext);
  return <p>{user.name}</p>;
}
```

4. **State management libraries** (Redux Toolkit, Zustand, Jotai) for large, frequently updated global state.
5. **Server state libraries** (TanStack Query) for fetched data: components read from the cache with a hook where they need it.

### Context is not always better

Context re-renders **every consumer** when its value changes. Keep context values small and focused, and split contexts by concern. Composition is often simpler.

---

## 10. Composition over Inheritance

React favours **composition**: building components from other components. Inheritance between components is not used.

### Containment (generic boxes)

```jsx
function FancyBorder({ color, children }) {
  return <div className={`border border-${color}`}>{children}</div>;
}

function WelcomeDialog() {
  return (
    <FancyBorder color="blue">
      <h1>Welcome</h1>
      <p>Thanks for visiting.</p>
    </FancyBorder>
  );
}
```

### Specialisation (specific versions of generic components)

```jsx
function Dialog({ title, message, children }) {
  return (
    <FancyBorder color="blue">
      <h1>{title}</h1>
      <p>{message}</p>
      {children}
    </FancyBorder>
  );
}

function SignUpDialog() {
  const [login, setLogin] = useState("");
  return (
    <Dialog title="Mars Exploration Program" message="How should we refer to you?">
      <input value={login} onChange={(e) => setLogin(e.target.value)} />
      <button onClick={() => alert(`Welcome, ${login}!`)}>Sign me up</button>
    </Dialog>
  );
}
```

### Variants through props

```jsx
function Button({ variant = "primary", size = "md", ...rest }) {
  return <button className={`btn btn-${variant} btn-${size}`} {...rest} />;
}

function DangerButton(props) {
  return <Button variant="danger" {...props} />; // a specialised wrapper
}
```

### Compound components

Related components share implicit state through context and are exposed together.

```jsx
const TabsContext = createContext(null);

function Tabs({ defaultValue, children }) {
  const [value, setValue] = useState(defaultValue);
  return (
    <TabsContext value={{ value, setValue }}>
      <div className="tabs">{children}</div>
    </TabsContext>
  );
}

function Tab({ id, children }) {
  const { value, setValue } = useContext(TabsContext);
  return (
    <button aria-selected={value === id} onClick={() => setValue(id)}>
      {children}
    </button>
  );
}

function Panel({ id, children }) {
  const { value } = useContext(TabsContext);
  return value === id ? <div role="tabpanel">{children}</div> : null;
}

Tabs.Tab = Tab;
Tabs.Panel = Panel;

<Tabs defaultValue="a">
  <Tabs.Tab id="a">First</Tabs.Tab>
  <Tabs.Tab id="b">Second</Tabs.Tab>
  <Tabs.Panel id="a">Content A</Tabs.Panel>
  <Tabs.Panel id="b">Content B</Tabs.Panel>
</Tabs>
```

### Reusing logic: custom hooks instead of inheritance, mixins, or HOCs

```jsx
function useOnlineStatus() {
  const [online, setOnline] = useState(navigator.onLine);
  useEffect(() => {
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

function StatusBar() {
  const online = useOnlineStatus();
  return <p>{online ? "Online" : "Offline"}</p>;
}
```

Older composition patterns: Higher Order Components (functions that take a component and return a new one) and render props. They still appear in libraries but custom hooks cover most needs.

```jsx
function withLogger(Wrapped) {
  return function WithLogger(props) {
    console.log("render", Wrapped.name, props);
    return <Wrapped {...props} />;
  };
}
```

---

## 11. Pure Components and Pure Functions

A **pure function**:

1. Minds its own business: it does not change objects or variables that existed before it was called.
2. Same inputs, same output.

A React component should be a pure function of its **props, state, and context** during rendering.

```jsx
// Impure: depends on and changes an outside variable
let guest = 0;
function Cup() {
  guest = guest + 1;
  return <h2>Tea cup for guest #{guest}</h2>;
}

// Pure: output depends only on props
function CupPure({ guest }) {
  return <h2>Tea cup for guest #{guest}</h2>;
}
```

### Impure sources to avoid in render

- `Math.random()`, `Date.now()`, `new Date()` (different on each call).
- Mutating external variables, props, or state.
- Reading or writing `localStorage`, DOM nodes, `window` directly.
- Network requests, timers, subscriptions.
- Reading `ref.current` or writing it (outside of lazy initialisation).

```jsx
// Impure
function Clock() {
  return <p>{new Date().toLocaleTimeString()}</p>; // changes between renders, StrictMode shows different values
}

// Better: keep time in state and update it from an effect
function ClockFixed() {
  const [now, setNow] = useState(() => new Date());
  useEffect(() => {
    const id = setInterval(() => setNow(new Date()), 1000);
    return () => clearInterval(id);
  }, []);
  return <p>{now.toLocaleTimeString()}</p>;
}
```

### Local mutation is fine

Mutating variables **created during the same render** is allowed, because nothing else can see them.

```jsx
function TeaSet() {
  const cups = [];                     // created in this render
  for (let i = 1; i <= 3; i++) {
    cups.push(<Cup key={i} guest={i} />); // local mutation: fine
  }
  return cups;
}
```

### Where side effects belong

| Place                       | Examples                                              |
| --------------------------- | ----------------------------------------------------- |
| **Event handlers**          | Submit a form, update state, call an API after a click |
| **`useEffect`**             | Synchronise with an external system after render      |
| **Ref callbacks / layout effects** | Measure or focus DOM nodes                       |
| Not in render               | Anything that changes the world outside the component |

### Why purity matters

- **Caching**: React can skip re-rendering or reuse results (`memo`, React Compiler).
- **Concurrency**: React can pause, restart, or discard renders (Suspense, transitions).
- **Server rendering**: render on the server and the client with the same output.
- **StrictMode** detects impurity by rendering twice.

### `React.memo` creates a "pure component"

Before hooks, `PureComponent` skipped re-render if props were shallow equal. The function version is `memo`.

```jsx
import { memo } from "react";

const Row = memo(function Row({ item, onSelect }) {
  console.log("render row", item.id);
  return <li onClick={() => onSelect(item.id)}>{item.name}</li>;
});
```

`memo` only helps when props are stable by reference (see section 13).

---

## 12. Key Concepts of Rendering

### The core loop

1. **Trigger**: initial render or state update.
2. **Render**: React calls your component functions, top down, collecting returned JSX.
3. **Commit**: React updates the DOM with the differences.

### Parents render children recursively

When a component re-renders, **all of its child components re-render** by default, even when their props did not change.

```jsx
function Parent() {
  const [n, setN] = useState(0);
  console.log("Parent");
  return (
    <>
      <button onClick={() => setN(n + 1)}>{n}</button>
      <Child />  {/* logs "Child" on every click even though it has no props */}
    </>
  );
}

function Child() {
  console.log("Child");
  return <p>I am static</p>;
}
```

Re-rendering is cheap when components are cheap. React compares the output and touches the DOM only where something changed.

### Render is not the same as DOM update

A component can render (function runs) without changing the DOM (output is identical).

### State is a snapshot per render

Each render function call sees fixed props and state. Handlers created in that render capture those values (closures).

```jsx
function Alerter() {
  const [count, setCount] = useState(0);

  function handleAlert() {
    setTimeout(() => alert(`Count was ${count}`), 3000); // uses the count of the render in which it was created
  }

  return (
    <>
      <button onClick={() => setCount(count + 1)}>+ {count}</button>
      <button onClick={handleAlert}>Alert in 3s</button>
    </>
  );
}
```

### Rendering order and data flow

```
App renders
 |-- Header renders
 |-- Main renders
      |-- List renders
           |-- Item (1) renders
           `-- Item (2) renders
```

Rendering is depth first: the parent function runs, returns elements, then React renders each child element.

### Initial render versus re-render

- Initial render: components are called, state initialised, DOM nodes created, effects run after commit.
- Re-render: components called again, `useState` returns the stored value, DOM updated if needed, effects whose dependencies changed run.

### Mount, update, unmount

| Phase     | Meaning                                                                | Effect hook behaviour                     |
| --------- | ---------------------------------------------------------------------- | ----------------------------------------- |
| Mount     | Component first appears in the tree                                    | Effects run                               |
| Update    | Props or state change; component renders again                         | Effects with changed dependencies re-run  |
| Unmount   | Component removed from the tree (condition false, key changed, parent removed) | Effect cleanups run, state is discarded |

### Conditional rendering and state loss

A component that is not rendered is **unmounted** and loses its state. Switching between different component types or changing `key` also resets state.

### Rendering lists

Always give list items stable keys (see `01-react-jsx.md`). Keys also let you reset state intentionally.

### Concurrent rendering

In React 18 and later, a render may be interrupted and restarted when a more urgent update arrives (typing, clicking). Because render can be repeated, it must stay pure. See `13-react-usetransition-and-usedeferredvalue.md`.

### Reading the render logs

```jsx
function Debug({ label }) {
  console.log("render", label); // two logs per render in StrictMode development
  return null;
}
```

Use the Profiler in React DevTools to find what rendered and why.

---

## 13. Preventing Unneeded Re-renders

Optimise only after measuring. Most re-renders are harmless. Tools, from simplest to most specific:

### 1. Move state down

Put state in the smallest component that needs it.

```jsx
// Before: typing re-renders the whole page, including ExpensiveTree
function Page() {
  const [text, setText] = useState("");
  return (
    <>
      <input value={text} onChange={(e) => setText(e.target.value)} />
      <ExpensiveTree />
    </>
  );
}

// After: only SearchBox re-renders
function SearchBox() {
  const [text, setText] = useState("");
  return <input value={text} onChange={(e) => setText(e.target.value)} />;
}
function PageFixed() {
  return (
    <>
      <SearchBox />
      <ExpensiveTree />
    </>
  );
}
```

### 2. Lift content up (children trick)

Pass the expensive part as `children` so it is created by a parent that does not re-render (see section 6).

### 3. `memo`

```jsx
const ExpensiveTree = memo(function ExpensiveTree({ data }) {
  /* heavy render */
  return <div />;
});
```

`memo` compares each prop with `Object.is`. A new object, array, or function every render defeats it:

```jsx
<ExpensiveTree data={{ a: 1 }} />        // new object each render: memo useless
<ExpensiveTree data={dataFromState} />   // stable reference: memo works
```

Stabilise props with `useMemo` (values) and `useCallback` (functions): see `11-react-usememo.md` and `12-react-usecallback-and-memo.md`.

### 4. React Compiler

With the React Compiler enabled, automatic memoisation covers most of these cases without manual `memo`, `useMemo`, and `useCallback`.

### 5. Virtualise long lists

Libraries like `react-window` render only visible rows.

---

## 14. Validating Props: PropTypes and TypeScript

### TypeScript (recommended)

```tsx
type ButtonProps = {
  label: string;
  variant?: "primary" | "secondary";    // optional with a union of allowed values
  onClick: () => void;
  children?: React.ReactNode;
};

function Button({ label, variant = "primary", onClick }: ButtonProps) {
  return (
    <button className={`btn btn-${variant}`} onClick={onClick}>
      {label}
    </button>
  );
}

<Button label="Save" onClick={save} />         // OK
// <Button label={5} />                          // compile error: number is not string
```

Useful types:

```tsx
import type { ReactNode, ComponentPropsWithoutRef } from "react";

type InputProps = ComponentPropsWithoutRef<"input"> & { label: string }; // all native input props plus label
type WithChildren = { children: ReactNode };
```

### PropTypes (JavaScript)

PropTypes checking was **removed from React 19** (it is silently ignored). The `prop-types` package can still be used manually or you can switch to TypeScript.

```jsx
import PropTypes from "prop-types";

function User({ name, age }) {
  return <p>{name} ({age})</p>;
}

User.propTypes = {
  name: PropTypes.string.isRequired,
  age: PropTypes.number,
};
// In React 15 to 18: warns in development. In React 19: no runtime check from React itself
```

### JSDoc for editors

```jsx
/**
 * @param {{ name: string, age?: number }} props
 */
function User({ name, age = 18 }) {
  return <p>{name} ({age})</p>;
}
```

---

## 15. Component Patterns

### Presentational and container split

```jsx
// Presentational: only renders, receives everything via props
function UserList({ users, loading, error }) {
  if (loading) return <p>Loading...</p>;
  if (error) return <p role="alert">{error}</p>;
  return <ul>{users.map((u) => <li key={u.id}>{u.name}</li>)}</ul>;
}

// Container (or custom hook) fetches data
function UserListContainer() {
  const { users, loading, error } = useUsers(); // custom hook
  return <UserList users={users} loading={loading} error={error} />;
}
```

### Controlled versus uncontrolled components

```jsx
// Controlled: parent state is the source of truth
function Controlled() {
  const [value, setValue] = useState("");
  return <input value={value} onChange={(e) => setValue(e.target.value)} />;
}

// Uncontrolled: DOM keeps the value; read with a ref or FormData
function Uncontrolled() {
  function handleSubmit(e) {
    e.preventDefault();
    const data = new FormData(e.currentTarget);
    console.log(data.get("email"));
  }
  return (
    <form onSubmit={handleSubmit}>
      <input name="email" defaultValue="" />
      <button>Send</button>
    </form>
  );
}
```

### Component that supports both modes

```jsx
function Toggle({ on: controlledOn, defaultOn = false, onChange }) {
  const [internalOn, setInternalOn] = useState(defaultOn);
  const isControlled = controlledOn !== undefined;
  const on = isControlled ? controlledOn : internalOn;

  function toggle() {
    if (!isControlled) setInternalOn(!on);
    onChange?.(!on);
  }
  return <button onClick={toggle}>{on ? "ON" : "OFF"}</button>;
}
```

### Error boundaries (class based)

```jsx
class ErrorBoundary extends React.Component {
  state = { hasError: false };
  static getDerivedStateFromError() {
    return { hasError: true };
  }
  componentDidCatch(error, info) {
    console.error(error, info.componentStack);
  }
  render() {
    return this.state.hasError ? this.props.fallback : this.props.children;
  }
}

<ErrorBoundary fallback={<p>Something went wrong.</p>}>
  <Widget />
</ErrorBoundary>
```

### Suspense boundary

```jsx
<Suspense fallback={<Spinner />}>
  <LazyChart />
</Suspense>
```

### Folder per component

```
components/
  Button/
    Button.jsx
    Button.module.css
    Button.test.jsx
    index.js          <- export { default } from "./Button";
```

---

## 16. Common Mistakes

| Mistake                                              | Problem                                           | Fix                                              |
| ---------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------ |
| Mutating props (`props.user.name = "x"`)             | Bugs, missed updates                              | Copy and create new values                       |
| Copying props to state                               | State does not follow later prop changes          | Derive in render, or reset with `key`            |
| Calling `Component()` as a function                  | Hooks and identity break                          | Use `<Component />`                              |
| Defining components inside components                | State resets every render                         | Define at module scope                           |
| Using `{ ...props }` everywhere                      | Hidden dependencies, unknown DOM attributes       | Pass explicit props                              |
| New objects, arrays, or functions as props to `memo` | `memo` never skips                                | Stable references or React Compiler              |
| Using index as key in changing lists                 | Wrong state attached to items                     | Use a stable id                                  |
| Impure render (random, date, mutate outside)         | Inconsistent output, StrictMode surprises         | Move to state, effect, or handler                |
| Expecting `props.key` or `props.ref` (React 18)      | `undefined`                                       | Use another prop name; `ref` is a prop in 19     |
| Relying on `defaultProps` or `propTypes` in React 19 | Ignored or removed                                | Default parameters and TypeScript                |
| Drilling props through 6 levels                      | Fragile and noisy                                 | Composition or context                           |

---

## Quick Cheat Sheet

```jsx
// Component with destructured props, defaults, rest, children
function Card({ title, variant = "default", children, ...rest }) {
  return (
    <section className={`card card-${variant}`} {...rest}>
      <h2>{title}</h2>
      {children}
    </section>
  );
}

// Usage
<Card title="Hello" variant="info" onClick={handle}>
  <p>Body</p>
</Card>

// Callbacks up, data down
<Child value={state} onChange={setState} />

// Slots
<Layout header={<Nav />} footer={<Footer />}>Main</Layout>

// Avoid drilling: context
const Ctx = createContext(null);
<Ctx value={data}><Tree /></Ctx>        // React 19
const data = useContext(Ctx);
```

| Concept             | Summary                                                                    |
| ------------------- | -------------------------------------------------------------------------- |
| Component           | Function returning JSX; name starts with uppercase                         |
| Props               | Read only inputs from the parent, one object parameter                     |
| Destructuring       | `function C({ a, b = 1, ...rest })`                                        |
| Default values      | Default parameters; apply only for `undefined`                             |
| `children`          | Nested JSX content; enables wrappers and composition                       |
| Immutability        | Never mutate props or state; copy then change                              |
| Callbacks           | Child tells parent through `onX` function props                            |
| Prop drilling       | Fix with composition, then context, then a state library                   |
| Pure rendering      | Same props, state, context gives same JSX; no side effects in render       |
| Re-render rule      | Parent renders gives children render, unless memoised or same element ref  |
| React 19 changes    | `ref` as prop; no `defaultProps` or `propTypes` for function components    |

---

## Practice Questions

**1. What two things does every function component receive and return?**

<details>
<summary>Answer</summary>

It receives one argument, the props object (from the parent), and returns renderable output such as JSX, a string, a number, an array, or `null`.

</details>

**2. Why can you not write `<greeting />` for a component named `Greeting`?**

<details>
<summary>Answer</summary>

Lowercase tags are treated as built in HTML elements (string types). Components must start with an uppercase letter so React treats them as variable references.

</details>

**3. When does a default parameter value for a prop apply?**

<details>
<summary>Answer</summary>

Only when the prop is `undefined` (missing or passed as `undefined`). It does not apply for `null`, `0`, `""`, or `false`.

</details>

**4. Why must you never mutate props, and how do you "change" a received array?**

<details>
<summary>Answer</summary>

Props are owned by the parent. Mutating them causes hidden side effects, breaks reference based change detection (`memo`, effects), and is unsafe with concurrent rendering. Create a copy (`[...items]`, `items.toSorted()`, `items.filter(...)`) and change the copy.

</details>

**5. What is `props.children` and when would you use it?**

<details>
<summary>Answer</summary>

It holds whatever JSX is nested between a component's tags. Use it for wrapper or layout components (cards, modals, pages) so the parent decides the content while the wrapper controls the structure and styling.

</details>

**6. What is prop drilling and what are three ways to avoid it?**

<details>
<summary>Answer</summary>

Passing props through intermediate components that do not use them just to reach a deep descendant. Alternatives: composition (pass elements or `children`), context (`useContext`) for widely shared data, and a state management library for large global state. Keeping drilling for two or three levels is often fine.

</details>

**7. What makes a component pure, and name three things that make it impure?**

<details>
<summary>Answer</summary>

Same props, state, and context always give the same JSX, and rendering does not change anything that existed before. Impure examples: mutating outside variables or props, `Math.random()` or `new Date()` in render, and fetching or touching the DOM during render. Side effects belong in event handlers or effects.

</details>

**8. A parent re-renders. Do its children re-render? How do you prevent it?**

<details>
<summary>Answer</summary>

Yes, by default all child components re-render, even when props are unchanged. Prevent it by moving state down, passing the expensive part as `children`, wrapping the child in `memo` with stable props (using `useMemo` and `useCallback` where needed), or using the React Compiler.

</details>

**9. What changed for `ref`, `defaultProps`, and `propTypes` in React 19?**

<details>
<summary>Answer</summary>

Function components now receive `ref` as an ordinary prop (no `forwardRef` needed). `defaultProps` on function components was removed (use default parameters). Runtime `propTypes` checking was removed (use TypeScript or manual validation).

</details>

**10. Why is `useState(props.initialValue)` often a bug, and what are the fixes?**

<details>
<summary>Answer</summary>

State is initialised only on the first render, so later changes to the prop are ignored and the UI becomes stale. Fixes: derive the value during render if it is not truly state, lift the state to the parent, or reset the component with `key={id}` when the identity of the data changes. If it is intentional, name the prop `initialX`.

</details>
