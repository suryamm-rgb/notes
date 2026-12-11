# React Project Architecture and Best Practices

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Architecture Matters](#1-why-architecture-matters)
2. [Folder Structure: Type-Based Layout](#2-folder-structure-type-based-layout)
3. [Feature-Based Layout](#3-feature-based-layout)
4. [Imports, Aliases and Boundaries](#4-imports-aliases-and-boundaries)
5. [Component Design Principles](#5-component-design-principles)
6. [State Placement and Data Flow](#6-state-placement-and-data-flow)
7. [Environment Configuration](#7-environment-configuration)
8. [Error Handling](#8-error-handling)
9. [Accessibility](#9-accessibility)
10. [Performance Checklist](#10-performance-checklist)
11. [Tooling: Linting, Formatting, Git Hooks and CI](#11-tooling-linting-formatting-git-hooks-and-ci)
12. [Code Review Checklist](#12-code-review-checklist)
13. [Common Anti-Patterns](#13-common-anti-patterns)
14. [Learning Roadmap](#14-learning-roadmap)
15. [Quick Cheat Sheet](#quick-cheat-sheet)
16. [Practice Questions](#practice-questions)

---

## 1. Why Architecture Matters

A small app can live in a handful of files. As it grows you will face:

- Files that nobody dares to touch because everything depends on them.
- The same fetch or validation logic copied in many places.
- New teammates who cannot find where a feature lives.
- Slow builds, slow renders and slow reviews.

Architecture is the set of conventions that keeps change cheap. Good architecture is not about being clever; it has three simple goals:

1. **Findability**: you know where code lives.
2. **Isolation**: changing one feature rarely breaks another.
3. **Consistency**: similar problems are solved in similar ways.

Rule: start simple, refactor when pain appears. Do not build a layered structure for a ten-component app, and do not keep a flat structure for a hundred-component app.

---

## 2. Folder Structure: Type-Based Layout

The simplest layout groups files by what they are.

```text
src/
  components/
    Button.tsx
    Modal.tsx
    UserCard.tsx
    ProductList.tsx
  hooks/
    useDebounce.ts
    useAuth.ts
  pages/
    Home.tsx
    Profile.tsx
  services/
    api.ts
  utils/
    formatDate.ts
  context/
    AuthContext.tsx
  App.tsx
  main.tsx
```

### Strengths

- Obvious for beginners and tiny projects.
- Quick to start.

### Weaknesses

- To change one feature (for example "cart") you touch `components/`, `hooks/`, `services/`, `context/` and `pages/`.
- `components/` grows to hundreds of unrelated files.
- Hard to see which pieces belong to which feature, or delete a feature safely.

Use this only while the app is small. Move to a feature-based layout when `components/` becomes a junk drawer.

---

## 3. Feature-Based Layout

Group by business feature. Everything a feature needs lives together; shared code lives in a small shared area.

```text
src/
  app/                          # app wiring: providers, router, global styles
    App.tsx
    router.tsx
    providers.tsx
  features/
    auth/
      api/                      # server calls for this feature
        login.ts
        getSession.ts
      components/
        LoginForm.tsx
        LogoutButton.tsx
      hooks/
        useSession.ts
      types.ts
      index.ts                  # public API of the feature
    cart/
      api/
      components/
        CartDrawer.tsx
        CartItem.tsx
      store.ts                  # e.g. a Zustand store
      index.ts
    products/
      api/
      components/
      hooks/
      index.ts
  components/                   # shared UI, no business logic
    ui/
      Button.tsx
      Modal.tsx
      Input.tsx
    layout/
      Header.tsx
      Sidebar.tsx
  hooks/                        # shared hooks (useDebounce, useMediaQuery)
  lib/                          # configured libraries (axios, queryClient, env)
    env.ts
    queryClient.ts
    http.ts
  utils/                        # pure helpers (formatDate, clamp)
  types/                        # global types
  routes/ or pages/             # route components that compose features
  main.tsx
```

### The public API file

Each feature exposes only what others may use through `index.ts`. Other code imports from the feature root, never from deep internals.

```ts
// features/cart/index.ts
export { CartDrawer } from "./components/CartDrawer";
export { useCartStore } from "./store";
export type { CartItem } from "./types";
// CartItemRow and internal helpers are NOT exported: they are private
```

```tsx
// Good
import { CartDrawer } from "@/features/cart";

// Bad: reaching into another feature's internals
import { CartItemRow } from "@/features/cart/components/CartItemRow";
```

### Dependency direction

Keep imports flowing one way, otherwise you get cycles.

```text
shared (components/ui, hooks, lib, utils)
        ^
        |  features may import shared
        |
   features/*   (a feature should NOT import another feature's internals)
        ^
        |  app may import features
        |
       app / routes
```

Rules:

1. Shared code never imports from features.
2. Features do not import from the app layer.
3. Features avoid importing from each other. If two features need to talk, compose them in the app or route layer, or extract the shared part.

You can enforce this with ESLint (`eslint-plugin-boundaries`, `import/no-restricted-paths`).

### Colocation

Keep things next to where they are used.

```text
features/products/components/
  ProductCard/
    ProductCard.tsx
    ProductCard.test.tsx
    ProductCard.module.css
    index.ts
```

Move a file to shared only when a second feature genuinely needs it ("rule of three" is a good guide: extract after the third use).

### Naming conventions

| Thing | Convention | Example |
|---|---|---|
| Component file | PascalCase | `UserCard.tsx` |
| Hook | `use` prefix, camelCase | `useDebounce.ts` |
| Utility | camelCase | `formatCurrency.ts` |
| Test | same name plus `.test` | `UserCard.test.tsx` |
| Constants | UPPER_SNAKE or camelCase export | `MAX_ITEMS` |
| Types | PascalCase | `UserProfile` |
| Folders | kebab-case or camelCase (pick one) | `user-profile/` |

---

## 4. Imports, Aliases and Boundaries

### Path aliases

Avoid `../../../../components/Button`.

```json
// tsconfig.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": { "@/*": ["src/*"] }
  }
}
```

```ts
// vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import path from "node:path";

export default defineConfig({
  plugins: [react()],
  resolve: { alias: { "@": path.resolve(__dirname, "src") } },
});
```

### Barrel files: use sparingly

An `index.ts` that re-exports a whole folder is convenient for a feature's public API, but huge barrels can hurt tree-shaking and cause circular imports. Prefer barrels at feature boundaries; avoid them for big generic folders.

### Import order (enforce with a linter)

1. External packages (`react`, libraries).
2. Aliased internal imports (`@/lib/...`).
3. Relative imports (`./Button`).
4. Styles and assets last.

---

## 5. Component Design Principles

### Single responsibility

A component should do one thing. If you describe it with "and", split it.

```tsx
// Hard to reuse and test: fetching, filtering, layout and item rendering all mixed
function UsersPage() { /* 200 lines */ }

// Split by responsibility
function UsersPage() {
  const { users, isPending, error } = useUsers();     // data (hook)
  if (isPending) return <Spinner />;
  if (error) return <ErrorMessage error={error} />;
  return <UserList users={users} />;                  // presentation
}
```

### Container and presentational split

- Presentational components receive props and render UI. Easy to test and reuse.
- Container components (or hooks) own data, side effects and state.

Modern React uses custom hooks for the logic half instead of separate container components.

### Props design

```tsx
// Too many flags: confusing combinations
<Button primary large outline rounded disabled loading />

// Prefer a small set of well-named options
<Button variant="primary" size="lg" loading />
```

Guidelines:

- Keep props small (about 5 or fewer is a good sign; many props suggest the component does too much).
- Prefer composition (`children`, slots) over configuration (`headerTitle`, `headerIcon`, `headerAction`...).
- Do not pass props through many layers ("prop drilling"): use composition, context or a store.
- Do not spread unknown props blindly unless you are wrapping a native element on purpose.

### Composition over configuration

```tsx
// Configuration style: grows forever
<Card title="Hi" subtitle="x" footerButtons={[...]} icon="star" />

// Composition style: flexible
<Card>
  <Card.Header>
    <Card.Title>Hi</Card.Title>
  </Card.Header>
  <Card.Body>...</Card.Body>
  <Card.Footer><Button>OK</Button></Card.Footer>
</Card>
```

### Derive instead of store

```tsx
// Duplicated state: easy to get out of sync
const [items, setItems] = useState<Item[]>([]);
const [count, setCount] = useState(0);              // must be updated manually

// Derived value: always correct
const count = items.length;
const total = items.reduce((s, i) => s + i.price, 0);
```

### Keep render pure

Rendering must be a pure function of props, state and context: no mutations, no network calls, no `Date.now()` that changes output unpredictably, no writing to outer variables. Side effects belong in event handlers or `useEffect`.

### Keys

Use stable unique ids (database id), not the array index, for lists that can reorder, insert or delete.

---

## 6. State Placement and Data Flow

Put state in the lowest place that works, and no lower.

| Kind of state | Where it belongs | Tool |
|---|---|---|
| Local UI (open/closed, input text) | The component | `useState`, `useReducer` |
| Shared by a few siblings | Nearest common parent ("lift state up") | props |
| Needed by many distant components, changes rarely (theme, locale, auth user) | Context | `useContext` |
| Complex client state with many updates | Store | Zustand, Redux Toolkit |
| Server data (lists, details) | Server-state cache | TanStack Query, SWR, framework loaders |
| Shareable and bookmarkable (filters, tabs, page) | The URL | router search params |
| Form state | Form library or local state | React Hook Form, `useActionState` |

### Common decision flow

```text
Is it data from a server?               -> server-state library, not useState + useEffect
Should it survive refresh or be shared? -> URL or storage
Used by one component only?             -> useState
Used by a few nearby components?        -> lift up
Used app-wide?                          -> context (rarely changing) or store (frequently changing)
```

### Do not mirror server data in client state

```tsx
// Anti-pattern: copying query results into state
const { data } = useQuery({ queryKey: ["todos"], queryFn: fetchTodos });
const [todos, setTodos] = useState<Todo[]>([]);
useEffect(() => { if (data) setTodos(data); }, [data]);     // duplicate source of truth

// Use the query data directly; mutate through mutations and invalidate
```

### Split contexts

One giant context re-renders every consumer on any change. Split by concern or update frequency:

```tsx
<AuthProvider>
  <ThemeProvider>
    <CartProvider>
      <App />
    </CartProvider>
  </ThemeProvider>
</AuthProvider>
```

---

## 7. Environment Configuration

### Rules

1. Configuration that changes between environments (API URL, feature flags, keys) comes from environment variables, not from code.
2. Anything in a client bundle is public. Never put real secrets in browser-side env vars.
3. Commit an `.env.example` with names (not values); never commit `.env` files with secrets.
4. Validate env at startup so mistakes fail fast.

### Vite

```bash
# .env                  (defaults, committed if non-secret)
# .env.local            (local overrides, git-ignored)
# .env.production       (production mode defaults)
VITE_API_URL=http://localhost:4000
VITE_ENABLE_BETA=false
```

Only variables prefixed with `VITE_` are exposed to client code through `import.meta.env`.

```ts
// src/lib/env.ts
import { z } from "zod";

const schema = z.object({
  VITE_API_URL: z.string().url(),
  VITE_ENABLE_BETA: z.enum(["true", "false"]).default("false"),
});

const parsed = schema.safeParse(import.meta.env);
if (!parsed.success) {
  console.error(parsed.error.flatten().fieldErrors);
  throw new Error("Invalid environment configuration");
}

export const env = {
  apiUrl: parsed.data.VITE_API_URL,
  enableBeta: parsed.data.VITE_ENABLE_BETA === "true",
};
```

```tsx
import { env } from "@/lib/env";
fetch(`${env.apiUrl}/users`);              // typed, validated, one place to change
```

### Next.js

Server-only variables have no prefix; browser-exposed ones start with `NEXT_PUBLIC_` (see note 27).

### Feature flags

```tsx
function BetaBanner() {
  if (!env.enableBeta) return null;
  return <p>Try our beta!</p>;
}
```

For per-user or gradual rollout use a flag service (LaunchDarkly, Unleash, PostHog) rather than build-time env vars.

### Centralise the HTTP client

```ts
// src/lib/http.ts
import { env } from "./env";

export class HttpError extends Error {
  constructor(public status: number, message: string, public body?: unknown) {
    super(message);
    this.name = "HttpError";
  }
}

export async function http<T>(path: string, init: RequestInit = {}): Promise<T> {
  const res = await fetch(`${env.apiUrl}${path}`, {
    ...init,
    headers: { "Content-Type": "application/json", ...init.headers },
    credentials: "include",
  });

  if (!res.ok) {
    const body = await res.json().catch(() => undefined);
    throw new HttpError(res.status, `Request failed with ${res.status}`, body);
  }
  return res.status === 204 ? (undefined as T) : ((await res.json()) as T);
}
```

---

## 8. Error Handling

Errors come in layers; handle each in the right place.

### Layer 1: expected errors in async code

Use try/catch (or query library error states) and show a message.

```tsx
function SaveButton({ data }: { data: FormValues }) {
  const [error, setError] = useState<string | null>(null);
  const [saving, setSaving] = useState(false);

  async function handleClick() {
    setSaving(true);
    setError(null);
    try {
      await http("/save", { method: "POST", body: JSON.stringify(data) });
    } catch (err) {
      setError(err instanceof HttpError && err.status === 409
        ? "This item already exists."
        : "Could not save. Please try again.");
    } finally {
      setSaving(false);                       // always runs
    }
  }

  return (
    <>
      <button onClick={handleClick} disabled={saving}>Save</button>
      {error && <p role="alert">{error}</p>}
    </>
  );
}
```

### Layer 2: render errors with Error Boundaries

Error boundaries catch errors thrown while rendering their children. They do not catch errors in event handlers, async code or the boundary itself.

```bash
npm install react-error-boundary
```

```tsx
import { ErrorBoundary, type FallbackProps } from "react-error-boundary";

function Fallback({ error, resetErrorBoundary }: FallbackProps) {
  return (
    <div role="alert">
      <p>Something went wrong.</p>
      <button onClick={resetErrorBoundary}>Try again</button>
    </div>
  );
}

<ErrorBoundary
  FallbackComponent={Fallback}
  onError={(error, info) => reportError(error, info.componentStack)}
  resetKeys={[userId]}                          // reset automatically when this changes
>
  <Profile userId={userId} />
</ErrorBoundary>
```

Place boundaries at several levels: around the whole app (last resort), around each route, and around risky widgets (charts, third-party embeds) so one failure does not blank the page.

### Layer 3: async errors thrown during render

With Suspense-based libraries (TanStack Query `useSuspenseQuery`, `use(promise)`) rejected promises are thrown during render, so an Error Boundary catches them.

### Layer 4: global safety nets

```ts
window.addEventListener("unhandledrejection", (e) => reportError(e.reason));
window.addEventListener("error", (e) => reportError(e.error));
```

Send errors to a monitoring service (Sentry, Datadog) with release version and user id (not personal data).

### Error handling guidelines

- Differentiate user errors (validation: show next to the field), recoverable errors (retry), and bugs (log and show a generic fallback).
- Never show raw stack traces or server error messages to users.
- Always provide a way forward: retry, go back, contact support.
- Use `role="alert"` or `aria-live` for dynamic error messages so screen readers announce them.
- Do not swallow errors with empty `catch {}` blocks.

---

## 9. Accessibility

Accessibility (a11y) means everyone can use your app: keyboard users, screen reader users, people with low vision or motor impairment. It is also a legal requirement in many places and improves usability for all.

### Use semantic HTML first

```tsx
// Bad: div soup, not focusable, not announced as a button
<div onClick={save}>Save</div>

// Good: a real button gives keyboard support, focus and role for free
<button type="button" onClick={save}>Save</button>
```

| Need | Element |
|---|---|
| Action | `<button>` |
| Navigation | `<a href>` or router `<Link>` |
| Page regions | `<header>`, `<nav>`, `<main>`, `<footer>`, `<aside>` |
| Headings | `<h1>` to `<h6>` in order, one `<h1>` per page |
| Lists | `<ul>`, `<ol>` |
| Form controls | `<input>`, `<select>`, `<textarea>` with `<label>` |

### Forms

```tsx
function Field({ error }: { error?: string }) {
  const id = useId();                              // unique, SSR-safe id
  const errorId = `${id}-error`;
  return (
    <div>
      <label htmlFor={id}>Email</label>
      <input
        id={id}
        type="email"
        autoComplete="email"
        aria-invalid={!!error}
        aria-describedby={error ? errorId : undefined}
      />
      {error && <p id={errorId} role="alert">{error}</p>}
    </div>
  );
}
```

### Images and icons

```tsx
<img src={photo} alt="Team at the 2026 offsite" />   {/* meaningful */}
<img src={divider} alt="" />                          {/* decorative: empty alt */}

<button aria-label="Close dialog"><XIcon aria-hidden="true" /></button>   {/* icon-only button needs a name */}
```

### Keyboard and focus

- Everything clickable must work with Tab, Enter and Space.
- Never remove focus outlines without a visible replacement (`:focus-visible`).
- Move focus when content changes meaning: opening a modal focuses inside it, closing returns focus to the trigger.
- Trap focus inside modals (use the native `<dialog>` element or a library such as Radix, React Aria, Headless UI).
- Provide a "Skip to main content" link.

```tsx
function Modal({ open, onClose, children }: ModalProps) {
  const ref = useRef<HTMLDialogElement>(null);

  useEffect(() => {
    const dialog = ref.current;
    if (!dialog) return;
    if (open && !dialog.open) dialog.showModal();   // native focus trap and Escape handling
    if (!open && dialog.open) dialog.close();
  }, [open]);

  return <dialog ref={ref} onClose={onClose}>{children}</dialog>;
}
```

### ARIA: the last resort

The first rule of ARIA is to not use it when a native element does the job. Use it for patterns HTML lacks (tabs, comboboxes, live regions), and keep state attributes updated (`aria-expanded`, `aria-selected`, `aria-current`).

```tsx
<button aria-expanded={open} aria-controls="menu" onClick={() => setOpen(!open)}>
  Menu
</button>
<ul id="menu" hidden={!open}>...</ul>
```

### Live updates

```tsx
<div aria-live="polite">{items.length} results found</div>      {/* announced when it changes */}
```

### Colour and motion

- Text contrast of at least 4.5:1 (3:1 for large text); do not rely on colour alone to convey meaning.
- Respect `prefers-reduced-motion`.
- Support zoom to 200% and use relative units.

### Testing accessibility

1. `eslint-plugin-jsx-a11y` catches many issues at write time.
2. `@testing-library/react` queries by role (`getByRole("button", { name: /save/i })`) double as accessibility checks.
3. `jest-axe` or Playwright with `@axe-core/playwright` for automated audits.
4. Manual: navigate with only the keyboard; try a screen reader (VoiceOver, NVDA); run Lighthouse.

Automated tools catch only a portion of problems; manual checks are required.

---

## 10. Performance Checklist

Measure first. Use the React DevTools Profiler and browser Performance tab; optimise only what is measurably slow.

### Loading performance

- [ ] Route-level code splitting with `React.lazy` and `Suspense` (or framework routes).
- [ ] Lazy-load heavy components (charts, editors, maps) only when needed.
- [ ] Analyse the bundle (`vite-bundle-visualizer`, `@next/bundle-analyzer`); replace heavy libraries (for example `date-fns` instead of Moment).
- [ ] Import specific functions, not whole libraries (`import debounce from "lodash/debounce"` or `lodash-es`).
- [ ] Compress and cache assets (Brotli/gzip, immutable hashed filenames, CDN).
- [ ] Optimise images: modern formats, correct sizes, `loading="lazy"`, explicit `width`/`height`.
- [ ] Preload critical fonts, use `font-display: swap`.
- [ ] Consider SSR or static generation for content pages (note 27).

```tsx
const Reports = lazy(() => import("./routes/Reports"));

<Suspense fallback={<PageSkeleton />}>
  <Routes>
    <Route path="/reports" element={<Reports />} />
  </Routes>
</Suspense>
```

### Rendering performance

- [ ] Keep state local so updates re-render small subtrees.
- [ ] Split components so frequently changing state does not re-render large static trees.
- [ ] Stable keys for lists.
- [ ] Virtualise long lists (`@tanstack/react-virtual`, `react-window`).
- [ ] `React.memo` for expensive pure components that re-render with unchanged props.
- [ ] `useMemo` for genuinely expensive calculations; `useCallback` for callbacks passed to memoized children.
- [ ] `useTransition` / `useDeferredValue` for heavy updates driven by typing.
- [ ] Debounce expensive reactions to input (search requests).
- [ ] Avoid creating new objects/arrays in props of memoized children on every render.
- [ ] Select narrow slices from stores (`useStore((s) => s.count)`), not the whole store.
- [ ] If the React Compiler is enabled in your project, you can drop many manual `useMemo`/`useCallback` calls; keep them where they express semantic stability.

```tsx
// Move state down: only the input re-renders on typing, not the heavy list
function Page() {
  return (
    <>
      <SearchBox />          {/* owns the text state */}
      <HeavyReport />        {/* unaffected */}
    </>
  );
}
```

### Network performance

- [ ] Cache server data (TanStack Query), set sensible `staleTime`.
- [ ] Avoid request waterfalls; fetch in parallel or prefetch on hover/route.
- [ ] Paginate or infinite-scroll large lists.
- [ ] Cancel obsolete requests (AbortController, query keys do this for you).
- [ ] Use optimistic updates for snappy mutations.

### Core Web Vitals

| Metric | Target | Improve by |
|---|---|---|
| LCP (largest contentful paint) | under 2.5 s | Optimise hero image, SSR/SSG, preload critical resources |
| INP (interaction to next paint) | under 200 ms | Smaller main-thread tasks, transitions, less hydration work |
| CLS (cumulative layout shift) | under 0.1 | Reserve space for images/embeds, avoid inserting content above existing content |

### Performance anti-measures

Do not wrap everything in `memo`/`useMemo` "just in case": it adds complexity and comparison cost and often does nothing. Measure, then optimise.

---

## 11. Tooling: Linting, Formatting, Git Hooks and CI

### Baseline tools

| Tool | Purpose |
|---|---|
| TypeScript (`strict`) | Types |
| ESLint with `eslint-plugin-react-hooks` | Catches hooks rule violations and missing dependencies |
| `eslint-plugin-jsx-a11y` | Accessibility lint |
| Prettier | Automatic formatting (end style debates) |
| Vitest / Jest + Testing Library | Unit and component tests |
| Playwright / Cypress | End-to-end tests |
| Husky + lint-staged | Run checks on staged files before commit |

### package.json scripts

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "lint": "eslint . --max-warnings 0",
    "format": "prettier --write .",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "e2e": "playwright test"
  },
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{json,md,css}": ["prettier --write"]
  }
}
```

### CI pipeline outline

```yaml
# .github/workflows/ci.yml
name: CI
on: [pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - run: npm test
      - run: npm run build
```

Make the CI fail on lint warnings, type errors and failing tests. Never merge red builds.

---

## 12. Code Review Checklist

Use this when reviewing a pull request (or before opening your own).

### Correctness

- [ ] Does it do what the ticket asks, including edge cases (empty list, loading, error, very long text, slow network)?
- [ ] Are hook dependency arrays complete (lint rule passes without suppression)?
- [ ] Are effects cleaned up (subscriptions, timers, listeners, aborted fetches)?
- [ ] Are race conditions handled (ignored stale responses, disabled double submit)?
- [ ] Is state updated immutably, with functional updates when depending on the previous value?
- [ ] Are list keys stable and unique?

### Design

- [ ] Is each component focused on one responsibility, and is the file a reasonable size?
- [ ] Is state at the lowest sensible level? Is derived data computed rather than stored?
- [ ] Is server data handled by a server-state tool rather than `useEffect` + `useState`?
- [ ] Does it follow the folder and naming conventions? Does it respect feature boundaries?
- [ ] Is duplicated logic extracted into a hook or util (but not prematurely abstracted)?

### Types

- [ ] No `any` or unchecked `as` casts without a justification comment.
- [ ] Props are typed; unions model states precisely.
- [ ] API data is validated at the boundary.

### UX and accessibility

- [ ] Loading, empty and error states exist.
- [ ] Keyboard navigation works; focus is managed in dialogs.
- [ ] Interactive elements are real buttons/links; images have `alt`; inputs have labels.
- [ ] Layout works on mobile widths.

### Performance

- [ ] No large new dependency without justification; checked bundle impact.
- [ ] No unnecessary re-renders in hot paths; long lists virtualised or paginated.
- [ ] No heavy work in render.

### Security

- [ ] No secrets in client code or logs.
- [ ] No `dangerouslySetInnerHTML` with unsanitised content.
- [ ] User input validated and encoded; links with `target="_blank"` include `rel="noopener noreferrer"`.
- [ ] Authorisation is enforced on the server, not only hidden in the UI.

### Maintainability

- [ ] Tests cover behaviour (what the user sees and does), not implementation details.
- [ ] Names are clear; comments explain "why", not "what".
- [ ] No dead code, stray `console.log`, or commented-out blocks.
- [ ] The PR is small enough to review (aim for under a few hundred changed lines).

---

## 13. Common Anti-Patterns

### 1. Fetching in `useEffect` without cleanup or caching

```tsx
// Problems: race conditions, no cache, no error/loading handling, duplicate requests
useEffect(() => {
  fetch(`/api/users/${id}`).then((r) => r.json()).then(setUser);
}, [id]);
```

Use TanStack Query, SWR, or a framework data loader. If you must use an effect, add an `ignore` flag or `AbortController`.

### 2. Derived state stored in state

```tsx
const [filtered, setFiltered] = useState(items);
useEffect(() => setFiltered(items.filter(match)), [items, match]);   // extra render and sync bugs

const filtered = useMemo(() => items.filter(match), [items, match]);  // or just compute inline
```

### 3. Using `useEffect` to respond to events

```tsx
// Anti-pattern: effect reacts to a flag set by a click
useEffect(() => { if (submitted) sendData(); }, [submitted]);

// Do it in the handler
function handleSubmit() { sendData(); }
```

### 4. Mutating state

```tsx
items.push(newItem); setItems(items);         // same reference: no re-render
setItems([...items, newItem]);                // new array: correct
```

### 5. Index as key in dynamic lists

```tsx
{todos.map((t, i) => <TodoItem key={i} todo={t} />)}      // wrong after reorder/delete
{todos.map((t) => <TodoItem key={t.id} todo={t} />)}      // right
```

### 6. Components defined inside components

```tsx
function Parent() {
  function Child() { return <input />; }       // new component type each render: remounts, loses state/focus
  return <Child />;
}
```

Define components at module level.

### 7. Prop drilling through many layers

Use composition (pass elements as children), context, or a store instead of threading a prop through five components that do not use it.

### 8. One giant context or store

Everything re-renders on any change. Split by domain and update frequency, or use selectors.

### 9. Premature memoization

Wrapping everything in `memo`, `useMemo` and `useCallback` without measuring. Adds noise and bugs (stale dependencies).

### 10. Ignoring the lint rule for dependencies

```tsx
useEffect(() => { doThing(value); }, []);     // eslint-disable-line react-hooks/exhaustive-deps
```

Fix the cause (functional updates, refs, moving logic inside the effect, `useEffectEvent`) instead of silencing it.

### 11. Giant components

500-line components with mixed concerns. Extract hooks and subcomponents.

### 12. Boolean explosion

```tsx
const [isLoading, setIsLoading] = useState(false);
const [isError, setIsError] = useState(false);
const [isSuccess, setIsSuccess] = useState(false);   // impossible combinations possible
```

Use one `status` union or a reducer.

### 13. Storing secrets or tokens carelessly

Putting API secrets in client env vars, or long-lived auth tokens in `localStorage` where any XSS can read them. Prefer `httpOnly` cookies for sessions.

### 14. Business logic in components

Pricing rules, validation and formatting hidden in JSX. Move them to pure functions that can be unit tested.

### 15. Testing implementation details

Asserting on state variables or calling internal functions instead of testing what the user sees. Such tests break on every refactor.

---

## 14. Learning Roadmap

A suggested path through this series of notes, from first component to production architecture. Each step builds on the previous one.

1. **Foundations**: JavaScript fundamentals (ES6+, modules, async/await, array methods, destructuring), HTML and CSS, Git and terminal basics.
2. **React core**: JSX, components and props, conditional rendering and lists, events, `useState`, forms.
3. **Effects and refs**: `useEffect` (synchronisation, cleanup, dependency arrays), `useRef`, rules of hooks.
4. **Sharing and organising state**: `useContext`, `useReducer`, lifting state, custom hooks.
5. **Performance tools**: `useMemo`, `useCallback`, `memo`, transitions, `Suspense` and lazy loading, profiling.
6. **App structure**: error boundaries, portals, composition patterns, routing with React Router.
7. **Data and state libraries**: TanStack Query for server state, Redux Toolkit or Zustand for client state.
8. **Quality**: styling approaches, testing (unit, component, end to end), TypeScript.
9. **Frameworks and the server**: Next.js, SSR, Server Components, Server Actions, caching.
10. **Production practice**: architecture, accessibility, performance, CI, monitoring.

### Projects to practise with

| Project | Skills it forces you to learn |
|---|---|
| Todo list with filters | state, lists, forms, derived data |
| Weather or movie search app | fetching, loading/error states, debounce |
| Shopping cart | context or store, reducers, localStorage |
| Notes app with routing | router, nested routes, CRUD, forms |
| Dashboard with charts | data fetching, caching, lazy loading |
| Blog with Next.js | SSG/ISR, dynamic routes, metadata |
| Full-stack app with auth | Server Actions, validation, sessions, deployment |

### Habits that accelerate learning

- Build, break and read errors carefully; most React errors explain themselves.
- Read the official docs at react.dev, especially "You Might Not Need an Effect" and "Thinking in React".
- Read other people's code on GitHub and review pull requests.
- Add tests and TypeScript to a project early; they teach you design.
- Keep a small notes repo of patterns you reuse.
- Re-implement a simple version of a library (a tiny `useState`-based store, a mini router) to understand what it does.

---

## Quick Cheat Sheet

```text
Structure
  small app   -> type-based (components/hooks/utils)
  growing app -> feature-based (features/<name>/{api,components,hooks,index.ts}) + shared/ + app/
  imports flow: shared <- features <- app; features expose a public index.ts

Components
  one responsibility, few props, prefer composition, derive don't store, keep render pure

State placement
  local -> lift up -> context (rare changes) -> store (frequent changes)
  server data -> TanStack Query/SWR;  shareable state -> URL

Config
  env vars per environment; validate with Zod; never put secrets in client env; .env.example committed

Errors
  try/catch for async, ErrorBoundary for render errors, global handlers + monitoring, always offer a way forward

A11y
  semantic HTML, labels, alt text, keyboard + focus management, contrast, aria only when needed, test with axe + keyboard

Performance
  measure -> code split -> virtualise long lists -> keep state local -> memo only where measured -> cache network

Quality gate
  strict TS + ESLint (hooks, a11y) + Prettier + tests + CI on every PR
```

| Smell | Better |
|---|---|
| `useEffect` + `useState` for fetching | TanStack Query / framework loader |
| Effect that syncs state to state | Compute during render |
| Index keys | Stable ids |
| Component inside component | Module-level component |
| Many booleans | Status union or reducer |
| Silenced `exhaustive-deps` | Fix the dependency design |

---

## Practice Questions

1. When would you move from a type-based folder structure to a feature-based one?
2. What is the purpose of a feature's `index.ts`, and what rule does it help enforce?
3. Where should each of these live: a modal's open flag, the logged-in user, a list of products from an API, the current search filter that should be shareable?
4. Why is storing `filteredItems` in state (updated by an effect) considered an anti-pattern?
5. What errors does an Error Boundary catch, and which does it not catch?
6. Why must environment variables prefixed with `VITE_` or `NEXT_PUBLIC_` never contain secrets?
7. Name four practices that make a custom modal dialog accessible.
8. Give three techniques to reduce the initial JavaScript bundle size of a React app.
9. Why is defining a component inside another component a bug risk?
10. List five items you would check in a code review for a new data-fetching component.

<details>
<summary>Answers</summary>

1. When the `components/` and `hooks/` folders become large collections of unrelated files and a single feature change touches many folders; grouping by feature makes ownership, deletion and navigation easier.
2. It is the feature's public API: it exports only what other code may use. It helps enforce boundaries so other modules do not import a feature's internals, which reduces coupling and circular dependencies.
3. Modal flag: local `useState` in the component. Logged-in user: context or an auth store (loaded through a server-state query). Product list from an API: a server-state library such as TanStack Query. Shareable search filter: the URL search params.
4. It duplicates the source of truth, causes an extra render and can go out of sync. Compute it during render (optionally with `useMemo` if expensive) from the original items and the filter.
5. It catches errors thrown during rendering, in lifecycle methods and constructors of its child tree (including rejected promises thrown by Suspense-style libraries). It does not catch errors in event handlers, in plain async code (timeouts, unawaited promises), in server rendering, or in the boundary itself.
6. These values are inlined into the JavaScript sent to every browser, so anyone can read them. Secrets must stay on a server.
7. Use the native `<dialog>` (or a trusted library) for focus trapping and Escape handling; move focus into the dialog on open and restore it on close; give it an accessible name (`aria-labelledby`); make all controls keyboard accessible; ensure content behind is inert or hidden from assistive tech.
8. Route-level code splitting with `React.lazy`, lazy-loading heavy widgets, replacing or trimming large dependencies after bundle analysis, importing only needed functions, using Server Components or SSG where possible.
9. The inner component is a new function (new component type) on each parent render, so React unmounts and remounts it, losing state and focus and hurting performance. Define components at module level.
10. For example: loading, empty and error states exist; request is cancelled or stale responses ignored; data is cached by a query library or deduplicated; response is validated and typed; keys and dependencies are correct; no secrets or unsanitised HTML; accessible announcements for errors.

</details>
