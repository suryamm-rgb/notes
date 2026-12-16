# Angular Template-Driven Forms

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Template-Driven Forms Are](#1-what-template-driven-forms-are)
2. [Setup with FormsModule](#2-setup-with-formsmodule)
3. [ngModel: One-Way, Two-Way and No Binding](#3-ngmodel-one-way-two-way-and-no-binding)
4. [ngForm and Template Reference Exports](#4-ngform-and-template-reference-exports)
5. [The name Attribute Requirement](#5-the-name-attribute-requirement)
6. [Built-in Validation Attributes](#6-built-in-validation-attributes)
7. [Control State and CSS Classes](#7-control-state-and-css-classes)
8. [Showing Validation Errors](#8-showing-validation-errors)
9. [Submit Handling](#9-submit-handling)
10. [ngModelGroup for Nested Data](#10-ngmodelgroup-for-nested-data)
11. [Other Input Types: Select, Radio, Checkbox](#11-other-input-types-select-radio-checkbox)
12. [Reset and Programmatic Updates](#12-reset-and-programmatic-updates)
13. [Custom Validator Directives](#13-custom-validator-directives)
14. [Async Validators in Template Forms](#14-async-validators-in-template-forms)
15. [ngModelOptions and Update Strategy](#15-ngmodeloptions-and-update-strategy)
16. [Limitations and When to Choose Template-Driven](#16-limitations-and-when-to-choose-template-driven)
17. [Migrating to Reactive Forms](#17-migrating-to-reactive-forms)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. What Template-Driven Forms Are

Angular has two classic form systems (and, from Angular 21 onward, a third, signal forms, covered in `10-angular-reactive-forms.md`):

| Aspect | Template-driven | Reactive |
|---|---|---|
| Where the form model lives | Created implicitly by directives in the template | Created explicitly in the class |
| Module/imports | `FormsModule` | `ReactiveFormsModule` |
| Main directives | `ngModel`, `ngForm`, `ngModelGroup` | `formGroup`, `formControl`, `formControlName` |
| Data flow | Mostly asynchronous (model is updated after change detection) | Synchronous |
| Validation | HTML attributes + validator directives | Validator functions in the class |
| Best for | Small, simple forms | Complex, dynamic, testable forms |

In a template-driven form, you write HTML and the directives **build the underlying `FormControl` / `FormGroup` objects for you**. You rarely touch those objects directly; instead you get template references to them.

```
Template                                 Directives create at runtime
<form>                           ---->   NgForm  (owns a FormGroup)
  <input name="email" ngModel>   ---->   NgModel (owns a FormControl)
</form>
```

Both systems share the same underlying classes (`AbstractControl`, `FormControl`, `FormGroup`), the same state flags (`valid`, `dirty`, `touched`) and the same CSS classes. What differs is who creates them.

---

## 2. Setup with FormsModule

Components in modern Angular are standalone, so you import `FormsModule` in the component's `imports` array.

```ts
import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-login',
  imports: [FormsModule],
  templateUrl: './login.component.html',
})
export class LoginComponent {
  model = { email: '', password: '' };

  onSubmit() {
    console.log(this.model);
  }
}
```

Legacy note: in NgModule-based apps you add `FormsModule` to the `imports` of the NgModule that declares the component. The directives are identical.

Forgetting the import produces these classic errors:

- `Can't bind to 'ngModel' since it isn't a known property of 'input'`
- `No directive found with exportAs 'ngForm'` (template reference `#f="ngForm"` fails)

Both mean `FormsModule` is missing from that component's imports.

---

## 3. ngModel: One-Way, Two-Way and No Binding

`ngModel` is a directive that creates a `FormControl` for the element and connects it to the value. It has three usage styles.

```html
<!-- 1. No binding: just registers the control with the parent form -->
<input name="city" ngModel />

<!-- 2. One-way: model -> view only -->
<input name="city" [ngModel]="user.city" />

<!-- 3. Two-way ("banana in a box"): model <-> view -->
<input name="city" [(ngModel)]="user.city" />
```

The two-way form is sugar for:

```html
<input name="city" [ngModel]="user.city" (ngModelChange)="user.city = $event" />
```

Which one to use inside a `<form>`:

- Use **style 1** when you only read the final value on submit (via the form's `value`). This is the officially recommended approach for larger forms because the form object owns the data.
- Use **style 3** when you want your own class property to stay in sync on every keystroke.
- Use **style 2** plus `(ngModelChange)` when you need to transform the value (for example, uppercase it) before storing it.

You can also bind to a signal. Since `ngModel` two-way binding works with writable signals, this is valid in modern Angular:

```ts
import { Component, signal } from '@angular/core';
import { FormsModule } from '@angular/forms';

@Component({
  selector: 'app-search',
  imports: [FormsModule],
  template: `
    <input name="q" [(ngModel)]="query" />
    <p>You typed: {{ query() }}</p>
  `,
})
export class SearchComponent {
  query = signal('');
}
```

`[(ngModel)]="query"` on a `WritableSignal` is supported by Angular's two-way binding rules (the binding writes with `query.set(...)`).

---

## 4. ngForm and Template Reference Exports

When you import `FormsModule`, Angular automatically attaches the `NgForm` directive to every `<form>` element that does **not** have a `formGroup` binding. You do not write `ngForm` yourself, but you can **export** it into a template variable.

```html
<form #f="ngForm" (ngSubmit)="onSubmit(f)">
  <input name="email" ngModel required #email="ngModel" />
  <button type="submit" [disabled]="f.invalid">Send</button>
</form>
```

What `#f="ngForm"` means: `ngForm` is the `exportAs` name of the `NgForm` directive. The variable `f` now points to the directive instance, not the DOM element. Without `="ngForm"`, `#f` would just be the `HTMLFormElement`.

The same pattern applies to controls: `#email="ngModel"` gives you the `NgModel` directive, which exposes the same state properties as a `FormControl`.

What you can read from `f` (NgForm):

| Property | Meaning |
|---|---|
| `f.value` | Object of all control values, shaped by `name` and `ngModelGroup` |
| `f.valid` / `f.invalid` | Aggregate validity |
| `f.pending` | An async validator is running |
| `f.dirty` / `f.pristine` | Any control changed by the user |
| `f.touched` / `f.untouched` | Any control blurred |
| `f.submitted` | `true` after a submit event, until reset |
| `f.controls` | Map of child `FormControl`s |
| `f.form` | The underlying `FormGroup` |
| `f.errors` | Errors on the form group itself |

What you can read from `email` (NgModel): `value`, `valid`, `invalid`, `errors`, `touched`, `dirty`, `pending`, `control` (the real `FormControl`).

### Accessing the form from the class with viewChild

```ts
import { Component, viewChild } from '@angular/core';
import { FormsModule, NgForm } from '@angular/forms';

@Component({
  selector: 'app-contact',
  imports: [FormsModule],
  template: `
    <form #f="ngForm" (ngSubmit)="send()">
      <input name="subject" ngModel required />
      <button>Send</button>
    </form>
  `,
})
export class ContactComponent {
  form = viewChild.required<NgForm>('f');

  send() {
    if (this.form().invalid) return;
    console.log(this.form().value);
    this.form().resetForm();
  }
}
```

Gotcha: `viewChild` resolves after the view is created, and template-driven controls register **asynchronously** (in a microtask after the first change detection). Reading `form().controls` in a constructor or `ngOnInit` returns an empty object.

---

## 5. The name Attribute Requirement

Every `ngModel` control **inside a form** must have a `name` attribute (or `[ngModelOptions]="{standalone: true}"`). The name becomes the key in `form.value` and the control's key in `form.controls`.

```html
<form #f="ngForm">
  <input name="email" ngModel />       <!-- f.value = { email: '...' } -->
  <input ngModel />                    <!-- ERROR -->
</form>
```

The error is: `NG01352: If ngModel is used within a form tag, either the name attribute must be set or the form control must be defined as 'standalone' in ngModelOptions.` (the numeric code can differ between versions; the message text is the important part).

Standalone controls are not registered with the parent form, so they do not affect its validity or value:

```html
<form #f="ngForm">
  <input name="title" ngModel />
  <!-- A UI-only toggle that must not become part of the form data -->
  <input type="checkbox" [(ngModel)]="showAdvanced" [ngModelOptions]="{ standalone: true }" />
</form>
```

Outside any `<form>` element, `ngModel` works as a standalone control and needs no `name`.

---

## 6. Built-in Validation Attributes

Template-driven forms use ordinary HTML validation attributes. Angular ships directives that match those attributes (only when the element has `ngModel`, `formControl` or `formControlName`) and turn them into validators.

| Attribute | Validator error key | Notes |
|---|---|---|
| `required` | `required` | Also `[required]="condition"` for dynamic |
| `minlength="3"` | `minlength` | Error object: `{ requiredLength, actualLength }` |
| `maxlength="20"` | `maxlength` | Same shape |
| `pattern="[a-z]+"` | `pattern` | Error: `{ requiredPattern, actualValue }` |
| `email` | `email` | Basic format check, not RFC complete |
| `min="1"` / `max="10"` | `min` / `max` | On `type="number"`; error: `{ min, actual }` |

```html
<form #f="ngForm" (ngSubmit)="save(f)" novalidate>
  <input
    name="username"
    ngModel
    required
    minlength="3"
    maxlength="20"
    pattern="[a-zA-Z0-9_]+"
    #username="ngModel"
  />

  <input name="age" type="number" ngModel min="18" max="120" #age="ngModel" />

  <input name="email" type="email" ngModel required email #email="ngModel" />
</form>
```

Important details:

- `novalidate` on the `<form>` disables the browser's native validation bubbles. Angular adds `novalidate` automatically to forms handled by `NgForm`, but being explicit is harmless. You want Angular's own messages, not the browser's.
- `required` on a checkbox requires it to be checked. Use `requiredTrue` semantic via `required` for checkboxes in template forms.
- `minlength` and `maxlength` are skipped for an empty value; combine with `required` to forbid empty.
- `maxlength` is also enforced natively by the browser, which stops typing. `Validators.maxLength` would never see an over-long value from the keyboard, but pasting programmatically still triggers it.
- The `pattern` attribute is implicitly anchored by Angular (it wraps a string pattern as `^...$`). A `RegExp` object bound via `[pattern]` is used as-is.
- Validators run on every value change, in the order: sync validators first, then async validators only if all sync validators pass.

---

## 7. Control State and CSS Classes

Every control tracks state flags and Angular mirrors them as CSS classes on the element.

| Flag (true when) | CSS class when true | Opposite flag | Opposite class |
|---|---|---|---|
| `touched` (blurred at least once) | `ng-touched` | `untouched` | `ng-untouched` |
| `dirty` (value changed by the user) | `ng-dirty` | `pristine` | `ng-pristine` |
| `valid` | `ng-valid` | `invalid` | `ng-invalid` |
| `pending` (async validation running) | `ng-pending` | | |
| form submitted (on forms only) | `ng-submitted` | | |

```
Typical lifecycle of a required field:

initial        ng-untouched ng-pristine ng-invalid
user focuses, types, blurs
               ng-touched   ng-dirty    ng-valid
```

`dirty` becomes true when the **user** edits the value through the UI. Setting the value from code (`setValue`, or changing the bound model) does not mark it dirty.

Styling invalid-and-touched fields only after interaction is the standard pattern:

```css
input.ng-invalid.ng-touched {
  border: 2px solid crimson;
}

input.ng-valid.ng-touched {
  border: 2px solid seagreen;
}

form.ng-submitted input.ng-invalid {
  background: #fff0f0;
}
```

Gotcha: the classes are applied to the element that carries `ngModel`, and also to the `<form>` (for the aggregate state). A wrapper `<div>` does not get them automatically, so use the template reference (`#email="ngModel"`) in an `@if` or `[class.has-error]` binding when you need to style a wrapper.

Another gotcha: `ng-valid` and `ng-invalid` are applied to the form even while it is `pending`, since they reflect the `status` string, which can be `VALID`, `INVALID`, `PENDING` or `DISABLED`.

---

## 8. Showing Validation Errors

The standard pattern: export the control, then show messages with `@if` when the control is invalid and the user has interacted (`touched` or `dirty`) or the form has been submitted.

```html
<form #f="ngForm" (ngSubmit)="onSubmit(f)">
  <label for="email">Email</label>
  <input
    id="email"
    name="email"
    type="email"
    [(ngModel)]="model.email"
    required
    email
    #email="ngModel"
    [attr.aria-invalid]="email.invalid && (email.touched || f.submitted)"
    aria-describedby="email-errors"
  />

  <div id="email-errors" role="alert">
    @if (email.invalid && (email.touched || f.submitted)) {
      @if (email.errors?.['required']) {
        <p>Email is required.</p>
      }
      @if (email.errors?.['email']) {
        <p>Enter a valid email address.</p>
      }
    }
  </div>

  <button type="submit">Register</button>
</form>
```

Note the index-signature syntax `email.errors?.['required']`. `errors` is typed as `ValidationErrors | null`, which is an index signature type, so with `noPropertyAccessFromIndexSignature` (enabled in strict Angular projects) you must use brackets.

Legacy equivalent with structural directives:

```html
<div *ngIf="email.invalid && (email.dirty || email.touched)">
  <p *ngIf="email.errors?.['required']">Email is required.</p>
</div>
```

`*ngIf` requires importing `NgIf` and is deprecated in favour of `@if` as of the new control flow (v17+; the structural directives are deprecated starting around v20).

Which condition to use:

| Condition | When messages appear |
|---|---|
| `invalid` alone | Immediately on page load (bad UX) |
| `invalid && touched` | After the user leaves the field |
| `invalid && dirty` | After the user types |
| `invalid && (touched \|\| f.submitted)` | After leaving the field or pressing submit (recommended) |

Gotcha: `f.submitted` only becomes true when the `submit` event fires. If you disable the submit button while invalid, the user can never submit and never sees the untouched field errors. Prefer leaving the button enabled and surfacing errors, or call `markAllAsTouched()` (see section 9).

### Parameterized messages

```html
@if (name.errors?.['minlength']; as err) {
  <p>Needs {{ err.requiredLength }} characters, you have {{ err.actualLength }}.</p>
}
```

---

## 9. Submit Handling

`ngSubmit` is the output emitted by `NgForm` when the form's native `submit` event fires. Prefer it over `(submit)` because `NgForm` prevents the default page reload for you (a plain `(submit)` on a form without `ngSubmit` handling would reload the page unless you call `preventDefault`).

```html
<form #f="ngForm" (ngSubmit)="onSubmit(f)" novalidate>
  <input name="title" ngModel required />
  <button type="submit">Save</button>
</form>
```

```ts
import { Component, inject, signal } from '@angular/core';
import { FormsModule, NgForm } from '@angular/forms';
import { HttpClient } from '@angular/common/http';

@Component({
  selector: 'app-post-form',
  imports: [FormsModule],
  templateUrl: './post-form.component.html',
})
export class PostFormComponent {
  private http = inject(HttpClient);
  saving = signal(false);

  onSubmit(form: NgForm) {
    if (form.invalid) {
      // Reveal every error, including untouched controls
      Object.values(form.controls).forEach((c) => c.markAsTouched());
      return;
    }
    if (this.saving()) return; // guard against double submit

    this.saving.set(true);
    this.http.post('/api/posts', form.value).subscribe({
      next: () => {
        this.saving.set(false);
        form.resetForm();
      },
      error: () => this.saving.set(false),
    });
  }
}
```

Notes:

- `form.value` contains only enabled controls. Disabled controls are excluded. Use `form.control.getRawValue()` to include them.
- `form.control` is the underlying `FormGroup`; it has `markAllAsTouched()` which marks every descendant touched in one call and is neater than looping.
- Pressing Enter inside a text input submits the form if there is a submit button (or only one text field). That is native browser behaviour.
- A `<button>` inside a form defaults to `type="submit"`. Give non-submit buttons `type="button"` or they will submit the form (a very common bug, for example an "Add item" button).
- Guard against double submits with a `saving` flag, not only by disabling the button, because Enter can still fire the event.

---

## 10. ngModelGroup for Nested Data

`ngModelGroup` creates a nested `FormGroup`, so `form.value` becomes a nested object and you can validate a subset of fields together.

```html
<form #f="ngForm" (ngSubmit)="onSubmit(f.value)">
  <input name="fullName" ngModel required />

  <div ngModelGroup="address" #address="ngModelGroup">
    <input name="street" ngModel required />
    <input name="city" ngModel required />
    <input name="zip" ngModel pattern="\d{5}" />
  </div>

  @if (address.invalid && address.touched) {
    <p>Please complete the address.</p>
  }

  <button>Save</button>
</form>
```

`f.value` is:

```ts
{
  fullName: 'Ada Lovelace',
  address: { street: '...', city: '...', zip: '12345' }
}
```

The group exposes the same flags as a control (`valid`, `touched`, `errors`), derived from its children. `ngModelGroup` is also the place to attach cross-field validator directives (section 13).

To bind a group to a model object: `[ngModel]` is not used on the group; instead bind each child with `[(ngModel)]="user.address.street"`, or set values with `form.setValue(...)` / `patchValue(...)` (section 12).

---

## 11. Other Input Types: Select, Radio, Checkbox

```html
<form #f="ngForm">
  <!-- select -->
  <select name="country" [(ngModel)]="model.country" required>
    <option value="" disabled>Choose...</option>
    @for (c of countries; track c.code) {
      <option [value]="c.code">{{ c.name }}</option>
    }
  </select>

  <!-- select binding objects instead of strings -->
  <select name="plan" [(ngModel)]="model.plan" [compareWith]="samePlan">
    @for (p of plans; track p.id) {
      <option [ngValue]="p">{{ p.label }}</option>
    }
  </select>

  <!-- radio group: same name, each with a value -->
  <label><input type="radio" name="size" value="s" [(ngModel)]="model.size" /> Small</label>
  <label><input type="radio" name="size" value="l" [(ngModel)]="model.size" /> Large</label>

  <!-- checkbox: boolean -->
  <input type="checkbox" name="terms" [(ngModel)]="model.terms" required />
</form>
```

```ts
samePlan = (a: Plan | null, b: Plan | null) => a?.id === b?.id;
```

Key points:

- `[value]` on `<option>` can only hold strings. Use `[ngValue]` to bind objects or numbers, and `[compareWith]` so the select can match the model object when references differ (for example, after loading from the server).
- Radio buttons are tied together by sharing the same `name`; each needs its own `value`.
- Multiple checkboxes forming an array are awkward in template-driven forms; Reactive `FormArray` is the better fit.
- An empty initial value with `required` on a `select` works only if the placeholder option has `value=""`.

---

## 12. Reset and Programmatic Updates

You change values from code through the `NgForm` instance (the underlying `FormGroup` API):

```ts
form = viewChild.required<NgForm>('f');

load(user: User) {
  // setValue requires EVERY control; throws if a key is missing or extra
  this.form().setValue({ fullName: user.name, address: { street: '', city: '', zip: '' } });

  // patchValue accepts a subset and ignores unknown keys
  this.form().form.patchValue({ fullName: user.name });
}
```

Resetting:

```ts
this.form().reset();                       // values -> null, state -> pristine/untouched
this.form().resetForm();                   // like reset() AND clears the "submitted" flag
this.form().resetForm({ role: 'viewer' }); // reset with initial values
```

Difference: `reset()` on the `NgForm` clears values and control state, but `submitted` stays `true`, so submit-gated error messages can reappear immediately. `resetForm()` resets `submitted` as well. Use `resetForm()` after a successful submit.

Gotcha: if your inputs use `[(ngModel)]` to a class object, `reset()` sets the control values to `null`, and the two-way binding then writes `null` back into your object. Re-assign the object after reset if you need defaults:

```ts
onSaved(f: NgForm) {
  f.resetForm({ name: '', email: '' });  // object keys must match control names
}
```

Gotcha: calling `form.setValue` or reading `form.controls.x` right after the view first renders can fail because controls register on a microtask. Wrap in `Promise.resolve().then(...)`, or run it in `afterNextRender`, or after data arrives asynchronously.

---

## 13. Custom Validator Directives

In template-driven forms there is no place for validator functions in the class, so you wrap them in a directive that provides `NG_VALIDATORS`. The directive attaches to any element that has `ngModel`.

### A single-field validator

```ts
import { Directive, input } from '@angular/core';
import {
  AbstractControl,
  NG_VALIDATORS,
  ValidationErrors,
  Validator,
} from '@angular/forms';

@Directive({
  selector: '[appForbiddenName]',
  providers: [
    { provide: NG_VALIDATORS, useExisting: ForbiddenNameDirective, multi: true },
  ],
})
export class ForbiddenNameDirective implements Validator {
  appForbiddenName = input.required<string>();

  validate(control: AbstractControl): ValidationErrors | null {
    const forbidden = this.appForbiddenName().toLowerCase();
    return forbidden && String(control.value ?? '').toLowerCase() === forbidden
      ? { forbiddenName: { value: control.value } }
      : null;
  }
}
```

Usage:

```html
<input name="user" ngModel appForbiddenName="admin" #user="ngModel" />
@if (user.errors?.['forbiddenName']) { <p>That name is not allowed.</p> }
```

Important: when the directive's input changes (for example `[appForbiddenName]="dynamic"`), the control does **not** re-run validation automatically. Implement `registerOnValidatorChange` and call the callback from an `effect`:

```ts
import { effect } from '@angular/core';

export class ForbiddenNameDirective implements Validator {
  appForbiddenName = input.required<string>();
  private onChange?: () => void;

  constructor() {
    effect(() => {
      this.appForbiddenName();   // track
      this.onChange?.();
    });
  }
  registerOnValidatorChange(fn: () => void) { this.onChange = fn; }
  validate(c: AbstractControl): ValidationErrors | null { /* ... */ return null; }
}
```

### A cross-field validator on a group (or on the form)

A directive attached to the `<form>` (or an `ngModelGroup`) receives the whole group as the `control` argument:

```ts
@Directive({
  selector: '[appPasswordMatch]',
  providers: [{ provide: NG_VALIDATORS, useExisting: PasswordMatchDirective, multi: true }],
})
export class PasswordMatchDirective implements Validator {
  validate(group: AbstractControl): ValidationErrors | null {
    const password = group.get('password')?.value;
    const confirm = group.get('confirm')?.value;
    return password && confirm && password !== confirm ? { passwordMismatch: true } : null;
  }
}
```

```html
<form #f="ngForm" appPasswordMatch>
  <input name="password" type="password" ngModel required />
  <input name="confirm" type="password" ngModel required />
  @if (f.errors?.['passwordMismatch'] && f.controls['confirm']?.touched) {
    <p>Passwords do not match.</p>
  }
</form>
```

The error lands on the **group** (`f.errors`), not on `confirm`. That is why showing it needs a check on the form (or group) rather than the single control. Because it is an error on the form, `f.invalid` is true, so the submit logic still blocks.

### Reusing existing validator functions

You may reuse functions written for reactive forms by calling them inside `validate`. Keeping the real logic in a plain function (`export function forbiddenName(name: string): ValidatorFn`) and wrapping it in a thin directive lets both form styles share it.

---

## 14. Async Validators in Template Forms

Async validators (for checking uniqueness against a server) are provided through `NG_ASYNC_VALIDATORS` and implement `AsyncValidator`. They return `Promise<ValidationErrors | null>` or `Observable<ValidationErrors | null>`.

```ts
import { Directive, inject } from '@angular/core';
import {
  AbstractControl,
  AsyncValidator,
  NG_ASYNC_VALIDATORS,
  ValidationErrors,
} from '@angular/forms';
import { Observable, of, timer } from 'rxjs';
import { catchError, map, switchMap } from 'rxjs/operators';
import { UserApi } from './user-api';

@Directive({
  selector: '[appUniqueUsername]',
  providers: [
    { provide: NG_ASYNC_VALIDATORS, useExisting: UniqueUsernameDirective, multi: true },
  ],
})
export class UniqueUsernameDirective implements AsyncValidator {
  private api = inject(UserApi);

  validate(control: AbstractControl): Observable<ValidationErrors | null> {
    const value = control.value;
    if (!value) return of(null);

    return timer(400).pipe(                       // debounce
      switchMap(() => this.api.exists(value)),    // previous pending request is cancelled
      map((exists) => (exists ? { usernameTaken: true } : null)),
      catchError(() => of(null)),                 // do not block the form on network failure
    );
  }
}
```

```html
<input name="username" ngModel required appUniqueUsername #u="ngModel" />
@if (u.pending) { <small>Checking...</small> }
@if (u.errors?.['usernameTaken']) { <small>Already taken.</small> }
```

How it works and why `timer` + `switchMap` debounces: Angular subscribes to the returned observable on each value change and unsubscribes from the previous one when the value changes again. Unsubscribing from `timer(400)` before it fires means no request is made, which behaves like a debounce with no extra state.

Rules:

- Async validators run **only if every sync validator passes**. A `required` failure skips the server call.
- While running, the control `status` is `PENDING` and `form.pending` is true; `form.valid` is false (and `invalid` is also false). A submit button bound to `[disabled]="f.invalid"` stays enabled during pending, so use `[disabled]="f.invalid || f.pending"`.
- The observable must **complete** (or emit and complete). Angular takes the first emitted value from observables; with a plain `http.get` this is automatic. A never-completing stream leaves the control pending.
- Return `null` for valid. Do not throw; handle errors with `catchError`.

---

## 15. ngModelOptions and Update Strategy

`[ngModelOptions]` configures how a control behaves.

| Option | Meaning |
|---|---|
| `name` | Alternative to the `name` attribute |
| `standalone: true` | Do not register with the parent form |
| `updateOn: 'change' \| 'blur' \| 'submit'` | When the control value and validators update |

```html
<!-- Validate and update only when the user leaves the field -->
<input name="email" ngModel [ngModelOptions]="{ updateOn: 'blur' }" required email />

<!-- Set a default for all controls in the form -->
<form [ngFormOptions]="{ updateOn: 'submit' }" #f="ngForm"> ... </form>
```

`updateOn: 'blur'` reduces noisy validation messages while typing and avoids firing async validators on every keystroke. With `'submit'`, values and validity update only when the form is submitted, so `f.valid` is stale until then.

A related gotcha: with `[(ngModel)]` and `updateOn: 'blur'`, your class property updates on blur too, not on every key.

---

## 16. Limitations and When to Choose Template-Driven

Template-driven forms are convenient but have real constraints:

- **Logic is in the template.** Complex validation, conditional validators and dynamic fields are hard to express.
- **Asynchronous model updates.** Controls register after the first change detection, so reading or setting them early fails or yields `undefined`.
- **Hard to unit test.** You must render the component and wait (`fixture.whenStable()`), because there is no form object you can build in plain TypeScript.
- **No strong typing.** `NgForm.value` is `any`; the controls are untyped. Reactive typed forms (v14+) give typed `value` and controls.
- **Dynamic forms are painful.** Adding/removing controls means `@for` over a model array, with generated `name`s such as `name="item{{ i }}"`. `FormArray` handles this naturally in reactive forms.
- **Cross-field validation needs directives.** More boilerplate than a group validator function.
- **Directive-per-validator** boilerplate for every custom rule.

Choose it when:

| Situation | Prefer |
|---|---|
| Login, search box, newsletter signup, a few fields | Template-driven |
| Prototype or quick admin form | Template-driven |
| Many fields, conditional sections, wizard | Reactive |
| Dynamic lists of controls | Reactive |
| Heavy custom validation, cross-field rules | Reactive |
| Need unit tests without rendering | Reactive |
| New code on Angular 21+ that wants signals-first | Signal forms (see file 10) |

Mixing both styles in one form is not allowed: a `<form>` with `[formGroup]` does not instantiate `NgForm`, and using `ngModel` inside a `formGroup` requires `[ngModelOptions]="{standalone: true}"` (and Angular logs a deprecation warning for combining `formControlName` with `ngModel`).

---

## 17. Migrating to Reactive Forms

Mapping between the two:

| Template-driven | Reactive |
|---|---|
| `<form #f="ngForm">` | `<form [formGroup]="form">` |
| `<input name="email" ngModel>` | `<input formControlName="email">` |
| `ngModelGroup="address"` | `formGroupName="address"` |
| `required`, `minlength="3"` attributes | `Validators.required`, `Validators.minLength(3)` |
| Validator directive with `NG_VALIDATORS` | A `ValidatorFn` in the class |
| `NG_ASYNC_VALIDATORS` directive | `AsyncValidatorFn` |
| `#email="ngModel"` then `email.errors` | `form.controls.email.errors` |
| `f.value` | `form.value` / `form.getRawValue()` |
| `f.resetForm()` | `form.reset()` |
| `[ngModelOptions]="{updateOn: 'blur'}"` | `new FormControl('', { updateOn: 'blur' })` |

Before:

```html
<form #f="ngForm" (ngSubmit)="save(f.value)">
  <input name="email" ngModel required email />
  <input name="name" ngModel required minlength="2" />
  <button [disabled]="f.invalid">Save</button>
</form>
```

After:

```ts
import { Component, inject } from '@angular/core';
import { NonNullableFormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';

@Component({
  selector: 'app-profile',
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form" (ngSubmit)="save()">
      <input formControlName="email" />
      <input formControlName="name" />
      <button [disabled]="form.invalid">Save</button>
    </form>
  `,
})
export class ProfileComponent {
  private fb = inject(NonNullableFormBuilder);

  form = this.fb.group({
    email: ['', [Validators.required, Validators.email]],
    name: ['', [Validators.required, Validators.minLength(2)]],
  });

  save() { console.log(this.form.getRawValue()); }
}
```

Migration steps:

1. Swap `FormsModule` for `ReactiveFormsModule` in `imports`.
2. Build the `FormGroup` in the class from the existing `name` attributes.
3. Replace `ngModel` and `name` with `formControlName`; remove `#x="ngModel"` references and read errors from the group.
4. Convert validator attributes and validator directives into validator functions (the function inside a directive's `validate` can usually be reused as is).
5. Replace `f.resetForm()` with `form.reset()`.
6. Remove `ngModelOptions` and move `updateOn` into the control options.
7. Update tests: build the form in plain TypeScript and assert on `form.value` and `form.errors`.

You can migrate one form at a time; the two systems coexist in an app, just not in the same `<form>` element.

---

## Quick Cheat Sheet

```html
<form #f="ngForm" (ngSubmit)="onSubmit(f)" novalidate>
  <input name="email" type="email" ngModel required email #email="ngModel" />
  @if (email.invalid && (email.touched || f.submitted)) {
    <p>{{ email.errors?.['required'] ? 'Required' : 'Invalid email' }}</p>
  }

  <div ngModelGroup="address" #addr="ngModelGroup">
    <input name="city" ngModel required />
  </div>

  <button type="submit" [disabled]="f.pending">Save</button>
</form>
```

| Need | Use |
|---|---|
| Enable directives | `imports: [FormsModule]` |
| Register a control | `name="x"` + `ngModel` |
| Two-way bind | `[(ngModel)]="prop"` |
| Template variable for form | `#f="ngForm"` |
| Template variable for control | `#c="ngModel"` |
| Nested group | `ngModelGroup="addr"` |
| Control outside form data | `[ngModelOptions]="{standalone: true}"` |
| Validate on blur | `[ngModelOptions]="{updateOn: 'blur'}"` |
| Custom sync validator | Directive providing `NG_VALIDATORS` |
| Custom async validator | Directive providing `NG_ASYNC_VALIDATORS` |
| Reset values + submitted flag | `f.resetForm()` |
| Reveal all errors | `f.control.markAllAsTouched()` |
| Set all / some values | `f.setValue({...})` / `f.form.patchValue({...})` |
| State classes | `ng-valid ng-invalid ng-dirty ng-pristine ng-touched ng-untouched ng-pending ng-submitted` |

Common mistakes: forgetting `name`, forgetting `FormsModule`, `#f` without `="ngForm"`, reading controls before they register, button without `type="button"` submitting the form, `setValue` with missing keys, disabling submit so errors never show.

---

## Practice Questions

**1. What is the difference between `#f` and `#f="ngForm"` on a `<form>` element?**

<details><summary>Answer</summary>

`#f` alone references the DOM `HTMLFormElement`. `#f="ngForm"` references the `NgForm` directive instance through its `exportAs` name, which gives access to `value`, `valid`, `controls`, `submitted`, `resetForm()` and so on.

</details>

**2. Why does this throw an error, and how do you fix it? `<form><input ngModel /></form>`**

<details><summary>Answer</summary>

An `ngModel` control inside a form must be registered under a key. Add a `name` attribute (`name="email"`), or if the control should not be part of the form, add `[ngModelOptions]="{ standalone: true }"`.

</details>

**3. What are the three binding styles of `ngModel`?**

<details><summary>Answer</summary>

`ngModel` alone (register only, read data from the form value), `[ngModel]="x"` (one-way model to view), and `[(ngModel)]="x"` (two-way, equivalent to `[ngModel]` plus `(ngModelChange)="x = $event"`).

</details>

**4. When should error messages appear, and which condition is recommended?**

<details><summary>Answer</summary>

Not on initial load. A good condition is `control.invalid && (control.touched || form.submitted)`, so errors show after the user leaves the field or after a submit attempt. Using only `invalid` shows errors immediately; using only `touched` or `dirty` hides errors for fields the user never visited when they press submit.

</details>

**5. What is the difference between `NgForm.reset()` and `NgForm.resetForm()`?**

<details><summary>Answer</summary>

Both reset values and the pristine/untouched state. `resetForm()` additionally resets the `submitted` flag to false, so submit-gated validation messages disappear. After a successful submit use `resetForm()`.

</details>

**6. How do you write a custom validator for a template-driven form?**

<details><summary>Answer</summary>

Create a directive that implements `Validator` (with a `validate(control)` method returning `ValidationErrors | null`) and provides itself via `{ provide: NG_VALIDATORS, useExisting: MyDirective, multi: true }`. Apply its selector as an attribute on the element with `ngModel`. Use `registerOnValidatorChange` if the directive's inputs can change at runtime.

</details>

**7. A cross-field "passwords must match" rule: where does the error end up and how do you display it?**

<details><summary>Answer</summary>

Put the validator directive on the `<form>` or an `ngModelGroup`. The `control` argument is then the group, so the error is set on the group (`f.errors?.['passwordMismatch']`), not on the confirm field. Display it by checking the form or group errors, typically together with the confirm field's `touched` state.

</details>

**8. Why can an async validator leave the submit button enabled while it is running, and how do you prevent a premature submit?**

<details><summary>Answer</summary>

While an async validator runs, the status is `PENDING`, which is neither `VALID` nor `INVALID`, so `f.invalid` is false. Disable the button with `[disabled]="f.invalid || f.pending"` and check `f.valid` in the submit handler.

</details>

**9. Why does `ngOnInit` often see an empty `form.controls` in template-driven forms?**

<details><summary>Answer</summary>

`NgModel` registers its control with the parent form asynchronously, in a resolved-promise microtask after the first change detection. Read or set controls after that, for example in `afterNextRender`, after `await Promise.resolve()`, or in response to a user event.

</details>

**10. Give three reasons to prefer reactive forms over template-driven forms for a large form.**

<details><summary>Answer</summary>

Typed forms (`FormGroup<{...}>`) with typed values; synchronous, easily unit-testable form model built in plain TypeScript; straightforward dynamic fields with `FormArray`; validators as plain functions with simple cross-field and async validation; explicit control over `updateOn` and `valueChanges` streams.

</details>
