# Astro Client Scripts and View Transitions

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [How Astro Treats Browser JavaScript](#1-how-astro-treats-browser-javascript)
2. [The script Tag Is Processed and Bundled](#2-the-script-tag-is-processed-and-bundled)
3. [is:inline and Other Script Directives](#3-isinline-and-other-script-directives)
4. [Passing Server Data to Client Scripts](#4-passing-server-data-to-client-scripts)
5. [DOM Access and Event Handling](#5-dom-access-and-event-handling)
6. [Custom Elements and Web Components](#6-custom-elements-and-web-components)
7. [Importing npm Packages and TypeScript in Scripts](#7-importing-npm-packages-and-typescript-in-scripts)
8. [Sharing State Between Scripts and Islands](#8-sharing-state-between-scripts-and-islands)
9. [Enabling View Transitions with ClientRouter](#9-enabling-view-transitions-with-clientrouter)
10. [Transition Directives name animate and persist](#10-transition-directives-name-animate-and-persist)
11. [Lifecycle Events](#11-lifecycle-events)
12. [Scripts and Navigation Under ClientRouter](#12-scripts-and-navigation-under-clientrouter)
13. [Router Controls Fallbacks and Opting Out](#13-router-controls-fallbacks-and-opting-out)
14. [Prefetching](#14-prefetching)
15. [Progressive Enhancement and Accessibility](#15-progressive-enhancement-and-accessibility)
16. [Troubleshooting and Real-World Patterns](#16-troubleshooting-and-real-world-patterns)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

> **Version notes.** Everything below was checked against **astro 7.5.2** (the current npm release at the time of writing). Astro 7 requires **Node 22.23.4 or newer**: the older Node 22.22.3 refused to run it with `Node.js v22.22.3 is not supported by Astro!`, so upgrade Node first. Things that changed over the years and are corrected here: the router component is called `<ClientRouter />` (it was `<ViewTransitions />` until Astro 4.x and that name no longer exists); the client API lives in `astro:transitions/client`; the `astro:transitions` module only holds the server-side helpers (`ClientRouter`, `fade`, `slide`).

---

## 1. How Astro Treats Browser JavaScript

Astro is **server-first**: `.astro` components render to plain HTML at build time or request time and ship **zero JavaScript by default**. Interactivity is something you opt in to, in one of three ways:

| Approach | Where it runs | Typical use |
|---|---|---|
| `<script>` inside an `.astro` file | Browser, processed and bundled by Vite | Small DOM behaviour, menus, analytics, custom elements |
| Framework island (`client:load`, `client:visible`, ...) | Browser, hydrated React/Vue/Svelte/Solid component | Rich stateful UI |
| Server islands (`server:defer`) | Server, streamed in later | Personalised fragments inside cached pages |

This file covers the first approach and the router that makes multi-page navigation feel like a single-page app. The golden rule for full-stack developers: **start with HTML and CSS, add a `<script>` when you must, and reach for a framework island only when the state is genuinely complex**.

The frontmatter fence (`---`) is server code. It never reaches the browser. A `<script>` tag in the template is browser code. Mixing them up is the most common beginner mistake:

```astro
---
// Runs on the server (build time or request time). No window, no document.
const today = new Date().toISOString();
---
<p id="out">{today}</p>

<script>
  // Runs in the browser. No Astro.props, no frontmatter variables.
  document.getElementById('out')!.classList.add('ready');
</script>
```

---

## 2. The script Tag Is Processed and Bundled

A plain `<script>` in a component is **processed by Astro** (technically Vite). That means:

- TypeScript works without extra setup.
- `import` statements work, including npm packages and relative files.
- The script becomes `type="module"`, so it is deferred and runs after the document is parsed.
- Astro **hoists** the script into the page and **de-duplicates** it: a component rendered 50 times ships its script once.
- Small scripts may be inlined into the HTML; larger ones are emitted as hashed files under `/_astro/`.

Here is a real component in the scratch project:

```astro
<button id="b">Click</button>
<script>
  document.getElementById('b')?.addEventListener('click', () => console.log('hi'));
  document.addEventListener('astro:page-load', () => console.log('loaded'));
</script>
<script is:inline>console.log('inline');</script>
```

Real output from `astro build` followed by `curl /about` (only the relevant part):

```html
<button id="b">Click</button><script type="module">document.getElementById(`b`)?.addEventListener(`click`,()=>console.log(`hi`)),document.addEventListener(`astro:page-load`,()=>console.log(`loaded`));</script><script>console.log('inline');</script>
```

Notice three things: the processed script became `type="module"`, it was minified (quotes turned into template literals), and the `is:inline` script was copied through untouched as a classic script.

### Where the script ends up

| Situation | Result |
|---|---|
| Script is tiny (below Vite's inline limit) | Inlined as `<script type="module">...</script>` in the page |
| Script is larger or imports modules | Emitted to `/_astro/Name.hash.js` and referenced with `<script type="module" src="...">` |
| Component rendered many times | Script included once per page |
| Script in a layout | Included on every page using the layout |

The `ClientRouter` component itself uses this mechanism: in the scratch build `dist/client/_astro/` contained `ClientRouter.astro_astro_type_script_index_0_lang.m3Sw6y8y.js`.

### Execution timing

Because processed scripts are modules, they run **after** the HTML has been parsed. You do not need `DOMContentLoaded`. Elements that appear earlier or later in the same document are already available:

```astro
<nav id="menu"></nav>
<script>
  // Safe: module scripts are deferred, #menu exists
  const menu = document.getElementById('menu');
</script>
```

### Common mistakes

- Using `window`/`document` in the frontmatter. Frontmatter runs on the server, so it throws `document is not defined`.
- Expecting `{variable}` interpolation inside a `<script>`. Processed scripts are static source; see the next two sections for the correct ways to pass data.
- Adding `async`/`defer` attributes to a processed script. Any attribute other than `src`/`type`-ish ones turns it into an unprocessed inline-style script (see the next section).

---

## 3. is:inline and Other Script Directives

Adding **any attribute** other than `src` to a `<script>` (for example `type`, `id`, `async`, or a directive) makes Astro treat it as `is:inline`: it is not bundled, not transformed, not de-duplicated, and TypeScript or imports are not supported. The explicit directive makes your intent clear:

| Directive / form | Processed by Vite? | De-duplicated? | `import` works? | Typical use |
|---|---|---|---|---|
| `<script>` | Yes | Yes | Yes | Normal app code |
| `<script is:inline>` | No | No | Only if you add `type="module"` and use real URLs | Tiny snippets that must run before first paint (theme toggle), third-party tags |
| `<script src="/public-file.js">` | No (public path) | No | n/a | A file in `public/` you do not want hashed |
| `<script define:vars={{ a }}>` | No | No | No | Pass server values to inline code |
| `<script type="application/ld+json">` | No | No | n/a | Structured data, JSON payloads |

### The classic dark-mode flash fix

Run a tiny inline script in `<head>` so the theme class is set **before** the first paint, then use a normal bundled script for the toggle button:

```astro
<head>
  <script is:inline>
    const stored = localStorage.getItem('theme');
    const dark = stored ? stored === 'dark' : matchMedia('(prefers-color-scheme: dark)').matches;
    document.documentElement.classList.toggle('dark', dark);
  </script>
</head>
```

### Loading third-party scripts

```astro
<!-- Analytics: not processed, runs as-is -->
<script is:inline async src="https://example.com/analytics.js"></script>
```

External `src` URLs are left alone. If you want to bundle an npm package instead, `import` it in a normal `<script>`.

### Partytown for heavy third-party code

For scripts like tag managers, the `@astrojs/partytown` integration moves them to a web worker. Mark them `type="text/partytown"`. Use it when third-party code hurts your performance budget; skip it for simple analytics.

### Common mistakes

- Writing `<script async>` and wondering why `import` fails: the `async` attribute disabled processing.
- Putting secrets in `define:vars`. The values are serialised into the HTML and visible to everyone.
- Relying on an inline script for anything large. It is repeated for every component instance.

---

## 4. Passing Server Data to Client Scripts

The frontmatter and the `<script>` live in different worlds. There are four patterns to cross the gap, from simplest to most robust.

### Pattern 1: data attributes (recommended)

```astro
---
const { productId, price } = Astro.props;
---
<button id="buy" data-product-id={productId} data-price={price}>Buy</button>

<script>
  const btn = document.getElementById('buy') as HTMLButtonElement;
  btn.addEventListener('click', () => {
    const { productId, price } = btn.dataset;
    console.log('buying', productId, Number(price));
  });
</script>
```

Data attributes keep the script bundled, typed and cacheable. All values are strings, so convert numbers explicitly.

### Pattern 2: JSON in a script tag

```astro
---
const config = { apiBase: '/api', features: ['cart', 'wishlist'] };
---
<script type="application/json" id="cfg" set:html={JSON.stringify(config)} />

<script>
  const config = JSON.parse(document.getElementById('cfg')!.textContent!);
  console.log(config.features);
</script>
```

Use `set:html` here because normal `{}` interpolation would HTML-escape quotes. Never put untrusted user content into this JSON without escaping `<` (see the security section of the middleware notes, where `set:html` risks are covered).

### Pattern 3: define:vars

```astro
---
const message = 'Hello from the server';
---
<script define:vars={{ message }}>
  alert(message);
</script>
```

`define:vars` turns the script into an inline script (no bundling, no imports) and wraps the declared variables around it. Good for one-offs. Remember the variables are JSON-serialised into the page.

### Pattern 4: custom element props

Wrap everything in a custom element and pass data through attributes (next section). This is the pattern most larger Astro sites converge on.

| Pattern | Bundled | Imports allowed | Best for |
|---|---|---|---|
| Data attributes | Yes | Yes | A few strings/numbers |
| JSON script tag | Yes | Yes | Larger structures |
| `define:vars` | No | No | Quick inline configuration |
| Custom element | Yes | Yes | Reusable widgets |

### Public environment values in scripts

Only variables prefixed with `PUBLIC_` (or declared `context: "client"` in `astro:env`) are available in browser code through `import.meta.env`. Server secrets are `undefined` in a bundled client script. See the data-fetching notes for the full environment story.

```astro
<script>
  console.log(import.meta.env.PUBLIC_SITE_NAME);
</script>
```

---

## 5. DOM Access and Event Handling

Processed scripts are ordinary browser JavaScript, so everything in the DOM API works. A few Astro-specific habits matter.

### Querying and listening

```astro
<ul id="todos">
  <li data-id="1">Write notes <button class="done">Done</button></li>
  <li data-id="2">Ship it <button class="done">Done</button></li>
</ul>

<script>
  const list = document.getElementById('todos')!;

  // Event delegation survives DOM replacement better than per-element listeners
  list.addEventListener('click', (event) => {
    const target = event.target as HTMLElement;
    if (!target.matches('button.done')) return;
    target.closest('li')?.classList.toggle('done');
  });
</script>
```

Prefer **event delegation** (one listener on a stable ancestor) over many listeners on children. It also keeps working if later code injects new items.

### TypeScript in the DOM

```astro
<form id="search">
  <input name="q" />
</form>
<script>
  const form = document.querySelector<HTMLFormElement>('#search')!;
  form.addEventListener('submit', (e) => {
    e.preventDefault();
    const q = new FormData(form).get('q');
    console.log(String(q));
  });
</script>
```

### Query selectors and Astro scoped styles

Astro adds `data-astro-cid-xxxx` attributes to elements for scoped CSS. Your scripts should select by id, class or `data-*` attribute you control, not by those generated attributes. Scoped styles do not apply to elements you create dynamically in a script; use `:global()` or class names defined in a global stylesheet for those.

```astro
<style>
  /* applies only to elements Astro rendered in this component */
  .card { border: 1px solid #ccc; }
  /* also applies to elements created later by scripts */
  :global(.toast) { position: fixed; bottom: 1rem; }
</style>
```

### Event handling is not `onClick`

There are no `onClick={handler}` attributes in `.astro` markup. Inline `onclick="..."` strings are plain HTML and are not recommended (they cannot call bundled functions, and they conflict with strict CSP). Always use `addEventListener` inside a script or a custom element.

### Common mistakes

- Attaching listeners to elements inside `<main>` that get swapped by view transitions without re-running the script (see the router sections).
- Forgetting `!` or null checks: `getElementById` may return `null` on pages where the element is absent. A shared layout script runs everywhere.
- Writing very large scripts in components. Move shared logic to `src/scripts/*.ts` and import it.

---

## 6. Custom Elements and Web Components

Custom elements are the best way to attach behaviour to markup in Astro. Each instance gets its own lifecycle, the browser calls you when the element appears, and it works **both on first load and after view transitions** because `connectedCallback` runs whenever the element enters the DOM.

### A complete counter element

```astro
---
const { start = 0, label = 'Count' } = Astro.props;
---
<click-counter data-start={start}>
  <span>{label}: <output>{start}</output></span>
  <button type="button">+1</button>
</click-counter>

<script>
  class ClickCounter extends HTMLElement {
    #count = 0;
    #abort?: AbortController;

    connectedCallback() {
      this.#count = Number(this.dataset.start ?? 0);
      this.#abort = new AbortController();
      this.querySelector('button')?.addEventListener(
        'click',
        () => {
          this.#count++;
          this.querySelector('output')!.textContent = String(this.#count);
        },
        { signal: this.#abort.signal },
      );
    }

    disconnectedCallback() {
      this.#abort?.abort(); // removes every listener registered with the signal
    }
  }

  if (!customElements.get('click-counter')) {
    customElements.define('click-counter', ClickCounter);
  }
</script>
```

Why this shape works well:

1. The **HTML is rendered on the server**, so the counter shows a value even before JavaScript runs.
2. The script is bundled once, even if the component appears many times.
3. `connectedCallback` fires per instance, so each counter keeps separate state.
4. `AbortController` cleans listeners in `disconnectedCallback`.
5. The `customElements.get` guard avoids a double-define error when the script is re-evaluated.

### Lifecycle callbacks

| Callback | Fires when | Use for |
|---|---|---|
| `constructor` | Element created | Avoid heavy work, no attribute access guarantees |
| `connectedCallback` | Inserted into the DOM (also each time it is moved) | Set up listeners, read attributes |
| `disconnectedCallback` | Removed from the DOM | Clean up listeners, timers, observers |
| `attributeChangedCallback` | An observed attribute changes | React to attribute updates |
| `adoptedCallback` | Moved to a new document | Rare |

Declare observed attributes with a static getter:

```js
class StarRating extends HTMLElement {
  static observedAttributes = ['value'];
  attributeChangedCallback(name, oldValue, newValue) {
    if (name === 'value') this.render(Number(newValue));
  }
  render(value) {
    this.textContent = '★'.repeat(value) + '☆'.repeat(5 - value);
  }
}
customElements.define('star-rating', StarRating);
```

### Light DOM vs Shadow DOM

| Choice | Scoped Astro styles apply? | Server-rendered content | Notes |
|---|---|---|---|
| Light DOM (default, no `attachShadow`) | Yes | Yes, plain HTML | Best fit for progressive enhancement |
| Shadow DOM | No (styles do not pierce) | Needs declarative shadow DOM | Use for truly encapsulated widgets |

Astro's component styles are scoped by attributes, so they cannot reach inside a shadow root. For most Astro sites, stay with the light DOM.

### Using third-party web components

Libraries such as Shoelace or Lit components can be imported in a script and used anywhere in the template:

```astro
<sl-button variant="primary">Save</sl-button>
<script>
  import '@shoelace-style/shoelace/dist/components/button/button.js';
</script>
```

For web components that need server rendering, check whether they support declarative shadow DOM; otherwise they render empty until JavaScript loads.

### Common mistakes

- Defining the element in a file that is imported twice and not guarding `customElements.define`.
- Reading `this.children` in the constructor (children may not be parsed yet). Use `connectedCallback`.
- Forgetting cleanup, which leaks listeners when the router swaps pages.

---

## 7. Importing npm Packages and TypeScript in Scripts

Because scripts go through Vite, you can import anything the bundler understands.

```astro
<canvas id="chart"></canvas>
<script>
  import Chart from 'chart.js/auto';
  import { formatPrice } from '../utils/format';
  import type { Product } from '../types';

  const canvas = document.getElementById('chart') as HTMLCanvasElement;
  const data: Product[] = JSON.parse(canvas.dataset.products ?? '[]');
  new Chart(canvas, {
    type: 'bar',
    data: { labels: data.map((p) => p.name), datasets: [{ data: data.map((p) => p.price) }] },
  });
</script>
```

### Extracting a script into a file

```astro
<script src="../scripts/menu.ts"></script>
```

A relative `src` pointing inside `src/` is also processed and bundled (verified: `<script src="../scripts/menu.ts">` was compiled and inlined as `<script type="module">console.log(`menu`,1);</script>`, while `<script async>` was left untouched). A `src` pointing at `/something.js` (the public folder) or at a full URL is left alone.

### Dynamic imports for code splitting

Load heavy code only when needed:

```astro
<button id="open">Open editor</button>
<script>
  document.getElementById('open')!.addEventListener('click', async () => {
    const { mountEditor } = await import('../scripts/editor');
    mountEditor();
  }, { once: true });
</script>
```

Vite creates a separate chunk for the dynamic import, downloaded on first click.

### Intersection-based loading

```astro
<div id="comments"></div>
<script>
  const el = document.getElementById('comments')!;
  new IntersectionObserver(async ([entry], observer) => {
    if (!entry.isIntersecting) return;
    observer.disconnect();
    const { loadComments } = await import('../scripts/comments');
    loadComments(el);
  }).observe(el);
</script>
```

This is a hand-rolled version of `client:visible`.

### Type checking

Run `astro check` (needs `@astrojs/check` and `typescript`) to type-check script blocks along with the frontmatter. For DOM types, the default `astro/tsconfigs/base` includes `DOM` in `lib`.

### Common mistakes

- Importing a Node-only package in a script. The bundler pulls it into the browser build and fails or ships a polyfill.
- Referencing `Astro.props` in the script block. It does not exist in the browser.
- Large libraries imported in a layout script, which then ships on every page.

---

## 8. Sharing State Between Scripts and Islands

Scripts and framework islands are independent bundles. They share state through the browser, not through Astro. Options:

| Mechanism | Scope | When to use |
|---|---|---|
| `CustomEvent` on `document`/`window` | Page | Loose coupling between widgets |
| `localStorage` / `sessionStorage` | Browser | Preferences, small persistent data |
| Nano Stores (`nanostores`) | Page, framework agnostic | Shared reactive state between React/Vue/vanilla |
| Module-level singletons | One bundle | State inside the same script chunk only |
| URL (search params, hash) | Shareable | Filters, sort order, tabs |

### Custom events

```astro
<button id="add">Add to cart</button>
<span id="cart-count">0</span>

<script>
  const countEl = document.getElementById('cart-count')!;
  let count = 0;
  document.addEventListener('cart:add', (e) => {
    count += (e as CustomEvent<{ qty: number }>).detail.qty;
    countEl.textContent = String(count);
  });
  document.getElementById('add')!.addEventListener('click', () => {
    document.dispatchEvent(new CustomEvent('cart:add', { detail: { qty: 1 } }));
  });
</script>
```

### Nano Stores for cross-framework state

```ts
// src/stores/cart.ts
import { atom, computed } from 'nanostores';

export const items = atom<{ id: string; qty: number }[]>([]);
export const total = computed(items, (list) => list.reduce((n, i) => n + i.qty, 0));
```

```astro
<span id="badge"></span>
<script>
  import { total } from '../stores/cart';
  total.subscribe((n) => {
    document.getElementById('badge')!.textContent = String(n);
  });
</script>
```

The same store can be used from a React island with `@nanostores/react`. The key detail: the module is bundled once per page, so every importer shares the same instance.

### Persistence across navigations

With full page loads, in-memory state is lost. With `<ClientRouter />` (section 9), module-level state **survives** navigations because the page is never reloaded, but listeners attached to swapped DOM nodes do not. Store anything important in `localStorage`, a cookie, or a server session.

### Common mistakes

- Assuming two separate `<script>` tags share local variables. Each module scope is private; share through exports or events.
- Keeping cart or auth state only in memory and losing it on hard reload.
- Using `localStorage` during server rendering. It does not exist there; guard with `typeof window !== 'undefined'` or keep it inside scripts.

---

## 9. Enabling View Transitions with ClientRouter

Astro has two layers of view-transition support:

1. The **browser-native View Transition API** for same-document transitions and (in Chromium-based browsers) cross-document ones.
2. **`<ClientRouter />`**, Astro's client-side router. It intercepts link clicks, fetches the next page, swaps the DOM and plays transitions, giving a single-page-app feel while the site stays server-rendered multi-page.

Enable the router by adding the component to the `<head>` of every page, typically in your base layout:

```astro
---
// src/layouts/Base.astro
import { ClientRouter } from 'astro:transitions';
const { title } = Astro.props;
---
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>{title}</title>
    <ClientRouter />
  </head>
  <body>
    <nav><a href="/">Home</a> <a href="/about">About</a></nav>
    <slot />
  </body>
</html>
```

The built HTML of that layout (real output) contains two meta tags and the router script:

```html
<meta name="astro-view-transitions-enabled" content="true">
<meta name="astro-view-transitions-fallback" content="animate">
<script type="module" src="/_astro/ClientRouter.astro_astro_type_script_index_0_lang.m3Sw6y8y.js"></script>
```

### What the router does on each link click

| Step | Action |
|---|---|
| 1 | Intercepts the click on a same-origin `<a>` (no `target`, no `download`, no modifier keys) |
| 2 | Fires `astro:before-preparation`, fetches the destination HTML |
| 3 | Fires `astro:after-preparation` |
| 4 | Starts a view transition and fires `astro:before-swap` |
| 5 | Swaps `<head>` and `<body>` (customisable), restores focus, scroll position |
| 6 | Fires `astro:after-swap`, then `astro:page-load` after scripts run |

### Native cross-document transitions (no JavaScript router)

If you only want animated page changes in browsers that support it, you can skip `<ClientRouter />` and opt in with CSS:

```css
@view-transition { navigation: auto; }
```

This keeps full page loads (all scripts re-run normally, no lifecycle events) and animates between documents. Trade-offs: no `transition:persist`, no Astro lifecycle events, limited browser support.

| Feature | ClientRouter | Native `@view-transition` |
|---|---|---|
| Works in all modern browsers (fallback) | Yes | Only supporting browsers |
| `transition:persist` islands/elements | Yes | No |
| Lifecycle events | Yes | No |
| Scripts re-run per page | Controlled by you | Always (full load) |
| Works with CSP | Not supported in Astro's CSP mode | Yes |

### Common mistakes

- Adding `<ClientRouter />` only to some pages. Navigation between a page with it and one without falls back to a full page load.
- Putting it in `<body>`. It must be inside `<head>`.
- Forgetting that older docs and blog posts call it `<ViewTransitions />`. That name was removed; use `ClientRouter`.

---

## 10. Transition Directives name animate and persist

Directives are attributes you put on **elements** (or on component instances, which forward them to their root element). They only have an effect on pages using `<ClientRouter />` (and in the browser's view-transition API for the underlying `view-transition-name`).

### transition:name pairs elements across pages

Elements with the same name on the old and new page are morphed into each other:

```astro
---
// Index: list
const { post } = Astro.props;
---
<a href={`/posts/${post.slug}`}>
  <img src={post.cover} transition:name={`cover-${post.slug}`} alt="" />
  <h2 transition:name={`title-${post.slug}`}>{post.title}</h2>
</a>
```

```astro
---
// Detail page
const { post } = Astro.props;
---
<img src={post.cover} transition:name={`cover-${post.slug}`} alt={post.title} />
<h1 transition:name={`title-${post.slug}`}>{post.title}</h1>
```

Names must be **unique per page** (two elements with the same name break the transition) and identical across the pair. Include the entity id in the name when elements repeat in a list. The generated CSS (real build output) looks like:

```css
[data-astro-transition-scope="astro-lzfqswo4-1"] { view-transition-name: title; }
```

### transition:animate chooses the animation

| Value | Effect |
|---|---|
| `"initial"` | Default: old page fades out, new page fades in |
| `"fade"` | Fade, like the default but also applied to elements without a built-in morph |
| `"slide"` | Old content slides out, new content slides in (direction follows forward/back) |
| `"none"` | Disable the animation for this element |
| `fade({ duration: '0.4s' })` | Customise a built-in |
| An object | Fully custom animation definition |

```astro
---
import { fade, slide } from 'astro:transitions';
---
<main transition:animate="slide">
  <slot />
</main>
<aside transition:animate={fade({ duration: '0.2s' })}>Sidebar</aside>
<footer transition:animate="none">Footer</footer>
```

Real output for `transition:animate="slide"`, trimmed:

```css
::view-transition-old(astro-gyrtbwwo-2) { animation-name: astroFadeOut, astroSlideToLeft; }
::view-transition-new(astro-gyrtbwwo-2) { animation-name: astroFadeIn, astroSlideFromRight; }
[data-astro-transition=back]::view-transition-old(astro-gyrtbwwo-2) { animation-name: astroFadeOut, astroSlideToRight; }
```

The `[data-astro-transition=back]` selector shows that the browser Back button plays the reverse animation automatically.

A custom animation object has `old` and `new` keyframe definitions (`name`, `duration`, `easing`, `delay`, `fillMode`, `direction`) plus an optional `forwards`/`backwards` split:

```astro
---
const bump = {
  old: { name: 'fadeOut', duration: '0.15s', easing: 'ease-in', fillMode: 'forwards' },
  new: { name: 'fadeIn', duration: '0.25s', easing: 'ease-out', fillMode: 'backwards' },
};
const custom = { forwards: bump, backwards: bump };
---
<div transition:animate={custom}>...</div>
```

Define your own `@keyframes fadeIn` and `fadeOut` in global CSS for the names to resolve. Astro also writes `@media (prefers-reduced-motion)` rules that disable animations for users who ask for reduced motion (visible in the built CSS above).

### transition:persist keeps an element alive

By default the new page's DOM replaces the old one. `transition:persist` moves the **same DOM element** (and for islands, the same component instance with its state) from the old page to the new page:

```astro
<audio controls src="/podcast.mp3" transition:persist id="player"></audio>
```

In the built HTML this becomes `data-astro-transition-persist="astro-iywf7oe7-3"` on the element. Rules:

- The new page must contain a matching element (same persist id; you can give an explicit name: `transition:persist="player"`).
- For framework islands, `transition:persist` preserves component state; add `transition:persist-props` to also keep the *old* props instead of taking the new page's props.
- A `<video>` or `<audio>` keeps playing; an `<iframe>` does not reload.
- It works on `<head>` elements too: a persisted `<link rel="stylesheet">` is not re-fetched.

```astro
<Counter client:load transition:persist />
<Counter client:load transition:persist="side-counter" transition:persist-props />
```

### transition:name on the root

The whole page is a transition group too. To style the default cross-fade, target the standard pseudo-elements in global CSS:

```css
::view-transition-old(root) { animation: 120ms ease-out both fade-out; }
::view-transition-new(root) { animation: 200ms ease-in both fade-in; }
```

### Common mistakes

- Duplicate `transition:name` values on one page.
- Expecting `transition:persist` to work between pages that use different layouts without the element in the new page.
- Applying directives to a component that does not render a single root element, so the directive has nowhere to attach.
- Forgetting that animations should be short; users on slow devices find long transitions annoying.

---

## 11. Lifecycle Events

With a full page load the browser has `DOMContentLoaded` and `load`. With `<ClientRouter />` those fire only on the first load, so Astro defines its own events on `document`:

| Event | Fires | Cancelable | Typical use |
|---|---|---|---|
| `astro:before-preparation` | Navigation started, before fetching the next page | Yes | Show a loading indicator, replace the loader, cancel navigation |
| `astro:after-preparation` | New document loaded and parsed | No | Hide the loader |
| `astro:before-swap` | Just before swapping into the DOM | No | Change `event.newDocument`, replace `event.swap` |
| `astro:after-swap` | After the swap, before scripts run | No | Restore state, set theme attributes |
| `astro:page-load` | Page is ready (first load **and** after every navigation) | No | Initialise page behaviour |

### astro:page-load is the one you will use most

Replace `DOMContentLoaded` with it:

```astro
<script>
  document.addEventListener('astro:page-load', () => {
    document.getElementById('menu-toggle')?.addEventListener('click', toggleMenu);
  });
  function toggleMenu() { /* ... */ }
</script>
```

On a first visit it fires once after load. On each subsequent router navigation it fires again, and your handler attaches listeners to the **new** DOM.

### Do not attach page-load handlers twice

A module script runs only once per session, because the router keeps already-loaded module scripts. The `astro:page-load` listener you register stays alive and fires on every navigation. That is usually what you want. The bug appears when you register listeners to `document`/`window` **inside** a page-load handler: each navigation adds another copy. Guard or clean up:

```js
document.addEventListener('astro:page-load', () => {
  // Elements are new each time, so these are safe. window/document listeners are not.
  document.querySelector('#search')?.addEventListener('input', onInput);
});

// Register global listeners once, at module top level
window.addEventListener('resize', onResize);
```

### astro:before-swap: change what gets swapped

```js
document.addEventListener('astro:before-swap', (event) => {
  // Keep a dark class on <html> across pages
  const dark = document.documentElement.classList.contains('dark');
  event.newDocument.documentElement.classList.toggle('dark', dark);
});
```

Customise the swap itself with the exported helpers from `astro:transitions/client`:

```js
import { swapFunctions } from 'astro:transitions/client';

document.addEventListener('astro:before-swap', (event) => {
  event.swap = () => {
    swapFunctions.deselectScripts(event.newDocument);
    swapFunctions.swapRootAttributes(event.newDocument);
    swapFunctions.swapHeadElements(event.newDocument);
    swapFunctions.swapBodyElement(event.newDocument.body, document.body);
  };
});
```

The exported helpers in this version are `deselectScripts`, `swapRootAttributes`, `swapHeadElements`, `swapBodyElement` and `saveFocus`, plus `swap` as the default.

### astro:before-preparation: loaders and cancellation

```js
document.addEventListener('astro:before-preparation', (event) => {
  const spinner = document.getElementById('spinner');
  spinner?.removeAttribute('hidden');

  // Block navigation away from a dirty form
  if (formIsDirty && !confirm('Discard changes?')) {
    event.preventDefault();
    spinner?.setAttribute('hidden', '');
    return;
  }

  // Replace the default fetch with your own, e.g. to add a header
  const originalLoader = event.loader;
  event.loader = async () => {
    await originalLoader();
  };
});

document.addEventListener('astro:after-preparation', () => {
  document.getElementById('spinner')?.setAttribute('hidden', '');
});
```

The event object also exposes `from`, `to` (URLs), `direction` (`forward`/`back`), `navigationType` (`push`/`replace`/`traverse`), `sourceElement`, `info` and, on the preparation and swap events, `newDocument` (the parsed incoming document).

### Event order

```text
click link
  astro:before-preparation   (cancelable, you may replace event.loader)
  ... fetch HTML ...
  astro:after-preparation
  astro:before-swap          (you may edit event.newDocument or replace event.swap)
  ... DOM swap inside the view transition ...
  astro:after-swap
  ... new module scripts execute ...
  astro:page-load
```

### Common mistakes

- Using `DOMContentLoaded` for initialisation and finding it never runs after navigation.
- Registering `window` listeners inside `astro:page-load` and leaking duplicates.
- Mutating the live `document` in `astro:before-swap` instead of `event.newDocument`.
- Forgetting that the events are dispatched on `document`, not on `window`.

---

## 12. Scripts and Navigation Under ClientRouter

The router merges the new document into the current one, which changes how scripts behave. Knowing the rules prevents most bugs.

### The rules

| Script kind | Behaviour on navigation |
|---|---|
| Bundled `<script>` (module) | Runs **once per session**. The module is already loaded, so it is not executed again |
| Bundled script that only exists on a new page | Runs the first time that page is visited |
| Inline script (`is:inline`) in the new page | Runs only if **no script with the same `src` or identical text** has already run in this session; otherwise Astro marks it as executed and skips it |
| Inline script with `data-astro-rerun` | Always runs again on every navigation to a page that contains it |
| Scripts inside a `transition:persist` element | Not re-run, the element is kept |

Astro compares scripts by their `src` URL or their text content (this is what `deselectScripts` and `detectScriptExecuted` do in the runtime). That is why an identical analytics snippet in the layout does not fire again by itself.

Because bundled scripts run only once, set up listeners with `astro:page-load`, or use custom elements, whose `connectedCallback` fires for each new instance.

### data-astro-rerun

```astro
<script is:inline data-astro-rerun>
  // Runs on every navigation to a page that contains this script
  window.dataLayer?.push({ event: 'pageview', path: location.pathname });
</script>
```

`data-astro-rerun` only works with `is:inline` scripts. Use it for analytics beacons and other code that really should execute per navigation.

### Scripts whose text differs per page

Because the comparison uses the script text, an inline script whose content changes per page (for example one that embeds the page title) counts as a new script and runs. If a script must run only once even though its text varies, add a guard:

```astro
<script is:inline>
  if (!window.__widgetBooted) {
    window.__widgetBooted = true;
    // boot third-party widget
  }
</script>
```

### Forms under the router

By default, `<ClientRouter />` also intercepts `<form>` submissions to same-origin URLs for both `GET` and `POST`, performing the request with `fetch` and swapping the resulting page. This is the recommended way to get SPA-like forms while keeping server-rendered pages.

```astro
<form method="POST" action="/contact">
  <input name="email" />
  <button>Send</button>
</form>
```

Opt a single form out with `data-astro-reload`, which forces a full page load for that form:

```astro
<form method="POST" action="/legacy-endpoint" data-astro-reload>...</form>
```

### Programmatic navigation

```js
import { navigate } from 'astro:transitions/client';

// Navigate like a link click
await navigate('/dashboard');

// Replace the history entry
await navigate('/login', { history: 'replace' });

// Pass context to lifecycle listeners
await navigate('/search?q=astro', { info: { from: 'omnibox' }, state: { scrollTo: 'results' } });
```

`navigate` returns a promise that resolves when navigation finishes. `Options` supports `history` (`'auto' | 'push' | 'replace'`), `info`, `state`, `formData` and `sourceElement`. Calling `navigate()` on a page without the router falls back to `location.href` navigation.

### Third-party code and re-initialisation

Libraries that scan the DOM on load (maps, charts, lightboxes) need to be re-initialised on every `astro:page-load`. Libraries that mutate `<head>` or `<html>` may need handling in `astro:after-swap`.

### Common mistakes

- Putting analytics in a bundled script and getting one page view for the whole session.
- Relying on `window.onload`.
- Not realising `<form>` submissions are intercepted, then wondering why a `Set-Cookie` redirect response behaves differently. The router follows redirects and swaps the final page, which is usually fine, but file downloads need `data-astro-reload`.

---

## 13. Router Controls Fallbacks and Opting Out

### Fallback for browsers without View Transitions

```astro
<ClientRouter fallback="animate" />
```

| `fallback` value | Browsers without native view transitions |
|---|---|
| `"animate"` (default) | Astro simulates animations with CSS using `data-astro-transition-fallback` attributes |
| `"swap"` | No animation: the DOM is swapped immediately (still no full reload) |
| `"none"` | The router steps aside: full page navigation |

The generated CSS from the real build contains the `[data-astro-transition-fallback="old"]` and `"new"` rules that implement the simulated animation.

You can check support at runtime:

```js
import { supportsViewTransitions, transitionEnabledOnThisPage, getFallback } from 'astro:transitions/client';

console.log(supportsViewTransitions);        // boolean
console.log(transitionEnabledOnThisPage());  // boolean, is the router active on this page?
console.log(getFallback());                  // 'none' | 'animate' | 'swap'
```

### Opting a link out of the router

```astro
<a href="/report.pdf" data-astro-reload>Download PDF</a>
```

Links also fall back to normal navigation automatically when they have `target="_blank"`, a `download` attribute, a different origin, a hash-only change (handled as an in-page jump), or when a modifier key is held.

### Navigating to pages that hide the router

If a destination page does not include `<ClientRouter />` (for example a marketing page vs the app), Astro performs a full navigation.

### Scroll, focus and history

- Scroll positions are stored and restored for Back/Forward. Navigating forward scrolls to the top (or to the `#hash` target).
- Focus is restored on persisted elements through `saveFocus`/`restoreFocus`.
- Astro injects an `astro-route-announcer` element (visible in the built CSS as `.astro-route-announcer`) so screen readers hear the new page title.

### Image and layout shift

Transitions animate **snapshots**. If images have no width/height the snapshot may jump; give images dimensions (see the images notes).

### Combining with SSR

`<ClientRouter />` works with prerendered and on-demand pages alike. It fetches HTML from your server routes, so middleware, cookies and redirects still apply. A redirect response is followed and the final URL is pushed to history.

### Not compatible with

- Astro's CSP mode (`security.csp`). The config docs in this version state that the router is not supported there.
- Pages that depend on `window.onload`.

### Common mistakes

- Using `target="_blank"` links and expecting transitions.
- Leaving `fallback="none"` on and then debugging why Safari does full page loads (it is by design).
- Heavy `transition:animate` durations on mobile.

---

## 14. Prefetching

Prefetching downloads the next page's HTML before the user clicks, making navigation feel instant. In Astro 7 prefetch is **on by default when `<ClientRouter />` is used** (`prefetchAll` defaults to `true` there). Without the router, you enable it in config:

```js
// astro.config.mjs
import { defineConfig } from 'astro/config';

export default defineConfig({
  prefetch: {
    prefetchAll: true,           // every link, not only [data-astro-prefetch]
    defaultStrategy: 'viewport', // 'tap' | 'hover' | 'viewport' | 'load'
  },
});
```

Set `prefetch: false` to opt out entirely, including the default that the router would otherwise switch on.

### Per-link control

```astro
<a href="/about" data-astro-prefetch>About</a>               <!-- default strategy -->
<a href="/pricing" data-astro-prefetch="viewport">Pricing</a>
<a href="/blog" data-astro-prefetch="load">Blog</a>
<a href="/logout" data-astro-prefetch="false">Logout</a>     <!-- required when prefetchAll is true -->
```

| Strategy | Triggered when | Best for |
|---|---|---|
| `tap` | Just before click (mousedown/touchstart) | Large or expensive pages |
| `hover` (default) | Hover or keyboard focus | Desktop navigation |
| `viewport` | Link enters the viewport | Mobile, key CTAs |
| `load` | After the page loads | Very few critical links |

### Programmatic prefetch

```astro
<script>
  import { prefetch } from 'astro:prefetch';

  document.getElementById('cta')!.addEventListener('mouseenter', () => {
    prefetch('/checkout', { ignoreSlowConnection: true });
  });
</script>
```

`PrefetchOptions` in this version: `ignoreSlowConnection` (default `false`, so data-saver and slow connections are skipped) and `eagerness` (`'immediate' | 'eager' | 'moderate' | 'conservative'`, only used when speculation rules are enabled).

`prefetch()` only fetches if the user is online, the URL is same-origin, it is not the current page, and it was not already prefetched.

### Speculation Rules (experimental)

```js
export default defineConfig({
  prefetch: { prefetchAll: true, defaultStrategy: 'viewport' },
  experimental: { clientPrerender: true },
});
```

With `experimental.clientPrerender`, supporting browsers do true prerendering through the Speculation Rules API instead of fetching HTML. Review the risks before enabling it: prerendered pages execute their JavaScript and your analytics or side-effecting GET handlers may fire early.

### Prefetching and SSR

Prefetched URLs are fetched with `GET`. Make sure on-demand routes that you prefetch are **safe and cheap**: never let a GET route log the user out, mark an email as read or consume a one-time token. Use `data-astro-prefetch="false"` for those.

### Common mistakes

- `prefetchAll: true` plus logout/delete links as GET requests.
- Prefetching huge pages on `load`.
- Expecting prefetch to help pages that bypass the cache (`Cache-Control: no-store` responses may be refetched).

---

## 15. Progressive Enhancement and Accessibility

Progressive enhancement means the site works with HTML and CSS alone, and JavaScript adds convenience. Astro's architecture encourages this, but you must design for it.

### The checklist

1. Navigation uses real `<a href>` links; the router only enhances them.
2. Forms use `<form method="POST" action="...">` that works without JavaScript; an enhancement script or `<ClientRouter />` improves it.
3. Interactive widgets render a usable fallback in the HTML (for example, a native disclosure element before you upgrade it to a custom accordion).
4. Content is not injected only by JavaScript.
5. Critical styles are in CSS, not toggled by scripts after load.

### Example: tabs that work without JavaScript

```astro
<tab-group>
  <nav>
    <a href="#a">Overview</a>
    <a href="#b">Details</a>
  </nav>
  <section id="a"><h2>Overview</h2>...</section>
  <section id="b"><h2>Details</h2>...</section>
</tab-group>

<style>
  /* Without JS every section shows; with JS the element gets [data-ready] */
  tab-group[data-ready] section[hidden] { display: none; }
</style>

<script>
  class TabGroup extends HTMLElement {
    connectedCallback() {
      const sections = [...this.querySelectorAll('section')];
      const show = (id: string) => sections.forEach((s) => (s.hidden = s.id !== id));
      this.querySelectorAll('nav a').forEach((a) =>
        a.addEventListener('click', (e) => {
          e.preventDefault();
          show((a as HTMLAnchorElement).hash.slice(1));
        }),
      );
      this.dataset.ready = '';
      show(sections[0].id);
    }
  }
  customElements.define('tab-group', TabGroup);
</script>
```

Without JavaScript, the anchors still jump to the sections.

### Accessibility with view transitions

| Concern | What Astro does or what you should do |
|---|---|
| Screen readers do not know the page changed | Astro adds the route announcer that reads the new `<title>` |
| Reduced motion | Astro's CSS disables transition animations under `prefers-reduced-motion` |
| Focus after navigation | Astro restores focus for persisted elements; manage it yourself for custom UI |
| Skip links and landmarks | Keep them in the layout and test with keyboard only |
| Long animations | Keep under about 300 ms |

### Meaningful `<title>`

The announcer reads the document title after each swap, so every page needs a unique `<title>`.

### Testing

Test with JavaScript disabled in the browser devtools, with the keyboard only, and with a screen reader. For scripted checks use Playwright with `javaScriptEnabled: false` to assert that critical flows still work.

### Common mistakes

- Using `<div onclick>` instead of `<button>`.
- Hiding content with JS that is visible server-side, causing a flash. Prefer CSS and attributes.
- Animating large elements on low-power devices.

---

## 16. Troubleshooting and Real-World Patterns

### Symptom guide

| Symptom | Likely cause | Fix |
|---|---|---|
| Click handler works on first load, not after navigating | Listener attached once to an element that was swapped | Use `astro:page-load`, event delegation or a custom element |
| Handler runs twice or N times | Global listener registered inside `astro:page-load` | Register on `window`/`document` at top level once |
| `document is not defined` at build | Browser API used in frontmatter | Move into `<script>` |
| `customElements.define` throws "already defined" | Script evaluated twice | Guard with `customElements.get()` |
| Inline script runs again unexpectedly | Its text differs between pages, so it counts as a new script | Add a guard flag, or make the text identical |
| Persisted element resets | No matching persist element on the new page, or different name | Add the same `transition:persist` to both pages |
| Transition looks like a hard cut | Browser fallback mode set to `swap`/`none`, or reduced motion | Check `getFallback()` and OS settings |
| Third-party widget breaks after navigation | It initialises on load only | Re-initialise on `astro:page-load` |
| Styles flash during transition | New page loads stylesheet late | Put critical CSS in layout, rely on `transition:persist` for head links |

### Pattern: analytics that fires once per navigation

```astro
<script is:inline data-astro-rerun>
  window.gtag?.('event', 'page_view', { page_path: location.pathname });
</script>
```

### Pattern: active nav link

```astro
<script>
  function markActive() {
    document.querySelectorAll<HTMLAnchorElement>('nav a').forEach((a) => {
      a.toggleAttribute('aria-current', a.pathname === location.pathname);
    });
  }
  document.addEventListener('astro:page-load', markActive);
</script>
```

For simple cases, do this on the server instead: compare `Astro.url.pathname` in the layout and set `aria-current`. That works with no JavaScript at all.

### Pattern: theme toggle that survives navigation

```astro
<script is:inline>
  const apply = () => {
    const dark = localStorage.getItem('theme') === 'dark';
    document.documentElement.classList.toggle('dark', dark);
  };
  apply();
  document.addEventListener('astro:after-swap', apply);
</script>
```

The `astro:after-swap` event matters here because the swap replaces the `<html>` attributes with the new page's values.

### Pattern: page loading indicator

```astro
<div id="bar" hidden></div>
<script>
  const bar = document.getElementById('bar')!;
  document.addEventListener('astro:before-preparation', () => (bar.hidden = false));
  document.addEventListener('astro:after-preparation', () => (bar.hidden = true));
</script>
```

### Full-stack tips

- A prerendered page with `<ClientRouter />` pairs well with SSR pages for dashboards: the router treats both the same.
- Cache HTML responses properly (`Cache-Control`, route caching in the SSR notes). Router navigations fetch the same URLs.
- Use `Astro.url.pathname` in the layout to set `transition:name` only on pages where it makes sense.
- Keep `<ClientRouter />` out of pages that embed heavy third-party scripts that cannot be re-initialised.

---

## Quick Cheat Sheet

| Task | Code |
|---|---|
| Bundled client script | `<script>...</script>` (module, TypeScript, imports, de-duplicated) |
| Untouched script | `<script is:inline>` or any script with extra attributes |
| Pass server data | `data-*` attributes, `<script type="application/json" set:html={...}>`, `define:vars` |
| Attach behaviour to markup | Custom element with `connectedCallback` and `disconnectedCallback` |
| Lazy load heavy code | `await import('../x')` inside an event handler |
| Enable router | `import { ClientRouter } from 'astro:transitions'` then `<ClientRouter />` in `<head>` |
| Match elements across pages | `transition:name="unique-name"` |
| Choose animation | `transition:animate="slide"` / `"fade"` / `"none"` / `fade({ duration })` |
| Keep element or island alive | `transition:persist` (+ `transition:persist-props`) |
| Init on every page | `document.addEventListener('astro:page-load', fn)` |
| Edit incoming document | `astro:before-swap` and `event.newDocument` |
| Re-run inline script | `<script is:inline data-astro-rerun>` |
| Opt link or form out of router | `data-astro-reload` |
| Programmatic navigation | `import { navigate } from 'astro:transitions/client'` |
| Fallback modes | `<ClientRouter fallback="animate" />` (also `"swap"`, `"none"`) |
| Prefetch a link | `data-astro-prefetch` / `="viewport"` / `="false"` |
| Prefetch in code | `import { prefetch } from 'astro:prefetch'` |
| Native cross-document animation | CSS `@view-transition { navigation: auto; }` |

Events in order: `astro:before-preparation`, `astro:after-preparation`, `astro:before-swap`, `astro:after-swap`, `astro:page-load`.

| Old or wrong | Correct in Astro 7 |
|---|---|
| `<ViewTransitions />` | `<ClientRouter />` |
| `import { navigate } from 'astro:transitions'` | `import { navigate } from 'astro:transitions/client'` |
| `DOMContentLoaded` for page init | `astro:page-load` |
| Expect bundled script to re-run | Use `astro:page-load`, custom elements, or `data-astro-rerun` on inline scripts |

---

## Practice Questions

**1. What is the difference between `<script>` and `<script is:inline>` in an `.astro` file?**

<details>
<summary>Answer</summary>

A plain `<script>` is processed by Vite: it supports TypeScript and `import`, becomes `type="module"`, is minified and de-duplicated across component instances, and is either inlined or emitted as a hashed file in `/_astro/`. `is:inline` (or any extra attribute such as `async`) leaves the script exactly as written: no bundling, no imports, no de-duplication. In the real build output the first became `<script type="module">...</script>` with minified code, and the second stayed `<script>console.log('inline');</script>`.
</details>

**2. You want to pass a product id and price from frontmatter to a bundled script. What is the recommended way and why?**

<details>
<summary>Answer</summary>

Render them as `data-*` attributes on an element (`data-product-id={id}`) and read them from `element.dataset` in the script. This keeps the script bundled and typed. `define:vars` works too but turns the script into an unbundled inline script and serialises the values into the HTML. Remember that dataset values are strings, so convert numbers explicitly.
</details>

**3. Why are custom elements a good fit for Astro behaviour, especially with view transitions?**

<details>
<summary>Answer</summary>

The server renders normal HTML inside the custom element, the script is bundled once, and `connectedCallback` runs for every instance whenever it enters the DOM: on first load and also after the router swaps in a new page. Each instance has its own state, and `disconnectedCallback` (with an `AbortController`) cleans listeners up. A plain script that attached listeners once at load would not see newly swapped elements.
</details>

**4. What does `<ClientRouter />` add to the page, and where must it be placed?**

<details>
<summary>Answer</summary>

It must be inside `<head>` (usually the base layout). It outputs `<meta name="astro-view-transitions-enabled" content="true">`, a fallback meta tag, route-announcer styles and a bundled router script. The router intercepts same-origin link clicks and form submissions, fetches the next HTML, swaps the DOM with a view transition, handles history and scroll, and fires lifecycle events. The old name was `<ViewTransitions />`; in Astro 7 it is `ClientRouter` imported from `astro:transitions`.
</details>

**5. Two elements on a page both use `transition:name="card"`. What goes wrong and how do you fix it?**

<details>
<summary>Answer</summary>

View-transition names must be unique within a document, so duplicates break the transition (the browser skips it or animates the wrong element). Include a unique id in the name, such as `transition:name={`card-${post.slug}`}`, and use the same expression on the matching element in the destination page.
</details>

**6. A menu button works on the first page load but stops working after navigating with the router. List two correct fixes.**

<details>
<summary>Answer</summary>

Bundled scripts run only once, so the listener was attached to the old DOM node. Fix by (1) wrapping initialisation in `document.addEventListener('astro:page-load', ...)` so listeners attach to each new page, (2) using event delegation on a stable ancestor such as `document`, or (3) moving the behaviour into a custom element whose `connectedCallback` runs for every new instance. Avoid registering `window`/`document` listeners inside the page-load handler, which duplicates them.
</details>

**7. Give the lifecycle events in order and say which one replaces `DOMContentLoaded`.**

<details>
<summary>Answer</summary>

`astro:before-preparation` (cancelable, can replace the loader), `astro:after-preparation`, `astro:before-swap` (can edit `event.newDocument` or replace `event.swap`), `astro:after-swap`, then `astro:page-load`. `astro:page-load` replaces `DOMContentLoaded` because it fires after the initial load and after every router navigation.
</details>

**8. How do you make an inline script run again on every navigation, and how do you stop a link or form from being handled by the router?**

<details>
<summary>Answer</summary>

Add `data-astro-rerun` to an `is:inline` script. To make the router skip a link or form, add `data-astro-reload`, which forces a normal full page load (useful for file downloads and legacy endpoints). Links with `target`, `download`, a different origin or modifier keys are skipped automatically.
</details>

**9. What are the `fallback` options of `<ClientRouter />` and what does the default do?**

<details>
<summary>Answer</summary>

`"animate"` (default) simulates view-transition animations with CSS (using `data-astro-transition-fallback` rules, visible in the built CSS) in browsers lacking the native API; `"swap"` swaps the DOM instantly without animation; `"none"` makes the router step aside so the browser performs a normal navigation. `supportsViewTransitions` and `getFallback()` from `astro:transitions/client` let you check at runtime.
</details>

**10. When is prefetching enabled, what are the strategies, and what is the main safety rule for on-demand routes?**

<details>
<summary>Answer</summary>

Prefetch is enabled by default on pages that use `<ClientRouter />` (with `prefetchAll` defaulting to true); otherwise set `prefetch` in `astro.config.mjs` and add `data-astro-prefetch`. Strategies are `tap`, `hover` (default), `viewport` and `load`; use `data-astro-prefetch="false"` to exclude a link, or `prefetch: false` to disable globally. Because prefetching issues `GET` requests, never prefetch routes with side effects (logout, one-time tokens, mark-as-read); keep such actions as POST or exclude them.
</details>
