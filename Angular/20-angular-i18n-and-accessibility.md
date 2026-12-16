# Angular Internationalization (i18n) and Accessibility

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [i18n Concepts and Vocabulary](#1-i18n-concepts-and-vocabulary)
2. [Marking Text in Templates with the i18n Attribute](#2-marking-text-in-templates-with-the-i18n-attribute)
3. [Marking Text in TypeScript with $localize](#3-marking-text-in-typescript-with-localize)
4. [ICU Expressions: Plural and Select](#4-icu-expressions-plural-and-select)
5. [Extracting Messages and Translation Formats](#5-extracting-messages-and-translation-formats)
6. [Configuring Locales and Building per Locale](#6-configuring-locales-and-building-per-locale)
7. [Locale Data, LOCALE_ID and Locale-Aware Pipes](#7-locale-data-locale_id-and-locale-aware-pipes)
8. [Runtime Translation Libraries](#8-runtime-translation-libraries)
9. [Right-to-Left (RTL) Support](#9-right-to-left-rtl-support)
10. [Accessibility Fundamentals in Angular](#10-accessibility-fundamentals-in-angular)
11. [ARIA in Angular Templates](#11-aria-in-angular-templates)
12. [Focus Management](#12-focus-management)
13. [CDK a11y Toolkit](#13-cdk-a11y-toolkit)
14. [Keyboard Navigation and Route Change Announcements](#14-keyboard-navigation-and-route-change-announcements)
15. [Accessible Forms](#15-accessible-forms)
16. [Color Contrast and Visual Design](#16-color-contrast-and-visual-design)
17. [Angular Aria (@angular/aria)](#17-angular-aria-angulararia)
18. [Testing Accessibility](#18-testing-accessibility)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. i18n Concepts and Vocabulary

**Internationalization (i18n)** is preparing an app so it can support many languages and regions. **Localization (l10n)** is producing the actual translation and regional formats for one locale. (The numbers are the count of letters between the first and last letter.)

A **locale** is an identifier such as `en-US`, `fr`, `fr-CA`, `ar-EG`, `hi`. It controls:

- language (the text)
- date, time, number, currency and percent formats
- plural rules (English has two forms; Russian and Arabic have more)
- text direction (LTR or RTL)

Angular has two translation strategies:

| | Build-time (built-in `@angular/localize`) | Runtime (ngx-translate, Transloco, etc.) |
|---|---|---|
| When translated | At build, one bundle per locale | In the browser, JSON loaded on demand |
| Switching language | Navigate to another URL/deployment (reload) | Instant, no reload |
| Performance | Fastest at runtime, no library | Small runtime cost and a library |
| Deployment | One app per locale (`/en/`, `/fr/`) | Single app |
| Plurals/ICU | Native ICU in templates | Library-specific (ICU via messageformat plugin) |
| Tooling | `ng extract-i18n`, XLIFF | JSON files, translation management systems |

The built-in approach is the "Angular way" and is what the docs call i18n. It makes the best sense when you can deploy per locale and users rarely switch language mid-session.

---

## 2. Marking Text in Templates with the i18n Attribute

Install the package (provides `$localize` and the tooling):

```bash
ng add @angular/localize
```

This adds `@angular/localize` and a `/// <reference types="@angular/localize" />` to your TypeScript config / main file.

### Basic usage

```html
<h1 i18n>Welcome to our store</h1>
```

The text of the element becomes a translatable message. Extraction finds it. The attribute has no visible effect in the source language.

### Meaning, description and custom ID

```html
<h1 i18n="site header|Greeting on the home page@@homeGreeting">Hello, welcome!</h1>
```

Syntax: `i18n="meaning|description@@customId"`.

| Part | Purpose |
|---|---|
| meaning | Disambiguates identical texts with different senses (e.g. "Right" as direction vs correctness). Different meanings produce different messages |
| description | Context for translators |
| `@@customId` | A stable ID. Without it, Angular generates an ID from the content, which changes if the text changes, losing existing translations |

**Always set custom IDs** (or use a stable ID strategy) on messages you plan to maintain over time.

### Attributes

```html
<img src="logo.png" i18n-alt alt="Company logo" />
<input i18n-placeholder placeholder="Search products" />
<button i18n-title="@@saveTitle" title="Save the document">Save</button>
```

Prefix the attribute name with `i18n-`.

### Interpolation and nested elements

```html
<p i18n>Hello, {{ user().name }}! You have <strong>{{ count() }}</strong> messages.</p>
```

Interpolations become placeholders (`INTERPOLATION`, `START_BOLD_TEXT`, ...) in the extracted file. Translators can reorder them for languages with different word order. You can name placeholders for clarity with `{{ user().name // i18n(ph="userName") }}`.

### Without an element: `<ng-container>`

```html
<ng-container i18n>Terms and conditions</ng-container>
```

`ng-container` adds no DOM element. Use it when you do not want an extra wrapper.

### Control flow

Blocks like `@if` and `@for` are not translated as a unit; mark the text inside each branch. Marking the element that contains an `@if` with `i18n` is an error-prone pattern; keep `i18n` on leaf text.

### Gotchas

1. Do not build sentences by concatenating several `i18n` fragments. Word order differs between languages, so translate the whole sentence.
2. Changing the source text without a custom ID changes the generated ID.
3. `i18n` marks the content for the current component only; it does not cascade to child components.

---

## 3. Marking Text in TypeScript with $localize

For text in code (messages, titles, error strings) use the **tagged template** `$localize`:

```ts
import '@angular/localize/init';  // only needed if not set up by ng add (polyfill/global)

export class ToastService {
  saved()   { return $localize`Changes saved`; }
  hello(n: string) { return $localize`Hello, ${n}:userName:!`; }  // named placeholder
  withMeta() { return $localize`:site title|Heading of the home page@@homeTitle:Welcome`; }
}
```

Syntax inside the backticks: the **metadata block** goes first, between colons, `:meaning|description@@id:`, then the text. Placeholders can be named with `${value}:name:`.

Facts:

- `$localize` is a global defined by `@angular/localize/init`. `ng add @angular/localize` imports it in the polyfills so the application builder includes it.
- In a **localized build** the compiler replaces `$localize` calls with translated strings at build time, so there is no runtime cost.
- In an **un-localized** build (e.g. `ng serve` with the source locale) it just returns the source text.
- It must be used with the tagged-template syntax. Calling `$localize('text')` as a function or passing a variable (`$localize\`${text}\``) does not extract anything useful.

### Using it for runtime lookups

```ts
const labels = {
  open:   $localize`:@@status.open:Open`,
  closed: $localize`:@@status.closed:Closed`,
} as const;
```

Evaluate `$localize` where the text is needed (e.g. inside a method or at module scope in a locale-specific bundle), not in one shared constant file loaded before translations apply, when using runtime loading.

---

## 4. ICU Expressions: Plural and Select

**ICU message format** handles plural rules and gender/choice inside a single translatable message.

### Plural

```html
<span i18n>
  Updated {minutes, plural,
    =0 {just now}
    =1 {one minute ago}
    other {{{ minutes }} minutes ago}}
</span>
```

Anatomy: `{ variable, plural, case {text} case {text} other {text} }`.

- Exact matches: `=0`, `=1`, `=2`.
- CLDR plural categories: `zero`, `one`, `two`, `few`, `many`, `other`. Which are used depends on the target language (translators add `few`/`many` for Polish, Arabic, etc.).
- **`other` is required.**
- Use `{{ minutes }}` interpolation inside the text; inside ICU the interpolation braces look doubled-up, as above.

### Select

```html
<span i18n>
  The author is {gender(), select,
    male {male}
    female {female}
    other {other}}
</span>
```

`select` chooses text by matching a string value. Used for gender, status, type.

### Nested

```html
<span i18n>
  Updated: {minutes, plural,
    =0 {just now}
    =1 {one minute ago}
    other {{{ minutes }} minutes ago by {gender, select, male {male} female {female} other {other}}}}
</span>
```

### Why not `@if` for plurals

An `@if (n === 1)` approach hard-codes English plural rules. ICU delegates them to the translator and CLDR data.

### ICU in TypeScript

`$localize` does not support ICU directly. If you need plural logic in code use `Intl.PluralRules`, or a runtime library (section 8), or keep the plural message in the template.

---

## 5. Extracting Messages and Translation Formats

```bash
ng extract-i18n                                  # default format: xlf (XLIFF 1.2)
ng extract-i18n --format=xlf2 --output-path=src/locale
ng extract-i18n --format=json --output-path=src/locale
ng extract-i18n --format=xmb --output-path=src/locale
```

Output is by default `messages.xlf` (name configurable with `--out-file`). It collects every `i18n` attribute and `$localize` in the project.

### Supported formats

| Format | Option | Extension | Notes |
|---|---|---|---|
| XLIFF 1.2 | `xlf` | `.xlf` | Default; widely supported by translation tools |
| XLIFF 2.0 | `xlf2` | `.xlf` | Newer standard |
| XMB / XTB | `xmb` | `.xmb` source, `.xtb` translations | Google format; source and translation are separate formats |
| JSON | `json` | `.json` | Simple key-value; no metadata |
| ARB | `arb` | `.arb` | Application Resource Bundle |
| Legacy message ID JSON | `legacy-migrate` | | For migrating old IDs |

### A source file and its translation

```xml
<!-- messages.xlf (source, generated) -->
<trans-unit id="homeGreeting" datatype="html">
  <source>Hello, welcome!</source>
  <context-group purpose="location">
    <context context-type="sourcefile">src/app/home.html</context>
    <context context-type="linenumber">3</context>
  </context-group>
  <note priority="1" from="description">Greeting on the home page</note>
  <note priority="1" from="meaning">site header</note>
</trans-unit>
```

Copy it to `messages.fr.xlf` and add `<target>`:

```xml
<trans-unit id="homeGreeting" datatype="html">
  <source>Hello, welcome!</source>
  <target>Bonjour, bienvenue !</target>
</trans-unit>
```

(In the XMB flow the translated file is `.xtb`.)

### Workflow

1. Mark text, run `ng extract-i18n`.
2. Send the file to translators or a translation management system (Lokalise, Crowdin, Phrase, Transifex all read XLIFF).
3. Receive `messages.<locale>.xlf` files and add them to the repo.
4. Build. Rerun the extraction regularly and diff to find new messages. Missing translations are reported at build time as warnings (configurable to errors).

```json
"i18nMissingTranslation": "error"    // in the build options: "warning" (default) | "error" | "ignore"
```

---

## 6. Configuring Locales and Building per Locale

### angular.json

```json
{
  "projects": {
    "my-app": {
      "i18n": {
        "sourceLocale": "en-US",
        "locales": {
          "fr": { "translation": "src/locale/messages.fr.xlf", "baseHref": "/fr/" },
          "hi": "src/locale/messages.hi.xlf",
          "ar": { "translation": ["src/locale/messages.ar.xlf", "src/locale/extra.ar.xlf"] }
        }
      },
      "architect": {
        "build": {
          "options": {
            "localize": true
          },
          "configurations": {
            "production": { "localize": true },
            "development": { "localize": ["fr"] }
          }
        }
      }
    }
  }
}
```

| Setting | Meaning |
|---|---|
| `sourceLocale` | Locale of the text in the templates (default `en-US`) |
| `locales.<id>` | Path (or array of paths) to translation files; object form allows `baseHref` |
| `localize` | `true` builds all locales; an array builds specific ones; `false` builds only the source locale |
| `i18nMissingTranslation` | Behaviour for missing translations |
| `subPath` | Output subfolder (default is the locale ID) |

### Output

```
dist/my-app/browser/
  en-US/   index.html, main-*.js ...
  fr/
  hi/
  ar/
```

Each folder is a complete, independent app. Serve them at paths and set the `<base href>` (the `baseHref` option and `subPath` do this automatically).

### Serving during development

`ng serve` can serve only **one** locale at a time:

```bash
ng serve --configuration=fr-dev       # a configuration with "localize": ["fr"]
```

Define a configuration for each locale you want to run.

```json
"configurations": {
  "fr-dev": { "localize": ["fr"], "optimization": false, "sourceMap": true }
}
```

### Deployment

A locale switcher is just a link to another URL:

```html
<a href="/fr/">Francais</a>
<a href="/en-US/">English</a>
```

A web server (Nginx) can redirect by `Accept-Language`. Each locale folder needs its own SPA fallback (`try_files $uri /fr/index.html`).

### SSR and i18n

Server rendering with i18n produces per-locale server bundles. The details differ by builder version; check the SSR documentation for your Angular version (I did not verify the exact output layout).

### Limitations

- Translation applies at build time, so the user changing language mid-session means loading another build.
- Text that is not marked is not translated.
- You cannot translate text that comes from the server (API content); localize that on the backend.

---

## 7. Locale Data, LOCALE_ID and Locale-Aware Pipes

### What locale data is

Angular ships data for dates, numbers, currency and plurals for many locales (generated from CLDR). In a **localized build** (section 6) the correct data is automatically included for that build's locale.

### Runtime locale data

For runtime-switching apps (not using localized builds), register data yourself:

```ts
// main.ts / app.config.ts
import { registerLocaleData } from '@angular/common';
import localeFr from '@angular/common/locales/fr';
import localeFrExtra from '@angular/common/locales/extra/fr';

registerLocaleData(localeFr, 'fr', localeFrExtra);   // extra data is optional
```

```ts
import { LOCALE_ID } from '@angular/core';

export const appConfig: ApplicationConfig = {
  providers: [{ provide: LOCALE_ID, useValue: 'fr' }],
};
```

`LOCALE_ID` is the default locale used by all locale-aware pipes (`date`, `number`, `currency`, `percent`, `i18nPlural`). `en-US` is always built in; every other locale must be registered.

### Dynamic LOCALE_ID

```ts
{ provide: LOCALE_ID, useFactory: () => localStorage.getItem('locale') ?? 'en-US' }
```

`LOCALE_ID` is read once at injector creation; changing it later does not update pipes already created. Switching language usually means a reload.

### Locale-aware pipes

```html
{{ today | date:'longDate' }}                       <!-- uses LOCALE_ID -->
{{ today | date:'short':undefined:'fr' }}           <!-- explicit locale (4th arg) -->
{{ 1234567.891 | number:'1.0-2' }}                  <!-- 1,234,567.89 in en-US -->
{{ 1234567.891 | number:'1.0-2':'de' }}             <!-- 1.234.567,89 -->
{{ 0.256 | percent:'1.0-1' }}                       <!-- 25.6% -->
{{ 99.5 | currency:'EUR':'symbol':'1.2-2':'fr' }}   <!-- 99,50 EUR -->
{{ count | i18nPlural: pluralMap }}
{{ gender | i18nSelect: genderMap }}
```

Pipe argument summaries:

| Pipe | Arguments |
|---|---|
| `date` | `format`, `timezone`, `locale` |
| `number` | `digitsInfo` (`minInt.minFrac-maxFrac`), `locale` |
| `currency` | `currencyCode`, `display` (`symbol`/`code`/`symbol-narrow`), `digitsInfo`, `locale` |
| `percent` | `digitsInfo`, `locale` |

Programmatic equivalents: `formatDate`, `formatNumber`, `formatCurrency`, `formatPercent`, `getLocaleDayNames`, etc., all from `@angular/common`. Or use the standard `Intl.DateTimeFormat` / `Intl.NumberFormat` APIs, which are built into browsers and need no registration:

```ts
new Intl.NumberFormat('fr', { style: 'currency', currency: 'EUR' }).format(99.5);
new Intl.RelativeTimeFormat('es', { numeric: 'auto' }).format(-1, 'day');   // "ayer"
```

### Gotchas

1. Using the `date` pipe with a non-default locale that was not registered throws "Missing locale data for the locale".
2. The currency code is not derived from the locale; you pass `'USD'`, `'INR'`.
3. Date and time zone: without the `timezone` argument the browser's local zone is used.
4. Material's datepicker has its own locale via `MAT_DATE_LOCALE`.

---

## 8. Runtime Translation Libraries

When users switch language without reloading, or translations are loaded from an API, use a runtime library.

| | ngx-translate | Transloco | Built-in `@angular/localize` |
|---|---|---|---|
| Switch at runtime | Yes | Yes | No (separate builds) |
| Translation files | JSON, loaded over HTTP | JSON, loaded over HTTP, scoped and lazy | XLIFF/JSON compiled in |
| Template usage | `{{ 'KEY' \| translate }}`, `[translate]` directive | `*transloco="let t"` and `t('key')`, pipe | `i18n` attribute |
| Plural/ICU | Via `ngx-translate-messageformat-compiler` plugin | Via messageformat plugin | Native |
| Lazy loading by feature | Possible, manual | Built-in scopes | N/A |
| Extras | Simple, very widespread | Key extraction tooling (`transloco-keys-manager`), testing helpers, SSR support, signal API | Smallest runtime |
| Typed keys | Limited | Supported with additional tooling | Not applicable |

### ngx-translate sketch

```ts
// app.config.ts
import { provideTranslateService } from '@ngx-translate/core';
import { provideTranslateHttpLoader } from '@ngx-translate/http-loader';

providers: [
  provideHttpClient(),
  provideTranslateService({
    lang: 'en',
    fallbackLang: 'en',
    loader: provideTranslateHttpLoader({ prefix: '/assets/i18n/', suffix: '.json' }),
  }),
]
```

```html
<h1>{{ 'HOME.TITLE' | translate }}</h1>
<p>{{ 'HOME.GREETING' | translate: { name: user().name } }}</p>
```

```ts
private translate = inject(TranslateService);
switchTo(lang: string) { this.translate.use(lang); }
```

### Transloco sketch

```html
<ng-container *transloco="let t">
  <h1>{{ t('home.title') }}</h1>
</ng-container>
```

```ts
private transloco = inject(TranslocoService);
switchTo(lang: string) { this.transloco.setActiveLang(lang); }
```

I wrote these from memory of the libraries' documentation. Both libraries changed provider APIs across major versions (older versions use `TranslateModule.forRoot` / `TranslocoModule` and `provideTransloco`), so verify against the version you install.

### Which to choose

- **Built-in** if you can deploy per locale, want zero runtime library and native ICU.
- **Transloco** for new runtime projects: active, lazy scopes, good DX.
- **ngx-translate** is extremely common in existing codebases and simple.
- Mixing both approaches in one app is unnecessary and confusing.

---

## 9. Right-to-Left (RTL) Support

Arabic, Hebrew, Persian and Urdu are written right to left. A correct RTL app mirrors layout.

```html
<html lang="ar" dir="rtl">
```

Set `lang` and `dir` on the document per locale (for localized builds, the `index.html` per locale can be templated, or set them at runtime):

```ts
inject(DOCUMENT).documentElement.dir = 'rtl';
inject(DOCUMENT).documentElement.lang = 'ar';
```

### Use CSS logical properties

```css
/* instead of left/right */
.card {
  margin-inline-start: 1rem;     /* margin-left in LTR, margin-right in RTL */
  padding-inline: 1rem 2rem;
  border-inline-start: 4px solid var(--accent);
  text-align: start;
  inset-inline-end: 0;
}
```

Flexbox and grid automatically reverse in RTL; `float: left` and `left:` do not. Icons that imply direction (arrows, chevrons) must be flipped: `[dir=rtl] .chevron { transform: scaleX(-1); }`.

### CDK Directionality

```ts
import { Directionality } from '@angular/cdk/bidi';

private dir = inject(Directionality);       // dir.value: 'ltr' | 'rtl', dir.change observable
```

Angular Material and CDK components read direction from the nearest `dir` attribute. Bidirectional text inside LTR content: use `<bdi>` or `dir="auto"` for user-generated strings.

---

## 10. Accessibility Fundamentals in Angular

Accessibility (a11y) means people with disabilities can use your app: screen reader users, keyboard-only users, low vision, color blind, motor impairments, cognitive differences. The standard is **WCAG** (Web Content Accessibility Guidelines), typically targeting level AA (2.1 or 2.2).

Angular does not make an app accessible automatically; it gives you tools. The most valuable habit is **semantic HTML**:

```html
<!-- Bad: div soup with click handlers -->
<div class="btn" (click)="save()">Save</div>

<!-- Good: native button gives focus, Enter/Space, role, disabled state for free -->
<button type="button" (click)="save()">Save</button>
```

Use native elements:

| Need | Use | Avoid |
|---|---|---|
| Action | `<button>` | `<div (click)>` |
| Navigation | `<a href>` or `<a routerLink>` | `<span (click)="navigate()">` |
| Page regions | `<header> <nav> <main> <aside> <footer>` | Generic `<div>`s |
| Headings | `<h1>`..`<h6>` in order, one `h1` | Styled `<div class="title">` |
| Lists | `<ul>/<ol>/<li>` | Repeated divs |
| Data | `<table>` with `<th scope>` | Div grids for tabular data |
| Form fields | `<label for>` + `<input>` | Placeholder as label |

Page-level basics:

- `<html lang="en">` (and update for localized builds).
- A descriptive `<title>` per route (Angular's `title` route property or `TitleStrategy`).
- A **skip link** as the first focusable element: `<a class="skip" href="#main">Skip to content</a>` with `<main id="main" tabindex="-1">`.
- Meaningful `alt` text for images; `alt=""` for decorative ones. With `NgOptimizedImage` set `alt` too.
- Never remove focus outlines without a replacement (`:focus-visible`).

### Making `routerLink` accessible

`<a routerLink="/home">` renders a real anchor with `href`, so middle-click and screen readers work. `routerLinkActive` + `ariaCurrentWhenActive="page"` sets `aria-current` on the active link:

```html
<a routerLink="/home" routerLinkActive="active" ariaCurrentWhenActive="page">Home</a>
```

---

## 11. ARIA in Angular Templates

ARIA (Accessible Rich Internet Applications) attributes add semantics when native HTML is not enough. **First rule of ARIA: do not use ARIA if a native element does the job.**

### Binding ARIA attributes

ARIA attributes are DOM **attributes**, so bind them with `attr.`:

```html
<button [attr.aria-expanded]="open()" [attr.aria-controls]="'menu-' + id" (click)="toggle()">Menu</button>
<ul [id]="'menu-' + id" [hidden]="!open()">...</ul>

<div role="alert" [attr.aria-live]="'assertive'">{{ error() }}</div>
<span [attr.aria-label]="label()"></span>
```

Notes:

- Modern browsers also reflect ARIA as DOM properties (`ariaExpanded`, `ariaLabel`) and Angular supports the property form: `[ariaExpanded]="open()"` and static `aria-label="Close"` work. In Angular, `[attr.aria-*]` remains the most compatible and explicit choice. Static attributes need no binding: `aria-label="Close"`.
- A common error: `[aria-label]="x"` (without `attr.`) fails with "Can't bind to 'aria-label' since it isn't a known property".
- `[attr.aria-expanded]="open()"` renders `"true"`/`"false"`. If the value is `null` or `undefined` the attribute is removed.

### Common ARIA patterns

| Attribute | Use |
|---|---|
| `aria-label` / `aria-labelledby` | Accessible name when no visible text, or to point to an existing element |
| `aria-describedby` | Link to help or error text |
| `aria-expanded`, `aria-controls`, `aria-haspopup` | Disclosure, menus, comboboxes |
| `aria-live` (`polite`/`assertive`), `role="status"`, `role="alert"` | Announce dynamic updates |
| `aria-hidden="true"` | Hide decorative content from AT (never on focusable elements) |
| `aria-current` | Current item in nav/steps |
| `aria-busy`, `aria-invalid`, `aria-required` | State |
| `role` | Only when native semantics are unavailable (`role="tablist"`, `dialog`, `alert`) |

### A host-bound accessible component

```ts
@Component({
  selector: 'app-toggle',
  host: {
    role: 'switch',
    tabindex: '0',
    '[attr.aria-checked]': 'checked()',
    '(click)': 'toggle()',
    '(keydown.space)': 'toggle(); $event.preventDefault()',
    '(keydown.enter)': 'toggle()',
  },
  template: `<ng-content />`,
})
export class ToggleComponent {
  checked = model(false);
  toggle() { this.checked.update(v => !v); }
}
```

Again: a native `<input type="checkbox" role="switch">` is usually better.

### Attribute selectors for native elements

Build components on native elements by using an attribute selector (`button[appPrimary]`) rather than wrapping a native element inside a custom element, so the native semantics and attributes stay intact (this is how Angular Material buttons work).

---

## 12. Focus Management

Single-page apps change content without a full page load, so the browser does not reset focus or announce anything. You must manage it.

### Moving focus programmatically

```ts
@Component({
  template: `
    <h2 #heading tabindex="-1">Order details</h2>
  `,
})
export class OrderComponent {
  private heading = viewChild.required<ElementRef<HTMLElement>>('heading');

  constructor() {
    afterNextRender(() => this.heading().nativeElement.focus());
  }
}
```

- `tabindex="-1"` makes a non-interactive element focusable by script but not in the tab order.
- Avoid positive `tabindex` values.
- Use `afterNextRender` (or `afterRenderEffect`) so the DOM exists before you focus.

### Typical rules

| Situation | Focus goes to |
|---|---|
| Dialog opens | First focusable element (or heading) inside; trap focus |
| Dialog closes | The element that opened it |
| Item is deleted | Next item, or the list container/heading |
| Route changes | Main heading or the `main` landmark (see section 14) |
| Validation fails on submit | The first invalid field (or an error summary) |
| Menu opens | First menu item; Escape returns focus to the trigger |

### Focus visible

```css
:focus-visible { outline: 3px solid var(--focus, #1a73e8); outline-offset: 2px; }
```

---

## 13. CDK a11y Toolkit

The `@angular/cdk/a11y` package implements many of those behaviours.

### FocusTrap

```html
<div cdkTrapFocus [cdkTrapFocusAutoCapture]="true" role="dialog" aria-modal="true" aria-labelledby="t">
  <h2 id="t">Settings</h2>
  <input cdkFocusInitial />
  <button>Close</button>
</div>
```

- `cdkTrapFocus` keeps Tab inside the container.
- `cdkTrapFocusAutoCapture` focuses the first tabbable on creation and **restores focus to the previously focused element when destroyed**.
- `cdkFocusInitial` selects the initial focus target.
- Programmatic: `FocusTrapFactory.create(element)`.
- Material dialogs, sidenavs (over mode) and menus already do this.

### LiveAnnouncer

```ts
import { LiveAnnouncer } from '@angular/cdk/a11y';

private live = inject(LiveAnnouncer);

onSaved() { this.live.announce('Draft saved', 'polite'); }
onError() { this.live.announce('Upload failed', 'assertive'); }
```

It maintains a visually hidden `aria-live` region and writes messages into it. Use `polite` by default; `assertive` interrupts the user and should be rare. `clear()` removes pending text.

### FocusMonitor

```ts
private monitor = inject(FocusMonitor);
ngAfterViewInit() {
  this.monitor.monitor(this.el.nativeElement, true).subscribe(origin => {
    // origin: 'mouse' | 'keyboard' | 'touch' | 'program' | null
  });
}
ngOnDestroy() { this.monitor.stopMonitoring(this.el.nativeElement); }
```

Or declaratively: `<button cdkMonitorElementFocus>` adds classes `cdk-focused`, `cdk-keyboard-focused`, `cdk-mouse-focused`, etc., which you style.

### ListKeyManager family

```ts
import { FocusKeyManager, ActiveDescendantKeyManager } from '@angular/cdk/a11y';

class MenuComponent implements AfterViewInit {
  items = viewChildren(MenuItemDirective);          // must implement Highlightable/FocusableOption
  private km!: FocusKeyManager<MenuItemDirective>;

  ngAfterViewInit() {
    this.km = new FocusKeyManager(this.items)       // accepts a QueryList or, in recent versions, a signal/array
      .withWrap()
      .withHomeAndEnd()
      .withTypeAhead();
  }

  @HostListener('keydown', ['$event'])
  onKey(e: KeyboardEvent) { this.km.onKeydown(e); }
}
```

- `FocusKeyManager` moves real DOM focus (roving tabindex style).
- `ActiveDescendantKeyManager` keeps focus on the container and updates `aria-activedescendant` (used by listboxes/comboboxes).
- Options: `withWrap`, `withVerticalOrientation`, `withHorizontalOrientation('ltr'|'rtl')`, `withHomeAndEnd`, `withTypeAhead`, `skipPredicate`.

### Others

- `InteractivityChecker`: is an element focusable, tabbable, visible, disabled?
- `AriaDescriber`: attach `aria-describedby` text from code.
- `HighContrastModeDetector` and the helper CSS mixins, `cdk-visually-hidden` class (`@include cdk.a11y-visually-hidden()`), `cdkAriaLive` directive.

---

## 14. Keyboard Navigation and Route Change Announcements

### Keyboard requirements

- Everything operable with a mouse is operable with the keyboard.
- Logical tab order matches visual order (follow DOM order; avoid reordering with CSS `order` or absolute positioning that breaks it).
- No keyboard traps except intentional ones (modals) with an escape route.
- Composite widgets (tabs, menus, listboxes, trees, grids) use **one tab stop** and arrow keys inside (roving tabindex or `aria-activedescendant`).

Angular key event filters:

```html
<div tabindex="0"
     (keydown.enter)="activate()"
     (keydown.space)="activate(); $event.preventDefault()"
     (keydown.escape)="close()"
     (keydown.arrowdown)="next()"
     (keydown.shift.tab)="..."></div>
```

### Announcing route changes

A screen reader user does not hear "new page loaded" in an SPA. Three practical steps:

1. Set a unique page title per route (`{ path: 'orders', title: 'Orders', component: ... }`). Screen readers and the browser history use it.
2. Announce the navigation and/or move focus.
3. Provide a skip link.

```ts
@Injectable({ providedIn: 'root' })
export class RouteAnnouncer {
  private router = inject(Router);
  private title = inject(Title);
  private live = inject(LiveAnnouncer);
  private doc = inject(DOCUMENT);

  init() {
    this.router.events.pipe(filter(e => e instanceof NavigationEnd)).subscribe(() => {
      // wait until the new title has been applied
      setTimeout(() => {
        this.live.announce(`${this.title.getTitle()} page loaded`, 'polite');
        const main = this.doc.querySelector<HTMLElement>('main');
        main?.focus();     // main has tabindex="-1"
      }, 100);
    });
  }
}
```

```ts
// in app.config.ts
provideAppInitializer(() => inject(RouteAnnouncer).init())
```

Choose either announce-then-leave-focus or move-focus-to-heading; doing both can produce duplicate speech. Test with a real screen reader.

### Router focus option

The router has `scrollPositionRestoration` and `anchorScrolling`, but it does not move focus automatically. Some newer versions may offer more; check the router docs for your version (not verified).

---

## 15. Accessible Forms

```html
<form [formGroup]="form" (ngSubmit)="submit()" novalidate>
  <div class="field">
    <label for="email">Email address</label>
    <input id="email" type="email" formControlName="email"
           autocomplete="email"
           [attr.aria-invalid]="email.invalid && email.touched"
           [attr.aria-describedby]="email.invalid && email.touched ? 'email-err' : 'email-hint'"
           aria-required="true" />
    <p id="email-hint" class="hint">We will send a receipt here.</p>
    @if (email.invalid && email.touched) {
      <p id="email-err" class="error" role="alert">
        @if (email.hasError('required')) { Email is required. }
        @else if (email.hasError('email')) { Enter a valid email address. }
      </p>
    }
  </div>
  <button type="submit">Create account</button>
</form>
```

Checklist:

1. Every control has a **visible `<label>`** associated by `for`/`id` (or wrapping). Placeholders are not labels.
2. Group related controls with `<fieldset>` and `<legend>` (radio groups, address blocks).
3. Mark required fields in text and with `required`/`aria-required`; do not rely on color or an asterisk alone.
4. Errors: describe in text, link with `aria-describedby`, set `aria-invalid`, and announce (`role="alert"` or live region) or focus an **error summary** after failed submit.
5. Use correct `type` and `autocomplete` values (WCAG 1.3.5).
6. Do not disable the submit button as the only feedback; let the user submit and explain what is wrong.
7. Do not use `maxlength` silently truncating without warning.
8. Angular Material form fields wire `aria-describedby` (hint/error) and labels for you; keep `mat-label`.

Focus the first invalid control on submit:

```ts
submit() {
  if (this.form.invalid) {
    this.form.markAllAsTouched();
    this.host.nativeElement.querySelector<HTMLElement>('.ng-invalid[formControlName], .ng-invalid input')?.focus();
    return;
  }
}
```

---

## 16. Color Contrast and Visual Design

WCAG 2.x AA contrast ratios:

| Content | Minimum ratio |
|---|---|
| Normal text (under 18pt, or 14pt bold) | 4.5 to 1 |
| Large text | 3 to 1 |
| UI components and graphical objects (borders of inputs, icons, focus indicators) | 3 to 1 |

Guidelines:

- Never convey meaning by color alone (add icon, text, pattern). Error state should not be only red.
- Support zoom to 200% and reflow at 320 CSS px wide without horizontal scrolling. Use relative units (`rem`).
- Respect user preferences: `prefers-reduced-motion`, `prefers-contrast`, `prefers-color-scheme`, `forced-colors` (Windows High Contrast):

```css
@media (forced-colors: active) {
  .btn { border: 1px solid ButtonText; }
}
@media (prefers-contrast: more) { :root { --border: #000; } }
```

- Target size: at least 24 by 24 CSS px (WCAG 2.2 AA), recommended 44 by 44.
- Do not set `user-scalable=no` in the viewport meta.
- Angular Material M3 themes are designed to meet AA contrast with their palettes, but customised tokens can break it; verify.

---

## 17. Angular Aria (@angular/aria)

`@angular/aria` is a package from the Angular team that provides **headless, accessible directives** for common WAI-ARIA patterns: you supply markup and styles, the directives supply roles, ARIA state, focus and keyboard behaviour.

Status (honest): the package exists on npm (I inspected version 22.3.3). It was introduced during the v21 cycle as **developer preview**. I could not confirm whether it is stable in v22, so check the current Angular docs before using it in production; APIs in preview can change.

The package ships these entry points (verified from the package contents): `accordion`, `combobox`, `grid`, `listbox`, `menu`, `tabs`, `toolbar`, `tree`, each with a `-testing` entry point for harnesses.

Directive selectors I verified in the tabs, listbox and menu builds:

```
Tabs:    [ngTabs]  [ngTabList]  [ngTab]  [ngTabPanel]  ng-template[ngTabContent]
Listbox: [ngListbox]  [ngOption]
Menu:    [ngMenuBar]  [ngMenu]  [ngMenuItem]  [ngMenuTrigger]  ng-template[ngMenuContent]
```

A sketch of how tabs are composed (inputs such as `value`, `selectedTab` and the exact attribute names should be confirmed in the docs; I did not test this snippet):

```html
<div ngTabs>
  <ul ngTabList>
    <li ngTab value="one">One</li>
    <li ngTab value="two">Two</li>
  </ul>
  <div ngTabPanel value="one"><ng-template ngTabContent>First panel</ng-template></div>
  <div ngTabPanel value="two"><ng-template ngTabContent>Second panel</ng-template></div>
</div>
```

Where it fits:

| Option | When to use |
|---|---|
| Native HTML | Always first |
| Angular Material | You want finished, styled components |
| CDK a11y | Build blocks (focus trap, key managers) for your own widgets |
| `@angular/aria` | You want full visual control and correct ARIA patterns (tabs, listbox, combobox, tree, grid) without writing the keyboard logic |

---

## 18. Testing Accessibility

Automated tools catch roughly a third to half of issues. They do not replace manual testing.

### Lint templates

`angular-eslint` includes template accessibility rules:

```json
// eslint config (flat config via angular-eslint: use the templateAccessibility preset)
"extends": ["plugin:@angular-eslint/template/accessibility"]
```

Rules include `alt-text`, `click-events-have-key-events`, `interactive-supports-focus`, `label-has-associated-control`, `valid-aria`, `no-positive-tabindex`, `role-has-required-aria`, `elements-content`, `table-scope`. Check the names in your installed version.

### axe in unit tests

```ts
import { configureAxe, toHaveNoViolations } from 'jest-axe';   // for Jest; for Vitest/Karma use axe-core directly

it('has no a11y violations', async () => {
  const fixture = TestBed.createComponent(LoginComponent);
  fixture.detectChanges();
  const axe = (await import('axe-core')).default;
  const results = await axe.run(fixture.nativeElement);
  expect(results.violations).toEqual([]);
});
```

jsdom lacks layout, so color-contrast checks are unreliable there; run them in a real browser.

### End to end

```ts
// Playwright with @axe-core/playwright
import AxeBuilder from '@axe-core/playwright';

test('home has no a11y violations', async ({ page }) => {
  await page.goto('/');
  const results = await new AxeBuilder({ page }).withTags(['wcag2a', 'wcag2aa', 'wcag22aa']).analyze();
  expect(results.violations).toEqual([]);
});
```

Cypress has `cypress-axe`.

### Manual checks

1. **Keyboard only**: Tab through the page. Can you reach and operate everything? Is focus always visible?
2. **Screen readers**: VoiceOver (macOS/iOS), NVDA or JAWS (Windows), TalkBack (Android).
3. **Zoom** 200 and 400 percent; test with narrow width.
4. **Lighthouse** accessibility audit in Chrome DevTools (uses axe-core), and the browser Accessibility tree inspector.
5. Test with reduced motion and forced colors.
6. Angular DevTools does not check a11y, but the browser's "Accessibility" panel shows computed names and roles.

### Tooling summary

| Tool | Use |
|---|---|
| angular-eslint template rules | Static checks while coding |
| axe-core, jest-axe, @axe-core/playwright, cypress-axe | Automated tests in CI |
| Lighthouse, WAVE, Accessibility Insights | Page audits |
| Screen readers, keyboard | Real verification |

---

## Quick Cheat Sheet

```text
i18n (built-in)
  ng add @angular/localize
  <h1 i18n="meaning|description@@id">Text</h1>     <img i18n-alt alt="..."/>
  $localize`:meaning|desc@@id:Hello ${name}:user:`
  ICU: {n, plural, =0 {none} =1 {one} other {{{n}} items}}   {g, select, male {..} other {..}}
  ng extract-i18n --format=xlf2 --output-path=src/locale
  angular.json: i18n.sourceLocale, i18n.locales.<id>.translation, build.options.localize
  ng serve = one locale per run (use configuration)
  i18nMissingTranslation: warning | error | ignore

LOCALE DATA
  registerLocaleData(localeFr, 'fr');  { provide: LOCALE_ID, useValue: 'fr' }
  Pipes: date, number, currency, percent, i18nPlural, i18nSelect (locale = last arg)
  Prefer Intl.* for ad-hoc formatting

RUNTIME LIBS: Transloco (scopes, lazy), ngx-translate (simple, common)
RTL: <html dir="rtl" lang="ar">, CSS logical properties, cdk/bidi Directionality

A11Y
  Native elements first; labels on every control; headings in order; landmarks
  [attr.aria-expanded]="open()"  [attr.aria-describedby]="id"  (NOT [aria-label])
  Focus: tabindex="-1" + .focus() after render; restore focus on close
  CDK a11y: cdkTrapFocus, LiveAnnouncer, FocusMonitor, FocusKeyManager/ActiveDescendantKeyManager
  SPA route changes: unique title, announce or focus main, skip link
  Contrast: 4.5:1 text, 3:1 large text and UI parts; do not rely on color alone
  Testing: angular-eslint a11y rules, axe-core, Lighthouse, keyboard + screen reader
  @angular/aria: headless ARIA directives (preview status in v21; verify current status)
```

---

## Practice Questions

**1. What is the difference between build-time Angular i18n and runtime libraries such as Transloco?**

<details><summary>Answer</summary>

Build-time i18n (`@angular/localize`) replaces messages at compile time and produces one bundle per locale, so it has no runtime cost but switching language means loading another deployment. Runtime libraries load JSON translations in the browser, allow instant switching without reload and lazy scopes, at the cost of a library and a small runtime overhead. Built-in i18n has native ICU support.
</details>

**2. Write the template syntax for a translatable heading with meaning, description and custom ID, plus a translatable `title` attribute.**

<details><summary>Answer</summary>

`<h1 i18n="site header|Greeting on the home page@@homeGreeting">Welcome</h1>` and `<button i18n-title title="Save the document">Save</button>`. The form is `i18n="meaning|description@@id"` and attributes use the `i18n-<attr>` prefix. A custom ID keeps translations stable when the text changes.
</details>

**3. How do you translate a string in TypeScript and give it a stable ID?**

<details><summary>Answer</summary>

Use the tagged template `$localize` with a metadata block first: `` $localize`:@@status.open:Open` `` or with meaning and description `` $localize`:meaning|description@@id:Text` ``. Placeholders are named as `${value}:name:`. It must be a tagged template and requires `@angular/localize` to be installed.
</details>

**4. What does an ICU plural expression look like and which case is mandatory?**

<details><summary>Answer</summary>

`{count, plural, =0 {none} =1 {one item} other {{{count}} items}}`. The `other` case is mandatory. Exact cases (`=0`) and CLDR categories (`zero`, `one`, `two`, `few`, `many`, `other`) are allowed, and translators add the categories their language needs.
</details>

**5. Describe the workflow from marking text to shipping French.**

<details><summary>Answer</summary>

Mark text with `i18n` and `$localize`; run `ng extract-i18n` (choosing a format such as `xlf2`); copy the file to `messages.fr.xlf` and translate `<target>` elements (or send to a TMS); register in `angular.json` under `i18n.locales.fr.translation`; enable `localize` in the build configuration; run `ng build` which outputs one folder per locale; deploy each folder at its own path with the right base href.
</details>

**6. When do you need `registerLocaleData` and `LOCALE_ID`?**

<details><summary>Answer</summary>

When not using localized builds and you want pipes (`date`, `number`, `currency`, `percent`) to format for a non-default locale. You register the locale data (`registerLocaleData(localeFr, 'fr')`) and provide `LOCALE_ID`. Only `en-US` data is built in; using an unregistered locale throws a missing locale data error. In a localized build the data for that locale is included automatically.
</details>

**7. How do you bind ARIA attributes in Angular templates and why does `[aria-label]` fail?**

<details><summary>Answer</summary>

Use attribute binding: `[attr.aria-label]="label()"`, `[attr.aria-expanded]="open()"`. `[aria-label]` is a property binding and the DOM has no property with that hyphenated name, causing "Can't bind to 'aria-label' since it isn't a known property". Static values can be written directly (`aria-label="Close"`), and a null value removes the attribute.
</details>

**8. What does `cdkTrapFocus` with `cdkTrapFocusAutoCapture` do?**

<details><summary>Answer</summary>

It keeps keyboard focus inside the container (Tab wraps around), moves focus into it on creation (to `cdkFocusInitial` or the first tabbable), and restores focus to the previously focused element when the trap is destroyed. This is the behaviour required for modal dialogs.
</details>

**9. How would you make route changes accessible in an SPA?**

<details><summary>Answer</summary>

Give each route a unique title; after `NavigationEnd` either announce it through `LiveAnnouncer` or move focus to the `main` landmark or the page heading (using `tabindex="-1"`), not both; provide a skip-to-content link; and verify with a screen reader. The router does not do this automatically.
</details>

**10. What can automated accessibility tests miss, and what manual checks complement them?**

<details><summary>Answer</summary>

Automated tools (axe, Lighthouse, angular-eslint rules) catch only a portion of issues: missing labels, bad ARIA, contrast in a real browser. They cannot judge whether alt text is meaningful, whether focus order and keyboard flows make sense, or whether a screen reader announcement is understandable. Complement with keyboard-only testing, screen reader testing (VoiceOver, NVDA), zoom and reflow checks, and reduced-motion and forced-colors checks.
</details>
