# Python Django REST Framework

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What DRF Is and Setup](#1-what-drf-is-and-setup)
2. [Serializers](#2-serializers)
3. [ModelSerializer](#3-modelserializer)
4. [Nested Serializers and Relations](#4-nested-serializers-and-relations)
5. [Serializer Validation](#5-serializer-validation)
6. [APIView](#6-apiview)
7. [Generic Views](#7-generic-views)
8. [ViewSets and Routers](#8-viewsets-and-routers)
9. [Permissions](#9-permissions)
10. [Authentication Classes](#10-authentication-classes)
11. [JWT with simplejwt](#11-jwt-with-simplejwt)
12. [Pagination](#12-pagination)
13. [Filtering, Searching and Ordering](#13-filtering-searching-and-ordering)
14. [Throttling](#14-throttling)
15. [Versioning](#15-versioning)
16. [Parsers and Renderers](#16-parsers-and-renderers)
17. [Exception Handling](#17-exception-handling)
18. [API Documentation with drf-spectacular](#18-api-documentation-with-drf-spectacular)
19. [Testing with APIClient](#19-testing-with-apiclient)
20. [Performance and the N+1 Problem](#20-performance-and-the-n1-problem)
21. [File Uploads](#21-file-uploads)
22. [CORS with django-cors-headers](#22-cors-with-django-cors-headers)
23. [Django Channels and WebSockets](#23-django-channels-and-websockets)
24. [Django Ninja and Other Options](#24-django-ninja-and-other-options)
25. [Quick Cheat Sheet](#quick-cheat-sheet)
26. [Practice Questions](#practice-questions)

---

## 1. What DRF Is and Setup

Django REST Framework (DRF) is the standard toolkit for building web APIs on top of Django. It adds what plain Django views lack for APIs: serializers (validation and conversion between models and JSON), content negotiation, authentication and permission classes, throttling, pagination, filtering, a browsable API, and ViewSets with routers that generate URLs.

```
Request -> Django middleware -> URL router -> View/ViewSet
        -> authentication -> permissions -> throttling -> (parsers) -> serializer validation
        -> your logic / ORM -> serializer -> renderer -> Response
```

Prerequisite: Django fundamentals (`21-python-django-fundamentals.md`): models, ORM, URLs, settings.

```bash
pip install djangorestframework
```

```python
# settings.py
INSTALLED_APPS = [..., "rest_framework", "library"]

REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework_simplejwt.authentication.JWTAuthentication",
        "rest_framework.authentication.SessionAuthentication",
    ],
    "DEFAULT_PERMISSION_CLASSES": ["rest_framework.permissions.IsAuthenticatedOrReadOnly"],
    "DEFAULT_PAGINATION_CLASS": "rest_framework.pagination.PageNumberPagination",
    "PAGE_SIZE": 20,
}
```

Versions: everything here was run in a scratch project on Python 3.9 with Django 4.2, DRF 3.16, djangorestframework-simplejwt 5.5, django-filter 25.1, drf-spectacular 0.30 and django-cors-headers 4.9. Newer Django versions (5.x, 6.x) need Python 3.10 or later; the DRF code is the same.

### The running example

All verified outputs below come from this small project:

```python
# library/models.py
from django.db import models
from django.conf import settings

class Author(models.Model):
    name = models.CharField(max_length=100)

class Book(models.Model):
    title = models.CharField(max_length=200)
    author = models.ForeignKey(Author, on_delete=models.CASCADE, related_name="books")
    year = models.PositiveIntegerField()
    owner = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.CASCADE, null=True, blank=True)

    class Meta:
        ordering = ["id"]          # pagination needs a deterministic order
```

---

## 2. Serializers

A serializer converts complex data (model instances, querysets) into plain Python types that can be rendered as JSON, and converts incoming data back into validated Python objects.

```python
from rest_framework import serializers

class BookSerializer(serializers.Serializer):
    id = serializers.IntegerField(read_only=True)
    title = serializers.CharField(max_length=200)
    year = serializers.IntegerField(min_value=1450)

    def create(self, validated_data):
        return Book.objects.create(**validated_data)

    def update(self, instance, validated_data):
        instance.title = validated_data.get("title", instance.title)
        instance.year = validated_data.get("year", instance.year)
        instance.save()
        return instance
```

Using it:

```python
# serialization (object -> dict)
BookSerializer(book).data                    # {'id': 1, 'title': '...', 'year': 1974}
BookSerializer(queryset, many=True).data     # list

# deserialization (dict -> validated data -> object)
s = BookSerializer(data=request.data)
s.is_valid(raise_exception=True)             # raises ValidationError -> HTTP 400
s.validated_data                             # cleaned data
s.save()                                     # calls create(); with instance= it calls update()
```

Key field options:

| Option | Meaning |
|---|---|
| `read_only=True` | Output only, ignored on input |
| `write_only=True` | Input only (passwords) |
| `required=False`, `default=` | Optional |
| `allow_null=True`, `allow_blank=True` | Accept null / empty string |
| `source="author.name"` | Read from another attribute or dotted path |
| `validators=[...]` | Extra validators |

Common field classes: `CharField`, `IntegerField`, `FloatField`, `DecimalField`, `BooleanField`, `DateTimeField`, `EmailField`, `ChoiceField`, `ListField`, `DictField`, `FileField`, `ImageField`, `SerializerMethodField`, `PrimaryKeyRelatedField`, `SlugRelatedField`, `HyperlinkedRelatedField`.

```python
class AuthorSerializer(serializers.Serializer):
    name = serializers.CharField()
    shout = serializers.SerializerMethodField()        # computed, read-only

    def get_shout(self, obj):
        return obj.name.upper()
```

Use a plain `Serializer` for non-model payloads (login bodies, search parameters, webhooks) and for fine control; use `ModelSerializer` for most CRUD.

---

## 3. ModelSerializer

`ModelSerializer` generates fields, validators and `create`/`update` from a model.

```python
class BookSerializer(serializers.ModelSerializer):
    author_name = serializers.CharField(source="author.name", read_only=True)

    class Meta:
        model = Book
        fields = ["id", "title", "author", "author_name", "year"]
```

Verified output of a serialized book:

```
{'id': 1, 'title': 'Dispossessed', 'author': 1, 'author_name': 'Le Guin', 'year': 1974}
```

The foreign key `author` is rendered as its primary key by default; `author_name` adds a readable value.

`Meta` options:

| Option | Use |
|---|---|
| `fields = [...]` | Explicit list (recommended). `"__all__"` is convenient but exposes new columns automatically |
| `exclude = [...]` | All fields except these |
| `read_only_fields = [...]` | Mark fields output only |
| `extra_kwargs = {"password": {"write_only": True}}` | Per-field options |
| `depth = 1` | Auto-nest related objects one level (read-only) |

Creating users with passwords: override `create` so the password is hashed.

```python
class UserSerializer(serializers.ModelSerializer):
    class Meta:
        model = User
        fields = ["id", "username", "email", "password"]
        extra_kwargs = {"password": {"write_only": True}}

    def create(self, validated_data):
        return User.objects.create_user(**validated_data)      # hashes the password
```

Gotcha: `ModelSerializer.create` for nested writes is not supported automatically; you must write `create()` and `update()` yourself (section 4).

---

## 4. Nested Serializers and Relations

### Nested (read) serializers

```python
class BookSerializer(serializers.ModelSerializer):
    author_name = serializers.CharField(source="author.name", read_only=True)
    class Meta:
        model = Book
        fields = ["id", "title", "author", "author_name", "year"]

class AuthorDetailSerializer(serializers.ModelSerializer):
    books = BookSerializer(many=True, read_only=True)       # name matches the related_name
    class Meta:
        model = Author
        fields = ["id", "name", "books"]
```

Verified response for `GET /api/v1/authors/1/` (truncated):

```
{"id": 1, "name": "Le Guin", "books": [{"id": 1, "title": "Dispossessed", "author": 1, "author_name": "Le Guin", "year": 1974}, {"id": 2, "title": "Ea...
```

### Relationship field styles

| Field | Output for an author on a book |
|---|---|
| `PrimaryKeyRelatedField` (default) | `1` |
| `StringRelatedField` | `str(author)` |
| `SlugRelatedField(slug_field="name")` | `"Le Guin"` |
| `HyperlinkedRelatedField(view_name="author-detail")` | `"http://.../authors/1/"` |
| Nested serializer | the whole object |

### Writable nested data

DRF refuses to guess; write `create` explicitly:

```python
class OrderSerializer(serializers.ModelSerializer):
    items = OrderItemSerializer(many=True)
    class Meta:
        model = Order
        fields = ["id", "items"]

    def create(self, validated_data):
        items = validated_data.pop("items")
        order = Order.objects.create(**validated_data)
        for item in items:
            OrderItem.objects.create(order=order, **item)
        return order
```

Wrap multi-row writes in `transaction.atomic()` so a failure does not leave half an order. Use different serializers for reading (nested) and writing (IDs); pick one in `get_serializer_class()` based on `self.action`.

### Annotated computed fields

```python
class AuthorSerializer(serializers.ModelSerializer):
    book_count = serializers.IntegerField(read_only=True)      # filled by annotate() in the queryset
    class Meta:
        model = Author
        fields = ["id", "name", "book_count"]
```

Verified output: `[{'id': 1, 'name': 'Le Guin', 'book_count': 2}, {'id': 2, 'name': 'Asimov', 'book_count': 1}]`, with the queryset `Author.objects.annotate(book_count=Count("books"))`.

---

## 5. Serializer Validation

Validation order: field-level types and options, then `validators`, then `validate_<field>`, then `validate()` for cross-field rules.

```python
class BookSerializer(serializers.ModelSerializer):
    class Meta:
        model = Book
        fields = ["id", "title", "author", "author_name", "year"]

    def validate_year(self, value):                  # one field
        if value < 1450:
            raise serializers.ValidationError("Printing did not exist yet.")
        return value

    def validate(self, data):                        # whole object
        if data.get("title", "").lower() == "untitled":
            raise serializers.ValidationError("Give it a real title.")
        return data
```

Verified responses (all HTTP 400):

```
year=1000                   -> {'year': ['Printing did not exist yet.']}
title="untitled"            -> {'non_field_errors': ['Give it a real title.']}
{"year": "abc"} (no title)  -> {'title': ['This field is required.'], 'author': ['This field is required.'], 'year': ['A valid integer is required.']}
```

Important gotcha found while testing: on a **PATCH** (partial update) fields that were not sent are absent from `data`, so `data["title"]` raises `KeyError` and gives a 500. Use `data.get("title", ...)` or fall back to `self.instance`.

Other tools:

- `UniqueValidator`, `UniqueTogetherValidator` (auto-added by `ModelSerializer` for model constraints).
- `serializer.errors` holds the error dict; with `is_valid(raise_exception=True)` DRF returns it as 400 automatically.
- `self.context["request"]` gives the request inside a serializer (e.g. `request.user`); views pass it automatically.
- `to_representation(self, instance)` customizes output; `to_internal_value` customizes input parsing.

---

## 6. APIView

`APIView` is the lowest-level class-based view. It dispatches by HTTP verb and adds authentication, permissions, throttling and content negotiation to Django's `View`.

```python
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status
from django.shortcuts import get_object_or_404

class BookList(APIView):
    def get(self, request):
        books = Book.objects.select_related("author")
        return Response(BookSerializer(books, many=True).data)

    def post(self, request):
        s = BookSerializer(data=request.data)
        s.is_valid(raise_exception=True)
        s.save(owner=request.user)
        return Response(s.data, status=status.HTTP_201_CREATED)

class BookDetail(APIView):
    def get(self, request, pk):
        return Response(BookSerializer(get_object_or_404(Book, pk=pk)).data)

    def delete(self, request, pk):
        get_object_or_404(Book, pk=pk).delete()
        return Response(status=status.HTTP_204_NO_CONTENT)
```

```python
urlpatterns = [path("books/", BookList.as_view()), path("books/<int:pk>/", BookDetail.as_view())]
```

Function-based alternative:

```python
from rest_framework.decorators import api_view, permission_classes

@api_view(["GET", "POST"])
@permission_classes([IsAuthenticated])
def book_list(request): ...
```

Key facts:

- `request.data` parses JSON, form data and multipart uniformly; `request.query_params` is the query string; `request.user` and `request.auth` come from authentication.
- Return `Response(data, status=...)`, never `JsonResponse`; DRF picks the renderer (JSON, browsable HTML) from the `Accept` header.
- APIView is the right tool for endpoints that are not plain CRUD on a model (reports, webhooks, login).
- (APIView examples in this section were not run separately; the equivalent logic was verified through ViewSets.)

---

## 7. Generic Views

Generic views combine `GenericAPIView` with mixins so CRUD needs only a queryset and a serializer.

```python
from rest_framework import generics

class BookList(generics.ListCreateAPIView):
    queryset = Book.objects.select_related("author")
    serializer_class = BookSerializer

class BookDetail(generics.RetrieveUpdateDestroyAPIView):
    queryset = Book.objects.select_related("author")
    serializer_class = BookSerializer
```

| Class | Methods |
|---|---|
| `ListAPIView` | GET list |
| `CreateAPIView` | POST |
| `RetrieveAPIView` | GET one |
| `UpdateAPIView` | PUT, PATCH |
| `DestroyAPIView` | DELETE |
| `ListCreateAPIView` | GET list, POST |
| `RetrieveUpdateDestroyAPIView` | GET, PUT, PATCH, DELETE |

Hooks to customize behaviour:

```python
class MyBooks(generics.ListCreateAPIView):
    serializer_class = BookSerializer

    def get_queryset(self):                       # per-request queryset (filter by user)
        return Book.objects.filter(owner=self.request.user)

    def perform_create(self, serializer):         # inject server-side values
        serializer.save(owner=self.request.user)
```

Lookups default to `pk`; change with `lookup_field = "slug"` (and the URL kwarg). Always define `queryset` or `get_queryset` (DRF's permission and filter classes use it).

---

## 8. ViewSets and Routers

A **ViewSet** groups related actions in one class (`list`, `create`, `retrieve`, `update`, `partial_update`, `destroy`). A **router** generates the URLs.

```python
from rest_framework import viewsets
from rest_framework.decorators import action
from rest_framework.response import Response
from rest_framework.routers import DefaultRouter

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.select_related("author")
    serializer_class = BookSerializer

    def perform_create(self, serializer):
        serializer.save(owner=self.request.user)

    @action(detail=False, methods=["get"])
    def recent(self, request, *args, **kwargs):
        qs = self.get_queryset().order_by("-year")[:1]
        return Response(self.get_serializer(qs, many=True).data)

class AuthorViewSet(viewsets.ReadOnlyModelViewSet):
    queryset = Author.objects.annotate(book_count=Count("books"))
    def get_serializer_class(self):
        return AuthorDetailSerializer if self.action == "retrieve" else AuthorSerializer

router = DefaultRouter()
router.register("books", BookViewSet)
router.register("authors", AuthorViewSet)
urlpatterns = router.urls
```

Generated routes for `books` (the `DefaultRouter` also adds an API root view and `.json` suffixes):

| URL | Method | Action |
|---|---|---|
| `/books/` | GET / POST | `list` / `create` |
| `/books/{pk}/` | GET / PUT / PATCH / DELETE | `retrieve` / `update` / `partial_update` / `destroy` |
| `/books/recent/` | GET | custom `@action(detail=False)` |
| `/books/{pk}/<name>/` | any | custom `@action(detail=True)` |

Verified: `GET /api/v1/` returned `{'books': 'http://testserver/api/v1/books/', 'authors': 'http://testserver/api/v1/authors/'}` and `GET /api/v1/books/recent/` returned the newest book.

Choosing a base class:

| Class | Use when |
|---|---|
| `ModelViewSet` | Full CRUD on a model |
| `ReadOnlyModelViewSet` | List and retrieve only |
| `GenericViewSet` + mixins | A subset (`mixins.CreateModelMixin, mixins.ListModelMixin, GenericViewSet`) |
| `ViewSet` | Fully custom actions, no queryset |

Which should you pick overall? Use ViewSets with routers for standard resources (least code), generic views when you want explicit URLs, and `APIView` for non-CRUD endpoints. `self.action` tells you which action is running and is handy in `get_serializer_class()` and `get_permissions()`.

Gotcha: with `URLPathVersioning` (section 15), extra `@action` methods receive an extra `version` keyword argument. The verified project crashed with `TypeError: recent() got an unexpected keyword argument 'version'` until the signature was changed to `def recent(self, request, *args, **kwargs)`.

---

## 9. Permissions

Permissions decide whether an authenticated (or anonymous) request may proceed. They run after authentication.

Built-in classes:

| Class | Allows |
|---|---|
| `AllowAny` | Everyone |
| `IsAuthenticated` | Logged-in users |
| `IsAuthenticatedOrReadOnly` | Anyone to read, logged-in to write |
| `IsAdminUser` | `is_staff` users |
| `DjangoModelPermissions` | Uses Django model permissions (`add_`, `change_`, `delete_`) |
| `DjangoModelPermissionsOrAnonReadOnly` | Same, anonymous may read |

Set globally in `REST_FRAMEWORK["DEFAULT_PERMISSION_CLASSES"]` and override per view with `permission_classes = [...]`. All listed classes must pass (AND). Combine with `|` and `~`: `permission_classes = [IsAdminUser | IsOwner]`.

### Custom permissions

```python
from rest_framework import permissions

class IsOwnerOrReadOnly(permissions.BasePermission):
    def has_permission(self, request, view):             # view-level check (default True)
        return True

    def has_object_permission(self, request, view, obj):  # runs on get_object() for detail routes
        if request.method in permissions.SAFE_METHODS:    # GET, HEAD, OPTIONS
            return True
        return obj.owner_id == request.user.id
```

```python
class BookViewSet(viewsets.ModelViewSet):
    permission_classes = [permissions.IsAuthenticatedOrReadOnly, IsOwnerOrReadOnly]
```

Verified behaviour:

```
Anonymous POST /api/v1/books/                 -> 401 {'detail': 'Authentication credentials were not provided.'}
Non-owner PATCH on someone else's book        -> 403 {'detail': 'You do not have permission to perform this action.'}
Owner PATCH {"year": 1999}                    -> 200, year 1999
Owner DELETE                                  -> 204
```

Notes:

- Anonymous request to a protected view returns **401** when the first authentication class supplies a `WWW-Authenticate` header (JWT does), otherwise **403**.
- `has_object_permission` is only called when the view calls `self.get_object()` (retrieve, update, destroy), not for list or create. Filter list querysets yourself for per-user data (`get_queryset`).
- Hiding existence: filter by owner in `get_queryset` so other users get 404 instead of 403.

---

## 10. Authentication Classes

Authentication identifies the caller and sets `request.user` and `request.auth`.

| Class | Credential | Typical use |
|---|---|---|
| `SessionAuthentication` | Django session cookie (+ CSRF for unsafe methods) | Browser clients on the same site, the browsable API |
| `BasicAuthentication` | HTTP Basic header | Testing only; send over HTTPS |
| `TokenAuthentication` | `Authorization: Token <key>` (DB-stored) | Simple scripts and mobile apps |
| `JWTAuthentication` (simplejwt) | `Authorization: Bearer <jwt>` | SPAs and mobile clients, stateless |

### TokenAuthentication

```python
INSTALLED_APPS += ["rest_framework.authtoken"]
REST_FRAMEWORK["DEFAULT_AUTHENTICATION_CLASSES"] = ["rest_framework.authentication.TokenAuthentication"]
```

```python
# urls.py
from rest_framework.authtoken.views import obtain_auth_token
path("api/token-auth/", obtain_auth_token)       # POST username+password -> {"token": "..."}
```

Run `migrate` after adding `authtoken`. Clients send `Authorization: Token abc123...`. Tokens do not expire by default and are stored in the database, so you can revoke one by deleting it.

### Session authentication and CSRF

`SessionAuthentication` enforces Django's CSRF check on POST/PUT/PATCH/DELETE. A JavaScript client must send the `X-CSRFToken` header; API clients using tokens or JWT are not subject to CSRF because they do not rely on cookies.

### Custom authentication

```python
from rest_framework.authentication import BaseAuthentication
from rest_framework.exceptions import AuthenticationFailed

class ApiKeyAuth(BaseAuthentication):
    def authenticate(self, request):
        key = request.headers.get("X-API-Key")
        if not key:
            return None                              # not attempted, let the next class try
        try:
            user = ApiKey.objects.select_related("user").get(key=key).user
        except ApiKey.DoesNotExist:
            raise AuthenticationFailed("Bad API key")
        return (user, None)

    def authenticate_header(self, request):
        return "X-API-Key"                           # makes failures return 401 instead of 403
```

Classes are tried in order; the first one that returns a user wins. In tests use `client.force_authenticate(user)` to skip credentials.

---

## 11. JWT with simplejwt

JSON Web Tokens are signed tokens that carry the user id; the server needs no session storage.

```bash
pip install djangorestframework-simplejwt
```

```python
# settings.py
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": ["rest_framework_simplejwt.authentication.JWTAuthentication"],
}

from datetime import timedelta
SIMPLE_JWT = {
    "ACCESS_TOKEN_LIFETIME": timedelta(minutes=15),
    "REFRESH_TOKEN_LIFETIME": timedelta(days=7),
    "ROTATE_REFRESH_TOKENS": True,
    "BLACKLIST_AFTER_ROTATION": True,        # needs "rest_framework_simplejwt.token_blacklist" in INSTALLED_APPS
}
```

```python
# urls.py
from rest_framework_simplejwt.views import TokenObtainPairView, TokenRefreshView
path("api/token/", TokenObtainPairView.as_view()),          # POST username+password -> access + refresh
path("api/token/refresh/", TokenRefreshView.as_view()),     # POST refresh -> new access
```

Flow:

```
1. POST /api/token/          {"username": "ada", "password": "..."}  ->  {"access": "...", "refresh": "..."}
2. GET/POST /api/...         Authorization: Bearer <access>
3. access expires (15 min)   POST /api/token/refresh/ {"refresh": "..."}  ->  {"access": "..."}
```

Verified: `POST /api/token/` returned a body with the keys `['access', 'refresh']`, and using `Authorization: Bearer <access>` allowed creating a book (`201 {'id': 4, 'title': 'Lathe', 'author': 1, 'author_name': 'Le Guin', 'year': 1971}`).

Practices:

- Short access token lifetime plus refresh tokens; rotate and blacklist refresh tokens.
- Browser apps: consider storing the refresh token in an HttpOnly, Secure, SameSite cookie instead of `localStorage` (XSS can read `localStorage`).
- Custom claims: subclass `TokenObtainPairSerializer` and override `get_token`.
- JWTs cannot be revoked before expiry unless you blacklist; keep lifetimes short.
- Alternatives that bundle registration, password reset and social login: `dj-rest-auth`, `djoser`.

---

## 12. Pagination

Always paginate list endpoints. Set a default globally:

```python
REST_FRAMEWORK = {
    "DEFAULT_PAGINATION_CLASS": "rest_framework.pagination.PageNumberPagination",
    "PAGE_SIZE": 20,
}
```

Verified response shape with `PAGE_SIZE = 2` and three books (`GET /api/v1/books/`):

```
count 3, next 'http://testserver/api/v1/books/?page=2', results: ['Dispossessed', 'Earthsea']
```

The JSON envelope is `{"count": 3, "next": "...?page=2", "previous": null, "results": [...]}`.

### The three built-in styles

| Class | Query parameters | Notes |
|---|---|---|
| `PageNumberPagination` | `?page=2` (and `page_size` if enabled) | Simple, supports "page N of M" UIs |
| `LimitOffsetPagination` | `?limit=20&offset=40` | Flexible |
| `CursorPagination` | `?cursor=...` | Opaque cursor, stable under inserts, fast on big tables; needs an indexed ordering field |

### Custom pagination class

```python
from rest_framework.pagination import PageNumberPagination

class StandardPagination(PageNumberPagination):
    page_size = 20
    page_size_query_param = "page_size"      # client may ask for ?page_size=50
    max_page_size = 100                      # but never more than this

class BookViewSet(viewsets.ModelViewSet):
    pagination_class = StandardPagination    # or None to disable on one view
```

Gotchas: an unordered queryset produces inconsistent pages (DRF warns `UnorderedObjectListWarning`), so set `Meta.ordering` or `order_by`; `count` runs an extra `COUNT(*)` query (the verified list took exactly two queries: count plus select); `CursorPagination` has no total count.

---

## 13. Filtering, Searching and Ordering

DRF filter backends refine the queryset from query parameters. The `django-filter` package adds field filtering.

```bash
pip install django-filter
```

```python
INSTALLED_APPS += ["django_filters"]
REST_FRAMEWORK = {
    "DEFAULT_FILTER_BACKENDS": [
        "django_filters.rest_framework.DjangoFilterBackend",
        "rest_framework.filters.SearchFilter",
        "rest_framework.filters.OrderingFilter",
    ],
}
```

```python
# library/filters.py
import django_filters
from .models import Book

class BookFilter(django_filters.FilterSet):
    year_min = django_filters.NumberFilter(field_name="year", lookup_expr="gte")
    class Meta:
        model = Book
        fields = ["author", "year_min"]
```

```python
class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.select_related("author")
    serializer_class = BookSerializer
    filterset_class = BookFilter
    search_fields = ["title", "author__name"]          # ?search=asimov  (icontains OR across fields)
    ordering_fields = ["year", "title"]                # ?ordering=-year
    ordering = ["id"]                                  # default
```

Verified results on three books (Dispossessed 1974 and Earthsea 1968 by Le Guin, Foundation 1951 by Asimov):

```
GET /books/?author=1&year_min=1970   -> ['Dispossessed']
GET /books/?search=asimov            -> ['Foundation']
GET /books/?ordering=-year           -> years [1974, 1968]   (first page of two items)
```

Quick filtering without a FilterSet: `filterset_fields = ["author", "year"]` (exact matches only).

Filtering by the current user or tenant does not belong in query parameters; do it in `get_queryset()`:

```python
def get_queryset(self):
    return super().get_queryset().filter(owner=self.request.user)
```

SearchFilter prefixes: `^` startswith, `=` exact, `@` full-text (PostgreSQL), `$` regex, e.g. `search_fields = ["=email", "^name"]`. For serious search use PostgreSQL full-text search (`django.contrib.postgres`) or an engine like Elasticsearch/OpenSearch.

---

## 14. Throttling

Throttles rate-limit requests per user, IP or scope.

```python
REST_FRAMEWORK = {
    "DEFAULT_THROTTLE_CLASSES": [
        "rest_framework.throttling.AnonRateThrottle",
        "rest_framework.throttling.UserRateThrottle",
    ],
    "DEFAULT_THROTTLE_RATES": {"anon": "100/day", "user": "1000/day", "burst": "3/min"},
}
```

Rates use `number/period` with periods `second`, `minute`, `hour`, `day`.

Custom scope for a specific view:

```python
from rest_framework.throttling import AnonRateThrottle

class BurstThrottle(AnonRateThrottle):
    scope = "burst"                              # rate comes from DEFAULT_THROTTLE_RATES["burst"]

class AuthorViewSet(viewsets.ReadOnlyModelViewSet):
    def get_throttles(self):
        return [BurstThrottle()] if self.action == "list" else []
```

Verified with a rate of `3/min`: five consecutive anonymous requests returned status codes `[200, 200, 200, 429, 429]`. A 429 response includes a `Retry-After` header.

Notes: throttle state lives in Django's cache, so use a shared cache (Redis) in production; the default per-process `LocMemCache` gives each worker its own counter. Behind a proxy configure `NUM_PROXIES` or `X-Forwarded-For` handling, otherwise all users share the proxy's IP. Throttling is not security against determined attackers; add rate limits at the gateway too. Clear the cache between tests (`cache.clear()`).

---

## 15. Versioning

Versioning lets you evolve the API without breaking clients.

```python
REST_FRAMEWORK = {
    "DEFAULT_VERSIONING_CLASS": "rest_framework.versioning.URLPathVersioning",
    "ALLOWED_VERSIONS": ["v1", "v2"],
    "DEFAULT_VERSION": "v1",
}
```

```python
urlpatterns = [path("api/<version>/", include("library.urls"))]      # the kwarg must be named "version"
```

```python
class BookViewSet(viewsets.ModelViewSet):
    def get_serializer_class(self):
        if self.request.version == "v2":
            return BookSerializerV2
        return BookSerializer
```

Verified: with `ALLOWED_VERSIONS = ["v1"]`, `GET /api/v9/books/` returned `404`, and `GET /api/v1/books/` worked.

| Scheme | Example |
|---|---|
| `URLPathVersioning` | `/api/v1/books/` (most common, easiest to cache and debug) |
| `NamespaceVersioning` | URL namespaces per version |
| `AcceptHeaderVersioning` | `Accept: application/json; version=1.0` |
| `QueryParameterVersioning` | `?version=1.0` |
| `HostNameVersioning` | `v1.api.example.com` |

Keep old versions alive until clients migrate; share code between versions with subclassed serializers. Remember the `**kwargs` gotcha for `@action` methods under URL versioning (section 8).

---

## 16. Parsers and Renderers

**Parsers** decode request bodies into `request.data`; **renderers** encode responses. DRF chooses them by `Content-Type` and `Accept` headers (content negotiation).

```python
REST_FRAMEWORK = {
    "DEFAULT_PARSER_CLASSES": [
        "rest_framework.parsers.JSONParser",
        "rest_framework.parsers.FormParser",
        "rest_framework.parsers.MultiPartParser",
    ],
    "DEFAULT_RENDERER_CLASSES": [
        "rest_framework.renderers.JSONRenderer",
        "rest_framework.renderers.BrowsableAPIRenderer",       # HTML UI; remove in production if you prefer
    ],
}
```

Per view:

```python
from rest_framework.parsers import MultiPartParser, FormParser, JSONParser
from rest_framework.renderers import JSONRenderer

class UploadView(APIView):
    parser_classes = [MultiPartParser, FormParser]

class ReportView(APIView):
    renderer_classes = [JSONRenderer]
```

| Parser | Content type |
|---|---|
| `JSONParser` | `application/json` |
| `FormParser` | `application/x-www-form-urlencoded` |
| `MultiPartParser` | `multipart/form-data` (files) |
| `FileUploadParser` | raw file body |

A custom renderer (CSV, XML, a response envelope) subclasses `BaseRenderer` with `media_type`, `format` and `render(self, data, accepted_media_type, renderer_context)`. The browsable API at any endpoint (when `BrowsableAPIRenderer` is enabled and you open the URL in a browser) is a handy testing UI.

Gotcha: sending a body with the wrong `Content-Type` yields `415 Unsupported Media Type`; a `Content-Type: application/json` request with invalid JSON yields `400`.

---

## 17. Exception Handling

DRF converts exceptions into responses. Raise these from views and serializers:

| Exception | Status |
|---|---|
| `ValidationError` | 400 |
| `AuthenticationFailed`, `NotAuthenticated` | 401 (or 403) |
| `PermissionDenied` | 403 |
| `NotFound` (and Django's `Http404`) | 404 |
| `MethodNotAllowed` | 405 |
| `Throttled` | 429 |
| `APIException` subclass | custom |

Default bodies look like `{"detail": "Not found."}` or, for validation, `{"field": ["message"]}`.

### Custom exceptions

```python
from rest_framework.exceptions import APIException

class PaymentRequired(APIException):
    status_code = 402
    default_detail = "Payment required."
    default_code = "payment_required"
```

### Custom exception handler (consistent error format)

```python
# library/exceptions.py
from rest_framework.views import exception_handler

def custom_exception_handler(exc, context):
    response = exception_handler(exc, context)            # DRF's default; None for unhandled exceptions
    if response is not None:
        response.data = {"error": {"status": response.status_code, "details": response.data}}
    return response

# settings.py
REST_FRAMEWORK = {"EXCEPTION_HANDLER": "library.exceptions.custom_exception_handler"}
```

Unhandled exceptions (anything not an `APIException`) propagate as Django 500 errors; log them (Sentry or Python logging). Don't leak stack traces: keep `DEBUG=False` in production. (The custom handler shown was not run in this session; the default error bodies were.)

---

## 18. API Documentation with drf-spectacular

drf-spectacular generates an OpenAPI 3 schema from serializers, views and filters.

```bash
pip install drf-spectacular
```

```python
INSTALLED_APPS += ["drf_spectacular"]
REST_FRAMEWORK["DEFAULT_SCHEMA_CLASS"] = "drf_spectacular.openapi.AutoSchema"
SPECTACULAR_SETTINGS = {"TITLE": "Library API", "VERSION": "1.0.0", "DESCRIPTION": "..."}
```

```python
from drf_spectacular.views import SpectacularAPIView, SpectacularSwaggerView, SpectacularRedocView

urlpatterns = [
    path("api/schema/", SpectacularAPIView.as_view(), name="schema"),
    path("api/docs/", SpectacularSwaggerView.as_view(url_name="schema")),
    path("api/redoc/", SpectacularRedocView.as_view(url_name="schema")),
]
```

Verified: `GET /api/schema/?format=json` returned 200 with `info.title == "Library API"` and the paths listed (`/api/schema/`, `/api/token/`, `/api/token/refresh/`, plus the router paths). Export a file with `python manage.py spectacular --file schema.yml`.

Improving the schema:

```python
from drf_spectacular.utils import extend_schema, OpenApiParameter, OpenApiExample

class BookViewSet(viewsets.ModelViewSet):
    @extend_schema(
        summary="Books published after a year",
        parameters=[OpenApiParameter("year_min", int, description="Earliest year")],
        responses={200: BookSerializer(many=True)},
    )
    def list(self, request, *args, **kwargs):
        return super().list(request, *args, **kwargs)
```

Use `@extend_schema_field(...)` for `SerializerMethodField` return types (otherwise spectacular warns and guesses string). Run `manage.py spectacular --validate` in CI to catch warnings. The Swagger UI page itself loads assets from a CDN by default; that part was not opened in a browser here. Schemas let frontends generate typed clients (for example with `openapi-typescript`).

---

## 19. Testing with APIClient

DRF's `APIClient` extends Django's test client with authentication helpers and `format="json"`.

```python
from django.test import TestCase
from django.core.cache import cache
from django.contrib.auth.models import User
from rest_framework.test import APIClient

class BookAPITests(TestCase):
    @classmethod
    def setUpTestData(cls):
        cls.u1 = User.objects.create_user("ada", password="pw12345!")
        cls.u2 = User.objects.create_user("bob", password="pw12345!")
        cls.a1 = Author.objects.create(name="Le Guin")
        cls.book = Book.objects.create(title="Earthsea", author=cls.a1, year=1968, owner=cls.u1)

    def setUp(self):
        self.client = APIClient()
        cache.clear()                                   # reset throttle counters

    def test_anonymous_cannot_write(self):
        r = self.client.post("/api/v1/books/", {"title": "X", "author": self.a1.pk, "year": 2000}, format="json")
        self.assertEqual(r.status_code, 401)

    def test_owner_can_patch_but_other_cannot(self):
        url = f"/api/v1/books/{self.book.pk}/"
        self.client.force_authenticate(self.u2)
        self.assertEqual(self.client.patch(url, {"year": 1999}, format="json").status_code, 403)
        self.client.force_authenticate(self.u1)
        self.assertEqual(self.client.patch(url, {"year": 1999}, format="json").status_code, 200)

    def test_jwt_login(self):
        r = self.client.post("/api/token/", {"username": "ada", "password": "pw12345!"}, format="json")
        self.client.credentials(HTTP_AUTHORIZATION="Bearer " + r.json()["access"])
        ...
```

The verified suite of eleven such tests passed (`Ran 11 tests ... OK`) and produced all outputs quoted in this note.

Reference:

| Helper | Purpose |
|---|---|
| `client.get(url, {"q": "x"})` | Query string |
| `client.post(url, data, format="json")` | JSON body (`format="multipart"` for files) |
| `client.force_authenticate(user)` | Bypass credentials (`None` to log out) |
| `client.credentials(HTTP_AUTHORIZATION="Bearer ...")` | Set a header for all requests |
| `APIRequestFactory` | Build requests for calling a view directly |
| `response.json()` / `response.data` | Parsed JSON / the data before rendering |

With pytest: `pip install pytest-django`, use fixtures that return an `APIClient`, and `factory_boy` for data. Test permissions (anonymous, other user, owner), validation errors, pagination and query counts (`assertNumQueries`).

---

## 20. Performance and the N+1 Problem

The biggest DRF performance problem is the N+1 query pattern: a serializer touches a related object for every row.

```python
class BookSerializer(serializers.ModelSerializer):
    author_name = serializers.CharField(source="author.name", read_only=True)   # reads book.author for each book
```

If the queryset is `Book.objects.all()`, listing 20 books runs 1 + 20 queries. Fix it in the view's queryset:

```python
class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.select_related("author")                 # FK / one-to-one: JOIN

class AuthorViewSet(viewsets.ReadOnlyModelViewSet):
    queryset = Author.objects.prefetch_related("books")              # reverse FK / M2M: second query
```

Verified: `GET /api/v1/books/` with `select_related("author")` executed exactly **2 queries** (the pagination `COUNT` plus one `SELECT ... JOIN`), asserted with `assertNumQueries(2)`.

Other advice:

- Compute counts and sums in the database with `annotate()` and expose them as read-only fields (as with `book_count`), not with a Python loop or `SerializerMethodField` that queries per row.
- Use `only()`/`defer()` or `values()` for wide tables, and slim list serializers (a "summary" serializer for lists, a full one for detail).
- Paginate everything; index columns used in filters and ordering.
- Use `django-debug-toolbar` or `django-silk` in development to spot slow endpoints; add `assertNumQueries` tests to prevent regressions.
- Cache expensive, rarely changing reads with Django's cache framework or HTTP caching headers.
- Use `transaction.atomic()` for multi-write endpoints; `bulk_create` for batch inserts.
- Serialization itself costs CPU on big lists; avoid returning huge lists and consider `orjson` renderers for hot paths.

---

## 21. File Uploads

Uploads arrive as `multipart/form-data`, parsed by `MultiPartParser` and exposed in `request.data` and `request.FILES`.

```python
# models.py (ImageField needs: pip install Pillow)
class Book(models.Model):
    cover = models.ImageField(upload_to="covers/%Y/%m/", blank=True)

# serializers.py
class BookCoverSerializer(serializers.ModelSerializer):
    class Meta:
        model = Book
        fields = ["id", "cover"]

# views.py
from rest_framework.decorators import action
from rest_framework.parsers import MultiPartParser, FormParser

class BookViewSet(viewsets.ModelViewSet):
    @action(detail=True, methods=["post"], parser_classes=[MultiPartParser, FormParser])
    def cover(self, request, pk=None, *args, **kwargs):
        book = self.get_object()
        s = BookCoverSerializer(book, data=request.data, partial=True, context={"request": request})
        s.is_valid(raise_exception=True)
        s.save()
        return Response(s.data)
```

```bash
curl -X POST http://localhost:8000/api/v1/books/1/cover/ \
  -H "Authorization: Bearer <token>" -F "cover=@photo.jpg"
```

```python
# settings.py
MEDIA_URL = "/media/"
MEDIA_ROOT = BASE_DIR / "media"
```

Notes:

- `ImageField` and `FileField` serializers return the file URL (absolute when the `request` is in the serializer context).
- Validate size and type yourself (`if f.size > 5 * 1024 * 1024`; check content type and extension), and set `DATA_UPLOAD_MAX_MEMORY_SIZE` / `FILE_UPLOAD_MAX_MEMORY_SIZE`.
- In tests: `client.post(url, {"cover": SimpleUploadedFile("a.jpg", b"...", content_type="image/jpeg")}, format="multipart")`.
- In production store files in object storage (S3 with `django-storages`), not on the app server's disk.
- This upload code was not executed in the scratch project.

---

## 22. CORS with django-cors-headers

When a browser frontend on another origin (for example Next.js at `http://localhost:3000`) calls your API, the API must send CORS headers.

```bash
pip install django-cors-headers
```

```python
INSTALLED_APPS += ["corsheaders"]

MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "corsheaders.middleware.CorsMiddleware",          # as high as possible, before CommonMiddleware
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    ...
]

CORS_ALLOWED_ORIGINS = ["http://localhost:3000", "https://app.example.com"]
CORS_ALLOW_CREDENTIALS = True                     # only if you use cookies
# CORS_ALLOW_ALL_ORIGINS = True                   # development only
```

Verified: a request with `Origin: http://localhost:3000` returned `Access-Control-Allow-Origin: http://localhost:3000`.

Details:

- Preflight `OPTIONS` requests for JSON/Authorization headers are answered by the middleware.
- Allow extra headers with `CORS_ALLOW_HEADERS = [*default_headers, "x-custom"]` (import `default_headers` from `corsheaders.defaults`).
- Cookie-based auth across origins additionally needs `SESSION_COOKIE_SAMESITE`/`CSRF_TRUSTED_ORIGINS` settings and the frontend sending `credentials: "include"`. JWT in the `Authorization` header avoids most of this.
- CORS is enforced by browsers only; it does not protect the API from other clients.

---

## 23. Django Channels and WebSockets

Django itself is request/response. **Channels** adds ASGI, WebSockets and background workers. Use it for chat, live notifications and dashboards; DRF stays for the REST part.

```bash
pip install channels daphne channels-redis
```

```python
# settings.py
INSTALLED_APPS = ["daphne", ..., "channels"]
ASGI_APPLICATION = "config.asgi.application"
CHANNEL_LAYERS = {
    "default": {
        "BACKEND": "channels_redis.core.RedisChannelLayer",
        "CONFIG": {"hosts": [("127.0.0.1", 6379)]},
    }
}
```

```python
# config/asgi.py
import os
from django.core.asgi import get_asgi_application
os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings")
django_asgi_app = get_asgi_application()

from channels.routing import ProtocolTypeRouter, URLRouter
from channels.auth import AuthMiddlewareStack
from library.routing import websocket_urlpatterns

application = ProtocolTypeRouter({
    "http": django_asgi_app,
    "websocket": AuthMiddlewareStack(URLRouter(websocket_urlpatterns)),
})
```

```python
# library/consumers.py
import json
from channels.generic.websocket import AsyncWebsocketConsumer

class ChatConsumer(AsyncWebsocketConsumer):
    async def connect(self):
        self.room = self.scope["url_route"]["kwargs"]["room"]
        self.group = f"chat_{self.room}"
        await self.channel_layer.group_add(self.group, self.channel_name)
        await self.accept()

    async def disconnect(self, code):
        await self.channel_layer.group_discard(self.group, self.channel_name)

    async def receive(self, text_data):
        await self.channel_layer.group_send(self.group, {"type": "chat.message", "text": text_data})

    async def chat_message(self, event):                 # "chat.message" maps to chat_message
        await self.send(text_data=json.dumps({"text": event["text"]}))
```

```python
# library/routing.py
from django.urls import re_path
from .consumers import ChatConsumer
websocket_urlpatterns = [re_path(r"ws/chat/(?P<room>\w+)/$", ChatConsumer.as_asgi())]
```

Run with an ASGI server (`daphne config.asgi:application` or `uvicorn config.asgi:application`). Notes: the channel layer (Redis) is what lets several server processes broadcast to each other; use `database_sync_to_async` when a consumer needs the ORM; browsers cannot set custom headers on WebSockets, so send tokens in the query string or a first message and authenticate in the consumer. Channels 4.3 was installed in the scratch environment, but none of this section was run.

---

## 24. Django Ninja and Other Options

DRF is the mature default, but alternatives exist:

| Tool | Idea |
|---|---|
| **Django Ninja** | FastAPI-style API on Django: type hints, Pydantic schemas, automatic OpenAPI docs, async views |
| **django-rest-framework + drf-spectacular** | Most plugins, largest community |
| **Strawberry / Graphene** | GraphQL on Django |
| **FastAPI** with SQLAlchemy | Separate async API service (see `20-python-fastapi.md`) |

Django Ninja sketch (not run here):

```python
from ninja import NinjaAPI, Schema

api = NinjaAPI()

class BookOut(Schema):
    id: int
    title: str
    year: int

@api.get("/books", response=list[BookOut])
def list_books(request, year_min: int = 0):
    return Book.objects.filter(year__gte=year_min)

# urls.py: path("api/", api.urls)
```

Choose DRF when you want the biggest ecosystem (filters, auth packages, admin integrations) and conventions teams already know; consider Ninja for smaller or type-hint-driven APIs; use a separate FastAPI service when you need heavy async I/O or want to keep the API independent from Django.

---

## Quick Cheat Sheet

```text
Setup        pip install djangorestframework ; INSTALLED_APPS += ["rest_framework"] ; REST_FRAMEWORK = {...}
Serializer   Serializer (manual) | ModelSerializer (Meta.model, Meta.fields) ; read_only write_only source
Validate     validate_<field>(v) ; validate(data) ; is_valid(raise_exception=True) -> 400 ; PATCH: use data.get()
Nested       child = Child(many=True, read_only=True) ; writable nested needs custom create()/update()
Views        APIView -> generics.ListCreateAPIView -> ViewSet/ModelViewSet (+ DefaultRouter)
Hooks        get_queryset() perform_create(serializer) get_serializer_class() get_permissions()
Extra route  @action(detail=True|False, methods=[...])   (+ *args, **kwargs when URL versioning is on)
Permissions  IsAuthenticated IsAuthenticatedOrReadOnly IsAdminUser ; BasePermission.has_object_permission
Auth         SessionAuthentication | TokenAuthentication | JWTAuthentication (simplejwt: /token/, /token/refresh/)
Status       401 no/invalid credentials, 403 forbidden, 400 validation, 404, 429 throttled
Pagination   PageNumberPagination / LimitOffsetPagination / CursorPagination ; PAGE_SIZE ; set Meta.ordering
Filtering    DjangoFilterBackend + FilterSet | SearchFilter (?search=) | OrderingFilter (?ordering=-year)
Throttle     AnonRateThrottle / UserRateThrottle / scope ; rates "100/day" ; shared cache in production
Versioning   URLPathVersioning ; request.version ; ALLOWED_VERSIONS
Docs         drf-spectacular: SpectacularAPIView + SpectacularSwaggerView ; @extend_schema
Testing      APIClient: post(url, data, format="json") ; force_authenticate(user) ; credentials(HTTP_AUTHORIZATION=...)
Perf         select_related (FK) / prefetch_related (reverse, M2M) / annotate ; assertNumQueries
Uploads      MultiPartParser + ImageField/FileField ; MEDIA_ROOT ; validate size/type
CORS         corsheaders middleware high in MIDDLEWARE ; CORS_ALLOWED_ORIGINS
Realtime     Channels: ProtocolTypeRouter + AsyncWebsocketConsumer + channels-redis
```

Common mistakes: using `data["field"]` in `validate()` (KeyError on PATCH); forgetting `select_related` so every row triggers a query; `fields = "__all__"` leaking columns; no `Meta.ordering` with pagination; confusing 401 and 403; missing `*args, **kwargs` on actions with URL versioning; forgetting to set `owner` in `perform_create`; storing JWTs in `localStorage` when XSS is a risk; expecting object-level permissions to protect list endpoints.

---

## Practice Questions

**1. What is the difference between `Serializer` and `ModelSerializer`?**

<details><summary>Answer</summary>

`Serializer` requires you to declare every field and write `create()`/`update()` yourself; it suits non-model data. `ModelSerializer` generates fields, validators (such as unique checks) and default `create()`/`update()` from the model named in `Meta`, so CRUD on a model needs only `Meta.model` and `Meta.fields`.

</details>

**2. In what order does validation run, and where do cross-field rules go?**

<details><summary>Answer</summary>

Field type and option checks and field validators first, then `validate_<field>()` methods, then `validate(self, data)` for rules involving several fields (errors appear under `non_field_errors`). Call `is_valid(raise_exception=True)` to turn errors into a 400 response automatically. In `validate()` use `data.get(...)` because partial updates (PATCH) omit fields.

</details>

**3. When would you choose APIView, generic views or ViewSets?**

<details><summary>Answer</summary>

`APIView` for custom, non-CRUD endpoints. Generic views (`ListCreateAPIView`, `RetrieveUpdateDestroyAPIView`) for explicit URLs with minimal code. ViewSets with a router for standard resources, since one class provides list/create/retrieve/update/destroy and the router generates the URLs, plus `@action` for extra routes.

</details>

**4. What is the difference between `has_permission` and `has_object_permission`?**

<details><summary>Answer</summary>

`has_permission` runs on every request to the view (before the object is fetched); `has_object_permission` runs only when the view calls `self.get_object()` (retrieve, update, destroy) and receives the object, e.g. to check `obj.owner_id == request.user.id`. It never runs for list or create, so list querysets must be filtered in `get_queryset()`.

</details>

**5. Why might DRF return 401 for one project and 403 for another when the user is not logged in?**

<details><summary>Answer</summary>

DRF returns 401 only when the first authentication class defines `authenticate_header()` (like JWT or Token, which send `WWW-Authenticate`). If the first class is `SessionAuthentication` (no such header) it returns 403. In the verified project JWT was listed first, so an anonymous POST returned 401.

</details>

**6. How does the JWT flow with simplejwt work and why use refresh tokens?**

<details><summary>Answer</summary>

The client posts credentials to `TokenObtainPairView` and receives `access` and `refresh` tokens. It sends `Authorization: Bearer <access>` on requests; the access token is short-lived so a leak is limited. When it expires the client posts the refresh token to `TokenRefreshView` for a new access token without asking for the password again. Rotation and blacklisting limit refresh token reuse.

</details>

**7. How do you fix the N+1 query problem in a DRF list endpoint?**

<details><summary>Answer</summary>

Make the view's queryset load relations up front: `select_related("author")` for foreign keys/one-to-one (a JOIN) and `prefetch_related("books")` for reverse relations and many-to-many (a second query). Use `annotate()` for counts. In the demo the book list took exactly 2 queries (COUNT plus the joined SELECT), asserted with `assertNumQueries(2)`.

</details>

**8. Why is an unordered queryset a problem with pagination?**

<details><summary>Answer</summary>

Without a deterministic `ORDER BY`, the database may return rows in different orders between page requests, so items can repeat or be skipped across pages. Set `Meta.ordering`, `.order_by()` or the view's `ordering`. DRF emits `UnorderedObjectListWarning` for this.

</details>

**9. How do you rate-limit a single endpoint differently from the rest of the API?**

<details><summary>Answer</summary>

Define a throttle subclass with its own `scope` (e.g. `scope = "burst"`), add the rate to `DEFAULT_THROTTLE_RATES["burst"]` (e.g. `"3/min"`), and attach it with `throttle_classes` or `get_throttles()` on that view/action. Over the limit, DRF returns 429 (verified: `[200, 200, 200, 429, 429]`). Use a shared cache like Redis so all workers count together.

</details>

**10. What do Django Channels add and what is the channel layer for?**

<details><summary>Answer</summary>

Channels brings ASGI, WebSocket and other long-lived protocols to Django through consumers and a `ProtocolTypeRouter`. The channel layer (usually Redis through `channels-redis`) lets different consumer instances and server processes exchange messages and broadcast to groups, which is required for chat rooms or notifications across multiple workers.

</details>
