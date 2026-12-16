# Python Packaging, Tooling and Code Quality

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [The Big Picture of the Python Tooling Landscape](#1-the-big-picture-of-the-python-tooling-landscape)
2. [Virtual Environments in Depth](#2-virtual-environments-in-depth)
3. [pip Essentials](#3-pip-essentials)
4. [Locking Dependencies with pip-tools](#4-locking-dependencies-with-pip-tools)
5. [pyproject.toml and PEP 621](#5-pyprojecttoml-and-pep-621)
6. [uv](#6-uv)
7. [Poetry](#7-poetry)
8. [Lock Files and Dependency Groups](#8-lock-files-and-dependency-groups)
9. [Source Layout and Project Structure](#9-source-layout-and-project-structure)
10. [Entry Points and Console Scripts](#10-entry-points-and-console-scripts)
11. [Building and Publishing Packages](#11-building-and-publishing-packages)
12. [Formatters and Linters](#12-formatters-and-linters)
13. [Type Checkers](#13-type-checkers)
14. [pre-commit Hooks](#14-pre-commit-hooks)
15. [Task Runners: Makefile, just, tox and nox](#15-task-runners-makefile-just-tox-and-nox)
16. [Versioning](#16-versioning)
17. [Managing Python Versions](#17-managing-python-versions)
18. [Reproducible Builds and Docker](#18-reproducible-builds-and-docker)
19. [Dependency Security](#19-dependency-security)
20. [A Complete Project Setup Workflow](#20-a-complete-project-setup-workflow)
21. [Quick Cheat Sheet](#quick-cheat-sheet)
22. [Practice Questions](#practice-questions)

---

## 1. The Big Picture of the Python Tooling Landscape

Python itself is just an interpreter. Everything around it (installing packages, isolating projects, formatting, linting, type checking, building and publishing) is done by separate tools. Knowing which tool does which job prevents a lot of confusion.

| Job | Classic tools | Modern all-in-one options |
|---|---|---|
| Install Python versions | system Python, python.org installers, `pyenv` | `uv python`, `pyenv` |
| Isolate environments | `venv`, `virtualenv` | `uv venv`, Poetry, PDM, Hatch |
| Install packages | `pip` | `uv pip`, `uv add`, `poetry add` |
| Declare dependencies | `requirements.txt`, `setup.py` | `pyproject.toml` |
| Lock exact versions | `pip-tools`, `pip freeze` | `uv.lock`, `poetry.lock`, `pdm.lock` |
| Build distributions | `setuptools`, `build` | Hatchling, Flit, Poetry-core, uv build |
| Publish | `twine` | `uv publish`, `poetry publish`, trusted publishing |
| Format | Black, isort | Ruff format |
| Lint | flake8, pylint | Ruff |
| Type check | mypy, pyright | mypy, pyright, pyrefly, ty |
| Test automation | tox, make | nox, just, uv run |

The direction of the ecosystem: configuration lives in one file (`pyproject.toml`), and one fast tool (`uv`, `ruff`) replaces several older ones. The older tools still work and are everywhere in existing projects, so you must understand both.

---

## 2. Virtual Environments in Depth

A **virtual environment** is a directory containing a copy (or symlink) of a Python interpreter plus its own `site-packages` folder. Packages installed into it are invisible to other projects. Without one, every project shares the global Python and version conflicts are inevitable (project A needs `requests 2.28`, project B needs `2.32`).

### Creating and using one

```bash
python3 -m venv .venv                 # create (standard library)
source .venv/bin/activate             # macOS/Linux
.venv\Scripts\activate                # Windows cmd / PowerShell: .venv\Scripts\Activate.ps1
deactivate                            # leave
```

What it contains:

```
.venv/
  bin/ (Scripts/ on Windows)   python, pip, activate, installed console scripts
  lib/python3.x/site-packages/ installed packages
  pyvenv.cfg                   points to the base interpreter, include-system-site-packages = false
```

**Activation just edits `PATH`** (and the shell prompt) so `python` and `pip` resolve to the venv versions. You do not need to activate: calling `.venv/bin/python script.py` or `.venv/bin/pip install x` directly works identically, which is how CI scripts and cron jobs usually run.

Check where you are:

```bash
which python                          # should be inside .venv
python -c "import sys; print(sys.prefix, sys.base_prefix)"   # differ inside a venv
pip --version                         # shows the venv's pip path
```

I verified in a throwaway venv that installing a wheel creates the console script in `bin/` (`greet Ada` printed `Hello, Ada!` from the venv's `bin/greet`).

### Rules and good habits

- One venv per project, named `.venv` in the project root; add `.venv/` to `.gitignore`.
- **Never commit a venv.** It holds absolute paths and platform-specific binaries. Commit your dependency declaration instead.
- Do not move or rename a venv directory (scripts embed absolute paths); recreate it.
- Never `sudo pip install`. On modern Linux and macOS (Homebrew) the system Python is marked "externally managed" (PEP 668), and `pip install` outside a venv fails with an `externally-managed-environment` error. That error is a feature: create a venv.
- Do not mix `pip` and a different tool's environment (use `python -m pip` to be sure pip belongs to the interpreter you mean).
- `venv` creates the environment, `virtualenv` is a faster, more featureful third-party alternative, and `uv venv` is faster still.

### Gotchas

- The venv's Python is bound to the interpreter that created it; upgrading Homebrew Python can break it. Recreate with `rm -rf .venv && python3.12 -m venv .venv`.
- IDEs need to be pointed at the interpreter (`.venv/bin/python`).
- Docker images do not need a venv for a single app, but one is still useful in multi-stage builds to copy `/opt/venv` into the final image.

---

## 3. pip Essentials

`pip` is the standard installer. It downloads packages from **PyPI** (the Python Package Index) or another index.

```bash
python -m pip install requests            # latest
python -m pip install "requests==2.32.3"  # exact
python -m pip install "requests>=2.31,<3" # range
python -m pip install -U requests         # upgrade
python -m pip uninstall requests
python -m pip list
python -m pip list --outdated
python -m pip show requests               # metadata and dependents
python -m pip freeze > requirements.txt   # everything installed, pinned
python -m pip install -r requirements.txt
python -m pip install -e .                # editable install of the current project
python -m pip install ./dist/pkg-0.1.0-py3-none-any.whl
python -m pip install "git+https://github.com/org/repo.git@v1.2"
python -m pip check                       # detect broken dependency requirements
python -m pip download requests -d wheels/
```

### Version specifiers (PEP 440)

| Specifier | Meaning |
|---|---|
| `==1.2.3` | exactly |
| `>=1.2,<2` | range |
| `~=1.2.3` | compatible release: `>=1.2.3, <1.3` |
| `!=1.2.4` | exclude |
| `pkg[extra]` | install optional extras (for example `uvicorn[standard]`) |
| `pkg; python_version<"3.11"` | environment marker |

### Editable installs

`pip install -e .` links your source tree into the environment so code changes apply immediately, while imports (`import myapp`) and console scripts work as if the package were installed. It requires a `pyproject.toml` (or `setup.py`).

### Wheels and caching

pip prefers prebuilt **wheels** (`.whl`) and falls back to building from source. A cache makes repeated installs fast. `pip install --no-cache-dir` skips it (useful in Docker to keep images small). `pip install --only-binary :all:` refuses source builds.

### Other indexes and config

```bash
pip install --index-url https://my.index/simple/ pkg
pip install --extra-index-url ...         # caution: dependency confusion risk
pip config list
```

`pip.conf` (or `PIP_*` environment variables) sets defaults. Prefer a single trusted private index or `--index-strategy` features in uv over `--extra-index-url` mixing, because a public package with the same name as an internal one can be pulled by mistake (dependency confusion).

### requirements.txt reality

`pip freeze` pins everything including transitive dependencies, but it mixes your direct dependencies with their dependencies in one flat list, so you cannot tell what you asked for and what came along. That is the problem lock-file tools solve (sections 4, 5 and 6).

---

## 4. Locking Dependencies with pip-tools

`pip-tools` adds a clean two-file workflow on top of pip.

1. You write only your **direct** dependencies in `requirements.in`.
2. `pip-compile` resolves the full tree and writes a fully pinned `requirements.txt`.
3. `pip-sync` makes the environment match that file exactly.

```bash
pip install pip-tools
```

```
# requirements.in
requests>=2.31
flask
```

```bash
pip-compile requirements.in -o requirements.txt
pip-compile --generate-hashes requirements.in      # add hashes for integrity
pip-compile --upgrade                              # refresh all pins
pip-compile --upgrade-package flask                # refresh one
pip-sync requirements.txt                          # install exactly; removes extras
```

Real output (head of the generated file from running it):

```
# This file is autogenerated by pip-compile with Python 3.9
# by the following command:
#
#    pip-compile --output-file=requirements.txt requirements.in
#
blinker==1.9.0
    # via flask
certifi==2026.11.20
    # via requests
charset-normalizer==3.5.3
    # via requests
```

The `# via` comments record why each package is present. Separate files for development (`requirements-dev.in` containing `-c requirements.txt` to keep versions consistent) are the usual convention.

Why locking matters: a range like `requests>=2.31` resolves differently next month. A lock file freezes the exact versions (and optionally hashes), so every developer, CI run and production image installs the same thing. This is the foundation of reproducible builds (section 18).

---

## 5. pyproject.toml and PEP 621

`pyproject.toml` is the single configuration file for Python projects. It has three kinds of tables:

| Table | Standard | Purpose |
|---|---|---|
| `[build-system]` | PEP 517/518 | which backend builds the project |
| `[project]` | PEP 621 | package metadata and dependencies |
| `[tool.<name>]` | by each tool | configuration of Ruff, pytest, mypy, coverage... |

A complete example:

```toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "greeter-demo"
version = "0.1.0"
description = "Demo"
readme = "README.md"
requires-python = ">=3.9"
license = { text = "MIT" }
authors = [{ name = "Ada", email = "ada@example.com" }]
classifiers = ["Programming Language :: Python :: 3"]
dependencies = ["requests>=2.31"]

[project.optional-dependencies]       # extras: pip install "greeter-demo[dev]"
dev = ["pytest"]

[project.scripts]                     # console commands (section 10)
greet = "greeter.cli:main"

[project.urls]
Homepage = "https://example.com"

[tool.setuptools.packages.find]
where = ["src"]
```

This exact file (without readme and license lines) built successfully with `python -m build` in the local check.

Key fields:

- `name`: the distribution name on PyPI (hyphens/underscores/case are normalized, so `Greeter_Demo` equals `greeter-demo`). The import name can differ (`import greeter`).
- `dynamic = ["version"]`: let the build backend compute the field (for example from a git tag or from `__version__`).
- `requires-python`: tells pip which interpreters are supported; resolvers use it.
- `dependencies`: runtime requirements with version ranges (not exact pins for libraries).
- `[project.optional-dependencies]`: **extras**, installed with `pip install "pkg[extra]"`.
- `[dependency-groups]` (PEP 735): groups that are **not** part of the published metadata (see section 8).

Libraries should declare **ranges** (compatible with other packages); applications should additionally use a **lock file** with exact pins.

Build backends: `setuptools` (the long-time default), `hatchling`, `flit-core`, `poetry-core`, `pdm-backend`, `maturin` (Rust extensions), `scikit-build-core` (C/C++). All speak the same standard interface, so the frontend (`pip`, `build`, `uv`) does not care which one you choose.

---

## 6. uv

`uv` (by Astral, written in Rust) is a very fast replacement for pip, pip-tools, virtualenv, pyenv and (increasingly) Poetry-style project management, in one binary. It was not installed on the local machine, so the commands in this section are unverified locally and reflect its documented CLI.

### Install

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh     # standalone installer
brew install uv                                      # or via Homebrew
pipx install uv
```

### Project workflow

```bash
uv init myapp                    # create pyproject.toml, .python-version, main.py
cd myapp
uv add fastapi "uvicorn[standard]"   # edits pyproject.toml, updates uv.lock, installs into .venv
uv add --dev pytest ruff mypy        # adds to the dev dependency group
uv remove requests
uv sync                              # make .venv match uv.lock exactly
uv sync --frozen                     # do not update the lock (CI)
uv lock                              # (re)resolve and write uv.lock
uv lock --upgrade-package fastapi
uv run python main.py                # run inside the project environment (auto-syncs)
uv run pytest
uv run --with httpx python script.py # add a temporary dependency
uv tree                              # dependency tree
uv build                             # build sdist and wheel
uv publish                           # upload to PyPI
```

`uv run` creates or updates `.venv` as needed, so you rarely activate it manually.

### pip-compatible interface

```bash
uv venv                              # create .venv (fast)
uv pip install requests              # same as pip, much faster
uv pip compile requirements.in -o requirements.txt   # pip-tools replacement
uv pip sync requirements.txt
```

### Python versions

```bash
uv python list                       # available interpreters
uv python install 3.13               # download a managed Python
uv python pin 3.12                   # writes .python-version
uv venv --python 3.12
```

### Scripts and tools

```bash
uv run script.py                     # script with inline metadata (PEP 723)
uv tool install ruff                 # install a CLI tool in its own isolated env (like pipx)
uvx ruff check .                     # run a tool once without installing (uv tool run)
```

PEP 723 inline script metadata lets a single file declare its dependencies:

```python
# /// script
# requires-python = ">=3.12"
# dependencies = ["httpx"]
# ///
import httpx
print(httpx.get("https://example.com").status_code)
```

`uv run script.py` then builds a temporary environment automatically.

### uv workspaces

For monorepos with multiple packages, `[tool.uv.workspace] members = ["packages/*"]` in the root `pyproject.toml` gives all members one shared `uv.lock`.

---

## 7. Poetry

Poetry manages dependencies, virtual environments, locking, building and publishing with one tool. It is widely used in existing projects. Commands below are unverified locally (Poetry was not installed).

```bash
pipx install poetry                       # recommended install method
poetry new myapp                          # scaffold
poetry init                               # add Poetry to an existing project
poetry add fastapi
poetry add --group dev pytest ruff
poetry remove fastapi
poetry install                            # install from poetry.lock
poetry install --without dev              # production install
poetry update                             # update within constraints and re-lock
poetry lock                               # re-resolve
poetry run pytest                         # run inside the env
poetry shell                              # (in Poetry 2 use the shell plugin or `poetry env activate`)
poetry env info
poetry build
poetry publish
```

A Poetry `pyproject.toml` (Poetry 2 supports the standard `[project]` table):

```toml
[project]
name = "myapp"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["fastapi>=0.110"]

[tool.poetry.group.dev.dependencies]
pytest = "^8.0"

[build-system]
requires = ["poetry-core>=2.0"]
build-backend = "poetry.core.masonry.api"
```

Older Poetry (1.x) puts dependencies under `[tool.poetry.dependencies]` with a `python = "^3.11"` line and its own caret syntax: `^1.2.3` means `>=1.2.3,<2.0.0`, and `~1.2.3` means `>=1.2.3,<1.3.0`. Caret is Poetry-specific; pip does not understand it.

Commit `poetry.lock`. Poetry creates its venvs outside the project by default; set `poetry config virtualenvs.in-project true` to get a local `.venv`.

### Choosing between them

| | pip + pip-tools | uv | Poetry |
|---|---|---|---|
| Speed | baseline | much faster | slower resolver |
| Lock file | requirements.txt | uv.lock (cross-platform) | poetry.lock |
| Manages Python versions | no | yes | no |
| Build and publish | via build/twine | built in | built in |
| Ecosystem maturity | universal | growing fast | mature |

For a new project today, `uv` is a strong default; use whatever the team already has if a project exists.

---

## 8. Lock Files and Dependency Groups

### Lock files

A **lock file** records the exact resolved version of every direct and transitive dependency, often with file hashes and the resolved index URL. It makes installs deterministic.

| Tool | File | Notes |
|---|---|---|
| pip-tools | `requirements.txt` | single platform/Python unless you compile per target |
| uv | `uv.lock` | universal: resolves for all platforms and Python versions at once |
| Poetry | `poetry.lock` | cross-platform |
| PDM | `pdm.lock` | cross-platform |
| (standard) | `pylock.toml` (PEP 751) | the standardized lock format, adopted by tools gradually |

Rules:

- **Applications**: commit the lock file and install from it in CI and Docker (`uv sync --frozen`, `poetry install`, `pip install -r requirements.txt`).
- **Libraries**: commit a lock for your own development and CI, but publish only ranges in `[project] dependencies`, because consumers will resolve their own set.
- Update on a schedule (Dependabot or Renovate pull requests) so upgrades are small and reviewed, not a once-a-year disaster.
- Install with `--require-hashes` (pip) or the tool's frozen mode to refuse unexpected content.

### Dependency groups (PEP 735)

`[dependency-groups]` declares sets of dependencies for development tasks that are **not** published as extras.

```toml
[dependency-groups]
dev = [
    "pytest>=8",
    "pytest-cov",
    "ruff",
    "mypy",
    { include-group = "docs" },
]
docs = ["mkdocs"]
lint = ["ruff", "mypy"]
```

```bash
uv sync --group lint
uv sync --no-dev
pip install --group dev           # pip 25.1+ supports dependency groups
```

Difference from extras: optional-dependencies (`pkg[extra]`) become part of the package metadata and are available to users who install it; dependency groups stay in the repository and exist for contributors, CI and tooling. Production images typically install runtime dependencies only.

---

## 9. Source Layout and Project Structure

Two common layouts:

```
flat layout                    src layout (recommended)
myapp/                         myapp/
  pyproject.toml                 pyproject.toml
  myapp/                         src/
    __init__.py                    myapp/
    api.py                           __init__.py
  tests/                             api.py
                                 tests/
```

### Why the src layout

With a flat layout, running `pytest` or `python` from the project root puts the root on `sys.path`, so `import myapp` finds your **source directory** even if the package is not installed correctly. You can ship a broken wheel (for example missing a file) while your tests still pass. With `src/`, the package is importable only after installation (`pip install -e .`), so tests exercise what users will actually get. It also stops accidental imports of local scripts and keeps tests out of the package.

```toml
[tool.setuptools.packages.find]
where = ["src"]
```

(Hatchling and uv_build detect `src/<name>` automatically.)

### A typical web application layout

```
myapi/
  pyproject.toml
  uv.lock
  README.md
  .python-version
  .gitignore
  .pre-commit-config.yaml
  Makefile
  Dockerfile
  alembic.ini
  migrations/
  src/myapi/
    __init__.py
    main.py            # app factory / ASGI app
    settings.py        # pydantic-settings
    api/               # routers
    models/            # SQLAlchemy models
    schemas/           # pydantic schemas
    services/          # business logic
    db.py
  tests/
```

Include data files (templates, SQL) with `package-data`/`include`, and verify with `unzip -l dist/*.whl` that they are in the wheel. Add `py.typed` (an empty file) in the package if you ship type hints so type checkers use them.

---

## 10. Entry Points and Console Scripts

An **entry point** advertises a callable by name. The most common kind is a console script: after installation, pip generates an executable in the environment's `bin/` that calls your function.

```toml
[project.scripts]
greet = "greeter.cli:main"          # command = "module.path:function"
```

```python
# src/greeter/cli.py
import sys

def main():
    name = sys.argv[1] if len(sys.argv) > 1 else "world"
    print(f"Hello, {name}!")
```

After `pip install .` (or `-e .`):

```
$ greet Ada
Hello, Ada!
```

This is what I got from a real build and install in a fresh venv. The wheel's `entry_points.txt` (inside `greeter_demo-0.1.0.dist-info`) holds the mapping, and the generated `bin/greet` is a tiny wrapper script.

Other entry point groups:

```toml
[project.gui-scripts]               # GUI apps on Windows (no console window)
mygui = "myapp.gui:main"

[project.entry-points."myframework.plugins"]   # plugin systems
cool = "mypkg.plugin:CoolPlugin"
```

Plugin discovery at runtime:

```python
from importlib.metadata import entry_points

for ep in entry_points(group="myframework.plugins"):   # 3.10+ keyword API
    plugin = ep.load()
```

pytest, Flask (`flask.commands`), Pygments and many tools use entry points for plugins.

Running a module as a script is a separate mechanism: `python -m myapp` runs `myapp/__main__.py`. Provide both for convenience. For parsing arguments use `argparse` (stdlib), `click`, or `typer`; for a web service the "console script" is often `myapi = "myapi.cli:app"` exposing commands like `serve` and `migrate`.

---

## 11. Building and Publishing Packages

### Wheels vs sdist

| | sdist (`.tar.gz`) | wheel (`.whl`) |
|---|---|---|
| Content | source files plus metadata | ready-to-install files |
| Install | must run the build backend first | just unpack and copy |
| Needs compiler for C extensions | yes | no (prebuilt) |
| Platform tags | none | `py3-none-any` (pure) or `cp312-manylinux_2_28_x86_64` (compiled) |

A pure-Python package ships one universal wheel (`py3-none-any`) plus an sdist. Packages with C/Rust extensions ship many wheels, one per platform and Python version, built with `cibuildwheel`.

Wheel name format: `{name}-{version}-{python tag}-{abi tag}-{platform tag}.whl`, for example `greeter_demo-0.1.0-py3-none-any.whl`.

### Build

```bash
python -m pip install build
python -m build                 # writes dist/*.tar.gz and dist/*.whl
python -m build --wheel
```

Real result for the sample project:

```
Successfully built greeter_demo-0.1.0.tar.gz and greeter_demo-0.1.0-py3-none-any.whl
```

Inspect the output before publishing:

```bash
unzip -l dist/*.whl                  # list files inside the wheel
tar tzf dist/*.tar.gz                # list files inside the sdist
```

The wheel from the sample contained `greeter/cli.py`, `greeter/__init__.py` and `greeter_demo-0.1.0.dist-info/{METADATA,WHEEL,entry_points.txt,RECORD,top_level.txt}`, and nothing from `tests/`.

### Publish

```bash
python -m pip install twine
twine check dist/*                                   # validate metadata and README rendering
twine upload --repository testpypi dist/*            # try on TestPyPI first
twine upload dist/*                                  # real PyPI
```

Authentication: use an **API token** (username `__token__`, password the token), never your account password. Better: **Trusted Publishing** (OIDC). Configure on PyPI that a specific GitHub Actions workflow may publish, then no long-lived secret exists:

```yaml
# .github/workflows/release.yml
on:
  push:
    tags: ["v*"]
jobs:
  publish:
    runs-on: ubuntu-latest
    environment: pypi
    permissions:
      id-token: write          # needed for trusted publishing
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v5
      - run: uv build
      - uses: pypa/gh-action-pypi-publish@release/v1
```

(Workflow is a template, unverified.)

Rules: you cannot re-upload the same version (files are immutable; you can only "yank" a bad release), so bump the version for every release. Publishing is irreversible and public, so test on TestPyPI. Private packages usually go to an internal index (GitLab/GitHub Packages, Artifactory, AWS CodeArtifact) with the same `twine`/`uv publish` flow.

For deployable web applications you normally do not publish to PyPI; you build a container image instead, but building a wheel for the app is still a clean way to produce an installable artifact.

---

## 12. Formatters and Linters

**Formatter**: rewrites code to a consistent style automatically (whitespace, quotes, line breaks). It ends style arguments.
**Linter**: analyzes code for bugs, bad practices and style violations without changing behavior (unused imports, undefined names, mutable default arguments).

### Ruff

Ruff is a Rust-based linter and formatter that replaces flake8 (plus dozens of plugins), isort, pyupgrade, and Black-compatible formatting, and is extremely fast.

```bash
pip install ruff            # or uv add --dev ruff / uvx ruff
ruff check .                # lint
ruff check --fix .          # apply safe fixes
ruff check --fix --unsafe-fixes .
ruff format .               # format (Black-compatible style)
ruff format --check .       # CI: fail if changes needed
ruff format --diff .
ruff rule F401              # explain a rule
```

Real output from linting and formatting a sloppy file:

```python
import os,sys
x = {"a":1,
  "b":2}
def f( a,b ): return a+b
```

```
I001 [*] Import block is un-sorted or un-formatted
F401 [*] `os` imported but unused
F401 [*] `sys` imported but unused
Found 3 errors.
[*] 3 fixable with `--fix`.
```

and `ruff format --diff` shows:

```diff
-import os,sys
-x = {"a":1,
-  "b":2}
-def f( a,b ): return a+b
+import os, sys
+
+x = {"a": 1, "b": 2}
+
+
+def f(a, b):
+    return a + b
```

(The exact default rule set varies by Ruff version, so select rules explicitly.) Configuration:

```toml
[tool.ruff]
line-length = 88
target-version = "py312"
src = ["src", "tests"]

[tool.ruff.lint]
select = [
    "E", "W",      # pycodestyle
    "F",           # pyflakes
    "I",           # isort (import sorting)
    "B",           # flake8-bugbear
    "UP",          # pyupgrade (modernize syntax)
    "SIM",         # simplifications
    "S",           # bandit-style security checks
    "N",           # pep8-naming
    "C4",          # comprehensions
    "RUF",         # ruff-specific
]
ignore = ["E501"]                       # line length handled by formatter

[tool.ruff.lint.per-file-ignores]
"tests/*" = ["S101"]                    # allow assert in tests
```

Suppress a single line with `# noqa: E501` (give the code, never a bare `# noqa`).

### Black and isort

Black is the original "uncompromising" formatter; almost no options (line length, target versions). Ruff's formatter mirrors it, but Black remains common. isort sorts imports into stdlib, third-party and first-party groups.

```bash
black .                      # format
black --check --diff .       # CI mode
isort .                      # sort imports
```

```toml
[tool.black]
line-length = 88

[tool.isort]
profile = "black"            # avoid conflicts with Black
```

Black 25.11 was used locally. When using both, always set isort's `profile = "black"`.

### flake8 and pylint

`flake8` checks pycodestyle, pyflakes and complexity; its strength is a plugin ecosystem (`flake8-bugbear`, `flake8-bandit`...), and it does not read `pyproject.toml` natively (use `.flake8` or the `Flake8-pyproject` plugin). `pylint` is much more thorough, slower and noisier, with scoring and design checks. Ruff implements most rules of both; teams that want pylint's deeper analysis run it in addition.

### Which to choose

New projects: **Ruff for lint and format**. Existing projects with Black, isort and flake8 can migrate gradually; Ruff's docs list the rule-by-rule equivalents.

---

## 13. Type Checkers

Type hints (PEP 484 and later) describe the types of variables and function signatures. Python does not enforce them at runtime. A **static type checker** reads the hints and reports mismatches before you run anything, catching a whole category of bugs (passing `None` where a `str` is required, misspelled attributes).

```python
def greet(name: str, times: int = 1) -> str:
    return ("Hello " + name) * times

greet("Ada", "3")          # checker: Argument 2 has incompatible type "str"; expected "int"
```

| Checker | Notes |
|---|---|
| **mypy** | the reference implementation; configurable, plugin system (pydantic, SQLAlchemy, Django stubs) |
| **pyright** (and Pylance in VS Code) | fast, strict inference, good editor experience; run via `pyright` CLI or `basedpyright` |
| **pyrefly**, **ty** | newer Rust-based checkers from Meta and Astral; fast, still maturing |
| **pytype** (Google) | infers types without annotations; less used |

```bash
pip install mypy
mypy src/                    # check
mypy --strict src/           # strictest preset
```

Configuration:

```toml
[tool.mypy]
python_version = "3.12"
strict = true
warn_unused_ignores = true
plugins = ["pydantic.mypy"]

[[tool.mypy.overrides]]
module = ["untyped_lib.*"]
ignore_missing_imports = true
```

Practical advice:

- Adopt gradually: start by checking only new modules, then raise strictness per package (`disallow_untyped_defs`).
- Third-party libraries without hints need stub packages (`types-requests`, `types-PyYAML`); modern libraries ship their own with a `py.typed` marker.
- Use `# type: ignore[error-code]` sparingly and with the code.
- Modern syntax: `list[int]` (3.9+), `str | None` (3.10+), `typing.Self` (3.11), `type Alias = ...` and `def f[T](x: T) -> T` (3.12, PEP 695), and `typing.override` (3.12). FastAPI and pydantic actually use hints at runtime to validate requests, which is a strong reason to keep them accurate.
- Run the type checker in CI and in pre-commit.

A real pitfall I ran into while testing: SQLAlchemy 2.0's `Mapped[str | None]` annotations are evaluated at class-creation time, so on Python 3.9 (where `X | Y` on types does not exist) they fail with `Could not resolve all types within mapped annotation`. Use `Optional[str]` on 3.9, or target 3.10+.

---

## 14. pre-commit Hooks

`pre-commit` runs checks automatically on `git commit`, on only the staged files, so unformatted or broken code never enters history.

```bash
pip install pre-commit        # or uv tool install pre-commit
pre-commit install            # installs .git/hooks/pre-commit
pre-commit run --all-files    # run on everything (do this in CI too)
pre-commit autoupdate         # bump hook versions
```

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files
      - id: detect-private-key

  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.8.0
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format

  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.13.0
    hooks:
      - id: mypy
        additional_dependencies: [types-requests]
```

(The `rev` values are examples; run `pre-commit autoupdate` to get current ones.)

Behavior to know:

- Each hook runs in its own isolated environment that pre-commit builds and caches, independent of your project venv; for type checkers needing your dependencies, use `repo: local` with `language: system` or `uv run`.
- If a hook modifies files, the commit is aborted; stage the changes and commit again.
- `git commit --no-verify` bypasses the hooks; so CI must run the same checks (`pre-commit run --all-files`), because local hooks are optional.
- pre-commit.ci can run and auto-fix on pull requests.

---

## 15. Task Runners: Makefile, just, tox and nox

Developers need short commands for repeated tasks (test, lint, run the server). A task runner gives the project one documented entry point, used identically locally and in CI.

### Makefile

```make
.PHONY: install lint test run

install:
	uv sync

lint:
	ruff check .
	ruff format --check .
	mypy src

test:
	pytest -q --cov=myapp

run:
	uvicorn myapp.main:app --reload
```

`make test`. Recipes must be indented with a **tab**, not spaces. Make is installed on macOS and Linux but not on plain Windows.

### just

`just` is a modern command runner with a Makefile-like syntax but friendlier (no tab problems, arguments, cross-platform).

```just
# justfile
default: test

lint:
    ruff check .
    ruff format --check .

test *args:
    pytest {{args}}

serve:
    uvicorn myapp.main:app --reload
```

`just test -k login`.

### tox and nox

These create fresh virtual environments to run your tests, often across several Python versions, simulating a clean install. This catches missing dependencies and packaging mistakes.

```ini
# tox.ini
[tox]
envlist = py311, py312, py313, lint

[testenv]
deps = pytest
commands = pytest {posargs}

[testenv:lint]
deps = ruff
commands = ruff check .
```

```bash
tox                    # all environments
tox -e py312           # one
```

`nox` expresses the same idea in plain Python, which is more flexible:

```python
# noxfile.py
import nox

@nox.session(python=["3.11", "3.12", "3.13"])
def tests(session):
    session.install(".[dev]")
    session.run("pytest")

@nox.session
def lint(session):
    session.install("ruff")
    session.run("ruff", "check", ".")
```

```bash
nox -s tests
```

With uv, `uv run` plus a matrix in CI often replaces tox for applications; tox and nox remain valuable for libraries that must support many Python versions.

---

## 16. Versioning

### Semantic versioning

`MAJOR.MINOR.PATCH` (for example `2.4.1`):

- **PATCH**: backward-compatible bug fixes.
- **MINOR**: backward-compatible new features.
- **MAJOR**: breaking changes.

PEP 440 is the formal version syntax Python tools understand, including pre-releases (`1.0.0a1`, `1.0.0b2`, `1.0.0rc1`), post-releases (`1.0.0.post1`) and dev releases (`1.0.0.dev3`). Pre-releases are not installed by default unless requested (`pip install --pre`). **Calendar versioning** (CalVer, such as `2025.3.1`) is another style used by pip itself and many tools.

### Single source of truth for the version

Avoid keeping the version in three places. Options:

```toml
# Option 1: static in pyproject.toml, read at runtime
[project]
version = "0.1.0"
```

```python
from importlib.metadata import version
__version__ = version("greeter-demo")      # reads installed metadata
```

```toml
# Option 2: derive from git tags (setuptools-scm, hatch-vcs)
[build-system]
requires = ["setuptools>=68", "setuptools-scm"]
build-backend = "setuptools.build_meta"

[project]
dynamic = ["version"]

[tool.setuptools_scm]
```

With setuptools-scm, tagging `v1.2.0` and building produces version `1.2.0`; commits after the tag get dev versions like `1.2.1.dev3+g1a2b3c`.

Bump tools: `bump-my-version`, `uv version --bump minor` (uv), `poetry version minor`. Keep a `CHANGELOG.md` (Keep a Changelog format) and automate release notes from conventional commits if you like (`commitizen`, `release-please`).

### Constraining dependencies sensibly

For libraries, use a lower bound you have tested and an upper bound only when you know of a break: `requests>=2.31,<3`. Tight `==` pins in a library cause installation conflicts for users; leave exact pins to applications' lock files.

---

## 17. Managing Python Versions

You often need several interpreters: the version production runs, plus the versions a library supports.

### pyenv (macOS/Linux)

pyenv compiles and manages interpreters in `~/.pyenv` and switches by shims.

```bash
brew install pyenv
pyenv install --list | grep " 3.13"
pyenv install 3.13.1
pyenv global 3.12.8              # default for the user
pyenv local 3.13.1               # writes .python-version in this directory
pyenv versions
```

It builds from source, which needs system build dependencies (OpenSSL, zlib) and takes a few minutes. Windows has `pyenv-win` and the `py` launcher (`py -3.12 -m venv .venv`).

### uv python

uv downloads prebuilt, relocatable interpreters (from python-build-standalone), so installs take seconds and need no compiler.

```bash
uv python install 3.12 3.13
uv python list --only-installed
uv python pin 3.12                # writes .python-version
uv venv --python 3.13
uv run --python 3.13 pytest       # run under a specific version
```

`.python-version` is the file both pyenv and uv read to choose the interpreter for a directory. Commit it so the team agrees.

### Choosing and upgrading

- Use a currently supported release (CPython supports each minor version for about five years: roughly 18 months of bug fixes then security fixes only). Check `python.org/downloads` for the support status of your version.
- Declare `requires-python` so installers refuse unsupported interpreters.
- Match local, CI and production versions (Docker base image tag like `python:3.12-slim`).
- Notable version milestones: 3.10 `match` statement and `X | Y` unions; 3.11 faster interpreter, `tomllib`, exception groups; 3.12 type parameter syntax and better error messages; 3.13 experimental free-threaded (no-GIL) build and experimental JIT, with a new interactive REPL.
- To test a free-threaded build: `uv python install 3.13t`, and many compiled dependencies must provide compatible wheels (unverified locally).

---

## 18. Reproducible Builds and Docker

A build is **reproducible** if the same inputs produce the same installed environment, regardless of when or where you run it. Ingredients:

1. Pin the Python version (`.python-version`, Docker tag, ideally with a digest).
2. Lock all dependencies, with hashes (`uv.lock`, `poetry.lock`, or `pip-compile --generate-hashes`).
3. Install from the lock in a frozen mode (never resolve in CI/production).
4. Pin build tools and base images; avoid `latest` tags.
5. Avoid network at runtime; vendor or cache wheels if needed.

### A good Dockerfile for a uv-managed web app

```dockerfile
FROM python:3.12-slim AS builder
COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv
WORKDIR /app
ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy
# 1. dependencies first: this layer is cached until the lock changes
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev --no-install-project
# 2. then the source
COPY src ./src
RUN uv sync --frozen --no-dev

FROM python:3.12-slim
WORKDIR /app
RUN useradd --create-home appuser
COPY --from=builder /app/.venv /app/.venv
COPY --from=builder /app/src /app/src
ENV PATH="/app/.venv/bin:$PATH" PYTHONUNBUFFERED=1
USER appuser
CMD ["uvicorn", "myapi.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

(Template, not built here; pin the `uv` image to a version tag in real projects.)

With plain pip the equivalent is `pip install --no-cache-dir -r requirements.txt` after copying only that file first. Always add a `.dockerignore` (`.venv`, `.git`, `__pycache__`, `.env`) and run as a non-root user.

### Environment variables worth knowing

`PYTHONDONTWRITEBYTECODE=1` (no `.pyc` files), `PYTHONUNBUFFERED=1` (logs appear immediately), `PIP_NO_CACHE_DIR=1`, `PIP_DISABLE_PIP_VERSION_CHECK=1`.

### Gotcha: "works on my machine"

Usual causes: an unpinned transitive dependency changed, a different Python minor version, a package installed globally and forgotten from `pyproject.toml`, OS-specific wheels. Locking and CI on a clean environment catch these.

---

## 19. Dependency Security

Your application runs code from hundreds of packages. Their vulnerabilities and malicious uploads are your problem.

### pip-audit

`pip-audit` (maintained under the PyPA umbrella) checks installed or pinned packages against vulnerability databases (PyPI advisory data, OSV).

```bash
pip install pip-audit
pip-audit                          # audit the current environment
pip-audit -r requirements.txt      # audit a requirements file
pip-audit --fix                    # upgrade vulnerable packages where possible
pip-audit --strict                 # fail on any error
```

Real output on the pinned file from section 4 (excerpt):

```
urllib3  2.6.3   PYSEC-2026-142  2.7.0
urllib3  2.6.3   PYSEC-2026-141  2.7.0
urllib3  2.6.3   PYSEC-2026-4177 2.8.0
```

Columns are package, installed version, advisory id and the fixed-in version. The exit code is non-zero when vulnerabilities are found, so CI fails. (The advisory IDs shown came from the sandbox date; your output will differ.) Alternatives and complements: `safety`, GitHub Dependabot alerts, OSV-Scanner, and Trivy or Grype for container images.

### Static security checks

Ruff's `S` rules (from flake8-bandit) or `bandit` flag insecure code patterns: `eval`, `pickle.loads`, `subprocess(shell=True)`, hard-coded passwords, `yaml.load` without a safe loader, disabled TLS verification.

### Supply chain hygiene

- Install only from trusted indexes; avoid `--extra-index-url` with a public fallback for internal names.
- **Typosquatting**: double check package names (`reqeusts`, `python-dateutil` vs lookalikes).
- Use hashes (`--require-hashes`) and lock files so content cannot silently change.
- Review new dependencies: maintenance status, download numbers, repository link.
- Prefer trusted publishing and 2FA on your own PyPI account.
- Keep dependencies updated with Dependabot or Renovate and run tests on the proposed upgrades.
- Generate an SBOM (`cyclonedx-py`) if customers or regulators ask.
- Keep secrets out of the repository: `detect-secrets`, `gitleaks`, and pre-commit's `detect-private-key` hook. Rotate any leaked key at once; removing it from history is not enough.

---

## 20. A Complete Project Setup Workflow

Putting it all together for a new web API with uv, Ruff, mypy, pytest and pre-commit (commands unverified locally unless noted; the build and ruff parts were verified separately).

```bash
uv init --package myapi            # src layout with a console script
cd myapi
uv python pin 3.12
uv add fastapi "uvicorn[standard]" "sqlalchemy>=2" pydantic-settings
uv add --dev pytest pytest-cov httpx ruff mypy pre-commit pip-audit
```

Add tool configuration to `pyproject.toml`:

```toml
[tool.ruff]
line-length = 88
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "I", "B", "UP", "S"]

[tool.mypy]
strict = true

[tool.pytest.ini_options]
addopts = "-ra --strict-markers"
testpaths = ["tests"]
```

```bash
uv run pre-commit install
uv run ruff check . && uv run ruff format --check .
uv run mypy src
uv run pytest
uv build
```

And a CI job that runs the same commands:

```yaml
name: ci
on: [push, pull_request]
jobs:
  checks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v5
      - run: uv sync --frozen
      - run: uv run ruff check .
      - run: uv run ruff format --check .
      - run: uv run mypy src
      - run: uv run pytest --cov=myapi
      - run: uv run pip-audit
```

Common mistakes to avoid across this note:

- Installing packages globally or with `sudo`.
- Committing `.venv`, `.env` or `dist/`.
- Using `pip freeze` output as hand-edited dependency declarations.
- Pinning exact versions in a library.
- Not running the formatter and linter in CI (hooks are bypassable).
- Publishing without `twine check` or a TestPyPI trial.
- Different Python versions locally and in production.

---

## Quick Cheat Sheet

```bash
# environments
python3 -m venv .venv && source .venv/bin/activate
python -m pip install -r requirements.txt ; pip install -e ".[dev]"
pip freeze ; pip list --outdated ; pip check

# pip-tools
pip-compile requirements.in -o requirements.txt ; pip-sync

# uv
uv init | uv add pkg | uv add --dev pkg | uv remove pkg
uv sync [--frozen] | uv lock | uv run cmd | uv tree
uv python install 3.13 | uv python pin 3.12
uv build | uv publish | uvx tool | uv tool install tool

# poetry
poetry add pkg | poetry add --group dev pkg | poetry install | poetry run cmd | poetry build | poetry publish

# build and publish
python -m build ; twine check dist/* ; twine upload dist/*

# quality
ruff check --fix . ; ruff format . ; black . ; isort . ; mypy src ; pre-commit run --all-files
pip-audit -r requirements.txt
```

| Topic | Remember |
|---|---|
| venv | one per project, `.venv`, never commit, activation only edits PATH |
| `pyproject.toml` | `[build-system]` + `[project]` (PEP 621) + `[tool.*]` |
| Libraries vs apps | libraries: version ranges; applications: lock file with exact pins |
| Extras vs groups | extras ship in metadata; dependency groups (PEP 735) are for dev only |
| sdist vs wheel | source archive vs prebuilt install format; publish both |
| Entry point | `[project.scripts] cmd = "pkg.mod:func"` |
| src layout | forces tests to run against the installed package |
| Ruff | linter + formatter + import sorter in one fast tool |
| Reproducibility | pin Python, lock deps with hashes, install frozen, pin images |
| Security | pip-audit, hashes, trusted publishing, review new dependencies |

---

## Practice Questions

**1. Why should you not commit a virtual environment, and what do you commit instead?**

<details><summary>Answer</summary>

A venv contains absolute paths and platform-specific binaries, so it does not work on another machine and bloats the repository. Commit the dependency declaration (`pyproject.toml`) and a lock file (`uv.lock`, `poetry.lock`, or a compiled `requirements.txt`), and add `.venv/` to `.gitignore`.
</details>

**2. What does activating a virtual environment actually do?**

<details><summary>Answer</summary>

It prepends the venv's `bin` (or `Scripts`) directory to `PATH` and changes the prompt, so `python` and `pip` resolve to the venv's copies. You can skip activation by calling `.venv/bin/python` directly.
</details>

**3. What is the difference between `requirements.in` and `requirements.txt` in a pip-tools workflow?**

<details><summary>Answer</summary>

`requirements.in` lists only your direct dependencies, usually with loose ranges. `pip-compile` resolves them and writes `requirements.txt` containing every package (direct and transitive) pinned to exact versions, with `# via` comments explaining why each is present. `pip-sync` installs exactly that file.
</details>

**4. Differentiate `[project.optional-dependencies]` from `[dependency-groups]`.**

<details><summary>Answer</summary>

Optional dependencies (extras) are part of the published package metadata and users can install them with `pip install "pkg[extra]"`. Dependency groups (PEP 735) are not published; they exist for contributors and tooling (dev, lint, docs) and are installed with tools like `uv sync --group dev`.
</details>

**5. What is the benefit of the src layout?**

<details><summary>Answer</summary>

The package is importable only once installed, so tests run against what users will receive rather than against the source directory that happens to be on `sys.path`. It catches packaging mistakes such as missing files and avoids accidental imports of local scripts.
</details>

**6. Write the pyproject.toml lines that create a command `greet` calling `main()` in `greeter/cli.py`.**

<details><summary>Answer</summary>

```toml
[project.scripts]
greet = "greeter.cli:main"
```

After installation, pip generates a `greet` executable in the environment's `bin` directory.
</details>

**7. Explain sdist versus wheel and which commands build and publish them.**

<details><summary>Answer</summary>

An sdist (`.tar.gz`) is a source archive that must be built on install; a wheel (`.whl`) is a prebuilt, ready-to-unpack distribution, with platform tags when it contains compiled code. `python -m build` produces both in `dist/`; `twine check dist/*` validates them and `twine upload dist/*` (or `uv publish`, or trusted publishing from CI) uploads them. Versions are immutable once uploaded.
</details>

**8. What is the difference between a formatter and a linter, and which single tool can do both?**

<details><summary>Answer</summary>

A formatter rewrites layout (spacing, quotes, line breaks) to a consistent style without changing behavior; a linter analyzes code for bugs and bad practices such as unused imports and undefined names. Ruff provides both (`ruff check` and `ruff format`) and also replaces isort and many flake8 plugins.
</details>

**9. Why does `git commit --no-verify` make CI checks necessary even when pre-commit is configured?**

<details><summary>Answer</summary>

Pre-commit hooks run locally and can be skipped or never installed, so they are a convenience, not enforcement. CI should run the same checks (for example `pre-commit run --all-files`) and block merging on failure.
</details>

**10. List three practices that make a Python build reproducible.**

<details><summary>Answer</summary>

Pin the Python version (`.python-version`, specific Docker tag); lock all dependencies, ideally with hashes, and install them in frozen mode (`uv sync --frozen`, `pip install --require-hashes -r requirements.txt`); pin base images and build tools instead of using `latest`. Installing from the lock in CI and production guarantees the same package set everywhere.
</details>
