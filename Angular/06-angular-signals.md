# Angular Signals

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Signals](#1-why-signals)
2. [Creating and Reading a Signal](#2-creating-and-reading-a-signal)
3. [Writing Signals set update and Immutability](#3-writing-signals-set-update-and-immutability)
4. [Signal Equality](#4-signal-equality)
5. [computed Derived State](#5-computed-derived-state)
6. [effect Side Effects](#6-effect-side-effects)
7. [Effect Cleanup untracked and Injection Context](#7-effect-cleanup-untracked-and-injection-context)
8. [linkedSignal](#8-linkedsignal)
9. [Read-Only Signals and Encapsulation](#9-read-only-signals-and-encapsulation)
10. [Async Data with resource rxResource and httpResource](#10-async-data-with-resource-rxresource-and-httpresource)
11. [RxJS Interop toSignal and toObservable](#11-rxjs-interop-tosignal-and-toobservable)
12. [Signal Inputs model and Queries](#12-signal-inputs-model-and-queries)
13. [Signal-Based State Patterns](#13-signal-based-state-patterns)
14. [Signals Change Detection and Zoneless](#14-signals-change-detection-and-zoneless)
15. [Signal Forms](#15-signal-forms)
16. [Debugging Signals](#16-debugging-signals)
17. [Signals vs RxJS vs React State](#17-signals-vs-rxjs-vs-react-state)
18. [Common Mistakes](#18-common-mistakes)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. Why Signals

Before signals, Angular used **Zone.js** to detect changes. Zone.js patches browser APIs (events, timers, promises) and, after any of them runs, Angular re-checks the component tree. That works, but it is coarse: Angular does not know **what** changed, only that **something might have**, so it walks many components to find out.

A **signal** is a wrapper around a value that tells Angular exactly when the value changes and exactly who reads it.

```
Zone.js model:   something async happened -> check everything (or OnPush subtrees)
Signal model:    count.set(5) -> only the templates/computeds/effects that READ count are notified
```

Benefits:

- **Fine-grained reactivity**: updates are targeted.
- **Zoneless**: Angular can run without Zone.js (stable since v20.2, default for new apps from v21).
- **Synchronous, glitch-free derived state** with `computed`.
- **No subscriptions to manage** for UI state: dependencies are tracked automatically and cleaned up.
- A simple mental model: a signal is a value you read by calling it.

Timeline (so older tutorials make sense): signals appeared in developer preview in v16, `signal`/`computed` stable in v17, signal inputs/queries/model stabilized in v19, `effect`, `linkedSignal`, `toSignal`/`toObservable` stable in v20, and in v22 `resource`, `rxResource`, `httpResource` and Signal Forms carry `@publicApi 22.0` markers in the type definitions I inspected (see sections 10 and 15). Always confirm status against the docs of your installed version.

---

## 2. Creating and Reading a Signal

```ts
import { signal } from '@angular/core';

const count = signal(0);          // WritableSignal<number>
console.log(count());             // 0  -> reading is a function call
```

Rules:

- A signal is **a getter function**: `count()` returns the current value.
- `signal<T>(initial)` infers `T` from the initial value. Provide a type explicitly for unions and nullables: `signal<User | null>(null)`.
- Signals always hold a value (there is no "empty" state; use `undefined` or `null` explicitly).
- In a template, read with the call syntax. Angular tracks the read and re-renders that binding when the signal changes.

```ts
@Component({
  selector: 'app-counter',
  template: `
    <p>Count: {{ count() }}</p>
    <button (click)="inc()">+</button>
  `,
})
export class CounterComponent {
  count = signal(0);
  inc() { this.count.update(c => c + 1); }
}
```

Types you will see:

| Type | Meaning |
|---|---|
| `Signal<T>` | read-only; callable `() => T` |
| `WritableSignal<T>` | `Signal<T>` plus `set`, `update`, `asReadonly` |
| `InputSignal<T>` | read-only signal bound to a component input |
| `ModelSignal<T>` | writable, two-way bound |
| `isSignal(x)` | runtime check |

Signals created with `signal()` can live anywhere (components, services, plain functions, module scope). They are not tied to a component, but effects and template reads are.

---

## 3. Writing Signals set update and Immutability

```ts
const name = signal('Ada');
name.set('Grace');                      // replace the value
name.update(n => n.toUpperCase());      // compute from the previous value
```

Use `set` when the new value does not depend on the old, `update` when it does.

### Objects and arrays: replace, do not mutate

A signal notifies when the new value is **different** (by `Object.is`). Mutating the object in place keeps the same reference, so nothing happens.

```ts
const todos = signal<Todo[]>([]);

// wrong: same array reference, no notification
todos().push({ id: 1, title: 'x', done: false });

// right: new array
todos.update(list => [...list, { id: 1, title: 'x', done: false }]);

// update one item
todos.update(list => list.map(t => (t.id === 1 ? { ...t, done: true } : t)));

// remove
todos.update(list => list.filter(t => t.id !== 1));
```

For nested state use spreads, `structuredClone`, or a helper library such as Immer if updates get deep.

### Reading without tracking

`signal.asReadonly()` returns a read-only view. To read a value without creating a dependency use `untracked` (section 7).

### Writing is synchronous

After `count.set(5)`, `count()` is `5` immediately. DOM updates happen later when change detection runs.

### Writes in computed or templates

Writing signals inside a `computed()` is forbidden (it must be pure), and writing in a template expression is not allowed either. Writes belong in event handlers, effects (where genuinely necessary), and services.

---

## 4. Signal Equality

By default a signal considers a new value "changed" if `!Object.is(previous, next)`. You can customize it:

```ts
const user = signal(
  { id: 1, name: 'Ada' },
  { equal: (a, b) => a.id === b.id }   // same id means no notification
);

user.set({ id: 1, name: 'Ada Lovelace' }); // equal -> ignored, readers not notified
user.set({ id: 2, name: 'Grace' });        // different -> notifies
```

Notes:

- `equal` is available on `signal`, `computed`, `linkedSignal`, `resource`, `toSignal`, `input`/`model`. Use it to prevent needless downstream recomputation when objects are structurally equal.
- A custom `equal` that ignores real differences causes stale UI. Use it deliberately.
- `NaN` is treated equal to `NaN` by `Object.is`, and `0` differs from `-0`.
- Computed signals use equality too: a computed that recomputes to an equal value does not notify its consumers, which stops propagation early ("glitch-free" and efficient).

```ts
const a = signal(2);
const isEven = computed(() => a() % 2 === 0);
// a: 2 -> 4 : isEven recomputes to true again, so effects reading isEven do not re-run
```

---

## 5. computed Derived State

`computed` creates a **read-only** signal whose value is derived from other signals.

```ts
import { signal, computed } from '@angular/core';

const price = signal(100);
const qty = signal(2);
const total = computed(() => price() * qty());

console.log(total());   // 200
qty.set(3);
console.log(total());   // 300
```

Three properties define it:

1. **Lazy**: the function does not run until someone reads `total()`. If nobody reads it, it never computes.
2. **Memoized**: the result is cached. Reading `total()` twice without a dependency change does not recompute.
3. **Dynamic dependency tracking**: dependencies are whatever signals were read during the last run. Conditional reads change the dependency set on each run.

```ts
const useMetric = signal(true);
const km = signal(10);
const miles = signal(6);
const distance = computed(() => (useMetric() ? km() : miles()));
// when useMetric() is true, changing `miles` does NOT recompute distance
```

Rules:

- The function must be **pure**: no signal writes, no HTTP calls, no DOM changes.
- It may call other computeds.
- Computed signals are not writable: `total.set(1)` is a type error.
- Exceptions thrown inside are cached and rethrown on reads until a dependency changes.
- A cycle (computed that reads itself indirectly) throws.

### A realistic example

```ts
@Component({
  selector: 'app-cart',
  template: `
    <input [value]="filter()" (input)="filter.set($any($event.target).value)" />
    <ul>
      @for (i of visible(); track i.id) { <li>{{ i.name }} x{{ i.qty }}</li> }
    </ul>
    <p>Total: {{ total() | currency }}</p>
  `,
})
export class CartComponent {
  items = signal<Item[]>([]);
  filter = signal('');

  visible = computed(() => {
    const f = this.filter().toLowerCase();
    return this.items().filter(i => i.name.toLowerCase().includes(f));
  });
  total = computed(() => this.visible().reduce((s, i) => s + i.qty * i.price, 0));
}
```

Prefer `computed` over `effect` for anything that is "state derived from other state". Prefer it over template function calls and getters, which run every change detection.

---

## 6. effect Side Effects

An **effect** runs a function once now (asynchronously, during change detection) and again whenever any signal it read changes.

```ts
import { effect, signal } from '@angular/core';

@Component({ /* ... */ })
export class ThemeComponent {
  theme = signal<'light' | 'dark'>('light');

  constructor() {
    effect(() => {
      document.documentElement.dataset['theme'] = this.theme();   // touches the outside world
    });
  }
}
```

### What effects are for

- Synchronizing with things Angular does not manage: `localStorage`, analytics, logging, canvas, third-party widgets, `document.title`.
- Calling imperative APIs when state changes.

### What effects are NOT for

- Deriving state: use `computed` or `linkedSignal`.
- Copying one signal into another (`effect(() => b.set(a()))`): use `computed`/`linkedSignal`.
- Triggering HTTP calls from state changes: use `resource`/`rxResource`/`httpResource` or RxJS.
- Business logic that must run on specific user actions: put it in the event handler.

The official guidance is to use effects sparingly, as a last resort.

### Timing

- An effect created in a component runs during change detection, **before that component's template is checked**, so it can update state that the template then shows. Effects created in root services run as a microtask-scheduled job before the component tree check ("root effects"). This ordering was reworked in Angular 19; before then, effects were queued more loosely and had `allowSignalWrites` restrictions.
- Effects run **at least once** and may be coalesced: if a signal changes three times before the next run, the effect runs once with the latest value.
- Effects do not run during server-side rendering for DOM-oriented hooks (`afterRenderEffect` is browser-only), but a normal `effect()` does run on the server.

### Dynamic dependencies

Like computeds, an effect re-tracks dependencies on each run.

```ts
effect(() => {
  if (this.enabled()) {
    console.log(this.value());   // value is a dependency only when enabled() is true
  }
});
```

### Writing signals inside effects

In Angular 17 and 18, writing a signal inside an effect threw unless you passed `{ allowSignalWrites: true }`. **Since Angular 19 writes are allowed by default** and the option is deprecated (the typings mark it "no longer required, signal writes are allowed by default"). Allowed does not mean wise: a write from an effect usually signals a design that should be `computed` or `linkedSignal`, and a write to a signal that the same effect reads creates an infinite loop.

### Phase-aware effects

`afterRenderEffect(() => {...})` (and `afterNextRender`) run after Angular has updated the DOM, and only in the browser. Use them for measuring or touching DOM. They accept phases (`earlyRead`, `write`, `mixedReadWrite`, `read`) to avoid layout thrashing. `afterRenderEffect` became stable in v20.

---

## 7. Effect Cleanup untracked and Injection Context

### Cleanup function

The effect callback receives `onCleanup`, called before the next run and when the effect is destroyed.

```ts
effect(onCleanup => {
  const id = this.userId();
  const timer = setInterval(() => this.poll(id), 5000);
  onCleanup(() => clearInterval(timer));
});
```

Another typical use is cancelling a request or unsubscribing from an event.

### untracked

`untracked(() => ...)` runs code that reads signals **without** registering them as dependencies.

```ts
import { untracked } from '@angular/core';

effect(() => {
  const q = this.query();                       // dependency
  untracked(() => this.analytics.track(q, this.userId())); // userId is NOT a dependency
});
```

It also works inside `computed`, and it is how you break a feedback loop:

```ts
effect(() => {
  const next = this.input();
  untracked(() => this.local.update(prev => prev + next));
});
```

### Injection context

`effect()` calls `inject(DestroyRef)` internally, so it must be called in an **injection context**: a constructor, a field initializer, a function called from those, or inside `runInInjectionContext`.

```ts
export class A {
  // ok: field initializer
  private e = effect(() => console.log(this.x()));

  constructor() {
    effect(() => console.log(this.x()));    // ok
  }

  later() {
    effect(() => {});                       // error NG0203: outside injection context
  }
}
```

Fix outside an injection context by passing an injector:

```ts
private injector = inject(Injector);
later() {
  effect(() => console.log(this.x()), { injector: this.injector });
}
```

### Lifetime

- By default an effect is destroyed automatically with its owner (component, directive, or injector it was created in).
- `effect()` returns an `EffectRef` with `destroy()` to stop it early.
- `manualCleanup: true` detaches the effect from the owner's `DestroyRef`. You must then call `destroy()` yourself and, outside injection contexts, still supply an `injector`. Use it for long-lived effects in root services created lazily.

```ts
const ref = effect(() => console.log(this.x()), { manualCleanup: true, injector: this.injector });
// ...
ref.destroy();
```

- `debugName` option names the effect for Angular DevTools.

---

## 8. linkedSignal

`linkedSignal` is a **writable** signal whose value is derived from other signals but can also be overwritten; when its source changes, it resets to the derived value. It solves "local editable state that depends on an input".

```ts
import { linkedSignal, signal } from '@angular/core';

const options = signal(['Apple', 'Banana', 'Cherry']);
const selected = linkedSignal(() => options()[0]);   // follows options

selected.set('Banana');       // user choice
options.set(['Kiwi', 'Lime']); // source changed -> selected resets to 'Kiwi'
```

### The full form with `source` and `computation`

When you need the previous value (to keep a still-valid selection), use the options form:

```ts
const selected = linkedSignal<string[], string>({
  source: options,
  computation: (newOptions, previous) => {
    // keep the old choice if it still exists
    return previous && newOptions.includes(previous.value)
      ? previous.value
      : newOptions[0];
  },
});
```

`previous` is `{ source, value } | undefined` (undefined on first run).

### Common uses

| Situation | Why linkedSignal |
|---|---|
| Form field that starts from an input but is editable | `draft = linkedSignal(() => this.initial())` |
| Selected item that resets when a list changes | as above |
| Page index that resets when a filter changes | `page = linkedSignal({ source: this.filter, computation: () => 1 })` |
| Counter that resets on parent change | |

```ts
@Component({
  selector: 'app-name-editor',
  template: `
    <input [value]="draft()" (input)="draft.set($any($event.target).value)" />
    <button (click)="saved.emit(draft())">Save</button>
  `,
})
export class NameEditorComponent {
  name = input.required<string>();
  draft = linkedSignal(() => this.name());   // resets when the parent changes name
  saved = output<string>();
}
```

Compared with the old approach (`effect` copying input to a signal) it has no extra pass and no glitch where the template briefly shows stale data. It is stable since Angular 20 (introduced in 19 as developer preview). It accepts an `equal` option like other signals.

---

## 9. Read-Only Signals and Encapsulation

A common pattern: a service owns a writable signal and exposes a read-only view so consumers cannot write.

```ts
@Injectable({ providedIn: 'root' })
export class ThemeService {
  private readonly _theme = signal<'light' | 'dark'>('light');
  readonly theme = this._theme.asReadonly();      // Signal<'light' | 'dark'>

  toggle() { this._theme.update(t => (t === 'light' ? 'dark' : 'light')); }
}
```

`asReadonly()` returns a view backed by the same signal, so changes are reflected, but the type has no `set`/`update`. `computed()` results are inherently read-only. Input signals are read-only to the component.

---

## 10. Async Data with resource rxResource and httpResource

Signals are synchronous. **Resources** bridge signals to async operations: when the signals read by `params` change, the loader is re-run, in-flight work is cancelled, and the result is exposed as signals.

Status note: in the Angular 22 typings I inspected, `resource`, `rxResource` and `httpResource` are marked `@publicApi 22.0`. In versions 19 to 21 they were **experimental** (and the `params` option was named `request` in v19). Check the docs for the version you use.

### resource

```ts
import { resource, signal } from '@angular/core';

@Component({
  selector: 'app-user',
  template: `
    @if (user.isLoading()) { <p>Loading...</p> }
    @else if (user.error()) { <p>Failed: {{ user.error() }}</p> <button (click)="user.reload()">Retry</button> }
    @else if (user.hasValue()) { <h2>{{ user.value().name }}</h2> }
  `,
})
export class UserComponent {
  id = input.required<number>();

  user = resource({
    params: () => this.id(),                       // reactive: re-runs when id changes
    loader: async ({ params: id, abortSignal }) => {
      const res = await fetch(`/api/users/${id}`, { signal: abortSignal });
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      return (await res.json()) as User;
    },
  });
}
```

Options:

| Option | Purpose |
|---|---|
| `params` | function returning the request value; its signal reads are tracked. If it returns `undefined` the resource goes to `idle` and the loader does not run |
| `loader` | `({ params, abortSignal, previous }) => Promise<T>`, runs when `params` changes |
| `stream` | alternative to `loader` for multiple values over time (returns a promise of a signal of results) |
| `defaultValue` | value used before data arrives (also changes type to `T` instead of `T \| undefined`) |
| `equal` | custom equality for the value |
| `injector` | for use outside an injection context |

Returned `ResourceRef<T>`:

| Member | Meaning |
|---|---|
| `value()` | latest value (or `defaultValue`/`undefined`) |
| `status()` | one of the statuses below |
| `isLoading()` | true while `loading` or `reloading` |
| `error()` | the error, if any |
| `hasValue()` | type guard, true if a value is available |
| `reload()` | re-run the loader with the same params |
| `set()` / `update()` | overwrite locally (status becomes `local`) |
| `asReadonly()` | read-only view |
| `destroy()` | stop it |

### Status values

| Status | Meaning |
|---|---|
| `idle` | no params (undefined), nothing loaded, loader not run |
| `loading` | loader running for a new params value |
| `reloading` | loader re-running via `reload()`, previous value still available |
| `resolved` | loader completed, value set |
| `error` | loader failed, `error()` holds the error |
| `local` | value was set locally via `set`/`update` |

Reading `value()` while the status is `error` throws in some versions; guard with `hasValue()` or check `status()` first.

### Cancellation and races

When `params` changes while a request is running, the previous `abortSignal` is aborted, so the old response cannot overwrite the new one. Pass `abortSignal` to `fetch`. This is the same protection `switchMap` gives in RxJS.

### rxResource

The loader returns an `Observable` instead of a Promise. It lives in `@angular/core/rxjs-interop`. Use it when you already use `HttpClient`.

```ts
import { rxResource } from '@angular/core/rxjs-interop';

todos = rxResource({
  params: () => ({ page: this.page() }),
  stream: ({ params }) => this.http.get<Todo[]>('/api/todos', { params: { page: params.page } }),
});
```

(In v19 the option was called `loader`; in the v22 typings `rxResource` takes a `stream` function that returns an Observable. Check the signature for your version.)

### httpResource

`httpResource` (from `@angular/common/http`) wraps `HttpClient` and returns a resource. It goes through your interceptors.

```ts
import { httpResource } from '@angular/common/http';

userId = signal(1);
user = httpResource<User>(() => `/api/users/${this.userId()}`);

// with options
posts = httpResource<Post[]>(() => ({
  url: '/api/posts',
  params: { page: String(this.page()) },
  headers: { 'X-Tenant': 'a' },
}));

// other response types
bio  = httpResource.text(() => `/api/users/${this.userId()}/bio`);
file = httpResource.blob(() => '/api/file');
buf  = httpResource.arrayBuffer(() => '/api/bin');
```

Returning `undefined` from the request function leaves the resource idle (useful for "do not fetch yet"). `httpResource` is meant for **reading** data (GET-style). Use `HttpClient` directly for mutations (POST/PUT/DELETE).

### Resource vs effect + fetch

A resource handles cancellation, status, errors, and reactivity; hand-rolling these inside an effect is error-prone. Resource composition and snapshots (`resourceFromSnapshots`) and `debounced()` exist in the v22 typings but are marked `@experimental`.

---

## 11. RxJS Interop toSignal and toObservable

Import from `@angular/core/rxjs-interop`.

### toSignal: Observable to Signal

```ts
import { toSignal } from '@angular/core/rxjs-interop';

@Component({ template: `{{ now() }}` })
export class ClockComponent {
  now = toSignal(interval(1000).pipe(map(() => new Date())), { initialValue: new Date() });
}
```

Behavior:

- Subscribes immediately and unsubscribes automatically when the owning context is destroyed (needs an injection context, or pass `{ injector }`, or `{ manualCleanup: true }`).
- Type is `Signal<T | undefined>` because an observable may not have emitted yet. Remove `undefined` with `initialValue` or `requireSync: true` (use only for observables that emit synchronously such as `BehaviorSubject`; otherwise it throws).
- If the observable errors, reading the signal rethrows the error. Handle with `catchError` before conversion.
- Completion keeps the last value.
- `toSignal` is **not** for creating a subscription for each read: create it once as a field. Calling it in a method or template creates leaks and errors.

```ts
user = toSignal(this.route.paramMap.pipe(map(p => p.get('id'))), { initialValue: null });
state = toSignal(this.store$, { requireSync: true });   // BehaviorSubject-like
```

### toObservable: Signal to Observable

```ts
import { toObservable } from '@angular/core/rxjs-interop';

query = signal('');
results$ = toObservable(this.query).pipe(
  debounceTime(300),
  distinctUntilChanged(),
  switchMap(q => this.http.get<Item[]>(`/api/search?q=${q}`)),
);
results = toSignal(this.results$, { initialValue: [] });
```

`toObservable` uses an effect internally, so it emits **asynchronously** (after change detection), and rapid synchronous writes are coalesced: only the final value is emitted. It needs an injection context.

### Which direction when

| You have | You want | Use |
|---|---|---|
| HTTP/stream result | read in template | `toSignal` or `async` pipe |
| Signal (user input) | debounce, switchMap, merge | `toObservable` then back with `toSignal` |
| Signal that triggers fetching | fetch result | `resource`/`httpResource` (no RxJS needed) |
| Output from an observable | component output | `outputFromObservable` |

---

## 12. Signal Inputs model and Queries

These are signal-based building blocks of components (full treatment in the component communication notes).

```ts
export class RatingComponent {
  label   = input.required<string>();      // InputSignal<string>
  max     = input(5, { transform: numberAttribute });
  value   = model(0);                       // two-way: [(value)]
  stars   = viewChildren(StarComponent);    // Signal<readonly StarComponent[]>
  header  = contentChild(HeaderDirective);  // Signal<HeaderDirective | undefined>
  changed = output<number>();               // not a signal, an event emitter

  filled = computed(() => Math.round(this.value()));
}
```

Because inputs, models and query results are signals, `computed` and `effect` react to them without `ngOnChanges` or lifecycle hooks. These were promoted to stable in Angular 19.

Important: inputs are **read-only**; use `linkedSignal` for local mutable copies.

---

## 13. Signal-Based State Patterns

### 1. Local component state

```ts
export class TodoPage {
  todos = signal<Todo[]>([]);
  filter = signal<'all' | 'open' | 'done'>('all');
  visible = computed(() => {
    const f = this.filter();
    return this.todos().filter(t => f === 'all' || (f === 'done') === t.done);
  });
}
```

### 2. Service store with encapsulated writes

```ts
@Injectable({ providedIn: 'root' })
export class TodoStore {
  private readonly state = signal<{ todos: Todo[]; loading: boolean }>({ todos: [], loading: false });

  readonly todos   = computed(() => this.state().todos);
  readonly loading = computed(() => this.state().loading);
  readonly openCount = computed(() => this.todos().filter(t => !t.done).length);

  private http = inject(HttpClient);

  load() {
    this.state.update(s => ({ ...s, loading: true }));
    this.http.get<Todo[]>('/api/todos').subscribe(todos => this.state.set({ todos, loading: false }));
  }
  add(title: string) {
    this.state.update(s => ({ ...s, todos: [...s.todos, { id: Date.now(), title, done: false }] }));
  }
}
```

`computed(() => this.state().todos)` returns the same array reference until `todos` changes, so consumers are not notified by unrelated state changes (for example `loading`).

### 3. Async state with a resource

```ts
export class ProductsStore {
  category = signal<string | undefined>(undefined);
  products = httpResource<Product[]>(() =>
    this.category() ? `/api/products?cat=${this.category()}` : undefined
  );
}
```

### 4. Debounced input

```ts
search = signal('');
debounced = toSignal(toObservable(this.search).pipe(debounceTime(300)), { initialValue: '' });
```

(`debounced()` in the v22 typings is a resource-based helper marked experimental.)

### 5. NgRx SignalStore

NgRx provides `signalStore(withState, withComputed, withMethods, ...)` built on signals for larger apps. It is a library (`@ngrx/signals`), not part of Angular core.

### Guidelines

- One writable signal per independent piece of state, or one signal holding an immutable object for state that always changes together.
- Expose `computed` and `asReadonly()`, keep `set`/`update` private.
- Derive; do not duplicate.
- Keep effects at the edge (persisting, logging).

---

## 14. Signals Change Detection and Zoneless

### What marks a view dirty

A component's template is a **reactive context**. When a signal read in the template changes, Angular marks that component (and its ancestors up to the root) for refresh, so it works even with `OnPush` and without Zone.js.

### Zoneless

```ts
// app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [
    provideZonelessChangeDetection(),   // stable since v20.2; default in new projects from v21
    provideRouter(routes),
  ],
};
```

And remove `zone.js` from `polyfills` in `angular.json`. Angular then runs change detection when:

- a signal read in a template changes,
- a template/host listener fires,
- `markForCheck()` is called (also done by the `async` pipe),
- `ComponentRef.setInput` is used,
- a view is attached, or the router/forms/other framework features notify it.

It will **not** run because of a bare `setTimeout`, `Promise.then`, `fetch` or `XMLHttpRequest` callback mutating a plain field. Convert such fields to signals.

```ts
// breaks in zoneless
name = 'a';
ngOnInit() { setTimeout(() => (this.name = 'b'), 1000); }   // no update

// works
name = signal('a');
ngOnInit() { setTimeout(() => this.name.set('b'), 1000); }
```

### Default change detection strategy

In the Angular 22 typings, `ChangeDetectionStrategy` documents `OnPush` as the default (a note says "OnPush is enabled by default"), `Eager` as the name for checking eagerly, and `Default` as a deprecated alias of `Eager`. In older versions the default was `Default` (check everything). Writing `changeDetection: ChangeDetectionStrategy.OnPush` is always safe and is the recommended style for signal-based components.

### Testing zoneless

`TestBed` can run zoneless too. Prefer `await fixture.whenStable()` after triggering changes. `fixture.detectChanges()` still works.

### Where Zone.js still matters

Older libraries relying on Zone patched behavior; code that expects any async callback to refresh the UI; `NgZone.onStable` listeners. Zone-based and signal-based components can coexist in the same app.

---

## 15. Signal Forms

Signal Forms are a new forms model built on signals (package `@angular/forms/signals`). **Status**: in the Angular 22 typings I inspected, `form()`, `FormField` and related APIs carry `@publicApi 22.0` (so they are stable at v22). They first appeared as **experimental** in v21; I recall the binding directive being named differently in earlier previews (`[control]`), and the stable one in the v22 typings is `[formField]`. Treat APIs as version-sensitive and check the docs for your version. Reactive Forms (`FormGroup`, `FormControl`) and template-driven forms are not removed and remain fully supported.

### The model-first idea

You start with a **signal holding your data**; the form is a view over it. There are no separate `FormControl` objects holding duplicated state.

```ts
import { Component, signal } from '@angular/core';
import { form, FormField, required, email, minLength, submit } from '@angular/forms/signals';

interface Login { email: string; password: string; }

@Component({
  selector: 'app-login',
  imports: [FormField],
  template: `
    <form (submit)="onSubmit($event)">
      <input type="email" [formField]="f.email" />
      @if (f.email().touched() && f.email().invalid()) {
        @for (e of f.email().errors(); track e) { <p>{{ e.message }}</p> }
      }

      <input type="password" [formField]="f.password" />

      <button [disabled]="f().invalid()">Sign in</button>
    </form>
  `,
})
export class LoginComponent {
  model = signal<Login>({ email: '', password: '' });

  f = form(this.model, path => {
    required(path.email);
    email(path.email);
    required(path.password);
    minLength(path.password, 8);
  });

  onSubmit(ev: Event) {
    ev.preventDefault();
    submit(this.f, async () => { /* call API with this.model() */ });
  }
}
```

Concepts (as seen in the v22 typings):

- `form(model, schemaFn?)` returns a `FieldTree`: a tree mirroring the model; each node is a callable that returns the field's **state** (`value`, `valid`, `invalid`, `touched`, `dirty`, `errors`, `disabled`, ... as signals).
- Validators are declared in a schema function: `required`, `email`, `min`, `max`, `minLength`, `maxLength`, `pattern`, custom `validate`, `validateAsync`, `validateHttp`, `validateTree`, and conditional `disabled`, `hidden`, `readonly`.
- The `[formField]` directive binds a native input or a custom control to a field.
- Because the value lives in your model signal, `this.model()` is always the current form value, and `computed` over it just works.
- Custom controls expose a `value` model (and optionally `checked`), instead of implementing `ControlValueAccessor`.

I did not run a full example end to end; the field-state member names above (`touched`, `invalid`, `errors`, and so on) follow the documented design but verify them against the docs for your installed version.

### Reactive Forms interop with signals

Classic reactive forms can still be bridged: `toSignal(control.valueChanges, { initialValue: control.value })`.

---

## 16. Debugging Signals

- **Angular DevTools** (Chrome/Firefox extension) shows the component tree, and, in versions that support it (I did not verify which), a **signal graph** for inspecting dependencies (computed, effects, and the template consumers). Give effects and signals a `debugName` to make them readable: `signal(0, { debugName: 'count' })`, `computed(fn, { debugName: 'total' })`, `effect(fn, { debugName: 'persist' })`.
- Log inside an effect to see when it runs, remembering it runs asynchronously and coalesced.
- `console.log(sig)` prints the function; call it: `sig()`.
- Common error codes: **NG0203** (`inject()` or `effect()` called outside an injection context), **NG0600** (writing to a signal inside a `computed` or template), **NG0100** (value changed after check, often from writes during change detection).
- To find a stale computed, check whether a dependency was read conditionally (dynamic tracking) or an object was mutated instead of replaced.
- Use `untracked` to test whether an unwanted dependency is the cause of extra effect runs.

---

## 17. Signals vs RxJS vs React State

### Signals vs RxJS

| | Signals | RxJS Observables |
|---|---|---|
| Model | current value over time (pull) | stream of events (push) |
| Always has a value | yes | no |
| Sync read | `sig()` | needs subscription or `BehaviorSubject.value` |
| Subscriptions | none to manage | must unsubscribe (`takeUntilDestroyed`, `async`) |
| Derived state | `computed` (lazy, memoized) | `combineLatest` + `map` (+ `shareReplay`) |
| Time operators (debounce, throttle, retry, switchMap) | limited (`debounced` is experimental) | rich |
| Async cancellation | `resource` handles it | `switchMap` |
| Best for | UI/view state, derived values | events, HTTP streams, websockets, complex async flow |

They interoperate (`toSignal`, `toObservable`, `rxResource`). A practical split: RxJS for events and I/O at the edges, signals for the state your templates read.

### Signals vs React state

| | Angular signals | React `useState` |
|---|---|---|
| Read | `count()` | `count` |
| Update | `count.set(1)` / `update` | `setCount(1)` / `setCount(c => c + 1)` |
| Granularity | the exact consumers re-run | the whole component function re-runs |
| Derived values | `computed` (auto-tracked deps) | `useMemo` (manual dependency array) |
| Side effects | `effect` (auto-tracked deps) | `useEffect` (manual dependency array) |
| Mutating | new reference required for objects/arrays | new reference required |
| Where it lives | anywhere (service, module, class) | inside components or hooks |

The conceptual cousins are Solid, Preact Signals, Vue refs and Svelte runes: fine-grained reactivity with auto-tracked dependencies.

---

## 18. Common Mistakes

| Mistake | Fix |
|---|---|
| `count` instead of `count()` in a template or class | call the signal |
| Mutating arrays and objects inside a signal | return new references |
| Using `effect` to derive state | use `computed` or `linkedSignal` |
| Writing a signal an effect also reads, without `untracked` | infinite loop; use `untracked` or redesign |
| Creating `effect`/`toSignal`/`toObservable` in a method or callback | create in a constructor or field, or pass `{ injector }` |
| Expecting `toObservable` to emit every synchronous set | it coalesces and emits asynchronously |
| Reading `toSignal` output type as non-undefined without `initialValue` | provide `initialValue` or `requireSync` |
| Impure `computed` (HTTP, writes, random, Date.now) | keep it pure; use resource or effect for impurity |
| Template function calls instead of `computed` | use `computed` (memoized) |
| Assuming `computed` runs eagerly | it is lazy; side effects inside never run if unread |
| Forgetting that zoneless needs signals | convert plain fields updated in async callbacks |
| Reading a signal inside a loop of effects needlessly | read once into a local, or use `untracked` |
| Calling `reload()` repeatedly instead of changing `params` | change the reactive source |
| Using `httpResource` for POST/mutations | use `HttpClient` for writes |
| Relying on `allowSignalWrites` (deprecated) | remove; writes are allowed |
| Calling `.set()` on a `computed` or input signal | they are read-only; use `linkedSignal` |

---

## Quick Cheat Sheet

```ts
const n = signal(0);                       // WritableSignal<number>
n.set(1); n.update(v => v + 1); n();       // write, write from previous, read
const ro = n.asReadonly();                 // Signal<number>
const double = computed(() => n() * 2);    // lazy, memoized, read-only
effect(onCleanup => { console.log(n()); onCleanup(() => {}); });   // injection context needed
untracked(() => other());                  // read without dependency
const sel = linkedSignal(() => list()[0]); // writable, resets when source changes
const u = resource({ params: () => id(), loader: ({ params, abortSignal }) => get(params, abortSignal) });
const h = httpResource<User>(() => `/api/u/${id()}`);
const s = toSignal(obs$, { initialValue: 0 });  // observable -> signal
const o$ = toObservable(n);                      // signal -> observable
```

| Topic | Remember |
|---|---|
| Read | call it: `sig()` |
| Update objects | new reference, never mutate |
| `computed` | pure, lazy, cached, dynamic deps |
| `effect` | last resort; async; runs at least once; cleanup via `onCleanup`; injection context; `manualCleanup` |
| `allowSignalWrites` | deprecated; writes allowed since v19 |
| `linkedSignal` | writable derived, stable v20 |
| Resource statuses | `idle`, `loading`, `reloading`, `resolved`, `error`, `local` |
| Resource family | `resource`, `rxResource`, `httpResource` (experimental in v19 to v21, `@publicApi 22.0` in v22 typings) |
| Equality | `Object.is` by default, custom `equal` option |
| Interop | `@angular/core/rxjs-interop`: `toSignal`, `toObservable`, `takeUntilDestroyed` |
| Zoneless | `provideZonelessChangeDetection()`, stable v20.2, default new apps v21 |
| Signal Forms | `@angular/forms/signals`, `form()`, `[formField]`; experimental in v21, `@publicApi 22.0` in v22 typings |
| Debug | DevTools, `debugName`, NG0203 and NG0600 |

---

## Practice Questions

**1. Why does `items().push(x)` not update the view, and what is the correct update?**

<details><summary>Answer</summary>

The signal holds the same array reference after `push`, so the equality check (`Object.is`) sees no change and no consumer is notified. Write a new array: `items.update(list => [...list, x])`.

</details>

**2. What does it mean that `computed` is lazy and memoized?**

<details><summary>Answer</summary>

Lazy: its function does not run until something reads it, and never runs if nobody does. Memoized: the result is cached and only recomputed after one of the signals it read during the last run changes. Dependencies are tracked dynamically, so signals read only in an untaken branch are not dependencies.

</details>

**3. When should you use `effect`, and when is it the wrong tool?**

<details><summary>Answer</summary>

Right for side effects that sync signal state to the outside world (localStorage, analytics, `document.title`, a third-party widget). Wrong for deriving state (use `computed` or `linkedSignal`), copying one signal to another, fetching data (use `resource` or `httpResource`), or logic that belongs in an event handler.

</details>

**4. Why does calling `effect()` in a button click handler throw NG0203, and how do you fix it?**

<details><summary>Answer</summary>

`effect` needs an injection context to register cleanup with the current `DestroyRef`, and a click handler runs outside one. Create the effect in a constructor or field initializer, or pass an injector: `effect(fn, { injector: this.injector })` where `injector = inject(Injector)` was captured earlier. Also consider whether the logic should just be in the handler.

</details>

**5. What changed about writing to signals inside effects over time?**

<details><summary>Answer</summary>

In Angular 17 and 18 you had to pass `{ allowSignalWrites: true }` or the effect threw. From Angular 19 writes are allowed by default and the option is deprecated (the typings say it is no longer required). Writes are still a smell if `computed` or `linkedSignal` could express the dependency, and a write to a signal the same effect reads causes a loop unless wrapped in `untracked`.

</details>

**6. What problem does `linkedSignal` solve, and give a short example.**

<details><summary>Answer</summary>

It provides state that is derived from a source signal but can also be overwritten locally, and resets whenever the source changes. Example: `selected = linkedSignal(() => this.options()[0])`. The user can call `selected.set('B')`; if `options` changes, `selected` recomputes to the new first option. The `{ source, computation }` form receives the previous value so you can keep a valid selection.

</details>

**7. List the resource statuses and what `reload()` does to them.**

<details><summary>Answer</summary>

`idle` (no params), `loading` (new params), `reloading` (`reload()` with the old value kept), `resolved`, `error`, and `local` (value set via `set`/`update`). `reload()` re-runs the loader with the current params and moves the status to `reloading`. When `params` changes mid-request, the earlier request's `abortSignal` is aborted so stale responses are discarded.

</details>

**8. How do you debounce a signal-driven search box using RxJS, and why is the result asynchronous?**

<details><summary>Answer</summary>

`toSignal(toObservable(this.query).pipe(debounceTime(300), distinctUntilChanged(), switchMap(q => this.http.get(...))), { initialValue: [] })`. `toObservable` is implemented with an effect, so it emits after change detection and coalesces rapid synchronous writes into the latest value. `toSignal` subscribes right away and unsubscribes automatically with the owner.

</details>

**9. What does `requireSync: true` do in `toSignal`, and when is it safe?**

<details><summary>Answer</summary>

It makes the resulting type `Signal<T>` without `undefined`, but the observable must emit synchronously on subscription (for example a `BehaviorSubject` or `of(x)`); otherwise `toSignal` throws. Use `initialValue` for observables that may not emit immediately (HTTP, timers).

</details>

**10. Your zoneless component does not update after `setTimeout(() => this.name = 'b')`. Why?**

<details><summary>Answer</summary>

Without Zone.js nothing notifies Angular that a plain field changed after a timer. Change detection runs only on signal changes read by the template, template event listeners, `markForCheck`, `async` pipe emissions, and similar notifications. Make `name` a signal (`name = signal('a')` and `this.name.set('b')`) so the template read is tracked.

</details>
