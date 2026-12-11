# Express Templates and Static Files

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Two Ways to Serve Content](#1-two-ways-to-serve-content)
2. [Serving Static Files with express.static](#2-serving-static-files-with-expressstatic)
3. [express.static Options](#3-expressstatic-options)
4. [Caching Headers](#4-caching-headers)
5. [Multiple Static Directories and Virtual Prefixes](#5-multiple-static-directories-and-virtual-prefixes)
6. [Static Files in Production](#6-static-files-in-production)
7. [Server-Side Rendering Basics](#7-server-side-rendering-basics)
8. [View Engine Setup](#8-view-engine-setup)
9. [res.render in Depth](#9-resrender-in-depth)
10. [EJS](#10-ejs)
11. [Pug](#11-pug)
12. [Handlebars](#12-handlebars)
13. [Layouts and Partials](#13-layouts-and-partials)
14. [Forms, Flash Messages and Redirects](#14-forms-flash-messages-and-redirects)
15. [Security in Templates](#15-security-in-templates)
16. [Choosing an Engine and Alternatives](#16-choosing-an-engine-and-alternatives)
17. [Common Mistakes](#17-common-mistakes)
18. [Quick Cheat Sheet](#quick-cheat-sheet)
19. [Practice Questions](#practice-questions)

---

## 1. Two Ways to Serve Content

A web server typically delivers two kinds of content:

1. **Static files**: files that exist on disk and are sent as is (images, CSS, client JavaScript, fonts, PDFs, a built single-page app).
2. **Dynamic pages**: HTML built on the server per request from a template plus data (a user's dashboard, a product list).

Express handles both:

| Need                          | Tool                                  |
| ----------------------------- | ------------------------------------- |
| Send files unchanged          | `express.static`, `res.sendFile`      |
| Generate HTML with data       | View engine + `res.render`            |
| Send JSON for a frontend app  | `res.json` (see REST note)            |

This note covers the first two. A typical project mixes them: templates produce the HTML, which then links to static CSS/JS served by `express.static`.

Project layout used in the examples:

```
my-site/
├── package.json
├── server.js
├── public/            <- static files, served as-is
│   ├── css/style.css
│   ├── js/app.js
│   └── images/logo.png
└── views/             <- templates, rendered on demand
    ├── layouts/main.ejs
    ├── partials/header.ejs
    ├── index.ejs
    └── about.ejs
```

---

## 2. Serving Static Files with express.static

`express.static` is built-in middleware (no install needed) that maps URL paths to files in a directory.

```js
import express from 'express';
import path from 'node:path';
import { fileURLToPath } from 'node:url';

const __dirname = path.dirname(fileURLToPath(import.meta.url));   // ESM has no __dirname
const app = express();

app.use(express.static(path.join(__dirname, 'public')));

app.listen(3000, () => console.log('http://localhost:3000'));
```

In Node 22 you can write `import.meta.dirname` instead:

```js
app.use(express.static(path.join(import.meta.dirname, 'public')));
```

Now the file `public/css/style.css` is available at `/css/style.css`. Note that the directory name (`public`) is **not** part of the URL.

```bash
curl -i http://localhost:3000/css/style.css
# HTTP/1.1 200 OK
# Accept-Ranges: bytes
# Cache-Control: public, max-age=0
# Last-Modified: Tue, 10 Dec 2026 09:12:04 GMT
# ETag: W/"2a-193b8f1c2d0"
# Content-Type: text/css; charset=utf-8
# Content-Length: 42
#
# body { font-family: system-ui; margin: 2rem; }

curl -i http://localhost:3000/css/missing.css
# HTTP/1.1 404 Not Found   (falls through to the next middleware, ends in Express's default 404)
```

### Why use an absolute path

If you write `express.static('public')`, Express resolves it relative to the **current working directory** of the process, not the file's location. Running `node src/server.js` from a different folder would break it. Always build an absolute path.

### Index files

A request to a directory serves `index.html` if present:

```
public/index.html   ->  GET /  returns this file
public/docs/index.html  ->  GET /docs/ (redirect adds the trailing slash)
```

### What the middleware does behind the scenes

1. Takes the request path, decodes it, rejects anything containing `..` traversal.
2. Looks for a matching file under the root directory.
3. If found: sets `Content-Type` (from extension), `ETag`, `Last-Modified`, `Cache-Control`, supports `Range` requests and conditional requests (`If-None-Match`), then streams the file.
4. If not found: calls `next()` so later routes can handle the request (unless `fallthrough: false`).

Because it calls `next()` on a miss, the **order** of registration matters: put `express.static` before routes that might otherwise shadow it, and before your 404 handler.

### res.sendFile and res.download

For a single file served from a route:

```js
app.get('/report', (req, res) => {
  res.sendFile(path.join(import.meta.dirname, 'files', 'report.pdf'));
});

app.get('/report/download', (req, res) => {
  res.download(path.join(import.meta.dirname, 'files', 'report.pdf'), 'Q4-report.pdf');
  // sets Content-Disposition: attachment; filename="Q4-report.pdf"
});
```

`sendFile` needs an **absolute** path, or a relative path plus the `root` option:

```js
res.sendFile('report.pdf', { root: path.join(import.meta.dirname, 'files') });
```

Never pass user input directly to `sendFile`. With `root` set, `..` traversal is rejected, which makes it the safe form:

```js
app.get('/files/:name', (req, res, next) => {
  res.sendFile(req.params.name, { root: FILES_DIR, dotfiles: 'deny' }, (err) => {
    if (err) next(err);       // err.status is 404 when missing
  });
});
```

---

## 3. express.static Options

`express.static(root, options)` accepts these options (all pass through to the `send` library).

```js
app.use(express.static(publicDir, {
  dotfiles: 'ignore',
  etag: true,
  extensions: ['html', 'htm'],
  fallthrough: true,
  immutable: false,
  index: 'index.html',
  lastModified: true,
  maxAge: '1d',
  redirect: true,
  setHeaders(res, filePath, stat) {
    if (filePath.endsWith('.html')) res.setHeader('Cache-Control', 'no-cache');
  },
}));
```

| Option         | Default       | Meaning                                                                                  |
| -------------- | ------------- | ---------------------------------------------------------------------------------------- |
| `dotfiles`     | `"ignore"`    | How to treat files starting with `.`: `allow`, `deny` (403), `ignore` (404/next)         |
| `etag`         | `true`        | Generate weak ETag header                                                                |
| `extensions`   | `false`       | Try these extensions if the exact file is missing: `/about` serves `about.html`          |
| `fallthrough`  | `true`        | On miss call `next()`; with `false`, respond with the error (404) directly               |
| `immutable`    | `false`       | Add `immutable` to `Cache-Control` (use with `maxAge` for fingerprinted files)           |
| `index`        | `index.html`  | Directory index file name; `false` to disable                                            |
| `lastModified` | `true`        | Send `Last-Modified` from file mtime                                                     |
| `maxAge`       | `0`           | `max-age` in ms or an `ms` string like `'30d'`                                           |
| `redirect`     | `true`        | Redirect `/dir` to `/dir/`                                                               |
| `setHeaders`   | none          | Function to set custom headers per file                                                  |
| `acceptRanges` | `true`        | Support `Range` requests (video/audio seeking, resumed downloads)                        |
| `cacheControl` | `true`        | Set `Cache-Control`; `false` to manage yourself                                          |

### Examples of options in action

**extensions** for clean URLs:

```js
app.use(express.static(publicDir, { extensions: ['html'] }));
```

```bash
curl -s localhost:3000/about
# <!doctype html><title>About</title>...   (served from public/about.html)
```

**dotfiles** for security:

```js
app.use(express.static(publicDir, { dotfiles: 'deny' }));
```

```bash
curl -i localhost:3000/.env
# HTTP/1.1 403 Forbidden
```

Do not put secrets in the public folder in the first place; this is a second line of defense.

**fallthrough: false** to stop a static miss from reaching other handlers:

```js
app.use('/assets', express.static(assetsDir, { fallthrough: false }));
// GET /assets/nope.png -> 404 error is sent to your error handler
```

**setHeaders** to customize per type:

```js
app.use(express.static(publicDir, {
  setHeaders(res, filePath) {
    if (/\.(js|css|woff2|png|jpg|svg)$/.test(filePath)) {
      res.setHeader('Cache-Control', 'public, max-age=31536000, immutable');
    } else {
      res.setHeader('Cache-Control', 'no-cache');
    }
    if (filePath.endsWith('.wasm')) res.setHeader('Content-Type', 'application/wasm');
  },
}));
```

### Single-page app fallback

SPAs (React, Vue) use client-side routing, so unknown paths should return `index.html`:

```js
app.use(express.static(distDir));

// API routes first...
app.use('/api', apiRouter);

// ...then SPA fallback (Express 5 wildcard syntax)
app.get('/*splat', (req, res) => {
  res.sendFile(path.join(distDir, 'index.html'));
});
// Express 4: app.get('*', ...)
```

Make sure `/api/...` 404s remain JSON and do not accidentally return the HTML shell.

---

## 4. Caching Headers

Caching lets browsers and CDNs skip downloads and is the largest performance win for static files. Two mechanisms exist.

### 1. Freshness: `Cache-Control: max-age`

The browser reuses the cached copy without contacting the server until it expires.

```
Cache-Control: public, max-age=3600
```

Directives to know:

| Directive         | Meaning                                                                  |
| ----------------- | ------------------------------------------------------------------------ |
| `public`          | Any cache (browser, CDN, proxy) may store it                             |
| `private`         | Only the user's browser may store it (personalized content)              |
| `max-age=N`       | Fresh for N seconds                                                      |
| `s-maxage=N`      | Like max-age but only for shared caches (CDNs)                           |
| `no-cache`        | May store, but must revalidate with the server before use                |
| `no-store`        | Never store (sensitive data)                                             |
| `immutable`       | Will never change during freshness lifetime: skip revalidation on reload |
| `must-revalidate` | Once stale, must not be reused without revalidation                      |
| `stale-while-revalidate=N` | Serve stale while fetching a fresh copy in the background       |

### 2. Validation: `ETag` and `Last-Modified`

When the cached copy is stale (or `no-cache`), the browser asks "has it changed?" with conditional headers. If not, the server replies with `304 Not Modified` and no body.

```bash
curl -i http://localhost:3000/css/style.css
# HTTP/1.1 200 OK
# ETag: W/"2a-193b8f1c2d0"
# Last-Modified: Tue, 10 Dec 2026 09:12:04 GMT
# Cache-Control: public, max-age=0

curl -i http://localhost:3000/css/style.css -H 'If-None-Match: W/"2a-193b8f1c2d0"'
# HTTP/1.1 304 Not Modified
# ETag: W/"2a-193b8f1c2d0"
# (no body)
```

`express.static` handles this automatically.

### A sensible strategy

Different files deserve different policies:

| File type                                | Policy                                                  |
| ---------------------------------------- | ------------------------------------------------------- |
| HTML pages                               | `no-cache` (always revalidate, cheap 304s)              |
| Fingerprinted assets (`app.3f9a1c.js`)   | `public, max-age=31536000, immutable`                   |
| Images / fonts without hashes            | `max-age` of days or weeks                              |
| API JSON with private data               | `private, no-store` or short max-age                    |

**Fingerprinting (cache busting)**: build tools (Vite, webpack, esbuild) add a content hash to filenames. When the content changes, the filename changes, so you can cache for a year safely. Without hashes, a long `maxAge` means users keep stale assets.

```js
app.use('/assets', express.static(path.join(distDir, 'assets'), {
  maxAge: '1y',
  immutable: true,
}));

app.use(express.static(distDir, { maxAge: 0, etag: true }));   // index.html and the rest
```

```bash
curl -I http://localhost:3000/assets/app.3f9a1c.js
# HTTP/1.1 200 OK
# Cache-Control: public, max-age=31536000, immutable
```

### Setting cache headers on dynamic routes

```js
app.get('/api/countries', (req, res) => {
  res.set('Cache-Control', 'public, max-age=86400');
  res.json(countries);
});

app.get('/dashboard', requireLogin, (req, res) => {
  res.set('Cache-Control', 'private, no-store');
  res.render('dashboard');
});
```

### Conditional requests on dynamic content

Express computes an ETag for `res.send` / `res.json` bodies by default and answers `If-None-Match` with 304 automatically (`req.fresh`). Configure it with:

```js
app.set('etag', 'strong');    // 'weak' (default), 'strong', false, or a custom function
```

### Compression

Static text assets compress well. Use the `compression` middleware (or let nginx/CDN do it):

```bash
npm install compression
```

```js
import compression from 'compression';
app.use(compression());       // before express.static
```

```bash
curl -I -H 'Accept-Encoding: gzip' localhost:3000/js/app.js
# Content-Encoding: gzip
# Vary: Accept-Encoding
```

---

## 5. Multiple Static Directories and Virtual Prefixes

You can call `express.static` more than once. Express tries them in order until one finds the file.

```js
app.use(express.static(path.join(import.meta.dirname, 'public')));
app.use(express.static(path.join(import.meta.dirname, 'uploads')));
```

### Virtual path prefix

Mounting under a path means the URL prefix does not exist on disk:

```js
app.use('/static', express.static(path.join(import.meta.dirname, 'public')));
```

```bash
curl -I localhost:3000/static/css/style.css   # 200 (file is public/css/style.css)
curl -I localhost:3000/css/style.css          # 404
```

This is useful for avoiding collisions with API routes and for CDN rules (everything under `/static` is cacheable).

### Serving node_modules assets

You can expose a specific package file without copying it:

```js
app.use('/vendor/bootstrap', express.static(
  path.join(import.meta.dirname, 'node_modules/bootstrap/dist')
));
```

```html
<link rel="stylesheet" href="/vendor/bootstrap/css/bootstrap.min.css">
```

Only expose the exact `dist` directories you need, not all of `node_modules`.

### User uploads

Keep uploaded files outside the code tree and serve them with restrictions:

```js
app.use('/uploads', express.static('/var/data/uploads', {
  dotfiles: 'deny',
  index: false,                 // no directory listing behavior
  setHeaders(res) {
    res.setHeader('X-Content-Type-Options', 'nosniff');
    res.setHeader('Content-Disposition', 'attachment');   // download, never execute in browser
  },
}));
```

Important: Express's static middleware does not list directories; there is no autoindex. Use `serve-index` if you really want that.

---

## 6. Static Files in Production

`express.static` is convenient and reasonably fast, but Node is not the best tool for serving large amounts of static files at scale.

Production recommendations:

1. **Put a reverse proxy in front** (nginx, Caddy, HAProxy). It serves static files directly from disk with kernel-level `sendfile`, handles TLS, gzip/brotli, HTTP/2, and buffers slow clients.
2. **Use a CDN** (CloudFront, Cloudflare, Fastly) so assets are served from edge locations. Set long `Cache-Control` on fingerprinted files.
3. **Upload large user media to object storage** (S3, GCS) and serve via CDN or presigned URLs, not from the app server disk.
4. **Set `NODE_ENV=production`** for faster view caching and less verbose output.

A small nginx example:

```nginx
server {
  listen 80;
  server_name example.com;

  location /static/ {
    alias /srv/my-site/public/;
    expires 1y;
    add_header Cache-Control "public, immutable";
    access_log off;
  }

  location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }
}
```

When behind a proxy, tell Express so `req.protocol`, `req.ip` and secure cookies behave:

```js
app.set('trust proxy', 1);
```

### Security headers for static assets

```bash
npm install helmet
```

```js
import helmet from 'helmet';
app.use(helmet());            // sets CSP, X-Content-Type-Options, HSTS and more
```

Note that Helmet's default Content-Security-Policy blocks inline scripts and third party CDNs; configure `contentSecurityPolicy.directives` to allow what you use.

### Quick benchmark mindset

Measure before optimizing. For a small app, `express.static` plus compression and sane cache headers is perfectly fine.

---

## 7. Server-Side Rendering Basics

**Server-side rendering (SSR)** means the server builds the final HTML for each request and sends it to the browser. The browser just displays it.

Flow:

```
Browser  --GET /users-->  Express route
                            |-- fetch data (DB / API)
                            |-- res.render('users', { users })
                            |      template engine merges template + data
                            v
Browser  <--HTML response-- full HTML page
```

### SSR versus client-side rendering (CSR)

| Aspect              | SSR (templates)                         | CSR (SPA + JSON API)                     |
| ------------------- | --------------------------------------- | ---------------------------------------- |
| First paint         | Fast, HTML arrives complete             | Slower, JS must load and run first       |
| SEO                 | Excellent by default                    | Needs extra work (prerender/SSR)         |
| Interactivity       | Page reloads per navigation (or sprinkle JS) | Smooth, app-like                     |
| Server load         | Higher (renders HTML)                   | Lower (just JSON)                        |
| Complexity          | Simple for content sites                | Larger front-end toolchain               |
| Best for            | Blogs, admin panels, dashboards, email  | Highly interactive apps                  |

SSR with template engines is perfectly modern for many apps, especially when enhanced with small amounts of JavaScript (htmx, Alpine, Turbo).

### A template engine in one idea

A template is HTML with holes. The engine fills the holes with data.

```html
<!-- template -->
<h1>Hello, <%= name %>!</h1>
```

```js
// data: { name: 'Asha' }
```

```html
<!-- output -->
<h1>Hello, Asha!</h1>
```

Engines also provide conditionals, loops, includes (partials), layouts, and HTML escaping.

---

## 8. View Engine Setup

Express talks to engines through two settings and one method.

```js
app.set('views', path.join(import.meta.dirname, 'views'));   // directory with templates
app.set('view engine', 'ejs');                               // default extension and engine
```

Express then uses `require`-style loading of the engine module (`ejs`) automatically, because many engines expose an `__express` function.

Full minimal example with EJS:

```bash
npm init -y
npm install express ejs
```

```json
{ "type": "module" }
```

```js
// server.js
import express from 'express';
import path from 'node:path';

const app = express();

app.set('views', path.join(import.meta.dirname, 'views'));
app.set('view engine', 'ejs');

app.use(express.static(path.join(import.meta.dirname, 'public')));

app.get('/', (req, res) => {
  res.render('index', { title: 'Home', user: { name: 'Asha' } });
});

app.listen(3000);
```

```html
<!-- views/index.ejs -->
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title><%= title %></title>
  <link rel="stylesheet" href="/css/style.css">
</head>
<body>
  <h1>Welcome, <%= user.name %></h1>
</body>
</html>
```

```bash
curl -i http://localhost:3000/
# HTTP/1.1 200 OK
# Content-Type: text/html; charset=utf-8
#
# <!doctype html>
# <html lang="en">
# <head>
#   <meta charset="utf-8">
#   <title>Home</title>
# ...
#   <h1>Welcome, Asha</h1>
```

### Settings that matter

| Setting         | Purpose                                                              |
| --------------- | -------------------------------------------------------------------- |
| `views`         | Directory (or array of directories) searched for templates           |
| `view engine`   | Default engine, so you can omit the extension in `res.render`        |
| `view cache`    | Cache compiled templates; enabled by default in production           |

```js
app.set('views', [dirA, dirB]);        // searched in order
app.set('view cache', true);           // force on
app.disable('x-powered-by');
```

### Using an engine whose name does not match the extension

```js
import { engine } from 'express-handlebars';

app.engine('hbs', engine({ extname: '.hbs' }));   // register engine for .hbs
app.set('view engine', 'hbs');

// Or a custom engine for .html files with EJS
import ejs from 'ejs';
app.engine('html', ejs.renderFile);
app.set('view engine', 'html');
```

`app.engine(ext, callback)` where the callback has the signature `(filePath, options, callback)`. You can write a tiny engine yourself:

```js
import fs from 'node:fs';

app.engine('tpl', (filePath, options, callback) => {
  fs.readFile(filePath, 'utf8', (err, content) => {
    if (err) return callback(err);
    const rendered = content.replace(/#(\w+)#/g, (_, key) => String(options[key] ?? ''));
    callback(null, rendered);
  });
});
app.set('view engine', 'tpl');
```

```
<!-- views/hello.tpl -->
<h1>#title#</h1>
```

---

## 9. res.render in Depth

```js
res.render(view, [locals], [callback])
```

1. Resolves `view` to a file using `views` and the default extension.
2. Merges data: `app.locals` (app-wide), `res.locals` (per-request), and the `locals` argument (per-render). Later wins on conflicts.
3. Calls the engine, gets HTML.
4. Sends it with status 200 and `Content-Type: text/html` (or passes errors to `next`).

```js
app.get('/products', async (req, res) => {
  const products = await db.products.list();
  res.status(200).render('products/list', { products, title: 'Products' });
});
```

The view name `products/list` maps to `views/products/list.ejs`.

### app.locals and res.locals

```js
app.locals.siteName = 'My Shop';                  // available in every template
app.locals.formatPrice = (n) => `$${n.toFixed(2)}`;

app.use((req, res, next) => {
  res.locals.currentUser = req.user ?? null;      // per request, every render in this request
  res.locals.path = req.path;
  next();
});
```

```html
<nav>
  <a href="/" class="<%= path === '/' ? 'active' : '' %>">Home</a>
  <% if (currentUser) { %>
    <span>Hi, <%= currentUser.name %></span>
  <% } else { %>
    <a href="/login">Login</a>
  <% } %>
</nav>
<footer>&copy; <%= siteName %></footer>
```

Using `res.locals` is the standard way for middleware (auth, flash messages, CSRF token) to feed data into templates.

### The callback form

If you pass a callback, Express does **not** send the response; you get the HTML string. Useful for emails and caching:

```js
res.render('emails/welcome', { name: 'Asha' }, (err, html) => {
  if (err) return next(err);
  mailer.send({ to: 'asha@example.com', html });
  res.json({ queued: true });
});
```

Or render to a string outside a response with `app.render` (same callback form):

```js
app.render('emails/welcome', { name: 'Asha' }, (err, html) => { /* ... */ });
```

### Setting status codes and content type

```js
res.status(404).render('404', { url: req.originalUrl });
res.status(500).render('error', { message: 'Something broke' });
res.type('text/html');   // default for render; override only if needed
```

### Error handling with render

Template errors (missing variable, syntax error) surface as errors. In Express 5 with async handlers they propagate to your error handler:

```js
app.use((err, req, res, next) => {
  if (res.headersSent) return next(err);
  res.status(err.status ?? 500);
  if (req.accepts(['html', 'json']) === 'json') {
    return res.json({ error: err.message });
  }
  res.render('error', { message: process.env.NODE_ENV === 'production' ? 'Server error' : err.message });
});
```

### Content negotiation: HTML or JSON from the same route

```js
app.get('/users/:id', async (req, res) => {
  const user = await db.users.find(req.params.id);
  res.format({
    html: () => res.render('users/show', { user }),
    json: () => res.json(user),
    default: () => res.status(406).send('Not Acceptable'),
  });
});
```

```bash
curl -H 'Accept: application/json' localhost:3000/users/1
# {"id":1,"name":"Asha"}

curl -H 'Accept: text/html' localhost:3000/users/1
# <!doctype html>... <h1>Asha</h1>
```

---

## 10. EJS

**EJS** (Embedded JavaScript) is plain HTML with JavaScript tags. It has almost no new syntax to learn, which makes it the most popular choice for beginners.

```bash
npm install ejs
```

### Tags

| Tag      | Meaning                                              |
| -------- | ---------------------------------------------------- |
| `<%= x %>` | Output value, **HTML-escaped**                     |
| `<%- x %>` | Output value, **raw** (unescaped), for trusted HTML |
| `<% code %>` | Run JavaScript, no output (if, for)              |
| `<%# note %>` | Comment                                         |
| `<%_ ... _%>` | Scriptlet that strips surrounding whitespace    |
| `<%- include('partial') %>` | Include another template           |
| `-%>`    | Trim following newline                               |

### Example: list with conditionals

```html
<!-- views/users/list.ejs -->
<h1><%= title %></h1>

<% if (users.length === 0) { %>
  <p>No users yet.</p>
<% } else { %>
  <ul>
    <% users.forEach(user => { %>
      <li>
        <a href="/users/<%= user.id %>"><%= user.name %></a>
        <% if (user.isAdmin) { %><strong>(admin)</strong><% } %>
      </li>
    <% }) %>
  </ul>
<% } %>
```

```js
app.get('/users', (req, res) => {
  res.render('users/list', {
    title: 'Team',
    users: [
      { id: 1, name: 'Asha', isAdmin: true },
      { id: 2, name: 'Ravi', isAdmin: false },
    ],
  });
});
```

```bash
curl -s localhost:3000/users
# <h1>Team</h1>
#
#   <ul>
#       <li>
#         <a href="/users/1">Asha</a>
#         <strong>(admin)</strong>
#       </li>
#       <li>
#         <a href="/users/2">Ravi</a>
#       </li>
#   </ul>
```

### Escaping behavior

```js
res.render('demo', { bio: '<script>alert(1)</script>' });
```

```html
<p><%= bio %></p>   <!-- &lt;script&gt;alert(1)&lt;/script&gt; : safe -->
<p><%- bio %></p>   <!-- <script>alert(1)</script> : XSS! only use for trusted HTML -->
```

### Undefined variables

EJS throws `ReferenceError: x is not defined` if a variable was not passed. Guard with `locals`:

```html
<%= locals.subtitle ?? '' %>
<% if (locals.user) { %> ... <% } %>
```

### Includes with data

```html
<%- include('../partials/card', { title: 'Hello', body: 'World' }) %>
```

Paths are relative to the including file.

---

## 11. Pug

**Pug** (formerly Jade) uses indentation instead of closing tags. It is terse and powerful, with built-in layouts (`extends`/`block`), mixins and includes.

```bash
npm install pug
```

```js
app.set('view engine', 'pug');
app.set('views', path.join(import.meta.dirname, 'views'));
```

### Syntax tour

```pug
//- views/index.pug  (this comment is not output)
doctype html
html(lang="en")
  head
    meta(charset="utf-8")
    title= title
    link(rel="stylesheet" href="/css/style.css")
  body
    h1 Welcome, #{user.name}
    p.lead This is a paragraph with class "lead".
    a#cta(href="/signup" class="btn btn-primary") Sign up

    if users.length
      ul
        each user in users
          li
            a(href=`/users/${user.id}`)= user.name
    else
      p No users yet

    //- raw HTML (unescaped) with !{ }
    div!= trustedHtml
```

Key points:

- `tag(attr="v")` attributes; `.class` and `#id` shortcuts (a `div` is implied).
- `=` outputs escaped; `!=` outputs unescaped; `#{x}` interpolates escaped; `!{x}` raw.
- Indentation defines nesting; mixing tabs and spaces breaks templates.

### Layout inheritance

```pug
//- views/layout.pug
doctype html
html
  head
    title #{title} | My Site
    block styles
  body
    include partials/nav
    main
      block content
    footer
      block footer
        p &copy; My Site
    block scripts
```

```pug
//- views/about.pug
extends layout

block content
  h1 About us
  p We build things.

block scripts
  script(src="/js/about.js")
```

### Mixins (reusable components)

```pug
mixin card(title)
  .card
    h3= title
    if block
      block
    else
      p No content

+card('Hello')
  p Custom content
```

---

## 12. Handlebars

**Handlebars** uses `{{ }}` "logic-less" templates: only simple helpers like `#if` and `#each`, with more complex logic moved into helper functions. In Express it is used through the `express-handlebars` package, which also provides layouts and partials.

```bash
npm install express-handlebars
```

```js
import { engine } from 'express-handlebars';

app.engine('hbs', engine({
  extname: '.hbs',
  defaultLayout: 'main',
  layoutsDir: path.join(import.meta.dirname, 'views/layouts'),
  partialsDir: path.join(import.meta.dirname, 'views/partials'),
  helpers: {
    upper: (s) => String(s).toUpperCase(),
    eq: (a, b) => a === b,
    year: () => new Date().getFullYear(),
  },
}));
app.set('view engine', 'hbs');
app.set('views', path.join(import.meta.dirname, 'views'));
```

### Syntax

```handlebars
{{!-- views/products.hbs --}}
<h1>{{title}}</h1>

{{#if products.length}}
  <ul>
    {{#each products}}
      <li class="{{#if this.onSale}}sale{{/if}}">
        {{@index}}. {{this.name}} - {{upper this.category}}
        {{#if (eq this.stock 0)}}<em>Out of stock</em>{{/if}}
      </li>
    {{/each}}
  </ul>
{{else}}
  <p>Nothing here.</p>
{{/if}}

{{{trustedHtml}}}     {{!-- triple braces: raw, unescaped --}}
{{> productCard name="Widget"}}   {{!-- partial --}}
```

- `{{x}}` escapes; `{{{x}}}` does not.
- `{{#each}}` exposes `this`, `@index`, `@key`, `@first`, `@last`.
- Subexpressions: `{{#if (eq a b)}}`.
- Access parent context with `../name`.

### Layout file

```handlebars
{{!-- views/layouts/main.hbs --}}
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>{{title}}</title>
  <link rel="stylesheet" href="/css/style.css">
</head>
<body>
  {{> header}}
  <main>
    {{{body}}}      {{!-- the page template is injected here --}}
  </main>
  <footer>&copy; {{year}}</footer>
</body>
</html>
```

Render with a different layout or none:

```js
res.render('login', { layout: 'minimal' });
res.render('fragment', { layout: false });
```

### Quick comparison of the three engines

| Feature        | EJS                         | Pug                           | Handlebars                    |
| -------------- | --------------------------- | ----------------------------- | ----------------------------- |
| Syntax         | HTML + JS tags              | Indentation-based, no tags    | HTML + `{{ }}` mustaches      |
| Learning curve | Lowest                      | Medium (new syntax)           | Low                           |
| Logic in views | Full JavaScript             | JavaScript expressions        | Minimal, use helpers          |
| Layouts        | Via include or `express-ejs-layouts` | Built-in `extends`   | Via `express-handlebars`      |
| Best for       | Quick projects, JS devs     | Concise templates             | Strict separation, shared client/server templates |

---

## 13. Layouts and Partials

Nearly every page shares a header, navigation, and footer. Avoid copying them.

- **Partial**: a reusable fragment (nav, card, form field), included where needed.
- **Layout**: a wrapper template that places the page content inside a shared shell.

### EJS: include partials

```html
<!-- views/partials/header.ejs -->
<header>
  <a href="/" class="logo"><%= siteName %></a>
  <nav>
    <a href="/" class="<%= path === '/' ? 'active' : '' %>">Home</a>
    <a href="/about" class="<%= path === '/about' ? 'active' : '' %>">About</a>
  </nav>
</header>
```

```html
<!-- views/partials/footer.ejs -->
<footer><small>&copy; <%= new Date().getFullYear() %> <%= siteName %></small></footer>
```

```html
<!-- views/about.ejs -->
<%- include('partials/head', { title: 'About' }) %>
<body>
  <%- include('partials/header') %>
  <main>
    <h1>About</h1>
  </main>
  <%- include('partials/footer') %>
</body>
</html>
```

Use `<%-` (raw) for `include`, otherwise the included HTML would be escaped.

### EJS: a true layout with express-ejs-layouts

```bash
npm install express-ejs-layouts
```

```js
import expressLayouts from 'express-ejs-layouts';

app.use(expressLayouts);
app.set('layout', 'layouts/main');     // default layout file
```

```html
<!-- views/layouts/main.ejs -->
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title><%= title %></title>
  <link rel="stylesheet" href="/css/style.css">
</head>
<body>
  <%- include('../partials/header') %>
  <main><%- body %></main>
  <%- include('../partials/footer') %>
</body>
</html>
```

```html
<!-- views/about.ejs: only the page content -->
<h1>About</h1>
<p>We build things.</p>
```

```js
res.render('about', { title: 'About' });
res.render('login', { title: 'Login', layout: 'layouts/bare' });   // alternate layout
```

### A layout helper without dependencies

You can implement layouts with plain EJS by passing the content as a variable:

```js
import ejs from 'ejs';

function renderWithLayout(res, view, data = {}) {
  res.render(view, data, (err, body) => {
    if (err) throw err;
    res.render('layouts/main', { ...data, body });
  });
}
```

### Passing blocks (styles/scripts per page)

With Pug, `block` handles this natively. With EJS layouts, use extractable sections:

```js
app.set('layout extractScripts', true);
app.set('layout extractStyles', true);
```

```html
<!-- in layout -->
<%- style %>
...
<%- script %>
```

### Partials with parameters and loops

```html
<!-- views/partials/product-card.ejs -->
<article class="card">
  <h3><%= product.name %></h3>
  <p><%= formatPrice(product.price) %></p>
  <a href="/products/<%= product.id %>">View</a>
</article>
```

```html
<!-- views/products/list.ejs -->
<section class="grid">
  <% products.forEach(product => { %>
    <%- include('../partials/product-card', { product }) %>
  <% }) %>
</section>
```

### Organizing views

```
views/
├── layouts/
│   ├── main.ejs
│   └── bare.ejs
├── partials/
│   ├── head.ejs
│   ├── header.ejs
│   ├── footer.ejs
│   └── flash.ejs
├── pages/
│   ├── home.ejs
│   └── about.ejs
├── users/
│   ├── list.ejs
│   └── show.ejs
└── errors/
    ├── 404.ejs
    └── 500.ejs
```

Group by feature (`users/`, `products/`) as the app grows.

---

## 14. Forms, Flash Messages and Redirects

SSR apps are built around the **Post/Redirect/Get** pattern: after a successful form POST, redirect to a GET page so a browser refresh does not resubmit the form.

### A complete form flow

```js
app.use(express.urlencoded({ extended: false }));    // parse HTML form bodies

app.get('/contact', (req, res) => {
  res.render('contact', { errors: [], values: {} });
});

app.post('/contact', (req, res) => {
  const { name = '', email = '', message = '' } = req.body ?? {};
  const errors = [];
  if (!name.trim()) errors.push('Name is required');
  if (!/^\S+@\S+\.\S+$/.test(email)) errors.push('Valid email is required');

  if (errors.length) {
    return res.status(422).render('contact', { errors, values: { name, email, message } });
  }

  // save / send...
  res.redirect(303, '/contact/thanks');         // 303 See Other turns POST into GET
});

app.get('/contact/thanks', (req, res) => res.render('thanks'));
```

```html
<!-- views/contact.ejs -->
<% if (errors.length) { %>
  <ul class="errors">
    <% errors.forEach(e => { %><li><%= e %></li><% }) %>
  </ul>
<% } %>

<form method="post" action="/contact">
  <input name="name"  value="<%= values.name  ?? '' %>" placeholder="Name">
  <input name="email" value="<%= values.email ?? '' %>" placeholder="Email">
  <textarea name="message"><%= values.message ?? '' %></textarea>
  <button>Send</button>
</form>
```

```bash
curl -i -X POST localhost:3000/contact -d 'name=Asha&email=bad&message=Hi'
# HTTP/1.1 422 Unprocessable Content
# ... <ul class="errors"><li>Valid email is required</li></ul> ...

curl -i -X POST localhost:3000/contact -d 'name=Asha&email=a@b.com&message=Hi'
# HTTP/1.1 303 See Other
# Location: /contact/thanks
```

### Flash messages with sessions

A flash message is stored in the session, shown once on the next page, then removed.

```bash
npm install express-session
```

```js
import session from 'express-session';

app.use(session({
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: { httpOnly: true, sameSite: 'lax', secure: process.env.NODE_ENV === 'production' },
}));

app.use((req, res, next) => {
  res.locals.flash = req.session.flash;
  delete req.session.flash;                // consume
  next();
});

app.post('/items', (req, res) => {
  // ... create item
  req.session.flash = { type: 'success', message: 'Item created' };
  res.redirect(303, '/items');
});
```

```html
<!-- views/partials/flash.ejs -->
<% if (locals.flash) { %>
  <div class="alert alert-<%= flash.type %>"><%= flash.message %></div>
<% } %>
```

The default in-memory session store is not for production; use Redis or a database store.

### Other methods that fit SSR apps

| Method method            | Use                                                |
| ------------------------ | -------------------------------------------------- |
| `res.redirect(url)`      | 302 by default; `res.redirect(301, url)` for permanent |
| `res.redirect('back')`   | Removed in Express 5; use `req.get('Referrer') ?? '/'` |
| `method-override`        | Let HTML forms send PUT/DELETE via `?_method=DELETE` |

```js
import methodOverride from 'method-override';
app.use(methodOverride('_method'));
```

```html
<form method="post" action="/items/5?_method=DELETE"><button>Delete</button></form>
```

---

## 15. Security in Templates

### 1. Always escape output

Use the escaping forms (`<%= %>`, `{{ }}`, `=`) by default. Raw output (`<%- %>`, `{{{ }}}`, `!=`) is only for HTML you generated and trust (for example sanitized Markdown output).

### 2. Never build templates from user input

Passing user-controlled strings as the **template** (not the data) leads to server-side template injection (SSTI) and remote code execution.

```js
// DANGEROUS
res.send(ejs.render(req.query.tpl, data));
```

### 3. Escaping context matters

HTML escaping does not protect every context. In JavaScript, URL, and attribute contexts you need different encoding.

```html
<!-- Safe: serialize data as JSON, then escape < to avoid </script> breakouts -->
<script>
  window.__DATA__ = <%- JSON.stringify(data).replace(/</g, '\\u003c') %>;
</script>

<!-- Unsafe: user data in inline event handler or javascript: URLs -->
<a href="<%= userUrl %>">link</a>     <!-- validate protocol: allow http/https only -->
```

### 4. Content Security Policy

Use `helmet` with a CSP that disallows inline scripts, or use nonces:

```js
import crypto from 'node:crypto';
import helmet from 'helmet';

app.use((req, res, next) => {
  res.locals.nonce = crypto.randomBytes(16).toString('base64');
  next();
});

app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'", (req, res) => `'nonce-${res.locals.nonce}'`],
    },
  },
}));
```

```html
<script nonce="<%= nonce %>">console.log('allowed');</script>
```

### 5. CSRF protection for forms

Cookie-session forms need CSRF defenses. Use `SameSite=Lax` cookies at minimum, and a token library such as `csrf-csrf` for state-changing routes, then include the token in forms:

```html
<form method="post">
  <input type="hidden" name="_csrf" value="<%= csrfToken %>">
</form>
```

### 6. Do not expose private files in `public/`

Everything in the static directory is downloadable. Keep `.env`, source maps with secrets, database dumps, and private uploads elsewhere.

### 7. Prevent directory traversal manually

Never concatenate raw user input into file paths:

```js
// DANGEROUS
res.sendFile(`/data/${req.params.file}`);

// Safer
res.sendFile(req.params.file, { root: '/data', dotfiles: 'deny' });
```

---

## 16. Choosing an Engine and Alternatives

Pick based on team familiarity:

- **EJS** if you want zero new syntax.
- **Pug** if you like terse, indentation-based markup and built-in inheritance.
- **Handlebars** if you want logic-less templates, or to share templates with the browser.
- **Nunjucks** (Jinja-like): powerful inheritance, filters, macros. Good for Python/Django developers.
- **Eta**, **Liquid**, **Mustache**: lightweight options.
- **JSX/React SSR** (`renderToString`) or frameworks like **Next.js**, **Remix**, **Astro**: component-based SSR with hydration.
- **htmx plus templates**: server returns HTML fragments; very little JavaScript.

Nunjucks quick setup:

```bash
npm install nunjucks
```

```js
import nunjucks from 'nunjucks';

nunjucks.configure(path.join(import.meta.dirname, 'views'), {
  autoescape: true,
  express: app,
  watch: process.env.NODE_ENV !== 'production',
});
app.set('view engine', 'njk');
```

```html
{# views/base.njk #}
<!doctype html>
<title>{% block title %}My Site{% endblock %}</title>
<body>{% block content %}{% endblock %}</body>
```

```html
{# views/home.njk #}
{% extends "base.njk" %}
{% block title %}Home{% endblock %}
{% block content %}
  <h1>Hello {{ user.name | upper }}</h1>
{% endblock %}
```

### A fragment pattern for htmx

```js
app.get('/users/search', async (req, res) => {
  const users = await db.users.search(String(req.query.q ?? ''));
  const partial = req.get('HX-Request') ? 'partials/user-rows' : 'users/list';
  res.render(partial, { users, layout: !req.get('HX-Request') && 'layouts/main' });
});
```

### Rendering React on the server (sketch)

```js
import { renderToString } from 'react-dom/server';
import App from './App.js';

app.get('/', (req, res) => {
  const html = renderToString(<App url={req.url} />);
  res.send(`<!doctype html><div id="root">${html}</div><script src="/client.js"></script>`);
});
```

(requires a JSX build step; for production prefer a framework that manages hydration and bundling.)

---

## 17. Common Mistakes

1. **Relative static path.** `express.static('public')` depends on the working directory. Use `path.join(import.meta.dirname, 'public')`.
2. **Putting `express.static` after catch-all routes.** The route answers first and files never reach the browser.
3. **Including `public` in the URL.** It is the root, not a prefix: `/css/style.css`, not `/public/css/style.css`.
4. **`<%` vs `<%-` in includes.** `<%= include(...) %>` escapes the included HTML; use `<%- include(...) %>`.
5. **Using unescaped output with user data.** Leads to XSS.
6. **Forgetting `view engine` and omitting extensions.** Either set it or write `res.render('index.ejs')`.
7. **Long cache on non-fingerprinted files.** Users keep old CSS/JS. Use hashes or short `max-age`.
8. **Caching personalized HTML publicly.** Mark `private`/`no-store`, and avoid CDN caching of logged-in pages.
9. **Mixed tabs and spaces in Pug.** Causes indentation errors.
10. **No `return` after `res.render` in guard clauses.** Results in "headers already sent".
11. **Serving user uploads from the same origin without `nosniff`/`attachment`.** Uploaded HTML or SVG can run scripts.
12. **Heavy logic in templates.** Compute in the route or a helper; keep templates declarative.
13. **Using the in-memory session store in production.** Memory leak and lost sessions.
14. **Relying on `res.redirect('back')`.** Removed in Express 5.
15. **Forgetting `app.set('trust proxy', ...)` behind nginx.** Breaks secure cookies and `req.protocol`.

---

## Quick Cheat Sheet

```js
// Static
app.use(express.static(path.join(import.meta.dirname, 'public')));
app.use('/static', express.static(publicDir, { maxAge: '1y', immutable: true }));
res.sendFile(path.join(dir, 'file.pdf'));          // absolute path
res.sendFile(name, { root: dir, dotfiles: 'deny' });
res.download(filePath, 'friendly-name.pdf');

// Views
app.set('views', path.join(import.meta.dirname, 'views'));
app.set('view engine', 'ejs');
res.render('users/list', { users });               // views/users/list.ejs
res.render('page', data, (err, html) => {});       // callback: you send it
app.locals.siteName = 'X';                         // all templates
res.locals.user = req.user;                        // this request
```

| EJS                       | Pug                    | Handlebars              |
| ------------------------- | ---------------------- | ----------------------- |
| `<%= x %>` escaped        | `= x` / `#{x}`         | `{{x}}`                 |
| `<%- x %>` raw            | `!= x` / `!{x}`        | `{{{x}}}`               |
| `<% if (a) { %>`          | `if a`                 | `{{#if a}}...{{/if}}`   |
| `forEach` in scriptlets   | `each i in list`       | `{{#each list}}`        |
| `<%- include('p') %>`     | `include p`            | `{{> p}}`               |
| layouts via lib           | `extends` / `block`    | `{{{body}}}` in layout  |

| Cache policy goal           | Header                                           |
| --------------------------- | ------------------------------------------------ |
| HTML, always fresh          | `no-cache` (revalidate with ETag)                |
| Hashed JS/CSS               | `public, max-age=31536000, immutable`            |
| Private page                | `private, no-store`                              |
| Static miss to your 404     | default `fallthrough: true`                      |

Remember: static directory = root of URL space; absolute paths; escape by default; Post/Redirect/Get for forms; reverse proxy and CDN in production.

---

## Practice Questions

**1. A file lives at `public/img/logo.png`. What URL serves it with `app.use(express.static('public'))`, and what URL if mounted as `app.use('/assets', express.static('public'))`?**

<details>
<summary>Answer</summary>

`/img/logo.png` in the first case. `/assets/img/logo.png` in the second. The folder name never appears in the URL; the mount path acts as a virtual prefix.
</details>

**2. Why should you use `path.join(import.meta.dirname, 'public')` rather than `'public'`?**

<details>
<summary>Answer</summary>

A relative path is resolved against the process's current working directory, which changes depending on where you launch node. An absolute path based on the file's own location is stable regardless of how the server is started. (`import.meta.dirname` is available in Node 20.11+ and 22; older ESM code used `fileURLToPath(import.meta.url)`.)
</details>

**3. What do the `fallthrough` and `extensions` options of `express.static` do?**

<details>
<summary>Answer</summary>

`fallthrough: true` (default) calls `next()` when a file is not found, letting later middleware handle the request; `false` makes static send the 404 error itself. `extensions: ['html']` makes `/about` serve `about.html` when the exact file does not exist, enabling clean URLs.
</details>

**4. Explain the difference between `Cache-Control: no-cache` and `no-store`.**

<details>
<summary>Answer</summary>

`no-cache` allows storing the response but forces revalidation with the server (ETag or Last-Modified) before each reuse; if unchanged the server returns a 304. `no-store` forbids storing the response at all, for sensitive data.
</details>

**5. How do you cache JavaScript bundles for a year without risking stale code?**

<details>
<summary>Answer</summary>

Fingerprint filenames with a content hash at build time (`app.3f9a1c.js`) and serve with `Cache-Control: public, max-age=31536000, immutable`. When code changes the filename changes, so browsers fetch the new URL. The HTML that references them is served with `no-cache` so it is always revalidated.
</details>

**6. What are the two settings required to use a view engine, and what does `res.render('users/list', data)` do?**

<details>
<summary>Answer</summary>

`app.set('views', dir)` for the template directory and `app.set('view engine', 'ejs')` for the default engine and extension. `res.render` resolves `views/users/list.ejs`, merges `app.locals`, `res.locals` and the passed data, runs the engine, then sends the resulting HTML with status 200 (or forwards errors to the error handler).
</details>

**7. What is the difference between `<%= %>` and `<%- %>` in EJS, and when is each correct?**

<details>
<summary>Answer</summary>

`<%= %>` HTML-escapes the value (safe for user data, prevents XSS). `<%- %>` outputs raw HTML and should be used only for trusted content, such as `include()` results or sanitized markup.
</details>

**8. What is the difference between `app.locals` and `res.locals`?**

<details>
<summary>Answer</summary>

`app.locals` persists for the application's lifetime and is available to every template (site name, helper functions). `res.locals` lives only for the current request and is ideal for per-request data set in middleware (current user, flash message, CSRF token, nonce). Data passed to `res.render` has the highest precedence.
</details>

**9. What is a partial versus a layout, and how does Pug implement layouts?**

<details>
<summary>Answer</summary>

A partial is a reusable fragment included inside templates (header, card). A layout is a wrapper shell with a placeholder where each page's content is inserted. Pug has built-in inheritance: the layout declares `block content`, and pages use `extends layout` and override `block content`.
</details>

**10. Why use Post/Redirect/Get, and which status code is best for the redirect?**

<details>
<summary>Answer</summary>

After a successful POST, redirecting to a GET page prevents the browser from resubmitting the form on refresh or back navigation, and avoids duplicate records. Use `303 See Other` (explicitly converts to GET); 302 is commonly used and works in practice, but 303 is the semantically precise choice.
</details>
