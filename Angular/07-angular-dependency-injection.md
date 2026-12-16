# Angular Dependency Injection

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Dependency Injection Is](#1-what-dependency-injection-is)
2. [Injectable Services and providedIn](#2-injectable-services-and-providedin)
3. [inject vs Constructor Injection](#3-inject-vs-constructor-injection)
4. [Provider Types](#4-provider-types)
5. [InjectionToken](#5-injectiontoken)
6. [The Injector Hierarchy](#6-the-injector-hierarchy)
7. [Component providers and viewProviders](#7-component-providers-and-viewproviders)
8. [Scopes and Lifetimes](#8-scopes-and-lifetimes)
9. [Resolution Modifiers Optional Self SkipSelf Host](#9-resolution-modifiers-optional-self-skipself-host)
10. [Injection Context and runInInjectionContext](#10-injection-context-and-runininjectioncontext)
11. [Creating Injectors Manually](#11-creating-injectors-manually)
12. [Multi Providers](#12-multi-providers)
13. [EnvironmentProviders and provideXxx Functions](#13-environmentproviders-and-providexxx-functions)
14. [App Initializers and Environment Initializers](#14-app-initializers-and-environment-initializers)
15. [Tree-Shakable Providers](#15-tree-shakable-providers)
16. [Circular Dependencies](#16-circular-dependencies)
17. [Testing with DI](#17-testing-with-di)
18. [Common Errors and Fixes](#18-common-errors-and-fixes)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. What Dependency Injection Is

**Dependency injection (DI)** is a design pattern where a class does not create the objects it needs; it **asks** for them, and a framework supplies them.

Without DI:

```ts
class OrderPage {
  private api = new ApiService(new HttpClient(...), new Logger());   // tight coupling
}
```

With DI:

```ts
class OrderPage {
  private api = inject(ApiService);        // Angular builds and supplies it
}
```

Why it matters:

- **Decoupling**: a component depends on an abstraction ("something that can load orders"), not on how it is built.
- **Testability**: swap the real service for a fake in tests.
- **Shared instances**: one `AuthService` for the whole app without globals.
- **Configuration**: the same token can map to different implementations in different places (dev vs prod, per route, per component).
- **Lifecycle management**: Angular creates instances lazily and destroys them with their injector.

Angular's DI vocabulary:

| Term | Meaning |
|---|---|
| **Dependency / service** | the thing being requested |
| **Token** | the key used to look it up: a class, an `InjectionToken`, or an abstract class |
| **Provider** | a recipe that says how to create the value for a token |
| **Injector** | the container that holds providers and cached instances, and resolves tokens |
| **Injection context** | the places where `inject()` is allowed |

```
inject(Token)  ->  Injector looks for a provider of Token
                      found? create (first time) or reuse cached instance
                      not found? ask the parent injector ... finally throw NullInjectorError
```

---

## 2. Injectable Services and providedIn

A service is a plain class marked `@Injectable`.

```ts
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';

@Injectable({ providedIn: 'root' })
export class UserService {
  private http = inject(HttpClient);

  getUser(id: number) {
    return this.http.get<User>(`/api/users/${id}`);
  }
}
```

`providedIn` registers the provider **automatically** at that level, with no `providers` array entry needed.

| `providedIn` | Where it is registered | Instances |
|---|---|---|
| `'root'` | the root **environment injector** (the application) | one per application; lazily created on first injection; tree-shakable |
| `'platform'` | the platform injector, shared by all Angular apps on the page | one per platform (micro-frontends, multiple bootstraps) |
| `'any'` | each environment injector that injects it (for example every lazy-loaded route injector gets its own copy) | one per injector. **Deprecated** in current Angular typings; prefer explicit route/environment providers |
| `null` / omitted | nowhere. You must add it to a `providers` array yourself | depends where you provide it |
| NgModule class | that module's injector | **Deprecated**; legacy |

Guidance:

- `providedIn: 'root'` is the default choice for app-wide singletons.
- Omit `providedIn` when you want to control scope by listing the service in a component, directive, or route `providers`.
- Without `@Injectable`, a class can still be provided if it has no constructor parameters (or uses only `inject()`), but `@Injectable` is the convention and is required for constructor injection in many setups.

```ts
@Injectable()                     // no providedIn: scoped by whoever provides it
export class WizardState { step = signal(0); }

@Component({
  selector: 'app-wizard',
  providers: [WizardState],       // a fresh WizardState for each wizard instance
  template: `...`,
})
export class WizardComponent { state = inject(WizardState); }
```

Services are **classes**, but values can also be functions, configuration objects, or primitives via tokens (section 5).

---

## 3. inject vs Constructor Injection

### The `inject()` function (recommended)

```ts
import { Component, inject } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';

@Component({ selector: 'app-detail', template: `...` })
export class DetailComponent {
  private route = inject(ActivatedRoute);
  private router = inject(Router);
  private users = inject(UserService);
  private destroyRef = inject(DestroyRef);
}
```

### Constructor injection (older, still supported)

```ts
export class DetailComponent {
  constructor(
    private route: ActivatedRoute,
    private router: Router,
    private users: UserService,
  ) {}
}
```

Angular reads the parameter **types** (emitted metadata) to determine tokens. For a non-class token you need `@Inject(TOKEN)`.

### Why `inject()` is preferred

| | `inject()` | Constructor |
|---|---|---|
| Inheritance | subclass needs no `super(...)` with parent's deps | must forward every dependency |
| Functions | usable in guards, resolvers, interceptors, factories, helper functions | not possible |
| Typing tokens | `inject(TOKEN)` fully typed, no `@Inject` | `@Inject(TOKEN)` decorator |
| Field initializers | yes | no (needs constructor body) |
| Decorators | none needed | metadata emit required |
| Reuse | functions like `injectDestroy()` can wrap it | no |

```ts
// reusable "injection function"
export function injectQueryParam(name: string) {
  const route = inject(ActivatedRoute);
  return toSignal(route.queryParamMap.pipe(map(p => p.get(name))), { initialValue: null });
}

@Component({...})
export class ListComponent {
  q = injectQueryParam('q');
}
```

### Where `inject()` works

Only in an **injection context** (section 10): constructors, field initializers, factory functions of providers, `InjectionToken` factories, and functions invoked by those. Functional route guards, resolvers and HTTP interceptors are run by Angular in an injection context, so `inject()` works there.

Calling `inject()` in `ngOnInit`, in an event handler, or in a `setTimeout` throws NG0203.

---

## 4. Provider Types

A provider is `{ provide: TOKEN, ...recipe }`. There are four recipes plus a shorthand.

### Class shorthand

```ts
providers: [UserService]
// same as
providers: [{ provide: UserService, useClass: UserService }]
```

### useClass: substitute another class

```ts
abstract class Logger { abstract log(msg: string): void; }

@Injectable() class ConsoleLogger extends Logger { log(m: string) { console.log(m); } }
@Injectable() class RemoteLogger  extends Logger { log(m: string) { /* POST */ } }

providers: [{ provide: Logger, useClass: environment.prod ? RemoteLogger : ConsoleLogger }]
```

Using an **abstract class** as the token is a common trick: it exists at runtime (interfaces do not), so it works as a key.

### useValue: a fixed value

```ts
providers: [{ provide: API_URL, useValue: 'https://api.example.com' }]
```

Good for config objects, constants, and mocks in tests.

### useFactory: compute the value

```ts
providers: [{
  provide: Logger,
  useFactory: (config: AppConfig, http: HttpClient) =>
    config.remoteLogging ? new RemoteLogger(http) : new ConsoleLogger(),
  deps: [AppConfig, HttpClient],      // legacy style: list dependencies
}]
```

In modern code the factory can call `inject()` and `deps` is not needed:

```ts
{
  provide: Logger,
  useFactory: () => (inject(AppConfig).remoteLogging ? new RemoteLogger(inject(HttpClient)) : new ConsoleLogger()),
}
```

### useExisting: alias to another token

```ts
providers: [
  ConsoleLogger,
  { provide: Logger, useExisting: ConsoleLogger },   // Logger resolves to the same ConsoleLogger instance
]
```

`useClass` would create a **second** instance; `useExisting` reuses the first.

### multi: collect many values under one token

See section 12.

### Summary table

| Recipe | Creates a new instance? | Use for |
|---|---|---|
| `useClass` | yes | swapping implementations |
| `useValue` | no (given value) | constants, config, test doubles |
| `useFactory` | by calling the function | conditional/computed creation |
| `useExisting` | no (alias) | exposing one instance under two tokens |
| `multi: true` | adds to an array | plugins, interceptors, validators |

### Where providers can be declared

| Location | Scope |
|---|---|
| `@Injectable({ providedIn })` | automatically in that injector |
| `bootstrapApplication(App, { providers })` / `ApplicationConfig` | root environment injector |
| Route `providers: [...]` | environment injector for that route and its children |
| `@Component({ providers })` / `@Directive({ providers })` | node (element) injector, component and its content and view children |
| `@Component({ viewProviders })` | node injector, visible to the component's view only |
| `NgModule.providers` | legacy: module injector (root for eager modules) |

---

## 5. InjectionToken

When the dependency is not a class (a string, an object, a function, an interface), use an `InjectionToken`.

```ts
import { InjectionToken } from '@angular/core';

export interface AppConfig { apiUrl: string; retries: number; }

export const APP_CONFIG = new InjectionToken<AppConfig>('APP_CONFIG');

// provide
bootstrapApplication(App, {
  providers: [{ provide: APP_CONFIG, useValue: { apiUrl: '/api', retries: 3 } }],
});

// inject
const cfg = inject(APP_CONFIG);      // typed AppConfig
```

The string is only a **debug description** shown in error messages; identity is by object reference.

### Tree-shakable token with a default factory

```ts
export const API_URL = new InjectionToken<string>('API_URL', {
  providedIn: 'root',
  factory: () => 'https://api.example.com',   // used if nobody provides it
});

export const WINDOW = new InjectionToken<Window>('WINDOW', {
  providedIn: 'root',
  factory: () => inject(DOCUMENT).defaultView!,
});
```

Now the token works with no registration, and can still be overridden by a provider at any level (a test or a route). Because it is `providedIn: 'root'`, the bundler drops it if it is never used.

### Function tokens

```ts
export type Notify = (msg: string) => void;
export const NOTIFY = new InjectionToken<Notify>('NOTIFY', {
  providedIn: 'root',
  factory: () => (m) => console.log(m),
});
```

### Abstract class vs InjectionToken

| | Abstract class token | InjectionToken |
|---|---|---|
| Carries a typed contract | yes (methods) | yes (generic) |
| Exists at runtime | yes | yes |
| For primitives or functions | awkward | natural |
| Can include default implementation | yes | via `factory` |

### Reading attributes: `HostAttributeToken`

`inject(new HostAttributeToken('type'))` returns the static attribute value from the host element (v16.x+ replacement for `@Attribute`). The typings I inspected export `HostAttributeToken`; its usage details were not exercised here.

---

## 6. The Injector Hierarchy

Angular has **two parallel injector trees**.

```
Environment (module-ish) injector tree         Node (element) injector tree
-------------------------------------          ----------------------------
Platform injector                              (one per component/directive element)
   ^                                           <app-root>
Root environment injector                         <app-page>           providers: [...]
 (providedIn 'root', app config providers)           <app-widget>
   ^                                                     <button appX>
Route environment injectors (route providers,
 lazy-loaded route trees)
```

### Resolution algorithm

When a component calls `inject(Token)`:

1. Look in the **node injector** of the current element (component and directive `providers`/`viewProviders` on that element).
2. If not found, walk up **parent elements** in the template DOM hierarchy (their node injectors). This crosses component boundaries (subject to `viewProviders` and `@Host` rules).
3. If still not found, go to the **environment injector** that owns the component (route-level injector for routed components, otherwise the root injector), then up its parents.
4. Then the **platform injector**.
5. Not found: throw `NullInjectorError: No provider for Token!` (unless `optional`).

Rules that follow:

- **Nearest wins**: a provider closer to the requester shadows one higher up.
- Providers at the root cannot see providers at component level: DI only looks **up**, never down or sideways.
- Lazy-loaded routes and route `providers` create child environment injectors; services provided there live and die with that route (while `providedIn: 'root'` services stay global).

### Element injector example

```ts
@Component({
  selector: 'app-form-group',
  providers: [FormState],                  // new FormState per <app-form-group>
  template: `<ng-content />`,
})
export class FormGroupComponent {}

@Component({ selector: 'app-field', template: `...` })
export class FieldComponent { state = inject(FormState); }   // finds the nearest ancestor's FormState
```

```html
<app-form-group>              <!-- FormState #1 -->
  <app-field />               <!-- uses #1 -->
</app-form-group>
<app-form-group>              <!-- FormState #2 -->
  <app-field />               <!-- uses #2 -->
</app-form-group>
```

### Which injector do I get?

```ts
const env = inject(EnvironmentInjector);   // environment injector of the current context
const node = inject(Injector);             // node injector (in components/directives) or environment injector elsewhere
```

---

## 7. Component providers and viewProviders

`providers` on a component are visible to the component itself, its **view children** (its template), and its **content children** (projected content). `viewProviders` are visible only to the component's own template, not to projected content.

```ts
@Component({
  selector: 'app-tabs',
  providers: [TabRegistry],       // projected <app-tab> children can inject it
  viewProviders: [TabStyles],     // only things in app-tabs' own template can inject it
  template: `
    <app-tab-header />            <!-- can inject TabRegistry and TabStyles -->
    <ng-content />                <!-- projected children can inject TabRegistry only -->
  `,
})
export class TabsComponent {}
```

| | `providers` | `viewProviders` |
|---|---|---|
| Visible to the component | yes | yes |
| Visible to its template's children | yes | yes |
| Visible to projected content (`ng-content`) | yes | **no** |
| Typical use | state shared with children and slotted content | implementation detail hidden from users |

### Each instance gets its own service

Providing a service in a component creates one instance **per component instance**, created when the component is, destroyed when it is. If the service implements `OnDestroy`, Angular calls `ngOnDestroy` for component-level providers.

### Directive-level providers

`@Directive({ providers: [...] })` works the same way for elements the directive is attached to: useful for exposing a directive under an abstract token (for example `{ provide: NG_VALUE_ACCESSOR, useExisting: forwardRef(() => MyControl), multi: true }`).

---

## 8. Scopes and Lifetimes

| Provider location | Instance created | Destroyed |
|---|---|---|
| `providedIn: 'root'` / app config | first injection (lazy) | application destroyed |
| Route `providers` | first injection in that route's injector | route's environment injector destroyed (lazy route trees are generally kept; with route reuse strategy details, do not assume destruction on every navigation) |
| Component `providers` | when the component (or a child asking for it) first injects it | when the component is destroyed (`ngOnDestroy` called) |
| `providedIn: 'any'` | per environment injector | with that injector |
| `providedIn: 'platform'` | platform | platform destroyed |

Practical decisions:

- **Global singleton** (auth, config, cache): `providedIn: 'root'`.
- **Feature state that should reset when the user leaves the feature**: route-level `providers`, or a component-level provider on the feature's root component.
- **Per-instance state** (wizard, table, form group): component `providers`.
- **Services should not hold a reference to a component** to avoid leaks.
- Singletons are created lazily: a root service not injected anywhere never gets instantiated (its constructor never runs).

### Destroy hooks

```ts
@Injectable({ providedIn: 'root' })
export class Socket {
  private destroyRef = inject(DestroyRef);
  private ws = new WebSocket('wss://example');
  constructor() { this.destroyRef.onDestroy(() => this.ws.close()); }
}
```

`DestroyRef` is injectable in components, directives, services and environment injectors, and fires when the owning scope is destroyed. Services may also implement `ngOnDestroy`.

---

## 9. Resolution Modifiers Optional Self SkipSelf Host

By default `inject(Token)` walks up the whole tree and throws if nothing is found. **Resolution modifiers** change that.

### Options object (modern)

```ts
import { inject } from '@angular/core';

const maybe  = inject(Analytics, { optional: true });     // T | null, no error if missing
const own    = inject(Store, { self: true });             // only this element's injector
const parent = inject(Store, { skipSelf: true });         // start at parent, skip own
const near   = inject(Store, { host: true });             // stop at the host element boundary
const both   = inject(Store, { optional: true, skipSelf: true });
```

### Decorator forms (constructor injection, legacy)

```ts
constructor(
  @Optional() private analytics: Analytics | null,
  @Self() private own: Store,
  @SkipSelf() private parent: Store,
  @Host() private host: Store,
) {}
```

`InjectFlags` (a bitmask enum used with the old `inject(Token, InjectFlags.Optional)` signature) is **deprecated**; use the options object.

### What each does

| Modifier | Meaning |
|---|---|
| `optional` | return `null` instead of throwing when no provider is found |
| `self` | look only in the current node's own injector |
| `skipSelf` | start looking at the parent, ignoring the current node's providers |
| `host` | look up to (and including) the host element of the current component, do not continue past it into the parent view's injectors |

### Classic use: a nested tree structure

```ts
@Component({
  selector: 'app-tree-node',
  providers: [{ provide: TreeNode, useExisting: forwardRef(() => TreeNodeComponent) }],
  template: `<ng-content />`,
})
export class TreeNodeComponent {
  // the parent node, if any. skipSelf avoids injecting itself via its own provider
  parent = inject(TreeNode, { optional: true, skipSelf: true });
}
```

Without `skipSelf` the component would find its own provider and `parent` would be itself.

### Another use: override a service but delegate to the parent

```ts
@Component({
  providers: [{
    provide: Logger,
    useFactory: () => new PrefixLogger(inject(Logger, { skipSelf: true }), 'ChartWidget'),
  }],
})
export class ChartWidget {}
```

### `self` for validation of local-only providers

```ts
private state = inject(WizardState, { self: true });   // error if the component did not provide it itself
```

---

## 10. Injection Context and runInInjectionContext

An **injection context** exists while Angular is running:

- a class constructor or field initializer of something it instantiates (components, directives, pipes, services),
- a provider factory (`useFactory`, `InjectionToken` factory),
- an environment or app initializer,
- a functional guard, resolver, interceptor, `matcher`, and similar router/HTTP callbacks,
- code run inside `runInInjectionContext`.

```ts
export const authGuard: CanActivateFn = (route, state) => {
  const auth = inject(AuthService);
  const router = inject(Router);
  return auth.isLoggedIn() ? true : router.createUrlTree(['/login']);
};
```

### runInInjectionContext

When you hold an injector and need to call code that uses `inject()` (or `effect`, `toSignal`, `takeUntilDestroyed`) later:

```ts
import { EnvironmentInjector, inject, runInInjectionContext } from '@angular/core';

@Component({...})
export class ImportButton {
  private injector = inject(EnvironmentInjector);

  async run() {
    // we are in an event handler: no injection context here
    runInInjectionContext(this.injector, () => {
      const http = inject(HttpClient);          // now allowed
      toSignal(http.get('/api/x'));             // also allowed
    });
  }
}
```

`assertInInjectionContext(fn)` (in library helpers) throws a descriptive error if called outside one. Many functions (`effect`, `toSignal`, `toObservable`, `takeUntilDestroyed`, `resource`) accept an `{ injector }` option so you do not need `runInInjectionContext`.

### The async trap

The context is only active **synchronously** during the call. After an `await`, a callback, or a subscription, it is gone:

```ts
constructor() {
  const a = inject(A);                 // ok
  setTimeout(() => inject(B), 0);      // NG0203
  this.http.get('/x').subscribe(() => inject(B));  // NG0203
}
```

Fix: `inject(B)` first and keep the reference, or capture an `Injector` and use `runInInjectionContext`.

---

## 11. Creating Injectors Manually

### Injector.create: a node-less injector

```ts
import { Injector } from '@angular/core';

const child = Injector.create({
  providers: [
    { provide: Logger, useClass: ConsoleLogger },
    { provide: API_URL, useValue: '/api' },
  ],
  parent: inject(Injector),
  name: 'MyChildInjector',
});

const logger = child.get(Logger);
```

Uses only `StaticProvider`s (no `providedIn` auto-registration is created, though parent resolution still falls back to `providedIn: 'root'`).

### createEnvironmentInjector

For environment-level providers (including `EnvironmentProviders` from `provideXxx`) and lifecycle (destroy):

```ts
import { createEnvironmentInjector, EnvironmentInjector, inject } from '@angular/core';

const parent = inject(EnvironmentInjector);
const env = createEnvironmentInjector(
  [provideHttpClient(), { provide: FEATURE_FLAG, useValue: true }],
  parent,
  'feature-injector',
);

// later
env.destroy();     // runs ngOnDestroy / DestroyRef callbacks for services it created
```

### Dynamic components with a custom injector

```ts
viewContainerRef.createComponent(ModalComponent, {
  injector: Injector.create({
    providers: [{ provide: MODAL_DATA, useValue: { id: 1 } }],
    parent: this.injector,
  }),
});
```

This is how dialog libraries pass data to the created component (Angular Material's `MAT_DIALOG_DATA`, CDK portals).

### Other places that accept injectors

- `ngTemplateOutletInjector` on `NgTemplateOutlet`.
- `createComponent(Type, { environmentInjector, elementInjector })` for programmatic component creation.
- `bootstrapApplication` creates the root environment injector from `providers`.

I did not verify `createInjector` as a public API; use `Injector.create` and `createEnvironmentInjector`.

---

## 12. Multi Providers

`multi: true` makes a token resolve to an **array**, with each provider contributing one element. Many framework features rely on it.

```ts
export interface Validator { validate(v: string): string | null; }
export const VALIDATORS = new InjectionToken<Validator[]>('VALIDATORS');

providers: [
  { provide: VALIDATORS, useValue: { validate: v => (v ? null : 'required') }, multi: true },
  { provide: VALIDATORS, useClass: LengthValidator, multi: true },
  { provide: VALIDATORS, useFactory: () => new PatternValidator(/\d/), multi: true },
]

const validators = inject(VALIDATORS);   // Validator[] (3 items)
```

Rules:

- All providers for the same token must be `multi: true`; mixing multi and non-multi for one token is an error.
- Order follows registration order. Providers at a closer injector **replace** (not extend) those from a parent: the child injector's multi array contains only its own contributions.
- Typical uses: `HTTP_INTERCEPTORS` (legacy class interceptors), `NG_VALIDATORS`, `NG_ASYNC_VALIDATORS`, `NG_VALUE_ACCESSOR`, `APP_INITIALIZER` (legacy), `ENVIRONMENT_INITIALIZER`, plugin or feature registries.

```ts
@Injectable({ providedIn: 'root' })
export class PluginHost {
  plugins = inject(PLUGINS, { optional: true }) ?? [];   // optional: nobody may have registered any
}
```

---

## 13. EnvironmentProviders and provideXxx Functions

The modern convention for packaging configuration is a **`provideXxx()` function** that returns providers. Examples from Angular itself: `provideRouter`, `provideHttpClient`, `provideClientHydration`, `provideAnimations`, `provideZonelessChangeDetection`.

```ts
// app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes, withComponentInputBinding()),
    provideHttpClient(withInterceptors([authInterceptor])),
    provideZonelessChangeDetection(),
    { provide: API_URL, useValue: '/api' },
  ],
};

bootstrapApplication(AppComponent, appConfig);
```

### Writing your own

```ts
import { makeEnvironmentProviders, EnvironmentProviders } from '@angular/core';

export interface AnalyticsOptions { trackingId: string; debug?: boolean; }
export const ANALYTICS_OPTIONS = new InjectionToken<AnalyticsOptions>('ANALYTICS_OPTIONS');

export function provideAnalytics(options: AnalyticsOptions): EnvironmentProviders {
  return makeEnvironmentProviders([
    { provide: ANALYTICS_OPTIONS, useValue: options },
    AnalyticsService,
    provideAppInitializer(() => inject(AnalyticsService).init()),
  ]);
}
```

Why `EnvironmentProviders`: the type prevents the bundle of providers from being placed in a **component's** `providers` array, where environment-only features (initializers, root-level singletons) would not make sense. It is accepted by `bootstrapApplication`, route `providers`, `createEnvironmentInjector` and `ApplicationConfig`.

### Feature-style options (the `withXxx` pattern)

```ts
export function provideStore(...features: StoreFeature[]): EnvironmentProviders {
  return makeEnvironmentProviders(features.flatMap(f => f.providers));
}
export function withDevtools(): StoreFeature { return { providers: [DevtoolsService] }; }

provideStore(withDevtools(), withPersistence('local'))
```

This keeps APIs tree-shakable: only features you list are bundled. Compare to the NgModule version, `SomeModule.forRoot(config)`, which returned a `ModuleWithProviders`.

---

## 14. App Initializers and Environment Initializers

Run async or sync setup **before the app renders** (load config, fetch feature flags, initialize an SDK).

### provideAppInitializer (v19+)

```ts
import { provideAppInitializer, inject } from '@angular/core';

bootstrapApplication(App, {
  providers: [
    provideAppInitializer(async () => {
      const config = inject(ConfigService);
      await config.load();           // bootstrap waits for this promise/observable
    }),
  ],
});
```

Bootstrap is delayed until the returned promise or observable completes. A rejected promise fails bootstrap. Keep initializers fast; slow ones hold up the first paint.

### Legacy APP_INITIALIZER

```ts
providers: [{
  provide: APP_INITIALIZER,
  multi: true,
  useFactory: (cfg: ConfigService) => () => cfg.load(),
  deps: [ConfigService],
}]
```

`APP_INITIALIZER` is **deprecated since v19** in favor of `provideAppInitializer`; you will still see it in older code.

### provideEnvironmentInitializer

Runs synchronously when an **environment injector is created** (the root one, and each lazy route injector that includes it). It replaces the older `ENVIRONMENT_INITIALIZER` multi token.

```ts
provideEnvironmentInitializer(() => {
  inject(IconRegistry).registerFontClassAlias('fa', 'fa');
})
```

Use it for eager registration side effects that should run once per injector.

### Other lifecycle hooks

`provideBrowserGlobalErrorListeners()` and `ErrorHandler` replacement (`{ provide: ErrorHandler, useClass: MyHandler }`) are configured the same way.

---

## 15. Tree-Shakable Providers

A provider is **tree-shakable** if the bundler can remove it when nothing references it.

| Style | Tree-shakable? |
|---|---|
| `@Injectable({ providedIn: 'root' })` | yes: only included if some code references the class |
| `new InjectionToken('x', { providedIn: 'root', factory })` | yes |
| Listed in a `providers: [Service]` array (bootstrap, route, NgModule) | no: referenced from the array, so always included |

Why: with `providedIn`, the dependency graph points **from the service to the injector** (the service registers itself), so unused services are dead code. With a `providers` array, the injector points to the service, so it cannot be dropped.

Design implications:

- Libraries should expose services as `providedIn: 'root'` (or via `provideXxx` with features) so consumers pay only for what they use.
- Prefer `withXxx` features over giant config objects with optional heavy parts.

---

## 16. Circular Dependencies

If `A` injects `B` and `B` injects `A`, Angular reports **NG0200: Circular dependency detected for A**.

```ts
@Injectable({ providedIn: 'root' }) class A { b = inject(B); }
@Injectable({ providedIn: 'root' }) class B { a = inject(A); }   // NG0200 on first creation
```

Fixes, best first:

1. **Redesign**: extract the shared logic into a third service `C` that both use (usually the real fix).
2. **Replace one direction with events**: `B` emits a `Subject`/signal that `A` listens to.
3. **Lazy lookup**: inject the `Injector` and call `injector.get(A)` only when needed (not in the constructor).

```ts
@Injectable({ providedIn: 'root' })
class B {
  private injector = inject(Injector);
  doWork() { this.injector.get(A).thing(); }   // resolved on use, avoids creation-time cycle
}
```

4. **`forwardRef`** helps with **declaration order** in the same file (referencing a class before its definition, for example in `providers` or `useExisting`), not with real cycles:

```ts
providers: [{ provide: NG_VALUE_ACCESSOR, useExisting: forwardRef(() => MyControl), multi: true }]
```

Also watch for module/file import cycles (`A.ts` imports `B.ts` which imports `A.ts`): they cause `undefined` classes at decoration time, a different problem from a DI cycle.

---

## 17. Testing with DI

`TestBed` creates a test injector where you override providers.

```ts
import { TestBed } from '@angular/core/testing';
import { provideHttpClient } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';

describe('UserService', () => {
  let service: UserService;
  let http: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideHttpClient(),
        provideHttpClientTesting(),
        { provide: API_URL, useValue: '/test-api' },
      ],
    });
    service = TestBed.inject(UserService);
    http = TestBed.inject(HttpTestingController);
  });

  it('gets a user', () => {
    service.getUser(1).subscribe(u => expect(u.name).toBe('Ada'));
    http.expectOne('/test-api/users/1').flush({ id: 1, name: 'Ada' });
    http.verify();
  });
});
```

### Mocking a service

```ts
const fakeAuth = { isLoggedIn: signal(true), logout: jasmine.createSpy('logout') };

TestBed.configureTestingModule({
  imports: [DashboardComponent],
  providers: [{ provide: AuthService, useValue: fakeAuth }],
});
```

(With Jest use `jest.fn()`, with Vitest `vi.fn()`. New Angular projects use Vitest as the default test runner in recent versions; verify for your CLI version.)

### Overriding component-level providers

Providers declared on the component itself win over `TestBed` providers, so override on the component:

```ts
TestBed.overrideComponent(WizardComponent, {
  set: { providers: [{ provide: WizardState, useValue: fakeState }] },
});
```

### Testing functions that use inject()

```ts
it('guards', () => {
  TestBed.configureTestingModule({ providers: [{ provide: AuthService, useValue: { isLoggedIn: () => true } }] });
  const result = TestBed.runInInjectionContext(() => authGuard({} as any, {} as any));
  expect(result).toBeTrue();
});
```

`TestBed.runInInjectionContext` is the test-friendly wrapper around `runInInjectionContext`.

### Tips

- `TestBed.inject(Token)` for tokens, including `InjectionToken`.
- Reset providers per test; `TestBed` resets automatically between tests.
- Prefer `provideXxxTesting()` helpers (`provideHttpClientTesting`, `provideRouter([])`, `provideLocationMocks`) over module imports.

---

## 18. Common Errors and Fixes

| Error | Meaning | Fix |
|---|---|---|
| `NullInjectorError: No provider for X!` (NG0201) | token not found in any reachable injector | add `providedIn: 'root'`, or provide it where needed; for `HttpClient` add `provideHttpClient()`; for `Router` add `provideRouter` |
| `NG0203: inject() must be called from an injection context` | `inject` used in `ngOnInit`, handler, timeout, promise | move to field/constructor, or use `runInInjectionContext` with a stored injector |
| `NG0200: Circular dependency` | A and B depend on each other | restructure, lazy `injector.get`, shared third service |
| `NG0204: Can't resolve all parameters` | constructor param has no resolvable token (an interface or `any`) | use a class, abstract class, or `@Inject(TOKEN)` |
| Mixed multi and non-multi providers error (error code not verified) | a token used both ways | make all providers `multi: true` |
| Service injected in two places but is two instances | it is provided in a component or lazy route as well as root | provide in one place only |
| Singleton "resets" in lazy module | provided again in lazy NgModule/route `providers` | remove duplicate providers; keep root-level |
| `@Optional` dependency is `null` and code crashes | forgot to handle null | check, or provide a default |
| Provider list in a component does not see root-only provider | environment providers (`provideXxx`) cannot go in component `providers` | provide at app/route level |
| `useClass` creates a duplicate instance | wanted an alias | use `useExisting` |

Debug approach:

1. Read the full token name and the injection path in the error message.
2. Ask: which injector should supply it, and does that injector sit above the requester?
3. Check for duplicate providers (grep for the class in `providers`).
4. For route/lazy issues remember lazy routes create child environment injectors.
5. Angular DevTools can show the injector tree and the providers attached to each node.

---

## Quick Cheat Sheet

```ts
@Injectable({ providedIn: 'root' })          // app singleton, tree-shakable
export class Api { http = inject(HttpClient); }

export const TOKEN = new InjectionToken<T>('desc', { providedIn: 'root', factory: () => value });

providers: [
  Service,                                              // shorthand useClass
  { provide: Base, useClass: Impl },
  { provide: TOKEN, useValue: 42 },
  { provide: Base, useFactory: () => new Impl(inject(Dep)) },
  { provide: Alias, useExisting: Real },
  { provide: PLUGINS, useClass: P1, multi: true },
]

inject(Token)                                   // required
inject(Token, { optional: true })               // T | null
inject(Token, { self: true })  // { skipSelf: true }  { host: true }
inject(EnvironmentInjector); inject(Injector); inject(DestroyRef);
runInInjectionContext(injector, () => inject(X));
Injector.create({ providers, parent });
createEnvironmentInjector(providers, parentEnvInjector);
provideAppInitializer(async () => { await inject(Cfg).load(); });
makeEnvironmentProviders([...]);
```

| Topic | Remember |
|---|---|
| `providedIn` | `'root'` app singleton; `'platform'` shared across apps; `'any'` deprecated |
| Preferred syntax | `inject()` over constructor parameters |
| Lookup order | node injectors (element tree) then environment injectors (route, root) then platform |
| DI looks | up only, nearest provider wins |
| `providers` vs `viewProviders` | viewProviders hidden from projected content |
| Modifiers | `optional`, `self`, `skipSelf`, `host`; `InjectFlags` deprecated |
| Injection context | constructor, field initializers, factories, functional guards and interceptors; lost after `await` |
| Multi | token becomes an array; closer injector replaces parent's array |
| `EnvironmentProviders` | from `makeEnvironmentProviders`; for app, route, and environment injectors only |
| Initializers | `provideAppInitializer` (v19+), `APP_INITIALIZER` deprecated, `provideEnvironmentInitializer` |
| Tree-shaking | `providedIn` style is shakable; `providers` arrays are not |
| Testing | `TestBed.configureTestingModule({ providers })`, `TestBed.inject`, `TestBed.runInInjectionContext` |

---

## Practice Questions

**1. What happens when two components each inject `UserService` with `providedIn: 'root'`? What if one of them also lists it in its `providers` array?**

<details><summary>Answer</summary>

Without the extra listing both receive the same root singleton. If one component lists `UserService` in its `providers`, that component (and its children) gets a **new, separate instance** from the component's node injector, because the nearest provider wins. The other component still uses the root instance.

</details>

**2. Why does `inject(HttpClient)` in `ngOnInit` fail while the same call in a field initializer works?**

<details><summary>Answer</summary>

`inject()` only works in an injection context, which exists while Angular is constructing the class (constructor and field initializers) and in factories, initializers, functional guards and interceptors. `ngOnInit` runs later from a lifecycle call, outside the context, so it throws NG0203. Capture the dependency in a field, or save an `Injector` and use `runInInjectionContext`.

</details>

**3. Explain the difference between `useClass` and `useExisting`.**

<details><summary>Answer</summary>

`useClass` instantiates the given class, so two tokens mapped with `useClass` to the same class yield two instances. `useExisting` makes a token an alias that resolves to whatever the other token resolves to, reusing the same instance. Use `useExisting` to expose one object under an abstract token and its concrete token.

</details>

**4. Create a token `API_URL` that defaults to `'/api'` without needing a provider anywhere.**

<details><summary>Answer</summary>

```ts
export const API_URL = new InjectionToken<string>('API_URL', {
  providedIn: 'root',
  factory: () => '/api',
});
```

It is tree-shakable, and any injector (an app config, route, component, or test) can still override it with `{ provide: API_URL, useValue: '/other' }`.

</details>

**5. What do `@Optional`, `@Self`, `@SkipSelf` and `@Host` mean, and what is the modern equivalent?**

<details><summary>Answer</summary>

`optional`: return null instead of throwing. `self`: only the current element's injector. `skipSelf`: begin at the parent. `host`: stop at the host element boundary of the current component. The modern equivalent is the options object of `inject`: `inject(Token, { optional: true, self: true, skipSelf: true, host: true })`. The older `InjectFlags` bitmask is deprecated.

</details>

**6. What is the difference between `providers` and `viewProviders` on a component?**

<details><summary>Answer</summary>

Both are visible to the component and its template's children. `providers` are also visible to content projected through `<ng-content>` (and content queries), whereas `viewProviders` are hidden from projected content. Use `viewProviders` for implementation details that the component's users should not be able to inject.

</details>

**7. How does `multi: true` behave, and why might a child injector "lose" parent multi providers?**

<details><summary>Answer</summary>

All providers sharing a token with `multi: true` contribute elements to an array that `inject(TOKEN)` returns, in registration order. A child injector that registers its own `multi` providers for the same token gets an array of only its own contributions; it replaces the parent's array rather than extending it. Mixing multi and non-multi providers for one token is an error.

</details>

**8. Why use `makeEnvironmentProviders` for a `provideAnalytics()` function?**

<details><summary>Answer</summary>

It returns the opaque `EnvironmentProviders` type, which can be used in `bootstrapApplication`, route `providers`, `ApplicationConfig` and `createEnvironmentInjector`, but not in a component or directive `providers` array. That protects environment-level setup (app initializers, singletons) from being misplaced, and the function style lets users opt into features with `withXxx` helpers while remaining tree-shakable.

</details>

**9. How do you run an async config load before the app renders, and what replaced `APP_INITIALIZER`?**

<details><summary>Answer</summary>

Add `provideAppInitializer(async () => { await inject(ConfigService).load(); })` to the application providers (Angular 19+). Bootstrap waits for the returned promise or observable. `APP_INITIALIZER` (a multi token with a factory returning a function) is deprecated since v19 but still works; `provideEnvironmentInitializer` replaces `ENVIRONMENT_INITIALIZER` for synchronous per-injector setup.

</details>

**10. Two services inject each other and the app throws NG0200. List three ways to resolve it.**

<details><summary>Answer</summary>

(1) Extract the shared logic into a third service that both inject, which removes the cycle. (2) Replace one direction with an event stream (a `Subject` or signal) so the dependency becomes a subscription. (3) Inject `Injector` and call `injector.get(Other)` lazily at call time, not in the constructor. `forwardRef` only fixes class declaration ordering in the same file and does not resolve a true cycle.

</details>
