# React Styling

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Styling Approaches Overview](#1-styling-approaches-overview)
2. [Plain CSS and className](#2-plain-css-and-classname)
3. [Inline Styles](#3-inline-styles)
4. [CSS Modules](#4-css-modules)
5. [Conditional Classes and clsx](#5-conditional-classes-and-clsx)
6. [Tailwind CSS Fundamentals](#6-tailwind-css-fundamentals)
7. [Tailwind in Real Components](#7-tailwind-in-real-components)
8. [Variants with cva and tailwind-merge](#8-variants-with-cva-and-tailwind-merge)
9. [styled-components and CSS-in-JS](#9-styled-components-and-css-in-js)
10. [CSS-in-JS Tradeoffs](#10-css-in-js-tradeoffs)
11. [Sass and Other Preprocessors](#11-sass-and-other-preprocessors)
12. [CSS Variables and Theming](#12-css-variables-and-theming)
13. [Dark Mode](#13-dark-mode)
14. [Responsive Design](#14-responsive-design)
15. [Layout Techniques: Flexbox and Grid](#15-layout-techniques-flexbox-and-grid)
16. [Animations and Transitions](#16-animations-and-transitions)
17. [Accessibility Basics for Styling](#17-accessibility-basics-for-styling)
18. [Component Libraries and Design Systems](#18-component-libraries-and-design-systems)
19. [Performance and Architecture Tips](#19-performance-and-architecture-tips)
20. [Choosing an Approach](#20-choosing-an-approach)
21. [Common Mistakes](#21-common-mistakes)
22. [Quick Cheat Sheet](#quick-cheat-sheet)
23. [Practice Questions](#practice-questions)

---

## 1. Styling Approaches Overview

React does not prescribe how to style. It only gives you a way to attach styles to elements. The main options:

| Approach | Where styles live | Scoped? | Runtime cost | Typical use |
| --- | --- | --- | --- | --- |
| Plain CSS files | `.css` imported globally | No (global) | None | Small apps, global resets |
| Inline `style` prop | JS object on element | Yes (the element) | Small | Dynamic one-off values |
| CSS Modules | `.module.css` | Yes (auto-hashed class names) | None | Scoped styles with real CSS |
| Utility classes (Tailwind) | In `className` | Yes by nature | None | Fast iteration, design systems |
| CSS-in-JS (styled-components, Emotion) | JS template literals | Yes | Runtime (varies) | Dynamic, prop-driven styles |
| Zero-runtime CSS-in-JS (vanilla-extract, Panda, StyleX) | TS or JS compiled to CSS | Yes | None | Type-safe styles without runtime cost |
| Sass or Less | Preprocessed CSS | Depends | None | Variables, nesting, mixins |

No approach is correct for everyone. What matters: **consistency within the project**, predictable specificity, good performance and accessible results.

Note: in JSX you write `className`, not `class`, because `class` is a reserved word in JavaScript.

---

## 2. Plain CSS and className

```css
/* Button.css */
.btn {
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 6px;
  background: #2563eb;
  color: white;
  cursor: pointer;
}
.btn:hover {
  background: #1d4ed8;
}
.btn--danger {
  background: #dc2626;
}
```

```jsx
import "./Button.css"; // bundler injects this into the page

export function Button({ danger, children }) {
  return <button className={danger ? "btn btn--danger" : "btn"}>{children}</button>;
}
```

The problem: CSS is **global**. Two files that both define `.title` will collide, and the winner depends on import order and specificity. Mitigations:

- A naming convention such as **BEM** (`block__element--modifier`), as used above.
- Prefix class names per component.
- Prefer CSS Modules or utility classes to avoid collisions entirely.

Global CSS still has valid uses: a **reset** (`box-sizing`, margins), base typography, CSS variables on `:root`, and third-party overrides.

```css
/* index.css */
*, *::before, *::after { box-sizing: border-box; }
body { margin: 0; font-family: system-ui, sans-serif; line-height: 1.5; }
img, svg, video { max-width: 100%; display: block; }
```

---

## 3. Inline Styles

The `style` prop takes an **object**, not a string. Property names are camelCase, and values are strings or numbers (numbers get `px` for most properties).

```jsx
<div style={{ backgroundColor: "tomato", padding: 16, fontSize: "1.25rem" }}>Hello</div>
// 16 becomes "16px"; lineHeight, opacity, zIndex, flex stay unitless numbers
```

Good uses: values that are computed at runtime.

```jsx
function ProgressBar({ percent }) {
  return (
    <div className="track">
      <div className="bar" style={{ width: `${percent}%` }} />
    </div>
  );
}
```

A neat variation passes dynamic values as **CSS custom properties** and keeps everything else in CSS:

```jsx
<div className="card" style={{ "--accent": product.color }}>...</div>
```

```css
.card { border-top: 4px solid var(--accent); }
```

In TypeScript, custom properties need a cast: `style={{ "--accent": color } as React.CSSProperties}`.

Limitations of inline styles:

- No pseudo-classes (`:hover`, `:focus`), pseudo-elements, or media queries.
- No cascade features and no easy reuse.
- Highest specificity (besides `!important`), which makes overriding difficult.
- Large objects created each render (minor cost, usually irrelevant).

Use inline styles for dynamic values, not as your main styling method.

---

## 4. CSS Modules

CSS Modules turn each class name into a **unique, locally scoped** name at build time. Supported out of the box by Vite, Next.js and Create React App. Files end with `.module.css`.

```css
/* Card.module.css */
.card {
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  padding: 1rem;
}
.title {
  font-size: 1.25rem;
  margin: 0 0 0.5rem;
}
.featured {
  border-color: gold;
}
```

```jsx
import styles from "./Card.module.css";

export function Card({ title, featured, children }) {
  return (
    <article className={`${styles.card} ${featured ? styles.featured : ""}`}>
      <h2 className={styles.title}>{title}</h2>
      {children}
    </article>
  );
}
```

The rendered HTML contains something like `class="Card_card__x7f3a Card_featured__9bd2c"`. A `.title` in another module cannot collide.

Features:

- **Composition**: reuse styles from another class.

```css
.base { padding: 8px; border-radius: 4px; }
.primary {
  composes: base;
  background: blue;
  color: white;
}
```

- **Global escape hatch**: `:global(.some-library-class) { ... }` for styling third-party markup.
- **Kebab-case names**: access with bracket syntax `styles["card-title"]`, or write class names in camelCase to use dot syntax.
- **Variables**: combine with CSS custom properties for theming.
- **Descendant selectors** work, but only the classes you wrote are scoped; tag selectors (`div`, `p`) remain global-ish within the nesting.

Pros: real CSS, zero runtime, easy to learn, excellent tooling. Cons: conditional classes require string joining (use `clsx`), and sharing design tokens needs CSS variables.

---

## 5. Conditional Classes and clsx

String concatenation for conditional classes becomes messy. `clsx` (and the older `classnames`) is a tiny helper.

```bash
npm install clsx
```

```jsx
import clsx from "clsx";
import styles from "./Button.module.css";

function Button({ variant = "primary", size = "md", disabled, loading, className, children }) {
  return (
    <button
      className={clsx(
        styles.button,                    // always
        styles[variant],                  // dynamic lookup: styles.primary
        styles[size],
        { [styles.disabled]: disabled },  // object: key included when value is truthy
        loading && styles.loading,        // falsy values are ignored
        className                         // allow parents to extend
      )}
      disabled={disabled || loading}
    >
      {children}
    </button>
  );
}
```

`clsx` accepts strings, objects, arrays, and falsy values (ignored):

```js
clsx("a", false && "b", ["c", { d: true, e: false }]); // "a c d"
```

Always accept and merge a `className` prop in reusable components so callers can adjust layout (margins, width) without modifying the component.

---

## 6. Tailwind CSS Fundamentals

Tailwind is a **utility-first** framework. Instead of writing CSS, you compose small single-purpose classes directly in markup.

```jsx
<button className="rounded-md bg-blue-600 px-4 py-2 font-medium text-white hover:bg-blue-700 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-600">
  Save
</button>
```

Setup with Vite (Tailwind v4):

```bash
npm install tailwindcss @tailwindcss/vite
```

```js
// vite.config.js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({ plugins: [react(), tailwindcss()] });
```

```css
/* index.css */
@import "tailwindcss";
```

(Tailwind v3 used a `tailwind.config.js` and `@tailwind base; @tailwind components; @tailwind utilities;` directives. v4 moves configuration into CSS.)

### The vocabulary

| Category | Examples |
| --- | --- |
| Spacing (scale of 0.25rem steps) | `p-4`, `px-6`, `mt-2`, `gap-3`, `space-y-2` |
| Sizing | `w-full`, `h-10`, `max-w-md`, `min-h-screen` |
| Typography | `text-lg`, `font-semibold`, `leading-6`, `tracking-tight`, `text-gray-700` |
| Colours | `bg-white`, `text-slate-900`, `border-gray-200` |
| Layout | `flex`, `grid`, `items-center`, `justify-between`, `grid-cols-3` |
| Borders and effects | `rounded-lg`, `border`, `shadow-md`, `ring-2`, `opacity-50` |
| State variants | `hover:`, `focus:`, `focus-visible:`, `active:`, `disabled:` |
| Responsive variants | `sm:`, `md:`, `lg:`, `xl:` |
| Dark mode | `dark:` |
| Group and peer state | `group-hover:`, `peer-checked:` |

### Arbitrary values

For one-off values not on the scale, use square brackets:

```jsx
<div className="w-[340px] bg-[#1da1f2] top-[calc(100%-2rem)] grid-cols-[1fr_2fr]" />
```

### Important rules

1. Tailwind scans your source for **complete class strings**. Never build class names dynamically:

```jsx
// Broken: the class "bg-red-500" never appears in the source, so it is not generated
<div className={`bg-${color}-500`} />

// Works: full class names appear in the source
const colors = { red: "bg-red-500", green: "bg-green-500" };
<div className={colors[color]} />
```

2. Order of class names in the attribute does not decide precedence; the order in the generated stylesheet does. Do not rely on "last class wins".

3. Mobile first: unprefixed utilities apply to all sizes, prefixed ones apply from that breakpoint upwards.

---

## 7. Tailwind in Real Components

```jsx
export function ProductCard({ product }) {
  return (
    <article className="group overflow-hidden rounded-xl border border-gray-200 bg-white shadow-sm transition hover:shadow-md dark:border-gray-700 dark:bg-gray-800">
      <img
        src={product.image}
        alt={product.name}
        className="aspect-[4/3] w-full object-cover transition group-hover:scale-105"
      />
      <div className="space-y-2 p-4">
        <h3 className="text-lg font-semibold text-gray-900 dark:text-white">{product.name}</h3>
        <p className="line-clamp-2 text-sm text-gray-600 dark:text-gray-300">{product.description}</p>
        <div className="flex items-center justify-between">
          <span className="text-xl font-bold">${product.price}</span>
          <button className="rounded-md bg-blue-600 px-3 py-1.5 text-sm font-medium text-white hover:bg-blue-700 disabled:cursor-not-allowed disabled:opacity-50">
            Add to cart
          </button>
        </div>
      </div>
    </article>
  );
}
```

Managing long class lists:

- **Extract a component**, not a CSS class. `<Button>` encapsulates the long string once.
- Use `@apply` sparingly for things like base typography on rendered markdown.
- Use a formatter plugin (`prettier-plugin-tailwindcss`) to sort classes consistently.
- Define design tokens (colours, fonts, spacing) in the theme config so the team uses the same values.

Tailwind v4 theme tokens in CSS:

```css
@import "tailwindcss";

@theme {
  --color-brand-500: #6366f1;
  --color-brand-600: #4f46e5;
  --font-display: "Inter", sans-serif;
  --breakpoint-3xl: 120rem;
}
/* Now available as bg-brand-500, font-display, 3xl: etc. */
```

Pros: fast, consistent, no naming, small production CSS, no runtime. Cons: verbose markup, learning the vocabulary, long class strings.

---

## 8. Variants with cva and tailwind-merge

Two helper libraries make Tailwind components robust.

### tailwind-merge: resolve conflicting utilities

When a parent passes `className="p-8"` to a component that already has `p-4`, both classes exist and the winner is unpredictable. `tailwind-merge` keeps the **last** conflicting class.

```js
import { twMerge } from "tailwind-merge";

twMerge("px-4 py-2 bg-blue-600", "bg-red-600 px-8"); // "py-2 bg-red-600 px-8"
```

The common helper combining clsx with twMerge:

```js
// lib/cn.js
import { clsx } from "clsx";
import { twMerge } from "tailwind-merge";

export const cn = (...inputs) => twMerge(clsx(inputs));
```

### class-variance-authority (cva): typed variants

```jsx
import { cva } from "class-variance-authority";
import { cn } from "../lib/cn";

const button = cva(
  "inline-flex items-center justify-center rounded-md font-medium transition focus-visible:outline-2 disabled:opacity-50", // base
  {
    variants: {
      variant: {
        primary: "bg-blue-600 text-white hover:bg-blue-700",
        secondary: "bg-gray-100 text-gray-900 hover:bg-gray-200",
        danger: "bg-red-600 text-white hover:bg-red-700",
      },
      size: {
        sm: "h-8 px-3 text-sm",
        md: "h-10 px-4",
        lg: "h-12 px-6 text-lg",
      },
    },
    compoundVariants: [
      { variant: "danger", size: "lg", className: "uppercase tracking-wide" },
    ],
    defaultVariants: { variant: "primary", size: "md" },
  }
);

export function Button({ variant, size, className, ...props }) {
  return <button className={cn(button({ variant, size }), className)} {...props} />;
}

// <Button variant="danger" size="lg" className="w-full">Delete</Button>
```

This is the pattern used by shadcn/ui: copy-paste accessible components built on Radix primitives, styled with Tailwind and cva.

---

## 9. styled-components and CSS-in-JS

CSS-in-JS defines styles in JavaScript, often as tagged template literals. Each styled component generates a unique class name and injects the CSS.

```bash
npm install styled-components
```

```jsx
import styled from "styled-components";

const Button = styled.button`
  padding: 0.5rem 1rem;
  border: none;
  border-radius: 6px;
  background: ${(props) => (props.$variant === "danger" ? "#dc2626" : "#2563eb")};
  color: white;
  cursor: pointer;

  &:hover {
    filter: brightness(0.9);
  }
  &:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  @media (max-width: 600px) {
    width: 100%;
  }
`;

function App() {
  return (
    <>
      <Button>Save</Button>
      <Button $variant="danger">Delete</Button>
    </>
  );
}
```

Facts:

- Props prefixed with `$` are **transient props**: used for styling but not forwarded to the DOM. Without `$`, unknown props may leak to the HTML element and cause React warnings.
- Define styled components **outside** other components. Defining them inside creates a new component type each render, which remounts the subtree and loses state.
- Extend existing components: `const PrimaryButton = styled(Button)\`font-weight: bold;\``.
- Change the rendered tag with `as`: `<Button as="a" href="/home">`.
- Reuse CSS snippets with `css`:

```jsx
import styled, { css } from "styled-components";

const truncate = css`
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
`;

const Title = styled.h2`
  ${truncate}
  ${(p) => p.$large && css`font-size: 2rem;`}
`;
```

- Global styles: `createGlobalStyle`.
- Animations: the `keyframes` helper.
- **Theming**: `ThemeProvider` passes a `theme` object to every styled component.

```jsx
import { ThemeProvider } from "styled-components";

const light = { bg: "#ffffff", text: "#111827", primary: "#2563eb" };
const dark = { bg: "#111827", text: "#f9fafb", primary: "#60a5fa" };

const Page = styled.main`
  background: ${({ theme }) => theme.bg};
  color: ${({ theme }) => theme.text};
`;

<ThemeProvider theme={isDark ? dark : light}>
  <Page>...</Page>
</ThemeProvider>;
```

Emotion offers a very similar API (`@emotion/styled`, plus a `css` prop).

---

## 10. CSS-in-JS Tradeoffs

| Benefit | Cost |
| --- | --- |
| Styles colocated with the component | **Runtime overhead**: styles are serialised and injected in the browser on render |
| Dynamic styles driven by props and theme | Larger JavaScript bundle (the library itself) |
| Scoped by default, no collisions | Server rendering needs extra setup (style collection) |
| Dead code easier to delete | Harder to work with React Server Components (runtime libraries rely on context and client-side injection) |
| TypeScript theming | Slower DevTools debugging with generated class names |

Key points to remember:

- Runtime CSS-in-JS libraries struggle with **React Server Components** and concurrent rendering because they inject style tags during render. Libraries such as styled-components and Emotion are in maintenance mode or need client components. Check the current status before starting a new project.
- **Zero-runtime** alternatives (vanilla-extract, Panda CSS, StyleX, Linaria) extract static CSS at build time, keeping the typed, colocated authoring experience and avoiding runtime cost.
- For dynamic values, the performant route is **CSS variables**: set a variable in an inline style and write static CSS that reads it. That removes most of the need for runtime interpolation.

```jsx
// Prefer: static CSS plus a variable that changes
<div className={styles.bar} style={{ "--progress": `${percent}%` }} />
```

```css
.bar { width: var(--progress); }
```

Guideline: for a new project, prefer CSS Modules, Tailwind or a zero-runtime solution. Keep styled-components or Emotion where they already exist and work.

---

## 11. Sass and Other Preprocessors

Sass adds variables, nesting, mixins, functions and partials on top of CSS. Install with `npm install -D sass`, then use `.scss` files (or `.module.scss`).

```scss
// _tokens.scss
$brand: #4f46e5;
$radius: 8px;

@mixin respond($bp) {
  @media (min-width: $bp) { @content; }
}

// Card.module.scss
@use "./tokens" as *;

.card {
  border-radius: $radius;
  border: 1px solid color-mix(in srgb, $brand 20%, white);

  &:hover { border-color: $brand; }      // nesting with &
  .title { font-weight: 600; }           // nested descendant

  @include respond(768px) {
    padding: 2rem;
  }
}
```

Modern CSS now covers much of what Sass was needed for: native **custom properties**, **nesting** (`&` inside rules), `color-mix()`, `@layer` and container queries. Many teams drop Sass in new projects. Mixins and loops remain Sass advantages.

Native CSS nesting example:

```css
.card {
  padding: 1rem;
  &:hover { background: #f9fafb; }
  .title { font-weight: 600; }
}
```

---

## 12. CSS Variables and Theming

CSS custom properties are the foundation of most modern theming. They cascade, can be changed at runtime and work with every styling approach.

```css
:root {
  --color-bg: #ffffff;
  --color-text: #111827;
  --color-primary: #2563eb;
  --space-2: 0.5rem;
  --space-4: 1rem;
  --radius: 8px;
  --font-sans: system-ui, sans-serif;
}

body {
  background: var(--color-bg);
  color: var(--color-text);
  font-family: var(--font-sans);
}

.btn {
  background: var(--color-primary);
  padding: var(--space-2) var(--space-4);
  border-radius: var(--radius);
}
```

Fallback value: `var(--missing, #000)`.

### Design tokens in layers

1. **Primitive tokens**: raw values (`--blue-600: #2563eb`).
2. **Semantic tokens**: meaning (`--color-primary: var(--blue-600)`, `--color-danger`, `--surface`).
3. **Component tokens** (optional): `--btn-bg: var(--color-primary)`.

Components use **semantic** tokens only. Changing a theme means re-pointing the semantic tokens.

### Scoped theme overrides

Variables are inherited, so a subtree can have its own theme:

```css
.sidebar { --color-bg: #111827; --color-text: #f9fafb; }
```

```jsx
<section data-theme="brand-b">...</section>
```

```css
[data-theme="brand-b"] { --color-primary: #db2777; }
```

JavaScript can change variables as well: `document.documentElement.style.setProperty("--color-primary", "#16a34a")`.

---

## 13. Dark Mode

Three layers: follow the user's OS setting, allow a manual override, and remember the choice.

### 1. Automatic, via `prefers-color-scheme`

```css
:root {
  color-scheme: light dark; /* lets the browser style scrollbars and form controls */
  --color-bg: #ffffff;
  --color-text: #111827;
}

@media (prefers-color-scheme: dark) {
  :root {
    --color-bg: #0b1220;
    --color-text: #f3f4f6;
  }
}
```

### 2. Manual toggle with a data attribute

```css
:root { --color-bg: #fff; --color-text: #111827; }
:root[data-theme="dark"] { --color-bg: #0b1220; --color-text: #f3f4f6; }
```

```jsx
import { createContext, useContext, useEffect, useState } from "react";

const ThemeContext = createContext(null);

function getInitialTheme() {
  const saved = localStorage.getItem("theme");
  if (saved === "light" || saved === "dark") return saved;
  return window.matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light";
}

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState(getInitialTheme);

  useEffect(() => {
    document.documentElement.dataset.theme = theme; // <html data-theme="dark">
    localStorage.setItem("theme", theme);
  }, [theme]);

  const toggle = () => setTheme((t) => (t === "dark" ? "light" : "dark"));
  return <ThemeContext.Provider value={{ theme, toggle }}>{children}</ThemeContext.Provider>;
}

export const useTheme = () => useContext(ThemeContext);
```

### 3. Avoid the flash of wrong theme

React runs after the HTML loads, so the page can flash light before switching to dark. Fix it with a tiny inline script in `index.html` that runs **before** the app renders:

```html
<script>
  (function () {
    var saved = localStorage.getItem("theme");
    var dark = window.matchMedia("(prefers-color-scheme: dark)").matches;
    document.documentElement.dataset.theme = saved || (dark ? "dark" : "light");
  })();
</script>
```

### Tailwind dark mode

Tailwind uses the media query by default. To control it with a class or attribute (v4):

```css
@import "tailwindcss";
@custom-variant dark (&:where([data-theme=dark], [data-theme=dark] *));
```

```jsx
<div className="bg-white text-gray-900 dark:bg-gray-900 dark:text-gray-100">...</div>
```

(v3: set `darkMode: "class"` in the config and toggle a `dark` class on `<html>`.)

Dark mode design tips: avoid pure black and pure white, test contrast in both modes, reduce image brightness if needed, and keep shadows subtle.

---

## 14. Responsive Design

Design **mobile first**: write the base styles for small screens, then add enhancements for larger ones using `min-width` media queries.

```css
.grid {
  display: grid;
  gap: 1rem;
  grid-template-columns: 1fr;             /* phones: one column */
}
@media (min-width: 640px) {
  .grid { grid-template-columns: repeat(2, 1fr); }
}
@media (min-width: 1024px) {
  .grid { grid-template-columns: repeat(4, 1fr); }
}
```

Required in `index.html`:

```html
<meta name="viewport" content="width=device-width, initial-scale=1" />
```

### Tailwind breakpoints

```jsx
<div className="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-4">...</div>
```

Defaults: `sm` 640px, `md` 768px, `lg` 1024px, `xl` 1280px, `2xl` 1536px.

### Intrinsic techniques that need fewer breakpoints

```css
/* Automatically wraps to as many columns as fit */
.cards { display: grid; gap: 1rem; grid-template-columns: repeat(auto-fill, minmax(16rem, 1fr)); }

/* Fluid type: scales between 1rem and 2rem */
h1 { font-size: clamp(1.5rem, 1rem + 2vw, 2rem); }

/* Content width with side padding */
.container { width: min(100% - 2rem, 70rem); margin-inline: auto; }
```

### Container queries

Style a component based on the size of its **container**, not the viewport. This makes components truly reusable.

```css
.card-wrapper { container-type: inline-size; }

.card { display: block; }
@container (min-width: 480px) {
  .card { display: flex; gap: 1rem; }
}
```

Tailwind v4 offers `@container` and `@md:` variants.

### Responsive behaviour in JavaScript

Prefer CSS. When JavaScript must know (conditionally render a different component), use `matchMedia` in a hook:

```jsx
import { useSyncExternalStore } from "react";

export function useMediaQuery(query) {
  return useSyncExternalStore(
    (notify) => {
      const mql = window.matchMedia(query);
      mql.addEventListener("change", notify);
      return () => mql.removeEventListener("change", notify);
    },
    () => window.matchMedia(query).matches,
    () => false // server snapshot
  );
}

const isDesktop = useMediaQuery("(min-width: 1024px)");
```

Also remember responsive images (`srcset`, `sizes`, `loading="lazy"`), relative units (`rem`, `%`, `dvh`) and touch-friendly target sizes (at least 44 by 44 px).

---

## 15. Layout Techniques: Flexbox and Grid

**Flexbox** for one-dimensional layouts (a row or a column):

```css
.toolbar {
  display: flex;
  align-items: center;      /* cross axis */
  justify-content: space-between; /* main axis */
  gap: 0.75rem;
  flex-wrap: wrap;
}
.toolbar .grow { flex: 1; }   /* take remaining space */
```

Centre anything:

```css
.center { display: grid; place-items: center; min-height: 100dvh; }
```

**Grid** for two-dimensional layouts:

```css
.layout {
  display: grid;
  grid-template-columns: 16rem 1fr;
  grid-template-areas:
    "sidebar header"
    "sidebar main";
  min-height: 100dvh;
}
.layout > header  { grid-area: header; }
.layout > nav     { grid-area: sidebar; }
.layout > main    { grid-area: main; }
```

Use Flexbox for components (navbars, button groups), Grid for page layout and card galleries, and `gap` rather than margins between siblings. Add `min-width: 0` to flex or grid children that contain long text so they can shrink instead of overflowing.

---

## 16. Animations and Transitions

**Transitions** animate between two states:

```css
.btn {
  transition: background-color 150ms ease, transform 150ms ease;
}
.btn:hover { transform: translateY(-1px); }
```

**Keyframes** for multi-step or looping animations:

```css
@keyframes spin { to { transform: rotate(360deg); } }
.spinner { animation: spin 0.8s linear infinite; }
```

Performance: animate **`transform` and `opacity`** where possible. They are handled by the compositor and do not trigger layout. Avoid animating `width`, `height`, `top` or `left`.

Respect users who prefer less motion:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

Tailwind has `motion-safe:` and `motion-reduce:` variants.

Mount and unmount animations in React are harder because an unmounted element disappears instantly. Options: CSS classes toggled with a state machine, the `<dialog>` and popover elements with `@starting-style`, or libraries such as **Motion (Framer Motion)** with `AnimatePresence`.

```jsx
import { AnimatePresence, motion } from "motion/react";

<AnimatePresence>
  {open && (
    <motion.div
      initial={{ opacity: 0, y: -8 }}
      animate={{ opacity: 1, y: 0 }}
      exit={{ opacity: 0, y: -8 }}
    >
      Menu
    </motion.div>
  )}
</AnimatePresence>
```

---

## 17. Accessibility Basics for Styling

Styling decisions directly affect who can use your app.

### Colour contrast

WCAG AA requires a contrast ratio of at least **4.5:1** for normal text and **3:1** for large text (about 24px, or 19px bold) and for UI boundaries such as input borders and icons. Check with browser DevTools or the WebAIM contrast checker. Never convey meaning by colour alone (for example red text for errors); add an icon or text.

### Focus indicators

Keyboard users need to see where they are. Never write `outline: none` without a replacement.

```css
:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}
```

`:focus-visible` shows the ring for keyboard navigation but not for most mouse clicks.

### Do not hide content incorrectly

| Technique | Visible | Read by screen readers |
| --- | --- | --- |
| `display: none` or `hidden` | No | No |
| `visibility: hidden` | No | No |
| `opacity: 0` | No | Yes |
| Visually hidden class (below) | No | Yes |

```css
.sr-only {
  position: absolute;
  width: 1px; height: 1px;
  margin: -1px; padding: 0;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
  border: 0;
}
```

Tailwind provides `sr-only`. Use it for icon-only buttons:

```jsx
<button>
  <TrashIcon aria-hidden="true" />
  <span className="sr-only">Delete item</span>
</button>
```

### Text and sizing

- Use relative units (`rem`) so users' font-size settings are respected. Avoid disabling zoom.
- Keep line length around 45-75 characters and line height around 1.5 for body text.
- Touch targets at least 44 by 44 CSS pixels (24 by 24 minimum in WCAG 2.2).

### Preferences

- `prefers-reduced-motion` for animations (section 16).
- `prefers-color-scheme` for dark mode.
- `prefers-contrast: more` and `forced-colors: active` (Windows High Contrast). Do not remove borders that become the only visible boundary in forced-colors mode.

### Semantics before styling

Use the right element (`button`, `a`, `nav`, `label`) instead of `div` with a click handler. Styling cannot add keyboard behaviour or roles. Associate labels with inputs (`<label htmlFor="email">`). When state is communicated visually (selected, expanded, invalid), also expose it with `aria-selected`, `aria-expanded`, `aria-invalid`, and style from those attributes:

```css
button[aria-expanded="true"] { background: var(--color-primary-light); }
input[aria-invalid="true"] { border-color: var(--color-danger); }
```

Tailwind supports `aria-expanded:` and `data-[state=open]:` variants for this.

---

## 18. Component Libraries and Design Systems

| Library | Style | Notes |
| --- | --- | --- |
| **shadcn/ui** | Copy-in components, Tailwind + Radix | You own the code, very customisable |
| **Radix UI / React Aria / Headless UI** | Unstyled accessible primitives | Behaviour and a11y without visual style |
| **MUI (Material UI)** | Full themed components | Mature, large, Emotion-based theming |
| **Chakra UI / Mantine** | Styled component sets with theme props | Fast to build with |
| **Ant Design** | Enterprise component set | Rich data components |

Prefer **headless** primitives for complex widgets (dialogs, menus, comboboxes, tabs). Rebuilding focus management, keyboard handling and ARIA correctly by hand is hard, so reuse them and apply your own styling.

A design system is: tokens (colours, spacing, type), base components (Button, Input, Card), documented usage (Storybook) and rules for composition. Build tokens first.

---

## 19. Performance and Architecture Tips

- **Avoid huge inline style objects** in hot paths; hoist constants out of components.
- **Do not generate styles per render** with runtime CSS-in-JS in large lists.
- Tailwind and CSS Modules produce static CSS, cached by the browser.
- Load only the CSS you need: route-level code splitting also splits CSS in modern bundlers.
- Use `@layer` to control cascade order between resets, third-party and your styles:

```css
@layer reset, base, components, utilities;

@layer reset { * { margin: 0; } }
@layer components { .btn { padding: 0.5rem 1rem; } }
```

Layers beat fighting specificity with `!important`.

- Prefer **low specificity**: classes over IDs, avoid long descendant chains.
- Use `:where()` to write selectors with zero specificity, and `:is()` to group.
- Remember `content-visibility: auto` for long off-screen sections.
- Preload fonts, use `font-display: swap`, and subset them.
- Prevent layout shift: set `width` and `height` (or `aspect-ratio`) on images.

Project organisation tips:

1. One styling approach as default, others only where needed.
2. Colocate styles with components (`Button.jsx`, `Button.module.css`).
3. Keep global CSS small: reset, tokens, base typography.
4. Every reusable component accepts `className` and spreads remaining props.
5. Name tokens by purpose (`--color-danger`), not appearance (`--red`).

---

## 20. Choosing an Approach

| Situation | Suggested choice |
| --- | --- |
| New app, fast iteration, a team that likes utilities | Tailwind (+ `cn` helper, + cva for variants) |
| You love writing real CSS and want scoping | CSS Modules + CSS variables |
| Existing codebase using styled-components or Emotion | Keep it, avoid mixing in a second system |
| Need type-safe styles without runtime cost | vanilla-extract, Panda CSS or StyleX |
| Server Components heavy (Next.js App Router) | CSS Modules, Tailwind or zero-runtime CSS-in-JS |
| Building a public component library | CSS variables as the theming interface, headless primitives |
| Quick prototype | Tailwind or a component library |

Mixing is possible (for example Tailwind for layout and CSS Modules for a complex component), but each new system adds cognitive load. Decide, document, and be consistent.

---

## 21. Common Mistakes

| Mistake | Fix |
| --- | --- |
| Using `class` instead of `className` | Use `className` in JSX |
| `style="color: red"` (string) | Use an object: `style={{ color: "red" }}` |
| Hyphenated CSS property in `style` (`background-color`) | camelCase (`backgroundColor`) |
| Defining styled-components inside a component | Define them at module level |
| Building Tailwind class names dynamically (`bg-${x}-500`) | Map to full class strings |
| `outline: none` with no replacement | Provide `:focus-visible` styling |
| Relying on colour alone to show errors | Add text or icons |
| Using `div` with `onClick` as a button | Use `<button>` |
| Fighting specificity with `!important` | Use `@layer`, lower specificity, or reorder |
| Theme flash on load | Inline pre-render script setting `data-theme` |
| Fixed `px` font sizes everywhere | Use `rem` |
| Desktop-first CSS with many `max-width` overrides | Mobile first with `min-width` |
| Animating `width`, `height`, `top` | Animate `transform` and `opacity` |
| Many global classes with generic names (`.title`) | Modules, Tailwind or a naming convention |
| Forgetting to merge `className` in reusable components | Accept and merge with `cn` or `clsx` |

---

## Quick Cheat Sheet

```text
JSX basics:   className (not class), style={{ camelCase: value }}, numbers -> px
Plain CSS:    global; use BEM + a reset; good for tokens and base styles
CSS Modules:  import s from "./X.module.css"; className={s.card}; scoped, zero runtime
clsx:         clsx("a", cond && "b", { c: flag }, className)
Tailwind:     utility classes; hover:/focus-visible:/dark:/md: variants; no dynamic class names
cn helper:    twMerge(clsx(...))      cva: base + variants + compoundVariants + defaultVariants
styled-comp:  styled.button`...${p => p.$x}...`  ($transient props, define outside components)
CSS-in-JS:    runtime cost, RSC friction -> prefer zero-runtime for new work
Theming:      CSS variables on :root, override on [data-theme="dark"]
Dark mode:    prefers-color-scheme + data-theme toggle + localStorage + inline pre-paint script
Responsive:   mobile first, min-width media queries, clamp(), auto-fill grid, container queries
Layout:       flex = 1D, grid = 2D, use gap, place-items: center
Motion:       transform/opacity only; honour prefers-reduced-motion
A11y:         contrast 4.5:1 (3:1 large/UI), visible :focus-visible, rem units, sr-only text,
              semantic elements, style from aria-* attributes, never colour alone
```

---

## Practice Questions

**1.** Why does JSX use `className` and `style={{ ... }}` with an object instead of `class` and a string?

<details>
<summary>Answer</summary>

`class` is a reserved word in JavaScript, so JSX uses `className`. The `style` prop takes a JavaScript object with camelCase property names, because JSX compiles to JavaScript values rather than HTML attribute strings.
</details>

**2.** What problem do CSS Modules solve, and how?

<details>
<summary>Answer</summary>

They solve global CSS name collisions. At build time each class in a `.module.css` file is renamed to a unique hashed name, and the import gives you an object mapping the original names to the generated ones, so styles are scoped to the component that imports them.
</details>

**3.** Why does `className={`bg-${color}-500`}` fail in Tailwind and what is the fix?

<details>
<summary>Answer</summary>

Tailwind generates CSS by scanning source files for complete class names. A dynamically assembled string never appears literally, so the CSS is not generated. Use a lookup object with full class names, for example `{ red: "bg-red-500", green: "bg-green-500" }[color]`.
</details>

**4.** What is the purpose of `twMerge` and `cva` in a Tailwind component?

<details>
<summary>Answer</summary>

`twMerge` resolves conflicting Tailwind utilities so the last one wins (letting a parent override padding or colour reliably). `cva` declares component variants (variant, size, compound variants, defaults) in a structured way that returns a class string.
</details>

**5.** Why define styled-components outside component functions, and what are transient props?

<details>
<summary>Answer</summary>

Defining inside creates a new component type every render, causing remounting and lost state. Transient props start with `$` (for example `$variant`), are used for styling, and are not forwarded to the DOM element, avoiding invalid attribute warnings.
</details>

**6.** Give two tradeoffs of runtime CSS-in-JS compared with CSS Modules or Tailwind.

<details>
<summary>Answer</summary>

Runtime cost (styles are serialised and injected in the browser) and a larger bundle; also friction with React Server Components and streaming server rendering. Benefits are colocated, prop-driven styles and easy theming, but zero-runtime options give most of those without the cost.
</details>

**7.** How do you implement dark mode that respects the OS setting, allows a manual toggle, persists, and avoids a flash?

<details>
<summary>Answer</summary>

Define colour tokens as CSS variables with a dark override under `prefers-color-scheme` and/or `[data-theme="dark"]`. A theme provider reads `localStorage` (fallback to `matchMedia`), sets `document.documentElement.dataset.theme`, and saves changes. A small inline script in `index.html` sets the attribute before React renders, preventing the flash.
</details>

**8.** What does "mobile first" mean in CSS and what media query type does it use?

<details>
<summary>Answer</summary>

Write base styles for the smallest screens and progressively enhance for larger ones with `min-width` media queries (Tailwind unprefixed utilities apply everywhere, and `md:` and others apply from that breakpoint up).
</details>

**9.** Why should you never write `outline: none` without a replacement, and what is `:focus-visible`?

<details>
<summary>Answer</summary>

Keyboard users rely on the focus outline to know where they are. Removing it makes the interface unusable for them. `:focus-visible` applies when the browser decides the focus indicator should be shown (mostly keyboard navigation), so you can style a clear ring without it appearing on every mouse click.
</details>

**10.** Which properties are best to animate for performance, and how do you respect users who prefer reduced motion?

<details>
<summary>Answer</summary>

`transform` and `opacity`, because they do not trigger layout and can be GPU composited. Respect `@media (prefers-reduced-motion: reduce)` by shortening or removing animations (or using Tailwind's `motion-reduce:` variant).
</details>
