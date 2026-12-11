# React Portals and Composition Patterns

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Portals Exist](#1-why-portals-exist)
2. [createPortal Basics](#2-createportal-basics)
3. [Building a Modal](#3-building-a-modal)
4. [Portal Behaviour: Events, Context, and Accessibility](#4-portal-behaviour-events-context-and-accessibility)
5. [More Portal Use Cases](#5-more-portal-use-cases)
6. [Composition over Inheritance](#6-composition-over-inheritance)
7. [Children and Slots](#7-children-and-slots)
8. [Compound Components](#8-compound-components)
9. [Render Props](#9-render-props)
10. [Higher Order Components](#10-higher-order-components)
11. [Custom Hooks as the Modern Alternative](#11-custom-hooks-as-the-modern-alternative)
12. [Controlled vs Uncontrolled Components](#12-controlled-vs-uncontrolled-components)
13. [Hybrid Components and State Reducers](#13-hybrid-components-and-state-reducers)
14. [Choosing a Pattern](#14-choosing-a-pattern)
15. [Common Mistakes](#15-common-mistakes)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

---

## 1. Why Portals Exist

Normally a component's DOM output is placed inside its parent's DOM node. That causes problems for UI that must visually "escape" its container:

- A modal inside a parent with `overflow: hidden` gets clipped.
- A dropdown inside an element with `transform` or `z-index` stacking context can appear below other content.
- A tooltip inside a scrolling container scrolls with it.

A **portal** renders a React subtree into a **different DOM node** (usually `document.body`) while keeping it part of the same **React tree** (props, context, events still work as if it were in place).

```
React tree:                    DOM tree:
<App>                          <body>
  <Card>                         <div id="root">
    <Modal/>  <- logical child       <div class="card">...</div>
  </Card>                        </div>
</App>                           <div class="modal">...</div>   <- physically here
                               </body>
```

---

## 2. createPortal Basics

```jsx
import { createPortal } from "react-dom";

createPortal(children, domNode, key?)
```

| Argument | Meaning |
|----------|---------|
| `children` | Anything React can render (JSX, strings, fragments) |
| `domNode` | An existing DOM element (not a ref that is still `null`) |
| `key` | Optional unique key |

```jsx
function Notification({ message }) {
  return createPortal(
    <div className="toast">{message}</div>,
    document.body
  );
}
```

Notes:

- `createPortal` is imported from `react-dom` (not `react`).
- The target node must exist when rendering. In client-only apps `document.body` is always available. With **SSR**, `document` does not exist on the server, so render portals only after mount.

### 2.1 Target container in index.html

```html
<body>
  <div id="root"></div>
  <div id="portal-root"></div>   <!-- dedicated portal target -->
</body>
```

```jsx
const portalRoot = document.getElementById("portal-root");
createPortal(<Tooltip />, portalRoot);
```

### 2.2 SSR safe portal

```jsx
import { useEffect, useState } from "react";
import { createPortal } from "react-dom";

function ClientPortal({ children, selector = "body" }) {
  const [container, setContainer] = useState(null);

  useEffect(() => {
    setContainer(document.querySelector(selector)); // only runs in the browser
  }, [selector]);

  return container ? createPortal(children, container) : null;
}
```

On the server and during hydration it renders `null`, avoiding a mismatch. After mount the portal content appears.

### 2.3 Creating a dedicated container dynamically

```jsx
function usePortalContainer(id = "modal-container") {
  const [el, setEl] = useState(null);

  useEffect(() => {
    let node = document.getElementById(id);
    let created = false;
    if (!node) {
      node = document.createElement("div");
      node.id = id;
      document.body.appendChild(node);
      created = true;
    }
    setEl(node);
    return () => {
      if (created) node.remove(); // clean up on unmount
    };
  }, [id]);

  return el;
}
```

### 2.4 Rendering into a non React node

You can portal into a DOM node managed by a different library, but do not portal into a node that React itself renders and updates (React would fight over children). Use a dedicated empty element.

---

## 3. Building a Modal

### 3.1 First version

```jsx
function Modal({ isOpen, onClose, children }) {
  if (!isOpen) return null;

  return createPortal(
    <div className="backdrop" onClick={onClose}>
      <div className="modal" onClick={(e) => e.stopPropagation()}>
        <button className="close" onClick={onClose} aria-label="Close">x</button>
        {children}
      </div>
    </div>,
    document.body
  );
}

function App() {
  const [open, setOpen] = useState(false);
  return (
    <div style={{ overflow: "hidden", height: 100 }}>  {/* would clip a non-portal modal */}
      <button onClick={() => setOpen(true)}>Open</button>
      <Modal isOpen={open} onClose={() => setOpen(false)}>
        <h2>Hello</h2>
      </Modal>
    </div>
  );
}
```

```css
.backdrop {
  position: fixed;
  inset: 0;
  background: rgb(0 0 0 / 0.5);
  display: grid;
  place-items: center;
  z-index: 1000;
}
.modal {
  background: white;
  padding: 1.5rem;
  border-radius: 8px;
  min-width: 300px;
  max-width: 90vw;
}
```

### 3.2 Production quality modal

Features a good modal needs: close on Escape, close on backdrop click, scroll lock, focus management, `aria` attributes.

```jsx
import { useEffect, useRef, useId } from "react";
import { createPortal } from "react-dom";

function Modal({ isOpen, onClose, title, children }) {
  const dialogRef = useRef(null);
  const previouslyFocused = useRef(null);
  const titleId = useId();

  // Escape key
  useEffect(() => {
    if (!isOpen) return;
    function onKeyDown(e) {
      if (e.key === "Escape") onClose();
      if (e.key === "Tab") trapFocus(e, dialogRef.current);
    }
    document.addEventListener("keydown", onKeyDown);
    return () => document.removeEventListener("keydown", onKeyDown);
  }, [isOpen, onClose]);

  // Scroll lock and focus restore
  useEffect(() => {
    if (!isOpen) return;
    previouslyFocused.current = document.activeElement;
    const original = document.body.style.overflow;
    document.body.style.overflow = "hidden";
    dialogRef.current?.focus();
    return () => {
      document.body.style.overflow = original;
      previouslyFocused.current?.focus(); // return focus to trigger
    };
  }, [isOpen]);

  if (!isOpen) return null;

  return createPortal(
    <div className="backdrop" onMouseDown={(e) => e.target === e.currentTarget && onClose()}>
      <div
        ref={dialogRef}
        role="dialog"
        aria-modal="true"
        aria-labelledby={titleId}
        tabIndex={-1}
        className="modal"
      >
        <h2 id={titleId}>{title}</h2>
        {children}
        <button onClick={onClose}>Close</button>
      </div>
    </div>,
    document.body
  );
}

function trapFocus(e, container) {
  const focusable = container.querySelectorAll(
    'a[href], button:not([disabled]), textarea, input, select, [tabindex]:not([tabindex="-1"])'
  );
  if (!focusable.length) return;
  const first = focusable[0];
  const last = focusable[focusable.length - 1];
  if (e.shiftKey && document.activeElement === first) {
    e.preventDefault();
    last.focus();
  } else if (!e.shiftKey && document.activeElement === last) {
    e.preventDefault();
    first.focus();
  }
}
```

### 3.3 Native dialog alternative

The HTML `<dialog>` element provides focus trapping, Escape handling, the top layer (no z-index problems) and `::backdrop`, often removing the need for a portal.

```jsx
function NativeModal({ isOpen, onClose, children }) {
  const ref = useRef(null);

  useEffect(() => {
    const dialog = ref.current;
    if (isOpen && !dialog.open) dialog.showModal();   // modal with backdrop, top layer
    if (!isOpen && dialog.open) dialog.close();
  }, [isOpen]);

  return (
    <dialog ref={ref} onClose={onClose} onCancel={onClose}>
      {children}
    </dialog>
  );
}
```

With `showModal()` the dialog is promoted to the **top layer**, so it is not clipped by `overflow` or `z-index` of ancestors. The Popover API (`popover` attribute) offers similar behaviour for tooltips and menus.

### 3.4 Animating

Keep the portal mounted during the exit animation:

```jsx
function AnimatedModal({ isOpen, onClose, children }) {
  const [mounted, setMounted] = useState(isOpen);

  useEffect(() => {
    if (isOpen) setMounted(true);
  }, [isOpen]);

  if (!mounted) return null;

  return createPortal(
    <div
      className={`modal ${isOpen ? "enter" : "exit"}`}
      onAnimationEnd={() => { if (!isOpen) setMounted(false); }}
    >
      {children}
    </div>,
    document.body
  );
}
```

---

## 4. Portal Behaviour: Events, Context, and Accessibility

### 4.1 Events bubble through the React tree

A portal's DOM location differs, but **React synthetic events bubble according to the React tree**.

```jsx
function Parent() {
  return (
    <div onClick={() => console.log("Parent got the click")}>
      <Child />
    </div>
  );
}

function Child() {
  return createPortal(
    <button>Click me</button>,    // lives in document.body in the DOM
    document.body
  );
}
// Clicking the button logs "Parent got the click", even though the button
// is not a DOM descendant of the parent div.
```

This is useful (a modal inside a form can submit it, delegated handlers keep working) but can surprise you. Stop it when needed:

```jsx
<div className="modal" onClick={(e) => e.stopPropagation()}>
```

Native DOM listeners (`addEventListener`) follow the **DOM** tree, not the React tree. Mixing the two causes confusing behaviour: for example a "click outside" listener on `document` still sees clicks inside the portal as outside of the trigger's DOM subtree unless you check refs.

### 4.2 Context passes through

```jsx
const ThemeContext = createContext("light");

<ThemeContext value="dark">
  <Modal isOpen>   {/* portal content still reads theme === "dark" */}
    <ThemedText />
  </Modal>
</ThemeContext>
```

Because context follows the React tree, portal content keeps access to providers above. CSS inheritance, in contrast, follows the DOM tree: a modal in `body` will not inherit CSS from the original parent (fonts, CSS variables defined on `#root`, `.dark` class on a wrapper). Put theme classes/variables on `body` or `:root`, or add the class to the portal content.

### 4.3 Forms

A portal button with `type="submit"` is not inside the `<form>` in the DOM, so it will not submit it implicitly. Use `form="formId"` attribute on the button.

```jsx
<form id="edit-form" onSubmit={save}>...</form>
{createPortal(<button type="submit" form="edit-form">Save</button>, document.body)}
```

### 4.4 Accessibility checklist

- `role="dialog"` (or `alertdialog`), `aria-modal="true"`, `aria-labelledby`, `aria-describedby`.
- Move focus into the dialog on open, trap it, restore it on close.
- Close with Escape; ensure there is a visible close button.
- Make background inert: set the `inert` attribute on the app root (`<div id="root" inert>`) or `aria-hidden="true"` while the modal is open.
- Respect `prefers-reduced-motion`.

```jsx
useEffect(() => {
  if (!isOpen) return;
  const root = document.getElementById("root");
  root.inert = true;
  return () => { root.inert = false; };
}, [isOpen]);
```

### 4.5 Stacking contexts

If a portal is attached to `body` and still appears behind something, check `z-index` of other body-level elements. Keep a z-index scale (for example dropdown 1000, modal 1100, toast 1200).

---

## 5. More Portal Use Cases

### 5.1 Tooltip positioned next to a trigger

```jsx
function Tooltip({ text, children }) {
  const triggerRef = useRef(null);
  const [pos, setPos] = useState(null);

  function show() {
    const r = triggerRef.current.getBoundingClientRect();
    setPos({ top: r.bottom + window.scrollY + 6, left: r.left + window.scrollX });
  }

  return (
    <>
      <span
        ref={triggerRef}
        onMouseEnter={show}
        onMouseLeave={() => setPos(null)}
        onFocus={show}
        onBlur={() => setPos(null)}
      >
        {children}
      </span>
      {pos &&
        createPortal(
          <div role="tooltip" style={{ position: "absolute", ...pos }} className="tooltip">
            {text}
          </div>,
          document.body
        )}
    </>
  );
}
```

For robust positioning (flipping, collision detection) use Floating UI (`@floating-ui/react`) or Radix UI, which use portals under the hood.

### 5.2 Toast notifications

```jsx
const ToastContext = createContext(null);

function ToastProvider({ children }) {
  const [toasts, setToasts] = useState([]);

  const push = useCallback((message) => {
    const id = crypto.randomUUID();
    setToasts((t) => [...t, { id, message }]);
    setTimeout(() => setToasts((t) => t.filter((x) => x.id !== id)), 3000);
  }, []);

  return (
    <ToastContext value={push}>
      {children}
      {createPortal(
        <div className="toast-stack" aria-live="polite">
          {toasts.map((t) => <div key={t.id} className="toast">{t.message}</div>)}
        </div>,
        document.body
      )}
    </ToastContext>
  );
}

const useToast = () => use(ToastContext);
```

### 5.3 Dropdowns and context menus

Dropdowns inside tables, scroll containers or `overflow: hidden` parents should be portalled and positioned with coordinates.

### 5.4 Rendering into an iframe or another window

```jsx
function IframePortal({ children }) {
  const [node, setNode] = useState(null);

  return (
    <iframe ref={(el) => setNode(el?.contentDocument?.body ?? null)} title="preview">
      {node && createPortal(children, node)}
    </iframe>
  );
}
```

Useful for previews with isolated CSS (editors, design tools). Remember styles of the host document are not inherited inside the iframe.

### 5.5 Integrating non React widgets

Render React content into a DOM node created by a third party (map popups, legacy libraries):

```jsx
function MapPopup({ marker }) {
  const container = useMemo(() => document.createElement("div"), []);
  useEffect(() => {
    marker.bindPopup(container).openPopup();
    return () => marker.unbindPopup();
  }, [marker, container]);
  return createPortal(<PopupContent />, container);
}
```

---

## 6. Composition over Inheritance

React favours **composition**: build complex components by combining simple ones, not by extending classes.

```jsx
// Specialization via props, not inheritance
function Button({ variant = "primary", ...props }) {
  return <button className={`btn btn-${variant}`} {...props} />;
}

function DangerButton(props) {
  return <Button variant="danger" {...props} />;
}
```

Techniques for composition (each covered below): `children`, slots, compound components, render props, HOCs, hooks.

The guiding principles:

1. Components should do **one job**.
2. Pass **data and behaviour** through props, **structure** through `children`/slots.
3. Prefer **inversion of control**: the caller decides what to render; the component provides the behaviour.
4. Avoid prop drilling by composing (pass elements down) before reaching for context.

### 6.1 Avoiding prop drilling with composition

```jsx
// Drilling: user passed through Layout and Sidebar just to reach Avatar
<Layout user={user} />

// Composition: build the element where the data is, pass the element
function Page({ user }) {
  return <Layout sidebar={<Sidebar avatar={<Avatar user={user} />} />} />;
}
```

`Layout` and `Sidebar` no longer know about `user`.

---

## 7. Children and Slots

### 7.1 children

```jsx
function Card({ children }) {
  return <div className="card">{children}</div>;
}

<Card>
  <h2>Title</h2>
  <p>Any content.</p>
</Card>
```

### 7.2 Named slots via props

When a component has multiple distinct regions, accept JSX in named props.

```jsx
function PageLayout({ header, sidebar, footer, children }) {
  return (
    <div className="layout">
      <header>{header}</header>
      <aside>{sidebar}</aside>
      <main>{children}</main>
      {footer && <footer>{footer}</footer>}
    </div>
  );
}

<PageLayout
  header={<NavBar />}
  sidebar={<Filters />}
  footer={<Copyright />}
>
  <ProductList />
</PageLayout>
```

Benefits: parent components of `PageLayout` content control rendering and state; `PageLayout` re-renders cheaply and does not need to know the content.

### 7.3 Children as a function

See render props (section 9).

### 7.4 Working with children: React.Children and cloneElement

```jsx
import { Children, cloneElement, isValidElement } from "react";

function ButtonGroup({ children, size }) {
  return (
    <div className="group">
      {Children.map(children, (child) =>
        isValidElement(child) ? cloneElement(child, { size }) : child
      )}
    </div>
  );
}

<ButtonGroup size="sm">
  <Button>One</Button>
  <Button>Two</Button>
</ButtonGroup>
```

`Children` and `cloneElement` are brittle (breaks when children are wrapped in another component or fragment). The React docs recommend alternatives: context-based compound components, render props, or passing data explicitly. Use them sparingly.

### 7.5 Specialised slot components

```jsx
function Dialog({ children }) {
  return <div className="dialog">{children}</div>;
}
Dialog.Title = ({ children }) => <h2>{children}</h2>;
Dialog.Body = ({ children }) => <div className="body">{children}</div>;
Dialog.Actions = ({ children }) => <div className="actions">{children}</div>;

<Dialog>
  <Dialog.Title>Delete file?</Dialog.Title>
  <Dialog.Body>This cannot be undone.</Dialog.Body>
  <Dialog.Actions>
    <button>Cancel</button>
    <button>Delete</button>
  </Dialog.Actions>
</Dialog>
```

### 7.6 Polymorphic components: the "as" prop and asChild

```jsx
function Text({ as: Component = "p", children, ...rest }) {
  return <Component {...rest}>{children}</Component>;
}

<Text as="h1">Heading</Text>
<Text as="span">Inline</Text>
<Text as={Link} to="/home">Router link styled as text</Text>
```

Radix UI popularised `asChild`, where the component merges its props and behaviour onto its single child element instead of rendering its own DOM node (via its `Slot` utility).

```jsx
<Button asChild>
  <a href="/docs">Docs</a>   {/* renders an <a> with Button's styles/behaviour */}
</Button>
```

---

## 8. Compound Components

A set of components that **work together** and share **implicit state**, such as `<select>` and `<option>`. The parent owns the state and exposes it via **context**; children consume it.

### 8.1 Tabs example

```jsx
import { createContext, use, useState, useId } from "react";

const TabsContext = createContext(null);

function useTabs() {
  const ctx = use(TabsContext);
  if (!ctx) throw new Error("Tabs components must be used inside <Tabs>");
  return ctx;
}

function Tabs({ defaultValue, children }) {
  const [value, setValue] = useState(defaultValue);
  const baseId = useId();
  return (
    <TabsContext value={{ value, setValue, baseId }}>
      <div className="tabs">{children}</div>
    </TabsContext>
  );
}

function TabList({ children }) {
  return <div role="tablist">{children}</div>;
}

function Tab({ value, children }) {
  const ctx = useTabs();
  const selected = ctx.value === value;
  return (
    <button
      role="tab"
      id={`${ctx.baseId}-tab-${value}`}
      aria-selected={selected}
      aria-controls={`${ctx.baseId}-panel-${value}`}
      tabIndex={selected ? 0 : -1}
      onClick={() => ctx.setValue(value)}
    >
      {children}
    </button>
  );
}

function TabPanel({ value, children }) {
  const ctx = useTabs();
  if (ctx.value !== value) return null;
  return (
    <div
      role="tabpanel"
      id={`${ctx.baseId}-panel-${value}`}
      aria-labelledby={`${ctx.baseId}-tab-${value}`}
    >
      {children}
    </div>
  );
}

Tabs.List = TabList;
Tabs.Tab = Tab;
Tabs.Panel = TabPanel;
```

Usage reads like HTML, and the consumer controls layout and content freely:

```jsx
<Tabs defaultValue="profile">
  <Tabs.List>
    <Tabs.Tab value="profile">Profile</Tabs.Tab>
    <Tabs.Tab value="billing">Billing</Tabs.Tab>
  </Tabs.List>

  <Tabs.Panel value="profile"><ProfileForm /></Tabs.Panel>
  <Tabs.Panel value="billing"><BillingForm /></Tabs.Panel>
</Tabs>
```

### 8.2 Why compound components

- **Flexible API**: reorder, wrap, or omit parts without a pile of props (`tabsPosition`, `renderTabHeader`, ...).
- **Implicit state sharing**: no prop drilling between parts.
- **Separation of concerns**: markup is controlled by the consumer.
- **Consistent API**: parts are namespaced (`Tabs.Tab`).

Compare with a prop-heavy "configuration" API:

```jsx
// Inflexible: every new need requires a new prop
<Tabs tabs={[{ id: "a", label: "A", content: <A /> }]} iconPosition="left" />
```

### 8.3 Accordion with controlled value

```jsx
const AccordionContext = createContext(null);
const ItemContext = createContext(null);

function Accordion({ type = "single", children }) {
  const [open, setOpen] = useState([]);
  const toggle = (id) =>
    setOpen((prev) =>
      prev.includes(id)
        ? prev.filter((x) => x !== id)
        : type === "single" ? [id] : [...prev, id]
    );
  return (
    <AccordionContext value={{ open, toggle }}>
      <div>{children}</div>
    </AccordionContext>
  );
}

function Item({ id, children }) {
  return <ItemContext value={id}><div className="item">{children}</div></ItemContext>;
}

function Trigger({ children }) {
  const { open, toggle } = use(AccordionContext);
  const id = use(ItemContext);
  return (
    <button aria-expanded={open.includes(id)} onClick={() => toggle(id)}>
      {children}
    </button>
  );
}

function Content({ children }) {
  const { open } = use(AccordionContext);
  const id = use(ItemContext);
  return open.includes(id) ? <div>{children}</div> : null;
}

Accordion.Item = Item;
Accordion.Trigger = Trigger;
Accordion.Content = Content;
```

### 8.4 Pitfalls

- Child parts used outside the parent: throw a descriptive error (as in `useTabs`).
- Context value identity: `value={{ ... }}` creates a new object each render, re-rendering all consumers. Memoize for large trees:

```jsx
const ctx = useMemo(() => ({ value, setValue, baseId }), [value, baseId]);
```

- Do not over-split context: separate state and dispatch contexts if performance matters.
- Real libraries (Radix UI, Headless UI, React Aria, Ark UI) implement accessible compound components; prefer them over hand rolled for complex widgets.

### 8.5 Compound components with the older cloneElement approach

```jsx
function Toggle({ children }) {
  const [on, setOn] = useState(false);
  return Children.map(children, (child) =>
    cloneElement(child, { on, toggle: () => setOn((o) => !o) })
  );
}
```

Works only for **direct** children; context-based version works at any depth.

---

## 9. Render Props

A **render prop** is a prop whose value is a function that returns JSX. The component handles the logic; the caller decides what to render.

### 9.1 Basic example: mouse position

```jsx
function MouseTracker({ children }) {
  const [pos, setPos] = useState({ x: 0, y: 0 });

  return (
    <div style={{ height: "100vh" }} onMouseMove={(e) => setPos({ x: e.clientX, y: e.clientY })}>
      {children(pos)}   {/* children as a function */}
    </div>
  );
}

<MouseTracker>
  {({ x, y }) => <p>Mouse at {x}, {y}</p>}
</MouseTracker>
```

A named prop (`render`) is equivalent:

```jsx
<MouseTracker render={({ x, y }) => <Cursor x={x} y={y} />} />
```

### 9.2 Practical examples

**List with custom rows**

```jsx
function List({ items, renderItem, renderEmpty = () => <p>No items</p> }) {
  if (items.length === 0) return renderEmpty();
  return <ul>{items.map((item, i) => <li key={item.id ?? i}>{renderItem(item, i)}</li>)}</ul>;
}

<List
  items={users}
  renderItem={(u) => <><Avatar src={u.avatar} /> {u.name}</>}
  renderEmpty={() => <EmptyState />}
/>
```

**Data loader**

```jsx
function Fetch({ url, children }) {
  const [state, setState] = useState({ status: "loading" });

  useEffect(() => {
    const controller = new AbortController();
    setState({ status: "loading" });
    fetch(url, { signal: controller.signal })
      .then((r) => r.json())
      .then((data) => setState({ status: "success", data }))
      .catch((error) => {
        if (error.name !== "AbortError") setState({ status: "error", error });
      });
    return () => controller.abort();
  }, [url]);

  return children(state);
}

<Fetch url="/api/users">
  {({ status, data, error }) => {
    if (status === "loading") return <Spinner />;
    if (status === "error") return <p>{error.message}</p>;
    return <UserList users={data} />;
  }}
</Fetch>
```

**Virtualized list libraries, Formik, Downshift, React Router (older), and React Spring** historically exposed render props.

### 9.3 Downsides

1. **Callback nesting ("callback hell")** when combining many:

```jsx
<Auth>{(user) =>
  <Theme>{(theme) =>
    <Locale>{(locale) => <Page user={user} theme={theme} locale={locale} />}</Locale>
  }</Theme>
}</Auth>
```

2. A new inline function is created each render, which breaks `React.memo`/`PureComponent` optimizations of the receiving component unless memoized with `useCallback`.
3. Harder to read than hooks.

Today most logic-sharing render props have been replaced by **custom hooks** (section 11). Render props remain useful when the component must **render something in a specific place with caller-supplied content** (list rows, virtualization, form field libraries like React Hook Form's `<Controller render>`, headless UI components).

---

## 10. Higher Order Components

A **HOC** is a function that takes a component and returns a new component with extra behaviour: `const Enhanced = withSomething(Component)`.

### 10.1 Basic HOC

```jsx
function withLoading(Component) {
  function WithLoading({ isLoading, ...props }) {
    if (isLoading) return <Spinner />;
    return <Component {...props} />;
  }
  WithLoading.displayName = `withLoading(${Component.displayName || Component.name || "Component"})`;
  return WithLoading;
}

const UserListWithLoading = withLoading(UserList);

<UserListWithLoading isLoading={loading} users={users} />
```

### 10.2 Auth guard HOC

```jsx
function withAuth(Component, { redirectTo = "/login" } = {}) {
  return function Authenticated(props) {
    const { user, ready } = useAuth();
    if (!ready) return <Spinner />;
    if (!user) return <Navigate to={redirectTo} replace />;
    return <Component {...props} user={user} />;
  };
}

const Dashboard = withAuth(function Dashboard({ user }) {
  return <h1>Welcome {user.name}</h1>;
});
```

### 10.3 Injecting props

```jsx
function withWindowSize(Component) {
  return function WithWindowSize(props) {
    const [size, setSize] = useState({ w: innerWidth, h: innerHeight });
    useEffect(() => {
      const onResize = () => setSize({ w: innerWidth, h: innerHeight });
      window.addEventListener("resize", onResize);
      return () => window.removeEventListener("resize", onResize);
    }, []);
    return <Component {...props} windowSize={size} />;
  };
}
```

### 10.4 Composing HOCs

```jsx
const enhance = compose(withAuth, withTheme, withLogger("Dashboard"));
export default enhance(Dashboard);

// compose from scratch:
const compose = (...fns) => (x) => fns.reduceRight((acc, fn) => fn(acc), x);
```

### 10.5 HOC rules and conventions

1. **Do not mutate** the wrapped component; wrap it.
2. **Pass through unrelated props** (`{...props}`).
3. **Set `displayName`** for DevTools and error messages.
4. **Do not create HOCs inside render**; each render would produce a new component type and remount the subtree:

```jsx
function Parent() {
  const Enhanced = withAuth(Child);  // WRONG: new type each render, state is lost
  return <Enhanced />;
}
```

5. **Hoist statics** (`hoist-non-react-statics`) if the wrapped component has static methods you need to expose.
6. **Forward refs**: refs are not props in older React, so a HOC must use `forwardRef` to pass them (in React 19, `ref` is a prop and is passed through `{...props}` for function components).
7. Keep prop name collisions in mind: a HOC injecting `user` may overwrite a `user` prop passed by the caller.

### 10.6 Where HOCs still appear

- Library APIs: `connect` (react-redux older), `withRouter` (React Router v5), `React.memo`, `React.forwardRef` (technically HOCs), `withErrorBoundary`, `observer` (MobX), `styled(Component)`.
- Cross cutting concerns applied to many components in one place (auth, analytics, feature flags).
- Class components, which cannot use hooks.

### 10.7 Downsides

- "Wrapper hell" in DevTools.
- Implicit prop injection: it is unclear where a prop came from.
- Name collisions and static typing complexity.
- Hooks achieve the same with less ceremony.

---

## 11. Custom Hooks as the Modern Alternative

Most uses of render props and HOCs for **logic reuse** are now custom hooks.

```jsx
// Render prop version replaced by:
function useMouse() {
  const [pos, setPos] = useState({ x: 0, y: 0 });
  useEffect(() => {
    const handler = (e) => setPos({ x: e.clientX, y: e.clientY });
    window.addEventListener("mousemove", handler);
    return () => window.removeEventListener("mousemove", handler);
  }, []);
  return pos;
}

function Cursor() {
  const { x, y } = useMouse();
  return <p>{x}, {y}</p>;
}
```

```jsx
// HOC version replaced by:
function Dashboard() {
  const { user } = useAuth();
  if (!user) return <Navigate to="/login" replace />;
  return <h1>Welcome {user.name}</h1>;
}
```

Comparison:

| Concern | Hooks | Render props | HOCs | Compound components |
|---------|-------|--------------|------|---------------------|
| Share stateful logic | Best | OK | OK | Not the aim |
| Share UI structure | No | Yes | Limited | Best |
| Nesting | None | Callback nesting | Wrapper nesting | Natural JSX |
| Data origin visible | Yes | Yes | No (implicit props) | Yes |
| Works in classes | No | Yes | Yes | Yes |

---

## 12. Controlled vs Uncontrolled Components

This distinction is about **who owns the state** of a form element or a reusable component.

### 12.1 Uncontrolled input

The **DOM** keeps the value. You read it when needed using a ref or `FormData`.

```jsx
function UncontrolledForm() {
  const inputRef = useRef(null);

  function handleSubmit(e) {
    e.preventDefault();
    console.log(inputRef.current.value);   // read on demand
  }

  return (
    <form onSubmit={handleSubmit}>
      <input ref={inputRef} defaultValue="Initial" />   {/* defaultValue, not value */}
      <button>Send</button>
    </form>
  );
}

// Even simpler with FormData and a form action
function Form() {
  function action(formData) {
    console.log(Object.fromEntries(formData));
  }
  return (
    <form action={action}>
      <input name="email" defaultValue="" />
      <button>Send</button>
    </form>
  );
}
```

### 12.2 Controlled input

**React state** is the single source of truth. The input displays `value` and reports changes with `onChange`.

```jsx
function ControlledForm() {
  const [email, setEmail] = useState("");

  return (
    <form onSubmit={(e) => { e.preventDefault(); save(email); }}>
      <input value={email} onChange={(e) => setEmail(e.target.value)} />
      <p>You typed: {email}</p>
      <button disabled={!email.includes("@")}>Send</button>
    </form>
  );
}
```

Because React controls the value you can: validate on every keystroke, format (uppercase, phone masks), disable buttons conditionally, and keep several inputs synchronized.

### 12.3 Comparison

| Aspect | Controlled | Uncontrolled |
|--------|------------|--------------|
| Source of truth | React state | DOM |
| Props | `value` + `onChange` | `defaultValue`, `ref` |
| Re-renders | On every keystroke | None while typing |
| Instant validation / masking | Easy | Harder |
| Simplicity for basic forms | More code | Less code |
| File input | Always uncontrolled | `<input type="file" />` |
| Integration with non-React code | Harder | Easier |
| Performance with huge forms | May need optimization | Cheaper |

Libraries: **React Hook Form** uses uncontrolled inputs (via refs) for performance; **Formik** uses controlled ones.

### 12.4 Switching between them (warning)

```jsx
// Warning: A component is changing an uncontrolled input to be controlled.
const [name, setName] = useState();          // undefined at first -> uncontrolled
<input value={name} onChange={...} />        // becomes controlled later

// Fix: always provide a defined value
const [name, setName] = useState("");
```

Also: a `value` without `onChange` makes the input read-only (React warns); use `readOnly` or `defaultValue`.

### 12.5 Other form elements

```jsx
<textarea value={text} onChange={(e) => setText(e.target.value)} />
<select value={choice} onChange={(e) => setChoice(e.target.value)}>
  <option value="a">A</option>
  <option value="b">B</option>
</select>
<input type="checkbox" checked={on} onChange={(e) => setOn(e.target.checked)} />  {/* checked, not value */}
<input type="radio" checked={size === "m"} onChange={() => setSize("m")} />
```

### 12.6 Controlled vs uncontrolled for custom components

The same idea applies to your own reusable components (Tabs, Accordion, Dialog, Combobox).

- **Controlled**: the parent passes `value`/`open` and `onChange`/`onOpenChange`.
- **Uncontrolled**: the component keeps internal state, initialised by `defaultValue`/`defaultOpen`.

```jsx
// Controlled usage
const [tab, setTab] = useState("a");
<Tabs value={tab} onValueChange={setTab}>...</Tabs>

// Uncontrolled usage
<Tabs defaultValue="a">...</Tabs>
```

### 12.7 "Fully uncontrolled with a key" pattern

To reset an uncontrolled component or its internal state when some identity changes, change its `key`:

```jsx
<ProfileForm key={user.id} defaultValues={user} />
```

When `user.id` changes, React remounts the form so inner state resets (preferred over syncing with `useEffect`).

---

## 13. Hybrid Components and State Reducers

Good reusable components support **both** modes. Implement a `useControllableState` hook:

```jsx
function useControllableState({ value, defaultValue, onChange }) {
  const isControlled = value !== undefined;
  const [internal, setInternal] = useState(defaultValue);
  const current = isControlled ? value : internal;

  const setValue = useCallback(
    (next) => {
      const resolved = typeof next === "function" ? next(current) : next;
      if (!isControlled) setInternal(resolved);
      onChange?.(resolved);
    },
    [isControlled, current, onChange]
  );

  return [current, setValue];
}
```

Using it:

```jsx
function Toggle({ on, defaultOn = false, onChange }) {
  const [isOn, setIsOn] = useControllableState({
    value: on,
    defaultValue: defaultOn,
    onChange,
  });
  return (
    <button role="switch" aria-checked={isOn} onClick={() => setIsOn(!isOn)}>
      {isOn ? "ON" : "OFF"}
    </button>
  );
}

<Toggle />                                       {/* uncontrolled */}
<Toggle on={flag} onChange={setFlag} />          {/* controlled */}
```

Rules:

1. Decide the mode **once**, at mount; warn in development if it flips (`value` going from undefined to defined).
2. Always call `onChange`, even when uncontrolled, so parents can observe.
3. Name props consistently: `value`/`defaultValue`/`onValueChange`, `open`/`defaultOpen`/`onOpenChange`.

### 13.1 State reducer pattern (inversion of control)

Let consumers intercept state transitions of a component.

```jsx
function toggleReducer(state, action) {
  switch (action.type) {
    case "toggle": return { on: !state.on };
    case "reset": return { on: action.initialOn };
    default: throw new Error(`Unknown action ${action.type}`);
  }
}

function useToggle({ initialOn = false, reducer = toggleReducer } = {}) {
  const [state, dispatch] = useReducer(reducer, { on: initialOn });
  return {
    on: state.on,
    toggle: () => dispatch({ type: "toggle" }),
    reset: () => dispatch({ type: "reset", initialOn }),
  };
}

// Consumer: prevent turning on more than 3 times
function App() {
  const clicks = useRef(0);
  const { on, toggle } = useToggle({
    reducer(state, action) {
      const next = toggleReducer(state, action);
      if (action.type === "toggle" && next.on) {
        clicks.current += 1;
        if (clicks.current > 3) return state; // veto the change
      }
      return next;
    },
  });
  return <button onClick={toggle}>{on ? "ON" : "OFF"}</button>;
}
```

### 13.2 Prop getters

Return props to spread onto elements so consumers can compose their own handlers:

```jsx
function useToggle() {
  const [on, setOn] = useState(false);
  const getTogglerProps = ({ onClick, ...props } = {}) => ({
    "aria-pressed": on,
    onClick: (e) => { onClick?.(e); setOn((o) => !o); },
    ...props,
  });
  return { on, getTogglerProps };
}

const { on, getTogglerProps } = useToggle();
<button {...getTogglerProps({ onClick: () => analytics.track("toggle") })}>
  {on ? "ON" : "OFF"}
</button>
```

---

## 14. Choosing a Pattern

| Situation | Pattern |
|-----------|---------|
| Wrap arbitrary content | `children` |
| Layout with several regions | Named slot props |
| UI made of related parts sharing state (tabs, menu, accordion, select) | Compound components + context |
| Reuse stateful logic (no UI) | Custom hook |
| Caller must supply markup per item or per state | Render props |
| Cross cutting wrapper for many components, class components, or library APIs | HOC |
| Render outside the DOM hierarchy (modal, tooltip, toast) | Portal |
| Component state owned by parent or by itself | Controlled and/or uncontrolled with defaults |
| Let consumers customize behaviour deeply | State reducer, prop getters |
| Custom root element (link vs button) | `as` or `asChild` |

Questions to ask:

1. Is it **logic** or **UI** that I am sharing?
2. Should the consumer control **markup**, **state**, or **both**?
3. Do I need to escape the **DOM** hierarchy but keep the **React** hierarchy?

---

## 15. Common Mistakes

1. **Portal target not found**: `document.getElementById` returns `null` (SSR or before mount). Create the portal after mount.
2. **Forgetting CSS inheritance differs**: portal content does not inherit styles of the original parent.
3. **Surprise event bubbling** from portal to React ancestors (clicking in a modal triggers parent handlers). Stop propagation intentionally.
4. **Missing focus management** and `aria-modal` on modals; no Escape key; no scroll lock.
5. **Leaving a modal open and unrendered**: unmounting content on close loses state; hide it visually if state must be kept.
6. **Defining a HOC or `lazy` inside render**: creates a new component type each time and remounts.
7. **Compound children used outside their parent** with no helpful error.
8. **Unmemoized context value** causing every consumer to re-render.
9. **Cloning children** with `cloneElement` when context would be more robust.
10. **Mixing controlled and uncontrolled** modes: switching from `undefined` to defined `value`.
11. **`value` without `onChange`** on an input (read-only input warning).
12. **Using `defaultValue` and expecting updates**: it only applies at mount; use `key` or controlled input to reset.
13. **Render props defined inline passed to memoized children**: breaks memoization; use `useCallback` if it matters.
14. **Prop name collisions in HOCs**, and not passing through unknown props.
15. **Overengineering**: reach for plain props and children first.

---

## Quick Cheat Sheet

```jsx
// Portal
import { createPortal } from "react-dom";
createPortal(<Modal />, document.body);
// DOM: elsewhere. React tree: same place (context, events bubble through React tree)

// Slots
<Layout header={<Nav />} sidebar={<Menu />}>{content}</Layout>

// Compound
<Tabs defaultValue="a"><Tabs.List><Tabs.Tab value="a" /></Tabs.List><Tabs.Panel value="a" /></Tabs>

// Render prop
<Mouse>{({ x, y }) => <Dot x={x} y={y} />}</Mouse>

// HOC
const Safe = withAuth(Page);       // wrapper: pass props through, set displayName

// Controlled vs uncontrolled
<input value={v} onChange={(e) => setV(e.target.value)} />   // controlled
<input defaultValue="x" ref={ref} />                         // uncontrolled
<Comp key={id} />                                            // reset by key
```

| Pattern | Use for | Watch out for |
|---------|---------|---------------|
| Portal | Modals, tooltips, toasts, menus | SSR, a11y, CSS inheritance, event bubbling |
| Children | Generic containers | Overusing `Children.map`/`cloneElement` |
| Slots | Multi-region layouts | Too many props |
| Compound | Related UI parts | Context value identity |
| Render props | Caller-defined rendering | Nesting, inline function identity |
| HOC | Cross cutting wrappers | Wrapper hell, name collisions, not in render |
| Custom hooks | Logic reuse | Not for UI structure |
| Controlled | Validation, formatting | Re-render cost |
| Uncontrolled | Simple/perf-sensitive forms | Harder live validation |

---

## Practice Questions

1. What problem do portals solve, and what does `createPortal` take as arguments?
2. Does a click inside a portal bubble to React ancestors? To DOM ancestors? Explain the difference.
3. Why might CSS from a parent not apply to portal content, while context still works?
4. List five things a production quality modal needs beyond rendering a div in a portal.
5. How do compound components share state between the parent and its parts?
6. What is a render prop, and why have hooks replaced many uses of it?
7. Write the signature of a HOC and name three rules for writing one.
8. What is the difference between a controlled and an uncontrolled input? Which attributes does each use?
9. How would you make a reusable component support both controlled and uncontrolled usage?
10. How can you reset an uncontrolled form's internal state when the edited record changes?

<details>
<summary>Answers</summary>

1. Portals render a React subtree into a DOM node outside the parent's DOM hierarchy, so content such as modals, tooltips and dropdowns is not clipped by `overflow: hidden` or trapped in a stacking context. `createPortal(children, domNode, key?)` takes the children to render, an existing DOM node as the target, and an optional key.

2. Synthetic React events bubble through the **React tree**, so React ancestors (the component that rendered the portal) receive the event even though the DOM node lives elsewhere. Native DOM listeners follow the **DOM tree**, so DOM ancestors of the original location do not see it. Use `stopPropagation` when you do not want the React bubbling.

3. CSS inheritance and selectors follow the DOM tree, and the portal content sits under a different DOM parent (such as `body`). React context follows the React tree, so providers above the portal call site still apply.

4. Examples: focus moved into the dialog on open and restored on close; focus trap; close with Escape; close on backdrop click; body scroll lock; `role="dialog"`, `aria-modal`, `aria-labelledby`; making background inert; exit animation handling; SSR safe mounting.

5. The parent component holds the state and provides it through React context; the child parts read the context with `use`/`useContext` (older versions used `cloneElement`), so they work at any nesting depth without prop drilling.

6. A render prop is a function prop (often `children`) that the component calls to know what to render, giving the consumer control over markup while the component supplies state/behaviour. Custom hooks now share stateful logic without nesting callbacks or extra component layers, so render props remain mainly for caller-defined rendering regions (list items, headless components).

7. `function withX(Component) { return function Wrapped(props) { return <Component {...props} extra={...} />; }; }`. Rules: do not mutate the original component; pass through unrelated props; set `displayName`; never create the HOC inside render; forward refs and hoist statics when necessary.

8. A controlled input has its value owned by React state, using `value` (or `checked`) plus `onChange`. An uncontrolled input keeps its value in the DOM, using `defaultValue` (or `defaultChecked`) and a `ref` or `FormData` to read it.

9. Accept `value`, `defaultValue`, and `onChange` props. If `value !== undefined` use it (controlled), otherwise use internal state seeded with `defaultValue`. Always call `onChange`. A `useControllableState` hook encapsulates this.

10. Give the component a `key` tied to the record identity, such as `<Form key={record.id} defaultValues={record} />`. A changed key remounts the component, discarding its internal state and re-applying `defaultValue`s.

</details>
