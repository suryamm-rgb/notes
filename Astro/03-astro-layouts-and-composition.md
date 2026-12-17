# Astro Layouts and Composition

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What a Layout Is](#1-what-a-layout-is)
2. [Your First Layout](#2-your-first-layout)
3. [Layout Props and TypeScript](#3-layout-props-and-typescript)
4. [Nested Layouts](#4-nested-layouts)
5. [Head Management with a Head Slot](#5-head-management-with-a-head-slot)
6. [A Reusable SEO Component](#6-a-reusable-seo-component)
7. [Astro.url, Astro.site and Canonical URLs](#7-astrourl-astrosite-and-canonical-urls)
8. [Structured Data, Sitemap, RSS and robots.txt](#8-structured-data-sitemap-rss-and-robotstxt)
9. [Markdown and MDX Layouts](#9-markdown-and-mdx-layouts)
10. [Layouts for Content Collections](#10-layouts-for-content-collections)
11. [Reusable Partials and Components](#11-reusable-partials-and-components)
12. [Page Partials](#12-page-partials)
13. [Slot Patterns](#13-slot-patterns)
14. [Passing Data Down: Props, Context Objects and Locals](#14-passing-data-down-props-context-objects-and-locals)
15. [Building a Component Library](#15-building-a-component-library)
16. [Composition Pitfalls and Real-World Tips](#16-composition-pitfalls-and-real-world-tips)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. What a Layout Is

Astro has no special "layout" feature. A layout is **an ordinary `.astro` component** that wraps the page content with the shared shell: the `<html>`, `<head>`, navigation, footer and a `<slot />` where the page body goes.

Why this is powerful:

- Anything you can do in a component works in a layout: props, slots, imports, data fetching, nested components.
- Layouts compose. A page uses a layout; a layout can use another layout.
- Two kinds of files use layouts: **pages** (`.astro` pages import and wrap themselves) and **Markdown/MDX pages** (through the `layout` frontmatter key).

Conventionally layouts live in `src/layouts/`, but that is just a naming convention.

---

## 2. Your First Layout

```astro
---
// src/layouts/Base.astro
interface Props {
  title: string;
  description?: string;
}
const { title, description = 'Default description' } = Astro.props;
import '../styles/global.css';
---
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width" />
    <meta name="generator" content={Astro.generator} />
    <title>{title}</title>
    <meta name="description" content={description} />
  </head>
  <body>
    <header><a href="/">Home</a></header>
    <slot />
    <footer>&copy; 2026</footer>
  </body>
</html>
```

Using it:

```astro
---
// src/pages/index.astro
import Base from '../layouts/Base.astro';
---
<Base title="Home">
  <h1>Welcome</h1>
</Base>
```

Everything between `<Base>` and `</Base>` replaces the `<slot />`. The compiled page from our scratch project (headers abbreviated):

```html
<!DOCTYPE html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width">
<meta name="generator" content="Astro v7.5.2"><title>Home</title>
<meta name="description" content="Default description">
<link rel="canonical" href="https://example.com/">...
```

Notes:

- The layout must output a full `<html>` document **or** the page must. Astro will not invent `<head>` for you. A page without any html root gets only `<!DOCTYPE html>` prepended.
- Importing CSS in the layout frontmatter (`import '../styles/global.css'`) bundles it into every page that uses the layout. Because it is a normal import, the CSS pipeline (PostCSS, Tailwind, Sass) applies.
- `<meta name="generator" content={Astro.generator} />` is included by the official templates and prints `Astro v7.5.2`. It is optional.
- Keep the layout's `<html lang="...">` accurate for accessibility and SEO; make it a prop if you serve several languages.

---

## 3. Layout Props and TypeScript

Declare an `interface Props` and destructure `Astro.props`. Give optional props defaults.

```astro
---
import type { HTMLAttributes } from 'astro/types';

interface Props {
  title: string;
  description?: string;
  image?: string;                 // path relative to the site
  noindex?: boolean;
  bodyClass?: string;
}

const { title, description = 'Default description', image = '/og.png', noindex = false, bodyClass } = Astro.props;
---
```

`astro check` will flag any page that forgets `title` or passes the wrong type (we showed this in the components note). For forwarding native attributes, extend `HTMLAttributes<'body'>`.

For a layout used by Markdown through frontmatter, use `MarkdownLayoutProps`:

```astro
---
import type { MarkdownLayoutProps } from 'astro';
type Props = MarkdownLayoutProps<{ title: string; pubDate: string }>;
const { frontmatter, headings, url, file } = Astro.props;
---
```

---

## 4. Nested Layouts

Layouts can wrap other layouts. A common structure is `Base` (html/head/footer) -> `Docs` or `Post` (sidebar, article styling).

```astro
---
// src/layouts/Docs.astro
import Base from './Base.astro';

interface Props {
  title: string;
  toc?: boolean;
}
const { title, toc = true } = Astro.props;
---
<Base title={`${title} | Docs`}>
  <slot name="head" slot="head" />
  <aside>{toc && 'TOC'}</aside>
  <main><slot /></main>
</Base>
```

The `<slot name="head" slot="head" />` line **forwards** a named slot: whatever the page puts in `slot="head"` passes through `Docs` into `Base`'s head slot. A page that uses the nested layout:

```astro
---
import Docs from '../layouts/Docs.astro';
---
<Docs title="Guide">
  <link slot="head" rel="stylesheet" href="/extra.css" />
  <h1>Guide</h1>
</Docs>
```

Real output (we built exactly this):

```html
<title>Guide | Docs</title>
<meta name="description" content="Default description">
<link rel="canonical" href="https://example.com/nested/">
<meta property="og:image" content="https://example.com/og.png">
<link rel="stylesheet" href="/extra.css">
<link rel="stylesheet" href="/_astro/Base.5YY0j4RI.css">
```

The extra link landed inside `<head>`, and the title was composed from both layouts.

Guidance:

- Keep nesting to **two or three levels**. Deeper chains make props hard to follow.
- Pass shared props explicitly (title, description). Alternatively, spread the whole props object: `<Base {...Astro.props}>` (works when the child's `Props` extends the parent's).
- Use composition instead of inheritance where possible: instead of `BlogLayout` extending `Base`, render `Base` with `<BlogHeader />` and `<BlogSidebar />` as normal components.

```astro
---
import Base from './Base.astro';
import type { ComponentProps } from 'astro/types';

type Props = ComponentProps<typeof Base> & { readingTime?: string };
const { readingTime, ...baseProps } = Astro.props;
---
<Base {...baseProps}>
  <article>
    {readingTime && <p class="meta">{readingTime}</p>}
    <slot />
  </article>
</Base>
```

---

## 5. Head Management with a Head Slot

Astro has no `<Head>` component like Next.js. Everything in the document head is plain HTML written in your layout. To let pages add head tags, give the layout a named slot inside `<head>`:

```astro
<head>
  <meta charset="utf-8" />
  <title>{title}</title>
  <slot name="head" />       <!-- pages inject extra tags here -->
</head>
```

```astro
<Base title="Pricing">
  <script slot="head" type="application/ld+json" set:html={JSON.stringify(jsonLd)} />
  <link slot="head" rel="preload" as="image" href="/hero.webp" />
  <h1>Pricing</h1>
</Base>
```

Order of head content in the built output:

1. Tags written literally in the layout's `<head>`
2. Slotted tags (where the slot is)
3. Astro-injected `<link rel="stylesheet">` / `<style>` for the page's CSS (and `<script>` for bundled scripts)

Our nested-layout output above shows 3 as `<link rel="stylesheet" href="/_astro/Base.5YY0j4RI.css">` after the slotted link.

What belongs in the head:

| Tag | Notes |
|---|---|
| `<meta charset>`, `<meta name="viewport">` | Always first |
| `<title>`, `<meta name="description">` | Per page |
| `<link rel="canonical">` | Per page, absolute URL |
| Open Graph and Twitter tags | Per page |
| `<link rel="icon">` | Usually from `public/` |
| `<link rel="alternate" type="application/rss+xml">` | Feed discovery |
| `<link rel="sitemap">` | Optional |
| Theme-flash script | `<script is:inline>` so it runs before paint |
| `<ClientRouter />` | Enables view transitions (see the client scripts note) |
| `<Font cssVariable="--font-x" />` | From the fonts API (see the styling note) |

**Common mistake:** putting a bundled `<script>` or `<style>` in a layout and assuming it appears exactly where it is written. Astro hoists and bundles them. If order matters (a script that must run before paint) use `is:inline`.

---

## 6. A Reusable SEO Component

Extract all meta tags into one component and render it from the layout:

```astro
---
// src/components/SEO.astro
interface Props {
  title: string;
  description?: string;
  image?: string;
  type?: 'website' | 'article';
  publishedTime?: Date;
  noindex?: boolean;
}

const {
  title,
  description = 'A fast site built with Astro',
  image = '/og-default.png',
  type = 'website',
  publishedTime,
  noindex = false,
} = Astro.props;

const siteName = 'My Site';
const canonical = new URL(Astro.url.pathname, Astro.site);
const imageUrl = new URL(image, Astro.site);
const fullTitle = Astro.url.pathname === '/' ? title : `${title} | ${siteName}`;
---
<title>{fullTitle}</title>
<meta name="description" content={description} />
<link rel="canonical" href={canonical} />
{noindex && <meta name="robots" content="noindex, nofollow" />}

<meta property="og:type" content={type} />
<meta property="og:site_name" content={siteName} />
<meta property="og:title" content={title} />
<meta property="og:description" content={description} />
<meta property="og:url" content={canonical} />
<meta property="og:image" content={imageUrl} />
{publishedTime && <meta property="article:published_time" content={publishedTime.toISOString()} />}

<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:title" content={title} />
<meta name="twitter:description" content={description} />
<meta name="twitter:image" content={imageUrl} />
```

In the layout: `<head>... <SEO {...seo} /> <slot name="head" /></head>`.

Notes:

- An attribute value that is a `URL` object is stringified automatically: `href={canonical}` rendered `href="https://example.com/nested/"` in our build.
- The `description` should be roughly 120 to 160 characters; titles 50 to 60.
- Use absolute URLs for `og:image` and `canonical`. That is why `site` in `astro.config.mjs` is mandatory for SEO.
- For article pages pass `type="article"` and the dates from the content collection entry.
- OG images can be generated at build time as an endpoint (for example with `satori` + `sharp`), returning a PNG per post. This is a nice real-world feature but not required.

---

## 7. Astro.url, Astro.site and Canonical URLs

| Value | Meaning | Example |
|---|---|---|
| `Astro.url` | `URL` of the current request/page | `new URL('https://example.com/blog/first-post/')` |
| `Astro.url.pathname` | Path including `base` and trailing slash policy | `/blog/first-post/` |
| `Astro.url.searchParams` | Query string (only meaningful for on-demand pages) | |
| `Astro.url.origin` | Origin used by the request | `http://localhost:4321` in dev |
| `Astro.site` | The `site` config value as a `URL`, or `undefined` | `https://example.com/` |
| `Astro.generator` | `Astro v7.5.2` | |
| `import.meta.env.SITE` | Same as the config `site` string | |
| `import.meta.env.BASE_URL` | The `base` config value | `/` or `/docs` |

Canonical URL:

```astro
---
const canonicalURL = new URL(Astro.url.pathname, Astro.site);
---
<link rel="canonical" href={canonicalURL} />
```

Real output (page `/nested/`): `<link rel="canonical" href="https://example.com/nested/">`.

Why not use `Astro.url.href`? During `dev` and sometimes in on-demand rendering behind proxies, the origin of `Astro.url` is `localhost` or an internal host. `Astro.site` gives the public origin. Note the pitfalls:

1. **`Astro.site` is `undefined` when `site` is missing**, and `new URL(path, undefined)` throws `TypeError: Invalid URL`. This happened in our build of a second config without `site`: the endpoint that built URLs failed with `Error: Invalid URL` until we added it. Either require `site` in config or guard with `Astro.site ?? Astro.url.origin`.
2. Strip query strings and tracking params in canonicals: use `Astro.url.pathname`, not `.href`.
3. Keep trailing slash consistent with `trailingSlash` and `build.format` or canonicals will differ from what hosts redirect to. In our `trailingSlash: 'always'` project the canonical for the home page was `https://example.com/` and for posts `https://example.com/blog/first-post/`.
4. For paginated or filtered lists, canonicalize to the page itself or the first page, per your SEO strategy.
5. For on-demand behind a reverse proxy, set `security.allowedDomains` so Astro trusts the forwarded host and `Astro.url` reflects the public origin.

Domain-per-environment tip: read `site` from an env var in config:

```js
// astro.config.mjs
export default defineConfig({
  site: process.env.SITE_URL ?? 'http://localhost:4321',
});
```

---

## 8. Structured Data, Sitemap, RSS and robots.txt

### JSON-LD structured data

```astro
---
const jsonLd = {
  '@context': 'https://schema.org',
  '@type': 'BlogPosting',
  headline: post.data.title,
  datePublished: post.data.pubDate.toISOString(),
  author: { '@type': 'Person', name: author.data.name },
  mainEntityOfPage: new URL(Astro.url.pathname, Astro.site).href,
};
---
<script type="application/ld+json" set:html={JSON.stringify(jsonLd)} />
```

`set:html` prevents escaping of the quotes. Only do this with data you trust, because a `</script>` inside a string would break out; if the values come from users, escape `<` as `<` in the JSON string.

### Sitemap

```bash
npx astro add sitemap
```

```js
import sitemap from '@astrojs/sitemap';
export default defineConfig({
  site: 'https://example.com',   // required
  integrations: [sitemap({ filter: (page) => !page.includes('/admin/') })],
});
```

Real build log and output (with `@astrojs/sitemap` 3.7.8):

```text
[@astrojs/sitemap] `sitemap-index.xml` created at `dist`
```

```xml
<sitemapindex ...><sitemap><loc>https://example.com/sitemap-0.xml</loc></sitemap></sitemapindex>
<urlset ...><url><loc>https://example.com/</loc></url><url><loc>https://example.com/about/</loc></url>...
```

In our build the 404 page and every redirect page (`/old-about/`, `/legacy/`, `/news/...`) were left out of `sitemap-0.xml`, but the partial route `/partial/` and the pagination pages `/blog/page/1/` and `/blog/page/2/` were included, so use the `filter` option to drop what you do not want indexed. Advertise it in `public/robots.txt`:

```text
User-agent: *
Allow: /
Sitemap: https://example.com/sitemap-index.xml
```

You can also generate `robots.txt` dynamically so the sitemap URL uses `site`:

```ts
// src/pages/robots.txt.ts
import type { APIRoute } from 'astro';

export const GET: APIRoute = ({ site }) => {
  const body = `User-agent: *\nAllow: /\n\nSitemap: ${new URL('sitemap-index.xml', site).href}\n`;
  return new Response(body, { headers: { 'Content-Type': 'text/plain; charset=utf-8' } });
};
```

### RSS

```bash
npm i @astrojs/rss
```

```ts
// src/pages/rss.xml.ts
import rss from '@astrojs/rss';
import { getCollection } from 'astro:content';
import type { APIContext } from 'astro';

export async function GET(context: APIContext) {
  const posts = await getCollection('blog', (p) => !p.data.draft);
  return rss({
    title: 'My blog',
    description: 'Posts',
    site: context.site!,
    items: posts.map((p) => ({
      title: p.data.title,
      pubDate: p.data.pubDate,
      link: `/blog/${p.id}/`,
    })),
  });
}
```

Real output (shortened):

```xml
<rss version="2.0"><channel><title>My blog</title><description>Posts</description><link>https://example.com/</link>
<item><title>First post</title><link>https://example.com/blog/first-post/</link>
<guid isPermaLink="true">https://example.com/blog/first-post/</guid><pubDate>Mon, 05 Jan 2026 00:00:00 GMT</pubDate></item>...
```

Advertise it in the layout head: `<link rel="alternate" type="application/rss+xml" title="My blog" href="/rss.xml" />`.

---

## 9. Markdown and MDX Layouts

A `.md` or `.mdx` **page** inside `src/pages/` can name its layout in frontmatter:

```markdown
---
layout: ../layouts/MdLayout.astro
title: A page
---
Some text.
```

The path is relative to the file. The layout receives `Astro.props`:

| Prop | Content |
|---|---|
| `frontmatter` | The parsed frontmatter object |
| `headings` | `{ depth, slug, text }[]` |
| `file` | Absolute path to the source file |
| `url` | The page URL (for example `/md-page/`) |
| `content` | A combined object with the frontmatter plus `file`, `url` (kept for compatibility) |
| `rawContent`, `compiledContent` | Functions returning raw Markdown and compiled HTML (Markdown pages only) |

The real key list for our `.md` page:

```text
file, url, content, frontmatter, headings, rawContent, compiledContent, server:root
```

and for the `.mdx` page `rawContent` and `compiledContent` were **absent**:

```text
file, url, content, frontmatter, headings, server:root
```

The layout:

```astro
---
// src/layouts/MdLayout.astro
import type { MarkdownLayoutProps } from 'astro';
import Base from './Base.astro';

type Props = MarkdownLayoutProps<{ title: string; description?: string }>;
const { frontmatter, headings } = Astro.props;
---
<Base title={frontmatter.title} description={frontmatter.description}>
  <nav>
    <ul>{headings.filter((h) => h.depth === 2).map((h) => <li><a href={`#${h.slug}`}>{h.text}</a></li>)}</ul>
  </nav>
  <article><slot /></article>
</Base>
```

Real output of our layout test: the page `<h2 id="section-one">Section one</h2>` was injected into the slot and `headings` contained `["Section one"]`. Heading ids are generated for you (github-slugger style) so anchor links work.

Limitations and tips:

- The `layout` frontmatter key works only for **pages** in `src/pages`. For **content collection** entries it is ignored; render the entry yourself (next section).
- Components can be used inside `.mdx` files by importing them; they appear in the output (our `<Card title="inside" />` rendered fine).
- To style Markdown content consistently, wrap the slot in `<article class="prose">` (Tailwind typography) or scope your CSS with `:global` selectors as described in the styling note, because Markdown HTML is not part of your component's scope.
- In a Markdown page the layout is the only place for `<html>`/`<head>`; Markdown pages never include them.

---

## 10. Layouts for Content Collections

Collection entries are not pages. A dynamic route renders them with a layout of your choice:

```astro
---
// src/pages/blog/[slug].astro
import { getCollection, getEntry, render } from 'astro:content';
import PostLayout from '../../layouts/PostLayout.astro';

export async function getStaticPaths() {
  const posts = await getCollection('blog', ({ data }) => !data.draft);
  return posts.map((post) => ({ params: { slug: post.id }, props: { post } }));
}

const { post } = Astro.props;
const { Content, headings } = await render(post);
const author = await getEntry(post.data.author);
---
<PostLayout title={post.data.title} date={post.data.pubDate} author={author?.data.name} headings={headings}>
  <Content />
</PostLayout>
```

Our scratch version rendered `<h1>First post</h1><p>By Ada Lovelace</p>` plus the rendered Markdown and the headings list. Details of `render`, `getEntry` and references are in the content collections note.

Benefit over the `layout` frontmatter: you can fetch related data (author, tags, next/prev post), do TypeScript-checked props, and use any layout per collection or even per entry (`post.data.layout ?? 'default'` mapping to a component).

---

## 11. Reusable Partials and Components

Break the layout into small components:

```astro
---
// src/layouts/Base.astro
import Header from '../components/Header.astro';
import Footer from '../components/Footer.astro';
import SEO from '../components/SEO.astro';
---
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <SEO {...Astro.props} />
    <slot name="head" />
  </head>
  <body>
    <Header />
    <slot />
    <Footer />
  </body>
</html>
```

Good candidates to extract: `Header`, `Footer`, `Nav`, `SEO`, `Breadcrumbs`, `Pagination`, `PostCard`, `ThemeToggle`, `Analytics` (a small `<script is:inline>`).

Example: a reusable pagination component fed by the `page` object from `paginate()`:

```astro
---
// src/components/Pagination.astro
import type { Page } from 'astro';
interface Props { page: Page<unknown> }
const { page } = Astro.props;
---
<nav aria-label="Pagination">
  {page.url.prev ? <a href={page.url.prev} rel="prev">Previous</a> : <span>Previous</span>}
  <span>Page {page.currentPage} of {page.lastPage}</span>
  {page.url.next ? <a href={page.url.next} rel="next">Next</a> : <span>Next</span>}
</nav>
```

Used as `<Pagination page={page} />`. Typed props make the component reusable across blog, tag and archive pages.

Where to keep what:

| Kind | Place |
|---|---|
| Page shell | `src/layouts/` |
| Reusable UI | `src/components/ui/` |
| Feature-specific blocks | `src/components/<feature>/` |
| Pure functions | `src/utils/` or `src/lib/` |
| Site-wide constants (name, social links) | `src/consts.ts` |

```ts
// src/consts.ts
export const SITE = { title: 'My Site', description: '...', twitter: '@me' } as const;
```

---

## 12. Page Partials

Sometimes a route should return just a **fragment of HTML**, not a full document: the response for an HTMX swap, an inline widget loaded with `fetch`, or a rendered email block. Mark it with `partial`:

```astro
---
// src/pages/partial.astro
export const partial = true;
---
<li>partial fragment</li>
```

Real output (`dist/partial/index.html`):

```html
<li>partial fragment</li>
```

whereas a normal page with a bare fragment gets a doctype prefix (as we saw in `<!DOCTYPE html><p>rest: ...</p>`). With `partial = true`:

- No `<!DOCTYPE html>` is added and no head content (styles, scripts) is injected automatically.
- The file is also not subject to layouts unless you add them.
- It works for `.astro` and `.mdx` pages; for static builds it writes a file, for on-demand pages it is served at request time.

Typical uses:

```astro
<!-- HTMX: load fragments on click -->
<button hx-get="/partials/cart" hx-target="#cart">Refresh cart</button>
<div id="cart"></div>
```

```astro
---
// src/pages/partials/cart.astro
export const prerender = false;
export const partial = true;
const items = await getCartItems(Astro.cookies.get('cart')?.value);
---
<ul>{items.map((i) => <li>{i.name}</li>)}</ul>
```

Since styles are not injected for partials, use inline styles or classes defined in a stylesheet that the main page already loaded. A related tool for per-user content inside an otherwise static page is the **server island** (`server:defer`), covered in the islands note; partials are a good choice when you already use HTMX/Alpine to fetch HTML.

---

## 13. Slot Patterns

### Named slots for regions

```astro
---
// src/layouts/Dashboard.astro
---
<div class="grid">
  <aside><slot name="sidebar"><DefaultSidebar /></slot></aside>
  <main><slot /></main>
  <section><slot name="actions" /></section>
</div>
```

### Forwarding slots through wrappers

```astro
<Inner><slot name="a" slot="a" /><slot /></Inner>
```

### Render a slot to a string and post-process it

```astro
---
const html = await Astro.slots.render('default');
const wordCount = html.replace(/<[^>]*>/g, ' ').split(/\s+/).filter(Boolean).length;
const minutes = Math.max(1, Math.round(wordCount / 220));
---
<p>{minutes} min read</p>
<Fragment set:html={html} />
```

This renders the slot **once** to HTML and then reuses that string, which avoids rendering twice.

### Render-function slots

```astro
---
// List.astro
const { items } = Astro.props;
---
<ul>
  {items.map(async (item) => <li>{await Astro.slots.render('default', [item])}</li>)}
</ul>
```

```astro
<List items={users}>{(user) => <b>{user.name}</b>}</List>
```

### Optional wrappers (only when a slot is present)

```astro
---
const hasHeader = Astro.slots.has('header');
---
{hasHeader && <header class="card-header"><slot name="header" /></header>}
```

### Fallback content as defaults

```astro
<title><slot name="title">My Site</slot></title>
```

Remember slotted content keeps the **scope of the component that wrote it**: styles in the parent apply to the slotted elements even though they render inside the child. And remember that you cannot render the same `<slot />` twice.

---

## 14. Passing Data Down: Props, Context Objects and Locals

Astro has no React-style context. Options for sharing data across a component tree:

| Need | Solution |
|---|---|
| A few values, one or two levels | Props |
| Site constants | A `consts.ts` module |
| Per-request data (user, locale, feature flags) | Middleware sets `Astro.locals`, any component reads it |
| Data computed once for many components in the same render | A cached helper (memoize by key) or pass down as props |
| Client-side shared state | A store library such as nanostores (islands note) |

Per-request data via locals:

```ts
// src/middleware.ts
import { defineMiddleware } from 'astro:middleware';
export const onRequest = defineMiddleware(async (context, next) => {
  context.locals.user = await getUser(context.cookies.get('session')?.value);
  return next();
});
```

```astro
---
// any component or layout, no props needed
const { user } = Astro.locals;
---
<nav>{user ? <a href="/account">{user.name}</a> : <a href="/login">Log in</a>}</nav>
```

For static pages, `Astro.locals` only has build-time middleware data, so do not rely on it for per-user data; use a server island or client-side fetch for that.

Memoizing shared data:

```ts
// src/lib/posts.ts
import { getCollection } from 'astro:content';

let cache: ReturnType<typeof load> | undefined;
const load = () => getCollection('blog', (p) => !p.data.draft);
export const getPosts = () => (cache ??= load());
```

During a build all pages in one process can reuse the result. In dev the module may reload; do not assume persistence.

---

## 15. Building a Component Library

Components compose into a design system.

### In your project

```text
src/components/ui/
  Button.astro
  Card.astro
  Badge.astro
  Modal.astro
  index.ts          # optional: re-exports
```

Keep props typed with `interface Props`, forward `class` and extra attributes, and expose slots for content. Example `Button.astro` (polymorphic: anchor or button):

```astro
---
import type { HTMLAttributes } from 'astro/types';

type Variant = 'solid' | 'outline' | 'ghost';
type Props =
  | (HTMLAttributes<'a'> & { href: string; variant?: Variant })
  | (HTMLAttributes<'button'> & { href?: undefined; variant?: Variant });

const { variant = 'solid', class: className, ...rest } = Astro.props;
const Tag = 'href' in rest && rest.href ? 'a' : 'button';
---
<Tag class:list={['btn', `btn-${variant}`, className]} {...rest}><slot /></Tag>
```

### As a separate package (a workspace or npm package)

An npm package can ship `.astro` files directly:

```json
{
  "name": "@acme/ui",
  "type": "module",
  "exports": {
    "./Button.astro": "./src/Button.astro",
    "./Card.astro": "./src/Card.astro"
  },
  "peerDependencies": { "astro": "^7.0.0" }
}
```

Consumer:

```astro
---
import Button from '@acme/ui/Button.astro';
---
```

When using such packages, tell Vite to process them from source by adding them to `vite.ssr.noExternal` if the build complains about untranspiled `.astro` files:

```js
export default defineConfig({
  vite: { ssr: { noExternal: ['@acme/ui'] } },
});
```

(This is standard Vite behavior; we did not build a package for these notes, so treat the exact need as unverified locally.)

### Using framework component libraries

React, Vue and Svelte libraries (shadcn/ui, Headless UI, Skeleton) work as islands. For libraries that only need CSS (Tailwind UI, DaisyUI) you can stay with pure `.astro` components and no client JS at all.

### Other building blocks

- **Starlight** (`astro add starlight`) is the official documentation theme built on Astro. It supplies layouts, search, sidebar and i18n.
- The **Container API** (`astro/container` is exported by the installed package) renders a component to a string without a dev server, which is handy in unit tests. We did not run it for these notes.
- **Dev toolbar** shows islands, performance audit and accessibility hints during `astro dev`.

---

## 16. Composition Pitfalls and Real-World Tips

1. **A layout inside a layout both emitting `<html>`**: if `Docs` and `Base` both render `<html>` you get nested html elements. Only the outermost layout writes `<html>`, `<head>` and `<body>`.
2. **Forgetting `<slot />`**: the page content silently disappears. If a page renders blank, check the layout has a `<slot />`.
3. **Duplicate global CSS imports**: importing `global.css` in several layouts is fine (Astro dedupes), but importing it in components can change CSS order. Import global CSS once, in the base layout.
4. **Head tags written inside `<body>`**: if you forget the head slot and put `<title>` in the page body, it will land in the body. Use the head slot or a `<SEO>` component.
5. **Prop drilling**: if a prop goes through three components, consider `Astro.locals`, a store, or restructuring so the layout fetches its own data.
6. **Duplicate IDs**: a component used twice that hard-codes `id="menu"` produces invalid HTML. Generate ids from props or use `class` and `querySelectorAll`.
7. **Scoped styles and slots**: style slotted elements in the component that **writes** them, not the one that renders the slot. To style children from the layout, use `:global()` or `<style is:global>`.
8. **Layout props that default to a constant used in the title**: do not forget a global suffix like `| My Site`. Centralize it in the SEO component.
9. **Hydration cost in layouts**: a layout with a framework island `client:load` (like a search bar) pays for it on every page. Prefer `client:idle` or `client:visible`, or a native `<dialog>` plus a bundled script.
10. **View transitions**: if you use `<ClientRouter />`, add it once in the layout head. Scripts in a layout then behave differently on navigation (they run once, not per navigation); the client scripts note covers the lifecycle events.

Full-stack tip: keep the **data shape** for pages in `src/lib` (typed functions such as `getPosts()`, `getProduct(id)`) and let layouts and pages compose them. When the data source changes from Markdown to a headless CMS or a database, only `src/lib` changes.

Our final structure for the scratch site, for reference:

```text
src/
  layouts/
    Base.astro       # html, head, slot
    Docs.astro       # wraps Base, adds aside + main + forwarded head slot
    MdLayout.astro   # Markdown/MDX layout using frontmatter and headings
  components/
    Card.astro       # props, slots, class:list, scoped style
  pages/
    index.astro, nested.astro, partial.astro, rss.xml.ts, md-page.md, mdx-page.mdx
```

---

## Quick Cheat Sheet

| Task | Code |
|---|---|
| Layout = component with slot | `<html>...<slot />...</html>` in `src/layouts/Base.astro` |
| Use a layout | `<Base title="Home">content</Base>` |
| Typed layout props | `interface Props { title: string }` |
| Nested layout | `<Base {...Astro.props}><slot /></Base>` |
| Forward a named slot | `<slot name="head" slot="head" />` |
| Inject head tags from a page | `<link slot="head" rel="..." />` |
| Canonical URL | `new URL(Astro.url.pathname, Astro.site)` |
| JSON-LD | `<script type="application/ld+json" set:html={JSON.stringify(data)} />` |
| Sitemap | `astro add sitemap` + `site` in config, outputs `sitemap-index.xml` |
| RSS | `@astrojs/rss` in `src/pages/rss.xml.ts` |
| Markdown layout | `layout: ../layouts/MdLayout.astro` in frontmatter (pages only) |
| Layout props type for Markdown | `MarkdownLayoutProps<{ title: string }>` |
| Render a collection entry in a layout | `const { Content } = await render(entry)` |
| HTML fragment route | `export const partial = true` |
| Was a slot passed | `Astro.slots.has('x')` |
| Slot to string | `await Astro.slots.render('default')` |
| Per-request shared data | Middleware `context.locals` then `Astro.locals` |
| Package of components | Export `.astro` files, add to `vite.ssr.noExternal` if needed |

---

## Practice Questions

**1. What is a layout in Astro, technically?**

<details><summary>Answer</summary>

Just an ordinary `.astro` component that renders the shared document shell (`<html>`, `<head>`, header, footer) and a `<slot />` for the page content. Pages import and wrap themselves with it; Markdown and MDX pages select one with the `layout` frontmatter key. There is no special layout API.

</details>

**2. A page uses `<Docs title="Guide"><link slot="head" ... /></Docs>` where `Docs` wraps `Base`. The link never appears in `<head>`. What is missing in `Docs`?**

<details><summary>Answer</summary>

`Docs` must forward the named slot into `Base`: `<Base ...><slot name="head" slot="head" /> ... </Base>`. Without that line the content of `slot="head"` has nowhere to go because slots do not automatically pass through nested components. We verified that with the forwarding line the link was emitted inside `<head>`.

</details>

**3. How do you generate a correct canonical URL and why not use `Astro.url.href` directly?**

<details><summary>Answer</summary>

`new URL(Astro.url.pathname, Astro.site)`. `Astro.site` carries the public origin from the `site` config, while `Astro.url` reflects the request's host (localhost in dev, an internal host behind proxies) and includes query strings. If `site` is not configured, `Astro.site` is `undefined` and `new URL` throws `Invalid URL`, so set `site`.

</details>

**4. What does `export const partial = true` do, and when do you use it?**

<details><summary>Answer</summary>

It makes the route return only the fragment it renders: no `<!DOCTYPE html>`, no injected head content. We confirmed the output file was just `<li>partial fragment</li>`. Use it for HTMX or `fetch`-based HTML swaps, widgets loaded on demand and email fragments. Styles and scripts are not injected automatically.

</details>

**5. Which props does a Markdown layout receive, and what differs for an `.mdx` page?**

<details><summary>Answer</summary>

`frontmatter`, `headings`, `file`, `url` and `content`, plus `rawContent` and `compiledContent` for Markdown. In our test the `.mdx` page's props lacked `rawContent` and `compiledContent`. Use `MarkdownLayoutProps<{...}>` to type frontmatter.

</details>

**6. Why does the `layout` frontmatter key not help with content collection entries, and what do you do instead?**

<details><summary>Answer</summary>

`layout` is only honored for Markdown/MDX files that are **pages** in `src/pages`. Collection entries are data; you render them through a dynamic route: `getCollection` in `getStaticPaths`, `render(entry)` to get `Content`, then wrap `<Content />` in any layout component with typed props.

</details>

**7. Two layouts both render `<html>`. What is the problem and the rule to avoid it?**

<details><summary>Answer</summary>

You get nested `<html>` elements (invalid document). Only the outermost layout renders `<html>`, `<head>` and `<body>`; nested layouts wrap their markup in the outer layout component (`<Base>...</Base>`) and contribute only their own sections via slots.

</details>

**8. How can a component render a `<footer>` only when the parent supplied content, and how can it measure or transform slot content?**

<details><summary>Answer</summary>

Use `Astro.slots.has('footer')` for presence. To transform content, `await Astro.slots.render('default')` returns the rendered HTML string; you can compute reading time or filter it and output it with `<Fragment set:html={html} />`. Render once and reuse the string.

</details>

**9. A sitemap integration is installed but `sitemap-index.xml` is not generated. What do you check first?**

<details><summary>Answer</summary>

That `site` is set in `astro.config.mjs`; the sitemap integration needs it to produce absolute URLs. Then confirm the integration is listed in `integrations`, that you ran `astro build` (it is a build-time artifact, not served by `astro dev`), and look for the log line ``[@astrojs/sitemap] `sitemap-index.xml` created at `dist` ``.

</details>

**10. You need the logged-in user in the layout's nav on every on-demand page without passing props. What is the clean approach, and what is the limit for static pages?**

<details><summary>Answer</summary>

Resolve the user in middleware, store it in `context.locals`, and read `Astro.locals.user` in the layout or components. For prerendered pages middleware runs only at build time, so per-user data is not available; use an on-demand page, a server island (`server:defer`) for the nav fragment, or fetch it on the client.

</details>
