# Next.js Testing

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [The Testing Landscape for Next.js](#1-the-testing-landscape-for-nextjs)
2. [Setting Up Vitest with React Testing Library](#2-setting-up-vitest-with-react-testing-library)
3. [Setting Up Jest with `next/jest`](#3-setting-up-jest-with-nextjest)
4. [Testing Client Components](#4-testing-client-components)
5. [Testing Hooks and Utilities](#5-testing-hooks-and-utilities)
6. [Async Server Components and Their Limits](#6-async-server-components-and-their-limits)
7. [Mocking `next/navigation`, `next/image`, and Friends](#7-mocking-nextnavigation-nextimage-and-friends)
8. [Testing Server Actions](#8-testing-server-actions)
9. [Testing Route Handlers](#9-testing-route-handlers)
10. [Testing Middleware](#10-testing-middleware)
11. [Mocking the Network with MSW](#11-mocking-the-network-with-msw)
12. [End-to-End Testing with Playwright](#12-end-to-end-testing-with-playwright)
13. [Component Tests, Accessibility, and Visual Checks](#13-component-tests-accessibility-and-visual-checks)
14. [Continuous Integration](#14-continuous-integration)
15. [Test Strategy and Best Practices](#15-test-strategy-and-best-practices)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

---

## 1. The Testing Landscape for Next.js

Next.js does not ship a test runner. You choose tools for each layer.

| Layer | What it checks | Typical tools |
|-------|----------------|---------------|
| Static analysis | Types, lint | TypeScript, ESLint |
| Unit | Pure functions, hooks, utilities | Vitest or Jest |
| Component | Rendering and interaction of Client Components | Vitest or Jest + React Testing Library |
| Integration | Route handlers, Server Actions, data layer | Vitest or Jest, MSW, test database |
| End-to-end | Real browser, real server, full flows | Playwright (or Cypress) |

### 1.1 The key constraint: async Server Components

React Testing Library and the common unit-test runners cannot render `async` Server Components today. The official guidance is:

- Unit test synchronous Server Components and Client Components.
- Cover async Server Components with end-to-end tests.
- Move logic out of components into plain async functions that you can unit test directly.

That last point shapes how you structure code: keep components thin and logic testable.

### 1.2 The testing pyramid applied here

- Many unit tests for logic in `lib/`.
- A moderate number of component tests for interactive UI.
- A small, stable set of e2e tests for critical user journeys (sign in, checkout, search).

---

## 2. Setting Up Vitest with React Testing Library

Vitest is fast, ESM-native, and has a Jest-compatible API. It is the one recommended in the Next.js docs alongside Jest.

### 2.1 Install

```bash
npm install -D vitest @vitejs/plugin-react jsdom \
  @testing-library/react @testing-library/dom @testing-library/jest-dom \
  @testing-library/user-event vite-tsconfig-paths
```

### 2.2 Configuration

```ts
// vitest.config.mts
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'
import tsconfigPaths from 'vite-tsconfig-paths'

export default defineConfig({
  plugins: [tsconfigPaths(), react()],
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./vitest.setup.ts'],
    include: ['**/*.{test,spec}.{ts,tsx}'],
    exclude: ['node_modules', 'e2e/**', '.next/**'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'lcov'],
      include: ['app/**', 'components/**', 'lib/**'],
    },
  },
})
```

The `.mts` extension avoids ESM versus CommonJS issues when `package.json` has no `"type": "module"`.

### 2.3 Setup file

```ts
// vitest.setup.ts
import '@testing-library/jest-dom/vitest'
import { afterEach } from 'vitest'
import { cleanup } from '@testing-library/react'

afterEach(() => {
  cleanup()
})
```

With `globals: true` RTL auto-cleans, but being explicit is harmless.

### 2.4 TypeScript globals

```json
// tsconfig.json (excerpt)
{
  "compilerOptions": {
    "types": ["vitest/globals", "@testing-library/jest-dom"]
  }
}
```

### 2.5 Scripts

```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run",
    "test:coverage": "vitest run --coverage"
  }
}
```

### 2.6 First test

```tsx
// components/greeting.tsx
export function Greeting({ name }: { name: string }) {
  return <h1>Hello, {name}!</h1>
}
```

```tsx
// components/greeting.test.tsx
import { render, screen } from '@testing-library/react'
import { describe, it, expect } from 'vitest'
import { Greeting } from './greeting'

describe('Greeting', () => {
  it('renders the name', () => {
    render(<Greeting name="Ada" />)
    expect(screen.getByRole('heading', { name: 'Hello, Ada!' })).toBeInTheDocument()
  })
})
```

### 2.7 Environment variables in tests

Vitest does not load `.env` files the way Next does. Load them if needed:

```ts
// vitest.setup.ts
import { loadEnvConfig } from '@next/env'

loadEnvConfig(process.cwd())
```

Or set values in `test.env` in the config. Never point tests at real production credentials.

---

## 3. Setting Up Jest with `next/jest`

Jest is still very common. `next/jest` wires up SWC transforms, CSS and image mocks, `.env` loading, and ignores `node_modules` and `.next`.

### 3.1 Install

```bash
npm install -D jest jest-environment-jsdom @testing-library/react @testing-library/dom \
  @testing-library/jest-dom @testing-library/user-event @types/jest ts-node
```

### 3.2 Configuration

```ts
// jest.config.ts
import type { Config } from 'jest'
import nextJest from 'next/jest.js'

const createJestConfig = nextJest({ dir: './' })

const config: Config = {
  coverageProvider: 'v8',
  testEnvironment: 'jsdom',
  setupFilesAfterEnv: ['<rootDir>/jest.setup.ts'],
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/$1',
  },
  testPathIgnorePatterns: ['<rootDir>/e2e/', '<rootDir>/.next/'],
}

export default createJestConfig(config)
```

```ts
// jest.setup.ts
import '@testing-library/jest-dom'
```

### 3.3 Scripts

```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:ci": "jest --ci --coverage"
  }
}
```

### 3.4 Vitest or Jest?

| Question | Vitest | Jest |
|----------|--------|------|
| Speed | Faster, esbuild/Vite based | Slower startup |
| Config | Small, shares Vite plugins | `next/jest` handles Next specifics |
| Ecosystem | Growing quickly | Largest |
| Mocking API | `vi.fn`, `vi.mock` | `jest.fn`, `jest.mock` |
| ESM | Native | Needs configuration |

Both work. The rest of this note uses Vitest syntax; swap `vi` for `jest` if you use Jest.

---

## 4. Testing Client Components

### 4.1 Query by role, not by implementation

React Testing Library encourages testing like a user. Preferred queries, in order: `getByRole`, `getByLabelText`, `getByPlaceholderText`, `getByText`, then `getByTestId` as a last resort.

### 4.2 A counter

```tsx
// components/counter.tsx
'use client'

import { useState } from 'react'

export function Counter({ initial = 0 }: { initial?: number }) {
  const [count, setCount] = useState(initial)
  return (
    <div>
      <p aria-live="polite">Count: {count}</p>
      <button onClick={() => setCount((c) => c + 1)}>Increment</button>
      <button onClick={() => setCount((c) => c - 1)}>Decrement</button>
    </div>
  )
}
```

```tsx
// components/counter.test.tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, it, expect } from 'vitest'
import { Counter } from './counter'

describe('Counter', () => {
  it('starts at the initial value', () => {
    render(<Counter initial={5} />)
    expect(screen.getByText('Count: 5')).toBeInTheDocument()
  })

  it('increments and decrements', async () => {
    const user = userEvent.setup()
    render(<Counter />)

    await user.click(screen.getByRole('button', { name: 'Increment' }))
    await user.click(screen.getByRole('button', { name: 'Increment' }))
    expect(screen.getByText('Count: 2')).toBeInTheDocument()

    await user.click(screen.getByRole('button', { name: 'Decrement' }))
    expect(screen.getByText('Count: 1')).toBeInTheDocument()
  })
})
```

### 4.3 Forms

```tsx
// components/login-form.tsx
'use client'

import { useState } from 'react'

type Props = { onSubmit: (data: { email: string; password: string }) => Promise<void> }

export function LoginForm({ onSubmit }: Props) {
  const [error, setError] = useState<string | null>(null)
  const [pending, setPending] = useState(false)

  async function handle(e: React.FormEvent<HTMLFormElement>) {
    e.preventDefault()
    const form = new FormData(e.currentTarget)
    setPending(true)
    setError(null)
    try {
      await onSubmit({
        email: String(form.get('email')),
        password: String(form.get('password')),
      })
    } catch {
      setError('Invalid credentials')
    } finally {
      setPending(false)
    }
  }

  return (
    <form onSubmit={handle}>
      <label>
        Email
        <input name="email" type="email" required />
      </label>
      <label>
        Password
        <input name="password" type="password" required />
      </label>
      <button disabled={pending}>Sign in</button>
      {error && <p role="alert">{error}</p>}
    </form>
  )
}
```

```tsx
// components/login-form.test.tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, it, expect, vi } from 'vitest'
import { LoginForm } from './login-form'

describe('LoginForm', () => {
  it('submits entered values', async () => {
    const onSubmit = vi.fn().mockResolvedValue(undefined)
    const user = userEvent.setup()
    render(<LoginForm onSubmit={onSubmit} />)

    await user.type(screen.getByLabelText('Email'), 'ada@example.com')
    await user.type(screen.getByLabelText('Password'), 'secret123')
    await user.click(screen.getByRole('button', { name: 'Sign in' }))

    expect(onSubmit).toHaveBeenCalledWith({ email: 'ada@example.com', password: 'secret123' })
  })

  it('shows an error when submit fails', async () => {
    const onSubmit = vi.fn().mockRejectedValue(new Error('bad'))
    const user = userEvent.setup()
    render(<LoginForm onSubmit={onSubmit} />)

    await user.type(screen.getByLabelText('Email'), 'ada@example.com')
    await user.type(screen.getByLabelText('Password'), 'x')
    await user.click(screen.getByRole('button', { name: 'Sign in' }))

    expect(await screen.findByRole('alert')).toHaveTextContent('Invalid credentials')
  })
})
```

Notice that `findBy*` waits for async updates; `getBy*` is immediate; `queryBy*` returns null for asserting absence.

### 4.3.1 Prefer injecting dependencies

Passing `onSubmit` as a prop (instead of importing a Server Action directly inside) makes the component trivial to test. Wire the real action at the page level.

### 4.4 Testing with React 19 form hooks

Components that use `useActionState`, `useFormStatus`, or `useOptimistic` can be rendered normally; pass a fake action:

```tsx
'use client'

import { useActionState } from 'react'

type State = { message: string }

export function Subscribe({ action }: { action: (prev: State, fd: FormData) => Promise<State> }) {
  const [state, formAction, pending] = useActionState(action, { message: '' })
  return (
    <form action={formAction}>
      <input name="email" type="email" aria-label="Email" />
      <button disabled={pending}>Subscribe</button>
      <p>{state.message}</p>
    </form>
  )
}
```

```tsx
it('shows the action result', async () => {
  const action = vi.fn().mockResolvedValue({ message: 'Subscribed!' })
  const user = userEvent.setup()
  render(<Subscribe action={action} />)

  await user.type(screen.getByLabelText('Email'), 'a@b.co')
  await user.click(screen.getByRole('button', { name: 'Subscribe' }))

  expect(await screen.findByText('Subscribed!')).toBeInTheDocument()
})
```

### 4.5 Fake timers

```tsx
import { vi, beforeEach, afterEach } from 'vitest'

beforeEach(() => vi.useFakeTimers())
afterEach(() => vi.useRealTimers())

it('debounces search', async () => {
  const user = userEvent.setup({ advanceTimers: vi.advanceTimersByTime })
  // ...
})
```

### 4.6 Providers

If components need context, create a custom render helper:

```tsx
// test-utils.tsx
import { render, type RenderOptions } from '@testing-library/react'
import { ThemeProvider } from '@/components/theme-provider'

function Providers({ children }: { children: React.ReactNode }) {
  return <ThemeProvider>{children}</ThemeProvider>
}

export function renderWithProviders(ui: React.ReactElement, options?: Omit<RenderOptions, 'wrapper'>) {
  return render(ui, { wrapper: Providers, ...options })
}
```

---

## 5. Testing Hooks and Utilities

### 5.1 Pure functions

```ts
// lib/price.ts
export function formatPrice(cents: number, currency = 'USD', locale = 'en-US') {
  return new Intl.NumberFormat(locale, { style: 'currency', currency }).format(cents / 100)
}
```

```ts
// lib/price.test.ts
import { describe, it, expect } from 'vitest'
import { formatPrice } from './price'

describe('formatPrice', () => {
  it('formats cents', () => {
    expect(formatPrice(1999)).toBe('$19.99')
  })
  it('supports other locales', () => {
    expect(formatPrice(1999, 'EUR', 'de-DE')).toContain('19,99')
  })
})
```

### 5.2 Custom hooks with `renderHook`

```ts
// hooks/use-toggle.ts
import { useState, useCallback } from 'react'

export function useToggle(initial = false) {
  const [on, setOn] = useState(initial)
  const toggle = useCallback(() => setOn((v) => !v), [])
  return { on, toggle }
}
```

```ts
// hooks/use-toggle.test.ts
import { renderHook, act } from '@testing-library/react'
import { it, expect } from 'vitest'
import { useToggle } from './use-toggle'

it('toggles', () => {
  const { result } = renderHook(() => useToggle())
  expect(result.current.on).toBe(false)
  act(() => result.current.toggle())
  expect(result.current.on).toBe(true)
})
```

### 5.3 Extract logic from components

The more logic lives in plain functions, the less you need to render. This is especially valuable in Next.js because many components are async Server Components that are awkward to unit test.

```ts
// lib/posts.ts
import 'server-only'

export async function getPublishedPosts(db: Db) {
  const rows = await db.post.findMany({ where: { published: true } })
  return rows.map((r) => ({ id: r.id, title: r.title, date: r.createdAt.toISOString() }))
}
```

Pass `db` in (dependency injection) and test with a fake. With `server-only` imports, tests need an alias:

```ts
// vitest.config.mts (excerpt)
resolve: {
  alias: { 'server-only': new URL('./test/server-only-stub.ts', import.meta.url).pathname },
}
```

```ts
// test/server-only-stub.ts
export {}
```

---

## 6. Async Server Components and Their Limits

### 6.1 The problem

```tsx
// app/users/page.tsx
export default async function UsersPage() {
  const users = await getUsers()
  return (
    <ul>
      {users.map((u) => <li key={u.id}>{u.name}</li>)}
    </ul>
  )
}
```

Trying `render(<UsersPage />)` in a jsdom test fails, because the React DOM renderer used by RTL does not support components returning promises as the Server Components runtime does.

### 6.2 Strategy A: test the logic and the view separately

```tsx
// app/users/user-list.tsx  (synchronous, easily tested)
export function UserList({ users }: { users: { id: string; name: string }[] }) {
  if (users.length === 0) return <p>No users yet.</p>
  return (
    <ul>
      {users.map((u) => <li key={u.id}>{u.name}</li>)}
    </ul>
  )
}
```

```tsx
// app/users/page.tsx
import { UserList } from './user-list'
import { getUsers } from '@/lib/users'

export default async function UsersPage() {
  const users = await getUsers()
  return <UserList users={users} />
}
```

Now `UserList` is a pure presentational component and `getUsers` is a plain async function. Both are unit testable. The page is a thin glue layer.

### 6.3 Strategy B: call the async component as a function

A workaround you will see in the wild: call the component, await the result, and render the returned element.

```tsx
import { render, screen } from '@testing-library/react'
import { vi, it, expect } from 'vitest'
import UsersPage from './page'

vi.mock('@/lib/users', () => ({
  getUsers: vi.fn().mockResolvedValue([{ id: '1', name: 'Ada' }]),
}))

it('renders users', async () => {
  const ui = await UsersPage()
  render(ui)
  expect(screen.getByText('Ada')).toBeInTheDocument()
})
```

This works for simple pages with only synchronous children. It fails when the tree contains nested async components, `Suspense` streaming behaviour, or `cookies()` and `headers()` calls that require a request context. Treat it as a convenience, not a guarantee.

### 6.4 Strategy C: test async components end to end

Use Playwright (section 12) to verify the real behavior with real streaming, caching, and request APIs. This is the officially recommended approach for async Server Components.

### 6.5 Mocking request APIs

If you do call a component or function that uses `cookies()` or `headers()`, mock `next/headers`:

```ts
import { vi } from 'vitest'

vi.mock('next/headers', () => ({
  cookies: vi.fn().mockResolvedValue({
    get: (name: string) => (name === 'session' ? { name, value: 'abc' } : undefined),
  }),
  headers: vi.fn().mockResolvedValue(new Headers({ 'x-forwarded-for': '1.2.3.4' })),
}))
```

In Next.js 15 these APIs are async, so return promises.

### 6.6 What to cover where

| Thing | Unit/RTL | Playwright |
|-------|----------|-----------|
| Presentational view of data | Yes | Smoke |
| Data function with fake DB | Yes | No |
| Async page wiring, Suspense, caching | Limited | Yes |
| `loading.tsx`, `error.tsx`, `not-found.tsx` | Component tests for the fallback UI | Yes for behavior |

---

## 7. Mocking `next/navigation`, `next/image`, and Friends

### 7.1 `next/navigation` hooks

`useRouter`, `usePathname`, `useSearchParams`, `useParams`, and `redirect` depend on a router context that does not exist in unit tests.

```tsx
// components/search-box.tsx
'use client'

import { useRouter, useSearchParams, usePathname } from 'next/navigation'
import { useState } from 'react'

export function SearchBox() {
  const router = useRouter()
  const pathname = usePathname()
  const params = useSearchParams()
  const [q, setQ] = useState(params.get('q') ?? '')

  return (
    <form
      onSubmit={(e) => {
        e.preventDefault()
        const next = new URLSearchParams(params.toString())
        next.set('q', q)
        router.push(`${pathname}?${next.toString()}`)
      }}
    >
      <input aria-label="Search" value={q} onChange={(e) => setQ(e.target.value)} />
      <button>Go</button>
    </form>
  )
}
```

```tsx
// components/search-box.test.tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { vi, it, expect, beforeEach } from 'vitest'
import { SearchBox } from './search-box'

const push = vi.fn()

vi.mock('next/navigation', () => ({
  useRouter: () => ({ push, replace: vi.fn(), refresh: vi.fn(), back: vi.fn(), prefetch: vi.fn() }),
  usePathname: () => '/products',
  useSearchParams: () => new URLSearchParams('q=shoes'),
}))

beforeEach(() => push.mockClear())

it('pushes the new query to the router', async () => {
  const user = userEvent.setup()
  render(<SearchBox />)
  const input = screen.getByLabelText('Search')
  await user.clear(input)
  await user.type(input, 'boots')
  await user.click(screen.getByRole('button', { name: 'Go' }))
  expect(push).toHaveBeenCalledWith('/products?q=boots')
})
```

### 7.2 A reusable mock

```ts
// test/mocks/navigation.ts
import { vi } from 'vitest'

export const routerMock = {
  push: vi.fn(),
  replace: vi.fn(),
  refresh: vi.fn(),
  back: vi.fn(),
  forward: vi.fn(),
  prefetch: vi.fn(),
}

export function mockNavigation(opts: { pathname?: string; search?: string; params?: Record<string, string> } = {}) {
  vi.doMock('next/navigation', () => ({
    useRouter: () => routerMock,
    usePathname: () => opts.pathname ?? '/',
    useSearchParams: () => new URLSearchParams(opts.search ?? ''),
    useParams: () => opts.params ?? {},
    redirect: vi.fn(),
    notFound: vi.fn(),
  }))
}
```

### 7.3 `redirect` and `notFound` throw

In real Next.js, `redirect()` and `notFound()` work by throwing special errors. In tests, mock them to record the call, or assert on the thrown error when testing Server Actions:

```ts
import { redirect } from 'next/navigation'

vi.mock('next/navigation', () => ({
  redirect: vi.fn(() => {
    throw new Error('NEXT_REDIRECT')
  }),
}))

it('redirects after creating', async () => {
  await expect(createPost(formData)).rejects.toThrow('NEXT_REDIRECT')
  expect(redirect).toHaveBeenCalledWith('/posts/1')
})
```

### 7.4 `next/image` and `next/link`

With `next/jest`, image imports are stubbed automatically. `next/image` renders an `<img>` in jsdom and generally works. For `next/link`, it renders an `<a>`; assert on `href`:

```tsx
render(<Link href="/about">About</Link>)
expect(screen.getByRole('link', { name: 'About' })).toHaveAttribute('href', '/about')
```

If `next/image` complains about remote hosts in tests, use `unoptimized` or mock it:

```tsx
vi.mock('next/image', () => ({
  default: (props: React.ImgHTMLAttributes<HTMLImageElement>) => <img {...props} />,
}))
```

### 7.5 `next/headers`, `next/cache`

```ts
vi.mock('next/cache', () => ({
  revalidatePath: vi.fn(),
  revalidateTag: vi.fn(),
  unstable_cache: (fn: unknown) => fn,
}))
```

### 7.6 Mocking modules in Vitest: gotchas

- `vi.mock` is hoisted above imports; do not reference variables declared later unless wrapped with `vi.hoisted`.
- Use `vi.hoisted` for shared mock objects:

```ts
const { push } = vi.hoisted(() => ({ push: vi.fn() }))
vi.mock('next/navigation', () => ({ useRouter: () => ({ push }) }))
```

---

## 8. Testing Server Actions

A Server Action is an async function. Test it like any other function, mocking the boundaries.

```ts
// app/posts/actions.ts
'use server'

import { revalidatePath } from 'next/cache'
import { redirect } from 'next/navigation'
import { z } from 'zod'
import { db } from '@/lib/db'
import { getSession } from '@/lib/session'

const schema = z.object({ title: z.string().min(3), body: z.string().min(1) })

export async function createPost(_prev: unknown, formData: FormData) {
  const session = await getSession()
  if (!session) return { error: 'Unauthorized' }

  const parsed = schema.safeParse(Object.fromEntries(formData))
  if (!parsed.success) return { error: parsed.error.flatten().fieldErrors }

  const post = await db.post.create({ data: { ...parsed.data, authorId: session.userId } })
  revalidatePath('/posts')
  redirect(`/posts/${post.id}`)
}
```

```ts
// app/posts/actions.test.ts
import { vi, describe, it, expect, beforeEach } from 'vitest'

vi.mock('@/lib/db', () => ({ db: { post: { create: vi.fn() } } }))
vi.mock('@/lib/session', () => ({ getSession: vi.fn() }))
vi.mock('next/cache', () => ({ revalidatePath: vi.fn() }))
vi.mock('next/navigation', () => ({
  redirect: vi.fn(() => {
    throw new Error('NEXT_REDIRECT')
  }),
}))

import { db } from '@/lib/db'
import { getSession } from '@/lib/session'
import { revalidatePath } from 'next/cache'
import { createPost } from './actions'

function fd(values: Record<string, string>) {
  const f = new FormData()
  for (const [k, v] of Object.entries(values)) f.set(k, v)
  return f
}

describe('createPost', () => {
  beforeEach(() => vi.clearAllMocks())

  it('rejects anonymous users', async () => {
    vi.mocked(getSession).mockResolvedValue(null)
    const result = await createPost(null, fd({ title: 'Hello', body: 'World' }))
    expect(result).toEqual({ error: 'Unauthorized' })
    expect(db.post.create).not.toHaveBeenCalled()
  })

  it('validates input', async () => {
    vi.mocked(getSession).mockResolvedValue({ userId: 'u1' })
    const result = await createPost(null, fd({ title: 'Hi', body: '' }))
    expect(result).toHaveProperty('error')
  })

  it('creates, revalidates, redirects', async () => {
    vi.mocked(getSession).mockResolvedValue({ userId: 'u1' })
    vi.mocked(db.post.create).mockResolvedValue({ id: 'p1' } as never)

    await expect(createPost(null, fd({ title: 'Hello', body: 'World' }))).rejects.toThrow('NEXT_REDIRECT')

    expect(db.post.create).toHaveBeenCalledWith({
      data: { title: 'Hello', body: 'World', authorId: 'u1' },
    })
    expect(revalidatePath).toHaveBeenCalledWith('/posts')
  })
})
```

Tip: if mocking gets heavy, split the action into a thin wrapper and a pure `createPostCore(input, deps)` that you test directly.

---

## 9. Testing Route Handlers

Route Handlers use the Web `Request` and `Response` APIs, which Node 18+ provides, so you can call them as plain functions without starting Next.

### 9.1 A handler

```ts
// app/api/todos/route.ts
import { NextResponse } from 'next/server'
import { z } from 'zod'
import { todos } from '@/lib/todos'

const createSchema = z.object({ title: z.string().min(1) })

export async function GET() {
  return NextResponse.json(await todos.list())
}

export async function POST(request: Request) {
  const body = await request.json().catch(() => null)
  const parsed = createSchema.safeParse(body)
  if (!parsed.success) {
    return NextResponse.json({ error: 'Invalid body' }, { status: 400 })
  }
  const todo = await todos.create(parsed.data.title)
  return NextResponse.json(todo, { status: 201 })
}
```

### 9.2 Testing it

```ts
// app/api/todos/route.test.ts
// @vitest-environment node
import { vi, describe, it, expect, beforeEach } from 'vitest'

vi.mock('@/lib/todos', () => ({
  todos: { list: vi.fn(), create: vi.fn() },
}))

import { todos } from '@/lib/todos'
import { GET, POST } from './route'

describe('/api/todos', () => {
  beforeEach(() => vi.clearAllMocks())

  it('GET returns the list', async () => {
    vi.mocked(todos.list).mockResolvedValue([{ id: '1', title: 'Write tests' }])
    const res = await GET()
    expect(res.status).toBe(200)
    expect(await res.json()).toEqual([{ id: '1', title: 'Write tests' }])
  })

  it('POST creates a todo', async () => {
    vi.mocked(todos.create).mockResolvedValue({ id: '2', title: 'Ship' })
    const req = new Request('http://localhost/api/todos', {
      method: 'POST',
      headers: { 'content-type': 'application/json' },
      body: JSON.stringify({ title: 'Ship' }),
    })
    const res = await POST(req)
    expect(res.status).toBe(201)
    expect(await res.json()).toEqual({ id: '2', title: 'Ship' })
  })

  it('POST rejects bad input', async () => {
    const req = new Request('http://localhost/api/todos', {
      method: 'POST',
      body: JSON.stringify({ title: '' }),
    })
    const res = await POST(req)
    expect(res.status).toBe(400)
  })
})
```

The `// @vitest-environment node` comment switches this file from jsdom to Node, which is right for server code.

### 9.3 Dynamic segments

In Next.js 15 `params` is a promise:

```ts
// app/api/todos/[id]/route.ts
export async function GET(_req: Request, { params }: { params: Promise<{ id: string }> }) {
  const { id } = await params
  const todo = await todos.get(id)
  if (!todo) return Response.json({ error: 'Not found' }, { status: 404 })
  return Response.json(todo)
}
```

```ts
const res = await GET(new Request('http://localhost/api/todos/1'), {
  params: Promise.resolve({ id: '1' }),
})
```

### 9.4 `NextRequest` features

When a handler uses `request.nextUrl` or `request.cookies`, construct a `NextRequest`:

```ts
import { NextRequest } from 'next/server'

const req = new NextRequest('http://localhost/api/search?q=shoes', {
  headers: { cookie: 'theme=dark' },
})
```

### 9.5 Integration-style testing with a real server

For black-box API tests, start the app and use `fetch` or Playwright's `request` fixture (section 12.6). This tests routing, middleware, and caching that direct function calls skip.

### 9.6 Libraries

`next-test-api-route-handler` runs handlers in a faithful simulated environment if you want more realism than direct calls. Check its compatibility with your Next.js version before adopting.

---

## 10. Testing Middleware

```ts
// middleware.ts
import { NextResponse, type NextRequest } from 'next/server'

export function middleware(request: NextRequest) {
  const token = request.cookies.get('session')?.value
  if (!token && request.nextUrl.pathname.startsWith('/dashboard')) {
    const url = new URL('/login', request.url)
    url.searchParams.set('from', request.nextUrl.pathname)
    return NextResponse.redirect(url)
  }
  return NextResponse.next()
}

export const config = { matcher: ['/dashboard/:path*'] }
```

```ts
// middleware.test.ts
// @vitest-environment node
import { NextRequest } from 'next/server'
import { it, expect } from 'vitest'
import { middleware } from './middleware'

it('redirects anonymous users to login', () => {
  const req = new NextRequest('http://localhost/dashboard/settings')
  const res = middleware(req)
  expect(res.status).toBe(307)
  expect(res.headers.get('location')).toBe('http://localhost/login?from=%2Fdashboard%2Fsettings')
})

it('lets signed-in users through', () => {
  const req = new NextRequest('http://localhost/dashboard', {
    headers: { cookie: 'session=abc' },
  })
  const res = middleware(req)
  expect(res.headers.get('x-middleware-next')).toBe('1')
})
```

The `matcher` config is not exercised by calling the function; verify matcher behavior in e2e tests or with `unstable_doesMiddlewareMatch` from `next/experimental/testing/server`.

```ts
import { unstable_doesMiddlewareMatch } from 'next/experimental/testing/server'
import { config } from './middleware'

expect(unstable_doesMiddlewareMatch({ config, nextConfig: {}, url: '/dashboard/a' })).toBe(true)
expect(unstable_doesMiddlewareMatch({ config, nextConfig: {}, url: '/about' })).toBe(false)
```

---

## 11. Mocking the Network with MSW

Mock Service Worker intercepts HTTP at the network layer, so your code uses real `fetch` calls without knowing it is mocked. One set of handlers can serve unit tests, component tests, and local development.

### 11.1 Install and define handlers

```bash
npm install -D msw
```

```ts
// test/msw/handlers.ts
import { http, HttpResponse } from 'msw'

export const handlers = [
  http.get('https://api.example.com/users', () =>
    HttpResponse.json([
      { id: '1', name: 'Ada' },
      { id: '2', name: 'Linus' },
    ])
  ),
  http.post('https://api.example.com/users', async ({ request }) => {
    const body = (await request.json()) as { name: string }
    return HttpResponse.json({ id: '3', name: body.name }, { status: 201 })
  }),
]
```

### 11.2 Node server for tests

```ts
// test/msw/server.ts
import { setupServer } from 'msw/node'
import { handlers } from './handlers'

export const server = setupServer(...handlers)
```

```ts
// vitest.setup.ts (additions)
import { beforeAll, afterEach, afterAll } from 'vitest'
import { server } from './test/msw/server'

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }))
afterEach(() => server.resetHandlers())
afterAll(() => server.close())
```

`onUnhandledRequest: 'error'` fails the test when code calls a URL you did not mock, which catches accidental real network calls.

### 11.3 Per-test overrides

```ts
import { http, HttpResponse } from 'msw'
import { server } from '@/test/msw/server'

it('handles API failure', async () => {
  server.use(
    http.get('https://api.example.com/users', () => HttpResponse.json({ message: 'boom' }, { status: 500 }))
  )
  await expect(getUsers()).rejects.toThrow()
})
```

### 11.4 Using MSW with the data layer

```ts
// lib/users.ts
export async function getUsers() {
  const res = await fetch('https://api.example.com/users')
  if (!res.ok) throw new Error('Failed to fetch users')
  return (await res.json()) as { id: string; name: string }[]
}
```

```ts
it('returns users', async () => {
  const users = await getUsers()
  expect(users).toHaveLength(2)
})
```

### 11.5 MSW in Playwright e2e

Server-side `fetch` calls happen inside the Next server process, which a browser-level mock cannot see. Options:

- Run your app against a mock API server (a small Express or MSW standalone server) and set `API_URL` to it in the e2e run.
- Use Next.js experimental test mode with `next/experimental/testmode/playwright/msw` (see the Next.js testing docs; it is experimental) to intercept server-side requests per test.
- Use a seeded test database instead of mocks for the highest fidelity.

Browser-initiated requests can be mocked with Playwright's own `page.route`.

---

## 12. End-to-End Testing with Playwright

Playwright drives real browsers (Chromium, Firefox, WebKit) against your running app. This is the right tool for async Server Components, routing, auth flows, and anything involving the whole stack.

### 12.1 Setup

```bash
npm init playwright@latest
```

Or manually:

```bash
npm install -D @playwright/test
npx playwright install --with-deps chromium
```

### 12.2 Configuration

```ts
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test'

const PORT = process.env.PORT ?? 3000
const baseURL = `http://localhost:${PORT}`

export default defineConfig({
  testDir: './e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 2 : undefined,
  reporter: process.env.CI ? [['github'], ['html', { open: 'never' }]] : 'list',
  use: {
    baseURL,
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'mobile', use: { ...devices['Pixel 7'] } },
  ],
  webServer: {
    command: process.env.CI ? 'npm run build && npm run start' : 'npm run dev',
    url: baseURL,
    reuseExistingServer: !process.env.CI,
    timeout: 180_000,
  },
})
```

Run against a production build in CI. Dev mode compiles on demand and behaves differently for caching and prefetching.

### 12.3 A first test

```ts
// e2e/home.spec.ts
import { test, expect } from '@playwright/test'

test('home page has a heading and navigates to about', async ({ page }) => {
  await page.goto('/')
  await expect(page.getByRole('heading', { level: 1 })).toBeVisible()

  await page.getByRole('link', { name: 'About' }).click()
  await expect(page).toHaveURL('/about')
  await expect(page).toHaveTitle(/About/)
})
```

### 12.4 Async Server Component coverage

```ts
// e2e/users.spec.ts
import { test, expect } from '@playwright/test'

test('users page renders server-fetched data', async ({ page }) => {
  await page.goto('/users')
  await expect(page.getByRole('listitem')).toHaveCount(2)
  await expect(page.getByText('Ada')).toBeVisible()
})

test('shows loading UI then content for streamed section', async ({ page }) => {
  await page.goto('/dashboard')
  await expect(page.getByText('Loading orders...')).toBeVisible()
  await expect(page.getByRole('table')).toBeVisible()
})
```

### 12.5 Authentication reuse

Log in once and reuse the saved state to keep tests fast.

```ts
// e2e/auth.setup.ts
import { test as setup, expect } from '@playwright/test'

const authFile = 'e2e/.auth/user.json'

setup('authenticate', async ({ page }) => {
  await page.goto('/login')
  await page.getByLabel('Email').fill(process.env.E2E_USER_EMAIL!)
  await page.getByLabel('Password').fill(process.env.E2E_USER_PASSWORD!)
  await page.getByRole('button', { name: 'Sign in' }).click()
  await expect(page).toHaveURL('/dashboard')
  await page.context().storageState({ path: authFile })
})
```

```ts
// playwright.config.ts (projects excerpt)
projects: [
  { name: 'setup', testMatch: /.*\.setup\.ts/ },
  {
    name: 'chromium',
    use: { ...devices['Desktop Chrome'], storageState: 'e2e/.auth/user.json' },
    dependencies: ['setup'],
  },
],
```

Add `e2e/.auth/` to `.gitignore`. Use a dedicated test account in a test environment; never real user credentials.

### 12.6 API testing with the `request` fixture

```ts
import { test, expect } from '@playwright/test'

test('POST /api/todos validates input', async ({ request }) => {
  const bad = await request.post('/api/todos', { data: { title: '' } })
  expect(bad.status()).toBe(400)

  const ok = await request.post('/api/todos', { data: { title: 'Write e2e' } })
  expect(ok.status()).toBe(201)
  expect(await ok.json()).toMatchObject({ title: 'Write e2e' })
})
```

### 12.7 Mocking browser requests

```ts
test('shows error state when API fails', async ({ page }) => {
  await page.route('**/api/recommendations', (route) =>
    route.fulfill({ status: 500, body: 'nope' })
  )
  await page.goto('/')
  await expect(page.getByText('Could not load recommendations')).toBeVisible()
})
```

### 12.8 Stability tips

- Use web-first assertions (`await expect(locator).toBeVisible()`), which auto-retry, instead of manual sleeps.
- Prefer role and label locators over CSS selectors.
- Seed and reset test data per test or per worker; do not depend on test order.
- Wait for navigation results, not for arbitrary timeouts.
- Use `test.step` for readable traces.
- Run `npx playwright show-trace` to debug failures.

### 12.9 Cypress

Cypress is a supported alternative with an interactive runner. Component testing exists for Client Components; async Server Components again belong in e2e tests.

---

## 13. Component Tests, Accessibility, and Visual Checks

### 13.1 Accessibility checks in Playwright

```bash
npm install -D @axe-core/playwright
```

```ts
import { test, expect } from '@playwright/test'
import AxeBuilder from '@axe-core/playwright'

test('home page has no detectable a11y violations', async ({ page }) => {
  await page.goto('/')
  const results = await new AxeBuilder({ page }).analyze()
  expect(results.violations).toEqual([])
})
```

Automated tools catch only a portion of issues; still do manual keyboard and screen-reader passes.

### 13.2 Accessibility checks in unit tests

```bash
npm install -D vitest-axe
```

```tsx
import { axe } from 'vitest-axe'

it('has no a11y violations', async () => {
  const { container } = render(<LoginForm onSubmit={async () => {}} />)
  expect(await axe(container)).toHaveNoViolations()
})
```

(Register the matcher in your setup file per the library's instructions.)

### 13.3 Snapshot tests

Use sparingly. Large snapshots are brittle and get rubber-stamped. Prefer explicit assertions. Inline snapshots of small, stable outputs are fine.

### 13.4 Visual regression

```ts
test('pricing page visual', async ({ page }) => {
  await page.goto('/pricing')
  await expect(page).toHaveScreenshot('pricing.png', { fullPage: true, maxDiffPixelRatio: 0.01 })
})
```

Generate baselines in the same OS and browser as CI (often with Docker) to avoid font-rendering differences.

### 13.5 Storybook

Storybook with the Next.js framework integrates routing and `next/image` mocks and can reuse stories in tests via the Vitest addon or Playwright. It is optional but valuable for design systems.

---

## 14. Continuous Integration

### 14.1 GitHub Actions workflow

```yaml
# .github/workflows/ci.yml
name: CI
on:
  push: { branches: [main] }
  pull_request:

jobs:
  checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npm run lint
      - run: npx tsc --noEmit
      - run: npm run test:run -- --coverage
      - uses: actions/upload-artifact@v4
        if: always()
        with: { name: coverage, path: coverage }

  e2e:
    runs-on: ubuntu-latest
    needs: checks
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npx playwright install --with-deps chromium
      - run: npm run build
        env:
          NEXT_PUBLIC_API_URL: http://localhost:4000
      - run: npx playwright test
        env:
          CI: true
          E2E_USER_EMAIL: ${{ secrets.E2E_USER_EMAIL }}
          E2E_USER_PASSWORD: ${{ secrets.E2E_USER_PASSWORD }}
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-report
          path: playwright-report
          retention-days: 7
```

### 14.2 Speeding up CI

- Cache `.next/cache` between runs to speed up `next build`.
- Shard Playwright: `npx playwright test --shard=1/3` with a matrix.
- Run unit and e2e jobs in parallel.
- Fail fast on lint and type errors before running heavy jobs.

```yaml
- uses: actions/cache@v4
  with:
    path: ${{ github.workspace }}/.next/cache
    key: ${{ runner.os }}-nextjs-${{ hashFiles('**/package-lock.json') }}-${{ hashFiles('**/*.ts', '**/*.tsx') }}
    restore-keys: |
      ${{ runner.os }}-nextjs-${{ hashFiles('**/package-lock.json') }}-
```

### 14.3 Preview-deployment e2e

Run Playwright against the preview URL created for each pull request (Vercel exposes it through the deployment status event or `vercel` CLI) to test with the real hosting environment.

### 14.4 Coverage

Use coverage to find untested logic, not as a goal. Set a modest threshold for `lib/` and let UI be covered by e2e.

```ts
// vitest.config.mts (excerpt)
coverage: {
  thresholds: { lines: 70, functions: 70, branches: 60 },
}
```

---

## 15. Test Strategy and Best Practices

### 15.1 What to test

- Business rules, validation, formatting, permissions: unit tests.
- Interactive Client Components: RTL tests of behavior from the user viewpoint.
- Server Actions and Route Handlers: tests of auth, validation, side effects.
- Critical journeys: a few Playwright tests.

### 15.2 What not to test

- Next.js framework behavior (that `Link` navigates, that `loading.tsx` shows).
- Implementation details (internal state, private function calls).
- Third-party library internals.

### 15.3 Structure code for testability

- Thin pages and layouts, logic in `lib/`.
- Dependency injection for database and clients.
- Zod schemas shared by client and server, tested once.
- Presentational components that take data as props.

### 15.4 Test data

- Factories (`buildUser({ name: 'Ada' })`) over large JSON fixtures.
- Use a throwaway database (Docker, Testcontainers, SQLite in memory) for integration tests.
- Reset state between tests.

### 15.5 Avoiding flakiness

- No fixed sleeps; use auto-waiting assertions.
- Freeze time (`vi.setSystemTime`) for date-dependent logic.
- Control randomness and IDs.
- Isolate tests: no shared mutable state.

### 15.6 Folder layout

```text
.
├── app/
│   └── users/
│       ├── page.tsx
│       ├── user-list.tsx
│       └── user-list.test.tsx      # colocated component test
├── lib/
│   ├── users.ts
│   └── users.test.ts
├── e2e/
│   ├── auth.setup.ts
│   └── users.spec.ts
├── test/
│   ├── msw/
│   └── mocks/
├── vitest.config.mts
├── vitest.setup.ts
└── playwright.config.ts
```

Be careful not to colocate files named `page.test.tsx` that look like routes; only `page.tsx`, `route.ts`, etc. are special, so `*.test.tsx` files inside `app/` are safe but keep them out of route-looking names.

---

## Quick Cheat Sheet

| Need | Command or API |
|------|----------------|
| Install Vitest stack | `npm i -D vitest @vitejs/plugin-react jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event vite-tsconfig-paths` |
| Jest with Next | `nextJest({ dir: './' })` in `jest.config.ts` |
| Render | `render(<C />)` |
| Query | `getByRole`, `findByRole` (async), `queryByRole` (absent) |
| User actions | `const user = userEvent.setup(); await user.click(...)` |
| Mock router | `vi.mock('next/navigation', () => ({ useRouter: () => ({ push }) }))` |
| Mock headers | `vi.mock('next/headers', ...)` returning promises in Next 15 |
| Node environment | `// @vitest-environment node` at top of file |
| Route handler test | `await GET(new Request(url), { params: Promise.resolve({ id }) })` |
| Middleware test | `middleware(new NextRequest(url))` |
| Network mocking | MSW `setupServer`, `server.use(...)` overrides |
| E2E | `npx playwright test`, `webServer` config |
| Async Server Components | Cover with e2e, or split logic from view |
| Debug e2e | `npx playwright test --ui`, `show-trace` |
| A11y | `@axe-core/playwright` or `vitest-axe` |
| CI | `npm ci`, lint, `tsc --noEmit`, unit, build, e2e |

---

## Practice Questions

**1. Why can you not unit test an `async` Server Component with React Testing Library directly, and what are the recommended alternatives?**

<details>
<summary>Answer</summary>

The client-oriented test renderer does not support components that return promises the way the Server Components runtime does, and request-scoped APIs such as `cookies()` and `headers()` have no context. Alternatives: extract logic into plain async functions and presentational components that you unit test, call the component as a function in simple cases, and cover the real page with end-to-end tests in Playwright.
</details>

**2. What does `next/jest` configure for you?**

<details>
<summary>Answer</summary>

It sets up the SWC transform, mocks CSS and image imports, loads `.env` files, and ignores `node_modules` and `.next` for transforms and watching, so you do not hand-roll Babel or module mappers for Next specifics.
</details>

**3. How do you mock `useRouter` and `usePathname` in a Vitest test?**

<details>
<summary>Answer</summary>

Call `vi.mock('next/navigation', () => ({ useRouter: () => ({ push, replace, refresh, back, prefetch }), usePathname: () => '/path', useSearchParams: () => new URLSearchParams('') }))`, using `vi.hoisted` for shared spies because `vi.mock` is hoisted.
</details>

**4. How do you test a Route Handler without starting the Next server?**

<details>
<summary>Answer</summary>

Import the exported `GET` or `POST` function, construct a Web `Request` (or `NextRequest`), call it, and assert on the returned `Response` status and body. For dynamic routes pass `{ params: Promise.resolve({ id }) }` as the second argument in Next.js 15. Use the node test environment.
</details>

**5. Why does `redirect()` need special handling in tests?**

<details>
<summary>Answer</summary>

It works by throwing a special error to stop execution. In tests, either mock `next/navigation` so `redirect` is a spy that throws a recognizable error, then assert with `rejects.toThrow`, or assert that the spy was called with the expected URL.
</details>

**6. What is the advantage of MSW over mocking `fetch` with `vi.fn()`?**

<details>
<summary>Answer</summary>

MSW intercepts at the network layer, so the code under test makes real `fetch` calls and exercises real request and response handling. Handlers are reusable across unit, component, and dev setups, and `onUnhandledRequest: 'error'` exposes unmocked calls.
</details>

**7. Why does Playwright's browser-level `page.route` not intercept `fetch` calls in Server Components?**

<details>
<summary>Answer</summary>

Those requests are made by the Next.js server process, not the browser. To control them, point the app at a mock API server, use a seeded test database, or use Next.js's experimental test-mode integration with MSW.
</details>

**8. How do you keep end-to-end test runs fast while testing authenticated pages?**

<details>
<summary>Answer</summary>

Log in once in a setup project, save `storageState` to a file, and configure other projects to depend on the setup project and load that storage state, so each test starts already authenticated.
</details>

**9. Why run Playwright in CI against `next build && next start` rather than `next dev`?**

<details>
<summary>Answer</summary>

The production server matches what users get: real caching, prefetching, static generation, and minified bundles. Dev mode compiles on demand, can be slow, and behaves differently, which causes flaky or misleading results.
</details>

**10. How would you test middleware that redirects unauthenticated users and verify its `matcher`?**

<details>
<summary>Answer</summary>

Construct `NextRequest` objects with and without the session cookie, call `middleware(req)`, and assert on the redirect status and `location` header. For the matcher, use `unstable_doesMiddlewareMatch` from `next/experimental/testing/server` or cover real paths in e2e tests.
</details>
