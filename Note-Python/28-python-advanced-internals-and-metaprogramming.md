# Python Advanced Internals and Metaprogramming

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [How Python Runs Your Code](#1-how-python-runs-your-code)
2. [Bytecode, the dis Module, Frames and the Interpreter Loop](#2-bytecode-the-dis-module-frames-and-the-interpreter-loop)
3. [Objects, Identity, Small Object Caching and sys.getsizeof](#3-objects-identity-small-object-caching-and-sysgetsizeof)
4. [Memory Allocation](#4-memory-allocation)
5. [Reference Counting](#5-reference-counting)
6. [The Cyclic Garbage Collector and the gc Module](#6-the-cyclic-garbage-collector-and-the-gc-module)
7. [The GIL, Free-Threading and Sub-interpreters](#7-the-gil-free-threading-and-sub-interpreters)
8. [The Data Model Deep Dive: How Attribute Access Really Works](#8-the-data-model-deep-dive-how-attribute-access-really-works)
9. [Descriptors](#9-descriptors)
10. [__new__ vs __init__](#10-__new__-vs-__init__)
11. [__getattr__, __getattribute__ and __slots__](#11-__getattr__-__getattribute__-and-__slots__)
12. [Metaclasses and __init_subclass__](#12-metaclasses-and-__init_subclass__)
13. [Dynamic Code: type(), setattr, exec and eval](#13-dynamic-code-type-setattr-exec-and-eval)
14. [Monkey Patching](#14-monkey-patching)
15. [Introspection with inspect](#15-introspection-with-inspect)
16. [The Import System, importlib and Import Hooks](#16-the-import-system-importlib-and-import-hooks)
17. [weakref](#17-weakref)
18. [Talking to C: ctypes, cffi, C Extensions, Cython and PyO3](#18-talking-to-c-ctypes-cffi-c-extensions-cython-and-pyo3)
19. [Annotations, PEP 649 and PEP 749](#19-annotations-pep-649-and-pep-749)
20. [Decorators vs Descriptors vs Metaclasses, and When Metaprogramming Is Worth It](#20-decorators-vs-descriptors-vs-metaclasses-and-when-metaprogramming-is-worth-it)
21. [Quick Cheat Sheet](#quick-cheat-sheet)
22. [Practice Questions](#practice-questions)

---

A note on verification: the examples below were run on **CPython 3.9.6** (the interpreter available locally). Where output is quoted it is real 3.9 output. Anything that needs 3.10+ (for example `X | Y` in annotations at runtime, `match`, `sys._is_gil_enabled`) or whose output differs between versions (bytecode listings, GC details) is marked **unverified locally**.

---

## 1. How Python Runs Your Code

"Python is interpreted" is a simplification. The reference implementation, **CPython**, does a compile step and then interprets the result:

```
 source text (.py)
      |  tokenizer + parser (PEG parser since 3.9)
      v
 AST (abstract syntax tree)           <- the `ast` module shows this
      |  symbol table + compiler
      v
 code object holding BYTECODE         <- the `dis` module shows this
      |  evaluation loop (ceval.c)
      v
 results / side effects
```

Key facts:

- A **code object** (`function.__code__`) is the compiled, immutable form of a function body, module or class body. It holds the bytecode (`co_code`), constants (`co_consts`), names (`co_names`), local variable names (`co_varnames`), and more.
- A **function object** wraps a code object plus its globals, defaults and closure cells.
- `.pyc` files in `__pycache__/` are cached, marshalled code objects for imported modules. They skip parsing on the next import (the script you run directly is not cached, only imported modules).
- `compile()`, `exec()` and `eval()` expose the same pipeline at runtime.

```python
import ast

tree = ast.parse("total = price * qty")
print(ast.dump(tree, indent=2))   # indent= needs 3.9+
```

Other implementations exist: **PyPy** (tracing JIT, often several times faster on pure Python loops), **MicroPython**, **GraalPy**. This note is about CPython, which is what almost every web deployment uses.

Since 3.11 CPython has a **specializing adaptive interpreter** (PEP 659): hot bytecode instructions rewrite themselves into faster specialized variants (for example an `ADD` that has only ever seen ints). Python 3.13 added an **experimental JIT** (PEP 744, off by default, built with a configure flag). These change speed, not semantics.

---

## 2. Bytecode, the dis Module, Frames and the Interpreter Loop

### Reading bytecode

`dis.dis()` prints the instructions of a function. Real output on 3.9.6:

```python
import dis

def add(a, b):
    c = a + b
    return c

dis.dis(add)
```

```
  3           0 LOAD_FAST                0 (a)
              2 LOAD_FAST                1 (b)
              4 BINARY_ADD
              6 STORE_FAST               2 (c)

  4           8 LOAD_FAST                2 (c)
             10 RETURN_VALUE
```

Reading it: the interpreter is a **stack machine**. `LOAD_FAST` pushes a local variable, `BINARY_ADD` pops two values and pushes the sum, `STORE_FAST` pops into a local. The first column is the source line, the second the byte offset.

On Python 3.12 (unverified locally) the same function looks like this: `RESUME 0`, `LOAD_FAST a`, `LOAD_FAST b`, `BINARY_OP 0 (+)`, `STORE_FAST c`, `LOAD_FAST c`, `RETURN_VALUE`. Opcode names change between versions, so never depend on them in production code.

Useful pieces of the code object (real output):

```python
print(add.__code__.co_varnames)   # ('a', 'b', 'c')
print(add.__code__.co_consts)     # (None,)
print(add.__code__.co_code[:6])   # b'|\x00|\x01\x17\x00'
```

### Why bytecode knowledge is practical

Comparing two ways of writing something shows what the interpreter does:

```python
import dis
dis.dis("x = [i*2 for i in range(3)]")   # shows a nested code object for the comprehension (3.12 inlines it, PEP 709)
dis.dis("a.b.c.d")                        # three LOAD_ATTR instructions: hoist it out of hot loops
```

Global lookups (`LOAD_GLOBAL`) are dict lookups; local lookups (`LOAD_FAST`) are array indexing. That is why `len_ = len` inside a hot loop used to help. Since 3.11 the specializing interpreter caches most of this cost, so measure with `timeit` before micro-optimizing.

### Frames

Every function call creates a **frame** (the execution state: the code object, local variables, the value stack, the instruction pointer, and a link to the caller's frame). Frames form the call stack that tracebacks print.

```python
import sys

def f():
    return sys._getframe(0).f_code.co_name, sys._getframe(1).f_code.co_name

def g():
    return f()

print(g())    # ('f', 'g')
```

`sys._getframe()` is CPython-specific. `inspect.currentframe()` and `inspect.stack()` are the documented wrappers. Frames are cheap in modern CPython: since 3.11 they live in a contiguous per-thread data stack and a full frame *object* is only created lazily when something (a traceback, a debugger, `sys._getframe`) asks for it. Pure-Python calls no longer consume C stack, which is why deep recursion limits behave differently across versions. The default recursion limit is 1000 (`sys.getrecursionlimit()`).

### The interpreter loop

The heart of CPython is one big C function (`_PyEval_EvalFrameDefault` in `ceval.c`). Conceptually:

```
while True:
    instruction = next bytecode
    switch (opcode):
        LOAD_FAST:  push(locals[arg])
        BINARY_ADD: b = pop(); a = pop(); push(a + b)   # calls a.__add__(b)
        CALL:       push(call(func, args))
        ...
    check for pending signals / eval-breaker (GIL handoff, KeyboardInterrupt)
```

Two consequences:

1. Each opcode is atomic with respect to the GIL in the sense that the GIL is only released at certain check points. That does **not** make `x += 1` thread-safe, because it compiles to several opcodes (load, add, store).
2. Tracing and profiling (`sys.settrace`, `sys.setprofile`, and `sys.monitoring` from 3.12) hook into this loop. Debuggers and coverage tools are built on them.

---

## 3. Objects, Identity, Small Object Caching and sys.getsizeof

In CPython **every value is an object** with a header containing a reference count and a pointer to its type. A variable is just a name bound to an object; assignment never copies.

```python
a = [1, 2]
b = a
print(a is b, id(a) == id(b))   # True True  (id is the memory address in CPython)
```

### Small integer cache

CPython pre-creates the ints from -5 to 256 and reuses them. Real output:

```python
a = 256; b = 256
print(a is b)                    # True
a = int("257"); b = int("257")
print(a is b)                    # False  (two separate objects)
```

Inside one compiled block the compiler may merge equal constants, so `a = 257; b = 257` on one line of a script can print `True`. This is an implementation detail. **Never use `is` to compare numbers or strings; use `==`.** Use `is` for `None`, `True`, `False`, sentinels and identity checks.

Since 3.12 (PEP 683) some objects are **immortal**: their refcount is fixed and never changes, which makes them safe to share across sub-interpreters and cheaper to touch.

### String interning

Identifier-like string constants are interned (one shared object). You can intern explicitly to speed up dict key comparisons or save memory when loading many duplicate strings:

```python
import sys
print(sys.intern("hello world") is sys.intern("hello world"))   # True
```

### sys.getsizeof

`sys.getsizeof(obj)` returns the object's own size in bytes, **not** the size of the things it references. Real 3.9 output on a 64-bit build:

```python
import sys
print(sys.getsizeof([]), sys.getsizeof([1, 2, 3]))   # 56 120
print(sys.getsizeof({}), sys.getsizeof("a"))         # 64 50
print(sys.getsizeof(1), sys.getsizeof(2**100))       # 28 40
```

Notes:

- Python ints are arbitrary precision, so they grow with the value.
- A list of 3 items is 120 here because over-allocation and 8-byte pointers are counted; the three ints themselves (28 bytes each) are extra.
- Numbers change between versions (3.12 shrank some objects). Treat them as illustrative.
- For a deep total use `tracemalloc` (below) or the third-party `pympler.asizeof`.

```python
import tracemalloc
tracemalloc.start()
data = [bytearray(1000) for _ in range(1000)]
current, peak = tracemalloc.get_traced_memory()
print(current > 1_000_000)   # True
tracemalloc.stop()
```

Common mistake: believing `getsizeof(my_list)` tells you how much memory the list *and its contents* use. It does not.

---

## 4. Memory Allocation

CPython has layers of allocators:

```
 your code: [], {}, objects
        |
 object allocator  pymalloc  (small objects <= 512 bytes)
        |    arenas (256 KiB, 1 MiB in 3.10+) -> pools (4 KiB, 16 KiB in 3.10+) -> blocks of fixed size classes
        |
 raw allocator  -> malloc / free from the C library  (large objects)
        |
 operating system: mmap / brk
```

- **pymalloc** serves objects of 512 bytes or less from size-classed pools. It is much faster than `malloc` for the millions of tiny objects Python creates.
- **Free lists** keep recently freed objects of certain types (floats, tuples, frames in older versions) ready for reuse.
- **Over-allocation**: `list.append` grows the backing array in steps, so appends are amortized O(1). Real output of watching `sys.getsizeof` as a list grows (3.9):

```python
import sys
l = []; last = -1
for i in range(20):
    s = sys.getsizeof(l)
    if s != last:
        print(i, s); last = s
    l.append(i)
```

```
0 56
1 88
5 120
9 184
17 248
```

The size jumps at lengths 1, 5, 9, 17: the list reserves spare capacity.

- Memory freed by Python is not always returned to the OS (fragmentation in arenas). A long-running worker that briefly held a huge structure may keep a high resident size. The usual fixes are processing in chunks, using generators, or recycling worker processes (`gunicorn --max-requests`, Celery `worker_max_tasks_per_child`).
- Debugging memory: `tracemalloc` (snapshots and diffs by line), `gc.get_objects()`, `objgraph`, `memray` and `py-spy` (third party).
- `PYTHONMALLOC=debug` enables allocator debug hooks; `PYTHONMALLOC=malloc` bypasses pymalloc (useful with valgrind).

---

## 5. Reference Counting

The primary memory-management mechanism is **reference counting**: every object counts how many references point to it. When the count reaches zero, the object is destroyed immediately and its memory is freed.

```python
import sys
x = []
print(sys.getrefcount(x))   # 2: the name x plus the temporary argument reference
y = x
print(sys.getrefcount(x))   # 3
```

What changes a refcount: binding a name, adding to a container, passing as an argument (temporarily), `del name`, a name going out of scope, removing from a container.

### Deterministic destruction

Because of refcounting, CPython runs `__del__` and closes files at predictable moments:

```python
class Resource:
    def __del__(self):
        print("released")

r = Resource()
r = None          # prints "released" immediately in CPython
```

Do **not** rely on this for correctness. PyPy and other implementations free lazily, and a reference cycle delays destruction. Use `with` blocks and `try/finally` for resources, and `__del__` only as a last-resort safety net (exceptions inside `__del__` are printed and ignored).

### Weaknesses

- **Cycles**: two objects referencing each other never reach zero. That is what the cyclic GC (next section) is for.
- **Overhead**: every assignment touches refcounts, which is one reason free-threaded builds need extra care (see section 7).
- **Cascade**: freeing the head of a very long linked structure frees the whole chain recursively; CPython uses a "trashcan" mechanism to avoid C stack overflow.

Common mistake: `__del__` that resurrects the object or raises. Another: keeping a reference to a large object in a traceback (`sys.exc_info()`, stored exceptions) so it never dies. Delete the stored exception variable when done: `except E as e` automatically deletes `e` at the end of the block for exactly this reason.

---

## 6. The Cyclic Garbage Collector and the gc Module

Reference counting cannot free cycles, so CPython adds a **cyclic garbage collector** for container objects (lists, dicts, instances, anything that can hold references). Real output:

```python
import gc, weakref

class Node: pass

n1, n2 = Node(), Node()
n1.other = n2
n2.other = n1                 # a cycle
probe = weakref.ref(n1)       # lets us observe the object without owning it

del n1, n2
print(probe() is not None)    # True: the cycle keeps both alive
print(gc.collect(), probe())  # 4 None   (found 4 unreachable objects, then freed them)
```

The 4 are the two instances plus their two `__dict__`s on 3.9.

### How it works

- The collector tracks container objects in **three generations** (0 young, 1, 2 old). New objects start in generation 0. Objects that survive a collection are promoted.
- A generation is collected when `allocations - deallocations` exceeds its threshold. Real 3.9 values:

```python
import gc
print(gc.get_threshold())   # (700, 10, 10)
print(gc.get_count())       # e.g. (1, 0, 0)
```

- Algorithm idea: for each tracked object subtract references that come from *other tracked objects in the generation*. Anything still holding an outside reference is reachable; everything else is garbage.
- Since Python 3.4 (PEP 442) objects with `__del__` in cycles can be collected safely. Before that they landed in `gc.garbage`.
- Python 3.13 briefly shipped an incremental collector and reverted it before release; 3.14 ships an incremental GC with fewer, shorter pauses. **Unverified locally**; the generational model above is the stable mental picture.

### The gc module

| Function | Purpose |
|----------|---------|
| `gc.collect(generation=2)` | Force a collection; returns the number of unreachable objects found |
| `gc.disable()` / `gc.enable()` / `gc.isenabled()` | Turn automatic collection off or on (refcounting still works) |
| `gc.get_threshold()` / `gc.set_threshold(a, b, c)` | Tune when generations run |
| `gc.get_stats()` | Per-generation collection counts |
| `gc.get_objects()` | All tracked objects (slow, for debugging) |
| `gc.get_referrers(obj)` / `gc.get_referents(obj)` | Who points to this object, and what it points to |
| `gc.freeze()` | Move all current objects to a permanent generation, ignored by future collections |
| `gc.set_debug(gc.DEBUG_LEAK)` | Print diagnostics |

### Practical tuning

- **Pre-fork servers (gunicorn, uWSGI)**: call `gc.freeze()` in the master after loading the app, before forking workers. This keeps GC from touching (and thereby copy-on-writing) shared pages. Some deployments also raise thresholds, e.g. `gc.set_threshold(50_000, 20, 20)`, to reduce GC pauses.
- **Batch jobs** that allocate millions of long-lived objects: `gc.disable()` around the build phase can be a large speedup; re-enable afterwards.
- **Leaks in a web service** are usually a growing module-level dict/list/`lru_cache`, a closure or registered callback holding a request, or a stored exception with its traceback. The GC will not fix those because the objects are still *reachable*. Find them with `tracemalloc` snapshots compared over time.

---

## 7. The GIL, Free-Threading and Sub-interpreters

### The Global Interpreter Lock

The **GIL** is a mutex in CPython: only one thread executes Python bytecode at a time within a process. It exists because refcounting and many internal structures are not thread-safe; one big lock is simple and fast for single-threaded code.

Behavior in practice:

- A running thread is asked to release the GIL every **switch interval** (default 5 ms): `sys.getswitchinterval()` gives `0.005`.
- Blocking I/O (sockets, file reads, `time.sleep`) and many C extensions (NumPy, hashing, compression) **release** the GIL while working outside Python objects.
- Therefore threads help I/O-bound programs and C-heavy numeric code, but **not** pure-Python CPU-bound code. Measured here on 3.9 (4 jobs of a 3-million-iteration loop, wall time):

```
serial  0.55 s
threads 0.53 s     <- no speedup: the GIL
procs   1.17 s     <- slower here: process start-up and pickling cost dominate for a job this short
```

Processes pay off when each task runs for seconds, not milliseconds. The benchmark script was:

```python
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor
import time

def burn(n):
    s = 0
    for i in range(n):
        s += i * i
    return s

def run(executor_cls):
    t = time.perf_counter()
    with executor_cls(4) as ex:
        list(ex.map(burn, [3_000_000] * 4))
    return time.perf_counter() - t

if __name__ == "__main__":     # required for multiprocessing on macOS/Windows (spawn)
    print(run(ThreadPoolExecutor), run(ProcessPoolExecutor))
```

### The GIL does not make your code thread-safe

```python
counter = 0
def inc():
    global counter
    for _ in range(100_000):
        counter += 1      # LOAD_GLOBAL, LOAD_CONST, BINARY_ADD, STORE_GLOBAL: not atomic
```

Two threads can interleave between the load and store and lose updates. Protect shared mutable state with `threading.Lock`, use `queue.Queue`, or avoid sharing. (Some single operations like `list.append` and `dict[key] = v` are atomic in CPython, but do not build designs on that.)

### Options for real parallelism

| Need | Tool |
|------|------|
| Many concurrent network calls | `asyncio` or threads |
| CPU-bound Python | `multiprocessing` / `ProcessPoolExecutor` |
| Numeric arrays | NumPy, Polars (release the GIL internally) |
| Hot loops | Cython, Numba, Rust via PyO3, C extensions |
| Web servers | Multiple worker processes (gunicorn/uvicorn workers) |

### Free-threading (PEP 703) -- unverified locally

Python 3.13 introduced an **experimental free-threaded build** (`python3.13t`) with the GIL disabled; PEP 779 made it officially supported (but optional) in 3.14. In that build:

- `sys._is_gil_enabled()` returns `False` (this function does not exist on 3.9: `hasattr(sys, "_is_gil_enabled")` printed `False` locally).
- Threads run Python code truly in parallel. CPU-bound threaded code can scale with cores.
- Single-threaded code is somewhat slower (biased reference counting, per-object locks) and extension modules must declare support, otherwise the interpreter re-enables the GIL on import (`PYTHON_GIL=0` forces it off, `PYTHON_GIL=1` forces on).
- Race conditions that the GIL used to hide can now appear. Thread-safe design (locks, queues, immutable data) matters more.

### Sub-interpreters -- unverified locally

A process can host several isolated interpreters. Since 3.12 (PEP 684) each can have its **own GIL**, but the feature was only reachable from the C API. Python 3.14 adds the `concurrent.interpreters` module (PEP 734) and `InterpreterPoolExecutor`. Objects are not shared between interpreters (data is copied or shared via special channels), so it sits between threads (shared memory, one GIL) and processes (isolated, heavy).

---

## 8. The Data Model Deep Dive: How Attribute Access Really Works

Special ("dunder") methods are the protocol through which syntax maps to behavior. `a + b` calls `type(a).__add__(a, b)`, `len(x)` calls `type(x).__len__(x)`, `x[k]` calls `__getitem__`. Python looks dunders up on the **type**, not on the instance, so assigning `obj.__len__ = ...` does not change `len(obj)`.

### The lookup order for `obj.name`

`object.__getattribute__` implements this algorithm:

```
1. Find `name` in type(obj).__mro__  (first class that defines it)  -> call it `attr`
2. If attr is a DATA descriptor (defines __set__ or __delete__):  return attr.__get__(obj, type(obj))
3. If name is in obj.__dict__:                                    return that value
4. If attr is a NON-DATA descriptor (only __get__):               return attr.__get__(obj, type(obj))
5. If attr exists (plain class attribute):                        return attr
6. If the class defines __getattr__:                              return type(obj).__getattr__(obj, name)
7. raise AttributeError
```

```
          data descriptor in class? ---yes---> use it (beats the instance dict)
                  | no
          name in instance __dict__? ---yes---> use it
                  | no
          non-data descriptor / plain class attribute? ---yes---> use it
                  | no
          __getattr__ defined? ---yes---> call it
                  | no
          AttributeError
```

This single table explains: why properties can't be overridden by assigning to the instance, why methods can be shadowed by instance attributes, and why `__getattr__` is only a *fallback*.

For `Class.name` (attribute on a class), `type.__getattribute__` looks through the metaclass for data descriptors, then the class's MRO (calling `__get__(None, cls)` on descriptors), then the metaclass.

### The MRO

`Class.__mro__` is the C3 linearization used for lookups and `super()`:

```python
class A: pass
class B(A): pass
class C(A): pass
class D(B, C): pass
print([k.__name__ for k in D.__mro__])   # ['D', 'B', 'C', 'A', 'object']
```

`super()` does not mean "the parent"; it means "the next class after this one in the MRO of `type(self)`". That is what makes cooperative multiple inheritance work, provided every class calls `super().method()`.

### Frequently used protocols

| Protocol | Methods |
|----------|---------|
| Object creation | `__new__`, `__init__`, `__del__` |
| Representation | `__repr__`, `__str__`, `__format__`, `__bytes__` |
| Comparison / hashing | `__eq__`, `__lt__`..., `__hash__` (defining `__eq__` without `__hash__` makes the class unhashable) |
| Containers | `__len__`, `__getitem__`, `__setitem__`, `__contains__`, `__iter__`, `__reversed__` |
| Iteration | `__iter__`, `__next__`; async: `__aiter__`, `__anext__` |
| Callables | `__call__` |
| Context managers | `__enter__`, `__exit__`; async: `__aenter__`, `__aexit__` |
| Arithmetic | `__add__`, `__radd__`, `__iadd__`, ... (return `NotImplemented` to let the other operand try) |
| Attribute access | `__getattribute__`, `__getattr__`, `__setattr__`, `__delattr__`, `__dir__` |
| Descriptors | `__get__`, `__set__`, `__delete__`, `__set_name__` |
| Class creation | `__init_subclass__`, `__class_getitem__`, metaclass `__new__`/`__call__`/`__prepare__` |
| Truthiness | `__bool__`, falling back to `__len__` |

### A small complete example

```python
from functools import total_ordering

@total_ordering
class Money:
    __slots__ = ("cents",)

    def __init__(self, cents: int):
        self.cents = cents

    def __repr__(self):
        return f"Money({self.cents})"

    def __eq__(self, other):
        if not isinstance(other, Money):
            return NotImplemented         # not False: lets Python try the reflected operation
        return self.cents == other.cents

    def __lt__(self, other):
        if not isinstance(other, Money):
            return NotImplemented
        return self.cents < other.cents

    def __hash__(self):
        return hash(self.cents)

    def __add__(self, other):
        if not isinstance(other, Money):
            return NotImplemented
        return Money(self.cents + other.cents)

    __radd__ = lambda self, other: self if other == 0 else NotImplemented   # makes sum() work

print(sum([Money(100), Money(250)]), Money(5) < Money(7))
```

---

## 9. Descriptors

A **descriptor** is any object stored as a *class attribute* that defines `__get__`, and optionally `__set__` and `__delete__`. Descriptors are the mechanism behind `property`, methods, `classmethod`, `staticmethod`, `__slots__`, `functools.cached_property`, and the field objects in ORMs and Pydantic-like libraries.

### The protocol

```python
class Descriptor:
    def __set_name__(self, owner, name): ...        # called once at class creation
    def __get__(self, obj, objtype=None): ...       # obj is None when accessed on the class
    def __set__(self, obj, value): ...              # makes it a DATA descriptor
    def __delete__(self, obj): ...
```

### A validating descriptor (real output)

```python
class Positive:
    def __set_name__(self, owner, name):
        self.name = "_" + name                  # where we store the value on each instance

    def __get__(self, obj, objtype=None):
        if obj is None:                         # accessed on the class: return the descriptor
            return self
        return getattr(obj, self.name)

    def __set__(self, obj, value):
        if value <= 0:
            raise ValueError(f"{self.name[1:]} must be positive")
        setattr(obj, self.name, value)

class Item:
    price = Positive()
    qty = Positive()
    def __init__(self, price, qty):
        self.price, self.qty = price, qty

i = Item(5, 2)
print(i.price, i.__dict__)    # 5 {'_price': 5, '_qty': 2}
try:
    i.qty = 0
except ValueError as e:
    print(e)                  # qty must be positive
```

One descriptor instance is shared by **all** instances of the class, so per-instance data must live on the instance (here `_price`), never on `self` of the descriptor. Storing it on the descriptor is the classic bug that makes every object share one value.

### Data vs non-data descriptors

A descriptor with `__set__` or `__delete__` is a **data descriptor** and beats the instance `__dict__`. One with only `__get__` is **non-data** and loses to the instance dict. Real output:

```python
class NonData:
    def __get__(self, o, t=None):
        return "descriptor"

class C:
    x = NonData()

c = C()
print(c.x)                      # descriptor
c.__dict__["x"] = "instance"
print(c.x)                      # instance  (the instance dict wins over a non-data descriptor)
```

This is exactly how `functools.cached_property` works: it is non-data, computes once, stores the result in `obj.__dict__`, and from then on the instance dict wins so `__get__` is never called again.

### How methods work

Functions are non-data descriptors. `A().m` calls `function.__get__(instance, A)`, which returns a **bound method** that pre-supplies `self`:

```python
class A:
    def m(self):
        return 1

a = A()
print(type(A.__dict__["m"]))                 # <class 'function'>
print(A.m)                                   # plain function (3.x: obj is None -> function itself)
print(a.m)                                   # <bound method A.m of ...>
print(A.__dict__["m"].__get__(a, A)())       # 1   (what a.m() does internally)
```

`classmethod.__get__` binds the class, `staticmethod.__get__` binds nothing, and `property.__get__` calls the getter. A `property` is just a data descriptor written in C:

```python
class P:
    @property
    def v(self):
        return 1

print(type(P.__dict__["v"]))   # <class 'property'>
```

### Descriptors for reuse

If you copy the same `@property` getter/setter pair to ten attributes, write one descriptor and use it ten times, as in `Positive` above. Beware of `__set_name__` (3.6+); older code needed explicit name arguments.

### Common mistakes

- Forgetting `if obj is None: return self`, which breaks `Class.attr` and introspection tools.
- Storing state on the descriptor (shared across instances).
- Using a descriptor on an instance (`self.x = Positive()` in `__init__`): descriptors only work as **class** attributes.
- Defining `__slots__` and a same-named class attribute (conflict).

---

## 10. __new__ vs __init__

Calling a class runs `type.__call__(cls, *args)`, which does two steps:

```
instance = cls.__new__(cls, *args)          # allocates and returns the object
if isinstance(instance, cls):
    instance.__init__(*args)                # initializes it (return value must be None)
```

| | `__new__` | `__init__` |
|---|---|---|
| Role | Create the object | Configure the object |
| Receives | The class (`cls`) | The instance (`self`) |
| Returns | The new instance (any object) | Must return `None` |
| Typical use | Immutable subclasses, singletons, caching, factories | Everything else |

You almost never need `__new__`. You need it when the object's value must be fixed **at creation**, which is the case when subclassing immutable built-ins (`int`, `str`, `tuple`):

```python
class Celsius(float):
    def __new__(cls, value):
        if value < -273.15:
            raise ValueError("below absolute zero")
        return super().__new__(cls, value)      # float is immutable: set value here, not in __init__

print(Celsius(21.5) + 1)     # 22.5
```

Singleton and instance cache (real output of the singleton check `Single() is Single()`: `True`):

```python
class Single:
    _inst = None
    def __new__(cls):
        if cls._inst is None:
            cls._inst = super().__new__(cls)
        return cls._inst
```

Gotcha: with a `__new__` singleton, `__init__` runs **every** time you call the class, re-initializing the one object. A module-level instance or a function is usually simpler than a singleton class.

If `__new__` returns an object that is not an instance of `cls`, `__init__` is skipped. Also, `copy`/`pickle` create objects via `__new__` without calling `__init__` (see `__reduce__`/`__getnewargs__` for classes with required `__new__` arguments).

---

## 11. __getattr__, __getattribute__ and __slots__

### `__getattr__`: the fallback

Called **only** when normal lookup fails. Great for delegation and lazy attributes:

```python
class G:
    def __getattr__(self, name):
        return f"missing:{name}"

g = G()
g.real = 1
print(g.real, g.foo)      # 1 missing:foo
```

A proxy/wrapper that forwards everything else to a wrapped object:

```python
class Timed:
    def __init__(self, wrapped):
        self._wrapped = wrapped

    def __getattr__(self, name):
        attr = getattr(self._wrapped, name)
        if callable(attr):
            def wrapper(*a, **k):
                import time
                t = time.perf_counter()
                try:
                    return attr(*a, **k)
                finally:
                    print(f"{name} took {time.perf_counter() - t:.6f}s")
            return wrapper
        return attr
```

Gotcha: `__getattr__` that reads `self._wrapped` before it exists (during unpickling or copying) recurses infinitely. Guard with `if name.startswith("_"): raise AttributeError(name)`.

### `__getattribute__`: every access

Called for **every** attribute read, including ones that exist. Always delegate to `super().__getattribute__` (or `object.__getattribute__`), otherwise you recurse forever:

```python
class Log:
    def __getattribute__(self, name):
        print("get", name)
        return super().__getattribute__(name)
    x = 1

Log().x      # prints: get x
```

`__setattr__` and `__delattr__` are the write-side equivalents. Inside `__setattr__` use `super().__setattr__(name, value)` or `object.__setattr__`, never `self.name = value` (infinite recursion). Raise `AttributeError` from `__getattr__` for unknown names, not `KeyError`, or `hasattr()` and `getattr(obj, n, default)` break.

### `__slots__`

`__slots__ = ("a", "b")` replaces the per-instance `__dict__` with fixed slots (each slot is itself a descriptor on the class). Benefits: smaller instances, faster attribute access, no accidental new attributes. Costs: no `__dict__` (so no `cached_property` unless you include `__dict__` in slots), no dynamic attributes, careful with inheritance.

```python
class S:
    __slots__ = ("a",)

print(hasattr(S(), "__dict__"))    # False
```

Also see `dataclasses.dataclass(slots=True)` (3.10+).

---

## 12. Metaclasses and __init_subclass__

### Classes are objects

A class is an instance of its **metaclass**, by default `type`. `class K: ...` is shorthand for `K = type("K", bases, namespace)`.

```
 instance  --is an instance of-->  class  --is an instance of-->  metaclass (type)  --> type
```

```python
class K: pass
print(type(K), type(type))       # <class 'type'> <class 'type'>
```

### `__init_subclass__`: the simple 90% solution

Added in 3.6 (PEP 487). It runs on the **parent** whenever a subclass is defined, with no metaclass needed. Ideal for plugin registries and class-level validation. Real output:

```python
registry = {}

class Plugin:
    def __init_subclass__(cls, /, key=None, **kwargs):
        super().__init_subclass__(**kwargs)
        registry[key or cls.__name__.lower()] = cls

class Csv(Plugin, key="csv"): pass
class Json(Plugin): pass

print(registry)    # {'csv': <class '__main__.Csv'>, 'json': <class '__main__.Json'>}
```

Class keyword arguments (`key="csv"`) are passed to `__init_subclass__`. Related tools: `__set_name__` on attributes (called at class creation), `__class_getitem__` (makes `Cls[int]` work), and class decorators.

### Writing a metaclass

A metaclass customizes class creation (`__new__`/`__init__`/`__prepare__`) and class calling (`__call__`). Real output of the hooks firing:

```python
class Meta(type):
    def __new__(mcls, name, bases, ns):
        print("Meta.__new__", name)
        ns["added"] = True                       # modify the namespace before the class exists
        return super().__new__(mcls, name, bases, ns)

    def __call__(cls, *a, **k):
        print("Meta.__call__", cls.__name__)     # runs on every K(...)
        return super().__call__(*a, **k)

class K(metaclass=Meta):
    def __init__(self):
        print("K.__init__")

k = K()
print(K.added, type(K))
```

```
Meta.__new__ K
Meta.__call__ K
K.__init__
True <class '__main__.Meta'>
```

`__prepare__(mcls, name, bases)` returns the namespace dict the class body executes in (for example an ordered or recording dict). Since 3.6 class bodies preserve definition order anyway.

### Where metaclasses are really used

- **ABCs**: `abc.ABCMeta` enforces abstract methods and registers virtual subclasses.
- **Enums**: `enum.EnumMeta` makes `Color.RED` members and iteration work.
- **ORMs / frameworks**: older Django models and SQLAlchemy's declarative base historically used metaclasses to collect field definitions. SQLAlchemy 2.0's `DeclarativeBase` uses `__init_subclass__` instead, which is the modern trend.
- `typing.Protocol`, `typing.NamedTuple`.

### Metaclass pitfalls

- **Conflicts**: a class can have one metaclass; combining two libraries' base classes with different metaclasses gives "metaclass conflict" and requires a combined subclass of both.
- They are inherited by all subclasses, which can surprise users of your base class.
- They are hard to read and debug. Prefer, in this order: plain functions, decorators, class decorators, `__init_subclass__`, descriptors, and only then a metaclass.

---

## 13. Dynamic Code: type(), setattr, exec and eval

### `type()` with three arguments builds classes

```python
Dyn = type("Dyn", (), {"hi": lambda self: "hi"})
print(Dyn().hi(), Dyn.__mro__)      # hi (<class '__main__.Dyn'>, <class 'object'>)
```

Practical uses: generating model classes from a schema, test doubles, `dataclasses.make_dataclass`, `collections.namedtuple`, `pydantic.create_model`.

```python
from dataclasses import make_dataclass
Point = make_dataclass("Point", [("x", int), ("y", int, 0)])
print(Point(1))     # Point(x=1, y=0)
```

### `getattr`, `setattr`, `hasattr`, `delattr`, `vars`

```python
class Config: pass
cfg = Config()
for key, value in {"debug": True, "port": 8000}.items():
    setattr(cfg, key, value)
print(cfg.port, getattr(cfg, "missing", "default"), vars(cfg))
```

Dynamic dispatch by name (common in command handlers):

```python
class Handler:
    def do_start(self): return "starting"
    def do_stop(self):  return "stopping"
    def run(self, command):
        method = getattr(self, f"do_{command}", None)
        if method is None:
            raise ValueError(f"unknown command {command!r}")
        return method()
```

Only dispatch to a **whitelisted prefix** (`do_`) like this. `getattr(obj, user_input)` with unfiltered input can reach `__class__`, `__globals__`, and from there nearly anything.

### `eval` and `exec`: powerful and dangerous

`eval(expr)` evaluates one expression and returns the value; `exec(code)` runs statements. Both run arbitrary code with your process's permissions.

```python
print(eval("2+3"))                 # 5
ns = {}
exec("val = 41 + 1", ns)
print(ns["val"])                   # 42
```

**Never pass untrusted input to `eval`/`exec`/`compile`.** Restricting `__builtins__` (`eval(s, {"__builtins__": {}})`) is **not** a sandbox: attribute chains like `().__class__.__bases__[0].__subclasses__()` escape it. Safer alternatives:

| Goal | Use |
|------|-----|
| Parse a literal (numbers, strings, lists, dicts) | `ast.literal_eval` |
| Parse config/data | `json`, `tomllib`, `yaml.safe_load` (never `yaml.load` on untrusted input) |
| Math expressions from users | a small parser (`ast` with an explicit node whitelist) or a library like `simpleeval` |
| Running untrusted code at all | A separate process/container with OS-level isolation, not a Python-level trick |

`ast.literal_eval` rejects anything that is not a literal. Real output:

```python
import ast
print(ast.literal_eval("[1, {'a': 2}]"))                 # [1, {'a': 2}]
try:
    ast.literal_eval("__import__('os').getcwd()")
except ValueError as e:
    print("ValueError", e)                               # ValueError malformed node or string: <ast.Call object at 0x...>
```

Also dangerous: `pickle.loads` of untrusted data (arbitrary code execution on load), `str.format` on user-controlled format strings (can read attributes: `"{0.__class__}".format(x)`), and `__import__`/`importlib.import_module` with user-controlled names.

### Compiling and executing into a module

```python
import types
m = types.ModuleType("virt")
exec("val = 41 + 1", m.__dict__)
print(m.val)     # 42
```

### Practical, safe dynamic code: a whitelisting expression evaluator

```python
import ast, operator

OPS = {ast.Add: operator.add, ast.Sub: operator.sub, ast.Mult: operator.mul,
       ast.Div: operator.truediv, ast.USub: operator.neg}

def safe_eval(expr: str) -> float:
    def ev(node):
        if isinstance(node, ast.Expression):
            return ev(node.body)
        if isinstance(node, ast.Constant) and isinstance(node.value, (int, float)):
            return node.value
        if isinstance(node, ast.BinOp) and type(node.op) in OPS:
            return OPS[type(node.op)](ev(node.left), ev(node.right))
        if isinstance(node, ast.UnaryOp) and type(node.op) in OPS:
            return OPS[type(node.op)](ev(node.operand))
        raise ValueError(f"disallowed expression: {ast.dump(node)[:40]}")
    return ev(ast.parse(expr, mode="eval"))

print(safe_eval("2 * (3 + 4) - 1"))      # 13
```

(Written for 3.8+; `ast.Constant` replaced `ast.Num`. Not run for the power operator because it is deliberately omitted: `2 ** 10**10` can hang a server.)

---

## 14. Monkey Patching

Monkey patching is replacing attributes of modules or classes at runtime. Real output:

```python
import math
orig = math.sqrt
math.sqrt = lambda x: -1
print(math.sqrt(4))     # -1   (every user of math.sqrt in the process is affected)
math.sqrt = orig
```

Legitimate uses:

- **Tests**: replace network calls, clocks, environment. Use `unittest.mock.patch` or pytest's `monkeypatch` fixture, which **restore automatically**.
- **Compatibility shims** and hot-fixes of third-party bugs while waiting for an upstream release.
- Instrumentation libraries (APM agents, `gevent.monkey.patch_all()`).

```python
# pytest
def test_uses_fixed_time(monkeypatch):
    import time
    monkeypatch.setattr(time, "time", lambda: 1_700_000_000.0)
    assert time.time() == 1_700_000_000.0
```

```python
from unittest.mock import patch

with patch("myapp.emailer.send_email") as fake:     # patch where the name is LOOKED UP
    run_signup()
    fake.assert_called_once()
```

### The classic mistake: patching the wrong name

If `app/service.py` does `from app.emailer import send_email`, then `service.send_email` is its own reference. Patching `app.emailer.send_email` does nothing for `service`. Patch `app.service.send_email` (where it is used).

### Risks

- Global, invisible, order-dependent behavior that confuses everyone else.
- Breaks on library upgrades because you depend on private details.
- Can't patch built-in/C types (`int.foo = 1` raises `TypeError`).
- Keep patches tiny, documented, centralized, and reversible. Prefer dependency injection (pass the function in) when you control the code.

---

## 15. Introspection with inspect

Introspection means examining objects at runtime. Built-ins: `type`, `isinstance`, `dir`, `vars`, `getattr`, `callable`, `id`, `help`. The `inspect` module goes deeper. Real output:

```python
import inspect

def fn(a, b: int = 2, *args, key=None, **kw) -> str: ...

sig = inspect.signature(fn)
print(sig)                               # (a, b: int = 2, *args, key=None, **kw) -> str
print(list(sig.parameters))              # ['a', 'b', 'args', 'key', 'kw']
print(sig.return_annotation)             # <class 'str'>
print(sig.parameters["b"].default, sig.parameters["b"].kind)   # 2 POSITIONAL_OR_KEYWORD
```

| Function | Purpose |
|----------|---------|
| `inspect.signature(f)` | Parameters, defaults, annotations (FastAPI and Typer use this to build APIs/CLIs) |
| `inspect.getsource(obj)` | Source text (needs the `.py` file) |
| `inspect.getmembers(obj, predicate)` | List attributes, e.g. `inspect.isfunction`, `inspect.isclass`, `inspect.isdatadescriptor` |
| `inspect.isfunction/ismethod/isclass/iscoroutinefunction/isgeneratorfunction` | Kind checks |
| `inspect.getmodule`, `getfile`, `getdoc` | Where something is defined, docstrings |
| `inspect.currentframe()`, `stack()`, `trace()` | Frames and call stack |
| `inspect.get_annotations(obj)` | Safe annotation access (3.10+); in 3.14 prefer `annotationlib.get_annotations` |
| `inspect.getattr_static(obj, name)` | Look up an attribute without triggering descriptors or `__getattr__` |
| `inspect.unwrap(f)` | Follow `__wrapped__` through `functools.wraps` decorators |

### Example: a tiny dependency injector

This is the same idea FastAPI uses to read your endpoint's parameters:

```python
import inspect

def inject(func, **available):
    sig = inspect.signature(func)
    kwargs = {}
    for name, param in sig.parameters.items():
        if name in available:
            kwargs[name] = available[name]
        elif param.default is inspect.Parameter.empty:
            raise TypeError(f"cannot supply required parameter {name!r}")
    return func(**kwargs)

def handler(db, user, limit=10):
    return f"{db}:{user}:{limit}"

print(inject(handler, db="pg", user="ana"))      # pg:ana:10
```

### Example: finding all subclasses and methods

```python
print(Plugin.__subclasses__())                                  # direct subclasses
print([n for n, f in inspect.getmembers(Handler, inspect.isfunction) if n.startswith("do_")])
```

### Gotchas

- Signatures of C-implemented built-ins are sometimes unavailable (`ValueError`).
- `inspect.getsource` fails for code defined in `exec`, the REPL, or compiled-only modules.
- Decorators hide the original signature unless they use `functools.wraps` (which sets `__wrapped__` so `signature()` follows it).
- Introspection works on the Python object model; do not use it where simple polymorphism would do.

---

## 16. The Import System, importlib and Import Hooks

`import x` does this:

```
1. sys.modules["x"] exists?  -> return it (modules are cached singletons)
2. Ask each finder in sys.meta_path to find a spec for "x"
       default finders: BuiltinImporter, FrozenImporter, PathFinder (searches sys.path)
3. The spec's loader creates the module object and EXECUTES the module code in its namespace
4. Store in sys.modules, bind the name in the importing scope
```

Because step 1 is a cache, module top-level code runs **once per process**, and module globals are shared state (a common way to hold a singleton like a DB engine).

### importlib essentials

```python
import importlib, importlib.util, sys

mod = importlib.import_module("json")          # import by string (plugin systems, settings)
print(mod.__name__)

spec = importlib.util.find_spec("json")
print(spec.name, spec.origin.split("/")[-1])   # json __init__.py

importlib.reload(mod)                          # re-executes module code; existing references to old objects stay stale
```

Load a file as a module without putting it on `sys.path`:

```python
import importlib.util

def load_from_path(name, path):
    spec = importlib.util.spec_from_file_location(name, path)
    module = importlib.util.module_from_spec(spec)
    sys.modules[name] = module          # register before exec so circular imports resolve
    spec.loader.exec_module(module)
    return module
```

Plugin discovery via **entry points** (the standard for installed packages): `importlib.metadata.entry_points(group="myapp.plugins")` (3.10+ returns a selectable object; on 3.9 it returns a dict).

### Import hooks

A **meta path finder** can intercept imports. Real output of one that blocks a module:

```python
import importlib.abc, sys

class Blocker(importlib.abc.MetaPathFinder):
    def find_spec(self, name, path, target=None):
        if name == "forbidden":
            raise ImportError("blocked by policy")
        return None                       # None = not mine, try the next finder

sys.meta_path.insert(0, Blocker())
try:
    import forbidden
except ImportError as e:
    print(e)                              # blocked by policy
```

Real uses: pytest's assertion rewriting, lazy importing, import-time auditing, `six.moves`, loading modules from zip/database/network, transpilers.

### Circular imports

`a.py` imports `b`, `b.py` imports `a`: the second import returns the half-initialized module from `sys.modules`, so names defined later in `a` are missing (`ImportError: cannot import name`). Fixes: move the shared code into a third module, import inside the function that needs it, or import the module (`import a`) rather than names from it (`from a import f`). In web apps this commonly occurs between `models` and `schemas`/`routers`.

### Startup cost

`python -X importtime script.py` prints per-module import time to stderr. Lazy imports inside functions shorten CLI start-up (PEP 810 explicit lazy imports is proposed for a future version; **unverified**).

---

## 17. weakref

A **weak reference** points to an object without increasing its refcount, so it does not keep the object alive. When the object dies the reference becomes `None`. Real output:

```python
import weakref

class Big: pass

b = Big()
w = weakref.ref(b)
print(w() is b)     # True
del b
print(w())          # None   (object freed immediately by refcounting)
```

### Tools

| Tool | Use |
|------|-----|
| `weakref.ref(obj, callback=None)` | Call `w()` to get the object or `None` |
| `weakref.proxy(obj)` | Behaves like the object; raises `ReferenceError` after death |
| `weakref.WeakValueDictionary` | Cache whose values vanish when no one else uses them |
| `weakref.WeakKeyDictionary` / `WeakSet` | Attach data to objects you don't own without leaking them |
| `weakref.WeakMethod(bound_method)` | Weak ref to a bound method (a plain `ref` to `obj.method` dies at once, because the bound method object is temporary) |
| `weakref.finalize(obj, func, *args)` | Run cleanup when the object is collected (or at exit); more reliable than `__del__` |

```python
cache = weakref.WeakValueDictionary()
o = Big()
cache["k"] = o
del o
print(len(cache))    # 0
```

Use cases: caches of expensive objects, observer/event-listener lists that must not keep subscribers alive, parent back-pointers in trees (avoid cycles), per-object metadata.

Limits: built-in `int`, `str`, `tuple`, `list`, `dict` instances cannot be weakly referenced (subclasses can); classes with `__slots__` need `"__weakref__"` in the slots.

---

## 18. Talking to C: ctypes, cffi, C Extensions, Cython and PyO3

Why: reuse an existing C library, speed up hot loops, or access OS features.

| Approach | Effort | Speed | Best for |
|----------|--------|-------|----------|
| `ctypes` (stdlib) | Low | Call overhead | Quick calls into a shared library, no compile |
| `cffi` (third party) | Low-medium | Good in API mode | Cleaner binding, PyPy friendly |
| C extension / C API | High | Best | CPython core-level libraries |
| Cython | Medium | Very good | Typed Python-like code compiled to C |
| PyO3 + maturin (Rust) | Medium | Very good | Safe, fast modules (used by `pydantic-core`, `cryptography`, `ruff`/`uv` tooling ecosystem, `polars`) |
| `pybind11` / `nanobind` (C++) | Medium | Very good | C++ libraries |
| Numba / NumPy vectorization | Low | Very good for numeric | Numeric code with no C at all |

### ctypes (real output, macOS libc)

```python
import ctypes, ctypes.util

libc = ctypes.CDLL(ctypes.util.find_library("c"))
print(libc.abs(-5))                       # 5

libc.strlen.argtypes = [ctypes.c_char_p]  # ALWAYS declare types; the defaults assume int
libc.strlen.restype = ctypes.c_size_t
print(libc.strlen(b"hello"))              # 5
```

Rules: declare `argtypes` and `restype` (wrong types cause silent corruption or crashes), pass `bytes` for `char*`, use `ctypes.byref` for out-parameters, and remember a bad call can segfault the whole interpreter.

### cffi (unverified locally; not installed)

```python
from cffi import FFI
ffi = FFI()
ffi.cdef("size_t strlen(const char *s);")
C = ffi.dlopen(None)                       # the C standard library
print(C.strlen(b"hello"))                  # 5
```

### Writing a C extension, in outline

```c
#include <Python.h>
static PyObject* add(PyObject* self, PyObject* args) {
    long a, b;
    if (!PyArg_ParseTuple(args, "ll", &a, &b)) return NULL;
    return PyLong_FromLong(a + b);
}
static PyMethodDef Methods[] = {{"add", add, METH_VARARGS, "Add"}, {NULL, NULL, 0, NULL}};
static struct PyModuleDef mod = {PyModuleDef_HEAD_INIT, "fast", NULL, -1, Methods};
PyMODINIT_FUNC PyInit_fast(void) { return PyModule_Create(&mod); }
```

Built via `setuptools.Extension` or a `pyproject.toml` build backend. You must manage reference counts by hand (`Py_INCREF`/`Py_DECREF`), which is the main source of bugs; this is a strong reason to prefer Cython or PyO3. Extensions can release the GIL around long C work with `Py_BEGIN_ALLOW_THREADS`. The stable ABI (`abi3`) lets one wheel work across Python versions.

### Cython and PyO3 mention

Cython compiles a `.pyx` file (Python plus optional C type declarations such as `cdef int i`) to C. PyO3 lets you write Rust functions annotated with `#[pyfunction]` and build wheels with `maturin`. Both give you a normal `import fast` in Python. Neither was run here (**unverified locally**). Distribute binary **wheels** (`cibuildwheel` for many platforms) so users do not need a compiler.

---

## 19. Annotations, PEP 649 and PEP 749

Annotations (`x: int`, `def f(a: str) -> int`) are stored on objects but **not enforced** by Python. Libraries (Pydantic, FastAPI, SQLAlchemy 2.0, dataclasses, Typer) read them at runtime.

```python
def greet(name: str, times: int = 1) -> str: ...
print(greet.__annotations__)    # {'name': <class 'str'>, 'times': <class 'int'>, 'return': <class 'str'>}
```

### The forward reference problem

Annotations are evaluated when the `def`/class statement runs, so a name that is not yet defined fails:

```python
class Node:
    def link(self, other: Node): ...        # NameError on <= 3.13 (Node not bound yet)
```

Historical fixes:

1. **String annotations**: `other: "Node"`.
2. **`from __future__ import annotations`** (PEP 563, 3.7+): every annotation is stored as a string and evaluated lazily with `typing.get_type_hints()`. It must be the first statement in the file. It also lets you write `int | None` in annotations on 3.7/3.9 where the *annotation* is never evaluated (but `get_type_hints` and libraries that evaluate it, such as Pydantic, still need 3.10+ for `X | Y`).

### PEP 649 / PEP 749: deferred evaluation in Python 3.14 (unverified locally)

Python 3.14 changes the default: annotations are compiled into a hidden function that runs **only when someone asks** for `__annotations__`. Forward references just work without quotes or the future import, and there is no import-time cost for unused annotations. A new module `annotationlib` provides:

```python
# Python 3.14+
from annotationlib import get_annotations, Format

get_annotations(func, format=Format.VALUE)       # evaluate; NameError if something is undefined
get_annotations(func, format=Format.FORWARDREF)  # undefined names become ForwardRef objects
get_annotations(func, format=Format.STRING)      # return source-like strings
```

PEP 749 sets the migration: `from __future__ import annotations` keeps working but is deprecated for eventual removal (not before 3.13 goes end-of-life), and `typing.get_type_hints` keeps working. Other related changes: PEP 695 (3.12) added `type` aliases and `class Box[T]:` syntax whose bounds are also lazily evaluated, and `__type_params__` on generics.

Practical advice: write annotations normally; on 3.13 and older use string quotes or the future import only when forward references need them, and always read annotations through `typing.get_type_hints()` or `inspect.get_annotations()` rather than touching `__annotations__` directly. Beware that Pydantic/FastAPI models using locally defined (function-scope) types plus `from __future__ import annotations` can fail to resolve them.

---

## 20. Decorators vs Descriptors vs Metaclasses, and When Metaprogramming Is Worth It

### Which tool for which job

| Tool | Runs when | Acts on | Typical use |
|------|-----------|---------|-------------|
| **Function decorator** | A function is defined | One function/method | Logging, timing, caching, auth checks, retries, route registration |
| **Class decorator** | A class is defined | One class | Registering, `dataclass`, adding methods |
| **Descriptor** | Attribute read/write/delete | One attribute on many instances | Validation, lazy/cached values, computed fields, ORM columns |
| **`__init_subclass__`** | A subclass is defined | The subclass | Plugin registry, checking required attributes |
| **Metaclass** | A class is created or called | A whole class hierarchy | Change how classes are built (`ABCMeta`, `EnumMeta`), control instantiation |
| **`__getattr__`/proxy** | A missing attribute is read | One object | Delegation, lazy loading, remote objects |
| **Monkey patch** | Whenever you apply it | Anything | Tests, hot-fixes |

Decision order: **plain function / composition -> decorator -> descriptor -> `__init_subclass__` -> metaclass**. Go further down only when the previous one cannot express what you need.

### A decorator done right

```python
import functools, time

def retry(times=3, delay=0.1, exceptions=(Exception,)):
    def decorator(func):
        @functools.wraps(func)                  # keeps __name__, __doc__, __wrapped__, signature
        def wrapper(*args, **kwargs):
            for attempt in range(1, times + 1):
                try:
                    return func(*args, **kwargs)
                except exceptions:
                    if attempt == times:
                        raise
                    time.sleep(delay * attempt)
        return wrapper
    return decorator

@retry(times=3, exceptions=(ConnectionError,))
def fetch(): ...
```

`@retry(...)` is a decorator **factory** (three nested layers); `@retry` without parentheses would pass the function as `times`, a common bug.

### How real frameworks combine these

- **FastAPI**: decorators register routes; `inspect.signature` + annotations build parameters; Pydantic uses `__init_subclass__`/metaclass machinery plus descriptors for fields.
- **SQLAlchemy 2.0**: `DeclarativeBase.__init_subclass__` collects `mapped_column()` objects, which then act as instrumented descriptors on the class.
- **dataclasses**: a class decorator that uses `exec` to generate `__init__`, `__repr__`, `__eq__`.
- **pytest**: import hooks (assertion rewriting), introspection (fixtures by argument name), monkeypatching.

### When metaprogramming is worth it

Worth it when:

- You are writing a **framework or library** whose users benefit from a declarative API (`class User(Model): name = Field()`), and the alternative is repeating boilerplate everywhere.
- It enforces an invariant that cannot be forgotten (registration, validation).
- The magic is **localized, documented, and tested**, and behaves like normal Python at the edges (good `repr`, `help()`, type-checker support).

Not worth it when:

- A function, a dict, or a dataclass does the job.
- It is for cleverness in application code that teammates must maintain. "Explicit is better than implicit."
- It defeats static analysis: dynamic attributes created by `setattr` or `__getattr__` are invisible to type checkers and IDEs unless you provide `.pyi` stubs, `typing.Protocol`, or `TYPE_CHECKING` declarations.
- It is on a hot path: `__getattribute__`, dynamic dispatch and `inspect` calls are slow.

Rule of thumb: in a full-stack web project you will *use* these tools constantly (decorators, descriptors inside ORMs, introspection inside FastAPI) but will *write* your own metaclass almost never.

---

## Quick Cheat Sheet

| Topic | Remember |
|-------|----------|
| Pipeline | source -> AST -> bytecode (code object) -> eval loop; `.pyc` caches imported modules |
| `dis.dis(f)` | Show bytecode; opcode names differ across versions |
| Frames | One per call; `sys._getframe`, `inspect.currentframe`; lazily materialized in 3.11+ |
| Small ints | -5..256 cached; compare numbers/strings with `==`, never `is` |
| `sys.getsizeof` | Shallow size only; use `tracemalloc` for real totals |
| Allocation | pymalloc for objects <= 512 bytes; lists over-allocate |
| Refcounting | Frees at 0 immediately; `sys.getrefcount` is +1 for its argument |
| Cyclic GC | 3 generations, threshold `(700, 10, 10)`; `gc.collect()`, `gc.freeze()` before fork |
| GIL | One bytecode thread at a time; threads for I/O, processes for CPU; `x += 1` is not atomic |
| Free-threading | Experimental 3.13 (`python3.13t`), supported in 3.14; `sys._is_gil_enabled()` |
| Attribute lookup | data descriptor > instance `__dict__` > non-data descriptor/class attr > `__getattr__` |
| Descriptor | `__get__`/`__set__`/`__delete__`/`__set_name__` on a class attribute; store data on the instance |
| Methods | Functions are non-data descriptors producing bound methods |
| `__new__` | Creates the object (immutables, singletons); `__init__` configures it, returns None |
| `__getattr__` | Fallback only; `__getattribute__` for every access, delegate to `super()` |
| `__init_subclass__` | Hook for subclass definition; try before a metaclass |
| Metaclass | `class K(metaclass=Meta)`; `type(K)` is the metaclass; one per class, conflicts possible |
| `type(name, bases, ns)` | Build a class dynamically |
| `eval`/`exec` | Never on untrusted input; use `ast.literal_eval` for literals |
| Monkey patching | Patch where the name is looked up; use `mock.patch`/`monkeypatch` for auto-restore |
| `inspect` | `signature`, `getsource`, `getmembers`, `unwrap`, `getattr_static` |
| Imports | `sys.modules` cache, `sys.meta_path` finders, `importlib.import_module`, circular imports |
| weakref | `ref`, `WeakValueDictionary`, `WeakKeyDictionary`, `finalize`, `WeakMethod` |
| C interop | `ctypes` (set argtypes/restype), `cffi`, C API, Cython, PyO3/maturin |
| Annotations | Not enforced; 3.14 evaluates lazily (PEP 649/749, `annotationlib`) |
| Choose | function -> decorator -> descriptor -> `__init_subclass__` -> metaclass |

---

## Practice Questions

**1. What does `dis.dis` show, and why should you not depend on specific opcode names in your code?**

<details><summary>Answer</summary>

It disassembles a code object into CPython bytecode: the stack-machine instructions the interpreter loop executes, with source line numbers and byte offsets. Opcodes are an implementation detail of CPython that change between minor versions (for example `BINARY_ADD` on 3.9 became `BINARY_OP` on 3.11+, and `RESUME` was added). Use it for understanding and performance investigation, not as an API.
</details>

**2. Why does `a = int("257"); b = int("257"); a is b` print `False` while the same with 256 prints `True`, and what should you use instead of `is`?**

<details><summary>Answer</summary>

CPython caches small integers from -5 to 256 as shared singletons, so equal small ints are the same object. 257 is created as a new object each time. This is an implementation detail; compare values with `==` and reserve `is` for `None`, booleans and sentinel objects.
</details>

**3. Two objects reference each other and you `del` both names. Does reference counting free them? What does and what does `gc.collect()` return?**

<details><summary>Answer</summary>

No. Each still has a refcount of 1 from the other, so reference counting alone never reaches zero. The cyclic garbage collector (run automatically when generation thresholds are exceeded, or manually via `gc.collect()`) finds that the cycle is unreachable from outside and frees it. `gc.collect()` returns the number of unreachable objects it found (4 in the example: two instances and their `__dict__`s on 3.9).
</details>

**4. Does the GIL make `counter += 1` thread-safe? When do Python threads actually speed a program up?**

<details><summary>Answer</summary>

No. `counter += 1` compiles to several bytecodes (load, add, store), and a thread switch can happen between them, losing updates. Use a `Lock`, a `Queue`, or avoid shared mutable state. Threads speed up I/O-bound work (the GIL is released while waiting on sockets and files) and C-extension work that releases the GIL; pure-Python CPU-bound work needs processes (or a free-threaded 3.13+/3.14 build, or native code).
</details>

**5. State the lookup order of `obj.attr`, and explain why a `property` cannot be overridden by writing to the instance `__dict__`.**

<details><summary>Answer</summary>

Data descriptor found on the type (MRO) first; then the instance `__dict__`; then a non-data descriptor or plain class attribute; then `__getattr__`; else `AttributeError`. A `property` defines `__set__`, so it is a data descriptor and takes priority over the instance dict; an entry placed in `__dict__` is ignored for that name.
</details>

**6. Why must a descriptor store per-instance values on the instance rather than on itself?**

<details><summary>Answer</summary>

The descriptor object is a class attribute, so exactly one instance of it is shared by every instance of the owner class. Storing a value on `self` of the descriptor makes all objects share it. Store the value in the instance (for example `setattr(obj, "_" + name, value)` or `obj.__dict__[name]`), using `__set_name__` to learn the attribute name.
</details>

**7. When is `__new__` required instead of `__init__`? What happens to `__init__` if `__new__` returns an object of another class?**

<details><summary>Answer</summary>

When the value must be established at creation time, most commonly subclassing immutable built-ins (`int`, `float`, `str`, `tuple`), and for singletons, instance caches and factories that return existing objects. If `__new__` returns something that is not an instance of `cls`, `__init__` is not called.
</details>

**8. How would you implement a plugin registry without writing a metaclass?**

<details><summary>Answer</summary>

Define `__init_subclass__` on the base class and have it add `cls` to a registry dict (optionally using class keyword arguments such as `class Csv(Plugin, key="csv")`). Call `super().__init_subclass__(**kwargs)` inside. A class decorator or explicit registration function are other metaclass-free options.
</details>

**9. Why is `eval(user_input, {"__builtins__": {}})` not safe, and what should you use to parse user-supplied literals or expressions?**

<details><summary>Answer</summary>

Removing builtins is not a sandbox: attribute chains such as `().__class__.__bases__[0].__subclasses__()` reach arbitrary classes and then dangerous functionality. For literals use `ast.literal_eval`; for data use `json`/`tomllib`/`yaml.safe_load`; for arithmetic write a small AST-whitelisting evaluator or use a library designed for it; to run untrusted code at all, isolate it in a separate process or container.
</details>

**10. You patch `app.emailer.send_email` in a test, but `app.service` still sends the real email. Why, and how do you fix it?**

<details><summary>Answer</summary>

`app/service.py` did `from app.emailer import send_email`, which bound its own reference to the original function at import time. Replacing the attribute on `app.emailer` does not change that name in `app.service`. Patch the name where it is looked up: `patch("app.service.send_email")` (or import the module and call `emailer.send_email(...)`, then the patch on the module works).
</details>
