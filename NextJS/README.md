# Next.js Notes: Learning Roadmap

### Concepts explained step by step, from the basics to advanced

---

Target: **Next.js 15 App Router with React 19**, TypeScript examples. Each concept has its own file. Follow the stages in order; each stage builds on the previous one.

**Prerequisite:** [React notes](../React-hooks/README.md): components, props, state, effects and the React 19 hooks.
**Companion:** [React with Next.js: SSR and Server Components](../React-hooks/27-react-nextjs-ssr-and-server-components.md) gives the React-side view of the same ideas.

---

## Table of Contents

1. [How to Use This Roadmap](#1-how-to-use-this-roadmap)
2. [Stage 1: Foundations](#2-stage-1-foundations)
3. [Stage 2: Data and Rendering](#3-stage-2-data-and-rendering)
4. [Stage 3: Backend Features](#4-stage-3-backend-features)
5. [Stage 4: UI, Content and Discovery](#5-stage-4-ui-content-and-discovery)
6. [Stage 5: Full-Stack Application Concerns](#6-stage-5-full-stack-application-concerns)
7. [Stage 6: Quality, Configuration and Delivery](#7-stage-6-quality-configuration-and-delivery)
8. [Stage 7: Legacy and Architecture](#8-stage-7-legacy-and-architecture)
9. [Suggested Learning Order](#9-suggested-learning-order)
10. [Version Notes](#10-version-notes)

---

## 1. How to Use This Roadmap

- Read the stages top to bottom the first time; later, jump to a single file as a reference.
- Every note ends with a **Quick Cheat Sheet** and **10 Practice Questions** with answers hidden in collapsible sections.
- Build the examples in a scratch project created with `npx create-next-app@15` and run `npm run build` often; the route table in the build output shows how each route is rendered.

---

## 2. Stage 1: Foundations

What Next.js is, how a project is organized, how routing and navigation work, and the server/client component model.

| # | Note | Description |
| --- | --- | --- |
| 00 | [Introduction and Setup](00-nextjs-introduction-and-setup.md) | What Next.js is, why it beats a plain SPA, rendering overview, create-next-app, dev/build/start, Turbopack, versions |
| 01 | [Project Structure and the App Router](01-nextjs-project-structure-and-app-router.md) | `app/` directory, special files, `src/`, `public/`, colocation, private folders, aliases, Pages vs App Router |
| 02 | [Routing](02-nextjs-routing.md) | Dynamic, catch-all and optional segments, route groups, parallel and intercepting routes, async `params`, `generateStaticParams` |
| 03 | [Layouts, Templates and Navigation](03-nextjs-layouts-templates-and-navigation.md) | Layouts, templates, `Link`, prefetching, navigation hooks, `redirect`/`notFound`, loading and error UI |
| 04 | [Server and Client Components](04-nextjs-server-and-client-components.md) | RSC model, `"use client"`, `"use server"`, composition rules, props, context, `server-only`, bundle impact |

---

## 3. Stage 2: Data and Rendering

How data gets into components, how it is cached, and how pages are rendered.

| # | Note | Description |
| --- | --- | --- |
| 05 | [Data Fetching and Caching](05-nextjs-data-fetching-and-caching.md) | Fetching in Server Components, request memoization, the caching layers, revalidation |
| 06 | [Rendering Strategies](06-nextjs-rendering-strategies.md) | Static, dynamic, streaming, ISR and partial prerendering, and how to choose per route |

---

## 4. Stage 3: Backend Features

Server-side code that lives in the same project.

| # | Note | Description |
| --- | --- | --- |
| 07 | [Server Actions and Forms](07-nextjs-server-actions-and-forms.md) | Mutations from forms and handlers, validation, pending and optimistic UI |
| 08 | [Route Handlers and APIs](08-nextjs-route-handlers-and-apis.md) | `route.ts` HTTP endpoints, request and response helpers, webhooks |
| 09 | [Middleware](09-nextjs-middleware.md) | Request interception for redirects, rewrites, headers and lightweight auth checks |

---

## 5. Stage 4: UI, Content and Discovery

Making pages look good, load fast and be findable.

| # | Note | Description |
| --- | --- | --- |
| 10 | [Styling, Fonts and Images](10-nextjs-styling-fonts-and-images.md) | CSS Modules, Tailwind, `next/font`, `next/image`, static assets |
| 11 | [Metadata and SEO](11-nextjs-metadata-and-seo.md) | Metadata API, Open Graph, sitemaps, robots, structured data |

---

## 6. Stage 5: Full-Stack Application Concerns

The pieces every real application needs.

| # | Note | Description |
| --- | --- | --- |
| 12 | [Authentication](12-nextjs-authentication.md) | Sessions, cookies, protecting routes and data, auth libraries |
| 13 | [Database Integration](13-nextjs-database-integration.md) | ORMs and drivers, connection handling, data access layer |
| 14 | [State Management and Client State](14-nextjs-state-management-and-client-state.md) | URL state, context, Zustand, TanStack Query in the App Router |

---

## 7. Stage 6: Quality, Configuration and Delivery

Tuning, verifying and shipping.

| # | Note | Description |
| --- | --- | --- |
| 15 | [Configuration, Env and TypeScript](15-nextjs-configuration-env-and-typescript.md) | `next.config`, environment variables, TypeScript setup, typed routes |
| 16 | [Performance Optimization](16-nextjs-performance-optimization.md) | Core Web Vitals, bundle analysis, lazy loading, caching strategies |
| 17 | [Testing](17-nextjs-testing.md) | Unit, component and end-to-end testing of Next.js apps |
| 18 | [Internationalization](18-nextjs-internationalization.md) | Locale routing, translations, formatting |
| 19 | [Deployment](19-nextjs-deployment.md) | Vercel, Node server, Docker, static export, self-hosting |

---

## 8. Stage 7: Legacy and Architecture

Reading older codebases and structuring large ones.

| # | Note | Description |
| --- | --- | --- |
| 20 | [Pages Router](20-nextjs-pages-router.md) | The legacy `pages/` router: `getServerSideProps`, `getStaticProps`, `_app`, migration |
| 21 | [Best Practices and Architecture](21-nextjs-best-practices-and-architecture.md) | Folder strategies, data access layers, security, common pitfalls |

---

## 9. Suggested Learning Order

```
React fundamentals (../React-hooks)
        |
00 Intro -> 01 Structure -> 02 Routing -> 03 Layouts/Navigation -> 04 Server vs Client
        |
05 Data fetching and caching -> 06 Rendering strategies
        |
07 Server Actions -> 08 Route Handlers -> 09 Middleware
        |
10 Styling/Fonts/Images -> 11 Metadata/SEO
        |
12 Auth -> 13 Database -> 14 Client state
        |
15 Config/Env/TS -> 16 Performance -> 17 Testing -> 18 i18n -> 19 Deployment
        |
20 Pages Router (as needed) -> 21 Best practices
```

A faster path to a working app: 00, 01, 02, 04, 05, 07, 10, 19. Then fill in the remaining notes as the project needs them.

---

## 10. Version Notes

- These notes target **Next.js 15** (App Router, React 19). Notes 00 to 04 were checked against a real `create-next-app@15` scaffold (`next@15.5.x`, `react@19.1`) and a production build.
- Key changes introduced in 15: async `params`, `searchParams`, `cookies()` and `headers()`; `fetch` and GET Route Handlers uncached by default; `next.config.ts`; Turbopack stable in dev.
- **Next.js 16** is already available. It makes Turbopack the default, renames `middleware.ts` to `proxy.ts`, and introduces explicit caching with `"use cache"`. The fundamentals in these notes still apply; look for the "version 16" remarks where behavior differs.
