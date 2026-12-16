# Python Data Structures

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Overview and Choosing a Structure](#1-overview-and-choosing-a-structure)
2. [Lists](#2-lists)
3. [Slicing Sequences](#3-slicing-sequences)
4. [Tuples](#4-tuples)
5. [Dictionaries](#5-dictionaries)
6. [Sets and frozenset](#6-sets-and-frozenset)
7. [Sorting](#7-sorting)
8. [Copying: Shallow vs Deep](#8-copying-shallow-vs-deep)
9. [Comprehensions](#9-comprehensions)
10. [Unpacking and Star Syntax](#10-unpacking-and-star-syntax)
11. [namedtuple and deque](#11-namedtuple-and-deque)
12. [defaultdict, Counter, OrderedDict and ChainMap](#12-defaultdict-counter-ordereddict-and-chainmap)
13. [heapq and bisect](#13-heapq-and-bisect)
14. [Big-O Complexity Table](#14-big-o-complexity-table)
15. [Nested Structures](#15-nested-structures)
16. [Working with JSON-like Data](#16-working-with-json-like-data)
17. [Common Mistakes and Gotchas](#17-common-mistakes-and-gotchas)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. Overview and Choosing a Structure

| Type | Syntax | Ordered | Mutable | Duplicates | Typical use |
|---|---|---|---|---|---|
| `list` | `[1, 2]` | yes | yes | yes | General sequence, collection of items |
| `tuple` | `(1, 2)` | yes | no | yes | Fixed record, dict key, return several values |
| `dict` | `{"a": 1}` | insertion order (3.7+) | yes | keys unique | Lookup by key, JSON objects, records |
| `set` | `{1, 2}` | no | yes | no | Membership, uniqueness, set algebra |
| `frozenset` | `frozenset({1})` | no | no | no | Hashable set (dict key / set member) |
| `deque` | `deque([1])` | yes | yes | yes | Queue, stack, sliding window |
| `namedtuple` | `Point(1, 2)` | yes | no | yes | Lightweight immutable record with names |

Decision guide:

```
Need key -> value lookup?              dict
Need uniqueness or fast "in"?          set
Ordered collection you will change?    list
Fixed-size record, hashable needed?    tuple (or namedtuple / dataclass)
Queue with fast pops at both ends?     deque
Always need the smallest item?         heapq
Sorted insert and binary search?       bisect
Counting things?                       Counter
Group items by key?                    defaultdict(list)
```

The built-in container protocol: all of them support `len()`, `in` and iteration.

---

## 2. Lists

A list is an ordered, mutable, heterogeneous (but usually homogeneous) sequence, implemented as a dynamic array.

```python
nums = [3, 1, 2]
nums.append(4)          # add at end            [3, 1, 2, 4]
nums.insert(0, 9)       # insert at index       [9, 3, 1, 2, 4]
nums.extend([5, 6])     # add many              [9, 3, 1, 2, 4, 5, 6]
nums += [7]             # same as extend
last = nums.pop()       # remove and return last
first = nums.pop(0)     # remove index 0 (O(n))
nums.remove(1)          # remove first occurrence (ValueError if missing)
del nums[0]             # delete by index or slice
print(nums.index(4))    # position of first 4 (ValueError if missing)
print(nums.count(4))
print(len(nums), 2 in nums, max(nums), min(nums), sum(nums))
nums.reverse()          # in place
nums.clear()            # empty
```

Key points:

- `append` is amortised O(1); `insert(0, x)` and `pop(0)` are O(n); `x in list` is O(n).
- Methods that mutate (`append`, `sort`, `reverse`, `extend`, `insert`, `remove`) return `None`.
- `list + list` creates a new list; `list * 3` repeats references.
- Lists can hold anything, including other lists and mixed types.
- Create from other iterables: `list("abc")`, `list(range(5))`, `list(d.items())`.

### The `[[0] * n] * m` trap

```python
m = [[0] * 2] * 2          # two references to the SAME inner list
m[0][0] = 1
print(m)                   # [[1, 0], [1, 0]]   (real output)

m2 = [[0] * 2 for _ in range(2)]    # independent rows
m2[0][0] = 1
print(m2)                  # [[1, 0], [0, 0]]   (real output)
```

### Common list tasks

```python
# remove duplicates keeping order
print(list(dict.fromkeys([3, 1, 3, 2, 1])))    # [3, 1, 2]

# flatten
nested = [[1, 2], [3], [4, 5]]
flat = [x for sub in nested for x in sub]

# stack and queue behaviour
stack = []; stack.append(1); stack.pop()       # LIFO, fast
# for FIFO use collections.deque

# join and check
" ".join(["a", "b"]); any(x > 3 for x in [1, 5]); all(x > 0 for x in [1, 2])
```

Lists store references, so a list of 1 million ints uses far more memory than a NumPy array or `array.array`. For huge numeric data, use those.

---

## 3. Slicing Sequences

Slicing works on lists, tuples, strings and ranges: `seq[start:stop:step]`, stop exclusive, negatives count from the end.

```python
a = [1, 2, 3, 4, 5]
print(a[1:4])      # [2, 3, 4]
print(a[::-1])     # [5, 4, 3, 2, 1]
print(a[::2])      # [1, 3, 5]
print(a[-2:])      # [4, 5]
```

Slices of lists are **copies** (shallow). Slice assignment can replace, insert or delete a range:

```python
a = [1, 2, 3, 4, 5]
a[1:3] = [9]           # replaces two items with one -> [1, 9, 4, 5]
a[1:1] = [7, 8]        # insert at index 1
del a[::2]             # delete every second item
a[:] = []              # clear in place (keeps same object)
```

`a[:]` and `a.copy()` make a shallow copy. Slicing with out-of-range bounds never raises, but a single out-of-range index does (`IndexError`).

---

## 4. Tuples

An immutable ordered sequence.

```python
point = (3, 4)
single = (1,)          # trailing comma needed; (1) is just the int 1
empty = ()
x, y = point           # unpacking
print(point[0], len(point), point.count(3), point.index(4))
```

Why tuples:

- **Fixed records** where position has meaning (`(lat, lon)`), returned from functions: `return a, b`.
- **Hashable** if all elements are hashable, so they can be dict keys and set members: `grid[(2, 3)] = "wall"`.
- Slightly smaller and faster than lists; signal "do not change".
- Immutability is shallow: `(1, [2])` can still have its list mutated.

```python
def min_max(values):
    return min(values), max(values)    # a tuple

lo, hi = min_max([3, 1, 2])
```

Tuple comparison is lexicographic: `(1, 2) < (1, 3)` is `True`, which makes tuples handy as sort keys.

---

## 5. Dictionaries

A dict maps unique, **hashable** keys to values using a hash table. Lookup, insert and delete are O(1) on average. Insertion order is preserved (guaranteed since Python 3.7).

```python
user = {"name": "Ada", "age": 36}
user["email"] = "ada@example.com"       # add / update
print(user["name"])                     # KeyError if missing
print(user.get("phone"))                # None (no error)
print(user.get("phone", "n/a"))         # default
print("age" in user)                    # checks keys
del user["age"]
print(len(user))
```

### Methods

```python
d = {"a": 1, "b": 2}
d.get("z")                 # None
d.setdefault("c", 3)       # returns 3 and inserts c if missing
d.pop("a")                 # remove and return (KeyError if absent; d.pop("a", None) is safe)
d.popitem()                # remove and return last inserted pair (LIFO)
d.update({"x": 9}, y=10)   # merge in place
d.keys(); d.values(); d.items()    # live views
d.clear()
dict.fromkeys(["a", "b"], 0)       # {'a': 0, 'b': 0}
```

### Iteration

```python
for k in d: ...
for k, v in d.items(): ...
for v in d.values(): ...
sorted(d.items(), key=lambda kv: kv[1])      # sort by value
max(d, key=d.get)                              # key with largest value
```

### Merging

```python
d1 = {"a": 1}; d2 = {"a": 2, "b": 3}
print({**d1, **d2})     # {'a': 2, 'b': 3}   later wins (3.5+)
print(d1 | d2)          # {'a': 2, 'b': 3}   3.9+
d1 |= d2                # in-place update, 3.9+
```

### Rules and gotchas

- Keys must be hashable: `int`, `str`, `tuple` of hashables, `frozenset`, `bool`, `None`. Lists, dicts and sets cannot be keys (`TypeError: unhashable type`).
- `1`, `1.0` and `True` hash equal, so they collide as the same key.
- Never add or remove keys while iterating (`RuntimeError: dictionary changed size during iteration`). Iterate over `list(d)`.
- Views (`d.keys()`) reflect later changes; wrap in `list()` for a snapshot.
- Use `d.get(k)` when absence is normal; `d[k]` when absence is a bug and should raise.
- Dict comprehension: `{k: v for k, v in pairs if v}`; invert with `{v: k for k, v in d.items()}` (values must be unique and hashable).
- Python 3.12 dict iteration speed and memory use are better than earlier versions, but the API is unchanged.

---

## 6. Sets and frozenset

A set is an unordered collection of **unique hashable** items with O(1) average membership.

```python
s = {1, 2, 3}
e = set()              # {} creates an empty DICT, not a set
s.add(4); s.discard(10); s.remove(4)   # remove raises KeyError if absent; discard does not
print(2 in s, len(s))
unique = set([1, 1, 2, 3, 3])          # {1, 2, 3}
```

Set algebra (real output for `s={1,2,3}`, `t={3,4}`):

```python
s = {1, 2, 3}; t = {3, 4}
print(s & t)       # {3}           intersection
print(s | t)       # {1, 2, 3, 4}  union
print(s - t)       # {1, 2}        difference
print(s ^ t)       # {1, 2, 4}     symmetric difference
print(s <= s | t)  # True          subset
print(s.isdisjoint({9}))
```

`frozenset` is the immutable, hashable variant:

```python
fs = frozenset([1, 2])
roles = {frozenset({"a", "b"}): "team"}      # usable as a dict key
```

Typical uses: dedupe, fast membership checks (`if user_id in allowed_ids`), finding common/missing items between collections, tracking visited nodes. Order is not guaranteed, so do not depend on it. Sets of mutable objects are impossible (unhashable).

---

## 7. Sorting

Two tools:

```python
nums = [3, 1, 2]
nums.sort()                    # in place, returns None
nums.sort(reverse=True)
new = sorted(nums)             # new list from ANY iterable, original unchanged
```

`key=` takes a function applied to each element once; items are then compared by the key. Real outputs:

```python
print(sorted(["bb", "a", "ccc"], key=len, reverse=True))    # ['ccc', 'bb', 'a']
print(sorted(["b", "A", "c"], key=str.lower))               # ['A', 'b', 'c']
print(sorted([("b", 2), ("a", 2), ("c", 1)], key=lambda t: (t[1], t[0])))
# [('c', 1), ('a', 2), ('b', 2)]     sort by number, then letter
```

Multiple criteria with mixed direction:

```python
people = [{"n": "A", "age": 30}, {"n": "B", "age": 25}, {"n": "C", "age": 30}]
people.sort(key=lambda p: (-p["age"], p["n"]))     # age descending, name ascending
```

Other facts:

- Sorting is **stable**: equal items keep their original order, so you can sort by one key and then another.
- Use `operator.itemgetter("age")` / `attrgetter("age")` instead of lambdas (faster, clearer).
- Python 3 cannot compare unlike types: `sorted([1, "a"])` raises `TypeError`.
- Algorithm is Timsort: O(n log n) worst case, O(n) on nearly sorted data.
- Sort a dict by value: `dict(sorted(d.items(), key=lambda kv: kv[1]))`.
- `reversed(seq)` reverses without sorting; `heapq.nsmallest/nlargest` are better when you need only the top few.

---

## 8. Copying: Shallow vs Deep

Assignment never copies:

```python
a = [1, 2]
b = a            # same object
```

**Shallow copy** copies the container but shares the elements:

```python
import copy
orig = [[1], [2]]
shallow = copy.copy(orig)          # also: orig.copy(), list(orig), orig[:], dict(d), d.copy()
deep = copy.deepcopy(orig)         # recursively copies everything

orig[0].append(9)
print(shallow)    # [[1, 9], [2]]   inner list shared
print(deep)       # [[1], [2]]      independent
```

Summary table:

| Operation | Copy kind |
|---|---|
| `b = a` | None (alias) |
| `a.copy()`, `a[:]`, `list(a)`, `dict(d)`, `{**d}`, `set(s)` | Shallow |
| `copy.deepcopy(a)` | Deep |

Notes:

- For immutable elements (ints, strings, tuples of those) shallow copies are enough.
- `deepcopy` handles reference cycles and is slow for big structures; custom classes can implement `__deepcopy__`.
- Function default arguments and class attributes are shared state: copy them if you mutate.
- Dataclasses and Pydantic models have their own copy helpers (`dataclasses.replace`, `model_copy`).

---

## 9. Comprehensions

```python
squares = [x * x for x in range(6)]                       # list
evens = [x for x in range(10) if x % 2 == 0]              # with filter
pairs = [(x, y) for x in range(2) for y in range(2)]      # nested for, outer first
labels = ["big" if x > 2 else "small" for x in range(5)]  # conditional value
word_len = {w: len(w) for w in ["a", "bb"]}               # dict
unique_lengths = {len(w) for w in ["a", "bb", "cc"]}      # set
gen = (x * x for x in range(10**9))                       # generator expression: lazy
total = sum(x * x for x in range(1000))                   # no extra parentheses when sole argument
```

Real output: `pairs` is `[(0, 0), (0, 1), (1, 0), (1, 1)]`.

Guidelines:

- A comprehension builds the whole collection immediately; a generator expression produces items on demand, using almost no memory.
- The loop variable does not leak out of a comprehension.
- A walrus in a comprehension condition avoids repeated calls: `[y for x in data if (y := f(x)) > 0]`.
- Keep one or two clauses. Beyond that use a loop or a helper function.
- Nested comprehension for a matrix: `[[r * c for c in range(3)] for r in range(3)]`; transpose: `list(zip(*matrix))`.
- Comprehensions with side effects are an anti-pattern.

---

## 10. Unpacking and Star Syntax

```python
a, b = (1, 2)
x, y = y, x                      # swap
first, *rest = [1, 2, 3, 4]      # rest = [2, 3, 4]
x, *mid, y = [1, 2, 3, 4]        # real output: 1 [2, 3] 4
head, *_ = "hello"               # ignore the rest
for i, (a, b) in enumerate([(1, 2), (3, 4)]): ...    # nested unpacking
```

`ValueError: too many values to unpack` appears when the counts differ and there is no starred name.

Star expressions in calls and displays:

```python
def f(*args, **kw):
    return args, kw

print(f(*[1, 2], **{"k": 1}))    # ((1, 2), {'k': 1})   (real output)

merged = [*list_a, *list_b, 99]
joined_set = {*set_a, *set_b}
combined = {**defaults, **overrides}        # later keys win
```

`*args` collects extra positional arguments in a tuple; `**kwargs` collects keyword arguments in a dict (details in the functions note). Unpacking works on any iterable, including generators and dict views (`*d` gives keys, `**d` gives key/values).

---

## 11. namedtuple and deque

### namedtuple

A tuple subclass whose positions also have names. Lightweight and immutable.

```python
from collections import namedtuple

Point = namedtuple("Point", "x y")        # or ["x", "y"]
p = Point(1, 2)
print(p)                 # Point(x=1, y=2)
print(p.x, p[1])         # 1 2
print(p._asdict())       # {'x': 1, 'y': 2}
print(p._replace(x=5))   # Point(x=5, y=2)
x, y = p                 # still unpacks like a tuple
```

For richer records with defaults, methods and type hints use `typing.NamedTuple` or `dataclasses.dataclass` (immutable with `frozen=True`):

```python
from typing import NamedTuple

class Employee(NamedTuple):
    name: str
    dept: str = "eng"
```

### deque

A double-ended queue with O(1) appends and pops at **both** ends (a list is O(n) at the left).

```python
from collections import deque

dq = deque([1, 2, 3])
dq.append(4)            # right
dq.appendleft(0)        # left
print(dq.popleft())     # 0  (O(1))
print(dq.pop())         # 4
dq.rotate(1)            # rotate right by 1
```

`maxlen` makes a fixed-size buffer that drops old items:

```python
last3 = deque(maxlen=3)
for i in range(5):
    last3.append(i)
print(list(last3))      # [2, 3, 4]    sliding window / recent history
```

Use for BFS queues, undo history, and producer-consumer buffers. Random access in the middle is O(n); `deque` is not a replacement for list indexing. For thread-safe producer/consumer use `queue.Queue`.

---

## 12. defaultdict, Counter, OrderedDict and ChainMap

### defaultdict

Creates a default value when a missing key is accessed.

```python
from collections import defaultdict

groups = defaultdict(list)
for word in ["apple", "avocado", "banana"]:
    groups[word[0]].append(word)
print(dict(groups))      # {'a': ['apple', 'avocado'], 'b': ['banana']}

counts = defaultdict(int)
for ch in "hello":
    counts[ch] += 1
```

The factory (`list`, `int`, `set`, `lambda: ...`) is called with no arguments. Reading a missing key **inserts** it, so `key in d` checks are still advisable.

### Counter

A dict specialised for counting hashables.

```python
from collections import Counter

c = Counter("abracadabra")
print(c.most_common(2))        # [('a', 5), ('b', 2)]    (real output)
print(c["z"])                  # 0   missing keys return 0
print(c + Counter("aa"))       # adds counts
c.update("zz")
print(sum(c.values()))
```

Supports `+`, `-` (drops non-positive), `&` (min), `|` (max), `c.elements()`, `c.total()` (3.10+).

### OrderedDict

Regular dicts already keep insertion order. `OrderedDict` still has `move_to_end()` and order-sensitive equality, useful for LRU caches:

```python
from collections import OrderedDict
od = OrderedDict(a=1, b=2)
od.move_to_end("a")
print(od)        # OrderedDict([('b', 2), ('a', 1)])    (real output)
od.popitem(last=False)   # pop oldest
```

### ChainMap

Presents several dicts as one; lookups search them in order, writes go to the first.

```python
from collections import ChainMap

defaults = {"theme": "light", "debug": False}
env = {"debug": True}
cfg = ChainMap(env, defaults)
print(cfg["debug"], cfg["theme"])    # True light
```

Good for layered configuration (CLI args > environment > defaults) and variable scopes. Also see `collections.UserDict`/`UserList` for subclassing and `types.MappingProxyType` for read-only views.

---

## 13. heapq and bisect

### heapq: a min-heap priority queue

`heapq` works on a plain list; the smallest item is always at index 0.

```python
import heapq

h = []
for x in [5, 1, 8, 3]:
    heapq.heappush(h, x)           # O(log n)
print(h[0])                         # 1   peek smallest
print(heapq.heappop(h))             # 1   O(log n)
print(heapq.nsmallest(2, h), heapq.nlargest(2, h))   # [3, 5] [8, 5]
heapq.heapify(items := [9, 4, 7])   # O(n) in place
```

Real output for the first sequence: `nsmallest(2)` -> `[1, 3]`, `nlargest(2)` -> `[8, 5]`, popping all gives `[1, 3, 5, 8]`.

Priority queues store tuples `(priority, counter, item)`; the counter breaks ties so items themselves never need to be comparable. For a max-heap push negated priorities. `queue.PriorityQueue` is the thread-safe wrapper.

### bisect: binary search on sorted lists

```python
import bisect

a = [1, 3, 5, 7]
print(bisect.bisect_left(a, 4))    # 2   insertion point before equals
print(bisect.bisect_right(a, 5))   # 3   insertion point after equals
bisect.insort(a, 4)                # insert keeping order
print(a)                           # [1, 3, 4, 5, 7]   (real output)
```

Use for O(log n) searches, grade buckets, and ranges:

```python
def grade(score, cutoffs=(60, 70, 80, 90), letters="FDCBA"):
    return letters[bisect.bisect(cutoffs, score)]

print(grade(85))    # B
```

`bisect` supports `key=` from Python 3.10. `insort` is still O(n) because of list shifting.

---

## 14. Big-O Complexity Table

Average-case costs in CPython:

| Operation | list | dict | set | deque |
|---|---|---|---|---|
| Index / get by key | O(1) | O(1) | n/a | O(n) in the middle |
| Append (right end) | O(1) amortised | O(1) | O(1) add | O(1) |
| Insert / pop at left | O(n) | n/a | n/a | O(1) |
| Insert / delete in middle | O(n) | O(1) by key | O(1) | O(n) |
| `x in container` | O(n) | O(1) | O(1) | O(n) |
| Iterate | O(n) | O(n) | O(n) | O(n) |
| `len` | O(1) | O(1) | O(1) | O(1) |
| Sort | O(n log n) | n/a | n/a | n/a |
| Slice | O(k) | n/a | n/a | n/a |
| Union / intersection | n/a | n/a | O(len a + len b) / O(min) | n/a |

Other costs: `heappush`/`heappop` O(log n), `heapify` O(n), `bisect` O(log n), `min`/`max`/`sum` O(n), string concatenation in a loop O(n^2) in the worst case, `list.remove`/`list.index`/`list.count` O(n). Worst-case dict/set operations are O(n) with hash collisions, but this does not occur in practice with built-in types (and Python randomises string hashes to prevent attacks).

---

## 15. Nested Structures

Real data is nested: lists of dicts, dicts of lists, trees.

```python
users = [
    {"id": 1, "name": "Ada", "roles": ["admin", "dev"], "address": {"city": "London"}},
    {"id": 2, "name": "Linus", "roles": ["dev"], "address": {"city": "Helsinki"}},
]

print(users[0]["roles"][1])             # dev
print(users[1]["address"]["city"])      # Helsinki
names = [u["name"] for u in users]
admins = [u for u in users if "admin" in u["roles"]]
by_id = {u["id"]: u for u in users}     # index for O(1) lookups
```

Safe access in deep structures:

```python
city = users[0].get("address", {}).get("city", "unknown")
```

Group and aggregate:

```python
from collections import defaultdict
by_role = defaultdict(list)
for u in users:
    for r in u["roles"]:
        by_role[r].append(u["name"])
print(dict(by_role))    # {'admin': ['Ada'], 'dev': ['Ada', 'Linus']}
```

Recursive walk of arbitrary nesting:

```python
def flatten(items):
    for item in items:
        if isinstance(item, (list, tuple)):
            yield from flatten(item)
        else:
            yield item

print(list(flatten([1, [2, [3, 4]], 5])))    # [1, 2, 3, 4, 5]
```

Nested mutable structures share references when copied shallowly (section 8). For fixed-shape records prefer `dataclass`, `TypedDict` or Pydantic models over raw dicts, because they give names, types and validation.

---

## 16. Working with JSON-like Data

JSON maps to Python like this:

| JSON | Python |
|---|---|
| object | `dict` |
| array | `list` |
| string | `str` |
| number | `int` / `float` |
| true / false | `True` / `False` |
| null | `None` |

```python
import json

text = '{"users": [{"name": "a", "tags": ["x"]}], "ok": true, "n": null}'
data = json.loads(text)              # str -> Python
print(data["users"][0]["tags"][0])   # x
print(data["ok"], data["n"])         # True None

out = json.dumps(data, indent=2, sort_keys=True, ensure_ascii=False)
print(json.dumps({"a": [1, None, True]}))     # {"a": [1, null, true]}   (real output)

with open("data.json", "w", encoding="utf-8") as f:
    json.dump(data, f, indent=2)
with open("data.json", encoding="utf-8") as f:
    data = json.load(f)
```

`loads`/`dumps` use strings; `load`/`dump` use files. Notes:

- JSON object keys are always strings: `json.dumps({1: "a"})` gives `{"1": "a"}`.
- `tuple` becomes an array; `set`, `datetime`, `Decimal`, `bytes` are not serializable by default (`TypeError`). Provide a hook:

```python
from datetime import datetime
def encode(o):
    if isinstance(o, datetime):
        return o.isoformat()
    raise TypeError(f"Cannot serialize {type(o)}")

print(json.dumps({"at": datetime(2024, 5, 17, 14, 30)}, default=encode))
```

- Parse errors raise `json.JSONDecodeError` (a `ValueError`). Validate shape before trusting data; use Pydantic or `jsonschema` for APIs.
- Never use `eval` for JSON; use `json.loads` (or `ast.literal_eval` for Python literals).
- Python 3.9+ `dict | dict`, comprehension and `.get` chains are the everyday tools for reshaping parsed data.

---

## 17. Common Mistakes and Gotchas

| Mistake | Explanation / fix |
|---|---|
| `x = lst.sort()` | `sort` returns `None`; use `sorted(lst)` or call `sort()` alone |
| `[[0] * n] * m` | Rows alias one list; use a comprehension |
| `{}` for an empty set | It is an empty dict; use `set()` |
| `(1)` for a one-tuple | Write `(1,)` |
| Mutating a list/dict while iterating | Iterate over a copy or build a new one |
| Shallow-copying nested data | Use `copy.deepcopy` |
| `list.pop(0)` / `insert(0, x)` in loops | O(n) each; use `deque` |
| `if x in big_list` repeatedly | Convert to `set` |
| `d[k]` for maybe-missing key | `d.get(k)` or `defaultdict` |
| Mutable default arguments | `def f(a, b=None)` (see functions note) |
| Using floats or lists as keys | Floats are fragile; lists unhashable; use tuples |
| Relying on set order | Sort explicitly: `sorted(s)` |
| Comparing `list == tuple` | `[1] == (1,)` is `False` |
| `dict.keys()` treated as a list | It is a view; `list(d)` for a snapshot, no indexing |
| Modifying a list from `a = b = []` | Both names are the same list |

---

## Quick Cheat Sheet

```python
lst = [1, 2, 3];  lst.append(4); lst.extend(xs); lst.insert(i, x); lst.pop(); lst.remove(x)
tup = (1, 2);  a, b = tup
d = {"k": 1};  d.get("k", 0); d.setdefault("k", []); d.items(); d | other
s = {1, 2};  s & t; s | t; s - t; s ^ t; x in s
sorted(xs, key=fn, reverse=True);  xs.sort()
xs[::-1]; xs[a:b:c]; xs[:]
copy.copy(x); copy.deepcopy(x)
[f(x) for x in xs if c];  {k: v for ...};  {e for ...};  (g for ...)
first, *rest = xs;  f(*args, **kwargs);  {**a, **b}
deque(maxlen=n); Counter(xs).most_common(k); defaultdict(list); ChainMap(a, b)
heapq.heappush(h, x); heapq.heappop(h); bisect.bisect_left(sorted_xs, x)
json.loads(s); json.dumps(obj, indent=2)
```

| Need | Use |
|---|---|
| Fast lookup | dict / set |
| Fixed record | tuple / namedtuple / dataclass |
| FIFO queue | deque |
| Priority queue | heapq |
| Count items | Counter |
| Group items | defaultdict(list) |
| Keep sorted | bisect.insort |

---

## Practice Questions

**1. What is the difference between `list.sort()` and `sorted()`?**

<details><summary>Answer</summary>

`list.sort()` sorts in place and returns `None`; it exists only on lists. `sorted(iterable)` accepts any iterable and returns a new sorted list, leaving the original untouched. Both accept `key=` and `reverse=`, and both are stable.

</details>

**2. What does this print, and how do you fix it?**

```python
m = [[0] * 2] * 2
m[0][0] = 1
print(m)
```

<details><summary>Answer</summary>

`[[1, 0], [1, 0]]` because both rows are the same list object. Fix with `m = [[0] * 2 for _ in range(2)]`, which creates a new inner list per row.

</details>

**3. Explain shallow versus deep copy with an example.**

<details><summary>Answer</summary>

A shallow copy (`copy.copy`, `list.copy`, `a[:]`) creates a new outer container but shares the inner objects. With `orig = [[1], [2]]`, `s = copy.copy(orig)` and `orig[0].append(9)`, `s` becomes `[[1, 9], [2]]`. `copy.deepcopy(orig)` copies recursively and stays `[[1], [2]]`.

</details>

**4. Why can't a list be a dict key, and what can you use instead?**

<details><summary>Answer</summary>

Dict keys must be hashable, meaning their hash must not change during their lifetime; lists are mutable and therefore unhashable (`TypeError: unhashable type: 'list'`). Use a tuple (of hashable items) or a frozenset.

</details>

**5. Sort a list of dicts by `age` descending and `name` ascending.**

<details><summary>Answer</summary>

`people.sort(key=lambda p: (-p["age"], p["name"]))`. The key is a tuple; negating the number reverses that component. Alternatively sort twice, first by name and then by age with `reverse=True`, relying on stability.

</details>

**6. Why is `deque` better than `list` for a queue?**

<details><summary>Answer</summary>

`deque.popleft()` and `appendleft()` are O(1), while `list.pop(0)` and `list.insert(0, x)` shift every element, costing O(n). For large queues the difference is dramatic. A `deque` with `maxlen` also gives a fixed-size sliding window.

</details>

**7. What does `Counter("abracadabra").most_common(2)` return?**

<details><summary>Answer</summary>

`[('a', 5), ('b', 2)]`. `b` and `r` both occur twice; ties keep first-encountered order, so `b` comes first.

</details>

**8. How do you merge two dictionaries, and who wins on duplicate keys?**

<details><summary>Answer</summary>

`{**d1, **d2}` (3.5+) or `d1 | d2` (3.9+), plus `d1.update(d2)` in place. In all forms the right-hand/later dictionary's values win for duplicate keys.

</details>

**9. A list of 1,000,000 ids must be checked for membership 1,000,000 times. What should you change?**

<details><summary>Answer</summary>

Convert the ids to a `set` (or dict) once. Each `in` test becomes O(1) on average instead of O(n), turning roughly 10^12 operations into about 10^6.

</details>

**10. How does `heapq` work, and how would you implement a max-heap?**

<details><summary>Answer</summary>

`heapq` maintains a binary min-heap inside a plain list: `heappush` and `heappop` are O(log n) and `h[0]` is the smallest item. For a max-heap push negated priorities (or wrap items with a reversed comparison) and negate again on pop. For ties between equal priorities store `(priority, counter, item)` tuples so items are never compared.

</details>
