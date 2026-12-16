# Angular Study Notes

A complete, step-by-step set of notes on modern Angular (standalone components, signals, new control flow, functional APIs, zoneless change detection), written against the Angular 22 era with notes on older equivalents (NgModules, `*ngIf`, class-based guards) so legacy code stays readable. Each file covers one concept end to end, from the basic idea to advanced details, and ends with a cheat sheet and ten practice questions with answers.

## Suggested Learning Path

1. **Foundations:** 00 setup, 01 TypeScript, 02 components, 03 templates and binding, 04 directives.
2. **Wiring components together:** 05 communication and content projection, 06 signals, 07 dependency injection.
3. **Data and async:** 08 RxJS, 12 HttpClient, 11 routing.
4. **User input:** 09 template-driven forms, 10 reactive forms.
5. **App behaviour and quality:** 13 change detection and zoneless, 14 state management, 17 testing, 21 security.
6. **Polish and delivery:** 18 styling and Material, 19 animations, 20 i18n and accessibility, 15 performance, 16 SSR and hydration, 22 build and deployment.
7. **Going deeper:** 23 legacy and migration, 24 advanced topics, 25 architecture and best practices.
8. **Put it all together:** 26 capstone project (build TaskHub with auth, forms, signals store, Material, tests).

## Notes

| File | Description |
|---|---|
| [00-angular-introduction-and-setup.md](./00-angular-introduction-and-setup.md) | What Angular is, the CLI, project structure, versions, first app |
| [01-angular-typescript-essentials.md](./01-angular-typescript-essentials.md) | TypeScript features Angular code relies on: types, generics, decorators, modules |
| [02-angular-components.md](./02-angular-components.md) | Components, metadata, lifecycle hooks, view encapsulation, host elements |
| [03-angular-templates-and-data-binding.md](./03-angular-templates-and-data-binding.md) | Template syntax, interpolation, property/event/two-way binding, control flow, pipes |
| [04-angular-directives.md](./04-angular-directives.md) | Built-in and custom attribute/structural directives, host directives |
| [05-angular-component-communication-and-content-projection.md](./05-angular-component-communication-and-content-projection.md) | Inputs, outputs, models, queries, `ng-content`, templates passed as content |
| [06-angular-signals.md](./06-angular-signals.md) | `signal`, `computed`, `effect`, `linkedSignal`, resources, signal-based APIs |
| [07-angular-dependency-injection.md](./07-angular-dependency-injection.md) | Injectors, providers, tokens, `inject()`, scopes and resolution |
| [08-angular-rxjs-and-observables.md](./08-angular-rxjs-and-observables.md) | Observables, operators, subjects, interop with signals, unsubscribing |
| [09-angular-template-driven-forms.md](./09-angular-template-driven-forms.md) | `ngModel`-based forms, validation, form state in templates |
| [10-angular-reactive-forms.md](./10-angular-reactive-forms.md) | `FormControl`/`FormGroup`/`FormArray`, typed forms, custom validators, dynamic forms |
| [11-angular-routing.md](./11-angular-routing.md) | Routes, lazy loading, params, guards, resolvers, nested routes, router features |
| [12-angular-http-client.md](./12-angular-http-client.md) | `HttpClient`, interceptors, error handling, caching, `httpResource` |
| [13-angular-change-detection-and-zoneless.md](./13-angular-change-detection-and-zoneless.md) | How change detection works, OnPush, zone.js, zoneless apps |
| [14-angular-state-management.md](./14-angular-state-management.md) | Service stores, signals, NgRx and when to use what |
| [15-angular-performance-optimization.md](./15-angular-performance-optimization.md) | Bundle size, `@defer`, lazy loading, images, rendering and runtime tuning |
| [16-angular-ssr-ssg-and-hydration.md](./16-angular-ssr-ssg-and-hydration.md) | Server rendering, prerendering, hydration, platform-safe code |
| [17-angular-testing.md](./17-angular-testing.md) | Unit, component, service and HTTP testing, test runners, e2e overview |
| [18-angular-styling-and-angular-material.md](./18-angular-styling-and-angular-material.md) | Component styles, encapsulation, theming, Angular Material and CDK |
| [19-angular-animations.md](./19-angular-animations.md) | Animation APIs, CSS-based enter/leave animations, route transitions |
| [20-angular-i18n-and-accessibility.md](./20-angular-i18n-and-accessibility.md) | Localization, translations, ARIA, focus management, a11y testing |
| [21-angular-security.md](./21-angular-security.md) | XSS protection, sanitization, CSRF, auth storage, CSP, safe practices |
| [22-angular-build-config-and-deployment.md](./22-angular-build-config-and-deployment.md) | Builders, `angular.json`, environments, budgets, deployment targets |
| [23-angular-ngmodules-and-legacy-migration.md](./23-angular-ngmodules-and-legacy-migration.md) | NgModules, migrating to standalone/signals/control flow, `ng update`, reading old code |
| [24-angular-advanced-topics.md](./24-angular-advanced-topics.md) | Dynamic components, custom elements, workers, PWA, Ivy, injector internals, type checking |
| [25-angular-architecture-and-best-practices.md](./25-angular-architecture-and-best-practices.md) | Style guide, folder structures, patterns, API layer, linting, code review checklist |
| [26-angular-capstone-project.md](./26-angular-capstone-project.md) | End-to-end build of an authenticated task manager with tests and deployment |

## Which Note Covers What

| I want to... | Read |
|---|---|
| Create my first project and understand the CLI | 00 |
| Learn the TypeScript needed for Angular | 01 |
| Build a component and understand its lifecycle | 02 |
| Use `@if`, `@for`, `@switch`, `@defer`, pipes, bindings | 03, 15 |
| Write a custom directive | 04 |
| Pass data between parent and child, project content | 05 |
| Manage reactive state with signals | 06, 14 |
| Understand `inject()`, providers and tokens | 07 |
| Use observables, `switchMap`, `async` pipe | 08 |
| Build a form (simple or complex) | 09, 10 |
| Set up routes, guards, lazy loading | 11 |
| Call an API, add auth headers, handle HTTP errors | 12, 26 |
| Understand zones, OnPush, zoneless | 13 |
| Choose a state management approach (NgRx, signal store) | 14 |
| Speed up the app or shrink the bundle | 15 |
| Server-side render or prerender | 16 |
| Write tests | 17, 26 |
| Style components, use Angular Material | 18 |
| Animate UI | 19 |
| Localize or make the app accessible | 20, 25 |
| Prevent XSS and secure auth | 21 |
| Configure builds, environments, deploy | 22, 26 |
| Read or migrate an NgModule-based app | 23 |
| Create components dynamically, build web components, PWA, workers | 24 |
| Understand the injector tree or template type checking | 7, 24 |
| Structure a large project, review code | 25 |
| See everything in one realistic project | 26 |
