# Astro Islands and Framework Integrations

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Islands Recap and Why They Exist](#1-islands-recap-and-why-they-exist)
2. [Adding a UI Framework Integration](#2-adding-a-ui-framework-integration)
3. [Using a Framework Component Without Hydration](#3-using-a-framework-component-without-hydration)
4. [Client Directives Overview](#4-client-directives-overview)
5. [clientload and clientidle](#5-clientload-and-clientidle)
6. [clientvisible and clientmedia](#6-clientvisible-and-clientmedia)
7. [clientonly](#7-clientonly)
8. [What the Browser Receives](#8-what-the-browser-receives)
9. [Passing Props Across the Island Boundary](#9-passing-props-across-the-island-boundary)
10. [Passing Children and Named Slots](#10-passing-children-and-named-slots)
11. [Mixing Frameworks on One Page](#11-mixing-frameworks-on-one-page)
12. [Sharing State with Nanostores](#12-sharing-state-with-nanostores)
13. [Other Ways to Communicate Between Islands](#13-other-ways-to-communicate-between-islands)
14. [Server Islands with serverdefer](#14-server-islands-with-serverdefer)
15. [Server Island Fallback, Props and Security](#15-server-island-fallback-props-and-security)
16. [Hydration Pitfalls](#16-hydration-pitfalls)
17. [Choosing Between Islands, Scripts and Server Islands](#17-choosing-between-islands-scripts-and-server-islands)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. Islands Recap and Why They Exist

Astro pages are static HTML by default. An **island** is an interactive UI component embedded in that HTML that loads its own JavaScript and hydrates independently. Everything outside islands stays HTML and CSS.

Why this matters for full-stack work:

- A product page might be 95 percent text and images and 5 percent interactive (add to cart, image gallery, reviews). Only those parts ship JavaScript.
- Each island gets its own **loading strategy**, so the cart button can hydrate immediately while the comments widget waits until it scrolls into view.
- Islands are isolated: an error or slow load in one does not break the others.
- Islands can be written in different frameworks.

Two different kinds of "island" exist in Astro:

| | Client islands (`client:*`) | Server islands (`server:defer`) |
|---|---|---|
| Purpose | Interactivity in the browser | Personalised or dynamic **HTML** inside a cached page |
| Work happens | Rendered at build/request time, **hydrated** in the browser | Rendered on the server **after** the page, in a separate request |
| Components | Framework (React/Vue/...) components, plus `.astro` for static parts | `.astro` components (and others) |
| Needs an adapter | No | **Yes** |

Both are covered here.

---

## 2. Adding a UI Framework Integration

An integration provides a **renderer** (server-side rendering plus client hydration) for a framework.

```bash
npx astro add react          # installs @astrojs/react, react, react-dom and edits the config
npx astro add vue
npx astro add svelte
npx astro add solid-js
npx astro add preact
```

Manual setup for React:

```bash
npm i @astrojs/react react react-dom
npm i -D @types/react @types/react-dom
```

```js
// astro.config.mjs
import { defineConfig } from 'astro/config';
import react from '@astrojs/react';

export default defineConfig({
  integrations: [react()],
});
```

Versions that worked together in the scratch project with Astro 7.5.2: `@astrojs/react` 7.1.0 with React 19.3, `@astrojs/vue` 7.1.7 with Vue 3, `@astrojs/svelte` 9.1.7 with Svelte 5, `@astrojs/solid-js` 8.0.1 with Solid. The Vue and Svelte integrations declare `peerDependencies.astro: ^7.0.0`.

If you enable **several JSX frameworks** (React and Preact and Solid), tell each which files to handle, otherwise Astro cannot decide who owns a `.tsx` file:

```js
import react from '@astrojs/react';
import solid from '@astrojs/solid-js';

export default defineConfig({
  integrations: [
    react({ include: ['**/react/*'] }),
    solid({ include: ['**/solid/*'] }),
  ],
});
```

Vue and Svelte have distinct extensions (`.vue`, `.svelte`) so they need no `include`.

TypeScript: for React the JSX settings come from the integration, but also make sure the tsconfig `jsx` option fits (the Astro presets use `"jsx": "preserve"`; the integration handles transformation).

---

## 3. Using a Framework Component Without Hydration

Importing a framework component renders it **to HTML on the server only**:

```astro
---
import Counter from '../components/Counter';
---
<Counter start={5}><p>child from astro</p></Counter>
```

Real output (the button is rendered but there is no `astro-island` wrapper and no JS):

```html
<div><button>local <!-- -->5<!-- --> shared <!-- -->0</button><p>child from astro</p></div>
```

This is an excellent default for **non-interactive** components: a React design-system card, a Vue-based icon, a Svelte table. You get the component library but ship zero JS. Clicking that button does nothing.

Rules:

- No `useEffect`, event handlers or state changes will run, because there is no client code.
- `useState`/`ref`/`$state` initial values render, so the HTML reflects the initial state.
- Server-side rendering of framework components runs in Node, so browser globals (`window`, `document`) are not available during that pass. Guard them or defer to `useEffect`/`onMounted` (which do not run on the server anyway).

---

## 4. Client Directives Overview

Add a `client:*` directive to turn a framework component into an island:

| Directive | Hydrates | JavaScript loaded | Use for |
|---|---|---|---|
| `client:load` | Immediately on page load | Eagerly | Above-the-fold interactive UI (menus, cart) |
| `client:idle` | When the browser is idle (`requestIdleCallback`) | After load | Lower priority UI |
| `client:visible` | When the element enters the viewport (IntersectionObserver) | On scroll | Below-the-fold widgets, comments, maps |
| `client:media="(query)"` | When a CSS media query matches | When it matches | Mobile-only or desktop-only components |
| `client:only="framework"` | In the browser only; **no server rendering** | Eagerly | Components that cannot render on the server |
| none | Never (static HTML only) | None | Non-interactive components |

Only **framework components** (React, Vue, Svelte, Solid, Preact, Lit, Alpine setups) accept `client:*`. `.astro` components cannot be hydrated: they have no client runtime. Putting `client:load` on an `.astro` component has no effect, so use a `<script>` for browser behavior there, or write that piece in a framework.

Directive options: some directives accept an object value, as seen in the generated markup (`opts="{"name":"Counter","value":true}"`):

```astro
<Counter client:idle={{ timeout: 500 }} />            <!-- fall back to a timeout in ms -->
<Gallery client:visible={{ rootMargin: '200px' }} />  <!-- start hydrating 200px early -->
```

You can also register **custom directives** from an integration using `addClientDirective` (for example hydrate on first click or on hover), documented in the Astro docs. We did not build one.

---

## 5. `client:load` and `client:idle`

### `client:load`

```astro
<Counter client:load start={1} />
```

The generated island:

```html
<astro-island uid="FJHgS" prefix="r5" component-url="/_astro/Counter.CfPQiyuh.js"
  component-export="default" renderer-url="/_astro/client.CuZT3KnT.js"
  props="{&quot;start&quot;:[0,1]}" ssr client="load" opts="{&quot;name&quot;:&quot;Counter&quot;,&quot;value&quot;:true}" await-children>
```

The small loader script for `load` (real output, shortened) just imports the component and renderer immediately and runs `hydrate`:

```js
let e = async e => { await (await e())() };
(self.Astro || (self.Astro = {})).load = e;
```

- The page paints with the server-rendered HTML first; JS arrives and attaches handlers (**hydration**).
- Best for things the user touches right away.
- Cost: JS downloads during page load and competes with other resources. Use sparingly.

### `client:idle`

```astro
<Search client:idle />
```

The loader uses `requestIdleCallback`, falling back to `setTimeout`:

```js
`requestIdleCallback` in window ? window.requestIdleCallback(n, { timeout }) : setTimeout(n, timeout || 200)
```

- Good for UI the user will not touch in the first second: chat widgets, newsletter popups, nav search.
- Keeps the main thread free for rendering and input at startup.

**Rule of thumb:** begin with `client:visible` or `client:idle`; escalate to `client:load` only for UI that must work immediately.

---

## 6. `client:visible` and `client:media`

### `client:visible`

Hydrates when the island scrolls into the viewport, using an `IntersectionObserver` over the island's children.

```astro
<Comments client:visible />
<HeavyChart client:visible={{ rootMargin: '300px' }} data={series} />
```

- The component's JS is not even downloaded until it is near the viewport, which saves bandwidth for visitors who never scroll.
- The island needs a **box to observe**. Astro islands use `display: contents`, so the observer watches the island's first elements; a component that renders nothing visible (zero-size) may never trigger. Ensure the first element has real dimensions or give the component a placeholder.
- Use `rootMargin` to hydrate shortly before the user arrives.

### `client:media`

```astro
<MobileMenu client:media="(max-width: 600px)" />
<DesktopSidebar client:media="(min-width: 1024px)" />
```

The loader checks `matchMedia(query)`; if it matches now it hydrates, otherwise it waits for a `change` event once (`{ once: true }`). In our browser test with a desktop-wide viewport the `client:media="(max-width: 600px)"` island remained **un-hydrated**: its `<astro-island>` still had the `ssr` attribute while the `load`, `idle` and `visible` islands had lost it.

- The component is **still server-rendered** into the HTML for all viewports, so it would be visible but non-interactive when the query does not match. Hide it with CSS if it should not appear at that size.
- Pair with CSS media queries so the markup and the hydration condition agree.

---

## 7. `client:only`

`client:only` skips server rendering. The server outputs an empty `<astro-island>` and the browser renders the component from scratch.

```astro
<MapWidget client:only="react" />
<Chart client:only="vue" />
<Editor client:only="svelte" />
<Signature client:only="solid-js" />
```

You **must** name the framework so Astro can pick the right renderer without running the component:

```text
[NoClientOnlyHint] Unable to render `Panel`. When using the `client:only` hydration strategy, Astro needs a hint to use the correct renderer.
  Hint: Did you mean to pass `client:only="react|preact|solid-js|vue (jsx)"`?
```

(This is the real error we got when writing a bare `client:only`.)

Resulting HTML (our test):

```html
<astro-island uid="Z1qJRAN" component-url="/_astro/Counter.CfPQiyuh.js" component-export="default"
  renderer-url="/_astro/client.CuZT3KnT.js" props="{}" ssr client="only"
  opts="{&quot;name&quot;:&quot;Counter&quot;,&quot;value&quot;:&quot;react&quot;}"></astro-island>
```

No server markup inside it. In the browser test the `only` island rendered a button after JS ran.

Use it for:

- Components that touch `window`/`document` during render (rich-text editors, canvas libraries, maps).
- Components whose server HTML would not match (random values, time zones, local storage reads) and where you accept a client-only render.
- Libraries that do not support SSR.

Trade-offs:

- No content for crawlers or users before JS loads (layout shift, blank area). Reserve space with CSS or a skeleton.
- You can pass a fallback with the `slot="fallback"` convention for client islands: content placed in the island as `slot="fallback"` is displayed until hydration finishes (a documented feature, not exercised here).
- It loads JS eagerly.

---

## 8. What the Browser Receives

Everything from the scratch page `islands.astro`:

```astro
<Counter start={5}><p>child from astro</p></Counter>   <!-- static -->
<Counter client:load start={1} />
<Counter client:idle />
<Counter client:visible />
<Counter client:media="(max-width: 600px)" />
<Counter client:only="react" />
<script>
  import { $count } from '../stores/cart';
  $count.subscribe((v) => console.log(v));
</script>
```

Built files in `dist/_astro/`:

```text
Counter.CfPQiyuh.js      # the component chunk
cart.DI08cCmH.js         # shared nanostores chunk (imported by both the script and Counter)
client.CuZT3KnT.js       # React hydration client (renderer-url)
react.rjRWtcm9.js        # React runtime, shared across islands
islands.astro_astro_type_script_index_0_lang.<hash>.js   # the page <script>
```

Points:

- The `astro-island` custom element definition (a few hundred bytes minified) and one small script per directive type are **inlined once per page** the first time they are needed.
- Islands of the same component share one JS chunk. React is loaded once however many React islands exist.
- Islands hydrate **independently**. In our headless run after loading `/islands/`:

```text
astro-island client attributes and whether `ssr` is still present:
load: hydrated, idle: hydrated, visible: hydrated, media: NOT hydrated (viewport too wide), only: rendered
```

- A page with only static components ships **no** island script at all.
- Dev vs production: in dev, island JS is served as unbundled modules; the bundled and hashed files appear only after `astro build`.

---

## 9. Passing Props Across the Island Boundary

Props to a hydrated island must be **serializable**, because they are written into the HTML as JSON in the `props` attribute and read back by the browser.

Real serialization from our build:

```html
props="{&quot;name&quot;:[0,&quot;Ada&quot;]}"                                   <!-- string -->
props="{&quot;title&quot;:[0,&quot;P&quot;],&quot;when&quot;:[3,&quot;2026-01-01T00:00:00.000Z&quot;]}"   <!-- string and Date -->
```

Each value is a pair `[type, value]`: `0` plain JSON, `1` array of those, `2` RegExp, `3` Date, `4` Map, `5` Set, `6` BigInt, `7` URL, `8` Uint8Array, `9` Uint16Array, `10` Uint32Array, `11` Infinity (from the decoder in the generated island script).

| Allowed | Not allowed (or silently dropped) |
|---|---|
| string, number, boolean, null | functions |
| plain objects and arrays | class instances (lose their prototype) |
| `Date`, `Map`, `Set`, `URL`, `RegExp`, `BigInt` | `Symbol`, DOM nodes |
| typed arrays | circular structures |

**Functions do not cross.** We passed `onClick={fn}` to a `client:load` React island and the output was:

```html
props="{&quot;title&quot;:[0,&quot;x&quot;],&quot;onClick&quot;:[0,null]}"
```

The function became `null` **silently**, with no build error. Move handlers inside the island, or pass **data** (an endpoint URL, an id) and let the island call `fetch`.

More rules:

- **Everything you pass is public**: it is in the HTML source. Never pass secrets, tokens or full database rows. Pick the fields the UI needs.
- Large props bloat the HTML. Pass an id and fetch on the client for big datasets, or load them with `client:visible`.
- Props are copied: mutating them inside the island does not affect the Astro page.
- TypeScript: type the component's props as usual; Astro checks the call site in `.astro` files with `astro check`.
- Event props like `onClick` from the Astro side are never valid; pattern: the island exposes callbacks to its own children only.

Data fetching pattern for a full-stack app:

```astro
---
// Server: fetch once, pass only what the island needs
const res = await fetch(`${import.meta.env.API_URL}/products/${Astro.params.id}`);
const product = await res.json();
const { id, name, price, stock } = product;
---
<AddToCart client:load productId={id} name={name} price={price} inStock={stock > 0} />
```

The island then `POST`s to your own endpoint or Astro Action (see the actions note) to modify data.

---

## 10. Passing Children and Named Slots

Children given inside the component tag arrive as the framework's native children.

### Default slot -> `children` (React/Preact/Solid), `<slot />` (Vue/Svelte)

```astro
<Panel client:idle title="P">
  <p>default child</p>
  <span slot="footer">named footer</span>
</Panel>
```

```tsx
// Panel.tsx
import type { ReactNode } from 'react';

export default function Panel({ title, children, footer }: { title: string; children?: ReactNode; footer?: ReactNode }) {
  return <section><h3>{title}</h3>{children}<footer>{footer}</footer></section>;
}
```

Real output:

```html
<section><h3>P ...</h3>
<astro-slot><p>default child</p></astro-slot>
<footer><astro-slot name="footer"><span>named footer</span></astro-slot></footer></section>
```

- The default children are wrapped in `<astro-slot>`; a named slot `slot="footer"` becomes the prop `footer` (camelCase conversion applies to names with dashes, for example `slot="side-bar"` becomes `sideBar`) wrapped in `<astro-slot name="footer">`.
- `astro-slot` elements have `display: contents` so they do not affect layout.
- The children are **rendered by Astro on the server as static HTML**. The slot content is not hydrated by the framework: an `.astro` component or plain HTML in a slot stays HTML. You may nest *other* islands inside: they hydrate as separate islands once their parent has hydrated (the generated island script waits for the parent via `closest('astro-island[ssr]')`).
- Slot content that is passed to a `client:only` island is sent as HTML in the island and attached on the client.

### Vue and Svelte

Vue (verified output): `<Hello client:load name="Ada"><i>slot</i></Hello>` rendered `<button>vue Ada 0<!--[--><astro-slot>...</astro-slot>` with the default `<slot />` filled.

Svelte 5 uses `children` snippets; the integration maps default and named slots to them.

### A caveat: children make the island less "pure"

When children change, the island does not re-render from the server (there is no server round trip). If children must react to client state, move them **inside** the framework component (pass data as props instead).

---

## 11. Mixing Frameworks on One Page

Several frameworks on one page works, each with its own runtime:

```astro
---
import Hello from '../components/Hello.vue';
import Greet from '../components/Greet.svelte';
import Panel from '../components/Panel.tsx';
---
<Hello client:load name="Ada"><i>slot</i></Hello>
<Greet client:visible who="Linus" />
<Panel client:idle title="P" when={new Date('2026-01-01T00:00:00Z')}>
  <p>default child</p>
</Panel>
```

We built exactly this with the Vue, Svelte and React integrations installed together. Each island got its own `renderer-url` (`client.<hash>.js` for that framework) and component URL, and the server rendered:

```html
<button>vue Ada 0 ...</button>
<button>svelte Linus 0</button>
<section><h3>P 2026-01-01T00:00:00.000Z</h3>...
```

Why you might do it:

- Gradual migration (Vue to React, jQuery widgets to Svelte).
- A team wants to reuse a chart library that only exists for one framework.
- Micro-frontend style ownership.

Costs and rules:

- Each framework's runtime is downloaded the first time one of its islands hydrates (React about tens of KB, Svelte much smaller since it compiles away its runtime, Solid small). Mixing three frameworks on a single page can cost more than the savings.
- **State is not shared** between frameworks automatically; use a framework-agnostic store (nanostores, next section) or DOM events.
- Context providers of one framework (React `Context`) do **not** cross island boundaries, even within React: each island is an independent React root.
- Keep a single "primary" framework and use others only where needed.

---

## 12. Sharing State with Nanostores

Because islands are independent roots, a normal React `useState` or Context cannot be shared. The Astro-recommended approach is **nanostores**: tiny framework-agnostic stores with adapters for each framework.

```bash
npm i nanostores @nanostores/react     # also @nanostores/vue, @nanostores/solid, @nanostores/preact; Svelte can use the store contract directly
```

```ts
// src/stores/cart.ts
import { atom, map, computed } from 'nanostores';

export const $count = atom(0);
export const $cart = map<Record<string, { name: string; qty: number }>>({});
export const $total = computed($cart, (cart) => Object.values(cart).reduce((n, i) => n + i.qty, 0));
```

```tsx
// src/components/Counter.tsx
import { useState, type ReactNode } from 'react';
import { useStore } from '@nanostores/react';
import { $count } from '../stores/cart';

export default function Counter({ start = 0, children }: { start?: number; children?: ReactNode }) {
  const [n, setN] = useState(start);
  const shared = useStore($count);
  return (
    <div>
      <button onClick={() => { setN(n + 1); $count.set(shared + 1); }}>local {n} shared {shared}</button>
      {children}
    </div>
  );
}
```

Other code (an `.astro` `<script>` or another framework) can read and write the same store, as the module is shared by the bundler (we saw a shared `cart.<hash>.js` chunk imported by the page script and by `Counter`):

```astro
<script>
  import { $count } from '../stores/cart';
  $count.subscribe((v) => console.log('count is', v));
</script>
```

We ran the built page in a real browser (via `astro preview`) with `client:load`, `client:idle`, `client:visible` and `client:only` Counter islands. Initial button texts: `local 5 shared 0` (static, no directive), `local 1 shared 0`, `local 0 shared 0`... After clicking the `client:load` button once:

```text
before: ["local 5 shared 0","local 1 shared 0","local 0 shared 0","local 0 shared 0","local 0 shared 0","local 0 shared 0"]
after:  ["local 5 shared 0","local 2 shared 1","local 0 shared 1","local 0 shared 1","local 0 shared 0","local 0 shared 1"]
```

Read it as: the clicked island went to `local 2`, and **every hydrated island** now shows `shared 1` (load, idle, visible and only). The static button (no directive) stayed `shared 0` since it has no JS, and the `client:media` island that never hydrated also stayed `shared 0`. This proves the store is shared across islands and that non-hydrated islands cannot react.

Tips:

- **Persist** state across page loads with `@nanostores/persistent` (`persistentAtom('cart', [], { encode: JSON.stringify, decode: JSON.parse })`) which writes to `localStorage`.
- **Server rendering**: a store has the same module instance during the server render of every request in a process. Do **not** put per-user data in a module-level store that the server renders. Initialise per-user data on the client or pass it via props.
- Because every page load of an MPA starts with empty memory, a cart needs persistence (localStorage, cookie or a server-side session), or use the `<ClientRouter />` with `transition:persist` islands to keep an island alive between navigations (see the client scripts note).
- Hydration mismatch: reading `localStorage` at store creation makes the client value differ from the server HTML. Read persisted data in `useEffect`/`onMount` or render with `client:only`.

---

## 13. Other Ways to Communicate Between Islands

| Mechanism | When to use |
|---|---|
| Nanostores | Shared reactive state (cart, user, theme) |
| Custom DOM events | One-off messages: `window.dispatchEvent(new CustomEvent('cart:add', { detail }))`, listen anywhere |
| URL (query string/hash) | State that should be shareable and bookmarkable (filters) |
| `localStorage` plus the `storage` event | Cross-tab state |
| Server (Actions, endpoints) | Anything that must be authoritative |
| Props from a common Astro parent | Static initial data only |

Custom event example:

```tsx
// AddToCart.tsx
export default function AddToCart({ id }: { id: string }) {
  return <button onClick={() => window.dispatchEvent(new CustomEvent('cart:add', { detail: { id } }))}>Add</button>;
}
```

```astro
<script>
  window.addEventListener('cart:add', (e) => {
    const { id } = (e as CustomEvent<{ id: string }>).detail;
    document.querySelector('#cart-badge')!.textContent = String(Number(document.querySelector('#cart-badge')!.textContent) + 1);
  });
</script>
```

This keeps non-framework parts of the page (header badge) free of a framework dependency.

---

## 14. Server Islands with `server:defer`

A **server island** lets a mostly static (cacheable) page include a piece of **dynamic HTML rendered on the server on demand**: the logged-in user's avatar, personalised recommendations, stock level, geo-specific price. The page shell is served instantly (and can be cached on a CDN); the island's HTML is fetched afterwards and swapped in.

Add `server:defer` to a component in an `.astro` page:

```astro
---
// src/pages/si.astro
import Avatar from '../components/Avatar.astro';
export const prerender = true;   // the page itself is static
---
<html><body>
  <h1>Static shell</h1>
  <Avatar server:defer size={32}>
    <p slot="fallback">loading avatar...</p>
  </Avatar>
</body></html>
```

```astro
---
// src/components/Avatar.astro  (runs on the server per request)
const user = Astro.cookies.get('user')?.value ?? 'guest';
const { size } = Astro.props;
---
<p>Hello {user} ({size}) at {new Date().getFullYear()}</p>
```

**Requirements:** an **adapter** (we used `@astrojs/node` with `output: 'server'` and `prerender = true` on the page). Without an adapter, `server:defer` is not available. Stable since Astro 5.

What the browser receives (real output, `curl localhost:4401/si/`, shortened):

```html
<!DOCTYPE html><html>
<link rel="preload" as="fetch" href="/_server-islands/Avatar?e=E579F6...&p=9A9A23...&s=" crossorigin="anonymous">
<body>
<h1>Static shell</h1>
<script>async function replaceServerIsland(id, r) { ... }</script>
<!--[if astro]>server-island-start<![endif]-->
<p>loading avatar...</p>
<script type="module" data-astro-rerun data-island-id="6873bd73-...">
  const headers = new Headers({});
  let response = await fetch("/_server-islands/Avatar?e=...&p=...&s=", { headers });
  replaceServerIsland("6873bd73-...", response);
</script>
</body></html>
```

Then the island request, with a cookie:

```text
$ curl -i -H 'Cookie: user=ada' 'localhost:4401/_server-islands/Avatar?e=...&p=...&s='
HTTP/1.1 200 OK
content-type: text/html
x-robots-tag: noindex

<p>Hello ada (32) at 2026</p>
```

Observations:

1. The page contains the **fallback** content immediately; a small script fetches the island from `/_server-islands/<ComponentName>` and replaces the fallback with the response HTML. The URL uses GET with encrypted parameters (by their names `p` carries the encrypted props and `s` the slots; we did not decode them).
2. The island response has `x-robots-tag: noindex` and `content-type: text/html`.
3. The island ran **per request**: it read `Astro.cookies`, which the static shell could never do.
4. A `<link rel="preload" as="fetch">` is added so the request starts early.
5. The route prefix is configurable with `serverIslands: { routePrefix: '/app1/_internal-islands/' }` (must start and end with `/`), important when several apps share a domain.
6. The island request body is limited by `security.serverIslandBodySizeLimit` (default 1 MB).

When to use which:

| Need | Choice |
|---|---|
| Whole page depends on the user | On-demand page (`prerender = false`) |
| Page is cacheable, only a small part is personal | **Server island** |
| UI needs browser interactivity | Client island |
| Data must be fresh but not user-specific | Live collection or short CDN cache |

Gotchas:

- A server island is an **additional HTTP request** to your server per island. Do not defer ten tiny components; group them in one.
- It is a GET request with props in the query string, so large props or slot content can be too big; prefer passing ids and fetching inside the island.
- The component must be able to run on the server (an `.astro` component or a framework component rendered server-side).
- Browsers must execute JavaScript to show the island. Non-JS clients and crawlers see the fallback only.

---

## 15. Server Island Fallback, Props and Security

### Fallback content

Elements with `slot="fallback"` inside the island are rendered in the first HTML and are discarded when the real island arrives:

```astro
<Recommendations server:defer userSegment="returning">
  <div slot="fallback" class="skeleton" style="height: 12rem"></div>
</Recommendations>
```

A good fallback has **the same dimensions** as the final content to avoid layout shift. Skeletons, a generic version ("Popular products" instead of "For you") and a static price are typical.

### Props and slots

- Props are serialized and **encrypted** into the URL. They must be serializable (like client island props: strings, numbers, objects, arrays, Date...).
- Encryption uses a key generated at build time. For multiple instances or atomic deploys, create one key and reuse it:

```bash
astro create-key
# [crypto] Generated a key to encrypt props passed to server islands.
# To reuse the same key across builds, set this value as ASTRO_KEY in an environment variable on your build server.
# ASTRO_KEY=...
```

  Set `ASTRO_KEY` in your build and runtime environments (we printed the real command output but the value is a secret, so keep yours out of git). If the key changes between the HTML build and the server that answers `/_server-islands/*`, requests fail to decrypt, so **old cached pages break after a deploy with a new key**.
- Slot content (other than `fallback`) passed to a server island is rendered on the server **at page time** and sent encrypted, so it counts toward the size limit.
- Passing secrets as props is still discouraged: encryption protects them from tampering and casual reading, but treat props as client-visible data.

### Caching strategy

- The **page** is cached aggressively (CDN, `Cache-Control: s-maxage`).
- The **island response** should be `Cache-Control: private` or `no-store` when personal. Set headers inside the island component with `Astro.response.headers.set(...)`.
- Do not assume `Astro.url` inside an island is the page URL: the island is requested from `/_server-islands/...` (we did not verify which URL the island sees), so pass the page path as a prop when you need it.

### Auth tip

Do not rely on a server island for authorization of sensitive data unless you check the session inside it: its URL is public and callable directly. Always validate the cookie/session in the island component itself.

### Server islands and other directives

- `server:defer` can be combined with a client directive on a framework component inside the island's output: the island's returned HTML may contain `client:*` islands that hydrate afterwards.
- A server island can be used inside layouts (for example the header's user menu), so every page benefits.

---

## 16. Hydration Pitfalls

**Hydration mismatch.** The server HTML and the first client render must match. Typical culprits:

```tsx
// Bad: differs between server and client
<p>{new Date().toLocaleTimeString()}</p>
<p>{Math.random()}</p>
<p>{typeof window !== 'undefined' ? window.innerWidth : 0}</p>
```

Fixes: compute volatile values in `useEffect`/`onMount`, use `client:only`, pass the value as a prop from the server, or add `suppressHydrationWarning` (React) for harmless text differences. We saw React's comment markers (`<!-- -->`) between text nodes in the server HTML; hydration expects them, so do not "clean" HTML by hand.

**Functions as props are dropped** (shown above: `onClick` became `null`).

**Static slot children inside an island do not become reactive.** If the island's state should affect them, render them in the framework.

**Islands that render nothing visible with `client:visible`** may never hydrate because there is nothing to observe. Render a wrapper element with a size.

**`client:only` without the framework hint** throws `NoClientOnlyHint` at build time.

**Using browser APIs on the server pass.** Code at module top level that touches `window`, `document` or `localStorage` crashes the SSR render (`window is not defined`). Wrap it in effects or use `client:only`.

**Multiple copies of the same library** (two React versions in a monorepo) break hooks. Dedupe in `package.json`/the bundler.

**Context does not cross islands.** A `ThemeProvider` at the top of one React island does not exist in a sibling island. Use stores, or put the whole subtree in one island.

**Too many islands.** Hundreds of tiny islands (one per list item) add overhead for each `astro-island` element and serialized props. Make the list one island, or render the list statically and hydrate only the interactive controls.

**CSS flash.** Islands render with server CSS; if the framework's CSS is imported inside the component it is collected into the page's stylesheet, so no flash. CSS-in-JS runtime libraries may flash.

**Dev vs build differences.** Test hydration against `astro build && astro preview`. Some issues (chunk splitting, missing client directive) only appear there.

**Debugging aids:** the dev toolbar's **Inspect** app outlines islands and shows their props; the browser console prints `[astro-island] Error hydrating /_astro/X.js` when hydration throws (the code listens for an `astro:hydration-error` event; the island script logs that error message).

**Cleanup on view transitions.** If you use `<ClientRouter />`, islands are unmounted and remounted when navigating unless you mark them `transition:persist`. State inside them is lost otherwise. See the client scripts note.

---

## 17. Choosing Between Islands, Scripts and Server Islands

A decision guide:

| UI need | Best tool |
|---|---|
| Static content with a few DOM tweaks (toggle menu, copy button) | A plain `<script>` in an `.astro` component, no framework |
| Accessible disclosure/dialog | Native disclosure or `<dialog>` elements plus a small script |
| Complex client logic with state (cart, editor, charts) | A framework island with the lightest directive that works |
| Same logic needed only on desktop or mobile | `client:media` |
| Library cannot render on the server | `client:only="react"` |
| Share state across islands and scripts | Nanostores |
| Personalised HTML in a cached page | Server island (`server:defer`) |
| Fresh data on every request for the full page | On-demand page or live collection |
| Interactive filtering of a long list | An island that receives the data as props or fetches JSON from an endpoint |
| Form submission | A plain `<form>` posting to an Astro Action or endpoint (no framework required) |

A realistic product page:

```astro
---
import Base from '../../layouts/Base.astro';
import Gallery from '../../components/Gallery.tsx';        // React
import AddToCart from '../../components/AddToCart.svelte'; // Svelte
import Reviews from '../../components/Reviews.tsx';        // React
import StockBadge from '../../components/StockBadge.astro';
---
<Base title={product.name}>
  <h1>{product.name}</h1>
  <Gallery client:visible images={product.images} />
  <StockBadge server:defer sku={product.sku}><span slot="fallback">Checking stock</span></StockBadge>
  <AddToCart client:load productId={product.id} price={product.price} />
  <Reviews client:visible productId={product.id} />
</Base>
```

Static HTML for the shell and description, a visible-hydrated gallery, a server island for live stock, an immediate cart button, and reviews only when scrolled to.

Further reading inside these notes: the actions note (mutations from islands), the client scripts and view transitions note (`<ClientRouter />`, `transition:persist`, script lifecycle), and the content collections note (data for islands).

---

## Quick Cheat Sheet

| Task | Code |
|---|---|
| Add React / Vue / Svelte / Solid | `astro add react` (or `vue`, `svelte`, `solid-js`) |
| Render only, no JS | `<Comp />` |
| Hydrate now | `<Comp client:load />` |
| Hydrate when idle | `<Comp client:idle />` or `client:idle={{ timeout: 500 }}` |
| Hydrate on scroll | `<Comp client:visible />` or `client:visible={{ rootMargin: '200px' }}` |
| Hydrate on breakpoint | `<Comp client:media="(max-width: 600px)" />` |
| Client render only | `<Comp client:only="react" />` (hint required) |
| Props | Serializable only: strings, numbers, booleans, objects, arrays, Date, Map, Set, URL, RegExp, BigInt |
| Functions as props | Dropped to `null` silently |
| Children / named slot | `<Comp><p>x</p><span slot="footer">y</span></Comp>` -> `children`, `footer` |
| Several JSX frameworks | `react({ include: ['**/react/*'] })` and the same for the others |
| Shared state | `nanostores` plus `@nanostores/react` (or vue, solid, preact) |
| Events across islands | `window.dispatchEvent(new CustomEvent(...))` |
| Server island | `<Comp server:defer />` + `<div slot="fallback">` (needs an adapter) |
| Island URL prefix | `serverIslands.routePrefix` |
| Island body limit | `security.serverIslandBodySizeLimit` |
| Stable encryption key | `astro create-key`, set `ASTRO_KEY` |
| Common errors | `NoClientOnlyHint`, hydration mismatch, `window is not defined` |

---

## Practice Questions

**1. You place a React component in an `.astro` page without any `client:*` directive and its button does nothing when clicked. Is this a bug?**

<details><summary>Answer</summary>

No. Without a directive the component is rendered to static HTML on the server and no JavaScript is sent, so event handlers are never attached. Add a directive such as `client:load`, `client:idle` or `client:visible` to hydrate it. Our test showed the plain render was just markup with no `astro-island` wrapper.

</details>

**2. Compare `client:load`, `client:idle`, `client:visible` and `client:media`. Which would you choose for a comments widget at the bottom and for a mobile hamburger menu?**

<details><summary>Answer</summary>

`load` hydrates immediately, `idle` when the browser is idle (`requestIdleCallback`), `visible` when the element enters the viewport (`IntersectionObserver`, optional `rootMargin`), `media` when a media query matches. Comments at the bottom: `client:visible` (its JS is not downloaded until the user scrolls near it). Hamburger menu shown only on small screens: `client:media="(max-width: 600px)"` (still server-rendered, hide it with CSS on large screens), or `client:load` if it must work immediately on mobile.

</details>

**3. What is `client:only` for, and what error appears if you forget the framework name?**

<details><summary>Answer</summary>

It skips server rendering and renders the component only in the browser, which is needed for components that touch `window`/`document` during render or do not support SSR. You must write `client:only="react"` (or `vue`, `svelte`, `solid-js`, `preact`) so Astro can pick the renderer. Without it the build fails with `NoClientOnlyHint: Unable to render ... Astro needs a hint to use the correct renderer`.

</details>

**4. You pass `onClick={handler}` from an `.astro` page to a hydrated React island. What happens?**

<details><summary>Answer</summary>

Props are serialized into the `props` attribute as JSON, and functions are not serializable, so the prop becomes `null` without any error (we saw `"onClick":[0,null]`). Define handlers inside the island, or pass data such as ids or URLs and let the island call `fetch` or an Astro Action.

</details>

**5. How are named slots delivered to a React island, and how do children behave?**

<details><summary>Answer</summary>

Default children become the `children` prop and a `slot="footer"` element becomes the `footer` prop (dashed names become camelCase). Astro renders those children as static HTML wrapped in `<astro-slot>` (with `name` for named slots). They are not hydrated by the framework; nested framework components with `client:*` inside them become their own islands that hydrate after their parent.

</details>

**6. Why can't two React islands share state through React Context, and what do you use instead?**

<details><summary>Answer</summary>

Every island is its own independent React root, so a Context provider in one island does not exist in another. Use a framework-agnostic store like nanostores (`atom`, `map`, `computed` with `@nanostores/react`'s `useStore`), custom DOM events, or the URL. In our browser test clicking one island updated `shared` in every other hydrated island (load, idle, visible, only) but not the island that never hydrated.

</details>

**7. What do you need to use `server:defer`, and what does the browser receive?**

<details><summary>Answer</summary>

An adapter (for example `@astrojs/node`), since the island is rendered by a server at request time. The page HTML contains the `slot="fallback"` content, a `<link rel="preload" as="fetch">` and a module script that fetches `/_server-islands/<Name>?e=...&p=...&s=...` (props and slots encrypted) and swaps the returned HTML in. The island response is `text/html` with `x-robots-tag: noindex`.

</details>

**8. Your deployment moves to several server instances and server islands fail with decrypt errors after a redeploy. What is likely wrong?**

<details><summary>Answer</summary>

The encryption key used to encrypt island props differs between the build that generated the page and the server answering `/_server-islands/*`. Generate a key once with `astro create-key` and set it as the `ASTRO_KEY` environment variable for both build and runtime so every instance and deployment uses the same key.

</details>

**9. A hydrated component shows different text on the server and on the client (`new Date().toLocaleTimeString()`). Describe the problem and two fixes.**

<details><summary>Answer</summary>

It is a hydration mismatch: the server HTML and the first client render disagree, which causes warnings and flicker or re-render. Fixes: compute volatile values in an effect (`useEffect`, `onMounted`, `onMount`) after hydration, render the component with `client:only` so it is never server-rendered, or pass the value from the server as a prop so both sides use the same data.

</details>

**10. When would you choose a server island over an on-demand page, and over a client island?**

<details><summary>Answer</summary>

Choose a server island when the page is mostly static and cacheable but a small piece depends on the request (user name, personalised recommendations, live stock): the shell is served from the CDN immediately and only the island hits the server. Choose an on-demand page when most of the page depends on the request. Choose a client island when the piece needs browser interactivity (state, event handlers). Server islands return HTML only; client islands ship JavaScript.

</details>
