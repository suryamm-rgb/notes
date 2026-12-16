# Python Concurrency: Threads, Processes and asyncio

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Concurrency vs Parallelism, CPU-bound vs IO-bound](#1-concurrency-vs-parallelism-cpu-bound-vs-io-bound)
2. [The GIL and the Free-Threaded Build](#2-the-gil-and-the-free-threaded-build)
3. [Threading Basics](#3-threading-basics)
4. [Synchronization: Lock, RLock, Event, Semaphore, Condition](#4-synchronization-lock-rlock-event-semaphore-condition)
5. [queue.Queue and the Producer-Consumer Pattern](#5-queuequeue-and-the-producer-consumer-pattern)
6. [concurrent.futures and ThreadPoolExecutor](#6-concurrentfutures-and-threadpoolexecutor)
7. [multiprocessing: Process and Pool](#7-multiprocessing-process-and-pool)
8. [Sharing Data Between Processes](#8-sharing-data-between-processes)
9. [asyncio: The Event Loop and Coroutines](#9-asyncio-the-event-loop-and-coroutines)
10. [Tasks, gather and TaskGroup](#10-tasks-gather-and-taskgroup)
11. [Timeouts and Cancellation](#11-timeouts-and-cancellation)
12. [Queues, Semaphores and Locks in asyncio](#12-queues-semaphores-and-locks-in-asyncio)
13. [Async Iterators, Async Generators and Streaming](#13-async-iterators-async-generators-and-streaming)
14. [Blocking Calls in Async Code](#14-blocking-calls-in-async-code)
15. [Choosing: Async vs Threads vs Processes](#15-choosing-async-vs-threads-vs-processes)
16. [Race Conditions and Deadlocks](#16-race-conditions-and-deadlocks)
17. [Async in Web Frameworks](#17-async-in-web-frameworks)
18. [Debugging Concurrent and Async Code](#18-debugging-concurrent-and-async-code)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. Concurrency vs Parallelism, CPU-bound vs IO-bound

- **Concurrency**: dealing with several tasks at once by interleaving them (a single cook switching between pots).
- **Parallelism**: actually executing several tasks at the same instant on multiple CPU cores (several cooks).

Python gives you three models:

| Model | Unit | Runs in parallel on cores? | Switching |
|---|---|---|---|
| `threading` | OS thread, same process, shared memory | Not for pure-Python code (GIL), yes in free-threaded builds and in C code that releases the GIL | OS decides (preemptive) |
| `multiprocessing` | separate process, own memory | Yes | OS decides |
| `asyncio` | coroutine in one thread | No (one thread) | You decide, at each `await` (cooperative) |

Pick based on **what the work waits on**:

- **IO-bound**: the program spends time waiting for the network, disk, database or another service. The CPU is idle meanwhile. Examples: HTTP calls, DB queries, reading files, sending email. Threads or asyncio help enormously, because waiting overlaps.
- **CPU-bound**: the program spends time computing: image processing, parsing huge data, hashing, ML inference, compression. More threads do not help (GIL); use processes, native extensions (NumPy), or a task queue with worker processes.

Quick test: if making the machine faster (CPU) would speed it up, it is CPU-bound; if making the network faster would, it is IO-bound. Most web request handlers are IO-bound.

A timing illustration measured locally (Python 3.9): five calls that each sleep 0.2 s take about 1.0 s sequentially but about 0.2 s total with a `ThreadPoolExecutor(5)`, or with `asyncio.gather` of five `asyncio.sleep(0.2)` coroutines.

---

## 2. The GIL and the Free-Threaded Build

CPython (the standard interpreter) has a **Global Interpreter Lock**: a mutex ensuring only **one thread executes Python bytecode at a time** in a process. It simplifies memory management (reference counting is not thread-safe without it) and makes single-threaded code fast.

Consequences:

- Two threads running pure-Python CPU work take about as long as running them one after another (often slightly worse because of switching).
- The GIL is **released** while a thread waits for I/O (sockets, files, `time.sleep`) and inside many C extensions (NumPy numeric kernels, `hashlib` on large data, `zlib`, database drivers). So threads do speed up IO-bound work and some native work.
- The GIL does not make your code thread-safe: operations like `counter += 1` are several bytecodes, and a thread switch can occur between them (section 16).

### Status of the GIL by version

| Version | Status |
|---|---|
| 3.12 | Per-interpreter GIL (PEP 684) for sub-interpreters (C API); Python-level `interpreters` module not yet public |
| 3.13 | **Experimental free-threaded build** (PEP 703): a separate build configured with `--disable-gil`, executable usually named `python3.13t`. The GIL can be re-enabled at runtime with `PYTHON_GIL=1`. Experimental JIT also added |
| 3.14 | Free-threaded build is officially supported (PEP 779) though not the default; sub-interpreters are available in the standard library (`concurrent.interpreters`, PEP 734) |

Claims about 3.13+ in this section are unverified locally (this machine runs 3.9).

Check at runtime (3.13+):

```python
import sys
sys._is_gil_enabled()      # False in a free-threaded build with the GIL off
```

Free-threaded caveats: many third-party C extensions must be rebuilt/updated to declare support, single-thread performance is somewhat lower than the default build, and your own code must now be genuinely thread-safe (data races become real). The default for production web apps remains the regular GIL build today, scaling with multiple worker **processes** (Gunicorn/Uvicorn workers).

### Other interpreters

PyPy has a GIL too; Jython and IronPython do not. For CPU work you can also use Cython, Numba, or write the hot loop in Rust (PyO3) or C.

---

## 3. Threading Basics

```python
import threading, time

def download(name: str, seconds: float) -> None:
    print(f"{name}: start")
    time.sleep(seconds)                  # stands in for network wait; releases the GIL
    print(f"{name}: done")

t1 = threading.Thread(target=download, args=("a", 1.0))
t2 = threading.Thread(target=download, args=("b", 1.0), name="worker-b")
t1.start(); t2.start()                   # begin running concurrently
t1.join(); t2.join()                     # wait for them to finish
```

Both finish in about 1 second instead of 2.

Key API:

| Item | Meaning |
|---|---|
| `Thread(target=, args=, kwargs=, name=, daemon=)` | create a thread |
| `.start()` | begin execution (call once) |
| `.join(timeout=None)` | wait for completion |
| `.is_alive()` | still running? |
| `daemon=True` | killed abruptly at interpreter exit; does not block shutdown (do not use for work that needs cleanup) |
| `threading.current_thread()`, `threading.get_ident()` | identify the running thread |
| `threading.local()` | thread-local storage (each thread sees its own attributes) |
| `threading.Timer(5, fn)` | run `fn` once after a delay |

Important behaviors:

- An **uncaught exception in a thread** prints a traceback via `threading.excepthook` and ends that thread only; the main thread keeps going and never learns about it. Collect results and errors with futures (section 6) or a queue.
- Threads cannot be killed from outside. Use a flag/`Event` for cooperative cancellation.
- There is no result return from `target`; store it in a shared structure or use `ThreadPoolExecutor`.
- Creating thousands of threads is expensive (stack memory, switching). Use pools.
- Signals are only delivered to the main thread.

Subclass style (less common):

```python
class Worker(threading.Thread):
    def __init__(self, url):
        super().__init__()
        self.url = url
        self.result = None
    def run(self):
        self.result = fetch(self.url)
```

---

## 4. Synchronization: Lock, RLock, Event, Semaphore, Condition

Threads share memory, so concurrent modification of shared data needs coordination.

### Lock

```python
import threading

counter = 0
lock = threading.Lock()

def inc(n):
    global counter
    for _ in range(n):
        with lock:                 # acquire, run, release (even on exception)
            counter += 1

threads = [threading.Thread(target=inc, args=(200_000,)) for _ in range(4)]
for t in threads: t.start()
for t in threads: t.join()
print(counter)                     # 800000 (verified)
```

Without the lock `counter += 1` is a read-modify-write that threads can interleave, so the total may come out lower than 800000 (results vary by Python version and timing; Python 3.10+ switches threads less often at that spot so it may not reproduce, which makes the bug more dangerous, not less). Always use `with lock:` rather than manual `acquire()`/`release()`.

### Other primitives

| Primitive | Purpose |
|---|---|
| `RLock` | re-entrant lock: the same thread may acquire it several times (recursive code, methods calling each other) |
| `Event` | a flag threads can wait on: `event.wait()`, `event.set()`, `event.clear()`. Good for stop signals and "ready" notifications |
| `Semaphore(n)` / `BoundedSemaphore(n)` | allow at most `n` threads in a section (limit concurrent connections) |
| `Condition` | wait until a condition about shared state holds (`wait()`, `notify()`, `notify_all()`), the building block of queues |
| `Barrier(n)` | `n` threads wait for each other at a point |

```python
stop = threading.Event()

def worker():
    while not stop.is_set():
        do_work()
        stop.wait(timeout=1.0)     # sleeps but wakes immediately if stop is set

t = threading.Thread(target=worker); t.start()
...
stop.set(); t.join()               # cooperative shutdown
```

```python
db_slots = threading.BoundedSemaphore(5)

def query(sql):
    with db_slots:                 # at most 5 threads in here
        return run_query(sql)
```

### Thread safety of built-ins

In CPython individual operations such as `list.append`, `dict[key] = value`, `queue.Queue.put` are effectively atomic thanks to the GIL, but compound operations (`if key not in d: d[key] = ...`, `x += 1`, check-then-act) are not. The free-threaded build keeps container operations safe using internal locks, but compound logic still needs your own locks. Prefer message passing (`queue.Queue`) to sharing mutable state.

---

## 5. queue.Queue and the Producer-Consumer Pattern

`queue.Queue` is a thread-safe FIFO with blocking `get`/`put`. It is the safest way to share work between threads.

```python
import queue, threading

tasks: "queue.Queue[int | None]" = queue.Queue(maxsize=100)   # maxsize gives backpressure
results: list[int] = []
results_lock = threading.Lock()

def producer():
    for i in range(10):
        tasks.put(i)               # blocks if the queue is full
    for _ in range(3):
        tasks.put(None)            # one sentinel per consumer

def consumer():
    while True:
        item = tasks.get()
        if item is None:
            tasks.task_done()
            break
        with results_lock:
            results.append(item * item)
        tasks.task_done()

threads = [threading.Thread(target=consumer) for _ in range(3)]
threads.append(threading.Thread(target=producer))
for t in threads: t.start()
for t in threads: t.join()
print(sorted(results))             # [0, 1, 4, 9, ... 81]
```

Methods: `put(item, block=True, timeout=None)`, `get(...)`, `put_nowait`, `get_nowait` (raise `queue.Full` / `queue.Empty`), `task_done()`, `join()` (wait until every item is processed), `qsize()` (approximate). Variants: `LifoQueue`, `PriorityQueue`, `SimpleQueue` (no size limit, no `task_done`). `multiprocessing.Queue` is the cross-process equivalent and `asyncio.Queue` the async one (section 12).

Design points: bound the queue to avoid unbounded memory growth, use sentinels (or a stop event) to end consumers, and keep the task function exception-safe so `task_done()` is always called (use `try/finally`).

---

## 6. concurrent.futures and ThreadPoolExecutor

`concurrent.futures` offers a high-level, uniform API for pools of threads or processes and is the right default over raw `Thread` objects.

```python
import time
from concurrent.futures import ThreadPoolExecutor, as_completed

def fetch(n: int) -> int:
    time.sleep(0.2)                # pretend I/O
    return n * 2

with ThreadPoolExecutor(max_workers=5) as pool:
    results = list(pool.map(fetch, range(5)))       # keeps input order
print(results)                                      # [0, 2, 4, 6, 8]  (took ~0.2 s, verified)
```

### submit, futures and error handling

```python
with ThreadPoolExecutor(max_workers=8) as pool:
    futures = {pool.submit(fetch, n): n for n in range(10)}
    for fut in as_completed(futures):               # yields futures as they finish
        n = futures[fut]
        try:
            print(n, fut.result(timeout=5))         # re-raises the worker's exception here
        except Exception as exc:
            print(n, "failed:", exc)
```

| API | Meaning |
|---|---|
| `submit(fn, *args, **kw)` | schedule; returns a `Future` |
| `map(fn, iterable, timeout=)` | like built-in `map`, results in input order; an exception surfaces when you reach that result |
| `future.result(timeout)` | wait and return, or re-raise the task's exception |
| `future.exception()` | the exception or `None` |
| `future.done()`, `future.cancel()` | state; cancel only works before it starts |
| `future.add_done_callback(fn)` | run when finished |
| `as_completed(futures)` | iterate in completion order |
| `wait(futures, return_when=FIRST_COMPLETED)` | wait with a policy |
| `executor.shutdown(wait=True, cancel_futures=False)` | `with` does this for you (`cancel_futures` since 3.9) |

Default `max_workers` for `ThreadPoolExecutor` is `min(32, os.cpu_count() + 4)` (3.8+), sized for I/O work.

### Real-world use: calling many URLs

```python
import httpx
from concurrent.futures import ThreadPoolExecutor

def get_status(url: str) -> tuple[str, int]:
    return url, httpx.get(url, timeout=5).status_code

with ThreadPoolExecutor(max_workers=10) as pool:
    for url, status in pool.map(get_status, urls):
        print(url, status)
```

### ProcessPoolExecutor

Same interface, but workers are separate processes, so CPU-bound work runs in parallel:

```python
from concurrent.futures import ProcessPoolExecutor

def cpu(n: int) -> int:
    return sum(i * i for i in range(n))

if __name__ == "__main__":                 # REQUIRED on Windows and macOS (spawn)
    with ProcessPoolExecutor(max_workers=4) as pool:
        print(list(pool.map(cpu, [1000, 2000, 3000])))
```

Verified: this returned `[332833500, 2664667000]` for inputs `[1000, 2000]` on the local machine.

Constraints: the function and its arguments/results must be **picklable** (no lambdas, no local functions, no open file or socket objects), each task has serialization overhead (so tasks should be big enough), and the guard `if __name__ == "__main__":` is mandatory, otherwise child processes re-import the module and recursively spawn (the local run re-executed top-level code in every child because macOS uses `spawn`).

---

## 7. multiprocessing: Process and Pool

Each process has its own interpreter and its own GIL, so CPU-bound code scales with cores.

```python
import multiprocessing as mp

def square(n: int) -> int:
    return n * n

if __name__ == "__main__":
    p = mp.Process(target=square, args=(3,))
    p.start(); p.join()
    print(p.exitcode)                     # 0 on success

    with mp.Pool(processes=4) as pool:
        print(pool.map(square, range(8)))           # [0, 1, 4, 9, 16, 25, 36, 49]
        print(pool.starmap(pow, [(2, 3), (3, 2)]))  # [8, 9]
        res = pool.apply_async(square, (10,))
        print(res.get(timeout=5))                   # 100
```

### Start methods

| Method | How the child starts | Notes |
|---|---|---|
| `spawn` | fresh interpreter, imports your module | default on Windows and macOS (since 3.8); safest; needs `__main__` guard and picklable targets |
| `fork` | copy of the parent | default on Linux until 3.13; fast but unsafe with threads, locks held at fork time, or open DB connections |
| `forkserver` | helper server forks children | default on Linux from 3.14; middle ground |

Set explicitly: `mp.set_start_method("spawn")` once, or `mp.get_context("spawn")`. Do **not** create database connections or SDK clients before forking and then share them; create them inside each worker.

### Practical points

- Cost: starting a process takes tens of milliseconds and megabytes; reuse pools.
- Exceptions in a worker are pickled back and re-raised in the parent at `result()`/`get()`.
- Use `chunksize` in `map` for many tiny tasks to reduce overhead.
- `Process(daemon=True)` ends with the parent. `terminate()` kills a process (no cleanup).
- Clean shutdown: handle `SIGTERM`, drain queues, and join children.
- In web deployments you usually do not manage processes by hand: Gunicorn/Uvicorn spawn workers, Celery/RQ run worker processes pulling jobs from Redis/RabbitMQ. That is the standard answer for "CPU-heavy or long job triggered by a web request": enqueue it and return immediately.

---

## 8. Sharing Data Between Processes

Processes do not share memory by default. Options, from simplest:

### Queues and Pipes

```python
import multiprocessing as mp

def worker(q_in, q_out):
    while (item := q_in.get()) is not None:
        q_out.put(item * 2)

if __name__ == "__main__":
    q_in, q_out = mp.Queue(), mp.Queue()
    p = mp.Process(target=worker, args=(q_in, q_out))
    p.start()
    for i in range(3):
        q_in.put(i)
    q_in.put(None)
    print([q_out.get() for _ in range(3)])      # [0, 2, 4]
    p.join()
```

Items are pickled and copied, so only send picklable data. `mp.Pipe()` is a faster two-endpoint channel.

### Shared values and arrays

```python
counter = mp.Value("i", 0)                # shared C int, protected by a lock
def inc(counter):
    for _ in range(10_000):
        with counter.get_lock():
            counter.value += 1
arr = mp.Array("d", [0.0] * 10)           # shared array of doubles
```

### Manager

`multiprocessing.Manager()` hosts Python objects (dict, list, Queue, Lock) in a server process and hands out proxies. Convenient but slower, because each access is a message.

### Shared memory (3.8+)

```python
from multiprocessing import shared_memory
import numpy as np

shm = shared_memory.SharedMemory(create=True, size=1024)
arr = np.ndarray((128,), dtype=np.float64, buffer=shm.buf)   # zero-copy view
# other processes: shared_memory.SharedMemory(name=shm.name)
shm.close(); shm.unlink()                  # unlink exactly once, from the creator
```

Use it for big numeric arrays so they are not pickled between processes. For most apps, however, the right inter-process communication is an external system: a database, Redis, or a message queue.

---

## 9. asyncio: The Event Loop and Coroutines

`asyncio` runs many tasks on **one thread** by letting each task pause at an `await` while it waits, so another task can run. No parallel CPU use, but extremely cheap concurrency for network-heavy programs: tens of thousands of waiting connections.

### Coroutines

```python
import asyncio

async def greet(name: str, delay: float) -> str:     # async def creates a coroutine function
    await asyncio.sleep(delay)                       # suspension point: yields control to the loop
    return f"hello {name}"

async def main():
    print(await greet("a", 0.1))                     # await runs the coroutine and gets its result

asyncio.run(main())                                  # create loop, run, close (entry point)
```

Facts:

- Calling `greet("a", 0.1)` returns a **coroutine object**; nothing runs until it is awaited or scheduled as a task. Forgetting `await` triggers "RuntimeWarning: coroutine ... was never awaited".
- `await` can be used only inside `async def`.
- `asyncio.run()` is the single entry point; call it once, from synchronous top-level code (not inside a running loop, such as Jupyter, where top-level `await` works instead).
- The **event loop** keeps a set of ready tasks and I/O waiting on the OS selector (epoll/kqueue/IOCP). It runs a task until that task hits an `await` that cannot complete immediately, then switches. A task that never awaits **blocks everyone**.
- Awaiting sequentially is not concurrent:

```python
async def main():
    a = await greet("a", 1)      # 1 s
    b = await greet("b", 1)      # then another 1 s -> 2 s total
```

Concurrency requires scheduling tasks (next section).

### Awaitables

Coroutines, `Task`s and `Future`s are awaitable. `asyncio.sleep(0)` yields to the loop once. `time.sleep()` blocks the whole loop; use `await asyncio.sleep()`.

### uvloop

On Linux/macOS the third-party `uvloop` is a faster event loop implementation used by Uvicorn when installed.

---

## 10. Tasks, gather and TaskGroup

### create_task

`asyncio.create_task(coro)` schedules a coroutine to run concurrently and returns a `Task`:

```python
async def main():
    t1 = asyncio.create_task(greet("a", 1))
    t2 = asyncio.create_task(greet("b", 1))
    r1 = await t1
    r2 = await t2                 # total about 1 s, not 2
```

Keep a reference to every task you create: the loop only holds weak references, so an unreferenced task can be garbage collected mid-run. Store tasks in a set and discard on completion (`task.add_done_callback(tasks.discard)`).

### gather

```python
async def main():
    results = await asyncio.gather(*(greet(str(i), 0.2) for i in range(5)))
    print(results)     # ['hello 0', ..., 'hello 4'] in input order, in ~0.2 s total  (verified)
```

Error handling in `gather`:

- By default the **first exception** propagates to the awaiter, but the other awaitables keep running (they are not cancelled).
- `return_exceptions=True` returns exceptions as values in the results list so you can inspect all outcomes:

```python
results = await asyncio.gather(fetch(1), fetch(2), return_exceptions=True)
for r in results:
    if isinstance(r, Exception):
        log.error("failed: %s", r)
```

(Verified: `gather(worker(1), <failing>, return_exceptions=True)` returned `[1, ValueError('x')]`.)

### TaskGroup (3.11): structured concurrency

```python
async def main():
    async with asyncio.TaskGroup() as tg:             # 3.11+
        t1 = tg.create_task(fetch_user(1))
        t2 = tg.create_task(fetch_orders(1))
    # leaving the block means both are done
    print(t1.result(), t2.result())
```

If any task raises, the group **cancels the remaining tasks**, waits for them, and raises an `ExceptionGroup` containing all the errors, handled with `except*` (file 08):

```python
try:
    async with asyncio.TaskGroup() as tg:
        tg.create_task(might_fail())
        tg.create_task(also_runs())
except* ValueError as eg:
    for e in eg.exceptions:
        log.error("value error: %s", e)
```

TaskGroup is preferred over `gather` for new code because no task can be left running or forgotten. (3.11 features unverified locally.)

### Other tools

| Function | Use |
|---|---|
| `asyncio.as_completed(coros)` | iterate results as they finish |
| `asyncio.wait(tasks, return_when=FIRST_COMPLETED)` | low-level waiting with policies |
| `asyncio.shield(task)` | protect an inner task from being cancelled by the awaiter's cancellation |
| `asyncio.run_coroutine_threadsafe(coro, loop)` | submit a coroutine to a loop from another thread |
| `asyncio.Runner` (3.11) | reusable runner for several coroutines in one loop |

### Typical example: concurrent HTTP calls with httpx

```python
import asyncio, httpx

async def fetch(client: httpx.AsyncClient, url: str) -> int:
    r = await client.get(url, timeout=5)
    return r.status_code

async def main(urls: list[str]):
    async with httpx.AsyncClient() as client:
        return await asyncio.gather(*(fetch(client, u) for u in urls))

print(asyncio.run(main(["https://example.com"] * 3)))
```

Reuse one client (connection pooling) for many requests.

---

## 11. Timeouts and Cancellation

### Timeouts

```python
try:
    result = await asyncio.wait_for(slow_call(), timeout=2.0)
except asyncio.TimeoutError:                  # TimeoutError builtin alias from 3.11
    print("too slow")

# 3.11+: context manager form covers a whole block
async with asyncio.timeout(2.0):
    await step_one()
    await step_two()
```

(Verified on 3.9: `wait_for(asyncio.sleep(1), 0.1)` raised `asyncio.TimeoutError`.) `asyncio.timeout_at(deadline)` also exists. On timeout the inner awaitable is **cancelled**.

For blocking libraries put timeouts on the call itself too (`httpx ... timeout=5`): an `asyncio` timeout cannot interrupt a blocking call that never awaits.

### Cancellation

`task.cancel()` requests cancellation: a `CancelledError` is raised at the task's current `await`.

```python
async def worker():
    try:
        while True:
            await asyncio.sleep(1)
            print("tick")
    except asyncio.CancelledError:
        print("cleaning up")
        raise                                  # ALWAYS re-raise
    finally:
        await release_resources()

async def main():
    t = asyncio.create_task(worker())
    await asyncio.sleep(3.5)
    t.cancel()
    try:
        await t
    except asyncio.CancelledError:
        print("worker cancelled", t.cancelled())    # True
```

Verified: cancelling `asyncio.sleep(10)` task gave `CancelledError` and `t.cancelled()` was `True`.

Rules:

- `CancelledError` derives from `BaseException` (since 3.8), so `except Exception` does not swallow it; a bare `except:` or `except BaseException` would. Never swallow it, or timeouts and task groups break.
- Use `try/finally` or `async with` for cleanup; `await` inside cleanup is allowed.
- `task.cancelling()` / `uncancel()` (3.11) are used by `timeout()` and `TaskGroup` internally.
- Graceful shutdown of a server: on SIGTERM stop accepting work, cancel or await the background tasks, then close clients and pools (frameworks' lifespan hooks provide the place for this).

---

## 12. Queues, Semaphores and Locks in asyncio

All of these are **not thread-safe** and must be used from the event loop's thread.

### Semaphore: limit concurrency

When firing thousands of requests, limit parallelism to avoid overloading the target or running out of sockets:

```python
async def fetch_limited(sem: asyncio.Semaphore, client, url):
    async with sem:                       # at most N inside at once
        return await client.get(url)

async def main(urls):
    sem = asyncio.Semaphore(10)
    async with httpx.AsyncClient() as client:
        return await asyncio.gather(*(fetch_limited(sem, client, u) for u in urls))
```

(Verified with `Semaphore(2)` and four tasks completing correctly.)

### Lock, Event, Condition

```python
lock = asyncio.Lock()
async def update_shared():
    async with lock:
        value = await read()           # a critical section spanning an await needs a lock
        await write(value + 1)
```

Even though there is only one thread, a coroutine can be suspended at each `await`, so another coroutine can interleave: race conditions are still possible across awaits (not between two statements without an await in the middle). `asyncio.Event` and `asyncio.Condition` mirror the threading versions.

### asyncio.Queue: producers and consumers

```python
import asyncio

async def producer(q: asyncio.Queue):
    for i in range(3):
        await q.put(i)
    await q.put(None)                      # sentinel

async def consumer(q: asyncio.Queue):
    out = []
    while (item := await q.get()) is not None:
        out.append(item)
    return out

async def main():
    q = asyncio.Queue(maxsize=10)
    _, out = await asyncio.gather(producer(q), consumer(q))
    print(out)                             # [0, 1, 2]   (verified)

asyncio.run(main())
```

A worker-pool variant starts N consumers with `create_task`, calls `await q.join()` after enqueuing and cancels the workers afterwards; call `q.task_done()` for each processed item. `Queue.shutdown()` (3.13) provides clean termination without sentinels. `LifoQueue` and `PriorityQueue` exist as well.

---

## 13. Async Iterators, Async Generators and Streaming

`async for` loops over an **async iterator**, which has `__aiter__` and an awaitable `__anext__` (raising `StopAsyncIteration` at the end).

### Async generator

```python
import asyncio

async def ticker(n: int, delay: float):
    for i in range(n):
        await asyncio.sleep(delay)
        yield i                          # async def + yield = async generator

async def main():
    async for tick in ticker(3, 0.1):
        print(tick)

    squares = [x * x async for x in ticker(4, 0.01)]     # async comprehension
```

Typical uses: paginated APIs, streaming rows from a database cursor, reading chunked HTTP bodies, server-sent events, WebSocket messages.

```python
async def fetch_pages(client, url):
    page = 1
    while True:
        data = (await client.get(url, params={"page": page})).json()
        if not data["items"]:
            return
        for item in data["items"]:
            yield item
        page += 1

async for user in fetch_pages(client, "https://api.example.com/users"):
    ...
```

### Cleanup and cancellation

An async generator abandoned halfway is finalized later by the loop; for deterministic cleanup wrap it in `contextlib.aclosing`:

```python
from contextlib import aclosing
async with aclosing(fetch_pages(client, url)) as pages:
    async for item in pages:
        if enough(item):
            break
```

### Streaming responses in web frameworks

```python
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()

async def event_stream():
    for i in range(5):
        yield f"data: {i}\n\n"                # Server-Sent Events format
        await asyncio.sleep(1)

@app.get("/events")
async def events():
    return StreamingResponse(event_stream(), media_type="text/event-stream")
```

(Unverified locally.) Class-based async iterators implement `__aiter__` returning `self` and `async def __anext__`.

---

## 14. Blocking Calls in Async Code

The most frequent asyncio bug: calling something slow and synchronous inside a coroutine. While it runs, the **entire event loop is frozen**: no other request is served, timers do not fire.

```python
async def bad():
    time.sleep(5)                        # blocks the loop for 5 s
    requests.get("https://slow.example") # blocks (sync HTTP client)
    data = open("big.csv").read()        # blocking disk read
    hashed = bcrypt.hashpw(pw, salt)     # CPU-heavy
```

### Fixes

1. **Use an async library**: `httpx.AsyncClient` / `aiohttp` instead of `requests`; `asyncpg`, `psycopg` async, SQLAlchemy async engine or `databases`; `redis.asyncio`; `aiofiles` for files; `asyncio.sleep` instead of `time.sleep`.
2. **Run the blocking function in a thread**: `asyncio.to_thread` (3.9+) or `loop.run_in_executor`:

```python
import asyncio, time

def blocking_io(n):
    time.sleep(0.2)
    return n * 2

async def main():
    r = await asyncio.to_thread(blocking_io, 4)            # runs in the default thread pool
    print(r)                                               # 8   (verified)

    loop = asyncio.get_running_loop()
    r2 = await loop.run_in_executor(None, blocking_io, 5)  # None = default ThreadPoolExecutor
```

`to_thread` also copies the current `contextvars` context into the thread.

3. **CPU-bound work**: use a process pool so the GIL does not block the loop's thread:

```python
from concurrent.futures import ProcessPoolExecutor
pool = ProcessPoolExecutor()

async def hash_password(pw: str) -> bytes:
    loop = asyncio.get_running_loop()
    return await loop.run_in_executor(pool, expensive_hash, pw)
```

Or hand the job to a background worker (Celery, RQ, arq, Dramatiq) and return a job id to the client.

### Detecting blocking calls

- `asyncio.run(main(), debug=True)` or `PYTHONASYNCIODEBUG=1` logs callbacks taking longer than 100 ms ("Executing ... took 0.5 seconds").
- Libraries like `aiomonitor` and `yappi` help locate stalls.
- A default thread pool has a limited size (`min(32, cpu+4)`); saturating it with long blocking calls starves other `to_thread` users.

### Calling async code from sync code

Use `asyncio.run(coro())` from a plain script. Inside an already running loop you cannot call `asyncio.run` (error "cannot be called from a running event loop"); instead make the caller async, or run the coroutine in another thread's loop. From other threads use `asyncio.run_coroutine_threadsafe(coro, loop)`.

---

## 15. Choosing: Async vs Threads vs Processes

| Situation | Best tool | Why |
|---|---|---|
| Many network calls, hundreds to thousands of connections | `asyncio` | tiny memory per task, scales to many waits |
| A few blocking I/O calls, libraries without async support | threads (`ThreadPoolExecutor`) | simplest, works with sync libraries |
| CPU-heavy computation (parsing, image, ML, hashing many files) | processes (`ProcessPoolExecutor`, `multiprocessing`), or native extensions | bypass the GIL |
| Heavy job triggered by a web request | task queue (Celery/RQ/arq) with workers | request returns fast, retries, scaling |
| Mixed: async web app with a few blocking calls | `asyncio.to_thread` | keep the loop free |
| Heavy NumPy/pandas | often threads fine if the library releases the GIL; otherwise processes | |
| Need strict ordering, tiny scripts | plain sequential code | concurrency adds complexity |

| | Threads | Processes | asyncio |
|---|---|---|---|
| Memory per unit | ~MBs (stack) | tens of MBs | ~KBs |
| Parallel Python CPU work | no (GIL) | yes | no |
| Context switch | preemptive (race conditions anywhere) | preemptive | cooperative (only at `await`) |
| Shared state | easy but needs locks | needs IPC | easy, single thread, needs locks across awaits |
| Libraries needed | any sync library | picklable code | async-aware libraries |
| Failure isolation | one thread can crash the process (C code) | strong | one blocking call freezes everything |
| Debugging | hard (nondeterminism) | hard | easier (deterministic order), but needs async tooling |

Rule of thumb: **IO-bound with async libraries available: asyncio. IO-bound with sync libraries: threads. CPU-bound: processes.** Scale web apps horizontally with multiple worker processes as well (each running its own event loop or thread pool). Free-threaded Python (3.13t+) may eventually make threads viable for CPU-bound work, but ecosystem support is still maturing.

Do not mix models casually: a threaded program calling `asyncio` from several threads, or `multiprocessing` after threads started under `fork`, produces subtle bugs.

---

## 16. Race Conditions and Deadlocks

### Race conditions

A **race condition** is a bug whose outcome depends on the timing of threads/tasks. Classic forms:

```python
# lost update: read-modify-write is not atomic
counter += 1                # LOAD, ADD, STORE: another thread can run in between

# check-then-act
if key not in cache:        # another thread can insert between the check
    cache[key] = compute()  # and the write -> duplicate work or overwritten value

# time-of-check to time-of-use (TOCTOU) with files
if not os.path.exists(path):
    open(path, "w")         # another process may create it first (use mode "x")
```

Defenses, in order of preference:

1. **Avoid shared mutable state**: pass immutable data, message-pass through queues, use per-thread/per-task data (`threading.local`, `contextvars`).
2. **Make operations atomic** using the right tool: `queue.Queue`, `dict.setdefault`, database constraints and transactions (`UPDATE ... SET n = n + 1`, unique indexes, `SELECT ... FOR UPDATE`), atomic file replace.
3. **Use locks** around the whole critical section (`with lock:`), keeping them short.
4. **Idempotent design**: duplicates harmless.

In web apps the most important races live in the **database**, not in Python memory: two requests booking the last seat, double-submitting a payment, creating duplicate usernames. Python locks do not help because there are several worker processes and servers. Use transactions, row locks, unique constraints, optimistic locking (version column) and idempotency keys.

### Deadlocks

A **deadlock** means two or more workers wait on each other forever.

```python
lock_a, lock_b = threading.Lock(), threading.Lock()

def t1():
    with lock_a:
        time.sleep(0.1)
        with lock_b: ...        # waits for b held by t2

def t2():
    with lock_b:
        time.sleep(0.1)
        with lock_a: ...        # waits for a held by t1  -> both stuck
```

Prevention:

- Acquire locks in a **consistent global order** (always `a` before `b`).
- Hold as few locks as possible, for as short a time as possible; never call unknown code (callbacks, I/O) while holding a lock.
- Use `lock.acquire(timeout=...)` and handle failure.
- Use `RLock` when a thread legitimately re-enters.
- Prefer queues over multiple locks.

Related hazards: **livelock** (workers keep reacting without progress), **starvation**, **priority inversion**, and in asyncio a coroutine that awaits something that can only complete after the awaiting coroutine finishes (for instance a bounded queue where the only consumer is also the producer). `faulthandler.dump_traceback_later(timeout)` and `py-spy dump --pid PID` show where hung threads are stuck.

### fork safety

Forking a multi-threaded process while another thread holds a lock leaves that lock locked forever in the child. This is a notorious source of hangs with `multiprocessing`'s `fork` start method; prefer `spawn` or `forkserver`.

---

## 17. Async in Web Frameworks

### ASGI vs WSGI

| | WSGI | ASGI |
|---|---|---|
| Model | synchronous, one request per thread/process | asynchronous, event loop |
| Servers | Gunicorn, uWSGI, mod_wsgi, Waitress | Uvicorn, Hypercorn, Daphne, Granian |
| Frameworks | Flask, classic Django views | FastAPI, Starlette, Django (async views), Quart |
| Websockets / SSE | awkward | native |

Typical production: Gunicorn with Uvicorn workers (or `uvicorn --workers N`), N roughly equal to CPU cores, behind nginx or a cloud load balancer.

### FastAPI: async def vs def

```python
from fastapi import FastAPI
import httpx

app = FastAPI()

@app.get("/async")
async def a():                           # runs on the event loop
    async with httpx.AsyncClient() as c:
        r = await c.get("https://example.com")
    return {"status": r.status_code}

@app.get("/sync")
def s():                                 # FastAPI runs this in a threadpool automatically
    import requests
    return {"status": requests.get("https://example.com").status_code}
```

Rules:

- Use `async def` **only** if everything you call inside is awaited async code. If a handler calls blocking code, declare it `def` (FastAPI runs it in a worker thread from a pool of about 40 threads by default) or use `await asyncio.to_thread(...)` / `run_in_threadpool`.
- A blocking call inside `async def` freezes all requests on that worker (section 14).
- Dependencies behave the same way (`def` dependencies run in the threadpool).
- Use the async database stack end-to-end (SQLAlchemy 2 `create_async_engine` with `asyncpg`/`aiosqlite`, `AsyncSession`), or stay fully sync; mixing causes surprises.
- `BackgroundTasks` runs small jobs after the response in the same process; durable or heavy work goes to a task queue.
- Startup/shutdown resources go in the `lifespan` async context manager (file 10).

### Django and Flask

- Django supports `async def` views and the async ORM interface (`await Model.objects.aget(...)`, `async for obj in qs`) from 4.1+, but many ORM paths still run sync code in threads internally. Use ASGI deployment for async views.
- Flask 2+ allows `async def` views (each runs in its own short-lived event loop in a thread); for real async use Quart, or stay sync and scale with threads/workers.

### Concurrency in requests: sharing state

Global mutable state in a web process is shared by all requests handled by that worker (and not shared across workers). Use per-request context (`contextvars`, dependency injection), external stores (Redis, DB) and avoid module-level caches that assume a single process.

### Connection pools

Create one `AsyncClient`/engine/pool at startup (lifespan) and reuse. Size the pool by workers x connections per worker against the database's `max_connections`.

---

## 18. Debugging Concurrent and Async Code

### Async

- **Enable debug mode**: `asyncio.run(main(), debug=True)` or `PYTHONASYNCIODEBUG=1`, or `python -X dev`. It reports never-awaited coroutines, slow callbacks (over 100 ms, `loop.slow_callback_duration`), and unsafe cross-thread calls.
- **"coroutine ... was never awaited"**: you forgot `await` (or `create_task`).
- **"Task exception was never retrieved"**: a task failed and nobody awaited it. Always await tasks, add done callbacks that log, or use `TaskGroup`.
- **"Task was destroyed but it is pending"**: tasks still running at loop shutdown; cancel and await them in shutdown.
- **Stuck program**: dump tasks:

```python
for task in asyncio.all_tasks():
    task.print_stack()
```

Python 3.14 adds `python -m asyncio ps PID` and `pstree PID` for inspecting a running process.
- Name tasks (`create_task(coro, name="sync-users")`) so tracebacks and dumps are readable.
- Use `logging` with task names (`%(taskName)s` in 3.12+) and a request-id `ContextVar` (file 13).
- `pytest-asyncio` or `anyio`'s pytest plugin run async tests; use `asyncio.timeout()` in tests to catch hangs.

### Threads and processes

- `faulthandler.enable()` plus `faulthandler.dump_traceback_later(30, repeat=True)` prints all thread stacks periodically; send `SIGUSR1` with `faulthandler.register(signal.SIGUSR1)` on Unix.
- `py-spy dump --pid <pid>` (external tool) shows every thread's stack without modifying the process.
- Name threads (`Thread(name="uploader")`) and log `%(threadName)s`.
- Use `threading.excepthook` to log exceptions raised in threads.
- Reproduce races by running many iterations and adding random `time.sleep` jitter; use `sys.setswitchinterval(1e-6)` to force more frequent switching; stress tests rather than single runs.
- Tools: ThreadSanitizer builds for the free-threaded interpreter, `pytest-repeat`, `hypothesis` stateful tests.

### Habits that prevent bugs

1. Prefer high-level APIs: `ThreadPoolExecutor`, `TaskGroup`, queues.
2. Always set timeouts on network calls and waits.
3. Make tasks cancellable and cleanup-safe.
4. Keep shared mutable state small, and guard it or avoid it.
5. Test under load, not just once.

---

## Quick Cheat Sheet

```python
# threads
t = threading.Thread(target=f, args=(1,)); t.start(); t.join()
with lock: ...                                   # Lock / RLock / BoundedSemaphore / Event
q = queue.Queue(maxsize=N); q.put(x); q.get(); q.task_done(); q.join()

# pools
with ThreadPoolExecutor(8) as ex:
    list(ex.map(f, items)); fut = ex.submit(f, x); fut.result(timeout=5)
    for fut in as_completed(futs): ...
with ProcessPoolExecutor() as ex: ...            # needs if __name__ == "__main__":

# asyncio
async def main(): ...
asyncio.run(main())
await asyncio.gather(a(), b(), return_exceptions=True)
async with asyncio.TaskGroup() as tg: tg.create_task(a())      # 3.11
async with asyncio.timeout(5): ...                              # 3.11
await asyncio.wait_for(coro, 5)
t = asyncio.create_task(coro()); t.cancel()
sem = asyncio.Semaphore(10); async with sem: ...
await asyncio.to_thread(blocking_fn, arg)                       # 3.9+
loop.run_in_executor(process_pool, cpu_fn, arg)
async for x in agen(): ...
```

| Rule | Why |
|---|---|
| IO-bound: asyncio or threads; CPU-bound: processes | GIL |
| never block the event loop | freezes every request |
| `await` is where switching happens | race conditions across awaits |
| re-raise `CancelledError` | timeouts and shutdown depend on it |
| keep references to tasks | avoid GC of running tasks |
| `if __name__ == "__main__":` with multiprocessing | spawn re-imports module |
| lock ordering, short critical sections | prevent deadlocks |
| DB constraints and transactions for real races | many processes, many servers |
| GIL optional in 3.13t | experimental, ecosystem catching up |

---

## Practice Questions

**1. Why do threads speed up downloading 100 files in Python even with the GIL, but not summing huge lists in pure Python?**

<details><summary>Answer</summary>

The GIL is released while a thread waits for network or disk I/O, so other threads can run during the wait and the waits overlap. Pure-Python number crunching keeps the thread executing bytecode, and only one thread can do that at a time, so threads give no speedup (and add switching overhead). Use processes or native code for CPU-bound work.
</details>

**2. What does the experimental free-threaded build in Python 3.13 change?**

<details><summary>Answer</summary>

It is a separate build (`--disable-gil`, executable such as `python3.13t`) in which the GIL is not used, so multiple threads can execute Python bytecode in parallel on several cores. It is experimental in 3.13 (officially supported but not default in 3.14), some C extensions need updates, single-thread speed is somewhat lower, and code must be genuinely thread-safe because data races are no longer hidden by the GIL.
</details>

**3. What goes wrong with `counter += 1` shared between threads, and how do you fix it?**

<details><summary>Answer</summary>

It is a read-modify-write sequence (load, add, store), so a thread switch between those steps lets two threads read the same old value and one update is lost. Protect the operation with `threading.Lock` (`with lock: counter += 1`), or avoid shared state by using a queue or per-thread counters merged at the end. With the lock the verified result for 4 threads times 200,000 increments is exactly 800000.
</details>

**4. Why does a `ProcessPoolExecutor` script need `if __name__ == "__main__":` and picklable functions?**

<details><summary>Answer</summary>

With the `spawn` start method (default on Windows and macOS) each child imports the main module afresh; without the guard, the import would run the pool-creation code again in every child, recursively starting processes. Tasks and results are sent between processes by pickling, so the function must be importable at module top level (no lambdas or local functions) and arguments/return values must be picklable.
</details>

**5. What is the difference between `asyncio.gather` and `asyncio.TaskGroup` when one task fails?**

<details><summary>Answer</summary>

With `gather` (default) the first exception propagates to the awaiter but the other awaitables continue running unless you cancel them; `return_exceptions=True` collects exceptions as results instead. `TaskGroup` (3.11) cancels all remaining tasks when one fails, waits for them, and raises an `ExceptionGroup` with all errors (handled with `except*`), guaranteeing no task outlives the `async with` block.
</details>

**6. What happens if you call `time.sleep(5)` or `requests.get(...)` inside an `async def` handler, and how do you fix it?**

<details><summary>Answer</summary>

The call blocks the event loop thread for its whole duration, so no other coroutine or request on that worker progresses. Replace it with async equivalents (`await asyncio.sleep`, `httpx.AsyncClient`), or run the blocking function in a thread with `await asyncio.to_thread(func, ...)` / `loop.run_in_executor`, or in a process pool if it is CPU-bound. In FastAPI you can also declare the handler with plain `def`, which runs in the threadpool.
</details>

**7. Why must you re-raise `asyncio.CancelledError` after catching it?**

<details><summary>Answer</summary>

Cancellation is how timeouts, task groups and shutdown stop tasks. If a task swallows `CancelledError`, the canceller waits for something that never ends or the task continues running unexpectedly. Do cleanup in `finally` or an `except` block and then `raise`. It derives from `BaseException` (since 3.8) so `except Exception` does not catch it by accident.
</details>

**8. Give two ways to limit concurrency when making 10,000 HTTP calls with asyncio.**

<details><summary>Answer</summary>

Use an `asyncio.Semaphore(N)` and wrap each call in `async with sem:` so at most N run at once; or create N worker tasks that consume URLs from an `asyncio.Queue`. Also reuse a single `AsyncClient` with connection limits (`httpx.Limits(max_connections=N)`) and set per-request timeouts. Creating 10,000 unbounded tasks at once can exhaust sockets and memory and overload the target service.
</details>

**9. How do you avoid a deadlock between two locks?**

<details><summary>Answer</summary>

Always acquire locks in the same global order in every code path, hold them briefly and never while calling unknown code or doing I/O, use acquire timeouts to detect problems, or redesign to use a single lock or queue-based message passing. Deadlock requires a cycle of waits; a consistent ordering removes the cycle.
</details>

**10. Two web requests try to purchase the last item in stock. Why is a Python `threading.Lock` not an adequate fix, and what is?**

<details><summary>Answer</summary>

A lock only protects threads inside one process; production deployments run several worker processes and servers, so the lock is not shared. The race is on persistent data and must be solved in the database: perform the check and update atomically in a transaction (`UPDATE items SET stock = stock - 1 WHERE id = ? AND stock > 0` and check the affected row count), use row locking (`SELECT ... FOR UPDATE`), optimistic locking with a version column, and unique constraints or idempotency keys to prevent duplicates.
</details>
