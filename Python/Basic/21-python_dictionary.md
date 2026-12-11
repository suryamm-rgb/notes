# Python Dictionary Data Type
### Concepts explained step by step, from the basics to advanced

**Topics:** Introduction · Accessing, updating, writing, traversing · Creation methods · Comprehensions · Looping over a dictionary · Methods · Programs

---

## Table of Contents
1. [What is a Dictionary?](#1-what-is-a-dictionary)
2. [Creating a Dictionary](#2-creating-a-dictionary)
3. [Accessing, Updating, Writing and Deleting](#3-accessing-updating-writing-and-deleting)
4. [Traversing a Dictionary](#4-traversing-a-dictionary)
5. [Creation Methods: Pairs, zip(), enumerate(), fromkeys()](#5-creation-methods-pairs-zip-enumerate-fromkeys)
6. [Dictionary Comprehension](#6-dictionary-comprehension)
7. [Looping Methods: keys, values, items, get, setdefault](#7-looping-methods-keys-values-items-get-setdefault)
8. [Dictionary Methods](#8-dictionary-methods)
9. [Internal Working (Hash Table)](#9-internal-working-hash-table)
10. [Programs](#10-programs)
11. [Advanced Topics](#11-advanced-topics)
12. [Quick Cheat Sheet](#12-quick-cheat-sheet)
13. [Common Mistakes](#13-common-mistakes)
14. [Practice Questions](#14-practice-questions)

---

## 1. What is a Dictionary?

A **dictionary** (`dict`) stores data as **key : value pairs**. You look up a **value** using its **key**, just like looking up a meaning using a word in a real dictionary.

```python
d1 = {1: 'one', 2: 'two'}
```

```
   key  :  value
    1   :  'one'
    2   :  'two'
```

### Key properties

| Property                  | Meaning                                                               |
|---------------------------|-----------------------------------------------------------------------|
| **Key : value pairs**     | every item has a key and a value                                      |
| **Keys are unique**       | a repeated key keeps only the **last** value                          |
| **Keys must be hashable** | immutable types only: int, float, str, bool, tuple, frozenset...      |
| **Values can be anything**| numbers, strings, lists, tuples, sets, other dictionaries...          |
| **Mutable**               | you can add, change and delete pairs                                  |
| **Insertion ordered**     | pairs keep the order in which they were added (Python 3.7+)           |
| **No index positions**    | you access by **key**, not by `d[0]` (unless 0 is a key)              |
| **Fast lookup**           | finding a key is O(1) on average (hash table)                         |

### Comparison of collections

| Feature        | List        | Tuple       | Set          | **Dictionary**           |
|----------------|-------------|-------------|--------------|--------------------------|
| Brackets       | `[ ]`       | `( )`       | `{ }`        | `{key: value}`           |
| Access by      | index       | index       | (none)       | **key**                  |
| Ordered        | ✅          | ✅          | ❌           | ✅ (insertion order)     |
| Mutable        | ✅          | ❌          | ✅           | ✅                       |
| Duplicates     | ✅          | ✅          | ❌           | keys ❌, values ✅       |

A dictionary is Python's built-in **mapping** type (`collections.abc.Mapping` / `MutableMapping`). Equality ignores order, and keys are looked up, not scanned:

```python
a = {'x': 1, 'y': 2}
b = {'y': 2, 'x': 1}
print(a == b)                       # True    same pairs, order ignored (unlike a list of pairs)
print(list(a.items()) == list(b.items()))   # False   as lists the order matters

from collections.abc import Mapping, MutableMapping
print(isinstance(a, Mapping), isinstance(a, MutableMapping))   # True True
```

Everyday uses: records / objects, counting, caches (memoization), lookup tables, configuration, JSON data, grouping, graphs (`{node: [neighbours]}`).

- **Ordering guarantee.** Insertion order is a **language guarantee since Python 3.7** (it was a CPython implementation detail in 3.6). Equality still ignores order, but `OrderedDict` equality does not.
- **Everything is a dict.** Instance attributes (`obj.__dict__`), module namespaces (`globals()`), keyword arguments (`**kwargs`) and class bodies are all dictionaries, so dict speed matters for the whole language.
- **Memory.** A dict stores `(hash, key, value)` entries plus an index table, so it costs more than a list of the same size.

```python
class P:
    def __init__(self): self.x, self.y = 1, 2

p = P()
print(p.__dict__)                   # {'x': 1, 'y': 2}
print(type(globals()))              # <class 'dict'>

import sys
print(sys.getsizeof({}), sys.getsizeof({i: i for i in range(100)}))   # e.g. 64 4696 (numbers vary by version)
```

---

## 2. Creating a Dictionary

### Method 1: curly braces

```python
d1 = {1: 'one', 2: 'two'}
empty = {}                     # empty dictionary (NOT an empty set)
print(type(empty))             # <class 'dict'>
```

### Keys of different types; values of any type

```python
d1 = {1: 3.4, 2.5: True, 5 + 6j: 'abc'}
print(d1)                      # {1: 3.4, 2.5: True, (5+6j): 'abc'}
```

> 📝 In your notes the complex number was `5+6i`. Python writes it as **`5+6j`**.

Values may be lists, tuples, sets or even other dictionaries:

```python
d2 = {1: [10, 11], 2: (4, 5), 3: {8, 9}, 4: {1: 1, 2: 3, 3: 4}}
print(d2[1])          # [10, 11]
print(d2[4][2])       # 3        (a value inside the inner dictionary)
```

### Rules for keys

```python
{'a': 1, 'a': 2}               # {'a': 2}       duplicate key: the LAST value wins
{1: 'a', 1.0: 'b', True: 'c'}  # {1: 'c'}       1 == 1.0 == True, so it is ONE key (value updated)
{(1, 2): 'point'}              # ✅ a tuple can be a key
{[1, 2]: 'x'}                  # ❌ TypeError: unhashable type: 'list'
{{1}: 'x'}                     # ❌ TypeError: unhashable type: 'set'
```

### Other ways (detailed in section 5)

```python
dict([(1, 'one'), (2, 'two')])         # from pairs
dict(a=1, b=2)                         # keyword arguments -> {'a': 1, 'b': 2}
dict(zip([1, 2], ['one', 'two']))      # from two lists
dict(enumerate(['one', 'two'], 1))     # numbered
dict.fromkeys([1, 2, 3], 'unknown')    # same value for all keys
{x: x * x for x in range(1, 4)}        # comprehension
```

### Size, type, membership

```python
d1 = {1: 'one', 2: 'two'}
print(len(d1))          # 2        number of pairs
print(type(d1))         # <class 'dict'>
print(1 in d1)          # True     `in` checks KEYS
print('one' in d1)      # False    'one' is a value, not a key
print('one' in d1.values())   # True
print(5 not in d1)      # True
```

The `dict()` constructor accepts a mapping, an iterable of pairs, and keyword arguments, and they can be combined. Literals can unpack other dictionaries with `**`:

```python
base = {'a': 1, 'b': 2}
print(dict(base, c=3))                 # {'a': 1, 'b': 2, 'c': 3}
print({**base, 'b': 20, 'c': 3})       # {'a': 1, 'b': 20, 'c': 3}   later entries win
print({'b': 0, **base})                # {'b': 2, 'a': 1}            order of writing matters
print(dict(base) is base, dict(base) == base)   # False True   always a new dict (shallow copy)
```

Key equality follows `==` and `hash`: `1`, `1.0` and `True` are one key; `'1'` is another.

- **Duplicate keys in a literal** keep the **position of the first** occurrence and the **value of the last**:

```python
print({'a': 1, 'b': 2, 'a': 3})        # {'a': 3, 'b': 2}
```

- **`dict(**d)` needs string keys**, but `{**d}` does not:

```python
print({**{1: 'x'}})                    # {1: 'x'}
try:
    dict(**{1: 'x'})
except TypeError as e:
    print(e)                           # keywords must be strings
```

- Keys must define `__hash__` and `__eq__` consistently. A tuple key is hashable only if all its items are (`(1, [2])` is not).
- Keys can be any hashable object, including functions, classes, `None`, `frozenset`, `enum` members.

---

## 3. Accessing, Updating, Writing and Deleting

### Reading (accessing) a value

```python
d1 = {1: 'one', 2: 'two'}
print(d1[1])            # one
print(d1[5])            # ❌ KeyError: 5   (key does not exist)
```

A safer way (no error):

```python
print(d1.get(5))              # None
print(d1.get(5, 'Missing'))   # Missing
```

### Writing: one syntax for both adding and updating

```python
d1[key] = value
```

| If the key...   | Then `d1[key] = value`        |
|-----------------|-------------------------------|
| **exists**      | **updates** its value         |
| **is new**      | **adds** a new pair           |

```python
d1 = {1: 'one', 2: 'two'}

d1[3] = 'tres'         # key 3 is new: ADDED
print(d1)              # {1: 'one', 2: 'two', 3: 'tres'}

d1[3] = 'three'        # key 3 exists: UPDATED
print(d1)              # {1: 'one', 2: 'two', 3: 'three'}

d1[6] = 'Five'         # key 6 is new: ADDED (at the end)
print(d1)              # {1: 'one', 2: 'two', 3: 'three', 6: 'Five'}
```

> 📝 Your notes show `d1[3] = 'tres'` as an "update" and `d1[6] = 'Five'` as a "write". They use the **same** assignment. Which one happens depends only on whether the key was already present.

### Changing several pairs at once

```python
d1.update({1: 'uno', 7: 'seven'})
print(d1)              # {1: 'uno', 2: 'two', 3: 'three', 6: 'Five', 7: 'seven'}
```

### Updating a value using its old value

```python
marks = {'asha': 70}
marks['asha'] += 5
print(marks)           # {'asha': 75}
```

`marks['ravi'] += 5` raises `KeyError` if `'ravi'` is not there yet.

### Deleting

```python
d = {1: 'one', 2: 'two', 3: 'three'}

del d[2]                       # {1: 'one', 3: 'three'}
del d[9]                       # ❌ KeyError: 9

x = d.pop(1)                   # removes key 1 and returns its value
print(x, d)                    # one {3: 'three'}

d.clear()                      # {}
```

### Nested dictionaries

```python
students = {
    101: {'name': 'Asha', 'marks': 90},
    102: {'name': 'Ravi', 'marks': 85},
}
print(students[101]['name'])       # Asha
students[102]['marks'] = 88        # update inside
students[103] = {'name': 'Meena', 'marks': 92}     # add a new record
```

Three styles for "what if the key is missing?":

```python
d = {'a': 1}

# LBYL (look before you leap)
if 'z' in d:
    print(d['z'])

# EAFP (easier to ask forgiveness): idiomatic when a miss is rare
try:
    print(d['z'])
except KeyError:
    print('no z')                          # no z

# get with a default: simplest when a default value makes sense
print(d.get('z', 0))                       # 0
```

Pitfalls of `get`:

```python
cfg = {'retries': 0}
print(cfg.get('retries') or 3)             # 3   ❌ 0 is falsy, so the real value is ignored
print(cfg.get('retries', 3))               # 0   ✅

def slow_default():
    print('computed'); return 3
print(cfg.get('retries', slow_default()))  # prints "computed" first: the default is ALWAYS evaluated
```

- **Position rules.** Updating an existing key keeps its position; deleting and re-inserting moves it to the **end**.

```python
d = {'a': 1, 'b': 2}
d['a'] = 9
print(d)                                   # {'a': 9, 'b': 2}
del d['a']; d['a'] = 1
print(d)                                   # {'b': 2, 'a': 1}
```

- **`__missing__`.** A `dict` subclass can define `__missing__(self, key)`; it is called by `d[key]` (not by `get` or `in`) when the key is absent. This is how `defaultdict` works.

```python
class Zero(dict):
    def __missing__(self, key):
        return 0

z = Zero(a=1)
print(z['a'], z['nope'], z.get('nope'), 'nope' in z)    # 1 0 None False
```

- `KeyError` carries the missing key in `e.args[0]`.
- `d[k] += 1` is `d[k] = d[k] + 1`: it performs **two** hash lookups (one read, one write); `collections.Counter` / `defaultdict` avoid the explicit check.

---

## 4. Traversing a Dictionary

### Looping over a dictionary gives its KEYS

```python
d1 = {1: 'one', 2: 'two', 3: 'three'}

for i in d1:
    print(i)
# 1
# 2
# 3
```

### Keys and values together

```python
for i in d1:
    print(i, d1[i])
# 1 one
# 2 two
# 3 three
```

The cleaner way is `items()` (section 7):

```python
for k, v in d1.items():
    print(k, v)
```

### Useful variations

```python
for k in sorted(d1):               # keys in sorted order
    print(k, d1[k])

for k in reversed(d1):             # reverse insertion order (Python 3.8+)
    print(k)

for i, (k, v) in enumerate(d1.items(), start=1):
    print(i, k, v)                 # 1 1 one / 2 2 two / 3 3 three
```

### ⚠️ Do not add or delete keys while looping

```python
d = {'a': 1}
for k in d:
    d['b'] = 2          # ❌ RuntimeError: dictionary changed size during iteration
```

Loop over a **copy** of the keys instead:

```python
d = {'a': 1, 'b': 2, 'c': 3}
for k in list(d):
    if d[k] % 2 == 1:
        del d[k]
print(d)                # {'b': 2}
```

(Changing the **value** of an existing key while looping is allowed.)

```python
d = {'b': 2, 'a': 3, 'c': 1}

for k, v in sorted(d.items(), key=lambda kv: kv[1], reverse=True):
    print(k, v)                         # a 3 / b 2 / c 1  (one per line)

other = {'a': 0, 'c': 0, 'z': 0}
for k in d.keys() & other.keys():       # keys present in both (set intersection, order not guaranteed)
    print(k)

print(list(reversed(d.items())))        # [('c', 1), ('a', 3), ('b', 2)]    Python 3.8+
```

Remove items while looping: build a **new** dict, or loop over a copy:

```python
d = {'a': 1, 'b': 2, 'c': 3}
d = {k: v for k, v in d.items() if v % 2 == 0}
print(d)                                # {'b': 2}
```

- The check is **"size changed"**: CPython raises `RuntimeError: dictionary changed size during iteration` when the length differs, and (3.8+) `dictionary keys changed during iteration` if keys were replaced while the size stayed the same.
- Assigning a new value to an **existing** key is safe; adding or deleting keys is not.
- `d.keys()`, `d.values()` and `d.items()` are lazy views: iterating them does **not** copy the dictionary, so use `list(d)` only when you really need a snapshot.
- Iteration is in **insertion order**, and `reversed(d)` iterates backwards (3.8+). Sorting `d` produces a **list** of keys.

```python
d = {'a': 1, 'b': 2}
try:
    for k in d:
        del d[k]
        d['new' + k] = 0       # size is the same each step, but the keys changed
except RuntimeError as e:
    print(e)                   # dictionary keys changed during iteration
```

---

## 5. Creation Methods: Pairs, zip(), enumerate(), fromkeys()

### 5.1 `dict()` with an iterable of pairs

A dictionary can be written as a **list of (key, value) pairs**:

```python
d1 = {1: 'one', 2: 'two', 3: 'three'}
pairs = [(1, 'one'), (2, 'two'), (3, 'three')]       # list of pairs
```

`dict()` turns such pairs into a dictionary:

```python
d1 = dict([(1, 'one'), (2, 'two'), (3, 'three')])
print(d1)              # {1: 'one', 2: 'two', 3: 'three'}

print(dict([[1, 'a'], [2, 'b']]))      # pairs may be lists too -> {1: 'a', 2: 'b'}
```

> 📝 Your notes had `dict([1,'one'),(2,'two'), ...]` with a bracket missing: each pair needs its own round brackets: `dict([(1, 'one'), (2, 'two')])`.

Every element must be a **pair (exactly 2 items)**:

```python
dict([1, 2, 3])             # ❌ TypeError: cannot convert dictionary update sequence element #0 to a sequence
dict([(1, 2, 3)])           # ❌ ValueError: dictionary update sequence element #0 has length 3; 2 is required
```

### 5.2 `zip()`: two lists → one dictionary

`zip()` pairs up the items of several iterables **by position**.

```python
L1 = [1, 2, 3]
L2 = ['one', 'two', 'three']

z = zip(L1, L2)
print(list(z))                 # [(1, 'one'), (2, 'two'), (3, 'three')]

d1 = dict(zip(L1, L2))
print(d1)                      # {1: 'one', 2: 'two', 3: 'three'}
```

- `zip` makes an **iterator** (use `list(...)` to see it, and it can be used only once).
- It **stops at the shortest** iterable:

```python
print(dict(zip([1, 2, 3], ['a', 'b'])))     # {1: 'a', 2: 'b'}
print(dict(zip([1, 2], ['a', 'b'], strict=True)))   # strict=True (Python 3.10+) raises ValueError if lengths differ
```

Reverse of zip (keys and values back into lists):

```python
keys, values = zip(*d1.items())
print(keys, values)            # (1, 2, 3) ('one', 'two', 'three')
```

### 5.3 `enumerate()`: automatic numbering

`enumerate(iterable, start=0)` produces `(number, item)` pairs.

```python
l1 = ['one', 'two', 'three']

print(list(enumerate(l1, start=1)))     # [(1, 'one'), (2, 'two'), (3, 'three')]
print(dict(enumerate(l1, start=1)))     # {1: 'one', 2: 'two', 3: 'three'}
print(dict(enumerate(l1)))              # {0: 'one', 1: 'two', 2: 'three'}   (start defaults to 0)
```

> 📝 In your notes `enumberate` is a typo for `enumerate`.

Reverse mapping (item → number):

```python
print({v: k for k, v in enumerate(l1, 1)})     # {'one': 1, 'two': 2, 'three': 3}
```

### 5.4 `dict.fromkeys(keys, value)`

Creates a dictionary where **every key gets the same value** (default `None`).

```python
l1 = [1, 2, 3, 4]
print(dict.fromkeys(l1, 'unknown'))
# {1: 'unknown', 2: 'unknown', 3: 'unknown', 4: 'unknown'}

print(dict.fromkeys('abc'))            # {'a': None, 'b': None, 'c': None}
print(dict.fromkeys(['x', 'y'], 0))    # {'x': 0, 'y': 0}
```

> ⚠️ Never use a **mutable** value (a list) with `fromkeys`; all keys share the **same object**:

```python
d = dict.fromkeys(['a', 'b'], [])
d['a'].append(1)
print(d)               # {'a': [1], 'b': [1]}   ← both changed!

d = {k: [] for k in ['a', 'b']}       # ✅ a separate list per key
```

`fromkeys` is a **class (static) method**: call it as `dict.fromkeys(...)`. It builds a **new** dictionary and does not change an existing one.

### 5.5 Other ways

```python
print(dict(a=1, b=2))                  # {'a': 1, 'b': 2}      keyword arguments (string keys only)
print(dict({'x': 1}, y=2))             # {'x': 1, 'y': 2}
print(dict([('a', 1)], b=2))           # {'a': 1, 'b': 2}
```

### Summary

| Source data                       | Creation                       |
|-----------------------------------|--------------------------------|
| list of `(key, value)` pairs      | `dict(pairs)`                  |
| two lists (keys, values)          | `dict(zip(keys, values))`      |
| one list, numbered keys           | `dict(enumerate(items, start=1))` |
| keys with one common value        | `dict.fromkeys(keys, value)`   |
| keyword names                     | `dict(a=1, b=2)`               |
| a rule or transformation          | dictionary comprehension       |

Handy conversions:

```python
names = ['Asha', 'Ravi', 'Meena']
marks = [90, 85, 92]

topper = max(zip(marks, names))                   # tuples compare by marks first
print(topper)                                      # (92, 'Meena')

by_name = dict(zip(names, marks))
print(by_name)                                     # {'Asha': 90, 'Ravi': 85, 'Meena': 92}

print(list(dict.fromkeys([3, 1, 3, 2, 1])))        # [3, 1, 2]   ordered de-duplication
print(dict(zip(by_name.values(), by_name)))        # {90: 'Asha', 85: 'Ravi', 92: 'Meena'}   invert (unique values only)

rows = [(1, 'a'), (2, 'b')]
nums, letters = zip(*rows)                         # "unzip"
print(nums, letters)                               # (1, 2) ('a', 'b')
```

- If lengths differ, `zip` silently truncates. Python 3.10 adds `strict=True` to raise `ValueError`; `itertools.zip_longest` pads with a fill value.
- If `zip` produces repeated keys, the **last** value wins.
- `zip`, `enumerate` and `map` return one-shot **iterators**; `dict(zip(a, b))` consumes them.
- `fromkeys` calls `d[k] = value` for each key: the **same object** is shared, and it is a classmethod, so it works for subclasses (`defaultdict.fromkeys`, `OrderedDict.fromkeys`).

```python
from itertools import zip_longest
print(dict(zip_longest([1, 2, 3], ['a'], fillvalue='?')))   # {1: 'a', 2: '?', 3: '?'}
print(dict(zip(['a', 'a'], [1, 2])))                        # {'a': 2}   last value wins

try:
    dict(zip([1, 2], ['a'], strict=True))                   # Python 3.10+
except ValueError as e:
    print(e)                                                # zip() argument 2 is shorter than argument 1
```

---

## 6. Dictionary Comprehension

### Syntax

```python
{ key_expression : value_expression  for  item  in  iterable }
{ key_expression : value_expression  for  item  in  iterable  if  condition }
```

Same idea as list comprehension, with **curly braces** and a **`key: value`** pair at the front.

### From an iterable of pairs

```python
L1 = [(1, 'one'), (2, 'two')]
d1 = {x: y for x, y in L1}
print(d1)              # {1: 'one', 2: 'two'}
```

> 📝 In your notes `L1 = [(1:'one'),(2,'two)]` mixes `:` and `,` inside a tuple and misses a quote. A pair is `(1, 'one')`. And `{for x in L1}` is incomplete: the full form is `{x: y for x, y in L1}`.

Loop version:

```python
d1 = {}
for x, y in L1:
    d1[x] = y
```

### With `zip()`

```python
L1 = [1, 2, 3]
L2 = ['one', 'two', 'three']
d1 = {x: y for x, y in zip(L1, L2)}
print(d1)              # {1: 'one', 2: 'two', 3: 'three'}
```

### With `enumerate()`

```python
L1 = ['one', 'two']
d1 = {x: y for x, y in enumerate(L1, start=1)}
print(d1)              # {1: 'one', 2: 'two'}
```

### With a calculation

```python
print({x: x * x for x in range(1, 6)})        # {1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
print({w: len(w) for w in ['hi', 'python']})  # {'hi': 2, 'python': 6}
print({c: ord(c) for c in 'abc'})             # {'a': 97, 'b': 98, 'c': 99}
```

### Filtering (`if` at the end)

```python
d = {'a': 1, 'b': 5, 'c': 3, 'd': 8}

print({k: v for k, v in d.items() if v > 2})            # {'b': 5, 'c': 3, 'd': 8}
print({k: v for k, v in d.items() if k != 'a'})         # {'b': 5, 'c': 3, 'd': 8}
```

### Changing values or keys

```python
print({k: v * 10 for k, v in d.items()})                # {'a': 10, 'b': 50, 'c': 30, 'd': 80}
print({k.upper(): v for k, v in d.items()})             # {'A': 1, 'B': 5, 'C': 3, 'D': 8}
```

### Choosing with if-else (at the front, for the value)

```python
print({k: 'big' if v > 4 else 'small' for k, v in d.items()})
# {'a': 'small', 'b': 'big', 'c': 'small', 'd': 'big'}
```

### Swap keys and values (invert)

```python
d = {'a': 1, 'b': 2}
print({v: k for k, v in d.items()})        # {1: 'a', 2: 'b'}
```

If values repeat, later keys overwrite earlier ones (data is lost). See the "invert with groups" program in section 10.

### Counting characters

```python
s = 'banana'
print({c: s.count(c) for c in set(s)})     # {'b': 1, 'a': 3, 'n': 2}   (order may vary)
```

### Nested dictionary comprehension

```python
table = {i: {j: i * j for j in range(1, 4)} for i in range(1, 4)}
print(table)
# {1: {1: 1, 2: 2, 3: 3}, 2: {1: 2, 2: 4, 3: 6}, 3: {1: 3, 2: 6, 3: 9}}
print(table[2][3])         # 6
```

### Important points

- Duplicate keys produced by the comprehension: the **last value wins**.
- Comprehension variables do not leak out of it.
- `{}` alone is an empty **dictionary**; `{x for x in ...}` (no colon) is a **set**.

Combine a comprehension with `zip`, a filter and a conditional value:

```python
names = ['Asha', 'Ravi', 'Meena', 'Kiran']
marks = [90, 45, 72, 38]

print({n: ('pass' if m >= 40 else 'fail') for n, m in zip(names, marks)})
# {'Asha': 'pass', 'Ravi': 'pass', 'Meena': 'pass', 'Kiran': 'fail'}

print({n: m for n, m in zip(names, marks) if m >= 50})     # {'Asha': 90, 'Meena': 72}
print({n: len(n) for n in names if len(n) > 4})            # {'Meena': 5, 'Kiran': 5}
```

Reading order: `{key: value  for ...  if filter}`. A conditional **expression** (`a if c else b`) goes in front, a plain **filter** goes at the end.

- Since Python 3.8 the **key is evaluated before the value** in a dict comprehension.
- The comprehension has its own scope; `:=` binds in the enclosing scope. Use it to avoid computing something twice:

```python
print({k: sq for k in range(6) if (sq := k * k) > 3})      # {2: 4, 3: 9, 4: 16, 5: 25}
```

- Duplicate keys: last wins. `dict(generator_of_pairs)` is an alternative that skips building a temporary list.
- A comprehension builds the whole dictionary in memory. For huge streams, process lazily with a generator or write to the target as you go.
- **Invert with uniqueness check**:

```python
d = {'a': 1, 'b': 2, 'c': 1}
inv = {v: k for k, v in d.items()}
print(len(inv) == len(d))                                  # False   some values repeated, data was lost
```

---

## 7. Looping Methods: keys, values, items, get, setdefault

Test dictionary:

```python
d1 = {1: 'one', 2: 'two', 3: 'three'}
```

### 7.1 `keys()`

```python
print(d1.keys())               # dict_keys([1, 2, 3])
for x in d1.keys():
    print(x, d1[x])            # same as looping over d1 directly
```

### 7.2 `values()`

```python
print(d1.values())             # dict_values(['one', 'two', 'three'])
for v in d1.values():
    print(v)
print(sum({'a': 3, 'b': 4}.values()))    # 7
```

### 7.3 `items()`

Gives the **(key, value) pairs** as tuples.

```python
print(d1.items())              # dict_items([(1, 'one'), (2, 'two'), (3, 'three')])

for k, v in d1.items():        # unpack each pair
    print(k, v)
```

> 📝 Your notes say `items()` "returns the list of tuples". It actually returns a **view object** that behaves like a collection of tuples. Convert it if you need a list: `list(d1.items())`.

### Views are LIVE

`keys()`, `values()` and `items()` return **views** that always reflect the dictionary's **current** content.

```python
d = {'a': 1}
ks = d.keys()
d['b'] = 2
print(ks)                      # dict_keys(['a', 'b'])     it updated by itself
print(list(ks))                # ['a', 'b']                convert to a list to keep a snapshot
```

Views support **set operations** (keys and items only):

```python
a = {'x': 1, 'y': 2}
b = {'y': 3, 'z': 4}
print(a.keys() & b.keys())     # {'y'}              common keys
print(a.keys() | b.keys())     # {'x', 'y', 'z'}    all keys
print(a.keys() - b.keys())     # {'x'}              keys only in a
```

Checking values uses `in d.values()`, which is **slow** (it scans, O(n)). `key in d` is **fast**.

### 7.4 `get(key, alt_value)`

Returns the value of `key`; if the key is missing it returns `alt_value` (default `None`). It **never raises** `KeyError` and **does not add** the key.

```python
print(d1.get(2))               # two
print(d1.get(4))               # None
print(d1.get(5, 'Missing'))    # Missing
print(d1)                      # {1: 'one', 2: 'two', 3: 'three'}   unchanged
```

Typical use (counting without an `if`):

```python
counts = {}
for ch in 'banana':
    counts[ch] = counts.get(ch, 0) + 1
print(counts)                  # {'b': 1, 'a': 3, 'n': 2}
```

### 7.5 `setdefault(key, alt_value)`

- If `key` **exists**: returns its value (nothing changes).
- If `key` is **missing**: **inserts** `key` with `alt_value` (default `None`) and returns `alt_value`.

```python
d1 = {1: 'one', 2: 'two', 3: 'three'}

print(d1.setdefault(3))            # three      key exists: returned, nothing changed
print(d1.setdefault(5))            # None       key 5 inserted with value None
print(d1)                          # {1: 'one', 2: 'two', 3: 'three', 5: None}

print(d1.setdefault(6, 'six'))     # six        inserted
print(d1.setdefault(6, 'SIX'))     # six        exists, so the new default is ignored
```

Great for **grouping**:

```python
groups = {}
for word in ['apple', 'avocado', 'banana', 'blueberry', 'cherry']:
    groups.setdefault(word[0], []).append(word)
print(groups)
# {'a': ['apple', 'avocado'], 'b': ['banana', 'blueberry'], 'c': ['cherry']}
```

### `d[key]` vs `get()` vs `setdefault()`

| Call                       | Key present        | Key missing                        | Changes dict? |
|----------------------------|--------------------|------------------------------------|---------------|
| `d[k]`                     | the value          | **`KeyError`**                     | no            |
| `d.get(k)`                 | the value          | `None`                             | no            |
| `d.get(k, alt)`            | the value          | `alt`                              | no            |
| `d.setdefault(k, alt)`     | the value          | `alt` (and **inserts** `k: alt`)   | only if missing |

Useful patterns with views:

```python
scores = {'Asha': 90, 'Ravi': 45, 'Meena': 72}

print(sum(scores.values()) / len(scores))          # 69.0     average
print(max(scores, key=scores.get))                 # Asha     key with the biggest value
print(min(scores.items(), key=lambda kv: kv[1]))   # ('Ravi', 45)
print(any(v > 80 for v in scores.values()))        # True
print([k for k, v in scores.items() if v >= 70])   # ['Asha', 'Meena']

old = {'a': 1, 'b': 2}
new = {'a': 1, 'b': 3, 'c': 4}
print(new.keys() - old.keys())                     # {'c'}              added keys
print(dict(new.items() - old.items()))             # {'b': 3, 'c': 4} (order may vary)   added or changed pairs
```

- `k in d.keys()` and `(k, v) in d.items()` are O(1); `v in d.values()` is O(n) (values need not be hashable).
- `items()` set operations need **hashable values**:

```python
try:
    {'a': [1]}.items() & {('a', [1])}
except TypeError as e:
    print(e)                      # unhashable type: 'list'
```

- `values()` does **not** support `&`, `|`; `keys()` and `items()` do. Views compare equal to sets: `d.keys() == {'a', 'b'}`.
- **`setdefault` evaluates its default every time**, even when the key exists, so `d.setdefault(k, [])` allocates a throw-away list on each call. `defaultdict(list)` creates one only for missing keys and is faster for grouping.
- Views support `len()`, iteration and `reversed()` (3.8+), and they stay **in sync** with later changes; keep a `list(...)` snapshot if you need one.

---

## 8. Dictionary Methods

`dict` has **11 public methods**:

| Group          | Methods                                           |
|----------------|---------------------------------------------------|
| Access         | `get`, `setdefault`, `keys`, `values`, `items`    |
| Add / change   | `update`, `setdefault`                            |
| Remove         | `pop`, `popitem`, `clear`                         |
| Create / copy  | `fromkeys`, `copy`                                |

### `update(dictionary)`

Adds the pairs of another dictionary; **existing keys get new values**. Changes the dictionary in place and returns `None`.

```python
d1 = {1: 'one', 2: 'two', 3: 'three', 4: 'four'}
d2 = {5: 'Five'}

d1.update(d2)
print(d1)              # {1: 'one', 2: 'two', 3: 'three', 4: 'four', 5: 'Five'}

d1.update({1: 'ONE', 6: 'six'})
print(d1)              # key 1 updated, key 6 added
```

It also accepts pairs and keyword arguments:

```python
d = {}
d.update([('a', 1), ('b', 2)])
d.update(c=3)
print(d)               # {'a': 1, 'b': 2, 'c': 3}
```

### `fromkeys(sequence, default)`

Covered in section 5.4. Called as `dict.fromkeys(...)`:

```python
l1 = [1, 2, 3, 4]
print(dict.fromkeys(l1, 'unknown'))
```

### `copy()`

Creates a separate dictionary (a **shallow** copy).

```python
d1 = {1: 'one', 2: 'two'}
d2 = d1.copy()
d2[3] = 'three'
print(d1)              # {1: 'one', 2: 'two'}            unchanged
print(d2)              # {1: 'one', 2: 'two', 3: 'three'}
```

Compare with `d3 = d1`, which is **the same dictionary under two names**.

Shallow means inner objects are shared:

```python
a = {'nums': [1, 2]}
b = a.copy()
b['nums'].append(3)
print(a)               # {'nums': [1, 2, 3]}     shared inner list

import copy
c = copy.deepcopy(a)   # fully independent
```

### `pop(key, alt_value)`

Removes `key` and **returns its value**. If the key is missing: returns `alt_value` if given, otherwise raises `KeyError`.

```python
d1 = {1: 'one', 2: 'two', 3: 'three', 4: 'four', 5: 'Five'}

print(d1.pop(5, 'missing'))      # Five       removed
print(d1.pop(5, 'missing'))      # missing    already gone, so the default is returned
print(d1.pop(4))                 # four
print(d1.pop(99))                # ❌ KeyError: 99
```

### `popitem()`

Removes and returns the **last inserted** pair as a tuple (LIFO order, Python 3.7+).

```python
d1 = {1: 'one', 2: 'two', 3: 'three'}
print(d1.popitem())              # (3, 'three')
print(d1.popitem())              # (2, 'two')
print(d1)                        # {1: 'one'}

{}.popitem()                     # ❌ KeyError: 'popitem(): dictionary is empty'
```

### `clear()`

```python
d1.clear()
print(d1)                        # {}
```

### Merging dictionaries (Python 3.9+)

```python
a = {'x': 1, 'y': 2}
b = {'y': 3, 'z': 4}

print(a | b)                     # {'x': 1, 'y': 3, 'z': 4}    new dict, b wins on conflicts
print({**a, **b})                # same, works in older versions too

a |= b                           # in place, like a.update(b)
print(a)                         # {'x': 1, 'y': 3, 'z': 4}
```

### Methods that return `None`

`update`, `clear` return `None` (do not write `d = d.update(...)`).

### Return values at a glance

| Method                | Returns                                       |
|-----------------------|-----------------------------------------------|
| `get(k, alt)`         | the value or `alt`                            |
| `setdefault(k, alt)`  | the value (existing or newly inserted)        |
| `keys() values() items()` | live view objects                         |
| `update(...)`         | `None`                                        |
| `pop(k, alt)`         | the removed value                             |
| `popitem()`           | the removed `(key, value)` tuple              |
| `clear()`             | `None`                                        |
| `copy()`              | a new dictionary                              |
| `dict.fromkeys(...)`  | a new dictionary                              |

Three ways to copy and three ways to merge:

```python
a = {'x': 1}
c1, c2, c3 = a.copy(), dict(a), {**a}          # all shallow copies
print(c1 == c2 == c3, c1 is a)                 # True False

b = {'x': 9, 'y': 2}
print(a | b)                                   # {'x': 9, 'y': 2}   new dict, right side wins    (3.9+)
print({**a, **b})                              # {'x': 9, 'y': 2}   works in 3.5+
print(dict(a, **{'z': 3}))                     # {'x': 1, 'z': 3}   string keys only
a |= b                                         # in place (3.9+)
print(a)                                       # {'x': 9, 'y': 2}
```

`pop(k, None)` removes a key that may not exist. `popitem()` makes a dict usable as a **stack** (last in, first out).

- `a | b` needs **two dicts**, but `a |= other` also accepts an iterable of pairs (it uses `update`):

```python
d = {'a': 1}
d |= [('b', 2)]                                 # Python 3.9+
print(d)                                        # {'a': 1, 'b': 2}
try:
    d | [('c', 3)]
except TypeError as e:
    print(e)                                    # unsupported operand type(s) for |: 'dict' and 'list'
```

- `update` keeps the **position** of keys that already exist and appends new ones.
- **Shallow vs deep.** `copy()` copies only the outer table; nested objects are shared. Use `copy.deepcopy` for independent copies (it also handles cycles, at a cost).
- **Layered / read-only dictionaries without copying**:

```python
from collections import ChainMap
from types import MappingProxyType

defaults = {'color': 'red', 'size': 1}
user = {'size': 5}
cfg = ChainMap(user, defaults)                  # lookups search user first, then defaults
print(cfg['color'], cfg['size'])                # red 5

ro = MappingProxyType(defaults)                 # read-only view of a dict
try:
    ro['color'] = 'blue'
except TypeError as e:
    print(e)                                    # 'mappingproxy' object does not support item assignment
```

---

## 9. Internal Working (Hash Table)

A dictionary is stored in a **hash table**, like a set, but each slot also keeps the **value**.

```
d['apple'] = 5
   ↓
hash('apple')  →  a number  →  slot position in the table  →  store (key, value)
```

- **Lookup `d[key]`** repeats the same calculation and goes **straight to the slot**: O(1) on average, no matter how big the dictionary is.
- Keys must be **hashable** (immutable) because the position is computed from the key's hash. If a key could change, it would be "lost" in the table.
- Python 3.6+ uses a **compact** layout: a small hash index plus an **array of entries in insertion order**. That is why dictionaries remember insertion order (guaranteed from Python 3.7).
- When the table gets too full it is **resized** and re-indexed.

| Operation                      | Average time | Note                              |
|--------------------------------|--------------|-----------------------------------|
| `d[k]`, `d[k] = v`, `k in d`, `del d[k]` | **O(1)** |                          |
| `d.get(k)`, `d.setdefault(k)`  | O(1)         |                                   |
| `v in d.values()`              | O(n)         | scans all values                  |
| iteration, `copy()`, `items()` | O(n)         |                                   |

```python
print(hash('apple') == hash('apple'))     # True (within one run)
hash([1, 2])                              # ❌ TypeError: unhashable type: 'list'
print({1: 'a'} == {1: 'a'}, {1: 'a', 2: 'b'} == {2: 'b', 1: 'a'})   # True True   (order is ignored when comparing)
```

You can watch the table grow as pairs are added. Python reallocates in steps, not on every insert:

```python
import sys
d = {}
last = sys.getsizeof(d)
for i in range(30):
    d[i] = i
    size = sys.getsizeof(d)
    if size != last:
        print(f'len={len(d):2}  size={size}')    # sizes jump only at a few lengths (exact values vary by version)
        last = size
```

A dict is resized when about **2/3 of its slots** are used, which keeps collisions rare and lookups near O(1).

Since Python 3.6 a dict is stored as **two arrays** (the "compact dict" design):

```
indices (sparse, small ints)       entries (dense, in insertion order)
[ -, 2, -, 0, -, -, 1, - ]         [0] (hash, 'a', 1)
                                    [1] (hash, 'b', 2)
                                    [2] (hash, 'c', 3)
```

- `hash(key) & mask` picks a slot in `indices`; the slot holds an **index** into `entries`. Collisions are resolved by probing the `indices` array only (cheap, one byte per slot for small tables).
- Because `entries` is appended to, **insertion order falls out for free**, and iteration walks a dense array (fast, cache friendly).
- **Deleting** marks the entry as empty and the slot as a dummy; the holes are squeezed out the next time the table is resized.
- **Key-sharing dictionaries (PEP 412).** Instances of one class share the *keys* part of their `__dict__` and keep only their own values, which saves a lot of memory for objects.
- CPython also uses specialised layouts when all keys are `str`, and caches string hashes, which is why string keys are the fastest.
- Complexity is **average O(1)**, worst case O(n) with pathological hash collisions; hash randomisation of `str`/`bytes` makes that attack impractical.

---

## 10. Programs

### Program 1: Login tracker

**Task:** count how many times each user logged in.

```python
users = ['john', 'bob', 'alex', 'alice', 'christs', 'john', 'alex', 'alice']

logins = {}
for username in users:
    if username in logins:
        logins[username] += 1
    else:
        logins[username] = 1

for user, count in logins.items():
    print(f'{user:8}: {count}')
```

Output:

```
john    : 2
bob     : 1
alex    : 2
alice   : 2
christs : 1
```

- `f'{user:8}'` pads the name to a width of 8 so the colons line up.
- Pairs appear in the order in which each user **first** logged in.

> 📝 Fixes from your draft: `'alex'` had a missing opening quote; the loop variable was spelled `usernmae` / `usersname` / `commnd` and the dictionary `login` / `logins` / `Login`. Use **one consistent name**. Also `Login(usernmae] = +=1` should be `logins[username] += 1`, `logins{commnd] = 1` should be `logins[username] = 1`, and `login items()` should be `logins.items()`.

**Shorter versions:**

```python
# with get()
logins = {}
for u in users:
    logins[u] = logins.get(u, 0) + 1

# with Counter
from collections import Counter
logins = Counter(users)
print(logins)             # Counter({'john': 2, 'alex': 2, 'alice': 2, 'bob': 1, 'christs': 1})

# with defaultdict
from collections import defaultdict
logins = defaultdict(int)
for u in users:
    logins[u] += 1
```

### Program 2: Invert a dictionary (group keys by value)

**Task:** make each **value** a key, collecting all the **keys** that had that value.

```python
original = {'a': 1, 'b': 2, 'c': 1, 'd': 2, 'e': 3}

inverted = {}
for key, value in original.items():
    if value not in inverted:
        inverted[value] = {key}
    else:
        inverted[value].add(key)

print('Inverted Dict:', inverted)
# Inverted Dict: {1: {'a', 'c'}, 2: {'b', 'd'}, 3: {'e'}}     (order inside each set may vary)
```

Why not a simple swap? Because repeated values would overwrite each other:

```python
print({v: k for k, v in original.items()})     # {1: 'c', 2: 'd', 3: 'e'}   ← 'a' and 'b' are lost
```

Trace:

| `key` | `value` | `inverted` after the step      |
|-------|---------|--------------------------------|
| a     | 1       | `{1: {'a'}}`                   |
| b     | 2       | `{1: {'a'}, 2: {'b'}}`         |
| c     | 1       | `{1: {'a', 'c'}, 2: {'b'}}`    |
| d     | 2       | `{1: {'a', 'c'}, 2: {'b', 'd'}}` |
| e     | 3       | `{..., 3: {'e'}}`              |

> 📝 Fixes from your draft: `vlaue` → `value`, and `print("Inverted Dict:",inverted)` needs matching quotes.

**Shorter versions:**

```python
inverted = {}
for k, v in original.items():
    inverted.setdefault(v, set()).add(k)

from collections import defaultdict
inverted = defaultdict(set)
for k, v in original.items():
    inverted[v].add(k)
```

### Program 3: Isomorphic strings

Two strings are **isomorphic** if the characters of the first can be **replaced** to get the second, with a **one-to-one** mapping: the same letter always maps to the same letter, and **no two different letters map to the same letter**.

`'paper'` and `'title'`:

```
p → t      a → i      p → t      e → l      r → e
```

Consistent and one-to-one, so they are isomorphic.

```python
str1, str2 = 'paper', 'title'
flag = True

if len(str1) != len(str2):
    flag = False
else:
    map1, map2 = {}, {}                  # str1 -> str2   and   str2 -> str1
    for c1, c2 in zip(str1, str2):
        if c1 in map1:
            if map1[c1] != c2:           # c1 was already mapped to something else
                flag = False
        else:
            map1[c1] = c2

        if c2 in map2:
            if map2[c2] != c1:           # c2 was already mapped from something else
                flag = False
        else:
            map2[c2] = c1

if flag:
    print('isomorphic')
else:
    print('not isomorphic')
```

Output: `isomorphic`

Trace for `'paper'` / `'title'`:

| `c1` | `c2` | `map1`                          | `map2`                          |
|------|------|---------------------------------|---------------------------------|
| p    | t    | `{p: t}`                        | `{t: p}`                        |
| a    | i    | `{p: t, a: i}`                  | `{t: p, i: a}`                  |
| p    | t    | p already maps to t ✔           | t already maps from p ✔         |
| e    | l    | `{p: t, a: i, e: l}`            | `{t: p, i: a, l: e}`            |
| r    | e    | `{p: t, a: i, e: l, r: e}`      | `{t: p, i: a, l: e, e: r}`      |

Other tests:

| `str1`, `str2`   | Result          | Why                                                     |
|------------------|-----------------|---------------------------------------------------------|
| `foo`, `bar`     | not isomorphic  | `o` would have to map to both `a` and `r`               |
| `ab`, `aa`       | not isomorphic  | `a` and `b` both map to `a` (needs the reverse map)     |
| `egg`, `add`     | isomorphic      | e→a, g→d                                                |

> 📝 Fixes from your draft: `if(len(str1) ! = len(str(s2))` → `if len(str1) != len(str2):`; `zipstr1, str2)` → `zip(str1, str2)`; `if c2 inmap2` → `if c2 in map2`; `if map2[c2]=c1:` must be the **comparison** `!=` (not assignment `=`); `flase`/`Flase` → `False`; and the messages `'ismorphic'`, `not ismorphoci'` have typos and mismatched quotes.

**Short version with sets:**

```python
def isomorphic(a, b):
    return len(a) == len(b) and len(set(zip(a, b))) == len(set(a)) == len(set(b))

print(isomorphic('paper', 'title'))    # True
print(isomorphic('foo', 'bar'))        # False
print(isomorphic('ab', 'aa'))          # False
```

(If the number of distinct `(c1, c2)` pairs equals the number of distinct letters on each side, the mapping is one-to-one.)

### More programs

**4. Word frequency, most common first**

```python
text = 'the cat and the hat and the bat'
freq = {}
for w in text.split():
    freq[w] = freq.get(w, 0) + 1
print(freq)
# {'the': 3, 'cat': 1, 'and': 2, 'hat': 1, 'bat': 1}

print(sorted(freq.items(), key=lambda kv: kv[1], reverse=True))
# [('the', 3), ('and', 2), ('cat', 1), ('hat', 1), ('bat', 1)]

print(max(freq, key=freq.get))        # the      (key with the largest value)
```

**5. Merge two dictionaries, adding the values of common keys**

```python
a = {'x': 1, 'y': 2}
b = {'y': 3, 'z': 4}
merged = a.copy()
for k, v in b.items():
    merged[k] = merged.get(k, 0) + v
print(merged)                         # {'x': 1, 'y': 5, 'z': 4}
```

**6. Group anagrams**

```python
words = ['eat', 'tea', 'tan', 'ate', 'nat', 'bat']
groups = {}
for w in words:
    groups.setdefault(''.join(sorted(w)), []).append(w)
print(list(groups.values()))
# [['eat', 'tea', 'ate'], ['tan', 'nat'], ['bat']]
```

**7. Two-sum with a dictionary (fast lookup)**

```python
def two_sum(nums, target):
    seen = {}                          # value -> index
    for i, x in enumerate(nums):
        if target - x in seen:
            return seen[target - x], i
        seen[x] = i

print(two_sum([2, 7, 11, 15], 9))      # (0, 1)
```

**8. Memoization (cache results)**

```python
cache = {}
def fib(n):
    if n in cache:
        return cache[n]
    result = n if n < 2 else fib(n - 1) + fib(n - 2)
    cache[n] = result
    return result

print(fib(40))                         # 102334155 (instantly)
```

**9. Phone book**

```python
book = {'Asha': '98450', 'Ravi': '98860'}
name = 'Meena'
print(book.get(name, 'not found'))     # not found
book[name] = '99000'
for n in sorted(book):
    print(f'{n:8} {book[n]}')
```

**10. Student records (nested dictionary)**

```python
students = {
    101: {'name': 'Asha', 'marks': 90},
    102: {'name': 'Ravi', 'marks': 85},
}
best = max(students.values(), key=lambda s: s['marks'])
print(best['name'])                    # Asha
print({sid: s['marks'] for sid, s in students.items()})    # {101: 90, 102: 85}
```

**11. Flatten a list of dicts into counts (group + count)**

```python
sales = [('north', 10), ('south', 5), ('north', 7), ('east', 3), ('south', 1)]

totals = {}
for region, amount in sales:
    totals[region] = totals.get(region, 0) + amount
print(totals)                                       # {'north': 17, 'south': 6, 'east': 3}
```

**12. Word pattern**

```python
pattern, text = 'abba', 'dog cat cat dog'
words = text.split()
ok = len(pattern) == len(words) and len(set(zip(pattern, words))) == len(set(pattern)) == len(set(words))
print(ok)                                           # True
```

**13. First non-repeating character**

```python
s = 'swiss'
counts = {}
for ch in s:
    counts[ch] = counts.get(ch, 0) + 1
print(next((ch for ch in s if counts[ch] == 1), None))      # w
```

**14. Flatten a nested dictionary (recursion)**

```python
def flatten(d, parent=''):
    out = {}
    for k, v in d.items():
        key = f'{parent}.{k}' if parent else str(k)
        if isinstance(v, dict):
            out.update(flatten(v, key))
        else:
            out[key] = v
    return out

print(flatten({'a': 1, 'b': {'c': 2, 'd': {'e': 3}}}))      # {'a': 1, 'b.c': 2, 'b.d.e': 3}
```

**15. Deep merge**

```python
def deep_merge(a, b):
    out = dict(a)
    for k, v in b.items():
        if k in out and isinstance(out[k], dict) and isinstance(v, dict):
            out[k] = deep_merge(out[k], v)
        else:
            out[k] = v
    return out

print(deep_merge({'x': {'a': 1, 'b': 2}, 'y': 1}, {'x': {'b': 3}, 'z': 4}))
# {'x': {'a': 1, 'b': 3}, 'y': 1, 'z': 4}
```

**16. LRU cache with `OrderedDict`**

```python
from collections import OrderedDict

class LRU:
    def __init__(self, capacity):
        self.cap, self.data = capacity, OrderedDict()
    def get(self, key):
        if key not in self.data:
            return None
        self.data.move_to_end(key)             # mark as most recently used
        return self.data[key]
    def put(self, key, value):
        self.data[key] = value
        self.data.move_to_end(key)
        if len(self.data) > self.cap:
            self.data.popitem(last=False)      # drop the least recently used

c = LRU(2)
c.put('a', 1); c.put('b', 2); c.get('a'); c.put('c', 3)
print(list(c.data))                            # ['a', 'c']     'b' was evicted
```

**17. Memoization with the standard library**

```python
from functools import cache                    # Python 3.9+

@cache
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

print(fib(80))                                 # 23416728348467685
```

---

## 11. Advanced Topics

**1. Safe access to nested data**

```python
cfg = {'db': {'host': 'localhost'}}
print(cfg.get('db', {}).get('host'))       # localhost
print(cfg.get('cache', {}).get('host'))    # None   (no KeyError)
```

**2. Sorting a dictionary**

```python
d = {'b': 2, 'a': 3, 'c': 1}

print(dict(sorted(d.items())))                           # by key:   {'a': 3, 'b': 2, 'c': 1}
print(dict(sorted(d.items(), key=lambda kv: kv[1])))     # by value: {'c': 1, 'b': 2, 'a': 3}
print(dict(sorted(d.items(), key=lambda kv: kv[1], reverse=True)))   # {'a': 3, 'b': 2, 'c': 1}
```

A dictionary itself cannot be sorted in place; `sorted()` returns a **list**, which you can turn back into a dictionary.

**3. Tuples as keys (coordinates)**

```python
grid = {(0, 0): 'start', (2, 3): 'goal'}
print(grid[(2, 3)])              # goal
```

**4. JSON**

Dictionaries map directly to JSON objects:

```python
import json
s = json.dumps({'a': 1, 'b': [1, 2]})
print(s)                         # {"a": 1, "b": [1, 2]}
print(json.loads(s))             # {'a': 1, 'b': [1, 2]}
```

**5. `defaultdict`: automatic default values**

```python
from collections import defaultdict

dd = defaultdict(list)
dd['a'].append(1)            # no KeyError: a new empty list is created for 'a'
dd['a'].append(2)
print(dd)                    # defaultdict(<class 'list'>, {'a': [1, 2]})
print('zzz' in dd, dd['zzz'], 'zzz' in dd)   # False [] True    merely reading a missing key INSERTS it
```

**6. `Counter`: ready-made counting**

```python
from collections import Counter

c = Counter('banana')
print(c)                         # Counter({'a': 3, 'n': 2, 'b': 1})
print(c.most_common(1))          # [('a', 3)]
print(c['zzz'])                  # 0     missing keys count as 0 (and are not inserted)
c.update('aab')
print(c + Counter('b'))          # Counter({'a': 5, 'b': 3, 'n': 2})
```

**7. Dispatch table (dictionary of functions)**

```python
ops = {'+': lambda a, b: a + b, '-': lambda a, b: a - b, '*': lambda a, b: a * b}
print(ops['*'](6, 7))            # 42
```

**8. Dictionary unpacking `**`**

```python
def show(name, age):
    print(name, age)

person = {'name': 'Asha', 'age': 21}
show(**person)                   # Asha 21
```

**9. `dict` vs `OrderedDict`**

Since Python 3.7 every `dict` keeps insertion order. `OrderedDict` is still useful when you need `move_to_end()` or order-sensitive equality.

```python
from collections import OrderedDict
print({'a': 1, 'b': 2} == {'b': 2, 'a': 1})                          # True
print(OrderedDict(a=1, b=2) == OrderedDict(b=2, a=1))                # False
```

**10. Type hints, `TypedDict` and `Mapping`**

```python
from typing import TypedDict

def count(words: list[str]) -> dict[str, int]:     # built-in generics: Python 3.9+
    out: dict[str, int] = {}
    for w in words:
        out[w] = out.get(w, 0) + 1
    return out

class User(TypedDict):                              # a dict with a fixed set of string keys (checked by type checkers only)
    name: str
    age: int

u: User = {'name': 'Asha', 'age': 21}
print(count(['a', 'b', 'a']), u['name'])            # {'a': 2, 'b': 1} Asha
```

Accept the most general type in signatures: `collections.abc.Mapping[str, int]` for read-only input.

**11. Subclassing `dict` and `UserDict`**

```python
from collections import UserDict

class CaseInsensitive(UserDict):
    def __setitem__(self, key, value):
        super().__setitem__(key.lower(), value)
    def __getitem__(self, key):
        return super().__getitem__(key.lower())

ci = CaseInsensitive()
ci['Name'] = 'Asha'
print(ci['NAME'], dict(ci))                         # Asha {'name': 'Asha'}
```

Subclassing the built-in `dict` and overriding `__setitem__` does **not** affect `update()`, `setdefault()` or the constructor (C code bypasses your override). Subclass `UserDict` or `MutableMapping` when you need every path to go through your code.

**12. Structural pattern matching on dictionaries (Python 3.10+)**

```python
def handle(event):
    match event:
        case {'type': 'click', 'pos': (x, y)}:
            return f'click at {x},{y}'
        case {'type': 'key', 'key': k, **rest}:
            return f'key {k} (extra: {rest})'
        case _:
            return 'unknown'

print(handle({'type': 'click', 'pos': (3, 4)}))            # click at 3,4
print(handle({'type': 'key', 'key': 'a', 'shift': True}))   # key a (extra: {'shift': True})
```

A mapping pattern matches if the listed keys are present (extra keys are allowed) and it never raises `KeyError`.

**13. Custom objects as keys (frozen dataclass)**

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Pos:
    r: int
    c: int

grid = {Pos(0, 0): 'S', Pos(1, 2): 'G'}
print(grid[Pos(1, 2)])                              # G     equal frozen dataclass instances hash the same
```

**14. Performance notes**

```python
import timeit
setup = 'd = {i: i for i in range(100000)}; L = list(d)'
print(timeit.timeit('99999 in d', setup, number=1000) < timeit.timeit('99999 in L', setup, number=1000))   # True
```

- `d[k]`, `k in d` are O(1); building from `n` pairs is O(n).
- Prefer `for k, v in d.items()` over `for k in d: d[k]` (one lookup less per item).
- `d.get(k)` and `k in d` + `d[k]` both hash twice; the walrus form `if (v := d.get(k)) is not None:` avoids the second lookup.

---

## 12. Quick Cheat Sheet

```text
CREATE      {k: v, ...}    {}    dict(pairs)    dict(zip(ks, vs))    dict(enumerate(items, 1))
            dict(a=1)      dict.fromkeys(keys, value)    {k: v for ...}
KEYS        unique · hashable (int, str, tuple...) · NOT list/set/dict
VALUES      anything

READ        d[k] (KeyError)     d.get(k)     d.get(k, alt)     k in d (keys)
WRITE       d[k] = v   (adds if new, updates if existing)     d.update(other)
            d.setdefault(k, alt)  (insert only if missing, returns the value)
DELETE      del d[k]     d.pop(k)     d.pop(k, alt)     d.popitem() (last pair)     d.clear()

LOOP        for k in d            for k in d.keys()      for v in d.values()
            for k, v in d.items()           sorted(d)      reversed(d)
MERGE       d1 | d2     {**d1, **d2}     d1 |= d2     d1.update(d2)
COPY        d.copy() (shallow)    copy.deepcopy(d)

COMPREHENSION   {k: v for k, v in pairs if cond}
VIEWS       keys() values() items() are LIVE views; keys() and items() support & | - ^
SPEED       lookup, insert, delete, `in` → O(1) average;  `v in d.values()` → O(n)
```

```text
INTERMEDIATE
  d.get(k, alt)  (alt always evaluated)       d.pop(k, None)       d |= pairs_or_dict
  defaultdict(list)   Counter(iterable)        ChainMap(a, b)       MappingProxyType(d)
  dict(zip(ks, vs))   dict.fromkeys(keys)      {**a, **b}           sorted(d.items(), key=...)
  d.keys() & other.keys()   dict(new.items() - old.items())        max(d, key=d.get)
  update keeps existing positions; delete + re-add moves to the end
```

```text
ADVANCED
  layout: indices array + dense entries array (insertion order), resize at ~2/3 full
  __missing__ is used by d[k] only (not get / in);  subclass UserDict to intercept every write path
  {**d} accepts any keys, dict(**d) needs str keys;  literal duplicate keys: first position, last value
  match d: case {'k': v, **rest}: ...      (3.10+, extra keys allowed)
  TypedDict / Mapping for typing;   copy.deepcopy for nested data;   OrderedDict.move_to_end for LRU
  RuntimeError if the size (or the keys) change while iterating
```

---

## 13. Common Mistakes

| Mistake                                              | Fix                                                        |
|------------------------------------------------------|------------------------------------------------------------|
| `d[5]` for a missing key                             | `d.get(5)` or check `5 in d`                               |
| `{}` expecting an empty set                          | `{}` is an empty **dict**; use `set()` for a set           |
| A list as a key: `{[1, 2]: 'a'}`                     | use a tuple `(1, 2)`                                       |
| `5+6i`, `enumberate`, `rnage`                        | `5+6j`, `enumerate`, `range`                               |
| `dict([1,'one'), (2,'two')])` (bracket missing)      | `dict([(1, 'one'), (2, 'two')])`                           |
| Pairs of the wrong size: `dict([(1, 2, 3)])`         | each element must have exactly 2 items                     |
| `L1 = [(1:'one'), ...]`                              | pairs use a comma: `(1, 'one')`                            |
| `{for x in L1}`                                      | `{x: y for x, y in L1}`                                    |
| Thinking `for k in d` gives values or pairs          | it gives **keys**; use `.values()` or `.items()`           |
| Thinking `items()` returns a list                    | it returns a view; use `list(d.items())` if needed         |
| Adding/removing keys while looping                   | loop over `list(d)` or build a new dict                    |
| `dict.fromkeys(keys, [])`                            | all keys share one list; use a comprehension               |
| `d2 = d1` expecting a copy                           | `d2 = d1.copy()`                                           |
| `d = d.update(...)`                                  | `update` returns `None`; just call `d.update(...)`         |
| `value in d` to search values                        | `value in d.values()` (and note it is slow)                |
| Duplicate keys in a literal, expecting both          | the last one overwrites the earlier ones                   |
| `1`, `1.0` and `True` used as separate keys          | they are equal, so they are the same key                   |
| `d.pop(k)` for a key that may be missing             | `d.pop(k, None)`                                           |
| `d.popitem()` on an empty dictionary                 | check `if d:` first                                        |
| `=` instead of `!=` in a condition (`if map2[c2]=c1`) | use the comparison operator                               |
| Inconsistent variable names (`login`, `logins`, `Login`) | choose one name and use it everywhere                  |
| Expecting `setdefault(k, alt)` to replace an existing value | it only inserts when the key is missing             |
| Counting with `d[k] += 1` on a missing key           | initialise with `get`, `setdefault`, `defaultdict` or `Counter` |

| Mistake                                              | Why / Fix                                                          |
|------------------------------------------------------|--------------------------------------------------------------------|
| `d.get(k) or default`                                | falsy real values (`0`, `''`) are replaced; use `d.get(k, default)` |
| `d.setdefault(k, [])` in a hot loop                  | allocates a list every call; use `defaultdict(list)`               |
| reading a `defaultdict` key to "check" it            | `dd[k]` **inserts** the key; use `k in dd`                         |
| `dict(**d)` with non-string keys                     | `TypeError`; use `dict(d)` or `{**d}`                              |
| `d1 \| [('a', 1)]`                                   | `\|` needs two dicts; use `d1 \|= [...]` or `d1.update([...])`    |
| sorting a dict and expecting a dict back             | `sorted` returns a list: wrap in `dict(...)`                       |

| Mistake                                              | Why / Fix                                                          |
|------------------------------------------------------|--------------------------------------------------------------------|
| `copy()` of nested data                              | shallow: inner lists/dicts are shared; use `copy.deepcopy`         |
| overriding `__setitem__` in a `dict` subclass        | `update`, `setdefault` and the constructor bypass it; use `UserDict` |
| mutable object (or one with a changing hash) as a key | key can no longer be found; use immutable keys                    |
| editing keys while iterating (add + delete)          | `RuntimeError`; iterate over `list(d)`                             |
| `{**a, **b}` when a deep merge is needed             | only top-level keys merge; nested dicts are replaced wholesale     |
| `Counter` arithmetic dropping zero / negative counts | `+` and `-` keep only positive counts; use `.subtract()`           |

---

## 14. Practice Questions

Ten questions, grouped by level. Try each before opening the answer.

1. What is the difference between `d[k]` and `d.get(k)`?
2. What does `len({1: 'a', 1.0: 'b', True: 'c'})` return, and what is the value?
3. How do you loop over keys and values together?

4. Which of these calls insert a missing key, and which do not change the dictionary? `d[k]`, `d.get(k, 0)`, `d.setdefault(k, 0)`, `defaultdict(int)[k]`
5. How do you count the words of a text in one line?
6. What is the result of `{'a': 1, 'b': 2} | {'b': 3}` and how is it different from `|=`?
7. Why is `dict.fromkeys(['a', 'b'], [])` dangerous?

8. What does this print?

```python
d = {'a': 1, 'b': 2}
for k in d:
    d[k] = d[k] * 10
print(d)
for k in d:
    d['c'] = 0
```

9. Why is `v in d.values()` slow, and how can you make "is this value present?" fast?
10. Explain how a dict keeps insertion order and why deleting then re-adding a key moves it to the end.

<details>
<summary>Answers</summary>

1. `d[k]` raises `KeyError` for a missing key; `d.get(k)` returns `None` (or a given default) and never raises.
2. `1`, and the value is `'c'`: the three keys are equal and have the same hash, so there is one key (`1`, the first inserted) holding the last value.
3. `for k, v in d.items():`
4. `d.setdefault(k, 0)` and `defaultdict(int)[k]` insert the key. `d[k]` raises `KeyError`; `d.get(k, 0)` returns `0` without changing the dict.
5. `Counter(text.split())` from `collections` (or a loop with `d[w] = d.get(w, 0) + 1`).
6. `{'a': 1, 'b': 3}` (new dict, right side wins). `a |= b` updates `a` in place and also accepts an iterable of pairs.
7. All keys share the **same** list object, so appending through one key changes all of them. Use `{k: [] for k in keys}`.
8. `{'a': 10, 'b': 20}`, then a `RuntimeError: dictionary changed size during iteration` (the first iteration adds `'c'`). Changing values of existing keys is allowed, adding keys is not.
9. It scans all values, O(n). Keep a parallel `set` of values (or invert the dict) for O(1) tests.
10. Entries are appended to a dense array, and the hash index points into it, so iteration follows insertion order. `del` removes the entry; re-inserting appends a new entry at the end. Updating an existing key keeps its entry (and position).

</details>

### Extra drills: predict the output


Predict the output first.

```python
# 1
d = {1: 'one', 2: 'two'}
d[3] = 'three'
d[1] = 'uno'
print(d)

# 2
print(d.get(9), d.get(9, 'NA'))

# 3
print({1: 'a', 1: 'b'})

# 4
print({1: 'a', True: 'b', 1.0: 'c'})

# 5
print(dict(zip('abc', [1, 2, 3])))

# 6
print(dict(enumerate('xy', start=5)))

# 7
print({x: x % 3 for x in range(5)})

# 8
d = {'a': 1, 'b': 2}
print(d.pop('a'), d)

# 9
d = {'a': 1, 'b': 2}
print(d.popitem())

# 10
d = {}
d.setdefault('k', []).append(1)
d.setdefault('k', []).append(2)
print(d)

# 11
print({'a': 1, 'b': 2} | {'b': 3, 'c': 4})

# 12
print(list({'x': 1, 'y': 2}.items()))

# 13
d = {'a': 1}
for k in d:
    d['b'] = 2

# 14
print({v: k for k, v in {'a': 1, 'b': 2}.items()})

# 15
print(dict.fromkeys('ab', 0))

# 16
print(1 in {1: 'x'}, 'x' in {1: 'x'})

# 17
print(len({'a': 1, 'a': 2, 'b': 3}))

# 18
d = {'a': 3, 'b': 7, 'c': 5}
print(max(d, key=d.get))
print(sorted(d.items(), key=lambda kv: kv[1])[0])

# 19
d = {'a': 1, 'b': 2}
for k, v in d.items():
    print(k * v)

# 20
dict([(1, 2, 3)])
```

<details>
<summary>Answers</summary>

1. `{1: 'uno', 2: 'two', 3: 'three'}`
2. `None NA`
3. `{1: 'b'}`
4. `{1: 'c'}` (the key stays `1`, the value is the last one)
5. `{'a': 1, 'b': 2, 'c': 3}`
6. `{5: 'x', 6: 'y'}`
7. `{0: 0, 1: 1, 2: 2, 3: 0, 4: 1}`
8. `1 {'b': 2}`
9. `('b', 2)`
10. `{'k': [1, 2]}`
11. `{'a': 1, 'b': 3, 'c': 4}`
12. `[('x', 1), ('y', 2)]`
13. `RuntimeError: dictionary changed size during iteration`
14. `{1: 'a', 2: 'b'}`
15. `{'a': 0, 'b': 0}`
16. `True False` (`in` checks keys)
17. `2`
18. `b` then `('a', 3)`
19. `a` then `bb`
20. `ValueError: dictionary update sequence element #0 has length 3; 2 is required`

</details>

### Mini challenges

1. Read a sentence and print the frequency of every word, sorted by count (highest first).
2. Create a dictionary from two lists (names, marks) and print the topper.
3. Count the vowels in a string using a dictionary (`{'a': 2, 'e': 1, ...}`).
4. Invert a dictionary whose values repeat, grouping the original keys in lists.
5. Check whether two strings are **isomorphic** and also whether a string follows a **word pattern** (e.g. pattern `'abba'` with words `'dog cat cat dog'`).
6. Merge a list of dictionaries, adding the values of common keys.
7. Find the first non-repeating character in a string using a dictionary.
8. Build a menu-driven **phone book** with add, search, update, delete and list options.
9. Given a list of `(student, subject, marks)` tuples, build a nested dictionary `{student: {subject: marks}}` and print each student's average.
10. Use a dictionary as a **cache** to speed up a recursive function (such as Fibonacci or number of paths in a grid).
