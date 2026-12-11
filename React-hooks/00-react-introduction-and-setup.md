# React Introduction and Setup

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What is React](#1-what-is-react)
2. [Declarative UI and Component Thinking](#2-declarative-ui-and-component-thinking)
3. [Virtual DOM and Reconciliation](#3-virtual-dom-and-reconciliation)
4. [How React Renders: Trigger, Render, Commit](#4-how-react-renders-trigger-render-commit)
5. [Setting Up a Project with Vite](#5-setting-up-a-project-with-vite)
6. [Project Structure](#6-project-structure)
7. [The Entry Point and createRoot](#7-the-entry-point-and-createroot)
8. [Your First Component](#8-your-first-component)
9. [StrictMode](#9-strictmode)
10. [Tooling: ESLint, DevTools, and Scripts](#10-tooling-eslint-devtools-and-scripts)
11. [Environment Variables and Build Output](#11-environment-variables-and-build-output)
12. [React 18 Recap](#12-react-18-recap)
13. [React 19 Overview](#13-react-19-overview)
14. [Common Mistakes](#14-common-mistakes)
15. [Quick Cheat Sheet](#quick-cheat-sheet)
16. [Practice Questions](#practice-questions)

---

## 1. What is React

React is a **JavaScript library for building user interfaces**. It was created at Facebook (now Meta) and is open source.

Key points:

- It is a **library**, not a full framework. It focuses on the view layer: "given some data, what should the screen look like?".
- Routing, data fetching, and build tooling are separate concerns (React Router, TanStack Query, Vite, Next.js, and so on).
- UIs are built from small, reusable pieces called **components**.
- You describe the UI as a function of data: `UI = f(state, props)`.
- React updates the real DOM for you, efficiently, whenever the data changes.

Library versus framework:

| Aspect          | Library (React)                      | Framework (Angular, Next.js)           |
| --------------- | ------------------------------------ | -------------------------------------- |
| Control         | You call the library                 | The framework calls your code          |
| Scope           | UI rendering                         | Routing, data, build, conventions      |
| Choices         | You choose tools around it           | Many decisions are made for you        |

A tiny taste of React:

```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}!</h1>;
}

// Rendering <Greeting name="Asha" /> produces <h1>Hello, Asha!</h1> in the DOM
```

Where React runs:

- **Browser** (react-dom): the most common target.
- **Server** (react-dom/server): server side rendering to HTML strings or streams.
- **Native** (React Native): iOS and Android with native widgets.

This note set concentrates on React for the web with function components and hooks, using modern React 18 and React 19 behaviour.

---

## 2. Declarative UI and Component Thinking

### Imperative versus declarative

With plain JavaScript you manipulate the DOM step by step (imperative):

```js
// Imperative: you describe HOW to change the screen
const button = document.querySelector("#btn");
const label = document.querySelector("#label");
let count = 0;

button.addEventListener("click", () => {
  count += 1;
  label.textContent = `Clicked ${count} times`; // you must remember to update the DOM yourself
});
```

With React you describe WHAT the screen should look like for the current state (declarative):

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Clicked {count} times
    </button>
  );
}
// You never touch the DOM. React compares the new output with the old and updates only what changed.
```

### Thinking in components

A component is a function that returns UI. Big screens are trees of components.

```
App
 |-- Header
 |    |-- Logo
 |    `-- NavBar
 |-- Main
 |    |-- ProductList
 |    |    `-- ProductCard (many)
 |    `-- Sidebar
 `-- Footer
```

Steps to design a React UI (the "thinking in React" process):

1. Break the mockup into a component hierarchy (one component, one responsibility).
2. Build a static version first, passing data through props.
3. Decide the minimal state needed (anything computable from other data is not state).
4. Decide which component owns each piece of state (lift state up to the closest common parent).
5. Add inverse data flow: children call functions passed from parents to change the state.

### One-way data flow

Data flows **down** the tree through props. Events flow **up** through callback functions.

```jsx
function Parent() {
  const [text, setText] = useState("");
  return <Child value={text} onChange={setText} />; // data down, callback for events up
}

function Child({ value, onChange }) {
  return <input value={value} onChange={(e) => onChange(e.target.value)} />;
}
```

---

## 3. Virtual DOM and Reconciliation

### The problem

Updating the real DOM is relatively expensive: each change can trigger style recalculation, layout, and paint. Rewriting large parts of the page for every small change would be slow and would lose things like focus and scroll position.

### The virtual DOM idea

The **virtual DOM** is a lightweight JavaScript description of the UI: a tree of plain objects (React elements).

```jsx
const element = <h1 className="title">Hi</h1>;

// Roughly what the object looks like (simplified):
// {
//   type: "h1",
//   props: { className: "title", children: "Hi" },
//   key: null,
//   ref: null
// }
```

Each render produces a new tree of these objects. They are cheap to create because they are just objects, not DOM nodes.

### Reconciliation

**Reconciliation** is the algorithm that compares the previous element tree with the new one and works out the minimum set of DOM operations.

```
Old tree                    New tree
<ul>                        <ul>
  <li>Apple</li>              <li>Apple</li>
  <li>Banana</li>             <li>Banana</li>
</ul>                         <li>Cherry</li>     <- only this node is added to the real DOM
                            </ul>
```

The diffing heuristics (making an O(n) algorithm instead of O(n^3)):

1. **Different element types produce different trees.** If `<div>` becomes `<span>`, React tears down the old subtree (unmounting, losing state) and builds a new one.
2. **Same element type: update in place.** React keeps the DOM node and only updates changed attributes and props.
3. **Same component type at the same position: keep state.** The component instance is preserved and re-rendered with new props.
4. **Keys identify items in lists.** Keys let React match old and new children even when they move.

```jsx
// State is preserved: same type (Counter) at the same position
{isDark ? <Counter theme="dark" /> : <Counter theme="light" />}

// State is reset: different type at the same position
{isEditing ? <input /> : <p>Text</p>}
```

### Keys and list reconciliation

```jsx
function TodoList({ todos }) {
  return (
    <ul>
      {todos.map((todo) => (
        // Stable, unique key: the id of the data, not the array index
        <li key={todo.id}>{todo.text}</li>
      ))}
    </ul>
  );
}
```

Why not the index as a key? If items are reordered, inserted, or removed, index keys cause React to associate the wrong state (for example input text, checked boxes) with the wrong item.

### Resetting state with a key

Changing a component's `key` makes React treat it as a brand new component, which resets its state.

```jsx
<Profile key={userId} userId={userId} /> // new userId -> new key -> fresh state
```

### Fiber (what is under the hood)

Since React 16 the reconciler is called **Fiber**. Each element has a "fiber" node that stores its type, props, state, and links to parent, child, and sibling. Fiber makes rendering **interruptible** and prioritizable, which is what enables concurrent features such as `useTransition` and `useDeferredValue`.

### Is the virtual DOM always faster?

Not magically. The virtual DOM is a strategy that makes declarative code efficient enough. Hand-tuned imperative DOM code can be faster for specific cases, but React's model gives predictable, maintainable updates. Newer tools (Svelte, Solid) use compile time analysis or fine-grained signals instead. React Compiler (see section 13) reduces unneeded re-rendering without a different model.

---

## 4. How React Renders: Trigger, Render, Commit

Every UI update goes through three steps.

### Step 1: Trigger

A render is triggered by:

- The **initial render**: `root.render(<App />)`.
- A **state update**: `setState`, a reducer `dispatch`, and so on, in the component or an ancestor.
- Parent re-render: when a parent renders, its children render too by default.
- A context value change for components that read the context.

### Step 2: Render (pure calculation)

React **calls your component functions** to compute what should be on screen. This phase:

- Must be pure: the same props, state, and context must give the same JSX.
- Must not write to the DOM, start timers, or fetch data.
- May be run more than once, paused, or thrown away (this is why StrictMode double invokes it in development).

### Step 3: Commit

React applies the minimal changes to the DOM, then runs layout effects and, after paint, passive effects (`useEffect`).

```
Trigger  ->  Render (call components, diff)  ->  Commit (mutate DOM)  ->  Browser paint  ->  useEffect
                                                     |
                                              useLayoutEffect runs here, before paint
```

### State as a snapshot

Each render has its own props and state values, frozen like a photograph.

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
    setCount(count + 1);
    setCount(count + 1);
    // count is 0 in this render's snapshot, so this sets 1 three times.
    // Result after the click: 1 (not 3)
  }

  function handleClickFixed() {
    setCount((c) => c + 1);
    setCount((c) => c + 1);
    setCount((c) => c + 1);
    // Updater functions chain on the latest pending value. Result: 3
  }

  return <button onClick={handleClickFixed}>{count}</button>;
}
```

### Batching

React **batches** multiple state updates in the same event (and since React 18, also in promises, timeouts, and native handlers) into a single re-render.

```jsx
function handleClick() {
  setA(1);
  setB(2);
  // One re-render, not two
}
```

To force a synchronous DOM update (rare), use `flushSync` from `react-dom`.

---

## 5. Setting Up a Project with Vite

Vite is the recommended modern build tool for a plain client side React app. It uses native ES modules in development (instant start) and Rollup (or Rolldown in newer versions) for production builds.

Create React Apps (CRA) is deprecated. For full stack apps with routing and server rendering, use a framework such as Next.js or React Router (framework mode). For learning hooks, Vite is ideal.

### Requirements

- Node.js (an active LTS version, for example 20 or 22).
- A package manager: npm (bundled), pnpm, or yarn.

```bash
node -v
npm -v
```

### Create the project

```bash
npm create vite@latest my-app -- --template react
# For TypeScript use: --template react-ts
# Faster compiler variant: --template react-swc

cd my-app
npm install
npm run dev
```

The dev server prints a local URL (default `http://localhost:5173`). Edits appear instantly thanks to **Hot Module Replacement (HMR)** and React Fast Refresh, which preserves component state when you edit a file.

### What the scripts do

`package.json` scripts:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "lint": "eslint .",
    "preview": "vite preview"
  }
}
```

| Command           | Purpose                                                      |
| ----------------- | ------------------------------------------------------------ |
| `npm run dev`     | Start the dev server with HMR                                |
| `npm run build`   | Create an optimised production bundle in `dist/`             |
| `npm run preview` | Serve the built `dist/` locally to check the production build |
| `npm run lint`    | Run ESLint                                                   |

### Dependencies

```json
{
  "dependencies": {
    "react": "^19.0.0",
    "react-dom": "^19.0.0"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.3.0",
    "vite": "^6.0.0",
    "eslint": "^9.0.0"
  }
}
```

- `react` contains the core: components, hooks, element creation.
- `react-dom` connects React to the browser DOM (`createRoot`, portals, `flushSync`).
- `@vitejs/plugin-react` enables JSX transform and Fast Refresh in Vite.

### vite.config.js

```js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

// https://vite.dev/config/
export default defineConfig({
  plugins: [react()],
  server: {
    port: 3000, // optional: change the dev port
    open: true, // optional: open the browser on start
  },
});
```

### Common optional config

```js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import path from "node:path";

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "src"), // import Button from "@/components/Button"
    },
  },
  server: {
    proxy: {
      "/api": "http://localhost:8080", // forward API calls during development (avoids CORS)
    },
  },
});
```

---

## 6. Project Structure

Generated by `npm create vite@latest`:

```
my-app/
|-- index.html            <- the single HTML page (entry of the app)
|-- package.json
|-- vite.config.js
|-- eslint.config.js
|-- public/               <- static files served as-is (favicon, robots.txt)
|   `-- vite.svg
`-- src/
    |-- main.jsx          <- JavaScript entry: creates the root and renders <App />
    |-- App.jsx           <- the root component
    |-- App.css
    |-- index.css         <- global styles
    `-- assets/           <- images and files imported from code (hashed on build)
        `-- react.svg
```

### index.html

Vite's entry is the HTML file in the project root (not inside `public`).

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/vite.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My App</title>
  </head>
  <body>
    <div id="root"></div> <!-- React mounts here -->
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

### public versus assets

| Folder        | Use                                                            | Reference                                   |
| ------------- | -------------------------------------------------------------- | ------------------------------------------- |
| `public/`     | Files that must keep their exact name and URL                  | `<img src="/logo.png" />` (absolute path)   |
| `src/assets/` | Files processed, optimised, and hashed by the bundler          | `import logo from "./assets/logo.png"`      |

```jsx
import logo from "./assets/logo.png";

function Brand() {
  return <img src={logo} alt="Company logo" />;
}
```

### A scalable folder layout

```
src/
|-- components/       <- reusable UI pieces (Button, Modal, Card)
|-- features/         <- feature folders (auth/, cart/, todos/), each with its own components, hooks, api
|-- hooks/            <- shared custom hooks (useLocalStorage, useDebounce)
|-- context/          <- context providers (ThemeContext)
|-- pages/            <- route level screens
|-- utils/            <- plain helper functions
|-- services/         <- API clients
|-- App.jsx
`-- main.jsx
```

Conventions:

- Component files and component names use **PascalCase**: `UserCard.jsx`.
- Hook files and names are camelCase and start with `use`: `useAuth.js`.
- Use `.jsx` (or `.tsx`) for files that contain JSX. Vite requires the `.jsx` extension for JSX syntax.
- One main component per file, default export or named export, consistently.

---

## 7. The Entry Point and createRoot

### src/main.jsx

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import "./index.css";
import App from "./App.jsx";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

What each part does:

- `document.getElementById("root")` finds the container element from `index.html`.
- `createRoot(container)` creates a React root (the React 18+ API that enables concurrent features).
- `.render(<App />)` renders the component tree into the container. React now manages everything inside that container.

### createRoot versus the legacy ReactDOM.render

```jsx
// React 17 and earlier (legacy, removed in React 19)
import ReactDOM from "react-dom";
ReactDOM.render(<App />, document.getElementById("root"));

// React 18 and 19
import { createRoot } from "react-dom/client";
createRoot(document.getElementById("root")).render(<App />);
```

### Updating and unmounting a root

```jsx
const root = createRoot(container);
root.render(<App name="first" />);
root.render(<App name="second" />); // re-render the same root with new props
root.unmount();                       // remove the tree, run cleanups
```

### Hydration (server rendered HTML)

If the HTML was generated on the server, attach React to it with `hydrateRoot` instead:

```jsx
import { hydrateRoot } from "react-dom/client";
hydrateRoot(document.getElementById("root"), <App />);
```

React reuses the server's DOM and attaches event handlers. Mismatches between server and client output cause hydration warnings.

### Error callbacks on the root (React 19)

```jsx
createRoot(container, {
  onCaughtError: (error, info) => console.warn("Caught by an error boundary", error),
  onUncaughtError: (error, info) => console.error("Uncaught error", error),
  onRecoverableError: (error) => console.info("React recovered from", error),
});
```

### Multiple roots

You can have several roots on one page, which is useful for gradually adding React to an existing site.

```jsx
createRoot(document.getElementById("widget-a")).render(<WidgetA />);
createRoot(document.getElementById("widget-b")).render(<WidgetB />);
```

### Portals

Render children into a different DOM node while keeping them in the same React tree (modals, tooltips).

```jsx
import { createPortal } from "react-dom";

function Modal({ children }) {
  return createPortal(
    <div className="modal">{children}</div>,
    document.body
  );
}
// Events bubble through the React tree as if the modal were still a child of its parent component
```

---

## 8. Your First Component

### src/App.jsx

```jsx
import { useState } from "react";
import "./App.css";

function App() {
  const [count, setCount] = useState(0);

  return (
    <>
      <h1>Vite + React</h1>
      <div className="card">
        <button onClick={() => setCount((count) => count + 1)}>
          count is {count}
        </button>
        <p>
          Edit <code>src/App.jsx</code> and save to test HMR
        </p>
      </div>
    </>
  );
}

export default App;
```

### Rules every component follows

1. The name starts with an **uppercase letter** (`App`, not `app`). Lowercase names are treated as built-in HTML tags.
2. It returns **renderable output**: JSX, a string, a number, an array, `null`, or `false`.
3. It is **pure** during render: it does not change anything outside itself.
4. It is used like an HTML tag: `<App />`.
5. Hooks are only called at the top level of the component (see `react-rules-of-hooks.md`).

### Composing components

```jsx
function Avatar({ src, name }) {
  return <img className="avatar" src={src} alt={name} width={48} height={48} />;
}

function UserCard({ user }) {
  return (
    <article>
      <Avatar src={user.avatarUrl} name={user.name} />
      <h2>{user.name}</h2>
    </article>
  );
}

function App() {
  const user = { name: "Asha", avatarUrl: "/asha.png" };
  return <UserCard user={user} />;
}
```

### Never define components inside components

```jsx
// Wrong: Inner is a NEW function every render, so React sees a different type each time,
// unmounts and remounts it, and loses its state
function Outer() {
  function Inner() {
    return <input />;
  }
  return <Inner />;
}

// Correct: define at module level
function Inner() {
  return <input />;
}
function OuterFixed() {
  return <Inner />;
}
```

---

## 9. StrictMode

`<StrictMode>` is a development only wrapper that helps you find bugs early. It has **no effect on the production build** and renders no visible UI.

```jsx
<StrictMode>
  <App />
</StrictMode>
```

### What it does in development

1. **Renders components twice.** React calls component bodies, state initializers, `useMemo` and `useReducer` callbacks twice to expose impure code. The second result is thrown away.
2. **Runs effects twice on mount.** React mounts, runs the effect, runs cleanup, then runs the effect again. This simulates a component being unmounted and remounted (which can really happen with features like Offscreen and fast navigation) and exposes missing cleanups.
3. **Re-runs ref callbacks** (React 19): the ref callback is called with `null` and then the node again, to check cleanup of refs.
4. **Warns about deprecated APIs** (legacy context, string refs, and so on).

### Why you see two console logs

```jsx
function Demo() {
  console.log("render"); // logs twice per render in development with StrictMode
  return <p>Hi</p>;
}
```

This is expected. It is not a bug. In production it logs once. React 18 dims the second log in DevTools; React 17 silenced it.

### Effects that run twice

```jsx
useEffect(() => {
  const id = setInterval(() => console.log("tick"), 1000);
  console.log("effect start");
  return () => {
    clearInterval(id);        // without this, StrictMode would reveal two intervals running
    console.log("effect cleanup");
  };
}, []);

// Development order: effect start -> effect cleanup -> effect start
```

Do not remove StrictMode to "fix" double effects. Fix the effect by adding the proper cleanup:

```jsx
useEffect(() => {
  const controller = new AbortController();
  fetch("/api/users", { signal: controller.signal })
    .then((r) => r.json())
    .then(setUsers)
    .catch((e) => {
      if (e.name !== "AbortError") setError(e);
    });
  return () => controller.abort(); // cancel the first request when the effect re-runs
}, []);
```

### Impure render caught by StrictMode

```jsx
let guestCount = 0;

function Guest() {
  guestCount = guestCount + 1; // mutates an outside variable during render: impure
  return <h2>Guest #{guestCount}</h2>; // StrictMode shows #2 then #4, exposing the bug
}

// Fix: pass data through props
function GuestFixed({ id }) {
  return <h2>Guest #{id}</h2>;
}
```

### Applying StrictMode to a part of the tree

```jsx
<>
  <Header />
  <StrictMode>
    <Main /> {/* only this subtree gets the extra checks */}
  </StrictMode>
</>
```

---

## 10. Tooling: ESLint, DevTools, and Scripts

### ESLint with the hooks plugin

The Vite template includes `eslint-plugin-react-hooks`, which enforces the Rules of Hooks and checks dependency arrays.

```js
// eslint.config.js
import js from "@eslint/js";
import globals from "globals";
import reactHooks from "eslint-plugin-react-hooks";
import reactRefresh from "eslint-plugin-react-refresh";

export default [
  { ignores: ["dist"] },
  {
    files: ["**/*.{js,jsx}"],
    languageOptions: {
      ecmaVersion: 2020,
      globals: globals.browser,
      parserOptions: { ecmaFeatures: { jsx: true }, sourceType: "module" },
    },
    plugins: {
      "react-hooks": reactHooks,
      "react-refresh": reactRefresh,
    },
    rules: {
      ...js.configs.recommended.rules,
      ...reactHooks.configs.recommended.rules,
      // rules-of-hooks: error, exhaustive-deps: warn
      "react-refresh/only-export-components": ["warn", { allowConstantExport: true }],
    },
  },
];
```

### React Developer Tools

A browser extension (Chrome, Firefox, Edge) that adds two tabs:

- **Components**: inspect the tree, view and edit props, state, and hooks live.
- **Profiler**: record renders and see which components rendered, why, and how long it took.

Helpful settings: "Highlight updates when components render", and "Record why each component rendered" in the Profiler.

### Prettier and formatting

```bash
npm install -D prettier
```

```json
// .prettierrc
{ "semi": true, "singleQuote": false, "trailingComma": "es5" }
```

### Testing tools (overview)

| Tool                    | Use                                    |
| ----------------------- | -------------------------------------- |
| Vitest                  | Fast unit test runner that fits Vite   |
| React Testing Library   | Test components like a user would      |
| Playwright / Cypress    | End to end browser tests               |

---

## 11. Environment Variables and Build Output

### Environment variables in Vite

Only variables prefixed with `VITE_` are exposed to client code.

```bash
# .env
VITE_API_URL=https://api.example.com
SECRET_KEY=abc   # NOT exposed to the browser (no VITE_ prefix)
```

```jsx
const apiUrl = import.meta.env.VITE_API_URL;
console.log(import.meta.env.MODE);  // "development" or "production"
console.log(import.meta.env.DEV);   // true while running npm run dev
console.log(import.meta.env.PROD);  // true in a production build
```

Never put real secrets in a client side app: anything bundled is visible to the user.

Files: `.env`, `.env.local` (git ignored), `.env.development`, `.env.production`.

### Production build

```bash
npm run build
```

Produces `dist/`:

```
dist/
|-- index.html
`-- assets/
    |-- index-8f3a2c1b.js     <- minified, hashed JavaScript
    `-- index-5d1e9a77.css
```

Optimisations: minification, tree shaking (dead code removal), code splitting, content hashing for long term caching, and StrictMode / development checks removed.

### Code splitting with lazy

```jsx
import { lazy, Suspense } from "react";

const Settings = lazy(() => import("./Settings")); // loaded only when first rendered

function App() {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Settings />
    </Suspense>
  );
}
```

### Deploying

`dist/` is static, so any static host works (Netlify, Vercel, GitHub Pages, Cloudflare Pages, S3). For a single page app with client side routing, configure the host to serve `index.html` for unknown paths. If deploying to a sub path (GitHub Pages) set `base` in `vite.config.js`:

```js
export default defineConfig({ base: "/my-repo/", plugins: [react()] });
```

---

## 12. React 18 Recap

React 18 (2022) introduced the concurrent renderer. Concepts you will meet in later notes:

| Feature                         | What it gives you                                                    |
| ------------------------------- | -------------------------------------------------------------------- |
| `createRoot`                    | Opt in to concurrent rendering                                       |
| Automatic batching              | Multiple updates anywhere are grouped into one render                |
| `useTransition` / `startTransition` | Mark updates as non urgent so typing and clicks stay responsive  |
| `useDeferredValue`              | Lag behind a fast changing value                                     |
| `Suspense` on the server        | Streaming SSR and selective hydration                                |
| `useId`                         | Stable unique ids that match between server and client               |
| `useSyncExternalStore`          | Safe subscription to external stores                                 |
| `useInsertionEffect`            | Hook for CSS in JS libraries                                         |
| StrictMode effect double run    | Reveals missing cleanups                                             |

`useId` example:

```jsx
import { useId } from "react";

function Field({ label }) {
  const id = useId(); // e.g. ":r1:" stable across server and client
  return (
    <>
      <label htmlFor={id}>{label}</label>
      <input id={id} />
    </>
  );
}
```

Do not use `useId` for list keys.

---

## 13. React 19 Overview

React 19 (stable since December 2024) builds on 18. Highlights relevant to these notes:

### Actions and new hooks

- **Actions**: functions (often async) passed to forms or transitions that handle pending state, errors, and optimistic updates for you.
- `useActionState(action, initialState)` replaces `useFormState` from `react-dom`.
- `useFormStatus()` (from `react-dom`) reads the pending status of the parent `<form>`.
- `useOptimistic(state, updateFn)` shows an optimistic value while an action is in progress.
- `use(resource)` reads a promise or context during render (can be called conditionally, unlike other hooks).

```jsx
import { useActionState } from "react";

function Rename() {
  const [error, submitAction, isPending] = useActionState(
    async (previousState, formData) => {
      const name = formData.get("name");
      const err = await updateName(name); // returns an error string or null
      return err;
    },
    null
  );

  return (
    <form action={submitAction}>
      <input name="name" />
      <button disabled={isPending}>Save</button>
      {error && <p role="alert">{error}</p>}
    </form>
  );
}
```

### ref as a prop

Function components receive `ref` as a normal prop. `forwardRef` is no longer needed (it still works for now).

```jsx
// React 19
function MyInput({ placeholder, ref }) {
  return <input placeholder={placeholder} ref={ref} />;
}

// React 18
const MyInputOld = forwardRef(function MyInputOld({ placeholder }, ref) {
  return <input placeholder={placeholder} ref={ref} />;
});
```

Ref callbacks may also return a **cleanup function**.

```jsx
<div
  ref={(node) => {
    // node is attached
    return () => {
      // node is detached: cleanup
    };
  }}
/>
```

### Context as a provider

```jsx
const ThemeContext = createContext("light");

// React 19: render the context itself instead of <ThemeContext.Provider>
<ThemeContext value="dark">
  <Page />
</ThemeContext>
```

### Document metadata and resources

`<title>`, `<meta>`, and `<link>` rendered anywhere in the tree are hoisted into `<head>`. Stylesheets with `precedence`, async scripts, and preloading APIs (`preload`, `preinit`) are supported.

```jsx
function BlogPost({ post }) {
  return (
    <article>
      <title>{post.title}</title>
      <meta name="author" content={post.author} />
      <h1>{post.title}</h1>
    </article>
  );
}
```

### Other improvements

- Better error reporting: one clear error message instead of duplicates; `onCaughtError` and `onUncaughtError` root options.
- Better hydration error diffs.
- Support for custom elements (web components).
- Cleaner Suspense: a suspended tree shows the fallback immediately and siblings are pre rendered.
- Removed legacy APIs: `ReactDOM.render`, `ReactDOM.hydrate`, `propTypes` checks, string refs, `defaultProps` for function components, legacy context, `react-test-renderer/shallow`.

### React Compiler

An optional build time compiler (stable as a separate package) that **automatically memoises** components and values. It reduces the need to write `useMemo`, `useCallback`, and `memo` by hand, as long as your components follow the Rules of React (pure render, immutable state).

```js
// vite.config.js
react({
  babel: { plugins: [["babel-plugin-react-compiler", {}]] },
});
```

### Upgrade notes

```bash
npm install react@19 react-dom@19
```

Run the official codemods (`npx codemod@latest react/19/migration-recipe`) and fix removed APIs. Upgrade to 18.3 first to see deprecation warnings.

---

## 14. Common Mistakes

| Mistake                                              | Result                                          | Fix                                              |
| ---------------------------------------------------- | ----------------------------------------------- | ------------------------------------------------ |
| Lowercase component name `<card />`                  | Treated as an HTML tag, nothing useful rendered | Use `<Card />`                                   |
| Mutating state directly (`items.push(x)`)            | No re-render or stale UI                        | Create a new array: `setItems([...items, x])`    |
| Forgetting `key` on list items                       | Console warning, state bugs on reorder          | Use a stable unique id                           |
| Reading state right after `setState`                 | Old value (snapshot)                            | Use the next value variable or an effect         |
| Fetching in the render body                          | Infinite loops, impure render                   | Do it in an effect or event handler              |
| Calling the handler: `onClick={handle()}`            | Runs during render                              | Pass the function: `onClick={handle}`            |
| Defining components inside components                | State loss, remounts                            | Move them to module scope                        |
| Removing StrictMode to silence double effects        | Hides real bugs                                 | Add cleanup, make code idempotent                |
| Using `.js` for files with JSX in Vite               | Syntax error                                    | Rename to `.jsx`                                 |
| Exposing secrets via `VITE_` variables               | Secret visible in bundle                        | Keep secrets on a server                         |

Calling versus passing a handler:

```jsx
<button onClick={handleClick()}>Wrong: runs immediately on every render</button>
<button onClick={handleClick}>Correct: React calls it on click</button>
<button onClick={() => handleClick(id)}>Correct: wrapper with arguments</button>
```

---

## Quick Cheat Sheet

```bash
# Create and run
npm create vite@latest my-app -- --template react
cd my-app && npm install && npm run dev
npm run build      # production bundle in dist/
npm run preview    # serve dist/ locally
```

```jsx
// main.jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App.jsx";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

| Concept             | One line summary                                                              |
| ------------------- | ----------------------------------------------------------------------------- |
| React               | Library for building UIs from components                                      |
| Declarative         | Describe the UI for a given state; React updates the DOM                      |
| Virtual DOM         | Tree of plain objects describing the UI                                       |
| Reconciliation      | Diffing old and new trees to apply the minimum DOM changes                    |
| Keys                | Stable identity for list items                                                |
| Render phases       | Trigger, render (pure), commit (DOM changes)                                  |
| State snapshot      | Each render sees fixed values; use updater functions for chained updates      |
| Batching            | Several updates give one render (all contexts since React 18)                 |
| StrictMode          | Dev only: double render, double effect to expose impurity                     |
| `createRoot`        | React 18+ entry API (`ReactDOM.render` is removed in 19)                      |
| `VITE_` prefix      | Needed to expose env variables to client code                                 |
| React 19            | Actions, `useActionState`, `use`, `ref` as prop, context as provider          |
| React Compiler      | Automatic memoisation at build time                                           |

---

## Practice Questions

**1. What is the difference between a library and a framework, and which is React?**

<details>
<summary>Answer</summary>

With a library you call the code; with a framework the framework calls your code and prescribes structure. React is a library focused on rendering UI. Routing, data fetching, and builds are provided by other tools or by frameworks built on React (Next.js, React Router framework mode).

</details>

**2. What is the virtual DOM?**

<details>
<summary>Answer</summary>

A lightweight tree of plain JavaScript objects (React elements) that describes what the UI should look like. React creates a new tree every render, compares it with the previous one, and applies only the differences to the real DOM.

</details>

**3. List the three heuristics React uses to diff trees efficiently.**

<details>
<summary>Answer</summary>

(1) Elements of different types produce different trees, so the subtree is rebuilt and its state is lost. (2) Elements of the same type are updated in place, changing only differing props. (3) Keys identify children in lists so React can match items across renders, even after reordering.

</details>

**4. What are the three steps of updating the screen?**

<details>
<summary>Answer</summary>

Trigger (initial render, state update, parent re-render, context change), render (call components purely to compute the new element tree), and commit (apply DOM changes, run layout effects, and later passive effects after paint).

</details>

**5. After `setCount(count + 1)` is called three times in one handler with `count` equal to 0, what is the final value? How do you get 3?**

<details>
<summary>Answer</summary>

The final value is 1, because every call uses the same snapshot value `count = 0`. To get 3 use updater functions: `setCount((c) => c + 1)` three times.

</details>

**6. Why do my components log twice and my effects run twice in development?**

<details>
<summary>Answer</summary>

`<StrictMode>` intentionally renders twice and runs a mount, cleanup, mount cycle for effects to reveal impure rendering and missing cleanups. It happens only in development. Fix the underlying code (add cleanup, remove side effects from render) rather than removing StrictMode.

</details>

**7. Which command creates a Vite React project, and why must JSX files use `.jsx`?**

<details>
<summary>Answer</summary>

`npm create vite@latest my-app -- --template react`. Vite only runs the JSX transform on `.jsx` and `.tsx` files by default, so JSX inside a `.js` file causes a syntax error.

</details>

**8. How do you expose an environment variable to a Vite React app, and is it safe for secrets?**

<details>
<summary>Answer</summary>

Prefix it with `VITE_` and read it with `import.meta.env.VITE_NAME`. It is not safe for secrets, because the value is embedded in the public JavaScript bundle. Keep secrets on a server.

</details>

**9. Name four things introduced or changed in React 19 that affect everyday code.**

<details>
<summary>Answer</summary>

`ref` is a regular prop (no `forwardRef`), `useActionState` and form Actions, the `use` API, and context rendered directly as a provider (`<ThemeContext value=...>`). Also `useOptimistic`, document metadata hoisting, ref cleanup functions, and removal of `ReactDOM.render` and `defaultProps` on function components.

</details>

**10. Why is defining a component inside another component a bug waiting to happen?**

<details>
<summary>Answer</summary>

The inner function is recreated on every render, so React sees a new component type each time, unmounts the previous instance, and mounts a new one. Its state and DOM (such as input focus and text) are lost. Define components at module level and pass data through props.

</details>
