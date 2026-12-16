# Angular Component Communication and Content Projection

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [The Big Picture of Component Communication](#1-the-big-picture-of-component-communication)
2. [Parent to Child with Input](#2-parent-to-child-with-input)
3. [Signal Inputs with input and input.required](#3-signal-inputs-with-input-and-inputrequired)
4. [Input Transforms Aliases and Reacting to Changes](#4-input-transforms-aliases-and-reacting-to-changes)
5. [Child to Parent with Output and EventEmitter](#5-child-to-parent-with-output-and-eventemitter)
6. [The output Function and RxJS Interop](#6-the-output-function-and-rxjs-interop)
7. [Two-Way Binding with model](#7-two-way-binding-with-model)
8. [Template Reference Variables](#8-template-reference-variables)
9. [ViewChild and ViewChildren](#9-viewchild-and-viewchildren)
10. [ContentChild and ContentChildren](#10-contentchild-and-contentchildren)
11. [Signal Queries](#11-signal-queries)
12. [Content Projection with ng-content](#12-content-projection-with-ng-content)
13. [Multi-Slot Projection select ngProjectAs and Fallback Content](#13-multi-slot-projection-select-ngprojectas-and-fallback-content)
14. [Projecting ng-template and Template Slots](#14-projecting-ng-template-and-template-slots)
15. [Sharing State Through Services](#15-sharing-state-through-services)
16. [Smart vs Presentational Components](#16-smart-vs-presentational-components)
17. [Change Detection Interplay](#17-change-detection-interplay)
18. [Common Mistakes](#18-common-mistakes)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. The Big Picture of Component Communication

An Angular app is a tree of components. Data and events must move along that tree in a disciplined way.

```
                 +-----------------+
                 |     Parent      |
                 +--------+--------+
     input() / model()    |   ^   output() / model()
     (data flows down)    v   |   (events flow up)
                 +--------+--------+
                 |      Child      |
                 +-----------------+

   Siblings / distant components  --->  shared service (signals or observables)
   Parent reads child API         --->  viewChild() / template ref
   Parent provides markup         --->  <ng-content> / ng-template
```

| Need | Tool |
|---|---|
| Parent passes data to child | `input()` (or `@Input`) |
| Child notifies parent | `output()` (or `@Output`) |
| Parent and child share one writable value | `model()` (two-way binding `[()]`) |
| Parent calls a child method / reads child state | `viewChild()`, template variable |
| Component exposes slots for parent markup | `<ng-content>` |
| Component reads projected children | `contentChild()`, `contentChildren()` |
| Unrelated components share state | injectable service holding signals or observables |

The rule of thumb: **data down, events up**. Reaching into a child (queries) or sharing a service are escape hatches for specific cases.

---

## 2. Parent to Child with Input

### Decorator form `@Input`

The decorator style predates signals and is everywhere in existing code. It is still supported.

```ts
import { Component, Input } from '@angular/core';

@Component({
  selector: 'app-user-card',
  template: `<h3>{{ name }}</h3><p>Age: {{ age }}</p>`,
})
export class UserCardComponent {
  @Input() name = '';
  @Input() age = 0;
}
```

```html
<app-user-card name="Asha" [age]="31" />
```

- `name="Asha"` passes a **string literal**.
- `[age]="31"` evaluates an **expression** (number here).
- `@Input` values are plain properties, so you read `age`, not `age()`.

### Required inputs

```ts
@Input({ required: true }) id!: number;
```

If the parent omits it the compiler reports an error. The `!` tells TypeScript you promise it will be set.

### Detecting changes: `ngOnChanges` and setters

```ts
export class ChartComponent implements OnChanges {
  @Input() data: number[] = [];

  ngOnChanges(changes: SimpleChanges) {
    if (changes['data']) {
      const { previousValue, currentValue, firstChange } = changes['data'];
      // react
    }
  }
}
```

An input can also be a setter:

```ts
private _name = '';
@Input() set name(v: string) { this._name = v.trim(); }
get name() { return this._name; }
```

### Lifecycle order

`constructor` (inputs not yet set) then `ngOnChanges` then `ngOnInit` (first place inputs are readable) then `ngDoCheck`... Reading an input in the constructor gives the default value, a classic mistake.

The signal-based replacement (next section) solves this more cleanly, and is the recommended style in new code.

---

## 3. Signal Inputs with input and input.required

Signal inputs (stable since Angular 19, introduced in 17.1) are declared with the `input()` function. The field is a read-only **signal**.

```ts
import { Component, input, computed } from '@angular/core';

@Component({
  selector: 'app-product',
  template: `
    <h3>{{ name() }}</h3>
    <p>{{ priceWithTax() | currency }}</p>
    @if (featured()) { <span class="badge">Featured</span> }
  `,
})
export class ProductComponent {
  name = input.required<string>();     // parent must provide it
  price = input(0);                    // optional, default 0 -> InputSignal<number>
  featured = input(false);             // InputSignal<boolean>
  note = input<string>();              // InputSignal<string | undefined>

  priceWithTax = computed(() => this.price() * 1.2);
}
```

```html
<app-product name="Mug" [price]="12.5" [featured]="true" />
```

Benefits over `@Input`:

- **Reactivity for free**: use it inside `computed()`, `effect()`, `linkedSignal()`, or in the template, and everything updates automatically. No `ngOnChanges` plumbing.
- **Type safety**: `input.required<T>()` has no `undefined`, and no `!` needed; reading it before the value exists is not possible in a legitimate flow.
- **Read-only**: you cannot call `.set()` on an input signal. Derive with `computed` or copy with `linkedSignal` if you need a local editable version.
- Works with zoneless and OnPush change detection without extra effort.

Forms of the function:

| Declaration | Type | Notes |
|---|---|---|
| `input<string>()` | `InputSignal<string \| undefined>` | optional |
| `input('x')` | `InputSignal<string>` | optional with default |
| `input.required<string>()` | `InputSignal<string>` | compile error if missing |
| `input(0, { transform })` | `InputSignalWithTransform<number, In>` | transforms incoming value |
| `input(0, { alias: 'count' })` | | public name differs |

Reading rules:

- Call it: `this.name()`.
- Reading a required input in the constructor or field initializers (outside a reactive context) throws, because the value is not bound yet. Use `computed`, `effect`, `ngOnInit`, or the template.
- Inputs must be class fields initialized with `input()`: the compiler detects them statically. Do not assign `input()` conditionally or in a method.

### Migration

`ng generate @angular/core:signal-input-migration` converts `@Input` fields to `input()`. Related schematics exist for outputs and queries.

---

## 4. Input Transforms Aliases and Reacting to Changes

### Transforms

A transform converts whatever the parent writes into the type the component wants. It must be a **pure** function with the signature `(v: In) => Out`.

```ts
import { booleanAttribute, numberAttribute } from '@angular/core';

export class ButtonComponent {
  // <app-button disabled> or [disabled]="'true'" -> boolean
  disabled = input(false, { transform: booleanAttribute });
  size = input(16, { transform: numberAttribute });          // "20" -> 20
  label = input('', { transform: (v: string | null | undefined) => (v ?? '').trim() });
}
```

Decorator equivalent: `@Input({ transform: booleanAttribute }) disabled = false;`

`booleanAttribute` turns the empty attribute `<app-button disabled>` into `true` and `'false'` into `false`. `numberAttribute` parses numerics and returns `NaN` for junk (it also accepts a second argument as the fallback value, usable inside your own lambda: `v => numberAttribute(v, 10)`).

### Alias

```ts
count = input(0, { alias: 'itemCount' });   // <app-x [itemCount]="3" />
```

Aliases protect an external API when you rename the internal field. Do not alias to native DOM property names unless intended.

### Reacting to input changes

| Goal | Use |
|---|---|
| Derived value | `computed(() => ...)` |
| Local editable copy that resets when input changes | `linkedSignal(() => this.value())` |
| Side effect (log, call imperative API) | `effect(() => ...)` |
| Fetch when input changes | `resource({ params: () => this.id(), loader })` |
| Old API | `ngOnChanges`, setters |

```ts
export class UserDetailComponent {
  userId = input.required<number>();

  user = resource({
    params: () => ({ id: this.userId() }),
    loader: ({ params, abortSignal }) =>
      fetch(`/api/users/${params.id}`, { signal: abortSignal }).then(r => r.json()),
  });
}
```

### Binding a signal input from a parent

The parent passes the **value**, not the signal:

```html
<app-product [price]="currentPrice()" />   <!-- call the parent's signal -->
```

Passing `[price]="currentPrice"` (without the call) passes the signal function object itself, a common error that type checking usually catches.

### Input binding for routes

With `withComponentInputBinding()` in the router, route params, query params and resolver data are bound to component inputs by name:

```ts
provideRouter(routes, withComponentInputBinding());
// route: { path: 'user/:id', component: UserDetailComponent }
// UserDetailComponent has: id = input.required<string>();
```

---

## 5. Child to Parent with Output and EventEmitter

### `@Output` with `EventEmitter`

```ts
import { Component, EventEmitter, Output } from '@angular/core';

@Component({
  selector: 'app-counter',
  template: `<button (click)="inc()">+</button>`,
})
export class CounterComponent {
  @Output() changed = new EventEmitter<number>();
  private n = 0;
  inc() { this.changed.emit(++this.n); }
}
```

```html
<app-counter (changed)="onChanged($event)" />
```

- `$event` is whatever was passed to `emit`.
- `EventEmitter` extends RxJS `Subject`, but treat it only as an output channel: do not call `.subscribe()` on it inside the same app unless you must, and do not use it for services (use `Subject` or signals there).
- Output names should not clash with native DOM events (`click`, `change`): a native event also bubbles from the element and can trigger the parent handler twice.
- Prefer naming without the `on` prefix (`saved`, not `onSaved`).

### Event flow

```
user click -> child handler -> emit(value)
                                  |
                      parent (changed)="handler($event)"
                                  v
                       parent updates its own state
                                  |
                      new [input] values flow back down
```

Outputs do **not** bubble up the component tree like DOM events. Only the direct parent template can listen. For deep communication use a service or pass the handler through intermediate components.

---

## 6. The output Function and RxJS Interop

The modern way (stable since Angular 19, introduced 17.3):

```ts
import { Component, output } from '@angular/core';

@Component({
  selector: 'app-search-box',
  template: `
    <input #q (keyup.enter)="search.emit(q.value)" />
    <button (click)="clear.emit()">Clear</button>
  `,
})
export class SearchBoxComponent {
  search = output<string>();
  clear = output();                       // OutputEmitterRef<void>
  renamed = output<number>({ alias: 'valueChange' });
}
```

```html
<app-search-box (search)="run($event)" (clear)="reset()" />
```

Differences from `EventEmitter`:

- `OutputEmitterRef` is **not** an Observable, so no accidental `subscribe`-misuse. It has `emit()` and `subscribe(callback)` (programmatic listening, returns a subscription-like with `unsubscribe`).
- Emitting after the owning component or directive is destroyed throws an error (NG0953) rather than silently doing nothing.
- Same template syntax `(name)="..."`.

### Interop with RxJS

```ts
import { outputFromObservable, outputToObservable } from '@angular/core/rxjs-interop';

export class SearchComponent {
  private term$ = new Subject<string>();

  // emits to the parent whenever term$ emits; subscription tied to component lifetime
  results = outputFromObservable(
    this.term$.pipe(debounceTime(300), distinctUntilChanged())
  );
}

// elsewhere, convert an output ref to an observable
const events$ = outputToObservable(this.child.results);
```

`outputFromObservable` forwards the observable's emissions to listeners of the output, and the subscription is cleaned up when the component is destroyed. Do not rely on errors reaching the parent; handle them with `catchError` before bridging.

### Listening to an output programmatically

```ts
const ref = viewContainerRef.createComponent(SearchBoxComponent);
ref.instance.search.subscribe(term => console.log(term));
```

### Migration

`ng generate @angular/core:output-migration` converts `@Output` + `EventEmitter` to `output()`.

---

## 7. Two-Way Binding with model

Two-way binding `[(value)]` is syntax sugar for `[value]` plus `(valueChange)`. The `model()` function creates a **writable signal input** plus the matching `valueChange` output in one declaration (stable since Angular 19, introduced 17.2).

```ts
import { Component, model } from '@angular/core';

@Component({
  selector: 'app-rating',
  template: `
    @for (s of [1,2,3,4,5]; track s) {
      <button (click)="value.set(s)" [class.on]="s <= value()">*</button>
    }
  `,
})
export class RatingComponent {
  value = model(0);                 // ModelSignal<number>
  // model.required<number>() also exists
}
```

```html
<app-rating [(value)]="stars" />       <!-- parent: stars is a signal or a plain property -->
```

With a signal in the parent: `[(value)]="stars"` where `stars = signal(3)`. Angular writes straight to that signal. With a plain property it behaves like the classic pattern.

What `model()` gives:

| Aspect | Behavior |
|---|---|
| Input side | `[value]="x"` one-way works too |
| Output side | `(valueChange)="..."` emits whenever the child calls `set` or `update` |
| Local reads | `value()` like any signal |
| Local writes | `value.set(...)`, `value.update(...)` writes and notifies the parent |
| Alias | `model(0, { alias: 'rating' })` gives `[(rating)]` |

Old style equivalent:

```ts
@Input() value = 0;
@Output() valueChange = new EventEmitter<number>();
set(v: number) { this.value = v; this.valueChange.emit(v); }
```

Use `model` for form-control-like components (toggle, rating, tab selection, dialog open state). Do not use it just to avoid thinking about data flow: a child writing parent state silently makes debugging harder. Prefer one-way `input` plus `output` when the parent must validate or veto the change.

Forms controls: custom form controls with `ControlValueAccessor` is the older approach; in Signal Forms (see the signals notes) a custom control just exposes a `value` model and the form binds it through the `[formField]` directive.

---

## 8. Template Reference Variables

A `#name` creates a variable usable anywhere in the same template.

```html
<input #box placeholder="Type" />
<button (click)="log(box.value)">Log</button>

<app-timer #t />
<button (click)="t.start()">Start</button>
<button (click)="t.stop()">Stop</button>
```

What the variable holds depends on where it is:

| Placed on | Gets |
|---|---|
| HTML element | the DOM element (`HTMLInputElement`) |
| component element | the component instance |
| element with directive + `#x="exportName"` | that directive instance |
| `ng-template` | `TemplateRef` |

This is the lightest parent-to-child "command" mechanism for things like `focus()`, `start()`. It only works **within the template**. For access in the class, use queries (next sections).

Scope notes:

- Variables are visible in the whole template (including nested elements), but **not** inside an embedded view's parent in reverse: a ref declared inside an `@if` or `@for` block is only visible in that block.
- A variable on an element inside an `@for` is per iteration.

---

## 9. ViewChild and ViewChildren

Queries find things in a component's **own template** (the view).

### Decorator forms

```ts
import { Component, ViewChild, ViewChildren, ElementRef, QueryList, AfterViewInit } from '@angular/core';

@Component({
  selector: 'app-form',
  imports: [ItemComponent],
  template: `
    <input #nameInput />
    <app-item *ngFor="let i of items" [item]="i" />
  `,
})
export class FormComponent implements AfterViewInit {
  @ViewChild('nameInput') nameInput!: ElementRef<HTMLInputElement>;
  @ViewChild(ItemComponent) firstItem?: ItemComponent;
  @ViewChildren(ItemComponent) allItems!: QueryList<ItemComponent>;

  ngAfterViewInit() {
    this.nameInput.nativeElement.focus();
    this.allItems.changes.subscribe(list => console.log(list.length));
  }
}
```

Key options:

- Locator: a **template ref name** (string), a **component or directive class**, or a **provider token**.
- `read`: choose what to return, for example `@ViewChild('x', { read: ViewContainerRef })`, or `ElementRef` from a component element.
- `static: true`: resolved before the first change detection; only works if the target is not inside `@if`/`@for`/`*ngIf`. Default `false`, resolved after view init.

Timing:

| Hook | `@ViewChild` ready? |
|---|---|
| constructor, `ngOnInit` | no (unless `static: true`) |
| `ngAfterViewInit` | yes |

`QueryList` is iterable (`forEach`, `map`, `toArray`, `first`, `last`, `length`) and has a `.changes` observable.

A query only sees elements in this component's own template, never inside a child component's template (that is encapsulated).

Modern replacement: signal queries (section 11).

---

## 10. ContentChild and ContentChildren

Content queries find things **projected into** the component by its user, the content between the component's tags.

```html
<!-- usage -->
<app-tabs>
  <app-tab title="One">First</app-tab>
  <app-tab title="Two">Second</app-tab>
</app-tabs>
```

```ts
@Component({
  selector: 'app-tabs',
  template: `
    <nav>
      @for (t of tabs; track t) { <button (click)="select(t)">{{ t.title }}</button> }
    </nav>
    <ng-content />
  `,
})
export class TabsComponent implements AfterContentInit {
  @ContentChildren(TabComponent) tabs!: QueryList<TabComponent>;
  @ContentChild('header') header?: ElementRef;

  ngAfterContentInit() {
    this.select(this.tabs.first);
  }
}
```

Options:

- `@ContentChildren(X, { descendants: true })`: by default direct content children only match; `descendants: true` also finds nested ones. (For `@ContentChild` the default is already descendants.)
- Timing: content is available in `ngAfterContentInit`, **before** the component's own view is initialized.
- `@ViewChild` vs `@ContentChild`: view = in my template; content = between my tags in the parent's template.

```
<app-tabs>                <- content: lives in the PARENT's template
   <app-tab/>             -> @ContentChildren in TabsComponent
</app-tabs>

TabsComponent template:
   <nav>...</nav>         -> @ViewChild in TabsComponent
   <ng-content/>
```

---

## 11. Signal Queries

Stable since Angular 19 (introduced 17.2). They replace the four decorators with functions that return **signals**, so no lifecycle timing worries and no `QueryList`.

| Decorator | Signal function | Returns |
|---|---|---|
| `@ViewChild` | `viewChild()` | `Signal<T \| undefined>` |
| `@ViewChild` (required) | `viewChild.required()` | `Signal<T>` (throws if missing when read) |
| `@ViewChildren` | `viewChildren()` | `Signal<readonly T[]>` |
| `@ContentChild` | `contentChild()` | `Signal<T \| undefined>` |
| `@ContentChild` required | `contentChild.required()` | `Signal<T>` |
| `@ContentChildren` | `contentChildren()` | `Signal<readonly T[]>` |

```ts
import { Component, viewChild, viewChildren, contentChildren, contentChild, ElementRef, effect, computed } from '@angular/core';

@Component({
  selector: 'app-panel',
  imports: [ItemComponent],
  template: `
    <input #search />
    @for (i of items(); track i.id) { <app-item [item]="i" /> }
    <ng-content />
  `,
})
export class PanelComponent {
  items = input.required<Item[]>();

  search = viewChild.required<ElementRef<HTMLInputElement>>('search');
  rendered = viewChildren(ItemComponent);
  first = viewChild(ItemComponent);
  headers = contentChildren(HeaderDirective, { descendants: true });
  footer = contentChild('footer', { read: ElementRef });

  count = computed(() => this.rendered().length);

  constructor() {
    effect(() => {
      // runs again whenever the set of rendered items changes
      console.log('items rendered:', this.rendered().length);
    });
    afterNextRender(() => this.search().nativeElement.focus());
  }
}
```

Features:

- Reactive: results update when the view changes. Use in `computed` and `effect`.
- `read` option works as before.
- No `static` option: not needed.
- Signal queries replace `ngAfterViewInit` logic: put the work in an `effect` (or `afterNextRender` for one-time DOM actions).
- The locator must be a **static literal** in the decorator-like call (string or class), so the compiler can analyse it.

Gotchas:

- A required query throws if no match exists when read, including during early lifecycle.
- A signal query result is **read-only**.
- Effects triggered by queries run after the view updates; do not write to inputs from them.

Migration: `ng generate @angular/core:signal-queries-migration`.

---

## 12. Content Projection with ng-content

Content projection lets a component render markup supplied by its user, like children in React or slots in Web Components.

```ts
@Component({
  selector: 'app-card',
  template: `
    <div class="card">
      <ng-content />
    </div>
  `,
  styles: `.card { border: 1px solid #ccc; padding: 1rem; border-radius: 8px; }`,
})
export class CardComponent {}
```

```html
<app-card>
  <h2>Title</h2>
  <p>Some body text</p>
</app-card>
```

Output:

```html
<app-card><div class="card"><h2>Title</h2><p>Some body text</p></div></app-card>
```

Important facts:

- Projected content is **created and owned by the parent** (the component whose template contains it). Its bindings and event handlers use the **parent's** context, and its styles follow the parent's encapsulation, not the card's.
- The card controls only where it appears, not how it is built.
- The content is instantiated **even if the card never renders it** (for example, `<ng-content />` inside `@if (false)`). `ng-content` is a placement tag, not a conditional creator. If you want lazy content, use `ng-template` (section 14).
- `<ng-content>` cannot be used with an `*ngIf` that repeats it expecting multiple copies: one projection slot gets content only once.
- The self-closing syntax `<ng-content />` is valid since Angular 16/17. `<ng-content></ng-content>` works everywhere.

---

## 13. Multi-Slot Projection select ngProjectAs and Fallback Content

### Multiple slots with `select`

`select` takes a CSS selector (element, class, attribute, `:not()`) matching top-level projected nodes.

```ts
@Component({
  selector: 'app-dialog',
  template: `
    <header><ng-content select="[dialog-title]" /></header>
    <section><ng-content /></section>                       <!-- default slot -->
    <footer><ng-content select="app-actions, [dialog-actions]" /></footer>
  `,
})
export class DialogComponent {}
```

```html
<app-dialog>
  <h2 dialog-title>Delete item?</h2>
  <p>This cannot be undone.</p>
  <div dialog-actions><button>Cancel</button><button>OK</button></div>
</app-dialog>
```

Rules:

- Nodes that match no `select` go to the slot **without** `select` (the default slot). If no default exists, they are dropped.
- Each node projects into the **first** matching slot.
- Matching is done on **direct children** of the component tag. Nesting inside another element means only the outer element is tested.
- Selectors are evaluated at compile time; they cannot be dynamic.

### `ngProjectAs`

When you must wrap content (so the real element differs) use `ngProjectAs` to make Angular treat a node as if it matched another selector:

```html
<app-dialog>
  <ng-container ngProjectAs="[dialog-title]">
    <h2>Dynamic {{ name }}</h2>
  </ng-container>
</app-dialog>
```

It is especially useful on `<ng-container>`, which otherwise has no attributes to match, and for structural directives:

```html
<app-dialog>
  <h2 *ngIf="show" ngProjectAs="[dialog-title]">Title</h2>   <!-- legacy ngIf shown; @if cannot take ngProjectAs -->
</app-dialog>
```

With a control flow block you cannot attach attributes to the block itself. Wrap the block in an `ng-container` carrying `ngProjectAs`, or put the block inside the element that has the attribute. (I recall that a block whose only root is a single element can be matched by `select` on that element, but I did not verify this across versions; use `ngProjectAs` to be safe.)

### Fallback content (Angular 18+)

Content placed inside `<ng-content>` is used when nothing is projected into the slot.

```html
<button class="btn">
  <ng-content select="[icon]">
    <span class="default-icon">*</span>
  </ng-content>
  <ng-content>Submit</ng-content>
</button>
```

```html
<app-btn>Save</app-btn>             <!-- default icon + "Save" -->
<app-btn><i icon>+</i>Add</app-btn>  <!-- custom icon + "Add" -->
```

Before v18, fallback content did not exist; you had to pair a `@ContentChild` check with `*ngIf`/`@if`.

### Rendering projected content conditionally

If you need to know whether content was supplied:

```ts
header = contentChild('header');        // <ng-content select="[header]">
// template: @if (header()) { <header><ng-content select="[header]" /></header> }
```

Be careful: `<ng-content>` inside an `@if` is still evaluated only once for the projected nodes, so a conditional projection slot works for hiding, but toggling does not re-create content.

### `ngComponentOutlet` and dynamic content

For content projected into a dynamically created component, pass `projectableNodes` to `createComponent` or use `ngComponentOutlet` with `ngComponentOutletContent`.

---

## 14. Projecting ng-template and Template Slots

Projected content is always created eagerly. To let the child decide **when and how often** to create the markup (lazy, repeated, or with data), pass an `ng-template`.

### Template passed via content query

```ts
@Directive({ selector: 'ng-template[appRow]' })
export class RowTemplateDirective {
  tpl = inject(TemplateRef<RowContext>);
  static ngTemplateContextGuard(d: RowTemplateDirective, ctx: unknown): ctx is RowContext { return true; }
}
interface RowContext { $implicit: User; index: number; }

@Component({
  selector: 'app-user-list',
  imports: [NgTemplateOutlet],
  template: `
    <ul>
      @for (u of users(); track u.id; let i = $index) {
        <li>
          <ng-container
            [ngTemplateOutlet]="row()?.tpl ?? fallback"
            [ngTemplateOutletContext]="{ $implicit: u, index: i }" />
        </li>
      }
    </ul>
    <ng-template #fallback let-u>{{ u.name }}</ng-template>
  `,
})
export class UserListComponent {
  users = input.required<User[]>();
  row = contentChild(RowTemplateDirective);
}
```

```html
<app-user-list [users]="users">
  <ng-template appRow let-user let-i="index">
    <strong>{{ i + 1 }}.</strong> {{ user.name }}
  </ng-template>
</app-user-list>
```

This is the render-prop or "template slot" pattern used by tables, virtual scrolls and data grids (for example Angular Material's `matCellDef`).

### Template passed via input

```ts
rowTemplate = input<TemplateRef<{ $implicit: User }>>();
```

```html
<app-user-list [users]="u" [rowTemplate]="myRow" />
<ng-template #myRow let-user>{{ user.name }}</ng-template>
```

### Content vs template: when to choose

| | `<ng-content>` | `ng-template` + outlet |
|---|---|---|
| Created | immediately by the parent, once | when and as often as the child wants |
| Data from child | none (parent scope only) | via template context |
| Lazy | no | yes |
| Syntax for consumer | plain markup | wrap in `ng-template` |

### `ng-container` and `ng-template` differences

`<ng-container>` renders nothing but is a real node for structural directives and projection (with `ngProjectAs`). `<ng-template>` is a non-rendered blueprint. Do not confuse them.

---

## 15. Sharing State Through Services

For siblings, distant components, or state that outlives a component, inject a shared service. With signals it is concise.

```ts
import { Injectable, signal, computed } from '@angular/core';

export interface CartItem { id: number; name: string; qty: number; price: number; }

@Injectable({ providedIn: 'root' })
export class CartStore {
  private readonly _items = signal<CartItem[]>([]);

  readonly items = this._items.asReadonly();
  readonly count = computed(() => this._items().reduce((n, i) => n + i.qty, 0));
  readonly total = computed(() => this._items().reduce((s, i) => s + i.qty * i.price, 0));

  add(item: CartItem) {
    this._items.update(list => {
      const existing = list.find(i => i.id === item.id);
      return existing
        ? list.map(i => (i.id === item.id ? { ...i, qty: i.qty + item.qty } : i))
        : [...list, item];
    });
  }
  clear() { this._items.set([]); }
}
```

```ts
@Component({ selector: 'app-header', template: `Cart ({{ cart.count() }})` })
export class HeaderComponent { cart = inject(CartStore); }

@Component({ selector: 'app-product', template: `<button (click)="cart.add(p())">Add</button>` })
export class ProductComponent { cart = inject(CartStore); p = input.required<CartItem>(); }
```

Both components see the same signals; no parent is needed.

### Service scoping

| Provided in | Lifetime / instances |
|---|---|
| `providedIn: 'root'` | one for the whole app |
| component `providers: [Store]` | one per component instance (and its children), destroyed with it |
| route `providers` | one per route injector |

A component-level provider is the clean way to share state between a parent and its children without making it global (a wizard, a form group).

### Observable-based services

The classic approach uses `BehaviorSubject`:

```ts
private readonly _user = new BehaviorSubject<User | null>(null);
readonly user$ = this._user.asObservable();
```

Consumers use `async` pipe or `toSignal(user$)`. Prefer signals for synchronous UI state and RxJS for event streams and async flows.

### Other mechanisms

- **Router state**: query params and route params for state that should survive refresh and be shareable by URL.
- **`localStorage`/IndexedDB** for persistence, wrapped in a service (SSR safe).
- Do not use `@ViewChild` plus manual property poking to synchronize siblings.
- State libraries (NgRx, NgRx SignalStore, TanStack Query for Angular, Akita descendants) are available when the app grows; plain signal services are often enough.

---

## 16. Smart vs Presentational Components

A pattern for splitting responsibilities.

| | Smart (container) | Presentational (dumb, UI) |
|---|---|---|
| Knows about | services, routing, state, HTTP | only its inputs and outputs |
| Gets data | injects services | `input()` |
| Changes data | calls services | emits `output()` events |
| Reuse | low (feature specific) | high |
| Testing | needs service mocks | only inputs and outputs |
| Change detection | default or OnPush | OnPush (always) |

```ts
// presentational
@Component({
  selector: 'app-todo-list',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @for (t of todos(); track t.id) {
      <label>
        <input type="checkbox" [checked]="t.done" (change)="toggled.emit(t.id)" />
        {{ t.title }}
      </label>
      <button (click)="removed.emit(t.id)">x</button>
    } @empty { <p>Nothing to do</p> }
  `,
})
export class TodoListComponent {
  todos = input.required<readonly Todo[]>();
  toggled = output<number>();
  removed = output<number>();
}

// smart
@Component({
  selector: 'app-todos-page',
  imports: [TodoListComponent],
  template: `
    <app-todo-list [todos]="store.todos()" (toggled)="store.toggle($event)" (removed)="store.remove($event)" />
  `,
})
export class TodosPageComponent { store = inject(TodoStore); }
```

Guidelines:

- Keep presentational components free of `HttpClient`, `Router` and global stores.
- Do not mutate input objects in the child: emit an event and let the owner produce a new object. This is what makes OnPush and signal equality work.
- Don't over-split: a tiny component used once need not be pure.

---

## 17. Change Detection Interplay

How data movement relates to when views update:

- A **signal input** change marks the component for check (it participates in signal-based reactivity, so it works with OnPush and zoneless).
- `@Input` decorator values are compared by reference at the binding site; the child with `OnPush` re-checks only when an input **reference** changes, an event originates in it, an `async` pipe or signal it reads changes, or `markForCheck` is called.
- **Mutating** an object or array passed to an OnPush child does nothing visible with decorators (same reference). Replace with a new object (`[...arr, x]`, `{ ...o, k: v }`) or use signals.
- `output()` emissions run inside the parent's event handler, which triggers the parent's change detection.
- In **zoneless** apps (`provideZonelessChangeDetection()`, stable since v20.2 and default for new projects from v21), change detection runs only after signal writes, template event listeners, `markForCheck`, `async` pipe emissions, and a few other notifiers. Mutating plain fields from `setTimeout` or a promise callback will not update the view. Use signals.
- **Default strategy rename**: in Angular 22 the `ChangeDetectionStrategy` enum documents OnPush as the default for components and introduces `Eager` as the name of the old behavior; `Default` is deprecated in favor of `Eager`. Check your project's version and migration notes before relying on the default in older apps.

`ExpressionChangedAfterItHasBeenCheckedError` (NG0100) appears in dev mode when a binding's value changes after it was checked in the same pass. Common sources in communication code:

- A child's `ngOnInit` emits an output that changes a parent binding already rendered. Fix: move state into a shared signal, emit asynchronously only if unavoidable, or restructure so the parent owns the state.
- A parent reading a `@ViewChild` in a template binding and the child changing it in `ngAfterViewInit`.

Signal-based `model()`, `input()` and `viewChild()` avoid most of these because updates are scheduled consistently.

---

## 18. Common Mistakes

| Mistake | Why it hurts | Fix |
|---|---|---|
| Reading an input in the constructor | not yet bound | use `ngOnInit`, `computed`, `effect` |
| Passing a signal without calling it (`[x]="sig"`) | passes the function object | `[x]="sig()"` |
| Mutating an input object in the child | breaks OnPush, hides data flow | emit an event, create a new object in the owner |
| Output named like a native event (`click`) | handler may run twice | choose a distinct name |
| Using `@ViewChild` target in `ngOnInit` | undefined, unless `static: true` | use `ngAfterViewInit` or `viewChild()` with an effect |
| Expecting outputs to bubble | they do not | use a service or pass callbacks |
| `ng-content` inside `@if` to "lazy-create" | content is still created eagerly | use `ng-template` plus outlet |
| Wrong `select` because content is nested in a wrapper | only direct children match | use `ngProjectAs` or restructure |
| Two-way binding to a non-assignable expression `[(x)]="a()"` | compile error: not assignable | bind to a writable signal `[(x)]="a"` |
| Using `EventEmitter` for services | it is an output tool | use `Subject` or signals |
| Child writes parent state via a `model` without the parent knowing | hard to debug | prefer input plus output where veto matters |
| Calling `.set()` on an input signal | read-only | use `linkedSignal` for a local copy |
| Putting all state in a root service "just in case" | hidden coupling, leaks across routes | scope services to the feature or component |
| Forgetting `imports` for the child component | unknown element error | add to the parent's `imports` array |

Debugging tip: Angular DevTools (browser extension) shows the component tree, inputs and outputs, and lets you inspect signals and injectors.

---

## Quick Cheat Sheet

```ts
// parent -> child
name = input.required<string>();
size = input(16, { transform: numberAttribute, alias: 'px' });
// child -> parent
saved = output<Item>();            // this.saved.emit(item)   (saved)="..."
// two-way
value = model(0);                  // [(value)]="sig"
// queries
el   = viewChild.required<ElementRef>('box');
kids = viewChildren(ItemComponent);
hdr  = contentChild(HeaderDirective);
tabs = contentChildren(TabComponent, { descendants: true });
```

```html
<!-- single slot, multi slot, fallback -->
<ng-content />
<ng-content select="[title]" />
<ng-content select="footer">Default footer</ng-content>
<!-- force a node into a slot -->
<ng-container ngProjectAs="[title]">...</ng-container>
<!-- template slot -->
<ng-container *ngTemplateOutlet="tpl; context: { $implicit: item }" />
```

| Topic | Remember |
|---|---|
| Data direction | down with inputs, up with outputs |
| Signal input | read with `()`, read-only, works in `computed` and `effect` |
| `model()` | writable input plus `xChange` output, enables `[(x)]` |
| Outputs | do not bubble; names must not clash with DOM events |
| View vs content | view = my template; content = between my tags |
| Query timing | signal queries need no lifecycle hooks; decorators use `ngAfterViewInit` / `ngAfterContentInit` |
| `ng-content` | placement only, content is created by the parent eagerly |
| Fallback content | content inside `<ng-content>`, v18+ |
| Lazy or data-rich slots | `ng-template` and `ngTemplateOutlet` |
| Shared state | root or component-scoped service with signals |
| Patterns | smart (state) + presentational (inputs and outputs, OnPush) |
| Migrations | `ng g @angular/core:signal-input-migration`, `output-migration`, `signal-queries-migration` |

---

## Practice Questions

**1. How do you declare a required numeric input `count` using signals, and how do you read it in the class and in the template?**

<details><summary>Answer</summary>

`count = input.required<number>();`. In the class read it by calling `this.count()`; in the template use `{{ count() }}`. It is a read-only signal, so you cannot `.set()` it. Reading it in the constructor (outside a reactive context) throws because the value is not bound yet; use `computed`, `effect`, `ngOnInit` or the template.

</details>

**2. A parent mutates an array it passed to an OnPush child with `arr.push(x)` and the child does not update. Why, and how do you fix it?**

<details><summary>Answer</summary>

OnPush (and decorator inputs) compare by reference, and `push` keeps the same reference. Create a new array (`arr = [...arr, x]`) or hold the data in a signal and update it immutably (`list.update(l => [...l, x])`). Signal inputs notify when the value changes by `Object.is` comparison, so they need a new reference too.

</details>

**3. What does `model()` produce, and what is `[(value)]="x"` shorthand for?**

<details><summary>Answer</summary>

`model()` declares a writable signal that is both an input named `value` and an output named `valueChange`. `[(value)]="x"` is shorthand for `[value]="x" (valueChange)="x = $event"`; if `x` is a signal in the parent, Angular writes the new value to it directly. Calling `value.set(...)` inside the child updates the local signal and emits `valueChange`.

</details>

**4. Difference between `viewChild` and `contentChild`?**

<details><summary>Answer</summary>

`viewChild` queries elements and components declared in the component's own template. `contentChild` queries nodes that the component's user placed between its tags (projected content). View results are ready after the view is created; content results are ready in `ngAfterContentInit`, before the view's own initialization. With signal queries both return signals so timing is handled for you.

</details>

**5. Why might `@ViewChild('box')` be undefined in `ngOnInit`, and what are the two fixes?**

<details><summary>Answer</summary>

Queries resolve after the view is created, and if the element is inside `@if` or `*ngIf` it may not exist yet. Fixes: access it in `ngAfterViewInit` (or an effect/`afterNextRender` when using `viewChild()`), or use `{ static: true }` only if the element is never inside a conditional or loop.

</details>

**6. Write a card with a title slot (attribute `card-title`), a default body slot, and a footer slot with fallback "Default footer".**

<details><summary>Answer</summary>

```html
<header><ng-content select="[card-title]" /></header>
<section><ng-content /></section>
<footer><ng-content select="[card-footer]">Default footer</ng-content></footer>
```

Fallback content inside `ng-content` is supported from Angular 18. Usage: `<app-card><h2 card-title>Hi</h2>Body</app-card>` renders the default footer text because no `card-footer` node was provided.

</details>

**7. When is `ngProjectAs` needed?**

<details><summary>Answer</summary>

When the node you want to project does not itself carry the attribute or tag the slot's `select` expects, usually because you wrapped it, or because it is an `<ng-container>` (which has no matching attributes). `<ng-container ngProjectAs="[card-title]">` makes Angular treat the container as if it matched `[card-title]`. Matching otherwise applies only to the direct children of the component tag.

</details>

**8. Is content inside `<ng-content>` created lazily if the `ng-content` is inside `@if (false)`?**

<details><summary>Answer</summary>

No. Projected content is instantiated by the parent regardless of whether the child places it in the DOM, so component constructors and bindings in the projected content still run. To render lazily or repeatedly, project an `ng-template` (captured with `contentChild` or passed as an input) and stamp it with `ngTemplateOutlet`.

</details>

**9. How do two unrelated components share a counter without a common parent?**

<details><summary>Answer</summary>

Create an injectable service (`providedIn: 'root'`, or scoped via `providers`) that holds a `signal` and exposes it read-only with `asReadonly()` plus methods that change it. Both components `inject()` the service and read the signal in their templates. With RxJS the equivalent is a `BehaviorSubject` consumed via the `async` pipe or `toSignal`.

</details>

**10. What is the difference between `EventEmitter` outputs and the `output()` function?**

<details><summary>Answer</summary>

`EventEmitter` extends RxJS `Subject` (so it can be misused as an Observable) and is declared with the `@Output` decorator. `output()` returns an `OutputEmitterRef` with just `emit` and a minimal `subscribe`, is declared as a field initializer so the compiler can analyze it, and throws if you emit after the component is destroyed. Template usage `(name)="..."` is identical. Use `outputFromObservable` and `outputToObservable` from `@angular/core/rxjs-interop` to bridge to RxJS.

</details>
