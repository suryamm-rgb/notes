# Next.js Styling, Fonts and Images

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [How Styling Works in the App Router](#1-how-styling-works-in-the-app-router)
2. [Global CSS](#2-global-css)
3. [CSS Modules](#3-css-modules)
4. [Tailwind CSS Setup](#4-tailwind-css-setup)
5. [Sass](#5-sass)
6. [CSS-in-JS and React Server Components](#6-css-in-js-and-react-server-components)
7. [Fonts with next/font](#7-fonts-with-nextfont)
8. [Images with next/image](#8-images-with-nextimage)
9. [Scripts with next/script](#9-scripts-with-nextscript)
10. [Static Assets and the public Folder](#10-static-assets-and-the-public-folder)
11. [Performance and Common Pitfalls](#11-performance-and-common-pitfalls)
12. [Quick Cheat Sheet](#quick-cheat-sheet)
13. [Practice Questions](#practice-questions)

---

## 1. How Styling Works in the App Router

Next.js does not force a styling approach. It supports several, and you can mix them in one project.

| Approach | Works in Server Components | Needs client JS | Typical use |
|---|---|---|---|
| Global CSS | Yes | No | Resets, variables, base typography |
| CSS Modules | Yes | No | Component-scoped styles |
| Tailwind CSS | Yes | No | Utility-first styling (the default in `create-next-app`) |
| Sass / SCSS | Yes | No | Nesting, mixins, variables |
| Plain `style` prop | Yes | No | One-off dynamic values |
| CSS-in-JS (styled-components, Emotion) | No (needs `"use client"` and a registry) | Yes | Legacy codebases |

Key idea: in the App Router most components are Server Components. They run on the server and ship no JavaScript. CSS-based approaches (everything except runtime CSS-in-JS) keep working because CSS is just a file or a class name, not runtime logic.

### Where CSS is allowed to be imported

- Global CSS can be imported from **any** component in the App Router (not only from `_app` like the old Pages Router). By convention, import it in the root layout.
- CSS Modules can be imported from any component.
- Import order matters. CSS is emitted in the order it is imported, so keep your global CSS import first in `layout.tsx`.

### Production behavior

In production, Next.js bundles and minifies CSS and code-splits it per route. Only the CSS needed by a page is loaded. Because order can differ between dev and prod if you import CSS in many places, prefer a single global file plus modules.

---

## 2. Global CSS

Global CSS applies to the whole app. The standard place is `app/globals.css`, imported in the root layout.

```tsx
// app/layout.tsx
import "./globals.css";
import type { Metadata } from "next";

export const metadata: Metadata = { title: "My App" };

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

```css
/* app/globals.css */
:root {
  --color-bg: #ffffff;
  --color-fg: #111111;
  --radius: 8px;
}

@media (prefers-color-scheme: dark) {
  :root {
    --color-bg: #0b0b0c;
    --color-fg: #f5f5f5;
  }
}

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: var(--color-bg);
  color: var(--color-fg);
  font-family: system-ui, sans-serif;
  line-height: 1.5;
}

a {
  color: inherit;
}
```

### Rules and tips

- Use global CSS for resets, CSS custom properties (design tokens), and element selectors (`body`, `a`).
- Avoid writing component-specific class selectors in global CSS. Class name collisions are the exact problem CSS Modules solve.
- You can have route-specific global CSS by importing it in a nested layout, but it stays in the page until the navigation unloads it. Prefer modules for that.
- Importing a package's CSS: `import "some-lib/dist/styles.css";` works in layouts or components.

### Dark mode with CSS variables

The pattern above (variables + `prefers-color-scheme`) needs zero JavaScript. For a user toggle, set a `data-theme` attribute on `<html>` and write selectors like `[data-theme="dark"] { ... }`. Persist the choice in a cookie so the server can render the right attribute and avoid a flash (see note 14 on state, cookies).

---

## 3. CSS Modules

CSS Modules scope class names to the component automatically. Any file named `*.module.css` is a module.

```css
/* app/components/Button.module.css */
.button {
  padding: 0.5rem 1rem;
  border: none;
  border-radius: var(--radius);
  background: #2563eb;
  color: white;
  cursor: pointer;
}

.button:hover {
  background: #1d4ed8;
}

.primary {
  font-weight: 600;
}

.large {
  padding: 0.75rem 1.5rem;
  font-size: 1.125rem;
}
```

```tsx
// app/components/Button.tsx
import styles from "./Button.module.css";

type Props = {
  children: React.ReactNode;
  size?: "normal" | "large";
};

export default function Button({ children, size = "normal" }: Props) {
  const className = [styles.button, styles.primary, size === "large" && styles.large]
    .filter(Boolean)
    .join(" ");

  return <button className={className}>{children}</button>;
}
```

At build time `.button` becomes something like `Button_button__x7Fa2`, so it cannot clash with another `.button`.

### Composition and `composes`

```css
.base {
  padding: 1rem;
}

.card {
  composes: base;
  border: 1px solid #ddd;
}
```

### Global escapes inside a module

```css
/* Style an element that is not a class, or a third-party class */
.article :global(.highlight) {
  background: yellow;
}

/* A selector must contain at least one local class */
.article h2 {
  margin-top: 2rem;
}
```

Pure selectors rule: Next.js requires every selector in a module to include at least one local class or id. A bare `h2 { }` in a module file is an error. Put it in global CSS instead.

### Typing CSS Modules

`create-next-app` includes `next-env.d.ts`, which already declares `*.module.css` as `{ readonly [key: string]: string }`. Any property is allowed, typos are not caught. For strict checking you can use plugins such as `typescript-plugin-css-modules` (an editor-time aid).

### Combining class names

For conditional classes, small helpers keep code tidy:

```bash
npm install clsx
```

```tsx
import clsx from "clsx";
import styles from "./Alert.module.css";

export function Alert({ kind, children }: { kind: "info" | "error"; children: React.ReactNode }) {
  return (
    <div className={clsx(styles.alert, kind === "error" && styles.error)}>
      {children}
    </div>
  );
}
```

### Dynamic values

CSS Modules cannot read props. For truly dynamic values use CSS variables set through the `style` prop:

```tsx
<div className={styles.bar} style={{ "--progress": `${percent}%` } as React.CSSProperties} />
```

```css
.bar {
  width: var(--progress);
}
```

This works in Server Components because it is just an attribute.

---

## 4. Tailwind CSS Setup

Tailwind is a utility-first framework. `create-next-app` asks whether to use it and wires it up for you. Here is what it does, so you can set it up manually.

### Tailwind v4 (current default)

Tailwind v4 uses a CSS-first configuration and a PostCSS plugin.

```bash
npm install tailwindcss @tailwindcss/postcss postcss
```

```js
// postcss.config.mjs
const config = {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};
export default config;
```

```css
/* app/globals.css */
@import "tailwindcss";

@theme {
  --color-brand: #2563eb;
  --font-sans: var(--font-inter), ui-sans-serif, system-ui;
}
```

Then import `globals.css` in `app/layout.tsx` and use utilities:

```tsx
export default function Hero() {
  return (
    <section className="mx-auto max-w-3xl px-4 py-16 text-center">
      <h1 className="text-4xl font-bold tracking-tight text-brand">Hello Next.js</h1>
      <p className="mt-4 text-lg text-gray-600 dark:text-gray-300">Styled with utilities.</p>
      <button className="mt-8 rounded-lg bg-brand px-5 py-2 text-white hover:opacity-90">
        Get started
      </button>
    </section>
  );
}
```

In v4, content detection is automatic (no `content: [...]` array needed), and design tokens live in `@theme` inside your CSS.

### Tailwind v3 (older projects)

```bash
npm install -D tailwindcss@3 postcss autoprefixer
npx tailwindcss init -p
```

```ts
// tailwind.config.ts
import type { Config } from "tailwindcss";

const config: Config = {
  content: ["./app/**/*.{ts,tsx}", "./components/**/*.{ts,tsx}"],
  theme: { extend: {} },
  plugins: [],
};
export default config;
```

```css
/* app/globals.css */
@tailwind base;
@tailwind components;
@tailwind utilities;
```

If styles are missing in v3, the `content` globs are the first place to look.

### Tailwind and conditional classes

Never build class names by string concatenation like `` `text-${color}-500` ``. Tailwind scans source files for complete class strings, so partial strings are not generated. Use a lookup object:

```tsx
const colors = {
  red: "text-red-500",
  green: "text-green-500",
} as const;

export function Badge({ color }: { color: keyof typeof colors }) {
  return <span className={colors[color]}>Badge</span>;
}
```

### Helpful companions

- `clsx` plus `tailwind-merge` (often wrapped in a `cn()` helper) to merge conflicting utilities.
- `class-variance-authority` (cva) to define variants.
- `prettier-plugin-tailwindcss` to sort classes.
- shadcn/ui builds on Tailwind and copies component source into your repo.

```ts
// lib/utils.ts
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

### Why Tailwind fits Server Components

It produces one static stylesheet and plain class names. There is no runtime, no provider, no client JavaScript.

---

## 5. Sass

Sass is supported by installing the compiler. No config is needed.

```bash
npm install --save-dev sass
```

Rename files to `.scss` / `.sass` (and `.module.scss` for modules).

```scss
// app/components/Card.module.scss
$radius: 12px;

@mixin elevated($level: 1) {
  box-shadow: 0 #{$level * 2}px #{$level * 6}px rgb(0 0 0 / 0.12);
}

.card {
  border-radius: $radius;
  padding: 1rem;
  @include elevated(2);

  &:hover {
    @include elevated(4);
  }

  .title {
    font-size: 1.25rem;
  }
}
```

```tsx
import styles from "./Card.module.scss";

export default function Card({ title }: { title: string }) {
  return (
    <div className={styles.card}>
      <h3 className={styles.title}>{title}</h3>
    </div>
  );
}
```

### Sharing variables via sassOptions

```ts
// next.config.ts
import type { NextConfig } from "next";
import path from "path";

const nextConfig: NextConfig = {
  sassOptions: {
    includePaths: [path.join(process.cwd(), "styles")],
    // Injected at the top of every scss file:
    additionalData: `@use "variables" as *;`,
  },
};

export default nextConfig;
```

### Exporting variables to TypeScript

A module file named `*.module.scss` can use `:export`:

```scss
$primary: #2563eb;

:export {
  primaryColor: $primary;
}
```

```tsx
import variables from "./variables.module.scss";
console.log(variables.primaryColor);
```

### When to choose Sass

If you already use Tailwind, you rarely need Sass. Native CSS now has nesting and custom properties, so Sass is mostly about mixins and functions or an existing codebase.

---

## 6. CSS-in-JS and React Server Components

Libraries like styled-components and Emotion generate CSS at **runtime** using React context and hooks. Server Components cannot use hooks or context. Consequences:

1. Components that call `styled.div` must be Client Components (`"use client"`).
2. During SSR the library must collect generated styles and inject them into the HTML stream, or users see unstyled content (FOUC). This needs a **style registry** that wraps your app.
3. You pay a runtime cost and ship more JavaScript.

### Style registry pattern (styled-components)

```tsx
// lib/registry.tsx
"use client";

import React, { useState } from "react";
import { useServerInsertedHTML } from "next/navigation";
import { ServerStyleSheet, StyleSheetManager } from "styled-components";

export default function StyledComponentsRegistry({
  children,
}: {
  children: React.ReactNode;
}) {
  const [sheet] = useState(() => new ServerStyleSheet());

  useServerInsertedHTML(() => {
    const styles = sheet.getStyleElement();
    sheet.instance.clearTag();
    return <>{styles}</>;
  });

  if (typeof window !== "undefined") return <>{children}</>;

  return <StyleSheetManager sheet={sheet.instance}>{children}</StyleSheetManager>;
}
```

```tsx
// app/layout.tsx
import StyledComponentsRegistry from "@/lib/registry";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <StyledComponentsRegistry>{children}</StyledComponentsRegistry>
      </body>
    </html>
  );
}
```

Also enable the compiler transform so class names and SSR hashing are stable:

```ts
// next.config.ts
const nextConfig = {
  compiler: { styledComponents: true },
};
export default nextConfig;
```

### Using a styled component

```tsx
// components/Title.tsx
"use client";

import styled from "styled-components";

export const Title = styled.h1`
  font-size: 2rem;
  color: ${(p) => p.theme?.color ?? "black"};
`;
```

A Server Component can import and render `<Title>` (a Client Component boundary), but it cannot pass non-serializable props such as functions into it.

### Caveats summary

- The React team and Next.js docs steer away from runtime CSS-in-JS for new App Router projects. React 19 concurrent rendering makes injecting styles at runtime costlier.
- Libraries that extract CSS at build time work fine with Server Components: Panda CSS, vanilla-extract, StyleX, Linaria.
- If you must use CSS-in-JS, keep it in leaf Client Components and limit the registry to one place.
- Next.js has built-in compiler support for `styled-components`, `emotion`, `styled-jsx`, and Relay (via the `compiler` option).

### styled-jsx

Next.js bundles `styled-jsx`, but it also requires Client Components in the App Router. Prefer modules instead.

---

## 7. Fonts with next/font

`next/font` downloads fonts at **build time**, self-hosts them with your static assets, and generates a size-adjusted fallback. Result: no extra network request to Google at runtime, no layout shift (CLS), and good privacy.

### Google Fonts

```tsx
// app/layout.tsx
import { Inter } from "next/font/google";

const inter = Inter({
  subsets: ["latin"],
  display: "swap",
  variable: "--font-inter",
});

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" className={inter.variable}>
      <body className={inter.className}>{children}</body>
    </html>
  );
}
```

Options you will use:

| Option | Meaning |
|---|---|
| `subsets` | Which unicode subsets to preload (`latin`, `latin-ext`, `cyrillic`...). Required for preload. |
| `weight` | `"400"`, `["400","700"]`. Required unless the font is variable. |
| `style` | `"normal"` or `"italic"` (or an array). |
| `display` | `swap` (default), `block`, `fallback`, `optional`. |
| `variable` | CSS variable name for use in CSS or Tailwind. |
| `preload` | Defaults to `true`. |
| `fallback` | Array of fallback font names. |
| `adjustFontFallback` | Generates metric-adjusted fallback (default `true`). |

Variable fonts (such as Inter) need no `weight`. Non-variable fonts need one:

```tsx
import { Roboto } from "next/font/google";

const roboto = Roboto({
  weight: ["400", "700"],
  style: ["normal", "italic"],
  subsets: ["latin"],
  display: "swap",
});
```

Fonts with spaces in the name use underscores: `Open_Sans`, `Roboto_Mono`.

### Multiple fonts and the variable approach

```tsx
import { Inter, Roboto_Mono } from "next/font/google";

const inter = Inter({ subsets: ["latin"], variable: "--font-inter" });
const mono = Roboto_Mono({ subsets: ["latin"], variable: "--font-mono" });

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" className={`${inter.variable} ${mono.variable}`}>
      <body>{children}</body>
    </html>
  );
}
```

```css
body {
  font-family: var(--font-inter), system-ui, sans-serif;
}
code {
  font-family: var(--font-mono), monospace;
}
```

With Tailwind v4, reference them in `@theme`:

```css
@theme {
  --font-sans: var(--font-inter);
  --font-mono: var(--font-mono);
}
```

### Local fonts

```tsx
import localFont from "next/font/local";

const brand = localFont({
  src: [
    { path: "./fonts/Brand-Regular.woff2", weight: "400", style: "normal" },
    { path: "./fonts/Brand-Bold.woff2", weight: "700", style: "normal" },
  ],
  display: "swap",
  variable: "--font-brand",
});
```

A single variable font file:

```tsx
const brandVar = localFont({
  src: "./fonts/Brand-Variable.woff2",
  variable: "--font-brand",
});
```

`src` is resolved relative to the file that calls `localFont`. Place font files in `app/fonts/` or any folder under the project; they do not have to be in `public/`.

### Where to define fonts

- Define fonts once in a shared module (for example `app/fonts.ts`) and export them. Each call creates a hosted instance; calling the same font in many components duplicates work.
- A font defined in a layout is available to that layout and its children.
- The function must be called at **module scope** with literal option values, because the compiler statically analyzes it. You cannot call it inside a component or pass computed options.

```ts
// app/fonts.ts
import { Inter, Playfair_Display } from "next/font/google";

export const inter = Inter({ subsets: ["latin"], variable: "--font-inter" });
export const playfair = Playfair_Display({ subsets: ["latin"], variable: "--font-playfair" });
```

### Using with CSS Modules

```css
.title {
  font-family: var(--font-playfair);
}
```

The variable must be defined by a parent element that received `playfair.variable` as a class.

---

## 8. Images with next/image

The `<Image>` component wraps `<img>` and gives you automatic optimization: resizing, modern formats (WebP, AVIF), lazy loading, and prevention of layout shift.

### The basic idea: static imports

```tsx
import Image from "next/image";
import hero from "./hero.jpg";

export default function Page() {
  return <Image src={hero} alt="A mountain at sunrise" />;
}
```

With a static import, Next.js reads the file at build time and fills in `width`, `height`, and a blur placeholder source automatically. `alt` is required.

### Remote images need dimensions

When `src` is a URL string, Next.js cannot know the size, so you must provide `width` and `height` (these set the aspect ratio and prevent layout shift, they are not necessarily the display size).

```tsx
<Image
  src="https://images.example.com/photos/cat.jpg"
  alt="A cat"
  width={800}
  height={600}
/>
```

### Remote patterns (security allowlist)

To stop abuse of your optimizer, remote hosts must be allowed in config:

```ts
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  images: {
    remotePatterns: [
      {
        protocol: "https",
        hostname: "images.example.com",
        port: "",
        pathname: "/photos/**",
      },
      { protocol: "https", hostname: "**.cdn.example.com" },
    ],
  },
};

export default nextConfig;
```

- `*` matches one path segment or subdomain; `**` matches any number.
- You can also use a `URL` object: `new URL("https://images.example.com/photos/**")`.
- The older `images.domains` still works but is deprecated. Prefer `remotePatterns`.
- Local images with query strings need `images.localPatterns` in Next.js 15 (`search` can be restricted).

### Sizing: width, height, sizes

CSS controls the displayed size; the intrinsic width/height controls the aspect ratio and the candidate widths for `srcset`.

```tsx
<Image
  src={hero}
  alt="Hero"
  style={{ width: "100%", height: "auto" }}
/>
```

The `sizes` prop tells the browser how wide the image will be at each breakpoint so it can pick the right `srcset` entry. Without `sizes`, Next.js assumes `100vw` for `fill` images and generates a smaller set for fixed ones.

```tsx
<Image
  src={hero}
  alt="Hero"
  sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
/>
```

A correct `sizes` can cut downloaded bytes in half on a grid.

### fill: unknown dimensions

Use `fill` when the parent controls the size. The parent must be positioned (`relative`, `absolute`, or `fixed`) and have dimensions.

```tsx
<div className="relative h-64 w-full">
  <Image
    src="https://images.example.com/photos/banner.jpg"
    alt="Banner"
    fill
    sizes="100vw"
    style={{ objectFit: "cover" }}
  />
</div>
```

Always pair `fill` with `sizes`, otherwise the browser may download the largest image. Use `object-fit` (`cover`, `contain`) to control cropping.

### priority and loading

- By default images are lazy loaded (`loading="lazy"`).
- For the Largest Contentful Paint image (hero, above the fold) add `priority`. This disables lazy loading and adds a preload hint.

```tsx
<Image src={hero} alt="Hero" priority />
```

- In Next.js 15.x you can also use `loading="eager"`. Newer versions document `preload` as the replacement for `priority` (React 19 preloading). Check your installed version's docs; `priority` remains supported in 15.
- Use `priority` on only one or two images per page, otherwise it defeats the purpose.

### Placeholders

```tsx
// Static import: blur is automatic
<Image src={hero} alt="Hero" placeholder="blur" />

// Remote image: supply your own tiny base64 image
<Image
  src="https://images.example.com/photos/cat.jpg"
  alt="Cat"
  width={800}
  height={600}
  placeholder="blur"
  blurDataURL="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQ..."
/>
```

You can also use `placeholder="empty"` (default) or, since 14, a data URL string directly in `placeholder`. Libraries like `plaiceholder` or `sharp` can generate `blurDataURL` at build time or in a Server Component.

```tsx
import sharp from "sharp";

async function getBlur(url: string) {
  const buf = Buffer.from(await (await fetch(url)).arrayBuffer());
  const tiny = await sharp(buf).resize(10).blur().jpeg({ quality: 40 }).toBuffer();
  return `data:image/jpeg;base64,${tiny.toString("base64")}`;
}
```

### Formats

By default Next.js serves WebP when the browser's `Accept` header allows. You can enable AVIF too (smaller, slower to encode):

```ts
images: {
  formats: ["image/avif", "image/webp"],
}
```

The order is a preference list; the first format the browser accepts wins.

### Quality

```tsx
<Image src={hero} alt="Hero" quality={80} />
```

The default is 75. In Next.js 16 the allowed `qualities` list is configurable and required for non-default values; in 15 any 1-100 is accepted. Use `images.qualities` if you want to restrict it.

### Other useful props

| Prop | Purpose |
|---|---|
| `unoptimized` | Serve the original file unchanged (useful for SVG, tiny icons, GIFs) |
| `loader` | Custom function to generate URLs for a CDN (Cloudinary, imgix) |
| `onLoad` / `onError` | Handlers (Client Components only) |
| `overrideSrc` | Override the generated `src` attribute |
| `className`, `style` | Standard styling |

SVGs are not optimized by default (`dangerouslyAllowSVG` is off) because they can contain scripts. Use `<Image src="/logo.svg" ... />` and Next.js serves it as-is when the extension is `.svg`.

### Caching and optimization config

```ts
images: {
  minimumCacheTTL: 60 * 60 * 24 * 30, // seconds; default is 60
  deviceSizes: [640, 750, 828, 1080, 1200, 1920, 2048, 3840],
  imageSizes: [16, 32, 48, 64, 96, 128, 256, 384],
}
```

Optimized images are produced on demand at `/_next/image?url=...&w=...&q=...` and cached on disk (`.next/cache/images`). On Vercel this is handled by the platform; self-hosted needs `sharp` installed for best performance (automatic in Next.js 15 production builds with `next start`).

### Custom loader for a CDN

```tsx
"use client";

import Image, { type ImageLoaderProps } from "next/image";

const cloudinaryLoader = ({ src, width, quality }: ImageLoaderProps) =>
  `https://res.cloudinary.com/demo/image/upload/w_${width},q_${quality ?? 75}/${src}`;

export function CdnImage(props: React.ComponentProps<typeof Image>) {
  return <Image loader={cloudinaryLoader} {...props} />;
}
```

Or set `images.loaderFile: "./lib/image-loader.ts"` to apply one globally.

### Background images

`<Image>` is an element, not a background. For decorative backgrounds, use `fill` with `-z-10` and `object-cover`, or use CSS `background-image` pointing to `/public` (not optimized).

### Accessibility

- `alt` is required. For purely decorative images use `alt=""`.
- Do not put text only in an image.

### Common errors

- `Invalid src prop ... hostname is not configured under images in next.config.js`: add the host to `remotePatterns` and restart the dev server.
- `Image with src ... has "fill" but is missing "sizes"`: add `sizes`.
- Layout shift: you forgot `width/height` or a sized parent with `fill`.
- Console warning about the LCP image: add `priority`.

---

## 9. Scripts with next/script

`<Script>` loads third-party JavaScript (analytics, chat widgets, ads) with control over **when** it loads, and dedupes it across pages.

```tsx
import Script from "next/script";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        {children}
        <Script src="https://www.googletagmanager.com/gtag/js?id=G-XXXX" strategy="afterInteractive" />
        <Script id="gtag-init" strategy="afterInteractive">
          {`
            window.dataLayer = window.dataLayer || [];
            function gtag(){dataLayer.push(arguments);}
            gtag('js', new Date());
            gtag('config', 'G-XXXX');
          `}
        </Script>
      </body>
    </html>
  );
}
```

### Strategies

| Strategy | When it loads | Use for |
|---|---|---|
| `beforeInteractive` | Before any Next.js code and hydration (injected in server HTML head) | Bot detection, consent managers, polyfills. Only in the root layout. |
| `afterInteractive` (default) | After some hydration | Analytics, tag managers |
| `lazyOnload` | During browser idle time | Chat widgets, social embeds |
| `worker` (experimental) | Off the main thread via Partytown | Heavy analytics (needs `nextScriptWorkers` flag) |

### Inline scripts need an id

Next.js tracks inline scripts by `id`. Without it, you get an error.

### Event handlers (Client Components only)

```tsx
"use client";

import Script from "next/script";

export function Maps() {
  return (
    <Script
      src="https://maps.example.com/api.js"
      onLoad={() => console.log("loaded")}
      onReady={() => console.log("loaded and also runs again on remount")}
      onError={(e) => console.error("failed", e)}
    />
  );
}
```

- `onLoad`: runs once when the script finishes loading.
- `onReady`: runs after load and on every mount of the component.
- `onError`: runs if loading fails.

### Page-level vs layout-level

A script in a layout loads once for all routes below it. A script in a page loads only when that page is visited. Put analytics in the root layout.

### Official helpers

`@next/third-parties` provides optimized components for Google Tag Manager, Google Analytics, YouTube embeds, and Google Maps:

```bash
npm install @next/third-parties
```

```tsx
import { GoogleAnalytics } from "@next/third-parties/google";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>{children}</body>
      <GoogleAnalytics gaId="G-XXXX" />
    </html>
  );
}
```

### Content Security Policy and nonces

If you use a strict CSP with nonces, read the nonce from a header set by middleware and pass `nonce={nonce}` to `<Script>`. This forces dynamic rendering of pages that read headers.

---

## 10. Static Assets and the public Folder

Files inside `public/` are served from the site root, with no `/public` in the URL.

```
public/
  favicon.ico
  robots.txt          (or use app/robots.ts, see note 11)
  logo.svg
  images/
    team.jpg
  downloads/
    brochure.pdf
```

```tsx
<a href="/downloads/brochure.pdf" download>Download</a>
<img src="/logo.svg" alt="Logo" width={120} height={32} />
```

### Rules

- Never reference `public/` in the path: use `/logo.svg`, not `/public/logo.svg`.
- Do not rename `public`. Next.js reads that exact folder.
- Files in `public` are **not hashed**. They are cached with `Cache-Control: public, max-age=0` by default, so rename on change or set custom headers (see note 15).
- Only assets present at build time are served in production. Runtime uploads should go to object storage (S3, Cloudflare R2, Vercel Blob), not `public`.
- Files with the same name as an app route cause a conflict error.

### Importing assets instead of using public

Files imported from the `app` or `components` folders are hashed and bundled:

```tsx
import logo from "@/assets/logo.png";
// logo is { src, width, height, blurDataURL }
```

Prefer imports for images used with `<Image>` (you get automatic dimensions and blur) and `public/` for files referenced by fixed URL (favicons, `robots.txt`, verification files, downloads).

### Special files in app

Some static files are handled by the file convention (see note 11): `favicon.ico`, `icon.png`, `apple-icon.png`, `opengraph-image.png`, `sitemap.xml`, `robots.txt` can live directly under `app/`.

### SVG as components

Use SVGR if you want to import SVG as a React component:

```ts
// next.config.ts (webpack)
const nextConfig = {
  webpack(config) {
    config.module.rules.push({
      test: /\.svg$/i,
      issuer: /\.[jt]sx?$/,
      use: ["@svgr/webpack"],
    });
    return config;
  },
};
export default nextConfig;
```

With Turbopack use `turbopack.rules` with `@svgr/webpack` as the loader. Or simply paste the SVG inline in a component.

---

## 11. Performance and Common Pitfalls

### Checklist

1. Use `next/font` for every font; never `<link>` to Google Fonts in the head.
2. Use `next/image` for content images; set `sizes` for responsive and `fill` images.
3. Mark only the LCP image with `priority`.
4. Prefer Tailwind, CSS Modules, or native CSS over runtime CSS-in-JS.
5. Load third-party scripts with `next/script` using `lazyOnload` where possible.
6. Keep global CSS small. Move component styles into modules.
7. Use `<link rel="preconnect">` only for origins you truly need early.

### Pitfalls

- **Flash of unstyled content with CSS-in-JS**: missing registry.
- **Tailwind class not applied**: dynamic string concatenation, or content paths wrong in v3.
- **CSS Modules error "Selector is not pure"**: add a local class to the selector.
- **Font not applied**: you used the font object's `className` on an element that is not an ancestor of the text, or forgot to apply `variable` on `<html>`.
- **Images blurry**: `width`/`height` too small compared with the rendered size, or `quality` too low.
- **Hydration mismatch with theme**: reading `localStorage` during render. Use a cookie on the server or an inline script that sets the attribute before paint.
- **Global CSS ordering differences between dev and prod**: import order is the rule; keep one global import in the root layout.

### Measuring

- Lighthouse and the Chrome DevTools Performance panel for LCP and CLS.
- `next build` output shows route sizes.
- `@next/bundle-analyzer` (see note 15) to find large CSS/JS.

---

## Quick Cheat Sheet

| Task | Code |
|---|---|
| Global CSS | `import "./globals.css"` in `app/layout.tsx` |
| CSS Module | `import styles from "./X.module.css"` then `className={styles.box}` |
| Dynamic value in module | `style={{ "--x": value } as React.CSSProperties}` |
| Tailwind v4 | `npm i tailwindcss @tailwindcss/postcss postcss`, `@import "tailwindcss";` |
| Sass | `npm i -D sass`, use `.scss` / `.module.scss` |
| CSS-in-JS | `"use client"` + registry with `useServerInsertedHTML` |
| Google font | `const f = Inter({ subsets: ["latin"], variable: "--font-inter" })` |
| Local font | `localFont({ src: "./x.woff2" })` |
| Static image | `import img from "./a.jpg"; <Image src={img} alt="" />` |
| Remote image | add `images.remotePatterns`; give `width` and `height` |
| Unknown size | parent `relative` + `<Image fill sizes="..." />` |
| LCP image | `priority` |
| Blur | `placeholder="blur"` (+ `blurDataURL` for remote) |
| AVIF | `images.formats: ["image/avif", "image/webp"]` |
| Third-party JS | `<Script src="..." strategy="lazyOnload" />` |
| Inline script | `<Script id="x">{`...`}</Script>` |
| Static file | `public/logo.svg` served at `/logo.svg` |

Mental model: CSS approaches without runtime work in Server Components; fonts and images are optimized at build or request time by Next.js; scripts are scheduled with strategies.

---

## Practice Questions

**1. Where should global CSS be imported in the App Router, and why does order matter?**

<details>
<summary>Answer</summary>

Import it in the root layout (`app/layout.tsx`), typically first. In the App Router global CSS can be imported from any component, but CSS is emitted in import order, so cascade results can differ between files and between dev and production if imports are scattered. A single global import keeps behavior predictable.
</details>

**2. Why does a CSS Module not clash with another module that has the same class name?**

<details>
<summary>Answer</summary>

At build time class names are rewritten with a hash (for example `Button_button__x7Fa2`). The import gives you an object mapping your original name to the generated one, so identical names in different files never collide.
</details>

**3. How do you pass a dynamic value (like a progress percentage) to a CSS Module from a Server Component?**

<details>
<summary>Answer</summary>

Set a CSS custom property through the `style` prop (`style={{ "--progress": "40%" } as React.CSSProperties}`) and read it in the module with `width: var(--progress)`. It is plain HTML attribute output, so it works without client JavaScript.
</details>

**4. Why does `className={`text-${color}-500`}` fail in Tailwind?**

<details>
<summary>Answer</summary>

Tailwind scans source files for complete class strings at build time. A partially built string never appears literally, so the utility is not generated. Use a lookup object that contains the full class names.
</details>

**5. Why do styled-components need `"use client"` and a registry in the App Router?**

<details>
<summary>Answer</summary>

They generate CSS at runtime using React context and hooks, which Server Components cannot use. The registry collects styles during server rendering and injects them with `useServerInsertedHTML` so the HTML arrives styled and avoids a flash of unstyled content. Build-time libraries (Panda, vanilla-extract) avoid this need.
</details>

**6. What are the advantages of `next/font` over a `<link>` to Google Fonts?**

<details>
<summary>Answer</summary>

Fonts are downloaded at build time and self-hosted, so there is no runtime request to Google (better privacy and speed), automatic preloading, and a size-adjusted fallback font that eliminates layout shift.
</details>

**7. Why must `next/font` loaders be called at module scope with literal options?**

<details>
<summary>Answer</summary>

The compiler statically analyzes these calls at build time to download and generate font files and CSS. Calls inside components or with computed values cannot be analyzed.
</details>

**8. When do you need `width` and `height` on `<Image>`, and when can you omit them?**

<details>
<summary>Answer</summary>

Needed for remote string URLs (Next.js cannot know the size, and they reserve space to prevent layout shift). Omitted for static imports (size is read from the file) and when using `fill` (the parent controls size).
</details>

**9. What must be true for `<Image fill>` to work correctly?**

<details>
<summary>Answer</summary>

The parent element must have `position: relative` (or absolute/fixed) and a defined size. You should also set `sizes` so the browser picks an appropriately sized candidate, and use `object-fit` to control cropping.
</details>

**10. Which `next/script` strategy would you use for a chat widget, and for a consent manager that must run first?**

<details>
<summary>Answer</summary>

Chat widget: `lazyOnload` (loads during idle time). Consent manager or bot detector that must run before hydration: `beforeInteractive`, which is only allowed in the root layout. Analytics typically use the default `afterInteractive`.
</details>
