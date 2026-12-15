# Next.js Performance Optimization

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Performance Matters and How It Is Measured](#1-why-performance-matters-and-how-it-is-measured)
2. [Core Web Vitals in Next.js](#2-core-web-vitals-in-nextjs)
3. [Bundle Analysis](#3-bundle-analysis)
4. [Dynamic Imports and Lazy Loading](#4-dynamic-imports-and-lazy-loading)
5. [Server Components Mean Less JavaScript](#5-server-components-mean-less-javascript)
6. [Image Optimization](#6-image-optimization)
7. [Font Optimization](#7-font-optimization)
8. [Script Optimization and Third-Party Scripts](#8-script-optimization-and-third-party-scripts)
9. [Caching Layers](#9-caching-layers)
10. [Streaming and Suspense](#10-streaming-and-suspense)
11. [Prefetch Control](#11-prefetch-control)
12. [Avoiding Waterfalls](#12-avoiding-waterfalls)
13. [Rendering Strategy Choices](#13-rendering-strategy-choices)
14. [React Compiler](#14-react-compiler)
15. [Lighthouse and Real-User Monitoring](#15-lighthouse-and-real-user-monitoring)
16. [Performance Checklist](#16-performance-checklist)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

---

## 1. Why Performance Matters and How It Is Measured

A slow site loses users, conversions, and search ranking. Performance is not one number; it is how the page feels while loading, while you interact with it, and while it moves around.

There are two kinds of data:

| Kind | Source | Good for |
|------|--------|----------|
| Lab data | Lighthouse, DevTools, WebPageTest | Reproducible debugging, CI checks |
| Field data (RUM) | Real users via Chrome UX Report, `web-vitals`, Vercel Analytics | What users actually experience |

Rule of thumb: use lab data to find and fix problems, use field data to decide whether the problem matters.

Next.js helps by default:

- Automatic code splitting per route.
- Server Components that ship no JS for non-interactive parts.
- `next/image`, `next/font`, `next/script`, `next/link` prefetching.
- Several caching layers.
- Streaming with Suspense.

Most performance work in the App Router is about not undoing those defaults.

---

## 2. Core Web Vitals in Next.js

Core Web Vitals are the three metrics Google uses for page experience.

| Metric | Measures | Good threshold |
|--------|----------|----------------|
| LCP (Largest Contentful Paint) | Loading: when the biggest visible element renders | 2.5 s or less |
| INP (Interaction to Next Paint) | Responsiveness: delay between input and next paint | 200 ms or less |
| CLS (Cumulative Layout Shift) | Visual stability: unexpected movement | 0.1 or less |

Supporting metrics: TTFB (server response), FCP (first paint of content), TBT (lab proxy for INP).

### 2.1 What typically hurts each metric

- LCP: slow server response, large unoptimized hero image, render-blocking fonts, client-side data fetching before the main content.
- INP: large client bundles, long main-thread tasks, heavy re-renders, expensive event handlers.
- CLS: images without dimensions, late-loading fonts that swap, ads or banners injected above content.

### 2.2 Reporting vitals with `useReportWebVitals`

```tsx
// app/_components/web-vitals.tsx
'use client'

import { useReportWebVitals } from 'next/web-vitals'

export function WebVitals() {
  useReportWebVitals((metric) => {
    // metric: { id, name, value, rating, delta, navigationType }
    const body = JSON.stringify(metric)
    // sendBeacon survives page unload
    if (navigator.sendBeacon) {
      navigator.sendBeacon('/api/vitals', body)
    } else {
      fetch('/api/vitals', { body, method: 'POST', keepalive: true })
    }
  })
  return null
}
```

```tsx
// app/layout.tsx
import { WebVitals } from './_components/web-vitals'

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <WebVitals />
        {children}
      </body>
    </html>
  )
}
```

```ts
// app/api/vitals/route.ts
export async function POST(request: Request) {
  const metric = await request.json()
  console.log('[vitals]', metric.name, metric.value, metric.rating)
  return new Response(null, { status: 204 })
}
```

### 2.3 Instrumentation client (Next.js 15.3+)

Newer Next.js versions support an `instrumentation-client.ts` file at the project root that runs before the app becomes interactive. It is a good place for analytics and performance marks.

```ts
// instrumentation-client.ts
performance.mark('app-init')

export function onRouterTransitionStart(url: string, navigationType: 'push' | 'replace' | 'traverse') {
  performance.mark(`nav-start:${url}`)
}
```

---

## 3. Bundle Analysis

You cannot shrink what you cannot see. Start by measuring what you ship.

### 3.1 `@next/bundle-analyzer`

```bash
npm install -D @next/bundle-analyzer
```

```ts
// next.config.ts
import type { NextConfig } from 'next'
import bundleAnalyzer from '@next/bundle-analyzer'

const withBundleAnalyzer = bundleAnalyzer({
  enabled: process.env.ANALYZE === 'true',
})

const nextConfig: NextConfig = {}

export default withBundleAnalyzer(nextConfig)
```

```bash
ANALYZE=true npm run build
```

This opens treemaps for client, server, and edge bundles. Look at the client one first.

### 3.2 Reading the build output

`next build` prints a route table with "First Load JS" per route. Watch for:

- A shared chunk that keeps growing.
- A single route with a much bigger First Load JS than its siblings.
- Libraries you did not expect (moment locales, full lodash, icon packs).

### 3.3 Turbopack bundle analysis

Next.js 15 builds still use webpack by default, while `next dev --turbopack` is stable for development. Check the current docs for the experimental Turbopack-based analyzer in newer 15.x/16 releases; the webpack analyzer above works reliably today.

### 3.4 Common bundle fixes

| Problem | Fix |
|---------|-----|
| Huge library for one function | Import the function directly, or replace the library |
| Moment.js | Use `date-fns` or `Intl.DateTimeFormat` |
| Icon library imports everything | Use `optimizePackageImports` |
| Duplicate versions of one package | `npm dedupe`, check lockfile |
| Chart or editor on every page | Dynamic import where used |

```ts
// next.config.ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  experimental: {
    optimizePackageImports: ['lucide-react', '@mui/icons-material', 'lodash-es'],
  },
}

export default nextConfig
```

Many popular packages (lucide-react, date-fns, lodash-es, and others) are already optimized by default.

### 3.4.1 Server-only packages

Keep heavy server libraries out of the client bundle with `server-only`:

```ts
// lib/db.ts
import 'server-only'
import { Pool } from 'pg'

export const pool = new Pool({ connectionString: process.env.DATABASE_URL })
```

If a Client Component ever imports this file, the build fails instead of silently bundling it.

---

## 4. Dynamic Imports and Lazy Loading

A dynamic import splits a module into its own chunk that loads on demand.

### 4.1 `next/dynamic`

```tsx
// app/dashboard/page.tsx
import dynamic from 'next/dynamic'

const RevenueChart = dynamic(() => import('./revenue-chart'), {
  loading: () => <p>Loading chart...</p>,
})

export default function DashboardPage() {
  return (
    <main>
      <h1>Dashboard</h1>
      <RevenueChart />
    </main>
  )
}
```

### 4.2 Disabling SSR for browser-only code

`ssr: false` is only allowed inside Client Components in the App Router.

```tsx
// app/map/map-loader.tsx
'use client'

import dynamic from 'next/dynamic'

const Map = dynamic(() => import('./leaflet-map'), {
  ssr: false,
  loading: () => <div style={{ height: 400 }}>Loading map...</div>,
})

export function MapLoader() {
  return <Map />
}
```

Use it for components that touch `window` at import time (maps, some editors, canvas libs). Reserve space for the placeholder to prevent CLS.

### 4.3 Loading on interaction

Load code only when the user asks for it:

```tsx
'use client'

import { useState } from 'react'
import dynamic from 'next/dynamic'

const Modal = dynamic(() => import('./heavy-modal'))

export function OpenModalButton() {
  const [open, setOpen] = useState(false)
  return (
    <>
      <button onClick={() => setOpen(true)}>Open</button>
      {open && <Modal onClose={() => setOpen(false)} />}
    </>
  )
}
```

### 4.4 Loading a library on demand

```tsx
'use client'

export function ExportButton({ rows }: { rows: unknown[] }) {
  async function handleClick() {
    const { utils, writeFile } = await import('xlsx')
    const ws = utils.json_to_sheet(rows)
    const wb = utils.book_new()
    utils.book_append_sheet(wb, ws, 'Data')
    writeFile(wb, 'export.xlsx')
  }
  return <button onClick={handleClick}>Export</button>
}
```

The spreadsheet library is downloaded only when the button is clicked.

### 4.5 `React.lazy` and Suspense

`React.lazy` works too, but `next/dynamic` composes better with SSR and preloading. For Server Components, a plain `import` of a Client Component already splits the client chunk; you rarely need to lazy-load from the server side.

### 4.6 When not to lazy load

- Above-the-fold content that is needed for LCP.
- Tiny components (the extra request costs more than it saves).
- Anything that causes a visible pop-in without a placeholder of the same size.

---

## 5. Server Components Mean Less JavaScript

In the App Router, every component is a Server Component unless it has `'use client'`. Server Components send rendered output, not their code, to the browser.

### 5.1 Heavy libraries stay on the server

```tsx
// app/blog/[slug]/page.tsx  (Server Component)
import { marked } from 'marked'
import sanitizeHtml from 'sanitize-html'
import { getPost } from '@/lib/posts'

export default async function PostPage({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params
  const post = await getPost(slug)
  const html = sanitizeHtml(await marked.parse(post.markdown))
  return <article dangerouslySetInnerHTML={{ __html: html }} />
}
```

`marked` and `sanitize-html` never reach the browser. In a client-rendered app, both would be in the bundle.

### 5.2 Push `'use client'` to the leaves

Bad: marking a whole page as client just because one button needs state.

```tsx
// BAD: app/product/[id]/page.tsx
'use client'
// entire page, its data fetching, and all imports are now in the client bundle
```

Better: keep the page on the server and extract the interactive bit.

```tsx
// app/product/[id]/page.tsx  (Server Component)
import { getProduct } from '@/lib/products'
import { AddToCart } from './add-to-cart'

export default async function ProductPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params
  const product = await getProduct(id)
  return (
    <section>
      <h1>{product.name}</h1>
      <p>{product.description}</p>
      <AddToCart productId={product.id} />
    </section>
  )
}
```

```tsx
// app/product/[id]/add-to-cart.tsx
'use client'

import { useState } from 'react'

export function AddToCart({ productId }: { productId: string }) {
  const [pending, setPending] = useState(false)
  return (
    <button
      disabled={pending}
      onClick={async () => {
        setPending(true)
        await fetch('/api/cart', { method: 'POST', body: JSON.stringify({ productId }) })
        setPending(false)
      }}
    >
      Add to cart
    </button>
  )
}
```

### 5.3 Passing Server Components as children

A Client Component can wrap Server Components passed as `children`. They are rendered on the server and stay out of the client bundle.

```tsx
// app/_components/tabs.tsx
'use client'

import { useState } from 'react'

export function Tabs({ tabs }: { tabs: { label: string; content: React.ReactNode }[] }) {
  const [active, setActive] = useState(0)
  return (
    <div>
      {tabs.map((t, i) => (
        <button key={t.label} onClick={() => setActive(i)}>{t.label}</button>
      ))}
      <div>{tabs[active].content}</div>
    </div>
  )
}
```

### 5.4 Props crossing the boundary are serialized

Everything passed from server to client is sent in the RSC payload. Do not pass a huge object when the client needs two fields.

```tsx
// BAD: sends the whole user record, including fields the client never uses
<Profile user={user} />

// GOOD: pass only what is needed
<Profile name={user.name} avatarUrl={user.avatarUrl} />
```

### 5.5 Context providers

Providers must be Client Components, but wrap only what needs them and keep them as high as necessary and no higher. Putting a provider in the root layout is fine because `children` stays a Server Component.

---

## 6. Image Optimization

Images are usually the largest bytes on a page and the most common LCP element.

### 6.1 Basic `next/image`

```tsx
import Image from 'next/image'
import hero from '@/public/hero.jpg'

export default function Hero() {
  return (
    <Image
      src={hero}
      alt="Mountain landscape at sunrise"
      priority
      placeholder="blur"
      sizes="100vw"
    />
  )
}
```

What it gives you:

- Resizing to appropriate widths and modern formats (WebP, AVIF) on demand.
- Lazy loading by default for below-the-fold images.
- Reserved space, which avoids CLS, because width and height are known.
- Blur placeholder for statically imported images.

### 6.2 Remote images

Remote images need `width` and `height` (or `fill`), and the host must be allowed.

```ts
// next.config.ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  images: {
    remotePatterns: [
      { protocol: 'https', hostname: 'images.example.com', pathname: '/uploads/**' },
    ],
    formats: ['image/avif', 'image/webp'],
  },
}

export default nextConfig
```

```tsx
<Image src="https://images.example.com/uploads/cat.jpg" alt="A cat" width={800} height={600} />
```

### 6.3 The `sizes` prop

Without `sizes`, the browser assumes the image is 100vw wide and may download a larger file than needed. Describe the layout.

```tsx
<Image
  src={product.image}
  alt={product.name}
  width={600}
  height={600}
  sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
/>
```

### 6.4 `fill` for unknown dimensions

```tsx
<div style={{ position: 'relative', aspectRatio: '16 / 9' }}>
  <Image src={url} alt="" fill sizes="(max-width: 768px) 100vw, 800px" style={{ objectFit: 'cover' }} />
</div>
```

The parent must be positioned and have a size, otherwise the image collapses.

### 6.5 Priority and LCP

Mark the LCP image with `priority` (or `fetchPriority="high"` in newer usage) so it is preloaded and not lazy loaded. Do this for one or two images per page, not all.

```tsx
<Image src={hero} alt="..." priority />
```

### 6.6 Quality, caching, and cost

- Default quality is 75. Lower it for large photos if acceptable.
- Optimized images are cached; `minimumCacheTTL` controls how long.
- On Vercel, image optimization is billed by usage. Self-hosting uses your server CPU; install `sharp` (it is bundled in recent versions for `next start`) and consider a CDN in front.
- Use `unoptimized` for SVGs and tiny images where optimization does nothing.

### 6.7 Other media

- Videos: use `preload="none"` or `metadata`, provide a `poster`, and host on a video CDN.
- Background images in CSS are not optimized by `next/image`; prefer an `<Image fill>` where it matters for LCP.

---

## 7. Font Optimization

`next/font` downloads fonts at build time and self-hosts them with the rest of your static assets. No request to Google at runtime, no layout shift from font swapping when set up properly.

### 7.1 Google fonts

```tsx
// app/layout.tsx
import { Inter } from 'next/font/google'

const inter = Inter({
  subsets: ['latin'],
  display: 'swap',
  variable: '--font-inter',
})

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" className={inter.variable}>
      <body className={inter.className}>{children}</body>
    </html>
  )
}
```

### 7.2 Local fonts

```tsx
import localFont from 'next/font/local'

const brand = localFont({
  src: [
    { path: './fonts/Brand-Regular.woff2', weight: '400', style: 'normal' },
    { path: './fonts/Brand-Bold.woff2', weight: '700', style: 'normal' },
  ],
  display: 'swap',
  variable: '--font-brand',
})
```

### 7.3 Why it prevents layout shift

`next/font` generates a fallback font with adjusted metrics (`size-adjust`, `ascent-override`) so text takes nearly the same space before and after the web font loads. This reduces CLS.

### 7.4 Font best practices

- Prefer variable fonts: one file covers many weights.
- Limit `subsets` and `weight` to what you use.
- Use `woff2`.
- Load fonts in the layout where they are used, not in every component.
- Avoid more than two or three font families.

---

## 8. Script Optimization and Third-Party Scripts

Third-party scripts (analytics, chat widgets, ads, tag managers) are a leading cause of poor INP and TBT. Treat them as a budget.

### 8.1 `next/script` strategies

| Strategy | When it loads | Use for |
|----------|---------------|---------|
| `beforeInteractive` | Before hydration (only in root layout) | Bot detection, consent managers |
| `afterInteractive` (default) | After some hydration | Tag managers, analytics |
| `lazyOnload` | During browser idle time | Chat widgets, social embeds |
| `worker` (experimental) | In a web worker via Partytown | Offload analytics |

```tsx
// app/layout.tsx
import Script from 'next/script'

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        {children}
        <Script src="https://www.googletagmanager.com/gtag/js?id=G-XXXX" strategy="afterInteractive" />
        <Script id="gtag-init" strategy="afterInteractive">
          {`
            window.dataLayer = window.dataLayer || [];
            function gtag(){dataLayer.push(arguments);}
            gtag('js', new Date());
            gtag('config', 'G-XXXX');
          `}
        </Script>
        <Script src="https://widget.example.com/chat.js" strategy="lazyOnload" />
      </body>
    </html>
  )
}
```

### 8.2 `@next/third-parties`

Optimized wrappers for common services:

```bash
npm install @next/third-parties
```

```tsx
// app/layout.tsx
import { GoogleAnalytics, GoogleTagManager } from '@next/third-parties/google'

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <GoogleTagManager gtmId="GTM-XXXX" />
      <body>{children}</body>
      <GoogleAnalytics gaId="G-XXXX" />
    </html>
  )
}
```

```tsx
// Lazy-loaded YouTube embed (uses a lite facade)
import { YouTubeEmbed } from '@next/third-parties/google'

export default function Page() {
  return <YouTubeEmbed videoid="dQw4w9WgXcQ" height={400} params="controls=0" />
}
```

### 8.3 Script event handlers

`onLoad`, `onReady`, and `onError` require a Client Component.

```tsx
'use client'

import Script from 'next/script'

export function Stripe() {
  return (
    <Script
      src="https://js.stripe.com/v3/"
      strategy="lazyOnload"
      onLoad={() => console.log('Stripe loaded')}
    />
  )
}
```

### 8.4 Third-party audit routine

1. List every third-party script and who owns it.
2. Measure the cost with DevTools (Performance tab, "Third-party" grouping) or Lighthouse's third-party summary.
3. Remove what has no owner.
4. Defer what is not needed for first interaction.
5. Load heavy widgets (chat, video, maps) on interaction with a facade.
6. Set a budget and check it in CI.

### 8.5 Resource hints

React 19 and Next.js let you hint from components:

```tsx
import { preconnect, prefetchDNS, preload } from 'react-dom'

export default function Page() {
  preconnect('https://api.example.com')
  prefetchDNS('https://cdn.example.com')
  preload('/fonts/brand.woff2', { as: 'font', type: 'font/woff2', crossOrigin: 'anonymous' })
  return <main>...</main>
}
```

---

## 9. Caching Layers

Next.js caches at several levels. Knowing which layer you are touching is the key to speed and to correct data.

| Layer | Where | What it stores | Lifetime |
|-------|-------|----------------|----------|
| Request Memoization | Server, per request | Results of identical `fetch` calls (and `React.cache`) during one render | One request |
| Data Cache | Server, persistent | `fetch` responses | Until revalidated |
| Full Route Cache | Server, persistent | Rendered HTML and RSC payload of static routes | Until revalidated or redeploy |
| Router Cache | Browser, in memory | RSC payload of visited and prefetched routes | Session, with time limits |
| HTTP/CDN cache | Edge and browser | Static assets and cacheable responses | Per headers |

### 9.1 Important change in Next.js 15

Next.js 15 changed defaults to be less surprising:

- `fetch` requests are not cached by default (`cache: 'no-store'` behavior unless you opt in).
- `GET` Route Handlers are not cached by default.
- The client Router Cache no longer reuses page segments by default (`staleTimes.dynamic` defaults to 0).

Opt in explicitly where you want caching.

```ts
// Cache this fetch and revalidate every hour
const res = await fetch('https://api.example.com/products', {
  next: { revalidate: 3600, tags: ['products'] },
})
```

```ts
// Force cache for static data
const res = await fetch('https://api.example.com/countries', { cache: 'force-cache' })
```

### 9.2 Request memoization with `React.cache`

For non-`fetch` data sources (database, ORM), deduplicate within one render:

```ts
// lib/data.ts
import { cache } from 'react'
import { db } from './db'

export const getUser = cache(async (id: string) => {
  return db.user.findUnique({ where: { id } })
})
```

Call `getUser(id)` in a layout and a page in the same request; the query runs once.

### 9.3 `unstable_cache` and `use cache`

For caching arbitrary async functions across requests:

```ts
import { unstable_cache } from 'next/cache'
import { db } from './db'

export const getTopProducts = unstable_cache(
  async () => db.product.findMany({ orderBy: { sales: 'desc' }, take: 10 }),
  ['top-products'],
  { revalidate: 600, tags: ['products'] }
)
```

Next.js 15 also has the experimental `use cache` directive (behind `experimental.dynamicIO` / `cacheComponents` in newer releases) that is the successor direction for caching. It is not yet the stable default, so check the version you use.

### 9.4 Revalidation

```ts
// app/actions.ts
'use server'

import { revalidatePath, revalidateTag } from 'next/cache'

export async function updateProduct(id: string, data: FormData) {
  await saveProduct(id, data)
  revalidateTag('products')
  revalidatePath(`/products/${id}`)
}
```

- Time-based: `export const revalidate = 60` in a page or layout, or `next: { revalidate: 60 }` per fetch.
- On-demand: `revalidateTag` and `revalidatePath` from Server Actions or Route Handlers.

### 9.5 HTTP caching for static assets and APIs

Next.js sets immutable caching on `/_next/static/*`. For your own responses:

```ts
// app/api/public-data/route.ts
export async function GET() {
  const data = await getPublicData()
  return Response.json(data, {
    headers: { 'Cache-Control': 'public, s-maxage=300, stale-while-revalidate=600' },
  })
}
```

`s-maxage` is for shared caches (CDN); `stale-while-revalidate` serves stale content while refreshing in the background.

### 9.6 Debugging caching

- `next build` output marks routes as static (circle) or dynamic (lambda).
- Set `logging: { fetches: { fullUrl: true } }` in `next.config.ts` to log fetch cache hits in dev.
- Using `cookies()`, `headers()`, or `searchParams` makes a route dynamic.

---

## 10. Streaming and Suspense

A dynamic page that waits for the slowest query before sending anything has poor TTFB and FCP. Streaming sends the shell immediately and fills in slow parts as they resolve.

### 10.1 `loading.tsx`

```tsx
// app/dashboard/loading.tsx
export default function Loading() {
  return <div className="skeleton" aria-busy="true">Loading dashboard...</div>
}
```

`loading.tsx` wraps the page in a Suspense boundary automatically, so the layout appears at once and the page streams in.

### 10.2 Granular Suspense boundaries

```tsx
// app/dashboard/page.tsx
import { Suspense } from 'react'
import { Revenue } from './revenue'
import { RecentOrders } from './recent-orders'
import { Skeleton } from '@/components/skeleton'

export default function DashboardPage() {
  return (
    <main>
      <h1>Dashboard</h1>
      <Suspense fallback={<Skeleton height={120} />}>
        <Revenue />
      </Suspense>
      <Suspense fallback={<Skeleton height={300} />}>
        <RecentOrders />
      </Suspense>
    </main>
  )
}
```

```tsx
// app/dashboard/revenue.tsx
export async function Revenue() {
  const total = await getRevenue() // slow query
  return <p>Total: {total}</p>
}
```

Each section streams independently. The fast section is not blocked by the slow one.

### 10.3 Pick boundaries by user value

- Put the most important content outside any boundary, or in a fast boundary.
- Keep skeletons the same size as the final content to avoid CLS.
- Do not wrap every tiny element; too many boundaries produce a popcorn effect.

### 10.4 Streaming data into Client Components with `use`

```tsx
// app/page.tsx (Server Component)
import { Suspense } from 'react'
import { Comments } from './comments'

export default function Page() {
  const commentsPromise = getComments() // do not await
  return (
    <Suspense fallback={<p>Loading comments...</p>}>
      <Comments promise={commentsPromise} />
    </Suspense>
  )
}
```

```tsx
// app/comments.tsx
'use client'

import { use } from 'react'

export function Comments({ promise }: { promise: Promise<{ id: string; text: string }[]> }) {
  const comments = use(promise)
  return (
    <ul>
      {comments.map((c) => (
        <li key={c.id}>{c.text}</li>
      ))}
    </ul>
  )
}
```

### 10.5 Streaming caveats

- Status code and headers are sent with the first chunk; a redirect or `notFound()` triggered after streaming begins cannot change the HTTP status in the usual way.
- Some CDNs and proxies buffer responses; check that streaming reaches the browser (nginx needs `proxy_buffering off` for this, see the deployment note).
- Bots receive streamed HTML too; metadata is still placed in `<head>` correctly for crawlers.

### 10.6 Partial Prerendering (experimental)

Partial Prerendering (PPR) prerenders a static shell at build time and streams dynamic holes at request time. In Next.js 15 it is experimental (`experimental.ppr`) and may be incremental per route. It combines the CDN-speed of static with dynamic content. Verify its status for your exact version before depending on it.

---

## 11. Prefetch Control

`next/link` prefetches routes in the viewport in production, making navigation feel instant.

### 11.1 Default behavior

- Static routes: the whole route payload is prefetched.
- Dynamic routes: prefetch goes down to the nearest `loading.tsx` boundary.
- Prefetching happens only in production, not in `next dev`.

### 11.2 Turn it off for specific links

```tsx
import Link from 'next/link'

<Link href="/huge-report" prefetch={false}>Report</Link>
```

Good for long lists of links (every row in a table), links to expensive pages, and pages behind auth.

### 11.3 Prefetch on hover

```tsx
'use client'

import Link from 'next/link'
import { useState } from 'react'

export function HoverPrefetchLink({ href, children }: { href: string; children: React.ReactNode }) {
  const [active, setActive] = useState(false)
  return (
    <Link
      href={href}
      prefetch={active ? null : false}
      onMouseEnter={() => setActive(true)}
    >
      {children}
    </Link>
  )
}
```

### 11.4 Programmatic prefetch

```tsx
'use client'

import { useRouter } from 'next/navigation'
import { useEffect } from 'react'

export function WarmCheckout() {
  const router = useRouter()
  useEffect(() => {
    router.prefetch('/checkout')
  }, [router])
  return null
}
```

### 11.5 Trade-offs

Prefetching spends bandwidth and server work to save time later. Over-prefetching can hurt data-limited users and increase hosting cost on serverless. Prefetch what users are likely to open next, not everything.

---

## 12. Avoiding Waterfalls

A waterfall is when work that could happen in parallel happens in sequence.

### 12.1 Sequential awaits

```tsx
// BAD: second request waits for the first
export default async function Page() {
  const user = await getUser()
  const posts = await getPosts()
  return <Feed user={user} posts={posts} />
}
```

```tsx
// GOOD: start both, then await together
export default async function Page() {
  const [user, posts] = await Promise.all([getUser(), getPosts()])
  return <Feed user={user} posts={posts} />
}
```

If one failure should not take down the other, use `Promise.allSettled`.

### 12.2 Dependent data is a legitimate sequence

Sometimes the second call needs the first call's result. Then:

- Keep the dependent chain as short as possible.
- Stream the dependent part inside Suspense so the rest of the page is not blocked.
- Consider a single backend call or query that joins the data.

### 12.3 Component-level waterfalls

Parent fetches, then child fetches only after the parent renders:

```tsx
// Parent awaits before rendering Child, and Child fetches next: sequential
export default async function Page() {
  const user = await getUser()
  return <Child userId={user.id} />
}
```

If `Child` does not truly depend on `user`, pass a promise instead or fetch in parallel:

```tsx
export default async function Page() {
  const userPromise = getUser()
  const postsPromise = getPosts()
  return (
    <>
      <Suspense fallback={<p>Loading user...</p>}>
        <UserCard promise={userPromise} />
      </Suspense>
      <Suspense fallback={<p>Loading posts...</p>}>
        <PostList promise={postsPromise} />
      </Suspense>
    </>
  )
}
```

### 12.4 Preload pattern

```ts
// lib/data.ts
import { cache } from 'react'
import 'server-only'

export const getItem = cache(async (id: string) => {
  return db.item.findUnique({ where: { id } })
})

export const preloadItem = (id: string) => {
  void getItem(id)
}
```

```tsx
export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params
  preloadItem(id) // kick off the request early
  const gate = await checkPermissions()
  if (!gate.ok) return <Forbidden />
  const item = await getItem(id) // already in flight
  return <Item item={item} />
}
```

### 12.5 Client-side waterfalls

Avoid "render, then effect fetch, then render children, then fetch again". Fetch on the server, or use a data library with prefetching and parallel queries (TanStack Query `useQueries`, `prefetchQuery` in a Server Component with hydration).

### 12.6 Layout and page run in parallel

Next.js renders layouts and pages in parallel, so data fetching in `layout.tsx` does not block `page.tsx`. Wrap with `React.cache` or `fetch` memoization to share the same data between them without duplicate requests.

### 12.7 Parallel Routes

Slots (`@analytics`, `@team`) fetch and stream independently, which is another structural tool to avoid blocking.

---

## 13. Rendering Strategy Choices

| Strategy | How | Best for | Cost |
|----------|-----|----------|------|
| Static (SSG) | No dynamic APIs, cached fetches | Marketing, docs, blog | Lowest, CDN-served |
| ISR | `revalidate` or tags | Catalogs, content that changes occasionally | Low |
| Dynamic SSR | `cookies()`, `headers()`, uncached fetch | Personalized pages | Server per request |
| Streaming | Suspense | Dynamic pages with slow parts | Server per request, faster perceived |
| Client rendering | `'use client'` and effects | Highly interactive widgets | JS and CPU on device |

### 13.1 `generateStaticParams`

```tsx
// app/blog/[slug]/page.tsx
export async function generateStaticParams() {
  const posts = await getAllPosts()
  return posts.map((p) => ({ slug: p.slug }))
}

export const dynamicParams = true // unknown slugs render on demand, then get cached
```

### 13.2 Make as much static as possible

A common pattern: make the page shell static and personalize the small part on the client or via a Suspense-wrapped dynamic component, so one `cookies()` call does not turn the entire route dynamic.

### 13.3 Edge versus Node runtime

The Edge runtime has faster cold starts and runs close to users but has limited APIs. Choose it for lightweight logic (redirects, auth checks). Keep database-heavy rendering on the Node runtime near your database. Location of data matters more than location of compute for most apps.

---

## 14. React Compiler

React Compiler is a build-time tool that automatically memoizes components and hooks, reducing the need for manual `useMemo`, `useCallback`, and `React.memo`.

### 14.1 Enabling it in Next.js 15

```bash
npm install -D babel-plugin-react-compiler
```

```ts
// next.config.ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  experimental: {
    reactCompiler: true,
  },
}

export default nextConfig
```

For gradual adoption, use annotation mode:

```ts
experimental: {
  reactCompiler: { compilationMode: 'annotation' },
}
```

```tsx
function ExpensiveList({ items }: { items: Item[] }) {
  'use memo'
  // compiled because of the directive
  return <ul>{items.map((i) => <li key={i.id}>{i.name}</li>)}</ul>
}
```

### 14.2 What to know

- It is experimental in Next.js 15 and uses Babel, which can slow builds. Newer Next.js releases promote it further; check your version.
- It helps Client Components. Server Components do not re-render on the client, so there is nothing to memoize.
- Code must follow the Rules of React (pure render, no mutating props or state). The compiler skips components it cannot prove safe.
- It does not replace fixing real problems: oversized bundles, waterfalls, and slow queries dominate performance far more than re-render cost.
- Run `npx react-compiler-healthcheck` to see how compatible the code base is.

### 14.3 Manual memoization still has uses

Keep `useMemo` for truly expensive calculations whose stability matters across renders, and for effect dependencies where identity matters, if the compiler does not cover your case. Measure before adding memoization.

---

## 15. Lighthouse and Real-User Monitoring

### 15.1 Running Lighthouse

1. Build and start production: `npm run build && npm start`. Never audit `next dev`; dev mode is slow by design.
2. Open Chrome in an incognito window (extensions skew results).
3. DevTools, Lighthouse tab, choose Mobile, run.

CLI and CI:

```bash
npx lighthouse http://localhost:3000 --view --preset=desktop
```

### 15.2 Lighthouse CI in a pipeline

```yaml
# .github/workflows/lighthouse.yml
name: Lighthouse
on: [pull_request]
jobs:
  lhci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npm run build
      - run: npx @lhci/cli@0.14.x autorun
```

```js
// lighthouserc.js
module.exports = {
  ci: {
    collect: {
      startServerCommand: 'npm start',
      url: ['http://localhost:3000/', 'http://localhost:3000/products'],
      numberOfRuns: 3,
    },
    assert: {
      assertions: {
        'categories:performance': ['error', { minScore: 0.9 }],
        'largest-contentful-paint': ['warn', { maxNumericValue: 2500 }],
        'cumulative-layout-shift': ['error', { maxNumericValue: 0.1 }],
      },
    },
  },
}
```

### 15.3 Reading a report

Read in this order:

1. Metrics section: which of LCP, TBT, CLS is red?
2. Opportunities and diagnostics: image sizes, unused JS, render-blocking resources, long main-thread tasks.
3. Treemap: what is in the JS bundle.
4. Third-party summary.

### 15.4 Limits of Lighthouse

Lighthouse is a lab simulation on a throttled profile. A score of 100 does not guarantee good field data. Pair it with:

- Chrome UX Report / PageSpeed Insights field data.
- `useReportWebVitals` to your analytics.
- Vercel Speed Insights or an equivalent RUM tool.

### 15.5 Profiling in the browser

- React DevTools Profiler to find slow or frequent re-renders.
- Performance panel for long tasks and INP culprits.
- Network panel with throttling to see waterfalls.
- `next build --profile` with the React profiler in production builds when you need production timings.

---

## 16. Performance Checklist

- [ ] Measured with production build, not dev.
- [ ] LCP image has `priority` and correct `sizes`.
- [ ] All images have dimensions or `fill` with a sized parent.
- [ ] Fonts through `next/font`, limited weights and subsets.
- [ ] `'use client'` pushed to leaves; no giant client pages.
- [ ] Heavy libraries on the server or dynamically imported.
- [ ] Third-party scripts use `next/script` with the lightest viable strategy.
- [ ] Independent fetches use `Promise.all` or Suspense streaming.
- [ ] Slow parts wrapped in Suspense with same-size skeletons.
- [ ] Cache strategy chosen deliberately per fetch (`revalidate`, tags, `no-store`).
- [ ] Prefetch disabled on massive link lists.
- [ ] Bundle analyzer run after each major dependency change.
- [ ] Vitals reported from real users.
- [ ] Lighthouse CI budget on pull requests.

---

## Quick Cheat Sheet

| Goal | Tool or technique |
|------|-------------------|
| Measure bundle | `@next/bundle-analyzer`, `ANALYZE=true next build` |
| Split a component | `next/dynamic(() => import('./X'))` |
| Browser-only component | `dynamic(..., { ssr: false })` inside a Client Component |
| Less client JS | Server Components, `'use client'` at leaves, `server-only` |
| Fast LCP image | `<Image priority sizes="..." />` |
| No font layout shift | `next/font/google` or `next/font/local` |
| Third-party scripts | `next/script` with `afterInteractive` or `lazyOnload`; `@next/third-parties` |
| Dedupe DB calls | `React.cache` |
| Cache fetch | `fetch(url, { next: { revalidate: 60, tags: ['x'] } })` |
| Invalidate | `revalidateTag('x')`, `revalidatePath('/x')` |
| Stream slow UI | `loading.tsx`, `<Suspense fallback>` |
| Stop prefetch | `<Link prefetch={false}>` |
| Parallel fetch | `Promise.all([...])` |
| Auto memoization | `experimental.reactCompiler: true` |
| Field vitals | `useReportWebVitals` |
| Lab audit | Lighthouse on `next build && next start` |

Core Web Vitals targets: LCP 2.5 s or less, INP 200 ms or less, CLS 0.1 or less.

Next.js 15 caching defaults: `fetch` and GET route handlers are uncached unless you opt in.

---

## Practice Questions

**1. Name the three Core Web Vitals and their "good" thresholds.**

<details>
<summary>Answer</summary>

LCP (Largest Contentful Paint) at 2.5 seconds or less, INP (Interaction to Next Paint) at 200 ms or less, and CLS (Cumulative Layout Shift) at 0.1 or less.
</details>

**2. Why should you run Lighthouse against `next build && next start` instead of `next dev`?**

<details>
<summary>Answer</summary>

Dev mode is unminified, includes HMR and dev overlays, does not prefetch, and compiles on demand, so its metrics do not represent production. Production builds have minification, code splitting, static optimization, and caching.
</details>

**3. How do Server Components reduce bundle size?**

<details>
<summary>Answer</summary>

Their code and imported libraries run only on the server; the browser receives rendered output (the RSC payload), not the component code or its dependencies. Only Client Components and their imports are bundled for the browser.
</details>

**4. When is `dynamic(..., { ssr: false })` appropriate, and where may it be used?**

<details>
<summary>Answer</summary>

For components that require browser-only APIs at import or render time, such as certain map, editor, or canvas libraries. In the App Router it must be called inside a Client Component. Provide a same-size placeholder to avoid layout shift.
</details>

**5. What does the `sizes` prop on `next/image` do and what happens if it is omitted?**

<details>
<summary>Answer</summary>

`sizes` tells the browser how wide the image will render at different viewport widths so it can pick the right candidate from the generated `srcset`. Without it, the browser assumes 100vw and may download an image larger than needed.
</details>

**6. List the four server-side and client-side caching layers in Next.js and one fact about each.**

<details>
<summary>Answer</summary>

Request Memoization dedupes identical fetches during a single render. Data Cache persists fetch results across requests until revalidated. Full Route Cache stores rendered HTML and RSC payload of static routes. Router Cache stores visited and prefetched RSC payloads in the browser. (The HTTP/CDN cache is a fifth layer for assets and headers.)
</details>

**7. What changed about default caching in Next.js 15?**

<details>
<summary>Answer</summary>

`fetch` requests, GET Route Handlers, and the client Router Cache for page segments are no longer cached by default. You opt in with `cache: 'force-cache'`, `next.revalidate`, `export const dynamic = 'force-static'`, or `staleTimes`.
</details>

**8. How do you fix a sequential-await waterfall for two independent fetches?**

<details>
<summary>Answer</summary>

Start both promises before awaiting and use `Promise.all` (or `Promise.allSettled`), or render each in its own Suspense boundary with the promise passed down. For dependent data, shorten the chain and stream the dependent part.
</details>

**9. What are the `next/script` strategies and which fits a chat widget?**

<details>
<summary>Answer</summary>

`beforeInteractive`, `afterInteractive` (default), `lazyOnload`, and experimental `worker`. A chat widget is not needed for first interaction, so `lazyOnload` is the best fit, or load it on user interaction with a facade.
</details>

**10. Does React Compiler make bundle size and waterfall work unnecessary? Explain.**

<details>
<summary>Answer</summary>

No. It only auto-memoizes components to reduce unnecessary re-renders in Client Components. It does not reduce JavaScript size, fix slow queries, remove network waterfalls, or optimize images. Those usually dominate real-world performance, so keep measuring and fixing them.
</details>
