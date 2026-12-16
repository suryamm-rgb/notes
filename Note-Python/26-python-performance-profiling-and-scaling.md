# Python Performance, Profiling and Scaling

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Measure First](#1-measure-first)
2. [Timing Code with timeit and perf_counter](#2-timing-code-with-timeit-and-perf_counter)
3. [Profiling CPU with cProfile, py-spy and line_profiler](#3-profiling-cpu-with-cprofile-py-spy-and-line_profiler)
4. [Profiling Memory with tracemalloc and memory_profiler](#4-profiling-memory-with-tracemalloc-and-memory_profiler)
5. [Algorithmic Complexity and Data Structure Choices](#5-algorithmic-complexity-and-data-structure-choices)
6. [Caching and Memoization](#6-caching-and-memoization)
7. [Generators and Memory Efficiency](#7-generators-and-memory-efficiency)
8. [Avoiding Common Slowness in Python Code](#8-avoiding-common-slowness-in-python-code)
9. [NumPy and Vectorization](#9-numpy-and-vectorization)
10. [Beyond CPython: Cython, Numba, PyPy and mypyc](#10-beyond-cpython-cython-numba-pypy-and-mypyc)
11. [Concurrency for Speed: Async, Threads, Processes and Workers](#11-concurrency-for-speed-async-threads-processes-and-workers)
12. [Database Performance](#12-database-performance)
13. [Web Scaling: Workers, Load Balancing, CDN and Statelessness](#13-web-scaling-workers-load-balancing-cdn-and-statelessness)
14. [Observability: Logs, Metrics, Tracing and Error Tracking](#14-observability-logs-metrics-tracing-and-error-tracking)
15. [Load Testing with Locust](#15-load-testing-with-locust)
16. [Health Checks and Capacity Planning](#16-health-checks-and-capacity-planning)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

Verification note: examples using only the standard library, NumPy 2.x (via an installed wheel) and `prometheus_client` were run locally on Python 3.9.6; outputs quoted are real (timings vary by machine, so exact numbers are given only as rough ratios). Tools that need external services or newer interpreters (py-spy, Locust, OpenTelemetry, Sentry, gunicorn, PostgreSQL EXPLAIN, Numba, Cython, mypyc, the free-threaded build) are written from documented behaviour and are unverified locally.

## 1. Measure First

"Premature optimization is the root of all evil" (Knuth) is about guessing. The reliable method:

```
1. Define the goal  (p95 latency < 300 ms at 200 req/s; batch job < 10 min)
2. Measure the baseline under realistic data and load
3. Find the bottleneck with a profiler (not intuition)
4. Change ONE thing
5. Re-measure; keep the change only if it helped
6. Stop when the goal is met
```

Where time usually goes in a web app (rough order of how often it is the culprit):

| Layer | Typical culprits |
|---|---|
| Database | Missing indexes, N+1 queries, fetching too many rows/columns, no pooling |
| Network I/O | Sequential calls to external APIs, large payloads, no caching |
| Serialization | Huge JSON responses, slow ORM-to-JSON conversion |
| Python CPU | Algorithmic inefficiency, tight loops in pure Python |
| Infrastructure | Too few workers, cold starts, no CDN |

Most requests are I/O bound: speeding up Python bytecode rarely matters until the database and network are fixed. Always profile with **production-like data volumes**; a query that is instant with 100 rows may be disastrous with 10 million.

Speed has several meanings: **latency** (one request), **throughput** (requests per second), and **scalability** (how throughput grows with resources). They are tuned differently.

## 2. Timing Code with timeit and perf_counter

`timeit` runs a snippet many times with the GC disabled and uses the best clock, giving stable micro-benchmarks.

```python
import timeit

data = list(range(100_000))
s = set(data)

t_list = timeit.timeit("99999 in data", globals=globals(), number=200)
t_set = timeit.timeit("99999 in s", globals=globals(), number=200)
print(t_list / t_set > 100)      # True (verified: set membership is hundreds of times faster here)
```

Command line:

```bash
python -m timeit -s "d = list(range(1000))" "sorted(d)"
```

`timeit.repeat(..., repeat=5, number=N)` returns several runs; take the **minimum** (noise only adds time).

For timing sections of real code use `time.perf_counter()` (monotonic, high resolution), never `time.time()` (wall clock can jump):

```python
import time
from contextlib import contextmanager

@contextmanager
def timer(label):
    start = time.perf_counter()
    try:
        yield
    finally:
        print(f"{label}: {(time.perf_counter() - start) * 1000:.1f} ms")

with timer("sort"):
    sorted(str(i) for i in range(200_000))
```

Pitfalls: micro-benchmarks lie about real workloads (cache effects, I/O); the first call includes warm-up and imports; compare like with like (same inputs); do not benchmark with debug logging or a debugger attached. In tests, `pytest-benchmark` provides repeatable benchmarks with statistics and regression comparison.

## 3. Profiling CPU with cProfile, py-spy and line_profiler

### cProfile (deterministic, stdlib)

Records every function call. Verified locally:

```python
import cProfile, pstats, io

def work():
    return sorted(str(i) for i in range(50_000))

pr = cProfile.Profile()
pr.enable()
work()
pr.disable()

out = io.StringIO()
pstats.Stats(pr, stream=out).sort_stats("cumulative").print_stats(3)
print(out.getvalue())
```

Output header looks like (numbers vary):

```
         50004 function calls in 0.008 seconds

   Ordered by: cumulative time
   List reduced from 4 to 3 due to restriction <3>
```

Command line, which profiles a whole script and writes a file you can browse:

```bash
python -m cProfile -o out.prof myscript.py
python -m pstats out.prof            # interactive: sort cumtime / stats 20
pip install snakeviz && snakeviz out.prof     # flame/icicle visual in the browser
```

Columns: `ncalls` (calls), `tottime` (time inside the function excluding subcalls), `cumtime` (including subcalls), `percall`. Look at high `tottime` for hot spots and high `cumtime` to find which high-level call to examine. cProfile adds overhead (often 1.5 to 3 times slower) and distorts very small functions.

### py-spy (sampling, attach to a running process)

A sampling profiler written in Rust: it reads the interpreter's memory, so it has almost no overhead and **needs no code change or restart**, ideal for production (unverified locally):

```bash
pip install py-spy
py-spy top --pid 12345                          # live view like top
py-spy record -o profile.svg --pid 12345 -d 30  # 30-second flame graph
py-spy dump --pid 12345                         # print every thread's current stack (find hangs)
py-spy record -o profile.svg -- python script.py
```

In containers it needs the `SYS_PTRACE` capability. Flame graph reading: the x-axis width is time share, the stack grows upward; look for wide boxes.

Other options: `pyinstrument` (statistical, readable call tree, great for web requests; has ASGI/Django/Flask middleware), `scalene` (CPU, memory and GPU in one), `austin`.

### line_profiler (line by line)

After cProfile points at a function, see which line is slow:

```python
# pip install line_profiler
from line_profiler import profile      # decorator that is a no-op unless enabled

@profile
def process(rows):
    total = 0
    for r in rows:
        total += expensive(r)
    return total
```

```bash
LINE_PROFILE=1 python script.py        # prints per-line hits and time (line_profiler 4.x)
# older workflow: kernprof -l -v script.py with @profile
```

### Profiling in web apps

- Django: `django-silk` or Debug Toolbar (SQL panel shows query counts), `pyinstrument` middleware.
- FastAPI: `pyinstrument` middleware or `fastapi-profiler`; log request timing with a middleware.
- Production: use sampling (py-spy), APM (Sentry performance, Datadog, New Relic), and traces (OpenTelemetry), not cProfile.

## 4. Profiling Memory with tracemalloc and memory_profiler

Memory problems appear as growing RSS, OOM kills in containers, or slow garbage collection.

### tracemalloc (stdlib)

```python
import tracemalloc

tracemalloc.start()
data = [bytes(1000) for _ in range(1000)]        # about 1 MB
current, peak = tracemalloc.get_traced_memory()
print(current > 1_000_000, peak >= current)      # True True  (verified)

snapshot = tracemalloc.take_snapshot()
for stat in snapshot.statistics("lineno")[:3]:
    print(stat)                                   # file:line, size, count - the top allocators
```

Compare two snapshots to find leaks: `snap2.compare_to(snap1, "lineno")`. tracemalloc slows the program (use only for diagnosis).

### sys.getsizeof and object sizes

Verified locally: a list of one million ints is 8.4 MB for the list alone, while an equivalent generator is 112 bytes:

```python
import sys
print(sys.getsizeof([i for i in range(1_000_000)]))   # 8448728
print(sys.getsizeof((i for i in range(1_000_000))))   # 112
```

(`getsizeof` is shallow: it excludes the referenced objects; use `pympler.asizeof` for deep size.)

### memory_profiler, memray

```bash
pip install memory_profiler
python -m memory_profiler script.py       # per-line memory with @profile
pip install memray
memray run script.py && memray flamegraph memray-script.py.*.bin
```

`memray` (Bloomberg) is more accurate and also traces native allocations (NumPy, C extensions); it can attach to a live process. Use `mprof run` / `mprof plot` for memory over time.

### Common memory fixes

- Stream instead of loading: iterate files line by line, use generators, `yield_per()`/server-side cursors for DB results, chunked pandas reads (`chunksize=`).
- `__slots__` on classes with millions of instances (removes per-instance `__dict__`).
- Use compact types: `array.array`, NumPy arrays, `bytes`, tuples/dataclasses with `slots=True` instead of dicts.
- Avoid accidental references: caches without a bound, global lists, closures, logging records holding objects. Use `functools.lru_cache(maxsize=N)` or `cachetools.TTLCache`, and `weakref` for caches that should not keep objects alive.
- Worker processes leak slowly: recycle them (`gunicorn --max-requests 1000 --max-requests-jitter 100`, Celery `worker_max_tasks_per_child`).
- Python does not always return freed memory to the OS (fragmentation), so RSS may stay high after deallocation.

## 5. Algorithmic Complexity and Data Structure Choices

The biggest wins come from the right algorithm. **Big-O** describes growth as input size `n` grows.

| Complexity | Example | 1,000 items | 1,000,000 items |
|---|---|---|---|
| O(1) | dict/set lookup, list append, list index | 1 | 1 |
| O(log n) | `bisect` on a sorted list, B-tree index | 10 | 20 |
| O(n) | scan a list, `x in list`, `sum` | 1,000 | 1,000,000 |
| O(n log n) | `sorted`, `list.sort` | 10,000 | 20,000,000 |
| O(n^2) | nested loops over the same data | 1,000,000 | 10^12 (hopeless) |

Python built-in operation costs:

| Structure | Fast (O(1) average) | Slow (O(n)) |
|---|---|---|
| `list` | append, pop() from end, index, len | `insert(0, x)`, `pop(0)`, `x in list`, `remove`, slicing copies |
| `dict` | get, set, `in`, delete | iteration over everything |
| `set` | add, `in`, remove; union/intersection | |
| `collections.deque` | append/pop on both ends | indexing in the middle |
| `heapq` | push/pop min in O(log n) | search |
| `bisect` | binary search in O(log n) on sorted lists | insertion O(n) |

Verified locally: membership test on a 100,000-element list vs a set differed by more than 100 times (section 2).

### Typical rewrites

Nested-loop matching, O(n*m) becomes O(n+m) with a dict or set:

```python
# slow: for each order, scan every customer
for o in orders:
    for c in customers:
        if c["id"] == o["customer_id"]:
            o["name"] = c["name"]

# fast: index once
by_id = {c["id"]: c for c in customers}
for o in orders:
    o["name"] = by_id[o["customer_id"]]["name"]
```

Queue with `deque`:

```python
from collections import deque
q = deque()
q.append(1); q.popleft()          # O(1); list.pop(0) is O(n)
```

Top-k without sorting everything:

```python
import heapq
top10 = heapq.nlargest(10, items, key=lambda x: x.score)     # O(n log k)
```

Counting and grouping: `collections.Counter`, `defaultdict(list)`. Sorting: use `key=` (computed once per element), not `cmp`. Prefer `"".join(parts)` over repeated `s += x` in loops (CPython sometimes optimizes it, but other implementations and some cases are quadratic). Choose the right tool: sorted data plus `bisect`; deduplicate with `set` (loses order) or `dict.fromkeys(seq)` (keeps order).

## 6. Caching and Memoization

Caching trades memory for speed by remembering results. Layers from closest to farthest:

```
function memo (in-process)  ->  shared cache (Redis)  ->  HTTP/CDN cache  ->  DB query cache
```

### functools.lru_cache and cache

Verified locally:

```python
import functools

@functools.lru_cache(maxsize=None)        # or @functools.cache in 3.9+
def fib(n):
    return n if n < 2 else fib(n - 1) + fib(n - 2)

print(fib(80))             # 23416728348467685
print(fib.cache_info())    # CacheInfo(hits=78, misses=81, maxsize=None, currsize=81)
fib.cache_clear()
```

Without the cache, `fib(80)` would take longer than the age of the universe (exponential). Rules: arguments must be **hashable**; only for **pure** functions (same args, same result); `maxsize=None` is unbounded, so for user-driven keys choose a bound (`maxsize=1024`); on methods the cache holds `self` alive (memory leak) and is shared across instances, so prefer `functools.cached_property` for per-instance values.

### Time-based and shared caches

```python
# pip install cachetools  (in-process TTL cache)
from cachetools import TTLCache, cached
cache = TTLCache(maxsize=1000, ttl=60)

@cached(cache)
def exchange_rate(currency): ...
```

Redis cache-aside pattern (unverified locally):

```python
import json, redis

r = redis.Redis()

def get_product(pid: int, db) -> dict:
    key = f"product:{pid}"
    if (hit := r.get(key)) is not None:
        return json.loads(hit)
    product = db.fetch_product(pid)                 # expensive
    r.setex(key, 300, json.dumps(product))          # TTL 5 minutes
    return product

def update_product(pid, data, db):
    db.update(pid, data)
    r.delete(f"product:{pid}")                      # invalidate on write
```

Cache problems to plan for:

| Problem | Meaning | Mitigation |
|---|---|---|
| Stale data | Cache differs from truth | TTL, invalidate on write, versioned keys |
| Cache stampede | A hot key expires and 1,000 requests hit the DB at once | Lock/single-flight, jittered TTLs, refresh-ahead |
| Cache penetration | Requests for nonexistent keys bypass the cache | Cache negative results briefly |
| Unbounded growth | Memory fills | `maxsize`, eviction policy, Redis `maxmemory-policy` |
| Per-user data leaking | Shared cache keyed without user | Include user/tenant in the key; `Vary` in HTTP caching |

### HTTP caching

Let browsers and CDNs do the work: `Cache-Control: public, max-age=3600` for shared data, `ETag`/`Last-Modified` with `304 Not Modified` for validation, `private`/`no-store` for personal data, and fingerprinted static assets cached for a year. Django: `cache_page`, per-view and template-fragment caching, `CACHES` backed by Redis. FastAPI: `fastapi-cache2`, or manual headers.

## 7. Generators and Memory Efficiency

A generator produces items lazily, one at a time, so memory stays constant regardless of input size (verified sizes: 8.4 MB list vs 112-byte generator in section 4).

```python
def read_large_file(path):
    with open(path, encoding="utf-8") as f:
        for line in f:                  # file objects are lazy iterators
            yield line.rstrip("\n")

def errors(lines):
    return (l for l in lines if "ERROR" in l)       # generator expression

count = sum(1 for _ in errors(read_large_file("app.log")))   # never loads the whole file
```

Pipelines of generators process data in a stream; each stage pulls from the previous one. Related tools: `itertools` (`islice`, `chain`, `groupby`, `batched` in 3.12+), `yield from`, and async generators for streaming responses. Generators are single-use; if you need to iterate twice, make a list (or `itertools.tee` for small buffers).

Database counterpart: do not `fetchall()` a million rows. Stream:

```python
# SQLAlchemy 2.0 (unverified locally)
for row in session.execute(select(Order).execution_options(yield_per=1000)).scalars():
    process(row)

# Django
for order in Order.objects.iterator(chunk_size=2000):
    process(order)
```

Beware: a generator's lazy evaluation means errors surface late and resources (DB cursors, files) stay open until exhausted; wrap in `with` or `try/finally`.

## 8. Avoiding Common Slowness in Python Code

| Slow pattern | Better |
|---|---|
| `result = []; for x in xs: result.append(f(x))` | List comprehension `[f(x) for x in xs]` (a little faster, clearer) or `map` |
| `s += piece` in a loop | `"".join(pieces)` |
| `if x in some_list` repeated | Convert to `set` once |
| Repeated attribute/global lookups in a hot loop | Bind to a local: `append = out.append` |
| `len(lst) == 0` | `if not lst` |
| Building a list just to loop or sum | Generator expression |
| Re-compiling regexes in loops | `pattern = re.compile(...)` once (the `re` module caches a few, but be explicit) |
| Catching exceptions for normal flow in a hot path | Check conditions (but EAFP is fine when exceptions are rare) |
| `copy.deepcopy` on big objects | Restructure to avoid copying, or copy shallowly |
| Loading everything then filtering in Python | Filter and aggregate in SQL |
| Parsing the same JSON/config repeatedly | Parse once and reuse |
| `dict.keys()` membership, `list(d.keys())` copies | `k in d`, iterate `d` directly |
| Using pandas `iterrows`/`apply` per row | Vectorized column operations |
| Slow JSON | `orjson`/`msgspec` are several times faster than stdlib `json` for large payloads |
| Pydantic validation in hot loops | Validate at the boundary; for internal data use dataclasses or `model_construct` carefully |

Python-specific realities:

- The **GIL** (global interpreter lock) lets only one thread run Python bytecode at a time in standard CPython, so threads do not speed up CPU-bound pure Python code (they do help I/O waits). Python 3.13 added an experimental free-threaded build (PEP 703); 3.14 supports it officially but it remains optional, and library compatibility varies. Use processes or native extensions for CPU parallelism today.
- CPython 3.11+ is substantially faster than 3.8 to 3.10 thanks to the specializing adaptive interpreter; 3.12 and 3.13 continue to improve (and 3.13 offers an experimental JIT). Upgrading Python is a free speedup.
- Function calls and attribute access are relatively expensive; heavy numeric loops in pure Python are 50 to 100 times slower than the same code in compiled languages, which is why NumPy and friends exist.
- Do not micro-optimize before fixing algorithms, queries and I/O.

## 9. NumPy and Vectorization

NumPy stores numbers in compact typed C arrays and runs loops in compiled code. "Vectorizing" means expressing the operation on whole arrays instead of Python loops.

```bash
pip install numpy
```

Verified locally (NumPy and Python 3.9.6): the same computation on one million numbers, vectorized vs a Python generator over a list, was roughly **840 times faster** with NumPy on this machine (ratios vary by machine and operation, but two to three orders of magnitude is typical for arithmetic):

```python
import numpy as np, timeit

a = np.arange(1_000_000, dtype=np.float64)
l = list(range(1_000_000))

t_np = timeit.timeit(lambda: (a * 2 + 1).sum(), number=20)
t_py = timeit.timeit(lambda: sum(x * 2 + 1 for x in l), number=20)
print(t_py / t_np)          # about 840 on the author's machine
print((a * 2 + 1).sum())    # 1000000000000.0
```

Key ideas:

| Concept | Example |
|---|---|
| Elementwise ops | `a * 2 + 1`, `np.sqrt(a)`, `a > 5` (boolean mask) |
| Boolean indexing | `a[a > 5]`, `np.where(cond, x, y)` |
| Aggregations | `a.sum()`, `a.mean(axis=0)`, `np.percentile` |
| Broadcasting | `matrix - row_means[:, None]` without loops |
| Matrix math | `A @ B` (BLAS-accelerated) |
| Memory | `dtype` matters: `float32` halves memory vs `float64`; `a.nbytes` |
| Views vs copies | Slicing gives views (no copy); fancy indexing copies |

pandas builds on NumPy: avoid `df.iterrows()`/`apply(axis=1)`; use column arithmetic, `df.groupby(...).agg(...)`, `np.where`, `.str` methods; read big files with `usecols`, `dtype` and `chunksize`. Polars is a newer, multi-threaded dataframe library that is often faster still and has a lazy query optimizer.

Web relevance: vectorization matters for reporting, analytics and ML endpoints; run such work in background workers, not in request handlers.

## 10. Beyond CPython: Cython, Numba, PyPy and mypyc

When a pure-Python hot loop remains after fixing algorithms and I/O:

| Tool | Approach | Best for | Trade-offs |
|---|---|---|---|
| **Numba** | JIT-compiles numeric Python functions via LLVM (`@numba.njit`) | Numeric loops over NumPy arrays | Limited Python subset, compile warm-up, extra dependency |
| **Cython** | Compile Python-like code with optional C type annotations to a C extension | Tight loops, wrapping C libraries | Build step, new syntax, packaging wheels |
| **PyPy** | Alternative interpreter with a tracing JIT | Long-running pure Python code (often 2 to 10 times faster) | C-extension compatibility lags; not all libraries (NumPy partially) |
| **mypyc** | Compiles type-annotated Python (checked by mypy) to C extensions | Typed library code; mypy itself uses it | Needs strict annotations; modest (about 2 to 5 times) gains |
| **Rust/C extensions** (PyO3, maturin, cffi, ctypes) | Write the hot path natively | Parsers, crypto, data processing (pydantic-core, orjson, polars are examples) | Native toolchain |
| `multiprocessing` / `concurrent.futures.ProcessPoolExecutor` | Parallelize across cores | CPU-bound, independent chunks | Serialization overhead, memory duplication |

Numba example (unverified locally; Numba supported specific Python versions and lagged new releases, so check compatibility):

```python
import numpy as np
from numba import njit

@njit
def pairwise_sum(a):
    total = 0.0
    for i in range(a.shape[0]):
        total += a[i] * a[i]
    return total

pairwise_sum(np.arange(10_000_000, dtype=np.float64))   # first call compiles; later calls run at C speed
```

Cython sketch (`fast.pyx`, unverified locally):

```cython
def count_primes(int n):
    cdef int count = 0, i, j
    cdef bint is_prime
    for i in range(2, n):
        is_prime = True
        for j in range(2, int(i ** 0.5) + 1):
            if i % j == 0:
                is_prime = False
                break
        if is_prime:
            count += 1
    return count
```

Decision guide: algorithms > I/O fixes > caching > vectorization (NumPy) > multiprocessing > Numba/Cython/native extension. A web service's time is rarely in CPU-bound Python; most gains come from the first four.

## 11. Concurrency for Speed: Async, Threads, Processes and Workers

| Workload | Tool | Why |
|---|---|---|
| Many concurrent network waits (APIs, DB, websockets) | `asyncio` | One thread handles thousands of connections |
| Blocking libraries, moderate I/O | `ThreadPoolExecutor` | Threads release the GIL while waiting |
| CPU-bound pure Python | `ProcessPoolExecutor` / `multiprocessing` | Separate interpreters bypass the GIL |
| Slow work outside the request | Celery/RQ/Dramatiq workers (file 24) | Decouple and scale independently |

Concurrent I/O with asyncio, the classic speedup (verified logic; 3 one-second calls take about one second total, not three):

```python
import asyncio, time

async def fetch(i):
    await asyncio.sleep(1)            # stands in for an HTTP call
    return i

async def main():
    t = time.perf_counter()
    results = await asyncio.gather(*(fetch(i) for i in range(3)))
    print(results, round(time.perf_counter() - t, 1))     # [0, 1, 2] 1.0

asyncio.run(main())
```

Common async mistakes:

- Calling blocking code (`requests.get`, `time.sleep`, sync DB drivers, heavy CPU) inside `async def` freezes the event loop for all requests. Use async libraries (`httpx.AsyncClient`, `asyncpg`, async SQLAlchemy) or offload: `await asyncio.to_thread(fn, ...)`, `run_in_executor`.
- In FastAPI, a plain `def` endpoint runs in a threadpool (fine for blocking work), while `async def` runs on the loop (must not block).
- Unbounded `gather` over 10,000 tasks overwhelms downstreams; limit with `asyncio.Semaphore`.
- Share `httpx.AsyncClient`/`requests.Session` (connection pooling) instead of creating one per call.

CPU parallelism:

```python
from concurrent.futures import ProcessPoolExecutor

def crunch(chunk): return sum(x * x for x in chunk)

if __name__ == "__main__":
    chunks = [range(i, i + 1_000_000) for i in range(0, 8_000_000, 1_000_000)]
    with ProcessPoolExecutor() as pool:
        print(sum(pool.map(crunch, chunks)))
```

(The `__main__` guard is required on platforms that spawn processes, such as Windows and macOS.) Arguments and results are pickled, so avoid shipping huge objects.

## 12. Database Performance

Often the dominant factor. Techniques in rough priority:

### Indexes

An index lets the DB find rows without scanning the whole table (like a book index). Add indexes for columns used in `WHERE`, `JOIN`, and `ORDER BY`.

```sql
CREATE INDEX idx_orders_user_created ON orders (user_id, created_at DESC);   -- composite: column order matters
CREATE INDEX CONCURRENTLY idx_users_email ON users (email);                  -- PostgreSQL, no long lock
```

Read the plan with `EXPLAIN (ANALYZE, BUFFERS) SELECT ...`: `Seq Scan` on a big table with a selective filter signals a missing index; `Index Scan`/`Index Only Scan` is good. Indexes cost write speed and disk space, so do not index everything. A composite index on `(a, b)` serves queries on `a` or `a, b` but not `b` alone. Functions on columns (`WHERE lower(email) = ...`) bypass plain indexes: use expression indexes. Leading wildcards (`LIKE '%x'`) cannot use a B-tree; use trigram (`pg_trgm`) or full-text search.

SQLAlchemy and Django declare indexes in models:

```python
# SQLAlchemy 2.0
class Order(Base):
    __tablename__ = "orders"
    __table_args__ = (Index("idx_orders_user_created", "user_id", "created_at"),)

# Django
class Order(models.Model):
    class Meta:
        indexes = [models.Index(fields=["user", "-created_at"], name="idx_orders_user_created")]
```

### The N+1 query problem

Loading a list, then issuing one query per item to fetch a relation: 1 + N queries.

```python
# Django: N+1 (one query for orders, then one per order for the customer)
for order in Order.objects.all()[:100]:
    print(order.customer.name)

# Fix: JOIN with select_related (foreign key) or prefetch_related (many-to-many / reverse FK)
for order in Order.objects.select_related("customer")[:100]:
    print(order.customer.name)                 # 1 query
orders = Order.objects.prefetch_related("items")   # 2 queries total
```

```python
# SQLAlchemy 2.0: lazy loading triggers N+1; use eager loading options
from sqlalchemy.orm import selectinload, joinedload
stmt = select(Order).options(joinedload(Order.customer), selectinload(Order.items))
```

Detect with: Django Debug Toolbar or `django-silk`; `assertNumQueries` in tests; `connection.queries`; SQLAlchemy `echo=True` or event listeners; `nplusone` library; APM traces showing repeated identical queries. A test that asserts the query count for a list endpoint prevents regressions.

### Fetch less

- Select only needed columns: Django `.only()`/`.values()`, SQLAlchemy `select(Order.id, Order.total)`.
- Aggregate in the DB (`COUNT`, `SUM`, `GROUP BY`) instead of Python loops.
- Use `bulk_create`, `bulk_update`, `executemany`, and `INSERT ... ON CONFLICT` instead of looping single statements; batch into transactions.
- Avoid `SELECT COUNT(*)` on huge tables for every page (cache or estimate).

### Connection pooling

Opening a database connection is slow (TCP, TLS, auth, a backend process in PostgreSQL). A **pool** keeps connections open and reuses them.

```python
# SQLAlchemy engine pool (unverified locally)
engine = create_engine(
    "postgresql+psycopg://app:pw@db/app",
    pool_size=10,            # persistent connections per process
    max_overflow=5,          # extra temporary connections
    pool_timeout=30,         # wait for a connection before raising
    pool_recycle=1800,       # recycle before server/proxy idle timeouts
    pool_pre_ping=True,      # test a connection before use (handles dropped connections)
)
```

Capacity maths: total connections = (processes x pool_size) must stay below PostgreSQL's `max_connections` (default 100). 4 gunicorn workers x 20 pool = 80 per instance, so 3 instances would exceed it. Solutions: smaller pools, an external pooler (**PgBouncer** in transaction mode, or a managed pooler such as RDS Proxy/Supabase Pooler), and Django's `CONN_MAX_AGE`/persistent connections (Django 5.1+ also offers native pooling with psycopg 3 via `OPTIONS: {"pool": True}`). With PgBouncer transaction mode, avoid session-level features such as prepared statements (unless supported) and `SET` commands.

### Pagination with keysets

`OFFSET 1000000 LIMIT 20` makes the database walk and discard a million rows. **Keyset (seek) pagination** uses the last seen sort key and an index:

```sql
-- offset (slow at depth)
SELECT * FROM posts ORDER BY id DESC OFFSET 100000 LIMIT 20;

-- keyset: pass the last id from the previous page
SELECT * FROM posts WHERE id < :last_id ORDER BY id DESC LIMIT 20;
-- multi-column ordering: WHERE (created_at, id) < (:last_created, :last_id) ORDER BY created_at DESC, id DESC
```

```python
def next_page(session, last_id=None, size=20):
    stmt = select(Post).order_by(Post.id.desc()).limit(size)
    if last_id is not None:
        stmt = stmt.where(Post.id < last_id)
    return session.scalars(stmt).all()
```

Other database practices: keep transactions short, avoid long-running transactions that block vacuum and hold locks, use read replicas for heavy reads (mind replication lag), partition huge tables, tune `work_mem`/`shared_buffers` carefully, run `ANALYZE`/autovacuum, set statement timeouts (`SET statement_timeout`), use `pg_stat_statements` to find the most expensive queries in production, and consider caching or materialized views for expensive aggregates. (See files 17 and 18 for SQLAlchemy and Redis details.)

## 13. Web Scaling: Workers, Load Balancing, CDN and Statelessness

### Stateless application servers

To scale horizontally (add more instances), instances must be interchangeable: no user data in local memory or local disk.

| State | Where it should live |
|---|---|
| Sessions | Redis or signed cookies / JWT |
| Uploads | Object storage (S3) |
| Caches | Redis/memcached (not per-process dicts) |
| Scheduled job state | DB or a single scheduler |
| WebSocket fan-out | Redis pub/sub |
| Config | Environment variables |

### Application server processes

Python web apps run behind a production server (never the dev server).

| Stack | Server |
|---|---|
| WSGI (Django, Flask) | `gunicorn` (sync, gthread, gevent workers) or `uwsgi`, `waitress` |
| ASGI (FastAPI, Starlette, async Django) | `uvicorn` (alone, or as gunicorn workers: `-k uvicorn_worker.UvicornWorker` with the `uvicorn-worker` package; older `uvicorn.workers.UvicornWorker` is deprecated), `hypercorn`, `granian`, `daphne` |

Sizing rules of thumb (starting points, then measure):

```bash
# CPU-bound-ish sync app: workers ~ (2 x cores) + 1
gunicorn app.wsgi:application --workers 5 --bind 0.0.0.0:8000 --timeout 30 \
         --max-requests 1000 --max-requests-jitter 100 --access-logfile -

# sync I/O-bound app: threads help
gunicorn app.wsgi:application --workers 4 --threads 8 --worker-class gthread

# async ASGI app: about 1 worker per core, because each handles many concurrent requests
gunicorn app.main:app -k uvicorn_worker.UvicornWorker --workers 4
# or:  uvicorn app.main:app --workers 4 --proxy-headers
```

Memory per worker multiplies (each worker loads the app), so ensure `workers x RSS` fits in RAM; `--preload` shares memory via copy-on-write but requires care with connections opened at import time. In containers, prefer **one process per container** (or a few workers) and scale containers with the orchestrator. Note that Python worker counts are separate from, and must align with, DB pool sizes (section 12).

### Load balancing

```
Clients -> CDN -> Load balancer (nginx, HAProxy, AWS ALB, Cloud LB) -> app instance 1..N -> DB / Redis
```

- Algorithms: round robin, least connections, IP hash (sticky), weighted.
- Health checks remove bad instances automatically (section 16).
- Terminate TLS at the balancer; pass `X-Forwarded-*` headers.
- WebSockets and SSE need long timeouts and often sticky sessions or a shared pub/sub.
- Graceful shutdown: on `SIGTERM` finish in-flight requests (gunicorn `--graceful-timeout`) and take the instance out of rotation first, for zero-downtime deploys.

### CDN

A CDN (Cloudflare, CloudFront, Fastly) caches content near users. Put static assets and cacheable API responses behind it; offload TLS and DDoS protection. Control behaviour via `Cache-Control`, `s-maxage` (CDN-specific TTL), `stale-while-revalidate`, and purge on deploy. Never cache personalized responses without proper `Vary`/cache keys.

### Scaling paths in order of effort

1. Fix queries, add indexes, cache (cheap, huge impact).
2. Vertical scaling: bigger machine, more workers.
3. Horizontal scaling: more stateless instances behind a load balancer; autoscale on CPU or request latency/queue depth.
4. Offload to queues and workers (file 24) for slow tasks; return `202`.
5. Read replicas and caching layers; CDN for static and public data.
6. Partition/shard the database, split services only when truly needed (a modular monolith scales surprisingly far).

Rate limit and apply timeouts and circuit breakers to dependencies so one slow service does not take down everything (cascading failure): set `timeout=` on every outbound HTTP call, use retries with backoff and jitter only for idempotent requests, and bulkhead pools per dependency.

## 14. Observability: Logs, Metrics, Tracing and Error Tracking

Three pillars (plus errors): **logs** (events), **metrics** (numbers over time), **traces** (the path of one request across services).

### Structured logging

Emit JSON logs with a request id so they can be searched and correlated (`structlog`, `python-json-logger`, or `logging` with a JSON formatter). Do not log secrets or PII. Log levels: DEBUG off in production. (See file 08 for the logging module.)

### Metrics with Prometheus

Prometheus scrapes a `/metrics` endpoint; Grafana plots it. The four golden signals: **latency, traffic, errors, saturation**; the RED method for services: **R**ate, **E**rrors, **D**uration.

Verified locally with `prometheus_client`:

```python
from prometheus_client import Counter, Histogram, generate_latest, CollectorRegistry

reg = CollectorRegistry()
REQUESTS = Counter("http_requests_total", "Total requests", ["method", "path", "status"], registry=reg)
LATENCY = Histogram("http_request_duration_seconds", "Request latency", ["path"],
                    buckets=(0.05, 0.1, 0.25, 0.5, 1, 2.5), registry=reg)

REQUESTS.labels("GET", "/items", "200").inc()
LATENCY.labels("/items").observe(0.12)
print(generate_latest(reg).decode())
```

The text exposition format printed looks like:

```
# HELP http_requests_total Total requests
# TYPE http_requests_total counter
http_requests_total{method="GET",path="/items",status="200"} 1.0
# HELP http_requests_created Total requests
# TYPE http_requests_created gauge
http_requests_created{method="GET",path="/items",status="200"} 1.797352491697292e+09
# HELP http_request_duration_seconds Request latency
# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{le="0.05",path="/items"} 0.0
http_request_duration_seconds_bucket{le="0.1",path="/items"} 0.0
http_request_duration_seconds_bucket{le="0.25",path="/items"} 1.0
...
```

Metric types: **Counter** (only goes up: requests, errors), **Gauge** (up and down: queue length, in-flight requests), **Histogram** (distribution in buckets: latency, use for percentiles with `histogram_quantile`), **Summary**. Keep **label cardinality** low: use the route template (`/items/{id}`), never the raw URL, user id or email, or you will exhaust Prometheus memory.

FastAPI exposure (unverified locally):

```python
from prometheus_client import make_asgi_app
app.mount("/metrics", make_asgi_app())
# or: pip install prometheus-fastapi-instrumentator; Instrumentator().instrument(app).expose(app)
```

Multi-process servers (gunicorn workers) need `PROMETHEUS_MULTIPROC_DIR` and multiprocess mode so metrics from all workers aggregate. Django: `django-prometheus`. Useful PromQL: `histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))`.

Alerts on symptoms (error rate, p95 latency, saturation, queue age), not on every cause; define SLOs (for example 99.9% of requests under 500 ms) and an error budget.

### Tracing with OpenTelemetry

OpenTelemetry (OTel) is the vendor-neutral standard for traces, metrics and logs; spans show where time goes inside a request (HTTP handler, DB query, Redis call, outbound API call), across services via propagated `traceparent` headers (unverified locally):

```bash
pip install opentelemetry-distro opentelemetry-exporter-otlp
opentelemetry-bootstrap -a install                 # installs instrumentations for detected libraries
OTEL_SERVICE_NAME=api OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317 \
  opentelemetry-instrument uvicorn app.main:app
```

Manual spans:

```python
from opentelemetry import trace
tracer = trace.get_tracer(__name__)

def checkout(order_id):
    with tracer.start_as_current_span("checkout") as span:
        span.set_attribute("order.id", order_id)
        charge_card(order_id)
```

Export via the OTLP protocol to a collector, then to Jaeger, Tempo, Honeycomb, Datadog, etc. Sampling (for example 5 to 10% of traces, or tail sampling keeping slow and error traces) controls cost. Auto-instrumentation exists for FastAPI, Django, Flask, SQLAlchemy, psycopg, Redis, requests/httpx and Celery.

### Error tracking with Sentry

Sentry captures unhandled exceptions with stack traces, local variables, request data, release and user context, groups duplicates and alerts (unverified locally):

```python
import sentry_sdk

sentry_sdk.init(
    dsn=os.environ["SENTRY_DSN"],
    environment=os.getenv("ENV", "production"),
    release=os.getenv("GIT_SHA"),
    traces_sample_rate=0.1,          # performance tracing sample rate
    send_default_pii=False,          # do not send personal data by default
)
```

The SDK auto-detects FastAPI/Starlette, Django, Flask, Celery and SQLAlchemy integrations. Tag errors with release (so regressions map to deploys), scrub sensitive fields (`before_send`), and use `sentry_sdk.capture_exception(e)` for handled errors you still want to see.

## 15. Load Testing with Locust

Load testing answers: how many users can the system handle, where does it break, and does a change make it slower. Do it against a **staging environment with production-like data**, never against production without agreement.

```bash
pip install locust
```

```python
# locustfile.py (unverified locally)
from locust import HttpUser, task, between

class ShopUser(HttpUser):
    wait_time = between(1, 3)            # think time between tasks

    def on_start(self):
        r = self.client.post("/api/auth/login", json={"email": "load@example.com", "password": "test-only-pass"})
        self.token = r.json()["access_token"]

    @task(5)                              # weight: 5x more frequent than the next task
    def list_products(self):
        self.client.get("/api/products?page=1", headers={"Authorization": f"Bearer {self.token}"},
                        name="/api/products")        # group URLs in stats

    @task(1)
    def create_order(self):
        with self.client.post("/api/orders", json={"product_id": 1, "qty": 1},
                              headers={"Authorization": f"Bearer {self.token}"},
                              catch_response=True) as resp:
            if resp.status_code != 201:
                resp.failure(f"unexpected {resp.status_code}")
```

```bash
locust -f locustfile.py --host https://staging.example.com           # web UI on :8089
locust -f locustfile.py --headless -u 200 -r 20 -t 5m --host https://staging.example.com --csv results
```

`-u` users, `-r` spawn rate per second, `-t` duration. Read: requests per second, **percentile latencies (p50, p95, p99)**, failure rate. Averages hide tail latency, so watch p95/p99. Alternatives: `k6` (JavaScript scripts, very efficient), `wrk`/`hey`/`ab` (simple HTTP benchmarks), `vegeta`.

Test types: smoke (tiny, check the script), load (expected traffic), stress (beyond capacity to find the breaking point), spike (sudden surge), soak (hours, to find leaks). While testing, watch DB CPU/connections, worker saturation, queue depth and memory. Avoid the load generator itself being the bottleneck (run it on a separate machine, or distributed with `--master/--worker`). Use realistic data and a realistic mix, and warm caches deliberately.

## 16. Health Checks and Capacity Planning

Orchestrators and load balancers need to know whether an instance is alive and ready.

| Probe | Question | Checks |
|---|---|---|
| **Liveness** | Is the process stuck and in need of a restart? | Cheap: returns 200 if the event loop responds. Do not check the DB (a DB outage should not restart all apps) |
| **Readiness** | Can it serve traffic now? | Dependencies it needs (DB connection, cache), migrations done, warm-up complete |
| **Startup** | Has a slow start finished? | Used for long boots |

```python
# FastAPI (unverified locally)
from fastapi import FastAPI, Response, status
from sqlalchemy import text

app = FastAPI()

@app.get("/healthz")                  # liveness
def healthz():
    return {"status": "ok"}

@app.get("/readyz")                   # readiness
def readyz(response: Response, db=Depends(get_db)):
    try:
        db.execute(text("SELECT 1"))
        redis_client.ping()
    except Exception:
        response.status_code = status.HTTP_503_SERVICE_UNAVAILABLE
        return {"status": "unavailable"}
    return {"status": "ready"}
```

Kubernetes and Docker wiring:

```yaml
livenessProbe:  { httpGet: { path: /healthz, port: 8000 }, periodSeconds: 10, failureThreshold: 3 }
readinessProbe: { httpGet: { path: /readyz,  port: 8000 }, periodSeconds: 5 }
```

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s CMD python -c "import urllib.request,sys; sys.exit(0 if urllib.request.urlopen('http://localhost:8000/healthz').status == 200 else 1)"
```

Keep health endpoints fast, unauthenticated (but not leaking internals), and excluded from request logs/metrics noise.

### Capacity planning

- Little's law: concurrent requests in flight = throughput x average latency. 200 req/s at 0.25 s average latency means about 50 concurrent requests, so you need at least 50 concurrent slots (sync worker processes/threads, or a lot fewer async workers).
- Measure per-instance throughput in a load test at acceptable p95, then size instances = peak load / (per-instance capacity x safety factor of about 0.6 to 0.7), plus redundancy (N+1 across availability zones).
- Autoscale on a leading indicator (CPU, request concurrency, queue depth) with cooldowns; scale database separately (it is the hard part).
- Set resource limits and timeouts everywhere; track saturation of CPU, memory, DB connections, file descriptors and queue backlog.

## Quick Cheat Sheet

| Goal | Tool or technique |
|---|---|
| Micro-benchmark | `timeit` (take the min), `pytest-benchmark`; use `time.perf_counter()` for sections |
| Find hot functions | `python -m cProfile -o out.prof app.py`, `pstats`, `snakeviz` |
| Profile production | `py-spy top/record/dump --pid`, `pyinstrument`, APM |
| Line-level | `line_profiler` (`@profile`, `LINE_PROFILE=1`) |
| Memory | `tracemalloc` snapshots, `memray`, `memory_profiler`, `sys.getsizeof` (shallow) |
| Complexity | Use sets/dicts for lookups; `deque` for queues; `heapq`/`bisect`; avoid O(n^2) loops |
| Cache | `functools.lru_cache`/`cache`, `cachetools.TTLCache`, Redis cache-aside, HTTP `Cache-Control`/ETag |
| Memory-light | Generators, streaming, `yield_per`, `.iterator()`, `__slots__` |
| Numeric speed | NumPy vectorization; pandas without `iterrows`; Numba/Cython/PyPy/mypyc/Rust for the rest |
| Concurrency | asyncio (I/O), threads (blocking I/O), processes (CPU), task queue (slow jobs) |
| DB | Index WHERE/JOIN/ORDER columns; `EXPLAIN ANALYZE`; fix N+1 (`select_related`, `selectinload`); pool sizing; keyset pagination; PgBouncer |
| Servers | gunicorn workers (about 2 x cores + 1 sync) or uvicorn workers (about 1 per core); `--max-requests` recycling |
| Scaling | Stateless apps, Redis/S3 for shared state, load balancer + health checks, CDN, queues, replicas |
| Metrics | Prometheus Counter/Gauge/Histogram; low-cardinality labels; RED/golden signals; p95/p99 |
| Tracing | OpenTelemetry auto-instrumentation + OTLP collector |
| Errors | Sentry with release tags and PII scrubbing |
| Load test | Locust (`-u -r -t`), k6; watch p95/p99 and error rate on staging |
| Health | `/healthz` (liveness, no deps) and `/readyz` (readiness, checks deps) |

## Practice Questions

**1. What are the steps of a sound optimization workflow and why is it dangerous to optimize by intuition?**

<details>
<summary>Answer</summary>

Define a measurable goal, measure a realistic baseline, profile to find the real bottleneck, change one thing, re-measure, and stop when the goal is met. Intuition often targets Python micro-details while the real time is spent in database queries or network calls, so effort is wasted and code becomes more complex without measurable gain.

</details>

**2. When would you use cProfile versus py-spy, and what does `tottime` versus `cumtime` mean?**

<details>
<summary>Answer</summary>

cProfile is a deterministic in-process profiler good for scripts and tests (with overhead). py-spy is a sampling profiler that attaches to a running process with almost no overhead and no code changes, so it suits production and hung processes (`py-spy dump`). `tottime` is time spent inside the function itself excluding callees; `cumtime` includes time in everything it calls.

</details>

**3. Explain `functools.lru_cache`: what must be true of the function and its arguments, and what memory risk exists on methods?**

<details>
<summary>Answer</summary>

The function should be pure (output depends only on arguments) and arguments must be hashable. The cache keeps references to arguments and results; with `maxsize=None` it grows without bound. On instance methods `self` becomes part of the key, keeping instances alive and sharing the cache across instances; use `cached_property` or an explicit cache for that case. In our run `fib(80)` returned instantly with `hits=78, misses=81`.

</details>

**4. What is the N+1 problem, how do you detect it, and how do you fix it in Django and SQLAlchemy?**

<details>
<summary>Answer</summary>

Fetching a list with one query and then triggering one query per item for a related object. Detect through query counts (Django Debug Toolbar, `assertNumQueries`, SQL echo, APM traces showing repeated queries). Fix with eager loading: Django `select_related` (joins for FKs) and `prefetch_related` (separate batched query); SQLAlchemy `joinedload` or `selectinload`.

</details>

**5. Why does keyset pagination outperform OFFSET pagination on large tables, and what do you need for it to work correctly?**

<details>
<summary>Answer</summary>

OFFSET makes the database read and discard all skipped rows, so cost grows with page depth; keyset uses `WHERE id < :last_id ORDER BY id DESC LIMIT n`, which seeks directly via an index, with constant cost. It requires a deterministic, indexed sort order with a unique tiebreaker (for example `(created_at, id)`) and cannot jump to arbitrary page numbers.

</details>

**6. You run 6 gunicorn workers each with a SQLAlchemy `pool_size=20, max_overflow=10` across 3 instances against PostgreSQL with `max_connections=100`. Is this safe?**

<details>
<summary>Answer</summary>

No. The potential is 6 x 30 x 3 = 540 connections, well over 100, which causes connection errors under load. Reduce pool sizes, reduce workers, or put PgBouncer (transaction pooling) or a managed pooler in front, and size so that total potential connections stay below the server limit with headroom for admin and migrations.

</details>

**7. Why does calling `requests.get(...)` inside an `async def` FastAPI endpoint hurt performance, and what are two fixes?**

<details>
<summary>Answer</summary>

It is a blocking call that stops the event loop, so all other requests on that worker wait. Fix by using an async client (`httpx.AsyncClient`) or by offloading the blocking call (`await asyncio.to_thread(...)`) or by declaring the endpoint as plain `def` so FastAPI runs it in a threadpool.

</details>

**8. What are Prometheus metric types and why is label cardinality important? Give a bad label example.**

<details>
<summary>Answer</summary>

Counter (monotonically increasing), Gauge (arbitrary value), Histogram (bucketed distribution for latency percentiles) and Summary. Each distinct label combination creates a separate time series, so high-cardinality labels such as raw URL paths with ids, user ids or emails blow up memory and cost. Use the route template (`/items/{id}`) and small enumerations like method and status class.

</details>

**9. Distinguish liveness and readiness probes and say why a liveness probe should not check the database.**

<details>
<summary>Answer</summary>

Liveness tells the orchestrator whether the process is wedged and should be restarted; readiness tells the load balancer whether the instance can currently serve traffic (dependencies reachable, warm). If liveness checked the DB, a database outage would make every app instance fail liveness and restart in a loop, worsening the outage; a failing readiness check merely removes instances from rotation.

</details>

**10. Using Little's law, how many concurrent requests are in flight at 200 req/s with 250 ms average latency, and what does that imply for worker sizing?**

<details>
<summary>Answer</summary>

200 x 0.25 = 50 concurrent requests on average. Sync workers handle one request each (per process or thread), so you need at least ~50 worker slots across instances plus headroom for bursts and p99 latency; async workers can hold many in-flight requests per process, so far fewer processes are needed provided nothing blocks the loop. Confirm with a load test and keep utilization below roughly 60 to 70%.

</details>
