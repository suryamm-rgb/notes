# Express WebSockets and Server-Sent Events

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Real-Time? The Limits of Request/Response](#1-why-real-time-the-limits-of-requestresponse)
2. [WebSocket Basics](#2-websocket-basics)
3. [Using the ws Library with Express](#3-using-the-ws-library-with-express)
4. [Heartbeats, Reconnection and Backpressure](#4-heartbeats-reconnection-and-backpressure)
5. [Socket.IO Fundamentals](#5-socketio-fundamentals)
6. [Rooms](#6-rooms)
7. [Namespaces](#7-namespaces)
8. [Authentication on Sockets](#8-authentication-on-sockets)
9. [Scaling with the Redis Adapter](#9-scaling-with-the-redis-adapter)
10. [Server-Sent Events (SSE)](#10-server-sent-events-sse)
11. [Long Polling](#11-long-polling)
12. [Comparison: WebSocket vs SSE vs Long Polling](#12-comparison-websocket-vs-sse-vs-long-polling)
13. [Production Concerns](#13-production-concerns)
14. [Worked Example: Chat with Presence and Notifications](#14-worked-example-chat-with-presence-and-notifications)
15. [Quick Cheat Sheet](#quick-cheat-sheet)
16. [Practice Questions](#practice-questions)

---

## 1. Why Real-Time? The Limits of Request/Response

HTTP is request/response: the client asks, the server answers. The server cannot speak first. For chat, live dashboards, notifications, collaborative editing, multiplayer games or progress bars, you need the **server to push** data.

Techniques, in order of historical appearance:

1. **Short polling**: client calls `GET /messages` every few seconds. Simple, wasteful, delayed.
2. **Long polling**: client calls, server holds the request open until data exists or a timeout, then client immediately re-calls.
3. **Server-Sent Events (SSE)**: one long-lived HTTP response, server streams events one way.
4. **WebSocket**: an upgraded TCP connection with full-duplex, low-overhead messaging.

Express itself only handles HTTP routing. WebSocket and Socket.IO attach to the same underlying Node `http.Server`, sharing a port with Express.

```js
import { createServer } from 'node:http';
import express from 'express';

const app = express();
const server = createServer(app); // use THIS to listen, so ws/socket.io can attach
server.listen(3000);
```

Remember: `app.listen()` just creates and returns an http server for you. You need a handle to the server for upgrades, so create it explicitly.

---

## 2. WebSocket Basics

### 2.1 The handshake

A WebSocket starts as a normal HTTP request asking to upgrade:

```http
GET /chat HTTP/1.1
Host: localhost:3000
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
Origin: https://example.com
```

The server replies:

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

After that the TCP connection speaks the WebSocket framing protocol: small frames carrying text, binary, ping, pong and close messages. Either side can send at any moment.

URL schemes: `ws://` (plain) and `wss://` (TLS). Always use `wss://` in production.

### 2.2 Browser API

```js
const ws = new WebSocket('ws://localhost:3000/chat');

ws.addEventListener('open', () => {
  console.log('connected');
  ws.send(JSON.stringify({ type: 'hello', name: 'Asha' }));
});

ws.addEventListener('message', (event) => {
  console.log('received', event.data);
});

ws.addEventListener('close', (event) => {
  console.log('closed', event.code, event.reason);
});

ws.addEventListener('error', (err) => console.error('ws error', err));
```

`ws.readyState`: 0 CONNECTING, 1 OPEN, 2 CLOSING, 3 CLOSED. Only call `send` when it is 1.

Notable limits of the **browser** WebSocket API: you cannot set custom headers (no `Authorization` header), and it has **no automatic reconnection** and no built-in message acknowledgements. Those are things libraries like Socket.IO add.

### 2.3 Close codes

| Code | Meaning |
|---|---|
| 1000 | Normal closure |
| 1001 | Going away (page closed, server shutting down) |
| 1008 | Policy violation (use for auth failures) |
| 1009 | Message too big |
| 1011 | Server error |
| 4000-4999 | Application-defined |

---

## 3. Using the ws Library with Express

`ws` is the standard, minimal WebSocket implementation for Node.

```bash
npm install express ws
```

### 3.1 Echo server sharing the Express port

```js
// server.js
import { createServer } from 'node:http';
import express from 'express';
import { WebSocketServer } from 'ws';

const app = express();
app.get('/', (req, res) => res.send('HTTP works'));

const server = createServer(app);
const wss = new WebSocketServer({ server, path: '/ws' });

wss.on('connection', (socket, req) => {
  console.log('client connected from', req.socket.remoteAddress);

  socket.on('message', (data, isBinary) => {
    const text = isBinary ? data : data.toString();
    console.log('got:', text);
    socket.send(`echo: ${text}`);
  });

  socket.on('close', (code, reason) => {
    console.log('client left', code, reason.toString());
  });

  socket.on('error', console.error);
});

server.listen(3000, () => console.log('http+ws on :3000'));
// http+ws on :3000
// client connected from ::1
// got: hi
```

In `ws` v8, `message` handlers receive a `Buffer` (or array of buffers). Call `.toString()` to get text.

### 3.2 Broadcasting

```js
import { WebSocket } from 'ws';

function broadcast(wss, payload, except) {
  const data = JSON.stringify(payload);
  for (const client of wss.clients) {
    if (client !== except && client.readyState === WebSocket.OPEN) {
      client.send(data);
    }
  }
}

wss.on('connection', (socket) => {
  socket.on('message', (raw) => {
    let msg;
    try {
      msg = JSON.parse(raw.toString());
    } catch {
      return socket.send(JSON.stringify({ type: 'error', message: 'Invalid JSON' }));
    }
    if (msg.type === 'chat') {
      broadcast(wss, { type: 'chat', text: String(msg.text).slice(0, 500) }, socket);
    }
  });
});
```

Always parse defensively and validate messages (zod works well). A WebSocket message is untrusted input just like an HTTP body.

### 3.3 Multiple endpoints on one server (manual upgrade)

`ws` can run in `noServer` mode so you decide what to do with each upgrade request. This is how you authenticate **before** accepting a connection and how you serve multiple paths.

```js
import { parse } from 'node:url';

const chatWss = new WebSocketServer({ noServer: true });
const feedWss = new WebSocketServer({ noServer: true });

server.on('upgrade', (req, socket, head) => {
  const { pathname } = parse(req.url);

  if (pathname === '/chat') {
    chatWss.handleUpgrade(req, socket, head, (ws) => chatWss.emit('connection', ws, req));
  } else if (pathname === '/feed') {
    feedWss.handleUpgrade(req, socket, head, (ws) => feedWss.emit('connection', ws, req));
  } else {
    socket.write('HTTP/1.1 404 Not Found\r\n\r\n');
    socket.destroy();
  }
});
```

### 3.4 Sharing Express middleware (sessions) with ws

The upgrade request bypasses Express by default. You can run middleware on it manually:

```js
import session from 'express-session';

const sessionParser = session({ secret: process.env.SESSION_SECRET, resave: false, saveUninitialized: false });
app.use(sessionParser);

server.on('upgrade', (req, socket, head) => {
  sessionParser(req, {}, () => {
    if (!req.session?.userId) {
      socket.write('HTTP/1.1 401 Unauthorized\r\n\r\n');
      socket.destroy();
      return;
    }
    wss.handleUpgrade(req, socket, head, (ws) => wss.emit('connection', ws, req));
  });
});
```

### 3.5 Message envelope pattern

Use a small protocol so clients and server can evolve:

```json
{ "type": "chat.send", "id": "c-17", "payload": { "room": "general", "text": "hello" } }
{ "type": "chat.message", "payload": { "room": "general", "user": "asha", "text": "hello", "ts": 1765432100000 } }
{ "type": "error", "id": "c-17", "payload": { "code": "RATE_LIMITED" } }
```

A dispatch table keeps handlers tidy:

```js
const handlers = {
  'chat.send': (socket, payload) => { /* ... */ },
  'room.join': (socket, payload) => { /* ... */ },
};

socket.on('message', (raw) => {
  const msg = safeParse(raw);
  const handler = msg && handlers[msg.type];
  if (!handler) return socket.send(JSON.stringify({ type: 'error', payload: { code: 'UNKNOWN_TYPE' } }));
  handler(socket, msg.payload, msg.id);
});
```

### 3.6 Message size limit

```js
const wss = new WebSocketServer({ server, path: '/ws', maxPayload: 64 * 1024 }); // 64 KB; default 100 MiB
```

A client exceeding it is closed with code 1009. Set this. The default is huge.

---

## 4. Heartbeats, Reconnection and Backpressure

### 4.1 Dead connections

TCP does not tell you when a client vanishes (Wi-Fi drops, laptop sleeps, NAT timeout). The socket looks open for minutes. Use the protocol's **ping/pong** frames:

```js
function heartbeat() {
  this.isAlive = true;
}

wss.on('connection', (socket) => {
  socket.isAlive = true;
  socket.on('pong', heartbeat);
});

const interval = setInterval(() => {
  for (const socket of wss.clients) {
    if (!socket.isAlive) {
      socket.terminate(); // hard close, no handshake
      continue;
    }
    socket.isAlive = false;
    socket.ping();
  }
}, 30_000);

wss.on('close', () => clearInterval(interval));
```

Browsers answer pings automatically. Heartbeats also stop load balancers (often 60s idle timeouts) from killing quiet connections.

### 4.2 Client reconnection with exponential backoff

```js
function connect(url, onMessage) {
  let attempt = 0;
  let ws;
  let closedByUser = false;

  const open = () => {
    ws = new WebSocket(url);

    ws.onopen = () => { attempt = 0; };
    ws.onmessage = (e) => onMessage(JSON.parse(e.data));
    ws.onclose = () => {
      if (closedByUser) return;
      const delay = Math.min(30_000, 500 * 2 ** attempt++) + Math.random() * 500; // jitter
      setTimeout(open, delay);
    };
  };

  open();
  return {
    send: (obj) => ws.readyState === WebSocket.OPEN && ws.send(JSON.stringify(obj)),
    close: () => { closedByUser = true; ws.close(1000); },
  };
}
```

Jitter prevents a thundering herd when a server restarts and thousands of clients reconnect at the same instant. After reconnecting, the client must **resync** state (for example request messages since the last seen id), since events during the gap are lost.

### 4.3 Backpressure

`socket.send()` buffers in memory if the client is slow. Check `socket.bufferedAmount` before sending high-volume streams:

```js
function safeSend(socket, data) {
  if (socket.readyState !== WebSocket.OPEN) return false;
  if (socket.bufferedAmount > 1_000_000) { // 1MB queued
    socket.terminate();                    // or skip this update (drop old data)
    return false;
  }
  socket.send(data);
  return true;
}
```

For live telemetry it is often right to **drop** intermediate updates for slow clients and send only the latest state.

### 4.4 Graceful shutdown

```js
process.on('SIGTERM', () => {
  for (const socket of wss.clients) socket.close(1001, 'Server restarting');
  wss.close(() => server.close(() => process.exit(0)));
  setTimeout(() => process.exit(1), 10_000).unref();
});
```

Clients seeing 1001 should reconnect (with jitter).

---

## 5. Socket.IO Fundamentals

Socket.IO is **not** a WebSocket implementation. It is a protocol on top of WebSocket (and HTTP long polling fallback) that adds:

- Automatic reconnection with backoff
- Rooms and namespaces
- Event names with payloads (not raw strings)
- Acknowledgements (callbacks)
- Broadcasting helpers
- Connection state recovery (v4.6+)
- Multi-node support through adapters

A Socket.IO client cannot talk to a plain WebSocket server and vice versa.

```bash
npm install express socket.io
npm install socket.io-client   # for Node clients / tests
```

### 5.1 Minimal server

```js
import { createServer } from 'node:http';
import express from 'express';
import { Server } from 'socket.io';

const app = express();
const httpServer = createServer(app);

const io = new Server(httpServer, {
  cors: { origin: ['https://app.example.com'], credentials: true },
  maxHttpBufferSize: 1e6, // 1 MB max message
  pingInterval: 25_000,
  pingTimeout: 20_000,
});

io.on('connection', (socket) => {
  console.log('connected', socket.id);

  socket.on('chat:message', (text, ack) => {
    if (typeof text !== 'string' || text.length > 500) {
      return ack?.({ ok: false, error: 'Invalid message' });
    }
    io.emit('chat:message', { from: socket.id, text, ts: Date.now() });
    ack?.({ ok: true });
  });

  socket.on('disconnect', (reason) => {
    console.log('disconnected', socket.id, reason);
  });
});

httpServer.listen(3000);
// connected V2k9xQ0aBn2eAAAB
```

### 5.2 Client

```html
<script src="/socket.io/socket.io.js"></script>
<script>
  const socket = io(); // same origin
  socket.on('connect', () => console.log('connected', socket.id));
  socket.on('chat:message', (m) => console.log(m));

  socket.emit('chat:message', 'hello', (response) => {
    console.log(response); // { ok: true }
  });
</script>
```

For bundlers: `import { io } from 'socket.io-client'; const socket = io('https://api.example.com', { auth: { token } });`

### 5.3 The emit cheat sheet

```js
socket.emit('x', data);                       // only to this socket
io.emit('x', data);                           // to everyone
socket.broadcast.emit('x', data);             // everyone except this socket
io.to('room1').emit('x', data);               // everyone in room1
socket.to('room1').emit('x', data);           // room1 except sender
io.to('room1').to('room2').emit('x', data);   // union of rooms
io.except('room3').emit('x', data);           // exclude a room
io.to(socketId).emit('x', data);              // a specific socket (each socket auto-joins a room with its own id)
```

### 5.4 Acknowledgements and timeouts

```js
// Client
const response = await socket.timeout(5000).emitWithAck('order:create', { sku: 'A1' });
// throws if no ack within 5 seconds

// Server
socket.on('order:create', async (payload, ack) => {
  try {
    const order = await createOrder(socket.data.user.id, payload);
    ack({ ok: true, id: order.id });
  } catch (e) {
    ack({ ok: false, error: e.message });
  }
});
```

### 5.5 Transports

By default the client starts with HTTP long polling and upgrades to WebSocket. That helps in restrictive networks but needs **sticky sessions** when scaled horizontally (section 9). If you only target modern clients you can skip polling:

```js
const socket = io({ transports: ['websocket'] }); // no polling, no sticky sessions needed
```

### 5.6 Connection state recovery

```js
const io = new Server(httpServer, {
  connectionStateRecovery: {
    maxDisconnectionDuration: 2 * 60 * 1000,
    skipMiddlewares: true,
  },
});

io.on('connection', (socket) => {
  if (socket.recovered) {
    console.log('state restored: rooms and missed packets replayed');
  } else {
    // fresh connection: load initial state from the DB
  }
});
```

After a short drop the server replays missed events and restores rooms. This works with the in-memory adapter and with the Redis Streams adapter (not the classic Pub/Sub adapter).

### 5.7 Using Express features alongside

Socket.IO gets its own path (`/socket.io/`). Express routes run as normal. You can emit from an HTTP route:

```js
app.set('io', io);

app.post('/orders/:id/ship', requireAuth, async (req, res) => {
  const order = await ship(req.params.id);
  req.app.get('io').to(`user:${order.userId}`).emit('order:shipped', { id: order.id });
  res.json(order);
});
```

This is the typical pattern: REST for commands and queries, sockets for pushing notifications.

---

## 6. Rooms

A **room** is a server-side named set of sockets. Clients do not know about rooms. A socket can be in many rooms. Leaving is automatic on disconnect.

```js
io.on('connection', (socket) => {
  socket.on('room:join', async (roomId, ack) => {
    if (!(await canAccess(socket.data.user, roomId))) {
      return ack?.({ ok: false, error: 'forbidden' });
    }
    await socket.join(`room:${roomId}`);
    socket.to(`room:${roomId}`).emit('room:user-joined', { user: socket.data.user.name });
    ack?.({ ok: true });
  });

  socket.on('room:leave', async (roomId) => {
    await socket.leave(`room:${roomId}`);
    socket.to(`room:${roomId}`).emit('room:user-left', { user: socket.data.user.name });
  });

  socket.on('room:message', ({ roomId, text }) => {
    if (!socket.rooms.has(`room:${roomId}`)) return; // must have joined
    io.to(`room:${roomId}`).emit('room:message', {
      roomId,
      user: socket.data.user.name,
      text: String(text).slice(0, 500),
      ts: Date.now(),
    });
  });
});
```

Useful APIs:

```js
socket.rooms;                                  // Set { 'V2k9...', 'room:general' }
const sockets = await io.in('room:general').fetchSockets();   // works across nodes with an adapter
sockets.map((s) => s.data.user.name);          // ['asha', 'ben']
io.in('room:general').socketsLeave('room:general');           // kick everyone
io.in(`user:${userId}`).disconnectSockets();                   // force logout all devices
```

### 6.1 Per-user rooms

A user may open multiple tabs or devices. Join each socket to `user:<id>` at connection time so you can notify the user everywhere:

```js
io.on('connection', (socket) => {
  socket.join(`user:${socket.data.user.id}`);
});

function notifyUser(userId, event, payload) {
  io.to(`user:${userId}`).emit(event, payload);
}
```

### 6.2 Plain ws "rooms"

`ws` has no rooms. Implement with a `Map<string, Set<WebSocket>>` and clean up on close:

```js
const rooms = new Map();

function join(room, socket) {
  if (!rooms.has(room)) rooms.set(room, new Set());
  rooms.get(room).add(socket);
  socket.rooms ??= new Set();
  socket.rooms.add(room);
}

function leaveAll(socket) {
  for (const room of socket.rooms ?? []) {
    const members = rooms.get(room);
    members?.delete(socket);
    if (members?.size === 0) rooms.delete(room); // avoid memory leaks
  }
}

socket.on('close', () => leaveAll(socket));
```

This only works in a single process. Multi-node requires pub/sub (section 9).

---

## 7. Namespaces

A **namespace** is a separate communication channel over the same connection, with its own events, middleware and rooms. The default is `/`.

```js
const chat = io.of('/chat');
const admin = io.of('/admin');

chat.on('connection', (socket) => {
  socket.on('message', (m) => chat.emit('message', m));
});

admin.use((socket, next) => {
  if (socket.handshake.auth.role !== 'admin') return next(new Error('forbidden'));
  next();
});

admin.on('connection', (socket) => {
  socket.emit('stats', { users: io.engine.clientsCount });
});
```

Client:

```js
const chat = io('/chat');
const admin = io('/admin', { auth: { token } });
// One underlying transport is multiplexed for both
```

Dynamic namespaces with a regex:

```js
const tenants = io.of(/^\/tenant-\w+$/);

tenants.on('connection', (socket) => {
  console.log('tenant namespace:', socket.nsp.name); // /tenant-acme
});
```

Rooms vs namespaces:

| | Namespace | Room |
|---|---|---|
| Defined by | Both client and server (`io('/chat')`) | Server only |
| Purpose | Separate concerns (features, tenants, privilege levels) | Group sockets for targeted broadcast |
| Middleware | Own `use()` chain | Shares namespace's |
| Typical count | Few, fixed | Many, dynamic |

Do not create one namespace per chat room. Use rooms for that.

---

## 8. Authentication on Sockets

The browser WebSocket API cannot set an `Authorization` header, so you have these options.

### 8.1 Socket.IO: `auth` payload plus middleware (recommended)

```js
// client
const socket = io('https://api.example.com', {
  auth: (cb) => cb({ token: getAccessToken() }), // function: fresh token on every reconnect
});

socket.on('connect_error', (err) => {
  if (err.message === 'jwt expired') {
    refreshToken().then(() => socket.connect());
  }
});
```

```js
// server
import jwt from 'jsonwebtoken';

io.use((socket, next) => {
  const token = socket.handshake.auth?.token;
  if (!token) return next(new Error('unauthorized'));

  try {
    const payload = jwt.verify(token, process.env.JWT_SECRET, { algorithms: ['HS256'] });
    socket.data.user = { id: payload.sub, name: payload.name, role: payload.role };
    next();
  } catch (err) {
    next(new Error(err.message)); // 'jwt expired', 'invalid signature', ...
  }
});

io.on('connection', (socket) => {
  console.log('user', socket.data.user.id, 'connected');
  socket.join(`user:${socket.data.user.id}`);
});
```

`socket.data` is the place to keep per-socket state. It also travels with `fetchSockets()` across nodes.

### 8.2 Cookies and sessions

If the app already uses cookie sessions, reuse them. Socket.IO exposes the handshake request:

```js
import session from 'express-session';

const sessionMiddleware = session({ /* ... */ });
app.use(sessionMiddleware);

const wrap = (mw) => (socket, next) => mw(socket.request, {}, next);
io.engine.use(sessionMiddleware); // v4.6+: runs on every HTTP request incl. polling and upgrade

io.use((socket, next) => {
  const sess = socket.request.session;
  if (sess?.userId) {
    socket.data.userId = sess.userId;
    return next();
  }
  next(new Error('unauthorized'));
});
```

When using cookies cross-site you must set `cors.credentials: true`, `SameSite=None; Secure`, and **validate the Origin** (WebSockets are not protected by CORS; see CSWSH below).

### 8.3 Plain ws: authenticate during upgrade

Pass a token via a short-lived ticket instead of long-lived JWT in the URL (URLs are logged).

```js
// 1) The authenticated HTTP endpoint issues a one-time ticket
app.post('/ws-ticket', requireAuth, async (req, res) => {
  const ticket = crypto.randomUUID();
  await redis.set(`wsticket:${ticket}`, req.user.id, 'EX', 30); // valid 30 seconds
  res.json({ ticket });
});

// 2) The client connects: new WebSocket(`wss://api.example.com/ws?ticket=${ticket}`)

// 3) The server verifies on upgrade and consumes the ticket
server.on('upgrade', async (req, socket, head) => {
  const url = new URL(req.url, 'http://localhost');
  const ticket = url.searchParams.get('ticket');
  const userId = ticket && (await redis.getdel(`wsticket:${ticket}`));

  if (!userId) {
    socket.write('HTTP/1.1 401 Unauthorized\r\n\r\n');
    return socket.destroy();
  }
  wss.handleUpgrade(req, socket, head, (ws) => {
    ws.userId = userId;
    wss.emit('connection', ws, req);
  });
});
```

Alternative: send an `{type:'auth', token}` message first and close the connection with code 1008 if it does not arrive within a few seconds. Do not process any other message before authentication.

### 8.4 Origin checking (CSWSH)

Browsers do not apply CORS to WebSockets. A malicious site can open a socket to your server using the victim's cookies (**Cross-Site WebSocket Hijacking**). Verify the `Origin` header:

```js
const ALLOWED_ORIGINS = new Set(['https://app.example.com']);

server.on('upgrade', (req, socket, head) => {
  if (!ALLOWED_ORIGINS.has(req.headers.origin)) {
    socket.write('HTTP/1.1 403 Forbidden\r\n\r\n');
    return socket.destroy();
  }
  // continue...
});

// Socket.IO equivalent: cors.origin (also enforced for the WebSocket upgrade with allowRequest)
const io = new Server(httpServer, {
  allowRequest: (req, cb) => cb(null, ALLOWED_ORIGINS.has(req.headers.origin)),
});
```

### 8.5 Authorisation per event

Authentication happens once; authorise each action:

```js
socket.on('project:delete', async (projectId, ack) => {
  const allowed = await can(socket.data.user, 'delete', projectId);
  if (!allowed) return ack({ ok: false, error: 'forbidden' });
  // ...
});
```

Long-lived sockets outlive tokens. Either close sockets at token expiry (`setTimeout` from `exp`) or require periodic re-auth messages. Revoke by `io.in('user:42').disconnectSockets()` on logout or ban.

### 8.6 Rate limiting messages

```js
import { RateLimiterMemory } from 'rate-limiter-flexible';

const limiter = new RateLimiterMemory({ points: 10, duration: 5 }); // 10 events per 5 s

io.on('connection', (socket) => {
  socket.use(async ([event], next) => {
    try {
      await limiter.consume(socket.data.user.id);
      next();
    } catch {
      next(new Error('rate limited'));
    }
  });
});
```

More on rate limiting in note 19.

---

## 9. Scaling with the Redis Adapter

One Node process holds its own in-memory map of sockets and rooms. With two or more servers (or the cluster module), `io.emit()` on server A does not reach clients on server B. Two things are needed:

1. **A shared adapter** to relay broadcasts between nodes (Redis).
2. **Sticky sessions** if clients use HTTP long polling (the handshake and subsequent polling requests must hit the same node), or force `transports: ['websocket']`.

### 9.1 Redis adapter (Pub/Sub)

```bash
npm install @socket.io/redis-adapter redis
```

```js
import { createClient } from 'redis';
import { createAdapter } from '@socket.io/redis-adapter';

const pubClient = createClient({ url: process.env.REDIS_URL });
const subClient = pubClient.duplicate();

await Promise.all([pubClient.connect(), subClient.connect()]);

io.adapter(createAdapter(pubClient, subClient));
```

Now:

```js
io.to('room:general').emit('message', {...});     // reaches every node
const all = await io.in('room:general').fetchSockets();    // gathers from every node
io.in('user:42').disconnectSockets();                       // works cluster-wide
```

How it works: each node publishes broadcast operations to Redis channels; every node subscribes and delivers to its local sockets in the right rooms.

Alternatives:

- **Sharded Pub/Sub adapter** (`createShardedAdapter`) for Redis Cluster 7+, spreading channels over shards.
- **Redis Streams adapter** (`@socket.io/redis-streams-adapter`) enables connection state recovery across nodes.
- **`@socket.io/cluster-adapter`** for Node's `cluster` module on one machine.
- Others: Postgres, MongoDB, AMQP adapters.

### 9.2 Sticky sessions (nginx)

```nginx
upstream socketio {
    ip_hash;                       # simple stickiness by client IP
    server 10.0.0.1:3000;
    server 10.0.0.2:3000;
}

server {
    listen 443 ssl;
    location /socket.io/ {
        proxy_pass http://socketio;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_read_timeout 120s;   # must exceed pingInterval + pingTimeout
    }
}
```

Cookie-based stickiness (`sticky cookie` on commercial nginx, HAProxy `cookie`, AWS ALB stickiness) is more reliable than `ip_hash` behind NAT.

### 9.3 Plain ws with Redis Pub/Sub

`ws` has no adapter. Build the relay yourself:

```js
import { createClient } from 'redis';

const pub = createClient({ url: process.env.REDIS_URL });
const sub = pub.duplicate();
await Promise.all([pub.connect(), sub.connect()]);

const NODE_ID = crypto.randomUUID();

// Local delivery
function deliverLocal(room, message) {
  for (const socket of rooms.get(room) ?? []) {
    if (socket.readyState === WebSocket.OPEN) socket.send(message);
  }
}

// Publish to every node (including this one)
export function publish(room, payload) {
  return pub.publish('ws:events', JSON.stringify({ origin: NODE_ID, room, payload }));
}

await sub.subscribe('ws:events', (raw) => {
  const { room, payload } = JSON.parse(raw);
  deliverLocal(room, JSON.stringify(payload));
});
```

### 9.4 Capacity planning

- Each connection costs memory (roughly tens of KB) and a file descriptor. Raise `ulimit -n` and tune `net.core.somaxconn`.
- 10k to 100k connections per node is realistic for idle sockets when the event loop is not blocked. CPU-heavy handlers block everyone, so offload.
- Plan for the **reconnect storm** after a deploy: rolling restarts, jittered backoff, connection rate limits at the proxy.
- Put presence data (who is online) in Redis with TTLs rather than in process memory.

---

## 10. Server-Sent Events (SSE)

SSE streams events from server to client over a normal HTTP response with `Content-Type: text/event-stream`. It is **one-way** (server to client), uses plain HTTP (works through most proxies, HTTP/2 multiplexing), and the browser's `EventSource` gives automatic reconnection and `Last-Event-ID` resume for free.

### 10.1 The wire format

```
: this is a comment (used as keep-alive)

id: 41
event: price
data: {"symbol":"ACME","price":101.2}

id: 42
data: first line
data: second line

retry: 5000
```

- Fields: `data`, `event` (name, default `message`), `id`, `retry` (ms for reconnect).
- A blank line ends an event.
- Multiple `data:` lines are joined with `\n`.
- UTF-8 text only. Send binary as base64.

### 10.2 Minimal Express SSE endpoint

```js
import express from 'express';

const app = express();
const clients = new Set();

app.get('/events', (req, res) => {
  res.writeHead(200, {
    'Content-Type': 'text/event-stream',
    'Cache-Control': 'no-cache, no-transform',
    'Connection': 'keep-alive',
    'X-Accel-Buffering': 'no', // tell nginx not to buffer
  });
  res.flushHeaders();

  res.write('retry: 3000\n\n'); // client reconnect delay
  clients.add(res);

  req.on('close', () => {
    clients.delete(res);
  });
});

function sendEvent(res, { id, event, data }) {
  if (id !== undefined) res.write(`id: ${id}\n`);
  if (event) res.write(`event: ${event}\n`);
  res.write(`data: ${JSON.stringify(data)}\n\n`);
}

function broadcast(event, data) {
  for (const res of clients) sendEvent(res, { event, data });
}

setInterval(() => broadcast('tick', { time: new Date().toISOString() }), 2000);

app.listen(3000);
```

Test:

```bash
$ curl -N http://localhost:3000/events
retry: 3000

event: tick
data: {"time":"2026-12-11T10:00:02.000Z"}

event: tick
data: {"time":"2026-12-11T10:00:04.000Z"}
```

Browser:

```js
const es = new EventSource('/events', { withCredentials: true });

es.addEventListener('tick', (e) => {
  console.log(JSON.parse(e.data));          // { time: '...' }
  console.log(e.lastEventId);               // '' unless server sent ids
});

es.onerror = () => console.log('connection lost; browser retries automatically');

// es.close() to stop for good
```

### 10.3 Keep-alives

Proxies close idle connections (often 60s). Send a comment line periodically:

```js
const heartbeat = setInterval(() => {
  for (const res of clients) res.write(': ping\n\n');
}, 25_000);
```

Clear the interval on shutdown.

### 10.4 Resuming with `Last-Event-ID`

When `EventSource` reconnects, it sends the last seen id in the `Last-Event-ID` header. Use it to replay missed events:

```js
let nextId = 1;
const history = []; // ring buffer; in production use Redis Streams

function publish(event, data) {
  const entry = { id: nextId++, event, data };
  history.push(entry);
  if (history.length > 1000) history.shift();
  for (const res of clients) sendEvent(res, entry);
}

app.get('/events', (req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/event-stream', 'Cache-Control': 'no-cache', Connection: 'keep-alive' });

  const lastId = Number(req.get('Last-Event-ID'));
  if (Number.isFinite(lastId)) {
    for (const entry of history) if (entry.id > lastId) sendEvent(res, entry);
  }

  clients.add(res);
  req.on('close', () => clients.delete(res));
});
```

### 10.5 Per-user streams and auth

`EventSource` cannot set custom headers either. Options: cookies (`withCredentials: true`), a short-lived ticket in the query string, or use `fetch()` with a streaming body reader (libraries such as `@microsoft/fetch-event-source`) which supports headers and POST.

```js
app.get('/me/events', requireAuth, (req, res) => {
  const userId = req.user.id;
  // ...headers...
  addClient(userId, res);
  req.on('close', () => removeClient(userId, res));
});

function pushToUser(userId, event, data) {
  for (const res of clientsByUser.get(userId) ?? []) sendEvent(res, { event, data });
}
```

### 10.6 Compression and buffering gotchas

- The `compression` middleware buffers output and breaks SSE unless you flush. Either skip compression for the route or call `res.flush()` after each write:

```js
app.use(compression({
  filter: (req, res) => (req.headers.accept === 'text/event-stream' ? false : compression.filter(req, res)),
}));
```

- nginx: `proxy_buffering off;` or the `X-Accel-Buffering: no` header; set `proxy_read_timeout` high.
- HTTP/1.1 browsers allow only about 6 connections per domain, so many SSE tabs can starve other requests. Use HTTP/2, where streams multiplex over one connection.

### 10.7 Streaming a long-running job's progress

A very common SSE use: progress for a job, then completion.

```js
app.get('/jobs/:id/stream', requireAuth, async (req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/event-stream', 'Cache-Control': 'no-cache', Connection: 'keep-alive' });

  const channel = `job:${req.params.id}`;
  const sub = redis.duplicate();
  await sub.connect();

  await sub.subscribe(channel, (message) => {
    const evt = JSON.parse(message); // { type: 'progress'|'done', ... }
    res.write(`event: ${evt.type}\ndata: ${message}\n\n`);
    if (evt.type === 'done') res.end();
  });

  req.on('close', async () => {
    await sub.unsubscribe(channel);
    await sub.quit();
  });
});
```

### 10.8 SSE as the transport for AI/LLM token streaming

```js
app.post('/chat', express.json(), async (req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/event-stream', 'Cache-Control': 'no-cache', Connection: 'keep-alive' });

  const controller = new AbortController();
  req.on('close', () => controller.abort()); // stop upstream work if the client leaves

  for await (const token of streamModel(req.body.prompt, controller.signal)) {
    res.write(`data: ${JSON.stringify({ token })}\n\n`);
  }
  res.write('data: [DONE]\n\n');
  res.end();
});
```

---

## 11. Long Polling

Long polling works everywhere (even ancient proxies) and needs no special protocol, just HTTP.

### 11.1 Pattern

1. Client sends `GET /poll?since=<cursor>`.
2. Server checks for new data. If there is some, respond immediately. If not, **hold** the request until data arrives or ~25-30 seconds pass (respond `204`).
3. Client processes data and immediately issues the next request.

```js
const waiting = new Set(); // pending { res, timer }
let events = [];           // in production: Redis stream or DB table
let cursor = 0;

function publish(data) {
  events.push({ id: ++cursor, data });
  // wake everyone waiting
  for (const w of waiting) {
    clearTimeout(w.timer);
    w.res.json({ cursor, events: events.filter((e) => e.id > w.since) });
  }
  waiting.clear();
}

app.get('/poll', (req, res) => {
  const since = Number(req.query.since ?? 0);
  const available = events.filter((e) => e.id > since);

  if (available.length) return res.json({ cursor, events: available });

  const waiter = { res, since };
  waiter.timer = setTimeout(() => {
    waiting.delete(waiter);
    res.status(204).end(); // nothing new; client re-polls
  }, 25_000);

  waiting.add(waiter);
  req.on('close', () => {
    clearTimeout(waiter.timer);
    waiting.delete(waiter);
  });
});
```

Client loop:

```js
let since = 0;
while (true) {
  try {
    const res = await fetch(`/poll?since=${since}`, { signal: AbortSignal.timeout(35_000) });
    if (res.status === 200) {
      const { cursor, events } = await res.json();
      events.forEach(render);
      since = cursor;
    }
  } catch {
    await new Promise((r) => setTimeout(r, 2000)); // back off on error
  }
}
```

### 11.2 Properties

- Each message costs a full HTTP request/response cycle (headers, auth, TLS reuse permitting). Higher overhead and latency than WebSocket/SSE.
- Cursor-based resumption is natural and robust (nothing lost between polls).
- Works on serverless platforms with request timeouts, where long-lived connections are not allowed.
- Holding requests open consumes sockets. Use timeouts under proxy limits.

---

## 12. Comparison: WebSocket vs SSE vs Long Polling

| Aspect | WebSocket | SSE | Long polling | Short polling |
|---|---|---|---|---|
| Direction | Full duplex | Server to client | Server to client (client sends via normal requests) | Same |
| Transport | Upgraded TCP (`ws`/`wss`) | Plain HTTP response | Plain HTTP | Plain HTTP |
| Data | Text and binary | UTF-8 text | Anything | Anything |
| Auto-reconnect | No (library does it) | Yes (`EventSource`) | Manual loop | Manual loop |
| Resume | Manual | `Last-Event-ID` built-in | Cursor in query | Cursor |
| Browser connection limit | None of note | 6 per domain on HTTP/1.1 | Counts as normal requests | Normal |
| Proxy/firewall friendliness | Sometimes blocked | Excellent | Excellent | Excellent |
| Custom headers (browser) | No | No (`EventSource`) | Yes (`fetch`) | Yes |
| Overhead per message | Tiny (2 to 14 bytes) | Small text framing | High (HTTP headers) | Highest |
| Server complexity | Higher (state, scaling) | Low | Medium | Lowest |
| Scaling | Sticky/adapter needed for Socket.IO; pub/sub | Pub/sub; stateless-ish | Pub/sub | Trivial |

How to choose:

- **Chat, games, collaborative editing, cursors, anything bidirectional and chatty** -> WebSocket (Socket.IO if you want rooms/reconnect/acks out of the box).
- **Notifications, live feeds, dashboards, progress bars, AI token streaming** -> SSE. Simpler, HTTP-native, cheaper to operate.
- **Restricted environments or serverless with short timeouts, low update rate** -> long polling.
- **Updates every minute or slower** -> short polling is fine and the simplest.

You can also mix: SSE for server pushes plus normal `POST` for client actions. This covers many "real-time" apps with far less infrastructure than WebSockets.

---

## 13. Production Concerns

### 13.1 Memory leaks and cleanup

Always remove listeners and entries on `close`. A forgotten `Set` of dead sockets leaks memory and CPU.

```js
socket.on('close', () => {
  leaveAll(socket);
  presence.remove(socket.userId);
});
```

Test with many clients (Artillery supports WebSocket and Socket.IO scenarios) and watch RSS over time.

### 13.2 Validation and sanitisation

Every message: validate shape, size and type. Escape on render in the client (XSS through chat messages is classic).

```js
import { z } from 'zod';

const sendSchema = z.object({ roomId: z.string().uuid(), text: z.string().min(1).max(500) });

socket.on('room:message', (raw, ack) => {
  const parsed = sendSchema.safeParse(raw);
  if (!parsed.success) return ack?.({ ok: false, error: 'invalid' });
  // ...
});
```

### 13.3 Error handling

An uncaught exception inside a socket event handler can crash the process. Wrap async handlers:

```js
const safe = (fn) => async (...args) => {
  const ack = typeof args.at(-1) === 'function' ? args.at(-1) : null;
  try {
    await fn(...args);
  } catch (err) {
    logger.error({ err }, 'socket handler failed');
    ack?.({ ok: false, error: 'internal' });
  }
};

socket.on('order:create', safe(async (payload, ack) => { /* ... */ }));
```

### 13.4 Proxy and load balancer settings

- Allow `Upgrade` and `Connection` headers.
- Idle timeouts above your heartbeat interval.
- TLS termination at the proxy; clients use `wss://`.
- Pass the real client IP (`X-Forwarded-For`) and `app.set('trust proxy', 1)` for Express.

### 13.5 Observability

Track gauges: connected sockets, rooms, messages per second, send-queue size, reconnect rate. Log connect/disconnect with reason and user id (see note 18). With Socket.IO `io.engine.clientsCount` is cheap:

```js
setInterval(() => {
  metrics.gauge('ws_connections', io.engine.clientsCount);
}, 5000);
```

### 13.6 Testing

```js
import { io as Client } from 'socket.io-client';

let httpServer, port;
beforeAll(async () => {
  httpServer = createServer(app);
  attachSocketIo(httpServer);
  await new Promise((resolve) => httpServer.listen(0, resolve));
  port = httpServer.address().port;
});
afterAll(() => httpServer.close());

test('broadcasts a message to the room', async () => {
  const a = Client(`http://localhost:${port}`, { auth: { token: tokenFor('asha') } });
  const b = Client(`http://localhost:${port}`, { auth: { token: tokenFor('ben') } });
  await Promise.all([once(a, 'connect'), once(b, 'connect')]);

  await a.emitWithAck('room:join', 'general');
  await b.emitWithAck('room:join', 'general');

  const received = once(b, 'room:message');
  a.emit('room:message', { roomId: 'general', text: 'hi' });

  const [msg] = await received;
  expect(msg.text).toBe('hi');
  a.close(); b.close();
});
```

(`once` from `node:events` works with Socket.IO clients because they are EventEmitter-compatible.) More on testing in note 17.

---

## 14. Worked Example: Chat with Presence and Notifications

A compact, production-shaped Socket.IO server combining auth, rooms, validation, presence in Redis and an HTTP route that pushes notifications.

```js
// src/realtime.js
import { Server } from 'socket.io';
import { createAdapter } from '@socket.io/redis-adapter';
import jwt from 'jsonwebtoken';
import { z } from 'zod';

const messageSchema = z.object({
  roomId: z.string().min(1).max(64),
  text: z.string().min(1).max(500),
});

export async function attachRealtime(httpServer, { pubClient, subClient, redis, logger }) {
  const io = new Server(httpServer, {
    cors: { origin: process.env.APP_ORIGIN, credentials: true },
    maxHttpBufferSize: 100_000,
  });
  io.adapter(createAdapter(pubClient, subClient));

  // 1. Authenticate on connect
  io.use((socket, next) => {
    try {
      const payload = jwt.verify(socket.handshake.auth?.token ?? '', process.env.JWT_SECRET);
      socket.data.user = { id: payload.sub, name: payload.name };
      next();
    } catch {
      next(new Error('unauthorized'));
    }
  });

  io.on('connection', async (socket) => {
    const { id: userId, name } = socket.data.user;
    socket.join(`user:${userId}`);

    // 2. Presence with reference counting across tabs/nodes
    const count = await redis.incr(`presence:${userId}`);
    await redis.expire(`presence:${userId}`, 120);
    if (count === 1) io.emit('presence:online', { userId, name });

    const refresh = setInterval(() => redis.expire(`presence:${userId}`, 120), 60_000);

    // 3. Rooms
    socket.on('room:join', async (roomId, ack) => {
      if (typeof roomId !== 'string') return ack?.({ ok: false });
      await socket.join(`room:${roomId}`);
      ack?.({ ok: true });
    });

    // 4. Messages
    socket.on('room:message', async (raw, ack) => {
      const parsed = messageSchema.safeParse(raw);
      if (!parsed.success) return ack?.({ ok: false, error: 'invalid' });
      const { roomId, text } = parsed.data;
      if (!socket.rooms.has(`room:${roomId}`)) return ack?.({ ok: false, error: 'not in room' });

      const message = { roomId, text, from: { id: userId, name }, ts: Date.now() };
      await saveMessage(message);                // persist first
      io.to(`room:${roomId}`).emit('room:message', message);
      ack?.({ ok: true });
    });

    socket.on('disconnect', async (reason) => {
      clearInterval(refresh);
      const left = await redis.decr(`presence:${userId}`);
      if (left <= 0) {
        await redis.del(`presence:${userId}`);
        io.emit('presence:offline', { userId });
      }
      logger.info({ userId, reason }, 'socket disconnected');
    });
  });

  return io;
}
```

```js
// src/app.js (HTTP side pushes events)
app.post('/api/orders/:id/ship', requireAuth, async (req, res) => {
  const order = await orders.ship(req.params.id);
  req.app.get('io').to(`user:${order.userId}`).emit('notification', {
    type: 'order.shipped',
    orderId: order.id,
  });
  res.json(order);
});
```

Client:

```js
const socket = io(API_URL, { auth: (cb) => cb({ token: store.accessToken }) });

socket.on('connect', () => socket.emit('room:join', 'general'));
socket.on('room:message', (m) => appendMessage(m));
socket.on('notification', (n) => toast(n));
socket.on('connect_error', (e) => e.message === 'unauthorized' && redirectToLogin());
```

Sample output on the server:

```
{"level":30,"userId":"42","reason":"transport close","msg":"socket disconnected"}
```

---

## Quick Cheat Sheet

```js
// Shared server
const server = http.createServer(app); server.listen(3000);

// ws
const wss = new WebSocketServer({ server, path: '/ws', maxPayload: 64 * 1024 });
wss.on('connection', (socket, req) => {
  socket.on('message', (data) => socket.send(data.toString()));
  socket.on('close', () => {});
});
for (const c of wss.clients) if (c.readyState === WebSocket.OPEN) c.send('x');
// heartbeat: ping every 30s, terminate if no pong

// Socket.IO
const io = new Server(server, { cors: { origin: 'https://app.example.com' } });
io.use((socket, next) => next());                 // auth middleware (socket.handshake.auth)
io.on('connection', (socket) => {
  socket.join('room');                            // rooms
  socket.to('room').emit('evt', data);            // others in room
  io.to('room').emit('evt', data);                // all in room
  socket.on('evt', (payload, ack) => ack({ ok: true }));
});
io.of('/admin');                                  // namespace

// Redis adapter
io.adapter(createAdapter(pubClient, subClient));

// SSE
res.writeHead(200, { 'Content-Type': 'text/event-stream', 'Cache-Control': 'no-cache', Connection: 'keep-alive' });
res.write(`id: 1\nevent: x\ndata: ${JSON.stringify(obj)}\n\n`);
req.on('close', cleanup);
new EventSource('/events', { withCredentials: true });
```

| Need | Use |
|---|---|
| Bidirectional, low latency | WebSocket / Socket.IO |
| Server push only, simple | SSE |
| Works anywhere, low rate | Long polling |
| Rooms, acks, reconnect built in | Socket.IO |
| Horizontal scale | Redis adapter plus sticky sessions (or websocket-only transport) |
| Auth | Socket.IO `auth` + `io.use`; ticket or first-message for ws; check `Origin` |
| Dead connections | Heartbeat ping/pong |
| Slow clients | Check `bufferedAmount`, drop or disconnect |

---

## Practice Questions

**1. Why do you create an explicit `http.Server` with `createServer(app)` instead of calling `app.listen()` when adding WebSockets?**

<details>
<summary>Answer</summary>

`ws` and Socket.IO attach to the `http.Server` to handle the `upgrade` event. `app.listen()` does create a server, but returns it only after listening and hides the creation; creating it yourself gives a handle to pass to `new WebSocketServer({ server })` or `new Server(httpServer)` so HTTP and WebSocket traffic share one port.
</details>

**2. What is the difference between WebSocket and Socket.IO?**

<details>
<summary>Answer</summary>

WebSocket is a standard protocol for full-duplex messaging. Socket.IO is a library with its own protocol on top of WebSocket (with HTTP long-polling fallback) that adds reconnection, event names, acknowledgements, rooms, namespaces, broadcasting and adapters for scaling. Socket.IO clients and plain WebSocket servers are not interchangeable.
</details>

**3. How do rooms differ from namespaces in Socket.IO?**

<details>
<summary>Answer</summary>

Namespaces are separate channels defined by both client and server (`io('/admin')`), with their own middleware, events and rooms, used to separate concerns. Rooms are server-side groups of sockets inside a namespace, used to target broadcasts (`io.to('room').emit`), and clients cannot see them directly. Use rooms for chat rooms and per-user groups; use few, fixed namespaces.
</details>

**4. A browser WebSocket cannot send an `Authorization` header. Give two ways to authenticate it.**

<details>
<summary>Answer</summary>

Socket.IO: send a token in the `auth` option and verify it in `io.use`. Plain ws: use cookies/sessions during the upgrade, a short-lived one-time ticket in the query string obtained from an authenticated HTTP endpoint, or an initial `auth` message with a timeout. Also validate the `Origin` header to prevent cross-site WebSocket hijacking.
</details>

**5. Why do you need heartbeats?**

<details>
<summary>Answer</summary>

TCP does not promptly signal a vanished peer, so dead sockets look open. Periodic ping/pong detects them so the server can `terminate()` them and free resources, and the traffic prevents proxies and load balancers from closing idle connections.
</details>

**6. What two things are needed to scale Socket.IO across multiple Node instances?**

<details>
<summary>Answer</summary>

An adapter (such as `@socket.io/redis-adapter`) so broadcasts and room operations reach sockets on other nodes, and sticky sessions at the load balancer if HTTP long polling is used (or restrict clients to `transports: ['websocket']`).
</details>

**7. What headers does an SSE response need, and why `X-Accel-Buffering: no`?**

<details>
<summary>Answer</summary>

`Content-Type: text/event-stream`, `Cache-Control: no-cache` and typically `Connection: keep-alive`. `X-Accel-Buffering: no` tells nginx not to buffer the response, otherwise events are delayed until the buffer fills. Also avoid compression middleware or flush after each write.
</details>

**8. How does SSE resume after a dropped connection?**

<details>
<summary>Answer</summary>

If events carry an `id:` field, `EventSource` automatically reconnects and sends the last id in the `Last-Event-ID` request header. The server replays events after that id (from a buffer, Redis Stream or database). The `retry:` field controls the reconnect delay.
</details>

**9. When would you choose SSE over WebSocket?**

<details>
<summary>Answer</summary>

When communication is mainly server to client (notifications, live dashboards, progress, LLM token streaming). SSE is plain HTTP, passes proxies easily, reconnects and resumes automatically, and is simpler to scale. Client-to-server actions can use ordinary POST requests. Choose WebSocket when you need low-latency bidirectional traffic or binary data.
</details>

**10. What is Cross-Site WebSocket Hijacking and how do you prevent it?**

<details>
<summary>Answer</summary>

Browsers do not enforce CORS on WebSocket handshakes, so a malicious page can open a socket to your server, and the browser attaches the victim's cookies. Prevent it by checking the `Origin` header against an allowlist during the upgrade (`allowRequest` in Socket.IO), using token-based auth rather than ambient cookies (or SameSite cookies plus CSRF-style tokens), and authorising each action.
</details>
