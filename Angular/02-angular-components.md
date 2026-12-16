# Angular Components

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What a Component Is](#1-what-a-component-is)
2. [Anatomy of a Component](#2-anatomy-of-a-component)
3. [Creating a Component with the CLI](#3-creating-a-component-with-the-cli)
4. [The @Component Metadata](#4-the-component-metadata)
5. [Selectors](#5-selectors)
6. [Inline vs External Templates and Styles](#6-inline-vs-external-templates-and-styles)
7. [Using a Component: imports and the Component Tree](#7-using-a-component-imports-and-the-component-tree)
8. [Inputs, Outputs and model (Component Communication Basics)](#8-inputs-outputs-and-model-component-communication-basics)
9. [The Host Element and Host Bindings](#9-the-host-element-and-host-bindings)
10. [Styles and View Encapsulation](#10-styles-and-view-encapsulation)
11. [Providers and viewProviders](#11-providers-and-viewproviders)
12. [Change Detection Strategy](#12-change-detection-strategy)
13. [Lifecycle Hooks Overview and Order](#13-lifecycle-hooks-overview-and-order)
14. [Lifecycle Hooks in Depth](#14-lifecycle-hooks-in-depth)
15. [Render Hooks: afterNextRender, afterEveryRender and afterRenderEffect](#15-render-hooks-afternextrender-aftereveryrender-and-afterrendereffect)
16. [Cleanup with ngOnDestroy and DestroyRef](#16-cleanup-with-ngondestroy-and-destroyref)
17. [Content Projection Basics](#17-content-projection-basics)
18. [Naming Conventions and Best Practices](#18-naming-conventions-and-best-practices)
19. [Common Mistakes](#19-common-mistakes)
20. [Quick Cheat Sheet](#quick-cheat-sheet)
21. [Practice Questions](#practice-questions)

---

## 1. What a Component Is

A **component** is the basic building block of an Angular UI. It combines:

1. A **TypeScript class** that holds state and behaviour.
2. A **template** (HTML plus Angular syntax) that describes what to render.
3. Optional **styles** scoped to the component.
4. **Metadata** in a `@Component` decorator that connects them.

An application is a **tree of components**. The root component sits in `index.html`, and it contains other components, which contain others.

```
<app-root>
  |-- <app-header>
  |     `-- <app-nav-link> x 4
  |-- <router-outlet>  ->  <app-product-list>
  |                           `-- <app-product-card> x N
  `-- <app-footer>
```

A component is a **directive with a template**. Directives without a template are attribute or structural directives; every component is also a directive and supports the same inputs, outputs and host features.

---

## 2. Anatomy of a Component

The smallest useful component:

```ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-greeting',
  template: `<h2>Hello, {{ name }}!</h2>`,
})
export class Greeting {
  name = 'Angular';
}
```

A fuller one using the modern generated layout (`ng generate component product-card` creates `product-card.ts`, `product-card.html`, `product-card.css`, `product-card.spec.ts`):

```ts
// product-card.ts
import { Component, computed, input, output } from '@angular/core';
import { CurrencyPipe } from '@angular/common';

export interface Product {
  id: number;
  name: string;
  price: number;
  inStock: boolean;
}

@Component({
  selector: 'app-product-card',
  imports: [CurrencyPipe],
  templateUrl: './product-card.html',
  styleUrl: './product-card.css',
})
export class ProductCard {
  readonly product = input.required<Product>();
  readonly addToCart = output<Product>();

  protected readonly label = computed(() =>
    this.product().inStock ? 'Add to cart' : 'Sold out',
  );

  protected onAdd(): void {
    if (this.product().inStock) {
      this.addToCart.emit(this.product());
    }
  }
}
```

```html
<!-- product-card.html -->
<article class="card">
  <h3>{{ product().name }}</h3>
  <p>{{ product().price | currency }}</p>
  <button (click)="onAdd()" [disabled]="!product().inStock">{{ label() }}</button>
</article>
```

```css
/* product-card.css */
.card { border: 1px solid #ccc; padding: 1rem; border-radius: 8px; }
```

The parts:

| Part | Role |
|---|---|
| `@Component({...})` | Metadata read by the compiler |
| `selector` | The HTML tag (or attribute) that places the component |
| `imports` | Components, directives and pipes the template uses |
| `templateUrl` or `template` | The view |
| `styleUrl` or `styles` | Component-scoped CSS |
| Class fields | State, inputs, outputs, injected services |
| Class methods | Event handlers, logic |
| `protected` members | Visible to the template but not part of the public API |

Standalone is the default (from Angular 19). In older code you will see `standalone: true` written explicitly, and in code before v14 a `declarations` entry in an NgModule instead.

---

## 3. Creating a Component with the CLI

```bash
ng generate component product-card         # short: ng g c product-card
ng g c shop/product-list                   # creates under src/app/shop/product-list/
ng g c product-card --inline-template --inline-style
ng g c product-card --skip-tests
ng g c product-card --flat                 # no folder
ng g c product-card --style=scss
ng g c product-card --change-detection=Eager   # choices: Eager | OnPush (default OnPush in CLI 22.3; see section 12)
ng g c product-card --display-block        # adds :host { display: block } to the stylesheet
ng g c product-card --type=container       # file product-card.container.ts
ng g c product-card --dry-run              # preview files
ng g c product-card --prefix=shop          # selector shop-product-card
```

A dry run on CLI 22.3 produced exactly these files for `ng g c foo`:

```
CREATE src/app/foo/foo.css
CREATE src/app/foo/foo.spec.ts
CREATE src/app/foo/foo.ts
CREATE src/app/foo/foo.html
```

The generated class is named `Foo` (2025 naming style) with selector `app-foo`. With the older 2016 naming style you get `foo.component.ts` and `FooComponent`.

The CLI does not wire the component into the parent. You must add it to the parent's `imports` array yourself.

---

## 4. The @Component Metadata

Complete list of commonly used properties (the `Component` interface in Angular 22 also includes `styleUrls`, `animations`, `preserveWhitespaces`, `exportAs`, `hostDirectives`, `inputs`, `outputs`, `queries`, `schemas` and others):

| Property | Type | Meaning |
|---|---|---|
| `selector` | string | CSS selector that triggers this component in templates |
| `template` | string | Inline template |
| `templateUrl` | string | Path to an external template file |
| `styles` | string or string[] | Inline styles |
| `styleUrl` | string | One external stylesheet (since v17) |
| `styleUrls` | string[] | Several external stylesheets (older, still valid) |
| `standalone` | boolean | `true` by default since v19; `false` for NgModule-declared components |
| `imports` | array | Standalone dependencies: components, directives, pipes, NgModules |
| `changeDetection` | enum | `OnPush` or `Eager` (older: `Default`); see section 12 |
| `encapsulation` | enum | `Emulated`, `None`, `ShadowDom` |
| `host` | object | Host element bindings, listeners and attributes |
| `hostDirectives` | array | Directives applied to the host element |
| `providers` | array | Providers available to this component and its view and content children |
| `viewProviders` | array | Providers visible to the view children only |
| `animations` | array | Legacy `@angular/animations` triggers (newer versions also offer native CSS-based enter/leave animation APIs; not covered or verified here) |
| `exportAs` | string | Name to use in a template reference: `#x="name"` |
| `preserveWhitespaces` | boolean | Keep whitespace in the template (default `false`) |

A component showing many of them:

```ts
@Component({
  selector: 'app-panel',
  imports: [NgClass, DatePipe],
  templateUrl: './panel.html',
  styleUrl: './panel.scss',
  changeDetection: ChangeDetectionStrategy.OnPush,
  encapsulation: ViewEncapsulation.Emulated,
  host: {
    class: 'panel',
    '[class.open]': 'open()',
    '(keydown.escape)': 'close()',
    role: 'region',
  },
  providers: [PanelState],
})
export class Panel {
  readonly open = signal(false);
  close() { this.open.set(false); }
}
```

Compile-time rules:

- `template` and `templateUrl` are mutually exclusive; a component needs exactly one.
- The compiler must statically analyse the metadata. Do not compute `selector` or `imports` dynamically.
- `styles` can be a single string in recent versions.

---

## 5. Selectors

The `selector` is a CSS selector subset that tells Angular where to instantiate the component.

| Selector form | Example | Used as |
|---|---|---|
| Element | `'app-card'` | `<app-card></app-card>` |
| Attribute | `'[appCard]'` | `<div appCard>` |
| Element with attribute | `'button[appPrimary]'` | `<button appPrimary>` |
| Class | `'.app-card'` | `<div class="app-card">` |
| Attribute with value | `'[type=card]'` | `<div type="card">` |
| `:not()` | `'input:not([type=hidden])'` | Excludes matches |
| Multiple (OR) | `'app-card, [appCard]'` | Either |

Not supported: ID selectors (`#id`), pseudo-classes other than `:not`, descendant or child combinators (`a b`, `a > b`), and pseudo-elements.

Element selectors are the norm for components. Attribute selectors are used for **directives** and for components that **enhance a native element**, which keeps native semantics:

```ts
@Component({
  selector: 'button[appSpinnerButton]',
  template: `
    @if (loading()) { <span class="spinner"></span> }
    <ng-content />
  `,
})
export class SpinnerButton {
  readonly loading = input(false);
}
```

```html
<button appSpinnerButton [loading]="saving()" type="submit">Save</button>
```

Naming rules:

- Use a **prefix** (`app-`, or your company prefix) to avoid clashing with native elements and other libraries. The prefix is configured per project in `angular.json` (`prefix`).
- Element selectors: kebab-case (`app-user-card`). Attribute selectors: lowerCamelCase with prefix (`appHighlight`).
- Element selectors must contain a hyphen if you also want to avoid clashing with future HTML elements; custom elements require a hyphen by spec.
- Self-closing tags are allowed in templates since v15.3: `<app-card />`.

Unknown element error `'app-card' is not a known element` means the component is not in `imports` (or the selector is misspelled).

---

## 6. Inline vs External Templates and Styles

```ts
// Inline: good for tiny components
@Component({
  selector: 'app-badge',
  template: `<span class="badge"><ng-content /></span>`,
  styles: `
    .badge { padding: 0 .5rem; border-radius: 999px; background: #eef; }
  `,
})
export class Badge {}

// External: good for anything with real markup
@Component({
  selector: 'app-profile',
  templateUrl: './profile.html',
  styleUrl: './profile.css',
})
export class Profile {}
```

| Aspect | Inline | External |
|---|---|---|
| Files | One | Two or three |
| Editor support | Template strings are type-checked and highlighted by the Language Service, but are less comfortable for long markup | Full HTML tooling |
| Review diffs | Class and template change together | Separate files |
| Best for | Under about 20 lines | Larger templates |

Several stylesheets:

```ts
styleUrls: ['./a.css', './b.css']   // array form, still supported
styleUrl: './a.css'                 // single, since v17
styles: [`:host { display: block }`, `p { margin: 0 }`]
```

In `ng new`, `--inline-template` and `--inline-style` move these into the root component. Preprocessors (SCSS, Sass, Less) are chosen by the file extension in `styleUrl` and need the matching `--style` configuration or the builder's support.

Interpolation in inline templates uses backticks, so beware of `${}` which is JavaScript template-literal syntax and is processed **before** Angular sees the string. Angular's `{{ }}` is unaffected.

---

## 7. Using a Component: imports and the Component Tree

To use `ProductCard` inside `ProductList`, import it in the standalone component's `imports`.

```ts
// product-list.ts
import { Component, signal } from '@angular/core';
import { ProductCard, Product } from '../product-card/product-card';

@Component({
  selector: 'app-product-list',
  imports: [ProductCard],
  template: `
    <h2>Products</h2>
    @for (p of products(); track p.id) {
      <app-product-card [product]="p" (addToCart)="onAdd($event)" />
    }
  `,
})
export class ProductList {
  protected readonly products = signal<Product[]>([
    { id: 1, name: 'Keyboard', price: 49.9, inStock: true },
    { id: 2, name: 'Mouse', price: 19.5, inStock: false },
  ]);

  protected onAdd(p: Product) {
    console.log('added', p.name);
  }
}
```

Rules:

- Every component, directive or pipe a template uses must be in that component's `imports` (or be a built-in template feature such as `@if`/`@for`, which need no imports).
- The tree is built at runtime from templates. Angular creates a **component instance per occurrence**: three `<app-product-card />` create three instances.
- Parent to child: input bindings `[product]="p"`. Child to parent: output events `(addToCart)="..."`.
- Components are **destroyed** when removed from the DOM by `@if`, `@for`, the router, or the parent being destroyed.

Legacy comparison (NgModule era):

```ts
@NgModule({
  declarations: [ProductListComponent, ProductCardComponent],
  imports: [CommonModule],
})
export class ShopModule {}
```

Here `ProductCardComponent` is visible to `ProductListComponent` because they are declared in the same module.

Dynamic creation (rare): `ViewContainerRef.createComponent(Component)` creates one at runtime, and `bootstrapApplication`/`createComponent()` are lower-level entry points.

---

## 8. Inputs, Outputs and model (Component Communication Basics)

Covered fully in the templates note, summarised here because components are defined by their public contract.

```ts
@Component({ selector: 'app-rating', template: `...` })
export class Rating {
  // Inputs: values flowing in from the parent. They are read-only signals.
  readonly value = input(0);                              // optional, default 0
  readonly max = input.required<number>();                // must be bound
  readonly label = input('', { alias: 'ratingLabel' });   // external name
  readonly size = input(16, { transform: numberAttribute });  // coerce '24' to 24

  // Outputs: events flowing out.
  readonly rated = output<number>();

  // model: two-way capable input
  readonly selected = model(false);
}
```

```html
<app-rating [value]="3" [max]="5" ratingLabel="Quality" size="24" (rated)="save($event)" [(selected)]="isSelected" />
```

Legacy decorator equivalents (still supported and widespread):

```ts
@Input() value = 0;
@Input({ required: true }) max!: number;
@Input({ alias: 'ratingLabel' }) label = '';
@Input({ transform: numberAttribute }) size = 16;
@Output() rated = new EventEmitter<number>();
```

Signal inputs became stable in v19. Use `ngOnChanges` for legacy inputs, and `computed`/`effect` for signal inputs.

---

## 9. The Host Element and Host Bindings

The **host element** is the element that matches the component's selector, for example `<app-card>`. The component's template renders **inside** it. The host element itself belongs to the parent's template, but the component can control its class, style, attributes and listen to its events.

```html
<!-- parent template -->
<app-card class="big"></app-card>

<!-- resulting DOM -->
<app-card class="big">
  <!-- card template content here -->
</app-card>
```

Custom elements default to `display: inline`, so components often set `display: block` with `:host`.

### The `host` metadata property (preferred)

```ts
@Component({
  selector: 'app-tab',
  template: `<ng-content />`,
  host: {
    // static attribute
    role: 'tab',
    class: 'tab',
    // property/class/style/attribute bindings (right side is an expression)
    '[class.active]': 'active()',
    '[style.opacity]': 'disabled() ? 0.5 : 1',
    '[attr.aria-selected]': 'active()',
    '[tabindex]': 'disabled() ? -1 : 0',
    // event listeners
    '(click)': 'select()',
    '(keydown.enter)': 'select()',
    '(window:resize)': 'onResize($event)',
  },
})
export class Tab {
  readonly active = input(false);
  readonly disabled = input(false);
  select() { /* ... */ }
  onResize(e: UIEvent) {}
}
```

Rules for the `host` object:

- A key in square brackets is a **binding**; the value is a template expression evaluated against the component class.
- A key in parentheses is an **event listener**; the value is a statement.
- A plain key is a **static attribute** value.
- Global targets: `(window:resize)`, `(document:click)`, `(body:...)`.

### Legacy decorators

```ts
export class Tab {
  @HostBinding('class.active') get isActive() { return this.active; }
  @HostBinding('attr.role') role = 'tab';
  @HostListener('click') onClick() {}
  @HostListener('window:resize', ['$event']) onResize(e: UIEvent) {}
}
```

The Angular style guide recommends the `host` property over the decorators in new code. They do the same thing.

### Accessing the host element in code

```ts
import { ElementRef, inject } from '@angular/core';

export class Tab {
  private readonly el = inject<ElementRef<HTMLElement>>(ElementRef);
  focus() { this.el.nativeElement.focus(); }
}
```

Direct DOM access bypasses Angular's rendering abstractions and is not safe for server-side rendering (no real DOM on the server). Prefer bindings; when you must touch the DOM, do it in `afterNextRender` (section 15).

### hostDirectives

A component can compose directives onto its own host:

```ts
@Component({
  selector: 'app-menu-item',
  hostDirectives: [
    { directive: Highlight, inputs: ['color'] },
    { directive: CdkMenuItem, outputs: ['cdkMenuItemTriggered'] },
  ],
  template: `<ng-content />`,
})
export class MenuItem {}
```

---

## 10. Styles and View Encapsulation

By default, a component's CSS applies **only to that component's template**. Angular achieves this by **encapsulation**.

```ts
import { ViewEncapsulation } from '@angular/core';

@Component({
  selector: 'app-note',
  template: `<p class="text">Hi</p>`,
  styles: `.text { color: crimson; }`,
  encapsulation: ViewEncapsulation.Emulated,   // default
})
export class Note {}
```

### The three modes

| Mode | How it works | Global styles leak in | Component styles leak out |
|---|---|---|---|
| `Emulated` (default) | Adds unique attributes like `_ngcontent-abc-c1` to the component's elements and rewrites selectors to `.text[_ngcontent-abc-c1]` | Yes | No |
| `None` | Styles are added to the document head as ordinary global CSS | Yes | Yes (global) |
| `ShadowDom` | Uses the browser's native Shadow DOM | No (isolated, except inherited properties) | No |

Emulated output (conceptual):

```html
<app-note _nghost-abc-c1 >
  <p class="text" _ngcontent-abc-c1>Hi</p>
</app-note>
```

```css
.text[_ngcontent-abc-c1] { color: crimson; }
```

Angular 21 also lists `ViewEncapsulation.ExperimentalIsolatedShadowDom` (value 4), marked experimental since 21.0. It behaves like `ShadowDom` but also blocks external styles, including global ones. Avoid unless you need that and accept API changes.

When to use `None`: for global theme styles or when you deliberately want a component to style any element. With `None`, naming collisions are your responsibility.

Set the default for a whole project with `ng new --view-encapsulation=...` or by generating components with that flag.

### :host, :host-context and ::ng-deep

```css
/* Style the host element itself */
:host { display: block; padding: 1rem; }

/* Host with a condition on the host (class on <app-note>) */
:host(.selected) { border: 2px solid blue; }

/* Host when an ancestor has a class (e.g. theme) */
:host-context(.dark-theme) { color: white; }

/* Pierce encapsulation: style descendants including child components */
:host ::ng-deep .mat-mdc-button { text-transform: none; }
```

| Selector | Purpose |
|---|---|
| `:host` | The component's host element |
| `:host(.x)` | Host that has class `x` |
| `:host-context(.x)` | Host that has an ancestor with class `x` |
| `::ng-deep` | Removes encapsulation for the selector after it. **Deprecated** (still works; no replacement date; the Angular team recommends avoiding it) |

Use `::ng-deep` only prefixed with `:host` (`:host ::ng-deep .x`). Without `:host` it becomes a global style that leaks everywhere.

Better alternatives to `::ng-deep`:

- **CSS custom properties** pass through encapsulation and let a parent theme a child:

```css
/* child */
:host { color: var(--note-color, black); }

/* parent */
app-note { --note-color: crimson; }
```

- Expose a `class` input, or use `ViewEncapsulation.None` on a component you control.
- Use library theming APIs.

### Global styles

`src/styles.css` (listed under `styles` in `angular.json`) is global and unaffected by encapsulation. Put resets, typography, CSS variables there.

### Style budgets

`angular.json` has `anyComponentStyle` budgets (4 kB warning, 8 kB error in the generated file) that fail production builds for oversized component styles.

---

## 11. Providers and viewProviders

Each component has its own **element injector** node. Providers declared on a component are created **per component instance** and are visible to the component, its template children, and projected content (`providers`) or only the template children (`viewProviders`).

```ts
@Injectable()
export class FormState { dirty = false; }

@Component({
  selector: 'app-editor',
  providers: [FormState],        // new FormState for each <app-editor>
  template: `<app-toolbar /><ng-content />`,
})
export class Editor {
  readonly state = inject(FormState);
}

@Component({ selector: 'app-toolbar', template: `...` })
export class Toolbar {
  readonly state = inject(FormState);   // same instance as the parent Editor
}
```

| | `providers` | `viewProviders` |
|---|---|---|
| Visible to component | Yes | Yes |
| Visible to template children | Yes | Yes |
| Visible to projected content (`<ng-content>`) | Yes | No |

Typical use: component-scoped state (a service that must not be shared between instances), or overriding a service for a subtree. Services marked `providedIn: 'root'` need no provider on the component, but adding one on the component makes a separate instance.

---

## 12. Change Detection Strategy

Change detection decides **when the template is re-evaluated**. The `changeDetection` property selects the strategy per component.

Important version note. I inspected the Angular 22.3 type definitions: `ChangeDetectionStrategy` has `OnPush = 0` and `Eager = 1`, with `Default = 1` marked deprecated ("use `Eager` instead") and a comment stating **"OnPush is enabled by default"**. So in Angular 22, a component that omits `changeDetection` is OnPush. Before that (through v21) the default was `ChangeDetectionStrategy.Default`, which checks the component on every change detection pass.

| Strategy | Checked when |
|---|---|
| `OnPush` (default in v22) | An input reference changes, an event handler in the component runs, a signal read in the template changes, the `async` pipe emits, or `markForCheck()` is called |
| `Eager` (named `Default` before v22) | On every change detection pass that reaches it |

```ts
import { ChangeDetectionStrategy, Component } from '@angular/core';

@Component({
  selector: 'app-counter',
  changeDetection: ChangeDetectionStrategy.OnPush,   // explicit; required for v21 and older apps
  template: `<button (click)="inc()">{{ count() }}</button>`,
})
export class Counter {
  protected readonly count = signal(0);
  inc() { this.count.update((c) => c + 1); }
}
```

If you read a signal in a template, the component is refreshed when that signal changes, which is why signals pair naturally with OnPush and zoneless apps.

Why it matters for lifecycle code: with OnPush, mutating a plain object property inside a component without an event or signal will not update the view.

```ts
// Bug under OnPush or zoneless
ngOnInit() {
  setTimeout(() => (this.message = 'loaded'), 1000);   // plain field: view does not update
}
// Fix: use a signal
protected readonly message = signal('');
ngOnInit() { setTimeout(() => this.message.set('loaded'), 1000); }
```

Whole-app change detection mode:

- **zone.js based** (older apps): patches async APIs, runs change detection after each task.
- **zoneless** (default in new v21+ scaffolds): scheduling comes from signal updates, template events, `markForCheck`, the `async` pipe, `ComponentRef.setInput`.

A full treatment of change detection belongs to a dedicated note; here, remember to use signals and OnPush-friendly patterns.

---

## 13. Lifecycle Hooks Overview and Order

Angular creates, updates and destroys components, and lets you run code at specific moments by implementing **lifecycle hook** methods. Each hook has an interface (`OnInit`, `OnChanges`, ...) that you can `implements` for compiler help.

### Order for one component

```
constructor()                       -- class instantiated, DI done, inputs NOT yet set (field initialisers run)
   |
ngOnChanges(changes)                -- runs when an @Input()-style input changed (before ngOnInit, then on each change)
   |
ngOnInit()                          -- once, after the first ngOnChanges; inputs are available
   |
ngDoCheck()                         -- every change detection run
   |
ngAfterContentInit()                -- once, after projected content (<ng-content>) is initialised
ngAfterContentChecked()             -- after every check of projected content
   |
   (children are created and checked)
   |
ngAfterViewInit()                   -- once, after the component's view and child views are initialised
ngAfterViewChecked()                -- after every check of the view
   |
   ... later: ngOnChanges -> ngDoCheck -> ngAfterContentChecked -> ngAfterViewChecked (repeat)
   |
ngOnDestroy()                       -- once, just before the component is destroyed
```

### Order with parent and children

```
Parent constructor
Parent ngOnChanges / ngOnInit / ngDoCheck
Parent ngAfterContentInit / ngAfterContentChecked       (only if the parent projects content, order is subtle)
  Child constructor
  Child ngOnChanges / ngOnInit / ngDoCheck
  Child ngAfterContentInit / ngAfterContentChecked
  Child ngAfterViewInit / ngAfterViewChecked
Parent ngAfterViewInit / ngAfterViewChecked
```

Key point: **parent `ngOnInit` runs before the child is created; parent `ngAfterViewInit` runs after all children finished their view init**.

### Summary table

| Hook | When | Runs | Typical use |
|---|---|---|---|
| `constructor` | Instance created | Once | Field setup; `inject()` services. No inputs yet |
| `ngOnChanges` | Before `ngOnInit` and after any input change (decorator inputs and signal inputs bound by the parent) | Many | React to input changes with `SimpleChanges` |
| `ngOnInit` | After first `ngOnChanges` | Once | Initial data loading that depends on inputs |
| `ngDoCheck` | Every change detection | Many | Custom change detection. Keep very cheap |
| `ngAfterContentInit` | Projected content initialised | Once | Work with `contentChild`/`ContentChild` |
| `ngAfterContentChecked` | After projected content checked | Many | Rare |
| `ngAfterViewInit` | View and children initialised | Once | Work with `viewChild`/`ViewChild`, DOM measurements (but see render hooks) |
| `ngAfterViewChecked` | After view checked | Many | Rare |
| `ngOnDestroy` | Before removal | Once | Cleanup |

---

## 14. Lifecycle Hooks in Depth

### constructor

Runs when Angular instantiates the class. Field initialisers run first. DI is available (`inject()` in field initialisers or constructor body). **Inputs have not been set**, the template has not been rendered, queries are unresolved.

```ts
export class UserCard {
  readonly id = input.required<number>();
  private readonly users = inject(UserService);

  constructor() {
    // this.id() would throw here: input not set yet
    console.log('constructed');
  }
}
```

Keep constructors minimal. Side effects (HTTP calls) belong in `ngOnInit` or in reactive code.

### ngOnChanges

Runs **before `ngOnInit`** and again every time a bound input changes **by reference** (a mutated object does not trigger it). It receives a `SimpleChanges` map.

```ts
import { OnChanges, SimpleChanges } from '@angular/core';

export class Chart implements OnChanges {
  @Input() data: number[] = [];
  @Input() title = '';

  ngOnChanges(changes: SimpleChanges): void {
    if (changes['data']) {
      const c = changes['data'];     // SimpleChange
      console.log(c.previousValue, c.currentValue, c.firstChange);
      this.redraw();
    }
  }
}
```

`ngOnChanges` is **only called for inputs bound from a parent template** and not for values changed inside the component. It applies to decorator-based inputs. For signal inputs, the equivalent is `computed()` or `effect()`; do not rely on `ngOnChanges` for new code:

```ts
export class Chart {
  readonly data = input<number[]>([]);
  protected readonly total = computed(() => this.data().reduce((a, b) => a + b, 0));

  constructor() {
    effect(() => console.log('data changed', this.data()));
  }
}
```

(Signal inputs do also trigger `ngOnChanges` in Angular for compatibility, but the signal tools are the intended path; treat that compatibility detail as unverified here.)

### ngOnInit

Runs **once**, after the first `ngOnChanges`. Inputs from the parent are available (for decorator inputs). This is the standard place for initialisation that needs input values, such as fetching data for an ID.

```ts
export class UserDetail implements OnInit {
  @Input() id!: number;
  user?: User;
  private readonly http = inject(HttpClient);

  ngOnInit(): void {
    this.http.get<User>(`/api/users/${this.id}`).subscribe((u) => (this.user = u));
  }
}
```

Why not the constructor? Because inputs are not available in the constructor, and constructors should stay free of side effects so the class is easy to test. With signal inputs, the common idiom is `resource()`/`computed` or an `effect` that reacts to the input, but `ngOnInit` still works for one-time setup.

### ngDoCheck

Runs on every change detection pass, right after `ngOnChanges`/`ngOnInit`. Use it to detect changes Angular cannot see, such as in-place mutation of an object.

```ts
import { DoCheck, IterableDiffers, KeyValueDiffers } from '@angular/core';

export class ListWatcher implements DoCheck {
  @Input() items: string[] = [];
  private differ = inject(IterableDiffers).find([]).create();

  ngDoCheck(): void {
    const changes = this.differ.diff(this.items);
    if (changes) { /* items were added/removed in place */ }
  }
}
```

Performance warning: it runs **extremely often**. Keep it light. Do not use `ngDoCheck` and `ngOnChanges` together to track the same input.

### ngAfterContentInit and ngAfterContentChecked

"Content" is what a parent passes **between** your component's tags and which you render with `<ng-content>`. These hooks run after that projected content is initialised/checked. Content queries (`contentChild`, `contentChildren`, `@ContentChild`) are ready by `ngAfterContentInit`.

```ts
@Component({
  selector: 'app-tabs',
  template: `<ng-content />`,
})
export class Tabs implements AfterContentInit {
  readonly tabs = contentChildren(Tab);

  ngAfterContentInit(): void {
    console.log('tabs:', this.tabs().length);
  }
}
```

```html
<app-tabs>
  <app-tab>One</app-tab>
  <app-tab>Two</app-tab>
</app-tabs>
```

### ngAfterViewInit and ngAfterViewChecked

Run after the component's **own template** (and child components) have been created and checked. View queries (`viewChild`, `@ViewChild`) are resolved here.

```ts
@Component({
  selector: 'app-canvas-box',
  template: `<canvas #cv width="300" height="150"></canvas>`,
})
export class CanvasBox implements AfterViewInit {
  private readonly cv = viewChild.required<ElementRef<HTMLCanvasElement>>('cv');

  ngAfterViewInit(): void {
    const ctx = this.cv().nativeElement.getContext('2d')!;
    ctx.fillRect(10, 10, 100, 50);
  }
}
```

Important gotcha: changing state that the template already rendered, inside `ngAfterViewInit` or `ngAfterViewChecked`, causes **`ExpressionChangedAfterItHasBeenCheckedError`** in dev mode (error code NG0100):

```ts
ngAfterViewInit() {
  this.title = 'Changed';          // template already checked with the old value -> NG0100 in dev mode
}
```

Fixes: set state earlier (`ngOnInit`), use a signal (signal writes schedule another pass properly), or defer with `afterNextRender`. Avoid `setTimeout` hacks and `ChangeDetectorRef.detectChanges()` as a first resort.

The `*Checked` hooks run after every check of the view and are rarely appropriate. They are performance sensitive.

### ngOnDestroy

Runs once, right before Angular destroys the component (removed by `@if`, router navigation, parent destroyed). Release everything the component created or subscribed to. See section 16.

### Hooks on directives and services

All hooks above apply to directives too. Pipes and services only support `ngOnDestroy` (services created by DI at the destroyed injector's scope; for root services this runs when the application is destroyed).

### Hook interfaces and gotchas

```ts
export class Demo implements OnInit, OnDestroy, AfterViewInit {
  ngOnInit() {}
  ngOnDestroy() {}
  ngAfterViewInit() {}
}
```

- Typo in a hook name (`ngOnIinit`) silently does nothing unless you `implements` the interface.
- `async ngOnInit()` works, but Angular does not wait for the Promise.
- Hooks run in the Angular context; throwing in one breaks rendering of that component.
- Hooks are not called during server-side rendering for browser-only render hooks (`afterNextRender`), see section 15.

---

## 15. Render Hooks: afterNextRender, afterEveryRender and afterRenderEffect

`ngAfterViewInit` runs during change detection and also on the server in SSR. For **browser-only DOM work** (measuring layout, initialising a third-party library, focusing), Angular provides **render hooks** that run after Angular has finished rendering, and only in the **browser**, not on the server.

| Function | Runs | Renamed from |
|---|---|---|
| `afterNextRender` | Once, after the next render | Same name (stable since v19/v20) |
| `afterEveryRender` | After every render | Was `afterRender` (renamed in v20; **`afterRender` no longer exists in v22 type definitions**) |
| `afterRenderEffect` | Like an effect: reruns after render when the signals it reads change | Added in v19 (developer preview), stable in v20 |

All must be called in an **injection context** (constructor, field initialiser) or given an `injector` option.

```ts
import { afterNextRender, afterEveryRender, Component, ElementRef, viewChild } from '@angular/core';

@Component({
  selector: 'app-chart',
  template: `<div #host class="chart"></div>`,
})
export class Chart {
  private readonly host = viewChild.required<ElementRef<HTMLElement>>('host');

  constructor() {
    afterNextRender(() => {
      // browser only, DOM is rendered, safe to touch it
      const el = this.host().nativeElement;
      new ThirdPartyChart(el, { width: el.clientWidth });
    });
  }
}
```

### Phases

To avoid layout thrashing, the callback can be split into ordered phases. Phases run in this order across **all** components: `earlyRead`, `write`, `mixedReadWrite`, `read`.

```ts
afterEveryRender({
  earlyRead: () => this.el.nativeElement.offsetHeight,     // read before writes
  write: (height) => {                                      // receives the earlyRead result
    this.el.nativeElement.style.minHeight = height + 'px';
  },
  read: () => this.el.nativeElement.getBoundingClientRect(),
});
```

Reading layout and writing styles in the correct phases avoids repeated forced reflows. A callback written as a single function is treated as `mixedReadWrite`.

### afterRenderEffect

```ts
readonly width = input(300);

constructor() {
  afterRenderEffect({
    write: () => {
      this.canvas().nativeElement.width = this.width();   // reruns when `width` changes
    },
  });
}
```

### Return value and cleanup

Each returns an `AfterRenderRef` with `destroy()`. They are cleaned up automatically when the component is destroyed.

### Comparison with ngAfterViewInit

| | `ngAfterViewInit` | `afterNextRender` |
|---|---|---|
| Runs on server (SSR) | Yes | No |
| Timing | During change detection after view init | After rendering completes |
| Safe to change rendered state | No (NG0100 risk) | Writing signals is allowed; it schedules another render |
| Where declared | Class method | Constructor or injection context |

Rule of thumb: touch `window`, `document`, `localStorage`, layout APIs or third-party DOM libraries inside `afterNextRender` to stay SSR-safe.

---

## 16. Cleanup with ngOnDestroy and DestroyRef

Forgetting cleanup causes memory leaks and handlers running on destroyed components. Things to clean up: manual `subscribe()` calls, timers, event listeners added with `addEventListener`, third-party instances, websockets.

### Classic: ngOnDestroy

```ts
export class Ticker implements OnInit, OnDestroy {
  private sub?: Subscription;
  private timer?: ReturnType<typeof setInterval>;

  ngOnInit() {
    this.sub = interval(1000).subscribe(console.log);
    this.timer = setInterval(() => {}, 5000);
    window.addEventListener('resize', this.onResize);
  }

  private onResize = () => {};

  ngOnDestroy() {
    this.sub?.unsubscribe();
    clearInterval(this.timer);
    window.removeEventListener('resize', this.onResize);
  }
}
```

### Modern: DestroyRef

`DestroyRef` lets you register cleanup callbacks **where you create the resource**, so the setup and teardown stay together and you do not need a class-wide `ngOnDestroy`.

```ts
import { DestroyRef, inject } from '@angular/core';

export class Ticker {
  private readonly destroyRef = inject(DestroyRef);

  constructor() {
    const id = setInterval(() => console.log('tick'), 1000);
    this.destroyRef.onDestroy(() => clearInterval(id));

    const handler = () => console.log('resized');
    window.addEventListener('resize', handler);
    this.destroyRef.onDestroy(() => window.removeEventListener('resize', handler));
  }
}
```

`onDestroy` returns a function that unregisters the callback. `DestroyRef` can also be injected in services and directives, and in environment injectors (it then reflects the injector's destruction).

### takeUntilDestroyed for RxJS

```ts
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

export class Prices {
  private readonly destroyRef = inject(DestroyRef);

  constructor(private http: HttpClient) {}   // or inject()

  ngOnInit() {
    interval(1000)
      .pipe(takeUntilDestroyed(this.destroyRef))   // needed outside an injection context
      .subscribe(console.log);
  }

  readonly tick$ = interval(1000).pipe(takeUntilDestroyed());   // field initialiser = injection context, no argument
}
```

### Better: avoid subscribing manually

```ts
// toSignal: subscribes and unsubscribes automatically
protected readonly users = toSignal(inject(HttpClient).get<User[]>('/api/users'), { initialValue: [] });
```

```html
<!-- async pipe also manages subscription -->
@for (u of users$ | async; track u.id) { <li>{{ u.name }}</li> }
```

Effects (`effect()`) created in components are destroyed automatically with the component. `effect` also receives an `onCleanup` callback:

```ts
effect((onCleanup) => {
  const handle = setTimeout(() => this.save(this.draft()), 500);
  onCleanup(() => clearTimeout(handle));
});
```

---

## 17. Content Projection Basics

Content projection lets a parent pass markup **into** a component, rendered where `<ng-content>` appears. It is how reusable wrappers (cards, dialogs, tabs) work.

```ts
@Component({
  selector: 'app-card',
  template: `
    <header><ng-content select="[card-title]" /></header>
    <section><ng-content /></section>
    <footer><ng-content select="[card-actions]" /></footer>
  `,
})
export class Card {}
```

```html
<app-card>
  <h3 card-title>Settings</h3>
  <p>Anything else goes in the default slot.</p>
  <button card-actions>Save</button>
</app-card>
```

- `<ng-content />` with no `select` is the default slot and receives all content not matched elsewhere.
- `select` takes a CSS selector (`[attr]`, `.class`, `tag`).
- Projected content is created and owned by the **parent**, so its bindings use the parent's component class, and the content exists even if the child does not render the slot.
- `ngProjectAs="[card-title]"` on `<ng-container>` lets you assign an element to a slot.
- Fallback content for an empty slot is supported: `<ng-content>Default text</ng-content>` (v18+; not verified in older versions).

For lazy content use `<ng-template>` plus `ngTemplateOutlet`, covered in the templates note.

---

## 18. Naming Conventions and Best Practices

### Naming (current style guide, "2025")

| Thing | File | Class | Selector |
|---|---|---|---|
| Component | `user-card.ts` (+ `.html`, `.css`) | `UserCard` | `app-user-card` |
| Directive | `highlight.ts` | `Highlight` | `[appHighlight]` |
| Pipe | `truncate.ts` | `TruncatePipe` or `Truncate` | name `truncate` |
| Service | `user.service.ts` | `UserService` | n/a |
| Guard | `auth-guard.ts` | `authGuard` (function) | n/a |

In the previous (2016) style: `user-card.component.ts`, `UserCardComponent`. Both exist in the wild; the CLI option `--file-name-style-guide` controls generation. Follow the style of the project you are in.

### Best practices

- Keep components **small and focused**: presentational ("dumb") components take inputs and emit outputs; container ("smart") components talk to services.
- Put business logic and HTTP in **services**, not components.
- Use `protected readonly` for template-only members; `readonly` for signals and injected services.
- Prefer **signals** for state and `computed` for derived values; avoid manual change detection calls.
- Use `OnPush` semantics (default in v22; explicit in v21 and older).
- Prefer `host` metadata over `@HostBinding`/`@HostListener`, signal `input()`/`output()` over decorators, `inject()` over constructor injection.
- Avoid direct DOM access; if needed, do it in `afterNextRender`.
- Do not subscribe manually when `toSignal`, `async` or `takeUntilDestroyed` can do it.
- Feature folder layout:

```
src/app/
  core/            singletons: auth, interceptors, layout
  shared/          reusable dumb components, pipes, directives
  features/
    products/
      product-list.ts
      product-card.ts
      product.service.ts
      products.routes.ts
```

---

## 19. Common Mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Forgot to add the component to `imports` | `'app-x' is not a known element` | Add to the parent's `imports` |
| Reading an input in the constructor | Error for signal inputs (`NG0950`: input required but no value yet) or `undefined` for decorator inputs | Use `ngOnInit`, `computed` or `effect` |
| Mutating an object input and expecting `ngOnChanges` | Hook does not fire | Replace the object with a new reference |
| Changing bound state in `ngAfterViewInit` | `ExpressionChangedAfterItHasBeenCheckedError` (NG0100) | Update earlier, use signals, or `afterNextRender` |
| Heavy work in `ngDoCheck` or the `*Checked` hooks | Slow UI | Move logic out; use `computed` and memoisation |
| Using `ngAfterViewInit` for `window` access in SSR | `window is not defined` on the server | Use `afterNextRender` or inject `PLATFORM_ID` |
| Not unsubscribing | Memory leaks, duplicate handlers | `takeUntilDestroyed`, `toSignal`, `async` pipe, `DestroyRef` |
| Plain field mutation in an OnPush/zoneless component | View stays stale | Use signals |
| Styling child components with `::ng-deep` globally | Styles leak app-wide | Use `:host ::ng-deep`, CSS custom properties, or a class input |
| Wrapping everything in `ViewEncapsulation.None` | Global style collisions | Keep Emulated; pass theme data with CSS variables |
| `template` and `templateUrl` both set | Compile error | Use one |
| Self-registering selectors without prefix | Clashes with libs and HTML | Use a project prefix |
| Putting the same service in `providers` of multiple components expecting a singleton | Multiple instances | Use `providedIn: 'root'` for singletons |
| Calling `inject()` in a method | NG0203 | Call it at field-initialiser or constructor time |
| Using `afterRender` | Not found in v22 | Use `afterEveryRender` |

---

## Quick Cheat Sheet

```ts
@Component({
  selector: 'app-x',                 // element, [attr], .class, combos with ','
  imports: [OtherComp, DatePipe],    // standalone dependencies
  templateUrl: './x.html',           // or template: `...`
  styleUrl: './x.css',               // or styles: `...`
  changeDetection: ChangeDetectionStrategy.OnPush,  // default OnPush in v22, Eager = old Default
  encapsulation: ViewEncapsulation.Emulated,        // | None | ShadowDom
  host: { class: 'x', '[class.on]': 'on()', '(click)': 'tap()' },
  providers: [LocalService],         // per-instance services
})
export class X {
  readonly name = input.required<string>();
  readonly picked = output<string>();
  readonly open = model(false);
}
```

```
Lifecycle order
constructor
ngOnChanges (input changes; before ngOnInit)
ngOnInit            (once)
ngDoCheck           (every CD)
ngAfterContentInit  (once)    ngAfterContentChecked (every CD)
ngAfterViewInit     (once)    ngAfterViewChecked    (every CD)
ngOnDestroy         (once)
afterNextRender / afterEveryRender / afterRenderEffect  (browser only, after render)
```

| Need | Use |
|---|---|
| Run once when inputs are ready | `ngOnInit` |
| React to input changes | `computed`/`effect` for signal inputs; `ngOnChanges` for decorator inputs |
| Query child view | `viewChild()` read after `ngAfterViewInit` (or `afterNextRender`) |
| Query projected content | `contentChild()`/`contentChildren()` |
| Browser DOM measurement | `afterNextRender` (phases: earlyRead, write, mixedReadWrite, read) |
| Cleanup | `DestroyRef.onDestroy`, `takeUntilDestroyed`, `ngOnDestroy` |
| Style the host | `:host`, `host` metadata |
| Theme a child | CSS custom properties (avoid `::ng-deep`) |
| Make a component per-instance service | `providers` (or `viewProviders` to hide from projected content) |

---

## Practice Questions

1. What are the parts of a component and what does `@Component` metadata do?

<details><summary>Answer</summary>

A component is a TypeScript class (state and behaviour), a template (the view), optional styles, and the `@Component` decorator metadata that links them. The metadata provides the `selector` used in templates, the `template`/`templateUrl`, `styles`/`styleUrl`, the `imports` of other standalone components/directives/pipes, and options such as `changeDetection`, `encapsulation`, `host` and `providers`. The Angular compiler reads it statically to generate the rendering code.

</details>

2. Which selector forms can a component use, and which are not supported?

<details><summary>Answer</summary>

Element (`app-card`), attribute (`[appCard]`, `button[appSpinner]`), class (`.card`), attribute with value, `:not()`, and comma-separated combinations. Not supported: ID selectors, descendant/child combinators, and pseudo-classes or pseudo-elements other than `:not()`.

</details>

3. Explain the difference between `Emulated`, `None` and `ShadowDom` view encapsulation, and how you would theme a child without `::ng-deep`.

<details><summary>Answer</summary>

`Emulated` (default) adds generated attributes to elements and rewrites selectors so component styles apply only to that component, while global styles still apply. `None` adds the styles globally with no scoping. `ShadowDom` uses the browser's native shadow root so styles are isolated both ways. To theme a child without `::ng-deep`, use CSS custom properties (the child reads `var(--x, default)` and the parent sets `--x`), or give the child inputs/classes for variants.

</details>

4. List the lifecycle hooks in the order they run for a single component, and say which run only once.

<details><summary>Answer</summary>

constructor, `ngOnChanges` (before `ngOnInit` and on each input change), `ngOnInit` (once), `ngDoCheck` (every pass), `ngAfterContentInit` (once), `ngAfterContentChecked` (every pass), `ngAfterViewInit` (once), `ngAfterViewChecked` (every pass), and finally `ngOnDestroy` (once). `ngOnInit`, `ngAfterContentInit`, `ngAfterViewInit` and `ngOnDestroy` run once; the others repeat.

</details>

5. Why is `ngOnInit` preferred over the constructor for loading data that depends on an input?

<details><summary>Answer</summary>

Inputs are not set when the constructor runs. `ngOnInit` runs after the first `ngOnChanges`, when input values bound by the parent are available. Keeping constructors free of side effects also makes classes easier to test. With signal inputs you can alternatively react using `computed`, `effect` or `resource`.

</details>

6. What causes `ExpressionChangedAfterItHasBeenCheckedError` and how do you avoid it?

<details><summary>Answer</summary>

In development mode Angular checks bindings a second time after a pass; if a value changed between the two checks (for example a field modified in `ngAfterViewInit`, `ngAfterViewChecked` or by a child during the parent's check), it raises NG0100. Avoid it by setting state earlier (`ngOnInit`), using signals so the change is scheduled properly, restructuring so a child does not mutate parent state during checking, or moving DOM-dependent updates into `afterNextRender`.

</details>

7. When would you use `afterNextRender` rather than `ngAfterViewInit`, and what happened to `afterRender`?

<details><summary>Answer</summary>

Use `afterNextRender` for browser-only work that needs the rendered DOM (measuring layout, initialising third-party DOM libraries, focusing), because it does not run during server-side rendering and runs after rendering finishes. `afterRender` was renamed `afterEveryRender` (v20); in the v22 type definitions `afterRender` is no longer present. Both must be called in an injection context, and callbacks can be split into phases (`earlyRead`, `write`, `mixedReadWrite`, `read`).

</details>

8. How do `DestroyRef` and `takeUntilDestroyed` improve on `ngOnDestroy`?

<details><summary>Answer</summary>

`DestroyRef.onDestroy(cb)` lets you register cleanup next to the code that creates the resource, without a class-wide `ngOnDestroy`, and works in components, directives and services. `takeUntilDestroyed()` (from `@angular/core/rxjs-interop`) completes an Observable when the injection context is destroyed; outside an injection context pass a `DestroyRef`. Together they remove the need to store `Subscription` objects and unsubscribe manually.

</details>

9. What is the difference between `providers` and `viewProviders` in `@Component`?

<details><summary>Answer</summary>

Both create a service instance per component instance, visible to the component and its template children. `providers` are also visible to content projected into the component via `<ng-content>`, while `viewProviders` are not, so projected content cannot inject them.

</details>

10. What is the default change detection strategy in Angular 22, and how does it differ from older versions?

<details><summary>Answer</summary>

In the Angular 22.3 type definitions the enum has `OnPush` and `Eager`, `Default` is deprecated as an alias of `Eager`, and the docs state OnPush is enabled by default. So a component without `changeDetection` is OnPush: it is checked when an input reference changes, an event fires in it, a template signal changes, the `async` pipe emits or `markForCheck` is called. In v21 and earlier the default was `ChangeDetectionStrategy.Default` (check on every pass), so older code explicitly writes `OnPush` to opt in.

</details>
