# Python Control Flow and Loops

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Conditional Statements: if, elif, else](#1-conditional-statements-if-elif-else)
2. [Conditions, Truthiness and Chained Comparisons](#2-conditions-truthiness-and-chained-comparisons)
3. [The Conditional Expression (Ternary)](#3-the-conditional-expression-ternary)
4. [Structural Pattern Matching: match and case](#4-structural-pattern-matching-match-and-case)
5. [The for Loop and Iterables](#5-the-for-loop-and-iterables)
6. [range](#6-range)
7. [enumerate and zip](#7-enumerate-and-zip)
8. [The while Loop](#8-the-while-loop)
9. [break, continue and the else Clause on Loops](#9-break-continue-and-the-else-clause-on-loops)
10. [Nested Loops](#10-nested-loops)
11. [Comprehensions Introduction](#11-comprehensions-introduction)
12. [Loop Patterns](#12-loop-patterns)
13. [Exceptions as Control Flow](#13-exceptions-as-control-flow)
14. [How for Works: Iterators](#14-how-for-works-iterators)
15. [Common Mistakes and Gotchas](#15-common-mistakes-and-gotchas)
16. [Performance Tips](#16-performance-tips)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. Conditional Statements: if, elif, else

```python
score = 82

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "F"

print(grade)    # B
```

- Conditions are tested top to bottom; the **first** true branch runs and the rest are skipped.
- `elif` and `else` are optional. You can have any number of `elif`.
- The condition can be any expression; it is converted to bool using truthiness.
- Indentation defines the body; each branch needs at least one statement (`pass` if nothing).

Nested conditions work but deep nesting is hard to read. Prefer **guard clauses** (return early):

```python
def can_checkout(user, cart):
    if user is None:
        return False
    if not cart:
        return False
    if not user.get("verified"):
        return False
    return True
```

Combine conditions with `and`, `or`, `not`:

```python
if age >= 18 and has_id:
    ...
if role == "admin" or role == "staff":     # better: if role in {"admin", "staff"}:
    ...
```

---

## 2. Conditions, Truthiness and Chained Comparisons

Idiomatic tests:

```python
items = []
if items:                 # truthy when non-empty
    ...
if not items:             # empty check
    print("empty")

name = ""
if not name:              # empty string is falsy
    name = "guest"

if value is None:         # missing value: use identity
    ...
if value is not None and value > 0:
    ...
```

Chained comparisons read like mathematics:

```python
x = 5
if 1 <= x < 10:           # same as 1 <= x and x < 10, x evaluated once
    print("in range")
```

Membership instead of many `or`s:

```python
if method in ("GET", "HEAD", "OPTIONS"):
    ...
if "@" in email:
    ...
```

`and`/`or` short-circuit, which makes guard patterns safe:

```python
if user and user.is_active:        # user.is_active not touched when user is None
    ...
```

`any()` and `all()` replace loops that test many conditions:

```python
if any(word in text for word in ("error", "fail")):
    ...
if all(n > 0 for n in numbers):
    ...
```

Avoid `== True`/`== False`: write `if flag:` and `if not flag:`.

---

## 3. The Conditional Expression (Ternary)

```python
status = "adult" if age >= 18 else "minor"
label = "item" if n == 1 else "items"
print(f"{n} {'item' if n == 1 else 'items'}")
```

Form: `value_if_true if condition else value_if_false`. It is an expression, so it can appear inside calls and comprehensions. Do not chain more than one: nested ternaries become unreadable; use `if/elif`.

Short-circuit `or` provides defaults but treats all falsy values as missing:

```python
timeout = config_timeout or 30       # 0 would be replaced by 30!
timeout = 30 if config_timeout is None else config_timeout   # correct for 0
```

A dictionary lookup can replace a long `if/elif` chain:

```python
handlers = {"add": lambda a, b: a + b, "sub": lambda a, b: a - b}
result = handlers.get(op, lambda a, b: None)(2, 3)
```

---

## 4. Structural Pattern Matching: match and case

`match` (Python 3.10+) compares a value against **patterns**, optionally destructuring it. It is more than a switch statement. These examples require Python 3.10 or later and are **unverified locally** (the local interpreter is 3.9.6).

### Literal, wildcard and OR patterns

```python
def http_message(status: int) -> str:
    match status:
        case 200:
            return "OK"
        case 201 | 202:
            return "Accepted"
        case 404:
            return "Not Found"
        case _:
            return "Other"
```

`_` is the wildcard that matches anything. Without a match and no `_`, nothing happens (no error).

### Sequence patterns

```python
def describe(cmd: list):
    match cmd:
        case []:
            return "empty"
        case ["quit"]:
            return "bye"
        case ["go", direction]:
            return f"going {direction}"
        case ["drop", *items]:
            return f"dropping {len(items)} items"
        case _:
            return "unknown"
```

### Mapping patterns (great for JSON)

```python
def handle(event: dict):
    match event:
        case {"type": "click", "pos": (x, y)}:
            return f"click at {x},{y}"
        case {"type": "key", "key": str(k)}:
            return f"key {k}"
        case {"type": t, **rest}:
            return f"other {t} with {rest}"
```

Mapping patterns match if the keys exist (extra keys are allowed).

### Class patterns, guards and capture

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int

def where(p):
    match p:
        case Point(x=0, y=0):
            return "origin"
        case Point(x=0) | Point(y=0):
            return "on an axis"
        case Point(x=x, y=y) if x == y:
            return "diagonal"
        case Point():
            return "somewhere"
        case _:
            return "not a point"
```

- `case Point(x=x, y=y)` captures attributes into variables.
- `if` after the pattern is a **guard**.
- `case [int(a), int(b)]` checks types; `case str() | bytes()` matches by class.
- `case x as name`-style binding uses `as`: `case (1 | 2) as small:`.

### Pitfalls

- A bare name in a pattern is a **capture**, not a comparison: `case RED:` matches anything and assigns to `RED`. To compare with a constant, use a **dotted name** (`case Color.RED:`) or a literal.
- Patterns are tried in order; put specific patterns before general ones.
- Use `match` for structured data and many shapes; use plain `if` for one or two conditions.

---

## 5. The for Loop and Iterables

`for` iterates over any **iterable** (list, tuple, string, dict, set, range, file, generator...).

```python
for fruit in ["apple", "banana", "cherry"]:
    print(fruit)

for ch in "abc":
    print(ch)

for key in {"a": 1, "b": 2}:          # keys
    print(key)

for key, value in {"a": 1, "b": 2}.items():
    print(key, value)

for a, b in [(1, 2), (3, 4)]:         # unpacking each element
    print(a + b)
```

Important facts:

- Python's `for` is a **for-each**: it gives elements, not indexes. Do not write `for i in range(len(x))` unless you truly need the index; use `enumerate`.
- The loop variable remains after the loop and holds the last value.
- Modifying the sequence you are iterating can skip elements (section 15).
- Dicts iterate in insertion order (3.7+).
- Files are iterable by line: `for line in open(...)` (use `with`).

---

## 6. range

`range(stop)`, `range(start, stop)`, `range(start, stop, step)` produce a lazy immutable sequence of integers; the stop value is **excluded**.

```python
print(list(range(5)))            # [0, 1, 2, 3, 4]
print(list(range(2, 10, 3)))     # [2, 5, 8]
print(list(range(10, 0, -3)))    # [10, 7, 4, 1]    (real output)
for i in range(3):
    print(i)                     # 0 1 2
```

- Uses constant memory even for `range(10**12)`.
- Supports `len`, indexing, slicing and fast `in`: `range(5)[2]` is `2`, `len(range(0, 100, 7))` is `15`, `5 in range(10)` is `True` (real output).
- `range` does not accept floats. Use a comprehension (`[i * 0.1 for i in range(10)]`) or `numpy.arange`.
- Counting backwards: `range(n - 1, -1, -1)` or `reversed(range(n))`.

---

## 7. enumerate and zip

### enumerate: index and value together

```python
for i, name in enumerate(["a", "b", "c"]):
    print(i, name)               # 0 a / 1 b / 2 c

for n, name in enumerate(["a", "b"], start=1):
    print(n, name)               # 1 a / 2 b      (real output)
```

### zip: iterate several iterables in parallel

```python
names = ["Ada", "Linus", "Grace"]
ages = [36, 28, 45]
for n, a in zip(names, ages):
    print(n, a)

print(list(zip([1, 2, 3], "ab")))      # [(1, 'a'), (2, 'b')]   stops at the shortest
print(dict(zip("ab", [1, 2])))         # {'a': 1, 'b': 2}
```

- `zip` stops at the shortest input. To pad, use `itertools.zip_longest(a, b, fillvalue=0)`.
- `zip(..., strict=True)` (3.10+) raises `ValueError` if lengths differ. It is unavailable in 3.9: calling it there gave `zip() takes no keyword arguments`.
- Unzip with `zip(*pairs)`: `xs, ys = zip(*[(1, "a"), (2, "b")])`.
- `zip` and `enumerate` return lazy iterators; wrap in `list()` to see them.

Other helpers: `reversed(seq)`, `sorted(iterable, key=..., reverse=True)`, `itertools.chain`, `itertools.product`, `itertools.islice`, `itertools.batched` (3.12+).

---

## 8. The while Loop

`while` repeats as long as its condition is true. Use it when you do not know the number of iterations in advance.

```python
n = 5
while n > 0:
    print(n)
    n -= 1
```

Patterns:

```python
# loop until valid input
while True:
    text = input("Number: ")
    if text.isdigit():
        break
    print("Try again")

# retry with a limit
attempts = 0
while attempts < 3:
    attempts += 1
    ok = try_connect()
    if ok:
        break

# consume a work queue
queue = [1, 2, 3]
while queue:
    item = queue.pop(0)     # for big queues use collections.deque.popleft()

# read until a sentinel using the walrus operator (3.8+)
while (line := input("> ")) != "quit":
    print("you said", line)
```

Danger: an infinite loop when the condition never becomes false (forgot to update the variable). Stop a runaway script with Ctrl-C. Servers deliberately use `while True` with a way to exit.

Prefer `for` when iterating over data; prefer `while` for state-driven loops.

---

## 9. break, continue and the else Clause on Loops

- `break` leaves the innermost loop immediately.
- `continue` skips to the next iteration.
- `pass` does nothing.
- `else` on a loop runs when the loop **finishes without hitting `break`**.

```python
for n in range(2, 10):
    for x in range(2, n):
        if n % x == 0:
            break                     # not prime
    else:
        print("prime", n, end="; ")   # runs only if inner loop was not broken
# prime 2; prime 3; prime 5; prime 7;      (real output)
```

Search idiom:

```python
for user in users:
    if user["id"] == target:
        found = user
        break
else:
    found = None          # no break happened: not found
```

`continue` example:

```python
for line in lines:
    line = line.strip()
    if not line or line.startswith("#"):
        continue
    handle(line)
```

`break` only exits one level. To escape nested loops: put the loops in a function and `return`, or use a flag, or raise a custom exception.

`while ... else` works the same way. Many developers find the loop `else` confusing; use it sparingly and comment it, or use `next()` for searches:

```python
found = next((u for u in users if u["id"] == target), None)
```

---

## 10. Nested Loops

```python
for i in range(1, 4):
    for j in range(1, 4):
        print(i * j, end=" ")
    print()
```

```text
1 2 3 
2 4 6 
3 6 9 
```

Facts:

- Complexity multiplies: two nested loops over n items are O(n^2). For 10,000 items that is 100 million iterations.
- Replace nested loops with a dict/set lookup when searching: build `lookup = {u["id"]: u for u in users}` once, then `lookup[target]` is O(1).
- `itertools.product` flattens a cartesian product:

```python
from itertools import product
for x, y in product(range(2), "ab"):
    print(x, y)          # 0 a / 0 b / 1 a / 1 b
```

- Grids: `for row in grid: for cell in row:`; with indexes `for r, row in enumerate(grid): for c, cell in enumerate(row):`.
- Flatten a list of lists: `[x for sub in nested for x in sub]` (the outer `for` comes first).

---

## 11. Comprehensions Introduction

A comprehension builds a collection from a loop in one expression. Full coverage is in the data structures note.

```python
squares = [x * x for x in range(5)]                  # [0, 1, 4, 9, 16]
evens = [x for x in range(10) if x % 2 == 0]
labels = ["even" if x % 2 == 0 else "odd" for x in range(3)]
d = {x: x * x for x in range(3)}                     # {0: 0, 1: 1, 2: 4}
s = {len(w) for w in ["a", "bb", "cc"]}              # {1, 2}
total = sum(x for x in range(4))                     # generator expression: no list built
```

Real output: `[x*x for x in range(5) if x%2==0]` gave `[0, 4, 16]` and `{x:x*x for x in range(3)}` gave `{0: 0, 1: 1, 2: 4}`.

Rules:

- A trailing `if` filters; an `if/else` placed **before** the `for` chooses a value.
- Keep them short. If it needs more than one `for`/`if` or side effects, write a normal loop.
- Do not use a comprehension for side effects (`[print(x) for x in xs]` builds a pointless list).
- Variables in a comprehension are local to it (no leaking, unlike a `for` statement).

---

## 12. Loop Patterns

**Accumulator**

```python
total = 0
for price in prices:
    total += price
# or: total = sum(prices)
```

**Counting and grouping**

```python
counts = {}
for word in words:
    counts[word] = counts.get(word, 0) + 1
# or: Counter(words)

groups = {}
for u in users:
    groups.setdefault(u["role"], []).append(u)
```

**Find min/max manually or with built-ins**

```python
best = max(users, key=lambda u: u["score"])
lowest = min(prices, default=None)
```

**Filter and transform**

```python
names = [u["name"].title() for u in users if u["active"]]
```

**Pairs of neighbours**

```python
for a, b in zip(seq, seq[1:]):
    print(b - a)
# 3.10+: itertools.pairwise(seq)
```

**Process in chunks**

```python
def chunks(seq, size):
    for i in range(0, len(seq), size):
        yield seq[i:i + size]

for batch in chunks(list(range(7)), 3):
    print(batch)       # [0,1,2] [3,4,5] [6]
```

**Loop with state and early exit**

```python
balance = 100
for tx in transactions:
    balance -= tx
    if balance < 0:
        print("overdrawn")
        break
```

**Looping over a dict while changing it**: iterate over a copy of keys.

```python
for k in list(d):
    if d[k] is None:
        del d[k]
```

**Infinite generators with limit**

```python
from itertools import count, islice
print(list(islice(count(10, 5), 3)))    # [10, 15, 20]
```

---

## 13. Exceptions as Control Flow

Python favors **EAFP** ("easier to ask forgiveness than permission") over **LBYL** ("look before you leap").

```python
# LBYL
if key in d:
    value = d[key]
else:
    value = None

# EAFP
try:
    value = d[key]
except KeyError:
    value = None

# often simplest
value = d.get(key)
```

`try/except/else/finally` complete form:

```python
try:
    n = int(text)
except ValueError:
    n = 0                    # handles only the specific error
else:
    print("converted")       # runs if no exception occurred
finally:
    print("always runs")     # cleanup, runs in every case
```

`for` loops end by catching `StopIteration` internally. Never catch bare `except:` or hide errors; catch the narrowest exception. Exceptions are covered in depth in the error handling note.

Context managers (`with`) are also control flow: they guarantee cleanup such as closing files.

---

## 14. How for Works: Iterators

`for x in obj` is equivalent to:

```python
it = iter(obj)              # calls obj.__iter__()
while True:
    try:
        x = next(it)        # calls it.__next__()
    except StopIteration:
        break
    ...                     # loop body
```

- An **iterable** has `__iter__`; an **iterator** has `__next__` and is exhausted after one pass.

```python
it = iter([1, 2])
print(next(it), next(it))   # 1 2
print(next(it, "done"))     # done   (default avoids StopIteration)
```

- Lists are re-iterable; generators and iterators are **single use**:

```python
g = (x for x in range(3))
print(list(g))     # [0, 1, 2]
print(list(g))     # []
```

- Custom iterator via generator:

```python
def countdown(n):
    while n > 0:
        yield n
        n -= 1

for i in countdown(3):
    print(i)          # 3 2 1
```

Generators are lazy: they produce one value at a time, great for large files or streams (see the functions note).

---

## 15. Common Mistakes and Gotchas

| Mistake | What happens | Fix |
|---|---|---|
| Removing items from a list while iterating it | Skips elements: on `[2, 4, 6]` the loop leaves `[4]` (real output) | Iterate a copy `for x in lst[:]` or build a new list with a comprehension |
| Adding keys to a dict while iterating | `RuntimeError: dictionary changed size during iteration` (real output) | Iterate over `list(d)` |
| `while` without update | Infinite loop | Update the variable, add a counter/timeout |
| `=` instead of `==` in a condition | `SyntaxError` | Use `==` |
| `range(len(x))` everywhere | Verbose, bug-prone | `enumerate`, direct iteration |
| Late-binding closures in loops | `[lambda: i for i in range(3)]` all return 2 (real output `[2, 2, 2]`) | `lambda i=i: i` or `functools.partial` |
| Reusing an exhausted iterator | Second pass is empty | Store in a list or recreate it |
| Comparing to a bare name in `match` | Captures instead of comparing | Use dotted names or literals |
| Over-nesting | Hard to read | Guard clauses, helper functions, `continue` |
| `if x == None`, `if x == True` | Style and correctness issues | `is None`, `if x:` |
| `for` variable used after the loop when the iterable was empty | `NameError` or stale value | Initialise before the loop |
| Using `else:` on a loop expecting "if the loop did not run" | Runs on normal completion, including an empty loop | Check the iterable explicitly |

The removal bug in detail:

```python
lst = [2, 4, 6]
for x in lst:
    if x % 2 == 0:
        lst.remove(x)       # shifts items; iteration skips the next element
print(lst)                  # [4]   (real output; expected [])
```

Safe version:

```python
lst = [2, 4, 6]
lst = [x for x in lst if x % 2 != 0]   # []
```

---

## 16. Performance Tips

- Prefer built-ins implemented in C (`sum`, `min`, `max`, `any`, `all`, `sorted`, `str.join`, `map`) over manual loops.
- Comprehensions are typically faster than the equivalent `for` + `append` loop because they avoid repeated method lookups.
- Use `set`/`dict` for membership: `x in my_set` is O(1), `x in my_list` is O(n). Converting a list to a set before many lookups pays off.
- Use `collections.deque` for queues (`popleft` is O(1); `list.pop(0)` is O(n)).
- Generators (`(x for x in ...)`) save memory for large pipelines; do not build huge lists you only iterate once.
- Move invariant work out of loops (compile regexes, compute `len()` once if the list does not change, bind a method to a local name in very hot loops).
- Do not concatenate strings in a loop: collect and `"".join(...)`.
- Measure before optimizing:

```python
import timeit
print(timeit.timeit("[x * 2 for x in range(1000)]", number=2000))
```

- Python-level loops over millions of numeric items are slow; use NumPy/pandas for numeric work and databases for filtering/aggregation rather than pulling all rows into Python.
- CPU-bound loops in CPython are limited by the GIL; use `multiprocessing` or `concurrent.futures.ProcessPoolExecutor`. I/O-bound loops benefit from `asyncio` or threads.

---

## Quick Cheat Sheet

```python
if a: ... elif b: ... else: ...
x = "yes" if cond else "no"
match value:
    case 1 | 2: ...                  # 3.10+
    case [a, b, *rest]: ...
    case {"k": v}: ...
    case Point(x=0, y=y): ...
    case _: ...
for item in iterable: ...
for i, item in enumerate(seq, start=1): ...
for a, b in zip(xs, ys): ...
for k, v in d.items(): ...
for i in range(start, stop, step): ...
while cond: ...
break; continue; pass
for ...: ... else: ...               # else runs if no break
[f(x) for x in xs if cond]
```

| Idea | Remember |
|---|---|
| Truthiness | Empty containers and 0 are falsy |
| `range` | Stop is excluded, lazy |
| `zip` | Shortest wins; `strict=True` in 3.10+ |
| Loop `else` | Runs when no `break` |
| `match` | Structural, 3.10+, bare name = capture, `_` = wildcard |
| Mutating while iterating | Iterate over a copy |
| EAFP | try/except or `.get()` instead of pre-checks |

---

## Practice Questions

**1. What does `for i in range(10, 0, -3): print(i)` print?**

<details><summary>Answer</summary>

`10`, `7`, `4`, `1`, each on its own line. The stop value 0 is excluded and the step is -3.

</details>

**2. When does the `else` branch of a `for` loop run?**

<details><summary>Answer</summary>

When the loop completes normally, i.e. it was not terminated by `break` (an empty iterable also counts as completing normally). It is commonly used in search loops, for example to run "not found" code.

</details>

**3. Rewrite with `enumerate`: `for i in range(len(names)): print(i, names[i])`.**

<details><summary>Answer</summary>

`for i, name in enumerate(names): print(i, name)`. Use `enumerate(names, start=1)` to count from 1.

</details>

**4. What does `list(zip([1, 2, 3], "ab"))` return, and how do you keep the extra element?**

<details><summary>Answer</summary>

`[(1, 'a'), (2, 'b')]`; `zip` stops at the shortest iterable. Use `itertools.zip_longest([1, 2, 3], "ab", fillvalue=None)` to keep the third element, or `zip(..., strict=True)` (3.10+) to raise `ValueError` on unequal lengths.

</details>

**5. Why is this buggy, and how do you fix it?**

```python
for x in lst:
    if x % 2 == 0:
        lst.remove(x)
```

<details><summary>Answer</summary>

Removing items shifts the later elements left while the iterator's index keeps advancing, so some elements are skipped. Fix by building a new list, `lst = [x for x in lst if x % 2 != 0]`, or iterating over a copy (`for x in lst[:]`).

</details>

**6. Write a `match` statement that distinguishes `["go", direction]`, `["quit"]` and anything else. Which Python version is needed?**

<details><summary>Answer</summary>

```python
match cmd:
    case ["go", direction]:
        ...
    case ["quit"]:
        ...
    case _:
        ...
```

Python 3.10 or newer.

</details>

**7. In `match`, why does `case RED:` behave unexpectedly, where `RED = 1`?**

<details><summary>Answer</summary>

A bare name in a case pattern is a capture pattern: it matches anything and binds the value to `RED`, so it never compares. Use a literal (`case 1:`) or a dotted name such as `case Color.RED:` (value pattern) to compare against a constant.

</details>

**8. What is the output of `print([f() for f in [lambda: i for i in range(3)]])` and why?**

<details><summary>Answer</summary>

`[2, 2, 2]`. The lambdas capture the variable `i` (late binding), not its value at creation time; after the loop `i` is 2. Fix with a default argument: `lambda i=i: i`.

</details>

**9. Why is `if x in some_list` inside a big loop a performance problem, and what is the fix?**

<details><summary>Answer</summary>

Membership in a list scans linearly (O(n)), making the whole loop O(n*m). Convert the list to a `set` (or use a `dict`) once before the loop, so each lookup is O(1) on average.

</details>

**10. What is the difference between an iterable and an iterator? Why does the second `list(g)` below print `[]`?**

```python
g = (x for x in range(3))
print(list(g)); print(list(g))
```

<details><summary>Answer</summary>

An iterable provides `__iter__` and can produce a fresh iterator each time (lists, strings, ranges). An iterator provides `__next__`, keeps position state and is exhausted after one pass. A generator expression is an iterator, so the first `list(g)` consumes it (`[0, 1, 2]`) and the second finds nothing (`[]`).

</details>
