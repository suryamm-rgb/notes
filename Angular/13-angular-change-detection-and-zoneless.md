# Angular Change Detection and Zoneless

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Change Detection Is](#1-what-change-detection-is)
2. [How Angular Checks a Component Tree](#2-how-angular-checks-a-component-tree)
3. [zone.js and What It Patches](#3-zonejs-and-what-it-patches)
4. [NgZone, run and runOutsideAngular](#4-ngzone-run-and-runoutsideangular)
5. [The Default Strategy and the Eager Name](#5-the-default-strategy-and-the-eager-name)
6. [The OnPush Strategy](#6-the-onpush-strategy)
7. [What Marks an OnPush Component Dirty](#7-what-marks-an-onpush-component-dirty)
8. [ChangeDetectorRef Methods](#8-changedetectorref-methods)
9. [Signals and Change Detection](#9-signals-and-change-detection)
10. [The async Pipe with OnPush](#10-the-async-pipe-with-onpush)
11. [ExpressionChangedAfterItHasBeenChecked](#11-expressionchangedafterithasbeenchecked)
12. [Zoneless Change Detection](#12-zoneless-change-detection)
13. [What Triggers Change Detection Without Zone](#13-what-triggers-change-detection-without-zone)
14. [Migrating an Application to Zoneless](#14-migrating-an-application-to-zoneless)
15. [Third-Party Libraries and Zoneless](#15-third-party-libraries-and-zoneless)
16. [Event Coalescing and Scheduling Options](#16-event-coalescing-and-scheduling-options)
17. [afterNextRender and afterEveryRender](#17-afternextrender-and-aftereveryrender)
18. [Profiling Change Detection](#18-profiling-change-detection)
19. [Performance Pitfalls and Common Mistakes](#19-performance-pitfalls-and-common-mistakes)
20. [Quick Cheat Sheet](#quick-cheat-sheet)
21. [Practice Questions](#practice-questions)

---

## 1. What Change Detection Is

**Change detection (CD)** is the mechanism that keeps the DOM in sync with your application state. Your template has bindings such as `{{ user.name }}`, `[disabled]="saving"` and `@if (items.length)`. When the underlying values change, Angular must find out and update the DOM. The process of "find out what changed and update the view" is change detection.

Two separate questions make up the whole topic:

1. **When** does Angular run change detection? (the *scheduler* or *trigger*)
2. **Which** components does Angular check when it runs? (the *strategy*)

```
 Something happens (click, timer, HTTP response, signal.set ...)
            |
            v
   Who tells Angular?        <- zone.js (classic)  OR  signals/markForCheck/etc. (zoneless)
            |
            v
   ApplicationRef.tick()
            |
            v
   Walk component tree, re-evaluate bindings, update DOM   <- strategy decides which parts
```

Angular does not use a virtual DOM. It compiles each template into instructions that know exactly which bindings exist, then compares the new binding value against the previous one (stored in the component's view data). If the value changed (using `Object.is`-style comparison), only that DOM property or text node is updated.

```html
<!-- binding values stored per view: [user.name, saving, ...] -->
<h1>{{ user.name }}</h1>        <!-- compared with last "user.name" value -->
<button [disabled]="saving">    <!-- compared with last "saving" value   -->
```

This comparison is cheap, but running it for thousands of bindings on every browser event is where performance problems come from. The strategies and the zoneless mode exist to reduce that work.

---

## 2. How Angular Checks a Component Tree

Every Angular application is a tree of components. The root component is attached to `ApplicationRef`. When `ApplicationRef.tick()` runs, Angular walks the tree **top to bottom, depth first**, refreshing each component's view.

```
AppComponent
 |-- HeaderComponent
 |-- MainComponent
 |    |-- ProductListComponent
 |    |     |-- ProductCardComponent (x50)
 |    |-- CartComponent
 |-- FooterComponent
```

For each component being refreshed, in order:

1. Update input bindings on child components/directives (and run `ngOnChanges`, `ngOnInit`, `ngDoCheck` where they apply).
2. Refresh the component's own template bindings (text, properties, attributes, classes, styles).
3. Refresh embedded views (`@if`, `@for` blocks).
4. Refresh child components (recursively).
5. Run content/view hooks (`ngAfterContentChecked`, `ngAfterViewChecked`).

In **development mode**, after a full pass Angular runs a second pass called `checkNoChanges` that verifies no binding value changed during the first pass. That second pass is the source of the `ExpressionChangedAfterItHasBeenCheckedError` (section 11). It does not run in production builds.

Key idea: the tree is checked in one direction (parent to child). Data should flow down through inputs and events should flow up through outputs. Code that changes a parent's state from inside a child's lifecycle hook goes "against the flow" and is what triggers the dev-mode error.

---

## 3. zone.js and What It Patches

Historically Angular relied on **zone.js** to know when to run change detection. `zone.js` is a library that monkey-patches asynchronous browser APIs so that it can tell when an asynchronous task starts and finishes.

What it patches (when the polyfill is loaded):

| Area | Examples |
| --- | --- |
| Timers | `setTimeout`, `setInterval`, `requestAnimationFrame` |
| Promises | `Promise.then` (the native `async/await` is down-leveled by the Angular CLI so zone can track it) |
| DOM events | `addEventListener` on elements, `window`, `document` |
| XHR | `XMLHttpRequest` |
| Others | `MutationObserver`, `ResizeObserver`, `IntersectionObserver`, `WebSocket`, `fetch` and more through patches |

When a patched task finishes, zone.js notifies Angular's `NgZone`. `NgZone` emits `onMicrotaskEmpty` once the microtask queue is empty, and Angular responds by calling `ApplicationRef.tick()`.

```
click event (patched addEventListener)
   -> your handler runs inside the Angular zone
   -> handler finishes, microtask queue empties
   -> NgZone.onMicrotaskEmpty emits
   -> ApplicationRef.tick()  (change detection over the whole tree)
```

The consequences:

- **It is automatic.** You can mutate a field in a `setTimeout` and the view updates without any code.
- **It is blunt.** *Any* async event anywhere in the zone triggers a check of the whole tree (or all non-OnPush parts of it), even if nothing relevant changed.
- **It cannot patch everything.** Native `async/await` cannot be patched, which is why the CLI transpiles it to Promises for zone-based apps. Some newer browser APIs have no patch.
- **It costs bundle size and startup time.** zone.js is roughly tens of kilobytes and adds overhead to every patched call.
- **Stack traces are noisier** because of zone frames.

zone.js is loaded as a polyfill. In `angular.json` it appears as `"polyfills": ["zone.js"]` in the build options, and `zone.js/testing` is added for tests. A zoneless application removes both.

```json
{
  "architect": {
    "build": {
      "options": {
        "polyfills": ["zone.js"]
      }
    }
  }
}
```

### Status of zone.js

Zoneless change detection became the recommended path: it was developer preview in v18 to v20.1, stable from v20.2, and in the v22 CLI new applications are generated zoneless by default (`ng new --zoneless` defaults to true in the application schematic). Zone.js is still supported for existing apps, and `ng new --no-zoneless` creates a zone-based app. I verified the CLI default by reading the v22 `@schematics/angular` schema.

---

## 4. NgZone, run and runOutsideAngular

`NgZone` is Angular's wrapper around the zone it creates. It is only meaningful in zone-based apps (in a zoneless app it is a "noop" NgZone), but you will see it in legacy code and libraries.

```ts
import { Component, NgZone, inject } from '@angular/core';

@Component({
  selector: 'app-ticker',
  template: `<p>{{ seconds }}</p>`,
})
export class TickerComponent {
  private zone = inject(NgZone);
  seconds = 0;

  constructor() {
    // 1) Heavy third party code that fires often and does not need CD
    this.zone.runOutsideAngular(() => {
      const id = setInterval(() => {
        this.seconds++;
        // 2) Re-enter the zone only when the view must update
        if (this.seconds % 10 === 0) {
          this.zone.run(() => {}); // triggers CD after the callback
        }
      }, 100);
    });
  }
}
```

| Method | Purpose |
| --- | --- |
| `ngZone.run(fn)` | Runs `fn` inside the Angular zone. When it finishes, CD is scheduled. Use it to re-enter from code that escaped. |
| `ngZone.runOutsideAngular(fn)` | Runs `fn` where its async tasks (timers, listeners) do not trigger CD. Use for high-frequency events (mousemove, scroll, animation loops, chart libraries, WebSockets that you batch). |
| `ngZone.runGuarded(fn)` | Like `run` but errors go to the error handler. |
| `ngZone.onStable`, `onMicrotaskEmpty`, `onUnstable`, `isStable`, `onError` | Observables/flags describing the zone state. |
| `NgZone.isInAngularZone()` | Static check, used by libraries to assert. |

Important points:

- Code inside `runOutsideAngular` that later changes view state will **not** update the view until something else triggers CD. Either re-enter with `run`, call `ChangeDetectorRef.markForCheck()`/`detectChanges()`, or use signals.
- The `ngZone.run(() => {})` trick above works only with zone.js; with signals, just set the signal and the update is scheduled.
- `NgZone` is still injectable in zoneless apps. `runOutsideAngular` simply runs the function and does nothing special, so existing code does not crash. Do not rely on it for behaviour though.
- In tests, `TestBed` provides a real `NgZone` for zone-based tests.

### Running timers off the zone to help Protractor-style stability

A zone-based app is "stable" when no pending macrotasks exist. A never-ending `setInterval` inside the zone makes the app unstable, which blocks SSR (the server waits for stability) and `whenStable()` in tests. Start such timers with `runOutsideAngular`. In zoneless apps, the equivalent concept is `PendingTasks` (section 13).

---

## 5. The Default Strategy and the Eager Name

Each component has a **change detection strategy**, set with `changeDetection` in `@Component`.

Historically there were two values:

```ts
import { ChangeDetectionStrategy } from '@angular/core';

ChangeDetectionStrategy.Default; // checked on every CD pass
ChangeDetectionStrategy.OnPush;  // checked only when "dirty"
```

In the current Angular source (I read it in v22.3), the enum is `OnPush = 0`, `Eager = 1`, with `Default` kept as an alias of `Eager`. The component compiler treats any component whose `changeDetection` is not `Eager` as OnPush, so **omitting the property now yields OnPush in v22**, and the component schematic (`ng generate component`) has `--change-detection` with choices `Eager | OnPush` defaulting to `OnPush`.

| Angular version | Omitted `changeDetection` means |
| --- | --- |
| v21 and earlier | `Default` (checked every pass) |
| v22 (verified by inspecting v22.3 packages) | `OnPush` |

If you are upgrading an older project, the migration keeps old components working by writing the explicit strategy. When reading legacy code remember: a component with no `changeDetection` in an older codebase is "Default/Eager" and is re-checked on every tick.

### What "Default/Eager" does

The component is checked every time its parent is checked, regardless of whether its inputs changed.

```
tick()
  App (checked)
   |- Header (checked)
   |- List (checked)
       |- Item x 1000 (all checked)
```

With 1000 items and a mouse move triggering `tick()`, all 1000 items' bindings are re-evaluated. For small apps this is fine; for large trees it becomes the bottleneck.

```ts
@Component({
  selector: 'app-eager-demo',
  changeDetection: ChangeDetectionStrategy.Eager, // spelled Default in older versions
  template: `{{ now() }}`,
})
export class EagerDemoComponent {
  now() {
    console.log('evaluated'); // runs on EVERY tick
    return Date.now();
  }
}
```

Calling functions in a template on a Default component runs them on every tick. This is the root of the "never call methods in templates" folklore (section 19). Signals and `computed()` fix it because they are memoized.

---

## 6. The OnPush Strategy

`OnPush` tells Angular: "only check this component (and its subtree) when something marks it dirty". The rest of the time, skip it.

```ts
import { ChangeDetectionStrategy, Component, input } from '@angular/core';

@Component({
  selector: 'app-user-card',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <h3>{{ user().name }}</h3>
    <p>{{ user().email }}</p>
  `,
})
export class UserCardComponent {
  user = input.required<{ name: string; email: string }>();
}
```

Behaviour:

```
tick()
  App (Eager, checked)
   |- List (OnPush, NOT dirty)  -> SKIPPED, including all Items below it
   |- Cart (OnPush, dirty)      -> checked, then clean again
```

An OnPush component being skipped also skips its **entire subtree of non-global-dirty children**, which is where the large savings come from. (Exception: a descendant that is itself marked dirty, for example because a signal it reads changed, still gets refreshed. Angular marks ancestors up to the root with a "traverse" flag so the dirty descendant is reached.)

### The immutability contract of OnPush inputs

For an OnPush component with a classic `@Input()`, Angular compares the reference of the input. If you mutate an object in place, the reference stays the same and the component is not marked dirty:

```ts
// parent
this.user.name = 'New name';          // same reference: child with OnPush will NOT update
this.user = { ...this.user, name: 'New name' }; // new reference: child updates
```

This is why OnPush pairs naturally with immutable updates and with signals.

### Why use OnPush

- Large lists and dashboards stop re-checking unaffected parts.
- It forces a clean data flow: inputs, signals, observables via `async` pipe.
- It is the stepping stone to zoneless: a zoneless app works with the same "dirty marking" model. Components that are correct under OnPush are generally correct zoneless.

---

## 7. What Marks an OnPush Component Dirty

An OnPush component is checked when at least one of these happens:

1. **An input reference changes** (a template binding to `[user]="u"` with a new value, including signal inputs).
2. **An event handler of the component or its children runs** (a `(click)` bound in its template, a host listener, an output handler). The component and all ancestors up to the root are marked dirty.
3. **A signal read in its template changes.** The template is a reactive consumer: when a signal it read changes, that view is marked for refresh.
4. **`async` pipe emits** a new value (the pipe calls `markForCheck()` internally).
5. **You call `ChangeDetectorRef.markForCheck()`** explicitly.
6. **`ChangeDetectorRef.detectChanges()`** runs on it (a synchronous check right now, not a mark).
7. **The component is created** (first check always happens).
8. `afterRenderEffect`/effects reading signals update view state that is read in the template (via signals, case 3).

What does **not** mark it dirty:

- Mutating a field (`this.count++`) from a `setTimeout`, an RxJS `subscribe`, or a Promise callback inside the component. That is the classic OnPush bug: the model changed but the view does not update.
- Mutating an object passed as input without changing its reference.
- A parent re-render when the inputs are unchanged.

```ts
@Component({
  selector: 'app-counter',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<p>{{ count }}</p>`,
})
export class CounterComponent {
  count = 0;

  constructor() {
    setTimeout(() => {
      this.count = 5; // BUG: view stays at 0 (OnPush, plain field, zone-less trigger)
    }, 1000);
  }
}
```

Fixes:

```ts
// 1) Make it a signal (preferred)
count = signal(0);
// template: {{ count() }}
constructor() { setTimeout(() => this.count.set(5), 1000); }

// 2) Or mark dirty manually (legacy style)
private cdr = inject(ChangeDetectorRef);
constructor() { setTimeout(() => { this.count = 5; this.cdr.markForCheck(); }, 1000); }
```

---

## 8. ChangeDetectorRef Methods

`ChangeDetectorRef` is injected into a component or directive (`inject(ChangeDetectorRef)`) and gives manual control of the component's view.

| Method | What it does |
| --- | --- |
| `markForCheck()` | Marks this view and all its ancestors dirty so the next `tick()` checks them. Does **not** run CD itself. Works with OnPush. Safe to call many times. |
| `detectChanges()` | Runs change detection **synchronously now** on this view and its children. Use sparingly, e.g. after you modified state in code that Angular is not tracking. Not allowed during a CD pass for the same view in some cases. |
| `checkNoChanges()` | Dev-mode verification pass. You rarely call it. |
| `detach()` | Removes the view from the CD tree. It will not be checked until reattached. |
| `reattach()` | Puts a detached view back. |

```ts
import { ChangeDetectorRef, Component, inject, OnDestroy } from '@angular/core';

@Component({
  selector: 'app-live-price',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<span>{{ price }}</span>`,
})
export class LivePriceComponent implements OnDestroy {
  private cdr = inject(ChangeDetectorRef);
  price = 0;
  private timer = setInterval(() => {
    this.price = Math.random() * 100;
    this.cdr.markForCheck(); // schedule a check of this component
  }, 1000);

  ngOnDestroy() { clearInterval(this.timer); }
}
```

### detach and reattach

A detached component is skipped completely until you call `detectChanges()` yourself or `reattach()`. This lets you implement your own throttling.

```ts
@Component({
  selector: 'app-fast-chart',
  template: `<canvas #c></canvas><span>{{ lastValue }}</span>`,
})
export class FastChartComponent {
  private cdr = inject(ChangeDetectorRef);
  lastValue = 0;

  constructor() {
    this.cdr.detach(); // opt out of automatic CD
    setInterval(() => {
      this.lastValue = performance.now();
    }, 16);
    // refresh the view at most every 500 ms
    setInterval(() => this.cdr.detectChanges(), 500);
  }
}
```

`detach()` is an advanced tool. In modern code, `OnPush` plus signals gives the same benefit with less risk. Detaching has a nasty failure mode: forgetting to reattach, leaving a frozen component.

### markForCheck versus detectChanges

```
markForCheck()   = "flag me and my parents; the next tick will check me"   (lazy, safe)
detectChanges()  = "check me and my children right now"                    (eager, synchronous)
```

If you call `detectChanges()` inside an `ngOnInit` of a component, inside an effect, or in a loop, you get repeated work or errors. Prefer `markForCheck()` unless you need the DOM updated immediately (for example to measure it).

### ApplicationRef.tick and `injector`-level access

`ApplicationRef.tick()` triggers a full pass. You almost never call it. If you think you need it, check whether the state should be a signal instead.

Related: `ViewRef` (from `ViewContainerRef.createEmbeddedView`) and `ComponentRef.changeDetectorRef` give access to the CDR of dynamically created views. For `ComponentRef`, `componentRef.setInput('name', value)` marks the view dirty properly; assigning `componentRef.instance.name = value` does not.

---

## 9. Signals and Change Detection

Signals integrate with change detection directly. When a template reads a signal (by calling it), Angular records that dependency for that view. When the signal changes, Angular marks the view for refresh. This works for OnPush components and also in zoneless mode.

```ts
import { ChangeDetectionStrategy, Component, computed, signal } from '@angular/core';

@Component({
  selector: 'app-cart-total',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <ul>
      @for (item of items(); track item.id) {
        <li>{{ item.name }} - {{ item.price }}</li>
      }
    </ul>
    <p>Total: {{ total() }}</p>
    <button (click)="add()">Add</button>
  `,
})
export class CartTotalComponent {
  items = signal<{ id: number; name: string; price: number }[]>([]);
  total = computed(() => this.items().reduce((sum, i) => sum + i.price, 0));

  add() {
    // immutable update: always a NEW array so the signal notifies
    this.items.update((list) => [...list, { id: list.length + 1, name: 'Item', price: 10 }]);
  }
}
```

Facts:

- `signal.set(sameValue)` (by `Object.is`) does not notify. Mutating an array in place does not notify either. Use `update(list => [...list, x])`.
- `computed()` values are lazy and memoized: the function re-runs only when a dependency changed and the value is read.
- `effect()` runs side effects when signals it read change; effects are scheduled through the same scheduler as change detection. Do not use effects to copy state between signals (use `computed` or `linkedSignal`).
- Signal inputs (`input()`), `model()`, `viewChild()` and `resource()` are all signals, so OnPush components using them update without `markForCheck`.

### Reactivity granularity

Signals mark the *view* that read them. Angular then refreshes that view (and its ancestors get a traversal flag), not the whole app. This is "local change detection" for signal-driven updates, and it is what makes zoneless fast.

### Mixing mutation and signals

A frequent bug during migration:

```ts
class Bad {
  items = signal<string[]>([]);
  add(x: string) {
    this.items().push(x); // mutates inside the signal: no notification, view is stale
  }
}
```

Use `this.items.update(l => [...l, x])`.

---

## 10. The async Pipe with OnPush

The `async` pipe subscribes to an Observable or Promise, unwraps the latest emitted value, and **calls `markForCheck()` on each emission**. It unsubscribes when the component is destroyed. This is why it is the standard way to render observables in OnPush components, with no manual subscription.

```ts
import { AsyncPipe } from '@angular/common';
import { ChangeDetectionStrategy, Component, inject } from '@angular/core';
import { UserService } from './user.service';

@Component({
  selector: 'app-users',
  imports: [AsyncPipe],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    @if (users$ | async; as users) {
      <ul>
        @for (u of users; track u.id) { <li>{{ u.name }}</li> }
      </ul>
    } @else {
      <p>Loading...</p>
    }
  `,
})
export class UsersComponent {
  users$ = inject(UserService).getUsers();
}
```

Gotchas:

- **Each `| async` creates its own subscription.** Using `(data$ | async)` three times in a template subscribes three times (three HTTP calls for a cold Observable). Use `@if (data$ | async; as data)` once, or `shareReplay`, or convert with `toSignal`.
- A new Observable created in a getter or method (`get users$() { return this.http.get(...) }`) produces a new subscription per check. Keep Observables in fields.
- With `async`, the first value is `null` until the source emits, so strict templates type it as `T | null`.

### toSignal as the modern alternative

```ts
import { toSignal } from '@angular/core/rxjs-interop';

users = toSignal(inject(UserService).getUsers(), { initialValue: [] });
// template: @for (u of users(); track u.id) { ... }
```

`toSignal` subscribes once, unsubscribes automatically on destroy, and the value is a normal signal, so it works with OnPush and zoneless without any pipe. For fetching data from signals of inputs, `resource()` and `httpResource()` (covered in the signals/HTTP notes) give you `value()`, `isLoading()` and `error()` signals.

---

## 11. ExpressionChangedAfterItHasBeenChecked

The error:

```
NG0100: ExpressionChangedAfterItHasBeenCheckedError: Expression has changed after it was checked.
Previous value: 'false'. Current value: 'true'.
```

It appears only in dev mode. It means: during the check pass a binding had value A; during the verification pass (`checkNoChanges`) the same binding had value B. Angular refuses to silently show something inconsistent because it signals that your data flow is not unidirectional.

### Classic cause: child changes parent state during its check

```ts
@Component({
  selector: 'app-parent',
  imports: [ChildComponent],
  template: `
    <p>Loaded: {{ loaded }}</p>   <!-- checked BEFORE the child -->
    <app-child (ready)="loaded = true" />
  `,
})
export class ParentComponent { loaded = false; }

@Component({ selector: 'app-child', template: `child` })
export class ChildComponent {
  ready = output<void>();
  ngOnInit() { this.ready.emit(); } // parent binding already evaluated as false
}
```

The parent text was rendered as `false`, then the child emitted and set `loaded = true`; the verification pass sees `true`.

### Another cause: getters that return different values

```ts
get now() { return new Date(); }   // new object every read -> differs between passes
```

### Ways to fix it (in order of preference)

1. **Fix the data flow.** Compute the value in the parent or derive it from state instead of pushing it up during a lifecycle hook.
2. **Use signals / `computed`.** A signal changed during a check schedules another refresh and is handled by the reactive system. Writing a signal inside `ngOnInit` of a child that a parent template read still can produce the error in zone-based dev mode, but zoneless and signal-driven updates re-run the check rather than throw in most cases. Do not rely on this; design for one-direction flow.
3. **Move the change to after render:** `afterNextRender(() => this.value.set(...))` for DOM-measurement-dependent state.
4. **Defer with a microtask/timer** (`Promise.resolve().then(...)`, `setTimeout`). This works but hides design issues and can add a flash.
5. **`cdr.detectChanges()`** after changing state inside a hook, so the view is consistent before the verification pass. This is a patch, not a design.

```ts
// Defer pattern (legacy but common)
ngAfterViewInit() {
  Promise.resolve().then(() => (this.height = this.el.nativeElement.offsetHeight));
}
```

### Not caught in production

The check is disabled in production builds, so the app does not throw; it may display stale values. Treat the dev error as a real bug.

### Exhaustive checkNoChanges (newer)

By default the verification pass skips OnPush components that are not dirty. The `provideCheckNoChangesConfig({ exhaustive: true, interval: 1000 })` provider (developer preview, introduced in v20) treats every view as Eager during verification and can run periodically, which is useful for finding hidden stale-state bugs in zoneless migrations.

```ts
import { provideCheckNoChangesConfig } from '@angular/core';

bootstrapApplication(App, {
  providers: [provideCheckNoChangesConfig({ exhaustive: true, interval: 1000 })],
});
```

---

## 12. Zoneless Change Detection

**Zoneless** means Angular runs without zone.js. Change detection is driven by explicit notifications instead of patched async APIs.

Enabling it:

```ts
// app.config.ts
import { ApplicationConfig, provideZonelessChangeDetection } from '@angular/core';

export const appConfig: ApplicationConfig = {
  providers: [provideZonelessChangeDetection()],
};
```

Then remove `zone.js` from the build and test polyfills in `angular.json`:

```json
"polyfills": []
```

and remove the `import 'zone.js'` lines and the `zone.js` dependency if you no longer need it (and `zone.js/testing` for tests).

Version notes:

| Version | State |
| --- | --- |
| v18 | `provideExperimentalZonelessChangeDetection` (experimental) |
| v20 | Renamed to `provideZonelessChangeDetection`, developer preview |
| v20.2 | Stable |
| v21 and later | New applications are zoneless by default; v22 CLI verified: `ng new` omits zone.js unless you pass `--no-zoneless` |

(The v18 to v21 milestones are from my knowledge of the release notes; the v22 default I verified from the installed schematics.)

### Benefits

- Smaller bundle and faster startup (no zone.js, no patched APIs).
- Better debugging: clean stack traces.
- Compatibility with native `async/await` and with newer browser APIs (no down-leveling).
- Fine-grained updates: only views that are marked get refreshed.
- Better Core Web Vitals in many apps, because no CD pass runs for unrelated events.
- Simpler micro-frontend and embedding stories (no global patching).

### Interaction with existing zone providers

You can combine strategies during migration: an app can use `provideZoneChangeDetection({ eventCoalescing: true })` (zone-based) or `provideZonelessChangeDetection()` (zoneless), not both. Provide one.

```ts
// zone-based, still valid
providers: [provideZoneChangeDetection({ eventCoalescing: true })]
```

In older NgModule apps the equivalent is `bootstrapModule(AppModule, { ngZoneEventCoalescing: true })`.

---

## 13. What Triggers Change Detection Without Zone

In a zoneless app the Angular scheduler (`ChangeDetectionScheduler`) runs `tick()` **only** when notified. The notification sources are:

| Trigger | Notes |
| --- | --- |
| `ChangeDetectorRef.markForCheck()` | Marks and schedules. |
| A signal read in a template changes | The main mechanism. |
| A listener bound in a template runs | `(click)`, host listeners, outputs. |
| The `async` pipe receives a value | It calls `markForCheck()`. |
| `ComponentRef.setInput()` | Used by the router for `withComponentInputBinding` and by dynamic creation. |
| Attaching/detaching a view (`ViewContainerRef` insert/remove) | Marks the view. |
| `ApplicationRef.tick()` | Explicit full tick. |
| `ComponentFixture.detectChanges()` in tests | Test-level. |
| `AfterRender` hooks signalling updates | Via signals. |

What does **not** trigger it: assigning a plain field in a `setTimeout`, a `subscribe` callback, or a `Promise.then`.

```ts
@Component({
  selector: 'app-demo',
  template: `<p>{{ message }}</p>`,   // plain field
})
export class DemoComponent {
  message = 'loading';
  constructor() {
    fetch('/api/hello').then(r => r.text()).then(t => (this.message = t)); // NOT shown in zoneless
  }
}
```

Fix: `message = signal('loading')` and `this.message.set(t)`.

### Stability and SSR: PendingTasks

Zone-based apps know when the app is "stable" because zone tracks tasks. Zoneless apps have no such tracking, so SSR and tests need to know when async work such as an HTTP call is outstanding. Angular's own APIs (HttpClient, router, `resource`) register pending tasks automatically. For your own async work, use `PendingTasks`:

```ts
import { PendingTasks, inject } from '@angular/core';

const pending = inject(PendingTasks);

async function loadSomething() {
  return pending.run(async () => {
    const res = await fetch('/api/data');
    return res.json();
  });
}
```

During SSR, Angular waits for pending tasks before serializing the page; without them, a zoneless app may be rendered before your data arrives.

### Error handling

Zone's `onError` is replaced by `ErrorHandler` plus the global-error listeners. In zoneless mode Angular installs listeners for `error` and `unhandledrejection`, so uncaught errors are reported to `ErrorHandler` (the `provideBrowserGlobalErrorListeners()` provider; the v22 CLI template includes it in `app.config.ts`).

---

## 14. Migrating an Application to Zoneless

Recommended migration order:

1. **Adopt OnPush everywhere first.** Set `ChangeDetectionStrategy.OnPush` on all components (a schematic exists: `ng generate @angular/core:onpush-migration`-style tooling may vary by version; I could not verify the exact schematic name, so check `ng update`'s migration list). A component that works under OnPush with signals/async pipe/markForCheck almost certainly works zoneless.
2. **Make state reactive.** Convert fields used in templates to signals, use `toSignal` for Observables, `computed` for derived state. Use the signal migration schematics for inputs, outputs and queries (`ng generate @angular/core:signal-input-migration`, `signal-queries-migration`, `output-migration`, which exist in the Angular CLI; check with `ng generate @angular/core:` autocompletion for your version).
3. **Find stale-view bugs in the zone-based app first.** Add `provideCheckNoChangesConfig({ exhaustive: true, interval: 1000 })` in dev, exercise the app, and fix findings.
4. **Switch the provider.** Add `provideZonelessChangeDetection()` (and drop `provideZoneChangeDetection`).
5. **Remove zone.js** from polyfills (build and test) and from `package.json`.
6. **Replace NgZone usage.** `runOutsideAngular`/`run` can stay (they no-op) but remove dependence on `onStable`, `onMicrotaskEmpty`, `isStable`. Use `afterNextRender`, `ApplicationRef.isStable`, or `PendingTasks`.
7. **Update tests.** Remove `fakeAsync` dependence on zone (`fakeAsync` requires zone.js/testing; use the Jasmine clock / Vitest fake timers or `await fixture.whenStable()`), and use `provideZonelessChangeDetection()` in `TestBed` if tests are not zoneless already.
8. **Review third-party libraries** (section 15).

```ts
// A component that needed changes
@Component({ /* ... */ changeDetection: ChangeDetectionStrategy.OnPush })
export class SearchComponent {
  private api = inject(SearchApi);
  query = signal('');
  results = toSignal(
    toObservable(this.query).pipe(
      debounceTime(300),
      switchMap(q => this.api.search(q)),
    ),
    { initialValue: [] },
  );
}
```

### Testing zoneless components

In TestBed, `fixture.detectChanges()` works. With zoneless, calling `fixture.detectChanges()` manually is discouraged in favour of awaiting stability, because the fixture is by default auto-detecting:

```ts
TestBed.configureTestingModule({
  providers: [provideZonelessChangeDetection()],
});

const fixture = TestBed.createComponent(CounterComponent);
await fixture.whenStable(); // lets the scheduler run CD
```

(See `17-angular-testing.md` for details.)

---

## 15. Third-Party Libraries and Zoneless

A library works zoneless if it:

- uses signals, `markForCheck()` or the `async` pipe to notify Angular, and
- does not depend on zone.js to run CD after its async work.

Libraries that mutate component state from callbacks (old chart wrappers, some drag-and-drop wrappers, legacy UI kits) may stop updating views. Signs: a UI update appears only after you click somewhere else.

Checklist:

| Check | Action |
| --- | --- |
| Library docs mention zoneless | Follow the documented setup. Angular Material/CDK, Angular Router, Forms and HttpClient support zoneless. |
| Library updates view from a callback | Wrap callbacks so they set a signal or call `markForCheck`. |
| Library uses `NgZone.onStable`/`onMicrotaskEmpty` | Needs replacing with `afterNextRender`. |
| Library requires `zone.js` import | Keep zone.js loaded alongside zoneless (zone can coexist as a polyfill if absolutely required, but you lose the bundle benefit). |

Wrapping a callback-style API:

```ts
@Component({
  selector: 'app-map',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `<div #host></div><p>Center: {{ center() | json }}</p>`,
  imports: [JsonPipe],
})
export class MapComponent {
  host = viewChild.required<ElementRef<HTMLElement>>('host');
  center = signal<{ lat: number; lng: number } | null>(null);

  constructor() {
    afterNextRender(() => {
      const map = ThirdPartyMap.create(this.host().nativeElement);
      map.on('moveend', (c: { lat: number; lng: number }) => this.center.set(c)); // signal triggers CD
    });
  }
}
```

Also, `ngZone.runOutsideAngular` around third-party initialisation is still good practice for zone-based apps and harmless for zoneless ones.

---

## 16. Event Coalescing and Scheduling Options

### Event coalescing (zone-based)

Without coalescing, if a click fires handlers on a child and then bubbles to a parent, each handler could cause its own CD. **Event coalescing** merges multiple events in the same frame into one change detection pass.

```ts
bootstrapApplication(App, {
  providers: [provideZoneChangeDetection({ eventCoalescing: true })],
});
```

Related option `runCoalescing: true` coalesces `NgZone.run` calls too. Event coalescing was the default for new CLI apps in zone-based mode for several versions.

### Zoneless scheduler

In zoneless mode the scheduler already coalesces: it batches notifications and runs the tick on the next macrotask or animation frame, whichever comes first (a race between `setTimeout` and `requestAnimationFrame`), so rapid signal writes cause one render. This makes the zone-only option unnecessary.

```
signal.set(1); signal.set(2); signal.set(3);   // same turn
          |
 scheduler: mark dirty, schedule one tick
          |
   one tick renders the value 3
```

### Related: `ApplicationRef.isStable` and `whenStable`

`appRef.whenStable()` (or `fixture.whenStable()` in tests) resolves when no pending tasks and no scheduled CD remain, in both zone and zoneless modes.

### Hybrid mode (zone with signal-based scheduling)

In v18+ zone-based apps also use the new scheduler: signal changes and `markForCheck` schedule CD even outside the zone. So moving code to signals brings benefits before you remove zone.js.

---

## 17. afterNextRender and afterEveryRender

DOM reads and third-party initialisation belong after rendering, not in constructors or `ngOnInit`. Angular provides render hooks as functions (call in an injection context such as a constructor or field initialiser).

| Function | When it runs |
| --- | --- |
| `afterNextRender(fn)` | Once, after the next render completes (browser only). |
| `afterEveryRender(fn)` | After every render (browser only). Called `afterRender` before v20; I verified `afterEveryRender` exists in v22 and that it replaced `afterRender`. |
| `afterRenderEffect(fn)` | Signal-aware: runs after render when signals it read changed. |

They **do not run on the server** during SSR, which makes them the right place for `window`, `document` measurements, and DOM libraries.

```ts
import { afterNextRender, Component, ElementRef, inject, signal } from '@angular/core';

@Component({
  selector: 'app-measure',
  template: `<div class="box">Box</div><p>Height: {{ height() }}</p>`,
})
export class MeasureComponent {
  private el = inject(ElementRef<HTMLElement>);
  height = signal(0);

  constructor() {
    afterNextRender(() => {
      this.height.set(this.el.nativeElement.offsetHeight); // safe: DOM exists
    });
  }
}
```

### Phases

To avoid layout thrashing (alternating DOM reads and writes), hooks accept phases. Angular runs all `earlyRead`, then `write`, then `mixedReadWrite`, then `read` callbacks across components.

```ts
afterEveryRender({
  earlyRead: () => el.nativeElement.getBoundingClientRect().height,
  write: (height) => { el.nativeElement.style.setProperty('--h', height + 'px'); },
});
```

The value returned from one phase is passed to the next. Do not write to the DOM in a `read` phase.

### Rules

- Writing a signal inside a render hook triggers another render. This is allowed but easy to loop: do not unconditionally change a signal that the hook depends on.
- Hooks run in an injection context, so use `inject` inside the constructor, or pass `{ injector }`.
- Before these existed, code used `ngAfterViewInit` plus `isPlatformBrowser`. That still works but is not zoneless-friendly in all cases.

---

## 18. Profiling Change Detection

### Angular DevTools

A browser extension (Chrome and Firefox) with two tabs:

- **Components**: inspect the tree, inputs, signals, and (in newer versions) the injector tree and router.
- **Profiler**: record, then see each change detection cycle, which components were checked, and how long each took. Bars are colored by cost. Use it to find components that re-render often with no changes.

Procedure: open DevTools, select the Angular tab, click Record, interact with the app, Stop, then sort by time and look at the "Bubble chart" and "Flame graph".

### Browser Performance panel

The Chrome Performance panel with "Timeline" markers shows `ApplicationRef.tick` calls. Angular also exposes user-timing marks when profiling is enabled.

### In code

```ts
// quick count of how many times a template is evaluated (Eager components)
get debug() {
  console.count('CardComponent check');
  return '';
}
// template: {{ debug }}
```

Remove such probes after use.

### Dev-mode helpers

- `ng.profiler.timeChangeDetection()` was the old console helper (legacy, may be removed); prefer DevTools.
- `provideStabilityDebugging()` appears in the v22 API exports (introduced in v21.1) to help diagnose why an app never becomes stable, which matters for SSR and zoneless. I only confirmed its existence, not its exact output.

---

## 19. Performance Pitfalls and Common Mistakes

### Template method calls

```html
<!-- runs on every CD pass for Eager components -->
<p>{{ getTotal() }}</p>
<li *ngFor="let i of getFilteredItems()">...</li>
```

Replace with `computed()` signals or a pure pipe.

### Heavy work in getters

Getters are just methods: avoid sorting, filtering or formatting in them.

### Large trees without OnPush

Under Eager mode a mouse move can cause thousands of binding checks. Use OnPush, signals and `@for` with `track`.

### Missing `track` in `@for`

`@for` requires a `track` expression. A bad one (`track $index` with reordering lists) recreates DOM unnecessarily; use a stable id.

### Events that fire constantly inside the zone

`mousemove`, `scroll`, `pointermove`, `requestAnimationFrame` loops in zone-based apps trigger a tick per event. Use `runOutsideAngular`, passive listeners, or coalesce, or go zoneless and only set a signal when the view must change.

### Mutating inputs of OnPush children

Pushing items into an array passed as `@Input` does nothing for an OnPush child. Replace the reference.

### `detectChanges()` inside loops or hooks

Causes repeated work and, in `ngDoCheck`/`ngOnChanges`, sometimes infinite loops or `NG0100`.

### Subscribing without cleanup

Subscriptions kept after destroy leak memory and keep calling `markForCheck` on dead views. Use `async` pipe, `toSignal`, `takeUntilDestroyed()`.

### Side effects in effects

Setting signals in `effect()` to mirror other signals creates extra render passes. Use `computed`/`linkedSignal`.

### Forgetting that OnPush still marks on events

A `(click)` anywhere in the subtree marks the component dirty (and its ancestors) even if the handler changes nothing. That is normal and cheap.

### Comparison of mistakes and fixes

| Mistake | Symptom | Fix |
| --- | --- | --- |
| Plain field mutated in `subscribe` on OnPush | View stale | `signal`, `toSignal`, `async`, or `markForCheck` |
| In-place array mutation in a signal | View stale | `update(l => [...l, x])` |
| `NG0100` after emitting in child hook | Dev error | Move state up or derive it, avoid emitting in `ngOnInit` |
| Method call in template | Slow, repeated | `computed` or pure pipe |
| Timer inside zone | Constant CD, app never "stable" | `runOutsideAngular` or zoneless |
| Zoneless + legacy library callback | UI updates late | Set a signal / `markForCheck` in callback |
| `fakeAsync` after removing zone | Error "zone.js/testing required" | Use fake timers of your test runner |
| Assigning `componentRef.instance.x` | No update | `componentRef.setInput('x', v)` |

---

## Quick Cheat Sheet

```
CD trigger (zone):      zone.js patches async APIs -> NgZone -> ApplicationRef.tick()
CD trigger (zoneless):  signal change in template | markForCheck | template listener
                        | async pipe | setInput | attach/detach view | tick()
Strategies:             OnPush (default in v22 when omitted) | Eager (= old "Default")
OnPush dirty when:      input ref changes | event in subtree | signal read changes
                        | async pipe emits | markForCheck
CDR:                    markForCheck (flag) | detectChanges (now) | detach / reattach
NgZone:                 run() re-enter | runOutsideAngular() skip CD (noop when zoneless)
Zoneless enable:        providers: [provideZonelessChangeDetection()]; polyfills: []
Hooks after render:     afterNextRender (once) | afterEveryRender | afterRenderEffect
Pending work:           inject(PendingTasks).run(asyncFn)   (SSR / stability)
Dev checks:             NG0100 = value changed between check and verify pass
                        provideCheckNoChangesConfig({ exhaustive: true, interval })
Rules of thumb:         signals for state | immutable updates | no template method calls
                        | async pipe or toSignal | track in @for | cleanup subscriptions
```

---

## Practice Questions

**1. Explain what zone.js does and how it leads to change detection running in a classic Angular app.**

<details>
<summary>Answer</summary>

zone.js monkey-patches async APIs (timers, promises, DOM events, XHR and others). When a patched task completes inside the Angular zone, `NgZone` emits `onMicrotaskEmpty`, and Angular calls `ApplicationRef.tick()`, which refreshes the component tree. It is automatic but runs after any async event, relevant or not.

</details>

**2. A component with OnPush has `count = 0` as a plain field and a `setTimeout` sets it to 5. The view still shows 0. Why, and give two fixes.**

<details>
<summary>Answer</summary>

The OnPush component was not marked dirty: no input changed, no template event fired, no signal changed. Fixes: make `count` a signal (`count = signal(0)`, `{{ count() }}`, `count.set(5)`), or inject `ChangeDetectorRef` and call `markForCheck()` after the assignment.

</details>

**3. What is the difference between `markForCheck()` and `detectChanges()`?**

<details>
<summary>Answer</summary>

`markForCheck()` only flags the view and its ancestors dirty so the next scheduled tick checks them (lazy). `detectChanges()` runs change detection immediately and synchronously on that view and its children. Prefer `markForCheck()` unless you need the DOM updated right now.

</details>

**4. What is the effect of omitting `changeDetection` on a component in Angular v22, and how does it differ from older versions?**

<details>
<summary>Answer</summary>

In v22 an omitted `changeDetection` behaves as OnPush; the explicit "check every time" strategy is `Eager` (`Default` is kept as an alias). In v21 and earlier an omitted value meant `Default`. The CLI component schematic also defaults to `OnPush` in v22.

</details>

**5. Why does the `async` pipe work well with OnPush? Name one pitfall.**

<details>
<summary>Answer</summary>

It subscribes to the Observable/Promise, exposes the latest value, calls `markForCheck()` on each emission and unsubscribes on destroy. Pitfall: each `| async` in a template is a separate subscription, so using the same cold Observable several times duplicates work (for example multiple HTTP calls). Use `@if (x$ | async; as x)`, `shareReplay`, or `toSignal`.

</details>

**6. What triggers change detection in a zoneless app, and what does not?**

<details>
<summary>Answer</summary>

Triggers: signal changes read in templates, `markForCheck()`, template/host listeners running, the `async` pipe receiving a value, `ComponentRef.setInput`, view attach/detach, and an explicit `ApplicationRef.tick()`. Not triggers: assigning a plain field from `setTimeout`, `subscribe` or `Promise.then` callbacks.

</details>

**7. Describe the steps to migrate an app to zoneless.**

<details>
<summary>Answer</summary>

Move components to OnPush; convert template state to signals (`toSignal`, `computed`, signal inputs); use `provideCheckNoChangesConfig({ exhaustive: true })` to find stale views; add `provideZonelessChangeDetection()`; remove `zone.js` (and `zone.js/testing`) from polyfills; replace `NgZone.onStable`/`onMicrotaskEmpty` usage with `afterNextRender` or `PendingTasks`; update tests that rely on `fakeAsync`; verify third-party libraries notify Angular via signals or `markForCheck`.

</details>

**8. When do you use `ngZone.runOutsideAngular`, and what must you remember afterwards?**

<details>
<summary>Answer</summary>

For frequent async events (mousemove, scroll, animation loops, chart/map libraries) that should not trigger change detection in a zone-based app. Afterwards, if the work changes UI state, you must notify Angular: re-enter with `ngZone.run`, call `markForCheck()`, or set a signal. In zoneless apps `runOutsideAngular` is a no-op wrapper.

</details>

**9. What causes `ExpressionChangedAfterItHasBeenCheckedError` and how do you fix it properly?**

<details>
<summary>Answer</summary>

In dev mode Angular does a second verification pass; if a binding's value differs from the first pass (for example a child emits an event in `ngOnInit` that changes a parent field already rendered, or a getter returns a new object each read), it throws NG0100. Proper fixes: restore one-way data flow (derive values in the parent, use `computed`), move DOM-dependent work to `afterNextRender`, and only as a patch defer with a microtask or call `detectChanges()`.

</details>

**10. Why do `afterNextRender` hooks not run on the server, and what are they used for?**

<details>
<summary>Answer</summary>

Render hooks execute only in the browser because they are meant for DOM access. They are used to measure elements, initialise DOM-dependent third-party libraries and read layout after the view is rendered, so you avoid `window`/`document` errors during SSR. `afterNextRender` runs once; `afterEveryRender` runs after each render and supports phases (`earlyRead`, `write`, `mixedReadWrite`, `read`) to avoid layout thrashing.

</details>
