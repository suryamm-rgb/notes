# Python Functions

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Defining and Calling Functions](#1-defining-and-calling-functions)
2. [Parameters and Arguments](#2-parameters-and-arguments)
3. [Default Values and the Mutable Default Trap](#3-default-values-and-the-mutable-default-trap)
4. [args and kwargs](#4-args-and-kwargs)
5. [Positional-Only and Keyword-Only Parameters](#5-positional-only-and-keyword-only-parameters)
6. [Return Values](#6-return-values)
7. [Scope and the LEGB Rule](#7-scope-and-the-legb-rule)
8. [global and nonlocal](#8-global-and-nonlocal)
9. [Closures](#9-closures)
10. [Lambda Expressions](#10-lambda-expressions)
11. [Functions as First-Class Objects](#11-functions-as-first-class-objects)
12. [Higher-Order Functions: map, filter, reduce, sorted](#12-higher-order-functions-map-filter-reduce-sorted)
13. [Recursion and Its Limits](#13-recursion-and-its-limits)
14. [Docstrings and Annotations](#14-docstrings-and-annotations)
15. [functools: partial, lru_cache and More](#15-functools-partial-lru_cache-and-more)
16. [Decorators Introduction](#16-decorators-introduction)
17. [Generators Introduction](#17-generators-introduction)
18. [Best Practices](#18-best-practices)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. Defining and Calling Functions

A function is a named, reusable block of code. `def` creates a function **object** and binds it to a name at the moment the statement runs.

```python
def greet(name):
    return f"Hello, {name}!"

message = greet("Ada")
print(message)        # Hello, Ada!
```

- The `def` line ends with `:`; the body is indented.
- A function runs only when **called**: `greet("Ada")`. Writing `greet` without parentheses refers to the function object itself.
- A function with no `return` returns `None`.
- Functions must be defined before they are *called* (not before the code that refers to them is written): a function body may mention names that exist by the time it runs.

```python
def a():
    return b()        # b looked up when a() runs

def b():
    return 42

print(a())            # 42
```

Terminology: **parameters** are the names in the definition; **arguments** are the values passed in a call.

---

## 2. Parameters and Arguments

Arguments can be passed by position, by keyword, or both.

```python
def describe(name, age, city):
    return f"{name}, {age}, {city}"

describe("Ada", 36, "London")                  # positional
describe(city="London", name="Ada", age=36)    # keyword: order does not matter
describe("Ada", city="London", age=36)         # mix: positional first
```

Rules:

- Positional arguments come before keyword arguments in a call.
- You cannot pass the same parameter twice (`TypeError: got multiple values for argument`).
- Too few or too many arguments raise `TypeError`, for example (Python 3.9.6 output):

```text
f() takes 3 positional arguments but 4 were given
```

Wording of these messages varies between Python versions.

Python passes arguments by **object reference** (sometimes called call by sharing): the parameter name is bound to the same object the caller passed.

```python
def add_item(items):
    items.append("new")     # mutates the caller's list

def rebind(items):
    items = ["other"]       # rebinding the local name does not affect the caller

data = ["a"]
add_item(data); print(data)    # ['a', 'new']
rebind(data);  print(data)     # ['a', 'new']
```

Keyword arguments make calls self-documenting (`connect(host="db", port=5432, timeout=5)`), which matters in APIs with many options.

---

## 3. Default Values and the Mutable Default Trap

```python
def greet(name, greeting="Hello"):
    return f"{greeting}, {name}!"

print(greet("Ada"))                # Hello, Ada!
print(greet("Ada", "Hi"))          # Hi, Ada!
print(greet("Ada", greeting="Yo")) # Yo, Ada!
```

Parameters with defaults must come after those without (in the same positional group).

### The trap

Default values are evaluated **once, when the function is defined**, not on every call. A mutable default is shared between calls:

```python
def add(item, bucket=[]):
    bucket.append(item)
    return bucket

print(add(1), add(2))     # [1, 2] [1, 2]   (real output: same list object both times)
```

Fix with `None` and create the object inside:

```python
def add(item, bucket=None):
    if bucket is None:
        bucket = []
    bucket.append(item)
    return bucket
```

You can inspect defaults with `add.__defaults__`. The same issue applies to `{}`, `set()`, instances of classes, and `datetime.now()` (frozen at definition time). The shared state is occasionally used on purpose as a cache, but be explicit about it. Dataclasses forbid mutable defaults and require `field(default_factory=list)`.

---

## 4. args and kwargs

`*args` collects extra **positional** arguments into a tuple; `**kwargs` collects extra **keyword** arguments into a dict.

```python
def show(*args, **kwargs):
    print(args, kwargs)

show(1, 2, x=3, y=4)      # (1, 2) {'x': 3, 'y': 4}

def total(*numbers):
    return sum(numbers)

print(total(1, 2, 3))     # 6
```

The names `args` and `kwargs` are convention; the stars matter.

The same stars **unpack** in a call:

```python
nums = [1, 2, 3]
opts = {"sep": "-", "end": "!\n"}
print(*nums, **opts)       # 1-2-3!
```

Order in a signature: positional parameters, `*args`, keyword-only parameters, `**kwargs`.

Typical use, forwarding arguments in wrappers and decorators:

```python
def logged(func):
    def wrapper(*args, **kwargs):
        print("calling", func.__name__)
        return func(*args, **kwargs)
    return wrapper
```

Another typical use is passing options through to another API:

```python
def request(url, **options):
    return http_get(url, **options)     # timeout=5, headers={...}
```

Overusing `**kwargs` hides the real signature. Prefer explicit parameters for public APIs.

---

## 5. Positional-Only and Keyword-Only Parameters

Full signature syntax:

```python
def f(a, b, /, c, *, d=1, **kw):
    ...
```

| Zone | Parameters | How they can be passed |
|---|---|---|
| Before `/` (3.8+) | `a`, `b` | Positionally only |
| Between `/` and `*` | `c` | Positionally or by keyword |
| After `*` | `d`, `kw` | By keyword only |

```python
def f(a, b, /, c, *, d=1, **kw):
    return a, b, c, d, kw

print(f(1, 2, 3, d=4, e=5))    # (1, 2, 3, 4, {'e': 5})   (real output)
f(1, 2, c=3)                   # fine
f(a=1, b=2, c=3)               # TypeError: a and b are positional-only
f(1, 2, 3, 4)                  # TypeError: d is keyword-only
```

Why use them:

- **Keyword-only** (`*`): forces clarity for flags and options: `connect(host, *, timeout=5, ssl=True)` so callers must write `timeout=5` rather than an unlabeled `5`.
- **Positional-only** (`/`): lets you rename parameters later without breaking callers; matches built-ins such as `len(obj, /)`; allows parameter names to be reused in `**kwargs`.

A bare `*` is a marker only; `*args` also marks the start of keyword-only parameters. `inspect.signature(f)` shows `(a, b, /, c, *, d=1, **kw)`.

---

## 6. Return Values

```python
def divide(a, b):
    if b == 0:
        return None            # early return
    return a / b
```

- `return` ends the function immediately; code after it in the same path does not run.
- Return **several values** by returning a tuple and unpacking:

```python
def stats(values):
    return min(values), max(values), sum(values) / len(values)

lo, hi, avg = stats([2, 4, 9])
```

- Return a `dict` or a `dataclass`/`NamedTuple` when there are many values, so callers do not depend on position.
- A function without `return` gives `None`. Mutating functions conventionally return `None` (`list.sort`), and functions that compute return a value; avoid mixing.
- Do not return different types from different branches without good reason. If a result can be absent, return `None` and annotate `-> str | None`, or raise an exception.
- Prefer raising exceptions for errors instead of returning special codes such as `-1`:

```python
def get_user(users, uid):
    try:
        return users[uid]
    except KeyError:
        raise LookupError(f"user {uid} not found") from None
```

---

## 7. Scope and the LEGB Rule

A name's **scope** is where it is visible. Python resolves a name by searching four scopes in order, **LEGB**:

```
L  Local       names assigned inside the current function
E  Enclosing   names in enclosing (outer) functions
G  Global      names at module top level
B  Built-in    len, print, range, ... (the builtins module)
```

```python
x = "global"

def outer():
    x = "enclosing"
    def inner():
        x = "local"
        print(x)         # local
    inner()
    print(x)             # enclosing

outer()
print(x)                 # global
```

Rules:

- Assigning to a name anywhere in a function makes it **local for the whole function**.
- Reading a global from inside a function works without declarations.
- Reading a name before assigning it in the same function causes `UnboundLocalError`:

```python
x = 10
def read():
    print(x)         # works: no local x exists
def broken():
    print(x)         # UnboundLocalError: local variable 'x' referenced before assignment
    x = 1
```

(real output of the second: `local variable 'x' referenced before assignment`).

- Loop variables and `with ... as` names are scoped to the **function**, not the loop. Comprehension variables have their own scope.
- Class bodies have their own namespace that is not part of the LEGB chain for methods.
- `globals()` and `locals()` return the namespace dicts.

---

## 8. global and nonlocal

To **rebind** a name from an outer scope you need a declaration:

```python
counter = 0

def increment():
    global counter       # refer to the module-level name
    counter += 1

increment(); increment()
print(counter)           # 2
```

```python
def make_counter():
    count = 0
    def inc():
        nonlocal count   # refer to the enclosing function's name
        count += 1
        return count
    return inc

c = make_counter()
print(c(), c())          # 1 2    (real output)
```

- `global` binds to module scope; `nonlocal` binds to the nearest enclosing function scope (it must already exist).
- **Mutating** a global object (`items.append(1)`) needs no declaration; only rebinding does.
- Prefer passing arguments and returning values over `global`. Global mutable state makes code hard to test and unsafe under concurrency (for example in web servers with several workers).

---

## 9. Closures

A **closure** is an inner function that remembers variables from the enclosing function after that function has returned.

```python
def multiplier(n):
    def multiply(x):
        return x * n        # n comes from the enclosing scope
    return multiply

double = multiplier(2)
triple = multiplier(3)
print(double(5), triple(5))   # 10 15
print(double.__closure__[0].cell_contents)   # 2
```

Uses: configurable functions, decorators, callbacks, simple private state.

### Late binding gotcha

Closures capture **variables**, not values. A lambda created in a loop sees the variable's final value:

```python
funcs = [lambda: i for i in range(3)]
print([f() for f in funcs])        # [2, 2, 2]   (real output)

funcs = [lambda i=i: i for i in range(3)]    # bind the value with a default
print([f() for f in funcs])        # [0, 1, 2]
```

(`functools.partial` achieves the same.) Closures that hold references to big objects keep them alive, which can look like a memory leak.

---

## 10. Lambda Expressions

A lambda is an anonymous function limited to **one expression**; it returns that expression's value.

```python
square = lambda x: x * x
print(square(4))                       # 16
print((lambda *a: sum(a))(1, 2, 3))    # 6
```

Where lambdas are appropriate: short inline functions for `key=`, callbacks.

```python
words = ["bb", "a", "ccc"]
print(sorted(words, key=lambda s: len(s)))        # ['a', 'bb', 'ccc']
users.sort(key=lambda u: (u["role"], u["name"]))
```

Limits: no statements (`return`, `if` blocks, assignments), no annotations, no docstring. Assigning a lambda to a name (`f = lambda ...`) is discouraged by PEP 8: use `def`, which gives the function a real name in tracebacks. For common cases `operator.itemgetter`, `attrgetter` and `methodcaller` are faster and clearer.

```python
from operator import itemgetter
print(itemgetter(1)([5, 6]))     # 6
```

---

## 11. Functions as First-Class Objects

Functions are ordinary objects: you can assign them, store them in data structures, pass them as arguments and return them.

```python
def shout(s): return s.upper() + "!"

f = shout                     # another name for the same function
print(f("hi"))                # HI!

ops = {"upper": str.upper, "title": str.title, "shout": shout}
print(ops["shout"]("go"))     # GO!

def apply(func, value):
    return func(value)

print(apply(len, "hello"))    # 5
```

Functions have attributes:

```python
def add(a: int, b: int = 2) -> int:
    return a + b

print(add.__name__)           # add
print(add.__defaults__)       # (2,)
print(add.__annotations__)    # {'a': <class 'int'>, 'b': <class 'int'>, 'return': <class 'int'>}
print(callable(add), callable(5))   # True False
```

Any object with a `__call__` method is callable (classes, instances, functions, `partial` objects). A dispatch table (dict of functions) replaces long `if/elif` chains, and is the foundation of frameworks that register route handlers.

---

## 12. Higher-Order Functions: map, filter, reduce, sorted

A higher-order function takes or returns functions.

```python
nums = [1, 2, 3, 4]

print(list(map(lambda x: x * x, nums)))        # [1, 4, 9, 16]
print(list(map(str.upper, "ab")))              # ['A', 'B']
print(list(filter(lambda x: x % 2 == 0, nums)))# [2, 4]
print(list(filter(None, [0, 1, 2])))           # [1, 2]  (drops falsy)

from functools import reduce
print(reduce(lambda a, b: a * b, [1, 2, 3, 4]))     # 24
print(reduce(lambda a, b: a + b, [1, 2, 3], 10))    # 16  with initial value
```

`map` and `filter` return lazy iterators; wrap with `list()` to see results. In everyday Python, comprehensions are usually clearer:

```python
[x * x for x in nums]
[x for x in nums if x % 2 == 0]
sum(nums)               # instead of reduce(add, nums)
```

`map` with a named function is still neat (`map(int, input().split())`). `sorted`, `min`, `max` take `key=`; `any`/`all` take iterables.

Compose functions:

```python
def compose(*funcs):
    def run(x):
        for f in reversed(funcs):
            x = f(x)
        return x
    return run

inc_then_double = compose(lambda x: x * 2, lambda x: x + 1)
print(inc_then_double(3))     # 8
```

---

## 13. Recursion and Its Limits

A recursive function calls itself. It needs a **base case** and progress toward it.

```python
def factorial(n):
    if n <= 1:                 # base case
        return 1
    return n * factorial(n - 1)

print(factorial(5))            # 120
```

Python has a **recursion limit** (default 1000 frames; `sys.getrecursionlimit()` returned 1000 locally). Exceeding it raises `RecursionError: maximum recursion depth exceeded`.

```python
def r(n): return r(n + 1)
# r(0) -> RecursionError   (real output)
```

- CPython does **not** do tail-call optimization. Deep recursion (long lists, deep graphs) should be rewritten with a loop and an explicit stack.
- `sys.setrecursionlimit(n)` raises the limit but can crash the interpreter with a real C stack overflow; use sparingly.
- Naive recursion that recomputes sub-problems is exponential. Cache results:

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

print(fib(80))          # 23416728348467685
print(fib.cache_info()) # CacheInfo(hits=78, misses=81, maxsize=None, currsize=81)
```

Recursion fits trees and nested structures well: walking directories, JSON, ASTs, `yield from` for generators:

```python
def walk(node):
    yield node["name"]
    for child in node.get("children", []):
        yield from walk(child)
```

Python 3.12 and later no longer count pure-Python-to-Python calls against the C stack, but the recursion limit still applies to Python frames.

---

## 14. Docstrings and Annotations

### Docstrings

A string literal as the first statement documents the function, available as `__doc__` and in `help()`. Use triple quotes and describe purpose, arguments, return value and raised exceptions.

```python
def fetch_user(user_id: int, *, include_posts: bool = False) -> dict:
    """Return the user record.

    Args:
        user_id: Database id of the user.
        include_posts: Also load the user's posts.

    Returns:
        A dict with the user's fields.

    Raises:
        LookupError: If the user does not exist.
    """
```

Common styles: Google (above), NumPy, and reStructuredText (Sphinx). Pick one per project. Doctests (`python -m doctest`) can execute `>>>` examples inside docstrings.

### Annotations (type hints)

```python
def add(a: int, b: int = 2) -> int:
    return a + b

def first(items: list[str]) -> str | None:       # list[str] 3.9+, X | Y 3.10+
    return items[0] if items else None

from collections.abc import Callable, Iterable
def apply(fn: Callable[[int], int], xs: Iterable[int]) -> list[int]:
    return [fn(x) for x in xs]
```

- Annotations are stored in `__annotations__` and **not enforced** by the interpreter.
- Static checkers (mypy, pyright) read them; FastAPI and Pydantic use them at run time to validate input.
- `from __future__ import annotations` stores annotations as strings (lazy), which helps with forward references. Python 3.14 evaluates annotations lazily by default (PEP 649).
- Python 3.12 adds generic function syntax (unverified locally):

```python
def first_item[T](items: list[T]) -> T:
    return items[0]
```

Use `-> None` for functions that return nothing, `-> NoReturn` for those that never return normally.

---

## 15. functools: partial, lru_cache and More

```python
from functools import partial, lru_cache, cache, reduce, wraps, cached_property, singledispatch
```

**partial** fixes some arguments of a function, producing a new callable:

```python
int_from_binary = partial(int, base=2)
print(int_from_binary("101"))      # 5   (real output)

power = lambda base, exp: base ** exp
square = partial(power, exp=2)
```

Great for callbacks that need extra context, and as a clean alternative to late-binding lambdas.

**lru_cache / cache** memoize pure functions (arguments must be hashable):

```python
@lru_cache(maxsize=128)
def expensive(n): ...

expensive.cache_info()
expensive.cache_clear()
```

`functools.cache` (3.9+) is an unbounded `lru_cache`. Do not cache functions with side effects or ones that depend on changing external state (database rows, time).

**cached_property** computes an instance attribute once on first access. **singledispatch** gives overloading by argument type. **wraps** preserves metadata in decorators (next section). **reduce** folds a sequence to a value.

Related module: `operator` provides function forms of operators (`operator.add`, `mul`, `itemgetter`, `attrgetter`).

---

## 16. Decorators Introduction

A **decorator** is a function that takes a function and returns a (usually wrapped) function. The `@` syntax is shorthand:

```python
@decorator
def f(): ...

# is exactly
def f(): ...
f = decorator(f)
```

A timing decorator:

```python
import time
from functools import wraps

def timer(func):
    @wraps(func)                       # copy __name__, __doc__, etc.
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        try:
            return func(*args, **kwargs)
        finally:
            elapsed = time.perf_counter() - start
            print(f"{func.__name__} took {elapsed:.4f}s")
    return wrapper

@timer
def slow():
    """Sleep a bit."""
    time.sleep(0.1)

slow()
print(slow.__name__, slow.__doc__)     # slow Sleep a bit.
```

Without `@wraps` the wrapper would report its own name (`wrapper`) and lose the docstring (verified: with `@wraps`, `hello.__name__` is `hello`).

Decorators with arguments need one more layer:

```python
def retry(times):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, times + 1):
                try:
                    return func(*args, **kwargs)
                except Exception:
                    if attempt == times:
                        raise
        return wrapper
    return decorator

@retry(times=3)
def flaky(): ...
```

Stacking applies bottom-up: `@a @b def f` means `f = a(b(f))`.

Web relevance: route registration (`@app.get("/")`), authentication checks (`@login_required`), caching, rate limiting and dependency injection are all decorators. Built-in ones: `@staticmethod`, `@classmethod`, `@property`, `@dataclass`. Class-based decorators and decorators on classes are covered in the OOP notes.

---

## 17. Generators Introduction

A function containing `yield` is a **generator function**. Calling it returns a generator (an iterator) that runs lazily, pausing at each `yield` and resuming on the next `next()`.

```python
def countdown(n):
    while n > 0:
        yield n
        n -= 1

for x in countdown(3):
    print(x)            # 3 2 1

g = countdown(2)
print(next(g), next(g))     # 2 1
# next(g) again raises StopIteration
```

Why generators:

- **Memory**: process a huge file or endless stream without loading it.
- **Pipelines**: chain lazy steps.

```python
def read_lines(path):
    with open(path, encoding="utf-8") as f:
        for line in f:
            yield line.rstrip("\n")

def only_errors(lines):
    return (l for l in lines if "ERROR" in l)

# for line in only_errors(read_lines("app.log")): print(line)
```

- `yield from other` delegates to a sub-iterator.
- A generator can receive values with `send()` (a coroutine pattern):

```python
def echo():
    x = yield 1
    yield x

g = echo()
print(next(g), g.send("hi"))     # 1 hi    (real output)
```

- Generators are single-use: after exhaustion you must call the function again.
- `return value` inside a generator becomes the `StopIteration` value.
- `async def` with `yield` creates asynchronous generators (used with `async for`; covered with `asyncio`).
- Frameworks stream responses (large downloads, server-sent events) using generators.

Generator expression: `(x * x for x in range(10**6))`.

---

## 18. Best Practices

- **One job per function**; keep them short and named with verbs (`calculate_tax`, `send_email`).
- Use **keyword-only** arguments for flags and options; avoid more than 4 to 5 parameters (group them in a dataclass).
- Never use mutable default arguments.
- Prefer **pure functions** (same input gives same output, no side effects): they are easy to test and cache.
- **Type-annotate** public functions and write docstrings.
- Return early (guard clauses) to avoid deep nesting.
- Avoid `global`; pass data explicitly or use classes.
- Do not catch broad `Exception` silently; handle specific errors or let them propagate.
- Raise exceptions for errors rather than returning `None`/`-1` codes unless absence is an expected result.
- Prefer comprehensions and `sum`/`any`/`all` over `map`/`filter`/`reduce` with lambdas.
- Use `functools.wraps` in every decorator.
- Do not rely on recursion for unbounded depth.
- Test functions in isolation with `pytest`.

A small well-formed example:

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Page:
    number: int = 1
    size: int = 20

def paginate(items: list, page: Page = Page()) -> list:
    """Return the slice of `items` for the requested page."""
    start = (page.number - 1) * page.size
    return items[start:start + page.size]

print(paginate(list(range(100)), Page(number=2, size=5)))   # [5, 6, 7, 8, 9]
```

---

## Quick Cheat Sheet

```python
def f(a, b=1, /, c=2, *args, d, e=3, **kwargs) -> int:
    """Docstring."""
    return a

f(1, 2, 3, d=4)             # call
f(*seq, **mapping)          # unpack at call site
global x / nonlocal y       # rebind outer names
lambda x: x * 2             # anonymous, single expression
map(fn, xs); filter(fn, xs); sorted(xs, key=fn); reduce(fn, xs, init)
partial(fn, 1, k=2)         # pre-fill arguments
@lru_cache(maxsize=None)    # memoize (or @cache in 3.9+)
@wraps(func)                # inside decorators
def gen(): yield x          # generator; yield from it2
```

| Topic | Remember |
|---|---|
| Defaults | Evaluated once at definition; use `None` for mutables |
| Scope | LEGB; assignment makes a name local |
| Closure | Captures variables (late binding) |
| `*args` / `**kwargs` | Tuple / dict of extras |
| `/` and `*` | Positional-only before, keyword-only after |
| Recursion | Limit 1000 by default, no tail-call optimization |
| Hints | Not enforced at run time |
| Generator | Lazy, single use |

---

## Practice Questions

**1. What does this print and why?**

```python
def add(item, bucket=[]):
    bucket.append(item)
    return bucket
print(add(1), add(2))
```

<details><summary>Answer</summary>

`[1, 2] [1, 2]`. The default list is created once at function definition and shared by every call that omits `bucket`; both calls return the same list object, which holds both items by the time `print` shows it. Use `bucket=None` and create a new list inside the function.

</details>

**2. Explain LEGB and give an example that raises `UnboundLocalError`.**

<details><summary>Answer</summary>

Names are looked up in Local, Enclosing function, Global (module), then Built-in scopes. Because assigning to a name inside a function makes it local to the entire function, `x = 10` followed by `def f(): print(x); x = 1` raises `UnboundLocalError: local variable 'x' referenced before assignment` when `f()` runs, since the local `x` is read before it is assigned.

</details>

**3. What is the difference between `global` and `nonlocal`?**

<details><summary>Answer</summary>

`global name` makes assignments in a function rebind the module-level name. `nonlocal name` makes assignments rebind a variable in the nearest enclosing function scope (it must already exist there). Neither is needed to merely read a variable or mutate an object.

</details>

**4. Given `def f(a, b, /, c, *, d=1)`, which calls are valid: `f(1, 2, 3)`, `f(1, 2, c=3, d=4)`, `f(a=1, b=2, c=3)`, `f(1, 2, 3, 4)`?**

<details><summary>Answer</summary>

The first two are valid. `f(a=1, b=2, c=3)` fails because `a` and `b` are positional-only. `f(1, 2, 3, 4)` fails because `d` is keyword-only and cannot take a fourth positional argument.

</details>

**5. Why does `[lambda: i for i in range(3)]` produce functions that all return 2, and how do you fix it?**

<details><summary>Answer</summary>

The lambdas close over the variable `i`, not its value at creation time (late binding). By the time they are called, `i` is 2. Bind the current value with a default argument, `lambda i=i: i`, or use `functools.partial`.

</details>

**6. What are `*args` and `**kwargs`, and how do the same stars behave in a call?**

<details><summary>Answer</summary>

In a definition `*args` gathers surplus positional arguments into a tuple and `**kwargs` gathers surplus keyword arguments into a dict. In a call, `*seq` unpacks an iterable into positional arguments and `**mapping` unpacks a dict into keyword arguments.

</details>

**7. How would you make a naive recursive Fibonacci fast, and what limits recursion in Python?**

<details><summary>Answer</summary>

Memoize it with `@functools.lru_cache(maxsize=None)` (or `@cache`), reducing exponential time to linear. Recursion depth is limited by `sys.getrecursionlimit()` (1000 by default); exceeding it raises `RecursionError`. CPython does not optimize tail calls, so deep recursion should become an iterative loop.

</details>

**8. Write a decorator that prints how long a function took and preserves the function's metadata.**

<details><summary>Answer</summary>

```python
import time
from functools import wraps

def timer(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        try:
            return func(*args, **kwargs)
        finally:
            print(f"{func.__name__}: {time.perf_counter() - start:.4f}s")
    return wrapper
```

`@wraps(func)` copies `__name__`, `__doc__` and other attributes onto `wrapper`.

</details>

**9. What is the difference between returning a list and yielding values from a generator?**

<details><summary>Answer</summary>

A function that returns a list builds all items in memory before returning. A generator function yields items lazily, one per `next()`, so memory use stays constant and work for later items is not done unless needed. Generators are single-use iterators and cannot be indexed or measured with `len`.

</details>

**10. Are type annotations checked when the function runs? What reads them?**

<details><summary>Answer</summary>

No, the interpreter stores them in `__annotations__` but does not enforce them (`add("a", "b")` still runs). Static type checkers such as mypy and pyright read them before run time, and libraries such as Pydantic and FastAPI read them at run time to validate and convert data.

</details>
