# Python Object-Oriented Programming

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Classes and Objects](#1-why-classes-and-objects)
2. [Defining Classes and __init__](#2-defining-classes-and-__init__)
3. [Instance vs Class Attributes](#3-instance-vs-class-attributes)
4. [Methods: Instance, Class and Static](#4-methods-instance-class-and-static)
5. [Encapsulation and Name Mangling](#5-encapsulation-and-name-mangling)
6. [Properties](#6-properties)
7. [Inheritance, super() and the MRO](#7-inheritance-super-and-the-mro)
8. [Multiple Inheritance and Mixins](#8-multiple-inheritance-and-mixins)
9. [Polymorphism and Duck Typing](#9-polymorphism-and-duck-typing)
10. [Abstract Base Classes](#10-abstract-base-classes)
11. [Dunder (Magic) Methods](#11-dunder-magic-methods)
12. [Dataclasses](#12-dataclasses)
13. [__slots__](#13-__slots__)
14. [Composition vs Inheritance](#14-composition-vs-inheritance)
15. [Enums](#15-enums)
16. [Protocols and Structural Typing](#16-protocols-and-structural-typing)
17. [Design Patterns in Python](#17-design-patterns-in-python)
18. [SOLID in Python](#18-solid-in-python)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. Why Classes and Objects

A **class** is a blueprint that bundles data (attributes) and behavior (methods). An **object** (instance) is one concrete thing built from the blueprint. In Python everything is an object: ints, functions, modules and even classes themselves (a class is an instance of `type`).

Use classes when you have:

- data that travels together with the operations on it (a `User` with `email` and `change_password()`),
- several things of the same shape with their own state (many `Order`s),
- behavior that varies by type but is used through one interface (payment providers),
- resources with a lifecycle (a DB connection with open/close).

Do not use a class for everything. Python also offers plain functions, modules, dicts and dataclasses. A class with one method and no state is just a function in disguise.

In web backends, classes appear as ORM models (SQLAlchemy/Django), Pydantic schemas, service and repository objects, exceptions, settings, and framework base classes (`View`, `APIView`).

---

## 2. Defining Classes and __init__

```python
class User:
    def __init__(self, name: str, email: str):
        self.name = name              # instance attributes
        self.email = email
        self.active = True

    def deactivate(self) -> None:
        self.active = False

    def __repr__(self) -> str:
        return f"User(name={self.name!r}, email={self.email!r})"


u = User("Ann", "ann@example.com")   # calls User.__init__(u, "Ann", "ann@example.com")
u.deactivate()
print(u, u.active)                   # User(name='Ann', email='ann@example.com') False
```

Key ideas:

- `self` is the instance, passed automatically as the first argument. It is a convention (not a keyword) but never rename it.
- Calling the class creates the object: `User(...)` runs `__new__` (allocates) then `__init__` (initializes). You rarely touch `__new__`.
- `__init__` returns `None`. Do not do heavy I/O in it; prefer a factory classmethod (section 4).
- Attributes can be added to an instance at any time (`u.nickname = "A"`), stored in `u.__dict__`. This flexibility is why typos create new attributes silently; type checkers and `__slots__` help.
- `type(u)` is `User`; `isinstance(u, User)` is the correct type test (it respects inheritance); `vars(u)` shows the dict.

### Class body runs once

Statements directly in the class body execute at class creation time, not per instance. Methods are plain functions stored on the class; accessing them through an instance binds `self` (a **bound method**).

```python
User.deactivate(u)      # same as u.deactivate()
```

---

## 3. Instance vs Class Attributes

```python
class A:
    count = 0                 # class attribute: shared by all instances

    def __init__(self, n):
        self.n = n            # instance attribute: one per object
        A.count += 1          # modify the shared one through the class name
```

Lookup order for `obj.attr`: the instance `__dict__`, then the class, then base classes (MRO). Assignment `obj.attr = v` always creates/updates the **instance** attribute. Verified run:

```python
a = A(1); b = A(2)
print(A.count)        # 2
a.count = 99          # creates a NEW instance attribute that shadows the class one
print(A.count, a.count, b.count)   # 2 99 2
```

### The mutable class attribute trap

```python
class Bad:
    tags = []                 # one list shared by every instance!
    def add(self, t): self.tags.append(t)

x, y = Bad(), Bad()
x.add("a")
print(y.tags)                 # ['a']  surprise

class Good:
    def __init__(self):
        self.tags = []        # per-instance list
```

Use class attributes for constants, defaults of immutable values, counters and registries. Use `__init__` for mutable per-instance state.

### Inspecting

```python
vars(a)            # {'n': 1, 'count': 99}
A.__dict__         # class namespace (mappingproxy)
dir(a)             # all attribute names, including inherited
hasattr(a, "n"); getattr(a, "n", None); setattr(a, "n", 5); delattr(a, "n")
```

---

## 4. Methods: Instance, Class and Static

| Kind | First parameter | Decorator | Receives | Typical use |
|---|---|---|---|---|
| Instance method | `self` | none | the instance | operate on one object's state |
| Class method | `cls` | `@classmethod` | the class (or subclass) | alternative constructors, class-level behavior |
| Static method | none | `@staticmethod` | nothing | helper that logically belongs to the class |

```python
from datetime import date

class User:
    count = 0

    def __init__(self, name: str, birth: date):
        self.name, self.birth = name, birth
        User.count += 1

    def age(self, today: date | None = None) -> int:        # instance method
        today = today or date.today()
        return today.year - self.birth.year - ((today.month, today.day) < (self.birth.month, self.birth.day))

    @classmethod
    def from_string(cls, text: str) -> "User":              # alternative constructor
        name, iso = text.split(",")
        return cls(name.strip(), date.fromisoformat(iso.strip()))

    @staticmethod
    def is_valid_name(name: str) -> bool:                   # no self, no cls
        return name.isalpha() and len(name) >= 2


u = User.from_string("Ann, 1990-05-17")
print(u.age(date(2025, 1, 1)), User.is_valid_name("A"))      # 34 False
```

Why `cls` and not the class name inside a classmethod: subclasses inherit it and `cls(...)` builds the subclass.

```python
class Admin(User): ...
type(Admin.from_string("Bo, 2000-01-01"))    # <class 'Admin'>
```

Verified a smaller version: a classmethod `make` returned `A(0)`, a staticmethod returned `4` for `helper(2)`, and the class counter reflected 2 instances.

Use `@staticmethod` sparingly: if it uses neither `self` nor `cls`, a module-level function is often cleaner.

---

## 5. Encapsulation and Name Mangling

Python has no `private` keyword. It relies on conventions plus one mechanism:

| Form | Meaning | Enforced? |
|---|---|---|
| `name` | public | no restrictions |
| `_name` | "internal, do not rely on it" | convention only (also skipped by `from m import *`) |
| `__name` | name mangling: stored as `_ClassName__name` | avoids accidental clashes in subclasses; not security |
| `__name__` | dunder (special methods), reserved by Python | do not invent your own |

```python
class P:
    def __init__(self):
        self.__secret = 1

print(P().__dict__)      # {'_P__secret': 1}
```

Verified. Mangling exists to stop a subclass from accidentally overwriting a base class's internal attribute; anyone can still read `obj._P__secret`. Do not use double underscores for "privacy"; use a single underscore and document intent.

Encapsulation in Python is mostly about **a stable public interface**: expose behavior through methods and properties, keep representation details free to change. Do not write Java-style getters and setters; start with a plain public attribute and convert to a property later if you need logic (the calling code does not change).

---

## 6. Properties

A **property** is a method that looks like an attribute. It lets you add validation, computed values or lazy loading without changing the interface.

```python
class Temp:
    def __init__(self, celsius: float):
        self.celsius = celsius                # goes through the setter

    @property
    def celsius(self) -> float:
        return self._celsius

    @celsius.setter
    def celsius(self, value: float) -> None:
        if value < -273.15:
            raise ValueError("below absolute zero")
        self._celsius = value

    @property
    def fahrenheit(self) -> float:            # read-only computed property
        return self._celsius * 9 / 5 + 32

    @celsius.deleter
    def celsius(self):
        del self._celsius


t = Temp(25)
t.celsius = 30
t.fahrenheit                # 86.0
t.fahrenheit = 100          # AttributeError: no setter (property 'fahrenheit' ... has no setter)
t.celsius = -300            # ValueError: below absolute zero   (verified message)
```

Points:

- The backing store gets a different name (`_celsius`). Using the same name causes infinite recursion.
- Setting the attribute in `__init__` through the property applies validation from the start.
- A property without a setter is read-only.
- Properties are computed on every access. For expensive computation cache the result with `functools.cached_property` (file 10).
- Under the hood, properties are **descriptors**: objects defining `__get__`/`__set__`/`__delete__`. You can write your own for reusable validation, and ORMs use the same mechanism for fields.

```python
class Positive:                                # a data descriptor
    def __set_name__(self, owner, name):
        self.name = "_" + name
    def __get__(self, obj, objtype=None):
        return self if obj is None else getattr(obj, self.name)
    def __set__(self, obj, value):
        if value <= 0:
            raise ValueError(f"{self.name[1:]} must be positive")
        setattr(obj, self.name, value)

class Item:
    price = Positive()
    qty = Positive()
    def __init__(self, price, qty):
        self.price, self.qty = price, qty
```

---

## 7. Inheritance, super() and the MRO

Inheritance lets a class reuse and specialize another ("is-a" relationship).

```python
class Account:
    def __init__(self, owner: str, balance: float = 0.0):
        self.owner = owner
        self.balance = balance

    def deposit(self, amount: float) -> None:
        if amount <= 0:
            raise ValueError("amount must be positive")
        self.balance += amount

    def describe(self) -> str:
        return f"{self.owner}: {self.balance:.2f}"


class SavingsAccount(Account):
    def __init__(self, owner: str, balance: float = 0.0, rate: float = 0.02):
        super().__init__(owner, balance)        # run the parent's initializer
        self.rate = rate

    def add_interest(self) -> None:
        self.deposit(self.balance * self.rate)

    def describe(self) -> str:                  # override
        return super().describe() + f" (rate {self.rate:.0%})"
```

- The child inherits all methods and attributes; it can **override** any of them.
- Forgetting `super().__init__(...)` leaves parent attributes unset, a frequent bug.
- `isinstance(sa, Account)` is `True`; `issubclass(SavingsAccount, Account)` is `True`.

### super() and the Method Resolution Order

`super()` does not mean "the parent"; it means "the next class in the MRO". The MRO is the linearized order Python searches for attributes, computed by **C3 linearization**. Inspect it with `Class.__mro__` or `Class.mro()`.

Verified diamond example:

```python
class Base:
    def hi(self): return "Base"
class L(Base):
    def hi(self): return "L>" + super().hi()
class R(Base):
    def hi(self): return "R>" + super().hi()
class D(L, R):
    def hi(self): return "D>" + super().hi()

print(D().hi())                          # D>L>R>Base
print([c.__name__ for c in D.__mro__])   # ['D', 'L', 'R', 'Base', 'object']
```

Notice `L`'s `super()` call went to `R`, not `Base`, because `R` is next in `D`'s MRO. This **cooperative** design means every method in the chain must call `super()` and accept compatible arguments (use `*args, **kwargs` in cooperative `__init__`s of mixins).

```
        Base
       /    \
      L      R
       \    /
         D        MRO: D, L, R, Base, object
```

C3 rules: children before parents, the order of bases in `class D(L, R)` is preserved, and each class appears once. If no consistent order exists, Python raises `TypeError: Cannot create a consistent method resolution order`.

### Overriding `__init__` signature

Keyword-only extension keeps subclasses compatible:

```python
class Base:
    def __init__(self, *, name: str, **kwargs):
        super().__init__(**kwargs)
        self.name = name
```

### Checking and choosing

| Tool | Use |
|---|---|
| `isinstance(x, (A, B))` | type check including subclasses |
| `type(x) is A` | exact type (rare) |
| `issubclass(C, A)` | class relation |
| `super()` | delegate to the next class in MRO (zero-argument form in methods) |
| `__init_subclass__` | hook called when a subclass is defined (plugin registries) |

Prefer shallow hierarchies. Deep inheritance trees are fragile (section 14).

---

## 8. Multiple Inheritance and Mixins

Python permits inheriting from several classes. Used well, it expresses **mixins**: small classes that add one capability and are not meant to stand alone.

```python
import json
from datetime import datetime, timezone

class JsonMixin:
    def to_json(self) -> str:
        return json.dumps(self.__dict__, default=str)

class TimestampMixin:
    def touch(self) -> None:
        self.updated_at = datetime.now(timezone.utc)

class Model:
    def __init__(self, **fields):
        self.__dict__.update(fields)

class Article(JsonMixin, TimestampMixin, Model):
    pass

a = Article(title="Hi")
a.touch()
print(a.to_json())     # {"title": "Hi", "updated_at": "2025-... +00:00"}
```

Guidelines for mixins:

- Name them `...Mixin`; list them **before** the main base class (earlier classes win in the MRO).
- They should be small, stateless or minimal in state, and not define `__init__` with required arguments.
- They may rely on attributes the final class provides; document that (or type it with a Protocol).
- Django class-based views are the famous example: `LoginRequiredMixin` goes first, `ListView` last.

Dangers: name clashes between bases, confusing MRO, and tight coupling. If you cannot explain the MRO in one breath, switch to composition. Standard library: `collections.abc` mixin methods (`Mapping` gives `get`, `items`, `__contains__` once you implement `__getitem__`, `__iter__`, `__len__`) and `socketserver.ThreadingMixIn`.

---

## 9. Polymorphism and Duck Typing

**Polymorphism**: different types respond to the same call in their own way, so calling code does not care about the concrete type.

```python
class Dog:
    def speak(self): return "Woof"
class Cat:
    def speak(self): return "Meow"
class Robot:                      # unrelated class, no common base
    def speak(self): return "Beep"

for thing in (Dog(), Cat(), Robot()):
    print(thing.speak())
```

Python uses **duck typing**: "if it walks like a duck and quacks like a duck, it is a duck." What matters is that the object supports the operations used, not its class. Built-in examples: anything with `read()` works as a file for `json.load`; anything iterable works in a `for`; anything with `__len__` works with `len()`.

Handle missing capability with EAFP:

```python
def close_it(resource):
    try:
        resource.close()
    except AttributeError:
        pass
```

Ways to make the expected interface explicit:

| Technique | Enforcement | Section |
|---|---|---|
| Documentation and tests | none | |
| Abstract base class | at instantiation (runtime) | 10 |
| `Protocol` | static type checker (optionally runtime `isinstance`) | 16 |

### Operator and function polymorphism

`len(x)`, `x + y`, `for a in x`, `x[0]`, `with x`, `x()` all dispatch to dunder methods (section 11). That is how your own classes feel like built-ins.

---

## 10. Abstract Base Classes

An **ABC** defines an interface that subclasses must implement. Abstract methods prevent instantiating an incomplete class.

```python
from abc import ABC, abstractmethod

class PaymentGateway(ABC):
    @abstractmethod
    def charge(self, amount_cents: int, token: str) -> str:
        """Charge and return a transaction id."""

    @abstractmethod
    def refund(self, transaction_id: str) -> None: ...

    def charge_dollars(self, dollars: float, token: str) -> str:   # concrete helper
        return self.charge(round(dollars * 100), token)


class StripeGateway(PaymentGateway):
    def charge(self, amount_cents, token): return "tx_stripe_1"
    def refund(self, transaction_id): ...


PaymentGateway()      # TypeError: Can't instantiate abstract class PaymentGateway with abstract methods charge, refund
StripeGateway()       # OK
```

The error message appears at **instantiation**, not at class definition (verified for a one-method ABC: `Can't instantiate abstract class Sh with abstract method area`).

Details:

- `@abstractmethod` can combine with `@property`, `@classmethod` and `@staticmethod` (put `@abstractmethod` innermost).
- Abstract methods may have a body (subclasses can call it via `super()`).
- `ABC` is just a class whose metaclass is `ABCMeta`. `class X(metaclass=ABCMeta)` is the old spelling.
- `abc.ABC.register(OtherClass)` declares a "virtual subclass" so `isinstance` works without inheritance.
- `collections.abc` offers ready ABCs: `Iterable`, `Iterator`, `Sequence`, `Mapping`, `MutableMapping`, `Callable`, `Hashable`... Use them in `isinstance` checks and type hints (`isinstance(x, Iterable)`), and as base classes to get mixin methods for free.
- Raising `NotImplementedError` in a base method is the lightweight alternative, but fails only when called, not at instantiation.

ABC vs Protocol: use an ABC when you own the implementations and want shared code and instantiation errors; use a Protocol (section 16) when you want to accept third-party objects without forcing inheritance.

---

## 11. Dunder (Magic) Methods

Special methods let your objects plug into Python syntax. Python calls them; you rarely call them directly.

### Representation

| Method | Called by | Purpose |
|---|---|---|
| `__repr__` | `repr(x)`, REPL, debuggers, logs inside containers | unambiguous, ideally valid code; **always define it** |
| `__str__` | `str(x)`, `print(x)`, f-strings | readable text; falls back to `__repr__` |
| `__format__` | `format(x, spec)`, f-string `{x:spec}` | custom format specs |
| `__bytes__` | `bytes(x)` | |

### Comparison, equality and hashing

```python
from functools import total_ordering

@total_ordering                       # supply __eq__ and one of <, <=, >, >=
class Version:
    def __init__(self, major: int, minor: int):
        self.major, self.minor = major, minor

    def __eq__(self, other):
        if not isinstance(other, Version):
            return NotImplemented     # let Python try the reflected operation / fall back
        return (self.major, self.minor) == (other.major, other.minor)

    def __lt__(self, other):
        if not isinstance(other, Version):
            return NotImplemented
        return (self.major, self.minor) < (other.major, other.minor)

    def __hash__(self):               # required if you define __eq__ and want hashability
        return hash((self.major, self.minor))

    def __repr__(self):
        return f"Version({self.major}, {self.minor})"

sorted([Version(1, 10), Version(1, 2)])      # [Version(1, 2), Version(1, 10)]
Version(1, 2) >= Version(1, 0)               # True via total_ordering
```

Rules:

- Defining `__eq__` without `__hash__` sets `__hash__ = None`, making instances unhashable (cannot be dict keys or set members). Verified: `V(1).__hash__` printed `None` for a class defining only `__eq__`.
- Objects that compare equal must have equal hashes; hash only immutable data (do not mutate fields used in the hash while the object lives in a set/dict).
- Return `NotImplemented` (not raise) for unsupported types.

### Container and sequence protocol

```python
class Playlist:
    def __init__(self, songs):
        self._songs = list(songs)

    def __len__(self):               return len(self._songs)
    def __getitem__(self, i):        return self._songs[i]      # also enables iteration, slicing
    def __setitem__(self, i, v):     self._songs[i] = v
    def __delitem__(self, i):        del self._songs[i]
    def __contains__(self, s):       return s in self._songs
    def __iter__(self):              return iter(self._songs)
    def __reversed__(self):          return reversed(self._songs)
    def __bool__(self):              return bool(self._songs)   # else len() decides truthiness
```

### Callables, context managers, attribute access

```python
class Counter:
    def __init__(self): self.n = 0
    def __call__(self, step=1):              # instance behaves like a function
        self.n += step
        return self.n

class Timer:
    def __enter__(self):
        import time; self.t = time.perf_counter(); return self
    def __exit__(self, exc_type, exc, tb):
        import time; self.elapsed = time.perf_counter() - self.t
        return False                          # do not suppress exceptions
```

| Method | Triggered by |
|---|---|
| `__call__` | `obj(...)` |
| `__enter__` / `__exit__` | `with obj:` |
| `__aenter__` / `__aexit__` | `async with obj:` |
| `__getattr__(name)` | attribute **not found** normally (fallback) |
| `__getattribute__` | **every** attribute read (careful: recursion) |
| `__setattr__` / `__delattr__` | assignment / deletion |
| `__dir__` | `dir(obj)` |
| `__del__` | object finalization (unreliable timing; avoid, use context managers) |

### Arithmetic and operators

```python
class Vector:
    def __init__(self, x, y): self.x, self.y = x, y
    def __add__(self, o):  return Vector(self.x + o.x, self.y + o.y)
    def __sub__(self, o):  return Vector(self.x - o.x, self.y - o.y)
    def __mul__(self, k):  return Vector(self.x * k, self.y * k)       # v * 3
    def __rmul__(self, k): return self * k                             # 3 * v
    def __neg__(self):     return Vector(-self.x, -self.y)
    def __abs__(self):     return (self.x ** 2 + self.y ** 2) ** 0.5
    def __iadd__(self, o): self.x += o.x; self.y += o.y; return self   # v += w (in place)
    def __eq__(self, o):   return isinstance(o, Vector) and (self.x, self.y) == (o.x, o.y)
    def __hash__(self):    return hash((self.x, self.y))
    def __repr__(self):    return f"Vector({self.x}, {self.y})"
```

Families: `__add__ __sub__ __mul__ __truediv__ __floordiv__ __mod__ __pow__ __matmul__ __and__ __or__ __xor__ __lshift__ __rshift__`, each with a reflected form (`__radd__`, used when the left operand does not support the operation) and an in-place form (`__iadd__`). `__bool__`, `__int__`, `__float__`, `__index__` handle conversions. `__class_getitem__` enables `MyClass[int]`.

### Object lifecycle summary

```
Class(...) -> __new__ (create) -> __init__ (initialize) -> use -> __del__/garbage collection
```

### Pitfalls

- Missing `__repr__` makes logs show `<User object at 0x...>`.
- Comparing with `==` should not raise on foreign types; return `NotImplemented`.
- `__eq__` plus mutable state plus `__hash__` equals bugs in sets.
- `__getattr__` that raises `KeyError` instead of `AttributeError` breaks `hasattr` and `copy`; also guard against recursion when accessing `self.__dict__`.

---

## 12. Dataclasses

`@dataclass` (standard library, 3.7) generates `__init__`, `__repr__` and `__eq__` (and optionally ordering and hashing) from annotated fields. It removes the boilerplate for classes that mainly hold data.

```python
from dataclasses import dataclass, field

@dataclass
class Product:
    sku: str
    price: float
    tags: list[str] = field(default_factory=list)   # mutable defaults need default_factory
    in_stock: bool = True

p = Product("A1", 9.99)
print(p)                      # Product(sku='A1', price=9.99, tags=[], in_stock=True)
p == Product("A1", 9.99)      # True: compares fields as a tuple
```

A mutable default is refused (verified):

```python
@dataclass
class Bad:
    x: list = []
# ValueError: mutable default <class 'list'> for field x is not allowed: use default_factory
```

Rules: fields **without** defaults must come before fields **with** defaults (or use `kw_only`).

### Decorator parameters

| Parameter | Effect | Since |
|---|---|---|
| `frozen=True` | immutable instances (assignment raises `FrozenInstanceError`) and, with `eq=True`, auto `__hash__` | 3.7 |
| `order=True` | generates `<`, `<=`, `>`, `>=` comparing fields in order | 3.7 |
| `eq=True` | `__eq__` (default on) | |
| `unsafe_hash=True` | force `__hash__` on a non-frozen class | |
| `slots=True` | uses `__slots__`: less memory, faster access, no dynamic attributes | 3.10 |
| `kw_only=True` | all fields keyword-only | 3.10 |
| `match_args` | support for `match` patterns (`__match_args__`) | 3.10 |
| `weakref_slot=True` | allow weak references when using slots | 3.11 |

Verified on 3.9:

```python
@dataclass(frozen=True, order=True)
class Pt:
    x: int
    y: int = 0

p = Pt(1, 2)
print(p, p < Pt(1, 3))   # Pt(x=1, y=2) True
p.x = 3                  # dataclasses.FrozenInstanceError: cannot assign to field 'x'
```

(`slots=True` raised `TypeError ... unexpected keyword argument 'slots'` on 3.9, confirming it is 3.10+.)

### field() options

```python
from dataclasses import dataclass, field

@dataclass
class Cart:
    items: list = field(default_factory=list)
    total: float = field(init=False, default=0.0)        # not an __init__ parameter
    secret: str = field(default="", repr=False)          # excluded from repr
    created: int = field(default=0, compare=False)       # excluded from ==

    def __post_init__(self):                              # runs after generated __init__
        self.total = len(self.items)

print(Cart([1, 2]))     # Cart(items=[1, 2], total=2, secret='', created=0)
```

- `__post_init__` is the place for validation and derived fields. For init-only parameters use `InitVar`.
- `kw_only` per field: `field(kw_only=True)` (3.10); the `KW_ONLY` sentinel (`_: KW_ONLY`) marks following fields keyword-only.
- Helpers: `asdict(obj)`, `astuple(obj)`, `replace(obj, price=5)` (copy with changes, the idiom for frozen objects), `fields(obj)`, `is_dataclass(x)`.
- Inheritance works: subclass fields append after base fields; default/non-default ordering still applies.
- Dataclasses do **no validation** and no type coercion at runtime; annotations are hints. For validation use Pydantic (file 11) or `__post_init__`.

When to use what:

| Need | Choose |
|---|---|
| Simple data holder, internal use | `dataclass` |
| Immutable value object | `@dataclass(frozen=True, slots=True)` |
| Lightweight tuple with names | `typing.NamedTuple` |
| Validation/parsing of external input (API bodies) | Pydantic `BaseModel` |
| Behavior-rich domain object | regular class |

---

## 13. __slots__

Normally each instance stores attributes in a dict (`__dict__`). Declaring `__slots__` replaces it with fixed storage.

```python
class Point:
    __slots__ = ("x", "y")
    def __init__(self, x, y):
        self.x, self.y = x, y

p = Point(1, 2)
p.z = 3        # AttributeError: 'Point' object has no attribute 'z'
```

Verified error for a similar class: `'S' object has no attribute 'y'`.

Benefits: noticeably less memory per instance (useful for millions of small objects) and slightly faster attribute access, plus typos cannot create new attributes. Costs and gotchas:

- No `__dict__` and no `__weakref__` unless you list them in `__slots__`.
- Slots do not combine freely with multiple inheritance (only one base may define non-empty slots layout).
- A subclass without its own `__slots__` gets a `__dict__` again; repeat `__slots__ = ()` in subclasses.
- A class attribute with the same name as a slot conflicts (use dataclass `slots=True` to avoid hand-writing).
- Pickle and some tools need extra care (3.11 handles slots in default pickling well).

Use slots only for memory-heavy data classes. For ordinary application code it is premature optimization.

---

## 14. Composition vs Inheritance

**Inheritance** models "is-a"; **composition** models "has-a": an object holds other objects and delegates to them.

```python
# inheritance abuse: a Stack is not really a list (it would expose insert(), sort()...)
class Stack(list): ...

# composition: expose only what you mean
class Stack:
    def __init__(self):
        self._items: list = []
    def push(self, x): self._items.append(x)
    def pop(self):     return self._items.pop()
    def __len__(self): return len(self._items)
```

A more realistic web example: inject collaborators instead of inheriting from them.

```python
class EmailSender:
    def send(self, to: str, subject: str, body: str) -> None: ...

class UserService:
    def __init__(self, repo, mailer: EmailSender):    # dependencies passed in
        self.repo, self.mailer = repo, mailer

    def register(self, email: str):
        user = self.repo.add(email)
        self.mailer.send(email, "Welcome", "Thanks for joining")
        return user
```

This is **dependency injection**. It makes testing easy (pass a fake mailer) and avoids hierarchies like `UserServiceWithEmailAndLogging`.

| Prefer inheritance when | Prefer composition when |
|---|---|
| true "is-a", subclass honors the base contract (Liskov) | "has-a" or "uses-a" |
| framework requires it (Django `Model`, `View`) | behavior varies at runtime (swap strategies) |
| shared implementation in a stable shallow tree | you want to combine many small behaviors |
| | you want to test with fakes |

Classic advice: "favor composition over inheritance." Inheritance couples the child to the parent's implementation (fragile base class problem), exposes inherited methods you did not intend, and nests deeply. When inheriting, keep to two levels and make base classes designed for it (documented hooks, template methods).

Delegation shortcut: `__getattr__` can forward unknown attributes to a wrapped object, but explicit forwarding methods are clearer.

---

## 15. Enums

An `Enum` defines a fixed set of named constants. It replaces "magic strings and numbers" such as `status == "pending"` that typos silently break.

```python
from enum import Enum, IntEnum, StrEnum, Flag, auto

class Color(Enum):
    RED = 1
    GREEN = 2

print(Color(1), Color["RED"], Color.RED.value, list(Color))
# Color.RED Color.RED 1 [<Color.RED: 1>, <Color.GREEN: 2>]    (verified)
```

Features:

- Members are singletons: compare with `is` or `==`. Lookup by value `Color(1)`, by name `Color["RED"]`; invalid value raises `ValueError`.
- Members have `.name` and `.value`. Iteration yields members in definition order.
- Members are hashable and immutable; usable as dict keys.
- `auto()` assigns values: `PENDING = auto()`.
- Enums can have methods and properties:

```python
class Status(Enum):
    PENDING = "pending"
    PAID = "paid"
    SHIPPED = "shipped"

    @property
    def is_final(self) -> bool:
        return self is Status.SHIPPED

    @classmethod
    def parse(cls, text: str) -> "Status":
        return cls(text.lower())
```

| Class | Behavior |
|---|---|
| `Enum` | plain; `Status.PAID == "paid"` is `False` |
| `IntEnum` | members are ints (`HTTPStatus.OK == 200`); handy for compatibility, but loses type safety |
| `StrEnum` (3.11) | members are `str`; `Role.ADMIN == "admin"`, serializes to JSON naturally |
| `Flag` / `IntFlag` | combine with `|` (permissions: `READ | WRITE`) |

```python
from enum import StrEnum            # 3.11+, unverified locally
class Role(StrEnum):
    ADMIN = "admin"
    USER = "user"

Role("admin") is Role.ADMIN         # True
f"{Role.ADMIN}"                     # 'admin'
```

On older Pythons use `class Role(str, Enum)` to get string behavior (note f-string formatting of mixed-in enums changed in 3.12).

Notes for web apps: Pydantic and FastAPI validate enum fields from their values and document allowed values in OpenAPI; SQLAlchemy has `Enum` column types; use `@unique` (`from enum import unique`) to forbid duplicate values; `enum.verify` and `EnumCheck` (3.11) offer stricter checks. `http.HTTPStatus` is a ready-made `IntEnum` of status codes: `HTTPStatus.NOT_FOUND`.

---

## 16. Protocols and Structural Typing

A `typing.Protocol` (3.8) describes an interface by its **shape**. A class satisfies it simply by having the right methods, with no inheritance. It is duck typing made visible to type checkers (mypy, pyright).

```python
from typing import Protocol, runtime_checkable

class Notifier(Protocol):
    def notify(self, user_id: int, message: str) -> None: ...

class EmailNotifier:                       # does not inherit from Notifier
    def notify(self, user_id: int, message: str) -> None:
        print(f"email to {user_id}: {message}")

class SmsNotifier:
    def notify(self, user_id: int, message: str) -> None:
        print(f"sms to {user_id}: {message}")

def alert(n: Notifier, user_id: int) -> None:      # accepts anything with notify()
    n.notify(user_id, "Your order shipped")

alert(EmailNotifier(), 1)
alert(SmsNotifier(), 2)
```

A type checker accepts both calls and rejects objects lacking a compatible `notify`. At runtime nothing enforces it (still plain duck typing). Add `@runtime_checkable` to allow `isinstance(obj, Notifier)`, which only checks that the method **names** exist, not signatures:

```python
@runtime_checkable
class Closeable(Protocol):
    def close(self) -> None: ...

isinstance(open("x.txt"), Closeable)   # True
```

Protocols can declare attributes and properties, and be generic (`class Repo(Protocol[T])`). The standard library ships ones such as `typing.SupportsInt`, `SupportsAbs`, `Iterable`, `Sized`.

| | ABC | Protocol |
|---|---|---|
| Subclass required | yes (or register) | no |
| Enforcement | instantiation error at runtime | static type checking (runtime only with `@runtime_checkable` names) |
| Shared code | yes (concrete methods) | no (interface only) |
| Best for | your own class family | accepting third-party or loosely related objects, dependency inversion |

More typing material is in file 11.

---

## 17. Design Patterns in Python

Patterns are named solutions to recurring design problems. Python's first-class functions, modules and duck typing often make heavy Java-style versions unnecessary. These are the ones that appear most in backends.

### Singleton

Goal: exactly one instance (a config object, a connection pool). The most Pythonic singleton is **a module**: modules are imported once and cached in `sys.modules`.

```python
# settings.py
DEBUG = False
pool = create_pool()

# elsewhere
import settings
settings.pool
```

A class-based version when you need it:

```python
class Singleton:
    _instance = None
    def __new__(cls, *args, **kwargs):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

assert Singleton() is Singleton()
```

Note `__init__` runs on every call here. Alternatives: `functools.lru_cache` on a factory function (`@lru_cache` `def get_settings(): ...`, the FastAPI idiom), or dependency injection. Singletons are global state: they complicate tests and are not shared between processes (each Gunicorn worker has its own).

### Factory

Goal: create objects without callers naming concrete classes.

```python
class Exporter:
    def export(self, rows): raise NotImplementedError

class CsvExporter(Exporter):
    def export(self, rows): return "\n".join(",".join(map(str, r)) for r in rows)

class JsonExporter(Exporter):
    def export(self, rows):
        import json; return json.dumps(rows)

_EXPORTERS = {"csv": CsvExporter, "json": JsonExporter}      # registry

def make_exporter(fmt: str) -> Exporter:
    try:
        return _EXPORTERS[fmt]()
    except KeyError:
        raise ValueError(f"unsupported format {fmt!r}") from None
```

A dict of classes (or callables) is usually all you need. Classmethods as alternative constructors (`User.from_string`) are also factories. Auto-registration with `__init_subclass__`:

```python
class Plugin:
    registry: dict[str, type["Plugin"]] = {}
    def __init_subclass__(cls, key: str = "", **kw):
        super().__init_subclass__(**kw)
        if key:
            Plugin.registry[key] = cls

class PdfPlugin(Plugin, key="pdf"): ...
```

### Strategy

Goal: swap an algorithm at runtime. In Python a strategy is often just a function.

```python
from typing import Callable

Discount = Callable[[float], float]

def no_discount(total: float) -> float: return total
def percent(p: float) -> Discount:
    return lambda total: total * (1 - p / 100)
def black_friday(total: float) -> float: return max(total - 50, 0)

class Checkout:
    def __init__(self, discount: Discount = no_discount):
        self.discount = discount
    def total(self, subtotal: float) -> float:
        return round(self.discount(subtotal), 2)

Checkout(percent(10)).total(200)      # 180.0
Checkout(black_friday).total(200)     # 150
```

Use a class (or Protocol) only if the strategy needs state or several methods.

### Observer (publish/subscribe)

Goal: objects react to events without the source knowing who listens (signals, event buses, webhooks).

```python
from collections import defaultdict
from typing import Callable

class EventBus:
    def __init__(self):
        self._handlers: dict[str, list[Callable]] = defaultdict(list)

    def subscribe(self, event: str, handler: Callable) -> None:
        self._handlers[event].append(handler)

    def publish(self, event: str, **payload) -> None:
        for handler in self._handlers[event]:
            handler(**payload)

bus = EventBus()
bus.subscribe("user.created", lambda email: print("send welcome to", email))
bus.subscribe("user.created", lambda email: print("add to CRM:", email))
bus.publish("user.created", email="ann@example.com")
```

Real-world analogs: Django signals, SQLAlchemy events, Blinker (Flask signals), message brokers (Redis, RabbitMQ, Kafka) for cross-process events. Handlers that fail should not break the publisher: catch and log per handler.

### Repository

Goal: hide data access behind a collection-like interface so business logic does not depend on SQL or the ORM, which makes it testable and storage-agnostic.

```python
from dataclasses import dataclass
from typing import Protocol

@dataclass
class User:
    id: int | None
    email: str

class UserRepository(Protocol):
    def get(self, user_id: int) -> User | None: ...
    def get_by_email(self, email: str) -> User | None: ...
    def add(self, user: User) -> User: ...

class InMemoryUserRepository:                 # for tests
    def __init__(self):
        self._by_id: dict[int, User] = {}
        self._next = 1
    def get(self, user_id):        return self._by_id.get(user_id)
    def get_by_email(self, email): return next((u for u in self._by_id.values() if u.email == email), None)
    def add(self, user):
        user.id = self._next; self._next += 1
        self._by_id[user.id] = user
        return user

class SqlUserRepository:                      # production, using sqlite3 here for brevity
    def __init__(self, con): self.con = con
    def get(self, user_id):
        row = self.con.execute("SELECT id, email FROM users WHERE id = ?", (user_id,)).fetchone()
        return User(*row) if row else None
    def get_by_email(self, email):
        row = self.con.execute("SELECT id, email FROM users WHERE email = ?", (email,)).fetchone()
        return User(*row) if row else None
    def add(self, user):
        cur = self.con.execute("INSERT INTO users (email) VALUES (?)", (user.email,))
        user.id = cur.lastrowid
        return user

class RegisterUser:                           # service depends on the abstraction
    def __init__(self, repo: UserRepository):
        self.repo = repo
    def __call__(self, email: str) -> User:
        if self.repo.get_by_email(email):
            raise ValueError("email already registered")
        return self.repo.add(User(None, email))
```

Pair it with a **Unit of Work** (a context manager owning a transaction/session) when several repositories must commit together. For small apps a repository over an ORM may be overkill; use it when the domain logic is nontrivial or you need isolated tests.

### Other patterns you will meet

| Pattern | Python form |
|---|---|
| Decorator | `@decorator` functions (file 10); also wrapper objects |
| Iterator | `__iter__`/`__next__`, generators |
| Adapter | wrapper class translating one interface to another (e.g. unify two payment SDKs) |
| Builder | keyword arguments and dataclasses; fluent method chains (`query.filter().order_by()`) |
| Command | callable objects or functions stored in queues (Celery tasks) |
| Dependency injection | pass collaborators to `__init__`, or framework (`Depends` in FastAPI) |
| Template method | base class defines the algorithm skeleton, subclasses override steps |

Do not force patterns; reach for one when the problem appears.

---

## 18. SOLID in Python

SOLID is a set of five design guidelines. They are heuristics for maintainable code, not laws.

### S: Single Responsibility

A class should have one reason to change.

```python
# mixed: business rule, persistence, email and formatting in one class
class Report:
    def build(self): ...
    def save_to_db(self): ...
    def email_to_boss(self): ...

# split into focused parts
class ReportBuilder: ...
class ReportRepository: ...
class ReportMailer: ...
```

In a web app: route handlers parse HTTP, services contain business rules, repositories talk to the database, schemas validate shapes.

### O: Open/Closed

Open for extension, closed for modification: add behavior by adding code, not by editing a growing `if/elif` chain.

```python
# before: every new format edits this function
def export(rows, fmt):
    if fmt == "csv": ...
    elif fmt == "json": ...

# after: add a class or registry entry (section 17, Factory)
EXPORTERS["xml"] = XmlExporter
```

### L: Liskov Substitution

A subclass must be usable wherever the base class is expected without breaking behavior: do not strengthen preconditions or weaken guarantees.

```python
class Bird:
    def fly(self): ...
class Penguin(Bird):
    def fly(self): raise NotImplementedError   # violates the Bird contract
```

Fix by modeling capabilities separately (`Flyer` protocol, only flying birds implement it). A subclass that raises where the parent did not, or returns different types, signals a wrong hierarchy.

### I: Interface Segregation

Prefer small, focused interfaces. Do not force implementers to carry methods they never use. With Protocols, declare exactly what a function needs (`SupportsRead` with only `read`), not a giant `Storage` interface.

```python
class Reader(Protocol):
    def read(self, key: str) -> bytes: ...
class Writer(Protocol):
    def write(self, key: str, data: bytes) -> None: ...

def backup(src: Reader, dst: Writer): ...
```

### D: Dependency Inversion

High-level modules should depend on abstractions, not on concrete low-level modules. Pass dependencies in (injection) and type them with a Protocol or ABC.

```python
class OrderService:
    def __init__(self, payments: PaymentGateway, repo: OrderRepository):
        self.payments, self.repo = payments, repo
# production wires StripeGateway + SqlOrderRepository; tests wire fakes.
```

FastAPI's `Depends`, Django's settings-based backends and pytest fixtures are all expressions of this idea.

### Python-flavored caveats

- Duck typing, first-class functions and modules already deliver much of what SOLID asks; a function parameter can be the "strategy" or "interface".
- Do not create an abstract class for every concrete class. Introduce an abstraction at the **second** implementation or when you need a test seam.
- Over-applying SOLID yields many tiny classes and indirection; aim for readable code first.

---

## Quick Cheat Sheet

```python
class C(Base):
    count = 0                                  # class attribute (shared)
    def __init__(self, x):
        super().__init__()
        self.x = x                             # instance attribute
    def __repr__(self): return f"C({self.x!r})"
    @property
    def double(self): return self.x * 2
    @classmethod
    def make(cls): return cls(0)               # alternative constructor
    @staticmethod
    def util(a): ...

C.__mro__                                      # method resolution order
isinstance(o, C); issubclass(D, C)

from abc import ABC, abstractmethod
class I(ABC):
    @abstractmethod
    def run(self): ...

from dataclasses import dataclass, field
@dataclass(frozen=True, slots=True, kw_only=True)     # slots/kw_only: 3.10+
class P:
    x: int
    tags: list[str] = field(default_factory=list)

class Color(Enum): RED = auto()
class Greeter(Protocol):
    def greet(self) -> str: ...
```

| Dunder | Enables |
|---|---|
| `__repr__`, `__str__` | printing/debugging |
| `__eq__` + `__hash__` | equality, use in sets/dicts |
| `__lt__` (+ `total_ordering`) | sorting |
| `__len__`, `__getitem__`, `__iter__`, `__contains__` | container behavior |
| `__call__` | callable objects |
| `__enter__`, `__exit__` | `with` |
| `__add__`, `__radd__`, `__iadd__` | operators |

| Rule | Why |
|---|---|
| mutable state in `__init__`, not class body | avoid shared lists |
| call `super().__init__()` | initialize the chain |
| `__eq__` defined means `__hash__` becomes None unless defined | hashability |
| prefer composition and injection | testability, flexibility |
| `_single` underscore for internal; `__double` for mangling only | conventions |
| dataclass for data, Pydantic for validation | right tool |

---

## Practice Questions

**1. What is the difference between a class attribute and an instance attribute, and what happens on `obj.count = 5` when `count` is a class attribute?**

<details><summary>Answer</summary>

A class attribute lives on the class and is shared by all instances; an instance attribute lives in the instance's `__dict__`. Assigning `obj.count = 5` does not change the class attribute; it creates a new instance attribute that shadows it for that object only. Other instances and `Class.count` are unaffected (verified: the class value stayed `2` while `a.count` became `99`). To change the shared value assign through the class: `Class.count = 5`.
</details>

**2. When would you use `@classmethod` instead of `@staticmethod`?**

<details><summary>Answer</summary>

Use `@classmethod` when the method needs the class (typically alternative constructors such as `from_string`), because it receives `cls`, and subclasses automatically produce instances of the subclass. Use `@staticmethod` for a utility that needs neither the instance nor the class; it is just a namespaced function.
</details>

**3. What does `super()` actually do in a multiple-inheritance hierarchy?**

<details><summary>Answer</summary>

It returns a proxy that delegates to the next class in the instance's method resolution order (MRO), not necessarily the direct parent. In a diamond `D(L, R)` where both `L` and `R` extend `Base`, `super()` in `L` calls `R`, giving `D>L>R>Base`. For this cooperative chain to work every class should call `super()` and accept compatible arguments.
</details>

**4. Why does defining `__eq__` make a class unhashable, and how do you fix it?**

<details><summary>Answer</summary>

When a class defines `__eq__` without `__hash__`, Python sets `__hash__` to `None`, because equal objects must have equal hashes and the default identity hash would violate that. Fix it by defining `__hash__` consistently with `__eq__` (for example `hash((self.x, self.y))`) using only immutable fields, or use `@dataclass(frozen=True)`, which generates both.
</details>

**5. Show how to make an attribute read-only and another one validated using properties.**

<details><summary>Answer</summary>

```python
class Account:
    def __init__(self, owner, balance):
        self._owner = owner
        self.balance = balance          # goes through the setter

    @property
    def owner(self):                    # read-only: no setter
        return self._owner

    @property
    def balance(self):
        return self._balance

    @balance.setter
    def balance(self, value):
        if value < 0:
            raise ValueError("balance cannot be negative")
        self._balance = value
```

Assigning `acct.owner = "x"` raises `AttributeError`; `acct.balance = -1` raises `ValueError`. The backing attribute uses a different name (`_balance`) to avoid infinite recursion.
</details>

**6. What problem do abstract base classes solve, and when do you prefer a Protocol?**

<details><summary>Answer</summary>

ABCs define an interface plus optional shared code and prevent instantiating subclasses that miss abstract methods (the error is raised at instantiation). Use a `Protocol` when you want structural typing: any object with the right methods is accepted by the type checker without inheriting from anything, which suits third-party classes and dependency inversion. Protocols are checked statically (and by name only with `@runtime_checkable`).
</details>

**7. What is wrong with `@dataclass class A: items: list = []` and how do you fix it?**

<details><summary>Answer</summary>

Dataclasses reject mutable defaults because they would be shared across all instances (`ValueError: mutable default <class 'list'> for field items is not allowed: use default_factory`). Fix it with `items: list = field(default_factory=list)`.
</details>

**8. Compare `@dataclass(frozen=True)`, `NamedTuple` and a Pydantic `BaseModel` for representing an incoming API payload.**

<details><summary>Answer</summary>

A frozen dataclass is an immutable holder with no runtime validation or coercion; a `NamedTuple` is an immutable tuple with named fields (also unvalidated, supports unpacking and indexing); a Pydantic `BaseModel` validates and coerces input data, produces errors for bad payloads and serializes to JSON, so it is the right choice for untrusted API input. Dataclasses or NamedTuples suit internal value objects after the data has been validated.
</details>

**9. Why is composition often preferred over inheritance?**

<details><summary>Answer</summary>

Inheritance couples a subclass tightly to its parent's implementation, exposes every inherited method, and creates fragile deep hierarchies. Composition has an object hold collaborators and delegate to them, so behaviors can be swapped (strategy), combined freely and replaced by fakes in tests via dependency injection. Use inheritance only for a true is-a relationship that satisfies the Liskov substitution principle or when a framework requires it.
</details>

**10. Implement a minimal observer pattern and say how it relates to Python web frameworks.**

<details><summary>Answer</summary>

```python
from collections import defaultdict

class EventBus:
    def __init__(self):
        self._subs = defaultdict(list)
    def subscribe(self, event, fn):
        self._subs[event].append(fn)
    def publish(self, event, **data):
        for fn in self._subs[event]:
            fn(**data)

bus = EventBus()
bus.subscribe("order.paid", lambda order_id: print("ship", order_id))
bus.publish("order.paid", order_id=7)
```

Publishers do not know their subscribers, so features (emails, analytics) can be added without touching the source. Frameworks offer the same idea as Django signals, Flask/Blinker signals and SQLAlchemy events; across processes the equivalent is a message broker.
</details>
