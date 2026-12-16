# Python Django Fundamentals

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What Django Is](#1-what-django-is)
2. [Project vs App and Creating a Project](#2-project-vs-app-and-creating-a-project)
3. [Settings](#3-settings)
4. [URLs and Routing](#4-urls-and-routing)
5. [Views: Function-Based and Class-Based](#5-views-function-based-and-class-based)
6. [Templates (DTL)](#6-templates-dtl)
7. [Models and Field Types](#7-models-and-field-types)
8. [Migrations](#8-migrations)
9. [The ORM: QuerySets, Filtering and Lookups](#9-the-orm-querysets-filtering-and-lookups)
10. [Q, F, annotate and aggregate](#10-q-f-annotate-and-aggregate)
11. [Relationships, select_related and prefetch_related](#11-relationships-select_related-and-prefetch_related)
12. [Transactions, Managers and Custom QuerySets](#12-transactions-managers-and-custom-querysets)
13. [The Admin Site](#13-the-admin-site)
14. [Forms and ModelForms](#14-forms-and-modelforms)
15. [Authentication and Permissions](#15-authentication-and-permissions)
16. [Middleware](#16-middleware)
17. [Signals](#17-signals)
18. [Static and Media Files](#18-static-and-media-files)
19. [Messages Framework and Sessions](#19-messages-framework-and-sessions)
20. [Caching](#20-caching)
21. [Management Commands](#21-management-commands)
22. [Settings per Environment](#22-settings-per-environment)
23. [Testing](#23-testing)
24. [Security Settings and Deployment Check](#24-security-settings-and-deployment-check)
25. [Project Structure](#25-project-structure)
26. [Quick Cheat Sheet](#quick-cheat-sheet)
27. [Practice Questions](#practice-questions)

---

## 1. What Django Is

Django is a "batteries included" web framework. Out of the box you get an ORM, migrations, an admin interface, authentication and permissions, forms, templates, sessions, caching, internationalization, security middleware (CSRF, XSS protection, clickjacking protection), a test framework and a development server.

Django follows an **MTV** architecture (Model, Template, View), which maps onto the more common MVC like this:

| Django | MVC name | Role |
|---|---|---|
| Model | Model | Data and database access |
| Template | View | Presentation (HTML) |
| View | Controller | Logic that receives a request and returns a response |
| URLconf | Router | Maps URLs to views |

Request lifecycle:

```
Request -> WSGI/ASGI server -> middleware (in order) -> URL resolver -> view
        -> (ORM, forms, templates) -> response -> middleware (reverse order) -> client
```

Versions: the examples here were run on **Django 4.2 LTS** (the newest series that supports the locally installed Python 3.9). Django 5.x and 6.x require Python 3.10 or newer and keep these concepts the same; differences are called out where they matter. Run `python -m django --version` to check yours.

---

## 2. Project vs App and Creating a Project

A **project** is the whole website: settings, root URLs and deployment entry points. An **app** is one self-contained feature (blog, shop, accounts) with its own models, views, templates and tests. One project contains many apps, and an app can be reused in many projects.

```bash
python -m venv .venv && source .venv/bin/activate
pip install django
django-admin startproject config .        # "." puts manage.py in the current folder
python manage.py startapp shop            # creates the app package
python manage.py runserver                # http://127.0.0.1:8000
```

Generated layout (verified):

```
manage.py
config/
  __init__.py
  settings.py
  urls.py
  asgi.py
  wsgi.py
shop/
  admin.py  apps.py  models.py  tests.py  views.py  migrations/
```

Naming the project package `config` (instead of repeating the project name) avoids confusion. Remember to register the app: add `"shop"` to `INSTALLED_APPS` (or `"shop.apps.ShopConfig"`), otherwise its models are invisible to migrations and the admin.

Everyday commands:

| Command | Purpose |
|---|---|
| `runserver` | Dev server with auto-reload |
| `makemigrations` | Create migration files from model changes |
| `migrate` | Apply migrations |
| `createsuperuser` | Create an admin user |
| `shell` | Python shell with Django loaded (`pip install ipython` for a nicer one) |
| `check` | Validate the project (add `--deploy` for production checks) |
| `test` | Run tests |
| `collectstatic` | Gather static files for production |
| `dbshell`, `showmigrations`, `sqlmigrate` | Database tools |

---

## 3. Settings

`config/settings.py` is a Python module of UPPERCASE constants. The important ones:

```python
from pathlib import Path
BASE_DIR = Path(__file__).resolve().parent.parent

SECRET_KEY = "..."                 # signs sessions, tokens; must stay secret
DEBUG = True                       # never True in production
ALLOWED_HOSTS = []                 # production: ["example.com"]

INSTALLED_APPS = [
    "django.contrib.admin", "django.contrib.auth", "django.contrib.contenttypes",
    "django.contrib.sessions", "django.contrib.messages", "django.contrib.staticfiles",
    "shop",
]

MIDDLEWARE = [ ... ]               # request/response pipeline (section 16)
ROOT_URLCONF = "config.urls"
TEMPLATES = [{
    "BACKEND": "django.template.backends.django.DjangoTemplates",
    "DIRS": [BASE_DIR / "templates"],      # project-level templates
    "APP_DIRS": True,                       # also look in <app>/templates/
    "OPTIONS": {"context_processors": [ ... ]},
}]

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.sqlite3",
        "NAME": BASE_DIR / "db.sqlite3",
    }
}

AUTH_PASSWORD_VALIDATORS = [ ... ]
LANGUAGE_CODE = "en-us"
TIME_ZONE = "UTC"
USE_TZ = True                      # store aware datetimes in UTC

STATIC_URL = "static/"
STATIC_ROOT = BASE_DIR / "staticfiles"
MEDIA_URL = "media/"
MEDIA_ROOT = BASE_DIR / "media"
DEFAULT_AUTO_FIELD = "django.db.models.BigAutoField"
```

PostgreSQL (needs `pip install "psycopg[binary]"`):

```python
DATABASES = {"default": {
    "ENGINE": "django.db.backends.postgresql",
    "NAME": "mydb", "USER": "me", "PASSWORD": "...", "HOST": "localhost", "PORT": "5432",
}}
```

Reading your own settings in code: `from django.conf import settings; settings.DEBUG`. Never `import settings` directly.

---

## 4. URLs and Routing

The URLconf maps paths to views. The root file includes each app's URLs.

```python
# config/urls.py
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path("admin/", admin.site.urls),
    path("", include("shop.urls")),
]
```

```python
# shop/urls.py
from django.urls import path
from . import views

app_name = "shop"                       # namespace, used as reverse("shop:product-json", ...)
urlpatterns = [
    path("products/", views.ProductList.as_view(), name="product-list"),
    path("products/new/", views.create, name="product-new"),
    path("products/<int:pk>/json/", views.product_json, name="product-json"),
]
```

Path converters: `<int:pk>`, `<str:name>`, `<slug:slug>`, `<uuid:id>`, `<path:rest>`. For regular expressions use `re_path(r"^archive/(?P<year>[0-9]{4})/$", view)`.

### Reversing URLs

Never hard-code URLs; give routes a `name` and reverse them:

```python
from django.urls import reverse
reverse("shop:product-json", kwargs={"pk": 5})      # /products/5/json/
```

In templates: `{% url "shop:product-json" pk=5 %}`. In views: `redirect("shop:product-json", pk=5)`.

Note: if you set `app_name` in a URLconf then namespaced reversing (`"shop:..."`) is required. The demo project omitted `app_name`, so it reversed with the bare name `"product-json"`; either works, but be consistent.

URL patterns are tried in order; the first match wins. A request that matches nothing returns 404 (with a helpful list of attempted patterns when `DEBUG=True`).

---

## 5. Views: Function-Based and Class-Based

A view receives an `HttpRequest` and returns an `HttpResponse`.

### Function-based views

```python
from django.shortcuts import render, get_object_or_404, redirect
from django.http import JsonResponse
from .models import Product

def product_json(request, pk):
    p = get_object_or_404(Product, pk=pk)             # raises Http404 if missing
    return JsonResponse({"id": p.pk, "name": p.name, "price": str(p.price)})

def create(request):
    form = ProductForm(request.POST or None)
    if form.is_valid():
        p = form.save()
        return redirect("product-json", pk=p.pk)      # Post/Redirect/Get
    return render(request, "shop/form.html", {"form": form})
```

Request essentials: `request.method`, `request.GET`, `request.POST`, `request.FILES`, `request.body`, `request.headers`, `request.COOKIES`, `request.session`, `request.user`, `request.path`.

Response helpers: `HttpResponse`, `JsonResponse` (dicts; `safe=False` for lists), `HttpResponseRedirect`, `FileResponse`, `StreamingHttpResponse`, `Http404`, `HttpResponseNotFound`. Restrict methods with `@require_http_methods(["GET", "POST"])` or `@require_POST`.

Verified: `GET /products/5/json/` returned `{'id': 5, 'name': 'Kite', 'price': '2.50'}`; a missing id returned status 404.

### Class-based views (CBVs)

Classes dispatch to methods named after HTTP verbs, and the generic views remove boilerplate.

```python
from django.views import View
from django.views.generic import ListView, DetailView, CreateView, UpdateView, DeleteView, TemplateView

class Hello(View):
    def get(self, request):
        return HttpResponse("hello")

class ProductList(ListView):
    model = Product
    paginate_by = 2
    template_name = "shop/list.html"
    def get_queryset(self):
        return Product.objects.select_related("category").in_stock()
```

| Generic view | Purpose | Default template |
|---|---|---|
| `TemplateView` | Render a template | `template_name` |
| `ListView` | List of objects (`object_list`, pagination) | `<app>/<model>_list.html` |
| `DetailView` | One object by `pk` or `slug` | `<app>/<model>_detail.html` |
| `CreateView` / `UpdateView` | ModelForm create/edit | `<app>/<model>_form.html` |
| `DeleteView` | Confirm and delete | `<app>/<model>_confirm_delete.html` |

Customize through attributes (`model`, `queryset`, `form_class`, `success_url`) or methods (`get_queryset`, `get_context_data`, `form_valid`). Protect with mixins: `class V(LoginRequiredMixin, PermissionRequiredMixin, ListView)`; mixins come first.

Verified: the `ListView` above with `paginate_by = 2` split four in-stock products over two pages (rendered output is shown in the next section).

FBV or CBV? Function views are explicit and easy to read; CBVs shine for standard CRUD. Mixing both in one project is normal.

---

## 6. Templates (DTL)

Django Template Language: variables `{{ }}`, tags `{% %}`, filters `|`, comments `{# #}`. Autoescaping is on by default (XSS protection).

```django
{# shop/templates/shop/list.html #}
{% for p in object_list %}{{ p.name|upper }} ({{ p.category }}) {{ p.price }}
{% empty %}none{% endfor %}page {{ page_obj.number }}/{{ paginator.num_pages }}
```

Verified rendering of that template (page 1 and page 2 with `paginate_by = 2`):

```
BALL (Toys) 3.00
DUNE (Books) 9.99
page 1/2

EMMA (Books) 4.50
LEGO (Toys) 29.00
page 2/2
```

### Common tags and filters

| Syntax | Meaning |
|---|---|
| `{% if x %}...{% elif y %}...{% else %}...{% endif %}` | Conditions (`and`, `or`, `not`, `in`, `==`) |
| `{% for x in items %}...{% empty %}...{% endfor %}` | Loop; `forloop.counter`, `forloop.first`, `forloop.last` |
| `{% url "name" arg %}` | Reverse a URL |
| `{% static "css/a.css" %}` | Static file URL (needs `{% load static %}`) |
| `{% csrf_token %}` | Required in every POST form |
| `{% include "partial.html" with x=1 %}` | Include a fragment |
| `{% extends "base.html" %}` and `{% block name %}` | Inheritance |
| `{{ x|default:"n/a" }}`, `|length`, `|date:"Y-m-d"`, `|truncatechars:40`, `|floatformat:2`, `|safe`, `|linebreaks` | Filters |

### Inheritance

```django
{# templates/base.html #}
<!doctype html>
<title>{% block title %}Shop{% endblock %}</title>
{% block content %}{% endblock %}
```

```django
{# shop/templates/shop/list.html #}
{% extends "base.html" %}
{% block title %}Products{% endblock %}
{% block content %}...{% endblock %}
```

`{{ block.super }}` pulls in the parent's block. Put reusable project-level templates in a top-level `templates/` folder (listed in `TEMPLATES["DIRS"]`), and namespace app templates in `<app>/templates/<app>/` to avoid name clashes between apps.

### Custom template tags and filters

```python
# shop/templatetags/shop_extras.py   (folder needs __init__.py)
from django import template
register = template.Library()

@register.filter
def money(value):
    return f"${value:,.2f}"

@register.simple_tag(takes_context=True)
def active(context, name):
    return "active" if context["request"].resolver_match.url_name == name else ""
```

```django
{% load shop_extras %}
{{ p.price|money }}
```

Never call `|safe` on user input. Django templates intentionally limit logic; do heavy work in views or model methods. Django also supports Jinja2 as an alternative engine.

---

## 7. Models and Field Types

A model is a Python class describing a table. Each attribute is a column.

```python
from django.db import models

class Category(models.Model):
    name = models.CharField(max_length=50, unique=True)
    def __str__(self):
        return self.name

class Product(models.Model):
    name = models.CharField(max_length=100)
    price = models.DecimalField(max_digits=8, decimal_places=2)
    stock = models.PositiveIntegerField(default=0)
    category = models.ForeignKey(Category, on_delete=models.CASCADE, related_name="products")
    created = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ["name"]
        indexes = [models.Index(fields=["price"])]

    def __str__(self):
        return self.name
```

An `id` primary key (auto-incrementing) is added automatically unless you declare `primary_key=True` on a field.

### Field types

| Field | Stores |
|---|---|
| `CharField(max_length=)`, `TextField` | Short / long text |
| `IntegerField`, `PositiveIntegerField`, `BigIntegerField` | Integers |
| `DecimalField(max_digits, decimal_places)` | Money (never use floats for money) |
| `FloatField`, `BooleanField` | Float, bool |
| `DateField`, `DateTimeField`, `TimeField`, `DurationField` | Date/time |
| `EmailField`, `URLField`, `SlugField`, `UUIDField` | Validated text/UUID |
| `FileField`, `ImageField` (needs Pillow) | File uploads (path stored) |
| `JSONField` | JSON data |
| `ForeignKey`, `OneToOneField`, `ManyToManyField` | Relationships |

### Common field options

| Option | Meaning |
|---|---|
| `null=True` | Database allows NULL |
| `blank=True` | Validation (forms/admin) allows empty |
| `default=` | Default value (use a callable such as `timezone.now`, not `timezone.now()`) |
| `unique=True`, `db_index=True` | Constraints/indexes |
| `choices=` | Limited options (use `models.TextChoices`) |
| `validators=[...]` | Extra validators |
| `auto_now_add`, `auto_now` | Set on create / every save |
| `editable=False` | Hide from forms/admin |

For string fields, avoid `null=True`; use `blank=True` and store the empty string.

```python
class Order(models.Model):
    class Status(models.TextChoices):
        NEW = "new", "New"
        PAID = "paid", "Paid"
    status = models.CharField(max_length=10, choices=Status.choices, default=Status.NEW)
```

### on_delete

| Value | Behaviour when the referenced row is deleted |
|---|---|
| `CASCADE` | Delete this row too |
| `PROTECT` | Block with `ProtectedError` |
| `SET_NULL` | Set to NULL (needs `null=True`) |
| `SET_DEFAULT`, `SET(...)` | Set to a default |
| `DO_NOTHING` | Do nothing (database may then raise an error) |

Verified: an `Order` with `on_delete=PROTECT` on `Product` made `product.delete()` raise `ProtectedError`. Gotcha learned the hard way in testing: deleting a `Category` with `CASCADE` silently deleted all its products.

### Relationships

```python
class Author(models.Model): ...
class Book(models.Model):
    author = models.ForeignKey(Author, on_delete=models.CASCADE, related_name="books")   # many books -> one author
    tags = models.ManyToManyField("Tag", blank=True)                                    # many <-> many

class Profile(models.Model):
    user = models.OneToOneField(settings.AUTH_USER_MODEL, on_delete=models.CASCADE)      # exactly one
```

Reference the user model through `settings.AUTH_USER_MODEL`, never import `User` directly in models. A strong recommendation: define a custom user model (`class User(AbstractUser)`) at the start of every project, because changing later is painful.

### Meta options, methods and constraints

```python
class Meta:
    ordering = ["-created"]
    constraints = [models.CheckConstraint(check=models.Q(price__gte=0), name="price_non_negative")]
    unique_together / UniqueConstraint(fields=[...], name="...")
    verbose_name_plural = "categories"

def get_absolute_url(self):
    return reverse("shop:product-json", kwargs={"pk": self.pk})
```

Put business logic that concerns one object into model methods (fat models), and keep views thin. Django 5.x renamed `CheckConstraint(check=...)` to `condition=`; 4.2 uses `check=`.

---

## 8. Migrations

Migrations are version-controlled files describing schema changes.

```bash
python manage.py makemigrations shop     # generate from model changes
python manage.py migrate                 # apply (all apps)
python manage.py showmigrations
python manage.py sqlmigrate shop 0001    # print the SQL
python manage.py migrate shop 0001       # roll back to a given migration
```

Verified output from the demo project:

```
Migrations for 'shop':
  shop/migrations/0001_initial.py
    - Create model Category
    - Create model Product
    - Create model Order
    - Create index shop_produc_price_3b79b5_idx on field(s) price of model product
```

Rules and gotchas:

- Commit migration files to git. Never edit an applied migration; create a new one.
- Adding a non-null column to a table with rows needs a `default` (Django will prompt).
- Renames: Django asks if a field was renamed; answer carefully, otherwise data is dropped.
- Data migrations use `migrations.RunPython(forward, backward)` with `apps.get_model(...)`, never importing real models.
- Conflicts when two branches create migrations with the same parent: `makemigrations --merge`.
- `makemigrations --check` in CI fails if model changes lack a migration.
- Squash long histories with `squashmigrations`.

---

## 9. The ORM: QuerySets, Filtering and Lookups

Every model gets a manager `objects`. Queries build **QuerySets**, which are lazy: no SQL runs until you iterate, slice with a step, call `len`/`list`/`bool`, or call a method that returns a single value.

```python
Product.objects.all()                               # <ProductQuerySet [<Product: Ball>, ...]>
Product.objects.filter(price__lt=10)                # WHERE price < 10
Product.objects.exclude(category=books)             # WHERE NOT category_id = ...
Product.objects.get(pk=1)                           # exactly one; DoesNotExist / MultipleObjectsReturned otherwise
Product.objects.first(), .last(), .count(), .exists()
Product.objects.order_by("-price", "name")
Product.objects.values("name", "price")             # dicts
Product.objects.values_list("name", flat=True)      # flat list
Product.objects.filter(...)[:10]                    # LIMIT 10; QuerySets can be sliced
Product.objects.distinct(), .only("name"), .defer("created")
```

Verified outputs on the demo data (Dune 9.99, Emma 4.50 out of stock, Lego 29.00, Ball 3.00):

```
Product.objects.in_stock().cheaper_than(10).values_list("name", flat=True)  -> ['Ball', 'Dune']
Product.objects.filter(Q(price__lt=5) | Q(name__startswith="L"))            -> ['Ball', 'Emma', 'Lego']
Product.objects.exclude(category=a).count()                                 -> 2
```

Printing the SQL: `print(qs.query)`:

```sql
SELECT "shop_product"."id", "shop_product"."name", "shop_product"."price", "shop_product"."stock", "shop_product"."category_id", "shop_product"."created" FROM "shop_product" WHERE "shop_product"."price" > 5 ORDER BY "shop_product"."name" ASC
```

### Field lookups (double underscore)

| Lookup | SQL idea |
|---|---|
| `name__exact`, `name__iexact` | `=`, case-insensitive |
| `name__contains`, `__icontains` | `LIKE '%x%'` |
| `name__startswith`, `__endswith` | prefix / suffix |
| `price__gt`, `__gte`, `__lt`, `__lte` | comparisons |
| `id__in=[1, 2]` | `IN` |
| `price__range=(1, 10)` | `BETWEEN` |
| `deleted_at__isnull=True` | `IS NULL` |
| `created__year=2025`, `__date`, `__month` | date parts |
| `category__name="Books"` | join across a relationship |
| `products__price__gt=10` | reverse relation (from Category side) |

### Writing data

```python
p = Product(name="Kite", price=2.5, category=cat); p.save()
Product.objects.create(name="Ball", price=3, category=cat)
Product.objects.bulk_create([Product(...), Product(...)])          # one INSERT; skips save()/signals
Product.objects.filter(stock=0).update(stock=F("stock") + 1)       # one UPDATE, no instances loaded
p.delete(); Product.objects.filter(stock=0).delete()
obj, created = Product.objects.get_or_create(name="X", defaults={"price": 1, "category": cat})
obj, created = Product.objects.update_or_create(name="X", defaults={"price": 2})
```

Gotchas:

- `.filter(...)` returns a QuerySet even for one row; `.get()` raises if there is not exactly one.
- QuerySets cache results after first evaluation; re-iterating a `qs` does not re-query, but chaining a new filter does.
- `update()` and `bulk_create()` skip `save()` and signals; `auto_now` is not updated by `update()`.
- Decimal columns on SQLite come back with extra digits after arithmetic (the aggregate below returned `Decimal('171.450000000000')`); on PostgreSQL they are exact.

---

## 10. Q, F, annotate and aggregate

### Q objects (OR, NOT, complex conditions)

```python
from django.db.models import Q

Product.objects.filter(Q(price__lt=5) | Q(name__startswith="L"))      # OR
Product.objects.filter(~Q(category=books) & Q(stock__gt=0))            # NOT and AND
```

Keyword and Q arguments may be mixed, but Q objects must come first.

### F expressions (refer to other columns, do arithmetic in the database)

```python
from django.db.models import F

Product.objects.filter(stock__lt=F("reorder_level"))                   # compare two columns
Product.objects.update(price=F("price") * 1.1)                          # atomic increase, no race condition
```

Verified: `Product.objects.filter(stock=0).update(stock=F("stock") + 1)` took Emma from 0 to 1 in one UPDATE.

F-based updates avoid the read-modify-write race that `p.stock += 1; p.save()` has under concurrency.

### aggregate (one summary over the whole queryset)

```python
from django.db.models import Sum, Avg, Max, Count

Product.objects.aggregate(total=Sum(F("price") * F("stock")), top=Max("price"))
# {'total': Decimal('171.450000000000'), 'top': Decimal('29')}
```

### annotate (compute a value per row/group)

```python
Category.objects.annotate(n=Count("products"), avg=Avg("products__price")).values("name", "n", "avg")
# [{'name': 'Books', 'n': 2, 'avg': Decimal('7.24500000000000')}, {'name': 'Toys', 'n': 2, 'avg': Decimal('16')}]
```

`annotate` adds a column per object (GROUP BY under the hood) and the result can be filtered or ordered: `.annotate(n=Count("products")).filter(n__gt=1).order_by("-n")`.

Other useful tools: `Case/When` for conditional values, `Coalesce`, `Subquery/OuterRef`, `Exists`, window functions (`Window`, `RowNumber`), `Count("x", distinct=True)`, `Count("x", filter=Q(...))`.

---

## 11. Relationships, select_related and prefetch_related

Accessing a related object lazily triggers one query per row: the **N+1 problem**.

```python
for p in Product.objects.all():
    p.category.name            # 1 query for products + 1 per product
```

Two tools fix it:

| Tool | How | Use for |
|---|---|---|
| `select_related("category")` | SQL JOIN, single query | ForeignKey and OneToOne (forward direction) |
| `prefetch_related("products")` | Second query, joined in Python | ManyToMany and reverse ForeignKey |

Verified query counts on four products in two categories:

```
for p in Product.objects.all(): p.category.name                         -> N+1 queries: 5
for p in Product.objects.select_related("category"): p.category.name   -> select_related: 1
for c in Category.objects.prefetch_related("products"): list(c.products.all()) -> prefetch: 2
```

Customize prefetching:

```python
from django.db.models import Prefetch
Category.objects.prefetch_related(
    Prefetch("products", queryset=Product.objects.filter(stock__gt=0), to_attr="in_stock"))
```

Querying relationships:

```python
category.products.all()                     # reverse access via related_name
category.products.create(name="Kite", price=2)
book.tags.add(tag1, tag2); book.tags.remove(tag1); book.tags.set([tag2]); book.tags.clear()
Category.objects.filter(products__price__gt=10).distinct()
```

Tips: a join in a filter can duplicate rows, so add `.distinct()` when needed; use `Model.objects.only(...)` and `values()` to reduce columns; install `django-debug-toolbar` to see query counts in the browser; use `CaptureQueriesContext` or `assertNumQueries` in tests.

---

## 12. Transactions, Managers and Custom QuerySets

### Transactions

By default Django runs in autocommit mode: each ORM call commits itself. Group related writes so they succeed or fail together:

```python
from django.db import transaction

@transaction.atomic
def checkout(order):
    ...

with transaction.atomic():
    Product.objects.create(name="X", price=1, category=cat)
    raise RuntimeError            # everything inside is rolled back
```

Verified: after the exception the row `X` did not exist (`exists()` returned `False`).

Related tools:

- `ATOMIC_REQUESTS = True` in `DATABASES["default"]` wraps every view in a transaction.
- `transaction.on_commit(fn)` runs a callback only after the outermost transaction commits (send emails, enqueue tasks here).
- `select_for_update()` locks rows (PostgreSQL/MySQL) inside `atomic` to prevent races.
- Nested `atomic()` blocks create savepoints.
- Catching a database exception inside an `atomic` block without a nested `atomic` leaves the transaction broken.

### Managers and custom QuerySets

`Model.objects` is a `Manager`. Put reusable, chainable query logic in a custom **QuerySet** and expose it with `as_manager()`:

```python
class ProductQuerySet(models.QuerySet):
    def in_stock(self):
        return self.filter(stock__gt=0)
    def cheaper_than(self, p):
        return self.filter(price__lt=p)

class Product(models.Model):
    ...
    objects = ProductQuerySet.as_manager()
```

Because the methods live on the QuerySet, they chain: `Product.objects.in_stock().cheaper_than(10)` (verified above).

A custom Manager (subclass `models.Manager`, override `get_queryset`) changes what `objects` returns by default, for example hiding soft-deleted rows:

```python
class ActiveManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(deleted=False)

class Article(models.Model):
    deleted = models.BooleanField(default=False)
    objects = models.Manager()          # keep an unfiltered manager too
    active = ActiveManager()
```

Gotcha: the first manager declared becomes the default (`_default_manager`) used by admin and related lookups, so put the unfiltered one first.

---

## 13. The Admin Site

The admin is an auto-generated CRUD interface for your models.

```bash
python manage.py createsuperuser
# visit http://127.0.0.1:8000/admin/
```

Register and customize:

```python
# shop/admin.py
from django.contrib import admin
from .models import Category, Product, Order

@admin.register(Product)
class ProductAdmin(admin.ModelAdmin):
    list_display = ["name", "price", "stock", "category", "is_cheap"]   # columns
    list_filter = ["category"]                                           # sidebar filters
    search_fields = ["name", "category__name"]
    list_editable = ["stock"]                                            # edit in the list
    list_select_related = ["category"]                                   # avoid N+1 in the list
    ordering = ["name"]
    readonly_fields = ["created"]
    autocomplete_fields = ["category"]                                   # needs search_fields on the related admin
    date_hierarchy = "created"
    actions = ["restock"]

    @admin.display(boolean=True, description="Cheap?")
    def is_cheap(self, obj):
        return obj.price < 10

    @admin.action(description="Restock selected to 10")
    def restock(self, request, queryset):
        updated = queryset.update(stock=10)
        self.message_user(request, f"{updated} restocked")

admin.site.register(Category)
```

Inlines edit related rows on the parent's page:

```python
class OrderInline(admin.TabularInline):
    model = Order
    extra = 0

class ProductAdmin(admin.ModelAdmin):
    inlines = [OrderInline]
```

Other hooks: `fieldsets`, `get_queryset`, `has_delete_permission`, `save_model`, custom `AdminSite` titles (`admin.site.site_header = "Shop Admin"`). The admin is intended for trusted staff, not as a public customer UI. Protect it (change the URL, use strong passwords and 2FA packages).

The demo project's admin configuration passed `python manage.py check` with no issues.

---

## 14. Forms and ModelForms

A form class validates input and renders HTML fields.

```python
from django import forms

class ContactForm(forms.Form):
    email = forms.EmailField()
    message = forms.CharField(widget=forms.Textarea, max_length=500)

    def clean_message(self):                       # clean_<field>: per-field validation
        msg = self.cleaned_data["message"]
        if "spam" in msg.lower():
            raise forms.ValidationError("No spam")
        return msg

    def clean(self):                               # cross-field validation
        data = super().clean()
        ...
        return data
```

### ModelForm: a form generated from a model

```python
from .models import Product

class ProductForm(forms.ModelForm):
    class Meta:
        model = Product
        fields = ["name", "price", "stock", "category"]     # always list fields explicitly; avoid "__all__"

    def clean_price(self):
        p = self.cleaned_data["price"]
        if p <= 0:
            raise forms.ValidationError("Price must be positive")
        return p
```

The view pattern:

```python
def create(request):
    form = ProductForm(request.POST or None)
    if form.is_valid():
        p = form.save()                      # ModelForm creates/updates the row
        return redirect("product-json", pk=p.pk)
    return render(request, "shop/form.html", {"form": form})
```

Template:

```django
<form method="post" enctype="multipart/form-data">
  {% csrf_token %}
  {{ form.as_p }}                 {# or render each field: {{ form.name }} {{ form.name.errors }} #}
  <button>Save</button>
</form>
```

Verified: posting `price="-1"` re-rendered the form (status 200) containing "Price must be positive"; posting `price="2.5"` created the row and returned `302 /products/5/json/`.

Details:

- `form.is_valid()` fills `form.cleaned_data` (typed values) and `form.errors`.
- `form.save(commit=False)` returns an unsaved instance so you can set extra fields (like `owner=request.user`) before `.save()`; call `form.save_m2m()` afterwards if you used many-to-many.
- File uploads need `request.FILES` as well: `Form(request.POST, request.FILES)` and `enctype="multipart/form-data"`.
- Formsets (`modelformset_factory`, `inlineformset_factory`) edit several objects at once.
- The `{% csrf_token %}` tag is mandatory in POST forms; without it Django answers `403 CSRF verification failed`.
- Style forms with `widget=forms.TextInput(attrs={"class": "input"})` or the `django-crispy-forms` / `django-widget-tweaks` packages.

---

## 15. Authentication and Permissions

`django.contrib.auth` provides users, groups, permissions, password hashing (PBKDF2 by default), login/logout views and session integration.

### Users and login

```python
from django.contrib.auth import authenticate, login, logout, get_user_model

User = get_user_model()
user = User.objects.create_user("ada", email="ada@example.com", password="s3cret!pw")   # hashes the password

def login_view(request):
    user = authenticate(request, username=request.POST["username"], password=request.POST["password"])
    if user is not None:
        login(request, user)
        return redirect("home")
    ...

def logout_view(request):
    logout(request)
    return redirect("home")
```

Or use the built-in views with almost no code:

```python
# config/urls.py
path("accounts/", include("django.contrib.auth.urls")),      # login/, logout/, password_change/, password_reset/ ...
```

You then provide templates such as `registration/login.html`. Set `LOGIN_URL`, `LOGIN_REDIRECT_URL` and `LOGOUT_REDIRECT_URL` in settings.

### Protecting views

```python
from django.contrib.auth.decorators import login_required, permission_required, user_passes_test

@login_required                               # anonymous -> redirect to LOGIN_URL?next=...
def secret(request): ...

@permission_required("shop.change_product", raise_exception=True)    # 403 instead of redirect
def edit(request): ...
```

For class-based views: `LoginRequiredMixin`, `PermissionRequiredMixin` (`permission_required = "shop.add_product"`), `UserPassesTestMixin`.

Verified: an anonymous `GET /secret/` returned `302 /accounts/login/?next=/secret/`; after `client.force_login(user)` it returned `{'ok': True}`.

### Permissions and groups

Every model gets four default permissions: `add_`, `change_`, `delete_`, `view_` (named `app_label.codename`, e.g. `shop.change_product`).

```python
user.has_perm("shop.change_product")
user.user_permissions.add(permission)
group, _ = Group.objects.get_or_create(name="Editors")
group.permissions.add(permission); user.groups.add(group)
```

In templates: `{% if perms.shop.add_product %}` and `{{ user.is_authenticated }}`. These checks are **model-level**; object-level permissions need packages like `django-guardian` or your own code (`queryset.filter(owner=request.user)`).

### Custom user model

```python
# accounts/models.py (do this before the first migrate in any new project)
from django.contrib.auth.models import AbstractUser

class User(AbstractUser):
    phone = models.CharField(max_length=20, blank=True)

# settings.py
AUTH_USER_MODEL = "accounts.User"
```

Password handling: Django stores hashes (`pbkdf2_sha256$...`). Configure `AUTH_PASSWORD_VALIDATORS`. Use `user.set_password(...)` / `user.check_password(...)`, never assign raw text to `password`.

Third-party packages: `django-allauth` (social login, email verification), `django-otp` (2FA).

---

## 16. Middleware

Middleware is a chain of hooks around each request and response. The order in `MIDDLEWARE` matters: requests pass top to bottom, responses return bottom to top.

```python
# shop/middleware.py
import time

class TimingMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response          # called once at startup

    def __call__(self, request):
        t = time.perf_counter()
        response = self.get_response(request)     # the next middleware or the view
        response["X-Elapsed-ms"] = f"{(time.perf_counter() - t) * 1000:.1f}"
        return response
```

```python
# settings.py
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "shop.middleware.TimingMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
]
```

Verified: a test asserting the `X-Elapsed-ms` header was present on `GET /products/` passed.

Optional hooks on a middleware class: `process_view(request, view_func, args, kwargs)`, `process_exception(request, exc)`, `process_template_response`. A middleware can short-circuit by returning a response without calling `get_response`.

Ordering rules: `SessionMiddleware` must come before `AuthenticationMiddleware` (which needs `request.session`); `request.user` only exists after that. Third-party middleware like `corsheaders.middleware.CorsMiddleware` goes as high as possible (before `CommonMiddleware`), and WhiteNoise right after `SecurityMiddleware`.

---

## 17. Signals

Signals let one part of the app react to events elsewhere without direct coupling. Common built-ins: `pre_save`, `post_save`, `pre_delete`, `post_delete`, `m2m_changed`, `request_started`, `user_logged_in`.

```python
# shop/signals.py
from django.db.models.signals import post_save
from django.dispatch import receiver
from .models import Product

@receiver(post_save, sender=Product)
def product_saved(sender, instance, created, **kwargs):
    if created:
        print("new product", instance.name)
```

Signals must be imported when the app loads, so connect them in `AppConfig.ready()`:

```python
# shop/apps.py
class ShopConfig(AppConfig):
    name = "shop"
    def ready(self):
        from . import signals     # noqa: F401
```

Make sure `INSTALLED_APPS` refers to the config (`"shop"` finds it automatically in Django 3.2+ when there is exactly one `AppConfig`).

Verified: a test creating a `Product` saw the receiver append the name to a list, and the test passed.

Cautions: signals are implicit and hard to trace; prefer explicit calls or service functions for core business logic, and reserve signals for cross-app decoupling (for example creating a `Profile` after a `User` is created). `bulk_create`, `update` and `delete()` on querysets can skip or change signal behaviour. Do slow work (email) via `transaction.on_commit` plus a task queue.

---

## 18. Static and Media Files

**Static files** are your own CSS/JS/images. **Media files** are user uploads.

```python
# settings.py
STATIC_URL = "static/"
STATICFILES_DIRS = [BASE_DIR / "static"]          # extra project-level static dirs
STATIC_ROOT = BASE_DIR / "staticfiles"            # collectstatic output (production)

MEDIA_URL = "media/"
MEDIA_ROOT = BASE_DIR / "media"
```

```django
{% load static %}
<link rel="stylesheet" href="{% static 'css/site.css' %}">
<img src="{{ product.photo.url }}">
```

Each app can have `static/<app>/...`. With `DEBUG=True`, `runserver` serves static files automatically. To serve user uploads in development:

```python
# config/urls.py
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [...] + static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

Model side:

```python
class Product(models.Model):
    photo = models.ImageField(upload_to="products/%Y/%m/", blank=True)    # requires: pip install Pillow
```

Production:

```bash
python manage.py collectstatic          # copies all static files into STATIC_ROOT
```

Serve `STATIC_ROOT` through nginx, a CDN or **WhiteNoise** (`pip install whitenoise`, add `"whitenoise.middleware.WhiteNoiseMiddleware"` after `SecurityMiddleware`; use `STORAGES["staticfiles"]` with `whitenoise.storage.CompressedManifestStaticFilesStorage` for hashed, cacheable filenames). Serve media from object storage (S3 via `django-storages`) or nginx; never serve uploads with Django in production. Validate uploaded file types and sizes.

---

## 19. Messages Framework and Sessions

### Messages (one-time notifications)

```python
from django.contrib import messages

def save(request):
    ...
    messages.success(request, "Product saved.")      # also info, warning, error, debug
    return redirect("product-list")
```

```django
{% if messages %}
  {% for message in messages %}
    <div class="alert {{ message.tags }}">{{ message }}</div>
  {% endfor %}
{% endif %}
```

Messages are stored (in cookie or session) and removed after they are displayed once, which makes them ideal after a redirect. They require `django.contrib.messages` in `INSTALLED_APPS`, the messages middleware and the messages context processor (all present by default).

### Sessions

`request.session` is a per-visitor dict persisted server-side; the browser only holds a session id cookie (default name `sessionid`).

```python
def add_to_cart(request, pk):
    cart = request.session.get("cart", [])
    cart.append(pk)
    request.session["cart"] = cart               # reassign so the change is detected
    request.session.set_expiry(3600)             # seconds; 0 = until browser closes
    return redirect("cart")

request.session.flush()                           # delete all data and the cookie (logout does this)
```

| `SESSION_ENGINE` | Storage |
|---|---|
| `django.contrib.sessions.backends.db` (default) | Database table `django_session` |
| `...backends.cache` / `cached_db` | Cache (Redis) / cache with DB fallback |
| `...backends.signed_cookies` | Cookie-only, signed (limited size, client can read it) |
| `...backends.file` | Files |

Settings: `SESSION_COOKIE_AGE`, `SESSION_COOKIE_SECURE`, `SESSION_COOKIE_HTTPONLY`, `SESSION_COOKIE_SAMESITE`, `SESSION_EXPIRE_AT_BROWSER_CLOSE`. Mutating nested objects inside the session does not mark it modified; set `request.session.modified = True`. Clear stale sessions with `python manage.py clearsessions`.

---

## 20. Caching

Django's cache framework avoids repeating expensive work.

```python
# settings.py: development
CACHES = {"default": {"BACKEND": "django.core.cache.backends.locmem.LocMemCache"}}

# production with Redis (Django 4.0+ has a built-in backend; needs the redis package)
CACHES = {"default": {
    "BACKEND": "django.core.cache.backends.redis.RedisCache",
    "LOCATION": "redis://127.0.0.1:6379",
}}
```

Levels of caching:

```python
# 1. Low-level API
from django.core.cache import cache
cache.set("top_products", data, timeout=300)
data = cache.get("top_products")                 # None if missing or expired
data = cache.get_or_set("top_products", compute, 300)
cache.delete("top_products")

# 2. Per-view
from django.views.decorators.cache import cache_page
@cache_page(60 * 15)
def product_list(request): ...

# 3. Template fragment
# {% load cache %}
# {% cache 500 sidebar request.user.username %} ... {% endcache %}

# 4. Whole site via UpdateCacheMiddleware / FetchFromCacheMiddleware (rarely used)
```

Cautions: `LocMemCache` is per process, so each worker has its own copy; use Redis or Memcached across workers. Never cache per-user pages without varying on the user (`vary_on_cookie`). Invalidate or use short timeouts; define clear keys. Use `Cache-Control` headers (`cache_control` decorator) for browser/CDN caching.

---

## 21. Management Commands

Custom commands run with `python manage.py <name>`: maintenance, imports, cron jobs.

```
shop/
  management/
    __init__.py
    commands/
      __init__.py
      restock.py
```

```python
# shop/management/commands/restock.py
from django.core.management.base import BaseCommand
from shop.models import Product

class Command(BaseCommand):
    help = "Set stock for all products"

    def add_arguments(self, parser):
        parser.add_argument("amount", type=int)
        parser.add_argument("--dry-run", action="store_true")

    def handle(self, *args, **opts):
        n = Product.objects.count()
        if not opts["dry_run"]:
            Product.objects.update(stock=opts["amount"])
        self.stdout.write(self.style.SUCCESS(f"restocked {n} products"))
```

```bash
python manage.py restock 7 --dry-run
```

Verified: it ran and printed `restocked 0 products` on the empty development database. Use `self.stdout`/`self.stderr` (not `print`) so output can be captured in tests with `call_command("restock", 7, stdout=out)`; raise `CommandError("message")` to exit with a failure status. Schedule commands with cron, systemd timers, Celery beat or Kubernetes CronJobs.

---

## 22. Settings per Environment

Avoid one settings file full of `if DEBUG` branches. Two common approaches.

### Split settings package

```
config/
  settings/
    __init__.py
    base.py          # shared
    dev.py           # from .base import *; DEBUG = True
    prod.py          # from .base import *; DEBUG = False; security settings
    test.py
```

Select with `DJANGO_SETTINGS_MODULE=config.settings.prod` (set in `manage.py`, `wsgi.py`, `asgi.py` or the environment), or `python manage.py runserver --settings=config.settings.dev`.

```python
# config/settings/prod.py
from .base import *
import os

DEBUG = False
SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]
ALLOWED_HOSTS = os.environ["ALLOWED_HOSTS"].split(",")
```

### Environment variables with a helper

```python
# pip install django-environ
import environ
env = environ.Env(DEBUG=(bool, False))
environ.Env.read_env(BASE_DIR / ".env")
SECRET_KEY = env("SECRET_KEY")
DEBUG = env("DEBUG")
DATABASES = {"default": env.db("DATABASE_URL")}          # postgres://user:pass@host/db
```

Rules: no secrets in git; production `SECRET_KEY` unique and long; one codebase, config via the environment (twelve-factor); keep `.env.example` documented in the repo.

---

## 23. Testing

Django's test runner builds on `unittest` and creates a **separate test database** for each run.

```python
# shop/tests.py
from django.test import TestCase
from django.contrib.auth.models import User
from .models import Category, Product
from . import signals

class ProductTests(TestCase):
    @classmethod
    def setUpTestData(cls):                              # run once per class, wrapped in a transaction
        cls.cat = Category.objects.create(name="Books")
        cls.user = User.objects.create_user("ada", password="pw12345!")

    def test_signal_and_manager(self):
        Product.objects.create(name="Dune", price="9.99", stock=1, category=self.cat)
        self.assertIn("Dune", signals.CREATED)
        self.assertEqual(Product.objects.in_stock().count(), 1)

    def test_login_required(self):
        r = self.client.get("/secret/")
        self.assertRedirects(r, "/accounts/login/?next=/secret/", fetch_redirect_response=False)
        self.client.force_login(self.user)
        self.assertEqual(self.client.get("/secret/").json(), {"ok": True})

    def test_queries(self):
        for i in range(3):
            Product.objects.create(name=f"p{i}", price=1, stock=1, category=self.cat)
        with self.assertNumQueries(2):                   # count + select for the paginated list
            self.client.get("/products/")
```

```bash
python manage.py test                    # all tests
python manage.py test shop.tests.ProductTests.test_login_required
python manage.py test --parallel         # use multiple processes
python manage.py test --keepdb           # reuse the test database
```

Verified output:

```
Creating test database for alias 'default'...
Found 4 test(s).
System check identified no issues (0 silenced).
....
----------------------------------------------------------------------
Ran 4 tests in 0.236s

OK
Destroying test database for alias 'default'...
```

Tools and facts:

- `self.client` simulates requests (`get`, `post(data)`, `login(...)`, `force_login(user)`, `post(..., content_type="application/json")`).
- `TestCase` wraps each test in a transaction and rolls it back, which makes tests fast and isolated. Use `TransactionTestCase` only when you must test real commit behaviour.
- `override_settings`, `mail.outbox` (emails are captured in tests), `call_command`, `RequestFactory` for unit testing views, `LiveServerTestCase` for Selenium/Playwright.
- pytest users: `pip install pytest-django` and set `DJANGO_SETTINGS_MODULE` in `pytest.ini`; use `factory_boy` for test data.
- Test with `DEBUG=False` semantics; Django forces this during tests.

---

## 24. Security Settings and Deployment Check

Django ships secure defaults; production needs a few extra settings. Run:

```bash
python manage.py check --deploy
```

Verified output on the default generated project (abbreviated):

```
security.W004  SECURE_HSTS_SECONDS not set
security.W008  SECURE_SSL_REDIRECT is not True
security.W009  SECRET_KEY is auto-generated ('django-insecure-' prefix) or too short
security.W012  SESSION_COOKIE_SECURE is not True
security.W016  CSRF_COOKIE_SECURE is not True
security.W018  DEBUG is True in deployment
security.W020  ALLOWED_HOSTS is empty
System check identified 7 issues (0 silenced).
```

A production block that clears those warnings:

```python
DEBUG = False
SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]
ALLOWED_HOSTS = ["example.com", "www.example.com"]
CSRF_TRUSTED_ORIGINS = ["https://example.com"]

SECURE_SSL_REDIRECT = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
SECURE_HSTS_SECONDS = 31536000                 # start small (e.g. 3600) and increase
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")   # when behind a TLS-terminating proxy
SECURE_CONTENT_TYPE_NOSNIFF = True             # default True
X_FRAME_OPTIONS = "DENY"
```

Built-in protections and how they work:

| Threat | Defence |
|---|---|
| SQL injection | ORM parameterizes queries; never build SQL with f-strings (use `params`) |
| XSS | Template autoescaping; avoid `|safe`/`mark_safe` on user data |
| CSRF | `CsrfViewMiddleware` + `{% csrf_token %}` |
| Clickjacking | `XFrameOptionsMiddleware` |
| Host header attacks | `ALLOWED_HOSTS` |
| Weak passwords / brute force | Password validators; add rate limiting via `django-axes` or similar |

Also: keep Django and dependencies updated (security releases are frequent), serve over HTTPS only, restrict the admin, and do not expose `DEBUG` pages. Deploy with gunicorn (`gunicorn config.wsgi:application -w 3`) or uvicorn/daphne for ASGI (`config.asgi:application`) behind nginx; these commands were not run here.

---

## 25. Project Structure

A layout that scales:

```
project/
  manage.py
  config/                   # project package
    settings/ base.py dev.py prod.py
    urls.py  wsgi.py  asgi.py
  apps/                     # or top-level apps next to manage.py
    accounts/               # custom User, auth views
    shop/
      models.py             # keep models together or split into a package for big apps
      views.py  urls.py  forms.py  admin.py  signals.py  tests/
      services.py           # business logic (keeps views and models thin)
      selectors.py          # read queries
      templates/shop/
      static/shop/
      management/commands/
      migrations/
  templates/                # project-wide base.html, 404.html, 500.html
  static/
  requirements/ base.txt dev.txt prod.txt   (or pyproject.toml)
  .env.example
  Dockerfile  docker-compose.yml
```

Guidelines:

- One app per bounded feature; avoid a single huge app.
- Create `accounts` (custom user) first, before running the first migration.
- Keep views thin, models focused on data and per-object rules, and put multi-model workflows in `services.py`.
- Name URL names uniquely or namespace them with `app_name`.
- Use `AppConfig.ready()` only for signals/checks, not heavy code.
- Add tests next to each app; run `makemigrations --check` and `check --deploy` in CI.

Django versus Flask or FastAPI is covered in `19-python-flask.md`; building JSON APIs on top of Django is covered in `22-python-django-rest-framework.md`.

---

## Quick Cheat Sheet

```text
Start       django-admin startproject config . ; python manage.py startapp shop ; add app to INSTALLED_APPS
Run         runserver | makemigrations | migrate | createsuperuser | shell | test | check --deploy | collectstatic
URLs        path("p/<int:pk>/", view, name="x") ; include("app.urls") ; reverse("x", kwargs={...}) ; {% url "x" pk=1 %}
Views       def v(request): render(request, "t.html", ctx) | JsonResponse | redirect | get_object_or_404
            CBV: ListView DetailView CreateView UpdateView DeleteView + LoginRequiredMixin
Templates   {{ x|filter }} {% if %} {% for %}{% empty %} {% extends %} {% block %} {% url %} {% static %} {% csrf_token %}
Models      CharField DecimalField ForeignKey(on_delete, related_name) ManyToManyField ; null vs blank ; Meta.ordering
Migrate     makemigrations -> review -> migrate ; commit migration files ; never edit applied ones
ORM         filter exclude get order_by values values_list [:n] ; lookups __lt __icontains __in __isnull __range
            Q(a)|Q(b)  F("col")  annotate(Count/Avg)  aggregate(Sum)  update()  bulk_create()  get_or_create
N+1         select_related (FK/O2O, JOIN)   prefetch_related (M2M/reverse FK, 2nd query)
Transaction with transaction.atomic(): ... ; on_commit(fn) ; ATOMIC_REQUESTS
Manager     class QS(models.QuerySet): ... ; objects = QS.as_manager()
Admin       @admin.register(M) class A(ModelAdmin): list_display list_filter search_fields inlines actions
Forms       Form / ModelForm(Meta.model, Meta.fields) ; is_valid() ; cleaned_data ; clean_<field> ; save(commit=False)
Auth        create_user authenticate login logout @login_required @permission_required has_perm ; AUTH_USER_MODEL
Middleware  class M: __init__(get_response); __call__(request) ; order matters
Signals     @receiver(post_save, sender=M) ; connect in AppConfig.ready()
Static      STATIC_URL/ROOT + collectstatic + WhiteNoise ; MEDIA_URL/ROOT for uploads
Cache       cache.set/get/get_or_set ; @cache_page ; Redis backend
Commands    management/commands/name.py -> class Command(BaseCommand): handle()
Tests       TestCase + self.client ; setUpTestData ; assertNumQueries ; manage.py test
Security    check --deploy ; DEBUG=False ; ALLOWED_HOSTS ; SECURE_* ; SESSION/CSRF_COOKIE_SECURE
```

Common mistakes: forgetting to add the app to `INSTALLED_APPS`; missing `{% csrf_token %}`; N+1 queries from lazy relations; using `null=True` on text fields; editing applied migrations; `fields = "__all__"` on ModelForms; `DEBUG=True` or the default `SECRET_KEY` in production; importing `User` directly instead of `get_user_model()`; `CASCADE` deleting more than intended; mutating a QuerySet's cached result expectations; using floats for money.

---

## Practice Questions

**1. What is the difference between a Django project and an app?**

<details><summary>Answer</summary>

A project is the whole site configuration: settings, root URLconf, WSGI/ASGI entry points. An app is a self-contained feature (its own models, views, templates, tests) that is registered in `INSTALLED_APPS`. A project has many apps, and apps can be reused across projects.

</details>

**2. Why are QuerySets called lazy and what triggers a database query?**

<details><summary>Answer</summary>

Building a QuerySet (`filter`, `exclude`, `order_by`) only creates a description of a query. SQL runs when the QuerySet is evaluated: iterated, converted to list, sliced with a step, passed to `len()` or `bool()`, or when a terminal method like `get`, `first`, `count`, `exists`, `aggregate` is called. Results are cached on the QuerySet object after the first evaluation.

</details>

**3. What is the N+1 problem and how do `select_related` and `prefetch_related` differ?**

<details><summary>Answer</summary>

Looping over rows and touching a related object issues one query for the list plus one per row. `select_related` uses a SQL JOIN and works for ForeignKey/OneToOne (single query). `prefetch_related` runs a second query and joins in Python, working for ManyToMany and reverse foreign keys. In the demo, 4 products took 5 queries lazily, 1 with `select_related`; categories with `prefetch_related("products")` took 2.

</details>

**4. Why use `F("stock") + 1` instead of `p.stock += 1; p.save()`?**

<details><summary>Answer</summary>

`F` pushes the arithmetic into the database as a single `UPDATE ... SET stock = stock + 1`, which is atomic. The read-modify-write approach loads the value into Python first, so two concurrent requests can both read the same value and one increment is lost.

</details>

**5. How do `null=True` and `blank=True` differ?**

<details><summary>Answer</summary>

`null=True` lets the database column store NULL. `blank=True` only affects validation (forms and admin may leave the field empty). For string fields prefer `blank=True` without `null=True`, storing `""` for empty to avoid two "empty" values.

</details>

**6. Explain `on_delete=PROTECT` versus `CASCADE`.**

<details><summary>Answer</summary>

`CASCADE` deletes the referencing rows when the referenced row is deleted (deleting a `Category` deleted its products in the demo). `PROTECT` blocks the deletion with `ProtectedError` while referencing rows exist (an `Order` pointing at a `Product` prevented `product.delete()`). Others: `SET_NULL`, `SET_DEFAULT`, `DO_NOTHING`.

</details>

**7. What does `transaction.atomic()` guarantee, and what is `transaction.on_commit` for?**

<details><summary>Answer</summary>

All database writes in the block commit together or none do; an exception rolls everything back (verified: the row created before the exception did not exist afterwards). `on_commit(fn)` schedules a callback to run only after the outermost transaction commits, so side effects such as sending email or enqueueing a task never fire for a rolled-back change.

</details>

**8. Why must signals be connected in `AppConfig.ready()`, and what is a drawback of signals?**

<details><summary>Answer</summary>

Receivers only work once their module has been imported; importing them in `ready()` guarantees this happens exactly when Django finishes loading apps. The drawback is hidden control flow: behaviour happens implicitly, is hard to trace and is skipped by operations such as `bulk_create` or queryset `update()`, so core business logic is better placed in explicit service functions.

</details>

**9. How does Django protect against CSRF and what do you need in a POST form?**

<details><summary>Answer</summary>

`CsrfViewMiddleware` checks that unsafe requests (POST, PUT, PATCH, DELETE) carry a token that matches the CSRF cookie/session. In templates include `{% csrf_token %}` inside the form; for AJAX send the token in the `X-CSRFToken` header. Without the token Django returns 403. Behind HTTPS and different origins set `CSRF_TRUSTED_ORIGINS`.

</details>

**10. What does `python manage.py check --deploy` do and which settings does a production project typically need to change?**

<details><summary>Answer</summary>

It audits settings for production security issues. On a fresh project it reported seven warnings: `DEBUG=True`, empty `ALLOWED_HOSTS`, a short or auto-generated `SECRET_KEY`, missing `SECURE_SSL_REDIRECT`, `SECURE_HSTS_SECONDS`, `SESSION_COOKIE_SECURE` and `CSRF_COOKIE_SECURE`. Fix them by setting `DEBUG=False`, real hosts, a secret key from the environment, and the secure cookie/HTTPS settings.

</details>
