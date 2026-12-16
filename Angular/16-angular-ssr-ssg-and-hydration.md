# Angular SSR, SSG and Hydration

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Rendering Modes Overview](#1-rendering-modes-overview)
2. [Why Server Rendering](#2-why-server-rendering)
3. [Adding SSR to a Project](#3-adding-ssr-to-a-project)
4. [What the Generated Files Do](#4-what-the-generated-files-do)
5. [How a Request Is Rendered](#5-how-a-request-is-rendered)
6. [Route-Level Render Modes](#6-route-level-render-modes)
7. [Prerendering and Parameterized Routes](#7-prerendering-and-parameterized-routes)
8. [Hydration](#8-hydration)
9. [Event Replay](#9-event-replay)
10. [Incremental Hydration](#10-incremental-hydration)
11. [Transfer State and the HTTP Transfer Cache](#11-transfer-state-and-the-http-transfer-cache)
12. [Browser-Only APIs and Platform Checks](#12-browser-only-apis-and-platform-checks)
13. [Request and Response Access](#13-request-and-response-access)
14. [Meta, Title and SEO](#14-meta-title-and-seo)
15. [Common Hydration Errors](#15-common-hydration-errors)
16. [Caching Strategies](#16-caching-strategies)
17. [Deployment Targets](#17-deployment-targets)
18. [Legacy Angular Universal and Older Setups](#18-legacy-angular-universal-and-older-setups)
19. [Common Mistakes and Gotchas](#19-common-mistakes-and-gotchas)
20. [Quick Cheat Sheet](#quick-cheat-sheet)
21. [Practice Questions](#practice-questions)

---

## 1. Rendering Modes Overview

Angular can produce a page's HTML in four ways. They differ in **where** and **when** the HTML is created.

| Mode | Where / when HTML is produced | First paint | SEO | Server needed at runtime |
| --- | --- | --- | --- | --- |
| **CSR** Client-Side Rendering | Browser, after JS downloads and runs | Slow (blank until JS) | Weak without extra work | No (static files) |
| **SSR** Server-Side Rendering | Server, on each request | Fast | Good | Yes (Node or edge runtime) |
| **SSG** Static Site Generation / Prerendering | Build time, saved as `.html` files | Fastest (CDN) | Good | No (static hosting) |
| **Hybrid** | Per route: some SSR, some SSG, some CSR | Mixed | Mixed | Yes if any route is SSR |

```
CSR : browser -> index.html (empty <app-root>) -> JS -> render
SSR : browser -> server renders component tree -> full HTML -> (JS hydrates)
SSG : build renders each route to a file -> CDN serves -> (JS hydrates)
```

Angular's `@angular/ssr` package supports all modes, including per-route selection, using the same application code. The **hydration** step then turns the server-produced DOM into a live application without rebuilding it.

Terminology:

- **Prerender** and **SSG** are used interchangeably.
- **Isomorphic/universal** code is code that runs on both server and browser.
- **Hydration** attaches Angular to existing server-rendered DOM, reusing nodes.

---

## 2. Why Server Rendering

Benefits:

- **Faster first contentful paint / LCP**: the user sees content before JavaScript executes.
- **SEO**: crawlers receive complete HTML (modern crawlers run JS but SSR/SSG is more reliable and faster to index).
- **Social previews**: Open Graph/Twitter cards are read from the raw HTML, which only SSR/SSG can provide per page.
- **Perceived performance on slow devices/networks.**

Costs:

- More complexity: code must be safe on the server (no `window` at top level, careful with global state).
- Server infrastructure and cost for SSR (SSG avoids this).
- Risk of hydration mismatches.
- Cannot personalize prerendered pages without client-side fetching.
- Does not improve runtime interactivity, and Time to Interactive may still depend on JS size.

Rule of thumb:

```
Public, mostly static content (docs, marketing, blog)     -> SSG
Public, frequently changing or per-request content (feeds, product pages with live stock) -> SSR
Authenticated dashboards, internal tools                  -> CSR (SEO not needed)
```

---

## 3. Adding SSR to a Project

### New project

```bash
ng new my-app --ssr
```

The CLI asks about SSR/SSG when you do not pass the flag. (In the v22 `@schematics/angular` the application schema has an `ssr` option and new apps are zoneless by default; I verified the schema options but did not run an interactive scaffold.)

### Existing project

```bash
ng add @angular/ssr
```

This schematic installs `@angular/ssr` (and `express` and types for the Node server), then:

- adds `server.ts` (an Express server),
- adds `src/main.server.ts`, `src/app/app.config.server.ts`, `src/app/app.routes.server.ts`,
- adds `tsconfig.app.json` entries,
- configures `angular.json` for the `@angular/build:application` builder (`server`, `outputMode`, `ssr.entry`, `prerender`),
- adds `provideClientHydration(...)` to `app.config.ts`,
- adds `provideHttpClient(withFetch())` (fetch is required/preferred for SSR).

Relevant `angular.json` options:

```json
"build": {
  "builder": "@angular/build:application",
  "options": {
    "browser": "src/main.ts",
    "server": "src/main.server.ts",
    "outputMode": "server",
    "ssr": { "entry": "src/server.ts" },
    "prerender": true
  }
}
```

| Option | Meaning |
| --- | --- |
| `server` | Entry file that bootstraps the app on the server. |
| `outputMode: "server"` | Output includes a runnable server bundle and handles SSR + prerender per route. |
| `outputMode: "static"` | Output is static files only (all routes prerendered or CSR); deploy to any static host. |
| `ssr.entry` | The server entry (`server.ts`). |
| `prerender` | Enable build-time rendering of routes (`true` or `{ routesFile, discoverRoutes }`). |

Build and run:

```bash
ng build
node dist/my-app/server/server.mjs      # starts the Express server on PORT (default 4000)
```

`ng serve` also renders on the server in dev (Vite dev server with SSR support).

---

## 4. What the Generated Files Do

### `app.config.ts` (shared by browser and server)

```ts
import { ApplicationConfig, provideBrowserGlobalErrorListeners, provideZonelessChangeDetection } from '@angular/core';
import { provideRouter, withComponentInputBinding } from '@angular/router';
import { provideClientHydration, withEventReplay } from '@angular/platform-browser';
import { provideHttpClient, withFetch } from '@angular/common/http';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideZonelessChangeDetection(),
    provideRouter(routes, withComponentInputBinding()),
    provideHttpClient(withFetch()),
    provideClientHydration(withEventReplay()),
  ],
};
```

(The exact set generated varies by CLI version; the CLI in v22 template adds `provideClientHydration()`; adding `withEventReplay()` is an option I describe in section 9.)

### `app.config.server.ts` (server-only extras)

This is the actual v22 template, which I read from the installed `@schematics/angular`:

```ts
import { mergeApplicationConfig, ApplicationConfig } from '@angular/core';
import { provideServerRendering, withRoutes } from '@angular/ssr';
import { appConfig } from './app.config';
import { serverRoutes } from './app.routes.server';

const serverConfig: ApplicationConfig = {
  providers: [provideServerRendering(withRoutes(serverRoutes))],
};

export const config = mergeApplicationConfig(appConfig, serverConfig);
```

### `main.server.ts`

```ts
import { BootstrapContext, bootstrapApplication } from '@angular/platform-browser';
import { App } from './app/app';
import { config } from './app/app.config.server';

const bootstrap = (context: BootstrapContext) => bootstrapApplication(App, config, context);
export default bootstrap;
```

The `BootstrapContext` argument is required: the server bootstraps a fresh app instance per request.

### `app.routes.server.ts`

Decides the render mode per route (section 6). The default template prerenders everything (`path: '**'`, `RenderMode.Prerender`).

### `server.ts` (Node/Express)

Read from the v22 schematic template:

```ts
import {
  AngularNodeAppEngine,
  createNodeRequestHandler,
  isMainModule,
  writeResponseToNodeResponse,
} from '@angular/ssr/node';
import express from 'express';
import { join } from 'node:path';

const browserDistFolder = join(import.meta.dirname, '../browser');
const app = express();
const angularApp = new AngularNodeAppEngine();

// app.get('/api/{*splat}', (req, res) => { /* REST endpoints can live here */ });

app.use(express.static(browserDistFolder, { maxAge: '1y', index: false, redirect: false }));

app.use((req, res, next) => {
  angularApp
    .handle(req)
    .then((response) => (response ? writeResponseToNodeResponse(response, res) : next()))
    .catch(next);
});

if (isMainModule(import.meta.url) || process.env['pm_id']) {
  const port = process.env['PORT'] || 4000;
  app.listen(port, () => console.log(`Server listening on http://localhost:${port}`));
}

export const reqHandler = createNodeRequestHandler(app);
```

Key pieces:

| Piece | Role |
| --- | --- |
| `AngularNodeAppEngine` | Takes a Node request, decides how the matching route is rendered, and returns a web `Response` (or `null` if no route matches). |
| `writeResponseToNodeResponse` | Copies a web `Response` onto the Node `res`. |
| `createNodeRequestHandler` | Wraps the app so the Angular CLI dev server, build prerender and some serverless hosts can call it. **Keep exporting `reqHandler`.** |
| `isMainModule` | Starts listening only when this file is run directly, not when imported by the CLI. |
| `express.static ... maxAge: '1y'` | Hashed assets can be cached for a year. `index: false` so `index.html` is rendered by Angular, not served raw. |

There is also `AngularAppEngine` (`@angular/ssr`) that works on web-standard `Request`/`Response`, suited for edge runtimes (Cloudflare, Deno, fetch-based servers), and `createRequestHandler` for those.

---

## 5. How a Request Is Rendered

```
Browser GET /products/42
   |
   v
Server entry (Express / edge)  -> AngularNodeAppEngine.handle(req)
   |
   v
Match route in serverRoutes (path /products/:id)  -> renderMode?
   |           |                 |
 Server      Prerender          Client
   |           |                 |
render now   serve prebuilt      serve index.html shell (CSR)
   |         HTML file
   v
bootstrapApplication(App, serverConfig)  -> router navigates to /products/42
   |
   v
wait until app is stable (HTTP done, router done, PendingTasks done)
   |
   v
serialize DOM + embedded TransferState script + hydration annotations -> Response
   |
   v
Browser shows HTML -> loads JS -> hydrates -> app is interactive
```

Details:

- The server uses a DOM implementation (Domino) to run components without a real browser. Many APIs (`window`, `localStorage`, layout measurement) do not exist there.
- The renderer waits for **stability**: outstanding HTTP requests, router navigation, and tasks registered through `PendingTasks`. If something never completes (an endless `setInterval` in the zone, a never-finishing Observable awaited by the app), the response hangs. Put such code in browser-only hooks (`afterNextRender`) or outside the zone.
- Each request gets a **fresh application instance**, so root-level singleton services are not shared between users. Do not store request-specific data in module-level variables (it leaks between requests).

---

## 6. Route-Level Render Modes

Since Angular 19 you choose a render mode per route in a **server routes** config (`ServerRoute[]`, using `RenderMode`). This is separate from the Angular router config. The verified enum (from the `@angular/ssr` types):

```
RenderMode.Server     -> SSR: render on each request
RenderMode.Client     -> CSR: serve the shell, render in the browser
RenderMode.Prerender  -> SSG: render at build time
```

```ts
// app.routes.server.ts
import { RenderMode, ServerRoute, PrerenderFallback } from '@angular/ssr';

export const serverRoutes: ServerRoute[] = [
  { path: '', renderMode: RenderMode.Prerender },                      // home: static
  { path: 'about', renderMode: RenderMode.Prerender },
  { path: 'blog/:slug', renderMode: RenderMode.Prerender,              // dynamic but known paths
    fallback: PrerenderFallback.Server,
    async getPrerenderParams() {
      const posts = await fetch('https://api.example.com/posts').then(r => r.json());
      return posts.map((p: { slug: string }) => ({ slug: p.slug }));
    },
  },
  { path: 'products/:id', renderMode: RenderMode.Server },             // always SSR
  { path: 'dashboard/**', renderMode: RenderMode.Client },             // private area: CSR
  { path: '**', renderMode: RenderMode.Server },                       // everything else
];
```

Matching rules:

- Entries are matched against the **route path** (the URL path form with `:param` placeholders and `**` wildcards), with the **first match winning**, so order from specific to general, with `'**'` last.
- Optional extras on server routes: `status` (HTTP status code, useful for a 404 page rendered with `status: 404`) and `headers` (custom response headers such as `Cache-Control` for that route).
- `fallback` is only allowed with `getPrerenderParams`; it says what to do for URLs not prerendered: `PrerenderFallback.Server` (SSR them), `PrerenderFallback.Client` (serve the CSR shell), or `PrerenderFallback.None` (404).

```ts
{ path: 'not-found', renderMode: RenderMode.Server, status: 404 },
{ path: 'feed', renderMode: RenderMode.Server, headers: { 'Cache-Control': 'public, max-age=60' } },
```

(`status`/`headers` are in the `ServerRoute` common interface and `PrerenderFallback.None` is documented in the v22 `@angular/ssr` types: no response for paths that are not prerendered.)

### Output mode interplay

- `outputMode: "server"`: required if any route uses `RenderMode.Server`. Prerender routes are emitted as files and served by the server.
- `outputMode: "static"`: only `Prerender` and `Client` routes; the output folder is deployable to any static host. A `Server` route in a static build is an error.

### Legacy: single global mode

Before v19 there was no per-route config: either the whole app was SSR (`CommonEngine` with `server.ts`) or prerendered via `routesFile` (`routes.txt`) with the `prerender` builder. Section 18 explains those.

---

## 7. Prerendering and Parameterized Routes

Prerendering visits routes at build time and writes `index.html` files (for example `dist/app/browser/about/index.html`).

Which routes are prerendered?

1. Routes whose server route is `RenderMode.Prerender` and that have **no parameters** (static paths), discovered from the router config.
2. Parameterized routes **only** if you supply `getPrerenderParams()` returning the concrete values.
3. Extra routes listed in a `routesFile` (one URL per line) when `prerender: { routesFile: 'routes.txt' }`.
4. Links found by crawling when `discoverRoutes` is true (default) for the prerender options.

```ts
{
  path: 'products/:category/:id',
  renderMode: RenderMode.Prerender,
  async getPrerenderParams() {
    const all = await fetch('https://api.example.com/catalog').then(r => r.json());
    return all.map((p: any) => ({ category: p.category, id: String(p.id) })); // values must be strings
  },
}
```

`getPrerenderParams()` runs in the **build** environment (Node), so it may use `inject()` of services (it runs within an injection context) or `fetch`. It returns an array of objects whose keys match the `:param` names.

Gotchas:

- The prerender step runs your app code in Node. Code that touches `window`, relative URLs for `fetch` (no origin at build time) or private APIs will fail. Use absolute URLs or an environment-based base URL.
- A prerendered page is frozen at build time. For data that changes, either rebuild on a schedule/webhook, use SSR, or fetch dynamic parts on the client.
- A page rendered with `RenderMode.Prerender` can still hydrate and fetch fresh data client-side.
- Authentication-protected or user-specific pages should not be prerendered.

---

## 8. Hydration

Without hydration, once the browser loads the JS bundle Angular would **throw away** the server DOM and re-render everything (a visible flicker, and repeated work). **Hydration** reuses the DOM: Angular walks the existing nodes, matches them to the component tree using annotations (`ngh` attributes serialized by the server), attaches listeners and restores state.

Enable it:

```ts
// app.config.ts
import { provideClientHydration } from '@angular/platform-browser';

providers: [provideClientHydration()]
```

Features (second-argument functions):

| Feature | Purpose |
| --- | --- |
| `withEventReplay()` | Capture user events before hydration finishes and replay them. |
| `withHttpTransferCacheOptions({...})` | Configure the HTTP transfer cache (filter, includeHeaders, includePostRequests). |
| `withNoHttpTransferCache()` | Turn that cache off. |
| `withI18nSupport()` | Hydration for i18n blocks (needed if you use `$localize` templates with SSR). |
| `withIncrementalHydration()` | Incremental hydration (see section 10). In v22 it is **deprecated**, because incremental hydration is on by default with `provideClientHydration()`; `withNoIncrementalHydration()` opts out. (I verified this in the v22.3 type definitions.) |

```ts
provideClientHydration(
  withEventReplay(),
  withHttpTransferCacheOptions({ includePostRequests: true }),
);
```

### Requirements for hydration to work

The DOM the browser receives from the server must equal what the client would render:

- The server HTML must **not be altered** between server and client: do not strip comments, whitespace, or let a CDN/minifier rewrite the HTML ("optimize HTML" features can break hydration).
- **Valid HTML structure**: a `<table>` must contain `<tbody>`, no `<div>` inside `<p>`, and so on; browsers auto-correct invalid markup, creating a DOM that differs from what Angular expects.
- **No direct DOM manipulation** (`innerHTML`, `document.createElement`, jQuery) in components. Use Angular templates, `Renderer2` or `afterNextRender` for DOM tweaks.
- Components using DOM manipulation that cannot be fixed can opt out with `ngSkipHydration` (section 15).

### What you get

- No flicker, better LCP stability and Core Web Vitals (less CLS).
- Less client work at startup.
- Foundation for incremental hydration and event replay.

---

## 9. Event Replay

Between the HTML being visible and hydration completing, users might click. Without replay those events are lost. `withEventReplay()` loads a tiny script (the event dispatch library "jsaction") in the HTML that records top-level events on elements; once hydration finishes, Angular replays them into the right handlers.

```ts
provideClientHydration(withEventReplay())
```

Notes:

- It works for the events that Angular templates declare listeners for (click, input, etc.).
- It is part of what incremental hydration builds on. The v22 type doc states that enabling incremental hydration also enables event replay for the whole app.
- The CLI template for SSR has used `withEventReplay()` since v19; check your generated `app.config.ts`.

---

## 10. Incremental Hydration

Incremental hydration lets you **server-render deferred blocks and hydrate them later**, so you ship and run less JavaScript at startup. It builds on `@defer`.

Version notes: developer preview in v19, stable in v20; in v22 it is **enabled by default** with `provideClientHydration()` and `withIncrementalHydration()` is deprecated (verified in v22.3 typings). In older versions you needed `provideClientHydration(withIncrementalHydration())` (v19, v20, v21).

Syntax: add `hydrate` triggers to `@defer`:

```html
<app-hero />

@defer (hydrate on viewport) {
  <app-comments [postId]="id()" />
} @placeholder {
  <div class="skeleton"></div>
}

@defer (hydrate on interaction) {
  <app-share-menu />
}

@defer (hydrate on idle) { <app-recommendations /> }

@defer (hydrate when userLoggedIn()) { <app-account-panel /> }

@defer (hydrate never) { <app-static-legal-text /> }   <!-- never hydrated: pure static HTML -->
```

The server **renders the real content** (not the placeholder). In the browser it stays inert HTML until the trigger fires; then Angular downloads the chunk and hydrates just that block.

Hydrate triggers (verified instructions names `hydrateOnViewport`, `hydrateOnInteraction`, `hydrateOnHover`, `hydrateOnIdle`, `hydrateOnImmediate`, `hydrateOnTimer`, `hydrateWhen`, `hydrateNever` in the runtime exports):

| Trigger | Hydrates when |
| --- | --- |
| `hydrate on idle` | Browser is idle |
| `hydrate on viewport` | Block scrolls into view |
| `hydrate on interaction` | User clicks/keys on it |
| `hydrate on hover` | Hover or focus |
| `hydrate on immediate` | Right after the app loads |
| `hydrate on timer(2s)` | After a delay |
| `hydrate when expr` | Condition true |
| `hydrate never` | Never (static) |

Combine with normal triggers: `@defer (on viewport; hydrate on interaction)`. The normal triggers apply to client-side rendering of the block (when it was not server rendered); `hydrate` triggers apply when it came from the server.

Rules:

- **Parent-first**: hydrating a nested deferred block triggers hydration of its parent blocks first.
- User interaction inside a not-yet-hydrated block is captured by event replay, which triggers hydration and replays the event.
- Not-yet-hydrated blocks cannot rely on `ViewChild` queries or input changes.
- Same hydration constraints as normal hydration (valid DOM, no DOM manipulation).

Benefit: very large pages can be mostly static HTML with only the interactive islands shipping JS.

---

## 11. Transfer State and the HTTP Transfer Cache

Problem: the server fetches `/api/products` to render the page; then the browser app starts and fetches the **same** endpoint again (extra request, flash of loading).

### HTTP transfer cache (automatic)

When hydration is enabled and you use `HttpClient`, Angular caches server-side **GET and HEAD** responses (without auth headers, by default) in the serialized HTML (a `<script id="ng-state" type="application/json">` blob) and the client reuses them instead of repeating requests, until the app becomes stable in the browser.

```ts
provideClientHydration(
  withHttpTransferCacheOptions({
    includePostRequests: true,                       // also cache POST (be careful)
    includeRequestsWithAuthHeaders: false,
    filter: req => !req.url.includes('/api/live'),   // exclude volatile endpoints
    includeHeaders: ['ETag'],                        // headers are stripped by default
  }),
)
```

| Option | Meaning |
| --- | --- |
| `filter` | Return false to skip caching a request. |
| `includeHeaders` | Which response headers to transfer (none by default). |
| `includePostRequests` | POST requests are not cached by default. |
| `includeRequestsWithAuthHeaders` | Requests with `Authorization`/`Proxy-Authorization` are skipped by default. |

Opt a single request out: `this.http.get(url, { transferCache: false })`.

The `fetch` backend (`provideHttpClient(withFetch())`) is the recommended HttpClient backend for SSR.

### TransferState (manual)

For non-HTTP data (computed on the server, e.g. from a database or file in `server.ts` or a service), use `TransferState`:

```ts
import { TransferState, makeStateKey, inject, PLATFORM_ID } from '@angular/core';
import { isPlatformServer } from '@angular/common';

const PRODUCT_KEY = makeStateKey<Product>('product-42');

@Injectable({ providedIn: 'root' })
export class ProductService {
  private state = inject(TransferState);
  private platformId = inject(PLATFORM_ID);

  async get(): Promise<Product> {
    if (this.state.hasKey(PRODUCT_KEY)) {
      const cached = this.state.get(PRODUCT_KEY, null)!;
      this.state.remove(PRODUCT_KEY);        // optional: single use
      return cached;
    }
    const value = await loadProduct();       // runs on server first, then not in browser
    if (isPlatformServer(this.platformId)) this.state.set(PRODUCT_KEY, value);
    return value;
  }
}
```

Keys are strings; values must be JSON serializable (no Dates, Maps or class instances). Anything put in TransferState is visible in the page source: never put secrets in it.

`resource()` and `httpResource()` also take part in the transfer cache in recent versions (the `CACHE_ACTIVE` token is exported by core in v22). I verified the token exists, not the full behaviour for every resource type.

---

## 12. Browser-Only APIs and Platform Checks

On the server there is no `window`, `document` (a Domino-like emulation exists), `localStorage`, `navigator`, layout sizes, `IntersectionObserver`, etc. Code using them at module top level or in a constructor crashes SSR with `ReferenceError: window is not defined`.

### Patterns, from best to worst

**1. Use Angular abstractions**

```ts
import { DOCUMENT } from '@angular/core';          // DOCUMENT is exported from @angular/core in v22 (older: @angular/common)

private doc = inject(DOCUMENT);                    // works on server and browser
this.doc.title = 'Hello';
```

Use `Renderer2` for DOM changes, `Router`/`Location` for URL, `HttpClient` for network, `Title`/`Meta` for head content, `ElementRef` for host element.

**2. Run browser-only code after render**

`afterNextRender` and `afterEveryRender` run only in the browser:

```ts
@Component({ selector: 'app-chart', template: `<canvas #c></canvas>` })
export class ChartComponent {
  canvas = viewChild.required<ElementRef<HTMLCanvasElement>>('c');

  constructor() {
    afterNextRender(() => {
      new ThirdPartyChart(this.canvas().nativeElement);   // safe: browser only
      window.addEventListener('resize', this.onResize);
    });
  }
}
```

**3. Platform checks**

```ts
import { PLATFORM_ID, inject } from '@angular/core';
import { isPlatformBrowser, isPlatformServer } from '@angular/common';

@Injectable({ providedIn: 'root' })
export class StorageService {
  private isBrowser = isPlatformBrowser(inject(PLATFORM_ID));

  get(key: string): string | null {
    return this.isBrowser ? localStorage.getItem(key) : null;
  }
}
```

**4. Abstract with an InjectionToken** for easy testing and server substitution:

```ts
export const LOCAL_STORAGE = new InjectionToken<Storage | null>('LOCAL_STORAGE', {
  providedIn: 'root',
  factory: () => (isPlatformBrowser(inject(PLATFORM_ID)) ? window.localStorage : null),
});
```

**5. Guard libraries**: dynamically import browser-only libraries inside `afterNextRender` (`const { Chart } = await import('chart.js')`), or defer the component with `@defer (on viewport)`, since deferred blocks are not rendered on the server (placeholder is rendered).

### Other behaviours to remember

- Timers: avoid long `setTimeout`/`setInterval` in the zone during SSR, they delay stability.
- `isPlatformBrowser` is not a substitute for fixing mismatches: if the server and browser branches render different DOM, hydration breaks (section 15).
- Layout-dependent code (`offsetHeight`, `matchMedia`) belongs after render.
- A component that must never render on the server (a map) can be marked `ngSkipHydration` and guarded with `isPlatformBrowser` in the template via a signal set in `afterNextRender`.

---

## 13. Request and Response Access

Sometimes code needs the incoming request (cookies, headers, locale) or must set the response (status, headers).

In v22 `@angular/core` exports DI tokens `REQUEST`, `REQUEST_CONTEXT` and `RESPONSE_INIT` (I verified the exports; the docs say `REQUEST` is `null` in the browser, during SSG and in build processes):

```ts
import { REQUEST, RESPONSE_INIT, inject } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class ServerInfo {
  private req = inject(REQUEST, { optional: true });         // web-standard Request | null
  private res = inject(RESPONSE_INIT, { optional: true });   // ResponseInit | null (mutable)

  language() { return this.req?.headers.get('accept-language') ?? 'en'; }
  notFound() { if (this.res) this.res.status = 404; }
}
```

Older code (from memory, v19 era) imported `REQUEST`, `RESPONSE_INIT` and `REQUEST_CONTEXT` from `@angular/ssr/tokens`; check your version's documentation before copying snippets. Cookies set by the server can be read on the client; do not forget that prerendered pages have no request at all.

Alternatively, set status and headers statically in `ServerRoute` (`status`, `headers`).

---

## 14. Meta, Title and SEO

Because the server renders full HTML, use Angular's `Title` and `Meta` services so each route has unique head tags that crawlers and social scrapers see.

```ts
import { Meta, Title } from '@angular/platform-browser';

@Component({ /* ... */ })
export class ProductPage {
  private title = inject(Title);
  private meta = inject(Meta);
  id = input.required<string>();

  constructor() {
    effect(() => {
      const p = this.product();                           // resource / signal
      if (!p) return;
      this.title.setTitle(`${p.name} | My Shop`);
      this.meta.updateTag({ name: 'description', content: p.summary });
      this.meta.updateTag({ property: 'og:title', content: p.name });
      this.meta.updateTag({ property: 'og:image', content: p.imageUrl });
      this.meta.updateTag({ rel: 'canonical', href: `https://shop.example.com/products/${p.id}` } as any);
    });
  }
  product = httpResource<Product>(() => `/api/products/${this.id()}`).value;
}
```

Easier for static values: set the **route title** in the router config:

```ts
{ path: 'about', title: 'About us', component: AboutPage,
  data: { description: 'Who we are' } }
```

with a custom `TitleStrategy` for site-wide suffixes. For meta tags derived from data, set them in a resolver or in the component once the data is known. Notes:

- Canonical `<link>` tags are not covered by `Meta`; use `DOCUMENT` and `Renderer2` to create/update a `<link rel="canonical">` element.
- Structured data (JSON-LD) can be injected as a `<script type="application/ld+json">` element via `DOCUMENT`, with `DomSanitizer`-safe content.
- Provide `sitemap.xml`/`robots.txt` as static assets or SSR endpoints (`server.ts` routes).
- Return proper HTTP status codes (404 for missing pages via the server route `status` or `RESPONSE_INIT`), because soft-404s hurt SEO.
- Meta and title must be set before the app becomes stable; async data should be awaited through `resource`/HttpClient so the renderer waits.

---

## 15. Common Hydration Errors

| Error | Cause | Fix |
| --- | --- | --- |
| `NG0500` HYDRATION_NODE_MISMATCH: expected one node type but found another | Server and client DOM differ in node type | Make rendering deterministic; avoid branching on `isPlatformBrowser` in templates |
| `NG0501` / `NG0502` / `NG0509`: missing siblings or missing node (also "on path") | Missing or extra nodes, often invalid HTML that the browser auto-corrected, or HTML modified by a CDN/proxy | Fix markup (`<tbody>`, no block inside `<p>`), disable HTML rewriting |
| `NG0503` UNSUPPORTED_PROJECTION_DOM_NODES | Content projection where projected nodes cannot be matched during hydration | Restructure the projection or skip hydration for that component |
| `NG0504` INVALID_SKIP_HYDRATION_HOST | `ngSkipHydration` placed on something that is not a component host | Put it on a component host element |
| `NG0505` MISSING_HYDRATION_ANNOTATIONS | The server response has no hydration annotations (server did not run hydration, or HTML was altered) | Make sure the server uses the same app config with hydration, and nothing strips the annotations |
| `NG0506` HYDRATION_STABLE_TIMEDOUT | The app did not become stable in time (pending timers/macrotasks in the zone) | Move timers to `runOutsideAngular`/`afterNextRender`, or use zoneless with `PendingTasks` |
| `NG0507` MISSING_SSR_CONTENT_INTEGRITY_MARKER | The HTML lost the SSR integrity marker (comment) because a CDN/minifier/proxy rewrote it | Disable HTML rewriting/comment stripping |
| `NG0508` MISCONFIGURED_INCREMENTAL_HYDRATION | Incremental hydration (`hydrate` triggers) used without it being enabled/with unsupported setup | Enable hydration correctly (default on in v22; earlier `withIncrementalHydration()`) |
| `ExpressionChanged...` during hydration | Differences in state between server and client | Make server/client state the same; use TransferState |

The code names above were read from the v22.3 `RuntimeErrorCode` enum in `@angular/core`; the one-line explanations are mine, so confirm details in the Angular error reference (angular.dev/errors) for your version.

### Typical mismatch examples

```ts
// BAD: different output on server and browser
template: `
  @if (isBrowser) { <app-map /> } @else { <p>Loading...</p> }
`
// the server renders <p>, the client tries to render <app-map> in the same place
```

```ts
// BAD: random/time-based content
template: `<p>{{ now }}</p>`; now = new Date().toISOString();   // differs on client
```

Fix with TransferState, signals set in `afterNextRender`, or render the browser-only part with a `@defer (on immediate)` block / `afterNextRender`-driven signal flag so that **initial** render is identical:

```ts
isBrowser = signal(false);
constructor() { afterNextRender(() => this.isBrowser.set(true)); }
// template: @if (isBrowser()) { <app-map /> }   // first render identical on both sides
```

### ngSkipHydration

```html
<app-legacy-widget ngSkipHydration />
```

```ts
@Component({ selector: 'app-legacy-widget', host: { ngSkipHydration: 'true' }, /* ... */ })
```

Angular skips hydrating that component and its children: the server DOM is destroyed and re-created for that subtree. It must be applied on a **component host element**. Use it for code that manipulates the DOM directly and cannot be fixed. It costs performance for that subtree and cannot be used on the root component without losing hydration for the whole app.

### Debugging

Dev mode logs hydration statistics ("Angular hydrated N components...") in the browser console and error messages with a DOM path hint. DevTools' Angular tab shows hydration status overlays (hydrated or skipped components) in recent versions.

---

## 16. Caching Strategies

SSR is CPU work per request. Caching avoids repeating it.

| Layer | Technique |
| --- | --- |
| **Static assets** | `express.static(..., { maxAge: '1y' })` for hashed files (set in the generated `server.ts`). |
| **Prerendered pages** | Served as files; cache at CDN, invalidate on deploy. |
| **SSR HTML** | `Cache-Control` set per route via `ServerRoute.headers` (`public, s-maxage=60, stale-while-revalidate=300` for a CDN) or in `server.ts`. |
| **In-memory page cache** | A small LRU cache keyed by URL in the server, only for responses that are not user-specific. |
| **API data** | HTTP transfer cache avoids duplicate client requests; server-side caching with an interceptor or the API layer. |
| **CDN** | Cache public SSR output; `Vary` on headers that change output (cookie, accept-language). |

Rules:

- Never cache responses that depend on cookies/authorization at a shared CDN without `Vary`/private cache control.
- Prerender (SSG) plus rebuild-on-change often beats SSR for content that changes rarely (ISR is not built in to Angular; it is approximated by scheduled rebuilds or CDN `stale-while-revalidate`).
- Set `Cache-Control: no-cache` for `index.html` on CSR routes and `max-age=31536000, immutable` for hashed assets.

```ts
// per-route headers
{ path: 'blog/:slug', renderMode: RenderMode.Server,
  headers: { 'Cache-Control': 'public, s-maxage=300, stale-while-revalidate=3600' } }
```

---

## 17. Deployment Targets

| Target | Requirements | Notes |
| --- | --- | --- |
| **Static hosting / CDN** (Netlify, GitHub Pages, S3+CloudFront, Firebase Hosting) | `outputMode: "static"` or CSR with prerendered routes | No server code. Configure SPA fallback to `index.csr.html` (CSR) for client routes. |
| **Node server** (VM, container, PM2, Render, Fly.io, Railway) | Run `node dist/<app>/server/server.mjs`; set `PORT` | Straightforward. Docker with a Node base image. Serve behind a reverse proxy/CDN. |
| **Serverless/Edge** (Vercel, Netlify Functions/Edge, Cloudflare Workers/Pages, Firebase Functions) | Use `reqHandler` (`createNodeRequestHandler`) or `AngularAppEngine` with web-standard `Request/Response` | Check host adapters; edge runtimes lack Node APIs, so use the fetch-based engine. |
| **Firebase** | `reqHandler` exported from `server.ts` is used by Cloud Functions (mentioned in the generated file's comment) | |

Build output layout (`outputMode: "server"`):

```
dist/my-app/
  browser/     static assets + prerendered HTML (index.html per route, index.csr.html shell)
  server/      server.mjs (your server.ts), main.server.mjs, chunks
```

Production checklist:

- Set `NODE_ENV=production`, `PORT`, and the public API base URL via environment.
- Run behind a proxy; trust proxy headers carefully: Angular validates the `Host`/forwarded headers to prevent host-header attacks. In v22 there is a migration named `trust-proxy-headers` in `@schematics/angular`, which relates to this; if the app is behind a proxy, check the SSR security docs for the `allowedHosts` option and forwarded-header settings (I saw the migration exist but did not read its behaviour).
- Health check endpoint (an Express route before the Angular handler).
- Graceful shutdown and process manager (PM2, container orchestrator). The generated server also starts when `process.env['pm_id']` (PM2) is set.

---

## 18. Legacy Angular Universal and Older Setups

You will meet older code:

| Legacy | Modern equivalent |
| --- | --- |
| `@nguniversal/express-engine`, `ng add @nguniversal/express-engine` | `ng add @angular/ssr` (Universal was merged into the Angular CLI repo in v17) |
| `CommonEngine` + `ngExpressEngine`, `app.get('*', (req,res) => commonEngine.render({...}))` | `AngularNodeAppEngine` (v19+). `CommonEngine` is still exported from `@angular/ssr/node` (I saw it in the exports) for older servers. |
| `AppServerModule` with `ServerModule` and `app.module.server.ts` | `app.config.server.ts` with `provideServerRendering()` |
| `@angular-devkit/build-angular:server` + `:browser` + `:prerender` (webpack) | `@angular/build:application` (esbuild) with `server`, `ssr`, `prerender` |
| `routes.txt` for prerender | `getPrerenderParams` and `RenderMode.Prerender` |
| `ng run app:prerender` / `npm run prerender` | `ng build` does prerender automatically |
| `transferState` via `ServerTransferStateModule` / `BrowserTransferStateModule` | Built in; just inject `TransferState` |
| `provideClientHydration()` added in v16 (developer preview), stable in v17 | Same |
| `*ngIf isPlatformBrowser` branches | `afterNextRender`, `@defer`, abstractions |

If you maintain an NgModule app with SSR, the concepts (server bootstrap, TransferState, hydration) are identical; only the providers' location differs.

---

## 19. Common Mistakes and Gotchas

| Mistake | Result | Fix |
| --- | --- | --- |
| Using `window`/`document`/`localStorage` in a constructor or at file top level | `ReferenceError` during SSR | `afterNextRender`, `DOCUMENT`, `isPlatformBrowser`, tokens |
| Relative URLs in `HttpClient` on the server | Request goes nowhere or fails (no origin) | Use absolute URLs or an interceptor that prefixes the origin (from `REQUEST`) on the server |
| Infinite timers in the zone | SSR response never finishes (unstable app) | `runOutsideAngular`, `afterNextRender`, zoneless with `PendingTasks` |
| Module-level mutable singletons holding user data | Data leaks between requests | Keep state in injectables scoped to the app instance |
| Different markup on server and browser | Hydration mismatch errors, flicker | Deterministic initial render; browser-only parts after render |
| Invalid HTML (`<p><div>`, missing `<tbody>`) | Hydration node errors | Fix markup |
| CDN "auto minify HTML" | Hydration breaks | Disable HTML rewriting |
| Prerendering pages that need per-user data | Everyone sees stale/generic data | Use SSR or CSR for these routes |
| Fetching private/secrets data into TransferState | Secrets visible in page source | Only transfer public data |
| Forgetting `fetch` backend | Slower/less compatible HTTP on server | `provideHttpClient(withFetch())` |
| Third-party libs touching the DOM at import time | SSR crash | Dynamic `import()` in `afterNextRender` or `@defer` |
| Using `ngSkipHydration` widely | Loses hydration benefits | Fix the underlying DOM manipulation |
| Setting meta tags after the app became stable | Crawlers miss them | Set them while data loads (resources) before stability |
| Assuming `@defer` content is server rendered | SSR output only has the placeholder (unless `hydrate` triggers) | Use `hydrate` triggers when you want server-rendered deferred content |

---

## Quick Cheat Sheet

```
Modes:        CSR | SSR (RenderMode.Server) | SSG (RenderMode.Prerender) | per-route hybrid
Add SSR:      ng new app --ssr   |   ng add @angular/ssr
Key files:    server.ts, src/main.server.ts, src/app/app.config.server.ts, src/app/app.routes.server.ts
Server cfg:   provideServerRendering(withRoutes(serverRoutes))
Server route: { path, renderMode, fallback?, getPrerenderParams?, status?, headers? }
Node server:  AngularNodeAppEngine.handle(req) -> writeResponseToNodeResponse ; export reqHandler
angular.json: "server", "outputMode": "server" | "static", "ssr": { entry }, "prerender"
Hydration:    provideClientHydration(withEventReplay(), withHttpTransferCacheOptions({...}))
Incremental:  @defer (hydrate on viewport | interaction | idle | hover | timer(2s) | when x | never)
              default ON in v22; earlier: provideClientHydration(withIncrementalHydration())
Transfer:     HTTP GET/HEAD cached automatically; TransferState + makeStateKey for manual
Browser-only: afterNextRender / afterEveryRender, DOCUMENT, isPlatformBrowser(PLATFORM_ID), tokens
Request:      inject(REQUEST, { optional: true }), RESPONSE_INIT
SEO:          Title, Meta services, route title, canonical link via DOCUMENT, status codes
Errors:       NG05xx hydration mismatch -> valid HTML, deterministic render, no DOM hacks
Opt out:      ngSkipHydration on a component host
Deploy:       static host (outputMode static) | node dist/<app>/server/server.mjs | serverless via reqHandler
```

---

## Practice Questions

**1. Compare CSR, SSR and SSG in terms of when HTML is produced, SEO and hosting needs.**

<details>
<summary>Answer</summary>

CSR: HTML is built in the browser after JS loads; weaker first paint and SEO; static hosting is enough. SSR: the server renders HTML for each request; good first paint and SEO; needs a running server or edge function. SSG/prerender: HTML is generated at build time and saved as files; fastest and good for SEO; static hosting/CDN; content is only as fresh as the last build.

</details>

**2. How do you add SSR to an existing project, and which files appear?**

<details>
<summary>Answer</summary>

Run `ng add @angular/ssr`. It adds `server.ts` (Express with `AngularNodeAppEngine`), `main.server.ts` (bootstraps with a `BootstrapContext`), `app.config.server.ts` (merges the app config with `provideServerRendering(withRoutes(serverRoutes))`), `app.routes.server.ts` (render mode per route), updates `angular.json` (`server`, `outputMode`, `ssr.entry`, `prerender`) and adds `provideClientHydration()` and `withFetch()` to the app config.

</details>

**3. Write a server routes config where the home page is prerendered, `blog/:slug` is prerendered from an API with SSR fallback, `account/**` is client rendered and everything else is SSR.**

<details>
<summary>Answer</summary>

```ts
export const serverRoutes: ServerRoute[] = [
  { path: '', renderMode: RenderMode.Prerender },
  {
    path: 'blog/:slug',
    renderMode: RenderMode.Prerender,
    fallback: PrerenderFallback.Server,
    async getPrerenderParams() {
      const posts = await fetch('https://api.example.com/posts').then(r => r.json());
      return posts.map((p: { slug: string }) => ({ slug: p.slug }));
    },
  },
  { path: 'account/**', renderMode: RenderMode.Client },
  { path: '**', renderMode: RenderMode.Server },
];
```

First match wins, so the catch-all goes last.

</details>

**4. What is hydration, what are its main requirements, and what happens without it?**

<details>
<summary>Answer</summary>

Hydration reuses the server-rendered DOM and attaches Angular (listeners, state) to it instead of destroying and recreating it. Requirements: `provideClientHydration()`, server HTML that is not altered by proxies/CDNs, valid HTML structure, no direct DOM manipulation, and deterministic rendering on server and client. Without it Angular re-renders everything on startup, causing flicker and wasted work.

</details>

**5. What does `withEventReplay()` solve?**

<details>
<summary>Answer</summary>

Events that users trigger after the HTML is visible but before hydration completes would be lost. Event replay records them with a small script and replays them to the correct handlers when hydration finishes, so early clicks and inputs are not dropped.

</details>

**6. Explain incremental hydration with an example, and its status in recent versions.**

<details>
<summary>Answer</summary>

Deferred blocks with `hydrate` triggers are server-rendered with real content but hydrated lazily, for example `@defer (hydrate on viewport) { <app-comments /> }`, so their JavaScript downloads only when needed (also `on interaction`, `on idle`, `on hover`, `on timer`, `when`, `never`). It was developer preview in v19, stable in v20, required `withIncrementalHydration()` through v21, and in v22 it is enabled by default with `provideClientHydration()` (the feature function is deprecated; `withNoIncrementalHydration()` opts out).

</details>

**7. How does the HTTP transfer cache work and how do you exclude a request?**

<details>
<summary>Answer</summary>

With hydration enabled, GET/HEAD responses fetched through `HttpClient` on the server are serialized into the HTML's transfer state, and the browser reuses them instead of repeating the requests. Configure with `withHttpTransferCacheOptions` (`filter`, `includeHeaders`, `includePostRequests`, `includeRequestsWithAuthHeaders`), disable globally with `withNoHttpTransferCache()`, or per request with `{ transferCache: false }`.

</details>

**8. A component uses `window.innerWidth` in its constructor and SSR crashes. Give three correct approaches.**

<details>
<summary>Answer</summary>

Move the code into `afterNextRender(() => ...)` (browser only); guard with `isPlatformBrowser(inject(PLATFORM_ID))`; or hide access behind an `InjectionToken`/service (or use `inject(DOCUMENT).defaultView`) that returns a safe default on the server. Also consider `@defer` for the whole component.

</details>

**9. A page shows an error like "expected a node but found another" during hydration. List likely causes and fixes.**

<details>
<summary>Answer</summary>

Causes: the template renders different DOM on server and browser (for example branching on `isPlatformBrowser`, time or random values), invalid HTML that the browser auto-corrects, HTML modified by a CDN/minifier or browser extension, or direct DOM manipulation. Fixes: make the initial render identical and move browser-only content to after `afterNextRender` signals; fix markup; disable HTML rewriting; replace manual DOM code with Angular APIs; as a last resort apply `ngSkipHydration` to the component host.

</details>

**10. How do you set SEO metadata per route and return a proper 404 from SSR?**

<details>
<summary>Answer</summary>

Use route `title` (or `Title.setTitle`) and `Meta.updateTag` for description and Open Graph tags once data is known, awaiting data through `HttpClient`/resources so the server waits for it; add a canonical link via `DOCUMENT`. For a 404, define a server route with `status: 404` (for example on the not-found path) or set the status through the `RESPONSE_INIT` token; also avoid soft-404s by not rendering "not found" content with a 200.

</details>
