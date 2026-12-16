# Python Notes: From Beginner to Full Stack

A structured set of study notes that takes you from the first line of Python to building, securing, testing, deploying and operating full stack web applications with a Python backend (databases, APIs, authentication, background jobs, frontend integration, Docker and CI/CD).

Each note covers one concept end to end, in natural order from the basic idea to the details that matter in production, with runnable examples, tables, common mistakes, a cheat sheet and ten practice questions with answers. The target version is modern Python (3.12/3.13); where a note's examples were run locally on an older interpreter, it says which examples are verified and which are not.

---

## Suggested Learning Path

1. **Core Python** (notes 00 to 10): setup, syntax, strings, control flow, data structures, functions, modules, files, errors and logging, object-oriented programming, iterators and generators.
2. **Tooling and quality** (notes 11, 14, 15): type hints and Pydantic, testing with pytest, packaging, virtual environments, linting and formatting. Learn these early; they make everything after easier.
3. **Concurrency and the standard library** (notes 12, 13): threads, processes and asyncio, plus the stdlib power tools.
4. **Web** (notes 16, 19, 20, 21, 22): HTTP and REST fundamentals, then Flask, FastAPI, Django and Django REST Framework. Pick one framework first (FastAPI or Django), then compare with the others.
5. **Data** (notes 17, 18): SQL and SQLAlchemy, then NoSQL, Redis and caching.
6. **Security and integration** (notes 23, 24, 25): authentication and web security, background jobs and realtime features, connecting the backend to a frontend.
7. **Performance and deployment** (notes 26, 27): profiling and scaling, then Docker, deployment and CI/CD.
8. **Depth and automation** (notes 28, 29): advanced internals and metaprogramming, data scripting and automation.
9. **Capstone** (note 30): build a complete full stack project that applies everything above.

---

## Notes

| # | Note | What it covers |
|---|---|---|
| 00 | [Introduction and Setup](00-python-introduction-and-setup.md) | What Python is, installing it, the REPL, running scripts, virtual environments, first program |
| 01 | [Syntax, Variables and Data Types](01-python-syntax-variables-and-data-types.md) | Syntax rules, variables, numbers, booleans, None, type conversion, operators |
| 02 | [Strings and Text Processing](02-python-strings-and-text-processing.md) | String methods, formatting, f-strings, Unicode, regular expressions |
| 03 | [Control Flow and Loops](03-python-control-flow-and-loops.md) | if/elif/else, match, for and while loops, break/continue, comprehensions |
| 04 | [Data Structures](04-python-data-structures.md) | Lists, tuples, dicts, sets, collections module, choosing the right structure |
| 05 | [Functions](05-python-functions.md) | Parameters, arguments, scope, closures, decorators, lambdas, higher-order functions |
| 06 | [Modules, Packages and the Standard Library](06-python-modules-packages-and-stdlib.md) | Imports, packages, module search path, tour of the standard library |
| 07 | [Files, I/O and Serialization](07-python-files-io-and-serialization.md) | Reading and writing files, pathlib, JSON, CSV, pickle, binary data |
| 08 | [Errors, Exceptions and Logging](08-python-errors-exceptions-and-logging.md) | try/except, custom exceptions, tracebacks, the logging module |
| 09 | [Object-Oriented Programming](09-python-object-oriented-programming.md) | Classes, inheritance, dunder methods, dataclasses, properties, design patterns |
| 10 | [Iterators, Generators and Context Managers](10-python-iterators-generators-and-context-managers.md) | The iterator protocol, generators, yield, `with` statements |
| 11 | [Type Hints and Pydantic](11-python-type-hints-and-pydantic.md) | Static typing, mypy, generics, Pydantic models and validation |
| 12 | [Concurrency: Threads, Processes and asyncio](12-python-concurrency-threads-processes-and-asyncio.md) | The GIL, threading, multiprocessing, async/await, choosing a model |
| 13 | [Standard Library Power Tools](13-python-standard-library-power-tools.md) | itertools, functools, collections, datetime, argparse, and other stdlib workhorses |
| 14 | [Testing with pytest](14-python-testing-with-pytest.md) | Fixtures, parametrization, mocking, coverage, testing web apps and databases |
| 15 | [Packaging, Tooling and Code Quality](15-python-packaging-tooling-and-code-quality.md) | pyproject.toml, uv/pip/poetry, building packages, ruff, mypy, pre-commit |
| 16 | [HTTP, REST APIs and Web Fundamentals](16-python-http-rest-apis-and-web-fundamentals.md) | HTTP, REST design, requests/httpx, status codes, API design principles |
| 17 | [SQL Databases and SQLAlchemy](17-python-sql-databases-and-sqlalchemy.md) | SQL, PostgreSQL, SQLAlchemy ORM, sessions, migrations with Alembic |
| 18 | [NoSQL, Redis and Caching](18-python-nosql-redis-and-caching.md) | MongoDB and Redis from Python, data models, caching strategies |
| 19 | [Flask](19-python-flask.md) | Routing, templates, blueprints, extensions, application factory |
| 20 | [FastAPI](20-python-fastapi.md) | Async APIs, dependency injection, Pydantic models, OpenAPI docs |
| 21 | [Django Fundamentals](21-python-django-fundamentals.md) | Project layout, models, ORM, views, templates, admin, forms |
| 22 | [Django REST Framework](22-python-django-rest-framework.md) | Serializers, viewsets, routers, permissions, filtering, pagination |
| 23 | [Authentication and Web Security](23-python-authentication-and-web-security.md) | Password hashing, sessions vs JWT, OAuth2/OIDC, MFA, CSRF, XSS, SQL injection, SSRF, OWASP Top 10, hardening |
| 24 | [Background Jobs, Messaging and Realtime](24-python-background-jobs-messaging-and-realtime.md) | Celery, RQ, Dramatiq, arq, brokers, scheduling, WebSockets, SSE, email, uploads, S3 |
| 25 | [Full Stack Integration and Frontend](25-python-full-stack-integration-and-frontend.md) | Templates, HTMX, SPA/Next.js with a Python API, CORS, cookies, OpenAPI clients, auth flow, BFF |
| 26 | [Performance, Profiling and Scaling](26-python-performance-profiling-and-scaling.md) | Profiling, complexity, caching, NumPy, DB performance, scaling, observability, load testing |
| 27 | [Docker, Deployment and CI/CD](27-python-docker-deployment-and-cicd.md) | 12-factor, Dockerfiles, Compose, nginx/Caddy, migrations, hosting, GitHub Actions, backups |
| 28 | [Advanced Internals and Metaprogramming](28-python-advanced-internals-and-metaprogramming.md) | Data model, descriptors, metaclasses, the GIL, memory management, bytecode, import system |
| 29 | [Data Scripting and Automation](29-python-data-scripting-and-automation.md) | pandas basics, CSV/Excel, scraping, CLI tools, scheduled automation scripts |
| 30 | [Full Stack Capstone Project](30-python-full-stack-capstone-project.md) | An end-to-end project combining API, database, auth, jobs, frontend and deployment |

