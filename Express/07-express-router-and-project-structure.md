# Express Router and Project Structure

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Split an Application](#1-why-split-an-application)
2. [express.Router Basics](#2-expressrouter-basics)
3. [Mounting Routers](#3-mounting-routers)
4. [Router-Level Middleware](#4-router-level-middleware)
5. [Route Parameters and Nested Routers](#5-route-parameters-and-nested-routers)
6. [Chained Routes with router.route](#6-chained-routes-with-routerroute)
7. [Modular Routes in Practice](#7-modular-routes-in-practice)
8. [The MVC Pattern in Express](#8-the-mvc-pattern-in-express)
9. [Controllers, Services and Repositories](#9-controllers-services-and-repositories)
10. [Configuration Management](#10-configuration-management)
11. [Folder Structures](#11-folder-structures)
12. [Separating app from server](#12-separating-app-from-server)
13. [Testing the Structure](#13-testing-the-structure)
14. [Dependency Injection and Composition](#14-dependency-injection-and-composition)
15. [Scaling the Structure](#15-scaling-the-structure)
16. [Common Mistakes](#16-common-mistakes)
17. [Quick Cheat Sheet](#quick-cheat-sheet)
18. [Practice Questions](#practice-questions)

---

## 1. Why Split an Application

A tutorial app lives in one file:

```js
const app = express();
app.get('/users', ...);
app.post('/users', ...);
app.get('/products', ...);
// 2000 lines later...
app.listen(3000);
```

This works for ten routes. At a hundred it becomes hard to read, hard to test and hard for several people to edit at once. Splitting the code gives you:

- **Findability**: you know where user code lives.
- **Testability**: pieces can be tested in isolation.
- **Reuse**: business logic is not welded to HTTP.
- **Team scale**: fewer merge conflicts.
- **Replaceability**: swap a database or a framework layer without rewriting everything.

Two tools do the work: `express.Router` (splits the **routes**) and a **layered architecture** (splits the **responsibilities**).

---

## 2. express.Router Basics

A Router is a mini application: it can hold middleware and routes, but cannot listen on a port. You mount it into the main app.

```js
// src/routes/users.routes.js
import { Router } from 'express';

const router = Router();     // or express.Router()

router.get('/', (req, res) => {
  res.json([{ id: 1, name: 'Asha' }, { id: 2, name: 'Ravi' }]);
});

router.get('/:id', (req, res) => {
  res.json({ id: Number(req.params.id), name: 'Asha' });
});

router.post('/', (req, res) => {
  res.status(201).json({ id: 3, ...req.body });
});

export default router;
```

```js
// src/app.js
import express from 'express';
import usersRouter from './routes/users.routes.js';

const app = express();
app.use(express.json());
app.use('/users', usersRouter);      // mount point

export default app;
```

Paths inside the router are **relative to the mount point**.

```bash
curl http://localhost:3000/users
# [{"id":1,"name":"Asha"},{"id":2,"name":"Ravi"}]

curl http://localhost:3000/users/1
# {"id":1,"name":"Asha"}

curl -X POST http://localhost:3000/users -H 'Content-Type: application/json' -d '{"name":"Meera"}'
# {"id":3,"name":"Meera"}      (HTTP 201)
```

### Router options

```js
const router = Router({
  caseSensitive: false,   // /Users vs /users (default false: same)
  strict: false,          // /users vs /users/ (default false: same)
  mergeParams: false,     // inherit params from parent mount (see section 5)
});
```

### A Router is middleware

`app.use(router)` works because a router is a function `(req, res, next)`. If no route inside matches, control returns to the parent and continues down the stack. That is why a router can sit alongside others under the same prefix.

---

## 3. Mounting Routers

`app.use(path, router)` attaches the router under a prefix. The prefix is stripped from `req.url` while the router runs, but available as `req.baseUrl`; the full original path stays in `req.originalUrl`.

```js
app.use('/api/v1/users', usersRouter);

// Inside a handler for GET /api/v1/users/42?x=1
// req.baseUrl     -> '/api/v1/users'
// req.url         -> '/42?x=1'
// req.path        -> '/42'
// req.originalUrl -> '/api/v1/users/42?x=1'
```

### Mount several routers

```js
app.use('/users', usersRouter);
app.use('/products', productsRouter);
app.use('/orders', ordersRouter);
```

### Aggregate routers (the index router)

Group them in one file so `app.js` stays small:

```js
// src/routes/index.js
import { Router } from 'express';
import usersRouter from './users.routes.js';
import productsRouter from './products.routes.js';
import ordersRouter from './orders.routes.js';
import healthRouter from './health.routes.js';

const router = Router();

router.use('/health', healthRouter);
router.use('/users', usersRouter);
router.use('/products', productsRouter);
router.use('/orders', ordersRouter);

export default router;
```

```js
// app.js
import apiRouter from './routes/index.js';
app.use('/api/v1', apiRouter);
```

Resulting URLs: `/api/v1/health`, `/api/v1/users`, etc.

### Versioned mounts

```js
app.use('/api/v1', v1Router);
app.use('/api/v2', v2Router);
```

### Mounting on multiple paths or patterns

```js
app.use(['/users', '/people'], usersRouter);     // two aliases
```

### Order of mounting

Express evaluates in order. A broad mount before a narrow one can swallow requests:

```js
app.use('/api', apiRouter);            // handles /api/*
app.use('/api/special', specialRouter);// never reached if apiRouter responds first
```

Register more specific paths first, or make sure the broad router calls `next()` when it has no match (routers do that by default).

### Special return values: next('route') and next('router')

```js
router.get('/:id', (req, res, next) => {
  if (!/^\d+$/.test(req.params.id)) return next('route');   // skip to next matching route
  res.json({ id: req.params.id });
});

router.get('/me', (req, res) => res.json({ me: true }));

router.use((req, res, next) => {
  if (!req.user) return next('router');   // leave this router entirely
  next();
});
```

---

## 4. Router-Level Middleware

Middleware attached to a router applies only to requests that reach that router.

```js
const router = Router();

router.use((req, res, next) => {
  console.log(`[admin] ${req.method} ${req.originalUrl}`);
  next();
});

router.use(requireAuth);           // everything below requires login
router.use(requireRole('admin'));

router.get('/stats', statsHandler);
router.delete('/users/:id', deleteUser);
```

### Where to apply middleware

| Scope           | How                                      | Typical use                        |
| --------------- | ---------------------------------------- | ---------------------------------- |
| Whole app       | `app.use(mw)`                            | JSON parsing, logging, CORS, helmet |
| A router        | `router.use(mw)` or `app.use('/p', mw, router)` | auth for an area            |
| One route       | `router.get('/x', mw, handler)`          | validation, upload, rate limit     |

```js
app.use('/admin', requireAuth, adminRouter);              // guard at mount time
router.post('/', validate(createUserSchema), createUser); // per-route
```

### router.param

Run logic whenever a route parameter appears, for example loading a record once:

```js
router.param('id', async (req, res, next, id) => {
  const user = await userService.findById(id);
  if (!user) return next(new NotFoundError('User'));
  req.user = user;
  next();
});

router.get('/:id', (req, res) => res.json(req.user));
router.put('/:id', (req, res) => { /* req.user already loaded */ });
```

`router.param` callbacks are local to the router where they are defined. Note: Express 5 still supports it, but many teams prefer explicit middleware for clarity.

---

## 5. Route Parameters and Nested Routers

Nested resources like `/users/:userId/posts` need the parent's parameter inside the child router. By default, a mounted router does not see the parent's params; enable `mergeParams`.

```js
// posts.routes.js
import { Router } from 'express';

const router = Router({ mergeParams: true });

router.get('/', (req, res) => {
  res.json({ userId: req.params.userId, posts: [] });
});

router.get('/:postId', (req, res) => {
  const { userId, postId } = req.params;
  res.json({ userId, postId });
});

export default router;
```

```js
// users.routes.js
import postsRouter from './posts.routes.js';

router.use('/:userId/posts', postsRouter);
```

```bash
curl localhost:3000/api/v1/users/7/posts
# {"userId":"7","posts":[]}

curl localhost:3000/api/v1/users/7/posts/12
# {"userId":"7","postId":"12"}
```

Without `mergeParams: true`, `req.params.userId` would be `undefined` in the child.

### Keep nesting shallow

Beyond two levels the URLs and code get unwieldy. A common guideline: nest only to express ownership (`/users/:id/posts`), then address the child directly (`/posts/:id`).

### Parameter patterns (Express 5 / path-to-regexp v8)

```js
router.get('/:id', ...);                  // required
router.get('/files{/:name}', ...);        // optional segment (Express 5 syntax)
router.get('/files/*path', ...);          // wildcard, named (Express 5)
router.get('/:id(\\d+)', ...);            // regex in param works in Express 4 only
```

In Express 5, regex sub-patterns in paths were removed; validate with middleware instead:

```js
router.get('/:id', (req, res, next) => {
  if (!/^\d+$/.test(req.params.id)) return next('route');
  next();
}, handler);
```

---

## 6. Chained Routes with router.route

`router.route(path)` creates one route object so you do not repeat the path for each method.

```js
router.route('/')
  .get(listUsers)
  .post(validate(createSchema), createUser);

router.route('/:id')
  .get(getUser)
  .put(validate(updateSchema), replaceUser)
  .patch(validate(patchSchema), updateUser)
  .delete(deleteUser);
```

Benefits: less typing, fewer typos, and all verbs for a resource are visible in one block. Add middleware to all methods with `.all()`:

```js
router.route('/:id')
  .all(requireAuth)
  .get(getUser)
  .delete(requireRole('admin'), deleteUser);
```

---

## 7. Modular Routes in Practice

A complete small module, written with Express 5 async handlers (use an `asyncHandler` wrapper on Express 4).

```js
// src/routes/todos.routes.js
import { Router } from 'express';
import * as todosController from '../controllers/todos.controller.js';
import { validate } from '../middleware/validate.js';
import { createTodoSchema, updateTodoSchema } from '../schemas/todo.schema.js';

const router = Router();

router.route('/')
  .get(todosController.list)
  .post(validate(createTodoSchema), todosController.create);

router.route('/:id')
  .get(todosController.getOne)
  .patch(validate(updateTodoSchema), todosController.update)
  .delete(todosController.remove);

export default router;
```

Rules for a good routes file:

- It only wires URLs to controllers and attaches middleware.
- No database calls, no business rules.
- Easy to read as a map of the API surface.

### Route table at a glance

| Method | Path        | Handler              | Status |
| ------ | ----------- | -------------------- | ------ |
| GET    | /todos      | `todosController.list`   | 200 |
| POST   | /todos      | `todosController.create` | 201 |
| GET    | /todos/:id  | `todosController.getOne` | 200/404 |
| PATCH  | /todos/:id  | `todosController.update` | 200/404 |
| DELETE | /todos/:id  | `todosController.remove` | 204/404 |

### Inspecting registered routes

Express does not offer a public route listing API; during development you can print them:

```js
function listRoutes(stack, prefix = '') {
  for (const layer of stack) {
    if (layer.route) {
      const methods = Object.keys(layer.route.methods).join(',').toUpperCase();
      console.log(methods.padEnd(7), prefix + layer.route.path);
    } else if (layer.name === 'router' && layer.handle.stack) {
      listRoutes(layer.handle.stack, prefix);   // prefix recovery from regexp is version-specific
    }
  }
}
```

For documentation prefer OpenAPI (see the REST API note).

---

## 8. The MVC Pattern in Express

**MVC** separates an application into:

- **Model**: data and business rules (schemas, domain logic, DB access).
- **View**: what the user sees (HTML templates, or JSON serialization for APIs).
- **Controller**: receives the request, calls the model, chooses the view/response.

```
Request -> Router -> Controller -> Model (DB) 
                         |             |
                         v             v
                       View  <---- data
Response <-------------- (template or JSON)
```

For a server-rendered site the view is a template (see the templates note). For a JSON API the "view" is the JSON shape (sometimes a serializer or DTO function).

### MVC folder layout

```
src/
├── models/
│   └── todo.model.js
├── views/            (templates, only for SSR apps)
├── controllers/
│   └── todos.controller.js
└── routes/
    └── todos.routes.js
```

### Model (example with a plain in-memory store)

```js
// src/models/todo.model.js
let nextId = 1;
const todos = new Map();

export const Todo = {
  all: () => [...todos.values()],
  find: (id) => todos.get(id) ?? null,
  create: ({ title }) => {
    const todo = { id: nextId++, title, done: false, createdAt: new Date().toISOString() };
    todos.set(todo.id, todo);
    return todo;
  },
  update: (id, patch) => {
    const todo = todos.get(id);
    if (!todo) return null;
    Object.assign(todo, patch);
    return todo;
  },
  delete: (id) => todos.delete(id),
};
```

### Controller

```js
// src/controllers/todos.controller.js
import { Todo } from '../models/todo.model.js';
import { NotFoundError } from '../errors/index.js';

export const list = (req, res) => {
  res.json(Todo.all());
};

export const getOne = (req, res) => {
  const todo = Todo.find(Number(req.params.id));
  if (!todo) throw new NotFoundError('Todo');
  res.json(todo);
};

export const create = (req, res) => {
  const todo = Todo.create(req.body);
  res.status(201).location(`/todos/${todo.id}`).json(todo);
};

export const update = (req, res) => {
  const todo = Todo.update(Number(req.params.id), req.body);
  if (!todo) throw new NotFoundError('Todo');
  res.json(todo);
};

export const remove = (req, res) => {
  if (!Todo.delete(Number(req.params.id))) throw new NotFoundError('Todo');
  res.status(204).end();
};
```

```bash
curl -i -X POST localhost:3000/todos -H 'Content-Type: application/json' -d '{"title":"Learn Router"}'
# HTTP/1.1 201 Created
# Location: /todos/1
# {"id":1,"title":"Learn Router","done":false,"createdAt":"2026-12-11T10:00:00.000Z"}

curl -i -X DELETE localhost:3000/todos/1
# HTTP/1.1 204 No Content

curl -i localhost:3000/todos/1
# HTTP/1.1 404 Not Found
# {"error":{"code":"NOT_FOUND","message":"Todo not found"}}
```

### Fat controllers and the next step

In real projects controllers grow: validation, permissions, orchestration, emails. MVC alone puts too much in controllers or models. The fix is adding a **service layer** and a **repository layer**, covered next.

---

## 9. Controllers, Services and Repositories

A layered (or "three-tier") backend keeps each concern in its own place.

```
HTTP layer        Router  ->  Controller     parses request, calls service, shapes response
Business layer                Service        rules, workflows, transactions, orchestration
Data layer                    Repository     queries, ORM/SQL, mapping rows to objects
```

Dependencies point **downward only**: controllers use services, services use repositories. A repository never imports a controller.

| Layer      | Knows about HTTP? | Knows about DB? | Responsibility                                   |
| ---------- | ----------------- | --------------- | ------------------------------------------------ |
| Router     | Yes               | No              | URL map and middleware wiring                    |
| Controller | Yes (`req`, `res`) | No             | Extract input, call service, send response       |
| Service    | No                | Via repository  | Business logic, authorization rules, workflows   |
| Repository | No                | Yes             | CRUD and queries, hides the database technology  |

### Repository

```js
// src/repositories/user.repository.js
import { pool } from '../db/pool.js';

export const userRepository = {
  async findById(id) {
    const { rows } = await pool.query('SELECT id, name, email FROM users WHERE id = $1', [id]);
    return rows[0] ?? null;
  },

  async findByEmail(email) {
    const { rows } = await pool.query('SELECT * FROM users WHERE email = $1', [email]);
    return rows[0] ?? null;
  },

  async list({ limit, offset }) {
    const { rows } = await pool.query(
      'SELECT id, name, email FROM users ORDER BY id LIMIT $1 OFFSET $2', [limit, offset]);
    return rows;
  },

  async create({ name, email, passwordHash }) {
    const { rows } = await pool.query(
      `INSERT INTO users (name, email, password_hash)
       VALUES ($1, $2, $3) RETURNING id, name, email`,
      [name, email, passwordHash]);
    return rows[0];
  },
};
```

Always use parameterized queries (`$1`, `$2`) to avoid SQL injection.

### Service

```js
// src/services/user.service.js
import bcrypt from 'bcrypt';
import { userRepository } from '../repositories/user.repository.js';
import { ConflictError, NotFoundError } from '../errors/index.js';

export const userService = {
  async getUser(id) {
    const user = await userRepository.findById(id);
    if (!user) throw new NotFoundError('User');
    return user;
  },

  async register({ name, email, password }) {
    if (await userRepository.findByEmail(email)) {
      throw new ConflictError('Email already registered', { field: 'email' });
    }
    const passwordHash = await bcrypt.hash(password, 12);
    return userRepository.create({ name, email, passwordHash });
  },

  async list({ page = 1, pageSize = 20 }) {
    return userRepository.list({ limit: pageSize, offset: (page - 1) * pageSize });
  },
};
```

### Controller

```js
// src/controllers/user.controller.js
import { userService } from '../services/user.service.js';

export const getUser = async (req, res) => {
  const user = await userService.getUser(Number(req.params.id));
  res.json(user);
};

export const register = async (req, res) => {
  const user = await userService.register(req.body);
  res.status(201).location(`/users/${user.id}`).json(user);
};

export const list = async (req, res) => {
  const page = Number(req.query.page ?? 1);
  res.json(await userService.list({ page }));
};
```

Controllers should be thin: translate HTTP to a function call and back. Rule of thumb: if you can describe what the code does without mentioning `req` or `res`, it belongs in a service.

### Why this pays off

- Swap Postgres for MongoDB by rewriting repositories only.
- Reuse `userService.register` from an HTTP route, a CLI script, a queue consumer and a test.
- Unit-test services with fake repositories, no HTTP involved.
- Authorization and business rules live in one place instead of every route.

### DTOs and serialization

Never return database rows blindly: you may leak `password_hash`. Map explicitly:

```js
// src/serializers/user.serializer.js
export const toUserDto = (u) => ({ id: u.id, name: u.name, email: u.email });
```

```js
res.json(toUserDto(user));
```

### Transactions across repositories

Services own transactions because they coordinate multiple repositories:

```js
async function placeOrder(userId, items) {
  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    const order = await orderRepo.create(client, userId);
    await orderItemRepo.createMany(client, order.id, items);
    await inventoryRepo.decrement(client, items);
    await client.query('COMMIT');
    return order;
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release();
  }
}
```

---

## 10. Configuration Management

Configuration (ports, database URLs, secrets, feature flags) must be separate from code and differ per environment, following the **12-factor** rule: store config in environment variables.

### Node 22 native `.env` support

```bash
node --env-file=.env src/server.js
# or in package.json: "start": "node --env-file=.env src/server.js"
```

Or use the `dotenv` package (`import 'dotenv/config'`).

```
# .env  (never commit; add to .gitignore)
NODE_ENV=development
PORT=3000
DATABASE_URL=postgres://user:pass@localhost:5432/app
JWT_SECRET=change-me
LOG_LEVEL=debug
```

Commit a `.env.example` listing the variable names without secrets.

### A validated config module

Fail fast at startup if config is wrong:

```js
// src/config/index.js
import { z } from 'zod';

const schema = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),
  PORT: z.coerce.number().int().positive().default(3000),
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(16),
  LOG_LEVEL: z.enum(['fatal', 'error', 'warn', 'info', 'debug', 'trace']).default('info'),
  CORS_ORIGIN: z.string().default('http://localhost:5173'),
});

const parsed = schema.safeParse(process.env);

if (!parsed.success) {
  console.error('Invalid environment configuration:', parsed.error.flatten().fieldErrors);
  process.exit(1);
}

const env = parsed.data;

export const config = Object.freeze({
  env: env.NODE_ENV,
  isProd: env.NODE_ENV === 'production',
  isTest: env.NODE_ENV === 'test',
  port: env.PORT,
  db: { url: env.DATABASE_URL },
  jwt: { secret: env.JWT_SECRET, expiresIn: '15m' },
  logLevel: env.LOG_LEVEL,
  corsOrigin: env.CORS_ORIGIN,
});
```

```bash
node src/server.js
# Invalid environment configuration: { DATABASE_URL: [ 'Required' ], JWT_SECRET: [ 'Required' ] }
# (process exits with code 1)
```

### Rules

- Read `process.env` in **one place** (the config module), import `config` elsewhere.
- Never commit secrets. Use a secret manager (AWS Secrets Manager, Vault, Doppler, cloud provider env settings) in production.
- Use different values per environment (dev, test, staging, production), not different code branches.
- Do not scatter `if (process.env.NODE_ENV === 'production')` everywhere; expose `config.isProd`.
- Keep numbers and booleans converted (`'3000'` is a string; `'false'` is truthy).

### Per-environment overrides

```js
const defaults = { pageSize: 20 };
const byEnv = {
  test: { pageSize: 5 },
  production: { pageSize: 50 },
}[config.env] ?? {};

export const settings = { ...defaults, ...byEnv };
```

---

## 11. Folder Structures

There is no single correct layout. Pick one that matches app size and keep it consistent.

### A. Layered (by technical role)

Good for small and medium apps, easy to understand.

```
my-api/
├── package.json
├── .env.example
├── src/
│   ├── server.js              # starts listening, graceful shutdown
│   ├── app.js                 # builds and exports the Express app
│   ├── config/
│   │   └── index.js
│   ├── routes/
│   │   ├── index.js
│   │   ├── users.routes.js
│   │   └── products.routes.js
│   ├── controllers/
│   ├── services/
│   ├── repositories/
│   ├── models/                # ORM models / schemas
│   ├── middleware/
│   │   ├── errorHandler.js
│   │   ├── notFound.js
│   │   ├── auth.js
│   │   └── validate.js
│   ├── schemas/               # validation schemas (Zod/Joi)
│   ├── errors/
│   ├── utils/
│   └── db/
│       ├── pool.js
│       └── migrations/
└── tests/
    ├── unit/
    └── integration/
```

Drawback: to change one feature (users) you touch files in six folders.

### B. Feature-based (modular, by domain)

Better for larger apps and teams: each feature folder is self-contained.

```
src/
├── server.js
├── app.js
├── config/
├── shared/
│   ├── middleware/
│   ├── errors/
│   └── utils/
├── db/
└── modules/
    ├── users/
    │   ├── users.routes.js
    │   ├── users.controller.js
    │   ├── users.service.js
    │   ├── users.repository.js
    │   ├── users.schema.js
    │   ├── users.dto.js
    │   └── users.test.js
    ├── products/
    │   └── ...
    └── orders/
        └── ...
```

Benefits: high cohesion, easy deletion or extraction to a microservice, clear ownership. Rule: a module exposes a small public interface (usually its router and some service functions); other modules should not reach into its repositories.

### C. Hexagonal / clean architecture (advanced)

Business logic at the center, free of frameworks; Express is just one adapter.

```
src/
├── domain/            entities, value objects, domain errors
├── application/       use cases (services), port interfaces
├── infrastructure/    db adapters, email, queues, config
└── interfaces/
    └── http/          express routes, controllers, middleware
```

Use when the domain is complex or multiple delivery mechanisms (HTTP, CLI, queue, gRPC) share logic. Overkill for CRUD apps.

### Naming conventions

- Files: `kebab-case` or `name.role.js` (`users.controller.js`).
- Consistent suffixes make search easy.
- One exported thing per file where practical; use `index.js` barrels sparingly (they hurt tree shaking and create circular imports).
- Use ES modules (`"type": "module"` in `package.json`) with explicit `.js` extensions in imports.

### Path aliases (optional)

Avoid `../../../` chains using the `imports` field in `package.json` (native in Node):

```json
{
  "type": "module",
  "imports": {
    "#config": "./src/config/index.js",
    "#shared/*": "./src/shared/*"
  }
}
```

```js
import { config } from '#config';
import { asyncHandler } from '#shared/utils/asyncHandler.js';
```

### package.json essentials for Node 22

```json
{
  "name": "my-api",
  "type": "module",
  "engines": { "node": ">=22" },
  "scripts": {
    "dev": "node --watch --env-file=.env src/server.js",
    "start": "node src/server.js",
    "test": "node --env-file=.env.test --test",
    "lint": "eslint ."
  }
}
```

`node --watch` replaces nodemon for most cases.

---

## 12. Separating app from server

Split building the app from starting the server into two files.

```js
// src/app.js: no listen() here
import express from 'express';
import helmet from 'helmet';
import cors from 'cors';
import { config } from './config/index.js';
import apiRouter from './routes/index.js';
import { notFound } from './middleware/notFound.js';
import { errorHandler } from './middleware/errorHandler.js';

export function createApp() {
  const app = express();

  app.disable('x-powered-by');
  app.set('trust proxy', 1);

  app.use(helmet());
  app.use(cors({ origin: config.corsOrigin }));
  app.use(express.json({ limit: '100kb' }));

  app.get('/healthz', (req, res) => res.json({ status: 'ok' }));
  app.use('/api/v1', apiRouter);

  app.use(notFound);
  app.use(errorHandler);

  return app;
}

export const app = createApp();
```

```js
// src/server.js: the only place that listens
import { app } from './app.js';
import { config } from './config/index.js';
import { pool } from './db/pool.js';

const server = app.listen(config.port, () => {
  console.log(`Listening on http://localhost:${config.port} (${config.env})`);
});

function shutdown(signal) {
  console.log(`${signal} received, closing...`);
  server.close(async () => {
    await pool.end();
    process.exit(0);
  });
  setTimeout(() => process.exit(1), 10_000).unref();
}

process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
```

```bash
npm run dev
# Listening on http://localhost:3000 (development)

curl localhost:3000/healthz
# {"status":"ok"}
```

### Why separate

1. **Testing**: tests import `app` and use supertest, which binds an ephemeral port. If `app.js` called `listen`, every test file would try to open port 3000 and fail with `EADDRINUSE`.
2. **Reuse**: the same app can be wrapped by serverless adapters (AWS Lambda, Vercel) which provide their own server.
3. **Control**: shutdown, clustering and lifecycle hooks belong with the server code.
4. **Fast tests**: no network port management or leftover handles.

### Health and readiness endpoints

```js
app.get('/healthz', (req, res) => res.json({ status: 'ok' }));          // liveness: process alive

app.get('/readyz', async (req, res) => {                                // readiness: dependencies up
  try {
    await pool.query('SELECT 1');
    res.json({ status: 'ready' });
  } catch {
    res.status(503).json({ status: 'unavailable' });
  }
});
```

Kubernetes and load balancers use these to route traffic.

---

## 13. Testing the Structure

With `app` exported, integration tests are short. Node 22 has a built-in test runner.

```bash
npm install -D supertest
```

```js
// tests/integration/todos.test.js
import { describe, it } from 'node:test';
import assert from 'node:assert/strict';
import request from 'supertest';
import { app } from '../../src/app.js';

describe('todos API', () => {
  it('creates and fetches a todo', async () => {
    const created = await request(app)
      .post('/api/v1/todos')
      .send({ title: 'Write tests' })
      .expect(201);

    assert.equal(created.body.title, 'Write tests');

    const fetched = await request(app).get(`/api/v1/todos/${created.body.id}`).expect(200);
    assert.deepEqual(fetched.body.id, created.body.id);
  });

  it('returns 404 for unknown todo', async () => {
    const res = await request(app).get('/api/v1/todos/9999');
    assert.equal(res.status, 404);
  });
});
```

```bash
npm test
# ✔ todos API > creates and fetches a todo (14ms)
# ✔ todos API > returns 404 for unknown todo (3ms)
# ℹ tests 2
# ℹ pass 2
# ℹ fail 0
```

### Unit testing a service with a fake repository

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { createUserService } from '../../src/services/user.service.js';

test('register rejects duplicate email', async () => {
  const fakeRepo = {
    findByEmail: async () => ({ id: 1 }),
    create: async () => { throw new Error('should not be called'); },
  };
  const service = createUserService({ userRepository: fakeRepo });

  await assert.rejects(
    () => service.register({ name: 'A', email: 'a@b.com', password: 'secret123' }),
    { code: 'CONFLICT' },
  );
});
```

The factory style used above is explained in the next section.

### Testing layers: the test pyramid

- Many **unit tests** for services and utilities (fast, no I/O).
- Some **integration tests** through HTTP with a test database.
- Few **end-to-end tests** against a deployed environment.

Use a separate database (or testcontainers, or transactions rolled back after each test) for integration tests, and set `NODE_ENV=test`.

---

## 14. Dependency Injection and Composition

Importing singletons (`import { userRepository } from ...`) is simple but couples layers to concrete implementations and makes mocking awkward. A lightweight alternative is **factory functions** that receive their dependencies.

```js
// src/modules/users/users.service.js
export function createUserService({ userRepository, hasher, mailer }) {
  return {
    async register({ name, email, password }) {
      if (await userRepository.findByEmail(email)) throw new ConflictError('Email taken');
      const user = await userRepository.create({ name, email, passwordHash: await hasher.hash(password) });
      await mailer.sendWelcome(user.email);
      return user;
    },
  };
}
```

```js
// src/modules/users/users.controller.js
export function createUserController({ userService }) {
  return {
    register: async (req, res) => {
      res.status(201).json(await userService.register(req.body));
    },
  };
}
```

```js
// src/modules/users/users.routes.js
import { Router } from 'express';

export function createUserRouter({ userController }) {
  const router = Router();
  router.post('/', userController.register);
  return router;
}
```

```js
// src/container.js: the composition root, the only place that wires concrete classes
import { pool } from './db/pool.js';
import { createUserRepository } from './modules/users/users.repository.js';
import { createUserService } from './modules/users/users.service.js';
import { createUserController } from './modules/users/users.controller.js';
import { createUserRouter } from './modules/users/users.routes.js';
import { bcryptHasher } from './infra/hasher.js';
import { smtpMailer } from './infra/mailer.js';

export function buildContainer(overrides = {}) {
  const userRepository = createUserRepository({ pool });
  const userService = createUserService({ userRepository, hasher: bcryptHasher, mailer: smtpMailer, ...overrides });
  const userController = createUserController({ userService });
  return { userRouter: createUserRouter({ userController }) };
}
```

```js
// app.js
export function createApp(overrides) {
  const { userRouter } = buildContainer(overrides);
  const app = express();
  app.use(express.json());
  app.use('/users', userRouter);
  return app;
}
```

Tests call `createApp({ mailer: fakeMailer })` to inject doubles. Frameworks such as Awilix, tsyringe, InversifyJS or NestJS automate this, but plain factories go a long way.

### Attaching request-scoped data

Pass per-request info (current user, request id) via `req` or `res.locals`, not via module-level variables, which would leak between concurrent requests. For deeper propagation (logging context) use `AsyncLocalStorage`:

```js
import { AsyncLocalStorage } from 'node:async_hooks';

export const als = new AsyncLocalStorage();

app.use((req, res, next) => {
  als.run({ requestId: req.id }, next);
});

// anywhere downstream:
const { requestId } = als.getStore() ?? {};
```

---

## 15. Scaling the Structure

### Signals that structure needs to evolve

- A controller exceeds roughly 150 lines or contains `if` ladders of business rules: extract a service.
- The same query appears in two places: extract a repository method.
- Services import each other in circles: introduce an events layer or merge/redraw boundaries.
- Deploy times and merge conflicts grow: move to feature modules.
- One module needs independent scaling: extract it to a separate service (with an API contract).

### Cross-cutting concerns

These belong in `shared/` or middleware, not inside business modules:

| Concern          | Where                                       |
| ---------------- | ------------------------------------------- |
| Auth             | middleware (`authenticate`, `authorize`)    |
| Validation       | schema + `validate` middleware              |
| Logging          | `pino-http` middleware + logger module      |
| Error handling   | error classes + central handler             |
| Rate limiting    | `express-rate-limit` middleware per router  |
| Pagination utils | `shared/utils/pagination.js`                |

### Events for decoupling modules

```js
import { EventEmitter } from 'node:events';
export const events = new EventEmitter();

// users.service.js
events.emit('user.registered', user);

// notifications module
events.on('user.registered', (user) => mailer.sendWelcome(user.email));
```

For reliability across processes use a queue (BullMQ, RabbitMQ, SQS), not in-memory events.

### Background jobs and workers

Keep job processors in a separate entry point (`src/worker.js`) that shares services and config but does not start Express. Scale API and worker processes independently.

### Monorepo option

For several services sharing code, use npm/pnpm workspaces:

```
repo/
├── packages/
│   ├── shared/      # types, utils
│   └── db/
└── apps/
    ├── api/
    └── worker/
```

### Process management

- One Node process uses one CPU core. Run multiple instances via a process manager (PM2 cluster mode), container replicas, or Node's `cluster` module behind a load balancer.
- Keep servers stateless: store sessions in Redis, uploads in object storage.

---

## 16. Common Mistakes

1. **Calling `listen` inside `app.js`.** Tests hit `EADDRINUSE`. Export the app, listen in `server.js`.
2. **Forgetting `mergeParams: true`** in nested routers, then wondering why `req.params.userId` is undefined.
3. **Putting business logic in routes or controllers.** It cannot be reused or unit tested easily.
4. **Returning raw DB rows.** Leaks internal fields like `password_hash`.
5. **Router mounted before body parser.** `req.body` is undefined. Register `express.json()` first.
6. **Error handler or 404 mounted before routers.** They never see failures.
7. **Reading `process.env` everywhere.** Centralize and validate in a config module.
8. **Committing `.env`.** Commit `.env.example` only; rotate any leaked secret.
9. **Circular imports** between services or between index barrels. Restructure or inject dependencies.
10. **Mounting a broad router before a specific one**, shadowing the specific routes.
11. **Using module-level mutable state for request data.** Requests run concurrently and will mix data.
12. **Over-engineering early.** Do not build hexagonal layers for a five-route app. Grow the structure when pain appears.
13. **Controllers calling repositories directly while some call services**: inconsistent layering makes rules unpredictable.
14. **Missing graceful shutdown.** In-flight requests and DB connections are cut abruptly on deploy.

---

## Quick Cheat Sheet

```js
// Router
const router = Router({ mergeParams: true });
router.use(mw);
router.route('/').get(list).post(create);
router.route('/:id').get(one).patch(update).delete(remove);
export default router;

// Mount
app.use('/api/v1/users', usersRouter);
router.use('/:userId/posts', postsRouter);     // nested, needs mergeParams in child

// req path info (GET /api/v1/users/42?x=1 mounted at /api/v1/users)
// req.baseUrl '/api/v1/users' | req.path '/42' | req.originalUrl full

// App / server split
export const app = createApp();                 // app.js
app.listen(config.port);                        // server.js only
```

| Layer      | Does                                 | Must not                     |
| ---------- | ------------------------------------ | ---------------------------- |
| Route      | Map URL to handler, attach middleware | Contain logic               |
| Controller | Parse req, call service, send res    | Query the database           |
| Service    | Business rules, transactions         | Touch `req`/`res`            |
| Repository | Queries and persistence              | Contain business decisions   |
| Config     | Read and validate env, export object | Be scattered across files    |

Structure choice: small app, layered by role; growing team, feature modules; complex domain, hexagonal. Always: separate `app` from `server`, validate config at startup, keep controllers thin.

---

## Practice Questions

**1. What is `express.Router` and how does it differ from `express()`?**

<details>
<summary>Answer</summary>

A Router is a mini-application holding middleware and routes but it cannot listen on a port or hold app-level settings. It is mounted into an app (or another router) with `use`. `express()` creates the full application with `listen`, settings and the top-level stack.
</details>

**2. A router is mounted with `app.use('/api/users', router)` and has `router.get('/:id')`. What are `req.baseUrl`, `req.path` and `req.originalUrl` for `GET /api/users/5?x=1`?**

<details>
<summary>Answer</summary>

`req.baseUrl` is `/api/users`, `req.path` is `/5`, and `req.originalUrl` is `/api/users/5?x=1` (`req.url` inside the router is `/5?x=1`).
</details>

**3. Why does `req.params.userId` come back `undefined` in a nested router and how do you fix it?**

<details>
<summary>Answer</summary>

By default child routers do not inherit parent route params. Create the child with `Router({ mergeParams: true })` so params from the mount path (`/:userId/posts`) are merged into `req.params`.
</details>

**4. What does `router.route('/:id').get(a).put(b).delete(c)` accomplish compared with three separate calls?**

<details>
<summary>Answer</summary>

It defines one route object for the path and chains handlers by method, avoiding repeated path strings and typos, and letting `.all()` add shared middleware for every verb on that path.
</details>

**5. Describe the responsibilities of a controller, a service and a repository.**

<details>
<summary>Answer</summary>

Controller: HTTP adapter that reads `req`, calls a service and sends `res`. Service: business rules and workflows, framework-agnostic, owns transactions. Repository: data access only, hides SQL/ORM details and returns plain objects. Dependencies flow controller to service to repository.
</details>

**6. Why separate `app.js` from `server.js`?**

<details>
<summary>Answer</summary>

So tests (supertest) and serverless adapters can import the app without binding a port. `server.js` handles `listen`, signals and graceful shutdown. It avoids `EADDRINUSE` and keeps tests fast and parallel-safe.
</details>

**7. How should configuration be handled in a production-ready Express app?**

<details>
<summary>Answer</summary>

Read environment variables in one module, validate them at startup (for example with Zod) and fail fast on errors, convert types, freeze the exported object, keep secrets out of git (use `.env.example` and a secret manager), and expose helpers like `config.isProd` instead of scattering `process.env` checks.
</details>

**8. Compare layered and feature-based folder structures. When would you switch?**

<details>
<summary>Answer</summary>

Layered groups by technical role (controllers/, services/), which is simple for small apps. Feature-based groups everything for a domain in one folder (modules/users/), giving cohesion and clearer ownership. Switch when changing one feature requires touching many folders, when several teams work in parallel, or when you may extract modules into services.
</details>

**9. What is wrong with this order? `app.use(notFound); app.use('/users', usersRouter); app.use(express.json());`**

<details>
<summary>Answer</summary>

Everything is out of order: `notFound` runs first and responds 404 to every request before routes are reached, and `express.json()` is registered after the router so `req.body` is undefined in user routes. The correct order is body parsers and other global middleware, then routers, then `notFound`, then the error handler.
</details>

**10. How does a factory-based dependency injection approach help testing?**

<details>
<summary>Answer</summary>

Services receive their dependencies (repositories, mailer, hasher) as parameters, so tests can pass in fakes without module mocking. A composition root builds the real graph in production, and `createApp(overrides)` lets integration tests swap specific pieces, keeping layers decoupled and tests fast and deterministic.
</details>
