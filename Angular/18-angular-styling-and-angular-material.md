# Angular Styling and Angular Material

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [How Styling Works in Angular](#1-how-styling-works-in-angular)
2. [Component Styles and View Encapsulation](#2-component-styles-and-view-encapsulation)
3. [Special Selectors and Styling Across Components](#3-special-selectors-and-styling-across-components)
4. [Global Styles and angular.json](#4-global-styles-and-angularjson)
5. [Sass and SCSS Setup](#5-sass-and-scss-setup)
6. [CSS Variables and Custom Theming](#6-css-variables-and-custom-theming)
7. [Class and Style Bindings](#7-class-and-style-bindings)
8. [Tailwind CSS with Angular](#8-tailwind-css-with-angular)
9. [Installing Angular Material](#9-installing-angular-material)
10. [Theming Angular Material with Material 3](#10-theming-angular-material-with-material-3)
11. [Common Material Components](#11-common-material-components)
12. [Forms, Tables and Data Components](#12-forms-tables-and-data-components)
13. [Overlays and Navigation Components](#13-overlays-and-navigation-components)
14. [Angular CDK](#14-angular-cdk)
15. [Component Harnesses and Testing](#15-component-harnesses-and-testing)
16. [Responsive Design Patterns](#16-responsive-design-patterns)
17. [Dark Mode](#17-dark-mode)
18. [Other UI Libraries: PrimeNG and NG-ZORRO](#18-other-ui-libraries-primeng-and-ng-zorro)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. How Styling Works in Angular

Angular does not have its own styling language. You write plain CSS (or Sass, Less) and Angular adds a **scoping** mechanism on top so a component's styles do not leak out into the rest of the page.

There are three places styles can live:

```
1. Component styles   -> scoped to one component (styles / styleUrl)
2. Global styles      -> src/styles.scss, listed in angular.json "styles"
3. Inline / bindings  -> [class.x], [style.x], [ngClass], [ngStyle]
```

A typical rule of thumb:

| Kind of style | Where it goes |
|---|---|
| Layout and look of one component | Component stylesheet |
| Resets, typography, CSS variables, theme | Global `styles.scss` |
| Third-party CSS (e.g. a library theme) | `angular.json` `styles` array or `@use`/`@import` in global styles |
| Dynamic state (active, error, selected) | Class and style bindings in the template |

---

## 2. Component Styles and View Encapsulation

### Declaring component styles

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-card',
  template: `<div class="card"><ng-content /></div>`,
  styleUrl: './card.component.scss',      // external file (singular since v17)
  // styleUrls: ['./card.component.scss'], // older array form, still works
  // styles: [`.card { padding: 1rem; }`], // inline
})
export class CardComponent {}
```

Notes:

- `styleUrl` (singular string) was added in Angular 17. `styleUrls` (array) is the older form and is still supported.
- `styles` accepts a string or an array of strings (a single string is allowed in modern versions).
- The CLI can generate a component with inline styles using `ng generate component card --inline-style`, and choose the stylesheet language with `--style=scss`.

### How the default encapsulation works

By default (`ViewEncapsulation.Emulated`) Angular rewrites your selectors and adds generated attributes to elements:

```html
<!-- what you write -->
<div class="card"><p>Hello</p></div>

<!-- what the browser gets (attribute names are generated) -->
<div class="card" _ngcontent-ng-c123><p _ngcontent-ng-c123>Hello</p></div>
```

```css
/* what you write */
.card p { color: tomato; }

/* what Angular emits */
.card[_ngcontent-ng-c123] p[_ngcontent-ng-c123] { color: tomato; }
```

So the rule only matches elements rendered by this component's template. A child component's elements have a different attribute, so the rule does not reach them.

### The three encapsulation modes

```ts
import { Component, ViewEncapsulation } from '@angular/core';

@Component({
  selector: 'app-x',
  template: `...`,
  styles: `...`,
  encapsulation: ViewEncapsulation.Emulated, // default
})
export class XComponent {}
```

| Mode | What happens | Typical use |
|---|---|---|
| `Emulated` (default) | Scoping with generated attributes. Global styles still apply inside. | Almost everything |
| `None` | Styles are added to the document as global styles. No scoping. | Rare: wrapper components that must style projected or third-party DOM |
| `ShadowDom` | Uses the browser's native Shadow DOM. True isolation in both directions: global styles do **not** enter. | Embedded widgets, micro frontends |

There is also `ViewEncapsulation.ExperimentalIsolatedShadowDom` in recent versions (shadow DOM with stricter isolation). Treat it as experimental and check the current API reference before using it.

Gotchas:

- With `Emulated`, global styles still affect the component. Scoping is one-directional (component styles do not leak out).
- With `ShadowDom`, global CSS (including your Material theme and utility classes such as Tailwind) does not apply inside the component. You must include the styles inside the component.
- With `None`, a style declared in one component can change every other element on the page. Prefix selectors carefully.

---

## 3. Special Selectors and Styling Across Components

### `:host`

Style the element that hosts the component (the `<app-card>` tag itself):

```scss
// card.component.scss
:host {
  display: block;          // custom elements are inline by default
  border: 1px solid #ddd;
  border-radius: 8px;
}

:host(.highlighted) {      // host with a class
  border-color: gold;
}
```

Forgetting `display: block` on `:host` is one of the most common layout surprises, because component tags are `display: inline` by default.

### `:host-context`

Matches when any ancestor has a given selector. It was commonly used for theming (`:host-context(.dark) .card`). It still works but is considered legacy; prefer CSS variables, which cascade naturally.

### Host bindings instead of `@HostBinding`

Modern style (the style guide prefers the `host` metadata over `@HostBinding`/`@HostListener`):

```ts
@Component({
  selector: 'app-badge',
  host: {
    class: 'badge',
    '[class.badge--active]': 'active()',
    '[attr.role]': '"status"',
  },
  template: `<ng-content />`,
  styles: `:host { display: inline-block; } :host(.badge--active) { background: green; }`,
})
export class BadgeComponent {
  active = input(false);
}
```

### Styling child components: `::ng-deep` (deprecated)

```scss
// Reaches into child components and projected content. Avoid.
:host ::ng-deep .mat-mdc-card { margin: 0; }
```

`::ng-deep` disables encapsulation for that selector. It is officially **deprecated** (the Angular docs say it exists for backwards compatibility and may be removed). Better alternatives, in order of preference:

1. **CSS custom properties** exposed by the child (Angular Material exposes many `--mat-*` tokens).
2. **Component inputs** that control appearance (`variant`, `size`).
3. **Global styles** scoped by a class: `.my-table .mat-mdc-cell { ... }` in `styles.scss`.
4. `ViewEncapsulation.None` on the specific wrapper component.

### Content projection and styling

Projected content (`<ng-content>`) belongs to the **parent's** template, so the parent's styles apply to it, not the child's. The child can use `::slotted`-like behaviour only under ShadowDom. With Emulated, a child can target projected content via `:host ::ng-deep` (discouraged) or you pass a class from the parent.

---

## 4. Global Styles and angular.json

The CLI generates `src/styles.scss` (or `.css`). It is registered in `angular.json`:

```json
{
  "projects": {
    "my-app": {
      "architect": {
        "build": {
          "builder": "@angular/build:application",
          "options": {
            "styles": [
              "src/styles.scss",
              "node_modules/some-lib/dist/some-lib.css"
            ]
          }
        }
      }
    }
  }
}
```

Useful variants:

```json
"styles": [
  { "input": "src/styles/dark.scss", "bundleName": "dark", "inject": false }
]
```

- `bundleName` produces a separate file (`dark.css`) that you can load on demand.
- `inject: false` builds it but does not add a `<link>`; you can lazy-load it yourself.

### Inlined critical CSS

In production builds the application builder inlines critical CSS into `index.html` and loads the rest asynchronously (`optimization.styles.inlineCritical`, on by default). This improves first paint. It interacts with CSP: inlined styles need a nonce (covered in the security note).

### Resets and typography

Put these in global styles, not in components:

```scss
// src/styles.scss
*, *::before, *::after { box-sizing: border-box; }
html, body { height: 100%; margin: 0; }
body { font-family: Roboto, system-ui, sans-serif; line-height: 1.5; }
```

---

## 5. Sass and SCSS Setup

### New projects

```bash
ng new my-app --style=scss
```

For an existing CSS project, rename files to `.scss`, update `styleUrl` references and change the CLI schematic default:

```json
"schematics": {
  "@schematics/angular:component": { "style": "scss" }
}
```

### Sass module system: `@use`, not `@import`

`@import` in Sass is deprecated. Use `@use` and `@forward`:

```scss
// src/styles/_variables.scss
$brand: #3f51b5;
$radius: 8px;

// src/styles/_mixins.scss
@mixin card($pad: 1rem) {
  padding: $pad;
  border-radius: 8px;
  box-shadow: 0 1px 3px rgb(0 0 0 / .2);
}
```

```scss
// in any component stylesheet
@use 'styles/variables' as v;
@use 'styles/mixins' as m;

.card {
  @include m.card(1.5rem);
  border-color: v.$brand;
}
```

### Include paths so you can avoid long relative paths

```json
"build": {
  "options": {
    "stylePreprocessorOptions": {
      "includePaths": ["src/styles"]
    }
  }
}
```

Now `@use 'variables';` works from any depth. A `sass` sub-option also exists for passing Sass options such as silencing specific deprecation warnings; check the current docs for the exact keys.

### Importing from node_modules

```scss
@use '@angular/material' as mat;     // resolved from node_modules
@use 'bootstrap/scss/bootstrap';     // example
```

The Angular builder resolves `node_modules` automatically; the old `~` prefix (`@import '~@angular/...'`) is no longer needed and should be removed.

### Sass versus CSS custom properties

| Feature | Sass variables | CSS custom properties |
|---|---|---|
| Resolved | At build time | At run time in the browser |
| Can change per element or on theme switch | No | Yes |
| Can be read from JS | No | Yes (`getComputedStyle`) |
| Good for | Math, mixins, loops, breakpoints | Themes, dark mode, per-component overrides |

Use both: Sass for authoring helpers, custom properties for anything that changes at run time.

---

## 6. CSS Variables and Custom Theming

CSS custom properties cascade through the DOM, so they pass through component encapsulation. This makes them the cleanest way to let a parent customise a child.

```scss
// styles.scss (global)
:root {
  --app-bg: #ffffff;
  --app-fg: #1d1b20;
  --app-accent: #6750a4;
  --app-radius: 12px;
  --app-space-1: .25rem;
  --app-space-2: .5rem;
  --app-space-3: 1rem;
}
```

```scss
// button.component.scss
:host {
  display: inline-block;
}
button {
  background: var(--btn-bg, var(--app-accent));   // fallback chain
  color: var(--btn-fg, white);
  border-radius: var(--app-radius);
  padding: var(--app-space-2) var(--app-space-3);
}
```

```html
<!-- Parent overrides for one instance only -->
<app-button style="--btn-bg: tomato">Delete</app-button>
```

Setting variables from TypeScript:

```ts
document.documentElement.style.setProperty('--app-accent', '#00897b');
```

Or declaratively in a template: `<div [style.--card-color]="color()">`.

---

## 7. Class and Style Bindings

```html
<!-- single class / style -->
<li [class.done]="todo().done" [style.width.px]="width()">...</li>

<!-- object or string binding on [class] and [style] (preferred over ngClass / ngStyle) -->
<div [class]="{ active: isActive(), disabled: isDisabled() }"></div>
<div [style]="{ color: color(), 'font-size.px': size() }"></div>
<div [class]="['card', theme()]"></div>
```

Points to know:

- Since Angular 9 (Ivy) `[class]` and `[style]` accept strings, arrays and objects, and they merge with static `class="..."` rather than replacing it.
- `[ngClass]` and `[ngStyle]` still work and need `NgClass`/`NgStyle` imports, but native bindings are recommended because they need no import. Recent versions steer toward `[class]`/`[style]`.
- Units: `[style.width.px]`, `[style.height.%]`, `[style.font-size.rem]`.
- Binding order determines precedence when several bindings set the same property (template binding beats host binding beats static; see the Angular docs on style precedence).

---

## 8. Tailwind CSS with Angular

Tailwind is a utility-first CSS framework. Angular officially documents a setup for Tailwind v4 using PostCSS.

### Setup (Tailwind v4)

```bash
npm install tailwindcss @tailwindcss/postcss postcss
```

Create `.postcssrc.json` at the project root:

```json
{
  "plugins": {
    "@tailwindcss/postcss": {}
  }
}
```

Import Tailwind in `src/styles.css`:

```css
@import "tailwindcss";
```

Restart `ng serve`. Now use utilities in templates:

```html
<button
  class="rounded-lg bg-indigo-600 px-4 py-2 font-medium text-white hover:bg-indigo-700
         focus-visible:outline focus-visible:outline-2 disabled:opacity-50"
  [disabled]="loading()">
  Save
</button>
```

Notes:

- Tailwind v4 uses CSS-first configuration: theme customisation lives in your CSS with `@theme { --color-brand: #3f51b5; }` rather than `tailwind.config.js`. Tailwind v3 needed `tailwind.config.js` with a `content` array pointing at `./src/**/*.{html,ts}`.
- In component stylesheets (scoped), Tailwind directives such as `@apply` need `@reference "../../styles.css";` at the top (v4), because component styles are processed separately.
- Utility classes live in global CSS, so with `ViewEncapsulation.ShadowDom` they will not apply inside the component.
- Conditional classes: `[class]="isActive() ? 'bg-green-500' : 'bg-gray-300'"`. Tailwind scans source text, so never build class names by string concatenation (`'bg-' + color`); write the full class names.

### Tailwind and Angular Material together

They can coexist. Material components use their own `--mat-*` tokens and the `mat-` classes; use Tailwind for layout (flex, grid, spacing) and Material for the components. Avoid overriding Material internals with utilities; use the theme tokens instead. Be aware that Tailwind's preflight reset can slightly alter some Material element defaults; test visually.

---

## 9. Installing Angular Material

Angular Material is the official Material Design component library. It ships with the Angular CDK (Component Dev Kit) as a dependency.

```bash
ng add @angular/material
```

The schematic:

1. Installs `@angular/material` and `@angular/cdk`.
2. Asks for a theme (a prebuilt theme or a custom one).
3. Asks whether to set up global typography (Roboto font and Material Icons links in `index.html`).
4. Adds `provideAnimationsAsync()` in older versions. Modern Material no longer requires the `@angular/animations` package (it uses CSS), so check what your installed version generates; you can usually delete leftover animation providers.

Material components are **standalone**. Import exactly what you use:

```ts
import { Component } from '@angular/core';
import { MatButtonModule } from '@angular/material/button';
import { MatIconModule } from '@angular/material/icon';

@Component({
  selector: 'app-demo',
  imports: [MatButtonModule, MatIconModule],
  template: `
    <button mat-flat-button>
      <mat-icon>add</mat-icon> New item
    </button>
  `,
})
export class DemoComponent {}
```

(Material components such as `MatButton` are individually standalone, but the `Mat*Module` convenience exports remain the common way to import them. Either style works.)

### Fonts and icons

```html
<!-- index.html -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500&display=swap" rel="stylesheet">
<link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
```

`<mat-icon>home</mat-icon>` renders a ligature icon. You can also use SVG icons through `MatIconRegistry` (`addSvgIcon`) and `<mat-icon svgIcon="logo">`, which avoids the font download.

---

## 10. Theming Angular Material with Material 3

Angular Material (since v18, default since v19/v20) implements **Material 3 (M3)**. Theming is done with Sass and produces **CSS system variables** such as `--mat-sys-primary` and `--mat-sys-surface`.

### Quickest option: a prebuilt theme

```json
"styles": [
  "@angular/material/prebuilt-themes/azure-blue.css",
  "src/styles.scss"
]
```

Prebuilt themes include names like `azure-blue`, `rose-red`, `magenta-violet`, `cyan-orange`. Easy, but not customisable. (Older versions used `indigo-pink.css`, `deeppurple-amber.css`; those were M2.)

### Custom theme with `mat.theme`

```scss
// src/styles.scss
@use '@angular/material' as mat;

html {
  color-scheme: light;                         // or: light dark
  @include mat.theme((
    color: (
      primary: mat.$azure-palette,
      tertiary: mat.$blue-palette,
      theme-type: light,                       // light | dark | color-scheme
    ),
    typography: Roboto,
    density: 0,
  ));
}
```

What each piece does:

| Key | Meaning |
|---|---|
| `color.primary`, `tertiary` | A built-in palette (e.g. `mat.$azure-palette`, `mat.$violet-palette`, `mat.$rose-palette`, `mat.$orange-palette`) |
| `theme-type` | `light`, `dark`, or follow the user preference |
| `typography` | Font family string, or a map with `plain-family`, `brand-family`, `bold-weight`, `medium-weight`, `regular-weight` |
| `density` | `0` (default), `-1`, `-2`, `-3`, `-4` (compact). Negative values reduce spacing |

The mixin emits CSS variables on the selector it is included in (here `html`), so you can scope a theme to a subtree:

```scss
.admin-area {
  @include mat.theme((color: mat.$violet-palette, density: -2));
}
```

### System variables

After theming, these exist (a subset):

```
--mat-sys-primary            --mat-sys-on-primary
--mat-sys-secondary          --mat-sys-tertiary
--mat-sys-surface            --mat-sys-on-surface
--mat-sys-surface-container  --mat-sys-outline
--mat-sys-error              --mat-sys-body-large
--mat-sys-headline-medium    --mat-sys-corner-medium
```

Use them in your own CSS so your custom components match the theme:

```scss
.panel {
  background: var(--mat-sys-surface-container);
  color: var(--mat-sys-on-surface);
  border-radius: var(--mat-sys-corner-medium);
  font: var(--mat-sys-body-large);
}
```

### Custom palettes

Generate one with the schematic:

```bash
ng generate @angular/material:theme-color
```

It produces an SCSS file with palettes derived from your brand colours that you pass to `mat.theme`.

### Overriding individual components

Each component exposes override mixins (named `mat.<component>-overrides`) and CSS tokens (`--mat-button-filled-container-color`, etc.):

```scss
@use '@angular/material' as mat;

.danger-button {
  @include mat.button-overrides((
    filled-container-color: var(--mat-sys-error),
    filled-label-text-color: var(--mat-sys-on-error),
  ));
}
```

Token names are documented per component in the Material docs ("Styling" section). I could not verify every token name offline, so confirm them in the docs before relying on a specific one.

### Version notes

- The older M2 API (`mat.define-light-theme`, `mat.all-component-themes`, `mat.core()`) still exists in some versions but is legacy. If you see `@include mat.all-component-themes($theme)` in a codebase, it is the M2-style or the intermediate M3 `define-theme` approach.
- The `mat.theme` mixin appeared with v19.2 and is the recommended path from v20 onwards.

---

## 11. Common Material Components

### Buttons

```html
<button mat-button>Text</button>
<button mat-flat-button>Filled</button>
<button mat-raised-button>Elevated</button>
<button mat-stroked-button>Outlined</button>
<button mat-icon-button aria-label="Delete"><mat-icon>delete</mat-icon></button>
<button mat-fab aria-label="Add"><mat-icon>add</mat-icon></button>
<a mat-button routerLink="/home">Link button</a>
```

The directives are attribute selectors on native elements, so the button is still a real `<button>`. Always add `aria-label` to icon-only buttons.

### Card, list, toolbar

```html
<mat-toolbar color="primary">
  <span>My App</span>
  <span class="spacer"></span>
  <button mat-icon-button aria-label="Menu"><mat-icon>menu</mat-icon></button>
</mat-toolbar>

<mat-card appearance="outlined">
  <mat-card-header>
    <mat-card-title>Order #42</mat-card-title>
    <mat-card-subtitle>Shipped</mat-card-subtitle>
  </mat-card-header>
  <mat-card-content>Two items</mat-card-content>
  <mat-card-actions>
    <button mat-button>Track</button>
  </mat-card-actions>
</mat-card>

<mat-list>
  @for (u of users(); track u.id) {
    <mat-list-item>
      <mat-icon matListItemIcon>person</mat-icon>
      <span matListItemTitle>{{ u.name }}</span>
      <span matListItemLine>{{ u.email }}</span>
    </mat-list-item>
  }
</mat-list>
```

```css
.spacer { flex: 1 1 auto; }
```

### Chips

```html
<mat-chip-set aria-label="Tags">
  @for (t of tags(); track t) {
    <mat-chip (removed)="remove(t)">
      {{ t }}
      <button matChipRemove [attr.aria-label]="'remove ' + t"><mat-icon>cancel</mat-icon></button>
    </mat-chip>
  }
</mat-chip-set>
```

Variants: `mat-chip-listbox` with `mat-chip-option` (selection), `mat-chip-grid` with `mat-chip-row` (inside a form field, editable input chips with `matChipInputFor`).

### Tabs and stepper

```html
<mat-tab-group>
  <mat-tab label="Profile">Profile content</mat-tab>
  <mat-tab label="Billing">
    <ng-template matTabContent> <!-- lazy: rendered when first selected -->
      <app-billing />
    </ng-template>
  </mat-tab>
</mat-tab-group>

<!-- router-driven tab links -->
<nav mat-tab-nav-bar [tabPanel]="panel">
  <a mat-tab-link routerLink="a" routerLinkActive #a="routerLinkActive" [active]="a.isActive">A</a>
</nav>
<mat-tab-nav-panel #panel><router-outlet /></mat-tab-nav-panel>
```

```html
<mat-stepper linear #stepper>
  <mat-step [stepControl]="accountForm" label="Account">
    <form [formGroup]="accountForm"> ... </form>
    <button mat-button matStepperNext>Next</button>
  </mat-step>
  <mat-step label="Done">
    <button mat-button matStepperPrevious>Back</button>
  </mat-step>
</mat-stepper>
```

`linear` forces each step to be valid before moving on.

---

## 12. Forms, Tables and Data Components

### Form field, input, select

```ts
import { ReactiveFormsModule, FormBuilder, Validators } from '@angular/forms';
import { MatFormFieldModule } from '@angular/material/form-field';
import { MatInputModule } from '@angular/material/input';
import { MatSelectModule } from '@angular/material/select';

@Component({
  selector: 'app-signup',
  imports: [ReactiveFormsModule, MatFormFieldModule, MatInputModule, MatSelectModule, MatButtonModule],
  template: `
    <form [formGroup]="form" (ngSubmit)="submit()">
      <mat-form-field appearance="outline">
        <mat-label>Email</mat-label>
        <input matInput type="email" formControlName="email" required />
        <mat-hint>We never share it</mat-hint>
        @if (form.controls.email.hasError('required')) {
          <mat-error>Email is required</mat-error>
        } @else if (form.controls.email.hasError('email')) {
          <mat-error>Not a valid email</mat-error>
        }
      </mat-form-field>

      <mat-form-field>
        <mat-label>Country</mat-label>
        <mat-select formControlName="country">
          @for (c of countries; track c.code) {
            <mat-option [value]="c.code">{{ c.name }}</mat-option>
          }
        </mat-select>
      </mat-form-field>

      <button mat-flat-button type="submit" [disabled]="form.invalid">Sign up</button>
    </form>
  `,
})
export class SignupComponent {
  private fb = inject(FormBuilder);
  form = this.fb.nonNullable.group({
    email: ['', [Validators.required, Validators.email]],
    country: ['IN'],
  });
  countries = [{ code: 'IN', name: 'India' }, { code: 'US', name: 'United States' }];
  submit() { console.log(this.form.getRawValue()); }
}
```

Facts:

- `mat-form-field` supports `appearance="fill" | "outline"`. Use `floatLabel`, `subscriptSizing="dynamic"` (removes the reserved hint space), and `<mat-icon matPrefix>` / `matSuffix`.
- `mat-error` is only shown when the control is invalid **and** touched (or the form submitted), governed by the `ErrorStateMatcher`.
- Material controls work with reactive forms, template-driven forms (`ngModel`) and, in versions that support them, signal forms via the control interop; check the version docs for signal forms support.

### Autocomplete

```html
<mat-form-field>
  <mat-label>City</mat-label>
  <input matInput [formControl]="cityCtrl" [matAutocomplete]="auto" />
  <mat-autocomplete #auto="matAutocomplete" [displayWith]="display">
    @for (c of filtered(); track c.id) {
      <mat-option [value]="c">{{ c.name }}</mat-option>
    }
  </mat-autocomplete>
</mat-form-field>
```

```ts
cityCtrl = new FormControl<string | City>('');
private term = toSignal(this.cityCtrl.valueChanges.pipe(startWith('')), { initialValue: '' });
filtered = computed(() => {
  const t = typeof this.term() === 'string' ? (this.term() as string).toLowerCase() : '';
  return this.cities.filter(c => c.name.toLowerCase().includes(t));
});
display = (c: City | string | null) => (typeof c === 'object' && c ? c.name : (c ?? ''));
```

### Datepicker

```html
<mat-form-field>
  <mat-label>Start date</mat-label>
  <input matInput [matDatepicker]="picker" formControlName="start" />
  <mat-datepicker-toggle matIconSuffix [for]="picker" />
  <mat-datepicker #picker />
</mat-form-field>
```

```ts
import { provideNativeDateAdapter } from '@angular/material/core';
// provide in the component or app config
providers: [provideNativeDateAdapter()]
```

The datepicker needs a **date adapter**. `provideNativeDateAdapter()` uses JavaScript `Date`. For better parsing, time zones or other calendars use `@angular/material-moment-adapter`, `@angular/material-luxon-adapter` or `@angular/material-date-fns-adapter`. Set the locale with `{ provide: MAT_DATE_LOCALE, useValue: 'en-GB' }`. Range pickers use `<mat-date-range-input>` with `matStartDate`/`matEndDate`.

### Checkbox, radio, slide toggle, slider

```html
<mat-checkbox formControlName="agree">I agree</mat-checkbox>
<mat-radio-group formControlName="plan">
  <mat-radio-button value="free">Free</mat-radio-button>
  <mat-radio-button value="pro">Pro</mat-radio-button>
</mat-radio-group>
<mat-slide-toggle formControlName="notify">Notify me</mat-slide-toggle>
<mat-slider min="0" max="100"><input matSliderThumb formControlName="volume" /></mat-slider>
```

### Table, sort and paginator

```ts
import { AfterViewInit, Component, viewChild } from '@angular/core';
import { MatTableDataSource, MatTableModule } from '@angular/material/table';
import { MatSort, MatSortModule } from '@angular/material/sort';
import { MatPaginator, MatPaginatorModule } from '@angular/material/paginator';

interface User { id: number; name: string; email: string; }

@Component({
  selector: 'app-users-table',
  imports: [MatTableModule, MatSortModule, MatPaginatorModule],
  template: `
    <table mat-table [dataSource]="dataSource" matSort>
      <ng-container matColumnDef="id">
        <th mat-header-cell *matHeaderCellDef mat-sort-header>ID</th>
        <td mat-cell *matCellDef="let row">{{ row.id }}</td>
      </ng-container>
      <ng-container matColumnDef="name">
        <th mat-header-cell *matHeaderCellDef mat-sort-header>Name</th>
        <td mat-cell *matCellDef="let row">{{ row.name }}</td>
      </ng-container>
      <ng-container matColumnDef="email">
        <th mat-header-cell *matHeaderCellDef>Email</th>
        <td mat-cell *matCellDef="let row">{{ row.email }}</td>
      </ng-container>

      <tr mat-header-row *matHeaderRowDef="columns"></tr>
      <tr mat-row *matRowDef="let row; columns: columns"></tr>
      <tr class="mat-row" *matNoDataRow><td [attr.colspan]="columns.length">No data</td></tr>
    </table>
    <mat-paginator [pageSizeOptions]="[5, 10, 25]" showFirstLastButtons />
  `,
})
export class UsersTableComponent implements AfterViewInit {
  columns = ['id', 'name', 'email'];
  dataSource = new MatTableDataSource<User>([]);
  private sort = viewChild.required(MatSort);
  private paginator = viewChild.required(MatPaginator);

  ngAfterViewInit() {
    this.dataSource.sort = this.sort();
    this.dataSource.paginator = this.paginator();
  }
  applyFilter(v: string) { this.dataSource.filter = v.trim().toLowerCase(); }
}
```

Important facts:

- Table structure: every column is a `matColumnDef` with a header cell template and a cell template; `matHeaderRowDef` / `matRowDef` choose which columns appear and in which order.
- `MatTableDataSource` provides client-side sorting, filtering and pagination. For server-side data, pass an array or Observable directly to `[dataSource]`, listen to `(matSortChange)` and `(page)` events, and fetch from the API; set `[length]` on the paginator.
- `mat-table` can also be used with `<mat-table>` element-style (flex based) instead of native `<table>`.
- Sticky headers: `*matHeaderRowDef="columns; sticky: true"`.
- For very large lists, use CDK virtual scroll or CDK table, not thousands of rows in `mat-table`.

---

## 13. Overlays and Navigation Components

### Dialog

```ts
import { MatDialog, MatDialogModule, MAT_DIALOG_DATA, MatDialogRef } from '@angular/material/dialog';

@Component({
  selector: 'app-confirm-dialog',
  imports: [MatDialogModule, MatButtonModule],
  template: `
    <h2 mat-dialog-title>{{ data.title }}</h2>
    <mat-dialog-content>{{ data.message }}</mat-dialog-content>
    <mat-dialog-actions align="end">
      <button mat-button mat-dialog-close>Cancel</button>
      <button mat-flat-button [mat-dialog-close]="true" cdkFocusInitial>OK</button>
    </mat-dialog-actions>
  `,
})
export class ConfirmDialogComponent {
  data = inject<{ title: string; message: string }>(MAT_DIALOG_DATA);
  ref = inject(MatDialogRef<ConfirmDialogComponent, boolean>);
}

// opening it
@Component({ /* ... */ })
export class PageComponent {
  private dialog = inject(MatDialog);

  remove() {
    this.dialog
      .open(ConfirmDialogComponent, {
        width: '400px',
        data: { title: 'Delete?', message: 'This cannot be undone.' },
        autoFocus: 'first-tabbable',
      })
      .afterClosed()
      .subscribe(ok => { if (ok) this.doDelete(); });
  }
  private doDelete() {}
}
```

Dialogs trap focus, restore focus to the opener on close, close on Escape and backdrop click (configurable with `disableClose`), and set `role="dialog"` and `aria-modal`.

### Snackbar

```ts
private snack = inject(MatSnackBar);
this.snack.open('Saved', 'Undo', { duration: 3000, horizontalPosition: 'end' })
  .onAction().subscribe(() => this.undo());
```

Snackbars announce through a live region. Keep messages short; they are not a place for critical errors that need user action.

### Menu

```html
<button mat-icon-button [matMenuTriggerFor]="menu" aria-label="More">
  <mat-icon>more_vert</mat-icon>
</button>
<mat-menu #menu="matMenu">
  <button mat-menu-item (click)="edit()"><mat-icon>edit</mat-icon><span>Edit</span></button>
  <button mat-menu-item [matMenuTriggerFor]="sub">More</button>
</mat-menu>
<mat-menu #sub="matMenu"><button mat-menu-item>Archive</button></mat-menu>
```

### Sidenav and toolbar layout

```html
<mat-sidenav-container class="shell">
  <mat-sidenav #nav [mode]="isHandset() ? 'over' : 'side'" [opened]="!isHandset()">
    <mat-nav-list>
      <a mat-list-item routerLink="/dashboard" routerLinkActive="active">Dashboard</a>
      <a mat-list-item routerLink="/users">Users</a>
    </mat-nav-list>
  </mat-sidenav>
  <mat-sidenav-content>
    <mat-toolbar>
      @if (isHandset()) { <button mat-icon-button (click)="nav.toggle()" aria-label="Toggle menu"><mat-icon>menu</mat-icon></button> }
      <span>My App</span>
    </mat-toolbar>
    <main><router-outlet /></main>
  </mat-sidenav-content>
</mat-sidenav-container>
```

```css
.shell { height: 100vh; }
mat-sidenav { width: 240px; }
```

`isHandset()` is built with the CDK `BreakpointObserver` (section 16).

### Tooltip, progress, badge, expansion panel

```html
<button mat-button matTooltip="Save changes" matTooltipPosition="above">Save</button>
<mat-progress-bar mode="indeterminate" />
<mat-spinner diameter="32" />
<mat-icon matBadge="4" matBadgeColor="warn">mail</mat-icon>
<mat-accordion>
  <mat-expansion-panel><mat-expansion-panel-header>Title</mat-expansion-panel-header>Body</mat-expansion-panel>
</mat-accordion>
```

### Common mistakes

1. Forgetting to import the specific component or module in a standalone component (template error: "'mat-form-field' is not a known element").
2. Using `mat-form-field` without `matInput` (or another form-field control) inside.
3. Setting `dataSource.paginator` before the view exists (do it in `ngAfterViewInit` or with an `effect`).
4. Opening a dialog in a loop of change detection (call `open` from an event handler only).
5. Using `::ng-deep` to restyle Material instead of tokens and override mixins.

---

## 14. Angular CDK

The **Component Dev Kit** (`@angular/cdk`) contains behaviour and infrastructure without Material styling. Material is built on it, and you can use it to build your own design system.

| Package | Purpose |
|---|---|
| `@angular/cdk/overlay` | Floating panels (menus, tooltips, dialogs) with positioning |
| `@angular/cdk/portal` | Render a component or template somewhere else |
| `@angular/cdk/a11y` | Focus trap, focus monitor, live announcer, key managers |
| `@angular/cdk/drag-drop` | Draggable items and sortable lists |
| `@angular/cdk/scrolling` | Virtual scroll, scroll dispatcher |
| `@angular/cdk/layout` | `BreakpointObserver`, `MediaMatcher` |
| `@angular/cdk/clipboard` | Copy to clipboard |
| `@angular/cdk/table` | Unstyled data table core |
| `@angular/cdk/tree` | Unstyled tree |
| `@angular/cdk/bidi` | `Directionality` (LTR/RTL) |
| `@angular/cdk/testing` | Component harness API |
| `@angular/cdk/menu`, `listbox`, `dialog`, `accordion`, `stepper`, `text-field`, `observers`, `platform`, `coercion`, `collections`, `keycodes` | More primitives |

### Overlay

```ts
import { CdkConnectedOverlay, CdkOverlayOrigin } from '@angular/cdk/overlay';

@Component({
  selector: 'app-popover',
  imports: [CdkOverlayOrigin, CdkConnectedOverlay],
  template: `
    <button cdkOverlayOrigin #origin="cdkOverlayOrigin" (click)="open.set(!open())">Toggle</button>
    <ng-template
      cdkConnectedOverlay
      [cdkConnectedOverlayOrigin]="origin"
      [cdkConnectedOverlayOpen]="open()"
      [cdkConnectedOverlayHasBackdrop]="true"
      cdkConnectedOverlayBackdropClass="cdk-overlay-transparent-backdrop"
      (backdropClick)="open.set(false)"
      (detach)="open.set(false)">
      <div class="popover">Hello from the overlay</div>
    </ng-template>
  `,
})
export class PopoverComponent { open = signal(false); }
```

The overlay container is appended to `<body>`, so it escapes `overflow: hidden` and `z-index` stacking of parents. You must include the overlay styles; Material's theme does that. In a CDK-only project add `@use '@angular/cdk' as cdk; @include cdk.overlay();`... confirm the exact mixin name against your version (not verified here).

Programmatic form:

```ts
private overlay = inject(Overlay);
const ref = this.overlay.create({
  positionStrategy: this.overlay.position().global().centerHorizontally().centerVertically(),
  hasBackdrop: true,
  scrollStrategy: this.overlay.scrollStrategies.block(),
});
ref.attach(new ComponentPortal(MyPanelComponent));
ref.backdropClick().subscribe(() => ref.dispose());
```

### Portal

A portal describes content to be rendered into an outlet (`ComponentPortal`, `TemplatePortal`, `DomPortal`), displayed via `cdkPortalOutlet`:

```html
<ng-template [cdkPortalOutlet]="selectedPortal()"></ng-template>
```

### Accessibility utilities (a11y)

```ts
import { A11yModule, LiveAnnouncer, FocusMonitor } from '@angular/cdk/a11y';

private live = inject(LiveAnnouncer);
saved() { this.live.announce('Item saved', 'polite'); }
```

```html
<div cdkTrapFocus [cdkTrapFocusAutoCapture]="true"> ...modal content... </div>
<input cdkFocusInitial />
```

`FocusMonitor` tells you whether focus came from mouse, keyboard, touch or program (`focus-visible` styling), `ListKeyManager` and `FocusKeyManager` implement arrow-key navigation in lists. Covered in more depth in the i18n and accessibility note.

### Drag and drop

```ts
import { CdkDragDrop, DragDropModule, moveItemInArray, transferArrayItem } from '@angular/cdk/drag-drop';

@Component({
  selector: 'app-sortable',
  imports: [DragDropModule],
  template: `
    <div cdkDropList (cdkDropListDropped)="drop($event)" class="list">
      @for (t of tasks(); track t) {
        <div cdkDrag class="item">
          <span cdkDragHandle>::</span> {{ t }}
          <div *cdkDragPlaceholder class="placeholder"></div>
        </div>
      }
    </div>
  `,
})
export class SortableComponent {
  tasks = signal(['Write', 'Test', 'Ship']);
  drop(e: CdkDragDrop<string[]>) {
    this.tasks.update(list => {
      const copy = [...list];
      moveItemInArray(copy, e.previousIndex, e.currentIndex);
      return copy;
    });
  }
}
```

For multiple lists connect them: `cdkDropListGroup` or `[cdkDropListConnectedTo]`, and use `transferArrayItem` in the handler. Options: `cdkDragLockAxis`, `cdkDragBoundary`, `cdkDropListOrientation="horizontal"`, `cdkDragDisabled`.

Gotcha: the handler only reports indexes; **you** must mutate or recreate the data array (the CDK does not).

### Virtual scrolling

```html
<cdk-virtual-scroll-viewport itemSize="48" class="viewport">
  <div *cdkVirtualFor="let item of items; trackBy: trackById" class="row">{{ item.name }}</div>
</cdk-virtual-scroll-viewport>
```

```css
.viewport { height: 400px; }
```

The viewport needs a fixed height. `itemSize` is the pixel height of one row (fixed-size strategy). For variable heights use `autosize` (experimental package `@angular/cdk-experimental/scrolling`). `*cdkVirtualFor` is a structural directive; the `@for` block does not work with virtual scroll.

### Clipboard

```html
<button [cdkCopyToClipboard]="token()" (cdkCopyToClipboardCopied)="copied.set($event)">Copy</button>
```

```ts
private clipboard = inject(Clipboard);
this.clipboard.copy('text');
```

### CDK table and tree

`CdkTable` is the unstyled foundation of `mat-table` (same `*cdkColumnDef`, `*cdkCellDef` pattern). `CdkTree` with `FlatTreeControl` or the newer `childrenAccessor` input renders hierarchical data:

```html
<cdk-tree [dataSource]="nodes" [childrenAccessor]="children">
  <cdk-nested-tree-node *cdkTreeNodeDef="let node">{{ node.name }}</cdk-nested-tree-node>
</cdk-tree>
```

`MatTree` is the Material styled version. (The `childrenAccessor` API exists in recent versions; older code uses `TreeControl` classes.)

---

## 15. Component Harnesses and Testing

A **harness** is a test API for a component that hides its DOM structure, so tests do not break when the template changes.

```ts
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { HarnessLoader } from '@angular/cdk/testing';
import { MatButtonHarness } from '@angular/material/button/testing';
import { MatInputHarness } from '@angular/material/input/testing';
import { MatDialogHarness } from '@angular/material/dialog/testing';

describe('SignupComponent', () => {
  let loader: HarnessLoader;
  let fixture: ComponentFixture<SignupComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({ imports: [SignupComponent] }).compileComponents();
    fixture = TestBed.createComponent(SignupComponent);
    loader = TestbedHarnessEnvironment.loader(fixture);
  });

  it('enables submit when email is valid', async () => {
    const input = await loader.getHarness(MatInputHarness.with({ placeholder: 'Email' }));
    await input.setValue('a@b.com');
    const button = await loader.getHarness(MatButtonHarness.with({ text: 'Sign up' }));
    expect(await button.isDisabled()).toBe(false);
  });
});
```

For dialogs and overlays that live outside the fixture, use `TestbedHarnessEnvironment.documentRootLoader(fixture)`. Harnesses work in unit tests (`TestbedHarnessEnvironment`), and in e2e tests through other environments (Protractor is gone; Selenium/WebDriver environments exist or can be written). Write your own with `ComponentHarness` and `hostSelector`.

---

## 16. Responsive Design Patterns

### CSS first

```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 1rem;
}

@media (max-width: 599.98px) { .sidebar { display: none; } }
@container (min-width: 400px) { .card { flex-direction: row; } }  /* container queries */
```

Prefer CSS (grid, flex, `clamp()`, container queries, `min()`) over JavaScript. Use JS only when the template structure changes between sizes.

### BreakpointObserver

```ts
import { BreakpointObserver, Breakpoints } from '@angular/cdk/layout';
import { toSignal } from '@angular/core/rxjs-interop';
import { map } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class LayoutService {
  private bp = inject(BreakpointObserver);

  isHandset = toSignal(
    this.bp.observe(Breakpoints.Handset).pipe(map(r => r.matches)),
    { initialValue: false },
  );

  isTabletUp = toSignal(
    this.bp.observe('(min-width: 768px)').pipe(map(r => r.matches)),
    { initialValue: true },
  );
}
```

Predefined breakpoints: `XSmall`, `Small`, `Medium`, `Large`, `XLarge`, `Handset`, `Tablet`, `Web`, plus portrait/landscape variants. Use the signal in templates:

```html
@if (layout.isHandset()) { <app-bottom-nav /> } @else { <app-side-nav /> }
```

### Patterns

| Pattern | Technique |
|---|---|
| Navigation | `mat-sidenav` mode `over` on phones, `side` on desktop |
| Tables on small screens | Hide secondary columns, or switch to card list |
| Images | `NgOptimizedImage` with `sizes`/`srcset`; `ngSrc` and `priority` for LCP image |
| Typography | `clamp(1rem, 2vw + .5rem, 1.5rem)` |
| Touch targets | At least 44 by 44 CSS px; Material density -2 and lower is too small on touch |
| Viewport | `<meta name="viewport" content="width=device-width, initial-scale=1">` (generated by default) |

Gotcha: `BreakpointObserver` is unavailable on the server; the media query result during SSR is a default. Always supply an `initialValue` and prefer CSS to avoid hydration mismatches.

---

## 17. Dark Mode

### With Material 3

```scss
html {
  color-scheme: light dark;                    // follows the OS
  @include mat.theme((
    color: (primary: mat.$azure-palette, tertiary: mat.$blue-palette, theme-type: color-scheme),
    typography: Roboto,
  ));
}

// Manual override with a class or attribute
html.light { color-scheme: light; }
html.dark  { color-scheme: dark; }
```

With `theme-type: color-scheme`, Material emits `light-dark()` values, so the `color-scheme` property decides which side is used. This avoids shipping two CSS themes. `light-dark()` needs a reasonably modern browser (2024+); if you must support older ones, generate two themes (`theme-type: light` and `dark`) scoped to classes.

### A theme service

```ts
@Injectable({ providedIn: 'root' })
export class ThemeService {
  private doc = inject(DOCUMENT);
  private platform = inject(PLATFORM_ID);

  readonly mode = signal<'light' | 'dark' | 'system'>(this.initial());

  constructor() {
    effect(() => {
      const m = this.mode();
      this.doc.documentElement.style.colorScheme = m === 'system' ? 'light dark' : m;
      if (isPlatformBrowser(this.platform)) localStorage.setItem('theme', m);
    });
  }

  private initial(): 'light' | 'dark' | 'system' {
    if (!isPlatformBrowser(this.platform)) return 'system';
    return (localStorage.getItem('theme') as any) ?? 'system';
  }
}
```

### Detecting the preference

```ts
const prefersDark = matchMedia('(prefers-color-scheme: dark)').matches;
```

Or CSS only: `@media (prefers-color-scheme: dark) { :root { --app-bg: #121212; } }`.

### Gotchas

- Flash of wrong theme on load: set the class or `color-scheme` in a tiny inline script in `index.html` before Angular boots (remember CSP nonce rules), or store preference in a cookie so SSR can render it.
- Use theme variables (`--mat-sys-*`), never hard-coded hex values in components, or dark mode breaks.
- Check contrast in both modes.
- Images and shadows often need dark variants.

---

## 18. Other UI Libraries: PrimeNG and NG-ZORRO

Angular Material is not the only option.

| Library | Notes |
|---|---|
| **PrimeNG** | Very large component set (data table with grouping, tree table, charts, editors). Styled mode with design tokens and themes (Aura, Lara, Material, Nora), unstyled mode that pairs with Tailwind. Uses `providePrimeNG({ theme: { preset: Aura } })`. |
| **NG-ZORRO** | Ant Design for Angular. Enterprise-style components, strong table and form components, i18n, standalone since 17+. Uses `provideNzI18n`. |
| **Taiga UI** | Modern, large, standalone-first library. |
| **Spartan (spartan-ng)** | shadcn/ui-style headless primitives plus Tailwind styling. |
| **Angular CDK + your own CSS** | Maximum control for a custom design system. |
| **Angular Aria** (`@angular/aria`) | Headless, accessible primitives from the Angular team (see the accessibility note for its status). |

Choosing:

- Need Google look and first-party support: Angular Material.
- Need a rich data-heavy enterprise UI quickly: PrimeNG or NG-ZORRO.
- Heavy brand customisation: headless (CDK, Angular Aria, Spartan) plus Tailwind.

I did not verify the current provider function names for PrimeNG and NG-ZORRO against their latest releases; confirm in their docs.

---

## Quick Cheat Sheet

```text
COMPONENT STYLES
  styleUrl: './x.scss'       styles: `...`        encapsulation: ViewEncapsulation.Emulated|None|ShadowDom
  :host { display:block }    :host(.cls)          ::ng-deep = deprecated, avoid
  Prefer CSS variables for parent -> child customisation

GLOBAL STYLES
  angular.json "styles": [...]    stylePreprocessorOptions.includePaths
  Sass: @use / @forward (not @import); no "~" in node_modules imports

BINDINGS
  [class.x]="cond"   [class]="{a: x}"   [style.width.px]="w"   [style.--var]="v"

TAILWIND v4
  npm i tailwindcss @tailwindcss/postcss postcss
  .postcssrc.json: {"plugins":{"@tailwindcss/postcss":{}}}
  styles.css: @import "tailwindcss";

MATERIAL
  ng add @angular/material
  @use '@angular/material' as mat;
  html { color-scheme: light dark; @include mat.theme((color:(primary: mat.$azure-palette, theme-type: color-scheme), typography: Roboto, density: 0)); }
  Tokens: --mat-sys-primary, --mat-sys-surface, --mat-sys-on-surface
  Dialog: inject(MatDialog).open(Comp, {data}) ; MAT_DIALOG_DATA ; MatDialogRef
  Snackbar: inject(MatSnackBar).open(msg, action, {duration})
  Table: MatTableDataSource + MatSort + MatPaginator (set in ngAfterViewInit)
  Datepicker needs provideNativeDateAdapter() (or another adapter)

CDK
  overlay, portal, a11y (cdkTrapFocus, LiveAnnouncer, FocusMonitor), drag-drop (moveItemInArray),
  scrolling (cdk-virtual-scroll-viewport + *cdkVirtualFor), layout (BreakpointObserver),
  clipboard, table, tree, bidi, testing (harnesses)

RESPONSIVE / DARK
  CSS grid + media/container queries first; BreakpointObserver + toSignal for structural changes
  color-scheme + theme-type: color-scheme; avoid hard-coded colors
```

---

## Practice Questions

**1. What does `ViewEncapsulation.Emulated` actually do, and in which direction does the isolation work?**

<details><summary>Answer</summary>

Angular adds generated attributes (like `_ngcontent-ng-c123`) to the elements of a component's template and rewrites the component's selectors to include that attribute. The result is that component styles only match its own elements, so they do not leak out. The isolation is one-directional: global styles (including a Material theme or utility classes) still apply inside the component.
</details>

**2. Why is `::ng-deep` discouraged, and what should you use instead to customise a child component?**

<details><summary>Answer</summary>

It disables encapsulation for the selector, so the style becomes effectively global and tied to a child's internal DOM, which can break when the child changes. It is deprecated. Prefer CSS custom properties exposed by the child (such as Material `--mat-*` tokens or override mixins), inputs controlling appearance, or a scoped global style.
</details>

**3. How do you set up Tailwind CSS v4 in an Angular CLI project?**

<details><summary>Answer</summary>

Install `tailwindcss`, `@tailwindcss/postcss` and `postcss`; create `.postcssrc.json` with the `@tailwindcss/postcss` plugin; add `@import "tailwindcss";` to `src/styles.css`. Theme customisation goes in CSS with `@theme`. In scoped component stylesheets that use `@apply`, add `@reference` pointing to the global stylesheet.
</details>

**4. What does the `mat.theme` mixin produce, and how do you let a custom component follow the Material theme?**

<details><summary>Answer</summary>

It emits CSS custom properties (system variables such as `--mat-sys-primary`, `--mat-sys-surface`, `--mat-sys-on-surface`, typography and shape tokens) on the selector where it is included, for example `html`. Custom components use `var(--mat-sys-...)` in their CSS so they pick up colours, typography and dark mode automatically.
</details>

**5. Why must `MatTableDataSource.sort` and `.paginator` be assigned in `ngAfterViewInit` (or after the view queries resolve)?**

<details><summary>Answer</summary>

`MatSort` and `MatPaginator` instances are obtained from the template through view queries, which are not available until the view is initialised. Assigning earlier gives `undefined`. With signal queries (`viewChild`) you can assign in an `effect` or `ngAfterViewInit`.
</details>

**6. How do you implement server-side pagination and sorting with `mat-table`?**

<details><summary>Answer</summary>

Do not rely on `MatTableDataSource` client-side features. Listen to `(matSortChange)` on `matSort` and `(page)` on `mat-paginator`, call the API with sort, page index and page size, bind the returned rows as `[dataSource]`, and set the paginator `[length]` to the total count from the server.
</details>

**7. What must you do in a `cdkDropListDropped` handler, and why?**

<details><summary>Answer</summary>

Update your data yourself, for example with `moveItemInArray` (same list) or `transferArrayItem` (between connected lists). The CDK only moves the DOM visually and reports `previousIndex` and `currentIndex`; it does not change your array. With signals, create a new array and set or update the signal.
</details>

**8. How do you build an `isHandset` signal for responsive layout, and what is the SSR caveat?**

<details><summary>Answer</summary>

Use `toSignal(inject(BreakpointObserver).observe(Breakpoints.Handset).pipe(map(r => r.matches)), { initialValue: false })`. On the server there is no real viewport, so the result is a default, which can cause hydration mismatches or layout flash. Prefer CSS media and container queries when only styling changes, and use the signal when the template structure must change.
</details>

**9. What is a component harness and why use it for Material tests?**

<details><summary>Answer</summary>

A harness is a class exposing a stable test API for a component (for example `MatButtonHarness.with({text})`, `getHarness`, `setValue`, `isDisabled`). Tests then do not depend on internal DOM or CSS classes, so Material upgrades or template refactors do not break them. Use `TestbedHarnessEnvironment.loader(fixture)`, and `documentRootLoader` for overlays such as dialogs.
</details>

**10. How do you support both light and dark mode with Material 3 without shipping two stylesheets?**

<details><summary>Answer</summary>

Use `color-scheme: light dark` on `html` and `theme-type: color-scheme` in `mat.theme`, so Material emits `light-dark()` colour values. The browser picks the side according to `color-scheme`, which can follow the OS or be forced to `light` or `dark` through a class or a theme service. Components should consume `--mat-sys-*` variables rather than fixed colours, and old browsers without `light-dark()` need separately scoped light and dark themes.
</details>
