# Python Full Stack Capstone Project: Taskboard

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What We Are Building and the Choices Made](#1-what-we-are-building-and-the-choices-made)
2. [Project Tree and Setup](#2-project-tree-and-setup)
3. [Configuration and Database Session](#3-configuration-and-database-session)
4. [Models with SQLAlchemy 2.0](#4-models-with-sqlalchemy-20)
5. [Migrations with Alembic](#5-migrations-with-alembic)
6. [Schemas with Pydantic](#6-schemas-with-pydantic)
7. [Security: Password Hashing, JWT and Refresh Tokens](#7-security-password-hashing-jwt-and-refresh-tokens)
8. [Dependencies, Authentication and RBAC](#8-dependencies-authentication-and-rbac)
9. [Auth Router](#9-auth-router)
10. [Projects and Tasks Router with Pagination](#10-projects-and-tasks-router-with-pagination)
11. [Background Email Job](#11-background-email-job)
12. [The HTMX and Jinja2 Front End](#12-the-htmx-and-jinja2-front-end)
13. [The React Alternative: A Short fetch Variant](#13-the-react-alternative-a-short-fetch-variant)
14. [Application Entry Point](#14-application-entry-point)
15. [Tests with pytest](#15-tests-with-pytest)
16. [Docker and Docker Compose](#16-docker-and-docker-compose)
17. [GitHub Actions CI](#17-github-actions-ci)
18. [Deployment Notes and Production Checklist](#18-deployment-notes-and-production-checklist)
19. [What Was and Was Not Verified](#19-what-was-and-was-not-verified)
20. [Quick Cheat Sheet](#quick-cheat-sheet)
21. [Practice Questions](#practice-questions)

---

## 1. What We Are Building and the Choices Made

**Taskboard** is a small task and project manager:

- Users register and log in. Each user owns **projects**; each project has **tasks** (`todo`, `doing`, `done`) which can be assigned to a user.
- Two roles: `user` (sees only their own projects) and `admin` (sees everything, can list users).
- JSON API (FastAPI) for programmatic clients plus a server-rendered web UI (HTMX + Jinja2).

Technology choices:

| Layer | Choice | Why |
|-------|--------|-----|
| Web framework | FastAPI | Typed, automatic validation and OpenAPI docs (note 20) |
| ORM | SQLAlchemy 2.0 (`Mapped[...]`, `select()`) | Standard, typed (note 17) |
| Migrations | Alembic | Versioned schema changes |
| Database | PostgreSQL in production, SQLite in development and tests | Same code runs on both through SQLAlchemy; only the URL changes |
| Auth | Short-lived JWT access token + rotating refresh token stored hashed in the DB; argon2 password hashes | See note 23 |
| RBAC | `role` column plus a `require_role` dependency | Simple and explicit |
| Background job | FastAPI `BackgroundTasks` for the assignment email | Zero infrastructure; swap for Celery/Arq when you need retries (note 24) |
| Front end | **HTMX + Jinja2** (main), plus a short **React `fetch`** variant | See below |
| Tests | pytest + FastAPI `TestClient` + in-memory SQLite | Fast, no services needed |
| Packaging | Docker + docker compose, GitHub Actions CI | Reproducible environment |

**Front end choice: HTMX + Jinja2.** The whole application stays in one language and one deployable, there is no JavaScript build step, no CORS configuration, and the browser session uses an HttpOnly cookie that JavaScript cannot read (safer than keeping a JWT in `localStorage`). HTMX adds interactivity by swapping server-rendered HTML fragments. A React single-page app is the better choice when you need rich client-side state, offline use, or a mobile app sharing the same API; section 13 shows how it would call the same endpoints.

Python version note: the code targets Python 3.12 and was **run on 3.9.6**, so type annotations use `Optional[X]` where Pydantic and SQLAlchemy evaluate annotations at runtime (`X | None` in those places needs 3.10+; on 3.12 you may use it).

---

## 2. Project Tree and Setup

```
taskboard/
  app/
    __init__.py
    main.py                 # FastAPI app, routers
    config.py               # settings from environment
    database.py             # engine, session, Base
    models.py               # User, Project, Task, RefreshToken
    schemas.py              # Pydantic request/response models
    security.py             # hashing, JWT, refresh rotation
    deps.py                 # current user, RBAC, ownership
    emailer.py              # blocking send function (run in background)
    routers/
      __init__.py
      auth.py               # /auth/*
      projects.py           # /projects/*, tasks, pagination
      web.py                # /web/* HTMX pages
    templates/
      base.html  login.html  dashboard.html  project.html
      _project_item.html  _task_item.html
  alembic/
    env.py
    versions/<rev>_initial_schema.py
  alembic.ini
  tests/
    conftest.py  test_auth.py  test_projects.py  test_web.py
  .github/workflows/ci.yml
  Dockerfile  docker-compose.yml  .dockerignore
  requirements.txt  requirements-dev.txt  .env.example  pytest.ini
```

Setup:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt          # on 3.9 psycopg may be skipped when only using SQLite
cp .env.example .env                         # edit values; .env is in .dockerignore and .gitignore
alembic upgrade head                         # create tables in the configured database
uvicorn app.main:app --reload                # http://127.0.0.1:8000/docs and /web
```

`requirements.txt`:

`requirements.txt`

```text
fastapi>=0.115
uvicorn[standard]>=0.30
sqlalchemy>=2.0
alembic>=1.13
psycopg[binary]>=3.2
pydantic[email]>=2.7
pydantic-settings>=2.3
pyjwt>=2.8
argon2-cffi>=23.1
jinja2>=3.1
python-multipart>=0.0.9
```

---

## 3. Configuration and Database Session

Settings come from environment variables (or a local `.env`) via `pydantic-settings`, following the twelve-factor rule that config lives outside the code. `get_settings()` is cached so the environment is read once.

`app/config.py`

```python
from functools import lru_cache

from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

    database_url: str = "sqlite:///./dev.db"
    secret_key: str = "dev-only-change-me"
    jwt_algorithm: str = "HS256"
    access_token_minutes: int = 15
    refresh_token_days: int = 7
    cookie_secure: bool = False  # True behind HTTPS in production
    smtp_host: str = ""  # empty = print emails to the log instead of sending
    smtp_port: int = 587
    smtp_user: str = ""
    smtp_password: str = ""
    mail_from: str = "taskboard@example.com"


@lru_cache
def get_settings() -> Settings:
    return Settings()
```

`.env.example` documents the variables:

`.env.example`

```bash
DATABASE_URL=postgresql+psycopg://taskboard:taskboard@db:5432/taskboard
SECRET_KEY=change-me-generate-with-python-secrets-token-urlsafe-48
COOKIE_SECURE=false
SMTP_HOST=
```

The engine and session factory. `get_db` is a FastAPI dependency that gives each request its own session and always closes it.

`app/database.py`

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import DeclarativeBase, sessionmaker

from .config import get_settings

settings = get_settings()

# SQLite needs check_same_thread=False because FastAPI runs sync
# endpoints in a thread pool; PostgreSQL needs no extra arguments.
connect_args = {"check_same_thread": False} if settings.database_url.startswith("sqlite") else {}
engine = create_engine(settings.database_url, connect_args=connect_args, pool_pre_ping=True)
SessionLocal = sessionmaker(bind=engine, autoflush=False, expire_on_commit=False)


class Base(DeclarativeBase):
    pass


def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

Notes: `check_same_thread=False` is only for SQLite (FastAPI runs sync endpoints in worker threads). `expire_on_commit=False` lets us return ORM objects after `commit()` without a refresh query. `pool_pre_ping=True` revalidates pooled PostgreSQL connections that the server or a firewall may have closed.

---

## 4. Models with SQLAlchemy 2.0

`app/models.py`

```python
import enum
from datetime import datetime, timezone
from typing import Optional

from sqlalchemy import DateTime, Enum, ForeignKey, String, Text
from sqlalchemy.orm import Mapped, mapped_column, relationship

from .database import Base


def utcnow() -> datetime:
    return datetime.now(timezone.utc)


class Role(str, enum.Enum):
    user = "user"
    admin = "admin"


class TaskStatus(str, enum.Enum):
    todo = "todo"
    doing = "doing"
    done = "done"


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True)
    password_hash: Mapped[str] = mapped_column(String(255))
    role: Mapped[Role] = mapped_column(Enum(Role), default=Role.user)
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=utcnow)

    projects: Mapped[list["Project"]] = relationship(back_populates="owner", cascade="all, delete-orphan")


class Project(Base):
    __tablename__ = "projects"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(120))
    owner_id: Mapped[int] = mapped_column(ForeignKey("users.id"), index=True)
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=utcnow)

    owner: Mapped[User] = relationship(back_populates="projects")
    tasks: Mapped[list["Task"]] = relationship(back_populates="project", cascade="all, delete-orphan")


class Task(Base):
    __tablename__ = "tasks"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(200))
    description: Mapped[Optional[str]] = mapped_column(Text, default=None)
    status: Mapped[TaskStatus] = mapped_column(Enum(TaskStatus), default=TaskStatus.todo)
    project_id: Mapped[int] = mapped_column(ForeignKey("projects.id"), index=True)
    assignee_id: Mapped[Optional[int]] = mapped_column(ForeignKey("users.id"), default=None)
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), default=utcnow)

    project: Mapped[Project] = relationship(back_populates="tasks")
    assignee: Mapped[Optional[User]] = relationship()


class RefreshToken(Base):
    """Only a hash of the token is stored, so a DB leak does not leak sessions."""

    __tablename__ = "refresh_tokens"

    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id"), index=True)
    token_hash: Mapped[str] = mapped_column(String(64), unique=True)
    expires_at: Mapped[datetime] = mapped_column(DateTime(timezone=True))
    revoked: Mapped[bool] = mapped_column(default=False)
```

Design points:

- `Mapped[...]` plus `mapped_column()` gives typed columns; `Optional[...]` makes a column nullable.
- `role` and `status` are Python enums stored as database enums, so invalid values are impossible.
- Foreign keys are indexed (`index=True`) because almost every query filters by `owner_id` or `project_id`.
- Timestamps are stored timezone-aware in UTC.
- Cascades (`all, delete-orphan`) delete a project's tasks when the project is deleted.
- `RefreshToken` stores only a SHA-256 hash of the token (section 7).

---

## 5. Migrations with Alembic

Alembic compares your models with the database and writes a migration script. Setup was `alembic init alembic`, then two edits in `alembic/env.py`: point it at the application's URL and metadata.

```python
# alembic/env.py (the part we added, near the top)
from app.config import get_settings
from app.database import Base
from app import models  # noqa: F401  (importing registers the tables on Base.metadata)

config.set_main_option("sqlalchemy.url", get_settings().database_url)
target_metadata = Base.metadata
```

Workflow, with the real output of the first run against SQLite:

```bash
alembic revision --autogenerate -m "initial schema"
# INFO  [alembic.autogenerate.compare] Detected added table 'projects'
# INFO  [alembic.autogenerate.compare] Detected added index 'ix_users_email' on '('email',)'
# ...
# Generating .../alembic/versions/42449adec8ff_initial_schema.py ...  done
alembic upgrade head
# INFO  [alembic.runtime.migration] Running upgrade  -> 42449adec8ff, initial schema
```

The generated migration (revision id will differ on your machine):

`alembic/versions/42449adec8ff_initial_schema.py`

```python
"""initial schema

Revision ID: 42449adec8ff
Revises: 
Create Date: 2026-12-15 22:02:59.430398

"""
from typing import Sequence, Union

from alembic import op
import sqlalchemy as sa


# revision identifiers, used by Alembic.
revision: str = '42449adec8ff'
down_revision: Union[str, Sequence[str], None] = None
branch_labels: Union[str, Sequence[str], None] = None
depends_on: Union[str, Sequence[str], None] = None


def upgrade() -> None:
    """Upgrade schema."""
    # ### commands auto generated by Alembic - please adjust! ###
    op.create_table('users',
    sa.Column('id', sa.Integer(), nullable=False),
    sa.Column('email', sa.String(length=255), nullable=False),
    sa.Column('password_hash', sa.String(length=255), nullable=False),
    sa.Column('role', sa.Enum('user', 'admin', name='role'), nullable=False),
    sa.Column('created_at', sa.DateTime(timezone=True), nullable=False),
    sa.PrimaryKeyConstraint('id')
    )
    op.create_index(op.f('ix_users_email'), 'users', ['email'], unique=True)
    op.create_table('projects',
    sa.Column('id', sa.Integer(), nullable=False),
    sa.Column('name', sa.String(length=120), nullable=False),
    sa.Column('owner_id', sa.Integer(), nullable=False),
    sa.Column('created_at', sa.DateTime(timezone=True), nullable=False),
    sa.ForeignKeyConstraint(['owner_id'], ['users.id'], ),
    sa.PrimaryKeyConstraint('id')
    )
    op.create_index(op.f('ix_projects_owner_id'), 'projects', ['owner_id'], unique=False)
    op.create_table('refresh_tokens',
    sa.Column('id', sa.Integer(), nullable=False),
    sa.Column('user_id', sa.Integer(), nullable=False),
    sa.Column('token_hash', sa.String(length=64), nullable=False),
    sa.Column('expires_at', sa.DateTime(timezone=True), nullable=False),
    sa.Column('revoked', sa.Boolean(), nullable=False),
    sa.ForeignKeyConstraint(['user_id'], ['users.id'], ),
    sa.PrimaryKeyConstraint('id'),
    sa.UniqueConstraint('token_hash')
    )
    op.create_index(op.f('ix_refresh_tokens_user_id'), 'refresh_tokens', ['user_id'], unique=False)
    op.create_table('tasks',
    sa.Column('id', sa.Integer(), nullable=False),
    sa.Column('title', sa.String(length=200), nullable=False),
    sa.Column('description', sa.Text(), nullable=True),
    sa.Column('status', sa.Enum('todo', 'doing', 'done', name='taskstatus'), nullable=False),
    sa.Column('project_id', sa.Integer(), nullable=False),
    sa.Column('assignee_id', sa.Integer(), nullable=True),
    sa.Column('created_at', sa.DateTime(timezone=True), nullable=False),
    sa.ForeignKeyConstraint(['assignee_id'], ['users.id'], ),
    sa.ForeignKeyConstraint(['project_id'], ['projects.id'], ),
    sa.PrimaryKeyConstraint('id')
    )
    op.create_index(op.f('ix_tasks_project_id'), 'tasks', ['project_id'], unique=False)
    # ### end Alembic commands ###


def downgrade() -> None:
    """Downgrade schema."""
    # ### commands auto generated by Alembic - please adjust! ###
    op.drop_index(op.f('ix_tasks_project_id'), table_name='tasks')
    op.drop_table('tasks')
    op.drop_index(op.f('ix_refresh_tokens_user_id'), table_name='refresh_tokens')
    op.drop_table('refresh_tokens')
    op.drop_index(op.f('ix_projects_owner_id'), table_name='projects')
    op.drop_table('projects')
    op.drop_index(op.f('ix_users_email'), table_name='users')
    op.drop_table('users')
    # ### end Alembic commands ###
```

Rules for migrations:

- **Always read the generated script**; autogenerate cannot detect renames (it sees drop + add, which loses data) or some server defaults and enum changes.
- Commit migrations to git. Never edit one that has been applied in a shared environment; add a new one.
- Run `alembic upgrade head` in deployment *before* starting the new code, as a single job.
- Adding a NOT NULL column to a table with rows needs a default or a three-step migration (add nullable, backfill, set NOT NULL).
- In the tests we use `Base.metadata.create_all` for speed, and CI additionally runs `alembic upgrade head` against real PostgreSQL to prove the migration works there.
- SQLite has limited `ALTER TABLE`; for later schema changes use Alembic's batch mode (`render_as_batch=True` in `env.py`).

---

## 6. Schemas with Pydantic

Schemas define what the API accepts and returns. Keeping them separate from ORM models means a database column (like `password_hash`) can never leak by accident: only fields declared in the response model are serialized.

`app/schemas.py`

```python
from datetime import datetime
from typing import Generic, Optional, TypeVar

from pydantic import BaseModel, ConfigDict, EmailStr, Field

from .models import Role, TaskStatus

T = TypeVar("T")


class UserCreate(BaseModel):
    email: EmailStr
    password: str = Field(min_length=8, max_length=128)


class UserOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    email: EmailStr
    role: Role


class TokenPair(BaseModel):
    access_token: str
    refresh_token: str
    token_type: str = "bearer"


class RefreshIn(BaseModel):
    refresh_token: str


class ProjectCreate(BaseModel):
    name: str = Field(min_length=1, max_length=120)


class ProjectOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    name: str
    owner_id: int


class TaskCreate(BaseModel):
    title: str = Field(min_length=1, max_length=200)
    description: Optional[str] = None
    assignee_id: Optional[int] = None


class TaskUpdate(BaseModel):
    title: Optional[str] = Field(default=None, min_length=1, max_length=200)
    description: Optional[str] = None
    status: Optional[TaskStatus] = None
    assignee_id: Optional[int] = None


class TaskOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    title: str
    description: Optional[str]
    status: TaskStatus
    project_id: int
    assignee_id: Optional[int]
    created_at: datetime


class Page(BaseModel, Generic[T]):
    items: list[T]
    total: int
    limit: int
    offset: int
```

`Page[T]` is a generic envelope used by list endpoints. `ConfigDict(from_attributes=True)` lets Pydantic read ORM objects. `TaskUpdate` has all-optional fields and the router uses `model_dump(exclude_unset=True)` so a PATCH only changes what the client sent.

---

## 7. Security: Password Hashing, JWT and Refresh Tokens

`app/security.py`

```python
import hashlib
import secrets
from datetime import datetime, timedelta, timezone

import jwt
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError
from sqlalchemy import select
from sqlalchemy.orm import Session

from .config import get_settings
from .models import RefreshToken, User

settings = get_settings()
_hasher = PasswordHasher()


def hash_password(password: str) -> str:
    return _hasher.hash(password)


def verify_password(password: str, password_hash: str) -> bool:
    try:
        return _hasher.verify(password_hash, password)
    except VerifyMismatchError:
        return False


def create_access_token(user: User) -> str:
    now = datetime.now(timezone.utc)
    payload = {
        "sub": str(user.id),
        "role": user.role.value,
        "type": "access",
        "iat": now,
        "exp": now + timedelta(minutes=settings.access_token_minutes),
    }
    return jwt.encode(payload, settings.secret_key, algorithm=settings.jwt_algorithm)


def decode_access_token(token: str) -> dict:
    """Raises jwt.InvalidTokenError (includes ExpiredSignatureError)."""
    payload = jwt.decode(
        token,
        settings.secret_key,
        algorithms=[settings.jwt_algorithm],  # never trust the header's alg
        options={"require": ["exp", "sub"]},
    )
    if payload.get("type") != "access":
        raise jwt.InvalidTokenError("wrong token type")
    return payload


def _hash_token(token: str) -> str:
    return hashlib.sha256(token.encode()).hexdigest()


def issue_refresh_token(db: Session, user: User) -> str:
    raw = secrets.token_urlsafe(48)
    db.add(
        RefreshToken(
            user_id=user.id,
            token_hash=_hash_token(raw),
            expires_at=datetime.now(timezone.utc) + timedelta(days=settings.refresh_token_days),
        )
    )
    db.commit()
    return raw


def rotate_refresh_token(db: Session, raw: str):
    """Validate + revoke the old refresh token and return (user, new_raw).

    Re-use of an already revoked token revokes all of that user's tokens
    (reuse detection: the token was probably stolen).
    """
    row = db.scalar(select(RefreshToken).where(RefreshToken.token_hash == _hash_token(raw)))
    if row is None:
        return None
    if row.revoked:
        for t in db.scalars(select(RefreshToken).where(RefreshToken.user_id == row.user_id)):
            t.revoked = True
        db.commit()
        return None
    expires = row.expires_at
    if expires.tzinfo is None:  # SQLite drops tzinfo
        expires = expires.replace(tzinfo=timezone.utc)
    if expires < datetime.now(timezone.utc):
        return None
    row.revoked = True
    user = db.get(User, row.user_id)
    db.commit()
    return user, issue_refresh_token(db, user)
```

How the pieces fit:

```
login(email, password)
   -> verify argon2 hash
   -> access token  (JWT, 15 min, stateless, contains sub + role)
   -> refresh token (random 48 bytes, 7 days, only SHA-256 hash stored in DB)

access token expired  -> POST /auth/refresh with the refresh token
   -> old refresh token marked revoked, NEW refresh token issued (rotation)
   -> a revoked token presented again = probable theft -> revoke ALL tokens of that user
```

Decisions worth understanding:

- **argon2** (memory-hard) via `argon2-cffi` rather than a fast hash; salts and parameters are encoded in the hash string.
- `jwt.decode(..., algorithms=[...])` always pins the algorithm; never accept whatever the token header says. `options={"require": ["exp", "sub"]}` rejects tokens without expiry.
- Access tokens are short-lived because they cannot be revoked. Refresh tokens live in the database so they can be.
- The refresh token is random, not a JWT, and only its hash is stored, so a database leak does not hand out sessions.
- SQLite returns naive datetimes, so `rotate_refresh_token` re-attaches UTC before comparing; PostgreSQL `timestamptz` does not need this.
- `SECRET_KEY` must be long, random and secret in production (`python -c "import secrets; print(secrets.token_urlsafe(48))"`).

---

## 8. Dependencies, Authentication and RBAC

FastAPI dependencies keep authorization logic out of endpoint bodies.

`app/deps.py`

```python
from typing import Optional

import jwt
from fastapi import Depends, HTTPException, Request, status
from fastapi.security import OAuth2PasswordBearer
from sqlalchemy.orm import Session

from .database import get_db
from .models import Project, Role, User
from .security import decode_access_token

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/auth/login", auto_error=False)


def get_current_user(
    request: Request,
    bearer: Optional[str] = Depends(oauth2_scheme),
    db: Session = Depends(get_db),
) -> User:
    # API clients send Authorization: Bearer; the HTMX UI sends an HttpOnly cookie.
    token = bearer or request.cookies.get("access_token")
    unauthorized = HTTPException(
        status.HTTP_401_UNAUTHORIZED, "Not authenticated", headers={"WWW-Authenticate": "Bearer"}
    )
    if not token:
        raise unauthorized
    try:
        payload = decode_access_token(token)
    except jwt.InvalidTokenError:
        raise unauthorized
    user = db.get(User, int(payload["sub"]))
    if user is None:
        raise unauthorized
    return user


def require_role(*roles: Role):
    def checker(user: User = Depends(get_current_user)) -> User:
        if user.role not in roles:
            raise HTTPException(status.HTTP_403_FORBIDDEN, "Insufficient role")
        return user

    return checker


def get_project_or_404(project_id: int, db: Session, user: User) -> Project:
    """Ownership check. Returns 404 (not 403) so ids of other users' data do not leak."""
    project = db.get(Project, project_id)
    if project is None or (project.owner_id != user.id and user.role != Role.admin):
        raise HTTPException(status.HTTP_404_NOT_FOUND, "Project not found")
    return project
```

- `get_current_user` accepts either `Authorization: Bearer ...` (API clients, Swagger UI) or the `access_token` HttpOnly cookie (the HTMX pages).
- `require_role(Role.admin)` returns a dependency that responds 403 to other roles.
- `get_project_or_404` is **object-level authorization**: it answers 404 (not 403) for projects the user does not own, so attackers cannot discover which ids exist. Admins pass the check. Forgetting object-level checks (IDOR) is the most common API vulnerability, so every route that takes an id funnels through this helper.

---

## 9. Auth Router

`app/routers/auth.py`

```python
from fastapi import APIRouter, Depends, HTTPException, status
from fastapi.security import OAuth2PasswordRequestForm
from sqlalchemy import select
from sqlalchemy.exc import IntegrityError
from sqlalchemy.orm import Session

from ..database import get_db
from ..deps import get_current_user, require_role
from ..models import Role, User
from ..schemas import RefreshIn, TokenPair, UserCreate, UserOut
from ..security import (
    create_access_token,
    hash_password,
    issue_refresh_token,
    rotate_refresh_token,
    verify_password,
)

router = APIRouter(prefix="/auth", tags=["auth"])


@router.post("/register", response_model=UserOut, status_code=status.HTTP_201_CREATED)
def register(data: UserCreate, db: Session = Depends(get_db)):
    user = User(email=data.email.lower(), password_hash=hash_password(data.password))
    db.add(user)
    try:
        db.commit()
    except IntegrityError:
        db.rollback()
        raise HTTPException(status.HTTP_409_CONFLICT, "Email already registered")
    return user


@router.post("/login", response_model=TokenPair)
def login(form: OAuth2PasswordRequestForm = Depends(), db: Session = Depends(get_db)):
    user = db.scalar(select(User).where(User.email == form.username.lower()))
    # Same error for unknown email and wrong password: no user enumeration.
    if user is None or not verify_password(form.password, user.password_hash):
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Incorrect email or password")
    return TokenPair(access_token=create_access_token(user), refresh_token=issue_refresh_token(db, user))


@router.post("/refresh", response_model=TokenPair)
def refresh(data: RefreshIn, db: Session = Depends(get_db)):
    result = rotate_refresh_token(db, data.refresh_token)
    if result is None:
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "Invalid refresh token")
    user, new_refresh = result
    return TokenPair(access_token=create_access_token(user), refresh_token=new_refresh)


@router.get("/me", response_model=UserOut)
def me(user: User = Depends(get_current_user)):
    return user


@router.get("/users", response_model=list[UserOut])
def list_users(db: Session = Depends(get_db), _: User = Depends(require_role(Role.admin))):
    return db.scalars(select(User).order_by(User.id)).all()
```

Notes: `OAuth2PasswordRequestForm` reads `username` and `password` from a form body, which makes the "Authorize" button in `/docs` work (the email goes in the `username` field). Registration relies on the unique index and catches `IntegrityError` instead of a racy "check then insert". Login returns one generic error for unknown email and wrong password, avoiding user enumeration. A production system should also rate-limit `/auth/login` (a proxy, or a library such as slowapi) and verify emails.

---

## 10. Projects and Tasks Router with Pagination

`app/routers/projects.py`

```python
from typing import Optional

from fastapi import APIRouter, BackgroundTasks, Depends, HTTPException, Query, status
from sqlalchemy import func, select
from sqlalchemy.orm import Session

from ..database import get_db
from ..deps import get_current_user, get_project_or_404
from ..emailer import send_email
from ..models import Project, Role, Task, TaskStatus, User
from ..schemas import Page, ProjectCreate, ProjectOut, TaskCreate, TaskOut, TaskUpdate

router = APIRouter(tags=["projects"])


@router.post("/projects", response_model=ProjectOut, status_code=201)
def create_project(data: ProjectCreate, db: Session = Depends(get_db), user: User = Depends(get_current_user)):
    project = Project(name=data.name, owner_id=user.id)
    db.add(project)
    db.commit()
    return project


@router.get("/projects", response_model=Page[ProjectOut])
def list_projects(
    limit: int = Query(20, ge=1, le=100),
    offset: int = Query(0, ge=0),
    db: Session = Depends(get_db),
    user: User = Depends(get_current_user),
):
    stmt = select(Project)
    if user.role != Role.admin:  # RBAC: admins see everything
        stmt = stmt.where(Project.owner_id == user.id)
    total = db.scalar(select(func.count()).select_from(stmt.subquery()))
    items = db.scalars(stmt.order_by(Project.id).limit(limit).offset(offset)).all()
    return Page(items=items, total=total, limit=limit, offset=offset)


@router.delete("/projects/{project_id}", status_code=204)
def delete_project(project_id: int, db: Session = Depends(get_db), user: User = Depends(get_current_user)):
    db.delete(get_project_or_404(project_id, db, user))
    db.commit()


@router.post("/projects/{project_id}/tasks", response_model=TaskOut, status_code=201)
def create_task(
    project_id: int,
    data: TaskCreate,
    background: BackgroundTasks,
    db: Session = Depends(get_db),
    user: User = Depends(get_current_user),
):
    project = get_project_or_404(project_id, db, user)
    task = Task(project_id=project.id, **data.model_dump())
    if data.assignee_id is not None:
        assignee = db.get(User, data.assignee_id)
        if assignee is None:
            raise HTTPException(422, "Unknown assignee")
        background.add_task(
            send_email, assignee.email, "New task assigned", f"{task.title} in {project.name}"
        )
    db.add(task)
    db.commit()
    return task


@router.get("/projects/{project_id}/tasks", response_model=Page[TaskOut])
def list_tasks(
    project_id: int,
    status_: Optional[TaskStatus] = Query(None, alias="status"),
    limit: int = Query(20, ge=1, le=100),
    offset: int = Query(0, ge=0),
    db: Session = Depends(get_db),
    user: User = Depends(get_current_user),
):
    get_project_or_404(project_id, db, user)
    stmt = select(Task).where(Task.project_id == project_id)
    if status_:
        stmt = stmt.where(Task.status == status_)
    total = db.scalar(select(func.count()).select_from(stmt.subquery()))
    items = db.scalars(stmt.order_by(Task.id).limit(limit).offset(offset)).all()
    return Page(items=items, total=total, limit=limit, offset=offset)


@router.patch("/projects/{project_id}/tasks/{task_id}", response_model=TaskOut)
def update_task(
    project_id: int,
    task_id: int,
    data: TaskUpdate,
    db: Session = Depends(get_db),
    user: User = Depends(get_current_user),
):
    get_project_or_404(project_id, db, user)
    task = db.get(Task, task_id)
    if task is None or task.project_id != project_id:
        raise HTTPException(404, "Task not found")
    for field, value in data.model_dump(exclude_unset=True).items():
        setattr(task, field, value)
    db.commit()
    return task
```

Pagination here is `limit`/`offset` with validated bounds (`le=100` prevents `?limit=1000000`) and a `total`. For very large or fast-changing tables, keyset (cursor) pagination (`WHERE id > :last_id ORDER BY id LIMIT n`) is faster and stable; offset is fine for this scale.

Other details: the optional `status` filter is exposed as `?status=done` using `Query(alias="status")` (the Python name has a trailing underscore to avoid shadowing the `status` module). Creating a task with an `assignee_id` queues the email through `BackgroundTasks` (next section). Counting uses `select(func.count()).select_from(stmt.subquery())` so the count honors the same filters.

---

## 11. Background Email Job

`app/emailer.py`

```python
import logging
import smtplib
from email.message import EmailMessage

from .config import get_settings

log = logging.getLogger("taskboard.email")


def send_email(to: str, subject: str, body: str) -> None:
    """Blocking function. Run it from BackgroundTasks, never inline."""
    s = get_settings()
    if not s.smtp_host:
        log.info("EMAIL to=%s subject=%s body=%s", to, subject, body)
        return
    msg = EmailMessage()
    msg["From"], msg["To"], msg["Subject"] = s.mail_from, to, subject
    msg.set_content(body)
    with smtplib.SMTP(s.smtp_host, s.smtp_port, timeout=10) as smtp:
        smtp.starttls()
        if s.smtp_user:
            smtp.login(s.smtp_user, s.smtp_password)
        smtp.send_message(msg)
```

`BackgroundTasks.add_task(send_email, ...)` runs the function **after the response has been sent**, so a slow SMTP server never slows the request. In development `SMTP_HOST` is empty and the "email" is logged. Limits of this approach: tasks run in the same process, are lost if the process dies, and have no retries. When you need durability, replace `add_task` with a Celery or Arq job queued to Redis (note 24); the function body stays the same.

---

## 12. The HTMX and Jinja2 Front End

The web router returns whole pages for navigation and small HTML fragments for HTMX requests.

`app/routers/web.py`

```python
"""HTMX + Jinja2 front end. Server renders HTML; HTMX swaps fragments."""
from pathlib import Path

from fastapi import APIRouter, Depends, Form, Request
from fastapi.responses import HTMLResponse, RedirectResponse
from fastapi.templating import Jinja2Templates
from sqlalchemy import select
from sqlalchemy.orm import Session

from ..config import get_settings
from ..database import get_db
from ..deps import get_current_user, get_project_or_404
from ..models import Project, Role, Task, TaskStatus, User
from ..security import create_access_token, verify_password

router = APIRouter(prefix="/web", tags=["web"], include_in_schema=False)
templates = Jinja2Templates(directory=str(Path(__file__).parent.parent / "templates"))
settings = get_settings()


@router.get("/login", response_class=HTMLResponse)
def login_page(request: Request):
    return templates.TemplateResponse(request, "login.html", {"error": None})


@router.post("/login")
def login(request: Request, email: str = Form(...), password: str = Form(...), db: Session = Depends(get_db)):
    user = db.scalar(select(User).where(User.email == email.lower()))
    if user is None or not verify_password(password, user.password_hash):
        return templates.TemplateResponse(
            request, "login.html", {"error": "Incorrect email or password"}, status_code=401
        )
    resp = RedirectResponse("/web", status_code=303)
    resp.set_cookie(
        "access_token",
        create_access_token(user),
        httponly=True,  # JavaScript cannot read it (XSS cannot steal it)
        samesite="lax",  # not sent on cross-site POSTs (CSRF defence)
        secure=settings.cookie_secure,
        max_age=settings.access_token_minutes * 60,
    )
    return resp


@router.post("/logout")
def logout():
    resp = RedirectResponse("/web/login", status_code=303)
    resp.delete_cookie("access_token")
    return resp


@router.get("", response_class=HTMLResponse)
def dashboard(request: Request, db: Session = Depends(get_db), user: User = Depends(get_current_user)):
    stmt = select(Project).order_by(Project.id)
    if user.role != Role.admin:
        stmt = stmt.where(Project.owner_id == user.id)
    return templates.TemplateResponse(
        request, "dashboard.html", {"user": user, "projects": db.scalars(stmt).all()}
    )


@router.post("/projects", response_class=HTMLResponse)
def add_project(
    request: Request,
    name: str = Form(..., min_length=1, max_length=120),
    db: Session = Depends(get_db),
    user: User = Depends(get_current_user),
):
    project = Project(name=name, owner_id=user.id)
    db.add(project)
    db.commit()
    return templates.TemplateResponse(request, "_project_item.html", {"p": project})


@router.get("/projects/{project_id}", response_class=HTMLResponse)
def project_page(
    project_id: int, request: Request, db: Session = Depends(get_db), user: User = Depends(get_current_user)
):
    project = get_project_or_404(project_id, db, user)
    tasks = db.scalars(select(Task).where(Task.project_id == project.id).order_by(Task.id)).all()
    return templates.TemplateResponse(request, "project.html", {"project": project, "tasks": tasks})


@router.post("/projects/{project_id}/tasks", response_class=HTMLResponse)
def add_task(
    project_id: int,
    request: Request,
    title: str = Form(..., min_length=1, max_length=200),
    db: Session = Depends(get_db),
    user: User = Depends(get_current_user),
):
    project = get_project_or_404(project_id, db, user)
    task = Task(project_id=project.id, title=title)
    db.add(task)
    db.commit()
    return templates.TemplateResponse(request, "_task_item.html", {"t": task})


@router.post("/tasks/{task_id}/toggle", response_class=HTMLResponse)
def toggle_task(
    task_id: int, request: Request, db: Session = Depends(get_db), user: User = Depends(get_current_user)
):
    task = db.get(Task, task_id)
    if task is None:
        return HTMLResponse("", status_code=404)
    get_project_or_404(task.project_id, db, user)
    task.status = TaskStatus.todo if task.status == TaskStatus.done else TaskStatus.done
    db.commit()
    return templates.TemplateResponse(request, "_task_item.html", {"t": task})
```

Security points in this router:

- The cookie is `HttpOnly` (JavaScript cannot read it, limiting XSS damage), `SameSite=Lax` (not sent on cross-site POST requests, which blocks classic CSRF), and `Secure` when `COOKIE_SECURE=true` behind HTTPS. If you also need cross-site embedding or want defense in depth, add a CSRF token (note 23).
- Jinja2 auto-escapes variables in `.html` templates; the test posts `<b>Site</b>` as a project name and checks that it is rendered as `&lt;b&gt;Site&lt;/b&gt;`.
- Login uses `303 See Other` after the POST so that refreshing the page does not resubmit the form.
- The templates (shown next) must never use `|safe` on user content.

Templates:

`app/templates/base.html`

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>{% block title %}Taskboard{% endblock %}</title>
  <script src="https://unpkg.com/htmx.org@2.0.4"></script>
  <style>
    body { font-family: system-ui, sans-serif; max-width: 640px; margin: 2rem auto; }
    .done { text-decoration: line-through; color: #777; }
  </style>
</head>
<body>
  {% block content %}{% endblock %}
</body>
</html>
```

`app/templates/login.html`

```html
{% extends "base.html" %}
{% block content %}
<h1>Sign in</h1>
{% if error %}<p role="alert">{{ error }}</p>{% endif %}
<form method="post" action="/web/login">
  <input name="email" type="email" placeholder="Email" required>
  <input name="password" type="password" placeholder="Password" required>
  <button>Sign in</button>
</form>
{% endblock %}
```

`app/templates/dashboard.html`

```html
{% extends "base.html" %}
{% block content %}
<h1>Projects</h1>
<p>{{ user.email }} ({{ user.role.value }})
  <form method="post" action="/web/logout" style="display:inline"><button>Sign out</button></form>
</p>
<ul id="projects">
  {% for p in projects %}{% include "_project_item.html" %}{% endfor %}
</ul>
<form hx-post="/web/projects" hx-target="#projects" hx-swap="beforeend" hx-on::after-request="this.reset()">
  <input name="name" placeholder="New project" required>
  <button>Add</button>
</form>
{% endblock %}
```

`app/templates/_project_item.html`

```html
<li><a href="/web/projects/{{ p.id }}">{{ p.name }}</a></li>
```

`app/templates/project.html`

```html
{% extends "base.html" %}
{% block content %}
<p><a href="/web">&larr; Projects</a></p>
<h1>{{ project.name }}</h1>
<ul id="tasks">
  {% for t in tasks %}{% include "_task_item.html" %}{% endfor %}
</ul>
<form hx-post="/web/projects/{{ project.id }}/tasks" hx-target="#tasks" hx-swap="beforeend"
      hx-on::after-request="this.reset()">
  <input name="title" placeholder="New task" required>
  <button>Add</button>
</form>
{% endblock %}
```

`app/templates/_task_item.html`

```html
<li id="task-{{ t.id }}" class="{{ 'done' if t.status.value == 'done' else '' }}">
  <input type="checkbox" {{ 'checked' if t.status.value == 'done' else '' }}
         hx-post="/web/tasks/{{ t.id }}/toggle" hx-target="#task-{{ t.id }}" hx-swap="outerHTML">
  {{ t.title }}
</li>
```

How HTMX works here: the form has `hx-post="/web/projects/1/tasks" hx-target="#tasks" hx-swap="beforeend"`. On submit, HTMX sends the POST in the background, takes the returned `<li>` fragment and appends it to `#tasks`. The checkbox has `hx-post=".../toggle" hx-target="#task-3" hx-swap="outerHTML"`, replacing the row with the re-rendered one. No client-side JSON handling or state management is written at all. The HTMX script is loaded from a CDN for brevity; in production pin it with a Subresource Integrity hash or vendor the file.

---

## 13. The React Alternative: A Short fetch Variant

This section is a sketch and was **not run**. With a React front end the same JSON API is used, so the backend needs CORS and the client needs to keep the tokens.

Backend (add to `app/main.py`):

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],       # the Vite dev server; list exact origins, avoid "*" with credentials
    allow_methods=["*"],
    allow_headers=["Authorization", "Content-Type"],
)
```

Client (React with TypeScript, using plain `fetch`):

```tsx
// api.ts
const API = "http://localhost:8000";
let accessToken = "";   // keep in memory; persist the refresh token with care (an HttpOnly cookie is safest)

export async function login(email: string, password: string) {
  const res = await fetch(`${API}/auth/login`, {
    method: "POST",
    headers: { "Content-Type": "application/x-www-form-urlencoded" },
    body: new URLSearchParams({ username: email, password }),
  });
  if (!res.ok) throw new Error("Login failed");
  const data = await res.json();
  accessToken = data.access_token;
  localStorage.setItem("refresh", data.refresh_token);
}

export async function api<T>(path: string, init: RequestInit = {}): Promise<T> {
  const call = () =>
    fetch(`${API}${path}`, {
      ...init,
      headers: { ...init.headers, Authorization: `Bearer ${accessToken}`, "Content-Type": "application/json" },
    });
  let res = await call();
  if (res.status === 401) {                          // access token expired: rotate and retry once
    const r = await fetch(`${API}/auth/refresh`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ refresh_token: localStorage.getItem("refresh") }),
    });
    if (!r.ok) throw new Error("Session expired");
    const t = await r.json();
    accessToken = t.access_token;
    localStorage.setItem("refresh", t.refresh_token);
    res = await call();
  }
  if (!res.ok) throw new Error(await res.text());
  return res.json();
}
```

```tsx
// TaskList.tsx
import { useEffect, useState } from "react";
import { api } from "./api";

type Task = { id: number; title: string; status: "todo" | "doing" | "done" };

export function TaskList({ projectId }: { projectId: number }) {
  const [tasks, setTasks] = useState<Task[]>([]);
  useEffect(() => {
    api<{ items: Task[] }>(`/projects/${projectId}/tasks?limit=50`).then((p) => setTasks(p.items));
  }, [projectId]);
  return <ul>{tasks.map((t) => <li key={t.id}>{t.title} ({t.status})</li>)}</ul>;
}
```

Trade-offs: storing refresh tokens in `localStorage` exposes them to any XSS; the HTMX cookie approach avoids that. React gives you richer interaction and reuse for mobile, at the cost of a build pipeline, CORS, and token handling code.

---

## 14. Application Entry Point

`app/main.py`

```python
from fastapi import FastAPI
from fastapi.responses import RedirectResponse

from .routers import auth, projects, web

app = FastAPI(title="Taskboard")
app.include_router(auth.router)
app.include_router(projects.router)
app.include_router(web.router)


@app.get("/", include_in_schema=False)
def root():
    return RedirectResponse("/web")


@app.get("/health")
def health():
    return {"status": "ok"}
```

`/health` is for load balancers and Docker health checks. In production you would also configure logging, an exception handler that hides internals, and `docs_url=None` if the API docs should not be public.

---

## 15. Tests with pytest

Strategy: no external services. `conftest.py` overrides the `get_db` dependency with an in-memory SQLite session. `StaticPool` keeps one shared connection so the in-memory database survives across FastAPI worker threads. Environment variables are set *before* importing the app because settings are read at import time.

`tests/conftest.py`

```python
import os

# Must be set before the app is imported: settings are read at import time.
os.environ["DATABASE_URL"] = "sqlite://"  # in-memory
os.environ["SECRET_KEY"] = "test-secret-key-at-least-32-bytes-long!!"

import pytest
from fastapi.testclient import TestClient
from sqlalchemy.pool import StaticPool
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

from app.database import Base, get_db
from app.main import app
from app.models import Role, User
from app.security import hash_password


@pytest.fixture()
def db_session():
    # StaticPool: one shared connection so the in-memory DB survives across threads.
    engine = create_engine("sqlite://", connect_args={"check_same_thread": False}, poolclass=StaticPool)
    Base.metadata.create_all(engine)
    Session = sessionmaker(bind=engine, autoflush=False, expire_on_commit=False)
    session = Session()
    yield session
    session.close()
    engine.dispose()


@pytest.fixture()
def client(db_session):
    def override():
        yield db_session

    app.dependency_overrides[get_db] = override
    with TestClient(app) as c:
        yield c
    app.dependency_overrides.clear()


def register_and_login(client, email, password="password123"):
    client.post("/auth/register", json={"email": email, "password": password})
    r = client.post("/auth/login", data={"username": email, "password": password})
    return r.json()


@pytest.fixture()
def alice(client):
    tokens = register_and_login(client, "alice@example.com")
    return {"Authorization": f"Bearer {tokens['access_token']}"}, tokens


@pytest.fixture()
def bob(client):
    tokens = register_and_login(client, "bob@example.com")
    return {"Authorization": f"Bearer {tokens['access_token']}"}


@pytest.fixture()
def admin(client, db_session):
    db_session.add(User(email="root@example.com", password_hash=hash_password("password123"), role=Role.admin))
    db_session.commit()
    tokens = client.post("/auth/login", data={"username": "root@example.com", "password": "password123"}).json()
    return {"Authorization": f"Bearer {tokens['access_token']}"}
```

`tests/test_auth.py`

```python
import time

import jwt

from app.config import get_settings


def test_register_login_me(client, alice):
    headers, _ = alice
    r = client.get("/auth/me", headers=headers)
    assert r.status_code == 200
    assert r.json()["email"] == "alice@example.com"
    assert "password" not in r.text


def test_duplicate_email_conflict(client, alice):
    r = client.post("/auth/register", json={"email": "ALICE@example.com", "password": "password123"})
    assert r.status_code == 409


def test_wrong_password(client, alice):
    r = client.post("/auth/login", data={"username": "alice@example.com", "password": "nope-nope"})
    assert r.status_code == 401


def test_requires_token(client):
    assert client.get("/auth/me").status_code == 401
    assert client.get("/auth/me", headers={"Authorization": "Bearer garbage"}).status_code == 401


def test_expired_token_rejected(client, alice):
    s = get_settings()
    token = jwt.encode({"sub": "1", "type": "access", "exp": int(time.time()) - 10}, s.secret_key, algorithm="HS256")
    r = client.get("/auth/me", headers={"Authorization": f"Bearer {token}"})
    assert r.status_code == 401


def test_refresh_rotation_and_reuse_detection(client, alice):
    _, tokens = alice
    r1 = client.post("/auth/refresh", json={"refresh_token": tokens["refresh_token"]})
    assert r1.status_code == 200
    new_refresh = r1.json()["refresh_token"]
    assert new_refresh != tokens["refresh_token"]
    # Re-using the old token is rejected and burns the whole family.
    assert client.post("/auth/refresh", json={"refresh_token": tokens["refresh_token"]}).status_code == 401
    assert client.post("/auth/refresh", json={"refresh_token": new_refresh}).status_code == 401


def test_rbac_admin_only(client, alice, admin):
    headers, _ = alice
    assert client.get("/auth/users", headers=headers).status_code == 403
    r = client.get("/auth/users", headers=admin)
    assert r.status_code == 200 and len(r.json()) == 2
```

`tests/test_projects.py`

```python
import logging


def make_project(client, headers, name="Website"):
    r = client.post("/projects", json={"name": name}, headers=headers)
    assert r.status_code == 201
    return r.json()["id"]


def test_task_crud_and_ownership(client, alice, bob):
    headers, _ = alice
    pid = make_project(client, headers)
    r = client.post(f"/projects/{pid}/tasks", json={"title": "Write tests"}, headers=headers)
    assert r.status_code == 201
    tid = r.json()["id"]
    assert r.json()["status"] == "todo"

    r = client.patch(f"/projects/{pid}/tasks/{tid}", json={"status": "done"}, headers=headers)
    assert r.json()["status"] == "done"

    # Another user cannot see or touch it: 404, not 403.
    assert client.get(f"/projects/{pid}/tasks", headers=bob).status_code == 404
    assert client.delete(f"/projects/{pid}", headers=bob).status_code == 404


def test_pagination_and_filter(client, alice):
    headers, _ = alice
    pid = make_project(client, headers)
    for i in range(25):
        client.post(f"/projects/{pid}/tasks", json={"title": f"t{i}"}, headers=headers)
    page = client.get(f"/projects/{pid}/tasks?limit=10&offset=20", headers=headers).json()
    assert page["total"] == 25 and len(page["items"]) == 5
    assert client.get(f"/projects/{pid}/tasks?limit=1000", headers=headers).status_code == 422
    assert client.get(f"/projects/{pid}/tasks?status=done", headers=headers).json()["total"] == 0


def test_admin_sees_all_projects(client, alice, bob, admin):
    make_project(client, alice[0], "A")
    make_project(client, bob, "B")
    assert client.get("/projects", headers=alice[0]).json()["total"] == 1
    assert client.get("/projects", headers=admin).json()["total"] == 2


def test_assignment_sends_background_email(client, alice, db_session, caplog):
    headers, _ = alice
    pid = make_project(client, headers)
    me = client.get("/auth/me", headers=headers).json()
    with caplog.at_level(logging.INFO, logger="taskboard.email"):
        r = client.post(f"/projects/{pid}/tasks", json={"title": "Review", "assignee_id": me["id"]}, headers=headers)
    assert r.status_code == 201
    assert "alice@example.com" in caplog.text  # TestClient runs background tasks before returning
```

`tests/test_web.py`

```python
def test_htmx_flow(client, alice):
    # alice already registered; log in through the HTML form
    r = client.post(
        "/web/login", data={"email": "alice@example.com", "password": "password123"}, follow_redirects=False
    )
    assert r.status_code == 303
    assert "httponly" in r.headers["set-cookie"].lower()

    page = client.get("/web")  # the TestClient keeps the cookie
    assert page.status_code == 200 and "alice@example.com" in page.text

    frag = client.post("/web/projects", data={"name": "<b>Site</b>"})
    assert "&lt;b&gt;Site&lt;/b&gt;" in frag.text  # Jinja autoescape

    pid = 1
    task = client.post(f"/web/projects/{pid}/tasks", data={"title": "Ship"})
    assert 'id="task-1"' in task.text and "checked" not in task.text
    toggled = client.post("/web/tasks/1/toggle")
    assert "checked" in toggled.text


def test_web_requires_login(client):
    assert client.get("/web").status_code == 401
```

`pytest.ini`

```ini
[pytest]
testpaths = tests
pythonpath = .
```

Real output of the run (Python 3.9.6, FastAPI 0.128.8, SQLAlchemy 2.0.59, pytest 8.4.2):

```
tests/test_auth.py::test_register_login_me PASSED                        [  7%]
tests/test_auth.py::test_duplicate_email_conflict PASSED                 [ 15%]
tests/test_auth.py::test_wrong_password PASSED                           [ 23%]
tests/test_auth.py::test_requires_token PASSED                           [ 30%]
tests/test_auth.py::test_expired_token_rejected PASSED                   [ 38%]
tests/test_auth.py::test_refresh_rotation_and_reuse_detection PASSED     [ 46%]
tests/test_auth.py::test_rbac_admin_only PASSED                          [ 53%]
tests/test_projects.py::test_task_crud_and_ownership PASSED              [ 61%]
tests/test_projects.py::test_pagination_and_filter PASSED                [ 69%]
tests/test_projects.py::test_admin_sees_all_projects PASSED              [ 76%]
tests/test_projects.py::test_assignment_sends_background_email PASSED    [ 84%]
tests/test_web.py::test_htmx_flow PASSED                                 [ 92%]
tests/test_web.py::test_web_requires_login PASSED                        [100%]

============================== 13 passed in 1.72s ==============================
```

What the tests prove: authentication and token expiry, refresh rotation with reuse detection, RBAC (403 for non-admins), ownership isolation (404 on other users' projects), pagination bounds and totals, the background email (the TestClient runs background tasks before returning, so the log assertion is reliable), and the HTMX flow including cookie flags and HTML escaping.

---

## 16. Docker and Docker Compose

`Dockerfile`

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /srv

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
RUN useradd --create-home appuser && chown -R appuser /srv
USER appuser

EXPOSE 8000
# Run migrations, then start the server. For several replicas, run migrations as a separate one-off job instead.
CMD ["sh", "-c", "alembic upgrade head && uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 2"]
```

`docker-compose.yml`

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: taskboard
      POSTGRES_PASSWORD: taskboard
      POSTGRES_DB: taskboard
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U taskboard"]
      interval: 5s
      timeout: 3s
      retries: 10

  api:
    build: .
    env_file: .env
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "8000:8000"

volumes:
  pgdata:
```

`.dockerignore`

```text
.venv
__pycache__
*.db
.env
.git
```

Points:

- `COPY requirements.txt` before `COPY . .` lets Docker cache the dependency layer.
- The container runs as a non-root user.
- Compose waits for the database healthcheck (`condition: service_healthy`) before starting the API. The API container runs `alembic upgrade head` on start, acceptable for one replica; with several replicas run the migration as a separate one-off step to avoid races.
- The `.env` used by Compose should contain `DATABASE_URL=postgresql+psycopg://taskboard:taskboard@db:5432/taskboard` (the host is the service name `db`).
- Run with `docker compose up --build`; stop with `docker compose down` (add `-v` to delete the database volume).

---

## 17. GitHub Actions CI

`.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: taskboard
          POSTGRES_PASSWORD: taskboard
          POSTGRES_DB: taskboard
        ports: ["5432:5432"]
        options: >-
          --health-cmd "pg_isready -U taskboard" --health-interval 5s
          --health-timeout 3s --health-retries 10
    env:
      SECRET_KEY: ci-secret-key-at-least-32-bytes-long-xxxxxxxx
      PG_URL: postgresql+psycopg://taskboard:taskboard@localhost:5432/taskboard
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
          cache-dependency-path: requirements-dev.txt
      - run: pip install -r requirements-dev.txt
      - name: Migrations apply cleanly to Postgres
        run: DATABASE_URL="$PG_URL" alembic upgrade head
      - name: Tests
        run: pytest -q

  docker:
    runs-on: ubuntu-latest
    needs: test
    steps:
      - uses: actions/checkout@v4
      - run: docker build -t taskboard:${{ github.sha }} .
```

The pipeline starts a PostgreSQL service container, proves that the Alembic migration applies to a real PostgreSQL database, runs the tests, and then builds the Docker image. Extend it with `ruff check`, `mypy`, and a coverage threshold (note 15).

---

## 18. Deployment Notes and Production Checklist

Options, from simplest to most flexible: a PaaS (Render, Railway, Fly.io) that builds the Dockerfile and provides managed PostgreSQL; a single VM running Docker Compose behind a reverse proxy (Caddy or Nginx) with automatic HTTPS; or Kubernetes/ECS for larger teams (note 27).

Checklist:

| Area | Action |
|------|--------|
| Secrets | Strong random `SECRET_KEY`, DB password in the platform's secret store, never in git |
| HTTPS | Terminate TLS at the proxy; set `COOKIE_SECURE=true`; add HSTS |
| Proxy headers | Run uvicorn with `--proxy-headers --forwarded-allow-ips` set to your proxy |
| Database | Managed PostgreSQL with backups and a tested restore; connection limits (`pool_size`) matched to worker count |
| Migrations | One job runs `alembic upgrade head` before the new version starts; keep migrations backward compatible for rolling deploys |
| Workers | `uvicorn --workers N` or gunicorn with uvicorn workers; N around the CPU count |
| Rate limiting | Limit `/auth/login` and `/auth/register` |
| Email | Real SMTP/provider credentials, SPF/DKIM; move to a queue for retries |
| Observability | Structured logs, error tracking (Sentry), `/health` monitored, metrics |
| CORS / docs | Exact origins only; consider disabling `/docs` publicly |
| Dependencies | Pin versions, run `pip-audit`, rebuild images regularly |
| Cleanup | A scheduled job to delete expired or revoked refresh tokens |

Possible next steps: email verification and password reset, per-project membership (many-to-many) instead of a single owner, task comments, soft deletes, an audit log, WebSocket live updates (note 24), and caching (note 18).

---

## 19. What Was and Was Not Verified

**Run and verified** (Python 3.9.6, in a scratch folder, with SQLite only):

- All 13 backend tests passed (output in section 15), exercising the API and the HTMX routes through FastAPI's `TestClient`.
- `alembic revision --autogenerate` produced the migration shown, and `alembic upgrade head` applied it to SQLite; the four application tables plus `alembic_version` were created.

**Not run** (treat as unverified):

- **Docker and docker compose**: the Dockerfile, Compose file and `.dockerignore` were written but not built.
- **PostgreSQL**: nothing was run against it, including the `psycopg` driver, PostgreSQL enum creation by the migration, and `timestamptz` behavior.
- **GitHub Actions workflow**: not executed.
- **Python 3.12**: the code was run on 3.9.6. It uses only constructs that are valid on 3.12, but it was not executed there.
- **Real SMTP delivery**, uvicorn with multiple workers, HTTPS/proxy setup, and every deployment step.
- **The React variant** in section 13, and the HTMX script loaded from the CDN in a real browser (the tests only check the server-rendered HTML and fragments).

---

## Quick Cheat Sheet

| Topic | Remember |
|-------|----------|
| Layout | `config`, `database`, `models`, `schemas`, `security`, `deps`, `routers/*`, `main` |
| Settings | `pydantic-settings`, environment variables, cached `get_settings()` |
| Session | One per request via a `get_db` dependency; always close |
| Models | `Mapped[...]`, `mapped_column`, indexed foreign keys, enums |
| Migrations | `alembic revision --autogenerate`, read the script, `alembic upgrade head` before starting the app |
| Passwords | argon2 hash, never store or log plaintext |
| Tokens | Short access JWT (pin the algorithm), rotating refresh token stored as a hash, reuse detection |
| RBAC | `require_role(...)` dependency for role checks |
| Ownership | `get_project_or_404` on every id route; 404 not 403 |
| Pagination | `limit` (max 100) + `offset` + `total`; keyset for huge tables |
| Background work | `BackgroundTasks` for fire-and-forget; queue for durability |
| HTMX | Server returns fragments; `hx-post`, `hx-target`, `hx-swap` |
| Cookies | `HttpOnly`, `SameSite=Lax`, `Secure` in production |
| Tests | Override `get_db`, in-memory SQLite with `StaticPool`, set env before import |
| Docker | Cache dependency layer, non-root user, DB healthcheck, migrations as a job |
| CI | Postgres service, migrate, test, build image |
| Production | Secrets, HTTPS, backups, rate limits, logging, monitoring |

---

## Practice Questions

**1. Why does `get_project_or_404` return 404 instead of 403 for projects owned by someone else?**

<details><summary>Answer</summary>

A 403 confirms that the resource exists, letting an attacker enumerate valid ids. A 404 reveals nothing. It also centralizes object-level authorization (preventing IDOR bugs) in one helper that every id-based route uses.
</details>

**2. Why is the refresh token stored as a SHA-256 hash, and why is it a random string instead of a JWT?**

<details><summary>Answer</summary>

If the database leaks, hashes cannot be used as tokens, so sessions are not exposed. A random string has to be looked up in the database, which is exactly what makes revocation and rotation possible; a JWT is self-contained and could not be revoked before expiry. The token has high entropy, so a fast hash is sufficient (unlike passwords).
</details>

**3. Explain refresh token rotation and reuse detection as implemented here.**

<details><summary>Answer</summary>

Each `/auth/refresh` call marks the presented token revoked and issues a new one. If a token that is already revoked is presented again, it was probably copied by an attacker, so all refresh tokens of that user are revoked, forcing a new login. The test `test_refresh_rotation_and_reuse_detection` shows the old token and even the new one failing after reuse.
</details>

**4. Why do the tests set `DATABASE_URL` and `SECRET_KEY` before importing `app.main`, and why use `StaticPool`?**

<details><summary>Answer</summary>

Settings and the engine are created at import time, so the environment must be configured first. An in-memory SQLite database exists per connection; `StaticPool` forces a single shared connection so the tables created in the fixture are visible from the threads FastAPI uses to run endpoints.
</details>

**5. How does the HTMX UI authenticate, and why is that safer than storing the JWT in localStorage?**

<details><summary>Answer</summary>

The login form sets the access token in an `HttpOnly`, `SameSite=Lax` cookie that the browser attaches to later requests. JavaScript cannot read an HttpOnly cookie, so an XSS bug cannot steal it, whereas anything in `localStorage` is readable by injected scripts. SameSite mitigates CSRF; add CSRF tokens for defense in depth.
</details>

**6. What are the limits of `BackgroundTasks` for sending email, and what would you change for production?**

<details><summary>Answer</summary>

Tasks run in the same process after the response, so they are lost on a crash or restart, cannot be retried, and share CPU with the web server. For durability, enqueue a job in Celery, Arq or RQ with a Redis broker and configure retries and monitoring; the `send_email` function can be reused unchanged.
</details>

**7. Why should `alembic upgrade head` run as a separate step in deployments with multiple replicas?**

<details><summary>Answer</summary>

If every replica runs migrations at startup, they race and may try to apply the same DDL simultaneously or run new code against a half-migrated schema. A single one-off job (or init container / release command) migrates first, then replicas start; migrations must stay backward compatible with the old code during a rolling deploy.
</details>

**8. Why does the `Page` response include `total`, and what is the downside of offset pagination at scale?**

<details><summary>Answer</summary>

`total` lets clients render page counts and know when to stop. Offset pagination makes the database scan and discard `offset` rows, which gets slower for deep pages, and results can shift when rows are inserted between requests. Keyset pagination (`WHERE id > last_id`) avoids both.
</details>

**9. When would you pick React over HTMX for this project, and what extra backend and security work does it bring?**

<details><summary>Answer</summary>

Pick React for rich client-side state, offline behavior, or when a mobile app will reuse the same JSON API. It needs CORS configuration with exact origins, token handling in the client (refresh flow, careful storage), a JavaScript build pipeline, and separate deployment, whereas HTMX keeps a single server-rendered app with cookie sessions.
</details>

**10. Name four things in the production checklist and what could go wrong if each is skipped.**

<details><summary>Answer</summary>

Example answer: a weak or leaked `SECRET_KEY` lets anyone forge JWTs; without HTTPS and `Secure` cookies sessions can be intercepted; without database backups a failure means permanent data loss; without rate limiting on login, passwords can be brute-forced; without monitoring and logs outages and errors go unnoticed; unpinned dependencies can introduce breaking or vulnerable versions.
</details>
