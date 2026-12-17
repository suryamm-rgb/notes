# Astro Notes: From Beginner to Production

A structured set of study notes that takes a full stack developer from the first `npm create astro@latest` to building, testing, optimizing and deploying a complete Astro site: components, routing, content collections, islands, view transitions, images, data fetching, server rendering, Actions, middleware, i18n and SEO, performance, configuration, Docker and CI/CD, advanced internals and a runnable capstone project.

Each note covers its topic in natural order from the basic idea to the details that matter in production, with runnable examples, expected output, common mistakes, a cheat sheet and ten practice questions with answers. The target version is **Astro 7.5.2** (Vite 8, Rolldown, Node adapter 11.2.1). Examples in the later notes were built and run on that version; where something could not be run locally (Docker builds, GitHub Actions, cloud deployments, nginx, third-party CMS services), the note says it is "unverified locally".

> **Node requirement.** `astro@7.5.2` declares `"engines": { "node": ">=22.23.4" }` and the CLI refuses to run on older versions (Node 22.22.3 printed `Node.js v22.22.3 is not supported by Astro!`). Check `node -v` before you start. Node 24 is a safe choice for development, CI and Docker.

---

## Suggested Learning Path

1. **Getting started** (note 00): what Astro is, the islands idea, creating a project, folder layout, CLI commands and the dev server.
2. **Building pages** (notes 01, 02, 03, 04): the `.astro` component syntax, file-based routing and dynamic routes, layouts and slots, and styling (scoped CSS, global CSS, Sass, Tailwind). Do these four together; they are the core skill.
3. **Content** (note 05): content collections, loaders, Zod schemas, Markdown and MDX. This is where most blogs and docs sites live.
4. **Interactivity** (notes 06, 07): framework islands and client directives, then plain client scripts, web components and view transitions. Learn when **not** to hydrate.
5. **Assets and data** (notes 08, 09): `astro:assets` images and fonts, data fetching at build time and request time, environment variables.
6. **Going dynamic** (notes 10, 11, 12): server rendering and adapters, Actions and forms, middleware, authentication and security.
7. **Shipping quality** (notes 13, 14, 15): i18n, SEO, RSS and sitemaps; performance; testing with Vitest, the Container API and Playwright.
8. **Operating it** (notes 16, 17): configuration, integrations and TypeScript; deployment with static hosts, Docker, nginx and GitHub Actions.
9. **Mastery** (notes 18, 19): internals, custom loaders, live collections, databases, migrations and debugging, then the end-to-end capstone project.

If you are a full stack developer in a hurry: 00, 01, 02, 03, 05, 06, 10, 11, 12, then 14 and 17, and return for the rest. If you only need to ship a content site: 00 to 05, 07, 08, 13, 14 and 17.

---

## Notes

