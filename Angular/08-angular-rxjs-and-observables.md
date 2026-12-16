# Angular RxJS and Observables

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Streams and Why Angular Uses RxJS](#1-streams-and-why-angular-uses-rxjs)
2. [Observable vs Promise](#2-observable-vs-promise)
3. [Creating Observables](#3-creating-observables)
4. [Subscribing and Unsubscribing](#4-subscribing-and-unsubscribing)
5. [Pipeable Operators and pipe](#5-pipeable-operators-and-pipe)
6. [Transformation Filtering and Utility Operators](#6-transformation-filtering-and-utility-operators)
7. [Flattening Operators switchMap mergeMap concatMap exhaustMap](#7-flattening-operators-switchmap-mergemap-concatmap-exhaustmap)
8. [Combination Operators](#8-combination-operators)
9. [Accumulating Operators scan and reduce](#9-accumulating-operators-scan-and-reduce)
10. [Error Handling catchError retry and finalize](#10-error-handling-catcherror-retry-and-finalize)
11. [Subjects](#11-subjects)
12. [Hot vs Cold and Multicasting with share and shareReplay](#12-hot-vs-cold-and-multicasting-with-share-and-sharereplay)
13. [Async Pipe and Angular APIs That Return Observables](#13-async-pipe-and-angular-apis-that-return-observables)
14. [Memory Leaks and How to Avoid Them](#14-memory-leaks-and-how-to-avoid-them)
15. [RxJS and Signals Interop](#15-rxjs-and-signals-interop)
16. [Common Patterns](#16-common-patterns)
17. [Testing and Marble Testing](#17-testing-and-marble-testing)
18. [RxJS Version Notes](#18-rxjs-version-notes)
19. [Common Mistakes](#19-common-mistakes)
20. [Quick Cheat Sheet](#quick-cheat-sheet)
21. [Practice Questions](#practice-questions)

---

## 1. Streams and Why Angular Uses RxJS

A **stream** is a sequence of values that arrive over time: mouse clicks, keystrokes, HTTP responses, WebSocket messages, router events, timer ticks. **RxJS** (Reactive Extensions for JavaScript) models streams as **Observables** and gives you a large toolbox of **operators** to transform, combine, and control them.

```
time ---------------------------------------------->
clicks:   --c----c--c-------c------------------------
map(()=>1):--1----1--1-------1-----------------------
scan(+):  --1----2--3-------4-----------------------
```

Angular is built on RxJS in several places:

- `HttpClient` methods return Observables.
- Router events (`router.events`), `ActivatedRoute.paramMap`, `queryParams`.
- Reactive forms `valueChanges` and `statusChanges`.
- The `async` pipe.
- `EventEmitter` extends `Subject`.
- Many third-party libraries (NgRx, websockets).

Current status: RxJS is still a first-class part of Angular, but not mandatory for everything. **Signals** now handle most synchronous UI state, and `resource`/`httpResource` cover many fetch cases. RxJS remains the right tool for event streams, timing (debounce, throttle, polling), cancellation, complex async composition, and anything built on `HttpClient` with interceptors. Section 15 covers how they combine.

The Angular package set pins a compatible RxJS (`rxjs` 7.x as of the check I did: latest version 7.8.2). Import everything from `'rxjs'` (creation functions, Subjects) and `'rxjs/operators'` or, since 7.2, also from `'rxjs'` directly (operators).

---

## 2. Observable vs Promise

| | Promise | Observable |
|---|---|---|
| Values | exactly one (or an error) | zero, one, or many over time |
| Execution | **eager**: starts when created | **lazy**: nothing happens until `subscribe` |
| Cancellation | not built in (use `AbortController`) | `unsubscribe()` |
| Reuse | one result, cached | each subscription re-runs the producer (cold) |
| Operators | `then/catch/finally` | 100+ operators |
| Sync/async | always async delivery | can be synchronous or asynchronous |
| Retry | manual | `retry` operator |
| Interop | `await` | `firstValueFrom` / `lastValueFrom` |

```ts
const p = new Promise<number>(resolve => { console.log('promise runs now'); resolve(1); });
const o = new Observable<number>(sub => { console.log('observable runs on subscribe'); sub.next(1); sub.complete(); });
// "promise runs now" prints immediately, the observable logs nothing yet
o.subscribe(v => console.log(v));   // now it logs and emits
```

### Converting

```ts
import { firstValueFrom, lastValueFrom, from } from 'rxjs';

const user = await firstValueFrom(this.http.get<User>('/api/me'));   // first emission then unsubscribes
const last = await lastValueFrom(stream$);                           // waits for completion
const obs$ = from(fetch('/api').then(r => r.json()));                // promise -> observable
```

`firstValueFrom` rejects with `EmptyError` if the observable completes without emitting; pass `{ defaultValue }` to avoid that. `toPromise()` is **deprecated** (removed in RxJS 8): use `firstValueFrom` or `lastValueFrom`.

### Observer contract

An observable can emit any number of `next` values, then **either** `error` **or** `complete` (never both, and nothing after).

```ts
interface Observer<T> {
  next: (value: T) => void;
  error: (err: unknown) => void;
  complete: () => void;
}
```

---

## 3. Creating Observables

### Constructing manually

```ts
import { Observable } from 'rxjs';

const hello$ = new Observable<string>(subscriber => {
  subscriber.next('Hello');
  subscriber.next('World');
  subscriber.complete();
  // return a teardown function for cleanup
  return () => console.log('cleaned up');
});
```

### Creation functions

| Function | Emits | Example |
|---|---|---|
| `of(a, b, c)` | the listed values, then completes | `of(1, 2, 3)` |
| `from(iterable \| promise \| array \| observable)` | items of the source | `from([1, 2, 3])`, `from(fetch(url))` |
| `interval(ms)` | 0, 1, 2, ... every `ms`, never completes | `interval(1000)` |
| `timer(delay, period?)` | one value after `delay`, or repeating after | `timer(2000)`, `timer(0, 5000)` |
| `fromEvent(target, name)` | DOM or Node events | `fromEvent(button, 'click')` |
| `range(start, count)` | consecutive numbers | `range(1, 5)` |
| `defer(() => obs)` | creates a fresh observable per subscriber | see below |
| `EMPTY` | completes immediately, no values | |
| `NEVER` | never emits or completes | |
| `throwError(() => err)` | errors immediately | `throwError(() => new Error('x'))` |
| `fromFetch` (`rxjs/fetch`) | wraps `fetch` with cancellation | |
| `ajax` (`rxjs/ajax`) | XHR-based HTTP | `ajax.getJSON('/api')` |
| `generate`, `iif`, `bindCallback`, `bindNodeCallback` | specialised | |

```ts
import { of, from, interval, timer, fromEvent, defer, EMPTY, throwError } from 'rxjs';
import { ajax } from 'rxjs/ajax';

of(1, 2, 3).subscribe(console.log);                 // 1 2 3
from([10, 20]).subscribe(console.log);              // 10 20
timer(3000).subscribe(() => console.log('3s later'));
fromEvent<MouseEvent>(document, 'click').subscribe(e => console.log(e.clientX));
ajax.getJSON<User[]>('/api/users').subscribe(users => console.log(users));
```

### defer: lazy and per-subscriber

`from(promise)` captures a promise that is **already running**. If you want each subscriber to trigger a new call, wrap the creation in `defer`:

```ts
const now$ = defer(() => of(Date.now()));     // a new timestamp per subscription
const data$ = defer(() => fetch('/api').then(r => r.json()));   // new request per subscription
```

### Inside Angular

```ts
this.http.get<User[]>('/api/users');          // cold: no request until subscribed
this.route.paramMap;                           // BehaviorSubject-like, emits current value on subscribe
this.form.controls.name.valueChanges;          // emits on every change
```

Note: `HttpClient` observables emit once and complete, so they usually need no manual unsubscribe, but you should still guard against late callbacks for destroyed components (section 14).

---

## 4. Subscribing and Unsubscribing

```ts
const sub = interval(1000).subscribe({
  next: v => console.log(v),
  error: err => console.error(err),
  complete: () => console.log('done'),
});

// later
sub.unsubscribe();     // stops the interval and runs teardown
```

Short forms: `subscribe(fn)` (next only; the callback-style with separate error and complete arguments is deprecated in favor of the observer object).

### Subscription objects can be grouped

```ts
const all = new Subscription();
all.add(a$.subscribe());
all.add(b$.subscribe());
all.unsubscribe();       // cleans both
```

### Automatic completion

A source that completes (`of`, `HttpClient`, `take(n)`, `first()`) releases its subscription by itself. **Infinite** sources (`interval`, `fromEvent`, `Subject`s, `valueChanges`, `router.events`) never complete, so you must end them yourself.

### Ways to end a subscription in Angular

| Technique | Use |
|---|---|
| `async` pipe in the template | automatic subscribe/unsubscribe, best default |
| `takeUntilDestroyed()` | modern way in code (Angular 16+, stable) |
| `toSignal()` | converts and unsubscribes automatically |
| `take(1)` / `first()` | known finite interactions |
| `takeUntil(destroy$)` | classic pattern with a `Subject` |
| manual `Subscription.unsubscribe()` in `ngOnDestroy` | works, verbose |

```ts
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

@Component({ /* ... */ })
export class TickerComponent {
  private destroyRef = inject(DestroyRef);

  constructor() {
    // in an injection context: no argument needed
    interval(1000).pipe(takeUntilDestroyed()).subscribe(n => this.ticks.set(n));
  }

  start() {
    // outside the constructor, pass the DestroyRef
    interval(500).pipe(takeUntilDestroyed(this.destroyRef)).subscribe(...);
  }
  ticks = signal(0);
}
```

Classic pattern (still common in older code):

```ts
private destroy$ = new Subject<void>();
ngOnInit() { source$.pipe(takeUntil(this.destroy$)).subscribe(...); }
ngOnDestroy() { this.destroy$.next(); this.destroy$.complete(); }
```

Rule: place `takeUntil` / `takeUntilDestroyed` **last** in the pipe (or at least after operators that subscribe to inner observables like `switchMap`), otherwise inner subscriptions may leak.

---

## 5. Pipeable Operators and pipe

An **operator** is a function that takes an observable and returns another observable. `pipe` chains them left to right.

```ts
import { of } from 'rxjs';
import { map, filter } from 'rxjs/operators';   // or from 'rxjs' in 7.2+

of(1, 2, 3, 4, 5)
  .pipe(
    filter(n => n % 2 === 1),
    map(n => n * 10),
  )
  .subscribe(console.log);     // 10 30 50
```

Properties:

- Operators are **pure and lazy**: `pipe` returns a new observable; nothing runs until `subscribe`.
- The original observable is untouched, so you can reuse it.
- You can write your own operator:

```ts
function pluck<T, K extends keyof T>(key: K) {
  return (source: Observable<T>) => source.pipe(map(v => v[key]));
}
```

- A `tap` operator is for side effects only (logging, setting a flag), not for changing values.

### Marble diagram notation (used below)

```
--a--b--c--|        a, b, c = values, - = time, | = complete, # = error
```

---

## 6. Transformation Filtering and Utility Operators

### Transformation

```ts
map(x => x * 2)                       // transform each value
pluck / map(u => u.name)              // pluck is removed in v8: use map
tap(x => console.log(x))              // side effect, values unchanged
```

### Filtering

| Operator | Behavior |
|---|---|
| `filter(pred)` | pass values matching the predicate |
| `take(n)` | first `n` values then complete |
| `takeUntil(notifier$)` | until the notifier emits |
| `takeWhile(pred)` | while the predicate holds |
| `skip(n)`, `skipUntil`, `skipWhile` | drop values |
| `first()`, `last()` | first or last value (error on empty unless a default is given) |
| `distinctUntilChanged()` | skip a value equal to the previous one |
| `distinct()` | skip all previously seen values (memory grows) |
| `debounceTime(ms)` | emit a value only after `ms` of silence |
| `throttleTime(ms)` | emit at most one value per `ms` (leading by default) |
| `auditTime(ms)` | emit the latest value at the end of each `ms` window |
| `sampleTime(ms)` | emit the latest value every `ms` |
| `elementAt`, `ignoreElements`, `single` | specialised |

```ts
searchInput.valueChanges.pipe(
  debounceTime(300),             // wait for pause in typing
  distinctUntilChanged(),         // ignore repeats
  filter(q => q.length >= 2),
);
```

`debounceTime` vs `throttleTime`:

```
input:     a-b-c----d-e------f
debounce:  ------c-------e------f      (after quiet period)
throttle:  a-----(c?)d----...          (rate limit; leading edge emits first)
```

### Utility

```ts
startWith(0)                  // prepend an initial value
delay(1000)                   // shift emissions
timeout(5000)                 // error if nothing in 5s
share(), shareReplay(1)       // see section 12
finalize(() => stop())        // runs on complete, error, or unsubscribe
```

---

## 7. Flattening Operators switchMap mergeMap concatMap exhaustMap

These handle an **inner observable** per outer value (for example, one HTTP request per click or keystroke). They differ in what they do when a new outer value arrives while the previous inner is still active. This is the single most important RxJS decision.

| Operator | New outer value arrives while inner running | Order preserved | Use for |
|---|---|---|---|
| `switchMap` | **cancels** the previous inner, starts the new one | latest only | typeahead search, route param loading, "latest wins" |
| `mergeMap` (alias `flatMap`) | runs **concurrently** | no | independent parallel work, fire-and-forget, limited with `concurrent` argument |
| `concatMap` | **queues**; runs one after another | yes | ordered saves, sequential writes |
| `exhaustMap` | **ignores** new values until the inner completes | n/a | login or submit button (ignore double-click), refresh |

```
outer:        --a-----b---c----
inner(x):     x ----1--2|   (takes a while)

switchMap:   --a1-b1-c1-c2         (a and b abandoned when new value arrived)
mergeMap:    all inners overlap, results interleave
concatMap:   a's inner finishes, then b's runs, then c's
exhaustMap:  a runs, b and c ignored if a's inner still running
```

### Examples

```ts
// typeahead: cancel stale requests
results$ = this.query.valueChanges.pipe(
  debounceTime(300),
  distinctUntilChanged(),
  switchMap(q => this.api.search(q)),
);

// ordered saves: each save waits for the previous
save$ = this.edits$.pipe(concatMap(edit => this.api.save(edit)));

// parallel up to 3 at a time
uploads$ = from(files).pipe(mergeMap(f => this.api.upload(f), 3));

// submit button: ignore clicks while a request is in flight
submit$ = fromEvent(btn, 'click').pipe(exhaustMap(() => this.api.submit(form)));
```

Gotchas:

- `switchMap` for **mutations** (POST/DELETE) is dangerous: cancelling the observable cancels the HTTP request on the client, but the server may still have processed it. Use `concatMap` or `exhaustMap` for writes.
- `mergeMap` without a concurrency limit on a large source can flood the server.
- The inner function runs **per outer value**, so put per-item error handling **inside** it (section 10), or one failure kills the outer stream.

---

## 8. Combination Operators

| Function / operator | Behavior | Emits |
|---|---|---|
| `combineLatest([a$, b$])` | after each has emitted once, emits whenever **any** emits | `[latestA, latestB]` |
| `forkJoin([a$, b$])` | waits for **all to complete**, emits once | `[lastA, lastB]` (like `Promise.all`) |
| `zip(a$, b$)` | pairs values by index | `[a1, b1]`, `[a2, b2]` |
| `merge(a$, b$)` | interleaves, emits as each emits | values of either |
| `concat(a$, b$)` | subscribes to `b$` only after `a$` completes | sequence |
| `withLatestFrom(b$)` | when the **source** emits, combine with the latest of `b$` | `[source, latestB]` |
| `race(a$, b$)` | mirrors whichever emits first | |
| `startWith(x)` | prepend | |

```ts
import { combineLatest, forkJoin, merge, zip } from 'rxjs';
import { map, withLatestFrom } from 'rxjs/operators';

// forkJoin: parallel HTTP calls, one result (each must complete)
forkJoin({
  user: this.http.get<User>('/api/me'),
  settings: this.http.get<Settings>('/api/settings'),
}).subscribe(({ user, settings }) => { /* ... */ });

// combineLatest: a view model from several live streams
vm$ = combineLatest({
  user: this.user$,
  filter: this.filter$,
  page: this.page$,
}).pipe(map(({ user, filter, page }) => ({ user, filter, page })));

// withLatestFrom: act on a click using the latest form value
save$ = saveClick$.pipe(withLatestFrom(this.form.valueChanges), map(([, value]) => value));

// merge: any of several triggers
refresh$ = merge(timer$, manualRefresh$, route$);
```

Choosing:

- Need all results of finite requests: `forkJoin`.
- Need always-current combination of live state: `combineLatest`.
- Event + snapshot of other state: `withLatestFrom`.
- Several sources of the same kind of event: `merge`.
- Strict ordering of whole sources: `concat`.

Gotchas: `forkJoin` with a source that never completes (for example a `Subject`) never emits; an empty source makes `forkJoin` complete without emitting; `combineLatest` emits nothing until **every** source has emitted at least once (use `startWith`).

Note: the array and object forms (`forkJoin({a: a$})`, `combineLatest({a: a$})`) are the supported signatures in RxJS 7; the older variadic-argument forms are deprecated.

---

## 9. Accumulating Operators scan and reduce

```ts
import { scan, reduce } from 'rxjs/operators';

of(1, 2, 3, 4).pipe(scan((acc, n) => acc + n, 0)).subscribe(console.log);   // 1 3 6 10   (emits every step)
of(1, 2, 3, 4).pipe(reduce((acc, n) => acc + n, 0)).subscribe(console.log); // 10         (emits once at completion)
```

| | `scan` | `reduce` |
|---|---|---|
| Emits | after every value | once, when the source completes |
| Works on infinite streams | yes | never emits |
| Redux-like state | yes | no |

A state-reducer stream:

```ts
type Action = { type: 'add'; item: Item } | { type: 'clear' };

state$ = this.actions$.pipe(
  scan((state: Item[], action: Action) => {
    switch (action.type) {
      case 'add': return [...state, action.item];
      case 'clear': return [];
    }
  }, [] as Item[]),
  startWith([] as Item[]),
);
```

---

## 10. Error Handling catchError retry and finalize

An `error` notification terminates the stream. Without handling, a subscriber with no `error` callback throws an unhandled error.

### catchError

Returns a replacement observable (or rethrows).

```ts
this.http.get<User[]>('/api/users').pipe(
  catchError(err => {
    this.log.error(err);
    return of([] as User[]);               // fallback value, stream completes normally
  }),
);

// rethrow with a friendlier error
catchError(err => throwError(() => new Error('Could not load users')));
```

### Keep an outer stream alive: catch **inside** the inner observable

```ts
// wrong: one failed search kills the whole typeahead
query$.pipe(
  switchMap(q => this.api.search(q)),
  catchError(() => of([])),
);

// right: the error is contained to the inner observable
query$.pipe(
  switchMap(q => this.api.search(q).pipe(catchError(() => of([])))),
);
```

### retry

```ts
import { retry, timer } from 'rxjs';

this.http.get('/api/flaky').pipe(
  retry({
    count: 3,
    delay: (err, attempt) => timer(1000 * 2 ** attempt),   // exponential backoff
    resetOnSuccess: true,
  }),
);

retry(3)   // simple form: resubscribe up to 3 times
```

`retryWhen` is **deprecated** since RxJS 7 in favor of `retry({ delay })`.

Retry only **idempotent** requests (GETs). Retrying POSTs may duplicate data.

### finalize

Runs on completion, error or unsubscribe. Ideal for resetting loading flags.

```ts
this.loading.set(true);
this.http.get('/api').pipe(finalize(() => this.loading.set(false))).subscribe();
```

### Subscriber-level error handler

```ts
obs$.subscribe({
  next: v => ...,
  error: err => this.error.set(err.message),
});
```

### HttpClient specifics

HTTP errors arrive as `HttpErrorResponse` with `status`, `statusText`, `error`. A global approach is an interceptor:

```ts
export const errorInterceptor: HttpInterceptorFn = (req, next) =>
  next(req).pipe(
    catchError((e: HttpErrorResponse) => {
      if (e.status === 401) inject(Router).navigateByUrl('/login');
      return throwError(() => e);
    }),
  );
```

`EmptyError` and `TimeoutError` are other error types you may see (`timeout()`, `firstValueFrom` on empty streams).

---

## 11. Subjects

A **Subject** is both an Observable and an Observer: you can subscribe to it and call `next()` on it. It **multicasts** to all current subscribers.

```ts
import { Subject, BehaviorSubject, ReplaySubject, AsyncSubject } from 'rxjs';

const s = new Subject<number>();
s.subscribe(v => console.log('A', v));
s.next(1);                         // A 1
s.subscribe(v => console.log('B', v));
s.next(2);                         // A 2, B 2   (B missed 1)
```

### The four kinds

| Subject | On new subscription | Holds | Typical use |
|---|---|---|---|
| `Subject<T>` | nothing; only future values | nothing | event bus, triggers |
| `BehaviorSubject<T>(initial)` | immediately emits the **current** value | latest value (`.value` / `getValue()`) | state that always has a value |
| `ReplaySubject<T>(n, windowMs?)` | replays the last `n` values (within the time window) | a buffer | late subscribers need history |
| `AsyncSubject<T>` | emits only the **last** value, and only after `complete()` | last value | single-result like a Promise |

```ts
const b = new BehaviorSubject<string>('init');
b.subscribe(v => console.log('1', v));   // 1 init
b.next('x');                              // 1 x
b.subscribe(v => console.log('2', v));   // 2 x   (current value)

const r = new ReplaySubject<number>(2);
r.next(1); r.next(2); r.next(3);
r.subscribe(console.log);                 // 2 3

const a = new AsyncSubject<number>();
a.subscribe(console.log);
a.next(1); a.next(2);
a.complete();                              // logs 2
```

### Service state with BehaviorSubject (classic pattern)

```ts
@Injectable({ providedIn: 'root' })
export class CartService {
  private readonly _items$ = new BehaviorSubject<CartItem[]>([]);
  readonly items$ = this._items$.asObservable();          // hide next()
  readonly count$ = this.items$.pipe(map(items => items.length));

  add(item: CartItem) { this._items$.next([...this._items$.value, item]); }
}
```

Always expose `.asObservable()` so consumers cannot call `next`. Today the same pattern is usually written with a `signal` (see the signals notes).

### Subject rules

- Subjects are **hot** (section 12).
- After `complete()` or `error()`, a Subject stops; new `next` calls are ignored.
- Do not subscribe to a Subject inside another subscription for each event (nested subscribes): use `switchMap` and friends.
- `EventEmitter` is a Subject subclass; `Subject.next` can be called from anywhere, which makes data flow hard to trace if overused.

---

## 12. Hot vs Cold and Multicasting with share and shareReplay

### Cold

A **cold** observable creates its producer **per subscription**. `HttpClient`, `of`, `from(array)`, `interval`, `defer` are cold.

```ts
const req$ = this.http.get('/api/users');
req$.subscribe();     // request #1
req$.subscribe();     // request #2 (a second HTTP call!)
```

### Hot

A **hot** observable produces values independent of subscribers; they share one producer and late subscribers miss earlier values. DOM events, `Subject`, `fromEvent` listeners shared, and WebSocket streams are hot.

```
Cold:  each subscriber gets its own run from the start
Hot:   one source, subscribers tune in mid-stream
```

### Making cold into hot: share

```ts
import { share, shareReplay } from 'rxjs/operators';

const users$ = this.http.get<User[]>('/api/users').pipe(share());
```

`share()` subscribes to the source once while at least one subscriber exists, multicasts via a Subject, and by default **resets** when the subscriber count drops to zero or the source completes or errors (so the next subscriber triggers a fresh request).

### shareReplay: cache

```ts
readonly config$ = this.http.get<Config>('/api/config').pipe(
  shareReplay({ bufferSize: 1, refCount: true }),
);
```

- Caches the last `bufferSize` values and replays them to late subscribers.
- **`refCount`**: when `true`, the source subscription is torn down when subscribers drop to zero. When `false` (the old default behavior of `shareReplay(1)`), the source stays subscribed even when nobody listens, which can **leak** for infinite sources (timers, sockets) and keeps cached data forever.
- Guideline: `shareReplay({ bufferSize: 1, refCount: true })` for streams that should clean up, and `shareReplay(1)` is acceptable for a finite HTTP request you want cached for the app's lifetime.

### share with configuration (RxJS 7)

```ts
share({
  connector: () => new ReplaySubject(1),
  resetOnError: true,
  resetOnComplete: false,
  resetOnRefCountZero: true,
});
```

`share({ connector: () => new ReplaySubject(1), resetOnComplete: false, resetOnRefCountZero: false })` is what `shareReplay(1)` is built from.

### Other multicast tools

`connectable()` and `connect()` (RxJS 7+) replace `publish`, `multicast`, `refCount` families (deprecated). Prefer `share`/`shareReplay` for most cases.

### Quick decision table

| Want | Use |
|---|---|
| Several template bindings share one HTTP call | `share()` or put the observable in one `async` pipe with `as` |
| Cache a config or lookup for the app | `shareReplay({ bufferSize: 1, refCount: false })` (or just `shareReplay(1)`) |
| Share a live stream and tidy up when unused | `shareReplay({ bufferSize: 1, refCount: true })` |
| Push events from code | `Subject` |

---

## 13. Async Pipe and Angular APIs That Return Observables

The `async` pipe subscribes, renders the latest value, triggers change detection, and **unsubscribes** on destroy.

```ts
@Component({
  selector: 'app-users',
  imports: [AsyncPipe],
  template: `
    @if (users$ | async; as users) {
      <ul>@for (u of users; track u.id) { <li>{{ u.name }}</li> }</ul>
    } @else { <p>Loading...</p> }
  `,
})
export class UsersComponent {
  users$ = inject(HttpClient).get<User[]>('/api/users');
}
```

Pitfalls:

- Each `| async` is a **separate subscription**: two uses of `users$ | async` make two HTTP requests. Use `@if (users$ | async; as users)` once, or `share()`.
- Do not call a method that creates a new observable inside the template (`getUsers() | async`): a new observable on every change detection cycle.
- `async` emits `null` initially for async sources; handle with `@if`/`as`.
- `@for (u of users$ | async; track u.id)` works but handle `null` (it renders nothing).
- `toSignal(users$)` is the signal-friendly alternative and avoids repeated `| async` calls.

### Router and forms streams

```ts
this.route.paramMap.pipe(
  map(p => Number(p.get('id'))),
  switchMap(id => this.api.getUser(id)),
  takeUntilDestroyed(),
).subscribe(...);

this.router.events.pipe(filter((e): e is NavigationEnd => e instanceof NavigationEnd));
this.form.valueChanges.pipe(debounceTime(300));
```

### HttpClient

```ts
this.http.get<User[]>(url);                      // body only
this.http.get<User[]>(url, { observe: 'response' });   // full HttpResponse
this.http.post<User>(url, body);
this.http.get(url, { observe: 'events', reportProgress: true });   // progress events
```

---

## 14. Memory Leaks and How to Avoid Them

A leak happens when a subscription keeps running after its component is destroyed, holding the component (and its DOM) in memory and continuing to run callbacks.

Leak-prone sources:

- `interval`, `timer` with period, `fromEvent`, `Subject`s, `valueChanges`, `router.events`, WebSocket streams, `BehaviorSubject`s from services.

Safe or self-terminating: `HttpClient` calls (complete after the response), `of`, `take(1)`.

```ts
// leak
ngOnInit() { interval(1000).subscribe(n => this.n = n); }

// fixed variants
constructor() { interval(1000).pipe(takeUntilDestroyed()).subscribe(n => this.n.set(n)); }
n$ = interval(1000);          // + `n$ | async` in the template
n = toSignal(interval(1000), { initialValue: 0 });
```

Checklist:

1. Prefer `async` pipe or `toSignal`: no manual cleanup.
2. In code subscriptions use `takeUntilDestroyed()`.
3. `takeUntilDestroyed()` without args needs an injection context; elsewhere pass a `DestroyRef`.
4. Put the takeUntil-style operator **last** before `subscribe`.
5. Clean up listeners and timers created by hand in `ngOnDestroy` or via `DestroyRef.onDestroy`.
6. Be careful with `shareReplay(1)` on infinite sources (use `refCount: true`).
7. Avoid nested `subscribe`; flatten with `switchMap` etc.
8. Do not store subscriptions you never unsubscribe from in services that live for the whole app, unless the stream is intended to be app-lifetime.

Detecting leaks: Chrome DevTools Memory tab (heap snapshots comparing before and after navigating away), Angular DevTools, or logging in `finalize` to see whether teardown runs.

---

## 15. RxJS and Signals Interop

Both are first-class. Use `@angular/core/rxjs-interop`.

```ts
import { toSignal, toObservable, takeUntilDestroyed, outputFromObservable, rxResource } from '@angular/core/rxjs-interop';
```

| Direction | API |
|---|---|
| Observable to signal | `toSignal(obs$, { initialValue })`; `requireSync` for synchronous sources |
| Signal to observable | `toObservable(sig)` (asynchronous, coalesced) |
| Observable to a component output | `outputFromObservable(obs$)` |
| Output to observable | `outputToObservable(ref)` |
| Auto-unsubscribe | `takeUntilDestroyed()` |
| Async loader with observable | `rxResource({ params, stream })` |

Typical combo (typeahead with signals at the edges, RxJS in the middle):

```ts
@Component({
  selector: 'app-search',
  template: `
    <input [value]="query()" (input)="query.set($any($event.target).value)" />
    @for (r of results(); track r.id) { <p>{{ r.title }}</p> }
  `,
})
export class SearchComponent {
  private api = inject(SearchApi);
  query = signal('');

  results = toSignal(
    toObservable(this.query).pipe(
      debounceTime(300),
      distinctUntilChanged(),
      switchMap(q => (q.length < 2 ? of([]) : this.api.search(q).pipe(catchError(() => of([]))))),
    ),
    { initialValue: [] as Result[] },
  );
}
```

Notes:

- `toObservable` is effect-based: multiple synchronous writes collapse to one emission, delivered after change detection.
- `toSignal` rethrows observable errors on read; catch before converting.
- Subscribing to a signal-derived observable and writing signals back in `subscribe` is a smell: prefer `toSignal`.
- With `resource`/`httpResource` you often do not need RxJS for "fetch when this signal changes" at all; reach for RxJS when you need debounce, retry-with-delay, combining streams, or WebSockets.

---

## 16. Common Patterns

### Typeahead search

```ts
results$ = this.searchControl.valueChanges.pipe(
  debounceTime(300),
  map(v => v?.trim() ?? ''),
  distinctUntilChanged(),
  switchMap(q => (q ? this.api.search(q).pipe(catchError(() => of([]))) : of([]))),
);
```

Why: `debounceTime` limits requests, `distinctUntilChanged` skips repeats, `switchMap` cancels stale requests, `catchError` inside keeps the stream alive.

### Polling

```ts
// poll every 5s, starting immediately, only while the tab is visible-ish and with error recovery
data$ = timer(0, 5000).pipe(
  switchMap(() => this.api.getStatus().pipe(catchError(() => EMPTY))),
  takeUntilDestroyed(),
);

// stop when done
status$ = timer(0, 2000).pipe(
  switchMap(() => this.api.job(id)),
  takeWhile(job => job.state !== 'done', true),   // inclusive: emits the final value
);
```

`switchMap` (or `exhaustMap`) prevents overlapping requests if the server is slower than the interval.

### Pagination and load more

```ts
private page$ = new BehaviorSubject(1);

items$ = this.page$.pipe(
  switchMap(p => this.api.getPage(p)),
  scan((all, pageItems) => [...all, ...pageItems], [] as Item[]),
);

loadMore() { this.page$.next(this.page$.value + 1); }
```

(Use `concatMap` instead of `switchMap` if rapid "load more" clicks must not skip pages; `exhaustMap` to ignore clicks while loading.)

### Refresh trigger

```ts
private refresh$ = new BehaviorSubject<void>(undefined);
data$ = this.refresh$.pipe(switchMap(() => this.api.load()));
reload() { this.refresh$.next(); }
```

### Loading and error state

```ts
type State<T> = { loading: boolean; data?: T; error?: string };

vm$: Observable<State<User[]>> = this.api.users().pipe(
  map(data => ({ loading: false, data }) as State<User[]>),
  startWith({ loading: true } as State<User[]>),
  catchError(e => of({ loading: false, error: e.message } as State<User[]>)),
);
```

### Parallel requests then combine

```ts
forkJoin({ user: this.api.me(), perms: this.api.perms() }).pipe(map(({ user, perms }) => ({ ...user, perms })));
```

### Dependent requests

```ts
this.api.me().pipe(
  switchMap(me => this.api.orders(me.id)),
);
```

### Debounced autosave

```ts
this.form.valueChanges.pipe(
  debounceTime(1000),
  distinctUntilChanged((a, b) => JSON.stringify(a) === JSON.stringify(b)),
  concatMap(v => this.api.save(v)),
  takeUntilDestroyed(),
).subscribe();
```

### Window or resize streams

```ts
width$ = fromEvent(window, 'resize').pipe(
  debounceTime(100),
  map(() => window.innerWidth),
  startWith(window.innerWidth),
);
```

(Guard with `afterNextRender` or `isPlatformBrowser` for server-side rendering since `window` does not exist on the server.)

---

## 17. Testing and Marble Testing

### Simple async tests

```ts
it('emits doubled values', done => {
  of(1, 2).pipe(map(n => n * 2), toArray()).subscribe(arr => {
    expect(arr).toEqual([2, 4]);
    done();
  });
});

it('works with firstValueFrom', async () => {
  const v = await firstValueFrom(of(1).pipe(map(n => n + 1)));
  expect(v).toBe(2);
});
```

For time-based code in Angular tests use `fakeAsync` with `tick(ms)`, or Jasmine/Jest fake timers, rather than real waiting. In zoneless tests use the framework's fake timer APIs of your test runner.

### Marble testing

**Marbles** describe time-based streams as strings in a virtual-time scheduler. Use `TestScheduler` from `rxjs/testing`.

Syntax:

| Char | Meaning |
|---|---|
| `-` | one frame of virtual time (1 ms in `run` mode) |
| `a`, `b`, `1` | an emission (values given in an object) |
| `\|` | complete |
| `#` | error |
| `^` | subscription point (hot observables) |
| `!` | unsubscription point |
| `()` | group of synchronous emissions, for example `(ab\|)` |
| `10ms`, `1s` | time progression |

```ts
import { TestScheduler } from 'rxjs/testing';
import { debounceTime, map } from 'rxjs/operators';

describe('marble tests', () => {
  let scheduler: TestScheduler;

  beforeEach(() => {
    scheduler = new TestScheduler((actual, expected) => {
      expect(actual).toEqual(expected);     // framework-specific assertion
    });
  });

  it('debounces', () => {
    scheduler.run(({ cold, expectObservable }) => {
      const source$ = cold('a-b-c-----d|');
      const result$ = source$.pipe(debounceTime(3));
      // c is emitted 3 frames after it arrives (frame 4 -> 7); d is flushed together with completion at frame 11
      expectObservable(result$).toBe('-------c---(d|)');
    });
  });

  it('maps values', () => {
    scheduler.run(({ cold, expectObservable, expectSubscriptions }) => {
      const source$ = cold('--a--b--|', { a: 1, b: 2 });
      const sub = '^-------!';
      expectObservable(source$.pipe(map(n => n * 10))).toBe('--x--y--|', { x: 10, y: 20 });
      expectSubscriptions(source$.subscriptions).toBe(sub);
    });
  });
});
```

Helpers inside `run`: `cold(marbles, values?, error?)`, `hot(marbles, values?, error?)`, `expectObservable`, `expectSubscriptions`, `flush`, `time`. Inside `scheduler.run` the time-based operators (`debounceTime`, `delay`, `interval`, ...) use virtual time automatically.

The debounce marble above was run against RxJS 7.8.2 and passes. Marble strings for timing operators are easy to get wrong, so derive them frame by frame (one character is one frame in `run` mode) and let the scheduler tell you when you are off.

### Testing Angular code that returns observables

- `HttpTestingController` for `HttpClient` (see the dependency injection notes).
- Provide mock services returning `of(...)`, `throwError(() => ...)`, or `Subject`s you control with `next`.
- For components using `async` pipe, set up the observable before the first `fixture.detectChanges()`.

---

## 18. RxJS Version Notes

Angular 22 applications use RxJS 7.x. The latest published release I could confirm is **7.8.2**. I could not verify a stable RxJS 8 release; items below marked "removed in 8" reflect the deprecation notices in RxJS 7 and the planned direction, so check the changelog when upgrading.

| Topic | Older | Current |
|---|---|---|
| Imports | `import { map } from 'rxjs/operators'` | operators also importable from `'rxjs'` since 7.2 |
| Subscribe | `subscribe(next, error, complete)` | `subscribe({ next, error, complete })` (positional error/complete deprecated) |
| `toPromise()` | common | deprecated: `firstValueFrom`, `lastValueFrom` |
| `retryWhen` | common | deprecated: `retry({ delay })` |
| `shareReplay(1)` | leaked on refCount 0 by default | `shareReplay({ bufferSize, refCount })` explicit |
| `publish`, `multicast`, `refCount` | multicasting | deprecated: `share`, `connectable`, `connect` |
| `combineLatest(a, b)` variadic | allowed | array or object form preferred |
| `throwError(err)` | value argument | `throwError(() => err)` factory form |
| `pluck` | operator | deprecated: use `map` |
| `of(a, b, c)` with scheduler arg | allowed | scheduler argument deprecated |
| `flatMap` | alias for `mergeMap` | deprecated alias |
| Operators in Angular itself | RxJS everywhere | signals for state, RxJS for streams |

Angular-related changes:

- `takeUntilDestroyed` (Angular 16+) replaces most `takeUntil(destroy$)` boilerplate.
- `toSignal` / `toObservable` bridge the two models.
- `rxResource` (stable in the v22 typings, experimental in v19 to v21) wraps an observable loader as a resource.
- `async` pipe remains fully supported.

---

## 19. Common Mistakes

| Mistake | Fix |
|---|---|
| Nested `subscribe` inside `subscribe` | flatten with `switchMap`/`concatMap`/`mergeMap` |
| Forgetting to unsubscribe from infinite streams | `async`, `takeUntilDestroyed`, `toSignal` |
| `takeUntil` placed before `switchMap` | place last so inner subscriptions are also stopped |
| Using `switchMap` for POST/DELETE | `concatMap` (ordered) or `exhaustMap` (ignore duplicates) |
| One error kills the whole outer stream | `catchError` inside the inner observable |
| Calling `subscribe` in a template-bound getter | use `async` pipe or `toSignal` |
| Multiple `| async` on a cold HTTP observable | `share()`, `@if (x$ | async; as x)`, or `toSignal` |
| `forkJoin` on a source that never completes | use `combineLatest` or add `take(1)` |
| `combineLatest` seems silent | each source must emit at least once; add `startWith` |
| `shareReplay(1)` on timers or sockets leaking | `shareReplay({ bufferSize: 1, refCount: true })` |
| Exposing a `BehaviorSubject` directly | expose `.asObservable()` |
| Using `async/await` mixed with observables incorrectly (`await obs$`) | `firstValueFrom(obs$)` |
| Reading `.value` from a `BehaviorSubject` everywhere | subscribe or use a signal; `.value` bypasses the stream |
| Creating observables in `ngDoCheck` or a template method | create once as a field |
| Side effects in `map` | use `tap` |
| Using `debounceTime` on the wrong side of `switchMap` | debounce the input stream, then switch |
| Ignoring `EmptyError` from `firstValueFrom` | provide `defaultValue` or handle |
| `interval` polling without cancelling overlapping requests | `switchMap` or `exhaustMap` |

---

## Quick Cheat Sheet

```ts
// create
of(1,2,3); from(promiseOrArray); interval(1000); timer(0, 5000); fromEvent(el, 'click'); defer(() => ...);
// consume
const s = obs$.subscribe({ next, error, complete }); s.unsubscribe();
const v = await firstValueFrom(obs$);
// auto cleanup
obs$.pipe(takeUntilDestroyed()).subscribe(...);   // injection context or pass DestroyRef
users$ | async;   toSignal(obs$, { initialValue });
// common pipeline
input$.pipe(debounceTime(300), distinctUntilChanged(),
  switchMap(q => api.search(q).pipe(catchError(() => of([])))));
// subjects
new Subject<T>(); new BehaviorSubject<T>(init); new ReplaySubject<T>(n); new AsyncSubject<T>();
// share
obs$.pipe(share());  obs$.pipe(shareReplay({ bufferSize: 1, refCount: true }));
// errors
catchError(e => of(fallback)); retry({ count: 3, delay: (e, n) => timer(1000 * n) }); finalize(() => ...);
```

| Need | Operator |
|---|---|
| Latest wins, cancel previous | `switchMap` |
| Parallel | `mergeMap` (with `concurrent`) |
| Sequential queue | `concatMap` |
| Ignore while busy | `exhaustMap` |
| All finite sources done | `forkJoin` |
| Live combination | `combineLatest` |
| Event plus latest state | `withLatestFrom` |
| Running total | `scan` |
| Final total | `reduce` |
| Rate limit | `debounceTime`, `throttleTime`, `auditTime` |
| Cache or share | `share`, `shareReplay` |
| Subjects | Subject (events), BehaviorSubject (state), ReplaySubject (history), AsyncSubject (last on complete) |
| Cold vs hot | cold: producer per subscriber; hot: shared producer |
| Deprecated | `toPromise`, `retryWhen`, `pluck`, positional `subscribe` callbacks, `publish`/`multicast` |
| Tests | `TestScheduler.run` with `cold`, `hot`, `expectObservable` |

---

## Practice Questions

**1. Why does an HTTP call made with `HttpClient` not happen when you do `const r$ = http.get(url)`?**

<details><summary>Answer</summary>

Observables are lazy: the request is made only when someone subscribes (directly, with the `async` pipe, `toSignal`, `firstValueFrom`, and so on). A cold observable also performs a **new** request per subscription. A Promise, by contrast, starts as soon as it is created.

</details>

**2. Pick the right flattening operator for each case: typeahead, ordered saves, a submit button, parallel uploads.**

<details><summary>Answer</summary>

Typeahead: `switchMap` (cancel stale searches). Ordered saves: `concatMap` (queue, preserve order). Submit button: `exhaustMap` (ignore clicks while a request is in flight). Parallel uploads: `mergeMap` with a `concurrent` limit, for example `mergeMap(f => upload(f), 3)`.

</details>

**3. What is the difference between `combineLatest` and `forkJoin`?**

<details><summary>Answer</summary>

`forkJoin` waits for all sources to **complete** and emits once with each source's last value (like `Promise.all`); a never-completing source means it never emits. `combineLatest` emits after every source has emitted at least once and then re-emits whenever any source emits, so it suits live, ongoing streams.

</details>

**4. What does a `BehaviorSubject` do that a plain `Subject` does not? Give an Angular use.**

<details><summary>Answer</summary>

It requires an initial value, keeps the latest value (readable with `.value`), and emits that current value immediately to each new subscriber. A plain `Subject` emits only future values. Use it for service state that always has a value (current user, selected id), exposing `.asObservable()` publicly. Modern code often uses a signal for this instead.

</details>

**5. Fix the leak: `ngOnInit() { interval(1000).subscribe(n => this.n = n); }`.**

<details><summary>Answer</summary>

`interval` never completes, so the callback keeps running after the component is destroyed. Options: `interval(1000).pipe(takeUntilDestroyed()).subscribe(...)` in the constructor (or with a `DestroyRef` argument elsewhere), bind with `n$ | async`, or `n = toSignal(interval(1000), { initialValue: 0 })`. Put `takeUntilDestroyed` last in the pipe.

</details>

**6. Why should `catchError` often be inside `switchMap`'s inner observable?**

<details><summary>Answer</summary>

An error terminates the outer stream. If `catchError` is placed after `switchMap` on the outer pipe, one failed request ends the whole typeahead. Placing it on the inner observable (`switchMap(q => api.search(q).pipe(catchError(() => of([]))))`) converts the failure to a fallback value for that request while the outer stream continues.

</details>

**7. Explain `shareReplay({ bufferSize: 1, refCount: true })` versus `shareReplay(1)`.**

<details><summary>Answer</summary>

Both multicast the source and replay the last value to late subscribers. With `refCount: true` the source subscription is released when the subscriber count reaches zero (so a later subscriber restarts the source), which avoids leaks for infinite sources. `shareReplay(1)` keeps the source subscribed even with no subscribers, which is fine for a finite cached HTTP request but can leak with timers or sockets.

</details>

**8. How do you convert a signal to a debounced, cancel-on-new-value HTTP stream and back to a signal?**

<details><summary>Answer</summary>

`results = toSignal(toObservable(this.query).pipe(debounceTime(300), distinctUntilChanged(), switchMap(q => api.search(q).pipe(catchError(() => of([]))))), { initialValue: [] })`. `toObservable` needs an injection context and emits asynchronously; `toSignal` subscribes and unsubscribes automatically.

</details>

**9. What are `cold` and `hot` observables, and which of `HttpClient`, `Subject`, `interval` and `fromEvent(button, 'click')` is which?**

<details><summary>Answer</summary>

Cold observables run the producer separately for each subscriber (`HttpClient` call, `interval`). Hot observables share one producer that emits regardless of subscribers, so late subscribers miss earlier values (`Subject`; DOM event streams such as `fromEvent` behave hot in the sense that the events happen independent of subscribers, although each `fromEvent` subscription adds its own listener). `share` and `shareReplay` turn cold into hot.

</details>

**10. In RxJS 7, what replaced `toPromise()` and `retryWhen`?**

<details><summary>Answer</summary>

`toPromise()` was deprecated in favor of `firstValueFrom` (first emission) and `lastValueFrom` (last value at completion). `retryWhen` was deprecated in favor of `retry({ count, delay })`, where `delay` can be a function `(error, retryCount) => Observable` for backoff.

</details>
