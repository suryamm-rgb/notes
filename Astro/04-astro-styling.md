# Astro Styling

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Styling Options at a Glance](#1-styling-options-at-a-glance)
2. [Scoped Styles in Components](#2-scoped-styles-in-components)
3. [How Scoping Works Under the Hood](#3-how-scoping-works-under-the-hood)
4. [Global Styles with isglobal and global](#4-global-styles-with-isglobal-and-global)
5. [Importing CSS Files](#5-importing-css-files)
6. [CSS Variables and definevars](#6-css-variables-and-definevars)
7. [Combining Classes with classlist](#7-combining-classes-with-classlist)
8. [Sass and SCSS](#8-sass-and-scss)
9. [CSS Modules](#9-css-modules)
10. [Tailwind CSS 4 with the Vite Plugin](#10-tailwind-css-4-with-the-vite-plugin)
11. [PostCSS and Lightning CSS](#11-postcss-and-lightning-css)
12. [Inline vs Bundled Stylesheets](#12-inline-vs-bundled-stylesheets)
13. [Dark Mode](#13-dark-mode)
14. [Styling Framework Components](#14-styling-framework-components)
15. [Styling Markdown and CMS Content](#15-styling-markdown-and-cms-content)
16. [Fonts with the Built-in Fonts API](#16-fonts-with-the-built-in-fonts-api)
17. [CSS Ordering, Specificity and Debugging](#17-css-ordering-specificity-and-debugging)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. Styling Options at a Glance

Astro uses Vite, so every style approach the Vite ecosystem supports works.

| Approach | Where | Scope |
|---|---|---|
| `<style>` in a `.astro` file | Component | Scoped to that component by default |
| `<style is:global>` or `:global()` | Component | Global |
| `import '../styles/x.css'` | Frontmatter or script | Global |
| CSS Modules `x.module.css` | Import as an object | Locally hashed class names |
| Sass/SCSS/Less/Stylus | `lang="scss"` or imported files | Same as CSS (install the preprocessor) |
| Tailwind CSS | Utility classes + Vite plugin | Global utilities |
| Inline `style` attribute | Template | Element |
| `class:list` and `define:vars` | Template | Dynamic |
| UI framework styles | Inside React/Vue/Svelte components | Per framework conventions |

In the scratch project, one page used five of them at once (CSS Module, SCSS, scoped, `:global`, `is:global`) and the built CSS (inlined in the page) was:

```css
._box_1tq9p_1{padding:1rem}
.fancy{color:#123456}.fancy .inner{margin:0}
.x[data-astro-cid-4jwcyipz]{color:#00f}
.x[data-astro-cid-4jwcyipz] span{color:green}
body{margin:0}
.g{color:pink}
```

Notice how each flavor compiled: module class hashed, SCSS compiled, scoped selector with a data attribute, `:global(span)` left bare, and `is:global` untouched.

---

## 2. Scoped Styles in Components

A `<style>` tag in an `.astro` file affects **only that component's elements**:

```astro
---
const { title } = Astro.props;
---
<article class="card">
  <h2>{title}</h2>
  <p>Text</p>
</article>

<style>
  .card { border: 1px solid var(--brand); padding: 1rem; }
  h2 { color: red; }      /* only this component's h2 */
  p { margin: 0; }
</style>
```

Facts:

- You may write **element selectors** (`h2`, `p`) without worrying that they leak: they are scoped.
- Class names do not need to be unique across the app.
- Styles are collected and emitted **once per page** no matter how many times the component is used.
- Child components' internals are not affected. To style a child's root, pass a `class` that the child forwards, or use `:global`.
- Scoped CSS can use modern CSS: nesting, `:has()`, container queries, `@layer`, custom properties.
- You can have multiple `<style>` tags in one component.
- `@media` and `@keyframes` inside scoped styles work; keyframe names are not hashed, so keep them unique or use a prefix.

**Common mistake:** styling elements produced by a `set:html` string or by Markdown inside a scoped style. Those elements do not carry the scoping attribute, so the rule never matches. Use `:global()` for them (section 4 and 15).

---

## 3. How Scoping Works Under the Hood

Astro adds a generated attribute (default strategy `'attribute'`) to every element in the component and appends it to every selector. Real output from the scratch build for `Card.astro`:

```html
<style>.card[data-astro-cid-yk4hkwyg]{border:1px solid var(--brand)}
h2[data-astro-cid-yk4hkwyg]{color:red}</style>
...
<article class="card" data-astro-cid-yk4hkwyg><h2 data-astro-cid-yk4hkwyg="true">Hello</h2>
```

The `scopedStyleStrategy` config option changes the mechanism:

| Strategy | Selector produced | Specificity |
|---|---|---|
| `'attribute'` (default) | `.card[data-astro-cid-xxxx]` | +1 (attribute) |
| `'class'` | `.card.astro-xxxx` | +1 (class) |
| `'where'` | `:where(.astro-xxxx)` appended | **+0**, no increase |

We built with `scopedStyleStrategy: 'where'` and `build.inlineStylesheets: 'never'`:

```css
.card:where(.astro-yk4hkwyg){border:1px solid var(--brand)}
h2:where(.astro-yk4hkwyg){color:red}
```

and the HTML element got `class="x astro-qp2gz5pf"` (the attribute `data-astro-cid` was gone). The `'where'` strategy keeps your component CSS at the specificity you wrote, which is nice when mixing with utility classes: a plain `.p-4` utility will not lose to `.card[data-astro-cid]`. The trade-off is that a global `h2 { ... }` rule can now beat a component's own `h2 { ... }` since the scoped one has lower specificity than before.

Use `'class'` if you set `class` dynamically and still want specificity +1; `'attribute'` is the safest if you manipulate `class` on the client (JavaScript replacing the whole class string cannot remove a data attribute).

---

## 4. Global Styles with `is:global` and `:global()`

### `:global()` for one selector

```astro
<style>
  .post :global(h2) { margin-top: 2rem; }          /* h2 inside .post, even if not from this component */
  .post :global(a:hover) { text-decoration: none; }
  :global(body) { margin: 0; }                      /* globally */
</style>
```

Our compiled output: `.x[data-astro-cid-4jwcyipz] span{color:green}` (descendant `span` unscoped) and `body{margin:0}`.

### `<style is:global>` for a whole block

```astro
<style is:global>
  :root { --brand: #7c3aed; }
  html { scroll-behavior: smooth; }
  .prose h2 { margin-top: 2rem; }
</style>
```

Compiled: `.g{color:pink}` with no attribute added.

### Mixing

You can have a scoped `<style>` and a `<style is:global>` in the same file.

### Rule of thumb

- Resets, typography, CSS variables on `:root` -> a real global stylesheet imported in the base layout (section 5).
- Component-specific tweaks -> scoped `<style>`.
- Reaching into Markdown, CMS HTML or a child you do not control -> `:global()` under a scoped parent selector, so the leak stays contained to that component.

**Common mistake:** `<style is:global>` inside a component that is used on every page. The rules are global, so changing them changes the entire site. Move it to the global stylesheet to make the intent explicit.

---

## 5. Importing CSS Files

Import in the frontmatter of a layout or page (or in a `<script>`):

```astro
---
import '../styles/global.css';
import 'normalize.css/normalize.css';  // from node_modules
---
```

Behavior:

- Imported CSS is processed by Vite (PostCSS, Lightning CSS minification, `@import` inlining), bundled and de-duplicated per page.
- It is **global**, as usual for plain CSS.
- Order follows import order and the component tree; global CSS imported in the layout comes before page-level scoped CSS.
- In our build the layout's `import '../styles/global.css'` produced one `Base.<hash>.css` file linked from every page (roughly 9 KB in one test, depending on which Tailwind utilities were used), while small scoped `<style>` blocks were inlined into the HTML.
- You can also use a `<link rel="stylesheet" href="/styles/x.css">` to a file in `public/`, but that skips optimization and bundling. Use it only for files you must reference by URL (third-party widgets, user-editable themes).
- `@import url(...)` of a remote font stylesheet inside CSS works but blocks rendering. Prefer the fonts API (section 16).
- Importing from a package: `import 'some-lib/styles.css'` works when the package exports it.

Importing a stylesheet **as a string** (to inline it yourself):

```astro
---
import css from '../styles/critical.css?inline';
---
<style set:html={css}></style>
```

---

## 6. CSS Variables and `define:vars`

CSS custom properties are the way to share design tokens:

```css
/* src/styles/global.css */
:root {
  --brand: #7c3aed;
  --space: 1rem;
  --radius: 0.5rem;
}
```

```astro
<style>
  .card { border: 1px solid var(--brand); padding: var(--space); border-radius: var(--radius); }
</style>
```

Our scratch card used `var(--brand)` from the global file and compiled to `.card[data-astro-cid-...]{border:1px solid var(--brand)}`.

To pass **server-side values** (props, computed colors) into CSS use `define:vars` on `<style>`:

```astro
---
const { accent = 'tomato' } = Astro.props;
---
<p id="v">hi</p>
<style define:vars={{ accent }}>
  #v { color: var(--accent); }
</style>
```

Observed output: `<p id="v" style="--accent: tomato;" data-astro-cid-...>hi</p>`. In the scratch page, **every** top-level element of the component (an `<h1>`, a `<code>`) received the inline `style="--color: tomato;"` too, and so did a slotted `<span>` written in that page. Prefer setting the property on a single wrapper through an inline style yourself if you want precision:

```astro
<div class="theme" style={`--accent: ${accent}`}> ... </div>
```

You can also use `style={{ '--accent': accent }}` object syntax.

---

## 7. Combining Classes with `class:list`

`class:list` builds class strings from conditions (no `clsx` import needed):

```astro
---
const { active = false, size = 'md', class: extra } = Astro.props;
---
<a class:list={['btn', `btn-${size}`, { active }, extra]}><slot /></a>
```

Real output from `Card.astro`: `<article class="card extra empty">`. With **Tailwind**, dynamic class names must exist as complete strings in your source so the scanner finds them: write `size === 'lg' ? 'px-6 py-3' : 'px-4 py-2'` instead of `` `px-${n}` ``.

If a component receives a `class` and merges it with its own, Tailwind classes that conflict (`p-2` vs `p-4`) are both emitted and the CSS order decides; use a `tailwind-merge` helper when you need "last one wins":

```ts
// src/lib/cn.ts
import { twMerge } from 'tailwind-merge';
import { clsx, type ClassValue } from 'clsx';
export const cn = (...inputs: ClassValue[]) => twMerge(clsx(inputs));
```

---

## 8. Sass and SCSS

Install the preprocessor; Vite handles the rest.

```bash
npm i -D sass
```

Use it in a file:

```scss
// src/styles/vars.scss
$brand: #7c3aed;
@mixin card { padding: 1rem; border: 1px solid $brand; }
```

```astro
---
import '../styles/main.scss';
---
```

or inline in a component:

```astro
<div class="fancy"><p class="inner">scss</p></div>
<style lang="scss">
  $c: #123456;
  .fancy { color: $c; .inner { margin: 0; } }
</style>
```

Our file-based test: `Fancy.scss` containing `$c: #123456; .fancy { color: $c; .inner { margin: 0; } }` compiled to `.fancy{color:#123456}.fancy .inner{margin:0}`.

Tips:

- `lang="scss"` inside an `.astro` `<style>` is **still scoped** by default.
- To share variables/mixins across files, use the modern `@use`:

```scss
@use '../styles/vars' as v;
.btn { color: v.$brand; }
```

- Global injection of variables into every Sass file can be configured through Vite:

```js
export default defineConfig({
  vite: {
    css: {
      preprocessorOptions: {
        scss: { additionalData: `@use "/src/styles/vars" as *;` },
      },
    },
  },
});
```

  (Standard Vite option; not exercised in our build.)
- Native CSS now covers many reasons people used Sass (nesting, custom properties, `color-mix()`), so ask whether you still need it.
- `.sass`, `.less` and `.styl` work the same way with the corresponding package installed.

---

## 9. CSS Modules

Name the file `*.module.css` (or `.module.scss`) and import it as an object. The class names are hashed, giving you local scope outside of `.astro` files (useful in framework components too).

```css
/* src/components/Styled.module.css */
.box { padding: 1rem; }
```

```astro
---
import styles from './Styled.module.css';
---
<div class={styles.box}>module</div>
```

Real output:

```html
<div class="_box_1tq9p_1" data-astro-cid-4jwcyipz>module</div>
```

and the CSS `._box_1tq9p_1{padding:1rem}`.

In React or Preact components:

```tsx
import styles from './Button.module.css';
export default function Button({ children }: { children: React.ReactNode }) {
  return <button className={styles.btn}>{children}</button>;
}
```

Notes:

- Add `composes:` and `:global(...)` as in any CSS Modules setup.
- The hashed names appear in markup, so they work with SSR and hydration without mismatches.
- With TypeScript, the shipped `astro/client` types declare `*.module.css` as `CSSModuleClasses`.

---

## 10. Tailwind CSS 4 with the Vite Plugin

The **current official setup** (Tailwind 4) uses the Tailwind Vite plugin directly. The old `@astrojs/tailwind` integration is for Tailwind 3 and is not needed.

```bash
npx astro add tailwind
# or manually:
npm i tailwindcss @tailwindcss/vite
```

```js
// astro.config.mjs
import { defineConfig } from 'astro/config';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
  vite: {
    plugins: [tailwindcss()],
  },
});
```

```css
/* src/styles/global.css */
@import "tailwindcss";
```

```astro
---
import '../styles/global.css';   // in your base layout
---
<h1 class="text-3xl font-bold underline">Hello</h1>
```

From the Astro CLI source: `astro add tailwind` writes exactly `@import "tailwindcss";` as the global CSS stub and then asks you to finish configuration if needed. In our scratch build the generated stylesheet began with `/*! tailwindcss v4.3.5 | MIT License */`.

Configuration is now **in CSS**, there is no `tailwind.config.js` by default:

```css
@import "tailwindcss";

@theme {
  --color-brand: #7c3aed;
  --font-display: "Inter", sans-serif;
  --breakpoint-3xl: 120rem;
}

@custom-variant dark (&:where([data-theme=dark], [data-theme=dark] *));
```

With that theme, `text-brand` produced `.text-brand{color:var(--color-brand)}` and `bg-white` produced `.bg-white{background-color:var(--color-white)}` in our build.

### The `@apply` gotcha inside Astro component styles

Component `<style>` blocks are processed separately from your main CSS, so they do not know your theme. Using `@apply` without a reference fails the build. Real error:

```text
[ERROR] [vite] Build failed in 272ms
Cannot apply unknown utility class `rounded`. Are you using CSS modules or similar and missing `@reference`?
```

The fix is the `@reference` directive at the top of that `<style>`:

```astro
<button class="btn">go</button>
<style>
  @reference "../styles/global.css";
  .btn { @apply rounded bg-brand px-4 py-2 text-white; }
</style>
```

Output after the fix (scoped, using the theme variables):

```css
.btn[data-astro-cid-ut5qxp75]{background-color:var(--color-brand,#7c3aed);padding-inline:calc(var(--spacing,.25rem) * 4);...;border-radius:.25rem}
```

Prefer utility classes directly in markup; reach for `@apply` only for repeated patterns.

### Other Tailwind tips

- Tailwind scans your source files automatically for class names (including `.astro`, `.md`, `.tsx`). Classes assembled from fragments (`` `bg-${color}-500` ``) are not found; use complete names.
- To pull in sources outside the project, use `@source "../node_modules/some-ui-lib";` in the CSS.
- Typography plugin: `npm i @tailwindcss/typography` and `@plugin "@tailwindcss/typography";` in the CSS; then wrap Markdown in `<article class="prose dark:prose-invert">`.
- You can mix Tailwind utilities with scoped CSS in the same component.
- If you also use a framework integration (React), the same CSS applies to the islands because Tailwind sees their class names.
- Using the `'where'` scoping strategy (section 3) avoids the specificity conflicts between scoped CSS and utilities.

---

## 11. PostCSS and Lightning CSS

Vite supports **PostCSS** out of the box. Create `postcss.config.cjs` (or `.mjs`, `.js` in an ESM project) at the project root and Astro applies it to all CSS:

```js
// postcss.config.mjs
export default {
  plugins: {
    'postcss-preset-env': { stage: 2 },
    autoprefixer: {},
  },
};
```

This was not run for these notes (unverified locally), but it is standard Vite behavior. Notes:

- Tailwind 4 does **not** need a PostCSS config when you use the Vite plugin.
- Production CSS minification in Vite is done by **Lightning CSS** in this setup. Our build printed warnings like `[lightningcss minify] Unknown at rule: @theme` in a configuration where the Tailwind plugin was not installed but a stylesheet still contained `@import "tailwindcss"` and `@theme`. That is the symptom of a missing `tailwindcss()` Vite plugin in one of the config files: the CSS was minified without being processed by Tailwind first. If you see it, check `vite.plugins`.
- To control targets or features use Vite's `css.lightningcss` and `build.cssTarget` options inside `vite:` in the Astro config.

---

## 12. Inline vs Bundled Stylesheets

`build.inlineStylesheets` controls whether the built CSS is inlined into `<style>` in the HTML or emitted as a file and linked:

| Value | Behavior |
|---|---|
| `'auto'` (default) | Small stylesheets (under Vite's `assetsInlineLimit`, 4 KB by default) are inlined; larger ones are linked |
| `'always'` | Inline everything |
| `'never'` | Always emit `.css` files and link them |

What we saw:

- With the default `'auto'`, the home page contained an inline `<style>` with the `Card` rules (a few hundred bytes) **and** a `<link rel="stylesheet" href="/_astro/Base.DnLd6O0c.css">` for the larger Tailwind-based layout CSS.
- With `'never'` every page linked a file, for example `<link rel="stylesheet" href="/_astro/global.BnJkkLYh.css">` and `<link rel="stylesheet" href="/_astro/tw.DSHeXM6w.css">`.

Which to choose:

- **Inline** removes a request, good for tiny sites and above-the-fold CSS, but cannot be cached across pages, so repeat visitors re-download it with every HTML page.
- **Linked** files are cached across pages and hashed so your host can cache them for a long time (configure long-lived `Cache-Control` for `/_astro/*` on your host).
- Mixed `'auto'` is a good default for most sites.

Related notes:

- Astro also emits `<link rel="stylesheet">` for CSS imported from layouts. With HTTP/2 or HTTP/3 the extra request is cheap.
- If you set a strict **CSP** with `security.csp`, inline `<style>` tags need hashes. Astro can compute them for you, or choose `'never'` to avoid inline styles.
- You can disable HTML minification with `compressHTML: false` if you want readable output when debugging.

---

## 13. Dark Mode

Three common strategies:

### 1. Follow the OS only (pure CSS)

```css
:root { --bg: #fff; --fg: #111; color-scheme: light dark; }
@media (prefers-color-scheme: dark) {
  :root { --bg: #111; --fg: #eee; }
}
body { background: var(--bg); color: var(--fg); }
```

### 2. Manual toggle with a data attribute (works without JS flash)

```astro
<html lang="en" data-theme="light">
  <head>
    <script is:inline>
      // Runs before first paint, avoids the flash of the wrong theme
      const stored = localStorage.getItem('theme');
      const prefersDark = matchMedia('(prefers-color-scheme: dark)').matches;
      document.documentElement.dataset.theme = stored ?? (prefersDark ? 'dark' : 'light');
    </script>
  </head>
  <body>
    <button id="theme-toggle" aria-label="Toggle theme">Toggle</button>
    <slot />
    <script>
      const root = document.documentElement;
      document.getElementById('theme-toggle')?.addEventListener('click', () => {
        const next = root.dataset.theme === 'dark' ? 'light' : 'dark';
        root.dataset.theme = next;
        localStorage.setItem('theme', next);
      });
    </script>
  </body>
</html>
```

```css
:root, [data-theme="light"] { --bg: #fff; --fg: #111; }
[data-theme="dark"] { --bg: #111; --fg: #eee; }
```

The head script uses **`is:inline`** on purpose. A bundled script is deferred (type module) and would run after first paint, giving a flash. In our build the inline script was emitted verbatim in the head.

### 3. Tailwind 4 dark variant tied to the attribute

Tailwind's default `dark:` variant follows the OS. To drive it from `data-theme` add a custom variant:

```css
@import "tailwindcss";
@custom-variant dark (&:where([data-theme=dark], [data-theme=dark] *));
```

Utilities like `dark:bg-zinc-900` then compile to (real output):

```css
.dark\:bg-zinc-900:where([data-theme=dark],[data-theme=dark] *){background-color:var(--color-zinc-900)}
```

Tips:

- Set `color-scheme: light dark` so native form controls and scrollbars match.
- With view transitions (`<ClientRouter />`) the document element is swapped on navigation. Re-apply the theme in the `astro:after-swap` event so the attribute survives. See the client scripts note.
- Store the preference in a cookie instead of `localStorage` if you render the page on demand and want the server to output the correct `data-theme` on first byte.

---

## 14. Styling Framework Components

Each framework has its own style story, and they all work inside Astro islands:

| Framework | Options |
|---|---|
| React / Preact | CSS Modules (`*.module.css`), plain CSS imports, Tailwind classes, CSS-in-JS libraries that support SSR |
| Vue | `<style scoped>` in SFCs, CSS Modules (`<style module>`), Tailwind |
| Svelte | Component `<style>` (scoped automatically), `:global()` |
| Solid | CSS Modules, Tailwind |

Rules specific to Astro:

1. **Astro scoped styles do not reach inside islands.** A selector `.card button` in an `.astro` file does not match a `<button>` rendered by React, because it lacks the `data-astro-cid` attribute. Style islands from within themselves, or with `:global()`.
2. **Global stylesheets apply everywhere**, including inside islands. Utility classes (Tailwind) are the easiest shared layer across frameworks.
3. **CSS imported in a framework component** is collected by Vite and linked on pages that use the component, even if the island is `client:only`.
4. **CSS-in-JS** (styled-components, Emotion) needs runtime support and often extra SSR configuration; many have hydration caveats. Prefer CSS Modules or Tailwind in islands.
5. Passing a class from an Astro parent to a React island: pass it as a prop (`className`), the same as in plain React.

```astro
---
import Counter from '../components/Counter.tsx';
---
<Counter client:visible className="rounded border p-4" />
```

6. Mixing frameworks in one page is fine; each brings only its own runtime and styles.

Example React component styled with a Module:

```tsx
// src/components/Counter.tsx
import { useState } from 'react';
import styles from './Counter.module.css';

export default function Counter({ start = 0 }: { start?: number }) {
  const [n, setN] = useState(start);
  return <button className={styles.btn} onClick={() => setN(n + 1)}>Clicked {n}</button>;
}
```

---

## 15. Styling Markdown and CMS Content

Markdown renders to plain HTML elements without your component's scope attribute. Three ways to style them:

**A. Wrap and use `:global()` in a scoped style**

```astro
---
const { Content } = await render(entry);
---
<article class="prose"><Content /></article>

<style>
  .prose :global(h2) { margin-top: 2rem; }
  .prose :global(pre) { overflow-x: auto; }
  .prose :global(img) { max-width: 100%; height: auto; }
</style>
```

**B. Tailwind Typography**: `<article class="prose dark:prose-invert max-w-none"><Content /></article>`.

**C. A global stylesheet**: `.markdown h2 { ... }` imported in the base layout.

Code blocks: by default Astro uses Shiki, which writes **inline styles** (colors) on every token, and adds `class="astro-code github-dark"` on the `<pre>`. Our real output:

```html
<pre class="astro-code github-dark" style="background-color:#24292e;color:#e1e4e8; overflow-x: auto;" tabindex="0" data-language="ts"><code>...
```

To support light and dark themes you can configure dual themes and switch with CSS variables (see the content collections note for `markdown.shikiConfig`):

```css
@media (prefers-color-scheme: dark) {
  .astro-code, .astro-code span {
    color: var(--shiki-dark) !important;
    background-color: var(--shiki-dark-bg) !important;
  }
}
```

The `<Code>` component (`import { Code } from 'astro:components'`) renders highlighted code with the same options inside `.astro` files.

---

## 16. Fonts with the Built-in Fonts API

Astro has a built-in fonts feature (stable; in the installed config types it is marked `@version 6.0.0`). It downloads fonts at build time, self-hosts them, adds `font-display`, generates fallbacks and optional preload links.

```js
// astro.config.mjs
import { defineConfig, fontProviders } from 'astro/config';

export default defineConfig({
  fonts: [
    {
      provider: fontProviders.fontsource(),
      name: 'Inter',
      cssVariable: '--font-inter',
      weights: [400, 700],
      subsets: ['latin'],
    },
  ],
});
```

Add the `<Font />` component once in the layout head:

```astro
---
import { Font } from 'astro:assets';
---
<head>
  <Font cssVariable="--font-inter" preload />
</head>
```

and use the CSS variable:

```css
body { font-family: var(--font-inter); }
```

Real build log and output with the `fontsource` provider:

```text
[assets] Copying fonts (4 files)...
```

```html
<style>@font-face{font-family:Inter-e520c50bbc3c1740;src:url("/_astro/fonts/1b7f9e9ed1336270.woff2") format("woff2");font-display:swap;unicode-range:U+0000-00FF,...;font-weight:400;font-style:normal;}...
<link rel="preload" href="/_astro/fonts/1b7f9e9ed1336270.woff2" as="font" type="font/woff2" crossorigin>
```

The generated `font-family` name is a hashed alias and `font-display: swap` is set for you. The font files were copied to `dist/_astro/fonts/` and served from your own origin, so no third-party request at runtime. The `<Font>` component is imported from `astro:assets`.

Built-in providers in the installed version: `adobe`, `bunny`, `fontshare`, `fontsource`, `google`, `googleicons`, `local`, `npm`.

Options per font (from the installed types): `weights`, `styles`, `subsets`, `formats`, `display`, `fallbacks`, `optimizedFallbacks`, `unicodeRange`, `stretch`, `featureSettings`, `variationSettings`, `options` (provider specific).

Errors worth recognising. When we used `<Font cssVariable="--font-inter" />` in a build whose config did not declare the font, it failed with:

```text
[FontFamilyNotFound] No data was found for the `"--font-inter"` family passed to the `<Font>` component.
  Hint: This is often caused by a typo. Check that the `<Font />` component is using a `cssVariable` specified in your config.
```

Local fonts:

```js
fonts: [{
  provider: fontProviders.local(),
  name: 'MyFont',
  cssVariable: '--font-my',
  options: {
    variants: [{ weight: 400, style: 'normal', src: ['./src/assets/fonts/MyFont-Regular.woff2'] }],
  },
}]
```

(The `local` provider shape follows the type definitions; we did not run it.)

Tips:

- Preload only the one or two files used above the fold (`preload` accepts filters); preloading everything hurts more than it helps.
- Tailwind: reference the variable in the theme: `@theme { --font-sans: var(--font-inter), system-ui, sans-serif; }`.
- Fewer weights and `subsets: ['latin']` keep the download small.

---

## 17. CSS Ordering, Specificity and Debugging

- **Order**: CSS from the layout's imports is emitted first; then component CSS in the order components appear in the page tree. If two rules have equal specificity the later one wins. Scoped selectors have +1 specificity (`'attribute'` and `'class'`), which usually keeps them above global resets.
- **Layers**: use `@layer` to make order explicit: `@layer reset, base, components, utilities;` at the top of your global CSS. Tailwind 4 already uses layers (`@layer theme, base, components, utilities;`).
- **Dev vs build**: in dev, styles are injected by Vite and may flash if the order differs; always verify with `astro build && astro preview`.
- **Check the output**: `grep -o '<style>.*</style>' dist/index.html` and `ls dist/_astro/*.css`.
- **Unused CSS**: scoped styles that match nothing are still emitted; Astro does not purge them. Remove dead styles manually; Tailwind only emits classes it finds.
- **`!important` fights**: usually a sign that global and scoped specificity are fighting; consider the `'where'` strategy or layers.
- **Browser dev tools**: look for `data-astro-cid-*` or `astro-*` class names to see which component a rule came from. The dev toolbar's "inspect" app also helps.
- **Dev warning**: `[lightningcss minify] Unknown at rule: @theme` means Tailwind directives reached the minifier unprocessed (the Vite plugin is missing from the config actually used).

---

## Quick Cheat Sheet

| Need | Do this |
|---|---|
| Component styles | `<style>` in `.astro` (scoped by default) |
| Style an element you do not control | `.parent :global(h2) { }` |
| Global block | `<style is:global>` |
| Global stylesheet | `import '../styles/global.css'` in the base layout |
| Server value into CSS | `<style define:vars={{ color }}>` then `var(--color)` |
| Conditional classes | `class:list={['a', { b: flag }, extra]}` |
| Sass | `npm i -D sass`, `lang="scss"` or import `.scss` |
| CSS Modules | `import s from './x.module.css'`, `class={s.box}` |
| Tailwind 4 | `npm i tailwindcss @tailwindcss/vite`, plugin in `vite.plugins`, `@import "tailwindcss";` |
| `@apply` in component style | Add `@reference "../styles/global.css";` first |
| Theme tokens | `@theme { --color-brand: ... }` in CSS |
| Specificity-neutral scoping | `scopedStyleStrategy: 'where'` |
| Inline vs file CSS | `build.inlineStylesheets` set to `'auto'`, `'always'` or `'never'` |
| Dark mode, no flash | `<script is:inline>` in head setting `data-theme` |
| Tailwind dark variant by attribute | `@custom-variant dark (&:where([data-theme=dark], [data-theme=dark] *));` |
| Fonts | `fonts: [{ provider: fontProviders.fontsource(), name, cssVariable }]` + `<Font cssVariable="--x" />` from `astro:assets` |
| Highlighted code | Shiki inline styles on `<pre class="astro-code ...">` |
| Debug CSS | `astro build`, inspect `dist/_astro/*.css` and `<style>` in HTML |

---

## Practice Questions

**1. You write `h2 { color: red; }` in a component's `<style>`. Will it recolor every `h2` on the page? How does Astro scope it?**

<details><summary>Answer</summary>

No, only `h2` elements rendered by that component. By default Astro adds a `data-astro-cid-<hash>` attribute to the component's elements and rewrites the selector to `h2[data-astro-cid-<hash>]`. The strategy can be changed with `scopedStyleStrategy` to `'class'` or `'where'` (`:where(.astro-<hash>)`, zero added specificity).

</details>

**2. A rule inside a scoped style does not affect the HTML generated by `<Content />` or `set:html`. Why and what is the fix?**

<details><summary>Answer</summary>

Those elements do not receive the scoping attribute because they are not part of the component's template. Wrap the content and use `:global()` under a scoped parent: `.prose :global(h2) { ... }`, or use a global stylesheet or Tailwind Typography.

</details>

**3. Your build fails with "Cannot apply unknown utility class `rounded`... missing `@reference`". What happened?**

<details><summary>Answer</summary>

Tailwind 4 processes each component `<style>` independently and it does not know your theme or utilities. Add `@reference "../styles/global.css";` (the path to your Tailwind entry CSS) at the top of that `<style>` block, or avoid `@apply` and use utility classes in the markup.

</details>

**4. What is the current official way to add Tailwind to Astro, and what does the config file look like?**

<details><summary>Answer</summary>

Install `tailwindcss` and `@tailwindcss/vite` (or run `astro add tailwind`), add `vite: { plugins: [tailwindcss()] }` to `astro.config.mjs`, and import a CSS file that contains `@import "tailwindcss";` in your base layout. Customization happens in CSS with `@theme` and `@custom-variant`; there is no `tailwind.config.js` by default and the old `@astrojs/tailwind` integration (Tailwind 3) is not used.

</details>

**5. What is the difference between `build.inlineStylesheets` values `'auto'`, `'always'` and `'never'`?**

<details><summary>Answer</summary>

`'auto'` inlines small stylesheets (under the Vite asset inline limit, about 4 KB) and links larger ones; `'always'` inlines all CSS into `<style>` tags; `'never'` always emits files under `/_astro/` and links them. Inline saves a request but cannot be cached across pages; linked files are hashed and cache well. With a strict CSP, inline styles need hashes.

</details>

**6. Why must a dark-mode theme script in `<head>` be `is:inline`?**

<details><summary>Answer</summary>

A normal `<script>` is bundled as a deferred module that executes after the first paint, so the page would flash the wrong theme. `is:inline` outputs the code verbatim in the head and runs it immediately, setting `data-theme` before the body renders. It also cannot import modules, which is fine for that small snippet.

</details>

**7. How do you make Tailwind's `dark:` utilities follow a `data-theme="dark"` attribute instead of the OS setting?**

<details><summary>Answer</summary>

Declare a custom variant in your CSS: `@custom-variant dark (&:where([data-theme=dark], [data-theme=dark] *));`. Then `dark:bg-zinc-900` compiles to `.dark\:bg-zinc-900:where([data-theme=dark],[data-theme=dark] *){...}` as we saw in the build output.

</details>

**8. When you use `define:vars` on a `<style>`, where do the variables end up?**

<details><summary>Answer</summary>

They are written as an inline `style="--name: value;"` attribute on the elements of that component's template (every top-level element in our test, including slotted elements authored in the same file), and your CSS reads them with `var(--name)`. For precise control, set the custom property yourself on one wrapper with `style={{ '--accent': accent }}`.

</details>

**9. Your CSS Modules import returns an object. How do you use it in an `.astro` file and in a React component?**

<details><summary>Answer</summary>

`import styles from './Box.module.css';` then `class={styles.box}` in Astro and `className={styles.box}` in React. The class names are hashed (we saw `_box_1tq9p_1`), so they are locally scoped and safe across SSR and hydration.

</details>

**10. How do you self-host a Google or Fontsource font with the built-in fonts API and use it in CSS?**

<details><summary>Answer</summary>

Add an entry to `fonts` in `astro.config.mjs` with `provider: fontProviders.fontsource()` (or `google()`), `name`, `cssVariable` and options such as `weights` and `subsets`. Render `<Font cssVariable="--font-inter" preload />` from `astro:assets` in the layout head and use `font-family: var(--font-inter)`. The build downloads the files into `dist/_astro/fonts/`, adds `@font-face` with `font-display: swap` and optional preload links. Using `<Font>` with a variable not present in the config throws `FontFamilyNotFound`.

</details>