| # | Note | What it covers |
|---|---|---|
| 00 | [Astro Introduction and Setup](00-astro-introduction-and-setup.md) | What Astro is, MPA versus SPA, islands, requirements, `create-astro`, project structure, CLI and dev server |
| 01 | [Astro Components and Syntax](01-astro-components-and-syntax.md) | Frontmatter, template expressions, props, slots, conditional rendering and the component syntax |
| 02 | [Astro Pages and Routing](02-astro-pages-and-routing.md) | File-based routing, dynamic routes, `getStaticPaths`, rest parameters, endpoints, redirects |
| 03 | [Astro Layouts and Composition](03-astro-layouts-and-composition.md) | Layouts, nested layouts, head management, SEO component, `Astro.url` and `Astro.site` |
| 04 | [Astro Styling](04-astro-styling.md) | Scoped and global styles, CSS variables, `class:list`, Sass, Tailwind |
| 05 | [Astro Content Collections, Markdown and MDX](05-astro-content-collections.md) | Content layer, `glob` and `file` loaders, Zod schemas, references, Markdown and MDX |
| 06 | [Astro Islands and Framework Integrations](06-astro-islands-and-framework-integrations.md) | UI framework integrations, client directives, what the browser receives |
| 07 | [Astro Client Scripts and View Transitions](07-astro-client-scripts-and-view-transitions.md) | Bundled scripts, `is:inline`, web components, `ClientRouter`, transition lifecycle |
| 08 | [Astro Images and Assets](08-astro-images-and-assets.md) | `public` versus `src`, `Image`, `Picture`, responsive images, remote images, fonts |
| 09 | [Astro Data Fetching and Environment Variables](09-astro-data-fetching-and-environment.md) | `fetch` in frontmatter, build time versus request time, APIs, CMS, `astro:env` |
| 10 | [Astro SSR, Adapters and Rendering Modes](10-astro-ssr-adapters-and-rendering-modes.md) | Static versus on-demand rendering, per-route `prerender`, adapters, cookies, headers |
| 11 | [Astro Actions and Forms](11-astro-actions-and-forms.md) | `defineAction`, Zod validation, progressive enhancement, `ActionError`, calling actions |
| 12 | [Astro Middleware, Authentication and Security](12-astro-middleware-auth-and-security.md) | `defineMiddleware`, `sequence`, `locals`, sessions, auth strategies, origin checks, CSP |
| 13 | [Astro i18n, SEO, RSS and Sitemap](13-astro-i18n-seo-rss-and-sitemap.md) | i18n routing and helpers, fallback, domains, translated collections, meta tags, JSON-LD, sitemap, RSS |
| 14 | [Astro Performance Optimization](14-astro-performance-optimization.md) | Zero-JS baseline, directive choice, bundle analysis, prefetch, images, fonts, caching, route caching, Core Web Vitals |
| 15 | [Astro Testing](15-astro-testing.md) | Vitest with `getViteConfig`, Container API, Testing Library, endpoints, actions, middleware, Playwright, CI |
| 16 | [Astro Configuration, Integrations and TypeScript](16-astro-configuration-integrations-and-typescript.md) | Config tour, Vite and aliases, tsconfig presets, `astro:env`, writing integrations, dev toolbar, markdown, experimental flags |
| 17 | [Astro Deployment and CI/CD](17-astro-deployment-and-ci-cd.md) | GitHub Pages, Netlify, Cloudflare, Vercel, Node adapter, Docker, Compose, nginx, GitHub Actions, monitoring |
| 18 | [Astro Advanced Topics](18-astro-advanced-topics.md) | Rendering internals, Container API, custom and live loaders, rewrites, CMS patterns, Drizzle with PostgreSQL, monorepos, migrations, debugging |
| 19 | [Astro Capstone Project](19-astro-capstone-project.md) | A blog, portfolio and dashboard: collections, React island, view transitions, endpoints, Actions, middleware, RSS, sitemap, tests, Docker and CI |

---

## Which Note Covers What

| If you want to learn about... | Read |
|---|---|
| Creating a project, the CLI, the dev server | 00, 16 |
| `.astro` syntax, props, slots | 01 |
| Routes, dynamic routes, `getStaticPaths`, endpoints | 02, 10 |
| Layouts, `<head>`, canonical URLs | 03, 13 |
| CSS, Sass, Tailwind | 04, 14 |
| Blog and docs content, Markdown, MDX | 05, 13, 18 |
| React, Vue, Svelte components and hydration | 06, 14 |
| Browser scripts, web components, page transitions | 07, 14 |
| Images and fonts | 08, 14 |
| Fetching data, environment variables, secrets | 09, 16, 17 |
| Server rendering, cookies, adapters | 10, 17 |
| Forms and validation | 11, 19 |
| Login, sessions, protecting routes | 12, 19 |
| Multilingual sites | 13 |
| Search engine optimization, sitemap, RSS | 03, 13 |
| Making the site fast | 14 |
| Testing components, endpoints and actions | 15 |
| `astro.config.mjs`, TypeScript, aliases | 16 |
| Writing an integration or a toolbar app | 16, 18 |
| Hosting, Docker, nginx, CI/CD | 17 |
| Custom loaders, live data, databases, CMS | 18 |
| Upgrading and migrating from other frameworks | 18 |
| A complete working example | 19 |
| Debugging | 14, 15, 18 |

---

## Cheat Sheet: Top 30 Commands and APIs

```bash
# 1. Create a project (Node >= 22.23.4)
npm create astro@latest my-site -- --template minimal --no-git --yes

# 2. Develop, build, preview
npm run dev          # astro dev
npm run build        # astro build
npx astro preview    # production preview (background in 7.x: status, stop, logs)

# 3. Add an integration or adapter
npx astro add react   # also: sitemap, node, mdx, vercel, netlify, cloudflare

# 4. Check types and templates (install @astrojs/check and typescript first)
npx astro check

# 5. Regenerate generated types, report versions, make an encryption key
npx astro sync   &&   npx astro info   &&   npx astro create-key

# 6. Upgrade Astro and official integrations together
npx @astrojs/upgrade
```