---

## Which Note Covers What

| If you want to learn about... | Read |
|---|---|
| Installing Python, virtual environments, running scripts | 00, 15 |
| Variables, types, operators | 01 |
| Strings, f-strings, regular expressions | 02 |
| Loops, conditionals, `match`, comprehensions | 03 |
| Lists, dicts, sets, tuples | 04 |
| Functions, decorators, closures | 05 |
| Imports, packages, standard library overview | 06, 13 |
| Reading and writing files, JSON, CSV | 07 |
| Exceptions and logging | 08 |
| Classes, inheritance, dataclasses | 09 |
| Generators, iterators, `with` statements | 10 |
| Type hints, mypy, Pydantic validation | 11 |
| Threads, processes, `asyncio` | 12 |
| pytest, mocking, test strategy | 14 |
| pyproject.toml, uv, ruff, pre-commit, publishing packages | 15 |
| HTTP, REST design, calling APIs | 16 |
| SQL, PostgreSQL, SQLAlchemy, Alembic | 17 |
| MongoDB, Redis, caching | 18, 26 |
| Building a small web app or API quickly | 19, 20 |
| Batteries-included web apps and the admin | 21 |
| REST APIs with Django | 22 |
| Password hashing, JWT, OAuth2, social login, MFA | 23 |
| CSRF, XSS, SQL injection, SSRF, CORS, security headers | 23, 25 |
| Celery, task queues, scheduled jobs | 24 |
| WebSockets, Server-Sent Events, realtime features | 24, 25 |
| Email, file uploads, images, PDFs, S3 | 24 |
| React/Angular/Next.js talking to a Python API | 25 |
| HTMX, server-rendered templates | 21, 25 |
| OpenAPI client generation, error format, pagination in the UI | 20, 25 |
| Profiling, caching, NumPy, speeding up code | 26 |
| Database indexes, N+1 queries, connection pools | 17, 26 |
| Metrics, tracing, Sentry, load testing | 26, 27 |
| Docker, Compose, nginx, HTTPS | 27 |
| CI/CD with GitHub Actions, secrets, backups, production checklist | 27, 23 |
| Metaclasses, descriptors, the GIL, how CPython works | 28 |
| Data analysis scripts and automation | 29 |
| Putting it all together | 30 |

---

## How to Use These Notes

- Read the notes in order the first time; use the lookup table above afterwards.
- Type out and run the examples; modify them until they break, then fix them.
- Answer each note's practice questions before expanding the answers.
- Use a virtual environment per project and pin dependencies, as described in notes 00 and 15.
- Treat the security note (23) and the deployment note (27) as checklists to apply to every real project.
