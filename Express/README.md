# Express.js Notes

### Concepts explained step by step, from the basics to advanced

---

A roadmap of the Express folder, grouped by learning stage. Each file is self-contained, ends with a cheat sheet and 10 practice questions, and uses modern code (Express 4/5, Node 22, ESM).

**Prerequisite:** finish the notes in [../Node](../Node) first (modules, npm, the event loop, async/await, streams, the `http` module). Express is a thin layer over Node, so these ideas appear constantly.

## Table of Contents

1. [How to Use These Notes](#1-how-to-use-these-notes)
2. [Stage 1: Foundations](#2-stage-1-foundations)
3. [Stage 2: Structuring an Application](#3-stage-2-structuring-an-application)
4. [Stage 3: Data and Validation](#4-stage-3-data-and-validation)
5. [Stage 4: Authentication and Security](#5-stage-4-authentication-and-security)
6. [Stage 5: Real-Time Features and Files](#6-stage-5-real-time-features-and-files)
7. [Stage 6: Quality and Operations](#7-stage-6-quality-and-operations)
8. [Stage 7: Production and Scale](#8-stage-7-production-and-scale)
9. [Stage 8: Typed Express](#9-stage-8-typed-express)
10. [Suggested Learning Paths](#10-suggested-learning-paths)
11. [Quick Reference](#11-quick-reference)

---

## 1. How to Use These Notes

- Follow the numbers 00 to 22 in order the first time through; each note builds on the previous ones.
- Run every example. Code uses curl with the expected output in comments, so you can compare.
- Examples target **Express 5** (the npm `latest`), with Express 4 differences called out where they matter.
- Do the 10 practice questions at the end of each note before moving on.

## 2. Stage 1: Foundations

Learn how a request enters the app, how it is matched, and how a response leaves.

| # | Note | What you learn |
| --- | --- | --- |
| 00 | [Introduction and Setup](./00-express-introduction-and-setup.md) | What Express is, install, hello world, `node --watch`/nodemon, project layout, Express 4 vs 5, ESM vs CJS |
| 01 | [Routing](./01-express-routing.md) | HTTP methods, paths, params, query strings, wildcards, `app.route`, route order, 404, Express 5 path syntax |
| 02 | [Request and Response](./02-express-request-and-response.md) | `req` properties, body, headers, cookies, `res.send/json/redirect/sendFile/download`, content negotiation, streaming |
| 03 | [Middleware](./03-express-middleware.md) | The middleware model, `next()`, ordering, app/router/error middleware, custom and async middleware, request lifecycle |
| 04 | [Built-in and Third-Party Middleware](./04-express-built-in-and-third-party-middleware.md) | `express.json/urlencoded/static`, cors, helmet, morgan, compression, cookie-parser, rate limiting |

## 3. Stage 2: Structuring an Application

Handle failures properly, render pages, and organize code as it grows.

| # | Note | What you learn |
| --- | --- | --- |
| 05 | [Error Handling](./05-express-error-handling.md) | Error middleware, async errors, custom error classes, 404 vs 500, process-level safety nets |
| 06 | [Templates and Static Files](./06-express-templates-and-static-files.md) | View engines, `res.render`, layouts, partials, serving assets |
| 07 | [Router and Project Structure](./07-express-router-and-project-structure.md) | `express.Router`, modular routes, controllers and services, scalable folder layouts |

## 4. Stage 3: Data and Validation

Design the API, check input, and persist data.

| # | Note | What you learn |
| --- | --- | --- |
| 08 | [REST API Design](./08-express-rest-api-design.md) | Resources, status codes, pagination, filtering, versioning, consistent error format |
| 09 | [Validation](./09-express-validation.md) | Validating and sanitizing input with schemas, validation middleware |
| 10 | [MongoDB and Mongoose](./10-express-mongodb-and-mongoose.md) | Document databases, schemas, models, CRUD, queries from Express |
| 11 | [SQL and Prisma](./11-express-sql-and-prisma.md) | Relational databases, SQL basics, Prisma ORM, migrations, transactions |

## 5. Stage 4: Authentication and Security

Identify users and protect the application.

| # | Note | What you learn |
| --- | --- | --- |
| 12 | [Sessions and Cookies Auth](./12-express-sessions-and-cookies-auth.md) | Cookie-based sessions, password hashing, session stores, login flows |
| 13 | [JWT and OAuth](./13-express-jwt-and-oauth.md) | Token authentication, refresh tokens, OAuth 2.0 and social login |
| 14 | [Authorization and Security](./14-express-authorization-and-security.md) | Roles and permissions, OWASP threats, CSRF, XSS, injection, hardening |

## 6. Stage 5: Real-Time Features and Files

Go beyond plain request/response.

| # | Note | What you learn |
| --- | --- | --- |
| 15 | [File Uploads](./15-express-file-uploads.md) | multipart forms, multer, validation, storage, cloud uploads |
| 16 | [WebSockets and SSE](./16-express-websockets-and-sse.md) | Real-time with Socket.IO/ws and Server-Sent Events |

## 7. Stage 6: Quality and Operations

Prove the app works and see what it is doing.

| # | Note | What you learn |
| --- | --- | --- |
| 17 | [Testing](./17-express-testing.md) | Unit and integration tests, supertest, Node test runner, mocking |
| 18 | [Logging and Monitoring](./18-express-logging-and-monitoring.md) | Structured logging, request IDs, metrics, health checks, tracing |

## 8. Stage 7: Production and Scale

Make it fast, resilient and live.

| # | Note | What you learn |
| --- | --- | --- |
| 19 | [Caching and Rate Limiting](./19-express-caching-and-rate-limiting.md) | HTTP caching, Redis, limiter algorithms, protecting endpoints |
| 20 | [Performance and Scaling](./20-express-performance-and-scaling.md) | Profiling, clustering, load balancing, event loop health |
| 21 | [Deployment](./21-express-deployment.md) | Docker, process managers, reverse proxies, CI/CD, cloud platforms |

## 9. Stage 8: Typed Express

| # | Note | What you learn |
| --- | --- | --- |
| 22 | [Express with TypeScript](./22-express-with-typescript.md) | Typing requests, responses, middleware, config, and the build setup |

## 10. Suggested Learning Paths

**Fast start (a working API in a weekend):** 00, 01, 02, 03, 04, 05, 08, 09, 10 or 11.

**Full-stack with pages:** 00 to 07, then 12, 06 revisited with sessions, then 21.

**Production-ready backend:** 00 to 05, 07 to 14, 17 to 21, and optionally 22.

**Real-time apps:** 00 to 05, 12 or 13, then 16.

## 11. Quick Reference

| I want to... | Read |
| --- | --- |
| Install and run the first server | [00](./00-express-introduction-and-setup.md) |
| Migrate from Express 4 to 5 | [00 section 11](./00-express-introduction-and-setup.md#11-express-4-vs-express-5) and [01](./01-express-routing.md) |
| Define routes and parameters | [01](./01-express-routing.md) |
| Read the body, set cookies, send files | [02](./02-express-request-and-response.md) |
| Understand `next()` and ordering | [03](./03-express-middleware.md) |
| Set up CORS, helmet, logging, limits | [04](./04-express-built-in-and-third-party-middleware.md) |
| Return clean errors | [05](./05-express-error-handling.md) |
| Organize a growing codebase | [07](./07-express-router-and-project-structure.md) |
| Validate input | [09](./09-express-validation.md) |
| Add login | [12](./12-express-sessions-and-cookies-auth.md) or [13](./13-express-jwt-and-oauth.md) |
| Ship to production | [21](./21-express-deployment.md) |
