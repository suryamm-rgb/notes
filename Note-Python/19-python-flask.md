# Python Flask

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Flask Is and When to Use It](#1-what-flask-is-and-when-to-use-it)
2. [Installation and a First App](#2-installation-and-a-first-app)
3. [Routing and URL Building](#3-routing-and-url-building)
4. [Request and Response Objects](#4-request-and-response-objects)
5. [Application Context and Request Context](#5-application-context-and-request-context)
6. [Templates with Jinja2](#6-templates-with-jinja2)
7. [Template Inheritance, Macros and Filters](#7-template-inheritance-macros-and-filters)
8. [Static Files](#8-static-files)
9. [Sessions and Cookies](#9-sessions-and-cookies)
10. [Forms with Flask-WTF](#10-forms-with-flask-wtf)
11. [Blueprints and the Application Factory](#11-blueprints-and-the-application-factory)
12. [Configuration Classes](#12-configuration-classes)
13. [Error Handlers](#13-error-handlers)
14. [Flask-SQLAlchemy and Flask-Migrate](#14-flask-sqlalchemy-and-flask-migrate)
15. [Building a REST API](#15-building-a-rest-api)
16. [flask-smorest and marshmallow](#16-flask-smorest-and-marshmallow)
17. [Authentication with Flask-Login](#17-authentication-with-flask-login)
18. [CORS](#18-cors)
19. [Testing](#19-testing)
20. [Extensions and Hooks](#20-extensions-and-hooks)
21. [Deployment with gunicorn](#21-deployment-with-gunicorn)
22. [Flask vs FastAPI vs Django](#22-flask-vs-fastapi-vs-django)
23. [Quick Cheat Sheet](#quick-cheat-sheet)
24. [Practice Questions](#practice-questions)

---

## 1. What Flask Is and When to Use It

Flask is a **micro web framework** for Python. "Micro" does not mean small or toy: it means the core only does routing, request/response handling, templating (Jinja2), a development server and a test client. Everything else (database, forms, auth, admin) comes from extensions you choose.

Flask is built on two libraries:

| Library | Role |
|---|---|
| **Werkzeug** | WSGI toolkit: request/response objects, routing, the dev server, password hashing helpers |
| **Jinja2** | Template engine |

Flask is a **WSGI** framework: it is synchronous at its core. A WSGI server (gunicorn, waitress) calls your app once per request.

```
Browser -> (HTTP) -> gunicorn (WSGI server) -> Flask app -> view function -> Response
```

Choose Flask when you want freedom over structure, small-to-medium services, server-rendered pages with Jinja2, or an API where you pick every library yourself. Section 22 compares it with FastAPI and Django.

Versions used in these notes: Flask 3.0.x, Flask-SQLAlchemy 3.1, SQLAlchemy 2.0, Flask-WTF 1.2, Flask-Login 0.6, Flask-Migrate 4.1. Examples marked "verified" were run on Python 3.9 with those versions; Flask 3.x itself supports Python 3.9 and newer including 3.12/3.13.

---

## 2. Installation and a First App

Always use a virtual environment.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install flask
```

The smallest app:

```python
# app.py
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello():
    return "<p>Hello, World!</p>"
```

Run it with the `flask` command:

```bash
flask --app app run --debug
```

- `--app app` names the module (it finds the variable `app` or a factory function `create_app`).
- `--debug` turns on the reloader (restarts on code change) and the interactive debugger in the browser.
- The dev server listens on `http://127.0.0.1:5000`.

Why `Flask(__name__)`: the argument tells Flask where the application package lives so it can find `templates/` and `static/` relative to it.

Common mistake: naming your file `flask.py`. It shadows the library and you get circular import errors.

Never run the built-in development server in production, and never leave `debug=True` on a public server: the debugger allows arbitrary code execution.

### Typical small project layout

```
myapp/
  app.py
  templates/
    base.html
    index.html
  static/
    style.css
```

Section 11 shows the layout for bigger apps.

---

## 3. Routing and URL Building

A route maps a URL pattern and HTTP methods to a Python function (a **view**).

```python
@app.route("/")                       # GET by default
def index(): ...

@app.route("/users/<username>")       # string converter (default)
def profile(username): ...

@app.route("/posts/<int:post_id>")    # integer converter
def post(post_id): ...

@app.route("/files/<path:subpath>")   # like string but accepts slashes
def files(subpath): ...

@app.route("/submit", methods=["GET", "POST"])
def submit(): ...

# Shortcuts (Flask 2.0+)
@app.get("/things")
def list_things(): ...

@app.post("/things")
def create_thing(): ...
```

Built-in converters:

| Converter | Matches | Python type |
|---|---|---|
| `string` (default) | text without `/` | `str` |
| `int` | positive integers | `int` |
| `float` | positive floats | `float` |
| `path` | text including `/` | `str` |
| `uuid` | UUID strings | `uuid.UUID` |

### Trailing slashes

```python
@app.route("/projects/")     # /projects redirects (308) to /projects/
def projects(): ...

@app.route("/about")         # /about/ gives 404
def about(): ...
```

### url_for: never hard-code URLs

```python
from flask import url_for

url_for("profile", username="ada")            # /users/ada
url_for("post", post_id=5, page=2)            # /posts/5?page=2   (extra args become the query string)
url_for("static", filename="style.css")       # /static/style.css
url_for("main.index", _external=True)         # absolute URL; "main" is a blueprint name
```

The first argument is the **endpoint**, which by default is the function name (prefixed by the blueprint name for blueprints).

### Inspecting routes

Verified output from the demo app built in this note:

```
Map([<Rule '/static/<filename>' (GET, OPTIONS, HEAD) -> static>,
 <Rule '/' (GET, OPTIONS, HEAD) -> main.index>,
 <Rule '/login' (GET, HEAD, OPTIONS, POST) -> main.login>,
 <Rule '/dashboard' (GET, OPTIONS, HEAD) -> main.dashboard>,
 <Rule '/api/posts' (GET, OPTIONS, HEAD) -> api.list_posts>,
 <Rule '/api/posts' (POST, OPTIONS) -> api.create_post>,
 <Rule '/api/posts/<post_id>' (GET, OPTIONS, HEAD) -> api.get_post>])
```

You can print this with `print(app.url_map)` or run `flask --app app routes`.

### Class-based views

```python
from flask.views import MethodView

class UserAPI(MethodView):
    def get(self, user_id):
        return {"id": user_id}
    def delete(self, user_id):
        return "", 204

app.add_url_rule("/users/<int:user_id>", view_func=UserAPI.as_view("user_api"))
```

Each HTTP method becomes a method on the class.

### Common mistakes

- Two view functions with the same name in one blueprint cause "View function mapping is overwriting an existing endpoint function".
- Forgetting `methods=["POST"]` gives `405 Method Not Allowed`.

---

## 4. Request and Response Objects

### The request object

`flask.request` is a proxy to the current request. It is only usable while a request is being handled (see section 5).

```python
from flask import request

@app.route("/demo", methods=["GET", "POST"])
def demo():
    request.method              # "GET" / "POST"
    request.args                # query string, ImmutableMultiDict: ?page=2
    request.args.get("page", 1, type=int)
    request.form                # form-encoded body (application/x-www-form-urlencoded or multipart)
    request.get_json()          # parsed JSON body; 415 if Content-Type isn't JSON
    request.get_json(silent=True)   # returns None instead of raising
    request.files               # uploaded files (multipart)
    request.headers.get("User-Agent")
    request.cookies.get("theme")
    request.remote_addr
    request.url, request.path, request.base_url
    request.endpoint, request.view_args
    return "ok"
```

### Query string vs form vs JSON

| Data comes from | Access with |
|---|---|
| `?q=flask` | `request.args["q"]` or `.get("q")` |
| HTML form POST | `request.form["email"]` |
| `Content-Type: application/json` | `request.get_json()` |
| File upload | `request.files["avatar"]` |

`request.args["missing"]` raises a 400 Bad Request; `.get("missing")` returns `None`. Prefer `.get` with a default and `type=`.

### File uploads

```python
import os
from werkzeug.utils import secure_filename

app.config["MAX_CONTENT_LENGTH"] = 5 * 1024 * 1024   # 5 MB limit, else 413

@app.post("/upload")
def upload():
    f = request.files.get("avatar")
    if not f or f.filename == "":
        return {"error": "no file"}, 400
    name = secure_filename(f.filename)     # never trust a client-supplied filename
    f.save(os.path.join(app.instance_path, "uploads", name))
    return {"saved": name}, 201
```

The HTML form needs `enctype="multipart/form-data"`.

### Responses

A view may return:

| Return value | Meaning |
|---|---|
| `str` | HTML body, status 200 |
| `dict` or `list` | Serialized to JSON (`Content-Type: application/json`) |
| `(body, status)` | Custom status code |
| `(body, status, headers)` | Plus headers |
| `Response` object | Full control |

```python
from flask import make_response, jsonify, redirect, abort

@app.get("/a")
def a():
    return {"ok": True}, 201                    # JSON, status 201

@app.get("/b")
def b():
    resp = make_response("hello")
    resp.headers["X-Custom"] = "1"
    resp.set_cookie("seen", "yes", max_age=3600, httponly=True, samesite="Lax")
    return resp

@app.get("/c")
def c():
    return jsonify(items=[1, 2, 3])             # explicit JSON helper

@app.get("/d")
def d():
    return redirect(url_for("a"))               # 302 by default; redirect(url, 301) for permanent

@app.get("/e")
def e():
    abort(404)                                  # raises HTTPException, handled by error handlers
```

Other helpers: `send_file`, `send_from_directory` for file downloads, `stream_with_context` for streaming responses.

### Post/Redirect/Get

After a successful POST, redirect rather than render, so a browser refresh doesn't resubmit the form:

```python
@app.route("/new", methods=["GET", "POST"])
def new():
    if request.method == "POST":
        ...  # save
        return redirect(url_for("index"))
    return render_template("new.html")
```

---

## 5. Application Context and Request Context

Flask uses **context locals** so that `request`, `session`, `g` and `current_app` can be imported globally yet always refer to the current request.

| Object | Lives in | Purpose |
|---|---|---|
| `request`, `session` | request context | Current request data |
| `current_app` | app context | The app handling this request (useful inside blueprints and extensions) |
| `g` | app context | Per-request scratch storage (e.g. a DB connection, the current user) |

```python
from flask import g, current_app

@app.before_request
def load_something():
    g.start = time.perf_counter()

@app.after_request
def add_timing(response):
    response.headers["X-Time"] = f"{time.perf_counter() - g.start:.4f}"
    return response
```

Outside a request (scripts, CLI commands, tests), push a context manually:

```python
with app.app_context():
    db.create_all()

with app.test_request_context("/api/posts/3"):
    print(request.endpoint, request.view_args)
```

Verified output of the second block in the demo app:

```
api.get_post {'post_id': 3}
```

The classic error "Working outside of application context" means you used `db`, `current_app` or `g` with no context pushed.

---

## 6. Templates with Jinja2

Flask looks for templates in a `templates/` folder next to your app (or blueprint). Render them with `render_template`.

```python
from flask import render_template

@app.route("/")
def index():
    return render_template("index.html", name="ada", items=["a", "b"])
```

Jinja2 syntax has three delimiters:

| Syntax | Purpose |
|---|---|
| `{{ expr }}` | Output a value |
| `{% statement %}` | Control flow, blocks, macros |
| `{# comment #} ` | Comment |

```jinja
<h1>Hello {{ name|title }}</h1>

{% if items %}
  <ul>
  {% for item in items %}
    <li>{{ loop.index }}. {{ item }}</li>
  {% else %}
    <li>nothing</li>
  {% endfor %}
  </ul>
{% endif %}

{% set total = items|length %}
<p>{{ total }} item{{ "s" if total != 1 }}</p>
```

Inside `for`, the `loop` object offers `loop.index` (1-based), `loop.index0`, `loop.first`, `loop.last`, `loop.length`.

### Autoescaping and XSS

Flask autoescapes variables in `.html`, `.htm`, `.xml` and `.xhtml` templates. This is your protection against cross-site scripting.

Verified output for `{{ "<b>x</b>" }} | {{ "<b>x</b>"|safe }}`:

```html
<p>&lt;b&gt;x&lt;/b&gt; | <b>x</b></p>
```

Only use `|safe` (or `Markup`) on content you generated yourself and know is safe, never on user input.

### What templates can access

Inside every template Flask injects `request`, `session`, `g`, `config` and the functions `url_for()` and `get_flashed_messages()`. You can add more globally with a context processor:

```python
@app.context_processor
def inject_globals():
    return {"site_name": "My Site", "now": datetime.utcnow}
```

### Flash messages

```python
from flask import flash

flash("Saved!", "success")       # in a view, before redirecting
```

```jinja
{% for category, message in get_flashed_messages(with_categories=true) %}
  <div class="alert {{ category }}">{{ message }}</div>
{% endfor %}
```

---

## 7. Template Inheritance, Macros and Filters

### Inheritance

A base template defines `block`s; children override them.

```jinja
{# templates/base.html #}
<!doctype html>
<title>{% block title %}Site{% endblock %}</title>
<nav>...</nav>
{% block content %}{% endblock %}
```

```jinja
{# templates/index.html #}
{% extends "base.html" %}
{% block title %}Home{% endblock %}
{% block content %}
  <h1>Hello {{ name|title }}</h1>
{% endblock %}
```

Use `{{ super() }}` inside a block to include the parent's content, and `{% include "partials/nav.html" %}` to drop in a fragment.

### Macros (reusable template functions)

```jinja
{# templates/macros.html #}
{% macro item(x) %}<li class="item">{{ x|upper }}</li>{% endmacro %}
```

```jinja
{% from "macros.html" import item %}
<ul>{% for i in items %}{{ item(i) }}{% endfor %}</ul>
```

Verified rendering of the demo page for `GET /?name=ada lovelace`:

```html
<!doctype html><title>Home</title>
<nav></nav>

<h1>Hello Ada Lovelace</h1>
<ul><li class="item">A</li><li class="item">B</li></ul>
```

### Filters

Filters transform a value with `|`:

| Filter | Example | Result |
|---|---|---|
| `upper`, `lower`, `title` | `"ada"|title` | `Ada` |
| `default` | `x|default("n/a")` | fallback when undefined |
| `length` | `items|length` | count |
| `join` | `items|join(", ")` | `a, b` |
| `truncate` | `text|truncate(80)` | shortened text |
| `safe` | `html|safe` | disables escaping |
| `tojson` | `data|tojson` | safe JSON for embedding in `<script>` |
| `round`, `int`, `float` | `3.14159|round(2)` | `3.14` |

Custom filters:

```python
@app.template_filter("money")
def money(value):
    return f"${value:,.2f}"
```

```jinja
{{ 1234.5|money }}   {# $1,234.50 #}
```

---

## 8. Static Files

Anything in the `static/` folder is served at `/static/<filename>`.

```
static/
  css/style.css
  js/app.js
  img/logo.png
```

```jinja
<link rel="stylesheet" href="{{ url_for('static', filename='css/style.css') }}">
<script src="{{ url_for('static', filename='js/app.js') }}" defer></script>
```

Notes:

- The built-in static route is for development. In production let nginx or a CDN serve static files (or use a package such as WhiteNoise).
- Change the folder with `Flask(__name__, static_folder="assets", static_url_path="/assets")`.
- Browsers cache static files; add a version query string (`?v=2`) or hashed filenames when you change them.
- Blueprints can have their own `static_folder`, referenced as `url_for("bp_name.static", filename=...)`.

---

## 9. Sessions and Cookies

### Cookies

```python
resp = make_response(render_template("index.html"))
resp.set_cookie("theme", "dark", max_age=60*60*24*30, httponly=True, secure=True, samesite="Lax")
theme = request.cookies.get("theme", "light")
resp.delete_cookie("theme")
```

| Attribute | Meaning |
|---|---|
| `httponly` | JavaScript cannot read it (blocks theft via XSS) |
| `secure` | Sent only over HTTPS |
| `samesite` | `Lax`/`Strict` limit cross-site sending (CSRF mitigation) |
| `max_age` / `expires` | Lifetime; without it the cookie dies with the browser session |

### Sessions

Flask's `session` is a dict-like object stored **in a cookie, signed with `SECRET_KEY`**. The user can read it (it is only base64 encoded and signed) but cannot modify it without the key.

```python
from flask import session

app.secret_key = "change-me"        # use a long random value from the environment

@app.route("/")
def index():
    session["visits"] = session.get("visits", 0) + 1
    return f"visits: {session['visits']}"

@app.route("/logout")
def logout():
    session.clear()
    return redirect(url_for("index"))
```

Gotchas:

- Without `SECRET_KEY` Flask raises `RuntimeError: The session is unavailable because no secret key was set`.
- Never store secrets or large data in the session (cookie limit is about 4 KB).
- Mutating a nested value (`session["cart"].append(x)`) is not detected; set `session.modified = True` or reassign.
- Make a session persistent with `session.permanent = True` and `PERMANENT_SESSION_LIFETIME = timedelta(days=7)`.
- Useful config: `SESSION_COOKIE_HTTPONLY=True` (default), `SESSION_COOKIE_SECURE=True` in production, `SESSION_COOKIE_SAMESITE="Lax"`.
- For server-side storage (Redis, database) use the Flask-Session extension.

Testing sessions directly:

```python
with client.session_transaction() as s:
    s["user_id"] = 1
```

---

## 10. Forms with Flask-WTF

Flask-WTF wraps WTForms: declarative form classes, validation and built-in CSRF protection.

```bash
pip install flask-wtf
```

```python
from flask_wtf import FlaskForm
from wtforms import StringField, PasswordField, BooleanField, SelectField, TextAreaField
from wtforms.validators import DataRequired, Email, Length, EqualTo

class LoginForm(FlaskForm):
    email = StringField("Email", validators=[DataRequired(), Length(max=120)])
    password = PasswordField("Password", validators=[DataRequired()])
    remember = BooleanField("Remember me")

class RegisterForm(FlaskForm):
    email = StringField("Email", validators=[DataRequired(), Email()])   # Email needs: pip install email-validator
    password = PasswordField("Password", validators=[DataRequired(), Length(min=8)])
    confirm = PasswordField("Confirm", validators=[EqualTo("password")])
```

The view:

```python
@bp.route("/login", methods=["GET", "POST"])
def login():
    form = LoginForm()
    if form.validate_on_submit():          # True only for POST with valid data and valid CSRF token
        ...                                # use form.email.data, form.password.data
        return redirect(url_for("main.dashboard"))
    return render_template("login.html", form=form)   # errors are in form.errors
```

The template:

```jinja
<form method="post" novalidate>
  {{ form.hidden_tag() }}                {# renders the CSRF token field #}
  <div>
    {{ form.email.label }} {{ form.email(class="input") }}
    {% for e in form.email.errors %}<small class="error">{{ e }}</small>{% endfor %}
  </div>
  <div>{{ form.password.label }} {{ form.password() }}</div>
  <button type="submit">Log in</button>
</form>
```

### CSRF protection

- `FlaskForm` forms carry a hidden CSRF token that is checked in `validate_on_submit()`.
- To protect every POST route (including plain HTML forms and AJAX), enable `CSRFProtect(app)`. Send the token in an `X-CSRFToken` header from JavaScript.
- JSON APIs authenticated by tokens in headers (not cookies) can be exempted: `csrf.exempt(api_blueprint)`.
- Disable CSRF only in tests (`WTF_CSRF_ENABLED = False`).

### Custom validators and file fields

```python
from wtforms import ValidationError
from flask_wtf.file import FileField, FileRequired, FileAllowed

class SignupForm(FlaskForm):
    username = StringField(validators=[DataRequired()])
    avatar = FileField(validators=[FileAllowed(["jpg", "png"], "Images only")])

    def validate_username(self, field):          # validate_<fieldname> is picked up automatically
        if field.data.lower() == "admin":
            raise ValidationError("That name is reserved.")
```

Common mistake: forgetting `form.hidden_tag()` (or `{{ form.csrf_token }}`), which makes every submit fail validation with a "The CSRF token is missing" error.

---

## 11. Blueprints and the Application Factory

### Blueprints

A blueprint is a group of related routes, templates and static files that you register on an app. They let you split a big app into modules.

```python
# app/api.py
from flask import Blueprint

bp = Blueprint("api", __name__)          # name is used as the endpoint prefix

@bp.get("/posts")
def list_posts(): ...
```

```python
app.register_blueprint(bp, url_prefix="/api")      # /api/posts, endpoint "api.list_posts"
```

Within a blueprint, `url_for(".list_posts")` (leading dot) refers to the same blueprint. Blueprints can have their own `before_request`, `errorhandler` and `template_folder`.

### The application factory pattern

Instead of a global `app`, write a function that **creates** an app. Benefits: multiple apps with different configs (tests), no circular imports, extensions are created once and bound later.

```python
# app/extensions.py
from flask_sqlalchemy import SQLAlchemy
from flask_login import LoginManager
from flask_wtf.csrf import CSRFProtect

db = SQLAlchemy()
login_manager = LoginManager()
login_manager.login_view = "main.login"
csrf = CSRFProtect()
```

```python
# app/__init__.py
from flask import Flask, jsonify
from .extensions import db, login_manager, csrf

def create_app(config_name="development"):
    app = Flask(__name__)
    from .config import config
    app.config.from_object(config[config_name])

    db.init_app(app)
    login_manager.init_app(app)
    csrf.init_app(app)

    from .main import bp as main_bp
    from .api import bp as api_bp
    app.register_blueprint(main_bp)
    app.register_blueprint(api_bp, url_prefix="/api")

    @app.errorhandler(404)
    def not_found(e):
        return jsonify(error="not found"), 404

    with app.app_context():
        db.create_all()          # fine for demos; use migrations in real projects
    return app
```

The flask command finds `create_app` automatically: `flask --app app run`, or explicitly `flask --app "app:create_app('production')" run`.

### Recommended layout

```
project/
  app/
    __init__.py        # create_app
    extensions.py      # db, login_manager, ...
    config.py
    models.py
    main/              # blueprint package: __init__.py, routes.py, forms.py, templates?
    api/
    templates/
    static/
  migrations/
  tests/
    conftest.py
  wsgi.py              # from app import create_app; app = create_app("production")
  requirements.txt
```

Avoid circular imports: import blueprints **inside** `create_app`, and import models from modules that import `db` from `extensions.py`, not from `__init__.py`.

### Custom CLI commands

```python
import click

@app.cli.command("create-admin")
@click.argument("email")
def create_admin(email):
    """Create an admin user."""
    ...
```

Run with `flask --app app create-admin me@example.com`.

---

## 12. Configuration Classes

`app.config` is a dict with Flask's own keys plus anything you add.

```python
# app/config.py
import os

class Base:
    SECRET_KEY = os.environ.get("SECRET_KEY", "dev-secret")
    SQLALCHEMY_DATABASE_URI = os.environ.get("DATABASE_URL", "sqlite:///app.db")
    SQLALCHEMY_TRACK_MODIFICATIONS = False

class Development(Base):
    DEBUG = True

class Testing(Base):
    TESTING = True
    SQLALCHEMY_DATABASE_URI = "sqlite:///:memory:"
    WTF_CSRF_ENABLED = False

class Production(Base):
    SESSION_COOKIE_SECURE = True
    SESSION_COOKIE_HTTPONLY = True
    SESSION_COOKIE_SAMESITE = "Lax"

config = {"development": Development, "testing": Testing, "production": Production}
```

Loading methods:

| Method | Use |
|---|---|
| `app.config.from_object(Class_or_path)` | Class or `"app.config.Production"` string; only UPPERCASE attributes are read |
| `app.config.from_envvar("APP_SETTINGS")` | Path to a config file from an env var |
| `app.config.from_pyfile("config.py")` | Python file, relative to `instance_path` if `instance_relative_config=True` |
| `app.config.from_prefixed_env()` | Reads `FLASK_*` environment variables |
| `app.config.from_file("config.json", load=json.load)` | JSON/TOML files |

Important keys: `SECRET_KEY`, `DEBUG`, `TESTING`, `MAX_CONTENT_LENGTH`, `SESSION_COOKIE_*`, `PERMANENT_SESSION_LIFETIME`, `JSON_SORT_KEYS` (config removed in Flask 2.3, use `app.json.sort_keys`), `SERVER_NAME`.

Rules: secrets come from environment variables, never from the repository; `DEBUG` must be off in production.

---

## 13. Error Handlers

Register handlers per HTTP status code or exception class.

```python
from werkzeug.exceptions import HTTPException

@app.errorhandler(404)
def not_found(e):
    return render_template("404.html"), 404

@app.errorhandler(500)
def server_error(e):
    return render_template("500.html"), 500

@app.errorhandler(HTTPException)           # JSON for all HTTP errors
def handle_http(e):
    return {"error": e.name, "message": e.description}, e.code

class DomainError(Exception):
    def __init__(self, message, status=400):
        self.message, self.status = message, status

@app.errorhandler(DomainError)
def handle_domain(e):
    return {"error": e.message}, e.status
```

Raise errors from views with `abort(404)` or `abort(422, description="Title required")`.

Verified output for the demo app's 404 handler:

```
{'error': 'not found'} 404
```

Notes:

- A blueprint can register its own handlers with `@bp.errorhandler`, but 404 for URLs that match no route can only be handled at app level (`@bp.app_errorhandler(404)`).
- In debug mode unhandled exceptions show the interactive debugger instead of your 500 handler.
- `db.get_or_404(Model, id)` and `db.first_or_404(select)` are the Flask-SQLAlchemy shortcuts for missing rows.

---

## 14. Flask-SQLAlchemy and Flask-Migrate

```bash
pip install flask-sqlalchemy flask-migrate
```

### Setup and models

```python
# extensions.py
from flask_sqlalchemy import SQLAlchemy
db = SQLAlchemy()
```

```python
# models.py
from datetime import datetime, timezone
from .extensions import db

class User(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    email = db.Column(db.String(120), unique=True, nullable=False)
    password_hash = db.Column(db.String(256), nullable=False)
    posts = db.relationship("Post", back_populates="author", cascade="all, delete-orphan")

class Post(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    title = db.Column(db.String(100), nullable=False)
    created = db.Column(db.DateTime, default=lambda: datetime.now(timezone.utc))
    user_id = db.Column(db.ForeignKey("user.id"), nullable=False)
    author = db.relationship("User", back_populates="posts")
```

Table names are derived automatically (`User` -> `user`, `BlogPost` -> `blog_post`). Config: `SQLALCHEMY_DATABASE_URI = "sqlite:///app.db"` (stored in `instance/`), or `postgresql+psycopg2://user:pass@host/dbname`.

### Queries (SQLAlchemy 2.0 style)

```python
from sqlalchemy import select

user = User(email="a@b.com", password_hash="...")
db.session.add(user)
db.session.commit()

db.session.get(User, 1)                                          # by primary key
db.session.execute(select(User).filter_by(email="a@b.com")).scalar_one_or_none()
db.session.execute(select(Post).where(Post.title.like("%flask%")).order_by(Post.id.desc()).limit(10)).scalars().all()
db.get_or_404(User, 1)

page = db.paginate(select(Post).order_by(Post.id), page=1, per_page=20)
page.items, page.total, page.pages, page.has_next
```

The legacy `Model.query.filter_by(...)` API still works in Flask-SQLAlchemy 3.x but is marked legacy; new code should use `db.session.execute(db.select(...))`.

Update and delete:

```python
post = db.get_or_404(Post, 1)
post.title = "New title"
db.session.commit()

db.session.delete(post)
db.session.commit()
```

Gotchas:

- Without `db.session.commit()` nothing is saved; on error call `db.session.rollback()`.
- `db.create_all()` creates missing tables only; it never alters existing ones. Use migrations.
- Always push an app context before touching `db` in scripts.
- Avoid N+1 queries: use `selectinload(User.posts)` or `joinedload` in `select(...).options(...)`.

### Flask-Migrate (Alembic)

```python
# app factory
from flask_migrate import Migrate
migrate = Migrate()                    # in extensions.py
migrate.init_app(app, db)              # in create_app
```

```bash
flask --app app db init                          # once: creates migrations/
flask --app app db migrate -m "add post table"   # autogenerate a revision script
# REVIEW the generated file in migrations/versions/ before applying
flask --app app db upgrade                       # apply
flask --app app db downgrade                     # undo one step
flask --app app db current / history             # inspect
```

Autogenerate misses some changes (table/column renames show as drop plus add; some constraint changes). Always read the script. For SQLite, add `render_as_batch=True` because SQLite cannot alter columns directly.

---

## 15. Building a REST API

Flask can return JSON directly from views. A complete minimal resource using the demo app's blueprint (verified, see test output below):

```python
# app/api.py
from flask import Blueprint, request, jsonify
from .extensions import db, csrf
from .models import Post

bp = Blueprint("api", __name__)
csrf.exempt(bp)          # token-authenticated JSON API, no cookie CSRF

@bp.get("/posts")
def list_posts():
    posts = db.session.execute(db.select(Post).order_by(Post.id)).scalars()
    return jsonify([{"id": p.id, "title": p.title} for p in posts])

@bp.post("/posts")
def create_post():
    data = request.get_json(silent=True) or {}
    if not data.get("title"):
        return jsonify(error="title required"), 422
    p = Post(title=data["title"])
    db.session.add(p)
    db.session.commit()
    return jsonify(id=p.id, title=p.title), 201

@bp.get("/posts/<int:post_id>")
def get_post(post_id):
    p = db.get_or_404(Post, post_id)
    return {"id": p.id, "title": p.title}
```

Exercise it with the test client:

```python
c = app.test_client()
r = c.post("/api/posts", json={"title": "Hi"});  print(r.status_code, r.get_json())
r = c.post("/api/posts", json={});               print(r.status_code, r.get_json())
print(c.get("/api/posts").get_json())
print(c.get("/api/posts/99").status_code)
```

Verified output:

```
201 {'id': 1, 'title': 'Hi'}
422 {'error': 'title required'}
[{'id': 1, 'title': 'Hi'}]
404
```

REST conventions to follow:

| Action | Method and path | Success status |
|---|---|---|
| List | `GET /posts` | 200 |
| Create | `POST /posts` | 201 (plus a `Location` header ideally) |
| Read | `GET /posts/5` | 200 |
| Replace | `PUT /posts/5` | 200 |
| Partial update | `PATCH /posts/5` | 200 |
| Delete | `DELETE /posts/5` | 204 with empty body |
| Validation failure | any | 422 (or 400) |

Doing validation and serialization by hand gets repetitive; the next section automates it.

Other practical points: return dicts directly (Flask serializes them); use `jsonify` for lists on older code; paginate list endpoints; version your API with a prefix like `/api/v1`.

---

## 16. flask-smorest and marshmallow

`flask-smorest` combines Flask, marshmallow schemas and OpenAPI generation: request validation, response serialization and auto-generated docs.

```bash
pip install flask-smorest
```

Verified example (flask-smorest with marshmallow 3, run with the Flask test client):

```python
from flask import Flask
from flask.views import MethodView
from flask_smorest import Api, Blueprint, abort
import marshmallow as ma

app = Flask(__name__)
app.config.update(
    API_TITLE="Demo", API_VERSION="v1", OPENAPI_VERSION="3.0.3",
    OPENAPI_URL_PREFIX="/", OPENAPI_SWAGGER_UI_PATH="/docs",
    OPENAPI_SWAGGER_UI_URL="https://cdn.jsdelivr.net/npm/swagger-ui-dist/",
)
api = Api(app)
blp = Blueprint("items", "items", url_prefix="/api/items", description="Items")

class ItemSchema(ma.Schema):
    id = ma.fields.Int(dump_only=True)                       # only in responses
    name = ma.fields.Str(required=True, validate=ma.validate.Length(min=1))
    price = ma.fields.Float(required=True)

ITEMS = {}

@blp.route("/")
class Items(MethodView):
    @blp.response(200, ItemSchema(many=True))
    def get(self):
        return list(ITEMS.values())

    @blp.arguments(ItemSchema)                               # validates JSON body, passes dict
    @blp.response(201, ItemSchema)
    def post(self, data):
        data["id"] = len(ITEMS) + 1
        ITEMS[data["id"]] = data
        return data

@blp.route("/<int:item_id>")
@blp.response(200, ItemSchema)
def one(item_id):
    if item_id not in ITEMS:
        abort(404, message="Item not found")
    return ITEMS[item_id]

api.register_blueprint(blp)
```

Calls and verified output:

```
POST {"name": "pen", "price": 1.5}  ->  201 {'id': 1, 'name': 'pen', 'price': 1.5}
POST {"price": "x"}                 ->  422 {'code': 422, 'errors': {'json': {'name': ['Missing data for required field.'], 'price': ['Not a valid number.']}}, 'status': 'Unprocessable Entity'}
GET  /api/items/9                   ->  404 {'code': 404, 'message': 'Item not found', 'status': 'Not Found'}
```

Marshmallow concepts:

| Concept | Meaning |
|---|---|
| `Schema` | Declares fields; used to validate input (`load`) and serialize output (`dump`) |
| `dump_only` / `load_only` | Field only appears in output / input (e.g. password is `load_only`) |
| `validate=` | Built-in or custom validators |
| `@validates("field")`, `@validates_schema` | Custom validation hooks |
| `flask-marshmallow` / `marshmallow-sqlalchemy` | Generate schemas from SQLAlchemy models |

`@blp.arguments(Schema, location="query")` validates query-string parameters; `@blp.paginate()` adds pagination. The OpenAPI document and Swagger UI are generated automatically from the decorators (the `OPENAPI_URL_PREFIX` setting must be set to enable them; the Swagger UI page loads its assets from the CDN URL you configure).

The docs paths in this section (`OPENAPI_URL_PREFIX="/"`, Swagger UI path and URL) follow the flask-smorest documentation but were not exercised locally; the request/response behaviour above was.

Other options for Flask APIs: Flask-RESTful (older, less maintained), `apiflask`, or plain Flask with pydantic.

---

## 17. Authentication with Flask-Login

Flask-Login manages the logged-in user in the session: `login_user`, `logout_user`, `login_required`, `current_user`. It does **not** do registration, passwords or permissions.

```bash
pip install flask-login
```

```python
# extensions.py
from flask_login import LoginManager
login_manager = LoginManager()
login_manager.login_view = "main.login"      # where @login_required redirects anonymous users
```

```python
# models.py
from flask_login import UserMixin
from werkzeug.security import generate_password_hash, check_password_hash

class User(UserMixin, db.Model):
    id = db.Column(db.Integer, primary_key=True)
    email = db.Column(db.String(120), unique=True, nullable=False)
    password_hash = db.Column(db.String(256), nullable=False)

    def set_password(self, pw):
        self.password_hash = generate_password_hash(pw)
    def check_password(self, pw):
        return check_password_hash(self.password_hash, pw)

@login_manager.user_loader
def load_user(user_id):                       # called on every request with the id from the session
    return db.session.get(User, int(user_id))
```

Views:

```python
from flask_login import login_user, logout_user, login_required, current_user

@bp.route("/login", methods=["GET", "POST"])
def login():
    form = LoginForm()
    if form.validate_on_submit():
        u = db.session.execute(db.select(User).filter_by(email=form.email.data)).scalar_one_or_none()
        if u and u.check_password(form.password.data):
            login_user(u, remember=form.remember.data)
            next_page = request.args.get("next")
            # validate next_page is a relative URL, else open-redirect vulnerability
            return redirect(next_page if next_page and next_page.startswith("/") else url_for("main.dashboard"))
        flash("Bad credentials")
    return render_template("login.html", form=form)

@bp.route("/dashboard")
@login_required
def dashboard():
    return f"hello {current_user.email}"

@bp.post("/logout")
@login_required
def logout():
    logout_user()
    return redirect(url_for("main.login"))
```

Verified behaviour with the test client:

```
GET /dashboard (anonymous)       -> 302 /login?next=%2Fdashboard
POST /login (correct creds)      -> 302 /dashboard
GET /dashboard (after login)     -> b'hello a@b.com'
```

Notes:

- `generate_password_hash(pw)` uses scrypt by default in Werkzeug 3. The macOS system Python 3.9 used for verification lacks `hashlib.scrypt`, so the demo passed `method="pbkdf2"`; on a normal Python build, the plain call works.
- Never store plain-text passwords. Never compare password hashes yourself; use `check_password_hash`.
- For role-based access write a small decorator that checks `current_user.role`.
- For APIs with tokens use JWT (`flask-jwt-extended`) instead of cookie sessions; an API consumed by a SPA on another origin typically uses tokens.
- Set `SESSION_COOKIE_SECURE=True` and `SESSION_PROTECTION = "strong"` for stricter session handling, and `login_user(..., remember=True)` creates a long-lived "remember me" cookie.

---

## 18. CORS

Browsers block JavaScript on one origin (`http://localhost:3000`) from reading responses from another (`http://localhost:5000`) unless the API sends CORS headers.

```bash
pip install flask-cors
```

```python
from flask_cors import CORS

CORS(app, resources={r"/api/*": {"origins": ["http://localhost:3000"]}},
     supports_credentials=True)                # required if the frontend sends cookies
```

Verified: a request with header `Origin: http://localhost:3000` to an `/api/...` route returned `Access-Control-Allow-Origin: http://localhost:3000`.

Details:

- Preflight: for non-simple requests (JSON content type, custom headers, PUT/DELETE) the browser first sends an `OPTIONS` request; Flask-CORS answers it.
- `origins="*"` together with `supports_credentials=True` is not allowed by browsers; list explicit origins.
- Do not use `CORS(app)` with defaults on an API that uses cookie auth.
- CORS is a browser rule, not a security measure for your server: curl and other servers ignore it.

---

## 19. Testing

Flask provides `app.test_client()` which simulates requests without running a server. Use pytest with fixtures.

```python
# tests/conftest.py
import pytest
from app import create_app
from app.extensions import db

@pytest.fixture
def app():
    app = create_app("testing")          # in-memory SQLite, CSRF off
    yield app

@pytest.fixture
def client(app):
    return app.test_client()

@pytest.fixture
def runner(app):
    return app.test_cli_runner()
```

```python
# tests/test_api.py
def test_create(client):
    r = client.post("/api/posts", json={"title": "x"})
    assert r.status_code == 201
    assert r.get_json()["title"] == "x"

def test_missing(client):
    assert client.post("/api/posts", json={}).status_code == 422
```

Verified result:

```
..                                                                       [100%]
2 passed in 0.41s
```

Run with `python -m pytest` (the `python -m` form adds the project root to `sys.path`, which fixes `ModuleNotFoundError: No module named 'app'`; the bare `pytest` command failed with a collection error in the scratch project without a `conftest.py` at the root).

Useful test-client features:

```python
client.get("/x", query_string={"page": 2}, headers={"Authorization": "Bearer t"})
client.post("/login", data={"email": "a", "password": "b"}, follow_redirects=True)
client.post("/up", data={"f": (io.BytesIO(b"abc"), "a.txt")}, content_type="multipart/form-data")

with client.session_transaction() as s:      # set session values
    s["user_id"] = 1

with client:                                 # keeps request context after the call
    client.get("/")
    assert session["visits"] == 1
```

Tips: use a fresh in-memory database per test (create the app inside the fixture); `TESTING=True` makes exceptions propagate instead of becoming 500 pages; test CLI commands with `runner.invoke(args=["create-admin", "a@b.com"])`.

---

## 20. Extensions and Hooks

### Popular extensions

| Extension | Purpose |
|---|---|
| Flask-SQLAlchemy | ORM integration |
| Flask-Migrate | Database migrations (Alembic) |
| Flask-WTF | Forms and CSRF |
| Flask-Login | Session-based auth |
| flask-jwt-extended | JWT auth for APIs |
| Flask-CORS | CORS headers |
| flask-smorest / apiflask | Schema-driven APIs with OpenAPI |
| Flask-Mail | Sending email |
| Flask-Caching | Caching (Redis, memcached) |
| Flask-Limiter | Rate limiting |
| Flask-Session | Server-side sessions |
| Flask-Admin | Auto-generated admin UI |
| Flask-SocketIO | WebSockets |
| Celery | Background jobs (not a Flask extension, but commonly used) |

The common extension protocol: create an unbound instance (`db = SQLAlchemy()`), then bind it in the factory (`db.init_app(app)`).

### Request hooks

```python
@app.before_request           # runs before every request; returning a response short-circuits
@app.after_request            # receives and returns the response
@app.teardown_request         # runs always, even on errors (cleanup)
@app.teardown_appcontext      # cleanup of app-context resources (db sessions)
@app.before_request_funcs     # advanced: per-blueprint dict
```

### Writing a tiny extension

```python
class Timer:
    def __init__(self, app=None):
        if app: self.init_app(app)
    def init_app(self, app):
        app.before_request(lambda: setattr(g, "t0", time.perf_counter()))
        app.extensions["timer"] = self
```

### Signals and logging

Flask emits signals (`request_started`, `template_rendered`) via `blinker`. Use `app.logger.info("...")`; configure `logging.basicConfig` or `dictConfig` before creating the app for structured production logs.

### Async views

`async def` views work (`pip install flask[async]`), but Flask runs each in its own event loop per request; it is not an ASGI framework. If you need high-concurrency async I/O, FastAPI is a better fit.

---

## 21. Deployment with gunicorn

The Flask dev server is single-purpose for development. Production uses a **WSGI server** behind a reverse proxy.

```
Internet -> nginx (TLS, static files, buffering) -> gunicorn (workers) -> Flask app -> database
```

```bash
pip install gunicorn
gunicorn --workers 3 --bind 0.0.0.0:8000 "app:create_app('production')"
# or with a wsgi.py exposing `app`
gunicorn -w 3 -b 127.0.0.1:8000 wsgi:app
```

Worker count rule of thumb: `2 x CPU cores + 1`. For I/O-heavy apps add threads: `--workers 3 --threads 4` (`--worker-class gthread`). gunicorn does not run on Windows (use `waitress`).

### Minimal Dockerfile

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
ENV FLASK_ENV=production
EXPOSE 8000
CMD ["gunicorn", "-w", "3", "-b", "0.0.0.0:8000", "wsgi:app"]
```

### Production checklist

- `DEBUG=False`; a strong `SECRET_KEY` from the environment.
- A real database (PostgreSQL) and run `flask db upgrade` on deploy.
- HTTPS everywhere; `SESSION_COOKIE_SECURE=True`.
- If behind a proxy, fix client IP and scheme with `werkzeug.middleware.proxy_fix.ProxyFix(app.wsgi_app, x_for=1, x_proto=1, x_host=1)`.
- Serve static files from nginx/CDN.
- Log to stdout; manage the process with systemd, Docker or a PaaS.
- Add a health-check route and set gunicorn `--timeout` and `--graceful-timeout` sensibly.

The gunicorn commands and Dockerfile were not executed in this session.

---

## 22. Flask vs FastAPI vs Django

| Aspect | Flask | FastAPI | Django |
|---|---|---|---|
| Philosophy | Micro, assemble your own | API-first, type-hint driven | Batteries included |
| Interface | WSGI (sync) | ASGI (async-native) | WSGI and ASGI |
| Validation | Manual or marshmallow/pydantic | Built in (Pydantic) | Forms / DRF serializers |
| API docs | Via extension (smorest) | Automatic OpenAPI + Swagger UI | Via drf-spectacular |
| ORM | SQLAlchemy (extension) | SQLAlchemy / SQLModel (your choice) | Django ORM (built in) |
| Admin UI | Flask-Admin (extension) | None built in | Excellent, built in |
| Auth | Flask-Login / JWT extension | OAuth2 utilities, DIY | Built in |
| Templates | Jinja2 | Jinja2 optional | Django templates |
| Best for | Small services, custom stacks, server-rendered sites | High-performance JSON APIs, microservices | Content-heavy sites, admin-driven apps, big teams |
| Learning curve | Gentle start, many decisions | Modest, needs type hints | Larger upfront |

Rules of thumb:

- A JSON API for a React/Next.js frontend with good docs and validation: FastAPI.
- A full product with users, admin, ORM, migrations, forms: Django.
- Something small or unusual, or an existing Flask codebase: Flask.

---

## Quick Cheat Sheet

```text
Run         flask --app app run --debug        flask --app app routes
Route       @app.route("/x/<int:id>", methods=["GET","POST"])    @app.get / @app.post
URL         url_for("bp.endpoint", id=1, _external=True)
Request     request.args / form / get_json() / files / headers / cookies
Response    return {"a": 1}, 201      make_response()    redirect()    abort(404)
Template    render_template("t.html", x=1)    {% extends %} {% block %} {% macro %}
Filters     |safe |tojson |default("x") |length   @app.template_filter
Static      url_for("static", filename="css/a.css")
Session     SECRET_KEY needed; session["k"]=v; session.clear()
Flash       flash("msg","cat"); get_flashed_messages(with_categories=true)
Forms       FlaskForm + validate_on_submit() + {{ form.hidden_tag() }}
CSRF        CSRFProtect(app); csrf.exempt(blueprint) for token APIs
Blueprint   bp = Blueprint("n", __name__); app.register_blueprint(bp, url_prefix="/p")
Factory     def create_app(cfg): app=Flask(__name__); ext.init_app(app); return app
Config      app.config.from_object(Class); secrets from env
Errors      @app.errorhandler(404 | Exception class)
DB          db.session.add/commit/rollback; db.session.execute(db.select(M)); db.get_or_404
Migrate     flask db init | migrate -m "msg" | upgrade | downgrade
Auth        UserMixin + user_loader + login_user + @login_required + current_user
CORS        CORS(app, resources={r"/api/*": {"origins": [...]}})
Test        app.test_client(); client.post(url, json=...); client.session_transaction()
Deploy      gunicorn -w 3 -b 0.0.0.0:8000 "app:create_app('production')"  + nginx
```

Common mistakes: file named `flask.py`; missing `SECRET_KEY`; no `hidden_tag()` in forms; using `db` outside an app context; forgetting `commit()`; `debug=True` in production; trusting the `next` redirect parameter; autogenerated migrations applied unreviewed.

---

## Practice Questions

**1. What does `Flask(__name__)` use its argument for?**

<details><summary>Answer</summary>

It tells Flask the import name of the application so it can locate resources relative to it, mainly the `templates/` and `static/` folders (and the `instance` folder). It also helps with error messages and debugging.

</details>

**2. What is the difference between `request.args`, `request.form` and `request.get_json()`?**

<details><summary>Answer</summary>

`request.args` holds query string parameters (`?a=1`), `request.form` holds form-encoded body fields (HTML form POST), and `request.get_json()` parses a JSON body (requires `Content-Type: application/json`, otherwise 415 unless `silent=True`, which returns `None`).

</details>

**3. Why use `url_for` instead of hard-coding paths?**

<details><summary>Answer</summary>

`url_for` builds URLs from endpoint names, so changing a route pattern or mounting a blueprint under a different `url_prefix` does not break links. It also escapes arguments, handles the static folder and can produce absolute URLs with `_external=True`.

</details>

**4. How does Jinja2 protect against XSS and when would you bypass it?**

<details><summary>Answer</summary>

Flask autoescapes `{{ }}` output in HTML templates, so `<b>` becomes `&lt;b&gt;`. You bypass it with `|safe` or `Markup` only for HTML you created yourself and trust. Never apply it to user-supplied content.

</details>

**5. Where is Flask's `session` stored and why is `SECRET_KEY` required?**

<details><summary>Answer</summary>

By default the session data is serialized into a cookie in the browser. It is signed (not encrypted) with `SECRET_KEY` so the client cannot tamper with it undetected. Without a key Flask raises a RuntimeError. Do not store secrets in it; use Flask-Session for server-side storage.

</details>

**6. What does `validate_on_submit()` check?**

<details><summary>Answer</summary>

That the request method is POST (or another submit method), that the form's CSRF token is valid, and that all field validators pass. It returns `True` only when all hold; otherwise errors are available in `form.errors`.

</details>

**7. Why use the application factory pattern and how do extensions fit in?**

<details><summary>Answer</summary>

It lets you create multiple app instances with different configurations (for tests, production), avoids circular imports and global state. Extensions are instantiated unbound in `extensions.py` (`db = SQLAlchemy()`) and attached inside `create_app` with `init_app(app)`.

</details>

**8. Why is `db.create_all()` not enough for evolving a production schema?**

<details><summary>Answer</summary>

It only creates tables that don't exist and never alters existing tables or columns. Flask-Migrate (Alembic) generates versioned migration scripts (`flask db migrate`, reviewed, then `flask db upgrade`) that change the schema safely and can be rolled back.

</details>

**9. What does `login_required` do for an anonymous user and how do you control it?**

<details><summary>Answer</summary>

It redirects to the URL set by `login_manager.login_view` (adding `?next=<original path>`), or returns 401 if no login view is configured. After login you should validate that `next` is a relative path before redirecting to avoid an open redirect.

</details>

**10. Why shouldn't you serve a production Flask app with `flask run`, and what do you use?**

<details><summary>Answer</summary>

The built-in server is for development only: it is not hardened, not performant under concurrency and the debugger can run arbitrary code. Use a WSGI server such as gunicorn (or waitress on Windows) with several workers behind a reverse proxy like nginx that handles TLS and static files.

</details>
