# Astro i18n, SEO, RSS and Sitemap

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why These Four Topics Belong Together](#1-why-these-four-topics-belong-together)
2. [Turning On i18n Routing](#2-turning-on-i18n-routing)
3. [Folder Structure for Localized Pages](#3-folder-structure-for-localized-pages)
4. [The astro:i18n Helper Functions](#4-the-astroi18n-helper-functions)
5. [Language Switchers and Detecting the Current Locale](#5-language-switchers-and-detecting-the-current-locale)
6. [Fallback Pages: Redirect vs Rewrite](#6-fallback-pages-redirect-vs-rewrite)
7. [Locale Codes, Custom Paths and Domains](#7-locale-codes-custom-paths-and-domains)
8. [Manual Routing and the i18n Middleware](#8-manual-routing-and-the-i18n-middleware)
9. [Translating UI Strings](#9-translating-ui-strings)
10. [Translating Content Collections](#10-translating-content-collections)
11. [Meta Tags, Canonical URLs and Open Graph](#11-meta-tags-canonical-urls-and-open-graph)
12. [hreflang and Alternate Links](#12-hreflang-and-alternate-links)
13. [JSON-LD Structured Data](#13-json-ld-structured-data)
14. [robots.txt and Indexing Control](#14-robotstxt-and-indexing-control)
15. [The Sitemap Integration](#15-the-sitemap-integration)
16. [RSS Feeds with astrojs/rss](#16-rss-feeds-with-astrojsrss)
17. [Auditing Your SEO](#17-auditing-your-seo)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. Why These Four Topics Belong Together

Internationalization (i18n), search engine optimization (SEO), RSS and sitemaps are all about one thing: **making every URL of your site discoverable and unambiguous**, for people in different languages, for search engines and for feed readers.

| Concern | Who reads it | What Astro gives you |
|---|---|---|
| Localized URLs (`/fr/about/`) | Visitors and crawlers | The `i18n` config, `astro:i18n` helpers, i18n middleware |
| Page metadata | Search engines, social networks | Plain HTML in `<head>` (you write a small SEO component) |
| Structured data | Search engines | JSON-LD in a `<script type="application/ld+json">` |
| `sitemap.xml` | Crawlers | `@astrojs/sitemap` |
| `rss.xml` | Feed readers | `@astrojs/rss` |

Versions used in these notes (all verified by building real projects):

| Package | Version |
|---|---|
| `astro` | 7.5.2 |
| `@astrojs/sitemap` | 3.7.8 |
| `@astrojs/rss` | 4.0.20 |
| `@astrojs/node` | 11.2.1 |

> **Node.js note.** `astro@7.5.2` declares `"engines": { "node": ">=22.23.4" }` and the CLI refuses to run on older versions. The machine used for these notes had Node 22.22.3, which printed `Node.js v22.22.3 is not supported by Astro!`, so every build here ran on Node 24.16.0. Always check `node -v` first when a fresh install prints that message.

A key idea for the whole note: Astro renders HTML on the server (or at build time), so **everything an SEO crawler needs is already in the first HTML response**. You do not need a framework-specific "head manager". A `<title>` in a layout is a `<title>` in the output.

---

## 2. Turning On i18n Routing

i18n routing was added in Astro 3.5 and has been refined since (`routing` object in 3.7, `redirectToDefaultLocale` in 4.2, `domains` in 4.3, `manual` routing in 4.6, `fallbackType` in 4.15). In Astro 7 you configure it with the `i18n` key.

### Minimal configuration

```js
// astro.config.mjs
import { defineConfig } from "astro/config";

export default defineConfig({
  site: "https://example.com",
  i18n: {
    defaultLocale: "en",
    locales: ["en", "fr", "es"],
  },
});
```

Only `defaultLocale` and `locales` are required. `defaultLocale` must be one of `locales`.

With this config:

- `src/pages/about.astro` is served at `/about/` (English, no prefix).
- `src/pages/fr/about.astro` is served at `/fr/about/`.
- `src/pages/es/about.astro` is served at `/es/about/`.

Astro does **not** translate anything for you. It only gives you routing conventions, helper functions and fallback handling.

### The routing options

```js
export default defineConfig({
  i18n: {
    defaultLocale: "en",
    locales: ["en", "fr", "es"],
    routing: {
      prefixDefaultLocale: false,   // default
      redirectToDefaultLocale: true, // only relevant when prefixDefaultLocale is true
      fallbackType: "redirect",      // or "rewrite"
    },
  },
});
```

| Option | Default | Meaning |
|---|---|---|
| `prefixDefaultLocale` | `false` | When `false`, English lives at `/about/`. When `true`, every language including the default has a prefix: `/en/about/`. |
| `redirectToDefaultLocale` | `false` per the installed config types (the generated docs example sets it to `true`) | When `prefixDefaultLocale: true`, should `/` redirect to `/en/`? |
| `fallbackType` | `"redirect"` | When a translation is missing, redirect to the fallback locale or render its content in place (`"rewrite"`). |
| `routing: "manual"` | none | Turn off Astro's i18n middleware completely and do it yourself (see section 8). |

### Which `prefixDefaultLocale` should I pick

| Choice | URLs | Pros | Cons |
|---|---|---|---|
| `false` (default locale unprefixed) | `/about/`, `/fr/about/` | Clean URLs for the main audience, easy to migrate an existing single-language site | Pages for the default locale live directly in `src/pages/`, mixed with the folders for other locales |
| `true` | `/en/about/`, `/fr/about/` | Every language is symmetrical, folder structure is symmetrical | You must create `src/pages/index.astro` yourself to handle `/` (redirect or language chooser) |

For a **new** site with equal importance for each language, `prefixDefaultLocale: true` with `redirectToDefaultLocale: true` is easiest to reason about. For an **existing** site that adds translations later, keep `false` so no URL changes.

### Common mistake

Setting `defaultLocale: "en-US"` but naming the folder `en`. The folder names under `src/pages/` must match the strings in `locales` exactly (case sensitive).

---

## 3. Folder Structure for Localized Pages

### Default locale without prefix

```text
src/pages/
  index.astro          -> /
  about.astro          -> /about/
  blog/
    index.astro        -> /blog/
  fr/
    index.astro        -> /fr/
    about.astro        -> /fr/about/
  es/
    index.astro        -> /es/
```

### Default locale with prefix

```text
src/pages/
  index.astro          -> redirect to /en/ (you write it)
  en/
    index.astro        -> /en/
    about.astro        -> /en/about/
  fr/
    index.astro        -> /fr/
    about.astro        -> /fr/about/
```

A tiny `src/pages/index.astro` for the second layout:

```astro
---
return Astro.redirect("/en/");
---
```

Or simply set `redirectToDefaultLocale: true` and let Astro do it.

### One dynamic route for all locales

Instead of duplicating files, generate localized routes from one file with `getStaticPaths`:

```astro
---
// src/pages/[lang]/about.astro
import { useTranslations } from "../../i18n/ui";

export function getStaticPaths() {
  return [{ params: { lang: "en" } }, { params: { lang: "fr" } }, { params: { lang: "es" } }];
}
const { lang } = Astro.params;
const t = useTranslations(lang as "en" | "fr" | "es");
---
<h1>{t("about.title")}</h1>
```

This works well with `prefixDefaultLocale: true` (so `en` is also a param). With unprefixed default you need a separate file or a `[...lang]` optional rest parameter.

### Common mistake

Putting a localized file in the wrong folder and getting a 404 only for one language. After adding a locale, list the build output (`dist/`) and compare the folders for each locale.

---

## 4. The astro:i18n Helper Functions

Import helpers from the virtual module `astro:i18n`. They read your config, so they always produce correct URLs (including `base`, `trailingSlash`, `build.format` and `prefixDefaultLocale`).

```astro
---
import {
  getRelativeLocaleUrl,
  getAbsoluteLocaleUrl,
  getRelativeLocaleUrlList,
  getAbsoluteLocaleUrlList,
  getPathByLocale,
  getLocaleByPath,
  pathHasLocale,
} from "astro:i18n";
---
```

### Real output

The following page was built in a project with `locales: ["en", "fr", "es"]`, `defaultLocale: "en"`, `prefixDefaultLocale: false` and `site: "https://example.com"`:

```astro
---
import { getRelativeLocaleUrl, getAbsoluteLocaleUrl, getRelativeLocaleUrlList, getLocaleByPath } from "astro:i18n";
---
<ul>
  <li id="rel-fr">{getRelativeLocaleUrl("fr")}</li>
  <li id="rel-fr-about">{getRelativeLocaleUrl("fr", "about")}</li>
  <li id="rel-en-about">{getRelativeLocaleUrl("en", "about")}</li>
  <li id="abs-es">{getAbsoluteLocaleUrl("es", "blog/post")}</li>
  <li id="list">{getRelativeLocaleUrlList().join(" | ")}</li>
  <li id="current">{Astro.currentLocale}</li>
  <li id="bypath">{getLocaleByPath("fr")}</li>
</ul>
```

Built HTML (`dist/index.html`, copied from the real run):

```html
<li id="rel-fr">/fr/</li>
<li id="rel-fr-about">/fr/about/</li>
<li id="rel-en-about">/about/</li>
<li id="abs-es">https://example.com/es/blog/post/</li>
<li id="list">/ | /fr/ | /es/</li>
<li id="current">en</li>
<li id="bypath">fr</li>
```

| Function | Signature | Returns |
|---|---|---|
| `getRelativeLocaleUrl(locale, path?, options?)` | locale string, optional path without leading slash | Path like `/fr/about/` |
| `getAbsoluteLocaleUrl(locale, path?, options?)` | same | Full URL using `site` (or the locale's domain) |
| `getRelativeLocaleUrlList(path?, options?)` | optional path | One relative URL per locale |
| `getAbsoluteLocaleUrlList(path?, options?)` | optional path | One absolute URL per locale (used for `hreflang`) |
| `getPathByLocale(locale)` | locale code | The path segment for a locale code (matters for custom `path` mapping) |
| `getLocaleByPath(path)` | path segment | The locale code that maps to it |
| `pathHasLocale(path)` | URL path | `true` if the path starts with a configured locale |

The third argument accepts `{ normalizeLocale: boolean, prependWith?: string }`. `normalizeLocale` (default `true`) makes the locale URL friendly: underscores become dashes and the text is lower-cased (`pt_BR` becomes `pt-br`); set it to `false` to keep the original form.

### Common mistakes

| Mistake | What happens | Fix |
|---|---|---|
| Hard-coding `/fr/about/` in links | Breaks when you change `base`, `trailingSlash` or `prefixDefaultLocale` | Use `getRelativeLocaleUrl("fr", "about")` |
| Passing a leading slash in `path` (`"/about"`) | Works in many cases but is not the documented form | Pass `"about"` |
| Calling `getAbsoluteLocaleUrl` with no `site` set | Throws or yields a relative-looking URL | Always set `site` in `astro.config.mjs` |

---

## 5. Language Switchers and Detecting the Current Locale

### Astro.currentLocale

In any `.astro` page or endpoint, `Astro.currentLocale` is the locale code computed from the URL (`en`, `fr` ...). If the URL has no locale prefix it is the `defaultLocale`. It is `undefined` when i18n is not configured.

### Astro.preferredLocale and preferredLocaleList

Only available on pages rendered **on demand** (SSR), because they read the `Accept-Language` header of the request.

```astro
---
// src/pages/index.astro  (needs an adapter and prerender = false)
export const prerender = false;

import { getRelativeLocaleUrl } from "astro:i18n";

// The locale the browser prefers *among the ones you support*, or undefined
const preferred = Astro.preferredLocale;
if (preferred && preferred !== "en") {
  return Astro.redirect(getRelativeLocaleUrl(preferred));
}
---
```

`Astro.preferredLocaleList` is the whole ordered list of matching locales. Both only consider locales that are in your `locales`.

### A reusable language picker

```astro
---
// src/components/LanguagePicker.astro
import { getRelativeLocaleUrl } from "astro:i18n";
import { languages } from "../i18n/ui";

// Remove the locale prefix to get the "same page" path
const current = Astro.currentLocale ?? "en";
const segments = Astro.url.pathname.split("/").filter(Boolean);
if (segments[0] === current && current !== "en") segments.shift();
const rest = segments.join("/");
---
<nav aria-label="Language">
  <ul>
    {Object.entries(languages).map(([code, label]) => (
      <li>
        <a
          href={getRelativeLocaleUrl(code, rest)}
          lang={code}
          hreflang={code}
          aria-current={code === current ? "page" : undefined}
        >
          {label}
        </a>
      </li>
    ))}
  </ul>
</nav>
```

Accessibility tips for language pickers:

- Put `lang` on each link so screen readers pronounce the label correctly.
- Use `aria-current="page"` for the active language.
- Write language names in their own language (Fran&ccedil;ais, Espa&ntilde;ol), not in the current page language.
- Never rely on flag icons alone. Flags represent countries, not languages.

### Remembering the user's choice

Because content is cached by URL, remember the choice with a cookie and apply it only at the root of the site, in middleware:

```ts
// src/middleware.ts (SSR only)
import { defineMiddleware } from "astro:middleware";
import { getRelativeLocaleUrl } from "astro:i18n";

export const onRequest = defineMiddleware(async (context, next) => {
  if (context.url.pathname === "/" && !context.cookies.has("lang-chosen")) {
    const preferred = context.preferredLocale;
    if (preferred && preferred !== "en") {
      return context.redirect(getRelativeLocaleUrl(preferred), 302);
    }
  }
  return next();
});
```

Use a `302` (temporary) redirect. A `301` would be cached forever and lock visitors into one language.

---

## 6. Fallback Pages: Redirect vs Rewrite

Sometimes a translation does not exist yet. Without a fallback, `/fr/about/` would be a 404. The `fallback` map tells Astro which locale to use instead.

```js
// astro.config.mjs
export default defineConfig({
  site: "https://example.com",
  i18n: {
    defaultLocale: "en",
    locales: ["en", "fr", "es"],
    fallback: { fr: "en", es: "en" },
    routing: { prefixDefaultLocale: false, fallbackType: "rewrite" },
  },
});
```

With `src/pages/about.astro` (English only) and no `fr/about.astro`, the build created these pages. This is the real build log:

```text
generating static routes
  ├─ /_hello (+15ms)
  ├─ /about/index.html (+12ms)
  ├─ /es/index.html (+6ms)
  ├─ /fr/index.html (+12ms)
  ├─ /index.html (+7ms)
  ├─ /fr/about/index.html (+3ms)
  ├─ /es/about/index.html (+2ms)
```

And the content of `dist/fr/about/index.html` was the English page:

```html
<!DOCTYPE html><html lang="en"><body><h1>About (English only)</h1></body></html>
```

That is `fallbackType: "rewrite"`: the URL stays `/fr/about/` and the fallback page's HTML is served.

| `fallbackType` | Behavior | SEO consequence |
|---|---|---|
| `"redirect"` (default) | `/fr/about/` redirects (meta refresh in static builds, HTTP redirect in SSR) to `/about/` | Search engines index only the English URL. Safe, no duplicate content. |
| `"rewrite"` | `/fr/about/` serves the English content | The URL is indexable with English text under a French URL. Add a canonical link to the English page to avoid duplicate content. |

### Rule of thumb

- Use `redirect` unless you want the user to **stay** in the French part of the site (navigation, footer in French).
- If you use `rewrite`, set the canonical URL explicitly to the page that has the real content.

### Real warning you may see

During that same build Astro printed:

```text
[WARN] [build] Could not render `/fr` from route `/fr/` as it conflicts with higher priority route `/fr`.
[WARN] [build] Could not render `/es` from route `/es/` as it conflicts with higher priority route `/es`.
```

This appeared because the project had its own `fr/index.astro` and `es/index.astro` while the fallback generator also tried to produce `/fr`. It is harmless (your own page wins) but it tells you that your explicit page took priority over the generated fallback. Remove the warning by not listing a fallback for locales whose index you always provide, or ignore it.

### Common mistake

A circular fallback (`fr -> es`, `es -> fr`) never resolves. Chain to the default locale at the end: `{ "pt-br": "es", es: "en" }`.

---

## 7. Locale Codes, Custom Paths and Domains

### Several codes sharing one path

Locale entries can be strings or objects that map several language codes to one folder:

```js
i18n: {
  defaultLocale: "english",
  locales: [
    "spanish",
    "portuguese",
    { path: "english", codes: ["en", "en-US", "en-GB"] },
  ],
}
```

- URLs use the `path` (`/english/about/`).
- `Astro.currentLocale` returns the **first code** (`en`).
- `getLocaleByPath("english")` returns `en`; `getPathByLocale("en-GB")` returns `english`.
- `toCodes()` and `toPaths()` from `astro:i18n` convert whole lists.

This is useful when the URL should say `/english/` but your `<html lang>`/`hreflang` needs `en-GB`.

### Domains per language

You can host each language on its own domain (feature since Astro 4.3). It requires `output: "server"` with an adapter and **no prerendered pages**, because Astro must read the request host at runtime.

```js
export default defineConfig({
  site: "https://example.com",
  output: "server",
  adapter: node({ mode: "standalone" }),
  i18n: {
    defaultLocale: "en",
    locales: ["en", "fr", "pt-br", "es"],
    routing: { prefixDefaultLocale: false },
    domains: {
      fr: "https://fr.example.com",
      es: "https://example.es",
    },
  },
});
```

Rules:

- A locale mapped to a domain does **not** get a `/fr/` prefix on that domain, but `src/pages/fr/` folders still exist.
- Locales without a domain keep path-based URLs.
- `getAbsoluteLocaleUrl("fr", "about")` returns `https://fr.example.com/about/`.
- Your proxy must forward the original host. Astro ignores the `X-Forwarded-Host` header unless the host matches `security.allowedDomains` (available since 5.14.2; when it is empty the header is not trusted), so list your language domains there.

### Common mistakes

| Mistake | Symptom |
|---|---|
| Using `domains` with a fully static build | Not supported: domains need an on-demand (SSR) build. Do not expect per-domain URLs from static output. |
| Forgetting to set `site` | Absolute URLs are wrong |
| Mixing `domains` and unprefixed default on the same domain | Ambiguous URLs. Give each domain exactly one language. |

---

## 8. Manual Routing and the i18n Middleware

By default Astro installs an i18n middleware that:

1. Returns 404 for URLs starting with an unknown locale-like prefix.
2. Applies fallback redirects/rewrites.
3. Redirects `/` to `/en/` when `redirectToDefaultLocale` applies.

If you need full control (for example, redirect by country, or serve different routes per locale), set `routing: "manual"`:

```js
i18n: { defaultLocale: "en", locales: ["en", "fr"], routing: "manual" }
```

Now compose the building blocks yourself in `src/middleware.ts`. They are exported from `astro:i18n`:

```ts
import { defineMiddleware, sequence } from "astro:middleware";
import { middleware, requestHasLocale, redirectToDefaultLocale, notFound } from "astro:i18n";

const i18n = middleware({
  prefixDefaultLocale: true,
  redirectToDefaultLocale: false,
  fallbackType: "rewrite",
});

const custom = defineMiddleware(async (context, next) => {
  // Example: /docs is language-less and always English
  if (context.url.pathname.startsWith("/docs")) return next();

  if (!requestHasLocale(context)) {
    return redirectToDefaultLocale(context, 302) ?? notFound(context);
  }
  return next();
});

export const onRequest = sequence(custom, i18n);
```

| Export | Purpose |
|---|---|
| `middleware(options)` | Astro's own i18n middleware, configurable (`prefixDefaultLocale`, `redirectToDefaultLocale`, `fallbackType`) |
| `requestHasLocale(context)` | Does the URL contain a configured locale prefix |
| `redirectToDefaultLocale(context, status?)` | Returns a redirect response |
| `notFound(context, response?)` | Returns a 404 response when appropriate |
| `redirectToFallback(context, response)` | Applies the configured fallback |

Manual routing means **you** take responsibility for 404s, fallbacks and redirects. Prefer the built-in routing unless you have a concrete requirement.

---

## 9. Translating UI Strings

Astro does not ship a translation library. A tiny dictionary and a typed helper are enough for most sites.

```ts
// src/i18n/ui.ts
export const languages = { en: "English", fr: "Français", es: "Español" } as const;
export const defaultLang = "en";

export const ui = {
  en: { "nav.home": "Home", "greeting": "Hello" },
  fr: { "nav.home": "Accueil", "greeting": "Bonjour" },
  es: { "nav.home": "Inicio", "greeting": "Hola" },
} as const;

export type Lang = keyof typeof ui;

export function useTranslations(lang: Lang) {
  return (key: keyof (typeof ui)[typeof defaultLang]) =>
    ui[lang][key] ?? ui[defaultLang][key];
}
```

Usage:

```astro
---
import { useTranslations, type Lang } from "../i18n/ui";
const lang = (Astro.currentLocale ?? "en") as Lang;
const t = useTranslations(lang);
---
<html lang={lang}>
  <body><h1>{t("greeting")}</h1></body>
</html>
```

Real result: with `lang = "fr"` the built page contained `<h1>Bonjour</h1>`.

### Typing the key list

Because the keys are read from the **default language** dictionary, TypeScript flags a typo like `t("nav.hom")` and any key missing in the default language. Missing keys in other languages fall back to English at runtime.

### Formatting numbers, dates, plurals

Use the built-in `Intl` APIs with the current locale rather than a library:

```ts
new Intl.NumberFormat("fr", { style: "currency", currency: "EUR" }).format(1234.5); // "1 234,50 €"
new Intl.DateTimeFormat("es", { dateStyle: "long", timeZone: "UTC" }).format(new Date("2026-01-10")); // "10 de enero de 2026"
new Intl.PluralRules("en").select(1); // "one"
```

### Always set `<html lang>` and `dir`

```astro
---
const rtl = ["ar", "he", "fa"].includes(lang);
---
<html lang={lang} dir={rtl ? "rtl" : "ltr"}>
```

### When to reach for a library

| Need | Option |
|---|---|
| Thousands of strings, translators with a TMS | `i18next` or `@lingui` with JSON files |
| ICU message format (plurals, selects) | `intl-messageformat` |
| Only a few dozen strings | The dictionary above |

---

## 10. Translating Content Collections

There is no built-in "translated collection" type. The common patterns:

### Pattern A: one folder per locale inside the same collection

```text
src/content/blog/
  en/hello-astro.md
  fr/hello-astro.md
  es/hello-astro.md
```

```ts
// src/content.config.ts
import { defineCollection } from "astro:content";
import { glob } from "astro/loaders";
import { z } from "astro/zod";

const blog = defineCollection({
  loader: glob({ pattern: "**/*.md", base: "./src/content/blog" }),
  schema: z.object({ title: z.string(), pubDate: z.coerce.date() }),
});
export const collections = { blog };
```

With the `glob` loader the entry `id` becomes `en/hello-astro` (the path without extension). Filter by prefix:

```astro
---
// src/pages/[lang]/blog/index.astro
import { getCollection } from "astro:content";

export function getStaticPaths() {
  return ["en", "fr", "es"].map((lang) => ({ params: { lang } }));
}
const { lang } = Astro.params;
const posts = await getCollection("blog", ({ id }) => id.startsWith(`${lang}/`));
---
<ul>
  {posts.map((p) => <li><a href={`/${lang}/blog/${p.id.split("/")[1]}/`}>{p.data.title}</a></li>)}
</ul>
```

### Pattern B: a `lang` field in the schema

Keep all files flat and add metadata:

```md
---
title: Bonjour Astro
lang: fr
translationKey: hello-astro
pubDate: 2026-01-10
---
```

`translationKey` links the translations of the same post, which lets you build a language switcher on a post page that jumps to the matching translation (or hides languages that have none).

```ts
schema: z.object({
  title: z.string(),
  lang: z.enum(["en", "fr", "es"]),
  translationKey: z.string(),
  pubDate: z.coerce.date(),
})
```

```astro
---
const all = await getCollection("blog");
const translations = all.filter((p) => p.data.translationKey === post.data.translationKey);
---
```

### Pattern C: a separate collection per locale

Useful when schemas differ. Cost: duplicated config. Rarely needed.

| Pattern | Best for | Watch out for |
|---|---|---|
| A: folders | Most blogs and docs | IDs include the locale prefix; strip it when building URLs |
| B: `lang` + `translationKey` | Content mixed in one place, CMS exports | You must filter in every query |
| C: collection per locale | Different schemas per language | Boilerplate |

### Falling back inside a collection query

```ts
export async function getPostsFor(lang: string) {
  const all = await getCollection("blog");
  const localized = all.filter((p) => p.id.startsWith(`${lang}/`));
  if (lang === "en") return localized;
  const have = new Set(localized.map((p) => p.id.split("/")[1]));
  const english = all.filter((p) => p.id.startsWith("en/") && !have.has(p.id.split("/")[1]));
  return [...localized, ...english]; // untranslated posts show up in English
}
```

---

## 11. Meta Tags, Canonical URLs and Open Graph

Meta tags are plain HTML. The convention is to put them in one component used by every layout. This is the exact `SEO.astro` used in the capstone project:

```astro
---
interface Props { title: string; description: string; type: "website" | "article"; noindex: boolean }
const { title, description, type, noindex } = Astro.props;
const canonical = new URL(Astro.url.pathname, Astro.site);
---
<title>{title}</title>
<meta name="description" content={description} />
<link rel="canonical" href={canonical} />
{noindex && <meta name="robots" content="noindex, nofollow" />}
<meta property="og:title" content={title} />
<meta property="og:description" content={description} />
<meta property="og:type" content={type} />
<meta property="og:url" content={canonical} />
<meta name="twitter:card" content="summary" />
```

Real output for the page `/blog/hello-astro/` (extracted with `grep` from the running Node server):

```html
<title>Hello Astro | Surya Notes</title>
<link rel="canonical" href="https://example.com/blog/hello-astro/">
```

### What each tag does

| Tag | Used by | Guideline |
|---|---|---|
| `<title>` | Search results, tabs | Unique per page, about 50-60 characters |
| `meta description` | Search snippets | Unique, about 120-160 characters |
| `link rel="canonical"` | Search engines | Absolute URL of the preferred version |
| `og:title`, `og:description`, `og:image`, `og:url`, `og:type` | Facebook, LinkedIn, Slack, Discord | `og:image` is the most important for click-through |
| `twitter:card` | X/Twitter | `summary_large_image` when you have an image |
| `meta robots` | Crawlers | `noindex` for admin, search results, thank-you pages |
| `lang` on `<html>` | Browsers, screen readers, search engines | Always set |

### The canonical URL: `Astro.url` versus `Astro.site`

`Astro.url` is the URL of the *current request*. During a static build it is based on `site` plus the path. In SSR behind a proxy it may use an internal host, which is why you should build canonicals from `Astro.site` (a fixed value) combined with `Astro.url.pathname`:

```ts
const canonical = new URL(Astro.url.pathname, Astro.site);
```

Querystrings like `?utm_source=x` are dropped this way, which is exactly what you want for a canonical.

### Open Graph images

OG images should be 1200 x 630 pixels. Options:

1. A static image per page in `public/og/` (simplest).
2. One default image from `public/og-default.png`.
3. Generated at build time. For example an endpoint `src/pages/og/[slug].png.ts` that renders SVG to PNG with `satori` and `sharp` (not run here; verify the libraries for your project).

```astro
---
const image = new URL(Astro.props.image ?? "/og-default.png", Astro.site);
---
<meta property="og:image" content={image} />
<meta property="og:image:width" content="1200" />
<meta property="og:image:height" content="630" />
<meta name="twitter:card" content="summary_large_image" />
```

Social crawlers need **absolute** URLs for images. A relative `/og.png` is a common reason for missing previews.

### Common mistakes

| Mistake | Effect |
|---|---|
| Same `<title>` on every page | Search engines may rewrite titles |
| `canonical` missing or relative | Duplicate-content confusion |
| Putting meta tags in the body with a client script | Many crawlers do not run JavaScript; keep tags server-rendered |
| `noindex` on a page that is also listed in the sitemap | Contradictory signals. Filter it out of the sitemap. |

---

## 12. hreflang and Alternate Links

For multilingual sites each page should declare its translations, and each translation must point back (reciprocal links).

A small component that renders one alternate link per locale (and `x-default`):

```astro
---
import { getAbsoluteLocaleUrl } from "astro:i18n";
const { path = "" } = Astro.props;
const locales = ["en", "fr", "es"];
---
{locales.map((l) => <link rel="alternate" hreflang={l} href={getAbsoluteLocaleUrl(l, path)} />)}
<link rel="alternate" hreflang="x-default" href={getAbsoluteLocaleUrl("en", path)} />
```

Rules for hreflang:

- Use the language (and optional region) code: `en`, `fr`, `pt-BR`. Do not use underscores.
- Include a self-reference.
- Add `x-default` for the page that should be shown when no language matches.
- Only link to pages that actually exist (a rewritten fallback page is not a real translation; do not list it).

The sitemap integration can emit the same information for you (section 15). Choose either HTML `<link>` tags or the sitemap, or both, but make sure they agree.

---

## 13. JSON-LD Structured Data

Structured data helps search engines show rich results (article dates, breadcrumbs, FAQs). In Astro you emit it with `set:html` so the JSON is not HTML-escaped:

```astro
---
// src/layouts/PostLayout.astro
const { title, description, pubDate } = Astro.props;
const jsonLd = {
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  headline: title,
  datePublished: pubDate.toISOString(),
  description,
};
---
<script type="application/ld+json" set:html={JSON.stringify(jsonLd)} />
```

Real output:

```html
<script type="application/ld+json">{"@context":"https://schema.org","@type":"BlogPosting","headline":"Hello Astro","datePublished":"2026-01-10T00:00:00.000Z","description":"First post on the capstone blog."}</script>
```

### Escaping `</script>`

If user-controlled text could contain `</script>`, `JSON.stringify` alone is unsafe. Escape the less-than sign:

```ts
const safe = JSON.stringify(jsonLd).replace(/</g, "\\u003c");
```

### Common schema types

| Page | `@type` | Required-ish fields |
|---|---|---|
| Blog post | `BlogPosting` or `Article` | `headline`, `datePublished`, `author`, `image` |
| Home page | `WebSite` (+ `SearchAction`) | `name`, `url` |
| Company | `Organization` | `name`, `url`, `logo` |
| Breadcrumbs | `BreadcrumbList` | `itemListElement` list of `ListItem` |
| Product | `Product` | `name`, `offers`, `image` |
| FAQ | `FAQPage` | `mainEntity` list of questions |

### Typed JSON-LD

```bash
npm i -D schema-dts
```

```ts
import type { BlogPosting, WithContext } from "schema-dts";
const jsonLd: WithContext<BlogPosting> = { "@context": "https://schema.org", "@type": "BlogPosting", headline: title };
```

Validate with Google's Rich Results Test or the Schema Markup Validator (external tools, not run here).

---

## 14. robots.txt and Indexing Control

### Static file

Put `public/robots.txt`:

```text
User-agent: *
Allow: /
Disallow: /admin/

Sitemap: https://example.com/sitemap-index.xml
```

### Generated from config (recommended)

The `site` value changes between environments, so generate the file as an endpoint:

```ts
// src/pages/robots.txt.ts
import type { APIRoute } from "astro";

export const GET: APIRoute = ({ site }) =>
  new Response(
    `User-agent: *\nAllow: /\nDisallow: /admin/\n\nSitemap: ${new URL("sitemap-index.xml", site).href}\n`,
    { headers: { "Content-Type": "text/plain; charset=utf-8" } },
  );
```

Real output of `curl /robots.txt` from the capstone server:

```text
User-agent: *
Allow: /
Disallow: /admin/

Sitemap: https://example.com/sitemap-index.xml
```

### robots.txt is not security

`Disallow` only asks polite crawlers not to crawl. It does not stop access, and it can even advertise the path. Real protection is authentication (see the middleware note). To keep a page **out of the index**, use `<meta name="robots" content="noindex">` or an `X-Robots-Tag` header, and let crawlers fetch the page so they can see it. A page that is blocked in robots.txt cannot be crawled, so its `noindex` is never read.

### Staging sites

Block indexing on preview/staging with an environment check:

```astro
---
const isProd = import.meta.env.PROD && Astro.site?.hostname === "example.com";
---
{!isProd && <meta name="robots" content="noindex, nofollow" />}
```

---

## 15. The Sitemap Integration

Install and enable:

```bash
npx astro add sitemap
```

```js
// astro.config.mjs
import { defineConfig } from "astro/config";
import sitemap from "@astrojs/sitemap";

export default defineConfig({
  site: "https://example.com", // required!
  integrations: [sitemap()],
});
```

It runs at the end of the build (`astro:build:done`) and writes `sitemap-index.xml` plus one or more `sitemap-N.xml` files. The real build line was:

```text
[@astrojs/sitemap] `sitemap-index.xml` created at `dist/client`
```

With the Node adapter the files land in `dist/client`; with a static build they land in `dist`.

### Options

| Option | Type | Purpose |
|---|---|---|
| `filter(page)` | `(string) => boolean` | Exclude URLs (return `false`) |
| `customPages` | `string[]` | Add URLs Astro does not know about (external or SSR routes) |
| `i18n` | `{ defaultLocale, locales: Record<string,string> }` | Add `xhtml:link hreflang` alternates |
| `changefreq`, `priority`, `lastmod` | | Global values (search engines mostly ignore the first two) |
| `serialize(item)` | function | Per-URL customization; return `undefined` to drop one |
| `entryLimit` | number | URLs per sitemap file (default 45000) |
| `filenameBase` | string | Change `sitemap` prefix |
| `customSitemaps` | `string[]` | Extra sitemap URLs to list in the index |
| `xslURL` | string | Style the XML for humans |
| `namespaces` | `{ news, xhtml, image, video }` | Remove unused XML namespaces |
| `chunks` | record of functions | Split by category into separate files |

### Excluding pages

```js
sitemap({
  filter: (page) => !page.includes("/admin") && !page.endsWith("/thank-you/"),
})
```

### i18n alternates

```js
sitemap({
  i18n: { defaultLocale: "en", locales: { en: "en-US", fr: "fr-FR", es: "es-ES" } },
})
```

Real output (shortened) from the build of the i18n sample:

```xml
<url>
  <loc>https://example.com/about/</loc>
  <xhtml:link rel="alternate" hreflang="en-US" href="https://example.com/about/"/>
  <xhtml:link rel="alternate" hreflang="es-ES" href="https://example.com/es/about/"/>
  <xhtml:link rel="alternate" hreflang="fr-FR" href="https://example.com/fr/about/"/>
</url>
```

The keys of `locales` must match your `i18n.locales` folders; the values are the language tags written into `hreflang`.

### Per-URL metadata with serialize

```js
sitemap({
  serialize(item) {
    if (item.url.includes("/blog/")) {
      item.changefreq = "weekly";
      item.lastmod = new Date().toISOString();
    }
    return item;
  },
})
```

`lastmod` should be the real modification date of the content, not the build date, otherwise crawlers learn to ignore it. If your content has an `updatedDate`, read it from the collection inside `serialize` using a prebuilt lookup map.

### SSR pages in the sitemap

The integration only knows about routes that are **prerendered** and the static paths it can compute. Routes with `prerender = false` and dynamic content (for instance `/products/[id]`) are not discovered. Add them with `customPages` or generate a dynamic sitemap endpoint that queries your database:

```ts
// src/pages/sitemap-products.xml.ts
import type { APIRoute } from "astro";
export const prerender = false;

export const GET: APIRoute = async ({ site }) => {
  const products = await fetch("https://api.example.com/products").then((r) => r.json());
  const urls = products.map((p: { slug: string }) => `<url><loc>${new URL(`/products/${p.slug}/`, site)}</loc></url>`);
  return new Response(
    `<?xml version="1.0" encoding="UTF-8"?><urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">${urls.join("")}</urlset>`,
    { headers: { "Content-Type": "application/xml" } },
  );
};
```

Then reference it: `sitemap({ customSitemaps: ["https://example.com/sitemap-products.xml"] })`.

### Real output of the capstone

The capstone excluded `/admin`; the generated `sitemap-0.xml` began:

```xml
<?xml version="1.0" encoding="UTF-8"?><urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9" ...><url><loc>https://example.com/</loc></url><url><loc>https://example.com/blog/</loc></url><url><loc>https://example.com/blog/hello-astro/</loc></url><url><loc>https://example.com/blog/islands-explained/</loc></url><url><loc>https://example.com/contact/</loc></url>...
```

Notice that SSR pages such as `/` and `/contact/` are included: the integration also lists routes that do not need parameters. The draft post (`draft: true`) is absent because it was filtered out of `getStaticPaths`.

### Submitting the sitemap

1. Reference it in `robots.txt` (section 14).
2. Add `<link rel="sitemap" href="/sitemap-index.xml">` in the head.
3. Submit it in Google Search Console and Bing Webmaster Tools (external, not run here).

---

## 16. RSS Feeds with astrojs/rss

Install: `npm i @astrojs/rss` (version 4.0.20 in these notes).

### A minimal feed endpoint

```ts
// src/pages/rss.xml.ts
import rss from "@astrojs/rss";
import { getCollection } from "astro:content";
import type { APIContext } from "astro";

export async function GET(context: APIContext) {
  const posts = (await getCollection("blog", ({ data }) => !data.draft)).sort(
    (a, b) => b.data.pubDate.valueOf() - a.data.pubDate.valueOf(),
  );
  return rss({
    title: "Surya Notes",
    description: "Posts from the capstone blog",
    site: context.site!,
    items: posts.map((p) => ({
      title: p.data.title,
      description: p.data.description,
      pubDate: p.data.pubDate,
      link: `/blog/${p.id}/`,
    })),
  });
}
```

Real output (beginning), from `curl /rss.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?><rss version="2.0"><channel><title>Surya Notes</title><description>Posts from the capstone blog</description><link>https://example.com/</link><item><title>Islands Explained</title><link>https://example.com/blog/islands-explained/</link><guid isPermaLink="true">https://example.com/blog/islands-explained/</guid><description>Why partial hydration matters.</description><pubDate>Tue, 03 Feb 2026 00:00:00 GMT</pubDate></item><item><title>Hello Astro</title>...
```

The `site` option is required and the links are resolved against it. The file name `rss.xml.ts` makes the route `/rss.xml`.

### Item fields

| Field | Notes |
|---|---|
| `title`, `description`, `pubDate`, `link` | Core fields |
| `content` | Full HTML body (must be sanitized HTML) |
| `categories` | `string[]` from tags |
| `author` | An email address per RSS 2.0 |
| `enclosure` | `{ url, length, type }` for podcasts or images |
| `customData` | Raw XML string, for example `<language>fr</language>` |
| `commentsUrl`, `source` | Rarely needed |

Feed-level options: `title`, `description`, `site`, `items`, `xmlns`, `stylesheet` (a local XSL file for human-friendly display), `customData`, `trailingSlash`.

### Full content in the feed

`content` is **not** rendered Markdown automatically. Convert and sanitize:

```bash
npm i sanitize-html markdown-it
npm i -D @types/sanitize-html @types/markdown-it
```

```ts
import sanitizeHtml from "sanitize-html";
import MarkdownIt from "markdown-it";
const parser = new MarkdownIt();

items: posts.map((post) => ({
  title: post.data.title,
  pubDate: post.data.pubDate,
  link: `/blog/${post.id}/`,
  content: sanitizeHtml(parser.render(post.body ?? ""), {
    allowedTags: sanitizeHtml.defaults.allowedTags.concat(["img"]),
  }),
})),
```

Relative image URLs inside `content` will not resolve in feed readers; rewrite them to absolute URLs.

### Feed for pages in `src/pages`

`pagesGlobToRssItems` converts an `import.meta.glob` result of Markdown pages (with frontmatter `title`, `pubDate`, `description`) into feed items:

```ts
import rss, { pagesGlobToRssItems } from "@astrojs/rss";

export async function GET(context) {
  return rss({
    title: "Docs feed",
    description: "Pages",
    site: context.site,
    items: await pagesGlobToRssItems(import.meta.glob("./docs/**/*.md")),
  });
}
```

Prefer content collections for new projects because they validate frontmatter.

### Producing a string for tests: getRssString

`getRssString(options)` returns the XML string without wrapping it in a `Response`. That is handy in unit tests or when you need to post-process the feed.

### One feed per language

```ts
// src/pages/[lang]/rss.xml.ts
export function getStaticPaths() {
  return [{ params: { lang: "en" } }, { params: { lang: "fr" } }];
}
export async function GET({ params, site }) {
  const posts = await getCollection("blog", ({ id }) => id.startsWith(`${params.lang}/`));
  return rss({
    title: `Blog (${params.lang})`,
    description: "...",
    site: site!,
    customData: `<language>${params.lang}</language>`,
    items: posts.map((p) => ({ title: p.data.title, pubDate: p.data.pubDate, link: `/${params.lang}/blog/${p.id.split("/")[1]}/` })),
  });
}
```

### Discovery

Tell browsers and readers where the feed is:

```html
<link rel="alternate" type="application/rss+xml" title="Surya Notes" href="/rss.xml" />
```

### Common mistakes

| Mistake | Fix |
|---|---|
| Forgetting `site` in `astro.config.mjs` so `context.site` is `undefined` | Set `site` |
| Relative links without trailing slash when `trailingSlash: "always"` | Build links with the same format as your pages |
| Putting drafts in the feed | Filter `draft` in `getCollection` |
| Unsanitized `content` | Always use `sanitize-html` for content you do not fully control |
| `pubDate` as a plain string in a non-ISO format | Use a `Date` (use `z.coerce.date()` in the schema) |

---

## 17. Auditing Your SEO

A repeatable checklist using only `curl` and the build output:

```bash
# 1. Title, description, canonical
curl -s http://localhost:4403/blog/hello-astro/ \
  | grep -o '<title>[^<]*</title>\|<link rel="canonical"[^>]*>\|<meta name="description"[^>]*>'

# 2. robots + sitemap
curl -s http://localhost:4403/robots.txt
curl -s http://localhost:4403/sitemap-index.xml

# 3. Headers (status, cache, redirects)
curl -sI http://localhost:4403/fr/about/

# 4. Count pages in the sitemap
curl -s http://localhost:4403/sitemap-0.xml | grep -o '<loc>' | wc -l
```

Checklist:

| Check | Pass condition |
|---|---|
| One `<h1>` per page | Yes |
| `<html lang>` correct for every locale | Yes |
| Every indexable page has a unique title and description | Yes |
| Canonicals are absolute and match the sitemap URL | Yes |
| hreflang alternates are reciprocal | Yes |
| `noindex` pages are not in the sitemap | Yes |
| Images have meaningful `alt` text | Yes |
| 404 page returns HTTP 404 | Yes |
| RSS validates (W3C Feed Validation Service) | Yes |
| Lighthouse SEO score 100 | Yes (see the performance note) |

### Real-world tips

- Keep URLs stable. If you must change one, add a redirect in `astro.config.mjs` `redirects`.
- Pick one `trailingSlash` policy and stick to it; mixed slashes create duplicate URLs. The capstone uses the default and links with a trailing slash.
- Do not hide primary content behind client-only JavaScript. Crawlers can run JS, but it is slower and less reliable.
- Page speed is a ranking signal; Astro's zero-JS default helps (see note 14).

---

## Quick Cheat Sheet

| Task | Code |
|---|---|
| Enable i18n | `i18n: { defaultLocale: "en", locales: ["en","fr"] }` |
| Prefix every language | `routing: { prefixDefaultLocale: true, redirectToDefaultLocale: true }` |
| Fallback | `fallback: { fr: "en" }`, `routing.fallbackType: "rewrite"` or `"redirect"` |
| Several codes per path | `{ path: "english", codes: ["en","en-US"] }` |
| Domain per language | `i18n.domains` + `output: "server"` |
| Manual i18n | `routing: "manual"` and `middleware()` from `astro:i18n` |
| Localized link | `getRelativeLocaleUrl("fr", "about")` |
| Absolute link / hreflang | `getAbsoluteLocaleUrl("fr", "about")` |
| Current language | `Astro.currentLocale` |
| Browser preference (SSR) | `Astro.preferredLocale` |
| Canonical | `new URL(Astro.url.pathname, Astro.site)` |
| JSON-LD | `<script type="application/ld+json" set:html={JSON.stringify(data)} />` |
| Noindex | `<meta name="robots" content="noindex, nofollow">` |
| Sitemap | `integrations: [sitemap({ filter, i18n })]` (needs `site`) |
| RSS | `rss({ title, description, site: context.site, items })` in `rss.xml.ts` |
| Feed as string | `getRssString(options)` |
| Feed discovery | `<link rel="alternate" type="application/rss+xml" href="/rss.xml">` |

---

## Practice Questions

**Q1. With `defaultLocale: "en"`, `locales: ["en", "fr"]` and the default options, which URL is served by `src/pages/fr/about.astro`, and where does the English version live?**

<details><summary>Answer</summary>

`/fr/about/` is the French page. Because `prefixDefaultLocale` is `false` by default, the English version is `src/pages/about.astro` served at `/about/` (no `/en/` prefix).

</details>

**Q2. Why should you use `getRelativeLocaleUrl("fr", "about")` instead of typing `/fr/about/`?**

<details><summary>Answer</summary>

The helper reads your configuration, so it respects `base`, `trailingSlash`, `build.format`, `prefixDefaultLocale` and normalized locale codes. Hard-coded paths silently break when any of those change.

</details>

**Q3. What is the difference between `fallbackType: "redirect"` and `"rewrite"`, and which SEO risk does `"rewrite"` add?**

<details><summary>Answer</summary>

`redirect` sends the visitor to the fallback locale's URL (the URL changes). `rewrite` keeps the requested URL (for example `/fr/about/`) and serves the fallback page's content. With rewrite the same text exists under two URLs, so you should set the canonical URL to the page with the real content to avoid duplicate-content problems.

</details>

**Q4. When are `Astro.preferredLocale` and `Astro.preferredLocaleList` available?**

<details><summary>Answer</summary>

Only on pages rendered on demand (SSR), because they are computed from the request's `Accept-Language` header. They are not available during static prerendering. Both only include locales you declared in `i18n.locales`.

</details>

**Q5. Which constraints apply to `i18n.domains`?**

<details><summary>Answer</summary>

It requires `output: "server"` with an adapter and no prerendered pages, because the host is read at request time. Localized folders still exist under `src/pages/`, locales mapped to a domain get no path prefix, and your proxy must forward the original host (and Astro 7 needs `security.allowedDomains` to trust forwarded hosts). `site` should still be set.

</details>

**Q6. How do you structure a blog collection so each post can exist in several languages, and how do you list only French posts?**

<details><summary>Answer</summary>

Put files in per-locale folders (`src/content/blog/fr/hello.md`) with the `glob` loader; the entry id becomes `fr/hello`. Then call `getCollection("blog", ({ id }) => id.startsWith("fr/"))`. Alternatively add `lang` and `translationKey` to the schema and filter on `data.lang`.

</details>

**Q7. Why compute the canonical URL with `new URL(Astro.url.pathname, Astro.site)` rather than using `Astro.url.href`?**

<details><summary>Answer</summary>

`Astro.url` reflects the incoming request, which can carry query strings or an internal hostname when running behind a proxy. `Astro.site` is the fixed public origin from configuration, and using only `pathname` drops query parameters, producing a stable absolute canonical URL.

</details>

**Q8. How do you output JSON-LD safely in an `.astro` file?**

<details><summary>Answer</summary>

Use `<script type="application/ld+json" set:html={JSON.stringify(data)} />`. `set:html` prevents the JSON from being HTML-escaped. If any value can contain user input, also replace `<` with `<` in the serialized string so a `</script>` sequence cannot close the tag early.

</details>

**Q9. Your sitemap lists `/admin/` pages. How do you fix it, and why is `robots.txt` alone not enough?**

<details><summary>Answer</summary>

Use `sitemap({ filter: (page) => !page.includes("/admin") })` and add `<meta name="robots" content="noindex">` to those pages. `robots.txt` `Disallow` only asks crawlers not to crawl; it does not protect content, and blocked pages cannot show their `noindex` tag. Real protection requires authentication in middleware.

</details>

**Q10. What does the `site` option affect across this note, and what breaks if it is missing?**

<details><summary>Answer</summary>

`site` is the public origin. It is required by `@astrojs/sitemap` and by `rss()` (via `context.site`), it is used by `getAbsoluteLocaleUrl`, and it is what you combine with `Astro.url.pathname` for canonical and Open Graph URLs. Without it the sitemap integration cannot generate URLs, `context.site` is `undefined` (so the RSS `site` value is invalid) and absolute links are wrong.

</details>
