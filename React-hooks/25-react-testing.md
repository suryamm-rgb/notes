# React Testing

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why and What to Test](#1-why-and-what-to-test)
2. [The Testing Landscape](#2-the-testing-landscape)
3. [Setting Up Vitest](#3-setting-up-vitest)
4. [Setting Up Jest](#4-setting-up-jest)
5. [Anatomy of a Test](#5-anatomy-of-a-test)
6. [Matchers and Assertions](#6-matchers-and-assertions)
7. [React Testing Library Philosophy](#7-react-testing-library-philosophy)
8. [Rendering and the screen Object](#8-rendering-and-the-screen-object)
9. [Queries: getBy, queryBy, findBy](#9-queries-getby-queryby-findby)
10. [Choosing the Right Query](#10-choosing-the-right-query)
11. [Simulating Users with user-event](#11-simulating-users-with-user-event)
12. [Testing Forms](#12-testing-forms)
13. [Async Tests](#13-async-tests)
14. [Mocking Functions and Modules](#14-mocking-functions-and-modules)
15. [Mocking the Network with MSW](#15-mocking-the-network-with-msw)
16. [Mocking fetch Directly](#16-mocking-fetch-directly)
17. [Testing Components That Use Context, Router or Query](#17-testing-components-that-use-context-router-or-query)
18. [Testing Custom Hooks](#18-testing-custom-hooks)
19. [Fake Timers and Dates](#19-fake-timers-and-dates)
20. [Snapshot Testing and Its Caveats](#20-snapshot-testing-and-its-caveats)
21. [Accessibility Testing](#21-accessibility-testing)
22. [Coverage and What It Means](#22-coverage-and-what-it-means)
23. [End-to-End Testing Pointer](#23-end-to-end-testing-pointer)
24. [Debugging Tests](#24-debugging-tests)
25. [Common Mistakes](#25-common-mistakes)
26. [Quick Cheat Sheet](#quick-cheat-sheet)
27. [Practice Questions](#practice-questions)

---

## 1. Why and What to Test

Tests are automated checks that your code still behaves correctly after changes. They give confidence to refactor, document intended behaviour and catch regressions before users do.

The guiding principle from the Testing Library docs:

> The more your tests resemble the way your software is used, the more confidence they can give you.

So test **behaviour that a user can observe**, not implementation details.

| Test | Good | Poor |
| --- | --- | --- |
| Counter | "Clicking Increment shows 1" | "State variable `count` equals 1" |
| Form | "Submitting an empty email shows an error message" | "`setError` was called" |
| List | "Shows 3 items after loading" | "`useEffect` ran once" |

What to prioritise:

1. Critical user flows (login, checkout, save).
2. Logic with branches and edge cases (validation, formatting, calculations).
3. Components with conditional rendering (loading, empty, error).
4. Bugs you have fixed (a regression test per bug).

What not to test: the React library itself, third-party libraries, trivial markup, private function names, exact CSS values.

---

## 2. The Testing Landscape

The testing pyramid (with the modern "trophy" emphasis on integration tests):

```text
        /\          End-to-end (Playwright, Cypress): few, slow, real browser
       /  \
      /----\        Integration (component + children + mocked network): the sweet spot
     /      \
    /--------\      Unit (pure functions, reducers, utils): many, fast
   /__________\     Static analysis (TypeScript, ESLint): free, always on
```

Tools:

| Purpose | Tool |
| --- | --- |
| Test runner and assertions | **Vitest** (Vite projects) or **Jest** |
| Component testing | **React Testing Library** (`@testing-library/react`) |
| Realistic user events | `@testing-library/user-event` |
| DOM matchers | `@testing-library/jest-dom` |
| Network mocking | **MSW** (Mock Service Worker) |
| E2E | **Playwright** or Cypress |
| Accessibility | `jest-axe` / `vitest-axe`, `eslint-plugin-jsx-a11y` |

Vitest and Jest share nearly the same API (`describe`, `it`, `expect`, `vi.fn` versus `jest.fn`). Choose Vitest in Vite projects; Jest is common in Create React App and Next.js legacy setups.

---

## 3. Setting Up Vitest

```bash
npm install -D vitest jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event
```

```js
// vite.config.js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  test: {
    environment: "jsdom",           // simulated browser DOM in Node
    globals: true,                  // describe, it, expect without importing
    setupFiles: "./src/test/setup.js",
    css: false,                     // skip processing CSS for speed
    coverage: { provider: "v8", reporter: ["text", "html"] },
  },
});
```

```js
// src/test/setup.js
import "@testing-library/jest-dom/vitest"; // adds matchers such as toBeInTheDocument
import { afterEach } from "vitest";
import { cleanup } from "@testing-library/react";

afterEach(() => {
  cleanup(); // unmount rendered trees (automatic when globals are enabled, explicit is safe)
});
```

```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run",
    "coverage": "vitest run --coverage"
  }
}
```

`npm test` runs in **watch mode** (re-runs affected tests on save). `vitest run` runs once, for CI.

JSDOM is not a real browser: it has no layout engine, so things such as `offsetWidth`, `IntersectionObserver`, `matchMedia` and `scrollIntoView` are missing or return zeros. Mock them in the setup file when needed:

```js
Object.defineProperty(window, "matchMedia", {
  writable: true,
  value: (query) => ({
    matches: false, media: query, onchange: null,
    addEventListener: () => {}, removeEventListener: () => {},
    addListener: () => {}, removeListener: () => {}, dispatchEvent: () => false,
  }),
});
window.HTMLElement.prototype.scrollIntoView = () => {};
```

---

## 4. Setting Up Jest

```bash
npm install -D jest jest-environment-jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event babel-jest @babel/preset-env @babel/preset-react
```

```js
// jest.config.js
module.exports = {
  testEnvironment: "jsdom",
  setupFilesAfterEnv: ["<rootDir>/src/test/setup.js"],
  moduleNameMapper: {
    "\\.(css|scss)$": "identity-obj-proxy", // stub style imports
    "\\.(png|jpg|svg)$": "<rootDir>/src/test/fileMock.js",
  },
};
```

```js
// src/test/setup.js
import "@testing-library/jest-dom";
```

Differences when migrating: replace `vi.fn()` with `jest.fn()`, `vi.mock` with `jest.mock`, `vi.useFakeTimers()` with `jest.useFakeTimers()`. Note that Vitest hoists `vi.mock` calls, like Jest hoists `jest.mock`.

The rest of this note uses Vitest syntax; swap `vi` for `jest` as needed.

---

## 5. Anatomy of a Test

```js
// sum.js
export const sum = (a, b) => a + b;
```

```js
// sum.test.js
import { describe, it, expect } from "vitest"; // not needed with globals: true
import { sum } from "./sum";

describe("sum", () => {
  it("adds two numbers", () => {
    expect(sum(2, 3)).toBe(5);
  });

  it("handles negative numbers", () => {
    expect(sum(-1, -2)).toBe(-3);
  });
});
```

Structure:

- `describe` groups related tests.
- `it` (alias `test`) defines one test with a readable name.
- `expect(value).matcher(expected)` asserts.
- Hooks: `beforeEach`, `afterEach`, `beforeAll`, `afterAll`.
- `it.each` for table-driven tests:

```js
it.each([
  [1, 1, 2],
  [2, 3, 5],
  [-1, 1, 0],
])("sum(%i, %i) = %i", (a, b, expected) => {
  expect(sum(a, b)).toBe(expected);
});
```

- `it.skip`, `it.only` and `it.todo("write this later")`.

Use the **Arrange, Act, Assert** pattern: set up, perform the action, check the result. Each test must be **independent**; never rely on the order of tests or on state left by an earlier test.

File naming: `Component.test.jsx` next to the component, or a `__tests__` folder.

---

## 6. Matchers and Assertions

Core matchers:

```js
expect(2 + 2).toBe(4);                       // Object.is equality (primitives, same reference)
expect({ a: 1 }).toEqual({ a: 1 });          // deep equality
expect([1, 2]).toContain(2);
expect("hello world").toMatch(/world/);
expect(null).toBeNull();
expect(undefined).toBeUndefined();
expect(value).toBeTruthy();
expect(0.1 + 0.2).toBeCloseTo(0.3);          // floating point
expect(() => fn()).toThrow("message");
expect(fn).toHaveBeenCalledTimes(1);
expect(fn).toHaveBeenCalledWith("a", 1);
expect({ a: 1, b: 2 }).toMatchObject({ a: 1 });   // subset
expect(promise).resolves.toBe("ok");
expect(promise).rejects.toThrow("boom");
expect(x).not.toBe(y);
```

DOM matchers from `jest-dom`:

```js
expect(el).toBeInTheDocument();
expect(el).toBeVisible();
expect(el).toBeDisabled();
expect(el).toBeEnabled();
expect(el).toBeChecked();
expect(el).toHaveTextContent("Hello");
expect(el).toHaveValue("abc");
expect(el).toHaveAttribute("href", "/home");
expect(el).toHaveClass("active");
expect(el).toHaveFocus();
expect(el).toHaveAccessibleName("Close");
expect(el).toHaveStyle({ display: "none" });
expect(input).toBeInvalid();
expect(input).toHaveAccessibleDescription("Required field");
```

Remember: `toBe` on objects compares references, so `expect({a:1}).toBe({a:1})` fails; use `toEqual`.

---

## 7. React Testing Library Philosophy

React Testing Library (RTL) renders your component into a jsdom document and gives you queries that find elements **the way users and assistive technology find them**: by role, label text, visible text and so on.

It deliberately does not expose component instances, state or props. You test through the rendered DOM and simulated interactions.

Consequences:

- Refactoring internals (renaming state, switching `useState` to `useReducer`) does not break tests.
- If a test can find your button by `getByRole("button", { name: "Save" })`, a screen reader user can find it too, so tests nudge you toward accessible markup.
- Avoid tests that look at class names or DOM structure unless that is the user-visible behaviour.

Do not use the older **Enzyme** library (shallow rendering, instance access); it does not support modern React.

---

## 8. Rendering and the screen Object

A first component test:

```jsx
// Counter.jsx
import { useState } from "react";

export function Counter({ initial = 0 }) {
  const [count, setCount] = useState(initial);
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount((c) => c + 1)}>Increment</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}
```

```jsx
// Counter.test.jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { Counter } from "./Counter";

describe("Counter", () => {
  it("renders the initial value", () => {
    render(<Counter initial={5} />);
    expect(screen.getByText("Count: 5")).toBeInTheDocument();
  });

  it("increments when the button is clicked", async () => {
    const user = userEvent.setup();
    render(<Counter />);

    await user.click(screen.getByRole("button", { name: /increment/i }));
    await user.click(screen.getByRole("button", { name: /increment/i }));

    expect(screen.getByText("Count: 2")).toBeInTheDocument();
  });

  it("resets", async () => {
    const user = userEvent.setup();
    render(<Counter initial={3} />);
    await user.click(screen.getByRole("button", { name: /reset/i }));
    expect(screen.getByText("Count: 0")).toBeInTheDocument();
  });
});
```

Notes:

- `render(ui)` mounts into a `div` appended to `document.body` and returns helpers (`rerender`, `unmount`, `container`, `asFragment`).
- `screen` is a global query object bound to `document.body`. Prefer it over destructuring queries from `render`.
- `rerender(<Counter initial={9} />)` updates props on the same instance.
- Cleanup is automatic after each test.
- React state updates triggered by events are wrapped in `act` for you by RTL and user-event.

---

## 9. Queries: getBy, queryBy, findBy

Each query has three families and "All" variants:

| Prefix | Returns | If none | If many | Use for |
| --- | --- | --- | --- | --- |
| `getBy...` | Element | **Throws** | Throws | Element must exist now |
| `queryBy...` | Element or `null` | `null` | Throws | Asserting **absence** |
| `findBy...` | Promise of element | Rejects after timeout (1000 ms) | Rejects | Element that appears **later** (async) |
| `getAllBy...` | Array | Throws | Array | Several elements |
| `queryAllBy...` | Array | `[]` | Array | Count, absence |
| `findAllBy...` | Promise of array | Rejects | Array | Several, async |

```jsx
// Exists now
expect(screen.getByRole("heading", { name: /dashboard/i })).toBeInTheDocument();

// Does NOT exist: use queryBy (getBy would throw before the assertion runs)
expect(screen.queryByText("Error")).not.toBeInTheDocument();

// Appears after an async operation
const item = await screen.findByText("Loaded item");

// Count
expect(screen.getAllByRole("listitem")).toHaveLength(3);
```

Scope a query to part of the page with `within`:

```jsx
import { within } from "@testing-library/react";

const row = screen.getByRole("row", { name: /alice/i });
expect(within(row).getByRole("button", { name: /delete/i })).toBeEnabled();
```

---

## 10. Choosing the Right Query

Follow the official priority order:

1. **Accessible to everyone**
   - `getByRole(role, { name })`: best, covers buttons, links, headings, inputs, lists, dialogs...
   - `getByLabelText`: form fields associated with labels.
   - `getByPlaceholderText`: only if no label (placeholders are not labels).
   - `getByText`: non-interactive text.
   - `getByDisplayValue`: current value of inputs.
2. **Semantic**
   - `getByAltText`: images.
   - `getByTitle`: title attributes.
3. **Escape hatch**
   - `getByTestId("user-card")`: with `data-testid` attributes. Use only when nothing else works.

```jsx
screen.getByRole("button", { name: /submit/i });
screen.getByRole("textbox", { name: /email/i });         // input with label "Email"
screen.getByRole("checkbox", { name: /remember me/i });
screen.getByRole("link", { name: /home/i });
screen.getByRole("heading", { level: 2, name: /settings/i });
screen.getByRole("alert");                                // role="alert" error messages
screen.getByRole("dialog");
screen.getByRole("combobox", { name: /country/i });
screen.getByLabelText(/password/i);
screen.getByRole("img", { name: /profile photo/i });
```

Text matching tips:

- Strings match the **whole text, case-sensitive**, with whitespace normalised. Use a regex with `i` for flexibility: `/submit/i`.
- Partial match: `getByText("Count", { exact: false })` or a regex.
- Custom function matcher for text broken across elements: `getByText((content, node) => node.textContent === "Total: $5")`.
- `screen.logTestingPlaygroundURL()` and `screen.debug()` help discover queries (section 24).
- Browser extension "Testing Playground" suggests the best query for an element.

Role queries also check **accessibility visibility**: hidden elements (`display: none`, `aria-hidden`) are excluded by default. Use `{ hidden: true }` to include them.

---

## 11. Simulating Users with user-event

`user-event` simulates real interaction sequences (a click includes hover, mousedown, focus, mouseup, click), unlike `fireEvent` which dispatches a single DOM event.

Always create an instance with `userEvent.setup()` **before** rendering, and `await` every call.

```jsx
import userEvent from "@testing-library/user-event";

const user = userEvent.setup();

await user.click(button);
await user.dblClick(el);
await user.hover(el);
await user.unhover(el);
await user.type(input, "hello");              // clicks the input first, then types
await user.type(input, "{Enter}");            // special keys in braces
await user.type(input, "abc{Backspace}");
await user.clear(input);
await user.keyboard("{Shift>}A{/Shift}");     // low level keyboard
await user.tab();                             // move focus
await user.selectOptions(select, "uk");       // by value or label
await user.upload(fileInput, new File(["x"], "x.png", { type: "image/png" }));
await user.paste("copied text");
```

Setting a literal brace in `type`: write `{{` for `{`.

Options:

```js
const user = userEvent.setup({ delay: null });   // no artificial delay (speeds tests, needed with fake timers)
// With fake timers: userEvent.setup({ advanceTimers: vi.advanceTimersByTime })
```

Only use `fireEvent` for events `user-event` cannot represent (for example custom events or specific low-level cases).

```jsx
it("disables the button while a request runs", async () => {
  const user = userEvent.setup();
  render(<SaveButton onSave={() => new Promise(() => {})} />);

  const button = screen.getByRole("button", { name: /save/i });
  await user.click(button);

  expect(button).toBeDisabled();
});
```

---

## 12. Testing Forms

```jsx
// LoginForm.jsx
import { useState } from "react";

export function LoginForm({ onSubmit }) {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");

  function handleSubmit(e) {
    e.preventDefault();
    if (!email.includes("@")) return setError("Enter a valid email");
    if (password.length < 8) return setError("Password must be at least 8 characters");
    setError("");
    onSubmit({ email, password });
  }

  return (
    <form onSubmit={handleSubmit} noValidate>
      <label htmlFor="email">Email</label>
      <input id="email" type="email" value={email} onChange={(e) => setEmail(e.target.value)} />

      <label htmlFor="password">Password</label>
      <input id="password" type="password" value={password} onChange={(e) => setPassword(e.target.value)} />

      {error && <p role="alert">{error}</p>}
      <button type="submit">Log in</button>
    </form>
  );
}
```

```jsx
// LoginForm.test.jsx
describe("LoginForm", () => {
  it("submits valid credentials", async () => {
    const user = userEvent.setup();
    const handleSubmit = vi.fn();
    render(<LoginForm onSubmit={handleSubmit} />);

    await user.type(screen.getByLabelText(/email/i), "ana@example.com");
    await user.type(screen.getByLabelText(/password/i), "supersecret");
    await user.click(screen.getByRole("button", { name: /log in/i }));

    expect(handleSubmit).toHaveBeenCalledTimes(1);
    expect(handleSubmit).toHaveBeenCalledWith({ email: "ana@example.com", password: "supersecret" });
  });

  it("shows an error for an invalid email and does not submit", async () => {
    const user = userEvent.setup();
    const handleSubmit = vi.fn();
    render(<LoginForm onSubmit={handleSubmit} />);

    await user.type(screen.getByLabelText(/email/i), "not-an-email");
    await user.click(screen.getByRole("button", { name: /log in/i }));

    expect(screen.getByRole("alert")).toHaveTextContent("Enter a valid email");
    expect(handleSubmit).not.toHaveBeenCalled();
  });

  it("shows a password error", async () => {
    const user = userEvent.setup();
    render(<LoginForm onSubmit={vi.fn()} />);

    await user.type(screen.getByLabelText(/email/i), "a@b.co");
    await user.type(screen.getByLabelText(/password/i), "short");
    await user.click(screen.getByRole("button", { name: /log in/i }));

    expect(await screen.findByRole("alert")).toHaveTextContent(/at least 8/i);
  });
});
```

Notice the tests use labels and roles, so a missing `htmlFor` association would fail the test. That is a feature: it catches inaccessible forms.

---

## 13. Async Tests

When something happens after a promise, timer or network call, the DOM updates **later**. Never assert immediately.

```jsx
// UserList.jsx
export function UserList() {
  const [users, setUsers] = useState(null);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch("/api/users")
      .then((r) => (r.ok ? r.json() : Promise.reject(new Error("Failed to load"))))
      .then(setUsers)
      .catch(setError);
  }, []);

  if (error) return <p role="alert">{error.message}</p>;
  if (!users) return <p>Loading...</p>;
  return <ul>{users.map((u) => <li key={u.id}>{u.name}</li>)}</ul>;
}
```

Three tools for waiting:

```jsx
// 1. findBy: preferred for "wait until this element appears"
expect(await screen.findByText("Ana")).toBeInTheDocument();

// 2. waitFor: for assertions that are not simple appearance
await waitFor(() => expect(handler).toHaveBeenCalledTimes(1));

// 3. waitForElementToBeRemoved: spinner disappears
await waitForElementToBeRemoved(() => screen.queryByText("Loading..."));
```

Rules for `waitFor`:

- Put **one assertion** (or a related few) in the callback. The callback is retried every 50 ms until it passes or the timeout (1000 ms) expires.
- Do not perform side effects inside the callback (a click inside `waitFor` would be repeated).
- Do not wrap `getBy` queries in `waitFor`; use `findBy` instead.
- Return the awaited call: always `await` it, otherwise the test ends early and passes falsely.

Typical flow of an async test:

```jsx
it("shows loading, then users", async () => {
  render(<UserList />);
  expect(screen.getByText("Loading...")).toBeInTheDocument();          // synchronous initial state
  expect(await screen.findByText("Ana")).toBeInTheDocument();          // wait for data
  expect(screen.queryByText("Loading...")).not.toBeInTheDocument();    // spinner gone
});
```

The warning "An update to X inside a test was not wrapped in act(...)" usually means a state update happened after the test finished or while you were not awaiting. Fix it by awaiting the UI change (`findBy`), not by sprinkling `act` everywhere.

---

## 14. Mocking Functions and Modules

### Mock functions (spies)

```js
const fn = vi.fn();                         // records calls
fn("a", 1);
expect(fn).toHaveBeenCalledWith("a", 1);

const getPrice = vi.fn().mockReturnValue(10);
const getUser = vi.fn().mockResolvedValue({ id: 1 });     // async
const failing = vi.fn().mockRejectedValue(new Error("x"));
const custom = vi.fn((a, b) => a + b);                    // implementation
fn.mockReturnValueOnce(1).mockReturnValueOnce(2);          // different results per call
```

Spy on an existing method:

```js
const spy = vi.spyOn(console, "error").mockImplementation(() => {}); // silence expected errors
// ...
spy.mockRestore();
```

### Mocking modules

```js
// Mock an entire module (hoisted to the top of the file)
vi.mock("./api", () => ({
  getUser: vi.fn(),
}));

import { getUser } from "./api";

it("shows the user", async () => {
  getUser.mockResolvedValue({ name: "Ana" });
  render(<Profile id={1} />);
  expect(await screen.findByText("Ana")).toBeInTheDocument();
});
```

Partial mocks keep the rest of the module:

```js
vi.mock("./utils", async (importOriginal) => ({
  ...(await importOriginal()),
  generateId: () => "fixed-id",
}));
```

Mock a hook from a library only when necessary, for example the router's `useNavigate`:

```js
const navigate = vi.fn();
vi.mock("react-router-dom", async (importOriginal) => ({
  ...(await importOriginal()),
  useNavigate: () => navigate,
}));
```

Cleanup between tests: `vi.clearAllMocks()` (reset calls), `vi.resetAllMocks()` (also reset implementations), `vi.restoreAllMocks()` (restore spies). Configure `clearMocks: true` or `restoreMocks: true` in the config to do it automatically.

Philosophy: the more you mock, the less your test proves. **Mock at the boundary** (the network, the clock, the browser APIs), not your own components and hooks.

---

## 15. Mocking the Network with MSW

Mock Service Worker intercepts requests at the network level. Your component runs its real `fetch` or axios code unmodified, so tests exercise the real data layer, loading states and error handling.

```bash
npm install -D msw
```

### Define handlers

```js
// src/test/handlers.js
import { http, HttpResponse, delay } from "msw";

export const handlers = [
  http.get("/api/users", () =>
    HttpResponse.json([
      { id: 1, name: "Ana" },
      { id: 2, name: "Ben" },
    ])
  ),

  http.get("/api/users/:id", ({ params }) =>
    HttpResponse.json({ id: Number(params.id), name: `User ${params.id}` })
  ),

  http.post("/api/users", async ({ request }) => {
    const body = await request.json();
    return HttpResponse.json({ id: 3, ...body }, { status: 201 });
  }),
];
```

### Server for Node tests

```js
// src/test/server.js
import { setupServer } from "msw/node";
import { handlers } from "./handlers";

export const server = setupServer(...handlers);
```

```js
// src/test/setup.js (add)
import { beforeAll, afterEach, afterAll } from "vitest";
import { server } from "./server";

beforeAll(() => server.listen({ onUnhandledRequest: "error" })); // fail on unexpected requests
afterEach(() => server.resetHandlers());                         // remove per-test overrides
afterAll(() => server.close());
```

### Use it in tests

```jsx
it("renders users from the API", async () => {
  render(<UserList />);
  expect(await screen.findByText("Ana")).toBeInTheDocument();
  expect(screen.getByText("Ben")).toBeInTheDocument();
});

it("shows an error when the server fails", async () => {
  // Override for this test only
  server.use(http.get("/api/users", () => new HttpResponse(null, { status: 500 })));

  render(<UserList />);
  expect(await screen.findByRole("alert")).toHaveTextContent(/failed/i);
});

it("shows loading state for slow responses", async () => {
  server.use(
    http.get("/api/users", async () => {
      await delay(200);
      return HttpResponse.json([]);
    })
  );
  render(<UserList />);
  expect(screen.getByText("Loading...")).toBeInTheDocument();
  await waitForElementToBeRemoved(() => screen.queryByText("Loading..."));
});

it("network error", async () => {
  server.use(http.get("/api/users", () => HttpResponse.error()));
  // ...
});
```

Details:

- Relative URLs (`/api/users`) need a base in the Node environment. In jsdom, `fetch` resolves against `http://localhost:3000` by default (set `environmentOptions.jsdom.url` in the config), or use absolute URLs in handlers.
- Need Node 18+ for a global `fetch`, or a polyfill.
- The same handlers can power the browser dev server (`setupWorker`) and Storybook, so a backend is not required to develop the UI.
- Assert on what the request **contained**, not on whether a mock was called, by capturing the request body in the handler or asserting on the UI result.

---

## 16. Mocking fetch Directly

For a very small project you can skip MSW and stub the global:

```js
beforeEach(() => {
  vi.stubGlobal("fetch", vi.fn());
});
afterEach(() => {
  vi.unstubAllGlobals();
});

it("loads users", async () => {
  fetch.mockResolvedValueOnce({
    ok: true,
    json: async () => [{ id: 1, name: "Ana" }],
  });

  render(<UserList />);
  expect(await screen.findByText("Ana")).toBeInTheDocument();
  expect(fetch).toHaveBeenCalledWith("/api/users");
});

it("handles server errors", async () => {
  fetch.mockResolvedValueOnce({ ok: false, status: 500, json: async () => ({}) });
  render(<UserList />);
  expect(await screen.findByRole("alert")).toBeInTheDocument();
});
```

Weaknesses: you hard-code the shape of `Response`, tests are coupled to exactly how you call `fetch` (arguments, number of calls), and each test needs its own setup. MSW avoids all of this, so prefer it as the project grows. With axios, mock the instance module (`vi.mock("axios")`) or use MSW.

---

## 17. Testing Components That Use Context, Router or Query

Components often need providers. Create a custom `render` helper that wraps them all.

```jsx
// src/test/test-utils.jsx
import { render } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { MemoryRouter } from "react-router-dom";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { ThemeProvider } from "../ThemeProvider";

function createTestQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: { retry: false, gcTime: Infinity }, // do not retry failures, they slow tests down
      mutations: { retry: false },
    },
  });
}

export function renderWithProviders(ui, { route = "/", queryClient = createTestQueryClient(), ...options } = {}) {
  function Wrapper({ children }) {
    return (
      <QueryClientProvider client={queryClient}>
        <ThemeProvider>
          <MemoryRouter initialEntries={[route]}>{children}</MemoryRouter>
        </ThemeProvider>
      </QueryClientProvider>
    );
  }
  return {
    user: userEvent.setup(),
    queryClient,
    ...render(ui, { wrapper: Wrapper, ...options }),
  };
}

export * from "@testing-library/react";
```

Rules:

- Create a **new `QueryClient` per test** so the cache does not leak between tests.
- Turn `retry` off, or a failing request will retry three times and the test times out waiting.
- Use `MemoryRouter` with `initialEntries` to start at a given URL. For route params, wrap the element in `<Routes><Route path="/users/:id" element={...} /></Routes>`.
- For Redux, create a store per test with `preloadedState` (see note 22). For Zustand, reset the store in `beforeEach` (note 23).

```jsx
it("renders the user detail route", async () => {
  renderWithProviders(
    <Routes><Route path="/users/:id" element={<UserDetail />} /></Routes>,
    { route: "/users/1" }
  );
  expect(await screen.findByRole("heading", { name: "User 1" })).toBeInTheDocument();
});
```

Testing navigation: render the app routes in a `MemoryRouter`, click a link, and assert the new page content appears. This is better than checking that `navigate` was called.

---

## 18. Testing Custom Hooks

Hooks can only run inside components. RTL provides `renderHook`, which renders a tiny test component for you.

```jsx
// useCounter.js
import { useState, useCallback } from "react";

export function useCounter(initial = 0) {
  const [count, setCount] = useState(initial);
  const increment = useCallback(() => setCount((c) => c + 1), []);
  const reset = useCallback(() => setCount(initial), [initial]);
  return { count, increment, reset };
}
```

```jsx
import { renderHook, act } from "@testing-library/react";
import { useCounter } from "./useCounter";

describe("useCounter", () => {
  it("starts with the initial value", () => {
    const { result } = renderHook(() => useCounter(5));
    expect(result.current.count).toBe(5);
  });

  it("increments", () => {
    const { result } = renderHook(() => useCounter());

    act(() => {
      result.current.increment(); // state updates outside user events need act
    });

    expect(result.current.count).toBe(1);
  });

  it("reacts to prop changes with rerender", () => {
    const { result, rerender } = renderHook(({ initial }) => useCounter(initial), {
      initialProps: { initial: 0 },
    });
    rerender({ initial: 10 });
    act(() => result.current.reset());
    expect(result.current.count).toBe(10);
  });
});
```

Notes:

- `result.current` always holds the **latest** returned value. Do not destructure it once and reuse it after updates.
- Wrap anything that changes state in `act(...)`.
- Hooks needing providers: `renderHook(() => useTheme(), { wrapper: ThemeProvider })`.
- Async hooks: `await waitFor(() => expect(result.current.status).toBe("success"))`.

```jsx
// Hook using TanStack Query
const wrapper = ({ children }) => (
  <QueryClientProvider client={createTestQueryClient()}>{children}</QueryClientProvider>
);

const { result } = renderHook(() => useUser(1), { wrapper });
await waitFor(() => expect(result.current.isSuccess).toBe(true));
expect(result.current.data.name).toBe("User 1");
```

When a hook is only used by one component, testing the component often covers it better. Test hooks directly when they are reusable and have meaningful logic.

---

## 19. Fake Timers and Dates

Timers (`setTimeout`, `setInterval`, debounce) make tests slow or flaky. Fake them.

```jsx
describe("Debounced search", () => {
  beforeEach(() => vi.useFakeTimers());
  afterEach(() => {
    vi.runOnlyPendingTimers();
    vi.useRealTimers();
  });

  it("calls onSearch after 300ms", async () => {
    const onSearch = vi.fn();
    // user-event must be told how to advance fake timers
    const user = userEvent.setup({ advanceTimers: vi.advanceTimersByTime });
    render(<SearchBox onSearch={onSearch} />);

    await user.type(screen.getByRole("searchbox"), "react");
    expect(onSearch).not.toHaveBeenCalled();

    act(() => {
      vi.advanceTimersByTime(300);
    });
    expect(onSearch).toHaveBeenCalledWith("react");
  });
});
```

Control the date: `vi.setSystemTime(new Date("2025-01-15T10:00:00Z"))`. Always use UTC in tests to avoid time zone failures on other machines.

`findBy` and `waitFor` use real timers internally and can conflict with fake timers; they do work with Vitest and Jest fake timers in recent versions, but if a test hangs, advance the timers explicitly.

---

## 20. Snapshot Testing and Its Caveats

A snapshot test serialises output into a file and compares it on later runs.

```jsx
it("renders the badge", () => {
  const { asFragment } = render(<Badge label="New" />);
  expect(asFragment()).toMatchSnapshot();                     // writes __snapshots__/Badge.test.jsx.snap
});

// Inline snapshot: stored in the test file itself, easier to review
expect(screen.getByRole("status")).toMatchInlineSnapshot();
```

Update after an intended change: `vitest -u` (or press `u` in watch mode).

Caveats:

1. **Brittle**: any markup, class or whitespace change fails the test, including harmless ones.
2. **Update fatigue**: developers press "update" without reading the diff, so regressions slip in. The test then protects nothing.
3. **No intent**: a snapshot does not say what behaviour matters, only what the output was.
4. **Large snapshots** are not reviewed in pull requests.
5. They couple tests to implementation (class names, structure).
6. Unstable data (dates, random ids) makes them flaky unless mocked.

Where snapshots are reasonable:

- **Small, stable, serialisable outputs**: a pure function result, a generated config, an error message object, an API payload builder.
- Inline snapshots of small chunks.
- Tests of icon or SVG generation.

Prefer explicit assertions: `expect(screen.getByRole("status")).toHaveTextContent("New")`. For visual regressions, use a dedicated tool (Storybook with Chromatic, Playwright screenshots) rather than DOM snapshots.

---

## 21. Accessibility Testing

Automated tools catch roughly a third of accessibility problems (missing labels, bad contrast in some cases, invalid ARIA). They complement but do not replace manual checks with a keyboard and screen reader.

```bash
npm install -D vitest-axe     # or jest-axe
```

```jsx
import { axe } from "vitest-axe";
import * as matchers from "vitest-axe/matchers";
expect.extend(matchers);

it("has no detectable accessibility violations", async () => {
  const { container } = render(<LoginForm onSubmit={vi.fn()} />);
  expect(await axe(container)).toHaveNoViolations();
});
```

Role-based RTL queries are themselves an accessibility check, because if the control cannot be found by role and name, assistive technology will struggle too. Also test keyboard use:

```jsx
await user.tab();
expect(screen.getByRole("button", { name: /save/i })).toHaveFocus();
await user.keyboard("{Enter}");
```

Add `eslint-plugin-jsx-a11y` for static checks while you write code.

---

## 22. Coverage and What It Means

```bash
vitest run --coverage      # needs @vitest/coverage-v8
```

The report lists statements, branches, functions and lines executed by tests.

- Coverage shows what code ran, **not** whether the assertions were meaningful. A test that renders a component without asserting anything gives 100 percent coverage and zero protection.
- A target of 100 percent leads to low-value tests. A reasonable team goal is 70-90 percent with attention to critical paths.
- Look at **uncovered branches** (error paths, empty states) to find missing scenarios.
- Enforce a floor in CI so coverage cannot silently drop:

```js
test: { coverage: { thresholds: { lines: 80, branches: 70 } } }
```

Mutation testing (Stryker) measures test quality more honestly by changing the code and checking whether tests fail.

---

## 23. End-to-End Testing Pointer

Unit and integration tests in jsdom cannot cover real browser behaviour: actual navigation, cookies, layout, file downloads, real network and authentication flows. End-to-end (E2E) tests drive a real browser against a running app.

**Playwright** is the common modern choice (Cypress is another).

```bash
npm init playwright@latest
```

```js
// e2e/login.spec.js
import { test, expect } from "@playwright/test";

test("user can log in and see the dashboard", async ({ page }) => {
  await page.goto("http://localhost:5173/login");

  await page.getByLabel("Email").fill("ana@example.com");
  await page.getByLabel("Password").fill("supersecret");
  await page.getByRole("button", { name: "Log in" }).click();

  await expect(page).toHaveURL(/dashboard/);
  await expect(page.getByRole("heading", { name: "Dashboard" })).toBeVisible();
});
```

Notice the locators mirror Testing Library queries (`getByRole`, `getByLabel`). Playwright **auto-waits** for elements, so you rarely need manual waits, and `expect` assertions retry automatically.

Guidelines:

- Keep E2E tests few and focused on critical journeys (sign up, checkout, core CRUD).
- They are slower and more fragile, so run them in CI against a test environment, with seeded data.
- Use test accounts, never production data.
- Use traces (`--trace on`) and screenshots on failure for debugging.
- Component testing in a real browser (Playwright component testing, Vitest Browser Mode, Storybook interaction tests) is a middle ground when jsdom is not enough.

---

## 24. Debugging Tests

```jsx
screen.debug();                       // prints the entire DOM
screen.debug(screen.getByRole("form")); // prints one element
screen.logTestingPlaygroundURL();     // opens a URL suggesting queries for the current DOM
```

When a role query fails, the error message lists all **available roles and names** in the DOM. Read it; it usually shows the exact problem (missing label, wrong name, hidden element).

```text
TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "/save/i"
Here are the accessible roles:
  button:
  Name "Cancel":
  <button />
```

Other tips:

- Run a single test with `it.only`, or `vitest -t "name pattern"`, or `vitest path/to/file`.
- Use the Vitest UI: `npx vitest --ui`.
- Increase timeouts for a slow test: `it("...", async () => {...}, 10_000)` or `waitFor(cb, { timeout: 3000 })`.
- Make sure all promises are awaited. Un-awaited `user.click` calls are a top cause of flaky tests.
- Flaky tests: look for shared state, real timers, order dependence and un-awaited async work.
- `configure({ asyncUtilTimeout: 2000 })` changes the global `waitFor` and `findBy` timeout.
- If the test passes alone but fails in the full run, the tests are leaking state (mocks, singletons, DOM, stores).

---

## 25. Common Mistakes

| Mistake | Fix |
| --- | --- |
| Testing implementation details (state values, method names) | Assert what the user sees and can do |
| `getBy` to assert absence | Use `queryBy` with `not.toBeInTheDocument()` |
| Asserting right after an async action | Use `findBy` or `await waitFor` |
| Forgetting `await` on `user.click` and `waitFor` | Always await; the test may pass falsely or be flaky |
| Using `fireEvent` for typing and clicking | Use `userEvent.setup()` |
| Calling `userEvent.setup()` after `render` or sharing across tests | Create per test, before render |
| Using `getByTestId` first | Prefer role, label and text queries |
| Putting side effects inside `waitFor` | Perform the action first, then `waitFor` only the assertion |
| Multiple assertions or `getBy` queries inside `waitFor` | Keep it to one retryable assertion, or use `findBy` |
| Not resetting mocks, stores or the QueryClient between tests | Per-test setup and `restoreMocks` |
| Leaving query `retry` on in tests | Set `retry: false` in the test client |
| Mocking your own components and hooks everywhere | Mock only boundaries (network, time, browser APIs) |
| Snapshot of the entire component tree | Explicit assertions; small inline snapshots only |
| Real timers with debounce or polling code | Fake timers |
| Expecting jsdom to compute layout (width, scroll, visibility by CSS in files) | Mock or move the test to a real browser |
| `expect(obj).toBe({...})` | `toEqual` for deep equality |
| Chasing 100 percent coverage | Test critical behaviour and edge cases |
| Querying by exact text with trailing spaces or split nodes | Use regex or a function matcher |

---

## Quick Cheat Sheet

```text
Setup (Vitest)
  npm i -D vitest jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event
  vite.config: test: { environment: "jsdom", globals: true, setupFiles }
  setup.js:    import "@testing-library/jest-dom/vitest"

Test skeleton
  describe / it / expect / beforeEach / afterEach / it.each / it.todo

Render and query
  render(<C />)                           screen.debug()
  getByRole("button", { name: /save/i })  exists now (throws)
  queryByText("x")                        absence (null)
  await findByText("x")                   appears later (async)
  getAllBy / queryAllBy / findAllBy       multiple
  within(el).getByRole(...)               scope
  Priority: role > label > placeholder > text > display value > alt > title > testid

Interact
  const user = userEvent.setup()          before render
  await user.click / type / clear / selectOptions / tab / keyboard / upload / hover

Assert (jest-dom)
  toBeInTheDocument, toBeVisible, toBeDisabled, toHaveTextContent, toHaveValue,
  toHaveAttribute, toHaveClass, toHaveFocus, toBeChecked, toHaveAccessibleName

Async
  findBy*            appears
  waitFor(() => expect(...))   retry one assertion
  waitForElementToBeRemoved    spinner gone

Mock
  vi.fn(), vi.spyOn, vi.mock("./mod"), mockResolvedValue
  MSW: http.get("/api/x", () => HttpResponse.json(...)); server.use(...) per test override
  setup: listen({ onUnhandledRequest: "error" }), resetHandlers, close

Hooks
  const { result, rerender } = renderHook(() => useX(), { wrapper })
  act(() => result.current.fn())

Providers
  custom render with QueryClient (retry:false, new per test), Router (MemoryRouter), Theme, Store

Time
  vi.useFakeTimers(); userEvent.setup({ advanceTimers: vi.advanceTimersByTime }); vi.useRealTimers()

Snapshots: small and stable only. E2E: Playwright for critical journeys.
```

---

## Practice Questions

**1.** What is the guiding principle of React Testing Library and how does it affect what you assert?

<details>
<summary>Answer</summary>

Tests should resemble how users use the software. You query elements the way users and assistive technology find them (role, label, text) and assert on visible behaviour, not on state, props or internal function calls. Refactors that keep behaviour do not break such tests.
</details>

**2.** When do you use `getBy`, `queryBy` and `findBy`?

<details>
<summary>Answer</summary>

`getBy` for an element that must exist right now (throws if missing). `queryBy` when asserting an element is absent (returns `null`). `findBy` when the element appears asynchronously (returns a promise that retries until timeout).
</details>

**3.** Why should you prefer `userEvent.setup()` over `fireEvent`, and what must you remember when using it?

<details>
<summary>Answer</summary>

`user-event` simulates complete realistic interaction sequences (hover, focus, key presses, pointer events), while `fireEvent` dispatches a single DOM event. Call `setup()` before rendering and `await` every interaction because they are asynchronous.
</details>

**4.** What is the recommended priority order for queries?

<details>
<summary>Answer</summary>

`getByRole` first, then `getByLabelText`, `getByPlaceholderText`, `getByText`, `getByDisplayValue`, then `getByAltText` and `getByTitle`, and `getByTestId` only as a last resort.
</details>

**5.** Why is `await waitFor(() => { user.click(btn); expect(x).toBe(1); })` a mistake?

<details>
<summary>Answer</summary>

`waitFor` retries its callback repeatedly, so the click would be performed multiple times, and the un-awaited click is async. Perform the action once outside `waitFor`, then use `waitFor` (or `findBy`) only for the assertion.
</details>

**6.** Why prefer MSW over mocking `fetch` or a hook directly?

<details>
<summary>Answer</summary>

MSW intercepts at the network layer, so your real code (fetch or axios, error handling, loading states, query library) runs unmodified. Handlers are reusable across tests, the browser and Storybook, are not coupled to how you call `fetch`, and can simulate delays, errors and network failures easily.
</details>

**7.** What must you do to the TanStack Query client in tests?

<details>
<summary>Answer</summary>

Create a new `QueryClient` for every test (to avoid cache leaking between tests) and set `retry: false`, otherwise failing requests are retried with backoff and tests wait or time out.
</details>

**8.** How do you test a custom hook, and when do you need `act`?

<details>
<summary>Answer</summary>

Use `renderHook(() => useHook(args), { wrapper })` and read `result.current`. Wrap calls that update state outside of user events, such as calling a returned function directly, in `act(() => { ... })`. For async changes use `await waitFor(...)`.
</details>

**9.** Give three caveats of snapshot testing and one good use.

<details>
<summary>Answer</summary>

They are brittle (harmless markup changes fail), developers blindly update them so regressions slip through, and large snapshots are unreadable and not tied to intended behaviour. Reasonable use: small, stable outputs such as a pure function result or a short inline snapshot of a config or serialised payload.
</details>

**10.** What can E2E tests cover that jsdom-based tests cannot, and what tool is commonly used?

<details>
<summary>Answer</summary>

Real browser behaviour: layout, real navigation, cookies, authentication flows, downloads and the integration of the full stack. Playwright (or Cypress) drives a real browser. Keep E2E tests few and focused on critical user journeys because they are slower and more fragile.
</details>
