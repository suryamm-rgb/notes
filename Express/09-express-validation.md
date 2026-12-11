# Express Validation

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Validate Input](#1-why-validate-input)
2. [Where Input Comes From](#2-where-input-comes-from)
3. [Manual Validation and Its Limits](#3-manual-validation-and-its-limits)
4. [Validation versus Sanitization](#4-validation-versus-sanitization)
5. [express-validator](#5-express-validator)
6. [Zod](#6-zod)
7. [Joi](#7-joi)
8. [Choosing a Library](#8-choosing-a-library)
9. [Schema Validation Middleware](#9-schema-validation-middleware)
10. [Custom Validators](#10-custom-validators)
11. [Sanitization in Depth](#11-sanitization-in-depth)
12. [Error Responses for Validation](#12-error-responses-for-validation)
13. [Validating Files, Headers and Other Sources](#13-validating-files-headers-and-other-sources)
14. [Validation in Layers](#14-validation-in-layers)
15. [Security Perspective](#15-security-perspective)
16. [Testing Validation](#16-testing-validation)
17. [Common Mistakes](#17-common-mistakes)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. Why Validate Input

**Never trust the client.** Anything arriving over HTTP can be missing, the wrong type, too large, malicious or simply a typo. Validation checks that incoming data matches what your code expects *before* it reaches business logic or the database.

Reasons:

1. **Correctness**: avoid `Cannot read properties of undefined`, `NaN`, wrong data saved.
2. **Security**: blocks injection (SQL/NoSQL), mass assignment, prototype pollution, oversized payload abuse, ReDoS.
3. **Clear feedback**: tell clients exactly which field is wrong (422 with details) instead of a generic 500.
4. **Stable contract**: the schema documents your API and can generate OpenAPI docs and TypeScript types.
5. **Data integrity**: consistent data in the database.

What happens without it:

```js
app.post('/users', async (req, res) => {
  const user = await db.users.insert(req.body);   // any shape, any fields, any size
  res.status(201).json(user);
});
```

```bash
curl -X POST localhost:3000/users -H 'Content-Type: application/json' \
  -d '{"name":{"$gt":""},"isAdmin":true,"email":123}'
# Saved as is: isAdmin set by the attacker, email is a number, name is an operator object
```

The golden rules:

- **Validate on the server**, even if the front end validates too (front-end checks are for UX only).
- **Allow-list** (accept only what you expect) instead of deny-list.
- **Validate early**, at the edge, so the rest of the code works with trusted, typed data.
- **Fail with 4xx and details**, never crash.

---

## 2. Where Input Comes From

Express exposes input from several places, all untrusted:

| Source          | Access               | Type at runtime                         |
| --------------- | -------------------- | --------------------------------------- |
| JSON body       | `req.body`           | any JSON value (object, array, primitive) or `undefined` in Express 5 if no parser matched |
| Form body       | `req.body`           | strings (or arrays/objects with `extended: true`) |
| Route params    | `req.params`         | strings                                 |
| Query string    | `req.query`          | string, array of strings (`?a=1&a=2`), or nested objects (extended parser) |
| Headers         | `req.headers`/`req.get()` | strings (lower-cased keys)         |
| Cookies         | `req.cookies` (cookie-parser) | strings                        |
| Uploaded files  | `req.file(s)` (multer) | metadata + buffer/path                |

Important consequences:

- **Everything from path and query is a string.** `/users/42` gives `'42'`. You must coerce numbers, booleans and dates.
- **Repeated query keys become arrays**: `?tag=a&tag=b` gives `['a','b']`, while `?tag=a` gives `'a'`. Code that calls `.toLowerCase()` on it throws for arrays.
- **Body may be missing**: Express 5 leaves `req.body` as `undefined` when no body was parsed.
- **Body may have extra fields** you never intended to accept.

```js
// GET /search?q=node&q=express
req.query.q   // ['node', 'express']  <- not a string!
```

Add body size limits and content-type restrictions at the parser level:

```js
app.use(express.json({ limit: '100kb', strict: true }));          // strict: only objects/arrays
app.use(express.urlencoded({ extended: false, limit: '100kb' }));
```

---

## 3. Manual Validation and Its Limits

Before libraries, understand what they automate.

```js
app.post('/users', (req, res) => {
  const { name, email, age } = req.body ?? {};
  const errors = [];

  if (typeof name !== 'string' || name.trim().length < 2) {
    errors.push({ field: 'name', message: 'Name must be at least 2 characters' });
  }
  if (typeof email !== 'string' || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
    errors.push({ field: 'email', message: 'Invalid email' });
  }
  if (age !== undefined && (!Number.isInteger(age) || age < 0 || age > 150)) {
    errors.push({ field: 'age', message: 'Age must be an integer between 0 and 150' });
  }

  if (errors.length) {
    return res.status(422).json({ error: { code: 'VALIDATION_ERROR', details: errors } });
  }

  res.status(201).json({ name: name.trim(), email: email.toLowerCase(), age });
});
```

```bash
curl -s -X POST localhost:3000/users -H 'Content-Type: application/json' -d '{"name":"A","email":"nope","age":-5}'
# {"error":{"code":"VALIDATION_ERROR","details":[
#   {"field":"name","message":"Name must be at least 2 characters"},
#   {"field":"email","message":"Invalid email"},
#   {"field":"age","message":"Age must be an integer between 0 and 150"}]}}
```

Problems with hand-rolled validation:

- Repetitive and easy to get inconsistent.
- Hard to reuse and compose (nested objects, arrays).
- Poor handling of unknown fields, coercion and transformation.
- No generated docs or types.
- Subtle mistakes (regex edge cases, `typeof null === 'object'`).

Libraries give you declarative schemas, built-in rules, consistent error formats, coercion and reuse. The three most common in the Express world are **express-validator**, **Zod** and **Joi**.

---

## 4. Validation versus Sanitization

Two related but different jobs.

| Aspect       | Validation                         | Sanitization                                |
| ------------ | ---------------------------------- | ------------------------------------------- |
| Question     | "Is this acceptable?"              | "Make this safe/clean"                       |
| Outcome      | Pass or reject with error          | Modified value                              |
| Examples     | is email, length 2 to 50, in enum  | trim, lowercase, strip HTML, normalize email, coerce to number |
| Failure mode | 4xx response                       | Usually silent change                       |

Order: **sanitize (normalize) then validate**, or use schemas that do both (`z.string().trim().toLowerCase().email()`), so `"  Asha@Example.com "` becomes valid `"asha@example.com"`.

Also distinguish **input validation** (shape/type/format) from **business validation** (does the email already exist? is the coupon valid? does the user own this resource?). The first happens in the middleware layer, the second in services (see section 14).

And **output encoding** is separate: sanitizing input is not a substitute for escaping output (HTML templates) or using parameterized queries (SQL).

---

## 5. express-validator

A set of middleware wrapping `validator.js`. You declare chains per field, run them in a middleware, then read the results.

```bash
npm install express-validator
```

### Basic usage

```js
import express from 'express';
import { body, param, query, validationResult, matchedData } from 'express-validator';

const app = express();
app.use(express.json());

app.post(
  '/users',
  [
    body('name').trim().isLength({ min: 2, max: 50 }).withMessage('Name must be 2 to 50 characters'),
    body('email').trim().isEmail().withMessage('Invalid email').normalizeEmail(),
    body('age').optional().isInt({ min: 0, max: 150 }).withMessage('Age must be 0 to 150').toInt(),
    body('password')
      .isLength({ min: 8 }).withMessage('Password must be at least 8 characters')
      .matches(/\d/).withMessage('Password must contain a number'),
  ],
  (req, res) => {
    const result = validationResult(req);
    if (!result.isEmpty()) {
      return res.status(422).json({
        error: {
          code: 'VALIDATION_ERROR',
          details: result.array().map((e) => ({ field: e.path, message: e.msg, location: e.location })),
        },
      });
    }

    const data = matchedData(req);      // only validated/sanitized fields, others dropped
    res.status(201).json({ name: data.name, email: data.email, age: data.age });
  },
);
```

```bash
curl -s -X POST localhost:3000/users -H 'Content-Type: application/json' \
  -d '{"name":" A ","email":"bad","password":"short"}'
# {"error":{"code":"VALIDATION_ERROR","details":[
#  {"field":"name","message":"Name must be 2 to 50 characters","location":"body"},
#  {"field":"email","message":"Invalid email","location":"body"},
#  {"field":"password","message":"Password must be at least 8 characters","location":"body"},
#  {"field":"password","message":"Password must contain a number","location":"body"}]}}

curl -s -X POST localhost:3000/users -H 'Content-Type: application/json' \
  -d '{"name":" Asha ","email":"Asha@Example.com","age":"30","password":"s3cretpass"}'
# {"name":"Asha","email":"asha@example.com","age":30}
```

### Key building blocks

| Function              | Purpose                                                      |
| --------------------- | ------------------------------------------------------------ |
| `body(field)`, `param()`, `query()`, `header()`, `cookie()` | Pick the location |
| `check(field)`        | Search all locations                                         |
| `checkSchema({...})`  | Schema-style declaration                                     |
| `validationResult(req)` | Collect errors                                             |
| `matchedData(req)`    | Get only validated (and sanitized) data                       |
| `.optional()`         | Skip validation when missing (options: `values: 'falsy'`/`'null'`) |
| `.bail()`             | Stop the chain on first failure for that field               |
| `.withMessage(msg)`   | Message for the previous validator                           |
| `.not()`, `.if()`     | Negate or run conditionally                                  |
| `.isArray()`, wildcard `items.*.id` | Validate arrays and nested data                 |
| `.custom(fn)`         | Your own validator (sync or async)                           |
| `.run(req)`           | Execute a chain imperatively                                 |

### Common validators and sanitizers

```js
body('email').isEmail().normalizeEmail();
body('url').isURL({ protocols: ['https'], require_protocol: true });
body('uuid').isUUID(4);
body('age').isInt({ min: 18 }).toInt();
body('price').isFloat({ gt: 0 }).toFloat();
body('active').isBoolean().toBoolean();
body('role').isIn(['user', 'admin']);
body('birthday').isISO8601().toDate();
body('phone').isMobilePhone('en-IN');
body('slug').matches(/^[a-z0-9-]+$/);
body('bio').optional().isString().trim().escape().isLength({ max: 500 });
body('tags').isArray({ min: 1, max: 10 });
body('tags.*').isString().trim().isLength({ min: 1, max: 20 });
```

### Params and query

```js
router.get(
  '/users/:id',
  param('id').isUUID().withMessage('id must be a UUID'),
  handleValidation,
  getUser,
);

router.get(
  '/books',
  query('page').optional().isInt({ min: 1 }).toInt(),
  query('limit').optional().isInt({ min: 1, max: 100 }).toInt(),
  query('sort').optional().isIn(['title', '-title', 'year', '-year']),
  handleValidation,
  listBooks,
);
```

### Reusable middleware to finish the chain

```js
// middleware/handleValidation.js
import { validationResult } from 'express-validator';

export function handleValidation(req, res, next) {
  const result = validationResult(req);
  if (result.isEmpty()) return next();

  res.status(422).json({
    error: {
      code: 'VALIDATION_ERROR',
      message: 'Request validation failed',
      details: result.array({ onlyFirstError: true }).map((e) => ({
        field: e.path,
        message: e.msg,
        location: e.location,
      })),
    },
  });
}
```

`onlyFirstError: true` returns only the first error per field.

### Schema style: checkSchema

```js
import { checkSchema } from 'express-validator';

export const createUserValidation = checkSchema({
  name: {
    in: ['body'],
    trim: true,
    isLength: { options: { min: 2, max: 50 }, errorMessage: 'Name must be 2 to 50 characters' },
  },
  email: {
    in: ['body'],
    isEmail: { errorMessage: 'Invalid email' },
    normalizeEmail: true,
  },
  age: {
    in: ['body'],
    optional: true,
    isInt: { options: { min: 0, max: 150 }, errorMessage: 'Invalid age' },
    toInt: true,
  },
});

router.post('/', createUserValidation, handleValidation, createUser);
```

### Nested objects and arrays

```js
body('address').isObject(),
body('address.city').notEmpty(),
body('address.zip').matches(/^\d{6}$/),
body('items').isArray({ min: 1 }),
body('items.*.productId').isUUID(),
body('items.*.quantity').isInt({ min: 1 }).toInt(),
```

### Conditional validation

```js
body('companyName')
  .if(body('accountType').equals('business'))
  .notEmpty().withMessage('companyName required for business accounts'),
```

### Strict-mode caveats

- express-validator **does not reject unknown fields**. Use `matchedData(req)` to read only validated ones, or add a check for extras.
- It does not give you TypeScript types.
- Validators run on the raw value type: `isInt` on a number works because the library converts values to strings internally; `isString()` helps when you need real type safety.

---

## 6. Zod

**Zod** is a TypeScript-first schema library: you declare a schema once and get runtime validation, parsing/transformation and (in TypeScript) static types via `z.infer`. It works equally well in plain JavaScript. Currently Zod 4 is current; the core API below works in 3 and 4 (differences noted).

```bash
npm install zod
```

### Defining schemas

```js
import { z } from 'zod';

export const createUserSchema = z.object({
  name: z.string().trim().min(2, 'Name must be at least 2 characters').max(50),
  email: z.string().trim().toLowerCase().email('Invalid email'),
  age: z.number().int().min(0).max(150).optional(),
  password: z.string().min(8).regex(/\d/, 'Password must contain a number'),
  role: z.enum(['user', 'admin']).default('user'),
  tags: z.array(z.string().trim().min(1)).max(10).default([]),
  address: z.object({
    city: z.string().min(1),
    zip: z.string().regex(/^\d{6}$/),
  }).optional(),
}).strict();          // reject unknown keys instead of silently stripping
```

In Zod 4 you can also use top-level helpers such as `z.email()`, `z.uuid()`, `z.url()`; the chained forms (`z.string().email()`) still work.

### Parsing

```js
// throws ZodError on failure
const user = createUserSchema.parse(input);

// never throws, returns a result object
const result = createUserSchema.safeParse(input);
if (!result.success) {
  console.log(result.error.issues);
} else {
  console.log(result.data);    // typed, transformed, defaults applied
}

// async (for async refinements)
await schema.parseAsync(input);
await schema.safeParseAsync(input);
```

Behavior by default: unknown keys are **stripped** from `z.object` output (use `.strict()` to reject, `.passthrough()` to keep).

### Example run

```js
const result = createUserSchema.safeParse({
  name: ' A ',
  email: 'NOPE',
  password: 'short',
  extra: 'field',
});

console.log(result.error.issues.map((i) => ({ path: i.path.join('.'), message: i.message, code: i.code })));
// [
//   { path: 'name',     message: 'Name must be at least 2 characters', code: 'too_small' },
//   { path: 'email',    message: 'Invalid email',                      code: 'invalid_format' },
//   { path: 'password', message: 'Too small: expected string to have >=8 characters', code: 'too_small' },
//   { path: '',         message: "Unrecognized key: \"extra\"",        code: 'unrecognized_keys' }
// ]
// (exact message wording differs between Zod 3 and Zod 4)
```

### Coercion for query and params

Strings from the URL need conversion. Use `z.coerce`:

```js
export const listBooksQuery = z.object({
  page: z.coerce.number().int().min(1).default(1),
  limit: z.coerce.number().int().min(1).max(100).default(20),
  sort: z.enum(['title', '-title', 'year', '-year']).default('-year'),
  q: z.string().trim().min(1).optional(),
  inStock: z.enum(['true', 'false']).transform((v) => v === 'true').optional(),
});

listBooksQuery.parse({ page: '2', limit: '10' });
// { page: 2, limit: 10, sort: '-year' }
```

Careful: `z.coerce.boolean()` turns any non-empty string, including `"false"`, into `true`. Parse booleans from enums of `'true' | 'false'` as above.

For arrays in query strings (`?tag=a` vs `?tag=a&tag=b`):

```js
const toArray = (v) => (v === undefined ? undefined : Array.isArray(v) ? v : [v]);
z.preprocess(toArray, z.array(z.string()).max(10).optional());
```

### Transform, refine, superRefine

```js
const signup = z.object({
  password: z.string().min(8),
  confirmPassword: z.string(),
  birthDate: z.coerce.date(),
}).refine((d) => d.password === d.confirmPassword, {
  message: 'Passwords do not match',
  path: ['confirmPassword'],            // attach the error to this field
}).refine((d) => Date.now() - d.birthDate.getTime() >= 18 * 365 * 24 * 3600 * 1000, {
  message: 'Must be at least 18',
  path: ['birthDate'],
});

const slugify = z.string().transform((s) => s.toLowerCase().replace(/\s+/g, '-'));

const range = z.object({ from: z.number(), to: z.number() }).superRefine((v, ctx) => {
  if (v.to < v.from) {
    ctx.addIssue({ code: 'custom', message: '"to" must be >= "from"', path: ['to'] });
  }
});
```

### Reusing and composing

```js
const base = createUserSchema.omit({ password: true });
const updateUserSchema = createUserSchema.partial().omit({ password: true });   // PATCH: all optional
const idParam = z.object({ id: z.string().uuid() });

const publicUser = base.pick({ name: true, email: true });
const withId = base.extend({ id: z.string().uuid() });
const merged = schemaA.merge(schemaB);   // Zod 4: schemaA.extend(schemaB.shape)
```

### Discriminated unions

```js
const notification = z.discriminatedUnion('type', [
  z.object({ type: z.literal('email'), address: z.string().email() }),
  z.object({ type: z.literal('sms'), phone: z.string().regex(/^\+\d{10,15}$/) }),
]);
```

### TypeScript inference

```ts
type CreateUserInput = z.infer<typeof createUserSchema>;   // output type
type CreateUserRaw = z.input<typeof createUserSchema>;     // input type before transforms/defaults
```

### Formatting errors

```js
const flat = result.error.flatten();            // Zod 3 and 4 (deprecated in 4)
// { formErrors: [], fieldErrors: { name: ['...'], email: ['...'] } }

import { z } from 'zod';
z.treeifyError(result.error);      // Zod 4
z.prettifyError(result.error);     // Zod 4: human-readable multi-line string
```

---

## 7. Joi

**Joi** (from the hapi ecosystem) is a mature, expressive schema validator with a fluent API and rich error messages. It is JavaScript-first.

```bash
npm install joi
```

### Defining schemas

```js
import Joi from 'joi';

export const createUserSchema = Joi.object({
  name: Joi.string().trim().min(2).max(50).required(),
  email: Joi.string().trim().lowercase().email().required(),
  age: Joi.number().integer().min(0).max(150),
  password: Joi.string().min(8).pattern(/\d/).required()
    .messages({ 'string.pattern.base': 'Password must contain a number' }),
  role: Joi.string().valid('user', 'admin').default('user'),
  tags: Joi.array().items(Joi.string().trim().min(1)).max(10).default([]),
  address: Joi.object({
    city: Joi.string().required(),
    zip: Joi.string().pattern(/^\d{6}$/).required(),
  }),
  confirmPassword: Joi.valid(Joi.ref('password')).required()
    .messages({ 'any.only': 'Passwords do not match' }),
});
```

Joi fields are **optional by default**; add `.required()`. Joi also **converts types by default** (`"30"` to `30`) unless `convert: false`.

### Validating

```js
const { error, value } = createUserSchema.validate(req.body, {
  abortEarly: false,        // collect all errors, not just the first
  stripUnknown: true,       // remove unknown keys (or allowUnknown: true to keep)
  convert: true,            // default
});

if (error) {
  const details = error.details.map((d) => ({
    field: d.path.join('.'),
    message: d.message,
    type: d.type,
  }));
  // respond 422 with details
}
```

Sample output:

```js
createUserSchema.validate({ name: 'A', email: 'x', password: 'abc' }, { abortEarly: false }).error.details.map((d) => d.message);
// [
//   '"name" length must be at least 2 characters long',
//   '"email" must be a valid email',
//   '"password" length must be at least 8 characters long',
//   'Password must contain a number',
//   '"confirmPassword" is required'
// ]
```

### Useful Joi features

```js
Joi.string().valid('a', 'b');                         // enum
Joi.alternatives().try(Joi.string(), Joi.number());   // union
Joi.when('type', { is: 'business', then: Joi.required(), otherwise: Joi.forbidden() });
Joi.object().keys({...}).or('email', 'phone');        // at least one
Joi.object().xor('email', 'phone');                   // exactly one
Joi.string().custom((value, helpers) => {
  if (value.includes('admin')) return helpers.error('any.invalid');
  return value;
});
Joi.date().iso().min('now');
Joi.string().uuid({ version: 'uuidv4' });
Joi.extend(...)                                        // custom types
```

### Async validation

```js
const schema = Joi.object({
  email: Joi.string().email().external(async (value) => {
    if (await userRepo.findByEmail(value)) throw new Error('Email already used');
    return value;
  }),
});

await schema.validateAsync(input, { abortEarly: false });
```

### Express middleware with Joi

```js
export const validateJoi = (schema, source = 'body') => (req, res, next) => {
  const { error, value } = schema.validate(req[source], { abortEarly: false, stripUnknown: true });
  if (error) {
    return res.status(422).json({
      error: {
        code: 'VALIDATION_ERROR',
        message: 'Validation failed',
        details: error.details.map((d) => ({ field: d.path.join('.'), message: d.message })),
      },
    });
  }
  Object.defineProperty(req, source, { value, writable: true, configurable: true });   // see Express 5 note, section 9
  next();
};
```

---

## 8. Choosing a Library

| Aspect                   | express-validator                | Zod                                    | Joi                                |
| ------------------------ | -------------------------------- | -------------------------------------- | ---------------------------------- |
| Style                    | Middleware chains per field      | Schema objects, parse/safeParse        | Schema objects, validate           |
| Express integration      | Native middleware                | Write a tiny middleware                | Write a tiny middleware            |
| TypeScript inference     | No                               | Excellent (`z.infer`)                  | Limited                            |
| Transform/coerce         | Sanitizers (`toInt`, `trim`)     | `transform`, `coerce`, `preprocess`    | Automatic conversion               |
| Unknown fields           | Not rejected                     | Strip by default, `.strict()` rejects  | Rejected by default, `stripUnknown`|
| Reuse across front/back  | Hard                             | Easy (shared package)                  | Possible (works in browsers)       |
| Async rules              | `.custom(async)`                 | `refine` + `parseAsync`                | `.external()`, `validateAsync`     |
| Ecosystem                | Express only                     | Wide (tRPC, React Hook Form, OpenAPI)  | Wide (hapi, general Node)          |
| Learning curve           | Gentle                           | Gentle                                 | Gentle                             |

Guidance:

- **TypeScript project or shared schemas with a front end**: Zod.
- **Existing Joi codebase or need rich rule composition (`xor`, `when`)**: Joi.
- **Quick additions to an existing JS Express app, form-style input, built-in sanitizers**: express-validator.
- Alternatives: **Valibot** (tiny, tree-shakeable), **ArkType**, **TypeBox/Ajv** (JSON Schema, great for OpenAPI and speed), **Yup**.

Pick one per project and use it everywhere.

---

## 9. Schema Validation Middleware

The cleanest pattern: a generic middleware that takes a schema per request part and either rejects or replaces the input with validated data.

### Zod middleware

```js
// middleware/validate.js
import { ZodError } from 'zod';

export const validate = (schemas) => (req, res, next) => {
  try {
    const parsed = {};

    for (const key of ['params', 'query', 'body', 'headers']) {
      if (!schemas[key]) continue;
      parsed[key] = schemas[key].parse(req[key]);
    }

    req.valid = parsed;      // carry validated data separately; see note below
    next();
  } catch (err) {
    if (err instanceof ZodError) {
      return next(new ValidationError(
        err.issues.map((i) => ({
          field: i.path.join('.'),
          message: i.message,
          code: i.code,
        })),
      ));
    }
    next(err);
  }
};
```

Usage:

```js
import { z } from 'zod';
import { validate } from '../middleware/validate.js';

const idParam = z.object({ id: z.uuid() });

router.get('/:id', validate({ params: idParam }), async (req, res) => {
  const user = await userService.getUser(req.valid.params.id);
  res.json(user);
});

router.post('/', validate({ body: createUserSchema }), async (req, res) => {
  const user = await userService.register(req.valid.body);     // trusted, typed, transformed
  res.status(201).json(user);
});

router.get('/', validate({ query: listUsersQuery }), async (req, res) => {
  res.json(await userService.list(req.valid.query));          // page and limit are numbers
});
```

```bash
curl -s -X POST localhost:3000/api/v1/users -H 'Content-Type: application/json' -d '{"name":"A"}'
# HTTP 422
# {"error":{"code":"VALIDATION_ERROR","message":"Validation failed","details":[
#   {"field":"name","message":"Name must be at least 2 characters","code":"too_small"},
#   {"field":"email","message":"Invalid input: expected string, received undefined","code":"invalid_type"},
#   {"field":"password","message":"Invalid input: expected string, received undefined","code":"invalid_type"}]}}

curl -s 'localhost:3000/api/v1/users?page=abc'
# HTTP 422
# {"error":{"code":"VALIDATION_ERROR","details":[{"field":"page","message":"Invalid input: expected number, received NaN","code":"invalid_type"}]}}
```

### Why `req.valid` instead of overwriting `req.query`

In **Express 5**, `req.query` is a getter, computed from the URL on each access, and cannot be assigned: `req.query = parsed` has no effect (or throws in strict mode). `req.body` and `req.params` are assignable. A reliable approach is to store validated data on a custom property (`req.valid`, `res.locals.valid`) or define the property:

```js
Object.defineProperty(req, 'query', { value: parsed.query, writable: true, configurable: true, enumerable: true });
```

TypeScript users declare `req.valid` via module augmentation.

### Generic factory for express-validator

```js
import { validationResult, matchedData } from 'express-validator';

export const runValidations = (validations) => async (req, res, next) => {
  for (const v of validations) {
    await v.run(req);                   // run chains imperatively
  }
  const errors = validationResult(req);
  if (errors.isEmpty()) {
    req.valid = matchedData(req);
    return next();
  }
  next(new ValidationError(errors.array({ onlyFirstError: true }).map((e) => ({ field: e.path, message: e.msg }))));
};
```

Throwing/forwarding a `ValidationError` lets the central error handler (see the error handling note) format the response, so validation errors look like every other error.

### Keep schemas close to routes

```
modules/users/
├── users.routes.js
├── users.schema.js      <- Zod schemas
├── users.controller.js
└── users.service.js
```

Export the inferred types for the controller and service (TypeScript) so they never go out of sync with the schema.

### Validating response data (optional)

For critical APIs validate outgoing data in tests (or in dev) to catch leaks:

```js
const publicUserSchema = z.object({ id: z.uuid(), name: z.string(), email: z.email() }).strict();
res.json(publicUserSchema.parse(user));      // throws if a field like passwordHash sneaks in
```

---

## 10. Custom Validators

Built-in rules cover shape; custom rules cover your domain.

### express-validator custom

```js
import { body } from 'express-validator';

body('email')
  .isEmail().bail()
  .custom(async (value) => {
    const existing = await userRepository.findByEmail(value);
    if (existing) throw new Error('E-mail already in use');   // the message becomes the error
    return true;
  });

body('passwordConfirmation').custom((value, { req }) => {
  if (value !== req.body.password) throw new Error('Passwords do not match');
  return true;
});

body('startDate').custom((value, { req }) => new Date(value) < new Date(req.body.endDate))
  .withMessage('startDate must be before endDate');
```

`.bail()` stops the chain if the previous validator fails, so you do not hit the database for an invalid email.

Reusable custom validator:

```js
const isStrongPassword = (value) => {
  const checks = [/[a-z]/, /[A-Z]/, /\d/, /[^\w\s]/];
  if (value.length < 12 || !checks.every((re) => re.test(value))) {
    throw new Error('Password must be 12+ characters with upper, lower, digit and symbol');
  }
  return true;
};

body('password').custom(isStrongPassword);
```

Express-validator also ships `isStrongPassword()` with scoring options.

### Zod refinements and reusable schemas

```js
const phone = z.string().regex(/^\+\d{10,15}$/, 'Use international format like +919876543210');

const strongPassword = z.string()
  .min(12)
  .refine((v) => /[a-z]/.test(v) && /[A-Z]/.test(v) && /\d/.test(v) && /[^\w\s]/.test(v), {
    message: 'Password needs upper, lower, digit and symbol',
  });

const objectId = z.string().regex(/^[a-f\d]{24}$/i, 'Invalid ObjectId');

// async refinement (use parseAsync / safeParseAsync)
const uniqueEmail = z.string().email().refine(
  async (email) => !(await userRepository.findByEmail(email)),
  { message: 'Email already in use' },
);

// cross-field with path
const dateRange = z.object({ start: z.coerce.date(), end: z.coerce.date() })
  .refine((v) => v.end >= v.start, { message: 'end must be after start', path: ['end'] });
```

Remember to use `await schema.parseAsync(...)` when any refinement is async, otherwise Zod throws.

### Joi custom

```js
const noProfanity = Joi.string().custom((value, helpers) => {
  if (/badword/i.test(value)) return helpers.message('Please keep it civil');
  return value;
}, 'profanity filter');

const extended = Joi.extend((joi) => ({
  type: 'objectId',
  base: joi.string().pattern(/^[a-f\d]{24}$/i),
  messages: { 'objectId.base': '{{#label}} must be a valid ObjectId' },
}));
```

### Where uniqueness checks belong

A pre-check like "email exists?" gives a nice message but has a **race condition** (two requests can pass the check simultaneously). Always back it with a database unique constraint and translate the constraint violation (e.g. Postgres code `23505`) into a 409 in the service layer. Treat the validator check as a UX nicety, not the guarantee.

---

## 11. Sanitization in Depth

Sanitization transforms input into a safe, normalized form.

### Normalization

| Goal                     | express-validator          | Zod                                     | Joi                       |
| ------------------------ | -------------------------- | --------------------------------------- | ------------------------- |
| Trim whitespace          | `.trim()`                  | `z.string().trim()`                     | `Joi.string().trim()`     |
| Lowercase email          | `.normalizeEmail()`        | `.toLowerCase()`                        | `.lowercase()`            |
| String to number         | `.toInt()`, `.toFloat()`   | `z.coerce.number()`                     | automatic                 |
| String to boolean        | `.toBoolean()`             | enum + `transform`                      | `Joi.boolean()` accepts `'true'` |
| String to date           | `.toDate()`                | `z.coerce.date()`                       | `Joi.date()`              |
| Strip unknown keys       | `matchedData`              | default behavior of `z.object`          | `stripUnknown: true`      |
| Escape HTML characters   | `.escape()`                | custom transform                        | custom                    |

### HTML and XSS

Two defenses, use both:

1. **Escape on output**: template engines escape by default (`<%= %>`, `{{ }}`). JSON APIs return data as is; the client must render it safely (React escapes automatically).
2. **Sanitize on input only when you must accept HTML** (rich text): allow-list tags with a real sanitizer, not regexes.

```bash
npm install sanitize-html
```

```js
import sanitizeHtml from 'sanitize-html';

const cleanBio = sanitizeHtml(req.body.bio, {
  allowedTags: ['b', 'i', 'em', 'strong', 'a', 'p', 'ul', 'ol', 'li', 'br'],
  allowedAttributes: { a: ['href'] },
  allowedSchemes: ['http', 'https', 'mailto'],
});
```

```js
sanitizeHtml('<p>Hi <script>alert(1)</script><a href="javascript:evil()">x</a></p>', opts);
// '<p>Hi <a>x</a></p>'
```

Do not blindly `.escape()` everything on input in a JSON API: you would store `&lt;` in your database and show garbled text elsewhere. Escape at output, per context.

### NoSQL injection

Objects where strings are expected can become query operators:

```bash
curl -X POST localhost:3000/login -H 'Content-Type: application/json' \
  -d '{"email":{"$ne":null},"password":{"$ne":null}}'
# With User.findOne({ email: req.body.email, password: ... }) this can log in as the first user!
```

Fix by validating types (`z.string()`), not by hoping. `express-mongo-sanitize` removes `$` keys but schema validation is the primary defense.

### SQL injection

Validation does not replace parameterized queries:

```js
// NEVER
db.query(`SELECT * FROM users WHERE email = '${email}'`);

// ALWAYS
db.query('SELECT * FROM users WHERE email = $1', [email]);
```

### Prototype pollution and mass assignment

- Schemas that **strip or reject unknown keys** prevent `{"__proto__": {...}}` and `{"isAdmin": true}` from reaching your model.
- Never `Object.assign(user, req.body)` or `User.create(req.body)` without a whitelist.

```js
const updateProfile = z.object({ name: z.string().optional(), bio: z.string().optional() }).strict();
```

### Path traversal and URLs

```js
const filename = z.string().regex(/^[\w.-]+$/).refine((n) => !n.includes('..'));
const callbackUrl = z.url().refine((u) => ['https:'].includes(new URL(u).protocol));   // no javascript:/file:
```

For server-side fetches of user-supplied URLs guard against SSRF (block private IP ranges).

### Unicode and length

Use `.normalize('NFC')` for usernames to avoid look-alike duplicates, and measure length limits in a way suitable to the field (bytes for storage columns, characters or grapheme clusters for UI limits).

---

## 12. Error Responses for Validation

Validation errors should be consistent, complete and machine-readable.

### Status code

Use **422 Unprocessable Content** (or 400) for semantic validation failures and 400 for malformed JSON. Pick one convention and document it.

### Recommended body

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": [
      { "field": "email", "location": "body", "message": "Invalid email", "code": "invalid_format" },
      { "field": "age", "location": "body", "message": "Must be at least 18", "code": "too_small" }
    ],
    "requestId": "7f1b0b4e-0f64-4c9d-9c53-0a3d8f5a2d11"
  }
}
```

- `field` uses dot or JSON-pointer paths for nesting: `address.zip`, `items.0.quantity`.
- Return **all** errors in one response.
- Keep messages client-safe and, where useful, translatable (stable `code` for i18n).
- Do not echo sensitive values (passwords) in error output.

### Implementing `ValidationError` with the central handler

```js
// errors/ValidationError.js
import { AppError } from './AppError.js';

export class ValidationError extends AppError {
  constructor(details, message = 'Request validation failed') {
    super(message, { status: 422, code: 'VALIDATION_ERROR', details });
  }
}
```

```js
// converters for each library
export const fromZod = (zodError, location = 'body') =>
  new ValidationError(zodError.issues.map((i) => ({
    field: i.path.join('.'),
    location,
    message: i.message,
    code: i.code,
  })));

export const fromJoi = (joiError, location = 'body') =>
  new ValidationError(joiError.details.map((d) => ({
    field: d.path.join('.'),
    location,
    message: d.message.replace(/"/g, ''),
    code: d.type,
  })));

export const fromExpressValidator = (result) =>
  new ValidationError(result.array({ onlyFirstError: true }).map((e) => ({
    field: e.path,
    location: e.location,
    message: e.msg,
  })));
```

Then every validator ends up in the same format:

```bash
curl -i -X POST localhost:3000/api/v1/users -H 'Content-Type: application/json' -d '{"email":"nope"}'
# HTTP/1.1 422 Unprocessable Content
# Content-Type: application/json; charset=utf-8
# {"error":{"code":"VALIDATION_ERROR","message":"Request validation failed",
#   "details":[{"field":"name","location":"body","message":"Invalid input: expected string, received undefined","code":"invalid_type"},
#              {"field":"email","location":"body","message":"Invalid email","code":"invalid_format"}],
#   "requestId":"..."}}
```

### Problem Details variant

```json
{
  "type": "https://api.example.com/problems/validation-error",
  "title": "Validation failed",
  "status": 422,
  "errors": [{ "pointer": "/email", "detail": "Invalid email" }]
}
```

### Malformed JSON

`express.json()` throws a `SyntaxError` with `err.status === 400` and `err.type === 'entity.parse.failed'` before any schema runs. Handle it in the error handler:

```js
if (err.type === 'entity.parse.failed') {
  return res.status(400).json({ error: { code: 'INVALID_JSON', message: 'Request body is not valid JSON' } });
}
```

```bash
curl -i -X POST localhost:3000/api/v1/users -H 'Content-Type: application/json' -d '{bad'
# HTTP/1.1 400 Bad Request
# {"error":{"code":"INVALID_JSON","message":"Request body is not valid JSON"}}
```

And handle missing or wrong `Content-Type`: in Express 5, `req.body` is `undefined`, so a schema expecting an object will report a type error; consider returning `415` when a body is required but the content type is not JSON.

---

## 13. Validating Files, Headers and Other Sources

### Headers

```js
const authHeader = z.object({
  authorization: z.string().regex(/^Bearer\s[\w-]+\.[\w-]+\.[\w-]+$/, 'Expected a Bearer JWT'),
  'content-type': z.string().startsWith('application/json').optional(),
}).loose();    // Zod 4: .loose() (was passthrough in Zod 3); headers contain many other keys

router.get('/me', validate({ headers: authHeader }), me);
```

Header names are lower-cased in Node.

### Cookies

```js
body('csrf').equals(req.cookies.csrf)
```

Prefer signed cookies (`cookie-parser` with a secret) and `httpOnly`, `secure`, `sameSite` flags for session cookies.

### File uploads (multer)

```bash
npm install multer file-type
```

```js
import multer from 'multer';
import { fileTypeFromBuffer } from 'file-type';

const upload = multer({
  storage: multer.memoryStorage(),
  limits: { fileSize: 2 * 1024 * 1024, files: 1 },          // 2 MB, one file
  fileFilter(req, file, cb) {
    if (!['image/png', 'image/jpeg', 'image/webp'].includes(file.mimetype)) {
      return cb(new BadRequestError('Only PNG, JPEG or WebP images are allowed'));
    }
    cb(null, true);
  },
});

router.post('/avatar', upload.single('avatar'), async (req, res) => {
  if (!req.file) throw new BadRequestError('avatar file is required');

  // the client-declared mimetype can be faked: verify the actual content
  const type = await fileTypeFromBuffer(req.file.buffer);
  if (!type || !['image/png', 'image/jpeg', 'image/webp'].includes(type.mime)) {
    throw new BadRequestError('File content does not match an allowed image type');
  }

  const name = `${crypto.randomUUID()}.${type.ext}`;       // never trust the original filename
  await storage.save(name, req.file.buffer);
  res.status(201).json({ url: `/uploads/${name}` });
});
```

```bash
curl -i -F 'avatar=@big.png' localhost:3000/api/v1/avatar
# HTTP/1.1 413 Payload Too Large   (multer LIMIT_FILE_SIZE mapped by your handler)
```

Multer errors (`MulterError`) should be translated into 400/413 in the central handler. Also validate the non-file fields in `req.body` with your schema after multer runs.

### Route parameters

```js
const params = z.object({
  userId: z.uuid(),
  postId: z.coerce.number().int().positive(),
});

router.get('/users/:userId/posts/:postId', validate({ params }), handler);
```

### Request size and structure limits

- `express.json({ limit })` for body bytes.
- Limit array lengths and string lengths in schemas to prevent resource exhaustion (`.max(100)`).
- Limit nesting depth with `qs` option `depth` if using extended query parsing (default 5): `app.set('query parser', (str) => qs.parse(str, { depth: 3, arrayLimit: 20 }))`.
- `parameterLimit` on `urlencoded`.
- Use `express-rate-limit` to bound repeated bad requests.

---

## 14. Validation in Layers

Different checks belong in different layers.

| Layer          | Check                                         | Failure         |
| -------------- | --------------------------------------------- | --------------- |
| Parser         | Body size, content type, JSON syntax          | 400, 413, 415   |
| Edge middleware | **Shape**: types, formats, ranges, required, unknown keys | 422 |
| Service        | **Business rules**: uniqueness, state transitions, permissions, quotas | 403, 404, 409, 422 |
| Database       | **Constraints**: NOT NULL, UNIQUE, FK, CHECK  | translated to 409/422 |

Example:

```js
// route: shape validated by schema
router.post('/orders', validate({ body: createOrderSchema }), asyncHandler(async (req, res) => {
  const order = await orderService.place(req.user.id, req.valid.body);
  res.status(201).json(order);
}));

// service: business validation
export const orderService = {
  async place(userId, { items, couponCode }) {
    const products = await productRepo.findMany(items.map((i) => i.productId));
    if (products.length !== items.length) throw new BadRequestError('Unknown product in order');

    for (const item of items) {
      const product = products.find((p) => p.id === item.productId);
      if (product.stock < item.quantity) {
        throw new ConflictError(`Insufficient stock for ${product.name}`, { productId: product.id });
      }
    }

    if (couponCode && !(await couponService.isValid(couponCode, userId))) {
      throw new ValidationError([{ field: 'couponCode', message: 'Coupon is invalid or expired' }]);
    }

    return orderRepo.create(userId, items);
  },
};
```

Principles:

- The service should be safe even if called from a CLI or queue (do not assume HTTP validation happened). Validate again, or accept types that are already parsed (branded types in TypeScript).
- Keep the database as the final guard: constraints catch races.
- Use the same schema library for env config, queue payloads and API input.

### Share schemas with the front end

In a monorepo, publish `packages/schemas` containing Zod schemas used by both the React form (with `@hookform/resolvers/zod`) and the Express API. Same rules, one source of truth. The server still validates; the client check is only UX.

---

## 15. Security Perspective

Validation is one layer of defense-in-depth. A checklist:

1. **Allow-list everything**: fields, enums, file types, sort columns, redirect targets.
2. **Reject unknown fields** (`strict`) on write endpoints.
3. **Cap sizes**: body, strings, arrays, uploads, pagination `limit`.
4. **Coerce explicitly**: do not rely on JavaScript's loose equality.
5. **Beware ReDoS**: avoid catastrophic regexes like `^(a+)+$`; prefer built-in validators; test with `safe-regex2`; Node 22 allows `AbortSignal` timeouts around heavy work but not regexes, so keep patterns simple and inputs bounded.
6. **Validate IDs belong to the caller** (authorization), not only that they are valid UUIDs.
7. **Parameterized queries** and ORM bindings, regardless of validation.
8. **Escape output** per context.
9. **Redirect validation** (open redirect): only allow relative paths or an allow-list of hosts.

```js
const safeRedirect = z.string().refine((p) => p.startsWith('/') && !p.startsWith('//'), 'Must be a relative path');
```

10. **Do not leak validation internals** such as regex patterns or database column names in messages.
11. **Rate limit** endpoints that trigger expensive validation (signup, login, search).
12. **Log validation failures** at `warn` level with request id for abuse detection, without logging passwords.

---

## 16. Testing Validation

Test schemas as pure functions (fast) and the HTTP layer for integration.

### Unit tests for schemas (Node test runner)

```js
import { describe, it } from 'node:test';
import assert from 'node:assert/strict';
import { createUserSchema } from '../src/modules/users/users.schema.js';

describe('createUserSchema', () => {
  const valid = { name: 'Asha', email: 'ASHA@Example.com ', password: 'abcdefg1' };

  it('normalizes and accepts valid input', () => {
    const out = createUserSchema.parse(valid);
    assert.equal(out.email, 'asha@example.com');
    assert.equal(out.role, 'user');             // default applied
  });

  it('rejects unknown keys', () => {
    const r = createUserSchema.safeParse({ ...valid, isAdmin: true });
    assert.equal(r.success, false);
  });

  it('collects multiple errors', () => {
    const r = createUserSchema.safeParse({ name: 'A', email: 'x', password: 'short' });
    assert.equal(r.success, false);
    assert.ok(r.error.issues.length >= 3);
  });

  for (const bad of [null, undefined, 42, 'string', [], { name: {} }]) {
    it(`rejects ${JSON.stringify(bad)}`, () => {
      assert.equal(createUserSchema.safeParse(bad).success, false);
    });
  }
});
```

### Integration test through HTTP

```js
import request from 'supertest';
import { app } from '../src/app.js';

it('returns 422 with details for invalid body', async () => {
  const res = await request(app).post('/api/v1/users').send({ email: 'nope' });
  assert.equal(res.status, 422);
  assert.equal(res.body.error.code, 'VALIDATION_ERROR');
  assert.ok(res.body.error.details.some((d) => d.field === 'email'));
});

it('returns 400 for malformed JSON', async () => {
  const res = await request(app).post('/api/v1/users').set('Content-Type', 'application/json').send('{bad');
  assert.equal(res.status, 400);
});
```

```bash
node --test
# ✔ createUserSchema > normalizes and accepts valid input
# ✔ createUserSchema > rejects unknown keys
# ✔ returns 422 with details for invalid body
# ✔ returns 400 for malformed JSON
# ℹ pass 4  ℹ fail 0
```

### Fuzz and property testing

Use `fast-check` to generate random inputs and assert that your endpoint never returns 500 for arbitrary JSON bodies: a strong sign your validation is complete.

---

## 17. Common Mistakes

1. **Trusting the front end.** Client checks can be bypassed with curl.
2. **Validating only presence, not type.** `{"email": 123}` passes `if (email)`.
3. **Forgetting that query and params are strings.** `'5' + 1 === '51'`; use coercion.
4. **`z.coerce.boolean()` on `"false"`.** Yields `true`. Parse explicitly.
5. **Not handling arrays in query strings.** `?id=1&id=2` breaks `.toLowerCase()`.
6. **Allowing unknown fields** and passing `req.body` straight to the database (mass assignment).
7. **Using the raw `req.body` after validation** instead of the parsed/sanitized output, losing transformations.
8. **Trying to assign `req.query` in Express 5.** It is read-only; use `req.valid` or `Object.defineProperty`.
9. **Forgetting `.bail()`** so expensive custom validators run after basic checks fail.
10. **Async refinement with `.parse` instead of `.parseAsync`.**
11. **Joi fields forgotten `.required()`** (Joi is optional by default).
12. **Returning only the first error**, forcing multiple round trips.
13. **Inconsistent error format** across validators and libraries.
14. **Uniqueness checks without DB constraint**, causing race-condition duplicates.
15. **Escaping on input** for a JSON API, storing HTML entities. Escape on output.
16. **Overly strict email regexes** rejecting valid addresses; use the library's `isEmail` and confirm via email verification.
17. **Echoing passwords or tokens** back in validation messages or logs.
18. **Using `.passthrough()`/`allowUnknown`** on write endpoints without a reason.
19. **No limits** on string length and array size.
20. **Validation not applied to every route** (a forgotten PATCH). Consider a test that scans route definitions, or a lint rule.

---

## Quick Cheat Sheet

```js
// express-validator
router.post('/', [
  body('email').trim().isEmail().normalizeEmail(),
  body('age').optional().isInt({ min: 0 }).toInt(),
], (req, res) => {
  const errors = validationResult(req);
  if (!errors.isEmpty()) return res.status(422).json({ errors: errors.array() });
  const data = matchedData(req);
});

// Zod
const schema = z.object({
  email: z.string().trim().toLowerCase().email(),
  age: z.coerce.number().int().min(0).optional(),
}).strict();
const r = schema.safeParse(req.body);   // r.success ? r.data : r.error.issues

// Joi
const { error, value } = Joi.object({ email: Joi.string().email().required() })
  .validate(req.body, { abortEarly: false, stripUnknown: true });

// Generic middleware
router.post('/', validate({ body: schema }), handler);   // handler reads req.valid.body
```

| Concept             | Rule                                                              |
| ------------------- | ----------------------------------------------------------------- |
| Trust               | None: validate body, params, query, headers, cookies, files       |
| Approach            | Allow-list, strict schemas, sanitize then validate                |
| Types               | Query/params are strings: coerce; guard against arrays            |
| Status              | 422 (or 400) for validation, 400 malformed JSON, 413 too large, 415 wrong type |
| Error body          | `{ error: { code, message, details: [{ field, message }] } }`     |
| Business rules      | In services; DB constraints are the final guard                   |
| Express 5           | `req.query` is read-only; store parsed data in `req.valid`        |
| Sanitization        | Normalize on input; escape on output; parameterize SQL            |
| Library pick        | TS/shared schemas: Zod; Joi codebase: Joi; quick JS middleware: express-validator |

---

## Practice Questions

**1. Why must you validate on the server even if the front end already validates?**

<details>
<summary>Answer</summary>

Client-side checks are only a convenience and are trivially bypassed (curl, scripts, modified clients). The server is the only trust boundary, so it must validate every request to guarantee correctness, security and data integrity.
</details>

**2. What is the difference between validation and sanitization? Which order should they run in?**

<details>
<summary>Answer</summary>

Validation decides whether input is acceptable and rejects it if not; sanitization modifies input into a clean or normalized form (trim, lowercase, coerce types, strip HTML). Normalize first, then validate (or use schemas that do both), so that for example `" Asha@Example.com "` becomes a valid `asha@example.com`.
</details>

**3. Why are route params and query values a common source of bugs, and how do you handle that?**

<details>
<summary>Answer</summary>

They always arrive as strings (and query keys can repeat into arrays or nested objects), so numbers, booleans and dates need explicit coercion (`z.coerce.number()`, `.toInt()`) and array handling must be considered. Validate them with a schema and use the coerced output, not the raw values.
</details>

**4. Write a Zod schema and middleware snippet that validates `POST /users` with `name` (2-50 chars), `email`, and rejects unknown fields.**

<details>
<summary>Answer</summary>

```js
const createUser = z.object({
  name: z.string().trim().min(2).max(50),
  email: z.string().trim().toLowerCase().email(),
}).strict();

const validate = (schema) => (req, res, next) => {
  const r = schema.safeParse(req.body);
  if (!r.success) return next(new ValidationError(r.error.issues.map(i => ({ field: i.path.join('.'), message: i.message }))));
  req.valid = { body: r.data };
  next();
};

router.post('/users', validate(createUser), handler);
```
</details>

**5. In express-validator, what do `.bail()`, `.optional()`, `matchedData` and `.custom()` do?**

<details>
<summary>Answer</summary>

`.bail()` stops running further validators in the chain for that field after a failure (avoids later or expensive checks). `.optional()` skips validation when the field is absent. `matchedData(req)` returns only the fields that were validated/sanitized, dropping everything else. `.custom(fn)` runs your own sync or async rule; throw an error or return falsy to fail.
</details>

**6. What are the key behavioral differences between Zod and Joi regarding unknown keys and required fields?**

<details>
<summary>Answer</summary>

Zod fields are required unless `.optional()`, and `z.object` strips unknown keys by default (`.strict()` rejects, `.passthrough()`/`.loose()` keeps). Joi fields are optional unless `.required()`, unknown keys are rejected by default (use `stripUnknown` or `allowUnknown`), and Joi converts types automatically unless `convert: false`.
</details>

**7. Why can a naive `req.query = parsed` fail in Express 5, and what is the workaround?**

<details>
<summary>Answer</summary>

In Express 5 `req.query` is a getter derived from the URL and is not writable, so assignments are ineffective. Store the parsed result on another property (`req.valid.query`, `res.locals`), or redefine the property with `Object.defineProperty(req, 'query', { value, writable: true, configurable: true, enumerable: true })`.
</details>

**8. How does validation protect against mass assignment and NoSQL injection?**

<details>
<summary>Answer</summary>

Strict or stripping schemas guarantee only whitelisted fields reach the model, so attacker-supplied fields like `isAdmin` are rejected or removed. Type checks (`z.string()`) ensure values expected to be strings are not objects like `{"$ne": null}` that a database driver would interpret as query operators. Parameterized queries and ORM binding remain required as additional layers.
</details>

**9. Where should "email already exists" be checked, and why is a validator-only check insufficient?**

<details>
<summary>Answer</summary>

Business-rule checks belong in the service layer, and a UNIQUE constraint in the database is the real guarantee. A validator-only check has a race condition: two concurrent requests can both pass it. Catch the constraint violation (for example Postgres `23505`) and return 409 Conflict.
</details>

**10. Describe a good validation error response and the status code(s) to use.**

<details>
<summary>Answer</summary>

Use 422 (or 400, consistently) for schema failures and 400 for malformed JSON (413/415 for size/content-type problems). Return all errors at once in a stable structure such as `{ error: { code: 'VALIDATION_ERROR', message, details: [{ field, message, code }], requestId } }` with nested field paths, safe messages that never echo secrets, produced by one central error handler so every endpoint behaves the same.
</details>
