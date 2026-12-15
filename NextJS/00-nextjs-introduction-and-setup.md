# Next.js Introduction and Setup

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Is Next.js](#1-what-is-nextjs)
2. [Why Next.js Instead of Plain React or Vite](#2-why-nextjs-instead-of-plain-react-or-vite)
3. [What You Get Out of the Box](#3-what-you-get-out-of-the-box)
4. [Rendering Overview](#4-rendering-overview)
5. [Prerequisites and Mental Model](#5-prerequisites-and-mental-model)
6. [Creating a Project with create-next-app](#6-creating-a-project-with-create-next-app)
7. [create-next-app Options and Flags](#7-create-next-app-options-and-flags)
8. [What the Generated Project Contains](#8-what-the-generated-project-contains)
9. [dev, build and start](#9-dev-build-and-start)
10. [Turbopack](#10-turbopack)
11. [Reading the Build Output](#11-reading-the-build-output)
12. [Versions and the Release Timeline](#12-versions-and-the-release-timeline)
13. [Manual Installation](#13-manual-installation)
14. [Editor, Linting and TypeScript Setup](#14-editor-linting-and-typescript-setup)
15. [Your First Page and First Change](#15-your-first-page-and-first-change)
16. [Common Setup Problems](#16-common-setup-problems)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. What Is Next.js

Next.js is a **full-stack React framework** made by Vercel. React on its own is only a library for building user interfaces. It does not tell you how to do routing, how to fetch data on a server, how to bundle code, how to optimize images, or how to deploy. Next.js fills in all those gaps with conventions and tooling, so you can build a complete web application (frontend and backend) in one project.

A useful way to think about it:

```
React      = the UI engine (components, state, hooks)
Next.js    = React + router + server + bundler + optimizations + conventions
```

Key facts:

- Written in TypeScript/JavaScript, runs on **Node.js** (and optionally on the Edge runtime).
- The **App Router** (the `app/` directory) is the modern, recommended router. It is built on React Server Components, Suspense and Server Actions.
- The older **Pages Router** (the `pages/` directory) still works and is covered in `20-nextjs-pages-router.md`.
- It is used for marketing sites, blogs, dashboards, e-commerce, SaaS products and anything that benefits from fast first load and good SEO.

### A first taste

This is a complete, working page in Next.js. No router config, no fetch boilerplate on the client:

```tsx
// src/app/page.tsx
export default async function HomePage() {
  const res = await fetch("https://jsonplaceholder.typicode.com/posts?_limit=3");
  const posts: { id: number; title: string }[] = await res.json();

  return (
    <main>
      <h1>Latest posts</h1>
      <ul>
        {posts.map((p) => (
          <li key={p.id}>{p.title}</li>
        ))}
      </ul>
    </main>
  );
}
```

Notice three things:

1. The component is `async`. That is allowed because it runs on the **server**.
2. The file path (`app/page.tsx`) decides the URL (`/`).
3. The browser receives finished HTML, not a spinner that waits for JavaScript.

---

## 2. Why Next.js Instead of Plain React or Vite

A plain React app (for example created with Vite) is a **Single Page Application (SPA)**. The server sends an almost empty HTML file and a JavaScript bundle. The browser downloads the bundle, runs React, fetches data, and only then shows content.

```html
<!-- What a Vite React SPA sends to the browser -->
<body>
  <div id="root"></div>
  <script type="module" src="/assets/index-abc123.js"></script>
</body>
```

Problems with this approach:

| Problem | Effect |
| --- | --- |
| Empty HTML on first load | Slower First Contentful Paint, blank screen while JS loads |
| Content only exists after JS runs | Weaker SEO and poor link previews (social cards) |
| Data fetched from the browser after load | Request waterfalls: HTML, then JS, then API call, then render |
| You pick and wire everything yourself | Router, bundler config, SSR, image handling, code splitting |
| No backend in the project | You need a separate API server for secrets and database access |

### Side-by-side comparison

| Topic | React + Vite (SPA) | Next.js (App Router) |
| --- | --- | --- |
| Routing | Add `react-router` and configure it | File-system routing, zero config |
| First render | Client only | Server renders HTML, then hydrates |
| SEO | Needs extra work | Built in (metadata API, server HTML) |
| Data fetching | `useEffect` or TanStack Query on client | `async` Server Components, direct DB access |
| Backend code | Separate project | Route Handlers and Server Actions in the same repo |
| Code splitting | Manual `lazy()` | Automatic per route |
| Image/font optimization | DIY | `next/image`, `next/font` |
| Rendering modes | CSR only | Static, dynamic, streaming, ISR, mix per route |
| Dev server speed | Very fast (Vite) | Fast (Turbopack) |
| Deployment | Any static host | Node server, serverless, static export, Docker |
| Learning curve | Lower | Higher (server/client boundary, caching) |

### When plain React/Vite is still the right choice

Next.js is not always the answer:

- A purely client-side internal tool behind a login, where SEO and first-load HTML do not matter.
- A widget or embeddable app that must be one static bundle.
- You already have a separate backend and want the thinnest possible frontend.
- You want to keep infrastructure as simple as "upload static files to a CDN".

### When Next.js wins

- Public pages that must be indexed by search engines.
- Pages where the first paint speed matters (landing pages, product pages, blogs).
- You want one codebase and one deployment for UI and API.
- You want to keep secrets (API keys, database credentials) off the client by default.
- A mix of static, dynamic and real-time pages in one app.

---

## 3. What You Get Out of the Box

Everything below is included without extra libraries:

1. **File-system routing**: folders become URLs.
2. **Layouts**: shared UI that persists across navigations.
3. **React Server Components**: components that run only on the server and send zero JavaScript to the client.
4. **Streaming and Suspense**: send parts of the page as they become ready.
5. **Data fetching**: `fetch` in components, with caching and revalidation controls.
6. **Server Actions**: call server functions from forms and event handlers without writing an API.
7. **Route Handlers**: `route.ts` files that define HTTP endpoints (GET, POST, ...).
8. **Middleware**: code that runs before a request is completed (redirects, auth checks, rewrites).
9. **Image optimization**: `next/image` resizes, lazy-loads and serves modern formats.
10. **Font optimization**: `next/font` self-hosts fonts with zero layout shift.
11. **Metadata API**: titles, Open Graph tags, sitemaps, robots, all typed.
12. **CSS support**: global CSS, CSS Modules, Sass, Tailwind (via a flag).
13. **TypeScript support**: automatic `tsconfig.json`, generated types for routes.
14. **Environment variables**: `.env` files with a public/private split.
15. **Built-in bundling and compilation**: Turbopack and SWC, no Webpack config required.
16. **Fast Refresh**: instant feedback while editing, state preserved.

---

## 4. Rendering Overview

"Rendering" means turning React components into HTML. The big question is **where** and **when** it happens. Next.js lets you choose, even per route.

### The four words you must know

| Term | Where | When | Typical use |
| --- | --- | --- | --- |
| **CSR** (Client-Side Rendering) | Browser | At runtime, after JS loads | Highly interactive widgets, dashboards |
| **SSR** (Server-Side Rendering) | Server | On every request | Personalized or always-fresh pages |
| **SSG** (Static Site Generation) | Server/build machine | At build time, once | Blog posts, docs, marketing pages |
| **ISR** (Incremental Static Regeneration) | Server | At build, then re-generated in the background | Product pages, content that changes occasionally |

### Static versus dynamic in the App Router

In the App Router you do not "pick SSR or SSG" with a special function. Instead, Next.js decides for each route:

- A route is **static** by default if it only uses data that can be known at build time.
- A route becomes **dynamic** if it uses request-time information: `cookies()`, `headers()`, `searchParams`, uncached `fetch`, or you set `export const dynamic = "force-dynamic"`.

```tsx
// Static: nothing here depends on the request
export default function About() {
  return <h1>About us</h1>;
}
```

```tsx
// Dynamic: reading cookies depends on the request
import { cookies } from "next/headers";

export default async function Dashboard() {
  const cookieStore = await cookies(); // async in Next.js 15
  const theme = cookieStore.get("theme")?.value ?? "light";
  return <p>Your theme: {theme}</p>;
}
```

### Hydration in one paragraph

The server sends HTML so the user sees content immediately. Then the browser downloads the JavaScript for the **Client Components** on the page, and React "hydrates" them: it attaches event handlers to the existing HTML so it becomes interactive. Server Components never hydrate; they ship no JavaScript at all. This is why Next.js pages feel fast: the content shows first, interactivity follows.

### Streaming in one paragraph

A slow part of the page (a database query, for example) does not have to block the whole page. Wrap it in `<Suspense>` (or add a `loading.tsx` file) and Next.js sends the fast parts first, then streams the slow part in when it is ready.

A deeper treatment lives in `06-nextjs-rendering-strategies.md`, and in the companion `../React-hooks/27-react-nextjs-ssr-and-server-components.md`.

---

## 5. Prerequisites and Mental Model

Before starting you should be comfortable with:

- HTML, CSS and modern JavaScript (ES modules, async/await, destructuring).
- React fundamentals: components, props, state, effects, hooks. See `../React-hooks/README.md`.
- Basic TypeScript: types, interfaces, generics. Examples here use TypeScript.
- Basic terminal usage and npm.

### The mental model that unlocks Next.js

Every component in the App Router lives in one of two "worlds":

```
SERVER WORLD (default)                 CLIENT WORLD ("use client")
-----------------------                ----------------------------
runs on the server only                runs on server (first HTML) AND browser
can be async                           cannot be async
can read DB, env secrets, files        can use useState, useEffect, onClick
ships zero JS to browser               JS is downloaded and hydrated
cannot use state/effects/events        cannot import server-only code
```

Almost every confusing Next.js error comes from mixing these two worlds incorrectly. The full rules are in `04-nextjs-server-and-client-components.md`.

---

## 6. Creating a Project with create-next-app

`create-next-app` is the official scaffolding tool. Requirements for Next.js 15:

- **Node.js 18.18 or later** (Node 20 or 22 LTS recommended).
- macOS, Windows (including WSL) or Linux.

### The interactive way

```bash
npx create-next-app@latest
```

It asks a series of questions. In the Next.js 15 era they were:

```
What is your project named?  my-app
Would you like to use TypeScript?  Yes
Would you like to use ESLint?  Yes
Would you like to use Tailwind CSS?  No
Would you like your code inside a `src/` directory?  Yes
Would you like to use App Router? (recommended)  Yes
Would you like to use Turbopack for `next dev`?  Yes
Would you like to customize the import alias (`@/*` by default)?  No
```

Then:

```bash
cd my-app
npm run dev
```

Open `http://localhost:3000`.

### With other package managers

```bash
npx create-next-app@latest my-app
yarn create next-app my-app
pnpm create next-app my-app
bun create next-app my-app
```

### Pinning the version

If you are following Next.js 15 material while a newer major version is the default `latest`, pin the major:

```bash
npx create-next-app@15 my-app
```

This note was verified by scaffolding with `create-next-app@15`, which installed `next@15.5.x`, `react@19.1`, and generated `next dev --turbopack`.

### A fully non-interactive one-liner

```bash
npx create-next-app@15 my-app \
  --ts --app --eslint --tailwind --src-dir \
  --turbopack --import-alias "@/*" --use-npm --yes
```

`--yes` accepts the defaults for any option you did not specify, which is ideal for scripts and CI.

---

## 7. create-next-app Options and Flags

| Flag | Meaning |
| --- | --- |
| `--ts`, `--typescript` | Initialize as a TypeScript project (default) |
| `--js`, `--javascript` | Initialize as a JavaScript project |
| `--tailwind` / `--no-tailwind` | Add or skip Tailwind CSS configuration |
| `--eslint` / `--no-eslint` | Add or skip ESLint with `eslint-config-next` |
| `--app` | Use the App Router |
| `--api` | Create a project with only a Route Handler API (no UI) in newer versions |
| `--src-dir` / `--no-src-dir` | Put code in `src/` or at the project root |
| `--turbopack` | Use Turbopack for `next dev` (default in recent versions) |
| `--import-alias "@/*"` | Configure the path alias in `tsconfig.json` |
| `--use-npm` / `--use-yarn` / `--use-pnpm` / `--use-bun` | Choose the package manager |
| `--example <name or url>` | Bootstrap from an example in the Next.js repo or a GitHub URL |
| `--empty` | Create a minimal project with almost no boilerplate |
| `--skip-install` | Do not run the install step |
| `--disable-git` | Skip git initialization |
| `--yes` | Use previous or default answers for unspecified options |
| `--reset-preferences` | Forget saved preferences |

> The exact set of flags changes between releases. Run `npx create-next-app@latest --help` to see what your version supports.

### Examples from the official repo

```bash
npx create-next-app@latest --example with-supabase my-app
npx create-next-app@latest --example https://github.com/user/repo
```

### Which options should you pick?

- **TypeScript**: yes. Next.js generates route types and catches many errors at compile time.
- **ESLint**: yes. `eslint-config-next` catches Next-specific mistakes such as using `<a>` instead of `<Link>`.
- **Tailwind**: optional; popular, but not required. Covered in `10-nextjs-styling-fonts-and-images.md`.
- **`src/` directory**: a matter of taste. It separates application code from config files at the root. Many teams like it.
- **App Router**: yes for all new projects.
- **Turbopack**: yes for development speed.
- **Import alias**: keep `@/*`, which makes imports like `@/components/Button` possible.

---

## 8. What the Generated Project Contains

Created with `--ts --app --eslint --src-dir --turbopack` (verified output):

```
my-app/
├── public/                 static files served from the site root
├── src/
│   └── app/
│       ├── favicon.ico
│       ├── globals.css
│       ├── layout.tsx      root layout (required)
│       ├── page.tsx        the "/" route
│       └── page.module.css
├── eslint.config.mjs       ESLint flat config
├── next-env.d.ts           Next.js type references (do not edit)
├── next.config.ts          Next.js configuration (TypeScript supported in 15)
├── package.json
├── package-lock.json
├── README.md
└── tsconfig.json
```

### package.json

```json
{
  "name": "my-app",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev --turbopack",
    "build": "next build --turbopack",
    "start": "next start",
    "lint": "eslint"
  },
  "dependencies": {
    "react": "19.1.0",
    "react-dom": "19.1.0",
    "next": "15.5.29"
  },
  "devDependencies": {
    "typescript": "^5",
    "@types/node": "^20",
    "@types/react": "^19",
    "@types/react-dom": "^19",
    "eslint": "^9",
    "eslint-config-next": "15.5.29"
  }
}
```

Only three runtime dependencies are needed: `next`, `react` and `react-dom`.

### next.config.ts

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  /* config options here */
};

export default nextConfig;
```

Supported config file names: `next.config.js`, `next.config.mjs`, `next.config.ts` (TypeScript config files came in Next.js 15). Details in `15-nextjs-configuration-env-and-typescript.md`.

### tsconfig.json (key parts)

```json
{
  "compilerOptions": {
    "target": "ES2017",
    "lib": ["dom", "dom.iterable", "esnext"],
    "strict": true,
    "noEmit": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "jsx": "preserve",
    "incremental": true,
    "plugins": [{ "name": "next" }],
    "paths": { "@/*": ["./src/*"] }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

- `plugins: [{ "name": "next" }]` enables the Next.js TypeScript language service plugin (warns about invalid exports in layouts and pages, for example).
- `paths` defines the `@/*` alias.
- `.next/types` holds types Next generates for your routes.

### The root layout

```tsx
// src/app/layout.tsx
import type { Metadata } from "next";
import "./globals.css";

export const metadata: Metadata = {
  title: "My App",
  description: "Generated by create-next-app",
};

export default function RootLayout({
  children,
}: Readonly<{ children: React.ReactNode }>) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

The root layout **must** contain `<html>` and `<body>`. Next.js does not add them for you.

---

## 9. dev, build and start

Three scripts cover the whole lifecycle.

### next dev

```bash
npm run dev          # next dev --turbopack
npm run dev -- -p 3011   # choose a port
```

What it does:

- Starts a development server with **Fast Refresh** (edit a file, see the change without losing state).
- Compiles routes **on demand**, the first time you visit them.
- Shows rich error overlays in the browser.
- Does **not** represent production performance. Caching behavior differs and pages are not pre-built.

Useful flags: `-p <port>`, `-H <hostname>` (use `0.0.0.0` to allow LAN access), `--turbopack`, `--experimental-https` (local HTTPS).

### next build

```bash
npm run build        # next build
```

What it does:

- Type-checks and lints (in Next.js 15; linting during build was removed from `next build` in version 16).
- Compiles and optimizes your code (minification, tree shaking, code splitting).
- **Pre-renders static routes** to HTML and JSON files.
- Creates the `.next/` output folder.
- Prints a route table showing how every route will be rendered.

A build fails if there is a type error or an invalid file convention. That is a feature: it is better to fail in CI than in production.

### next start

```bash
npm run start        # next start
```

- Starts the **production server** using the output of `next build`.
- Requires a build first, otherwise it errors with "Could not find a production build".
- Serves static assets, runs dynamic routes, and handles Route Handlers and Server Actions.
- Port from `-p` or the `PORT` env variable (default 3000).

### Typical workflow

```bash
npm run dev      # while developing
npm run build    # before deploying (also run in CI)
npm run start    # run the production build locally or on a server
```

### Other commands

```bash
npx next info        # prints versions of Next, React, Node, OS (great for bug reports)
npx next lint        # runs ESLint (deprecated in newer versions in favour of running eslint directly)
npx next telemetry disable   # opt out of anonymous telemetry
```

### The .next folder

`.next/` is a generated build artifact. It is created by `dev` and `build`, should be in `.gitignore`, and can be deleted any time if something gets stuck:

```bash
rm -rf .next && npm run dev
```

---

## 10. Turbopack

**Turbopack** is Next.js's Rust-based bundler, the successor to Webpack. It is designed for incremental computation: it only recomputes what changed.

### Status by version

| Version | Turbopack status |
| --- | --- |
| 13 | Alpha, announced |
| 14 | Dev server in beta |
| 15 | `next dev --turbopack` stable for development; `next build --turbopack` available in later 15.x releases |
| 16 | **Default bundler** for both `dev` and `build` |

### Enabling it in Next.js 15

```json
{
  "scripts": {
    "dev": "next dev --turbopack"
  }
}
```

`create-next-app` adds the flag for you if you answer yes to the Turbopack question.

### Why it matters

- Faster cold start of the dev server.
- Much faster Fast Refresh on large projects.
- Less memory in dev for big apps.

### Compatibility notes

- Most Webpack features work. Custom Webpack config (`webpack()` in `next.config`) is **not** applied under Turbopack. Turbopack has its own `turbopack` config key (`experimental.turbo` in earlier 15.x).
- Webpack loaders are supported through `turbopack.rules` for common cases.
- If a library only works with a custom Webpack plugin, drop the `--turbopack` flag (in version 15) to use Webpack.

```ts
// next.config.ts (Next 15.3+ style; check your version)
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  turbopack: {
    resolveAlias: {
      underscore: "lodash",
    },
  },
};

export default nextConfig;
```

Always check the docs for your exact version; Turbopack option names moved between 15.0, 15.3 and 16.

---

## 11. Reading the Build Output

Running `next build` prints a route table. This is the single best way to see how each route is rendered. Real output from a verified demo project containing a dynamic-param route with `generateStaticParams`, a route group and an optional catch-all:

```
Route (app)                                 Size  First Load JS
┌ ○ /                                    5.64 kB         108 kB
├ ○ /_not-found                            993 B         104 kB
├ ● /blog/[slug]                           130 B         103 kB
├   ├ /blog/a
├   └ /blog/b
├ ○ /cart                                  130 B         103 kB
└ ƒ /docs/[[...parts]]                     130 B         103 kB
+ First Load JS shared by all             103 kB

○  (Static)   prerendered as static content
●  (SSG)      prerendered as static HTML (uses generateStaticParams)
ƒ  (Dynamic)  server-rendered on demand
```

How to read it:

| Symbol | Meaning |
| --- | --- |
| `○` Static | Rendered at build time; served as a file |
| `●` SSG | Static with params listed by `generateStaticParams` |
| `ƒ` Dynamic | Rendered per request on the server |
| `◐` Partial Prerender | Static shell with dynamic holes (when enabled) |

Notes:

- `/cart` appears as `/cart`, not `/(shop)/cart`: route group folders never appear in the URL.
- `/docs/[[...parts]]` is dynamic because it reads `searchParams`.
- **First Load JS** is the JavaScript a user downloads for that page on first visit. Watch this number; keep it small.
- `/_not-found` is generated automatically.

---

## 12. Versions and the Release Timeline

| Version | Year | Headline changes |
| --- | --- | --- |
| 12 | 2021 | SWC compiler, Middleware (beta), React 18 support |
| 13 | 2022 | **App Router** introduced (beta), `next/font`, new `next/image`, Turbopack alpha |
| 13.4 | 2023 | App Router declared stable |
| 14 | 2023 | Server Actions stable, Partial Prerendering preview, faster dev server |
| 15 | Oct 2024 | React 19 support, `async` request APIs (`cookies`, `headers`, `params`, `searchParams`), `fetch` no longer cached by default, `next.config.ts`, Turbopack dev stable, `after()` |
| 15.x | 2025 | Stable `after`, Node.js middleware runtime (later 15.x), React Compiler support (experimental), improved error UI |
| 16 | Oct 2025 | Turbopack default, `"use cache"` and Cache Components, `middleware.ts` renamed to `proxy.ts`, React Compiler stable support, removal of several deprecated APIs |

### The breaking changes in 15 you will meet immediately

1. **Request APIs are async.** `cookies()`, `headers()`, `draftMode()`, `params` and `searchParams` must be awaited.
2. **Fetch is uncached by default.** In 14, `fetch` results were cached unless opted out. In 15 they are not.
3. **GET Route Handlers are not cached by default.**
4. **Client Router Cache** no longer caches page segments by default (`staleTimes.page` is 0).
5. **React 19** is the required peer for the App Router (the Pages Router can still use 18).

### A note about version 16 (this folder targets 15)

At the time of writing the latest published release is **16.x**, which has been shipping since late 2025. The notes in this folder target **Next.js 15 App Router with React 19**, which is what most tutorials and production codebases still use. Where version 16 differs materially, the notes add a short "In version 16" remark. The core ideas (file-system routing, Server and Client Components, layouts) are the same in both.

Things that changed in 16 that you should know about:

- Turbopack is the default for `dev` and `build`.
- `middleware.ts` is renamed to `proxy.ts` (exported function `proxy`).
- Caching is rethought around the explicit `"use cache"` directive.
- `next lint` was removed; run ESLint directly.
- Minimum Node.js is 20.9.

### Upgrading

```bash
npx @next/codemod@latest upgrade latest      # interactive upgrade assistant
npx @next/codemod@canary upgrade latest      # canary
npx @next/codemod@latest next-async-request-api .   # fix sync -> async request APIs
```

Codemods rewrite a large share of the breaking changes automatically.

---

## 13. Manual Installation

You do not have to use `create-next-app`. To add Next.js by hand:

```bash
mkdir my-app && cd my-app
npm init -y
npm install next@15 react@19 react-dom@19
npm install -D typescript @types/react @types/node @types/react-dom
```

Add scripts to `package.json`:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  }
}
```

Create the minimum files:

```tsx
// app/layout.tsx
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

```tsx
// app/page.tsx
export default function Home() {
  return <h1>Hello, Next.js</h1>;
}
```

Run `npm run dev`. If a root layout is missing, Next.js creates one for you in development and tells you. If `tsconfig.json` is missing, Next generates it on first run.

---

## 14. Editor, Linting and TypeScript Setup

### VS Code

Recommended extensions:

- **ESLint** for lint feedback.
- **Prettier** for formatting.
- **Tailwind CSS IntelliSense** if you use Tailwind.

Choose the workspace TypeScript version so the Next.js TS plugin loads: open any `.ts` file, run **TypeScript: Select TypeScript Version**, then **Use Workspace Version**.

### ESLint

`create-next-app` creates `eslint.config.mjs` (flat config) that extends `next/core-web-vitals` and `next/typescript`:

```js
import { dirname } from "path";
import { fileURLToPath } from "url";
import { FlatCompat } from "@eslint/eslintrc";

const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);
const compat = new FlatCompat({ baseDirectory: __dirname });

const eslintConfig = [
  ...compat.extends("next/core-web-vitals", "next/typescript"),
];

export default eslintConfig;
```

Rules you will see in practice:

- `@next/next/no-html-link-for-pages`: use `<Link>`, not `<a href>`, for internal navigation.
- `@next/next/no-img-element`: use `<Image>` instead of `<img>`.
- `react-hooks/rules-of-hooks` and `exhaustive-deps`.

### TypeScript tips

- Keep `strict: true`.
- The `@/*` alias maps to `./src/*` when `--src-dir` was chosen, or `./*` otherwise.
- Do not edit `next-env.d.ts`; it is regenerated.
- Next 15 generates typed route helpers under `.next/types`; in later versions you can use `PageProps` and `LayoutProps` global helpers (typed routes via `typedRoutes: true`).

### Prettier

```bash
npm install -D prettier
```

```json
{
  "semi": true,
  "singleQuote": false,
  "trailingComma": "all"
}
```

---

## 15. Your First Page and First Change

### Step 1: scaffold

```bash
npx create-next-app@15 hello-next --ts --app --eslint --src-dir --no-tailwind --import-alias "@/*"
cd hello-next
```

### Step 2: simplify the home page

```tsx
// src/app/page.tsx
export default function Home() {
  return (
    <main style={{ padding: 24 }}>
      <h1>Hello, Next.js 15</h1>
      <p>Edit this file and save to see Fast Refresh.</p>
    </main>
  );
}
```

### Step 3: add a second route

Create `src/app/about/page.tsx`:

```tsx
export default function About() {
  return <h1>About</h1>;
}
```

It is immediately available at `/about`. No router file to edit.

### Step 4: link between them

```tsx
// src/app/page.tsx
import Link from "next/link";

export default function Home() {
  return (
    <main style={{ padding: 24 }}>
      <h1>Hello, Next.js 15</h1>
      <Link href="/about">Go to About</Link>
    </main>
  );
}
```

`<Link>` navigates on the client without a full page reload and prefetches the target in production.

### Step 5: add interactivity

A button with state needs a **Client Component**:

```tsx
// src/app/counter.tsx
"use client";

import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount((c) => c + 1)}>Clicked {count}</button>;
}
```

```tsx
// src/app/page.tsx
import Counter from "./counter";

export default function Home() {
  return (
    <main>
      <h1>Hello</h1>
      <Counter />
    </main>
  );
}
```

`page.tsx` stays a Server Component and renders the Client Component as a child.

### Step 6: build and run production

```bash
npm run build
npm run start
```

Compare the experience with `npm run dev`. Production is faster because routes are pre-built and cached.

---

## 16. Common Setup Problems

### Port already in use

```
Error: listen EADDRINUSE: address already in use :::3000
```

Use another port: `npm run dev -- -p 3011`, or stop the process that owns the port (only processes you started).

### Wrong Node version

Next.js 15 needs Node 18.18+. Check with `node -v`. Use `nvm` or `fnm` to switch:

```bash
nvm install 22 && nvm use 22
```

### React 19 peer dependency conflicts

Some older libraries declare `react@^18` as a peer, which makes npm complain. Options:

- Upgrade the library.
- Use `npm install --legacy-peer-deps` or an `overrides` field as a last resort.

### "You are importing a component that needs useState..."

You used a hook in a Server Component. Add `"use client"` to the top of the file or move the stateful part into a Client Component.

### "Missing <html> and <body> tags in the root layout"

The root layout must render `<html>` and `<body>`.

### Stale behaviour after config changes

Restart `next dev` after editing `next.config.*` or `.env*`. Delete `.next/` if something still looks stale.

### Hydration mismatch warnings

The server HTML differs from the first client render. Common causes: `Date.now()`, `Math.random()`, `window` checks during render, invalid HTML nesting (`<p>` inside `<p>`). Fix by moving client-only values into `useEffect` or marking text with `suppressHydrationWarning` where truly harmless.

### Works in dev, fails in build

Dev is lenient; build is strict. Typical causes: type errors, a page that calls a dynamic API but is forced static, `useSearchParams` without a `Suspense` boundary, or an unescaped character in JSX.

### Tip: verify before you trust

Whenever you are unsure, run `npm run build` and read the route table. It tells you exactly what Next.js decided.

---

## Quick Cheat Sheet

```bash
# create
npx create-next-app@latest my-app
npx create-next-app@15 my-app --ts --app --eslint --src-dir --turbopack --import-alias "@/*" --use-npm --yes

# run
npm run dev            # next dev --turbopack (port 3000)
npm run dev -- -p 3011 # custom port
npm run build          # production build + route table
npm run start          # serve the build
npx next info          # environment diagnostics
```

| Concept | One-line summary |
| --- | --- |
| Next.js | React framework: routing, server rendering, bundling, API, optimization |
| App Router | `app/` directory, built on Server Components (recommended) |
| Pages Router | Legacy `pages/` directory |
| Server Component | Default; async, no JS shipped, no hooks |
| Client Component | `"use client"`; hooks, events, browser APIs |
| Static route | Rendered at build, served as file (`○`) |
| Dynamic route | Rendered per request (`ƒ`) |
| SSG with params | `generateStaticParams` (`●`) |
| Root layout | Required, must contain `<html>` and `<body>` |
| Turbopack | Rust bundler; stable in dev in 15, default in 16 |
| Node requirement | 18.18+ for 15, 20.9+ for 16 |
| Breaking in 15 | async `cookies/headers/params/searchParams`; fetch not cached by default |
| Breaking in 16 | `middleware.ts` becomes `proxy.ts`; Turbopack default; `"use cache"` |
| `.next/` | Build artifacts; gitignored, safe to delete |

---

## Practice Questions

**1. In one sentence, how is Next.js different from React?**

<details>
<summary>Answer</summary>

React is a UI library; Next.js is a full-stack framework built on React that adds routing, server rendering, data fetching, bundling, API endpoints and optimizations.

</details>

**2. Why does a plain Vite SPA have weaker SEO and a slower first paint than a Next.js page?**

<details>
<summary>Answer</summary>

A SPA sends an almost empty HTML shell, and content only appears after the JavaScript downloads and runs. Next.js renders HTML on the server (or at build time), so crawlers and users receive real content immediately; JavaScript then hydrates the interactive parts.

</details>

**3. Name the four rendering terms (CSR, SSR, SSG, ISR) and when each happens.**

<details>
<summary>Answer</summary>

CSR: in the browser at runtime. SSR: on the server for every request. SSG: once at build time. ISR: statically generated, then regenerated in the background after a time interval or on demand.

</details>

**4. Which command creates a Next.js 15 project non-interactively with TypeScript, App Router, ESLint, `src/` and Turbopack?**

<details>
<summary>Answer</summary>

`npx create-next-app@15 my-app --ts --app --eslint --src-dir --turbopack --import-alias "@/*" --use-npm --yes`

</details>

**5. What is the difference between `next dev`, `next build` and `next start`?**

<details>
<summary>Answer</summary>

`next dev` runs a development server with Fast Refresh and on-demand compilation. `next build` creates an optimized production build and pre-renders static routes. `next start` serves the output of `next build` as a production server.

</details>

**6. What do the symbols `○`, `●` and `ƒ` in the build output mean?**

<details>
<summary>Answer</summary>

`○` is a static route prerendered at build time. `●` is SSG using `generateStaticParams` to list the paths. `ƒ` is a dynamic route rendered on demand for each request.

</details>

**7. Name three behavior changes introduced in Next.js 15.**

<details>
<summary>Answer</summary>

Request APIs (`cookies`, `headers`, `params`, `searchParams`) became asynchronous; `fetch` requests and GET Route Handlers are no longer cached by default; React 19 support and `next.config.ts` were added (also Turbopack dev stable).

</details>

**8. What must a root layout contain, and why does it matter?**

<details>
<summary>Answer</summary>

It must render the `<html>` and `<body>` tags, because Next.js does not add them. It wraps every page in the app, so it is the place for global styles, fonts and providers.

</details>

**9. Is Turbopack's custom Webpack configuration support the same as Webpack's? What should you do if a library needs a Webpack plugin in Next.js 15?**

<details>
<summary>Answer</summary>

No. A custom `webpack()` function in `next.config` is not applied by Turbopack. If you depend on a Webpack-only plugin, drop the `--turbopack` flag so Next.js uses Webpack, or find an equivalent Turbopack configuration or library.

</details>

**10. A page works under `npm run dev` but the build fails. Name two likely reasons and the first diagnostic step.**

<details>
<summary>Answer</summary>

Likely reasons: TypeScript or lint errors that dev tolerates, or a hook such as `useSearchParams` used without a `Suspense` boundary in a statically rendered page, or invalid server/client boundary usage. First read the error from `npm run build`, then check the route table and fix the file it points to.

</details>
