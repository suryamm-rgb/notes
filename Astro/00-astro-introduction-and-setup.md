# Astro Introduction and Setup

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Astro Is](#1-what-astro-is)
2. [MPA vs SPA and Why It Matters](#2-mpa-vs-spa-and-why-it-matters)
3. [Zero JavaScript by Default and Islands Architecture](#3-zero-javascript-by-default-and-islands-architecture)
4. [When to Choose Astro (and When Not To)](#4-when-to-choose-astro-and-when-not-to)
5. [Requirements and Creating a Project with create-astro](#5-requirements-and-creating-a-project-with-create-astro)
6. [Project Structure](#6-project-structure)
7. [The CLI Commands](#7-the-cli-commands)
8. [The Dev Server and Background Mode](#8-the-dev-server-and-background-mode)
9. [Adding Integrations with astro add](#9-adding-integrations-with-astro-add)
10. [The Configuration File](#10-the-configuration-file)
11. [Editor Setup](#11-editor-setup)
12. [TypeScript in Astro](#12-typescript-in-astro)
13. [Type Checking with astro check](#13-type-checking-with-astro-check)
14. [How a Page Is Rendered](#14-how-a-page-is-rendered)
15. [Static Output vs On-Demand Rendering](#15-static-output-vs-on-demand-rendering)
16. [What Changed Across Recent Major Versions](#16-what-changed-across-recent-major-versions)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. What Astro Is

Astro is a web framework for building **content-driven websites**: blogs, marketing sites, documentation, portfolios, e-commerce storefronts. Its core promise is simple: **ship as little JavaScript to the browser as possible**.

Three ideas define it:

| Idea | Meaning |
|---|---|
| Server-first HTML | Pages are rendered to HTML on the server (at build time or on request). The browser gets finished markup. |
| Islands | Only the interactive widgets ("islands") you mark get JavaScript. The rest of the page stays plain HTML. |
| UI-agnostic | You can use React, Vue, Svelte, Solid, Preact, Lit or Alpine components, even several in one page. |

An Astro project is made of:

- `.astro` components (HTML-like templates with a JavaScript/TypeScript "frontmatter" fence)
- Markdown and MDX content
- Optional framework components (`.tsx`, `.vue`, `.svelte`)
- API endpoints (`.ts` files that return a `Response`)

> Versions in these notes: everything was verified against **astro 7.5.2** (Vite 8, TypeScript 6, React 19, Tailwind 4.3, `@astrojs/mdx` 8.1, `@astrojs/react` 7.1, `@astrojs/node` 11.2) installed in a scratch project. When a feature needs a certain Astro version, the text says so.

---

## 2. MPA vs SPA and Why It Matters

| | SPA (single page app) | MPA (multi page app, Astro default) |
|---|---|---|
| Navigation | JavaScript swaps the view; the page never really reloads | Every link is a normal browser navigation to a new HTML document |
| First load | Download a JS bundle, run it, then render | HTML arrives ready to paint |
| JS cost | Grows with the whole app | Grows only with the interactive islands on that page |
| SEO | Needs SSR to be reliable | Works naturally, content is in the HTML |
| Shared state across pages | Easy (in memory) | Needs storage, URL, cookies or a store library |
| Best for | Dashboards, apps behind login | Content sites, shops, docs, marketing |

Astro is an MPA framework. If you want SPA-like transitions between pages (animations, persisted elements) without becoming an SPA, you can opt into **view transitions** by adding the `<ClientRouter />` component (covered in the routing and islands notes). Without it, each link is a full page load, which is fast because pages are small.

**Real-world tip:** a common full-stack pattern is Astro for the public site (marketing, blog, docs) and a separate React/Next SPA for the logged-in dashboard. You can also keep both in Astro by using on-demand rendering for the dashboard pages and islands for the interactive parts.

---

## 3. Zero JavaScript by Default and Islands Architecture

By default, an `.astro` component renders to HTML **at build or request time on the server and no JavaScript is sent**. This holds even for framework components: a React component placed in an Astro page is rendered to static HTML and its JS is *not* shipped unless you add a `client:*` directive.

Here is the real output from the scratch project when the same React `Counter` component is used twice, with and without a directive:

```astro
---
import Counter from '../components/Counter';
---
<Counter start={5}><p>child from astro</p></Counter>   <!-- no directive: static HTML only -->
<Counter client:load start={1} />                       <!-- island: hydrated in the browser -->
```

Rendered HTML (trimmed). The first one is just markup:

```html
<div><button>local <!-- -->5<!-- --> shared <!-- -->0</button><p>child from astro</p></div>
```

The second one is wrapped in a `<astro-island>` custom element carrying everything needed to hydrate it:

```html
<astro-island uid="FJHgS" component-url="/_astro/Counter.CfPQiyuh.js" component-export="default"
  renderer-url="/_astro/client.CuZT3KnT.js" props="{&quot;start&quot;:[0,1]}" ssr client="load" ...>
```

Notice `props="{"start":[0,1]}"`: props are serialized to JSON (the `[0,1]` is Astro's type tag format: `0` means plain value) so they must be **serializable**: strings, numbers, booleans, arrays, objects, `Date`, `Map`, `Set`, `URL`, `RegExp`, `BigInt`, typed arrays. Functions cannot cross the boundary.

### The island idea in one picture

```text
 +--------------------------------------------------+
 |  Header (static HTML)                            |
 |  +---------------------------+                   |
 |  | SearchBox  (island, JS)   |                   |
 |  +---------------------------+                   |
 |  Article text (static HTML)                      |
 |  +--------------+   +--------------------+       |
 |  | LikeButton   |   | Comments (island,  |       |
 |  | (island)     |   | client:visible)    |       |
 |  +--------------+   +--------------------+       |
 |  Footer (static HTML)                            |
 +--------------------------------------------------+
```

Each island hydrates **independently and in parallel**; one slow island does not block the others. You control *when* each one hydrates (`client:load`, `client:idle`, `client:visible`, `client:media`, `client:only`), covered in detail in the islands note.

### Compared with other approaches

| Approach | What is shipped |
|---|---|
| Classic SPA hydration (React SSR + `hydrateRoot`) | The whole page tree as JS, then hydration of everything |
| React Server Components | Server components send no JS, but you still ship the React runtime and a router |
| Astro islands | Only the islands you mark, each with its own framework runtime if needed |

**Common mistake:** adding `client:load` to everything "just in case". That recreates the SPA cost. Start with no directive, then add the lightest one that works.

---

## 4. When to Choose Astro (and When Not To)

Choose Astro when:

- The site is mostly **content** (text, images, docs, product pages) and speed and SEO matter.
- You want to write content in Markdown/MDX and fetch data from a CMS or database at build or request time.
- You want to mix UI libraries or migrate gradually between them.
- You want simple hosting: static files on any CDN.

Think twice when:

- The product is a **highly interactive app** (a spreadsheet, a design tool, a dashboard with real-time widgets everywhere). A full SPA or a meta-framework like Next.js/Remix is more natural.
- Most pages need complex client-side state shared across routes.
- You need a deep integration with one framework's server features (React Server Components, server actions with `use server`). Astro has its own server features instead (Astro Actions, endpoints, middleware, server islands).

| Need | Astro feature |
|---|---|
| Blog/docs | Content collections, Markdown, MDX |
| Forms and mutations | Actions, endpoints |
| Auth/sessions | Middleware, `Astro.session`, `Astro.cookies` |
| Personalised fragments on cached pages | Server islands (`server:defer`) |
| Images | `<Image />`, `<Picture />`, `astro:assets` |
| Fonts | The built-in fonts API (`fonts` config) |
| Environment variables | `astro:env` |

---

## 5. Requirements and Creating a Project with create-astro

### Requirements

- **Node.js**: the installed Astro 7.5.2 declares `"engines": { "node": ">=22.23.4" }`. In our test the Node 22.22.3 that was on the machine printed this and refused to run:

```text
Node.js v22.22.3 is not supported by Astro!
Please upgrade Node.js to a supported version: ">=22.23.4"
```

  Upgrade Node (for example `nvm install 22` to get the latest 22.x) if you see this. Always read the `engines` field of the Astro version you install; it moves with majors.
- A package manager: npm, pnpm, yarn or bun all work.
- A terminal and an editor.

### Create a project

```bash
npm create astro@latest            # interactive wizard
# or with flags, non-interactive:
npm create astro@latest -- my-site --template minimal --no-install --no-git --yes
```

`create-astro` (v5.3.3 when this was written) accepts:

| Flag | Purpose |
|---|---|
| `[dir]` | Project folder name |
| `--template <name>` | Starter: `basics`, `blog`, `minimal`, or a GitHub repo like `user/repo` |
| `--install` / `--no-install` | Install dependencies or not |
| `--add <integrations>` | Add integrations during creation, e.g. `--add react,tailwind` |
| `--git` / `--no-git` | Initialize a git repository or not |
| `--no-ai` | Skip creating AI agent files such as `AGENTS.md` |
| `--yes` / `-y` | Accept all defaults |
| `--no` / `-n` | Decline all defaults |
| `--dry-run` | Walk through without writing anything |

Then:

```bash
cd my-site
npm install
npm run dev
```

The `minimal` template creates just a few files. This is its complete `package.json`:

```json
{
  "name": "proj",
  "type": "module",
  "version": "0.0.1",
  "engines": { "node": ">=22.23.4" },
  "scripts": {
    "dev": "astro dev",
    "build": "astro build",
    "preview": "astro preview",
    "astro": "astro"
  },
  "dependencies": { "astro": "^7.5.2" }
}
```

Notice `"type": "module"`: Astro projects are ES modules. Use `import`, not `require`, in config and scripts.

---

## 6. Project Structure

What `create-astro` produced for the minimal template (verified):

```text
my-site/
├── .vscode/               # recommends the Astro extension
├── public/
│   ├── favicon.ico
│   └── favicon.svg
├── src/
│   └── pages/
│       └── index.astro
├── AGENTS.md              # tips for AI coding agents (skip with --no-ai)
├── README.md
├── astro.config.mjs
├── package.json
└── tsconfig.json
```

A fuller real-world project looks like this:

```text
my-site/
├── public/                 # copied as-is to the site root, never processed
├── src/
│   ├── assets/             # images imported by components (optimized)
│   ├── components/         # .astro and framework components
│   ├── content/            # Markdown/MDX/JSON content for collections
│   ├── data/               # JSON used by the file() loader
│   ├── layouts/            # page shells
│   ├── pages/              # routes: every file becomes a URL
│   ├── styles/             # global CSS
│   ├── actions/            # Astro Actions (index.ts)
│   ├── content.config.ts   # defines content collections
│   ├── live.config.ts      # optional: live collections
│   └── middleware.ts       # optional: request middleware
├── .astro/                 # generated types (git-ignored)
├── astro.config.mjs
└── tsconfig.json
```

| Folder/file | Rules |
|---|---|
| `src/pages/` | **Required.** Files here become routes. Only `.astro`, `.md`, `.mdx`, `.html` and `.ts`/`.js` endpoints. |
| `src/components/`, `src/layouts/` | Convention only. Name them however you like. |
| `public/` | Served unchanged from `/`. `public/robots.txt` becomes `/robots.txt`. Not hashed, not optimized. |
| `src/assets/` | Convention for images that you `import`. They go through the image pipeline and get hashed filenames. |
| `src/content.config.ts` | Must be exactly this name and location (Astro 5+). The old `src/content/config.ts` only works with `legacy.collectionsBackwardsCompat: true`. |
| `.astro/` | Generated by `astro sync`/`dev`/`build`; contains `types.d.ts` and content typings. Add to `.gitignore`. |
| `dist/` | Build output. Add to `.gitignore`. |

**`public/` vs `src/assets/`:** put a file in `public/` when the URL must stay stable (`/favicon.ico`, `/robots.txt`, a PDF you link from emails). Put images in `src/assets/` so Astro can resize, convert to WebP/AVIF, and cache-bust the filename. In the scratch build, `src/assets/hero.png` became `/_astro/hero.BkYinZUm_Z4Ytdg.webp` with width/height attributes.

---

## 7. The CLI Commands

`astro --help` in 7.5.2 lists these (real output):

```text
add          Add an integration.
build        Build your project and write it to disk.
check        Check your project for errors.
create-key   Create a cryptography key
dev          Start the development server.
docs         Open documentation in your web browser.
info         List info about your current Astro setup.
preview      Preview your build locally.
sync         Generate TypeScript types for all Astro modules.
preferences  Configure user preferences.
telemetry    Configure telemetry settings.
```

Global flags: `--config <path>`, `--root <path>`, `--site <url>`, `--base <pathname>`, `--verbose`, `--silent`, `--json`.

| Command | What it does |
|---|---|
| `astro dev` | Dev server with HMR on `http://localhost:4321` by default. Flags: `--port`, `--host`, `--open`, `--force`, `--background`, `--allowed-hosts`. |
| `astro build` | Production build into `dist/`. Flags: `--outDir`, `--mode`, `--force`, `--timings`, `--devOutput`. |
| `astro preview` | Serves the built output locally to test it. Static output uses a simple server. With an adapter, the adapter provides the preview. Also supports `--background`, `stop`, `status`, `logs`. |
| `astro check` | Runs the TypeScript language server over `.astro`, `.ts` and `.tsx` files and reports errors, warnings and hints. Needs `@astrojs/check` and `typescript` installed. |
| `astro sync` | Regenerates `.astro/` types (content collections, env, actions, fonts). Run it in CI before `tsc`. `--force` clears the content cache. |
| `astro add` | Installs an integration and edits `astro.config.mjs` for you. |
| `astro info` | Prints versions: handy for bug reports. |

Real `astro info` output from the scratch project:

```text
Astro                    v7.5.2
Vite                     v8.4.4
Node                     v22.23.4
System                   macOS (arm64)
Package Manager          npm
Output                   static
Adapter                  none
Integrations             @astrojs/mdx (v8.1.0)
                         @astrojs/react (v7.1.0)
```

A real build (trimmed):

```text
[content] Syncing content
[content] Synced content
[types] Generated 1.18s
[build] output: "static"
[build] Building static entrypoints...
 generating static routes
  ├─ /404.html (+15ms)
  ├─ /about/index.html (+6ms)
  ├─ /api/posts.json (+7ms)
  ...
[build] 11 page(s) built in 1.85s
[build] Complete!
```

`astro build --timings` prints a summary of where time went, useful for slow builds.

**Common mistake:** running `astro preview` and expecting hot reload. Preview serves the last `dist/`; rebuild after changes.

---

## 8. The Dev Server and Background Mode

`astro dev` starts a Vite 8 based server. It compiles pages on demand and serves them with HMR. In dev, rendered HTML includes the dev toolbar and `data-astro-source-file` attributes so the toolbar can show where each element came from. The toolbar is dev-only and can be disabled with `devToolbar: { enabled: false }`.

Astro 7 adds **background mode** (the scaffolded `AGENTS.md` even recommends it for coding agents):

```bash
astro dev --background     # start, then return the terminal immediately
astro dev status           # is it running?
astro dev logs --follow    # tail its logs
astro dev stop             # stop it
```

Real output from the scratch project:

```text
{"message":"Dev server running at http://localhost:4401 (pid 64334, uptime 10s, background)", ...}
{"message":"Stopped dev server (pid 64334).", ...}
```

In a non-interactive shell (like a CI job or an agent) `astro dev` also forked itself to the background automatically in our test and printed the `Stop:`/`Status:`/`Logs:` hints, so always use `astro dev stop` to shut it down instead of hunting for the process. A lock file prevents two dev servers for one project; `--ignore-lock` overrides that.

Useful dev server options in `astro.config.mjs`:

```js
export default defineConfig({
  server: {
    port: 4321,
    host: true,            // listen on LAN, handy to test on your phone
    open: false,
    allowedHosts: ['my-tunnel.example.com'], // required for tunnels/custom hosts
  },
});
```

If you get "Blocked request. This host is not allowed" when using a tunnel or a custom domain locally, add it to `server.allowedHosts` or pass `--allowed-hosts`.

---

## 9. Adding Integrations with astro add

`astro add` installs the package, applies the right config changes, and prompts before editing files.

```bash
npx astro add react          # UI frameworks: react preact vue svelte solid-js lit alpinejs
npx astro add mdx sitemap
npx astro add tailwind
npx astro add node           # SSR adapters: node vercel netlify cloudflare deno
npx astro add react --yes    # accept all prompts
```

From the real `astro add --help`:

| Group | Names |
|---|---|
| UI frameworks | react, preact, vue, svelte, solid-js, lit, alpinejs |
| Documentation | starlight |
| SSR adapters | netlify, vercel, deno, cloudflare, node |
| Others | tailwind, mdx, markdoc, partytown, sitemap |

For Tailwind, `astro add tailwind` installs `tailwindcss` plus `@tailwindcss/vite`, adds the Vite plugin, and creates a global CSS file containing `@import "tailwindcss";` (this is the Tailwind 4 setup; the old `@astrojs/tailwind` integration is for Tailwind 3 and is obsolete). Tailwind setup is covered in the styling note.

Integrations appear in the config's `integrations` array:

```js
import { defineConfig } from 'astro/config';
import mdx from '@astrojs/mdx';
import react from '@astrojs/react';

export default defineConfig({
  integrations: [mdx(), react()],
});
```

Integrations can add renderers (React), file types (MDX), Vite plugins, injected routes, dev toolbar apps or adapters. Keep their versions aligned with Astro: for example `@astrojs/vue@7.1.7` and `@astrojs/svelte@9.1.7` declare `peerDependencies.astro: ^7.0.0`, and `@astrojs/cloudflare@15.0.0` needs `^7.5.0`.

---

## 10. The Configuration File

`astro.config.mjs` (also `.js`, `.ts`, `.mts`, `.cjs` variants are supported) default-exports `defineConfig(...)`, which only exists for type hints.

```js
// astro.config.mjs
// @ts-check
import { defineConfig } from 'astro/config';

export default defineConfig({
  site: 'https://example.com',   // used by Astro.site, sitemap, canonical URLs, RSS
  base: '/',                     // sub-path deployment, e.g. '/docs'
  trailingSlash: 'ignore',       // 'always' | 'never' | 'ignore'
  output: 'static',              // 'static' | 'server'
  integrations: [],
  redirects: {},
  vite: {},                      // escape hatch to Vite config
  build: { format: 'directory', inlineStylesheets: 'auto' },
  compressHTML: true,
  devToolbar: { enabled: true },
});
```

The most important options (all present in the installed type definitions):

| Option | Purpose |
|---|---|
| `site`, `base` | Absolute site URL and base path |
| `output` | `'static'` (default) or `'server'`. There is no `'hybrid'` anymore: use `export const prerender = ...` per route |
| `adapter` | Deployment adapter (needed for any on-demand rendering) |
| `integrations`, `vite` | Extend Astro and Vite |
| `redirects` | Route-level redirects |
| `image`, `markdown`, `i18n`, `env`, `fonts` | Subsystem configuration |
| `security` | `checkOrigin`, `allowedDomains`, CSP |
| `session`, `cache`, `routeRules`, `logger` | Server features |
| `prefetch` | Link prefetching strategy |
| `scopedStyleStrategy` | `'attribute'` (default), `'class'`, `'where'` |
| `prerenderConflictBehavior` | `'warn'` (default), `'error'`, `'ignore'` when two routes generate the same URL |
| `legacy.collectionsBackwardsCompat` | Temporary compatibility with pre-5 content collections |

You can point the CLI at another file with `--config`. We used this to build the same project in four configurations (static, node adapter, different Markdown processors, fonts) from one folder.

**Real-world tip:** keep `site` set from day one. Without it, `Astro.site` is `undefined`, and code like `new URL(path, Astro.site)` throws `TypeError: Invalid URL` during the build (we hit exactly this in the scratch project).

---

## 11. Editor Setup

The official **Astro VS Code extension** (`astro-build.astro-vscode`, which the template recommends in `.vscode/extensions.json`) provides syntax highlighting, diagnostics, IntelliSense for components, props and imports, and Prettier/formatting support. Under the hood it ships the Astro language server (`@astrojs/language-server`), the same one `astro check` uses.

Other editors:

| Editor | Support |
|---|---|
| VS Code and forks (Cursor, Windsurf) | Official extension |
| JetBrains (WebStorm) | Official Astro plugin |
| Neovim | `astro` tree-sitter parser plus the `astro-ls` language server via lspconfig |
| Zed, Sublime, Emacs | Community extensions that wrap the language server |

Formatting:

```bash
npm i -D prettier prettier-plugin-astro
```

```json
// .prettierrc
{
  "plugins": ["prettier-plugin-astro"],
  "overrides": [{ "files": "*.astro", "options": { "parser": "astro" } }]
}
```

---

## 12. TypeScript in Astro

TypeScript works **out of the box** in `.astro` frontmatter, in `<script>` tags, and in `.ts`/`.tsx` files. Astro never type checks during `dev`/`build` (it only strips types); use `astro check` for that.

The generated `tsconfig.json`:

```json
{
  "extends": "astro/tsconfigs/strict",
  "include": [".astro/types.d.ts", "**/*"],
  "exclude": ["dist"]
}
```

Astro ships three presets under `astro/tsconfigs/`:

| Preset | Notes |
|---|---|
| `base` | Minimum settings Astro needs |
| `strict` | Recommended: `strict: true` and friends |
| `strictest` | Strict plus `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noUnusedLocals`, `noImplicitReturns` and more |

The `include` of `.astro/types.d.ts` is what provides types for `astro:content`, `astro:env`, `astro:actions` and `import.meta.env`. If those types look missing, run `npx astro sync`.

Typing component props:

```astro
---
interface Props {
  title: string;
  tag?: 'h2' | 'h3';
}
const { title, tag: Tag = 'h2' } = Astro.props;
---
<Tag>{title}</Tag>
```

Extra things to know:

- Use `import type { ... }` for type-only imports, so the compiler can drop them safely. (`verbatimModuleSyntax` is on in the presets.)
- Path aliases are configured in `tsconfig.json` and Astro/Vite honor them:

```json
{
  "extends": "astro/tsconfigs/strict",
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@components/*": ["src/components/*"],
      "@layouts/*": ["src/layouts/*"]
    }
  }
}
```

- Typing environment variables, the `Astro.locals` object and middleware is done in `src/env.d.ts` or the `.astro/types.d.ts` that is generated for you.
- Types for the framework components (React) come from their own packages (`@types/react`).

---

## 13. Type Checking with astro check

```bash
npm i -D @astrojs/check typescript
npx astro check
```

Add it to CI as `"build": "astro check && astro build"`.

Real output on a deliberately broken page (`<Card title={42} tag="h4" />` and a missing required prop):

```text
src/pages/bad.astro:6:2 - error ts(2322): Type '{}' is not assignable to type 'IntrinsicAttributes & Props'.
  Property 'title' is missing in type '{}' but required in type 'Props'.
src/pages/bad.astro:5:18 - error ts(2322): Type '"h4"' is not assignable to type '"h2" | "h3" | undefined'.
src/pages/bad.astro:5:7 - error ts(2322): Type 'number' is not assignable to type 'string'.
src/pages/bad.astro:3:7 - error ts(2322): Type 'string' is not assignable to type 'number'.
Result (26 files):
- 4 errors
- 0 warnings
- 4 hints
```

On a clean project:

```text
Result (17 files):
- 0 errors
- 0 warnings
- 0 hints
```

Gotchas:

- `astro check` looks at **everything** your tsconfig `include`s. A leftover `dist-test/` folder full of compiled JS produced pages of noise in our test until we deleted it. Keep `"exclude": ["dist"]` and delete extra output folders.
- Unused variables show up as hints/warnings (`'n' is declared but its value is never read`).
- It reports `.astro` template problems (wrong props, unknown attributes), not runtime errors.
- Run `astro check --help` to see the flags of your installed version (a `--watch` mode exists; the flag list was not verified here).

---

## 14. How a Page Is Rendered

Take this `.astro` file:

```astro
---
// 1. Component script (frontmatter): runs on the server only
const greeting = 'Hello';
const items = ['a', 'b'];
---
<!-- 2. Component template: HTML plus {expressions} -->
<h1>{greeting}, world</h1>
<ul>{items.map((i) => <li>{i}</li>)}</ul>
```

The steps for each request or build:

1. **Route matching**: Astro maps the URL to a file in `src/pages/` (or an injected route).
2. **Run the frontmatter**: the code between the `---` fences executes on the **server** (at build time for static pages, on every request for on-demand pages). It can `await` at the top level, call databases, read files, or hit APIs.
3. **Render the template**: expressions are evaluated and nested components are rendered recursively, producing an HTML string (streamed to the browser in on-demand mode).
4. **Collect assets**: styles from every component used on the page are collected and either inlined or emitted as a CSS file; `<script>` tags are bundled.
5. **Hydrate islands** (client side): for each `client:*` island, Astro emits an `<astro-island>` element and a tiny loader script. The browser later downloads and runs only that component's JS.
6. **Output**: for static pages a file like `dist/about/index.html` is written; for on-demand pages the HTML is returned from the server handler.

Real compiled output from the scratch home page (headers abbreviated) shows what comes out:

```html
<!DOCTYPE html><html lang="en"><head><meta charset="utf-8">
<meta name="generator" content="Astro v7.5.2"><title>Home</title>
<link rel="canonical" href="https://example.com/">
<link rel="stylesheet" href="/_astro/Base.DnLd6O0c.css">
<style>.card[data-astro-cid-yk4hkwyg]{border:1px solid var(--brand)}</style></head>
<body><article class="card" data-astro-cid-yk4hkwyg>...
```

Things to notice:

- `<!DOCTYPE html>` was added automatically by Astro when a page does not have a full html root (our `[...path].astro` page produced exactly `<!DOCTYPE html><p>rest: docs/intro docs</p>`). A page that renders a bare fragment still gets a doctype; mark real fragments as partials (see the layouts note) to avoid that.
- Scoped styles got `data-astro-cid-*` attributes.
- Small stylesheets were inlined, larger ones became `_astro/*.css` (`build.inlineStylesheets: 'auto'`).
- Frontmatter code and imports of server-only modules never appear in the output.

**Important mental model:** frontmatter is **not** shipped to the browser. Things like `console.log` there show up in your terminal, not the browser console. Browser code lives in `<script>` tags and in framework islands.

---

## 15. Static Output vs On-Demand Rendering

Astro 5+ has just two `output` values:

| `output` | Default behavior | Opt out per page |
|---|---|---|
| `'static'` (default) | Every page is prerendered at build time | `export const prerender = false` makes a page render on demand (needs an adapter) |
| `'server'` | Every page renders on demand | `export const prerender = true` prerenders that page |

The old `'hybrid'` mode was merged into `'static'` in Astro 5.

On-demand rendering requires an **adapter**. Without one we got a clear build error when a page set `prerender = false`:

```text
[NoAdapterInstalled] ...
Error reference: https://docs.astro.build/en/reference/errors/no-adapter-installed/
```

With the Node adapter it works. Real test with `@astrojs/node@11.2.1`:

```js
// astro.server.config.mjs
import { defineConfig } from 'astro/config';
import node from '@astrojs/node';
export default defineConfig({
  output: 'server',
  adapter: node({ mode: 'standalone' }),
});
```

```bash
astro build --config astro.server.config.mjs
PORT=4401 HOST=127.0.0.1 node dist-server/server/entry.mjs
curl -s localhost:4401/ssr/
# <!DOCTYPE html><p>SSR ua=curl/8.7.1</p>
```

The build output has `dist/client/` (static assets) and `dist/server/entry.mjs` (the server).

When to render on demand: personalised pages, pages that read cookies/headers, search results, anything that must be fresh per request, API endpoints that talk to a database. When to prerender: everything else. Prerendered pages are served by a CDN with no server cost.

**Real-world tip:** you do not have to go all or nothing. A static marketing site plus `export const prerender = false` on `/api/*` endpoints and `/dashboard` is a very common setup, and server islands (see the islands note) let one static page include a few per-user fragments.

---

## 16. What Changed Across Recent Major Versions

Astro moves quickly and many tutorials online are out of date. The installed 7.5.2 types and runtime confirm the following:

| Old advice | Current reality |
|---|---|
| `<ViewTransitions />` component | Renamed `<ClientRouter />` (Astro 5); `<ViewTransitions />` is gone |
| `Astro.glob('./posts/*.md')` | **Removed.** Use `import.meta.glob` or content collections. A search of the 7.5.2 runtime finds no `Astro.glob` |
| `output: 'hybrid'` | Removed (Astro 5). Use `'static'` plus `prerender = false` |
| Content collections by folder (`src/content/config.ts`, `entry.slug`, `entry.render()`) | Content Layer API: `src/content.config.ts`, loaders (`glob`, `file`), `entry.id`, and `render(entry)` imported from `astro:content`. Old behavior is only available through `legacy.collectionsBackwardsCompat` |
| `import { z } from 'astro:content'` | Still exported but marked `TODO: remove in Astro 8`. Use `import { z } from 'astro/zod'` (Zod 4) |
| `@astrojs/tailwind` integration | Tailwind 4 via `@tailwindcss/vite` plugin (`astro add tailwind`) |
| `experimental.env`, `experimental.actions`, `experimental.serverIslands` | All stable (`astro:env`, `astro:actions`, `server:defer`) |
| Web fonts through manual `@font-face` or link tags | Built-in `fonts` config and `<Font />` component (stable since 6.0) |
| `markdown.remarkPlugins` / `rehypePlugins` (remark/rehype only) | Default Markdown processor is now the native **Sätteri** pipeline; the old keys are deprecated in favor of `markdown.processor` (`satteri()` or `unified()`). Details in the content note |
| Live data via custom endpoints | Live content collections (`src/live.config.ts`, `defineLiveCollection`) |
| Hand-written CSP meta tags | `security.csp` config (stable) |

Newer 7.x server-side config keys that appear in the installed types: `cache` and `routeRules` (version 7.0.0), `logger`, `session`, and several `experimental.*` flags (such as `incrementalBuild`, `parallelPrerender`, `collectionStorageDrivers`) whose names show they are still unstable. Treat anything under `experimental` as subject to change between minors.

**Rule of thumb:** when a tutorial uses an API you cannot find in the types shipped in `node_modules/astro/dist/types/public/config.d.ts`, check the docs' "upgrade to vN" guide before copying the code. That file is excellent first-hand documentation: each option carries its description and `@version`.

---

## Quick Cheat Sheet

| Task | Command or code |
|---|---|
| Create a project | `npm create astro@latest -- my-site --template minimal --no-git --yes` |
| Dev server | `astro dev` (default port 4321), `astro dev --background`, `astro dev stop` |
| Production build | `astro build` then `astro preview` |
| Type check | `npm i -D @astrojs/check typescript` then `astro check` |
| Regenerate types | `astro sync` |
| Add React / MDX / Tailwind | `astro add react`, `astro add mdx`, `astro add tailwind` |
| Print versions | `astro info` |
| Another config file | `astro build --config other.config.mjs` |
| Required folder | `src/pages/` |
| Static assets, not processed | `public/` |
| Optimized images | `src/assets/` + `import img from '...'` |
| Collections config | `src/content.config.ts` |
| Output modes | `'static'` (default), `'server'`; per page `export const prerender = true/false` |
| On-demand rendering needs | An adapter (`astro add node`) |
| Hydrate a component | `<Comp client:load />` (or `idle`, `visible`, `media`, `only`) |
| Frontmatter runs | On the server only |
| Node requirement (7.5.2) | `>=22.23.4` |
| Absolute URL helpers | Set `site` in config, then `Astro.site` and `Astro.url` |

---

## Practice Questions

**1. What does "zero JavaScript by default" mean for a React component used in an `.astro` page without a `client:*` directive?**

<details><summary>Answer</summary>

The component is rendered to static HTML on the server and **no JavaScript for it is sent to the browser**. It will look right but it will not be interactive (no `onClick`, no state updates). Adding a `client:*` directive turns it into an island: Astro wraps it in `<astro-island>` and ships its JS and the React renderer to hydrate it.

</details>

**2. Name three differences between an SPA and an MPA, and say which one Astro is by default.**

<details><summary>Answer</summary>

Astro is an MPA by default. Differences: (1) navigation is a real document load per page instead of JS swapping views; (2) the first paint is ready HTML instead of "download JS, then render"; (3) the JS cost grows with islands per page, not the whole app; (4) cross-page state needs cookies/storage/URL/stores instead of in-memory state. You can add SPA-like transitions with `<ClientRouter />`.

</details>

**3. You run `astro dev` and get "Node.js ... is not supported by Astro". What do you check and do?**

<details><summary>Answer</summary>

Read the `engines.node` field of the installed Astro (`node_modules/astro/package.json`; in 7.5.2 it is `>=22.23.4`). Upgrade Node to a version that satisfies it (for example with nvm), reinstall if needed, and re-run. Do not downgrade Astro to avoid the check unless you must stay on an old Node.

</details>

**4. What is the difference between `public/` and `src/assets/`?**

<details><summary>Answer</summary>

`public/` files are copied untouched to the site root with stable URLs (`/robots.txt`, `/favicon.ico`); they are not optimized or hashed. `src/assets/` is a convention for files you `import` in components; Astro processes them (resize, WebP/AVIF conversion through `<Image />`, hashed filenames like `/_astro/hero.BkYinZUm_Z4Ytdg.webp`) and bundles them.

</details>

**5. A page has `export const prerender = false` and the build fails with `NoAdapterInstalled`. Why, and how do you fix it?**

<details><summary>Answer</summary>

On-demand rendering needs a runtime to execute the page on each request, and that runtime is provided by an adapter. Run `npx astro add node` (or vercel, netlify, cloudflare, ...) so the config gets `adapter: node({ mode: 'standalone' })`. With `output: 'static'`, only the pages that opt out of prerendering run on the server.

</details>

**6. Where does the code in the `---` fence run, and what does that imply for secrets such as a database URL?**

<details><summary>Answer</summary>

It runs only on the server (during the build for static pages, on every request for on-demand pages) and is never shipped to the browser. So you can safely use server-only secrets there (for example `getSecret` from `astro:env/server` or `import.meta.env.DB_URL`), as long as you do not pass them as props to a `client:*` island or print them in the template, because anything rendered into HTML or serialized into island props is public.

</details>

**7. Which command regenerates the types for content collections and `astro:env`, and which command reports type errors inside `.astro` files?**

<details><summary>Answer</summary>

`astro sync` regenerates the types in `.astro/`; `astro check` (needs `@astrojs/check` and `typescript`) reports type errors in `.astro`, `.ts` and `.tsx` files. `astro dev` and `astro build` strip types but do not check them, so a CI job should run `astro check` explicitly.

</details>

**8. In the scratch build, `new URL('/blog/x/', Astro.site)` threw `TypeError: Invalid URL`. What was the cause?**

<details><summary>Answer</summary>

The config used for that build did not set `site`, so `Astro.site` was `undefined` and `new URL(path, undefined)` is invalid. Fix it by setting `site: 'https://example.com'` in `astro.config.mjs` (and by using environment-specific values if staging and production differ).

</details>

**9. A tutorial tells you to use `Astro.glob('./posts/*.md')` and `<ViewTransitions />`. What do you use in Astro 7 instead?**

<details><summary>Answer</summary>

`Astro.glob` was removed; use content collections (`getCollection`) or `import.meta.glob`. `<ViewTransitions />` was renamed `<ClientRouter />` (imported from `astro:transitions`) in Astro 5. In general, compare tutorial APIs with the installed types and the upgrade guides.

</details>

**10. What are the two `output` values in Astro 7, and how do you make one page behave differently from the rest?**

<details><summary>Answer</summary>

`'static'` (default, everything prerendered) and `'server'` (everything rendered on demand). There is no `'hybrid'` mode. Override a single route with `export const prerender = false` in a static project (needs an adapter) or `export const prerender = true` in a server project. The same export works in endpoints.

</details>
