# Express with MongoDB and Mongoose

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [What is MongoDB and when to use it](#1-what-is-mongodb-and-when-to-use-it)
2. [Running MongoDB locally](#2-running-mongodb-locally)
3. [Connecting with Mongoose](#3-connecting-with-mongoose)
4. [Schemas and models](#4-schemas-and-models)
5. [Creating documents](#5-creating-documents)
6. [Reading documents](#6-reading-documents)
7. [Updating documents](#7-updating-documents)
8. [Deleting documents](#8-deleting-documents)
9. [Validation](#9-validation)
10. [Indexes](#10-indexes)
11. [Relations and populate](#11-relations-and-populate)
12. [Aggregation pipeline intro](#12-aggregation-pipeline-intro)
13. [Transactions](#13-transactions)
14. [Lifecycle hooks](#14-lifecycle-hooks)
15. [Lean queries](#15-lean-queries)
16. [Pagination](#16-pagination)
17. [A complete Express API](#17-a-complete-express-api)
18. [Common pitfalls](#18-common-pitfalls)
19. [Quick Cheat Sheet](#quick-cheat-sheet)
20. [Practice Questions](#practice-questions)

---

## 1. What is MongoDB and when to use it

MongoDB is a **document database**. Instead of rows in tables, you store JSON-like documents (stored internally as BSON) in **collections**.

| SQL term     | MongoDB term        |
| ------------ | ------------------- |
| Database     | Database            |
| Table        | Collection          |
| Row          | Document            |
| Column       | Field               |
| Primary key  | `_id` (ObjectId)    |
| JOIN         | `$lookup` / populate |

A document looks like this:

```json
{
  "_id": "665f1c2e9b1e8a0012a3b4c5",
  "name": "Asha",
  "email": "asha@example.com",
  "tags": ["admin", "beta"],
  "address": { "city": "Pune", "zip": "411001" }
}
```

Documents in the same collection do not have to share a shape, and they can nest arrays and sub-documents. That is flexible, but flexibility without discipline becomes chaos, which is why we use **Mongoose**.

**Mongoose** is an ODM (Object Document Mapper) for Node.js. It adds:

- Schemas (structure and types)
- Validation
- Middleware (hooks)
- Query helpers and population
- Models with convenient methods

When MongoDB fits well:

- Data that is naturally hierarchical (an order with embedded line items)
- Rapidly evolving schemas
- High write volume with simple access patterns
- Content, catalogs, event logs

When SQL is usually better (see note 11): heavily relational data, multi-table transactions everywhere, complex reporting with many joins.

---

## 2. Running MongoDB locally

The quickest way is Docker:

```bash
docker run -d --name mongo -p 27017:27017 \
  -v mongo-data:/data/db mongo:7
```

Or use a free MongoDB Atlas cluster and copy its connection string.

Install the packages:

```bash
npm init -y
npm install express mongoose dotenv
```

Use ES modules by setting `"type": "module"` in `package.json`. All examples below use ESM and Node 22.

`.env`:

```bash
MONGODB_URI=mongodb://127.0.0.1:27017/myapp
PORT=3000
```

Load it with the built-in flag (Node 20.6+), no dotenv needed:

```bash
node --env-file=.env src/server.js
```

Connection string anatomy:

```
mongodb://user:pass@host1:27017,host2:27017/dbname?replicaSet=rs0&authSource=admin
mongodb+srv://user:pass@cluster0.abcde.mongodb.net/dbname?retryWrites=true&w=majority
```

`mongodb+srv` uses DNS to discover hosts and always enables TLS.

---

## 3. Connecting with Mongoose

The simplest connection:

```js
// src/db.js
import mongoose from 'mongoose';

export async function connectDB(uri = process.env.MONGODB_URI) {
  await mongoose.connect(uri, {
    serverSelectionTimeoutMS: 5000, // fail fast if no server found
    maxPoolSize: 10,                // default is 100 in Mongoose 8
  });
  console.log('MongoDB connected:', mongoose.connection.name);
}
```

Connect **before** you start listening, so a broken database stops the app at boot rather than on the first request:

```js
// src/server.js
import express from 'express';
import mongoose from 'mongoose';
import { connectDB } from './db.js';

const app = express();
app.use(express.json());

app.get('/health', (req, res) => {
  // readyState: 0 disconnected, 1 connected, 2 connecting, 3 disconnecting
  res.json({ db: mongoose.connection.readyState === 1 ? 'up' : 'down' });
});

try {
  await connectDB();
  app.listen(process.env.PORT ?? 3000, () => console.log('Listening'));
} catch (err) {
  console.error('Startup failed:', err.message);
  process.exit(1);
}
// MongoDB connected: myapp
// Listening
```

Connection events help with observability:

```js
mongoose.connection.on('connected', () => console.log('mongo connected'));
mongoose.connection.on('disconnected', () => console.warn('mongo disconnected'));
mongoose.connection.on('error', (err) => console.error('mongo error', err));
```

Mongoose automatically reconnects after a drop. Queries made while disconnected are **buffered** (queued) by default for 10 seconds, then fail. If you prefer fast failure:

```js
mongoose.set('bufferCommands', false);
```

Graceful shutdown closes the pool:

```js
const server = app.listen(3000);

async function shutdown(signal) {
  console.log(`${signal} received, closing`);
  server.close(async () => {
    await mongoose.connection.close();
    process.exit(0);
  });
}
process.on('SIGINT', () => shutdown('SIGINT'));
process.on('SIGTERM', () => shutdown('SIGTERM'));
```

Strict query mode: in Mongoose 7+, `strictQuery` is `false` by default, meaning unknown fields in filters are passed through to MongoDB. Setting it to `true` strips unknown filter fields, which is safer against typos:

```js
mongoose.set('strictQuery', true);
```

---

## 4. Schemas and models

A **schema** defines the shape of documents. A **model** is a class compiled from a schema that talks to one collection.

```js
// src/models/User.js
import { Schema, model } from 'mongoose';

const userSchema = new Schema(
  {
    name:  { type: String, required: true, trim: true },
    email: { type: String, required: true, unique: true, lowercase: true },
    age:   { type: Number, min: 0, max: 130 },
    role:  { type: String, enum: ['user', 'admin'], default: 'user' },
    tags:  [String],
    address: {
      city: String,
      zip:  String,
    },
    isActive: { type: Boolean, default: true },
  },
  { timestamps: true } // adds createdAt, updatedAt
);

export const User = model('User', userSchema);
// collection name: "users" (lowercased and pluralized)
```

Schema types: `String`, `Number`, `Boolean`, `Date`, `Buffer`, `ObjectId`, `Mixed`, `Array`, `Map`, `Decimal128`, `UUID`.

Common schema options on a field:

| Option      | Meaning                                  |
| ----------- | ---------------------------------------- |
| `required`  | Must be present                          |
| `default`   | Value (or function) used when missing    |
| `unique`    | Creates a unique index (not a validator) |
| `lowercase`, `trim`, `uppercase` | String setters      |
| `select: false` | Hidden from query results by default |
| `immutable` | Cannot be changed after creation         |
| `index`     | Create an index on this path             |

Hiding sensitive fields:

```js
passwordHash: { type: String, required: true, select: false },
```

Now `User.find()` will not return `passwordHash`. To get it explicitly: `User.findOne({ email }).select('+passwordHash')`.

Virtuals are computed properties not stored in the database:

```js
userSchema.virtual('displayName').get(function () {
  return `${this.name} <${this.email}>`;
});

// Include virtuals when converting to JSON
userSchema.set('toJSON', { virtuals: true, versionKey: false });
```

Instance methods and statics:

```js
userSchema.methods.isAdmin = function () {
  return this.role === 'admin';
};

userSchema.statics.findByEmail = function (email) {
  return this.findOne({ email: email.toLowerCase() });
};

const u = await User.findByEmail('ASHA@example.com');
console.log(u.isAdmin()); // false
```

Query helpers add chainable filters:

```js
userSchema.query.active = function () {
  return this.where({ isActive: true });
};
await User.find().active().limit(5);
```

The `__v` field is the version key used for optimistic concurrency on arrays. Leave it unless you have a reason to disable it.

Subdocument schemas:

```js
const addressSchema = new Schema({ street: String, city: String }, { _id: false });
const customerSchema = new Schema({
  name: String,
  addresses: [addressSchema],
});
```

---

## 5. Creating documents

Two equivalent styles:

```js
// Style 1: construct, then save (runs validation, save hooks)
const user = new User({ name: 'Asha', email: 'ASHA@example.com' });
await user.save();

// Style 2: Model.create (construct and save in one call)
const user2 = await User.create({ name: 'Ravi', email: 'ravi@example.com' });

console.log(user2.toObject());
// {
//   _id: new ObjectId('665f...'),
//   name: 'Ravi',
//   email: 'ravi@example.com',
//   role: 'user',
//   tags: [],
//   isActive: true,
//   createdAt: 2026-12-11T10:00:00.000Z,
//   updatedAt: 2026-12-11T10:00:00.000Z,
//   __v: 0
// }
```

Bulk insert:

```js
const result = await User.insertMany([
  { name: 'A', email: 'a@x.com' },
  { name: 'B', email: 'b@x.com' },
], { ordered: false }); // continue even if one fails
```

The POST route:

```js
app.post('/users', async (req, res, next) => {
  try {
    const { name, email } = req.body; // never spread req.body blindly
    const user = await User.create({ name, email });
    res.status(201).json(user);
  } catch (err) {
    next(err);
  }
});
```

Duplicate key error: when a unique index is violated, MongoDB raises error code `11000`. Mongoose forwards it as a `MongoServerError`:

```js
if (err.code === 11000) {
  return res.status(409).json({ error: 'Email already exists', fields: err.keyValue });
}
// { error: 'Email already exists', fields: { email: 'asha@example.com' } }
```

Always pick fields explicitly (`name`, `email`) rather than `User.create(req.body)`. Otherwise a client could send `{ "role": "admin" }`. This is called **mass assignment**.

In Express 5, rejected promises from async handlers are forwarded to `next(err)` automatically, so the `try/catch` is optional. In Express 4 you need it (or a wrapper like `express-async-errors`).

---

## 6. Reading documents

```js
// All
const all = await User.find();

// With filter, projection, sort, limit
const admins = await User.find({ role: 'admin' })
  .select('name email')   // projection
  .sort({ createdAt: -1 }) // newest first
  .limit(10);

// One
const one = await User.findOne({ email: 'asha@example.com' });

// By id
const byId = await User.findById('665f1c2e9b1e8a0012a3b4c5');

// Count
const total = await User.countDocuments({ isActive: true });
const estimate = await User.estimatedDocumentCount(); // fast, no filter

// Exists
const exists = await User.exists({ email: 'asha@example.com' });
// { _id: ObjectId('...') } or null
```

Query operators:

```js
await User.find({ age: { $gte: 18, $lt: 65 } });
await User.find({ role: { $in: ['admin', 'staff'] } });
await User.find({ tags: 'beta' });                 // array contains
await User.find({ tags: { $all: ['beta', 'vip'] } });
await User.find({ 'address.city': 'Pune' });       // dot notation for nested
await User.find({ $or: [{ role: 'admin' }, { age: { $gt: 60 } }] });
await User.find({ name: /^as/i });                 // regex
await User.find({ age: { $exists: true } });
```

Chain style with `where`:

```js
await User.where('age').gte(18).where('role').equals('user').limit(5);
```

Text search requires a text index:

```js
userSchema.index({ name: 'text', bio: 'text' });
await User.find({ $text: { $search: 'developer pune' } });
```

A GET route with filters from the query string:

```js
app.get('/users', async (req, res, next) => {
  try {
    const filter = {};
    if (req.query.role) filter.role = String(req.query.role);
    const users = await User.find(filter).sort('-createdAt').limit(50);
    res.json(users);
  } catch (e) { next(e); }
});
```

Note `String(req.query.role)`. Without it, `?role[$ne]=x` would become an object and inject an operator (NoSQL injection, see note 14).

Invalid ObjectId: `User.findById('abc')` throws a `CastError`. Check first:

```js
import { isValidObjectId } from 'mongoose';

app.get('/users/:id', async (req, res, next) => {
  if (!isValidObjectId(req.params.id)) {
    return res.status(400).json({ error: 'Invalid id' });
  }
  const user = await User.findById(req.params.id);
  if (!user) return res.status(404).json({ error: 'Not found' });
  res.json(user);
});
```

Queries are **thenable**, not real Promises. `await` executes them; calling `.exec()` returns a true Promise with better stack traces.

---

## 7. Updating documents

Two approaches: load, modify, save, or update directly in the database.

Load and save (runs full validation and `save` hooks, two round trips):

```js
const user = await User.findById(id);
user.name = 'New Name';
user.tags.push('vip');
await user.save();
```

Direct updates (one round trip, atomic):

```js
// Returns the updated doc; `new: true` returns the post-update version
const updated = await User.findByIdAndUpdate(
  id,
  { $set: { name: 'New Name' } },
  { new: true, runValidators: true }
);

// Many
const r = await User.updateMany({ role: 'user' }, { $set: { isActive: true } });
console.log(r);
// { acknowledged: true, matchedCount: 12, modifiedCount: 3, upsertedCount: 0 }

// Upsert: insert if no match
await User.updateOne(
  { email: 'new@x.com' },
  { $setOnInsert: { name: 'New' } },
  { upsert: true }
);
```

Update operators:

| Operator     | Effect                          |
| ------------ | ------------------------------- |
| `$set`       | Set field values                |
| `$unset`     | Remove field                    |
| `$inc`       | Increment number atomically     |
| `$push`      | Append to array                 |
| `$addToSet`  | Append if not present           |
| `$pull`      | Remove matching array items     |
| `$min/$max`  | Update only if lower/higher     |
| `$rename`    | Rename a field                  |

```js
await Product.updateOne({ _id }, { $inc: { stock: -1 } });
await User.updateOne({ _id }, { $addToSet: { tags: 'beta' } });
await User.updateOne({ _id }, { $pull: { tags: 'beta' } });
```

`$inc` is atomic, so concurrent decrements never lose updates, unlike read-modify-write in JavaScript.

Important: **update validators are off by default.** `findByIdAndUpdate` does not run schema validation unless you pass `runValidators: true`. Even then, `this` inside custom validators refers to the query, not the document.

Replacing and PATCH:

```js
app.patch('/users/:id', async (req, res, next) => {
  try {
    const allowed = ['name', 'age', 'tags'];
    const changes = Object.fromEntries(
      Object.entries(req.body).filter(([k]) => allowed.includes(k))
    );
    const user = await User.findByIdAndUpdate(req.params.id, changes, {
      new: true,
      runValidators: true,
    });
    if (!user) return res.status(404).json({ error: 'Not found' });
    res.json(user);
  } catch (e) { next(e); }
});
```

Optimistic concurrency: enable `optimisticConcurrency: true` in schema options so that `save()` fails with `VersionError` if another process changed the document in between.

```js
const schema = new Schema({ ... }, { optimisticConcurrency: true });
```

---

## 8. Deleting documents

```js
await User.deleteOne({ _id: id });
// { acknowledged: true, deletedCount: 1 }

await User.deleteMany({ isActive: false });

const removed = await User.findByIdAndDelete(id); // returns deleted doc or null
```

Route:

```js
app.delete('/users/:id', async (req, res, next) => {
  try {
    const removed = await User.findByIdAndDelete(req.params.id);
    if (!removed) return res.status(404).json({ error: 'Not found' });
    res.status(204).end();
  } catch (e) { next(e); }
});
```

**Soft delete** keeps data but hides it:

```js
const postSchema = new Schema({
  title: String,
  deletedAt: { type: Date, default: null },
});

// Hide soft-deleted docs from all find queries
postSchema.pre(/^find/, function () {
  if (!this.getOptions().withDeleted) this.where({ deletedAt: null });
});

await Post.updateOne({ _id }, { deletedAt: new Date() });        // soft delete
await Post.find().setOptions({ withDeleted: true });             // include deleted
```

**TTL indexes** let MongoDB delete documents automatically:

```js
sessionSchema.index({ createdAt: 1 }, { expireAfterSeconds: 3600 });
```

Deleting a parent does not delete children. Cascade manually with a hook (section 14) or in the service layer.

---

## 9. Validation

Mongoose validates on `save()` and `create()` before sending data to MongoDB.

Built-in validators:

```js
const productSchema = new Schema({
  name:  { type: String, required: [true, 'Name is required'], minlength: 2, maxlength: 80 },
  sku:   { type: String, match: [/^[A-Z]{3}-\d{4}$/, 'SKU must look like ABC-1234'] },
  price: { type: Number, required: true, min: [0, 'Price cannot be negative'] },
  category: { type: String, enum: { values: ['book', 'toy', 'food'], message: '{VALUE} is not supported' } },
});
```

Custom validator:

```js
const userSchema = new Schema({
  phone: {
    type: String,
    validate: {
      validator: (v) => /^\+?[1-9]\d{9,14}$/.test(v),
      message: (props) => `${props.value} is not a valid phone number`,
    },
  },
});
```

Async validators work too (for example checking uniqueness), but remember a database unique index is the only race-free guarantee.

Handling `ValidationError` in an error middleware:

```js
import mongoose from 'mongoose';

app.use((err, req, res, next) => {
  if (err instanceof mongoose.Error.ValidationError) {
    const details = Object.values(err.errors).map((e) => ({
      field: e.path,
      message: e.message,
    }));
    return res.status(400).json({ error: 'Validation failed', details });
  }
  if (err instanceof mongoose.Error.CastError) {
    return res.status(400).json({ error: `Invalid ${err.path}` });
  }
  if (err.code === 11000) {
    return res.status(409).json({ error: 'Duplicate value', fields: err.keyValue });
  }
  console.error(err);
  res.status(500).json({ error: 'Internal Server Error' });
});

// POST /users { "email": "x" } ->
// 400 { "error": "Validation failed",
//       "details": [ { "field": "name", "message": "Path `name` is required." } ] }
```

Defense in depth: validate the HTTP input with a library such as Zod at the route level (shape, types, ranges) and keep Mongoose validation as the last safety net.

```js
import { z } from 'zod';

const createUser = z.object({
  name: z.string().min(1).max(80),
  email: z.string().email(),
});

app.post('/users', async (req, res) => {
  const data = createUser.parse(req.body); // throws ZodError on failure
  res.status(201).json(await User.create(data));
});
```

You can validate without saving:

```js
const doc = new User({ email: 'bad' });
const err = doc.validateSync();
console.log(err.errors.name.message); // Path `name` is required.
```

---

## 10. Indexes

Without an index MongoDB performs a **collection scan**, reading every document. Indexes are the biggest performance lever.

Declaring indexes:

```js
// Field level
email: { type: String, unique: true, index: true }

// Schema level: compound index (order matters)
orderSchema.index({ userId: 1, createdAt: -1 });

// Partial index: only index some documents
userSchema.index({ email: 1 }, { unique: true, partialFilterExpression: { isActive: true } });

// Sparse unique: ignore docs missing the field
userSchema.index({ googleId: 1 }, { unique: true, sparse: true });

// TTL
tokenSchema.index({ expiresAt: 1 }, { expireAfterSeconds: 0 });
```

Index types:

| Type       | Use                                         |
| ---------- | ------------------------------------------- |
| Single     | Equality or sort on one field               |
| Compound   | Multiple fields; follows the left-prefix rule |
| Unique     | Enforce uniqueness                          |
| Text       | Word search                                 |
| 2dsphere   | Geospatial queries                          |
| TTL        | Auto-expire documents                       |
| Partial    | Smaller index over a subset                 |

The **left-prefix rule**: an index on `{ a: 1, b: 1, c: 1 }` supports queries on `a`, `a+b`, and `a+b+c`, but not `b` alone.

The **ESR rule** for compound indexes: put **E**quality fields first, then **S**ort fields, then **R**ange fields.

Check what a query does with `explain`:

```js
const plan = await User.find({ email: 'a@x.com' }).explain('executionStats');
console.log(plan.queryPlanner.winningPlan.stage);          // IXSCAN (good) vs COLLSCAN (bad)
console.log(plan.executionStats.totalDocsExamined);        // 1
```

Index management:

- Mongoose calls `createIndexes` at startup when `autoIndex` is true (default). In production with large collections, disable it and build indexes through a migration or deployment step:

```js
mongoose.connect(uri, { autoIndex: process.env.NODE_ENV !== 'production' });
// or per schema: new Schema({...}, { autoIndex: false })

await User.syncIndexes(); // make DB indexes match the schema (drops others!)
```

- Every index costs RAM and slows writes. Do not index everything.
- A `unique` index is the only real way to enforce uniqueness, since two simultaneous requests can both pass a validator check.

---

## 11. Relations and populate

MongoDB has two ways to model relations: **embedding** and **referencing**.

Embed when:

- The child is always read with the parent
- The child list is bounded (a few addresses, not millions of comments)
- The child has no independent lifecycle

Reference when:

- The child is large or grows without bound
- The child is queried independently
- Many parents share the child (many-to-many)

Embedded example:

```js
const orderSchema = new Schema({
  items: [{ productId: Schema.Types.ObjectId, name: String, qty: Number, price: Number }],
});
// snapshotting name and price inside the order is intentional: history must not change
```

Referenced example (one-to-many):

```js
const postSchema = new Schema({
  title: String,
  body: String,
  author: { type: Schema.Types.ObjectId, ref: 'User', required: true, index: true },
});
const Post = model('Post', postSchema);

const post = await Post.create({ title: 'Hello', body: '...', author: user._id });
```

`populate` replaces ids with documents (it performs a second query, not a database join):

```js
const posts = await Post.find().populate('author', 'name email');
console.log(posts[0]);
// {
//   _id: ...,
//   title: 'Hello',
//   author: { _id: ..., name: 'Asha', email: 'asha@example.com' }
// }
```

Options:

```js
// Nested populate, with a filter and options
await Post.find().populate({
  path: 'comments',
  match: { approved: true },
  select: 'text user',
  options: { sort: { createdAt: -1 }, limit: 5 },
  populate: { path: 'user', select: 'name' }, // populate inside populate
});
```

Virtual populate: the reverse direction, without storing an array of ids on the parent:

```js
userSchema.virtual('posts', {
  ref: 'Post',
  localField: '_id',
  foreignField: 'author',
});
userSchema.set('toJSON', { virtuals: true });

const u = await User.findById(id).populate('posts');
```

Many-to-many with an array of references:

```js
const courseSchema = new Schema({
  title: String,
  students: [{ type: Schema.Types.ObjectId, ref: 'User' }],
});
```

Avoid unbounded arrays of ids inside one document (16 MB document limit). For big relations store the reference on the "many" side.

Populate on an already-fetched document:

```js
const post = await Post.findById(id);
await post.populate('author');
```

Populate costs one extra query per populated path. For heavy reporting use `$lookup` (next section) or restructure the data.

There are no foreign key constraints in MongoDB. Deleting a user leaves posts with dangling `author` ids, so handle it in application code.

---

## 12. Aggregation pipeline intro

An aggregation is a series of **stages**. Each stage transforms the stream of documents.

```js
const report = await Order.aggregate([
  { $match: { status: 'paid', createdAt: { $gte: new Date('2026-01-01') } } },
  { $group: {
      _id: '$userId',
      totalSpent: { $sum: '$total' },
      orders: { $sum: 1 },
      avgOrder: { $avg: '$total' },
  } },
  { $sort: { totalSpent: -1 } },
  { $limit: 5 },
]);
console.log(report);
// [
//   { _id: ObjectId('...'), totalSpent: 5230, orders: 12, avgOrder: 435.83 },
//   ...
// ]
```

Common stages:

| Stage       | Purpose                                      |
| ----------- | -------------------------------------------- |
| `$match`    | Filter (put early so indexes can be used)    |
| `$group`    | Group and accumulate                         |
| `$project`  | Include, exclude, or compute fields          |
| `$sort`     | Order                                        |
| `$limit`/`$skip` | Slice                                   |
| `$lookup`   | Left outer join with another collection      |
| `$unwind`   | One output doc per array element             |
| `$addFields`| Add computed fields                          |
| `$facet`    | Run multiple pipelines in parallel           |
| `$count`    | Count docs                                   |

Join with `$lookup`:

```js
const result = await Post.aggregate([
  { $lookup: { from: 'users', localField: 'author', foreignField: '_id', as: 'authorDoc' } },
  { $unwind: '$authorDoc' },
  { $project: { title: 1, authorName: '$authorDoc.name' } },
]);
// [ { _id: ..., title: 'Hello', authorName: 'Asha' } ]
```

Remember: `aggregate` does **not** cast values by Mongoose schema. Convert ids yourself:

```js
{ $match: { userId: new mongoose.Types.ObjectId(req.params.id) } }
```

Facet for pagination with total count in one query:

```js
const [out] = await Post.aggregate([
  { $match: { published: true } },
  { $sort: { createdAt: -1 } },
  { $facet: {
      data:  [{ $skip: 20 }, { $limit: 10 }],
      total: [{ $count: 'n' }],
  } },
]);
// out.data -> array, out.total[0]?.n -> total count
```

Tips: put `$match` and `$sort` first so they use indexes, project away unneeded fields early, and use `explain` to verify.

---

## 13. Transactions

Single-document operations are always atomic in MongoDB. You only need transactions when changing **multiple documents** that must succeed or fail together (for example a money transfer).

Requirement: transactions need a **replica set** (or Atlas, or a sharded cluster). A standalone `mongod` does not support them. For local development with Docker:

```bash
docker run -d --name mongo -p 27017:27017 mongo:7 --replSet rs0
docker exec mongo mongosh --eval 'rs.initiate()'
```

Use `session.withTransaction`, which retries transient errors for you:

```js
import mongoose from 'mongoose';

async function transfer(fromId, toId, amount) {
  const session = await mongoose.startSession();
  try {
    await session.withTransaction(async () => {
      const from = await Account.findOneAndUpdate(
        { _id: fromId, balance: { $gte: amount } },
        { $inc: { balance: -amount } },
        { session, new: true }
      );
      if (!from) throw new Error('Insufficient funds');

      await Account.updateOne({ _id: toId }, { $inc: { balance: amount } }, { session });
      await Ledger.create([{ fromId, toId, amount }], { session });
      // note: create with a session needs an array
    });
  } finally {
    await session.endSession();
  }
}
```

Rules:

- Pass `{ session }` to **every** operation inside the transaction. An operation without it runs outside.
- The callback may run more than once (retries), so avoid side effects such as sending emails inside it.
- Keep transactions short; they hold locks and have a 60 second default time limit.
- Throwing inside the callback aborts the transaction.

Mongoose also offers `connection.transaction()`:

```js
await mongoose.connection.transaction(async (session) => {
  await Account.updateOne({ _id: a }, { $inc: { balance: -10 } }, { session });
  await Account.updateOne({ _id: b }, { $inc: { balance: 10 } }, { session });
});
```

Often good schema design (embedding related data in one document) removes the need for transactions.

---

## 14. Lifecycle hooks

Hooks (middleware) run around operations. There are four families: **document**, **query**, **aggregate**, and **model** middleware.

Hash a password before saving:

```js
import bcrypt from 'bcrypt';

userSchema.pre('save', async function () {
  if (!this.isModified('password')) return; // skip when unchanged
  this.password = await bcrypt.hash(this.password, 12);
});
```

In Mongoose 8, async hooks do not need `next`. A synchronous hook may call `next()`.

Post hooks run after:

```js
userSchema.post('save', function (doc) {
  console.log('saved user', doc._id.toString());
});

// handle duplicate key errors in one place
userSchema.post('save', function (err, doc, next) {
  if (err.code === 11000) next(new Error('Email already in use'));
  else next(err);
});
```

Query middleware (`this` is the query):

```js
userSchema.pre('find', function () {
  this.where({ isActive: true });
});

userSchema.pre(/^find/, function () {  // find, findOne, findOneAndUpdate...
  this.setOptions({ maxTimeMS: 5000 });
});
```

Cascade delete when a document is removed:

```js
userSchema.pre('deleteOne', { document: true, query: false }, async function () {
  await Post.deleteMany({ author: this._id });
});

const u = await User.findById(id);
await u.deleteOne(); // triggers the hook
// User.deleteOne({ _id }) would NOT trigger it, because document: true
```

Gotchas:

- `findByIdAndUpdate`, `updateOne` etc. do **not** trigger `save` hooks. Use query middleware (`pre('findOneAndUpdate')`) for those.
- `insertMany` does not run `save` hooks (it runs `insertMany` middleware).
- Arrow functions break `this`. Use `function`.
- Put business-critical logic in a service layer when hooks start hiding too much behaviour. Hidden side effects make debugging harder.

Plugins reuse hooks across schemas:

```js
function timestampsPlugin(schema) {
  schema.add({ lastSeen: Date });
  schema.pre('save', function () { this.lastSeen = new Date(); });
}
userSchema.plugin(timestampsPlugin);
```

---

## 15. Lean queries

By default, Mongoose returns **full documents**: class instances with getters, setters, change tracking, `save()`, and virtuals. That costs memory and CPU.

`.lean()` returns **plain JavaScript objects** straight from the driver:

```js
const docs = await User.find().lean();
console.log(docs[0].save); // undefined, it is a plain object
console.log(docs[0]);
// { _id: ObjectId('...'), name: 'Asha', email: '...', __v: 0 }
```

Typical gains are 2x to 5x faster and much less memory for large result sets.

What you lose with lean:

- No `save()`, `validate()`, or instance methods
- No virtuals (unless `mongoose-lean-virtuals` plugin)
- No getters/setters, no defaults applied on read
- `_id` is still an `ObjectId`, not a string (JSON.stringify handles it)

Use lean for **read-only** endpoints (lists, dashboards, API responses). Use full documents when you will modify and save.

```js
app.get('/posts', async (req, res) => {
  const posts = await Post.find({ published: true })
    .select('title author createdAt')
    .populate('author', 'name')
    .sort('-createdAt')
    .limit(20)
    .lean();
  res.json(posts);
});
```

Another memory saver for huge exports is a cursor, which streams one document at a time:

```js
for await (const doc of User.find().lean().cursor()) {
  // process one doc; memory stays flat
}
```

Always combine with `select` so you only transfer the fields you need.

---

## 16. Pagination

Never return an unbounded list. Two main techniques.

### Offset pagination (skip and limit)

```js
app.get('/posts', async (req, res, next) => {
  try {
    const page  = Math.max(parseInt(req.query.page)  || 1, 1);
    const limit = Math.min(parseInt(req.query.limit) || 10, 100); // cap it
    const skip  = (page - 1) * limit;

    const [items, total] = await Promise.all([
      Post.find().sort({ createdAt: -1, _id: -1 }).skip(skip).limit(limit).lean(),
      Post.countDocuments(),
    ]);

    res.json({
      items,
      page,
      limit,
      total,
      totalPages: Math.ceil(total / limit),
    });
  } catch (e) { next(e); }
});
// GET /posts?page=2&limit=10
// { "items": [...10 posts], "page": 2, "limit": 10, "total": 57, "totalPages": 6 }
```

Pros: simple, allows jumping to any page. Cons: `skip(100000)` still walks 100000 entries, so it gets slow; results can shift (duplicates or gaps) when data changes between requests.

### Cursor (keyset) pagination

Instead of "skip N", say "give me items after this one". Use an indexed, unique sort key.

```js
// Index: postSchema.index({ createdAt: -1, _id: -1 })

app.get('/feed', async (req, res, next) => {
  try {
    const limit = Math.min(parseInt(req.query.limit) || 10, 50);
    const filter = {};

    if (req.query.cursor) {
      const [ts, id] = Buffer.from(req.query.cursor, 'base64url').toString().split('_');
      const date = new Date(Number(ts));
      filter.$or = [
        { createdAt: { $lt: date } },
        { createdAt: date, _id: { $lt: id } },
      ];
    }

    const rows = await Post.find(filter)
      .sort({ createdAt: -1, _id: -1 })
      .limit(limit + 1) // fetch one extra to know if more exist
      .lean();

    const hasMore = rows.length > limit;
    const items = hasMore ? rows.slice(0, limit) : rows;
    const last = items.at(-1);
    const nextCursor = hasMore
      ? Buffer.from(`${last.createdAt.getTime()}_${last._id}`).toString('base64url')
      : null;

    res.json({ items, nextCursor });
  } catch (e) { next(e); }
});
// GET /feed            -> { items: [...], nextCursor: "MTc2..." }
// GET /feed?cursor=MTc2...
```

Pros: constant-time per page, stable results. Cons: no random page jumps; you must always sort by an indexed deterministic key (add `_id` as a tiebreaker).

The simplest keyset when sorting by `_id` only: `filter._id = { $lt: lastId }`, since ObjectIds increase over time.

Plugins like `mongoose-paginate-v2` wrap the offset approach if you prefer not to write it yourself.

---

## 17. A complete Express API

Project layout:

```
src/
  db.js
  server.js
  app.js
  models/Post.js
  routes/posts.js
  middleware/errors.js
```

`src/models/Post.js`:

```js
import { Schema, model } from 'mongoose';

const postSchema = new Schema(
  {
    title:  { type: String, required: true, trim: true, maxlength: 120 },
    body:   { type: String, required: true },
    author: { type: Schema.Types.ObjectId, ref: 'User', required: true, index: true },
    tags:   [{ type: String, lowercase: true }],
    published: { type: Boolean, default: false },
  },
  { timestamps: true }
);
postSchema.index({ published: 1, createdAt: -1 });

export const Post = model('Post', postSchema);
```

`src/routes/posts.js`:

```js
import { Router } from 'express';
import { isValidObjectId } from 'mongoose';
import { Post } from '../models/Post.js';

const router = Router();

router.param('id', (req, res, next, id) => {
  if (!isValidObjectId(id)) return res.status(400).json({ error: 'Invalid id' });
  next();
});

router.get('/', async (req, res) => {
  const page = Math.max(+req.query.page || 1, 1);
  const limit = Math.min(+req.query.limit || 10, 100);
  const [items, total] = await Promise.all([
    Post.find({ published: true }).sort('-createdAt')
      .skip((page - 1) * limit).limit(limit).populate('author', 'name').lean(),
    Post.countDocuments({ published: true }),
  ]);
  res.json({ items, page, limit, total });
});

router.post('/', async (req, res) => {
  const { title, body, tags } = req.body;
  const post = await Post.create({ title, body, tags, author: req.user.id });
  res.status(201).json(post);
});

router.get('/:id', async (req, res) => {
  const post = await Post.findById(req.params.id).populate('author', 'name').lean();
  if (!post) return res.status(404).json({ error: 'Not found' });
  res.json(post);
});

router.patch('/:id', async (req, res) => {
  const { title, body, tags, published } = req.body;
  const post = await Post.findOneAndUpdate(
    { _id: req.params.id, author: req.user.id }, // ownership check in the query
    { title, body, tags, published },
    { new: true, runValidators: true }
  );
  if (!post) return res.status(404).json({ error: 'Not found' });
  res.json(post);
});

router.delete('/:id', async (req, res) => {
  const r = await Post.deleteOne({ _id: req.params.id, author: req.user.id });
  if (r.deletedCount === 0) return res.status(404).json({ error: 'Not found' });
  res.status(204).end();
});

export default router;
```

These handlers use no `try/catch`, which works natively in **Express 5** (rejections reach the error middleware). On Express 4, wrap each handler:

```js
const wrap = (fn) => (req, res, next) => Promise.resolve(fn(req, res, next)).catch(next);
router.get('/', wrap(async (req, res) => { /* ... */ }));
```

`src/app.js`:

```js
import express from 'express';
import postsRouter from './routes/posts.js';
import { errorHandler } from './middleware/errors.js';

export const app = express();
app.use(express.json({ limit: '100kb' }));
app.use('/posts', postsRouter);
app.use((req, res) => res.status(404).json({ error: 'Route not found' }));
app.use(errorHandler);
```

Separating `app` from `server.js` lets tests import the app without opening a port (for example with Supertest and `mongodb-memory-server`).

---

## 18. Common pitfalls

1. **Forgetting `await`**. A query without await does nothing (or returns a pending query object).
2. **Mass assignment**. Passing `req.body` straight to `create` or `update`. Whitelist fields.
3. **NoSQL operator injection**. `User.findOne({ email: req.body.email })` with body `{"email": {"$ne": null}}` matches any user. Cast to string or validate with a schema.
4. **Skipping `runValidators`** on updates.
5. **Assuming `unique` validates**. It only creates an index, and errors surface as code 11000.
6. **Populating everything**. Each populate is another query; select only the fields you need.
7. **Unbounded arrays** inside documents.
8. **No index on foreign-key-like fields** (`author`), making populate and filters slow.
9. **Using `skip` for deep pages**. Switch to cursor pagination.
10. **Comparing ObjectIds with `===`**. Use `a.equals(b)` or compare `String(a) === String(b)`.
11. **Forgetting to pass `session`** inside transactions.
12. **Using aggregate without casting ids**, so `$match` finds nothing.
13. **Creating a connection per request**. Connect once at startup and reuse it.
14. **Leaving `autoIndex` on in production** for huge collections.

```js
const a = new mongoose.Types.ObjectId();
const b = new mongoose.Types.ObjectId(a.toString());
console.log(a === b);        // false
console.log(a.equals(b));    // true
```

---

## Quick Cheat Sheet

```js
// Connect
await mongoose.connect(process.env.MONGODB_URI);

// Schema + model
const s = new Schema({ name: { type: String, required: true } }, { timestamps: true });
const M = model('M', s);

// Create
await M.create({ name: 'x' });
await M.insertMany([...]);

// Read
await M.find(filter).select('a b').sort('-createdAt').skip(0).limit(10).lean();
await M.findOne(filter);
await M.findById(id);
await M.countDocuments(filter);

// Update
await M.findByIdAndUpdate(id, { $set: {...} }, { new: true, runValidators: true });
await M.updateMany(filter, { $inc: { n: 1 } });

// Delete
await M.deleteOne(filter);
await M.findByIdAndDelete(id);

// Relations
Schema.Types.ObjectId + ref -> .populate('field', 'select')

// Index
schema.index({ a: 1, b: -1 }, { unique: true });

// Aggregate
M.aggregate([{ $match }, { $group }, { $sort }, { $limit }]);

// Transaction
await session.withTransaction(async () => { /* pass { session } everywhere */ });

// Hooks
schema.pre('save', async function () { ... });
```

| Need                         | Use                                  |
| ---------------------------- | ------------------------------------ |
| Faster read-only responses   | `.lean()`                            |
| Atomic counter               | `$inc`                               |
| Multi-document atomicity     | transaction (replica set required)   |
| Deep pagination              | keyset (cursor) pagination           |
| Join-like reads              | `populate` or `$lookup`              |
| Unique guarantee             | unique index plus handle code 11000  |

---

## Practice Questions

1. What is the difference between a Mongoose schema and a model?

<details><summary>Answer</summary>

A schema defines the structure, types, defaults, validators, indexes, and hooks of documents. A model is a class compiled from a schema that represents a collection and provides methods such as `find`, `create`, and `updateOne`.
</details>

2. Why does `findByIdAndUpdate` not validate your data by default, and how do you fix it?

<details><summary>Answer</summary>

Update operations bypass document validation for performance and because they are sent directly to the database as operators. Pass `{ runValidators: true }` in the options (and remember that `this` in custom validators is then the query).
</details>

3. What does `unique: true` do, and what error appears on violation?

<details><summary>Answer</summary>

It creates a unique index in MongoDB; it is not a Mongoose validator. Violations throw a `MongoServerError` with `code === 11000` and a `keyValue` property. Map it to HTTP 409.
</details>

4. When should you embed a sub-document instead of referencing it?

<details><summary>Answer</summary>

Embed when the child is always read with the parent, is bounded in size, and has no independent life. Reference when the child is large, unbounded, shared by many parents, or queried on its own.
</details>

5. What does `.lean()` return and when is it appropriate?

<details><summary>Answer</summary>

Plain JavaScript objects without Mongoose document features (no `save`, virtuals, or getters). It is faster and uses less memory, so use it for read-only endpoints.
</details>

6. Why is `skip/limit` pagination slow for deep pages, and what is the alternative?

<details><summary>Answer</summary>

MongoDB must walk and discard all skipped entries, so cost grows with the offset. Cursor (keyset) pagination filters with "after the last seen sort key" using an index, giving constant time and stable results.
</details>

7. What is required to use transactions, and what must you do inside them?

<details><summary>Answer</summary>

A replica set (or Atlas/sharded cluster). Inside the transaction callback you must pass the same `session` to every operation, keep it short, and avoid non-idempotent side effects since the callback may be retried.
</details>

8. How can `User.findOne({ email: req.body.email })` be exploited and how do you prevent it?

<details><summary>Answer</summary>

An attacker sends `{"email": {"$ne": null}}`, which becomes an operator and matches any user. Prevent it by validating input types (for example Zod, `String(value)`), enabling `strictQuery`, and using a sanitizer for operator keys.
</details>

9. Does `populate` perform a database join?

<details><summary>Answer</summary>

No. Mongoose runs an additional query to fetch the referenced documents and then stitches them into the results. For true server-side joins use `$lookup` in an aggregation.
</details>

10. Name two operations that do NOT trigger `pre('save')` hooks.

<details><summary>Answer</summary>

`updateOne`, `updateMany`, `findOneAndUpdate`/`findByIdAndUpdate`, `deleteOne` on the model, and `insertMany` all skip document `save` middleware. Use query middleware or call `doc.save()` if you need the hook.
</details>
