# Next.js Pages Router (Legacy)

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What the Pages Router Is and Why You Still Need It](#1-what-the-pages-router-is-and-why-you-still-need-it)
2. [Project Structure and File-Based Routing](#2-project-structure-and-file-based-routing)
3. [Dynamic, Catch-All, and Optional Routes](#3-dynamic-catch-all-and-optional-routes)
4. [Linking and Navigation](#4-linking-and-navigation)
5. [Custom `_app`](#5-custom-_app)
6. [Custom `_document`](#6-custom-_document)
7. [Layouts in the Pages Router](#7-layouts-in-the-pages-router)
8. [Data Fetching Overview](#8-data-fetching-overview)
9. [getStaticProps](#9-getstaticprops)
10. [getStaticPaths](#10-getstaticpaths)
11. [getServerSideProps](#11-getserversideprops)
12. [Client-Side Data Fetching](#12-client-side-data-fetching)
13. [API Routes](#13-api-routes)
14. [Head, Metadata, Images, Fonts, and Scripts](#14-head-metadata-images-fonts-and-scripts)
15. [Middleware, Redirects, and i18n](#15-middleware-redirects-and-i18n)
16. [Errors, 404, and Loading States](#16-errors-404-and-loading-states)
17. [Pages Router vs App Router](#17-pages-router-vs-app-router)
18. [Incremental Migration Guide](#18-incremental-migration-guide)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

---

## 1. What the Pages Router Is and Why You Still Need It

The Pages Router is the original Next.js routing system, built around a `pages/` directory. Every file in it becomes a route, and each page uses special exported functions for data fetching.

The App Router (the `app/` directory, built on React Server Components) is the recommended approach for new projects in Next.js 13 and later, including 15. The Pages Router is **not deprecated**: it is still supported, still receives fixes, and runs fine with React 19 in Next.js 15. You will meet it because:

- Large existing codebases and tutorials use it.
- Some libraries and teams have not migrated.
- Some patterns (for example `getServerSideProps` plus a single data object) are simpler for certain teams.
- You can run both routers in the same project during a migration.

Understanding it also explains why the App Router was designed the way it was.

### 1.1 How rendering works in the Pages Router

- Every page component is a **Client Component** in the sense that its JavaScript is shipped to the browser and hydrated. There are no Server Components.
- The server pre-renders HTML (at build time or per request), sends it with a JSON props payload, and the browser hydrates it.
- Data fetching is done by special functions that run only on the server and return `props`.

### 1.2 Setting up a Pages Router project

```bash
npx create-next-app@latest my-app
# answer "No" to "Would you like to use App Router? (recommended)"
```

With TypeScript you get `pages/_app.tsx`, `pages/index.tsx`, `pages/api/hello.ts`, and `tsconfig.json`.

---

## 2. Project Structure and File-Based Routing

```text
my-app/
├── pages/
│   ├── _app.tsx              # custom App (wraps every page)
│   ├── _document.tsx         # custom Document (HTML skeleton)
│   ├── _error.tsx            # optional custom error page
│   ├── 404.tsx               # custom 404
│   ├── 500.tsx               # custom 500
│   ├── index.tsx             # /
│   ├── about.tsx             # /about
│   ├── blog/
│   │   ├── index.tsx         # /blog
│   │   └── [slug].tsx        # /blog/:slug
│   ├── shop/
│   │   └── [...path].tsx     # /shop/a, /shop/a/b (catch-all)
│   └── api/
│       ├── hello.ts          # /api/hello
│       └── users/[id].ts     # /api/users/:id
├── public/                   # static files
├── styles/
├── components/
├── lib/
├── middleware.ts             # still works with the Pages Router
├── next.config.ts
└── tsconfig.json
```

The Pages Router can also live under `src/pages/`.

### 2.1 Rules

- A file's path inside `pages/` is its URL.
- `index.tsx` maps to the directory root.
- Any file in `pages/` becomes a route, so shared components must live outside `pages/` (unlike the App Router, where only `page.tsx` is a route).
- Page files **must `export default`** a React component.
- Supported extensions are configured with `pageExtensions` (useful to colocate tests: `pageExtensions: ['page.tsx', 'page.ts']`).

### 2.2 A first page

```tsx
// pages/index.tsx
import type { NextPage } from 'next'

const Home: NextPage = () => {
  return (
    <main>
      <h1>Welcome</h1>
    </main>
  )
}

export default Home
```

---

## 3. Dynamic, Catch-All, and Optional Routes

### 3.1 Dynamic segments

```text
pages/post/[id].tsx           /post/1, /post/abc
pages/[user]/settings.tsx     /ada/settings
```

Read the parameter with `useRouter`:

```tsx
// pages/post/[id].tsx
import { useRouter } from 'next/router'

export default function Post() {
  const router = useRouter()
  const { id } = router.query // string | string[] | undefined
  return <p>Post: {id}</p>
}
```

Notes:

- `router.query` is empty on the first render of a statically optimized page until the router is ready (`router.isReady`). Pages using `getStaticProps` or `getServerSideProps` receive params through `context.params` instead.
- Query string values are merged into `router.query` too (`/post/1?draft=true` gives `{ id: '1', draft: 'true' }`). Route params win in a name conflict.

### 3.2 Catch-all routes

```text
pages/docs/[...slug].tsx      /docs/a, /docs/a/b/c  (not /docs)
```

```tsx
const { slug } = router.query // string[] | undefined
```

### 3.3 Optional catch-all routes

```text
pages/docs/[[...slug]].tsx    /docs, /docs/a, /docs/a/b
```

`slug` is `undefined` for `/docs`.

### 3.4 Route precedence

1. Predefined routes (`/post/create`)
2. Dynamic routes (`/post/[pid]`)
3. Catch-all routes (`/post/[...slug]`)

### 3.5 Typing params

```tsx
import type { GetStaticProps, GetStaticPaths } from 'next'

type Params = { slug: string }
```

---

## 4. Linking and Navigation

### 4.1 `next/link`

```tsx
import Link from 'next/link'

export function Nav() {
  return (
    <nav>
      <Link href="/">Home</Link>
      <Link href="/blog/hello-world">Post</Link>
      <Link href={{ pathname: '/blog/[slug]', query: { slug: 'hello' } }}>Post (object)</Link>
      <Link href="/about" prefetch={false}>About</Link>
      <Link href="/search" scroll={false}>Search</Link>
    </nav>
  )
}
```

Since Next.js 13, `<Link>` renders the `<a>` itself; do not wrap an `<a>` child (the old `legacyBehavior` pattern).

### 4.2 `useRouter` from `next/router`

```tsx
import { useRouter } from 'next/router'

export function Buttons() {
  const router = useRouter()
  return (
    <>
      <button onClick={() => router.push('/dashboard')}>Go</button>
      <button onClick={() => router.replace('/login')}>Replace</button>
      <button onClick={() => router.back()}>Back</button>
      <button onClick={() => router.reload()}>Reload</button>
      <button onClick={() => router.push({ pathname: '/search', query: { q: 'shoes' } })}>Search</button>
    </>
  )
}
```

Important: in the Pages Router, import `useRouter` from **`next/router`**. In the App Router it comes from `next/navigation` and has a different shape (no `query`, no `asPath`). Mixing them up is the most common error during a migration.

### 4.3 Router fields

| Field | Meaning |
|-------|---------|
| `pathname` | Route pattern, e.g. `/blog/[slug]` |
| `asPath` | Actual path including query, e.g. `/blog/hello?x=1` |
| `query` | Route params plus query string |
| `isReady` | True once the router has populated `query` on the client |
| `locale`, `locales`, `defaultLocale` | i18n info |
| `isFallback` | True while a `fallback: true` page is generating |
| `isPreview` | Preview mode flag |

### 4.4 Router events

```tsx
import { useEffect } from 'react'
import { useRouter } from 'next/router'

export function RouteProgress() {
  const router = useRouter()
  useEffect(() => {
    const start = (url: string) => console.log('start', url)
    const done = (url: string) => console.log('done', url)
    router.events.on('routeChangeStart', start)
    router.events.on('routeChangeComplete', done)
    router.events.on('routeChangeError', done)
    return () => {
      router.events.off('routeChangeStart', start)
      router.events.off('routeChangeComplete', done)
      router.events.off('routeChangeError', done)
    }
  }, [router])
  return null
}
```

### 4.5 Shallow routing

Change the URL without re-running data fetching:

```tsx
router.push('/products?sort=price', undefined, { shallow: true })
```

Works only for URL changes on the same page. Useful for filters and tabs.

### 4.6 `withRouter` and class components

`withRouter` from `next/router` injects `router` into class components. Hooks are preferred.

---

## 5. Custom `_app`

`pages/_app.tsx` wraps every page. It is the place for global CSS, layouts, providers, and persistent state across navigation. It runs on the server and the client for every page.

### 5.1 Basic version

```tsx
// pages/_app.tsx
import type { AppProps } from 'next/app'
import '@/styles/globals.css'

export default function MyApp({ Component, pageProps }: AppProps) {
  return <Component {...pageProps} />
}
```

`Component` is the active page and `pageProps` are the props returned by the page's data function.

### 5.2 Global CSS

In the Pages Router, global CSS can **only** be imported in `_app.tsx`. CSS Modules (`*.module.css`) and component-level styles can be imported anywhere. Third-party CSS from `node_modules` can be imported from any component since Next.js 9.5.4.

### 5.3 Providers

```tsx
// pages/_app.tsx
import type { AppProps } from 'next/app'
import { SessionProvider } from 'next-auth/react'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { useState } from 'react'

export default function MyApp({ Component, pageProps: { session, ...pageProps } }: AppProps) {
  const [queryClient] = useState(() => new QueryClient())
  return (
    <SessionProvider session={session}>
      <QueryClientProvider client={queryClient}>
        <Component {...pageProps} />
      </QueryClientProvider>
    </SessionProvider>
  )
}
```

Create stateful objects like `QueryClient` inside `useState` so each user's request on the server gets a separate instance and the object survives re-renders.

### 5.4 `getInitialProps` in `_app` (avoid)

Adding `MyApp.getInitialProps` disables Automatic Static Optimization for **every** page, so every page becomes server-rendered. Use it only if absolutely necessary. Prefer per-page data functions.

### 5.5 Reporting web vitals

```tsx
import type { NextWebVitalsMetric } from 'next/app'

export function reportWebVitals(metric: NextWebVitalsMetric) {
  console.log(metric)
}
```

### 5.6 Error boundaries

`_app` is a good place to add a React error boundary around `<Component />` for rendering errors in pages. Server errors are handled by `_error`/`500` pages (section 16).

---

## 6. Custom `_document`

`pages/_document.tsx` customizes the HTML document skeleton: `<html>`, `<head>`, and `<body>`. It renders **only on the server**, so event handlers like `onClick` do not work here, and it is not for application logic.

### 6.1 Typical `_document`

```tsx
// pages/_document.tsx
import { Html, Head, Main, NextScript } from 'next/document'

export default function Document() {
  return (
    <Html lang="en">
      <Head>
        <meta charSet="utf-8" />
        <link rel="icon" href="/favicon.ico" />
      </Head>
      <body className="antialiased">
        <Main />
        <NextScript />
      </body>
    </Html>
  )
}
```

All four components are required: `Html`, `Head`, `Main`, `NextScript`. `Head` here is from `next/document`, different from `next/head`. Use `next/head` for per-page tags and `next/document`'s `Head` for tags shared across all pages (fonts preconnect, meta charset).

### 6.2 `_app` versus `_document`

| `_app` | `_document` |
|--------|-------------|
| Runs on server and client | Runs on the server only |
| Wraps pages; layouts, providers, global CSS | Controls `<html>`, `<body>`, `<head>` structure |
| Can use hooks and state | No hooks, no event handlers |
| Re-renders on navigation | Rendered once per request |

### 6.3 Setting `lang` and `dir` dynamically

```tsx
import Document, { Html, Head, Main, NextScript, type DocumentContext } from 'next/document'

export default class MyDocument extends Document<{ locale?: string }> {
  static async getInitialProps(ctx: DocumentContext) {
    const initialProps = await Document.getInitialProps(ctx)
    return { ...initialProps, locale: ctx.locale }
  }

  render() {
    const { locale } = this.props
    return (
      <Html lang={locale ?? 'en'} dir={locale === 'ar' ? 'rtl' : 'ltr'}>
        <Head />
        <body>
          <Main />
          <NextScript />
        </body>
      </Html>
    )
  }
}
```

### 6.4 CSS-in-JS (styled-components, emotion)

`_document.getInitialProps` is where CSS-in-JS libraries collect styles during server rendering to avoid flashes of unstyled content. Follow each library's Next.js Pages Router recipe; for styled-components enable the SWC compiler option:

```ts
// next.config.ts
const nextConfig = { compiler: { styledComponents: true } }
```

---

## 7. Layouts in the Pages Router

The Pages Router has no `layout.tsx`. You build layouts with components, and persist them across navigation with a per-page `getLayout` pattern.

### 7.1 Single shared layout

```tsx
// components/layout.tsx
import type { ReactNode } from 'react'
import Link from 'next/link'

export function Layout({ children }: { children: ReactNode }) {
  return (
    <>
      <header>
        <Link href="/">Home</Link>
      </header>
      <main>{children}</main>
      <footer>© Example</footer>
    </>
  )
}
```

```tsx
// pages/_app.tsx
import type { AppProps } from 'next/app'
import { Layout } from '@/components/layout'

export default function MyApp({ Component, pageProps }: AppProps) {
  return (
    <Layout>
      <Component {...pageProps} />
    </Layout>
  )
}
```

### 7.2 Per-page layouts

```tsx
// pages/_app.tsx
import type { AppProps } from 'next/app'
import type { NextPage } from 'next'
import type { ReactElement, ReactNode } from 'react'

export type NextPageWithLayout<P = object, IP = P> = NextPage<P, IP> & {
  getLayout?: (page: ReactElement) => ReactNode
}

type AppPropsWithLayout = AppProps & { Component: NextPageWithLayout }

export default function MyApp({ Component, pageProps }: AppPropsWithLayout) {
  const getLayout = Component.getLayout ?? ((page) => page)
  return getLayout(<Component {...pageProps} />)
}
```

```tsx
// pages/dashboard/settings.tsx
import type { ReactElement } from 'react'
import { DashboardLayout } from '@/components/dashboard-layout'
import type { NextPageWithLayout } from '../_app'

const Settings: NextPageWithLayout = () => <h1>Settings</h1>

Settings.getLayout = function getLayout(page: ReactElement) {
  return <DashboardLayout>{page}</DashboardLayout>
}

export default Settings
```

Because the layout element type stays the same between two pages that use the same layout, React preserves its state (open sidebar, scroll position) during navigation. This is the Pages Router equivalent of nested layouts in the App Router.

---

## 8. Data Fetching Overview

| Function | Runs | Renders | Use when |
|----------|------|---------|----------|
| `getStaticProps` | Build time (and on revalidation) | Static HTML (SSG/ISR) | Data does not depend on the request |
| `getStaticPaths` | Build time | Which dynamic paths to generate | Dynamic routes using `getStaticProps` |
| `getServerSideProps` | Every request, on the server | HTML per request (SSR) | Data depends on request (cookies, headers) or must be fresh |
| Client-side fetch | In the browser | Client rendering after load | Private, frequently changing, or user-specific data |
| `getInitialProps` | Server and client | Legacy | Avoid in new code |

Rules common to all:

- These functions can only be exported from **page files**, not from components.
- They run on the server only; their code is removed from the client bundle, so you can use database clients and secrets inside them.
- A page cannot export both `getStaticProps` and `getServerSideProps`.
- Returned props must be JSON-serializable (no `Date`, `undefined`, `Map`, functions).

### 8.1 Automatic Static Optimization

A page with no `getServerSideProps` and no `getInitialProps` is prerendered to static HTML at build time automatically. Next shows it as `○ (Static)` in the build output. Query parameters become available only after hydration (`router.isReady`).

---

## 9. getStaticProps

Runs at build time and returns props for the page.

### 9.1 Basic example

```tsx
// pages/blog/index.tsx
import type { GetStaticProps, InferGetStaticPropsType } from 'next'

type Post = { id: string; title: string }

export const getStaticProps = (async () => {
  const res = await fetch('https://api.example.com/posts')
  const posts: Post[] = await res.json()
  return { props: { posts } }
}) satisfies GetStaticProps<{ posts: Post[] }>

export default function Blog({ posts }: InferGetStaticPropsType<typeof getStaticProps>) {
  return (
    <ul>
      {posts.map((p) => (
        <li key={p.id}>{p.title}</li>
      ))}
    </ul>
  )
}
```

### 9.2 Return values

```ts
return { props: { ... } }                       // normal
return { props: { ... }, revalidate: 60 }       // ISR: regenerate at most every 60 s
return { notFound: true }                       // render the 404 page
return { redirect: { destination: '/new', permanent: false } }
```

### 9.3 Incremental Static Regeneration (ISR)

```tsx
export const getStaticProps: GetStaticProps = async () => {
  const data = await getData()
  return { props: { data }, revalidate: 60 }
}
```

How it works:

1. Page is generated at build time.
2. Requests within 60 seconds receive the cached page.
3. The first request after 60 seconds still receives the stale page, and triggers regeneration in the background.
4. After regeneration succeeds, later requests receive the new page. If regeneration fails, the old page keeps being served.

### 9.4 On-demand revalidation

```ts
// pages/api/revalidate.ts
import type { NextApiRequest, NextApiResponse } from 'next'

export default async function handler(req: NextApiRequest, res: NextApiResponse) {
  if (req.query.secret !== process.env.REVALIDATE_SECRET) {
    return res.status(401).json({ message: 'Invalid token' })
  }
  try {
    await res.revalidate('/blog')
    return res.json({ revalidated: true })
  } catch {
    return res.status(500).send('Error revalidating')
  }
}
```

### 9.5 Context argument

```ts
export const getStaticProps: GetStaticProps = async (context) => {
  const { params, preview, previewData, locale, locales, defaultLocale } = context
  // params: dynamic route params (e.g. { slug: 'hello' })
}
```

### 9.6 Rules and tips

- Runs only on the server, never in the browser; you can read files with `fs`, call databases, and use secrets.
- Do not call your own API routes from `getStaticProps`; call the shared function directly (the API route does not exist at build time on some hosts).
- In development it runs on every request, so it feels like SSR; real behavior shows with `next build && next start`.
- Keep payloads small: all props are serialized into the page HTML as JSON.

---

## 10. getStaticPaths

Required for dynamic routes that use `getStaticProps`. It tells Next which paths to prerender.

### 10.1 Example

```tsx
// pages/blog/[slug].tsx
import type { GetStaticPaths, GetStaticProps, InferGetStaticPropsType } from 'next'

type Post = { slug: string; title: string; body: string }

export const getStaticPaths = (async () => {
  const posts: Post[] = await getAllPosts()
  return {
    paths: posts.map((p) => ({ params: { slug: p.slug } })),
    fallback: 'blocking',
  }
}) satisfies GetStaticPaths

export const getStaticProps = (async ({ params }) => {
  const post = await getPost(params!.slug as string)
  if (!post) return { notFound: true }
  return { props: { post }, revalidate: 300 }
}) satisfies GetStaticProps<{ post: Post }>

export default function PostPage({ post }: InferGetStaticPropsType<typeof getStaticProps>) {
  return (
    <article>
      <h1>{post.title}</h1>
      <div>{post.body}</div>
    </article>
  )
}
```

### 10.2 The `fallback` option

| Value | Behavior for paths not generated at build | Use when |
|-------|-------------------------------------------|----------|
| `false` | 404 | Small, fixed set of pages |
| `true` | Serve a fallback shell immediately, generate in background, then swap in (`router.isFallback` is true meanwhile) | Large sites; you want a skeleton while loading |
| `'blocking'` | Server renders on first request (like SSR), then caches for later | Large sites; no loading state needed, SEO friendly |

### 10.3 Handling `fallback: true`

```tsx
import { useRouter } from 'next/router'

export default function PostPage({ post }: { post?: Post }) {
  const router = useRouter()
  if (router.isFallback) return <p>Loading...</p>
  return <h1>{post!.title}</h1>
}
```

### 10.4 Path shapes

```ts
paths: [
  { params: { slug: 'a' } },
  { params: { slug: 'b' }, locale: 'fr' },        // with i18n
  { params: { slug: ['2025', '03', 'post'] } },    // for [...slug]
  '/blog/c',                                       // string form is also allowed
]
```

For optional catch-all (`[[...slug]]`) use `params: { slug: [] }` or `undefined` for the root.

### 10.5 Practical advice

- Prerender your most popular pages and use `fallback: 'blocking'` with `revalidate` for the long tail. This keeps build times short.
- Returning `notFound: true` from `getStaticProps` inside a fallback page gives a real 404.
- Build time grows linearly with the number of generated paths.

---

## 11. getServerSideProps

Runs on the server for **every** request. The HTML is generated per request, so TTFB depends on the function.

### 11.1 Example

```tsx
// pages/dashboard.tsx
import type { GetServerSideProps, InferGetServerSidePropsType } from 'next'
import { getSessionFromCookie } from '@/lib/session'

type Props = { user: { name: string }; orders: { id: string; total: number }[] }

export const getServerSideProps = (async ({ req, res, query, params, locale, resolvedUrl }) => {
  const session = await getSessionFromCookie(req.headers.cookie)
  if (!session) {
    return { redirect: { destination: `/login?from=${encodeURIComponent(resolvedUrl)}`, permanent: false } }
  }

  res.setHeader('Cache-Control', 'private, no-store')

  const orders = await getOrders(session.userId)
  return { props: { user: { name: session.name }, orders } }
}) satisfies GetServerSideProps<Props>

export default function Dashboard({ user, orders }: InferGetServerSidePropsType<typeof getServerSideProps>) {
  return (
    <main>
      <h1>Hello, {user.name}</h1>
      <ul>
        {orders.map((o) => (
          <li key={o.id}>{o.id}: ${o.total}</li>
        ))}
      </ul>
    </main>
  )
}
```

### 11.2 Context

| Field | Meaning |
|-------|---------|
| `req`, `res` | Node HTTP request and response (cookies, headers, set headers) |
| `params` | Dynamic route params |
| `query` | Query string plus params |
| `resolvedUrl` | Normalized URL |
| `locale`, `locales`, `defaultLocale` | i18n |
| `preview`, `previewData` | Preview mode |

### 11.3 Return values

```ts
{ props: { ... } }
{ notFound: true }
{ redirect: { destination: '/x', permanent: false } }
```

### 11.4 Caching SSR responses

```ts
res.setHeader('Cache-Control', 'public, s-maxage=60, stale-while-revalidate=300')
```

A CDN can then cache the HTML. Do not do this for personalized pages.

### 11.5 Reading cookies and setting them

```ts
import { serialize } from 'cookie'

res.setHeader('Set-Cookie', serialize('visited', '1', { path: '/', httpOnly: true, maxAge: 3600 }))
```

### 11.6 Pitfalls

- It blocks rendering until it finishes: keep it fast, parallelize fetches with `Promise.all`.
- Props must be serializable; convert dates to ISO strings.
- Do not use it for data that could be fetched on the client after first paint, if a fast shell matters more.
- Errors thrown here render the 500 page.

```ts
// Serialization fix
return { props: { createdAt: post.createdAt.toISOString() } }
```

### 11.7 Choosing among the three

```text
Is the data the same for everyone and changes rarely?        -> getStaticProps (+ revalidate)
Is the data per-user or must be fresh on every request?       -> getServerSideProps
Is it private, interactive, and can load after the shell?     -> client-side fetch (SWR, TanStack Query)
```

---

## 12. Client-Side Data Fetching

### 12.1 With `useEffect`

```tsx
import { useEffect, useState } from 'react'

export function Profile() {
  const [data, setData] = useState<{ name: string } | null>(null)
  const [error, setError] = useState<string | null>(null)

  useEffect(() => {
    const controller = new AbortController()
    fetch('/api/profile', { signal: controller.signal })
      .then((r) => (r.ok ? r.json() : Promise.reject(new Error('Failed'))))
      .then(setData)
      .catch((e) => {
        if (e.name !== 'AbortError') setError(e.message)
      })
    return () => controller.abort()
  }, [])

  if (error) return <p>Error: {error}</p>
  if (!data) return <p>Loading...</p>
  return <p>{data.name}</p>
}
```

### 12.2 With SWR (by the Next.js team)

```bash
npm install swr
```

```tsx
import useSWR from 'swr'

const fetcher = (url: string) => fetch(url).then((r) => r.json())

export function Profile() {
  const { data, error, isLoading, mutate } = useSWR<{ name: string }>('/api/profile', fetcher)
  if (error) return <p>Failed to load</p>
  if (isLoading) return <p>Loading...</p>
  return <p>{data!.name}</p>
}
```

SWR provides caching, revalidation on focus, deduplication, and retries. TanStack Query is a popular alternative.

### 12.3 Combining static and client data

```tsx
export const getStaticProps = async () => {
  const fallbackData = await getPosts()
  return { props: { fallbackData }, revalidate: 60 }
}

export default function Posts({ fallbackData }: { fallbackData: Post[] }) {
  const { data } = useSWR('/api/posts', fetcher, { fallbackData })
  return <List posts={data!} />
}
```

Fast static first paint plus live updates after hydration.

---

## 13. API Routes

Files in `pages/api/` become HTTP endpoints. They are server-only, not part of the client bundle, and run as Node.js serverless functions or on your Node server.

### 13.1 Basic handler

```ts
// pages/api/hello.ts
import type { NextApiRequest, NextApiResponse } from 'next'

type Data = { message: string }

export default function handler(req: NextApiRequest, res: NextApiResponse<Data>) {
  res.status(200).json({ message: 'Hello from the API' })
}
```

### 13.2 Methods

```ts
// pages/api/todos/index.ts
import type { NextApiRequest, NextApiResponse } from 'next'

export default async function handler(req: NextApiRequest, res: NextApiResponse) {
  switch (req.method) {
    case 'GET': {
      const todos = await todosDb.list()
      return res.status(200).json(todos)
    }
    case 'POST': {
      const { title } = req.body as { title?: string }
      if (!title) return res.status(400).json({ error: 'title is required' })
      const todo = await todosDb.create(title)
      return res.status(201).json(todo)
    }
    default:
      res.setHeader('Allow', ['GET', 'POST'])
      return res.status(405).end(`Method ${req.method} Not Allowed`)
  }
}
```

### 13.3 Dynamic API routes

```ts
// pages/api/users/[id].ts
export default async function handler(req: NextApiRequest, res: NextApiResponse) {
  const { id } = req.query // string | string[]
  const user = await getUser(String(id))
  if (!user) return res.status(404).json({ error: 'Not found' })
  res.json(user)
}
```

### 13.4 Request helpers

| Helper | Meaning |
|--------|---------|
| `req.body` | Parsed body (JSON, urlencoded, text by content type) |
| `req.query` | Query and dynamic params |
| `req.cookies` | Parsed cookies |
| `res.status(code)`, `res.json(obj)`, `res.send(body)`, `res.redirect([code,] url)`, `res.end()` | Response helpers |
| `res.setHeader(name, value)` | Headers |
| `res.revalidate(path)` | On-demand ISR |

### 13.5 Config

```ts
export const config = {
  api: {
    bodyParser: { sizeLimit: '2mb' }, // default 1mb
    // bodyParser: false,             // handle raw body yourself (webhooks, file uploads)
    responseLimit: false,
  },
}
```

Webhook signature verification (for example Stripe) requires the raw body, so disable the body parser and read the stream.

### 13.5.1 Edge API routes

```ts
export const config = { runtime: 'edge' }

export default function handler(req: Request) {
  return new Response(JSON.stringify({ ok: true }), { headers: { 'content-type': 'application/json' } })
}
```

### 13.6 Middleware-like wrappers

There is no per-route middleware chain, so write wrappers:

```ts
import type { NextApiHandler } from 'next'

export const withAuth = (handler: NextApiHandler): NextApiHandler => async (req, res) => {
  const session = await getSessionFromCookie(req.headers.cookie)
  if (!session) return res.status(401).json({ error: 'Unauthorized' })
  ;(req as any).user = session
  return handler(req, res)
}

export default withAuth(async (req, res) => {
  res.json({ ok: true })
})
```

### 13.7 CORS

```ts
export default function handler(req: NextApiRequest, res: NextApiResponse) {
  res.setHeader('Access-Control-Allow-Origin', 'https://app.example.com')
  res.setHeader('Access-Control-Allow-Methods', 'GET,POST,OPTIONS')
  res.setHeader('Access-Control-Allow-Headers', 'Content-Type, Authorization')
  if (req.method === 'OPTIONS') return res.status(204).end()
  // ...
}
```

### 13.8 API routes vs Route Handlers

| API routes (Pages) | Route Handlers (App) |
|--------------------|----------------------|
| `pages/api/x.ts`, one default export | `app/api/x/route.ts`, named exports per method |
| Node `req`/`res` | Web `Request`/`Response` |
| `req.body` auto-parsed | `await request.json()` |
| `res.status(200).json()` | `Response.json(data, { status: 200 })` |

### 13.9 Should you fetch your own API from `getServerSideProps`?

No. Extract the logic into a function in `lib/` and import it in both the API route and the page function. A network hop to yourself wastes time and complicates auth.

### 13.10 Security

Validate input (for example with Zod), check authentication and authorization in every handler, rate limit public endpoints, and never trust `req.body` types.

---

## 14. Head, Metadata, Images, Fonts, and Scripts

### 14.1 `next/head`

```tsx
import Head from 'next/head'

export default function About() {
  return (
    <>
      <Head>
        <title>About us | Example</title>
        <meta name="description" content="Who we are" />
        <meta property="og:title" content="About us" />
        <meta property="og:image" content="https://example.com/og.png" />
        <link rel="canonical" href="https://example.com/about" />
      </Head>
      <h1>About</h1>
    </>
  )
}
```

Tips:

- Use a `key` on tags that may repeat (`<meta key="og:title" ... />`) so later `Head` instances can override earlier ones (for example `_app` defaults overridden by a page).
- `title` should contain a single string, not several children: ``<title>{`${name} | Site`}</title>``.
- `next/head` is client-side metadata management done during render; it has no equivalent `metadata` export like the App Router.
- `<title>` and others must be direct children of `Head` (or fragments), not wrapped in custom components.

### 14.2 Reusable SEO component

```tsx
// components/seo.tsx
import Head from 'next/head'

type Props = { title: string; description?: string; image?: string; path?: string }

export function Seo({ title, description, image, path = '' }: Props) {
  const url = `https://example.com${path}`
  return (
    <Head>
      <title>{title}</title>
      {description && <meta name="description" content={description} />}
      <link rel="canonical" href={url} />
      <meta key="og:title" property="og:title" content={title} />
      {image && <meta key="og:image" property="og:image" content={image} />}
    </Head>
  )
}
```

### 14.3 `next/image`

```tsx
import Image from 'next/image'
import hero from '@/public/hero.jpg'

<Image src={hero} alt="Hero" priority placeholder="blur" sizes="100vw" />
<Image src="https://cdn.example.com/a.jpg" alt="" width={600} height={400} />
```

The same `next/image` component works in both routers (since Next.js 13 it is the former `next/future/image`).

### 14.4 Fonts

`next/font` works in the Pages Router too; apply it in `_app`:

```tsx
// pages/_app.tsx
import { Inter } from 'next/font/google'
import type { AppProps } from 'next/app'

const inter = Inter({ subsets: ['latin'] })

export default function MyApp({ Component, pageProps }: AppProps) {
  return (
    <main className={inter.className}>
      <Component {...pageProps} />
    </main>
  )
}
```

Because portals and modals render outside `<main>`, you may need to put the font class on `<body>` using a style tag or by setting a CSS variable via the `variable` option on a wrapper in `_app` plus `_document`.

### 14.5 `next/script`

```tsx
import Script from 'next/script'

export default function Page() {
  return (
    <>
      <Script src="https://example.com/widget.js" strategy="lazyOnload" />
      <h1>Page</h1>
    </>
  )
}
```

`beforeInteractive` scripts must be placed in `_document`; other strategies can be used in any page or `_app`.

### 14.6 Static files and `public/`

Files in `public/` are served from the root: `public/logo.png` is `/logo.png`.

---

## 15. Middleware, Redirects, and i18n

### 15.1 Middleware

`middleware.ts` at the project root (or `src/`) works with the Pages Router the same as with the App Router. See the earlier middleware note for matchers, rewrites, and redirects.

### 15.2 Redirects, rewrites, and headers in config

```ts
// next.config.ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  async redirects() {
    return [{ source: '/old', destination: '/new', permanent: true }]
  },
  async rewrites() {
    return [{ source: '/api/v1/:path*', destination: 'https://backend.example.com/:path*' }]
  },
}

export default nextConfig
```

### 15.3 Built-in i18n routing

Unlike the App Router, the Pages Router has an `i18n` option that handles locale-prefixed routing and detection for you:

```ts
// next.config.ts
const nextConfig: NextConfig = {
  i18n: {
    locales: ['en', 'fr', 'ar'],
    defaultLocale: 'en',
    localeDetection: true,
    // domains: [{ domain: 'example.fr', defaultLocale: 'fr' }],
  },
}
```

Pages then receive `locale` in `useRouter()` and in data functions. `<Link href="/about" locale="fr">` switches locale. Translation loading is still up to you (`next-i18next`, `next-intl`). When migrating to the App Router, this option is no longer available, so plan to reimplement locale routing with `[locale]` and middleware.

### 15.4 Preview mode

Preview mode lets editors view draft content from a CMS on statically generated pages.

```ts
// pages/api/preview.ts
import type { NextApiRequest, NextApiResponse } from 'next'

export default function handler(req: NextApiRequest, res: NextApiResponse) {
  if (req.query.secret !== process.env.PREVIEW_SECRET) return res.status(401).end()
  res.setPreviewData({})            // sets cookies that bypass the static cache
  res.redirect(String(req.query.slug ?? '/'))
}
```

```ts
// pages/api/exit-preview.ts
export default function handler(_req: NextApiRequest, res: NextApiResponse) {
  res.clearPreviewData()
  res.redirect('/')
}
```

In `getStaticProps`, `context.preview` is true while in preview mode, so you can fetch draft content. App Router uses Draft Mode (`draftMode()`) for the same purpose.

---

## 16. Errors, 404, and Loading States

### 16.1 Custom 404

```tsx
// pages/404.tsx  (statically generated; cannot use getServerSideProps)
import Link from 'next/link'

export default function NotFound() {
  return (
    <main>
      <h1>Page not found</h1>
      <Link href="/">Go home</Link>
    </main>
  )
}
```

### 16.2 Custom 500

```tsx
// pages/500.tsx
export default function ServerError() {
  return <h1>Something went wrong on our side</h1>
}
```

### 16.3 `_error.tsx`

A single page for all unhandled errors when you need access to the status code or want to report errors:

```tsx
// pages/_error.tsx
import type { NextPageContext } from 'next'

function ErrorPage({ statusCode }: { statusCode?: number }) {
  return <p>{statusCode ? `A ${statusCode} error occurred on the server` : 'An error occurred on the client'}</p>
}

ErrorPage.getInitialProps = ({ res, err }: NextPageContext) => {
  const statusCode = res ? res.statusCode : err ? (err as any).statusCode : 404
  return { statusCode }
}

export default ErrorPage
```

`404.tsx` and `500.tsx` take priority for their status codes.

### 16.4 Loading states

There is no `loading.tsx`. Use:

- `router.isFallback` for `fallback: true` pages.
- Router events to show a top progress bar on navigation.
- Client-side data libraries' `isLoading` flags.
- Skeleton components.

React 18+ Suspense works for client-side lazy loading and data libraries in the Pages Router, but without the server streaming model of the App Router.

### 16.5 Error boundaries

React error boundaries are still class components (or use `react-error-boundary`). Wrap `<Component />` in `_app` to catch render errors and show fallbacks.

---

## 17. Pages Router vs App Router

### 17.1 Side-by-side

| Concern | Pages Router | App Router |
|---------|--------------|------------|
| Directory | `pages/` | `app/` |
| Route file | Any file in `pages/` | `page.tsx` (and `route.ts`) |
| Component model | All components are client-hydrated | Server Components by default, `'use client'` opt-in |
| Layouts | `_app` plus custom `getLayout` | Nested `layout.tsx`, preserved state, partial rendering |
| Data fetching | `getStaticProps`, `getServerSideProps`, `getStaticPaths` | `async` components with `fetch`/DB calls directly |
| Static vs dynamic | Per page, by data function | Per route segment and per fetch; dynamic APIs opt-in |
| ISR | `revalidate` in `getStaticProps` | `revalidate` export, `next.revalidate`, tags |
| Loading UI | Manual | `loading.tsx` plus Suspense streaming |
| Error UI | `_error`, `404`, `500` | `error.tsx`, `not-found.tsx`, `global-error.tsx` |
| API | `pages/api` with `req`/`res` | `route.ts` with Web `Request`/`Response` |
| Mutations | API route plus client `fetch` | Server Actions |
| Head/metadata | `next/head` | `metadata` object, `generateMetadata` |
| `useRouter` | `next/router` | `next/navigation` (`useRouter`, `usePathname`, `useSearchParams`, `useParams`) |
| i18n | Built-in `i18n` config | Manual `[locale]` routing or libraries |
| Streaming | Limited | Native with Suspense |
| Bundle size | Whole page JS shipped | Server Components add no client JS |
| Global CSS | Only in `_app` | Any layout or component |
| Shared route state | Query/context | Layouts, parallel and intercepting routes |
| Middleware | Supported | Supported |

### 17.2 Same task in both routers

Pages Router:

```tsx
// pages/products/[id].tsx
import type { GetServerSideProps, InferGetServerSidePropsType } from 'next'
import Head from 'next/head'

export const getServerSideProps = (async ({ params }) => {
  const product = await getProduct(params!.id as string)
  if (!product) return { notFound: true }
  return { props: { product } }
}) satisfies GetServerSideProps<{ product: Product }>

export default function ProductPage({ product }: InferGetServerSidePropsType<typeof getServerSideProps>) {
  return (
    <>
      <Head><title>{product.name}</title></Head>
      <h1>{product.name}</h1>
    </>
  )
}
```

App Router:

```tsx
// app/products/[id]/page.tsx
import { notFound } from 'next/navigation'
import type { Metadata } from 'next'

export async function generateMetadata({ params }: { params: Promise<{ id: string }> }): Promise<Metadata> {
  const { id } = await params
  const product = await getProduct(id)
  return { title: product?.name }
}

export default async function ProductPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params
  const product = await getProduct(id)
  if (!product) notFound()
  return <h1>{product.name}</h1>
}
```

### 17.3 Mental model shift

| Pages Router thought | App Router thought |
|----------------------|--------------------|
| "Fetch at the page, pass props down" | "Fetch where the data is used, on the server; dedupe with cache" |
| "Everything hydrates" | "Only interactive leaves hydrate" |
| "One data function per page" | "Many async components, streamed independently" |
| "API route for every mutation" | "Server Action for mutations from forms" |

### 17.4 Version notes for Next.js 15

- Both routers are supported; React 19 is supported in both (the Pages Router with React 18 still works, though App Router uses the React canary bundled with Next).
- In the App Router, `params` and `searchParams` are Promises (Next.js 15). In the Pages Router, `context.params` and `router.query` stay as plain objects.
- `next/router` (Pages) and `next/navigation` (App) are different modules.
- A shared `pages/` plus `app/` project works, but one URL cannot be defined by both routers (build error for conflicting routes).

### 17.5 When to stay on the Pages Router

- A stable large app with tests and no need for server components.
- Heavy reliance on libraries that assume the old model.
- A team without time to retrain.
- Built-in i18n routing that you do not want to rebuild.

New features and optimizations (Server Components, Server Actions, Partial Prerendering, `use cache`) arrive in the App Router, so plan to migrate over time for new work.

---

## 18. Incremental Migration Guide

Next.js supports both routers at once, so you can migrate one route at a time.

### 18.1 Prerequisites

1. Upgrade to a current Next.js and React (use the upgrade codemods).
2. Make sure Node, TypeScript, and ESLint configs are current.
3. Run the existing test suite and record a baseline.
4. Decide what you will do about i18n, auth, and global state libraries.

```bash
npx @next/codemod@latest upgrade latest
```

### 18.2 Step 1: create the root layout

Create `app/layout.tsx` to replace `_app.tsx` and `_document.tsx`.

```tsx
// app/layout.tsx
import type { Metadata } from 'next'
import { Inter } from 'next/font/google'
import './globals.css'
import { Providers } from './providers'

const inter = Inter({ subsets: ['latin'] })

export const metadata: Metadata = {
  title: { default: 'Example', template: '%s | Example' },
}

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body className={inter.className}>
        <Providers>{children}</Providers>
      </body>
    </html>
  )
}
```

Move global CSS imports from `_app` into this layout (or keep importing them in `_app` for Pages routes still in use, and import the same file from the layout).

### 18.3 Step 2: move client providers

Context providers need `'use client'`.

```tsx
// app/providers.tsx
'use client'

import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { useState } from 'react'

export function Providers({ children }: { children: React.ReactNode }) {
  const [client] = useState(() => new QueryClient())
  return <QueryClientProvider client={client}>{children}</QueryClientProvider>
}
```

### 18.4 Step 3: migrate one simple route first

Pick a low-risk static page such as `/about`.

1. Create `app/about/page.tsx`.
2. Copy the JSX; convert `next/head` to a `metadata` export.
3. Delete `pages/about.tsx` (the same URL cannot exist in both).
4. Test.

### 18.5 Step 4: convert data fetching

| From | To |
|------|----|
| `getStaticProps` | An `async` Server Component with `fetch` (cached) or a DB call; `export const revalidate = N` for ISR |
| `getStaticPaths` | `generateStaticParams` plus `dynamicParams` (`fallback: false` becomes `dynamicParams = false`; `true` or `'blocking'` become `dynamicParams = true`) |
| `getServerSideProps` | An `async` Server Component that calls `cookies()`/`headers()` or `fetch(..., { cache: 'no-store' })`, or `export const dynamic = 'force-dynamic'` |
| `notFound: true` | `notFound()` |
| `redirect: {...}` | `redirect('/path')` |
| `context.params` | `await params` |
| `context.query` | `await searchParams` |
| `context.req.cookies` | `await cookies()` |
| `getInitialProps` | Remove; use Server Components |

Before:

```tsx
export const getStaticProps = (async () => {
  const posts = await getPosts()
  return { props: { posts }, revalidate: 60 }
}) satisfies GetStaticProps

export default function Blog({ posts }) {
  return <PostList posts={posts} />
}
```

After:

```tsx
// app/blog/page.tsx
export const revalidate = 60

export default async function Blog() {
  const posts = await getPosts()
  return <PostList posts={posts} />
}
```

### 18.6 Step 5: split interactive parts into Client Components

If the old page used `useState`, `useEffect`, or event handlers, either mark the file `'use client'` (easiest first step) or, better, keep the page a Server Component and extract the interactive piece:

```tsx
// app/blog/[slug]/page.tsx  (Server Component)
import { LikeButton } from './like-button'

export default async function Post({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params
  const post = await getPost(slug)
  return (
    <article>
      <h1>{post.title}</h1>
      <LikeButton postId={post.id} initialLikes={post.likes} />
    </article>
  )
}
```

```tsx
// app/blog/[slug]/like-button.tsx
'use client'
// ...
```

### 18.7 Step 6: update routing hooks

| Pages | App |
|-------|-----|
| `import { useRouter } from 'next/router'` | `import { useRouter } from 'next/navigation'` |
| `router.query.id` | `useParams<{ id: string }>()` |
| `router.query.q` | `useSearchParams().get('q')` (wrap in `Suspense`) |
| `router.pathname`, `router.asPath` | `usePathname()` (and `useSearchParams` for the query) |
| `router.events` | No events; use `usePathname`/`useSearchParams` effects or libraries like `nextjs-toploader` |
| `router.isReady`, `router.isFallback` | Not needed |
| `router.locale` | Your own locale param or library |
| `router.push('/x', undefined, { shallow: true })` | `window.history.pushState` or `router.push` (the App Router integrates `pushState` with `useSearchParams`) |

### 18.8 Step 7: convert API routes

Route Handlers can coexist with `pages/api` while you migrate (they cannot share the same path).

```ts
// pages/api/todos.ts  ->  app/api/todos/route.ts
import { NextResponse } from 'next/server'

export async function GET() {
  return NextResponse.json(await todosDb.list())
}

export async function POST(request: Request) {
  const { title } = await request.json()
  if (!title) return NextResponse.json({ error: 'title is required' }, { status: 400 })
  return NextResponse.json(await todosDb.create(title), { status: 201 })
}
```

For form-driven mutations, consider Server Actions instead of a route plus `fetch`.

### 18.9 Step 8: replace special files

| Pages | App |
|-------|-----|
| `_app.tsx` | `app/layout.tsx` plus client `providers.tsx` |
| `_document.tsx` | `app/layout.tsx` (`<html>`, `<body>`) |
| `404.tsx` | `app/not-found.tsx` |
| `500.tsx`, `_error.tsx` | `app/error.tsx`, `app/global-error.tsx` |
| `next/head` | `metadata` / `generateMetadata` |
| `getLayout` pattern | Nested `layout.tsx` files |
| Loading UI by hand | `loading.tsx` and `<Suspense>` |
| `next/legacy/image` | `next/image` |

### 18.10 Step 9: gotchas

- **Route conflicts**: a path cannot exist in both `pages/` and `app/`; the build fails. Migrate and delete in the same commit.
- **Two bundles**: the two routers do not share a client-side navigation state. Navigating between a Pages route and an App route performs a full page load (hard navigation).
- **Global CSS**: import global CSS in `app/layout.tsx` for App routes, and keep it imported in `_app` for remaining Pages routes.
- **Context**: providers in `_app` do not wrap App Router routes. Recreate them in `app/layout.tsx`.
- **i18n**: the Pages `i18n` config does not apply to `app/`. Build `[locale]` routing for migrated routes.
- **Non-serializable props**: Server to Client Component props must be serializable; functions cannot cross unless they are Server Actions.
- **Third-party libraries**: those that use hooks or browser APIs need a `'use client'` wrapper file when imported by Server Components. Check library docs for RSC support.
- **Environment**: `process.env` rules are the same; `NEXT_PUBLIC_` still applies.
- **Auth**: libraries need App Router-compatible helpers (for example `auth()` from Auth.js instead of `getServerSession` in data functions).
- **Data fetching defaults**: in the App Router (v15), `fetch` is not cached by default; add `revalidate` or `cache: 'force-cache'` where Pages `getStaticProps` gave you static data for free.
- **Testing**: async Server Components are tested with e2e rather than React Testing Library.

### 18.11 Migration order that works

1. Foundation: root layout, providers, fonts, global CSS.
2. Static marketing pages (lowest risk).
3. Read-only dynamic pages (blog, product details).
4. Pages with forms and mutations (Server Actions).
5. Authenticated areas (after auth library is ready).
6. API routes to Route Handlers.
7. Delete `pages/` and remove `_app`/`_document` when empty.
8. Remove Pages-only dependencies (`next-i18next`, legacy CSS-in-JS config).

### 18.12 Verifying each step

- Run `next build` and review the route table.
- Compare Lighthouse and bundle size before and after.
- Run e2e smoke tests on each migrated route.
- Deploy to a preview and compare visually.
- Ship migrated routes gradually, keeping rollbacks easy.

---

## Quick Cheat Sheet

| Task | Pages Router way |
|------|------------------|
| Route | File in `pages/`, `export default` component |
| Dynamic | `[id].tsx`, `[...slug].tsx`, `[[...slug]].tsx` |
| Params | `useRouter().query` or `context.params` |
| Link | `<Link href="/x">` (no child `<a>`) |
| Navigate | `useRouter()` from `next/router`: `push`, `replace`, `back` |
| Global wrapper | `pages/_app.tsx` (global CSS only here) |
| HTML shell | `pages/_document.tsx` (`Html`, `Head`, `Main`, `NextScript`) |
| Layout | Wrap in `_app` or `Page.getLayout` |
| Static data | `getStaticProps` (+ `revalidate` for ISR) |
| Static paths | `getStaticPaths` with `fallback` (false, true, or 'blocking') |
| Per-request data | `getServerSideProps` |
| Client data | SWR or TanStack Query |
| API | `pages/api/*.ts`, `(req, res)` |
| Head tags | `next/head` |
| 404 / 500 | `pages/404.tsx`, `pages/500.tsx`, `pages/_error.tsx` |
| i18n | `i18n` in `next.config` |
| Types | `GetStaticProps`, `GetServerSideProps`, `InferGetStaticPropsType`, `NextApiRequest`, `NextApiResponse` |
| Migrate | Add `app/layout.tsx`, move one route at a time, delete the old page file |

---

## Practice Questions

**1. What are the differences between `getStaticProps`, `getServerSideProps`, and client-side fetching, and when do you choose each?**

<details>
<summary>Answer</summary>

`getStaticProps` runs at build time (and on revalidation) and produces static HTML, best for data that is the same for everyone and rarely changes. `getServerSideProps` runs on every request on the server, best for per-request or always-fresh data such as authenticated pages. Client-side fetching runs in the browser after load, best for private, highly dynamic, or non-SEO data, typically with SWR or TanStack Query.
</details>

**2. What is `fallback` in `getStaticPaths` and what are its three values?**

<details>
<summary>Answer</summary>

It controls pages not generated at build time. `false` returns 404, `true` serves a fallback shell (`router.isFallback`) while generating in the background, and `'blocking'` server-renders on the first request then caches the page.
</details>

**3. What is the difference between `_app.tsx` and `_document.tsx`?**

<details>
<summary>Answer</summary>

`_app` wraps every page on both server and client and is used for layouts, providers, and global CSS; it can use hooks. `_document` defines the HTML skeleton (`Html`, `Head`, `Main`, `NextScript`), renders only on the server, and cannot use hooks or event handlers.
</details>

**4. Why must props returned from `getServerSideProps` be JSON-serializable, and how do you handle a `Date`?**

<details>
<summary>Answer</summary>

Props are embedded in the HTML as JSON and re-read on the client for hydration, so values like `Date`, `Map`, functions, and `undefined` are not allowed. Convert dates to ISO strings (or timestamps) on the server and parse them in the component.
</details>

**5. How does ISR work in the Pages Router?**

<details>
<summary>Answer</summary>

Return `revalidate: N` from `getStaticProps`. The page is built statically, served from cache, and after N seconds the next request still gets the stale page while regeneration runs in the background; later requests receive the new version. If regeneration fails the old page remains. You can also trigger it with `res.revalidate(path)` from an API route.
</details>

**6. How do you implement persistent per-page layouts in the Pages Router?**

<details>
<summary>Answer</summary>

Give pages a `getLayout` static property that wraps the page in a layout component, and in `_app` call `Component.getLayout ?? (page => page)`. Because the layout element stays the same across navigations between pages that share it, React preserves its state.
</details>

**7. Which `useRouter` do you import in each router and why does it matter?**

<details>
<summary>Answer</summary>

Pages Router uses `next/router` with `query`, `pathname`, `asPath`, `events`, and `isReady`. App Router uses `next/navigation`, whose `useRouter` only has methods like `push`, `replace`, `back`, `refresh`, and `prefetch`, with separate hooks `usePathname`, `useSearchParams`, and `useParams`. Importing the wrong one causes runtime errors or missing properties.
</details>

**8. Map `getStaticProps`, `getStaticPaths`, and `getServerSideProps` to their App Router equivalents.**

<details>
<summary>Answer</summary>

`getStaticProps` becomes an async Server Component with cached `fetch` or `export const revalidate`. `getStaticPaths` becomes `generateStaticParams` with `dynamicParams`. `getServerSideProps` becomes an async Server Component using dynamic APIs (`cookies()`, `headers()`), `cache: 'no-store'`, or `dynamic = 'force-dynamic'`.
</details>

**9. Can `pages/` and `app/` coexist, and what happens when the same URL exists in both?**

<details>
<summary>Answer</summary>

Yes, they can coexist for incremental migration. A URL defined in both routers is a build error, so migrate a route and delete the old file at the same time. Navigation between the two routers is a full page load, and layouts or providers from one do not wrap the other.
</details>

**10. Why should `getServerSideProps` not call your own `/api` route?**

<details>
<summary>Answer</summary>

It adds an unnecessary network hop, may fail at build time or in environments where the API is not reachable, and complicates auth. Extract the shared logic into a function in `lib/` and call it from both the page data function and the API route.
</details>
