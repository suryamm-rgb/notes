# Next.js Best Practices and Architecture

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Guiding Principles](#1-guiding-principles)
2. [Project Structure and Feature-Based Organization](#2-project-structure-and-feature-based-organization)
3. [The Server-First Mindset](#3-the-server-first-mindset)
4. [Data Access Layer](#4-data-access-layer)
5. [Mutations and Server Actions Done Right](#5-mutations-and-server-actions-done-right)
6. [Error Handling Strategy](#6-error-handling-strategy)
7. [Security Checklist](#7-security-checklist)
8. [Accessibility](#8-accessibility)
9. [Configuration, Environment, and Types](#9-configuration-environment-and-types)
10. [Performance and Caching Habits](#10-performance-and-caching-habits)
11. [Testing and Quality Gates](#11-testing-and-quality-gates)
12. [Anti-Patterns](#12-anti-patterns)
13. [Upgrade Guide](#13-upgrade-guide)
14. [Learning Roadmap](#14-learning-roadmap)
15. [Mini Project Ideas](#15-mini-project-ideas)
16. [Interview Questions](#16-interview-questions)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

---

## 1. Guiding Principles

Architecture in Next.js is mostly about deciding where code runs and who is allowed to see it. These principles hold up across projects.

1. **Server by default, client by exception.** Start every component on the server. Add `'use client'` only for state, effects, event handlers, or browser APIs.
2. **Colocate by feature, not by file type.** Code that changes together lives together.
3. **One door to the data.** All database and external API access goes through a single, server-only layer that enforces authorization.
4. **Validate at every boundary.** Anything crossing from the network (forms, params, headers, webhooks, environment) is untrusted until parsed.
5. **Make illegal states unrepresentable.** Use TypeScript, discriminated unions, and schemas shared between client and server.
6. **Be explicit about caching.** Know for each fetch whether it is static, revalidated, or dynamic.
7. **Fail visibly and safely.** Expected errors return values; unexpected errors hit error boundaries and logging.
8. **Measure before optimizing.** Bundle analyzer, Lighthouse, and real-user vitals decide priorities, not guesses.
9. **Keep it boring.** Prefer the framework's built-in features before adding libraries.

---

## 2. Project Structure and Feature-Based Organization

### 2.1 What Next.js dictates

Only a few things are fixed:

- `app/` holds routes; a folder is a route only if it contains `page.tsx` or `route.ts`.
- Special files: `layout`, `page`, `loading`, `error`, `not-found`, `template`, `default`, `route`, `global-error`.
- `public/`, `middleware.ts`, `instrumentation.ts`, `next.config.ts` at the root (or under `src/`).

Everything else is your choice. Colocating non-route files inside `app/` is safe because they are not publicly routable until a `page` or `route` file exists.

### 2.2 A scalable layout

```text
src/
├── app/                              # routing and composition only
│   ├── (marketing)/
│   │   ├── page.tsx
│   │   └── pricing/page.tsx
│   ├── (app)/
│   │   ├── layout.tsx                # authenticated shell
│   │   ├── dashboard/
│   │   │   ├── page.tsx
│   │   │   ├── loading.tsx
│   │   │   └── error.tsx
│   │   └── projects/
│   │       ├── page.tsx
│   │       └── [projectId]/
│   │           ├── page.tsx
│   │           └── settings/page.tsx
│   ├── api/
│   │   └── webhooks/stripe/route.ts
│   ├── layout.tsx
│   ├── not-found.tsx
│   └── global-error.tsx
│
├── features/                         # business capabilities
│   ├── projects/
│   │   ├── components/               # UI specific to projects
│   │   │   ├── project-card.tsx
│   │   │   └── project-form.tsx      # 'use client'
│   │   ├── actions.ts                # 'use server' mutations
│   │   ├── queries.ts                # server-only reads (data access)
│   │   ├── schemas.ts                # Zod schemas and inferred types
│   │   ├── policies.ts               # authorization rules
│   │   └── index.ts                  # public surface of the feature
│   ├── billing/
│   └── auth/
│
├── components/                       # shared, feature-agnostic UI
│   ├── ui/                           # button, input, dialog
│   └── layout/                       # header, footer, nav
│
├── lib/                              # cross-cutting infrastructure
│   ├── db.ts                         # database client (server-only)
│   ├── env.ts                        # validated environment
│   ├── logger.ts
│   ├── errors.ts
│   └── utils.ts
│
├── hooks/                            # shared client hooks
├── styles/
└── types/
```

### 2.3 Route groups and private folders

- `(group)` folders organize routes and allow different layouts without changing URLs.
- `_folder` private folders opt out of routing, useful for colocated helpers.
- `@slot` folders define parallel routes.

### 2.4 Keep `app/` thin

Pages should compose, not implement. A page typically does four things: parse params, call a query, handle not-found, and render feature components.

```tsx
// app/(app)/projects/[projectId]/page.tsx
import { notFound } from 'next/navigation'
import { getProject } from '@/features/projects/queries'
import { ProjectHeader } from '@/features/projects/components/project-header'
import { TaskList } from '@/features/tasks/components/task-list'
import { Suspense } from 'react'

export default async function ProjectPage({ params }: { params: Promise<{ projectId: string }> }) {
  const { projectId } = await params
  const project = await getProject(projectId)
  if (!project) notFound()

  return (
    <>
      <ProjectHeader project={project} />
      <Suspense fallback={<p>Loading tasks...</p>}>
        <TaskList projectId={project.id} />
      </Suspense>
    </>
  )
}
```

### 2.5 Feature boundaries

- A feature exposes a small public API (`index.ts`) and hides the rest.
- Features may depend on `components/ui` and `lib/`, but features should avoid importing each other's internals. Prefer composing at the route level.
- Enforce with an ESLint rule (`no-restricted-imports` or `eslint-plugin-boundaries`).

```js
// eslint.config.mjs (excerpt)
{
  rules: {
    'no-restricted-imports': ['error', {
      patterns: [{ group: ['@/features/*/components/*', '@/features/*/queries'], message: 'Import from the feature index instead.' }],
    }],
  },
}
```

### 2.6 Path aliases

```json
// tsconfig.json
{ "compilerOptions": { "paths": { "@/*": ["./src/*"] } } }
```

### 2.7 Naming conventions

- Files: `kebab-case.tsx`. Components: `PascalCase`. Hooks: `useThing`.
- Server-only modules: name or mark clearly (`queries.ts`, `import 'server-only'`).
- Client Components: the `'use client'` directive at the top; consider a `.client.tsx` suffix if it helps your team scan the tree.
- Test files colocated: `thing.test.tsx`.

### 2.8 Monorepos

For multiple apps, use a workspace (pnpm, Turborepo, Nx): `apps/web`, `apps/admin`, `packages/ui`, `packages/db`, `packages/config`. Keep shared packages framework-agnostic where you can, and use `transpilePackages` for internal TypeScript packages.

```ts
// next.config.ts
const nextConfig = { transpilePackages: ['@acme/ui'] }
```

---

## 3. The Server-First Mindset

### 3.1 Decision flow

```text
Does it need state, effects, event handlers, or browser APIs?
 ├─ No  -> Server Component (default). Fetch data right here.
 └─ Yes -> Client Component, as small and as low in the tree as possible.
           Pass data in as props; pass Server Components in as children.
```

### 3.2 Fetch where you render

```tsx
// Good: each Server Component fetches what it needs; React.cache dedupes
export default async function Page() {
  return (
    <>
      <Suspense fallback={<Skeleton />}>
        <Revenue />
      </Suspense>
      <Suspense fallback={<Skeleton />}>
        <Orders />
      </Suspense>
    </>
  )
}
```

No prop drilling of a giant data object from the page. Each section streams on its own.

### 3.3 Client Components at the leaves

```tsx
// Server Component
export default async function ProductPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params
  const product = await getProduct(id)
  return (
    <article>
      <h1>{product.name}</h1>
      <p>{product.description}</p>
      <AddToCart productId={product.id} price={product.price} /> {/* client leaf */}
    </article>
  )
}
```

### 3.4 Passing Server Components through Client Components

```tsx
// ClientShell is 'use client' and manages open/closed state
<ClientShell>
  <ServerSidebarContent />   {/* still rendered on the server */}
</ClientShell>
```

### 3.5 Search, filters, and pagination live in the URL

Use `searchParams` as state. Pages stay Server Components, links are shareable, and back and forward work.

```tsx
export default async function Products({ searchParams }: { searchParams: Promise<{ q?: string; page?: string }> }) {
  const { q = '', page = '1' } = await searchParams
  const results = await searchProducts({ q, page: Number(page) })
  return (
    <>
      <SearchBox defaultValue={q} />  {/* tiny client component that updates the URL */}
      <ProductGrid products={results.items} />
      <Pagination page={Number(page)} total={results.total} />
    </>
  )
}
```

### 3.6 When client state is right

Form drafts, optimistic UI, drag and drop, charts, maps, rich editors, animations, and local UI state such as open menus. For server data that must stay fresh on the client (dashboards polling), use SWR or TanStack Query with initial data from the server.

### 3.7 Do not leak server data through props

Props passed to Client Components are visible in the browser. Select only the fields the client needs (use DTOs). Never pass a full user row containing a password hash or internal flags.

```ts
// features/users/dto.ts
export function toPublicUser(u: UserRow) {
  return { id: u.id, name: u.name, avatarUrl: u.avatarUrl }
}
```

---

## 4. Data Access Layer

A Data Access Layer (DAL) is a set of server-only functions that are the only code allowed to touch the database or internal APIs. It centralizes authentication, authorization, and data shaping.

### 4.1 Why

- Authorization lives in one place instead of being sprinkled across components.
- Components cannot accidentally over-fetch or leak columns.
- Easier testing and refactoring (swap ORM, add caching).
- Next.js and React security guidance recommend it, because Server Components and Actions are easy to call in many places.

### 4.2 Session helper

```ts
// lib/auth/session.ts
import 'server-only'
import { cache } from 'react'
import { cookies } from 'next/headers'
import { redirect } from 'next/navigation'
import { verifySession } from './jwt'

export const getSession = cache(async () => {
  const token = (await cookies()).get('session')?.value
  if (!token) return null
  return verifySession(token) // returns { userId, role } or null
})

export const requireUser = cache(async () => {
  const session = await getSession()
  if (!session) redirect('/login')
  return session
})
```

`cache` from React dedupes calls within one request, so using `requireUser()` in many places costs one verification.

### 4.3 Queries that enforce authorization

```ts
// features/projects/queries.ts
import 'server-only'
import { cache } from 'react'
import { db } from '@/lib/db'
import { requireUser } from '@/lib/auth/session'

export type ProjectDTO = { id: string; name: string; canEdit: boolean }

export const getProject = cache(async (id: string): Promise<ProjectDTO | null> => {
  const user = await requireUser()

  const project = await db.project.findFirst({
    where: { id, members: { some: { userId: user.userId } } }, // authorization in the query
    select: { id: true, name: true, ownerId: true },           // only needed columns
  })
  if (!project) return null

  return { id: project.id, name: project.name, canEdit: project.ownerId === user.userId }
})

export const listProjects = cache(async (): Promise<ProjectDTO[]> => {
  const user = await requireUser()
  const rows = await db.project.findMany({
    where: { members: { some: { userId: user.userId } } },
    select: { id: true, name: true, ownerId: true },
    orderBy: { createdAt: 'desc' },
  })
  return rows.map((r) => ({ id: r.id, name: r.name, canEdit: r.ownerId === user.userId }))
})
```

Return null for both "does not exist" and "not yours" to avoid revealing which IDs exist.

### 4.4 `server-only`

```bash
npm install server-only
```

```ts
import 'server-only'
```

If any Client Component (even transitively) imports this module, the build fails. Use it in `lib/db.ts`, queries, and anything holding secrets. Its counterpart `client-only` marks browser-only modules.

### 4.5 Do not authorize in middleware alone

Middleware is a good place for optimistic redirects (no cookie, go to `/login`), but it is not a sufficient security boundary: it can be bypassed by misconfigured matchers, and in the past by header-based vulnerabilities. Always re-verify in the DAL, Route Handlers, and Server Actions.

### 4.6 Taint APIs (experimental)

React's `experimental_taintObjectReference` and `experimental_taintUniqueValue` (behind `experimental.taint` in Next) can prevent specific objects or secrets from being passed to Client Components. Treat them as a safety net, not the primary control.

### 4.7 Repository pattern for external APIs

```ts
// lib/billing/client.ts
import 'server-only'

const BASE = 'https://api.billing.example.com'

export async function getInvoices(customerId: string) {
  const res = await fetch(`${BASE}/customers/${customerId}/invoices`, {
    headers: { Authorization: `Bearer ${process.env.BILLING_API_KEY}` },
    next: { revalidate: 300, tags: [`invoices:${customerId}`] },
  })
  if (!res.ok) throw new Error(`Billing API ${res.status}`)
  return (await res.json()) as Invoice[]
}
```

Wrap third-party APIs behind your own functions: single place for headers, retries, parsing (validate with Zod), caching tags, and errors.

### 4.8 Transactions, N+1, and performance

- Use transactions for multi-step writes.
- Avoid N+1 queries by selecting relations in one query or batching (DataLoader).
- Use `Promise.all` for independent reads.
- Add indexes for filter and sort columns.

### 4.9 Connection management

In serverless environments, create the database client once per process and reuse it across hot reloads in development:

```ts
// lib/db.ts
import 'server-only'
import { PrismaClient } from '@prisma/client'

const globalForPrisma = globalThis as unknown as { prisma?: PrismaClient }

export const db = globalForPrisma.prisma ?? new PrismaClient()
if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = db
```

Use a connection pooler (PgBouncer, Prisma Accelerate, Neon pooler) for serverless to avoid exhausting connections.

---

## 5. Mutations and Server Actions Done Right

### 5.1 A Server Action is a public endpoint

Even though you call it like a function, each Server Action is reachable over HTTP by anyone who can discover its ID. Treat it exactly like an API route: authenticate, authorize, validate, rate limit.

### 5.2 A robust action template

```ts
// features/projects/actions.ts
'use server'

import { revalidatePath } from 'next/cache'
import { redirect } from 'next/navigation'
import { z } from 'zod'
import { requireUser } from '@/lib/auth/session'
import { db } from '@/lib/db'

const createSchema = z.object({
  name: z.string().trim().min(2, 'At least 2 characters').max(80),
  description: z.string().trim().max(500).optional(),
})

export type ActionState =
  | { ok: true }
  | { ok: false; fieldErrors?: Record<string, string[]>; message?: string }

export async function createProject(_prev: ActionState, formData: FormData): Promise<ActionState> {
  const user = await requireUser()                                   // 1. authenticate

  const parsed = createSchema.safeParse(Object.fromEntries(formData)) // 2. validate
  if (!parsed.success) {
    return { ok: false, fieldErrors: parsed.error.flatten().fieldErrors }
  }

  try {
    const project = await db.project.create({                         // 3. mutate (authorize in the query)
      data: { ...parsed.data, ownerId: user.userId },
    })
    revalidatePath('/projects')                                       // 4. refresh caches
    redirect(`/projects/${project.id}`)                               // 5. navigate
  } catch (error) {
    if (isRedirectError(error)) throw error                           // let redirect() pass through
    console.error('createProject failed', error)
    return { ok: false, message: 'Could not create project. Please try again.' }
  }
}

function isRedirectError(e: unknown) {
  return typeof e === 'object' && e !== null && 'digest' in e && String((e as { digest: unknown }).digest).startsWith('NEXT_REDIRECT')
}
```

Simplify by calling `redirect()` outside the `try` block so no special handling is needed:

```ts
let projectId: string
try {
  projectId = (await db.project.create({ data })).id
} catch {
  return { ok: false, message: 'Could not create project.' }
}
revalidatePath('/projects')
redirect(`/projects/${projectId}`)
```

### 5.3 The form side

```tsx
// features/projects/components/project-form.tsx
'use client'

import { useActionState } from 'react'
import { createProject, type ActionState } from '../actions'

const initial: ActionState = { ok: true }

export function ProjectForm() {
  const [state, action, pending] = useActionState(createProject, initial)

  return (
    <form action={action} noValidate>
      <label htmlFor="name">Name</label>
      <input id="name" name="name" required aria-describedby="name-error" aria-invalid={!state.ok && !!state.fieldErrors?.name} />
      {!state.ok && state.fieldErrors?.name && (
        <p id="name-error" role="alert">{state.fieldErrors.name[0]}</p>
      )}

      <button disabled={pending}>{pending ? 'Creating...' : 'Create project'}</button>
      {!state.ok && state.message && <p role="alert">{state.message}</p>}
    </form>
  )
}
```

Because it uses a real `<form action>`, it works before JavaScript loads (progressive enhancement).

### 5.4 Authorization on every mutation

```ts
export async function deleteProject(id: string) {
  'use server'
  const user = await requireUser()
  const result = await db.project.deleteMany({ where: { id, ownerId: user.userId } }) // scoped delete
  if (result.count === 0) return { ok: false as const, message: 'Not found' }
  revalidatePath('/projects')
  return { ok: true as const }
}
```

Never rely on hidden form fields or client-sent user IDs for authorization.

### 5.5 Closures in inline actions

Inline `'use server'` functions defined inside Server Components capture variables from the surrounding scope. Next encrypts those closed-over values, but treat captured values as client-visible in principle and re-check authorization inside the action rather than trusting them.

### 5.6 Rate limiting and idempotency

- Rate limit expensive or abuse-prone actions (login, signup, email sending) by IP and user.
- Use idempotency keys for payments and webhooks.
- Disable submit buttons while pending; this is UX, not protection.

---

## 6. Error Handling Strategy

### 6.1 Two kinds of errors

| Kind | Examples | Handling |
|------|----------|----------|
| Expected | Validation failure, not found, conflict, unauthorized | Return a value (`{ ok: false, ... }`) or call `notFound()`/`redirect()`; show friendly UI |
| Unexpected | Bug, database down, network failure | Throw; caught by `error.tsx`; logged and reported; show generic message |

In Server Actions, avoid throwing for expected failures. Return them so `useActionState` can render them.

### 6.2 A typed Result

```ts
// lib/result.ts
export type Result<T, E = string> = { ok: true; data: T } | { ok: false; error: E }

export const ok = <T>(data: T): Result<T, never> => ({ ok: true, data })
export const err = <E>(error: E): Result<never, E> => ({ ok: false, error })
```

```ts
export async function transferFunds(input: unknown): Promise<Result<{ id: string }, 'INSUFFICIENT_FUNDS' | 'INVALID'>> {
  const parsed = transferSchema.safeParse(input)
  if (!parsed.success) return err('INVALID')
  // ...
  return ok({ id: transfer.id })
}
```

### 6.3 Error boundary files

```text
app/
├── error.tsx          # catches errors in the segment and children (client component)
├── global-error.tsx   # catches errors in the root layout (must render <html><body>)
├── not-found.tsx      # shown on notFound() and unmatched URLs
└── (app)/dashboard/
    └── error.tsx      # more specific boundary
```

```tsx
// app/(app)/dashboard/error.tsx
'use client'

import { useEffect } from 'react'

export default function DashboardError({ error, reset }: { error: Error & { digest?: string }; reset: () => void }) {
  useEffect(() => {
    // report to monitoring with the digest
    console.error(error.digest, error)
  }, [error])

  return (
    <div role="alert">
      <h2>We could not load the dashboard</h2>
      <p>Reference: {error.digest}</p>
      <button onClick={reset}>Try again</button>
    </div>
  )
}
```

Details to remember:

- In production, server error messages are hidden from the client and replaced with a `digest`; look up the digest in server logs.
- `error.tsx` does not catch errors in the layout in the same segment; use the parent's boundary or `global-error.tsx`.
- Errors in event handlers and async callbacks are not caught by boundaries; handle them with try/catch.
- `reset()` re-renders the segment but does not refetch on the server unless combined with `router.refresh()` in a transition.

### 6.4 `notFound()` and `redirect()`

They throw special control-flow errors. Do not wrap them in a broad `try/catch` that swallows them. Call them outside of `try` blocks or rethrow.

### 6.5 Logging and observability

- Log JSON with a request ID; include the digest, route, and user ID (not PII-heavy data).
- Use `instrumentation.ts` `onRequestError` to centralize server error reporting.
- Add alerts on error-rate and latency, not only on uptime.

### 6.6 Fail closed

When authorization or validation cannot be established, deny. When an optional feature (recommendations) fails, degrade gracefully and render the rest of the page via a local Suspense and error boundary.

```tsx
<ErrorBoundary fallback={<p>Recommendations unavailable.</p>}>
  <Suspense fallback={<Skeleton />}>
    <Recommendations />
  </Suspense>
</ErrorBoundary>
```

(`react-error-boundary` provides `ErrorBoundary` for Client Components.)

---

## 7. Security Checklist

Security in Next.js is mostly about trust boundaries. Use this list in code review.

### 7.1 Authentication and authorization

- [ ] Use a vetted library (Auth.js, Clerk, Better Auth, Lucia patterns) instead of custom crypto.
- [ ] Session cookies: `HttpOnly`, `Secure`, `SameSite=Lax` (or `Strict`), sensible expiry, rotated on privilege change.
- [ ] Verify the session in the DAL, Route Handlers, and every Server Action; middleware alone is not enough.
- [ ] Authorize per resource (ownership, roles, tenant), not only "is logged in".
- [ ] Scope queries by user or tenant so IDOR (insecure direct object reference) is impossible by construction.
- [ ] Protect against CSRF: Server Actions check the `Origin` header against `Host` by default and use POST only; for Route Handlers that mutate with cookies, verify origin or use tokens. Configure `serverActions.allowedOrigins` if behind proxies.
- [ ] Rate limit login, signup, password reset, and OTP endpoints.
- [ ] Hash passwords with Argon2id or bcrypt; never store them in plain or with fast hashes.

### 7.2 Input and output

- [ ] Validate all inputs with schemas (Zod, Valibot) on the server: form data, JSON bodies, params, search params, headers, webhook payloads.
- [ ] Never build SQL by string concatenation; use parameterized queries or an ORM.
- [ ] Avoid `dangerouslySetInnerHTML`; if needed, sanitize with a maintained sanitizer on the server.
- [ ] Validate and allowlist redirect targets (`?next=`) to prevent open redirects.
- [ ] Validate file uploads: type, size, magic bytes; store outside the web root or in object storage; never serve user files from your origin with a dangerous content type.
- [ ] Encode output (React escapes by default). Be careful with `href` values: reject `javascript:` URLs from user data.

### 7.3 Secrets and configuration

- [ ] Secrets only in server env, never in `NEXT_PUBLIC_*`.
- [ ] `.env*.local` in `.gitignore`; scan the repo for leaked keys (gitleaks, GitHub secret scanning).
- [ ] Validate env at startup.
- [ ] Use `server-only` on modules that touch secrets.
- [ ] Rotate keys regularly and on any suspected exposure.
- [ ] Do not log secrets, tokens, or full request bodies.

### 7.4 Headers and transport

```ts
// next.config.ts
const securityHeaders = [
  { key: 'Strict-Transport-Security', value: 'max-age=63072000; includeSubDomains; preload' },
  { key: 'X-Content-Type-Options', value: 'nosniff' },
  { key: 'X-Frame-Options', value: 'DENY' },
  { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
  { key: 'Permissions-Policy', value: 'camera=(), microphone=(), geolocation=()' },
]

const nextConfig: NextConfig = {
  poweredByHeader: false,
  async headers() {
    return [{ source: '/(.*)', headers: securityHeaders }]
  },
}
```

- [ ] Content Security Policy with nonces. Generate a nonce in middleware and apply it; Next.js reads the `x-nonce`/CSP header to nonce its own scripts. Requires dynamic rendering for pages that use nonces.
- [ ] HTTPS everywhere; HSTS.
- [ ] CORS: allow only known origins on API routes; never `*` with credentials.

```ts
// middleware.ts (CSP with nonce, simplified)
import { NextResponse, type NextRequest } from 'next/server'

export function middleware(request: NextRequest) {
  const nonce = btoa(crypto.randomUUID())
  const csp = [
    `default-src 'self'`,
    `script-src 'self' 'nonce-${nonce}' 'strict-dynamic'`,
    `style-src 'self' 'nonce-${nonce}'`,
    `img-src 'self' blob: data: https:`,
    `object-src 'none'`,
    `base-uri 'self'`,
    `frame-ancestors 'none'`,
  ].join('; ')

  const headers = new Headers(request.headers)
  headers.set('x-nonce', nonce)
  headers.set('Content-Security-Policy', csp)

  const response = NextResponse.next({ request: { headers } })
  response.headers.set('Content-Security-Policy', csp)
  return response
}
```

### 7.5 Dependencies and supply chain

- [ ] Commit lockfiles; use `npm ci` in CI.
- [ ] Run `npm audit` and an automated updater (Renovate, Dependabot).
- [ ] Keep Next.js and React on supported, patched versions (security advisories have required prompt upgrades, including for middleware and Server Components issues).
- [ ] Review new dependencies; prefer fewer, well-maintained ones.
- [ ] Pin GitHub Actions by version or SHA; use minimal token permissions.

### 7.6 Next.js-specific

- [ ] Remember Server Actions are public endpoints.
- [ ] Restrict `images.remotePatterns` to known hosts to prevent image-optimizer abuse.
- [ ] `rewrites`/`redirects` that proxy external URLs must not let users control the destination.
- [ ] Do not expose internal-only data via `generateStaticParams` or static props.
- [ ] Avoid putting sensitive data in static pages or the RSC payload; it is cached and shared.
- [ ] Do not trust `x-forwarded-*` headers unless set by your proxy.
- [ ] Disable source maps for browsers in production unless uploading to a tracker (`productionBrowserSourceMaps: false`).

---

## 8. Accessibility

Accessible apps reach more users and also tend to be better structured, better tested, and better for SEO.

### 8.1 Built-in help

Next.js provides:

- Route announcer: screen readers are told the new page title on client navigation (so every page needs a meaningful `<title>`).
- `eslint-plugin-jsx-a11y` configured by `eslint-config-next`.
- `<Link>` renders real anchors, so keyboard and screen reader behavior is native.

### 8.2 Foundations

- Use semantic HTML first: `header`, `nav`, `main`, `section`, `article`, `footer`, `button`, `a`.
- One `<h1>` per page and heading levels in order.
- Set `<html lang>` and update it per locale.
- Every interactive element is keyboard reachable and has a visible focus style.
- Never use `div onClick` as a button.
- Label every form control; connect errors with `aria-describedby`.
- Provide `alt` text for informative images and `alt=""` for decorative ones.
- Contrast ratio of at least 4.5:1 for body text and 3:1 for large text and UI controls.
- Respect `prefers-reduced-motion` and `prefers-color-scheme`.
- Do not rely on color alone to convey information.

### 8.3 Skip link

```tsx
// app/layout.tsx
<body>
  <a href="#main" className="sr-only focus:not-sr-only">Skip to content</a>
  <Header />
  <main id="main" tabIndex={-1}>{children}</main>
</body>
```

### 8.4 Accessible forms with Server Actions

```tsx
<form action={action} noValidate>
  <div>
    <label htmlFor="email">Email</label>
    <input
      id="email"
      name="email"
      type="email"
      autoComplete="email"
      aria-invalid={!!errors?.email}
      aria-describedby={errors?.email ? 'email-error' : undefined}
    />
    {errors?.email && <p id="email-error" role="alert">{errors.email[0]}</p>}
  </div>
  <button type="submit" disabled={pending} aria-disabled={pending}>
    {pending ? 'Sending' : 'Send'}
  </button>
</form>
```

### 8.5 Dynamic content and focus

- After client navigation, focus is managed by Next; for in-page changes (dialogs, toasts) manage focus yourself.
- Use `role="status"` or `aria-live="polite"` for non-urgent updates; `role="alert"` for errors.
- Dialogs: use the native `<dialog>` element or a tested library (Radix UI, React Aria, Headless UI) that handles focus trapping and Escape.
- Loading skeletons should be announced sparingly; use `aria-busy` on the region.

### 8.6 Images and media

```tsx
<Image src={user.avatar} alt={`${user.name}'s profile photo`} width={48} height={48} />
<Image src="/decor.svg" alt="" width={24} height={24} />   {/* decorative */}
```

Provide captions or transcripts for video and audio.

### 8.7 Testing accessibility

- Lint: `eslint-plugin-jsx-a11y`.
- Automated: `@axe-core/playwright` in e2e, `vitest-axe` in unit tests, Lighthouse accessibility audit.
- Manual: keyboard-only walk-through, screen reader pass (VoiceOver, NVDA), zoom to 200 percent, high-contrast mode.
- Automated tools find a fraction of issues, so keep the manual checks in your definition of done.

---

## 9. Configuration, Environment, and Types

### 9.1 Typed, validated env

```ts
// lib/env.ts
import 'server-only'
import { z } from 'zod'

const server = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']),
  DATABASE_URL: z.string().url(),
  AUTH_SECRET: z.string().min(32),
})

export const env = server.parse(process.env)
```

Keep a separate `env.client.ts` for `NEXT_PUBLIC_*` values (they must be referenced literally so the build can inline them). Libraries such as `@t3-oss/env-nextjs` handle both.

### 9.2 TypeScript strictness

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "forceConsistentCasingInFileNames": true,
    "isolatedModules": true
  }
}
```

- Use Next's typed routes (`typedRoutes: true`) so `<Link href>` is checked at compile time.
- Share Zod schemas between forms and actions and infer types: `type Input = z.infer<typeof schema>`.
- Prefer discriminated unions for state (`{ status: 'idle' } | { status: 'error'; message: string }`).
- Use `satisfies` to keep literal types while checking shape.

```ts
// next.config.ts
const nextConfig: NextConfig = {
  typedRoutes: true,
  reactStrictMode: true,
  poweredByHeader: false,
}
```

### 9.3 Linting and formatting

- ESLint with `eslint-config-next` plus `typescript-eslint` strict rules.
- Prettier (with the Tailwind plugin if used).
- Husky and lint-staged to check staged files; CI runs the full checks anyway.

### 9.4 Dependency hygiene

- Keep dependencies few and current.
- Prefer platform features (`fetch`, `Intl`, `URL`, `crypto.randomUUID`) over small utility libraries.
- Run the bundle analyzer after adding a dependency.

---

## 10. Performance and Caching Habits

A short habit list; the performance note has the details.

- Use `next/image`, `next/font`, `next/script`.
- Put `priority` only on the LCP image.
- Wrap slow data in Suspense with a same-size skeleton.
- Fetch in parallel; avoid sequential awaits for independent data.
- Choose a caching strategy per fetch: `revalidate`, tags, or `no-store`. In Next.js 15, nothing is cached unless you say so.
- Tag cached data and revalidate precisely after mutations (`revalidateTag`) instead of blanket `revalidatePath('/')`.
- Use `React.cache` for per-request deduplication of non-fetch data access.
- Keep Client Component bundles small; dynamic import heavy widgets.
- Monitor Core Web Vitals in production.

---

## 11. Testing and Quality Gates

### 11.1 Test strategy

| Layer | Tooling | Focus |
|-------|---------|-------|
| Unit | Vitest or Jest | Pure logic, schemas, formatters, DAL functions with fakes |
| Component | RTL | Interactive Client Components |
| Integration | Vitest + test DB/MSW | Actions and route handlers |
| E2E | Playwright | Critical journeys, async Server Components |
| Accessibility | axe | Pages and key components |

### 11.2 Quality gates in CI

1. Install with the lockfile (`npm ci`).
2. Lint, format check, type check.
3. Unit and component tests.
4. Build (route table reviewed).
5. E2E on the production build.
6. Bundle size budget and Lighthouse CI on pull requests.
7. Security: dependency audit and secret scan.

### 11.3 Definition of done

- Types pass, lint clean, tests added or updated.
- Authorization considered for any new data access or mutation.
- Loading, empty, and error states designed.
- Accessible by keyboard and screen reader.
- Metadata and SEO set where relevant.
- Observability: errors logged with context.
- Docs or ADR updated for notable decisions.

### 11.4 Architecture Decision Records

Write short ADRs (`docs/adr/0003-use-server-actions-for-mutations.md`) that record context, decision, and consequences. Future teammates (and you) will thank you.

---

## 12. Anti-Patterns

| Anti-pattern | Why it hurts | Better |
|--------------|--------------|--------|
| `'use client'` at the top of every file or in `layout.tsx` | Ships all code to the browser, loses server benefits | Client leaves only |
| Fetching in `useEffect` what the server could provide | Waterfall, spinner, no SEO | Fetch in Server Components |
| Calling your own Route Handler from a Server Component | Extra network hop, auth complexity | Call the shared function directly |
| Sequential `await`s for independent data | Slow pages | `Promise.all`, Suspense |
| Passing entire DB rows to Client Components | Data leak, large payload | DTOs with selected fields |
| Authorizing only in middleware or only in the UI (hiding buttons) | Bypassable | Authorize in the DAL and actions |
| Trusting `FormData` or `params` without validation | Injection, crashes | Zod schemas at every boundary |
| Secrets in `NEXT_PUBLIC_*` | Exposed to everyone | Server-only env |
| `try/catch` wrapping `redirect()`/`notFound()` | Swallows control flow | Call outside `try` or rethrow |
| Forgetting `await` on `params`, `cookies()`, `headers()` in Next 15 | Warnings and bugs | Always `await` |
| Using `revalidatePath('/')` after every mutation | Over-invalidation, slow | Tags and targeted paths |
| Huge global context providers | Re-renders, client bundle growth | Local state, URL state, server data |
| Barrel files re-exporting everything (`index.ts` in big folders) | Pulls unused code, slow builds | Direct imports or `optimizePackageImports` |
| Mixing `window` access into shared modules | SSR crashes | Guard with `typeof window`, `useEffect`, or `client-only` |
| Skipping `loading.tsx`/Suspense on slow pages | Blank screen until all data resolves | Stream with skeletons |
| Using `dangerouslySetInnerHTML` with unsanitized input | XSS | Sanitize or avoid |
| Disabling TypeScript or ESLint to ship (`ignoreBuildErrors`) | Hidden bugs | Fix the root cause |
| Giant `page.tsx` files | Hard to test and read | Extract feature components and queries |
| Copying data into client state | Stale and duplicated truth | Derive from props, refresh with `router.refresh()` |
| Relying on in-memory module state for shared data in serverless | Lost between instances | Use a database or cache |
| Premature microfrontends or over-abstraction | Complexity with no payoff | Feature folders and clear boundaries |

### 12.1 Example refactor

Before:

```tsx
'use client'
import { useEffect, useState } from 'react'

export default function Page() {
  const [products, setProducts] = useState<Product[]>([])
  useEffect(() => {
    fetch('/api/products').then((r) => r.json()).then(setProducts)
  }, [])
  return <ul>{products.map((p) => <li key={p.id}>{p.name}</li>)}</ul>
}
```

After:

```tsx
// app/products/page.tsx (Server Component)
import { listProducts } from '@/features/products/queries'

export default async function Page() {
  const products = await listProducts()
  return <ul>{products.map((p) => <li key={p.id}>{p.name}</li>)}</ul>
}
```

Less JavaScript, no spinner, content visible to crawlers, no extra API route.

---

## 13. Upgrade Guide

### 13.1 General process

1. Read the release notes and the official upgrade guide for each major version.
2. Upgrade on a branch with a green test suite and a recorded baseline (build output, bundle sizes, Lighthouse).
3. Use the codemod CLI.
4. Fix type errors, then run e2e.
5. Deploy to a preview and compare.
6. Roll out; keep a rollback path.

```bash
npx @next/codemod@latest upgrade latest        # upgrades next, react, react-dom and runs codemods
npx @next/codemod@latest <codemod-name> .      # run one codemod
```

Upgrade one major at a time when jumping many versions.

### 13.2 Next.js 14 to 15 highlights

| Change | What to do |
|--------|------------|
| React 19 required for the App Router (React 18 still supported for the Pages Router) | Update `react`, `react-dom`, and `@types/react*`; check library compatibility |
| Request APIs are async: `cookies()`, `headers()`, `draftMode()`, `params`, `searchParams` | Add `await`; use codemod `next-async-request-api`; in Client Components use `React.use(params)` |
| `fetch` is not cached by default | Add `cache: 'force-cache'` or `next: { revalidate }` where you relied on caching |
| `GET` Route Handlers not cached by default | Add `export const dynamic = 'force-static'` if needed |
| Client Router Cache no longer caches page segments by default | Tune `experimental.staleTimes` if you want the old behavior |
| `next/font` package `@next/font` removed | Use `next/font` |
| `next.config.ts` supported | Optional: convert from `.js` |
| `runtime = 'experimental-edge'` removed | Use `runtime = 'edge'` |
| `geo` and `ip` on `NextRequest` removed | Use headers from the platform (for example `x-vercel-ip-country`) |
| `@next/codemod` and `create-next-app` improvements | Run the latest |
| Turbopack for `next dev` stable | Opt in with `--turbopack` |
| Improved hydration error messages, `after()` (stable in 15.1), `forbidden()`/`unauthorized()` (experimental) | Adopt gradually |

### 13.3 After Next.js 15

Newer releases continue the direction of the 15 line: React Compiler support moving toward stable, Turbopack as the default bundler, Partial Prerendering and the `use cache` model (Cache Components) replacing older caching APIs, middleware renamed to a proxy convention, and the Build Adapters API. Details change quickly, so check the official upgrade guide for your target version rather than relying on a note.

### 13.4 Typical breakages and fixes

| Symptom | Fix |
|---------|-----|
| "params should be awaited" warning/error | `const { id } = await params` |
| Page now always fetches fresh data | Opt in to caching deliberately |
| Library throws "createContext only works in Client Components" | Wrap it in a `'use client'` module |
| Type errors on `PageProps` | Use `Promise<{...}>` for `params` and `searchParams` |
| Peer dependency conflicts with React 19 | Update the libraries, or use `overrides`/`--legacy-peer-deps` temporarily |
| Hydration mismatch | Check dates, random values, browser extensions; use `suppressHydrationWarning` sparingly |

### 13.5 Keeping current

- Subscribe to the Next.js blog and security advisories.
- Automate dependency PRs (Renovate/Dependabot) with CI.
- Keep Node on an LTS version supported by your Next.js version.
- Upgrade at least every few months; falling a major behind makes the next jump harder.

---

## 14. Learning Roadmap

A suggested path through this set of notes and beyond. Each stage builds on the last; do not skip the practice.

### Stage 1: Web and React foundations

- HTML, CSS (flexbox, grid), modern JavaScript (modules, async/await, fetch).
- TypeScript basics.
- React: components, props, state, effects, composition, forms.
- Goal: build a small React app comfortably.

### Stage 2: Next.js core

- App Router: files, layouts, pages, dynamic routes, route groups, `Link`, navigation.
- Server vs Client Components and the `'use client'` boundary.
- Styling (CSS Modules, Tailwind), `next/image`, `next/font`, metadata.
- Goal: a multi-page site with a shared layout and dynamic routes.

### Stage 3: Data and mutations

- Fetching in Server Components, caching and revalidation, `loading.tsx` and Suspense.
- Route Handlers, Server Actions, forms with `useActionState`, validation with Zod.
- A database (Postgres with Prisma or Drizzle) and an ORM.
- Goal: a CRUD app with real persistence.

### Stage 4: Auth and security

- Sessions and cookies, an auth library, authorization in a DAL, middleware.
- Security headers, CSRF considerations, secrets handling.
- Goal: users, protected routes, per-user data.

### Stage 5: Quality

- Testing: Vitest, RTL, MSW, Playwright.
- Accessibility basics and automated checks.
- Error handling: `error.tsx`, logging, monitoring.
- Goal: a CI pipeline that blocks regressions.

### Stage 6: Performance and production

- Core Web Vitals, bundle analysis, streaming, caching layers.
- i18n and SEO.
- Deployment: Vercel and Docker self-hosting, env vars, CDN.
- Goal: deploy an app with monitoring and measurable performance.

### Stage 7: Architecture and depth

- Feature-based structure, DAL, boundaries, ADRs.
- Parallel and intercepting routes, deeper caching (`use cache`, tags), Partial Prerendering.
- Edge vs Node, observability with OpenTelemetry, multi-instance cache handlers.
- Pages Router for legacy maintenance and migrations.
- Goal: lead design reviews and make informed trade-offs.

### 14.1 Resources

- Official Next.js docs and Learn course.
- React docs (react.dev), especially Server Components and Actions.
- The Next.js GitHub discussions and release notes.
- Source reading: open-source Next.js apps (for example, the official examples and commerce templates).

### 14.2 How to practice

- Build, deploy, and share each project; real deployments teach what tutorials do not.
- Read the build output and network panel for every change.
- Rebuild a feature in a different way (client fetch to Server Component, API route to Server Action) to feel the trade-offs.

---

## 15. Mini Project Ideas

Each project lists a goal and the concepts it exercises. Pick based on your current stage.

### 15.1 Personal blog with MDX

- Static generation with `generateStaticParams`, MDX content, syntax highlighting.
- Metadata, `sitemap.ts`, RSS Route Handler, Open Graph images.
- ISR or on-demand revalidation when content changes.
- Stretch: tags, search, reading time, RSS, i18n.

### 15.2 Task manager (Kanban)

- CRUD with Server Actions and `useActionState`, optimistic updates with `useOptimistic`.
- Database with Prisma or Drizzle, Zod validation.
- Drag and drop in a Client Component with persisted order.
- Stretch: realtime updates (SSE or a service), keyboard accessibility.

### 15.3 E-commerce storefront

- Product listing with search params for filters and pagination.
- Product page with static generation plus ISR for price updates.
- Cart in cookies or the database, checkout with Stripe in test mode, webhook Route Handler.
- Stretch: parallel routes for a quick-view modal using intercepting routes.

### 15.4 Authenticated dashboard

- Auth.js (or similar), role-based access in a DAL, middleware for redirects.
- Streaming charts with Suspense, tables with server-side sorting and pagination.
- Error boundaries per widget.
- Stretch: audit log, export to CSV via Route Handler.

### 15.5 Multilingual documentation site

- `[locale]` routing, middleware detection, next-intl, RTL support.
- Search with a client index built at build time.
- hreflang and localized sitemap.
- Stretch: translation-completeness CI check.

### 15.6 URL shortener

- Route Handler redirects with caching considerations, analytics events.
- Rate limiting, validation, and abuse prevention.
- Stretch: custom domains, QR codes, edge runtime for redirects.

### 15.7 Link-in-bio or portfolio generator

- Dynamic routes by username, ISR per profile, dynamic Open Graph images with `ImageResponse`.
- Image uploads to object storage with presigned URLs.
- Stretch: theme customization stored in the database.

### 15.8 SaaS starter template

- Multi-tenant model, org switcher, invitations, billing plans, feature flags.
- Everything from this note: feature folders, DAL, security headers, CI, Docker deploy, monitoring.
- Stretch: OpenTelemetry tracing, preview environments with database branches.

### 15.9 Migration exercise

- Take a small Pages Router app (or build one with `getServerSideProps` and API routes) and migrate it to the App Router incrementally, one route at a time.
- Compare bundle sizes and Lighthouse before and after.

---

## 16. Interview Questions

Short model answers to rehearse. Always explain the why and the trade-off, not only the definition.

### 16.1 Fundamentals

**What is the difference between the Pages Router and the App Router?**
The App Router (`app/`) is built on React Server Components with nested layouts, streaming, Server Actions, and per-segment loading and error files. The Pages Router (`pages/`) hydrates every page on the client and uses `getStaticProps`, `getServerSideProps`, and API routes. Both are supported and can coexist.

**What is a Server Component and what can it not do?**
A component that renders only on the server, sends no JavaScript for itself, and can access databases, secrets, and the file system directly. It cannot use state, effects, event handlers, or browser APIs.

**What does `'use client'` do?**
It marks a module as the boundary from which components and their imports are bundled for the browser and hydrated. It does not mean "client only": Client Components still pre-render on the server.

**How do you pass data between Server and Client Components?**
Server to client via serializable props (or by passing Server Components as `children`). Client to server through Server Actions or fetches. Client Components cannot import Server Components, but can render them if passed in as props.

### 16.2 Rendering and caching

**Explain static, dynamic, and streaming rendering.**
Static routes render at build time (or on revalidation) and serve from CDN. Dynamic routes render per request, triggered by request-time APIs or uncached data. Streaming sends the HTML shell immediately and fills Suspense boundaries as data resolves.

**What are the caching layers in Next.js?**
Request memoization (per render), Data Cache (fetch results), Full Route Cache (static route output), and the client Router Cache, plus HTTP and CDN caching. In Next.js 15, `fetch` and GET handlers are uncached by default.

**How do you revalidate data?**
Time-based with `revalidate` and on-demand with `revalidateTag` or `revalidatePath`, usually in Server Actions or webhook Route Handlers.

**What is Partial Prerendering?**
An approach where a static shell is prerendered and dynamic holes (inside Suspense) stream at request time, combining CDN speed with dynamic content. It is experimental in Next.js 15.

### 16.3 Data and mutations

**Server Actions versus Route Handlers?**
Server Actions are for mutations triggered from your own UI, with progressive enhancement and automatic integration with caching and forms. Route Handlers are public HTTP endpoints for third parties, webhooks, and non-UI clients. Both need authentication, authorization, and validation.

**How do you avoid request waterfalls?**
Start independent fetches in parallel with `Promise.all`, preload data, stream with Suspense, and avoid parent-child chains where the child does not truly depend on the parent's result.

**What is a Data Access Layer and why use one?**
A server-only module family that is the single place for DB and API access, enforcing authorization and returning DTOs. It prevents leaks and scattered security logic.

### 16.4 Security

**Are Server Actions secure by default?**
They have CSRF protection through POST-only and Origin checks, and arguments are serialized, but they are still public endpoints. You must authenticate, authorize, and validate input in each one.

**Where should authentication checks live?**
Optimistically in middleware for redirects, but authoritatively in the DAL, Route Handlers, and Server Actions, close to the data.

**How do you keep secrets out of the browser?**
Do not prefix with `NEXT_PUBLIC_`, import server modules with `server-only`, return DTOs, and avoid passing whole records as props.

### 16.5 Performance

**How would you improve a slow Next.js page?**
Measure first (Lighthouse, field data). Check LCP element and image handling, reduce client JS (Server Components, dynamic imports), remove waterfalls, add streaming and caching, optimize fonts and third-party scripts, then re-measure.

**What are the Core Web Vitals?**
LCP, INP, and CLS, with good thresholds of 2.5 s, 200 ms, and 0.1.

**When would you use dynamic imports?**
For heavy, below-the-fold, or interaction-triggered components such as charts, editors, and modals, and browser-only widgets with `ssr: false` inside Client Components.

### 16.6 Architecture and operations

**How do you structure a large Next.js app?**
Thin `app/` for routing and composition, feature folders containing components, queries, actions, schemas, and policies, shared UI in `components/ui`, infrastructure in `lib/`, with import boundaries enforced by lint rules.

**How do you deploy and what changes when self-hosting?**
On Vercel it is zero-config. Self-hosting uses `next start` or Docker with `output: 'standalone'`, a reverse proxy with buffering disabled for streaming, a shared cache handler for multi-instance ISR, handled TLS and compression, and your own monitoring.

**How would you migrate a Pages Router app?**
Incrementally: add `app/layout.tsx`, move providers into a client component, migrate simple routes first, convert data functions to async Server Components, replace API routes with Route Handlers or Server Actions, update routing hooks, and delete migrated pages; the two routers coexist but cannot share a URL.

**What changed in Next.js 15?**
React 19 support, async request APIs (`cookies`, `headers`, `params`, `searchParams`), uncached `fetch` and GET handlers by default, `next.config.ts`, stable Turbopack dev, the `after` API, and improved errors and hydration messages.

### 16.7 Scenario prompts to practice aloud

1. "Our product page is slow in production but fast locally. Walk me through diagnosing it."
2. "Design the architecture for a multi-tenant dashboard with role-based access."
3. "A user reports they can see another user's invoice by changing an ID. What went wrong and how do you fix it systematically?"
4. "We need the site in six languages including Arabic. What changes?"
5. "We run three replicas and users sometimes see stale content after an edit. Why, and what do you do?"

---

## Quick Cheat Sheet

| Topic | Rule of thumb |
|-------|---------------|
| Components | Server by default; `'use client'` only at interactive leaves |
| Structure | Thin `app/`, `features/<name>/{components,queries,actions,schemas}`, shared `components/ui`, `lib/` |
| Data | DAL with `server-only`, `React.cache`, authorization in the query, return DTOs |
| Mutations | Server Action: authenticate, validate (Zod), authorize, mutate, revalidate, redirect |
| Errors | Expected: return values; unexpected: throw to `error.tsx`; never wrap `redirect()` in try/catch |
| Caching (v15) | Nothing cached unless opted in; tag data, revalidate precisely |
| Security | Validate inputs, secrets server-only, HttpOnly cookies, headers and CSP, verify auth in actions |
| A11y | Semantic HTML, labels, focus, contrast, skip link, axe in CI |
| State | URL for filters, server for data, client only for UI state |
| Async APIs (v15) | `await params`, `await searchParams`, `await cookies()`, `await headers()` |
| Quality gates | Lint, types, unit, build, e2e, Lighthouse, audit |
| Upgrades | `npx @next/codemod@latest upgrade latest`, one major at a time |
| Anti-patterns | Client-everything, effect fetching, whole rows as props, middleware-only auth, sequential awaits |
| Learn in order | React, Next core, data and mutations, auth, testing, performance, deploy, architecture |

---

## Practice Questions

**1. Why should authorization be enforced in the data access layer and not only in middleware or the UI?**

<details>
<summary>Answer</summary>

Middleware and hidden UI elements can be bypassed (misconfigured matchers, direct requests to Server Actions or Route Handlers, framework bugs). Enforcing authorization next to the data, with queries scoped to the user or tenant, ensures every code path is covered and removes IDOR by construction.
</details>

**2. What is wrong with a `layout.tsx` that starts with `'use client'`?**

<details>
<summary>Answer</summary>

Everything imported into that layout and everything rendered as its descendants within the module graph is bundled for the browser, increasing JavaScript and losing Server Component benefits such as direct data access and zero client code. Keep layouts on the server and extract small client components for the interactive parts.
</details>

**3. A Server Action takes a `projectId` from the form. What checks must it perform?**

<details>
<summary>Answer</summary>

Authenticate the session, validate the input shape with a schema, verify that the current user is allowed to act on that specific project (scope the query by user or membership), then perform the mutation, revalidate relevant tags or paths, and return expected errors as values. It must not trust hidden fields or client-provided user IDs.
</details>

**4. How should expected errors differ from unexpected errors in a Server Action?**

<details>
<summary>Answer</summary>

Expected errors (validation, conflicts, not found) are returned as typed values so `useActionState` can render field-level messages. Unexpected errors (bugs, outages) are logged and allowed to reach an error boundary or are converted into a generic message; the production client only sees a digest.
</details>

**5. Why must `redirect()` be called outside a broad `try/catch`?**

<details>
<summary>Answer</summary>

`redirect()` (and `notFound()`) work by throwing special errors that Next.js intercepts. A catch block that swallows all errors would swallow the redirect. Call them after the `try` block or rethrow when the error is a control-flow error.
</details>

**6. Name four items from a Next.js security checklist.**

<details>
<summary>Answer</summary>

Validate all inputs with schemas on the server; keep secrets out of `NEXT_PUBLIC_*` and use `server-only`; set HttpOnly, Secure, SameSite session cookies and verify sessions in the DAL and actions; configure security headers and a CSP; restrict `images.remotePatterns`; rate limit auth endpoints; keep dependencies patched.
</details>

**7. What changed about request APIs and caching defaults when upgrading from Next.js 14 to 15?**

<details>
<summary>Answer</summary>

`cookies()`, `headers()`, `draftMode()`, `params`, and `searchParams` became asynchronous and must be awaited (a codemod helps). `fetch` requests and GET Route Handlers are no longer cached by default, and the client Router Cache no longer reuses page segments by default, so you opt into caching explicitly. React 19 is required for the App Router.
</details>

**8. Why keep search, filter, and pagination state in the URL?**

<details>
<summary>Answer</summary>

It keeps the page a Server Component that renders from `searchParams`, makes states shareable and bookmarkable, preserves back and forward behavior, works without client JavaScript for plain links and forms, and avoids duplicating state in the client.
</details>

**9. How do you keep a feature-based architecture from turning into a tangle?**

<details>
<summary>Answer</summary>

Give each feature a small public surface (`index.ts`), forbid deep imports across features with lint rules, depend only downward on shared UI and `lib/`, compose features at the route level, keep `app/` thin, and document decisions in ADRs.
</details>

**10. Give three accessibility practices that apply specifically to forms built with Server Actions.**

<details>
<summary>Answer</summary>

Use real `<label>` elements tied to inputs, connect error messages with `aria-describedby` and announce them with `role="alert"`, mark invalid fields with `aria-invalid`, keep native `<form action>` so it works without JavaScript, manage focus after submission, and indicate pending state accessibly (for example disabling the button and updating its text).
</details>
