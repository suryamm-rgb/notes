# Astro Configuration, Integrations and TypeScript

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [The Configuration File](#1-the-configuration-file)
2. [A Tour of the Top-Level Options](#2-a-tour-of-the-top-level-options)
3. [Routing, URL and Output Options](#3-routing-url-and-output-options)
4. [Server, Security and Session Options](#4-server-security-and-session-options)
5. [Vite Configuration and Aliases](#5-vite-configuration-and-aliases)
6. [TypeScript Setup and tsconfig Presets](#6-typescript-setup-and-tsconfig-presets)
7. [Environment Variables and Type Safety](#7-environment-variables-and-type-safety)
8. [Ambient Types and env.d.ts](#8-ambient-types-and-envdts)
9. [Using Integrations and astro add](#9-using-integrations-and-astro-add)
10. [The Official Integration Landscape](#10-the-official-integration-landscape)
11. [Writing a Custom Integration](#11-writing-a-custom-integration)
12. [The Integration Hooks Reference](#12-the-integration-hooks-reference)
13. [Dev Toolbar Apps](#13-dev-toolbar-apps)
14. [Markdown Configuration](#14-markdown-configuration)
15. [Build Options](#15-build-options)
16. [Experimental Flags and Caution](#16-experimental-flags-and-caution)
17. [Configuration Patterns and Common Mistakes](#17-configuration-patterns-and-common-mistakes)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. The Configuration File

Astro reads one config file from the project root. Supported names: `astro.config.mjs`, `astro.config.js`, `astro.config.ts`, `astro.config.mts`, `astro.config.cjs`. The default template uses `.mjs`.

```js
// astro.config.mjs
// @ts-check
import { defineConfig } from "astro/config";

// https://astro.build/config
export default defineConfig({});
```

`defineConfig` does nothing at runtime; it exists so your editor (and `// @ts-check`) autocompletes and type checks every option.

### Important properties of the config file

- It runs in **Node.js** when you start a CLI command (`astro dev`, `build`, `preview`, `check`, `sync`). It is not part of your site bundle, so browser APIs are not available.
- It is ESM. Use `import`, top-level `await` is fine. In `.mjs` use `import.meta.url` instead of `__dirname`.
- Environment variables are **not** automatically loaded into `process.env` while the config runs. Use `loadEnv` from `vite` if you must read `.env` values inside the config:

```js
import { defineConfig } from "astro/config";
import { loadEnv } from "vite";

const { SITE_URL } = loadEnv(process.env.NODE_ENV ?? "development", process.cwd(), "");

export default defineConfig({ site: SITE_URL ?? "http://localhost:4321" });
```

- Several CLI flags override the file: `--config <path>`, `--root <path>`, `--site <url>`, `--base <pathname>` (all listed by `astro --help`).

### Checking what Astro sees

```text
$ npx astro info
Astro                    v7.5.2
Vite                     v8.4.4
Node                     v24.16.0
System                   macOS (arm64)
Package Manager          npm
Output                   static
Adapter                  @astrojs/node (v11.2.1)
Integrations             @astrojs/react (v7.1.0)
                         @astrojs/sitemap (v3.7.8)
```

This is real output from the capstone. Paste it in bug reports. (It then asks "Copy to clipboard?", which is interactive.)

### CLI commands

The real `astro --help` for 7.5.2 lists: `add`, `build`, `check`, `create-key`, `dev`, `docs`, `info`, `preview`, `sync`, `preferences`, `telemetry`. `create-key` generates the encryption key used for server islands and actions when you build on one machine and deploy on another (see the deployment note).

### Node version

`astro@7.5.2` declares `"engines": { "node": ">=22.23.4" }`. On Node 22.22.3 every command prints:

```text
Node.js v22.22.3 is not supported by Astro!
Please upgrade Node.js to a supported version: ">=22.23.4"
```

Use `.nvmrc`/`.node-version` and the `engines` field to keep every environment aligned.

---

## 2. A Tour of the Top-Level Options

These keys come from the real `AstroUserConfig` type in `astro@7.5.2`. Each is optional.

| Key | Type / example | What it does |
|---|---|---|
| `site` | `"https://example.com"` | Public origin. Needed by sitemap, RSS, canonical URLs, `Astro.site` |
| `base` | `"/docs"` | Deploy under a sub-path (GitHub project pages) |
| `trailingSlash` | `"ignore" \| "always" \| "never"` | URL policy for dev server and endpoints (default `"ignore"`) |
| `redirects` | `{ "/old": "/new" }` or `{ "/old": { status: 302, destination: "/new" } }` | Static redirects |
| `output` | `"static" \| "server"` | Default rendering mode (default `"static"`) |
| `adapter` | `node({...})` | Runtime for on-demand pages |
| `integrations` | `[react(), sitemap()]` | Plugins |
| `root`, `srcDir`, `publicDir`, `outDir`, `cacheDir` | paths | Directory layout (`srcDir` default `./src`, `outDir` default `./dist`) |
| `compressHTML` | `true` | Minify HTML output |
| `scopedStyleStrategy` | `"where" \| "class" \| "attribute"` | How scoped CSS is attached (default `"attribute"`, the `data-astro-cid` attributes you see in output) |
| `prerenderConflictBehavior` | `"warn" \| "error" \| "ignore"` | What to do when two prerendered routes produce the same path |
| `vite` | Vite config | Extend the underlying Vite (section 5) |
| `security` | `{ checkOrigin, allowedDomains, csp, actionBodySizeLimit, serverIslandBodySizeLimit }` | Security (section 4) |
| `build` | `{ format, client, server, assets, assetsPrefix, serverEntry, redirects, inlineStylesheets, concurrency }` | Build output (section 15) |
| `server` | `{ host, port, allowedHosts, headers, open }` | Dev/preview server |
| `serverIslands` | `{ routePrefix }` | URL prefix of server island requests (default `/_server-islands/`) |
| `session` | `{ driver, cookie, ttl }` (`options` deprecated) | `Astro.session` storage |
| `devToolbar` | `{ enabled, placement }` | The dev toolbar |
| `prefetch` | `{ prefetchAll, defaultStrategy }` | Link prefetching |
| `image` | `{ service, domains, remotePatterns, layout, responsiveStyles, objectFit, breakpoints, ... }` | Image optimization |
| `markdown` | `{ shikiConfig, syntaxHighlight, remarkPlugins, rehypePlugins, gfm, smartypants, remarkRehype, processor }` | Markdown pipeline (section 14) |
| `i18n` | `{ locales, defaultLocale, fallback, routing, domains }` | Internationalization (note 13) |
| `env` | `{ schema, validateSecrets }` | Typed environment variables (section 7) |
| `fonts` | `[{ provider, name, cssVariable, ... }]` | Fonts API (note 14) |
| `cache` and `routeRules` | `{ provider: memoryCache() }`, rules | Route caching (new in 7.0) |
| `logger` | `{ entrypoint, config }` | Custom log destination/format |
| `legacy` | `{ collectionsBackwardsCompat }` | Temporary compatibility switches |
| `experimental` | flags | Early access features (section 16) |

### Reading the generated docs

Every option above carries a JSDoc block with `@version` in the installed package, for example `i18n @version 3.5.0`, `fonts @version 6.0.0`, `cache @version 7.0.0`, `markdown.processor @version 6.4.0`, `security.allowedDomains @version 5.14.2`. Open `node_modules/astro/dist/types/public/config.d.ts` to read the documentation for the exact version you run. That file is the most reliable reference when blog posts disagree.

### A realistic starting config

The capstone's configuration:

```js
// astro.config.mjs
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

With `output: "static"` plus an adapter, pages are prerendered by default and any page that exports `prerender = false` is rendered on demand (the build reported `[build] output: "static"` and `[build] mode: "server"`).

---

## 3. Routing, URL and Output Options

### `site` and `base`

```js
export default defineConfig({
  site: "https://user.github.io",
  base: "/my-repo",
});
```

With a `base`, **every** absolute path in your templates must include it. Use `import.meta.env.BASE_URL` (always ends according to `trailingSlash`) or the framework helpers:

```astro
<a href={`${import.meta.env.BASE_URL}about/`}>About</a>
```

Static assets in `public/` are served under the base too. Forgetting `base` for links or images is the number one GitHub Pages bug.

### `trailingSlash`

| Value | Behavior |
|---|---|
| `"ignore"` (default) | `/about` and `/about/` both work in dev |
| `"always"` | `/about` redirects to `/about/` (dev) and endpoints require the slash |
| `"never"` | `/about/` redirects to `/about` |

Combined with `build.format` (`"directory"` produces `about/index.html`, `"file"` produces `about.html`, `"preserve"` keeps the source layout) it decides your final URLs. Choose once; hosting rules (Netlify "pretty URLs", nginx `try_files`) must match.

### `redirects`

```js
redirects: {
  "/old-blog": "/blog",
  "/blog/[slug]": "/articles/[slug]",
  "/legacy": { status: 302, destination: "/new" },
},
```

In a static build Astro writes small HTML redirect pages (meta refresh); with an adapter it uses real HTTP redirects. Dynamic parameters are supported. Use `build.redirects: false` to skip generating the HTML files if the host handles redirects itself (a Netlify `_redirects` file, for example).

### `output` and per-page `prerender`

| `output` | Default for pages | Opt-out |
|---|---|---|
| `"static"` (default) | Prerendered at build | `export const prerender = false` on pages that need a server |
| `"server"` | Rendered on demand | `export const prerender = true` on pages that can be static |

Prefer `"static"` + a few `prerender = false` pages for content sites. (The older `"hybrid"` mode no longer exists; its behavior is the default.)

### `prerenderConflictBehavior`

If two routes would produce the same file (`/fr` from a fallback and `/fr/` from your own page) Astro warns: `Could not render /fr from route /fr/ as it conflicts with higher priority route /fr`. Change to `"error"` in CI if you want conflicts to fail the build.

---

## 4. Server, Security and Session Options

### `server`

```js
server: {
  host: true,                  // listen on all interfaces (or "0.0.0.0")
  port: 4321,
  allowedHosts: ["myapp.local"], // dev/preview host allowlist
  headers: { "X-Frame-Options": "DENY" },
  open: false,
}
```

`server` configures `astro dev` and `astro preview`. In production the **adapter** controls host and port (for Node: `HOST` and `PORT` environment variables).

### `security`

| Option | Meaning |
|---|---|
| `checkOrigin` | Default `true`: reject cross-site form `POST`s to on-demand routes |
| `allowedDomains` | Hosts for which `X-Forwarded-Host` is trusted (since 5.14.2). Empty means the header is ignored |
| `csp` | Content Security Policy generation (stable in Astro 7, see below) |
| `actionBodySizeLimit` | Max action body (default 1 MB) |
| `serverIslandBodySizeLimit` | Max server island body |

Real behavior of `checkOrigin` observed with the Node server started as `HOST=127.0.0.1 PORT=4403`:

```text
POST /api/like  Origin: http://localhost:4403   -> {"likes":1}
POST /api/like  Origin: https://example.com     -> Cross-site POST form submissions are forbidden
POST /api/like  Origin: http://127.0.0.1:4403   -> Cross-site POST form submissions are forbidden
POST /api/like  (no Origin header)               -> {"likes":2}
```

The server derived its own origin as `http://localhost:4403` (it did not trust the `Host`-derived value `127.0.0.1`), so the same-origin browser request from `http://localhost:4403` passes. Behind a proxy set `security.allowedDomains` to your public host so the computed origin is correct.

### Content Security Policy

```js
security: {
  csp: {
    algorithm: "SHA-256",
    directives: ["default-src 'self'", "img-src 'self' https:"],
  },
}
```

Real result: the build emitted a `<meta http-equiv="content-security-policy">` tag containing `default-src 'self';img-src 'self' https:; script-src 'self' 'sha256-...' ...` with the hashes of every inline script and style Astro generated for that page. It also printed a warning:

```text
[WARN] [config] Shiki syntax highlighting uses inline styles that are not compatible with Content Security Policy (CSP). Consider using Prism syntax highlighting or disable CSP if Shiki is required.
```

So CSP with the default Shiki highlighter needs `markdown.syntaxHighlight: "prism"` (or none). Further options exist: `scriptDirective` and `styleDirective` with `hashes`, `resources` and `strictDynamic`.

### `session`

The Node adapter enables sessions with filesystem storage automatically (a real log line: `[@astrojs/node] Enabling sessions with filesystem storage`). Configure a shared driver (Redis, Netlify Blobs, Cloudflare KV) for multi-instance deployments:

```js
import { defineConfig, sessionDrivers } from "astro/config";

export default defineConfig({
  session: { driver: sessionDrivers.redis({ url: process.env.REDIS_URL }), ttl: 3600 },
});
```

In Astro 7 you pass a driver **factory** from `sessionDrivers` (the installed package exports `fs`, `redis`, `netlifyBlobs`, `cloudflareKVBinding`, `mongodb`, `s3`, `db0`, `lruCache` and many more, all from `unstorage`). The older form `driver: "redis", options: { ... }` is marked `@deprecated` in the installed types ("will be removed in Astro 8"). Store typed data by declaring `App.SessionData`. Sessions were not exercised in these notes beyond the log line.

### `logger`

`logger: { entrypoint, config }` lets you replace Astro's console logger (exports under `astro/logger`, `astro/logger/json` for JSON lines). Useful for structured logging in production. Not run here.

---

## 5. Vite Configuration and Aliases

Astro 7 builds on **Vite 8** (verified: `astro info` prints `Vite v8.4.4`, and `npm ls` shows `rolldown@1.5.1`). The `vite` key is merged into Astro's own Vite configuration:

```js
export default defineConfig({
  vite: {
    resolve: { alias: { "~icons": new URL("./src/icons", import.meta.url).pathname } },
    build: { sourcemap: true },
    server: { watch: { usePolling: true } }, // Docker on some hosts
    plugins: [/* any Vite plugin */],
  },
});
```

Things to know:

- Plugins in `vite.plugins` apply to client and server builds. Use `apply: "build"` or `enforce` as usual.
- Astro owns parts of the config (`root`, `base`, `build.outDir`, `publicDir`). Do not set those inside `vite`; use the Astro keys.
- Some Vite 5/6/7 plugins may need updates for Vite 8. Check the plugin's peer dependencies. The Rolldown-based pipeline is largely compatible, but advanced `rollupOptions` usage can differ.

### Path aliases via tsconfig

Astro reads `paths` from `tsconfig.json`; you do **not** need `vite.resolve.alias` for them. Verified in a scratch project:

```json
{
  "extends": "astro/tsconfigs/strict",
  "include": [".astro/types.d.ts", "**/*"],
  "exclude": ["dist"],
  "compilerOptions": {
    "baseUrl": ".",
    "paths": { "@/*": ["src/*"], "@utils/*": ["src/utils/*"] }
  }
}
```

```astro
---
import { greet } from "@utils/greet";
---
<h1>{greet("Astro")}</h1>
```

The build output contained `<h1>Hello, Astro!</h1>`, so the alias resolved with no extra Vite config. Rules:

- Restart the dev server after changing `paths`.
- Aliases work in `.astro`, `.ts`, `.tsx`, and CSS `@import`/`url()` mostly, but not inside `public/` or Markdown links.
- Prefer `vite.resolve.alias` only for non-TypeScript aliases or aliases pointing outside the project.

### `import.meta.glob`, raw and URL imports

Standard Vite features work: `import.meta.glob("./posts/*.md", { eager: true })`, `import logo from "./logo.svg?raw"` (the SVG source as a string), `import url from "./file.pdf?url"`, `import Worker from "./w.ts?worker"`.

### Dev server proxy

```js
vite: { server: { proxy: { "/api": "http://localhost:8080" } } }
```

Only applies in `astro dev`. In production use your reverse proxy.

### Environment-specific config

```js
const isProd = process.env.NODE_ENV === "production";
export default defineConfig({
  vite: { build: { minify: isProd ? "esbuild" : false } },
});
```

Check the `build.minify` options supported by your Vite version before relying on one value.

---

## 6. TypeScript Setup and tsconfig Presets

TypeScript works out of the box in `.astro` frontmatter, `.ts`, `.tsx` and `<script>` tags. Astro **never type-checks during `dev` or `build`**; it only strips types (esbuild/OXC). Type errors surface in your editor (Astro language server) and with `astro check`.

### The three presets (verified in `node_modules/astro/tsconfigs`)

```text
base.json  strict.json  strictest.json
```

```json
{
  "extends": "astro/tsconfigs/strict",
  "include": [".astro/types.d.ts", "**/*"],
  "exclude": ["dist"]
}
```

This is exactly what `npm create astro` produced. Content of the presets:

| Preset | Adds |
|---|---|
| `base` | `target: ESNext`, `module: ESNext`, `moduleResolution: Bundler`, `allowImportingTsExtensions`, `resolveJsonModule`, `verbatimModuleSyntax`, `isolatedModules`, `noEmit`, `forceConsistentCasingInFileNames`, `esModuleInterop`, `skipLibCheck`, `allowJs`, `jsx: preserve`, plus `include`/`exclude` using `${configDir}` |
| `strict` | `base` + `"strict": true` |
| `strictest` | `strict` + more flags such as `noUncheckedIndexedAccess`, `noImplicitOverride`, `exactOptionalPropertyTypes` and friends (read the file for the current list) |

### Why `verbatimModuleSyntax` matters

It forces `import type` for type-only imports:

```ts
import type { APIRoute } from "astro";        // correct
import { type CollectionEntry } from "astro:content"; // also correct
```

Importing a type without `type` can leak server-only code into client bundles.

### JSX for frameworks

When using React, your `tsconfig.json` needs the right JSX settings. For React add:

```json
{
  "compilerOptions": {
    "jsx": "react-jsx",
    "jsxImportSource": "react"
  }
}
```

(`@astrojs/react` documents this; with several JSX frameworks, set `jsxImportSource` per file with `/** @jsxImportSource preact */` pragmas.)

### Generated types

`astro sync` (also run by `dev` and `build`) writes `.astro/types.d.ts` and related files: collection types, `astro:content`, `astro:env`, `astro:actions` and so on. Directory listing of the capstone:

```text
.astro/
  collections/  content-assets.mjs  content-modules.mjs  content.d.ts
  fonts.d.ts  integrations/  types.d.ts
```

Never commit `.astro/` (the template `.gitignore` excludes it). Your `tsconfig.json` must `include` `.astro/types.d.ts`.

### Type-checking commands

```bash
npm i -D @astrojs/check typescript
npx astro check          # whole project, prints errors/warnings/hints
npx astro check --watch
```

Real warning from the capstone: `'(params?: ...): ZodString' is deprecated` for `z.string().url()`; the fix is `z.url()`, `z.email()` (Zod 4, exported via `astro/zod`). **Gotcha:** if `@astrojs/check` is not installed, `astro check` asks interactively to install it and appears to hang in non-interactive shells and CI. Install it explicitly.

### Typing component props

```astro
---
interface Props {
  title: string;
  description?: string;
  type?: "website" | "article";
}
const { title, description = "default", type = "website" } = Astro.props;
---
```

For generic helpers use `HTMLAttributes` types:

```astro
---
import type { HTMLAttributes } from "astro/types";
interface Props extends HTMLAttributes<"a"> { variant?: "primary" | "ghost" }
const { variant = "primary", ...rest } = Astro.props;
---
<a {...rest} class:list={["btn", variant]}><slot /></a>
```

`astro/types` also exports `ComponentProps`, `Polymorphic` helpers and more; check `node_modules/astro/types` in your version.

### Typing endpoints and middleware

```ts
import type { APIRoute, APIContext } from "astro";
export const GET: APIRoute = ({ params, locals, cookies, url }) => Response.json({ ok: true });
```

`App.Locals` is extended through a declaration (next section).

---

## 7. Environment Variables and Type Safety

### Two systems

| System | Use when | Typing |
|---|---|---|
| `import.meta.env.X` | Quick access. Variables need the `PUBLIC_` prefix to reach client code | Declare in `ImportMetaEnv` (manual) |
| `astro:env` with `env.schema` | You want validation and a clear public/secret split | Generated automatically |

### `astro:env` (recommended)

```js
// astro.config.mjs
import { defineConfig, envField } from "astro/config";

export default defineConfig({
  env: {
    schema: {
      API_URL: envField.string({ context: "client", access: "public", optional: true }),
      PORT: envField.number({ context: "server", access: "public", default: 4321 }),
      API_SECRET: envField.string({ context: "server", access: "secret" }),
      SITE_NAME: envField.string({ context: "client", access: "public", default: "Surya Notes" }),
      ENABLE_BETA: envField.boolean({ context: "server", access: "public", default: false }),
      ENV_NAME: envField.enum({ context: "server", access: "public", values: ["dev", "prod"], default: "dev" }),
    },
    validateSecrets: true,
  },
});
```

```astro
---
import { SITE_NAME } from "astro:env/client";
import { API_SECRET, PORT } from "astro:env/server";
import { getSecret } from "astro:env/server";
---
```

| `context` | `access` | Where it can be imported | Source |
|---|---|---|---|
| `client` | `public` | Anywhere (inlined into client bundles) | Build time |
| `server` | `public` | Server code only | Build time |
| `server` | `secret` | Server code only, read at **runtime** | Process environment |

`client` + `secret` is invalid: a secret must never reach the browser. `validateSecrets: true` also validates secrets at build time (otherwise they are only checked when used).

The capstone's `ADMIN_PASSWORD` (server secret with a default) and `SITE_NAME` (client public with default) are used in `src/actions/index.ts` and in the layouts; the build output contained "Surya Notes" in the page titles (`<title>Hello Astro | Surya Notes</title>`), proving that the public variable was inlined.

Why use it:

- Missing or invalid variables fail early with a readable error.
- Types are generated (`astro:env/server` exports are typed `string`, `number`, `boolean`).
- Secrets cannot be imported in client code (the build errors).

### `.env` files

Astro uses Vite's loading order: `.env`, `.env.local`, `.env.[mode]`, `.env.[mode].local` (mode is `development` for dev, `production` for build). Never commit `.env.local` or secrets.

### Runtime vs build time

Public values and `import.meta.env.X` values are **frozen at build** time. Secrets from `astro:env/server` are read from the running process, so one Docker image can run in many environments. For a Docker deployment, pass secrets with `-e` or compose `environment:` (see note 17).

---

## 8. Ambient Types and env.d.ts

In Astro 7 the starter template has **no** `src/env.d.ts`: types come from `.astro/types.d.ts`, which `tsconfig.json` includes. (Older templates had `/// <reference types="astro/client" />` in `src/env.d.ts`; it still works and you can keep it.)

You create `src/env.d.ts` only to add your own ambient declarations. The capstone adds a typed `locals` shape:

```ts
// src/env.d.ts
declare namespace App {
  interface Locals {
    user?: { name: string };
  }
}
```

After this, `Astro.locals.user` is typed in pages, endpoints and middleware (`context.locals.user = { name: "admin" }` compiles). Restart the TS server after adding the file.

Other common ambient additions:

```ts
// Typing import.meta.env for variables you read directly
interface ImportMetaEnv {
  readonly PUBLIC_API_URL: string;
}
interface ImportMeta {
  readonly env: ImportMetaEnv;
}

// Non-code assets
declare module "*.glsl" {
  const src: string;
  export default src;
}

// A virtual module from your own integration (see section 11, injectTypes)
declare module "virtual:stamp" {
  export const label: string;
}
```

Rules of thumb:

- `.d.ts` files with top-level `import`/`export` become modules; use `declare global { ... }` to augment globals from them.
- The file must be inside the `include` globs of `tsconfig.json`.
- If an augmentation does not take effect, run `npx astro sync`.

---

## 9. Using Integrations and astro add

An **integration** adds capabilities: a UI framework renderer, an adapter, Markdown/MDX support, sitemap, analytics scripts, new routes, dev tools. You list them in `integrations`; order matters only when integrations depend on each other.

### `astro add`

```bash
npx astro add react          # installs @astrojs/react + react, react-dom, @types; edits astro.config.mjs and tsconfig.json
npx astro add sitemap node   # several at once
npx astro add react --yes    # accept all prompts (CI-friendly)
```

It does three things: installs the packages with your package manager, adds the import and the call to `astro.config.mjs`, and patches `tsconfig.json` if the integration needs it (JSX settings). `astro add` was **not run** in these notes (it would modify a project and download packages); the same result was produced by hand (`npm i` plus editing the config), which is also how you manage them in production.

### Manual install

```bash
npm i @astrojs/react react react-dom
npm i -D @types/react @types/react-dom
```

```js
import react from "@astrojs/react";
export default defineConfig({ integrations: [react()] });
```

### Passing options

```js
integrations: [
  react({ include: ["**/react/*"] }),
  sitemap({ filter: (page) => !page.includes("/admin") }),
  mdx({ optimize: true }),
]
```

### Conditional integrations

```js
integrations: [
  react(),
  process.env.ANALYZE ? visualizer() : null,
].filter(Boolean),
```

Astro flattens nested arrays and ignores falsy values, so `[cond && plugin()]` also works.

### Upgrading integrations

Keep `astro` and its official integrations in step. Each integration's `peerDependencies` declare the supported Astro range. For example on npm today `@astrojs/cloudflare@15.0.0` requires `astro@^7.5.0`, `@astrojs/mdx@8.2.0` requires `^7.5.0`, and `@astrojs/tailwind@6.0.2` only lists Astro 3 to 5 (outdated, see below). Use `npx @astrojs/upgrade` to bump Astro and the official integrations together (the tool is at 0.8.1; not run in these notes).

---

## 10. The Official Integration Landscape

Versions below were read from npm on the day of writing. "Peer" is the `peerDependencies.astro` range when published.

| Category | Package | Version | Peer Astro | Notes |
|---|---|---|---|---|
| UI frameworks | `@astrojs/react` | 7.1.0 | verified installed | `client:*` islands |
| | `@astrojs/preact` | 6.1.7 | n/a | Small runtime, `compat` option |
| | `@astrojs/vue` | 7.1.7 | `^7.0.0` | |
| | `@astrojs/svelte` | 9.1.7 | `^7.0.0` | |
| | `@astrojs/solid-js` | 8.0.1 | n/a | |
| | `@astrojs/alpinejs` | 1.0.0 | n/a | Sprinkles of Alpine |
| Content | `@astrojs/mdx` | 8.2.0 | `^7.5.0` | JSX in Markdown |
| | `@astrojs/markdoc` | 2.1.7 | `^7.4.0` | Markdoc |
| | `@astrojs/markdown-remark` | 7.4.0 | n/a | remark/rehype pipeline (`unified()`) |
| | `@astrojs/markdown-satteri` | 0.5.0 | n/a | The native default Markdown processor in 7.x (installed with Astro) |
| SEO | `@astrojs/sitemap` | 3.7.8 | verified | Sitemaps |
| | `@astrojs/rss` | 4.0.20 | verified (it is a library) | RSS |
| Performance | `@astrojs/partytown` | 2.1.9 | n/a | Third-party scripts in a worker |
| Data | `@astrojs/db` | 0.21.3 | n/a | Astro DB (libSQL based) |
| Adapters | `@astrojs/node` | 11.2.1 | verified | Self-hosted |
| | `@astrojs/vercel` | 12.0.2 | `^7.0.0` | |
| | `@astrojs/netlify` | 8.2.15 | `^7.0.0` | |
| | `@astrojs/cloudflare` | 15.0.0 | `^7.5.0` | |
| Tooling | `@astrojs/check` | 0.9.12 | n/a | `astro check` |
| | `@astrojs/language-server` | 2.17.4 | n/a | Editor support |
| | `@astrojs/upgrade` | 0.8.1 | n/a | Upgrade helper |

Deprecated or replaced:

| Old | Use now |
|---|---|
| `@astrojs/tailwind` | `@tailwindcss/vite` (4.3.5 on npm) added in `vite.plugins` |
| `@astrojs/image` | Built-in `astro:assets` (since Astro 3) |
| `@astrojs/lit`, various old integrations | Check each package's repository status before adopting |
| `output: "hybrid"` | `output: "static"` with `prerender = false` |

Community integrations (search "astro-integration" on npm): `astro-icon`, `astro-seo`, `astro-compress`, `astro-embed`. Always check the date of the last release and the declared Astro peer range before adding one. An unmaintained integration is the most common reason an upgrade stalls.

Tailwind via Vite plugin:

```js
import tailwindcss from "@tailwindcss/vite";
export default defineConfig({ vite: { plugins: [tailwindcss()] } });
```

```css
/* src/styles/global.css */
@import "tailwindcss";
```

(Not run in these notes.)

---

## 11. Writing a Custom Integration

An integration is a function that returns an object `{ name, hooks }`. Each hook is an async-friendly function with a documented argument.

### A complete, verified example

This integration provides a **virtual module**, injects a client script, registers middleware and adds types. It was built and run in a scratch project.

```js
// plugins/stamp.mjs
/** @returns {import("astro").AstroIntegration} */
export default function stamp(options = { label: "build" }) {
  const virtualId = "virtual:stamp";
  const resolvedId = "\0" + virtualId;
  return {
    name: "stamp",
    hooks: {
      "astro:config:setup": ({ command, logger, injectScript, addMiddleware, updateConfig }) => {
        logger.info(`setup command=${command}`);
        updateConfig({
          vite: {
            plugins: [{
              name: "vite-plugin-stamp",
              resolveId(id) { if (id === virtualId) return resolvedId; },
              load(id) {
                if (id === resolvedId) {
                  return `export const label = ${JSON.stringify(options.label)}; export const builtAt = ${JSON.stringify("fixed-time")};`;
                }
              },
            }],
          },
        });
        injectScript("page", `console.log("stamp: page script injected");`);
        addMiddleware({ entrypoint: new URL("./stamp-middleware.mjs", import.meta.url), order: "pre" });
      },
      "astro:config:done": ({ injectTypes, logger }) => {
        injectTypes({
          filename: "stamp.d.ts",
          content: `declare module "virtual:stamp" { export const label: string; export const builtAt: string; }`,
        });
        logger.info("injected types");
      },
      "astro:build:done": ({ logger, pages }) => logger.info(`done: ${pages.length} pages`),
    },
  };
}
```

```js
// plugins/stamp-middleware.mjs
import { defineMiddleware } from "astro:middleware";
export const onRequest = defineMiddleware(async (_ctx, next) => next());
```

```js
// astro.config.mjs
import { defineConfig } from "astro/config";
import stamp from "./plugins/stamp.mjs";
export default defineConfig({ integrations: [stamp({ label: "lab" })] });
```

```astro
---
import { label, builtAt } from "virtual:stamp";
---
<html><body><p id="s">{label} / {builtAt}</p></body></html>
```

Real build output:

```text
17:45:12 [stamp] setup command=build
17:45:12 [stamp] injected types
17:45:12 [build] ✓ Completed in 297ms.
17:45:12 [stamp] done: 1 pages
17:45:12 [build] Complete!
```

and the page:

```html
<!DOCTYPE html><html><script type="module" src="/_astro/page.DmsoZCOh.js"></script><body><h1>Hello, Astro!</h1><p id="s">lab / fixed-time</p></body></html>
```

Observations:

- `injectScript("page", ...)` produced a bundled module script (`page.*.js`) added to every page.
- `injectTypes` wrote `.astro/integrations/stamp/stamp.d.ts`, which the editor sees through `.astro/types.d.ts`.
- `logger` prefixes messages with the integration name: always use it instead of `console.log`.
- The earlier example integration in the same scratch project that used `injectRoute({ pattern: "/_hello", entrypoint })` made `dist/_hello` containing `hello from an injected route`.

### Packaging an integration

1. Put it in its own package with `"exports"` pointing at the integration file.
2. Declare `astro` as a **peer dependency** with a range (`"astro": "^7.0.0"`), and add `astro-integration` to `keywords` so it can be found.
3. Keep runtime files (middleware, routes, scripts) as separate files referenced by `new URL(..., import.meta.url)`.
4. For types, use `injectTypes` rather than asking users to edit `env.d.ts`.
5. Add integration options validation (Zod from `astro/zod`) and clear error messages.

Astro also ships a toolkit for integration authors: `astro-integration-kit` (community) has helpers such as `addVirtualImports`; not used here.

---

## 12. The Integration Hooks Reference

The hook names below were read from `AstroIntegration['hooks']` in the installed package types.

| Hook | When | Typical use |
|---|---|---|
| `astro:config:setup` | Before config is finalized (dev, build, sync) | `updateConfig`, `injectRoute`, `injectScript`, `addMiddleware`, `addRenderer`, `addClientDirective`, `addDevToolbarApp`, `addWatchFile`, `createCodegenDir` |
| `astro:config:done` | Config final | `setAdapter`, `injectTypes`, read the final `config` |
| `astro:server:setup` | Dev server created | Add Vite dev middleware, `toolbar` communication |
| `astro:server:start` | Dev server listening | Log the address |
| `astro:server:done` | Dev server closed | Cleanup |
| `astro:build:start` | Build starts | Prepare |
| `astro:build:setup` | Vite build config per target | Edit the Vite build config |
| `astro:build:ssr` | Server build finished | Manifest and entry points (adapters) |
| `astro:build:generated` | Static pages generated | Post-process generated files |
| `astro:build:done` | Everything written | Sitemaps, indexing, deploy tasks, search index |
| `astro:route:setup` | For each route when resolving | Per-route flags (for example set `prerender`) |
| `astro:routes:resolved` | All routes known | Read the route list |
| `astro:collections:resolved` | Content collections known | Inspect collections |

### The `astro:config:setup` toolbox (verified in the type declarations)

`config`, `command` (`"dev" | "build" | "preview" | "sync"`), `isRestart`, `updateConfig`, `addRenderer`, `addWatchFile`, `injectScript`, `injectRoute`, `addClientDirective`, `addDevToolbarApp`, `addMiddleware`, `createCodegenDir`, `logger`. (`setAdapter` and `injectTypes` live in `astro:config:done`.)

Injected script stages for `injectScript(stage, code)`:

| Stage | Runs |
|---|---|
| `"head-inline"` | Inline in `<head>`, not bundled |
| `"before-hydration"` | Before any island hydrates (polyfills) |
| `"page"` | Bundled module on every page (verified above) |
| `"page-ssr"` | In the frontmatter of every page on the server |

### Custom client directive

```js
addClientDirective({ name: "click", entrypoint: "./client-click-directive.js" });
```

```js
// client-click-directive.js
export default (load, opts, el) => {
  addEventListener("click", async () => { const hydrate = await load(); await hydrate(); }, { once: true });
};
```

Then `<Counter client:click />`. Add a type declaration so TypeScript accepts the attribute (the installed types expose `Astro.ClientDirectives` for this):

```ts
declare namespace Astro {
  interface ClientDirectives {
    "client:click"?: boolean;
  }
}
```

(Not run in these notes.)

### `astro:route:setup`

```js
"astro:route:setup": ({ route }) => {
  if (route.component.endsWith(".astro") && route.component.includes("/blog/")) {
    route.prerender = true;
  }
},
```

Useful to force rendering modes by convention. Check the argument shape in your version before shipping.

---

## 13. Dev Toolbar Apps

The dev toolbar is the floating bar in `astro dev`. Integrations can add apps with `addDevToolbarApp` and `defineToolbarApp` from `astro/toolbar` (exported in the installed package; the function signature `defineToolbarApp(app: DevToolbarApp)` was confirmed in `dist/toolbar/index.d.ts`).

```js
// integration
"astro:config:setup": ({ addDevToolbarApp }) => {
  addDevToolbarApp({
    id: "my-app",
    name: "My App",
    icon: "<svg viewBox='0 0 16 16' fill='currentColor'><circle cx='8' cy='8' r='6'/></svg>",
    entrypoint: new URL("./toolbar-app.js", import.meta.url),
  });
},
```

```js
// toolbar-app.js
import { defineToolbarApp } from "astro/toolbar";

export default defineToolbarApp({
  init(canvas, app, server) {
    const win = document.createElement("astro-dev-toolbar-window");
    win.innerHTML = "<p>Hello from my toolbar app</p>";
    canvas.append(win);

    app.onToggled(({ state }) => console.log("toggled", state));
    // Talk to the dev server (see astro:server:setup in the integration)
    server.send("my-app:ping", { at: Date.now() });
  },
});
```

The toolbar API (windows, buttons, badges, `astro-dev-toolbar-*` web components) is documented in the Astro docs; it was **not exercised** in these notes beyond confirming the export exists.

Configuration:

```js
devToolbar: { enabled: true, placement: "bottom-center" },
```

Disable it with `astro preferences disable devToolbar` for yourself (a CLI preference), or `devToolbar.enabled: false` for the project. The toolbar is dev-only and never part of a production build.

Built-in apps: Audit (accessibility and performance hints on the page), Islands inspector, Settings, and a menu entry for docs.

---

## 14. Markdown Configuration

Astro 7 renders `.md` files with **Sätteri**, a native Markdown pipeline, by default (`@astrojs/markdown-satteri@0.5.0` is installed with Astro; `markdown.processor` is documented `@version 6.4.0`). The code block in the capstone post rendered as:

```html
<pre class="astro-code github-dark" style="background-color:#24292e;color:#e1e4e8; overflow-x: auto;" tabindex="0" data-language="js">
```

so syntax highlighting is still **Shiki** with the `github-dark` theme by default.

### Options

```js
export default defineConfig({
  markdown: {
    syntaxHighlight: "shiki",          // "shiki" | "prism" | false  (or an object with `type` and `excludeLangs`)
    shikiConfig: {
      themes: { light: "github-light", dark: "github-dark" },
      wrap: true,
    },
    gfm: true,
    smartypants: true,
    remarkRehype: { footnoteLabel: "Footnotes" },
  },
});
```

| Option | Purpose |
|---|---|
| `shikiConfig` | Themes (`theme` or dual `themes`), `langs`, `langAlias`, `wrap`, transformers |
| `syntaxHighlight` | `"shiki"` (default, `{ type: 'shiki', excludeLangs: ['math'] }`), `"prism"` or `false`. **Prism is required for strict CSP** (Shiki uses inline styles) |
| `gfm`, `smartypants` | GitHub-flavored Markdown (tables, task lists), typographic quotes |
| `remarkPlugins`, `rehypePlugins` | **Deprecated** in the installed types ("pass plugins to the configured `markdown.processor`"). Use `unified({ remarkPlugins })` (see below) |
| `remarkRehype` | Options passed to remark-rehype, such as translated footnote labels |
| `processor` | Choose the pipeline: `satteri()` (default) or `unified()` |

### Choosing a processor

```js
// Keep the remark/rehype pipeline and its plugin ecosystem
import { unified } from "@astrojs/markdown-remark";
import remarkToc from "remark-toc";

export default defineConfig({
  markdown: { processor: unified({ remarkPlugins: [remarkToc] }) },
});
```

```js
// Configure the native default
import { satteri } from "@astrojs/markdown-satteri";
export default defineConfig({
  markdown: { processor: satteri({ features: { gfm: false } }) },
});
```

(Both snippets follow the documentation embedded in the installed types; the unified path was not run.) If you rely on existing remark/rehype plugins (`remark-toc`, `rehype-slug`, `rehype-autolink-headings`), switch to `unified()` and install `@astrojs/markdown-remark`. The top-level `markdown.remarkPlugins` and `markdown.rehypePlugins` keys still exist but carry a `@deprecated` tag in `astro@7.5.2` and will be removed in a future major version.

### Frontmatter plugins

A remark plugin can add data to frontmatter (for example reading time) through `file.data.astro.frontmatter`. See the advanced note.

### MDX

`@astrojs/mdx` shares the Markdown options (they are inherited) and adds JSX components in content. Install and add `mdx()` to `integrations` when you need components inside posts.

---

## 15. Build Options

```js
export default defineConfig({
  build: {
    format: "directory",          // "file" | "directory" | "preserve"
    client: "./dist/client/",     // output for client assets in server builds
    server: "./dist/server/",     // output for the server bundle
    assets: "_astro",             // folder for hashed assets
    assetsPrefix: "https://cdn.example.com", // serve assets from a CDN
    serverEntry: "entry.mjs",
    redirects: true,
    inlineStylesheets: "auto",    // "always" | "auto" | "never"
    concurrency: 1,               // pages rendered in parallel
  },
});
```

| Option | Notes |
|---|---|
| `format` | `"directory"` (default) writes `about/index.html`; `"file"` writes `about.html` |
| `client`, `server` | Used by adapters; the Node build produced `dist/client` and `dist/server/entry.mjs` |
| `assets` | Changing it changes the immutable-cache path. The Node adapter marks `/<assets>/*` immutable |
| `assetsPrefix` | A string or a map by file extension; remember CORS for fonts on another domain |
| `inlineStylesheets` | Real experiment: `auto` and `always` inlined a tiny stylesheet (254-byte HTML), `never` produced `_astro/index.BkcuV1Gg.css` plus a `<link>` |
| `concurrency` | Higher is faster but uses more memory |

### What the Node build produced

```text
dist/client/404.html
dist/client/blog/hello-astro/index.html
dist/client/rss.xml
dist/client/sitemap-0.xml
dist/client/sitemap-index.xml
dist/client/_astro/*.js
dist/server/entry.mjs
dist/server/chunks/*.mjs
```

Prerendered pages and assets live in `dist/client`; server code in `dist/server`. You deploy **both** directories (plus `node_modules` for non-bundled dependencies).

### Output logs worth reading

```text
[build] output: "static"
[build] mode: "server"
[build] adapter: @astrojs/node
 prerendering static routes
  ├─ /blog/hello-astro/index.html (+3ms)
```

`output: "static"` is the default for pages; `mode: "server"` says the adapter produced a server entry.

### Environment-aware build

`process.env.NODE_ENV` is `production` during `astro build`. For environment-specific `site` values in CI, use `--site` on the CLI:

```bash
astro build --site https://staging.example.com
```

---

## 16. Experimental Flags and Caution

The installed `astro@7.5.2` types list these `experimental` keys:

| Flag | What it is |
|---|---|
| `clientPrerender` | Prerender links in the browser using the Speculation Rules API |
| `contentIntellisense` | Editor support for content collections |
| `chromeDevtoolsWorkspace` | Workspace folders support in Chrome DevTools |
| `svgOptimizer` | Optimize SVGs used as components |
| `collectionStorage`, `collectionMetadata`, `collectionStorageDrivers` | Data store chunking, metadata and storage drivers for the content layer |
| `incrementalBuild` | Rebuild only changed static pages |
| `redirectPage` | Customization of generated redirect pages |
| `parallelPrerender` | Render static pages across workers (`{ workers: 4 }`) |

(The list changes every few minor releases. Flags are promoted to stable, renamed or removed; read the `experimental` section of `config.d.ts` of your version.)

Guidelines:

1. **Experimental means "may break in a minor or patch release"**. Do not enable flags in a production site without pinning `astro` to an exact version (`"astro": "7.5.2"`, no caret).
2. Enable one flag at a time, add a test or a build comparison, and read the changelog before each upgrade.
3. Wrap usage so you can remove it easily. Track which flags you use in the README.
4. When a flag becomes stable, delete the `experimental` key; Astro warns about flags that no longer exist or are now default.
5. `legacy` flags are the opposite: temporary compatibility switches for upgrades. `legacy.collectionsBackwardsCompat` (documented `@version 6.0.0`) keeps v4-style collections working; plan to remove it.

The container API is also still exported under an `experimental_` name (`experimental_AstroContainer`), a good reminder that even useful stable-in-practice APIs can carry the label.

---

## 17. Configuration Patterns and Common Mistakes

### Pattern: shared config with environment overrides

```js
// astro.config.mjs
import { defineConfig } from "astro/config";

const site = process.env.SITE_URL ?? "http://localhost:4321";

export default defineConfig({
  site,
  integrations: [],
  vite: { define: { __APP_VERSION__: JSON.stringify(process.env.npm_package_version) } },
});
```

`vite.define` replaces global constants at build time; declare `declare const __APP_VERSION__: string;` in `env.d.ts`.

### Pattern: monorepo shared preset

Export a function from a package and compose:

```js
import { baseConfig } from "@acme/astro-config";
export default defineConfig({ ...baseConfig, site: "https://docs.acme.com" });
```

Deep-merge nested objects yourself or with `mergeConfig` from `vite` for the `vite` key.

### Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| `site` missing | Sitemap integration skipped, RSS errors, bad canonicals | Set `site` |
| Changing `base` without updating links | 404s for CSS/JS/links | Use `import.meta.env.BASE_URL` |
| Using browser APIs in the config | `window is not defined` at startup | Config runs in Node |
| `astro check` without `@astrojs/check` installed | Hangs waiting for an install prompt | Install the dev dependencies |
| Relying on `process.env` for client values | Undefined in browser | Use `PUBLIC_` variables or `astro:env` `client` + `public` |
| Putting a secret in a `client` field | Build error (good) | Use `server` + `secret` |
| Forgetting that `astro:env` secrets are runtime, public are build time | Wrong values in Docker image | Pass secrets at `docker run` time |
| Stale peer ranges | `npm install` peer conflicts | Upgrade integrations together |
| Enabling several experimental flags at once | Impossible to debug | One at a time, pin Astro |
| Editing `.astro/` by hand | Lost on next sync | Add types with `env.d.ts` or `injectTypes` |
| Running Astro 7 on Node 22.22.x | CLI exits with "not supported" | Node `>=22.23.4` |

---

## Quick Cheat Sheet

| Task | Snippet |
|---|---|
| Typed config | `export default defineConfig({ ... })` |
| Public URL | `site: "https://example.com"` |
| Sub-path hosting | `base: "/repo"` and `import.meta.env.BASE_URL` |
| URL style | `trailingSlash: "always"`, `build.format: "directory"` |
| Redirects | `redirects: { "/old": "/new" }` |
| On-demand rendering | `adapter: node({ mode: "standalone" })` + `export const prerender = false` |
| Vite plugin | `vite: { plugins: [plugin()] }` |
| Path alias | tsconfig `paths` (no Vite config needed) |
| Strict TS | `"extends": "astro/tsconfigs/strict"` (or `strictest`) |
| Type check | `npm i -D @astrojs/check typescript` then `npx astro check` |
| Regenerate types | `npx astro sync` |
| Typed env | `env: { schema: { X: envField.string({ context: "server", access: "secret" }) } }` |
| Read env | `import { X } from "astro:env/server"` |
| Typed locals | `declare namespace App { interface Locals { user?: User } }` in `src/env.d.ts` |
| Add integration | `npx astro add react` or `npm i` + edit config |
| Upgrade together | `npx @astrojs/upgrade` |
| Custom integration | `{ name, hooks: { "astro:config:setup"() {}, "astro:build:done"() {} } }` |
| Virtual module | `updateConfig({ vite: { plugins: [{ name, resolveId, load }] } })` |
| Inject types | `injectTypes({ filename, content })` in `astro:config:done` |
| Toolbar app | `addDevToolbarApp({ id, name, icon, entrypoint })` + `defineToolbarApp` |
| Markdown | `markdown: { shikiConfig, syntaxHighlight, processor }` |
| Build | `build: { format, inlineStylesheets, assetsPrefix, concurrency }` |
| CSP | `security: { csp: { algorithm: "SHA-256", directives: [...] } }` |
| Diagnose setup | `npx astro info` |

---

## Practice Questions

**Q1. Why can't you read `.env` values with `process.env` at the top of `astro.config.mjs`, and what do you use instead?**

<details><summary>Answer</summary>

Astro (Vite) loads `.env` files into `import.meta.env` for your source code, but the config file runs before that in plain Node, so `process.env` only contains real environment variables. Use `loadEnv(mode, process.cwd(), "")` from `vite` to read `.env` files inside the config, or the typed `env.schema` with `astro:env` for application code.

</details>

**Q2. What is the difference between `astro:env` fields with `context: "client", access: "public"`, `context: "server", access: "public"` and `context: "server", access: "secret"`?**

<details><summary>Answer</summary>

Client public values can be imported anywhere and are inlined into browser bundles at build time. Server public values are available only in server code and are fixed at build time. Server secrets are available only in server code and are read at runtime from the process environment, so one build can run with different secrets. `client` plus `secret` is not allowed.

</details>

**Q3. Where do path aliases like `@utils/*` come from in Astro, and what happens if you only add them to `vite.resolve.alias`?**

<details><summary>Answer</summary>

Astro reads `compilerOptions.paths` from `tsconfig.json` (with `baseUrl`) and resolves the aliases in the build; in the scratch test `import { greet } from "@utils/greet"` worked with no Vite alias. If you only add a Vite alias, the build works but TypeScript and the editor do not know the alias, so type checking and completion fail. Keep `paths` in tsconfig, and use `vite.resolve.alias` for non-TS cases.

</details>

**Q4. Which tsconfig presets does Astro provide and when would you pick `strictest`?**

<details><summary>Answer</summary>

`astro/tsconfigs/base`, `strict` (base plus `strict: true`) and `strictest` (strict plus extra checks such as `noUncheckedIndexedAccess`). Choose `strictest` for new projects or libraries where you want maximum safety and can handle the extra errors, `strict` for most apps, and `base` when migrating gradually from JavaScript.

</details>

**Q5. `astro check` seems to hang in CI. What is the likely cause?**

<details><summary>Answer</summary>

`@astrojs/check` and `typescript` are not installed, so the command prompts interactively to install them and waits for input. Add both as devDependencies (`npm i -D @astrojs/check typescript`) so the command runs non-interactively. It then prints `Result (N files): 0 errors ...`.

</details>

**Q6. Name the hooks used in the custom `stamp` integration and what each did.**

<details><summary>Answer</summary>

`astro:config:setup` used `updateConfig` (added a Vite plugin providing the `virtual:stamp` module), `injectScript("page", ...)` (added a bundled script to every page) and `addMiddleware` (registered a middleware entry). `astro:config:done` used `injectTypes` to emit `.astro/integrations/stamp/stamp.d.ts` declaring the virtual module. `astro:build:done` logged the number of generated pages via the integration `logger`.

</details>

**Q7. When must you set `security.allowedDomains`, and what did `checkOrigin` do in the Node server test?**

<details><summary>Answer</summary>

When the app runs behind a reverse proxy or CDN that sets `X-Forwarded-Host`, because Astro ignores that header unless the host matches `allowedDomains`, which breaks computed origins, absolute URLs and origin checks. In the test, the server bound to `127.0.0.1` computed its origin as `http://localhost:4403`; a POST with `Origin: http://127.0.0.1:4403` or `https://example.com` returned `Cross-site POST form submissions are forbidden`, while `Origin: http://localhost:4403` or no `Origin` header succeeded.

</details>

**Q8. Why does enabling CSP trigger a warning about Shiki, and what is the fix?**

<details><summary>Answer</summary>

Shiki emits inline `style` attributes for token colors, which cannot be allowed by a strict `style-src` policy without `unsafe-inline`. Astro warns: "Shiki syntax highlighting uses inline styles that are not compatible with CSP". Use `markdown.syntaxHighlight: "prism"` (CSS classes) or disable syntax highlighting, or relax the style directive deliberately.

</details>

**Q9. What should you check before adding an `experimental` flag or a community integration to a production project?**

<details><summary>Answer</summary>

For experimental flags: that the flag exists in your installed version's types, that you can pin `astro` to an exact version, that you have tests or a build comparison, and that you read the changelog on each upgrade because flags may change or disappear in minor releases. For community integrations: the last release date, the declared `peerDependencies.astro` range (for example `@astrojs/tailwind@6.0.2` only supports Astro 3 to 5), maintenance status and whether a Vite plugin or official replacement exists.

</details>

**Q10. How do you give `Astro.locals.user` a type, and where does the generated `.astro/types.d.ts` come from?**

<details><summary>Answer</summary>

Declare the shape in an ambient file inside the `tsconfig` include globs, such as `src/env.d.ts`: `declare namespace App { interface Locals { user?: { name: string } } }`. `.astro/types.d.ts` is generated by `astro sync` (run automatically by `dev` and `build`), contains the types for content collections, `astro:env`, `astro:actions` and injected integration types, and is included through `tsconfig.json`. It should be git-ignored and never edited by hand.

</details>
