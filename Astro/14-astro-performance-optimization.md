# Astro Performance Optimization

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [The Performance Model of Astro](#1-the-performance-model-of-astro)
2. [The Zero-JavaScript Baseline](#2-the-zero-javascript-baseline)
3. [Choosing Client Directives](#3-choosing-client-directives)
4. [Avoiding Hydration Altogether](#4-avoiding-hydration-altogether)
5. [Measuring and Analyzing the Bundle](#5-measuring-and-analyzing-the-bundle)
6. [Prefetching and View Transitions](#6-prefetching-and-view-transitions)
7. [Image Optimization](#7-image-optimization)
8. [Font Optimization](#8-font-optimization)
9. [CSS Strategy and HTML Output](#9-css-strategy-and-html-output)
10. [Compression and Caching Headers](#10-compression-and-caching-headers)
11. [Route Caching and ISR-like Patterns](#11-route-caching-and-isr-like-patterns)
12. [Third-Party Scripts and Partytown](#12-third-party-scripts-and-partytown)
13. [Server Islands for Mixed Static and Dynamic Pages](#13-server-islands-for-mixed-static-and-dynamic-pages)
14. [Core Web Vitals](#14-core-web-vitals)
15. [Lighthouse and Continuous Measurement](#15-lighthouse-and-continuous-measurement)
16. [Performance Checklist and Common Mistakes](#16-performance-checklist-and-common-mistakes)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. The Performance Model of Astro

Most front-end frameworks send a JavaScript application to the browser and build the page there. Astro inverts that: **render to HTML on the server (at build time or per request) and send JavaScript only for the parts that need it**.

| Cost | Typical SPA | Astro default |
|---|---|---|
| HTML | Empty shell | Complete document |
| JavaScript | Framework runtime + app code for every page | None unless you opt in |
| Hydration | Whole page | Only the "islands" you mark with `client:*` |
| First contentful paint | After JS runs | As soon as HTML and CSS arrive |

The versions in these notes: `astro` 7.5.2 (Vite 8.4 and Rolldown 1.5 underneath, verified with `npm ls`), `@astrojs/node` 11.2.1, `@astrojs/react` 7.1.0, `@astrojs/sitemap` 3.7.8. All numbers below come from real builds on Node 24.16.0 (Node 22.22.3 was rejected by `astro@7.5.2`, which needs `>=22.23.4`).

The performance workflow has four steps and the rest of this note follows it:

1. Start with the zero-JS baseline.
2. Add interactivity only where needed, and pick the cheapest directive.
3. Optimize assets (images, fonts, CSS) and delivery (compression, caching).
4. Measure with real tools and keep the numbers in CI.

---

## 2. The Zero-JavaScript Baseline

A page with only Astro components and plain HTML produces no JavaScript file at all. Here is a real build of a one-page project:

```astro
---
---
<html><head><title>Zero JS</title></head><body><h1>Zero JS</h1><p>Hello</p></body></html>
<style>h1{color:red}</style>
```

Build output (`find dist -type f`, favicons omitted):

```text
dist/index.html
```

and the HTML was 254 bytes, with the CSS inlined in a `<style>` tag:

```html
<!DOCTYPE html>
<html data-astro-cid-lcdefpme><head><title>Zero JS</title><style>h1[data-astro-cid-lcdefpme]{color:red}
</style></head><body data-astro-cid-lcdefpme><h1 data-astro-cid-lcdefpme>Zero JS</h1><p data-astro-cid-lcdefpme>Hello</p></body></html>
```

Things that **are** free in Astro and do not need JavaScript:

- Layouts, components, slots, loops, conditionals (rendered on the server).
- Markdown and MDX rendering.
- Scoped CSS (the `data-astro-cid-*` attributes).
- Forms using Astro Actions with a normal HTML `<form method="POST">`.
- Image optimization (done at build).
- Tabs, accordions, dialogs, tooltips using the HTML disclosure element (`details` with `summary`), `<dialog>`, the Popover API and CSS (`:target`, `:has()`).

### What silently adds JavaScript

| Feature | JavaScript shipped | Measured in the capstone |
|---|---|---|
| `<ClientRouter />` (view transitions) | Router script on every page | `ClientRouter...js` 14,585 B raw, 5,061 B gzip |
| `data-astro-prefetch` or `prefetch` config | Prefetch script | `prefetch...js` 2,482 B raw, 1,148 B gzip |
| A React island | React DOM + the component | `client...js` 211,945 B raw, 65,506 B gzip; `react...js` 7,890 B raw; the component itself 659 B raw |
| A plain `<script>` in a component | Bundled and deduplicated, loaded as `type="module"` | Your own size |

The surprising lesson from the capstone: the blog post page has no island at all, but it still loads `ClientRouter` (5 KB gzip) because the layout includes view transitions. That is a deliberate trade-off; if you do not need animated navigation, remove `<ClientRouter />` from the layout and every content page is JavaScript free.

Real check:

```bash
curl -s http://127.0.0.1:4403/blog/hello-astro/ | grep -o '<script[^>]*>' 
# <script type="module" src="/_astro/ClientRouter.astro_astro_type_script_index_0_lang.D5gNiq40.js">
# <script type="module" src="/_astro/page.DgtqJAkT.js">
# <script type="application/ld+json">
```

`application/ld+json` is data, not executed code.

---

## 3. Choosing Client Directives

A framework component renders to static HTML on the server by default. A `client:*` directive adds hydration.

| Directive | Hydrates | Use for |
|---|---|---|
| (none) | Never | Anything that does not need event handlers; most components |
| `client:load` | Immediately on page load | Above-the-fold interactive UI (navigation menu, a search box the user will use right away) |
| `client:idle` | When the browser is idle (`requestIdleCallback`) | Lower-priority UI such as a chat button |
| `client:visible` | When the element enters the viewport (`IntersectionObserver`) | Below-the-fold widgets: comments, carousels, maps |
| `client:media="(max-width: 50em)"` | When the media query matches | Mobile menu |
| `client:only="react"` | Only in the browser, never server-rendered | Components that need `window` or `localStorage` at render time |
| `server:defer` | Not hydration: a server island (section 13) | Personalized or slow fragments |

### Decision flow

1. Can the component be a plain `.astro` component plus a small `<script>`? Do that.
2. Does the user interact with it above the fold? `client:load`.
3. Is it below the fold? `client:visible`.
4. Is it useful but not urgent? `client:idle`.
5. Does it only apply to some screen sizes? `client:media`.
6. Does it break in SSR? `client:only` (with the cost of an empty space until it loads, which can hurt layout shift, so reserve space with CSS).

```astro
---
import Comments from "../components/Comments.tsx";
import MobileMenu from "../components/MobileMenu.tsx";
import LikeButton from "../components/LikeButton.tsx";
---
<MobileMenu client:media="(max-width: 48em)" />
<LikeButton client:load initial={0} />
<Comments client:visible postId="42" />
```

### What the HTML looks like

Real output for `<LikeButton client:load initial={0} />` (the capstone home page):

```html
<astro-island uid="ZNVsrK" prefix="r1" component-url="/_astro/LikeButton.BQ3HeiaL.js"
  component-export="default" renderer-url="/_astro/client.CuZT3KnT.js"
  props="{&quot;initial&quot;:[0,0]}" ssr client="load" opts="{&quot;name&quot;:&quot;LikeButton&quot;,...">
```

Notice the server-rendered button is already inside the island, so the user sees it before hydration finishes. `props` are serialized into the HTML, so large props make the page larger; pass IDs and fetch data on the client when the data is big.

### The cost of the framework runtime

The first React island on a page pulls the React DOM runtime (65 KB gzip in the capstone). The second island reuses it. Consequences:

- One small React island costs far more than its own code. If you have a single tiny interaction, vanilla JS in a `<script>` is smaller by an order of magnitude.
- Pick **one** UI framework for most islands. Mixing React, Vue and Svelte means shipping three runtimes.
- Preact (`@astrojs/preact`, 6.1.7 on npm) has a much smaller runtime than React for simple widgets, with a `compat` mode for React libraries.

### Sharing state between islands without a framework

Use nanostores or custom events instead of wrapping everything in one big island; each island stays small and independently hydrated.

### Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| `client:load` on everything | Page behaves like an SPA | Default to `client:visible` or `client:idle` |
| `client:only` for content | No HTML for crawlers or users until JS runs | Use SSR + hydration for content |
| Huge props | Large HTML | Pass IDs |
| A layout shift when an island appears | Poor CLS | Reserve `min-height`/`aspect-ratio` |

---

## 4. Avoiding Hydration Altogether

Before reaching for an island, check whether the platform already does the job.

### A plain script (bundled, no framework)

```astro
<button id="theme" type="button">Toggle theme</button>

<script>
  const btn = document.getElementById("theme");
  btn?.addEventListener("click", () => {
    document.documentElement.classList.toggle("dark");
    localStorage.setItem("dark", String(document.documentElement.classList.contains("dark")));
  });
</script>
```

Astro bundles and deduplicates this script, adds `type="module"`, and it can use TypeScript and `import`. It is a few hundred bytes.

### Web Components

Custom elements are a good fit for small reusable widgets:

```astro
<like-counter data-endpoint="/api/like"><button>Like</button> <span>0</span></like-counter>
<script>
  class LikeCounter extends HTMLElement {
    connectedCallback() {
      const btn = this.querySelector("button")!;
      const out = this.querySelector("span")!;
      btn.addEventListener("click", async () => {
        const res = await fetch(this.dataset.endpoint!, { method: "POST" });
        out.textContent = String((await res.json()).likes);
      });
    }
  }
  customElements.define("like-counter", LikeCounter);
</script>
```

This replaces a 65 KB React runtime with about 400 bytes for the capstone's like button. The trade-off is a different authoring style; for complex stateful UI a framework island is still the better tool.

### HTML and CSS only

| Need | No-JS solution |
|---|---|
| Accordion | The native disclosure element (`details` + `summary`) |
| Modal | `<dialog>` with `showModal()` (tiny script) or `popover` attribute |
| Tabs | Radio inputs + `:checked`, or anchors + `:target` |
| Sticky header, scroll snap, smooth scroll | CSS |
| Form validation | HTML constraint attributes |
| Form submission | Astro Actions with a plain `<form>`, enhanced optionally |

### Rendering on the server instead of the client

Anything that formats dates, filters a list or reads from a CMS belongs in the `---` frontmatter, not in a client component. The capstone formats dates with `Intl.DateTimeFormat` inside `.astro` files; the browser never sees that code.

---

## 5. Measuring and Analyzing the Bundle

### Start with the build output

```bash
npx astro build
ls -l dist/client/_astro         # with the Node adapter; dist/_astro for static
for f in dist/client/_astro/*.js; do echo "$(gzip -c $f | wc -c) gz $f"; done
```

Real output from the capstone:

```text
  14585 ClientRouter.astro_astro_type_script_index_0_lang.D5gNiq40.js
    659 LikeButton.BQ3HeiaL.js
 211945 client.CuZT3KnT.js
     47 page.DgtqJAkT.js
   2482 prefetch.CRCDHcJO.js
   7890 react.rjRWtcm9.js

5061 gz ClientRouter...js
 468 gz LikeButton...js
65506 gz client...js
  84 gz page...js
1148 gz prefetch...js
3026 gz react...js
```

Files are content-hashed (`client.CuZT3KnT.js`), so they can be cached forever (section 10).

### Per-page transfer size

HTML sizes from the running server:

| Page | HTML bytes |
|---|---|
| `/` (SSR, includes the island markup) | 10,986 |
| `/blog/` | 5,514 |
| `/blog/hello-astro/` | 6,048 |

### Visualizing the bundle

Astro 7 uses Vite 8 with Rolldown. A visualizer plugin can be added through the `vite` config:

```js
// astro.config.mjs
import { defineConfig } from "astro/config";
import { visualizer } from "rollup-plugin-visualizer";

export default defineConfig({
  vite: {
    plugins: [visualizer({ filename: "stats.html", gzipSize: true, brotliSize: true })],
  },
});
```

`rollup-plugin-visualizer` is at 7.3.0 on npm. Whether it works unmodified with Rolldown-based builds was **not verified locally**; if it fails, `npx vite-bundle-visualizer` or inspecting the output with `source-map-explorer` are alternatives. The built-in `dist/` listing above is usually enough for an Astro site because the bundles are tiny.

### Reading the result

Ask three questions for each large file:

1. Which island imported it? (The island's file name appears in `component-url`.)
2. Is it a framework runtime (React DOM, Vue)? Then consider replacing the island with a script or Preact.
3. Is it a big library imported for one function (moment, lodash)? Replace with `Intl`, native methods or `lodash-es` cherry-picks.

### Controlling chunk output

```js
export default defineConfig({
  build: {
    assets: "_assets",        // folder for hashed assets (default "_astro")
    inlineStylesheets: "auto", // see section 9
    concurrency: 2,            // parallel page rendering during build
  },
});
```

`build.concurrency` trades build speed for memory; leave it at `1` on tiny CI machines.

---

## 6. Prefetching and View Transitions

Prefetching downloads the HTML of a link before the user clicks it, making navigations feel instant.

### Configuration (verified against `astro@7.5.2` types)

```js
export default defineConfig({
  prefetch: {
    prefetchAll: false,        // true = prefetch every link on the site
    defaultStrategy: "hover",  // "tap" | "hover" | "viewport" | "load"
  },
});
```

Opt links in with an attribute (the capstone header does this):

```html
<a href="/blog/" data-astro-prefetch>Blog</a>
<a href="/pricing/" data-astro-prefetch="viewport">Pricing</a>
<a href="/big-report/" data-astro-prefetch="false">Skip prefetch</a>
```

| Strategy | When it prefetches | Notes |
|---|---|---|
| `tap` | On `mousedown`/`touchstart` | Cheapest, small gain |
| `hover` | On hover or keyboard focus | Good default for desktop. On mobile falls back to `tap` |
| `viewport` | When the link enters the viewport | More requests; good for primary calls to action |
| `load` | When the page loads | Use for 1-2 critical next pages only |

Prefetching respects `Save-Data` and slow connections (it is disabled when the browser reports that the user wants to save data). Prefetching **SSR pages** can trigger server work and side effects; do not prefetch URLs that log out, mutate state or are expensive.

You can also prefetch in code:

```ts
import { prefetch } from "astro:prefetch";
prefetch("/checkout/", { ignoreSlowConnection: false, eagerness: "moderate" });
```

The installed types (`astro/dist/prefetch/index.d.ts`) define `PrefetchOptions` as `{ ignoreSlowConnection?: boolean; eagerness?: 'immediate' | 'eager' | 'moderate' | 'conservative' }`. The `eagerness` values map to the Speculation Rules API levels when the browser supports them. By default the slow-connection check (`navigator.connection.saveData` and `effectiveType`, both referenced in the prefetch source) skips prefetching.

### `experimental.clientPrerender`

The installed types list `experimental.clientPrerender`, which uses the Speculation Rules API to prerender (not just fetch) links in supporting browsers. It is an **experimental flag**: its behavior may change in any minor release. Try it on a sample page, measure, and keep it behind a feature check.

### View transitions

`<ClientRouter />` turns navigation into a client-side swap with animations. It improves perceived speed (no full reload, shared header stays) but costs 5 KB gzip and changes script lifecycle (page scripts run once per navigation unless you use `astro:page-load`). Use it when you want app-like transitions; skip it for pure content sites. The browser-native cross-document view transition CSS (`@view-transition { navigation: auto; }`) gives simple fades without JavaScript in supporting browsers.

---

## 7. Image Optimization

Images are usually the largest bytes on a page. Astro's `<Image />` and `<Picture />` components (from `astro:assets`) process local images at build time with `sharp`.

```astro
---
import { Image, Picture } from "astro:assets";
import hero from "../assets/hero.jpg";
---
<Image src={hero} alt="A mountain at sunrise" widths={[400, 800, 1200]} sizes="(max-width: 800px) 100vw, 800px" />
<Picture src={hero} formats={["avif", "webp"]} alt="A mountain at sunrise" />
```

What you get:

- Correct `width` and `height` attributes (prevents layout shift, good for CLS).
- Modern formats (`webp` by default; `avif` via `formats`).
- `loading="lazy"` and `decoding="async"` by default.
- Hashed, cacheable output files in `_astro`.

### Responsive images (verified config keys)

The installed config types contain `image.layout`, `image.responsiveStyles`, `image.objectFit`, `image.objectPosition` and `image.breakpoints`. With a layout configured, Astro generates `srcset` and `sizes` for you:

```js
export default defineConfig({
  image: {
    layout: "constrained",   // "constrained" | "fixed" | "full-width" | "none"
    responsiveStyles: true,
  },
});
```

```astro
<Image src={hero} alt="..." layout="constrained" width={800} height={450} />
```

### LCP images: do not lazy-load them

The largest image above the fold (the "LCP element") should be loaded eagerly with high priority:

```astro
<Image src={hero} alt="..." loading="eager" fetchpriority="high" />
```

Every other image should stay lazy.

### Remote images

For remote images, set `width` and `height` or allow `inferSize`, and list the hosts you trust:

```js
export default defineConfig({
  image: {
    domains: ["images.unsplash.com"],
    remotePatterns: [{ protocol: "https", hostname: "**.cdn.example.com" }],
  },
});
```

Remote images in Markdown or at runtime in SSR are optimized by the built-in endpoint, which uses CPU on your server. For high-traffic sites put an image CDN (Cloudflare Images, Cloudinary, imgix) in front, or configure an adapter-provided image service.

### Services and limits

| Setting | Purpose |
|---|---|
| `image.service` | Choose the processing service (the default is sharp). `astro/assets/services/noop` skips processing |
| `image.service.config.limitInputPixels` | Protect the build from huge images |
| `image.dangerouslyProcessSVG` | Opt in to rasterizing SVGs |
| `image.endpoint` | Route used for on-demand optimization |

For SVGs that are icons, inline them (or use a sprite) instead of rasterizing; the `experimental.svgOptimizer` flag exists in the installed types for optimizing SVG components, but treat it as experimental.

The images note (08) covers `astro:assets` in detail.

---

## 8. Font Optimization

Web fonts block text rendering and cause layout shift if loaded naively. Astro 6+ has a built-in Fonts API (`fonts` in the config, the `<Font />` component from `astro:assets`) that downloads fonts at build time, self-hosts them, generates `@font-face` and a metric-adjusted fallback so the swap does not shift the layout.

### Verified build

Config:

```js
import { defineConfig, fontProviders } from "astro/config";

export default defineConfig({
  fonts: [
    {
      provider: fontProviders.google(),
      name: "Inter",
      cssVariable: "--font-inter",
      weights: [400, 700],
      fallbacks: ["sans-serif"],
    },
  ],
});
```

Page:

```astro
---
import { Font } from "astro:assets";
---
<html>
  <head><Font cssVariable="--font-inter" preload /></head>
  <body style="font-family: var(--font-inter)"><h1>Fonts</h1></body>
</html>
```

Real build log and files:

```text
[assets] Copying fonts (2 files)...
dist/_astro/fonts/37d4781ecd284b3b.woff2
dist/_astro/fonts/bf8887ab33ce7a1e.woff2
```

and the HTML began with generated rules such as:

```css
@font-face{font-family:Inter-a05f91243b801f67;src:url("/_astro/fonts/bf8887ab33ce7a1e.woff2") format("woff2");font-display:swap;unicode-range:U+0000-00FF,...;font-weight:400;font-style:normal;}
@font-face{font-family:"Inter-a05f91243b801f67 fallback: Arial";src:local("Arial");font-display:swap;...size-adjust...}
```

Two takeaways from the real output:

1. The font files come **from your own domain** (`/_astro/fonts/...`), not from Google at runtime. That removes a third-party connection and the privacy concern.
2. Both normal and italic styles were emitted (4 `@font-face` rules for 2 weights) because the default `styles` include `italic`. Set `styles: ["normal"]` if you never use italics, to avoid downloading unused files.

### Font options worth knowing

| Option | Purpose |
|---|---|
| `provider` | `fontProviders.google()`, `fontsource()`, `bunny()`, `fontshare()`, `adobe()`, `googleicons()`, `local()`, `npm()` (the keys of `fontProviders` in the installed package), or a custom provider |
| `weights`, `styles`, `subsets`, `formats` | Limit what is downloaded (use `formats: ["woff2"]`) |
| `display` | `font-display` (default `swap`) |
| `fallbacks` | Generic fallback list for the font stack |
| `optimizedFallbacks` | Generate a size-adjusted fallback (default on) |
| `unicodeRange` | Split by script to avoid downloading unused glyphs |
| `<Font preload />` | Adds `<link rel="preload">` for the files used on the page |

Only preload fonts used above the fold, and only the weights you really need; every preload competes with the LCP image.

### Other font rules

- Prefer **variable fonts** when you use 3+ weights.
- Subset to the languages you support.
- Never use more than 2 families on a performance-critical page.
- System font stacks (`system-ui, sans-serif`) are free and fast; consider them for body text.

---

## 9. CSS Strategy and HTML Output

### Scoped CSS ships only what a page uses

Each `.astro` component's `<style>` is scoped (via `data-astro-cid-*` attributes) and included only on pages that render the component. Dead styles do not accumulate.

### `build.inlineStylesheets`

Real experiment with the one-page project above:

| Setting | Files in `dist` | HTML bytes |
|---|---|---|
| `"auto"` (default) | `index.html` only (small CSS inlined) | 254 |
| `"always"` | `index.html` only | 254 |
| `"never"` | `index.html` + `_astro/index.BkcuV1Gg.css` and a `<link rel="stylesheet">` | 257 |

`auto` inlines stylesheets smaller than Vite's asset inline limit (about 4 KB) and links larger ones. Why it matters:

- Inlined CSS removes a render-blocking request (good for first paint on the first visit).
- Linked CSS is cached across pages (better for repeat visits and sites with large shared CSS).

For sites where every page shares one 30 KB stylesheet, `"never"` plus long cache headers is often better; for small marketing sites `"always"` is often better. Measure both.

### `compressHTML`

`compressHTML` (default `true`) minifies the HTML output (collapses whitespace). In the tiny test, turning it off changed the file from 254 to 255 bytes because Astro's compiler already emits compact markup, but on real pages with many components the gap is larger. Leave it on.

### Tailwind and utility CSS

Use the Vite plugin version, `@tailwindcss/vite`. The old `@astrojs/tailwind` integration (6.0.2 on npm) lists Astro 3 to 5 as peer dependencies and is not meant for Astro 7. Tailwind scans your files and generates only the classes you use, so the stylesheet stays small.

### Avoid CSS-in-JS in islands

Runtime CSS-in-JS libraries (styled-components, Emotion) add JavaScript and slow hydration. Prefer scoped `.astro` styles, CSS modules or Tailwind.

### Critical rendering path tips

- Put `<link rel="preload">` only for the LCP image and key font.
- Do not `@import` CSS inside CSS (it serializes requests).
- Keep `<head>` scripts `defer`/`type="module"` (Astro does this).
- Use `<link rel="preconnect">` for unavoidable third-party origins (image CDN, analytics).

---

## 10. Compression and Caching Headers

### What the Node adapter does (real headers)

From the capstone server on port 4403:

```text
GET /_astro/LikeButton.BQ3HeiaL.js
  Cache-Control: public, max-age=31536000, immutable

GET /blog/
  Cache-Control: public, max-age=0
  Last-Modified: Thu, 17 Dec 2026 12:01:22 GMT
  ETag: W/"158a-1a283e0e0e7"
```

So `@astrojs/node` 11.2.1 gives hashed assets a one-year immutable cache automatically and prerendered HTML an ETag with revalidation (`max-age=0`), which is the right default: HTML must be revalidated, assets never change under the same name.

(A `HEAD` request with `curl -I` showed `max-age=0` on the asset because the header is only set when the file is actually streamed. Use `curl -s -D - -o /dev/null URL` to see the real GET headers.)

### Compression

A request with `Accept-Encoding: gzip` to the Node server returned `Content-Length: 211945` and no `Content-Encoding` header, so **the Node adapter does not compress responses**. Compress at the edge instead:

| Where | How |
|---|---|
| CDN (Cloudflare, Netlify, Vercel) | Automatic Brotli/gzip |
| nginx in front of Node | `gzip on; gzip_types text/css application/javascript image/svg+xml application/json;` (Brotli needs `ngx_brotli`) |
| Build-time | Pre-compress with `astro-compress` (2.4.4 on npm) or a CI step, serve `.br` files from nginx with `brotli_static on` |

Impact for the numbers above: `client.CuZT3KnT.js` goes from 211,945 B to 65,506 B with gzip, a 69 percent reduction. Brotli is typically 15 to 20 percent smaller than gzip. (Brotli and nginx settings are not run locally in these notes.)

### Cache policy cheat sheet

| Resource | Header |
|---|---|
| `/_astro/*` hashed files | `public, max-age=31536000, immutable` (already set) |
| HTML (static) | `public, max-age=0, must-revalidate` or a short CDN TTL with revalidation |
| HTML (SSR, personalized) | `private, no-store` |
| HTML (SSR, shared) | `public, s-maxage=60, stale-while-revalidate=300` |
| Images in `public/` (not hashed) | `public, max-age=86400` or rename with a version |
| API responses | Depends; add `ETag` for cheap revalidation |

### Setting headers yourself

In an endpoint or page:

```ts
export const GET: APIRoute = () =>
  new Response(JSON.stringify(data), {
    headers: { "Content-Type": "application/json", "Cache-Control": "public, s-maxage=60, stale-while-revalidate=300" },
  });
```

In `.astro` pages: `Astro.response.headers.set("Cache-Control", "public, s-maxage=60")`.

For static hosts use their config: `public/_headers` on Netlify/Cloudflare Pages, `vercel.json` `headers` on Vercel (see the deployment note). The Node adapter also has a `staticHeaders` option for prerendered pages (see its README; not run here).

### Common mistake

Setting `immutable` on files that are not hashed (everything in `public/`). Visitors keep the old file forever. Only hashed build output is safe for immutable caching.

---

## 11. Route Caching and ISR-like Patterns

Incremental Static Regeneration (ISR) serves a pre-rendered page and rebuilds it in the background when it is stale. Astro does not have one single ISR feature; you combine tools depending on the host.

### 1. Static build plus webhook rebuild

The simplest and most reliable: build statically; a CMS webhook triggers a new deploy (Netlify build hook, Vercel deploy hook, GitHub Actions `repository_dispatch`). Build time scales with page count, so also consider `experimental.incrementalBuild` (listed in the installed types, experimental).

### 2. On-demand rendering with CDN caching

Render on demand and let the CDN keep the result:

```astro
---
export const prerender = false;
Astro.response.headers.set("Cache-Control", "public, s-maxage=300, stale-while-revalidate=3600");
const products = await fetch("https://api.example.com/products").then((r) => r.json());
---
```

Cloudflare, Netlify and Vercel honor `s-maxage` and `stale-while-revalidate` at the edge; this is ISR in practice.

### 3. Built-in route caching (new in Astro 7.0)

The installed `astro@7.5.2` config types document `cache` and `routeRules` (`@version 7.0.0`): a platform-agnostic API for caching SSR responses with pluggable providers. I verified it with the in-memory provider:

```js
// astro.config.mjs
import { defineConfig, memoryCache } from "astro/config";
import node from "@astrojs/node";

export default defineConfig({
  output: "server",
  adapter: node({ mode: "standalone" }),
  cache: { provider: memoryCache() },
  routeRules: { "/slow": { maxAge: 30, swr: 60, tags: ["slow"] } },
});
```

```astro
---
// src/pages/slow.astro
Astro.cache.set({ maxAge: 30 });   // per-request override (also context.cache in endpoints/middleware)
---
```

Two sequential requests to a running server:

```text
HTTP/1.1 200 OK
x-astro-cache: MISS
<p id="t">2026-12-17T11:59:59.918Z</p>
--
HTTP/1.1 200 OK
x-astro-cache: HIT
<p id="t">2026-12-17T11:59:59.918Z</p>
```

The timestamp did not change on the second request: it was served from the cache. Key points:

| Feature | Detail |
|---|---|
| Options | `maxAge` (seconds fresh), `swr` (stale-while-revalidate seconds), `tags` (for invalidation), `etag`, `lastModified` |
| Per-route | `routeRules` with the same `[param]` and `[...rest]` syntax as file routing |
| Per-request | `Astro.cache.set(...)`, `context.cache.set(...)`, `Astro.cache.set(false)` to opt out |
| Invalidation | `await Astro.cache.invalidate({ tags: ["products"] })` (requires a provider) |
| Dev | The object exists but does no caching (`cache.enabled` is `false`) |
| Providers | `memoryCache()` is per process and lost on restart; adapters (Vercel, Netlify, Cloudflare) can supply CDN-backed providers |

The in-memory provider is fine for one Node process and demos, but with several replicas each has its own cache. For multi-instance deployments use a CDN-backed provider from your adapter. I only verified the in-memory provider.

### 4. Cache expensive work inside the app

```ts
const cache = new Map<string, { at: number; value: unknown }>();
export async function cached<T>(key: string, ttlMs: number, load: () => Promise<T>): Promise<T> {
  const hit = cache.get(key);
  if (hit && Date.now() - hit.at < ttlMs) return hit.value as T;
  const value = await load();
  cache.set(key, { at: Date.now(), value });
  return value;
}
```

Fine for a single process; otherwise use Redis.

### 5. Live content collections

For data that must be fresh but is read through the content API, `defineLiveCollection` with `getLiveCollection` fetches at request time (verified in the lab project, details in the advanced note). Combine it with route caching and `Astro.cache.set(entry)` so cache tags come from the data.

---

## 12. Third-Party Scripts and Partytown

Analytics, chat widgets, tag managers and ad scripts commonly cause the worst performance problems on an otherwise fast Astro site.

### Rules of thumb

1. Do you need it? Cookie-free, server-side or lightweight alternatives (Plausible, Umami, Cloudflare Web Analytics, server logs) are tiny.
2. Load after the page is interactive.
3. Isolate it: run it off the main thread or in an iframe.
4. Never put third-party code in the critical path of rendering.

### Plain loading strategies

```astro
<!-- Not bundled by Astro, kept as is -->
<script is:inline async defer src="https://analytics.example.com/script.js" data-site="abc"></script>
```

`is:inline` stops Astro from processing the tag. To delay until idle:

```astro
<script is:inline>
  window.addEventListener("load", () => {
    const s = document.createElement("script");
    s.src = "https://widget.example.com/chat.js";
    s.async = true;
    document.head.appendChild(s);
  });
</script>
```

### Partytown

Partytown (Builder.io) runs third-party scripts in a web worker so they cannot block the main thread. The integration is `@astrojs/partytown` (2.1.9 on npm):

```bash
npx astro add partytown
```

```js
// astro.config.mjs
import partytown from "@astrojs/partytown";

export default defineConfig({
  integrations: [
    partytown({ config: { forward: ["dataLayer.push"] } }),
  ],
});
```

```astro
<script type="text/partytown" src="https://www.googletagmanager.com/gtag/js?id=G-XXXX"></script>
<script type="text/partytown">
  window.dataLayer = window.dataLayer || [];
  function gtag(){ dataLayer.push(arguments); }
  gtag("js", new Date());
  gtag("config", "G-XXXX");
</script>
```

Caveats (documented by Partytown itself):

- Scripts that read or write the DOM heavily may break or become slower because each access is proxied.
- Cross-origin scripts need CORS headers or a reverse proxy.
- Behavior of Partytown with a given Astro 7 build was **not verified locally**; test your analytics events in the browser's network tab.

### Reverse-proxy analytics

Serve a third-party script from your own domain (`/stats.js` proxied to the vendor). It removes a DNS lookup and avoids some blockers, but check the vendor's terms.

### Common mistakes

| Mistake | Fix |
|---|---|
| A tag manager that loads ten more scripts | Audit what it loads, remove unused tags |
| Loading a chat widget on every page | Load on user intent (click a "Chat" button) |
| Using `client:load` islands to host a third-party embed | Use `loading="lazy"` iframes or `client:visible` |

---

## 13. Server Islands for Mixed Static and Dynamic Pages

A page is often 95 percent static (article text) and 5 percent personal (a user avatar, a price, a cart count). Rendering the entire page on demand just for that fragment wastes performance. **Server islands** (`server:defer`) let you cache the page and render only the dynamic component on the server later:

```astro
---
import Avatar from "../components/Avatar.astro";
---
<article>... static, cacheable content ...</article>

<Avatar server:defer>
  <div slot="fallback" class="avatar-skeleton"></div>
</Avatar>
```

- The page HTML (including the fallback) can be prerendered or cached by a CDN.
- The browser then requests the island from the server (`serverIslands.routePrefix` in config, default `/_server-islands/`), and it is swapped in.
- Server islands require an adapter.
- The component can read cookies and headers of the island request, so personalized content does not poison the page cache.

It is the Astro answer to "partial prerendering". Combine with `Cache-Control` on the island response if it is cacheable per user.

---

## 14. Core Web Vitals

Google's Core Web Vitals (thresholds for "good", 75th percentile of real users):

| Metric | Meaning | Good | How Astro helps | What you must do |
|---|---|---|---|---|
| LCP (Largest Contentful Paint) | When the main content is visible | 2.5 s or less | Server-rendered HTML, inlined small CSS | Eager + `fetchpriority="high"` on the hero image, preload the key font, serve through a CDN |
| INP (Interaction to Next Paint) | Responsiveness to clicks/keys | 200 ms or less | Little main-thread JS | Keep islands small, avoid long tasks, load third parties late |
| CLS (Cumulative Layout Shift) | Visual stability | 0.1 or less | `<Image>` sets width and height, font fallback metrics | Reserve space for islands, ads, embeds; avoid late-injected banners |

(FID was replaced by INP as a Core Web Vital in 2024.)

### Diagnosing each metric

| Symptom | Likely cause in an Astro site | Fix |
|---|---|---|
| High LCP | Hero image lazy-loaded; huge unoptimized image; render-blocking third-party CSS; slow TTFB from SSR | `loading="eager"`, `Picture` with avif/webp, route caching/CDN |
| High TTFB | On-demand render waiting on a slow API | Cache data, use route caching, stream or server islands |
| Poor INP | A big React island doing synchronous work | Split the island, use `client:visible`, memoize, move work to a web worker |
| CLS | Island mounts into zero-height container; web font swap; images without size | `min-height`, `size-adjust` fallbacks (the Fonts API does this), `<Image>` |

### Streaming

Astro streams HTML as components resolve. An `await` in the page frontmatter blocks the whole page. To show the shell early, move slow fetches into a child component (each `await` in a child streams after the parent's HTML already went out) or into a server island:

```astro
---
// Slow.astro
const data = await fetch("https://slow.example.com").then((r) => r.json());
---
<p>{data.value}</p>
```

```astro
<h1>Immediate</h1>
<Slow />   <!-- rendered when its fetch resolves; the head and h1 are already sent -->
```

### Real-user monitoring

Lab data (Lighthouse) is a proxy. Add `web-vitals` for field data:

```astro
<script>
  import { onLCP, onINP, onCLS } from "web-vitals";
  const send = (m) => navigator.sendBeacon("/api/vitals", JSON.stringify(m));
  onLCP(send); onINP(send); onCLS(send);
</script>
```

(`web-vitals` and the `/api/vitals` endpoint are illustrative, not run in these notes.)

---

## 15. Lighthouse and Continuous Measurement

### Running Lighthouse

```bash
npm run build
HOST=127.0.0.1 PORT=4403 npm start &       # the capstone server
npx lighthouse http://127.0.0.1:4403/ --only-categories=performance,seo,accessibility,best-practices \
  --chrome-flags="--headless" --output=json --output-path=./lh.json
```

Always test the **production build**, not `astro dev`: dev mode does not minify, includes the dev toolbar and Vite client, and reports misleading numbers. Lighthouse was **not run** for these notes, so no scores are quoted here.

### What to look at

1. Performance score and the four timings: FCP, LCP, TBT (a lab proxy for INP), CLS.
2. "Reduce unused JavaScript": usually points at framework runtimes or third parties.
3. "Properly size images" and "Serve images in next-gen formats": use `<Image>`/`<Picture>`.
4. "Eliminate render-blocking resources": inline small CSS, defer scripts.
5. SEO and accessibility audits (canonical, meta description, `alt`, labels, contrast).

### Lighthouse CI budget

```json
{
  "ci": {
    "collect": { "url": ["http://127.0.0.1:4403/", "http://127.0.0.1:4403/blog/"], "startServerCommand": "npm start", "numberOfRuns": 3 },
    "assert": {
      "assertions": {
        "categories:performance": ["error", { "minScore": 0.95 }],
        "largest-contentful-paint": ["error", { "maxNumericValue": 2500 }],
        "total-byte-weight": ["warn", { "maxNumericValue": 200000 }]
      }
    }
  }
}
```

Run with `npx @lhci/cli autorun` in CI (see the deployment note). It was not run locally.

### A free JavaScript budget test

You do not need Lighthouse to protect the main promise. A plain script can fail CI when a content page ships unexpected JS:

```bash
#!/usr/bin/env bash
set -euo pipefail
max=70000   # gzip bytes of JS allowed in dist/client/_astro
total=0
for f in dist/client/_astro/*.js; do total=$((total + $(gzip -c "$f" | wc -c))); done
echo "JS gzip total: $total"
[ "$total" -le "$max" ] || { echo "JS budget exceeded"; exit 1; }
```

For the capstone, the total is 5,061 + 468 + 65,506 + 84 + 1,148 + 3,026 = 75,293 bytes gzip, so this script would fail at 70,000 and pass at 80,000. The budget makes a regression (for example adding a second framework) visible immediately.

---

## 16. Performance Checklist and Common Mistakes

Checklist:

| Area | Item |
|---|---|
| JS | Content pages ship no framework runtime |
| JS | Every island uses the cheapest directive that works |
| JS | One UI framework per site |
| Images | `<Image>`/`<Picture>`, explicit sizes, hero is eager with high priority |
| Fonts | Fonts API, 2 weights or a variable font, `styles` trimmed, preload only above-the-fold fonts |
| CSS | No CSS-in-JS in islands; scoped styles; small CSS inlined |
| Delivery | Brotli/gzip enabled at the edge; hashed assets immutable; HTML revalidated |
| Rendering | Static where possible; route caching or CDN for SSR; server islands for dynamic fragments |
| Third parties | Audited, deferred, or off-main-thread |
| Monitoring | Lighthouse CI and real-user Core Web Vitals |

Common mistakes:

| Mistake | Why it hurts | Fix |
|---|---|---|
| Treating Astro as "React but faster" and hydrating everything | You recreate the SPA problem | Default to no hydration |
| Using `client:load` for a footer widget | Blocks the main thread early | `client:visible` |
| Measuring `astro dev` | Unminified, extra scripts | Measure `build` + `preview`/`start` |
| Lazy-loading the hero image | LCP delayed by hundreds of ms | `loading="eager"` + `fetchpriority="high"` |
| Preloading five fonts | Competes with LCP | Preload one or two |
| `Cache-Control: immutable` on non-hashed files | Stale assets for a year | Only on hashed output |
| No compression because "Node serves it" | 3x larger JS/CSS | Compress at nginx/CDN |
| Big JSON in island props | Heavy HTML | Pass IDs, fetch on the client |

---

## Quick Cheat Sheet

| Goal | Do this |
|---|---|
| Zero JS | Use `.astro` components only, no `client:*`, no `<ClientRouter />` |
| Interactive above the fold | `client:load` |
| Below the fold | `client:visible` |
| Low priority | `client:idle` |
| Mobile only | `client:media="(max-width: 48em)"` |
| Needs `window` | `client:only="react"` |
| Tiny interaction | `<script>` or a custom element, not a framework |
| Prefetch config | `prefetch: { prefetchAll: false, defaultStrategy: "hover" }` |
| Prefetch one link | `<a href="/x/" data-astro-prefetch="viewport">` |
| Optimized image | `<Image src={img} alt="" />`, hero: `loading="eager" fetchpriority="high"` |
| Self-hosted fonts | `fonts: [{ provider: fontProviders.google(), name, cssVariable }]` + `<Font cssVariable preload />` |
| CSS inlining | `build.inlineStylesheets: "auto" \| "always" \| "never"` |
| Minify HTML | `compressHTML: true` (default) |
| Asset caching | Hashed `/_astro/*` already immutable with `@astrojs/node` |
| Compression | Enable at CDN or nginx; Node adapter does not compress |
| Route caching | `cache: { provider: memoryCache() }`, `routeRules`, `Astro.cache.set({ maxAge, swr, tags })` |
| ISR-like | `Cache-Control: s-maxage=..., stale-while-revalidate=...` or build hooks |
| Dynamic fragment on static page | `<Component server:defer />` |
| Third-party scripts | `is:inline`, deferred loading or `@astrojs/partytown` |
| Measure | `ls dist/client/_astro`, `gzip -c`, Lighthouse CI on the production build |

---

## Practice Questions

**Q1. A blog page has no framework components but still loads about 5 KB of gzipped JavaScript. Where does it come from and how do you remove it?**

<details><summary>Answer</summary>

It comes from `<ClientRouter />` (view transitions) in the layout, which ships the router script (5,061 bytes gzip in the capstone build). Remove `<ClientRouter />` from the layout (or only include it on pages that need animated navigation) and the page becomes JavaScript free. The prefetch script is a second, smaller source if you use `data-astro-prefetch`.

</details>

**Q2. Which client directive fits each case: a cookie banner shown immediately, a comment widget at the bottom of the article, a hamburger menu only visible below 48em, a map that needs `window` to render?**

<details><summary>Answer</summary>

Cookie banner: `client:load` (needed right away). Comments: `client:visible` (hydrate when scrolled into view). Hamburger menu: `client:media="(max-width: 48em)"`. Map needing `window`: `client:only="react"` (or the framework you use), reserving height with CSS to avoid layout shift.

</details>

**Q3. Why can one tiny React island cost far more than its own file size?**

<details><summary>Answer</summary>

The island requires the framework runtime. In the capstone, `LikeButton` is 659 bytes raw but the page also loads React DOM (`client...js`, 211,945 bytes raw, 65,506 gzip) and a React helper chunk. The first island pays for the runtime; later islands reuse it. For a single tiny interaction, a `<script>` or custom element is far cheaper.

</details>

**Q4. What do `prefetch.defaultStrategy` values `tap`, `hover`, `viewport` and `load` mean, and what is a risk of prefetching SSR pages?**

<details><summary>Answer</summary>

`tap` prefetches on mouse/touch down, `hover` on hover or focus, `viewport` when the link enters the viewport and `load` when the page loads. Prefetching an SSR URL makes the server render it, so it costs server work and can trigger side effects if the URL mutates state (logout links, tracking). Mark such links `data-astro-prefetch="false"`.

</details>

**Q5. Your hero image hurts LCP. List three changes.**

<details><summary>Answer</summary>

Use `<Image>`/`<Picture>` with avif/webp and proper `widths`/`sizes`; make it eager with `loading="eager"` and `fetchpriority="high"` (not lazy); make sure width/height are set and the image is served from a CDN with long-lived caching. Also avoid render-blocking CSS or scripts ahead of it and preload the key font only if needed.

</details>

**Q6. What does the Astro Fonts API do for performance compared with a `<link>` to Google Fonts?**

<details><summary>Answer</summary>

It downloads the font files at build time and serves them from your own domain (`/_astro/fonts/*.woff2`), generates `@font-face` rules with `font-display: swap` and a size-adjusted fallback font to reduce layout shift, can preload only the files used on the page with `<Font preload />`, and removes the connection to a third-party font host. You should still trim `weights`, `styles` and `subsets` so you do not download unused variants.

</details>

**Q7. What caching headers did `@astrojs/node` send in the capstone, and why is that correct? What did it not do?**

<details><summary>Answer</summary>

Hashed files under `/_astro/` got `Cache-Control: public, max-age=31536000, immutable` because their names change when content changes. Prerendered HTML got `Cache-Control: public, max-age=0` with `ETag` and `Last-Modified` so browsers revalidate. It did not compress responses (no `Content-Encoding` when `Accept-Encoding: gzip` was sent), so compression must be added at nginx or a CDN.

</details>

**Q8. Explain `cache: { provider: memoryCache() }` with `routeRules` and what the `x-astro-cache` header showed.**

<details><summary>Answer</summary>

It enables Astro 7's built-in route caching for on-demand pages. `routeRules` maps route patterns to options such as `maxAge`, `swr` and `tags`, and pages can override with `Astro.cache.set(...)`. In the test, the first request returned `x-astro-cache: MISS` and the second `HIT` with the identical timestamp, proving the response was served from cache. The in-memory provider is per process; multi-instance deployments need a shared or CDN-backed provider.

</details>

**Q9. When would you choose a server island over making the whole page SSR?**

<details><summary>Answer</summary>

When most of the page is static and only a small fragment is dynamic or personalized (avatar, cart count, price). With `server:defer` the page can be prerendered or cached on a CDN and only the fragment is rendered on demand, with a fallback slot shown meanwhile. Making the whole page SSR would give up caching and increase TTFB for every visitor.

</details>

**Q10. How can you enforce a JavaScript budget in CI without Lighthouse?**

<details><summary>Answer</summary>

After `astro build`, gzip every file in `dist/client/_astro/*.js` (or `dist/_astro` for static builds), sum the sizes and fail the job when the total exceeds a threshold, for example with a short Bash loop using `gzip -c file | wc -c`. For the capstone the total was 75,293 bytes gzip, so a budget of 70,000 would fail and one of 80,000 would pass. Lighthouse CI can add timing budgets on top.

</details>
