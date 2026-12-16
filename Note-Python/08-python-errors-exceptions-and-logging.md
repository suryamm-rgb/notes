# Python Errors, Exceptions and Logging

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Errors vs Exceptions](#1-errors-vs-exceptions)
2. [The Exception Hierarchy](#2-the-exception-hierarchy)
3. [try, except, else and finally](#3-try-except-else-and-finally)
4. [Raising Exceptions](#4-raising-exceptions)
5. [Custom Exceptions](#5-custom-exceptions)
6. [Exception Chaining](#6-exception-chaining)
7. [ExceptionGroup and except* (3.11)](#7-exceptiongroup-and-except-311)
8. [Context Managers for Cleanup](#8-context-managers-for-cleanup)
9. [assert](#9-assert)
10. [Tracebacks and Reading Them](#10-tracebacks-and-reading-them)
11. [Debugging with pdb and breakpoint()](#11-debugging-with-pdb-and-breakpoint)
12. [The logging Module: Core Concepts](#12-the-logging-module-core-concepts)
13. [Handlers, Formatters and Filters](#13-handlers-formatters-and-filters)
14. [Configuring Logging with dictConfig](#14-configuring-logging-with-dictconfig)
15. [Structured JSON Logs](#15-structured-json-logs)
16. [Logging in Web Applications](#16-logging-in-web-applications)
17. [The warnings Module](#17-the-warnings-module)
18. [Error-Handling Strategy for APIs](#18-error-handling-strategy-for-apis)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. Errors vs Exceptions

Python distinguishes two kinds of failure:

- **Syntax errors** are found when the file is compiled, before any code runs: a missing colon, unbalanced parenthesis, bad indentation. They raise `SyntaxError` (or `IndentationError`).
- **Exceptions** are raised while the program runs: dividing by zero, opening a missing file, looking up a missing key. If nothing handles an exception, the interpreter prints a traceback and the program (or thread) stops.

```python
print("hi"          # SyntaxError: '(' was never closed

1 / 0               # ZeroDivisionError: division by zero
int("abc")          # ValueError: invalid literal for int() with base 10: 'abc'
{"a": 1}["b"]       # KeyError: 'b'
[1, 2][5]           # IndexError: list index out of range
None.upper()        # AttributeError: 'NoneType' object has no attribute 'upper'
"2" + 2             # TypeError: can only concatenate str (not "int") to str
```

An exception is an object. It carries a message (`args`), a traceback, and optionally a cause. Handling exceptions well is a big part of what separates scripts from services: a web server must keep running when one request fails, report the problem usefully, and never leak internals to the client.

Python culture follows **EAFP** ("easier to ask forgiveness than permission"): try the operation and handle the failure, rather than checking every precondition first (**LBYL**, "look before you leap"). EAFP avoids race conditions (the file can disappear between `exists()` and `open()`).

```python
# LBYL: racy
if os.path.exists(path):
    data = open(path).read()

# EAFP: correct
try:
    with open(path, encoding="utf-8") as f:
        data = f.read()
except FileNotFoundError:
    data = ""
```

---

## 2. The Exception Hierarchy

All exceptions derive from `BaseException`. Almost all code-level errors derive from `Exception`.

```
BaseException
 +-- SystemExit              (sys.exit())
 +-- KeyboardInterrupt       (Ctrl+C)
 +-- GeneratorExit
 +-- BaseExceptionGroup      (3.11)
 +-- Exception
      +-- ArithmeticError  -> ZeroDivisionError, OverflowError, FloatingPointError
      +-- AssertionError
      +-- AttributeError
      +-- BufferError
      +-- EOFError
      +-- ImportError      -> ModuleNotFoundError
      +-- LookupError      -> IndexError, KeyError
      +-- MemoryError
      +-- NameError        -> UnboundLocalError
      +-- OSError          -> FileNotFoundError, PermissionError, FileExistsError,
      |                       TimeoutError, ConnectionError (-> BrokenPipeError,
      |                       ConnectionResetError, ConnectionRefusedError) ...
      +-- RuntimeError     -> NotImplementedError, RecursionError
      +-- StopIteration, StopAsyncIteration
      +-- SyntaxError      -> IndentationError
      +-- TypeError
      +-- ValueError       -> UnicodeError (-> UnicodeDecodeError, UnicodeEncodeError)
      +-- Warning          -> DeprecationWarning, UserWarning ...
      +-- ExceptionGroup   (3.11)
```

Why the split matters: `except Exception` catches ordinary errors but lets `KeyboardInterrupt` and `SystemExit` through, so Ctrl+C still stops your program. A bare `except:` (or `except BaseException`) swallows those too, which is almost always a bug. Also note that `asyncio.CancelledError` is a `BaseException` subclass since Python 3.8 for the same reason (cancellation must propagate).

Useful relations: `KeyError` and `IndexError` are both `LookupError`; `FileNotFoundError` is an `OSError`; `json.JSONDecodeError` is a `ValueError`; `ModuleNotFoundError` is an `ImportError`. Catch the most specific class that you can actually handle.

Python 3.10+ gives better messages, for example "Did you mean: 'print'?" for `NameError`. Python 3.11 added fine-grained error locations in tracebacks (`^^^^` markers) and `add_note()`.

---

## 3. try, except, else and finally

### The full form

```python
try:
    value = int(text)            # code that may fail
except ValueError as e:          # handle one specific error
    print("not a number:", e)
except (TypeError, KeyError):    # several types in one clause
    print("bad input type")
else:
    print("converted", value)    # runs only if try raised nothing
finally:
    print("always runs")         # cleanup, even on return/raise/break
```

Rules and behavior:

1. Clauses are tried **top to bottom**; the first matching `except` wins. Put specific classes before general ones (`except OSError` before `except Exception`). Python does not warn about an unreachable handler.
2. **`else`** holds code that should run only on success. Keep `try` blocks small, and put follow-up logic in `else`, so you do not accidentally catch exceptions raised by that logic.
3. **`finally`** always runs, even if the block returns, breaks, or raises. A `return` inside `finally` overrides any in-flight exception and silently swallows it; avoid that.
4. `except E as e:` binds `e` only inside the handler; Python deletes the name afterwards to break reference cycles.

Verified:

```python
def g():
    try:
        return "try"
    finally:
        print("finally runs")

print(g())
# finally runs
# try
```

### Keep the try block narrow

```python
# bad: also hides bugs inside process()
try:
    data = load(path)
    process(data)
except Exception:
    print("load failed")

# good
try:
    data = load(path)
except FileNotFoundError:
    data = default()
else:
    process(data)          # errors here are not mislabeled as load errors
```

### Re-raising

Inside a handler a bare `raise` re-raises the current exception with the original traceback intact:

```python
try:
    risky()
except OSError:
    log.error("risky failed")
    raise                    # not `raise e`, which adds a misleading extra frame
```

### Catching everything (the right way)

Catching `Exception` is legitimate at the **boundary** of a unit of work: the request handler, the worker loop, the top-level `main`. There you log with traceback and convert to an error response. Deep inside business logic, do not catch what you cannot handle.

```python
def main() -> int:
    try:
        run()
    except KeyboardInterrupt:
        return 130
    except Exception:
        logging.exception("fatal error")
        return 1
    return 0
```

### Common mistakes

| Mistake | Problem | Fix |
|---|---|---|
| `except:` | Catches Ctrl+C and `SystemExit` | `except Exception:` |
| `except Exception: pass` | Silent failure, impossible to debug | Log or re-raise |
| Huge `try` body | Catches unrelated bugs | Narrow it, use `else` |
| `return` in `finally` | Swallows exceptions | Return elsewhere |
| Using exceptions for normal control flow in hot loops | Slower than a check when failures are common | Check first when failure is the common case |
| Catching then raising a different exception without `from` | Loses the cause | `raise New(...) from e` |

### Exceptions in loops

`continue` and `break` work inside `try`. A `finally` clause still runs on `continue`/`break` (and on `continue` inside `finally` since 3.8).

---

## 4. Raising Exceptions

```python
def set_age(age: int) -> None:
    if not isinstance(age, int):
        raise TypeError(f"age must be int, got {type(age).__name__}")
    if not 0 <= age <= 150:
        raise ValueError(f"age out of range: {age}")
```

Guidelines for choosing a built-in:

| Situation | Raise |
|---|---|
| Argument has the right type but unacceptable value | `ValueError` |
| Argument has the wrong type | `TypeError` |
| Missing key / index in your own container | `KeyError` / `IndexError` |
| Feature not implemented yet, or abstract method | `NotImplementedError` |
| Object in the wrong state for this call | `RuntimeError` or a custom error |
| Resource unavailable | `OSError` subclasses, `TimeoutError` |

Write messages that include the offending value and the expectation. `raise ValueError` without a message is legal but unhelpful. You can raise a class (Python instantiates it) or an instance.

### Adding notes (3.11)

```python
try:
    parse(row)
except ValueError as e:
    e.add_note(f"while parsing row {row_number}")    # 3.11+
    raise
```

Notes are printed under the traceback and stored in `e.__notes__`.

### Do not raise `StopIteration` inside a generator

Since 3.7 (PEP 479) it is converted to `RuntimeError`. End generators with `return`.

### Exception objects

```python
try:
    int("x")
except ValueError as e:
    e.args            # ("invalid literal for int() with base 10: 'x'",)
    str(e)            # message
    repr(e)           # ValueError("invalid literal ...")
    e.__traceback__   # traceback object
```

---

## 5. Custom Exceptions

Define your own classes to express domain errors. They let callers catch precisely what they care about and let your API layer map them to HTTP responses.

```python
class AppError(Exception):
    """Base class for all errors raised by this application."""
    status_code = 500
    code = "internal_error"

    def __init__(self, message: str = "", *, detail: dict | None = None):
        super().__init__(message or self.code)
        self.message = message or self.code
        self.detail = detail or {}


class NotFoundError(AppError):
    status_code = 404
    code = "not_found"


class ValidationFailed(AppError):
    status_code = 422
    code = "validation_failed"


class PermissionDenied(AppError):
    status_code = 403
    code = "forbidden"


class ConflictError(AppError):
    status_code = 409
    code = "conflict"
```

(The `dict | None` annotation needs Python 3.10+ at runtime in annotations unless you add `from __future__ import annotations`.)

Usage:

```python
def get_user(user_id: int):
    user = db.get(user_id)
    if user is None:
        raise NotFoundError(f"user {user_id} does not exist", detail={"id": user_id})
    return user
```

A simple verified example of carrying extra data:

```python
class AppError(Exception):
    def __init__(self, msg, code=400):
        super().__init__(msg)
        self.code = code

try:
    raise AppError("nope", 404)
except AppError as e:
    print(e, e.code, e.args)     # nope 404 ('nope',)
```

Design rules:

- Inherit from `Exception`, not `BaseException`.
- Create **one base class per library/app** (`AppError`). Callers can then catch everything from your code with a single clause.
- Name them with an `Error` suffix, describe the problem, not the location.
- Keep them small and picklable (they cross process boundaries in multiprocessing and Celery). If you add required `__init__` arguments, also pass them to `super().__init__(...)` or implement `__reduce__`, otherwise unpickling can fail.
- Include machine-readable data (`code`, `detail`) in attributes, not only in the message string.
- Do not make deep hierarchies; 2 or 3 levels is plenty.

Wrapping low-level errors into domain errors hides implementation details (a `psycopg.OperationalError` should not leak to callers):

```python
class RepositoryError(AppError):
    code = "repository_error"

def save(user):
    try:
        db.insert(user)
    except DatabaseDriverError as e:
        raise RepositoryError("could not save user") from e     # keep the cause
```

---

## 6. Exception Chaining

When an exception is raised while another is being handled, Python links them so the full story appears in the traceback.

### Implicit chaining: `__context__`

```python
try:
    try:
        1 / 0
    except ZeroDivisionError:
        raise KeyError("k")           # raised while handling ZeroDivisionError
except KeyError as e:
    print(repr(e.__context__))        # ZeroDivisionError('division by zero')
```

The traceback prints: "During handling of the above exception, another exception occurred:". This usually means a bug in the handler or an accidental translation.

### Explicit chaining: `raise ... from ...`

```python
def load_port(text):
    try:
        return int(text)
    except ValueError as e:
        raise RuntimeError("bad config") from e

try:
    load_port("x")
except RuntimeError as e:
    print(repr(e.__cause__), e.__suppress_context__)
# ValueError("invalid literal for int() with base 10: 'x'") True
```

The traceback now says "The above exception was the direct cause of the following exception". Use `from e` whenever you deliberately translate an exception.

### Suppressing the context: `from None`

```python
try:
    value = mapping[key]
except KeyError:
    raise NotFoundError(f"no such key {key}") from None
```

`from None` hides the original traceback, which is good when the low-level cause is just noise to the caller, but harmful during debugging if you do it everywhere.

| Form | `__cause__` | `__context__` | Message in traceback |
|---|---|---|---|
| `raise New` inside handler | None | old exception | "During handling..." |
| `raise New from old` | old | old | "direct cause of..." |
| `raise New from None` | None | old (hidden) | only the new one |

---

## 7. ExceptionGroup and except* (3.11)

Concurrent code can fail in several ways at once: `asyncio.TaskGroup` (3.11) runs many tasks and several can raise. Python 3.11 added **`ExceptionGroup`** to carry multiple exceptions and the **`except*`** syntax to handle them by type. (Unverified locally: this machine has Python 3.9.)

```python
eg = ExceptionGroup("batch failed", [
    ValueError("bad row 3"),
    TypeError("bad type in row 7"),
    ValueError("bad row 9"),
])

try:
    raise eg
except* ValueError as group:
    print("value errors:", group.exceptions)     # (ValueError('bad row 3'), ValueError('bad row 9'))
except* TypeError as group:
    print("type errors:", group.exceptions)
```

How it works:

- `except*` receives an `ExceptionGroup` containing **only the matching** exceptions; the remaining ones are re-raised as a new group after all `except*` clauses ran.
- Multiple `except*` clauses can all run for one group (unlike plain `except`, where only the first match runs).
- You cannot mix `except` and `except*` in one `try`, and you cannot use `return`, `break` or `continue` inside an `except*` block.
- If a plain exception (not a group) is raised, `except* E` wraps it into a group for the handler.
- `BaseExceptionGroup` can hold `BaseException`s; `ExceptionGroup` can hold only `Exception`s.
- Group methods: `.exceptions`, `.subgroup(cond)`, `.split(cond)`, `.derive(...)`.

```python
import asyncio

async def fail(n):
    await asyncio.sleep(0.01)
    raise ValueError(f"task {n}")

async def main():
    try:
        async with asyncio.TaskGroup() as tg:       # 3.11+
            for i in range(3):
                tg.create_task(fail(i))
    except* ValueError as eg:
        for exc in eg.exceptions:
            print("caught", exc)

asyncio.run(main())
```

Libraries that predate 3.11 offer the `exceptiongroup` backport package. Concurrency details are in file 12.

---

## 8. Context Managers for Cleanup

A resource that must be released (file, lock, DB connection, transaction, temp dir) belongs in a **context manager** so cleanup happens even when errors occur. `with` is syntactic sugar for `try/finally`:

```python
with open("x.txt") as f:
    data = f.read()

# roughly equals
f = open("x.txt")
try:
    data = f.read()
finally:
    f.close()
```

### Writing one for error-aware cleanup

```python
from contextlib import contextmanager

@contextmanager
def transaction(conn):
    try:
        yield conn
    except Exception:
        conn.rollback()       # undo on any error
        raise                 # never swallow the exception silently
    else:
        conn.commit()
```

```python
with transaction(conn) as c:
    c.execute("INSERT ...")
```

### The protocol

A class-based version implements `__enter__` and `__exit__(self, exc_type, exc, tb)`. If `__exit__` returns a true value, the exception is suppressed; return `None`/`False` to let it propagate. `contextlib.suppress` is the readable way to ignore specific errors:

```python
from contextlib import suppress
import os

with suppress(FileNotFoundError):
    os.remove("maybe.tmp")
```

`contextlib.closing`, `ExitStack`, `redirect_stdout` and async context managers are covered in file 10.

---

## 9. assert

```python
def average(xs):
    assert len(xs) > 0, "average() needs at least one value"
    return sum(xs) / len(xs)
```

`assert cond, message` raises `AssertionError(message)` when `cond` is false. Verified: `assert 1==2, "math"` raises with message `math`.

Critical caveat: **assertions are removed when Python runs with `-O`** (optimized mode, or `PYTHONOPTIMIZE`). So:

- Use `assert` for **internal invariants** and "this can never happen" checks during development and in tests.
- Never use it to validate user input, permissions or anything that must hold in production; raise a real exception.
- Never write `assert (cond, "msg")` (a non-empty tuple is always true; Python warns with `SyntaxWarning`).
- Do not put side effects inside an assert expression.

```python
# wrong: disappears under -O
assert user.is_admin, "forbidden"

# right
if not user.is_admin:
    raise PermissionDenied("admin only")
```

In pytest, plain `assert` is the testing idiom and pytest rewrites it to show helpful diffs.

---

## 10. Tracebacks and Reading Them

A traceback lists the call stack from the **oldest call at the top to the failure at the bottom**. Read it from the bottom up: the last line is the exception type and message, the frame above it is where it happened.

```
Traceback (most recent call last):
  File "app.py", line 12, in <module>
    main()
  File "app.py", line 8, in main
    result = compute(items)
  File "app.py", line 4, in compute
    return total / len(items)
           ~~~~~~^~~~~~~~~~~~
ZeroDivisionError: division by zero
```

The `~~~^^^` markers (3.11+) point at the failing sub-expression. For chained exceptions several blocks are printed with the connecting sentence between them.

### Working with tracebacks in code

```python
import traceback, sys

try:
    risky()
except Exception as e:
    text = traceback.format_exc()              # full traceback as a string
    traceback.print_exc()                      # to stderr
    tb_lines = traceback.format_exception(e)   # 3.10+ accepts just the exception
    exc_type, exc, tb = sys.exc_info()         # (type, value, traceback)
    frame_summary = traceback.extract_tb(tb)   # list of FrameSummary (file, line, name)
```

`traceback.format_exception(type, value, tb)` is the older three-argument form.

### Uncaught exceptions hook

```python
import sys, logging

def handle_uncaught(exc_type, exc, tb):
    if issubclass(exc_type, KeyboardInterrupt):
        sys.__excepthook__(exc_type, exc, tb)
        return
    logging.critical("uncaught exception", exc_info=(exc_type, exc, tb))

sys.excepthook = handle_uncaught
```

For threads use `threading.excepthook`; for asyncio use `loop.set_exception_handler`.

### Gotchas

- Holding `e.__traceback__` keeps all frames and their local variables alive, which can bloat memory or leak secrets into logs. Do not store tracebacks long term; format them to strings.
- `RecursionError` happens at about 1000 frames by default (`sys.getrecursionlimit()`). Convert deep recursion to loops.
- Exceptions raised in threads do not stop the main thread; they are printed (via `threading.excepthook`) and the thread dies. Capture them with futures (`future.result()` re-raises).

---

## 11. Debugging with pdb and breakpoint()

`print` debugging works, but a debugger lets you inspect state interactively.

### breakpoint()

Since Python 3.7, calling `breakpoint()` drops you into the debugger at that line:

```python
def compute(items):
    total = sum(items)
    breakpoint()            # execution pauses here, prompt (Pdb) appears
    return total / len(items)
```

`breakpoint()` calls `sys.breakpointhook()`, whose behavior is controlled by the `PYTHONBREAKPOINT` environment variable: `PYTHONBREAKPOINT=0` disables all breakpoints (handy in CI and production), and `PYTHONBREAKPOINT=ipdb.set_trace` uses another debugger.

### Running under the debugger

```bash
python -m pdb script.py         # start, break on first line
python -m pdb -c continue script.py   # run, and stop on an uncaught exception (post-mortem)
```

Post-mortem after catching an exception in code: `import pdb; pdb.post_mortem()` inside `except`.

### Essential pdb commands

| Command | Meaning |
|---|---|
| `n` (next) | run current line, step over calls |
| `s` (step) | step into a call |
| `r` (return) | run until the current function returns |
| `c` (continue) | run until next breakpoint |
| `l` / `ll` | list source around / of whole function |
| `p expr` / `pp expr` | print / pretty-print an expression |
| `w` (where) | show the stack |
| `u` / `d` | move up/down the stack |
| `b 42` / `b file.py:42` | set breakpoint; `b` alone lists them; `cl` clears |
| `tbreak` | one-time breakpoint |
| `condition 1 x > 5` | make breakpoint 1 conditional |
| `display expr` | show an expression after each stop |
| `interact` | open a Python REPL with the current scope |
| `q` | quit |
| `!stmt` | execute a statement (for names that clash with commands) |

### Other tools

- IDE debuggers (VS Code, PyCharm) provide breakpoints with a UI; they use `debugpy` or pydevd under the hood.
- `python -X dev` turns on extra runtime checks (resource warnings, asyncio debug).
- `python -X faulthandler` or `faulthandler.enable()` prints a traceback when the interpreter crashes (segfault in a C extension, deadlock with `dump_traceback_later`).
- `pytest --pdb` drops into pdb on test failure; `pytest -x --lf` reruns last failures.
- `icecream` (`ic(x)`) and `rich.traceback.install()` give nicer print-style output and tracebacks.
- Never leave `breakpoint()` in code that reaches production: a web worker would hang waiting for input.

---

## 12. The logging Module: Core Concepts

`print()` is fine for scripts. Applications need **logging**: levels, timestamps, destinations (console, file, collectors), filtering per module, and tracebacks, all configurable without editing the code that emits messages.

### Levels

| Level | Number | Use for |
|---|---|---|
| `DEBUG` | 10 | Detailed diagnostics for developers |
| `INFO` | 20 | Normal milestones (server started, job finished) |
| `WARNING` | 30 | Something unexpected, the program still works (default threshold) |
| `ERROR` | 40 | An operation failed |
| `CRITICAL` | 50 | The program may not be able to continue |

`logging.getLevelName(30)` returns `'WARNING'` (verified). Messages below the configured threshold are dropped. The root logger's default level is `WARNING`, so plain `logging.info("x")` prints nothing until you configure it.

### The four building blocks

```
 your code
    |  logger.info("msg")
    v
 Logger  (named, hierarchical; level check, filters)
    v   creates a LogRecord
 Handler (where it goes: console, file, HTTP, syslog; own level + filters)
    v
 Formatter (how it looks: text or JSON)
```

- **Logger**: what your code talks to; obtained by name.
- **LogRecord**: the event object (message, level, time, module, line, exception info, `extra` fields).
- **Handler**: sends records somewhere.
- **Formatter**: turns a record into text.
- **Filter**: accepts or rejects records, or adds attributes to them.

### Quick start

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)-8s %(name)s: %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
)
logging.info("server started")
```

`basicConfig` only works once, and only if the root logger has no handlers yet (use `force=True` to reconfigure, 3.8+). It is for scripts; real apps use `dictConfig` (section 14).

### Use one logger per module

```python
# myapp/users.py
import logging
logger = logging.getLogger(__name__)      # name == "myapp.users"

def create(name):
    logger.info("creating user %s", name)
    ...
```

Logger names form a hierarchy by dots: `myapp.users` is a child of `myapp`, which is a child of the root. A record handled by `myapp.users` **propagates** up to its ancestors' handlers (unless `propagate=False`). This is why libraries should only create loggers with `getLogger(__name__)` and never configure handlers; the application configures the root or its top-level logger once. Verified: `logging.getLogger("app.users").parent.name` is `app`.

### Lazy formatting

```python
logger.info("user %s logged in from %s", user_id, ip)      # preferred: formatting only if emitted
logger.info(f"user {user_id} logged in from {ip}")          # always formats, even if INFO is off
```

Lazy `%s` args also let log collectors group identical messages. Use f-strings only for cheap values, or guard expensive ones with `if logger.isEnabledFor(logging.DEBUG):`.

### Logging exceptions

```python
try:
    process()
except Exception:
    logger.exception("processing failed")             # ERROR level + traceback, call inside except
    # same as logger.error("...", exc_info=True)
```

`logger.exception` outside an `except` block prints `NoneType: None`. To log without traceback at another level: `logger.warning("x", exc_info=True)`. Also `stack_info=True` adds the current stack.

### Never use the root logger in libraries and avoid `print` in services

`logging.info(...)` (module-level function) uses the root logger. Prefer `logger = logging.getLogger(__name__)` so you can filter by module.

### Security: log injection and secrets

- Never log passwords, tokens, full card numbers, or personal data. Redact them with a filter.
- User input can contain newlines that forge log lines. Structured (JSON) logs avoid that; otherwise use `%r` for untrusted strings.

---

## 13. Handlers, Formatters and Filters

### Common handlers

| Handler | Destination |
|---|---|
| `StreamHandler` | `sys.stderr` (default) or any stream such as `sys.stdout` |
| `FileHandler` | a file |
| `RotatingFileHandler` | file with size-based rotation (`maxBytes`, `backupCount`) |
| `TimedRotatingFileHandler` | rotation by time (`when="midnight"`) |
| `WatchedFileHandler` | reopens if an external tool (logrotate) rotated the file |
| `SysLogHandler` | syslog |
| `SMTPHandler` | email (rarely a good idea) |
| `HTTPHandler` | HTTP endpoint |
| `QueueHandler` + `QueueListener` | send to a queue; a background thread does the slow I/O |
| `NullHandler` | does nothing; libraries add it to avoid "no handlers" warnings |

In containers and twelve-factor apps, log to **stdout** and let the platform collect it, rather than writing files.

```python
import logging, sys
from logging.handlers import RotatingFileHandler

logger = logging.getLogger("myapp")
logger.setLevel(logging.DEBUG)

console = logging.StreamHandler(sys.stdout)
console.setLevel(logging.INFO)                      # handler level filters again

file = RotatingFileHandler("app.log", maxBytes=5_000_000, backupCount=3, encoding="utf-8")
file.setLevel(logging.DEBUG)

fmt = logging.Formatter("%(asctime)s %(levelname)s [%(name)s] %(message)s")
console.setFormatter(fmt)
file.setFormatter(fmt)

logger.addHandler(console)
logger.addHandler(file)
logger.propagate = False        # do not also send to root handlers (avoids duplicate lines)
```

A record passes **two** level checks: the logger's level, then each handler's level. A very common bug is setting a handler to `DEBUG` while the logger is still at `WARNING`.

### Formatter fields

`%(asctime)s`, `%(levelname)s`, `%(name)s` (logger), `%(message)s`, `%(module)s`, `%(funcName)s`, `%(lineno)d`, `%(pathname)s`, `%(process)d`, `%(thread)d`, `%(threadName)s`, `%(taskName)s` (3.12+). Use `style="{"` for brace formatting: `logging.Formatter("{asctime} {message}", style="{")`. Set `formatter.converter = time.gmtime` to log in UTC.

### Filters and extra context

```python
import logging

class RedactSecrets(logging.Filter):
    def filter(self, record: logging.LogRecord) -> bool:
        record.msg = str(record.msg).replace("hunter2", "***")
        return True                                    # False drops the record

class RequestIdFilter(logging.Filter):
    def filter(self, record):
        record.request_id = current_request_id.get("-")   # a contextvar, see file 13
        return True

handler.addFilter(RequestIdFilter())
```

Per-call extra fields:

```python
logger.info("order placed", extra={"order_id": 42, "user_id": 7})
# the record gets attributes record.order_id and record.user_id
# %(order_id)s works in the format string; extra keys must not clash with LogRecord attributes
```

`logging.LoggerAdapter` binds context once: `log = logging.LoggerAdapter(logger, {"tenant": "acme"})`. `logging.setLogRecordFactory` can add attributes to every record.

### Non-blocking logging

A slow handler (network, disk) blocks the thread that logs. Use a queue:

```python
import logging, queue
from logging.handlers import QueueHandler, QueueListener

q = queue.SimpleQueue()
root = logging.getLogger()
root.addHandler(QueueHandler(q))
listener = QueueListener(q, logging.StreamHandler(), respect_handler_level=True)
listener.start()
# ... at shutdown:
listener.stop()
```

(Python 3.12 can configure this declaratively with `dictConfig`, via a `QueueHandler` entry whose `handlers` key names the target handlers.)

---

## 14. Configuring Logging with dictConfig

`logging.config.dictConfig` takes one dictionary describing formatters, handlers, filters and loggers. It is the standard for applications and is what Django, Uvicorn and Gunicorn use.

```python
import logging.config

LOGGING = {
    "version": 1,                              # required, always 1
    "disable_existing_loggers": False,         # keep loggers created before this call (important!)
    "formatters": {
        "simple": {"format": "%(levelname)s %(name)s: %(message)s"},
        "verbose": {
            "format": "%(asctime)s %(levelname)s %(name)s %(module)s:%(lineno)d %(message)s",
        },
    },
    "filters": {
        "request_id": {"()": "myapp.logging_utils.RequestIdFilter"},   # "()" = factory
    },
    "handlers": {
        "console": {
            "class": "logging.StreamHandler",
            "stream": "ext://sys.stdout",     # "ext://" resolves an external object
            "formatter": "simple",
            "level": "INFO",
        },
        "file": {
            "class": "logging.handlers.RotatingFileHandler",
            "filename": "app.log",
            "maxBytes": 5_000_000,
            "backupCount": 3,
            "formatter": "verbose",
            "encoding": "utf-8",
        },
    },
    "loggers": {
        "myapp": {"level": "DEBUG", "handlers": ["console", "file"], "propagate": False},
        "sqlalchemy.engine": {"level": "WARNING"},      # quiet noisy libraries
        "uvicorn.access": {"level": "INFO"},
    },
    "root": {"level": "WARNING", "handlers": ["console"]},
}

logging.config.dictConfig(LOGGING)
```

Verified run (a smaller config with a custom formatter class, `propagate: False`, logger `app` at INFO) produced these lines:

```
{"level": "INFO", "logger": "app", "msg": "hi x"}
```

and a `DEBUG` call on the same logger was correctly suppressed.

Key points:

- `"version": 1` is mandatory.
- `"disable_existing_loggers": True` is the **default** and silently disables every logger created before the call (including ones in imported modules). Almost always set it to `False`.
- A `"()"` key means "call this factory/class" instead of a standard class; other keys become keyword arguments.
- Loggers inherit level and handlers from ancestors. Prefer configuring a top-level package logger (`myapp`) and the root rather than every module.
- Load from files: `fileConfig` (INI format, legacy) or load YAML/JSON/TOML into a dict and call `dictConfig`.
- Choose configuration per environment: console + `DEBUG` in development, JSON to stdout + `INFO` in production, selected via an environment variable such as `LOG_LEVEL`.
- Configure logging **once**, at application start, before creating the app. Under Gunicorn/Uvicorn with several workers each process configures its own logging; do not have many processes write to the same file (use stdout or a `QueueHandler`/socket collector).

### Set noisy third-party loggers

```python
logging.getLogger("httpx").setLevel(logging.WARNING)
logging.getLogger("urllib3").setLevel(logging.WARNING)
```

---

## 15. Structured JSON Logs

Plain text lines are hard to query. Log aggregators (Elasticsearch/Loki/Datadog/CloudWatch) work best with **one JSON object per line** so you can filter by `user_id` or `request_id`.

### A minimal JSON formatter

```python
import json, logging
from datetime import datetime, timezone

class JsonFormatter(logging.Formatter):
    RESERVED = set(vars(logging.makeLogRecord({})))      # standard LogRecord attribute names

    def format(self, record: logging.LogRecord) -> str:
        payload = {
            "ts": datetime.fromtimestamp(record.created, timezone.utc).isoformat(),
            "level": record.levelname,
            "logger": record.name,
            "msg": record.getMessage(),
        }
        for key, value in record.__dict__.items():         # fields from extra={...}
            if key not in self.RESERVED and key not in payload:
                payload[key] = value
        if record.exc_info:
            payload["exc"] = self.formatException(record.exc_info)
        return json.dumps(payload, default=str)            # default=str: never crash while logging
```

Verified output for a similar formatter:

```
{"level": "INFO", "logger": "app", "msg": "hi x"}
{"level": "ERROR", "logger": "app", "msg": "boom", "exc": "ZeroDivisionError: division by zero"}
```

Hook it up with dictConfig: `"formatters": {"json": {"()": "myapp.logging_utils.JsonFormatter"}}`.

### Libraries

| Library | Idea |
|---|---|
| `python-json-logger` | Drop-in JSON formatter for stdlib logging |
| `structlog` | Structured logging with bound context and processors; integrates with stdlib |
| `loguru` | Simpler API, its own sinks; can serialize to JSON |
| `opentelemetry` | Adds trace ids to logs for distributed tracing |

With `structlog` you write `log.info("order_placed", order_id=42, user_id=7)` and context (like `request_id`) is bound once per request and attached to every line.

### What to include

Timestamp (UTC), level, logger name, message, a **request/correlation id**, user id (not PII beyond that), service name and version, environment, exception with stack. Keep message text constant and put variables in fields so you can aggregate (`"order_placed"` rather than `"order 42 placed"`).

---

## 16. Logging in Web Applications

### Request ids with contextvars

Use `contextvars` (file 13) so every log line in a request carries the same id, even across `await` boundaries and threads started by the framework:

```python
import contextvars, logging, uuid

request_id_var: contextvars.ContextVar[str] = contextvars.ContextVar("request_id", default="-")

class RequestIdFilter(logging.Filter):
    def filter(self, record):
        record.request_id = request_id_var.get()
        return True
```

FastAPI/Starlette middleware:

```python
import time, logging
from fastapi import FastAPI, Request

app = FastAPI()
logger = logging.getLogger("myapp.http")

@app.middleware("http")
async def access_log(request: Request, call_next):
    rid = request.headers.get("x-request-id") or uuid.uuid4().hex
    token = request_id_var.set(rid)
    start = time.perf_counter()
    try:
        response = await call_next(request)
    except Exception:
        logger.exception("unhandled error", extra={"path": request.url.path})
        raise
    finally:
        request_id_var.reset(token)
    ms = (time.perf_counter() - start) * 1000
    logger.info("request", extra={"method": request.method, "path": request.url.path,
                                  "status": response.status_code, "ms": round(ms, 1)})
    response.headers["x-request-id"] = rid
    return response
```

(Unverified locally; shows the shape. The `finally` here runs before the final log, so read `rid` separately if you need it later.)

### Framework specifics

| Framework | Logging notes |
|---|---|
| Django | `LOGGING` setting is a `dictConfig`; default logger names include `django.request` (5xx errors) and `django.db.backends` (SQL at DEBUG) |
| Flask | `app.logger` is a regular logger named after the app; configure with `dictConfig` before creating the app |
| FastAPI/Uvicorn | Uvicorn has `uvicorn`, `uvicorn.error`, `uvicorn.access` loggers; pass `--log-config` or `log_config=` |
| Gunicorn | `--access-logfile -` and `--error-logfile -` send logs to stdout/stderr; `logconfig_dict` for dictConfig |
| Celery | configure via `worker_hijack_root_logger=False` and your own dictConfig |

### Practices

- Log to stdout/stderr, one line per event, JSON in production.
- Log at **boundaries**: request in/out, external calls (with duration and status), job start/finish, retries, and every unexpected exception with its traceback **once** (do not log and also re-raise at each layer, or one error appears ten times).
- Levels: `INFO` for business events, `WARNING` for recoverable surprises (retry, deprecated usage, 4xx abuse), `ERROR` for failed operations, avoid `CRITICAL` unless the process cannot continue.
- Do not log request bodies wholesale; redact `Authorization`, cookies, passwords, tokens.
- Sample or lower the level for chatty paths (health checks).
- Pair logs with metrics (Prometheus) and traces (OpenTelemetry), and an error tracker such as Sentry (`sentry-sdk`) that groups exceptions and captures context. Sentry hooks into the logging module: `logger.error` and `logger.exception` become events.
- Tests: use pytest's `caplog` fixture to assert on log output.

---

## 17. The warnings Module

Warnings signal problems that are not (yet) errors: deprecated APIs, risky behavior. They are not exceptions by default and are shown once per location.

```python
import warnings

def old_api():
    warnings.warn("old_api() is deprecated, use new_api()", DeprecationWarning, stacklevel=2)
```

`stacklevel=2` blames the **caller's** line, which is what users need. Verified: capturing with `warnings.catch_warnings(record=True)` and `simplefilter("always")` gave category `DeprecationWarning` and the message text.

| Category | Meaning | Shown by default? |
|---|---|---|
| `DeprecationWarning` | Feature will be removed; for developers | Only when triggered in `__main__` (and always in test runners such as pytest) |
| `FutureWarning` | Deprecation aimed at end users | Yes |
| `UserWarning` | Default category | Yes |
| `RuntimeWarning` | Dubious runtime behavior | Yes |
| `ResourceWarning` | Unclosed files/sockets | No (enable with `-X dev` or `-W default`) |
| `SyntaxWarning` | Dubious syntax | Yes |

Python 3.13 added `warnings.deprecated` decorator (PEP 702) for marking functions and classes deprecated in a way type checkers also understand (unverified locally):

```python
from warnings import deprecated      # 3.13+

@deprecated("use new_api() instead")
def old_api(): ...
```

### Controlling warnings

```python
warnings.simplefilter("error")                              # turn all warnings into exceptions
warnings.filterwarnings("ignore", category=DeprecationWarning, module="somelib")
with warnings.catch_warnings():
    warnings.simplefilter("ignore")
    legacy_call()
```

Command line: `python -W error::DeprecationWarning app.py`, or the `PYTHONWARNINGS` environment variable. In pytest set `filterwarnings = ["error"]` in config so deprecations fail your CI early, then fix them before the library upgrade breaks you. `logging.captureWarnings(True)` routes warnings into the logging system (logger `py.warnings`).

---

## 18. Error-Handling Strategy for APIs

Good API error handling is a design, not scattered try/except blocks.

### Principles

1. **Raise domain exceptions deep, translate once at the edge.** Business code raises `NotFoundError`, `ConflictError`; a single handler turns them into HTTP responses.
2. **Distinguish expected from unexpected errors.** Expected (validation, not found, conflict, auth) become 4xx with a helpful body. Unexpected (bugs, DB down) become 500 with a generic message, full details in logs/Sentry only.
3. **Never leak internals**: no stack traces, SQL, file paths or secrets in responses (`DEBUG=False` in production).
4. **Use a consistent error format**, ideally RFC 9457 "problem details" (`application/problem+json`) or a simple stable shape.
5. **Make errors machine-readable**: stable `code` strings so clients do not parse messages.
6. **Include a correlation id** in the response so users can quote it and you can find the logs.
7. **Fail fast on startup** for missing configuration.
8. **Retry only what is safe**: idempotent operations and transient errors, with backoff (file 10).

### Status code guide

| Situation | Status |
|---|---|
| Malformed request / validation failure | 400 or 422 |
| Not authenticated | 401 |
| Authenticated but not allowed | 403 |
| Resource missing | 404 |
| State conflict / duplicate | 409 |
| Too many requests | 429 (with `Retry-After`) |
| Bug or unhandled error | 500 |
| Upstream dependency failed | 502 / 503 / 504 |

### A complete FastAPI example (unverified locally)

```python
import logging
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

logger = logging.getLogger("myapp.errors")
app = FastAPI()

class AppError(Exception):
    status_code = 500
    code = "internal_error"
    def __init__(self, message: str = "", **detail):
        super().__init__(message or self.code)
        self.message, self.detail = message or self.code, detail

class NotFoundError(AppError):
    status_code, code = 404, "not_found"

@app.exception_handler(AppError)
async def app_error_handler(request: Request, exc: AppError):
    return JSONResponse(
        status_code=exc.status_code,
        content={"error": {"code": exc.code, "message": exc.message, "detail": exc.detail}},
    )

@app.exception_handler(Exception)
async def unhandled(request: Request, exc: Exception):
    logger.exception("unhandled error on %s %s", request.method, request.url.path)
    return JSONResponse(status_code=500,
                        content={"error": {"code": "internal_error", "message": "Something went wrong"}})

@app.get("/users/{user_id}")
async def get_user(user_id: int):
    user = await repo.get(user_id)
    if user is None:
        raise NotFoundError(f"user {user_id} not found", id=user_id)
    return user
```

Equivalents: Flask uses `@app.errorhandler(AppError)`; Django uses middleware or a custom exception handler in Django REST Framework (`EXCEPTION_HANDLER` setting). FastAPI also provides `HTTPException` for quick cases and `RequestValidationError` handlers for Pydantic failures.

### Resilience patterns for calls to other services

- **Timeouts** on every network call (`httpx.get(url, timeout=5)`); the default is often infinite or long.
- **Retries with exponential backoff and jitter** for transient failures (library `tenacity`).
- **Circuit breaker** to stop hammering a failing dependency.
- **Idempotency keys** for POSTs that retry.
- **Graceful degradation**: serve cached or partial data when a non-critical dependency fails.
- **Transactions**: wrap multi-step database changes so a failure rolls everything back (`with transaction(conn)`, section 8).

### Common mistakes

| Mistake | Better |
|---|---|
| Returning 200 with `{"error": ...}` | Use the proper status code |
| Catch-all `except Exception` in every endpoint | One global handler |
| Logging the same exception at every layer | Log once, at the boundary that handles it |
| Exposing `str(e)` from the database to clients | Generic message plus log |
| Swallowing errors in background tasks | Log and alert; background failures are invisible otherwise |

---

## Quick Cheat Sheet

```python
try:
    ...
except (KeyError, ValueError) as e:
    ...
except OSError:
    raise
else:
    ...                    # only if no exception
finally:
    ...                    # always

raise ValueError("msg")
raise AppError("translated") from original      # explicit cause
raise AppError("hide cause") from None
e.add_note("context")                           # 3.11

try: ...
except* ValueError as eg: ...                   # 3.11 exception groups

assert cond, "message"                           # stripped by -O: not for validation
breakpoint()                                     # PYTHONBREAKPOINT=0 disables

import logging
logger = logging.getLogger(__name__)
logger.info("x=%s", x)
logger.exception("failed")                       # inside except; includes traceback
logging.config.dictConfig({"version": 1, "disable_existing_loggers": False, ...})

warnings.warn("msg", DeprecationWarning, stacklevel=2)
```

| Topic | Remember |
|---|---|
| Catch | most specific class; `Exception` only at boundaries |
| Never | bare `except:`, `except: pass`, `return` in `finally` |
| Chain | `raise X from e` to keep the cause |
| Logging levels | DEBUG 10, INFO 20, WARNING 30, ERROR 40, CRITICAL 50 |
| Two level checks | logger level, then handler level |
| `propagate` | child records also go to parent handlers (duplicates if both configured) |
| dictConfig | `version: 1`, `disable_existing_loggers: False` |
| API errors | domain exceptions deep, one translation layer, no internals leaked |

---

## Practice Questions

**1. Why is a bare `except:` considered dangerous?**

<details><summary>Answer</summary>

It catches `BaseException`, including `KeyboardInterrupt`, `SystemExit` and `asyncio.CancelledError`, so Ctrl+C or shutdown requests are swallowed and the program cannot be stopped normally. It also hides programming errors. Use `except Exception:` at most, and prefer specific exception classes.
</details>

**2. What is the purpose of the `else` clause in a try statement?**

<details><summary>Answer</summary>

The `else` block runs only when the `try` block finished without raising. It keeps the `try` body limited to the code that might fail, so exceptions raised by the follow-up code are not accidentally caught by the preceding `except` clauses.
</details>

**3. What does this print, and why?**

```python
def f():
    try:
        return "try"
    finally:
        print("cleanup")
print(f())
```

<details><summary>Answer</summary>

It prints `cleanup` and then `try`. The `finally` block runs before the function actually returns, even though the `return` statement was already reached. (Verified locally.)
</details>

**4. What is the difference between `raise New() from e`, `raise New()` inside an except block, and `raise New() from None`?**

<details><summary>Answer</summary>

`from e` sets `__cause__` to `e` and the traceback says the first exception was "the direct cause" of the second. A plain `raise` inside a handler sets `__context__` implicitly and the traceback says "during handling of the above exception, another exception occurred" (typically signalling an accidental error). `from None` sets `__suppress_context__` so the original exception is hidden from the traceback.
</details>

**5. How does `except*` differ from `except`?**

<details><summary>Answer</summary>

`except*` (Python 3.11) handles `ExceptionGroup`s by matching exceptions inside the group by type. Each `except*` clause receives a sub-group containing only the matching exceptions, several clauses can run for one group, and unhandled exceptions are re-raised in a new group afterwards. It cannot be mixed with plain `except` in one `try`, and `return`/`break`/`continue` are not allowed in its body. It exists mainly for `asyncio.TaskGroup` and other concurrent failures.
</details>

**6. Why should you not use `assert` to validate user input?**

<details><summary>Answer</summary>

Assertions are removed when Python runs with `-O`/`PYTHONOPTIMIZE`, so the check would silently vanish in optimized production deployments. Asserts are for internal invariants and tests. Validate input by raising explicit exceptions such as `ValueError` or a custom validation error.
</details>

**7. A logger is at `WARNING` and its handler at `DEBUG`; you call `logger.info("x")`. Is it emitted?**

<details><summary>Answer</summary>

No. The record must pass the logger's level check first; at `WARNING`, an `INFO` record is discarded before any handler sees it. Both the logger level and the handler level must allow the record. Set the logger level to the lowest level any handler needs and use handler levels to filter further.
</details>

**8. Why do you often see every log line twice, and how do you fix it?**

<details><summary>Answer</summary>

A record handled by a logger propagates to its ancestors' handlers. If both a child logger (e.g. `myapp`) and the root logger have a handler on the same stream, the line is emitted by both. Fix it by configuring handlers in one place only (usually the root) or setting `propagate=False` on the logger that has its own handlers. Calling `basicConfig` or adding handlers repeatedly (for example on every import or request) causes the same duplication.
</details>

**9. What does `"disable_existing_loggers": False` do in `dictConfig`, and why is it usually needed?**

<details><summary>Answer</summary>

With the default `True`, every logger that already exists when `dictConfig` is called and is not named in the config is disabled, so modules imported before configuration go silent. Setting it to `False` keeps those loggers working and lets them propagate to the configured handlers.
</details>

**10. How should an API turn a `NotFoundError` raised deep in the service layer into a response, and what should happen with an unexpected `KeyError` bug?**

<details><summary>Answer</summary>

Register one exception handler for the base application error that maps each domain exception to a status code and a consistent JSON body (`code`, `message`, optional details), so business code only raises domain exceptions. For unexpected exceptions register a catch-all handler that logs the full traceback (with a correlation id) and returns a generic 500 body without internals. Clients can quote the correlation id; operators find the details in logs or Sentry.
</details>
