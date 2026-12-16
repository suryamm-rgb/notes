# Python Type Hints and Pydantic

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Type Hints](#1-why-type-hints)
2. [Basic Annotations](#2-basic-annotations)
3. [Generic Collections, Optional and Union](#3-generic-collections-optional-and-union)
4. [Callable, TypeVar and Generics](#4-callable-typevar-and-generics)
5. [ParamSpec, Protocol and Structural Typing](#5-paramspec-protocol-and-structural-typing)
6. [Literal, TypedDict, Annotated, Final and Self](#6-literal-typeddict-annotated-final-and-self)
7. [overload, NewType and Other Tools](#7-overload-newtype-and-other-tools)
8. [PEP 695 Syntax (Python 3.12)](#8-pep-695-syntax-python-312)
9. [Runtime vs Static: What Hints Really Do](#9-runtime-vs-static-what-hints-really-do)
10. [mypy and pyright in Practice](#10-mypy-and-pyright-in-practice)
11. [Pydantic v2: BaseModel and Validation](#11-pydantic-v2-basemodel-and-validation)
12. [Field, Constraints and Config](#12-field-constraints-and-config)
13. [Validators and model_validator](#13-validators-and-model_validator)
14. [Serialization: model_dump and JSON](#14-serialization-model_dump-and-json)
15. [Nested Models, Computed Fields and Discriminated Unions](#15-nested-models-computed-fields-and-discriminated-unions)
16. [Settings Management with pydantic-settings](#16-settings-management-with-pydantic-settings)
17. [dataclasses vs Pydantic vs attrs](#17-dataclasses-vs-pydantic-vs-attrs)
18. [Typing in Web APIs](#18-typing-in-web-apis)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. Why Type Hints

Python is dynamically typed: variables have no declared type and mistakes show up only when the code runs. **Type hints** (PEP 484, Python 3.5) let you annotate expected types without changing runtime behavior.

```python
def total_price(price: float, quantity: int) -> float:
    return price * quantity
```

Benefits:

- **Documentation** that cannot go stale as easily as comments.
- **Editor support**: autocomplete, signature help, refactoring.
- **Static checking**: tools such as mypy and pyright find bugs (`None` where a string is needed, wrong argument types) before running the program.
- **Framework features**: FastAPI, Pydantic, SQLModel and typer read annotations at runtime to validate input, convert types and generate API documentation.

What hints do **not** do: Python itself never enforces them. `total_price("a", "b")` still runs (and fails inside the function if it fails at all). Hints are checked by external tools, or by libraries that read them deliberately (Pydantic).

Adopt hints incrementally: public functions, data models and service boundaries first; local variables only when inference cannot work them out.

---

## 2. Basic Annotations

```python
name: str = "Ann"                 # variable annotation
count: int = 0
ratio: float = 0.5
active: bool = True
data: bytes = b""
nothing: None = None

def greet(name: str, times: int = 1) -> str:
    return (f"Hello {name}! " * times).strip()

def log(msg: str) -> None:        # returns nothing
    print(msg)
```

Class attributes and instance attributes:

```python
class User:
    id: int                       # declaration only, no value
    name: str
    tags: list[str]

    def __init__(self, id: int, name: str) -> None:
        self.id = id
        self.name = name
        self.tags = []
```

Notes:

- `int` is accepted where `float` is expected (numeric tower promotion); `bool` is a subtype of `int`.
- Use `object` for "anything but I make no assumptions" and `typing.Any` for "opt out of checking here". Prefer `object` or generics over `Any`.
- Forward references: quote a class that is not defined yet (`def parent(self) -> "Node":`) or add `from __future__ import annotations` at the top of the module (all annotations become lazy strings). 3.14 evaluates annotations lazily by default (PEP 649/749).
- Typing a function without return annotation means the checker infers `Any` for the unannotated parts in non-strict mode.
- `*args: int` types each element; `**kwargs: str` types each value.
- `typing.NoReturn` / `typing.Never` marks functions that never return (always raise, or `sys.exit`).

---

## 3. Generic Collections, Optional and Union

### Built-in generics (3.9+)

Since Python 3.9 the built-in collection types accept type parameters directly:

```python
names: list[str] = ["a", "b"]
ages: dict[str, int] = {"ann": 30}
point: tuple[float, float] = (1.0, 2.5)          # fixed length, per-position types
nums: tuple[int, ...] = (1, 2, 3)                # any length, all int
unique: set[int] = {1, 2}
matrix: list[list[float]] = [[1.0]]
```

Before 3.9 you had to import `List`, `Dict`, `Tuple`, `Set` from `typing`. Those aliases are deprecated; use the lowercase built-ins in new code.

### Abstract types for parameters

Accept the **most general** type you can, return the most specific:

```python
from collections.abc import Iterable, Sequence, Mapping

def total(values: Iterable[float]) -> float:      # works with list, tuple, generator, set
    return sum(values)

def first(items: Sequence[str]) -> str:           # needs indexing
    return items[0]

def render(headers: Mapping[str, str]) -> str: ...   # read-only dict-like
```

### Optional and unions

`None` is a common "missing" marker, so it must be spelled out:

```python
from typing import Optional

def find_user(user_id: int) -> Optional[str]:      # str or None
    ...

def find_user(user_id: int) -> str | None:         # modern spelling, Python 3.10+
    ...
```

`X | Y` (PEP 604) works at runtime from 3.10 (and in annotations on older versions with `from __future__ import annotations`). `Union[int, str]` is the older equivalent. `Optional[X]` means `X | None`; it does **not** mean "the argument may be omitted" (that is a default value).

The checker forces you to handle `None` (**narrowing**):

```python
def shout(name: str | None) -> str:
    if name is None:
        return "nobody"
    return name.upper()            # here name is str

user = find_user(1)
user.upper()                       # mypy: Item "None" of "Optional[str]" has no attribute "upper"
```

Narrowing also works with `isinstance`, `in`, `==`, truthiness and user-defined `TypeGuard`/`TypeIs` (3.13) functions.

---

## 4. Callable, TypeVar and Generics

### Callable

```python
from collections.abc import Callable

Handler = Callable[[str, int], bool]          # (str, int) -> bool
Callback = Callable[..., None]                # any arguments, returns None

def run(fn: Callable[[int], int], value: int) -> int:
    return fn(value)

run(lambda x: x * 2, 5)
```

### TypeVar: relate input and output types

Without generics, a function returning its argument loses type information:

```python
def first(items: list) -> object: ...          # caller gets object, must cast
```

With a `TypeVar` the checker links the types:

```python
from typing import TypeVar
T = TypeVar("T")

def first(items: list[T]) -> T:
    return items[0]

x = first([1, 2, 3])        # int
y = first(["a", "b"])       # str
```

Constrained and bounded variables:

```python
from typing import TypeVar
Number = TypeVar("Number", int, float)              # exactly int or float
Comparable = TypeVar("Comparable", bound="SupportsLessThan")   # any subtype of a bound

def biggest(a: Number, b: Number) -> Number:
    return a if a > b else b
```

### Generic classes

```python
from typing import Generic, TypeVar

T = TypeVar("T")

class Stack(Generic[T]):
    def __init__(self) -> None:
        self._items: list[T] = []

    def push(self, item: T) -> None:
        self._items.append(item)

    def pop(self) -> T:
        return self._items.pop()

s = Stack[int]()
s.push(1)
s.push("a")         # type error: expected int
```

A generic repository used in web apps:

```python
class Repository(Generic[T]):
    def __init__(self, model: type[T]) -> None:
        self.model = model
    def get(self, id: int) -> T | None: ...
    def list(self) -> list[T]: ...

users = Repository(User)        # Repository[User]
```

`type[T]` means "the class itself, not an instance". `TypeVarTuple` (3.11) handles variadic generics, and defaults for type variables arrived in 3.13 (PEP 696).

Variance, briefly: `list[Dog]` is **not** a `list[Animal]` (lists are invariant because you could insert a `Cat`), while `Sequence[Dog]` is a `Sequence[Animal]` (covariant, read-only). This is why accepting `Sequence`/`Mapping`/`Iterable` makes functions more flexible.

---

## 5. ParamSpec, Protocol and Structural Typing

### ParamSpec (3.10): typing decorators

A decorator should return a function with the **same parameters** as the one it wraps. `ParamSpec` captures a whole parameter list.

```python
import functools
from collections.abc import Callable
from typing import ParamSpec, TypeVar

P = ParamSpec("P")
R = TypeVar("R")

def logged(func: Callable[P, R]) -> Callable[P, R]:
    @functools.wraps(func)
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
        print(f"calling {func.__name__}")
        return func(*args, **kwargs)
    return wrapper

@logged
def add(a: int, b: int) -> int:
    return a + b

add(1, 2)        # ok, checker knows the signature
add("x")         # error: missing argument and wrong type
```

Decorator `Concatenate[Request, P]` can add an injected first parameter (`Callable[Concatenate[Request, P], R]`).

### Protocol (3.8): structural subtyping

```python
from typing import Protocol

class SupportsClose(Protocol):
    def close(self) -> None: ...

def shutdown(resource: SupportsClose) -> None:
    resource.close()          # works for files, sockets, DB connections: anything with close()
```

No inheritance is required; the checker verifies the shape. See file 09 for the comparison with abstract base classes. Protocols can contain attributes (`name: str`), properties, and be generic (`Protocol[T]`). Add `@runtime_checkable` to allow `isinstance` (checks method presence only).

```python
class Repo(Protocol[T]):
    def get(self, id: int) -> T | None: ...
    def add(self, item: T) -> T: ...
```

Typing is "gradual": you can annotate part of the code base and the rest is treated as `Any`.

---

## 6. Literal, TypedDict, Annotated, Final and Self

### Literal (3.8)

Restrict a value to specific constants:

```python
from typing import Literal

Mode = Literal["r", "w", "a"]
def open_file(path: str, mode: Mode = "r") -> None: ...

open_file("x", "z")             # error: not one of "r", "w", "a"
Status = Literal["pending", "paid", "shipped"]
```

An `Enum` is better when you need behavior; `Literal` is lightweight and ideal for API string options and discriminated unions.

### TypedDict (3.8)

Describes the shape of a dict with known string keys, typical for JSON payloads:

```python
from typing import TypedDict, NotRequired        # NotRequired: 3.11

class Address(TypedDict):
    street: str
    city: str

class UserDict(TypedDict):
    id: int
    name: str
    address: Address
    nickname: NotRequired[str]                   # optional key

u: UserDict = {"id": 1, "name": "Ann", "address": {"street": "1 Main", "city": "X"}}
u["email"]            # checker error: no such key
```

At runtime it is a plain `dict`: nothing validates it. Use Pydantic when you need actual validation. `class Opts(TypedDict, total=False)` makes all keys optional; `ReadOnly[...]` arrived in 3.13.

### Annotated (3.9)

Attach metadata to a type without changing it for the checker. Frameworks read the metadata:

```python
from typing import Annotated
from pydantic import Field

PositiveInt = Annotated[int, Field(gt=0)]
Username = Annotated[str, Field(min_length=3, max_length=20)]

def create(user_id: PositiveInt) -> None: ...
```

FastAPI uses it too: `q: Annotated[str | None, Query(max_length=50)] = None`, and `Annotated[User, Depends(get_current_user)]`.

### Final and ClassVar

```python
from typing import Final, ClassVar

MAX_RETRIES: Final = 3          # checker forbids reassigning
class Config:
    instances: ClassVar[int] = 0   # class attribute, not an instance field
```

`@final` (a decorator) forbids overriding methods or subclassing.

### Self (3.11)

The type of "the current class", correct for subclasses and fluent APIs:

```python
from typing import Self

class QueryBuilder:
    def where(self, cond: str) -> Self:
        self._conds.append(cond)
        return self

    @classmethod
    def create(cls) -> Self:
        return cls()
```

Before 3.11 use `TypeVar("T", bound="QueryBuilder")` or `typing_extensions.Self`.

---

## 7. overload, NewType and Other Tools

### overload

Describe functions whose return type depends on the argument types. The `@overload` stubs exist only for the checker; one real implementation follows.

```python
from typing import overload

@overload
def parse(value: str) -> int: ...
@overload
def parse(value: bytes) -> str: ...
def parse(value: str | bytes) -> int | str:
    if isinstance(value, str):
        return int(value)
    return value.decode()
```

### NewType

Create a distinct type that is the same at runtime but different for the checker, preventing mix-ups:

```python
from typing import NewType

UserId = NewType("UserId", int)
OrderId = NewType("OrderId", int)

def get_order(order_id: OrderId) -> None: ...

uid = UserId(5)
get_order(uid)        # checker error: UserId is not OrderId
```

At runtime `UserId(5)` just returns `5`.

### More useful pieces

| Tool | Purpose |
|---|---|
| `TypeAlias` / `type X = ...` (3.12) | name a complex type: `JSON = dict[str, "JSON"] \| list["JSON"] \| str \| int \| None` |
| `cast(T, value)` | tell the checker the type (no runtime check; use sparingly) |
| `TYPE_CHECKING` | import only for type checking, avoiding circular imports |
| `reveal_type(x)` | ask mypy/pyright what it inferred (remove before running; 3.11 also provides it in `typing`) |
| `assert_never(x)` (3.11) | exhaustiveness check in `match`/`if` chains |
| `@dataclass_transform` | lets libraries tell checkers their classes behave like dataclasses |
| `Required`, `NotRequired` | per-key optionality in TypedDict |
| `TypeGuard`, `TypeIs` (3.13) | custom narrowing functions |
| `Unpack`, `**kwargs: Unpack[TD]` (3.12) | type keyword arguments with a TypedDict |
| `@override` (3.12) | mark overriding methods; checker errors if the base method does not exist |

```python
from typing import TYPE_CHECKING
if TYPE_CHECKING:
    from myapp.models import User          # only imported by type checkers

def notify(user: "User") -> None: ...
```

---

## 8. PEP 695 Syntax (Python 3.12)

Python 3.12 introduced concise syntax for generics and type aliases, removing the need for `TypeVar` boilerplate. (Unverified locally: this machine runs Python 3.9.)

```python
# generic function: T is scoped to the function
def first[T](items: list[T]) -> T:
    return items[0]

# generic class: no Generic[T] base needed
class Stack[T]:
    def __init__(self) -> None:
        self._items: list[T] = []
    def push(self, item: T) -> None:
        self._items.append(item)
    def pop(self) -> T:
        return self._items.pop()

# bounded and constrained type parameters
def biggest[N: (int, float)](a: N, b: N) -> N:            # constraints
    return a if a > b else b

def render[S: Hashable](x: S) -> str: ...                  # bound

# type alias statement (lazily evaluated, supports recursion)
type JSON = dict[str, JSON] | list[JSON] | str | int | float | bool | None
type Pair[T] = tuple[T, T]

# ParamSpec and TypeVarTuple
def logged[**P, R](func: Callable[P, R]) -> Callable[P, R]: ...
def args_to_tuple[*Ts](*args: *Ts) -> tuple[*Ts]: ...
```

Differences from the old style: type parameters are declared right after the name, their **variance is inferred** by the checker, they are scoped to the definition (no module-level `T = TypeVar("T")`), and `type X = ...` creates a `TypeAliasType`. Python 3.13 added defaults (`class Box[T = int]`). The old syntax still works and is needed to support Python below 3.12.

---

## 9. Runtime vs Static: What Hints Really Do

Annotations are stored on the object and ignored by the interpreter:

```python
def f(x: int) -> str:
    return x                       # runs fine: returns an int

f.__annotations__                  # {'x': <class 'int'>, 'return': <class 'str'>}
```

Two worlds:

| | Static checking | Runtime use |
|---|---|---|
| Who | mypy, pyright, pyre, IDEs | Pydantic, FastAPI, typer, SQLModel, dataclasses, `typing.get_type_hints` |
| When | before running (CI, editor) | when the program runs |
| Enforces types | at analysis time | only where a library validates |
| Cost | none at runtime | validation overhead |

Reading annotations at runtime: `typing.get_type_hints(obj)` resolves forward references and `from __future__ import annotations` strings; `inspect.signature(f)` gives parameters; 3.14 adds `annotationlib`.

Consequences:

- Type hints cannot protect you from bad external data (HTTP bodies, files, env vars). Validate at the boundary with Pydantic, and rely on static types inside your code.
- `from __future__ import annotations` makes annotations strings, which can break libraries that evaluate them (Pydantic generally handles this, but locally defined classes may not resolve).
- `isinstance(x, list[int])` is invalid (`TypeError`): generics are erased at runtime. Use `isinstance(x, list)`.
- `# type: ignore[code]` silences one line; use it narrowly, with a reason.

---

## 10. mypy and pyright in Practice

### mypy

```bash
pip install mypy
mypy app/              # check a package
mypy --strict app/     # strictest settings
```

A real run (mypy installed in a local virtual environment) on a file with two mistakes:

```python
def f(x: int) -> str:
    return x
f("a")
```

printed:

```
m.py:2: error: Incompatible return value type (got "int", expected "str")  [return-value]
m.py:3: error: Argument 1 to "f" has incompatible type "str"; expected "int"  [arg-type]
Found 2 errors in 1 file (checked 1 source file)
```

Configuration in `pyproject.toml`:

```toml
[tool.mypy]
python_version = "3.12"
strict = true                       # enables many flags, including disallow_untyped_defs
warn_unused_ignores = true
plugins = ["pydantic.mypy"]         # Pydantic plugin for better model checking

[[tool.mypy.overrides]]
module = ["some_untyped_lib.*"]
ignore_missing_imports = true
```

Typical flags: `disallow_untyped_defs` (every function annotated), `disallow_any_generics`, `no_implicit_optional`, `warn_return_any`, `check_untyped_defs`. Third-party stubs install as `types-requests`, `types-PyYAML`, etc. Libraries mark themselves typed with a `py.typed` file.

### pyright

Microsoft's checker (powers Pylance in VS Code); fast, strict about inference, quick to support new typing features. Install with `pip install pyright` or `npm i -g pyright`.

```toml
[tool.pyright]
include = ["app"]
pythonVersion = "3.12"
typeCheckingMode = "standard"       # "basic", "standard", or "strict"
```

### Adopting types in a project

1. Start with `check_untyped_defs` and fix the real errors.
2. Annotate public functions and models, then enable `disallow_untyped_defs` per package using `[[tool.mypy.overrides]]`.
3. Run the checker in CI and as a pre-commit hook next to ruff (linting/formatting).
4. Prefer `object`, generics and Protocols over `Any`; limit `cast` and `type: ignore`.
5. Newer fast checkers exist (Astral's `ty`, Meta's `pyrefly`) but mypy and pyright remain the reference tools.

Checkers disagree in edge cases; pick one as the CI authority.

---

## 11. Pydantic v2: BaseModel and Validation

**Pydantic** is the most widely used data validation library in Python and the engine behind FastAPI. You declare a model with type hints; Pydantic parses and validates input data, converting types where sensible, and raises clear errors otherwise. Version 2 (2023) rewrote the core in Rust (`pydantic-core`) for speed. Install: `pip install pydantic` (plus `pydantic-settings` for settings, and `pydantic[email]` for `EmailStr`).

```python
from datetime import datetime
from typing import Optional
from pydantic import BaseModel

class User(BaseModel):
    id: int
    name: str
    age: int
    created: Optional[datetime] = None
    tags: list[str] = []          # copied per instance: Pydantic handles mutable defaults safely

u = User(id="1", name="Ann", age="30", created="2025-01-02T03:04:05")
print(u)
# id=1 name='Ann' age=30 created=datetime.datetime(2025, 1, 2, 3, 4, 5) tags=[]
```

(Output verified with Pydantic 2.13.5 on Python 3.9; version-specific details such as exact error text may differ slightly in other releases.)

Observe what happened: the strings `"1"` and `"30"` became integers and the ISO string became a `datetime`. This is **lax mode** coercion (the default). Models are also type-checkable and autocomplete in editors.

### Validation errors

Bad data raises `ValidationError` listing **all** problems at once:

```python
from pydantic import ValidationError

try:
    User(id="x", name="Ann", age=200)
except ValidationError as e:
    print(e.error_count())
    for err in e.errors():
        print(err["loc"], err["type"], err["msg"])
# ('id',) int_parsing Input should be a valid integer, unable to parse string as an integer
```

`e.errors()` returns a list of dicts with `loc` (path to the field), `type` (stable code), `msg`, `input`. FastAPI turns this into a 422 response automatically. `e.json()` gives a JSON string.

### Parsing entry points

| Method | Purpose |
|---|---|
| `Model(**data)` | construct and validate from keyword arguments |
| `Model.model_validate(obj)` | validate a dict (or object with attributes, with `from_attributes=True`) |
| `Model.model_validate_json(text)` | parse and validate JSON directly (fast path, no intermediate dict) |
| `Model.model_construct(**data)` | **skip validation** (trusted data only) |
| `TypeAdapter(list[User]).validate_python(data)` | validate arbitrary types without a model |

```python
from pydantic import TypeAdapter
ta = TypeAdapter(list[int])
ta.validate_python(["1", 2, "3"])        # [1, 2, 3]
```

### Strict mode

Lax mode converts `"1"` to `1`. Strict mode refuses: use `model_config = ConfigDict(strict=True)`, `Model.model_validate(data, strict=True)`, or per-field `Field(strict=True)` / types such as `StrictInt`, `StrictStr`. Use strict mode for internal data pipelines; keep lax mode for form-like input (query strings, env vars).

### Models are mutable by default

Assignment is not validated unless you set `validate_assignment=True`; `frozen=True` makes instances immutable and hashable.

---

## 12. Field, Constraints and Config

`Field()` adds constraints, defaults, aliases and documentation:

```python
from typing import Annotated, Literal
from pydantic import BaseModel, Field, ConfigDict

class User(BaseModel):
    model_config = ConfigDict(str_strip_whitespace=True, extra="forbid")

    id: int
    name: Annotated[str, Field(min_length=2, max_length=20)]
    age: int = Field(ge=0, le=150, description="Age in years")
    role: Literal["admin", "user"] = "user"
    tags: list[str] = Field(default_factory=list, max_length=10)
```

Common constraints:

| Type | Options |
|---|---|
| numbers | `gt`, `ge`, `lt`, `le`, `multiple_of` |
| strings | `min_length`, `max_length`, `pattern` |
| collections | `min_length`, `max_length` |
| decimals | `max_digits`, `decimal_places` |
| any | `default`, `default_factory`, `alias`, `description`, `examples`, `exclude`, `frozen` |

Ready-made types: `EmailStr` (needs `email-validator`), `HttpUrl`, `AnyUrl`, `PostgresDsn`, `SecretStr` (masks in repr and logs), `UUID`, `datetime`, `date`, `Decimal`, `Path`, `IPvAnyAddress`, `conint(...)`-style helpers (prefer `Annotated[int, Field(...)]`), `PositiveInt`, `NonNegativeInt`, `constr`.

Verified error output for `User(id="x", name="a", age=200, extra=1)` with the config above:

```
('id',) int_parsing Input should be a valid integer, unable to parse string as an integer
('name',) string_too_short String should have at least 2 characters
('age',) less_than_equal Input should be less than or equal to 150
('extra',) extra_forbidden Extra inputs are not permitted
```

### Aliases

```python
class Item(BaseModel):
    model_config = ConfigDict(populate_by_name=True)
    item_id: int = Field(alias="itemId")           # JSON uses camelCase

Item.model_validate({"itemId": 1})
```

`alias_generator=to_camel` (from `pydantic.alias_generators`) applies a rule to all fields.

### Important config options (`model_config = ConfigDict(...)`)

| Option | Effect |
|---|---|
| `extra` | `"ignore"` (default), `"forbid"` (error), `"allow"` |
| `frozen` | immutable and hashable |
| `strict` | disable type coercion |
| `str_strip_whitespace`, `str_to_lower` | normalize strings |
| `validate_assignment` | re-validate on attribute assignment |
| `from_attributes` | read from objects (ORM instances): `Model.model_validate(orm_obj)` (v1 name: `orm_mode`) |
| `populate_by_name` | accept field names as well as aliases |
| `use_enum_values` | store enum values instead of members |

Gotchas: in v2 an `Optional[int]` field **without a default is required** (it may be `None` but must be supplied); write `= None` to make it optional. Mutable defaults like `[]` are safe in Pydantic (copied), unlike in plain classes.

---

## 13. Validators and model_validator

### Field validators

```python
from pydantic import BaseModel, field_validator

class Signup(BaseModel):
    username: str
    password: str

    @field_validator("username")
    @classmethod
    def clean_username(cls, v: str) -> str:
        v = v.strip().lower()
        if not v.isalnum():
            raise ValueError("username must be alphanumeric")
        return v

    @field_validator("password")
    @classmethod
    def strong_password(cls, v: str) -> str:
        if len(v) < 8 or v.isalpha():
            raise ValueError("password must be at least 8 characters and include a non-letter")
        return v
```

- Decorate with `@field_validator("field", ...)` **and** `@classmethod`; return the (possibly changed) value; raise `ValueError` or `AssertionError` (not `ValidationError`) to signal failure.
- `mode="after"` (default) runs after Pydantic's own parsing so `v` already has the declared type; `mode="before"` receives the raw input (use it to normalize or pre-convert); `mode="wrap"` wraps the standard validator; `mode="plain"` replaces it.
- `field_validator("*")` applies to all fields. Access earlier fields with the `info: ValidationInfo` argument (`info.data`). Validators see fields in definition order.
- Reusable validators are best written as `Annotated` types: `Lowercase = Annotated[str, AfterValidator(str.lower)]` (also `BeforeValidator`, `PlainValidator`, `WrapValidator`).

### model_validator: rules across fields

```python
from pydantic import BaseModel, model_validator

class DateRange(BaseModel):
    start: int
    end: int

    @model_validator(mode="after")
    def check_order(self) -> "DateRange":
        if self.start > self.end:
            raise ValueError("start must be <= end")
        return self
```

Verified: `Rng(lo=5, hi=1)` raised with message `Value error, lo must be <= hi`. `mode="before"` receives the raw input (a dict or object) as a classmethod; use it to reshape data (rename keys, fill defaults) before field validation:

```python
@model_validator(mode="before")
@classmethod
def lift_legacy_field(cls, data):
    if isinstance(data, dict) and "fullname" in data:
        data = {**data, "name": data.pop("fullname")}
    return data
```

Typical cross-field rules: password confirmation, "either field A or B", start before end, totals matching line items.

### Validating function arguments

```python
from pydantic import validate_call

@validate_call
def charge(amount_cents: int, currency: str = "USD") -> str:
    return f"{amount_cents} {currency}"

charge("500")      # '500 USD'   (coerced)
charge("abc")      # ValidationError
```

---

## 14. Serialization: model_dump and JSON

```python
u = User.model_validate_json('{"id": 2, "name": "bob", "age": 5}')

u.model_dump()                          # dict with Python types (datetime stays datetime)
u.model_dump(mode="json")               # dict with JSON-compatible values (datetime -> str)
u.model_dump_json(indent=2)             # JSON string
u.model_dump(exclude={"tags"})          # drop fields
u.model_dump(include={"id", "name"})    # keep only these
u.model_dump(exclude_none=True)         # skip None values
u.model_dump(exclude_unset=True)        # only fields explicitly provided (PATCH payloads)
u.model_dump(by_alias=True)             # use alias names
```

Verified outputs from a model with a computed field:

```
{'id': 1, 'name': 'Ann', 'age': 30, 'role': 'user', 'tags': [], 'created': datetime.datetime(2025, 1, 2, 3, 4, 5), 'label': 'Ann (30)'}
{"id":1,"name":"Ann","age":30,"role":"user","created":"2025-01-02T03:04:05","label":"Ann (30)"}
```

`model_dump_json` emits compact JSON and handles `datetime`, `UUID`, `Decimal`, `Enum`, `bytes`, `Path` natively, so no custom `JSONEncoder` is needed (compare with file 07).

### Custom serialization

```python
from pydantic import BaseModel, field_serializer
from decimal import Decimal

class Invoice(BaseModel):
    total: Decimal

    @field_serializer("total")
    def ser_total(self, v: Decimal) -> str:
        return f"{v:.2f}"
```

`@model_serializer` customizes the whole object; `SecretStr` fields serialize as `'**********'`.

### Copying and updating

```python
u2 = u.model_copy(update={"name": "Robert"})        # note: update values are NOT validated
```

### JSON Schema

```python
User.model_json_schema()      # dict describing the model (properties, required, constraints)
```

This is what FastAPI embeds in its OpenAPI document and Swagger UI.

### Updating via PATCH

```python
class UserUpdate(BaseModel):
    name: str | None = None
    age: int | None = None

patch = UserUpdate.model_validate(request_json).model_dump(exclude_unset=True)
for key, value in patch.items():
    setattr(db_user, key, value)
```

`exclude_unset` distinguishes "field omitted" from "field explicitly set to null".

---

## 15. Nested Models, Computed Fields and Discriminated Unions

### Nested models and generics

```python
class Address(BaseModel):
    street: str
    city: str

class Customer(BaseModel):
    name: str
    addresses: list[Address] = []

c = Customer.model_validate({"name": "Ann", "addresses": [{"street": "1 Main", "city": "X"}]})
c.addresses[0].city      # 'X'
```

Errors report nested paths: `('addresses', 0, 'city')`. Generic models:

```python
from typing import Generic, TypeVar
from pydantic import BaseModel
T = TypeVar("T")

class Page(BaseModel, Generic[T]):
    items: list[T]
    total: int
    page: int

Page[User](items=[...], total=100, page=1)
```

Self-referencing models use a string annotation and `model_rebuild()` if needed.

### computed_field

Expose a derived value in serialization and the JSON Schema:

```python
from pydantic import BaseModel, computed_field

class Rect(BaseModel):
    w: float
    h: float

    @computed_field
    @property
    def area(self) -> float:
        return self.w * self.h

Rect(w=2, h=3).model_dump()      # {'w': 2.0, 'h': 3.0, 'area': 6.0}
```

(A computed field appeared as `label` in the verified output above.) Computed fields are output-only: they are not accepted as input.

### Discriminated unions

When a field can be one of several shapes, a **discriminator** field makes validation fast and the errors precise:

```python
from typing import Annotated, Literal, Union
from pydantic import BaseModel, Field

class Card(BaseModel):
    type: Literal["card"]
    number: str

class Paypal(BaseModel):
    type: Literal["paypal"]
    email: str

class Payment(BaseModel):
    method: Annotated[Union[Card, Paypal], Field(discriminator="type")]

Payment.model_validate({"method": {"type": "paypal", "email": "a@b.co"}})
```

Without a discriminator Pydantic tries each member in "smart mode" and picks the best match, which is slower and gives noisier errors.

### Using models with ORMs

```python
class UserOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    email: str

UserOut.model_validate(sqlalchemy_user)       # reads attributes instead of dict keys
```

Keep separate models for input (`UserCreate`), update (`UserUpdate`) and output (`UserOut`, without the password hash) rather than reusing one model everywhere.

---

## 16. Settings Management with pydantic-settings

`pydantic-settings` (separate package since v2: `pip install pydantic-settings`) loads configuration from environment variables, `.env` files and secrets directories, validates and converts types, and fails at startup with a clear message when something is missing or malformed.

```python
from pydantic import Field, PostgresDsn, SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        env_prefix="APP_",              # APP_DEBUG -> debug
        extra="ignore",
    )

    debug: bool = False
    port: int = 8000
    database_url: PostgresDsn
    secret_key: SecretStr
    allowed_hosts: list[str] = Field(default_factory=lambda: ["localhost"])

settings = Settings()                    # reads env + .env, validates
```

Verified with a smaller class (`env_prefix="APP_"`, `debug: bool`, `port: int`) after setting `APP_DEBUG=true` and `APP_PORT=9000`:

```
debug=True port=9000
```

so the strings `"true"` and `"9000"` were converted to `bool` and `int`.

Behavior and rules:

- **Priority** (highest first): arguments passed to the constructor, environment variables, `.env` file values, secrets directory, field defaults. Real environment variables beat `.env`, which is what you want in production.
- Field names match environment variable names case-insensitively (`database_url` <-> `DATABASE_URL`).
- Complex values (lists, dicts) are read as JSON in environment variables: `ALLOWED_HOSTS='["a.com","b.com"]'`. Nested models use a delimiter: `env_nested_delimiter="__"` gives `DB__HOST=...`.
- `SecretStr` hides values in `repr` and logs; call `.get_secret_value()` to use them.
- Missing required fields raise `ValidationError` at import/startup: fail fast.
- Also supports TOML/YAML/JSON sources via customized sources, and CLI parsing (`CliApp`).

Pattern for web apps: create the settings object once and cache it, so it can be overridden in tests.

```python
from functools import lru_cache

@lru_cache
def get_settings() -> Settings:
    return Settings()

# FastAPI
from fastapi import Depends
@app.get("/info")
def info(settings: Settings = Depends(get_settings)):
    return {"debug": settings.debug}
```

Test override: `app.dependency_overrides[get_settings] = lambda: Settings(database_url="sqlite://...", ...)`. In file 07 the underlying environment-variable and `.env` mechanics are explained.

---

## 17. dataclasses vs Pydantic vs attrs

Three libraries solve "a class that mostly holds data" with different priorities.

| | `dataclasses` (stdlib) | Pydantic `BaseModel` | `attrs` |
|---|---|---|---|
| Install | none | `pip install pydantic` | `pip install attrs` |
| Runtime validation | none | yes, built in (core feature) | opt-in validators |
| Type coercion | none | yes (lax) or strict | via converters |
| Serialization | `asdict`; manual JSON | `model_dump`, `model_dump_json` | `attrs.asdict`; use `cattrs` for structure/unstructure |
| JSON Schema | no | yes | no |
| Speed (creation) | very fast | slower (validation work, Rust core) | very fast |
| Immutability | `frozen=True` | `frozen=True` | `frozen=True` / `@define(frozen=True)` |
| Slots | `slots=True` (3.10) | n/a | default in `@define` |
| Frameworks | general purpose | FastAPI, LangChain, settings | general purpose, used by many libraries |
| Best for | internal value objects | external input, API schemas, config | rich internal models with validators/converters, libraries needing 3.7 support |

```python
from dataclasses import dataclass
import attrs
from pydantic import BaseModel

@dataclass
class P1:
    x: int
    y: int = 0

@attrs.define
class P2:
    x: int = attrs.field(validator=attrs.validators.instance_of(int))
    y: int = 0

class P3(BaseModel):
    x: int
    y: int = 0

P1("5")         # accepted silently: x is the string "5"
P3(x="5")       # x == 5 (coerced); P3(x="abc") raises ValidationError
```

Decision guide:

1. Data comes from **outside** your process (HTTP body, file, env, message queue)? Use **Pydantic**.
2. Data is created and passed **inside** trusted code? A **dataclass** is enough and lighter (for example, results of a calculation, DTOs between layers).
3. Need ORM entities? Use the ORM's own models (SQLAlchemy declarative classes, Django models) and convert with Pydantic `from_attributes` at the API edge. SQLModel combines SQLAlchemy and Pydantic.
4. Pydantic also offers `pydantic.dataclasses.dataclass`: standard-like dataclass syntax with validation.
5. `typing.NamedTuple` and `TypedDict` are lighter still (no validation).

Avoid duplicating the same model in three libraries; choose one per layer and convert deliberately.

---

## 18. Typing in Web APIs

Type hints become behavior in modern Python web frameworks.

### FastAPI

```python
from typing import Annotated
from fastapi import FastAPI, Query, Path, Depends, HTTPException
from pydantic import BaseModel, Field, EmailStr

app = FastAPI()

class UserCreate(BaseModel):
    email: EmailStr
    password: str = Field(min_length=8)

class UserOut(BaseModel):
    id: int
    email: EmailStr

@app.post("/users", response_model=UserOut, status_code=201)
async def create_user(body: UserCreate) -> UserOut:        # body validated from JSON
    ...

@app.get("/users/{user_id}", response_model=UserOut)
async def get_user(
    user_id: Annotated[int, Path(gt=0)],                    # path parameter, validated
    verbose: Annotated[bool, Query()] = False,              # query parameter, coerced from "true"
    current: Annotated[User, Depends(get_current_user)] = ...,
):
    ...
```

(Unverified locally; FastAPI was not installed.) How annotations are used:

- A parameter typed with a Pydantic model is read from the **JSON body**; a plain type is a **query** parameter unless it appears in the path template.
- Return annotations / `response_model` **filter** the response (so `password` can never leak) and drive OpenAPI docs at `/docs`.
- `int`, `float`, `bool`, `UUID`, `datetime`, `Enum` and `list[...]` are converted and validated; failures produce HTTP 422 with Pydantic's error list.
- `Optional`/`| None` with a default marks a parameter optional.

### Flask and Django

Flask and Django do not read annotations themselves, but you can validate with Pydantic manually (`UserCreate.model_validate(request.get_json())`), or use libraries such as `flask-pydantic`, `spectree` or Django Ninja (FastAPI-like on Django). Django REST Framework uses serializers (similar role to Pydantic models).

### Best practices

- Separate request models, response models and database models; never return the ORM object containing sensitive columns.
- Use `Literal`/`Enum` for fixed options; `Annotated` types for reusable constraints (`PositiveInt`, `Slug`).
- Keep `Optional` meaningful: `None` means "absent", not "empty".
- Use `exclude_unset=True` for PATCH semantics.
- Type your dependencies and service layers with Protocols so you can substitute fakes in tests.
- Run mypy/pyright in CI; the Pydantic mypy plugin understands model constructors.
- Version your API schemas deliberately: adding optional fields is backward compatible; renaming or removing is not.

---

## Quick Cheat Sheet

```python
# basics
x: int = 1
def f(a: int, b: str | None = None) -> list[str]: ...
list[int], dict[str, int], tuple[int, ...], set[str]   # 3.9+
X | Y (3.10+), Optional[X], Callable[[int], str], type[T]

# generics
T = TypeVar("T")
def first(xs: list[T]) -> T: ...
class Stack(Generic[T]): ...
def first[T](xs: list[T]) -> T: ...          # 3.12
type JSON = dict[str, JSON] | list[JSON] | str | int | None   # 3.12

# tools
Literal["a", "b"]; TypedDict; Annotated[int, Field(gt=0)]; Final; Self (3.11)
Protocol; ParamSpec (3.10); overload; NewType; TYPE_CHECKING; cast; @override (3.12)

# check
mypy --strict app/        pyright

# pydantic v2
class M(BaseModel):
    model_config = ConfigDict(extra="forbid", frozen=False, from_attributes=True)
    id: int
    name: str = Field(min_length=1)
M.model_validate(d); M.model_validate_json(s)
m.model_dump(exclude_unset=True); m.model_dump_json(); M.model_json_schema()
@field_validator("name") @classmethod ...
@model_validator(mode="after") ...
@computed_field @property ...
class S(BaseSettings): model_config = SettingsConfigDict(env_file=".env")
```

| v1 name | v2 name |
|---|---|
| `.dict()` | `.model_dump()` |
| `.json()` | `.model_dump_json()` |
| `parse_obj` | `model_validate` |
| `parse_raw` | `model_validate_json` |
| `@validator` | `@field_validator` (+ `@classmethod`) |
| `@root_validator` | `@model_validator` |
| `class Config:` | `model_config = ConfigDict(...)` |
| `orm_mode=True` | `from_attributes=True` |
| `BaseSettings` in pydantic | package `pydantic-settings` |
| `schema()` | `model_json_schema()` |

| Rule | Why |
|---|---|
| hints are not enforced at runtime | validate external data with Pydantic |
| accept `Iterable`/`Sequence`/`Mapping`, return concrete types | flexible APIs |
| `Optional[X]` means `X \| None`, not "optional argument" | common confusion |
| separate input/output/DB models | avoid leaking fields |
| settings validated at startup | fail fast |

---

## Practice Questions

**1. Do type hints cause Python to raise an error when you pass the wrong type? What enforces them?**

<details><summary>Answer</summary>

No. The interpreter stores annotations but does not enforce them, so `def f(x: int)` accepts a string. Static checkers (mypy, pyright, IDEs) report mismatches before runtime, and libraries such as Pydantic and FastAPI read the annotations at runtime to validate and convert data deliberately.
</details>

**2. What is the difference between `Optional[str]`, `str | None`, and `x: str = None`-style optional arguments?**

<details><summary>Answer</summary>

`Optional[str]` and `str | None` (3.10+) are identical: the value may be a string or `None`. Neither means the parameter can be omitted; that requires a default value (`x: str | None = None`). Writing `x: str = None` is an implicit optional, which strict checkers reject (`no_implicit_optional`); declare `str | None` explicitly.
</details>

**3. Why prefer `Sequence[int]` over `list[int]` for a read-only parameter?**

<details><summary>Answer</summary>

`Sequence` is covariant and more general: callers can pass lists, tuples, ranges and other sequences, and the function signals it will not mutate the argument. `list[int]` is invariant and demands exactly a list (a `list[bool]` would not even be accepted). Accept the most general abstract type you actually need and return a concrete one.
</details>

**4. Write a typed decorator that preserves the wrapped function's signature.**

<details><summary>Answer</summary>

```python
import functools
from collections.abc import Callable
from typing import ParamSpec, TypeVar

P = ParamSpec("P")
R = TypeVar("R")

def logged(func: Callable[P, R]) -> Callable[P, R]:
    @functools.wraps(func)
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
        print("calling", func.__name__)
        return func(*args, **kwargs)
    return wrapper
```

`ParamSpec` captures the parameter list and `R` the return type, so the checker still knows the decorated function's real signature. On 3.12 the same can be written `def logged[**P, R](func: Callable[P, R]) -> Callable[P, R]`.
</details>

**5. How do the Python 3.12 `type` statement and `class Stack[T]` syntax differ from the older TypeVar approach?**

<details><summary>Answer</summary>

PEP 695 lets you declare type parameters inline (`def first[T](xs: list[T]) -> T`, `class Stack[T]`), scoped to that definition, with variance inferred automatically, and removes the module-level `T = TypeVar("T")` plus `Generic[T]` base boilerplate. `type JSON = ...` creates a lazily evaluated alias that can refer to itself. The older syntax still works and is required for Python versions before 3.12.
</details>

**6. What does Pydantic do with `User(id="1", age="30")` where both are declared `int`, and how do you prevent that coercion?**

<details><summary>Answer</summary>

In the default lax mode it converts the numeric strings to integers (`id=1`, `age=30`). To forbid coercion use strict mode: `ConfigDict(strict=True)` on the model, `Model.model_validate(data, strict=True)`, or strict types / `Field(strict=True)` on specific fields. Non-numeric strings raise `ValidationError` in both modes.
</details>

**7. Write a Pydantic v2 model that requires `end >= start` and explain which validator type you chose.**

<details><summary>Answer</summary>

```python
from pydantic import BaseModel, model_validator

class Period(BaseModel):
    start: int
    end: int

    @model_validator(mode="after")
    def check_order(self):
        if self.end < self.start:
            raise ValueError("end must be >= start")
        return self
```

A `model_validator(mode="after")` runs once all fields are individually validated, so it can compare them; a `field_validator` sees one field at a time (with earlier fields only via `info.data`). The raised `ValueError` is reported as a `ValidationError` with message `Value error, end must be >= start`.
</details>

**8. How does `model_dump(exclude_unset=True)` help implement a PATCH endpoint?**

<details><summary>Answer</summary>

It returns only the fields the client actually supplied, so omitted fields are not overwritten with defaults, while a field explicitly set to `null` is still included. You apply that dictionary to the stored object, giving true partial-update semantics. Without it you cannot distinguish "not sent" from "sent as None".
</details>

**9. How does pydantic-settings decide a value when `PORT` is set both in a `.env` file and in the real environment?**

<details><summary>Answer</summary>

Priority from highest to lowest is: init arguments, real environment variables, `.env` file, secrets directory, field defaults. The real environment variable wins, which lets production configuration override a developer's local `.env`. Values are converted to the annotated types (for instance `"9000"` to `int`) and a missing required field fails at startup.
</details>

**10. When would you choose a plain dataclass over Pydantic, and what is the cost of using Pydantic everywhere?**

<details><summary>Answer</summary>

Choose a dataclass for internal, already-trusted data (value objects, results passed between layers) where validation would be wasted work and you want minimal overhead and no dependency. Use Pydantic at boundaries where data enters from outside. Using Pydantic everywhere adds validation cost on every construction, couples domain code to a third-party library, and coercion can hide bugs in internal code; strict mode and `model_construct` can reduce the overhead but the better answer is to validate once at the edge.
</details>
