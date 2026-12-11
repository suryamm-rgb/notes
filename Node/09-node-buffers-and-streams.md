# Node.js Buffers and Streams

### Concepts explained step by step, from the basics to advanced

---

## Table of Contents

1. [Why Buffers and Streams](#1-why-buffers-and-streams)
2. [Binary Data Basics](#2-binary-data-basics)
3. [Creating Buffers](#3-creating-buffers)
4. [Encodings](#4-encodings)
5. [Reading, Writing and Slicing Buffers](#5-reading-writing-and-slicing-buffers)
6. [Buffers and Typed Arrays](#6-buffers-and-typed-arrays)
7. [Stream Fundamentals](#7-stream-fundamentals)
8. [Readable Streams](#8-readable-streams)
9. [Writable Streams](#9-writable-streams)
10. [Duplex, PassThrough and Transform](#10-duplex-passthrough-and-transform)
11. [pipe and pipeline](#11-pipe-and-pipeline)
12. [Backpressure](#12-backpressure)
13. [Object Mode](#13-object-mode)
14. [Stream Helpers and Async Iteration](#14-stream-helpers-and-async-iteration)
15. [Web Streams](#15-web-streams)
16. [File and HTTP Streaming](#16-file-and-http-streaming)
17. [Pitfalls and Best Practices](#17-pitfalls-and-best-practices)
- [Quick Cheat Sheet](#quick-cheat-sheet)
- [Practice Questions](#practice-questions)

---

## 1. Why Buffers and Streams

Files, network packets, images and compressed data are not text; they are **bytes**. JavaScript strings are not suited for raw bytes, so Node provides **`Buffer`**, a fixed-size chunk of memory holding bytes.

Many data sources are also **big or endless** (a 10 GB log, a video upload, a socket). Loading them whole into memory is slow and can crash the process. A **stream** processes data **piece by piece**, so memory use stays small and processing can start before all data has arrived.

Analogy: a Buffer is a bucket of water; a stream is a pipe carrying water. You do not need a bucket big enough for a river to move the river's water.

```js
// Reads the entire file into memory (bad for huge files)
const all = await fsp.readFile('big.iso');

// Processes 64 KB pieces at a time (memory stays flat)
for await (const chunk of fs.createReadStream('big.iso')) { /* chunk is a Buffer */ }
```

---

## 2. Binary Data Basics

- A **byte** is 8 bits, a value from 0 to 255 (`0x00` to `0xFF`).
- **Hex** writes a byte with two digits: `255` is `ff`.
- A **character encoding** maps text to bytes. **UTF-8** uses 1 to 4 bytes per character: ASCII letters 1 byte, `é` 2 bytes, `€` 3 bytes, most emoji 4 bytes.
- **Endianness** is the byte order for multi-byte numbers. Big-endian (BE) stores the most significant byte first (network order); little-endian (LE) stores it last (x86, ARM).

```js
const b = Buffer.from('héllo €');
console.log(b);                  // <Buffer 68 c3 a9 6c 6c 6f 20 e2 82 ac>
console.log(b.length);           // 10 bytes
console.log('héllo €'.length);   // 7 characters
```

Bytes and characters differ: **always measure bytes with `Buffer.byteLength(str)`** (for example when setting `Content-Length`).

---

## 3. Creating Buffers

`Buffer` is a global (no import needed); it is a subclass of `Uint8Array`.

### 3.1 `Buffer.from`

```js
Buffer.from('hello');                  // from a string (UTF-8 by default)
Buffer.from('68656c6c6f', 'hex');      // from hex
Buffer.from('aGVsbG8=', 'base64');     // from base64
Buffer.from([104, 105]);               // from an array of bytes
Buffer.from(otherBuffer);              // copy
Buffer.from(arrayBuffer, byteOffset, length);   // shares memory (no copy)
```

Values outside 0..255 wrap around (verified):

```js
Buffer.from([256, -1, 65]);            // <Buffer 00 ff 41>
```

### 3.2 `Buffer.alloc`

Zero-filled, safe:

```js
Buffer.alloc(3);                       // <Buffer 00 00 00>
Buffer.alloc(3, 'ab');                 // <Buffer 61 62 61>   (filled by repeating)
```

### 3.3 `Buffer.allocUnsafe`

Faster, but memory is **not cleared** and may contain old data (possibly secrets from earlier allocations). Only use if you overwrite every byte immediately:

```js
const b = Buffer.allocUnsafe(1024);
b.fill(0);                             // or fully overwrite
```

Small allocations come from a shared pool (`Buffer.poolSize` is 8192 bytes). `Buffer.allocUnsafeSlow` avoids the pool.

### 3.4 Never use `new Buffer()`

The constructor is deprecated (security and ambiguity problems). Use `Buffer.from` or `Buffer.alloc`.

### 3.5 Size limits

`buffer.constants.MAX_LENGTH` is large (about 2^53 on 64-bit in recent versions, practically limited by memory; older versions 2 GiB or 4 GiB). Do not rely on putting multi-gigabyte data in one buffer; use streams.

---

## 4. Encodings

### 4.1 Supported encodings

| Name | Use |
|---|---|
| `'utf8'` (default) | text |
| `'utf16le'` / `'ucs2'` | Windows-style text |
| `'latin1'` / `'binary'` | single-byte 0..255 mapping |
| `'ascii'` | 7-bit (mostly alias to latin1 for decoding) |
| `'hex'` | two hex digits per byte |
| `'base64'` | base64 text |
| `'base64url'` | URL-safe base64 without padding |

### 4.2 Converting

```js
const b = Buffer.from('héllo €');
b.toString();                // 'héllo €'
b.toString('hex');           // '68c3a96c6c6f20e282ac'
b.toString('base64');        // 'aMOpbGxvIOKCrA=='
b.toString('utf8', 0, 3);    // decode only bytes 0..2 (start, end)
Buffer.from('6869', 'hex').toString();     // 'hi'
Buffer.from('aGk=', 'base64').toString();  // 'hi'
```

### 4.3 Decoding the wrong way produces garbage

```js
b.toString('latin1');        // 'hÃ©llo â¬'  (mojibake)
```

You must decode with the encoding used to encode.

### 4.4 Splitting multibyte characters

Cutting a buffer in the middle of a character yields the replacement character:

```js
Buffer.from('€').subarray(0, 2).toString();    // '�' (shown as a question mark box)
```

This is exactly what happens if you `chunk.toString()` on each stream chunk. Solutions:

- `stream.setEncoding('utf8')` (uses an internal `StringDecoder` which keeps incomplete bytes).
- `import { StringDecoder } from 'node:string_decoder'`.
- Collect all chunks and decode at the end (`Buffer.concat(chunks).toString()`).

```js
import { StringDecoder } from 'node:string_decoder';
const dec = new StringDecoder('utf8');
const euro = Buffer.from('€');
dec.write(euro.subarray(0, 2));      // ''  (waits for the rest)
dec.write(euro.subarray(2));         // '€'
```

### 4.5 Base64 uses

- Embedding binary in JSON or data URLs: `data:image/png;base64,...`.
- HTTP Basic auth: `Buffer.from('user:pass').toString('base64')`.
- JWT segments use `base64url`.

```js
Buffer.from('hello?>').toString('base64url');   // no + / = characters
```

### 4.6 `btoa/atob` vs Buffer

`btoa`/`atob` handle only Latin-1 strings; for arbitrary text use `Buffer`.

### 4.7 `TextEncoder`/`TextDecoder`

Portable, standard alternatives for UTF-8: `new TextEncoder().encode(s)` returns a `Uint8Array` (not a Buffer).

---

## 5. Reading, Writing and Slicing Buffers

### 5.1 Index access

```js
const b = Buffer.from('abc');
b[0];                 // 97
b[0] = 65;            // 'Abc'
b.length;             // 3
for (const byte of b) console.log(byte);
```

### 5.2 Reading and writing numbers

Use methods with the right width and endianness:

```js
const w = Buffer.alloc(8);
w.writeUInt32BE(0xdeadbeef, 0);       // bytes 0..3
w.writeInt16LE(-2, 4);                // bytes 4..5
console.log(w);                       // <Buffer de ad be ef fe ff 00 00>
w.readUInt32BE(0).toString(16);       // 'deadbeef'
w.readInt16LE(4);                     // -2
```

Families: `readUInt8/16LE/16BE/32LE/32BE`, `readInt8/...`, `readFloatLE/BE`, `readDoubleLE/BE`, `readBigInt64LE/BE`, `readBigUInt64LE/BE`. Out-of-range offsets throw `ERR_OUT_OF_RANGE`.

Binary protocol example: a packet with a 1-byte type, 2-byte length, and payload:

```js
function encode(type, payload) {
  const body = Buffer.from(payload);
  const head = Buffer.alloc(3);
  head.writeUInt8(type, 0);
  head.writeUInt16BE(body.length, 1);
  return Buffer.concat([head, body]);
}
function decode(buf) {
  return { type: buf.readUInt8(0), payload: buf.subarray(3, 3 + buf.readUInt16BE(1)).toString() };
}
decode(encode(7, 'hi'));       // { type: 7, payload: 'hi' }
```

### 5.3 Writing strings into a buffer

```js
const buf = Buffer.alloc(10);
const written = buf.write('héy', 2);     // returns bytes written (4)
```

### 5.4 Slicing shares memory!

`subarray` (and the deprecated `slice`) returns a **view**, not a copy:

```js
const b = Buffer.from('héllo');
const view = b.subarray(0, 2);
view[0] = 72;                      // changes the original too
b.toString('utf8', 0, 1);          // 'H'
```

To copy: `Buffer.from(b.subarray(0, 2))` or `b.subarray(0, 2).copy(target)`.

### 5.5 Comparing, searching, concatenating

```js
Buffer.concat([Buffer.from('a'), Buffer.from('b')]).toString();   // 'ab'
Buffer.compare(Buffer.from('a'), Buffer.from('b'));               // -1
Buffer.from('a').equals(Buffer.from('a'));                        // true
b.indexOf('llo');                                                 // byte index
b.includes('€');                                                  // true
Buffer.isBuffer(b);                                               // true
```

Use `crypto.timingSafeEqual(a, b)` to compare secrets (same-length buffers), not `equals`.

### 5.6 Copy and fill

```js
const src = Buffer.from('hello');
const dst = Buffer.alloc(5);
src.copy(dst, 0, 0, 5);          // target, targetStart, sourceStart, sourceEnd
dst.fill('x', 1, 3);
```

### 5.7 JSON and inspection

```js
Buffer.from('hi').toJSON();      // { type: 'Buffer', data: [104, 105] }
JSON.stringify(Buffer.from('hi'));
```

Printing a buffer shows at most 50 bytes (`buffer.INSPECT_MAX_BYTES`).

### 5.8 Memory notes

- `Buffer` memory lives **outside the V8 heap** (off-heap), so large buffers do not appear in heap size statistics (`process.memoryUsage().arrayBuffers`).
- Small slices keep a large pooled buffer alive. Copy small pieces you retain long-term.
- Concatenating chunks repeatedly in a loop is O(n^2); collect in an array and call `Buffer.concat` once.

---

## 6. Buffers and Typed Arrays

`Buffer` extends `Uint8Array`, so it works with all typed-array APIs and can share memory with other views.

```js
const u = new Uint16Array([1, 2]);
Buffer.from(u.buffer);       // <Buffer 01 00 02 00>  shares memory, copies nothing
Buffer.from(u);              // <Buffer 01 02>        copies VALUES truncated to bytes
```

Notice the difference: passing an `ArrayBuffer` shares the raw bytes, passing a typed array copies element values.

```js
const ab = new ArrayBuffer(4);
const view = new DataView(ab);
view.setUint16(0, 258, false);        // big-endian
new Uint8Array(ab);                   // [1, 2, 0, 0]
```

`DataView` lets you pick endianness per call, standard in browsers.

Check types:

```js
b instanceof Uint8Array;             // true
Buffer.isBuffer(new Uint8Array(2));  // false
```

`Buffer.from(uint8Array.buffer, uint8Array.byteOffset, uint8Array.byteLength)` converts a `Uint8Array` into a Buffer without copying.

Beware of `buf.buffer`: for pooled small buffers it is the **shared 8 KiB pool**, with `byteOffset` not zero. Always pass `byteOffset` and `byteLength` when creating views from `buf.buffer`:

```js
new Uint16Array(buf.buffer, buf.byteOffset, buf.length / 2);
```

---

## 7. Stream Fundamentals

### 7.1 Four kinds

| Type | Direction | Examples |
|---|---|---|
| **Readable** | source | `fs.createReadStream`, HTTP request (server), `process.stdin` |
| **Writable** | destination | `fs.createWriteStream`, HTTP response (server), `process.stdout` |
| **Duplex** | both, independent | TCP socket |
| **Transform** | Duplex where output derives from input | `zlib.createGzip()`, `crypto.createCipheriv()` |

All streams are `EventEmitter`s. Import:

```js
import { Readable, Writable, Duplex, Transform, PassThrough, pipeline } from 'node:stream';
import { pipeline as pipelineP, finished } from 'node:stream/promises';
```

### 7.2 Why chunking helps

Default chunk sizes: file read streams give 64 KiB chunks; the readable `highWaterMark` is 64 KiB in Node 22 (16 KiB in older versions), 16 objects in object mode (verified: `65536` and `16`).

```js
fs.writeFileSync('/tmp/t.txt', 'x'.repeat(100000));
let n = 0;
for await (const c of fs.createReadStream('/tmp/t.txt')) { n++; console.log(c.length); }
// 65536
// 34464
```

### 7.3 Modes of a readable

- **Paused (flowing: false)**: you pull with `read()` or async iteration.
- **Flowing**: data is pushed to `'data'` listeners as fast as possible.

Attaching a `data` listener, calling `pipe()` or `resume()` makes it flow; `pause()` stops it.

### 7.4 Core events

| Event | Stream | Meaning |
|---|---|---|
| `data` | readable | a chunk is available |
| `end` | readable | no more data |
| `close` | all | underlying resource closed |
| `error` | all | failure |
| `drain` | writable | buffer emptied, safe to write again |
| `finish` | writable | `end()` called and all data flushed |
| `pipe` / `unpipe` | writable | a readable was attached or detached |

Always handle `error`.

---

## 8. Readable Streams

### 8.1 Consuming

**Async iteration (recommended):**

```js
const rs = fs.createReadStream('app.log', { encoding: 'utf8' });
for await (const chunk of rs) {
  process.stdout.write(chunk);
}
```

**Events:**

```js
rs.on('data', (chunk) => console.log(chunk.length));
rs.on('end', () => console.log('done'));
rs.on('error', (err) => console.error(err));
```

**Pipe:** `rs.pipe(destination)` (section 11).

**Helpers:** `await text(rs)`, `await json(rs)`, `await buffer(rs)` from `node:stream/consumers`:

```js
import { text } from 'node:stream/consumers';
const content = await text(Readable.from(['a', 'b', 'c']));   // 'abc'
```

Do not mix consumption styles on one stream.

### 8.2 `createReadStream` options

```js
fs.createReadStream('video.mp4', {
  start: 0, end: 1023,            // inclusive byte range
  highWaterMark: 256 * 1024,      // chunk size
  encoding: 'utf8',               // decode to strings (uses StringDecoder)
  signal,                         // AbortSignal
});
```

### 8.3 Creating a Readable

**From an iterable (simplest):**

```js
const r = Readable.from(['a', 'b', 'c']);
for await (const x of r) console.log(x);

async function* numbers() { for (let i = 0; i < 3; i++) yield String(i); }
Readable.from(numbers());
```

**From scratch:**

```js
class Counter extends Readable {
  #n = 0;
  _read() {
    this.#n++;
    if (this.#n > 5) this.push(null);          // null = end of stream
    else this.push(String(this.#n));
  }
}
```

or inline:

```js
const r = new Readable({
  read() {
    this.push('data');
    this.push(null);
  },
});
```

`push(chunk)` returns `false` when the internal buffer is over `highWaterMark`; a well-behaved source stops pushing until `_read` is called again.

### 8.4 Manual reading

```js
rs.on('readable', () => {
  let chunk;
  while ((chunk = rs.read()) !== null) { /* process */ }
});
```

### 8.5 Encoding

```js
rs.setEncoding('utf8');           // chunks become strings and never split a character
```

### 8.6 Destroying

```js
rs.destroy();                    // free resources, emits 'close'
rs.destroy(new Error('abort'));  // emits 'error' then 'close'
```

Always destroy streams you abandon (for example when a client disconnects) or file descriptors leak. `pipeline` does it for you.

---

## 9. Writable Streams

### 9.1 Using

```js
const ws = fs.createWriteStream('out.txt', { flags: 'a' });
ws.write('line 1\n');
ws.write('line 2\n');
ws.end('last line\n');            // optional final chunk, then finish

ws.on('finish', () => console.log('all flushed'));
ws.on('error', (e) => console.error(e));
```

`write()` returns a **boolean** (see backpressure). Never write after `end()` (error `ERR_STREAM_WRITE_AFTER_END`).

### 9.2 Waiting for completion

```js
import { finished } from 'node:stream/promises';
ws.end();
await finished(ws);
```

### 9.3 Creating a Writable

```js
const chunks = [];
const sink = new Writable({
  write(chunk, encoding, callback) {
    chunks.push(chunk);
    callback();                   // MUST call to signal readiness (or callback(err))
  },
  final(callback) {               // optional: run before 'finish'
    console.log('total', Buffer.concat(chunks).length);
    callback();
  },
});
```

If `write` does async work, call `callback` when that work is done: this is how the stream knows when to accept more data.

```js
const slow = new Writable({
  highWaterMark: 3,
  write(chunk, enc, cb) { setTimeout(cb, 1); },
});
```

`writev(chunks, cb)` can handle batches for efficiency.

### 9.4 `cork` / `uncork`

Group several small writes into one syscall:

```js
ws.cork();
ws.write('a'); ws.write('b'); ws.write('c');
process.nextTick(() => ws.uncork());
```

### 9.5 Properties

`ws.writableLength` (bytes buffered), `ws.writableHighWaterMark`, `ws.writableNeedDrain`, `ws.writableEnded`, `ws.writableFinished`, `ws.destroyed`.

### 9.6 Standard output

`process.stdout` is a Writable (a TTY, pipe or file). `console.log` calls `process.stdout.write`. When stdout is a pipe, writes can be asynchronous; use `process.exitCode` instead of `process.exit()` so buffered output is flushed.

---

## 10. Duplex, PassThrough and Transform

### 10.1 Duplex

Two independent sides (a socket reads from the network and writes to it):

```js
const dup = new Duplex({
  read() { this.push('from read side'); this.push(null); },
  write(chunk, enc, cb) { console.log('received', chunk.toString()); cb(); },
});
dup.end('to write side');
dup.on('data', (d) => console.log('read:', d.toString()));
```

### 10.2 Transform

Input goes in, modified output comes out.

```js
const upper = new Transform({
  transform(chunk, encoding, callback) {
    callback(null, chunk.toString().toUpperCase());   // (err, output)
  },
});

await pipelineP(
  Readable.from(['ab', 'cd']),
  upper,
  new Writable({ write(c, e, cb) { console.log(c.toString()); cb(); } }),
);
// AB
// CD
```

Variants:

- `this.push(data)` inside `transform` to emit zero or many outputs per input.
- `flush(callback)` runs at end to emit trailing data (for example a footer or leftover partial line).

**Line splitter** (handling lines that span chunks):

```js
class Lines extends Transform {
  #rest = '';
  constructor() { super({ readableObjectMode: true }); }
  _transform(chunk, enc, cb) {
    const parts = (this.#rest + chunk.toString()).split('\n');
    this.#rest = parts.pop();                  // incomplete last line
    for (const line of parts) this.push(line);
    cb();
  }
  _flush(cb) {
    if (this.#rest) this.push(this.#rest);
    cb();
  }
}
```

### 10.3 Built-in transforms

- `zlib.createGzip()`, `createGunzip()`, `createBrotliCompress()`, `createDeflate()`.
- `crypto.createHash('sha256')` (a Transform-like: write data, read digest), `createCipheriv`.
- `readline` is not a stream but wraps one.

```js
import zlib from 'node:zlib';
import { buffer } from 'node:stream/consumers';

const gz = await buffer(Readable.from([Buffer.from('hello hello hello')]).pipe(zlib.createGzip()));
zlib.gunzipSync(gz).toString();      // 'hello hello hello'
```

### 10.4 PassThrough

A Transform that does nothing: data in equals data out. Useful as a tap or to connect parts:

```js
const tap = new PassThrough();
tap.on('data', (c) => bytes += c.length);     // observe while still piping onward
source.pipe(tap).pipe(destination);
```

### 10.5 Errors inside transform

`callback(new Error('x'))` destroys the stream, and `pipeline` propagates it to the others:

```js
try {
  await pipelineP(Readable.from(['x']), new Transform({ transform(c, e, cb) { cb(new Error('tfail')); } }), new PassThrough());
} catch (e) { console.log(e.message); }       // tfail
```

---

## 11. pipe and pipeline

### 11.1 `readable.pipe(writable)`

Connects the streams and handles backpressure automatically. Returns the destination so it chains.

```js
fs.createReadStream('in.txt')
  .pipe(zlib.createGzip())
  .pipe(fs.createWriteStream('in.txt.gz'));
```

### 11.2 The problem with `pipe`

`pipe` does **not** forward errors and does **not** destroy the other streams on failure. If the source errors, the destination stays open (a file descriptor leak); you need an `error` handler on **every** stream.

### 11.3 `pipeline`

Wires streams together, forwards errors, and destroys every stream when one fails or finishes.

```js
import { pipeline } from 'node:stream/promises';

try {
  await pipeline(
    fs.createReadStream('in.txt'),
    zlib.createGzip(),
    fs.createWriteStream('in.txt.gz'),
  );
  console.log('done');
} catch (err) {
  console.error('pipeline failed', err);       // all streams cleaned up
}
```

Callback form: `pipeline(a, b, c, (err) => { ... })` from `node:stream`.

### 11.4 Generators in pipelines

You can put async generator functions as middle stages:

```js
await pipeline(
  fs.createReadStream('in.csv'),
  async function* (source) {
    for await (const chunk of source) yield chunk.toString().toUpperCase();
  },
  fs.createWriteStream('out.csv'),
);
```

Neat for quick transforms, with backpressure preserved because the generator is pulled.

### 11.5 `signal`

```js
const ac = new AbortController();
setTimeout(() => ac.abort(), 5000);
await pipeline(src, dest, { signal: ac.signal });    // rejects with AbortError
```

### 11.6 `finished`

Wait for a stream to complete or fail:

```js
await finished(stream);
```

### 11.7 Compose

`stream.compose(a, b, c)` merges several stages into one reusable Duplex.

---

## 12. Backpressure

### 12.1 The problem

If a readable produces data faster than the writable consumes it, the unconsumed data piles up in memory.

```js
// DANGEROUS: ignores backpressure
const out = fs.createWriteStream('huge.txt');
for (let i = 0; i < 1e7; i++) out.write('line ' + i + '\n');   // memory balloons
```

### 12.2 The mechanism

Every stream has an internal buffer limited by `highWaterMark`. When it is full:

- `writable.write(chunk)` returns **`false`**.
- You should **stop writing until the `'drain'` event**.

```js
const w2 = new Writable({ highWaterMark: 3, write(c, e, cb) { setTimeout(cb, 1); } });
console.log(w2.write('ab'));        // true  (2 bytes buffered, below 3)
console.log(w2.write('cd'));        // false (4 bytes >= 3: pause!)
console.log(w2.writableLength);     // 4
await new Promise((r) => w2.once('drain', r));
```

### 12.3 Manual handling

```js
async function writeMany(stream, n) {
  for (let i = 0; i < n; i++) {
    if (!stream.write('line ' + i + '\n')) {
      await once(stream, 'drain');        // wait until buffer empties
    }
  }
  stream.end();
  await finished(stream);
}
```

`events.once(stream, 'drain')` from `node:events`.

### 12.4 Automatic handling

`pipe`, `pipeline`, `for await` and async generators do this for you:

- `pipe` calls `pause()` on the source when `write()` returns false and `resume()` on `drain`.
- Pull-based iteration (`for await`) naturally paces the source.

### 12.5 For readables you create

`this.push(chunk)` returns `false` when the buffer is full. Stop pushing until `_read()` is called again.

### 12.6 `highWaterMark`

A threshold, not a hard limit. Defaults: 64 KiB for byte streams (Node 22), 16 objects in object mode. Tune it for throughput:

```js
fs.createReadStream(p, { highWaterMark: 1024 * 1024 });   // 1 MiB chunks
```

Larger values mean fewer syscalls but more memory per stream.

### 12.7 Symptoms of ignored backpressure

- Growing RSS while processing.
- `writable.writableLength` increasing without bound.
- Latency spikes and eventual out-of-memory.

### 12.8 Rule of thumb

Always use `pipeline` or `for await`; if you call `write()` yourself in a loop, check its return value.

---

## 13. Object Mode

By default streams carry `Buffer`s or strings. In **object mode** each chunk is an arbitrary JavaScript value, and `highWaterMark` counts objects.

```js
const objs = Readable.from([{ a: 1 }, { a: 2 }]);    // Readable.from defaults to objectMode: true
for await (const o of objs) console.log(o);          // { a: 1 } then { a: 2 }
```

Creating:

```js
const t = new Transform({
  objectMode: true,                  // both sides
  // or readableObjectMode / writableObjectMode independently
  transform(row, enc, cb) {
    cb(null, { ...row, total: row.price * row.qty });
  },
});
```

Typical pipeline: bytes in, objects in the middle, bytes out:

```js
await pipeline(
  fs.createReadStream('orders.csv'),
  csvParser(),                              // Transform: readableObjectMode true
  t,                                        // objects
  async function* (src) {                   // serialize back to text
    for await (const o of src) yield JSON.stringify(o) + '\n';
  },
  fs.createWriteStream('orders.ndjson'),
);
```

Notes:

- Never push `null` as data; it marks the end.
- `undefined` is not allowed as a chunk.
- In object mode there is no byte splitting, so each `write` is one chunk.
- A common bug: mixing a Buffer-mode stream with an object-mode consumer. Use `readableObjectMode` or `writableObjectMode` to bridge.

---

## 14. Stream Helpers and Async Iteration

### 14.1 Async iteration

Readable streams are async iterable, giving clean code with correct backpressure and automatic `destroy()` on `break` or throw.

```js
for await (const chunk of readable) {
  if (done(chunk)) break;      // stream destroyed
}
```

### 14.2 Functional helpers on Readable (Node 17+)

```js
const result = await Readable.from([1, 2, 3, 4])
  .filter((x) => x % 2 === 0)
  .map((x) => x * 10)
  .toArray();                       // [20, 40]
```

Also `.take(n)`, `.drop(n)`, `.flatMap`, `.reduce`, `.forEach`, `.some`, `.every`, `.find`, and a `concurrency` option on `map`:

```js
await readable.map(async (url) => fetch(url), { concurrency: 5 }).toArray();
```

### 14.3 Consumers

```js
import { text, json, buffer, arrayBuffer, blob } from 'node:stream/consumers';
const data = await json(req);        // read entire request body as JSON
```

Remember this loads the whole body into memory; limit size.

### 14.4 Utility

```js
Readable.from(iterable);
stream.addAbortSignal(signal, stream);
stream.isReadable(s), stream.isErrored(s), stream.isDisturbed(s);
```

### 14.5 Converting between callbacks and streams

```js
const rs = new Readable({ read() {} });
rs.push('first');
setTimeout(() => { rs.push('second'); rs.push(null); }, 10);
```

Allows wrapping event sources (`push` from external callbacks); remember backpressure with `push()`'s return value for fast producers.

---

## 15. Web Streams

Node 22 implements the WHATWG Streams standard (the same API as browsers and Deno), available as globals.

### 15.1 Classes

`ReadableStream`, `WritableStream`, `TransformStream`, plus `TextEncoderStream`, `TextDecoderStream`, `CompressionStream`, `DecompressionStream`.

### 15.2 Reading

```js
const rs = new ReadableStream({
  start(controller) {
    controller.enqueue('a');
    controller.enqueue('b');
    controller.close();
  },
});

for await (const x of rs) console.log('web', x);       // web a, web b

// or a reader
const reader = rs.getReader();
const { value, done } = await reader.read();
```

Pull-based source with backpressure:

```js
let i = 0;
const counter = new ReadableStream({
  pull(controller) {                       // called when the consumer wants more
    controller.enqueue(i++);
    if (i > 3) controller.close();
  },
});
```

### 15.3 Transform and pipe

```js
const upper = new TransformStream({
  transform(chunk, controller) { controller.enqueue(chunk.toUpperCase()); },
});

await src.pipeThrough(upper).pipeTo(new WritableStream({
  write(chunk) { console.log(chunk); },
}));
```

Built-in compression:

```js
const compressed = readableStream.pipeThrough(new CompressionStream('gzip'));
```

### 15.4 `fetch` returns web streams

```js
const res = await fetch('https://example.com/big');
for await (const chunk of res.body) { /* Uint8Array chunks */ }
```

### 15.5 Interop with Node streams

```js
const web = Readable.toWeb(nodeReadable);        // -> ReadableStream
const node = Readable.fromWeb(web);              // -> Readable
Writable.toWeb(nodeWritable);  Writable.fromWeb(webWritable);
Duplex.toWeb(d);               Duplex.fromWeb(pair);
```

Verified: `Readable.toWeb(Readable.from(['q']))` yields a `ReadableStream`, and `Readable.fromWeb` converts back to `Readable`.

### 15.6 Node streams vs web streams

| Aspect | Node streams | Web streams |
|---|---|---|
| Chunk type | Buffer/string/object | any value (bytes: `Uint8Array`) |
| Base | `EventEmitter` | promises, readers/writers |
| Backpressure | `write()` boolean, `drain` | `desiredSize`, `pull`, `ready` promises |
| Locking | no | a stream is locked while a reader is attached |
| Where | Node-only APIs | browsers, Deno, workers, `fetch` |
| Maturity in Node | complete, widely used | stable for core uses in Node 22 |

For Node-specific code (fs, net) Node streams remain the primary choice; web streams shine for portability and `fetch`.

---

## 16. File and HTTP Streaming

### 16.1 Copy a file

```js
await pipeline(fs.createReadStream('a.bin'), fs.createWriteStream('b.bin'));
```

For plain copy `fsp.copyFile` is faster (it can use OS-level copy).

### 16.2 Gzip a file and back

```js
await pipeline(fs.createReadStream('app.log'), zlib.createGzip(), fs.createWriteStream('app.log.gz'));
await pipeline(fs.createReadStream('app.log.gz'), zlib.createGunzip(), fs.createWriteStream('app.restored.log'));
```

### 16.3 Process a huge CSV or log line by line

```js
import readline from 'node:readline';
const rl = readline.createInterface({ input: fs.createReadStream('big.log'), crlfDelay: Infinity });
for await (const line of rl) { /* handle */ }
```

### 16.4 Hash a large file

```js
import crypto from 'node:crypto';
const hash = crypto.createHash('sha256');
await pipeline(fs.createReadStream('big.iso'), hash);
console.log(hash.digest('hex'));
```

### 16.5 Serve a file over HTTP

```js
import http from 'node:http';
import { pipeline } from 'node:stream';

http.createServer(async (req, res) => {
  const file = 'video.mp4';
  try {
    const { size } = await fsp.stat(file);
    res.writeHead(200, { 'Content-Type': 'video/mp4', 'Content-Length': size });
    pipeline(fs.createReadStream(file), res, (err) => {
      if (err) console.error('stream failed', err.code);     // client aborted etc.
    });
  } catch {
    res.writeHead(404).end('not found');
  }
}).listen(3000);
```

Why not `readFile` then `res.end(data)`: it loads the whole file in memory for every request.

### 16.6 Range requests (video seeking)

```js
const range = req.headers.range;           // 'bytes=1000-'
if (range) {
  const [s, e] = range.replace('bytes=', '').split('-');
  const start = Number(s);
  const end = e ? Number(e) : size - 1;
  res.writeHead(206, {
    'Content-Range': `bytes ${start}-${end}/${size}`,
    'Accept-Ranges': 'bytes',
    'Content-Length': end - start + 1,
    'Content-Type': 'video/mp4',
  });
  pipeline(fs.createReadStream(file, { start, end }), res, () => {});
}
```

### 16.7 Receive an upload

```js
http.createServer(async (req, res) => {
  try {
    await pipeline(req, fs.createWriteStream('upload.bin'));
    res.end('saved');
  } catch {
    res.statusCode = 500;
    res.end('failed');
  }
}).listen(3000);
```

Add size limits by counting bytes in a Transform and erroring when exceeded:

```js
function limit(max) {
  let n = 0;
  return new Transform({
    transform(chunk, enc, cb) {
      n += chunk.length;
      n > max ? cb(new Error('payload too large')) : cb(null, chunk);
    },
  });
}
await pipeline(req, limit(10 * 1024 * 1024), fs.createWriteStream('upload.bin'));
```

### 16.8 Proxy a request

```js
http.createServer((req, res) => {
  const upstream = http.request('http://localhost:4000' + req.url, { method: req.method, headers: req.headers }, (up) => {
    res.writeHead(up.statusCode, up.headers);
    pipeline(up, res, () => {});
  });
  pipeline(req, upstream, () => {});
}).listen(3000);
```

### 16.9 Stream JSON lines (NDJSON) as a response

```js
res.setHeader('Content-Type', 'application/x-ndjson');
await pipeline(
  Readable.from(rowsAsyncGenerator()),            // objects
  async function* (src) { for await (const r of src) yield JSON.stringify(r) + '\n'; },
  res,
);
```

### 16.10 Streaming fetch to a file

```js
const res = await fetch('https://example.com/file.zip');
await pipeline(Readable.fromWeb(res.body), fs.createWriteStream('file.zip'));
```

### 16.11 Child process stdio

```js
const child = spawn('grep', ['ERROR']);
await Promise.all([
  pipeline(fs.createReadStream('app.log'), child.stdin),
  pipeline(child.stdout, fs.createWriteStream('errors.txt')),
]);
```

---

## 17. Pitfalls and Best Practices

1. **Use `pipeline`** (promise version) instead of `.pipe()` to get error propagation and cleanup.
2. **Handle `error` on every stream**; unhandled stream errors crash the process.
3. **Respect backpressure**: check `write()` and wait for `drain`, or use `pipeline` / `for await`.
4. Do not `toString()` each chunk of a multibyte stream; use `setEncoding` or `StringDecoder`.
5. `Buffer.allocUnsafe` may expose old memory; use `Buffer.alloc` unless performance proven.
6. `subarray` shares memory; copy when you need independence.
7. Measure bytes with `Buffer.byteLength`, not `string.length`.
8. Do not buffer unbounded request bodies; enforce limits.
9. Destroy streams you abandon; `pipeline` does it automatically.
10. Call `callback()` exactly once in `_write` and `_transform`; never call it twice.
11. Do not call `push()` after `push(null)`.
12. Avoid string concatenation of many chunks in loops; collect and `Buffer.concat` once.
13. Use object mode deliberately; do not mix modes accidentally.
14. Prefer `fsp.copyFile` over streaming when just copying.
15. `highWaterMark` is a hint, not a hard cap.
16. For the Node 22 web streams, remember a locked stream (with an active reader) cannot be used by another consumer.

---

## Quick Cheat Sheet

```js
// Buffer
Buffer.from('text');            Buffer.from(hex, 'hex');       Buffer.from(b64, 'base64');
Buffer.alloc(n);                Buffer.allocUnsafe(n);         Buffer.concat([a, b]);
buf.toString('utf8' | 'hex' | 'base64');
buf.subarray(s, e);             // view (shared)
buf.readUInt32BE(o);            buf.writeUInt16LE(v, o);
Buffer.byteLength(str);         Buffer.compare(a, b);          a.equals(b);

// Streams
import { pipeline } from 'node:stream/promises';
await pipeline(src, transform1, transform2, dest);
for await (const chunk of readable) {}
Readable.from(iterable);        // object mode by default
new Transform({ transform(chunk, enc, cb) { cb(null, out); } });
new Writable({ write(chunk, enc, cb) { cb(); } });
ws.write(x) === false  ->  await once(ws, 'drain');
readable.setEncoding('utf8');   readable.destroy();
await text(readable);  await json(readable);  await buffer(readable);
Readable.toWeb(r);  Readable.fromWeb(w);
```

| Question | Answer |
|---|---|
| Buffer vs string length | bytes vs UTF-16 units |
| Safe zero-filled buffer | `Buffer.alloc` |
| Copy vs view | `Buffer.from(b)` copies, `subarray` views |
| Stream types | Readable, Writable, Duplex, Transform (PassThrough) |
| Which connector | `pipeline` (not `pipe`) |
| Backpressure signal | `write()` returns false, wait for `drain` |
| Default highWaterMark | 64 KiB bytes (Node 22), 16 in object mode |
| Chunks spanning characters | `setEncoding` / `StringDecoder` |
| Chunk of any JS value | `objectMode: true` |
| Browser-compatible streams | web streams (`ReadableStream`...) |

---

## Practice Questions

**1. Why does `'héllo €'.length` differ from `Buffer.from('héllo €').length`?**

<details><summary>Answer</summary>

`string.length` counts UTF-16 code units (7), while the buffer length counts UTF-8 bytes (10): `é` takes 2 bytes and `€` takes 3. Use `Buffer.byteLength` for byte sizes such as `Content-Length`.
</details>

**2. Difference between `Buffer.alloc(10)` and `Buffer.allocUnsafe(10)`?**

<details><summary>Answer</summary>

`alloc` returns zero-filled memory (safe). `allocUnsafe` skips zeroing, so it is faster but may contain leftovers from previously freed memory; use it only if you immediately overwrite every byte.
</details>

**3. What happens to the original buffer when you modify a `subarray`?**

<details><summary>Answer</summary>

It changes too, because `subarray` (and `slice`) returns a view over the same memory. Use `Buffer.from(sub)` for a copy.
</details>

**4. Why can `chunk.toString()` on each data event corrupt text?**

<details><summary>Answer</summary>

A multibyte UTF-8 character can be split across two chunks, yielding replacement characters. Use `stream.setEncoding('utf8')` or `StringDecoder`, or concatenate all chunks before decoding.
</details>

**5. What are the four stream types and one example of each?**

<details><summary>Answer</summary>

Readable (`fs.createReadStream`), Writable (`fs.createWriteStream`), Duplex (TCP socket), Transform (`zlib.createGzip()`); PassThrough is a no-op Transform.
</details>

**6. Why prefer `pipeline` over `pipe`?**

<details><summary>Answer</summary>

`pipe` does not propagate errors or destroy the other streams when one fails, leaking resources and requiring a handler on every stream. `pipeline` forwards errors, cleans up all streams, supports generators and `AbortSignal`, and has a promise version.
</details>

**7. Explain backpressure and how `write()` participates.**

<details><summary>Answer</summary>

When a consumer is slower than the producer, data accumulates in memory. `write()` returns `false` once the internal buffer exceeds `highWaterMark`; the producer should stop until the `drain` event. `pipe`, `pipeline` and `for await` handle this automatically.
</details>

**8. What does objectMode change?**

<details><summary>Answer</summary>

Chunks can be any JavaScript value (except `null`) instead of Buffers or strings, and `highWaterMark` counts objects (default 16) instead of bytes.
</details>

**9. How do you correctly handle a custom Transform that must emit leftover data at the end?**

<details><summary>Answer</summary>

Implement `flush(callback)` (or `_flush`), which runs after the last chunk is processed; push any remaining data there and then call `callback()`. A line splitter uses it to emit the final line that lacks a trailing newline.
</details>

**10. How would you stream a large file to an HTTP client safely?**

<details><summary>Answer</summary>

Set headers (including `Content-Length` from `stat`), then `pipeline(fs.createReadStream(file), res, cb)` so that backpressure is honored and the file stream is destroyed if the client disconnects; handle `ENOENT` before writing the head, and support `Range` with `{ start, end }` options for seeking.
</details>
