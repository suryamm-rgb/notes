# Express File Uploads

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [How File Uploads Work (multipart/form-data)](#1-how-file-uploads-work-multipartform-data)
2. [Setting Up Multer](#2-setting-up-multer)
3. [Memory Storage vs Disk Storage](#3-memory-storage-vs-disk-storage)
4. [Single, Multiple and Mixed Uploads](#4-single-multiple-and-mixed-uploads)
5. [Limits](#5-limits)
6. [File Filtering](#6-file-filtering)
7. [Validation Beyond the Mimetype](#7-validation-beyond-the-mimetype)
8. [Handling Multer Errors](#8-handling-multer-errors)
9. [Streaming Uploads to S3](#9-streaming-uploads-to-s3)
10. [Presigned URLs (Direct-to-S3)](#10-presigned-urls-direct-to-s3)
11. [Image Processing with sharp](#11-image-processing-with-sharp)
12. [Serving Files](#12-serving-files)
13. [Security Checklist](#13-security-checklist)
14. [Putting It Together: A Full Avatar Upload Module](#14-putting-it-together-a-full-avatar-upload-module)
15. [Quick Cheat Sheet](#quick-cheat-sheet)
16. [Practice Questions](#practice-questions)

---

## 1. How File Uploads Work (multipart/form-data)

A normal HTML form or JSON request sends text. Files are binary, so browsers use a different encoding:
`multipart/form-data`. The body is split into **parts**, each separated by a unique boundary string.

```http
POST /upload HTTP/1.1
Content-Type: multipart/form-data; boundary=----WebKitFormBoundaryABC123

------WebKitFormBoundaryABC123
Content-Disposition: form-data; name="title"

My holiday photo
------WebKitFormBoundaryABC123
Content-Disposition: form-data; name="photo"; filename="beach.jpg"
Content-Type: image/jpeg

<binary bytes...>
------WebKitFormBoundaryABC123--
```

Key facts:

- `express.json()` and `express.urlencoded()` do **not** parse multipart. `req.body` stays empty.
- You need a multipart parser. The most popular for Express is **multer** (built on **busboy**).
- Alternatives: `busboy` directly (lowest level, streaming), `formidable`, `express-fileupload` (simple but buffers/temp-files everything).
- Text fields and files arrive in the same request. Multer puts text fields in `req.body` and files in `req.file` / `req.files`.

A browser form must set `enctype`:

```html
<form action="/upload" method="post" enctype="multipart/form-data">
  <input type="text" name="title" />
  <input type="file" name="photo" />
  <button type="submit">Upload</button>
</form>
```

From JavaScript (fetch), use `FormData`. Do **not** set the `Content-Type` header yourself, the browser adds the boundary:

```js
const fd = new FormData();
fd.append('title', 'My holiday photo');
fd.append('photo', fileInput.files[0]);

const res = await fetch('/upload', { method: 'POST', body: fd });
console.log(await res.json());
// { "ok": true, "filename": "beach.jpg" }
```

From the command line:

```bash
curl -F "title=Holiday" -F "photo=@./beach.jpg" http://localhost:3000/upload
```

---

## 2. Setting Up Multer

Install:

```bash
npm install express multer
```

The smallest working upload server (ES modules, Node 22):

```js
// server.js
import express from 'express';
import multer from 'multer';

const app = express();
const upload = multer({ dest: 'uploads/' }); // dest => disk storage with random names

app.post('/upload', upload.single('photo'), (req, res) => {
  console.log(req.file);
  console.log(req.body);
  res.json({ ok: true, filename: req.file.filename });
});

app.listen(3000, () => console.log('Listening on 3000'));
// Listening on 3000
```

Sending a file prints something like:

```js
// req.file
{
  fieldname: 'photo',
  originalname: 'beach.jpg',
  encoding: '7bit',
  mimetype: 'image/jpeg',
  destination: 'uploads/',
  filename: '5f1c2a9d3b7e4c6a8d9e0f1a2b3c4d5e',
  path: 'uploads/5f1c2a9d3b7e4c6a8d9e0f1a2b3c4d5e',
  size: 183247
}
// req.body
[Object: null prototype] { title: 'Holiday' }
```

Important points:

- `upload.single('photo')` is **middleware**. The string is the **form field name**, not the file name.
- Multer only processes requests whose `Content-Type` is multipart. Other requests pass through untouched.
- Field order matters: text fields must be sent **before** the file if you want to read them inside `filename` / `destination` callbacks.
- `req.body` has a null prototype, so `req.body.hasOwnProperty` does not exist. Use `Object.hasOwn(req.body, 'x')`.
- The `uploads/` folder must be writable. With `dest` multer creates the directory if missing, but with custom `destination` functions you create it yourself.

Multer 2.x is the current line (1.x has known vulnerabilities). Install `multer@latest`.

---

## 3. Memory Storage vs Disk Storage

Multer has two built-in storage engines. The choice drives memory use, speed and what you can do next.

### 3.1 Disk storage

Writes the file to the server's filesystem while the request streams in.

```js
import multer from 'multer';
import path from 'node:path';
import crypto from 'node:crypto';
import fs from 'node:fs';

const UPLOAD_DIR = path.resolve('uploads');
fs.mkdirSync(UPLOAD_DIR, { recursive: true });

const storage = multer.diskStorage({
  destination(req, file, cb) {
    cb(null, UPLOAD_DIR);
  },
  filename(req, file, cb) {
    // Never trust file.originalname for the stored name
    const ext = path.extname(file.originalname).toLowerCase();
    const name = crypto.randomUUID() + ext;
    cb(null, name);
  },
});

export const diskUpload = multer({ storage });
```

Pros:

- Constant, low memory use, even for large files.
- File survives restarts, can be processed later or by a worker.

Cons:

- Needs disk space and cleanup of failed or abandoned uploads.
- Does not work well on ephemeral or read-only filesystems (serverless, some containers).
- Multiple server instances do not share the disk. You need shared storage (S3, NFS).

### 3.2 Memory storage

Keeps the whole file in a `Buffer` at `req.file.buffer`.

```js
const memUpload = multer({ storage: multer.memoryStorage() });

app.post('/avatar', memUpload.single('avatar'), (req, res) => {
  console.log(req.file.buffer.length); // 48211
  console.log(Buffer.isBuffer(req.file.buffer)); // true
  res.json({ size: req.file.size });
});
```

Pros:

- No temp files. Ideal when you immediately forward the bytes (resize with sharp, push to S3).
- Easy to test.

Cons:

- Memory grows with `files x size`. Without limits, ten 100MB uploads equal 1GB of RAM. Always combine with `limits.fileSize`.
- Not suitable for big files such as videos.

### 3.3 Choosing

| Situation | Choice |
|---|---|
| Small images (< 5MB) that you will resize/forward | Memory |
| Large files, videos, archives | Disk (or stream straight to S3) |
| Many concurrent uploads | Disk or streaming; memory is risky |
| Serverless with read-only disk | Memory (small) or presigned URLs |
| Need to virus scan with a tool that reads files | Disk |

### 3.4 Custom storage engines

A storage engine is an object with `_handleFile(req, file, cb)` and `_removeFile(req, file, cb)`. `file.stream` is a Readable. Packages like `multer-s3` implement this. You can write your own (section 9).

---

## 4. Single, Multiple and Mixed Uploads

Multer exposes several middleware factories:

```js
const upload = multer({ storage: multer.memoryStorage() });

// One file, one field        -> req.file
app.post('/one', upload.single('photo'), handler);

// Many files, one field      -> req.files (array)
app.post('/many', upload.array('photos', 5), handler);   // max 5

// Many files, many fields    -> req.files (object of arrays)
app.post(
  '/mixed',
  upload.fields([
    { name: 'avatar', maxCount: 1 },
    { name: 'gallery', maxCount: 8 },
  ]),
  handler,
);

// No files, only text fields (still multipart) -> req.body
app.post('/text-only', upload.none(), handler);

// Accept any file from any field (avoid in production)
app.post('/any', upload.any(), handler);
```

Shapes:

```js
// upload.array('photos', 5)
req.files; // [ { fieldname: 'photos', originalname: 'a.jpg', ... }, { ... } ]

// upload.fields([...])
req.files;
// {
//   avatar:  [ { ... } ],
//   gallery: [ { ... }, { ... } ]
// }
```

Example handler for multiple files:

```js
app.post('/gallery', upload.array('photos', 5), (req, res) => {
  const summary = req.files.map((f) => ({
    name: f.originalname,
    type: f.mimetype,
    bytes: f.size,
  }));
  res.json({ count: summary.length, files: summary });
});
// {"count":2,"files":[{"name":"a.jpg","type":"image/jpeg","bytes":10231},{"name":"b.png","type":"image/png","bytes":8812}]}
```

Notes:

- `upload.array('photos', 5)` throws `LIMIT_UNEXPECTED_FILE` if a sixth `photos` file arrives, or if a file arrives on a field with a different name.
- Prefer `single`, `array`, `fields` over `any()`, since `any()` lets clients choose arbitrary field names.
- A route that expects JSON and files should use multipart for both; nested JSON can be sent as a string field and parsed with `JSON.parse` inside a try/catch.

---

## 5. Limits

Multer's `limits` option is passed to busboy and is your first line of defence against resource exhaustion.

```js
const upload = multer({
  storage: multer.memoryStorage(),
  limits: {
    fileSize: 5 * 1024 * 1024, // 5 MB per file (bytes)
    files: 5,                  // max number of files
    fields: 20,                // max number of non-file fields
    fieldSize: 1 * 1024 * 1024,// max size of a non-file field value (default 1MB)
    fieldNameSize: 100,        // max field name length (bytes)
    parts: 30,                 // files + fields
    headerPairs: 2000,         // max header key=>value pairs per part
  },
});
```

Behaviour on violation:

| Limit | Error code |
|---|---|
| `fileSize` | `LIMIT_FILE_SIZE` |
| `files` | `LIMIT_FILE_COUNT` |
| `fields` | `LIMIT_FIELD_COUNT` |
| `fieldSize` | `LIMIT_FIELD_VALUE` |
| `fieldNameSize` | `LIMIT_FIELD_KEY` |
| `parts` | `LIMIT_PART_COUNT` |
| unknown field name | `LIMIT_UNEXPECTED_FILE` |

Layered limits (use more than one):

1. **Reverse proxy**: nginx `client_max_body_size 10m;` rejects before Node sees the body.
2. **Express/Node**: there is no global body limit for multipart. Multer limits are it.
3. **Content-Length pre-check**: reject early when the header already exceeds your cap.

```js
function rejectLarge(maxBytes) {
  return (req, res, next) => {
    const len = Number(req.headers['content-length'] ?? 0);
    if (len > maxBytes) {
      return res.status(413).json({ error: 'Payload too large' });
    }
    next();
  };
}

app.post('/avatar', rejectLarge(6 * 1024 * 1024), upload.single('avatar'), handler);
```

`Content-Length` can be missing (chunked encoding) or lie, so it is only an optimisation. The multer `fileSize` limit is the real enforcement.

Different limits per route:

```js
const avatarUpload = multer({ storage: multer.memoryStorage(), limits: { fileSize: 2 * 1024 * 1024, files: 1 } });
const docUpload    = multer({ storage: diskStorage,            limits: { fileSize: 25 * 1024 * 1024, files: 3 } });
```

Also consider per-user quotas (total bytes stored) in your database, and request rate limits on upload endpoints (see note 19).

---

## 6. File Filtering

`fileFilter` runs for each file **before** it is stored. It receives `(req, file, cb)`.

```js
const ALLOWED = new Set(['image/jpeg', 'image/png', 'image/webp']);

function imageFilter(req, file, cb) {
  if (ALLOWED.has(file.mimetype)) {
    cb(null, true);          // accept
  } else {
    cb(new Error('Only JPEG, PNG and WebP images are allowed')); // reject with error
  }
}

const upload = multer({
  storage: multer.memoryStorage(),
  fileFilter: imageFilter,
  limits: { fileSize: 5 * 1024 * 1024 },
});
```

Variants:

```js
cb(null, false);                 // silently skip this file (req.file is undefined)
cb(new Error('Bad file'));       // abort the whole request with an error
cb(null, true);                  // accept
```

A better error type for clean handling:

```js
class UploadError extends Error {
  constructor(message, status = 400) {
    super(message);
    this.name = 'UploadError';
    this.status = status;
  }
}

function imageFilter(req, file, cb) {
  if (!ALLOWED.has(file.mimetype)) {
    return cb(new UploadError(`Unsupported type: ${file.mimetype}`, 415));
  }
  cb(null, true);
}
```

Extension check as an extra filter layer:

```js
import path from 'node:path';

const ALLOWED_EXT = new Set(['.jpg', '.jpeg', '.png', '.webp']);

function strictFilter(req, file, cb) {
  const ext = path.extname(file.originalname).toLowerCase();
  if (!ALLOWED.has(file.mimetype) || !ALLOWED_EXT.has(ext)) {
    return cb(new UploadError('Invalid file type', 415));
  }
  cb(null, true);
}
```

**Warning**: `file.mimetype` and `file.originalname` both come from the client. A malicious user can send `shell.php` labelled `image/jpeg`. The filter is a convenience and a first screen, not security. See the next section.

You may also authorise in the filter (for example, only paying users may upload), but it is cleaner to put authentication middleware **before** multer so unauthenticated users never cause body parsing.

```js
app.post('/avatar', requireAuth, upload.single('avatar'), handler);
```

---

## 7. Validation Beyond the Mimetype

### 7.1 Check the real content (magic bytes)

Files begin with signature bytes. `file-type` reads them and tells you the real type.

```bash
npm install file-type
```

```js
import { fileTypeFromBuffer } from 'file-type';

async function assertRealImage(buffer) {
  const type = await fileTypeFromBuffer(buffer);
  if (!type || !['image/jpeg', 'image/png', 'image/webp'].includes(type.mime)) {
    throw new UploadError('File content is not a supported image', 415);
  }
  return type; // { ext: 'png', mime: 'image/png' }
}

app.post('/avatar', upload.single('avatar'), async (req, res, next) => {
  try {
    if (!req.file) throw new UploadError('No file uploaded (field "avatar")');
    const type = await assertRealImage(req.file.buffer);
    res.json({ ok: true, detected: type });
  } catch (err) {
    next(err);
  }
});
// { "ok": true, "detected": { "ext": "png", "mime": "image/png" } }
```

For disk uploads, use `fileTypeFromFile(path)` and delete the file if the check fails:

```js
import { fileTypeFromFile } from 'file-type';
import fsp from 'node:fs/promises';

async function validateDiskFile(file) {
  const type = await fileTypeFromFile(file.path);
  if (!type || !type.mime.startsWith('image/')) {
    await fsp.unlink(file.path).catch(() => {});
    throw new UploadError('Not an image', 415);
  }
}
```

### 7.2 Check that the file is not empty and a file was sent

```js
if (!req.file) {
  return res.status(400).json({ error: 'file is required' });
}
if (req.file.size === 0) {
  return res.status(400).json({ error: 'file is empty' });
}
```

### 7.3 Validate the text fields

Multipart text fields are still untrusted. Validate them with zod/joi after multer runs:

```js
import { z } from 'zod';

const metaSchema = z.object({
  title: z.string().min(1).max(100),
  isPublic: z.enum(['true', 'false']).transform((v) => v === 'true'),
});

app.post('/photos', upload.single('photo'), (req, res) => {
  const meta = metaSchema.parse(req.body); // throws ZodError -> error handler
  res.json({ meta });
});
```

### 7.4 Re-encode images

The strongest image validation is to decode and re-encode with sharp. Corrupt or polyglot files (a valid image that is also valid script/HTML) fail or get cleaned (section 11). It also strips EXIF metadata such as GPS location.

### 7.5 Other file kinds

- **PDF/Office**: scan with ClamAV (via `clamscan` or a sidecar container) before making them available.
- **CSV/JSON**: parse with limits (row count, depth) and treat as untrusted data.
- **Archives (zip)**: beware zip bombs and path traversal (`../../etc/passwd` entries). Prefer not accepting archives.
- **SVG**: it is XML that can contain `<script>`. Do not serve user SVGs inline from your origin, or sanitise (DOMPurify on the server) or rasterise them.

---

## 8. Handling Multer Errors

Multer errors are instances of `multer.MulterError` with a `code`. They surface in your Express error-handling middleware (four arguments).

```js
import multer from 'multer';

// ...routes...

app.use((err, req, res, next) => {
  if (err instanceof multer.MulterError) {
    const messages = {
      LIMIT_FILE_SIZE: 'File is too large (max 5 MB)',
      LIMIT_FILE_COUNT: 'Too many files',
      LIMIT_UNEXPECTED_FILE: `Unexpected field: ${err.field}`,
      LIMIT_PART_COUNT: 'Too many parts',
      LIMIT_FIELD_KEY: 'Field name too long',
      LIMIT_FIELD_VALUE: 'Field value too long',
      LIMIT_FIELD_COUNT: 'Too many fields',
    };
    const status = err.code === 'LIMIT_FILE_SIZE' ? 413 : 400;
    return res.status(status).json({ error: messages[err.code] ?? err.message, code: err.code });
  }

  if (err instanceof UploadError) {
    return res.status(err.status).json({ error: err.message });
  }

  console.error(err);
  res.status(500).json({ error: 'Internal Server Error' });
});
```

Example output for a 12MB file with a 5MB limit:

```
HTTP/1.1 413 Payload Too Large
{"error":"File is too large (max 5 MB)","code":"LIMIT_FILE_SIZE"}
```

### 8.1 Calling multer yourself for custom errors per route

Wrapping the middleware lets you respond inside the route:

```js
const uploadAvatar = upload.single('avatar');

app.post('/avatar', (req, res, next) => {
  uploadAvatar(req, res, (err) => {
    if (err instanceof multer.MulterError) {
      return res.status(400).json({ error: err.code });
    }
    if (err) return next(err);
    next();
  });
}, handler);
```

### 8.2 Express 5 and async

In Express 5, rejected promises from async handlers go to the error handler automatically. In Express 4, wrap with try/catch and `next(err)` (or use `express-async-errors`/a wrapper).

```js
// Express 4 wrapper
const wrap = (fn) => (req, res, next) => Promise.resolve(fn(req, res, next)).catch(next);

app.post('/avatar', upload.single('avatar'), wrap(async (req, res) => {
  await assertRealImage(req.file.buffer);
  res.sendStatus(204);
}));
```

### 8.3 Cleanup after errors (disk storage)

If validation fails after multer wrote files, delete them. Otherwise failed requests leak disk space.

```js
import fsp from 'node:fs/promises';

async function removeFiles(files = []) {
  await Promise.allSettled(files.map((f) => fsp.unlink(f.path)));
}

app.post('/docs', docUpload.array('docs', 3), async (req, res, next) => {
  try {
    await validateAll(req.files);
    res.status(201).json({ saved: req.files.length });
  } catch (err) {
    await removeFiles(req.files);
    next(err);
  }
});
```

Also run a scheduled job that deletes files older than N hours in a temp directory.

---

## 9. Streaming Uploads to S3

Buffering a whole file in memory before sending it to S3 is wasteful. With streaming, bytes flow from the client through your server to S3 with bounded memory.

### 9.1 Using multer-s3 (simplest)

```bash
npm install @aws-sdk/client-s3 @aws-sdk/lib-storage multer-s3
```

```js
import { S3Client } from '@aws-sdk/client-s3';
import multerS3 from 'multer-s3';
import crypto from 'node:crypto';
import path from 'node:path';

const s3 = new S3Client({ region: process.env.AWS_REGION });

const s3Upload = multer({
  storage: multerS3({
    s3,
    bucket: process.env.S3_BUCKET,
    contentType: multerS3.AUTO_CONTENT_TYPE,
    metadata(req, file, cb) {
      cb(null, { originalName: file.originalname });
    },
    key(req, file, cb) {
      const ext = path.extname(file.originalname).toLowerCase();
      cb(null, `uploads/${req.user.id}/${crypto.randomUUID()}${ext}`);
    },
  }),
  limits: { fileSize: 20 * 1024 * 1024 },
});

app.post('/files', requireAuth, s3Upload.single('file'), (req, res) => {
  res.status(201).json({ key: req.file.key, location: req.file.location, size: req.file.size });
});
// {"key":"uploads/42/9b1d...f2.pdf","location":"https://my-bucket.s3.eu-west-1.amazonaws.com/uploads/42/9b1d...f2.pdf","size":183247}
```

Caveats: `AUTO_CONTENT_TYPE` sniffs content, but the type check still needs to happen before storage if you must refuse bad content (the filter only sees the claimed type). Verify magic bytes later with a post-upload job, or use the manual approach below.

### 9.2 Manual streaming with busboy and lib-storage

Using `@aws-sdk/lib-storage` `Upload` handles multipart upload to S3 from a stream, with retries and part-size handling.

```js
import Busboy from 'busboy';
import { Upload } from '@aws-sdk/lib-storage';
import { S3Client } from '@aws-sdk/client-s3';
import { PassThrough } from 'node:stream';
import crypto from 'node:crypto';

const s3 = new S3Client({ region: process.env.AWS_REGION });
const MAX_BYTES = 50 * 1024 * 1024;

app.post('/stream-upload', requireAuth, (req, res, next) => {
  const bb = Busboy({
    headers: req.headers,
    limits: { files: 1, fileSize: MAX_BYTES },
  });

  const uploads = [];
  const fields = {};

  bb.on('field', (name, value) => {
    fields[name] = value;
  });

  bb.on('file', (name, file, info) => {
    const { filename, mimeType } = info;
    const key = `uploads/${req.user.id}/${crypto.randomUUID()}`;
    const pass = new PassThrough();

    file.on('limit', () => {
      pass.destroy(new Error('File too large'));
    });
    file.pipe(pass);

    const upload = new Upload({
      client: s3,
      params: {
        Bucket: process.env.S3_BUCKET,
        Key: key,
        Body: pass,
        ContentType: mimeType,
        ContentDisposition: `attachment; filename="${encodeURIComponent(filename)}"`,
      },
      queueSize: 4,                 // concurrent part uploads
      partSize: 5 * 1024 * 1024,    // 5 MB minimum
      leavePartsOnError: false,
    });

    uploads.push(upload.done().then(() => ({ key, filename })));
  });

  bb.on('close', async () => {
    try {
      const results = await Promise.all(uploads);
      res.status(201).json({ files: results, fields });
    } catch (err) {
      next(err);
    }
  });

  bb.on('error', next);
  req.pipe(bb);
});
```

Points to remember:

- Apply **backpressure**: piping streams propagates it automatically. Do not collect chunks in an array.
- Handle `limit` events: busboy truncates silently otherwise. Check `file.truncated` or listen for `limit`.
- Abort the S3 upload (`upload.abort()`) if the client disconnects: listen to `req.on('aborted')` / `res.on('close')`.
- Do the real content-type check by peeking at the first bytes of the stream before piping, or verify in a post-processing step and delete bad objects.

### 9.3 Upload then process, using memory storage

When you need to process images first (section 11), memory storage plus a single `PutObjectCommand` is simple and fine for small files:

```js
import { PutObjectCommand } from '@aws-sdk/client-s3';

await s3.send(new PutObjectCommand({
  Bucket: process.env.S3_BUCKET,
  Key: key,
  Body: processedBuffer,
  ContentType: 'image/webp',
  CacheControl: 'public, max-age=31536000, immutable',
}));
```

### 9.4 Bucket configuration

- Keep buckets **private** by default. Serve via CloudFront or presigned GET URLs.
- Use a random key and never the client file name directly (it may contain path characters, unicode tricks, or collide).
- Set `ContentType` explicitly. For user content that must be downloaded, add `Content-Disposition: attachment`.
- Add lifecycle rules to delete incomplete multipart uploads after a day.

---

## 10. Presigned URLs (Direct-to-S3)

Even streaming through your server consumes bandwidth and connections. For large files, let the browser upload **directly to S3** using a short-lived signed URL. Express only authorises.

```bash
npm install @aws-sdk/s3-request-presigner
```

```js
import { PutObjectCommand } from '@aws-sdk/client-s3';
import { getSignedUrl } from '@aws-sdk/s3-request-presigner';

app.post('/uploads/presign', requireAuth, express.json(), async (req, res) => {
  const { contentType, size } = req.body;

  if (!['image/jpeg', 'image/png', 'application/pdf'].includes(contentType)) {
    return res.status(415).json({ error: 'Unsupported type' });
  }
  if (!Number.isInteger(size) || size <= 0 || size > 20 * 1024 * 1024) {
    return res.status(400).json({ error: 'Invalid size' });
  }

  const key = `incoming/${req.user.id}/${crypto.randomUUID()}`;
  const command = new PutObjectCommand({
    Bucket: process.env.S3_BUCKET,
    Key: key,
    ContentType: contentType,
    ContentLength: size,
  });

  const url = await getSignedUrl(s3, command, { expiresIn: 60 }); // seconds
  res.json({ url, key });
});
// { "url": "https://my-bucket.s3.amazonaws.com/incoming/42/...?X-Amz-Signature=...", "key": "incoming/42/..." }
```

Client side:

```js
const { url, key } = await (await fetch('/uploads/presign', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ contentType: file.type, size: file.size }),
})).json();

await fetch(url, { method: 'PUT', headers: { 'Content-Type': file.type }, body: file });

await fetch('/uploads/confirm', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ key }),
});
```

For stricter size enforcement use **presigned POST** (`@aws-sdk/s3-presigned-post`) with a `content-length-range` condition. After the upload, the `/confirm` endpoint (or an S3 event to a worker) verifies the object (type, size, virus scan) and then moves it from `incoming/` to its final prefix.

---

## 11. Image Processing with sharp

`sharp` is a fast libvips-based library for resizing, converting and sanitising images.

```bash
npm install sharp
```

### 11.1 Resize and convert

```js
import sharp from 'sharp';

app.post('/avatar', requireAuth, upload.single('avatar'), async (req, res, next) => {
  try {
    if (!req.file) throw new UploadError('avatar is required');

    const output = await sharp(req.file.buffer)
      .rotate()                                // apply EXIF orientation, then...
      .resize(256, 256, { fit: 'cover' })      // crop to square
      .webp({ quality: 80 })
      .toBuffer();                             // EXIF metadata is dropped by default

    const key = `avatars/${req.user.id}.webp`;
    await s3.send(new PutObjectCommand({
      Bucket: process.env.S3_BUCKET,
      Key: key,
      Body: output,
      ContentType: 'image/webp',
    }));

    res.json({ key, bytes: output.length });
  } catch (err) {
    next(err);
  }
});
// { "key": "avatars/42.webp", "bytes": 9382 }
```

`sharp` rejects non-images with an error like `Input buffer contains unsupported image format`. Map that to a 415 or 422 for clean API responses.

### 11.2 Read metadata and guard dimensions

Decompression bombs (a tiny file that decodes to a giant bitmap) are a real risk. sharp has `limitInputPixels` (default about 268 million pixels). Lower it.

```js
const image = sharp(req.file.buffer, { limitInputPixels: 24_000_000 }); // ~24 MP
const meta = await image.metadata();
console.log(meta);
// { format: 'jpeg', width: 4032, height: 3024, space: 'srgb', channels: 3, ... }

if (meta.width < 128 || meta.height < 128) {
  throw new UploadError('Image too small (min 128x128)', 422);
}
```

### 11.3 Multiple sizes (thumbnails)

```js
const SIZES = [
  { name: 'thumb', width: 150 },
  { name: 'medium', width: 600 },
  { name: 'large', width: 1600 },
];

async function makeVariants(buffer, baseKey) {
  const pipeline = sharp(buffer, { limitInputPixels: 50_000_000 }).rotate();
  const results = await Promise.all(
    SIZES.map(async ({ name, width }) => {
      const out = await pipeline
        .clone()
        .resize({ width, withoutEnlargement: true })
        .webp({ quality: 78 })
        .toBuffer();
      return { name, key: `${baseKey}-${name}.webp`, body: out };
    }),
  );
  return results;
}
```

### 11.4 Streaming transforms (low memory)

sharp is itself a Transform stream, so you can pipe from disk to disk:

```js
import { pipeline } from 'node:stream/promises';
import fs from 'node:fs';

await pipeline(
  fs.createReadStream('uploads/raw-file'),
  sharp().resize(800).jpeg({ quality: 80 }),
  fs.createWriteStream('uploads/processed.jpg'),
);
```

### 11.5 Tuning

- `sharp.concurrency(2)` limits libvips threads. Under heavy load, run image work in a worker queue (BullMQ) rather than inside the request.
- `sharp.cache(false)` can help with memory in long-running servers processing many unique files.
- Always set `.rotate()` before resizing if you want the EXIF orientation honoured, since metadata is stripped.
- Use `.withMetadata()` only if you deliberately want to keep EXIF (usually you do not, because of GPS leaks).

---

## 12. Serving Files

### 12.1 Static folder (public assets only)

```js
import path from 'node:path';

app.use('/static', express.static(path.resolve('public'), {
  maxAge: '1y',
  immutable: true,
  index: false,
  dotfiles: 'ignore',
}));
```

Serving the raw upload folder is **risky**. If users can upload `.html`, the browser may run the script in your origin. Prefer one of the options below.

### 12.2 Authorised downloads with `res.download` / `res.sendFile`

```js
app.get('/files/:id', requireAuth, async (req, res, next) => {
  try {
    const record = await db.file.findUnique({ where: { id: req.params.id } });
    if (!record || record.ownerId !== req.user.id) {
      return res.sendStatus(404); // 404 rather than 403 avoids leaking existence
    }

    const abs = path.join(UPLOAD_DIR, record.storedName); // storedName is server-generated
    res.download(abs, record.originalName, (err) => {
      if (err && !res.headersSent) next(err);
    });
  } catch (err) {
    next(err);
  }
});
```

`res.download` sets `Content-Disposition: attachment`, so the browser saves rather than renders. To display inline (for known-safe types, like images):

```js
res.type(record.mimeType);
res.set('X-Content-Type-Options', 'nosniff');
res.sendFile(abs, { headers: { 'Cache-Control': 'private, max-age=3600' } });
```

`sendFile` supports Range requests and conditional GET (ETag/Last-Modified) for free.

### 12.3 Streaming manually

```js
import fs from 'node:fs';
import { pipeline } from 'node:stream/promises';

app.get('/export/:name', requireAuth, async (req, res, next) => {
  try {
    const abs = safeJoin(UPLOAD_DIR, req.params.name);
    const stat = await fsp.stat(abs);
    res.set({
      'Content-Type': 'application/octet-stream',
      'Content-Length': stat.size,
      'Content-Disposition': 'attachment; filename="export.bin"',
    });
    await pipeline(fs.createReadStream(abs), res);
  } catch (err) {
    next(err);
  }
});
```

Using `pipeline` ensures streams are destroyed if the client disconnects, avoiding file descriptor leaks.

### 12.4 Serving from S3

- **Presigned GET**: redirect the user to a signed URL that expires in minutes.

```js
import { GetObjectCommand } from '@aws-sdk/client-s3';

app.get('/files/:id/url', requireAuth, async (req, res) => {
  const record = await findOwnedFile(req.params.id, req.user.id);
  if (!record) return res.sendStatus(404);

  const url = await getSignedUrl(
    s3,
    new GetObjectCommand({
      Bucket: process.env.S3_BUCKET,
      Key: record.key,
      ResponseContentDisposition: `attachment; filename="${encodeURIComponent(record.originalName)}"`,
    }),
    { expiresIn: 300 },
  );
  res.redirect(302, url);
});
```

- **CloudFront** in front of a private bucket (origin access control) for public, cacheable assets such as avatars.
- **Proxy stream** from S3 through Express only when you must run logic on every byte; it costs bandwidth.

---

## 13. Security Checklist

File upload is among the most abused features. Go through this list for every endpoint.

### 13.1 Filenames and paths

- **Never** use `file.originalname` for the stored path. Generate names with `crypto.randomUUID()` and store the original name in the DB only for display.
- Prevent path traversal when a name or id from the URL maps to a file:

```js
import path from 'node:path';

function safeJoin(base, userInput) {
  const resolved = path.resolve(base, userInput);
  if (resolved !== base && !resolved.startsWith(base + path.sep)) {
    throw new UploadError('Invalid path', 400);
  }
  return resolved;
}

safeJoin('/srv/uploads', '../../etc/passwd'); // throws UploadError
safeJoin('/srv/uploads', 'abc.png');          // '/srv/uploads/abc.png'
```

- Better still: look files up by an opaque DB id, never by user-provided paths.

### 13.2 Content

- Validate magic bytes, re-encode images, and cap dimensions and sizes.
- Whitelist allowed extensions and types. Do not blacklist.
- Never place uploads where a web server will execute them (PHP, CGI). Store outside the web root or in object storage.
- Scan with antivirus for documents shared between users.
- Serve user content with `X-Content-Type-Options: nosniff` and, for risky types, `Content-Disposition: attachment`.
- Serve user uploads from a **separate domain** (for example `usercontent.example.com`) so scripts cannot access your main origin cookies.
- Add a CSP such as `Content-Security-Policy: sandbox; default-src 'none'` on user-content responses.

### 13.3 Resource exhaustion

- Set `fileSize`, `files`, `fields`, `parts` limits.
- Limit upload request rate per user/IP and total storage per user.
- Use timeouts: `server.requestTimeout`, `server.headersTimeout` in Node, and proxy timeouts, so slow-loris uploads do not hold sockets forever.
- Use disk/streaming rather than memory for large files.
- Remove temp files on error and on a schedule.

### 13.4 Access control

- Authenticate before parsing the body.
- Authorise per object: check that the requester owns the file or has a share link.
- Do not make the bucket public. Use presigned URLs or a CDN with signed cookies for private content.
- Use CSRF protection if uploads rely on cookies (SameSite cookies, CSRF tokens).

### 13.5 Metadata and privacy

- Strip EXIF (GPS, device info) from images.
- Do not echo client-provided names back in HTML without escaping (stored XSS).
- Log upload events (user, key, size, type) for audit, but not file contents.

### 13.6 Quick threat table

| Threat | Mitigation |
|---|---|
| Upload of executable/script | Whitelist types, magic bytes, store off-web-root, nosniff |
| Path traversal via name | Random server-side names, `safeJoin` |
| Huge files / DoS | Limits, proxy caps, quotas, timeouts |
| Zip bomb / image bomb | `limitInputPixels`, avoid archives, size checks after decompression |
| Stored XSS via SVG/HTML | Block or sanitise, separate domain, CSP sandbox |
| Malware distribution | Antivirus scanning, quarantine until clean |
| Privacy leak (EXIF) | Re-encode with sharp |
| IDOR on downloads | Ownership check by DB id, signed URLs |

---

## 14. Putting It Together: A Full Avatar Upload Module

A compact but complete route combining authentication, limits, filtering, validation, processing and storage.

```js
// routes/avatar.js
import { Router } from 'express';
import multer from 'multer';
import sharp from 'sharp';
import { fileTypeFromBuffer } from 'file-type';
import { PutObjectCommand } from '@aws-sdk/client-s3';
import { requireAuth } from '../middleware/auth.js';
import { s3 } from '../lib/s3.js';
import { db } from '../lib/db.js';

const router = Router();

const MAX_BYTES = 3 * 1024 * 1024;
const ALLOWED_MIME = new Set(['image/jpeg', 'image/png', 'image/webp']);

class HttpError extends Error {
  constructor(status, message) {
    super(message);
    this.status = status;
  }
}

const upload = multer({
  storage: multer.memoryStorage(),
  limits: { fileSize: MAX_BYTES, files: 1, fields: 0 },
  fileFilter(req, file, cb) {
    if (!ALLOWED_MIME.has(file.mimetype)) {
      return cb(new HttpError(415, 'Only JPEG, PNG or WebP allowed'));
    }
    cb(null, true);
  },
});

router.put('/me/avatar', requireAuth, upload.single('avatar'), async (req, res) => {
  if (!req.file) throw new HttpError(400, 'Field "avatar" is required'); // Express 5 catches this

  const detected = await fileTypeFromBuffer(req.file.buffer);
  if (!detected || !ALLOWED_MIME.has(detected.mime)) {
    throw new HttpError(415, 'File content is not a supported image');
  }

  const body = await sharp(req.file.buffer, { limitInputPixels: 24_000_000 })
    .rotate()
    .resize(256, 256, { fit: 'cover' })
    .webp({ quality: 80 })
    .toBuffer()
    .catch(() => {
      throw new HttpError(422, 'Image could not be processed');
    });

  const key = `avatars/${req.user.id}/${Date.now()}.webp`;
  await s3.send(new PutObjectCommand({
    Bucket: process.env.S3_BUCKET,
    Key: key,
    Body: body,
    ContentType: 'image/webp',
    CacheControl: 'public, max-age=31536000, immutable',
  }));

  await db.user.update({ where: { id: req.user.id }, data: { avatarKey: key } });
  res.json({ avatarUrl: `${process.env.CDN_URL}/${key}` });
});

export default router;
```

Error handler to complete it:

```js
// middleware/errors.js
import multer from 'multer';

export function errorHandler(err, req, res, next) {
  if (res.headersSent) return next(err);

  if (err instanceof multer.MulterError) {
    const status = err.code === 'LIMIT_FILE_SIZE' ? 413 : 400;
    return res.status(status).json({ error: err.message, code: err.code });
  }
  if (err.status) {
    return res.status(err.status).json({ error: err.message });
  }
  req.log?.error({ err }, 'Unhandled error');
  res.status(500).json({ error: 'Internal Server Error' });
}
```

Sample session:

```bash
$ curl -i -X PUT -H "Authorization: Bearer $TOKEN" -F "avatar=@me.png" localhost:3000/me/avatar
HTTP/1.1 200 OK
{"avatarUrl":"https://cdn.example.com/avatars/42/1765432100000.webp"}

$ curl -i -X PUT -H "Authorization: Bearer $TOKEN" -F "avatar=@malware.exe;type=image/png" localhost:3000/me/avatar
HTTP/1.1 415 Unsupported Media Type
{"error":"File content is not a supported image"}

$ curl -i -X PUT -H "Authorization: Bearer $TOKEN" -F "avatar=@huge.jpg" localhost:3000/me/avatar
HTTP/1.1 413 Payload Too Large
{"error":"File too large","code":"LIMIT_FILE_SIZE"}
```

Testing this module (see note 17) is easy with Supertest:

```js
import request from 'supertest';

it('rejects a non-image disguised as png', async () => {
  const res = await request(app)
    .put('/me/avatar')
    .set('Authorization', `Bearer ${token}`)
    .attach('avatar', Buffer.from('not really an image'), { filename: 'x.png', contentType: 'image/png' });

  expect(res.status).toBe(415);
});
```

---

## Quick Cheat Sheet

```js
// Install
// npm i multer sharp file-type @aws-sdk/client-s3 @aws-sdk/lib-storage multer-s3

// Storage
multer({ dest: 'uploads/' })                           // quick disk with random names
multer({ storage: multer.diskStorage({ destination, filename }) })
multer({ storage: multer.memoryStorage() })            // req.file.buffer

// Middleware
upload.single('f')                 // req.file
upload.array('f', 5)               // req.files []
upload.fields([{ name:'a', maxCount:1 }])   // req.files { a: [] }
upload.none()                      // text-only multipart
// avoid upload.any()

// Limits
limits: { fileSize: 5*1024*1024, files: 5, fields: 20, parts: 30 }

// Filter
fileFilter(req, file, cb) { cb(null, true) }           // accept
fileFilter(req, file, cb) { cb(new Error('no')) }      // reject with error
fileFilter(req, file, cb) { cb(null, false) }          // skip silently

// Errors
err instanceof multer.MulterError   // err.code: LIMIT_FILE_SIZE, LIMIT_UNEXPECTED_FILE ...

// Validate
await fileTypeFromBuffer(buf)       // real type via magic bytes
sharp(buf, { limitInputPixels: 24e6 }).rotate().resize(256,256).webp().toBuffer()

// Serve
res.download(absPath, 'name.pdf')   // attachment
res.sendFile(absPath)               // inline, Range + ETag support
express.static(dir, { dotfiles:'ignore', index:false })
```

| Topic | Rule of thumb |
|---|---|
| Parser | `express.json()` does not parse multipart; use multer/busboy |
| Names | Generate random names; never trust `originalname` |
| Memory vs disk | Memory for small and processed; disk/stream for large |
| Large files | Presigned URL direct to S3 |
| Trust | Mimetype and extension are client-controlled; check magic bytes |
| Images | Re-encode with sharp, strip EXIF, cap pixels |
| Serving | Authorise by DB id, `nosniff`, attachment for risky types, separate domain |
| Errors | Handle `MulterError`, clean up temp files |

---

## Practice Questions

**1. Why does `req.body` remain empty when a form is submitted with files and only `express.json()` is mounted?**

<details>
<summary>Answer</summary>

Files are sent as `multipart/form-data`, which `express.json()` (and `express.urlencoded()`) do not parse. You need a multipart parser such as multer or busboy. Multer fills `req.body` with text fields and `req.file`/`req.files` with the uploaded files.
</details>

**2. What is the difference between `multer.diskStorage` and `multer.memoryStorage`, and when would you choose each?**

<details>
<summary>Answer</summary>

Disk storage streams the upload to a file, giving low and steady memory use; it suits large files or deferred processing. Memory storage places the whole file in `req.file.buffer`; it is convenient for small files you will immediately resize or forward, but requires strict `fileSize` limits because memory use scales with concurrent uploads.
</details>

**3. Which method would you use to accept up to 1 avatar and up to 8 gallery images in the same request, and what is the shape of `req.files`?**

<details>
<summary>Answer</summary>

`upload.fields([{ name: 'avatar', maxCount: 1 }, { name: 'gallery', maxCount: 8 }])`. `req.files` is an object keyed by field name, each value an array: `{ avatar: [file], gallery: [file, file, ...] }`.
</details>

**4. A client uploads `shell.php` with the header `Content-Type: image/jpeg`. Does a `fileFilter` that checks `file.mimetype` stop it? What should you do?**

<details>
<summary>Answer</summary>

No. The mimetype is supplied by the client and can be faked. Validate the actual bytes with `file-type` (magic numbers), whitelist extensions, re-encode images with sharp, generate your own stored filename, and store uploads where they cannot be executed.
</details>

**5. Name three multer limits and the error code produced when the file size limit is exceeded.**

<details>
<summary>Answer</summary>

Examples: `fileSize`, `files`, `fields`, `fieldSize`, `parts`. Exceeding `fileSize` yields a `MulterError` with code `LIMIT_FILE_SIZE`, which you typically map to HTTP 413.
</details>

**6. How do you catch multer errors in a central place?**

<details>
<summary>Answer</summary>

Add an error-handling middleware (four parameters) after the routes. Check `err instanceof multer.MulterError`, inspect `err.code`, and respond with a suitable status (413 for size, 400 for others). Other errors fall through to a generic 500 response.
</details>

**7. Why is streaming to S3 preferable to buffering the whole file, and what makes the stream safe under load?**

<details>
<summary>Answer</summary>

Streaming keeps memory bounded since only small chunks are held at a time, and it starts the S3 upload before the client has finished sending. Piping propagates backpressure, so a slow S3 slows the incoming stream rather than ballooning memory. Use `lib-storage` `Upload` for multipart handling and retries, enforce size limits, and abort the upload on client disconnect.
</details>

**8. What are presigned URLs and why use them for uploads?**

<details>
<summary>Answer</summary>

A presigned URL is a time-limited URL signed with your credentials that lets the client PUT (or POST) an object directly to S3. Your Express server only authenticates the user, validates the intended type and size, and issues the URL. It removes upload bandwidth and memory load from your servers. You then confirm and post-process (scan, move) the object.
</details>

**9. Why call `.rotate()` and re-encode with sharp when processing user images?**

<details>
<summary>Answer</summary>

`.rotate()` applies the EXIF orientation before metadata is stripped, so images do not appear sideways. Re-encoding decodes and rewrites the pixels, which rejects corrupt files, neutralises payloads hidden in metadata or polyglot files, strips private EXIF data such as GPS, normalises the format and lets you resize. Combine with `limitInputPixels` to avoid decompression bombs.
</details>

**10. List four security measures when serving user-uploaded files.**

<details>
<summary>Answer</summary>

Any four of: look files up by DB id and check ownership; use `Content-Disposition: attachment` for downloads; send `X-Content-Type-Options: nosniff`; serve from a separate domain or CDN; apply a restrictive CSP/sandbox; avoid serving SVG/HTML inline; use presigned URLs with short expiry; prevent path traversal with random names and `safeJoin`; keep buckets private.
</details>
