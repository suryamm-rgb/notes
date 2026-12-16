# Angular Performance Optimization

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [How to Think About Performance](#1-how-to-think-about-performance)
2. [Measuring with Lighthouse and Core Web Vitals](#2-measuring-with-lighthouse-and-core-web-vitals)
3. [Angular DevTools and Runtime Profiling](#3-angular-devtools-and-runtime-profiling)
4. [Bundle Analysis and Budgets](#4-bundle-analysis-and-budgets)
5. [Lazy Loading Routes](#5-lazy-loading-routes)
6. [Preloading Strategies](#6-preloading-strategies)
7. [Deferrable Views with defer](#7-deferrable-views-with-defer)
8. [Tree Shaking and Dependency Hygiene](#8-tree-shaking-and-dependency-hygiene)
9. [The esbuild and Vite Builder and Build Flags](#9-the-esbuild-and-vite-builder-and-build-flags)
10. [Change Detection Tuning](#10-change-detection-tuning)
11. [Lists, track and Pure Pipes versus Methods](#11-lists-track-and-pure-pipes-versus-methods)
12. [NgOptimizedImage](#12-ngoptimizedimage)
13. [Fonts, Preconnect and Resource Hints](#13-fonts-preconnect-and-resource-hints)
14. [Virtual Scrolling with the CDK](#14-virtual-scrolling-with-the-cdk)
15. [Web Workers](#15-web-workers)
16. [Avoiding Memory Leaks](#16-avoiding-memory-leaks)
17. [SSR and Hydration for Perceived Speed](#17-ssr-and-hydration-for-perceived-speed)
18. [Caching and the Service Worker](#18-caching-and-the-service-worker)
19. [HTTP and Data Performance](#19-http-and-data-performance)
20. [Runtime Performance Checklist](#20-runtime-performance-checklist)
21. [Quick Cheat Sheet](#quick-cheat-sheet)
22. [Practice Questions](#practice-questions)

---

## 1. How to Think About Performance

Performance work has two separate halves:

| Half | Question | Tools | Typical fixes |
| --- | --- | --- | --- |
| **Load performance** | How fast does the user see and use the page? | Lighthouse, WebPageTest, bundle analyzers | Smaller bundles, lazy loading, SSR, image/font optimization, caching |
| **Runtime performance** | Is the app smooth after loading? | Angular DevTools, Chrome Performance panel | OnPush/signals, fewer checks, `track`, virtual scroll, workers, no leaks |

Rules:

1. **Measure first.** Guessing leads to wasted effort and added complexity. Take a baseline, change one thing, measure again.
2. **Fix the biggest cost.** Usually: too much JavaScript on first load, large images, slow API calls, and too many re-renders of big lists.
3. **Measure in production mode** (`ng build`, served by a static server), on throttled CPU/network (the dev server is much slower and does extra checks).
4. **Set budgets** so regressions fail the build.

```
Slow first load  -> JS size, render-blocking resources, images, server latency
Slow interaction -> long tasks, change detection storms, heavy templates
Memory growth    -> leaks: subscriptions, listeners, detached DOM, timers
```

---

## 2. Measuring with Lighthouse and Core Web Vitals

**Lighthouse** (in Chrome DevTools, or `npx lighthouse <url>`) audits Performance, Accessibility, Best Practices and SEO. The key performance metrics are the Core Web Vitals plus supporting metrics:

| Metric | Meaning | Good target |
| --- | --- | --- |
| **LCP** Largest Contentful Paint | When the biggest visible element renders (hero image, headline) | under 2.5 s |
| **INP** Interaction to Next Paint | Responsiveness to user input over the page's life | under 200 ms |
| **CLS** Cumulative Layout Shift | Visual stability, unexpected shifts | under 0.1 |
| **TTFB** Time to First Byte | Server/network latency | under 800 ms |
| **FCP** First Contentful Paint | First text/image rendered | under 1.8 s |
| **TBT** Total Blocking Time (lab proxy for INP) | Main thread blocked by long tasks | under 200 ms |

How to run it properly:

```bash
ng build                      # production build by default
npx http-server -p 8080 -c-1 dist/my-app/browser   # or any static server (note the /browser folder)
npx lighthouse http://localhost:8080 --view
```

Run in an incognito window (extensions skew results), and compare mobile emulation (the default) since mobile CPU is the usual limit. Lab data (Lighthouse) is a diagnostic; **field data** (Chrome UX Report, `web-vitals` library, real user monitoring) tells you what users actually experience.

Typical Angular-specific findings:

- "Reduce unused JavaScript" - lazy load routes and defer heavy components.
- "Properly size images" / "Serve images in next-gen formats" - `NgOptimizedImage`.
- "Avoid large layout shifts" - width/height on images, reserve space for `@defer` placeholders.
- "Eliminate render-blocking resources" - fonts and CSS (inline critical CSS, which the Angular build does).
- "Reduce JavaScript execution time" - OnPush, signals, zoneless, avoid expensive template calls.

---

## 3. Angular DevTools and Runtime Profiling

**Angular DevTools** is a Chrome/Firefox extension with a Components tab and a Profiler tab.

Profiler workflow:

1. Open the app in development mode, open DevTools, go to the Angular tab, then Profiler.
2. Click Record, perform the slow interaction, Stop.
3. Each bar is a change detection cycle. Click a bar to see how long each component took and which ones were checked. Components that appear in every cycle without any visible change are candidates for OnPush/signals.
4. Check the flame graph for components with expensive templates or heavy lifecycle hooks.

Browser Performance panel: record the interaction and look for **long tasks** (over 50 ms) in the main thread. Expand them to see whether they come from Angular `tick`, your own code, layout, or a library.

Quick reasoning:

```
Many cycles per second  -> noisy events inside the zone (mousemove, timers): runOutsideAngular or zoneless
Few cycles, each long   -> too much checked per cycle: OnPush, signals, virtual scroll, fewer bindings
Long scripting block    -> your code: move to a web worker, chunk it, memoize
Layout/paint heavy      -> DOM size too large: virtualize, simplify CSS
```

See `13-angular-change-detection-and-zoneless.md` for how change detection works and how to profile it in more detail.

---

## 4. Bundle Analysis and Budgets

### Reading the build output

`ng build` prints a table of chunks with raw and estimated transfer (gzip-like) size, and flags lazy chunks:

```
Initial chunk files   | Names         |  Raw size | Estimated transfer size
main-XXXX.js          | main          | 180.00 kB |  52.00 kB
chunk-XXXX.js         | -             |  90.00 kB |  28.00 kB
styles-XXXX.css       | styles        |   9.00 kB |   2.00 kB

Lazy chunk files      | Names         |  Raw size
products-XXXX.js      | products-page |  40.00 kB
```

The figure that matters for load is the **initial total** (everything downloaded before the app starts) and its transfer size.

### Analyzing what is inside

With the esbuild-based application builder, generate a stats file and open it in the esbuild bundle analyzer:

```bash
ng build --stats-json
# produces dist/<app>/stats.json
# open https://esbuild.github.io/analyze/ and load stats.json
```

For the older webpack builder, `source-map-explorer` and `webpack-bundle-analyzer` were the tools:

```bash
ng build --source-map
npx source-map-explorer dist/my-app/browser/*.js
```

`source-map-explorer` still works with any build that emits source maps, and is useful as a second opinion. What to look for:

- A big library appearing in the initial bundle that is only used on one route (move behind a lazy route or `@defer`).
- Duplicate packages (two versions of lodash, moment locales).
- Whole-library imports instead of per-function ones (`import _ from 'lodash'` vs `import debounce from 'lodash-es/debounce'`).
- Polyfills or locale data you do not need.

### Budgets

Budgets in `angular.json` fail or warn the build when bundles grow beyond limits:

```json
"configurations": {
  "production": {
    "budgets": [
      { "type": "initial", "maximumWarning": "500kB", "maximumError": "1MB" },
      { "type": "anyComponentStyle", "maximumWarning": "4kB", "maximumError": "8kB" }
    ]
  }
}
```

Budget types include `initial`, `allScripts`, `all`, `anyScript`, `any`, `bundle` (named), `anyComponentStyle`. The numbers above are the defaults the CLI generates; tune them for your app and enforce them in CI.

---

## 5. Lazy Loading Routes

The most effective load optimization: do not ship code the user does not need yet. Route-level lazy loading splits each route's code into a separate chunk loaded on demand.

```ts
// app.routes.ts
import { Routes } from '@angular/router';

export const routes: Routes = [
  { path: '', loadComponent: () => import('./home/home.page').then(m => m.HomePage) },

  // a whole feature area: load its child routes lazily
  { path: 'admin', loadChildren: () => import('./admin/admin.routes').then(m => m.ADMIN_ROUTES) },

  // default export shortcut: no .then needed
  { path: 'about', loadComponent: () => import('./about/about.page') },
];
```

```ts
// admin/admin.routes.ts
export const ADMIN_ROUTES: Routes = [
  { path: '', component: AdminShellComponent, children: [/* ... */] },
];
```

Details:

- `loadComponent` loads a single standalone component; `loadChildren` loads a `Routes` array (standalone) or an NgModule (legacy `loadChildren: () => import('./x.module').then(m => m.XModule)`).
- If a module uses `default export` for the component or routes, you can omit the `.then(...)`.
- Providers declared in a lazy route's `providers: []` are created in a route-level environment injector, only when the route loads.
- Do **not** import lazy components in a parent (`imports: [AdminPage]` or a static `import` that is used at runtime), or the code moves back into the main bundle. The compiler warns/bundles accordingly; check the analyzer.
- Keep shared code small. A big "SharedModule/shared barrel" imported by every feature pulls everything into the main chunk; prefer direct imports of standalone pieces.

### Component-level lazy loading

Besides routes, `@defer` (next section) lazily loads components inside a template.

---

## 6. Preloading Strategies

Lazy loading adds latency on first navigation. Preloading fetches lazy chunks in the background after the initial load so navigation feels instant.

```ts
import { provideRouter, withPreloading, PreloadAllModules } from '@angular/router';

provideRouter(routes, withPreloading(PreloadAllModules));
```

| Strategy | Behaviour |
| --- | --- |
| `NoPreloading` (default) | Load on navigation only. |
| `PreloadAllModules` | After startup, preload all lazy routes. Simple, but may fetch too much on slow connections. |
| Custom `PreloadingStrategy` | Decide per route with `data: { preload: true }`, network conditions, or user hints. |

```ts
@Injectable({ providedIn: 'root' })
export class SelectivePreload implements PreloadingStrategy {
  preload(route: Route, load: () => Observable<unknown>): Observable<unknown> {
    const saveData = (navigator as any).connection?.saveData;
    return route.data?.['preload'] && !saveData ? load() : of(null);
  }
}

// routes: { path: 'orders', loadChildren: ..., data: { preload: true } }
provideRouter(routes, withPreloading(SelectivePreload));
```

Preload on hover/viewport is done by libraries (for example quicklink-style strategies) or by custom code that calls the loader on `mouseenter`. Also useful: `@defer (prefetch on idle)` for components.

Note: with SSR, preloading is skipped on the server; it only matters in the browser.

---

## 7. Deferrable Views with defer

`@defer` (stable since v18, with later additions such as incremental hydration triggers) lazy loads a group of components, directives and pipes used in a block of the template. The compiler moves their code into a separate chunk automatically, with no `import()` calls from you.

```html
<h1>Product</h1>
<app-gallery [images]="images()" />

@defer (on viewport) {
  <app-reviews [productId]="id()" />
} @placeholder (minimum 300ms) {
  <div class="skeleton" style="height: 400px"></div>
} @loading (after 100ms; minimum 500ms) {
  <app-spinner />
} @error {
  <p>Could not load reviews.</p>
}
```

Blocks:

| Block | When shown |
| --- | --- |
| `@defer { }` | The deferred content once loaded and triggered. |
| `@placeholder` | Before the trigger fires. Its dependencies load eagerly (keep it light). `minimum` avoids flicker. |
| `@loading` | While the chunk downloads. `after` delays showing; `minimum` keeps it visible a minimum time. |
| `@error` | If loading the chunk fails. |

Triggers (what starts loading):

| Trigger | Meaning |
| --- | --- |
| `on idle` (default) | Browser idle (`requestIdleCallback`). |
| `on viewport` | Placeholder (or a referenced element) enters the viewport. |
| `on interaction` | Click or keydown on the placeholder/element. |
| `on hover` | Mouse hover or focus. |
| `on immediate` | Right away after the page renders (still a separate chunk). |
| `on timer(5s)` | After a delay. |
| `when condition` | A boolean expression becomes true (one-way). |

`prefetch` variants download the code earlier without rendering it:

```html
@defer (on interaction; prefetch on idle) {
  <app-heavy-editor />
} @placeholder {
  <button>Open editor</button>
}
```

Rules and gotchas:

- Deferred components must be **standalone** and **not referenced elsewhere in the same file's non-deferred code** (for example by `@ViewChild` of the class or another static usage), otherwise they stay in the main bundle. Use the Angular language service hint or the bundle analyzer to confirm.
- `@defer` does nothing on the server by default: SSR renders the `@placeholder`. In SSR apps with incremental hydration, `@defer (hydrate on viewport)` can server-render the real content and hydrate it later (see `16-angular-ssr-ssg-and-hydration.md`).
- Avoid layout shift: give the `@placeholder` the same dimensions as the final content.
- Do not defer content that is above the fold and needed for LCP; defer what is below the fold or behind interaction (charts, comments, maps, rich editors, modals).
- In tests, deferred blocks can be controlled with `TestBed` `DeferBlockFixture` (`fixture.getDeferBlocks()` then `render(DeferBlockState.Complete)`).

---

## 8. Tree Shaking and Dependency Hygiene

**Tree shaking** removes code that is never imported or called. It works when libraries are ES modules marked side-effect free and when your code uses static imports.

Practices:

- Prefer ES-module packages (`lodash-es`, `date-fns`) over CommonJS (`lodash`, `moment`). CommonJS defeats tree shaking, and the build warns "CommonJS or AMD dependencies can cause optimization bailouts".
- Import only what you use: `import { debounce } from 'lodash-es'` is fine; `import * as _ from 'lodash'` pulls everything.
- Use `providedIn: 'root'` services and `inject()`: services that are never injected are removed from the bundle. Providers listed in an `providers: []` array are always kept.
- Use `InjectionToken` with a `factory` (tree-shakable providers) rather than big eager provider lists.
- Replace heavy libs: `moment` -> `date-fns` or the `Intl` API and `DatePipe`; `lodash` -> native methods; full icon packs -> individual icons.
- Import RxJS operators from `rxjs` (RxJS 7+ has a single entry point that tree-shakes well).
- Avoid barrel files (`index.ts` re-exports) that mix lazy and eager code; they can drag modules into the wrong chunk.
- `sideEffects: false` in your own library `package.json` lets bundlers drop unused modules.

Angular itself is built to tree shake: unused directives from `imports: []` are dropped per component. In standalone components, importing a big array (`imports: [...ALL_MATERIAL]`) does not help; import the specific components you use.

```ts
// Good: only what the template uses
@Component({
  standalone: true, // implied and default in recent versions
  imports: [MatButton, MatIcon, DatePipe],
})
```

---

## 9. The esbuild and Vite Builder and Build Flags

Modern Angular projects use the **`@angular/build:application`** builder, based on **esbuild** for bundling, with the **Vite** dev server for `ng serve`. Compared with the legacy webpack-based `@angular-devkit/build-angular:browser`, it gives much faster builds and rebuilds, native ESM output, and built-in SSR/prerender support. The legacy builder still works, and `ng update` offers a migration. (I confirmed that `@angular/build` 22.x is the package that ships the application and unit-test builders.)

Key `angular.json` build options relevant to performance:

```json
"build": {
  "builder": "@angular/build:application",
  "options": {
    "browser": "src/main.ts",
    "outputHashing": "all",
    "optimization": {
      "scripts": true,
      "styles": { "minify": true, "inlineCritical": true },
      "fonts": { "inline": true }
    },
    "sourceMap": false,
    "namedChunks": false
  },
  "configurations": {
    "production": { "budgets": [ /* ... */ ] },
    "development": { "optimization": false, "sourceMap": true }
  }
}
```

| Flag | Effect |
| --- | --- |
| `optimization.scripts` | Minify and tree shake JavaScript. |
| `optimization.styles.inlineCritical` | Inline critical CSS and load the rest asynchronously. |
| `optimization.fonts.inline` | Inline Google Fonts CSS to avoid a render-blocking request. |
| `outputHashing: all` | Content-hashed filenames so you can cache assets forever. |
| `sourceMap: false` in production | Smaller output (or keep hidden source maps for error tracking). |
| `--stats-json` | Output stats for the analyzer. |
| `prerender`, `ssr`, `server` | SSR/prerender integration. |
| `externalDependencies`, `allowedCommonJsDependencies` | Control CommonJS warnings and externals. |
| `loader` | Control how file types are bundled. |

### Compiler-level

- AOT compilation is the default and produces smaller, faster code than JIT; never ship JIT.
- Strict templates (`strictTemplates`) catch errors at build time and do not change runtime speed but avoid defensive code.
- The `cache` option (`.angular/cache`) speeds up repeat builds in CI if you persist the folder.

### Dev server

`ng serve` uses Vite with esbuild and Hot Module Replacement (HMR) for styles and templates. Development builds are not representative for performance; always measure a production build.

---

## 10. Change Detection Tuning

Change detection cost grows with the number of bindings checked per cycle times the number of cycles. Reduce both.

1. **Use OnPush everywhere** (default in new v22 components when `changeDetection` is omitted) so unaffected subtrees are skipped.
2. **Use signals** for state: updates mark only the views that read the signal.
3. **Go zoneless** (`provideZonelessChangeDetection()`) so unrelated async events (timers, listeners of third-party libraries) do not trigger checks, and remove zone.js from the bundle.
4. **Keep noisy events out of the zone** in zone-based apps with `NgZone.runOutsideAngular`: scroll, mousemove, drag, `requestAnimationFrame` loops, WebSocket message floods, chart libraries.
5. **Enable event coalescing** in zone-based apps: `provideZoneChangeDetection({ eventCoalescing: true })`.
6. **Do not call functions in templates** for expensive work (see next section).
7. **Detach and manually refresh** only in extreme cases (`ChangeDetectorRef.detach()`).

```ts
// A zone-based app with a high-frequency listener
constructor() {
  inject(NgZone).runOutsideAngular(() => {
    window.addEventListener('scroll', this.onScroll, { passive: true });
  });
}
private onScroll = () => {
  const y = window.scrollY;
  if (y > 200 !== this.sticky()) this.sticky.set(y > 200); // signal: notify only when it flips
};
sticky = signal(false);
```

More depth: `13-angular-change-detection-and-zoneless.md`.

---

## 11. Lists, track and Pure Pipes versus Methods

### `track` in `@for`

`@for` requires a `track` expression so Angular can reuse DOM nodes when the list changes.

```html
@for (p of products(); track p.id) {
  <app-product-card [product]="p" />
} @empty {
  <p>No products</p>
}
```

| Track expression | Result |
| --- | --- |
| `track p.id` (stable unique id) | Best: nodes are moved/reused/updated, not recreated. |
| `track $index` | OK for static lists; when items are reordered/removed, state and DOM are reassigned by position, which can mean more updates. Fine for primitives that never reorder. |
| `track p` (identity) | Works with immutable data but recreates DOM if you replace objects with equal copies. |
| missing/bad key (duplicates) | Warnings, incorrect reuse, extra DOM work. |

The legacy equivalent is `*ngFor="let p of products; trackBy: trackById"` with `trackById(i, p) { return p.id; }`. Without `trackBy`, replacing the array (e.g. refetching the list) destroys and recreates all DOM nodes.

### Template method calls versus pipes versus computed

```html
<!-- Runs on every change detection pass (on Eager components) -->
<p>{{ formatPrice(p.price) }}</p>

<!-- Pure pipe: re-runs only when the input reference/value changes -->
<p>{{ p.price | currency }}</p>

<!-- computed signal: memoized, re-runs only when dependencies change -->
<p>{{ totalLabel() }}</p>
```

| Option | Recomputes when | Use for |
| --- | --- | --- |
| Method call | Every CD pass of that component | Trivial reads only (a getter of a signal is fine) |
| **Pure pipe** (default `pure: true`) | Input value/reference changes | Formatting, filtering, mapping with immutable inputs |
| **Impure pipe** (`pure: false`) | Every CD pass | Avoid, except `async`-like needs |
| **`computed()`** | A dependency signal changes | Derived state in the class |

A custom pure pipe:

```ts
@Pipe({ name: 'initials' })
export class InitialsPipe implements PipeTransform {
  transform(name: string): string {
    return name.split(' ').map(p => p[0]).join('').toUpperCase();
  }
}
```

Caveat: a pure pipe given an array that you mutate in place will not re-run. Replace the reference or use a `computed`. Calling a **signal** in a template (`{{ count() }}`) is not the problem; the guidance is about expensive plain methods.

Also prefer `@let` to avoid recomputing a value several times in a template:

```html
@let total = cart.total();
<p>{{ total }}</p> <button [disabled]="total === 0">Pay</button>
```

---

## 12. NgOptimizedImage

Images are usually the largest part of a page and the common LCP element. `NgOptimizedImage` (`ngSrc`) enforces image best practices and warns in dev mode when they are missed.

```ts
import { NgOptimizedImage } from '@angular/common';

@Component({
  selector: 'app-hero',
  imports: [NgOptimizedImage],
  template: `
    <!-- LCP image: priority -->
    <img ngSrc="assets/hero.jpg" width="1200" height="600" priority alt="Mountains" />

    <!-- below the fold: lazy by default -->
    <img ngSrc="assets/card.jpg" width="400" height="300" alt="Card" />

    <!-- responsive/fill: parent must be position: relative with a size -->
    <div class="box">
      <img ngSrc="assets/cover.jpg" fill sizes="(max-width: 768px) 100vw, 50vw" alt="Cover" />
    </div>
  `,
})
export class HeroComponent {}
```

What it does:

- Sets `loading="lazy"` and `decoding="async"` by default; with `priority` it sets `fetchpriority="high"`, `loading="eager"` and (when a loader exists) adds a preload link in SSR.
- **Requires `width` and `height`** (or `fill`) to prevent layout shift.
- Generates a `srcset` when `sizes` is given and an image loader is configured.
- Warns about oversized images, missing `priority` on the LCP image, missing preconnect to the image CDN, and unsafe `ngSrc` use.

Image CDN loaders: `provideImgixLoader`, `provideCloudinaryLoader`, `provideImageKitLoader`, `provideCloudflareLoader` (and a custom `IMAGE_LOADER`):

```ts
providers: [provideCloudinaryLoader('https://res.cloudinary.com/my-cloud')]
```

Other inputs: `placeholder` (blurred placeholder), `loaderParams`, `disableOptimizedSrcset`, and `ngSrcset`. Gotchas:

- `ngSrc` does not support base64 `data:` URLs (warns).
- Do not mix `src` and `ngSrc`.
- In `fill` mode, forgetting the positioned parent produces zero-height images.
- Only one image should be `priority` (maybe two); too many defeats the purpose.

Also: serve modern formats (WebP/AVIF), size images to the displayed dimension, and use CSS `aspect-ratio` to reserve space for backgrounds.

---

## 13. Fonts, Preconnect and Resource Hints

Fonts and third-party origins add blocking round trips.

```html
<!-- index.html -->
<head>
  <link rel="preconnect" href="https://images.example-cdn.com" />
  <link rel="preload" href="/assets/fonts/inter-var.woff2" as="font" type="font/woff2" crossorigin />
</head>
```

```css
@font-face {
  font-family: 'Inter';
  src: url('/assets/fonts/inter-var.woff2') format('woff2');
  font-display: swap;          /* show fallback text immediately, swap when loaded */
}
```

| Technique | Why |
| --- | --- |
| Self-host fonts, `font-display: swap` or `optional` | No third-party request chain, no invisible text |
| Preload the one critical font file | Starts the download earlier |
| Subset fonts (Latin only) and use WOFF2 and variable fonts | Smaller files |
| `preconnect` to the image CDN or API origin | Saves DNS+TLS time before first request |
| `dns-prefetch` for less important origins | Cheap fallback |
| Angular `optimization.fonts.inline` | Inlines Google Fonts CSS at build time |
| Match the fallback font metrics (`size-adjust`) | Reduces font swap layout shift |

`NgOptimizedImage` warns if you serve images from an origin without a `preconnect` link.

Third-party scripts (analytics, chat widgets): load with `async`/`defer`, or after interaction/idle, or via `@defer (on idle)`-triggered code; they commonly dominate TBT.

---

## 14. Virtual Scrolling with the CDK

Rendering thousands of DOM rows is slow even with OnPush. **Virtual scrolling** renders only the visible rows plus a small buffer.

```ts
import { ScrollingModule } from '@angular/cdk/scrolling';
// standalone: imports: [CdkVirtualScrollViewport, CdkFixedSizeVirtualScroll, CdkVirtualForOf]

@Component({
  selector: 'app-big-list',
  imports: [ScrollingModule],
  changeDetection: ChangeDetectionStrategy.OnPush,
  styles: [`.viewport { height: 480px; } .row { height: 48px; }`],
  template: `
    <cdk-virtual-scroll-viewport itemSize="48" class="viewport">
      <div *cdkVirtualFor="let item of items; trackBy: trackById" class="row">
        {{ item.name }}
      </div>
    </cdk-virtual-scroll-viewport>
  `,
})
export class BigListComponent {
  items = Array.from({ length: 100_000 }, (_, i) => ({ id: i, name: `Item ${i}` }));
  trackById = (_: number, item: { id: number }) => item.id;
}
```

Notes:

- `itemSize` is the fixed row height in px. For variable heights use `autosize` (experimental `@angular/cdk-experimental/scrolling`) or a custom strategy.
- The viewport needs a **fixed height**.
- `*cdkVirtualFor` is a structural directive (it does not have a `@for` block equivalent); use it as shown.
- `minBufferPx` and `maxBufferPx` control how much is pre-rendered.
- Alternatives or complements: server-side pagination, infinite scroll (load pages on scroll), and table grids (`ag-grid`, `@angular/cdk` table with virtual scroll).

---

## 15. Web Workers

Heavy CPU work (parsing a big file, image processing, large sort/filter, crypto) blocks the main thread and freezes the UI (bad INP). Run it in a **Web Worker**.

```bash
ng generate web-worker heavy
```

This sets up a `tsconfig.worker.json`, a worker file, and updates `angular.json`/`tsconfig`.

```ts
// heavy.worker.ts
/// <reference lib="webworker" />
addEventListener('message', ({ data }: MessageEvent<number[]>) => {
  const sorted = [...data].sort((a, b) => a - b); // expensive work
  postMessage(sorted);
});
```

```ts
// component or service
export class SortService {
  sort(values: number[]): Promise<number[]> {
    return new Promise(resolve => {
      const worker = new Worker(new URL('./heavy.worker', import.meta.url), { type: 'module' });
      worker.onmessage = ({ data }) => { resolve(data); worker.terminate(); };
      worker.postMessage(values);
    });
  }
}
```

Guidelines:

- The `new Worker(new URL('./x.worker', import.meta.url))` pattern is recognized by the bundler (keep that exact shape).
- Workers cannot touch the DOM; they communicate via `postMessage` (data is structured-cloned; use transferable objects such as `ArrayBuffer` for large data).
- Guard for SSR: `if (typeof Worker !== 'undefined')`.
- With zone.js, messages from workers are patched; with signals set `result.set(data)` in `onmessage`.
- Libraries such as Comlink make worker APIs look like async functions.

---

## 16. Avoiding Memory Leaks

Leaks degrade runtime performance over time (growing memory, slower GC, ghost listeners still running change detection).

Common sources and fixes:

| Source | Fix |
| --- | --- |
| `observable.subscribe()` that never completes | `async` pipe, `toSignal`, or `takeUntilDestroyed()` |
| `setInterval`/`setTimeout` not cleared | Clear in `ngOnDestroy` or `DestroyRef.onDestroy` |
| `addEventListener` on `window`/`document` | Use `@HostListener`, Angular `Renderer2.listen` (returns an unlisten fn), or remove in `onDestroy` |
| Detached DOM references held in services | Do not store `ElementRef`s in long-lived singletons |
| Third-party widgets (charts, maps) | Call their `destroy()` in `onDestroy` |
| Router/NgRx subscriptions in services | Use signals/`takeUntilDestroyed` |
| Closures capturing large objects | Null out references; avoid caching in module scope |

```ts
import { DestroyRef, inject } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

@Component({ /* ... */ })
export class LiveComponent {
  private destroyRef = inject(DestroyRef);

  constructor() {
    // 1) RxJS: unsubscribes automatically when the component is destroyed
    inject(PriceService).prices$
      .pipe(takeUntilDestroyed())            // in injection context (constructor)
      .subscribe(p => this.price.set(p));

    // 2) Arbitrary cleanup
    const id = setInterval(() => this.tick(), 1000);
    this.destroyRef.onDestroy(() => clearInterval(id));

    // 3) Listener
    const handler = () => this.resized();
    window.addEventListener('resize', handler);
    this.destroyRef.onDestroy(() => window.removeEventListener('resize', handler));
  }
  price = signal(0);
}
```

Outside the constructor, pass the ref: `takeUntilDestroyed(this.destroyRef)`.

Finding leaks: Chrome DevTools Memory tab, take heap snapshots before and after navigating back and forth, search for detached DOM nodes and growing component instance counts; the Performance panel's memory graph shows sawtooth versus steady climb. HTTP calls from `HttpClient` complete on their own, so they need no cleanup (but can still update a destroyed component).

---

## 17. SSR and Hydration for Perceived Speed

Server-side rendering (SSR) or prerendering (SSG) sends ready HTML, so the user sees content (better FCP and LCP, better SEO) before JavaScript runs. **Hydration** reuses that DOM instead of destroying and recreating it, avoiding flicker.

```ts
// app.config.ts
provideClientHydration(withEventReplay());
```

Highlights for performance:

- Prerender static routes at build time (no server cost, CDN-cacheable).
- `withEventReplay()` records user events during hydration and replays them.
- **Incremental hydration** with `@defer (hydrate on viewport)` hydrates parts of the page lazily, shipping less JS up front.
- Enable `withHttpTransferCache` (on by default with hydration) so API data fetched on the server is reused in the browser without a second request.

Full details are in `16-angular-ssr-ssg-and-hydration.md`. Remember that SSR trades client CPU for server work and adds complexity; it helps load metrics, not runtime performance.

---

## 18. Caching and the Service Worker

### HTTP caching of build assets

Because `outputHashing: all` puts content hashes in file names, serve JS/CSS/assets with long-lived immutable headers, and `index.html` with `no-cache` (so users get new hashes):

```
/*.js, /*.css, /media/*   Cache-Control: public, max-age=31536000, immutable
/index.html              Cache-Control: no-cache
```

Enable Brotli or gzip compression on the server/CDN.

### Angular service worker (PWA)

```bash
ng add @angular/pwa
```

It adds `ngsw-config.json`, a manifest, icons, and registers the worker:

```ts
import { provideServiceWorker } from '@angular/service-worker';

providers: [
  provideServiceWorker('ngsw-worker.js', {
    enabled: !isDevMode(),
    registrationStrategy: 'registerWhenStable:30000',
  }),
]
```

`ngsw-config.json` defines asset groups (prefetch the app shell, lazy others) and data groups (API caching strategies `freshness` or `performance`):

```json
{
  "assetGroups": [
    { "name": "app", "installMode": "prefetch", "resources": { "files": ["/index.html", "/*.css", "/*.js"] } },
    { "name": "assets", "installMode": "lazy", "updateMode": "prefetch", "resources": { "files": ["/assets/**"] } }
  ],
  "dataGroups": [
    { "name": "api", "urls": ["/api/products/**"],
      "cacheConfig": { "strategy": "freshness", "maxSize": 50, "maxAge": "1h", "timeout": "3s" } }
  ]
}
```

Benefits: instant repeat loads, offline support. Costs: update handling (use `SwUpdate` to prompt for reload), debugging complexity. Test it in a production build; it is disabled in dev.

### Application-level caching

Cache HTTP results with `shareReplay`, a signal/store, or `HttpInterceptor` caches; avoid refetching the same data on each navigation.

---

## 19. HTTP and Data Performance

- **Use `withFetch()`** with `provideHttpClient(withFetch())` for the Fetch API (required/preferred for SSR).
- **Parallelize** independent requests (`forkJoin`, `Promise.all`) and avoid request waterfalls (request B waits for A for no reason). Use route resolvers or `@defer` to overlap loading with rendering.
- **Cancel** stale requests with `switchMap` (search boxes) or `resource`/`httpResource` (auto-cancel).
- **Debounce** user-driven requests (`debounceTime(300)`).
- **Paginate** or stream large datasets; do not send 50,000 rows to the browser.
- **Compress and trim payloads** (field selection, `Accept-Encoding: br`).
- **HTTP/2 or HTTP/3** on the server to multiplex many chunk requests.
- Prefer one interceptor-level cache for GETs over many ad-hoc caches.

```ts
// search with cancellation and debounce
results = toSignal(
  toObservable(this.query).pipe(
    debounceTime(300),
    distinctUntilChanged(),
    switchMap(q => this.http.get<Product[]>('/api/search', { params: { q } })),
  ),
  { initialValue: [] },
);
```

---

## 20. Runtime Performance Checklist

Load:

- [ ] Production build, budgets set (`initial` warning 500 kB, error 1 MB, or tighter).
- [ ] Routes lazy loaded; heavy below-the-fold components behind `@defer`.
- [ ] Preloading strategy chosen consciously.
- [ ] No whole-library imports; CommonJS warnings addressed; moment/lodash replaced.
- [ ] `NgOptimizedImage` with `width`/`height`; LCP image has `priority`.
- [ ] Fonts self-hosted, `font-display: swap`, critical font preloaded.
- [ ] Critical CSS inlined (default); no render-blocking third-party scripts.
- [ ] SSR/prerender for public content pages; hydration and HTTP transfer cache enabled.
- [ ] Compression (Brotli), CDN, long-lived caching for hashed files.
- [ ] Service worker if offline/repeat-load speed matters.

Runtime:

- [ ] OnPush on all components (default in v22) and state in signals; consider zoneless.
- [ ] `@for` with a stable `track`; no heavy method calls in templates; pure pipes or `computed`.
- [ ] Big lists virtualized or paginated.
- [ ] High-frequency events outside the zone or via signals only.
- [ ] CPU-heavy work in a web worker or chunked.
- [ ] Subscriptions/timers/listeners cleaned up (`takeUntilDestroyed`, `DestroyRef`).
- [ ] No request waterfalls; cancellation and debouncing for user-driven requests.
- [ ] Profile with Angular DevTools and the Performance panel after significant changes.

Common mistakes:

| Mistake | Effect |
| --- | --- |
| Optimizing without measuring | Wasted effort, more complexity |
| Measuring `ng serve` | Misleading (dev mode, no minification) |
| `import()` target also statically imported | Lazy chunk collapses into main bundle |
| `track $index` on a reordered list | Needless DOM updates |
| `@defer` on the LCP element | Worse LCP |
| Missing `width`/`height` on images | Layout shift (CLS) |
| Huge `SharedModule`/barrel imported everywhere | Bloated initial bundle |
| Leaving `console.log` and verbose logging in hot paths | Runtime cost |
| Setting signals in `effect()` loops | Extra render passes |

---

## Quick Cheat Sheet

```
Measure:      Lighthouse (prod build, mobile), Angular DevTools Profiler, Chrome Performance panel
Bundles:      ng build --stats-json -> esbuild.github.io/analyze ; source-map-explorer
Budgets:      angular.json "budgets": initial 500kB warn / 1MB error
Lazy routes:  loadComponent: () => import('./x')   loadChildren: () => import('./x.routes')
Preload:      provideRouter(routes, withPreloading(PreloadAllModules | CustomStrategy))
Defer:        @defer (on viewport; prefetch on idle) { } @placeholder { } @loading { } @error { }
CD:           OnPush + signals + zoneless ; runOutsideAngular for noisy events
Lists:        @for (x of xs; track x.id) ; cdk-virtual-scroll-viewport for huge lists
Templates:    no heavy methods; pure pipe | computed() | @let
Images:       <img ngSrc width height priority> ; fill + sizes ; image loader
Fonts:        self-host woff2, font-display: swap, preload critical, preconnect origins
Leaks:        takeUntilDestroyed(), DestroyRef.onDestroy, async pipe, toSignal
Workers:      ng generate web-worker name ; new Worker(new URL('./x.worker', import.meta.url))
SSR:          provideClientHydration(withEventReplay()) ; @defer (hydrate on viewport)
Cache:        outputHashing all + immutable headers ; @angular/pwa service worker
Builder:      @angular/build:application (esbuild + Vite dev server)
```

---

## Practice Questions

**1. Why must performance be measured on a production build rather than `ng serve`?**

<details>
<summary>Answer</summary>

The dev build is unminified, has no tree shaking or budgets, includes dev-only checks (such as the `checkNoChanges` pass, extra warnings, source maps) and uses the dev server's behaviour, so its timings and bundle sizes do not reflect what users get. A production build (`ng build`) served statically, with throttling, gives representative numbers.

</details>

**2. How do you find out what is making your initial bundle large, and what do you do about what you find?**

<details>
<summary>Answer</summary>

Run `ng build --stats-json` and load the stats into the esbuild bundle analyzer (or use `source-map-explorer` with source maps). Look for large libraries or duplicates in the initial chunk. Fix by lazy loading routes (`loadComponent`/`loadChildren`), moving heavy components behind `@defer`, switching to ES-module/lighter libraries, importing per function and removing unused code. Enforce limits with budgets.

</details>

**3. What is the difference between `loadComponent` and `loadChildren`, and what can silently break lazy loading?**

<details>
<summary>Answer</summary>

`loadComponent` lazily loads one standalone component for a route; `loadChildren` lazily loads a child `Routes` array (or legacy NgModule) for a feature area. Lazy loading silently breaks if the lazy code is also imported statically somewhere that is part of the main bundle (including via a barrel file or `imports: []`), because the bundler then includes it in the initial chunk.

</details>

**4. Explain `@defer` with `@placeholder`, `@loading` and triggers. When should you not defer something?**

<details>
<summary>Answer</summary>

`@defer` lazy loads the components, directives and pipes inside the block into a separate chunk and renders them when a trigger fires (`on idle`, `on viewport`, `on interaction`, `on hover`, `on timer`, `when expr`, `on immediate`), optionally prefetching earlier. `@placeholder` is shown before the trigger, `@loading` while downloading, `@error` on failure. Do not defer above-the-fold content that determines LCP, and give placeholders the final dimensions to avoid layout shift.

</details>

**5. Compare a method call, a pure pipe and `computed()` for deriving a value used in a template.**

<details>
<summary>Answer</summary>

A plain method call re-executes on every change detection pass of the component (Eager strategy), so it is costly for non-trivial work. A pure pipe re-runs only when its input value or reference changes. A `computed()` is memoized and re-runs only when one of the signals it reads changes. Prefer `computed` for state derived in the class and pure pipes for reusable formatting.

</details>

**6. What does `track` do in `@for`, and why is `track $index` sometimes harmful?**

<details>
<summary>Answer</summary>

`track` gives Angular an identity for each item so it can reuse, move and update DOM nodes instead of recreating them when the collection changes. `track $index` ties identity to position, so when items are inserted, removed or reordered every shifted row gets updated or re-bound, and component state can end up on the wrong item. A stable unique id is best.

</details>

**7. Which problems does `NgOptimizedImage` address and what must you provide?**

<details>
<summary>Answer</summary>

It sets lazy loading and async decoding, lets you mark the LCP image with `priority` (high fetch priority, preload), generates `srcset` with an image loader, and warns about missing preconnects or oversize images. You must use `ngSrc` instead of `src`, give `width` and `height` (or `fill` with a positioned parent) to prevent layout shift, and optionally configure an image loader/CDN and `sizes`.

</details>

**8. When would you use CDK virtual scrolling and what does it require?**

<details>
<summary>Answer</summary>

For very long lists (thousands of rows) where rendering every item is too expensive. `cdk-virtual-scroll-viewport` renders only visible items plus a buffer using `*cdkVirtualFor`. It requires a fixed-height viewport and, for the standard strategy, a fixed `itemSize`; variable heights need an autosize or custom strategy. Pagination or infinite scrolling are alternatives.

</details>

**9. How do you prevent memory leaks from subscriptions, timers and event listeners in a component?**

<details>
<summary>Answer</summary>

Use the `async` pipe or `toSignal` for templates, `takeUntilDestroyed()` (in an injection context, or with a `DestroyRef`) for manual subscriptions, and `DestroyRef.onDestroy` (or `ngOnDestroy`) to clear intervals/timeouts, remove `window`/`document` listeners and destroy third-party widgets. Verify with heap snapshots looking for detached DOM nodes and growing instance counts.

</details>

**10. Which build and delivery settings help repeat visits, and how do they relate to hashed file names?**

<details>
<summary>Answer</summary>

`outputHashing: all` puts content hashes in file names so JS, CSS and assets can be served with long-lived immutable `Cache-Control` while `index.html` is served `no-cache` so new deployments are picked up. Add Brotli/gzip compression, a CDN, and optionally the Angular service worker (`ng add @angular/pwa`, `provideServiceWorker`) with asset and data groups for instant repeat loads and offline support.

</details>
