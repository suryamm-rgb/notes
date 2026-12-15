# Next.js Internationalization (i18n)

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Internationalization Means](#1-what-internationalization-means)
2. [i18n in the App Router: What Next.js Does and Does Not Provide](#2-i18n-in-the-app-router-what-nextjs-does-and-does-not-provide)
3. [Routing Strategies and the `[locale]` Segment](#3-routing-strategies-and-the-locale-segment)
4. [Dictionaries: Hand-Rolled Translations](#4-dictionaries-hand-rolled-translations)
5. [Locale Detection in Middleware](#5-locale-detection-in-middleware)
6. [Static Generation per Locale](#6-static-generation-per-locale)
7. [Using next-intl](#7-using-next-intl)
8. [Navigation and Links Across Locales](#8-navigation-and-links-across-locales)
9. [Formatting Dates, Numbers, and Currencies](#9-formatting-dates-numbers-and-currencies)
10. [Plurals, Rich Text, and ICU Messages](#10-plurals-rich-text-and-icu-messages)
11. [SEO: hreflang, Metadata, Sitemaps](#11-seo-hreflang-metadata-sitemaps)
12. [Right-to-Left Languages](#12-right-to-left-languages)
13. [Locale Switcher and User Preference](#13-locale-switcher-and-user-preference)
14. [Translation Workflow and Type Safety](#14-translation-workflow-and-type-safety)
15. [Testing and Pitfalls](#15-testing-and-pitfalls)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

---

## 1. What Internationalization Means

Three related words are often mixed up:

| Term | Meaning | Example |
|------|---------|---------|
| Internationalization (i18n) | Engineering the app so it can support many languages and regions | Externalizing strings, using `Intl` APIs |
| Localization (l10n) | Adapting content for one specific locale | French translation, euro pricing |
| Locale | Language plus optional region, as a BCP 47 tag | `en`, `en-US`, `pt-BR`, `ar-EG` |

An app that is properly internationalized handles:

- Translated text (including plurals and gender).
- Dates, times, numbers, currencies, and units by locale.
- Text direction (left-to-right and right-to-left).
- Locale in the URL, for sharing and SEO.
- Language alternatives declared to search engines.
- Different content or layouts where text lengths vary (German is long, Chinese is short).

---

## 2. i18n in the App Router: What Next.js Does and Does Not Provide

In the old Pages Router, `next.config.js` had an `i18n` option that handled locale routing and detection for you. **The App Router does not support that option.** In the App Router you build (or use a library for) these parts yourself:

1. Locale in the route: a dynamic `[locale]` segment at the top of `app/`.
2. Locale detection and redirect: Middleware reading `Accept-Language` and cookies.
3. Message loading: a function that returns translations for a locale.
4. Formatting: `Intl` APIs or a library.
5. SEO: `alternates` metadata for hreflang.

Next.js gives you the primitives: dynamic segments, middleware, `generateStaticParams`, `generateMetadata`, and Server Components that can load messages without sending the dictionary to the browser.

### 2.1 Library or DIY?

| Option | Notes |
|--------|-------|
| DIY dictionaries (section 4) | Zero dependencies, great for learning and small sites |
| `next-intl` | Most popular for App Router, Server Component support, routing helpers, ICU messages |
| `react-i18next` / `next-i18next` | Large ecosystem; `next-i18next` is geared to Pages Router, `react-i18next` can be used in App Router with more setup |
| `lingui`, `paraglide-next`, `next-international` | Other well-regarded approaches (compile-time messages, type-safe keys) |

This note builds the DIY version first so you understand every moving part, then shows `next-intl`.

---

## 3. Routing Strategies and the `[locale]` Segment

### 3.1 Sub-path routing (most common)

```text
/en/about
/fr/about
/ar/about
```

One domain, locale prefix. Simple to deploy, great for SEO consolidation.

Variants:

- Always prefix: `/en/about`, `/fr/about`.
- Prefix except default: `/about` (English) and `/fr/about`.

### 3.2 Domain routing

```text
example.com        (English)
example.fr         (French)
example.de         (German)
```

Strong regional signal, but needs multiple domains and certificates. `next-intl` supports mapping domains to locales.

### 3.3 Cookie or header only (no locale in URL)

Content differs by cookie at the same URL. Bad for SEO and caching because the same URL returns different languages. Avoid unless it is an authenticated app where SEO does not matter.

### 3.4 The folder structure

```text
app/
├── [locale]/
│   ├── layout.tsx          # <html lang dir>, providers
│   ├── page.tsx            # home
│   ├── about/
│   │   └── page.tsx
│   └── blog/
│       └── [slug]/
│           └── page.tsx
├── api/                    # not localized
│   └── health/route.ts
├── sitemap.ts
└── robots.ts
middleware.ts
i18n/
├── config.ts
└── dictionaries/
    ├── en.json
    ├── fr.json
    └── ar.json
```

Everything user-facing lives under `[locale]`. Route Handlers, `sitemap.ts`, and `robots.ts` stay outside.

### 3.5 Configuration module

```ts
// i18n/config.ts
export const locales = ['en', 'fr', 'ar'] as const
export type Locale = (typeof locales)[number]
export const defaultLocale: Locale = 'en'

export function isLocale(value: string): value is Locale {
  return (locales as readonly string[]).includes(value)
}

export const localeNames: Record<Locale, string> = {
  en: 'English',
  fr: 'Français',
  ar: 'العربية',
}

export const rtlLocales: readonly Locale[] = ['ar']
export function getDirection(locale: Locale): 'ltr' | 'rtl' {
  return rtlLocales.includes(locale) ? 'rtl' : 'ltr'
}
```

### 3.6 Root layout under `[locale]`

In Next.js 15, `params` is a Promise.

```tsx
// app/[locale]/layout.tsx
import { notFound } from 'next/navigation'
import { getDirection, isLocale, locales } from '@/i18n/config'

export function generateStaticParams() {
  return locales.map((locale) => ({ locale }))
}

export default async function LocaleLayout({
  children,
  params,
}: {
  children: React.ReactNode
  params: Promise<{ locale: string }>
}) {
  const { locale } = await params
  if (!isLocale(locale)) notFound()

  return (
    <html lang={locale} dir={getDirection(locale)}>
      <body>{children}</body>
    </html>
  )
}
```

Because the `[locale]` layout contains `<html>`, there is no separate root `app/layout.tsx`. Every route that renders HTML must live under `[locale]`. If you need a global `not-found.tsx` for unmatched URLs, see section 15.

---

## 4. Dictionaries: Hand-Rolled Translations

### 4.1 JSON dictionaries

```json
// i18n/dictionaries/en.json
{
  "nav": { "home": "Home", "about": "About", "blog": "Blog" },
  "home": {
    "title": "Welcome to our store",
    "cta": "Shop now"
  },
  "cart": {
    "items": "Items in cart"
  }
}
```

```json
// i18n/dictionaries/fr.json
{
  "nav": { "home": "Accueil", "about": "À propos", "blog": "Blog" },
  "home": {
    "title": "Bienvenue dans notre boutique",
    "cta": "Acheter maintenant"
  },
  "cart": {
    "items": "Articles dans le panier"
  }
}
```

### 4.2 Loading with dynamic import

```ts
// i18n/get-dictionary.ts
import 'server-only'
import type { Locale } from './config'

const dictionaries = {
  en: () => import('./dictionaries/en.json').then((m) => m.default),
  fr: () => import('./dictionaries/fr.json').then((m) => m.default),
  ar: () => import('./dictionaries/ar.json').then((m) => m.default),
} satisfies Record<Locale, () => Promise<unknown>>

export const getDictionary = async (locale: Locale) => dictionaries[locale]()

export type Dictionary = Awaited<ReturnType<typeof getDictionary>>
```

`server-only` ensures the dictionaries load on the server. The browser never downloads the French file when viewing English, and Server Components do not ship translations at all, only the rendered text.

### 4.3 Using it in a page

```tsx
// app/[locale]/page.tsx
import { getDictionary } from '@/i18n/get-dictionary'
import type { Locale } from '@/i18n/config'

export default async function HomePage({ params }: { params: Promise<{ locale: Locale }> }) {
  const { locale } = await params
  const t = await getDictionary(locale)

  return (
    <main>
      <h1>{t.home.title}</h1>
      <a href={`/${locale}/shop`}>{t.home.cta}</a>
    </main>
  )
}
```

The `en.json` file defines the shape; TypeScript gives you autocomplete on `t.home.title`. To make sure other languages match the same shape:

```ts
import en from './dictionaries/en.json'
export type Messages = typeof en
// then type each dictionary loader as () => Promise<Messages>
```

### 4.4 Passing strings to Client Components

Client Components cannot call `server-only` code. Pass only the strings they need as props.

```tsx
// app/[locale]/page.tsx
import { AddToCartButton } from './add-to-cart-button'

export default async function Page({ params }: { params: Promise<{ locale: Locale }> }) {
  const { locale } = await params
  const t = await getDictionary(locale)
  return <AddToCartButton labels={{ add: t.cart.add, added: t.cart.added }} />
}
```

```tsx
// app/[locale]/add-to-cart-button.tsx
'use client'

import { useState } from 'react'

export function AddToCartButton({ labels }: { labels: { add: string; added: string } }) {
  const [added, setAdded] = useState(false)
  return <button onClick={() => setAdded(true)}>{added ? labels.added : labels.add}</button>
}
```

Passing the whole dictionary to a client component would ship every string on the page; pass a slice.

### 4.5 A tiny interpolation helper

```ts
// i18n/format.ts
export function interpolate(template: string, values: Record<string, string | number>) {
  return template.replace(/\{(\w+)\}/g, (_, key) => String(values[key] ?? `{${key}}`))
}
```

```ts
interpolate('Hello, {name}! You have {count} messages.', { name: 'Ada', count: 3 })
```

This is fine for simple cases. Plurals and gender need ICU, which is a good reason to use a library (section 10).

### 4.6 Limits of the DIY approach

- Plural rules differ per language (Arabic has six plural forms, Russian has several).
- No built-in rich text with embedded components.
- No missing-key fallbacks or tooling unless you build them.
- Manual work for localized pathnames.

---

## 5. Locale Detection in Middleware

Middleware runs before a request completes, which makes it the right place to redirect `/` to `/en` or `/fr` depending on the user.

### 5.1 Detection order

1. A locale already in the URL: do nothing.
2. A saved preference in a cookie (`NEXT_LOCALE`).
3. The `Accept-Language` header.
4. The default locale.

### 5.2 Negotiating with `@formatjs/intl-localematcher` and `negotiator`

```bash
npm install @formatjs/intl-localematcher negotiator
npm install -D @types/negotiator
```

```ts
// middleware.ts
import { NextResponse, type NextRequest } from 'next/server'
import Negotiator from 'negotiator'
import { match } from '@formatjs/intl-localematcher'
import { defaultLocale, isLocale, locales } from '@/i18n/config'

const COOKIE = 'NEXT_LOCALE'

function getLocale(request: NextRequest): string {
  const cookie = request.cookies.get(COOKIE)?.value
  if (cookie && isLocale(cookie)) return cookie

  const headers = { 'accept-language': request.headers.get('accept-language') ?? '' }
  const languages = new Negotiator({ headers }).languages()
  try {
    return match(languages, locales as unknown as string[], defaultLocale)
  } catch {
    return defaultLocale
  }
}

export function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl

  const hasLocale = locales.some(
    (locale) => pathname === `/${locale}` || pathname.startsWith(`/${locale}/`)
  )
  if (hasLocale) return NextResponse.next()

  const locale = getLocale(request)
  const url = request.nextUrl.clone()
  url.pathname = `/${locale}${pathname === '/' ? '' : pathname}`
  return NextResponse.redirect(url)
}

export const config = {
  // Skip internals, API routes, and files with extensions
  matcher: ['/((?!api|_next/static|_next/image|favicon.ico|.*\\..*).*)'],
}
```

Notes:

- In Next.js 15 the file is still named `middleware.ts`. Newer releases rename the convention (`proxy.ts`), so check your version's docs.
- The matcher excludes static files and API routes so they are not redirected.
- A 307 redirect is not cached by default by browsers, which lets users change their language; do not use a permanent 308 for locale redirects because the right locale depends on the request.

### 5.3 Rewrite instead of redirect for the default locale

If you want `/about` to serve English without a prefix:

```ts
export function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl
  const pathLocale = locales.find((l) => pathname === `/${l}` || pathname.startsWith(`/${l}/`))

  if (pathLocale === defaultLocale) {
    // /en/about -> /about (canonical without prefix)
    const url = request.nextUrl.clone()
    url.pathname = pathname.replace(`/${defaultLocale}`, '') || '/'
    return NextResponse.redirect(url, 308)
  }

  if (!pathLocale) {
    // /about -> internally /en/about, URL stays /about
    const url = request.nextUrl.clone()
    url.pathname = `/${defaultLocale}${pathname}`
    return NextResponse.rewrite(url)
  }

  return NextResponse.next()
}
```

Trade-off: no auto-detection of a visitor's language for the root. Libraries like `next-intl` offer `localePrefix: 'as-needed'` that handles these cases for you.

### 5.4 Remembering the choice

When the user picks a language, set the cookie so middleware respects it next time (section 13).

### 5.5 Detection and SEO

Auto-redirecting by `Accept-Language` is convenient for people, but crawlers often send no language header and get the default. Do not rely on detection to make other languages indexable; use clean locale URLs and hreflang (section 11). Avoid forcing a redirect away from a URL where the locale is explicit.

### 5.6 Middleware and static generation

Middleware runs on every request in front of a cached page. It does not break static generation of `/en/about`; the redirect for `/about` simply happens first at the edge.

---

## 6. Static Generation per Locale

Locale pages can be fully static, giving CDN speed in every language.

### 6.1 `generateStaticParams` at the locale layout

```tsx
// app/[locale]/layout.tsx
import { locales } from '@/i18n/config'

export function generateStaticParams() {
  return locales.map((locale) => ({ locale }))
}
```

Next.js prerenders every child page for each locale unless the child is dynamic.

### 6.2 Combining locale and slug

```tsx
// app/[locale]/blog/[slug]/page.tsx
import { locales } from '@/i18n/config'
import { getAllPosts } from '@/lib/posts'

export async function generateStaticParams() {
  const params = await Promise.all(
    locales.map(async (locale) => {
      const posts = await getAllPosts(locale)
      return posts.map((p) => ({ locale, slug: p.slug }))
    })
  )
  return params.flat()
}

export const dynamicParams = false // unknown combinations 404
```

### 6.3 What makes a page dynamic

Reading `headers()`, `cookies()`, or uncached data makes the route dynamic. Do not read `Accept-Language` in a page for rendering; the locale comes from the URL. This is another reason to keep detection in middleware.

### 6.4 next-intl and `setRequestLocale`

With `next-intl`, calling a request-scoped API such as `getLocale()` can opt a route into dynamic rendering. To keep it static, call `setRequestLocale(locale)` in each layout and page before using translations (see 7.6).

### 6.5 Verifying

`next build` prints a route table. Each locale of a static page appears under `/[locale]` with the generated paths listed beneath it. A route marked dynamic means something is reading request data.

---

## 7. Using next-intl

`next-intl` integrates with the App Router, supports Server and Client Components, ICU message syntax, typed messages, and routing utilities.

### 7.1 Install

```bash
npm install next-intl
```

### 7.2 Routing configuration

```ts
// i18n/routing.ts
import { defineRouting } from 'next-intl/routing'

export const routing = defineRouting({
  locales: ['en', 'fr', 'ar'],
  defaultLocale: 'en',
  localePrefix: 'always', // or 'as-needed' | 'never'
})
```

### 7.3 Navigation helpers

```ts
// i18n/navigation.ts
import { createNavigation } from 'next-intl/navigation'
import { routing } from './routing'

export const { Link, redirect, usePathname, useRouter, getPathname } = createNavigation(routing)
```

These wrap Next.js primitives and automatically add or keep the locale prefix.

### 7.4 Middleware

```ts
// middleware.ts
import createMiddleware from 'next-intl/middleware'
import { routing } from './i18n/routing'

export default createMiddleware(routing)

export const config = {
  matcher: ['/', '/(ar|en|fr)/:path*', '/((?!api|_next|_vercel|.*\\..*).*)'],
}
```

It handles detection (cookie, `Accept-Language`), redirects, and sets alternate link headers for hreflang.

### 7.5 Request config (loading messages)

```ts
// i18n/request.ts
import { getRequestConfig } from 'next-intl/server'
import { hasLocale } from 'next-intl'
import { routing } from './routing'

export default getRequestConfig(async ({ requestLocale }) => {
  const requested = await requestLocale
  const locale = hasLocale(routing.locales, requested) ? requested : routing.defaultLocale

  return {
    locale,
    messages: (await import(`../messages/${locale}.json`)).default,
  }
})
```

### 7.6 Plugin and layout

```ts
// next.config.ts
import type { NextConfig } from 'next'
import createNextIntlPlugin from 'next-intl/plugin'

const withNextIntl = createNextIntlPlugin('./i18n/request.ts')

const nextConfig: NextConfig = {}

export default withNextIntl(nextConfig)
```

```tsx
// app/[locale]/layout.tsx
import { NextIntlClientProvider, hasLocale } from 'next-intl'
import { setRequestLocale } from 'next-intl/server'
import { notFound } from 'next/navigation'
import { routing } from '@/i18n/routing'

export function generateStaticParams() {
  return routing.locales.map((locale) => ({ locale }))
}

export default async function LocaleLayout({
  children,
  params,
}: {
  children: React.ReactNode
  params: Promise<{ locale: string }>
}) {
  const { locale } = await params
  if (!hasLocale(routing.locales, locale)) notFound()

  setRequestLocale(locale) // enables static rendering

  return (
    <html lang={locale} dir={locale === 'ar' ? 'rtl' : 'ltr'}>
      <body>
        <NextIntlClientProvider>{children}</NextIntlClientProvider>
      </body>
    </html>
  )
}
```

`NextIntlClientProvider` makes messages available to Client Components. By default it inherits messages from the server config; if bundle size matters, pass only the namespaces the client needs with the `messages` prop.

### 7.7 Messages

```json
// messages/en.json
{
  "HomePage": {
    "title": "Hello, {name}!",
    "inbox": "You have {count, plural, =0 {no messages} one {# message} other {# messages}}.",
    "terms": "By continuing you accept our <link>terms</link>."
  },
  "Nav": { "home": "Home", "about": "About" }
}
```

### 7.8 Using translations

Server Component (works with async APIs):

```tsx
// app/[locale]/page.tsx
import { getTranslations, setRequestLocale } from 'next-intl/server'

export default async function HomePage({ params }: { params: Promise<{ locale: string }> }) {
  const { locale } = await params
  setRequestLocale(locale)

  const t = await getTranslations('HomePage')
  return (
    <main>
      <h1>{t('title', { name: 'Ada' })}</h1>
      <p>{t('inbox', { count: 3 })}</p>
      <p>
        {t.rich('terms', {
          link: (chunks) => <a href="/terms">{chunks}</a>,
        })}
      </p>
    </main>
  )
}
```

Synchronous Server Components and Client Components use the hook:

```tsx
'use client'

import { useTranslations } from 'next-intl'

export function Greeting() {
  const t = useTranslations('Nav')
  return <nav>{t('home')}</nav>
}
```

`useTranslations` also works in non-async Server Components, and it does not ship messages to the browser in that case.

### 7.9 Metadata

```tsx
import { getTranslations } from 'next-intl/server'

export async function generateMetadata({ params }: { params: Promise<{ locale: string }> }) {
  const { locale } = await params
  const t = await getTranslations({ locale, namespace: 'Meta' })
  return { title: t('title'), description: t('description') }
}
```

### 7.10 Type-safe keys

```ts
// global.d.ts
import en from './messages/en.json'

declare module 'next-intl' {
  interface AppConfig {
    Messages: typeof en
    Locale: 'en' | 'fr' | 'ar'
  }
}
```

Now `t('title')` autocompletes and wrong keys fail at compile time. Check the current `next-intl` docs for the exact augmentation shape of your installed version, since the typing API has changed between major versions.

### 7.11 Localized pathnames

```ts
// i18n/routing.ts
export const routing = defineRouting({
  locales: ['en', 'fr'],
  defaultLocale: 'en',
  pathnames: {
    '/': '/',
    '/about': { en: '/about', fr: '/a-propos' },
    '/blog/[slug]': { en: '/blog/[slug]', fr: '/journal/[slug]' },
  },
})
```

```tsx
import { Link } from '@/i18n/navigation'

<Link href="/about">About</Link>                          // /en/about or /fr/a-propos
<Link href={{ pathname: '/blog/[slug]', params: { slug: 'hello' } }}>Post</Link>
```

Folder names stay in English; `next-intl` rewrites localized paths to them.

---

## 8. Navigation and Links Across Locales

### 8.1 DIY: a locale-aware Link

```tsx
// components/localized-link.tsx
import Link from 'next/link'
import type { ComponentProps } from 'react'
import type { Locale } from '@/i18n/config'

type Props = Omit<ComponentProps<typeof Link>, 'href'> & { href: string; locale: Locale }

export function LocalizedLink({ href, locale, ...rest }: Props) {
  const path = href.startsWith('/') ? href : `/${href}`
  return <Link href={`/${locale}${path === '/' ? '' : path}`} {...rest} />
}
```

### 8.2 Navigation in Client Components (DIY)

```tsx
'use client'

import { useParams, usePathname, useRouter } from 'next/navigation'

export function useLocalePath() {
  const { locale } = useParams<{ locale: string }>()
  return (path: string) => `/${locale}${path}`
}
```

### 8.3 Redirects in Server Code

```ts
import { redirect } from 'next/navigation'

export async function submit(locale: string) {
  'use server'
  redirect(`/${locale}/thank-you`)
}
```

With `next-intl`, import `redirect` from your `i18n/navigation` and pass `{ href, locale }`.

### 8.4 Pitfall: hard-coded absolute paths

Writing `<Link href="/about">` inside `[locale]` pages sends users to the un-prefixed URL and through the middleware redirect each time. Always go through a locale-aware helper.

---

## 9. Formatting Dates, Numbers, and Currencies

Never format manually with string concatenation. The built-in `Intl` APIs know locale rules.

### 9.1 Numbers and currency

```ts
new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' }).format(1234.5) // $1,234.50
new Intl.NumberFormat('de-DE', { style: 'currency', currency: 'EUR' }).format(1234.5) // 1.234,50 €
new Intl.NumberFormat('ar-EG').format(1234.5)                                         // ١٬٢٣٤٫٥
new Intl.NumberFormat('en', { notation: 'compact' }).format(1_250_000)                // 1.3M
new Intl.NumberFormat('en', { style: 'unit', unit: 'kilometer-per-hour' }).format(88) // 88 km/h
new Intl.NumberFormat('en', { style: 'percent' }).format(0.256)                       // 26%
```

### 9.2 Dates and times

```ts
const date = new Date('2025-03-09T14:30:00Z')

new Intl.DateTimeFormat('en-US', { dateStyle: 'long', timeStyle: 'short', timeZone: 'UTC' }).format(date)
// March 9, 2025 at 2:30 PM

new Intl.DateTimeFormat('fr-FR', { dateStyle: 'full', timeZone: 'Europe/Paris' }).format(date)
// dimanche 9 mars 2025

new Intl.DateTimeFormat('ja-JP', { dateStyle: 'medium', timeZone: 'Asia/Tokyo' }).format(date)
```

Always pass an explicit `timeZone` for server-rendered output. Without it, the server's timezone is used and the client may differ, which can cause hydration mismatches.

### 9.3 Relative time, lists, and display names

```ts
new Intl.RelativeTimeFormat('es', { numeric: 'auto' }).format(-1, 'day') // ayer
new Intl.ListFormat('en', { style: 'long', type: 'conjunction' }).format(['A', 'B', 'C']) // A, B, and C
new Intl.DisplayNames(['fr'], { type: 'region' }).of('JP') // Japon
new Intl.DisplayNames(['en'], { type: 'language' }).of('fr') // French
```

### 9.4 Plural rules

```ts
const pr = new Intl.PluralRules('ar')
pr.select(0)  // 'zero'
pr.select(1)  // 'one'
pr.select(2)  // 'two'
pr.select(5)  // 'few'
pr.select(11) // 'many'
```

### 9.5 A formatting helper per locale

```ts
// i18n/formatters.ts
import type { Locale } from './config'

export function createFormatters(locale: Locale, timeZone = 'UTC') {
  return {
    date: (d: Date | number, opts?: Intl.DateTimeFormatOptions) =>
      new Intl.DateTimeFormat(locale, { dateStyle: 'medium', timeZone, ...opts }).format(d),
    number: (n: number, opts?: Intl.NumberFormatOptions) =>
      new Intl.NumberFormat(locale, opts).format(n),
    currency: (n: number, currency: string) =>
      new Intl.NumberFormat(locale, { style: 'currency', currency }).format(n),
  }
}
```

Currency is not locale. The amount in euros stays euros whether the UI is English or German; only the formatting changes. Store the currency with the price.

### 9.6 With next-intl

```tsx
import { useFormatter, useNow, useTimeZone } from 'next-intl'

export function Order({ total, createdAt }: { total: number; createdAt: Date }) {
  const format = useFormatter()
  const now = useNow({ updateInterval: 60_000 })

  return (
    <div>
      <p>{format.number(total, { style: 'currency', currency: 'EUR' })}</p>
      <p>{format.dateTime(createdAt, { dateStyle: 'medium' })}</p>
      <p>{format.relativeTime(createdAt, now)}</p>
    </div>
  )
}
```

Set `timeZone` and `now` globally in `getRequestConfig` to prevent hydration differences:

```ts
return {
  locale,
  messages,
  timeZone: 'Europe/Berlin',
  formats: {
    dateTime: { short: { day: 'numeric', month: 'short', year: 'numeric' } },
  },
}
```

### 9.7 Hydration mismatches with dates

If a Server Component renders `new Date().toLocaleString()` and a Client Component re-renders it, server and client can disagree on time or timezone. Fix by:

- Passing an explicit `timeZone` and fixed timestamp from the server.
- Formatting only on the server.
- Using `suppressHydrationWarning` only for intentionally client-specific text.

---

## 10. Plurals, Rich Text, and ICU Messages

### 10.1 Why plain strings are not enough

English has two plural forms. Polish has three, Arabic six. A single `"{count} items"` string is wrong for most languages. ICU MessageFormat expresses the variants in one message.

### 10.2 Plural

```json
{
  "cart": "{count, plural, =0 {Your cart is empty} one {# item in your cart} other {# items in your cart}}"
}
```

```tsx
t('cart', { count: 0 })  // Your cart is empty
t('cart', { count: 1 })  // 1 item in your cart
t('cart', { count: 5 })  // 5 items in your cart
```

Arabic message with all forms:

```json
{
  "cart": "{count, plural, zero {سلتك فارغة} one {عنصر واحد} two {عنصران} few {# عناصر} many {# عنصرًا} other {# عنصر}}"
}
```

Translators need to provide the forms their language requires.

### 10.3 Select (gender and enumerations)

```json
{
  "invite": "{gender, select, female {She invited you} male {He invited you} other {They invited you}}"
}
```

### 10.4 Formatting inside messages

```json
{
  "receipt": "Paid {amount, number, ::currency/USD} on {date, date, medium}"
}
```

### 10.5 Rich text with components

```json
{ "legal": "Read the <terms>terms</terms> and <privacy>privacy policy</privacy>." }
```

```tsx
t.rich('legal', {
  terms: (chunks) => <Link href="/terms">{chunks}</Link>,
  privacy: (chunks) => <Link href="/privacy">{chunks}</Link>,
})
```

Translators move the tags as the grammar requires, so word order stays correct. This is better than splitting a sentence into three translatable pieces.

### 10.6 Avoid string concatenation

```tsx
// BAD: breaks word order in other languages
<p>{t('hello')} {user.name}, {t('welcome')}</p>

// GOOD: one message with a placeholder
<p>{t('greeting', { name: user.name })}</p>
```

### 10.7 Keys and namespaces

- Use nested namespaces per feature or page: `Checkout.payment.title`.
- Keep keys semantic (`checkout.pay`), not the source text.
- Avoid reusing one key for two meanings that could translate differently ("Order" as noun versus verb).
- Provide translator comments in your message files or tooling.

---

## 11. SEO: hreflang, Metadata, Sitemaps

Search engines need to know that `/en/about` and `/fr/about` are the same page in different languages.

### 11.1 `alternates.languages` in metadata

```tsx
// app/[locale]/about/page.tsx
import type { Metadata } from 'next'
import { locales } from '@/i18n/config'

const BASE = 'https://example.com'

export async function generateMetadata({
  params,
}: {
  params: Promise<{ locale: string }>
}): Promise<Metadata> {
  const { locale } = await params
  const path = '/about'

  return {
    title: 'About us',
    alternates: {
      canonical: `${BASE}/${locale}${path}`,
      languages: {
        ...Object.fromEntries(locales.map((l) => [l, `${BASE}/${l}${path}`])),
        'x-default': `${BASE}/en${path}`,
      },
    },
  }
}
```

This renders:

```html
<link rel="canonical" href="https://example.com/fr/about" />
<link rel="alternate" hreflang="en" href="https://example.com/en/about" />
<link rel="alternate" hreflang="fr" href="https://example.com/fr/about" />
<link rel="alternate" hreflang="x-default" href="https://example.com/en/about" />
```

Rules for hreflang:

- Every language version must link to all versions, including itself (reciprocal).
- Use absolute URLs.
- Add `x-default` for the fallback or language-picker page.
- Use valid codes (`en`, `en-GB`, `pt-BR`).
- Set `metadataBase` in the root layout so relative URLs resolve.

### 11.2 `metadataBase`

```tsx
export const metadata: Metadata = {
  metadataBase: new URL('https://example.com'),
}
```

### 11.3 `openGraph.locale`

```tsx
openGraph: {
  locale: 'fr_FR',
  alternateLocale: ['en_US', 'ar_AR'],
}
```

### 11.4 Localized sitemap

```ts
// app/sitemap.ts
import type { MetadataRoute } from 'next'
import { locales } from '@/i18n/config'

const BASE = 'https://example.com'
const paths = ['', '/about', '/blog']

export default function sitemap(): MetadataRoute.Sitemap {
  return paths.map((path) => ({
    url: `${BASE}/en${path}`,
    lastModified: new Date(),
    alternates: {
      languages: Object.fromEntries(locales.map((l) => [l, `${BASE}/${l}${path}`])),
    },
  }))
}
```

Google reads language alternates from sitemaps as well as from `<link>` tags.

### 11.5 `html lang`

Always set `<html lang={locale}>`. It helps screen readers choose the right pronunciation and helps translation tools.

### 11.6 Content quality

- Translate the whole page, including titles, descriptions, alt text, and structured data.
- Avoid machine-translated pages that are served without review.
- Do not auto-redirect search crawlers by IP or language; serve each locale URL as-is.
- Make a visible language switcher that uses real links (section 13), not only JavaScript.

---

## 12. Right-to-Left Languages

Arabic, Hebrew, Persian, and Urdu are written right to left.

### 12.1 Set direction on `<html>`

```tsx
<html lang={locale} dir={getDirection(locale)}>
```

Browsers then mirror text alignment, flex row order, and scrollbars.

### 12.2 Use CSS logical properties

Instead of physical left and right:

| Physical | Logical |
|----------|---------|
| `margin-left` | `margin-inline-start` |
| `padding-right` | `padding-inline-end` |
| `text-align: left` | `text-align: start` |
| `left: 0` | `inset-inline-start: 0` |
| `border-left` | `border-inline-start` |
| `float: left` | `float: inline-start` |

```css
.card {
  padding-inline: 1rem;
  margin-inline-start: auto;
  border-inline-start: 4px solid var(--accent);
}
```

### 12.3 Tailwind CSS

Tailwind v3.3+ has logical utilities: `ms-4`, `me-4`, `ps-4`, `pe-4`, `start-0`, `end-0`, `text-start`, `text-end`, and `rtl:` and `ltr:` variants.

```tsx
<div className="ms-4 ps-2 text-start rtl:rotate-180">
  <ArrowIcon className="rtl:-scale-x-100" />
</div>
```

### 12.4 Things to mirror and things not to

Mirror:

- Layout order, navigation, progress bars, sliders.
- Directional icons (back and forward arrows, chevrons).

Do not mirror:

- Media controls (play button), clocks, and phone numbers.
- Logos and brand imagery.
- Numerals (usually stay as they are, though some locales use local digits).

### 12.5 Mixed-direction content

Embedded English inside Arabic text can render punctuation in the wrong place. Use the `<bdi>` element or `dir="auto"` for user-generated content:

```tsx
<p>
  <bdi>{user.displayName}</bdi> commented
</p>
```

### 12.6 Fonts

Latin fonts may not contain Arabic, CJK, or Devanagari glyphs. With `next/font`, load a font that supports the script and scope it by locale.

```tsx
import { Inter, Noto_Naskh_Arabic } from 'next/font/google'

const inter = Inter({ subsets: ['latin'], variable: '--font-latin' })
const arabic = Noto_Naskh_Arabic({ subsets: ['arabic'], variable: '--font-arabic' })

// in layout:
<body className={`${inter.variable} ${arabic.variable}`}>
```

```css
html[lang='ar'] body { font-family: var(--font-arabic), sans-serif; }
```

### 12.7 Testing RTL

Flip `dir` in DevTools and in Playwright run a project with `locale: 'ar-EG'` and screenshot comparisons. Test long text, truncated text, and forms.

---

## 13. Locale Switcher and User Preference

### 13.1 Accessible link-based switcher (DIY)

```tsx
// components/locale-switcher.tsx
'use client'

import Link from 'next/link'
import { usePathname } from 'next/navigation'
import { locales, localeNames, type Locale } from '@/i18n/config'

export function LocaleSwitcher({ current }: { current: Locale }) {
  const pathname = usePathname() // e.g. /fr/about
  const rest = pathname.replace(/^\/[^/]+/, '') || '/'

  return (
    <nav aria-label="Language">
      <ul>
        {locales.map((l) => (
          <li key={l}>
            <Link
              href={`/${l}${rest === '/' ? '' : rest}`}
              hrefLang={l}
              lang={l}
              aria-current={l === current ? 'true' : undefined}
              onClick={() => {
                document.cookie = `NEXT_LOCALE=${l}; path=/; max-age=31536000; samesite=lax`
              }}
            >
              {localeNames[l]}
            </Link>
          </li>
        ))}
      </ul>
    </nav>
  )
}
```

Search params are lost when swapping `pathname` only; add `useSearchParams` if you need to keep them (wrap in Suspense).

### 13.2 With next-intl

```tsx
'use client'

import { useLocale } from 'next-intl'
import { usePathname, useRouter } from '@/i18n/navigation'
import { routing } from '@/i18n/routing'

export function LocaleSelect() {
  const locale = useLocale()
  const router = useRouter()
  const pathname = usePathname()

  return (
    <select
      aria-label="Language"
      value={locale}
      onChange={(e) => router.replace(pathname, { locale: e.target.value })}
    >
      {routing.locales.map((l) => (
        <option key={l} value={l}>{l.toUpperCase()}</option>
      ))}
    </select>
  )
}
```

### 13.3 Cookie rules

- Keep the cookie `SameSite=Lax`, long-lived (one year), and path `/`.
- A locale cookie is functional, but check your jurisdiction's consent rules.
- The URL always wins over the cookie when they disagree; the URL is what was requested.

### 13.4 Naming languages

Show each language in its own name ("Deutsch", "Español"), not translated into the current UI language, and do not use flags to represent languages (languages cross borders).

---

## 14. Translation Workflow and Type Safety

### 14.1 Keep keys in sync

A script can compare message files:

```ts
// scripts/check-messages.ts
import en from '../messages/en.json'
import fr from '../messages/fr.json'

function flatten(obj: Record<string, unknown>, prefix = ''): string[] {
  return Object.entries(obj).flatMap(([k, v]) =>
    typeof v === 'object' && v !== null
      ? flatten(v as Record<string, unknown>, `${prefix}${k}.`)
      : [`${prefix}${k}`]
  )
}

const base = new Set(flatten(en))
const other = new Set(flatten(fr))
const missing = [...base].filter((k) => !other.has(k))
const extra = [...other].filter((k) => !base.has(k))

if (missing.length || extra.length) {
  console.error({ missing, extra })
  process.exit(1)
}
```

Run it in CI so a missing translation fails the build before it reaches users.

### 14.2 Translation management

- Use a platform (Crowdin, Lokalise, Phrase, Tolgee, Weblate) with a GitHub integration so translators never edit JSON by hand.
- Export ICU or JSON per locale to `messages/`.
- Provide context and screenshots for translators.

### 14.3 Fallbacks

Decide what happens for a missing key: fall back to the default language, show the key in development, and log in production.

```ts
// next-intl request config
return {
  locale,
  messages,
  onError(error) {
    if (process.env.NODE_ENV === 'development') console.error(error)
  },
  getMessageFallback({ namespace, key }) {
    return `${namespace}.${key}`
  },
}
```

### 14.4 Merging with default messages

```ts
const defaults = (await import(`../messages/${routing.defaultLocale}.json`)).default
const localized = (await import(`../messages/${locale}.json`)).default
return { locale, messages: { ...defaults, ...localized } }
```

Shallow merge covers top-level namespaces only; use a deep merge for nested keys.

### 14.5 Pseudo-localization

Generate a fake locale (`en-XA`) that expands and accents strings (`[Ĥéļļö !!!]`) to catch hard-coded text and layout overflow early.

---

## 15. Testing and Pitfalls

### 15.1 Unit-testing components with messages

```tsx
import { NextIntlClientProvider } from 'next-intl'
import { render, screen } from '@testing-library/react'
import messages from '@/messages/en.json'

function renderWithIntl(ui: React.ReactElement, locale = 'en') {
  return render(
    <NextIntlClientProvider locale={locale} messages={messages}>
      {ui}
    </NextIntlClientProvider>
  )
}

it('renders translated title', () => {
  renderWithIntl(<Greeting />)
  expect(screen.getByText('Home')).toBeInTheDocument()
})
```

### 15.2 E2E tests per locale

```ts
import { test, expect } from '@playwright/test'

test.describe('French', () => {
  test.use({ locale: 'fr-FR' })

  test('redirects / to /fr', async ({ page }) => {
    await page.goto('/')
    await expect(page).toHaveURL(/\/fr$/)
    await expect(page.locator('html')).toHaveAttribute('lang', 'fr')
  })
})
```

### 15.3 Global `not-found`

With `[locale]` containing the root layout, a request that matches no locale (for example `/unknown/path`) has no layout. Provide a root `app/not-found.tsx` and `app/layout.tsx` minimal fallbacks if needed, or have middleware redirect all unmatched paths to a locale. With `next-intl` follow its docs for a catch-all `[...rest]` route that calls `notFound()`.

### 15.4 Common pitfalls

| Pitfall | Fix |
|---------|-----|
| Dictionary shipped to client | Load in Server Components; pass slices as props |
| Locale pages become dynamic | Avoid `headers()`/`cookies()` in pages; use `setRequestLocale` with next-intl |
| Hydration mismatch on dates | Explicit `timeZone`, consistent `now` |
| Un-prefixed links | Use locale-aware `Link` |
| Redirect loops | Exclude `_next`, `api`, static files in the middleware matcher |
| Missing hreflang reciprocity | Generate alternates from one source of truth |
| Hard-coded plural logic (`count === 1 ? ...`) | ICU plural |
| Concatenated sentences | One message with placeholders or rich text |
| Layout overflow in German or Finnish | Flexible layouts, test long strings |
| Using flags for languages | Use language names |
| Currency inferred from locale | Store currency with the price |

### 15.5 Performance considerations

- Message files grow with the app; split by namespace and load only what each route needs, or pass only needed messages to client providers.
- Locale static params multiply build time (locales times pages). Use ISR or `dynamicParams = true` for long-tail content.
- CDN caching works well because each locale has its own URL.

---

## Quick Cheat Sheet

| Task | How |
|------|-----|
| Locale in URL | `app/[locale]/...` with `generateStaticParams` returning all locales |
| `params` in Next.js 15 | `const { locale } = await params` |
| Detect locale | Middleware: cookie, then `Accept-Language` via `negotiator` plus `@formatjs/intl-localematcher`, then default |
| Skip static files in middleware | `matcher: ['/((?!api|_next|.*\\..*).*)']` |
| Load messages | `import(`./dictionaries/${locale}.json`)` in a `server-only` module |
| next-intl setup | `defineRouting`, `createNavigation`, `createMiddleware`, `getRequestConfig`, `createNextIntlPlugin` |
| Static rendering with next-intl | `setRequestLocale(locale)` in layouts and pages |
| Server translations | `await getTranslations('Namespace')` |
| Client translations | `useTranslations('Namespace')` |
| Plural | `{count, plural, =0 {none} one {# item} other {# items}}` |
| Rich text | `t.rich('key', { b: (c) => <b>{c}</b> })` |
| Numbers/dates | `Intl.NumberFormat`, `Intl.DateTimeFormat` with explicit `timeZone` |
| hreflang | `alternates.languages` in `generateMetadata`, plus `x-default` |
| Sitemap | `alternates.languages` per entry in `app/sitemap.ts` |
| RTL | `<html dir="rtl">`, logical CSS properties, Tailwind `ms-*`/`ps-*`/`rtl:` |
| Switcher | Real links, set `NEXT_LOCALE` cookie, native language names |
| Verify static | `next build` route table |

---

## Practice Questions

**1. Does the App Router support the `i18n` option in `next.config.js`? How do you implement locale routing instead?**

<details>
<summary>Answer</summary>

No, that option belongs to the Pages Router. In the App Router you place routes under a dynamic `[locale]` segment, detect and redirect the locale in middleware, load messages yourself or via a library such as `next-intl`, and emit hreflang metadata manually.
</details>

**2. Why is `params` awaited in Next.js 15 locale layouts and pages?**

<details>
<summary>Answer</summary>

In Next.js 15, `params` (and `searchParams`) became Promises to support async rendering optimizations, so you write `const { locale } = await params`. Synchronous access still works in some places with a deprecation warning but should not be relied on.
</details>

**3. Describe a sensible locale detection order in middleware.**

<details>
<summary>Answer</summary>

If the URL already has a supported locale, continue. Otherwise use a saved preference cookie, then negotiate the `Accept-Language` header against supported locales, and finally fall back to the default locale. Redirect to the prefixed URL.
</details>

**4. How do you make every locale of a page statically generated?**

<details>
<summary>Answer</summary>

Export `generateStaticParams` returning all locales (and combine with other params like slugs where needed), and avoid reading `headers()`, `cookies()`, or uncached data in the page. With `next-intl`, call `setRequestLocale(locale)` in layouts and pages so it does not read request headers.
</details>

**5. Why should dictionaries be loaded in Server Components rather than shipped to the client?**

<details>
<summary>Answer</summary>

Server Components render to HTML and the RSC payload, so translation files are not included in the client bundle. This keeps JavaScript small and avoids downloading unused languages or unused keys. Pass only the strings a Client Component needs as props.
</details>

**6. What is wrong with `count === 1 ? 'item' : 'items'` for pluralization?**

<details>
<summary>Answer</summary>

It encodes English plural rules only. Languages like Arabic, Russian, or Polish have multiple plural categories. Use ICU MessageFormat (`{count, plural, ...}`) or `Intl.PluralRules` so translators can supply every form their language requires.
</details>

**7. What is hreflang and how do you generate it in the App Router?**

<details>
<summary>Answer</summary>

hreflang tells search engines which URL serves which language or region. Generate it with `alternates.languages` in `generateMetadata` (a map of language code to absolute URL, plus `x-default`), and optionally in the sitemap through `alternates.languages`. Every version must reference all versions including itself.
</details>

**8. How do you support right-to-left languages properly?**

<details>
<summary>Answer</summary>

Set `dir="rtl"` and `lang` on `<html>` from the locale, write CSS with logical properties (`margin-inline-start`, `padding-inline-end`, `text-align: start`) or Tailwind logical utilities, mirror directional icons, load fonts that support the script, and use `<bdi>` or `dir="auto"` for mixed-direction user content.
</details>

**9. Why can formatting dates on the server cause hydration mismatches, and how do you avoid it?**

<details>
<summary>Answer</summary>

The server and browser may be in different time zones or compute "now" at different moments, so the text differs. Pass an explicit `timeZone`, render from a fixed timestamp supplied by the server, configure `timeZone` and `now` globally in the i18n library, or format only in one environment.
</details>

**10. Why is auto-redirecting by `Accept-Language` not enough for international SEO?**

<details>
<summary>Answer</summary>

Crawlers often send no language header and will only see the default version; they need distinct, crawlable URLs per language, reciprocal hreflang annotations, a localized sitemap, and correct `lang` attributes. Redirect detection is a convenience for people, not a way to expose languages to search engines.
</details>
