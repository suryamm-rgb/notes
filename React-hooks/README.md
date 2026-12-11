# React Learning Roadmap

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [How to Use This Folder](#1-how-to-use-this-folder)
2. [Reference Notes](#2-reference-notes)
3. [Learning Stages](#3-learning-stages)
4. [Suggested Study Order](#4-suggested-study-order)
5. [Practice Projects](#5-practice-projects)

---

## 1. How to Use This Folder

Each note covers one concept and follows the same structure: a table of contents, numbered sections that move from the basic idea to the finer details, a quick cheat sheet and ten practice questions with answers. Read the notes in order the first time; later use the cheat sheets for revision.

---

## 2. Reference Notes

| File | Description |
|---|---|
| [react-hooks-notes.md](react-hooks-notes.md) | Overview of all React hooks with examples in one place |
| [react-rules-of-hooks.md](react-rules-of-hooks.md) | The two rules of hooks and the mistakes that break them |

---

## 3. Learning Stages

### Stage 1: Foundations

| File | Description |
|---|---|
| [00-react-introduction-and-setup.md](00-react-introduction-and-setup.md) | What React is, how it works, and how to set up a project |
| [01-react-jsx.md](01-react-jsx.md) | JSX syntax, expressions, attributes and how JSX compiles |
| [02-react-components-and-props.md](02-react-components-and-props.md) | Building components and passing data with props |
| [03-react-conditional-rendering-and-lists.md](03-react-conditional-rendering-and-lists.md) | Showing UI conditionally and rendering lists with keys |
| [04-react-events.md](04-react-events.md) | Handling user events and the synthetic event system |

### Stage 2: Core Hooks

| File | Description |
|---|---|
| [05-react-usestate.md](05-react-usestate.md) | Local component state, updates and immutability |
| [06-react-forms.md](06-react-forms.md) | Controlled and uncontrolled inputs, validation and submission |
| [07-react-useeffect.md](07-react-useeffect.md) | Side effects, dependency arrays and cleanup |
| [08-react-useref.md](08-react-useref.md) | DOM access and mutable values that do not trigger renders |
| [09-react-usecontext.md](09-react-usecontext.md) | Sharing data across the tree without prop drilling |
| [10-react-usereducer.md](10-react-usereducer.md) | Managing complex state with reducers and actions |

### Stage 3: Performance and Advanced Hooks

| File | Description |
|---|---|
| [11-react-usememo.md](11-react-usememo.md) | Memoizing expensive calculations |
| [12-react-usecallback-and-memo.md](12-react-usecallback-and-memo.md) | Stable function references and `React.memo` |
| [13-react-usetransition-and-usedeferredvalue.md](13-react-usetransition-and-usedeferredvalue.md) | Keeping the UI responsive during heavy updates |
| [14-react-uselayouteffect-useid-and-other-hooks.md](14-react-uselayouteffect-useid-and-other-hooks.md) | Layout effects, unique ids and the remaining built-in hooks |
| [15-react-custom-hooks.md](15-react-custom-hooks.md) | Extracting and reusing stateful logic |
| [16-react-19-hooks-use-useactionstate-useoptimistic.md](16-react-19-hooks-use-useactionstate-useoptimistic.md) | New React 19 hooks for async data, actions and optimistic UI |

### Stage 4: Application Structure

| File | Description |
|---|---|
| [17-react-suspense-and-lazy-loading.md](17-react-suspense-and-lazy-loading.md) | Loading states, code splitting and `React.lazy` |
| [18-react-error-boundaries.md](18-react-error-boundaries.md) | Catching render errors and showing fallback UI |
| [19-react-portals-and-composition-patterns.md](19-react-portals-and-composition-patterns.md) | Portals, compound components and render props |
| [20-react-router.md](20-react-router.md) | Client-side routing, nested routes and navigation |

### Stage 5: Data and State Libraries

| File | Description |
|---|---|
| [21-react-data-fetching-and-tanstack-query.md](21-react-data-fetching-and-tanstack-query.md) | Fetching, caching and mutating server data |
| [22-react-redux-toolkit.md](22-react-redux-toolkit.md) | Predictable global state with slices and RTK Query |
| [23-react-zustand-and-state-management.md](23-react-zustand-and-state-management.md) | Lightweight stores and choosing a state approach |

### Stage 6: Quality and Styling

| File | Description |
|---|---|
| [24-react-styling.md](24-react-styling.md) | CSS Modules, Tailwind, CSS-in-JS and styling strategies |
| [25-react-testing.md](25-react-testing.md) | Unit, component and integration testing with Testing Library |
| [26-react-typescript.md](26-react-typescript.md) | Typing props, state, events, refs, hooks, context and generics |

### Stage 7: Frameworks and Production

| File | Description |
|---|---|
| [27-react-nextjs-ssr-and-server-components.md](27-react-nextjs-ssr-and-server-components.md) | SSR, SSG, ISR, Next.js App Router, Server Components and Server Actions |
| [28-react-project-architecture-and-best-practices.md](28-react-project-architecture-and-best-practices.md) | Folder structure, error handling, accessibility, performance and review checklists |

---

## 4. Suggested Study Order

1. Complete Stage 1, then build a small static component page.
2. Work through Stage 2 and build a form-driven app (todo list, notes).
3. Read `react-rules-of-hooks.md` before moving on; it prevents the most common hook bugs.
4. Learn Stage 3 when you have an app that feels slow or has repeated logic; do not optimise before you measure.
5. Stage 4 turns a single page into a multi-page, resilient application.
6. Stage 5: pick TanStack Query for server data first; add Redux Toolkit or Zustand only if client state needs it.
7. Stage 6 can be introduced early (TypeScript and tests help while learning), but is listed here as a focused deep dive.
8. Stage 7 ties everything into a production setup.

Use `react-hooks-notes.md` as a quick lookup at any stage.

---

## 5. Practice Projects

| After stage | Project idea |
|---|---|
| 1 | Profile card page with reusable components and a list of items |
| 2 | Todo app with filters, a controlled form and persisted state |
| 3 | Search-as-you-type with debounce, memoized results and a custom hook |
| 4 | Multi-page notes app with routing, lazy-loaded pages and error boundaries |
| 5 | Movie or recipe browser backed by a public API with caching and optimistic updates |
| 6 | Add TypeScript and tests to an earlier project; restyle with a utility CSS approach |
| 7 | Blog or shop built with Next.js: static product pages, server actions for checkout, deployed to a host |
