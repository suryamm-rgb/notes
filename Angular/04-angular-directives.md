# Angular Directives

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Is a Directive](#1-what-is-a-directive)
2. [The Three Kinds of Directives](#2-the-three-kinds-of-directives)
3. [Built-in Attribute Directives ngClass and ngStyle](#3-built-in-attribute-directives-ngclass-and-ngstyle)
4. [Legacy Structural Directives ngIf ngFor ngSwitch](#4-legacy-structural-directives-ngif-ngfor-ngswitch)
5. [NgOptimizedImage and ngSrc](#5-ngoptimizedimage-and-ngsrc)
6. [NgTemplateOutlet and ng-template](#6-ngtemplateoutlet-and-ng-template)
7. [Writing a Custom Attribute Directive](#7-writing-a-custom-attribute-directive)
8. [Host Metadata HostListener and HostBinding](#8-host-metadata-hostlistener-and-hostbinding)
9. [ElementRef and Renderer2](#9-elementref-and-renderer2)
10. [Directive Inputs Outputs and Aliases](#10-directive-inputs-outputs-and-aliases)
11. [exportAs and Template References to Directives](#11-exportas-and-template-references-to-directives)
12. [Custom Structural Directives](#12-custom-structural-directives)
13. [Microsyntax Context and Type Guards](#13-microsyntax-context-and-type-guards)
14. [Directive Composition API hostDirectives](#14-directive-composition-api-hostdirectives)
15. [Directives vs Components vs Pipes](#15-directives-vs-components-vs-pipes)
16. [Testing Directives](#16-testing-directives)
17. [Pitfalls Direct DOM Access and SSR Safety](#17-pitfalls-direct-dom-access-and-ssr-safety)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. What Is a Directive

A **directive** is a class that adds behavior to an element or to a piece of a template. Angular finds directives by matching a **selector** against the elements in a template, creates an instance of the class for each match, and lets that instance read inputs, listen to events, and change the host element.

```ts
import { Directive } from '@angular/core';

@Directive({
  selector: '[appHighlight]',   // matches any element with the appHighlight attribute
})
export class HighlightDirective {}
```

```html
<p appHighlight>This paragraph gets a HighlightDirective instance.</p>
```

Key ideas:

- The element a directive is attached to is called its **host element**.
- A directive has **no template of its own**. That is the only structural difference from a component.
- Since Angular 19 every directive, component and pipe is **standalone by default**. You no longer write `standalone: true`, and you import the directive where you use it (in a component's `imports` array). Before v14 directives had to be declared in an `NgModule`'s `declarations`.
- Selectors follow CSS syntax: `[attr]`, `.class`, `tag`, `tag[attr]`, `[attr=value]`, and `:not(...)`. A selector that is a plain element name is for components, by convention.
- The convention is a **prefix** (`app` by default, from `angular.json`) on both the selector and the class property names, so your directives never clash with native attributes or third-party libraries. The selector is written in camelCase for attributes (`appHighlight`), kebab-case for elements (`app-card`).

```
Template                         Angular compiler
<p appHighlight>  ---match--->   new HighlightDirective() attached to <p>
<div>             ---no match--> nothing
```

---

## 2. The Three Kinds of Directives

| Kind | Has template | Purpose | Example |
|---|---|---|---|
| Component | Yes | UI building block, a directive with a view | `<app-card>` |
| Attribute directive | No | Change appearance or behavior of an existing element | `ngClass`, `ngStyle`, custom `appHighlight` |
| Structural directive | No | Add, remove or repeat a part of the DOM by working with an `<ng-template>` | `*ngIf`, `*ngFor`, custom `*appUnless` |

A **component** is literally a directive plus a template (`@Component` extends the `@Directive` metadata with `template`, `styles`, `changeDetection`, and so on). A component can use everything described below (host bindings, exportAs, inputs), because it is a directive.

An **attribute directive** keeps the element where it is and tweaks it: classes, styles, attributes, listeners.

A **structural directive** decides whether and how often a chunk of template is rendered. It receives a `TemplateRef` (the content) and a `ViewContainerRef` (where to put it). The `*` prefix is syntax sugar for wrapping the element in an `<ng-template>` (section 13).

### Control flow blocks are not directives

Since Angular 17 the template has built-in **control flow blocks**: `@if`, `@for`, `@switch`, `@defer`. These are compiler syntax, not directives. They replace `*ngIf`, `*ngFor` and `*ngSwitch` in new code, are faster, need no import, and `@for` requires a `track` expression. `*ngIf` and friends (`NgIf`, `NgFor`, `NgSwitch`) are **deprecated since v20** but still work, and you will meet them constantly in older code and tutorials. Custom structural directives (the `*appX` syntax) are still fully supported and are the only way to write reusable "template stamping" logic of your own.

```html
<!-- Modern -->
@if (user(); as u) {
  <p>{{ u.name }}</p>
} @else {
  <p>Not signed in</p>
}

<!-- Legacy equivalent, still works -->
<p *ngIf="user() as u; else anon">{{ u.name }}</p>
<ng-template #anon><p>Not signed in</p></ng-template>
```

---

## 3. Built-in Attribute Directives ngClass and ngStyle

### Class and style bindings come first

Before reaching for `ngClass` or `ngStyle`, know that plain bindings are usually enough and are the recommended modern choice:

```html
<!-- single class toggle -->
<li [class.active]="isActive()">Item</li>

<!-- class binding with an object, array or string (Angular 9+) -->
<li [class]="{ active: isActive(), disabled: !enabled() }">Item</li>
<li [class]="['btn', size()]">Item</li>

<!-- single style, with unit -->
<div [style.width.px]="width()"></div>
<div [style.background-color]="color()"></div>

<!-- style object -->
<div [style]="{ 'font-size.px': size(), color: color() }"></div>
```

### ngClass

`NgClass` (import from `@angular/common`) sets a set of classes from a string, an array or an object whose keys are class names and values are booleans.

```ts
import { Component, signal } from '@angular/core';
import { NgClass } from '@angular/common';

@Component({
  selector: 'app-alert',
  imports: [NgClass],
  template: `
    <div [ngClass]="{ 'alert': true, 'alert-error': hasError(), 'alert-ok': !hasError() }">
      Message
    </div>
    <div [ngClass]="['alert', level()]">Array form</div>
    <div [ngClass]="'alert alert-info'">String form</div>
  `,
})
export class AlertComponent {
  hasError = signal(false);
  level = signal('alert-warn');
}
```

Notes:

- A key with several classes works: `{ 'btn btn-primary': isPrimary }`.
- `ngClass` plays well with static `class="..."`: static classes stay, dynamic ones are added and removed.
- In new code `[class]="..."` does the same with no import. The official guidance now prefers `[class]` and `[class.x]` over `NgClass`.

### ngStyle

`NgStyle` sets inline styles from an object.

```ts
@Component({
  selector: 'app-bar',
  imports: [NgStyle],
  template: `
    <div [ngStyle]="{ 'width.px': width(), 'background-color': color() }">bar</div>
  `,
})
export class BarComponent {
  width = signal(120);
  color = signal('tomato');
}
```

Keys can include a unit suffix (`'width.px'`, `'font-size.em'`, `'height.%'`). As with `ngClass`, `[style]` binding is the modern replacement.

### Comparison

| Need | Preferred | Also valid |
|---|---|---|
| Toggle one class | `[class.name]="cond"` | `[ngClass]` |
| Several conditional classes | `[class]="{...}"` | `[ngClass]` |
| One style with unit | `[style.width.px]="w"` | `[ngStyle]` |
| Several styles | `[style]="{...}"` | `[ngStyle]` |

Common mistake: forgetting to import `NgClass` or `NgStyle` in a standalone component. The compiler reports "Can't bind to 'ngClass' since it isn't a known property of 'div'".

---

## 4. Legacy Structural Directives ngIf ngFor ngSwitch

These are in `@angular/common`, imported as `NgIf`, `NgFor` (alias of `NgForOf`), `NgSwitch`, `NgSwitchCase`, `NgSwitchDefault`. They are **deprecated since v20** in favor of control flow blocks. Angular ships an automated migration: `ng generate @angular/core:control-flow`.

### *ngIf

```html
<div *ngIf="isLoggedIn">Welcome</div>

<!-- else branch with template reference -->
<div *ngIf="items.length; else empty">{{ items.length }} items</div>
<ng-template #empty><p>No items</p></ng-template>

<!-- then / else, and aliasing the value -->
<div *ngIf="user$ | async as user">{{ user.name }}</div>
```

Equivalent blocks:

```html
@if (isLoggedIn) { <div>Welcome</div> }
@if (items.length) { <div>{{ items.length }} items</div> } @else { <p>No items</p> }
@if (user$ | async; as user) { <div>{{ user.name }}</div> }
```

### *ngFor

```html
<li *ngFor="let todo of todos; let i = index; let last = last; trackBy: trackById">
  {{ i + 1 }}. {{ todo.title }} <span *ngIf="last">(last)</span>
</li>
```

```ts
trackById(index: number, todo: Todo) { return todo.id; }
```

Exported values: `index`, `count`, `first`, `last`, `even`, `odd`. Equivalent in modern syntax, where `track` is mandatory:

```html
@for (todo of todos; track todo.id; let i = $index, last = $last) {
  <li>{{ i + 1 }}. {{ todo.title }}</li>
} @empty {
  <li>No todos</li>
}
```

### *ngSwitch

```html
<div [ngSwitch]="status">
  <p *ngSwitchCase="'ok'">All good</p>
  <p *ngSwitchCase="'error'">Failed</p>
  <p *ngSwitchDefault>Unknown</p>
</div>
```

```html
@switch (status) {
  @case ('ok') { <p>All good</p> }
  @case ('error') { <p>Failed</p> }
  @default { <p>Unknown</p> }
}
```

### Only one structural directive per element

You cannot put `*ngIf` and `*ngFor` on the same element, because each `*` creates its own `<ng-template>` and Angular cannot guess the nesting order. Wrap with `<ng-container>`:

```html
<ng-container *ngIf="show">
  <li *ngFor="let x of xs">{{ x }}</li>
</ng-container>
```

`<ng-container>` renders no DOM element. With blocks the problem disappears: `@if (show) { @for (...) {...} }`.

---

## 5. NgOptimizedImage and ngSrc

`NgOptimizedImage` is a built-in directive (from `@angular/common`, selector `img[ngSrc]`) that applies image performance best practices and warns in dev mode when you break them.

```ts
import { NgOptimizedImage } from '@angular/common';

@Component({
  selector: 'app-hero',
  imports: [NgOptimizedImage],
  template: `
    <img ngSrc="assets/hero.jpg" width="800" height="400" priority alt="Hero banner" />
  `,
})
export class HeroComponent {}
```

What it does:

- Sets `loading="lazy"` by default and `fetchpriority="auto"`. With `priority` it sets `fetchpriority="high"`, `loading="eager"` and (when you use server rendering) generates a preload link.
- Requires `width` and `height` (or `fill`) to avoid layout shift. It warns if the intrinsic and rendered aspect ratios differ.
- Generates `srcset` when you give `sizes` and a loader.
- Warns if the image is the LCP (largest contentful paint) element but has no `priority`.

```html
<!-- fill mode: image fills the parent, parent must have position: relative/absolute/fixed -->
<div style="position: relative; height: 300px">
  <img ngSrc="banner.jpg" fill alt="" />
</div>

<!-- responsive srcset -->
<img ngSrc="photo.jpg" width="1200" height="800" sizes="(max-width: 600px) 100vw, 50vw" alt="Photo" />

<!-- placeholder (blurred low-res preview) -->
<img ngSrc="photo.jpg" width="400" height="300" placeholder alt="Photo" />
```

### Image loaders

A **loader** turns the `ngSrc` into a CDN URL with width parameters. Built-ins: `provideCloudflareLoader`, `provideCloudinaryLoader`, `provideImageKitLoader`, `provideImgixLoader`, and Netlify's. You can also write a custom one with the `IMAGE_LOADER` token.

```ts
import { provideImgixLoader } from '@angular/common';

export const appConfig: ApplicationConfig = {
  providers: [provideImgixLoader('https://my.imgix.net/')],
};
```

Gotchas:

- `ngSrc` and `src` cannot both be set. Use `ngSrc` only. Do not bind `[ngSrc]` to a `data:` URL (base64 images are not optimized and are rejected).
- Dynamic `[ngSrc]` binding works, but `width` and `height` still must be present.
- Without a loader, no `srcset` is generated, but lazy loading and layout-shift checks still apply.

---

## 6. NgTemplateOutlet and ng-template

`ng-template` defines a chunk of markup that does **not render by itself**. `NgTemplateOutlet` (from `@angular/common`) stamps a template at a place you choose, optionally with a **context** object.

```ts
@Component({
  selector: 'app-list',
  imports: [NgTemplateOutlet],
  template: `
    <ng-template #row let-item let-i="index">
      <li>{{ i }}: {{ item.name }}</li>
    </ng-template>

    <ul>
      @for (it of items; track it.id; let idx = $index) {
        <ng-container *ngTemplateOutlet="row; context: { $implicit: it, index: idx }" />
      }
    </ul>
  `,
})
export class ListComponent {
  items = [{ id: 1, name: 'A' }, { id: 2, name: 'B' }];
}
```

Context rules:

- `$implicit` fills the unnamed `let-item` variable. Other keys are read with `let-name="key"`.
- Passing a templateRef from a parent to a child as an `input` (typed `TemplateRef<Ctx>`) is the classic "customizable row / render-prop" pattern:

```ts
@Component({
  selector: 'app-table',
  imports: [NgTemplateOutlet],
  template: `
    @for (row of rows(); track row) {
      <ng-container [ngTemplateOutlet]="cellTpl() ?? defaultCell"
                    [ngTemplateOutletContext]="{ $implicit: row }" />
    }
    <ng-template #defaultCell let-row>{{ row }}</ng-template>
  `,
})
export class TableComponent {
  rows = input.required<string[]>();
  cellTpl = input<TemplateRef<{ $implicit: string }>>();
}
```

```html
<app-table [rows]="names" [cellTpl]="custom" />
<ng-template #custom let-name><b>{{ name }}</b></ng-template>
```

- `ngTemplateOutletInjector` (v14+) lets the embedded view use a different injector.
- `ng-template` is also the foundation of structural directives, `@defer`'s internals in older designs, and content projection of templates (see the component-communication notes).

---

## 7. Writing a Custom Attribute Directive

Goal: highlight an element on hover with a configurable color. Generate with `ng generate directive highlight`.

```ts
import { Directive, ElementRef, inject, input } from '@angular/core';

@Directive({
  selector: '[appHighlight]',
  host: {
    '(mouseenter)': 'onEnter()',
    '(mouseleave)': 'onLeave()',
  },
})
export class HighlightDirective {
  private el = inject(ElementRef<HTMLElement>);

  // same name as the selector: used as <p appHighlight="yellow">
  appHighlight = input<string>('yellow');

  onEnter() { this.el.nativeElement.style.backgroundColor = this.appHighlight(); }
  onLeave() { this.el.nativeElement.style.backgroundColor = ''; }
}
```

```html
<p appHighlight="lightblue">Hover me</p>
<p appHighlight>Default yellow</p>
```

Points to notice:

- The directive is stateful: one instance per matching element. Two paragraphs have two independent instances.
- `inject(ElementRef)` gives the host element. Constructor injection (`constructor(private el: ElementRef)`) is the older equivalent and still works.
- The input shares the selector name, so `appHighlight="x"` both matches the directive and passes a value.
- A directive can attach to **components too**: `<app-card appHighlight>`. `ElementRef` then points at the component's host element.

### Directives are not exclusive

Several directives can attach to one element, and the same element may also be a component. Their execution order follows the order of declaration for lifecycle hooks, but you should not depend on it.

```html
<button appHighlight appTooltip="Save" [disabled]="busy()">Save</button>
```

---

## 8. Host Metadata HostListener and HostBinding

The **host** of a directive is the element it is attached to. Three ways to attach listeners and bindings to the host:

### The `host` metadata property (current recommended style)

```ts
@Directive({
  selector: '[appButton]',
  host: {
    'class': 'btn',                    // static class
    'role': 'button',                  // static attribute
    '[class.btn-active]': 'active()',  // class binding
    '[attr.aria-pressed]': 'active()', // attribute binding
    '[style.opacity]': 'busy() ? 0.5 : 1',
    '[disabled]': 'busy()',            // property binding
    '(click)': 'toggle()',             // event listener
    '(keydown.enter)': 'toggle()',     // key filtering
    '(window:resize)': 'onResize($event)', // global target
    '(document:keydown.escape)': 'close()',
  },
})
export class ButtonDirective {
  active = signal(false);
  busy = signal(false);
  toggle() { this.active.update(a => !a); }
  onResize(e: UIEvent) { /* ... */ }
  close() { this.active.set(false); }
}
```

### @HostBinding and @HostListener (decorators)

The older form. Both are fully supported and appear in most existing code:

```ts
@Directive({ selector: '[appHover]' })
export class HoverDirective {
  @HostBinding('class.hovered') isHovered = false;
  @HostBinding('attr.title') title = 'Hovering';

  @HostListener('mouseenter') onEnter() { this.isHovered = true; }
  @HostListener('mouseleave') onLeave() { this.isHovered = false; }
  @HostListener('window:scroll', ['$event'])
  onScroll(e: Event) { /* ... */ }
}
```

The Angular style guide now recommends the `host` property over the decorators, because decorators scatter host behavior across the class and need extra imports. Prefer `host` in new code. A decorated `@HostBinding` property can also read a getter:

```ts
@HostBinding('style.width.px') get w() { return this.width; }
```

### What can be bound

| Binding | Syntax in `host` | Effect |
|---|---|---|
| Property | `'[disabled]': 'expr'` | sets DOM property |
| Attribute | `'[attr.aria-label]': 'expr'` | sets HTML attribute |
| Class | `'[class.name]': 'expr'` | toggles class |
| Style | `'[style.color]': 'expr'` | sets style |
| Event | `'(click)': 'fn($event)'` | listens on host |
| Global event | `'(window:resize)'`, `'(document:click)'` | listens on global target |
| Static | `'role': 'button'` | fixed attribute |

Gotchas:

- Host expressions run in the directive class scope, not the template of the parent. They can read signals by calling them.
- Event listeners on `window` or `document` are removed automatically when the directive is destroyed.
- When a parent template and host metadata both set the same class or attribute, the binding precedence rules apply (template over directive over component host). Prefer not to fight over the same property.
- `'(click)'` with a handler that returns `false` no longer prevents default in the same way as old JS. Call `event.preventDefault()` explicitly.

---

## 9. ElementRef and Renderer2

### ElementRef

`ElementRef<T>` is a thin wrapper holding a reference to the host in `nativeElement`.

```ts
private el = inject(ElementRef<HTMLInputElement>);
focus() { this.el.nativeElement.focus(); }
```

### Renderer2

`Renderer2` is an abstraction over DOM operations. In the browser it calls the real DOM; during server-side rendering it calls the server DOM implementation; with custom renderers (web workers, native) it calls those.

```ts
import { Directive, ElementRef, Renderer2, inject, OnInit } from '@angular/core';

@Directive({ selector: '[appBadge]' })
export class BadgeDirective implements OnInit {
  private el = inject(ElementRef);
  private renderer = inject(Renderer2);

  ngOnInit() {
    const span = this.renderer.createElement('span');
    this.renderer.addClass(span, 'badge');
    this.renderer.appendChild(span, this.renderer.createText('new'));
    this.renderer.appendChild(this.el.nativeElement, span);
    this.renderer.setStyle(this.el.nativeElement, 'position', 'relative');
    this.renderer.setAttribute(this.el.nativeElement, 'data-badge', 'true');
  }
}
```

Common methods: `createElement`, `createText`, `appendChild`, `insertBefore`, `removeChild`, `addClass`, `removeClass`, `setStyle`, `removeStyle`, `setAttribute`, `removeAttribute`, `setProperty`, `listen(target, eventName, callback)` (returns an unlisten function), `selectRootElement`.

### Which to use

| Task | Prefer |
|---|---|
| Toggle class/style/attribute reacting to state | `host` bindings |
| Respond to events | `host` listeners |
| Call an element method (`focus()`, `scrollIntoView()`) | `ElementRef.nativeElement`, browser only |
| Imperatively create nodes, attach listeners in setup | `Renderer2` |
| Add unknown-parent DOM (tooltips, overlays) | CDK Overlay or a component, not raw DOM |

`Renderer2.listen` example, with cleanup:

```ts
private unlisten?: () => void;
ngOnInit() {
  this.unlisten = this.renderer.listen('document', 'keydown', e => this.onKey(e));
}
ngOnDestroy() { this.unlisten?.(); }
```

Prefer `host` for this; use `Renderer2.listen` only for listeners attached conditionally at runtime.

---

## 10. Directive Inputs Outputs and Aliases

Directives have inputs and outputs exactly like components.

### Signal inputs and outputs (modern)

```ts
import { Directive, input, output, numberAttribute, booleanAttribute } from '@angular/core';

@Directive({
  selector: '[appLongPress]',
  host: {
    '(pointerdown)': 'start()',
    '(pointerup)': 'cancel()',
    '(pointerleave)': 'cancel()',
  },
})
export class LongPressDirective {
  duration = input(500, { alias: 'appLongPress', transform: numberAttribute });
  disabled = input(false, { transform: booleanAttribute });
  longPress = output<void>();   // used as (longPress)="..."

  private timer?: ReturnType<typeof setTimeout>;

  start() {
    if (this.disabled()) return;
    this.timer = setTimeout(() => this.longPress.emit(), this.duration());
  }
  cancel() { clearTimeout(this.timer); }
}
```

```html
<button [appLongPress]="800" (longPress)="onHold()">Hold</button>
<button appLongPress="800" [disabled]="true">Disabled via input</button>
```

### Decorator inputs and outputs (older, still supported)

```ts
@Input() appLongPress = 500;
@Input({ alias: 'color', required: true, transform: booleanAttribute }) tint!: string;
@Output() longPress = new EventEmitter<void>();
```

### Aliases

An alias changes the public name used in templates while the class member keeps its own name. It is most useful for the "selector name equals primary input" trick:

```ts
@Directive({ selector: '[appTooltip]' })
export class TooltipDirective {
  text = input.required<string>({ alias: 'appTooltip' });
  position = input<'top' | 'bottom'>('top', { alias: 'tooltipPosition' });
}
```

```html
<button appTooltip="Save changes" tooltipPosition="bottom">Save</button>
```

Warnings:

- Do not alias an input to the name of a native DOM property (such as `title`), unless intended: the binding would be consumed by the directive rather than set on the element.
- Do not alias outputs to native events (`click`) unless you mean to shadow them.
- Alias strings must be valid template identifiers. They are not prefixed automatically.

### Attribute-value inputs

A static attribute `appTooltip="x"` provides the string `"x"`. To get numbers or booleans from static attributes use `transform: numberAttribute` or `booleanAttribute` (so that `<div appX disabled>` yields `true`).

---

## 11. exportAs and Template References to Directives

`exportAs` names a directive so a template variable can reference the **directive instance** rather than the element.

```ts
@Directive({
  selector: '[appToggle]',
  exportAs: 'appToggle',
})
export class ToggleDirective {
  open = signal(false);
  toggle() { this.open.update(o => !o); }
}
```

```html
<div appToggle #t="appToggle">
  <button (click)="t.toggle()">Toggle</button>
  @if (t.open()) { <p>Visible content</p> }
</div>
```

Without `exportAs`, `#t` would refer to the `HTMLDivElement`. With `#t="appToggle"` it refers to the `ToggleDirective` instance. This is how `ngModel` (`#f="ngModel"`) and `ngForm` (`#form="ngForm"`) work.

You can also export several names: `exportAs: 'toggle, appToggle'`.

Template references:

- `#ref` on an element: the DOM element.
- `#ref` on a component: the component instance.
- `#ref` on `ng-template`: the `TemplateRef`.
- `#ref="exportName"`: the directive instance with that export.

Scope: a template variable is visible anywhere in the same template (including sibling and child elements, and nested embedded views), but not in the parent or a different component's template.

---

## 12. Custom Structural Directives

A structural directive controls whether a template is stamped into the DOM, via two injected objects:

- `TemplateRef<C>`: the compiled `<ng-template>` content, with context type `C`.
- `ViewContainerRef`: an anchor in the DOM where embedded views can be inserted, removed and moved.

### Example: `*appUnless` (inverse of `*ngIf`)

```ts
import { Directive, TemplateRef, ViewContainerRef, effect, inject, input } from '@angular/core';

@Directive({ selector: '[appUnless]' })
export class UnlessDirective {
  private tpl = inject(TemplateRef<unknown>);
  private vcr = inject(ViewContainerRef);

  appUnless = input.required<boolean>();
  private hasView = false;

  constructor() {
    effect(() => {
      const condition = this.appUnless();
      if (!condition && !this.hasView) {
        this.vcr.createEmbeddedView(this.tpl);
        this.hasView = true;
      } else if (condition && this.hasView) {
        this.vcr.clear();
        this.hasView = false;
      }
    });
  }
}
```

```html
<p *appUnless="isAdmin()">You are not an admin.</p>
```

The same directive in the older style used a setter input:

```ts
@Input() set appUnless(condition: boolean) {
  if (!condition && !this.hasView) { this.vcr.createEmbeddedView(this.tpl); this.hasView = true; }
  else if (condition && this.hasView) { this.vcr.clear(); this.hasView = false; }
}
```

Setter inputs remain valid and have one advantage: they run synchronously during change detection of the parent, without needing an effect.

### Useful ViewContainerRef API

| Method | Purpose |
|---|---|
| `createEmbeddedView(tpl, context?, index?)` | stamp a template, returns `EmbeddedViewRef` |
| `createComponent(Type, options?)` | dynamically create a component next to the anchor |
| `clear()` | destroy all views |
| `remove(index?)`, `detach(index?)` | remove one (detach keeps it alive for reinsertion) |
| `insert(viewRef, index?)`, `move(viewRef, index)` | reposition |
| `length`, `get(i)` | inspect |

`EmbeddedViewRef` has `context` (mutable), `detectChanges()`, `destroy()`, and `rootNodes`.

### What the `*` really does

```html
<p *appUnless="cond">Hi</p>
<!-- desugars to -->
<ng-template [appUnless]="cond"><p>Hi</p></ng-template>
```

The `<ng-template>` produces a comment node `<!--container-->` in the DOM. The directive's `ViewContainerRef` anchors there. This is why elements with `*` are never "on" the element: the host is the template anchor, not the `<p>`.

---

## 13. Microsyntax Context and Type Guards

### Microsyntax

The string after `*directive=` is **microsyntax**, a mini-language the compiler expands into bindings on the `ng-template`.

```html
<li *appRepeat="3; let i = index; let first = first; as total">...</li>
```

Rules of expansion:

- The first expression binds to the input named after the directive: `appRepeat`.
- `key: expr` or `key expr` binds the input named `directiveKey` (the directive name plus capitalized key). So `of items` becomes the `appRepeatOf` input; `trackBy: fn` becomes `appRepeatTrackBy`.
- `let x` alone takes the context's `$implicit` property.
- `let x = prop` takes `context.prop`.
- `as name` aliases the value of the preceding expression (shorthand for `let name = directiveName`).
- Separators (`;` or `,`) between clauses are optional.

### A repeating directive with context

```ts
interface RepeatContext {
  $implicit: number;   // the index, for `let i`
  index: number;
  count: number;
  first: boolean;
  last: boolean;
}

@Directive({ selector: '[appRepeat]' })
export class RepeatDirective {
  private tpl = inject(TemplateRef<RepeatContext>);
  private vcr = inject(ViewContainerRef);

  appRepeat = input.required<number>();

  constructor() {
    effect(() => {
      const n = this.appRepeat();
      this.vcr.clear();
      for (let i = 0; i < n; i++) {
        this.vcr.createEmbeddedView(this.tpl, {
          $implicit: i, index: i, count: n, first: i === 0, last: i === n - 1,
        });
      }
    });
  }

  // type guard for the template context
  static ngTemplateContextGuard(
    dir: RepeatDirective,
    ctx: unknown
  ): ctx is RepeatContext {
    return true;
  }
}
```

```html
<span *appRepeat="3; let i; let last = last">{{ i }}{{ last ? '.' : ',' }}</span>
```

### Type guards

With `strictTemplates`, Angular type-checks templates. For the variables you declare with `let`, the checker needs to know the context type. You provide it with a **static method** named `ngTemplateContextGuard` on the directive:

```ts
static ngTemplateContextGuard(dir: RepeatDirective, ctx: unknown): ctx is RepeatContext { return true; }
```

The method is never called at runtime. It exists only for the compiler.

A second guard narrows an **input** when the template body is only rendered if a condition holds. Declare a static field `ngTemplateGuard_<inputName>`:

```ts
// narrows the type of `user` inside the template to non-null, like ngIf does
static ngTemplateGuard_appIf: 'binding';
```

`NgIf` uses `static ngTemplateGuard_ngIf: 'binding'`, which tells the checker "inside the template, treat the bound expression as truthy".

### Using a directive like `as`

```html
<div *appLoad="userId(); let user">{{ user.name }}</div>
```

Without `ngTemplateContextGuard`, `user` is typed `any`. With it, `user` gets the type you declare. This is the main reason the guard exists.

### Component-like structural directive composition

A structural directive may itself inject other things (a service, `ViewContainerRef`) and create **components** instead of templates:

```ts
@Directive({ selector: '[appHasRole]' })
export class HasRoleDirective {
  private tpl = inject(TemplateRef);
  private vcr = inject(ViewContainerRef);
  private auth = inject(AuthService);

  appHasRole = input.required<string>();

  constructor() {
    effect(() => {
      this.vcr.clear();
      if (this.auth.roles().includes(this.appHasRole())) {
        this.vcr.createEmbeddedView(this.tpl);
      }
    });
  }
}
```

```html
<button *appHasRole="'admin'">Delete user</button>
```

Remember a UI check is not security. The server must enforce authorization.

---

## 14. Directive Composition API hostDirectives

Since **Angular 15**, a directive or component can apply other directives to its own host through `hostDirectives`, without the template author writing them. This is composition instead of inheritance.

```ts
@Directive({
  selector: '[appFocusRing]',
  host: { '[class.focus-ring]': 'true' },
})
export class FocusRingDirective {}

@Directive({
  selector: '[appTooltip]',
})
export class TooltipDirective {
  text = input('', { alias: 'tooltipText' });
}

@Component({
  selector: 'app-icon-button',
  hostDirectives: [
    FocusRingDirective,
    {
      directive: TooltipDirective,
      inputs: ['tooltipText: label'],   // expose input as `label`
    },
  ],
  template: `<ng-content />`,
})
export class IconButtonComponent {}
```

```html
<app-icon-button label="Delete">X</app-icon-button>
```

Rules:

- Host directives must be **standalone** (the default since v19). They are applied automatically; their selectors do not need to appear in the template.
- By default a host directive's inputs and outputs are **not exposed**. You choose which to expose with `inputs` and `outputs`, using `'name'` or `'internalName: publicAlias'`.
- Host directives can themselves have `hostDirectives`. Execution order: host directives are instantiated first (in order listed), then the host.
- A host directive's host bindings and listeners apply to the same element. Lifecycle hooks run for each one.
- The host (component or directive) can **inject** its host directives with `inject(FocusRingDirective)` to drive them.
- Conflicts: if two host directives expose an input with the same public name, that is an error. Use aliases.
- You cannot use host directives on things with a structural `*` microsyntax in a meaningful way, and a host directive cannot itself be a component.

### Why it matters

| Old way | Composition API |
|---|---|
| Inheritance chains, `abstract` base classes | Small single-purpose directives composed |
| Template authors must remember to add 3 attributes | Component declares them once |
| Hard to share behavior across unrelated classes | Any component can use `hostDirectives: [X]` |

The Angular CDK ships behaviors (`CdkMenu`, `CdkListbox`, etc.) designed to be composed this way.

---

## 15. Directives vs Components vs Pipes

| | Directive | Component | Pipe |
|---|---|---|---|
| Decorator | `@Directive` | `@Component` | `@Pipe` |
| Template | none | required (inline or `templateUrl`) | none |
| Attached to | an existing element, via selector | its own element | an expression value in a template |
| Typical job | behavior, host manipulation, template stamping | UI unit | transform a value for display |
| Instances per use | one per matching element | one per use | shared instance if pure and no state |
| Can inject services | yes | yes | yes |
| Selector | attribute / class / element | usually element | name used after `\|` |

Choosing:

- Reusable **behavior** on any element (autofocus, click-outside, permissions, drag): directive.
- Reusable **chunk of UI with its own markup and styles**: component.
- Pure **value formatting** (currency, date, truncate): pipe.
- Conditional or repeated **template stamping** you cannot express with `@if`/`@for`: structural directive.
- Combining several directives on one element repeatedly: a component with `hostDirectives`.

A directive cannot have a template, styles (view encapsulation), or `changeDetection` config. If you find yourself wanting any of these, you want a component with an attribute selector (for example `selector: 'button[app-button]'`), which is a legitimate pattern for styled native elements.

---

## 16. Testing Directives

Test a directive by hosting it inside a small test component and asserting on the DOM.

```ts
import { Component } from '@angular/core';
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { By } from '@angular/platform-browser';
import { HighlightDirective } from './highlight.directive';

@Component({
  imports: [HighlightDirective],
  template: `
    <p appHighlight="red" id="a">A</p>
    <p id="b">B</p>
  `,
})
class HostComponent {}

describe('HighlightDirective', () => {
  let fixture: ComponentFixture<HostComponent>;

  beforeEach(() => {
    fixture = TestBed.createComponent(HostComponent);
    fixture.detectChanges();
  });

  it('highlights on hover', () => {
    const p = fixture.debugElement.query(By.css('#a'));
    p.triggerEventHandler('mouseenter');
    expect(p.nativeElement.style.backgroundColor).toBe('red');
    p.triggerEventHandler('mouseleave');
    expect(p.nativeElement.style.backgroundColor).toBe('');
  });

  it('is attached only to the matching element', () => {
    const matches = fixture.debugElement.queryAll(By.directive(HighlightDirective));
    expect(matches.length).toBe(1);
  });

  it('exposes the directive instance', () => {
    const dir = fixture.debugElement
      .query(By.directive(HighlightDirective))
      .injector.get(HighlightDirective);
    expect(dir).toBeTruthy();
  });
});
```

Tips:

- `triggerEventHandler(name, eventObj)` calls the listener registered by Angular without dispatching a real DOM event. Use `nativeElement.dispatchEvent(new Event('mouseenter'))` for a real event.
- For inputs, bind in the host template or use `fixture.componentRef.setInput(...)` for components.
- After changing state call `fixture.detectChanges()` (or rely on `await fixture.whenStable()` in zoneless mode).
- For structural directives, assert on `fixture.nativeElement.textContent` or query results before and after the condition changes.
- Directive `host` metadata is tested through the DOM state it produces, never by calling private members.

---

## 17. Pitfalls Direct DOM Access and SSR Safety

### Direct DOM access

`nativeElement` gives you the real DOM node, which is powerful but dangerous:

- **XSS risk**: writing `nativeElement.innerHTML = userString` bypasses Angular's sanitizer. Use `[innerHTML]` binding, which sanitizes.
- **Renderer independence**: code using `document.createElement` or `nativeElement` fails or behaves strangely in SSR, web workers, or tests without a DOM.
- **Fighting Angular**: mutating the DOM that Angular also manages (children created by `@for`) breaks change detection and hydration.

### SSR safety

On the server there is no `window`, `document` (the global one), `localStorage`, `IntersectionObserver`, and so on. A directive that touches them in a constructor or `ngOnInit` crashes server rendering.

```ts
import { afterNextRender, inject, PLATFORM_ID, DOCUMENT } from '@angular/core';
import { isPlatformBrowser } from '@angular/common';

@Directive({ selector: '[appAutofocus]' })
export class AutofocusDirective {
  private el = inject(ElementRef<HTMLElement>);

  constructor() {
    // runs only in the browser, after Angular has rendered the DOM
    afterNextRender(() => this.el.nativeElement.focus());
  }
}
```

Safe options:

- `afterNextRender(() => {...})` or `afterEveryRender` (in an injection context such as the constructor) for browser-only work. These replaced most `isPlatformBrowser` checks.
- `isPlatformBrowser(inject(PLATFORM_ID))` for explicit branching.
- Inject the `DOCUMENT` token (imported from `@angular/core` in recent versions; older code imports it from `@angular/common`) instead of using the global `document`.
- Use `Renderer2` for DOM operations that must also work on the server.

### Hydration

With `provideClientHydration()`, the server DOM must match what the client would generate. A directive that changes the DOM structure in the constructor (instead of after render) can cause hydration mismatch errors (NG0500 family). Put DOM-mutating code in `afterNextRender`.

### Other common mistakes

| Mistake | Fix |
|---|---|
| Forgot to import the directive in the standalone component | add it to `imports` |
| Selector typo, directive never matches | check camelCase for attribute selectors |
| Using `*ngIf` and `*ngFor` together on one element | `ng-container` or blocks |
| Listener on `window` never removed | use `host` `(window:...)` which cleans up |
| Reading input in the constructor | inputs are not set yet; use `ngOnInit`, `effect`, or computed |
| `ExpressionChangedAfterItHasBeenCheckedError` after a directive changes state inside a hook | move the change earlier or into a signal |
| Using `@HostListener` and `host` for the same event | pick one style |
| Structural directive creating views on every effect run | track `hasView`, or compare with the previous value |
| Not unsubscribing from subscriptions in the directive | use `takeUntilDestroyed()` or `DestroyRef.onDestroy` |

Cleanup in a directive:

```ts
private destroyRef = inject(DestroyRef);

constructor() {
  const obs = new ResizeObserver(() => this.measure());
  obs.observe(inject(ElementRef).nativeElement);
  this.destroyRef.onDestroy(() => obs.disconnect());
}
```

(`ResizeObserver` is browser only; wrap in `afterNextRender` for SSR apps.)

---

## Quick Cheat Sheet

```ts
// Attribute directive
@Directive({
  selector: '[appX]',
  exportAs: 'appX',
  host: { '[class.on]': 'on()', '(click)': 'toggle()' },
})
export class XDirective {
  on = signal(false);
  value = input('', { alias: 'appX' });
  changed = output<boolean>();
  el = inject(ElementRef<HTMLElement>);
  toggle() { this.on.update(v => !v); this.changed.emit(this.on()); }
}

// Structural directive
@Directive({ selector: '[appIf]' })
export class IfDirective {
  tpl = inject(TemplateRef); vcr = inject(ViewContainerRef);
  appIf = input.required<boolean>();
  constructor() { effect(() => { this.vcr.clear(); if (this.appIf()) this.vcr.createEmbeddedView(this.tpl); }); }
}

// Composition
@Component({ hostDirectives: [{ directive: X, inputs: ['a: b'], outputs: ['c'] }] })
```

| Item | Remember |
|---|---|
| Kinds | component (has template), attribute, structural |
| Modern control flow | `@if`, `@for` (with `track`), `@switch`, `@defer`; `*ngIf` etc deprecated since v20 |
| Class/style | prefer `[class.x]`, `[class]`, `[style.x]`, `[style]` over `ngClass` and `ngStyle` |
| Host behavior | `host: {...}` over `@HostBinding` and `@HostListener` |
| Host element | `inject(ElementRef)`; DOM edits via `Renderer2` or host bindings |
| `*` sugar | wraps element in `<ng-template [directive]>` |
| Structural needs | `TemplateRef` + `ViewContainerRef` |
| Microsyntax | `*dir="expr; let x = prop; key: expr; as alias"` |
| Context typing | `static ngTemplateContextGuard` and `ngTemplateGuard_input` |
| `exportAs` | gives `#ref="name"` a directive instance |
| Composition | `hostDirectives` (v15+), expose with `inputs` and `outputs` |
| Images | `NgOptimizedImage`, `ngSrc`, `width`/`height` or `fill`, `priority` for LCP |
| SSR | `afterNextRender`, `DOCUMENT` token, no raw `window` |
| Generate | `ng g directive name` |

---

## Practice Questions

**1. What is the difference between a component and an attribute directive, and how do they relate?**

<details><summary>Answer</summary>

A component is a directive with a template (and optional styles and change detection settings). An attribute directive has no template and only changes the appearance or behavior of an existing element. `@Component` is built on `@Directive`, so everything a directive can do (inputs, outputs, host bindings, exportAs, injection) a component can do too.

</details>

**2. Why does `<li *ngFor="let x of xs" *ngIf="x.ok">` fail, and how do you fix it?**

<details><summary>Answer</summary>

Each `*` expands into a separate `<ng-template>`, and Angular allows only one structural directive per element because the nesting order would be ambiguous. Wrap one in `<ng-container>`: `<ng-container *ngFor="let x of xs"><li *ngIf="x.ok">...</li></ng-container>`. With control flow blocks you write `@for (x of xs; track x.id) { @if (x.ok) { <li>...</li> } }`.

</details>

**3. Rewrite this with the `host` metadata: `@HostBinding('class.open') isOpen = false; @HostListener('click') toggle() { this.isOpen = !this.isOpen; }`.**

<details><summary>Answer</summary>

```ts
@Directive({
  selector: '[appDrop]',
  host: { '[class.open]': 'isOpen()', '(click)': 'toggle()' },
})
export class DropDirective {
  isOpen = signal(false);
  toggle() { this.isOpen.update(v => !v); }
}
```

The `host` property is the style the Angular guide recommends; the decorators still work.

</details>

**4. What do `TemplateRef` and `ViewContainerRef` represent in a structural directive?**

<details><summary>Answer</summary>

`TemplateRef` is the compiled content of the `<ng-template>` that the `*` syntax created (the blueprint). `ViewContainerRef` is an anchor location in the DOM where views can be created, removed, moved and cleared. The directive calls `vcr.createEmbeddedView(tpl, context)` to stamp the blueprint and `vcr.clear()` to remove it.

</details>

**5. What does `*appRepeat="3; let i = index; as total"` expand to, and which input receives the `3`?**

<details><summary>Answer</summary>

It becomes `<ng-template [appRepeat]="3" let-i="index" let-total="appRepeat">...</ng-template>`. The first expression binds to the input named like the directive (`appRepeat`). `let i = index` reads `context.index`, and `as total` aliases the bound value. Additional keyed clauses such as `of items` bind `appRepeatOf`.

</details>

**6. What is `ngTemplateContextGuard` for, and does it run at runtime?**

<details><summary>Answer</summary>

It is a static method on a structural directive that tells the template type-checker the type of the context object, so variables declared with `let` are typed instead of `any` under `strictTemplates`. It never runs at runtime and normally just returns `true`. Its sibling `static ngTemplateGuard_inputName: 'binding'` narrows an input as truthy inside the template, as `NgIf` does.

</details>

**7. When do you need `exportAs`?**

<details><summary>Answer</summary>

When a template variable must reference the directive instance (to call its methods or read its signals) rather than the DOM element: `<div appToggle #t="appToggle"> ... t.toggle()`. Without `exportAs` the `#t` variable points at the element or component.

</details>

**8. How does the directive composition API differ from inheritance, and what must you do to expose a host directive's input?**

<details><summary>Answer</summary>

`hostDirectives` applies other standalone directives to the host automatically and composes behavior from small parts, instead of building a class hierarchy. Host directive inputs and outputs are hidden by default; you expose them in the config, for example `{ directive: TooltipDirective, inputs: ['tooltipText: label'] }`. It exists since Angular 15 and the host can `inject()` the applied directives.

</details>

**9. A directive calls `window.matchMedia(...)` in its constructor, and server rendering crashes. Fix it.**

<details><summary>Answer</summary>

There is no `window` on the server. Move browser-only work into `afterNextRender(() => { ... })` called from the constructor (injection context), or guard with `isPlatformBrowser(inject(PLATFORM_ID))`. Prefer `afterNextRender` because it also avoids hydration mismatches caused by DOM changes before the first render completes. Clean up with `inject(DestroyRef).onDestroy(...)`.

</details>

**10. Why is `nativeElement.innerHTML = value` in a directive a problem, and what should you use?**

<details><summary>Answer</summary>

It bypasses Angular's built-in sanitization (an XSS risk), it breaks when no real DOM exists (SSR, workers), and it can desynchronize Angular's view of the DOM. Prefer template bindings such as `[innerHTML]` (which sanitizes), host bindings, or `Renderer2` for necessary imperative operations, and use `DomSanitizer` bypass methods only for values you fully trust.

</details>
