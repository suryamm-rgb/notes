# Astro Pages and Routing

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [File-Based Routing Basics](#1-file-based-routing-basics)
2. [Page File Types](#2-page-file-types)
3. [Index Routes and Nested Folders](#3-index-routes-and-nested-folders)
4. [Linking Between Pages](#4-linking-between-pages)
5. [Dynamic Routes with Square Brackets](#5-dynamic-routes-with-square-brackets)
6. [getStaticPaths in Detail](#6-getstaticpaths-in-detail)
7. [Passing Props from getStaticPaths](#7-passing-props-from-getstaticpaths)
8. [Rest Parameters](#8-rest-parameters)
9. [Dynamic Routes in On-Demand Rendering](#9-dynamic-routes-in-on-demand-rendering)
10. [Pagination with paginate](#10-pagination-with-paginate)
11. [Route Priority and Conflicts](#11-route-priority-and-conflicts)
12. [Redirects in Config](#12-redirects-in-config)
13. [Redirects and Rewrites from Code](#13-redirects-and-rewrites-from-code)
14. [404 and 500 Pages](#14-404-and-500-pages)
15. [Endpoints and JSON Routes](#15-endpoints-and-json-routes)
16. [trailingSlash, build.format and base](#16-trailingslash-buildformat-and-base)
17. [Route Introspection and Middleware Basics](#17-route-introspection-and-middleware-basics)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. File-Based Routing Basics

Every supported file inside `src/pages/` becomes a URL. There is no router config to write.

| File | URL |
|---|---|
| `src/pages/index.astro` | `/` |
| `src/pages/about.astro` | `/about` |
| `src/pages/contact/index.astro` | `/contact` |
| `src/pages/blog/first-post.md` | `/blog/first-post` |
| `src/pages/api/hello.ts` | `/api/hello` |
| `src/pages/docs/guide/setup.astro` | `/docs/guide/setup` |

The rules:

- Only files under `src/pages/` are routes. Components in `src/components/` are never reachable by URL.
- A file or folder name starting with an **underscore** is ignored: `src/pages/_helpers.ts` or `src/pages/_drafts/post.md` are not routes. This is the way to colocate helpers beside pages.
- Files other than the supported types are copied nowhere; put static files in `public/`.
- The URL is case-sensitive and uses your file name, so prefer lowercase kebab-case.

Each route is **prerendered to a file** at build time by default (`output: 'static'`), so `about.astro` becomes `dist/about/index.html`. That is why you need an adapter only if some pages are rendered on demand (see section 9).

---

## 2. Page File Types

| Extension | What it is |
|---|---|
| `.astro` | An Astro component page. Must produce a complete document or use a layout (see the layouts note) |
| `.md` | Markdown page; can use a `layout` frontmatter key to wrap it |
| `.mdx` | MDX page (needs `@astrojs/mdx`) |
| `.html` | Plain HTML, used as is (components and expressions are not supported) |
| `.ts` / `.js` | **Endpoints**: export `GET`, `POST`, etc. returning a `Response`. The extension before it (`.json.ts`) becomes part of the URL |

Markdown page with a layout (we built this in the scratch project):

```markdown
---
layout: ../layouts/MdLayout.astro
title: A page
---
Some text under the heading. (A heading line in Markdown works as usual.)
```

The layout received these props (real output of `Object.keys(Astro.props)`):

```text
file, url, content, frontmatter, headings, rawContent, compiledContent, server:root
```

and `url` was `/md-page/`, `headings` had the text of every heading and `file` was the absolute path of the source. Use the helper type `MarkdownLayoutProps<{ title: string }>` from `astro` to type the layout's props. Full coverage is in the layouts note. For anything that is not a one-off page, content collections (see the content collections note) are the better home for Markdown.

**Real-world tip:** keep pages thin. A page should fetch data and compose layout plus components; put markup details in components.

---

## 3. Index Routes and Nested Folders

`index.astro` represents the folder itself:

```text
src/pages/
├── index.astro              -> /
├── about.astro              -> /about
├── blog/
│   ├── index.astro          -> /blog
│   ├── [slug].astro         -> /blog/<slug>
│   └── page/
│       └── [page].astro     -> /blog/page/<n>
└── _components-for-pages/   -> ignored
```

`about.astro` and `about/index.astro` are the same URL; do not create both. Astro would see two routes for `/about` and keep the one with the higher priority (a warning appears, see section 11).

### What gets built

With the default `build.format: 'directory'` the files are:

```text
dist/index.html
dist/about/index.html
dist/blog/index.html
dist/blog/first-post/index.html
dist/404.html            # special: not nested
dist/api/posts.json      # endpoints with an extension keep it
```

Real build lines from the scratch project:

```text
  ├─ /404.html (+15ms)
  ├─ /about/index.html (+6ms)
  ├─ /api/posts.json (+7ms)
  ├─ /blog/page/1/index.html (+3ms)
  ├─ /blog/first-post/index.html (+3ms)
  ├─ /index.html (+8ms)
```

---

## 4. Linking Between Pages

Plain `<a>` elements are all you need. There is no `<Link>` component:

```astro
<nav>
  <a href="/">Home</a>
  <a href="/about">About</a>
  <a href={`/blog/${post.id}/`}>{post.data.title}</a>
</nav>
```

Points to remember:

- Use **root-relative** paths (`/about`), not file-relative ones (`./about`), unless you know the page depth.
- If your site uses a `base` path (for example a GitHub Pages project site at `/my-repo`), hard-coded `/about` links will **not** include it. Prefix with `import.meta.env.BASE_URL` (see section 16, we verified it).
- Highlight the current link by comparing `Astro.url.pathname` with the link target. Mind the trailing slash setting: `/about` and `/about/` are different strings.
- External links: add `rel="noopener noreferrer"` with `target="_blank"` as usual.
- For smoother navigation you can enable **prefetching** (`prefetch: true` in config) or add `<ClientRouter />` (view transitions). Both are optional extras covered in the client scripts and view transitions note.

Small helper for the active link:

```astro
---
const { href } = Astro.props;
const current = Astro.url.pathname.replace(/\/$/, '') || '/';
const isActive = current === href.replace(/\/$/, '') || (href !== '/' && current.startsWith(href));
---
<a href={href} aria-current={isActive ? 'page' : undefined}><slot /></a>
```

---

## 5. Dynamic Routes with Square Brackets

A file name in brackets is a parameter: `src/pages/blog/[slug].astro` matches `/blog/anything`. You read it from `Astro.params`.

For **prerendered** pages Astro must know every value ahead of time, so you export `getStaticPaths`:

```astro
---
// src/pages/blog/[slug].astro
export function getStaticPaths() {
  return [
    { params: { slug: 'first-post' } },
    { params: { slug: 'second-post' } },
  ];
}
const { slug } = Astro.params;
---
<h1>{slug}</h1>
```

Output: `dist/blog/first-post/index.html` and `dist/blog/second-post/index.html`.

Rules:

- The key in `params` must equal the bracket name: `[slug]` means `params: { slug }`.
- Param values are **strings** (or `undefined` for optional rest parameters). Convert numbers to strings: `{ params: { id: String(p.id) } }`.
- More than one parameter is allowed: `src/pages/[lang]/blog/[slug].astro` needs `params: { lang, slug }` for every combination.
- Parameters can be in the middle of a segment: `src/pages/posts-[year].astro` or `src/pages/[id].json.ts`.

```astro
---
// src/pages/[lang]/blog/[slug].astro
export function getStaticPaths() {
  const langs = ['en', 'es'];
  const slugs = ['a', 'b'];
  return langs.flatMap((lang) => slugs.map((slug) => ({ params: { lang, slug } })));
}
---
```

**Common mistake:** forgetting `getStaticPaths` in a prerendered dynamic page. The build fails with a `GetStaticPathsRequired` error because Astro cannot know which pages to generate. Another one: a typo like `{ params: { id } }` for `[slug]`.

---

## 6. getStaticPaths in Detail

`getStaticPaths` runs **once at build time**, in its own scope, before the page renders.

```astro
---
import type { GetStaticPaths } from 'astro';
import { getCollection } from 'astro:content';

export const getStaticPaths = (async () => {
  const posts = await getCollection('blog', ({ data }) => !data.draft);
  return posts.map((post) => ({
    params: { slug: post.id },
    props: { post },
  }));
}) satisfies GetStaticPaths;

const { post } = Astro.props;
---
```

Key behaviors:

| Fact | Detail |
|---|---|
| Runs when | Only for prerendered routes, at build (and on first request in dev) |
| May be `async` | Yes: fetch from an API, read files, query a CMS |
| Scope | Because it is hoisted, it **cannot use variables declared elsewhere in the frontmatter**. Import what you need or declare inside the function |
| Runs once per route | The result is cached across the pages it generates; do not put per-page logic in it |
| Return value | An array of `{ params, props? }` |
| Typing | Use `satisfies GetStaticPaths` (shown above) so `Astro.props` is inferred from your `props` |

Real example from the scratch build: for the three-post collection, the `/blog/[slug]` route produced exactly the non-draft posts:

```text
  ├─ /blog/first-post/index.html (+3ms)
  ├─ /blog/second-post/index.html (+18ms)
```

(`draft.md` has `draft: true` and the filter removed it, so no page was written for it.)

### Typing the props inference

```astro
---
import type { GetStaticPaths } from 'astro';

export const getStaticPaths = (() => {
  const items = [{ id: 'a', n: 1 }, { id: 'b', n: 2 }];
  return items.map((it) => ({ params: { id: it.id }, props: { n: it.n } }));
}) satisfies GetStaticPaths;

const { n } = Astro.props;   // number, inferred
const { id } = Astro.params; // string
---
```

An alternative to `satisfies` is `InferGetStaticPropsType<typeof getStaticPaths>` from `astro`.

### Data fetched in `getStaticPaths` vs in the page body

If you fetch the same big list in `getStaticPaths` and again in the page, you pay the cost many times. Fetch once and pass the data as `props`. This is why props exist.

---

## 7. Passing Props from getStaticPaths

Each path entry can carry `props`, which the page reads from `Astro.props` without a second fetch.

```astro
---
export async function getStaticPaths() {
  const res = await fetch('https://api.example.com/products');
  const products: { id: number; name: string; price: number }[] = await res.json();

  return products.map((product) => ({
    params: { id: String(product.id) },
    props: { product },            // whole object passed along
  }));
}
const { product } = Astro.props;
---
<h1>{product.name}</h1>
<p>${product.price}</p>
```

Details:

- Props are only for **prerendered** routes. In on-demand routes there is no `getStaticPaths`; you load data inside the page.
- Props are **not** serialized into the HTML, so they can contain anything (class instances, functions, large objects). They exist only in memory during the build.
- But keep them reasonably small: for a site with 10,000 pages, a 100 KB object per entry is 1 GB in memory during the build. Pass only the fields you need, or pass an id and load details with a cached helper.
- Different entries may have different props shapes, but typing is easiest when they share one.

```astro
---
// Pass the "related" data computed once
export async function getStaticPaths() {
  const posts = await getCollection('blog');
  return posts.map((post, i) => ({
    params: { slug: post.id },
    props: { post, prev: posts[i - 1], next: posts[i + 1] },
  }));
}
---
```

---

## 8. Rest Parameters

`[...path]` matches one or **more** path segments (and zero segments when you return `path: undefined`).

```astro
---
// src/pages/docs/[...path].astro
export function getStaticPaths() {
  return [
    { params: { path: undefined }, props: { n: 'root' } },  // /docs
    { params: { path: 'docs/intro' }, props: { n: 'docs' } }, // /docs/docs/intro
  ];
}
const { path } = Astro.params;
---
<p>rest: {String(path)} {Astro.props.n}</p>
```

Real output of the two pages:

```text
dist/docs/index.html            -> <!DOCTYPE html><p>rest: undefined root</p>
dist/docs/docs/intro/index.html -> <!DOCTYPE html><p>rest: docs/intro docs</p>
```

Another scratch example, `src/pages/blog/[...rest].astro` with `rest: 'x/y/z'`, produced `/blog/x/y/z/index.html` with `Astro.params.rest === 'x/y/z'` (a single string containing slashes).

Facts:

- The param is a **string with slashes**, not an array; use `path.split('/')` if you need segments.
- `undefined` is the way to generate the folder root (the page for `/docs` itself).
- A top-level `src/pages/[...slug].astro` is a **catch-all** that can also serve as a custom 404 handler in on-demand mode. It has the lowest priority among dynamic routes, so more specific files win.
- Rest routes are ideal for docs or CMS pages where the slug is a nested path.

Practical docs pattern with a content collection (IDs with slashes come from the glob loader's folder structure):

```astro
---
export async function getStaticPaths() {
  const docs = await getCollection('docs');
  return docs.map((doc) => ({
    params: { path: doc.id === 'index' ? undefined : doc.id },
    props: { doc },
  }));
}
---
```

---

## 9. Dynamic Routes in On-Demand Rendering

When a page is rendered on demand (`export const prerender = false`, or `output: 'server'`), you do **not** write `getStaticPaths`. Any matching URL is served, and you read the param and look up data at request time, returning 404 when it does not exist.

```astro
---
// src/pages/products/[id].astro
export const prerender = false;

const { id } = Astro.params;
const product = await db.product.findUnique({ where: { id } });

if (!product) {
  return new Response(null, { status: 404, statusText: 'Not found' });
}
---
<h1>{product.name}</h1>
```

Alternatively use `Astro.rewrite('/404')` to show your 404 page with the original URL kept:

```astro
---
if (!product) return Astro.rewrite('/404');
---
```

Needs an adapter. We verified an on-demand page with the Node adapter: `curl localhost:4401/ssr/` returned `<!DOCTYPE html><p>SSR ua=curl/8.7.1</p>` (the page read `Astro.request.headers.get('user-agent')`).

Mixed setup (static site, a few dynamic pages): keep `output: 'static'` and add `export const prerender = false` to individual files. The reverse (`output: 'server'` with `prerender = true` on marketing pages) also works.

Per-request values you can use in on-demand pages: `Astro.params`, `Astro.url.searchParams`, `Astro.request`, `Astro.cookies`, `Astro.locals`, `Astro.clientAddress`.

```astro
---
export const prerender = false;
const q = Astro.url.searchParams.get('q') ?? '';
const page = Number(Astro.url.searchParams.get('page') ?? 1);
---
```

**Common mistake:** reading `Astro.url.searchParams` in a prerendered page. At build time there is no query string, so it is always empty; the page never changes at runtime. Make such pages on-demand.

---

## 10. Pagination with paginate

For a list split over several pages, `getStaticPaths` receives a `paginate` function:

```astro
---
// src/pages/blog/page/[page].astro
import type { GetStaticPaths } from 'astro';
import { getCollection } from 'astro:content';

export const getStaticPaths = (async ({ paginate }) => {
  const posts = await getCollection('blog');
  return paginate(posts, { pageSize: 2 });
}) satisfies GetStaticPaths;

const { page } = Astro.props;
---
<p>page {page.currentPage} of {page.lastPage}</p>
<ul>{page.data.map((p) => <li>{p.id}</li>)}</ul>
{page.url.prev && <a href={page.url.prev}>Previous</a>}
{page.url.next && <a href={page.url.next}>Next</a>}
```

The file name determines the param: `[page]` gives `/blog/page/1`, `/blog/page/2` and so on. Real output for three posts with `pageSize: 2`:

```text
dist/blog/page/1/index.html:
<p>page 1 of 2; 0-1 of 3; prev= next=/blog/page/2/</p><ul><li>draft</li><li>first-post</li></ul>
```

The `page` prop:

| Property | Meaning |
|---|---|
| `page.data` | Items on this page |
| `page.start`, `page.end` | **Zero-based** index of the first and last item (we saw `0-1`) |
| `page.size` | Items per page |
| `page.total` | Total items |
| `page.currentPage`, `page.lastPage` | 1-based page numbers |
| `page.url.current`, `.prev`, `.next`, `.first`, `.last` | URLs, `undefined` when not applicable |

Notes:

- `paginate(data, { pageSize, params, props })`; default page size is 10. `params` and `props` let you add extra values for each page.
- **Page 1 is `/blog/page/1`, not `/blog`.** To serve page 1 at `/blog`, name the file `src/pages/blog/[...page].astro` (rest parameter; Astro generates `/blog` for page 1 and `/blog/2`, `/blog/3` for the rest).
- Notice that `draft.md` appeared in page 1 above: pagination used the unfiltered collection. **Filter before paginating** (`getCollection('blog', (p) => !p.data.draft)`), then sort, then paginate.
- **Nested pagination** for grouped lists (for example per tag) is done by calling `paginate` inside a `flatMap` and adding the tag to `params`:

```astro
---
// src/pages/tags/[tag]/[page].astro
export async function getStaticPaths({ paginate }) {
  const posts = await getCollection('blog');
  const tags = [...new Set(posts.flatMap((p) => p.data.tags))];
  return tags.flatMap((tag) => {
    const tagged = posts.filter((p) => p.data.tags.includes(tag));
    return paginate(tagged, { params: { tag }, pageSize: 5 });
  });
}
---
```

- Pagination is a build-time feature. For huge or frequently changing lists, use an on-demand page with `?page=2` and database `LIMIT/OFFSET` (or cursor) queries.

---

## 11. Route Priority and Conflicts

When several routes can match one URL, Astro picks by these rules (from the documentation, confirmed by our build):

1. **Reserved routes** (internal Astro routes) first.
2. **More path segments** beat fewer (`/blog/tags/[tag]` beats `/blog/[...rest]`).
3. **Static routes** beat dynamic ones (`/blog/new` beats `/blog/[slug]`).
4. **Named parameters** (`[slug]`) beat **rest parameters** (`[...rest]`).
5. **Prerendered** beats on-demand when they collide.
6. **Endpoints** beat pages.
7. **File-based routes** beat **config redirects**.
8. Remaining ties are resolved alphabetically.

Our experiment had `blog/new.astro`, `blog/[slug].astro` (with `new` and `a`) and `blog/[...rest].astro` (with `x/y/z` and `a`). Astro warned:

```text
[WARN] [build] Could not render `/blog/new` from route `/blog/[slug]` as it conflicts with higher priority route `/blog/new`.
[WARN] [build] Could not render `/blog/a` from route `/blog/[...rest]` as it conflicts with higher priority route `/blog/[slug]`.
```

and the files contained:

```text
dist/blog/new/index.html     -> static new post url=/docs/blog/new
dist/blog/a/index.html       -> dynamic a url=/docs/blog/a routePattern=/blog/[slug]
dist/blog/x/y/z/index.html   -> rest x/y/z
```

The `prerenderConflictBehavior` option controls what happens in this case (`'warn'` is the default; `'error'` fails the build; `'ignore'` stays silent). In CI, `'error'` catches accidental duplicates early.

```js
export default defineConfig({ prerenderConflictBehavior: 'error' });
```

Tip: `Astro.routePattern` (value `/blog/[slug]` above) is handy for debugging which file handled a request.

---

## 12. Redirects in Config

For permanent moves, define redirects in `astro.config.mjs`. No page file is needed.

```js
export default defineConfig({
  redirects: {
    '/old': '/new',                                    // default status 301
    '/moved': { status: 302, destination: '/new' },   // explicit status
    '/blog/[...slug]': '/articles/[...slug]',          // dynamic: all params must appear in the destination
    '/external': 'https://example.com/',               // external URL
  },
});
```

Behavior by output type:

| Rendering | What you get |
|---|---|
| Static build | An HTML file with `<meta http-equiv="refresh">`, a `noindex` robots tag and a canonical link |
| On-demand with an adapter | A real HTTP redirect (301 by default for GET, 308 for other methods) |

Real output from our static build for `'/old': '/new'`:

```html
<!doctype html><title>Redirecting to: /new</title>
<meta http-equiv="refresh" content="0;url=/new"><meta name="robots" content="noindex">
<link rel="canonical" href="https://example.com/new"><body>
<a href="/new">Redirecting from <code>/docs/old</code> to <code>/new</code></a></body>
```

Things we found out by running it:

1. **Dynamic destinations must match an existing route pattern exactly.** `'/news/[slug]': '/blog/[slug]/'` (with a trailing slash) failed the build:

```text
[InvalidRedirectDestination] The redirect from "/news/[slug]" to "/blog/[slug]/" is invalid.
The destination "/blog/[slug]/" does not match any existing route in your project.
  Hint: The destination of a dynamic redirect must include all dynamic parameters from the source route.
```

   Writing `'/blog/[slug]'` (no trailing slash, same pattern as the file `blog/[slug].astro`) worked. A rest redirect (`'/legacy/[...rest]': '/blog/[...rest]'`) also worked, and the names must match the destination route's parameter names (using `[...slug]` against a route called `[...rest]` failed).
2. **Static dynamic redirects are generated from the destination route's `getStaticPaths`.** With the posts `first-post` and `second-post` we got `/news/first-post/index.html` and `/news/second-post/index.html`, each a redirect page.
3. **`base` is not added to the destination.** With `base: '/docs'`, the `/docs/old` redirect page pointed to `/new`, not `/docs/new`. If your site lives under a base, write the full destination yourself (`'/old': '/docs/new'`).
4. File-based routes beat redirects: a redirect for a URL that also has a page file is ignored.
5. Static hosts such as Netlify, Vercel and Cloudflare Pages support real redirect files; adapters write them for on-demand setups. For purely static sites the meta-refresh page works everywhere but is slightly slower and weaker for SEO than a server 301. If you need real 301s on a static host, put them in the host's own redirect file (`_redirects`, `vercel.json`).

---

## 13. Redirects and Rewrites from Code

### `Astro.redirect()`

```astro
---
// src/pages/legacy.astro
return Astro.redirect('/about/', 301);   // status is optional; default 302
---
```

Allowed statuses: 301, 302, 303, 307, 308, 300 and 304. In a static build the result is the same meta-refresh page as above (we saw it for `legacy`); in on-demand rendering it is a real redirect.

A common server use:

```astro
---
export const prerender = false;
const session = Astro.cookies.get('session')?.value;
if (!session) return Astro.redirect(`/login?next=${encodeURIComponent(Astro.url.pathname)}`);
---
```

Endpoints and middleware use the context's own `redirect`:

```ts
export const POST: APIRoute = async ({ request, redirect }) => {
  const form = await request.formData();
  // ... save ...
  return redirect('/thanks', 303);   // 303: browser re-requests with GET after a POST
};
```

Use 303 after a form POST so a refresh does not resubmit the form.

### `Astro.rewrite()`

A rewrite renders **another route's content** while keeping the browser URL.

```astro
---
export const prerender = false;
const post = await getPost(Astro.params.slug);
if (!post) return Astro.rewrite('/404');
---
```

| | redirect | rewrite |
|---|---|---|
| Browser URL changes | Yes | No |
| Extra round trip | Yes | No |
| Status | 3xx | The status of the target (a rewrite to `/404` yields 404) |
| Typical use | Moved pages, login redirect | Fallback pages, A/B variants, auth-gated content |

`rewrite` also accepts a `URL` or a `Request` and is available in middleware (`context.rewrite`).

---

## 14. 404 and 500 Pages

Create these files in `src/pages/`:

```astro
---
// src/pages/404.astro
import Base from '../layouts/Base.astro';
---
<Base title="Not found"><h1>404</h1><p>That page does not exist.</p></Base>
```

- **`404.astro`** is served for unknown URLs. In a static build it is written as `dist/404.html` (not `dist/404/index.html`), which is the filename static hosts look for. We saw `/404.html (+15ms)` in the build log even with `trailingSlash: 'always'`.
- **`500.astro`** is used when an on-demand page throws. In a static build it is simply emitted as `500.html` (we saw `/500.html`). On a server the adapter renders it with a 500 status. In the 500 page you can read the error via the `error` prop:

```astro
---
interface Props { error: unknown }
const { error } = Astro.props;
---
<h1>Something went wrong</h1>
{import.meta.env.DEV && <pre>{String(error)}</pre>}
```

  Never print the error in production.
- In `astro dev`, an unknown route renders the 404 page (our dev check returned status 404 for `/nope/`).
- Per-section 404 pages are possible with rewrites: `return Astro.rewrite('/404')`, or a rest route plus your own logic.
- Return a 404 from on-demand pages with `new Response(null, { status: 404 })` or `Astro.response.status = 404`.

**Hosting tip:** Netlify, Cloudflare Pages and Vercel pick up `404.html` automatically. For GitHub Pages it must live at the site root. A Node adapter serves it itself.

---

## 15. Endpoints and JSON Routes

A `.ts` file in `src/pages` that exports HTTP method functions is an **endpoint**. It runs on the server only.

```ts
// src/pages/api/posts.json.ts  ->  /api/posts.json
import type { APIRoute } from 'astro';
import { getCollection } from 'astro:content';

export const GET: APIRoute = async ({ site }) => {
  const posts = await getCollection('blog');
  return Response.json(
    posts.map((p) => ({ id: p.id, url: new URL(`/blog/${p.id}/`, site) })),
  );
};
```

Real output of the prerendered file `dist/api/posts.json`:

```json
[{"id":"draft","url":"https://example.com/blog/draft/"},{"id":"first-post","url":"https://example.com/blog/first-post/"},{"id":"second-post","url":"https://example.com/blog/second-post/"}]
```

Rules:

| Fact | Detail |
|---|---|
| Static by default | A `GET` endpoint is **executed at build time** and the response body is written to a file. Great for `rss.xml`, `sitemap`, `search-index.json`, `robots.txt` |
| File name | `posts.json.ts` becomes `/api/posts.json`; `posts.ts` would be `/api/posts` (a file without extension) |
| Methods | `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`, `HEAD`, and `ALL` as a fallback |
| On-demand | With `export const prerender = false` (and an adapter) the endpoint runs on each request and can handle `POST` and read the body |
| Context | `{ params, request, url, site, cookies, redirect, rewrite, locals, props, clientAddress, generator, preferredLocale, currentLocale, routePattern }` |
| Dynamic | `[id].json.ts` plus `getStaticPaths` (static) or no `getStaticPaths` (on demand) |

Dynamic static endpoint (verified):

```ts
// src/pages/api/[id].json.ts
import type { APIRoute, GetStaticPaths } from 'astro';

export const getStaticPaths = (() => [{ params: { id: '1' } }, { params: { id: '2' } }]) satisfies GetStaticPaths;

export const GET: APIRoute = ({ params }) => Response.json({ id: params.id });
```

It generated `dist/api/1.json` containing `{"id":"1"}`.

On-demand POST endpoint:

```ts
// src/pages/api/subscribe.ts
import type { APIRoute } from 'astro';
export const prerender = false;

export const POST: APIRoute = async ({ request, cookies }) => {
  if (request.headers.get('content-type')?.includes('application/json')) {
    const body = await request.json();
    if (!body.email) {
      return Response.json({ error: 'email required' }, { status: 400 });
    }
    // save to DB ...
    cookies.set('subscribed', '1', { httpOnly: true, path: '/' });
    return Response.json({ ok: true }, { status: 201 });
  }
  return new Response(null, { status: 400 });
};
```

Related: for form submissions with validation and typed client calls, **Astro Actions** (`src/actions/index.ts`, see the actions note if present in your set) are the modern high-level API; plain endpoints remain best for webhooks, RSS and public JSON.

Security: an on-demand endpoint accepting form posts is protected by the origin check (`security.checkOrigin`, on by default) which rejects cross-site `POST` requests with form content types.

**Common mistake:** expecting a `POST` handler to work in a static build. Without `prerender = false` and an adapter the handler is never reachable.

---

## 16. trailingSlash, build.format and base

### `trailingSlash`

```js
export default defineConfig({ trailingSlash: 'always' }); // 'always' | 'never' | 'ignore' (default)
```

| Value | Dev server behavior |
|---|---|
| `'ignore'` | Both `/about` and `/about/` work |
| `'always'` | `/about` gets a 404/redirect; only `/about/` works |
| `'never'` | `/about/` is not matched; only `/about` works |

For static sites, whether a URL with or without a slash works in production depends on **your host**, not Astro. Align `trailingSlash` with the host's behavior so dev and production agree. With `build.format: 'directory'` (default, files like `about/index.html`) set `trailingSlash: 'always'`; with `'file'` (`about.html`) use `'never'`.

### `build.format`

| Value | `src/pages/about.astro` builds to | `Astro.url.pathname` during build |
|---|---|---|
| `'directory'` (default) | `about/index.html` | `/about/` |
| `'file'` | `about.html` | `/about.html` |
| `'preserve'` | `about.html` (and `about/index.astro` builds to `about/index.html`) | matches the generated file |

This is why comparing `Astro.url.pathname` to a hard-coded string can differ between `dev` and `build` if you do not set `trailingSlash`.

### `base`

For a site hosted under a sub-path (`https://user.github.io/my-repo/`):

```js
export default defineConfig({
  site: 'https://user.github.io',
  base: '/my-repo',
});
```

What we observed with `base: '/docs'` and `trailingSlash: 'never'`:

```text
import.meta.env.BASE_URL      -> /docs
Astro.url.pathname (about)    -> /docs/blog/new   (includes the base)
hard-coded <a href="/docs/blog/a"> -> unchanged: Astro does not rewrite your hrefs
config redirect destination "/new"  -> emitted as "/new", not "/docs/new"
```

Rules for working with `base`:

- In dev, pages are available only under the base path.
- Prefix hrefs yourself. With `trailingSlash: 'never'`, `BASE_URL` has no trailing slash, so write `` `${import.meta.env.BASE_URL}/about` ``. With `'always'` or `'ignore'` it may end with a slash depending on your base config, so normalize in a small helper:

```ts
// src/utils/url.ts
export const url = (path: string) =>
  `${import.meta.env.BASE_URL.replace(/\/$/, '')}/${path.replace(/^\//, '')}`;
```

- Assets in `public/` are also served under the base: reference them as `${import.meta.env.BASE_URL}/logo.png`.
- Imported assets (`import logo from '../assets/logo.png'`) get the base automatically.
- `site` is only the origin plus optional path used for absolute URLs (sitemap, canonical, RSS); `base` is the path prefix Astro generates under.

---

## 17. Route Introspection and Middleware Basics

Some helpers that make routing predictable in real projects:

**`Astro.params` vs `Astro.url`**: params give you the parsed dynamic values; `Astro.url` is the full `URL`. Use `Astro.url.pathname` for active links and `Astro.url.searchParams` for query strings in on-demand pages.

**`Astro.routePattern`** returns the route's file-based pattern, for example `/blog/[slug]`; use it for analytics labels or logging.

**Middleware** (`src/middleware.ts`) runs before every on-demand page or endpoint (and at build time for prerendered pages) and can redirect, rewrite, set `context.locals`, or modify the `Response`:

```ts
// src/middleware.ts
import { defineMiddleware, sequence } from 'astro:middleware';

const auth = defineMiddleware(async (context, next) => {
  if (context.url.pathname.startsWith('/dashboard') && !context.cookies.has('session')) {
    return context.redirect('/login');
  }
  context.locals.requestedAt = Date.now();
  return next();
});

const headers = defineMiddleware(async (_context, next) => {
  const response = await next();
  response.headers.set('X-Frame-Options', 'DENY');
  return response;
});

export const onRequest = sequence(auth, headers);
```

Type the `locals`:

```ts
// src/env.d.ts
declare namespace App {
  interface Locals { requestedAt: number; }
}
```

Important caveats: middleware in a purely static build runs only **at build time** per page (so it cannot protect anything at runtime); real auth needs on-demand rendering. Also `Astro.request.headers` is not meaningful for prerendered pages.

**Dev vs prod routing differences** to keep in mind: the dev server serves pages on demand and may tolerate things (like trailing slash variations or non-existent `getStaticPaths` values) that the static host will not. Always run `astro build && astro preview` before deploying.

**Testing routes quickly**: after `astro build`, run `find dist -type f | sort` to see exactly which URLs exist. It is the fastest way to catch a missing `getStaticPaths` entry.

---

## Quick Cheat Sheet

| Goal | How |
|---|---|
| Static page | `src/pages/about.astro` -> `/about` |
| Folder index | `src/pages/blog/index.astro` -> `/blog` |
| Ignore a file | Prefix with `_` |
| Dynamic param | `[slug].astro` + `getStaticPaths` returning `{ params: { slug } }` |
| Pass data to the page | `props` in each `getStaticPaths` entry -> `Astro.props` |
| Rest route | `[...path].astro`, `params: { path: undefined }` for the root |
| Pagination | `paginate(items, { pageSize })`, file `[page].astro`, `page.data`, `page.url.next` |
| Page 1 at the folder root | `[...page].astro` |
| Redirect in config | `redirects: { '/old': '/new', '/x': { status: 302, destination: '/y' } }` |
| Dynamic redirect | `'/a/[slug]': '/b/[slug]'` (destination must match an existing route pattern) |
| Redirect in code | `return Astro.redirect('/to', 301)` |
| Keep URL, show other page | `return Astro.rewrite('/404')` |
| Custom errors | `src/pages/404.astro`, `src/pages/500.astro` |
| JSON endpoint | `src/pages/api/x.json.ts` exporting `GET: APIRoute` |
| On-demand page or endpoint | `export const prerender = false` + adapter |
| Trailing slash | `trailingSlash: 'always' / 'never' / 'ignore'` |
| Sub-path hosting | `base: '/repo'`, prefix hrefs with `import.meta.env.BASE_URL` |
| Fail on duplicate URLs | `prerenderConflictBehavior: 'error'` |
| Priority | static > named param > rest; more segments first; endpoints > pages > redirects |

---

## Practice Questions

**1. Which files in `src/pages/` are ignored by the router?**

<details><summary>Answer</summary>

Files and folders whose name starts with an underscore (`_utils.ts`, `_drafts/`) are never routes. Unsupported extensions are not routes either. Components in other folders are not reachable by URL at all.

</details>

**2. A prerendered `src/pages/products/[id].astro` fails the build. What is missing and how should the params be shaped?**

<details><summary>Answer</summary>

A `getStaticPaths` export returning an array of `{ params: { id: '...' }, props?: {...} }`. Astro must know every value at build time. The key must match the bracket name and values should be strings (`String(product.id)`). Alternatively make the page on demand with `export const prerender = false` and look up `Astro.params.id` at request time.

</details>

**3. Why can `getStaticPaths` not read a `const` declared earlier in the same frontmatter?**

<details><summary>Answer</summary>

`getStaticPaths` is hoisted and executed once on its own, outside the normal render scope, so variables declared elsewhere in the frontmatter are not available. Import what it needs or declare values inside the function.

</details>

**4. In the pagination example, page 1 of three posts with `pageSize: 2` printed `0-1 of 3`. What do `start` and `end` mean and why did a draft post show up?**

<details><summary>Answer</summary>

`page.start` and `page.end` are zero-based indexes of the first and last item on the page (items at index 0 and 1). The draft appeared because `paginate` was fed the unfiltered `getCollection('blog')`; filter drafts (and sort) first, then call `paginate`.

</details>

**5. How do you make `/blog` show page 1 of a paginated list instead of `/blog/page/1`?**

<details><summary>Answer</summary>

Use a rest parameter file name `src/pages/blog/[...page].astro`. Astro generates `/blog` for page 1 and `/blog/2`, `/blog/3` and so on for the other pages, instead of requiring a separate `index.astro`.

</details>

**6. Routes `blog/new.astro`, `blog/[slug].astro` and `blog/[...rest].astro` all can match `/blog/new`. Which one wins, and how do you find out about conflicts?**

<details><summary>Answer</summary>

The static route `blog/new.astro` wins, then the named parameter route, then the rest route. The build prints warnings such as ``Could not render `/blog/new` from route `/blog/[slug]` as it conflicts with higher priority route `/blog/new` ``. Set `prerenderConflictBehavior: 'error'` to fail the build on conflicts.

</details>

**7. Your redirect `'/news/[slug]': '/blog/[slug]/'` makes the build fail with `InvalidRedirectDestination`. What is wrong?**

<details><summary>Answer</summary>

For dynamic redirects the destination must match an existing route pattern and include all of the source's parameters. `/blog/[slug]/` (with a trailing slash) does not match the pattern of `src/pages/blog/[slug].astro`, which is `/blog/[slug]`. Writing `'/news/[slug]': '/blog/[slug]'` fixes it (and rest parameters need identical names, for example `[...rest]` on both sides).

</details>

**8. What does a config redirect become in a static build, and what does it become with an adapter and on-demand rendering?**

<details><summary>Answer</summary>

In a static build it becomes an HTML file with `<meta http-equiv="refresh">`, `noindex` and a canonical link to the destination. With an adapter it is a real HTTP redirect response (301 by default, 308 for non-GET methods). If you need genuine 301s on a purely static host, use the host's redirect rules. Also remember that `base` is not automatically added to redirect destinations.

</details>

**9. What is the difference between `Astro.redirect('/x')` and `Astro.rewrite('/x')`?**

<details><summary>Answer</summary>

`redirect` sends a 3xx response so the browser navigates to `/x` and the URL changes; `rewrite` renders the content of `/x` for the current request without changing the URL and without an extra round trip, using the target's status (rewriting to `/404` yields a 404). Use redirects for moved content and login flows, rewrites for fallbacks such as "post not found".

</details>

**10. Your site is deployed to `https://user.github.io/my-repo/`. What must you configure, and what still needs manual work?**

<details><summary>Answer</summary>

Set `site: 'https://user.github.io'` and `base: '/my-repo'`. Astro then serves and builds pages under the base and includes it in `Astro.url`, imported assets and generated asset paths. You still have to prefix hand-written `href` values (and `public/` asset URLs) with `import.meta.env.BASE_URL` yourself, and write base-prefixed destinations in config `redirects`.

</details>
