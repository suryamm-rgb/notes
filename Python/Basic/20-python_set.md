# Python Set Data Type
### Concepts explained step by step, from the basics to advanced

**Topics:** Introduction · Internal working · Sets in mathematics · Set operations (methods and operators) · Adding and deleting · Set comprehension

---

## Table of Contents
1. [What is a Set?](#1-what-is-a-set)
2. [Creating a Set](#2-creating-a-set)
3. [Properties of a Set](#3-properties-of-a-set)
4. [Internal Working of Sets (Hashing)](#4-internal-working-of-sets-hashing)
5. [Sets in Mathematics](#5-sets-in-mathematics)
6. [Set Operations: Methods and Operators](#6-set-operations-methods-and-operators)
7. [Adding and Deleting Elements](#7-adding-and-deleting-elements)
8. [Subset, Superset, Disjoint and Equality](#8-subset-superset-disjoint-and-equality)
9. [Traversal and Built-in Functions](#9-traversal-and-built-in-functions)
10. [Set Comprehension](#10-set-comprehension)
11. [frozenset: the Immutable Set](#11-frozenset-the-immutable-set)
12. [Advanced Topics](#12-advanced-topics)
13. [Mini Programs](#13-mini-programs)
14. [Quick Cheat Sheet](#14-quick-cheat-sheet)
15. [Common Mistakes](#15-common-mistakes)
16. [Practice Questions](#16-practice-questions)

---

## 1. What is a Set?

A **set** is an **unordered collection of distinct (unique) elements**, written inside **curly braces** `{ }`.

```python
L1 = [1, 2, 3, 4, 5]          # list  : square brackets
T1 = (1, 2, 3)                # tuple : round brackets
S1 = {1, 2, 3, 4, 5, 6}       # set   : curly braces
```

### Duplicates are removed automatically

```python
S2 = {1, 1, 2, 2, 3, 3, 4, 4}
print(S2)                      # {1, 2, 3, 4}
print(len(S2))                 # 4
```

### Key properties

| Property            | Meaning                                                           |
|---------------------|-------------------------------------------------------------------|
| **Unordered**       | elements have **no position**; the order of printing is not guaranteed |
| **Unique elements** | duplicates are **not allowed** (they are ignored)                 |
| **Mutable**         | you can **add and remove** elements                               |
| **No indexing / slicing** | `s[0]` and `s[1:3]` are **errors**                          |
| **Heterogeneous**   | elements can be of different types (but each must be **hashable**) |
| **Fast membership** | `x in s` is very fast (hash table)                                |

### Comparison of the four collections

| Feature          | List        | Tuple       | **Set**          | Dictionary        |
|------------------|-------------|-------------|------------------|-------------------|
| Brackets         | `[ ]`       | `( )`       | **`{ }`**        | `{k: v}`          |
| Ordered          | ✅          | ✅          | ❌               | ✅ (insertion order) |
| Duplicates       | ✅          | ✅          | ❌               | keys unique       |
| Mutable          | ✅          | ❌          | ✅               | ✅                |
| Indexing         | ✅          | ✅          | ❌               | by key            |
| Membership speed | slow, O(n)  | slow, O(n)  | **fast, O(1)**   | fast, O(1)        |

### When to use a set

- Remove **duplicates**.
- Test **membership** very quickly.
- Do **mathematical set operations**: union, intersection, difference.
- Find **common / different** items between collections.

Quick ways to build a set from other collections, and the set-like behaviour of `dict` views:

```python
a, b = [1, 2], [2, 3]
print({*a, *b})                 # {1, 2, 3}   unpacking into braces builds a set (Python 3.5+)
print(set(a) | set(b))          # {1, 2, 3}

d = {'x': 1, 'y': 2}
print(d.keys() & {'x', 'z'})    # {'x'}       dict.keys() / dict.items() views support set operators
print({'x', 'y'} == d.keys())   # True
```

When to pick which collection:

| You need...                                  | Use          |
|----------------------------------------------|--------------|
| order + duplicates + indexing                | `list`       |
| fixed record                                 | `tuple`      |
| uniqueness + fast `in` + set algebra         | **`set`**    |
| unique + remember the first-seen order       | `dict.fromkeys(items)` |
| key -> value lookup                          | `dict`       |

A set is essentially a **dict without values**: CPython stores only `(hash, key)` pairs in an open-addressed hash table. Unlike `dict` (insertion-ordered since 3.7) a set makes **no ordering promise at all**.

```python
import sys
print(sys.getsizeof(set()), sys.getsizeof(list()))   # e.g. 216 56   (CPython 3.11+, 64-bit; exact numbers vary by version)
print(sys.getsizeof(set(range(1000))))               # a few tens of KB: much bigger than the same list
```

- A set pays **memory** (empty slots, stored hashes) for **speed** (O(1) average lookup).
- Never write code or tests that depend on the printing order of a set; use `sorted(s)` or a `dict`.

---

## 2. Creating a Set

### Method 1: curly braces

```python
s1 = {1, 2, 3, 4, 5}
s5 = {5}                      # a set with one element
```

### Method 2: `set(iterable)`

Converts **any iterable** into a set (duplicates vanish).

```python
s2 = set([1, 2, 2, 3])
print(s2)                      # {1, 2, 3}

s3 = set('python')
print(s3)                      # {'p', 'y', 't', 'h', 'o', 'n'}   (order may differ)

print(set(range(1, 5)))        # {1, 2, 3, 4}
print(set((3, 3, 4)))          # {3, 4}
print(set({'a': 1, 'b': 2}))   # {'a', 'b'}    (dictionary keys)
print(set('hello'))            # 4 letters: h, e, l, o  (the second l is dropped)
```

`set()` takes **one** iterable:

```python
set(1, 2, 3)                   # ❌ TypeError: set expected at most 1 argument, got 3
set([1, 2, 3])                 # ✅
```

### ⚠️ The empty set: `set()`, NOT `{}`

```python
s4 = set()                     # ✅ empty set
print(s4)                      # set()
print(type(s4))                # <class 'set'>

d = {}                         # ❌ this is an empty DICTIONARY
print(type(d))                 # <class 'dict'>
```

An empty set is printed as **`set()`** (not `{}`).

### Mixed types

```python
S3 = {1, 2.3, 'Jack', True}
print(S3)
```

Look carefully: `True` is equal to `1`, so they count as **the same element**.

```python
print(S3)                      # {1, 2.3, 'Jack'}   (True was treated as a duplicate of 1)
print(len(S3))                 # 3
```

| Pair that collapses | Reason                                  |
|---------------------|-----------------------------------------|
| `1`, `True`, `1.0`  | `1 == True == 1.0` and they have the same hash |
| `0`, `False`, `0.0` | same                                    |

### Elements must be hashable (immutable)

```python
{1, 'a', (1, 2)}               # ✅ int, str, tuple are fine
{1, [2, 3]}                    # ❌ TypeError: unhashable type: 'list'
{1, {2, 3}}                    # ❌ TypeError: unhashable type: 'set'
{1, {'a': 1}}                  # ❌ TypeError: unhashable type: 'dict'
{(1, 2), (3, 4)}               # ✅ tuples of hashable items are fine
{frozenset({1, 2})}            # ✅ a frozenset can sit inside a set
```

### Checking the type and size

```python
s = {10, 20, 30}
print(type(s))                 # <class 'set'>
print(len(s))                  # 3
print(20 in s)                 # True
```

`set()` accepts any iterable, including generators and `map` objects. Unhashable items raise `TypeError` at build time.

```python
print(set(x for x in 'banana'))        # {'b', 'a', 'n'}   (order may vary)
print(set(map(str, [1, 1, 2])))        # {'1', '2'}
print({*()})                           # set()   unpacking nothing: a literal way to write an empty set
print(set([(1, 2), (1, 2)]))           # {(1, 2)}

try:
    set([(1, [2])])                    # a tuple that contains a list is NOT hashable
except TypeError as e:
    print(e)                           # unhashable type: 'list'
```

Hashability is **deep**: a tuple is hashable only if **all** of its items are.

**Literal vs constructor.** `{1, 2, 3}` compiles to a single `BUILD_SET` bytecode; `set([1, 2, 3])` needs a name lookup, builds a temporary list, then converts it, so the literal is faster.

**Constant folding.** In `if x in {1, 2, 3}:` the compiler replaces the set literal by a pre-built **`frozenset` constant**, so the set is not rebuilt on each execution.

**NaN is special.** Membership first checks identity (`is`), then equality. `nan != nan`, so:

```python
nan = float('nan')
print(len({nan, nan}))                         # 1   same object: identity check succeeds
print(len({float('nan'), float('nan')}))       # 2   two different objects, nan != nan
print(nan in {nan})                            # True   but float('nan') in {nan} would be False
```

---

## 3. Properties of a Set

### Unordered: no indexing, no slicing

```python
s = {10, 20, 30}
print(s[0])                    # ❌ TypeError: 'set' object is not subscriptable
print(s[0:2])                  # ❌ TypeError: 'set' object is not subscriptable
```

There is no "first" or "last" element, so positions make no sense.

### Printing order is not guaranteed

```python
print({'banana', 'apple', 'cherry'})    # e.g. {'cherry', 'banana', 'apple'}  (may differ on each run)
```

If you need an order, **sort** it (the result is a list):

```python
print(sorted({3, 1, 2}))                # [1, 2, 3]
```

### Mutable

```python
s = {1, 2, 3}
s.add(4)
s.remove(1)
print(s)                       # {2, 3, 4}
```

### Equality ignores order

```python
print({1, 2, 3} == {3, 2, 1})  # True
```

Because there is no index, use these idioms to look at elements:

```python
s = {10, 20, 30}
print(next(iter(s)))                   # one arbitrary element, without removing it
print(sorted(s)[0], min(s))            # 10 10   smallest element

import random
print(random.choice(sorted(s)))        # random element: random.choice(s) fails (sets cannot be indexed)
print(random.sample(sorted(s), 2))     # two distinct random elements
```

`random.sample(some_set, k)` was deprecated in 3.9 and **removed in 3.11**; convert with `sorted(...)` or `tuple(...)` first.

- A **set itself is not hashable**: `hash({1})` raises `TypeError`, which is why a set cannot be a set element or a dict key (use `frozenset`).
- Iteration order for a given set is **stable only while it is not modified**. Adding or removing may resize the table and change the order.
- String hashes are randomised per interpreter run (`PYTHONHASHSEED`). Set `PYTHONHASHSEED=0` to reproduce an order while debugging, but never rely on it in real code.
- An element's hash must **not change while it is in the set**. If you store a mutable object with a value-based `__hash__` and then mutate it, `x in s` silently starts returning `False`.

```python
print({1, 2} == frozenset({2, 1}))     # True   set and frozenset compare by content
try:
    hash({1})
except TypeError as e:
    print(e)                           # unhashable type: 'set'
```

---

## 4. Internal Working of Sets (Hashing)

A set is stored in a **hash table**. Instead of keeping elements in a row and searching one by one (like a list), Python **calculates where each element lives** from the element's **hash value**.

> Think of a library where the book's number tells you **exactly which shelf** it is on. You do not search every shelf.

### Step by step: `s.add(x)`

1. Compute `h = hash(x)`, an integer made from the element.
2. Convert it to a slot number in the table (roughly `h % table_size`).
3. If the slot is **empty**, store `x` there.
4. If the slot already holds an **equal** element, it is a duplicate: nothing is added.
5. If the slot holds a **different** element (a **collision**), try another slot (**probing**).

`x in s` does the same calculation and looks at that slot, so it takes **one step on average**, no matter how big the set is.

### A toy hash table (simplified)

```python
size = 8
table = [None] * size

def toy_add(x):
    i = hash(x) % size
    while table[i] is not None and table[i] != x:
        i = (i + 1) % size            # collision: try the next slot (linear probing)
    table[i] = x

def toy_contains(x):
    i = hash(x) % size
    while table[i] is not None:
        if table[i] == x:
            return True
        i = (i + 1) % size
    return False

for x in [10, 21, 5, 18]:
    toy_add(x)

print(table)
# [None, None, 10, 18, None, 21, 5, None]
```

How the numbers were placed:

| Element | `hash % 8` | What happened                                      | Final slot |
|---------|------------|----------------------------------------------------|------------|
| 10      | 2          | slot 2 empty                                       | 2          |
| 21      | 5          | slot 5 empty                                       | 5          |
| 5       | 5          | **collision** with 21 → try slot 6                 | 6          |
| 18      | 2          | **collision** with 10 → try slot 3                 | 3          |

```python
print(toy_contains(18))        # True   (starts at slot 2, finds it in slot 3)
print(toy_contains(99))        # False  (99 % 8 = 3 -> slot 3 holds 18, slot 4 is empty -> stop)
```

Reading the table from left to right gives `10, 18, 21, 5`, not the insertion order `10, 21, 5, 18`. **This is exactly why sets are "unordered".**

> Real CPython sets use a more clever probing strategy and resize automatically, but the idea is the same.

### Why are sets unordered?

The position of an element depends on its **hash value** and on collisions, **not** on when it was added. When the table fills up (about three-fifths full) Python **resizes** it and re-places every element, so the printing order can even change after you add more items.

### Why must elements be hashable?

- The slot is computed from `hash(x)`. If an object could **change**, its hash would change and Python could never find it again.
- Therefore only **immutable** objects (int, float, str, bool, None, tuple of hashables, frozenset) are allowed.
- The rule: **equal objects must have equal hashes**.

```python
print(hash(10))                # 10          (an int hashes to itself)
print(hash(1) == hash(1.0) == hash(True))      # True   -> they collide as "the same" element
hash([1, 2])                   # ❌ TypeError: unhashable type: 'list'
```

> String hashes are **randomised for each run of Python** (a security feature), so the order of a set of strings can differ between runs. Small integers keep a stable order, which is why `{3, 1, 2}` usually prints as `{1, 2, 3}`, but this is **not guaranteed**.

### Speed

| Operation                       | Average time          | Worst case |
|---------------------------------|-----------------------|------------|
| `x in s`, `s.add(x)`, `s.remove(x)`, `s.discard(x)` | **O(1)** | O(n) (many collisions) |
| `len(s)`                        | O(1)                  | O(1)       |
| iteration                       | O(n)                  |            |
| `a \| b` (union)                | O(len(a) + len(b))    |            |
| `a & b` (intersection)          | about O(min(len(a), len(b))) |     |
| `a - b` (difference)            | O(len(a))             |            |

Compare membership tests (run it yourself):

```python
import timeit

L = list(range(100000))
S = set(L)
print(timeit.timeit('99999 in L', globals=globals(), number=1000))   # slow: scans the list
print(timeit.timeit('99999 in S', globals=globals(), number=1000))   # tiny: one hash lookup
```

### Cost of the speed

Sets use **more memory** than lists or tuples (the table has empty slots) and **do not keep order**.

**Resizing is visible** if you watch the memory size jump as elements are added (the table doubles/quadruples when it becomes about 3/5 full):

```python
import sys
s = set()
last = sys.getsizeof(s)
for i in range(40):
    s.add(i)
    size = sys.getsizeof(s)
    if size != last:
        print(f'len={len(s):2}  size={size}')    # sizes jump at a few lengths (exact values vary by version)
        last = size
```

Why `x in s` can still be fast with collisions: the table is kept **sparse** (load factor under about 0.6), so most lookups hit on the first or second probe.

Details of CPython's `set` (Objects/setobject.c):

- Table size is always a **power of two** (minimum 8), so `hash & mask` replaces the slow `%`.
- Each slot stores `(key, hash)`. Keeping the hash means a **resize never recomputes hashes** and unequal hashes skip the costly `==` call.
- **Probing:** CPython first checks a short run of neighbouring slots (up to `LINEAR_PROBES = 9`, good for CPU cache) and then jumps using a perturbation of the high hash bits. This is better than the plain linear probing shown in the toy example.
- **Deletion** cannot just empty a slot (that would break probe chains), so the slot is marked with a **dummy** (tombstone). Dummies are cleaned on the next resize.
- **Worst case O(n):** if many keys share a hash, every operation degrades into a scan.

```python
import time

class BadHash:
    def __init__(self, v): self.v = v
    def __hash__(self): return 1                 # every object collides
    def __eq__(self, other): return self.v == other.v

def build(cls, n):
    t = time.perf_counter()
    s = {cls(i) for i in range(n)}
    return time.perf_counter() - t

class GoodHash(BadHash):
    def __hash__(self): return hash(self.v)

print(build(BadHash, 3000) > 10 * build(GoodHash, 3000))   # True   (quadratic vs linear)
```

This is also why hash-randomisation exists: it prevents attackers from crafting many colliding strings (a *hash-flooding* denial of service).

---

## 5. Sets in Mathematics

### The idea

In maths a set is a collection of **distinct** objects, with **no order** and **no repeats**. Python's `set` copies these rules.

```python
U = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10}      # universal set (everything we talk about)
A = {1, 2, 3, 5, 7}
B = {7, 8, 9, 10}
```

> 📝 In your notes `B = {7. 8,9,10}` has a full stop instead of a comma: `{7, 8, 9, 10}`.

`U` is the **universal set**. `A` and `B` are subsets of it (every element of `A` is in `U`).

### The four basic operations

| Operation                 | Maths symbol | Meaning                                         | Python        |
|---------------------------|--------------|-------------------------------------------------|---------------|
| **Union**                 | A ∪ B        | elements in **A or B** (or both)                | `A \| B`      |
| **Intersection**          | A ∩ B        | elements in **both A and B**                    | `A & B`       |
| **Difference**            | A − B        | elements in **A but not in B**                  | `A - B`       |
| **Symmetric difference**  | A Δ B        | elements in **exactly one** of A, B (not both)  | `A ^ B`       |
| Complement of A           | A′           | elements of U that are **not in A**             | `U - A`       |

### Venn diagram (as regions)

```
   A only            A ∩ B            B only
┌───────────┐    ┌───────────┐    ┌───────────┐
│ 1 2 3 5   │    │     7     │    │  8 9 10   │
└───────────┘    └───────────┘    └───────────┘
```

Which regions each operation selects:

| Operation | A only | A ∩ B | B only | Result for A, B above      |
|-----------|:------:|:-----:|:------:|----------------------------|
| `A \| B`  | ✅     | ✅    | ✅     | `{1, 2, 3, 5, 7, 8, 9, 10}`|
| `A & B`   | ❌     | ✅    | ❌     | `{7}`                      |
| `A - B`   | ✅     | ❌    | ❌     | `{1, 2, 3, 5}`             |
| `B - A`   | ❌     | ❌    | ✅     | `{8, 9, 10}`               |
| `A ^ B`   | ✅     | ❌    | ✅     | `{1, 2, 3, 5, 8, 9, 10}`   |

```python
U = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
A = {1, 2, 3, 5, 7}
B = {7, 8, 9, 10}

print(A | B)       # {1, 2, 3, 5, 7, 8, 9, 10}
print(A & B)       # {7}
print(A - B)       # {1, 2, 3, 5}
print(B - A)       # {8, 9, 10}
print(A ^ B)       # {1, 2, 3, 5, 8, 9, 10}
print(U - A)       # {4, 6, 8, 9, 10}    complement of A
```

Notice that **difference is not symmetric**: `A - B` and `B - A` are different. **Union, intersection and symmetric difference are symmetric**: `A | B == B | A`.

### Handy laws

```
A ∪ B = B ∪ A                    commutative
A ∩ B = B ∩ A
A Δ B = (A ∪ B) − (A ∩ B)
|A ∪ B| = |A| + |B| − |A ∩ B|    counting rule
```

```python
print(len(A | B) == len(A) + len(B) - len(A & B))     # True
print((A | B) - (A & B) == A ^ B)                      # True
```

More laws you can check in code (`U` is the universal set):

```python
U = set(range(1, 11))
A = {1, 2, 3, 5, 7}
B = {7, 8, 9, 10}
C = {2, 3, 4}

print(A & (B | C) == (A & B) | (A & C))      # True   distributive law
print(U - (A | B) == (U - A) & (U - B))      # True   De Morgan's law 1
print(U - (A & B) == (U - A) | (U - B))      # True   De Morgan's law 2
print(A | A == A, A & A == A)                # True True   idempotent
print(A - A, A ^ A)                          # set() set()
```

**Cartesian product** and the **power set** come from `itertools`, not from set operators:

```python
from itertools import chain, combinations, product

A, B = {1, 2}, {'x', 'y'}
print(sorted(product(sorted(A), sorted(B))))
# [(1, 'x'), (1, 'y'), (2, 'x'), (2, 'y')]       A x B has |A| * |B| elements

def powerset(items):
    items = sorted(items)
    return [set(c) for c in chain.from_iterable(combinations(items, r) for r in range(len(items) + 1))]

print(powerset({1, 2, 3}))
# [set(), {1}, {2}, {3}, {1, 2}, {1, 3}, {2, 3}, {1, 2, 3}]        2**3 = 8 subsets
```

A set with n elements has `2**n` subsets, so the power set grows very quickly.

---

## 6. Set Operations: Methods and Operators

### Overview

| Operation                | Method (returns a **new** set)    | Operator | In-place method              | In-place operator |
|--------------------------|-----------------------------------|----------|------------------------------|-------------------|
| Union                    | `union(*others)`                  | `\|`     | `update(*others)`            | `\|=`             |
| Intersection             | `intersection(*others)`           | `&`      | `intersection_update(*others)` | `&=`            |
| Difference               | `difference(*others)`             | `-`      | `difference_update(*others)` | `-=`              |
| Symmetric difference     | `symmetric_difference(other)`     | `^`      | `symmetric_difference_update(other)` | `^=`      |

- **Methods without `_update`** create and **return a new set**; the originals stay unchanged.
- **`_update` methods and `|= &= -= ^=`** **change the set in place** and return `None`.

### Test data

```python
s1 = {1, 2, 3, 5, 7}
s2 = {5, 7, 9, 10, 11}
```

### Union: all elements of both

```python
s3 = s1.union(s2)
print(s3)                      # {1, 2, 3, 5, 7, 9, 10, 11}
print(s1 | s2)                 # same
```

### Intersection: only the common elements

```python
s3 = s1.intersection(s2)
print(s3)                      # {5, 7}
print(s1 & s2)                 # same
```

### Difference: in the first, not in the second

```python
print(s1.difference(s2))       # {1, 2, 3}
print(s1 - s2)                 # {1, 2, 3}
print(s2 - s1)                 # {9, 10, 11}
```

### Symmetric difference: in exactly one of the two

```python
print(s1.symmetric_difference(s2))     # {1, 2, 3, 9, 10, 11}
print(s1 ^ s2)                         # same
```

### In-place versions

```python
a = {1, 2, 3, 5, 7}
a.intersection_update({5, 7, 9})
print(a)                       # {5, 7}            a itself changed

b = {1, 2, 3, 5, 7}
b.difference_update({5, 7, 9})
print(b)                       # {1, 2, 3}

c = {1, 2, 3}
c.symmetric_difference_update({3, 4})
print(c)                       # {1, 2, 4}

d = {1, 2}
d.update({2, 3})               # same as d |= {2, 3}
print(d)                       # {1, 2, 3}
```

Augmented operators:

```python
x = {1, 2, 3, 4}
x &= {2, 3, 4, 5}              # intersection_update   -> {2, 3, 4}
x -= {4}                       # difference_update     -> {2, 3}
x |= {10}                      # update                -> {2, 3, 10}
x ^= {3, 99}                   # symmetric_difference_update -> {2, 10, 99}
print(x)
```

> 📝 In your notes the operator list shows `-+`. There are only `-` (difference) and `^` (symmetric difference). **A set has no `+` operator**: `{1} + {2}` raises `TypeError: unsupported operand type(s) for +: 'set' and 'set'`. Use `|` for union.

### Methods accept any iterable, operators need sets

```python
s = {1, 2, 3}

print(s.union([3, 4, 5]))              # ✅ {1, 2, 3, 4, 5}   (a list is fine)
print(s.intersection('123', [2, 3]))   # works with several iterables
print(s | [4, 5])                      # ❌ TypeError: unsupported operand type(s) for |: 'set' and 'list'
print(s | set([4, 5]))                 # ✅ {1, 2, 3, 4, 5}
```

`union`, `intersection`, `difference` and `update` accept **several** iterables at once:

```python
print({1}.union({2}, {3}, [4]))                     # {1, 2, 3, 4}
print({1, 2, 3, 4}.difference({1}, {2}))            # {3, 4}
print({1, 2, 3}.intersection({2, 3, 4}, {3, 5}))    # {3}
```

### Operator precedence

From **highest to lowest**: `-`, then `&`, then `^`, then `|`. Use brackets to avoid surprises.

```python
print({1, 2} | {2, 3} ^ {3, 4})       # {1, 2, 4}   ^ is done first: {2, 3} ^ {3, 4} = {2, 4}, then {1, 2} | {2, 4}
print(({1, 2} | {2, 3}) ^ {3, 4})     # {1, 2, 4}   brackets first: {1, 2, 3} ^ {3, 4} = {1, 2, 4}
```

(Both give `{1, 2, 4}` here, but the order of evaluation is different, so always bracket mixed expressions.)

**Combine many sets at once** with the unbound methods and unpacking:

```python
sets = [{1, 2, 3}, {2, 3, 4}, {3, 4, 5}]

print(set().union(*sets))               # {1, 2, 3, 4, 5}
print(set.intersection(*sets))          # {3}
print(set.union(*sets))                 # {1, 2, 3, 4, 5}

# set.intersection(*[]) raises TypeError (no first set); guard against an empty list:
print(set.intersection(*sets) if sets else set())    # {3}
```

Functional alternative: `functools.reduce(set.__and__, sets)` (also needs a non-empty list).

- **Rebinding vs mutating.** `a |= b` mutates the existing object (visible through every alias). `a = a | b` creates a new set and rebinds only `a`.

```python
a = {1}; alias = a
a |= {2}
print(alias)                   # {1, 2}   same object was changed

a = {1}; alias = a
a = a | {2}
print(alias, a)                # {1} {1, 2}   alias still points at the old set
```

- **Result type.** The left operand decides: `set | frozenset` gives a `set`, `frozenset | set` gives a `frozenset`.
- **Operators return `NotImplemented`** for non-set operands, so `{1} | [2]` raises `TypeError`, whereas `{1}.union([2])` works. This protects you from accidental `list`/`str` mixing.
- **Cost.** `a & b` iterates over the **smaller** set and probes the larger, so `big & small` is fast. `a - b` iterates over `a` (the left one) and checks `b`. `a | b` copies one set and inserts the other.
- `a.isdisjoint(b)` stops at the **first** common element, so it is faster than `not (a & b)` which builds the whole intersection.

---

## 7. Adding and Deleting Elements

### Summary

| Method          | Purpose                                         | If it fails                |
|-----------------|-------------------------------------------------|----------------------------|
| `add(x)`        | add **one** element                             | `TypeError` if unhashable  |
| `update(iterable, ...)` | add **many** elements                   | `TypeError` if not iterable|
| `copy()`        | make a copy of the set                          |                            |
| `pop()`         | remove and **return an arbitrary** element      | `KeyError` if empty        |
| `discard(x)`    | remove `x` if present                           | **no error** if absent     |
| `remove(x)`     | remove `x`                                      | `KeyError` if absent       |
| `clear()`       | remove everything                               |                            |

### `add(element)`: one element

```python
s1 = {1, 2, 3}
s1.add(40)
print(s1)              # {1, 2, 3, 40}

s1.add(2)              # already there: nothing happens, no error
print(s1)              # {1, 2, 3, 40}

s1.add((7, 8))         # a tuple is ONE hashable element
print(s1)              # {1, 2, 3, 40, (7, 8)}
```

`add()` takes **exactly one** argument and it must be hashable:

```python
s1.add(60, 70)         # ❌ TypeError: set.add() takes exactly one argument (2 given)
s1.add([60, 70])       # ❌ TypeError: unhashable type: 'list'
s1.add((60, 70))       # ✅ adds the tuple (60, 70)
```

### `update(iterable)`: many elements

```python
s1 = {1, 2, 3}

s1.update([60, 70])
print(s1)              # {1, 2, 3, 60, 70}

s1.update({70, 80}, (90,))         # several iterables at once
print(s1)              # {1, 2, 3, 60, 70, 80, 90}
```

The argument must be **iterable**:

```python
s1.update(60, 70)      # ❌ TypeError: 'int' object is not iterable
s1.update([60, 70])    # ✅
```

A **string is an iterable of characters**, so each character is added separately:

```python
s1 = {1, 2, 3}
s1.update('ruby')
print(s1)              # {1, 2, 3, 'r', 'u', 'b', 'y'}

s1 = {1, 2, 3}
s1.add('ruby')         # one element: the whole word
print(s1)              # {1, 2, 3, 'ruby'}
```

> 📝 In your notes `s1.updaet('ruby')` is a typo for `update`.

#### `add` vs `update`

| Call                   | Effect                                  |
|------------------------|-----------------------------------------|
| `s.add('ruby')`        | adds one element `'ruby'`               |
| `s.update('ruby')`     | adds `'r'`, `'u'`, `'b'`, `'y'`         |
| `s.add(5)`             | adds 5                                  |
| `s.update(5)`          | ❌ error (an int is not iterable)       |
| `s.update([5])`        | adds 5                                  |

### `copy()`: an independent copy

```python
s1 = {1, 2, 3}
s2 = s1.copy()

s2.add(99)
print(s1)              # {1, 2, 3}         unchanged
print(s2)              # {1, 2, 3, 99}
print(id(s1) == id(s2))# False   two different set objects
```

Compare with plain assignment (the **same** set under two names):

```python
s3 = s1
s3.add(50)
print(s1)              # {1, 2, 3, 50}     changed!
print(id(s1) == id(s3))# True
```

`copy()` is a shallow copy, which is enough because set elements are immutable. Other ways: `set(s1)`, `s1 | set()`.

### `pop()`: remove an arbitrary element

Removes **one element** and **returns** it. Because sets have no order, you **cannot know which one**.

```python
s1 = {10, 20, 30}
x = s1.pop()
print(x)               # one of 10, 20, 30 (often 10 in CPython, but never rely on it)
print(s1)              # the remaining two

s1.pop()               # removes another one
print(s1)              # one element left
```

Popping an empty set:

```python
set().pop()            # ❌ KeyError: 'pop from an empty set'
```

> `pop()` on a **list** removes the **last** element; on a **set** the removed element is **arbitrary**. There is no index argument.

### `discard(x)` and `remove(x)`: delete a specific element

```python
s1 = {10, 20, 30}

s1.discard(20)
print(s1)              # {10, 30}

s1.discard(70)         # 70 is not in the set: silently does nothing
print(s1)              # {10, 30}

s1.remove(30)
print(s1)              # {10}

s1.remove(70)          # ❌ KeyError: 70
```

`discard()` needs an argument:

```python
s1.discard()           # ❌ TypeError: set.discard() takes exactly one argument (0 given)
```

| Method        | If the element is **missing**      | Use when...                              |
|---------------|------------------------------------|------------------------------------------|
| `discard(x)`  | nothing happens                    | you do not care whether it was there     |
| `remove(x)`   | **`KeyError`**                     | a missing element would be a bug         |

### `clear()`: remove everything

```python
s1 = {1, 2, 3}
s1.clear()
print(s1)              # set()          ← an empty set prints as set(), not {}
print(len(s1))         # 0
```

### `del`

```python
s = {1, 2, 3}
del s                  # deletes the NAME s (the set is gone)
print(s)               # ❌ NameError: name 's' is not defined
```

(`del s[0]` is an error, since sets have no indexes.)

Handy patterns:

```python
s = {1, 2, 3}

# 1. did add() insert something new?  (add returns None, so compare sizes)
before = len(s)
s.add(3)
print(len(s) > before)                  # False   3 was already there

# 2. drain a set
work = {'a', 'b', 'c'}
while work:
    item = work.pop()                   # arbitrary order
    print('processing', item)

# 3. EAFP: remove and handle a missing element
try:
    s.remove(99)
except KeyError as e:
    print('missing:', e)                # missing: 99

# 4. all mutators return None
print(s.add(10), s.discard(10), s.update([7]))     # None None None
```

- **Unhashable set arguments are converted.** `in`, `remove`, `discard` quietly turn a *set* argument into a temporary `frozenset`, so you can look up a frozenset element with a plain set:

```python
groups = {frozenset({1, 2}), frozenset({3})}
print({1, 2} in groups)                 # True
groups.remove({3})                      # works (no TypeError)
print(groups)                           # {frozenset({1, 2})}
```

- **`discard`/`remove`/`pop` leave tombstones** (dummy slots). A set that you repeatedly fill and drain can become cluttered until the next resize; `clear()` resets the table.
- **`pop()` is amortised O(1)** (CPython remembers a "finger" position so successive pops do not rescan from slot 0).
- `update()` with a set or dict argument can pre-size the table, so `s.update(big_iterable)` is faster than a Python-level loop of `add()` calls.
- Thread safety: single operations like `add` are atomic under the GIL, but a check-then-act pair (`if x not in s: s.add(x)`) is **not**; use a lock for shared sets.

---

## 8. Subset, Superset, Disjoint and Equality

| Meaning                              | Method               | Operator     |
|--------------------------------------|----------------------|--------------|
| **A is a subset of B** (all of A is in B) | `A.issubset(B)`  | `A <= B`     |
| **A is a proper subset of B** (subset and not equal) |    | `A < B`      |
| **A is a superset of B**             | `A.issuperset(B)`    | `A >= B`     |
| **A is a proper superset of B**      |                      | `A > B`      |
| **No common elements**               | `A.isdisjoint(B)`    |              |
| **Same elements**                    |                      | `A == B`     |

```python
A = {1, 2}
B = {1, 2, 3}

print(A.issubset(B), A <= B)        # True True
print(A < B)                        # True    proper subset
print(A < A, A <= A)                # False True
print(B.issuperset(A), B >= A)      # True True
print({1, 2}.isdisjoint({3, 4}))    # True
print({1, 2}.isdisjoint({2, 3}))    # False   (2 is common)
print({1, 2, 3} == {3, 2, 1})       # True
print(set() <= A)                   # True    the empty set is a subset of every set
```

> ⚠️ `<` and `>` mean **subset / superset**, not "smaller / bigger" like with lists. Two sets can be unrelated, so both comparisons can be `False`:

```python
print({1, 2} < {3, 4}, {1, 2} > {3, 4}, {1, 2} == {3, 4})    # False False False
```

Methods accept any iterable: `{1, 2}.issubset([1, 2, 3])` is `True`.

Typical uses: permission checks, validating input keys, testing feature flags.

```python
required = {'name', 'email'}
form = {'name': 'Asha', 'email': 'a@x.com', 'phone': '123'}

print(required <= form.keys())                  # True    all required keys present
print(form.keys() - required)                   # {'phone'}   the optional extras
print(required.isdisjoint({'age', 'city'}))     # True
```

- The comparison operators implement a **partial order**: for unrelated sets all of `<`, `>`, `==` are `False`. Therefore **sorting a list of sets does not produce a meaningful order**, and `max([{1}, {2}])` just returns the first.
- Operators need sets on both sides, methods accept any iterable:

```python
print({1, 2}.issubset([1, 2, 3]))      # True
try:
    {1, 2} <= [1, 2, 3]
except TypeError as e:
    print(e)                           # '<=' not supported between instances of 'set' and 'list'
```

- `A <= B` and `A.issubset(B)` first compare lengths: if `len(A) > len(B)` the answer is `False` immediately, without scanning.
- `A == B` for sets of different sizes is `False` in O(1).

---

## 9. Traversal and Built-in Functions

### Traversal

```python
s = {10, 20, 30}

for x in s:
    print(x)               # order is arbitrary

for x in sorted(s):        # sorted order (a list is produced)
    print(x)

for i, x in enumerate(s):  # i is just a counter, NOT a position in the set
    print(i, x)
```

You **cannot** use `range(len(s))` with `s[i]`, because there are no indexes.

### Built-in functions

```python
s = {4, 1, 7, 3}

print(len(s))              # 4
print(min(s), max(s))      # 1 7
print(sum(s))              # 15
print(sorted(s))           # [1, 3, 4, 7]
print(sorted(s, reverse=True))   # [7, 4, 3, 1]
print(list(s))             # a list in the set's internal order
print(tuple(s))            # a tuple
print(any({0, 1}), all({0, 1}))  # True False
print(3 in s, 9 not in s)  # True True
```

### Removing duplicates from a list

```python
L = [3, 1, 3, 2, 1]
print(list(set(L)))                 # e.g. [1, 2, 3]   (order not kept)
print(sorted(set(L)))               # [1, 2, 3]
print(list(dict.fromkeys(L)))       # [3, 1, 2]       (keeps first-seen order)
```

Sorting a set with a key, and picking elements with `min`/`max`:

```python
words = {'pear', 'fig', 'banana', 'kiwi'}

print(sorted(words, key=len))                           # ['fig', 'pear', 'kiwi', 'banana']  (ties: arbitrary order)
print(sorted(words, key=lambda w: (len(w), w)))         # ['fig', 'kiwi', 'pear', 'banana']  (ties broken alphabetically)
print(max(words, key=len), min(words))                  # banana banana
print({len(w): w for w in words}[3])                    # fig
print(list(map(str.upper, sorted(words))))              # ['BANANA', 'FIG', 'KIWI', 'PEAR']
```

**De-duplicating while keeping order** (the `seen` idiom) and what to do with **unhashable** items:

```python
L = [3, 1, 3, 2, 1]
seen = set()
print([x for x in L if not (x in seen or seen.add(x))])   # [3, 1, 2]   (seen.add returns None -> falsy)

# unhashable items (e.g. lists): convert each to a hashable key
rows = [[1, 2], [3], [1, 2]]
seen = set()
unique_rows = []
for r in rows:
    key = tuple(r)
    if key not in seen:
        seen.add(key)
        unique_rows.append(r)
print(unique_rows)                                         # [[1, 2], [3]]
```

**Multisets.** A set forgets counts. Use `collections.Counter` when counts matter; its `&` and `|` operators are multiset min / max:

```python
from collections import Counter
print(Counter('aab') & Counter('abb'))         # Counter({'a': 1, 'b': 1})
print(Counter('listen') == Counter('silent'))  # True   (anagram check that respects repeated letters)
```

---

## 10. Set Comprehension

### Syntax

```python
{ expression  for  item  in  iterable }
{ expression  for  item  in  iterable  if  condition }
```

Same idea as a list comprehension, but with **curly braces**, and the result is a **set** (so **duplicates disappear**).

```python
s = {x * x for x in range(1, 6)}
print(s)                               # {1, 4, 9, 16, 25}
```

### Duplicates are removed

```python
print({x % 5 for x in range(20)})                 # {0, 1, 2, 3, 4}
print({x * x for x in range(-3, 4)})              # {0, 1, 4, 9}     (-3..3 give repeated squares)
print([x * x for x in range(-3, 4)])              # [9, 4, 1, 0, 1, 4, 9]   list keeps duplicates
```

### With strings

```python
print({c.lower() for c in 'HelloWorld' if c.isalpha()})
# {'h', 'e', 'l', 'o', 'w', 'r', 'd'}     (order may vary)

words = ['apple', 'fig', 'kiwi', 'pear', 'plum']
print({len(w) for w in words})                    # {3, 4, 5}
print({w[0] for w in words})                      # {'a', 'f', 'k', 'p'}
```

### With a condition

```python
print({x for x in range(1, 21) if x % 3 == 0})            # {3, 6, 9, 12, 15, 18}
print({n for n in range(2, 20) if all(n % i for i in range(2, n))})
# {2, 3, 5, 7, 11, 13, 17, 19}      (primes)
```

### With if-else (value chosen at the front)

```python
print({'even' if x % 2 == 0 else 'odd' for x in range(6)})     # {'even', 'odd'}
```

### Nested loops

```python
rows = [[1, 2], [2, 3], [3, 4]]
print({x for row in rows for x in row})               # {1, 2, 3, 4}   (flatten + unique)
print({(i, j) for i in range(2) for j in range(2)})   # {(0,0), (0,1), (1,0), (1,1)}
```

### From another set

```python
a = {1, 2, 3, 4}
print({x for x in a if x % 2 == 0})                   # {2, 4}
print({x + 10 for x in a})                            # {11, 12, 13, 14}
```

### Set vs dict comprehension (do not confuse)

| Code                          | Creates      |
|-------------------------------|--------------|
| `{x for x in range(3)}`       | **set**      |
| `{x: x * x for x in range(3)}`| **dict** (key: value) |
| `{}`                          | empty **dict** |

### Empty result

```python
print({x for x in []})        # set()
```

### Comparison of comprehension types

| Kind        | Syntax                   | Duplicates | Ordered |
|-------------|--------------------------|------------|---------|
| List        | `[x for x in ...]`       | kept       | ✅      |
| **Set**     | `{x for x in ...}`       | removed    | ❌      |
| Dictionary  | `{k: v for ...}`         | keys unique| ✅      |
| Generator   | `(x for x in ...)`       | kept       | lazy    |

Comprehensions can be nested and filtered. A set comprehension builds the set **directly** (no intermediate list).

```python
matrix = [[1, 2, 2], [3, 3, 4]]
print({x for row in matrix for x in row})                  # {1, 2, 3, 4}
print({(x, y) for x in range(3) for y in range(3) if x < y})   # {(0, 1), (0, 2), (1, 2)}
print({x for x in range(20) if x % 2 == 0 if x % 3 == 0})  # {0, 6, 12, 18}   (order may vary)  two ifs = and
```

`set(x * x for x in data)` (a generator passed to `set`) gives the same result; the comprehension is slightly faster and more readable.

- A comprehension runs in its **own scope**: the loop variable does not leak (Python 3). The **walrus** operator `:=` is the exception: it binds in the **enclosing** scope (PEP 572).
- Results must be hashable: `{[x] for x in range(3)}` raises `TypeError: unhashable type: 'list'`.
- Async comprehensions: `{x async for x in aiter()}` inside an `async def`.

```python
data = ['a1', 'b2', 'a3']
print({y for x in data if (y := x[0]) != 'b'})    # {'a'}
print(y)                                          # a    (the walrus variable leaked into this scope)

print({i for i in range(3)} | {i for i in range(2, 5)})   # {0, 1, 2, 3, 4}
```

- Memory: the comprehension holds only the set; a generator + `set()` is equivalent. For huge inputs where you only need a membership test or a count, consider streaming into a `seen` set instead of building intermediate lists.

---

## 11. frozenset: the Immutable Set

A **frozenset** is a set that **cannot change** and is **hashable**.

```python
fs = frozenset([1, 2, 3, 2])
print(fs)                      # frozenset({1, 2, 3})
print(2 in fs, len(fs))        # True 3

fs.add(4)                      # ❌ AttributeError: 'frozenset' object has no attribute 'add'
```

| Feature                  | `set`          | `frozenset`           |
|--------------------------|----------------|-----------------------|
| Mutable                  | ✅             | ❌                    |
| Methods that change it (`add`, `remove`, `pop`, `update`, `clear`...) | ✅ | ❌ |
| Operations (`\|`, `&`, `-`, `^`, `issubset`...) | ✅ | ✅ (return a new frozenset) |
| Can be a dictionary key  | ❌             | ✅                    |
| Can be an element of a set | ❌           | ✅                    |

```python
groups = {frozenset({1, 2}), frozenset({3})}       # a "set of sets"
d = {frozenset({'a', 'b'}): 'pair'}                # frozenset as a key

print(frozenset({1, 2}) | {3})                     # frozenset({1, 2, 3})   (type of the left operand)
print(frozenset({1, 2}) == {1, 2})                 # True
```

Typical uses: a **set of sets**, a **dictionary key** made of several unordered values, and "frozen" constants.

```python
fs = frozenset({'read', 'write'})
perms = {fs: 'editor'}                      # dict key
print(perms[frozenset({'write', 'read'})])  # editor    (order does not matter)

ALLOWED = frozenset({'png', 'jpg'})         # constant that nobody can modify by accident
print('png' in ALLOWED)                     # True
print(sorted(ALLOWED | {'gif'}))            # ['gif', 'jpg', 'png']   result is a new frozenset
```

`frozenset` has all the **read-only** set methods: `union`, `intersection`, `difference`, `symmetric_difference`, `issubset`, `issuperset`, `isdisjoint`, `copy`.

- `hash(frozenset)` is computed from the element hashes with an **order-independent** (commutative) mix and then **cached**, so two equal frozensets always have equal hashes.
- Because arguments of `functools.lru_cache` / `functools.cache` must be hashable, pass a `frozenset` instead of a `set`.
- A frozenset is the right type for a **graph edge** that does not care about direction: `frozenset({a, b})`.
- The `in {…}` literal optimisation (see section 2) produces a `frozenset` constant.

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def total(items):                           # items must be hashable
    return sum(items)

print(total(frozenset({1, 2, 3})))          # 6
print(hash(frozenset({1, 2})) == hash(frozenset({2, 1})))   # True
print(frozenset({1, 2}) | {3}, {3} | frozenset({1, 2}))
# frozenset({1, 2, 3}) {1, 2, 3}      the left operand decides the result type
```

---

## 12. Advanced Topics

**1. `True`, `1` and `1.0` are the same element**

```python
print({1, True, 1.0, 2})          # {1, 2}
print({0, False, 0.0})            # {0}
```

The first value inserted is the one kept.

**2. Sets inside sets are impossible, so use frozenset or tuples**

```python
pairs = {(1, 2), (2, 1)}                  # two different tuples
unordered_pairs = {frozenset({1, 2}), frozenset({2, 1})}
print(len(pairs), len(unordered_pairs))   # 2 1
```

**3. Duplicates in a list: detect and find them**

```python
L = [1, 2, 3, 2, 4, 1]
print(len(L) != len(set(L)))              # True    (has duplicates)

seen, dups = set(), set()
for x in L:
    if x in seen:
        dups.add(x)
    else:
        seen.add(x)
print(dups)                               # {1, 2}
```

**4. `set` and `sorted` together**

`sorted(set(L))` is a very common idiom: **unique values in ascending order**.

```python
print(sorted(set([5, 3, 5, 1])))          # [1, 3, 5]
```

**5. Fast lookup tables**

```python
allowed = {'admin', 'editor', 'author'}   # build once
role = 'editor'
if role in allowed:                       # O(1) check
    print('access granted')               # access granted
```

Converting a big list to a set **once** and then doing many `in` checks is much faster than checking the list each time.

**6. Modifying a set while looping over it is an error**

```python
s = {1, 2, 3}
for x in s:
    s.add(x + 10)       # ❌ RuntimeError: Set changed size during iteration

s = {1, 2, 3}
for x in list(s):       # ✅ loop over a copy
    s.add(x + 10)
print(sorted(s))        # [1, 2, 3, 11, 12, 13]
```

**7. Removing elements that match a condition**

```python
s = {1, 2, 3, 4, 5, 6}
s = {x for x in s if x % 2 == 0}          # keep evens -> {2, 4, 6}
print(s)                                  # {2, 4, 6}
# or in place:
s.difference_update({x for x in s if x > 4})
print(s)                                  # {2, 4}
```

**8. Sets of tuples (points, edges, visited cells)**

```python
visited = {(0, 0), (0, 1)}
visited.add((1, 1))
print((0, 1) in visited)                  # True
```

**9. Graph traversal with a visited set (BFS)**

```python
from collections import deque

graph = {'A': ['B', 'C'], 'B': ['D'], 'C': ['D'], 'D': []}
visited, queue = {'A'}, deque(['A'])
order = []
while queue:
    node = queue.popleft()
    order.append(node)
    for nxt in graph[node]:
        if nxt not in visited:          # O(1) check keeps BFS linear
            visited.add(nxt)
            queue.append(nxt)
print(order)                            # ['A', 'B', 'C', 'D']
```

**10. Custom classes in sets: `__hash__` and `__eq__`**

An object is hashable only if it defines `__hash__` and `__eq__` consistently (equal objects must have equal hashes). Mutable objects should not be hashed by their changing fields. `@dataclass(frozen=True)` generates both for you.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Point:
    x: int
    y: int

print(len({Point(1, 2), Point(1, 2), Point(2, 1)}))    # 2   equal points collapse

class Bad:
    def __init__(self, v): self.v = v
    def __eq__(self, o): return self.v == o.v          # defines __eq__ but not __hash__ ...
try:
    {Bad(1)}
except TypeError as e:
    print(e)                                           # unhashable type: 'Bad'   (__hash__ is set to None)
```

**11. Mutating a stored element breaks lookups**

```python
class Box:
    def __init__(self, v): self.v = v
    def __eq__(self, o): return self.v == o.v
    def __hash__(self): return hash(self.v)

b = Box(1)
s = {b}
b.v = 2                              # hash changes while b is inside s
print(b in s)                        # False   looked in the wrong slot
print(len(s))                        # 1       it is still stored (a "lost" element)
```

**12. Type hints and the `collections.abc` interfaces**

```python
from collections.abc import Set, MutableSet

def unique(items: list[int]) -> set[int]:         # built-in generics: Python 3.9+
    return set(items)

def common(a: Set[int], b: Set[int]) -> Set[int]:  # accepts set AND frozenset
    return a & b

print(unique([1, 1, 2]), common({1, 2}, frozenset({2, 3})))   # {1, 2} {2}
```

**13. Pattern matching (3.10+)**: match sets by value or test a type

```python
def describe(x):
    match x:
        case set() | frozenset() if not x:
            return 'empty set'
        case set():
            return f'set of {len(x)}'
        case frozenset():
            return 'frozen'
        case _:
            return 'other'

print(describe(set()), describe({1, 2}), describe(frozenset({1})), describe([1]))
# empty set set of 2 frozen other
```

**14. Performance rule of thumb**

```python
import timeit
setup = 'L = list(range(10000)); S = set(L)'
print(timeit.timeit('9999 in L', setup, number=2000) > timeit.timeit('9999 in S', setup, number=2000))   # True
```

Build the set **once** (cost O(n)); if you test membership only once or twice, a list is just as good.

---

## 13. Mini Programs

**1. Remove duplicates (keeping order)**

```python
L = [3, 1, 3, 2, 1]
print(list(dict.fromkeys(L)))             # [3, 1, 2]
```

**2. Common elements of two lists**

```python
a = [1, 2, 3, 4]
b = [3, 4, 5]
print(set(a) & set(b))                    # {3, 4}
```

**3. Count unique words**

```python
text = 'the cat and the hat'
print(len(set(text.split())))             # 4
```

**4. Which numbers are missing from 1..10?**

```python
print(set(range(1, 11)) - {1, 2, 4, 7, 10})     # {3, 5, 6, 8, 9}
```

**5. Check a pangram (all letters used)**

```python
text = 'The quick brown fox jumps over the lazy dog'
alphabet = set('abcdefghijklmnopqrstuvwxyz')
print(alphabet <= set(text.lower()))      # True
```

**6. Vowels present in a word**

```python
print(set('education') & set('aeiou'))    # {'a', 'e', 'i', 'o', 'u'}  (all five)
```

**7. Students in subjects**

```python
maths = {'Asha', 'Ravi', 'Meena'}
physics = {'Ravi', 'Kiran'}

print(maths & physics)       # {'Ravi'}                          both
print(maths | physics)       # {'Asha', 'Ravi', 'Meena', 'Kiran'}  either
print(maths - physics)       # {'Asha', 'Meena'}                 maths only
print(maths ^ physics)       # {'Asha', 'Meena', 'Kiran'}        exactly one subject
```

**8. Permission check (subset)**

```python
required = {'read', 'write'}
granted = {'read', 'write', 'exec'}
print(required <= granted)                # True
```

**9. Unique characters of a string, sorted**

```python
print(sorted(set('mississippi')))         # ['i', 'm', 'p', 's']
```

**10. Check if all elements of a list are unique**

```python
def all_unique(L):
    return len(L) == len(set(L))

print(all_unique([1, 2, 3]), all_unique([1, 2, 2]))     # True False
```

**11. Largest group / shared interests**

```python
interests = {'Asha': {'chess', 'music'}, 'Ravi': {'music', 'cricket'}, 'Meena': {'music', 'chess', 'art'}}

common = set.intersection(*interests.values())
print(common)                                        # {'music'}   everyone likes it
print(set().union(*interests.values()) - common)     # {'chess', 'cricket', 'art'}  (order may vary)
```

**12. Find the missing and extra ids**

```python
expected = set(range(1, 8))
received = {1, 2, 4, 4, 7, 9}
print(sorted(expected - received), sorted(received - expected))   # [3, 5, 6] [9]
```

**13. Tag-based search with set algebra (inverted index)**

```python
docs = {1: 'red apple pie', 2: 'green apple', 3: 'red cherry pie'}

index = {}
for doc_id, text in docs.items():
    for word in text.split():
        index.setdefault(word, set()).add(doc_id)

print(index['apple'] & index['red'])                  # {1}         red AND apple
print(sorted(index['pie'] | index['green']))          # [1, 2, 3]   pie OR green
print(sorted(index['red'] - index['pie']))            # []          red but NOT pie
```

**14. Anagram groups with a sorted-letters signature**

```python
from collections import defaultdict

words = ['listen', 'silent', 'enlist', 'google', 'gogole']
groups = defaultdict(list)
for w in words:
    groups[''.join(sorted(w))].append(w)       # sorted letters are a hashable signature
print(list(groups.values()))
# [['listen', 'silent', 'enlist'], ['google', 'gogole']]
```

**15. Connected components with sets**

```python
edges = [(1, 2), (2, 3), (4, 5)]
components = []
for a, b in edges:
    merged = {a, b}
    rest = []
    for comp in components:
        if comp & merged:
            merged |= comp
        else:
            rest.append(comp)
    components = rest + [merged]
print(components)                              # [{1, 2, 3}, {4, 5}]
```

---

## 14. Quick Cheat Sheet

```text
CREATE      {1, 2, 3}     set()  ← empty set ({} is a dict!)     set(iterable)
PROPERTIES  unordered · unique · mutable · no indexing/slicing · elements must be hashable
            1 == True == 1.0 count as ONE element

ADD         s.add(x)                 one element (hashable)
            s.update(iterable, ...)  many elements (a string adds its characters)
COPY        s.copy()

REMOVE      s.discard(x)   no error if missing        s.remove(x)   KeyError if missing
            s.pop()        arbitrary element, KeyError if empty         s.clear()

OPERATIONS  union         |    update                       |=
            intersection  &    intersection_update          &=
            difference    -    difference_update            -=
            symmetric_difference  ^   symmetric_difference_update   ^=
            (methods accept any iterable; operators need sets;  there is NO + operator)

RELATIONS   issubset <=    issuperset >=    isdisjoint    <  >  proper    ==  equal

COMPREHENSION  {x for x in iterable if cond}     (no duplicates)      {k: v ...} is a dict
FROZENSET   frozenset(iterable)   immutable, hashable (can be a key / set element)

SPEED       in / add / remove  → O(1) average        sorted(s) → list
```

```text
INTERMEDIATE
  set.union(*sets)  set.intersection(*sets)   combine many sets
  {*a, *b}                                    unpack into a set
  d.keys() & other                            dict views are set-like
  a.isdisjoint(b)                             fastest "no overlap" test
  frozenset(...)                              hashable set (dict key / set element / lru_cache arg)
  seen = set(); [x for x in L if not (x in seen or seen.add(x))]     ordered de-duplication
```

```text
ADVANCED
  hash table: stores (hash, key), size = power of 2, resize at ~3/5 full, tombstones on delete
  a |= b mutates (aliases see it);  a = a | b rebinds
  set | frozenset -> set,  frozenset | set -> frozenset   (left operand decides)
  <  <=  >  >=  are SUBSET tests (partial order), not size comparisons
  custom class: define __eq__ AND __hash__ (or @dataclass(frozen=True)); never mutate hashed fields
  x in {1, 2, 3} -> compiler uses a frozenset constant;   NaN: identity first, then ==
  random.choice / sample need a sequence: sorted(s) or tuple(s) first (sample(set) removed in 3.11)
```

---

## 15. Common Mistakes

| Mistake                                              | Fix                                                        |
|------------------------------------------------------|------------------------------------------------------------|
| `s = {}` for an empty set                            | `s = set()`                                                |
| `s[0]`, `s[1:3]`                                     | sets have no order; convert: `sorted(s)[0]`                |
| Expecting a fixed print order                        | use `sorted(s)` when order matters                         |
| `{1, [2, 3]}` or `s.add([1, 2])`                     | elements must be hashable: use a tuple                     |
| `{1, 2, {3, 4}}`                                     | use `frozenset({3, 4})`                                    |
| Expecting `1` and `True` to be different elements    | they are equal, so only one is kept                        |
| `s.add(60, 70)`                                      | `add` takes one argument: `s.update([60, 70])`             |
| `s.update(60, 70)`                                   | arguments must be iterables: `s.update([60, 70])`          |
| `s.update('ruby')` expecting the word                | adds characters; use `s.add('ruby')`                       |
| `updaet`, `symmetic_differnce`, `{7. 8, 9}`          | typos: `update`, `symmetric_difference`, `{7, 8, 9}`       |
| `s1 + s2`, or `-+`                                   | `s1 \| s2` for union, `s1 - s2` for difference             |
| `s \| [1, 2]` with an operator                       | convert the list `s \| set([1, 2])` or use `s.union([1, 2])` |
| Forgetting that `intersection()` etc. return a **new** set | assign it, or use `intersection_update`             |
| `s = s.update(...)`                                  | `update` returns `None`; just call `s.update(...)`         |
| `s.remove(x)` when `x` may be absent                 | `s.discard(x)`                                             |
| `s.discard()` with no argument                       | `s.discard(x)`                                             |
| `s.pop()` expecting the last or smallest element     | it is arbitrary                                            |
| `s.pop()` on an empty set                            | check `if s:` first                                        |
| `print(set())` expecting `{}`                        | an empty set prints as `set()`                             |
| Changing a set while looping over it                 | loop over `list(s)` or use a comprehension                 |
| `s2 = s1` expecting a copy                           | `s2 = s1.copy()`                                           |
| Using `<` to mean "smaller size"                     | `<` means proper subset                                    |
| Mixing mixed-type sets and then sorting              | `sorted({1, 'a'})` raises `TypeError`                      |
| `list(set(L))` expecting the original order          | use `list(dict.fromkeys(L))`                               |

| Mistake                                                    | Why / Fix                                                          |
|------------------------------------------------------------|--------------------------------------------------------------------|
| `s \|= [1, 2]` (augmented operator with a list)           | `TypeError`: `\|=` needs a set too; use `s.update([1, 2])`          |
| `for x in s: s.discard(x)`                                 | `RuntimeError`; iterate over `list(s)` or build a new set          |
| `set.intersection(*[])`                                    | `TypeError`; check the list is not empty first                     |
| `if x not in seen: seen.add(x)` in threads                 | not atomic; guard with a `Lock`                                    |
| `random.choice(s)`                                         | sets are not indexable: `random.choice(tuple(s))`                  |
| testing `a < b` to "sort" sets                             | partial order, not a size or total ordering                        |

| Mistake                                                    | Why / Fix                                                          |
|------------------------------------------------------------|--------------------------------------------------------------------|
| class defines `__eq__` but not `__hash__`                  | instances become unhashable; define both (or use a frozen dataclass) |
| mutating an object after putting it in a set               | its hash changes and `in` fails; keep hashed fields immutable      |
| using a set to count occurrences                           | a set forgets counts; use `collections.Counter`                    |
| relying on set order in tests or output files              | nondeterministic across runs (hash randomisation); sort first      |
| `{nan}` membership with a different NaN object             | `float('nan') in {nan}` is `False` (nan != nan, different objects) |
| building `set(huge_list)` just for one `in` check          | O(n) to build; a list scan is as cheap for a single test           |

---

## 16. Practice Questions

Ten questions, grouped by level. Try each before opening the answer.

1. How do you create an empty set, and why is `{}` wrong?
2. What is `len({1, True, '1', 1.0})`?
3. What is the difference between `discard(x)` and `remove(x)`?

4. Why does `{1, 2} | [3]` fail while `{1, 2}.union([3])` works?
5. What does this print?

```python
a = {1, 2}
b = a
a = a | {3}
print(b)
c = {1, 2}
d = c
c |= {3}
print(d)
```

6. Remove duplicates from `[3, 1, 3, 2, 1]` but keep the first-seen order.
7. When is a list membership test as good as (or better than) converting to a set?

8. Why is `{[1, 2]}` an error, and what contract must `__hash__` and `__eq__` obey for custom objects?
9. An object is added to a set, then one of its hashed fields is modified. What happens to `obj in s`?
10. What do these print, and why?

```python
n = float('nan')
print(len({n, n}), len({float('nan'), float('nan')}))
print({1, 2} < {1, 2, 3}, {1, 2} < {3, 4}, {1, 2} > {3, 4})
```

<details>
<summary>Answers</summary>

1. `set()`. `{}` creates an empty **dict**; a set needs `set()` or `{*()}`.
2. `2`: `1`, `True` and `1.0` are equal with equal hashes (one element); the string `'1'` is different. Result is `{1, '1'}`.
3. `discard` does nothing if the element is missing; `remove` raises `KeyError`.
4. Operators (`|`, `&`, `-`, `^`) require both sides to be sets (they return `NotImplemented` otherwise). The **methods** accept any iterable.
5. `{1, 2}` then `{1, 2, 3}`. `a = a | {3}` creates a new set and rebinds `a`, leaving `b` untouched; `c |= {3}` mutates the shared object, so `d` sees it.
6. `list(dict.fromkeys(L))` gives `[3, 1, 2]`; or use a `seen` set in a loop/comprehension.
7. For a **single** check, or a very small collection, because building the set costs O(n) (and more memory). A set wins when you do many lookups.
8. A list is mutable and has no hash, so it cannot be an element. Contract: **objects that compare equal must have equal hashes** (`a == b` implies `hash(a) == hash(b)`), and the hash must not change while the object is in the set.
9. Its hash changes, so Python looks in the wrong slot and `obj in s` is typically `False`, although the object is still stored (`len(s)` is unchanged).
10. `1 2` then `True False False`. The same NaN object is found by the identity check, two distinct NaN objects are never equal. `<` and `>` are proper subset / superset tests: `{1, 2}` and `{3, 4}` are unrelated, so both comparisons are `False`.

</details>

### Extra drills: predict the output


Predict the output first.

```python
# 1
print({1, 1, 2, 2, 3})

# 2
print(len({1, 2, 2, 3}))

# 3
print(type({}), type(set()))

# 4
print({1, True, 1.0, 2})

# 5
A = {1, 2, 3, 5, 7}
B = {5, 7, 9}
print(A | B, A & B, A - B, A ^ B)

# 6
s = {1, 2}
s.add(3)
s.add(3)
print(len(s))

# 7
print(len(set('hello')))

# 8
s = {1, 2, 3}
s.discard(9)
print(s)
s.remove(9)

# 9
print({1, 2} <= {1, 2, 3}, {1, 2} < {1, 2}, {1, 2}.isdisjoint({3}))

# 10
print({x % 3 for x in range(10)})

# 11
s = {1, 2, 3}
t = s
t.add(4)
u = s.copy()
u.add(5)
print(s)

# 12
s = {1, 2, 3}
s.update([3, 4], [5])
print(s)

# 13
s = {'a', 'b'}
s.update('cd')
print(sorted(s))

# 14
print(sorted(set([3, 1, 3, 2, 1])))

# 15
print({1, 2, 3} == {3, 2, 1})

# 16
s = set()
s.add([1, 2])

# 17
set().pop()

# 18
a = {1, 2, 3}
a &= {2, 3, 4}
print(a)

# 19
print({1, 2} | {2, 3} ^ {3, 4})

# 20
fs = frozenset([1, 2])
fs.add(3)
```

<details>
<summary>Answers</summary>

1. `{1, 2, 3}`
2. `3`
3. `<class 'dict'> <class 'set'>`
4. `{1, 2}` (`True` and `1.0` are duplicates of `1`)
5. `{1, 2, 3, 5, 7, 9} {5, 7} {1, 2, 3} {1, 2, 3, 9}`
6. `3`
7. `4` (h, e, l, o)
8. `{1, 2, 3}` then `KeyError: 9`
9. `True False True`
10. `{0, 1, 2}`
11. `{1, 2, 3, 4}` (`t` is the same set as `s`; `u` is a separate copy)
12. `{1, 2, 3, 4, 5}`
13. `['a', 'b', 'c', 'd']`
14. `[1, 2, 3]`
15. `True`
16. `TypeError: unhashable type: 'list'`
17. `KeyError: 'pop from an empty set'`
18. `{2, 3}`
19. `{1, 2, 4}` (`^` is evaluated before `|`: `{2, 3} ^ {3, 4}` is `{2, 4}`, then `{1, 2} | {2, 4}`)
20. `AttributeError: 'frozenset' object has no attribute 'add'`

</details>

### Mini challenges

1. Read a sentence and print the number of **unique words** and the words that appear in only one case form.
2. Given two lists of students, print those who are in **both**, in **either**, and in **exactly one**.
3. Find all **duplicate elements** in a list using a set.
4. Check whether two strings are **anagrams** (hint: compare sorted characters, then try a set-only version and see why it fails for repeated letters).
5. Find the **missing numbers** from a list that should contain 1 to n.
6. Print the characters that are **common** to two words, in alphabetical order.
7. Write `all_unique(list)` using a set and compare it with a nested-loop version for 100,000 numbers.
8. Given `A`, `B`, `C`, find elements that are in **A and B but not C**.
9. Check whether a text contains **all the vowels** using `issubset`.
10. Use a set of tuples to track visited cells while moving randomly on a grid and stop when a cell repeats.
