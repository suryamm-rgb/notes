# Angular Animations

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [The Animation Landscape and Version Status](#1-the-animation-landscape-and-version-status)
2. [Plain CSS Animations in Angular](#2-plain-css-animations-in-angular)
3. [animate.enter and animate.leave](#3-animateenter-and-animateleave)
4. [Callbacks with animate.enter and animate.leave](#4-callbacks-with-animateenter-and-animateleave)
5. [Setting Up @angular/animations](#5-setting-up-angularanimations)
6. [Triggers, States and Transitions](#6-triggers-states-and-transitions)
7. [style, animate, Timing and Easing](#7-style-animate-timing-and-easing)
8. [Keyframes](#8-keyframes)
9. [Enter and Leave Aliases and Dynamic Values](#9-enter-and-leave-aliases-and-dynamic-values)
10. [Group, Sequence, Query and Stagger](#10-group-sequence-query-and-stagger)
11. [Route Animations and animateChild](#11-route-animations-and-animatechild)
12. [Reusable Animations](#12-reusable-animations)
13. [Animation Callbacks and Programmatic Control](#13-animation-callbacks-and-programmatic-control)
14. [Disabling Animations](#14-disabling-animations)
15. [View Transitions with the Router](#15-view-transitions-with-the-router)
16. [Reduced Motion and Accessibility](#16-reduced-motion-and-accessibility)
17. [Performance](#17-performance)
18. [Testing Animations](#18-testing-animations)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. The Animation Landscape and Version Status

Angular has had several ways to animate over the years. Knowing which is which prevents a lot of confusion when you read old code.

| Approach | What it is | Status |
|---|---|---|
| Plain CSS (transitions, `@keyframes`, classes) | Browser-native | Always available and always fine |
| `@angular/animations` | A JavaScript DSL (`trigger`, `state`, `transition`, `animate`) built on the Web Animations API | **Deprecated** in the Angular docs since v20.2. The package is still shipped (it is present in v22.3.x) and still works, but new code should not start with it |
| `animate.enter` / `animate.leave` | Template syntax that applies CSS classes (or runs a callback) when an element enters or leaves the DOM | Introduced in v20.2. The recommended replacement for enter/leave animations |
| View Transitions API | Browser API for animating between DOM states and pages; Angular Router integrates with it | Available through `withViewTransitions()`; depends on browser support |

Honest notes:

- Verified on npm: `@angular/animations@22.3.3` (the latest at the time of writing) carries the deprecation notice "Use `animate.enter` and `animate.leave` instead". It has not been removed; it is still published at the same version as the rest of the framework and still works.
- `provideAnimations()` and `provideAnimationsAsync()` are the setup functions for the old package. They are part of the same deprecation story.
- Angular Material no longer requires `@angular/animations` in current versions (its components use CSS animation).
- Many tutorials and large production codebases still use `@angular/animations`, so you need to read it fluently even if you write new code with CSS.

What the old system was good at that CSS alone is not: animating to/from `height: auto` with `*` values, orchestrating child animations (`query`, `stagger`, `animateChild`), and animating route transitions with two views at once. For those, the modern guidance is CSS (`grid-template-rows` tricks, `interpolate-size`), the View Transitions API, or `animate.leave` with CSS.

---

## 2. Plain CSS Animations in Angular

Angular does not get in the way of CSS. State changes are expressed with class or style bindings, and the browser does the animation.

```ts
@Component({
  selector: 'app-panel',
  template: `
    <button (click)="open.set(!open())">Toggle</button>
    <div class="panel" [class.open]="open()">Content</div>
  `,
  styles: `
    .panel {
      max-height: 0;
      opacity: 0;
      overflow: hidden;
      transition: max-height 250ms ease, opacity 250ms ease;
    }
    .panel.open { max-height: 300px; opacity: 1; }
  `,
})
export class PanelComponent { open = signal(false); }
```

Limitations of pure CSS, which the next section addresses:

1. CSS cannot animate an element **being removed**. When `@if` becomes false, Angular removes the node immediately, so there is nothing to fade out.
2. CSS cannot animate **to** an element that did not exist yet without `@keyframes` or `@starting-style`. A `@keyframes` animation on the new element works fine for entering.
3. Animating `height: auto` was historically impossible; modern CSS has `interpolate-size: allow-keywords` (new browsers only) and the `grid-template-rows: 0fr -> 1fr` technique.

```css
/* height auto animation that works widely */
.collapse { display: grid; grid-template-rows: 0fr; transition: grid-template-rows .25s; }
.collapse.open { grid-template-rows: 1fr; }
.collapse > .inner { overflow: hidden; }
```

---

## 3. animate.enter and animate.leave

Added in **Angular 20.2**. You attach one or more CSS class names that Angular applies at the right moments, and Angular waits for the animation to finish before removing a leaving element.

### Enter

```html
@if (visible()) {
  <div animate.enter="fade-in">Hello</div>
}
```

```css
.fade-in {
  animation: fade-in 300ms ease-out;
}
@keyframes fade-in {
  from { opacity: 0; transform: translateY(8px); }
  to   { opacity: 1; transform: none; }
}
```

When the element is inserted, Angular adds the class `fade-in`. When the animation ends (or the timeout elapses), it removes the class. If you prefer a transition, use `@starting-style`:

```css
.slide-in {
  transition: opacity 250ms, transform 250ms;
  @starting-style { opacity: 0; transform: translateX(-20px); }
}
```

### Leave

```html
@if (visible()) {
  <div animate.leave="fade-out">Goodbye</div>
}
```

```css
.fade-out { animation: fade-out 250ms forwards; }
@keyframes fade-out { to { opacity: 0; transform: translateY(-8px); } }
```

Angular adds the class when the element is about to be removed and removes the node from the DOM **after the animation (or transition) finishes**. Without `animate.leave`, the node is removed instantly.

### Both together, with a list

```html
<ul>
  @for (t of todos(); track t.id) {
    <li animate.enter="item-in" animate.leave="item-out">{{ t.text }}</li>
  }
</ul>
```

Works with `@if`, `@for`, `@switch`, and also on elements removed by component destruction (such as route changes). Each item added or removed animates independently.

### Binding a class dynamically

```html
<div [animate.enter]="enterClass()" [animate.leave]="['fade-out', 'shrink']">...</div>
```

`animate.enter` and `animate.leave` accept a string of space-separated classes, an array, or a bound expression.

### Rules and gotchas

1. The animation must be defined by CSS (an `animation` or `transition` that actually runs). If no animation is detected, the element is removed right away.
2. Angular puts a cap on how long it waits (the `MAX_ANIMATION_TIMEOUT` token, default 4000 ms, can be changed with a provider). This guards against animations that never end.
3. Only the element carrying `animate.leave` is waited for. Its children can animate too, as long as the animation is on the marked element or its descendants running within the timeout.
4. If class-based CSS is in a component's stylesheet, it is scoped by encapsulation as usual. That is fine because the class is applied to an element in that component's template.
5. `@angular/animations` and `animate.enter/leave` should not be mixed on the same element.

### Migrating from triggers

Old:

```ts
trigger('fade', [
  transition(':enter', [style({ opacity: 0 }), animate('300ms', style({ opacity: 1 }))]),
  transition(':leave', [animate('300ms', style({ opacity: 0 }))]),
])
```

New:

```html
<div animate.enter="fade-in" animate.leave="fade-out"></div>
```

with CSS classes defining the keyframes. State-based animations (`state('open', ...)`) become class bindings with CSS transitions.

---

## 4. Callbacks with animate.enter and animate.leave

Sometimes you need JavaScript to run the animation, for example with the Web Animations API or a library such as GSAP or Motion. Bind an **event-style** expression:

```html
@if (visible()) {
  <div (animate.enter)="onEnter($event)" (animate.leave)="onLeave($event)">Content</div>
}
```

```ts
import { AnimationCallbackEvent } from '@angular/core';

onEnter(e: AnimationCallbackEvent) {
  e.target.animate(
    [{ opacity: 0 }, { opacity: 1 }],
    { duration: 300, easing: 'ease-out' },
  ).finished.then(() => e.animationComplete());
}

onLeave(e: AnimationCallbackEvent) {
  const anim = e.target.animate([{ opacity: 1 }, { opacity: 0 }], 250);
  anim.onfinish = () => e.animationComplete();   // IMPORTANT: tell Angular it can remove the node
}
```

`AnimationCallbackEvent` has two members: `target` (the element) and `animationComplete()` (a function to call when finished). For leave, **you must call `animationComplete()`**, otherwise the element stays until the max timeout fires.

Function-valued bindings also exist: `[animate.leave]="leaveFn"` can bind a function (see the API reference; I verified the types `AnimationCallbackEvent` and `MAX_ANIMATION_TIMEOUT` are exported from `@angular/core`).

### Using a library

```ts
import { animate } from 'motion';   // example library, not part of Angular

onLeave(e: AnimationCallbackEvent) {
  animate(e.target, { opacity: 0, y: -10 }, { duration: 0.25 }).finished.then(e.animationComplete);
}
```

---

## 5. Setting Up @angular/animations

Legacy but extremely common. Install is automatic in new workspaces created before the deprecation; otherwise:

```bash
npm install @angular/animations
```

### Standalone apps

```ts
// app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideAnimationsAsync } from '@angular/platform-browser/animations/async';
// or: import { provideAnimations } from '@angular/platform-browser/animations';

export const appConfig: ApplicationConfig = {
  providers: [provideAnimationsAsync()],
};
```

| Provider | Behaviour |
|---|---|
| `provideAnimations()` | Eagerly includes the animation engine in the main bundle |
| `provideAnimationsAsync()` | Lazy loads the animation engine, reducing the initial bundle. Accepts `'animations' | 'noop'` as an argument (`provideAnimationsAsync('noop')` disables animations) |
| `provideNoopAnimations()` | Animations are parsed but instantly complete (tests, disabling) |

### NgModule apps

```ts
@NgModule({
  imports: [BrowserModule, BrowserAnimationsModule],   // or NoopAnimationsModule
})
export class AppModule {}
```

`BrowserAnimationsModule` is the legacy NgModule form of `provideAnimations()`.

### Component usage

```ts
import { trigger, state, style, transition, animate } from '@angular/animations';

@Component({
  selector: 'app-box',
  animations: [ /* triggers */ ],
  template: `<div [@openClose]="isOpen() ? 'open' : 'closed'">...</div>`,
})
export class BoxComponent {}
```

If you forget the provider you get the runtime error "NG05105: Unexpected synthetic property @openClose found. Please make sure that: Either `BrowserAnimationsModule` or `NoopAnimationsModule` are imported in your application."

---

## 6. Triggers, States and Transitions

A **trigger** has a name and a list of **states** and **transitions**. In the template you bind the trigger name prefixed by `@` to an expression yielding a state name.

```ts
import { trigger, state, style, transition, animate } from '@angular/animations';

@Component({
  selector: 'app-drawer',
  template: `
    <button (click)="toggle()">Toggle</button>
    <div class="drawer" [@openClose]="isOpen() ? 'open' : 'closed'">Content</div>
  `,
  animations: [
    trigger('openClose', [
      state('open',   style({ height: '200px', opacity: 1,  backgroundColor: 'lightgreen' })),
      state('closed', style({ height: '0',     opacity: .2, backgroundColor: 'lightgray' })),
      transition('open => closed', [animate('300ms ease-in')]),
      transition('closed => open', [animate('200ms ease-out')]),
    ]),
  ],
  styles: `.drawer { overflow: hidden; }`,
})
export class DrawerComponent {
  isOpen = signal(true);
  toggle() { this.isOpen.update(v => !v); }
}
```

### State vs transition

- `state(name, style(...))` defines the **end styles** for a state. They stay applied while in that state.
- `transition(expr, steps)` defines how to get from one state to another.

### Transition expressions

| Expression | Meaning |
|---|---|
| `'open => closed'` | From open to closed |
| `'open <=> closed'` | Both directions |
| `'open => *'` | Open to anything |
| `'* => *'` | Any change |
| `'void => *'` / `':enter'` | Element being added |
| `'* => void'` / `':leave'` | Element being removed |
| `':increment'` / `':decrement'` | Numeric state going up or down |
| `'* => open, closed => *'` | A comma list |
| `(from, to) => boolean` | A function returning true to match |

The special state `*` (wildcard) means any state. In a style, `'*'` means "the computed value", useful for `height: '*'`:

```ts
transition(':leave', [style({ height: '*' }), animate('200ms', style({ height: 0 }))])
```

### Binding forms

```html
<div [@openClose]="state()"></div>              <!-- bound state -->
<div [@openClose]="{ value: state(), params: { time: '300ms' } }"></div>  <!-- with params -->
<div @fadeIn></div>                              <!-- static trigger, fires on enter/leave -->
```

Without a binding, `@fadeIn` has the implicit state `void` to/from `*` transitions, so it only animates on add and remove.

### Gotchas

1. State names are strings (or booleans, which Angular treats as `'true'`/`'false'`, with `1/0` shorthand). A `null` or `undefined` state also becomes `void`/not-matched.
2. If no transition matches a state change, the element jumps straight to the new state's styles with no animation.
3. The `@trigger` binding is a property of the **element**, so it must be on an element in the component's template and the component must list the trigger in `animations`.
4. Animating `display: none` is not possible; use `opacity`/`visibility` or leave the element out with `@if` plus `:leave`.

---

## 7. style, animate, Timing and Easing

### The `animate()` timing string

```
animate('duration delay easing')
animate('300ms')
animate('0.3s 100ms ease-in-out')
animate(300)                  // number means milliseconds
```

Easing values: `linear`, `ease`, `ease-in`, `ease-out`, `ease-in-out`, `cubic-bezier(.4,0,.2,1)`, and the Material style `cubic-bezier(0.4, 0.0, 0.2, 1)`. Spring-like easing can be done with `linear()` in newer browsers (a CSS function that the Web Animations API accepts).

### `animate(timing, style)` vs `animate(timing)`

```ts
transition('closed => open', [
  style({ opacity: 0, transform: 'translateY(-10px)' }),     // starting styles (applied immediately)
  animate('250ms ease-out', style({ opacity: 1, transform: 'none' })), // final styles
])
```

If you give `animate` no style, it animates to the destination state's styles (defined with `state()`) or to the element's natural styles.

### Style properties

Use camelCase or quoted kebab-case: `backgroundColor` or `'background-color'`. Properties that animate smoothly: `opacity`, `transform`, `color`, `backgroundColor`, `width`, `height`, margin/padding. Use `transform` and `opacity` for performance (section 17).

---

## 8. Keyframes

```ts
import { keyframes } from '@angular/animations';

trigger('wiggle', [
  transition('* => wiggle', [
    animate('600ms ease-in-out', keyframes([
      style({ transform: 'rotate(0deg)',  offset: 0 }),
      style({ transform: 'rotate(-8deg)', offset: .25 }),
      style({ transform: 'rotate(8deg)',  offset: .5 }),
      style({ transform: 'rotate(-4deg)', offset: .75 }),
      style({ transform: 'rotate(0deg)',  offset: 1 }),
    ])),
  ]),
])
```

- `offset` is between 0 and 1. If you omit all offsets, Angular spreads them evenly.
- A pure CSS `@keyframes` rule with `animate.enter` achieves the same with fewer moving parts.
- Keyframe animation runs the whole `animate()` duration across the frames.

---

## 9. Enter and Leave Aliases and Dynamic Values

### `:enter` and `:leave`

```ts
trigger('listItem', [
  transition(':enter', [
    style({ opacity: 0, height: 0 }),
    animate('250ms ease-out', style({ opacity: 1, height: '*' })),
  ]),
  transition(':leave', [
    animate('200ms ease-in', style({ opacity: 0, height: 0 })),
  ]),
])
```

```html
@for (t of todos(); track t.id) {
  <li @listItem>{{ t.text }}</li>
}
```

`:enter` is an alias for `void => *`, `:leave` for `* => void`. The `@for` block must have a good `track` expression, otherwise Angular destroys and recreates elements and replays animations unexpectedly.

### Parameters

```ts
trigger('slide', [
  transition(':enter', [
    style({ transform: 'translateX({{ from }})' }),
    animate('{{ time }} ease-out', style({ transform: 'none' })),
  ], { params: { from: '-100%', time: '300ms' } }),   // defaults
])
```

```html
<div [@slide]="{ value: ':enter', params: { from: '100%', time: '500ms' } }"></div>
```

### Disable on an element: `@.disabled`

```html
<div [@.disabled]="reduceMotion()">
  <child-with-animations />
</div>
```

---

## 10. Group, Sequence, Query and Stagger

### `sequence()` and `group()`

```ts
import { sequence, group } from '@angular/animations';

transition(':enter', [
  style({ opacity: 0, height: 0 }),
  sequence([                                   // one after the other (default for arrays)
    animate('150ms', style({ height: '*' })),
    animate('150ms', style({ opacity: 1 })),
  ]),
])

transition(':leave', [
  group([                                      // in parallel
    animate('200ms ease-in', style({ opacity: 0 })),
    animate('300ms ease-in', style({ transform: 'translateX(40px)' })),
  ]),
])
```

An array inside `transition` is already sequential. `group` runs its members at the same time and finishes when the longest finishes.

### `query()` and `stagger()`

`query()` finds inner elements (by selector, `:enter`, `:leave`, `@trigger`, `@*`, `:self`) inside the animated element, and `stagger()` offsets the start of each:

```ts
trigger('listAnimation', [
  transition('* <=> *', [
    query(':enter', [
      style({ opacity: 0, transform: 'translateY(-15px)' }),
      stagger('60ms', animate('300ms ease-out', style({ opacity: 1, transform: 'none' }))),
    ], { optional: true }),
    query(':leave', [
      stagger('30ms', animate('150ms', style({ opacity: 0 }))),
    ], { optional: true }),
  ]),
])
```

```html
<ul [@listAnimation]="items().length">
  @for (i of items(); track i.id) { <li>{{ i.name }}</li> }
</ul>
```

Binding the trigger to the length makes the transition fire whenever the list size changes. Key points:

- `{ optional: true }` avoids an error if the query finds nothing (very common).
- `limit` option: `{ limit: 5 }` limits matched elements, negative limit counts from the end.
- A negative stagger time (`'-50ms'`) reverses the order.
- `query` only finds elements **in the same component's template** (and descendants rendered inside it). For children in other components use `animateChild()`.

---

## 11. Route Animations and animateChild

Route animations animate the old and new routed components at the same time inside a `<router-outlet>`. This is the part where `@angular/animations` was strongest.

```ts
// route-animations.ts
import { trigger, transition, style, query, group, animate, animateChild } from '@angular/animations';

export const routeAnimations = trigger('routeAnimations', [
  transition('* <=> *', [
    style({ position: 'relative' }),
    query(':enter, :leave', [
      style({ position: 'absolute', top: 0, left: 0, width: '100%' }),
    ], { optional: true }),
    query(':enter', [style({ opacity: 0, transform: 'translateX(30px)' })], { optional: true }),
    query(':leave', animateChild(), { optional: true }),
    group([
      query(':leave', [animate('250ms ease-in', style({ opacity: 0, transform: 'translateX(-30px)' }))], { optional: true }),
      query(':enter', [animate('300ms 100ms ease-out', style({ opacity: 1, transform: 'none' }))], { optional: true }),
    ]),
    query(':enter', animateChild(), { optional: true }),
  ]),
]);
```

```ts
// app.routes.ts
export const routes: Routes = [
  { path: 'home',  component: HomeComponent,  data: { animation: 'Home' } },
  { path: 'about', component: AboutComponent, data: { animation: 'About' } },
];
```

```ts
// app.component.ts
@Component({
  selector: 'app-root',
  imports: [RouterOutlet],
  animations: [routeAnimations],
  template: `
    <main [@routeAnimations]="getRouteAnimationData(outlet)">
      <router-outlet #outlet="outlet" />
    </main>
  `,
})
export class AppComponent {
  getRouteAnimationData(outlet: RouterOutlet) {
    return outlet?.activatedRouteData?.['animation'];
  }
}
```

The trigger value must **change** between routes for the transition to run, which is why each route supplies distinct `data.animation`. Specific transitions such as `'Home => About'` can be given for directional slides.

### `animateChild()`

A parent trigger blocks animations of child triggers while it runs. `animateChild()` explicitly runs the child's own animations at a chosen moment in the parent's sequence (as in the route example above). Without it, child animations inside a parent that is animating are skipped.

```ts
transition(':enter', [
  style({ opacity: 0 }),
  animate('200ms', style({ opacity: 1 })),
  query('@childTrigger', animateChild(), { optional: true }),
])
```

Gotchas:

1. Both old and new views exist at once, so they need absolute positioning or a grid overlay to avoid stacking vertically.
2. Lazy-loaded and nested routes need the data to change at the level of the outlet that you bind the trigger to.
3. Modern alternative: the router View Transitions integration (section 15) animates between pages with CSS and far less code.

---

## 12. Reusable Animations

```ts
import { animation, style, animate, useAnimation, transition, trigger } from '@angular/animations';

export const fadeSlide = animation([
  style({ opacity: 0, transform: 'translateY({{ distance }})' }),
  animate('{{ time }} ease-out', style({ opacity: 1, transform: 'none' })),
], { params: { distance: '12px', time: '250ms' } });

// used in any component
trigger('card', [
  transition(':enter', [useAnimation(fadeSlide, { params: { distance: '24px' } })]),
  transition(':leave', [useAnimation(fadeSlide, { params: { time: '120ms' } })]),
])
```

- `animation()` defines a reusable animation with default parameters.
- `useAnimation()` invokes it and may override the parameters.
- You can also simply export a `trigger(...)` constant and list it in multiple components' `animations` arrays; many projects keep an `animations.ts` with exported triggers.

---

## 13. Animation Callbacks and Programmatic Control

### Template callbacks

```html
<div [@openClose]="state()" (@openClose.start)="onStart($event)" (@openClose.done)="onDone($event)">
```

```ts
import { AnimationEvent } from '@angular/animations';

onDone(e: AnimationEvent) {
  console.log(e.fromState, e.toState, e.totalTime, e.phaseName, e.triggerName, e.element);
  if (e.toState === 'void') { /* element removed */ }
}
```

Use `.done` to run logic after an animation (for example remove a flag or focus an element).

### Programmatic: AnimationBuilder

```ts
import { AnimationBuilder, style, animate } from '@angular/animations';

private builder = inject(AnimationBuilder);

play(el: HTMLElement) {
  const factory = this.builder.build([
    style({ opacity: 0 }),
    animate('500ms', style({ opacity: 1 })),
  ]);
  const player = factory.create(el);
  player.onDone(() => player.destroy());
  player.play();
}
```

Players have `play`, `pause`, `reset`, `finish`, `restart`, `destroy`, `onDone`, `setPosition`. Remember to `destroy()` to avoid leaks.

### Alternative with no extra package

The Web Animations API (`element.animate(...)`) offers the same imperative control with the native API, which is why the new `(animate.enter)` callback hands you the element.

---

## 14. Disabling Animations

### With the old package

```ts
// Whole application
provideAnimationsAsync('noop');           // or provideNoopAnimations()
```

```html
<!-- A subtree -->
<section [@.disabled]="true">...</section>
```

```ts
// Host binding disabling every animation in a component
@Component({ host: { '[@.disabled]': 'true' }, ... })
```

`@.disabled` disables animations on the element and its children, **including child component** animations, but not those of components projected and rendered elsewhere (check with a test).

### With animate.enter / animate.leave

There is an injection token to turn them off for the application:

```ts
import { ANIMATIONS_DISABLED } from '@angular/core';
providers: [{ provide: ANIMATIONS_DISABLED, useValue: true }]
```

I verified `ANIMATIONS_DISABLED` is exported from `@angular/core` and documented as enabling/disabling all enter and leave animations. Its availability in your exact version should be checked. In tests, you can also provide it or use CSS that removes animation (`*{animation:none !important;transition:none !important}`).

### Respect the user's preference

See section 16: tie disabling to `prefers-reduced-motion`.

---

## 15. View Transitions with the Router

The browser's **View Transitions API** snapshots the old DOM state, applies an update, and cross-fades (or custom animates) between the two. Angular Router can wrap each navigation in a view transition.

```ts
// app.config.ts
import { provideRouter, withViewTransitions } from '@angular/router';

export const appConfig: ApplicationConfig = {
  providers: [provideRouter(routes, withViewTransitions())],
};
```

That alone gives a default cross-fade between routes in browsers that support it (Chromium, Safari; Firefox support for same-document transitions arrived later, so check current support). Browsers without support navigate normally with no animation.

### Customising with CSS

```css
/* styles.css (global, not component-scoped) */
::view-transition-old(root) { animation: 200ms ease-in fade-out; }
::view-transition-new(root) { animation: 300ms ease-out fade-in; }

/* Shared element transition: give elements a name */
.hero-image { view-transition-name: hero; }
::view-transition-group(hero) { animation-duration: 400ms; }
```

View transition pseudo-elements live on the document, so the styles must be **global** or in a component with `ViewEncapsulation.None`.

### Options

```ts
withViewTransitions({
  skipInitialTransition: true,                 // skip on first page load
  onViewTransitionCreated: ({ transition, from, to }) => {
    // e.g. skip transition for certain routes
    if (to.routeConfig?.path === 'login') transition.skipTransition();
    // or add direction classes to the document element
    document.documentElement.dataset['dir'] = to.url.length > from.url.length ? 'forward' : 'back';
  },
})
```

Uniqueness: each `view-transition-name` must be unique at the moment of capture. For list items use an inline style (`[style.view-transition-name]="'card-' + item.id"`) and only for the item that is navigating, otherwise duplicate names cancel the transition.

You can also call `document.startViewTransition()` yourself around a state update (check for support with `'startViewTransition' in document`).

### Compared with route animations

| | `@angular/animations` route trigger | View Transitions |
|---|---|---|
| Code | Large TS trigger plus data | One router feature plus CSS |
| Control | Full, per-element orchestration | CSS pseudo-elements |
| Support | Everywhere Angular runs | Browsers with the API; graceful fallback |
| Direction awareness | Via state names | Via `onViewTransitionCreated` and CSS |

---

## 16. Reduced Motion and Accessibility

Some users get dizzy or nauseated from motion (vestibular disorders). Operating systems expose a setting, surfaced in CSS as `prefers-reduced-motion`.

### CSS

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: .01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: .01ms !important;
    scroll-behavior: auto !important;
  }
}
```

Or the inverse, opting in: wrap animations in `@media (prefers-reduced-motion: no-preference) { ... }`.

### With `@angular/animations` (which does not honour the media query by itself)

```ts
@Injectable({ providedIn: 'root' })
export class MotionService {
  readonly reduced = signal(matchMedia('(prefers-reduced-motion: reduce)').matches);
  constructor() {
    const mq = matchMedia('(prefers-reduced-motion: reduce)');
    mq.addEventListener('change', e => this.reduced.set(e.matches));
  }
}
```

```html
<div [@.disabled]="motion.reduced()">...</div>
```

### Guidelines

- Do not rely on motion alone to convey information.
- Avoid flashing more than three times per second.
- Provide a way to pause long-running or looping animations (WCAG 2.2.2).
- Replace large parallax and slide effects with fades when reduced motion is requested, instead of removing feedback entirely.
- View Transitions: wrap custom animations in the same media query.

---

## 17. Performance

1. **Animate `transform` and `opacity`**. They can be composited on the GPU and do not trigger layout. Animating `width`, `height`, `top`, `left`, `margin` triggers layout on each frame.
2. `will-change: transform` hints, applied only during the animation, not permanently.
3. Keep animated lists small or virtualised; `query` plus `stagger` on hundreds of elements is expensive.
4. Do not run animations inside tight change-detection loops. Animation callbacks (`.done`) trigger change detection; keep handlers light.
5. `provideAnimationsAsync()` keeps the engine out of the initial bundle (legacy package). CSS-based `animate.enter/leave` adds no animation engine at all.
6. Test on a low-end device and with the browser Performance panel (look for long frames and layout thrash).
7. Avoid animating box-shadow and filter blur on large areas.
8. Zoneless apps: animation event callbacks still work; with the new CSS approach Angular tracks the transition/animation end events itself.

---

## 18. Testing Animations

### With @angular/animations

Animations make tests slow and flaky because they use real timers. In tests, replace the engine with the no-op:

```ts
import { provideNoopAnimations } from '@angular/platform-browser/animations';

await TestBed.configureTestingModule({
  imports: [DrawerComponent],
  providers: [provideNoopAnimations()],     // NoopAnimationsModule in NgModule-based tests
}).compileComponents();
```

With no-op animations the state changes still happen (`:enter`/`:leave` and `.done` callbacks fire), but instantly. Without any animations provider, a component with `animations` will throw NG05105.

To test the real thing you can use `BrowserAnimationsModule` / `provideAnimations()` and `fakeAsync` with `tick(duration)`, but this is rarely worth it.

### With animate.enter / animate.leave

Because the animation is CSS-driven, unit tests in a real browser (Karma or Vitest browser mode) will see real classes. In jsdom-style environments CSS animations do not run, so elements are removed immediately. Useful tests assert that the **class was applied**:

```ts
it('adds the leave class', async () => {
  component.visible.set(false);
  fixture.detectChanges();
  expect(fixture.nativeElement.querySelector('.panel').classList).toContain('fade-out');
});
```

For callback form, test that your handler calls `animationComplete`. If a test needs everything instant, provide `ANIMATIONS_DISABLED` as `true` (verify availability in your version).

### End-to-end

Playwright and Cypress wait for elements to be actionable (stable), which implicitly waits for animations; to speed up add `reducedMotion: 'reduce'` in Playwright's context options so `prefers-reduced-motion` CSS kills animations.

### Common mistakes

1. Using `NoopAnimationsModule` together with the real module (conflict). Use one.
2. Asserting on style values mid-animation.
3. Forgetting `fixture.detectChanges()` before checking the leave class.

---

## Quick Cheat Sheet

```text
MODERN (Angular 20.2+): animate.enter / animate.leave
  <div animate.enter="fade-in" animate.leave="fade-out">
  [animate.enter]="expr"           classes via string or array
  (animate.leave)="fn($event)"     $event: AnimationCallbackEvent { target, animationComplete() }
  MUST call animationComplete() in callback form
  MAX_ANIMATION_TIMEOUT token      cap on waiting for leave
  ANIMATIONS_DISABLED token        turn off enter/leave animations

LEGACY (@angular/animations, deprecated since 20.2 but shipped)
  provideAnimationsAsync() / provideAnimations() / provideNoopAnimations()
  trigger('name', [state(), transition('a => b', [style(), animate('300ms ease')])])
  Template: [@name]="state"   @name   (@name.start) (@name.done)
  :enter = void => *      :leave = * => void      '*' wildcard
  keyframes([style({offset}), ...])   group([])   sequence([])
  query(sel, [...], {optional:true})  stagger('50ms', ...)  animateChild()
  animation([...], {params}) + useAnimation(anim, {params})
  [@.disabled]="true"     AnimationBuilder for imperative control

ROUTER VIEW TRANSITIONS
  provideRouter(routes, withViewTransitions({ onViewTransitionCreated, skipInitialTransition }))
  Global CSS: ::view-transition-old(root) / new(root); view-transition-name (unique!)

ACCESSIBILITY / PERF
  @media (prefers-reduced-motion: reduce) { ... }
  Animate transform + opacity only

TESTING
  provideNoopAnimations() for legacy triggers; assert classes for CSS approach
```

---

## Practice Questions

**1. What is the status of `@angular/animations` and what replaces it for enter and leave animations?**

<details><summary>Answer</summary>

It is documented as deprecated since Angular 20.2 but is still shipped and works (it is present in 22.x). The replacement for enter/leave is the template syntax `animate.enter` and `animate.leave`, which apply CSS classes (or run callbacks) and delay element removal until the animation ends. Plain CSS handles state-based animations through class bindings.
</details>

**2. Why does a plain CSS transition not fade an element out when `@if` becomes false, and how does `animate.leave` fix this?**

<details><summary>Answer</summary>

Angular removes the DOM node immediately when the condition turns false, so there is no element left to animate. `animate.leave="fade-out"` makes Angular add the class and keep the node until the CSS animation or transition finishes (bounded by `MAX_ANIMATION_TIMEOUT`), then remove it.
</details>

**3. In the callback form `(animate.leave)="onLeave($event)"`, what must your handler do?**

<details><summary>Answer</summary>

It receives an `AnimationCallbackEvent` with `target` and `animationComplete`. It runs its own animation on `target` (for example Web Animations API or a library) and must call `animationComplete()` when finished. If it does not, Angular waits until the maximum animation timeout before removing the element.
</details>

**4. Explain `state()`, `transition()` and the wildcard in a legacy trigger.**

<details><summary>Answer</summary>

`state(name, style)` defines the styles that apply while the element is in that state. `transition('a => b', steps)` defines the animation between two states. `*` matches any state, and as a style value means the computed value (e.g. `height: '*'`). `void` is the state of an element not in the DOM, so `:enter` is `void => *` and `:leave` is `* => void`.
</details>

**5. What are `query()` and `stagger()` used for, and why is `{ optional: true }` common?**

<details><summary>Answer</summary>

`query()` selects inner elements (by selector, `:enter`, `:leave`, child triggers) to animate within a transition, and `stagger()` offsets each matched element's start time to create a cascade. Without `optional: true`, a query that matches nothing throws an error, which happens often with empty lists or conditional elements.
</details>

**6. What problem does `animateChild()` solve?**

<details><summary>Answer</summary>

While a parent trigger animates, child triggers are blocked. `animateChild()` explicitly runs the child's animations at a chosen point of the parent's timeline, typically via `query('@child', animateChild())`. It is essential for route animations where the routed components contain their own triggers.
</details>

**7. How do you animate route changes with `@angular/animations`, and why must the trigger value change?**

<details><summary>Answer</summary>

Bind a trigger on a wrapper to a value derived from the outlet (`outlet.activatedRouteData['animation']`), define `transition('* <=> *', ...)` that queries `:enter` and `:leave` with absolute positioning. Transitions only fire when the bound value changes, so each route needs a distinct `data.animation` value.
</details>

**8. How do you enable router view transitions and what must be true of the CSS?**

<details><summary>Answer</summary>

Add `withViewTransitions()` to `provideRouter`. The browser must support the View Transitions API (unsupported browsers just navigate without animation). Customisation uses `::view-transition-old/new/group(...)` pseudo-elements and `view-transition-name`, which must be defined in global styles (or with `ViewEncapsulation.None`) and each name must be unique at capture time.
</details>

**9. How should an app respect `prefers-reduced-motion`?**

<details><summary>Answer</summary>

For CSS, use a `@media (prefers-reduced-motion: reduce)` block to shorten or remove animations and transitions. For legacy Angular triggers, read the media query (with `matchMedia`) into a signal and bind `[@.disabled]` or provide the no-op animations. Do not remove feedback entirely; replace large movement with subtle fades, avoid flashing, and offer pause controls for looping animations.
</details>

**10. How do you test components that use triggers from `@angular/animations`, and what error appears if you forget a provider?**

<details><summary>Answer</summary>

Provide `provideNoopAnimations()` (or import `NoopAnimationsModule`) in the TestBed so state changes and callbacks run instantly without timing issues. Without an animations provider the component throws NG05105, "Unexpected synthetic property @name found", asking for `BrowserAnimationsModule` or `NoopAnimationsModule`. For `animate.enter/leave`, assert on applied classes and callback behaviour.
</details>
