# React JSX

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What is JSX](#1-what-is-jsx)
2. [Basic JSX Rules](#2-basic-jsx-rules)
3. [Embedding Expressions](#3-embedding-expressions)
4. [Attributes and Props in JSX](#4-attributes-and-props-in-jsx)
5. [className, htmlFor, and Other Renamed Attributes](#5-classname-htmlfor-and-other-renamed-attributes)
6. [Style Objects](#6-style-objects)
7. [Fragments](#7-fragments)
8. [Conditional Rendering in JSX](#8-conditional-rendering-in-jsx)
9. [Rendering Lists and Keys](#9-rendering-lists-and-keys)
10. [Spread Props](#10-spread-props)
11. [Children and Component Tags](#11-children-and-component-tags)
12. [Event Handlers in JSX](#12-event-handlers-in-jsx)
13. [How JSX is Compiled](#13-how-jsx-is-compiled)
14. [Security and Escaping](#14-security-and-escaping)
15. [Whitespace and Comments](#15-whitespace-and-comments)
16. [Common Mistakes](#16-common-mistakes)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. What is JSX

**JSX** (JavaScript XML) is a syntax extension for JavaScript that lets you write HTML like markup inside JavaScript. It is not understood by browsers directly: a build tool (Babel, SWC, esbuild, TypeScript) compiles it to ordinary JavaScript function calls.

```jsx
const element = <h1 className="title">Hello, React!</h1>;
```

Why JSX exists:

- Rendering logic and markup are tightly related (what to show depends on data), so React keeps them together in a component instead of separating "templates" and "logic" into different files.
- You get the full power of JavaScript (variables, functions, loops) inside the markup, with editor support and compile time syntax errors.
- JSX is optional (you can call `createElement` directly) but almost every React project uses it.

A JSX expression produces a **React element**: a plain JavaScript object describing what to render.

```jsx
function Welcome() {
  return (
    <section>
      <h1>Welcome</h1>
      <p>This is JSX.</p>
    </section>
  );
}
```

JSX is not HTML. It looks similar but follows JavaScript rules, so some attribute names differ, every tag must be closed, and you can only return one root element.

---

## 2. Basic JSX Rules

### Rule 1: Return a single root element

A function can return only one value, so multiple siblings must be wrapped.

```jsx
// Wrong: adjacent JSX elements
function Bad() {
  return (
    <h1>Title</h1>
    <p>Text</p>
  );
}

// Correct: wrap in a parent element or a Fragment
function Good() {
  return (
    <>
      <h1>Title</h1>
      <p>Text</p>
    </>
  );
}
```

### Rule 2: Close every tag

```jsx
<input type="text" />   // self closing
<img src="a.png" alt="" />
<br />
<MyComponent />         // components can be self closing too
<div></div>             // or have an explicit closing tag
```

HTML allows `<br>` and `<input>`; JSX requires `<br />` and `<input />`.

### Rule 3: Use camelCase for most attributes

HTML attribute names become JavaScript property names: `onclick` becomes `onClick`, `tabindex` becomes `tabIndex`, `maxlength` becomes `maxLength`, `readonly` becomes `readOnly`. Exceptions: `aria-*` and `data-*` keep their dashes.

```jsx
<input
  type="text"
  maxLength={20}
  readOnly
  tabIndex={0}
  aria-label="Name"
  data-testid="name-input"
/>
```

### Rule 4: Wrap multi line JSX in parentheses

```jsx
function Card() {
  // Without parentheses, "return" followed by a newline would return undefined (automatic semicolon insertion)
  return (
    <div className="card">
      <h2>Title</h2>
    </div>
  );
}
```

### Rule 5: Component names start with an uppercase letter

```jsx
<div />      // lowercase: built-in HTML element (string type "div")
<Profile />  // uppercase: a component (a variable that must be in scope)
<profile />  // lowercase: React looks for an HTML tag named "profile", not your component
```

Namespaced and member expressions are valid:

```jsx
<Menu.Item />        // property of an object: member expression
// XML namespace names (svg:rect) are not supported in JSX; SVG attributes use camelCase, e.g. xlinkHref, strokeWidth
```

### Rule 6: JSX values must be expressions

Inside braces you can place any JavaScript **expression** (something that produces a value), not a **statement** (`if`, `for`, `switch`, variable declarations).

---

## 3. Embedding Expressions

Curly braces `{}` open a "window into JavaScript".

### In text content

```jsx
function Profile() {
  const name = "Asha";
  const age = 29;
  return (
    <p>
      {name} is {age} years old. Next year: {age + 1}. Upper: {name.toUpperCase()}.
    </p>
  );
}
```

### Function calls and method results

```jsx
function formatPrice(value) {
  return `$${value.toFixed(2)}`;
}

function Price({ amount }) {
  return <span>{formatPrice(amount)}</span>;
}
```

### What gets rendered

| Value            | Rendered output                      |
| ---------------- | ------------------------------------ |
| string, number   | The text                             |
| `true`, `false`  | Nothing                              |
| `null`           | Nothing                              |
| `undefined`      | Nothing (but a component returning `undefined` is allowed since React 18) |
| array            | Each item rendered in order          |
| JSX element      | The element                          |
| plain object     | **Error**: "Objects are not valid as a React child" |
| `0`, `NaN`       | The text `0` or `NaN` (a classic bug, see section 8) |
| `bigint`         | The number as text                   |

```jsx
<p>{true}</p>      {/* renders <p></p> */}
<p>{null}</p>      {/* renders <p></p> */}
<p>{0}</p>         {/* renders <p>0</p> */}
<p>{[1, 2, 3]}</p> {/* renders 123 */}
// <p>{{ a: 1 }}</p>  throws: Objects are not valid as a React child
// <p>{JSON.stringify({ a: 1 })}</p> works: renders {"a":1}
```

### Expressions only, not statements

```jsx
// Wrong
<p>{ if (ok) { "yes" } }</p>
<p>{ const x = 5 }</p>

// Correct: use expressions such as the ternary operator, && or a helper variable computed before return
<p>{ok ? "yes" : "no"}</p>
```

### Computing before return

For complex logic compute values above the `return`:

```jsx
function Status({ user }) {
  let label;
  if (!user) label = "Guest";
  else if (user.isAdmin) label = "Admin";
  else label = "Member";

  return <p>Role: {label}</p>;
}
```

### Immediately invoked function (rare)

```jsx
<div>
  {(() => {
    if (loading) return <Spinner />;
    return <Content />;
  })()}
</div>
```

Prefer extracting a small component or variable instead.

### Double braces

`{{ }}` is not special syntax. It is a JavaScript object literal inside JSX braces. You see it most with `style`:

```jsx
<div style={{ color: "red" }} /> // outer braces: JSX expression, inner braces: object
```

---

## 4. Attributes and Props in JSX

Attributes are passed to elements and components as an object called **props**.

### String literals versus expressions

```jsx
<img src="/logo.png" alt="Logo" />       // string literal in quotes
<img src={logoUrl} alt={`${name} logo`} /> // expression in braces
```

Do not combine quotes and braces: `src="{url}"` passes the literal text `{url}`.

### Non string values must use braces

```jsx
<Counter initial={0} />          // number
<Toggle enabled={true} />        // boolean
<List items={["a", "b"]} />      // array
<Chart options={{ legend: false }} /> // object
<Button onClick={handleClick} /> // function
```

### Boolean shorthand

```jsx
<input disabled />        // same as disabled={true}
<input disabled={false} /> // not disabled
<Modal open />            // open={true}
```

### Passing `undefined` and `null`

An attribute with `undefined` is treated as if it was not provided (default values apply). Passing `null` passes `null`.

```jsx
<Greeting name={undefined} /> // default parameter for name applies
<Greeting name={null} />      // default does NOT apply, name is null
```

### Attribute naming at a glance

| HTML                | JSX                        |
| ------------------- | -------------------------- |
| `class`             | `className`                |
| `for`               | `htmlFor`                  |
| `onclick`           | `onClick`                  |
| `tabindex`          | `tabIndex`                 |
| `readonly`          | `readOnly`                 |
| `maxlength`         | `maxLength`                |
| `colspan`           | `colSpan`                  |
| `autofocus`         | `autoFocus`                |
| `contenteditable`   | `contentEditable`          |
| `stroke-width` (SVG) | `strokeWidth`             |
| `viewbox` (SVG)     | `viewBox`                  |

### Controlled and uncontrolled `value`

```jsx
<input value={text} onChange={(e) => setText(e.target.value)} /> // controlled by state
<input defaultValue="hello" />                                    // uncontrolled with an initial value
<input type="checkbox" checked={on} onChange={(e) => setOn(e.target.checked)} />
```

Supplying `value` without `onChange` makes the input read only and React warns.

### Dynamic attribute names are not allowed, but dynamic values are

```jsx
const attr = "title";
// <div {attr}="x" />  invalid
<div {...{ [attr]: "x" }} /> // valid via spread of a computed object
```

---

## 5. className, htmlFor, and Other Renamed Attributes

`class` and `for` are reserved words in JavaScript, so JSX uses the DOM property names.

```jsx
<label htmlFor="email">Email</label>
<input id="email" className="input input--large" />
```

### Dynamic classes

```jsx
function Button({ primary, disabled }) {
  const className = `btn ${primary ? "btn-primary" : "btn-secondary"}${disabled ? " is-disabled" : ""}`;
  return <button className={className} disabled={disabled}>Click</button>;
}
```

Cleaner with an array:

```jsx
const classes = ["btn", primary && "btn-primary", disabled && "is-disabled"]
  .filter(Boolean)
  .join(" ");
```

Or the popular `clsx` / `classnames` helper:

```jsx
import clsx from "clsx";

<button className={clsx("btn", { "btn-primary": primary, "is-disabled": disabled })} />
```

### Gotcha: `className={undefined}`

If the value is `undefined` or `false`, React omits the attribute. A `false` does **not** produce the text "false".

### CSS modules

```jsx
import styles from "./Button.module.css";

<button className={styles.primary}>Save</button> // class names are locally scoped and hashed
```

### Accessibility attributes

```jsx
<button aria-label="Close dialog" onClick={close}>x</button>
<div role="alert" aria-live="polite">{message}</div>
<img src={photo} alt="" /> {/* empty alt marks a decorative image */}
```

### dangerouslySetInnerHTML (see section 14)

```jsx
<div dangerouslySetInnerHTML={{ __html: trustedHtml }} />
```

### data attributes and unknown attributes

React passes through unknown lowercase or dashed attributes (`data-*`, `aria-*`) to the DOM. Custom elements (web components) receive attributes and, in React 19, properties.

---

## 6. Style Objects

The `style` attribute takes a **JavaScript object**, not a CSS string.

```jsx
function Box() {
  return (
    <div
      style={{
        backgroundColor: "tomato",   // camelCase, not background-color
        padding: 16,                 // numbers become "16px" for most properties
        marginTop: "1rem",           // strings for other units
        fontSize: "18px",
        border: "1px solid black",
        WebkitTransition: "all 0.3s", // vendor prefixes start with a capital letter
      }}
    >
      Styled box
    </div>
  );
}
```

### Unitless properties

React does not append `px` to unitless properties such as `lineHeight`, `opacity`, `zIndex`, `flex`, `fontWeight`.

```jsx
<p style={{ lineHeight: 1.5, opacity: 0.8, zIndex: 10, flexGrow: 1 }} />
```

### Dynamic styles

```jsx
function ProgressBar({ percent }) {
  return (
    <div className="track">
      <div className="bar" style={{ width: `${percent}%` }} />
    </div>
  );
}
```

### Style object defined outside for reuse

```jsx
const cardStyle = { padding: 20, borderRadius: 8, boxShadow: "0 2px 8px rgba(0,0,0,0.15)" };

function Card({ children }) {
  return <div style={cardStyle}>{children}</div>;
}
```

### CSS custom properties

```jsx
<div style={{ "--accent": color, color: "var(--accent)" }}>Themed</div>
```

### Limits of inline styles

Inline styles cannot express pseudo classes (`:hover`), pseudo elements, media queries, or keyframes. For those use CSS files, CSS Modules, Tailwind, or CSS in JS libraries. Use `style` for values that are truly dynamic.

### Common mistake

```jsx
<div style="color: red" />          // Error: style must be an object
<div style={{ color: "red" }} />    // Correct
```

---

## 7. Fragments

A **Fragment** groups children without adding an extra DOM node.

```jsx
import { Fragment } from "react";

function Columns() {
  return (
    <>
      <td>Name</td>
      <td>Age</td>
    </>
  );
}
// Output has no wrapper, so the <td> elements stay valid children of <tr>
```

### Short syntax versus explicit Fragment

```jsx
<>...</>                 // short syntax, cannot take any props
<Fragment>...</Fragment> // explicit, can take a key
```

### Fragments with keys

When rendering a list where each item produces several elements, you need the explicit form to attach a key.

```jsx
function Glossary({ items }) {
  return (
    <dl>
      {items.map((item) => (
        <Fragment key={item.id}>
          <dt>{item.term}</dt>
          <dd>{item.description}</dd>
        </Fragment>
      ))}
    </dl>
  );
}
```

### Why not just a div?

Extra wrapper elements can break layout (flexbox or grid direct children), table structure, or semantic HTML (`<ul>` children must be `<li>`).

### Returning arrays

Arrays can also be returned, but each element needs a key. Fragments are clearer.

```jsx
function Items() {
  return [<li key="a">A</li>, <li key="b">B</li>];
}
```

---

## 8. Conditional Rendering in JSX

JSX has no `if` attribute or loop tags. Use JavaScript.

### Early return

```jsx
function Profile({ user }) {
  if (!user) return <p>Please log in.</p>;
  return <h1>Hello, {user.name}</h1>;
}
```

### Ternary operator

```jsx
<p>{isLoggedIn ? "Welcome back" : "Please sign in"}</p>

{isLoggedIn ? <Dashboard /> : <LoginForm />}
```

### Logical AND (`&&`)

```jsx
{hasMessages && <Badge count={messages.length} />}
// If hasMessages is false: renders nothing
```

#### The `0` trap

```jsx
{items.length && <List items={items} />}
// If items is empty: items.length is 0, and React renders the text "0" on screen

{items.length > 0 && <List items={items} />}   // fix: make the condition a boolean
{!!items.length && <List items={items} />}      // fix: coerce
```

### Logical OR and nullish coalescing for fallbacks

```jsx
<p>{nickname ?? "Anonymous"}</p>       // only null or undefined use the fallback
<p>{nickname || "Anonymous"}</p>       // any falsy value, including "" and 0, uses the fallback
```

### Optional chaining

```jsx
<p>{user?.address?.city ?? "Unknown city"}</p>
```

### Assigning JSX to a variable

```jsx
let content;
if (status === "loading") content = <Spinner />;
else if (status === "error") content = <ErrorMessage />;
else content = <Table rows={rows} />;

return <main>{content}</main>;
```

### Switch like mapping with an object

```jsx
const views = {
  loading: <Spinner />,
  error: <ErrorMessage />,
  success: <Table />,
};

return <main>{views[status] ?? <NotFound />}</main>;
```

Note that every JSX value in the object is created each render. For heavy components use functions: `const views = { success: () => <Table /> }`.

### Hiding versus not rendering

```jsx
{show && <Panel />}                 // Panel unmounts: its state is lost
<Panel style={{ display: show ? "block" : "none" }} /> // stays mounted: state kept, still runs effects
```

In React 19.2 the `<Activity>` component offers another approach (hidden but state preserving) in supporting versions.

---

## 9. Rendering Lists and Keys

Use `Array.prototype.map` to turn data into elements.

```jsx
function UserList({ users }) {
  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>
          {user.name} ({user.email})
        </li>
      ))}
    </ul>
  );
}
```

### Rules for keys

1. Keys must be **unique among siblings** (not globally).
2. Keys must be **stable**: the same item always has the same key. Never generate with `Math.random()` during render.
3. Keys belong on the element **returned by map** (the outermost element of each iteration).
4. Keys are not passed as props: a child cannot read `props.key`.
5. Index as key is only acceptable for static lists that are never reordered, filtered, or edited.

```jsx
// Wrong: key on an inner element
{users.map((u) => (
  <div>
    <li key={u.id}>{u.name}</li>
  </div>
))}

// Right
{users.map((u) => (
  <div key={u.id}>
    <li>{u.name}</li>
  </div>
))}
```

### Filter then map

```jsx
{products
  .filter((p) => p.inStock)
  .map((p) => (
    <ProductCard key={p.id} product={p} />
  ))}
```

### Sorting without mutating

`sort` mutates the array. Copy first (or use `toSorted` in modern engines).

```jsx
const sorted = [...products].sort((a, b) => a.price - b.price);
// const sorted = products.toSorted((a, b) => a.price - b.price);
```

### Empty state

```jsx
{users.length === 0 ? <p>No users yet.</p> : users.map((u) => <UserRow key={u.id} user={u} />)}
```

### Keys from missing ids

Generate an id once when the data is created, not during render.

```jsx
const newTodo = { id: crypto.randomUUID(), text }; // at creation time in an event handler
setTodos([...todos, newTodo]);
```

---

## 10. Spread Props

The spread operator `{...obj}` copies all properties of an object to props.

```jsx
const buttonProps = { type: "submit", disabled: false, className: "btn" };

<button {...buttonProps}>Send</button>
// same as <button type="submit" disabled={false} className="btn">Send</button>
```

### Forwarding props to a child

```jsx
function Input({ label, ...rest }) {
  // rest holds every prop except label
  return (
    <label>
      {label}
      <input {...rest} />
    </label>
  );
}

<Input label="Email" type="email" placeholder="you@site.com" required />
```

### Order matters

Later props override earlier ones.

```jsx
<button className="base" {...props} />          // props.className overrides "base"
<button {...props} className="base" />          // "base" always wins
```

Merging a class name correctly:

```jsx
function Button({ className = "", ...props }) {
  return <button className={`btn ${className}`.trim()} {...props} />;
}
```

### Overriding defaults

```jsx
function TextField(props) {
  return <input type="text" {...props} /> // caller can override type
}
```

### Forwarding everything (use sparingly)

```jsx
function Wrapper(props) {
  return <Inner {...props} />;
}
```

Spreading everything hides what the component really needs and can pass unknown attributes to DOM elements, which triggers warnings. Prefer explicit props, or destructure and spread only the remainder.

### Spread children and arrays

```jsx
const items = ["a", "b"];
<List items={[...items, "c"]} />          // array spread in a prop value
<Row {...{ id: 1, name: "x" }} />         // object spread inline
```

### Security note

Never spread untrusted objects (from user input or an API) onto DOM elements, because they could include props like `dangerouslySetInnerHTML` or `href="javascript:..."`.

---

## 11. Children and Component Tags

Content between a component's opening and closing tag arrives as `props.children`.

```jsx
function Panel({ title, children }) {
  return (
    <section className="panel">
      <h2>{title}</h2>
      <div className="panel-body">{children}</div>
    </section>
  );
}

<Panel title="Settings">
  <p>Change your preferences</p>
  <button>Save</button>
</Panel>
```

### Types of children

```jsx
<Comp>text</Comp>              // children is a string
<Comp><A /></Comp>             // children is one element
<Comp><A /><B /></Comp>        // children is an array of elements
<Comp>{() => "render prop"}</Comp> // children can be a function (render prop pattern)
<Comp />                       // children is undefined
```

### Dynamic tag names

```jsx
function Heading({ level = 1, children }) {
  const Tag = `h${level}`;         // string: renders a DOM element
  return <Tag>{children}</Tag>;
}

const components = { photo: PhotoStory, video: VideoStory };

function Story({ type, ...props }) {
  const Component = components[type]; // must start with uppercase when used as a tag
  return <Component {...props} />;
}
```

A tag stored in a variable must be capitalised: `const tag = Foo; <tag />` fails, but `const Tag = Foo; <Tag />` works.

### Dot notation components

```jsx
const Form = { Input: (p) => <input {...p} />, Label: (p) => <label {...p} /> };

<Form.Label htmlFor="n">Name</Form.Label>
<Form.Input id="n" />
```

---

## 12. Event Handlers in JSX

Events use camelCase names and receive a function (not a string).

```jsx
function Form() {
  function handleSubmit(event) {
    event.preventDefault(); // stop the browser's full page reload
    console.log("submitted");
  }

  return (
    <form onSubmit={handleSubmit}>
      <input onChange={(e) => console.log(e.target.value)} />
      <button type="submit">Send</button>
    </form>
  );
}
```

### Passing arguments

```jsx
<button onClick={() => remove(item.id)}>Delete</button>
```

### Synthetic events

React wraps native events in `SyntheticEvent` objects with the same interface across browsers. The `event.nativeEvent` property gives the original. Since React 17, events are attached to the root container rather than `document`. Since React 17 event pooling is gone, so reading `event` asynchronously is safe.

### Common handlers

`onClick`, `onChange`, `onInput`, `onSubmit`, `onKeyDown`, `onFocus`, `onBlur`, `onMouseEnter`, `onScroll`, `onDoubleClick`, `onDragStart`.

### Capture phase and stopping propagation

```jsx
<div onClickCapture={() => console.log("capture, runs first")}>
  <button onClick={(e) => { e.stopPropagation(); console.log("button"); }}>Click</button>
</div>
```

---

## 13. How JSX is Compiled

Browsers cannot run JSX. The compiler turns each tag into a function call.

### Classic transform (React 16 and earlier style)

```jsx
// You write
const el = <h1 className="title">Hello, {name}</h1>;

// Compiled (classic runtime): requires `import React from "react"` in scope
const el = React.createElement("h1", { className: "title" }, "Hello, ", name);
```

### Automatic runtime (React 17+ default)

```jsx
// You write (no React import needed)
function Hello({ name }) {
  return <h1 className="title">Hello, {name}</h1>;
}

// Compiled
import { jsx as _jsx } from "react/jsx-runtime";

function Hello({ name }) {
  return _jsx("h1", { className: "title", children: ["Hello, ", name] });
}
```

Notes:

- `jsx` is used for one child, `jsxs` for static multiple children, and `jsxDEV` in development builds (with source info for better warnings).
- `children` is placed inside the props object.
- `key` is extracted as a separate argument.
- Configure in Vite via `@vitejs/plugin-react` (automatic runtime by default). With TypeScript: `"jsx": "react-jsx"` in `tsconfig.json`.

### Nested elements

```jsx
// JSX
<div>
  <p>Hi</p>
  <Button label="OK" />
</div>

// Compiled (automatic runtime, simplified)
_jsxs("div", {
  children: [
    _jsx("p", { children: "Hi" }),
    _jsx(Button, { label: "OK" }),
  ],
});
```

### Lowercase versus uppercase in compiled output

```jsx
<div />   // _jsx("div", {})      string type
<Card />  // _jsx(Card, {})       variable reference
```

### What the element object looks like

```js
{
  $$typeof: Symbol.for("react.transitional.element"), // security marker (see section 14)
  type: "h1",
  key: null,
  props: { className: "title", children: ["Hello, ", "Asha"] },
}
```

Elements are **immutable** snapshots: you cannot change their props after creation. To change the UI you render a new element.

### JSX is just an expression

Because it compiles to function calls and objects, you can assign it, pass it as arguments, return it, and store it in arrays and objects.

```jsx
const icon = <Icon name="star" />;
const buttons = [<Button key="a" />, <Button key="b" />];
function wrap(content) { return <div>{content}</div>; }
```

---

## 14. Security and Escaping

### Automatic escaping

React DOM **escapes** every value embedded in JSX before rendering. Text is inserted as text, never as HTML.

```jsx
const userInput = '<img src=x onerror="alert(1)">';

<p>{userInput}</p>
// The browser shows the literal characters <img src=x onerror="alert(1)">; no script runs
```

This protects against most cross site scripting (XSS) attacks that come from injecting markup into text.

### dangerouslySetInnerHTML

The deliberately scary name marks the escape hatch that inserts raw HTML.

```jsx
function Article({ html }) {
  return <div dangerouslySetInnerHTML={{ __html: html }} />;
}
```

Only use with trusted or **sanitised** HTML:

```jsx
import DOMPurify from "dompurify";

function SafeArticle({ html }) {
  const clean = DOMPurify.sanitize(html);
  return <div dangerouslySetInnerHTML={{ __html: clean }} />;
}
```

A component cannot have both `children` and `dangerouslySetInnerHTML`.

### Other XSS vectors that escaping does not stop

1. **`href` / `src` with `javascript:` URLs**

```jsx
// If url comes from the user, it could be "javascript:alert(1)"
<a href={url}>Link</a>

// Validate the protocol
function safeUrl(url) {
  try {
    const parsed = new URL(url, window.location.origin);
    return ["http:", "https:", "mailto:"].includes(parsed.protocol) ? url : "#";
  } catch {
    return "#";
  }
}
<a href={safeUrl(url)} rel="noopener noreferrer">Link</a>
```

2. **Spreading untrusted props onto elements** (see section 10).
3. **Injecting into `<script>`, `<style>`, or event handler strings** built by hand.
4. **Server rendering JSON into HTML**: escape `<` in serialised state (`JSON.stringify(data).replace(/</g, "\\u003c")`).
5. **Third party libraries** that write to `innerHTML` (markdown renderers: choose ones that sanitise).

### External links

```jsx
<a href="https://example.com" target="_blank" rel="noopener noreferrer">Open</a>
```

Modern browsers imply `noopener` for `_blank`, but being explicit is harmless.

### The `$$typeof` safeguard

Every real React element has a `$$typeof` symbol. JSON from a server cannot contain a Symbol, so an attacker cannot forge a valid element by sending JSON that looks like `{ type: "script", props: {...} }`. React refuses to render objects without the right marker.

### Defence in depth

- Add a Content Security Policy (CSP) header.
- Do not store tokens in places readable by scripts if avoidable (prefer `HttpOnly` cookies).
- Keep dependencies updated and audited (`npm audit`).

---

## 15. Whitespace and Comments

### Whitespace rules

JSX trims whitespace at the beginning and end of lines and removes blank lines. Newlines between text and tags disappear.

```jsx
<p>
  Hello
  World
</p>
// renders "Hello World" (lines joined by a single space)

<p>
  Hello <b>big</b> world
</p>
// spaces on the same line as tags are kept

<p>
  Hello
  <b>big</b>
</p>
// "Hello" and "big" touch: no space because the newline is trimmed
```

Explicit spaces:

```jsx
<p>
  Hello{" "}
  <b>big</b>
</p>
// {" "} inserts a real space; Prettier adds it automatically
```

### HTML entities

```jsx
<p>&copy; 2025 &mdash; Company &amp; Co. &nbsp;&nbsp;indent</p>
<p>{"©"} 2025</p> // JavaScript string escape in braces
```

Entities work in JSX text, but not inside `{"..."}` strings (they would show literally).

### Comments

```jsx
function App() {
  // regular JS comment (outside JSX)
  return (
    <div>
      {/* a comment inside JSX children */}
      <Header
        // single line comment allowed inside the tag's attribute list
        title="Hi" /* block comment also allowed */
      />
    </div>
  );
}
```

`<!-- html comments -->` are not valid JSX.

### Text containing braces or angle brackets

```jsx
<p>{"{ curly }"} and {"<angle>"}</p>
<p>{'1 < 2'}</p> {/* plain "<" in text can also be written as &lt; */}
```

---

## 16. Common Mistakes

| Mistake                                           | Why it fails                                    | Fix                                      |
| ------------------------------------------------- | ----------------------------------------------- | ---------------------------------------- |
| `class="box"`                                     | `class` is reserved; React warns                | `className="box"`                        |
| `<img src="a.png">` (no closing)                  | Syntax error                                    | `<img src="a.png" alt="" />`             |
| Two sibling roots in `return`                     | Only one value can be returned                  | Wrap in `<>...</>`                       |
| `style="color:red"`                               | Style must be an object                         | `style={{ color: "red" }}`               |
| `onClick={doThing()}`                             | Calls on render                                 | `onClick={doThing}` or `() => doThing()` |
| `{items.length && <List />}`                      | Renders `0` when empty                          | `items.length > 0 && ...`                |
| Rendering an object `{user}`                      | Objects are not valid children                  | Render fields `{user.name}`              |
| `key` missing or from `Math.random()`             | Warnings, remounts                              | Stable unique `key`                      |
| `return` then JSX on the next line without `( )`  | Returns `undefined`                             | Wrap in parentheses                      |
| Lowercase custom component                        | Treated as HTML tag                             | PascalCase                               |
| `if` inside braces                                | Statements not allowed                          | Ternary, `&&`, or variable before return |
| Trusting user HTML in `dangerouslySetInnerHTML`   | XSS                                             | Sanitise with DOMPurify or avoid         |
| `<input value={x} />` without `onChange`          | Read only input, warning                        | Add `onChange` or use `defaultValue`     |

---

## Quick Cheat Sheet

```jsx
// Expressions
<p>{name} / {a + b} / {fn()} / {cond ? "y" : "n"} / {list.length > 0 && <List />}</p>

// Attributes
<div className="box" id={id} style={{ color: "red", padding: 8 }} data-x="1" aria-hidden />
<label htmlFor="f">Label</label>
<input id="f" value={v} onChange={(e) => setV(e.target.value)} disabled />

// Fragment
<>
  <A />
  <B />
</>

// List
{items.map((i) => <Item key={i.id} {...i} />)}

// Spread and rest
function Btn({ variant, ...rest }) { return <button className={variant} {...rest} />; }

// Children
function Box({ children }) { return <div>{children}</div>; }

// Comment
{/* comment */}
```

| Topic                | Remember                                                                  |
| -------------------- | ------------------------------------------------------------------------- |
| Root                 | One parent element or a Fragment                                          |
| Closing              | Every tag closed, self closing with `/>`                                  |
| Names                | PascalCase components, camelCase attributes, `className`, `htmlFor`       |
| Braces               | Expressions only, never statements                                        |
| Falsy rendering      | `false`, `null`, `undefined`, `true` render nothing; `0` renders `0`      |
| Style                | Object with camelCase keys, numbers become px                             |
| Keys                 | Stable, unique among siblings, on the outer element in `map`              |
| Compile output       | `_jsx(type, props)` via `react/jsx-runtime` (no `React` import needed)    |
| Security             | Auto escaped text; sanitise before `dangerouslySetInnerHTML`; validate URLs |

---

## Practice Questions

**1. Why can a component not return two sibling elements directly, and how do you fix it?**

<details>
<summary>Answer</summary>

JSX compiles to a single function call that returns one object, so adjacent roots are invalid syntax. Wrap them in a parent element or a Fragment (`<>...</>`), which adds no DOM node.

</details>

**2. What is wrong with `<div class="box" style="color: red">`?**

<details>
<summary>Answer</summary>

`class` must be `className`, and `style` must be an object: `<div className="box" style={{ color: "red" }}>`.

</details>

**3. What does `{items.length && <List items={items} />}` render when `items` is empty, and how do you fix it?**

<details>
<summary>Answer</summary>

It renders the text `0`, because `0 && x` evaluates to `0` and React renders numbers. Use a boolean condition: `items.length > 0 && <List ... />`.

</details>

**4. Which values render nothing in JSX?**

<details>
<summary>Answer</summary>

`true`, `false`, `null`, and `undefined` render nothing. Empty arrays render nothing as well. `0`, `NaN`, and empty strings are not special: `0` and `NaN` render as text, and an empty string renders an empty text node.

</details>

**5. What does the automatic JSX runtime compile `<h1 className="t">Hi</h1>` into?**

<details>
<summary>Answer</summary>

`_jsx("h1", { className: "t", children: "Hi" })`, imported from `react/jsx-runtime`. No `import React` is needed. The classic transform produces `React.createElement("h1", { className: "t" }, "Hi")`.

</details>

**6. Why does React not execute `<p>{userInput}</p>` when `userInput` contains a script tag?**

<details>
<summary>Answer</summary>

React DOM escapes embedded values and inserts them as text nodes, so markup is displayed literally and not parsed as HTML. The exceptions are `dangerouslySetInnerHTML` and unsafe URLs such as `javascript:` in `href`.

</details>

**7. When do you need `<Fragment key={...}>` rather than `<>...</>`?**

<details>
<summary>Answer</summary>

When mapping a list where each item returns multiple sibling elements. The short syntax cannot take a `key`, so use the explicit `Fragment` import.

</details>

**8. What is the difference between `<button {...props} className="a">` and `<button className="a" {...props}>`?**

<details>
<summary>Answer</summary>

Later props override earlier ones. In the first, `className="a"` always wins. In the second, `props.className` (if present) overrides `"a"`.

</details>

**9. What does `<input disabled />` mean, and how does it differ from `disabled="false"`?**

<details>
<summary>Answer</summary>

A bare attribute is shorthand for `disabled={true}`. `disabled="false"` passes the non empty string `"false"`, which is truthy, so the input is still disabled. Use `disabled={false}` to enable it.

</details>

**10. Why must keys be stable and not generated during render with `Math.random()`?**

<details>
<summary>Answer</summary>

React uses keys to match items between renders. A new random key each render makes every item look new, so React unmounts and remounts all of them, losing state, focus, and performance. Generate ids when the data is created and use them as keys.

</details>
