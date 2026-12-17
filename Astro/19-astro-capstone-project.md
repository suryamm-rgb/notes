# Astro Capstone Project: Blog, Portfolio and Dashboard

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What We Are Building](#1-what-we-are-building)
2. [The Project Tree](#2-the-project-tree)
3. [Scaffolding and Installing](#3-scaffolding-and-installing)
4. [Configuration Files](#4-configuration-files)
5. [Content Collections](#5-content-collections)
6. [Shared Utilities](#6-shared-utilities)
7. [Layouts and Components](#7-layouts-and-components)
8. [Pages](#8-pages)
9. [Endpoints, RSS and robots.txt](#9-endpoints-rss-and-robotstxt)
10. [Astro Actions for the Contact Form and Login](#10-astro-actions-for-the-contact-form-and-login)
11. [Middleware and the Protected Admin Area](#11-middleware-and-the-protected-admin-area)
12. [Tests](#12-tests)
13. [Docker and CI](#13-docker-and-ci)
14. [Type Check, Tests and Build Results](#14-type-check-tests-and-build-results)
15. [Running the Node Server and Exercising It with curl](#15-running-the-node-server-and-exercising-it-with-curl)
16. [What Went Wrong Along the Way](#16-what-went-wrong-along-the-way)
17. [Extending the Project](#17-extending-the-project)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. What We Are Building

One site that ties together everything from notes 00 to 18:

| Part | Astro features used |
|---|---|
| Blog | Content collection with the `glob` loader, Zod schema, Markdown rendering, dynamic route with `getStaticPaths`, draft filtering, `PostLayout`, JSON-LD |
| Portfolio | A second collection using the `file` loader (`projects.json`) |
| Dashboard | An admin area with `prerender = false`, protected by middleware, showing live counters |
| React island | A `LikeButton` hydrated with `client:load`, calling a JSON endpoint |
| View transitions | `<ClientRouter />` in the base layout |
| API endpoints | `GET /api/stats`, `POST /api/like`, `GET /api/health` |
| Astro Actions | `contact` (form with validation) and `login` (sets a cookie) |
| Middleware | `sequence(logger, auth)`: `Server-Timing` header and admin guard |
| SEO | SEO component (canonical, Open Graph), JSON-LD, `robots.txt`, `@astrojs/sitemap` (admin excluded), `@astrojs/rss` |
| Typed environment | `astro:env` with a server secret and a public client value |
| Images | `favicon.svg` from `public/` (see the images note for `astro:assets`; this project has no photos) |
| Tests | Vitest unit/container/endpoint/action/middleware tests, Testing Library, Playwright e2e |
| Delivery | Dockerfile (multi-stage), `docker-compose.yml`, GitHub Actions workflow |

Environment used to build and verify it (all real):

| Item | Value |
|---|---|
| `astro` | 7.5.2 (Vite 8.4.4) |
| `@astrojs/node` / `react` / `sitemap` / `rss` | 11.2.1 / 7.1.0 / 3.7.8 / 4.0.20 |
| React | 19.3.1 |
| Vitest / Testing Library React / jsdom | 5.1.2 / 16.3.3 / 31.3.0 |
| Playwright | 1.66.0 |
| Node | **24.16.0** |
| Port | 4403 |

> **Node version.** `astro@7.5.2` requires Node `>=22.23.4`. The machine's default Node was 22.22.3, and every `astro` command printed `Node.js v22.22.3 is not supported by Astro!` and stopped. All commands below were run with Node 24.16.0 first on the `PATH`. If you see that message, upgrade Node; do not try to bypass it.

Honest status of each piece:

| Piece | Status |
|---|---|
| `astro check`, `astro build`, Vitest, curl against the Node server | Run, output quoted below |
| Playwright e2e | Run and passed, but with a workaround (section 12) |
| `docker build` / `docker compose up` | **Unverified locally** (the Docker daemon was not running). `docker compose config` was run |
| GitHub Actions workflow | **Unverified**: YAML parsed, commands run locally, workflow not executed on GitHub |

---

## 2. The Project Tree

Files created for this project (files that `npm create astro@latest -- --template minimal` provides, such as `README.md`, `AGENTS.md`, `.vscode/` and `public/favicon.ico`, are omitted):

```text
cap/
├── .dockerignore
├── .github/
│   └── workflows/
│       └── ci.yml
├── .gitignore
├── Dockerfile
├── astro.config.mjs
├── docker-compose.yml
├── package.json
├── playwright.config.ts
├── public/
│   └── favicon.svg
├── src/
│   ├── actions/
│   │   └── index.ts
│   ├── components/
│   │   ├── Footer.astro
│   │   ├── Header.astro
│   │   ├── LikeButton.tsx
│   │   └── SEO.astro
│   ├── content/
│   │   ├── blog/
│   │   │   ├── hello-astro.md
│   │   │   ├── islands-explained.md
│   │   │   └── secret-draft.md
│   │   └── projects/
│   │       └── projects.json
│   ├── content.config.ts
│   ├── env.d.ts
│   ├── layouts/
│   │   ├── BaseLayout.astro
│   │   └── PostLayout.astro
│   ├── lib/
│   │   ├── format.ts
│   │   └── stats.ts
│   ├── middleware.ts
│   └── pages/
│       ├── 404.astro
│       ├── admin/
│       │   ├── index.astro
│       │   └── login.astro
│       ├── api/
│       │   ├── health.ts
│       │   ├── like.ts
│       │   └── stats.ts
│       ├── blog/
│       │   ├── [...id].astro
│       │   └── index.astro
│       ├── contact.astro
│       ├── index.astro
│       ├── projects.astro
│       ├── robots.txt.ts
│       └── rss.xml.ts
├── tests/
│   ├── actions.test.ts
│   ├── container-island.test.ts
│   ├── container.test.ts
│   ├── e2e/
│   │   └── site.spec.ts
│   ├── endpoints.test.ts
│   ├── fixtures/
│   │   └── Island.astro
│   ├── format.test.ts
│   ├── LikeButton.test.tsx
│   ├── middleware.test.ts
│   └── setup.ts
├── tsconfig.json
└── vitest.config.ts
```

Notes on the design:

- **Static by default, dynamic by exception.** `output: "static"` with an adapter. Blog, projects, RSS and robots are prerendered; home (needs a live counter), contact, login, admin and `/api/*` export `prerender = false`.
- **State is in memory** (`src/lib/stats.ts`) to keep the project self-contained. It resets on restart and is per process; note 18 shows a real PostgreSQL version.
- **Everything in one place per concern**: actions in `src/actions`, middleware in `src/middleware.ts`, helpers in `src/lib`.

---

## 3. Scaffolding and Installing

```bash
# Node 24 first on PATH (see the note in section 1)
npm create astro@latest cap -- --template minimal --no-install --no-git --yes
cd cap
npm install
npm install @astrojs/node @astrojs/react @astrojs/sitemap @astrojs/rss react react-dom \
  @types/react @types/react-dom sharp
npm install -D vitest @testing-library/react @testing-library/jest-dom jsdom \
  @playwright/test @astrojs/check typescript
```

The scaffold produced `astro.config.mjs`, `package.json`, `tsconfig.json`, `src/pages/index.astro` and friends. `npm install` printed the usual `npm audit` notice (review it with `npm audit` in a real project).

One trap: **install `@astrojs/check` and `typescript` before running `astro check`**. Without them the command asks to install them interactively and appears to hang in non-interactive shells (it did, during this build).

---

## 4. Configuration Files

### package.json

```json
{
  "name": "cap",
  "type": "module",
  "version": "0.0.1",
  "engines": {
    "node": ">=22.23.4"
  },
  "scripts": {
    "dev": "astro dev",
    "build": "astro build",
    "preview": "astro preview",
    "astro": "astro",
    "check": "astro check",
    "test": "vitest run",
    "test:e2e": "playwright test",
    "start": "node dist/server/entry.mjs"
  },
  "dependencies": {
    "@astrojs/node": "^11.2.1",
    "@astrojs/react": "^7.1.0",
    "@astrojs/rss": "^4.0.20",
    "@astrojs/sitemap": "^3.7.8",
    "@playwright/test": "^1.66.0",
    "@testing-library/jest-dom": "^8.0.0",
    "@testing-library/react": "^16.3.3",
    "@types/react": "^19.3.4",
    "@types/react-dom": "^19.3.0",
    "astro": "^7.5.2",
    "jsdom": "^31.3.0",
    "react": "^19.3.1",
    "react-dom": "^19.3.1",
    "sharp": "^0.35.6",
    "vitest": "^5.1.2"
  },
  "devDependencies": {
    "@astrojs/check": "^0.9.12",
    "typescript": "^6.0.3"
  }
}
```

`"engines"` came from the template and documents the Node requirement. The only scripts added were `check`, `test`, `test:e2e` and `start`.

### astro.config.mjs

```js
// @ts-check
import { defineConfig, envField } from "astro/config";
import node from "@astrojs/node";
import react from "@astrojs/react";
import sitemap from "@astrojs/sitemap";

export default defineConfig({
  site: "https://example.com",
  output: "static",
  adapter: node({ mode: "standalone" }),
  integrations: [
    react(),
    sitemap({ filter: (page) => !page.includes("/admin") }),
  ],
  prefetch: { prefetchAll: false, defaultStrategy: "hover" },
  env: {
    schema: {
      ADMIN_PASSWORD: envField.string({ context: "server", access: "secret", default: "letmein" }),
      SITE_NAME: envField.string({ context: "client", access: "public", default: "Surya Notes" }),
    },
  },
});
```

What each part does:

| Setting | Why |
|---|---|
| `site` | Needed for canonicals, sitemap and RSS |
| `output: "static"` + `adapter: node(...)` | Prerender by default, a Node server for pages that opt out |
| `react()` | Renders `LikeButton.tsx` |
| `sitemap({ filter })` | Keeps `/admin` out of the sitemap |
| `prefetch` | Only links with `data-astro-prefetch` are prefetched, on hover |
| `env.schema` | `ADMIN_PASSWORD` is a **server secret** (read at runtime); `SITE_NAME` is **public client** (inlined at build). Defaults make the demo and tests deterministic. **Remove the default of the secret in production** |

### tsconfig.json

```json
{
  "extends": "astro/tsconfigs/strict",
  "include": [".astro/types.d.ts", "**/*"],
  "exclude": ["dist"]
}
```

### src/env.d.ts

```ts
declare namespace App {
  interface Locals {
    user?: { name: string };
  }
}
```

This types `Astro.locals.user`, which the middleware sets and the admin page reads.

---

## 5. Content Collections

### src/content.config.ts

```ts
import { defineCollection } from "astro:content";
import { glob, file } from "astro/loaders";
import { z } from "astro/zod";

const blog = defineCollection({
  loader: glob({ pattern: "**/*.md", base: "./src/content/blog" }),
  schema: () =>
    z.object({
      title: z.string().max(80),
      description: z.string(),
      pubDate: z.coerce.date(),
      tags: z.array(z.string()).default([]),
      draft: z.boolean().default(false),
    }),
});

const projects = defineCollection({
  loader: file("src/content/projects/projects.json"),
  schema: z.object({
    name: z.string(),
    url: z.url(),
    stack: z.array(z.string()),
  }),
});

export const collections = { blog, projects };
```

- The `blog` collection reads Markdown with the `glob` loader. The entry `id` is the file path without extension (`hello-astro`).
- The `projects` collection reads one JSON file with the `file` loader; every object needs an `id`.
- `z` comes from **`astro/zod`** (Zod 4). `z.url()` replaced the deprecated `z.string().url()` after `astro check` flagged it.
- `z.coerce.date()` turns the YAML date into a `Date`.

### Blog posts

`src/content/blog/hello-astro.md`:

````md
---
title: Hello Astro
description: First post on the capstone blog.
pubDate: 2026-01-10
tags: [astro, intro]
---

# Welcome

Astro ships **zero JavaScript** by default. This post is rendered from Markdown at build time.

```js
console.log("hello");
```
````

`src/content/blog/islands-explained.md`:

```md
---
title: Islands Explained
description: Why partial hydration matters.
pubDate: 2026-02-03
tags: [astro, islands]
---

Islands
-------

Only interactive components ship JavaScript. Everything else is plain HTML.
```

`src/content/blog/secret-draft.md` (a draft that must never be published):

```md
---
title: Secret Draft
description: Not published yet.
pubDate: 2026-03-01
draft: true
---

Hidden from lists.
```

### src/content/projects/projects.json

```json
[
  { "id": "notes-site", "name": "Notes Site", "url": "https://example.com/notes", "stack": ["Astro", "React"] },
  { "id": "api-gateway", "name": "API Gateway", "url": "https://example.com/gateway", "stack": ["Node", "Postgres"] }
]
```

---

## 6. Shared Utilities

### src/lib/format.ts

```ts
export function formatDate(date: Date, locale = "en-US"): string {
  return new Intl.DateTimeFormat(locale, {
    year: "numeric",
    month: "short",
    day: "numeric",
    timeZone: "UTC",
  }).format(date);
}

export function slugify(input: string): string {
  return input
    .toLowerCase()
    .trim()
    .replace(/[^a-z0-9]+/g, "-")
    .replace(/^-+|-+$/g, "");
}

export function readingTime(text: string, wpm = 200): number {
  const words = text.trim().split(/\s+/).filter(Boolean).length;
  return Math.max(1, Math.round(words / wpm));
}
```

Pure functions, tested without Astro. `timeZone: "UTC"` keeps output identical on every machine.

### src/lib/stats.ts

```ts
// A tiny in-memory store, enough for a demo dashboard.
export const stats = { likes: 0, messages: [] as { name: string; email: string; message: string }[] };
```

A module-level singleton. It is shared by all requests in the same process, which is exactly why it is a demo only.

---

## 7. Layouts and Components

### src/layouts/BaseLayout.astro

```astro
---
import { ClientRouter } from "astro:transitions";
import { SITE_NAME } from "astro:env/client";
import Header from "../components/Header.astro";
import Footer from "../components/Footer.astro";
import SEO from "../components/SEO.astro";

interface Props {
  title: string;
  description?: string;
  type?: "website" | "article";
  noindex?: boolean;
}
const { title, description = "A blog, portfolio and tiny dashboard built with Astro.", type = "website", noindex = false } = Astro.props;
---
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <link rel="icon" href="/favicon.svg" />
    <link rel="sitemap" href="/sitemap-index.xml" />
    <link rel="alternate" type="application/rss+xml" title={SITE_NAME} href="/rss.xml" />
    <SEO title={`${title} | ${SITE_NAME}`} description={description} type={type} noindex={noindex} />
    <ClientRouter />
  </head>
  <body>
    <Header />
    <main transition:animate="fade">
      <slot />
    </main>
    <Footer />
  </body>
</html>
<style is:global>
  :root { --brand: #5b3df5; font-family: system-ui, sans-serif; }
  body { margin: 0 auto; max-width: 46rem; padding: 1rem; line-height: 1.6; }
  a { color: var(--brand); }
</style>
```

Points to notice:

- `import { SITE_NAME } from "astro:env/client"` uses the typed public variable.
- `<ClientRouter />` enables view transitions; `transition:animate="fade"` animates `<main>`.
- The `<link rel="sitemap">` and `<link rel="alternate" type="application/rss+xml">` help discovery.
- `<style is:global>` for the few global rules (CSS variable, body width).

### src/components/SEO.astro

```astro
---
interface Props { title: string; description: string; type: "website" | "article"; noindex: boolean }
const { title, description, type, noindex } = Astro.props;
const canonical = new URL(Astro.url.pathname, Astro.site);
---
<title>{title}</title>
<meta name="description" content={description} />
<link rel="canonical" href={canonical} />
{noindex && <meta name="robots" content="noindex, nofollow" />}
<meta property="og:title" content={title} />
<meta property="og:description" content={description} />
<meta property="og:type" content={type} />
<meta property="og:url" content={canonical} />
<meta name="twitter:card" content="summary" />
```

### src/components/Header.astro

```astro
---
const links = [
  { href: "/", label: "Home" },
  { href: "/blog/", label: "Blog" },
  { href: "/projects/", label: "Projects" },
  { href: "/contact/", label: "Contact" },
  { href: "/admin/", label: "Admin" },
];
const current = Astro.url.pathname;
---
<header>
  <nav aria-label="Main">
    {links.map((l) => (
      <a href={l.href} aria-current={current === l.href ? "page" : undefined} data-astro-prefetch>{l.label}</a>
    ))}
  </nav>
</header>
<style>
  nav { display: flex; gap: 1rem; padding-bottom: 1rem; border-bottom: 1px solid #ddd; }
  a[aria-current="page"] { font-weight: 700; }
</style>
```

`data-astro-prefetch` opts each link into prefetch (hover strategy from the config). `aria-current` marks the current page for accessibility.

### src/components/Footer.astro

```astro
---
import { SITE_NAME } from "astro:env/client";
---
<footer><small>&copy; 2026 {SITE_NAME}. <a href="/rss.xml">RSS</a></small></footer>
```

### src/layouts/PostLayout.astro

```astro
---
import BaseLayout from "./BaseLayout.astro";
import { formatDate } from "../lib/format";
interface Props { title: string; description: string; pubDate: Date; tags: string[] }
const { title, description, pubDate, tags } = Astro.props;
const jsonLd = {
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  headline: title,
  datePublished: pubDate.toISOString(),
  description,
};
---
<BaseLayout title={title} description={description} type="article">
  <article>
    <h1>{title}</h1>
    <p><time datetime={pubDate.toISOString()}>{formatDate(pubDate)}</time> · {tags.join(", ")}</p>
    <slot />
  </article>
  <script type="application/ld+json" set:html={JSON.stringify(jsonLd)} />
</BaseLayout>
```

It wraps `BaseLayout`, sets the page type to `article` and emits JSON-LD with `set:html`.

### src/components/LikeButton.tsx (the React island)

```tsx
import { useState } from "react";

export default function LikeButton({ initial = 0 }: { initial?: number }) {
  const [count, setCount] = useState(initial);
  const [busy, setBusy] = useState(false);

  async function like() {
    setBusy(true);
    try {
      const res = await fetch("/api/like", { method: "POST" });
      const data = (await res.json()) as { likes: number };
      setCount(data.likes);
    } finally {
      setBusy(false);
    }
  }

  return (
    <button type="button" onClick={like} disabled={busy}>
      Like ({count})
    </button>
  );
}
```

The only client-side framework code in the project. It is hydrated on the home page with `client:load`.

---

## 8. Pages

### src/pages/index.astro (on demand)

```astro
---
import { getCollection } from "astro:content";
import BaseLayout from "../layouts/BaseLayout.astro";
import LikeButton from "../components/LikeButton.tsx";
import { formatDate } from "../lib/format";
import { stats } from "../lib/stats";

export const prerender = false;
const posts = (await getCollection("blog", ({ data }) => !data.draft))
  .sort((a, b) => b.data.pubDate.valueOf() - a.data.pubDate.valueOf())
  .slice(0, 3);
---
<BaseLayout title="Home">
  <h1>Hi, I build things with Astro</h1>
  <p>Latest posts:</p>
  <ul>
    {posts.map((p) => (
      <li><a href={`/blog/${p.id}/`}>{p.data.title}</a> <small>{formatDate(p.data.pubDate)}</small></li>
    ))}
  </ul>
  <LikeButton client:load initial={stats.likes} />
</BaseLayout>
```

`prerender = false` is required because the like counter changes at runtime and is passed to the island as a prop.

### src/pages/blog/index.astro

```astro
---
import { getCollection } from "astro:content";
import BaseLayout from "../../layouts/BaseLayout.astro";
import { formatDate } from "../../lib/format";
const posts = (await getCollection("blog", ({ data }) => !data.draft)).sort(
  (a, b) => b.data.pubDate.valueOf() - a.data.pubDate.valueOf(),
);
---
<BaseLayout title="Blog">
  <h1>Blog</h1>
  {posts.map((p) => (
    <section>
      <h2><a href={`/blog/${p.id}/`}>{p.data.title}</a></h2>
      <p>{p.data.description} <small>{formatDate(p.data.pubDate)}</small></p>
    </section>
  ))}
</BaseLayout>
```

### src/pages/blog/[...id].astro

```astro
---
import { getCollection, render } from "astro:content";
import PostLayout from "../../layouts/PostLayout.astro";

export async function getStaticPaths() {
  const posts = await getCollection("blog", ({ data }) => !data.draft);
  return posts.map((post) => ({ params: { id: post.id }, props: { post } }));
}
const { post } = Astro.props;
const { Content } = await render(post);
---
<PostLayout {...post.data}>
  <Content />
</PostLayout>
```

`getStaticPaths` returns only published posts, so the draft has **no route**. `render(post)` (from `astro:content`) returns the `<Content />` component. `{...post.data}` spreads the validated frontmatter into the layout props.

### src/pages/projects.astro

```astro
---
import { getCollection } from "astro:content";
import BaseLayout from "../layouts/BaseLayout.astro";
const projects = await getCollection("projects");
---
<BaseLayout title="Projects">
  <h1>Projects</h1>
  <ul>
    {projects.map((p) => (
      <li><a href={p.data.url}>{p.data.name}</a>: {p.data.stack.join(", ")}</li>
    ))}
  </ul>
</BaseLayout>
```

### src/pages/contact.astro (on demand)

```astro
---
import { actions, isInputError } from "astro:actions";
import BaseLayout from "../layouts/BaseLayout.astro";

export const prerender = false;
const result = Astro.getActionResult(actions.contact);
const errors = isInputError(result?.error) ? result.error.fields : {};
---
<BaseLayout title="Contact">
  <h1>Contact</h1>
  {result && !result.error && <p role="status">Thanks! Message #{result.data.count} received.</p>}
  <form method="POST" action={actions.contact}>
    <label>Name <input name="name" required /></label>
    {errors.name && <small>{errors.name[0]}</small>}
    <label>Email <input name="email" type="email" required /></label>
    {errors.email && <small>{errors.email[0]}</small>}
    <label>Message <textarea name="message" required></textarea></label>
    {errors.message && <small>{errors.message[0]}</small>}
    <button>Send</button>
  </form>
</BaseLayout>
<style>
  form { display: grid; gap: .5rem; }
</style>
```

`Astro.getActionResult(actions.contact)` reads the result of the form POST. `isInputError` narrows the error so `fields` (per-field messages) is typed. The form posts to the action with plain HTML and works with JavaScript disabled.

### src/pages/404.astro

```astro
---
import BaseLayout from "../layouts/BaseLayout.astro";
---
<BaseLayout title="Not found" noindex>
  <h1>404</h1>
  <p>That page does not exist. <a href="/">Go home</a>.</p>
</BaseLayout>
```

---

## 9. Endpoints, RSS and robots.txt

### src/pages/api/stats.ts

```ts
import type { APIRoute } from "astro";
import { stats } from "../../lib/stats";

export const prerender = false;

export const GET: APIRoute = () =>
  Response.json({ likes: stats.likes, messages: stats.messages.length });
```

### src/pages/api/like.ts

```ts
import type { APIRoute } from "astro";
import { stats } from "../../lib/stats";

export const prerender = false;

export const POST: APIRoute = () => {
  stats.likes += 1;
  return Response.json({ likes: stats.likes });
};
```

### src/pages/api/health.ts

```ts
import type { APIRoute } from "astro";
export const prerender = false;
export const GET: APIRoute = () => Response.json({ status: "ok", time: new Date().toISOString() });
```

### src/pages/rss.xml.ts

```ts
import rss from "@astrojs/rss";
import { getCollection } from "astro:content";
import type { APIContext } from "astro";

export async function GET(context: APIContext) {
  const posts = (await getCollection("blog", ({ data }) => !data.draft)).sort(
    (a, b) => b.data.pubDate.valueOf() - a.data.pubDate.valueOf(),
  );
  return rss({
    title: "Surya Notes",
    description: "Posts from the capstone blog",
    site: context.site!,
    items: posts.map((p) => ({
      title: p.data.title,
      description: p.data.description,
      pubDate: p.data.pubDate,
      link: `/blog/${p.id}/`,
    })),
  });
}
```

### src/pages/robots.txt.ts

```ts
import type { APIRoute } from "astro";

export const GET: APIRoute = ({ site }) =>
  new Response(
    `User-agent: *\nAllow: /\nDisallow: /admin/\n\nSitemap: ${new URL("sitemap-index.xml", site).href}\n`,
    { headers: { "Content-Type": "text/plain; charset=utf-8" } },
  );
```

All three of the last group are prerendered: they only depend on build-time data.

---

## 10. Astro Actions for the Contact Form and Login

### src/actions/index.ts

```ts
import { defineAction, ActionError } from "astro:actions";
import { z } from "astro/zod";
import { ADMIN_PASSWORD } from "astro:env/server";
import { stats } from "../lib/stats";

export const server = {
  contact: defineAction({
    accept: "form",
    input: z.object({
      name: z.string().min(2, "Name is too short"),
      email: z.email(),
      message: z.string().min(10, "Message must be at least 10 characters"),
    }),
    handler: async (input) => {
      stats.messages.push(input);
      return { ok: true, count: stats.messages.length };
    },
  }),
  login: defineAction({
    accept: "form",
    input: z.object({ password: z.string() }),
    handler: async ({ password }, context) => {
      if (password !== ADMIN_PASSWORD) {
        throw new ActionError({ code: "UNAUTHORIZED", message: "Wrong password" });
      }
      context.cookies.set("session", "ok", { httpOnly: true, path: "/", sameSite: "lax", maxAge: 3600 });
      return { ok: true };
    },
  }),
};
```

| Piece | Explanation |
|---|---|
| `accept: "form"` | The action receives `FormData` and validates it with the Zod object |
| `z.email()` | Zod 4 email validator |
| `ActionError({ code: "UNAUTHORIZED" })` | Becomes HTTP 401 with a typed error |
| `context.cookies.set(...)` | Sets an `httpOnly` cookie; the second argument of the handler is the action context |
| `import { ADMIN_PASSWORD } from "astro:env/server"` | The server-only secret |

The cookie value `"ok"` is a **demo**. In production store a signed token or use `Astro.session`, rotate on login, add `secure: true` and rate-limit the login.

---

## 11. Middleware and the Protected Admin Area

### src/middleware.ts

```ts
import { defineMiddleware, sequence } from "astro:middleware";

const logger = defineMiddleware(async (_context, next) => {
  const start = performance.now();
  const response = await next();
  response.headers.set("Server-Timing", `app;dur=${(performance.now() - start).toFixed(1)}`);
  return response;
});

const auth = defineMiddleware(async (context, next) => {
  const { pathname } = context.url;
  const isAdmin = pathname.startsWith("/admin") && !pathname.startsWith("/admin/login");
  if (isAdmin) {
    const session = context.cookies.get("session")?.value;
    if (session !== "ok") {
      return context.redirect("/admin/login/");
    }
    context.locals.user = { name: "admin" };
  }
  return next();
});

export const onRequest = sequence(logger, auth);
```

`sequence(logger, auth)` runs `logger` first, so its `Server-Timing` header is added to every response, including the redirects produced by `auth`.

### src/pages/admin/login.astro

```astro
---
import { actions } from "astro:actions";
import BaseLayout from "../../layouts/BaseLayout.astro";

export const prerender = false;
const result = Astro.getActionResult(actions.login);
if (result && !result.error) {
  return Astro.redirect("/admin/");
}
---
<BaseLayout title="Login" noindex>
  <h1>Admin login</h1>
  {result?.error && <p role="alert">{result.error.message}</p>}
  <form method="POST" action={actions.login}>
    <input type="password" name="password" aria-label="Password" required />
    <button>Sign in</button>
  </form>
</BaseLayout>
```

### src/pages/admin/index.astro

```astro
---
import BaseLayout from "../../layouts/BaseLayout.astro";
import { stats } from "../../lib/stats";
export const prerender = false;
const user = Astro.locals.user;
---
<BaseLayout title="Dashboard" noindex>
  <h1>Dashboard</h1>
  <p>Signed in as {user?.name}</p>
  <table>
    <tbody>
      <tr><th>Likes</th><td id="likes">{stats.likes}</td></tr>
      <tr><th>Messages</th><td id="messages">{stats.messages.length}</td></tr>
    </tbody>
  </table>
</BaseLayout>
```

The middleware guarantees that `Astro.locals.user` exists here. Both admin pages pass `noindex` to the layout, and the sitemap and `robots.txt` exclude them.

---

## 12. Tests

### vitest.config.ts and tests/setup.ts

```ts
/// <reference types="vitest/config" />
import { getViteConfig } from "astro/config";

export default getViteConfig({
  test: {
    include: ["tests/**/*.test.{ts,tsx}"],
    environment: "node",
    setupFiles: ["./tests/setup.ts"],
  },
});
```

```ts
import { afterEach } from "vitest";
import { cleanup } from "@testing-library/react";
import "@testing-library/jest-dom/vitest";

afterEach(() => cleanup());
```

### tests/format.test.ts

```ts
import { describe, expect, it } from "vitest";
import { formatDate, readingTime, slugify } from "../src/lib/format";

describe("format helpers", () => {
  it("formats dates in UTC", () => {
    expect(formatDate(new Date("2026-01-10T00:00:00Z"))).toBe("Jan 10, 2026");
  });
  it("slugifies titles", () => {
    expect(slugify("  Hello, Astro World!  ")).toBe("hello-astro-world");
  });
  it("never returns less than one minute", () => {
    expect(readingTime("short")).toBe(1);
    expect(readingTime("word ".repeat(450))).toBe(2);
  });
});
```

### tests/container.test.ts

```ts
import { experimental_AstroContainer as AstroContainer } from "astro/container";
import { expect, it } from "vitest";
import Footer from "../src/components/Footer.astro";
import SEO from "../src/components/SEO.astro";

it("renders the footer", async () => {
  const container = await AstroContainer.create();
  const html = await container.renderToString(Footer);
  expect(html).toContain("RSS");
  expect(html).toContain("/rss.xml");
});

it("renders SEO tags with a canonical URL", async () => {
  const container = await AstroContainer.create({ astroConfig: { site: "https://example.com" } });
  const html = await container.renderToString(SEO, {
    props: { title: "T", description: "D", type: "website", noindex: true },
    request: new Request("https://example.com/blog/x/"),
  });
  expect(html).toContain('<link rel="canonical" href="https://example.com/blog/x/">');
  expect(html).toContain('content="noindex, nofollow"');
});
```

### tests/fixtures/Island.astro and tests/container-island.test.ts

```astro
---
import LikeButton from "../../src/components/LikeButton.tsx";
---
<section><LikeButton client:load initial={4} /></section>
```

```ts
import { experimental_AstroContainer as AstroContainer } from "astro/container";
import { getContainerRenderer } from "@astrojs/react/container-renderer";
import { loadRenderers } from "astro:container";
import { expect, it } from "vitest";
import Island from "./fixtures/Island.astro";
import Footer from "../src/components/Footer.astro";

it("renders a React island to HTML", async () => {
  const renderers = await loadRenderers([getContainerRenderer()]);
  const container = await AstroContainer.create({ renderers });
  const html = await container.renderToString(Island);
  expect(html).toContain("<astro-island");
  // React inserts <!-- --> text separators, strip them before asserting
  expect(html.replaceAll("<!-- -->", "")).toContain("<button type=\"button\">Like (4)</button>");
  console.log(html.match(/<astro-island[^>]*>/)![0].slice(0, 150));
});

it("renderToResponse returns a real Response", async () => {
  const container = await AstroContainer.create();
  const res = await container.renderToResponse(Footer);
  console.log(res.status, res.headers.get("content-type"));
  expect(res.status).toBe(200);
  expect(await res.text()).toContain("RSS");
});
```

### tests/LikeButton.test.tsx

```tsx
// @vitest-environment jsdom
import { fireEvent, render, screen, waitFor } from "@testing-library/react";
import { expect, it, vi } from "vitest";
import LikeButton from "../src/components/LikeButton";

it("increments using the API response", async () => {
  vi.stubGlobal("fetch", vi.fn().mockResolvedValue({ json: async () => ({ likes: 6 }) }));
  render(<LikeButton initial={5} />);
  fireEvent.click(screen.getByRole("button", { name: /like \(5\)/i }));
  await waitFor(() => expect(screen.getByRole("button")).toHaveTextContent("Like (6)"));
  expect(fetch).toHaveBeenCalledWith("/api/like", { method: "POST" });
});
```

### tests/endpoints.test.ts

```ts
import { beforeEach, expect, it } from "vitest";
import { GET } from "../src/pages/api/stats";
import { POST } from "../src/pages/api/like";
import { stats } from "../src/lib/stats";

beforeEach(() => { stats.likes = 0; stats.messages = []; });

it("POST /api/like increments", async () => {
  const res = await (POST as any)({});
  expect(await res.json()).toEqual({ likes: 1 });
});

it("GET /api/stats reflects the store", async () => {
  stats.likes = 3;
  const res = await (GET as any)({});
  expect(res.headers.get("content-type")).toContain("application/json");
  expect(await res.json()).toEqual({ likes: 3, messages: 0 });
});
```

### tests/actions.test.ts

```ts
import { beforeEach, expect, it } from "vitest";
import { server } from "../src/actions";
import { stats } from "../src/lib/stats";

beforeEach(() => { stats.messages = []; });

/**
 * Server actions are functions that must be called with an API context as `this`.
 * Astro marks a real context with a registry symbol; we reuse it for a fake one.
 * This relies on an internal detail (verified on astro 7.5.2), so keep it in ONE helper.
 */
const ACTION_CONTEXT = Symbol.for("astro.actionAPIContext");
function makeContext() {
  const set: unknown[][] = [];
  const ctx = { [ACTION_CONTEXT]: true, params: {}, cookies: { set: (...a: unknown[]) => set.push(a) } } as any;
  return { ctx, set };
}
function form(fields: Record<string, string>) {
  const fd = new FormData();
  for (const [k, v] of Object.entries(fields)) fd.set(k, v);
  return fd;
}

it("contact stores a valid message", async () => {
  const { ctx } = makeContext();
  const { data, error } = await server.contact.call(ctx, form({ name: "Ada", email: "ada@example.com", message: "Hello there, long enough" }));
  expect(error).toBeUndefined();
  expect(data).toEqual({ ok: true, count: 1 });
});

it("contact reports field errors for invalid input", async () => {
  const { ctx } = makeContext();
  const { data, error } = await server.contact.call(ctx, form({ name: "A", email: "bad", message: "short" }));
  expect(data).toBeUndefined();
  expect(error?.code).toBe("BAD_REQUEST");
  expect((error as any).fields.email[0]).toMatch(/email/i);
});

it("login rejects a wrong password and does not set a cookie", async () => {
  const { ctx, set } = makeContext();
  const { error } = await server.login.call(ctx, form({ password: "nope" }));
  expect(error?.code).toBe("UNAUTHORIZED");
  expect(set).toHaveLength(0);
});

it("login sets the session cookie for the default password", async () => {
  const { ctx, set } = makeContext();
  const { data } = await server.login.call(ctx, form({ password: "letmein" }));
  expect(data).toEqual({ ok: true });
  expect(set[0].slice(0, 2)).toEqual(["session", "ok"]);
});
```

### tests/middleware.test.ts

```ts
import { expect, it, vi } from "vitest";
import { onRequest as handler } from "../src/middleware";

// onRequest is typed as returning void | Response; in practice it always returns a Response
const onRequest = (c: any, next: () => Promise<Response>) => handler(c, next as any) as Promise<Response>;

function ctx(path: string, session?: string) {
  const redirect = vi.fn((to: string) => new Response(null, { status: 302, headers: { location: to } }));
  return {
    url: new URL(`http://localhost${path}`),
    cookies: { get: () => (session ? { value: session } : undefined) },
    locals: {} as Record<string, unknown>,
    redirect,
  } as any;
}

it("redirects anonymous visitors away from /admin", async () => {
  const next = vi.fn(async () => new Response("ok"));
  const res = await onRequest(ctx("/admin/"), next);
  expect(res.status).toBe(302);
  expect(res.headers.get("location")).toBe("/admin/login/");
  expect(next).not.toHaveBeenCalled();
});

it("lets a signed-in user through and sets locals", async () => {
  const c = ctx("/admin/", "ok");
  const res = await onRequest(c, async () => new Response("secret"));
  expect(await res.text()).toBe("secret");
  expect(c.locals.user).toEqual({ name: "admin" });
});

it("does not guard public pages", async () => {
  const res = await onRequest(ctx("/blog/"), async () => new Response("public"));
  expect(res.headers.get("Server-Timing")).toMatch(/^app;dur=/);
});
```

### playwright.config.ts and tests/e2e/site.spec.ts

```ts
import { defineConfig } from "@playwright/test";

export default defineConfig({
  testDir: "tests/e2e",
  use: { baseURL: "http://localhost:4403" },
  webServer: {
    command: "npm run build && HOST=127.0.0.1 PORT=4403 node dist/server/entry.mjs",
    url: "http://localhost:4403/api/health",
    reuseExistingServer: !process.env.CI,
  },
});
```

```ts
import { expect, test } from "@playwright/test";

test("home lists posts and the like button hydrates", async ({ page }) => {
  await page.goto("/");
  await expect(page.getByRole("heading", { name: /build things with Astro/i })).toBeVisible();
  await page.getByRole("button", { name: /like/i }).click();
  await expect(page.getByRole("button", { name: /like \(1\)/i })).toBeVisible();
});

test("admin requires login", async ({ page }) => {
  await page.goto("/admin/");
  await expect(page).toHaveURL(/\/admin\/login\//);
  await page.getByLabel("Password").fill("letmein");
  await page.getByRole("button", { name: "Sign in" }).click();
  await expect(page.getByRole("heading", { name: "Dashboard" })).toBeVisible();
});
```

**The Playwright workaround.** `@playwright/test@1.66.0` wanted browser build 1259 and only older builds were cached on the machine (downloading browsers was out of scope), so the first run failed with `Executable doesn't exist at .../chromium_headless_shell-1259/...`. A temporary config that sets `launchOptions.executablePath` to the already installed headless shell (build 1248) made the tests run. In your project run `npx playwright install --with-deps chromium` instead. The temporary config was deleted afterwards.

---

## 13. Docker and CI

> **Unverified locally.** `docker info` reported that the Docker daemon was not reachable, so none of these were built or run. What was verified: the runtime-stage steps outside Docker (a clean directory containing only `package.json`, the lockfile and `dist/`, `npm ci --omit=dev`, `node dist/server/entry.mjs` answering `/api/health` with 200), `docker compose config`, and the YAML of the workflow.

### Dockerfile

```dockerfile
# syntax=docker/dockerfile:1
FROM node:24-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

FROM node:24-alpine AS build
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM node:24-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production HOST=0.0.0.0 PORT=4403
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY --from=build /app/dist ./dist
USER node
EXPOSE 4403
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://127.0.0.1:4403/api/health || exit 1
CMD ["node", "dist/server/entry.mjs"]
```

### .dockerignore

```text
node_modules
dist
.git
.astro
test-results
```

### docker-compose.yml

```yaml
services:
  web:
    build: .
    ports:
      - "4403:4403"
    environment:
      ADMIN_PASSWORD: ${ADMIN_PASSWORD:?set ADMIN_PASSWORD}
    restart: unless-stopped
```

Run it with a password (this would be the command, not run here):

```bash
ADMIN_PASSWORD='choose-a-long-random-value' docker compose up -d --build
curl -fsS http://localhost:4403/api/health
```

### .github/workflows/ci.yml

```yaml
name: CI
on:
  push: { branches: [main] }
  pull_request:
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 24, cache: npm }
      - run: npm ci
      - run: npx astro check
      - run: npm test
      - run: npm run build
      - run: npx playwright install --with-deps chromium
      - run: npm run test:e2e
  docker:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions: { contents: read, packages: write }
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with: { registry: ghcr.io, username: "${{ github.actor }}", password: "${{ secrets.GITHUB_TOKEN }}" }
      - uses: docker/build-push-action@v6
        with: { context: ., push: true, tags: "ghcr.io/${{ github.repository }}:latest" }
```

Details are explained in notes 15 and 17.

### .gitignore additions

Besides the template defaults (`dist/`, `.astro/`, `node_modules/`, `.env`), the project ignores `test-results/` and `playwright-report/`.

---

## 14. Type Check, Tests and Build Results

All commands were run in the project directory with Node 24.16.0.

### Type check

```text
$ npx astro check
17:57:14 [@astrojs/node] Enabling sessions with filesystem storage
17:57:15 [content] Syncing content
17:57:15 [content] Synced content
17:57:15 [types] Generated 733ms
17:57:15 [check] Getting diagnostics for Astro files in /private/tmp/claude-501/s/807520084967/scratchpad/astro_c/cap...
Result (39 files): 
- 0 errors
- 0 warnings
- 0 hints
```

### Unit, container, endpoint, action and middleware tests

```text
$ npx vitest run --reporter=verbose
17:57:20 [@astrojs/node] Enabling sessions with filesystem storage
 RUN  v5.1.2 /private/tmp/claude-501/s/807520084967/scratchpad/astro_c/cap
 ✓ tests/endpoints.test.ts > POST /api/like increments 18ms
 ✓ tests/endpoints.test.ts > GET /api/stats reflects the store 1ms
 ✓ tests/format.test.ts > format helpers > formats dates in UTC 18ms
 ✓ tests/format.test.ts > format helpers > slugifies titles 0ms
 ✓ tests/format.test.ts > format helpers > never returns less than one minute 0ms
 ✓ tests/middleware.test.ts > redirects anonymous visitors away from /admin 17ms
 ✓ tests/middleware.test.ts > lets a signed-in user through and sets locals 2ms
 ✓ tests/middleware.test.ts > does not guard public pages 0ms
 ✓ tests/container.test.ts > renders the footer 22ms
 ✓ tests/container.test.ts > renders SEO tags with a canonical URL 2ms
 ✓ tests/actions.test.ts > contact stores a valid message 13ms
 ✓ tests/actions.test.ts > contact reports field errors for invalid input 1ms
 ✓ tests/actions.test.ts > login rejects a wrong password and does not set a cookie 1ms
 ✓ tests/actions.test.ts > login sets the session cookie for the default password 0ms
 ✓ tests/container-island.test.ts > renders a React island to HTML 34ms
 ✓ tests/container-island.test.ts > renderToResponse returns a real Response 1ms
 ✓ tests/LikeButton.test.tsx > increments using the API response 49ms
 Test Files  7 passed (7)
      Tests  17 passed (17)
   Start at  17:57:21
   Duration  2.03s (setup 44%, transform 25%, import 15%, environment 14%, tests 2%, worker 1%)
```

### Build

```text
$ npm run build
> cap@0.0.1 build
> astro build
17:57:24 [@astrojs/node] Enabling sessions with filesystem storage
17:57:24 [content] Syncing content
17:57:25 [content] Synced content
17:57:25 [types] Generated 576ms
17:57:25 [build] output: "static"
17:57:25 [build] mode: "server"
17:57:25 [build] directory: /private/tmp/claude-501/s/807520084967/scratchpad/astro_c/cap/dist/
17:57:25 [build] adapter: @astrojs/node
17:57:25 [build] Collecting build info...
17:57:25 [build] ✓ Completed in 622ms.
17:57:25 [build] Building server entrypoints...
17:57:25 [vite] ✓ built in 264ms
17:57:25 [vite] ✓ built in 129ms
17:57:25 [vite] ✓ built in 67ms
 prerendering static routes 
17:57:25   ├─ /404.html (+33ms) 
17:57:25   ├─ /blog/index.html (+22ms) 
17:57:25   ├─ /blog/hello-astro/index.html (+3ms) 
17:57:25   ├─ /blog/islands-explained/index.html (+2ms) 
17:57:25   ├─ /projects/index.html (+9ms) 
17:57:25   ├─ /robots.txt (+5ms) 
17:57:25   ├─ /rss.xml (+71ms) 
17:57:25 ✓ Completed in 336ms.
17:57:25 [build] Rearranging server assets...
17:57:25 [build] ✓ Completed in 871ms.
17:57:25 [@astrojs/sitemap] `sitemap-index.xml` created at `dist/client`
17:57:25 [build] Server built in 1.50s
17:57:25 [build] Complete!
```

Note the line `[build] mode: "server"` (the adapter) next to `output: "static"`, and which routes were prerendered: 404, blog index, the two published posts (the draft is absent), projects, `robots.txt` and `rss.xml`.

### Build output (without server chunks)

```text
dist/client/404.html
dist/client/_astro/ClientRouter.astro_astro_type_script_index_0_lang.D5gNiq40.js
dist/client/_astro/LikeButton.BQ3HeiaL.js
dist/client/_astro/client.CuZT3KnT.js
dist/client/_astro/page.DgtqJAkT.js
dist/client/_astro/prefetch.CRCDHcJO.js
dist/client/_astro/react.rjRWtcm9.js
dist/client/blog/hello-astro/index.html
dist/client/blog/index.html
dist/client/blog/islands-explained/index.html
dist/client/favicon.ico
dist/client/favicon.svg
dist/client/projects/index.html
dist/client/robots.txt
dist/client/rss.xml
dist/client/sitemap-0.xml
dist/client/sitemap-index.xml
dist/server/entry.mjs
dist/server/virtual_astro_middleware.mjs
```

### Sizes of the client JavaScript

```text
14585 ClientRouter.astro_astro_type_script_index_0_lang.D5gNiq40.js
659 LikeButton.BQ3HeiaL.js
211945 client.CuZT3KnT.js
47 page.DgtqJAkT.js
2482 prefetch.CRCDHcJO.js
7890 react.rjRWtcm9.js
```

(bytes, file name). `client.*.js` is React DOM, which is why the island page is the heaviest. Content pages load only the `ClientRouter` script plus a tiny `page.*.js`; removing `<ClientRouter />` from `BaseLayout` would remove them (see the performance note).

### End-to-end tests

```text
$ npx playwright test            # run with the executablePath workaround described in section 12
Running 2 tests using 1 worker
  ✓  1 tests/e2e/site.spec.ts:3:1 › home lists posts and the like button hydrates (528ms)
  ✓  2 tests/e2e/site.spec.ts:10:1 › admin requires login (288ms)
  2 passed (6.6s)
```

---

## 15. Running the Node Server and Exercising It with curl

Everything below is the unedited output of one script run against the freshly built server on port 4403 (the server was started and later stopped by the same session).

```text
$ HOST=127.0.0.1 PORT=4403 node dist/server/entry.mjs
17:57:47 [@astrojs/node] Server listening on http://127.0.0.1:4403

$ curl -si /api/health
HTTP/1.1 200 OK
content-type: application/json
server-timing: app;dur=2.5
{"status":"ok","time":"2026-12-17T12:27:48.737Z"}
$ curl -s /api/stats
{"likes":0,"messages":0}

$ curl -s -X POST /api/like  (twice)
{"likes":1}
{"likes":2}

$ curl -si / | head
HTTP/1.1 200 OK
content-type: text/html
server-timing: app;dur=12.1
$ curl -s / | grep -o "<astro-island[^>]*>"
<astro-island uid="Z2iMa5" prefix="r1" component-url="/_astro/LikeButton.BQ3HeiaL.js" component-export="default" renderer-url="/_astro/client.CuZT3KnT.js" props="{&quot;initial&quot;:[0,2]}" ssr client="load" o

$ curl -s /blog/hello-astro/ (head tags)
<title>Hello Astro | Surya Notes</title>
<link rel="canonical" href="https://example.com/blog/hello-astro/">
<meta property="og:type" content="article">
<script type="application/ld+json">{"@context":"https://schema.org","@type":"BlogPosting","headline":"Hello Astro","datePublished":"2026-01-10T00:00:00.000Z","description":"First post on the capstone blog."}</script>

$ curl -s /blog/ | grep -c secret-draft
0
$ curl -s -o /dev/null -w "%{http_code}" /blog/secret-draft/
404

$ curl -s /rss.xml | head -c 520
<?xml version="1.0" encoding="UTF-8"?><rss version="2.0"><channel><title>Surya Notes</title><description>Posts from the capstone blog</description><link>https://example.com/</link><item><title>Islands Explained</title><link>https://example.com/blog/islands-explained/</link><guid isPermaLink="true">https://example.com/blog/islands-explained/</guid><description>Why partial hydration matters.</description><pubDate>Tue, 03 Feb 2026 00:00:00 GMT</pubDate></item><item><title>Hello Astro</title><link>https://example.com/b

$ curl -s /robots.txt
User-agent: *
Allow: /
Disallow: /admin/

Sitemap: https://example.com/sitemap-index.xml

$ curl -s /sitemap-index.xml
<?xml version="1.0" encoding="UTF-8"?><sitemapindex xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"><sitemap><loc>https://example.com/sitemap-0.xml</loc></sitemap></sitemapindex>
$ curl -s /sitemap-0.xml | grep -o "<loc>[^<]*</loc>"
<loc>https://example.com/</loc>
<loc>https://example.com/blog/</loc>
<loc>https://example.com/blog/hello-astro/</loc>
<loc>https://example.com/blog/islands-explained/</loc>
<loc>https://example.com/contact/</loc>
<loc>https://example.com/projects/</loc>

$ curl -si /admin/ (no cookie)
HTTP/1.1 302 Found
location: /admin/login/
server-timing: app;dur=0.1

$ POST /_actions/login/ wrong password
HTTP/1.1 401 Unauthorized
{"type":"AstroActionError","code":"UNAUTHORIZED","status":401,"message":"Wrong password"}

$ POST /_actions/login/ right password
HTTP/1.1 200 OK
set-cookie: session=ok; Max-Age=3600; Path=/; HttpOnly; SameSite=Lax
[{"ok":1},true]

$ curl -s -b jar /admin/
<meta name="robots" content="noindex, nofollow">
<h1>Dashboard</h1>
<p>Signed in as admin</p>
<td id="likes">2</td>
<td id="messages">0</td>

$ POST /_actions/contact/ invalid
HTTP/1.1 400 Bad Request
{"type":"AstroActionInputError","issues":[{"origin":"string","code":"too_small","minimum":2,"inclusive":true,"path":["name"],"message":"Name is too short"},{"origin":"string","code":"invalid_format","format":"email","pattern":"/^(?:[A-Za-z0-9_'+\\-]+\\.)*[A-Za-z0-9_'+\\-]*[A-Za-z0-9_+-]@(?:[A-Za-z0-9][A-Za-z0-9\\-]*\\.)+[A-Za-z]{2,}$/","path":["email"],"message":"Invalid email address"},{"origin":


$ POST /_actions/contact/ valid
HTTP/1.1 200 OK
[{"ok":1,"count":2},true,1]
$ curl -s /api/stats
{"likes":2,"messages":1}

$ curl -s -o /dev/null -w "%{http_code}" /nope
404

$ curl -s /projects/ | grep -o "<li>.*</li>"
<li><a href="https://example.com/gateway">API Gateway</a>: Node, Postgres</li>
<li><a href="https://example.com/notes">Notes Site</a>: Astro, React</li>
```

What it demonstrates:

| Check | Result |
|---|---|
| Health, stats, like | JSON endpoints work; the like counter increments (1, 2) |
| Home page | Server-rendered with an `<astro-island ... client="load">` carrying `props` `{initial: 2}` (the count at render time) |
| Blog post head | Title with the public `SITE_NAME`, canonical URL, `og:type=article` and JSON-LD |
| Draft handling | `Secret Draft` is not on the index and `/blog/secret-draft/` returns 404 |
| RSS | Two items, newest first, absolute links; draft excluded |
| robots / sitemap | `Disallow: /admin/`, sitemap index, and a sitemap without `/admin` URLs |
| Admin guard | Anonymous `/admin/` returns 302 to `/admin/login/` with a `Server-Timing` header |
| Login action | Wrong password: 401 with a typed error; right password: 200 and `Set-Cookie: session=ok; ... HttpOnly; SameSite=Lax` |
| Admin page | With the cookie: dashboard shows signed-in user, `noindex`, and live counters (likes 2, messages 0) |
| Contact action | Invalid input: 400 with `fields`; valid input: 200 (response body `[{"ok":1,"count":2},true,1]` is `devalue` format: `count` is the value at index 2, which is `1`) |
| Stats after actions | `{"likes":2,"messages":1}` |
| 404 | Unknown path returns 404 |

**About the `Origin` header in the script.** The server bound to `127.0.0.1` computed its own origin as `http://localhost:4403`. Astro rejects form-like `POST`s whose `Origin` header differs from that origin (`Cross-site POST form submissions are forbidden`), so the script sends `Origin: http://localhost:4403` for the action calls. A request without any `Origin` header (plain `curl -X POST`) is accepted, and `Origin: http://127.0.0.1:4403` was rejected during development. Behind a proxy configure `site` and `security.allowedDomains` (notes 12 and 17).

---

## 16. What Went Wrong Along the Way

Honest list of real problems met while building this project and how each was fixed:

| Problem | Evidence | Fix |
|---|---|---|
| Wrong Node version | `Node.js v22.22.3 is not supported by Astro! ... ">=22.23.4"` | Use Node 24 |
| `astro check` hung | It was waiting for an interactive install prompt | Install `@astrojs/check` and `typescript` |
| `error.fields` type error in `contact.astro` | `Property 'fields' does not exist on type 'ActionError<...>'` | Use `isInputError(result?.error)` |
| Deprecated Zod calls | `z.string().email()` and `z.string().url()` flagged by `astro check` | `z.email()`, `z.url()` |
| curl POST returned `Cross-site POST form submissions are forbidden` | Origin header `http://127.0.0.1:4403` did not match the computed `http://localhost:4403` | Send `Origin: http://localhost:4403` or none |
| Container test failed with `Like (4)` missing | React renders `Like (<!-- -->4<!-- -->)` | Strip `<!-- -->` before asserting |
| Container render of a React island failed | `NoMatchingRenderer: Unable to render LikeButton` | `loadRenderers([getContainerRenderer()])` |
| Deprecation warning | `Importing getContainerRenderer from @astrojs/react is deprecated` | Import from `@astrojs/react/container-renderer` |
| Page-level container test failed | `TypeError: Invalid URL` (no `site`), and `The collection "blog" does not exist or is empty` | Pass `astroConfig.site`; test components and extracted logic instead of whole pages |
| Action test: `server.login.handler is not a function`, then `ActionCalledFromServerError` | Actions are not directly callable | Call with a fake action context (internal `Symbol.for("astro.actionAPIContext")`) |
| Middleware test type errors | `Property 'status' does not exist on type 'void \| Response'` | Narrow once in a helper |
| Playwright could not find its browser | `Executable doesn't exist at ...chromium_headless_shell-1259` | Install browsers in real life; here an `executablePath` override |

---

## 17. Extending the Project

| Idea | How |
|---|---|
| Real persistence | Replace `stats` with Drizzle + PostgreSQL (note 18 has a verified example); keep the endpoints' response shapes so tests still pass |
| Real sessions | `Astro.session` with a shared driver, or signed cookies; add CSRF-safe logout |
| Images | `astro:assets` `<Image>` for post covers; add a `cover: image()` field in the schema |
| i18n | Add `i18n` config and `fr` posts (note 13) |
| Search | Build a JSON index at build time from `getCollection` and filter client-side in a `client:idle` island |
| Comments | A `client:visible` island loading from an endpoint |
| Performance budget | Add the gzip-size script from note 14 to CI |
| Deploy | Image to GHCR from CI, run on a VPS with nginx in front (note 17) |
| Observability | Request ID middleware, JSON logs, error tracking |

---

## Quick Cheat Sheet

| Step | Command |
|---|---|
| Scaffold | `npm create astro@latest cap -- --template minimal --no-install --no-git --yes` |
| Type check | `npx astro check` |
| Unit and container tests | `npx vitest run` |
| Build | `npm run build` |
| Start the production server | `HOST=127.0.0.1 PORT=4403 node dist/server/entry.mjs` |
| e2e | `npx playwright install --with-deps chromium && npm run test:e2e` |
| Health check | `curl -fsS http://127.0.0.1:4403/api/health` |
| Docker | `docker build -t cap .` and `ADMIN_PASSWORD=... docker compose up -d` |
| Required secret | `ADMIN_PASSWORD` (server, runtime) |
| Prerender an on-demand-by-default site | not needed here: default is static; opt out with `export const prerender = false` |
| Guard a route | Middleware `if (pathname.startsWith("/admin")) ...` plus `Astro.locals` |
| Form with validation | `defineAction({ accept: "form", input: z.object(...), handler })` and `<form method="POST" action={actions.x}>` |

---

## Practice Questions

**Q1. Why are `index.astro`, `contact.astro` and the admin pages marked `prerender = false` while the blog pages are not?**

<details><summary>Answer</summary>

Those pages depend on request-time data: the home page passes the live like counter to the island, the contact page reads the action result of a form POST, and the admin pages read cookies and `locals`. They cannot be rendered at build time. The blog pages and projects depend only on content collections, so they are prerendered into static HTML at build time and served as files by the Node server.

</details>

**Q2. How does the draft post stay unpublished?**

<details><summary>Answer</summary>

The schema defaults `draft` to `false`, `secret-draft.md` sets `draft: true`, and every query filters with `getCollection("blog", ({ data }) => !data.draft)`, including the one in `getStaticPaths`. Because no route is generated for it, `/blog/secret-draft/` returns 404 (verified with curl), and it is missing from the index, RSS and sitemap.

</details>

**Q3. Trace what happens when the like button is clicked on the home page.**

<details><summary>Answer</summary>

The server renders `LikeButton` inside an `<astro-island client="load">` with the initial count in `props`. The browser loads `LikeButton.*.js` and the React renderer, hydrates, and the click handler calls `fetch("/api/like", { method: "POST" })`. The endpoint increments `stats.likes` and returns `{ likes }`; the component sets state to the returned number. The Playwright test asserts the label changes from `Like (0)` to `Like (1)`.

</details>

**Q4. What protects `/admin/` and how can you tell it works from the outside?**

<details><summary>Answer</summary>

The `auth` middleware (second in `sequence(logger, auth)`) checks the `session` cookie for paths starting with `/admin` except `/admin/login`; without `ok` it returns `context.redirect("/admin/login/")`, otherwise sets `locals.user` and calls `next()`. With curl an anonymous request gets `302` with `location: /admin/login/`, and after a successful login action (which sets the `session` cookie) the same request with the cookie jar returns the dashboard HTML. The pages are also `noindex` and excluded from sitemap and robots.

</details>

**Q5. Why does the contact action respond with `[{"ok":1,"count":2},true,1]` and how should a client read it?**

<details><summary>Answer</summary>

Actions serialize results with `devalue`, which flattens objects into arrays of values and refers to them by index: the object `{ ok, count }` points to index 1 (`true`) and index 2 (`1`). A client should not parse it manually; use the Astro action client (`actions.contact(formData)`) or a form with `Astro.getActionResult`, which decode it into `{ ok: true, count: 1 }`.

</details>

**Q6. Which environment values are build-time and which runtime in this project?**

<details><summary>Answer</summary>

`SITE_NAME` is `context: "client", access: "public"`, so it is inlined into the HTML and bundles at build time (it appears in every page title). `ADMIN_PASSWORD` is `context: "server", access: "secret"`, read from the process environment when the server runs, so a Docker image can receive it with `-e`/Compose `environment`. In production the secret must not have a default value.

</details>

**Q7. Which tests would you add before putting this into production?**

<details><summary>Answer</summary>

Tests for rate limiting and lockout on login, cookie attributes (`secure`, signed value), the draft and sitemap rules (a test that fails if a draft or `/admin` URL appears in `sitemap-0.xml` or `rss.xml`), accessibility checks with axe in Playwright, a visual snapshot of key pages, the contact action with a real persistence layer (against a test database), and a JavaScript size budget check on `dist/client/_astro`.

</details>

**Q8. The Playwright run needed a workaround here. What was it and what do you do in CI?**

<details><summary>Answer</summary>

The installed Playwright version expected Chromium build 1259 but only older builds existed, so launch failed with `Executable doesn't exist`. The workaround pointed `launchOptions.executablePath` at an installed headless shell. In CI, run `npx playwright install --with-deps chromium` after `npm ci` so the downloaded browser always matches the Playwright version.

</details>

**Q9. What is unverified in this capstone and how would you verify it?**

<details><summary>Answer</summary>

The Docker image build and container run, the Compose stack with a real container, and the GitHub Actions workflow on GitHub. Verify by starting Docker and running `docker build -t cap .`, `ADMIN_PASSWORD=... docker compose up -d --build` followed by the curl script and `docker inspect` health status, and by pushing the repository to GitHub and reading the Actions run. The local pieces already verified are the runtime stage steps, the Compose config and the YAML syntax.

</details>

**Q10. Name three design limitations of the demo and how you would remove each.**

<details><summary>Answer</summary>

1. In-memory `stats` resets on restart and differs per replica: use a database (Drizzle + PostgreSQL) or Redis. 2. The `session=ok` cookie is forgeable: use signed tokens or `Astro.session` with a shared driver, add `secure: true`, rotation and rate limiting. 3. The `ADMIN_PASSWORD` default and plain-text comparison: remove the default, store a salted hash, and use constant-time comparison. Also consider `security.allowedDomains` behind a proxy and compression at nginx.

</details>
