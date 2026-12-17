# Astro Content Collections, Markdown and MDX

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Content Collections](#1-why-content-collections)
2. [Markdown Basics in Astro](#2-markdown-basics-in-astro)
3. [The Content Layer and content.config.ts](#3-the-content-layer-and-contentconfigts)
4. [The glob Loader](#4-the-glob-loader)
5. [The file Loader](#5-the-file-loader)
6. [Zod Schemas](#6-zod-schemas)
7. [Images in Frontmatter with image](#7-images-in-frontmatter-with-image)
8. [References Between Collections](#8-references-between-collections)
9. [Querying: getCollection, getEntry and getEntries](#9-querying-getcollection-getentry-and-getentries)
10. [Filtering and Sorting](#10-filtering-and-sorting)
11. [Rendering Entries with render](#11-rendering-entries-with-render)
12. [Dynamic Routes for Entries](#12-dynamic-routes-for-entries)
13. [Schema Validation Errors](#13-schema-validation-errors)
14. [MDX Features](#14-mdx-features)
15. [Markdown Processors: Satteri and unified](#15-markdown-processors-satteri-and-unified)
16. [Remark and Rehype Plugins](#16-remark-and-rehype-plugins)
17. [Syntax Highlighting with Shiki](#17-syntax-highlighting-with-shiki)
18. [Custom Loaders](#18-custom-loaders)
19. [Live Collections](#19-live-collections)
20. [Types, Performance and Migration Notes](#20-types-performance-and-migration-notes)
21. [Quick Cheat Sheet](#quick-cheat-sheet)
22. [Practice Questions](#practice-questions)

---

## 1. Why Content Collections

Content collections are Astro's type-safe way to organize and query **sets of similar content**: blog posts, docs pages, authors, products, FAQs. You define a **schema** for the frontmatter or data, and Astro validates every entry at build time and gives you TypeScript types for free.

Benefits:

- Frontmatter mistakes fail the build with a clear message instead of rendering `undefined` in production.
- Autocomplete and checking on `entry.data.title`.
- One query API for Markdown, MDX, JSON, YAML, CSV, a CMS or a database.
- Content is cached in a **data store** so rebuilds are fast.

Version note: this is the **Content Layer API**, introduced in Astro 5 and the only supported model in 7.5.2 (the pre-5 folder-based "legacy" behavior is available only through `legacy.collectionsBackwardsCompat: true`). Live collections (section 19) are stable in the installed version.

---

## 2. Markdown Basics in Astro

Before collections, know that Astro supports Markdown natively.

```markdown
---
title: Hello
tags: [astro, intro]
---
This is **Markdown** with `inline code`, a [link](/about) and a list:

- one
- two
```

Built-in features (default pipeline):

- GitHub Flavored Markdown: tables, task lists, strikethrough, footnotes, autolinks.
- Smart punctuation (typographic quotes and dashes).
- Heading ids generated automatically (we saw `<h1 id="hello">Hello</h1>`).
- Syntax highlighting with Shiki for fenced code.
- Frontmatter in YAML.
- Images with relative paths are optimized when inside `src/`.

Rendering of a fenced block in our build (a table and a code fence):

```html
<table><thead><tr><th>a</th><th>b</th></tr></thead><tbody><tr><td>1</td><td>2</td></tr></tbody></table>
<pre class="astro-code github-dark" style="background-color:#24292e;color:#e1e4e8; overflow-x: auto;" tabindex="0" data-language="ts">...
```

A `.md` file placed directly in `src/pages/` becomes a page (with an optional `layout`), described in the layouts note. For anything with more than a handful of files, use a collection.

---

## 3. The Content Layer and content.config.ts

Create `src/content.config.ts` (exact name and location, Astro 5+). It exports a `collections` object.

```ts
// src/content.config.ts
import { defineCollection, reference } from 'astro:content';
import { glob, file } from 'astro/loaders';
import { z } from 'astro/zod';

const blog = defineCollection({
  loader: glob({ pattern: '**/*.{md,mdx}', base: './src/content/blog' }),
  schema: z.object({
    title: z.string(),
    pubDate: z.coerce.date(),
    draft: z.boolean().default(false),
  }),
});

export const collections = { blog };
```

Key ideas:

| Concept | Meaning |
|---|---|
| Collection | A named set of entries (`blog`) |
| Loader | Where entries come from: `glob()`, `file()`, or a custom loader object |
| Schema | A Zod schema validating each entry's `data` |
| Entry | `{ id, data, body?, rendered?, filePath?, digest?, collection, ... }` |
| Data store | A generated cache under `.astro/` (the build log shows `Syncing content` and `Synced content`) |

Rules and notes:

- The content files can live **anywhere**: the `base` of the loader decides. `src/content/` is only a convention.
- Import `z` from **`astro/zod`** (Zod 4). The `z` export from `astro:content` still exists but is marked `TODO: remove in Astro 8` in the installed source.
- `defineCollection`, `reference` and the query functions come from `astro:content`; `glob` and `file` come from `astro/loaders`.
- The config is evaluated when you run `astro dev`, `build` or `sync`. A change triggers `[content] Content config changed` followed by `Clearing content store` and a full re-sync (seen in our logs).
- Types for `astro:content` are generated into `.astro/` and included through `tsconfig.json`; run `npx astro sync` if the editor does not know your collections.
- `astro dev --force`, `astro build --force` or `astro sync --force` clear the cache.

---

## 4. The glob Loader

`glob()` loads many files (Markdown, MDX, Markdoc, JSON, YAML, TOML) matching a pattern.

```ts
const blog = defineCollection({
  loader: glob({ pattern: '**/*.{md,mdx}', base: './src/content/blog' }),
  schema: z.object({ /* ... */ }),
});
```

Options from the installed type definitions:

| Option | Meaning |
|---|---|
| `pattern` | Glob string or array (`**/*.md`, `['*.md', '!_*.md']`) relative to `base` |
| `base` | Directory (relative to the project root) or `file:` URL, default `.` |
| `generateId` | `({ entry, base, data }) => string` to customise the id |
| `retainBody` | Keep the raw Markdown in `entry.body` (default `true`) |
| `deferRender` | Do not render during sync; render when a page calls `render()` (saves memory for huge collections) |

### How ids are generated

By default the id is a slug of the path relative to `base`, without extension: `first-post.md` gives `first-post`, and `guide/setup.md` gives `guide/setup`. A `slug` field in frontmatter overrides it. You can also generate ids yourself. In our scratch project:

```ts
const docs = defineCollection({
  loader: glob({
    pattern: '**/*.md',
    base: './src/content/docs',
    generateId: ({ entry }) => entry.replace(/\.md$/, '').toLowerCase(),
  }),
  schema: z.object({ title: z.string() }),
});
```

A file `Guide/Setup.md` gave the id `guide/setup` (verified with `getCollection('docs')`).

### Excluding files

Use negation patterns, for example `pattern: ['**/*.md', '!**/_*.md']`. Files that match but are not supported types produce `[WARN] [glob-loader] No entry type found for second-post.mdx` (we saw this when the MDX integration was missing from a config). Add `@astrojs/mdx` for `.mdx` and `@astrojs/markdoc` for `.mdoc`.

### Entry shape

Real keys printed for a blog entry:

```text
id, data, body, filePath, assetImports, imageImports, digest, rendered, collection
```

`filePath` was `src/content/blog/first-post.md`; `digest` is a content hash the store uses to skip unchanged entries; `rendered` holds `{ html, metadata }` (pre-rendered HTML for Markdown).

---

## 5. The file Loader

`file()` loads many entries from **one** file: JSON, YAML, TOML or anything with a parser.

```ts
const authors = defineCollection({
  loader: file('src/data/authors.json'),
  schema: z.object({ name: z.string(), twitter: z.url().optional() }),
});
```

```json
[
  { "id": "ada", "name": "Ada Lovelace", "twitter": "https://x.com/ada" },
  { "id": "linus", "name": "Linus T" }
]
```

Accepted shapes: an **array of objects each with a unique `id`**, or an **object whose keys are the ids**:

```json
{
  "ada": { "name": "Ada Lovelace" },
  "linus": { "name": "Linus T" }
}
```

For other formats provide a `parser` returning one of those shapes. We loaded a CSV:

```ts
const csv = defineCollection({
  loader: file('src/data/colors.csv', {
    parser: (text) =>
      text.trim().split('\n').slice(1).map((line) => {
        const [id, hex] = line.split(',');
        return { id, hex };
      }),
  }),
  schema: z.object({ id: z.string(), hex: z.string() }),
});
```

Result of `getCollection('csv')`: `[{ id: 'blue', hex: '#00f' }, { id: 'red', hex: '#f00' }]`. **Note the order: `blue` came before `red` although `red` was first in the file.** Do not rely on the order of `getCollection` results; always sort explicitly.

---

## 6. Zod Schemas

Schemas use Zod (version 4 in the installed `astro/zod`). Common building blocks:

```ts
import { z } from 'astro/zod';

const schema = z.object({
  title: z.string().max(60),
  description: z.string().optional(),
  pubDate: z.coerce.date(),                     // accepts a date string or Date
  updatedDate: z.coerce.date().optional(),
  draft: z.boolean().default(false),
  tags: z.array(z.string()).default([]),
  category: z.enum(['news', 'guide', 'release']),
  rating: z.number().int().min(1).max(5).optional(),
  website: z.url().optional(),                  // Zod 4 style top-level format
  email: z.email().optional(),
  seo: z.object({ noindex: z.boolean().default(false), image: z.string().optional() }).default({ noindex: false }),
});
```

Points to know:

- Frontmatter dates come from YAML as strings or Dates; **`z.coerce.date()`** normalizes both to `Date`.
- `.default()` fills missing values; `.optional()` allows `undefined`.
- The schema can be a function receiving helpers, for example `({ image }) => z.object({...})` (section 7).
- `.transform()` can reshape data, such as turning a string into a slug or computing a field:

```ts
schema: z.object({ title: z.string() }).transform((d) => ({ ...d, slug: d.title.toLowerCase().replace(/\s+/g, '-') }))
```

- Use `z.union`/`z.discriminatedUnion` for entries that come in variants (a `type: 'video' | 'article'` field).
- In a **loader with its own schema**, you do not need one in the collection (custom loaders can supply `schema`, section 18).
- Zod 4 differences from Zod 3 you may notice in older tutorials: `z.string().url()` still works but top-level `z.url()` and `z.email()` are preferred; error messages differ; `.strict()` and `.passthrough()` are replaced by `z.strictObject()` and `z.looseObject()`.

TypeScript types come from the schema. Use `CollectionEntry`:

```ts
import type { CollectionEntry } from 'astro:content';

type Post = CollectionEntry<'blog'>;
function readingTime(post: Post) { /* post.data.title is string */ }
```

---

## 7. Images in Frontmatter with `image()`

Pass a function to `schema` to get the `image()` helper. Images referenced in frontmatter are resolved relative to the file and turned into imported assets (`ImageMetadata`), which `<Image />` can optimize.

```ts
const blog = defineCollection({
  loader: glob({ pattern: '**/*.md', base: './src/content/blog' }),
  schema: ({ image }) =>
    z.object({
      title: z.string(),
      cover: image(),                                   // required local image
      coverAlt: z.string(),
      thumb: image().optional(),
    }),
});
```

```markdown
---
title: First post
cover: ./assets/cover.png
coverAlt: A red banner
---
```

Use it:

```astro
---
import { Image } from 'astro:assets';
const { post } = Astro.props;
---
<Image src={post.data.cover} alt={post.data.coverAlt} width={800} />
```

Real result in our test: `first?.data.cover` was the object

```json
{ "src": "/_astro/cover.BkYinZUm.png", "width": 400, "height": 200, "format": "png" }
```

and `<Image src={cover} width={50}>` produced `<img src="/_astro/cover.BkYinZUm_1iwYrv.webp" ... loading="lazy" decoding="async" width="50" height="25">` (the height was computed from the aspect ratio).

Validation extras: `image().refine((img) => img.width >= 1080, { message: 'Cover must be at least 1080px wide' })`.

Rules:

- The path must exist; relative to the Markdown file (`./assets/cover.png`) or via an alias (`~/assets/cover.png` if you configure one).
- Remote URLs are not handled by `image()`; use `z.string().url()` plus `<Image src={url} inferSize />` and allow the domain in the `image.domains`/`image.remotePatterns` config.
- Inside the Markdown **body**, `![alt](./assets/cover.png)` is also optimized automatically.

---

## 8. References Between Collections

`reference('collection')` links entries. In frontmatter you write an id; in code you get `{ collection, id }` and resolve it with `getEntry`/`getEntries`.

```ts
import { reference } from 'astro:content';

const blog = defineCollection({
  loader: glob({ pattern: '**/*.{md,mdx}', base: './src/content/blog' }),
  schema: z.object({
    title: z.string(),
    author: reference('authors'),                       // one
    related: z.array(reference('blog')).default([]),    // many, can reference the same collection
  }),
});
```

```markdown
---
title: First post
author: ada
related: [second-post]
---
```

```astro
---
import { getEntry, getEntries } from 'astro:content';
const author = await getEntry(post.data.author);          // { id: 'ada', data: { name, twitter }, ... }
const related = await getEntries(post.data.related);      // array of full entries
---
<p>By {author?.data.name}</p>
<ul>{related.map((r) => <li><a href={`/blog/${r.id}/`}>{r.data.title}</a></li>)}</ul>
```

Our rendered page: `<p>By Ada Lovelace</p>` and `<ul><li>second-post</li></ul>`.

Important behaviors:

- References are validated during sync. A reference to an id that does not exist logs an error such as:

```text
[ERROR] [content] Invalid content reference: entry "first-post" in collection "blog" (field: related[0])
references "second-post" in collection "blog", but that entry does not exist.
```

  (We produced it by building with a config that could not load `.mdx` files, so `second-post.mdx` was missing from the store.) Afterwards `getEntries` returned `undefined` items and the page crashed with `Cannot read properties of undefined (reading 'id')`. Filter with `.filter(Boolean)` if references may dangle.
- `reference()` validates the collection **name** only when types are generated; a typo is reported at build time.
- Entries from references carry the **same shape** as `getEntry` results, so you can `render()` them.
- Many-to-many (tags with their own pages): add a `tags` collection and `z.array(reference('tags'))`, then `getStaticPaths` over the tags collection.

---

## 9. Querying: getCollection, getEntry and getEntries

All imported from `astro:content` and **all async**.

```astro
---
import { getCollection, getEntry, getEntries } from 'astro:content';

const posts = await getCollection('blog');                                // all entries
const published = await getCollection('blog', ({ data }) => !data.draft); // filter callback
const one = await getEntry('blog', 'first-post');                         // by collection + id, may be undefined
const same = await getEntry({ collection: 'blog', id: 'first-post' });    // reference object form
const many = await getEntries([{ collection: 'authors', id: 'ada' }]);    // array of references
---
```

| Function | Returns |
|---|---|
| `getCollection(name, filter?)` | `Promise<CollectionEntry<name>[]>` |
| `getEntry(name, id)` or `getEntry(ref)` | A promise of the entry or `undefined` (the type is narrower when the id is a known literal key) |
| `getEntries(refs)` | `Promise<Entry[]>` |
| `getLiveCollection`, `getLiveEntry` | For live collections (section 19) |

Notes:

- With a known id and a build-time collection, TypeScript narrows `getEntry('blog', 'first-post')` to an existing entry; with a dynamic string it is `| undefined`. Always handle `undefined` (`if (!entry) return Astro.redirect('/404')` or `Astro.rewrite`).
- Queries run **at build time for prerendered pages** and at request time for on-demand pages (reading from the data store), so they are fast either way.
- The old `getEntryBySlug` and `getDataEntryById` still exist as stubs that throw (`createDeprecatedFunction`, marked remove in Astro 8). Use `getEntry`.
- Entries are plain objects. Mutating them is possible but bad practice; copy before sorting.

---

## 10. Filtering and Sorting

### Filtering in the query

```astro
---
const posts = await getCollection('blog', ({ id, data }) => {
  return !data.draft && data.pubDate <= new Date() && !id.startsWith('archive/');
});
---
```

The filter callback runs per entry; a **type predicate** narrows the result type:

```ts
const withCovers = await getCollection('blog', (p): p is typeof p & { data: { cover: ImageMetadata } } => !!p.data.cover);
```

Common patterns:

```ts
// drafts only in dev
const posts = await getCollection('blog', ({ data }) => import.meta.env.PROD ? !data.draft : true);

// by tag
const tagged = (await getCollection('blog')).filter((p) => p.data.tags.includes('astro'));

// distinct tags with counts
const counts = new Map<string, number>();
for (const p of await getCollection('blog')) for (const t of p.data.tags) counts.set(t, (counts.get(t) ?? 0) + 1);
```

### Sorting

`getCollection` makes **no ordering promise** (we saw CSV ids come back as `blue, red`). Sort yourself:

```ts
const sorted = posts.sort((a, b) => b.data.pubDate.valueOf() - a.data.pubDate.valueOf()); // newest first
const alpha = [...posts].sort((a, b) => a.data.title.localeCompare(b.data.title));
```

Prefer `toSorted()` (available in Node 20+) or a copy to avoid mutating a shared array.

### Pagination and grouping

Filter first, sort second, then `paginate()` (see the routing note); group with `Object.groupBy` or a `Map`.

### Prev and next

```ts
export async function getStaticPaths() {
  const posts = (await getCollection('blog', (p) => !p.data.draft))
    .sort((a, b) => b.data.pubDate.valueOf() - a.data.pubDate.valueOf());
  return posts.map((post, i) => ({
    params: { slug: post.id },
    props: { post, newer: posts[i - 1], older: posts[i + 1] },
  }));
}
```

---

## 11. Rendering Entries with render

`render()` (imported from `astro:content`, **not** a method on the entry anymore) turns an entry into a component plus metadata.

```astro
---
import { getEntry, render } from 'astro:content';
const entry = await getEntry('blog', 'first-post');
if (!entry) return Astro.redirect('/404');

const { Content, headings, remarkPluginFrontmatter } = await render(entry);
---
<h1>{entry.data.title}</h1>
<Content />
```

The result type (from the installed typings):

| Property | Meaning |
|---|---|
| `Content` | An Astro component that renders the body HTML (and MDX components) |
| `headings` | `{ depth, slug, text }[]` for building a table of contents |
| `remarkPluginFrontmatter` | Data that plugins added to the frontmatter (reading time, last modified) |

Real output for our first post: the headings list rendered `1 hello Hello` (depth, slug, text), and `<Content />` produced the HTML with `<h1 id="hello">Hello</h1>`, the table and the Shiki code block.

Building a table of contents:

```astro
---
const { headings } = await render(entry);
const toc = headings.filter((h) => h.depth >= 2 && h.depth <= 3);
---
<nav aria-label="On this page">
  <ul>{toc.map((h) => <li class={`depth-${h.depth}`}><a href={`#${h.slug}`}>{h.text}</a></li>)}</ul>
</nav>
```

Entries from non-file loaders that provide `rendered.html` (such as our inline loader) are rendered with the same `render()`. You can also inject raw prerendered HTML yourself: `<Fragment set:html={entry.rendered?.html} />`. For the entry produced by our custom loader that gave `<p><strong>bold</strong></p>`.

---

## 12. Dynamic Routes for Entries

The standard pattern: `getStaticPaths` from the collection, pass the entry as a prop, `render()` in the page.

```astro
---
// src/pages/blog/[slug].astro
import { getCollection, getEntry, getEntries, render } from 'astro:content';
import Base from '../../layouts/Base.astro';

export async function getStaticPaths() {
  const posts = await getCollection('blog', ({ data }) => !data.draft);
  return posts.map((post) => ({ params: { slug: post.id }, props: { post } }));
}

const { post } = Astro.props;
const { Content, headings } = await render(post);
const author = await getEntry(post.data.author);
const related = await getEntries(post.data.related);
---
<Base title={post.data.title}>
  <h1>{post.data.title}</h1>
  <p>By {author?.data.name}</p>
  <Content />
</Base>
```

Build log of the real run:

```text
├─ /blog/first-post/index.html (+3ms)
├─ /blog/second-post/index.html (+18ms)
```

The draft entry produced no page because of the filter.

Variations:

- **Nested ids with slashes** (`guide/setup`): use a rest parameter `[...slug].astro` and `params: { slug: entry.id }`.
- **Index page of a folder**: map the id `index` to `undefined`: `params: { slug: entry.id === 'index' ? undefined : entry.id }`.
- **Tag pages**: compute the distinct tags in `getStaticPaths` and pass the filtered posts as props.
- **On-demand rendering**: skip `getStaticPaths`; use `const entry = await getEntry('blog', Astro.params.slug!)` and return a 404 when `undefined`.
- **An API listing of entries**: an endpoint that returns `getCollection` results (our `/api/posts.json`).
- **Using `data` entries** (authors): `getStaticPaths` mapping `authors` to `/authors/[id]` pages, no `render()` needed.

---

## 13. Schema Validation Errors

If frontmatter breaks the schema, the build (and dev) fails with a precise error. Our deliberately bad file had `title: 123`, `pubDate: not-a-date` and an unknown author:

```text
[InvalidContentEntryDataError] blog → bad data does not match collection schema.

  title: Expected type `"string"`, received `"number"`
  pubDate: Expected type `"date"`, received `"object"`

  Location: .../src/content/blog/bad.md:0:0
```

In `astro dev` the same message is reported (we only reproduced it with `astro build`), and editing the file re-syncs the store.

Other errors you are likely to meet (only the first row was reproduced in our scratch project; the wording of the others is from memory):

| Message | Cause |
|---|---|
| `Invalid content reference` (reproduced) | A `reference()` points to a missing id |
| `The collection "x" does not exist` | Typo in `getCollection('x')` or missing from `collections` |
| `No entry type found for file.mdx` (warning) | Integration for that extension is not installed |
| `Duplicate id` | Two files produce the same id (`generateId` or `slug` clash) |
| Dates become `Invalid Date` | Use `z.coerce.date()` and ISO strings in YAML |

**Common mistake:** a YAML date like `pubDate: 2026-01-05` is parsed as a Date by YAML; `z.string()` would reject it. Use `z.coerce.date()` for both.

---

## 14. MDX Features

Install and register:

```bash
npx astro add mdx
```

```js
import mdx from '@astrojs/mdx';
export default defineConfig({ integrations: [mdx()] });
```

(`@astrojs/mdx` 8.1.0 worked in our builds.) MDX gives you Markdown with:

- **Imports and components** in the file.
- **JavaScript expressions** with `{}`.
- **Exports** (`export const year = 2026`).
- Access to the frontmatter via a `frontmatter` variable.

Our test file (`mdx-demo.mdx`):

```mdx
---
title: MDX demo
pubDate: 2026-04-01
author: ada
---
import Card from '../../components/Card.astro';

export const year = 2026;

Year is {year} and title is {frontmatter.title}.

<Card title="In MDX">inside</Card>

<div class="note">raw jsx</div>
```

It rendered `<p>Year is 2026 and title is MDX demo.</p><div class="note">raw jsx</div>` and our other MDX post rendered the imported Astro component with its scoped styles.

### Replace HTML elements with your own components

Pass a `components` map to `<Content />`:

```astro
---
import { render } from 'astro:content';
import H2 from '../components/H2.astro';
const { Content } = await render(entry);
---
<Content components={{ h2: H2, a: MyLink, pre: CodeBlock }} />
```

Real output: `<h2 class="custom">Heading here</h2>` from our `H2.astro`. This is how you add anchor links to headings, custom code blocks or optimized image components.

### Framework components in MDX

```mdx
import Counter from '../../components/Counter.tsx';

<Counter client:visible start={3} />
```

Client directives work in MDX the same as in `.astro` files.

### MDX integration options

```js
mdx({
  optimize: true,                        // faster rendering by turning static trees into strings
  extendMarkdownConfig: true,            // reuse markdown.* config (default true)
  // remarkPlugins, rehypePlugins, recmaPlugins...
});
```

### Differences from Markdown

| | `.md` | `.mdx` |
|---|---|---|
| Components and expressions | No | Yes |
| Safe for untrusted authors | Yes (HTML is data) | **No**: MDX executes JavaScript at build time. Only use it for trusted authors |
| Layout prop `rawContent`/`compiledContent` | Provided to page layouts | Not provided (we saw they were missing) |
| Speed | Faster | Slower to compile |

**Common mistake:** `<` and `{` in MDX prose. A literal `{` starts an expression and a stray `<` is parsed as JSX; escape them (`\{`, `&lt;`) or use code spans.

---

## 15. Markdown Processors: Satteri and unified

In the installed Astro 7.5.2 the **default Markdown processor is Sätteri**, Astro's native Rust-powered pipeline (the config type for `markdown.processor` notes `@version 6.4.0` and states "Sätteri, Astro's native Markdown pipeline, is the default processor"). The older **unified** (remark and rehype) pipeline lives in `@astrojs/markdown-remark` and is opt-in.

| | Sätteri (default) | unified |
|---|---|---|
| Package | `@astrojs/markdown-satteri` (installed alongside Astro) | `@astrojs/markdown-remark` (install yourself) |
| Config | `markdown.processor: satteri({...})` | `markdown.processor: unified({...})` |
| Plugin model | mdast and hast plugins written with `defineMdastPlugin` / `defineHastPlugin` from `satteri` | Any remark and rehype plugin from npm |
| Speed | Much faster, native | JavaScript, slower on large sites |
| Ecosystem | New | Huge (`remark-toc`, `rehype-slug`, ...) |

Configure Sätteri:

```js
import { defineConfig } from 'astro/config';
import { satteri } from '@astrojs/markdown-satteri';

export default defineConfig({
  markdown: {
    processor: satteri({
      features: { gfm: true, directive: true },   // Features come from the satteri package
      mdastPlugins: [],
      hastPlugins: [],
    }),
  },
});
```

Use unified instead (when you depend on the remark/rehype ecosystem):

```bash
npm i @astrojs/markdown-remark remark-toc
```

```js
import { unified } from '@astrojs/markdown-remark';
import remarkToc from 'remark-toc';

export default defineConfig({
  markdown: { processor: unified({ remarkPlugins: [remarkToc] }) },
});
```

The old top-level options `markdown.remarkPlugins`, `markdown.rehypePlugins`, `markdown.remarkRehype`, `markdown.gfm` and `markdown.smartypants` still exist but are marked **deprecated** in the installed types ("Pass plugins to the configured `markdown.processor` instead"). We built a project that still used `markdown.remarkPlugins: [myPlugin]` and the build printed

```text
[astro] `markdown.remarkPlugins`, `markdown.rehypePlugins`, and `markdown.remarkRehype` are deprecated.
Pass them to `unified({...})` from `@astrojs/markdown-remark` directly instead.
```

and the plugin still ran. `markdown.shikiConfig` and `markdown.syntaxHighlight` remain top-level and work with the default processor (verified, section 17).

Sätteri `features` (selected, from the installed package types): `gfm` (default true), `frontmatter` (true), `math` (false), `attributes` (heading and element attributes like `{#id .class}`, false), `directive` (`:::` blocks, false), `superscript`, `subscript`, `smartPunctuation` (true in Astro). Check `node_modules/satteri/dist/compile-types.d.ts` for the full list.

Which to choose: stay with the default unless you need a specific remark/rehype plugin that has no Sätteri equivalent.

---

## 16. Remark and Rehype Plugins

Plugins transform the Markdown AST (**mdast**, remark) or the HTML AST (**hast**, rehype). Typical uses: reading time, auto table of contents, external link icons, admonitions, heading anchors, math, mermaid.

### With unified: a remark plugin that adds reading time

```js
// remark-reading-time.mjs
import getReadingTime from 'reading-time';
import { toString } from 'mdast-util-to-string';

export function remarkReadingTime() {
  return function (tree, { data }) {
    const text = toString(tree);
    data.astro.frontmatter.minutesRead = getReadingTime(text).text;
  };
}
```

```js
// astro.config.mjs
import { unified } from '@astrojs/markdown-remark';
import { remarkReadingTime } from './remark-reading-time.mjs';

export default defineConfig({
  markdown: { processor: unified({ remarkPlugins: [remarkReadingTime] }) },
});
```

```astro
---
const { remarkPluginFrontmatter } = await render(entry);
---
<p>{remarkPluginFrontmatter.minutesRead}</p>
```

Real output of the page: `<p>1 min read</p>`. `data.astro.frontmatter` is how plugins expose values to `render()` as `remarkPluginFrontmatter`.

Rehype plugins work the same way: `rehypePlugins: [rehypeSlug, [rehypeAutolinkHeadings, { behavior: 'wrap' }], [rehypeExternalLinks, { target: '_blank' }]]`.

### With Sätteri: a hast plugin

A Sätteri plugin is an object with a `name` and visitors keyed by node type. Element visitors must filter by tag name using `{ filter: [...], visit(...) }`. Our working plugin that adds a class to tables:

```js
import { defineConfig } from 'astro/config';
import { satteri } from '@astrojs/markdown-satteri';
import { defineHastPlugin } from 'satteri';

const tableClass = defineHastPlugin({
  name: 'table-class',
  element: {
    filter: ['table'],
    visit(node, ctx) {
      ctx.setProperty(node, 'className', 'md-table');
    },
  },
});

export default defineConfig({
  markdown: { processor: satteri({ hastPlugins: [tableClass], features: { directive: true } }) },
});
```

Result: `<table class="md-table">`. Writing the visitor as a plain function (`element(node) { ... }`) failed with a helpful error that we hit:

```text
hast plugin "table-class": "element" visitors filter by tag/component name, so each must be an object
{ filter: string[], visit: function } (or an array of those). Use filter: [] to visit every "element" node.
```

Context helpers seen in the typings: `ctx.replaceNode`, `ctx.wrapNode`, `ctx.setProperty`. mdast plugins use node-type keys such as `heading(node, ctx)` or `inlineCode(node, ctx)` and `defineMdastPlugin`. Sätteri is young; read its README for the current plugin API.

### Ecosystem tips

- Plugins in a collection config or integration apply to **all** Markdown and (with `extendMarkdownConfig`) MDX.
- Order matters: remark plugins run on the Markdown AST first, then hast/rehype.
- Do not run expensive work in plugins that apply to thousands of files; use `deferRender` and cache results.
- For per-page last-modified time, a remark plugin can read `file.history[0]` and call `git log`; many sites do this in CI.

---

## 17. Syntax Highlighting with Shiki

**Shiki** is the default highlighter. It runs at build time and emits inline-styled HTML, so there is no highlighter JavaScript in the browser.

Default output for a fenced `ts` block (real):

```html
<pre class="astro-code github-dark" style="background-color:#24292e;color:#e1e4e8; overflow-x: auto;" tabindex="0" data-language="ts"><code><span class="line"><span style="color:#F97583">const</span>...
```

Configure under `markdown.shikiConfig`:

```js
export default defineConfig({
  markdown: {
    shikiConfig: {
      theme: 'dracula',              // a single theme
      wrap: true,                    // wrap long lines instead of scrolling
      langs: [],                     // extra or custom languages
      transformers: [],              // Shiki transformers (line highlighting, diffs, ...)
    },
  },
});
```

Verified themes behavior: `theme: 'dracula'` produced `class="astro-code dracula"`.

### Light and dark themes

```js
shikiConfig: {
  themes: { light: 'github-light', dark: 'github-dark' },
  wrap: true,
}
```

Real output of the `<pre>` with this config and a custom transformer that adds a class:

```html
<pre class="astro-code astro-code-themes github-light github-dark my-pre"
     style="background-color:#fff;--shiki-dark-bg:#24292e;color:#24292e;--shiki-dark:#e1e4e8; overflow-x: auto; white-space: pre-wrap; word-wrap: break-word;"
     tabindex="0" data-language="ts">
```

and each token has `style="color:#D73A49;--shiki-dark:#F97583"`. Switch with CSS (the styling note shows the media query or `[data-theme=dark]` rule using `var(--shiki-dark)`).

Transformer example (adds a class to `pre`):

```js
transformers: [{
  name: 'add-class',
  pre(node) { this.addClassToHast(node, 'my-pre'); },
}],
```

For line highlighting, diff notation and focus lines install `@shikijs/transformers` and add `transformerNotationDiff()`, `transformerNotationHighlight()` and so on.

### Other options

- `markdown.syntaxHighlight: 'prism'` switches to Prism (needs Prism CSS), `false` disables highlighting, `{ type: 'shiki', excludeLangs: ['mermaid'] }` excludes languages from highlighting (useful for mermaid blocks handled by a plugin).
- The `<Code>` component (`import { Code } from 'astro:components'`) highlights code in `.astro` files: `<Code code={snippet} lang="ts" theme="github-dark" />`.
- Code blocks are scrollable `<pre>` elements with `tabindex="0"` for keyboard access (as seen in the output).

---

## 18. Custom Loaders

A loader is anything that fills the **store**. Two forms:

1. **Inline loader**: an object with `name`, `load(context)` and optionally `schema`.
2. **Loader function**: `() => ({ name, load })`, for configurable or reusable loaders.

Our working inline loader (the entries could come from a CMS or database):

```ts
import { defineCollection } from 'astro:content';
import type { Loader } from 'astro/loaders';
import { z } from 'astro/zod';

const inline: Loader = {
  name: 'inline-loader',
  load: async ({ store, logger, parseData, generateDigest, renderMarkdown }) => {
    logger.info('loading inline');
    store.clear();
    for (const p of [{ id: 'a', title: 'A', body: '**bold**' }, { id: 'b', title: 'B', body: 'text' }]) {
      const data = await parseData({ id: p.id, data: { title: p.title } });
      store.set({
        id: p.id,
        data,
        body: p.body,
        rendered: await renderMarkdown(p.body),
        digest: generateDigest(p),
      });
    }
  },
  schema: z.object({ title: z.string() }),
};

const remote = defineCollection({ loader: inline });
```

Build log line from our run: `[inline-loader] loading inline`. Results: ids `a` and `b` with `data: { title: 'A' }` and the rendered HTML `<p><strong>bold</strong></p>`.

The `LoaderContext` the installed typings define: `collection`, `store` (`get`, `set`, `delete`, `clear`, `entries`, ...), `meta` (a small persistent key-value store, good for "last synced" cursors), `logger`, `config`, `watcher` (dev), `parseData`, `generateDigest`, `renderMarkdown`, and `refreshContextData`.

Fetching from an API:

```ts
function productLoader(opts: { url: string; token: string }): Loader {
  return {
    name: 'product-loader',
    load: async ({ store, meta, logger, parseData, generateDigest }) => {
      const since = meta.get('lastSync');
      const res = await fetch(`${opts.url}/products?since=${since ?? ''}`, {
        headers: { Authorization: `Bearer ${opts.token}` },
      });
      const items: { id: string; name: string; price: number }[] = await res.json();
      for (const item of items) {
        const data = await parseData({ id: item.id, data: item });
        store.set({ id: item.id, data, digest: generateDigest(item) });
      }
      meta.set('lastSync', new Date().toISOString());
      logger.info(`Loaded ${items.length} products`);
    },
    schema: z.object({ id: z.string(), name: z.string(), price: z.number() }),
  };
}

const products = defineCollection({ loader: productLoader({ url: import.meta.env.API_URL, token: import.meta.env.API_TOKEN }) });
```

Guidelines:

- Always set a `digest` so unchanged entries are skipped and downstream renders are not repeated.
- `store.clear()` before re-adding if the source can delete entries.
- A loader that has its own `schema` makes `schema` in `defineCollection` optional (and gives types automatically).
- Loaders run at build and dev start, not per request. If data must be fresh per request use a **live collection**.
- Published loaders exist for CMSs and databases (Contentful, Sanity, Strapi, Notion, Airtable); many are community packages, so verify they support your Astro version before depending on them.

---

## 19. Live Collections

Live collections fetch data **at request time** instead of build time. They require on-demand rendering (an adapter). Definition goes in `src/live.config.ts` using `defineLiveCollection` from `astro:content` and a **live loader** with `loadCollection` and `loadEntry`.

```ts
// src/live.config.ts
import { defineLiveCollection } from 'astro:content';
import type { LiveLoader } from 'astro/loaders';

interface Product { id: string; name: string; price: number }
const db: Product[] = [{ id: '1', name: 'Pen', price: 2 }, { id: '2', name: 'Book', price: 12 }];

const productLoader: LiveLoader<Product, { id: string }, { maxPrice?: number }> = {
  name: 'product-loader',
  loadCollection: async ({ filter }) => ({
    entries: db
      .filter((p) => (filter?.maxPrice ? p.price <= filter.maxPrice : true))
      .map((p) => ({ id: p.id, data: p })),
    cacheHint: { tags: ['products'] },
  }),
  loadEntry: async ({ filter }) => {
    const p = db.find((x) => x.id === filter.id);
    return p ? { id: p.id, data: p } : undefined;
  },
};

export const collections = { products: defineLiveCollection({ loader: productLoader }) };
```

```astro
---
// src/pages/shop.astro
export const prerender = false;
import { getLiveCollection, getLiveEntry } from 'astro:content';

const { entries, error } = await getLiveCollection('products', { maxPrice: 5 });
const { entry, error: entryError } = await getLiveEntry('products', { id: '9' });
---
```

We ran this with the Node adapter and requested the page:

```html
<p>Pen undefined</p><p>undefined LiveEntryNotFoundError Entry products → {"id":"9"} was not found.</p>
```

Facts:

- Both functions return `{ entries, error }` / `{ entry, error }` instead of throwing; check `error`.
- A `loadEntry` that returns `undefined` yields a `LiveEntryNotFoundError`.
- Filter shapes are defined by the loader's type parameters (`{ id: string }` for entries, `{ maxPrice?: number }` for collections); you pass them as the second argument.
- Errors classes exported by `astro/content/runtime`: `LiveCollectionError`, `LiveCollectionCacheHintError`, `LiveEntryNotFoundError`, `LiveCollectionValidationError`.
- A live collection can have a Zod `schema`; entries can be passed to `render()` when they provide HTML.
- `cacheHint` (tags, lastModified) feeds the 7.x cache features; this was **not** exercised.
- Build-time and live collections can coexist.

Use live collections for inventory, prices, user-generated content and anything that changes between deploys. Use build-time collections for editorial content.

---

## 20. Types, Performance and Migration Notes

### Types

```ts
import type { CollectionEntry, CollectionKey } from 'astro:content';

type Post = CollectionEntry<'blog'>;
type Props = { post: Post };
```

Use `CollectionEntry<'blog'>['data']` for just the data shape. Zod's `z.infer<typeof schema>` gives the input/output types when you need them outside collections.

### Performance

- Collections are cached in the data store; the second build is faster.
- `deferRender: true` on `glob()` for very large collections avoids holding all rendered HTML in memory.
- `retainBody: false` drops the raw Markdown from the store when you never read `entry.body`.
- Filtering with the callback happens after loading; keep expensive logic out of it.
- 7.x has experimental flags for storage and incremental builds (`experimental.collectionStorage`, `experimental.collectionStorageDrivers`, `experimental.incrementalBuild`, `experimental.collectionMetadata`). They are marked experimental in the installed types; evaluate before depending on them.

### Migration from old collections (before Astro 5)

| Old | New |
|---|---|
| `src/content/config.ts` | `src/content.config.ts` |
| Folder is the collection (`type: 'content'`) | `loader: glob({ pattern, base })` |
| `entry.slug` | `entry.id` (use `generateId` or frontmatter `slug` to keep old values) |
| `entry.render()` | `render(entry)` imported from `astro:content` |
| `getEntryBySlug()` | `getEntry()` |
| `z` from `astro:content` | `z` from `astro/zod` (Zod 4) |
| `Astro.glob()` | Removed; use collections or `import.meta.glob` |

The compatibility flag `legacy.collectionsBackwardsCompat: true` keeps the old config location, glob-less collections, `entry.slug` and `entry.render()` as a **temporary** bridge; its own doc comment says "Migrate collections to the Content Layer API, then disable this flag."

### Practical tips

1. Keep content outside `src/pages`. If Markdown lives in `src/pages` it becomes a route.
2. Put draft handling in one helper (`getPublishedPosts()`), not in every page.
3. Store images next to the content (`./assets/...`) and let `image()` resolve them.
4. Validate aggressively (max lengths, enums): the cost is a build error you fix in seconds.
5. For editors using a CMS (Decap, Tina, Keystatic), define the same shape in the CMS and keep the Zod schema as the contract.

---

## Quick Cheat Sheet

| Task | Code |
|---|---|
| Config file | `src/content.config.ts` exporting `collections` |
| Many files | `loader: glob({ pattern: '**/*.{md,mdx}', base: './src/content/blog' })` |
| One data file | `loader: file('src/data/authors.json')` |
| Zod import | `import { z } from 'astro/zod'` |
| Dates | `z.coerce.date()` |
| Defaults | `z.boolean().default(false)` |
| Local images in frontmatter | `schema: ({ image }) => z.object({ cover: image() })` |
| Relationship | `author: reference('authors')`, `getEntry(post.data.author)` |
| Query all / filtered | `getCollection('blog', (p) => !p.data.draft)` |
| One entry | `getEntry('blog', 'first-post')` (may be `undefined`) |
| Render | `const { Content, headings, remarkPluginFrontmatter } = await render(entry)` |
| Sort newest first | `posts.sort((a, b) => b.data.pubDate.valueOf() - a.data.pubDate.valueOf())` |
| Order guarantee | None from `getCollection`; always sort |
| MDX | `astro add mdx`; `<Content components={{ h2: MyH2 }} />` |
| Markdown processor | `markdown.processor: satteri({...})` (default) or `unified({...})` |
| Shiki themes | `markdown.shikiConfig: { themes: { light, dark } }` |
| Custom loader | `{ name, load({ store, parseData, generateDigest }) {...}, schema }` |
| Live data | `src/live.config.ts`, `defineLiveCollection`, `getLiveCollection`, `getLiveEntry` |
| Clear cache | `astro dev --force`, `astro sync --force` |
| Legacy bridge | `legacy.collectionsBackwardsCompat: true` (temporary) |

---

## Practice Questions

**1. Where must the collections config live in Astro 5 and later, and what are the two built-in loaders?**

<details><summary>Answer</summary>

In `src/content.config.ts`, exporting a `collections` object built with `defineCollection`. The built-in loaders from `astro/loaders` are `glob()` (many files matching a pattern, with a `base` directory) and `file()` (many entries inside one data file). Custom loader objects with a `load` function can fill the store from any source.

</details>

**2. How do you get `z` in a modern project, and why not from `astro:content`?**

<details><summary>Answer</summary>

`import { z } from 'astro/zod'`, which re-exports Zod 4. `astro:content` still exports `z` for compatibility, but the installed source marks it `TODO: remove in Astro 8`, so new code should not depend on it.

</details>

**3. A page lists posts using `getCollection('blog')` and the order differs between builds or from the file order. What do you do?**

<details><summary>Answer</summary>

`getCollection` gives no ordering guarantee (we saw a CSV collection return `blue` before `red`). Sort explicitly, for example `posts.sort((a, b) => b.data.pubDate.valueOf() - a.data.pubDate.valueOf())` (or a copy / `toSorted`), and do the filtering of drafts before sorting and before `paginate()`.

</details>

**4. How do you validate and optimize a cover image path written in frontmatter?**

<details><summary>Answer</summary>

Make `schema` a function and use the `image()` helper: `schema: ({ image }) => z.object({ cover: image() })`, with `cover: ./assets/cover.png` in frontmatter. The entry then holds `ImageMetadata` (`src`, `width`, `height`, `format`) that you pass to `<Image src={post.data.cover} alt="..." />`, which outputs an optimized WebP with computed dimensions.

</details>

**5. Explain how `reference()` works and what happens if the target id does not exist.**

<details><summary>Answer</summary>

`reference('authors')` makes the field accept an id string and resolve to `{ collection: 'authors', id }`. You resolve it with `getEntry(ref)` or `getEntries(refs)`. If the id does not exist, sync logs `Invalid content reference ... does not exist`, and `getEntries` can return `undefined` items, which crash code that reads their properties, so handle or filter them.

</details>

**6. What replaced `entry.render()` and `entry.slug`?**

<details><summary>Answer</summary>

`render(entry)` is now a function imported from `astro:content`, returning `{ Content, headings, remarkPluginFrontmatter }`. `entry.slug` is gone; use `entry.id` (generated from the path, overridable with `generateId` or a frontmatter `slug`). The old methods only exist when `legacy.collectionsBackwardsCompat` is enabled.

</details>

**7. What is the difference between the Sätteri and unified Markdown processors, and how do you use a remark plugin today?**

<details><summary>Answer</summary>

Sätteri is the default native (Rust-based) processor from `@astrojs/markdown-satteri`; it uses mdast/hast plugins written with `defineMdastPlugin`/`defineHastPlugin`. `unified()` from `@astrojs/markdown-remark` keeps the remark/rehype ecosystem. To use a remark plugin, install `@astrojs/markdown-remark` and set `markdown.processor: unified({ remarkPlugins: [plugin] })`. The older `markdown.remarkPlugins` key still works but is deprecated and prints a warning.

</details>

**8. How do you replace the HTML elements produced by an MDX entry with your own components?**

<details><summary>Answer</summary>

Call `render(entry)` to get `Content` and render it as `<Content components={{ h2: MyH2, a: MyLink }} />`. In our test `h2: H2` produced `<h2 class="custom">Heading here</h2>`. MDX also lets you import components, use `{expressions}`, `export` values and read `frontmatter` directly in the file.

</details>

**9. Configure Shiki for a light and dark theme and explain what the output looks like.**

<details><summary>Answer</summary>

Set `markdown.shikiConfig.themes = { light: 'github-light', dark: 'github-dark' }`. The `<pre>` gets `astro-code-themes github-light github-dark`, the light colors as normal inline styles and the dark ones as CSS variables like `--shiki-dark` and `--shiki-dark-bg` on `<pre>` and every token. A small CSS rule (media query or `[data-theme=dark]`) then sets `color: var(--shiki-dark)` and `background-color: var(--shiki-dark-bg)`.

</details>

**10. When should you use a live collection instead of a regular collection with a custom loader?**

<details><summary>Answer</summary>

Use a live collection when the data must be fresh on every request (inventory, prices, user content) and the page can be rendered on demand: define it in `src/live.config.ts` with `defineLiveCollection` and a loader exposing `loadCollection` and `loadEntry`, and read it with `getLiveCollection`/`getLiveEntry`, which return `{ entries | entry, error }`. A regular collection with a loader runs only at build or dev start and bakes the data into the output, which is best for editorial content.

</details>
