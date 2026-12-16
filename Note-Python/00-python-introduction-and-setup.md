# Python Introduction and Setup

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Is Python](#1-what-is-python)
2. [Why Python for Full Stack Web Development](#2-why-python-for-full-stack-web-development)
3. [Interpreters and Implementations](#3-interpreters-and-implementations)
4. [Versions and the Release Cycle](#4-versions-and-the-release-cycle)
5. [Installing Python](#5-installing-python)
6. [Managing Versions with pyenv and uv](#6-managing-versions-with-pyenv-and-uv)
7. [The REPL](#7-the-repl)
8. [Running Scripts](#8-running-scripts)
9. [How Python Runs Your Code](#9-how-python-runs-your-code)
10. [Virtual Environments](#10-virtual-environments)
11. [pip and requirements.txt](#11-pip-and-requirementstxt)
12. [Modern Project Tooling: pyproject.toml and uv](#12-modern-project-tooling-pyprojecttoml-and-uv)
13. [Project Layout](#13-project-layout)
14. [Editors and VS Code](#14-editors-and-vs-code)
15. [PEP 8 and the Zen of Python](#15-pep-8-and-the-zen-of-python)
16. [Common Setup Problems](#16-common-setup-problems)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. What Is Python

Python is a **high-level, general-purpose, interpreted, dynamically typed** programming language created by Guido van Rossum (first release 1991). It is designed around readability: blocks are defined by indentation, and the syntax stays close to plain English.

```python
# hello.py
name = "World"
print(f"Hello, {name}!")
```

Key properties:

| Property | Meaning |
|---|---|
| High-level | You do not manage memory or registers; objects are garbage collected |
| Interpreted (bytecode VM) | Source is compiled to bytecode which a virtual machine executes |
| Dynamically typed | Types belong to values, not variables; checked at run time |
| Strongly typed | `"1" + 1` raises `TypeError`; no silent coercion |
| Multi-paradigm | Procedural, object-oriented and functional styles all work |
| "Batteries included" | A very large standard library ships with the interpreter |

Python is governed by **PEPs** (Python Enhancement Proposals). Decisions are made by the Python Steering Council; the reference implementation is open source under the PSF license.

---

## 2. Why Python for Full Stack Web Development

Python on the backend gives you mature frameworks and a huge ecosystem:

```
Browser (HTML/JS/React/Next.js)
        |
        |  HTTP / JSON
        v
Python backend  --- Django / Flask / FastAPI
        |
        +--> Database (PostgreSQL, SQLite, MongoDB) via SQLAlchemy / Django ORM
        +--> Auth (sessions, JWT, OAuth), background jobs (Celery, RQ)
        +--> Deployment (Docker, gunicorn/uvicorn, nginx, cloud)
```

| Need | Typical Python choice |
|---|---|
| Full-featured framework | Django |
| Micro framework | Flask |
| Async API with type hints | FastAPI |
| Database access | SQLAlchemy, Django ORM, psycopg |
| Validation / settings | Pydantic |
| Testing | pytest |
| Data / AI integration | NumPy, pandas, PyTorch, LLM SDKs |

This notes folder starts with the language itself and builds toward those tools.

---

## 3. Interpreters and Implementations

"Python" is a language specification. Several programs implement it:

| Implementation | Written in | Notes |
|---|---|---|
| **CPython** | C | The reference and by far the most common one. When people say "Python" they mean this |
| PyPy | RPython | Has a JIT compiler; often much faster for long-running pure-Python code |
| MicroPython / CircuitPython | C | For microcontrollers |
| Jython / IronPython | Java / .NET | Run on JVM / CLR; lag behind CPython versions |

Things specific to **CPython** that matter in practice:

- **The GIL (Global Interpreter Lock)**: only one thread executes Python bytecode at a time. CPU-bound threads do not run in parallel; I/O-bound threads and `asyncio` are fine. Python 3.13 added an **experimental free-threaded build** (PEP 703, built with `--disable-gil`, often shipped as `python3.13t`) that removes the GIL; it is optional and not the default.
- **Reference counting plus a cyclic garbage collector** manages memory.
- C extensions (NumPy, `psycopg`, `cryptography`) work against the CPython C API.
- Python 3.13 also added an experimental JIT (PEP 744), disabled by default.

You can check which one you are running:

```python
import sys, platform
print(sys.version)
print(platform.python_implementation())   # 'CPython'
print(sys.version_info >= (3, 12))
```

Real output on the local machine (Python 3.9.6): `(3, 9, 6)` for `sys.version_info[:3]`.

---

## 4. Versions and the Release Cycle

- **Python 2** reached end of life on 1 January 2020. Never start new work in it. Python 3 is the only choice.
- Since 3.9, a new minor version is released **every October** (3.12 Oct 2023, 3.13 Oct 2024, 3.14 Oct 2025).
- Each minor version gets roughly **5 years** of support (about 2 years of bug fixes then security-only fixes).
- Do not rely on exact dates in your head: check the "Status of Python versions" page on devguide.python.org.

Features by version worth knowing (used throughout these notes):

| Version | Notable features |
|---|---|
| 3.6 | f-strings, underscores in numbers (`1_000`), variable annotations |
| 3.7 | `dataclasses`, `from __future__ import annotations`, dicts guaranteed insertion-ordered |
| 3.8 | Walrus operator `:=`, positional-only parameters `/`, `f"{x=}"` |
| 3.9 | `dict | dict` merge, `list[int]` generics, `str.removeprefix` |
| 3.10 | `match` statement, `X | Y` type unions, better error messages, parenthesized context managers |
| 3.11 | Large speedups (faster CPython), `tomllib`, exception groups and `except*`, `Self` type |
| 3.12 | Type parameter syntax `def f[T](x: T)` and `type` aliases, improved f-string parsing, per-interpreter GIL |
| 3.13 | New interactive REPL, experimental free-threaded build and JIT, better tracebacks |

For new projects use the **latest stable release your deployment target supports** (3.12 or 3.13 at the time of writing). Libraries that must support many users declare a minimum version instead.

Check what you have:

```bash
python3 --version
```

Real output on the local machine: `Python 3.9.6`. This is the macOS system Python, which is old; install a newer one for real work (next sections). Examples in these notes that need 3.10+ are marked as unverified locally.

---

## 5. Installing Python

| Platform | Recommended way |
|---|---|
| macOS | `brew install python@3.13`, the installer from python.org, or `uv` / `pyenv` |
| Windows | Installer from python.org (tick "Add python.exe to PATH") or `winget install Python.Python.3.13`; the `py` launcher is installed with it |
| Linux | Distro package (`sudo apt install python3 python3-venv python3-pip`), or `uv` / `pyenv` for a newer version |

Important notes:

- **Do not modify the system Python** that your OS depends on (macOS `/usr/bin/python3`, Linux system packages). Use virtual environments or a version manager.
- On Debian/Ubuntu, `python3-venv` is a separate package; `python3 -m venv` fails without it.
- On Windows, use the `py` launcher to pick versions: `py -3.13 script.py`, `py -0` lists installed versions.
- Since PEP 668, modern Linux distributions and Homebrew mark the system Python as "externally managed", so `pip install` outside a virtual environment fails with `externally-managed-environment`. This is intentional: use a venv.

Verify the install:

```bash
python3 --version
python3 -m pip --version
python3 -c "print('ok')"
```

---

## 6. Managing Versions with pyenv and uv

You often need several Python versions (one per project). Two common tools:

### pyenv

Builds and switches Python versions (macOS/Linux; `pyenv-win` on Windows).

```bash
brew install pyenv
pyenv install 3.13        # compiles/installs
pyenv versions
pyenv global 3.13         # default for the user
pyenv local 3.12          # writes .python-version in the current folder
```

`pyenv` works through "shims" placed first on `PATH`; it needs a line in your shell profile (`eval "$(pyenv init -)"`).

### uv

`uv` (from Astral) is a very fast, Rust-based tool that replaces `pip`, `venv`, `pip-tools`, `pipx` and a version manager in one binary.

```bash
# install (macOS/Linux)
curl -LsSf https://astral.sh/uv/install.sh | sh
# or: brew install uv   /   pipx install uv

uv python install 3.13        # downloads a managed interpreter
uv python list
uv venv --python 3.13         # creates .venv
uv pip install requests       # pip-compatible interface
uv run script.py              # runs using the project environment
```

Neither tool is installed on the local machine, so commands in this section are unverified locally. Both are well documented and the flags above are stable.

Pick one approach per machine to avoid confusion. A simple recommendation for beginners: install Python from python.org or Homebrew, use `python -m venv` and `pip`. Move to `uv` when you want speed and lock files.

---

## 7. The REPL

REPL = Read, Evaluate, Print, Loop. Start it by running `python3` with no arguments.

```text
$ python3
>>> 2 + 3
5
>>> name = "Ada"
>>> name.upper()
'ADA'
>>> _            # last result
'ADA'
>>> help(str.split)
>>> dir(name)    # list attributes
>>> exit()       # or Ctrl-D (Ctrl-Z then Enter on Windows)
```

Useful facts:

- The prompt `>>>` waits for a statement; `...` means a continued block. Finish an indented block with an empty line.
- `_` holds the last expression result (REPL only).
- `help(obj)` shows docs, `dir(obj)` lists attributes, `type(obj)` shows its type.
- Python 3.13's new REPL supports multi-line editing, colour, and `F2` history browsing; the older REPL does not.
- **IPython** (`pip install ipython`) and **Jupyter** give tab completion, `?` help, magics like `%timeit`.
- `python3 -i script.py` runs a script and then drops you into the REPL with its variables, which is great for debugging.

One-liners without a file:

```bash
python3 -c "import sys; print(sys.version_info[:2])"
python3 -m json.tool data.json        # pretty-print JSON
python3 -m http.server 8000           # serve the current folder
```

---

## 8. Running Scripts

```bash
python3 hello.py
python3 hello.py arg1 arg2      # arguments appear in sys.argv
python3 -m mypackage.module     # run a module by its import path
python3 -m venv .venv           # run a standard-library module as a tool
```

`sys.argv` example:

```python
# greet.py
import sys

def main() -> None:
    name = sys.argv[1] if len(sys.argv) > 1 else "stranger"
    print(f"Hello, {name}")

if __name__ == "__main__":
    main()
```

```bash
python3 greet.py Ada      # Hello, Ada
```

`if __name__ == "__main__":` runs `main()` only when the file is executed directly, not when it is imported (explained in `06-python-modules-packages-and-stdlib.md`).

**Shebang** for Unix executable scripts:

```python
#!/usr/bin/env python3
print("hi")
```

```bash
chmod +x tool.py && ./tool.py
```

`python -m` vs `python file.py`: with `-m`, the current directory is added to `sys.path` and relative imports inside packages work. Use `-m` for anything inside a package, and for tools such as `python -m pytest` or `python -m pip` (which guarantees the tool belongs to the interpreter you named).

---

## 9. How Python Runs Your Code

Steps CPython performs:

```
source (.py)
   |  tokenize + parse
   v
AST (abstract syntax tree)
   |  compile
   v
bytecode (code object)  --- cached as __pycache__/name.cpython-312.pyc for imported modules
   |  executed by
   v
Python Virtual Machine (evaluation loop)
```

You can see bytecode with the `dis` module. Real output on Python 3.9.6:

```python
import dis
def add(a, b):
    return a + b
dis.dis(add)
```

```text
  3           0 LOAD_FAST                0 (a)
              2 LOAD_FAST                1 (b)
              4 BINARY_ADD
              6 RETURN_VALUE
```

The opcode names change between versions (3.11+ shows `BINARY_OP`, uses an adaptive specializing interpreter, and shows inline cache entries), but the idea is the same: a stack-based VM.

Consequences:

- **Syntax errors** are found before any code runs (compile step). **Name and type errors** appear only when that line executes.
- `.pyc` files are an **optimization of load time only**, not of execution speed. They are safe to delete and should be in `.gitignore`.
- The top-level script is compiled every run; only imported modules are cached.
- Python is not "slow because interpreted" in an absolute sense: heavy work belongs in C-backed libraries (NumPy, databases) or `asyncio` for I/O.

---

## 10. Virtual Environments

A **virtual environment** is an isolated folder containing its own interpreter link and its own `site-packages`. Each project gets its own dependency versions, so projects cannot break one another.

```bash
cd myproject
python3 -m venv .venv            # create
source .venv/bin/activate        # macOS/Linux
.venv\Scripts\activate           # Windows cmd / PowerShell: .venv\Scripts\Activate.ps1
(.venv) $ which python           # now points inside .venv
(.venv) $ pip install requests
(.venv) $ deactivate
```

What `.venv` contains:

```
.venv/
  bin/ (Scripts/ on Windows)   python, pip, activate
  lib/python3.x/site-packages/ installed packages
  pyvenv.cfg                   records base interpreter and version
```

Notes:

- Activation just edits `PATH` (and the prompt). You can skip it and call `.venv/bin/python` directly, which is how deployment scripts and editors do it.
- **Never commit `.venv`**; add it to `.gitignore`. Commit `requirements.txt` or `pyproject.toml` instead.
- A venv is tied to the Python version that created it. If you upgrade Python, recreate the venv.
- `python -m venv --system-site-packages` lets it see global packages (rarely wanted).
- Inside a venv, `python` and `pip` always refer to the venv's versions.

Verifying on the local machine, a venv's interpreter differs from the base one:

```python
import sys
print(sys.prefix != sys.base_prefix)   # True inside a venv
```

---

## 11. pip and requirements.txt

`pip` is the standard package installer; it downloads from **PyPI** (pypi.org).

```bash
python -m pip install requests              # latest
python -m pip install "requests==2.32.3"    # exact
python -m pip install "requests>=2.31,<3"   # range
python -m pip install -U requests           # upgrade
python -m pip uninstall requests
python -m pip list
python -m pip show requests                 # metadata, dependencies
python -m pip freeze                        # exact pinned versions of everything
python -m pip install -e .                  # editable install of your own project
```

### requirements.txt

```bash
python -m pip freeze > requirements.txt
python -m pip install -r requirements.txt
```

Example:

```text
fastapi==0.115.0
uvicorn[standard]==0.30.6
sqlalchemy>=2.0,<2.1
```

Version specifiers: `==` exact, `>=`, `<`, `~=1.4` (compatible release, >=1.4, <2.0), `!=`. Extras use brackets: `package[extra]`.

Good practice:

- Keep a loose list of direct dependencies (`requirements.in` or `pyproject.toml`) and a **fully pinned lock** generated from it (`pip-tools`: `pip-compile`; `uv pip compile`; `uv lock`).
- Separate dev dependencies (`requirements-dev.txt`: pytest, ruff, mypy) from runtime ones.
- Use `python -m pip` rather than bare `pip` so the interpreter is unambiguous.
- Treat installing packages as running someone else's code: check the name carefully (typosquatting), and pin hashes with `--require-hashes` in sensitive deployments.

---

## 12. Modern Project Tooling: pyproject.toml and uv

`pyproject.toml` (PEP 518/621) is the standard config file for a project: metadata, dependencies, build backend and tool settings.

```toml
[project]
name = "myapp"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "fastapi>=0.115",
    "uvicorn[standard]",
]

[project.optional-dependencies]
dev = ["pytest", "ruff", "mypy"]

[tool.ruff]
line-length = 100

[tool.pytest.ini_options]
testpaths = ["tests"]
```

With `uv` the whole workflow is one tool (unverified locally; uv is not installed):

```bash
uv init myapp            # scaffolds pyproject.toml, main file
cd myapp
uv add fastapi           # edits pyproject.toml, updates uv.lock, installs into .venv
uv add --dev pytest
uv sync                  # make .venv match the lock file
uv run pytest            # run a command inside the environment
uv run python main.py
```

Other tools you will meet: **Poetry** (`poetry add`, `poetry.lock`), **Pipenv**, **Hatch**, **PDM**. They solve the same problem: reproducible environments and publishing. Whichever you choose, commit the lock file.

Tooling worth installing early:

| Tool | Purpose |
|---|---|
| ruff | Extremely fast linter and formatter (replaces flake8, isort, black for most uses) |
| black | Opinionated formatter |
| mypy / pyright | Static type checkers |
| pytest | Test runner |
| pre-commit | Runs checks before each git commit |

---

## 13. Project Layout

A small script can be one file. A web application should be a package with tests, config and a dependency manifest. A common layout:

```
myapp/
  pyproject.toml
  README.md
  .gitignore
  .env                  # local secrets, never committed
  .python-version       # optional, used by pyenv/uv
  src/
    myapp/
      __init__.py
      main.py           # app entry point
      config.py
      models.py
      routes/
        __init__.py
        users.py
      services/
  tests/
    test_users.py
  requirements.txt      # or lock file (uv.lock, poetry.lock)
```

Why `src/` layout: tests then import the **installed** package, not whatever happens to be in the current folder, which catches packaging mistakes. Flat layouts (`myapp/` at the top) are also common (Django creates one).

Minimal `.gitignore` for Python:

```text
.venv/
__pycache__/
*.pyc
.env
.pytest_cache/
.mypy_cache/
.ruff_cache/
dist/
build/
*.egg-info/
```

Rules of thumb:

- Never name your own file after a standard-library or installed module (`random.py`, `json.py`, `email.py`, `test.py`): it shadows the real one and causes baffling import errors.
- Keep configuration out of code: read it from environment variables (`os.environ`) or `.env`.
- One entry point, one place that builds the app.

---

## 14. Editors and VS Code

Popular choices: **VS Code**, **PyCharm** (Community or Professional), Neovim, Sublime, Jupyter for notebooks.

VS Code setup:

1. Install VS Code and the **Python** extension (Microsoft). It brings in Pylance (language server) and debugging.
2. Open your project folder.
3. Press `Cmd/Ctrl+Shift+P`, run **Python: Select Interpreter**, choose the one inside `.venv`. The status bar shows it. VS Code then activates it in new terminals.
4. Add **Ruff** extension for lint/format on save.
5. Use the debugger: set a breakpoint (click the gutter), press `F5`.

Example `.vscode/settings.json`:

```json
{
  "python.defaultInterpreterPath": "${workspaceFolder}/.venv/bin/python",
  "editor.formatOnSave": true,
  "[python]": { "editor.defaultFormatter": "charliermarsh.ruff" },
  "python.testing.pytestEnabled": true,
  "python.testing.pytestArgs": ["tests"]
}
```

Debugging without an IDE: insert `breakpoint()` (3.7+) to start `pdb`. Commands: `n` next, `s` step, `c` continue, `p expr` print, `l` list, `q` quit. Set `PYTHONBREAKPOINT=0` to disable all breakpoints.

---

## 15. PEP 8 and the Zen of Python

**PEP 8** is the style guide. The essentials:

| Topic | Convention |
|---|---|
| Indentation | 4 spaces, never tabs mixed with spaces |
| Line length | 79 (code) / 72 (comments) by PEP 8; many teams use 88 (black) or 100 |
| Functions, variables, modules | `snake_case` |
| Classes | `PascalCase` (`CamelCase`) |
| Constants | `UPPER_SNAKE_CASE` |
| Private by convention | `_leading_underscore` |
| Imports | At the top, one per line, grouped: standard library, third party, local; blank line between groups |
| Whitespace | `x = 1`, `f(a, b)`, no space inside brackets or before `:` in slices of simple cases |
| Comparisons | `is None`, not `== None`; `if items:` not `if len(items) > 0:` |
| Naming | Descriptive; avoid single letters except `i`, `j`, `x`; never `l`, `O`, `I` |

```python
# Good
import os
import sys

from myapp.config import settings

MAX_RETRIES = 3

class UserService:
    def get_user(self, user_id: int) -> dict | None:
        ...
```

Let a formatter apply this automatically: `ruff format .` and `ruff check .`.

### The Zen of Python

Run `import this`. Real output (Python 3.9.6) begins:

```text
The Zen of Python, by Tim Peters

Beautiful is better than ugly.
Explicit is better than implicit.
Simple is better than complex.
Complex is better than complicated.
Flat is better than nested.
Sparse is better than dense.
Readability counts.
...
There should be one-- and preferably only one --obvious way to do it.
...
Namespaces are one honking great idea -- let's do more of those!
```

The practical meaning: prefer clear code over clever code; make behaviour explicit; do not silence errors; rely on namespaces (modules) to avoid collisions.

---

## 16. Common Setup Problems

| Symptom | Cause and fix |
|---|---|
| `command not found: python` | On macOS/Linux the command is usually `python3`. Install Python or activate a venv (which provides `python`) |
| `python` opens the Microsoft Store (Windows) | Install from python.org or disable the app execution alias in Settings |
| `ModuleNotFoundError: No module named 'x'` | Package not installed in the interpreter you are running. Check `python -c "import sys; print(sys.executable)"`, activate the venv, `python -m pip install x` |
| Installed with pip but import fails | `pip` and `python` belong to different installations. Always use `python -m pip` |
| `externally-managed-environment` | PEP 668 protection. Create a venv (`python3 -m venv .venv`) instead of forcing `--break-system-packages` |
| `No module named venv` / `ensurepip is not available` | Debian/Ubuntu: `sudo apt install python3-venv` |
| `PermissionError` on pip install | You are installing globally. Use a venv, or `pip install --user` |
| Activation script blocked (PowerShell) | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, or use cmd |
| Wrong version after upgrade | Venv is bound to the old interpreter. Delete `.venv` and recreate |
| Import picks up the wrong file | Your own `random.py`/`email.py` shadows a stdlib module. Rename it and delete `__pycache__` |
| `SSL: CERTIFICATE_VERIFY_FAILED` (macOS python.org install) | Run "Install Certificates.command" in `/Applications/Python 3.x/` |
| `IndentationError` / `TabError` | Mixed tabs and spaces. Configure the editor to insert 4 spaces |
| Build failure installing a package | Missing C compiler or headers, or no wheel for your Python version yet. Use a supported Python version or install build tools |
| Editor shows unresolved imports | Wrong interpreter selected. Pick the `.venv` interpreter |

Diagnostic one-liner worth memorising:

```bash
python -c "import sys; print(sys.executable); print(sys.version); print(sys.path)"
```

---

## Quick Cheat Sheet

```bash
python3 --version                  # check version
python3                            # REPL
python3 script.py a b              # run script (sys.argv)
python3 -m module                  # run module
python3 -c "print(1+1)"            # one-liner
python3 -m venv .venv              # create venv
source .venv/bin/activate          # activate (Windows: .venv\Scripts\activate)
deactivate
python -m pip install pkg          # install
python -m pip freeze > requirements.txt
python -m pip install -r requirements.txt
uv venv && uv pip install pkg      # uv equivalents
uv add pkg / uv sync / uv run cmd  # project workflow with uv
```

| Idea | Remember |
|---|---|
| CPython | Reference implementation, has the GIL (optional free-threaded build in 3.13) |
| Bytecode | Compiled to `.pyc` in `__pycache__`, run by a VM; `dis` shows it |
| venv | One per project, never committed |
| `python -m pip` | Guarantees the right interpreter |
| `if __name__ == "__main__":` | Entry point guard |
| PEP 8 | 4 spaces, snake_case, PascalCase classes, UPPER constants |
| Python 2 | Dead since 2020 |

---

## Practice Questions

**1. What is CPython and why does it matter that it has a GIL?**

<details><summary>Answer</summary>

CPython is the reference implementation of Python, written in C. Its Global Interpreter Lock lets only one thread execute Python bytecode at a time, so CPU-bound multi-threaded Python code does not use several cores. I/O-bound threads and `asyncio` still work well, and `multiprocessing` can be used for CPU-bound parallelism. Python 3.13 added an optional experimental free-threaded build without the GIL.

</details>

**2. Why do you run `python -m pip install x` instead of `pip install x`?**

<details><summary>Answer</summary>

`python -m pip` runs pip as a module of the exact interpreter you named, so the package is installed into that interpreter's environment. Bare `pip` may belong to a different Python on `PATH`, causing "installed but cannot import" problems.

</details>

**3. What does a virtual environment isolate, and should `.venv` be committed to git?**

<details><summary>Answer</summary>

It isolates installed packages (its own `site-packages`) and the interpreter used for one project, so different projects can use different dependency versions. It must not be committed. Commit `requirements.txt` / `pyproject.toml` and a lock file, and recreate the venv from them.

</details>

**4. What happens when Python runs a script? Where do `.pyc` files come from?**

<details><summary>Answer</summary>

The source is tokenized and parsed into an AST, compiled to bytecode, and executed by the Python virtual machine. When a module is imported, its bytecode is cached in `__pycache__/*.pyc` so later imports skip compilation. This only speeds up loading, not execution, and the files are safe to delete.

</details>

**5. What is the purpose of `if __name__ == "__main__":`?**

<details><summary>Answer</summary>

When a file is run directly, `__name__` is `"__main__"`; when imported, it is the module name. The guard makes code run only on direct execution, so importing the module does not trigger side effects such as starting a server.

</details>

**6. You get `ModuleNotFoundError` right after `pip install` succeeded. List three likely causes.**

<details><summary>Answer</summary>

1. `pip` and `python` point to different installations. 2. The virtual environment is not activated (or the editor uses another interpreter). 3. The package was installed into a different venv or user site. Also possible: the name on PyPI differs from the import name (for example `pip install pillow` is imported as `PIL`). Diagnose with `python -c "import sys; print(sys.executable)"` and `python -m pip show pkg`.

</details>

**7. What does the error `externally-managed-environment` mean and how should you handle it?**

<details><summary>Answer</summary>

PEP 668 lets an operating system or package manager mark its Python as managed externally, so pip refuses to install into it to avoid breaking system tools. Create and use a virtual environment (or use `pipx`/`uv`) instead of `--break-system-packages`.

</details>

**8. Name three PEP 8 naming conventions.**

<details><summary>Answer</summary>

`snake_case` for functions, variables and modules; `PascalCase` for classes; `UPPER_SNAKE_CASE` for constants. A leading underscore marks something as internal by convention.

</details>

**9. Why can naming your file `random.py` break a project?**

<details><summary>Answer</summary>

The directory of the running script is placed first on `sys.path`, so `import random` finds your file instead of the standard-library module (shadowing). Rename the file and remove stale `__pycache__` entries.

</details>

**10. What are the roles of `pyproject.toml` and a lock file?**

<details><summary>Answer</summary>

`pyproject.toml` declares project metadata, the Python version requirement, direct dependencies (with ranges), the build backend and tool settings. A lock file (`uv.lock`, `poetry.lock`, or a pinned `requirements.txt`) records the exact resolved versions of every dependency so installs are reproducible across machines and in CI.

</details>
