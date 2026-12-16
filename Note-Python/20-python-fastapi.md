# Python FastAPI

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What FastAPI Is](#1-what-fastapi-is)
2. [Installation and the First App](#2-installation-and-the-first-app)
3. [Path Parameters](#3-path-parameters)
4. [Query Parameters](#4-query-parameters)
5. [Request Bodies and Pydantic Models](#5-request-bodies-and-pydantic-models)
6. [Validation in Depth](#6-validation-in-depth)
7. [Response Models and Status Codes](#7-response-models-and-status-codes)
8. [Headers, Cookies and Forms](#8-headers-cookies-and-forms)
9. [Dependency Injection](#9-dependency-injection)
10. [Routers with APIRouter](#10-routers-with-apirouter)
11. [async def vs def Endpoints](#11-async-def-vs-def-endpoints)
12. [Background Tasks](#12-background-tasks)
13. [Middleware and CORS](#13-middleware-and-cors)
14. [Exception Handlers](#14-exception-handlers)
15. [File Uploads](#15-file-uploads)
16. [WebSockets](#16-websockets)
17. [Lifespan Events and Settings](#17-lifespan-events-and-settings)
18. [SQLAlchemy Integration](#18-sqlalchemy-integration)
19. [Authentication with OAuth2 Password Flow and JWT](#19-authentication-with-oauth2-password-flow-and-jwt)
20. [Pagination Patterns](#20-pagination-patterns)
21. [OpenAPI Customization](#21-openapi-customization)
22. [Testing with TestClient and httpx](#22-testing-with-testclient-and-httpx)
23. [Project Structure for Large Apps](#23-project-structure-for-large-apps)
24. [Deployment with uvicorn and gunicorn](#24-deployment-with-uvicorn-and-gunicorn)
25. [Quick Cheat Sheet](#quick-cheat-sheet)
26. [Practice Questions](#practice-questions)

---

## 1. What FastAPI Is

FastAPI is a modern Python web framework for building APIs. It is built from three pieces:

| Piece | Role |
|---|---|
| **Starlette** | The ASGI toolkit: routing, requests, responses, middleware, WebSockets, `TestClient` |
| **Pydantic** | Data validation and serialization from Python type hints |
| **OpenAPI / JSON Schema** | Generated automatically, giving interactive docs at `/docs` (Swagger UI) and `/redoc` |

Core idea: **you declare types, FastAPI does the rest**. A function parameter's type hint decides whether it is a path, query or body parameter, how it is validated, what error is returned on bad input, and how it appears in the generated docs.

```
HTTP request -> uvicorn (ASGI server) -> Starlette routing -> dependency resolution
             -> Pydantic validation -> your function -> response_model serialization -> HTTP response
```

FastAPI is **ASGI** (async capable), so it can handle many concurrent I/O-bound requests and WebSockets. It also runs plain `def` endpoints in a thread pool.

Versions: the examples here were run on Python 3.9 with FastAPI 0.128, Pydantic 2.13, Starlette 0.49, httpx 0.28, SQLAlchemy 2.0, PyJWT. Modern syntax that needs Python 3.10+ (`str | None`, `match`) is marked as not run locally.

---

## 2. Installation and the First App

```bash
python -m venv .venv && source .venv/bin/activate
pip install "fastapi[standard]"      # fastapi + uvicorn + the fastapi CLI + httpx + jinja2 + python-multipart
# or the minimal way
pip install fastapi uvicorn
```

```python
# main.py
from fastapi import FastAPI

app = FastAPI(title="Demo", version="1.0")

@app.get("/")
def root():
    return {"app": "demo"}
```

Run:

```bash
fastapi dev main.py              # development, auto-reload (needs fastapi[standard])
fastapi run main.py              # production-style
uvicorn main:app --reload        # classic: module "main", variable "app"
```

Open:

- `http://127.0.0.1:8000/docs` for Swagger UI
- `http://127.0.0.1:8000/redoc` for ReDoc
- `http://127.0.0.1:8000/openapi.json` for the raw schema

HTTP method decorators: `@app.get`, `@app.post`, `@app.put`, `@app.patch`, `@app.delete`, `@app.options`, `@app.head`.

---

## 3. Path Parameters

Names in `{braces}` in the path become function arguments. The type hint converts and validates them.

```python
from typing import Annotated
from fastapi import Path

@app.get("/users/{user_id}")
def user(user_id: Annotated[int, Path(ge=1, description="User id")]):
    return {"user_id": user_id}
```

Verified results:

```
GET /users/5   -> {'user_id': 5, ...}
GET /users/0   -> 422 {'detail': [{'type': 'greater_than_equal', 'loc': ['path', 'user_id'],
                       'msg': 'Input should be greater than or equal to 1', 'input': '0', 'ctx': {'ge': 1}}]}
GET /users/abc -> 422, type 'int_parsing', msg 'Input should be a valid integer, unable to parse string as an integer'
```

So a bad path value never reaches your code: FastAPI answers `422 Unprocessable Entity` with a structured error list. `loc` says where the error is (`path`, `query`, `body`, `header`), `msg` explains.

### Enum values and paths containing slashes

```python
from enum import Enum

class Role(str, Enum):
    admin = "admin"
    user = "user"

@app.get("/roles/{role}")
def by_role(role: Role):                    # only "admin" or "user" accepted, else 422
    return {"role": role.value}

@app.get("/files/{file_path:path}")         # :path lets the value contain slashes
def files(file_path: str):
    return {"file_path": file_path}
```

### Route order matters

Routes are matched in declaration order. Declare fixed paths before parameterized ones:

```python
@app.get("/users/me")            # must come first
def me(): ...

@app.get("/users/{user_id}")
def user(user_id: int): ...
```

---

## 4. Query Parameters

Function parameters that are not in the path and are simple types (int, str, bool, float...) are query parameters.

```python
from typing import Annotated, Optional
from fastapi import Query

@app.get("/search")
def search(
    q: Optional[str] = None,                                 # optional; on 3.10+: str | None = None
    limit: Annotated[int, Query(ge=1, le=100)] = 10,         # default 10, validated range
    tags: Annotated[list[str], Query()] = [],                # ?tags=a&tags=b
    active: bool = True,                                     # accepts true/false/1/0/yes/no/on/off
):
    return {"q": q, "limit": limit, "tags": tags, "active": active}
```

Rules:

| Declaration | Meaning |
|---|---|
| `q: str` | Required |
| `q: str = "x"` | Optional with default |
| `q: Optional[str] = None` | Optional, `None` when absent |
| `Query(min_length=3, max_length=50, pattern="^a")` | String constraints |
| `Query(alias="item-query")` | Different name in the URL |
| `Query(deprecated=True)` | Marks it deprecated in the docs |

Verified: `GET /users/1?limit=500` with `limit: Annotated[int, Query(le=100)]` gives `422` with msg `Input should be less than or equal to 100`.

Use the `Annotated[...]` style (current recommended form) so defaults stay plain Python defaults; the older `q: str = Query(...)` form still works.

### Query parameter models

Group many query parameters into a Pydantic model:

```python
from pydantic import BaseModel, Field

class Filters(BaseModel):
    model_config = {"extra": "forbid"}          # unknown query params -> 422
    limit: int = Field(10, gt=0, le=100)
    offset: int = Field(0, ge=0)
    order_by: str = "id"

@app.get("/things")
def things(f: Annotated[Filters, Query()]):
    return f
```

(This feature exists since FastAPI 0.115. It was not exercised in this session.)

---

## 5. Request Bodies and Pydantic Models

A parameter whose type is a Pydantic `BaseModel` is read from the JSON request body.

```python
from pydantic import BaseModel, Field

class ItemIn(BaseModel):
    name: str = Field(min_length=1, max_length=50)
    price: float = Field(gt=0)

@app.post("/items")
def create_item(item: ItemIn):
    return item
```

What FastAPI does for you: reads the body as JSON, validates every field, converts types (`"1.5"` to `1.5` in lax mode), and gives you a model instance with attribute access (`item.name`).

Verified behaviour for `POST /items` with `{"name": "", "price": -1}`:

```
422 {'detail': [
  {'type': 'string_too_short', 'loc': ['body', 'name'], 'msg': 'String should have at least 1 character', ...},
  {'type': 'greater_than',     'loc': ['body', 'price'], 'msg': 'Input should be greater than 0', ...}]}
```

All errors are reported together, with their location.

### Combining path, query and body

```python
@app.put("/items/{item_id}")
def update(item_id: int, item: ItemIn, notify: bool = False):
    return {"item_id": item_id, "notify": notify, **item.model_dump()}
```

FastAPI infers: `item_id` from the path, `item` from the body, `notify` from the query string.

### Several body parameters, embedded body, plain values

```python
from fastapi import Body

@app.post("/transfer")
def transfer(src: ItemIn, dst: ItemIn):                 # body must be {"src": {...}, "dst": {...}}
    ...

@app.post("/one")
def one(item: Annotated[ItemIn, Body(embed=True)]):      # body must be {"item": {...}}
    ...
```

### Nested models, lists, optional fields

```python
from typing import Optional

class Address(BaseModel):
    city: str
    zip: str

class User(BaseModel):
    name: str
    tags: list[str] = []
    address: Optional[Address] = None
    friends: list["User"] = []                  # self-reference works
```

### Pydantic v2 essentials

| v2 API | Replaces (v1) |
|---|---|
| `model.model_dump()` | `.dict()` |
| `model.model_dump_json()` | `.json()` |
| `Model.model_validate(obj)` | `parse_obj` |
| `model_dump(exclude_unset=True)` | partial update payloads (PATCH) |
| `model_config = {"from_attributes": True}` | `class Config: orm_mode = True` |
| `@field_validator`, `@model_validator` | `@validator`, `@root_validator` |
| `model_copy(update={...})` | `.copy(update=...)` |

### PATCH with partial updates

```python
class ItemPatch(BaseModel):
    name: Optional[str] = None
    price: Optional[float] = None

@app.patch("/items/{item_id}")
def patch(item_id: int, patch: ItemPatch):
    changes = patch.model_dump(exclude_unset=True)       # only fields the client actually sent
    ...
```

`exclude_unset=True` distinguishes "not sent" from "sent as null".

---

## 6. Validation in Depth

### Field constraints

| Type | Constraints |
|---|---|
| numbers | `gt`, `ge`, `lt`, `le`, `multiple_of` |
| strings | `min_length`, `max_length`, `pattern` |
| lists | `min_length`, `max_length` |
| special types | `EmailStr` (needs `pip install email-validator`), `HttpUrl`, `UUID`, `datetime`, `date`, `SecretStr` |

### Custom validators

```python
from pydantic import BaseModel, field_validator, model_validator

class Signup(BaseModel):
    username: str
    password: str
    confirm: str

    @field_validator("username")
    @classmethod
    def no_admin(cls, v: str) -> str:
        if v == "admin":
            raise ValueError("reserved")
        return v.lower()

    @model_validator(mode="after")
    def passwords_match(self):
        if self.password != self.confirm:
            raise ValueError("passwords differ")
        return self
```

Verified results:

```
POST {"username":"Bob","password":"a","confirm":"a"}   -> {'u': 'bob'}                 (normalised)
POST {"username":"admin","password":"a","confirm":"b"} -> msg 'Value error, reserved'  (field error first; the model validator doesn't run)
POST {"username":"bob","password":"a","confirm":"b"}   -> msg 'Value error, passwords differ'
```

Raise `ValueError` (or `AssertionError`) inside validators; Pydantic wraps it into a validation error and FastAPI turns that into a 422.

### Extra fields and strictness

By default unknown JSON keys are ignored. Use `model_config = {"extra": "forbid"}` to reject them. In the first verified run, posting `{"name":"pen","price":1.5,"extra":1}` succeeded because extras are ignored by default.

### Examples in the docs

```python
class ItemIn(BaseModel):
    name: str
    price: float
    model_config = {"json_schema_extra": {"examples": [{"name": "pen", "price": 1.5}]}}
```

---

## 7. Response Models and Status Codes

`response_model` filters and validates what you return, so you never leak fields (like password hashes).

```python
from fastapi import status

class ItemOut(BaseModel):
    model_config = {"from_attributes": True}      # allow building from ORM objects
    id: int
    name: str
    price: float

@app.post("/items", response_model=ItemOut, status_code=status.HTTP_201_CREATED)
def create_item(item: ItemIn, db: DB):
    row = ItemRow(**item.model_dump())
    db.add(row)
    db.commit()
    return row                                    # an ORM object; converted to ItemOut
```

Verified output: `POST /items` returned `201 {'id': 1, 'name': 'pen', 'price': 1.5}`.

Also valid: annotate the return type instead (`def f() -> ItemOut:`), which FastAPI uses as the response model.

### Separate input, output and DB models

```python
class UserBase(BaseModel):
    email: str

class UserCreate(UserBase):
    password: str                  # input only

class UserOut(UserBase):
    id: int                        # no password here

@app.post("/users", response_model=UserOut)
def create_user(u: UserCreate): ...
```

### Response model options

| Option | Effect |
|---|---|
| `response_model_exclude_unset=True` | Omit fields never set (e.g. defaults) |
| `response_model_exclude_none=True` | Omit `None` fields |
| `response_model_include={"id"}` / `exclude={"x"}` | Quick filtering (prefer separate models) |
| `response_model=None` | Disable filtering, e.g. when returning a `Response` directly |

### Status codes

Use `status_code=` on the decorator. Conventions: 200 OK, 201 Created (POST), 204 No Content (DELETE, no body), 400 bad request, 401 unauthenticated, 403 forbidden, 404 not found, 409 conflict, 422 validation (FastAPI's default for invalid input).

```python
@app.delete("/items/{item_id}", status_code=204)
def delete(item_id: int, db: DB):
    ...                                          # return nothing
```

### Returning a custom Response

```python
from fastapi.responses import JSONResponse, HTMLResponse, RedirectResponse, FileResponse, StreamingResponse, PlainTextResponse

@app.get("/page", response_class=HTMLResponse)
def page(): return "<h1>Hello</h1>"

@app.get("/go")
def go(): return RedirectResponse("/docs")
```

`ORJSONResponse` and `UJSONResponse` exist for faster JSON if you install the libraries.

---

## 8. Headers, Cookies and Forms

```python
from fastapi import Header, Cookie, Form
from typing import Annotated, Optional

@app.get("/h")
def h(x_token: Annotated[Optional[str], Header()] = None):     # reads the "X-Token" header (underscores -> hyphens)
    return {"t": x_token}

@app.get("/c")
def c(session_id: Annotated[Optional[str], Cookie()] = None):
    return {"session": session_id}
```

Verified: sending header `X-Token: abc` returned `{'t': 'abc'}`.

Form data (HTML forms, `application/x-www-form-urlencoded`) needs `pip install python-multipart`:

```python
@app.post("/login-form")
def login(username: Annotated[str, Form()], password: Annotated[str, Form()]):
    return {"username": username}
```

You cannot mix `Form` fields and a JSON `Body` in one request (HTTP limitation).

Setting response headers and cookies:

```python
from fastapi import Response

@app.get("/set")
def set_cookie(response: Response):
    response.set_cookie("theme", "dark", httponly=True, samesite="lax")
    response.headers["X-Custom"] = "1"
    return {"ok": True}
```

---

## 9. Dependency Injection

A **dependency** is a callable (function or class) that FastAPI calls for you and passes the result into your endpoint via `Depends`. It is how you share DB sessions, current user, pagination parameters, settings and permissions.

### Simple dependency

```python
from fastapi import Depends

def pagination(skip: int = 0, limit: int = 10):
    return {"skip": skip, "limit": limit}

@app.get("/items")
def items(p: Annotated[dict, Depends(pagination)]):
    return p
```

The dependency's own parameters (`skip`, `limit`) become query parameters of the endpoint, validated and documented automatically.

Reusable alias with `Annotated` (very common):

```python
Pagination = Annotated[dict, Depends(pagination)]

@app.get("/items")
def items(p: Pagination): ...
```

### Dependencies with yield (setup and teardown)

```python
def get_db():
    db = SessionLocal()
    try:
        yield db              # value given to the endpoint
    finally:
        db.close()            # runs after the response is produced

DB = Annotated[Session, Depends(get_db)]
```

### Sub-dependencies

Dependencies can depend on other dependencies. FastAPI builds the graph and caches each dependency once per request.

```python
def get_conn():
    order.append("open")
    try:
        yield "conn"
    finally:
        order.append("close")

def get_repo(conn: Annotated[str, Depends(get_conn)]):
    return f"repo({conn})"

@app.get("/a")
def a(repo: Annotated[str, Depends(get_repo)], p: Annotated[dict, Depends(pagination)]):
    order.append("handler")
    return {"repo": repo, **p}
```

Verified: `GET /a?limit=5` returned `{'repo': 'repo(conn)', 'skip': 0, 'limit': 5}` and the recorded order was `['open', 'handler', 'close']`, proving the teardown runs after the endpoint.

Caching: if two dependencies both need `get_conn`, it runs once per request. Use `Depends(fn, use_cache=False)` to disable.

### Class dependencies

```python
class Pager:
    def __init__(self, skip: int = 0, limit: int = 10):
        self.skip, self.limit = skip, limit

@app.get("/x")
def x(p: Annotated[Pager, Depends()]):       # Depends() with no argument uses the annotation as the callable
    ...
```

### Dependencies without a return value

```python
def require_api_key(x_api_key: Annotated[str, Header()]):
    if x_api_key != "secret":
        raise HTTPException(403, "bad key")

@app.get("/guarded", dependencies=[Depends(require_api_key)])
def guarded(): ...

app = FastAPI(dependencies=[Depends(require_api_key)])     # applies to every route
```

### Overriding dependencies in tests

```python
app.dependency_overrides[get_conn] = lambda: "fake"
```

Verified: after the override, `GET /a` returned `{'repo': 'repo(fake)', ...}`. Reset with `app.dependency_overrides.clear()`.

### Gotchas

- Exceptions raised in a `yield` dependency after the response started cannot change the response; keep teardown simple.
- Use a dependency (not a global) for things that must be per-request, like DB sessions.
- Dependencies declared at router or app level run for every matching request, even if the endpoint does not use their value.

---

## 10. Routers with APIRouter

`APIRouter` is FastAPI's equivalent of a Flask blueprint: group related endpoints in their own module.

```python
# app/routers/items.py
from fastapi import APIRouter, Depends

router = APIRouter(prefix="/items", tags=["items"], dependencies=[Depends(current_user)],
                   responses={404: {"description": "Not found"}})

@router.get("/")
def list_items(): ...

@router.get("/{item_id}")
def get_item(item_id: int): ...
```

```python
# app/main.py
from fastapi import FastAPI
from .routers import items, users

app = FastAPI()
app.include_router(items.router)
app.include_router(users.router, prefix="/api/v1")        # extra prefix on top
```

Verified: a router with `prefix="/v1"` and `dependencies=[Depends(current_user)]`: `GET /v1/secret` with a valid token returned `{'secret': 42}`; without a token it returned 401.

Routers can be nested (`router.include_router(other)`) and carry `tags` (grouping in Swagger UI), `prefix`, `dependencies` and `responses`.

---

## 11. async def vs def Endpoints

FastAPI supports both, and the choice matters for performance.

| Declaration | How FastAPI runs it | Use when |
|---|---|---|
| `async def` | Directly on the event loop | You `await` async libraries (httpx.AsyncClient, asyncpg, async SQLAlchemy, aiofiles) |
| `def` | In a **thread pool** worker | You use blocking libraries (psycopg2, requests, regular SQLAlchemy sessions, file/CPU-light work) |

```python
import httpx

@app.get("/async")
async def a():
    async with httpx.AsyncClient() as client:
        r = await client.get("https://example.com")     # does not block the loop
    return {"status": r.status_code}

@app.get("/sync")
def s():
    import requests
    return {"status": requests.get("https://example.com").status_code}   # fine: runs in a thread
```

The most common mistake is calling blocking code inside `async def`:

```python
@app.get("/bad")
async def bad():
    time.sleep(5)                # blocks the whole event loop: every other request waits
```

Fix by using `def`, `await asyncio.sleep(5)`, or `await run_in_threadpool(blocking_fn)` (from `fastapi.concurrency`).

Guidelines:

- If unsure, use plain `def`; it is safe for blocking code.
- Don't mix: an `async def` endpoint using a sync SQLAlchemy session blocks the loop.
- CPU-heavy work belongs in a worker process (Celery, RQ, ProcessPoolExecutor), not in either kind of endpoint.
- Dependencies can also be `def` or `async def`, independently of the endpoint.

---

## 12. Background Tasks

Run small work after the response has been sent (sending an email, writing a log).

```python
from fastapi import BackgroundTasks

def write_log(message: str):
    log.append(message)

@app.post("/notify")
async def notify(bg: BackgroundTasks):
    bg.add_task(write_log, "sent")
    return {"queued": True}
```

Verified: the response was `{'queued': True}` and afterwards the log list contained `['sent']`.

Limits: tasks run in the same process after the response; if the server crashes they are lost, and there is no retry or scheduling. Use a real task queue (Celery, ARQ, RQ, Dramatiq) for long, important or retried jobs.

---

## 13. Middleware and CORS

### Custom middleware

```python
from fastapi import Request

@app.middleware("http")
async def add_header(request: Request, call_next):
    response = await call_next(request)         # runs the rest of the app
    response.headers["X-Process"] = "1"
    return response
```

Verified: the `X-Process` header appeared on responses. Middleware wraps every request; added later means outermost. Useful for timing, request ids, logging and security headers.

Built-in middleware: `GZipMiddleware`, `HTTPSRedirectMiddleware`, `TrustedHostMiddleware`, `SessionMiddleware`, `CORSMiddleware`.

### CORS

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],     # explicit list; "*" cannot be combined with credentials
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

Verified: a preflight `OPTIONS /items` with `Origin: http://localhost:3000` and `Access-Control-Request-Method: POST` returned 200 with `access-control-allow-origin: http://localhost:3000`.

Gotchas: CORS errors in the browser often hide a server error (a 500 response generated outside the CORS middleware has no CORS headers); add CORS middleware last so it wraps the others; CORS is not authentication.

---

## 14. Exception Handlers

### HTTPException

```python
from fastapi import HTTPException

@app.get("/items/{item_id}")
def get_item(item_id: int, db: DB):
    row = db.get(ItemRow, item_id)
    if not row:
        raise HTTPException(status_code=404, detail="Item not found", headers={"X-Error": "1"})
    return row
```

Verified: `GET /items/9` returned `{'detail': 'Item not found'}`.

### Custom exceptions

```python
from fastapi.responses import JSONResponse

class AppError(Exception):
    def __init__(self, msg: str):
        self.msg = msg

@app.exception_handler(AppError)
async def app_error_handler(request: Request, exc: AppError):
    return JSONResponse({"error": exc.msg}, status_code=418)
```

Verified: `GET /boom` raising `AppError("teapot")` returned `418 {'error': 'teapot'}`.

### Customizing validation errors

```python
from fastapi.exceptions import RequestValidationError

@app.exception_handler(RequestValidationError)
async def validation_handler(request: Request, exc: RequestValidationError):
    return JSONResponse(status_code=422, content={"errors": [
        {"field": ".".join(map(str, e["loc"][1:])), "message": e["msg"]} for e in exc.errors()]})
```

Also override Starlette's `HTTPException` handler to change the shape of all HTTP errors. Unhandled exceptions become `500 Internal Server Error`; add a catch-all handler for `Exception` to log and return a safe message.

---

## 15. File Uploads

Needs `python-multipart`.

```python
from fastapi import UploadFile, File, Form

@app.post("/upload")
async def upload(file: UploadFile, note: Annotated[str, Form()] = ""):
    data = await file.read()
    return {"name": file.filename, "size": len(data), "type": file.content_type, "note": note}
```

Verified with `files={"file": ("a.txt", b"hello", "text/plain")}, data={"note": "hi"}`:

```
{'name': 'a.txt', 'size': 5, 'type': 'text/plain', 'note': 'hi'}
```

Details:

- `UploadFile` spools to disk when large (memory efficient) and exposes `filename`, `content_type`, `file` and async `read`, `write`, `seek`, `close`.
- Use `bytes` (`file: bytes = File()`) only for small files; it loads everything into memory.
- Multiple files: `files: list[UploadFile]`.
- Validate the content type and size yourself; do not trust the client filename (generate your own, e.g. a UUID); never write uploads into a directory that is served and executed.
- Store large files in object storage (S3) and consider streaming: read in chunks with `await file.read(1024 * 1024)`.

Serving files back: `FileResponse(path)` or `StreamingResponse(generator)`.

---

## 16. WebSockets

```python
from fastapi import WebSocket, WebSocketDisconnect

@app.websocket("/ws")
async def ws(websocket: WebSocket):
    await websocket.accept()
    msg = await websocket.receive_text()
    await websocket.send_text(f"echo: {msg}")
    await websocket.close()
```

Verified with `TestClient`:

```python
with client.websocket_connect("/ws") as w:
    w.send_text("hey")
    print(w.receive_text())          # echo: hey
```

### A chat-style connection manager (not run in this session)

```python
class ConnectionManager:
    def __init__(self):
        self.active: list[WebSocket] = []

    async def connect(self, ws: WebSocket):
        await ws.accept()
        self.active.append(ws)

    def disconnect(self, ws: WebSocket):
        self.active.remove(ws)

    async def broadcast(self, message: str):
        for ws in self.active:
            await ws.send_text(message)

manager = ConnectionManager()

@app.websocket("/chat/{room}")
async def chat(ws: WebSocket, room: str):
    await manager.connect(ws)
    try:
        while True:
            text = await ws.receive_text()
            await manager.broadcast(f"{room}: {text}")
    except WebSocketDisconnect:
        manager.disconnect(ws)
```

Notes: browsers cannot send custom headers in the WebSocket handshake, so authenticate with a token in the query string or a first message; `receive_json` / `send_json` exist; the in-memory manager only works in one process, so with multiple workers use a pub/sub layer such as Redis.

---

## 17. Lifespan Events and Settings

### Lifespan

Run code once at startup and shutdown (open pools, load models, create tables). This replaces the deprecated `@app.on_event("startup")`.

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    Base.metadata.create_all(engine)            # startup
    app.state.http = httpx.AsyncClient()        # shared resources on app.state
    yield
    await app.state.http.aclose()               # shutdown

app = FastAPI(lifespan=lifespan)
```

Verified: with `with TestClient(app) as c:` the recorded events were `['startup']` inside the block and `['startup', 'shutdown']` after leaving it. Without the `with`, `TestClient` does not run lifespan events.

### Settings with pydantic-settings

```bash
pip install pydantic-settings
```

```python
from functools import lru_cache
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env")
    app_name: str = "demo"
    secret_key: str                       # required: crashes at startup if missing
    database_url: str = "sqlite:///app.db"
    access_token_minutes: int = 30

@lru_cache
def get_settings() -> Settings:
    return Settings()

@app.get("/info")
def info(settings: Annotated[Settings, Depends(get_settings)]):
    return {"app": settings.app_name}
```

Environment variables (case-insensitive) override defaults: `SECRET_KEY=... fastapi run`. Keep `.env` out of git. Because settings come through `Depends`, tests can override them with `dependency_overrides`.

---

## 18. SQLAlchemy Integration

FastAPI does not ship an ORM. SQLAlchemy 2.0 is the common choice (SQLModel is a Pydantic/SQLAlchemy hybrid by the FastAPI author).

### Synchronous setup (verified)

```python
from sqlalchemy import create_engine, select
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, sessionmaker, Session

engine = create_engine("sqlite:///app.db", connect_args={"check_same_thread": False})   # the connect arg is SQLite-only
SessionLocal = sessionmaker(engine, expire_on_commit=False)

class Base(DeclarativeBase):
    pass

class ItemRow(Base):
    __tablename__ = "items"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str]
    price: Mapped[float]

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

DB = Annotated[Session, Depends(get_db)]

@app.get("/items", response_model=list[ItemOut])
def list_items(db: DB, skip: int = 0, limit: int = Query(10, le=50)):
    return db.scalars(select(ItemRow).order_by(ItemRow.id).offset(skip).limit(limit)).all()
```

Verified end to end: `POST /items` created a row, `GET /items` returned `[{'id': 1, 'name': 'pen', 'price': 1.5}]`. (The test used SQLite in memory with `StaticPool` so every connection sees the same database.)

Notes:

- Keep the SQLAlchemy model (`ItemRow`) separate from the Pydantic schemas (`ItemIn`, `ItemOut`). `from_attributes=True` lets `ItemOut` read from ORM objects.
- A session per request via a `yield` dependency; commit explicitly in the endpoint or a service layer; roll back on exceptions.
- Use `def` endpoints with sync sessions (they run in the thread pool).

### Async setup (not run in this session)

```python
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker, AsyncSession

engine = create_async_engine("postgresql+asyncpg://user:pass@localhost/db")
AsyncSessionLocal = async_sessionmaker(engine, expire_on_commit=False)

async def get_session():
    async with AsyncSessionLocal() as session:
        yield session

@app.get("/items")
async def items(session: Annotated[AsyncSession, Depends(get_session)]):
    result = await session.scalars(select(ItemRow))
    return result.all()
```

With async sessions, lazy-loading relationships raises errors; load them eagerly with `selectinload`/`joinedload`.

### Migrations

Use **Alembic** (`pip install alembic`; `alembic init`, set `target_metadata = Base.metadata`, then `alembic revision --autogenerate -m "msg"` and `alembic upgrade head`). Don't rely on `create_all` outside demos.

---

## 19. Authentication with OAuth2 Password Flow and JWT

FastAPI has security utilities that integrate with the docs: the "Authorize" button in Swagger UI works with `OAuth2PasswordBearer`.

```bash
pip install pyjwt python-multipart pwdlib[argon2]     # or passlib[bcrypt]
```

Flow:

```
1. POST /token  (form: username, password)  ->  {"access_token": "<JWT>", "token_type": "bearer"}
2. GET  /me     (header: Authorization: Bearer <JWT>)
```

Verified implementation (the demo hashed with PBKDF2 from the standard library to avoid extra dependencies; use argon2 or bcrypt with a per-user salt in real code):

```python
from datetime import datetime, timedelta, timezone
import jwt
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm

oauth2 = OAuth2PasswordBearer(tokenUrl="token")      # tokenUrl is the login endpoint path

def make_token(sub: str) -> str:
    payload = {"sub": sub, "exp": datetime.now(timezone.utc) + timedelta(minutes=30)}
    return jwt.encode(payload, settings.secret_key, algorithm="HS256")

@app.post("/token")
def token(form: Annotated[OAuth2PasswordRequestForm, Depends()]):
    user = USERS.get(form.username)
    if not user or not verify_password(form.password, user["hash"]):
        raise HTTPException(401, "Incorrect username or password",
                            headers={"WWW-Authenticate": "Bearer"})
    return {"access_token": make_token(user["username"]), "token_type": "bearer"}

def current_user(tok: Annotated[str, Depends(oauth2)]):
    try:
        sub = jwt.decode(tok, settings.secret_key, algorithms=["HS256"])["sub"]
    except jwt.PyJWTError:
        raise HTTPException(401, "Invalid token", headers={"WWW-Authenticate": "Bearer"})
    return USERS[sub]

@app.get("/me")
def me(u: Annotated[dict, Depends(current_user)]):
    return {"username": u["username"]}
```

Verified results:

```
GET /me (no token)                    -> 401 {'detail': 'Not authenticated'}  header WWW-Authenticate: Bearer
POST /token wrong password            -> 401 {'detail': 'Incorrect username or password'}
POST /token correct (form data)       -> {'access_token': 'eyJhbGciOi...', 'token_type': 'bearer'}
GET /me with "Authorization: Bearer"  -> {'username': 'ada'}
```

Important points:

- `OAuth2PasswordRequestForm` reads **form data** (`username`, `password`), not JSON; it requires `python-multipart`.
- A JWT is signed, not encrypted: never put secrets in the payload. `exp` is validated automatically by PyJWT.
- Use a long random `SECRET_KEY` (at least 32 bytes). PyJWT emitted `InsecureKeyLengthWarning` for the 3-byte demo key.
- Always pass `algorithms=[...]` explicitly to `jwt.decode`.
- Hash passwords with a slow salted algorithm (argon2, bcrypt). Never store or log plain passwords.
- Short-lived access tokens plus refresh tokens (stored in an HttpOnly cookie or rotated server-side) are the normal production design.
- Authorization (roles/scopes): write dependencies that build on `current_user`, e.g. `def require_admin(u = Depends(current_user)): if not u.is_admin: raise HTTPException(403)`. FastAPI also supports OAuth2 scopes via `Security(dep, scopes=[...])`.

Other options: `fastapi-users` (ready-made registration, login, OAuth), Authlib, or an external identity provider (Auth0, Keycloak, Clerk).

---

## 20. Pagination Patterns

### Offset/limit (simple, verified above)

```python
@app.get("/items", response_model=list[ItemOut])
def list_items(db: DB, skip: int = 0, limit: int = Query(10, ge=1, le=50)):
    stmt = select(ItemRow).order_by(ItemRow.id).offset(skip).limit(limit)
    return db.scalars(stmt).all()
```

Pros: easy, supports "jump to page N". Cons: slow on deep offsets, rows shift when data changes between requests.

### Page envelope with total count

```python
from sqlalchemy import func

class Page(BaseModel, Generic[T]):         # from typing import Generic, TypeVar; T = TypeVar("T")
    items: list[T]
    total: int
    page: int
    size: int

@app.get("/items", response_model=Page[ItemOut])
def list_items(db: DB, page: int = Query(1, ge=1), size: int = Query(20, ge=1, le=100)):
    total = db.scalar(select(func.count()).select_from(ItemRow))
    rows = db.scalars(select(ItemRow).order_by(ItemRow.id).offset((page - 1) * size).limit(size)).all()
    return Page(items=rows, total=total, page=page, size=size)
```

Pydantic v2 supports generic models directly with `Generic`. (Not run in this session.)

### Cursor (keyset) pagination

Return the last seen id and query "after" it. Stable and fast on large tables.

```python
@app.get("/items")
def list_items(db: DB, after: int = 0, limit: int = Query(20, le=100)):
    rows = db.scalars(select(ItemRow).where(ItemRow.id > after).order_by(ItemRow.id).limit(limit + 1)).all()
    has_more = len(rows) > limit
    rows = rows[:limit]
    return {"items": rows, "next_cursor": rows[-1].id if has_more else None}
```

Always include a deterministic `order_by`; paging without ordering gives inconsistent results. Libraries: `fastapi-pagination` provides ready-made pagination for SQLAlchemy and others.

---

## 21. OpenAPI Customization

FastAPI generates the OpenAPI document from your code. Shape it with metadata:

```python
app = FastAPI(
    title="Shop API",
    summary="Orders and products",
    description="Markdown **supported** here.",
    version="2.1.0",
    contact={"name": "API team", "email": "api@example.com"},
    openapi_tags=[{"name": "items", "description": "Item operations"}],
    docs_url="/docs",            # set to None to disable in production
    redoc_url=None,
    openapi_url="/openapi.json", # None disables docs altogether
)

@app.get("/items/{item_id}", tags=["items"], summary="Get one item",
         description="Returns an item.", response_description="The item",
         responses={404: {"description": "Not found"}}, deprecated=False,
         operation_id="get_item")
def get_item(item_id: int): ...
```

Verified: the generated document's `info` was `{'title': 'Demo', 'version': '1.0'}` and `paths` contained `/`, `/users/{user_id}`, `/items`, `/items/{item_id}` and so on.

Other tools:

- `Field(description=..., examples=[...])` and `json_schema_extra` for model examples.
- `include_in_schema=False` on a route hides it from the docs.
- `generate_unique_id_function` gives clean operation IDs, which makes generated API clients (for example with `openapi-typescript` for a Next.js frontend) nicer.
- Customize the schema itself by overriding `app.openapi` (build `get_openapi(...)`, mutate the dict, cache it in `app.openapi_schema`).
- Hide or protect docs in production by setting `docs_url=None` or putting them behind a dependency.

---

## 22. Testing with TestClient and httpx

`fastapi.testclient.TestClient` (based on httpx) calls your app in-process without a server.

```python
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)

def test_root():
    r = client.get("/")
    assert r.status_code == 200
    assert r.json() == {"app": "demo"}
```

Everything in this note's "verified" outputs was produced this way. Key points:

- Use `with TestClient(app) as client:` to run lifespan startup/shutdown.
- Override dependencies for a test database or fake auth: `app.dependency_overrides[get_db] = override_get_db`.
- Form data: `client.post("/token", data={...})`; JSON: `json={...}`; files: `files={"file": ("a.txt", b"hello", "text/plain")}`; WebSockets: `client.websocket_connect(path)`.

### pytest fixtures

```python
import pytest
from fastapi.testclient import TestClient
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from sqlalchemy.pool import StaticPool

@pytest.fixture
def client():
    engine = create_engine("sqlite://", connect_args={"check_same_thread": False}, poolclass=StaticPool)
    Base.metadata.create_all(engine)
    TestSession = sessionmaker(engine)

    def override():
        db = TestSession()
        try:
            yield db
        finally:
            db.close()

    app.dependency_overrides[get_db] = override
    with TestClient(app) as c:
        yield c
    app.dependency_overrides.clear()
```

### Async tests with httpx

Use this when the test itself must be `async` (for example to await database calls directly). It needs `pytest-asyncio` or `anyio`.

```python
import pytest, httpx

@pytest.mark.anyio
async def test_root():
    transport = httpx.ASGITransport(app=app)
    async with httpx.AsyncClient(transport=transport, base_url="http://test") as ac:
        r = await ac.get("/")
    assert r.status_code == 200
```

(Not run in this session; `ASGITransport` does not run lifespan events.)

---

## 23. Project Structure for Large Apps

```
project/
  app/
    __init__.py
    main.py                 # create FastAPI(), include routers, middleware, lifespan
    core/
      config.py             # Settings
      security.py           # hashing, JWT helpers
      database.py           # engine, SessionLocal, get_db
    models/                 # SQLAlchemy models (user.py, item.py)
    schemas/                # Pydantic models (user.py, item.py)
    crud/ or repositories/  # DB access functions
    services/               # business logic
    api/
      deps.py               # shared dependencies: get_db, current_user, pagination
      v1/
        __init__.py         # api_router = APIRouter(); includes sub-routers
        users.py
        items.py
        auth.py
    tests/
      conftest.py
      test_items.py
  alembic/
  alembic.ini
  pyproject.toml
  Dockerfile
  .env
```

Layering rule: **router (HTTP) -> service (business rules) -> repository (DB)**. Routers only parse input and map errors; services never import FastAPI; repositories never raise HTTP exceptions.

```python
# app/api/v1/__init__.py
from fastapi import APIRouter
from . import auth, items, users

api_router = APIRouter()
api_router.include_router(auth.router, tags=["auth"])
api_router.include_router(users.router, prefix="/users", tags=["users"])
api_router.include_router(items.router, prefix="/items", tags=["items"])
```

```python
# app/main.py
app = FastAPI(lifespan=lifespan)
app.include_router(api_router, prefix="/api/v1")
```

Practical advice: version the URL prefix (`/api/v1`); keep schemas separate from ORM models; put all `Depends` helpers in one `deps.py`; configure logging at startup; add a `/health` endpoint for load balancers.

---

## 24. Deployment with uvicorn and gunicorn

uvicorn is the ASGI server. A single uvicorn process uses one CPU core; scale with several processes.

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4        # simple multi-process
fastapi run app/main.py --workers 4                                  # same via the fastapi CLI
```

Or let gunicorn manage uvicorn workers (process supervision, restarts):

```bash
pip install gunicorn
gunicorn app.main:app -k uvicorn.workers.UvicornWorker -w 4 -b 0.0.0.0:8000
```

(Newer uvicorn releases also ship `uvicorn-worker`; consult the uvicorn docs for the current recommended worker class. None of these server commands were run in this session.)

Typical production layout:

```
Internet -> nginx / cloud load balancer (TLS, buffering) -> uvicorn/gunicorn workers -> FastAPI app -> Postgres / Redis
```

Dockerfile:

```dockerfile
FROM python:3.12-slim
WORKDIR /code
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY ./app ./app
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "80", "--proxy-headers"]
```

Checklist:

- Behind a proxy use `--proxy-headers` (and `--forwarded-allow-ips`) so client IP and scheme are right.
- Use one process per container when an orchestrator (Kubernetes) scales replicas; use `--workers` on a single VM.
- Disable `--reload` and consider `docs_url=None` in production.
- Run migrations (`alembic upgrade head`) as a separate release step, not in every worker's startup.
- Store secrets in the environment or a secret manager; restrict CORS origins.
- In-memory state (caches, WebSocket managers) is per process; use Redis for shared state.

---

## Quick Cheat Sheet

```text
Install     pip install "fastapi[standard]"      run: fastapi dev main.py | uvicorn main:app --reload
Docs        /docs (Swagger)   /redoc   /openapi.json
Params      path: "/u/{id}"   query: plain args   body: Pydantic model   Header() Cookie() Form() File()
Validate    Annotated[int, Path(ge=1)]   Annotated[int, Query(le=100)]   Field(min_length=1, gt=0)
Errors      bad input -> 422 {'detail':[{'type','loc','msg','input'}]}   raise HTTPException(404, "msg")
Response    response_model=ItemOut   status_code=201   -> ItemOut return annotation
Pydantic v2 model_dump()  model_validate()  field_validator  model_validator  from_attributes=True
Depends     Annotated[T, Depends(fn)]   yield for setup/teardown   dependency_overrides[fn]=fake
Router      APIRouter(prefix=, tags=, dependencies=)   app.include_router(r, prefix="/api/v1")
async       async def -> await async libs only;  def -> thread pool, safe for blocking libs
Background  bg: BackgroundTasks; bg.add_task(fn, args)      (real queues: Celery/ARQ)
Lifespan    @asynccontextmanager async def lifespan(app): ...; yield; ...   FastAPI(lifespan=lifespan)
Settings    pydantic_settings.BaseSettings (+ lru_cache + Depends)
CORS        app.add_middleware(CORSMiddleware, allow_origins=[...])
Auth        OAuth2PasswordBearer(tokenUrl="token") + OAuth2PasswordRequestForm + PyJWT
WebSocket   @app.websocket("/ws"): accept / receive_text / send_text
Test        with TestClient(app) as c: c.get(...)   (with => lifespan runs)
Deploy      uvicorn app.main:app --workers 4   or   gunicorn -k uvicorn.workers.UvicornWorker
```

Common mistakes: blocking calls inside `async def`; declaring `/users/{id}` before `/users/me`; returning ORM objects without `from_attributes=True`; exposing password fields by reusing the input model as the output; forgetting `python-multipart` for forms and uploads; using `TestClient` without `with` and expecting lifespan to run; weak or hard-coded JWT secrets; `allow_origins=["*"]` with credentials.

---

## Practice Questions

**1. How does FastAPI decide whether a function parameter is a path, query or body parameter?**

<details><summary>Answer</summary>

If the name appears in the path template it is a path parameter. Otherwise, simple types (int, str, bool, float, lists with `Query()`) are query parameters, and Pydantic models are read from the JSON body. `Header()`, `Cookie()`, `Form()`, `File()` and `Body()` override the inference explicitly.

</details>

**2. What status code does FastAPI return for invalid input and what does the error body look like?**

<details><summary>Answer</summary>

422 Unprocessable Entity with `{"detail": [{"type": ..., "loc": ["body", "price"], "msg": "Input should be greater than 0", "input": -1, ...}]}`. All validation errors are listed together, with their location (`path`, `query`, `body`, `header`).

</details>

**3. Why use separate input and output Pydantic models?**

<details><summary>Answer</summary>

Input models (e.g. `UserCreate` with `password`) describe what clients may send; output models (`UserOut` without `password`) describe what you return. `response_model` filters the response to the output model, preventing leaks of sensitive or internal fields. It also keeps the OpenAPI schema accurate for each direction.

</details>

**4. What happens, and what runs when, in a `yield` dependency like `get_db`?**

<details><summary>Answer</summary>

Code before `yield` runs before the endpoint, the yielded value is injected, and code after `yield` (typically in `finally`) runs after the response is produced, which is where you close the session. Verified order for a connection dependency: `open`, `handler`, `close`.

</details>

**5. When should an endpoint be `async def` and when `def`?**

<details><summary>Answer</summary>

Use `async def` only when everything slow inside it is awaited with async libraries. Use plain `def` for blocking code (sync SQLAlchemy, requests, file work); FastAPI runs it in a thread pool so the event loop is not blocked. Calling blocking code inside `async def` stalls all other requests.

</details>

**6. How do you replace a dependency (DB or current user) in tests?**

<details><summary>Answer</summary>

Assign `app.dependency_overrides[original_dependency] = replacement` before making requests, then call `app.dependency_overrides.clear()` afterwards. The replacement is called instead of the original, and its own parameters are resolved normally.

</details>

**7. Why does `TestClient(app)` sometimes not trigger startup code, and how do you fix it?**

<details><summary>Answer</summary>

Lifespan events only run when the client is used as a context manager. Write `with TestClient(app) as client:` (or a fixture that does so). Outside the `with`, startup and shutdown are skipped.

</details>

**8. Describe the OAuth2 password flow with JWT in FastAPI.**

<details><summary>Answer</summary>

The client posts `username` and `password` as form data to a token endpoint (`OAuth2PasswordRequestForm`). The server verifies the password hash and returns a signed JWT (`sub`, `exp`) as `{"access_token", "token_type": "bearer"}`. The client sends `Authorization: Bearer <token>`; `OAuth2PasswordBearer` extracts it, a dependency decodes and verifies it (with explicit `algorithms`), and returns the user or raises 401 with `WWW-Authenticate: Bearer`.

</details>

**9. What are the weaknesses of BackgroundTasks and what is the alternative?**

<details><summary>Answer</summary>

Tasks run in the same process after the response; they are lost if the process dies, have no retries, scheduling or monitoring, and heavy ones can slow the worker. For durable or long jobs use a task queue such as Celery, ARQ, RQ or Dramatiq with a broker like Redis.

</details>

**10. Compare offset pagination and cursor pagination.**

<details><summary>Answer</summary>

Offset (`skip`/`limit`) is simple and allows jumping to any page, but gets slow with large offsets and can skip or repeat rows if data changes between requests. Cursor (keyset) pagination filters on the last seen key (`WHERE id > :after ORDER BY id LIMIT n`), is fast and stable, but only supports moving forward/backward from a cursor. Both need a deterministic `ORDER BY`.

</details>
