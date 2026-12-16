# Angular Advanced Topics

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Dynamic Components: the Big Picture](#1-dynamic-components-the-big-picture)
2. [ViewContainerRef.createComponent](#2-viewcontainerrefcreatecomponent)
3. [The createComponent Function](#3-the-createcomponent-function)
4. [NgComponentOutlet](#4-ngcomponentoutlet)
5. [Inputs, Outputs and Bindings on Dynamic Components](#5-inputs-outputs-and-bindings-on-dynamic-components)
6. [Custom Elements with @angular/elements](#6-custom-elements-with-angularelements)
7. [Web Workers](#7-web-workers)
8. [Service Workers and PWA](#8-service-workers-and-pwa)
9. [SwUpdate and Push Notifications](#9-swupdate-and-push-notifications)
10. [Ivy, the Compiler, AOT vs JIT](#10-ivy-the-compiler-aot-vs-jit)
11. [Renderer2 and DOM Safety](#11-renderer2-and-dom-safety)
12. [Platform, DOCUMENT and WINDOW Tokens](#12-platform-document-and-window-tokens)
13. [Error Handling: ErrorHandler and Global Handlers](#13-error-handling-errorhandler-and-global-handlers)
14. [Schematics and Custom Builders](#14-schematics-and-custom-builders)
15. [Micro-Frontends](#15-micro-frontends)
16. [Performance Internals: Pipes, Directives and Structural Sharing](#16-performance-internals-pipes-directives-and-structural-sharing)
17. [Debugging with ng.profiler and DevTools](#17-debugging-with-ngprofiler-and-devtools)
18. [The Injector Tree Internals](#18-the-injector-tree-internals)
19. [Template Type Checking and Generic Components](#19-template-type-checking-and-generic-components)
20. [Quick Cheat Sheet](#quick-cheat-sheet)
21. [Practice Questions](#practice-questions)

---

## 1. Dynamic Components: the Big Picture

A normal component appears because its selector is in a template. A **dynamic component** is created from code at runtime: modals, toasts, dashboards with user-chosen widgets, plugin systems, wizards whose steps come from config.

```
Static:   template says <app-chart/>            -> compiler knows it at build time
Dynamic:  code says createComponent(Chart)      -> decided at runtime, may be lazy loaded
```

| Tool | Where the component renders | Typical use |
|---|---|---|
| `ViewContainerRef.createComponent` | Inside a view container (a spot in the template) | Widgets/outlets in a known location |
| `createComponent()` function | Anywhere you give it as `hostElement`, attached manually | Overlays, toasts, bootstrapping into arbitrary DOM |
| `NgComponentOutlet` | Declarative, in the template | Simple "render this class here" |
| `@defer` | Declarative lazy loading of known components | Lazy UI without runtime class choice |

Before Ivy (v9) you needed `ComponentFactoryResolver` and `entryComponents`. Both are obsolete: you pass the component **class** directly.

---

## 2. ViewContainerRef.createComponent

```ts
import { Component, ViewContainerRef, viewChild, inject, ComponentRef } from '@angular/core';

@Component({
  selector: 'app-host',
  template: `
    <button (click)="show()">Show alert</button>
    <button (click)="hide()">Hide</button>
    <ng-container #slot />   <!-- anchor: components are inserted as siblings AFTER it -->
  `,
})
export class Host {
  private slot = viewChild.required('slot', { read: ViewContainerRef });
  private ref?: ComponentRef<Alert>;

  show() {
    this.slot().clear();
    this.ref = this.slot().createComponent(Alert);
    this.ref.setInput('message', 'Saved!');
  }

  hide() {
    this.ref?.destroy();
  }
}
```

Points:

- The `ViewContainerRef` is obtained by querying an anchor with `read: ViewContainerRef` or by injecting it in a directive (`inject(ViewContainerRef)`, which refers to the host element's position).
- New views are inserted **after** the anchor element, not inside it.
- `createComponent(Cmp, { index, injector, environmentInjector, projectableNodes, ngModuleRef })` options let you control position, a custom injector and content projection.
- `projectableNodes` is an array of node arrays, one per `<ng-content>` slot.
- Lazy loading on demand:

```ts
async openChart() {
  const { ChartComponent } = await import('./chart/chart');
  this.slot().createComponent(ChartComponent);
}
```

- Cleanup: `ref.destroy()` removes the component and runs `ngOnDestroy`. `vcr.clear()` destroys all of them. Destroying the parent also destroys children created in its container.
- `ref.instance` is the class instance, `ref.location` the host `ElementRef`, `ref.changeDetectorRef`, `ref.hostView`, and `ref.onDestroy(cb)`.

---

## 3. The createComponent Function

Use the standalone `createComponent` from `@angular/core` when there is no view container, e.g. a toast service that appends to `document.body`.

```ts
import {
  ApplicationRef, ComponentRef, EnvironmentInjector, Injectable, createComponent, inject,
} from '@angular/core';
import { DOCUMENT } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class ToastService {
  private appRef = inject(ApplicationRef);
  private env = inject(EnvironmentInjector);
  private doc = inject(DOCUMENT);

  show(message: string, ms = 3000) {
    const host = this.doc.createElement('div');
    this.doc.body.appendChild(host);

    const ref: ComponentRef<Toast> = createComponent(Toast, {
      environmentInjector: this.env,
      hostElement: host,
    });
    ref.setInput('message', message);

    this.appRef.attachView(ref.hostView);   // needed so change detection runs it
    setTimeout(() => {
      ref.destroy();                         // also detaches from ApplicationRef
      host.remove();
    }, ms);
  }
}
```

Key rules:

1. `environmentInjector` is required: it supplies services (HttpClient, router, root providers).
2. `elementInjector` (optional) lets the dynamic component inherit element-level providers from a place in the tree.
3. A component created this way is **not** in any view tree until you attach `hostView` to `ApplicationRef` (or to a `ViewContainerRef`), otherwise it is never change-detected.
4. After `setInput`, with `OnPush` or zoneless, call `ref.changeDetectorRef.detectChanges()` the first time if you need the DOM immediately; otherwise it renders on the next tick.
5. Hosting an element that already exists in the DOM (`hostElement`) makes the component's selector irrelevant: Angular uses that element as the host.

---

## 4. NgComponentOutlet

Declarative dynamic rendering without writing a ViewContainerRef:

```ts
import { NgComponentOutlet } from '@angular/common';

@Component({
  selector: 'app-dashboard',
  imports: [NgComponentOutlet],
  template: `
    @for (w of widgets(); track w.id) {
      <ng-container
        *ngComponentOutlet="w.component; inputs: w.inputs; injector: w.injector" />
    }
  `,
})
export class Dashboard {
  widgets = signal<Widget[]>([
    { id: 1, component: Clock, inputs: { zone: 'UTC' } },
    { id: 2, component: Weather, inputs: { city: 'Oslo' } },
  ]);
}
```

Inputs of the directive (all begin with `ngComponentOutlet`):

| Input | Purpose |
|---|---|
| `ngComponentOutlet` | The component class (or `null` to render nothing) |
| `ngComponentOutletInputs` | Record of input values; applied with `setInput`, so signal inputs work (Angular 16.2+) |
| `ngComponentOutletInjector` | Custom `Injector` for the new component |
| `ngComponentOutletContent` | `Node[][]` projected content |
| `ngComponentOutletEnvironmentInjector` | Environment injector (e.g. for lazily loaded standalone providers) |

In microsyntax shorthand: `*ngComponentOutlet="cmp; inputs: {...}; injector: inj; content: nodes"`.

Export-as gives access to the instance (check your version's docs for availability): `<ng-container *ngComponentOutlet="cmp; inputs: i" #o="ngComponentOutlet" />` exposes `o.componentInstance`.

Behaviour: changing the component class destroys the old instance and creates a new one; changing only `inputs` updates inputs in place. Pair with a lazy load:

```ts
widget = signal<Type<unknown> | null>(null);
async load() { this.widget.set((await import('./big-widget')).BigWidget); }
```

```html
<ng-container *ngComponentOutlet="widget()" />
```

`@defer` is better when the component is known at build time; `NgComponentOutlet` is for runtime selection.

---

## 5. Inputs, Outputs and Bindings on Dynamic Components

Dynamic components have no template binding, so you must set inputs by hand.

```ts
const ref = vcr.createComponent(UserCard);
ref.setInput('user', currentUser);   // correct for @Input() and input()
ref.instance.user = currentUser;     // WRONG for signal input(): inputs are read-only signals
```

`setInput`:

- Marks the component for check (works with `OnPush`, zoneless).
- Respects input transforms and aliases (use the **public** alias name).
- Throws in dev mode for a name that is not an input.

Outputs on dynamic components:

```ts
const ref = vcr.createComponent(Dialog);
const sub = ref.instance.closed.subscribe(result => this.onClosed(result)); // output() and EventEmitter both expose subscribe
ref.onDestroy(() => sub.unsubscribe());
```

Directly subscribing to an `OutputEmitterRef` after destruction is guarded: a destroyed component's outputs throw if used. Subscribe right after creation.

### The bindings API (Angular 20+)

Newer versions let you declare bindings at creation time, closer to how templates work. Verify the exact signatures in the docs for your version since this API is recent:

```ts
import { createComponent, inputBinding, outputBinding, twoWayBinding, signal } from '@angular/core';

const title = signal('Hello');
const value = signal('');

const ref = vcr.createComponent(Dialog, {
  bindings: [
    inputBinding('title', title),                    // reactive: updates when title() changes
    inputBinding('size', () => 'large'),
    outputBinding<string>('closed', result => console.log('closed', result)),
    twoWayBinding('value', value),                   // model() input <-> signal
  ],
});
```

Compared with `setInput`, `inputBinding` keeps the input in sync as the signal changes, so you do not call `setInput` repeatedly. The same options can add directives to the dynamic host: `directives: [Tooltip, { type: Highlight, bindings: [inputBinding('color', () => 'red')] }]` (introduced with the bindings API; mark as version dependent).

### Passing data through injection instead

When the dynamic component is a modal, many teams pass data via DI tokens, which also works for components created without knowing their inputs:

```ts
export const DIALOG_DATA = new InjectionToken<unknown>('DIALOG_DATA');

const injector = Injector.create({
  providers: [{ provide: DIALOG_DATA, useValue: { id: 7 } }],
  parent: inject(Injector),
});
vcr.createComponent(Dialog, { injector });

// in Dialog
data = inject<{ id: number }>(DIALOG_DATA);
```

Angular CDK's `Dialog`/Material's `MatDialog` use exactly this pattern.

---

## 6. Custom Elements with @angular/elements

`@angular/elements` packages an Angular component as a standards-based **Custom Element** (Web Component) so it can be used in any HTML page or other framework.

```bash
ng add @angular/elements    # adds the package (and the polyfill dependency as needed)
```

```ts
// main.ts: standalone version
import { createApplication } from '@angular/platform-browser';
import { createCustomElement } from '@angular/elements';
import { Counter } from './app/counter';

(async () => {
  const app = await createApplication({ providers: [/* provideHttpClient(), ... */] });
  const element = createCustomElement(Counter, { injector: app.injector });
  customElements.define('my-counter', element);
})();
```

```html
<!-- any host page -->
<my-counter start="5" id="c1"></my-counter>
<script>
  const el = document.getElementById('c1');
  el.start = 10;                                    // property sets the Angular input
  el.addEventListener('changed', e => console.log(e.detail));   // outputs become CustomEvents
</script>
```

Mapping rules:

| Angular | Custom element |
|---|---|
| `input()` / `@Input() camelCase` | Property `camelCase` and attribute `kebab-case` (attribute values are strings; the component must coerce) |
| `output()` / `@Output() name` | `CustomEvent` named `name`, payload in `event.detail` |
| Content projection | Supported for static content at creation; dynamic projection is limited |
| Lifecycle | Component is created when element is connected, destroyed when removed |

Gotchas:

- Each element instance bootstraps its own component but shares the application injector; services are shared across elements from the same `createApplication`.
- Zone.js (if used) patches globally, and multiple Angular versions on one page need isolation (see micro-frontends).
- Styles use view encapsulation; with `ViewEncapsulation.ShadowDom` the element gets a real shadow root.
- Bundle size: you ship Angular's runtime with each independently built element bundle, so build one bundle containing many elements rather than one bundle per element.
- Whether signal-based inputs map exactly like decorator inputs: they are supported by the component metadata mechanism, but verify with a small test on your version.
- The legacy way was `platformBrowser().bootstrapModule` with `ngDoBootstrap` in an `AppModule` and `createCustomElement(Comp, { injector })` inside it.

Typical workflow: `ng build --output-hashing=none`, then concatenate or ship the `main.js` (and polyfills) to the host page.

---

## 7. Web Workers

Heavy CPU work (parsing, image processing, big sorts) blocks the main thread and freezes the UI. A Web Worker runs JavaScript on another thread.

```bash
ng generate web-worker app          # or: ng g web-worker features/report/report
```

It creates `app.worker.ts`, a `tsconfig.worker.json` and wires the build config (`webWorkerTsConfig`). Worker:

```ts
// report.worker.ts
/// <reference lib="webworker" />

addEventListener('message', ({ data }: MessageEvent<{ rows: number[] }>) => {
  const total = data.rows.reduce((a, b) => a + b, 0);
  postMessage({ total });
});
```

Using it:

```ts
@Injectable({ providedIn: 'root' })
export class ReportCalculator {
  compute(rows: number[]): Promise<number> {
    if (typeof Worker === 'undefined') {            // SSR or unsupported browser
      return Promise.resolve(rows.reduce((a, b) => a + b, 0));
    }
    return new Promise(resolve => {
      const worker = new Worker(new URL('./report.worker', import.meta.url), { type: 'module' });
      worker.onmessage = ({ data }) => { resolve(data.total); worker.terminate(); };
      worker.postMessage({ rows });
    });
  }
}
```

Rules:

- Workers have no `window`, no DOM, no Angular DI. They exchange **structured-cloneable** data (or `Transferable` objects such as `ArrayBuffer` to avoid copying).
- The `new Worker(new URL('./x.worker', import.meta.url))` exact pattern is what the build tooling recognises; do not put the URL in a variable.
- Always guard with `typeof Worker !== 'undefined'` for SSR.
- Reuse a worker rather than creating one per call; use `terminate()` when finished. Libraries like Comlink give an RPC feel.
- Not for I/O-bound work (HTTP is already asynchronous) and not worth it for tasks under a few tens of milliseconds.

---

## 8. Service Workers and PWA

A **service worker** is a script that sits between your app and the network. Angular provides `@angular/service-worker`, which caches the app shell and assets per build and serves them offline, with update handling.

```bash
ng add @angular/pwa
```

This adds `@angular/service-worker`, a `manifest.webmanifest`, icons, `ngsw-config.json`, the `serviceWorker` option in `angular.json` and registration in the app config.

```ts
// app.config.ts
import { provideServiceWorker } from '@angular/service-worker';

export const appConfig: ApplicationConfig = {
  providers: [
    provideServiceWorker('ngsw-worker.js', {
      enabled: !isDevMode(),
      registrationStrategy: 'registerWhenStable:30000',
    }),
  ],
};
```

(NgModule apps used `ServiceWorkerModule.register('ngsw-worker.js', {...})`.)

`registrationStrategy` values: `'registerWhenStable:<ms>'` (default; registers when the app is stable or after the timeout, whichever first), `'registerImmediately'`, `'registerWithDelay:<ms>'`, or a function returning an Observable.

### ngsw-config.json

```json
{
  "$schema": "./node_modules/@angular/service-worker/config/schema.json",
  "index": "/index.html",
  "assetGroups": [
    {
      "name": "app",
      "installMode": "prefetch",
      "resources": { "files": ["/favicon.ico", "/index.html", "/*.css", "/*.js"] }
    },
    {
      "name": "assets",
      "installMode": "lazy",
      "updateMode": "prefetch",
      "resources": { "files": ["/assets/**", "/*.(svg|png|jpg|webp|woff2)"] }
    }
  ],
  "dataGroups": [
    {
      "name": "api-freshness",
      "urls": ["/api/tasks/**"],
      "cacheConfig": { "strategy": "freshness", "maxSize": 100, "maxAge": "1h", "timeout": "5s" }
    }
  ]
}
```

| Concept | Meaning |
|---|---|
| `assetGroups` | Static, versioned files tied to the build (prefetch or lazy) |
| `dataGroups` | Runtime API responses, **not** versioned with the build. Strategies: `freshness` (network first, cache fallback after `timeout`) and `performance` (cache first until `maxAge`) |
| `navigationUrls` | Which URLs are treated as navigation requests and served `index.html` |
| `appData` | Free-form data attached to a version (e.g. a changelog) readable in `SwUpdate` events |

Important characteristics:

- The service worker is **only generated for production builds** (`ng build`), and requires HTTPS (or `localhost`). Test with `npx http-server -p 8080 -c-1 dist/<app>/browser`.
- Updates are **per build**: Angular hashes every file in the manifest. A new deploy is detected by fetching `ngsw.json`; the old version keeps running until the page reloads (so users never get a half-updated mix).
- The `ngsw-worker.js` and `ngsw.json` files must be served with no long-term caching. A CDN that caches them breaks updates.
- Append `?ngsw-bypass` to a URL or send the header `ngsw-bypass` to skip the service worker for a request (debugging).
- `ng build` fails the PWA Lighthouse check if the manifest or icons are missing; Lighthouse "installable" also needs HTTPS and a start URL.
- Debug at `/ngsw/state` and `chrome://serviceworker-internals`, plus DevTools Application tab. Unregister during development when behaviour is stale.

---

## 9. SwUpdate and Push Notifications

### SwUpdate: telling users about new versions

```ts
import { SwUpdate, VersionReadyEvent } from '@angular/service-worker';
import { filter } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class AppUpdateService {
  private sw = inject(SwUpdate);

  constructor() {
    if (!this.sw.isEnabled) return;

    this.sw.versionUpdates
      .pipe(filter((e): e is VersionReadyEvent => e.type === 'VERSION_READY'))
      .subscribe(e => {
        if (confirm('A new version is available. Reload now?')) {
          this.sw.activateUpdate().then(() => document.location.reload());
        }
      });

    this.sw.unrecoverable.subscribe(e => {
      console.error('SW unrecoverable:', e.reason);
      document.location.reload();     // cache is in a broken state
    });
  }

  checkNow() { return this.sw.checkForUpdate(); }  // resolves true if a new version was found
}
```

`versionUpdates` event types: `VERSION_DETECTED`, `VERSION_READY`, `VERSION_INSTALLATION_FAILED`, `NO_NEW_VERSION_DETECTED`. `VersionReadyEvent` has `currentVersion` and `latestVersion` (each with `hash` and optional `appData`).

Gotcha: do not call `checkForUpdate()` on a timer from within a zone-based app that waits for stability: a perpetual `interval` keeps `ApplicationRef.isStable` false and prevents the service worker from registering with `registerWhenStable`. Use `registerImmediately` or start polling after stability.

### Push notifications (SwPush)

Flow: your server owns a **VAPID key pair**; the browser creates a push subscription using the public key; the server sends encrypted messages to the browser's push service, which wakes the service worker.

```ts
import { SwPush } from '@angular/service-worker';

@Injectable({ providedIn: 'root' })
export class PushService {
  private push = inject(SwPush);
  private http = inject(HttpClient);
  private readonly VAPID_PUBLIC_KEY = environment.vapidPublicKey;

  async subscribe() {
    if (!this.push.isEnabled) return;
    const sub = await this.push.requestSubscription({ serverPublicKey: this.VAPID_PUBLIC_KEY });
    await firstValueFrom(this.http.post('/api/push/subscribe', sub));   // send PushSubscription JSON to your server
  }

  listen() {
    this.push.messages.subscribe(msg => console.log('push message', msg));
    this.push.notificationClicks.subscribe(({ action, notification }) => {
      console.log('clicked', action, notification);
    });
  }
}
```

The server (for example Node `web-push`) sends a payload shaped as `{ "notification": { "title": "...", "body": "...", "icon": "...", "data": { "url": "/tasks/1" } } }`; Angular's worker shows it automatically when the payload has a `notification` key. `onActionClick` in the payload can map actions to behaviours such as `navigateLastFocusedOrOpen`.

Limits: iOS Safari support requires an installed PWA; permission prompts must be tied to a user gesture; keys and subscription persistence are server concerns. This section's server-side details are stated from general Web Push knowledge, not scaffolded here.

---

## 10. Ivy, the Compiler, AOT vs JIT

**Ivy** is Angular's rendering engine and compiler since v9 (the only one since v13). Its core design ideas:

1. **Locality**: each component compiles on its own, producing a static field on the class (`ɵcmp`, `ɵdir`, `ɵpipe`, `ɵinj`, `ɵfac`). This enables tree-shaking and incremental builds.
2. **Instruction-based rendering**: the template compiles into a function made of small instructions; unused instructions are tree-shaken (hence small bundles).
3. **Incremental DOM**-like semantics: there is no virtual DOM diff. The template function runs in two modes, and update mode touches only bindings whose values changed.

### What a template becomes

```html
<h1>Hello {{ name }}</h1>
<button (click)="inc()">+</button>
```

Roughly compiled to (simplified, instruction names are internal and may change):

```ts
template: function(rf, ctx) {
  if (rf & 1) {                         // CREATE mode: run once per view
    ɵɵelementStart(0, 'h1');
    ɵɵtext(1);
    ɵɵelementEnd();
    ɵɵelementStart(2, 'button', 0);
    ɵɵlistener('click', () => ctx.inc());
    ɵɵtext(3, '+');
    ɵɵelementEnd();
  }
  if (rf & 2) {                         // UPDATE mode: run on every change detection
    ɵɵadvance(1);
    ɵɵtextInterpolate1('Hello ', ctx.name, '');
  }
}
```

Creation mode builds DOM nodes and stores them in an `LView` (an array holding nodes, bindings and state) with static info in a `TView`. Update mode walks the binding slots in order, compares the new value with the stored previous value, and updates the DOM only on difference. With signals and zoneless, views get marked dirty by the signal graph so only affected views run update mode.

### AOT vs JIT

| | AOT (ahead of time) | JIT (just in time) |
|---|---|---|
| When templates compile | At build time | In the browser at runtime |
| Ships compiler | No | Yes (`@angular/compiler`, ~100+ KB) |
| Template errors | Build time | Runtime |
| Template type checking | Yes (strictTemplates) | No |
| Default | `ng build`, `ng serve` (since v9) | Some unit-test setups, `ng build --aot=false` no longer typical |
| Security | Templates are static; no runtime template compilation | Runtime string templates possible |

Since v9, AOT is the default everywhere including dev server. JIT remains for tests (older) and for dynamic template compilation, which Angular **no longer supports as a feature**: you cannot compile arbitrary template strings at runtime without the compiler package, and it is discouraged (security and size).

Build pipeline in short: TypeScript sources -> Angular compiler (`ngtsc`) analyses decorators, type-checks templates, emits `ɵ` static definitions and `.d.ts` -> bundler (esbuild via Vite in the modern builder) -> tree-shaken output. Libraries are published in "partial Ivy" format (`ɵɵngDeclareComponent` calls) and linked at app build time by the **linker**, which lets libraries compile once and work with future minor Angular versions.

Practical consequences: decorators are metadata consumed at build time; `@Component` is not magic at runtime; `ɵ`-prefixed APIs are private; reading `Component.ɵcmp` in app code is unsupported.

---

## 11. Renderer2 and DOM Safety

`Renderer2` is an abstraction over DOM manipulation so code works on non-browser platforms (SSR with a server DOM, web workers) and so Angular can intercept (animations, encapsulation attributes).

```ts
@Directive({ selector: '[appHighlight]' })
export class Highlight {
  private el = inject(ElementRef<HTMLElement>);
  private r = inject(Renderer2);

  constructor() {
    this.r.addClass(this.el.nativeElement, 'highlighted');
    this.r.setStyle(this.el.nativeElement, 'backgroundColor', 'gold');
    const off = this.r.listen(this.el.nativeElement, 'click', () => console.log('clicked'));
    inject(DestroyRef).onDestroy(off);          // listen() returns an unlisten function
  }
}
```

Common methods: `createElement`, `createText`, `appendChild`, `insertBefore`, `removeChild`, `setAttribute`, `removeAttribute`, `addClass`, `removeClass`, `setStyle`, `removeStyle`, `setProperty`, `listen`, `selectRootElement`, `parentNode`, `nextSibling`.

Ordering of preference:

1. Template bindings: `[class.active]="on()"`, `[style.width.px]="w()"`, `[attr.aria-label]="label()"`, `(click)`, `host: { '[class.x]': 'cond()' }`. Always the first choice.
2. `Renderer2`: when you must imperatively change an element in a directive/service.
3. `ElementRef.nativeElement`: reading measurements (`getBoundingClientRect`), calling `.focus()`, integrating third-party widgets. The Angular docs warn that using it directly can expose XSS risk and breaks SSR, so guard it.

### DOM safety

- Never write `el.nativeElement.innerHTML = userInput`. This bypasses Angular's sanitizer. Use `[innerHTML]="html"` which sanitizes.
- `DomSanitizer.bypassSecurityTrustHtml/Url/ResourceUrl/Script/Style` disables sanitization for **trusted** values only. Treat every call as a security review item. See `21-angular-security.md`.
- On the server, `window`, `document`, `localStorage` may not exist: do DOM work in `afterNextRender`/`afterEveryRender` (or `isPlatformBrowser` guards) as covered in `16-angular-ssr-ssg-and-hydration.md`.
- Third-party libraries that manipulate the DOM should receive an element and be initialised in `afterNextRender`, and cleaned in `DestroyRef.onDestroy`.

```ts
constructor() {
  afterNextRender(() => {
    const chart = new ThirdPartyChart(this.canvas().nativeElement);
    inject(DestroyRef).onDestroy(() => chart.destroy());
  });
}
```

(`DestroyRef` must be injected in the constructor context, not inside the callback; capture it in a field first.)

---

## 12. Platform, DOCUMENT and WINDOW Tokens

Angular wants you to depend on tokens instead of globals, so code stays testable and SSR-safe.

| Token / API | Gives | Notes |
|---|---|---|
| `DOCUMENT` | The `Document` | From `@angular/common` in older versions; exported from `@angular/core` in recent ones (the `@angular/common` export is deprecated), check your version |
| `PLATFORM_ID` | `'browser'`, `'server'`, ... | Use with `isPlatformBrowser`/`isPlatformServer` |
| `Location` / `LocationStrategy` | URL manipulation | Prefer `Router` |
| `Title`, `Meta` | Document title/meta tags | From `@angular/platform-browser` |
| `APP_BASE_HREF`, `APP_ID` | Base path, app id | Configuration |
| `ElementRef`, `Renderer2`, `DestroyRef`, `ChangeDetectorRef` | Per-element facilities | |

There is **no built-in `WINDOW` token**. Define your own:

```ts
import { InjectionToken, inject } from '@angular/core';
import { DOCUMENT } from '@angular/core';

export const WINDOW = new InjectionToken<Window | null>('WINDOW', {
  providedIn: 'root',
  factory: () => inject(DOCUMENT).defaultView,   // null on the server
});

@Injectable({ providedIn: 'root' })
export class ViewportService {
  private win = inject(WINDOW);
  width = signal(this.win?.innerWidth ?? 1024);

  constructor() {
    if (this.win) {
      const onResize = () => this.width.set(this.win!.innerWidth);
      this.win.addEventListener('resize', onResize);
      inject(DestroyRef).onDestroy(() => this.win!.removeEventListener('resize', onResize));
    }
  }
}
```

Platform checks:

```ts
private platformId = inject(PLATFORM_ID);
if (isPlatformBrowser(this.platformId)) { localStorage.setItem('k', 'v'); }
```

Storage helpers should be wrapped in an injectable that returns `null`/no-ops on the server. In tests, provide a fake `WINDOW`/`DOCUMENT` instead of stubbing globals.

The **platform injector** (created by `platformBrowser()`/`bootstrapApplication`) holds platform-level singletons shared by multiple apps on one page; the **application** layer sits below it (see section 18).

---

## 13. Error Handling: ErrorHandler and Global Handlers

Error sources and where they land:

| Source | Default behaviour |
|---|---|
| Exception in a template, lifecycle hook, or event handler | Caught by Angular and passed to `ErrorHandler.handleError` (logs to console) |
| Uncaught exception outside Angular, unhandled promise rejection | In zone apps zone catches it and reports to `ErrorHandler`; in zoneless apps use `provideBrowserGlobalErrorListeners()` (v20+) |
| `HttpClient` failure | An error on the Observable; you handle it or it reaches `subscribe` error handler or `ErrorHandler` if unhandled |
| Router navigation error | Rejects navigation; configurable with `withNavigationErrorHandler` |
| Errors in `effect()`/`computed()` | Computed rethrows on read; effect errors go to `ErrorHandler` |

Custom global handler:

```ts
@Injectable()
export class GlobalErrorHandler implements ErrorHandler {
  private logger = inject(LoggerService);
  private toast = inject(ToastService);

  handleError(error: unknown): void {
    const err = error instanceof Error ? error : new Error(String(error));
    this.logger.error(err);                         // Sentry, Application Insights, your backend
    this.toast.show('Something went wrong');
    console.error(err);                              // keep dev visibility
  }
}

// app.config.ts
providers: [
  provideBrowserGlobalErrorListeners(),             // window 'error' and 'unhandledrejection' -> ErrorHandler (v20+)
  { provide: ErrorHandler, useClass: GlobalErrorHandler },
]
```

For HTTP, centralise in an interceptor and decide what is **expected** (4xx validation shown to the user) versus **unexpected**:

```ts
export const errorInterceptor: HttpInterceptorFn = (req, next) =>
  next(req).pipe(
    catchError((e: HttpErrorResponse) => {
      if (e.status === 401) inject(Router).navigateByUrl('/login');
      else if (e.status >= 500) inject(ToastService).show('Server error, try again');
      return throwError(() => e);                    // always rethrow so callers can react
    }),
  );
```

Router:

```ts
provideRouter(routes, withNavigationErrorHandler(e => inject(Router).navigate(['/error'])));
```

Gotchas:

- Throwing inside `ErrorHandler.handleError` makes things worse; keep it defensive.
- `catchError` returning `EMPTY` hides failures from the global handler. Decide deliberately.
- Source maps in production plus a release id are essential for useful reports.
- Errors in `afterNextRender` callbacks and `setTimeout` outside Angular (e.g. `NgZone.runOutsideAngular`) may not reach `ErrorHandler`.
- Hydration mismatch errors (NG0500 range) appear only in dev mode console.

A fuller strategy lives in `25-angular-architecture-and-best-practices.md`.

---

## 14. Schematics and Custom Builders

### Schematics

A **schematic** is a code generator/transformer. `ng generate component`, `ng add`, and `ng update` migrations are all schematics. They operate on a virtual file **Tree**, so changes are previewable with `--dry-run`.

```bash
npm install -g @angular-devkit/schematics-cli
schematics blank --name=my-schematics
```

```jsonc
// src/collection.json
{
  "schematics": {
    "feature": {
      "description": "Generate a feature folder",
      "factory": "./feature/index#feature",
      "schema": "./feature/schema.json"
    },
    "ng-add": { "factory": "./ng-add/index#ngAdd", "description": "Add to a project" }
  }
}
```

```ts
// feature/index.ts
import { Rule, apply, url, template, move, mergeWith, chain, SchematicContext, Tree } from '@angular-devkit/schematics';
import { strings } from '@angular-devkit/core';

export function feature(options: { name: string }): Rule {
  return (_tree: Tree, _ctx: SchematicContext) => {
    const source = apply(url('./files'), [
      template({ ...strings, ...options }),        // replaces <%= dasherize(name) %> in files and file names
      move(`src/app/${strings.dasherize(options.name)}`),
    ]);
    return chain([mergeWith(source)]);
  };
}
```

Run with `ng generate my-schematics:feature --name=orders`. `ng-add` runs after `ng add my-package`. Package `package.json` has `"schematics": "./src/collection.json"`. Library authors use schematics for installation and for `ng update` migrations (`"ng-update": { "migrations": "./migrations.json" }`). The `ts-morph`-like AST edits are usually done with `@schematics/angular/utility` helpers.

Everyday use: define a team schematic so every new feature gets the same folder structure, lint config and test stubs. The `ng generate` defaults can also be set in `angular.json` under `schematics` (for example `"@schematics/angular:component": { "changeDetection": "OnPush", "style": "scss" }`).

### Custom builders

A **builder** implements a CLI target (`build`, `serve`, `test`, `lint`, deploy). Targets in `angular.json` point to a builder:

```json
"deploy": { "builder": "my-tools:deploy", "options": { "bucket": "my-bucket" } }
```

```ts
import { createBuilder, BuilderContext, BuilderOutput } from '@angular-devkit/architect';

interface Options { bucket: string }

export default createBuilder<Options>(async (options, context: BuilderContext): Promise<BuilderOutput> => {
  context.logger.info(`Deploying to ${options.bucket}`);
  // run the build target first
  const run = await context.scheduleTarget({ project: context.target!.project, target: 'build' });
  const result = await run.result;
  if (!result.success) return { success: false, error: 'build failed' };
  // upload...
  return { success: true };
});
```

`builders.json` maps names to implementations and schema; `package.json` has `"builders": "builders.json"`. In Nx monorepos, **executors** are the equivalent concept. Most teams do not write builders: they use `@angular/build:application`, `:dev-server`, `:karma`/`:unit-test`, or wrap scripts with npm scripts. Write one only when the same non-trivial task must be shared across many projects.

---

## 15. Micro-Frontends

A micro-frontend architecture splits a large UI into independently built and deployed apps (a "shell" plus "remotes") owned by separate teams.

| Approach | How | Trade-offs |
|---|---|---|
| **Module Federation** (webpack) | Remote exposes modules; the shell loads them at runtime and shares dependencies as singletons | Powerful; tied to webpack. Angular's default builders are now esbuild/Vite based, so it requires the webpack-based builder and `@angular-architects/module-federation` |
| **Native Federation** | Same mental model (remotes, shell, shared deps) built on browser standards (ES modules, import maps), works with the esbuild builder | Recommended for new work (`@angular-architects/native-federation`) |
| **Web Components / Angular Elements** | Each remote is a custom element | Framework-agnostic, strong isolation, less sharing of deps and router |
| **iframes** | Whole pages embedded | Maximum isolation, worst UX/communication |
| **Monorepo with lazy routes (Nx)** | Not truly independent deploys, but team boundaries via libs and `enforce-module-boundaries` | Often the right answer before micro-frontends |

Typical federation setup:

```ts
// shell: routes load remote at runtime
export const routes: Routes = [
  {
    path: 'orders',
    loadChildren: () => loadRemoteModule('orders', './routes').then(m => m.ORDER_ROUTES),
  },
];
```

```js
// federation.config.js (native federation, remote)
const { withNativeFederation, shareAll } = require('@angular-architects/native-federation/config');
module.exports = withNativeFederation({
  name: 'orders',
  exposes: { './routes': './src/app/orders/orders.routes.ts' },
  shared: { ...shareAll({ singleton: true, strictVersion: true, requiredVersion: 'auto' }) },
});
```

(Config shape shown from the library's documented pattern; verify against the current package docs before use, as it evolves. Not scaffolded for these notes.)

Hard problems to plan for:

1. **Shared Angular version**: federated Angular must be a singleton across shell and remotes, so versions must be compatible; a mismatch yields runtime DI errors like "NG0203" or duplicate token failures.
2. **Shared state and auth**: pass through a shared library, a custom event bus, or the URL. Avoid shared mutable globals.
3. **Routing ownership**: shell owns top-level routes; remotes own child routes.
4. **Design system**: publish it as a shared library (or web components) so remotes look the same.
5. **Versioning, deployment, testing contracts**: an integration test environment is required.
6. **Cost**: more repos, more CI, more runtime failure modes. Use micro-frontends to solve **organisational** scaling, not technical taste.

---

## 16. Performance Internals: Pipes, Directives and Structural Sharing

### What runs on every change detection

```
Change detection pass over a dirty view:
  - re-evaluate every binding expression in the template (compare to previous value)
  - call every method used in the template, e.g. {{ format(x) }}   <-- runs EVERY pass
  - run impure pipes
  - run pure pipes only if their input REFERENCE changed
  - skip OnPush / signal-clean subtrees that are not dirty
```

| Construct | Re-evaluated when |
|---|---|
| Property binding / interpolation | Every check of that view (cheap compare) |
| Method call in template | Every check, always executes the method |
| Pure pipe | Only if an argument value/reference changes (result is memoized per pipe instance) |
| Impure pipe (`pure: false`, `async`) | Every check |
| `computed()` | Only when a dependency changed; otherwise cached |
| Getter | Every check, like a method |

Rules of thumb:

- Move derived data into `computed()` or a pure pipe; never run heavy work in a template method.
- A pure pipe is memoized **per usage site** (each occurrence has its own instance), so reuse across many items is not shared; `computed` or a lookup map is better for expensive per-item data.
- Pure pipes compare by identity: `items | filter:text` re-runs only if `items` is a new array. Mutating (`items.push(x)`) will not refresh it. This is why immutable updates matter.
- Prefer `@for` `track` on a stable id so DOM nodes are reused when the list is re-created.

### Directive internals

Directives that read or write the DOM on every pass (e.g. in `ngDoCheck`) are costly. Prefer inputs with signals, `host` bindings (`host: { '[class.on]': 'active()' }`, which compile into the host binding update function), and `afterNextRender` for measurements. Host listeners execute inside the event path and mark the view dirty, so avoid high-frequency listeners (`mousemove`, `scroll`) on many elements; use `fromEvent` outside change detection (`NgZone.runOutsideAngular` in zone apps) with throttling.

### Structural sharing

Structural sharing means that when data changes, **unchanged parts keep the same object reference**. Only the path to the change is copied.

```ts
// Immutable update with sharing: only `state.tasks[2]` and the containers on its path are new
state.update(s => ({
  ...s,
  tasks: s.tasks.map(t => (t.id === id ? { ...t, done: true } : t)),   // other tasks keep identity
}));
```

Why it matters:

- `OnPush` inputs, pure pipes, `track` expressions and signal `equal` checks all rely on reference equality. Stable references mean nothing re-renders for unchanged rows.
- A naive refetch that replaces the whole list with deep copies (e.g. `JSON.parse(JSON.stringify(...))` or mapping every item to a new object) invalidates **all** rows.
- Fix with: merge-by-id on refresh, libraries like Immer, `signal(value, { equal: (a, b) => a.id === b.id && a.version === b.version })`, or caching layers that implement sharing (TanStack Query's `structuralSharing`).

```ts
// merge incoming list while keeping identity for unchanged entries
function mergeById<T extends { id: number }>(prev: T[], next: T[], same: (a: T, b: T) => boolean): T[] {
  const byId = new Map(prev.map(p => [p.id, p]));
  return next.map(n => {
    const old = byId.get(n.id);
    return old && same(old, n) ? old : n;
  });
}
```

---

## 17. Debugging with ng.profiler and DevTools

### Angular DevTools (browser extension)

- **Components tab**: component tree, inspect/edit inputs and state, view signals and their dependencies in recent versions, jump to source.
- **Profiler tab**: records change-detection cycles, showing per component how long each took and which triggered, to spot heavy templates and over-checking.
- **Injector tree** view (newer versions): shows the injector hierarchy and resolution path for a provider. Check the extension's release notes for the version you use.
- Only works on dev builds (it needs debug APIs).

### Console utilities (dev mode)

Select an element in the Elements panel, then in the console `$0` is that element:

```js
ng.getComponent($0)                // component instance for this host element
ng.getOwningComponent($0)          // component that owns the template containing $0
ng.getContext($0)                  // template context (@for item, etc.)
ng.getDirectives($0)               // directives on the element
ng.getInjector($0)                 // node injector
ng.getHostElement(cmp)
ng.applyChanges(cmp)               // run change detection for that component
ng.getRootComponents($0)
ng.profiler.timeChangeDetection()  // runs CD repeatedly and logs average ms per tick (dev mode, zone-based; verify availability on your version)
```

These globals exist only when the app is in dev mode (not after `enableProdMode`/production builds). `ng.profiler.timeChangeDetection({ record: true })` additionally records a Chrome DevTools profile.

### Other debugging aids

| Tool | Use |
|---|---|
| `ExpressionChangedAfterItHasBeenCheckedError` (NG0100) | A binding changed between check and verify pass in dev mode: mostly state changed in `ngAfterViewInit` or by a child; fix with signals or move the write earlier |
| `provideExperimentalCheckNoChangesForDebug` (experimental) | Extra verification passes (name may change) |
| `ng build --configuration development` + source maps | Readable stack traces |
| `ng build --stats-json` + esbuild analyzer / `source-map-explorer` | Bundle size analysis |
| `console.log` inside `effect()` | See which signals trigger re-runs |
| `debugger`/`tap(console.log)` | RxJS flow |
| Chrome Performance panel | Long tasks, layout thrashing |
| `ng.getInjector($0).get(Token)` | Peek at service state at runtime |
| Lighthouse | Web vitals, PWA checks |

Error codes (NG0xxx) all have pages at `angular.dev/errors/NGxxxx`; search the code.

---

## 18. The Injector Tree Internals

Angular has **two parallel injector hierarchies**.

```
                    NullInjector                    (throws "No provider for X" unless optional)
                         ^
                  PlatformInjector                  (platform-level: shared between apps on the page)
                         ^
        Root EnvironmentInjector                    (bootstrapApplication providers, providedIn:'root')
                         ^
   Route EnvironmentInjector(s)                     (route.providers, lazy NgModules/routes)  -- one per route with providers
                         ^
 ──────────────────────────────────────────────────
  Element (node) injectors follow the DOM/component tree:
      AppComponent host  ->  child component host -> element with directive ...
  Each node injector holds: directive instances, `providers`, `viewProviders`
  Lookup climbs element injectors first, THEN the environment injector chain
```

### Resolution algorithm

When code calls `inject(Token)`:

1. Start at the current **node injector** (the element where the component/directive lives). If the element provides the token (via `providers`, `viewProviders`, or it is itself a directive of that token), use it.
2. Climb through parent element injectors up to the root component's host (limited by modifiers like `host`).
3. Switch to the **environment injector** chain of that view (route-level injector first, then root).
4. Then platform injector, then `NullInjector`, which throws `NullInjectorError: No provider for X` (or returns null if `optional: true`).

Modifiers on `inject(Token, options)`:

| Option | Effect |
|---|---|
| `optional: true` | Return `null` instead of throwing |
| `self: true` | Only look at the current node injector |
| `skipSelf: true` | Start at the parent (e.g. get parent's instance of the same token) |
| `host: true` | Stop at the host component boundary |

Legacy decorators `@Optional`, `@Self`, `@SkipSelf`, `@Host` are the same switches.

### `providers` vs `viewProviders`

```ts
@Component({
  selector: 'app-card',
  providers: [Logger],        // visible to the view AND projected content (ng-content children)
  viewProviders: [Theme],     // visible only to the component's own template, not projected content
  template: `<ng-content />`,
})
```

Each component instance with `providers` creates a **new** instance per element: useful for per-component state (a form-scoped store).

### Why singletons sometimes duplicate

- A service provided in a lazy route's `providers` exists once per **route injector instance**, separate from root: not a bug, a feature, but surprising.
- A service in a component's `providers` is created per component instance and destroyed with it (and its `ngOnDestroy` runs).
- Tree-shakable `providedIn: 'root'` services are created lazily at first `inject`; `providedIn: 'platform'` goes in the platform injector; `providedIn: 'any'` (rare) creates one per lazy boundary.

### Implementation sketch (Ivy)

Node injectors are not objects stored per node; they are encoded into the `LView`/`TView` arrays using a **bloom filter** per node to quickly answer "does this node (or an ancestor) provide token X?". Environment injectors are ordinary objects with a provider `Map` and `R3Injector` as implementation. Because of this, lookups through many ancestors are fast but cannot be enumerated simply; use DevTools or `ng.getInjector`.

### Programmatic injector APIs

```ts
// Run code needing DI later (e.g. in a callback)
const injector = inject(Injector);
setTimeout(() => runInInjectionContext(injector, () => inject(Router).navigate(['/'])));

// Create a child environment injector on demand
const child = createEnvironmentInjector([{ provide: FEATURE, useValue: 1 }], inject(EnvironmentInjector));

// Create a node-style injector from providers
const i = Injector.create({ providers: [{ provide: DIALOG_DATA, useValue: data }], parent: inject(Injector) });
```

`inject()` works only in an **injection context**: constructors, field initializers, factory functions, `provideAppInitializer`, route guard/resolver functions, and `runInInjectionContext`. Outside, you get NG0203.

---

## 19. Template Type Checking and Generic Components

### Type-checking levels

Angular compiles each template to a hidden **type-check block** (TypeScript code) and runs `tsc` over it, so mistakes surface at build time.

```jsonc
// tsconfig.json
{
  "angularCompilerOptions": {
    "strictTemplates": true,            // recommended: full type checking of templates
    "strictInjectionParameters": true,
    "strictInputAccessModifiers": true,
    "extendedDiagnostics": {
      "checks": {
        "nullishCoalescingNotNullable": "warning",
        "optionalChainNotNullable": "warning",
        "missingControlFlowDirective": "error"
      }
    }
  }
}
```

| Mode | Checks |
|---|---|
| (neither) basic | Only top-level expressions; no input type checks |
| `fullTemplateTypeCheck` | Embedded views (`*ngIf` bodies) too (legacy flag) |
| `strictTemplates` | Everything: input/output types, `$event` type, generics inference, `null`/`undefined`, DOM events, pipes (new projects use this) |

What `strictTemplates` catches:

```html
<app-user-card [user]="maybeUser" />       <!-- error if `user` input is User and value may be undefined -->
<input (input)="onInput($event)" />        <!-- $event is typed InputEvent/Event -->
<p>{{ user.nme }}</p>                       <!-- unknown property -->
@if (user(); as u) { {{ u.name }} }        <!-- narrowed -->
```

Escape hatches: `$any(expr)` casts to `any` (use sparingly), the non-null `expr!` operator in templates, and `@let` for local aliases with inferred types:

```html
@let total = items().length * price();
<p>Total {{ total }}</p>
```

### Generic components

Components can be generic; Angular infers the type parameter from the bound inputs, giving typed templates.

```ts
interface HasId { id: number | string }

@Component({
  selector: 'app-table',
  template: `
    <table>
      @for (row of rows(); track row.id) {
        <tr>
          @for (col of columns(); track col.key) {
            <td>{{ row[col.key] }}</td>
          }
          <td><ng-container *ngTemplateOutlet="actions() ?? null; context: { $implicit: row }" /></td>
        </tr>
      }
    </table>
  `,
  imports: [NgTemplateOutlet],
})
export class DataTable<T extends HasId> {
  rows = input.required<T[]>();
  columns = input.required<{ key: keyof T & string; header: string }[]>();
  actions = input<TemplateRef<{ $implicit: T }>>();
  selected = output<T>();
}
```

```html
<app-table [rows]="users()" [columns]="cols" (selected)="open($event)" />
<!-- T is inferred as User; $event is User; wrong column key is a compile error -->
```

For custom structural directives that expose a context, add a **context guard** so templates get typed context:

```ts
@Directive({ selector: '[appRepeat]' })
export class Repeat<T> {
  appRepeat = input.required<T[]>();       // generics inferred from the input

  static ngTemplateContextGuard<T>(dir: Repeat<T>, ctx: unknown): ctx is { $implicit: T; index: number } {
    return true;
  }
}
```

Another guard: `static ngTemplateGuard_appIf: 'binding'` makes `appIf` narrow its bound expression inside the template like `@if`.

Gotchas:

- Inference fails when the input is bound to `any`/`unknown`, producing `T = any` silently. Type your data.
- Output event types come from `EventEmitter<T>`/`output<T>()`, so declare them.
- A generic component used with an explicit type: `<app-table [rows]="rows" />` cannot receive `<app-table<User>>`; set the input types to drive inference.
- Library templates are typechecked using the published `.d.ts` metadata; unreadable inputs from old libraries show up as `any`.

---

## Quick Cheat Sheet

| Task | API |
|---|---|
| Create into a slot | `vcr.createComponent(Cmp)`; anchor with `viewChild('slot', { read: ViewContainerRef })` |
| Create anywhere | `createComponent(Cmp, { environmentInjector, hostElement })` + `appRef.attachView(ref.hostView)` |
| Declarative | `*ngComponentOutlet="cmp; inputs: {...}; injector: inj"` |
| Set input on dynamic | `ref.setInput('name', value)` (not `ref.instance.name =`) |
| Reactive bindings (v20+) | `bindings: [inputBinding('x', sig), outputBinding('e', fn), twoWayBinding('m', sig)]` |
| Web Component | `createCustomElement(Cmp, { injector })` + `customElements.define()` |
| Web worker | `ng g web-worker x`, `new Worker(new URL('./x.worker', import.meta.url), { type: 'module' })` |
| PWA | `ng add @angular/pwa`, `provideServiceWorker`, `ngsw-config.json`, prod build only |
| New version prompt | `SwUpdate.versionUpdates` filter `VERSION_READY`, `activateUpdate()` |
| Push | `SwPush.requestSubscription({ serverPublicKey })`, `messages`, `notificationClicks` |
| Global errors | `{ provide: ErrorHandler, useClass: X }` + `provideBrowserGlobalErrorListeners()` |
| DOM access order | bindings, then `Renderer2`, then `nativeElement` (in `afterNextRender`) |
| Window token | `InjectionToken` with factory `inject(DOCUMENT).defaultView` |
| Type-check | `"strictTemplates": true` in `angularCompilerOptions` |
| Debug | Angular DevTools, `ng.getComponent($0)`, `ng.profiler.timeChangeDetection()` |
| Injector lookup | node injectors (element tree) then environment injectors then platform then NullInjector |
| Perf rule | pure pipe or `computed`, never heavy method call; keep references stable (structural sharing) |
| Micro-frontend | Native Federation (esbuild) or Module Federation (webpack); share Angular as singleton |

---

## Practice Questions

**1. Why must you use `ref.setInput('x', v)` on a dynamically created component instead of `ref.instance.x = v`?**

<details><summary>Answer</summary>

`setInput` goes through Angular's input mechanism: it works with signal inputs (which are read-only), applies transforms, and marks the component for change detection (needed for `OnPush`/zoneless). Direct assignment fails for signal inputs and may not trigger a re-render.

</details>

**2. A toast created with `createComponent` and a `hostElement` never updates. What is missing?**

<details><summary>Answer</summary>

The component's view is not attached to the application, so change detection never visits it. Call `appRef.attachView(ref.hostView)` (and `ref.destroy()` when done), or insert it into a `ViewContainerRef` instead. Also confirm `environmentInjector` was provided.

</details>

**3. How does `NgComponentOutlet` differ from `@defer`?**

<details><summary>Answer</summary>

`NgComponentOutlet` renders a component class chosen at runtime (data driven). `@defer` lazily loads a component that is known at build time in the template, with triggers (viewport, idle, interaction) and placeholder/loading blocks.

</details>

**4. How are an Angular component's inputs and outputs exposed when it is wrapped with `createCustomElement`?**

<details><summary>Answer</summary>

Inputs become element properties (camelCase) and attributes (kebab-case, string values); outputs become DOM `CustomEvent`s whose payload is `event.detail`. The element creates the Angular component when connected to the DOM and destroys it on removal.

</details>

**5. What are the limits of a Web Worker in Angular?**

<details><summary>Answer</summary>

No DOM, no `window`, no Angular DI; communication only via `postMessage` with structured-cloneable (or transferable) data. Use the `new Worker(new URL(..., import.meta.url))` pattern, guard for SSR with `typeof Worker`, and use it for CPU-bound work, not I/O.

</details>

**6. Why is `ngsw-worker.js` only active in production builds, and what caching mistake breaks updates?**

<details><summary>Answer</summary>

The service worker and `ngsw.json` manifest are generated from the production build output (hashes of every file). If a CDN/server caches `ngsw.json` or `ngsw-worker.js` for a long time, clients never discover the new version, so they keep serving the old app.

</details>

**7. Describe creation mode and update mode in compiled Ivy templates.**

<details><summary>Answer</summary>

The compiled template function takes a render flag. In creation mode (`rf & 1`) it runs once and builds DOM nodes and listeners, storing them in the `LView`. In update mode (`rf & 2`) it runs on each change detection pass, compares new binding values to the stored ones and updates the DOM only where values differ (no virtual DOM).

</details>

**8. Why is there no built-in `WINDOW` token, and how do you provide one safely for SSR?**

<details><summary>Answer</summary>

Angular targets multiple platforms where `window` may not exist. Create an `InjectionToken<Window | null>` with `providedIn: 'root'` and a factory `inject(DOCUMENT).defaultView`, which is `null` on the server. Consumers must handle `null`, and tests can provide a fake.

</details>

**9. A list of 1,000 rows re-renders fully after each refetch even though only one row changed. What internals explain it and what is the fix?**

<details><summary>Answer</summary>

The refetch creates new object references for every row, so `track` identity (if tracking by object), `OnPush` row inputs, pure pipes and signal equality all see changes. Use `track row.id`, merge the incoming data by id to preserve unchanged references (structural sharing), and keep row components `OnPush` with signal inputs.

</details>

**10. Explain how `inject(Token)` is resolved and what `viewProviders` changes.**

<details><summary>Answer</summary>

Lookup starts in the current node (element) injector, climbs parent element injectors, then moves through the environment injector chain (route injectors, root), then the platform injector, then `NullInjector` which throws unless `optional: true`. `viewProviders` registers a provider visible only to the component's own template, not to content projected through `<ng-content>`, whereas `providers` is visible to both.

</details>
