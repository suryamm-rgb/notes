# Python Iterators, Generators, Context Managers and Decorators

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Iterables and Iterators](#1-iterables-and-iterators)
2. [The Iterator Protocol](#2-the-iterator-protocol)
3. [Generators and yield](#3-generators-and-yield)
4. [Generator Expressions and Comprehensions](#4-generator-expressions-and-comprehensions)
5. [send, throw, close and yield from](#5-send-throw-close-and-yield-from)
6. [Generator Pipelines](#6-generator-pipelines)
7. [itertools in Depth](#7-itertools-in-depth)
8. [Lazy Evaluation and Memory](#8-lazy-evaluation-and-memory)
9. [Context Managers: The with Statement](#9-context-managers-the-with-statement)
10. [contextlib: contextmanager, suppress, closing, redirect](#10-contextlib-contextmanager-suppress-closing-redirect)
11. [ExitStack and Async Context Managers](#11-exitstack-and-async-context-managers)
12. [Functions as Objects and Closures](#12-functions-as-objects-and-closures)
13. [Decorators: The Basics](#13-decorators-the-basics)
14. [Decorators with Arguments and functools.wraps](#14-decorators-with-arguments-and-functoolswraps)
15. [Class Decorators, Class-Based Decorators and Stacking](#15-class-decorators-class-based-decorators-and-stacking)
16. [Caching: lru_cache, cache and cached_property](#16-caching-lru_cache-cache-and-cached_property)
17. [Real-World Decorators: Timing, Retry, Auth, Rate Limiting](#17-real-world-decorators-timing-retry-auth-rate-limiting)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. Iterables and Iterators

Two related but different ideas sit behind every `for` loop:

- An **iterable** is anything you can loop over: lists, tuples, strings, dicts, sets, files, ranges, generators. Technically an object with an `__iter__` method (or a `__getitem__` that accepts 0, 1, 2...).
- An **iterator** is the object that actually produces values one at a time and remembers where it is. It has `__next__` and its `__iter__` returns itself.

```python
nums = [10, 20, 30]          # iterable (a list), not an iterator
it = iter(nums)              # ask the iterable for an iterator
print(next(it))              # 10
print(next(it))              # 20
print(next(it))              # 30
next(it)                     # StopIteration  (no more items)
```

A `for` loop is shorthand for this:

```python
it = iter(nums)
while True:
    try:
        x = next(it)
    except StopIteration:
        break
    print(x)
```

Key differences:

| | Iterable | Iterator |
|---|---|---|
| Has `__iter__` | yes | yes (returns `self`) |
| Has `__next__` | no | yes |
| Reusable | yes (each `iter()` gives a fresh iterator) | no, it is **exhausted** after one pass |
| Examples | list, str, dict, range, file objects (file objects are their own iterators) | `iter(list)`, generators, `map`, `filter`, `zip`, `enumerate`, `open()` |

Exhaustion is a classic gotcha:

```python
gen = (x * x for x in range(3))
print(list(gen))    # [0, 1, 4]
print(list(gen))    # []   already consumed
```

Many built-ins accept any iterable: `list()`, `sum()`, `sorted()`, `max()`, `set()`, `dict()`, `" ".join(...)`, `any()`, `all()`, tuple unpacking, the `*` operator.

---

## 2. The Iterator Protocol

To make your own class iterable you implement the protocol. Verified example:

```python
class CountDown:
    def __init__(self, n):
        self.n = n

    def __iter__(self):
        return self              # an iterator returns itself

    def __next__(self):
        if self.n <= 0:
            raise StopIteration
        self.n -= 1
        return self.n + 1

print(list(CountDown(3)))        # [3, 2, 1]
```

This class is a one-shot iterator. For a **reusable iterable**, keep the state in a separate iterator that `__iter__` creates each time:

```python
class Playlist:
    def __init__(self, songs):
        self.songs = songs

    def __iter__(self):                 # fresh iterator per loop
        return iter(self.songs)         # or write a generator method (next section)

p = Playlist(["a", "b"])
list(p), list(p)                        # (['a', 'b'], ['a', 'b'])
```

Notes:

- `StopIteration` ends the loop silently. A `for` loop catches it for you.
- `next(it, default)` returns `default` instead of raising: `next(iter([]), None)` gives `None`. It is the idiomatic "first match or None": `next((u for u in users if u.id == 5), None)`.
- Two-argument `iter(callable, sentinel)` calls the callable until it returns the sentinel: `for chunk in iter(lambda: f.read(8192), b""):`.
- The old sequence protocol (`__getitem__` with ints from 0 until `IndexError`) still makes an object iterable.
- `collections.abc.Iterable` and `Iterator` can be used with `isinstance` and type hints (`Iterator[int]`, `Iterable[str]`).
- Async equivalents: `__aiter__` / `__anext__` with `async for` (file 12).

---

## 3. Generators and yield

Writing the class above is tedious. A **generator function** does the same with a few lines: any function containing `yield` returns a generator object (an iterator) instead of running immediately.

```python
def countdown(n):
    while n > 0:
        yield n          # pause here, hand a value to the caller
        n -= 1           # resume here on the next request

print(list(countdown(3)))      # [3, 2, 1]
```

How execution flows:

```python
def demo():
    print("start")
    yield 1
    print("middle")
    yield 2
    print("end")

g = demo()          # nothing printed: the body has not started
next(g)             # prints "start", returns 1
next(g)             # prints "middle", returns 2
next(g)             # prints "end", raises StopIteration
```

The function's local variables and position are frozen at each `yield` and restored on resume. When the function returns (or falls off the end) the generator raises `StopIteration`. A `return value` inside a generator puts `value` into `StopIteration.value` (used by `yield from`).

### A generator method makes a class iterable

```python
class Tree:
    def __init__(self, value, children=()):
        self.value, self.children = value, list(children)

    def __iter__(self):                 # depth-first traversal
        yield self.value
        for child in self.children:
            yield from child            # delegate to the child's __iter__

t = Tree(1, [Tree(2, [Tree(3)]), Tree(4)])
print(list(t))                           # [1, 2, 3, 4]
```

### Infinite generators

Because values are produced on demand, a generator can be infinite as long as consumers stop:

```python
def naturals():
    n = 0
    while True:
        yield n
        n += 1

from itertools import islice
list(islice(naturals(), 5))      # [0, 1, 2, 3, 4]
```

### Reading a big file lazily

```python
def read_chunks(path, size=1024 * 1024):
    with open(path, "rb") as f:
        while chunk := f.read(size):
            yield chunk
```

The `with` block inside the generator keeps the file open until the generator is exhausted or closed (see `close()` below).

### Common mistakes

- Forgetting that calling a generator function does not execute it; errors inside show up only on first `next`.
- Using a generator twice (it is exhausted).
- `return` with a value in a generator is allowed (3.3+) but the value is not returned to a `for` loop.
- Raising `StopIteration` manually inside a generator becomes `RuntimeError` (PEP 479, 3.7); just `return`.
- `len()` and indexing do not work on generators; convert to `list` (loses laziness) when needed.

---

## 4. Generator Expressions and Comprehensions

A **generator expression** looks like a list comprehension with parentheses and is lazy:

```python
squares_list = [x * x for x in range(1_000_000)]      # builds a list now
squares_gen = (x * x for x in range(1_000_000))       # computes values on demand
```

Verified size comparison for 10,000 numbers:

```python
import sys
sys.getsizeof([i for i in range(10000)])    # 85176 bytes
sys.getsizeof(i for i in range(10000))      # 112 bytes  (does not depend on the count)
```

(`getsizeof` counts only the container, not the ints inside, but the point stands.)

When the generator expression is the sole argument you may drop the extra parentheses:

```python
total = sum(x * x for x in range(10))
any(u.is_admin for u in users)          # short-circuits: stops at the first True
", ".join(str(n) for n in nums)
max(len(w) for w in words)
```

Other comprehensions build collections immediately:

```python
[x for x in data if x > 0]                 # list
{x % 3 for x in data}                      # set
{k: v for k, v in pairs if v}              # dict
```

| Form | Result | Lazy? |
|---|---|---|
| `[... for ...]` | list | no |
| `{... for ...}` | set | no |
| `{k: v for ...}` | dict | no |
| `(... for ...)` | generator | yes |

Use a list when you need to iterate several times, index, or measure length; use a generator when you iterate once over something large. Do not write comprehensions with side effects, and avoid deeply nested ones; a `for` loop or a generator function is clearer.

---

## 5. send, throw, close and yield from

Generators are also coroutines: they can receive values.

### send

`yield` is an expression. `g.send(value)` resumes the generator and makes the paused `yield` evaluate to `value`.

```python
def running_total():
    total = 0
    while True:
        x = yield total          # yields the total, receives the next number
        if x is None:
            break
        total += x

g = running_total()
next(g)               # prime the generator: run to the first yield (returns 0)
print(g.send(5))      # 5
print(g.send(10))     # 15
```

(Verified.) A generator must be **primed** with `next(g)` (or `g.send(None)`) before sending a real value. This is the mechanism that early `asyncio` coroutines were built on, before `async/await`.

### throw and close

```python
g.throw(ValueError("bad input"))   # raises the exception at the paused yield
g.close()                          # raises GeneratorExit at the yield, for cleanup
```

Cleanup in generators uses `try/finally`:

```python
def reader(path):
    f = open(path, encoding="utf-8")
    try:
        for line in f:
            yield line
    finally:
        f.close()            # runs on exhaustion, close(), or garbage collection
```

Do not `yield` inside a `finally` triggered by `GeneratorExit`; it raises `RuntimeError`.

### yield from

`yield from iterable` delegates to a sub-iterator: it yields each of its values, forwards `send`/`throw`, and evaluates to the sub-generator's `return` value.

```python
def flatten(xs):
    for x in xs:
        if isinstance(x, list):
            yield from flatten(x)       # recursion
        else:
            yield x

print(list(flatten([1, [2, [3]], 4])))   # [1, 2, 3, 4]   (verified)

def inner():
    yield 1
    return "done"

def outer():
    result = yield from inner()          # result == "done"
    yield f"inner said {result}"
```

`yield from` is shorter and faster than `for x in sub: yield x` and handles two-way communication.

---

## 6. Generator Pipelines

Chain small generators so that each item flows through all stages one at a time. Memory stays constant and each stage is easy to test.

```python
import json

def read_lines(path):
    with open(path, encoding="utf-8") as f:
        yield from f

def parse_json(lines):
    for line in lines:
        line = line.strip()
        if line:
            yield json.loads(line)

def only_errors(records):
    for rec in records:
        if rec.get("level") == "ERROR":
            yield rec

def take(n, iterable):
    for i, item in enumerate(iterable):
        if i >= n:
            return
        yield item

pipeline = take(10, only_errors(parse_json(read_lines("app.jsonl"))))
for rec in pipeline:
    print(rec["msg"])
```

Reading is lazy: if only 10 error records are needed, the file is read only as far as needed.

Another everyday use is **pagination**: wrap a paginated API in a generator so callers just loop.

```python
import httpx

def fetch_all_users(base_url):
    page = 1
    while True:
        data = httpx.get(f"{base_url}/users", params={"page": page}, timeout=10).json()
        if not data["items"]:
            return
        yield from data["items"]
        page += 1
```

And batching (itertools has `batched` in 3.12):

```python
def chunked(iterable, size):
    it = iter(iterable)
    while batch := list(islice(it, size)):
        yield batch
```

Use it for bulk database inserts: `for batch in chunked(rows, 1000): insert_many(batch)`.

---

## 7. itertools in Depth

`itertools` provides fast building blocks that return iterators. All outputs below were run on Python 3.9 unless marked.

### Infinite iterators

```python
from itertools import count, cycle, repeat

list(islice(count(10, 5), 3))     # [10, 15, 20]
cycle("ab")                       # a b a b a b ... (remembers elements)
list(repeat("x", 2))              # ['x', 'x']
```

### Terminating iterators

| Function | Purpose | Example |
|---|---|---|
| `chain(a, b)` | concatenate iterables | `list(chain([1], [2]))` -> `[1, 2]` |
| `chain.from_iterable(xs)` | flatten one level | `list(chain.from_iterable([[1], [2, 3]]))` -> `[1, 2, 3]` |
| `islice(it, stop)` / `islice(it, start, stop, step)` | slice any iterator | `list(islice(count(), 3))` |
| `takewhile(pred, it)` | take while true | `[1, 2]` for `x < 3` on `[1,2,3,1]` |
| `dropwhile(pred, it)` | skip while true | `[3, 1]` |
| `filterfalse(pred, it)` | opposite of `filter` | |
| `compress(data, selectors)` | filter by a parallel list | `list(compress("abc", [1,0,1]))` -> `['a', 'c']` |
| `accumulate(it, func)` | running totals | `list(accumulate([1,2,3,4]))` -> `[1, 3, 6, 10]` |
| `starmap(f, it)` | `f(*args)` per item | `list(starmap(pow, [(2,3),(3,2)]))` -> `[8, 9]` |
| `zip_longest(a, b, fillvalue=)` | zip to the longest | `[('a','x'),('b','y'),('-','z')]` |
| `pairwise(it)` (3.10) | overlapping pairs | `pairwise("abc")` -> `ab, bc` |
| `batched(it, n)` (3.12) | tuples of size n | `batched(range(5), 2)` -> `(0,1) (2,3) (4,)` |
| `tee(it, n)` | n independent copies | |

```python
from itertools import takewhile, dropwhile, tee
list(takewhile(lambda x: x < 3, [1, 2, 3, 1]))    # [1, 2]
list(dropwhile(lambda x: x < 3, [1, 2, 3, 1]))    # [3, 1]
a, b = tee([1, 2, 3])
list(a), list(b)                                  # ([1, 2, 3], [1, 2, 3])
```

`tee` buffers items, so advancing one copy far ahead of the others uses memory; and the original iterator must not be used after teeing.

### groupby

`groupby(iterable, key)` groups **consecutive** items with the same key. Sort first if the data is not already ordered by that key.

```python
from itertools import groupby
print([(k, list(v)) for k, v in groupby("aabbbc")])
# [('a', ['a', 'a']), ('b', ['b', 'b', 'b']), ('c', ['c'])]

orders = sorted(orders, key=lambda o: o["customer"])
for customer, group in groupby(orders, key=lambda o: o["customer"]):
    print(customer, sum(o["total"] for o in group))
```

Each group is a live iterator over the shared source: consume it (or turn it into a list) before moving to the next key.

### Combinatorics

```python
from itertools import product, permutations, combinations, combinations_with_replacement

list(product("ab", [1, 2]))            # [('a',1), ('a',2), ('b',1), ('b',2)]
list(permutations("abc", 2))[:3]       # [('a','b'), ('a','c'), ('b','a')]
list(combinations("abc", 2))           # [('a','b'), ('a','c'), ('b','c')]
```

The counts grow explosively (`permutations` of 20 items is 20! sequences). They are lazy, so only iterate as far as needed.

### Practical examples

```python
# Flatten a list of lists
list(chain.from_iterable(rows))

# All combinations of test parameters
for browser, os_name, locale in product(browsers, systems, locales): ...

# First n items of any iterable (even infinite)
top = list(islice(generator, n))

# Compare consecutive values
deltas = [b - a for a, b in pairwise(prices)]        # 3.10+

# Round-robin recipe, grouping recipes: see the "Recipes" section of the itertools docs
```

The third-party `more-itertools` package adds `chunked`, `windowed`, `flatten`, `unique_everseen`, `first` and many more.

---

## 8. Lazy Evaluation and Memory

**Lazy evaluation** means computing a value only when it is needed. Iterators and generators are Python's tool for it.

| Eager | Lazy |
|---|---|
| `list(range(10**9))` (huge) | `range(10**9)` (constant memory; range itself is lazy) |
| `[f(x) for x in data]` | `map(f, data)` / `(f(x) for x in data)` |
| `open(p).readlines()` | `for line in open(p)` |
| `os.listdir()` | `os.scandir()` / `Path.iterdir()` |
| `dict.keys()` copy (Python 2) | dict views in Python 3 |

Benefits: constant memory, faster time to first result, early exit (`any`, `next`, `islice`), and the ability to model infinite streams.

Trade-offs and gotchas:

- Lazy objects hold references to their source and **late-binding** closures: `[lambda: i for i in range(3)]` all return 2. Fix with a default argument (`lambda i=i: i`).
- Errors surface when consumed, far from where the pipeline was built.
- A lazy object depending on state that changes (a DB cursor, a closed file or a request-scoped session) breaks if consumed later. Returning a generator from a function that closes a resource in a `with` block is a typical bug:

```python
def rows():
    with sqlite3.connect("app.db") as con:       # connection may be closed...
        return con.execute("SELECT * FROM t")    # ...before rows are fetched
# Fix: make rows() a generator (yield from) so the with block stays open while iterating
```

- Generators cannot be pickled, restarted or rewound. Recreate them or use `tee` / a list.
- In web apps return streaming responses from generators (`StreamingResponse(gen())`), but make sure resources the generator uses live as long as the response streams.
- Profile before optimizing: for small data a list is simpler and often faster.

---

## 9. Context Managers: The with Statement

A **context manager** guarantees setup and cleanup around a block, even when exceptions occur.

```python
with open("data.txt", encoding="utf-8") as f:
    text = f.read()
# f is closed here, even if read() raised
```

The protocol: `with expr as name:` evaluates `expr`, calls `__enter__()` (its return value becomes `name`), runs the block, then calls `__exit__(exc_type, exc, traceback)`.

```python
import time

class Timer:
    def __enter__(self):
        self.start = time.perf_counter()
        return self                                  # bound to the "as" name

    def __exit__(self, exc_type, exc, tb):
        self.elapsed = time.perf_counter() - self.start
        print(f"took {self.elapsed:.3f}s")
        return False                                 # False/None: let exceptions propagate

with Timer() as t:
    sum(range(1_000_000))
```

Exception behavior:

- If the block raises, `__exit__` receives the exception details. Returning a **truthy** value suppresses the exception; returning `None`/`False` lets it continue. Suppress only deliberately.
- `__exit__` itself runs even for `return`, `break`, `continue` in the block.
- Several managers in one statement are fine, and parenthesized form is official from Python 3.10:

```python
with open("in.txt") as src, open("out.txt", "w") as dst:
    dst.write(src.read())

with (
    open("in.txt") as src,          # 3.10+
    open("out.txt", "w") as dst,
):
    ...
```

Everyday context managers: files, `threading.Lock`, `sqlite3` connections (transaction scope), `tempfile.TemporaryDirectory`, `decimal.localcontext`, `unittest.mock.patch`, `pytest.raises`, database sessions, `httpx.Client`, `zipfile.ZipFile`.

A database transaction manager:

```python
class Transaction:
    def __init__(self, conn):
        self.conn = conn
    def __enter__(self):
        return self.conn
    def __exit__(self, exc_type, exc, tb):
        if exc_type is None:
            self.conn.commit()
        else:
            self.conn.rollback()
        return False        # exception still propagates after rollback
```

---

## 10. contextlib: contextmanager, suppress, closing, redirect

### @contextmanager

Writing a class is verbose. `contextlib.contextmanager` turns a generator with **one** `yield` into a context manager. Code before `yield` is `__enter__`; code after is `__exit__`; the yielded value is the `as` target.

```python
from contextlib import contextmanager

@contextmanager
def cm():
    print("enter")
    try:
        yield 1
    finally:
        print("exit")

with cm() as v:
    print(v)
# enter
# 1
# exit            (verified output)
```

Crucial detail: if the block raises, the exception is thrown **into the generator at the yield**. Without `try/finally` (or `try/except`) the cleanup code after `yield` would be skipped. So always wrap `yield` in `try/finally` when cleanup must happen.

```python
@contextmanager
def temporary_env(**changes):
    import os
    old = {k: os.environ.get(k) for k in changes}
    os.environ.update(changes)
    try:
        yield
    finally:
        for k, v in old.items():
            if v is None:
                os.environ.pop(k, None)
            else:
                os.environ[k] = v

with temporary_env(DEBUG="1"):
    ...
```

A context manager created with `@contextmanager` can also be used as a **decorator** (`ContextDecorator`).

### Other helpers

| Tool | Purpose |
|---|---|
| `contextlib.suppress(*excs)` | ignore listed exceptions: `with suppress(FileNotFoundError): os.remove(p)` |
| `contextlib.closing(obj)` | call `obj.close()` on exit (for objects with `close()` but no `__exit__`) |
| `contextlib.redirect_stdout(f)` / `redirect_stderr` | capture prints into a file or `io.StringIO` |
| `contextlib.nullcontext(x)` | a do-nothing manager; useful for optional contexts: `with (lock or nullcontext()):` |
| `contextlib.chdir(path)` (3.11) | temporarily change directory |
| `contextlib.aclosing` (3.10) | async version of `closing` (for async generators) |
| `contextlib.ExitStack` | dynamic number of managers (next section) |

```python
import io
from contextlib import redirect_stdout

buf = io.StringIO()
with redirect_stdout(buf):
    print("captured")
print(repr(buf.getvalue()))     # 'captured\n'
```

Real example: a database session scope used by a web handler:

```python
@contextmanager
def session_scope(factory):
    session = factory()
    try:
        yield session
        session.commit()
    except Exception:
        session.rollback()
        raise
    finally:
        session.close()
```

FastAPI's `Depends` with `yield` uses exactly this generator pattern: code after the `yield` runs after the response.

---

## 11. ExitStack and Async Context Managers

### ExitStack

`ExitStack` manages a **variable** number of context managers or callbacks and unwinds them in reverse order (LIFO), even when some fail to enter.

```python
from contextlib import ExitStack

with ExitStack() as stack:
    files = [stack.enter_context(open(p, encoding="utf-8")) for p in paths]
    # all files closed on exit, even if opening the third one raised
    data = [f.read() for f in files]

with ExitStack() as stack:
    stack.callback(print, "cb1")         # register arbitrary cleanup
    stack.callback(print, "cb2")
# prints cb2 then cb1 (verified): last registered runs first
```

Useful features: `stack.push(exit_fn)`, `stack.pop_all()` (transfer ownership: acquire resources in a constructor and keep them if setup succeeded), and conditional entering (`if debug: stack.enter_context(profiler())`).

### Async context managers

For I/O resources in `async` code, `__aenter__` / `__aexit__` can `await` (opening a connection, acquiring a lock):

```python
import asyncio
from contextlib import asynccontextmanager

class AsyncTimer:
    async def __aenter__(self):
        self.t = asyncio.get_running_loop().time()
        return self
    async def __aexit__(self, exc_type, exc, tb):
        print("elapsed", asyncio.get_running_loop().time() - self.t)

@asynccontextmanager
async def db_connection(dsn):
    conn = await connect(dsn)        # hypothetical async driver
    try:
        yield conn
    finally:
        await conn.close()

async def main():
    async with AsyncTimer():
        await asyncio.sleep(0.1)
    async with db_connection("postgresql://...") as conn:
        await conn.execute("SELECT 1")
```

`async with` is only valid inside `async def`. `contextlib.AsyncExitStack` is the async version of `ExitStack`. Examples in the wild: `async with httpx.AsyncClient()`, `async with session.begin()` (SQLAlchemy async), `async with asyncio.timeout(5)` (3.11), `async with asyncio.TaskGroup()` (3.11), `async with lock:`.

FastAPI's modern `lifespan` parameter is an async context manager: code before `yield` runs at application startup (create pools), code after at shutdown.

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.pool = await create_pool()     # startup
    yield
    await app.state.pool.close()             # shutdown

app = FastAPI(lifespan=lifespan)
```

---

## 12. Functions as Objects and Closures

Decorators rest on three facts about Python functions.

**1. Functions are first-class objects**: assign them, pass them, return them, store them in dicts.

```python
def greet(name): return f"Hi {name}"
f = greet
handlers = {"greet": greet}
def apply(fn, value): return fn(value)
apply(greet, "Ann")
```

**2. Functions can be defined inside functions** and return other functions.

**3. Closures**: an inner function remembers variables of the enclosing function even after it has returned.

```python
def make_multiplier(n):
    def multiply(x):
        return x * n          # n is captured from the enclosing scope
    return multiply

double = make_multiplier(2)
double(10)                    # 20
double.__closure__[0].cell_contents   # 2
```

To **rebind** (not just read) an enclosing variable use `nonlocal`:

```python
def counter():
    count = 0
    def inc():
        nonlocal count
        count += 1
        return count
    return inc

c = counter()
c(), c(), c()       # (1, 2, 3)
```

Also useful: `callable(obj)`, functions have attributes (`f.__name__`, `f.__doc__`, `f.__wrapped__`, custom attributes), and `inspect.signature(f)` describes parameters.

---

## 13. Decorators: The Basics

A **decorator** is a callable that takes a function and returns a (usually wrapped) function. The `@` line is syntax sugar:

```python
@decorator
def f(): ...

# is exactly
def f(): ...
f = decorator(f)
```

A minimal timing decorator:

```python
import time

def timed(func):
    def wrapper(*args, **kwargs):               # accept any call signature
        start = time.perf_counter()
        result = func(*args, **kwargs)          # call the original
        print(f"{func.__name__} took {time.perf_counter() - start:.3f}s")
        return result                           # do not forget to return!
    return wrapper

@timed
def slow():
    time.sleep(0.2)
    return 1
```

The pattern is always: outer function receives `func`, inner `wrapper(*args, **kwargs)` runs code before and/or after calling `func`, and the outer returns `wrapper`. Decorators run at **definition time** (when the module is imported), while `wrapper` runs at **call time**.

What decorators are good for: cross-cutting concerns that you do not want mixed into the business logic: logging, timing, caching, authentication, retries, validation, registration (`@app.route`, `@pytest.fixture`, `@app.get`).

A registration decorator does not wrap at all; it records the function and returns it unchanged:

```python
COMMANDS = {}

def command(name):
    def register(func):
        COMMANDS[name] = func
        return func                  # same function back
    return register

@command("hello")
def hello(): print("hello")

COMMANDS["hello"]()
```

This is how web frameworks implement `@app.get("/users")`.

---

## 14. Decorators with Arguments and functools.wraps

### The metadata problem and functools.wraps

A plain wrapper hides the original function's name and docstring:

```python
@timed
def slow():
    "Sleep a bit."
slow.__name__      # 'wrapper'   (wrong)
slow.__doc__       # None
```

This breaks debugging, documentation tools, introspection and frameworks (FastAPI reads signatures; Flask uses function names as endpoint names, so two decorated views both named `wrapper` raise "endpoint function mapping" errors). Fix it with `functools.wraps`, which copies `__name__`, `__doc__`, `__module__`, `__annotations__`, updates `__dict__` and sets `__wrapped__`:

```python
import functools, time

def timed(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        try:
            return func(*args, **kwargs)
        finally:
            print(f"{func.__name__} took {time.perf_counter() - start:.3f}s")
    return wrapper

@timed
def slow():
    "doc"
    return 1

print(slow.__name__, slow.__doc__, slow())
# slow doc 1     (verified; the timing line is printed first)
```

Always use `@functools.wraps(func)` in decorators you write.

### Decorators that take arguments

`@repeat(3)` means "call `repeat(3)`, then apply the result as the decorator". So you need **three** nested levels: the factory takes the arguments, returns the real decorator, which returns the wrapper.

```python
import functools

def repeat(n):                                  # 1. factory: receives decorator arguments
    def decorator(func):                        # 2. decorator: receives the function
        @functools.wraps(func)
        def wrapper(*args, **kwargs):           # 3. wrapper: receives the call
            result = None
            for _ in range(n):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator

@repeat(2)
def hi():
    print("hi")

hi()      # hi
          # hi     (verified)
```

### Optional arguments: decorator usable with and without parentheses

```python
def log(func=None, *, level="INFO"):
    def decorator(f):
        @functools.wraps(f)
        def wrapper(*args, **kwargs):
            print(f"[{level}] calling {f.__name__}")
            return f(*args, **kwargs)
        return wrapper
    if func is not None:          # used as @log
        return decorator(func)
    return decorator              # used as @log(level="DEBUG")

@log
def a(): ...
@log(level="DEBUG")
def b(): ...
```

### Preserving types

Typed decorators use `ParamSpec` and `TypeVar` (3.10, or 3.12 syntax) so that type checkers keep the wrapped function's signature:

```python
from typing import Callable, ParamSpec, TypeVar
import functools

P = ParamSpec("P")
R = TypeVar("R")

def timed(func: Callable[P, R]) -> Callable[P, R]:
    @functools.wraps(func)
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
        ...
        return func(*args, **kwargs)
    return wrapper
```

### Decorating async functions

A sync wrapper around an `async def` would return the coroutine without awaiting it (timing would measure nothing). Write an async wrapper:

```python
import asyncio, functools, inspect

def timed(func):
    if inspect.iscoroutinefunction(func):
        @functools.wraps(func)
        async def awrapper(*args, **kwargs):
            start = time.perf_counter()
            try:
                return await func(*args, **kwargs)
            finally:
                print(f"{func.__name__}: {time.perf_counter() - start:.3f}s")
        return awrapper
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        try:
            return func(*args, **kwargs)
        finally:
            print(f"{func.__name__}: {time.perf_counter() - start:.3f}s")
    return wrapper
```

### Decorating methods

Because `wrapper(*args, **kwargs)` receives `self` as the first positional argument, a function decorator works on methods unchanged.

---

## 15. Class Decorators, Class-Based Decorators and Stacking

### Decorating a class

A class decorator receives the class and returns a class (usually the same one, modified):

```python
def register(cls):
    REGISTRY[cls.__name__] = cls
    return cls

def add_repr(cls):
    def __repr__(self):
        fields = ", ".join(f"{k}={v!r}" for k, v in vars(self).items())
        return f"{cls.__name__}({fields})"
    cls.__repr__ = __repr__
    return cls

@register
@add_repr
class User:
    def __init__(self, name): self.name = name

print(User("Ann"))     # User(name='Ann')
```

`@dataclass` is itself a class decorator. A singleton decorator:

```python
def singleton(cls):
    instances = {}
    @functools.wraps(cls, updated=())
    def get_instance(*args, **kwargs):
        if cls not in instances:
            instances[cls] = cls(*args, **kwargs)
        return instances[cls]
    return get_instance
```

(The decorated name becomes a function, so `isinstance(x, Config)` stops working; prefer a module-level instance.)

### Class-based decorators

An object with `__call__` can be a decorator and keep state:

```python
class CountCalls:
    def __init__(self, func):
        functools.update_wrapper(self, func)     # like wraps, for instances
        self.func = func
        self.calls = 0

    def __call__(self, *args, **kwargs):
        self.calls += 1
        return self.func(*args, **kwargs)

@CountCalls
def ping(): return "pong"

ping(); ping()
ping.calls         # 2
```

Caveat: a class-based decorator applied to a **method** does not bind `self` automatically (instances are not descriptors unless you implement `__get__`). For methods prefer function decorators.

### Stacking decorators

Decorators apply from the **bottom up** (closest to the function first) and execute from the top down at call time:

```python
@A        # applied last, runs first (outermost)
@B        # applied first, innermost
def z(): ...
# equivalent to z = A(B(z))
```

Verified with wrappers that print their name around the result: `z()` produced `A(B(z))`.

Practical order matters: in a web view, put the route decorator on top, then authentication, then caching:

```python
@app.get("/report")         # registers the already-wrapped function
@require_login
@cache(60)
def report(): ...
```

If `@app.get` were below `@require_login`, the router would register the unprotected function.

### Built-in decorators worth knowing

`@property`, `@classmethod`, `@staticmethod`, `@functools.wraps`, `@functools.lru_cache`, `@functools.cache`, `@functools.cached_property`, `@functools.singledispatch`, `@functools.total_ordering`, `@contextlib.contextmanager`, `@dataclasses.dataclass`, `@abc.abstractmethod`, `@typing.overload`, `@typing.final`, `@enum.unique`, `@atexit.register`, `@pytest.fixture`.

---

## 16. Caching: lru_cache, cache and cached_property

Caching stores the result of expensive calls and returns it for the same inputs (**memoization**).

### functools.lru_cache and cache

```python
import functools

@functools.lru_cache(maxsize=None)      # unbounded here; use e.g. maxsize=128 to keep only the most recent 128 results
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

print(fib(80))             # 23416728348467685
print(fib.cache_info())    # CacheInfo(hits=78, misses=81, maxsize=None, currsize=81)
fib.cache_clear()
```

Both outputs are from a real run. Without caching, `fib(80)` would take astronomically long.

- `functools.cache` (3.9) is `lru_cache(maxsize=None)`: unbounded, simpler, fast. Use it only when the number of distinct inputs is bounded.
- `lru_cache` default `maxsize` is 128. `typed=True` caches `1` and `1.0` separately.
- **Arguments must be hashable** (no lists/dicts). The function should be **pure**: same inputs, same output, no side effects. The cache is per process and not shared between workers.
- Cached results are returned by reference: mutating a returned list mutates the cache.
- There is **no time-based expiry**. For TTLs use `cachetools.TTLCache` or an external cache (Redis).
- On methods, the cache holds a strong reference to `self`, preventing garbage collection (memory leak). Prefer `cached_property`, a module-level cache keyed by id, or cache a helper function.

A typical web use is the settings singleton:

```python
@functools.lru_cache
def get_settings() -> Settings:
    return Settings()            # read env once; FastAPI's documented pattern
```

(`@lru_cache` without parentheses works from 3.8.)

### cached_property

Computes once per instance, stores the result in the instance `__dict__`, and later accesses are plain attribute reads.

```python
from functools import cached_property

class Report:
    def __init__(self, rows):
        self.rows = rows

    @cached_property
    def total(self):
        print("computing")
        return sum(self.rows)

r = Report([1, 2, 3])
print(r.total, r.total)
# computing
# 6 6
```

(The verified run with a stand-in class printed `computing` once, then `42 42`.)

Notes: it needs `__dict__` (does not work with `__slots__` classes lacking one), it is a **non-data descriptor** so deleting the attribute (`del r.total`) forces recomputation, and it is not thread-safe in a strict sense (in 3.12+ the per-property lock was removed; two threads may both compute). Do not use it for values that must change when other attributes change.

### Writing your own cache decorator with TTL

```python
import functools, time

def ttl_cache(seconds):
    def decorator(func):
        store = {}
        @functools.wraps(func)
        def wrapper(*args):
            now = time.monotonic()
            hit = store.get(args)
            if hit and now - hit[1] < seconds:
                return hit[0]
            value = func(*args)
            store[args] = (value, now)
            return value
        wrapper.cache_clear = store.clear
        return wrapper
    return decorator
```

---

## 17. Real-World Decorators: Timing, Retry, Auth, Rate Limiting

### Timing and logging

```python
import functools, logging, time
logger = logging.getLogger(__name__)

def timed(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        try:
            return func(*args, **kwargs)
        finally:
            ms = (time.perf_counter() - start) * 1000
            logger.info("%s took %.1f ms", func.__qualname__, ms)
    return wrapper
```

Use `time.perf_counter()` for measuring durations (monotonic, high resolution), never `time.time()`.

### Retry with exponential backoff

```python
import functools, random, time

def retry(times=3, exceptions=(Exception,), base_delay=0.5, max_delay=10.0):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            attempt = 0
            while True:
                try:
                    return func(*args, **kwargs)
                except exceptions as exc:
                    attempt += 1
                    if attempt >= times:
                        raise                                   # give up, keep the traceback
                    delay = min(max_delay, base_delay * 2 ** (attempt - 1))
                    delay *= random.uniform(0.5, 1.5)           # jitter avoids thundering herd
                    logger.warning("%s failed (%s), retry %d/%d in %.2fs",
                                   func.__name__, exc, attempt, times - 1, delay)
                    time.sleep(delay)
        return wrapper
    return decorator

@retry(times=4, exceptions=(ConnectionError, TimeoutError))
def fetch_profile(user_id): ...
```

Retry only **transient** errors and only **idempotent** operations (a retried POST may charge twice unless you use an idempotency key). For production use `tenacity`, which supports async, stop/wait strategies and callbacks. An async variant awaits `asyncio.sleep` instead of `time.sleep` (never block the event loop).

### Authentication and authorization

```python
import functools
from flask import g, abort            # Flask style

def login_required(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        if getattr(g, "user", None) is None:
            abort(401)
        return func(*args, **kwargs)
    return wrapper

def require_role(*roles):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            user = getattr(g, "user", None)
            if user is None:
                abort(401)
            if user.role not in roles:
                abort(403)
            return func(*args, **kwargs)
        return wrapper
    return decorator

@app.route("/admin")
@login_required
@require_role("admin")
def admin(): ...
```

FastAPI favors dependencies (`Depends(get_current_user)`) over decorators for auth because they integrate with OpenAPI and typing; Django offers `@login_required` and `@permission_required`. Whatever the mechanism, the check must be enforced on the server for every protected route.

### Rate limiting (in-process token bucket)

```python
import functools, threading, time

def rate_limit(calls: int, per: float):
    """Allow at most `calls` per `per` seconds; extra calls raise."""
    def decorator(func):
        lock = threading.Lock()
        stamps: list[float] = []
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            now = time.monotonic()
            with lock:
                while stamps and now - stamps[0] > per:
                    stamps.pop(0)
                if len(stamps) >= calls:
                    raise RuntimeError("rate limit exceeded")
                stamps.append(now)
            return func(*args, **kwargs)
        return wrapper
    return decorator

@rate_limit(calls=5, per=1.0)
def send_sms(number, text): ...
```

This is per process. With several web workers or servers you need a shared store (Redis) or a library such as `slowapi` (FastAPI/Starlette), `Flask-Limiter`, or `django-ratelimit`, keyed by user or IP, returning HTTP 429 with a `Retry-After` header.

### Validation and deprecation

```python
def validate_positive(*names):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            bound = inspect.signature(func).bind(*args, **kwargs)
            for name in names:
                if bound.arguments[name] <= 0:
                    raise ValueError(f"{name} must be positive")
            return func(*args, **kwargs)
        return wrapper
    return decorator
```

(`import inspect` required.) Pydantic's `validate_call` provides production-grade argument validation (file 11).

### Design tips

- Keep decorators small and single-purpose; compose them by stacking.
- Always `functools.wraps`, always pass through `*args, **kwargs`, always return the result.
- Mind async: make the wrapper `async def` when decorating coroutines.
- Avoid hiding important behavior (such as transactions or commits) in decorators; if surprising, make it explicit.
- Test decorated and undecorated behavior; `func.__wrapped__` gives the original.

---

## Quick Cheat Sheet

```python
# iteration
it = iter(xs); next(it); next(it, None)
for chunk in iter(lambda: f.read(8192), b""): ...

# generators
def gen():
    x = yield 1          # send() value arrives here
    yield from other()   # delegate
gexp = (f(x) for x in xs)
g.send(v); g.throw(E); g.close()

# itertools
chain, chain.from_iterable, islice, count, cycle, repeat, accumulate,
groupby (sort first!), product, permutations, combinations, zip_longest,
takewhile, dropwhile, starmap, tee, pairwise (3.10), batched (3.12)

# context managers
class CM:
    def __enter__(self): return self
    def __exit__(self, et, ev, tb): return False

@contextmanager
def cm():
    setup()
    try: yield value
    finally: cleanup()

with ExitStack() as st: st.enter_context(...); st.callback(fn)
@asynccontextmanager / async with

# decorators
def deco(func):
    @functools.wraps(func)
    def wrapper(*a, **kw): return func(*a, **kw)
    return wrapper

def deco_with_args(n):
    def deco(func):
        @functools.wraps(func)
        def wrapper(*a, **kw): ...
        return wrapper
    return deco

@functools.cache / @lru_cache(maxsize=128) / @cached_property
```

| Concept | Remember |
|---|---|
| Iterator | exhausted after one pass; iterable gives a fresh one |
| Generator | function with `yield`; lazy; local state frozen between yields |
| `yield from` | delegation, returns sub-generator's return value |
| `groupby` | groups only consecutive keys: sort first |
| `@contextmanager` | wrap `yield` in `try/finally` |
| Decorator order | applied bottom-up, executed top-down |
| `wraps` | preserves `__name__`, `__doc__`, signature info |
| `lru_cache` | hashable args, pure functions, no TTL, beware methods |
| Async decorators | wrapper must be `async def` and `await` the call |

---

## Practice Questions

**1. What is the difference between an iterable and an iterator?**

<details><summary>Answer</summary>

An iterable can produce an iterator (it has `__iter__`) and can be looped over repeatedly (list, str, dict, range). An iterator has `__next__` and `__iter__` returning itself, keeps its position, and is exhausted after one pass (generators, `iter(list)`, `map`, file objects). `iter(iterable)` creates an iterator; a `for` loop does this for you and catches `StopIteration`.
</details>

**2. What does this print and why?**

```python
g = (x * x for x in range(3))
print(list(g))
print(list(g))
```

<details><summary>Answer</summary>

`[0, 1, 4]` and then `[]`. A generator expression is an iterator; the first `list(g)` exhausts it, so the second call finds nothing left. Create a new generator (or use a list) to iterate again.
</details>

**3. Write a generator that yields Fibonacci numbers lazily and show how to take the first 10.**

<details><summary>Answer</summary>

```python
from itertools import islice

def fibonacci():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

print(list(islice(fibonacci(), 10)))   # [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

The generator is infinite but `islice` stops after 10 values, so memory stays constant.
</details>

**4. What is `yield from` for, and how does it differ from a `for` loop that yields each item?**

<details><summary>Answer</summary>

`yield from sub` delegates to another iterable or generator: it yields all its values, passes `send()` and `throw()` through to it, and evaluates to the sub-generator's `return` value. A manual `for x in sub: yield x` loop does not forward sent values or exceptions and cannot capture the return value. It is also the natural way to write recursive generators such as tree traversal.
</details>

**5. Why must `itertools.groupby` input usually be sorted, and what is the output type of each group?**

<details><summary>Answer</summary>

`groupby` only groups **consecutive** items with the same key; the same key appearing later starts a new group. Sort by the same key function first if the data is not already ordered. Each group is a lazy iterator sharing the source, so it must be consumed (for example with `list` or `sum`) before advancing to the next key.
</details>

**6. In a `@contextmanager` generator, why wrap the `yield` in `try/finally`?**

<details><summary>Answer</summary>

If the `with` block raises, the exception is thrown into the generator at the `yield` statement. Without `try/finally` (or `try/except`) the code after `yield` would not run, so cleanup such as closing a resource or rolling back would be skipped. With `finally` the cleanup always runs and the exception then propagates.
</details>

**7. Predict the output order:**

```python
def A(f):
    def w(): return f"A({f()})"
    return w
def B(f):
    def w(): return f"B({f()})"
    return w

@A
@B
def z(): return "z"

print(z())
```

<details><summary>Answer</summary>

`A(B(z))`. Decorators are applied bottom-up: `B` wraps `z` first, then `A` wraps the result. At call time the outermost wrapper (`A`) runs first. (Verified locally.)
</details>

**8. Why use `functools.wraps` and what can go wrong without it?**

<details><summary>Answer</summary>

`wraps` copies `__name__`, `__doc__`, `__module__`, `__annotations__` and sets `__wrapped__` on the wrapper. Without it every decorated function appears as `wrapper`, which pollutes tracebacks and logs, breaks documentation and introspection, and breaks frameworks that use function names or signatures (for example Flask raises an error when two views share the endpoint name `wrapper`).
</details>

**9. What are the limitations of `lru_cache` when used on a method of a web service class?**

<details><summary>Answer</summary>

The arguments, including `self`, must be hashable, and the cache holds a strong reference to every `self` it has seen, preventing garbage collection (memory leak) while the cache lives. There is no time-based expiry, the cache is per process (not shared across workers), cached mutable results can be mutated by callers, and it is only valid for pure functions. Use `cached_property` for per-instance values, a TTL cache library, or an external cache like Redis instead.
</details>

**10. Write a retry decorator that retries on `ConnectionError` up to 3 times with exponential backoff and re-raises the final error.**

<details><summary>Answer</summary>

```python
import functools, time

def retry(times=3, base_delay=0.5):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, times + 1):
                try:
                    return func(*args, **kwargs)
                except ConnectionError:
                    if attempt == times:
                        raise
                    time.sleep(base_delay * 2 ** (attempt - 1))
        return wrapper
    return decorator
```

It sleeps 0.5s, then 1s between attempts and re-raises the last `ConnectionError` with its traceback. Production versions add jitter, a maximum delay, logging, and (for async functions) an `async def` wrapper using `asyncio.sleep`.
</details>
