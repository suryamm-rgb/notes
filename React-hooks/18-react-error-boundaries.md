# React Error Boundaries

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [The Problem Error Boundaries Solve](#1-the-problem-error-boundaries-solve)
2. [A Class Based Error Boundary](#2-a-class-based-error-boundary)
3. [How Error Boundaries Work](#3-how-error-boundaries-work)
4. [Placement and Granularity](#4-placement-and-granularity)
5. [The react-error-boundary Library](#5-the-react-error-boundary-library)
6. [Resetting an Error Boundary](#6-resetting-an-error-boundary)
7. [Logging and Monitoring](#7-logging-and-monitoring)
8. [What Error Boundaries Do Not Catch](#8-what-error-boundaries-do-not-catch)
9. [Handling Async and Event Errors](#9-handling-async-and-event-errors)
10. [Error Boundaries with Suspense and Data Libraries](#10-error-boundaries-with-suspense-and-data-libraries)
11. [Error Boundaries in Frameworks and Routers](#11-error-boundaries-in-frameworks-and-routers)
12. [React 19 Error Reporting Options](#12-react-19-error-reporting-options)
13. [Designing Good Error UI](#13-designing-good-error-ui)
14. [Testing Error Boundaries](#14-testing-error-boundaries)
15. [Common Mistakes](#15-common-mistakes)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

---

## 1. The Problem Error Boundaries Solve

In React, an uncaught error thrown while rendering **unmounts the entire component tree** (since React 16). Users see a blank white page.

```jsx
function Profile({ user }) {
  return <h1>{user.name.toUpperCase()}</h1>; // user is undefined: TypeError
}

function App() {
  return (
    <>
      <Header />
      <Profile />   {/* crash here removes Header, Footer, everything */}
      <Footer />
    </>
  );
}
```

An **error boundary** is a component that catches errors thrown by its **descendants** during rendering and displays a fallback UI instead of crashing the whole app. It is the React equivalent of a `try/catch` for the component tree.

---

## 2. A Class Based Error Boundary

Today, the error boundary mechanism is only available through **class components** that define at least one of two lifecycle methods:

| Method | When it runs | Purpose |
|--------|--------------|---------|
| `static getDerivedStateFromError(error)` | During the render phase, after a descendant throws | Return new state so the next render shows the fallback |
| `componentDidCatch(error, info)` | During the commit phase | Side effects: logging, reporting |

### 2.1 Minimal boundary

```jsx
import { Component } from "react";

class ErrorBoundary extends Component {
  state = { hasError: false, error: null };

  static getDerivedStateFromError(error) {
    // Pure function: no side effects here
    return { hasError: true, error };
  }

  componentDidCatch(error, info) {
    // Side effects allowed
    console.error("Caught:", error);
    console.error("Component stack:", info.componentStack);
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback ?? <h2>Something went wrong.</h2>;
    }
    return this.props.children;
  }
}

export default ErrorBoundary;
```

Usage:

```jsx
<ErrorBoundary fallback={<p>Profile failed to load</p>}>
  <Profile />
</ErrorBoundary>
```

### 2.2 A more complete boundary

```jsx
class ErrorBoundary extends Component {
  state = { error: null };

  static getDerivedStateFromError(error) {
    return { error };
  }

  componentDidCatch(error, info) {
    this.props.onError?.(error, info);
  }

  reset = () => {
    this.props.onReset?.();
    this.setState({ error: null });
  };

  render() {
    const { error } = this.state;
    const { fallbackRender, FallbackComponent, fallback, children } = this.props;

    if (error) {
      if (fallbackRender) return fallbackRender({ error, reset: this.reset });
      if (FallbackComponent) return <FallbackComponent error={error} reset={this.reset} />;
      return fallback ?? <p role="alert">Something went wrong.</p>;
    }
    return children;
  }
}
```

### 2.3 Why a class?

Hooks have no equivalent of `getDerivedStateFromError` or `componentDidCatch`. There is no official hook version. You write the class once and reuse it everywhere, or use the `react-error-boundary` library.

---

## 3. How Error Boundaries Work

### 3.1 Flow

1. A descendant throws during render (or in a lifecycle method / constructor).
2. React unwinds to the nearest ancestor error boundary (a class with one of the methods above).
3. `getDerivedStateFromError` runs and updates the boundary's state.
4. The boundary re-renders, now showing the fallback.
5. `componentDidCatch` runs after commit for logging.
6. If the fallback itself throws, the error propagates to the **next** boundary above.

### 3.2 A boundary cannot catch its own errors

The boundary catches errors from its **children**, not from its own `render`. An error inside the boundary's fallback or its own render bubbles to a parent boundary.

```jsx
<ErrorBoundary>            {/* catches Child errors */}
  <Child />
</ErrorBoundary>

// If ErrorBoundary.render throws, the nearest boundary ABOVE it handles it.
```

### 3.3 What gets unmounted

Only the subtree **under the boundary** is replaced. Siblings and ancestors stay mounted and keep their state.

```jsx
<Header />                      {/* stays */}
<ErrorBoundary>
  <Widget />                    {/* replaced by fallback */}
</ErrorBoundary>
<Footer />                      {/* stays */}
```

### 3.4 Development vs production

In development, React shows the red error overlay (Vite/CRA/Next) even if a boundary caught the error; close it to see the fallback. In production only the fallback appears.

### 3.5 Retries

React may retry rendering once synchronously before giving up (to recover from concurrent rendering inconsistencies). You can therefore see an error logged twice in development.

---

## 4. Placement and Granularity

Where you put boundaries defines **how much UI is lost** when something fails.

### 4.1 Three levels

```jsx
// 1. App-level: last line of defense
<ErrorBoundary FallbackComponent={FullPageError}>
  <App />
</ErrorBoundary>

// 2. Route/page-level: keep navigation/layout alive
<Layout>
  <ErrorBoundary FallbackComponent={PageError} resetKeys={[location.pathname]}>
    <Outlet />
  </ErrorBoundary>
</Layout>

// 3. Widget-level: isolate risky or third-party components
<Dashboard>
  <ErrorBoundary fallback={<p>Chart unavailable</p>}>
    <RevenueChart />
  </ErrorBoundary>
  <ErrorBoundary fallback={<p>Feed unavailable</p>}>
    <ActivityFeed />
  </ErrorBoundary>
</Dashboard>
```

### 4.2 Guidelines

| Scenario | Boundary? |
|----------|-----------|
| Whole application | Always one at the top |
| Each route | Yes, so the nav stays usable |
| Third-party widgets (maps, editors, embeds) | Yes |
| Independent dashboard panels | Yes, one each |
| Every single small component | No, too noisy |
| Items rendered in a list (each row) | Sometimes: one bad row should not break the list |

### 4.3 Per-item boundary

```jsx
<ul>
  {items.map((item) => (
    <ErrorBoundary key={item.id} fallback={<li>Could not display this item</li>}>
      <ItemRow item={item} />
    </ErrorBoundary>
  ))}
</ul>
```

---

## 5. The react-error-boundary Library

`react-error-boundary` (by Brian Vaughn, a former React core member) is the de facto library. It provides a ready-made, tested boundary and hooks.

```bash
npm install react-error-boundary
```

### 5.1 Fallback options

```jsx
import { ErrorBoundary } from "react-error-boundary";

// 1. Static element
<ErrorBoundary fallback={<p>Something went wrong</p>}>
  <App />
</ErrorBoundary>

// 2. Render prop
<ErrorBoundary
  fallbackRender={({ error, resetErrorBoundary }) => (
    <div role="alert">
      <p>{error.message}</p>
      <button onClick={resetErrorBoundary}>Retry</button>
    </div>
  )}
>
  <App />
</ErrorBoundary>

// 3. Component
function ErrorFallback({ error, resetErrorBoundary }) {
  return (
    <div role="alert">
      <h2>Oops</h2>
      <pre style={{ color: "crimson" }}>{error.message}</pre>
      <button onClick={resetErrorBoundary}>Try again</button>
    </div>
  );
}

<ErrorBoundary FallbackComponent={ErrorFallback}>
  <App />
</ErrorBoundary>
```

Props received by fallbacks: `error` and `resetErrorBoundary`.

### 5.2 Callbacks

```jsx
<ErrorBoundary
  FallbackComponent={ErrorFallback}
  onError={(error, info) => {
    // info.componentStack
    reportError(error, info.componentStack);
  }}
  onReset={(details) => {
    // details.reason: "imperative-api" | "keys"
    // clean up state that caused the error
    queryClient.clear();
  }}
>
  <App />
</ErrorBoundary>
```

### 5.3 useErrorBoundary hook

Lets you **send** errors to the nearest boundary from places boundaries cannot see (event handlers, async code), and reset from anywhere inside.

```jsx
import { useErrorBoundary } from "react-error-boundary";

function SaveButton() {
  const { showBoundary } = useErrorBoundary();

  async function handleClick() {
    try {
      await saveData();
    } catch (error) {
      showBoundary(error); // propagates to the nearest ErrorBoundary
    }
  }

  return <button onClick={handleClick}>Save</button>;
}
```

The hook also returns `resetBoundary`.

### 5.4 withErrorBoundary HOC

```jsx
import { withErrorBoundary } from "react-error-boundary";

const SafeChart = withErrorBoundary(Chart, {
  FallbackComponent: ChartError,
  onError: logError,
});
```

### 5.5 Typing (TypeScript)

```tsx
import { ErrorBoundary, FallbackProps } from "react-error-boundary";

function Fallback({ error, resetErrorBoundary }: FallbackProps) {
  // error is `any` in v4/v5 because anything can be thrown; narrow it
  const message = error instanceof Error ? error.message : String(error);
  return (
    <div role="alert">
      <p>{message}</p>
      <button onClick={resetErrorBoundary}>Retry</button>
    </div>
  );
}
```

---

## 6. Resetting an Error Boundary

After catching an error, the boundary stays in the error state until it is reset. A reset clears the error and re-renders the children.

### 6.1 Manual reset with a button

```jsx
<ErrorBoundary
  FallbackComponent={({ error, resetErrorBoundary }) => (
    <button onClick={resetErrorBoundary}>Try again</button>
  )}
>
  <Profile id={id} />
</ErrorBoundary>
```

Make sure the cause is fixed or the retry will crash again (for example refetch data).

### 6.2 Automatic reset with resetKeys

`resetKeys` is an array. When any value changes (compared with `Object.is`), the boundary resets automatically.

```jsx
function UserPage() {
  const { userId } = useParams();
  return (
    <ErrorBoundary FallbackComponent={ErrorFallback} resetKeys={[userId]}>
      <UserProfile id={userId} />
    </ErrorBoundary>
  );
}
// Error on user 5. Navigate to user 6: boundary resets and tries to render user 6.
```

Common keys: route pathname, selected id, query string, a "retry counter".

### 6.3 Reset on navigation (class version)

```jsx
class ErrorBoundary extends Component {
  state = { error: null };

  static getDerivedStateFromError(error) { return { error }; }

  componentDidUpdate(prevProps) {
    if (this.state.error && prevProps.resetKey !== this.props.resetKey) {
      this.setState({ error: null }); // reset when key prop changes
    }
  }

  render() { return this.state.error ? this.props.fallback : this.props.children; }
}
```

Alternative trick: give the boundary a changing `key` to force a remount:

```jsx
<ErrorBoundary key={location.pathname} fallback={<Oops />}>
  <Routes />
</ErrorBoundary>
```

Remounting also drops state of all children, which is usually what you want on a route change.

### 6.4 Reset together with data libraries

```jsx
import { QueryErrorResetBoundary } from "@tanstack/react-query";

<QueryErrorResetBoundary>
  {({ reset }) => (
    <ErrorBoundary
      onReset={reset}                         // tell the query cache to clear error state
      fallbackRender={({ resetErrorBoundary }) => (
        <div>
          Failed to load.
          <button onClick={resetErrorBoundary}>Retry</button>
        </div>
      )}
    >
      <Suspense fallback={<Spinner />}>
        <Todos />
      </Suspense>
    </ErrorBoundary>
  )}
</QueryErrorResetBoundary>
```

Without resetting the query state, the next render would throw the same cached error.

### 6.5 Retry limits

```jsx
function Fallback({ error, resetErrorBoundary }) {
  const attempts = useRef(0);
  const canRetry = attempts.current < 3;
  return (
    <div role="alert">
      <p>Error: {error.message}</p>
      {canRetry ? (
        <button onClick={() => { attempts.current += 1; resetErrorBoundary(); }}>Retry</button>
      ) : (
        <a href="/">Go home</a>
      )}
    </div>
  );
}
```

(Note the fallback unmounts on reset, so for real limits keep the counter in the parent.)

---

## 7. Logging and Monitoring

An error boundary without logging hides failures from you. Always report.

### 7.1 componentDidCatch / onError

```jsx
function logError(error, info) {
  // info.componentStack: which components were on the stack
  fetch("/api/log", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      message: error.message,
      stack: error.stack,
      componentStack: info.componentStack,
      url: window.location.href,
      userAgent: navigator.userAgent,
      time: new Date().toISOString(),
    }),
    keepalive: true, // survives page unload
  }).catch(() => {});
}

<ErrorBoundary FallbackComponent={ErrorFallback} onError={logError}>
  <App />
</ErrorBoundary>
```

### 7.2 Sentry

```jsx
import * as Sentry from "@sentry/react";

Sentry.init({ dsn: "https://example@o0.ingest.sentry.io/0" });

// Option 1: Sentry's ErrorBoundary
<Sentry.ErrorBoundary fallback={<p>An error has occurred</p>} showDialog>
  <App />
</Sentry.ErrorBoundary>

// Option 2: from your own boundary
<ErrorBoundary onError={(error, info) => {
  Sentry.captureException(error, { contexts: { react: { componentStack: info.componentStack } } });
}}>
```

### 7.3 Global handlers (complement, not replacement)

```js
window.addEventListener("error", (event) => report(event.error));
window.addEventListener("unhandledrejection", (event) => report(event.reason));
```

These catch errors boundaries cannot (see next section).

### 7.4 Source maps

Production stacks are minified. Upload source maps to your monitoring tool (but do not serve them publicly if the source must stay private) so component stacks and error lines are readable.

### 7.5 What to log

- Error message and stack
- Component stack
- Route, user id (respecting privacy), app version/build id
- Relevant state or request ids

Avoid logging secrets, tokens or personal data.

---

## 8. What Error Boundaries Do Not Catch

Error boundaries catch errors thrown **during rendering, in lifecycle methods, and in constructors** of the tree below them. They do **not** catch:

| Not caught | Why | What to do |
|------------|-----|-----------|
| Event handlers (`onClick`) | They run outside React's render phase; React can still render fine | `try/catch` inside handler; `showBoundary` if you want fallback UI |
| Asynchronous code (`setTimeout`, `fetch().then`, `async/await`) | Runs after the render call stack is gone | `try/catch`, `.catch`, set error state |
| Server side rendering errors | Different pipeline | `onError`/`onShellError` in `renderToPipeableStream` |
| Errors thrown in the boundary itself | Boundary only guards its children | A parent boundary |
| Errors in `useEffect` callbacks? | Errors thrown synchronously in effects **are** caught (they run in the commit phase) but async errors inside are not | try/catch inside async effect code |
| Non-React errors (global scripts, other libraries' listeners) | Outside React | `window.onerror`, `unhandledrejection` |

### 8.1 Event handlers

```jsx
function Button() {
  function handleClick() {
    throw new Error("Boom"); // NOT caught by an error boundary
  }
  return <button onClick={handleClick}>Click</button>;
}
```

Correct approaches:

```jsx
function Button() {
  const [error, setError] = useState(null);

  function handleClick() {
    try {
      doRiskyThing();
    } catch (e) {
      setError(e);
    }
  }

  if (error) throw error; // rethrow during render: boundary catches it

  return <button onClick={handleClick}>Click</button>;
}
```

The "throw in render" trick is exactly what `useErrorBoundary().showBoundary` does.

### 8.2 Async code

```jsx
useEffect(() => {
  async function load() {
    try {
      const res = await fetch(url);
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      setData(await res.json());
    } catch (e) {
      setError(e);
    }
  }
  load();
}, [url]);

if (error) throw error;  // convert async error into render error
```

### 8.3 Promise rejections in Suspense

A rejected promise read through `use(promise)` or a Suspense data library **is** thrown during render, so a boundary catches it (see section 10).

### 8.4 Fetch failures are not exceptions

`fetch` does not reject on HTTP 404/500. Check `res.ok` and throw yourself.

---

## 9. Handling Async and Event Errors

A consistent strategy:

| Error kind | Strategy |
|------------|----------|
| Expected (validation, 404, wrong password) | Handle locally, show inline message; do not use boundaries |
| Unexpected render/data errors | Boundary with fallback and logging |
| Event handler failures needing page-level fallback | `showBoundary(error)` |
| Background async failures | Toast + logging; retry logic |
| Mutation errors | Mutation `onError`, form error state |

### 9.1 A reusable hook

```jsx
function useAsyncHandler() {
  const { showBoundary } = useErrorBoundary();
  return useCallback(
    (fn) => async (...args) => {
      try {
        return await fn(...args);
      } catch (e) {
        showBoundary(e);
      }
    },
    [showBoundary]
  );
}

function DeleteButton({ id }) {
  const wrap = useAsyncHandler();
  return <button onClick={wrap(() => api.deleteItem(id))}>Delete</button>;
}
```

### 9.2 Distinguishing error types

```jsx
class HttpError extends Error {
  constructor(status, message) {
    super(message);
    this.name = "HttpError";
    this.status = status;
  }
}

function ErrorFallback({ error, resetErrorBoundary }) {
  if (error instanceof HttpError && error.status === 404) {
    return <NotFound />;
  }
  if (error instanceof HttpError && error.status === 401) {
    return <SignInPrompt />;
  }
  return (
    <div role="alert">
      <p>Unexpected error</p>
      <button onClick={resetErrorBoundary}>Try again</button>
    </div>
  );
}
```

### 9.3 Re-throw errors you do not handle

A boundary can decide it cannot handle certain errors and throw them up:

```jsx
function RouteFallback({ error }) {
  if (!(error instanceof HttpError)) throw error; // let a higher boundary handle it
  return <p>{error.message}</p>;
}
```

---

## 10. Error Boundaries with Suspense and Data Libraries

Suspense handles **loading**; the boundary handles **failure**. The typical nesting is **ErrorBoundary outside, Suspense inside**:

```jsx
<ErrorBoundary FallbackComponent={ErrorFallback}>
  <Suspense fallback={<Spinner />}>
    <UserProfile id={id} />
  </Suspense>
</ErrorBoundary>
```

### 10.1 With use()

```jsx
function UserProfile({ promise }) {
  const user = use(promise); // rejected promise: thrown to ErrorBoundary
  return <h1>{user.name}</h1>;
}
```

### 10.2 With lazy

A failed dynamic import is also a render-time error and reaches the boundary:

```jsx
<ErrorBoundary fallback={<p>Could not load the editor</p>}>
  <Suspense fallback={<Spinner />}>
    <LazyEditor />
  </Suspense>
</ErrorBoundary>
```

### 10.3 With TanStack Query

```jsx
const { data } = useSuspenseQuery({ queryKey: ["user", id], queryFn: () => getUser(id) });
// Errors throw to the boundary. Use QueryErrorResetBoundary to retry (see section 6.4).
// Non-suspense mode: set throwOnError: true to forward errors to the boundary.
useQuery({ queryKey: ["x"], queryFn: fn, throwOnError: true });
```

### 10.4 With React 19 form actions

Errors thrown inside actions (`useActionState`, `startTransition(async ...)`) propagate to the nearest boundary. Return expected errors, throw unexpected ones.

```jsx
async function saveAction(prev, formData) {
  const res = await fetch("/api/save", { method: "POST", body: formData });
  if (res.status === 422) return { errors: await res.json() };  // expected: return
  if (!res.ok) throw new Error("Server error");                 // unexpected: boundary
  return { ok: true };
}
```

---

## 11. Error Boundaries in Frameworks and Routers

### 11.1 React Router (v6.4+ data routers, v7)

```jsx
import { createBrowserRouter, RouterProvider, useRouteError, isRouteErrorResponse } from "react-router-dom";

function RouteError() {
  const error = useRouteError();
  if (isRouteErrorResponse(error)) {
    return <h1>{error.status} {error.statusText}</h1>;
  }
  return <h1>Unexpected: {error.message}</h1>;
}

const router = createBrowserRouter([
  { path: "/", element: <Root />, errorElement: <RouteError />, children: [/* ... */] },
]);
```

`errorElement` (v7 framework mode: `ErrorBoundary` export) catches render, loader and action errors for that route and bubbles to parents if absent.

### 11.2 Next.js App Router

```jsx
// app/dashboard/error.jsx
"use client";
export default function Error({ error, reset }) {
  return (
    <div>
      <h2>Something went wrong</h2>
      <button onClick={() => reset()}>Try again</button>
    </div>
  );
}
// app/global-error.jsx wraps the root layout
```

`error.jsx` files create a boundary per route segment automatically.

### 11.3 Remix and React Router framework mode

```jsx
export function ErrorBoundary() {
  const error = useRouteError();
  return <p>{isRouteErrorResponse(error) ? error.data : "Oops"}</p>;
}
```

---

## 12. React 19 Error Reporting Options

React 19 changed how errors are reported to avoid duplicates and added root level callbacks.

```jsx
import { createRoot } from "react-dom/client";

const root = createRoot(document.getElementById("root"), {
  // errors caught by an Error Boundary
  onCaughtError(error, errorInfo) {
    console.warn("Caught", error, errorInfo.componentStack);
  },
  // errors NOT caught by any boundary
  onUncaughtError(error, errorInfo) {
    reportToService(error, errorInfo.componentStack);
  },
  // errors React recovered from automatically (e.g. hydration mismatch retried on client)
  onRecoverableError(error, errorInfo) {
    console.info("Recovered", error);
  },
});

root.render(<App />);
```

Changes in React 19:

- Uncaught errors are reported once (previously rethrown a second time).
- Caught errors are logged once with a combined message and component stack.
- The older behaviour of re-throwing caught errors to `window.onerror` is gone.
- `hydrateRoot` accepts the same options.

---

## 13. Designing Good Error UI

1. **Explain** in plain language what failed and what the user can do.
2. **Offer an action**: retry, go back, go home, contact support.
3. **Preserve the surrounding UI** (navigation, layout) with granular boundaries.
4. **Do not leak** stack traces or internal messages in production. Show details in development only:

```jsx
function ErrorFallback({ error, resetErrorBoundary }) {
  return (
    <div role="alert" className="error-card">
      <h2>We hit a snag</h2>
      <p>Please try again. If the problem continues, contact support.</p>
      {import.meta.env.DEV && <pre>{error.stack}</pre>}
      <button onClick={resetErrorBoundary}>Try again</button>
    </div>
  );
}
```

5. **Accessibility**: use `role="alert"` so screen readers announce it; move focus to the fallback heading if appropriate.
6. **Include an error id** that users can quote to support (returned by your logging service).
7. **Do not depend on contexts or state that may be the cause of the error** inside the fallback; keep the fallback simple and robust (a fallback that crashes escalates to the parent).

---

## 14. Testing Error Boundaries

```jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { ErrorBoundary } from "react-error-boundary";

function Bomb({ shouldThrow }) {
  if (shouldThrow) throw new Error("Boom");
  return <p>All good</p>;
}

test("shows fallback and recovers", async () => {
  // Silence expected console.error noise
  const spy = vi.spyOn(console, "error").mockImplementation(() => {});

  const { rerender } = render(
    <ErrorBoundary fallbackRender={({ resetErrorBoundary }) => (
      <button onClick={resetErrorBoundary}>Retry</button>
    )}>
      <Bomb shouldThrow />
    </ErrorBoundary>
  );

  expect(screen.getByRole("button", { name: /retry/i })).toBeInTheDocument();

  // fix the cause, then reset
  rerender(
    <ErrorBoundary fallbackRender={({ resetErrorBoundary }) => (
      <button onClick={resetErrorBoundary}>Retry</button>
    )}>
      <Bomb shouldThrow={false} />
    </ErrorBoundary>
  );
  await userEvent.click(screen.getByRole("button", { name: /retry/i }));
  expect(screen.getByText("All good")).toBeInTheDocument();

  spy.mockRestore();
});
```

Tips:

- Mock `console.error` to keep test output clean.
- Test `onError` is called with the error.
- Test `resetKeys` by re-rendering with a new key value.
- End to end tests (Playwright/Cypress) can simulate failed network calls to verify fallbacks.

---

## 15. Common Mistakes

1. **Expecting boundaries to catch event handler errors**: they do not. Use try/catch or `showBoundary`.
2. **Putting the boundary in the same component that throws**: it only catches errors from descendants; wrap from the parent.
3. **One boundary at the root only**: any failure replaces the whole app. Add route and widget boundaries.
4. **No logging**: a silent fallback hides production bugs.
5. **Side effects in `getDerivedStateFromError`**: it runs during render and must be pure. Log in `componentDidCatch`/`onError`.
6. **Resetting without fixing the cause**: retry loops. Pair reset with refetching, cache clearing, or `resetKeys`.
7. **Forgetting `resetKeys` on route changes**: user navigates away but still sees the error page.
8. **Fallbacks that can themselves throw** (using the failing context/data).
9. **Showing raw error messages** or stack traces to end users.
10. **Treating expected errors as exceptions**: validation errors belong in UI state, not boundaries.
11. **Not checking `res.ok`**: HTTP errors do not throw in `fetch`.
12. **Assuming SSR is covered**: server render errors need `onError`/`onShellError` handling.
13. **Wrapping Suspense outside the boundary** so errors from suspended children bubble past the boundary you intended. Put the boundary outside Suspense (or at least above the throwing component).

---

## Quick Cheat Sheet

```jsx
// Class boundary (core)
class EB extends Component {
  state = { error: null };
  static getDerivedStateFromError(error) { return { error }; }   // render phase, pure
  componentDidCatch(error, info) { log(error, info.componentStack); } // commit phase, side effects
  render() { return this.state.error ? <Fallback /> : this.props.children; }
}

// Library
<ErrorBoundary
  FallbackComponent={Fallback}            // or fallback / fallbackRender
  onError={(e, info) => log(e, info)}
  onReset={() => clearCache()}
  resetKeys={[routeOrId]}
>
  <Suspense fallback={<Spinner />}>
    <Content />
  </Suspense>
</ErrorBoundary>

// Outside render
const { showBoundary, resetBoundary } = useErrorBoundary();
try { await run(); } catch (e) { showBoundary(e); }
```

| Caught | Not caught |
|--------|-----------|
| Render errors in descendants | Event handlers |
| Lifecycle methods, constructors | Async code (timeouts, promises) |
| Errors in `use`/lazy/suspense reads | SSR errors, errors in the boundary itself |
| Synchronous effect errors | Global/non-React errors |

| Need | Tool |
|------|------|
| Reset on id/route change | `resetKeys` or `key` prop |
| Retry data | `onReset` plus query reset |
| Report errors | `onError`, Sentry, `onUncaughtError` |
| Route-level | `errorElement`, `error.jsx` |
| Root-level hooks in React 19 | `onCaughtError`, `onUncaughtError`, `onRecoverableError` |

---

## Practice Questions

1. Which two lifecycle methods turn a class component into an error boundary, and what is each used for?
2. Why can a function component not be an error boundary?
3. List four kinds of errors an error boundary does not catch.
4. How can an error thrown in an event handler be shown through the nearest boundary?
5. What does `resetKeys` do in `react-error-boundary`?
6. Why must `getDerivedStateFromError` be pure, and where should you log?
7. Where should you place an ErrorBoundary relative to Suspense, and why?
8. How do you make TanStack Query retry correctly after an error boundary reset?
9. What are `onCaughtError`, `onUncaughtError` and `onRecoverableError` in React 19?
10. What happens if the fallback UI of a boundary throws?

<details>
<summary>Answers</summary>

1. `static getDerivedStateFromError(error)` returns state so the next render shows the fallback (render phase, pure). `componentDidCatch(error, info)` runs after commit and is used for side effects such as logging, with `info.componentStack`.

2. There is no hook equivalent of those two lifecycle methods, so only classes can currently define them. Use one reusable class or the `react-error-boundary` library.

3. Event handler errors, asynchronous code (timeouts, promises, async/await), server side rendering errors, errors thrown in the boundary component itself, and non-React global errors.

4. Catch it and store it in state, then rethrow during render (`if (error) throw error`), or call `showBoundary(error)` from `useErrorBoundary` in `react-error-boundary`.

5. It is an array of values; when any of them changes between renders while the boundary is showing an error, the boundary resets automatically and re-renders its children (for example when the route or selected id changes).

6. It runs during the render phase, which React may run multiple times, pause or discard, so side effects would be repeated or leaked. Log in `componentDidCatch` or the `onError` prop, which run in the commit phase.

7. Put the ErrorBoundary outside (above) Suspense so that errors thrown (rejected promises, failed chunk loads) by suspended children are caught by it, while the Suspense inside shows the loading fallback.

8. Wrap with `QueryErrorResetBoundary` and call its `reset` function from the boundary's `onReset`, so the query cache clears the error state and refetches when the children re-render.

9. Root options (`createRoot`/`hydrateRoot`): `onCaughtError` is called for errors caught by a boundary, `onUncaughtError` for errors no boundary caught, and `onRecoverableError` for errors React recovered from automatically (such as hydration mismatches retried on the client).

10. The error is not handled by that same boundary; it propagates to the next error boundary higher in the tree (or becomes uncaught if there is none), so fallbacks should be simple and robust.

</details>
