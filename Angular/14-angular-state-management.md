# Angular State Management

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What State Is and Why It Needs Management](#1-what-state-is-and-why-it-needs-management)
2. [Kinds of State](#2-kinds-of-state)
3. [Local Component State with Signals](#3-local-component-state-with-signals)
4. [Shared State in a Service with Signals](#4-shared-state-in-a-service-with-signals)
5. [Service with BehaviorSubject](#5-service-with-behaviorsubject)
6. [Server State and Async Data](#6-server-state-and-async-data)
7. [URL State and Form State](#7-url-state-and-form-state)
8. [Immutability](#8-immutability)
9. [The Facade Pattern](#9-the-facade-pattern)
10. [NgRx Store Core Concepts](#10-ngrx-store-core-concepts)
11. [NgRx Actions and Reducers](#11-ngrx-actions-and-reducers)
12. [NgRx Selectors and createFeature](#12-ngrx-selectors-and-createfeature)
13. [NgRx Effects](#13-ngrx-effects)
14. [NgRx Entity, Router Store and Devtools](#14-ngrx-entity-router-store-and-devtools)
15. [NgRx SignalStore](#15-ngrx-signalstore)
16. [SignalStore Entities, rxMethod and Features](#16-signalstore-entities-rxmethod-and-features)
17. [Other Libraries NGXS and Akita](#17-other-libraries-ngxs-and-akita)
18. [Choosing What to Use](#18-choosing-what-to-use)
19. [Testing State](#19-testing-state)
20. [Anti-Patterns and Common Mistakes](#20-anti-patterns-and-common-mistakes)
21. [Quick Cheat Sheet](#quick-cheat-sheet)
22. [Practice Questions](#practice-questions)

---

## 1. What State Is and Why It Needs Management

**State** is any data that changes over time and affects what the user sees: the logged-in user, a list of products, the selected tab, a form draft, a loading flag.

Managing it means answering:

- Where does each piece of state **live**?
- Who is allowed to **change** it?
- How do other parts of the UI **find out** it changed?
- How is it kept **consistent** (no two copies disagreeing)?

Angular gives you the reactive primitives (signals, RxJS, dependency injection). "State management" is the set of patterns and libraries built on top. The most important rule is to **start small**: keep state as close to where it is used as possible and only lift it up when needed. Most apps do not need a global store library.

```
  tiny state    ------->   component signals
  shared state  ------->   injectable service with signals
  complex/large ------->   NgRx SignalStore or NgRx Store
```

---

## 2. Kinds of State

Classifying state tells you the right tool for each kind.

| Kind | Example | Best home |
| --- | --- | --- |
| **Local UI state** | Is the dropdown open? Current tab. | Component signal |
| **Shared client state** | Cart, theme, current user, sidebar collapsed | Service with signals or a store |
| **Server state** | List of orders fetched from an API (a cache of remote data) | `resource`/`httpResource`, HttpClient with caching, or a data-fetching layer in a store |
| **URL state** | Page number, filters, sort, selected id | Router: path params, query params |
| **Form state** | Field values, validity, dirty/touched | Angular Forms (reactive forms, or signal forms where available) |
| **Persistent state** | Preferences | `localStorage`/IndexedDB wrapped by a service |

Common mistake: pushing everything (including form state and server cache) into one global store. Form state belongs to the form; URL state belongs to the router (so links and back/forward work); server state has its own concerns (loading, error, staleness, refetch).

```
Server --HTTP--> [server state cache] --> derived view models --> components
                                     ^
URL (router) ------ params/query ----+
Form  ---------- values on submit ---> commands (HTTP, store actions)
```

---

## 3. Local Component State with Signals

For state used by one component, use a `signal`. Derived values use `computed`. Reset or sync with inputs using `linkedSignal`.

```ts
import { ChangeDetectionStrategy, Component, computed, signal } from '@angular/core';

@Component({
  selector: 'app-todo-list',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <input #box (keyup.enter)="add(box.value); box.value = ''" />
    <label>
      <input type="checkbox" [checked]="onlyOpen()" (change)="onlyOpen.set(!onlyOpen())" />
      Only open
    </label>
    <ul>
      @for (t of visible(); track t.id) {
        <li [class.done]="t.done" (click)="toggle(t.id)">{{ t.title }}</li>
      }
    </ul>
    <p>{{ remaining() }} left</p>
  `,
})
export class TodoListComponent {
  private nextId = 1;
  todos = signal<{ id: number; title: string; done: boolean }[]>([]);
  onlyOpen = signal(false);

  visible = computed(() => (this.onlyOpen() ? this.todos().filter(t => !t.done) : this.todos()));
  remaining = computed(() => this.todos().filter(t => !t.done).length);

  add(title: string) {
    if (!title.trim()) return;
    this.todos.update(list => [...list, { id: this.nextId++, title, done: false }]);
  }

  toggle(id: number) {
    this.todos.update(list => list.map(t => (t.id === id ? { ...t, done: !t.done } : t)));
  }
}
```

Points:

- `signal<T>()` is writable; `computed()` is read-only, lazy and memoized; both are called like functions to read.
- Update with **new references** (`[...list]`, `{ ...obj }`) so signal equality detects changes and OnPush works.
- Do not store derivable values in another signal and sync them with `effect()`. Use `computed` (always in sync) or `linkedSignal` (derived but writable).

```ts
import { linkedSignal, input } from '@angular/core';

options = input.required<string[]>();
selected = linkedSignal(() => this.options()[0]); // resets when options change, user can still set()
```

---

## 4. Shared State in a Service with Signals

When several components need the same state, put it in an injectable service. With `providedIn: 'root'` it is an application-wide singleton.

```ts
import { Injectable, computed, signal } from '@angular/core';

export interface CartItem { id: number; name: string; price: number; qty: number }

@Injectable({ providedIn: 'root' })
export class CartStore {
  // private writable state
  private readonly _items = signal<CartItem[]>([]);

  // public read-only views
  readonly items = this._items.asReadonly();
  readonly count = computed(() => this._items().reduce((n, i) => n + i.qty, 0));
  readonly total = computed(() => this._items().reduce((s, i) => s + i.price * i.qty, 0));

  add(item: Omit<CartItem, 'qty'>) {
    this._items.update(list => {
      const existing = list.find(i => i.id === item.id);
      return existing
        ? list.map(i => (i.id === item.id ? { ...i, qty: i.qty + 1 } : i))
        : [...list, { ...item, qty: 1 }];
    });
  }

  remove(id: number) {
    this._items.update(list => list.filter(i => i.id !== id));
  }

  clear() { this._items.set([]); }
}
```

Usage:

```ts
@Component({
  selector: 'app-cart-badge',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<span>Cart ({{ cart.count() }})</span>`,
})
export class CartBadgeComponent {
  protected cart = inject(CartStore);
}
```

Design rules:

1. **Encapsulate writes.** Keep the writable signal private and expose `asReadonly()` plus methods. Components should call `cart.add(...)`, not `cart.items.set(...)`.
2. **Expose derived data as `computed`.**
3. **One source of truth.** Never keep a copy of `items` in a component.
4. **Scope** lifetime with providers: `providedIn: 'root'` (global), `providers: [CartStore]` on a route or component (one instance per route or component instance).

```ts
// Feature-scoped instance (destroyed with the route)
export const routes: Routes = [
  { path: 'checkout', providers: [CheckoutStore], loadComponent: () => import('./checkout') },
];
```

---

## 5. Service with BehaviorSubject

Before signals, the standard pattern was a service holding a `BehaviorSubject` (a subject that stores the current value and replays it to new subscribers). You will meet it in most existing code and it is still valid, especially for stream-heavy logic.

```ts
import { Injectable } from '@angular/core';
import { BehaviorSubject, map, distinctUntilChanged } from 'rxjs';

interface AuthState { user: { id: number; name: string } | null; loading: boolean }

@Injectable({ providedIn: 'root' })
export class AuthService {
  private readonly state$ = new BehaviorSubject<AuthState>({ user: null, loading: false });

  // selectors: slices of state as Observables
  readonly user$ = this.state$.pipe(map(s => s.user), distinctUntilChanged());
  readonly isLoggedIn$ = this.user$.pipe(map(u => !!u));

  get snapshot(): AuthState { return this.state$.value; }

  setState(partial: Partial<AuthState>) {
    this.state$.next({ ...this.state$.value, ...partial }); // immutable update
  }

  login(name: string) {
    this.setState({ loading: true });
    // pretend HTTP
    setTimeout(() => this.setState({ user: { id: 1, name }, loading: false }), 300);
  }

  logout() { this.setState({ user: null }); }
}
```

Consume in a template with the `async` pipe, or convert to signals:

```ts
import { toSignal } from '@angular/core/rxjs-interop';

@Component({
  selector: 'app-header',
  imports: [AsyncPipe],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @if (auth.user$ | async; as user) { Hello {{ user.name }} } @else { Guest }
    <!-- or -->
    @if (user()) { Hello {{ user()!.name }} }
  `,
})
export class HeaderComponent {
  protected auth = inject(AuthService);
  protected user = toSignal(this.auth.user$, { initialValue: null });
}
```

### BehaviorSubject versus signal

| Aspect | `BehaviorSubject` | `signal` |
| --- | --- | --- |
| Current value access | `.value` | `sig()` |
| Pull vs push | Push (subscribe) | Pull with reactive tracking |
| Needs unsubscribing | Yes (or `async`/`toSignal`) | No |
| Great for | Streams, time-based logic (debounce, retry, websocket) | Synchronous current state |
| Glitch-free derived values | No (diamond problem emits intermediates) | Yes |
| Template use | `async` pipe | direct call |

A common modern combination: **signals for state, RxJS for event streams**, converted with `toSignal` and `toObservable` (from `@angular/core/rxjs-interop`).

### The `shareReplay` caching idiom

```ts
readonly categories$ = this.http.get<Category[]>('/api/categories').pipe(
  shareReplay({ bufferSize: 1, refCount: true }),
);
```

Subscribers share a single HTTP request. Beware stale data: this caches forever unless you add invalidation.

---

## 6. Server State and Async Data

Data fetched from an API is not really "your" state. It is a **cache of remote data** and has special concerns: loading, error, refetch, invalidation, staleness, deduplication. Do not hand-write it into a global store for each endpoint without thinking about those.

### resource and httpResource

`resource()` (in `@angular/core`) turns an async function that depends on signals into signals for value, status and error. `httpResource()` (in `@angular/common/http`) is the HttpClient-based variant. Both were introduced as experimental in v19.x and stabilized later; check the release notes for your version before depending on them in production.

```ts
import { httpResource } from '@angular/common/http';

@Component({
  selector: 'app-product',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @if (product.isLoading()) { <p>Loading...</p> }
    @else if (product.error()) { <p>Failed</p> <button (click)="product.reload()">Retry</button> }
    @else if (product.hasValue()) { <h1>{{ product.value().name }}</h1> }
  `,
})
export class ProductComponent {
  id = input.required<string>();
  product = httpResource<{ name: string }>(() => `/api/products/${this.id()}`);
}
```

The request re-runs automatically when `id()` changes and the previous in-flight request is cancelled.

### Plain HttpClient + Observable

```ts
@Injectable({ providedIn: 'root' })
export class ProductApi {
  private http = inject(HttpClient);
  list(page: number) { return this.http.get<Product[]>('/api/products', { params: { page } }); }
}
```

### TanStack Query for Angular

`@tanstack/angular-query-experimental` offers caching, background refetch and invalidation (`injectQuery`, `injectMutation`) with signals. It is a good option if you need those features without NgRx. (Mentioned from knowledge; I did not verify its current API.)

### Loading state shape

Avoid several unrelated booleans. Model status explicitly:

```ts
type Remote<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; error: string };
```

A discriminated union makes impossible states (loading and error at once) unrepresentable, and narrows nicely in `@switch`.

---

## 7. URL State and Form State

### URL as state

Anything that should survive refresh, be shareable or work with back/forward belongs in the URL: search text, page, sort, selected item.

```ts
// app.config.ts
provideRouter(routes, withComponentInputBinding());

// route: { path: 'products', component: ProductsComponent }

@Component({ /* ... */ })
export class ProductsComponent {
  // bound from ?page=2&q=shoes thanks to withComponentInputBinding
  page = input(1, { transform: numberAttribute });
  q = input('');

  private router = inject(Router);
  goToPage(p: number) {
    this.router.navigate([], { queryParams: { page: p }, queryParamsHandling: 'merge' });
  }
}
```

Components read route state as inputs (signals) and write it by navigating. No store copy needed.

### Form state

Keep field values inside the form model (`FormGroup`/`FormControl`, or Angular signal forms in versions where they are available). They already track value, validity, dirty, touched and errors. Only push to your shared state when the user **submits**.

```ts
form = new FormGroup({
  name: new FormControl('', { nonNullable: true, validators: [Validators.required] }),
});

submit() {
  if (this.form.invalid) return;
  this.store.saveProfile(this.form.getRawValue());
}
```

Syncing every keystroke from a form into a global store (and back) creates two sources of truth and many bugs. See the forms notes for details.

---

## 8. Immutability

Signals, OnPush and NgRx all assume that you **replace** values rather than mutate them. Change detection and memoized selectors compare references.

```ts
// BAD: same array, signal does not notify, OnPush children do not update
items().push(x);
state.user.name = 'A';

// GOOD
items.update(l => [...l, x]);
state = { ...state, user: { ...state.user, name: 'A' } };
```

Immutable update cheat sheet:

| Operation | Pattern |
| --- | --- |
| Add to array | `[...list, item]` |
| Remove | `list.filter(i => i.id !== id)` |
| Update one | `list.map(i => i.id === id ? { ...i, ...changes } : i)` |
| Update nested | `{ ...s, user: { ...s.user, address: { ...s.user.address, city } } }` |
| Sort without mutating | `[...list].sort(cmp)` or `list.toSorted(cmp)` |
| Replace in Map | `new Map(m).set(k, v)` |

Helpers: `structuredClone`, Immer (`produce`) or NgRx's `ngrx-immer`, which let you write "mutating" code that produces immutable results.

NgRx runtime checks (`strictStateImmutability`, `strictActionImmutability`) freeze state in dev mode so accidental mutation throws. They are enabled by default in dev.

`signal` equality: the default is `Object.is`. Provide a custom `equal` function for deep or domain-specific equality:

```ts
const filter = signal({ q: '', page: 1 }, { equal: (a, b) => a.q === b.q && a.page === b.page });
```

---

## 9. The Facade Pattern

A **facade** is a service that exposes a simple, UI-oriented API over a more complex state layer. Components depend on the facade, not on the store or HTTP details. You can later swap the implementation (service signals to NgRx) without touching components.

```ts
@Injectable({ providedIn: 'root' })
export class ProductsFacade {
  private store = inject(Store);                    // could be anything underneath

  readonly products = this.store.selectSignal(selectAllProducts);
  readonly loading = this.store.selectSignal(selectProductsLoading);
  readonly selected = this.store.selectSignal(selectSelectedProduct);

  load() { this.store.dispatch(ProductsActions.load()); }
  select(id: string) { this.store.dispatch(ProductsActions.select({ id })); }
}

@Component({ /* ... */ })
export class ProductsPageComponent {
  protected facade = inject(ProductsFacade);
  constructor() { this.facade.load(); }
}
```

Pros: hides implementation, one place for orchestration, simpler component tests (mock the facade). Cons: an extra layer of boilerplate; for a SignalStore it is often unnecessary because the store itself already is a clean API. Use facades when you have real complexity or you need to isolate a library.

---

## 10. NgRx Store Core Concepts

**NgRx Store** is a Redux-style global state container for Angular built on RxJS. Install:

```bash
ng add @ngrx/store@latest
ng add @ngrx/effects@latest
ng add @ngrx/store-devtools@latest
ng add @ngrx/entity@latest
ng add @ngrx/router-store@latest
```

(Versions track Angular: `@ngrx/store` 22.x pairs with Angular 22; I confirmed 22.0.1 is the published latest.)

The data flow:

```
 Component --dispatch--> Action --> Reducer --> new State --> Store
     ^                      |                                    |
     |                      +--> Effect --(HTTP)--> Action       |
     +-------- select (Selector) <-------------------------------+
```

| Piece | Role |
| --- | --- |
| **Store** | The single state tree, an Observable of state with `dispatch`. |
| **Action** | A plain object describing "what happened" (`[Products] Load Success`). |
| **Reducer** | A **pure function** `(state, action) => newState`. No side effects. |
| **Selector** | A memoized function that reads and derives data from state. |
| **Effect** | Handles side effects (HTTP, storage) in response to actions and dispatches new actions. |

Core principles: one source of truth, state is read-only (change only by dispatching actions), reducers are pure.

### Setup (standalone)

```ts
// app.config.ts
import { provideStore } from '@ngrx/store';
import { provideEffects } from '@ngrx/effects';
import { provideStoreDevtools } from '@ngrx/store-devtools';
import { provideRouterStore } from '@ngrx/router-store';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes),
    provideStore({ router: routerReducer }),   // root reducers (can be empty: provideStore())
    provideEffects(),
    provideRouterStore(),
    provideStoreDevtools({ maxAge: 25, logOnly: !isDevMode() }),
  ],
};
```

Feature state is registered lazily per route:

```ts
export const routes: Routes = [
  {
    path: 'products',
    providers: [provideState(productsFeature), provideEffects(ProductsEffects)],
    loadComponent: () => import('./products/products.page').then(m => m.ProductsPage),
  },
];
```

Legacy equivalent: `StoreModule.forRoot(...)`, `StoreModule.forFeature(...)`, `EffectsModule.forRoot([...])` in NgModules.

---

## 11. NgRx Actions and Reducers

### Actions

`createActionGroup` groups related actions with a source and event names (the recommended way):

```ts
import { createActionGroup, emptyProps, props } from '@ngrx/store';

export const ProductsActions = createActionGroup({
  source: 'Products',
  events: {
    'Load': emptyProps(),
    'Load Success': props<{ products: Product[] }>(),
    'Load Failure': props<{ error: string }>(),
    'Select': props<{ id: string }>(),
    'Add': props<{ product: Product }>(),
  },
});
// generated creators: ProductsActions.load(), loadSuccess({products}), loadFailure({error}) ...
```

Older single creator:

```ts
export const loadProducts = createAction('[Products] Load');
export const loadProductsSuccess = createAction('[Products] Load Success', props<{ products: Product[] }>());
```

Guidelines: name actions after **events** that happened (`Add Button Clicked`, `Products Loaded`), not commands (`SetProducts`). Good names make the Redux devtools log readable and let several reducers/effects react to the same event.

### Reducers

```ts
import { createReducer, on } from '@ngrx/store';

export interface ProductsState {
  products: Product[];
  selectedId: string | null;
  loading: boolean;
  error: string | null;
}

export const initialState: ProductsState = {
  products: [], selectedId: null, loading: false, error: null,
};

export const productsReducer = createReducer(
  initialState,
  on(ProductsActions.load, state => ({ ...state, loading: true, error: null })),
  on(ProductsActions.loadSuccess, (state, { products }) => ({ ...state, products, loading: false })),
  on(ProductsActions.loadFailure, (state, { error }) => ({ ...state, loading: false, error })),
  on(ProductsActions.select, (state, { id }) => ({ ...state, selectedId: id })),
  on(ProductsActions.add, (state, { product }) => ({ ...state, products: [...state.products, product] })),
);
```

Reducer rules: pure, no HTTP, no `Date.now()`/random inside (pass them in the action), no mutation, always return a new object when something changed.

---

## 12. NgRx Selectors and createFeature

### Selectors

Selectors are memoized: they recompute only when their inputs change, so they are cheap to call in templates.

```ts
import { createFeatureSelector, createSelector } from '@ngrx/store';

const selectProductsState = createFeatureSelector<ProductsState>('products');

export const selectAllProducts = createSelector(selectProductsState, s => s.products);
export const selectProductsLoading = createSelector(selectProductsState, s => s.loading);
export const selectSelectedId = createSelector(selectProductsState, s => s.selectedId);

export const selectSelectedProduct = createSelector(
  selectAllProducts,
  selectSelectedId,
  (products, id) => products.find(p => p.id === id) ?? null,
);
```

Use a selector in a component:

```ts
@Component({ /* ... */ })
export class ProductsPage {
  private store = inject(Store);
  products = this.store.selectSignal(selectAllProducts);   // Signal<Product[]>
  loading$ = this.store.select(selectProductsLoading);     // Observable<boolean>
}
```

`store.selectSignal(selector)` returns a signal (preferred in modern apps); `store.select(selector)` returns an Observable.

### createFeature

`createFeature` bundles the feature name, the reducer, and **auto-generated selectors** for every state property, which removes most selector boilerplate:

```ts
import { createFeature, createReducer, createSelector, on } from '@ngrx/store';

export const productsFeature = createFeature({
  name: 'products',
  reducer: createReducer(
    initialState,
    on(ProductsActions.load, state => ({ ...state, loading: true })),
    on(ProductsActions.loadSuccess, (state, { products }) => ({ ...state, products, loading: false })),
    on(ProductsActions.select, (state, { id }) => ({ ...state, selectedId: id })),
  ),
  extraSelectors: ({ selectProducts, selectSelectedId }) => ({
    selectSelected: createSelector(selectProducts, selectSelectedId,
      (products, id) => products.find(p => p.id === id) ?? null),
  }),
});

export const {
  name,                      // 'products'
  reducer,
  selectProductsState,       // feature selector
  selectProducts,            // generated from state.products
  selectLoading,             // generated
  selectSelectedId,
  selectSelected,            // extra
} = productsFeature;
```

Register with `provideState(productsFeature)`. A limitation to remember: if the state has an optional property, `createFeature` does not generate nested selectors for it; avoid optional top-level keys (use `null`).

### Composite view models

```ts
export const selectProductsVm = createSelector(
  productsFeature.selectProducts,
  productsFeature.selectLoading,
  productsFeature.selectSelected,
  (products, loading, selected) => ({ products, loading, selected }),
);
```

Components then read one `vm` signal.

---

## 13. NgRx Effects

Effects isolate side effects. They listen to the action stream (`Actions`), perform async work, and emit new actions.

```ts
import { Actions, createEffect, ofType } from '@ngrx/effects';
import { catchError, exhaustMap, map, of, tap } from 'rxjs';

@Injectable()
export class ProductsEffects {
  private actions$ = inject(Actions);
  private api = inject(ProductApi);

  load$ = createEffect(() =>
    this.actions$.pipe(
      ofType(ProductsActions.load),
      exhaustMap(() =>
        this.api.list().pipe(
          map(products => ProductsActions.loadSuccess({ products })),
          catchError(err => of(ProductsActions.loadFailure({ error: String(err.message ?? err) }))),
        ),
      ),
    ),
  );

  // an effect that does not dispatch
  logFailure$ = createEffect(
    () => this.actions$.pipe(
      ofType(ProductsActions.loadFailure),
      tap(({ error }) => console.error(error)),
    ),
    { dispatch: false },
  );
}
```

Functional effects (recommended in newer NgRx) are plain exported constants, which makes them easy to test and tree-shake:

```ts
export const loadProducts = createEffect(
  (actions$ = inject(Actions), api = inject(ProductApi)) =>
    actions$.pipe(
      ofType(ProductsActions.load),
      exhaustMap(() => api.list().pipe(
        map(products => ProductsActions.loadSuccess({ products })),
        catchError(error => of(ProductsActions.loadFailure({ error: String(error) }))),
      )),
    ),
  { functional: true },
);
// provideEffects({ loadProducts })
```

### Choosing the flattening operator

| Operator | Behaviour | Typical use |
| --- | --- | --- |
| `switchMap` | Cancels the previous inner stream | Search, load by id (latest wins) |
| `concatMap` | Queues, runs in order | Saves where order matters |
| `mergeMap` | Parallel | Independent operations |
| `exhaustMap` | Ignores new while busy | Login, submit buttons, refresh |

### Important rules

- **Always catch errors inside the inner pipe.** If an error reaches the outer stream the effect completes and never handles actions again (NgRx resubscribes a limited number of times by default, but do not rely on it).
- `tapResponse` and `mapResponse` from `@ngrx/operators` combine `map` and `catchError` handling in one operator.
- Use `concatLatestFrom` (from `@ngrx/operators`) to read the current store state inside an effect: `concatLatestFrom(() => this.store.select(selectCart))`. Do not use `withLatestFrom(store)` for state that may be stale on subscription.
- Effects start when registered with `provideEffects`. Lifecycle hooks: `OnInitEffects` can dispatch an action when effects start.

---

## 14. NgRx Entity, Router Store and Devtools

### @ngrx/entity

Entity adapters manage collections normalized as `{ ids: [], entities: { [id]: T } }` with ready-made reducers operations and selectors (O(1) lookups, no `find` over arrays).

```ts
import { createEntityAdapter, EntityAdapter, EntityState } from '@ngrx/entity';

export interface ProductsState extends EntityState<Product> {
  loading: boolean;
  selectedId: string | null;
}

export const adapter: EntityAdapter<Product> = createEntityAdapter<Product>({
  selectId: p => p.id,
  sortComparer: (a, b) => a.name.localeCompare(b.name),
});

const initialState: ProductsState = adapter.getInitialState({ loading: false, selectedId: null });

export const productsFeature = createFeature({
  name: 'products',
  reducer: createReducer(
    initialState,
    on(ProductsActions.loadSuccess, (s, { products }) => adapter.setAll(products, { ...s, loading: false })),
    on(ProductsActions.add, (s, { product }) => adapter.addOne(product, s)),
    on(ProductsActions.update, (s, { id, changes }) => adapter.updateOne({ id, changes }, s)),
    on(ProductsActions.remove, (s, { id }) => adapter.removeOne(id, s)),
  ),
  extraSelectors: ({ selectProductsState }) => ({
    ...adapter.getSelectors(selectProductsState), // selectAll, selectEntities, selectIds, selectTotal
  }),
});
```

Adapter methods: `addOne/addMany`, `setOne/setAll/setMany`, `upsertOne/upsertMany`, `updateOne/updateMany`, `removeOne/removeMany/removeAll`, `mapOne/map`.

### @ngrx/router-store

Connects the Angular router to the store so route params, query params and URL are available as selectors:

```ts
import { getRouterSelectors } from '@ngrx/router-store';

export const {
  selectCurrentRoute, selectRouteParams, selectRouteParam, selectQueryParams, selectUrl,
} = getRouterSelectors();

export const selectProductFromRoute = createSelector(
  selectRouteParam('id'), productsFeature.selectEntities,
  (id, entities) => (id ? entities[id] : undefined),
);
```

This lets you derive "selected product" from the URL, keeping the URL as the single source of truth for selection.

### Store Devtools

`provideStoreDevtools()` connects to the Redux DevTools browser extension: you can inspect every action, see state diffs, time travel, skip actions and replay. Restrict in production with `logOnly: !isDevMode()` or omit it from production builds. Do not store secrets in state when devtools are enabled.

### Meta-reducers and runtime checks

```ts
export function logger(reducer: ActionReducer<any>): ActionReducer<any> {
  return (state, action) => {
    const next = reducer(state, action);
    console.log(action.type, next);
    return next;
  };
}
provideStore(reducers, { metaReducers: [logger] });
```

Meta-reducers wrap all reducers (logging, persistence to localStorage, "reset on logout").

---

## 15. NgRx SignalStore

**NgRx SignalStore** (`@ngrx/signals`) is a lighter, signal-based store with much less boilerplate than the classic Store: no actions, reducers or selectors. State is a set of signals; methods update it. It is a first-class recommendation for new code and can be used locally (per component) or globally.

```bash
ng add @ngrx/signals@latest
```

```ts
import { computed, inject } from '@angular/core';
import {
  patchState, signalStore, withComputed, withHooks, withMethods, withState,
} from '@ngrx/signals';

type Filter = 'all' | 'open' | 'done';

interface TodosState {
  todos: { id: number; title: string; done: boolean }[];
  filter: Filter;
}

const initialState: TodosState = { todos: [], filter: 'all' };

export const TodosStore = signalStore(
  { providedIn: 'root' },

  withState(initialState),

  withComputed(({ todos, filter }) => ({
    visible: computed(() => {
      const f = filter();
      return f === 'all' ? todos() : todos().filter(t => (f === 'done' ? t.done : !t.done));
    }),
    remaining: computed(() => todos().filter(t => !t.done).length),
  })),

  withMethods(store => ({
    add(title: string) {
      patchState(store, s => ({
        todos: [...s.todos, { id: Date.now(), title, done: false }],
      }));
    },
    toggle(id: number) {
      patchState(store, s => ({
        todos: s.todos.map(t => (t.id === id ? { ...t, done: !t.done } : t)),
      }));
    },
    setFilter(filter: Filter) { patchState(store, { filter }); },
  })),

  withHooks({
    onInit(store) { console.log('store created', store.todos().length); },
    onDestroy() { /* cleanup */ },
  }),
);
```

Usage:

```ts
@Component({
  selector: 'app-todos',
  providers: [],                         // root-provided above; or provide per component
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <p>{{ store.remaining() }} left</p>
    @for (t of store.visible(); track t.id) {
      <li (click)="store.toggle(t.id)">{{ t.title }}</li>
    }
  `,
})
export class TodosComponent {
  protected readonly store = inject(TodosStore);
}
```

What `signalStore` produces: an injectable class whose instance exposes
- each top-level state property as a **signal** (`store.todos()`, `store.filter()`),
- computed signals from `withComputed`,
- methods from `withMethods`,
- plus the store itself is a "state source" you can pass to `patchState`.

### Building blocks

| Feature | Purpose |
| --- | --- |
| `withState(initial)` | Declares state; each root property becomes a signal. Accepts a factory function too. |
| `withComputed(fn)` | Derived signals from state and other computed. |
| `withMethods(fn)` | Methods: state updates, async operations. Receives the store (state, computed, previous methods) so you can `inject()` services in the factory. |
| `withHooks({ onInit, onDestroy })` | Lifecycle; `onInit` runs when the store is instantiated (good for initial load or syncing from signals). |
| `withLinkedState(fn)` | Derived but writable state (like `linkedSignal`); available in recent versions. |
| `withProps(fn)` | Add arbitrary properties (observables, injected services, resources) to the store. |
| `signalStoreFeature(...)` | Reusable bundle of features (shared across stores). |
| `withFeature(fn)` | Parameterise a feature from the existing store. |
| `signalState(initial)` | A lighter, standalone state container (no methods builder) for use inside a component. |
| `patchState(store, partialOrUpdater)` | The only (public) way to change state; accepts partial objects or updater functions. |

(`withLinkedState`, `withProps`, `withFeature`, `signalMethod`, `deepComputed`, `watchState` are in the `@ngrx/signals` 22.0.1 export list that I inspected.)

### Encapsulation

By default the state is **protected**: `patchState(store, ...)` works only inside the store; from outside the code, writing state is a type error. This enforces that mutations go through methods. For tests there is `unprotected()` (from `@ngrx/signals/testing`).

### State immutability and deep signals

State properties that are objects become **deep signals**: `store.user.name()` is a signal for a nested property, created lazily. The store state is a single root `WritableStateSource`.

### Providing scopes

```ts
signalStore({ providedIn: 'root' }, ...)  // global singleton

// or no providedIn: provide where needed
@Component({ providers: [TodosStore] })   // one instance per component
```

---

## 16. SignalStore Entities, rxMethod and Features

### Async methods with rxMethod

`rxMethod` (from `@ngrx/signals/rxjs-interop`) creates a method that accepts a value, a signal or an Observable and runs an RxJS pipeline each time. It handles subscriptions and cleanup, and a signal argument re-triggers it whenever the signal changes.

```ts
import { rxMethod } from '@ngrx/signals/rxjs-interop';
import { tapResponse } from '@ngrx/operators';
import { debounceTime, distinctUntilChanged, pipe, switchMap, tap } from 'rxjs';

type SearchState = { query: string; results: Product[]; loading: boolean; error: string | null };

export const SearchStore = signalStore(
  withState<SearchState>({ query: '', results: [], loading: false, error: null }),
  withMethods((store, api = inject(ProductApi)) => ({
    setQuery(query: string) { patchState(store, { query }); },

    search: rxMethod<string>(
      pipe(
        debounceTime(300),
        distinctUntilChanged(),
        tap(() => patchState(store, { loading: true, error: null })),
        switchMap(q => api.search(q).pipe(
          tapResponse({
            next: results => patchState(store, { results, loading: false }),
            error: (e: Error) => patchState(store, { error: e.message, loading: false }),
          }),
        )),
      ),
    ),
  })),
  withHooks({
    onInit(store) {
      store.search(store.query);   // pass a signal: re-runs whenever query() changes
    },
  }),
);
```

Calling `store.search('shoes')` runs once; `store.search(store.query)` links the pipeline to the signal for the store's lifetime (the subscription ends when the store is destroyed, or when you call the returned `unsubscribe`).

### Entities

`withEntities` (from `@ngrx/signals/entities`) gives normalized collections with updater functions you pass to `patchState`:

```ts
import {
  addEntity, removeEntity, setAllEntities, updateEntity, withEntities,
} from '@ngrx/signals/entities';

export const ProductsStore = signalStore(
  { providedIn: 'root' },
  withEntities<Product>(),
  withState({ loading: false }),
  withMethods((store, api = inject(ProductApi)) => ({
    async load() {
      patchState(store, { loading: true });
      const products = await firstValueFrom(api.list());
      patchState(store, setAllEntities(products), { loading: false });
    },
    add(p: Product) { patchState(store, addEntity(p)); },
    rename(id: string, name: string) { patchState(store, updateEntity({ id, changes: { name } })); },
    remove(id: string) { patchState(store, removeEntity(id)); },
  })),
);
// store.entities()  -> Product[]       store.entityMap() -> Record<id, Product>     store.ids()
```

Other updaters exported: `addEntities`, `prependEntity`, `setEntity`, `setEntities`, `upsertEntity`, `upsertEntities`, `updateEntities`, `updateAllEntities`, `removeEntities`, `removeAllEntities`. Use `entityConfig({ entity, collection, selectId })` for named collections and custom ids.

### Reusable store features

```ts
import { signalStoreFeature, type } from '@ngrx/signals';

export function withRequestStatus() {
  return signalStoreFeature(
    withState<{ status: 'idle' | 'loading' | 'error' }>({ status: 'idle' }),
    withComputed(({ status }) => ({
      isLoading: computed(() => status() === 'loading'),
    })),
  );
}

export const OrdersStore = signalStore(
  withState({ orders: [] as Order[] }),
  withRequestStatus(),            // shared behaviour mixed in
);
```

### Newer: events and resources (check docs for your exact version)

The 22.0.1 package has two extra entry points that I confirmed exist but did not exercise:

- `@ngrx/signals/events` exports `event`, `eventGroup`, `injectDispatch`, `withReducer`, `withEventHandlers`, `Events`, `Dispatcher`, `on`. It brings Redux-style events (dispatch events, reducers and handlers inside the SignalStore) for teams that want the architecture of Store with the ergonomics of SignalStore.
- `@ngrx/signals/resource` exports helpers such as `withPreviousValueOnLoading` and `extendResource` that adapt Angular `resource()`.

Treat these as newer APIs and read the NgRx docs for the current signatures.

---

## 17. Other Libraries NGXS and Akita

| Library | Idea | Status note |
| --- | --- | --- |
| **NGXS** | Class and decorator based (`@State`, `@Action`, `@Selector`) with less boilerplate than classic NgRx Store. | Maintained community library. Familiar if you like OOP style. |
| **Akita** | Entity stores and queries with simple services (`EntityStore`, `Query`). | Effectively in maintenance mode by its authors; avoid for new projects. (From my knowledge, not re-verified.) |
| **@ngneat/elf** | Small functional store with RxJS. | Alternative lightweight option. |
| **TanStack Query** | Server-state cache (queries, mutations). | Pairs well with plain signals for client state. |

Legacy codebases may contain these. Concepts map across: store, actions or methods, selectors or queries, effects or services.

---

## 18. Choosing What to Use

```
Is the state used by only one component?
  yes -> signal / computed / linkedSignal in the component
  no  ->
   Is it server data?
     yes -> resource/httpResource, TanStack Query, or the store's async methods
   Is it navigation-like (page, filter, selected id)?
     yes -> router (params / query params)
   Is it form input?
     yes -> Angular forms
   Shared across a few components in one feature?
     yes -> a service with signals (or a feature SignalStore)
   Large app, many features, strict conventions, time-travel debugging, audit of every change?
     yes -> NgRx Store (+ Effects, Entity, Router Store, Devtools)
```

| Need | Pick |
| --- | --- |
| Simple shared state | Service with signals |
| Moderate/complex feature state, async methods, minimal boilerplate | NgRx SignalStore |
| Large team, strict unidirectional flow, event log, devtools time travel, many cross-feature reactions | NgRx Store |
| Event-heavy streams | RxJS in services (BehaviorSubject/Subject) + `toSignal` |
| Server caching, refetching | `httpResource`/TanStack Query |

Cost of a global store: indirection (action, reducer, selector, effect for one change), more files, learning curve. Benefits: predictability, traceability, testability, devtools. A pragmatic path: start with signal services, move a feature to SignalStore when it gets complex, adopt NgRx Store only if you need its guarantees.

---

## 19. Testing State

### Service with signals

Plain unit tests with no TestBed complexity:

```ts
describe('CartStore', () => {
  let store: CartStore;
  beforeEach(() => {
    TestBed.configureTestingModule({});
    store = TestBed.inject(CartStore);
  });

  it('adds items and computes the total', () => {
    store.add({ id: 1, name: 'Pen', price: 2 });
    store.add({ id: 1, name: 'Pen', price: 2 });
    expect(store.count()).toBe(2);
    expect(store.total()).toBe(4);
  });
});
```

### Reducers are pure functions

```ts
it('stores products on load success', () => {
  const state = productsReducer(initialState, ProductsActions.loadSuccess({ products: [p1] }));
  expect(state.products).toEqual([p1]);
  expect(state.loading).toBe(false);
});
```

### Selectors: use `projector`

```ts
expect(selectSelectedProduct.projector([p1, p2], 'b')).toEqual(p2);
```

### Effects

```ts
it('maps load to loadSuccess', () => {
  const actions$ = of(ProductsActions.load());
  const api = { list: () => of([p1]) } as unknown as ProductApi;
  const results: Action[] = [];
  loadProducts(actions$, api).subscribe(a => results.push(a));
  expect(results).toEqual([ProductsActions.loadSuccess({ products: [p1] })]);
});
```

For class effects use `provideMockActions(() => actions$)` from `@ngrx/effects/testing` and `provideMockStore({ initialState, selectors: [...] })` from `@ngrx/store/testing` in components.

### SignalStore

```ts
import { unprotected } from '@ngrx/signals/testing';

it('filters visible todos', () => {
  const store = TestBed.inject(TodosStore);
  patchState(unprotected(store), { todos: [{ id: 1, title: 'a', done: true }], filter: 'open' });
  expect(store.visible()).toEqual([]);
});
```

`unprotected()` lets tests write the state directly. For `rxMethod` with timers, use fake timers and `TestBed.tick()`/`flushEffects` style flushing as appropriate for your version.

### Component with a mocked store

Prefer testing components against a facade or a SignalStore stub (`{ provide: TodosStore, useValue: { visible: signal([...]), toggle: jasmine.createSpy() } }`) so UI tests do not need the real state layer. See `17-angular-testing.md`.

---

## 20. Anti-Patterns and Common Mistakes

| Anti-pattern | Why it hurts | Fix |
| --- | --- | --- |
| Everything in the global store, including form fields and UI toggles | Boilerplate, unrelated re-renders, stale copies | Keep local/URL/form state where it belongs |
| Mutating state (`push`, `obj.x = ...`) | OnPush and signals do not update; NgRx strict checks throw | Immutable updates |
| Two sources of truth (component copy plus store) | Divergence bugs | Derive with `computed`/selectors |
| Subscribing in components and assigning to fields | Leaks, OnPush staleness | `async` pipe, `toSignal` |
| Nested subscribes | Callback hell, leaks | Flattening operators (`switchMap` etc.) |
| Effects without `catchError` inside the inner pipe | Effect dies after first error | Catch in the inner observable |
| Side effects in reducers or `computed` | Unpredictable, untestable | Effects/methods for side effects |
| Dispatching an action just to trigger another (action chains) | Hard-to-follow flow | Name actions as events and let multiple effects/reducers react |
| Selectors that return new objects/arrays every call without memoization | Re-renders every time | `createSelector`, `computed` |
| Over-exposing writable signals from services | Anyone can mutate | `asReadonly()` plus methods |
| Overusing `effect()` to sync signals | Extra renders, loops | `computed` / `linkedSignal` |
| Global singleton for per-instance state (e.g. one store for many table instances) | Instances share state | Provide the store at component/route level |
| Persisting everything to `localStorage` blindly | Large, stale, sensitive data | Persist deliberately, version the schema |
| Huge monolithic state with unrelated slices in one reducer | Hard to maintain | Feature slices (`createFeature`) |

### Gotchas

- `patchState` shallow-merges the root properties you pass; nested objects are replaced, not merged.
- `store.select(...)` Observables emit the current value on subscribe; `selectSignal` always has a value synchronously.
- The root-level `provideStore()` is needed once; `provideState()` adds feature slices lazily and the feature name must match the selector key.
- State must be serializable in NgRx Store (strict serializability check warns on class instances, functions, Dates in state).
- A `SignalStore` with `providedIn: 'root'` lives for the whole app; resetting it on logout needs an explicit method (`patchState(store, initialState)`).

---

## Quick Cheat Sheet

```
Local state:      signal() / computed() / linkedSignal()
Shared state:     @Injectable({ providedIn: 'root' }) with private signal + asReadonly() + methods
RxJS state:       BehaviorSubject + map/distinctUntilChanged + async pipe or toSignal
Server state:     httpResource / resource / HttpClient (+ shareReplay) / TanStack Query
URL state:        router params/query (withComponentInputBinding -> inputs)
Form state:       reactive forms (submit -> store)
Immutability:     [...arr], { ...obj }, update(), never mutate

NgRx Store:
  action   createActionGroup({ source, events })
  reducer  createReducer(initial, on(action, (state, payload) => newState))
  select   createSelector(...) | createFeature({ name, reducer, extraSelectors })
  effect   createEffect(() => actions$.pipe(ofType(a), exhaustMap(...)))
  setup    provideStore(), provideState(feature), provideEffects(), provideStoreDevtools()
  read     store.selectSignal(sel) | store.select(sel) | store.dispatch(action)
  entity   createEntityAdapter -> addOne/setAll/updateOne/removeOne + getSelectors()

NgRx SignalStore:
  signalStore({ providedIn: 'root' },
    withState(init), withComputed(...), withMethods(...), withHooks({ onInit }),
    withEntities<T>())
  patchState(store, partial | updaterFn)   rxMethod<T>(pipe(...))
  testing: unprotected(store) from '@ngrx/signals/testing'

Pick: component signal -> signal service -> SignalStore -> NgRx Store
```

---

## Practice Questions

**1. Classify these pieces of state and say where each should live: dropdown open flag, current page of a table, list of orders from an API, text typed in a login form, cart contents used in header and checkout.**

<details>
<summary>Answer</summary>

Dropdown open flag: local signal in the component. Current page: URL query parameter (router). Orders from an API: server state (`resource`/`httpResource`, HttpClient with caching, or a store's async method). Login form text: the form model (reactive form). Cart contents: shared client state in a signal service or SignalStore.

</details>

**2. Why should a service expose `asReadonly()` signals and methods instead of the writable signal?**

<details>
<summary>Answer</summary>

It keeps all mutations inside the service, so state changes are traceable and invariants are enforced in one place. Consumers can read but cannot call `set`/`update`, which avoids scattered writes and inconsistent state.

</details>

**3. What is a BehaviorSubject and how do you render it in an OnPush component?**

<details>
<summary>Answer</summary>

A BehaviorSubject is an Observable that holds the current value and emits it immediately to new subscribers. In an OnPush template use the `async` pipe (it calls `markForCheck` on each emission and unsubscribes automatically), or convert it with `toSignal(subject$, { initialValue })` and read the signal.

</details>

**4. Describe the NgRx Store data flow and the role of each piece.**

<details>
<summary>Answer</summary>

A component dispatches an action (event description). Reducers, which are pure functions, compute a new state from the current state and the action. Selectors read and derive memoized slices of state for components. Effects listen to actions, perform side effects such as HTTP calls, and dispatch result actions that the reducers handle. The Store holds the single immutable state tree.

</details>

**5. What does `createFeature` give you beyond `createReducer`?**

<details>
<summary>Answer</summary>

It bundles the feature name and reducer and auto-generates the feature selector plus one selector for each top-level state property (`selectProducts`, `selectLoading`, ...), and lets you add `extraSelectors`. It removes most manual `createFeatureSelector`/`createSelector` boilerplate. Register it with `provideState(feature)`.

</details>

**6. In an NgRx effect, why must `catchError` be placed in the inner observable, and which flattening operator suits a "submit" button versus a typeahead search?**

<details>
<summary>Answer</summary>

If an error propagates to the outer stream the effect stream terminates and the effect stops reacting to actions. Catching inside the inner pipe turns the error into a failure action and keeps the effect alive. Use `exhaustMap` for submit-like operations (ignore new requests while busy) and `switchMap` for typeahead (cancel the previous request, latest wins).

</details>

**7. Show the minimal structure of an NgRx SignalStore with state, a computed value and a method, and explain how state is updated.**

<details>
<summary>Answer</summary>

```ts
export const CounterStore = signalStore(
  { providedIn: 'root' },
  withState({ count: 0 }),
  withComputed(({ count }) => ({ double: computed(() => count() * 2) })),
  withMethods(store => ({
    inc() { patchState(store, s => ({ count: s.count + 1 })); },
  })),
);
```

State properties become signals (`store.count()`), computed values come from `withComputed`, and state changes only through `patchState` (by default allowed only inside the store), which shallow-merges the given partial or updater result.

</details>

**8. What is `rxMethod` for, and what can you pass to the generated method?**

<details>
<summary>Answer</summary>

`rxMethod` defines a method backed by an RxJS pipeline (debounce, `switchMap`, HTTP) that manages its own subscription and cleanup with the store's lifetime. You can call it with a plain value, an Observable, or a signal; a signal argument makes the pipeline re-run whenever the signal changes.

</details>

**9. When is NgRx Store a better choice than a SignalStore or a signal service, and when is it overkill?**

<details>
<summary>Answer</summary>

It fits large apps with many teams and cross-feature reactions that need strict unidirectional flow, a logged event history, devtools time travel and highly standardized structure. It is overkill for small or medium apps where the indirection (action, reducer, selector, effect per change) outweighs the benefits; a signal service or SignalStore gives most of the value with far less code.

</details>

**10. Name three anti-patterns in state management and how to fix each.**

<details>
<summary>Answer</summary>

(1) Mutating arrays/objects in place, which breaks signals, OnPush and NgRx checks: use immutable updates. (2) Keeping duplicate copies of the same data in a component and a store: keep one source of truth and derive with `computed` or selectors. (3) Putting form fields, URL-like state or server cache in a global store without need: keep form state in forms, URL state in the router, and server state in a data-fetching layer. Others: effects without inner `catchError`, writable signals exposed publicly, `effect()` used to sync signals.

</details>
