# Astro Components and Syntax

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Anatomy of an astro File](#1-anatomy-of-an-astro-file)
2. [The Frontmatter Fence](#2-the-frontmatter-fence)
3. [Template Expressions](#3-template-expressions)
4. [Props and Astro.props](#4-props-and-astroprops)
5. [Typing Props with TypeScript](#5-typing-props-with-typescript)
6. [Slots: Default and Named](#6-slots-default-and-named)
7. [Slot Fallback Content and Checking Slots](#7-slot-fallback-content-and-checking-slots)
8. [Conditional Rendering](#8-conditional-rendering)
9. [List Rendering](#9-list-rendering)
10. [Fragment](#10-fragment)
11. [setHTML and setText Directives](#11-sethtml-and-settext-directives)
12. [classlist and Dynamic Classes](#12-classlist-and-dynamic-classes)
13. [definevars: Passing Server Values to CSS and Scripts](#13-definevars-passing-server-values-to-css-and-scripts)
14. [israw and isinline](#14-israw-and-isinline)
15. [script and style Tags in Components](#15-script-and-style-tags-in-components)
16. [Comments](#16-comments)
17. [Dynamic Tags and Dynamic Components](#17-dynamic-tags-and-dynamic-components)
18. [Component Composition Patterns](#18-component-composition-patterns)
19. [The Astro Global](#19-the-astro-global)
20. [Quick Cheat Sheet](#quick-cheat-sheet)
21. [Practice Questions](#practice-questions)

---

## 1. Anatomy of an astro File

An `.astro` file has two parts: an optional **component script** between two `---` fences, and a **component template** (HTML plus expressions).

```astro
---
// Component script: runs on the server, never in the browser
const name = 'Astro';
---
<!-- Component template: HTML + {expressions} -->
<h1>Hello, {name}!</h1>
```

| Part | Runs where | Contains |
|---|---|---|
| Frontmatter (between the fences) | Server only: at build time, or per request in on-demand mode | imports, data fetching, props, logic |
| Template | Renders to HTML on the server | HTML, `{}` expressions, components, `<style>`, `<script>` |

Rules worth remembering:

- Every `.astro` component is **just a function of its props that returns HTML**. There is no state, no re-rendering, no lifecycle. For client-side interactivity you use `<script>` or a framework island.
- A component can have **no frontmatter at all** if it only needs plain HTML.
- Components are named in `PascalCase` (`Card.astro`), and use as `<Card />`. Lowercase tags are treated as HTML elements.
- A page file can return a single root or many siblings: unlike JSX there is **no need for a single root element or a wrapping fragment**.

In the scratch project we built a page that is just a heading and a list with no `<html>` tag. The output was simply the markup with `<!DOCTYPE html>` prepended. Layout components (next note) normally supply the `<html>`, `<head>` and `<body>`.

---

## 2. The Frontmatter Fence

The code fence is JavaScript/TypeScript, with these capabilities:

```astro
---
import Header from '../components/Header.astro';      // component imports
import Counter from '../components/Counter.tsx';       // framework components
import { formatDate } from '../utils/date';            // utilities
import type { Post } from '../types';                  // type-only import
import logo from '../assets/logo.png';                 // asset import (ImageMetadata)
import data from '../data/site.json';                  // JSON import

const res = await fetch('https://api.example.com/posts'); // top-level await is allowed
const posts: Post[] = await res.json();

const featured = posts.filter((p) => p.featured);
---
```

Key points:

1. **Top-level `await` works.** There is no need for `useEffect` or a loader function. Data is ready before the template renders.
2. Anything declared in the fence is in scope in the template.
3. The fence is stripped from the output; secrets used there (for example `import.meta.env.DB_URL`) do not leak unless you print them or pass them to a client island.
4. `return` is allowed at the top level of a **page**. This is how you redirect or send an early response:

```astro
---
const user = Astro.cookies.get('session');
if (!user) {
  return Astro.redirect('/login');
}
---
```

In our scratch project a static page used `return Astro.redirect('/about/', 301);`. At build time Astro emitted an HTML redirect page, since static files cannot send a `Location` header:

```html
<!doctype html><title>Redirecting to: /about/</title>
<meta http-equiv="refresh" content="0;url=/about/">
<meta name="robots" content="noindex">
<link rel="canonical" href="https://example.com/about/">
```

On a host that executes the page on demand (an adapter plus `prerender = false`), the same code returns a real HTTP `301` response.

5. Returning a `Response` (such as a redirect) is meaningful only in **pages**. Do not use it in child components, where the response has usually started streaming already.

**Common mistake:** putting browser-only code (`window`, `document`, `localStorage`) in the fence. It throws `window is not defined` because the fence runs on the server. Put it in a `<script>` tag.

---

## 3. Template Expressions

The template is HTML with JSX-like expressions in curly braces.

```astro
---
const name = 'Ada';
const price = 12.5;
const user = { first: 'Ada', last: 'Lovelace' };
const isNew = true;
---
<p>Hello {name}, total is {price * 2} dollars.</p>
<p>{user.first} {user.last}</p>
<p>{`Template string: ${name.toUpperCase()}`}</p>
<p>{isNew ? 'New!' : 'Old'}</p>
<p>{isNew && 'Shown only when true'}</p>
<button disabled={!isNew} data-id={user.first}>Click</button>
<a href={`/users/${user.first.toLowerCase()}`}>profile</a>
```

Attribute rules:

| Syntax | Behavior |
|---|---|
| `attr="text"` | Static string |
| `attr={expr}` | Evaluated. A `false`/`undefined`/`null` value **omits** the attribute for most attributes |
| `{...obj}` | Spreads an object as attributes (also works on components) |
| `data-x={value}` | Rendered as a data attribute |
| `class="a b"` and `class:list` | See the `class:list` section |
| `style={{ color: 'red' }}` | Style objects are supported; keys can be camelCase or kebab-case |
| `onclick={...}` | Not a server feature: an inline handler needs a string and runs in the browser (prefer a `<script>`) |

Expression facts:

- Only **expressions** are allowed inside `{}`, not statements. `{ if (x) ... }` is an error; use a ternary, `&&`, or compute a variable in the fence.
- HTML in a string is **escaped** by default. `{'<b>x</b>'}` renders as text, protecting against XSS. We confirmed it: `<p set:text={html}>` rendered `&lt;b&gt;bold&lt;/b&gt;`.
- `{undefined}`, `{null}` and `{false}` render nothing; `{0}` renders `0`.
- Spread attributes:

```astro
---
const attrs = { id: 'main', 'aria-label': 'Main', 'data-test': 'x' };
---
<section {...attrs}>content</section>
```

Unlike React: you use the real HTML attribute names `class` and `for`, not `className`/`htmlFor` (although `className` is accepted for compatibility).

---

## 4. Props and `Astro.props`

Props are passed as attributes and read from `Astro.props`:

```astro
---
// src/components/Greeting.astro
const { name, greeting = 'Hello' } = Astro.props;
---
<h2>{greeting}, {name}!</h2>
```

```astro
---
import Greeting from '../components/Greeting.astro';
const who = 'Ada';
---
<Greeting name="Linus" />
<Greeting name={who} greeting="Welcome" />
<Greeting {...{ name: 'Grace', greeting: 'Hi' }} />
```

Details:

- Destructuring with **defaults** is the idiomatic way to define optional props.
- Rename while destructuring when a prop name is a reserved word or you want a capitalized dynamic tag:

```astro
---
const { class: className, tag: Tag = 'div' } = Astro.props;
---
<Tag class={className}><slot /></Tag>
```

We used exactly this in the scratch `Card.astro`: `const { title, tag: Tag = 'h2', items = [], class: className } = Astro.props;` and passing `class="extra"` from the parent produced `class="card extra empty"` after `class:list`.

- Props are **plain, read-only inputs**. Mutating `Astro.props` is possible but a bad idea.
- Any value can be a prop (functions, class instances) **between `.astro` components** because it all happens on the server. Only props passed to a `client:*` framework island must be serializable.
- Boolean shorthand: `<Modal open />` passes `open={true}`.

---

## 5. Typing Props with TypeScript

Declare an `interface Props` (or a `type Props`) in the fence. Astro and the editor pick it up automatically:

```astro
---
interface Props {
  title: string;
  tag?: 'h2' | 'h3';
  items?: string[];
  class?: string;
}
const { title, tag: Tag = 'h2', items = [], class: className } = Astro.props;
---
```

`astro check` then validates every usage. Real output when a page used it wrongly (`<Card title={42} tag="h4" />` and `<Card />`):

```text
src/pages/bad.astro:6:2 - error ts(2322): Type '{}' is not assignable to type 'IntrinsicAttributes & Props'.
  Property 'title' is missing in type '{}' but required in type 'Props'.
src/pages/bad.astro:5:18 - error ts(2322): Type '"h4"' is not assignable to type '"h2" | "h3" | undefined'.
src/pages/bad.astro:5:7 - error ts(2322): Type 'number' is not assignable to type 'string'.
```

Handy typing helpers:

```astro
---
import type { HTMLAttributes } from 'astro/types';
import type { ComponentProps } from 'astro/types';
import Card from './Card.astro';

// Accept all native <a> attributes plus your own
interface Props extends HTMLAttributes<'a'> {
  variant?: 'primary' | 'ghost';
}
const { variant = 'primary', class: className, ...rest } = Astro.props;

// Reuse another component's props
type CardProps = ComponentProps<typeof Card>;
---
<a class:list={['btn', variant, className]} {...rest}><slot /></a>
```

Other types you will meet:

| Type | Use |
|---|---|
| `HTMLAttributes<'tag'>` from `astro/types` | Props for wrapper components |
| `ComponentProps<typeof X>` from `astro/types` | Extract props of another component |
| `Polymorphic<{ as: Tag }>` from `astro/types` | Components with an `as` prop |
| `GetStaticPaths`, `APIRoute`, `MarkdownLayoutProps` from `astro` | Pages and endpoints |
| `ImageMetadata` from `astro` | Imported images |

Polymorphic components:

```astro
---
import type { HTMLTag, Polymorphic } from 'astro/types';
type Props<Tag extends HTMLTag> = Polymorphic<{ as: Tag }>;
const { as: Tag, ...props } = Astro.props;
---
<Tag {...props}><slot /></Tag>
```

**Tip:** type the generic with the `satisfies` pattern whenever you export helpers like `getStaticPaths` (shown in the routing note).

---

## 6. Slots: Default and Named

Slots let a parent insert content into a child. The unnamed `<slot />` receives all children without a `slot` attribute.

```astro
---
// src/components/Panel.astro
---
<section class="panel">
  <header><slot name="title" /></header>
  <div class="body"><slot /></div>
  <footer><slot name="footer" /></footer>
</section>
```

```astro
---
import Panel from '../components/Panel.astro';
---
<Panel>
  <h2 slot="title">Account</h2>
  <p>This goes to the default slot.</p>
  <p>So does this.</p>
  <small slot="footer">Last updated today</small>
</Panel>
```

Things to know:

- The `slot="name"` attribute goes on a **direct child** of the component tag. To send several siblings into one named slot without adding a wrapper element, use `<Fragment slot="name">...</Fragment>`. Our test:

```astro
<Card title="frag"><Fragment slot="footer"><b>one</b><i>two</i></Fragment></Card>
```

rendered `<footer><b>one</b><i>two</i></footer>`, with no extra wrapper.

- Slots **render once**. You cannot repeat a `<slot />` twice and expect duplicated content to work as in some frameworks; Astro renders the slot content one time.
- You can **forward a slot** from a wrapper to an inner component:

```astro
<!-- Wrapper.astro -->
<Inner><slot name="a" slot="a" /></Inner>
```

- Slotted content is rendered in the **parent's scope**: its scoped styles come from the parent component, not from the component that owns the slot. In our test a footer `<span slot="footer">` written in `index.astro` carried `index.astro`'s scope attribute (`data-astro-cid-lcdefpme`) while the surrounding card used its own.
- Slots work for framework islands too: children passed to a React component arrive as `children`, and named slots arrive as props with the slot name in camelCase. This is covered in the islands note.

---

## 7. Slot Fallback Content and Checking Slots

Anything placed **inside** `<slot>...</slot>` is the fallback, used only if the parent passes nothing for that slot.

```astro
<article>
  <slot><p>No content given</p></slot>
  <footer><slot name="footer">Default footer</slot></footer>
</article>
```

Real output when `Card` was used without children:

```html
<article class="card extra empty">
  <h3>Empty</h3><p>No content given</p><p>No items</p>
</article>
```

Checking whether a slot was provided with `Astro.slots`:

```astro
---
const hasFooter = Astro.slots.has('footer');
const footerHtml = await Astro.slots.render('footer');           // string of rendered HTML
const withArgs = await Astro.slots.render('item', [item, index]); // slot as a render function
---
{hasFooter && <footer><slot name="footer" /></footer>}
```

| Method | Returns |
|---|---|
| `Astro.slots.has(name)` | `true` if the parent passed that slot |
| `Astro.slots.render(name, args?)` | Promise of rendered HTML string |
| `<slot />` in the template | Renders the slot in place |

`Astro.slots.has` is the right way to avoid rendering an empty `<footer>`/wrapper element (the fallback content does not count as "provided"). In `Card.astro` we only wrapped the footer when `Astro.slots.has('footer')` was true; the `Empty` card output had no `<footer>` at all.

`Astro.slots.render` with arguments lets a parent pass a function-like slot: the parent writes `{(item) => <li>{item}</li>}` as the child and the child calls `render('default', [item])`. It is the Astro answer to "render props".

---

## 8. Conditional Rendering

```astro
---
const user = { name: 'Ada', admin: true } as const;
const items: string[] = [];
const status: 'loading' | 'ok' | 'error' = 'ok';
---
<!-- ternary -->
{user ? <p>Welcome {user.name}</p> : <a href="/login">Log in</a>}

<!-- logical AND -->
{user.admin && <a href="/admin">Admin</a>}

<!-- empty state -->
{items.length > 0 ? <ul>{items.map((i) => <li>{i}</li>)}</ul> : <p>Nothing yet.</p>}

<!-- multiple branches: compute in the fence -->
{status === 'loading' && <p>Loading</p>}
{status === 'error' && <p>Failed</p>}
{status === 'ok' && <p>Done</p>}
```

For more than two branches, prefer a lookup object or an early compute step:

```astro
---
const labels = { loading: 'Loading', ok: 'Done', error: 'Failed' } as const;
---
<p>{labels[status]}</p>
```

Gotchas:

- `{count && <p>{count}</p>}` prints `0` when `count` is `0`. Use `{count > 0 && ...}`.
- Elements inside ternaries must be valid HTML-like fragments. Multiple siblings in a branch need a `<Fragment>` or an enclosing element:

```astro
{loggedIn ? (
  <Fragment>
    <a href="/me">Me</a>
    <a href="/logout">Log out</a>
  </Fragment>
) : (
  <a href="/login">Log in</a>
)}
```

- Conditional **imports** are not possible in the template; to load components conditionally, import them all and choose in the template (the unused one is still bundled for the server, but unused islands send no JS).

---

## 9. List Rendering

Use `Array.prototype.map` and return elements. A `key` attribute is **not required** (no virtual DOM diffing).

```astro
---
const posts = [
  { id: 1, title: 'First', tags: ['astro', 'intro'] },
  { id: 2, title: 'Second', tags: [] },
];
---
<ul>
  {posts.map((post) => (
    <li>
      <a href={`/blog/${post.id}`}>{post.title}</a>
      {post.tags.length > 0 && (
        <ul>{post.tags.map((t) => <li class="tag">{t}</li>)}</ul>
      )}
    </li>
  ))}
</ul>
```

Other patterns:

```astro
---
const sorted = [...posts].sort((a, b) => a.title.localeCompare(b.title)); // copy before sorting
const grouped = Object.groupBy(posts, (p) => p.tags[0] ?? 'misc');        // Node 22 supports Object.groupBy
---
{Object.entries(grouped).map(([tag, group]) => (
  <section>
    <h3>{tag}</h3>
    {group?.map((p) => <p>{p.title}</p>)}
  </section>
))}
```

Tips:

- Sort **a copy** (`[...arr].sort`) so you do not mutate shared data (important with content collections which may be cached).
- Async data is awaited in the fence. If you need `await` per item, use `await Promise.all(items.map(async (i) => ...))` in the fence and then render synchronously.
- Rendering thousands of items is cheap; Astro streams the output in on-demand mode.

---

## 10. Fragment

`<Fragment>` (or the shorthand `<>...</>`) groups elements without adding a wrapper to the HTML.

```astro
<Fragment>
  <li>One</li>
  <li>Two</li>
</Fragment>

<>
  <li>Three</li>
</>
```

When you need it:

1. Returning several siblings from a ternary or `map` callback.
2. Giving a named slot several elements: `<Fragment slot="footer">...</Fragment>`.
3. Combining with `set:html` to inject raw HTML without a wrapper element (see the next section).

Our test output for `<Fragment set:html={'<b>bold</b>'} />` was just `<b>bold</b>` with no parent tag.

The shorthand `<>` does **not** accept attributes or directives (`slot`, `set:html`); use `<Fragment>` in those cases.

---

## 11. `set:html` and `set:text` Directives

Directives are special attributes with a colon. `set:html` and `set:text` control how a string becomes element content.

```astro
---
const html = '<b>bold</b>';
const cms = await getArticle(); // maybe returns HTML from a CMS
---
<div set:html={html} />          <!-- inserts raw HTML, NOT escaped -->
<p set:text={html} />            <!-- escapes: shows the text <b>bold</b> -->
<Fragment set:html={cms.body} /> <!-- raw HTML without a wrapper element -->
```

Real rendered output:

```html
<b>bold</b>                          <!-- Fragment set:html -->
<p ...>&lt;b&gt;bold&lt;/b&gt;</p>   <!-- set:text -->
```

| Directive | Escapes? | Typical use |
|---|---|---|
| `{expr}` | Yes | Everything by default |
| `set:text` | Yes | Same as `{expr}` but replaces all children |
| `set:html` | **No** | HTML from a CMS, a Markdown-to-HTML step, inline SVG strings |

**Security:** `set:html` with user-supplied input is an XSS hole. Sanitize it on the server (for example with `sanitize-html` or DOMPurify on the server side) before rendering.

Other uses: inline a JSON blob for a script:

```astro
<script type="application/json" id="boot" set:html={JSON.stringify({ userId: 42 })} />
```

Escape `<` in the JSON if the data is untrusted (for example `.replace(/</g, '\\u003c')`).

---

## 12. `class:list` and Dynamic Classes

`class:list` builds a `class` attribute from strings, objects, arrays and falsy values, similar to the `clsx` library (no import needed).

```astro
---
const { isActive = false, size = 'md', class: extra } = Astro.props;
const disabled = true;
---
<button class:list={[
  'btn',
  `btn-${size}`,
  { active: isActive, disabled },
  isActive && 'is-on',
  extra,
]}>Go</button>
```

Real output from `Card.astro` (`class:list={['card', className, { empty: items.length === 0 }]}` with `class="extra"` passed in and no items):

```html
<article class="card extra empty" ...>
```

| Input | Result |
|---|---|
| `'a'` | `a` |
| `['a', 'b']` | `a b` (nested arrays are flattened) |
| `{ a: true, b: false }` | `a` |
| `undefined`, `null`, `false` | skipped |
| `new Set(['a'])` | `a` |

Other dynamic attribute notes:

- Passing `class` to a component only works if the component forwards it: read `Astro.props.class` and apply it. Otherwise the attribute is ignored.
- `style` objects: `<div style={{ color: 'red', '--gap': '4px' }}>`.
- To pass a CSS custom property from the server use `define:vars` (next section).
- Scoped styles do not apply to elements inside a child component unless the child's root receives your `class`, or you use `:global()` (see the styling note).

---

## 13. `define:vars`: Passing Server Values to CSS and Scripts

`define:vars` takes an object and exposes each key to a `<style>` as a CSS custom property, or to a `<script>` as a JavaScript constant.

```astro
---
const color = 'tomato';
---
<p id="v">vars</p>
<style define:vars={{ color }}>
  #v { color: var(--color); }
</style>
<script define:vars={{ color }}>
  console.log(color);
</script>
```

Real output:

```html
<p id="v" style="--color: tomato;" data-astro-cid-lcdefpme>vars</p>
<script>(function(){const color = "tomato";
console.log(color);})();</script>
```

Behavior and pitfalls we observed:

1. **Style**: the variables are applied as an inline `style="--color: ..."` on **the elements of the component's template**, not just the matching selectors. In the scratch page the `<h1>`, `<p>` and `<code>` siblings all received `style="--color: tomato;"`. A slotted `<span slot="footer">` written in that page got it too. Harmless in practice because it is a custom property, but it adds weight to the HTML.
2. **Script**: using `define:vars` on a `<script>` makes it **`is:inline` implicitly**: the script is **not bundled**, cannot `import` modules, and is wrapped in an IIFE (as the output above shows), with the variables injected as constants. If you need imports *and* data, put the data on `data-*` attributes or a JSON script tag and read it from a normal bundled script:

```astro
<div id="map" data-lat={lat} data-lng={lng}></div>
<script>
  import { initMap } from '../lib/map';
  const el = document.getElementById('map')!;
  initMap(el, Number(el.dataset.lat), Number(el.dataset.lng));
</script>
```

3. Values are JSON-serialized, so functions and class instances are not supported.

---

## 14. `is:raw` and `is:inline`

**`is:raw`** tells the compiler to treat the contents as plain text: `{}` and component tags are not interpreted. Perfect for showing code samples that contain braces.

```astro
<pre><code is:raw>function f() { return {a: 1}; }  {not} {evaluated}</code></pre>
```

Output: the curly braces stay in the HTML exactly as written (we saw `{not} {evaluated}` in the output).

**`is:inline`** opts a `<script>` or `<style>` out of Astro's processing:

```astro
<script is:inline>
  // Not bundled, not minified, not type-checked. Output exactly as written.
  console.log('inline');
</script>
```

Real output: `<script>console.log('inline');</script>`, while a normal `<script>` containing TypeScript became `<script type="module">console.log(`bundled`);</script>`.

Use `is:inline` for:

- Third-party snippets that must not be rewritten (analytics, a theme-flash prevention script that must run before paint).
- Scripts with `define:vars` (implicit).
- Scripts referencing files in `public/` by absolute URL.

---

## 15. `script` and `style` Tags in Components

### Scripts

A plain `<script>` in an `.astro` file is **processed and bundled**:

```astro
<button id="btn">Click</button>
<script>
  import confetti from 'canvas-confetti';
  const btn = document.getElementById('btn') as HTMLButtonElement;
  btn.addEventListener('click', () => confetti());
</script>
```

What Astro does:

- Bundles and minifies with Vite; resolves npm imports and TypeScript.
- Emits it as `<script type="module">` (deferred automatically).
- **De-duplicates**: if the component is used ten times on a page, the script is included **once**. So do not rely on per-instance variables; query for elements.
- Small scripts get inlined into the HTML (our one-liner became an inline `type="module"` script); larger ones become `_astro/*.js` files.
- A `<script>` with `src` pointing to a file in `src/` is bundled; one pointing into `public/` needs `is:inline`.

In the scratch build an `islands.astro` page with a script that imported a nanostores atom produced `/_astro/islands.astro_astro_type_script_index_0_lang.<hash>.js` plus a shared `cart.<hash>.js` chunk.

For several instances of the same component, use a custom element so each instance has its own scope:

```astro
<star-rating data-value="4">...</star-rating>
<script>
  class StarRating extends HTMLElement {
    connectedCallback() {
      const value = Number(this.dataset.value);
      this.querySelector('output')!.textContent = String(value);
    }
  }
  customElements.define('star-rating', StarRating);
</script>
```

### Styles

A `<style>` in a component is **scoped** by default. Astro adds a `data-astro-cid-*` attribute to the component's elements and to the selectors. Real output:

```html
<style>.card[data-astro-cid-yk4hkwyg]{border:1px solid var(--brand)}
h2[data-astro-cid-yk4hkwyg]{color:red}</style>
...
<article class="card ..." data-astro-cid-yk4hkwyg><h2 data-astro-cid-yk4hkwyg="true">Hello</h2>
```

You can use `lang="scss"` or `lang="css"` as needed, `<style is:global>` for global CSS, and `:global(...)` for a single selector. Deeper coverage is in the styling note.

| Tag | Default behavior | Opt-outs |
|---|---|---|
| `<script>` | Bundled, module, deduplicated | `is:inline`, `define:vars` |
| `<style>` | Scoped to the component, bundled | `is:global`, `:global()`, `define:vars` |

**Common mistake:** expecting a `<script>` to see component props. It cannot; scripts run in the browser after render. Pass data through `data-*` attributes, `define:vars` (inline), or JSON script tags.

---

## 16. Comments

```astro
---
// JS comment in the frontmatter: never in the output
/* block comment too */
---
<!-- HTML comment: may be emitted in the HTML -->
{/* JSX style comment: never emitted */}
```

What we saw in real output:

- `{/* ... */}` was always removed.
- An HTML comment written directly in a page's top-level template was **kept** (`<!-- kept? -->` appeared in the output of `styled.astro`).
- An HTML comment passed as slot content inside a layout component (our `index.astro` wrapped in `<Base>`) did **not** appear in the built HTML.

Do not rely on HTML comments for anything. If you must not leak a note to the public HTML, use the JSX style `{/* */}` or a frontmatter comment.

---

## 17. Dynamic Tags and Dynamic Components

A variable that starts with a **capital letter** can be used as a tag name or component:

```astro
---
import Card from '../components/Card.astro';
import Alert from '../components/Alert.astro';

const Tag = 'section';                    // a string = HTML element
const Dyn = Card;                         // a component reference
const map = { card: Card, alert: Alert };
const { type = 'card' } = Astro.props;
const Block = map[type as keyof typeof map];
---
<Tag>dynamic tag</Tag>
<Dyn title="dyn" />
<Block title="from a map" />
```

Real output: `<section>dynamic tag</section>` and the `Card` rendered as normal.

Rules and caveats:

- The variable **must** be capitalized (`Tag`, not `tag`), or Astro treats `<tag>` as the literal HTML element `tag`.
- Directives like `set:html` work with dynamic tags (`<Tag set:html={html} />`).
- Hydration directives on dynamic components (`<Block client:load />`) need the component to be a framework component that Astro can see statically. Astro must know **at build time** which component file to bundle for the browser, so keep client components imported statically and picked from a map, and avoid choosing them from a runtime string with dynamic `import()`.
- Use this pattern for CMS block renderers (a "page builder"): a map from `block._type` to component.

---

## 18. Component Composition Patterns

### Small presentational components

```astro
---
// Button.astro
interface Props { href?: string; variant?: 'solid' | 'ghost' }
const { href, variant = 'solid' } = Astro.props;
const Tag = href ? 'a' : 'button';
---
<Tag href={href} class:list={['btn', variant]}><slot /></Tag>
```

### Wrapper components with prop forwarding

```astro
---
import type { HTMLAttributes } from 'astro/types';
interface Props extends HTMLAttributes<'section'> { title: string }
const { title, ...attrs } = Astro.props;
---
<section {...attrs}>
  <h2>{title}</h2>
  <slot />
</section>
```

### Layout of slot and data-fetching components

Fetch in a parent and pass data down as props, or fetch inside a leaf component. Because everything awaits on the server, both work. Rendering is streamed, so a slow leaf component delays only its own part of the output when the page is rendered on demand. If two fetches are independent and live in the same frontmatter, start them together with `Promise.all`.

### Compound components

```astro
<Tabs>
  <Tab title="One">First</Tab>
  <Tab title="Two">Second</Tab>
</Tabs>
```

Because slots render once and there is no shared state, build compound components by passing data down as props or by using `Astro.slots.render` to capture children, or move to a framework island if the children need to talk to each other in the browser.

### Mixing with framework components

```astro
---
import Counter from './Counter.tsx';
---
<Counter client:visible start={5}>
  <p>This `children` content is rendered by Astro, HTML only</p>
</Counter>
```

Without a directive, the React component is rendered to static HTML. With a directive, it hydrates.

### Organising a component library

- Group by feature (`components/blog/`, `components/ui/`).
- Put pure UI in `components/ui`, pages-specific composition in `components/<feature>`.
- Export props types next to the component and re-export from an `index.ts` barrel only for framework components (barrel files can defeat tree-shaking for `.astro` pages if abused).
- Publishing: a component package can ship `.astro` files directly; consumers import them like local components.

---

## 19. The `Astro` Global

`Astro` is available in every `.astro` file's frontmatter and template without importing. Selected members (all exist in the installed 7.5.2 runtime):

| Property | Meaning |
|---|---|
| `Astro.props` | Props passed to the component |
| `Astro.slots` | `has(name)`, `render(name, args?)` |
| `Astro.url` | `URL` of the current request (the pathname includes the trailing slash per `build.format`/`trailingSlash`) |
| `Astro.site` | `URL` from the config `site`, or `undefined` |
| `Astro.generator` | `Astro v7.5.2`, used for `<meta name="generator">` |
| `Astro.params` | Dynamic route params, for example `{ slug: 'first-post' }` |
| `Astro.request` | Standard `Request` (headers, method) |
| `Astro.response` | Mutable `status`, `statusText` and `headers` for the response |
| `Astro.cookies` | `get`, `set`, `has`, `delete` |
| `Astro.redirect(path, status?)` | Returns a redirect `Response` (use with `return`) |
| `Astro.rewrite(path)` | Render another route without changing the URL |
| `Astro.locals` | Data set in middleware |
| `Astro.clientAddress` | Client IP (adapter dependent) |
| `Astro.currentLocale`, `Astro.preferredLocale` | i18n helpers |
| `Astro.session` | Server session or `undefined` (needs the `session` config and an adapter) |
| `Astro.cache` | Response cache control (new in 7.0 together with the `cache` and `routeRules` config options; not exercised locally) |
| `Astro.callAction(...)` | Call an Astro Action from the server |
| `Astro.getActionResult(...)` | Read the result of a form-posted action |
| `Astro.isPrerendered` | `true` for prerendered pages |
| `Astro.self` | The component itself, for recursion |
| `Astro.routePattern` | The matched route pattern, for example `/blog/[slug]` |

Examples:

```astro
---
// Highlight the current nav link
const { pathname } = Astro.url;
const links = [{ href: '/', label: 'Home' }, { href: '/about/', label: 'About' }];

// Recursive component (tree menu)
const { items } = Astro.props;
const Self = Astro.self;
---
<nav>
  {links.map((l) => (
    <a href={l.href} aria-current={pathname === l.href ? 'page' : undefined}>{l.label}</a>
  ))}
</nav>
<ul>{items.map((i) => <li>{i.label}{i.children && <Self items={i.children} />}</li>)}</ul>
```

Cookies and headers on an on-demand page:

```astro
---
export const prerender = false;
const user = Astro.cookies.get('user')?.value ?? 'guest';
Astro.response.headers.set('Cache-Control', 'private, no-store');
---
<p>Hello {user}</p>
```

We verified `Astro.cookies.get` inside a server island component: with the cookie `user=ada` the island responded `<p>Hello ada (32) at 2026</p>`.

Prerendered pages (static) cannot read per-request data: `Astro.request.headers` is not meaningful at build time and `Astro.cookies` is empty. Opt the page out of prerendering first.

The related **endpoint context** (`APIRoute`) exposes the same members (`params`, `request`, `cookies`, `redirect`, `locals`, `site`, `url`), described in the routing note.

**Removed:** `Astro.glob()` no longer exists in the 7.5.2 runtime. Use `import.meta.glob('../content/blog/*.md', { eager: true })` (we used it to list file paths: `../content/blog/draft.md,../content/blog/first-post.md`) or content collections.

---

## Quick Cheat Sheet

| Task | Syntax |
|---|---|
| Frontmatter fence | `---` code `---` then template |
| Read props with default | `const { name = 'x' } = Astro.props;` |
| Type props | `interface Props { name?: string }` |
| Default slot / named slot | `<slot />`, `<slot name="x" />`, usage `<p slot="x">` |
| Slot fallback | `<slot>fallback</slot>` |
| Slot given? | `Astro.slots.has('x')` |
| Several elements into a named slot | `<Fragment slot="x">...</Fragment>` |
| Condition / loop | `{cond && <A/>}`, `{cond ? <A/> : <B/>}`, `{list.map((i) => <li>{i}</li>)}` |
| Raw HTML / escaped text | `set:html={s}` / `set:text={s}` |
| Dynamic classes | `class:list={['a', { b: flag }, extra]}` |
| Server value to CSS | `<style define:vars={{ color }}>` |
| Server value to script | `<script define:vars={{ id }}>` (becomes inline) |
| Show literal braces | `<code is:raw>{x}</code>` |
| Unbundled script | `<script is:inline>` |
| Global style | `<style is:global>` or `:global(sel)` |
| Dynamic tag / component | `const Tag = 'h2'; <Tag>` (capitalized) |
| Spread attributes | `<a {...attrs}>` |
| JSX comment | `{/* note */}` |
| Redirect from a page | `return Astro.redirect('/x/', 301)` |
| No `Astro.glob` | `import.meta.glob(..., { eager: true })` or collections |

---

## Practice Questions

**1. What runs in the `---` fence, and how can you pass a value computed there to client-side JavaScript?**

<details><summary>Answer</summary>

The fence runs only on the server. To get a value to the browser you can put it in a `data-*` attribute (read it from a bundled `<script>`), embed JSON in a `<script type="application/json" set:html={...}>` tag, or use `<script define:vars={{ value }}>` (which makes the script inline and unbundled, so it cannot import modules).

</details>

**2. You pass `class="extra"` to your component but it never shows up. Why, and how do you fix it?**

<details><summary>Answer</summary>

Astro components do not forward attributes automatically. The component must read `class` from `Astro.props` (rename it while destructuring: `const { class: className } = Astro.props;`) and apply it, typically with `class:list={['card', className]}`. Alternatively extend `HTMLAttributes<'div'>` and spread `...rest` on the root element.

</details>

**3. How do you render a footer wrapper only when the parent supplied a `footer` slot?**

<details><summary>Answer</summary>

Check `Astro.slots.has('footer')` in the frontmatter and conditionally render `{hasFooter && <footer><slot name="footer" /></footer>}`. Fallback content does not count as provided, so `has` returns `false` when the parent passes nothing.

</details>

**4. What is the difference between `{html}`, `set:text={html}` and `set:html={html}` when `html` is `'<b>bold</b>'`?**

<details><summary>Answer</summary>

`{html}` and `set:text` escape the string and print the literal text `<b>bold</b>` (`&lt;b&gt;bold&lt;/b&gt;` in the HTML source). `set:html` inserts it unescaped as real markup (`<b>bold</b>`). Use `set:html` only with trusted or sanitized content to avoid XSS. `<Fragment set:html={...} />` injects it without a wrapper element.

</details>

**5. Why does `<tag>` not render the component stored in `const tag = Card;`, and what is the fix?**

<details><summary>Answer</summary>

Lowercase names are treated as literal HTML elements. A dynamic tag or component variable must start with a capital letter: `const Tag = Card; <Tag title="x" />`. The same works with strings: `const Tag = 'section'; <Tag>...</Tag>`.

</details>

**6. A `<script>` in a component is used by five instances of the component. How many times does it run and how do you handle per-instance state?**

<details><summary>Answer</summary>

Astro de-duplicates bundled scripts: the code is included and executed **once** per page, regardless of how many instances exist. For per-instance behavior, select all instances in the script (`document.querySelectorAll(...)`), or define a custom element (`class MyThing extends HTMLElement`) whose `connectedCallback` runs once per instance.

</details>

**7. What side effects does `define:vars` have on a `<script>` and on a `<style>`?**

<details><summary>Answer</summary>

On a `<script>` it makes the script `is:inline`: no bundling, no imports, it is wrapped in an IIFE with the variables declared as constants. On a `<style>` the values become CSS custom properties applied as inline `style="--name: value"` on the elements of that component's template (we saw every top-level element in the page, plus slotted elements written there, receive them), so the properties are available via `var(--name)`.

</details>

**8. When is `return Astro.redirect('/login')` valid, and what does it become in a static build?**

<details><summary>Answer</summary>

It is valid at the top level of a page's frontmatter (not in child components). On a page rendered on demand it returns a real HTTP redirect response. In a prerendered static build there is no server to send a `Location` header, so Astro emits an HTML page with `<meta http-equiv="refresh">`, a `noindex` robots tag and a canonical link, as seen in the scratch build output.

</details>

**9. `{items.length && <ul>...</ul>}` prints `0` on the page for an empty list. Why, and what is the correct form?**

<details><summary>Answer</summary>

`0` is a valid renderable value, not `false`, so the expression `0 && ...` evaluates to `0` and Astro prints it. Use a boolean comparison: `{items.length > 0 && <ul>...</ul>}` or a ternary with an explicit empty state.

</details>

**10. What replaced `Astro.glob()` in current Astro, and what is the first thing you do when a tutorial uses an API that fails?**

<details><summary>Answer</summary>

`Astro.glob()` was removed; use `import.meta.glob(pattern, { eager: true })` for arbitrary files or content collections (`getCollection`) for content. When a tutorial's API fails, check the installed Astro version and the types in `node_modules/astro` (and the upgrade guides), because Astro has changed substantially across v4, v5, v6 and v7.

</details>
