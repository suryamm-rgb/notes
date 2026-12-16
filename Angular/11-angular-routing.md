# Angular Routing

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What the Router Does](#1-what-the-router-does)
2. [Setup: provideRouter and Routes](#2-setup-providerouter-and-routes)
3. [router-outlet, routerLink and routerLinkActive](#3-router-outlet-routerlink-and-routerlinkactive)
4. [Programmatic Navigation](#4-programmatic-navigation)
5. [Route Parameters, Query Parameters and Fragments](#5-route-parameters-query-parameters-and-fragments)
6. [Binding Route Data to Inputs](#6-binding-route-data-to-inputs)
7. [Static Data and Page Titles](#7-static-data-and-page-titles)
8. [Nested Routes and Relative Navigation](#8-nested-routes-and-relative-navigation)
9. [Wildcards, Redirects and pathMatch](#9-wildcards-redirects-and-pathmatch)
10. [Lazy Loading](#10-lazy-loading)
11. [Preloading Strategies](#11-preloading-strategies)
12. [Functional Guards](#12-functional-guards)
13. [Resolvers](#13-resolvers)
14. [Route-Level Providers](#14-route-level-providers)
15. [Router Events and Loading Indicators](#15-router-events-and-loading-indicators)
16. [Auxiliary (Named) Routes](#16-auxiliary-named-routes)
17. [Location, Scroll Restoration and View Transitions](#17-location-scroll-restoration-and-view-transitions)
18. [Route Reuse Strategy and Re-running Guards](#18-route-reuse-strategy-and-re-running-guards)
19. [URL Strategies: Path vs Hash](#19-url-strategies-path-vs-hash)
20. [Router State and Signals](#20-router-state-and-signals)
21. [Router Configuration and Newer Features](#21-router-configuration-and-newer-features)
22. [Testing Routes](#22-testing-routes)
23. [Common Errors](#23-common-errors)
24. [Quick Cheat Sheet](#quick-cheat-sheet)
25. [Practice Questions](#practice-questions)

---

## 1. What the Router Does

Angular apps are usually single-page applications: one HTML document, many "pages". The **Router** maps URLs to components, renders the matching component in a `<router-outlet>`, and updates the browser URL without a full page reload.

```
URL  /products/42?tab=reviews#top
       |         |      |       |
       |         |      |       `- fragment
       |         |      `- query params
       |         `- route param (:id)
       `- path segments matched against Routes config

Routes config  ->  match  ->  run guards  ->  run resolvers  ->  activate components in <router-outlet>
```

The navigation lifecycle: **parse URL, recognize routes, run `canMatch`, `canDeactivate`, `canActivateChild`, `canActivate`, run resolvers, activate components, update the URL, emit events.** Each step can cancel or redirect the navigation.

---

## 2. Setup: provideRouter and Routes

Routes are a plain array of `Route` objects. The router is registered with `provideRouter` in the application config (standalone apps).

```ts
// app.routes.ts
import { Routes } from '@angular/router';
import { HomeComponent } from './home/home.component';
import { NotFoundComponent } from './not-found.component';

export const routes: Routes = [
  { path: '', component: HomeComponent, title: 'Home' },
  { path: 'about', loadComponent: () => import('./about/about.component').then((m) => m.AboutComponent) },
  { path: '**', component: NotFoundComponent },
];
```

```ts
// app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideRouter, withComponentInputBinding, withViewTransitions } from '@angular/router';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes, withComponentInputBinding(), withViewTransitions()),
  ],
};
```

```ts
// main.ts
bootstrapApplication(AppComponent, appConfig);
```

`provideRouter(routes, ...features)` takes feature functions that are tree-shakable (`withComponentInputBinding`, `withPreloading`, `withHashLocation`, ...), which is why they are separate calls.

Legacy equivalent: `RouterModule.forRoot(routes, options)` in the root NgModule and `RouterModule.forChild(routes)` in feature modules. Still supported, but new code uses `provideRouter`.

The root component needs an outlet and the router directives:

```ts
import { Component } from '@angular/core';
import { RouterOutlet, RouterLink, RouterLinkActive } from '@angular/router';

@Component({
  selector: 'app-root',
  imports: [RouterOutlet, RouterLink, RouterLinkActive],
  template: `
    <nav>
      <a routerLink="/" routerLinkActive="active" [routerLinkActiveOptions]="{ exact: true }">Home</a>
      <a routerLink="/about" routerLinkActive="active">About</a>
    </nav>
    <router-outlet />
  `,
})
export class AppComponent {}
```

**Route order matters.** The router uses the first match, from top to bottom. Put specific paths first, the `**` wildcard last.

---

## 3. router-outlet, routerLink and routerLinkActive

### router-outlet

A placeholder where the matched component is rendered. A nested route renders in the outlet of its parent component. Outlets also expose `activate`/`deactivate` events and a `name` for auxiliary routes.

### routerLink

Use it instead of `href` so the router handles navigation without reloading.

```html
<a routerLink="/products">Products</a>                       <!-- absolute -->
<a routerLink="detail">Detail</a>                            <!-- relative to current route -->
<a [routerLink]="['/products', product.id]">View</a>         <!-- array form: segments, params safe -->
<a [routerLink]="['/products', id, 'edit']">Edit</a>
<a routerLink="/search" [queryParams]="{ q: 'angular', page: 1 }">Search</a>
<a routerLink="/docs" fragment="install">Install</a>
<a routerLink="/search" [queryParams]="{ page: 2 }" queryParamsHandling="merge">Next</a>
<a routerLink="/login" [state]="{ from: 'checkout' }">Login</a>
<a routerLink="/page" replaceUrl>No history entry</a>
```

Prefer the array form for dynamic values: each item is a segment, and special characters in a value are encoded correctly, whereas string concatenation (`'/products/' + name`) may break on `/`.

`queryParamsHandling`: `'merge'` keeps existing params and adds new ones; `'preserve'` keeps current ones unchanged; default (`''`) replaces them.

### routerLinkActive

Adds CSS classes when the link's URL matches the active route.

```html
<a routerLink="/products" routerLinkActive="active" ariaCurrentWhenActive="page">Products</a>
<a routerLink="/" routerLinkActive="active" [routerLinkActiveOptions]="{ exact: true }">Home</a>
```

By default the match is a **prefix** match (`/products` is active for `/products/42`), and `routerLink="/"` would always be active. Use `exact: true` for the home link. `routerLinkActiveOptions` also accepts the finer-grained `IsActiveMatchOptions` (`paths`, `queryParams`, `fragment`, `matrixParams` each `'exact' | 'subset' | 'ignored'`). Put `routerLinkActive` on a parent element to highlight a wrapper when any child link is active. `ariaCurrentWhenActive` sets `aria-current` for accessibility.

`routerLink` on an element that is not an `<a>` (such as a `<button>`) works but does not give link semantics (open in new tab, middle-click). Prefer `<a>` for navigation.

---

## 4. Programmatic Navigation

Inject `Router` and use `navigate` (array of commands) or `navigateByUrl` (a URL string or `UrlTree`).

```ts
import { Component, inject } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';

@Component({ /* ... */ })
export class CheckoutComponent {
  private router = inject(Router);
  private route = inject(ActivatedRoute);

  async done(orderId: string) {
    // navigate: commands array, supports options
    const ok = await this.router.navigate(['/orders', orderId], {
      queryParams: { welcome: true },
      fragment: 'summary',
      replaceUrl: true,                // replace the current history entry
      state: { fresh: true },          // arbitrary history state
    });
    // ok: true (navigated), false (cancelled by a guard), or throws/rejects on error

    // navigateByUrl: full URL string, absolute only
    await this.router.navigateByUrl('/orders/' + orderId + '?welcome=true');
  }

  goRelative() {
    this.router.navigate(['../sibling'], { relativeTo: this.route });
  }
}
```

| Method | Input | Relative navigation | Typical use |
|---|---|---|---|
| `router.navigate(commands, extras)` | array | Yes, with `relativeTo` | Building from segments |
| `router.navigateByUrl(url, extras)` | string or `UrlTree` | No (always absolute) | You already have a full URL |
| `router.createUrlTree(commands, extras)` | array | Yes | Build a `UrlTree` (for guards, `<a>` hrefs) |
| `router.serializeUrl(tree)` | `UrlTree` | | Convert to string |
| `router.parseUrl(str)` | string | | Convert to `UrlTree` |

Useful `NavigationExtras`: `queryParams`, `queryParamsHandling`, `fragment`, `relativeTo`, `replaceUrl`, `skipLocationChange` (navigate without changing the browser URL), `state`, `onSameUrlNavigation: 'reload'`, and `info` (data attached to the navigation, readable via `router.currentNavigation()?.extras.info` and `NavigationStart`-time transitions).

Gotchas:

- `navigate(['/a', 'b'])` is path `/a/b`. `navigate(['/a/b'])` also works for a plain path, but a value containing `/` inside a segment gets encoded in the array form.
- The returned Promise resolves with a boolean; it does **not** reject for a guard returning false. It can reject on an error such as no matching route, which is why you may see `Unhandled Promise rejection: NG04002: Cannot match any routes`.
- Navigating to the **same URL** does nothing by default (`onSameUrlNavigation: 'ignore'`). Set `'reload'` in `withRouterConfig` or in the navigation extras to re-run guards and resolvers.
- Updating only the query params: `router.navigate([], { relativeTo: this.route, queryParams: { page: 2 }, queryParamsHandling: 'merge' })`.

---

## 5. Route Parameters, Query Parameters and Fragments

### Path (route) parameters

Declared with `:name` in the route path.

```ts
{ path: 'products/:id', component: ProductDetailComponent }
{ path: 'users/:userId/posts/:postId', component: PostComponent }
```

Reading them, from the most traditional to the most modern:

```ts
import { Component, inject } from '@angular/core';
import { ActivatedRoute } from '@angular/router';
import { toSignal } from '@angular/core/rxjs-interop';
import { map } from 'rxjs';

export class ProductDetailComponent {
  private route = inject(ActivatedRoute);

  // 1. Snapshot: value at creation. Does NOT update if only the param changes.
  idSnapshot = this.route.snapshot.paramMap.get('id');

  // 2. Observable: updates when the param changes while the component stays alive
  id$ = this.route.paramMap.pipe(map((p) => p.get('id')));

  // 3. Signal from the observable
  id = toSignal(this.id$);
}
// 4. Best in modern Angular: component input binding (section 6)
```

Why snapshot can be a bug: navigating from `/products/1` to `/products/2` **reuses** the same component instance (the route config is the same), so `ngOnInit` does not run again. Snapshot would still show `1`. Use the observable, a signal, or input binding.

### Query parameters

Optional `?key=value` pairs, not part of the route config.

```ts
// read
this.route.queryParamMap.subscribe((q) => console.log(q.get('page'), q.getAll('tag')));
const page = this.route.snapshot.queryParamMap.get('page');

// write
this.router.navigate([], { relativeTo: this.route, queryParams: { page: 2 }, queryParamsHandling: 'merge' });
```

All params are strings. Convert numbers and booleans yourself (`Number(q.get('page') ?? 1)`), or use `withComponentInputBinding` with a `transform` on the `input()`.

`paramMap` / `queryParamMap` are `ParamMap` objects with `get`, `getAll`, `has`, `keys`. The raw `params` / `queryParams` are plain objects.

### Fragment

`/docs#install`. Read with `route.fragment` (observable) or `route.snapshot.fragment`. Scrolling to the anchor requires `withInMemoryScrolling({ anchorScrolling: 'enabled' })` (section 17).

### Matrix parameters (rare)

`/products;color=red;size=m/42`. Read through `route.snapshot.paramMap` on the segment's route. Rarely used outside auxiliary-route URLs.

### Inheritance of params from parents

By default (`paramsInheritanceStrategy: 'emptyOnly'`), a child route inherits parent params and data only when the parent has an empty path or is componentless. Set `withRouterConfig({ paramsInheritanceStrategy: 'always' })` to always inherit. Otherwise read the parent's params through `route.parent?.paramMap` or `route.snapshot.paramMap` of the parent.

---

## 6. Binding Route Data to Inputs

With `withComponentInputBinding()`, the router sets component inputs from **path params, query params, static `data` and resolver results**, matched by name. This removes the need for `ActivatedRoute` in most components.

```ts
// app.config.ts
provideRouter(routes, withComponentInputBinding())

// routes
{ path: 'products/:id', component: ProductDetailComponent,
  data: { layout: 'wide' },
  resolve: { product: productResolver } }
```

```ts
import { Component, computed, input, numberAttribute } from '@angular/core';

@Component({
  selector: 'app-product-detail',
  template: `<h1>{{ product().name }}</h1><p>Page {{ page() }}</p>`,
})
export class ProductDetailComponent {
  id = input.required<string>();                        // :id path param
  page = input(1, { transform: numberAttribute });      // ?page=2, converted to number
  layout = input<string>();                             // route data
  product = input.required<Product>();                  // resolver result
}
```

If names collide, the documented precedence is data (static and resolved) over path params over query params; simplest is to avoid collisions. Inputs not provided by the current URL are set to `undefined`, so make optional ones `input<T>()` or give defaults.

Needs the component to be the **routed** component; child components further down do not receive route inputs. Nested routed components receive only their own route's params unless inheritance is configured (`paramsInheritanceStrategy: 'always'`).

---

## 7. Static Data and Page Titles

### data

Static, read-only metadata attached to a route (roles, breadcrumb text, layout flags).

```ts
{ path: 'admin', component: AdminComponent, data: { roles: ['admin'], breadcrumb: 'Admin' } }
```

```ts
const roles = inject(ActivatedRoute).snapshot.data['roles'];
```

Use `data` for **static** values. Use `resolve` for values that must be loaded.

### title

The `title` property sets `document.title` on navigation, via the `TitleStrategy`.

```ts
{ path: 'about', component: AboutComponent, title: 'About us' }

// dynamic: a resolver function (runs in an injection context)
{ path: 'products/:id', component: ProductComponent,
  title: (route: ActivatedRouteSnapshot) => inject(ProductService).titleFor(route.paramMap.get('id')!) }
```

A `ResolveFn<string>` is also accepted. For a global format (`"Page | My App"`), extend `TitleStrategy`:

```ts
import { Injectable, inject } from '@angular/core';
import { Title } from '@angular/platform-browser';
import { RouterStateSnapshot, TitleStrategy } from '@angular/router';

@Injectable({ providedIn: 'root' })
export class AppTitleStrategy extends TitleStrategy {
  private title = inject(Title);
  override updateTitle(snapshot: RouterStateSnapshot) {
    const t = this.buildTitle(snapshot);
    this.title.setTitle(t ? `${t} | My App` : 'My App');
  }
}

// providers: [{ provide: TitleStrategy, useClass: AppTitleStrategy }]
```

---

## 8. Nested Routes and Relative Navigation

A route can have `children`. The parent component hosts a `<router-outlet>` where the child renders.

```ts
export const routes: Routes = [
  {
    path: 'products',
    component: ProductsLayoutComponent,       // contains <router-outlet />
    children: [
      { path: '', component: ProductListComponent },          // /products
      { path: 'new', component: ProductFormComponent },       // /products/new
      { path: ':id', component: ProductDetailComponent },     // /products/42
      { path: ':id/edit', component: ProductFormComponent },  // /products/42/edit
    ],
  },
];
```

```
AppComponent
  <router-outlet>
    ProductsLayoutComponent
      <router-outlet>
        ProductDetailComponent
```

A **componentless** parent (no `component`) is useful for grouping routes under a shared path, guard, or provider without an extra layout component:

```ts
{ path: 'admin', canActivate: [authGuard], children: [ /* ... */ ] }
```

### Relative links and navigation

Relative to the **ActivatedRoute** you pass (`relativeTo`) or, in `routerLink`, the route of the component hosting the link.

```html
<!-- Inside a component rendered at /products/42 -->
<a routerLink="edit">Edit</a>        <!-- /products/42/edit -->
<a routerLink="../">All products</a>   <!-- /products -->
<a routerLink="../43">Next</a>         <!-- /products/43 -->
<a routerLink="./edit">Same as edit</a>
```

```ts
this.router.navigate(['edit'], { relativeTo: this.route });
this.router.navigate(['..'], { relativeTo: this.route });
```

`..` goes up one **route** level (not one URL segment per se). A route `:id/edit` consumes two segments in one route, so `..` removes both. This surprises people: with a flat `:id/edit` route, `../` goes to `/products`, not `/products/42`. Splitting into nested routes (`:id` with child `edit`) makes `..` go back one level.

### Routes with an empty path for layouts

```ts
{ path: '', component: PublicLayoutComponent, children: [{ path: 'login', component: LoginComponent }] },
{ path: '', component: AppLayoutComponent, canActivate: [authGuard], children: [{ path: 'dashboard', component: DashboardComponent }] },
```

Both use `path: ''`; the router picks the layout whose child matches the rest of the URL.

---

## 9. Wildcards, Redirects and pathMatch

### Redirects

```ts
{ path: '', redirectTo: '/home', pathMatch: 'full' },
{ path: 'old-products', redirectTo: 'products', pathMatch: 'full' },
{ path: 'legacy/:id', redirectTo: 'products/:id' },     // params are carried over
```

`redirectTo` is a string, or a **function** (v18+) that runs in an injection context and receives the matched route data; it returns a string or `UrlTree`:

```ts
{
  path: 'start',
  redirectTo: ({ queryParams }) => {
    const router = inject(Router);
    return queryParams['mobile'] ? router.parseUrl('/m/home') : router.parseUrl('/home');
  },
}
```

### pathMatch

`pathMatch` decides how much of the remaining URL the route's `path` must match.

| Value | Meaning |
|---|---|
| `'prefix'` (default) | The path only needs to match the **beginning** of the remaining URL |
| `'full'` | The path must match the **entire** remaining URL |

Why `''` needs `'full'`: an empty path is a prefix of every URL, so `{ path: '', redirectTo: 'home' }` without `full` would redirect every URL (leading to infinite redirect or `Invalid configuration of route '': please provide 'pathMatch'` error; Angular enforces the property for empty-path redirects).

### Wildcard

`**` matches anything and must be last. Use it for 404 pages or a redirect.

```ts
{ path: '**', component: NotFoundComponent, title: 'Not found' }
// or
{ path: '**', redirectTo: '/home' }
```

Note: a wildcard route still returns HTTP status 200 on the server with SSR; set the status in SSR code if you need real 404s (server-side concern; check your SSR setup).

### canMatch for conditional routes

`canMatch` guards decide whether a route is **eligible** to match at all, so the router can fall through to the next route with the same path:

```ts
{ path: 'home', canMatch: [isLoggedIn], component: DashboardComponent },
{ path: 'home', component: LandingComponent },    // used when not logged in
```

---

## 10. Lazy Loading

Lazy loading splits the application into chunks loaded on demand, reducing the initial bundle.

### loadComponent (a single standalone component)

```ts
{
  path: 'settings',
  loadComponent: () => import('./settings/settings.component').then((m) => m.SettingsComponent),
}
```

If the component is the **default export**, the `.then` is optional:

```ts
{ path: 'settings', loadComponent: () => import('./settings/settings.component') }
// settings.component.ts: export default class SettingsComponent {}
```

### loadChildren (a set of routes)

```ts
// app.routes.ts
{
  path: 'admin',
  loadChildren: () => import('./admin/admin.routes').then((m) => m.ADMIN_ROUTES),
}

// admin/admin.routes.ts
import { Routes } from '@angular/router';
export const ADMIN_ROUTES: Routes = [
  { path: '', component: AdminHomeComponent },
  { path: 'users', loadComponent: () => import('./users.component').then((m) => m.UsersComponent) },
];
// or: export default [ ... ] as Routes  and  loadChildren: () => import('./admin/admin.routes')
```

Legacy NgModule version:

```ts
loadChildren: () => import('./admin/admin.module').then((m) => m.AdminModule)
```

Notes:

- The bundler (esbuild/Vite in the Angular CLI) creates a separate chunk for each dynamic `import()`.
- Lazy loading only works if nothing in the **initial** bundle imports the lazy file statically. A stray static `import { AdminComponent } from './admin'` pulls it into the main bundle again.
- Do not lazy load the first screen the user always sees; the extra request delays the first render.
- A chunk load failure (network down, stale deploy) rejects the navigation with a `NavigationError`. Handle it with `withNavigationErrorHandler` or by listening to `NavigationError` and offering a reload.
- Lazy routes can have their own `providers` (section 14), which create a child environment injector.

---

## 11. Preloading Strategies

A preloading strategy decides **when** lazy routes are fetched in the background after the app has started.

```ts
import { provideRouter, withPreloading, PreloadAllModules } from '@angular/router';

provideRouter(routes, withPreloading(PreloadAllModules));
```

| Strategy | Behaviour |
|---|---|
| `NoPreloading` (default) | Load lazy routes only when navigated to |
| `PreloadAllModules` | Preload every lazy route after initial navigation |
| Custom `PreloadingStrategy` | You decide per route |

A selective custom strategy using route `data`:

```ts
import { Injectable } from '@angular/core';
import { PreloadingStrategy, Route } from '@angular/router';
import { Observable, of, timer, mergeMap } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class SelectivePreload implements PreloadingStrategy {
  preload(route: Route, load: () => Observable<any>): Observable<any> {
    if (!route.data?.['preload']) return of(null);
    const delay = route.data['delay'] ?? 0;
    return timer(delay).pipe(mergeMap(() => load()));
  }
}

// routes
{ path: 'reports', loadChildren: () => import('./reports/routes'), data: { preload: true, delay: 2000 } }

// config
provideRouter(routes, withPreloading(SelectivePreload));
```

Custom strategies can also consider network conditions (`navigator.connection.saveData`) or user behaviour (preload on link hover: implement a service that triggers `load` when a link is hovered). `withPreloading` takes the **class** (`Type<PreloadingStrategy>`), not an instance, and it is created through dependency injection.

Preloading and `@defer`: for non-routed components, `@defer (prefetch on idle)` is the equivalent mechanism.

---

## 12. Functional Guards

Guards control access. Since Angular 15, guards are plain **functions** that run in an injection context, so they use `inject()`. Class-based guards (`implements CanActivate`) are deprecated; the interfaces `CanActivate` etc. are marked deprecated in favour of the `Fn` types.

Return values (`GuardResult`): `true` (allow), `false` (cancel navigation), a `UrlTree` (redirect), or a `RedirectCommand` (redirect with navigation extras). A guard may return it directly, as a `Promise`, or an `Observable` that emits once (or completes; the first value is used).

| Guard | Runs when | Typical use |
|---|---|---|
| `canMatch` | Deciding if a route (and lazy children) can be matched at all | Feature flags, role-based route variants, avoid loading code |
| `canActivate` | Before activating the route | Authentication |
| `canActivateChild` | Before activating any child of this route | Protect a whole subtree in one place |
| `canDeactivate` | Before leaving the route | Unsaved changes |

Execution order: `canMatch` first (before lazy loading, so it prevents the download), then `canDeactivate` on routes being left (deepest first), `canActivateChild` / `canActivate` on routes being entered (top to bottom), then resolvers.

### canActivate

```ts
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { AuthService } from './auth.service';

export const authGuard: CanActivateFn = (route, state) => {
  const auth = inject(AuthService);
  const router = inject(Router);

  if (auth.isLoggedIn()) return true;
  return router.createUrlTree(['/login'], { queryParams: { returnUrl: state.url } });
};

// route
{ path: 'dashboard', component: DashboardComponent, canActivate: [authGuard] }
```

Returning a `UrlTree` is preferred over calling `router.navigate()` inside the guard and returning `false`, because the router handles the redirect as part of the current navigation (no race, one history entry).

### Role guard factory

```ts
export const hasRole = (role: string): CanActivateFn => () =>
  inject(AuthService).roles().includes(role) || inject(Router).createUrlTree(['/forbidden']);

{ path: 'admin', canActivate: [authGuard, hasRole('admin')], loadChildren: () => import('./admin/routes') }
```

Guards in the array run in order; by default the router waits for all and, if one fails, the result of the first non-true in order wins (`canActivate` guards are run in parallel as observables, but a `UrlTree` takes priority by declaration order; do not rely on side effects from parallel guards).

### canActivateChild

```ts
export const childGuard: CanActivateChildFn = (childRoute, state) => inject(AuthService).isLoggedIn();
{ path: 'account', canActivateChild: [childGuard], children: [ /* ... */ ] }
```

### canMatch

```ts
export const featureFlag = (flag: string): CanMatchFn => (route, segments) =>
  inject(FlagsService).isOn(flag);

{ path: 'beta', canMatch: [featureFlag('beta')], loadChildren: () => import('./beta/routes') }
```

Because it runs before loading, a failing `canMatch` prevents the chunk from being downloaded. The legacy `canLoad` guard did similar work; it is deprecated in favour of `canMatch`.

### canDeactivate

```ts
export const leaveGuard: CanDeactivateFn<{ canLeave(): boolean | Promise<boolean> }> =
  (component) => component.canLeave();

{ path: 'edit', component: EditComponent, canDeactivate: [leaveGuard] }
```

See `10-angular-reactive-forms.md` for the unsaved-changes form example.

### Legacy class guards

```ts
@Injectable({ providedIn: 'root' })
export class LegacyAuthGuard implements CanActivate {
  canActivate(): boolean | UrlTree { /* ... */ return true; }
}
// route: canActivate: [LegacyAuthGuard]
// adapt in new code: canActivate: mapToCanActivate([LegacyAuthGuard])
```

### Security note

Route guards are a **user-experience** feature. Client-side code can always be bypassed, so enforce authorization on the server too.

---

## 13. Resolvers

A resolver fetches data **before** the route activates, so the component renders with its data ready. A resolver is a function (`ResolveFn<T>`) running in an injection context.

```ts
import { inject } from '@angular/core';
import { ResolveFn, Router, RedirectCommand } from '@angular/router';
import { catchError, of } from 'rxjs';

export const productResolver: ResolveFn<Product> = (route, state) => {
  const api = inject(ProductService);
  const router = inject(Router);
  const id = route.paramMap.get('id')!;

  return api.get(id).pipe(
    catchError(() => of(new RedirectCommand(router.parseUrl('/not-found'))) as any),
  );
};

{ path: 'products/:id', component: ProductDetailComponent, resolve: { product: productResolver } }
```

A `ResolveFn<T>` may return `T | RedirectCommand` (or an observable/promise of that). Observables must emit a value and **complete** (or the first value is used when `first` semantics apply: the router takes the first emission for observables; a stream that never emits blocks navigation forever).

Reading resolved data:

```ts
// input binding (needs withComponentInputBinding)
product = input.required<Product>();

// or classic
product = inject(ActivatedRoute).snapshot.data['product'] as Product;
```

Trade-offs:

| Resolver | In-component loading |
|---|---|
| Navigation waits; the old page stays visible meanwhile, with no skeleton unless you add a global progress bar | Instant navigation, component shows its own loading state |
| Errors can redirect before rendering | Component handles errors |
| Data is guaranteed when the component is created | Component handles `undefined` |

Many teams now prefer loading in the component with `resource`/`httpResource` and signals (see `12-angular-http-client.md`) because it gives instant navigation and fine-grained loading states. Use resolvers when the page cannot sensibly render without the data, or when you need to redirect on a 404.

By default resolvers re-run only when the route's **params** change, not when query params change. Control this with `runGuardsAndResolvers` (section 18).

---

## 14. Route-Level Providers

A route can declare `providers`, which create an `EnvironmentInjector` scoped to that route and its children. The services are instantiated when the route is first activated, and (unless auto-cleanup is enabled, section 21) live for the rest of the session.

```ts
{
  path: 'checkout',
  providers: [CartDraftStore, { provide: API_URL, useValue: '/api/checkout' }],
  children: [
    { path: '', component: CheckoutComponent },
    { path: 'payment', component: PaymentComponent },
  ],
}
```

Uses: feature-scoped state; different configuration per area; avoiding `providedIn: 'root'` for services that belong to one feature.

Gotchas:

- Components in that subtree get the route's instance of the service; components outside get a different instance (or an error if there is none).
- Provided services are **not** destroyed when you leave the route, so state persists if you return (a feature, but a surprise if you expected a fresh store each visit). `withAutoCleanupInjectors()` (section 21) changes this for opt-in cases.
- A component can also have its own `providers` for per-instance state; route providers are shared across the whole route subtree.

---

## 15. Router Events and Loading Indicators

`router.events` emits the navigation lifecycle as events.

| Event | Meaning |
|---|---|
| `NavigationStart` | Navigation begins |
| `RoutesRecognized` | URL matched to routes |
| `GuardsCheckStart` / `GuardsCheckEnd` | Guards running / finished |
| `ResolveStart` / `ResolveEnd` | Resolvers running / finished |
| `ActivationStart` / `ActivationEnd` | Route activation |
| `NavigationEnd` | Successfully finished |
| `NavigationCancel` | Cancelled (guard returned false or redirect) |
| `NavigationError` | Failed (error, such as unknown route, resolver error, chunk load failure) |
| `NavigationSkipped` | Skipped (same URL with `ignore`) |
| `RouteConfigLoadStart` / `RouteConfigLoadEnd` | Lazy route being loaded |
| `Scroll` | Scroll position event (from the scroller) |

```ts
import { Component, inject, signal } from '@angular/core';
import { toSignal } from '@angular/core/rxjs-interop';
import { NavigationCancel, NavigationEnd, NavigationError, NavigationStart, Router } from '@angular/router';
import { filter, map } from 'rxjs';

@Component({
  selector: 'app-root',
  template: `
    @if (loading()) { <div class="progress-bar" role="progressbar" aria-label="Loading page"></div> }
    <router-outlet />
  `,
  imports: [RouterOutlet],
})
export class AppComponent {
  private router = inject(Router);

  loading = toSignal(
    this.router.events.pipe(
      filter((e) => e instanceof NavigationStart || e instanceof NavigationEnd ||
                    e instanceof NavigationCancel || e instanceof NavigationError),
      map((e) => e instanceof NavigationStart),
    ),
    { initialValue: false },
  );
}
```

Simplest loading indicator with signals: `router.currentNavigation()` is a signal of the in-flight navigation (null when idle), so `loading = computed(() => this.router.currentNavigation() !== null)`.

Analytics page views:

```ts
this.router.events
  .pipe(filter((e): e is NavigationEnd => e instanceof NavigationEnd), takeUntilDestroyed())
  .subscribe((e) => analytics.pageView(e.urlAfterRedirects));
```

Use `urlAfterRedirects` for the final URL, and `e.url` for the requested one. Set `withDebugTracing()` temporarily to log all events to the console.

---

## 16. Auxiliary (Named) Routes

An auxiliary route renders in a **named outlet**, independently of the primary outlet, and is represented in parentheses in the URL. Use for side panels, chat drawers, modals that should survive reload.

```ts
{ path: 'compose', component: ComposeComponent, outlet: 'popup' }
```

```html
<router-outlet />                    <!-- primary -->
<router-outlet name="popup" />       <!-- auxiliary -->
```

Navigate to it:

```html
<a [routerLink]="[{ outlets: { popup: ['compose'] } }]">Compose</a>
<a [routerLink]="[{ outlets: { primary: ['inbox'], popup: ['compose'] } }]">Both</a>
```

```ts
this.router.navigate([{ outlets: { popup: ['compose'] } }]);
this.router.navigate([{ outlets: { popup: null } }]);   // close it
```

URL: `/inbox(popup:compose)`. Auxiliary routes are powerful but add URL and testing complexity; most apps use a dialog service or a regular child route instead.

---

## 17. Location, Scroll Restoration and View Transitions

### Location

`Location` (from `@angular/common`) is a thin wrapper over the browser history and URL, independent of the router.

```ts
import { Location } from '@angular/common';

private location = inject(Location);

back() { this.location.back(); }
forward() { this.location.forward(); }
currentPath = this.location.path();
this.location.go('/new/path');                 // change URL + push history entry WITHOUT triggering the router
this.location.replaceState('/other');
```

Typical use: a "Back" button (`location.back()`). Guard against leaving the app if there is no history (`window.history.length > 1` or a custom navigation history). Prefer `router.navigate` for real navigations.

### Scroll restoration and anchors

```ts
provideRouter(
  routes,
  withInMemoryScrolling({
    scrollPositionRestoration: 'enabled',   // 'disabled' | 'enabled' | 'top'
    anchorScrolling: 'enabled',
  }),
);
```

- `'enabled'`: back/forward restores the previous scroll position, and new navigation scrolls to top.
- `'top'`: always scroll to top on navigation.
- `anchorScrolling: 'enabled'`: scroll to element whose `id` matches the URL fragment.

Without this, a new page often opens scrolled to wherever the previous page was. For a custom scrollable container (not `window`), the router does not manage it; implement it yourself.

### View transitions

`withViewTransitions()` wraps navigation DOM updates in the browser **View Transitions API** (`document.startViewTransition`), giving animated crossfades between pages with CSS only.

```ts
provideRouter(routes, withViewTransitions({
  skipInitialTransition: true,                  // no transition on first load
  onViewTransitionCreated: ({ transition, from, to }) => {
    // customise or skip: transition.skipTransition()
  },
}));
```

```css
/* global styles */
::view-transition-old(root) { animation: 200ms fade-out; }
::view-transition-new(root) { animation: 200ms fade-in; }
```

Named elements morph between pages with `view-transition-name: hero-image;` on the matching element in both pages. In browsers without support the navigation works without animation. Respect `prefers-reduced-motion` in your CSS. Note that for custom `@keyframes` you must define them; the Angular feature only starts the transition.

---

## 18. Route Reuse Strategy and Re-running Guards

### runGuardsAndResolvers

Controls when guards/resolvers for a route **re-run** while the route stays active (for example only a query param changed).

```ts
{
  path: 'search',
  component: SearchComponent,
  resolve: { results: searchResolver },
  runGuardsAndResolvers: 'paramsOrQueryParamsChange',
}
```

| Value | Re-runs when |
|---|---|
| `'paramsChange'` (default) | Path or matrix params change |
| `'paramsOrQueryParamsChange'` | Path/matrix params or query params change |
| `'pathParamsChange'` | Path params change only (ignores matrix params) |
| `'pathParamsOrQueryParamsChange'` | Path params or query params change |
| `'always'` | Every navigation to the same route |
| `(from, to) => boolean` | Custom predicate |

### RouteReuseStrategy

By default the router **reuses** a component instance if the next route has the same configuration (hence param-only changes do not recreate the component), and destroys it when leaving. A custom `RouteReuseStrategy` changes this, for instance to cache a list page (with scroll and form state) while the user visits a detail page.

```ts
import { ActivatedRouteSnapshot, BaseRouteReuseStrategy, DetachedRouteHandle } from '@angular/router';

export class CacheListStrategy extends BaseRouteReuseStrategy {
  private cache = new Map<string, DetachedRouteHandle>();

  override shouldDetach(route: ActivatedRouteSnapshot) { return !!route.data['cache']; }
  override store(route: ActivatedRouteSnapshot, handle: DetachedRouteHandle | null) {
    if (handle) this.cache.set(this.key(route), handle);
  }
  override shouldAttach(route: ActivatedRouteSnapshot) { return this.cache.has(this.key(route)); }
  override retrieve(route: ActivatedRouteSnapshot) { return this.cache.get(this.key(route)) ?? null; }
  private key(route: ActivatedRouteSnapshot) { return route.routeConfig?.path ?? ''; }
}

// providers: [{ provide: RouteReuseStrategy, useClass: CacheListStrategy }]
```

Gotchas: cached components are detached but **not destroyed**, so `ngOnDestroy` does not run and effects/subscriptions keep running; clear the cache on logout; memory grows without bounds if you do not cap it. With `onSameUrlNavigation: 'reload'`, use a custom strategy or `shouldReuseRoute` to force reload semantics.

---

## 19. URL Strategies: Path vs Hash

| Strategy | URL | Server needs |
|---|---|---|
| `PathLocationStrategy` (default) | `https://site.com/products/42` | Fallback to `index.html` for unknown paths (SPA fallback); handled automatically by the Angular dev server |
| `HashLocationStrategy` | `https://site.com/#/products/42` | Nothing special, the server only ever sees `/` |

```ts
provideRouter(routes, withHashLocation());
```

Legacy: `RouterModule.forRoot(routes, { useHash: true })`.

Choose **path** for new apps (clean URLs, SEO, SSR support). Choose **hash** when you cannot configure server rewrites (static hosting with no fallback, embedding in a file URL, some intranet setups). Hash URLs are not supported by SSR (the server never sees the fragment) and break the use of fragments for in-page anchors.

`<base href="/">` in `index.html` tells the router the app's base. For a sub-path deploy (`/app/`), set `<base href="/app/">` (or `ng build --base-href /app/`), or provide the `APP_BASE_HREF` token. A wrong base href causes assets and deep links to fail with 404s, and a missing one produces the error: `NG0 ... No base href set. Please provide a value for the APP_BASE_HREF token or add a base element to the document.`

---

## 20. Router State and Signals

Where to read the current routing state:

| Thing | API |
|---|---|
| Current URL string | `router.url` (a plain getter, not reactive) |
| Navigation in progress | `router.currentNavigation()` (signal, `Navigation \| null`) |
| Router state tree | `router.routerState` (`RouterState`), `routerState.snapshot` |
| This component's route | `inject(ActivatedRoute)` |
| Is a URL active (reactive) | `isActive(url, router, matchOptions)` returns `Signal<boolean>` |
| Parent / children | `route.parent`, `route.children`, `route.firstChild` |
| Params | `paramMap`, `queryParamMap`, `data`, `fragment`, `url`, `title` as **observables**; `snapshot.*` for current values |
| Input binding | Route data as `input()` signals (section 6) |

Router state is delivered as **observables** on `ActivatedRoute`; convert to signals when you want them in `computed()`:

```ts
import { toSignal } from '@angular/core/rxjs-interop';
import { map } from 'rxjs';

export class ProductComponent {
  private route = inject(ActivatedRoute);

  id = toSignal(this.route.paramMap.pipe(map((p) => p.get('id'))), { requireSync: true });
  tab = toSignal(this.route.queryParamMap.pipe(map((q) => q.get('tab') ?? 'overview')), { requireSync: true });

  product = computed(() => this.store.byId(this.id()!));
}
```

`requireSync: true` is valid because `paramMap` is backed by a `BehaviorSubject` and emits synchronously on subscribe.

`isActive` for highlighting without `routerLinkActive`:

```ts
import { isActive } from '@angular/router';

settingsActive = isActive('/settings', inject(Router), {
  paths: 'subset', queryParams: 'ignored', fragment: 'ignored', matrixParams: 'ignored',
});
// template: [class.active]="settingsActive()"
```

Gotcha: `router.url` inside a component constructor during the initial navigation can still be `'/'`, because the first navigation is asynchronous. Use `router.events`, `ActivatedRoute`, or `currentNavigation()`.

---

## 21. Router Configuration and Newer Features

`withRouterConfig(options)` (or the older `RouterModule.forRoot(routes, options)`) tunes behaviour:

```ts
provideRouter(routes, withRouterConfig({
  onSameUrlNavigation: 'reload',          // re-run guards/resolvers when navigating to the same URL
  paramsInheritanceStrategy: 'always',    // children inherit parent params and data
  defaultQueryParamsHandling: 'merge',    // default for routerLink / navigate
  urlUpdateStrategy: 'deferred',          // 'eager' updates the URL before guards finish
  canceledNavigationResolution: 'replace',// or 'computed' for better back-button consistency on cancelled nav
}));
```

Other features: `withNavigationErrorHandler(handler)` (centralised handling or redirecting on `NavigationError`; the handler can return a `RedirectCommand`), `withDebugTracing()`, `withDisabledInitialNavigation()`, `withEnabledBlockingInitialNavigation()` (SSR hydration scenarios), `withHashLocation()`.

Version-dependent items verified in the Angular 22.3.3 type definitions (check availability for your exact version):

| Feature | Status in 22.3.3 types | What it does |
|---|---|---|
| `withAutoCleanupInjectors()` | `@publicApi 22.2` | Destroys route `EnvironmentInjector`s no longer active; also requires `RouteReuseStrategy.shouldDestroyInjector` to return true for those routes. The old name `withExperimentalAutoCleanupInjectors` is deprecated |
| `withRouterResources()` | `@developerPreview 22.2` | Enables `resources` on `Route` definitions (route-level resource loading) |
| `withErrorBoundaries({ defaultErrorComponent })` | `@developerPreview 22.3` | Router outlets act as error boundaries; an `errorComponent` on the route or the default component renders in place of a failed component and receives the `error` input |
| `withExperimentalPlatformNavigation()` | Experimental | Uses the browser Navigation API |

I only verified the existence and tags of these from the type declarations; I did not build and run examples, so treat usage details for developer-preview features as subject to change.

Redirecting from a failed navigation:

```ts
provideRouter(routes, withNavigationErrorHandler((error) => {
  const router = inject(Router);
  return new RedirectCommand(router.parseUrl('/error'));
}));
```

(The handler runs in an injection context.)

---

## 22. Testing Routes

Use `provideRouter` with test routes and the `RouterTestingHarness`, which navigates and gives you the activated component.

```ts
import { TestBed } from '@angular/core/testing';
import { provideRouter, Router } from '@angular/router';
import { RouterTestingHarness } from '@angular/router/testing';

describe('routing', () => {
  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        provideRouter([
          { path: '', component: HomeComponent },
          { path: 'products/:id', component: ProductDetailComponent },
          { path: 'admin', component: AdminComponent, canActivate: [authGuard] },
          { path: 'login', component: LoginComponent },
        ]),
        { provide: AuthService, useValue: { isLoggedIn: () => false } },
      ],
    });
  });

  it('renders product by id', async () => {
    const harness = await RouterTestingHarness.create();
    const cmp = await harness.navigateByUrl('/products/42', ProductDetailComponent);
    expect(cmp.id()).toBe('42');                 // needs withComponentInputBinding in test providers
  });

  it('redirects unauthenticated users', async () => {
    const harness = await RouterTestingHarness.create();
    await harness.navigateByUrl('/admin');
    expect(TestBed.inject(Router).url).toContain('/login');
  });
});
```

Testing a guard function in isolation: `TestBed.runInInjectionContext(() => authGuard(route, state))`, with `route` and `state` built as minimal stubs (`{} as ActivatedRouteSnapshot`, `{ url: '/x' } as RouterStateSnapshot`).

```ts
const result = TestBed.runInInjectionContext(() =>
  authGuard({} as ActivatedRouteSnapshot, { url: '/admin' } as RouterStateSnapshot),
);
expect(result instanceof UrlTree).toBe(true);
```

Tips: add `withComponentInputBinding()` to test providers if components use route inputs; use `harness.routeDebugElement` / `harness.fixture` for DOM; `await harness.navigateByUrl()` already waits for navigation to complete and runs change detection. For links, query the DOM `a[href]` of `routerLink`. `RouterTestingModule` is deprecated; use `provideRouter`.

---

## 23. Common Errors

| Error / symptom | Cause | Fix |
|---|---|---|
| `NG04002: Cannot match any routes. URL Segment: 'x'` | No route matches and no `**` | Add the route or a wildcard |
| `NG04014`-style "Invalid configuration of route '': please provide 'pathMatch'" (exact code may differ) | `redirectTo` on an empty path without `pathMatch: 'full'` | Add `pathMatch: 'full'` |
| `NG0304: 'router-outlet' is not a known element` | `RouterOutlet` not imported | Add to component `imports` |
| `Can't bind to 'routerLink' since it isn't a known property of 'a'` | `RouterLink` not imported | Import it |
| Component does not update when `:id` changes | Reading `snapshot` once | Use `paramMap` observable, signal or input binding |
| Deep link works in dev, 404 in production | Server has no SPA fallback | Rewrite all paths to `index.html` or use hash strategy |
| Assets 404 on nested URL | Missing or wrong `<base href>` | Set `<base href="/">` |
| Wildcard route never reached | Placed before other routes, or earlier prefix route matches | Put `**` last |
| Lazy module still in main bundle | Static import somewhere | Remove static imports of the lazy file |
| Redirect loop | Guard redirects to a route protected by the same guard, or empty-path redirect without `full` | Exclude the target route from the guard |
| `navigate` resolves `false` | A guard cancelled it | Check guard return values |
| Child route inputs undefined | Param defined on the parent route with default inheritance | `paramsInheritanceStrategy: 'always'` or read from parent |
| Resolver never finishes | Observable never emits or completes | Add `take(1)`/`first()`; handle errors |
| Relative link goes to the wrong place | `relativeTo` omitted, or route consumed multiple segments | Pass `relativeTo`, restructure nesting |
| Query param disappears on navigation | Default `queryParamsHandling` replaces | Use `'merge'` or `'preserve'` |
| Guard uses `inject` outside function | Injection context lost after `await` | Call `inject()` at the top of the guard before any `await` |

---

## Quick Cheat Sheet

```ts
// config
provideRouter(routes,
  withComponentInputBinding(),
  withInMemoryScrolling({ scrollPositionRestoration: 'enabled', anchorScrolling: 'enabled' }),
  withPreloading(PreloadAllModules),
  withViewTransitions(),
  withRouterConfig({ paramsInheritanceStrategy: 'always' }),
);

// routes
{ path: '', redirectTo: 'home', pathMatch: 'full' },
{ path: 'products/:id', component: P, title: 'Product', data: { x: 1 },
  canActivate: [authGuard], canDeactivate: [leaveGuard], resolve: { product: productResolver } },
{ path: 'admin', canMatch: [isAdmin], loadChildren: () => import('./admin/routes') },
{ path: 'lazy', loadComponent: () => import('./lazy.component') },
{ path: 'panel', component: Panel, outlet: 'side' },
{ path: '**', component: NotFound },
```

| Task | Code |
|---|---|
| Link | `<a [routerLink]="['/products', id]" routerLinkActive="active">` |
| Navigate | `router.navigate(['/a', id], { queryParams, fragment, relativeTo })` |
| Navigate by URL | `router.navigateByUrl('/a/1?x=2')` |
| Update query params | `navigate([], { relativeTo: route, queryParams, queryParamsHandling: 'merge' })` |
| Param as input | `id = input.required<string>()` with `withComponentInputBinding` |
| Param as signal | `toSignal(route.paramMap.pipe(map(p => p.get('id'))))` |
| Auth guard | `const g: CanActivateFn = () => inject(Auth).ok() \|\| inject(Router).createUrlTree(['/login'])` |
| Loading flag | `computed(() => !!router.currentNavigation())` |
| Hash URLs | `withHashLocation()` |
| Back button | `inject(Location).back()` |

---

## Practice Questions

**1. Why does `{ path: '', redirectTo: 'home' }` need `pathMatch: 'full'`?**

<details><summary>Answer</summary>

The default `pathMatch` is `'prefix'`, and an empty path is a prefix of every URL, so the redirect would match every URL (and loop). `'full'` requires the whole remaining URL to be empty, so it only redirects `/`.

</details>

**2. You navigate from `/products/1` to `/products/2` and the page still shows product 1. Why, and what are three fixes?**

<details><summary>Answer</summary>

The router reuses the same component instance when only a param changes, so `ngOnInit` does not rerun and a `snapshot` read is stale. Fixes: subscribe to `route.paramMap`, convert it with `toSignal`, or use `withComponentInputBinding()` with `id = input.required<string>()`. (A custom `RouteReuseStrategy` could also force recreation.)

</details>

**3. What is the difference between `canActivate` and `canMatch`?**

<details><summary>Answer</summary>

`canMatch` decides whether a route is eligible to match at all and runs before lazy loading, so a failure falls through to the next route with the same path and prevents the chunk from downloading. `canActivate` runs after the route matched, just before activation, and a failure cancels or redirects the navigation but the lazy code may already be loaded.

</details>

**4. How should a functional auth guard redirect to login and preserve the target URL?**

<details><summary>Answer</summary>

Return a `UrlTree` from the guard: `router.createUrlTree(['/login'], { queryParams: { returnUrl: state.url } })`, using `inject()` for services at the top of the function. The router treats the `UrlTree` as a redirect within the same navigation. Server-side authorization is still required.

</details>

**5. Compare `loadComponent` and `loadChildren`.**

<details><summary>Answer</summary>

`loadComponent` lazily loads a single standalone component for one route (`() => import('./x').then(m => m.X)`, or a default export without `.then`). `loadChildren` lazily loads a whole `Routes` array (or, in legacy code, an NgModule) that becomes the subtree for that path. Both create separate bundle chunks via dynamic `import()`.

</details>

**6. How do you preload only selected lazy routes?**

<details><summary>Answer</summary>

Write a class implementing `PreloadingStrategy` whose `preload(route, load)` returns `load()` for routes with a flag in `route.data` and `of(null)` otherwise, and register it with `provideRouter(routes, withPreloading(MyStrategy))`. `PreloadAllModules` preloads everything; `NoPreloading` is the default.

</details>

**7. How do `data`, `resolve` and `withComponentInputBinding` work together?**

<details><summary>Answer</summary>

Static `data` and resolver results are placed on the route; with `withComponentInputBinding()` the router sets matching `input()`s on the routed component from path params, query params, static data and resolved data by name, so the component needs no `ActivatedRoute`. Mark optional ones with defaults because missing values arrive as `undefined`.

</details>

**8. What does `routerLinkActive` do by default, and how do you make the home link active only on `/`?**

<details><summary>Answer</summary>

It adds the given CSS class when the link's URL is a prefix match of the current URL (so `/` matches everything). Use `[routerLinkActiveOptions]="{ exact: true }"` on the home link so it is active only for the exact URL.

</details>

**9. What is the difference between path and hash location strategies, and when would you choose hash?**

<details><summary>Answer</summary>

Path strategy uses clean URLs (`/products/42`) and requires the server to return `index.html` for unknown paths; hash strategy puts the route after `#` (`/#/products/42`), so the server only ever sees `/`. Choose hash when you cannot configure server rewrites (simple static hosting). It does not work with SSR and conflicts with fragment anchors. Enable it with `withHashLocation()`.

</details>

**10. How do you show a global loading indicator during navigation using signals?**

<details><summary>Answer</summary>

`router.currentNavigation()` is a signal that is non-null while a navigation is in flight, so `loading = computed(() => this.router.currentNavigation() !== null)` drives an `@if` progress bar. The event-based alternative maps `router.events` (`NavigationStart` true; `NavigationEnd`, `NavigationCancel`, `NavigationError` false) through `toSignal`.

</details>
