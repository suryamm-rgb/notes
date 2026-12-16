# Python Modules, Packages and the Standard Library

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Modules](#1-modules)
2. [import Statement Forms](#2-import-statement-forms)
3. [How the Import System Works](#3-how-the-import-system-works)
4. [Packages and __init__.py](#4-packages-and-__init__py)
5. [The __name__ == "__main__" Guard](#5-the-__name__--__main__-guard)
6. [Absolute vs Relative Imports](#6-absolute-vs-relative-imports)
7. [sys.path and Where Python Looks](#7-syspath-and-where-python-looks)
8. [Circular Imports](#8-circular-imports)
9. [Namespace Packages and Running Packages](#9-namespace-packages-and-running-packages)
10. [Installing Third-Party Packages with pip](#10-installing-third-party-packages-with-pip)
11. [Standard Library Tour: System and Files](#11-standard-library-tour-system-and-files)
12. [Standard Library Tour: Dates, Time, Math and Random](#12-standard-library-tour-dates-time-math-and-random)
13. [Standard Library Tour: Data Handling and Functional Tools](#13-standard-library-tour-data-handling-and-functional-tools)
14. [Standard Library Tour: Command Line, Logging and Processes](#14-standard-library-tour-command-line-logging-and-processes)
15. [Standard Library Tour: Security, Identifiers and Hashing](#15-standard-library-tour-security-identifiers-and-hashing)
16. [Standard Library Tour: Networking and Databases](#16-standard-library-tour-networking-and-databases)
17. [Standard Library Tour: Types, Enums and Dataclasses](#17-standard-library-tour-types-enums-and-dataclasses)
18. [Common Mistakes and Gotchas](#18-common-mistakes-and-gotchas)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. Modules

A **module** is a single Python file (`.py`) whose top-level names (functions, classes, variables) can be reused by other files. The module name is the filename without `.py`.

```python
# mathutils.py
PI = 3.14159

def circle_area(r):
    return PI * r * r
```

```python
# main.py
import mathutils

print(mathutils.circle_area(2))   # 12.56636
```

Facts:

- Importing runs the module's top-level code **once** and caches the resulting module object in `sys.modules`. Later imports reuse it.
- A module has its own namespace, so `mathutils.PI` and your own `PI` do not collide.
- Module-level state is effectively a singleton, which is how simple "global config" objects work (and why they need care in tests).
- Built-in, standard-library and third-party modules all use the same import mechanism.
- Inspect a module: `dir(mathutils)`, `mathutils.__file__`, `mathutils.__name__`, `help(mathutils)`.

---

## 2. import Statement Forms

```python
import math                       # use as math.sqrt(...)
import math as m                  # alias
from math import sqrt, pi         # bring names in directly
from math import sqrt as root
from math import *                # avoid: pollutes namespace, hides origins
import os.path                    # submodule
from collections import abc
```

| Form | Pros | Cons |
|---|---|---|
| `import x` | Clear origin (`x.func`) | Slightly longer |
| `from x import y` | Short names | Name collisions, harder to patch in tests |
| `from x import *` | Quick in the REPL | Unclear origin, controlled only by `__all__` |

Conventions: standard aliases (`import numpy as np`, `import pandas as pd`), imports at the top of the file, grouped as standard library, third party, local, separated by blank lines (tools such as `ruff` or `isort` sort them). Lazy imports inside functions are fine for heavy or optional dependencies, or to dodge circular imports.

```python
def load_model():
    import torch          # imported only when needed
    return torch.load("m.pt")
```

Dynamic import by name (plugin systems):

```python
import importlib
mod = importlib.import_module("json")
print(mod.__name__)       # json
```

`importlib.reload(mod)` re-executes a module (development only).

---

## 3. How the Import System Works

For `import foo`:

```
1. Look in sys.modules["foo"]            -> if present, return it (cache hit)
2. Ask each finder in sys.meta_path:
     built-in modules, frozen modules, then the path-based finder
3. The path-based finder searches each entry of sys.path for
     foo/ (package), foo.py, foo.so/.pyd (compiled extension), etc.
4. Create the module object, execute its code in the module namespace
5. Store it in sys.modules and bind the name in the importer
```

Check what happens:

```python
import sys, json
print(sys.modules["json"] is json)    # True   (real output)
print(json.__file__)                  # .../lib/python3.x/json/__init__.py
```

Compiled bytecode is cached in `__pycache__/` (see the introduction note). Because modules are cached, **editing a module does not affect a running program** unless you reload it or restart.

Python 3.11+ also has frozen core modules for faster startup, and 3.12 added per-interpreter state; none of this changes how you write imports.

---

## 4. Packages and __init__.py

A **package** is a directory of modules. It lets you organise code in a hierarchy with dotted names.

```
myapp/
  __init__.py
  config.py
  models/
    __init__.py
    user.py
    order.py
  utils/
    __init__.py
    text.py
```

```python
import myapp.config
from myapp.models.user import User
from myapp.utils import text
```

`__init__.py`:

- Marks the directory as a regular package (since Python 3.3 it is optional; without it you get a **namespace package**, section 9).
- Runs when the package is first imported. It can be empty, or expose a public API:

```python
# myapp/models/__init__.py
from .user import User
from .order import Order

__all__ = ["User", "Order"]       # what `from myapp.models import *` exports
```

Then callers write `from myapp.models import User` instead of knowing the file layout.

Guidelines:

- Keep `__init__.py` light: heavy imports or side effects there slow every import of the package and cause circular imports.
- `__all__` documents the public API and controls `import *`.
- Package metadata like `__version__` is often defined in `__init__.py`.
- A module and a package cannot share a name at the same level.

---

## 5. The __name__ == "__main__" Guard

Every module has a `__name__`. When a file is **run** directly, `__name__` is `"__main__"`; when it is **imported**, `__name__` is the module's dotted name.

```python
# tool.py
def main():
    print("running main")

print("module name:", __name__)

if __name__ == "__main__":
    main()
```

```text
$ python tool.py
module name: __main__
running main

>>> import tool
module name: tool        # main() is not called
```

Real check on the local interpreter: running `python3 -c "print(__name__)"` prints `__main__`.

Use the guard so a file can be both a reusable module and a script, and so test runners and `multiprocessing` can import it safely (on macOS and Windows `multiprocessing` re-imports the main module; unguarded top-level code would spawn processes recursively).

For packages, add `__main__.py` so `python -m myapp` works:

```python
# myapp/__main__.py
from .cli import main
main()
```

Packaging tools can also expose console scripts via `pyproject.toml` (`[project.scripts] myapp = "myapp.cli:main"`).

---

## 6. Absolute vs Relative Imports

**Absolute** imports start from a top-level package that is on `sys.path`. They are the recommended default (PEP 8).

```python
# in myapp/services/billing.py
from myapp.models.user import User
from myapp.utils.text import slugify
```

**Relative** imports are written with dots and are resolved against the current package:

```python
from . import helpers            # same package
from .helpers import clean       # module in the same package
from .. import config            # parent package
from ..models.user import User   # sibling package
```

| Dots | Meaning |
|---|---|
| `.` | Current package |
| `..` | Parent package |
| `...` | Grandparent |

Rules and gotchas:

- Relative imports only work **inside packages**. Running such a file as a script (`python myapp/services/billing.py`) fails with `ImportError: attempted relative import with no known parent package`. Run it as a module instead: `python -m myapp.services.billing` from the project root.
- Absolute imports are easier to read and refactor-proof for moves between sibling modules; relative imports keep a package self-contained if it is renamed.
- Never use implicit relative imports (`import helpers` meaning a sibling file); that was Python 2 behaviour.
- Mixing the two styles in one project is OK, but pick one convention per team.

---

## 7. sys.path and Where Python Looks

`sys.path` is the list of directories searched for imports, in order.

```python
import sys
for p in sys.path:
    print(p)
```

It contains, roughly:

1. The directory of the running script (or `""`/the current directory for the REPL and `-c`), or with `python -m` the current working directory.
2. Entries from the `PYTHONPATH` environment variable.
3. The standard library directories.
4. `site-packages` of the active environment (where `pip` installs).
5. Paths added by `.pth` files.

Consequences:

- **Shadowing**: your own `random.py`, `json.py` or `email.py` next to the script wins over the standard library because the script directory comes first. Rename it.
- A venv has its own `site-packages`, so packages installed elsewhere are invisible inside it.
- Python 3.11 added `-P` / `PYTHONSAFEPATH` to stop prepending the script directory to `sys.path`.

Modifying the path at run time is possible but a smell:

```python
import sys
sys.path.insert(0, "/path/to/libs")
```

Better: install your own project in editable mode so it is importable everywhere in the venv.

```bash
python -m pip install -e .
```

Debugging import problems:

```python
import sys, pkgutil
print(sys.executable)
print(__import__("json").__file__)          # which file got imported?
```

```bash
python -v -c "import json"       # trace imports (verbose)
python -X importtime -c "import json"   # time spent on each import
```

---

## 8. Circular Imports

A circular import happens when A imports B and B imports A (directly or through a chain).

```python
# a.py
import b
def fa(): return b.fb()

# b.py
import a
def fb(): return a.fa()
```

With `from a import fa` forms you often get `ImportError: cannot import name 'fa' from partially initialized module 'a'`, because `a` has not finished executing when `b` asks for its names.

Fixes, best first:

1. **Restructure**: move the shared code into a third module that both import (dependency should point one way).
2. **Import the module, not the name**, and use `a.fa()` at call time rather than at import time (as above, which works).
3. **Import inside the function** that needs it (lazy import).
4. For type hints only, import under `TYPE_CHECKING`:

```python
from __future__ import annotations
from typing import TYPE_CHECKING

if TYPE_CHECKING:
    from myapp.models.order import Order      # not executed at run time

class User:
    def latest_order(self) -> Order: ...
```

In web projects this appears between models and services or between Flask blueprints and the app object. The usual cure is an app factory (`create_app()`) plus extensions created in a separate module.

---

## 9. Namespace Packages and Running Packages

A directory **without** `__init__.py` can still be imported as a **namespace package** (PEP 420). Several directories on `sys.path` that share the same name are merged into one logical package. Used by large plugin ecosystems (for example `google.cloud.*`, `azure.*`) where different distributions contribute to the same top-level name.

```
site-packages/company/billing/...      # from distribution A, no company/__init__.py
other-site/company/reports/...         # from distribution B

>>> import company.billing, company.reports     # both work
```

For your own application code, prefer regular packages with `__init__.py`: tools, test discovery and type checkers behave more predictably, and an accidental missing `__init__.py` does not silently change semantics.

Related ways to run code:

```bash
python script.py            # run a file
python -m package.module    # run a module by import path (keeps package context)
python -m package           # runs package/__main__.py
python -m http.server       # standard library modules that are programs
python -m zipapp myapp      # build a runnable archive
```

Resources inside packages (templates, data files) should be accessed with `importlib.resources`, not relative file paths:

```python
from importlib import resources
text = resources.files("myapp.templates").joinpath("index.html").read_text(encoding="utf-8")
```

(`resources.files` requires Python 3.9+.)

---

## 10. Installing Third-Party Packages with pip

Third-party packages come from PyPI and are installed into the active environment (use a virtual environment; see the setup note).

```bash
python -m pip install requests
python -m pip install "django>=5,<6"
python -m pip install -r requirements.txt
python -m pip list --outdated
python -m pip show requests
python -m pip uninstall requests
python -m pip install -e .           # your own project in editable mode
python -m pip install --upgrade pip
```

```python
import requests                      # after installation
r = requests.get("https://api.github.com", timeout=10)
print(r.status_code, r.json()["current_user_url"])
```

Notes:

- The **distribution name** (what you `pip install`) can differ from the **import name**: `pillow` -> `PIL`, `beautifulsoup4` -> `bs4`, `python-dateutil` -> `dateutil`, `scikit-learn` -> `sklearn`, `PyYAML` -> `yaml`.
- Prefer wheels (`.whl`, prebuilt) over source builds; use a Python version for which wheels exist.
- Pin versions for applications; use ranges for libraries.
- Audit dependencies: `pip-audit`; check licences.
- Python decides what is importable from `site-packages`; `pip` only copies files there.

The standard library needs no installation. The tour below covers the modules you will use most in backend work. All examples below were run on Python 3.9.6 unless marked otherwise.

---

## 11. Standard Library Tour: System and Files

### sys and os

```python
import sys, os

print(sys.version_info[:3], sys.platform, sys.executable)
print(sys.argv)                       # command-line arguments
sys.exit(1)                           # exit with status (raises SystemExit)

print(os.name)                        # 'posix' or 'nt'
print(os.getcwd())
print(os.environ.get("HOME"))         # environment variables (dict-like)
print(os.getenv("NOPE", "dflt"))      # dflt  (real output)
os.environ["MODE"] = "dev"            # affects this process and children
print(os.path.join("a", "b"))         # a/b
print(os.path.splitext("x.py"))       # ('x', '.py')
os.listdir("."); os.makedirs("a/b", exist_ok=True); os.remove("f.txt"); os.rename("a", "b")
```

Environment variables are the standard way to pass secrets and configuration (12-factor apps): `DATABASE_URL = os.environ["DATABASE_URL"]`. `.env` files are loaded with `python-dotenv` (third-party).

### pathlib: object-oriented paths (preferred over os.path)

```python
from pathlib import Path

p = Path("/a/b/report.tar.gz")
print(p.name, p.stem, p.suffix)       # report.tar.gz report.tar .gz
print(p.suffixes, p.parent)           # ['.tar', '.gz'] /a/b
print(p.parts)                        # ('/', 'a', 'b', 'report.tar.gz')
print(p.parent / "other.txt")         # /a/b/other.txt   (the / operator joins)

base = Path(__file__).resolve().parent         # directory of the current file
cfg = base / "config" / "settings.json"
cfg.parent.mkdir(parents=True, exist_ok=True)
cfg.write_text('{"debug": true}', encoding="utf-8")
print(cfg.read_text(encoding="utf-8"), cfg.exists(), cfg.is_file())
for f in base.glob("**/*.py"):                  # recursive search
    print(f.relative_to(base))
cfg.unlink(missing_ok=True)                     # delete (3.8+)
Path.home(); Path.cwd()
```

### shutil and tempfile

```python
import shutil, tempfile
from pathlib import Path

with tempfile.TemporaryDirectory() as td:       # auto-deleted on exit
    f = Path(td) / "x.txt"
    f.write_text("hi", encoding="utf-8")
    shutil.copy(f, Path(td) / "y.txt")
    print(sorted(p.name for p in Path(td).iterdir()))   # ['x.txt', 'y.txt']

shutil.copytree("src", "dst")
shutil.move("a.txt", "b.txt")
shutil.rmtree("build", ignore_errors=True)      # recursive delete (careful!)
shutil.make_archive("backup", "zip", "data")    # zip a directory
print(shutil.which("python3"))
```

`tempfile.NamedTemporaryFile` and `mkstemp` create secure temporary files (avoid hand-made `/tmp/name`).

### zipfile and csv

```python
import zipfile, csv, io

with zipfile.ZipFile("a.zip", "w") as zf:
    zf.write("x.txt", "x.txt")
with zipfile.ZipFile("a.zip") as zf:
    print(zf.namelist())              # ['x.txt']
    zf.extractall("out")              # validate member names for untrusted archives

buf = io.StringIO()
w = csv.writer(buf)
w.writerow(["a", "b,c"])
print(repr(buf.getvalue()))           # 'a,"b,c"\r\n'   (real output: quoting handled)

print(list(csv.DictReader(io.StringIO("x,y\n1,2\n"))))   # [{'x': '1', 'y': '2'}]

with open("people.csv", newline="", encoding="utf-8") as f:    # newline="" is required
    for row in csv.DictReader(f):
        print(row["name"])
```

CSV values are always strings; convert them yourself. For large analysis use pandas.

---

## 12. Standard Library Tour: Dates, Time, Math and Random

### datetime

```python
from datetime import datetime, date, timedelta, timezone

d = datetime(2024, 5, 17, 14, 30)
print(d.strftime("%A %d %B %Y"))          # Friday 17 May 2024
print(d + timedelta(days=30))             # 2024-06-16 14:30:00
print(d.isoformat())                      # 2024-05-17T14:30:00
print(datetime.strptime("2024-05-17", "%Y-%m-%d").date())    # 2024-05-17
print((date(2024, 12, 25) - date(2024, 5, 17)).days)         # 222
print(d.replace(tzinfo=timezone.utc).isoformat())            # 2024-05-17T14:30:00+00:00
```

Best practices for web apps:

- Store and compute in **UTC** with **timezone-aware** datetimes: `datetime.now(timezone.utc)`. Convert to local time only for display.
- `datetime.utcnow()` returns a *naive* datetime and is deprecated since Python 3.12; use `datetime.now(timezone.utc)`.
- Named zones come from `zoneinfo` (3.9+): `from zoneinfo import ZoneInfo; datetime.now(ZoneInfo("Asia/Kolkata"))`. On Windows install the `tzdata` package.
- `datetime.fromisoformat()` parses ISO 8601 (more formats from 3.11).
- Naive and aware datetimes cannot be compared (`TypeError`).

### time

```python
import time
t0 = time.perf_counter()        # high-resolution timer for measuring durations
time.sleep(0.1)
print(time.perf_counter() - t0)
print(time.time())              # seconds since the Unix epoch (float)
time.monotonic()                # never goes backwards, for timeouts
```

### math and random

```python
import math, random

print(math.sqrt(16), math.ceil(2.1), math.floor(-2.1))   # 4.0 3 -3
print(math.pi, math.gcd(12, 18), math.factorial(5))      # 3.141592653589793 6 120
print(math.hypot(3, 4), math.prod([2, 3]), math.isclose(0.1 + 0.2, 0.3))   # 5.0 6 True
print(math.log(math.e), math.log10(1000), math.inf)

random.seed(42)                       # reproducible sequence (for tests/simulations)
random.random()                       # float in [0, 1)
random.randint(1, 6)                  # inclusive both ends
random.choice(["a", "b", "c"])
random.sample(range(100), 3)          # without replacement
random.shuffle(items)                 # in place
random.choices(["a", "b"], weights=[3, 1], k=5)
```

`random` is **not cryptographically secure**. Use `secrets` for tokens, passwords and session ids (section 15). Exact seeded values differ across Python versions, so do not hard-code expected outputs.

Also: `statistics` (`mean`, `median`, `stdev`), `decimal`, `fractions`, `cmath`.

---

## 13. Standard Library Tour: Data Handling and Functional Tools

### json

```python
import json
s = json.dumps({"a": [1, None, True]})        # '{"a": [1, null, true]}'
obj = json.loads(s)
json.dump(obj, open("o.json", "w", encoding="utf-8"), indent=2)
```

See the data structures note for hooks (`default=`) and type mapping.

### collections

```python
from collections import Counter, defaultdict, deque, namedtuple, OrderedDict, ChainMap
```

Detailed in the data structures note.

### itertools

Lazy building blocks for loops. Real outputs:

```python
import itertools as it

print(list(it.chain([1], [2])))                          # [1, 2]
print(list(it.islice(it.count(), 3)))                    # [0, 1, 2]
print(list(it.permutations("ab")))                       # [('a', 'b'), ('b', 'a')]
print(list(it.combinations("abc", 2)))                   # [('a', 'b'), ('a', 'c'), ('b', 'c')]
print(list(it.product("ab", repeat=2)))                  # cartesian product
print([(k, list(g)) for k, g in it.groupby("aabbb")])    # [('a', ['a', 'a']), ('b', ['b', 'b', 'b'])]
print(list(it.accumulate([1, 2, 3])))                    # [1, 3, 6]
```

`groupby` groups only **consecutive** equal keys, so sort by the key first. Others: `cycle`, `repeat`, `zip_longest`, `starmap`, `takewhile`, `dropwhile`, `tee`, `pairwise` (3.10+), `batched` (3.12+).

### functools

`partial`, `lru_cache`, `cache`, `reduce`, `wraps`, `cached_property`, `singledispatch`, `total_ordering` (see the functions note).

### copy and pprint

```python
import copy, pprint
clone = copy.deepcopy({"a": [1, 2]})
pprint.pprint({"a": [1, 2, {"b": 3}]})        # readable nested output
```

### io

`io.StringIO` and `io.BytesIO` are in-memory file objects, handy for tests and for building files before sending them in an HTTP response.

---

## 14. Standard Library Tour: Command Line, Logging and Processes

### argparse

```python
import argparse

parser = argparse.ArgumentParser(description="Greet someone")
parser.add_argument("name")                                   # positional
parser.add_argument("-v", "--verbose", action="store_true")   # flag
parser.add_argument("--n", type=int, default=1)               # option with type
args = parser.parse_args(["bob", "-v", "--n", "3"])           # normally parse_args() reads sys.argv
print(args)       # Namespace(name='bob', verbose=True, n=3)   (real output)
```

It generates `--help`, validates types, and reports errors automatically. Subcommands use `add_subparsers`. For larger CLIs third-party Click or Typer are popular.

### logging

Use logging instead of `print` for applications: levels, timestamps, destinations and per-module loggers.

```python
import logging, sys

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s: %(message)s",
    stream=sys.stdout,
)
log = logging.getLogger(__name__)         # one logger per module
log.debug("hidden at INFO level")
log.info("user %s logged in", "ada")      # lazy %-formatting: args formatted only if emitted
log.warning("disk almost full")
try:
    1 / 0
except ZeroDivisionError:
    log.exception("calculation failed")   # ERROR plus the traceback
```

Levels in order: `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`. Libraries should only create loggers (`getLogger(__name__)`); the application configures handlers (`logging.config.dictConfig`). Never log secrets or full request bodies containing personal data.

### subprocess

Run external programs. Pass an **argument list**, not a shell string.

```python
import subprocess

r = subprocess.run(["echo", "hi"], capture_output=True, text=True, check=False, timeout=10)
print(r.stdout.strip(), r.returncode)         # hi 0   (real output)

subprocess.run(["git", "status"], check=True)   # raises CalledProcessError on failure
```

- `check=True` raises on non-zero exit codes; `timeout=` prevents hangs.
- `shell=True` with user input allows command injection. Avoid it.
- `subprocess.Popen` gives streaming control for long-running processes.

### Other process and concurrency modules

`threading`, `multiprocessing`, `concurrent.futures` (ThreadPoolExecutor, ProcessPoolExecutor), `asyncio`, `queue`, `signal`, `atexit`. They are covered in the concurrency notes.

---

## 15. Standard Library Tour: Security, Identifiers and Hashing

### hashlib

```python
import hashlib

print(hashlib.sha256(b"abc").hexdigest()[:16])     # ba7816bf8f01cfea
print(hashlib.md5(b"abc").hexdigest())             # 900150983cd24fb0d6963f7d28e17f72
```

- Input must be **bytes**: `text.encode("utf-8")`.
- SHA-256 is for integrity/checksums. MD5 and SHA-1 are broken for security use.
- **Never store passwords with plain SHA-256.** Use a slow, salted password hash: `argon2`, `bcrypt`, or the standard library `hashlib.scrypt` / `hashlib.pbkdf2_hmac`. Frameworks (Django, passlib) already wrap this.
- Hash large files incrementally with `h.update(chunk)`.

### hmac and secrets

```python
import secrets, hmac

print(len(secrets.token_hex(16)))         # 32   (16 random bytes as hex)
token = secrets.token_urlsafe(32)         # URL-safe random token (session ids, reset links)
secrets.choice("abcdef")                  # secure choice
secrets.randbelow(10)

hmac.compare_digest(a, b)                 # constant-time comparison for tokens/signatures
sig = hmac.new(b"key", b"message", "sha256").hexdigest()    # message authentication code
```

Use `secrets` (not `random`) for anything an attacker must not guess.

### uuid

```python
import uuid

print(uuid.UUID("12345678123456781234567812345678"))   # 12345678-1234-5678-1234-567812345678
u = uuid.uuid4()                  # random UUID, common as primary keys
print(str(u), u.hex)
```

`uuid.uuid7()` (time-ordered, better for database indexes) was added in Python 3.14 (unverified locally); earlier versions need a third-party package.

---

## 16. Standard Library Tour: Networking and Databases

### urllib

```python
from urllib.parse import urlparse, parse_qs, urlencode, quote

u = urlparse("https://a.com:8000/p?q=1&r=2#f")
print(u.scheme, u.netloc, u.path, u.query)      # https a.com:8000 /p q=1&r=2
print(parse_qs("q=1&q=2&r=3"))                  # {'q': ['1', '2'], 'r': ['3']}
print(urlencode({"a": "x y", "b": 1}))          # a=x+y&b=1
print(quote("a b/é"))                           # a%20b/%C3%A9
```

Make a simple HTTP request without third-party code:

```python
from urllib.request import urlopen, Request
import json

req = Request("https://api.github.com", headers={"User-Agent": "notes-demo"})
with urlopen(req, timeout=10) as resp:           # network call: unverified locally
    data = json.load(resp)
    print(resp.status, list(data)[:2])
```

For real projects use `requests` or `httpx`. **Always set timeouts.**

### http

`http.HTTPStatus` names status codes (`HTTPStatus.NOT_FOUND == 404`, `.phrase`). `http.server` is a tiny development server: `python -m http.server 8000` serves the current folder (not for production). `http.client` is the low-level client; `http.cookies` handles cookies.

```python
from http import HTTPStatus
print(HTTPStatus.NOT_FOUND.value, HTTPStatus.NOT_FOUND.phrase)    # 404 Not Found
```

### sqlite3

SQLite is a serverless SQL database in a single file, included with Python. It is excellent for prototypes, tests, local tools and small apps.

```python
import sqlite3

db = sqlite3.connect(":memory:")                     # or "app.db" for a file
db.execute("create table t(id integer primary key, n text)")
db.execute("insert into t(n) values (?)", ("a",))   # ? placeholders: never f-strings
db.commit()
print(db.execute("select * from t").fetchall())     # [(1, 'a')]   (real output)

db.row_factory = sqlite3.Row                         # rows addressable by column name
print(dict(db.execute("select * from t").fetchone()))   # {'id': 1, 'n': 'a'}
db.close()
```

- **Always use parameterized queries** (`?`) to prevent SQL injection.
- A connection can be used as a context manager to commit/rollback a transaction (`with db:`), but it does not close it; call `close()` explicitly or use `contextlib.closing`.
- SQLite allows one writer at a time; for concurrent web apps with many writers choose PostgreSQL.
- Other modules in this area: `shelve`, `pickle` (never unpickle untrusted data), `dbm`.

---

## 17. Standard Library Tour: Types, Enums and Dataclasses

### enum

```python
from enum import Enum, IntEnum, auto

class Color(Enum):
    RED = 1
    GREEN = 2

print(Color.RED, Color(2), Color["RED"].value)    # Color.RED Color.GREEN 1   (real output)
print(list(Color))                                # [<Color.RED: 1>, <Color.GREEN: 2>]

class Status(str, Enum):                          # str mixin serialises well to JSON
    ACTIVE = "active"
    BLOCKED = "blocked"

print(Status("active") is Status.ACTIVE)          # True
```

Use enums instead of magic strings and numbers; `auto()` assigns values; `Flag` combines bit flags; Python 3.11 added `StrEnum`.

### dataclasses

```python
from dataclasses import dataclass, field, asdict, replace

@dataclass
class User:
    name: str
    tags: list[str] = field(default_factory=list)   # mutable default needs a factory
    active: bool = True

u = User("Ada")
print(u)                    # User(name='Ada', tags=[], active=True)
print(asdict(User("b")))    # {'name': 'b', 'tags': [], 'active': True}
u2 = replace(u, active=False)
```

It generates `__init__`, `__repr__` and `__eq__`. Options: `frozen=True` (immutable, hashable), `order=True`, `slots=True` (3.10+), `kw_only=True` (3.10+). Pydantic models offer validation on top of a similar style.

### typing and collections.abc

```python
from typing import Optional, Union, Any, Callable, TypedDict, Protocol, Literal, Final, TypeVar
from collections.abc import Sequence, Mapping, Iterable

class UserDict(TypedDict):
    id: int
    name: str

def find(users: Iterable[UserDict], uid: int) -> UserDict | None: ...
```

Type hints do nothing at run time unless a library reads them. `typing.get_type_hints(User)` returns the resolved annotations (real output for the dataclass above: `{'name': <class 'str'>, 'tags': ...}`). Python 3.12 introduced `type Alias = ...` statements and `class Box[T]:` generic syntax (unverified locally).

### platform and misc

```python
import platform
print(platform.system(), platform.python_version(), platform.machine())   # Darwin 3.9.6 arm64 (or similar)
```

Also worth knowing: `contextlib` (`contextmanager`, `suppress`, `closing`), `abc`, `operator`, `string`, `textwrap`, `re`, `decimal`, `fractions`, `statistics`, `bisect`, `heapq`, `weakref`, `gc`, `inspect`, `traceback`, `unittest`, `doctest`, `timeit`, `cProfile`, `tomllib` (3.11+, read TOML), `configparser`, `base64`, `gzip`, `pickle`, `ssl`, `socket`, `smtplib`, `email`, `html`, `xml`, `ipaddress`, `locale`, `gettext`, `calendar`, `zoneinfo`, `graphlib`, `asyncio`, `concurrent.futures`.

Rule: before installing a third-party package, check whether the standard library already does the job. Check what is standard on the running version with `sys.stdlib_module_names` (3.10+).

---

## 18. Common Mistakes and Gotchas

| Mistake | Fix |
|---|---|
| Naming your file `random.py`, `json.py`, `email.py`, `test.py` | Rename; delete `__pycache__` |
| `from module import *` | Import explicit names |
| Circular imports | Restructure, lazy import, `TYPE_CHECKING` |
| Relative import in a script run directly | Run with `python -m package.module` |
| Forgetting `__init__.py` leads to a namespace package surprise | Add it for application packages |
| Doing work at import time (connecting to DBs, starting threads) | Move into functions or an app factory |
| `pip install` outside a venv, mismatch of interpreters | `python -m pip` inside an activated venv |
| Import name differs from distribution name | Check the package docs (`PIL` vs `pillow`) |
| Using `os.path` string concatenation | `pathlib.Path` and `/` |
| Opening files without `encoding` | `encoding="utf-8"` |
| Naive datetimes in storage | UTC, timezone-aware |
| `random` for tokens | `secrets` |
| `shell=True` with user data | Argument list |
| SQL built with f-strings | Placeholders |
| Plain SHA-256 for passwords | argon2 / bcrypt / scrypt |
| Expecting a module edit to apply in a running process | Restart or `importlib.reload` |
| Network calls with no timeout | Always pass `timeout=` |

---

## Quick Cheat Sheet

```python
import x; import x as y; from x import a, b; importlib.import_module("x")
if __name__ == "__main__": main()
from . import m; from .m import f; from .. import pkg          # relative (inside packages)
python -m package.module                                        # run with package context
sys.path; sys.modules; python -X importtime -c "import x"

Path("a") / "b"; p.read_text(encoding="utf-8"); p.mkdir(parents=True, exist_ok=True); p.glob("*.py")
datetime.now(timezone.utc); timedelta(days=1); dt.strftime(fmt); datetime.strptime(s, fmt)
json.loads / dumps / load / dump
Counter, defaultdict, deque; itertools.chain/product/groupby; functools.lru_cache/partial
argparse.ArgumentParser(); logging.getLogger(__name__); subprocess.run([...], check=True)
secrets.token_urlsafe(32); hashlib.sha256(b).hexdigest(); uuid.uuid4()
sqlite3.connect(":memory:"); cur.execute("... ?", (v,))
@dataclass; class C(Enum); TypedDict; Protocol
```

| Module | Use it for |
|---|---|
| `pathlib` / `shutil` / `tempfile` | Files, copying, temp data |
| `os` / `sys` | Environment variables, interpreter info, exit |
| `datetime` / `zoneinfo` | Dates and time zones |
| `json` / `csv` / `sqlite3` | Data formats and a built-in database |
| `logging` / `argparse` | Diagnostics and CLIs |
| `secrets` / `hashlib` / `hmac` | Security primitives |
| `urllib` / `http` | URLs and basic HTTP |
| `dataclasses` / `enum` / `typing` | Modelling data |

---

## Practice Questions

**1. What happens the first time and the second time a module is imported?**

<details><summary>Answer</summary>

The first import locates the file via `sys.path`, executes its top-level code once, creates the module object and stores it in `sys.modules`. Later imports find it in `sys.modules` and return the same object without re-running the code (unless `importlib.reload` is used).

</details>

**2. What does `if __name__ == "__main__":` do?**

<details><summary>Answer</summary>

When the file is executed directly (`python file.py`), `__name__` equals `"__main__"` and the block runs. When imported, `__name__` is the module name, so the block is skipped. It lets a file be both importable and runnable, and avoids side effects on import (including recursive process spawning with `multiprocessing` on spawn-based platforms).

</details>

**3. Why does `python myapp/services/billing.py` fail with a relative import error, and what is the fix?**

<details><summary>Answer</summary>

Run directly as a script, the file is the top-level `__main__` module with no parent package, so `from ..models import X` has nothing to be relative to ("attempted relative import with no known parent package"). Run it as a module from the project root, `python -m myapp.services.billing`, or use absolute imports and an installed/editable package.

</details>

**4. Explain how to fix a circular import between `a.py` and `b.py`.**

<details><summary>Answer</summary>

Best is restructuring: move shared code into a third module so dependencies run in one direction. Otherwise import the module instead of names and use attributes at call time, import inside the function that needs it, or for annotations only import under `if TYPE_CHECKING:` with `from __future__ import annotations`.

</details>

**5. What is `sys.path` and why can a file named `random.py` cause trouble?**

<details><summary>Answer</summary>

`sys.path` is the ordered list of locations searched for imports: the script's directory first, then `PYTHONPATH`, the standard library and `site-packages`. A local `random.py` is found before the standard library's, so `import random` (including imports made by other libraries) loads your file and breaks things.

</details>

**6. Why prefer `pathlib` to string paths, and how do you read a file located next to the current source file?**

<details><summary>Answer</summary>

`pathlib.Path` handles separators across operating systems, offers `/` joining, `read_text`, `glob`, `mkdir` and so on in one object. For a file beside the source: `Path(__file__).resolve().parent / "data.json"`, which works regardless of the current working directory.

</details>

**7. Which time handling approach is recommended for a web backend?**

<details><summary>Answer</summary>

Store and compute in UTC with timezone-aware datetimes (`datetime.now(timezone.utc)`), serialize as ISO 8601 strings, and convert to the user's zone (`zoneinfo.ZoneInfo`) only for display. Avoid naive datetimes and `utcnow()` (deprecated in 3.12).

</details>

**8. How should you generate a password reset token and compare it to a stored one?**

<details><summary>Answer</summary>

Generate it with `secrets.token_urlsafe(32)` (cryptographically secure; `random` is not). Store a hash of the token rather than the token itself where possible, and compare using `hmac.compare_digest` to avoid timing leaks, then expire it after a short time.

</details>

**9. Why must you use `?` placeholders with `sqlite3` rather than f-strings, and what should you use for password storage?**

<details><summary>Answer</summary>

Placeholders send values separately from the SQL text, so user input can never change the query structure (preventing SQL injection). f-strings splice raw input into the SQL. Passwords must be stored with a slow salted hash such as argon2, bcrypt or `hashlib.scrypt`/`pbkdf2_hmac`, never a plain `sha256`.

</details>

**10. What is the difference between `subprocess.run(["ls", path])` and `subprocess.run(f"ls {path}", shell=True)`?**

<details><summary>Answer</summary>

The list form executes the program directly with each element as one argument, so special characters in `path` are not interpreted. With `shell=True` the string is parsed by the shell, so input like `x; rm -rf ~` becomes a second command (command injection). Use the list form, with `check=True` and a `timeout`.

</details>
