# Python SQL Databases and SQLAlchemy

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Relational Database Concepts](#1-relational-database-concepts)
2. [SQL Refresher](#2-sql-refresher)
3. [The sqlite3 Module](#3-the-sqlite3-module)
4. [PostgreSQL with psycopg 3](#4-postgresql-with-psycopg-3)
5. [SQLAlchemy 2.0: Core vs ORM](#5-sqlalchemy-20-core-vs-orm)
6. [Engine, Connection URLs and Sessions](#6-engine-connection-urls-and-sessions)
7. [Declarative Models with Mapped and mapped_column](#7-declarative-models-with-mapped-and-mapped_column)
8. [Relationships: One-to-Many and Many-to-Many](#8-relationships-one-to-many-and-many-to-many)
9. [Querying with select()](#9-querying-with-select)
10. [Transactions and Unit of Work](#10-transactions-and-unit-of-work)
11. [Lazy vs Eager Loading and the N+1 Problem](#11-lazy-vs-eager-loading-and-the-n1-problem)
12. [Alembic Migrations](#12-alembic-migrations)
13. [Async SQLAlchemy](#13-async-sqlalchemy)
14. [Connection Pooling](#14-connection-pooling)
15. [Indexing and Query Plans](#15-indexing-and-query-plans)
16. [Schema Design Patterns](#16-schema-design-patterns)
17. [The Repository Pattern and Unit of Work](#17-the-repository-pattern-and-unit-of-work)
18. [Testing with Databases](#18-testing-with-databases)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. Relational Database Concepts

A **relational database** stores data in **tables** made of **rows** (records) and **columns** (fields with a type). Tables are linked by **keys**, and you query them with **SQL** (Structured Query Language). Popular systems: **PostgreSQL** (the default choice for new web backends), MySQL/MariaDB, SQLite (a single-file embedded database), SQL Server, Oracle.

Core vocabulary:

| Term | Meaning |
|---|---|
| Primary key (PK) | column(s) uniquely identifying a row (`id`) |
| Foreign key (FK) | column referencing another table's PK, enforcing that the parent row exists |
| Index | extra data structure that makes lookups on a column fast |
| Constraint | rule enforced by the database (`NOT NULL`, `UNIQUE`, `CHECK`, FK) |
| Transaction | a group of statements that succeed or fail together |
| Schema | the structure of tables, columns, constraints and indexes |
| Migration | a versioned change to the schema |

### Relationships

```
one-to-many                      many-to-many
authors 1 ----< books            books >----< tags    (through book_tag)
 (FK books.author_id)             (association table with two FKs)

one-to-one: users 1 ---- 1 profiles (FK with UNIQUE)
```

### ACID

Transactions give four guarantees:

- **Atomicity**: all statements of the transaction apply, or none.
- **Consistency**: constraints hold before and after.
- **Isolation**: concurrent transactions do not see each other's half-finished work (to a configurable degree).
- **Durability**: once committed, data survives a crash.

Example: transferring money is two `UPDATE` statements; if the second fails, the first must roll back.

### Why a database and not files

Concurrent access, integrity constraints, indexes, transactions, queries over millions of rows, backups and replication. A web application's process is stateless; the database is where state lives.

### Normalization in one paragraph

Store each fact once. Put customers in a `customers` table and reference them by id from `orders`, rather than copying the customer name into every order. This avoids update anomalies (changing a name in 500 places). Denormalize deliberately later for performance (a stored `order_total`, a counter column) when measurements justify it.

---

## 2. SQL Refresher

All examples below were run in SQLite with Python's `sqlite3` module (the output is quoted in section 3). The SQL is standard; PostgreSQL differences are noted.

### Defining tables

```sql
CREATE TABLE authors (
  id   INTEGER PRIMARY KEY,
  name TEXT NOT NULL UNIQUE
);

CREATE TABLE books (
  id        INTEGER PRIMARY KEY,
  title     TEXT NOT NULL,
  author_id INTEGER NOT NULL REFERENCES authors(id) ON DELETE CASCADE,
  price     REAL CHECK (price >= 0)
);

CREATE INDEX ix_books_author ON books(author_id);
```

In PostgreSQL the PK is usually `BIGINT GENERATED ALWAYS AS IDENTITY` (or `SERIAL`), strings are `TEXT`/`VARCHAR(n)`, money is `NUMERIC(12,2)`, timestamps are `TIMESTAMPTZ`, and there are `UUID`, `JSONB`, arrays and enums.

### CRUD

```sql
INSERT INTO authors (name) VALUES ('Ada');
SELECT id, name FROM authors WHERE name LIKE 'A%' ORDER BY name LIMIT 10 OFFSET 0;
UPDATE books SET price = price * 1.1 WHERE author_id = 1;
DELETE FROM books WHERE id = 3;
```

Always include a `WHERE` on `UPDATE`/`DELETE`; without it you change every row.

### NULL

`NULL` means unknown. `NULL = NULL` is not true; use `IS NULL` / `IS NOT NULL`. Aggregates ignore NULLs; `COALESCE(x, 0)` supplies a default.

### Joins

```sql
-- INNER JOIN: only matching rows
SELECT a.name, b.title FROM authors a JOIN books b ON b.author_id = a.id;

-- LEFT JOIN: all authors, even without books (b.* is NULL)
SELECT a.name, b.title FROM authors a LEFT JOIN books b ON b.author_id = a.id;
```

| Join | Keeps |
|---|---|
| `INNER JOIN` | rows matching on both sides |
| `LEFT JOIN` | all left rows plus matches |
| `RIGHT JOIN` | all right rows plus matches |
| `FULL JOIN` | everything from both (not in SQLite older versions) |
| `CROSS JOIN` | every combination |

### Aggregation: GROUP BY and HAVING

```sql
SELECT a.name, COUNT(b.id) AS n, COALESCE(SUM(b.price), 0) AS total
FROM authors a
LEFT JOIN books b ON b.author_id = a.id
GROUP BY a.id
HAVING n >= 0
ORDER BY total DESC;
```

`WHERE` filters rows before grouping; `HAVING` filters groups after. Every selected column must be either grouped or inside an aggregate (PostgreSQL enforces this; SQLite is lenient).

### Subqueries, CTEs and window functions

```sql
-- CTE (WITH): a named temporary result
WITH big AS (SELECT * FROM books WHERE price > 20)
SELECT author_id, COUNT(*) FROM big GROUP BY author_id;

-- window function: rank within each author
SELECT title, author_id, price,
       RANK() OVER (PARTITION BY author_id ORDER BY price DESC) AS rnk
FROM books;
```

### Indexes

An index (a B-tree by default) lets the database find rows without scanning the whole table. Index columns used in `WHERE`, `JOIN ON` and `ORDER BY`. Costs: slower writes and extra disk. Types: unique, composite (`(user_id, created_at)`, column order matters: usable for queries on `user_id` or `user_id + created_at`, not `created_at` alone), partial (`WHERE deleted_at IS NULL`), and PostgreSQL-specific GIN (JSONB, full text), GiST, BRIN. Section 17 shows query plans.

### Transactions in SQL

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;      -- or ROLLBACK;
```

Isolation levels (PostgreSQL default is READ COMMITTED) trade consistency for concurrency; `SELECT ... FOR UPDATE` locks rows to prevent lost updates.

---

## 3. The sqlite3 Module

`sqlite3` is in the standard library; it is a perfect way to learn SQL and to prototype, and many small production systems run on it. A database is a file (or `:memory:`).

```python
import sqlite3

con = sqlite3.connect(":memory:")        # or "app.db"
con.row_factory = sqlite3.Row            # rows behave like dicts
con.execute("PRAGMA foreign_keys = ON")  # SQLite does NOT enforce FKs unless you enable this
con.executescript("""
CREATE TABLE authors (id INTEGER PRIMARY KEY, name TEXT NOT NULL UNIQUE);
CREATE TABLE books (
  id INTEGER PRIMARY KEY, title TEXT NOT NULL,
  author_id INTEGER NOT NULL REFERENCES authors(id) ON DELETE CASCADE,
  price REAL CHECK (price >= 0));
CREATE INDEX ix_books_author ON books(author_id);
""")
con.executemany("INSERT INTO authors(name) VALUES (?)", [("Ada",), ("Linus",), ("Grace",)])
con.executemany("INSERT INTO books(title, author_id, price) VALUES (?,?,?)",
                [("Notes", 1, 10.0), ("Engines", 1, 25.5), ("Kernel", 2, 30.0)])

for r in con.execute("""
    SELECT a.name, COUNT(b.id) AS n, COALESCE(SUM(b.price),0) AS total
    FROM authors a LEFT JOIN books b ON b.author_id=a.id
    GROUP BY a.id HAVING n >= 0 ORDER BY total DESC"""):
    print(dict(r))
```

Real output:

```
{'name': 'Ada', 'n': 2, 'total': 35.5}
{'name': 'Linus', 'n': 1, 'total': 30.0}
{'name': 'Grace', 'n': 0, 'total': 0}
```

### Constraints in action

```python
try:
    con.execute("INSERT INTO books(title,author_id,price) VALUES ('x',99,1)")
except sqlite3.IntegrityError as e:
    print("IntegrityError:", e)
# IntegrityError: FOREIGN KEY constraint failed

try:
    con.execute("INSERT INTO books(title,author_id,price) VALUES ('x',1,-1)")
except sqlite3.IntegrityError as e:
    print("IntegrityError:", e)
# IntegrityError: CHECK constraint failed: price >= 0
```

The database, not your Python code, is the last line of defense for data integrity.

### Parameters, never string formatting

```python
name = "x'; DROP TABLE authors;--"
con.execute("SELECT COUNT(*) FROM authors WHERE name = ?", (name,)).fetchone()[0]   # 0, table intact

# NEVER:  con.execute(f"SELECT * FROM authors WHERE name = '{name}'")   # SQL injection
```

Placeholders (`?` or `:name` in sqlite3; `%s` or `%(name)s` in psycopg) send the value separately from the SQL text, so it can never be interpreted as SQL. You cannot parameterize table or column names; whitelist those.

### Transactions

The connection used as a context manager commits on success and rolls back on exception (it does **not** close the connection).

```python
with con:
    con.execute("UPDATE books SET price = price*2 WHERE id=1")
print(con.execute("SELECT price FROM books WHERE id=1").fetchone()[0])   # 20.0

try:
    with con:
        con.execute("UPDATE books SET price = 0 WHERE id=1")
        raise RuntimeError("boom")
except RuntimeError:
    pass
print(con.execute("SELECT price FROM books WHERE id=1").fetchone()[0])   # 20.0 (rolled back)
```

Fetching: `cursor.fetchone()`, `fetchmany(n)`, `fetchall()` or iterate the cursor. `cursor.lastrowid` gives the new id; `cursor.rowcount` the affected rows.

### Gotchas

- Foreign keys are **off by default** in SQLite; run `PRAGMA foreign_keys = ON` on every connection.
- SQLite types are flexible ("type affinity"): a TEXT column can hold an integer unless you use `STRICT` tables (3.37+).
- It allows one writer at a time; use `PRAGMA journal_mode=WAL` for better read/write concurrency. Fine for development, tests and small apps, but production web apps with many writers typically use PostgreSQL.
- Datetimes: the old default adapters are deprecated in Python 3.12; store ISO strings or integers and convert explicitly.
- The module's own transaction handling has quirks; Python 3.12 added the `autocommit` parameter to `connect` for explicit control.

---

## 4. PostgreSQL with psycopg 3

PostgreSQL is the most capable open-source relational database and the usual backend choice. **psycopg 3** (`pip install "psycopg[binary]"`, imported as `psycopg`) is its modern Python driver. (The older psycopg2 is still widespread; its API is similar but psycopg 3 adds async support, better typing and server-side binding.) The examples in this section were not run locally because no PostgreSQL server was available; the API usage follows psycopg's documentation.

### Connecting and querying

```python
import psycopg

with psycopg.connect("postgresql://app:secret@localhost:5432/appdb") as conn:   # commits on exit
    with conn.cursor() as cur:
        cur.execute("INSERT INTO authors (name) VALUES (%s) RETURNING id", ("Ada",))
        author_id = cur.fetchone()[0]
        cur.execute("SELECT id, name FROM authors WHERE name = %s", ("Ada",))
        print(cur.fetchall())
```

- Placeholder style is `%s` (positional) or `%(name)s` (named), for every type; to write a literal percent in SQL use `%%`.
- `with psycopg.connect(...) as conn` commits at the end of the block if no exception happened, rolls back otherwise, and **closes** the connection (different from sqlite3).
- `RETURNING` gives you generated values without a second query.
- Row factories: `conn.cursor(row_factory=psycopg.rows.dict_row)` returns dicts; `class_row(MyDataclass)` returns objects.

### Bulk insert and COPY

```python
cur.executemany("INSERT INTO books (title, author_id) VALUES (%s, %s)", rows)

with cur.copy("COPY books (title, author_id) FROM STDIN") as copy:   # fastest way to load many rows
    for row in rows:
        copy.write_row(row)
```

### Async and pooling

```python
import psycopg
from psycopg_pool import ConnectionPool           # pip install "psycopg[pool]"

pool = ConnectionPool("postgresql://app:secret@localhost/appdb", min_size=2, max_size=10)
with pool.connection() as conn:
    conn.execute("SELECT 1")

async def main():
    async with await psycopg.AsyncConnection.connect(dsn) as aconn:
        async with aconn.cursor() as cur:
            await cur.execute("SELECT now()")
            print(await cur.fetchone())
```

### PostgreSQL features worth knowing

| Feature | Use |
|---|---|
| `JSONB` | semi-structured data with indexing (GIN) and operators (`->>`, `@>`) |
| `ARRAY` | list columns |
| `UUID`, `ENUM` | identifiers, fixed sets |
| `TIMESTAMPTZ` | always store timestamps with timezone (UTC) |
| Full-text search | `tsvector`, GIN index |
| `INSERT ... ON CONFLICT DO UPDATE` | upsert |
| `LISTEN/NOTIFY` | lightweight pub/sub |
| Row-level security | multi-tenant isolation |
| Extensions | `pgcrypto`, `pg_trgm`, `PostGIS`, `pgvector` |

Running PostgreSQL for local development is easiest with Docker: `docker run -e POSTGRES_PASSWORD=pw -p 5432:5432 postgres:16`. Connection strings: `postgresql://user:pass@host:port/dbname`; SQLAlchemy wants the driver in the scheme: `postgresql+psycopg://...`.

---

## 5. SQLAlchemy 2.0: Core vs ORM

**SQLAlchemy** is the standard Python SQL toolkit. It has two layers that you can mix:

| Layer | What it is | Think of it as |
|---|---|---|
| **Core** | SQL expression language, engine, connections, tables as Python objects | a programmatic, injection-safe way to build SQL; you work with rows |
| **ORM** | maps Python classes to tables; objects with identity, relationships, change tracking, a Session | you work with objects; SQLAlchemy writes the SQL |

An ORM (Object-Relational Mapper) reduces boilerplate and keeps you in Python, but it can hide inefficient queries (the N+1 problem, section 11), so you must understand the SQL it generates.

```bash
pip install "sqlalchemy>=2.0"
```

Version note: SQLAlchemy 2.0 (2023) introduced the style used throughout this note: `select()` everywhere, typed declarative models with `Mapped[]`, `Session.execute/scalars`. The legacy `session.query(...)` API still works but is deprecated in style. Most older tutorials use 1.x style, so check the version when copying code. All SQLAlchemy output below came from SQLAlchemy 2.0.59 running on Python 3.9.

### Core in action

```python
from sqlalchemy import create_engine, MetaData, Table, Column, Integer, String, select, insert, update, text

engine = create_engine("sqlite://")                  # in-memory
md = MetaData()
users = Table("users", md,
              Column("id", Integer, primary_key=True),
              Column("name", String(50)))
md.create_all(engine)

with engine.begin() as conn:                         # begin() = transaction, commit at the end
    conn.execute(insert(users), [{"name": "ada"}, {"name": "bob"}])
    print(conn.execute(select(users).where(users.c.name == "ada")).all())
    # [(1, 'ada')]
    r = conn.execute(update(users).where(users.c.id == 2).values(name="bobby"))
    print(r.rowcount)                                # 1
    print(conn.execute(text("select * from users where name = :n"), {"n": "bobby"}).mappings().all())
    # [{'id': 2, 'name': 'bobby'}]
```

Notes: `text()` runs raw SQL with named bound parameters (`:n`), still injection-safe. `engine.begin()` commits automatically on success and rolls back on error; `engine.connect()` requires an explicit `conn.commit()` (SQLAlchemy 2.0 has no autocommit).

Use Core for bulk operations, reporting queries, and migrations; use the ORM for application domain objects. Both share the same engine.

---

## 6. Engine, Connection URLs and Sessions

### The engine

The `Engine` is the factory for connections and holds the connection pool. Create **one per process** (module-level), not per request.

```python
from sqlalchemy import create_engine

engine = create_engine(
    "postgresql+psycopg://app:secret@localhost:5432/appdb",
    echo=False,          # True logs every SQL statement (great for learning/debugging)
    pool_size=5,
    max_overflow=10,
    pool_pre_ping=True,  # test connections before use, survive DB restarts
    pool_recycle=1800,   # recycle connections older than 30 min
)
```

URL format: `dialect+driver://user:password@host:port/database`.

| Database | URL |
|---|---|
| SQLite file | `sqlite:///app.db` (three slashes, relative) / `sqlite:////abs/path.db` |
| SQLite memory | `sqlite://` |
| PostgreSQL psycopg 3 | `postgresql+psycopg://...` |
| PostgreSQL psycopg2 | `postgresql+psycopg2://...` |
| PostgreSQL asyncpg | `postgresql+asyncpg://...` |
| MySQL | `mysql+pymysql://...` |

Build URLs from environment settings (`DATABASE_URL`); URL-encode special characters in passwords or use `sqlalchemy.engine.URL.create(...)`.

### The Session (ORM)

A **Session** is the ORM's unit of work: it tracks the objects you load or add (the **identity map** guarantees one Python object per row), and on `flush`/`commit` emits INSERT/UPDATE/DELETE for changes inside a transaction.

```python
from sqlalchemy.orm import Session

with Session(engine) as session:          # closes at the end
    session.add(Author(name="Ada"))
    session.commit()                      # flush + COMMIT
```

Key methods:

| Method | Does |
|---|---|
| `session.add(obj)` / `add_all([...])` | register new objects |
| `session.flush()` | send pending SQL (so ids get assigned) without committing |
| `session.commit()` | flush and commit; ends the transaction |
| `session.rollback()` | undo the transaction |
| `session.get(Model, pk)` | fetch by primary key (uses identity map first) |
| `session.execute(stmt)` / `session.scalars(stmt)` | run a statement |
| `session.delete(obj)` | schedule deletion |
| `session.refresh(obj)` | reload attributes from the DB |
| `session.close()` | release resources |

`with Session(engine) as session, session.begin():` commits automatically on success.

`sessionmaker` is a configured factory:

```python
from sqlalchemy.orm import sessionmaker
SessionLocal = sessionmaker(engine, expire_on_commit=False)
```

By default `expire_on_commit=True`: after `commit()`, every attribute is marked stale and reloaded on next access (an extra query, and a `DetachedInstanceError` if the session is closed). Web apps often set `expire_on_commit=False` so returned objects stay usable. 

### A session per request

The Session is **not thread-safe** and not shared: create one per request/unit of work. FastAPI pattern:

```python
from collections.abc import Iterator
from fastapi import Depends, FastAPI
from sqlalchemy.orm import Session

def get_db() -> Iterator[Session]:
    with SessionLocal() as db:
        yield db

app = FastAPI()

@app.get("/authors/{author_id}")
def read_author(author_id: int, db: Session = Depends(get_db)):
    return db.get(Author, author_id)
```

Flask uses Flask-SQLAlchemy (or `scoped_session`); Django has its own ORM (the concepts map closely but the API differs).

---

## 7. Declarative Models with Mapped and mapped_column

Models are Python classes whose annotated attributes describe columns.

```python
from __future__ import annotations
from datetime import datetime
from typing import Optional
from sqlalchemy import ForeignKey, String, func
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship

class Base(DeclarativeBase):
    pass

class Author(Base):
    __tablename__ = "authors"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(100), unique=True)
    created_at: Mapped[datetime] = mapped_column(server_default=func.now())
    books: Mapped[list[Book]] = relationship(back_populates="author", cascade="all, delete-orphan")

class Book(Base):
    __tablename__ = "books"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str]                                    # NOT NULL VARCHAR, inferred
    subtitle: Mapped[Optional[str]]                       # nullable (Optional or `str | None` on 3.10+)
    author_id: Mapped[int] = mapped_column(ForeignKey("authors.id"), index=True)
    author: Mapped[Author] = relationship(back_populates="books")
```

How the annotation drives the schema:

| Annotation | Result |
|---|---|
| `Mapped[int]` | `INTEGER NOT NULL` |
| `Mapped[str]` | `VARCHAR NOT NULL` |
| `Mapped[Optional[str]]` or `Mapped[str \| None]` | nullable column |
| `Mapped[datetime]`, `Mapped[bool]`, `Mapped[Decimal]`, `Mapped[uuid.UUID]` | matching SQL types |
| `mapped_column(String(100))` | explicit type/length |
| `mapped_column(primary_key=True)`, `unique=True`, `index=True`, `default=`, `server_default=`, `nullable=` | options |

Common column options: `default=` is applied by SQLAlchemy in Python at insert time; `server_default=` becomes part of the DDL and is applied by the database (`func.now()`); `onupdate=` for "updated_at" (`mapped_column(onupdate=func.now())`).

A typical base mixin:

```python
class TimestampMixin:
    created_at: Mapped[datetime] = mapped_column(server_default=func.now())
    updated_at: Mapped[datetime] = mapped_column(server_default=func.now(), onupdate=func.now())

class Post(TimestampMixin, Base):
    __tablename__ = "posts"
    id: Mapped[int] = mapped_column(primary_key=True)
```

Create tables directly for prototypes and tests:

```python
Base.metadata.create_all(engine)      # creates missing tables only; it never alters existing ones
```

In real projects schema changes go through migrations (section 12). Use a naming convention on `MetaData` so constraint names are stable across databases, which Alembic needs.

### Gotchas (found while running the code)

- With `from __future__ import annotations` and `Mapped[str | None]` on Python 3.9 the class fails at definition with `MappedAnnotationError: Could not resolve all types within mapped annotation: "Mapped[str | None]"`, because `|` on types does not exist before 3.10. On 3.9 write `Optional[str]`; on 3.10+ either works.
- Relationship targets given as annotations such as `Mapped[list[Book]]` refer to classes defined later; the `__future__` import (or string annotations) allows that.
- Do not name a model attribute `metadata` (reserved by the declarative base).

### Other mapping styles

`MappedAsDataclass` makes models dataclasses (`class Base(MappedAsDataclass, DeclarativeBase)`) with generated `__init__`, `__repr__` and `__eq__`; `Annotated` types let you define reusable column types (`intpk = Annotated[int, mapped_column(primary_key=True)]`). Imperative mapping and reflection (`Table(..., autoload_with=engine)`) exist but are rarer.

---

## 8. Relationships: One-to-Many and Many-to-Many

### One-to-many

The model above is the pattern: the "many" side holds the foreign key (`Book.author_id`); `relationship()` on both sides gives object navigation, connected by `back_populates`.

```python
with Session(engine) as s:
    ada = Author(name="Ada", books=[Book(title="Notes"), Book(title="Engines")])
    s.add(ada)                    # books are added automatically (cascade)
    s.commit()
    print([b.title for b in ada.books])
    book = ada.books[0]
    print(book.author is ada)     # True: back_populates keeps both sides in sync in memory
```

**Cascade** controls what happens to children when the parent changes: `"all, delete-orphan"` means saving, deleting and (with `delete-orphan`) removing a child from the list deletes that child row. In my run, deleting an author with 2 books left the other 4 books intact (6 minus 2), confirming that the cascade removed exactly the deleted author's books. `ondelete="CASCADE"` on the foreign key plus `passive_deletes=True` on the relationship delegates this to the database, which is faster for many children.

### Many-to-many

Use an **association table** with two foreign keys that together form the primary key.

```python
from sqlalchemy import Column, ForeignKey, Table

book_tag = Table(
    "book_tag", Base.metadata,
    Column("book_id", ForeignKey("books.id"), primary_key=True),
    Column("tag_id", ForeignKey("tags.id"), primary_key=True),
)

class Tag(Base):
    __tablename__ = "tags"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str]
    books: Mapped[list[Book]] = relationship(secondary=book_tag, back_populates="tags")

# in Book:
#     tags: Mapped[list[Tag]] = relationship(secondary=book_tag, back_populates="books")
```

```python
py = Tag(name="py")
book = Book(title="B00", tags=[py], author=Author(name="A0"))
```

If the link itself has data (a `role`, `added_at`, a quantity in an order line), model it as a full class (the **association object** pattern) with two `ForeignKey` columns plus extra fields, and two one-to-many relationships, instead of a bare `secondary` table.

### One-to-one and self-referential

```python
class Profile(Base):
    __tablename__ = "profiles"
    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id"), unique=True)
    user: Mapped["User"] = relationship(back_populates="profile")

# in User: profile: Mapped[Optional["Profile"]] = relationship(back_populates="user", uselist=False)

class Category(Base):                  # tree: a category has a parent
    __tablename__ = "categories"
    id: Mapped[int] = mapped_column(primary_key=True)
    parent_id: Mapped[Optional[int]] = mapped_column(ForeignKey("categories.id"))
    children: Mapped[list["Category"]] = relationship(back_populates="parent")
    parent: Mapped[Optional["Category"]] = relationship(back_populates="children", remote_side=[id])
```

### Gotchas

- A mismatched `back_populates` or a forgotten one produces SQLAlchemy warnings and out-of-sync collections.
- Adding the same object to two parents in a one-to-many moves it (the FK holds one value).
- Always declare a `ForeignKey` index (`index=True`), since PostgreSQL does not index FK columns automatically.
- Deleting a parent without cascade rules while children exist raises an `IntegrityError` (FK violation) or, with SQLAlchemy defaults, tries to set the child FK to NULL (which fails if NOT NULL).

---

## 9. Querying with select()

SQLAlchemy 2.0 uses one query style for Core and ORM: build a `select()` and execute it.

```python
from sqlalchemy import select, func, and_, or_, desc

with Session(engine) as s:
    # all rows of a model
    authors = s.scalars(select(Author)).all()              # list[Author]

    # filter
    stmt = select(Book).where(Book.title == "B00")
    book = s.scalars(stmt).one()                           # exactly one, else exception
    first = s.scalars(stmt).first()                        # first or None
    one_or_none = s.scalars(stmt).one_or_none()

    # multiple conditions
    stmt = select(Book).where(or_(Book.title.like("B0%"), Book.id > 10), Book.author_id == 1)

    # ordering and limits
    stmt = select(Book).order_by(desc(Book.id)).limit(5).offset(10)

    # selecting columns returns Row tuples
    rows = s.execute(select(Book.id, Book.title)).all()    # [(1, 'B00'), ...]

    # by primary key
    a = s.get(Author, 1)
```

`session.scalars(stmt)` returns ORM objects (first column of each row); `session.execute(stmt)` returns rows (tuples). Result helpers: `.all()`, `.first()`, `.one()`, `.one_or_none()`, `.scalar()`, `.scalar_one()`, `.unique()`, `.mappings()`.

Printing a statement shows the SQL (real output):

```python
print(select(Book).where(Book.title == "x").limit(5))
# SELECT books.id, books.title, books.subtitle, books.author_id
# FROM books
# WHERE books.title = :title_1
#  LIMIT :param_1
```

Values are bound parameters (`:title_1`), so this is safe from injection.

### Joins and aggregation

```python
rows = s.execute(
    select(Author.name, func.count(Book.id))
    .join(Author.books)                  # join along the relationship
    .group_by(Author.id)
).all()
print(rows)                              # [('A0', 2), ('A1', 2), ('A2', 2)]

# explicit join condition
select(Book, Author).join(Author, Book.author_id == Author.id)

# outer join
select(Author.name, func.count(Book.id)).outerjoin(Author.books).group_by(Author.id)
```

Other building blocks: `.having(...)`, `.distinct()`, `func.lower(...)`, `case(...)`, `exists()`, subqueries (`stmt.subquery()`), CTEs (`stmt.cte()`), `aliased(Model)` for self-joins, `Model.col.in_([1, 2])`, `.is_(None)`, `.between(a, b)`, `.ilike("%x%")` (case-insensitive on PostgreSQL), and window functions with `func.rank().over(...)`.

### Writes

```python
from sqlalchemy import update, delete, insert

s.execute(update(Book).where(Book.author_id == 1).values(price=0))       # bulk UPDATE
s.execute(delete(Book).where(Book.id == 3))                              # bulk DELETE
s.execute(insert(Book), [{"title": "a", "author_id": 1}, {"title": "b", "author_id": 1}])  # bulk INSERT
s.commit()
```

Bulk statements skip object-level change tracking and cascades done in Python, and are far faster than loading objects one by one. PostgreSQL upsert: `from sqlalchemy.dialects.postgresql import insert as pg_insert; pg_insert(T).values(...).on_conflict_do_update(index_elements=["email"], set_={...})`.

### Gotchas

- `.one()` raises `NoResultFound` / `MultipleResultsFound`; choose the method that matches your expectation.
- Using Python `and`/`or` instead of `and_()`/`or_()` or `&`/`|` (with parentheses) silently builds wrong SQL.
- `== None` is flagged by linters; use `.is_(None)`.
- Counting: `select(func.count()).select_from(Book)` (SQL `COUNT(*)`), not `len(all())`.

---

## 10. Transactions and Unit of Work

By default the Session runs everything in a transaction that begins on first use and ends at `commit()` or `rollback()`.

```python
with Session(engine) as session:
    try:
        session.add(Order(...))
        session.add(OrderLine(...))
        session.commit()
    except Exception:
        session.rollback()
        raise
```

The context-manager form hides this:

```python
with Session(engine) as session:
    with session.begin():            # commits on success, rolls back on exception
        session.add_all([...])
```

### Flush vs commit

`flush()` sends pending INSERT/UPDATE/DELETE to the database inside the open transaction (so you can read generated ids) but does not commit; nothing is visible to other connections until `commit()`. Queries made through the Session autoflush first.

```python
a = Author(name="Zed")
session.add(a)
session.flush()
print(a.id)          # now populated, still uncommitted
```

### Savepoints (nested transactions)

```python
with session.begin_nested():       # SAVEPOINT
    session.add(maybe_duplicate)   # failure here only rolls back to the savepoint
```

Useful to attempt an insert and recover from a unique violation (`IntegrityError`) without losing the whole transaction.

### Handling concurrency

Two requests updating the same row can overwrite each other ("lost update"). Options:

- **Pessimistic locking**: `select(Account).where(Account.id == 1).with_for_update()` (SQL `SELECT ... FOR UPDATE`) blocks other writers until you commit.
- **Optimistic locking**: a version column.

```python
class Doc(Base):
    __tablename__ = "docs"
    id: Mapped[int] = mapped_column(primary_key=True)
    version_id: Mapped[int] = mapped_column(nullable=False)
    __mapper_args__ = {"version_id_col": version_id}
# a concurrent change makes the UPDATE match 0 rows -> sqlalchemy.orm.exc.StaleDataError
```

- Atomic SQL updates: `update(Account).values(balance=Account.balance - 100)` computes in the database instead of read-modify-write in Python.
- Unique constraints turn races into clean `IntegrityError`s that you catch.

### Rules for web apps

Keep transactions short; do not call slow external APIs inside them; commit once at the end of a request (or in a service/unit-of-work layer) rather than sprinkling `commit()` in repositories; never share a session between threads or concurrent tasks.

---

## 11. Lazy vs Eager Loading and the N+1 Problem

### Lazy loading (the default)

Accessing a relationship attribute triggers a separate SELECT the first time.

```python
authors = session.scalars(select(Author)).all()       # 1 query
for a in authors:
    print(len(a.books))                               # 1 more query PER author
```

That is the **N+1 problem**: 1 query for the list plus N queries for the relation, which is invisible in code but kills performance with real data. I measured it with a `before_cursor_execute` event counting statements for 3 authors with 2 books each:

```python
from sqlalchemy import event
count = 0

@event.listens_for(engine, "before_cursor_execute")
def count_queries(*args):
    global count
    count += 1
```

Real output:

```
lazy       books: 6 statements: 4        (1 + 3 authors)
selectinld books: 6 statements: 2
joined     books: 6 statements: 1
```

### Eager loading strategies

```python
from sqlalchemy.orm import selectinload, joinedload, subqueryload, contains_eager

# selectinload: a second query "WHERE author_id IN (...)": best for collections
stmt = select(Author).options(selectinload(Author.books))

# joinedload: one query with a JOIN: best for many-to-one / one-to-one
stmt = select(Book).options(joinedload(Book.author))

# joinedload on a collection duplicates parent rows, so SQLAlchemy forces you to call .unique()
authors = session.scalars(select(Author).options(joinedload(Author.books))).unique().all()
```

Forgetting `.unique()` with a joined eager load of a collection raised, in my run: `InvalidRequestError: The unique() method must be invoked on this Result, as it contains results that include joined eager loads against collections`.

| Strategy | SQL | Use when |
|---|---|---|
| `lazy="select"` (default) | separate query on access | rarely needed relations |
| `selectinload` | extra `IN` query | collections (usually the best default) |
| `joinedload` | single JOIN | many-to-one, small result sets |
| `subqueryload` | extra subquery | older alternative |
| `raiseload` | raises an error on lazy access | enforce that you always load explicitly |
| `lazy="dynamic"`/`WriteOnlyMapped` | returns a query/collection you page through | huge collections |

Set defaults on the relationship (`relationship(lazy="selectin")`) or per query with `.options(...)`. A strong safety net: `relationship(lazy="raise")` or `select(...).options(raiseload("*"))` so any accidental lazy load fails in tests.

### Spotting N+1

- Turn on `create_engine(..., echo=True)` and watch for repeated near-identical statements.
- Count queries in tests (event listener above, or `pytest` fixtures/`nplusone`).
- In FastAPI, a response model that touches `author.books` after the session closed raises `DetachedInstanceError`; eager load or return plain data.

Related: `defer()`/`load_only()` skip heavy columns (large text, blobs); pagination of a joined-eager collection with LIMIT is tricky, so prefer `selectinload` for that.

---

## 12. Alembic Migrations

`create_all` never alters existing tables. **Alembic** (by the SQLAlchemy author) versions your schema as a chain of migration scripts you apply in order and can revert, and it can compare your models to the database and write the migration for you (autogenerate).

```bash
pip install alembic
alembic init migrations          # creates alembic.ini and migrations/ (env.py, versions/)
```

Configure two things (I did exactly this against SQLite):

1. `alembic.ini`: `sqlalchemy.url = sqlite:///app.db` (in real projects, set the URL in `env.py` from an environment variable instead of committing credentials).
2. `migrations/env.py`: point `target_metadata` at your models so autogenerate can compare:

```python
from myapp.models import Base      # import ALL models (importing the module registers them)
target_metadata = Base.metadata
```

### Autogenerate, upgrade, downgrade

```bash
alembic revision --autogenerate -m "initial"     # compare models with DB, write a script
alembic upgrade head                              # apply all pending migrations
alembic current                                   # which revision the DB is at
alembic history
alembic downgrade -1                              # undo the last migration
alembic downgrade base                            # undo everything
alembic upgrade +1
alembic upgrade head --sql                        # print SQL instead of running (offline mode)
```

Real output from my run:

```
INFO  [alembic.autogenerate.compare] Detected added table 'books'
INFO  [alembic.autogenerate.compare] Detected added index 'ix_books_author_id' on '('author_id',)'
INFO  [alembic.autogenerate.compare] Detected added table 'book_tag'
Generating .../migrations/versions/5871ed39dec8_initial.py ...  done
INFO  [alembic.runtime.migration] Running upgrade  -> 5871ed39dec8, initial
5871ed39dec8 (head)
INFO  [alembic.runtime.migration] Running downgrade 5871ed39dec8 -> , initial
```

The generated script (excerpt):

```python
revision = "5871ed39dec8"
down_revision = None

def upgrade() -> None:
    op.create_table(
        "authors",
        sa.Column("id", sa.Integer(), nullable=False),
        sa.Column("name", sa.String(length=100), nullable=False),
        sa.PrimaryKeyConstraint("id"),
        sa.UniqueConstraint("name"),
    )
    op.create_table("books", ...)
    op.create_index(op.f("ix_books_author_id"), "books", ["author_id"], unique=False)

def downgrade() -> None:
    op.drop_table("book_tag")
    op.drop_index(op.f("ix_books_author_id"), table_name="books")
    op.drop_table("books")
    op.drop_table("authors")
```

Each script has a `revision` id and a `down_revision` pointing at its parent, forming a chain; `alembic_version` table in the database stores the current revision.

### Rules and gotchas

- **Always review autogenerated scripts.** Autogenerate misses or misreads: table or column renames (it sees drop plus add and would destroy data), changes of some types and server defaults, constraint names, and anything in a different schema. Edit by hand (`op.alter_column`, `op.rename_table`).
- Autogenerate needs every model imported before `target_metadata` is used; otherwise it thinks tables should be dropped.
- Data migrations (backfilling) use `op.execute(...)` or lightweight table constructs, not your app's models (which change over time).
- Adding a NOT NULL column to a populated table needs a default or a three-step migration (add nullable, backfill, set NOT NULL).
- On PostgreSQL, DDL is transactional (a failed migration rolls back); in SQLite, many `ALTER TABLE` operations are unsupported, so Alembic uses "batch mode" (`op.batch_alter_table`), which copies the table.
- Zero-downtime deployments: use expand/contract (add new column and write both, deploy, then drop the old); create indexes with `CREATE INDEX CONCURRENTLY` on large PostgreSQL tables (`postgresql_concurrently=True`, outside a transaction).
- Run `alembic upgrade head` as a deployment step (before starting new app code), and run it once, not in every replica at start-up.
- Never edit an applied migration that others have run; add a new one. Merge diverging branches of history with `alembic merge heads`.
- Test migrations in CI: upgrade to head on an empty database, and compare with `alembic check` (detects pending model changes).
- Django has its own migration system (`makemigrations`, `migrate`) with the same ideas.

---

## 13. Async SQLAlchemy

For async frameworks (FastAPI with `async def`), use the async engine and session with an async driver (`asyncpg` or `psycopg` for PostgreSQL, `aiosqlite` for SQLite).

```python
import asyncio
from sqlalchemy import select
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker, AsyncSession

class Base(DeclarativeBase): pass

class U(Base):
    __tablename__ = "u"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str]

async def main():
    engine = create_async_engine("sqlite+aiosqlite://")        # postgresql+asyncpg://user:pw@host/db in production
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)          # run sync DDL helper

    Session = async_sessionmaker(engine, expire_on_commit=False)
    async with Session() as s:
        s.add(U(name="ada"))
        await s.commit()
        users = (await s.scalars(select(U))).all()
        print(users[0].name)                                    # ada  (verified)
    await engine.dispose()

asyncio.run(main())
```

Differences from sync:

- `await` every operation that touches the database: `await session.execute(...)`, `await session.commit()`, `await session.get(...)`, `await session.refresh(obj)`.
- **Lazy loading does not work implicitly** (it would need to do I/O in a sync attribute access). Accessing an unloaded relationship raises `MissingGreenlet`. Use eager loading (`selectinload`) in the query, `await session.refresh(obj, ["books"])`, or `AsyncAttrs` (`await obj.awaitable_attrs.books`).
- Set `expire_on_commit=False` so objects remain readable after commit.
- `run_sync` lets you call sync-only APIs (`create_all`, inspector) inside async code.
- Do not share an `AsyncSession` between concurrent tasks (`asyncio.gather` over the same session breaks); one session per task.
- The engine (with its pool) is created once at startup (FastAPI lifespan) and `dispose()`d at shutdown.

FastAPI dependency:

```python
async def get_session():
    async with Session() as session:
        yield session

@app.get("/users/{uid}")
async def get_user(uid: int, session: AsyncSession = Depends(get_session)):
    return await session.get(U, uid)
```

Async is worthwhile when the app is I/O bound with many concurrent requests; for a typical CRUD API a sync engine with a thread pool performs similarly and is simpler. Do not mix sync drivers (`psycopg2`, `sqlite3`) with `async def` handlers; they block the event loop.

---

## 14. Connection Pooling

Opening a database connection is expensive (TCP, TLS, authentication, server process start). A **connection pool** keeps open connections and lends them out.

```
request -> engine.connect() -> pool: reuse idle connection (or open a new one up to the limit)
        -> use -> connection.close() returns it to the pool (not truly closed)
```

SQLAlchemy engines have a pool by default. I checked: `create_engine("sqlite:///x.db")` uses `QueuePool`, and an in-memory `sqlite://` engine uses `SingletonThreadPool` (one connection per thread, so every query in a thread sees the same in-memory database).

| Setting | Meaning |
|---|---|
| `pool_size` | connections kept open (default 5) |
| `max_overflow` | extra temporary connections beyond `pool_size` (default 10) |
| `pool_timeout` | seconds to wait for a free connection before error (default 30) |
| `pool_recycle` | close connections older than N seconds (avoids server-side idle timeouts) |
| `pool_pre_ping` | `SELECT 1`-style check before handing out a connection |
| `NullPool` | no pooling (open and close each time); used with external poolers or serverless |

### Sizing

Total connections = (pool_size + max_overflow) x number of processes. With 4 Gunicorn workers x (5 + 10) that is 60 potential connections. PostgreSQL has a `max_connections` (default 100), and each connection costs server memory, so a large fleet needs an external pooler such as **PgBouncer** (transaction pooling) and then SQLAlchemy's `NullPool` or a small pool. More connections do not mean more throughput; a few dozen is usually the sweet spot.

### Common pool problems

- `QueuePool limit of size 5 overflow 10 reached, connection timed out`: connections leaked (sessions not closed, long transactions, slow external calls held inside a transaction) or the pool is too small. Fix leaks first by always using `with Session(...)` / dependency-with-yield.
- `server closed the connection unexpectedly` after idle periods: use `pool_pre_ping=True` and a sensible `pool_recycle`.
- Forking: do not create an engine before `fork()` and share it across processes (Gunicorn `--preload`); each worker must have its own connections (SQLAlchemy docs: call `engine.dispose()` in the child or create it per worker).
- Async: `create_async_engine` uses `AsyncAdaptedQueuePool`; same parameters apply.

---

## 15. Indexing and Query Plans

An index turns a full table scan (read every row) into a tree lookup. `EXPLAIN` shows what the database will do.

I ran SQLite's `EXPLAIN QUERY PLAN` on the books table above, which has an index on `author_id` but not on `title`:

```python
for r in con.execute("EXPLAIN QUERY PLAN SELECT * FROM books WHERE author_id = 1"):
    print(tuple(r))
# (3, 0, 61, 'SEARCH books USING INDEX ix_books_author (author_id=?)')

for r in con.execute("EXPLAIN QUERY PLAN SELECT * FROM books WHERE title = 'Notes'"):
    print(tuple(r))
# (2, 0, 216, 'SCAN books')
```

`SEARCH ... USING INDEX` is an index lookup; `SCAN` reads the whole table.

PostgreSQL: `EXPLAIN` shows the plan, `EXPLAIN (ANALYZE, BUFFERS)` actually runs the query and reports real timings.

```sql
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 42 ORDER BY created_at DESC LIMIT 20;
-- Seq Scan on orders   -> reads the whole table: add an index
-- Index Scan using ix_orders_user_created on orders   -> good
```

Reading plans: `Seq Scan` (full scan), `Index Scan` / `Index Only Scan` / `Bitmap Heap Scan` (index use), `Nested Loop` / `Hash Join` / `Merge Join` (join algorithms), and the estimated vs actual row counts (large mismatches mean stale statistics: run `ANALYZE`).

### Defining indexes in SQLAlchemy

```python
from sqlalchemy import Index

class Order(Base):
    __tablename__ = "orders"
    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id"))
    status: Mapped[str]
    created_at: Mapped[datetime]

    __table_args__ = (
        Index("ix_orders_user_created", "user_id", "created_at"),                 # composite
        Index("ix_orders_open", "user_id", postgresql_where=(status == "open")),  # partial (PostgreSQL)
    )
```

### Practical rules

- Index foreign keys and the columns you filter, join and sort by.
- A composite index on `(a, b)` serves queries filtering on `a` or on `a` and `b`, in that column order (leftmost prefix rule).
- Wrapping an indexed column in a function (`WHERE lower(email) = ...`) defeats the index; use a functional index (`Index("ix", func.lower(User.email))`) or store normalized data.
- `LIKE '%term'` (leading wildcard) cannot use a normal B-tree; use trigram or full-text indexes.
- Do not over-index: each index slows INSERT/UPDATE/DELETE and uses space. Remove unused ones (PostgreSQL `pg_stat_user_indexes`).
- Offset pagination on big tables is slow; use keyset pagination on an indexed column (see the HTTP note).
- Measure with real data volumes; tiny tables use sequential scans even when an index exists, because that is cheaper.
- Use `echo=True` or a slow-query log (`log_min_duration_statement`) and `pg_stat_statements` to find the expensive queries first.

---

## 16. Schema Design Patterns

### Practical design rules

- Use surrogate primary keys (`id`) plus natural unique constraints where needed (`UNIQUE(email)`).
- IDs: auto-increment integers are compact and ordered; UUIDs (`uuid.uuid4()`, or time-ordered UUIDv7) avoid exposing counts and enable client-generated ids; never expose guessable sequential ids for sensitive resources without an authorization check.
- Store timestamps in UTC as `TIMESTAMPTZ`; keep `created_at` and `updated_at`.
- Store money as integers (cents) or `NUMERIC`, never floats.
- Express rules as constraints (`NOT NULL`, `UNIQUE`, `CHECK`, FK) so the database enforces them regardless of which service writes.
- Use enums via `CHECK`/PostgreSQL `ENUM` or a lookup table; plain strings invite typos.
- Prefer `ON DELETE` rules you chose deliberately (`CASCADE`, `RESTRICT`, `SET NULL`).
- Use `JSONB` for truly flexible attributes, not as a way to avoid designing tables.
- Name constraints consistently with a `MetaData(naming_convention=...)` so migrations are portable:

```python
from sqlalchemy import MetaData

naming = {
    "ix": "ix_%(column_0_label)s",
    "uq": "uq_%(table_name)s_%(column_0_name)s",
    "ck": "ck_%(table_name)s_%(constraint_name)s",
    "fk": "fk_%(table_name)s_%(column_0_name)s_%(referred_table_name)s",
    "pk": "pk_%(table_name)s",
}

class Base(DeclarativeBase):
    metadata = MetaData(naming_convention=naming)
```

### Soft delete

Instead of `DELETE`, mark the row as deleted so you can restore it or keep an audit trail.

```python
class Post(Base):
    __tablename__ = "posts"
    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str]
    deleted_at: Mapped[Optional[datetime]]

def active_posts(session):
    return session.scalars(select(Post).where(Post.deleted_at.is_(None))).all()
```

Verified: after soft-deleting post 1 out of 2, listing active posts returned only `['b']`.

Caveats: every query must remember the filter (easy to forget; centralize it in a repository, a database view, or an ORM event such as `with_loader_criteria`), unique constraints must account for deleted rows (a partial unique index `WHERE deleted_at IS NULL`), tables grow forever (archive job), and privacy laws (GDPR erasure) may require real deletion.

### Multi-tenancy (overview)

A SaaS app serves many customers (tenants) from one codebase. Three approaches:

| Approach | Isolation | Cost |
|---|---|---|
| **Shared tables with `tenant_id`** | logical (every query must filter `tenant_id`) | lowest, simplest to operate |
| **Schema per tenant** (PostgreSQL schemas) | stronger | migrations run per schema |
| **Database per tenant** | strongest | highest operational overhead |

With a shared schema, add `tenant_id` to every tenant-owned table, include it in indexes and unique constraints, derive it from the authenticated user (never from request input), and enforce it centrally: a repository base class, SQLAlchemy `with_loader_criteria`, or PostgreSQL **row-level security** policies as a safety net.

### Auditing and history

Add `created_by`, `updated_by`, or a separate append-only `*_history`/events table written in the same transaction; PostgreSQL triggers or libraries like `sqlalchemy-continuum` can version rows.

---

## 17. The Repository Pattern and Unit of Work

A **repository** hides persistence details behind a collection-like interface (`add`, `get`, `list`). Your business logic depends on the interface, not on SQLAlchemy, which makes it testable with a fake and keeps queries in one place.

```python
from typing import Protocol
from sqlalchemy import select
from sqlalchemy.orm import Session

class PostRepository(Protocol):
    def add(self, post: Post) -> Post: ...
    def get(self, post_id: int) -> Post | None: ...
    def list_active(self) -> list[Post]: ...

class SqlAlchemyPostRepository:
    def __init__(self, session: Session):
        self.session = session

    def add(self, post: Post) -> Post:
        self.session.add(post)
        self.session.flush()                # assign id, no commit
        return post

    def get(self, post_id: int) -> Post | None:
        return self.session.get(Post, post_id)

    def list_active(self) -> list[Post]:
        return self.session.scalars(
            select(Post).where(Post.deleted_at.is_(None)).order_by(Post.id)
        ).all()

    def soft_delete(self, post_id: int) -> None:
        post = self.get(post_id)
        if post:
            post.deleted_at = datetime.now(timezone.utc)

class InMemoryPostRepository:               # a fake for unit tests
    def __init__(self):
        self.items: dict[int, Post] = {}
    def add(self, post): ...
```

I ran the SQLAlchemy version above (with `add`, `list` and `soft_delete`) on SQLite and it behaved as described.

### Unit of Work

A **unit of work** groups repositories sharing one session/transaction and decides when to commit:

```python
class UnitOfWork:
    def __init__(self, session_factory):
        self._factory = session_factory

    def __enter__(self):
        self.session = self._factory()
        self.posts = SqlAlchemyPostRepository(self.session)
        return self

    def __exit__(self, exc_type, exc, tb):
        if exc_type:
            self.session.rollback()
        self.session.close()

    def commit(self):
        self.session.commit()

def publish_post(uow_factory, title: str):
    with uow_factory() as uow:
        post = uow.posts.add(Post(title=title))
        uow.commit()
        return post.id
```

When is it worth it? The Session already implements both patterns (identity map, unit of work), so a repository layer on top of SQLAlchemy can be redundant boilerplate in a small CRUD app. It pays off when business logic is complex, you want to swap storage, or you want fast tests without a database. Do not return `Query`/`select` objects out of the repository and do not let ORM models leak into API responses (use schemas).

---

## 18. Testing with Databases

Principles (see the testing note for fixtures in detail):

- Use the **same database engine as production** for integration tests (PostgreSQL in Docker or a CI service container). SQLite differs in types, JSON handling, locking, `ALTER TABLE`, and case sensitivity, so passing there does not prove correctness on PostgreSQL.
- Create the schema once per test session, with `Base.metadata.create_all` or, better, by running Alembic migrations (which also tests the migrations).
- Isolate tests with an outer transaction rolled back after each test:

```python
import pytest
from sqlalchemy.orm import Session

@pytest.fixture
def db(engine):
    conn = engine.connect()
    tx = conn.begin()
    session = Session(bind=conn)           # session.commit() does not commit the outer tx
    yield session
    session.close()
    tx.rollback()
    conn.close()
```

I verified this pattern with SQLite: one test inserted and committed a row; the next test saw an empty table. Note: with the `sqlite3` driver, explicitly passing `join_transaction_mode="create_savepoint"` led to leaked rows in my run; the default mode worked. PostgreSQL drivers support the savepoint mode correctly.

- Factories (factory_boy, polyfactory) build valid rows; avoid sharing fixtures data between tests.
- Count queries in tests for hot endpoints to catch N+1 regressions.
- Test constraints directly: insert a duplicate and expect `IntegrityError` (`sqlalchemy.exc.IntegrityError`).
- Never point tests at a development or production database; read a dedicated `TEST_DATABASE_URL` and refuse to run if the database name does not end in `_test`.
- For async code use an async session fixture with `pytest-asyncio` and the same rollback technique.
- Parallel test runs (`pytest-xdist`) need a database per worker (`app_test_gw0`, `app_test_gw1`).
- `testcontainers` can start a throwaway PostgreSQL container from the test suite.

### Common errors to recognize

| Error | Meaning |
|---|---|
| `IntegrityError` | violated NOT NULL, UNIQUE, FK or CHECK |
| `OperationalError` | cannot connect, locked database, SQL syntax or missing table |
| `DetachedInstanceError` | accessed an unloaded attribute after the session closed |
| `MissingGreenlet` | lazy load attempted in async code |
| `StaleDataError` | optimistic lock failed or row was deleted concurrently |
| `PendingRollbackError` | the session hit an error and needs `rollback()` before reuse |
| `InvalidRequestError: ... unique()` | joined eager load of a collection needs `.unique()` |

---

## Quick Cheat Sheet

```sql
SELECT a.name, COUNT(b.id) FROM authors a LEFT JOIN books b ON b.author_id = a.id
GROUP BY a.id HAVING COUNT(b.id) > 0 ORDER BY 2 DESC LIMIT 10 OFFSET 0;
CREATE INDEX ix_books_author ON books(author_id);
EXPLAIN ANALYZE SELECT ...;           -- PostgreSQL;  EXPLAIN QUERY PLAN SELECT ... in SQLite
BEGIN; ... COMMIT; | ROLLBACK;
```

```python
# sqlite3 / psycopg
con.execute("SELECT * FROM t WHERE id = ?", (1,))        # sqlite3: ?    psycopg: %s
con.execute("PRAGMA foreign_keys = ON")                  # SQLite: enable FK enforcement
with con: ...                                            # sqlite3: commit/rollback, not close
with psycopg.connect(dsn) as conn: ...                   # psycopg: commit/rollback AND close

# SQLAlchemy 2.0
engine = create_engine(url, pool_pre_ping=True)          # one per process
class Base(DeclarativeBase): pass
class T(Base):
    __tablename__ = "t"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(50), unique=True)
    note: Mapped[Optional[str]]
    parent_id: Mapped[int] = mapped_column(ForeignKey("p.id"), index=True)
    parent: Mapped["P"] = relationship(back_populates="children")

with Session(engine) as s, s.begin():                    # commit on success
    s.add(obj); s.flush(); s.get(T, 1)
    s.scalars(select(T).where(T.name == "x")).all()      # .one() .first() .one_or_none()
    s.execute(select(A.name, func.count(B.id)).join(A.bs).group_by(A.id)).all()
    s.scalars(select(A).options(selectinload(A.bs))).all()           # avoid N+1
    s.scalars(select(A).options(joinedload(A.bs))).unique().all()    # unique() for collections

alembic init migrations | alembic revision --autogenerate -m "msg"
alembic upgrade head | alembic downgrade -1 | alembic current | alembic check
create_async_engine("postgresql+asyncpg://..."); async_sessionmaker(engine, expire_on_commit=False)
```

| Topic | Remember |
|---|---|
| Injection | always bind parameters; never format values into SQL |
| N+1 | lazy loading in loops; fix with `selectinload` / `joinedload` |
| Session | one per request, not thread-safe, `expire_on_commit=False` for web |
| Migrations | review autogenerate; renames look like drop plus add |
| Pool | total connections = (pool_size + max_overflow) x processes |
| Indexes | FK columns, filter/sort columns, leftmost prefix rule |
| Soft delete | `deleted_at IS NULL` filter everywhere; partial unique indexes |
| Async | no implicit lazy loading; one session per task |
| Tests | real engine, rollback per test, count queries |

---

## Practice Questions

**1. What is the difference between `WHERE` and `HAVING`?**

<details><summary>Answer</summary>

`WHERE` filters individual rows before grouping and cannot use aggregates; `HAVING` filters groups after `GROUP BY` and can use aggregates such as `COUNT(*) > 5`.
</details>

**2. Why must you use placeholders instead of f-strings in SQL, and what can you not parameterize?**

<details><summary>Answer</summary>

Placeholders send values separately from the SQL text so they can never be parsed as SQL, preventing injection (a name like `x'; DROP TABLE authors;--` is treated as plain data). Table and column names cannot be parameters; validate them against a whitelist.
</details>

**3. Why can SQLite accept an insert referencing a non-existent foreign key, and how do you stop it?**

<details><summary>Answer</summary>

SQLite does not enforce foreign keys by default. Run `PRAGMA foreign_keys = ON` on every connection; after that the insert fails with `IntegrityError: FOREIGN KEY constraint failed`.
</details>

**4. Write a SQLAlchemy 2.0 model for `Book` with a nullable `subtitle` and a foreign key to `authors.id` with an index.**

<details><summary>Answer</summary>

```python
class Book(Base):
    __tablename__ = "books"
    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str]
    subtitle: Mapped[Optional[str]]                     # str | None on Python 3.10+
    author_id: Mapped[int] = mapped_column(ForeignKey("authors.id"), index=True)
    author: Mapped["Author"] = relationship(back_populates="books")
```
</details>

**5. What is the N+1 problem and how do you fix it?**

<details><summary>Answer</summary>

Loading a list (1 query) and then lazily loading a relationship for each item (N more queries). Fix by eager loading: `selectinload(Author.books)` (two queries total, ideal for collections) or `joinedload` (one query with a join; call `.unique()` for collections). In the local test, 3 authors took 4 statements lazily, 2 with `selectinload` and 1 with `joinedload`.
</details>

**6. What do `flush()` and `commit()` each do?**

<details><summary>Answer</summary>

`flush()` sends pending changes as SQL inside the current transaction (so generated ids are available) but does not make them permanent or visible to others. `commit()` flushes and then commits the transaction, ending it.
</details>

**7. What does `alembic revision --autogenerate` do and what must you check afterwards?**

<details><summary>Answer</summary>

It compares `target_metadata` (your models) with the live database and writes a migration script with `upgrade()` and `downgrade()` operations. You must review it: renames appear as drop plus add (data loss), some type/default changes are not detected, NOT NULL additions need defaults or backfills, and models must all be imported or tables will be proposed for dropping.
</details>

**8. Why does lazy loading fail in async SQLAlchemy, and what are the remedies?**

<details><summary>Answer</summary>

Lazy loading needs to perform I/O during a plain attribute access, which cannot `await`, so SQLAlchemy raises `MissingGreenlet`. Use eager loading in the query (`selectinload`), `await session.refresh(obj, [...])`, or `AsyncAttrs` and `await obj.awaitable_attrs.rel`.
</details>

**9. Four Gunicorn workers each use `pool_size=5, max_overflow=10`. How many database connections can the app open, and what is a remedy if PostgreSQL's limit is too low?**

<details><summary>Answer</summary>

Up to 4 x (5 + 10) = 60 connections. Reduce pool sizes, and/or put an external pooler such as PgBouncer in front of PostgreSQL (with `NullPool` or small pools in the app), rather than raising `max_connections` indefinitely.
</details>

**10. Give two caveats of soft delete and how to mitigate them.**

<details><summary>Answer</summary>

Queries must always exclude deleted rows, which is easy to forget; centralize the filter in a repository, a view or `with_loader_criteria`. Unique constraints collide with deleted rows (re-creating a user with the same email); use a partial unique index `WHERE deleted_at IS NULL`. Also plan archiving, and real deletion where privacy law requires it.
</details>
