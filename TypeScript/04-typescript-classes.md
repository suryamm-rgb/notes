# TypeScript Classes
### Concepts explained step by step, from the basics to advanced

---

## Table of Contents
1. [Basic Class](#1-basic-class)
2. [Access Modifiers](#2-access-modifiers)
3. [Parameter Properties](#3-parameter-properties)
4. [readonly, static and Getters/Setters](#4-readonly-static-and-getterssetters)
5. [Inheritance](#5-inheritance)
6. [Abstract Classes](#6-abstract-classes)
7. [Implementing Interfaces](#7-implementing-interfaces)
8. [Private Fields: private vs #](#8-private-fields-private-vs-)
9. [Mixins and `this` Types](#9-mixins-and-this-types)
10. [Quick Cheat Sheet](#quick-cheat-sheet)
11. [Practice Questions](#practice-questions)

---

## 1. Basic Class

Fields must be declared with types and initialized (under `strictPropertyInitialization`).

```typescript
class User {
  name: string;
  age: number;

  constructor(name: string, age: number) {
    this.name = name;
    this.age = age;
  }

  greet(): string {
    return `Hi, I'm ${this.name}`;
  }
}

const u = new User("Ana", 30);
```

---

## 2. Access Modifiers

| Modifier | Accessible from |
| --- | --- |
| `public` (default) | Anywhere |
| `protected` | The class and its subclasses |
| `private` | The class only |

```typescript
class Account {
  public owner: string;
  protected balance = 0;
  private pin = "1234";

  constructor(owner: string) { this.owner = owner; }
}

const a = new Account("Ana");
a.balance;   // Error: protected
a.pin;       // Error: private
```

---

## 3. Parameter Properties

A shortcut: adding a modifier to a constructor parameter declares and assigns the field.

```typescript
class User {
  constructor(
    public name: string,
    private readonly id: number,
  ) {}
}
```

Same as declaring the fields and assigning them manually.

---

## 4. readonly, static and Getters/Setters

```typescript
class Counter {
  static instances = 0;
  readonly createdAt = Date.now();
  private _count = 0;

  constructor() { Counter.instances++; }

  get count() { return this._count; }
  set count(v: number) {
    if (v < 0) throw new Error("negative");
    this._count = v;
  }

  static reset() { Counter.instances = 0; }
}
```

---

## 5. Inheritance

```typescript
class Animal {
  constructor(public name: string) {}
  move(): string { return `${this.name} moves`; }
}

class Dog extends Animal {
  constructor(name: string, public breed: string) {
    super(name);                       // must call super first
  }
  override move(): string {            // 'override' catches typos
    return super.move() + " by running";
  }
}
```

Turn on `noImplicitOverride` to require the `override` keyword.

---

## 6. Abstract Classes

Cannot be instantiated; define a contract plus shared code.

```typescript
abstract class Shape {
  abstract area(): number;
  describe() { return `Area: ${this.area()}`; }
}

class Circle extends Shape {
  constructor(private r: number) { super(); }
  area() { return Math.PI * this.r ** 2; }
}

new Shape();   // Error: abstract
```

---

## 7. Implementing Interfaces

```typescript
interface Logger {
  log(msg: string): void;
}

class ConsoleLogger implements Logger {
  log(msg: string) { console.log(msg); }
}
```

`implements` only **checks** the shape; it does not copy anything. A class can implement several interfaces.

TypeScript uses **structural typing**: any object with the right shape fits, even without `implements`.

---

## 8. Private Fields: private vs #

```typescript
class A {
  private x = 1;   // TS-only: erased at runtime, still accessible in JS
  #y = 2;          // JavaScript native private: truly private at runtime
}
```

Use `#` when you need runtime privacy; `private` is a compile-time check only.

---

## 9. Mixins and `this` Types

Return `this` for fluent APIs that work with subclasses:

```typescript
class QueryBuilder {
  protected parts: string[] = [];
  where(c: string): this { this.parts.push(c); return this; }
}
class UserQuery extends QueryBuilder {
  active(): this { return this.where("active = 1"); }
}
new UserQuery().where("a").active();   // chain preserved
```

---

## Quick Cheat Sheet

| Feature | Syntax |
| --- | --- |
| Parameter property | `constructor(public x: number)` |
| Read-only | `readonly id: string` |
| Static | `static count = 0` |
| Abstract | `abstract class A { abstract f(): void }` |
| Implements | `class A implements I` |
| Extends | `class B extends A` |
| Override | `override method()` |
| True private | `#field` |

---

## Practice Questions

**1. What is the default access modifier?**
<details><summary>Answer</summary>`public`.</details>

**2. Difference between `private` and `protected`?**
<details><summary>Answer</summary>`protected` is also accessible in subclasses; `private` is only inside the declaring class.</details>

**3. What is a parameter property?**
<details><summary>Answer</summary>A constructor parameter with a modifier that automatically becomes a class field.</details>

**4. Can you instantiate an abstract class?**
<details><summary>Answer</summary>No. You must subclass it and implement its abstract members.</details>

**5. Does `implements` inherit code?**
<details><summary>Answer</summary>No. It only verifies the class matches the interface.</details>

**6. `private` vs `#private`?**
<details><summary>Answer</summary>`private` is erased at runtime; `#` is enforced by JavaScript itself.</details>

**7. Why use the `override` keyword?**
<details><summary>Answer</summary>The compiler errors if the method does not actually exist in the base class (typo protection).</details>

**8. When must `super()` be called?**
<details><summary>Answer</summary>In a derived constructor, before accessing `this`.</details>

**9. What does `strictPropertyInitialization` enforce?**
<details><summary>Answer</summary>Every non-optional field must be assigned in the constructor or have an initializer.</details>

**10. What is structural typing?**
<details><summary>Answer</summary>Types are compatible if their shapes match, regardless of declared names or relationships.</details>
