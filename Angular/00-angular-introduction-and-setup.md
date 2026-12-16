# Angular Introduction and Setup

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Is Angular](#1-what-is-angular)
2. [History: AngularJS vs Angular](#2-history-angularjs-vs-angular)
3. [Architecture Overview](#3-architecture-overview)
4. [Why Angular Instead of React or Vue](#4-why-angular-instead-of-react-or-vue)
5. [Prerequisites and Mental Model](#5-prerequisites-and-mental-model)
6. [Node, npm and Installing the Angular CLI](#6-node-npm-and-installing-the-angular-cli)
7. [Creating a Project with ng new](#7-creating-a-project-with-ng-new)
8. [The Generated Project Structure](#8-the-generated-project-structure)
9. [Bootstrapping: main.ts, app.config.ts and bootstrapApplication](#9-bootstrapping-maints-appconfigts-and-bootstrapapplication)
10. [Standalone vs NgModule](#10-standalone-vs-ngmodule)
11. [angular.json in Depth](#11-angularjson-in-depth)
12. [TypeScript Configuration Files](#12-typescript-configuration-files)
13. [Everyday CLI Commands: serve, build, test, generate](#13-everyday-cli-commands-serve-build-test-generate)
14. [Editor Setup and Angular DevTools](#14-editor-setup-and-angular-devtools)
15. [Versions and the Release Schedule](#15-versions-and-the-release-schedule)
16. [Your First Change](#16-your-first-change)
17. [Common Setup Problems](#17-common-setup-problems)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. What Is Angular

Angular is an open source **front-end application framework** written in TypeScript and maintained by Google. It is a complete, "batteries included" platform: components, templates, dependency injection, routing, forms, an HTTP client, testing utilities, a build system and a CLI all ship from one team and are versioned together.

```
Angular = components + templates + dependency injection + router + forms
          + HttpClient + build tooling (CLI) + testing + i18n + SSR/hydration
```

Key facts:

- You write applications in **TypeScript**. Browsers run the compiled JavaScript.
- The UI is a tree of **components**. Each component has a class (logic), a template (HTML with Angular syntax) and optional styles.
- Reactivity is built on **signals** (`signal`, `computed`, `effect`) in modern Angular, with RxJS used for asynchronous streams (HTTP, events, websockets).
- The default build uses `esbuild` and `Vite` (through the `@angular/build` package), not Webpack.
- It is opinionated: there is an official answer for routing, forms, HTTP, testing and project layout, so Angular projects look alike across teams.

A complete minimal application (this is nearly what `ng new` generates):

```ts
// src/main.ts
import { bootstrapApplication } from '@angular/platform-browser';
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-root',
  template: `
    <h1>Hello, {{ name() }}</h1>
    <button (click)="name.set('Angular')">Change</button>
  `,
})
class App {
  name = signal('World');
}

bootstrapApplication(App);
```

Three things to notice:

1. `@Component` is a decorator that attaches metadata (selector, template) to the class.
2. `{{ name() }}` reads a signal. Calling it like a function returns its value, and Angular tracks that read.
3. `bootstrapApplication` starts the app with the component as the root. No NgModule is needed in modern Angular.

---

## 2. History: AngularJS vs Angular

The name causes confusion, so know the two eras.

| | AngularJS (1.x) | Angular (2+) |
|---|---|---|
| Released | 2010 | 2016 (Angular 2), then new major versions regularly |
| Language | JavaScript (ES5) | TypeScript |
| Architecture | MVC / MVVM with `$scope` | Component tree |
| Binding | Two-way everywhere, digest cycle | One-way by default, explicit two-way, change detection |
| Mobile | Not designed for it | Designed with mobile and performance in mind |
| Status | End of life since December 2021 | Actively maintained |
| Syntax | `ng-repeat`, `ng-if`, `ng-model` | `@for`, `@if`, `[(ngModel)]` (older: `*ngFor`, `*ngIf`) |

Angular 2 was a **complete rewrite**, not an upgrade of AngularJS. When people say "Angular" today they mean Angular 2 and later. Version numbers: 2, 4 (3 was skipped to align router versions), 5, 6, and so on, one major version roughly every six months.

A rough timeline of the changes that matter for how you write code today:

| Version | Notable change |
|---|---|
| 2 (2016) | Rewrite: components, TypeScript, modules |
| 9 (2020) | Ivy compiler and runtime became default |
| 14 (2022) | Standalone components (developer preview), `inject()` improvements |
| 15 (2022) | Standalone APIs stable, functional guards and interceptors |
| 16 (2023) | Signals introduced (developer preview) |
| 17 (2023) | New control flow (`@if`, `@for`, `@switch`), `@defer`, new build with esbuild, standalone by default in `ng new` |
| 18 to 19 (2024) | Zoneless (experimental), `input()`/`output()`/`model()` signal APIs, `linkedSignal`, `resource` (experimental), incremental hydration |
| 20 (May 2025) | `effect`, `linkedSignal` and `toSignal` stabilised (core signals, `input`/`output`/`model` and queries were stable since v19), zoneless in developer preview, `httpResource` |
| 21 (Nov 2025) | Zoneless by default for new apps, Vitest as the default test runner, experimental Signal Forms |
| 22 (Jun 2026) | Current major at the time of writing (see section 15) |

The version table is from memory of the release notes and reflects what I know with reasonable confidence; verify exact stability levels for a given feature on angular.dev when you depend on it.

Why this matters: most tutorials, Stack Overflow answers and company code bases still contain **legacy syntax** (NgModules, `*ngIf`, `*ngFor`, constructor injection, `zone.js`). These notes teach the modern style and mention the legacy form so you can read old code.

---

## 3. Architecture Overview

An Angular app is built from a small number of building blocks.

```
                    +-----------------------------+
                    |   bootstrapApplication(App) |
                    +--------------+--------------+
                                   |
                    +--------------v--------------+
                    |   Root injector (providers) |  <- app.config.ts
                    +--------------+--------------+
                                   |
        +--------------------------v--------------------------+
        |                  Component tree                      |
        |   App                                                |
        |    |-- Header                                        |
        |    |-- RouterOutlet --> (page component per route)   |
        |    |        |-- ProductList --> ProductCard x N      |
        |    +-- Footer                                        |
        +------------------------------------------------------+
                  |  inject()                   |  binds
         +--------v--------+           +--------v--------+
         |    Services     |           |    Templates    |
         | (business logic,|           | (HTML + bindings|
         |  HTTP, state)   |           |  + control flow)|
         +-----------------+           +-----------------+
```

| Building block | Role |
|---|---|
| **Component** | A piece of UI: class + template + styles. The unit you build most. |
| **Template** | HTML extended with bindings (`{{ }}`, `[prop]`, `(event)`), control flow and pipes. |
| **Directive** | Adds behaviour to an existing element (attribute directive) or changes structure (structural directive). Components are directives with a template. |
| **Pipe** | Transforms a value for display: `{{ price | currency }}`. |
| **Service** | A plain class holding logic or state, shared through dependency injection. |
| **Dependency injection (DI)** | Angular creates and supplies services: `private http = inject(HttpClient)`. |
| **Router** | Maps URLs to components, supports lazy loading, guards, resolvers. |
| **Signals** | Fine-grained reactive values driving the UI. |
| **RxJS Observables** | Streams for async work; used by `HttpClient`, router events, forms value changes. |
| **Forms** | Template-driven, reactive, and (newer, experimental) signal forms. |
| **NgModule (legacy)** | A container that grouped declarations; no longer required. |

The data flow in a template:

```
 Component class  --(property binding [x]="...")-->  DOM / child component
 Component class  <--(event binding (click)="...")--  DOM / child component
 Component class  <==(two-way [(x)]="...")==>        DOM / child component
```

---

## 4. Why Angular Instead of React or Vue

There is no single best choice. Compare the trade-offs honestly.

| Aspect | Angular | React | Vue |
|---|---|---|---|
| Kind | Full framework | UI library (plus ecosystem) | Progressive framework |
| Language | TypeScript first-class, required in practice | JS or TS | JS or TS |
| Templates | HTML-like templates with own syntax | JSX | HTML-like templates (SFC) |
| Reactivity | Signals (and RxJS) | Re-render + hooks | Proxy-based refs/reactive |
| Routing, forms, HTTP | Official, built in | Third-party (React Router, etc.) | Official router and store, forms third-party |
| DI | Built in, hierarchical | Context only | provide/inject |
| Structure | Strong conventions, CLI generators | You choose | Moderate conventions |
| Learning curve | Steeper at start (many concepts) | Smaller API, more decisions | Gentle |
| Typical fit | Large enterprise apps, big teams, long-lived code | Wide range, huge ecosystem | Small to medium apps, quick starts |

Reasons teams choose Angular:

- **Consistency at scale.** One way to do routing, forms and DI means new developers can navigate any Angular project.
- **Everything is versioned together**, with automated migrations (`ng update`) that rewrite your code for new versions.
- **Strong typing across templates.** In strict mode the compiler type-checks templates.
- **Testing and tooling** are first-party.

Reasons to hesitate: larger initial concept count (DI, decorators, RxJS, templates), and more ceremony for tiny projects.

---

## 5. Prerequisites and Mental Model

What you should know before starting:

- HTML, CSS and modern JavaScript (ES2015+): arrow functions, destructuring, modules, promises, `async/await`, classes.
- Basic TypeScript. The next note (`01-angular-typescript-essentials.md`) covers what Angular needs.
- Command line basics.
- Helpful: what a Single Page Application (SPA) is.

An SPA loads one HTML page, and JavaScript rewrites the DOM as the user navigates, without full page reloads:

```html
<!-- index.html served for every route -->
<body>
  <app-root></app-root>   <!-- Angular fills this in -->
</body>
```

Mental model to carry through all the notes:

1. **State lives in the class** (signals, plain fields, services).
2. **The template is a function of that state.** When state changes, Angular updates the affected DOM only.
3. **Events flow up**, data flows down. Components talk to children by inputs and to parents by outputs; shared state goes in services.
4. **Services are provided by DI**, not created with `new`.

---

## 6. Node, npm and Installing the Angular CLI

Angular's tooling runs on **Node.js**. Each Angular CLI version declares the supported Node versions in its `engines` field. You can check it yourself:

```bash
npm view @angular/cli engines
```

At the time of writing (CLI 22.3.x), the CLI requires Node `^22.22.3 || ^24.15.0 || >=26.0.0`. Only even-numbered (LTS) Node releases are supported; odd-numbered ones are not. Use the current LTS to be safe.

Check your toolchain:

```bash
node -v      # e.g. v22.22.3
npm -v
```

Use a Node version manager so you can switch versions per project:

```bash
# nvm (macOS/Linux)
nvm install --lts
nvm use --lts

# or fnm / volta / asdf - any works
```

### Installing the CLI

Option 1, global install (most common in tutorials):

```bash
npm install -g @angular/cli
ng version
```

Option 2, no global install. Run the CLI on demand and let each project use its local copy:

```bash
npx @angular/cli@latest new my-app
```

Each project also has a **local** `@angular/cli` in `devDependencies`. When you run `ng` inside a project, the global CLI delegates to the project's local version, so projects on different Angular versions work side by side.

```bash
ng version        # prints Angular CLI, Node, package manager, OS and the versions of @angular/* packages
ng help           # lists all commands
ng new --help     # options of one command
```

Note: some commands only work outside a workspace (`ng new`) and some only inside (`ng generate`, `ng serve`). Running `ng new` inside an existing workspace fails with "This command is not available when running the Angular CLI inside a workspace."

---

## 7. Creating a Project with ng new

```bash
ng new my-app
```

The CLI asks interactive questions (stylesheet format, whether to enable SSR/SSG, zoneless, AI tooling config). Skip them with `--defaults` or answer through flags.

```bash
cd my-app
ng serve --open
```

### Options of ng new

These were read from `ng new --help` on CLI 22.3.x. Options and defaults change between versions, so run the help for your version.

| Option | Meaning |
|---|---|
| `--style css\|scss\|sass\|less\|tailwind` | Stylesheet type for components and global styles. |
| `--routing` | Create `app.routes.ts` with `provideRouter`. (The default scaffold includes a routes file.) |
| `--ssr` | Configure server-side rendering and prerendering (SSG). |
| `--zoneless` | Create an app that does not use `zone.js`. Recent versions are zoneless by default; see section 15. |
| `--standalone` | Standalone API instead of NgModules. Default `true`. |
| `--inline-template` / `-t` | Put the root component template inside `app.ts`. |
| `--inline-style` / `-s` | Put the root component styles inside `app.ts`. |
| `--skip-tests` / `-S` | Do not generate `.spec.ts` files. |
| `--skip-git` / `-g` | Do not run `git init`. |
| `--skip-install` | Do not run `npm install`. |
| `--package-manager npm\|pnpm\|yarn\|bun` | Which package manager to use. |
| `--prefix` / `-p` | Selector prefix (default `app`). |
| `--test-runner vitest\|karma` | Unit test runner. Default `vitest`. The help says Karma is deprecated for new projects. |
| `--view-encapsulation` | Default encapsulation for components (`Emulated`, `None`, `ShadowDom`). |
| `--file-name-style-guide 2016\|2025` | The 2025 style (default) generates `app.ts`; the 2016 style generates `app.component.ts`. |
| `--minimal` | Workspace without testing frameworks, for learning only. |
| `--create-application false` | Empty workspace, add apps later with `ng generate application` (monorepo). |
| `--directory` | Where to create the workspace. |
| `--strict` | Stricter type checking and budgets. |
| `--ai-config` | Generate AI assistant configuration files (for example for Claude Code). |
| `--dry-run` / `-d` | Show what would be created, write nothing. |

Examples:

```bash
# SCSS, no SSR, no git, defaults for everything else
ng new shop --style=scss --ssr=false --skip-git --defaults

# SSR + prerendering, pnpm
ng new blog --ssr --package-manager=pnpm

# Preview without writing files
ng new demo --dry-run
```

---

## 8. The Generated Project Structure

This is what `ng new demo --defaults` produced with CLI 22.3.x (verified by scaffolding it):

```
demo/
|-- .editorconfig
|-- .gitignore
|-- .prettierrc
|-- .vscode/                 editor recommendations, launch and task configs
|-- README.md
|-- angular.json             workspace and build configuration
|-- package.json
|-- tsconfig.json            base TypeScript config
|-- tsconfig.app.json        TS config for the application build
|-- tsconfig.spec.json       TS config for tests
|-- public/
|   `-- favicon.ico          static assets, copied as-is to the output
`-- src/
    |-- index.html           the single HTML page
    |-- main.ts              entry point
    |-- styles.css           global styles
    `-- app/
        |-- app.ts           root component class
        |-- app.html         root template
        |-- app.css          root component styles
        |-- app.spec.ts      root component test
        |-- app.config.ts    application-wide providers
        `-- app.routes.ts    route table (empty by default)
```

File by file:

| File | Purpose |
|---|---|
| `src/index.html` | Contains `<app-root></app-root>`, `<base href="/">`, meta tags. Angular injects the built scripts and styles here at build time. |
| `src/main.ts` | Calls `bootstrapApplication`. |
| `src/app/app.ts` | The root component. In the 2025 naming style the class is `App` (not `AppComponent`) and files lack the `.component` suffix. |
| `src/app/app.config.ts` | Exports `appConfig`, an `ApplicationConfig` listing providers (router, HTTP client, etc.). |
| `src/app/app.routes.ts` | Exports `routes`. |
| `public/` | Replaces the older `src/assets/` folder. Everything is copied to the output root. |
| `package.json` | Dependencies: `@angular/*`, `rxjs`, `tslib`. Notably in CLI 22 the default scaffold has **no `zone.js`** (zoneless) and uses Vitest and jsdom for tests. |

Dependencies in the generated `package.json` (22.3.x scaffold):

```json
{
  "dependencies": {
    "@angular/common": "^22.3.0",
    "@angular/compiler": "^22.3.0",
    "@angular/core": "^22.3.0",
    "@angular/forms": "^22.3.0",
    "@angular/platform-browser": "^22.3.0",
    "@angular/router": "^22.3.0",
    "rxjs": "~7.8.0",
    "tslib": "^2.3.0"
  },
  "devDependencies": {
    "@angular/build": "^22.3.1",
    "@angular/cli": "^22.3.1",
    "@angular/compiler-cli": "^22.3.0",
    "jsdom": "^31.0.0",
    "prettier": "^3.8.1",
    "typescript": "~6.0.2",
    "vitest": "^5.0.0"
  }
}
```

Each Angular release pins a supported TypeScript range, which is why `typescript` uses `~` and you should not upgrade it independently.

### Naming conventions

- Files are kebab-case: `user-profile.ts`, `user-profile.html`.
- In the **2025 style guide** (default for new projects): component `user-profile.ts` exports `UserProfile`; a service is `user-profile.ts` or `user.service.ts` depending on how you generate it. In the **2016 style** (older projects): `user-profile.component.ts` exports `UserProfileComponent`, `user.service.ts` exports `UserService`.
- Selectors use a prefix: `app-user-profile`. Change the prefix per workspace (`prefix` in `angular.json`).
- Feature folders (by domain) scale better than type folders: `features/orders/`, `features/users/`.

Legacy projects (Angular 16 and earlier, or created with the 2016 style) also have `app.component.ts`, `app.module.ts`, `app-routing.module.ts`, `src/assets/`, `src/environments/`, `src/polyfills.ts` and `src/test.ts`.

---

## 9. Bootstrapping: main.ts, app.config.ts and bootstrapApplication

Everything starts in `main.ts`. This is the real generated file:

```ts
// src/main.ts
import { bootstrapApplication } from '@angular/platform-browser';
import { appConfig } from './app/app.config';
import { App } from './app/app';

bootstrapApplication(App, appConfig)
  .catch((err) => console.error(err));
```

`bootstrapApplication(rootComponent, config)`:

1. Creates the **root (environment) injector** from the providers in `config`.
2. Creates the root component and attaches it to the element matching its selector (`<app-root>` in `index.html`).
3. Starts change detection.

It returns a promise, hence the `.catch`.

The config file:

```ts
// src/app/app.config.ts
import { ApplicationConfig, provideBrowserGlobalErrorListeners } from '@angular/core';
import { provideRouter } from '@angular/router';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideRouter(routes),
  ],
};
```

`providers` is where you register app-wide capabilities. Functions that start with `provide...` are the standard way:

```ts
import { provideHttpClient, withInterceptors, withFetch } from '@angular/common/http';
import { provideRouter, withComponentInputBinding, withViewTransitions } from '@angular/router';
import { provideClientHydration, withEventReplay } from '@angular/platform-browser';
import { provideZoneChangeDetection } from '@angular/core';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes, withComponentInputBinding(), withViewTransitions()),
    provideHttpClient(withFetch(), withInterceptors([authInterceptor])),
    provideClientHydration(withEventReplay()),      // only with SSR
    // provideZoneChangeDetection({ eventCoalescing: true }), // only for zone-based apps
  ],
};
```

The root component, as generated:

```ts
// src/app/app.ts
import { Component, signal } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  imports: [RouterOutlet],
  selector: 'app-root',
  styleUrl: './app.css',
  templateUrl: './app.html',
})
export class App {
  protected readonly title = signal('demo');
}
```

Notes:

- There is **no `standalone: true`**. Starting with Angular 19, components, directives and pipes are standalone by default. In Angular 14 to 18 you had to write `standalone: true`; you will see it in older code and it is still allowed.
- `imports` lists the other components, directives and pipes the template uses (`RouterOutlet` here). If the template uses something not in `imports`, the compiler errors.
- `protected readonly title = signal('demo')` makes a field available to the template but not to outside code.

Zone-based vs zoneless: older Angular used **zone.js** to patch browser APIs and trigger change detection after any async task. Zoneless apps rely on signals and explicit notifications instead and do not ship zone.js. The v22 scaffold has no zone-related provider, which is the zoneless default. If you open an older project you will see `provideZoneChangeDetection({ eventCoalescing: true })` in the config and `zone.js` in `angular.json` polyfills.

### Legacy bootstrapping (NgModule)

```ts
// main.ts (Angular 16 and earlier style)
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { AppModule } from './app/app.module';

platformBrowserDynamic()
  .bootstrapModule(AppModule)
  .catch((err) => console.error(err));
```

```ts
// app.module.ts
@NgModule({
  declarations: [AppComponent, HeaderComponent],
  imports: [BrowserModule, AppRoutingModule, HttpClientModule],
  providers: [],
  bootstrap: [AppComponent],
})
export class AppModule {}
```

---

## 10. Standalone vs NgModule

An **NgModule** was Angular's original way to group components, directives and pipes and to configure DI. A **standalone** component declares its own dependencies directly.

| | NgModule (legacy) | Standalone (modern) |
|---|---|---|
| Declaring a component | `declarations: [X]` in a module | Nothing; the component is self-contained |
| Using another component | Import its module into the same module | `imports: [Other]` in `@Component` |
| App providers | `providers` in `AppModule` | `providers` in `ApplicationConfig` |
| Lazy loading | `loadChildren: () => import('./x.module')...` | `loadComponent` / `loadChildren` returning routes |
| Bootstrap | `platformBrowserDynamic().bootstrapModule` | `bootstrapApplication` |
| Boilerplate | More files | Less |
| Default | Until v14 | `ng new` from v17; standalone is the default flag from v19 |

Side by side:

```ts
// Legacy
@Component({ selector: 'app-card', templateUrl: './card.component.html' })
export class CardComponent {}

@NgModule({
  declarations: [CardComponent],
  imports: [CommonModule],
  exports: [CardComponent],
})
export class CardModule {}
```

```ts
// Modern
@Component({
  selector: 'app-card',
  imports: [DatePipe],
  templateUrl: './card.html',
})
export class Card {}
```

Interop: a standalone component can import an NgModule (for example `MatButtonModule`) through `imports`, and an NgModule can import a standalone component. That is how old libraries and old apps coexist with new code. Migration is automated:

```bash
ng generate @angular/core:standalone      # migration schematic (guided, in steps)
```

(The schematic name is from my knowledge of Angular's migration tooling; run `ng generate @angular/core:` with tab completion or consult angular.dev to confirm the exact name in your version.)

Common mistake: a template error such as `'app-foo' is not a known element` almost always means you forgot to add `Foo` to the `imports` array of the component that uses it (or, in legacy code, to the module's `declarations`/`imports`).

---

## 11. angular.json in Depth

`angular.json` is the workspace configuration for the CLI: which projects exist, how to build, serve and test them.

The generated file (trimmed to important keys):

```json
{
  "$schema": "./node_modules/@angular/cli/lib/config/schema.json",
  "version": 1,
  "cli": { "packageManager": "npm" },
  "newProjectRoot": "projects",
  "projects": {
    "demo": {
      "projectType": "application",
      "root": "",
      "sourceRoot": "src",
      "prefix": "app",
      "architect": {
        "build": {
          "builder": "@angular/build:application",
          "options": {
            "browser": "src/main.ts",
            "tsConfig": "tsconfig.app.json",
            "assets": [{ "glob": "**/*", "input": "public" }],
            "styles": ["src/styles.css"]
          },
          "configurations": {
            "production": {
              "budgets": [
                { "type": "initial", "maximumWarning": "500kB", "maximumError": "1MB" },
                { "type": "anyComponentStyle", "maximumWarning": "4kB", "maximumError": "8kB" }
              ],
              "outputHashing": "all"
            },
            "development": { "optimization": false, "extractLicenses": false, "sourceMap": true }
          },
          "defaultConfiguration": "production"
        },
        "serve": {
          "builder": "@angular/build:dev-server",
          "configurations": {
            "production":  { "buildTarget": "demo:build:production" },
            "development": { "buildTarget": "demo:build:development" }
          },
          "defaultConfiguration": "development"
        },
        "test": { "builder": "@angular/build:unit-test" }
      }
    }
  }
}
```

Reading it:

| Key | Meaning |
|---|---|
| `projects` | Each app or library in the workspace. A monorepo has several. |
| `root` / `sourceRoot` | Project folder and its source folder. |
| `prefix` | Selector prefix used by generators and the lint rule. |
| `architect` | The targets (tasks): `build`, `serve`, `test`, and others you can add (`lint`, `extract-i18n`). |
| `builder` | The tool that runs the target. `@angular/build:application` is the esbuild-based app builder; `@angular/build:dev-server` is the Vite-based dev server; `@angular/build:unit-test` runs unit tests. |
| `options` | Settings common to all configurations. |
| `browser` | Entry point (`main.ts`). With SSR you also see `server` and `ssr` keys. |
| `assets` | Files copied to the output. |
| `styles` | Global style files, `scripts` for global scripts. |
| `configurations` | Named overrides, selected with `--configuration` (`-c`). |
| `defaultConfiguration` | Used when no `-c` is given. Note `ng build` defaults to production, `ng serve` to development. |
| `budgets` | Size limits that warn or fail the build. |
| `outputHashing: "all"` | File names get content hashes for cache busting. |

Common edits:

```json
"options": {
  "polyfills": ["zone.js"],                 // only for zone-based apps
  "stylePreprocessorOptions": { "includePaths": ["src/styles"] },
  "allowedCommonJsDependencies": ["lodash"]
}
```

```json
// Add a staging configuration
"configurations": {
  "staging": {
    "optimization": true,
    "sourceMap": true,
    "fileReplacements": [
      { "replace": "src/environments/environment.ts",
        "with": "src/environments/environment.staging.ts" }
    ]
  }
}
```

```bash
ng build -c staging
```

Environments are no longer generated by default. Add them with `ng generate environments` (it creates `src/environments/` and wires up `fileReplacements`).

Older projects used `@angular-devkit/build-angular:browser` (Webpack) and `@angular-devkit/build-angular:dev-server`. Migrating to the new builder is available as `ng update @angular/cli --name use-application-builder`.

---

## 12. TypeScript Configuration Files

Three files, chained by `extends`:

```
tsconfig.json          base options + references
 |-- tsconfig.app.json   app build: includes src/**/*.ts, excludes *.spec.ts
 `-- tsconfig.spec.json  tests: includes *.spec.ts and test globals
```

The generated base file (comments removed):

```json
{
  "compileOnSave": false,
  "compilerOptions": {
    "noImplicitOverride": true,
    "noPropertyAccessFromIndexSignature": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "skipLibCheck": true,
    "isolatedModules": true,
    "experimentalDecorators": true,
    "importHelpers": true,
    "target": "ES2022",
    "module": "preserve"
  },
  "angularCompilerOptions": {
    "enableI18nLegacyMessageIdFormat": false,
    "strictInjectionParameters": true,
    "strictInputAccessModifiers": true
  },
  "files": [],
  "references": [
    { "path": "./tsconfig.app.json" },
    { "path": "./tsconfig.spec.json" }
  ]
}
```

Note that in this CLI 22.3 scaffold `"strict": true` is **not** in the base file I generated. Earlier versions of the scaffold included `"strict": true` and `"strictTemplates": true` under `angularCompilerOptions`. Because the `--strict` flag exists on `ng new`, and because I only generated with `--defaults`, check your own `tsconfig.json` and enable strictness explicitly. This is unverified for other options and versions, so treat the following as a recommendation, not a statement of the default:

```json
{
  "compilerOptions": { "strict": true },
  "angularCompilerOptions": {
    "strictTemplates": true,
    "strictInjectionParameters": true,
    "strictInputAccessModifiers": true
  }
}
```

| Option | Why it matters |
|---|---|
| `strict` | Turns on `strictNullChecks`, `noImplicitAny` and friends. |
| `strictTemplates` | Type-checks template expressions, inputs and outputs against component types. Catches many bugs at compile time. |
| `experimentalDecorators` | Angular's decorators use the TypeScript decorator implementation (not the TC39 standard one). |
| `isolatedModules` | Each file must be compilable alone, which helps esbuild. |
| `target: ES2022` | Output modern JavaScript; works with class fields. |
| `module: preserve` | Leave `import`/`export` for the bundler. |
| `noImplicitOverride` | Requires the `override` keyword when overriding a base member. |
| `noPropertyAccessFromIndexSignature` | Forces `obj['key']` for index signature access. |
| `types` in `tsconfig.app.json` | `[]` means no ambient global types leak into the app; `tsconfig.spec.json` adds `vitest/globals`. |

Path aliases (to avoid `../../../`):

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@app/*": ["src/app/*"],
      "@env/*": ["src/environments/*"]
    }
  }
}
```

```ts
import { UserService } from '@app/core/user.service';
```

(`baseUrl` is not required in newer TypeScript when you use relative `paths` values; TypeScript 6 deprecates `baseUrl`. If you hit a deprecation message, drop `baseUrl` and use `"@app/*": ["./src/app/*"]`. I did not test this combination; verify on your version.)

---

## 13. Everyday CLI Commands: serve, build, test, generate

### ng serve

```bash
ng serve                 # http://localhost:4200, dev configuration, live reload / HMR
ng serve --open          # open the browser
ng serve --port 4300
ng serve --host 0.0.0.0  # reachable from other devices on the network
ng serve -c production   # serve the production build
ng serve --proxy-config proxy.conf.json
```

Proxy config to avoid CORS during development:

```json
{
  "/api": { "target": "http://localhost:3000", "secure": false }
}
```

### ng build

```bash
ng build                          # production by default, output in dist/<project>/
ng build --configuration development
ng build --watch --configuration development
```

Output goes to `dist/<project>/`. With the application builder the static files are normally in a `browser/` subfolder (and `server/` when SSR is enabled); inspect `dist/` after your first build to confirm the layout (not verified here).

The production build performs ahead-of-time (AOT) compilation of templates, tree-shaking, minification, and hashing. AOT means template errors appear at build time, not in the browser.

### ng test

```bash
ng test                  # runs unit tests (Vitest in new projects)
ng test --watch=false    # single run, e.g. in CI
```

New projects (CLI 21+) use Vitest through the `@angular/build:unit-test` builder. Older projects use Karma and Jasmine with `ng test` launching Chrome. A generated spec:

```ts
import { TestBed } from '@angular/core/testing';
import { App } from './app';

describe('App', () => {
  beforeEach(async () => {
    await TestBed.configureTestingModule({ imports: [App] }).compileComponents();
  });

  it('should create the app', () => {
    const fixture = TestBed.createComponent(App);
    expect(fixture.componentInstance).toBeTruthy();
  });
});
```

### ng generate (alias g)

```bash
ng generate component user-card      # ng g c user-card
ng g service services/auth           # ng g s ...
ng g directive highlight
ng g pipe truncate
ng g guard auth                      # prompts for guard type
ng g interceptor auth
ng g resolver product
ng g interface models/user
ng g enum models/role
ng g class models/cart
ng g environments
ng g module shared                   # legacy, rarely needed
ng g library my-lib
ng g application admin
ng g config karma                    # generate a config file
```

I verified the list of schematics from `ng generate --help` on 22.3.x. Useful flags for component generation:

```bash
ng g c shop/product-list --dry-run              # preview
ng g c user-card --inline-template --inline-style --skip-tests
ng g c layout --change-detection=OnPush
ng g c card --flat                               # no folder
ng g c card --style=scss
```

A dry run of `ng generate component foo` produced exactly: `foo.css`, `foo.spec.ts`, `foo.ts`, `foo.html`, all under `src/app/foo/`. The class is `Foo` with selector `app-foo`.

### Other commands

```bash
ng update                       # list available updates
ng update @angular/core @angular/cli   # update with automated migrations
ng add @angular/material        # install a package and run its setup schematic
ng add @angular/ssr
ng lint                         # only after you run `ng add angular-eslint`
ng extract-i18n                 # extract translatable strings
ng cache clean                  # clear the build cache
ng analytics disable            # opt out of CLI usage analytics
ng config                       # read/write angular.json values
```

---

## 14. Editor Setup and Angular DevTools

### VS Code

The scaffold recommends the official extension in `.vscode/extensions.json`:

```json
{ "recommendations": ["angular.ng-template"] }
```

**Angular Language Service** (`angular.ng-template`) gives template autocomplete, type errors in `.html` files, go-to-definition from template to class, and quick fixes (such as adding a missing import). Other helpful tools: ESLint with `angular-eslint`, Prettier (the scaffold has `.prettierrc`), EditorConfig.

Add ESLint:

```bash
ng add angular-eslint
```

JetBrains IDEs (WebStorm) also have first-party Angular support.

### Angular DevTools

A browser extension (Chrome and Firefox) for inspecting a running Angular app. It adds an "Angular" tab in browser developer tools with:

- **Components** tab: the component tree, inputs, outputs, current state, and the injector tree.
- **Profiler** tab: records change detection cycles and shows how long each component took.
- **Router** tab: shows the route tree.
- **Signals / dependency graph views** in newer releases (availability depends on the DevTools version; I have not verified specifics).

It works only on development builds with `ng serve` in the standard way, and a production build limits what can be inspected. In the console you can also use `ng.getComponent($0)` on a selected element in dev mode:

```js
// Select an element in the Elements panel, then in the console:
ng.getComponent($0)       // the component instance
ng.getOwningComponent($0) // its owning component
```

### AI-assistant configuration

`ng new --ai-config` (and `ng generate ai-config`) can generate instruction files for AI coding tools (for example `CLAUDE.md`) and set up the Angular MCP server. This is optional.

---

## 15. Versions and the Release Schedule

Angular follows **semantic versioning** with a predictable cadence:

- A **major** release roughly every **6 months** (May/June and November).
- **Minor** releases with new features, and **patch** releases with fixes, in between (patches weekly-ish).
- Each major version gets **6 months of active support** (bug fixes and features through minors) followed by **12 months of long-term support** (critical fixes and security only), 18 months in total.
- Breaking changes are announced via deprecations first, and `ng update` ships migration schematics.

Actual release dates, read from npm publish times:

| Version | Released |
|---|---|
| 17.0.0 | 2023-11-08 |
| 18.0.0 | 2024-05-22 |
| 19.0.0 | 2024-11-19 |
| 20.0.0 | 2025-05-28 |
| 21.0.0 | 2025-11-19 |
| 22.0.0 | 2026-06-03 |

At the time of writing, `@angular/core` latest is **22.3.3** and `@angular/cli` latest is **22.3.1**. Check:

```bash
npm view @angular/core version
ng version
```

Rules to remember:

1. **Keep `@angular/*` packages on the same version.** Mixing `@angular/core@21` with `@angular/router@22` causes peer dependency errors.
2. **Upgrade one major at a time**: 20 to 21, then 21 to 22. The update guide at `angular.dev/update-guide` generates the steps.
3. Use `ng update` rather than editing `package.json`, so migrations run.
4. Check Node and TypeScript compatibility for the target version before upgrading.

```bash
ng update @angular/core@22 @angular/cli@22
```

Feature stability labels you will see in docs and release notes: **experimental**, **developer preview**, **stable**. Do not build critical code on the first two without accepting API changes. For example, signal forms were introduced as experimental in v21; check angular.dev for their current status in your version.

Zoneless history in one line: experimental (v18/v19), developer preview (v20), default for new apps (v21 and later, as seen in the v22 scaffold which has no zone.js). Existing apps are not changed automatically.

---

## 16. Your First Change

Create the project and a small feature.

```bash
ng new todo-app --style=scss --defaults
cd todo-app
ng generate component todo-list
ng serve --open
```

Replace the generated files:

```ts
// src/app/todo-list/todo-list.ts
import { Component, computed, signal } from '@angular/core';

interface Todo {
  id: number;
  title: string;
  done: boolean;
}

@Component({
  selector: 'app-todo-list',
  templateUrl: './todo-list.html',
  styleUrl: './todo-list.scss',
})
export class TodoList {
  private nextId = 1;
  protected readonly todos = signal<Todo[]>([]);
  protected readonly remaining = computed(() => this.todos().filter((t) => !t.done).length);

  protected add(title: string): void {
    const clean = title.trim();
    if (!clean) return;
    this.todos.update((list) => [...list, { id: this.nextId++, title: clean, done: false }]);
  }

  protected toggle(id: number): void {
    this.todos.update((list) => list.map((t) => (t.id === id ? { ...t, done: !t.done } : t)));
  }
}
```

```html
<!-- src/app/todo-list/todo-list.html -->
<h2>Todos ({{ remaining() }} left)</h2>

<input #title placeholder="New todo" (keyup.enter)="add(title.value); title.value = ''" />
<button (click)="add(title.value); title.value = ''">Add</button>

<ul>
  @for (todo of todos(); track todo.id) {
    <li [class.done]="todo.done" (click)="toggle(todo.id)">{{ todo.title }}</li>
  } @empty {
    <li>Nothing to do.</li>
  }
</ul>
```

Use it in the root component:

```ts
// src/app/app.ts
import { Component } from '@angular/core';
import { TodoList } from './todo-list/todo-list';

@Component({
  selector: 'app-root',
  imports: [TodoList],
  template: `<app-todo-list />`,
})
export class App {}
```

What this shows:

- A component created by the CLI and registered through `imports` (standalone).
- State in a `signal`, derived state in `computed`.
- Template reference variable `#title` and event binding `(keyup.enter)`.
- New control flow `@for` with the mandatory `track`, and `@empty`.
- The browser updates immediately when you save, through the dev server's live reload.

Compare the legacy equivalent of the list:

```html
<ul>
  <li *ngFor="let todo of todos(); trackBy: trackById" [class.done]="todo.done">{{ todo.title }}</li>
  <li *ngIf="todos().length === 0">Nothing to do.</li>
</ul>
```

(`*ngFor` and `*ngIf` need `NgFor`/`NgIf` or `CommonModule` in `imports`, and are deprecated in favour of the built-in control flow.)

---

## 17. Common Setup Problems

| Problem | Cause | Fix |
|---|---|---|
| `ng: command not found` | CLI not installed globally or npm bin not on PATH | `npm i -g @angular/cli` or use `npx @angular/cli ...` |
| `The current Node.js version is not supported` | Odd-numbered or too old Node | Install a supported LTS (see `npm view @angular/cli engines`) |
| `EACCES` permission errors on global install | npm global prefix is a root-owned directory | Use a Node version manager (nvm, fnm, volta) instead of `sudo` |
| `Port 4200 is already in use` | Another dev server running | `ng serve --port 4300` or stop the other process |
| `'app-foo' is not a known element` | Component not in `imports` of the using component (or not declared in a module) | Add it to `imports` |
| `Can't bind to 'ngModel' since it isn't a known property of 'input'` | `FormsModule` not imported | Add `FormsModule` to the component `imports` |
| `Can't bind to 'ngClass'` / `ngIf` / `ngFor` unknown | Directive not imported (legacy syntax) | Import `NgClass`, `NgIf`, `NgFor` or switch to `@if`/`@for`, `[class]` |
| `No provider for HttpClient` (NullInjectorError) | Missing `provideHttpClient()` | Add it to `app.config.ts` providers |
| `NG0203: inject() must be called from an injection context` | `inject()` used outside a constructor, field initializer or factory | Call it in a field initializer or use `runInInjectionContext` |
| Peer dependency conflict on `npm install` | Mixed `@angular/*` versions or incompatible library | Align versions, run `ng update`, only then consider `--legacy-peer-deps` |
| Blank page, console error about `zone.js` | Legacy app missing the polyfill, or zoneless app with code relying on zone | Add `zone.js` to `polyfills` for zone-based apps, or fix reliance on zone |
| UI does not update after data changes (zoneless / OnPush) | Mutated a plain field instead of updating a signal or calling `markForCheck` | Hold state in signals, or use the `async` pipe |
| Budgets exceeded error in production build | Bundle larger than `budgets` | Lazy load routes, remove unused imports, or raise the budget deliberately |
| Stale behaviour after dependency changes | Build cache | `ng cache clean`, delete `node_modules/.angular` |
| `ng new` fails inside a folder | You are inside an existing workspace | `cd` out of it |
| Old tutorial code does not compile | Uses `*ngIf`, NgModules, `AppComponent` naming | Translate to modern syntax; see section 10 |

Debugging tips:

- Read the **first** error in the terminal; later ones are often consequences.
- Template errors name the file and line, for example `NG8001`, `NG8002`. Search the code on angular.dev/errors.
- Run `ng version` and attach it to bug reports.
- If `node_modules` is corrupted: delete `node_modules` and the lock file only if needed, then `npm install`.

---

## Quick Cheat Sheet

```bash
npm i -g @angular/cli            # install
ng new app --style=scss --ssr=false --defaults
ng serve -o                      # dev server on :4200
ng build                         # production build to dist/
ng test                          # unit tests (Vitest in new projects)
ng g c name   | ng g s name | ng g d name | ng g p name | ng g guard name
ng update @angular/core @angular/cli
ng add <package>
ng version
```

| Topic | Remember |
|---|---|
| Entry point | `main.ts` calls `bootstrapApplication(App, appConfig)` |
| App-wide providers | `providers` in `app.config.ts` using `provideRouter`, `provideHttpClient` ... |
| Standalone | Default since v19; `imports` array in `@Component` replaces NgModules |
| File naming | 2025 style: `user.ts` -> `User`; 2016 style: `user.component.ts` -> `UserComponent` |
| `angular.json` | Projects, `architect` targets, builders, configurations, budgets |
| Builder | `@angular/build:application` (esbuild), dev server on Vite |
| Strictness | Enable `strict` and `strictTemplates` |
| Zone | Newer scaffold has no zone.js; older apps do |
| Release cadence | Major every ~6 months, 6 months active + 12 months LTS |
| Upgrade | One major at a time with `ng update` |
| Static files | `public/` (older: `src/assets/`) |
| Legacy | NgModules, `*ngIf`/`*ngFor`, `HttpClientModule`, `AppComponent` |

---

## Practice Questions

1. What is the difference between AngularJS and Angular?

<details><summary>Answer</summary>

AngularJS (1.x, 2010) is a JavaScript framework built on MVC/`$scope` and a digest cycle, and it reached end of life in December 2021. Angular (2 and later) is a complete TypeScript rewrite built on a component tree, dependency injection and a compiler, and it is actively maintained with a major release about every six months. They are not compatible; migrating means rewriting.

</details>

2. What does `bootstrapApplication(App, appConfig)` do, and what goes in `appConfig`?

<details><summary>Answer</summary>

It creates the root injector from the providers in the config, instantiates the root component `App`, attaches it to the matching element (such as `<app-root>` in `index.html`), and starts change detection. `appConfig` is an `ApplicationConfig` whose `providers` array registers app-wide features such as `provideRouter(routes)`, `provideHttpClient()`, and hydration.

</details>

3. Why does a template error say `'app-card' is not a known element`, and how do you fix it in a standalone project?

<details><summary>Answer</summary>

The component using `<app-card>` does not know about the `Card` component. In a standalone project add `Card` to the `imports` array of the `@Component` that uses it. In legacy NgModule code, the component must be declared in a module that the using module imports.

</details>

4. Name the three tsconfig files in a generated project and their purpose.

<details><summary>Answer</summary>

`tsconfig.json` holds the base compiler and Angular compiler options and references the others. `tsconfig.app.json` extends it for the application build, including `src/**/*.ts` and excluding specs. `tsconfig.spec.json` extends it for tests, includes `*.spec.ts` and adds test globals (such as `vitest/globals`).

</details>

5. What do `builder`, `configurations` and `defaultConfiguration` mean in `angular.json`?

<details><summary>Answer</summary>

`builder` names the tool that executes a target (for example `@angular/build:application` for `build`). `configurations` are named sets of option overrides (such as `production` and `development`) selected by `--configuration`/`-c`. `defaultConfiguration` is the one used when none is specified: `ng build` defaults to production and `ng serve` to development in the generated file.

</details>

6. What is the release and support policy for Angular major versions?

<details><summary>Answer</summary>

A major version ships about every six months (May/June and November). Each major gets six months of active support followed by twelve months of long-term support with only critical and security fixes, so 18 months total. Upgrades should be done one major version at a time with `ng update`, keeping all `@angular/*` packages on the same version.

</details>

7. How did the 2016 and 2025 file naming styles differ, and what does the generated root component look like in the 2025 style?

<details><summary>Answer</summary>

The 2016 style uses suffixes such as `app.component.ts` with class `AppComponent`. The 2025 style (default in new projects) drops the suffix: `app.ts` with class `App`, along with `app.html` and `app.css`. The same applies to generated components: `ng g c foo` creates `foo.ts`, `foo.html`, `foo.css`, `foo.spec.ts` with class `Foo`.

</details>

8. What is zone.js and how does a zoneless app differ?

<details><summary>Answer</summary>

zone.js patches async browser APIs so Angular knows when something might have changed and can run change detection automatically. A zoneless app does not ship zone.js; change detection is scheduled by signal updates, template events, the `async` pipe, `markForCheck`, and similar notifications. Zoneless was experimental in v18/19, developer preview in v20, and the default for new apps in the current scaffold (no zone.js in `package.json`). Mutating plain fields without signals may not update the view in zoneless apps.

</details>

9. Give three reasons a team might choose Angular over React.

<details><summary>Answer</summary>

(1) It is a full framework with official solutions for routing, forms, HTTP, DI and testing, so there are fewer library decisions. (2) Strong conventions and CLI generators make large codebases consistent, and `ng update` migrations make upgrades manageable. (3) TypeScript is first-class and templates are type-checked in strict mode. The trade-off is a larger initial learning curve.

</details>

10. You see `NullInjectorError: No provider for HttpClient`. What happened and what is the modern fix?

<details><summary>Answer</summary>

A component or service called `inject(HttpClient)` (or asked for it in a constructor) but nothing provided `HttpClient`. In a standalone app add `provideHttpClient()` (optionally with `withFetch()` and `withInterceptors([...])`) to the `providers` array of `app.config.ts`. In legacy NgModule code you would import `HttpClientModule` instead.

</details>
