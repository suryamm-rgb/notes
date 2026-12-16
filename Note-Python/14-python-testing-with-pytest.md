# Python Testing with pytest

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Test and the Testing Pyramid](#1-why-test-and-the-testing-pyramid)
2. [unittest Basics](#2-unittest-basics)
3. [Getting Started with pytest](#3-getting-started-with-pytest)
4. [Assertions and Testing Exceptions](#4-assertions-and-testing-exceptions)
5. [Fixtures](#5-fixtures)
6. [Fixture Scope, Teardown and conftest](#6-fixture-scope-teardown-and-conftest)
7. [Parametrize](#7-parametrize)
8. [Marks: skip, xfail and custom markers](#8-marks-skip-xfail-and-custom-markers)
9. [Built-in Fixtures: tmp_path, monkeypatch, capsys](#9-built-in-fixtures-tmp_path-monkeypatch-capsys)
10. [Mocking with unittest.mock](#10-mocking-with-unittestmock)
11. [pytest-mock](#11-pytest-mock)
12. [Testing Async Code](#12-testing-async-code)
13. [Testing Web Apps](#13-testing-web-apps)
14. [Database Test Strategies](#14-database-test-strategies)
15. [Factories with factory_boy](#15-factories-with-factory_boy)
16. [Coverage](#16-coverage)
17. [Property-Based Testing with Hypothesis](#17-property-based-testing-with-hypothesis)
18. [TDD Flow](#18-tdd-flow)
19. [Test Organization and Configuration](#19-test-organization-and-configuration)
20. [Running Tests in CI](#20-running-tests-in-ci)
21. [Quick Cheat Sheet](#quick-cheat-sheet)
22. [Practice Questions](#practice-questions)

---

## 1. Why Test and the Testing Pyramid

An automated test is a program that runs your code and checks that it behaves as you expect. For a web backend, tests are what let you change code on Friday without fearing Monday.

What tests buy you:

- **Regression safety**: a bug fixed once stays fixed.
- **Fearless refactoring**: you can restructure code and see at once whether behavior changed.
- **Executable documentation**: a test shows how a function is meant to be called.
- **Design pressure**: code that is hard to test (hidden globals, hard-wired network calls) is usually badly designed.

### The testing pyramid

```
            /\
           /  \        few   End-to-end (browser, whole stack, slow, flaky)
          /----\
         /      \      some  Integration (app + real DB, HTTP client against the app)
        /--------\
       /          \    many  Unit (one function/class, no I/O, milliseconds)
      /------------\
```

| Kind | Scope | Speed | Typical Python tools |
|---|---|---|---|
| Unit | A function or class in isolation | ms | pytest, unittest.mock |
| Integration | Several parts together (route + service + DB) | 10s of ms | pytest, TestClient, a test database |
| End-to-end | Real browser or real deployed system | seconds | Playwright, Selenium |

Rule of thumb: many fast unit tests, a healthy number of integration tests for the web layer and database, and a handful of end-to-end smoke tests.

### What makes a good test

- **Fast**: a suite that takes minutes does not get run.
- **Deterministic**: same result every run (no dependence on the clock, random numbers, network, test order).
- **Isolated**: one test does not depend on another test's leftovers.
- **Readable**: follows Arrange, Act, Assert (also written Given, When, Then).
- **Tests behavior, not implementation**: it survives refactoring.

---

## 2. unittest Basics

`unittest` ships in the standard library and follows the xUnit tradition (JUnit in Java). You write classes that inherit `unittest.TestCase`, and test methods start with `test`.

```python
# calc.py
def divide(a, b):
    if b == 0:
        raise ValueError("b must not be zero")
    return a / b
```

```python
# test_calc_unittest.py
import unittest
from calc import divide

class DivideTests(unittest.TestCase):
    def setUp(self):              # runs before EACH test
        self.base = 10

    def tearDown(self):           # runs after EACH test
        pass

    def test_divide(self):
        self.assertEqual(divide(self.base, 2), 5)

    def test_divide_by_zero(self):
        with self.assertRaises(ValueError):
            divide(1, 0)

if __name__ == "__main__":
    unittest.main()
```

Run it:

```bash
python -m unittest                      # discovers test*.py files
python -m unittest -v test_calc_unittest
python -m unittest test_calc_unittest.DivideTests.test_divide
```

Common assertion methods:

| Method | Checks |
|---|---|
| `assertEqual(a, b)` / `assertNotEqual` | `a == b` |
| `assertTrue(x)` / `assertFalse(x)` | truthiness |
| `assertIs(a, b)` / `assertIsNone(x)` | identity |
| `assertIn(a, b)` | `a in b` |
| `assertAlmostEqual(a, b, places=7)` | floats |
| `assertRaises(Exc)` | exception raised (context manager) |
| `assertCountEqual(a, b)` | same elements, any order |

Class-level and module-level hooks: `setUpClass`/`tearDownClass` (classmethods) and `setUpModule`/`tearDownModule`. Use `self.subTest(...)` inside a loop to report each case separately.

Why most people move to pytest: plain `assert` instead of ~30 `assertX` methods, fixtures instead of `setUp`/`tearDown`, `parametrize`, richer failure output, and a huge plugin ecosystem. pytest can run `unittest.TestCase` classes unchanged, so migration can be gradual. Django's built-in test runner is unittest-based (see section 13).

---

## 3. Getting Started with pytest

Install into your project's virtual environment (never globally):

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install pytest
```

### Discovery rules

pytest collects:

- files named `test_*.py` or `*_test.py`,
- inside them: functions named `test_*`, and methods named `test_*` in classes named `Test*` (the class must not have an `__init__`).

```python
# test_calc.py
from calc import divide

def test_divide():
    assert divide(6, 3) == 2
```

```bash
pytest                      # run everything under the current directory
pytest -q                   # quiet
pytest -v                   # verbose: one line per test
pytest test_calc.py         # one file
pytest test_calc.py::test_divide          # one test (node id)
pytest -k "divide and not zero"          # name expression
pytest -m slow              # by marker
pytest -x                   # stop at first failure
pytest --maxfail=3
pytest --lf                 # re-run only last failures
pytest --ff                 # failures first
pytest -s                   # do not capture stdout (show print output)
pytest --durations=5        # show the 5 slowest tests
pytest -p no:randomly       # disable a plugin
python -m pytest            # also adds the current dir to sys.path
```

### Reading a failure

With a deliberately wrong test `assert divide(1, 2) == 0.6`, real output (pytest 8.4):

```
FAILED test_calc.py::test_fail - assert 0.5 == 0.6

    def test_fail():
>       assert divide(1, 2) == 0.6
E       assert 0.5 == 0.6
E        +  where 0.5 = divide(1, 2)

1 failed, 14 passed, 1 xfailed in 3.06s
```

pytest rewrites `assert` statements at import time so it can show the intermediate values (`where 0.5 = divide(1, 2)`). This works only on plain `assert`. Do not wrap assertions in helper functions in a module that pytest does not rewrite unless you register it with `pytest.register_assert_rewrite`.

### Exit codes

| Code | Meaning |
|---|---|
| 0 | all passed |
| 1 | some tests failed |
| 2 | interrupted by user |
| 3 | internal error |
| 4 | command-line usage error |
| 5 | no tests collected |

CI systems rely on a non-zero exit code to fail a build.

---

## 4. Assertions and Testing Exceptions

### Plain assert

```python
def test_assertions():
    assert 1 + 1 == 2
    assert "py" in "python"
    assert [1, 2, 3] == [1, 2, 3]
    assert {"a": 1} == {"a": 1}
    assert not []
```

pytest shows diffs for lists, dicts, strings and sets, which makes long comparisons easy to debug.

### Floats

Never compare floats with `==`.

```python
import pytest
import math

def test_float():
    assert 0.1 + 0.2 == pytest.approx(0.3)
    assert [0.1 + 0.2, 1.0] == pytest.approx([0.3, 1.0])
    assert math.isclose(0.1 + 0.2, 0.3)
    assert 100.04 == pytest.approx(100, rel=1e-3)   # relative tolerance
    assert 3.001 == pytest.approx(3, abs=0.01)      # absolute tolerance
```

### Testing exceptions with pytest.raises

```python
import pytest
from calc import divide

def test_divide_zero():
    with pytest.raises(ValueError):
        divide(1, 0)

def test_message():
    with pytest.raises(ValueError, match="zero"):          # regex search on str(exc)
        divide(1, 0)

def test_inspect_exception():
    with pytest.raises(ValueError) as excinfo:
        divide(1, 0)
    assert str(excinfo.value) == "b must not be zero"
    assert excinfo.type is ValueError
```

Gotchas:

- Put only the line that should raise inside the `with` block. If setup code inside the block raises the same exception type, the test passes for the wrong reason.
- Use `excinfo.value`, not `excinfo.message` (removed long ago).
- `match` uses `re.search`, so escape special characters with `re.escape(...)`.
- `pytest.raises(Exception)` is too broad; name the specific type.

### Exception groups and warnings

```python
def test_group():                       # Python 3.11+ exception groups, pytest 8+
    with pytest.RaisesGroup(ValueError):
        raise ExceptionGroup("x", [ValueError("a")])

def test_warns():
    import warnings
    with pytest.warns(DeprecationWarning, match="old"):
        warnings.warn("old api", DeprecationWarning)
```

`pytest.RaisesGroup` is unverified locally (needs 3.11+ and a recent pytest).

### Expected failures inside assertions on collections

```python
def test_unordered():
    assert sorted([3, 1, 2]) == [1, 2, 3]
    assert set([1, 2]) == {2, 1}
```

---

## 5. Fixtures

A **fixture** is a function that provides a test with something it needs: data, an object, a database connection, a client. You declare a fixture with `@pytest.fixture` and request it by naming it as a test parameter. pytest sees the parameter name, finds the fixture, runs it and injects the return value. This is dependency injection.

```python
import pytest

@pytest.fixture
def user():
    return {"name": "ada", "email": "ada@example.com"}

def test_user_name(user):
    assert user["name"] == "ada"

def test_user_email(user):
    assert user["email"].endswith("@example.com")
```

Each test receives a fresh value (the default scope is `function`).

### Fixtures can use other fixtures

```python
@pytest.fixture
def db_url():
    return "sqlite://"

@pytest.fixture
def repo(db_url):
    return UserRepository(db_url)

def test_repo_empty(repo):
    assert repo.count() == 0
```

pytest builds the dependency graph and resolves it automatically.

### Setup and teardown with yield

Code before `yield` is setup, code after it is teardown. Teardown runs even if the test fails.

```python
@pytest.fixture
def user():
    print("[setup]")
    u = {"name": "ada"}
    yield u
    print("[teardown]")
```

Real output with `pytest -s` showed `[setup session]` once, and `[teardown user]` after each test using it. For several resources, chain fixtures or use `request.addfinalizer`:

```python
@pytest.fixture
def resource(request):
    r = open_resource()
    request.addfinalizer(r.close)       # alternative to yield
    return r
```

### autouse fixtures

```python
@pytest.fixture(autouse=True)
def fixed_timezone(monkeypatch):
    monkeypatch.setenv("TZ", "UTC")
```

An autouse fixture applies to every test in its scope without being requested. Use sparingly; hidden behavior is harder to read.

### Fixture factories

When a test needs several customized objects, return a function.

```python
@pytest.fixture
def make_user():
    created = []
    def _make(name="ada", admin=False):
        u = {"name": name, "admin": admin}
        created.append(u)
        return u
    yield _make
    created.clear()                      # cleanup

def test_two_users(make_user):
    assert make_user("a") != make_user("b", admin=True)
```

### Parametrized fixtures

```python
@pytest.fixture(params=["sqlite", "postgres"])
def backend(request):
    return request.param

def test_backend(backend):      # runs twice
    assert backend in {"sqlite", "postgres"}
```

### Naming and the request object

`@pytest.fixture(name="client")` lets the function have a different name than the injected parameter (avoids linter warnings about shadowing). The built-in `request` fixture exposes the requesting test (`request.node`, `request.param`, `request.config`).

### Inspecting what exists

```bash
pytest --fixtures          # list available fixtures with docstrings
pytest --setup-show        # show setup/teardown order while running
```

---

## 6. Fixture Scope, Teardown and conftest

### Scope

The `scope` argument controls how long a fixture instance lives.

| Scope | Created | Typical use |
|---|---|---|
| `function` (default) | once per test | fresh objects, DB transaction per test |
| `class` | once per test class | shared state in a class |
| `module` | once per `.py` file | a loaded dataset |
| `package` | once per package | rarely used |
| `session` | once per whole run | database engine, Docker container, app instance |

```python
@pytest.fixture(scope="session")
def engine():
    e = create_engine("sqlite://")
    create_schema(e)
    yield e
    e.dispose()
```

Rule: a fixture can depend only on fixtures of the same or wider scope. A `session` fixture cannot request a `function` fixture (pytest raises `ScopeMismatch`). Expensive things (engine, schema) get wide scope, mutable things (rows, objects) get narrow scope.

### conftest.py

`conftest.py` is a special file. Fixtures defined in it are available to every test in its directory and subdirectories without any import. Never import from `conftest` yourself.

```
project/
  conftest.py            # fixtures for all tests (engine, settings)
  tests/
    conftest.py          # fixtures for tests/ only
    unit/
      test_services.py
    integration/
      conftest.py        # e.g. db_session, client
      test_api.py
```

Lookup order is nearest first: a fixture in a test module overrides one in the closest `conftest.py`, which overrides one further up. That makes overriding easy:

```python
# tests/integration/conftest.py
@pytest.fixture
def settings():
    return {"debug": False}

# tests/integration/test_debug.py
@pytest.fixture
def settings(settings):              # override, can still use the parent
    return {**settings, "debug": True}
```

`conftest.py` also holds hooks and plugin registration, for example `pytest_addoption` to add command-line flags and `pytest_collection_modifyitems` to auto-mark tests.

```python
# conftest.py
def pytest_addoption(parser):
    parser.addoption("--run-slow", action="store_true", help="run slow tests")

def pytest_collection_modifyitems(config, items):
    if config.getoption("--run-slow"):
        return
    skip = pytest.mark.skip(reason="need --run-slow")
    for item in items:
        if "slow" in item.keywords:
            item.add_marker(skip)
```

---

## 7. Parametrize

`@pytest.mark.parametrize` runs one test function with many inputs. Each case is reported as its own test.

```python
import pytest
from calc import slugify

@pytest.mark.parametrize(
    "text, expected",
    [
        ("Hello World", "hello-world"),
        ("  a  b ", "a-b"),
        pytest.param("", "", id="empty"),
    ],
)
def test_slugify(text, expected):
    assert slugify(text) == expected
```

Test ids look like `test_slugify[Hello World-hello-world]` and `test_slugify[empty]`. A custom `id=` makes failures readable.

### Stacking decorators (cartesian product)

```python
@pytest.mark.parametrize("x", [0, 1])
@pytest.mark.parametrize("y", [10, 20])
def test_grid(x, y):         # 4 tests: (0,10) (1,10) (0,20) (1,20)
    ...
```

### Expected exceptions as parameters

```python
from contextlib import nullcontext

@pytest.mark.parametrize(
    "a, b, expectation",
    [
        (6, 3, nullcontext()),
        (1, 0, pytest.raises(ValueError)),
    ],
)
def test_divide_param(a, b, expectation):
    with expectation:
        divide(a, b)
```

This only checks that the call does or does not raise. A simpler and clearer pattern is two separate parametrized tests (one for results, one for failures).

### Marking individual cases

```python
@pytest.mark.parametrize("n", [1, 2, pytest.param(3, marks=pytest.mark.xfail(reason="bug"))])
def test_n(n):
    assert n < 3
```

### Indirect parametrization

`indirect=True` sends the value to a fixture (via `request.param`) instead of the test, so the fixture can build something from it.

```python
@pytest.fixture
def user(request):
    return {"role": request.param}

@pytest.mark.parametrize("user", ["admin", "guest"], indirect=True)
def test_role(user):
    assert user["role"] in {"admin", "guest"}
```

Gotchas: argument names in the string must match the function parameters exactly; a single argument takes a flat list, multiple arguments take a list of tuples; do not generate parameters from a mutable object that tests then modify.

---

## 8. Marks: skip, xfail and custom markers

```python
import sys
import pytest

@pytest.mark.skip(reason="not implemented yet")
def test_future(): ...

@pytest.mark.skipif(sys.platform == "win32", reason="posix only")
def test_posix(): ...

@pytest.mark.xfail(reason="known bug #12")        # expected to fail
def test_bug():
    assert 1 == 2

@pytest.mark.xfail(strict=True)                   # XPASS becomes a failure
def test_must_fail(): ...
```

Outcomes: `x` (xfail), `X` (xpass), `s` (skipped), `F` (failed). In the real run, `test_x` marked `xfail` showed as `x`.

Imperative forms inside a test: `pytest.skip("reason")`, `pytest.xfail("reason")`, and `pytest.importorskip("numpy")` to skip when a module is missing.

### Custom markers

Register markers, otherwise pytest warns (and with `--strict-markers` errors).

```ini
# pytest.ini  (or [tool.pytest.ini_options] in pyproject.toml)
[pytest]
markers =
    slow: tests that take a long time
    integration: tests that need a real database
```

```python
@pytest.mark.slow
def test_big_report(): ...
```

```bash
pytest -m "not slow"
pytest -m "integration and not slow"
```

### Built-in marker: usefixtures

```python
@pytest.mark.usefixtures("clean_db")
class TestOrders:
    def test_a(self): ...
    def test_b(self): ...
```

Use it when a test needs a fixture only for its side effect and does not use its value.

---

## 9. Built-in Fixtures: tmp_path, monkeypatch, capsys

### tmp_path

A fresh temporary directory (a `pathlib.Path`) for each test; pytest keeps the last few runs for inspection and cleans older ones.

```python
def test_write_file(tmp_path):
    p = tmp_path / "a.txt"
    p.write_text("hi")
    assert p.read_text() == "hi"
```

`tmp_path_factory` (session scope) creates shared temp directories. Prefer `tmp_path` over the older `tmpdir` (py.path based).

### monkeypatch

Temporarily changes attributes, dictionary items and environment variables; everything is restored after the test.

```python
import os

def test_env(monkeypatch):
    monkeypatch.setenv("APP_ENV", "test")
    assert os.environ["APP_ENV"] == "test"

def test_attr(monkeypatch):
    import calc
    monkeypatch.setattr(calc, "divide", lambda a, b: 42)
    assert calc.divide(1, 1) == 42

def test_dict(monkeypatch):
    settings = {"debug": False}
    monkeypatch.setitem(settings, "debug", True)
    assert settings["debug"] is True

def test_no_env(monkeypatch):
    monkeypatch.delenv("SECRET", raising=False)

def test_chdir(monkeypatch, tmp_path):
    monkeypatch.chdir(tmp_path)
```

Methods: `setattr`, `delattr`, `setitem`, `delitem`, `setenv`, `delenv`, `syspath_prepend`, `chdir`, and `context()` for a limited scope.

The classic trap: patch where the name is **looked up**, not where it is defined (the same rule as `unittest.mock.patch`, see section 10).

### capsys and capfd

Capture what the code under test prints.

```python
def greet():
    print("hello")

def test_capsys(capsys):
    greet()
    out, err = capsys.readouterr()
    assert out == "hello\n"
    assert err == ""
```

`capfd` captures at the file-descriptor level (subprocesses, C extensions). `caplog` captures logging records:

```python
import logging

def test_log(caplog):
    with caplog.at_level(logging.WARNING):
        logging.getLogger("app").warning("disk low")
    assert "disk low" in caplog.text
    assert caplog.records[0].levelname == "WARNING"
```

### Other useful built-ins

| Fixture | Purpose |
|---|---|
| `request` | information about the requesting test |
| `pytestconfig` | access to config and command-line options |
| `recwarn` | record warnings |
| `cache` | persist values between runs |
| `tmp_path_factory` | session-wide temp directories |
| `capfd`, `capsysbinary` | lower-level or bytes output capture |

---

## 10. Mocking with unittest.mock

A **mock** is a stand-in object that records how it was used and returns values you control. Use mocks for things that are slow, non-deterministic or have side effects: network calls, email sending, payment gateways, the clock. Do not mock the code you are testing, and do not mock what you can run cheaply for real (an in-memory SQLite database beats a mocked ORM).

### MagicMock

```python
from unittest.mock import MagicMock

m = MagicMock()
m.get.return_value = {"ok": True}

assert m.get("x") == {"ok": True}
m.get.assert_called_once_with("x")
assert m.get.call_count == 1
```

A mock creates attributes on demand, so `m.anything.nested()` works and is recorded. `MagicMock` also supports magic methods (`__len__`, `__iter__`, `__enter__`). `Mock` is the same without magic-method support.

Configuring behavior:

```python
m = MagicMock()
m.fetch.return_value = 5                       # fixed value
m.fetch.side_effect = [1, 2, ValueError("x")]  # sequence; exceptions are raised
m.fetch.side_effect = lambda n: n * 2          # computed
m.fetch.side_effect = TimeoutError             # raise
```

Assertions: `assert_called()`, `assert_called_once()`, `assert_called_with(...)`, `assert_called_once_with(...)`, `assert_any_call(...)`, `assert_has_calls([...])`, `assert_not_called()`; inspect with `m.call_args`, `m.call_args_list`, `m.mock_calls`. Compare arguments loosely with `unittest.mock.ANY`.

### patch: replace a name during a test

```python
# services.py
import requests

def get_ip():
    return requests.get("https://api.example.com/ip", timeout=5).json()["ip"]
```

```python
from unittest.mock import patch, MagicMock
import services

def test_get_ip():
    fake = MagicMock()
    fake.json.return_value = {"ip": "1.2.3.4"}
    with patch("services.requests.get", return_value=fake) as get:
        assert services.get_ip() == "1.2.3.4"
    get.assert_called_once_with("https://api.example.com/ip", timeout=5)
```

`patch` works as a context manager, as a decorator (`@patch("...")`, which injects the mock as an argument, bottom decorator first), or with `.start()`/`.stop()`.

### Where to patch

The most common mistake. Patch the name in the module that **uses** it.

```python
# billing.py
from payments import charge          # billing.charge is now a separate reference

def pay(amount):
    return charge(amount)
```

```python
patch("payments.charge")     # WRONG: billing already holds the original
patch("billing.charge")      # RIGHT: the name pay() actually looks up
```

If the module did `import payments` and calls `payments.charge(...)`, then patching `payments.charge` works.

### Use specs so mocks cannot lie

A bare mock accepts any attribute or call, so a typo passes silently. Constrain it:

```python
from unittest.mock import create_autospec, patch

client = create_autospec(PaymentClient, instance=True)
client.charge.return_value = "ok"
client.chrage(5)            # AttributeError, typo caught

with patch("billing.charge", autospec=True) as c:
    ...                     # c checks the real signature of charge
```

`patch(..., spec=True)` or `autospec=True` is a strong default.

### Mocking time, randomness and the filesystem

```python
from unittest.mock import patch
from datetime import datetime, timezone

def test_fixed_time():
    fixed = datetime(2026, 1, 1, tzinfo=timezone.utc)
    with patch("myapp.clock.now", return_value=fixed):
        ...
```

Better: inject the clock as a parameter (`def make_token(now=datetime.now)`), which needs no patching. For whole-system time travel use `freezegun` (`@freeze_time("2026-01-01")`) or `time-machine`.

`mock_open` replaces `open`:

```python
from unittest.mock import mock_open, patch

with patch("builtins.open", mock_open(read_data="a=1\n")):
    ...
```

`patch.dict` temporarily changes a dictionary (like `os.environ`), and `patch.object(obj, "attr")` patches an attribute on a specific object.

### Async mocks

`AsyncMock` (3.8+) is awaitable. `patch` automatically uses it when the target is an `async def`.

```python
from unittest.mock import AsyncMock

fetch = AsyncMock(return_value={"id": 1})
# await fetch() -> {"id": 1}
fetch.assert_awaited_once()
```

### When mocking goes wrong

- Over-mocking: tests pass while the real integration is broken. Keep a few integration tests with the real thing.
- Asserting on every internal call couples tests to implementation.
- A test that only checks that mocks were called proves nothing about the result.
- Prefer a **fake** (an in-memory implementation of the same interface) for repositories and email senders over elaborate mock setups.

---

## 11. pytest-mock

`pip install pytest-mock` gives a `mocker` fixture, a thin wrapper over `unittest.mock` that auto-undoes patches at the end of each test, so no `with` blocks or decorators are needed.

```python
def test_slugify_patched(mocker):
    mocker.patch("calc.slugify", return_value="x")
    import calc
    assert calc.slugify("a") == "x"
```

This ran successfully in the local check (pytest-mock 3.15).

| Call | Purpose |
|---|---|
| `mocker.patch("pkg.mod.name", ...)` | like `unittest.mock.patch` |
| `mocker.patch.object(obj, "attr")` | patch an attribute on an object |
| `mocker.patch.dict(os.environ, {...})` | patch a dictionary |
| `mocker.spy(obj, "method")` | call the real method and record calls |
| `mocker.stub(name="cb")` | a callable stub |
| `mocker.MagicMock()` / `mocker.AsyncMock()` | create mocks |

`spy` is useful when you want the real behavior but also want to assert it was called:

```python
def test_spy(mocker):
    spy = mocker.spy(calc, "divide")
    calc.divide(6, 3)
    spy.assert_called_once_with(6, 3)
    assert spy.spy_return == 2
```

HTTP-level mocking: `responses` (for `requests`), `respx` (for `httpx`) and `httpx.MockTransport` let you fake HTTP APIs without patching your own code.

```python
import httpx

def handler(request: httpx.Request) -> httpx.Response:
    return httpx.Response(200, json={"mock": True})

client = httpx.Client(transport=httpx.MockTransport(handler))
assert client.get("http://x/").json() == {"mock": True}      # verified locally
```

Design your service to accept the client as a parameter so tests pass in one with a mock transport.

---

## 12. Testing Async Code

A bare `async def test_x()` is not run by pytest on its own (it is collected but skipped with a warning or fails). Install a plugin.

### pytest-asyncio

```bash
pip install pytest-asyncio
```

```python
# test_async.py
import asyncio
import pytest

async def fetch():
    await asyncio.sleep(0.01)
    return 5

@pytest.mark.asyncio
async def test_fetch():
    assert await fetch() == 5
```

Verified locally with pytest-asyncio 1.2.0. Async fixtures use `pytest_asyncio.fixture`:

```python
import httpx
import pytest_asyncio
from fastapi import FastAPI

app = FastAPI()

@app.get("/x")
async def x():
    return {"a": 1}

@pytest_asyncio.fixture
async def ac():
    transport = httpx.ASGITransport(app=app)
    async with httpx.AsyncClient(transport=transport, base_url="http://test") as c:
        yield c

@pytest.mark.asyncio
async def test_x(ac):
    assert (await ac.get("/x")).json() == {"a": 1}
```

To avoid decorating every test, set the mode in config:

```ini
[pytest]
asyncio_mode = auto
```

In `auto` mode every `async def test_*` is run as async and plain `@pytest.fixture` on async fixtures also works. In the default `strict` mode you need the explicit marker and `pytest_asyncio.fixture`.

Event-loop scope changed across plugin versions (the old `event_loop` fixture was removed in 1.0; use the `loop_scope` marker argument or the `asyncio_default_fixture_loop_scope` setting). Check the changelog for the version you pin.

### anyio

`anyio` ships a pytest plugin that runs tests on asyncio and trio. It is already installed with Starlette/FastAPI.

```python
import pytest

@pytest.mark.anyio
async def test_something():
    ...

@pytest.fixture
def anyio_backend():
    return "asyncio"          # restrict to asyncio only
```

### Async testing tips

- Use `AsyncMock` to mock coroutines.
- Never call `time.sleep` in async tests; use short real `asyncio.sleep` or inject a fake clock.
- Wrap awaits with `asyncio.timeout(...)` (3.11+) or `asyncio.wait_for` so a hang fails instead of blocking CI.
- For testing code that must run concurrently, use `asyncio.gather` inside the test.

---

## 13. Testing Web Apps

The idea in every framework: call the application in-process through a test client. No real port, no real network, and it is fast.

### FastAPI

```python
# app.py
from fastapi import FastAPI, HTTPException, Depends

app = FastAPI()

def get_greeting():
    return "Hello"

@app.get("/items/{item_id}")
def read(item_id: int, g: str = Depends(get_greeting)):
    if item_id > 10:
        raise HTTPException(404, "not found")
    return {"id": item_id, "msg": g}
```

```python
# test_app.py
from fastapi.testclient import TestClient
from app import app, get_greeting

client = TestClient(app)          # requires httpx to be installed

def test_ok():
    r = client.get("/items/3")
    assert r.status_code == 200
    assert r.json() == {"id": 3, "msg": "Hello"}

def test_404():
    r = client.get("/items/99")
    assert r.status_code == 404
    assert r.json() == {"detail": "not found"}

def test_dependency_override():
    app.dependency_overrides[get_greeting] = lambda: "Hi"
    try:
        assert client.get("/items/1").json()["msg"] == "Hi"
    finally:
        app.dependency_overrides.clear()
```

All of this passed locally (FastAPI 0.128). `dependency_overrides` is the clean way to replace the database session, the current user or an external client. Wrap it in a fixture so it always cleans up:

```python
@pytest.fixture
def client(db_session):
    app.dependency_overrides[get_db] = lambda: db_session
    with TestClient(app) as c:        # `with` runs startup/shutdown (lifespan) events
        yield c
    app.dependency_overrides.clear()
```

Send JSON and headers: `client.post("/items", json={...}, headers={"Authorization": "Bearer t"})`. For validation errors FastAPI returns 422; a missing required field produced `detail[0]["type"] == "missing"` in the local check.

Async apps and async clients: use `httpx.AsyncClient(transport=httpx.ASGITransport(app=app), base_url="http://test")` inside async tests (see section 12). `TestClient` is synchronous and runs the app in a background thread.

### Flask

```python
# fl.py
from flask import Flask, jsonify

def create_app():
    app = Flask(__name__)

    @app.get("/ping")
    def ping():
        return jsonify(pong=True)

    return app
```

```python
import pytest
from fl import create_app

@pytest.fixture
def client():
    app = create_app()
    app.config.update(TESTING=True)
    return app.test_client()

def test_ping(client):
    r = client.get("/ping")
    assert r.status_code == 200
    assert r.get_json() == {"pong": True}
```

The app factory pattern (`create_app(config)`) makes testing easy because each test can get a freshly configured app. Use `app.test_request_context()` to test code needing a request context and `client.session_transaction()` to set session data.

### Django

Django's `django.test.TestCase` wraps each test in a transaction and rolls it back. `pytest-django` lets you use pytest style.

```python
# tests/test_views.py (with pytest-django, pytest.ini: DJANGO_SETTINGS_MODULE = config.settings)
import pytest
from django.urls import reverse

@pytest.mark.django_db
def test_list(client):                 # `client` is django.test.Client
    r = client.get(reverse("article-list"))
    assert r.status_code == 200

@pytest.mark.django_db
def test_login_required(client, django_user_model):
    user = django_user_model.objects.create_user("ada", password="pw")
    client.force_login(user)
    assert client.get("/dashboard/").status_code == 200
```

`@pytest.mark.django_db` is required for any test touching the database. Other pytest-django fixtures: `admin_client`, `rf` (RequestFactory), `settings` (modify settings per test), `django_assert_num_queries`. The `unittest` flavor is `class T(TestCase): def test_x(self): self.client.get(...)`, run with `python manage.py test`. Django and pytest-django examples here are unverified locally.

### Testing checklist for an endpoint

- Success path and body shape.
- Validation failures (422/400) and the error format.
- Authentication missing (401), wrong role (403), resource missing (404).
- Side effects: row created, email queued, event published.
- Idempotency and duplicate submissions where relevant.

---

## 14. Database Test Strategies

Tests need a real database to catch real SQL problems, but each test must start from a known state. Common strategies:

| Strategy | How | Speed | Fidelity |
|---|---|---|---|
| In-memory SQLite | `sqlite://` | fastest | differs from Postgres (types, JSON, locking) |
| Real DB in Docker, rollback per test | Postgres container + transaction rollback | fast | high |
| Truncate tables after each test | `TRUNCATE ... CASCADE` | medium | high |
| Fresh DB per test (template DB) | `CREATE DATABASE ... TEMPLATE` | slower | highest isolation |
| Mock the repository | fakes in unit tests | fastest | none (does not test SQL) |

Recommendation: unit tests with fakes, plus integration tests against the same database engine you run in production (Postgres in Docker or via `testcontainers`/CI service containers). Use SQLite only when production is SQLite.

### Transaction rollback per test (SQLAlchemy 2.0)

Open a connection, begin an outer transaction, bind the session to it, and roll back at the end. Nothing ever commits for real.

```python
import pytest
from sqlalchemy import create_engine, text
from sqlalchemy.orm import Session

@pytest.fixture(scope="session")
def engine():
    e = create_engine("sqlite://")
    with e.begin() as c:
        c.execute(text("create table t(id integer primary key, n text)"))
    return e

@pytest.fixture
def db(engine):
    conn = engine.connect()
    tx = conn.begin()
    session = Session(bind=conn)          # default join mode
    yield session
    session.close()
    tx.rollback()
    conn.close()

def test_a(db):
    db.execute(text("insert into t(n) values ('x')"))
    db.commit()                            # does not commit the outer transaction
    assert db.execute(text("select count(*) from t")).scalar() == 1

def test_b(db):
    assert db.execute(text("select count(*) from t")).scalar() == 0   # clean again
```

Verified locally: both tests passed. With SQLAlchemy 2.0 the default `join_transaction_mode="conservative_savepoint"` means `session.commit()` inside the test does not commit the externally begun transaction. Gotchas found while testing:

- Passing `join_transaction_mode="create_savepoint"` with the stdlib `sqlite3` driver made the second test see leftover data (`assert 1 == 0`), because pysqlite does not emit `BEGIN`/`SAVEPOINT` the way SQLAlchemy expects. That mode works properly with PostgreSQL drivers such as psycopg; with SQLite either keep the default or apply the documented event-listener workaround.
- In-memory `sqlite://` uses a single connection per thread, so a `TestClient` (which runs the app in another thread) may not see the same data. Use a file database or `StaticPool` with `check_same_thread=False` in that case.

Wire the session into the web app via dependency override (section 13) so the request handler uses the test session.

### Test database lifecycle

```python
# conftest.py
@pytest.fixture(scope="session")
def engine():
    e = create_engine(os.environ["TEST_DATABASE_URL"])
    Base.metadata.create_all(e)       # or run Alembic migrations to test them too
    yield e
    Base.metadata.drop_all(e)
    e.dispose()
```

Safety: never let tests run against a development or production database. Read a dedicated `TEST_DATABASE_URL` and assert the database name ends in `_test`.

### Django and Flask-SQLAlchemy

Django wraps every `TestCase`/`django_db` test in a transaction and creates a separate `test_<name>` database for you. Use `@pytest.mark.django_db(transaction=True)` when you need real commits (for example testing `on_commit` hooks or threads).

---

## 15. Factories with factory_boy

Hand-writing rows in every test is noisy. A **factory** builds valid objects with sensible defaults, and a test overrides only what matters.

```bash
pip install factory_boy
```

```python
import factory

class User:
    def __init__(self, name, email):
        self.name, self.email = name, email

class UserFactory(factory.Factory):
    class Meta:
        model = User

    name = factory.Faker("name")
    email = factory.Sequence(lambda n: f"user{n}@example.com")

def test_factory():
    u = UserFactory(name="Ada")
    assert u.name == "Ada"
    assert u.email.startswith("user")        # first value was user0@example.com
```

Verified locally with factory_boy 3.3.3. `Sequence` makes unique values, `Faker` produces realistic fake data, `LazyAttribute` derives one field from another, `SubFactory` builds relations, and `build()` vs `create()` decides whether the object is saved.

### With SQLAlchemy and Django

```python
from factory.alchemy import SQLAlchemyModelFactory

class UserFactory(SQLAlchemyModelFactory):
    class Meta:
        model = models.User
        sqlalchemy_session_persistence = "flush"     # or "commit"
        # sqlalchemy_session is set by a fixture (see below)

    email = factory.Sequence(lambda n: f"u{n}@example.com")
    profile = factory.RelatedFactory("tests.factories.ProfileFactory", "user")

@pytest.fixture(autouse=True)
def _bind_factories(db):
    UserFactory._meta.sqlalchemy_session = db
```

Django uses `factory.django.DjangoModelFactory`. Alternatives: `polyfactory` (generates from type hints, pydantic, dataclasses, SQLAlchemy), `pytest-factoryboy` (registers factories as fixtures), `model_bakery` (Django).

Tips: keep factory defaults minimal and valid; use traits and sub-factories for variants (`AdminUserFactory`); seed Faker (`factory.random.reseed_random(1234)`) if a flaky data-dependent test appears.

---

## 16. Coverage

**Coverage** measures which lines (and branches) of your code ran during tests. It finds untested code; it does not prove the tests are good.

```bash
pip install pytest-cov
pytest --cov=myapp --cov-report=term-missing
pytest --cov=myapp --cov-branch --cov-report=html     # open htmlcov/index.html
pytest --cov=myapp --cov-fail-under=85                # fail CI below 85 percent
pytest --cov=myapp --cov-report=xml                   # for Codecov, SonarQube
```

Real output on the tiny sample module:

```
Name      Stmts   Miss  Cover   Missing
---------------------------------------
calc.py       6      0   100%
---------------------------------------
TOTAL         6      0   100%
```

The `Missing` column lists untested line numbers when coverage is below 100 percent.

Configuration in `pyproject.toml`:

```toml
[tool.coverage.run]
source = ["myapp"]
branch = true
omit = ["*/migrations/*", "*/tests/*"]

[tool.coverage.report]
show_missing = true
exclude_also = [
    "if TYPE_CHECKING:",
    "raise NotImplementedError",
    "if __name__ == .__main__.:",
]
```

Notes:

- **Line vs branch coverage**: with `if x: a()` a single test can execute every line yet never exercise the false branch. Branch coverage catches that.
- Chasing 100 percent leads to tests that assert nothing. Treat 80 to 90 percent as a healthy target and look at the uncovered code, not just the number.
- Parallel runs (`pytest-xdist`, `-n auto`) are supported by pytest-cov.
- A pragma `# pragma: no cover` excludes a line or block; use rarely and with a reason.
- **Mutation testing** (`mutmut`, `cosmic-ray`) measures test strength by changing the code and checking that tests fail.

---

## 17. Property-Based Testing with Hypothesis

Normal tests check specific examples. A **property-based** test states a rule that must hold for all inputs, and the library generates many inputs (including nasty edge cases) to try to break it. When it finds a failure it **shrinks** the input to a minimal counterexample.

```bash
pip install hypothesis
```

```python
from hypothesis import given, strategies as st
from calc import slugify

@given(st.text())
def test_slugify_has_no_spaces(s):
    assert " " not in slugify(s)
```

This passed locally (Hypothesis 6.141). A classic property: encode then decode returns the original.

```python
import json

@given(st.dictionaries(st.text(), st.integers() | st.none() | st.text()))
def test_json_roundtrip(d):
    assert json.loads(json.dumps(d)) == d

@given(st.lists(st.integers()))
def test_sort_properties(xs):
    ys = sorted(xs)
    assert len(ys) == len(xs)                      # same length
    assert all(a <= b for a, b in zip(ys, ys[1:])) # ordered
    assert sorted(ys) == ys                        # idempotent
```

Strategies:

| Strategy | Generates |
|---|---|
| `st.integers(min_value=0, max_value=100)` | ints |
| `st.floats(allow_nan=False)` | floats |
| `st.text()`, `st.emails()` (needs `hypothesis[...]` extras for some) | strings |
| `st.lists(st.integers(), min_size=1)` | lists |
| `st.one_of(a, b)` or `a \| b` | alternatives |
| `st.builds(MyClass, x=st.integers())` | objects |
| `st.sampled_from(["a", "b"])` | choice from values |
| `st.from_type(MyDataclass)` | from type hints |

Useful controls: `@settings(max_examples=500, deadline=None)`, `@example(...)` to pin a known tricky input, `assume(cond)` to discard cases, `st.data()` to draw interactively, and the example database (`.hypothesis/`) which replays previous failures. Hypothesis also supports stateful testing (`RuleBasedStateMachine`) for sequences of operations such as a shopping cart.

Good uses in web backends: parsers, serializers, validators, price calculations, URL and slug handling, anything where "for all valid inputs X is true" is natural. Gotcha: tests must be deterministic and fast per example; do not hit a real database inside a `@given` test without cleaning up between examples, since a function-scoped fixture runs once for all examples (Hypothesis warns about that health check).

---

## 18. TDD Flow

**Test-driven development** is a short loop:

```
  Red    -> write a failing test for the next small behavior
  Green  -> write the simplest code that makes it pass
  Refactor -> clean up with the tests as a safety net
  (repeat)
```

Worked example: a password strength function.

```python
# test_password.py  (step 1: red, the function does not exist yet)
import pytest
from password import is_strong

def test_short_password_rejected():
    assert is_strong("abc") is False
```

```python
# password.py (step 2: green, the simplest thing)
def is_strong(pw):
    return False
```

```python
# step 3: next test forces real logic
def test_long_mixed_password_accepted():
    assert is_strong("Correct-Horse-9") is True
```

```python
# password.py
def is_strong(pw: str) -> bool:
    return (
        len(pw) >= 10
        and any(c.isdigit() for c in pw)
        and any(c.isupper() for c in pw)
    )
```

Then add tests for edge cases (no digit, no uppercase, empty string) and refactor into small helper functions; the tests keep guarding behavior.

When TDD pays off: business rules, parsers, bug fixes (first write a test that reproduces the bug, see it fail, then fix). When it is awkward: exploratory spikes and UI layout. A practical habit even without strict TDD: **every bug report becomes a failing test before it becomes a fix**.

For web endpoints the outside-in version is: write a test through the HTTP client for the new endpoint, make it fail with 404, add the route returning a stub, then add the service and database code driven by further tests.

---

## 19. Test Organization and Configuration

### Layout

```
myapp/
  pyproject.toml
  src/myapp/
    __init__.py
    services.py
    api.py
  tests/
    conftest.py
    unit/
      test_services.py
    integration/
      conftest.py
      test_api.py
    factories.py
```

Keep tests in a top-level `tests/` directory (not inside the package) so they are not shipped. With the `src` layout the package must be installed (`pip install -e .`) so tests can import it. If two test files in different folders share a basename, either add `__init__.py` files or use `--import-mode=importlib` to avoid "import file mismatch" errors.

### Configuration

```toml
# pyproject.toml
[tool.pytest.ini_options]
minversion = "8.0"
testpaths = ["tests"]
addopts = "-ra --strict-markers --strict-config"
markers = [
    "slow: slow tests",
    "integration: needs a real database",
]
filterwarnings = ["error", "ignore::DeprecationWarning:some_lib.*"]
asyncio_mode = "auto"
```

`-ra` prints a short summary of all non-passing outcomes. `filterwarnings = error` turns warnings into failures so deprecations do not pile up.

### Useful plugins

| Plugin | Purpose |
|---|---|
| `pytest-xdist` | parallel runs: `pytest -n auto` |
| `pytest-cov` | coverage |
| `pytest-mock` | `mocker` fixture |
| `pytest-asyncio` / `anyio` | async tests |
| `pytest-django`, `pytest-flask` | framework integration |
| `pytest-randomly` | random order, surfaces hidden dependencies between tests |
| `pytest-timeout` | fail hanging tests |
| `pytest-env` | set env vars from config |
| `freezegun` / `time-machine` | control time |
| `pytest-socket` | block real network access in unit tests |

### Naming and style

Name tests after behavior: `test_expired_token_is_rejected`, not `test_token2`. Keep one logical assertion per test, group related tests in a class when they share a fixture (`class TestCheckout:`), and keep helper code in fixtures or factories, not copy-pasted.

### Flaky tests

Common causes: shared mutable state, ordering dependence, real clocks and random values, real network, async races. Fix the cause; do not add retries as a first move. Run `pytest -p randomly` and `pytest -n auto` periodically to expose hidden coupling.

---

## 20. Running Tests in CI

Continuous integration runs the suite automatically on every push or pull request, so a broken change cannot be merged. Example for GitHub Actions with a Postgres service:

```yaml
# .github/workflows/tests.yml
name: tests
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.11", "3.12", "3.13"]
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: app_test
        ports: ["5432:5432"]
        options: >-
          --health-cmd "pg_isready -U postgres"
          --health-interval 5s --health-timeout 5s --health-retries 10
    env:
      TEST_DATABASE_URL: postgresql+psycopg://postgres:postgres@localhost:5432/app_test
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
          cache: pip
      - run: pip install -e ".[dev]"
      - run: pytest -n auto --cov=myapp --cov-report=xml --cov-fail-under=85
      - uses: codecov/codecov-action@v4
        with:
          files: coverage.xml
```

(The workflow is a template and was not run here.)

CI practices:

- Run the exact same command locally and in CI (put it in a `Makefile`, `tox`, `nox` or `just` recipe; see the packaging note).
- Use a matrix to test the Python versions you support.
- Fail on linter, type checker and test failures; run them as separate jobs so you see all failures at once.
- Cache the pip or uv download cache.
- Keep secrets out of tests; use throwaway credentials for service containers.
- Block merging on a green build (branch protection) and run fast tests first (`-x`, or split unit and integration jobs).
- Upload coverage and JUnit XML (`pytest --junitxml=report.xml`) for dashboards.

---

## Quick Cheat Sheet

```bash
pytest -q -x --lf            # quiet, stop at first failure, last failed only
pytest -k "name and not slow" -m "not integration"
pytest -n auto               # parallel (pytest-xdist)
pytest --cov=pkg --cov-report=term-missing --cov-fail-under=85
pytest --fixtures | --setup-show | --durations=10
```

```python
assert x == y                                  # plain assert
assert 0.1 + 0.2 == pytest.approx(0.3)
with pytest.raises(ValueError, match="msg"): ...

@pytest.fixture(scope="function")              # function|class|module|package|session
def thing():
    yield value                                # teardown after yield

@pytest.mark.parametrize("a,b", [(1, 2), pytest.param(3, 4, id="x")])
@pytest.mark.skipif(cond, reason="..."); @pytest.mark.xfail(strict=True)

tmp_path, monkeypatch, capsys, caplog, request   # built-in fixtures
monkeypatch.setenv("K", "v"); monkeypatch.setattr(mod, "name", fake)

from unittest.mock import MagicMock, patch, AsyncMock, create_autospec
patch("module_that_USES.name", autospec=True)    # patch where it is looked up
mocker.patch(...); mocker.spy(obj, "method")     # pytest-mock

@pytest.mark.asyncio  # or asyncio_mode = "auto"
client = TestClient(app); app.dependency_overrides[dep] = fake   # FastAPI
app.test_client()                                                 # Flask
@pytest.mark.django_db                                            # Django
@given(st.text())                                                 # Hypothesis
```

| Need | Use |
|---|---|
| fresh temp files | `tmp_path` |
| change env or attributes | `monkeypatch` |
| fake an external service | `patch`, `mocker`, `httpx.MockTransport`, a fake class |
| test data | factory_boy / fixtures |
| clean DB per test | outer transaction rolled back |
| run async tests | pytest-asyncio or anyio |
| find untested code | pytest-cov |
| find edge cases | Hypothesis |

---

## Practice Questions

**1. What does pytest look for when it collects tests?**

<details><summary>Answer</summary>

Files named `test_*.py` or `*_test.py`; inside them, functions named `test_*` and methods named `test_*` in classes named `Test*` that have no `__init__`.
</details>

**2. What is the difference between `scope="function"` and `scope="session"` for a fixture, and what restriction exists between scopes?**

<details><summary>Answer</summary>

A function-scoped fixture is created and torn down for every test; a session-scoped fixture is created once for the whole run. A fixture may depend only on fixtures of the same or a wider scope, so a session fixture cannot request a function fixture (pytest raises `ScopeMismatch`).
</details>

**3. Write a test that checks `divide(1, 0)` raises `ValueError` with a message containing "zero".**

<details><summary>Answer</summary>

```python
import pytest

def test_divide_zero():
    with pytest.raises(ValueError, match="zero"):
        divide(1, 0)
```
</details>

**4. Why does `patch("payments.charge")` sometimes not affect `billing.pay()`, and how do you fix it?**

<details><summary>Answer</summary>

If `billing.py` does `from payments import charge`, `billing` holds its own reference to the original function. Patching `payments.charge` replaces only the name in `payments`. Patch where the name is looked up: `patch("billing.charge")`.
</details>

**5. How does `pytest.mark.parametrize` help, and how do you give a case a readable name?**

<details><summary>Answer</summary>

It runs one test function over many inputs, reporting each as its own test. Use `pytest.param(..., id="empty")` to set the id shown in the report.
</details>

**6. What is the purpose of `conftest.py`?**

<details><summary>Answer</summary>

It holds fixtures, hooks and plugin configuration shared by all tests in its directory and below. pytest loads it automatically; you never import from it. A nearer `conftest.py` or test module can override fixtures from a farther one.
</details>

**7. Describe a transaction-per-test database strategy and why it is fast.**

<details><summary>Answer</summary>

Create the schema once per session. For each test open a connection, begin an outer transaction, bind the session to that connection, run the test, then roll the outer transaction back. Data written in the test is discarded without deleting rows or recreating tables, so every test starts clean and quickly. With SQLAlchemy 2.0 the default join mode keeps `session.commit()` from committing the outer transaction.
</details>

**8. How do you test a FastAPI endpoint that depends on a database session without touching the real database?**

<details><summary>Answer</summary>

Use `TestClient(app)` and set `app.dependency_overrides[get_db] = lambda: test_session` (inside a fixture that clears the overrides afterwards). The route then receives the test session, which can be bound to a rolled-back transaction.
</details>

**9. What does `pytest.approx` solve, and what does Hypothesis add to example-based testing?**

<details><summary>Answer</summary>

`approx` compares floating-point numbers within a tolerance (for example `0.1 + 0.2 == approx(0.3)`), avoiding binary rounding errors. Hypothesis generates many inputs for a stated property, finds edge cases you did not think of, and shrinks a failure to a minimal counterexample.
</details>

**10. What is the red-green-refactor loop?**

<details><summary>Answer</summary>

Write a failing test (red), write the simplest code that makes it pass (green), then improve the design while keeping all tests passing (refactor), and repeat with the next small behavior.
</details>
