# Angular Templates and Data Binding

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What a Template Is](#1-what-a-template-is)
2. [Interpolation](#2-interpolation)
3. [Template Expression Rules](#3-template-expression-rules)
4. [Property Binding](#4-property-binding)
5. [Attribute, Class and Style Binding](#5-attribute-class-and-style-binding)
6. [Event Binding](#6-event-binding)
7. [Two-Way Binding](#7-two-way-binding)
8. [Template Reference Variables](#8-template-reference-variables)
9. [Safe Navigation, Non-Null Assertion and @let](#9-safe-navigation-non-null-assertion-and-let)
10. [Control Flow: @if, @else and @else if](#10-control-flow-if-else-and-else-if)
11. [Control Flow: @for](#11-control-flow-for)
12. [Control Flow: @switch](#12-control-flow-switch)
13. [Deferrable Views: @defer](#13-deferrable-views-defer)
14. [Legacy Structural Directives: *ngIf, *ngFor, ngSwitch](#14-legacy-structural-directives-ngif-ngfor-ngswitch)
15. [ng-template, ng-container and ngTemplateOutlet](#15-ng-template-ng-container-and-ngtemplateoutlet)
16. [Pipes in Templates and the async Pipe](#16-pipes-in-templates-and-the-async-pipe)
17. [Built-in Pipes in Detail](#17-built-in-pipes-in-detail)
18. [Pure vs Impure Pipes](#18-pure-vs-impure-pipes)
19. [Writing Custom Pipes](#19-writing-custom-pipes)
20. [Common Mistakes](#20-common-mistakes)
21. [Quick Cheat Sheet](#quick-cheat-sheet)
22. [Practice Questions](#practice-questions)

---

## 1. What a Template Is

A **template** is the HTML of a component, extended with Angular syntax. Angular compiles it ahead of time into JavaScript instructions that create and update the DOM. It is not a string evaluated at runtime, which is why template syntax is restricted and type-checked.

What you can write in a template:

| Syntax | Purpose | Example |
|---|---|---|
| `{{ expr }}` | Interpolation | `{{ user.name }}` |
| `[prop]="expr"` | Property binding (data into the DOM/child) | `[disabled]="busy()"` |
| `(event)="stmt"` | Event binding | `(click)="save()"` |
| `[(prop)]="field"` | Two-way binding | `[(ngModel)]="name"` |
| `#ref` | Template reference variable | `<input #q>` |
| `@if`, `@for`, `@switch`, `@defer`, `@let` | Built-in control flow and declarations | see sections 10 to 13 |
| `\| pipe` | Transform a value | `{{ d \| date }}` |
| `<ng-content>`, `<ng-template>`, `<ng-container>` | Structural helpers | section 15 |

Direction of data:

```
 class  --- {{ x }} / [prop]="x" --->  DOM
 class  <--- (event)="handler($event)" ---  DOM
 class  <--> [(prop)]="x" <-->  DOM
```

A template sees the members of its component class (`public` and `protected`, not `private`), template reference variables, `@let` variables and control-flow locals. It does not see globals such as `window`, `document`, `Math` or `console`. Expose what you need through the class.

```ts
@Component({
  selector: 'app-demo',
  template: `<p>{{ Math.round(price) }}</p>`,   // error: Math is not accessible
})
export class Demo {
  price = 2.6;
}
```

```ts
protected readonly Math = Math;   // now the template can use Math.round(...)
```

---

## 2. Interpolation

Interpolation embeds an expression's value as text.

```ts
@Component({
  selector: 'app-hello',
  template: `
    <h1>Hello, {{ name }}!</h1>
    <p>2 + 3 = {{ 2 + 3 }}</p>
    <p>{{ items.length }} items</p>
    <p>{{ isAdmin ? 'Admin' : 'User' }}</p>
    <p>{{ greet('Ada') }}</p>
    <p>{{ count() }}</p>            <!-- reading a signal: call it -->
  `,
})
export class Hello {
  name = 'Angular';
  items = [1, 2, 3];
  isAdmin = true;
  count = signal(5);
  greet(n: string) { return `Hi ${n}`; }
}
```

Facts:

- The expression is converted to a string. `null` and `undefined` render as an empty string.
- Objects render as `[object Object]`; use the `json` pipe to inspect.
- Interpolation is **escaped**: HTML in the value is shown as text, not parsed. This protects against XSS.
- Interpolation also works inside attribute values: `<img src="/img/{{ id }}.png">`. This is shorthand for property binding `[src]="'/img/' + id + '.png'"`.
- Prefer property binding or computed values for complex logic.

Template literals in expressions (Angular 19.2+) are also accepted: `{{ `${first} ${last}` }}`. (Recalled from the release notes; verify on your version.)

To change the delimiters or to print literal braces use `&#123;&#123;` entities, or the `ngNonBindable` attribute:

```html
<p ngNonBindable>{{ this is shown literally }}</p>
```

In Angular 19+, you can also write the opening brace `{` literally; a literal `@` or `}` in text must be written as `&#64;` and `&#125;` because they now start/end control-flow blocks:

```html
<p>email&#64;example.com</p>
```

---

## 3. Template Expression Rules

Template expressions are a **restricted subset of TypeScript/JavaScript**. They must be fast and free of side effects, because Angular evaluates them on every change detection of that view.

Allowed: property access, method calls, literals, arithmetic, comparison, logical operators, ternary, `??`, `?.`, array/object literals, pipes, function calls on signals.

Not allowed or restricted:

| Not allowed | Reason or alternative |
|---|---|
| Assignment (`=`, `+=`) in interpolation and property bindings | Side effects. Allowed only inside event handlers |
| `new`, `typeof` (older versions), `instanceof` | Not in the expression language. Newer versions added `typeof` (19+), `in` and `**` (20+); verify on your version |
| Increment/decrement (`++`, `--`) | Side effects |
| Bitwise operators (`\|`, `&`) | `\|` is the pipe operator |
| Chaining with `;` or `,` outside event handlers | Use a method |
| Access to globals (`window`, `document`, `Math`) | Expose through the class |
| Private class members | The template compiles as outside code |
| Arrow functions and `function` | Not supported; define a method |

Guidelines:

1. **Quick execution.** Do not call expensive functions in the template; they run on every check. Use `computed()`, a pure pipe, or precompute.
2. **No side effects.** A template expression must not change state (this causes `ExpressionChangedAfterItHasBeenCheckedError`).
3. **Idempotent.** The same inputs give the same result.

```html
<!-- Bad: runs sort every check -->
<li *ngFor="let u of getSortedUsers()">...</li>

<!-- Good -->
@for (u of sortedUsers(); track u.id) { <li>{{ u.name }}</li> }
```

```ts
protected readonly sortedUsers = computed(() =>
  [...this.users()].sort((a, b) => a.name.localeCompare(b.name)),
);
```

Operator precedence: pipes have **lower** precedence than the ternary, so parenthesise:

```html
{{ cond ? a : b | uppercase }}     <!-- pipe applies to b only -->
{{ (cond ? a : b) | uppercase }}   <!-- pipe applies to the result -->
```

---

## 4. Property Binding

Property binding sets a **DOM property** (or a component input) to the value of an expression. Syntax: square brackets around the target.

```html
<img [src]="photoUrl" [alt]="user.name" />
<button [disabled]="isSaving()">Save</button>
<input [value]="query()" />
<app-user-card [user]="selectedUser()" [compact]="true" />
<div [hidden]="!visible"></div>
<a [href]="link">Link</a>
<div [innerHTML]="safeHtml"></div>
```

The target can be:

1. A **property of a DOM element** (`disabled`, `value`, `src`, `hidden`, `textContent`).
2. An **input** of a component or directive (`[user]`).
3. A directive's own input (`[ngClass]`, `[ngStyle]`).

The binding is evaluated and assigned whenever the expression's value changes (one-way, class to DOM).

### Property vs attribute

HTML **attributes** initialise DOM **properties**. After that, the property can change while the attribute stays put. Angular binds **properties**.

```html
<input value="Ada" />        <!-- attribute: initial value only -->
<input [value]="name" />     <!-- property: current value, kept in sync with the class -->
```

Some attributes have no matching property (`aria-*`, `colspan`); bind those with `[attr.x]` (next section).

### Constants and strings

```html
<app-card title="Static text" />           <!-- plain attribute: string input -->
<app-card [title]="'Static text'" />       <!-- same, but explicit expression -->
<app-card [count]="5" />                   <!-- number 5 -->
<app-card count="5" />                     <!-- string '5' (unless the input has a transform) -->
```

### Security

Angular sanitises values bound to dangerous properties (`innerHTML`, `href`, `src` of iframes, style). Unsafe content is stripped and a warning is logged in dev mode. To deliberately bypass (only for trusted content) use `DomSanitizer.bypassSecurityTrustHtml`, and never apply it to user input.

```html
<div [innerHTML]="description"></div>   <!-- sanitised: <script> removed -->
```

### Binding to inputs: signal inputs

```ts
export class UserCard {
  readonly user = input.required<User>();     // parent: [user]="u"
  readonly compact = input(false);
}
```

Inside the child template you read them as signals: `{{ user().name }}`.

---

## 5. Attribute, Class and Style Binding

### Attribute binding

For HTML attributes with no DOM property. Syntax `[attr.name]`.

```html
<button [attr.aria-label]="label()">X</button>
<td [attr.colspan]="span">...</td>
<div [attr.data-id]="item.id"></div>
<svg [attr.viewBox]="viewBox"></svg>
<p [attr.title]="tooltip ?? null">   <!-- null or undefined removes the attribute -->
```

When the value is `null` or `undefined`, the attribute is **removed**. Property binding to `[colspan]` fails with "Can't bind to 'colspan' since it isn't a known property of 'td'" because the DOM property is `colSpan`.

### Class binding

```html
<!-- single class on/off -->
<div [class.active]="isActive()"></div>
<div [class.is-error]="hasError() && touched()"></div>

<!-- replace/merge: string, array or object -->
<div [class]="'card ' + variant()"></div>
<div [class]="['card', variant()]"></div>
<div [class]="{ card: true, active: isActive(), disabled: !enabled() }"></div>

<!-- static classes are merged with bound ones -->
<div class="card" [class.active]="isActive()"></div>
```

Static `class="card"` and `[class]` bindings are **merged**, not overwritten (since Ivy). A class name containing special characters (`w-1/2` in Tailwind) can be bound as `[class.w-1/2]="x"` only in some forms; use the object syntax with quotes instead: `[class]="{ 'w-1/2': half }"`.

### Style binding

```html
<div [style.color]="textColor()"></div>
<div [style.width.px]="width()"></div>            <!-- unit suffix: px, %, em, rem -->
<div [style.font-size.rem]="1.2"></div>
<div [style.background-color]="isError() ? 'red' : null"></div>   <!-- null removes -->
<div [style]="{ color: textColor(), 'font-size.px': size() }"></div>
<div [style]="'color: red; padding: 8px'"></div>
<div [style.--accent]="accent()"></div>           <!-- CSS custom property -->
```

### ngClass and ngStyle (legacy-style directives)

`NgClass` and `NgStyle` still work (import them from `@angular/common`), but the plain `[class]` and `[style]` bindings cover nearly all cases and are preferred.

```html
<div [ngClass]="{ active: isActive, 'text-muted': !enabled }"></div>
<div [ngStyle]="{ 'font-size.px': size }"></div>
```

| Need | Preferred |
|---|---|
| Toggle one class | `[class.name]="cond"` |
| Several classes | `[class]="{ a: x, b: y }"` |
| Set one style with unit | `[style.width.px]="n"` |
| ARIA / data attributes | `[attr.aria-expanded]="open()"` |

---

## 6. Event Binding

Event binding listens to events from DOM elements, components (outputs) or directives. Syntax: parentheses around the event name, with a **statement** on the right.

```html
<button (click)="save()">Save</button>
<input (input)="onInput($event)" (blur)="touched.set(true)" />
<form (submit)="onSubmit($event)"></form>
<app-rating (rated)="onRated($event)" />       <!-- component output -->
```

```ts
protected onInput(event: Event): void {
  const value = (event.target as HTMLInputElement).value;
  this.query.set(value);
}

protected onSubmit(event: SubmitEvent): void {
  event.preventDefault();
  /* ... */
}

protected onRated(stars: number): void {}   // $event is the emitted value for outputs
```

### $event

`$event` is the event object for DOM events, and the **emitted value** for component outputs. Under `strictTemplates`, DOM event types are inferred by the event name for known elements, but `event.target` is only `EventTarget | null`, so you need a cast. Common patterns:

```html
<input #box (input)="query.set(box.value)" />         <!-- avoid $event with a ref variable -->
<input (input)="query.set($any($event.target).value)" />   <!-- $any disables type checking -->
```

### Multiple statements and assignments

Event handlers may contain assignments, and several statements separated by `;`:

```html
<button (click)="open = !open; count = count + 1">Toggle</button>
<button (click)="count.set(count() + 1)">+</button>
<input (keyup.enter)="add(box.value); box.value = ''" #box />
```

Keep handlers short; call a method for anything more.

### Key event filtering

Angular provides pseudo-events that filter keyboard events by key, so you do not need `if ($event.key === 'Enter')`.

```html
<input (keydown.enter)="submit()" />
<input (keyup.escape)="cancel()" />
<input (keydown.arrowdown)="next()" (keydown.arrowup)="prev()" />
<input (keydown.control.s)="save($event)" />          <!-- modifier combos: control, shift, alt, meta -->
<input (keydown.shift.enter)="newLine()" />
<input (keydown.space)="toggle()" />
```

Modifiers are lowercased names joined with dots (`control`, `alt`, `shift`, `meta`). The key name matches `KeyboardEvent.key` in lower case (`enter`, `escape`, `arrowdown`, `space`). Use `$event.preventDefault()` to stop the browser's default.

### Event modifiers via the event object

```html
<a href="/x" (click)="open($event)">Link</a>
```

```ts
open(e: MouseEvent) { e.preventDefault(); e.stopPropagation(); }
```

An expression that evaluates to `false` in older code used to prevent default; rely on explicit `preventDefault()` instead.

### Global and host targets

```html
<div (window:resize)="onResize($event)" (document:keydown.escape)="close()"></div>
```

These listeners are added and removed with the component.

### Custom events (outputs)

```ts
@Component({ selector: 'app-search', template: `<input #q (keyup.enter)="search.emit(q.value)" />` })
export class Search {
  readonly search = output<string>();      // modern
  // @Output() search = new EventEmitter<string>();   // legacy
}
```

```html
<app-search (search)="runSearch($event)" />
```

### Event delegation and performance

Each `(event)` creates a listener. For long lists Angular's event dispatching with `@for` is optimised, but binding one handler on the parent and using `$event.target` can reduce listeners in very large lists.

---

## 7. Two-Way Binding

Two-way binding keeps a value in sync in both directions: the class value updates the view, and user changes update the class. The syntax `[(x)]="value"` is "banana in a box": a **b**ox of square brackets containing parentheses.

It is exactly shorthand for a property binding plus an event binding named `xChange`:

```html
<app-counter [(value)]="count" />
<!-- is shorthand for -->
<app-counter [value]="count" (valueChange)="count = $event" />
```

### With forms: [(ngModel)]

`ngModel` comes from `FormsModule`. Import it in the component:

```ts
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-name-form',
  imports: [FormsModule],
  template: `
    <input [(ngModel)]="name" placeholder="Your name" />
    <p>Hello, {{ name }}</p>
  `,
})
export class NameForm {
  name = '';
}
```

`[(ngModel)]` expands to `[ngModel]="name" (ngModelChange)="name = $event"`. You can bind it to a **signal** directly (this works with `WritableSignal` in current versions):

```ts
protected readonly name = signal('');
```

```html
<input [(ngModel)]="name" />       <!-- writes to the signal with name.set(...) -->
<p>{{ name() }}</p>
```

You can also split it for transformation:

```html
<input [ngModel]="name" (ngModelChange)="name = $event.toUpperCase()" />
```

Forgetting to import `FormsModule` gives: `Can't bind to 'ngModel' since it isn't a known property of 'input'`.

A `name` attribute is required when `ngModel` is used inside a `<form>` (template-driven form):

```html
<form #f="ngForm" (ngSubmit)="submit(f.value)">
  <input name="email" [(ngModel)]="email" required email #em="ngModel" />
  @if (em.invalid && em.touched) { <small>Enter a valid email</small> }
  <button [disabled]="f.invalid">Send</button>
</form>
```

Forms are covered in depth in their own note. Reactive forms use `[formControl]`/`formControlName` rather than `[(ngModel)]`. Signal forms (introduced in Angular 21 as experimental, exports exist in the `@angular/forms/signals` entry point in 22.3 which I confirmed from the type definitions) use a different binding directive; check angular.dev for current status before use.

### Custom two-way binding with model()

Modern approach for your own components:

```ts
@Component({
  selector: 'app-counter',
  template: `
    <button (click)="value.set(value() - 1)">-</button>
    {{ value() }}
    <button (click)="value.update(v => v + 1)">+</button>
  `,
})
export class Counter {
  readonly value = model(0);           // creates input "value" and output "valueChange"
}
```

```html
<app-counter [(value)]="count" />      <!-- count can be a plain field or a signal -->
```

When the parent binds a signal, write `[(value)]="countSignal"` (without calling it). The child's `value.set()` updates the parent's signal.

Legacy equivalent:

```ts
@Input() value = 0;
@Output() valueChange = new EventEmitter<number>();
```

The `xChange` naming convention is what makes `[(x)]` work.

---

## 8. Template Reference Variables

A **template reference variable** gives you a name for an element, component, directive or `<ng-template>` in the template. Declare with `#name` (older alternative `ref-name`).

```html
<input #phone placeholder="phone number" />
<button (click)="call(phone.value)">Call</button>
<p>{{ phone.value }}</p>   <!-- value read at check time; not reactive to typing until a check runs -->
```

What the variable refers to:

| Where declared | Refers to |
|---|---|
| On a plain element (`<input #x>`) | The DOM element (`HTMLInputElement`) |
| On a component (`<app-card #c>`) | The component instance |
| On an element with `exportAs` (`<form #f="ngForm">`) | The directive instance named by `exportAs` |
| On `<ng-template #tpl>` | A `TemplateRef` |

```html
<app-timer #t />
<button (click)="t.start()">Start</button>
<button (click)="t.stop()">Stop</button>
```

```html
<form #f="ngForm">...</form>
<button [disabled]="f.invalid">Send</button>
```

Scope rules:

- A reference variable is available **anywhere in the same template**, including before its declaration and in sibling elements.
- It is **not** visible inside another template's scope from outside, for example a variable declared inside an `@if` or `ng-template` block is not visible outside it, but variables declared outside are visible inside.
- Names must be unique within a template scope.

Accessing from the class:

```ts
readonly box = viewChild.required<ElementRef<HTMLInputElement>>('box');
// html: <input #box />
afterNextRender(() => this.box().nativeElement.focus());
```

---

## 9. Safe Navigation, Non-Null Assertion and @let

### Safe navigation `?.`

Returns `undefined` instead of throwing if the left side is `null` or `undefined`.

```html
<p>{{ user?.address?.city }}</p>
<p>{{ list?.[0]?.name }}</p>
<p>{{ user()?.name ?? 'Guest' }}</p>
<button (click)="callback?.()">Go</button>
```

Without it, `user.address.city` throws `Cannot read properties of null` when `user` is null (for example before async data loads).

### Nullish coalescing `??`

```html
{{ nickname ?? name ?? 'Anonymous' }}
```

### Non-null assertion `!`

Tells the type checker a value is not null, with no runtime check:

```html
<p>{{ user()!.name }}</p>
<input [value]="form.get('email')!.value" />
```

Use it sparingly. Prefer `@if (user(); as u) { {{ u.name }} }` which narrows safely.

### $any()

Escape hatch that disables type checking for an expression:

```html
<input (input)="query = $any($event.target).value" />
```

### @let: local template variables (Angular 18.1 preview; stable in 19)

`@let` declares a read-only variable inside the template and keeps it updated when its dependencies change.

```html
@let user = currentUser();
@let fullName = user.first + ' ' + user.last;
@let total = price() * quantity();
@let data = data$ | async;                  <!-- subscribe once, reuse many times -->

<h1>{{ fullName }}</h1>
<p>Total: {{ total | currency }}</p>

@if (data) {
  <app-table [rows]="data.rows" />
}
```

Rules:

- Declare with `@let name = expression;` (the semicolon is required).
- The variable is **read-only** (cannot be reassigned).
- Scope is the current view and its **children** (nested blocks and ng-templates), but not its parent. It cannot be accessed before its declaration.
- Handy for avoiding repeated `async` pipe subscriptions and long expressions.

```html
<!-- Without @let: three subscriptions -->
{{ (user$ | async)?.name }} {{ (user$ | async)?.email }}

<!-- With @let: one -->
@let u = user$ | async;
{{ u?.name }} {{ u?.email }}
```

---

## 10. Control Flow: @if, @else and @else if

Built-in control flow (Angular 17, stable in 18) is part of the template language itself. No imports are needed, it is faster than the directive-based version and type-narrows better.

```html
@if (user()) {
  <p>Welcome, {{ user()!.name }}</p>
} @else if (loading()) {
  <app-spinner />
} @else {
  <a routerLink="/login">Sign in</a>
}
```

### Aliasing the result with `as`

```html
@if (user(); as u) {
  <p>{{ u.name }}</p>            <!-- u is narrowed: not null/undefined/falsy -->
}

@if (user$ | async; as u) {
  <app-profile [user]="u" />
} @else {
  <app-spinner />
}
```

The condition is evaluated for **truthiness**, so `0`, `''`, `null`, `undefined` and `false` are all falsy:

```html
@if (items().length) { ... }       <!-- 0 is falsy -->
@if (count() === 0) { ... }        <!-- explicit when 0 is meaningful -->
```

Blocks can contain any content, including multiple root nodes, with no wrapper element needed (unlike `*ngIf` which needs `ng-container` for multiple nodes with `else`).

### Combining conditions

```html
@if (isAdmin() && !readonly()) { <button>Delete</button> }
@if (a() || b()) { ... }
```

### Compared with legacy

```html
<!-- legacy -->
<div *ngIf="user; else loadingTpl">{{ user.name }}</div>
<ng-template #loadingTpl><app-spinner /></ng-template>
```

---

## 11. Control Flow: @for

```html
<ul>
  @for (item of items(); track item.id) {
    <li>{{ item.name }}</li>
  } @empty {
    <li>No items.</li>
  }
</ul>
```

### track is required

`track` tells Angular how to identify each item so it can **reuse DOM nodes** when the list changes instead of rebuilding everything.

| Expression | Use when |
|---|---|
| `track item.id` | Items have a stable unique id. Best choice |
| `track $index` | Static lists or primitives where identity is the position (items reordered or removed lose state) |
| `track item` | Items are primitives or object references that stay the same |

Omitting `track` is a compile error. A bad track expression (such as one that changes every time, like `track {}` or a random value) destroys and recreates every row; duplicate track keys produce a dev-mode warning and poor reuse.

### Contextual variables

| Variable | Meaning |
|---|---|
| `$index` | Zero-based index |
| `$count` | Total items |
| `$first` | `true` for the first item |
| `$last` | `true` for the last item |
| `$even` | `true` for even index |
| `$odd` | `true` for odd index |

```html
@for (user of users(); track user.id; let i = $index, last = $last, odd = $odd) {
  <tr [class.striped]="odd">
    <td>{{ i + 1 }} of {{ $count }}</td>
    <td>{{ user.name }}</td>
    <td>{{ last ? 'End' : '' }}</td>
  </tr>
} @empty {
  <tr><td colspan="3">No users</td></tr>
}
```

You can use `$index` directly without aliasing; `let x = $index` is only needed to rename it (for example in nested loops).

```html
@for (row of rows; track row.id; let r = $index) {
  @for (cell of row.cells; track cell.id; let c = $index) {
    <span>{{ r }},{{ c }}: {{ cell.value }}</span>
  }
}
```

### What you can iterate

Arrays, and other iterables (such as `Set`, `Map` entries, generators). Maps and plain objects need conversion: iterate `Object.entries(obj)` from a `computed`, or use the `keyvalue` pipe:

```html
@for (entry of settings | keyvalue; track entry.key) {
  <dt>{{ entry.key }}</dt><dd>{{ entry.value }}</dd>
}
```

### @empty

Rendered when the collection is empty (or `null`/`undefined`):

```html
@for (todo of todos(); track todo.id) { <app-todo [todo]="todo" /> }
@empty { <p>Nothing to do.</p> }
```

### Performance notes

- With a correct `track`, adding or moving one item touches only that item's DOM.
- Do not call a function in the `of` expression that creates a new array each time; use `computed`.
- Items are checked via the identity from `track`. If you replace objects with equal copies but use `track item` (object identity), all rows are re-created; use `track item.id`.

### Legacy comparison

```html
<li *ngFor="let item of items; let i = index; trackBy: trackById">{{ item.name }}</li>
```

```ts
trackById(index: number, item: Item) { return item.id; }
```

`*ngFor` without `trackBy` tracked by object identity; `@for` makes the choice mandatory.

---

## 12. Control Flow: @switch

```html
@switch (status()) {
  @case ('loading') { <app-spinner /> }
  @case ('error') { <p class="error">{{ message() }}</p> }
  @case ('success') { <app-results [data]="data()" /> }
  @default { <p>Idle</p> }
}
```

Facts:

- The expression is compared with each `@case` using **strict equality** (`===`).
- **No fall-through**: only the matching case renders, you do not write `break`.
- `@default` is optional and, if present, can be placed anywhere (it is used when nothing matches).
- Cases may be any expression, not just literals. In Angular 21 and earlier each `@case` takes one value (`@case (a) { }`); multiple matches are written as separate cases. (I have not verified whether newer versions allow more.)
- Exhaustiveness is not enforced by the template. With a union type `status`, the template type checker narrows within each case.

Legacy:

```html
<div [ngSwitch]="status">
  <app-spinner *ngSwitchCase="'loading'" />
  <p *ngSwitchCase="'error'">Error</p>
  <p *ngSwitchDefault>Idle</p>
</div>
```

---

## 13. Deferrable Views: @defer

`@defer` loads part of the template (and the components, directives and pipes it uses) **lazily**, in a separate JavaScript chunk, when a **trigger** fires. It reduces the initial bundle size and delays work until it is needed. Available since Angular 17, stable since 18.

```html
@defer {
  <app-heavy-chart [data]="data()" />
}
```

By default this defers until the browser is idle (`on idle`).

### Sub-blocks

```html
@defer (on viewport) {
  <app-comments [postId]="id()" />
} @placeholder (minimum 300ms) {
  <div class="skeleton">Comments</div>
} @loading (after 150ms; minimum 500ms) {
  <app-spinner />
} @error {
  <p>Failed to load comments.</p>
}
```

| Block | Shown | Options |
|---|---|---|
| main `@defer { }` | After the trigger fires and dependencies load | triggers |
| `@placeholder` | Before the trigger. Content is created eagerly | `minimum <time>`: show at least this long to avoid flicker |
| `@loading` | While dependencies are being fetched | `after <time>`: wait before showing; `minimum <time>`: show at least this long |
| `@error` | If loading the dependencies fails | none |

Placeholder, loading and error content is **not** lazy: its dependencies are loaded eagerly.

### Triggers

A trigger decides **when to render**. Several can be listed, separated by semicolons; the first to fire wins.

| Trigger | Fires when |
|---|---|
| `on idle` | Browser is idle (`requestIdleCallback`). Default |
| `on viewport` | The placeholder (or a referenced element) enters the viewport. Needs a placeholder with a single root element, or a reference |
| `on viewport(el)` | The element with reference `#el` enters the viewport |
| `on interaction` | Placeholder (or referenced element) is clicked or receives keydown |
| `on interaction(el)` | Interaction with `#el` |
| `on hover` / `on hover(el)` | Mouse hover or focus |
| `on immediate` | Right away, after the initial render |
| `on timer(5s)` | After a delay (`ms` or `s`) |
| `when expr` | The expression becomes truthy (one-way: once triggered it stays rendered even if the expression goes false) |

```html
<button #loadBtn>Show details</button>

@defer (on interaction(loadBtn)) {
  <app-details />
} @placeholder {
  <p>Details hidden</p>
}

@defer (when showDetails()) { <app-details /> }

@defer (on timer(3s); on viewport) { <app-ad /> } @placeholder { <div class="ad-slot"></div> }
```

Restrictions: `viewport`, `interaction` and `hover` without an argument require a `@placeholder` with exactly one root element, because that element is observed. A reference variable used as a trigger must be in the same template (or a parent) and must be an element that is rendered (not inside the deferred block itself).

### Prefetching

`prefetch` downloads the code earlier than rendering. Same triggers as above (except `immediate` semantics differ slightly).

```html
@defer (on interaction(btn); prefetch on hover(btn)) {
  <app-editor />
}

@defer (when isOpen(); prefetch when isNearOpen()) { <app-dialog /> }

@defer (on viewport; prefetch on idle) { <app-map /> }
```

### Rules for deferred dependencies

For a component to be split into its own chunk:

1. It must be **standalone** (components, directives and pipes used inside the block).
2. It must **not be referenced outside** a `@defer` block in the same file (including by `viewChild` type references that would import it eagerly, or in the component's `imports` and used in non-deferred parts).
3. NgModule-based dependencies are not deferred as separate chunks.

If a dependency is also used eagerly elsewhere in the same component, it remains in the main bundle and `@defer` only delays its rendering, not its download.

### Hydration triggers (SSR, incremental hydration)

With server-side rendering and **incremental hydration**, `hydrate` triggers control when a server-rendered deferred block becomes interactive. Enable it:

```ts
provideClientHydration(withIncrementalHydration())
```

```html
@defer (hydrate on viewport) { <app-comments /> } @placeholder { <p>...</p> }
@defer (hydrate on interaction; hydrate on timer(10s)) { <app-cart /> }
@defer (hydrate when ready()) { <app-widget /> }
@defer (hydrate never) { <app-static-footer /> }        <!-- stays static, never hydrated -->
```

| Hydrate trigger | Meaning |
|---|---|
| `hydrate on idle / viewport / interaction / hover / immediate / timer(n)` | Hydrate the server HTML when the trigger fires |
| `hydrate when expr` | When the condition becomes true |
| `hydrate never` | Never hydrate; stays static HTML |

Incremental hydration became stable in v20 (as I recall; verify on angular.dev). It requires SSR and `provideClientHydration`.

### Testing and server behaviour

- During SSR, `@defer` renders the **placeholder** on the server unless using hydrate triggers; triggers such as viewport/idle are browser-only.
- In unit tests you can control defer blocks with `DeferBlockFixture` (`fixture.getDeferBlocks()`, `render(DeferBlockState.Complete)`).

### When to use

Good fits: below-the-fold sections, heavy charts or editors, modals opened on interaction, comments, admin-only panels. Do not defer content that is above the fold and always needed (it hurts Largest Contentful Paint), and avoid layout shifts by giving the placeholder the same size as the final content.

---

## 14. Legacy Structural Directives: *ngIf, *ngFor, ngSwitch

Before Angular 17 conditionals and loops were **structural directives** from `CommonModule` (`NgIf`, `NgForOf`, `NgSwitch`). In Angular 20 they are marked `@deprecated 20.0` in the type definitions in favour of `@if`/`@for`/`@switch`, but they still work in v22 and exist in countless code bases. In standalone components you must import them: `imports: [NgIf, NgFor, NgSwitch, NgSwitchCase, NgSwitchDefault]` (or `CommonModule` in legacy code).

The leading `*` is syntactic sugar for an `<ng-template>`:

```html
<div *ngIf="show">Hi</div>
<!-- desugars to -->
<ng-template [ngIf]="show"><div>Hi</div></ng-template>
```

### *ngIf

```html
<div *ngIf="user">{{ user.name }}</div>

<div *ngIf="user; else noUser">{{ user.name }}</div>
<ng-template #noUser><p>Please sign in.</p></ng-template>

<div *ngIf="user$ | async as user; else loading">{{ user.name }}</div>
<ng-template #loading>Loading...</ng-template>

<div *ngIf="cond; then thenBlock; else elseBlock"></div>
```

### *ngFor

```html
<li *ngFor="let item of items; let i = index; let first = first; let last = last;
            let even = even; let odd = odd; trackBy: trackById"
    [class.first]="first">
  {{ i }}: {{ item.name }}
</li>
```

Exported values: `index`, `count`, `first`, `last`, `even`, `odd`.

```ts
trackById(index: number, item: Item): number { return item.id; }
```

### ngSwitch

```html
<ng-container [ngSwitch]="role">
  <p *ngSwitchCase="'admin'">Admin</p>
  <p *ngSwitchCase="'user'">User</p>
  <p *ngSwitchDefault>Guest</p>
</ng-container>
```

### One structural directive per element

An element cannot carry two `*` directives (`*ngIf` and `*ngFor` together). Wrap with `<ng-container>`:

```html
<ng-container *ngIf="items.length">
  <li *ngFor="let i of items">{{ i }}</li>
</ng-container>
```

With built-in control flow the problem does not exist; you simply nest blocks.

### Migrating

Angular ships an automated migration. Run it with the CLI (name recalled from the Angular docs):

```bash
ng generate @angular/core:control-flow
```

Mapping:

| Legacy | New |
|---|---|
| `*ngIf="x"` | `@if (x) { }` |
| `*ngIf="x; else e"` | `@if (x) { } @else { }` |
| `*ngIf="x as y"` | `@if (x; as y) { }` |
| `*ngFor="let i of list; trackBy: f"` | `@for (i of list; track i.id) { }` |
| `let i = index` | `let i = $index` |
| `ngSwitch / ngSwitchCase / ngSwitchDefault` | `@switch / @case / @default` |

---

## 15. ng-template, ng-container and ngTemplateOutlet

### ng-template

`<ng-template>` defines a block of markup that is **not rendered by itself**. It becomes a `TemplateRef` that something else (a directive, `ngTemplateOutlet`, code) instantiates.

```html
<ng-template #greeting>
  <p>Hello from a template</p>
</ng-template>
```

Nothing appears until it is used. It was the engine behind `*ngIf` else branches; with `@if` you rarely need it for conditionals, but it remains key for reusable fragments and component APIs.

### ng-container

`<ng-container>` is a **grouping element that creates no DOM node**. Use it to apply a directive or control flow without adding a wrapper element, or to host structural directives.

```html
<ng-container *ngIf="user">
  <h2>{{ user.name }}</h2>
  <p>{{ user.email }}</p>
</ng-container>

<select>
  <ng-container *ngFor="let g of groups">
    <optgroup [label]="g.name">...</optgroup>
  </ng-container>
</select>
```

With `@if`/`@for` you generally do not need `<ng-container>` for these cases, but it is still used with `ngTemplateOutlet`, `ngProjectAs` and `ngComponentOutlet`.

### ng-content

Projects content from the parent (see the components note). It is a compile-time placeholder, not an element.

### ngTemplateOutlet

Renders a template at a given location. Import `NgTemplateOutlet` from `@angular/common`.

```ts
import { NgTemplateOutlet } from '@angular/common';

@Component({
  selector: 'app-demo',
  imports: [NgTemplateOutlet],
  template: `
    <ng-template #badge let-label let-count="count">
      <span class="badge">{{ label }}: {{ count }}</span>
    </ng-template>

    <ng-container *ngTemplateOutlet="badge; context: { $implicit: 'Inbox', count: 5 }" />
    <ng-container *ngTemplateOutlet="badge; context: { $implicit: 'Sent', count: 12 }" />
  `,
})
export class Demo {}
```

The **context** object supplies variables to the template:

- `$implicit` is the default value, bound with `let-name` (no value).
- Other keys are bound with `let-name="key"`.

### Reusable list with a customisable row

A component that accepts an item template from the parent (this is the common "template as an input" pattern):

```ts
@Component({
  selector: 'app-list',
  imports: [NgTemplateOutlet],
  template: `
    <ul>
      @for (item of items(); track $index) {
        <li>
          <ng-container
            [ngTemplateOutlet]="rowTemplate() ?? defaultRow"
            [ngTemplateOutletContext]="{ $implicit: item, index: $index }" />
        </li>
      }
    </ul>
    <ng-template #defaultRow let-item>{{ item }}</ng-template>
  `,
})
export class List<T> {
  readonly items = input.required<T[]>();
  readonly rowTemplate = input<TemplateRef<{ $implicit: T; index: number }>>();
}
```

```html
<app-list [items]="users()" [rowTemplate]="userRow" />

<ng-template #userRow let-user let-i="index">
  <strong>{{ i + 1 }}.</strong> {{ user.name }}
</ng-template>
```

Another common approach is content projection with `contentChild(TemplateRef)`.

### ngComponentOutlet (dynamic component)

```html
<ng-container *ngComponentOutlet="currentComponent(); inputs: { id: 5 }" />
```

(`inputs` on `ngComponentOutlet` was added in Angular 16.2; recalled.)

### Comparison

| Element | Renders DOM node | Purpose |
|---|---|---|
| `<ng-template>` | No (not rendered by itself) | Declares a template (TemplateRef) |
| `<ng-container>` | No | Invisible grouping/host for directives |
| `<ng-content>` | No | Content projection slot |
| `ngTemplateOutlet` | Renders the template content | Instantiate a TemplateRef here |

---

## 16. Pipes in Templates and the async Pipe

A **pipe** transforms a value for display, using the `|` operator in a template. Pipes do not change the source data.

```html
{{ birthday | date }}
{{ price | currency }}
{{ name | uppercase }}
<p>{{ value | pipeName : arg1 : arg2 }}</p>
```

- Arguments follow the pipe name, each prefixed with a colon.
- Pipes **chain** left to right: `{{ birthday | date : 'fullDate' | uppercase }}`.
- Parenthesise when combined with a ternary: `{{ (a ? b : c) | pipe }}`.
- Standalone: import the pipe class in the component's `imports` (`DatePipe`, `CurrencyPipe`, `AsyncPipe`, ...), or `CommonModule` in legacy code. A pipe not imported gives `No pipe found with name 'date'`.

```ts
import { DatePipe, CurrencyPipe } from '@angular/common';

@Component({
  selector: 'app-order',
  imports: [DatePipe, CurrencyPipe],
  template: `<p>{{ order.total | currency : 'EUR' }} on {{ order.date | date : 'mediumDate' }}</p>`,
})
export class Order { order = { total: 12.5, date: new Date() }; }
```

### The async pipe

`AsyncPipe` subscribes to an Observable or Promise, returns its latest value, triggers change detection when a new value arrives, and **unsubscribes automatically** when the component is destroyed.

```ts
import { AsyncPipe } from '@angular/common';

@Component({
  selector: 'app-users',
  imports: [AsyncPipe],
  template: `
    @if (users$ | async; as users) {
      @for (u of users; track u.id) { <li>{{ u.name }}</li> }
    } @else {
      <p>Loading...</p>
    }
  `,
})
export class Users {
  private readonly http = inject(HttpClient);
  protected readonly users$ = this.http.get<User[]>('/api/users');
}
```

Points to know:

- Each `| async` creates its **own subscription**. Two `async` pipes on a cold HTTP Observable means two HTTP requests. Use `@let` (`@let users = users$ | async;`) or `@if (users$ | async; as users)`, or `shareReplay`, or convert to a signal.
- The value is `null` until the first emission (for the type `T | null`).
- It marks the component for check, so it works with OnPush and zoneless.
- Do not create the Observable inside the template (`getUsers() | async` calls the method every check and re-subscribes each time). Assign it once to a field.

Modern alternative with signals:

```ts
protected readonly users = toSignal(this.http.get<User[]>('/api/users'), { initialValue: [] });
```

```html
@for (u of users(); track u.id) { <li>{{ u.name }}</li> }
```

or `httpResource` (introduced in v19.2 as experimental; status in later versions not verified here).

---

## 17. Built-in Pipes in Detail

All are imported from `@angular/common`.

### Reference table

| Pipe | Purpose | Class to import |
|---|---|---|
| `date` | Format dates | `DatePipe` |
| `currency` | Format money | `CurrencyPipe` |
| `number` (decimal) | Format numbers | `DecimalPipe` |
| `percent` | Format a ratio as percent | `PercentPipe` |
| `uppercase`, `lowercase`, `titlecase` | Case change | `UpperCasePipe`, `LowerCasePipe`, `TitleCasePipe` |
| `json` | `JSON.stringify` (debugging) | `JsonPipe` |
| `slice` | Subset of array or string | `SlicePipe` |
| `keyvalue` | Object/Map to array of `{key, value}` | `KeyValuePipe` |
| `i18nSelect` | Choose text by a string key | `I18nSelectPipe` |
| `i18nPlural` | Choose text by plural category | `I18nPluralPipe` |
| `async` | Subscribe to Observable/Promise | `AsyncPipe` |

### date

Signature: `date : format : timezone : locale`

```html
{{ d | date }}                        <!-- Dec 15, 2026 (default 'mediumDate') -->
{{ d | date : 'short' }}              <!-- 12/15/26, 3:30 PM -->
{{ d | date : 'shortDate' }}          <!-- 12/15/26 -->
{{ d | date : 'mediumDate' }}         <!-- Dec 15, 2026 -->
{{ d | date : 'longDate' }}           <!-- December 15, 2026 -->
{{ d | date : 'fullDate' }}           <!-- Tuesday, December 15, 2026 -->
{{ d | date : 'shortTime' }}          <!-- 3:30 PM -->
{{ d | date : 'yyyy-MM-dd' }}         <!-- 2026-12-15 -->
{{ d | date : 'dd/MM/yyyy HH:mm:ss' }}
{{ d | date : 'EEEE, MMMM d' }}       <!-- Tuesday, December 15 -->
{{ d | date : 'h:mm a' }}             <!-- 3:30 PM -->
{{ d | date : 'HH:mm' : 'UTC' }}      <!-- time zone: 'UTC', '+0530', 'GMT+1' -->
{{ d | date : 'long' : '' : 'fr' }}   <!-- locale (the locale data must be registered) -->
```

Input can be a `Date`, a number (ms since epoch) or an ISO string. Format tokens: `y` year, `M` month (`MM`, `MMM`, `MMMM`), `d` day, `E` weekday (`EEE`, `EEEE`), `H` hour 0-23, `h` hour 1-12, `m` minutes, `s` seconds, `a` AM/PM, `Z` offset.

Non-English locales require registering locale data (`registerLocaleData(localeFr)` and providing `LOCALE_ID`).

### currency

Signature: `currency : currencyCode : display : digitsInfo : locale`

```html
{{ 1234.5 | currency }}                       <!-- $1,234.50 -->
{{ 1234.5 | currency : 'EUR' }}               <!-- €1,234.50 (display defaults to 'symbol') -->
{{ 1234.5 | currency : 'EUR' : 'symbol' }}    <!-- €1,234.50 -->
{{ 1234.5 | currency : 'USD' : 'code' }}      <!-- USD1,234.50 (exact spacing depends on locale) -->
{{ 1234.5 | currency : 'USD' : 'symbol-narrow' }}
{{ 1234.5 | currency : 'USD' : 'symbol' : '1.0-0' }}   <!-- $1,235 -->
{{ 0.5 | currency : 'JPY' }}
```

`display` options: `'code'`, `'symbol'` (default), `'symbol-narrow'`, a custom string, or a boolean (legacy). Default currency code is `USD` unless `DEFAULT_CURRENCY_CODE` is provided.

### number (decimal)

Signature: `number : digitsInfo : locale`, where `digitsInfo` is `{minIntegerDigits}.{minFractionDigits}-{maxFractionDigits}`.

```html
{{ 3.14159 | number }}               <!-- 3.142 (default 1.0-3) -->
{{ 3.14159 | number : '1.2-2' }}     <!-- 3.14 -->
{{ 5 | number : '2.0-0' }}           <!-- 05 -->
{{ 1234567.891 | number : '1.0-0' }} <!-- 1,234,568 -->
{{ 1234.5 | number : '1.2-2' : 'de' }}   <!-- 1.234,50 (needs de locale registered) -->
```

### percent

```html
{{ 0.256 | percent }}              <!-- 26% -->
{{ 0.256 | percent : '1.1-1' }}    <!-- 25.6% -->
{{ 1.5 | percent }}                <!-- 150% -->
```

Input is a **ratio** (0.25 is 25%).

### Case pipes

```html
{{ 'hello world' | uppercase }}     <!-- HELLO WORLD -->
{{ 'HELLO' | lowercase }}           <!-- hello -->
{{ 'hello wORLD' | titlecase }}     <!-- Hello World -->
```

### json

```html
<pre>{{ user | json }}</pre>
```

Impure by design (re-evaluates every check), meant for debugging.

### slice

`slice : start : end` works on arrays and strings, like `Array.prototype.slice`:

```html
{{ 'Angular' | slice : 0 : 3 }}      <!-- Ang -->
@for (x of items | slice : 0 : 5; track x.id) { ... }   <!-- first five -->
{{ 'Angular' | slice : -3 }}         <!-- lar -->
```

### keyvalue

Turns an object or `Map` into an array of `{ key, value }`, sorted by key by default (ascending). Pass a comparator to change the order.

```html
@for (kv of obj | keyvalue; track kv.key) {
  {{ kv.key }} = {{ kv.value }}
}

@for (kv of obj | keyvalue : byValue; track kv.key) { ... }
```

```ts
byValue = (a: KeyValue<string, number>, b: KeyValue<string, number>) => a.value - b.value;
// to keep insertion order of a Map: a comparator that returns 0
```

### i18nSelect

Chooses text from a map by a string key.

```html
<span>{{ gender() | i18nSelect : genderMap }}</span>
```

```ts
genderMap = { male: 'He', female: 'She', other: 'They' };
```

If the key is missing it uses the `other` entry.

### i18nPlural

Chooses text by plural category (`=0`, `=1`, `one`, `few`, `other`...); `#` is replaced with the number.

```html
{{ messages().length | i18nPlural : msgMap }}
```

```ts
msgMap: Record<string, string> = {
  '=0': 'No messages.',
  '=1': 'One message.',
  other: '# messages.',
};
```

### Pipes and the async pipe combined

```html
{{ (price$ | async) | currency }}
@let p = price$ | async;
{{ p | currency }}
```

`currency` accepts `null`, returning `null`, so combining with `async` is safe.

---

## 18. Pure vs Impure Pipes

By default a pipe is **pure**: Angular re-runs `transform` only when its **input value or arguments change by identity** (primitive value change or a new object/array reference). This makes pipes cheap, because with the same input it reuses the previous result.

An **impure** pipe (`pure: false`) runs on **every change detection cycle**, so it picks up in-place mutations but can be expensive.

```ts
@Pipe({ name: 'filterDone', pure: false })
export class FilterDonePipe implements PipeTransform {
  transform(todos: Todo[]): Todo[] {
    return todos.filter((t) => t.done);       // re-run every cycle
  }
}
```

| | Pure (default) | Impure (`pure: false`) |
|---|---|---|
| Runs when | Input or argument identity changes | Every change detection |
| Sees in-place mutation (`array.push`) | No | Yes |
| Cost | Low | Potentially high |
| Examples | `date`, `currency`, `uppercase`, `slice` | `async`, `json`, `keyvalue` (keyvalue keeps internal differs) |
| State inside | Should be stateless | May keep state |

The pitfall:

```ts
this.items.push(newItem);        // same array reference
```

A pure pipe like `slice` or a custom `filter` pipe does **not** re-run, so the view does not update. Fix by creating a new array (`this.items = [...this.items, newItem]`, or `items.update(l => [...l, x])` with signals), which is also what OnPush and signals expect.

This is why Angular has no built-in `filter` or `orderBy` pipe: they would have to be impure to work with mutation, which hurts performance. Compute the derived list in the class with `computed()` instead.

```ts
protected readonly visible = computed(() =>
  this.todos().filter((t) => t.title.includes(this.query())),
);
```

---

## 19. Writing Custom Pipes

A pipe is a class with the `@Pipe` decorator that implements `PipeTransform`. Generate with `ng generate pipe truncate`.

```ts
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({ name: 'truncate' })
export class TruncatePipe implements PipeTransform {
  transform(value: string | null | undefined, limit = 20, ellipsis = '...'): string {
    if (!value) return '';
    return value.length > limit ? value.slice(0, limit).trimEnd() + ellipsis : value;
  }
}
```

Use it:

```ts
@Component({
  selector: 'app-post',
  imports: [TruncatePipe],
  template: `<p>{{ post.body | truncate : 50 }}</p>
             <p>{{ post.body | truncate : 50 : '…' }}</p>`,
})
export class Post { post = { body: 'A very long article body that goes on and on...' }; }
```

Notes:

- `@Pipe({ name })` defines the name used in templates; it must be a valid identifier.
- Standalone by default (v19+); add it to `imports` of each consumer. In older code it was declared in an NgModule.
- `transform(value, ...args)`: the first parameter is the piped value, the rest are the colon arguments.
- Make the return type explicit, and accept `null | undefined` so it composes with `async`.
- Pipes can inject services:

```ts
@Pipe({ name: 'timeAgo' })
export class TimeAgoPipe implements PipeTransform {
  transform(value: Date | string | number): string {
    const diff = Date.now() - new Date(value).getTime();
    const mins = Math.floor(diff / 60000);
    if (mins < 1) return 'just now';
    if (mins < 60) return `${mins} min ago`;
    const hrs = Math.floor(mins / 60);
    if (hrs < 24) return `${hrs} h ago`;
    return `${Math.floor(hrs / 24)} d ago`;
  }
}
```

(This pure pipe will not update as time passes because its input does not change. For a ticking display either make it impure with care, or feed it a signal that updates on a timer.)

### A pipe with DI

```ts
@Pipe({ name: 'translate' })
export class TranslatePipe implements PipeTransform {
  private readonly i18n = inject(I18nService);
  transform(key: string): string { return this.i18n.t(key); }
}
```

### A generic pipe and a safe HTML pipe

```ts
@Pipe({ name: 'sortBy' })
export class SortByPipe implements PipeTransform {
  transform<T>(items: readonly T[] | null, key: keyof T, dir: 'asc' | 'desc' = 'asc'): T[] {
    if (!items) return [];
    const factor = dir === 'asc' ? 1 : -1;
    return [...items].sort((a, b) => (a[key] > b[key] ? 1 : a[key] < b[key] ? -1 : 0) * factor);
  }
}
```

```html
@for (u of users() | sortBy : 'name'; track u.id) { <li>{{ u.name }}</li> }
```

Prefer a pipe when the transformation is **display-only and reusable**; prefer `computed()` in the class when you derive data that depends on several signals or when filtering/sorting large lists.

### Testing a pipe

```ts
describe('TruncatePipe', () => {
  const pipe = new TruncatePipe();

  it('truncates long text', () => {
    expect(pipe.transform('abcdefghij', 5)).toBe('abcde...');
  });

  it('keeps short text', () => {
    expect(pipe.transform('abc', 5)).toBe('abc');
  });
});
```

Pure pipes are plain classes, so tests do not need TestBed unless they use `inject()`.

---

## 20. Common Mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Forgetting to call a signal in a template (`{{ count }}`) | Shows the function source or `[Signal: 5]` | `{{ count() }}` |
| Missing `track` in `@for` | Compile error | Add `track item.id` |
| `track $index` on reorderable lists | Inputs lose state, DOM reused for wrong item | Track by a stable id |
| Using `*ngIf` without importing `NgIf` | `Can't bind to 'ngIf'` | Import it or use `@if` |
| Missing `FormsModule` for `[(ngModel)]` | `Can't bind to 'ngModel'` | Import `FormsModule` |
| Binding a property that does not exist | `Can't bind to 'x' since it isn't a known property of 'y'` | Fix the name, use `[attr.x]`, or add to `imports` |
| `[colspan]` instead of `[attr.colspan]` | Unknown property error | Use `attr.` |
| Calling heavy methods in the template | Slow UI | `computed()` or pure pipe |
| Mutating arrays and expecting pure pipes/OnPush to update | Stale view | Create new arrays/objects |
| Two `| async` on the same cold Observable | Duplicate HTTP calls | `@let`, `@if (x$ \| async; as x)`, `shareReplay`, or `toSignal` |
| Ternary with pipe without parentheses | Pipe applies to one branch only | `(cond ? a : b) \| pipe` |
| Writing literal `@` or `}` in text | Parse error | Use `&#64;` / `&#125;` |
| Using `@let` before declaration or reassigning it | Compile error | Declare first; it is read-only |
| `@defer` content also imported/used eagerly | No chunk split | Use the component only inside the block |
| `@defer (on viewport)` without a single-root placeholder | Never triggers or errors | Add `@placeholder` with one root element, or `on viewport(ref)` |
| Putting `@if` condition `0` expecting true | 0 is falsy | Compare explicitly |
| Modifying state inside a template expression | NG0100 | Do it in event handlers |
| `$event.target.value` under strict templates | `Object is possibly null` / no property `value` | Use a template ref (`#box`), `$any`, or cast in the handler |

---

## Quick Cheat Sheet

```html
{{ expr }}                         <!-- interpolation -->
<img [src]="url" [alt]="text" />   <!-- property binding -->
<td [attr.colspan]="n">            <!-- attribute -->
<div [class.on]="flag()" [class]="{a: x, b: y}" [style.width.px]="w()">
<button (click)="go($event)" (keydown.enter)="go()" (window:resize)="r()">
<input [(ngModel)]="name" />       <!-- needs FormsModule; works with signals -->
<app-x [(value)]="state" />        <!-- model() in child -->
<input #box />  {{ box.value }}    <!-- reference variable -->
@let total = price() * qty();

@if (a()) { } @else if (b()) { } @else { }
@if (user(); as u) { {{ u.name }} }
@for (x of list(); track x.id; let i = $index) { } @empty { }
@switch (s()) { @case ('a') { } @default { } }
@defer (on viewport; prefetch on idle) { } @placeholder { } @loading (after 100ms; minimum 500ms) { } @error { }
<ng-template #t let-item let-i="index"> </ng-template>
<ng-container *ngTemplateOutlet="t; context: { $implicit: x, index: 0 }" />
{{ v | date : 'yyyy-MM-dd' | uppercase }}   {{ obs$ | async }}
```

| Topic | Remember |
|---|---|
| Expressions | No assignments (except in handlers), no globals, no `new`; keep them cheap |
| `@for` | `track` is mandatory; `$index $count $first $last $even $odd`; `@empty` |
| `@switch` | Strict equality, no fall-through |
| `@defer` triggers | idle (default), viewport, interaction, hover, immediate, timer, `when`; `prefetch` and `hydrate` variants |
| `@let` | Read-only, template-local, great with `async` |
| Pure pipe | Re-runs only on new input identity; never mutate in place |
| `async` | Auto-subscribes/unsubscribes; one subscription per use |
| Legacy | `*ngIf`, `*ngFor`, `[ngSwitch]` deprecated since v20, still work with imports |
| Type narrowing | `@if (x(); as v)` instead of `!` |

---

## Practice Questions

1. What is the difference between interpolation `{{ }}`, property binding `[x]` and attribute binding `[attr.x]`?

<details><summary>Answer</summary>

Interpolation renders an expression as text (and in attributes is shorthand for property binding with string concatenation). Property binding sets a DOM property or a component input to the expression's value. Attribute binding sets an HTML attribute with `setAttribute`, used where no DOM property exists (`aria-*`, `colspan`, `data-*`, SVG attributes); a `null` or `undefined` value removes the attribute.

</details>

2. Why is `track` mandatory in `@for`, and what are good and bad track expressions?

<details><summary>Answer</summary>

`track` tells Angular how to identify items so it can reuse existing DOM nodes and component instances when the list changes. Good: a stable unique id (`track item.id`). Acceptable: `track $index` for static lists or `track item` for primitives. Bad: expressions that change on every evaluation (new objects, random values) or duplicate keys, which cause the whole list to be re-created or poor reuse. Making it required avoids the silent performance cost of the old default of `*ngFor` tracking by identity.

</details>

3. Show how `[(ngModel)]` and `[(value)]` desugar, and what you must import or define for each.

<details><summary>Answer</summary>

`[(ngModel)]="name"` is `[ngModel]="name" (ngModelChange)="name = $event"` and requires `FormsModule` in `imports`. `[(value)]="x"` on a custom component is `[value]="x" (valueChange)="x = $event"`; the child must expose an input `value` and an output `valueChange`, which `value = model(0)` creates in one declaration (legacy: `@Input() value` plus `@Output() valueChange = new EventEmitter()`).

</details>

4. How do you handle Enter and Ctrl+S key presses without checking `$event.key`?

<details><summary>Answer</summary>

Use Angular's key event filtering: `(keydown.enter)="submit()"` and `(keydown.control.s)="save($event)"`. Modifier names (`control`, `shift`, `alt`, `meta`) are joined with dots before the lowercase key name. Call `$event.preventDefault()` if you need to stop the browser's default Ctrl+S behaviour.

</details>

5. What does `@let` do and what are its limits?

<details><summary>Answer</summary>

`@let name = expression;` declares a read-only template variable that Angular keeps updated as dependencies change. It is useful to avoid repeating expressions or multiple `| async` subscriptions. It cannot be reassigned, must be declared before use, is scoped to the current view and its children (not parents), and needs the terminating semicolon.

</details>

6. Describe the `@defer` sub-blocks and give a deferred block that loads when scrolled into view and prefetches on idle.

<details><summary>Answer</summary>

Sub-blocks: `@placeholder` (shown before the trigger, eagerly loaded, optional `minimum`), `@loading` (shown while fetching, options `after` and `minimum`), `@error` (shown if loading fails). Example:

```html
@defer (on viewport; prefetch on idle) {
  <app-comments />
} @placeholder { <div class="skeleton"></div> }
@loading (after 100ms; minimum 500ms) { <app-spinner /> }
@error { <p>Failed.</p> }
```

The placeholder must have a single root element for viewport triggers (or reference an element with `on viewport(ref)`). Components in the block must be standalone and not used eagerly elsewhere, or they will not be split into a separate chunk.

</details>

7. How does `@switch` differ from `*ngSwitch` and from a JavaScript `switch`?

<details><summary>Answer</summary>

`@switch` is built into the template: no imports, uses strict equality (`===`) against each `@case`, renders only the matching block with no fall-through (no `break` needed), and `@default` handles the rest. `*ngSwitch` required `NgSwitch`/`NgSwitchCase`/`NgSwitchDefault` imports and directive syntax on elements. Unlike a JavaScript `switch`, there is no fall-through.

</details>

8. When does a pure pipe re-run and why can `array.push` leave the view stale?

<details><summary>Answer</summary>

A pure pipe re-runs only when its input or an argument changes by value for primitives or by reference for objects/arrays. `push` mutates the array in place so the reference is the same, the pure pipe (and OnPush checks) see no change. Fix by creating a new array (`[...items, x]` or `signal.update`), or compute a derived list with `computed()`. Making the pipe impure (`pure: false`) would work but runs on every change detection.

</details>

9. Why does using `| async` twice on the same HTTP Observable cause two requests, and how do you avoid it?

<details><summary>Answer</summary>

Each `async` pipe subscribes separately, and `HttpClient` Observables are cold, so each subscription triggers a request. Avoid by subscribing once: `@let data = data$ | async;` or `@if (data$ | async; as data) { ... }`, sharing the stream with `shareReplay`, or converting once to a signal with `toSignal` and reading the signal in the template.

</details>

10. Write a custom pure pipe `initials` that returns the initials of a full name, and show how to use it in a standalone component.

<details><summary>Answer</summary>

```ts
import { Component } from '@angular/core';
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({ name: 'initials' })
export class InitialsPipe implements PipeTransform {
  transform(value: string | null | undefined): string {
    if (!value) return '';
    return value.trim().split(/\s+/).map((p) => p[0].toUpperCase()).join('');
  }
}

@Component({
  selector: 'app-avatar',
  imports: [InitialsPipe],
  template: `<span class="avatar">{{ name | initials }}</span>`,
})
export class Avatar {
  name = 'Ada Lovelace';   // renders "AL"
}
```

The pipe is standalone by default and must be listed in the `imports` of each component that uses it. Because it is pure, it only re-runs when `name` changes.

</details>
