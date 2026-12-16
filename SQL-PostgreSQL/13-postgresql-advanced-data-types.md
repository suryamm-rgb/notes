# PostgreSQL Advanced Data Types and Extensions

### Concepts explained step by step, from the basics to advanced

---

PostgreSQL goes far beyond numbers and text: JSONB documents, arrays, enums, composite and domain types, ranges with exclusion constraints, key-value `hstore`, UUIDs, built-in full-text search, trigram fuzzy matching and a large extension ecosystem. This note shows what each is for, how to query and index it, and the traps to avoid, with attention to full-stack use (JSON APIs, search boxes, booking systems).

All examples were run on PostgreSQL 18.4 in a scratch database with the sample schema from note 00 (`customers`, `products`, `orders`, `order_items`) plus small helper tables defined where they appear. The extensions `pg_trgm`, `hstore`, `pgcrypto`, `citext`, `btree_gist` and `uuid-ossp` are available in a standard Homebrew PostgreSQL 18 and were verified. **`postgis` and `pgvector` were not installed in my environment, so anything about them is marked "unverified locally"** and comes from general documentation knowledge.

## Table of Contents

1. [JSONB Basics: Storing and Reading Documents](#1-jsonb-basics-storing-and-reading-documents)
2. [JSONB Operators and Functions](#2-jsonb-operators-and-functions)
3. [Modifying JSONB](#3-modifying-jsonb)
4. [Expanding and Building JSON](#4-expanding-and-building-json)
5. [jsonpath](#5-jsonpath)
6. [Indexing JSONB](#6-indexing-jsonb)
7. [JSONB Design Guidance](#7-jsonb-design-guidance)
8. [Arrays](#8-arrays)
9. [Enums](#9-enums)
10. [Composite Types and Domains](#10-composite-types-and-domains)
11. [Range and Multirange Types](#11-range-and-multirange-types)
12. [Exclusion Constraints](#12-exclusion-constraints)
13. [hstore and citext](#13-hstore-and-citext)
14. [UUIDs](#14-uuids)
15. [Full-Text Search: tsvector and tsquery](#15-full-text-search-tsvector-and-tsquery)
16. [Ranking, Highlighting and Search Design](#16-ranking-highlighting-and-search-design)
17. [Fuzzy Search with pg_trgm](#17-fuzzy-search-with-pg_trgm)
18. [Extensions: pgcrypto, PostGIS, pgvector and More](#18-extensions-pgcrypto-postgis-pgvector-and-more)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. JSONB Basics: Storing and Reading Documents

PostgreSQL has two JSON types:

| Type | Storage | Key order and duplicates | Indexing | Use |
|------|---------|--------------------------|----------|-----|
| `json` | exact text copy | preserved, duplicates kept | none (re-parsed on every access) | rarely; when you must preserve formatting |
| `jsonb` | parsed binary | keys sorted (shorter first), last duplicate wins | GIN, expression indexes | **default choice** |

```sql
select '{"b":1, "a":2}'::json  as j,
       '{"b":1, "a":2}'::jsonb as jb,
       '{"a":1,"a":2}'::jsonb  as dup,
       '{"a":1,"b":2}'::jsonb = '{"b":2,"a":1}'::jsonb as equal;
```

| j              | jb               | dup      | equal |
|----------------|------------------|----------|-------|
| {"b":1, "a":2} | {"a": 2, "b": 1} | {"a": 2} | t     |

Sample table used in this section:

```sql
create table events (id serial primary key, data jsonb not null);
insert into events (data) values
  ('{"type":"click","user":{"id":7,"name":"Asha"},"tags":["web","promo"],"amount":12.5}'),
  ('{"type":"purchase","user":{"id":9,"name":"Ben"},"tags":["mobile"],"amount":99,
    "items":[{"sku":"A1","qty":2},{"sku":"B2","qty":1}]}'),
  ('{"type":"click","user":{"id":7,"name":"Asha"},"tags":[],"note":null}');
```

Reading values:

```sql
select data->'user'                 as u,        -- jsonb
       data->>'type'                as t,        -- text
       data#>>'{user,name}'         as nm,       -- path, as text
       data->'tags'->>0             as first_tag,
       (data->>'amount')::numeric   as amt
from events order by id;
```

| u                         | t        | nm   | first_tag | amt  |
|---------------------------|----------|------|-----------|------|
| {"id": 7, "name": "Asha"} | click    | Asha | web       | 12.5 |
| {"id": 9, "name": "Ben"}  | purchase | Ben  | mobile    | 99   |
| {"id": 7, "name": "Asha"} | click    | Asha | (null)    |      |

Rule of thumb: `->` returns `jsonb` (to keep navigating), `->>` returns `text` (to compare or cast). A missing key returns SQL `NULL`, not an error. Arrays are zero-based (`->0`), negative indexes count from the end (`'[1,2,3]'::jsonb -> -1` is `3`).

### JSON null versus SQL NULL

```sql
select jsonb_typeof(data->'note') as type,       -- 'null'  (a JSON null value)
       data->>'note' is null      as sql_null,   -- true     (->> converts JSON null to SQL NULL)
       data ? 'note'              as has_key,    -- true     (the key exists)
       data ? 'missing'           as other       -- false
from events where id = 3;
```

| type | sql_null | has_key | other |
|------|----------|---------|-------|
| null | t        | t       | f     |

`data->'note'` is the JSON `null` value (not SQL NULL), but `data->>'note'` is SQL NULL. Be consistent about whether your API stores explicit nulls or omits keys.

## 2. JSONB Operators and Functions

| Operator | Meaning | Example |
|----------|---------|---------|
| `->` | get field / element as jsonb | `data->'user'` |
| `->>` | get as text | `data->>'type'` |
| `#>` / `#>>` | get at path (jsonb / text) | `data#>>'{user,name}'` |
| `@>` | left contains right | `data @> '{"type":"click"}'` |
| `<@` | left contained in right | |
| `?` | top-level key (or array string element) exists | `data->'tags' ? 'promo'` |
| `?\|` | any of these keys exist | `data->'tags' ?\| array['mobile','web']` |
| `?&` | all of these exist | |
| `\|\|` | concatenate / merge | `data \|\| '{"flag":true}'` |
| `-` | delete key, or array element | `data - 'tags'` |
| `#-` | delete at path | `data #- '{user,id}'` |
| `@?` / `@@` | jsonpath exists / predicate (section 5) | |

Filtering examples (results from the sample rows):

```sql
select id from events where data @> '{"type":"click"}';              -- 1, 3
select id from events where data->'tags' ? 'promo';                  -- 1
select id from events where data->'tags' ?| array['mobile','web'];   -- 1, 2
```

**Containment (`@>`) semantics** matter: `data @> '{"tags":["web"]}'` is true for row 1 (array contains `"web"`), but `data @> '{"tags":"web"}'` is **false** (a string is not an array). Containment is structural and recursive; it is also what GIN indexes accelerate (section 6).

Typing: `->>` always yields text, so numeric comparisons need a cast. `data->>'amount' > '5'` compares as text (and `'12.5' > '5'` is false!). Write `(data->>'amount')::numeric > 5`. Casting fails for rows where the value is not a number; filter or use jsonpath/`jsonb_typeof` guards.

Useful functions:

```sql
select jsonb_typeof('1'::jsonb), jsonb_typeof('"x"'::jsonb), jsonb_array_length(data->'tags') from events;
select jsonb_object_keys(data) from events where id = 1;       -- tags, type, user, amount
select jsonb_pretty('{"a":{"b":[1,2]}}');                       -- indented output for humans
select jsonb_strip_nulls(data) from events where id = 3;        -- removes keys whose value is null
```

`jsonb_object_keys` lists keys in jsonb's internal order (shorter keys first, then alphabetical: `tags, type, user, amount`), not insertion order.

## 3. Modifying JSONB

`jsonb` values are immutable; "modifying" builds a new value you assign back.

```sql
select jsonb_set(data, '{user,name}', '"Asha R."') -> 'user' from events where id = 1;
-- {"id": 7, "name": "Asha R."}

select data || '{"flag":true}' || jsonb_build_object('n', 1) from events where id = 3;
-- {"n": 1, "flag": true, "note": null, "tags": [], "type": "click", "user": {"id": 7, "name": "Asha"}}

select data - 'tags' - 'user' from events where id = 3;       -- {"note": null, "type": "click"}
select data #- '{user,id}' from events where id = 1;           -- removes user.id only
select jsonb_insert('{"a":[1,3]}', '{a,1}', '2');               -- {"a": [1, 2, 3]}
```

Update a numeric value inside a document:

```sql
update events
set data = jsonb_set(data, '{amount}', ((data->>'amount')::numeric + 1)::text::jsonb)
where id = 1 returning data->'amount';     -- 13.5
```

Important behavior:

- `jsonb_set(target, path, new_value, create_missing = true)`: the new value must be valid JSON (`'"text"'` with quotes for strings, `to_jsonb('text'::text)` is safer).
- **Every update rewrites the whole document** (new row version, possibly TOAST rewrite), even if you change one key. Documents of hundreds of KB updated frequently cause write amplification and bloat. Keep frequently updated attributes as real columns.
- `||` does a **shallow** merge: nested objects are replaced, not merged. Use `jsonb_set` for deep paths.
- In PATCH endpoints, `data || $1::jsonb` applies a partial update; `jsonb_strip_nulls` can implement "null removes the key".

Validation on write:

```sql
create table profiles (
  id    serial primary key,
  prefs jsonb not null default '{}'
        check (jsonb_typeof(prefs) = 'object' and (prefs ? 'theme' or prefs = '{}'))
);
insert into profiles (prefs) values ('{"theme":"dark"}');   -- ok
insert into profiles (prefs) values ('[1,2]');              -- ERROR: violates check constraint "profiles_prefs_check"
insert into profiles (prefs) values ('{"lang":"en"}');      -- ERROR: violates check constraint "profiles_prefs_check"
```

`CHECK` constraints give a basic schema guarantee. For full JSON Schema validation use an extension (`pg_jsonschema`, unverified locally) or validate in the application (Zod, Ajv) before inserting.

## 4. Expanding and Building JSON

Turn JSON arrays into rows with `jsonb_array_elements` in a lateral join (the standard way to join a nested array to relational data):

```sql
select e.id, i->>'sku' as sku, (i->>'qty')::int as qty
from events e, jsonb_array_elements(e.data->'items') as i;
```

| id | sku | qty |
|----|-----|-----|
| 2  | A1  | 2   |
| 2  | B2  | 1   |

Other expanders: `jsonb_each(_text)` (object to key/value rows), `jsonb_to_recordset` (array of objects to typed rows), `jsonb_populate_record`:

```sql
select * from jsonb_to_recordset('[{"a":1,"b":"x"},{"a":2,"b":"y"}]') as t(a int, b text);
select jsonb_populate_record(null::customers, '{"id": 99, "name": "Zoe", "email": "z@x.com"}');
-- (99,Zoe,z@x.com,,)
```

Building JSON in SQL is how you return nested API responses in **one query** (and avoid N+1, note 10):

```sql
select to_jsonb(c) from customers c where id = 1;
-- {"id": 1, "name": "Asha Rao", "email": "asha@example.com", "country": "India", "created_at": "2024-01-15T15:30:00+05:30"}

select jsonb_build_object(
         'id', c.id,
         'orders', (select coalesce(jsonb_agg(jsonb_build_object('id', o.id, 'total', o.total)), '[]')
                    from orders o where o.customer_id = c.id))
from customers c where c.id = 1;
-- {"id": 1, "orders": [{"id": 1, "total": 1225.50}, {"id": 2, "total": 353.99}]}
```

Aggregates: `jsonb_agg(expr)`, `jsonb_object_agg(key, value)`:

```sql
select jsonb_agg(data->>'type'), jsonb_object_agg(id, data->>'type') from events;
-- ["click", "purchase", "click"]  |  {"1": "click", "2": "purchase", "3": "click"}
```

Use `coalesce(..., '[]')` so customers without orders get an empty array rather than `null`. Note `numeric` values keep exact digits (`1225.50`), while JavaScript will parse them as floating-point `Number`; for money, send strings or integer cents. node-postgres returns `jsonb` columns already parsed into JavaScript objects.

## 5. jsonpath

`jsonpath` (SQL/JSON path language, PostgreSQL 12+) expresses queries over documents, including filters and comparisons, in one string.

```sql
select jsonb_path_query(data, '$.items[*].sku') from events where id = 2;         -- "A1", "B2"
select jsonb_path_query_array(data, '$.items[*] ? (@.qty >= 1).sku') from events where id = 2;
-- ["A1", "B2"]
select id from events where data @? '$.items[*] ? (@.qty > 1)';                    -- 2
select data @@ '$.amount > 50' from events order by id;                            -- f, t, f
select jsonb_path_exists(data, '$.user.id ? (@ == 7)') from events where id = 1;   -- t
select jsonb_path_query(data, '$.amount ? (@ > $min)', '{"min": 10}') from events where id = 1;   -- 12.5
select jsonb_path_query(data, '$.items[*] ? (@.sku like_regex "^A")') from events where id = 2;    -- {"qty": 2, "sku": "A1"}
```

Syntax cheat sheet:

| Piece | Meaning |
|-------|---------|
| `$` | the document root |
| `.key`, `[0]`, `[*]`, `.*` | member, element, all elements, all members |
| `? (condition)` | filter; `@` is the current item |
| `&&`, `\|\|`, `!` | logical operators inside filters |
| `like_regex`, `starts with` | string tests |
| `$var` | variables passed as the third argument |
| `lax` / `strict` mode | lax (default) auto-unwraps arrays and tolerates missing members |

`@?` returns whether the path yields anything; `@@` evaluates a predicate to a boolean (missing data gives NULL in lax mode). Both can use GIN indexes (`jsonb_ops` and `jsonb_path_ops`) for some patterns.

Use jsonpath when conditions on nested arrays would otherwise need `jsonb_array_elements` plus `EXISTS`. For simple equality prefer containment (`@>`), which is the best indexed form.

## 6. Indexing JSONB

Without an index, every JSONB filter is a sequential scan. Options (measured in note 09 on 100,000 rows of documents like `{"type":..., "n":..., "attrs":{"color":...}}`):

```sql
create index docs_data_gin on docs using gin (data);                   -- default jsonb_ops
create index docs_jp       on docs using gin (data jsonb_path_ops);    -- smaller, containment only
create index docs_type_idx on docs ((data->>'type'));                  -- B-tree on one key
```

| Index | Supports | Size on 100k rows |
|-------|----------|-------------------|
| GIN `jsonb_ops` | `@>`, `?`, `?\|`, `?&`, `@?`, `@@` | 6264 kB |
| GIN `jsonb_path_ops` | `@>`, `@?`, `@@` | 5784 kB |
| B-tree on `(data->>'type')` | `=`, `<`, `>`, `ORDER BY`, `LIKE 'x%'` | small |

Verified plan for `where data @> '{"attrs":{"color":"red"},"type":"a"}'`:

```
 Bitmap Heap Scan on docs (actual rows=8333.00 loops=1)
   Recheck Cond: (data @> '{"type": "a", "attrs": {"color": "red"}}'::jsonb)
   ->  Bitmap Index Scan on docs_data_gin (actual rows=8333.00 loops=1)
         Index Cond: (data @> '{"type": "a", "attrs": {"color": "red"}}'::jsonb)
```

Guidance:

- A GIN index on the whole document is the flexible default for ad hoc filtering with `@>`; it is slow to update and large. For one or two hot keys, expression B-trees are leaner and support ranges and sorting.
- Query forms must match the index: `data->>'type' = 'click'` does **not** use the GIN on `data`. Use `data @> '{"type":"click"}'` instead.
- **Generated columns** promote a key into a real, indexable column with statistics for the planner:

```sql
alter table events add column etype text generated always as (data->>'type') stored;
create index on events (etype);
select etype, count(*) from events group by 1 order by 1;      -- click 2, purchase 1
```

- Partial indexes combine well: `create index on events ((data->>'user_id')) where data ? 'user_id'`.
- The planner has no statistics for expressions inside `jsonb` unless there is an expression index or a generated column, which can lead to bad row estimates.

## 7. JSONB Design Guidance

When JSONB fits: semi-structured payloads (webhooks, event logs, user preferences, feature flags), sparse optional attributes (product specifications, note 08), data copied wholesale from an external API, and prototyping.

When it does not:

- Data you **join, aggregate, constrain or update often**: use columns. Foreign keys do not work inside JSON.
- Very large documents updated frequently (whole-document rewrite).
- Ids and money used in reports: you lose type safety, defaults, `NOT NULL`, and cheap statistics.

Pattern: **relational core, JSONB tail**. Columns for identity, relationships and anything filtered; `extra jsonb` for the long tail; promote keys to columns as they become important (via a generated column, then a migration).

Full-stack tips:

- Use `to_jsonb` / `jsonb_agg` to shape API responses in SQL (fewer queries), but do not push all presentation logic into SQL.
- ORMs: Prisma `Json` type (typed as `JsonValue`, filters via `path`), TypeORM `jsonb` column type, Sequelize `JSONB`, SQLAlchemy `JSONB` with `.contains()`.
- Validate shape in the application and add `CHECK (jsonb_typeof(col) = 'object')` as a guardrail.
- Large JSONB values are compressed and stored out of line (TOAST); reading one key still detoasts the whole value, so avoid `select data` over thousands of big rows when you only need one field.

## 8. Arrays

Any type can be an array: `text[]`, `int[]`, `uuid[]`. Handy for small, unordered lists of simple values that are read and written together (tags, role names, phone numbers).

```sql
create table posts (id serial primary key, title text, tags text[] not null default '{}', scores int[]);
insert into posts (title, tags, scores) values
  ('A', '{sql,postgres}', '{1,2,3}'),
  ('B', array['js','node'], array[4,5]),
  ('C', '{sql,node}', null);
```

Literals: `'{a,b,c}'` or `array['a','b','c']`. Indexing is **1-based**: `tags[1]` is the first element (out-of-range gives NULL).

```sql
select title from posts where 'sql' = any(tags);               -- A, C   (membership)
select title from posts where tags @> array['sql'];            -- A, C   (contains; GIN-indexable)
select title from posts where tags && array['js','postgres'];  -- A, B   (overlaps any; GIN-indexable)
select title, tags from posts where tags = '{sql,node}';       -- C      (exact, order matters)
```

Operators and functions:

| Operation | Example | Result |
|-----------|---------|--------|
| Append / concat | `array_append('{1,2}'::int[], 3)`, `'{1,2,3}'::int[] \|\| 4` | `{1,2,3}`, `{1,2,3,4}` |
| Remove all matches | `array_remove('{1,2,2,3}'::int[], 2)` | `{1,3}` |
| Position | `array_position('{a,b,c}'::text[], 'b')` | `2` |
| Slice | `(array[1,2,3])[2:3]` | `{2,3}` |
| Length | `cardinality(tags)`, `array_length(tags, 1)` | |
| To/from string | `array_to_string('{a,b}'::text[], '\|')`, `string_to_array('1,2,3', ',')::int[]` | `a\|b`, `{1,2,3}` |
| To rows | `unnest(tags)`, `unnest(...) with ordinality` | one row per element (with position) |
| Aggregate | `array_agg(x order by y)` | rows to array |

Unnest and group to count tags:

```sql
select unnest(tags) as tag, count(*) from posts group by 1 order by 2 desc, 1;
```

| tag      | count |
|----------|-------|
| node     | 2     |
| sql      | 2     |
| js       | 1     |
| postgres | 1     |

Update an array: `update posts set tags = array_append(tags, 'new') where id = 1 returning tags;` gave `{sql,postgres,new}`. Multi-dimensional arrays exist (`array[[1,2],[3,4]]`, `[2][1]` is `3`).

Index with GIN for `@>`/`&&` (verified in note 09: `tags @> array['t3']` used a Bitmap Index Scan on the GIN index).

Trade-offs versus a junction table (note 08):

| Array column | Junction table |
|--------------|----------------|
| One row, one read, simple writes | Foreign keys, referential integrity |
| No integrity (any string allowed) | Rename a tag in one place |
| Hard to join or aggregate per element without `unnest` | Per-link attributes (who tagged, when) |
| Whole array rewritten on change | Concurrency-friendly row-level changes |

Use arrays for small immutable-ish sets without relationships; use tables when elements are entities.

Driver note: node-postgres converts JavaScript arrays to PostgreSQL arrays for parameters: `where tags && $1::text[]` with `['js','node']`. Do not pass a JSON string.

## 9. Enums

An enum is an ordered set of labels stored as a 4-byte value.

```sql
create type order_status as enum ('pending', 'paid', 'shipped', 'cancelled');
create table orders2 (id serial primary key, status order_status not null default 'pending');
insert into orders2 (status) values ('paid'), ('pending'), ('shipped');

select * from orders2 order by status;        -- sorted by declaration order: pending, paid, shipped
select status from orders2 where status > 'pending' order by status;    -- paid, shipped
insert into orders2 (status) values ('lost');
-- ERROR:  invalid input value for enum order_status: "lost"
```

Evolving enums:

```sql
alter type order_status add value 'refunded' after 'shipped';       -- OK, even in a transaction (PG 12+)
select enum_range(null::order_status);
-- {pending,paid,shipped,refunded,cancelled}
alter type order_status rename value 'cancelled' to 'canceled';     -- rename a label
```

You can **add** and **rename** values, but **cannot remove** a value or reorder existing ones without recreating the type (create a new type, `alter column ... type new_type using status::text::new_type`, a table rewrite).

Enum versus alternatives:

| Choice | Pros | Cons |
|--------|------|------|
| Enum | typed, compact, ordered, self-documenting | cannot remove values; migrations needed; label changes touch the type |
| `text` + `CHECK (status in (...))` | trivial to change (`alter table ... drop/add constraint`) | bigger storage, no inherent order |
| Lookup table + FK | extra attributes, editable by admins, easy to add/remove | extra join |

Good for small, stable sets (`order_status`, `role`). If values come from admin UI or change often, use a lookup table. In ORMs, Prisma maps enums natively; TypeORM uses `enum` columns; many teams choose `text` + check to avoid migration friction. A related trap: enum comparison uses declaration order, so `'refunded'` sorts after `'shipped'` only because I inserted it there.

## 10. Composite Types and Domains

### Composite types

A composite type groups fields, like a struct. Every table also defines a composite type for its rows.

```sql
create type address as (street text, city text, zip text);
create table shops (id serial primary key, name text, addr address);
insert into shops (name, addr) values ('S1', ('1 Main St','Pune','411001')), ('S2', row('9 High St','Delhi','110001'));

select name, (addr).city, addr from shops order by id;
```

| name | city  | addr                       |
|------|-------|----------------------------|
| S1   | Pune  | ("1 Main St",Pune,411001)  |
| S2   | Delhi | ("9 High St",Delhi,110001) |

Syntax: parentheses are required to access a field of a column: `(addr).city`, otherwise PostgreSQL reads `addr` as a table name. Update one field: `update shops set addr.zip = '411002' where id = 1;`. Expand all: `select (addr).* from shops`.

Composite columns are convenient but awkward in SQL and in ORMs (they surface as strings like `("1 Main St",Pune,411001)`). Often a separate `addresses` table, or `jsonb`, is more practical. Composite types shine as **function return types** and parameters, and `ROW(...)` comparisons (`where (created_at, id) < ($1, $2)` in keyset pagination, note 10).

### Domains

A domain is a base type plus constraints, defined once and reused across tables:

```sql
create domain email as text check (value ~ '^[^@\s]+@[^@\s]+\.[^@\s]+$');
create domain positive_money as numeric(12,2) check (value > 0);

create table invoices (id serial primary key, email email not null, amount positive_money not null);
insert into invoices (email, amount) values ('a@b.com', 10);        -- ok
insert into invoices (email, amount) values ('bad', 10);
-- ERROR:  value for domain email violates check constraint "email_check"
insert into invoices (email, amount) values ('c@d.com', -1);
-- ERROR:  value for domain positive_money violates check constraint "positive_money_check"
```

Domains centralize rules (emails, slugs, percentages, postal codes). Changing the rule later: `alter domain email drop constraint ...; alter domain email add constraint ... check (...)` (validated against existing data; use `not valid` then `validate constraint`). Caveats: a domain constraint is checked on casts and in functions too, which helps; but some tools show only the base type.

## 11. Range and Multirange Types

A range represents an interval of values with inclusive/exclusive bounds. Built-ins: `int4range`, `int8range`, `numrange`, `daterange`, `tsrange`, `tstzrange`. Multiranges (PostgreSQL 14+) hold sets of non-overlapping ranges.

```sql
select int4range(1,10) @> 5        as contains,    -- t
       int4range(1,10) && int4range(10,20) as overlaps,   -- f (upper bound exclusive)
       lower('[1,5)'::int4range), upper('[1,5)'::int4range),
       isempty('empty'::int4range);
```

| contains | overlaps | lower | upper | isempty |
|----------|----------|-------|-------|---------|
| t        | f        | 1     | 5     | t       |

Bounds: `[` inclusive, `(` exclusive. For discrete types PostgreSQL **canonicalizes** to `[lower, upper)`: `'[1,5]'::int4range` prints `[1,6)` and `'(1,5)'` prints `[2,5)`. The half-open convention `[start, end)` makes adjacent periods tile perfectly with no overlap and is the right default for time slots and validity periods.

Operators:

```sql
select daterange('2024-06-01','2024-06-10') * daterange('2024-06-05','2024-06-20') as intersection,  -- [2024-06-05,2024-06-10)
       daterange('2024-06-01','2024-06-10') + daterange('2024-06-10','2024-06-20') as union_,        -- [2024-06-01,2024-06-20)
       daterange('2024-06-01','2024-06-10') -|- daterange('2024-06-10','2024-06-20') as adjacent;    -- t
select '2024-06-05'::date <@ daterange('2024-06-01','2024-06-10');                                    -- t
select int4multirange(int4range(1,3), int4range(5,8));                                               -- {[1,3),[5,8)}
```

| Operator | Meaning |
|----------|---------|
| `@>`, `<@` | contains element/range, contained by |
| `&&` | overlaps |
| `*`, `+`, `-` | intersection, union (must be contiguous), difference |
| `-\|-` | adjacent |
| `<<`, `>>` | strictly left/right of |
| `lower()`, `upper()`, `lower_inc()`, `isempty()` | accessors |

Use ranges instead of two columns (`start_date`, `end_date`) when you need overlap checks, containment, or non-overlap constraints. Open-ended ranges use NULL bounds: `daterange('2024-01-01', null)` means "from then on". Index with GiST (or SP-GiST) for `&&`, `@>`.

Application tip: node-postgres returns ranges as strings like `[2024-06-01,2024-06-10)`; parse them or select `lower(r)`, `upper(r)` explicitly in the query. Prefer `tstzrange` for instants (booking times) and `daterange` for calendar periods.

## 12. Exclusion Constraints

A unique constraint says no two rows have equal values; an **exclusion constraint** says no two rows conflict under chosen operators, backed by a GiST index. The canonical use is preventing overlapping bookings, race-free:

```sql
create extension btree_gist;      -- lets GiST handle scalar equality (room with =)
create table reservations (
  id     serial primary key,
  room   int,
  during tstzrange,
  exclude using gist (room with =, during with &&)
);

insert into reservations (room, during) values (1, tstzrange('2024-06-01 10:00+00', '2024-06-01 12:00+00'));
insert into reservations (room, during) values (1, tstzrange('2024-06-01 11:00+00', '2024-06-01 13:00+00'));
```

```
ERROR:  conflicting key value violates exclusion constraint "reservations_room_during_excl"
DETAIL:  Key (room, during)=(1, ["2024-06-01 16:30:00+05:30","2024-06-01 18:30:00+05:30")) conflicts with existing key (room, during)=(1, ["2024-06-01 15:30:00+05:30","2024-06-01 17:30:00+05:30")).
```

A booking that **starts exactly when another ends** (`12:00` to `13:00` in room 1) succeeded, and so did the same time slot in room 2: the constraint is per room and treats `[)` ranges as non-overlapping when adjacent. Finding bookings at an instant: `where during @> '2024-06-01 12:30+00'::timestamptz` returned rooms 1 and 2.

Other uses: price periods per product (`exclude using gist (product_id with =, period with &&)`), employee assignments, one active subscription per user, non-overlapping IP ranges. Handle SQLSTATE `23P01` (`exclusion_violation`) in the API, returning "that slot is taken" (HTTP 409). In ORMs this usually requires raw SQL for the DDL.

Compared with application-level "check then insert", the exclusion constraint is correct under concurrency (note 11): two simultaneous requests cannot both succeed.

## 13. hstore and citext

### hstore

`hstore` stores flat string-to-string key/value pairs. It predates JSONB; for new work JSONB is usually better (nesting, types, richer operators). It remains handy for simple flat maps and compact storage, and in legacy schemas.

```sql
create extension hstore;
create table kv (id serial, props hstore);
insert into kv (props) values ('color=>red, size=>"XL"'), ('color=>blue');

select props->'color', props ? 'size', akeys(props), props || 'weight=>2'::hstore from kv;
select * from kv where props @> 'color=>red';
select hstore_to_jsonb(props) from kv limit 1;        -- {"size": "XL", "color": "red"}
```

`->` returns text, `?` tests a key, `@>` containment, `||` merge, `akeys`, `avals`, `each`. GIN and GiST indexes support `@>`, `?`.

### citext

`citext` is a case-insensitive text type, handy for emails and usernames:

```sql
create extension citext;
create table u (email citext unique);
insert into u values ('A@x.com');
insert into u values ('a@X.com');
-- ERROR:  duplicate key value violates unique constraint "u_email_key"
select * from u where email = 'a@x.COM';      -- A@x.com
```

Comparison and uniqueness ignore case while the original case is kept. An alternative without an extension is `unique (lower(email))` (an expression index, notes 08 and 09). Collations can also be case-insensitive (nondeterministic ICU collations) but have restrictions with `LIKE`.

## 14. UUIDs

The `uuid` type stores 128 bits in 16 bytes with canonical text form `a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11` (36 characters).

```sql
select gen_random_uuid()  as v4,                         -- random, built in (PG 13+)
       uuidv7()           as v7,                         -- time-ordered, built in (PG 18+)
       'a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11'::uuid;
select 'not-a-uuid'::uuid;
-- ERROR:  invalid input syntax for type uuid: "not-a-uuid"
```

| Generator | Notes |
|-----------|-------|
| `gen_random_uuid()` | version 4, built into core since PostgreSQL 13 (no extension needed) |
| `uuidv7()` | version 7, built in since PostgreSQL 18; time-prefixed, index-friendly; `uuid_extract_timestamp(id)` returns the embedded time |
| `uuid_generate_v1/v4/v5()` from `uuid-ossp` | extension; `uuid_generate_v5(uuid_ns_dns(), 'example.com')` returned `cfbff0d1-9375-5685-968c-48ce8b15ae17`, a **deterministic** name-based id |

Design discussion (v4 vs v7 vs bigint, index locality, hybrid public ids, security) is in note 08, section 11. Practical points here:

- Always store as `uuid`, not `text` or `char(36)` (16 bytes versus 37 plus overhead, faster comparisons).
- Invalid UUID strings raise an error; validate in the API (route params) before querying to return 400 instead of 500.
- Name-based UUIDv5 gives stable ids for the same input (idempotent imports, deduplication).
- UUIDs in URLs are unguessable only if random; v7 leaks creation time. Neither replaces authorization checks.

## 15. Full-Text Search: tsvector and tsquery

Full-text search (FTS) matches **words**, not substrings: it normalizes text (lowercase, stemming, stop words) and supports ranking. Two core types:

- `tsvector`: a document as a sorted list of normalized lexemes with positions.
- `tsquery`: a search expression with `&` (and), `|` (or), `!` (not), `<->` (followed by).

```sql
select to_tsvector('english', 'The quick brown foxes are jumping over lazy dogs');
```

```
 'brown':3 'dog':9 'fox':4 'jump':6 'lazi':8 'quick':2
```

Stop words (`the`, `are`, `over`) were dropped, and `foxes` became `fox`, `jumping` became `jump`, `lazy` became `lazi` (a stem, not necessarily a real word). Positions (`:3`) are kept for phrase search and ranking. The configuration (`'english'`) chooses the language's dictionary; `'simple'` does no stemming or stop words (`'the':1 'quick':2`).

Building queries, from strictest to most user-friendly:

```sql
select to_tsquery('english', 'quick & fox')              as ts,      -- 'quick' & 'fox'  (strict syntax; bad input raises an error)
       plainto_tsquery('english', 'quick brown fox')      as plain,   -- 'quick' & 'brown' & 'fox'
       phraseto_tsquery('english', 'quick brown')         as phrase,  -- 'quick' <-> 'brown'
       websearch_to_tsquery('english', '"quick brown" -lazy OR dogs') as web;
-- 'quick' <-> 'brown' & !'lazi' | 'dog'
```

`websearch_to_tsquery` accepts Google-like syntax (quotes for phrases, `-` for exclusion, `OR`) and never raises syntax errors, so it is the one to use for a **user-facing search box**. `to_tsquery` raises errors on malformed input like `'quick &'`; use it only with controlled input.

Matching uses the `@@` operator:

```sql
select to_tsvector('english', 'The quick brown foxes') @@ to_tsquery('english', 'fox & quick') as m1,   -- t
       to_tsvector('english', 'The quick brown foxes') @@ to_tsquery('english', 'fox & slow')  as m2;   -- f
```

**Prefix search** (autocomplete): `to_tsquery('english', 'index:*')` matches `index`, `indexes`, `indexing`.

### Storing and indexing

Do not compute `to_tsvector` per row at query time. Store it in a generated column and index it with GIN:

```sql
create table articles (
  id     serial primary key,
  title  text,
  body   text,
  search tsvector generated always as (
           setweight(to_tsvector('english', coalesce(title, '')), 'A') ||
           setweight(to_tsvector('english', coalesce(body,  '')), 'B')) stored
);
create index articles_search_idx on articles using gin (search);
```

With 4 realistic rows plus 50,000 filler rows, a search for `pasta` used the index:

```
 Bitmap Heap Scan on articles (actual rows=1.00 loops=1)
   Recheck Cond: (search @@ '''pasta'''::tsquery)
   ->  Bitmap Index Scan on articles_search_idx (actual rows=1.00 loops=1)
         Index Cond: (search @@ '''pasta'''::tsquery)
```

Alternative: an expression index `create index on articles using gin (to_tsvector('english', body))`, in which case the query must repeat exactly the same expression and configuration. The generated column approach is simpler and lets you weight columns.

Weights `A` to `D` (`setweight`) let title matches count more than body matches in ranking.

Debugging: `ts_debug('english', 'running indexes')` shows how each token is parsed and stemmed (`running` becomes `run`, `indexes` becomes `index`).

## 16. Ranking, Highlighting and Search Design

Rank matching documents by relevance:

```sql
select id, title, ts_rank(search, q) as rank
from articles, websearch_to_tsquery('english', 'postgresql index') as q
where search @@ q
order by rank desc;
```

| id | title                     | rank     |
|----|---------------------------|----------|
| 1  | PostgreSQL indexing guide | 0.996556 |

Only document 1 contains both stems (`postgresql` and `index`); the "Database indexes" article lacks `postgresql`. Ranking functions: `ts_rank` (term frequency and weights) and `ts_rank_cd` (cover density, considers proximity). Frequency effect: `ts_rank(to_tsvector('english','postgres postgres postgres'), to_tsquery('postgres'))` returned `0.0827` versus `0.0608` for one occurrence.

Highlight snippets for the results page:

```sql
select id, ts_headline('english', body, q, 'StartSel=<b>, StopSel=</b>, MaxFragments=1, MaxWords=8, MinWords=3')
from articles, to_tsquery('english', 'full & text') q
where search @@ q;
-- PostgreSQL <b>full</b> <b>text</b> search uses tsvector and tsquery
```

`ts_headline` is expensive (it re-parses the document), so apply it only to the final page of results (in a subquery after `limit`), not to every match. Escape HTML on the client or choose safe markers.

Design guidance for a search feature:

1. Create the generated `tsvector` column, a GIN index, and query with `websearch_to_tsquery`.
2. Order by rank with `limit`; ranking all matches of a very common word is expensive (`ts_rank` needs the tsvector of each match).
3. Choose the right language configuration per column or per row (a `language regconfig` column lets `to_tsvector(lang, body)` handle multilingual content).
4. Combine with filters (`category = $1`, `created_at > ...`) in the same query; consider a composite approach (`btree_gin` for scalar columns) if filters are selective.
5. Typo tolerance and "contains" matching are not FTS strengths; add trigram search (next section) as a fallback.
6. Accents: `unaccent` extension strips diacritics before indexing (`café` to `cafe`); without it `to_tsvector` kept `'café':1 'résumé':2` in my test. The `unaccent` extension was not tested locally (unverified).
7. When you outgrow it (faceting, fuzzy ranking at scale, multi-language analyzers, synonyms, billions of documents), use Elasticsearch/OpenSearch, Meilisearch or Typesense; for many applications PostgreSQL FTS is enough and avoids a second system to keep in sync.

## 17. Fuzzy Search with pg_trgm

`pg_trgm` splits strings into **trigrams** (three-character sequences) and measures similarity by shared trigrams. It supports typo-tolerant matching, `LIKE '%x%'` acceleration and "did you mean".

```sql
create extension pg_trgm;
select show_trgm('cat'),                               -- {"  c"," ca","at ",cat}
       similarity('postgres', 'postgre'),               -- 0.7
       similarity('postgres', 'mysql'),                 -- 0
       word_similarity('pgres', 'postgres database'),   -- 0.5
       'postgres' % 'postgre';                          -- t  (similarity above the threshold)
```

Operators and functions:

| Item | Meaning |
|------|---------|
| `a % b` | similarity > `pg_trgm.similarity_threshold` (default 0.3) |
| `similarity(a, b)` | 0 to 1 |
| `a <-> b` | distance = `1 - similarity` (use in `ORDER BY ... LIMIT` for nearest matches) |
| `word_similarity`, `<<%` | match a whole word inside a longer text |
| `LIKE`, `ILIKE`, `~` | accelerated by trigram indexes, including `%x%` patterns |

Test table: 100,000 filler cities plus a few real names, with a trigram GIN index:

```sql
create table cities (id serial primary key, name text);
-- 100,000 rows 'City1'..'City100000' plus Mumbai, Mumbay, Bombay, Delhi, Dehli, Bangalore, Bengaluru
create index cities_trgm on cities using gin (name gin_trgm_ops);

select name, similarity(name, 'Mumbei') as s from cities where name % 'Mumbei' order by s desc;
```

| name   | s   |
|--------|-----|
| Mumbai | 0.4 |
| Mumbay | 0.4 |

Substring search uses the same index (verified):

```
select name from cities where name ilike '%galor%';      -- Bangalore
 Bitmap Heap Scan on cities
   Recheck Cond: (name ~~* '%galor%'::text)
   ->  Bitmap Index Scan on cities_trgm
```

Lowering the threshold finds weaker matches:

```sql
set pg_trgm.similarity_threshold = 0.2;
select name, round(similarity(name, 'Bangalur')::numeric, 3) from cities where name % 'Bangalur' order by 2 desc;
-- Bangalore 0.462, Bengaluru 0.357
```

Nearest-neighbor with a GiST trigram index and `<->`:

```sql
create index cities_trgm_gist on cities using gist (name gist_trgm_ops);
select name, name <-> 'Dehlee' as dist from cities order by name <-> 'Dehlee' limit 3;
```

| name      | dist      |
|-----------|-----------|
| Dehli     | 0.5555556 |
| Delhi     | 0.8181818 |
| City23861 | 1         |

The plan used `Index Scan using cities_trgm_gist` with `Order By: (name <-> 'Dehlee'::text)`, no sort of the whole table. Notice the third result is distance 1 (no similarity): nearest-neighbor always returns `limit` rows, so filter by a maximum distance (`where name <-> 'Dehlee' < 0.7`) or use `%`.

GIN versus GiST for trigrams: GIN is faster to search and larger/slower to update (best for mostly-read data); GiST is smaller and supports `<->` ordered nearest-neighbor search directly.

Typical autocomplete/search endpoint: `where name % $1 or name ilike '%' || $1 || '%' order by similarity(name, $1) desc limit 10`. Short inputs (under 3 characters) give poor trigram results; require 3 or more characters, or use a prefix index (note 09).

## 18. Extensions: pgcrypto, PostGIS, pgvector and More

Extensions package types, functions and index methods. Manage with:

```sql
select name, default_version, installed_version from pg_available_extensions order by name;
create extension if not exists pgcrypto;
alter extension pgcrypto update;
\dx          -- list installed (in psql)
```

On managed services (RDS, Cloud SQL, Supabase, Neon) only an allow-list of extensions is available; check before designing around one. Installing needs the extension's files on the server (contrib package) and usually superuser or a trusted-extension role.

### pgcrypto (verified locally)

Hashing, random bytes and encryption.

```sql
create extension pgcrypto;

-- password hashing with bcrypt (a slow, salted hash)
select crypt('secret', gen_salt('bf', 8)) like '$2a$08$%' as bcrypt_format;        -- t
select crypt('secret', h) = h as ok, crypt('wrong', h) = h as bad
from (select crypt('secret', gen_salt('bf', 8)) as h) s;                           -- t, f

select encode(digest('hello', 'sha256'), 'hex');
-- 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824
select encode(hmac('msg', 'key', 'sha256'), 'hex');
-- 2d93cbc1be167bcb1637a4a23cbff01a7878f0c50ee833954ea5221bb1b8c628
select length(gen_random_bytes(16));                                                -- 16
select pgp_sym_decrypt(pgp_sym_encrypt('top secret', 'pw'), 'pw');                  -- top secret
```

Guidance: hashing passwords in the **application** (bcrypt, scrypt or Argon2 via a vetted library) is the common practice, so plaintext passwords never reach the database or its logs. `crypt()` in SQL means the plaintext travels in the query (visible in logs and `pg_stat_statements` if not parameterized; always use bind parameters). For encrypting columns, remember that the key must be supplied by the application at query time and may be logged; prefer application-level or KMS-based encryption for sensitive data, plus disk encryption and TLS. `gen_random_bytes` is a CSPRNG for tokens; `gen_random_uuid()` is also in core now.

### Other contrib extensions worth knowing (some verified in this series)

| Extension | Purpose | Status here |
|-----------|---------|-------------|
| `pg_trgm` | fuzzy and substring search | verified |
| `btree_gist`, `btree_gin` | scalar types in GiST/GIN (exclusion constraints, composite GIN) | `btree_gist` verified |
| `hstore`, `citext` | key-value, case-insensitive text | verified |
| `uuid-ossp` | UUID v1/v3/v5 generators | verified (`uuid_generate_v5`) |
| `pg_stat_statements` | query statistics (note 10) | verified |
| `pageinspect`, `pgstattuple`, `pg_buffercache` | low-level inspection, bloat | available; not exercised here |
| `ltree` | hierarchical label paths (`a.b.c`) with GiST | not run |
| `unaccent` | strip diacritics for search | not run |
| `postgres_fdw` | query other PostgreSQL servers as foreign tables | not run |
| `pg_cron` | cron-like job scheduler inside PostgreSQL | not installed (unverified locally) |
| `timescaledb` | time-series hypertables and compression | not installed (unverified locally) |

### PostGIS (unverified locally)

PostGIS adds geospatial types (`geometry`, `geography`), spatial functions (`ST_DWithin`, `ST_Distance`, `ST_Intersects`, `ST_Contains`, `ST_Transform`) and GiST/SP-GiST spatial indexes. A typical store-locator query, from documentation and not run here:

```sql
-- NOT RUN (postgis not installed locally)
create extension postgis;
create table shops_geo (id serial primary key, name text, loc geography(Point, 4326));
create index on shops_geo using gist (loc);
select name from shops_geo
where ST_DWithin(loc, ST_SetSRID(ST_MakePoint(73.8567, 18.5204), 4326)::geography, 5000)   -- within 5 km
order by loc <-> ST_SetSRID(ST_MakePoint(73.8567, 18.5204), 4326)::geography limit 10;
```

Remember longitude comes first in `ST_MakePoint(lon, lat)`. Use `geography` for distances in meters on the globe and `geometry` for planar math and speed. I did verify built-in `point` data with a GiST index and `<->` nearest-neighbor ordering in note 09 (`Index Scan using places_gist ... Order By`), the same index mechanics PostGIS builds on.

### pgvector (unverified locally)

`pgvector` adds a `vector(n)` type for embeddings (AI semantic search, recommendations) with distance operators (`<->` L2, `<=>` cosine, `<#>` negative inner product) and approximate nearest-neighbor indexes (`hnsw`, `ivfflat`). Typical use, from documentation and not run here:

```sql
-- NOT RUN (pgvector not installed locally)
create extension vector;
create table docs_vec (id bigserial primary key, body text, embedding vector(1536));
create index on docs_vec using hnsw (embedding vector_cosine_ops);
select id, body from docs_vec order by embedding <=> $1::vector limit 5;     -- $1 = the query embedding
```

Combine with FTS and filters for hybrid search (keyword plus semantic), keep embedding model and dimension consistent, and remember approximate indexes trade recall for speed (tune `hnsw.ef_search`).

Full-stack tip: pin extension versions in migrations (`create extension if not exists ...` in a migration, not manual), check that your managed provider and your local Docker image both include them, and keep a test that fails fast if an extension is missing.

## Quick Cheat Sheet

| Need | Use |
|------|-----|
| Semi-structured document | `jsonb` (not `json`) |
| Read a key as text / jsonb | `data->>'k'` / `data->'k'`; path `data#>>'{a,b}'` |
| Filter by structure | `data @> '{"k":"v"}'` (GIN-indexable) |
| Numeric compare on JSON field | `(data->>'n')::numeric > 5` |
| Update inside JSON | `jsonb_set(data, '{a,b}', to_jsonb(x))`, `data \|\| '{...}'`, `data - 'k'` |
| JSON array to rows | `from t, jsonb_array_elements(t.data->'items') i` |
| Build nested API JSON | `jsonb_build_object`, `jsonb_agg`, `to_jsonb(row)` |
| Complex nested filter | `jsonb_path_exists`, `@?`, `@@` |
| Index jsonb | GIN (`jsonb_ops` or `jsonb_path_ops`), or B-tree on `(data->>'k')`, or generated column |
| Small list of simple values | `text[]` + GIN with `@>` / `&&` |
| Closed set of labels | enum (or `text` + `CHECK`, or lookup table) |
| Reusable validated scalar | `CREATE DOMAIN` |
| Period or interval of values | `tstzrange`, `daterange`; `@>`, `&&`, `-\|-` |
| No overlapping bookings | `EXCLUDE USING gist (room WITH =, during WITH &&)` + `btree_gist` |
| Case-insensitive unique text | `citext` or `unique (lower(col))` |
| Random / time-ordered id | `gen_random_uuid()` / `uuidv7()` (PG 18) |
| Word search with ranking | generated `tsvector` + GIN + `websearch_to_tsquery` + `ts_rank` |
| Typos and `%contains%` | `pg_trgm` GIN (`%`, `ILIKE`) or GiST (`<->`) |
| Passwords | hash in the app (bcrypt/argon2) rather than `crypt()` |
| Maps and spatial | PostGIS (unverified locally) |
| Embeddings | pgvector (unverified locally) |

## Practice Questions

**Question 1.** Why does `where data->>'amount' > '5'` give wrong results for `amount = 12.5`, and what is the correct form?

<details>
<summary>Answer</summary>

`->>` returns `text`, so the comparison is a string comparison: `'12.5' > '5'` is false because `'1'` sorts before `'5'`. Cast first: `(data->>'amount')::numeric > 5`. Guard against non-numeric values with a jsonpath predicate (`data @@ '$.amount > 5'`) or by filtering `jsonb_typeof(data->'amount') = 'number'`. If you filter on it often, create a generated numeric column and index it.

</details>

**Question 2.** What is the difference between `data->'note'`, `data->>'note'`, and `data ? 'note'` when the document is `{"note": null}`?

<details>
<summary>Answer</summary>

`data->'note'` returns the JSON value `null` (a non-SQL-NULL jsonb whose `jsonb_typeof` is `'null'`); `data->>'note'` converts it to SQL `NULL`; `data ? 'note'` is `true` because the key exists. A missing key gives SQL NULL for both operators and `false` for `?`. Choose whether your API stores explicit nulls or omits keys and stay consistent.

</details>

**Question 3.** You run `where data->>'type' = 'click'` against a table that has a GIN index on `data`, and the plan is a sequential scan. Fix it two ways.

<details>
<summary>Answer</summary>

The default `jsonb_ops` GIN index supports operators such as `@>`, `?`, `@?`, not the `->>` expression. (1) Rewrite as containment: `where data @> '{"type":"click"}'`, which uses the GIN index. (2) Create a B-tree expression index `create index on events ((data->>'type'))`, which also supports ranges and sorting, or add a stored generated column `etype` and index it (verified: `etype` counted click 2, purchase 1).

</details>

**Question 4.** When would you choose an array column over a junction table, and what do you lose?

<details>
<summary>Answer</summary>

Use an array for a small set of simple values that is read and written as a unit, has no relationships or extra attributes, and where integrity is not critical (tags on a post, roles list). You lose foreign keys and referential integrity, the ability to rename or manage elements in one place, per-element attributes, and cheap per-element concurrency (the whole array is rewritten). Queries use `= any(arr)`, `@>`, `&&` with a GIN index and `unnest` for aggregations; a junction table is better when elements are entities.

</details>

**Question 5.** Which changes can you make to an enum type without recreating it, and which not?

<details>
<summary>Answer</summary>

You can add a value (`alter type t add value 'x' [before|after 'y']`, allowed inside a transaction in PostgreSQL 12+) and rename a value (`alter type t rename value 'a' to 'b'`). You cannot remove a value or reorder existing values; that requires creating a new type and altering columns with a cast (a table rewrite). If the set changes often, prefer `text` with a `CHECK` constraint or a lookup table.

</details>

**Question 6.** Why are half-open ranges `[start, end)` recommended for bookings, and how do you stop two bookings overlapping in the same room?

<details>
<summary>Answer</summary>

With `[)`, adjacent bookings (10:00-12:00 then 12:00-13:00) do not overlap, so back-to-back slots are allowed and no off-by-one gaps appear. Enforce non-overlap with an exclusion constraint: `exclude using gist (room with =, during with &&)` (needs `btree_gist` for the scalar equality). In my run the overlapping insert failed with `conflicting key value violates exclusion constraint` (SQLSTATE `23P01`) while the adjacent slot and the same slot in another room succeeded. It is safe under concurrent requests, unlike check-then-insert.

</details>

**Question 7.** For a search box over article titles and bodies, which query builder do you use and why, and how do you index it?

<details>
<summary>Answer</summary>

`websearch_to_tsquery('english', $1)`: it accepts web-style input (quoted phrases, `-exclude`, `OR`) and never raises syntax errors on arbitrary user text, unlike `to_tsquery`. Store a `tsvector` in a generated column (`setweight` title as `A`, body as `B`), create a GIN index on it, filter with `search @@ q`, and order by `ts_rank(search, q) desc limit N`. Apply `ts_headline` only to the final page of results because it is expensive.

</details>

**Question 8.** Full-text search will not find "Mumbei" when the data contains "Mumbai". What do you add and how does it work?

<details>
<summary>Answer</summary>

FTS matches normalized words and has no typo tolerance. Add `pg_trgm` with a GIN (or GiST) trigram index and query `where name % 'Mumbei' order by similarity(name, 'Mumbei') desc`. Trigram similarity counts shared three-character sequences (`Mumbai` and `Mumbei` score 0.4 in my test, above the default threshold 0.3). The same index also accelerates `ILIKE '%galor%'`. For nearest-match ranking use `order by name <-> 'Mumbei' limit N` with a GiST index, and cap the distance since it always returns `N` rows.

</details>

**Question 9.** Name three reasons to store a column in a domain type rather than repeating a `CHECK` constraint on each table.

<details>
<summary>Answer</summary>

(1) One definition of the rule (an email regex, positive money) reused everywhere and changed in one place with `alter domain`. (2) The type name documents intent (`email`, `positive_money`) in table definitions and function signatures. (3) The constraint is enforced everywhere the type is used, including casts and function parameters/returns, not only on table inserts. In my test both `'bad'` as an email and `-1` as `positive_money` were rejected with `value for domain ... violates check constraint`.

</details>

**Question 10.** A teammate proposes storing password hashes by calling `crypt(password, gen_salt('bf'))` in SQL from the API. What are the concerns and what is the usual alternative?

<details>
<summary>Answer</summary>

The plaintext password is sent to the database inside the query, where it can leak through server logs, `pg_stat_statements` (if constants are not parameterized), error messages and monitoring tools, and hashing consumes database CPU on the primary. Usual practice: hash in the application with a vetted library (bcrypt, scrypt or Argon2 with a per-user salt and appropriate cost), store only the hash, and compare in the application. If `pgcrypto` is used anyway, always pass the password as a bind parameter, never concatenate, and restrict log settings. pgcrypto's `crypt` verified fine locally (`ok = t`, wrong password `f`), so the concern is operational, not correctness.

</details>
