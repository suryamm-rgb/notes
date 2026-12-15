# Next.js Metadata and SEO

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Metadata Is and Why It Matters](#1-what-metadata-is-and-why-it-matters)
2. [The Static metadata Object](#2-the-static-metadata-object)
3. [Dynamic Metadata with generateMetadata](#3-dynamic-metadata-with-generatemetadata)
4. [Title Templates and Merging Rules](#4-title-templates-and-merging-rules)
5. [Open Graph](#5-open-graph)
6. [Twitter Cards](#6-twitter-cards)
7. [Icons and File-Based Metadata](#7-icons-and-file-based-metadata)
8. [Generating Social Images with opengraph-image](#8-generating-social-images-with-opengraph-image)
9. [Canonical URLs and Alternates](#9-canonical-urls-and-alternates)
10. [sitemap.ts](#10-sitemapts)
11. [robots.ts](#11-robotsts)
12. [JSON-LD Structured Data](#12-json-ld-structured-data)
13. [Viewport, Theme Color and Other Settings](#13-viewport-theme-color-and-other-settings)
14. [SEO Checklist](#14-seo-checklist)
15. [Quick Cheat Sheet](#quick-cheat-sheet)
16. [Practice Questions](#practice-questions)

---

## 1. What Metadata Is and Why It Matters

Metadata is information in the `<head>` of an HTML page that describes it: the title, description, social preview data, icons, canonical URL, robots rules. Search engines and social platforms read it to decide how to index and show your page.

In the App Router you do **not** hand-write `<head>` tags. You export a typed `metadata` object or a `generateMetadata` function from a `layout.tsx` or `page.tsx`, and Next.js renders the correct tags on the server.

```tsx
// app/page.tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Home",
  description: "Welcome to my site",
};
```

Rendered output:

```html
<title>Home</title>
<meta name="description" content="Welcome to my site" />
```

### Rules

- Only **Server Components** (layouts and pages) can export `metadata` or `generateMetadata`. A file with `"use client"` cannot.
- You cannot export both `metadata` and `generateMetadata` from the same segment.
- Metadata is streamed. For dynamic pages, the metadata can resolve after the shell, but for crawlers Next.js waits (it detects bots) so the tags are in the initial HTML.
- Next.js dedupes `fetch` calls between `generateMetadata` and the page, so fetching the same data in both is cheap (see the caching note on request memoization).

### Where metadata can be defined

| Location | Applies to |
|---|---|
| `app/layout.tsx` | Whole site (defaults) |
| `app/blog/layout.tsx` | All blog routes |
| `app/blog/[slug]/page.tsx` | That page only |

More specific segments override less specific ones, field by field (details in section 4).

---

## 2. The Static metadata Object

Use the static form when values do not depend on route params or fetched data.

```tsx
// app/layout.tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  metadataBase: new URL("https://example.com"),
  title: "Acme Store",
  description: "Quality products at fair prices.",
  applicationName: "Acme",
  authors: [{ name: "Acme Team", url: "https://example.com/about" }],
  generator: "Next.js",
  keywords: ["shop", "acme", "products"],
  referrer: "origin-when-cross-origin",
  creator: "Acme",
  publisher: "Acme",
  formatDetection: { email: false, address: false, telephone: false },
};
```

### metadataBase

`metadataBase` is the base URL used to resolve **relative** URLs in metadata fields (Open Graph images, canonical, alternates). Set it once in the root layout.

```tsx
metadataBase: new URL(process.env.NEXT_PUBLIC_SITE_URL ?? "http://localhost:3000"),
```

Without it, a relative `openGraph.images` URL triggers a build warning and falls back to `localhost` or the Vercel URL.

### Common fields

| Field | Output |
|---|---|
| `title` | `<title>` |
| `description` | `<meta name="description">` |
| `keywords` | `<meta name="keywords">` (little SEO value today) |
| `robots` | `<meta name="robots">` |
| `alternates` | canonical and hreflang `<link>` tags |
| `openGraph` | `og:*` tags |
| `twitter` | `twitter:*` tags |
| `icons` | `<link rel="icon">` etc. |
| `manifest` | `<link rel="manifest">` |
| `verification` | search console verification tags |
| `category` | `<meta name="category">` |
| `other` | Any custom `<meta name>` |

### robots meta per page

```tsx
export const metadata: Metadata = {
  robots: {
    index: false,
    follow: false,
    nocache: true,
    googleBot: {
      index: false,
      follow: false,
      "max-image-preview": "large",
      "max-snippet": -1,
    },
  },
};
```

Use `index: false` for admin pages, thank-you pages, and internal search results.

### Site verification

```tsx
verification: {
  google: "google-site-verification-code",
  yandex: "yandex-code",
  other: { "msvalidate.01": ["bing-code"] },
},
```

### Custom tags

```tsx
other: {
  "msapplication-TileColor": "#2b5797",
},
```

---

## 3. Dynamic Metadata with generateMetadata

Use `generateMetadata` when metadata depends on route params, search params, or data.

```tsx
// app/blog/[slug]/page.tsx
import type { Metadata } from "next";
import { notFound } from "next/navigation";
import { getPost } from "@/lib/posts";

type Props = {
  params: Promise<{ slug: string }>;
  searchParams: Promise<{ [key: string]: string | string[] | undefined }>;
};

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { slug } = await params; // params is a Promise in Next.js 15
  const post = await getPost(slug);

  if (!post) {
    return { title: "Post not found" };
  }

  return {
    title: post.title,
    description: post.excerpt,
    openGraph: {
      title: post.title,
      description: post.excerpt,
      images: [post.coverImage],
    },
  };
}

export default async function BlogPost({ params }: Props) {
  const { slug } = await params;
  const post = await getPost(slug);
  if (!post) notFound();

  return (
    <article>
      <h1>{post.title}</h1>
      <div dangerouslySetInnerHTML={{ __html: post.html }} />
    </article>
  );
}
```

Key points:

- In Next.js 15, `params` and `searchParams` are **Promises**. You must `await` them.
- `getPost` is called twice (metadata and page). Wrap it with React `cache()` if it uses a database client rather than `fetch`, so the work is deduped per request.

```ts
// lib/posts.ts
import { cache } from "react";
import { db } from "@/lib/db";

export const getPost = cache(async (slug: string) => {
  return db.post.findUnique({ where: { slug } });
});
```

### Accessing parent metadata

The second argument is `parent`, a promise resolving to the metadata inherited from parent segments. Use it to extend rather than replace, for example appending to parent Open Graph images:

```tsx
export async function generateMetadata(
  { params }: Props,
  parent: ResolvingMetadata
): Promise<Metadata> {
  const { slug } = await params;
  const post = await getPost(slug);
  const previousImages = (await parent).openGraph?.images ?? [];

  return {
    title: post?.title,
    openGraph: {
      images: [post?.coverImage ?? "/default-og.png", ...previousImages],
    },
  };
}
```

Import the type: `import type { Metadata, ResolvingMetadata } from "next";`.

### Search params

```tsx
export async function generateMetadata({ searchParams }: Props): Promise<Metadata> {
  const { page } = await searchParams;
  return {
    title: page ? `Products - Page ${page}` : "Products",
    robots: page && Number(page) > 1 ? { index: false } : undefined,
  };
}
```

Reading `searchParams` makes the route dynamically rendered. Use it only when needed.

### Static generation of dynamic routes

Combine with `generateStaticParams` so that metadata is generated at build time:

```tsx
export async function generateStaticParams() {
  const posts = await getAllPosts();
  return posts.map((p) => ({ slug: p.slug }));
}
```

### Errors and not found

- If you call `notFound()` inside `generateMetadata`, Next.js renders the not-found UI and `404` status.
- Throwing a regular error triggers the nearest `error.tsx`.

---

## 4. Title Templates and Merging Rules

Titles can be structured so each page does not repeat the site name.

```tsx
// app/layout.tsx
export const metadata: Metadata = {
  title: {
    template: "%s | Acme Store",
    default: "Acme Store",
  },
};
```

```tsx
// app/products/page.tsx
export const metadata: Metadata = { title: "Products" };
// -> <title>Products | Acme Store</title>
```

- `default` is used when a child does not set a title.
- `template` only applies to **child** segments, not to the segment that defines it. So the root layout's own `title.default` is used for the home page unless `app/page.tsx` sets a title.
- `absolute` bypasses a parent template:

```tsx
export const metadata: Metadata = {
  title: { absolute: "Special Landing Page" },
};
```

### Merging

Metadata objects are merged from the root down to the page, with **shallow** replacement of top-level keys. If a page sets `openGraph`, it replaces the parent's whole `openGraph` object, not individual fields.

```tsx
// layout
export const metadata = {
  title: "Site",
  openGraph: { title: "Site", siteName: "Acme" },
};

// page
export const metadata = {
  openGraph: { title: "Page" },
};
// Result: openGraph is { title: "Page" }; siteName is lost.
```

To avoid this, repeat shared fields, build a shared helper, or use the `parent` argument.

```ts
// lib/seo.ts
import type { Metadata } from "next";

const SITE = { name: "Acme", url: "https://example.com" };

export function buildMetadata(opts: {
  title: string;
  description: string;
  path: string;
  image?: string;
}): Metadata {
  const url = `${SITE.url}${opts.path}`;
  return {
    title: opts.title,
    description: opts.description,
    alternates: { canonical: opts.path },
    openGraph: {
      title: opts.title,
      description: opts.description,
      url,
      siteName: SITE.name,
      images: [opts.image ?? "/og-default.png"],
      type: "website",
    },
    twitter: {
      card: "summary_large_image",
      title: opts.title,
      description: opts.description,
      images: [opts.image ?? "/og-default.png"],
    },
  };
}
```

Pages then call `export const metadata = buildMetadata({...})`.

### Order of evaluation

`generateMetadata` runs from the root layout down; Next.js resolves them in order (so `parent` is available) and then merges. Static `metadata` and `generateMetadata` can be mixed across segments.

---

## 5. Open Graph

Open Graph (OG) tags control link previews on Facebook, LinkedIn, Slack, Discord, WhatsApp, and more.

```tsx
export const metadata: Metadata = {
  openGraph: {
    title: "Acme Store",
    description: "Quality products at fair prices.",
    url: "https://example.com",
    siteName: "Acme",
    locale: "en_US",
    type: "website",
    images: [
      {
        url: "/og.png",           // resolved against metadataBase
        width: 1200,
        height: 630,
        alt: "Acme Store preview",
      },
    ],
  },
};
```

Output:

```html
<meta property="og:title" content="Acme Store" />
<meta property="og:description" content="Quality products at fair prices." />
<meta property="og:url" content="https://example.com" />
<meta property="og:site_name" content="Acme" />
<meta property="og:locale" content="en_US" />
<meta property="og:image" content="https://example.com/og.png" />
<meta property="og:image:width" content="1200" />
<meta property="og:image:height" content="630" />
<meta property="og:type" content="website" />
```

### Article type

```tsx
openGraph: {
  type: "article",
  publishedTime: post.publishedAt.toISOString(),
  modifiedTime: post.updatedAt.toISOString(),
  authors: ["Jane Doe"],
  tags: ["nextjs", "seo"],
},
```

Other types: `website`, `book`, `profile`, `music.song`, `video.movie`, and more.

### Image guidance

- Recommended size: **1200 x 630** (1.91:1), under about 5 MB, JPG or PNG.
- Use absolute URLs after `metadataBase` resolution. Social crawlers do not run JavaScript and need public URLs (a `localhost` image will not appear).
- Keep important content in the center; platforms crop.

### Debugging previews

- Facebook Sharing Debugger, LinkedIn Post Inspector, and the opengraph.xyz site show cached previews and let you rescrape.
- Platforms cache heavily; change the image URL or rescrape after edits.

---

## 6. Twitter Cards

X (Twitter) uses `twitter:*` tags and falls back to OG tags if missing, but explicit tags give you control over the card type.

```tsx
export const metadata: Metadata = {
  twitter: {
    card: "summary_large_image",
    title: "Acme Store",
    description: "Quality products at fair prices.",
    site: "@acme",
    creator: "@janedoe",
    images: ["/og.png"],
  },
};
```

| `card` | Look |
|---|---|
| `summary` | Small square image with text |
| `summary_large_image` | Big banner image above text |
| `player` | Embedded video/audio |
| `app` | App install card |

Next.js also supports a file convention `twitter-image.png` / `twitter-image.tsx` (same API as `opengraph-image`) so that the image can be generated.

---

## 7. Icons and File-Based Metadata

### Special files

Place these in `app/` (or in a segment folder for scoped icons). Next.js adds the correct `<link>` tags automatically.

| File | Purpose |
|---|---|
| `favicon.ico` | Classic favicon (root `app/` only) |
| `icon.png` / `icon.svg` / `icon.ico` / `icon.jpg` | Site icon |
| `apple-icon.png` | iOS home screen icon |
| `opengraph-image.png` | OG image |
| `twitter-image.png` | Twitter card image |
| `manifest.json` / `manifest.ts` | PWA manifest |
| `robots.txt` / `robots.ts` | Robots rules |
| `sitemap.xml` / `sitemap.ts` | Sitemap |

Multiple sizes: `icon1.png`, `icon2.png`, or use a `sizes` hint in a generated icon.

### Config-based icons

```tsx
export const metadata: Metadata = {
  icons: {
    icon: [
      { url: "/icon-32.png", sizes: "32x32", type: "image/png" },
      { url: "/icon.svg", type: "image/svg+xml" },
    ],
    shortcut: "/shortcut-icon.png",
    apple: [{ url: "/apple-icon.png", sizes: "180x180" }],
    other: [{ rel: "mask-icon", url: "/safari-pinned-tab.svg" }],
  },
};
```

File conventions take priority over `metadata.icons` for the same type. Pick one approach to avoid confusion.

### Generated icon

```tsx
// app/icon.tsx
import { ImageResponse } from "next/og";

export const size = { width: 32, height: 32 };
export const contentType = "image/png";

export default function Icon() {
  return new ImageResponse(
    (
      <div
        style={{
          fontSize: 24,
          background: "black",
          color: "white",
          width: "100%",
          height: "100%",
          display: "flex",
          alignItems: "center",
          justifyContent: "center",
        }}
      >
        A
      </div>
    ),
    { ...size }
  );
}
```

### Web app manifest

```ts
// app/manifest.ts
import type { MetadataRoute } from "next";

export default function manifest(): MetadataRoute.Manifest {
  return {
    name: "Acme Store",
    short_name: "Acme",
    description: "Quality products at fair prices.",
    start_url: "/",
    display: "standalone",
    background_color: "#ffffff",
    theme_color: "#2563eb",
    icons: [
      { src: "/icon-192.png", sizes: "192x192", type: "image/png" },
      { src: "/icon-512.png", sizes: "512x512", type: "image/png" },
    ],
  };
}
```

---

## 8. Generating Social Images with opengraph-image

Rather than designing a PNG for every blog post, generate them with JSX using `ImageResponse` from `next/og` (powered by Satori). It runs on the server, supports a subset of CSS (flexbox, no grid), and outputs PNG.

### Static per-route image

Drop `opengraph-image.png` (plus optionally `opengraph-image.alt.txt`) next to a `page.tsx`. Next.js wires `og:image`, width, height, and alt.

### Dynamic per-route image

```tsx
// app/blog/[slug]/opengraph-image.tsx
import { ImageResponse } from "next/og";
import { getPost } from "@/lib/posts";

export const alt = "Blog post cover";
export const size = { width: 1200, height: 630 };
export const contentType = "image/png";

export default async function Image({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;
  const post = await getPost(slug);

  return new ImageResponse(
    (
      <div
        style={{
          width: "100%",
          height: "100%",
          display: "flex",
          flexDirection: "column",
          justifyContent: "space-between",
          padding: 80,
          background: "linear-gradient(135deg, #1e3a8a, #2563eb)",
          color: "white",
        }}
      >
        <div style={{ fontSize: 32, opacity: 0.8 }}>Acme Blog</div>
        <div style={{ fontSize: 72, fontWeight: 700, lineHeight: 1.1 }}>
          {post?.title ?? "Not found"}
        </div>
        <div style={{ fontSize: 28 }}>{post?.author}</div>
      </div>
    ),
    { ...size }
  );
}
```

Next.js picks up the exported `alt`, `size`, and `contentType` and writes the right meta tags. No `metadata.openGraph.images` is needed.

### Custom fonts

```tsx
const font = await fetch(new URL("./Inter-Bold.ttf", import.meta.url)).then((r) => r.arrayBuffer());

return new ImageResponse(<div style={{ fontFamily: "Inter" }}>...</div>, {
  ...size,
  fonts: [{ name: "Inter", data: font, style: "normal", weight: 700 }],
});
```

### Limits

- Only flexbox layout and a CSS subset (no `display: grid`).
- Bundle size limit (about 500 KB including fonts and images) for the generated function.
- Use `<img>` with absolute URL or data URL inside `ImageResponse`, not `next/image`.
- Generated images are statically cached at build time unless they use dynamic APIs.

### Same API for Twitter

A `twitter-image.tsx` file works identically.

---

## 9. Canonical URLs and Alternates

A canonical URL tells search engines which URL is the main version when the same content is reachable from several (query strings, trailing slashes, tracking parameters, pagination).

```tsx
export const metadata: Metadata = {
  alternates: {
    canonical: "/products/shoes", // resolved against metadataBase
  },
};
```

Output: `<link rel="canonical" href="https://example.com/products/shoes" />`

### Dynamic canonical

```tsx
export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { slug } = await params;
  return { alternates: { canonical: `/blog/${slug}` } };
}
```

Using the path from params (without the query string) naturally strips `?utm_source=...` variants.

### Language alternates (hreflang)

```tsx
alternates: {
  canonical: "https://example.com/en",
  languages: {
    "en-US": "https://example.com/en",
    "de-DE": "https://example.com/de",
    "x-default": "https://example.com/en",
  },
},
```

### Other alternates

```tsx
alternates: {
  types: {
    "application/rss+xml": "https://example.com/rss.xml",
  },
},
```

### Rules of thumb

- Every indexable page should have a self-referencing canonical.
- Canonical must point to a 200-status, indexable URL.
- Do not canonicalize paginated pages to page 1 (each page is its own canonical).
- Use one trailing-slash policy (`trailingSlash` in `next.config.ts`, see note 15) and keep canonical consistent with it.

---

## 10. sitemap.ts

A sitemap lists URLs you want crawled. Create `app/sitemap.ts` and return an array; Next.js serves `/sitemap.xml`.

```ts
// app/sitemap.ts
import type { MetadataRoute } from "next";
import { getAllPosts } from "@/lib/posts";

const BASE = "https://example.com";

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const posts = await getAllPosts();

  const postEntries = posts.map((post) => ({
    url: `${BASE}/blog/${post.slug}`,
    lastModified: post.updatedAt,
    changeFrequency: "weekly" as const,
    priority: 0.7,
  }));

  return [
    { url: BASE, lastModified: new Date(), changeFrequency: "daily", priority: 1 },
    { url: `${BASE}/about`, lastModified: new Date("2025-01-01"), priority: 0.5 },
    ...postEntries,
  ];
}
```

Notes:

- `lastModified` is the signal Google actually uses; `changeFrequency` and `priority` are largely ignored but harmless.
- A sitemap is limited to 50,000 URLs or 50 MB. For more, use `generateSitemaps`:

```ts
export async function generateSitemaps() {
  // returns e.g. [{ id: 0 }, { id: 1 }, ...]
  const total = await countProducts();
  const pages = Math.ceil(total / 50000);
  return Array.from({ length: pages }, (_, i) => ({ id: i }));
}

export default async function sitemap({ id }: { id: string }): Promise<MetadataRoute.Sitemap> {
  const index = Number(id); // in Next.js 15 id is a string (it became a Promise in Next.js 16)
  const products = await getProducts({ offset: index * 50000, limit: 50000 });
  return products.map((p) => ({
    url: `${BASE}/product/${p.id}`,
    lastModified: p.updatedAt,
  }));
}
```

In Next.js 15 the `id` argument is a plain `string` (in later versions it became a Promise). Check your version.

- Image and alternate-language entries are supported:

```ts
{
  url: `${BASE}/en/about`,
  alternates: { languages: { de: `${BASE}/de/about` } },
  images: [`${BASE}/about.jpg`],
}
```

- Sitemaps are cached by default. To refresh, add `export const revalidate = 3600;` or make it dynamic.
- Submit the sitemap in Google Search Console and reference it in `robots.ts`.
- Only list canonical, indexable, 200-status URLs.

---

## 11. robots.ts

`app/robots.ts` generates `/robots.txt`.

```ts
// app/robots.ts
import type { MetadataRoute } from "next";

export default function robots(): MetadataRoute.Robots {
  const base = "https://example.com";

  return {
    rules: [
      {
        userAgent: "*",
        allow: "/",
        disallow: ["/admin/", "/api/", "/cart", "/checkout"],
      },
      {
        userAgent: "GPTBot",
        disallow: "/",
      },
    ],
    sitemap: `${base}/sitemap.xml`,
    host: base,
  };
}
```

Output:

```
User-Agent: *
Allow: /
Disallow: /admin/
Disallow: /api/
...
Sitemap: https://example.com/sitemap.xml
```

### Block everything in non-production

```ts
export default function robots(): MetadataRoute.Robots {
  if (process.env.VERCEL_ENV !== "production") {
    return { rules: { userAgent: "*", disallow: "/" } };
  }
  return { rules: { userAgent: "*", allow: "/" }, sitemap: "https://example.com/sitemap.xml" };
}
```

### Important distinction

`robots.txt` controls **crawling**, not **indexing**. A disallowed URL can still appear in results if other sites link to it. To keep a page out of search, allow crawling and use `robots: { index: false }` in metadata (a `noindex` meta tag), or an `X-Robots-Tag` header. If you disallow the URL, the crawler never sees the `noindex` tag.

---

## 12. JSON-LD Structured Data

JSON-LD is a script of structured data (schema.org) that helps search engines show rich results: article cards, product prices and ratings, breadcrumbs, FAQs.

Next.js has no metadata field for it. Render a `<script type="application/ld+json">` in the page component.

```tsx
// app/blog/[slug]/page.tsx
import type { BlogPosting, WithContext } from "schema-dts";

export default async function Page({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const post = await getPost(slug);
  if (!post) notFound();

  const jsonLd: WithContext<BlogPosting> = {
    "@context": "https://schema.org",
    "@type": "BlogPosting",
    headline: post.title,
    description: post.excerpt,
    image: post.coverImage,
    datePublished: post.publishedAt.toISOString(),
    dateModified: post.updatedAt.toISOString(),
    author: { "@type": "Person", name: post.author },
  };

  return (
    <article>
      <script
        type="application/ld+json"
        dangerouslySetInnerHTML={{
          __html: JSON.stringify(jsonLd).replace(/</g, "\\u003c"),
        }}
      />
      <h1>{post.title}</h1>
    </article>
  );
}
```

Details:

- `.replace(/</g, "\\u003c")` prevents XSS if any field contains `</script>`. Always sanitize like this because `dangerouslySetInnerHTML` is used.
- `schema-dts` (`npm i -D schema-dts`) gives TypeScript types for schema.org.
- Place the script in the page body; Google reads it anywhere in the document.

### Common schema types

| Type | Use |
|---|---|
| `Organization` | Site-wide, in the root layout |
| `WebSite` | With `potentialAction` for sitelinks search box |
| `Article` / `BlogPosting` | Posts |
| `Product` + `Offer` + `AggregateRating` | Ecommerce |
| `BreadcrumbList` | Breadcrumb trails |
| `FAQPage` | FAQ rich results (limited availability) |
| `LocalBusiness` | Physical businesses |

### Product example

```tsx
const jsonLd = {
  "@context": "https://schema.org",
  "@type": "Product",
  name: product.name,
  image: product.images,
  description: product.description,
  sku: product.sku,
  offers: {
    "@type": "Offer",
    price: product.price,
    priceCurrency: "USD",
    availability: "https://schema.org/InStock",
    url: `https://example.com/product/${product.slug}`,
  },
};
```

### Reusable component

```tsx
// components/JsonLd.tsx
export function JsonLd({ data }: { data: Record<string, unknown> }) {
  return (
    <script
      type="application/ld+json"
      dangerouslySetInnerHTML={{ __html: JSON.stringify(data).replace(/</g, "\\u003c") }}
    />
  );
}
```

Validate with Google's Rich Results Test and the Schema Markup Validator.

---

## 13. Viewport, Theme Color and Other Settings

Since Next.js 14 viewport settings moved out of `metadata` into a separate `viewport` export (the old fields in `metadata` produce warnings).

```tsx
// app/layout.tsx
import type { Viewport } from "next";

export const viewport: Viewport = {
  width: "device-width",
  initialScale: 1,
  maximumScale: 5,
  themeColor: [
    { media: "(prefers-color-scheme: light)", color: "#ffffff" },
    { media: "(prefers-color-scheme: dark)", color: "#0b0b0c" },
  ],
  colorScheme: "light dark",
};
```

Dynamic version:

```tsx
export function generateViewport({ params }: Props): Viewport {
  return { themeColor: "#2563eb" };
}
```

Avoid `userScalable: false`; it hurts accessibility.

### The `lang` attribute

```tsx
<html lang="en">
```

Set the correct language on `<html>` in the root layout. It affects SEO, accessibility and translation prompts.

### Streaming metadata

For pages that fetch slowly in `generateMetadata`, Next.js can stream metadata into `<body>` for regular users while sending it in `<head>` for crawlers. This is automatic (configurable with `htmlLimitedBots` in `next.config.ts`). You do not need to do anything, but you should not rely on `document.title` being present in the very first chunk for browsers.

### Internationalized routes

For multi-language sites, use `alternates.languages` (section 9) and one sitemap that lists alternates.

---

## 14. SEO Checklist

### Technical

- [ ] `metadataBase` set in the root layout.
- [ ] Unique `title` and `description` per page (title about 50-60 characters, description about 120-160).
- [ ] Title template in root layout.
- [ ] Self-referencing canonical on indexable pages.
- [ ] `robots.ts` and `sitemap.ts` in place, sitemap linked from robots.
- [ ] Non-production environments blocked.
- [ ] Correct HTTP status codes: `notFound()` returns 404; permanent redirects use 308 (`redirects` config).
- [ ] HTTPS everywhere, one canonical host (www vs non-www redirect).
- [ ] `lang` attribute set.
- [ ] No `noindex` accidentally left on in production.

### Content and markup

- [ ] One `<h1>` per page, logical heading order.
- [ ] Semantic HTML (`<nav>`, `<main>`, `<article>`).
- [ ] Descriptive link text and `alt` text on images.
- [ ] Content rendered on the server (Server Components) so crawlers see it without running JS.
- [ ] Structured data (JSON-LD) for articles, products, breadcrumbs, organization.

### Social

- [ ] OG and Twitter tags with a 1200x630 image.
- [ ] Preview checked in a sharing debugger.

### Performance (Core Web Vitals)

- [ ] LCP image uses `priority` (note 10).
- [ ] Fonts through `next/font` to prevent CLS.
- [ ] Third-party scripts deferred with `next/script`.
- [ ] Pages cached or statically generated where possible.

### Monitoring

- [ ] Google Search Console verified and sitemap submitted.
- [ ] Lighthouse and PageSpeed Insights checked.
- [ ] Track 404s and soft-404s.

### Common mistakes

1. Using `"use client"` on the page and then wondering why `metadata` is rejected.
2. Forgetting `await params` in Next.js 15 and getting a type error or warning.
3. Relative OG image URLs without `metadataBase`.
4. Disallowing a page in `robots.txt` while also adding `noindex` (crawler cannot see the tag).
5. Overriding `openGraph` in a page and unintentionally dropping parent fields (shallow merge).
6. Duplicate titles across hundreds of dynamic pages.

---

## Quick Cheat Sheet

| Need | Snippet |
|---|---|
| Static metadata | `export const metadata: Metadata = { title, description }` |
| Dynamic metadata | `export async function generateMetadata({ params }: Props)` with `await params` |
| Base URL | `metadataBase: new URL("https://example.com")` |
| Title template | `title: { template: "%s \| Site", default: "Site" }` |
| Skip template | `title: { absolute: "..." }` |
| Open Graph | `openGraph: { title, description, url, images: [{ url, width: 1200, height: 630 }] }` |
| Twitter | `twitter: { card: "summary_large_image", images: [...] }` |
| Canonical | `alternates: { canonical: "/path" }` |
| hreflang | `alternates: { languages: { "de-DE": "..." } }` |
| Noindex | `robots: { index: false, follow: false }` |
| Icons | `app/icon.png`, `app/apple-icon.png`, `app/favicon.ico` |
| Generated OG | `app/.../opengraph-image.tsx` exporting `size`, `contentType`, default `ImageResponse` |
| Sitemap | `app/sitemap.ts` returns `MetadataRoute.Sitemap` |
| Robots | `app/robots.ts` returns `MetadataRoute.Robots` |
| Manifest | `app/manifest.ts` returns `MetadataRoute.Manifest` |
| JSON-LD | `<script type="application/ld+json" dangerouslySetInnerHTML=... />` with `<` escaped |
| Viewport | `export const viewport: Viewport = { themeColor: "#fff" }` |
| Share parent | `generateMetadata(props, parent: ResolvingMetadata)` |

Remember: metadata lives only in Server Components; merging is shallow by top-level key; `robots.txt` stops crawling, `noindex` stops indexing.

---

## Practice Questions

**1. Why can't a Client Component export `metadata`?**

<details>
<summary>Answer</summary>

Metadata is resolved on the server while building the HTML head. Only Server Components (layouts and pages without `"use client"`) can export `metadata` or `generateMetadata`. If you need interactivity, split it into a client child component and keep the page as a Server Component.
</details>

**2. In Next.js 15, what is different about the arguments of `generateMetadata`?**

<details>
<summary>Answer</summary>

`params` and `searchParams` are Promises and must be awaited (`const { slug } = await params`). The type becomes `params: Promise<{ slug: string }>`.
</details>

**3. What does `metadataBase` do?**

<details>
<summary>Answer</summary>

It provides the base URL used to turn relative URLs in metadata (Open Graph images, canonical, alternates) into absolute URLs. Without it Next.js warns and falls back to a default host, which breaks social previews.
</details>

**4. Given a root layout with `title: { template: "%s | Acme", default: "Acme" }` and a page with `title: "Pricing"`, what is the final title? What if the page uses `absolute`?**

<details>
<summary>Answer</summary>

`Pricing | Acme`. With `title: { absolute: "Pricing" }` the template is bypassed and the title is just `Pricing`. Note the template does not apply to the segment that defines it.
</details>

**5. A layout sets `openGraph: { siteName: "Acme", title: "Site" }` and a page sets `openGraph: { title: "Page" }`. What is the result and how do you avoid losing `siteName`?**

<details>
<summary>Answer</summary>

Merging is shallow by top-level key, so the page's `openGraph` replaces the parent's whole object and `siteName` disappears. Repeat the shared fields, create a helper that builds the full object, or read the parent metadata through the `parent` argument of `generateMetadata`.
</details>

**6. How do you create a different social image for every blog post without designing files manually?**

<details>
<summary>Answer</summary>

Add `opengraph-image.tsx` in the dynamic route folder, export `size`, `alt`, `contentType`, and a default function that returns `new ImageResponse(<jsx />, size)` using the post data from `params`. Next.js adds the OG tags automatically.
</details>

**7. What is the difference between `robots.txt` disallow and a `noindex` meta tag?**

<details>
<summary>Answer</summary>

Disallow prevents crawling, but the URL may still be indexed from external links (without a snippet). `noindex` prevents indexing but the page must be crawlable so the crawler can see the tag. Do not combine them if you want the noindex to be honored.
</details>

**8. How do you add JSON-LD safely in the App Router?**

<details>
<summary>Answer</summary>

Render a `<script type="application/ld+json">` in a Server Component with `dangerouslySetInnerHTML={{ __html: JSON.stringify(data).replace(/</g, "\\u003c") }}`. The replacement prevents script injection when any value contains `</script>`. `schema-dts` provides types.
</details>

**9. How can a sitemap handle more than 50,000 URLs?**

<details>
<summary>Answer</summary>

Export `generateSitemaps` from `app/sitemap.ts` returning a list of ids; the default function receives each id and returns that slice of URLs. Next.js serves multiple sitemap files such as `/sitemap/0.xml`, `/sitemap/1.xml`.
</details>

**10. Where do viewport and theme color settings go in modern Next.js and why?**

<details>
<summary>Answer</summary>

In a separate `viewport` export (or `generateViewport`) of type `Viewport`, not in `metadata`. They were separated because they are applied differently and need to be resolved earlier; the old fields in `metadata` are deprecated and cause build warnings.
</details>
