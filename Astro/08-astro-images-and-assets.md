# Astro Images and Assets

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Where Assets Live public vs src](#1-where-assets-live-public-vs-src)
2. [The Image Component](#2-the-image-component)
3. [Image Props Formats Quality and Priority](#3-image-props-formats-quality-and-priority)
4. [The Picture Component](#4-the-picture-component)
5. [Responsive Images and the layout Option](#5-responsive-images-and-the-layout-option)
6. [getImage for Custom Markup](#6-getimage-for-custom-markup)
7. [Remote Images and Allowed Domains](#7-remote-images-and-allowed-domains)
8. [The Image Service and Sharp](#8-the-image-service-and-sharp)
9. [Images in SSR and the image Endpoint](#9-images-in-ssr-and-the-image-endpoint)
10. [SVG Files and SVG Components](#10-svg-files-and-svg-components)
11. [Images in Markdown MDX and Content Collections](#11-images-in-markdown-mdx-and-content-collections)
12. [Fonts](#12-fonts)
13. [Open Graph and Social Images](#13-open-graph-and-social-images)
14. [CDNs and Hosting Image Services](#14-cdns-and-hosting-image-services)
15. [Performance Checklist and Common Mistakes](#15-performance-checklist-and-common-mistakes)
16. [Quick Cheat Sheet](#quick-cheat-sheet)
17. [Practice Questions](#practice-questions)

---

> **Version notes.** Checked against **astro 7.5.2**, which needs **Node 22.23.4 or newer** (Node 22.22.3 was rejected by the CLI, Node 24 worked). The unified image pipeline (`astro:assets`) has been stable for years. Features and the version that introduced them (taken from the config reference in the installed package): `image.domains` and `image.remotePatterns` 2.10.10, responsive images (`layout`, `image.layout`, `breakpoints`) 5.10.0, `image.service.config.kernel` 5.17.0, the built-in Fonts API (`fonts` config and `<Font />`) 6.0.0, per-format Sharp encoder options 6.1.0, experimental `svgOptimizer` 6.2.0, `image.dangerouslyProcessSVG` 6.3.0, separate `build` and `runtime` image services 7.4.0. Outdated advice to ignore: the `@astrojs/image` integration (removed in Astro 3), and `experimental.assets`/`experimental.responsiveImages` flags (responsive images are now a normal option).

---

## 1. Where Assets Live public vs src

Astro has two places for static files and they behave very differently.

| Folder | Processed by Astro? | URL | Best for |
|---|---|---|---|
| `public/` | No. Copied as-is | `/logo.png` (stable, no hash) | `robots.txt`, `favicon.ico`, files that must keep their name, huge PDFs, images referenced from outside |
| `src/assets/` (or any folder in `src/`) | Yes. Optimised, hashed, bundled | `/_astro/hero.F06zywb-.png` after build | Images used by pages and components |

### Why prefer src/assets

- The image dimensions are known at build time, so Astro adds `width` and `height` automatically and prevents layout shift.
- Images are converted to modern formats (WebP by default), resized and compressed.
- File names get content hashes, so you can cache them forever (`cache-control: public, max-age=31536000` was returned by the real image endpoint).
- A missing file is a build error instead of a silent 404.

### Basic usage of each

```astro
---
import hero from '../assets/hero.png'; // processed
---
<!-- Plain tag, no optimisation: works with both -->
<img src={hero.src} width={hero.width} height={hero.height} alt="Hero" />

<!-- public/ file: use an absolute path, never import it -->
<img src="/pub.png" alt="From public" />
```

An import of an image returns an **ImageMetadata object**, not a string:

```ts
// shape of: import hero from '../assets/hero.png'
{ src: '/_astro/hero.F06zywb-.png', width: 1200, height: 800, format: 'png' }
```

In the scratch project, printing `{w: hero.width, h: hero.height, f: hero.format}` gave `{"w":1200,"h":800,"f":"png"}`.

### Plain CSS background images

For CSS, put the image in `src/` and reference it from a `<style>` block; Vite rewrites the URL:

```astro
<style>
  .banner { background-image: url('../assets/hero.png'); }
</style>
```

CSS backgrounds are **not** resized or converted to WebP by the Astro image pipeline. For responsive art, prefer `<Picture>` or `getImage()` and apply the URL with a CSS variable.

### Path aliases

Add an alias in `tsconfig.json` to avoid long relative paths:

```json
{
  "extends": "astro/tsconfigs/strict",
  "compilerOptions": {
    "baseUrl": ".",
    "paths": { "@assets/*": ["src/assets/*"] }
  }
}
```

```astro
---
import hero from '@assets/hero.png';
---
```

### Common mistakes

- Using a string path to `src/assets/...` in an `<img>`: the file is not served at that path. Import it.
- Putting every image in `public/` and losing optimisation.
- Importing from `public/`. Files there are referenced by URL only.

---

## 2. The Image Component

`<Image />` from `astro:assets` is the default way to show an image. It generates an optimised file and an `<img>` tag with correct attributes.

```astro
---
import { Image } from 'astro:assets';
import hero from '../assets/hero.png';
---
<Image src={hero} alt="A blue hero banner" width={600} />
```

What you get depends on whether the page is prerendered or rendered on demand.

### Real output: prerendered page

The scratch project built a static page with two `<Image>` elements (`width={300}`, one with `format="avif"` and `quality={50}`). The build log and result:

```bash
generating optimized images
  ▶ /_astro/hero.F06zywb-_1PsJ0d.webp (before: 13kB, after: 0kB) (+90ms) (1/2)
  ▶ /_astro/hero.F06zywb-_21yln0.avif (before: 13kB, after: 0kB) (+22ms) (2/2)
```

```html
<img src="/_astro/hero.F06zywb-_1PsJ0d.webp" alt="h" loading="lazy" decoding="async" width="300" height="200">
```

Observations: the output is **WebP by default** (the type definitions say "Defaults to `webp`"), the height 200 was computed from the 1200 by 800 source aspect ratio, and the attributes `loading="lazy"` and `decoding="async"` were added for you. The "0kB" is only because the test image is a flat colour.

### Real output: on-demand (SSR) page

On a server-rendered page the optimised image is produced on request by the `/_image` endpoint:

```html
<img src="/_image?href=%2F_astro%2Fhero.F06zywb-.png&w=600&h=400&f=webp&fit=cover&position=center" ... width="600" height="400">
```

Requesting that URL returned `HTTP/1.1 200 OK`, `content-type: image/webp`, `cache-control: public, max-age=31536000` and an `etag`.

### Required attributes

| Source | `alt` | `width`/`height` |
|---|---|---|
| Local import | Required | Optional (taken from the file) |
| Remote URL or `public/` string | Required | Required, unless `inferSize` is used for remote |

`alt` is mandatory. Use `alt=""` for decorative images, and write real descriptions for informative ones.

### Passing other attributes

Everything else flows to the `<img>` element:

```astro
<Image
  src={hero}
  alt="Hero"
  width={800}
  class="rounded shadow"
  id="main-hero"
  data-testid="hero"
  style={{ aspectRatio: '3 / 2' }}
/>
```

### Common mistakes

- Omitting `alt` produces a build error.
- Asking for a `width` larger than the source and expecting extra detail. Request sizes your source can actually deliver (responsive `srcset` lists are filtered by the source size, see section 5).
- Forgetting `priority` on the main hero image (next section), which stays lazy.

---

## 3. Image Props Formats Quality and Priority

The prop names below come from the installed type definitions (`LocalImageProps` and `RemoteImageProps` in `astro/dist/assets/types.d.ts`).

| Prop | Type | Meaning |
|---|---|---|
| `src` | `ImageMetadata`, string, or dynamic import promise | The image |
| `alt` | string | Required alternative text |
| `width`, `height` | number | Output size in pixels; if one is given the other follows the aspect ratio |
| `format` | `'webp'` default, `'avif'`, `'png'`, `'jpeg'`, `'svg'`... | Output format |
| `quality` | number 0 to 100, or `'low'`, `'mid'`, `'high'`, `'max'` | Service-specific quality |
| `widths` | `number[]` | Build a `srcset` with these widths (use with `sizes`) |
| `densities` | `(number or '2x')[]` | Build a `srcset` for pixel densities (cannot be combined with `widths`) |
| `sizes` | string | The `sizes` attribute for the `srcset` |
| `priority` | boolean | Load eagerly: `loading="eager"`, `decoding="sync"`, `fetchpriority="high"` |
| `fit` | `cover` default, `contain`, `fill`, `none`, `scale-down` | How to crop or fit when both dimensions are given |
| `position` | string like `center top` | Crop anchor, like CSS `object-position` |
| `background` | colour | Background when converting transparent images to JPEG |
| `layout` | `constrained`, `fixed`, `full-width`, `none` | Responsive mode (section 5) |
| `inferSize` | boolean (remote) | Fetch the file to detect its size |

### priority for the largest contentful paint image

Verified output of `<Image src={hero} alt="prio" width={200} priority />`:

```html
<img src="/_astro/hero.F06zywb-_ZSPEeL.webp" alt="prio" loading="eager" decoding="sync" fetchpriority="high" width="200" height="133">
```

Use `priority` on **one** above-the-fold image per page, usually the hero. Everything else stays `loading="lazy"`.

### Choosing widths and densities

```astro
<!-- Retina-friendly fixed-size avatar -->
<Image src={avatar} alt="Ana" width={96} height={96} densities={[1.5, 2]} />

<!-- Fluid image with a srcset the browser chooses from -->
<Image
  src={cover}
  alt="Cover"
  width={1200}
  widths={[400, 800, 1200]}
  sizes="(max-width: 800px) 100vw, 800px"
/>
```

`widths` and `densities` are mutually exclusive (the types make one `never` when the other is present).

### Formats compared

| Format | Strength | Caution |
|---|---|---|
| `webp` (default) | Good compression, universal support | Slightly larger than AVIF |
| `avif` | Best compression | Slow to encode, so builds take longer with many images |
| `jpeg` | Photos, universal | No transparency (use `background`) |
| `png` | Lossless, transparency | Large for photos |

### Common mistakes

- Setting `quality={100}` hoping for better output. File size explodes with almost no visible gain. Start around 70 to 80.
- Using `widths` without a correct `sizes`, so browsers download the biggest candidate.
- Confusing `format` with the source type. A PNG source is converted to WebP unless you pass `format="png"`.

---

## 4. The Picture Component

`<Picture />` generates a `<picture>` element with several `<source>` tags so browsers choose the best format, while keeping a universal fallback.

```astro
---
import { Picture } from 'astro:assets';
import hero from '../assets/hero.png';
---
<Picture
  src={hero}
  formats={['avif', 'webp']}
  alt="Hero"
  widths={[300, 600]}
  sizes="(max-width: 600px) 300px, 600px"
/>
```

Real output (shortened, URLs decoded):

```html
<picture>
  <source srcset="/_image?href=...hero.png&w=300&h=200&f=avif ... 300w, ...&w=600&h=400&f=avif ... 600w" type="image/avif" sizes="(max-width: 600px) 300px, 600px">
  <source srcset="...&w=300&h=200&f=webp ... 300w, ...&w=600&h=400&f=webp ... 600w" type="image/webp" sizes="...">
  <img src="/_image?href=...&w=1200&h=800&f=png" srcset="...f=png 300w, ...f=png 600w" alt="p" loading="lazy" decoding="async" ...>
</picture>
```

Key points seen in the output:

- `formats={['avif', 'webp']}` produced one `<source>` per format, in that order, so the browser picks the first it supports.
- The fallback `<img>` was PNG. In the component source the default fallback is `png`, except for GIF, SVG and JPEG sources, which keep their original format. Override with `fallbackFormat="jpeg"` (or `"webp"` for a smaller fallback).
- Attributes for the inner `<img>` go through `pictureAttributes` for the `<picture>` and the normal props for the `<img>`.

### Props specific to Picture

| Prop | Purpose |
|---|---|
| `formats` | Array of output formats for the `<source>` elements (default `['webp']`) |
| `fallbackFormat` | Format of the `<img>` fallback |
| `pictureAttributes` | Attributes for the `<picture>` wrapper (for example `class`) |

### Art direction (different crops per breakpoint)

Astro's `<Picture>` handles formats and sizes, not different crops. For true art direction write the markup with `getImage()` (next section):

```astro
---
import { getImage } from 'astro:assets';
import wide from '../assets/hero-wide.jpg';
import tall from '../assets/hero-tall.jpg';

const desktop = await getImage({ src: wide, width: 1400, format: 'webp' });
const mobile = await getImage({ src: tall, width: 700, format: 'webp' });
---
<picture>
  <source media="(min-width: 800px)" srcset={desktop.src} />
  <img src={mobile.src} alt="Mountains" width={mobile.attributes.width} height={mobile.attributes.height} />
</picture>
```

### When to choose Picture or Image

| Situation | Use |
|---|---|
| Single format is fine (WebP is supported by every current browser) | `<Image />` |
| You want AVIF with a WebP or PNG fallback | `<Picture />` |
| Different crops at different breakpoints | `getImage()` with `<picture>` |

### Common mistakes

- Generating AVIF for hundreds of images in a static build and then being surprised by long build times. Limit AVIF to important images, or let the service do it at request time (SSR).
- Forgetting the `sizes` attribute together with `widths`.

---

## 5. Responsive Images and the layout Option

Since Astro 5.10 the image components can output responsive `srcset` and `sizes` for you. Turn it on with the `layout` prop or globally in config.

```js
// astro.config.mjs
import { defineConfig } from 'astro/config';

export default defineConfig({
  image: {
    layout: 'constrained',   // default layout for all images
    responsiveStyles: true,  // inject the small global stylesheet
    objectFit: 'cover',      // default fit
    objectPosition: 'center',
    // breakpoints: [640, 750, 828, 1080, 1280, 1668, 2048, 2560],
  },
});
```

### The layouts

| `layout` | Behaviour |
|---|---|
| `constrained` | Scales down to fit its container but never exceeds the given width. The usual choice for content images |
| `full-width` | Always fills the container width, even beyond its natural size |
| `fixed` | Keeps exactly the given dimensions; a `srcset` of densities is generated |
| `none` | Disable responsive behaviour for this image |

### Real output with `layout: 'constrained'`

The scratch project enabled it in config and rendered `<Image src={hero} alt="hero" width={600} />`:

```html
<img src="/_image?href=...&w=600&h=400&f=webp&fit=cover&position=center"
     srcset="...w=600&h=400 600w, ...w=640&h=427 640w, ...w=750&h=500 750w, ...w=828&h=552 828w, ...w=1080&h=720 1080w, ...w=1200&h=800 1200w"
     alt="hero" loading="lazy" decoding="async"
     sizes="(min-width: 600px) 600px, 100vw"
     data-astro-image="constrained" data-astro-image-fit="cover" data-astro-image-pos="center"
     width="600" height="400">
```

Notes:

- The `srcset` list came from the configured breakpoints, **filtered by the source size** (nothing wider than the 1200 px original).
- The `sizes` attribute was generated as `(min-width: 600px) 600px, 100vw`.
- `data-astro-image*` attributes drive the injected CSS: the page also contained an `@layer astro.images { ... }` block with rules such as `:where([data-astro-image]){height:auto}`, `:where([data-astro-image=full-width]){width:100%}` and `:where([data-astro-image=constrained]){max-width:100%}`. Because they use `:where()` and a cascade layer, your own CSS always wins.

### Breakpoints

The default lists depend on the service: a shorter list for local services (to avoid generating too many files) and a longer one for remote services (where only requested sizes are produced). Override with `image.breakpoints`. Setting this list too long makes static builds slow.

### Component-level overrides

```astro
<Image src={hero} alt="" layout="full-width" fit="cover" position="top" />
<Image src={logo} alt="Logo" width={120} layout="fixed" />
<Image src={icon} alt="" width={32} layout="none" />
```

### Using layout with CSS frameworks

`responsiveStyles: true` is only needed if you do not style the images yourself. With Tailwind you can set `responsiveStyles: false` and apply `w-full h-auto object-cover` classes, relying on the `data-astro-image` attributes as hooks.

### Common mistakes

- Enabling `layout` and expecting images to fill their container without `full-width` or CSS.
- Combining `layout` with explicit `widths` or `densities`. The types forbid it (`layout?: never` appears on the density variant).
- Leaving `responsiveStyles` off and then having distorted images because `height: auto` is missing.

---

## 6. getImage for Custom Markup

`getImage()` is the function underneath `<Image />`. Use it when you need the optimised URL itself: CSS backgrounds, `<meta>` tags, JSON-LD, emails, API responses.

```astro
---
import { getImage } from 'astro:assets';
import hero from '../assets/hero.png';

const g = await getImage({ src: hero, width: 400, format: 'webp' });
---
<img src={g.src} {...g.attributes} alt="Hero" />
<pre>{JSON.stringify({ src: g.src, attrs: g.attributes })}</pre>
```

### What it returns

| Property | Content |
|---|---|
| `src` | The final URL (for example `/_image?...` on demand or `/_astro/name.hash.webp` when prerendered) |
| `srcSet.values` / `srcSet.attribute` | Entries and ready string when `widths` or `densities` are used |
| `attributes` | `width`, `height`, `loading`, `decoding` and other attributes to spread on `<img>` |
| `options` | The normalised transform options |
| `rawOptions` | What you passed |

### Background image with a CSS variable

```astro
---
import { getImage } from 'astro:assets';
import banner from '../assets/banner.jpg';
const bg = await getImage({ src: banner, width: 1600, format: 'avif', quality: 60 });
---
<section class="banner" style={`--bg: url(${bg.src})`}>
  <slot />
</section>

<style>
  .banner { background-image: var(--bg); background-size: cover; min-height: 40vh; }
</style>
```

### In an endpoint or content loader

`getImage` can run inside any server-side code, for example in a JSON feed:

```ts
// src/pages/api/cards.json.ts
import type { APIRoute } from 'astro';
import { getImage } from 'astro:assets';
import cover from '../../assets/hero.png';

export const GET: APIRoute = async () => {
  const thumb = await getImage({ src: cover, width: 320, format: 'webp' });
  return Response.json({ thumb: thumb.src });
};
```

### Dynamic imports for images chosen at runtime

Vite cannot analyse `import(variable)` on arbitrary paths, so use `import.meta.glob`:

```astro
---
import { Image } from 'astro:assets';
const { slug } = Astro.props;

const images = import.meta.glob<{ default: ImageMetadata }>('/src/assets/products/*.{jpg,png}');
const key = `/src/assets/products/${slug}.jpg`;
if (!images[key]) throw new Error(`Missing product image: ${key}`);
---
<Image src={images[key]()} alt={slug} width={400} />
```

`<Image>` accepts the **promise** returned by the glob loader. Note that the glob pattern must be a string literal starting with `/` or `./`.

### Common mistakes

- Passing a string path like `'../assets/x.png'` to `getImage`. It needs an imported `ImageMetadata` (or a remote/public URL with dimensions).
- Forgetting to await it.
- Building the glob pattern dynamically; the pattern has to be a literal so Vite can resolve it at build time.

---

## 7. Remote Images and Allowed Domains

Remote images (full `https://` URLs) are only optimised when you **allow** their origin. Anything else is rendered untouched, which is safe but also unoptimised.

```js
// astro.config.mjs
import { defineConfig } from 'astro/config';

export default defineConfig({
  image: {
    domains: ['images.unsplash.com'],     // exact hostnames, http and https
    remotePatterns: [
      { protocol: 'https', hostname: '**.amazonaws.com' },        // any subdomain depth
      { protocol: 'https', hostname: 'cdn.example.com', pathname: '/uploads/**' },
    ],
  },
});
```

### Pattern rules (from the config reference)

| Field | Wildcards |
|---|---|
| `hostname` | `**.example.com` matches any depth of subdomain, `*.example.com` only one level |
| `pathname` | End with `/**` for all sub-routes, `/*` for one level |
| `protocol` | Omitted means `http` and `https`. Any other protocol (such as `data`) must be named explicitly |
| `port` | Omitted means any port |

HTTP redirects are followed, and the **final** URL must also match an allowed pattern. This stops open-redirect tricks that would turn your optimiser into a proxy.

### Real behaviour from the scratch build

With `domains: ['images.unsplash.com']` and this page:

```astro
<Image src="https://other.example.com/a.png" alt="remote-unlisted" width={100} height={50} />
<Image src="https://images.unsplash.com/photo-1.jpg" alt="remote-listed" width={100} height={50} />
```

the unlisted image was emitted unchanged:

```html
<img src="https://other.example.com/a.png" alt="remote-unlisted" loading="lazy" decoding="async" width="100" height="50">
```

while the listed host triggered a real network fetch during the build. The made-up URL returned 404, and Astro printed a warning instead of failing:

```bash
[WARN] [build] Unable to generate optimized image for https://images.unsplash.com/photo-1.jpg: Error: Failed to load remote image ... (received 404))
```

Treat that warning as a bug in your content: a typo in a CMS image URL will silently degrade to a missing image.

### Width and height of remote images

For remote sources Astro cannot read dimensions without downloading the file. Either supply `width` and `height`, or enable size inference:

```astro
<Image src="https://images.unsplash.com/photo-123" alt="" inferSize />
```

You can also call `inferRemoteSize(url)` from `astro:assets`. Inference costs one extra request per image at build or request time; prefer explicit dimensions from your CMS when it provides them.

### Remote images from a headless CMS

Most CMS APIs return width and height. Pass them through:

```astro
---
import { Image } from 'astro:assets';
const post = await fetch('https://cms.example.com/api/posts/1').then((r) => r.json());
---
<Image
  src={post.cover.url}
  width={post.cover.width}
  height={post.cover.height}
  alt={post.cover.alt ?? ''}
/>
```

Remember to add the CMS image host to `image.domains`.

### Security notes

- Keep the allow list tight. A wildcard host or `remotePatterns: [{}]` lets anyone use your server to resize arbitrary images, which costs CPU and can be abused.
- SVG processing is **off by default**. The reference says specially crafted SVGs can be prohibitively expensive to rasterise, so Astro only passes them through. `image.dangerouslyProcessSVG: true` (6.3.0) enables processing, and it should only be enabled for sources you trust.

### Common mistakes

- Using `*` instead of `**` in `hostname` and wondering why a deeper subdomain is rejected.
- Adding only `domains` when the image host redirects to another host (every hop must match).
- Optimising huge remote photos at request time in SSR without caching in front of the endpoint.

---

## 8. The Image Service and Sharp

Image transformation is performed by an **image service**. By default Astro uses **Sharp** (`astro/assets/services/sharp`), a fast native library. The `sharp` package is installed alongside Astro, and in the scratch project `node_modules/sharp` existed without any extra step.

### Configuring Sharp

```js
// astro.config.mjs
import { defineConfig } from 'astro/config';

export default defineConfig({
  image: {
    service: {
      entrypoint: 'astro/assets/services/sharp',
      config: {
        limitInputPixels: false,          // allow very large originals
        kernel: 'mitchell',               // resize kernel (5.17.0), default lanczos3
        webp: { effort: 6, alphaQuality: 80 },   // per-format encoder options (6.1.0)
        jpeg: { mozjpeg: true },
        avif: { effort: 4 },
        png: { compressionLevel: 9 },
      },
    },
  },
});
```

Per-image `quality` props always take precedence over these encoder defaults.

### Helper functions

`astro/config` also exports `sharpImageService()` and `passthroughImageService()` that return service configs:

```js
import { defineConfig, passthroughImageService } from 'astro/config';

export default defineConfig({
  image: { service: passthroughImageService() }, // no processing at all
});
```

Passthrough is for hosts that cannot run Sharp (some edge runtimes) when you accept unoptimised images, or when a CDN does the work.

### Separate build and runtime services (7.4.0)

```js
export default defineConfig({
  image: {
    service: {
      build: { entrypoint: 'astro/assets/services/sharp' },
      runtime: { entrypoint: 'my-image-cdn-service' },
    },
  },
});
```

The `build` service optimises images on **prerendered** pages during the build (and is used in dev). The `runtime` service handles on-demand pages. Prerendered images are always generated in Node during the build, so Sharp stays valid for them even when your adapter runs in another runtime such as Cloudflare Workers.

### Image service API (custom services)

A custom service exports an object with `getURL`, `parseURL`, `transform`, `getHTMLAttributes`, `validateOptions`, and optionally `getSrcSet`. A service without `transform` is an **external** service (it only builds URLs for a CDN) and does not need an endpoint. This is how the Vercel and Cloudflare helpers work.

### Install problems with Sharp

Sharp ships prebuilt binaries per platform. If a Docker build copies `node_modules` from a different OS or architecture, you get "Could not load the sharp module". Fix by installing dependencies **inside** the target image (`npm ci` in the Dockerfile), or by switching to a CDN service.

### Common mistakes

- Using `passthroughImageService` and still expecting WebP output.
- Raising `limitInputPixels` to false on a public SSR endpoint (decompression-bomb risk). Keep the limit when remote users can influence sources.
- Running `npm ci` on macOS and shipping `node_modules` to a Linux container.

---

## 9. Images in SSR and the image Endpoint

On pages rendered on demand, optimisation happens at request time through a route, `/_image` by default.

```js
export default defineConfig({
  image: {
    endpoint: { route: '/_image', entrypoint: undefined }, // customise route or provide your own entrypoint
  },
});
```

### How a request flows

1. The page renders `<img src="/_image?href=...&w=600&f=webp">`.
2. The browser requests that URL.
3. The endpoint loads the original (from the build output, or fetches the remote source if allowed), runs the service and responds with the transformed bytes and long-lived cache headers (`cache-control: public, max-age=31536000` and an `etag` in the scratch run).
4. A CDN or browser cache keeps it.

### Consequences for full-stack apps

| Concern | Guidance |
|---|---|
| CPU cost | Each unique `w`/`f`/`q` combination is computed on first request. Put a CDN or reverse proxy cache in front of `/_image` |
| Prerendered pages | Images are built once at build time into `/_astro/`, no runtime cost |
| Authentication | The endpoint is public. Do not use it for private images |
| Allowed sources | Local files from the build and the remote patterns you configured. Anything else is refused |
| Many widths | Keep `breakpoints` modest to limit the number of distinct URLs |

### Mixed sites

On a mostly-static site you can prerender image-heavy pages (`export const prerender = true`) so their images are baked into `/_astro/`, and render only dynamic pages on demand.

### Images uploaded by users

User uploads that live outside `src/` (object storage, a database) are remote images. Store their dimensions at upload time, allow the storage host in `image.domains`, and consider a dedicated CDN transformer for them rather than your Node process.

### Common mistakes

- Putting `/_image` behind authentication or a firewall rule that blocks query strings.
- Serving user uploads from your own server's filesystem and referencing them by `public/` path after the build. Files added to `public/` after `astro build` are not guaranteed to exist on a serverless host.

---

## 10. SVG Files and SVG Components

SVG is special: it is already vector, so there is nothing to resize. Astro offers three ways to use it.

### 1. As an `<img>` (public or import)

```astro
---
import logoUrl from '../assets/logo.svg?url';
---
<img src={logoUrl} alt="Logo" width="48" height="48" />
```

### 2. As an inline component (recommended for icons)

Importing a `.svg` file gives a **component** (type `SvgComponent & ImageMetadata`). The SVG markup is inlined into the page and any props are applied to the `<svg>` element:

```astro
---
import Logo from '../assets/logo.svg';
---
<Logo width={48} class="logo" aria-hidden="true" />
```

Real output from the scratch build, for a 24 by 24 circle SVG:

```html
<svg width="48" height="24" viewBox="0 0 24 24" class="logo" aria-hidden="true"><circle cx="12" cy="12" r="10" fill="currentColor" /></svg>
```

Observations: props such as `class` and `aria-hidden` are forwarded; only the attributes you pass are replaced (so `width` changed but `height` kept its original value, set both or use CSS to keep the aspect ratio); `fill="currentColor"` lets the icon inherit text colour.

### 3. Raw string

```astro
---
import raw from '../assets/logo.svg?raw';
---
<Fragment set:html={raw} />
```

Only use `set:html` with files you control.

### Optimising SVG

The experimental `svgOptimizer` flag (6.2.0) runs an optimiser such as SVGO on all imported SVG files at build time:

```js
import { defineConfig, svgoOptimizer } from 'astro/config';

export default defineConfig({
  experimental: { svgOptimizer: svgoOptimizer() },
});
```

It is marked experimental in this version, so check the experimental flags page before relying on the exact export.

### SVG as an Image source

`<Image src={logo} ... />` with an SVG does **not** rasterise it unless `image.dangerouslyProcessSVG` is true. By default the `<Image>` simply emits the SVG file (hashed) with the requested dimensions.

### Icon sets

For many icons, use a package such as `astro-icon` (Iconify based), which inlines only the icons used. For a handful, plain `.svg` imports are enough.

### Accessibility

Decorative SVG: `aria-hidden="true"`. Meaningful SVG: add `role="img"` and an `aria-label` or a `<title>`. An icon-only button needs an accessible name on the `<button>`.

### Common mistakes

- Importing an SVG and treating it as a string.
- Using `<img src={logo.src}>` and then being unable to change the colour with CSS (use the inline component).
- Inlining a 200 KB illustration in every page. Use `<img>` for large artwork so the browser caches it.

---

## 11. Images in Markdown MDX and Content Collections

### Markdown

Relative image paths in `.md` and `.mdx` files are processed with the same pipeline:

```md
![Mountains at dawn](../../assets/mountains.jpg)
```

Astro converts that into an optimised `<img>` with width and height. Images from `public/` (`/images/x.png`) and remote URLs are left alone in Markdown. In `.mdx` you can import images and use `<Image />` directly.

### Content collection image schema

Use the `image()` helper in a collection schema to turn frontmatter paths into `ImageMetadata`:

```ts
// src/content.config.ts
import { defineCollection } from 'astro:content';
import { glob } from 'astro/loaders';
import { z } from 'astro/zod';

const blog = defineCollection({
  loader: glob({ pattern: '**/*.md', base: './src/content/blog' }),
  schema: ({ image }) =>
    z.object({
      title: z.string(),
      cover: image(),
      coverAlt: z.string(),
    }),
});

export const collections = { blog };
```

```md
---
title: First post
cover: ./cover.jpg
coverAlt: A cover photo
---
```

```astro
---
import { Image } from 'astro:assets';
const { data } = Astro.props.post;
---
<Image src={data.cover} alt={data.coverAlt} width={900} />
```

Because `image()` validates the file exists and reads its dimensions, a wrong path becomes a content-sync error rather than a broken page.

### Common mistakes

- Using a string schema (`z.string()`) for the cover and then passing the string to `<Image>`, which treats it as a URL.
- Adding `import` statements in `.md` (not supported; use `.mdx` for components).

---

## 12. Fonts

Astro 6.0 added a built-in **Fonts API** (a regular, non-experimental option in 7.5.2) that downloads fonts at build time, self-hosts them, generates `@font-face` rules and fallback metrics to reduce layout shift. You declare fonts in config and place a `<Font />` component in `<head>`.

### Configure

```js
// astro.config.mjs
import { defineConfig, fontProviders } from 'astro/config';

export default defineConfig({
  fonts: [
    {
      provider: fontProviders.google(),
      name: 'Inter',
      cssVariable: '--font-inter',
      weights: [400, 600],
      styles: ['normal'],
      subsets: ['latin'],
      fallbacks: ['system-ui', 'sans-serif'],
    },
  ],
});
```

### Use

```astro
---
import { Font } from 'astro:assets';
---
<html>
  <head>
    <Font cssVariable="--font-inter" preload />
  </head>
  <body style="font-family: var(--font-inter)">...</body>
</html>
```

```css
body { font-family: var(--font-inter); }
```

### Verified with a local font

The Google provider needs network access to download files, so the scratch project verified the same pipeline with a **local** provider and a TrueType file from `src/fonts/`:

```js
import { defineConfig, fontProviders } from 'astro/config';

export default defineConfig({
  fonts: [{
    provider: fontProviders.local(),
    name: 'MyMono',
    cssVariable: '--font-mono',
    fallbacks: ['monospace'],
    options: { variants: [{ src: ['./src/fonts/Mono.ttf'], weight: 400, style: 'normal' }] },
  }],
});
```

The build logged `Copying fonts (1 file)...` and the page contained (reformatted):

```html
<style>
@font-face{font-family:MyMono-d5df9103a55d7e0e;src:url("/_astro/fonts/a946eb4abcb1b882.ttf") format("truetype");font-display:swap;font-weight:400;font-style:normal;}
@font-face{font-family:"MyMono-d5df9103a55d7e0e fallback: Courier New";src:local("Courier New");font-display:swap;font-weight:400;font-style:normal;ascent-override:90.7227%;descent-override:21.7773%;}
:root{--font-mono:MyMono-d5df9103a55d7e0e,"MyMono-d5df9103a55d7e0e fallback: Courier New",monospace;}
</style>
<link rel="preload" href="/_astro/fonts/a946eb4abcb1b882.ttf" as="font" type="font/ttf" crossorigin>
```

Take note of three behaviours:

1. The family name is hashed, so Astro's `@font-face` never clashes with a system font of the same name.
2. A **fallback face** with `ascent-override` and `descent-override` was generated so text reflows less when the real font arrives (`optimizedFallbacks`, default true).
3. The CSS variable `--font-mono` lists the real family, the fallback face, and your generic fallback.

### Options reference (defaults from the installed config docs)

| Option | Default | Meaning |
|---|---|---|
| `provider` | required | `fontProviders.google()`, `.bunny()`, `.fontshare()`, `.fontsource()`, `.adobe({ id })`, `.googleicons()`, `.local()`, `.npm()` or a custom provider |
| `name` | required | Family name as the provider knows it |
| `cssVariable` | required | CSS variable such as `--font-inter` |
| `weights` | `[400]` | Numbers, strings, or ranges like `"100 900"` for variable fonts |
| `styles` | `["normal", "italic"]` | Styles to download |
| `subsets` | `["latin"]` | Subsets to preload |
| `formats` | `["woff2"]` | Also `woff`, `otf`, `ttf`, `eot` |
| `display` | `"swap"` | `font-display` value |
| `fallbacks` | `["sans-serif"]` | Generic or system fallbacks |
| `optimizedFallbacks` | `true` | Generate metric-adjusted fallback faces |
| `unicodeRange`, `stretch`, `featureSettings`, `variationSettings` | none | Passed through to `@font-face` |

### The preload argument

`<Font cssVariable="--font-inter" preload />` adds `<link rel="preload">` for all matched files. You can pass a filter to preload only some files (for example only the `latin` subset at weight 400) to avoid bloating the critical path.

### Google Fonts or Fontsource

Self-hosting through the provider is better than a `<link>` to `fonts.googleapis.com`: no third-party request, no extra DNS lookup, and fonts are cached with your own immutable headers. If you previously used `@fontsource/*` packages, the `fontsource` provider does the same job with the Fonts API's fallback logic.

### Don't put fonts in public/

The local provider copies font files itself. Placing them in `public/` as well duplicates them in the build output (the type documentation says this explicitly), so keep source fonts under `src/`.

### Reading font data in code

`astro:assets` also exports `fontData` (metadata per CSS variable) and `experimental_getFontFileURL`, which is useful for generating Open Graph images with the same font (next section).

### Common mistakes

- Including every weight "just in case". Each weight is a separate download. The default is only `400` for a reason.
- Forgetting `<Font />`, so the CSS variable is undefined.
- Loading the same family twice (once through the API and once with a manual `@font-face`).

---

## 13. Open Graph and Social Images

Social previews need an **absolute URL** to an image around 1200 by 630 pixels. There are three common approaches.

### 1. A static image per page

```astro
---
import { getImage } from 'astro:assets';
import fallback from '../assets/og-default.png';

const { title, image = fallback } = Astro.props;
const og = await getImage({ src: image, width: 1200, height: 630, format: 'jpeg', quality: 80 });
const ogUrl = new URL(og.src, Astro.site ?? Astro.url);
---
<meta property="og:title" content={title} />
<meta property="og:type" content="website" />
<meta property="og:image" content={ogUrl.href} />
<meta property="og:image:width" content="1200" />
<meta property="og:image:height" content="630" />
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:image" content={ogUrl.href} />
```

Set `site` in `astro.config.mjs` (`site: 'https://example.com'`) so `Astro.site` exists. Use JPEG or PNG for OG images: several crawlers still handle WebP or AVIF poorly.

On an on-demand page `og.src` is an `/_image?...` URL. That works but crawlers hit your server for each unique transform; for prerendered pages the URL is a hashed static file under `/_astro/`.

### 2. Generate images at build time with an endpoint

A static endpoint can render a PNG per post with `satori` (HTML and CSS to SVG) and `@resvg/resvg-js` (SVG to PNG). This pattern is documented widely; **it was not executed in the scratch project**, so treat the code as a starting template:

```ts
// src/pages/og/[slug].png.ts
import type { APIRoute, GetStaticPaths } from 'astro';
import { getCollection } from 'astro:content';
import satori from 'satori';
import { Resvg } from '@resvg/resvg-js';
import fs from 'node:fs/promises';

export const getStaticPaths = (async () => {
  const posts = await getCollection('blog');
  return posts.map((post) => ({ params: { slug: post.id }, props: { title: post.data.title } }));
}) satisfies GetStaticPaths;

export const GET: APIRoute = async ({ props }) => {
  const font = await fs.readFile('./src/fonts/Inter-Bold.ttf');
  const svg = await satori(
    { type: 'div', props: { style: { display: 'flex', fontSize: 64, padding: 80 }, children: props.title } },
    { width: 1200, height: 630, fonts: [{ name: 'Inter', data: font, weight: 700, style: 'normal' }] },
  );
  const png = new Resvg(svg).render().asPng();
  return new Response(png, { headers: { 'Content-Type': 'image/png', 'Cache-Control': 'public, max-age=31536000, immutable' } });
};
```

Then reference `/og/${post.id}.png` from the layout (as an absolute URL built from `Astro.site`). Static endpoints with `getStaticPaths` run at build time, so there is no per-request cost.

### 3. Dynamic OG images on demand

The same code without `getStaticPaths` and with `export const prerender = false` renders on request. Add caching (route caching or CDN) because satori plus resvg is CPU-heavy.

### Testing

Use the platforms' debuggers (Facebook Sharing Debugger, LinkedIn Post Inspector, X card validator), or `curl -s URL | grep og:` to check the markup. Social caches are aggressive, so rename the image URL when you change it.

### Common mistakes

- A relative `og:image` URL. Crawlers need absolute URLs.
- Forgetting `site` in config, so `Astro.site` is undefined.
- WebP-only OG images that some crawlers refuse.

---

## 14. CDNs and Hosting Image Services

Where the transforms run is a deployment decision.

| Host | Image behaviour in this version |
|---|---|
| Node adapter | Sharp runs in your Node process. Put a CDN in front of `/_image` |
| Vercel (`@astrojs/vercel` 12.0.2) | `imageService: true` uses Vercel Image Optimization in production; `devImageService` picks the dev service; `imagesConfig` sets sizes, domains and so on |
| Netlify (`@astrojs/netlify` 8.2.15) | `imageCDN` option: when enabled, images are transformed on the fly by Netlify Image CDN; when disabled, Astro's built-in optimisation runs at build time |
| Cloudflare (`@astrojs/cloudflare` 15.0.0) | `imageService` option, including `cloudflare-binding` which uses the Cloudflare Images binding; the build output showed an `IMAGES` binding in the worker config |
| Static hosts (S3, GitHub Pages) | All images are generated at build time into `/_astro/` |

The adapter option names above were read from each package's type definitions (`imageService`, `devImageService`, `imagesConfig` for Vercel; `imageCDN` for Netlify; `imageService` and `imagesBindingName` for Cloudflare). The three adapters were built locally; image transformations on the real platforms were **not exercised** (unverified locally).

### Vercel example

```js
import { defineConfig } from 'astro/config';
import vercel from '@astrojs/vercel';

export default defineConfig({
  output: 'server',
  adapter: vercel({
    imageService: true,
    devImageService: 'sharp',
    imagesConfig: { sizes: [320, 640, 1280], domains: ['images.example.com'] },
  }),
});
```

### Serving assets from a CDN

Put a CDN in front of the origin and set a different base for built assets:

```js
export default defineConfig({
  build: { assetsPrefix: 'https://cdn.example.com' },
});
```

Hashed `/_astro/*` files are safe to cache for a year. Remember CORS headers if fonts load from another origin.

### A third-party image CDN

For Cloudinary, Imgix, Cloudflare Images or Bunny Optimizer, write (or install) an external service whose `getURL()` builds the CDN URL, then:

```js
export default defineConfig({
  image: {
    service: { entrypoint: './src/image-service.ts', config: { cloudName: 'demo' } },
    domains: ['res.cloudinary.com'],
  },
});
```

Many headless CMS vendors provide their own URL builders; combining them with `<Image src={url} width height />` and a `remotePatterns` entry is often enough.

### Cache headers

| Path | Recommended header |
|---|---|
| `/_astro/*` | `public, max-age=31536000, immutable` (the Cloudflare adapter injected this into `_headers`, and the Vercel config contained the same rule) |
| `/_image` | Long cache plus a CDN cache key that includes the query string |
| Files in `public/` | Short or `must-revalidate`, since the names are not hashed |

### Common mistakes

- Enabling a CDN image service in production but developing against Sharp and trusting both to look identical. Compare real output.
- Forgetting to allow the CDN host in `image.domains` or `remotePatterns`.
- Caching `/_image` without including the full query string in the cache key, which serves the wrong size.

---

## 15. Performance Checklist and Common Mistakes

### Checklist

1. All content images are imported from `src/` and rendered with `<Image>` or `<Picture>`.
2. Exactly one `priority` image per page (the LCP image); everything else is lazy.
3. `alt` is meaningful or intentionally empty.
4. Width and height are set (automatic for local images, explicit or inferred for remote).
5. A `sizes` attribute or `layout="constrained"` tells browsers the displayed size.
6. Only needed formats are generated. AVIF is reserved for key images.
7. Fonts come from the Fonts API with minimal weights and a preloaded primary file.
8. Remote domains are allow-listed narrowly.
9. SSR sites cache `/_image` at the edge.
10. Large animated GIFs are replaced with video.

### Debugging tips

| Symptom | Check |
|---|---|
| Image is blurry | The requested `width` is smaller than its CSS size; request 2x or use `densities` |
| Layout shift | Remote image without width and height; add dimensions or `inferSize` |
| Remote image not optimised | Host not in `domains` or `remotePatterns` (the unlisted image was emitted unchanged in the scratch build) |
| 404 for `/_image` after deploy | Adapter is static, or endpoint route blocked |
| `Could not load sharp` | Wrong platform binaries; reinstall on the target platform |
| Slow builds | Too many AVIF or breakpoint variants; lower `breakpoints` or use fewer formats |
| Transparent PNG turns black as JPEG | Set `background="#fff"` |

### Full-stack tips

- Store image metadata (width, height, alt, focal point) alongside the image URL in your database or CMS so pages never need to download images to measure them.
- Generate thumbnails at upload time and keep the originals in object storage; let Astro handle only responsive variants.
- For galleries with hundreds of images use pagination or lazy loading rather than raising limits.

---

## Quick Cheat Sheet

| Task | Code |
|---|---|
| Optimised image | `import img from '../assets/a.png'` then `<Image src={img} alt="..." width={600} />` |
| Hero image | `<Image ... priority />` (eager, `fetchpriority="high"`) |
| Modern formats with fallback | `<Picture src={img} formats={['avif','webp']} alt="..." />` |
| Responsive output | `layout="constrained"` or `image.layout` in config |
| Optimised URL in code | `const g = await getImage({ src: img, width: 400, format: 'webp' })` |
| Remote image | add `image.domains` or `remotePatterns`, pass `width` and `height` (or `inferSize`) |
| Public file | `<img src="/file.png">` (no processing) |
| SVG icon | `import Icon from './icon.svg'` then `<Icon width={24} />` |
| Self-hosted font | `fonts: [{ provider: fontProviders.google(), name, cssVariable }]` plus `<Font cssVariable="--x" />` |
| Image service | default Sharp; `passthroughImageService()` to disable |
| Build or runtime split | `image.service: { build: {...}, runtime: {...} }` (7.4.0) |
| OG image | absolute URL: `new URL(og.src, Astro.site)`, JPEG or PNG, 1200 by 630 |
| Asset CDN | `build.assetsPrefix: 'https://cdn.example.com'` |

| Default | Value |
|---|---|
| Output format | `webp` |
| Loading | `lazy` plus `decoding="async"` (`priority` flips both) |
| Fit | `cover` |
| SVG processing | off (`dangerouslyProcessSVG: false`) |
| Image endpoint | `/_image` |
| Font weights | `[400]` |
| Font display | `swap` |

---

## Practice Questions

**1. When should an image live in `public/` and when in `src/assets/`?**

<details>
<summary>Answer</summary>

Put images used by pages and components in `src/assets/` so Astro can import them, read their dimensions, resize and convert them, hash the file names and fail the build if the file is missing. Use `public/` only for files that must keep a stable URL and need no processing (`favicon.ico`, `robots.txt`, files linked from outside, very large downloads). Files in `public/` are referenced by absolute URL and are never imported.
</details>

**2. What does `import hero from '../assets/hero.png'` return, and what attributes does `<Image>` add automatically?**

<details>
<summary>Answer</summary>

An `ImageMetadata` object with `src`, `width`, `height` and `format` (in the scratch project: 1200 by 800, `png`). `<Image>` uses that to compute `width` and `height` (preventing layout shift) and adds `loading="lazy"` and `decoding="async"`, converting to WebP by default. With `priority` it switches to `loading="eager"`, `decoding="sync"` and `fetchpriority="high"`.
</details>

**3. Why does a prerendered page produce `/_astro/hero.hash_hash.webp` while an on-demand page produces `/_image?href=...&w=600&f=webp`?**

<details>
<summary>Answer</summary>

Prerendered pages are built once, so Astro generates the transformed files during `astro build` (the log shows "generating optimized images") and links to hashed static files. On-demand pages cannot know all sizes ahead of time in the same way, so the URL points at the `/_image` endpoint, which transforms on request and responds with `cache-control: public, max-age=31536000`. Because that costs CPU for each new size or format, put a CDN cache in front of it.
</details>

**4. You use `<Picture formats={['avif','webp']} />` on a PNG source. What markup is produced and what is the fallback?**

<details>
<summary>Answer</summary>

A `<picture>` with a `<source type="image/avif">` and a `<source type="image/webp">` (each with a `srcset` for the requested widths and the shared `sizes`), followed by an `<img>` whose format is PNG (the default fallback; GIF, SVG and JPEG sources keep their own format) unless `fallbackFormat` is set. Browsers use the first source they support, otherwise the fallback image.
</details>

**5. How do you turn on responsive images, and what do `constrained`, `full-width`, `fixed` and `none` mean?**

<details>
<summary>Answer</summary>

Set `layout` on a component or `image.layout` in config (Astro 5.10 and later), optionally with `responsiveStyles: true`. `constrained` scales down to the container but never beyond the given width; `full-width` always fills the container width; `fixed` keeps the exact dimensions (with density-based srcset); `none` disables the behaviour. Astro generates `srcset` from `breakpoints` (filtered by the source size), a `sizes` attribute and `data-astro-image*` attributes used by the injected `@layer astro.images` styles.
</details>

**6. A remote image from `https://cdn.example.com/x.jpg` is not being optimised. List the likely causes.**

<details>
<summary>Answer</summary>

The host is not in `image.domains` or `remotePatterns` (unlisted remotes are emitted unchanged); the pattern uses the wrong wildcard (`*.` is one subdomain level, `**.` is any depth, and `pathname` needs `/**` for sub-paths); the URL redirects to a host that is not allowed (the final destination must match too); or width and height were not provided and `inferSize` was not used. Also check the build log for warnings, because a 404 on the remote file only logs a warning.
</details>

**7. What is `getImage()` for, and what does it return?**

<details>
<summary>Answer</summary>

It runs the same pipeline as `<Image>` and returns the optimised result so you can use it in custom markup: CSS backgrounds, `<picture>` art direction, `og:image` meta tags, JSON responses. The result has `src`, `attributes` (width, height, loading, decoding), optionally `srcSet` for `widths` or `densities`, and the normalised `options`. It must be awaited, and its `src` input must be an imported `ImageMetadata` or an allowed remote or public URL with dimensions.
</details>

**8. How do SVG imports work in Astro, and why is SVG not resized by `<Image>` by default?**

<details>
<summary>Answer</summary>

Importing a `.svg` file gives an inline **component** that renders the `<svg>` markup and forwards props such as `class`, `width` and `aria-*` (the scratch build rendered `<svg width="48" height="24" ... class="logo" aria-hidden="true">`). Using an SVG as the source of `<Image>` does not rasterise it, because `image.dangerouslyProcessSVG` is `false` by default: malicious SVGs can be very expensive to process, so processing is opt-in and only for trusted sources. Use `?url` for a URL and `?raw` for the string.
</details>

**9. How do you add a self-hosted font with the Fonts API and what does Astro generate beyond `@font-face`?**

<details>
<summary>Answer</summary>

Add an entry to the `fonts` array in `astro.config.mjs` with `provider` (for example `fontProviders.google()` or `fontProviders.local()`), `name` and `cssVariable`, then render `<Font cssVariable="--font-x" preload />` in `<head>` and use `font-family: var(--font-x)`. Astro downloads and self-hosts the files under `/_astro/fonts/`, hashes the family name, sets `font-display: swap`, can emit `<link rel="preload">`, and generates a metric-adjusted fallback face (`ascent-override`, `descent-override`) so the layout shifts less. The default weight list is only `[400]`.
</details>

**10. How would you produce Open Graph images and why must the URL be absolute?**

<details>
<summary>Answer</summary>

Either use `getImage()` to create a 1200 by 630 JPEG or PNG and build an absolute URL with `new URL(og.src, Astro.site)`, or generate per-page images with a static endpoint (`getStaticPaths` plus a renderer such as satori and resvg) so they are created at build time. Crawlers fetch the image outside your page context, so relative URLs do not resolve; set `site` in the config so `Astro.site` is defined. Prefer JPEG or PNG for compatibility and rename the file when it changes because social platforms cache aggressively.
</details>