```astro
---
// 7. Component: props, slots, expressions
interface Props { title: string }
const { title } = Astro.props;
---
<h1>{title}</h1>
<slot />
<slot name="footer" />

<!-- 8. Island with a client directive -->
<Counter client:visible />        <!-- also: client:load, client:idle, client:media, client:only="react" -->

<!-- 9. Server island (needs an adapter) -->
<Avatar server:defer><p slot="fallback">Loading</p></Avatar>

<!-- 10. Styles and scripts -->
<style> h1 { color: tomato; } </style>
<script> document.querySelector("h1")?.addEventListener("click", () => alert("hi")); </script>

<!-- 11. Images and view transitions -->
<Image src={hero} alt="Hero" />
<ClientRouter />
```

```ts
// 12. Routing: dynamic route paths
export async function getStaticPaths() { return [{ params: { id: "a" }, props: { x: 1 } }]; }

// 13. On-demand page or endpoint
export const prerender = false;
export const GET: APIRoute = ({ params, request, cookies, locals }) => Response.json({ ok: true });

// 14. Content collection with a loader and a Zod schema
import { defineCollection } from "astro:content";
import { glob } from "astro/loaders";
import { z } from "astro/zod";
const blog = defineCollection({ loader: glob({ pattern: "**/*.md", base: "./src/content/blog" }), schema: z.object({ title: z.string() }) });

// 15. Read content and render it
const posts = await getCollection("blog", ({ data }) => !data.draft);
const { Content } = await render(post);

// 16. Action
export const server = { contact: defineAction({ accept: "form", input: z.object({ email: z.email() }), handler: async (i) => ({ ok: true }) }) };

// 17. Middleware
export const onRequest = sequence(logger, auth);   // context.locals, context.redirect(), context.rewrite()

// 18. Typed environment
env: { schema: { API_SECRET: envField.string({ context: "server", access: "secret" }) } }   // import { API_SECRET } from "astro:env/server"

// 19. Redirects and rewrites
redirects: { "/old": "/new" }      // config
return Astro.rewrite("/maintenance/");

// 20. Site-wide config you will always touch
export default defineConfig({ site: "https://example.com", output: "static", adapter: node({ mode: "standalone" }), integrations: [sitemap()] });

// 21. i18n helpers
import { getRelativeLocaleUrl } from "astro:i18n";   // getRelativeLocaleUrl("fr", "about") -> "/fr/about/"

// 22. RSS endpoint
return rss({ title, description, site: context.site!, items });

// 23. Prefetch
prefetch: { prefetchAll: false, defaultStrategy: "hover" }    // <a data-astro-prefetch>

// 24. Route caching (7.0+)
cache: { provider: memoryCache() }; routeRules: { "/blog/[...path]": { maxAge: 300, swr: 60 } };  Astro.cache.set({ maxAge: 60 });

// 25. Test a component with the Container API
const html = await (await AstroContainer.create()).renderToString(Footer, { props, slots, request });

// 26. Vitest config that understands Astro
export default getViteConfig({ test: { include: ["tests/**/*.test.ts"] } });
```

```bash
# 27. Run the production Node server
HOST=0.0.0.0 PORT=4403 node dist/server/entry.mjs

# 28. Unit tests and end-to-end tests
npx vitest run   &&   npx playwright install --with-deps chromium && npx playwright test

# 29. Smoke test after deploy
curl -fsS https://example.com/api/health | grep '"status":"ok"'

# 30. Debug logging
DEBUG=astro:* npx astro dev        # and: astro dev --verbose
```

---

## How to Use These Notes

- Read the notes in order the first time; use the lookup table above afterwards.
- Type out the examples in a scratch project. Change them until they break, then fix them; the "common mistakes" sections list the breakages that really happened.
- Keep `node_modules/astro/dist/types/public/config.d.ts` open while configuring: it documents every option with its `@version`, and is the most reliable reference for the exact version you run.
- Build the capstone (note 19) yourself, then extend it with a database and your own content.
- Answer each note's practice questions before expanding the answers.
- Check "unverified locally" markers: those parts (Docker, CI, cloud hosts, nginx, CMS services) deserve a test in your own environment before you rely on them.
- Never deploy with default secrets. The demo password and in-memory state in the capstone are for learning only.
