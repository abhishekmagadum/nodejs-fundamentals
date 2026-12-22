# nodejs-fundamentals

Concise Node.js fundamentals notes with important interview questions and answers.

## 1. What Is Node.js?

Node.js is a JavaScript runtime built on Chrome's V8 engine. It is primarily used for server-side applications, command-line tools, APIs, real-time systems, and microservices.

Key features:

- **Asynchronous and event-driven**
- **Non-blocking I/O**
- **Single JavaScript thread** for application code
- **Cross-platform**
- Uses an **event loop** for scheduling asynchronous work
- Includes a rich standard library
- Uses npm for package management

```js
const http = require("node:http");

const server = http.createServer((request, response) => {
  response.writeHead(200, { "Content-Type": "text/plain" });
  response.end("Hello from Node.js");
});

server.listen(3000, () => {
  console.log("Server running on http://localhost:3000");
});
```

## 2. Node.js Architecture

```text
JavaScript application
        |
Node.js JavaScript APIs
        |
libuv -------- V8 JavaScript engine
        |
Operating system / thread pool / networking
```

- **V8** parses and executes JavaScript.
- **libuv** provides the event loop and abstraction for asynchronous I/O.
- Native APIs allow JavaScript to interact with files, networking, processes, and operating-system services.

## 3. CommonJS and ES Modules

Node.js supports CommonJS and ECMAScript modules.

### CommonJS

```js
// math.js
function add(a, b) {
  return a + b;
}

module.exports = { add };

// app.js
const { add } = require("./math");
console.log(add(2, 3));
```

### ES Modules

Use `"type": "module"` in `package.json`, or use the `.mjs` extension.

```js
// math.mjs
export function add(a, b) {
  return a + b;
}

// app.mjs
import { add } from "./math.mjs";
console.log(add(2, 3));
```

Important differences:

- CommonJS is loaded synchronously and uses `require`.
- ES modules use `import`/`export` and are statically analyzable.
- ES modules have top-level `await`.

## 4. Module System

Common built-in modules include:

```js
const fs = require("node:fs");
const path = require("node:path");
const http = require("node:http");
const os = require("node:os");
const events = require("node:events");
const crypto = require("node:crypto");
```

Prefer the `node:` prefix for core modules.

Node.js also supports local modules, npm packages, core modules, JSON modules, and native addons.

## 5. Callbacks

Callbacks are functions passed to another function and executed later.

```js
fs.readFile("input.txt", "utf8", (error, data) => {
  if (error) {
    console.error(error);
    return;
  }

  console.log(data);
});
```

Node.js callbacks normally follow an error-first convention:

```js
callback(error, result);
```

Avoid deeply nested callbacks; prefer promises or `async`/`await`.

## 6. Promises and Async/Await

```js
const fs = require("node:fs/promises");

async function readFile() {
  try {
    const data = await fs.readFile("input.txt", "utf8");
    console.log(data);
  } catch (error) {
    console.error("Could not read file:", error.message);
  }
}

readFile();
```

Run independent promises concurrently:

```js
const [users, posts] = await Promise.all([
  fetchUsers(),
  fetchPosts()
]);
```

Do not use `Promise.all()` if only one result is needed or failures should be handled independently.

## 7. Event Loop

The event loop schedules callback execution. JavaScript application code runs on the main thread, while libuv and the operating system handle asynchronous tasks.

Typical event-loop phases:

1. Timers (`setTimeout`, `setInterval`)
2. Pending callbacks
3. Idle and prepare
4. Poll
5. Check (`setImmediate`)
6. Close callbacks

Important points:

- Never perform CPU-heavy work on the main thread.
- `process.nextTick()` runs before the next event-loop phase.
- Promise callbacks run in a microtask queue.
- Blocking the event loop prevents the server from handling requests.

```js
console.log("1");

process.nextTick(() => console.log("2"));

Promise.resolve().then(() => console.log("3"));

setTimeout(() => console.log("4"), 0);

console.log("5");
// Output: 1, 5, 2, 3, 4
```

## 8. File System

Use the promises API for modern asynchronous code.

```js
const fs = require("node:fs/promises");

await fs.writeFile("notes.txt", "Hello");
const text = await fs.readFile("notes.txt", "utf8");
await fs.unlink("notes.txt");
```

Avoid `fs.readFileSync()` and `fs.writeFileSync()` in production servers because they block the event loop.

## 9. Path Module

```js
const path = require("node:path");

path.join("/users", "john", "profile.txt");
// /users/john/profile.txt

path.resolve("src", "index.js");
// Absolute path based on the current working directory
```

Use `path.join()` or `path.resolve()` instead of manually concatenating paths.

## 10. HTTP Server

```js
const http = require("node:http");

const server = http.createServer(async (request, response) => {
  if (request.method === "GET" && request.url === "/health") {
    response.writeHead(200, { "Content-Type": "application/json" });
    response.end(JSON.stringify({ status: "ok" }));
    return;
  }

  response.writeHead(404, { "Content-Type": "application/json" });
  response.end(JSON.stringify({ error: "Not found" }));
});

server.listen(3000);
```

For complex applications, Express or Fastify is commonly used:

```js
const express = require("express");
const app = express();

app.use(express.json());

app.get("/health", (request, response) => {
  response.json({ status: "ok" });
});

app.listen(3000);
```

## 11. Events and EventEmitter

```js
const { EventEmitter } = require("node:events");

const emitter = new EventEmitter();

emitter.on("message", (text) => {
  console.log(text);
});

emitter.emit("message", "Hello");
```

Common methods:

- `on()` or `addListener()` registers a listener.
- `once()` listens only once.
- `emit()` triggers an event.
- `removeListener()` removes a listener.

## 12. Streams

Streams process data incrementally instead of loading everything into memory.

Types of streams:

- **Readable**: produces data
- **Writable**: consumes data
- **Duplex**: both readable and writable
- **Transform**: modifies data while transferring it

```js
const fs = require("node:fs");
const { pipeline } = require("node:stream/promises");
const zlib = require("node:zlib");

await pipeline(
  fs.createReadStream("input.txt"),
  zlib.createGzip(),
  fs.createWriteStream("input.txt.gz")
);
```

Use `pipe()` or `pipeline()` for stream composition. `pipeline()` is preferred because it correctly propagates and cleans up errors.

## 13. Buffers

A Buffer is a fixed-size block of raw binary data.

```js
const buffer = Buffer.from("Hello", "utf8");

console.log(buffer);
console.log(buffer.toString("utf8"));
console.log(buffer.length);
```

Buffers are useful for files, network packets, images, encryption, and binary protocols.

## 14. Environment and Process

```js
const port = process.env.PORT || 3000;

console.log(process.pid);
console.log(process.platform);
console.log(process.cwd());
console.log(process.version);
```

Never commit secrets to source control. Load environment variables from a `.env` file or deployment platform.

## 15. npm and package.json

```bash
npm init -y
npm install express
npm install --save-dev nodemon
npm uninstall package-name
npm run test
npm run start
npm audit
```

- `dependencies`: needed in production
- `devDependencies`: needed for development and testing
- `package-lock.json`: locks dependency versions
- Semantic version format: `MAJOR.MINOR.PATCH`

## 16. Error Handling

Handle synchronous and asynchronous errors explicitly.

```js
async function getData() {
  try {
    return await fetchFromDatabase();
  } catch (error) {
    console.error(error);
    throw error;
  }
}

process.on("uncaughtException", (error) => {
  console.error("Uncaught exception:", error);
  process.exit(1);
});

process.on("unhandledRejection", (reason) => {
  console.error("Unhandled rejection:", reason);
  process.exit(1);
});
```

The uncaught exception/rejection handlers are safety nets, not replacements for correct `try/catch` and promise error handling.

## 17. Middleware

Middleware is a function that runs in the request/response lifecycle.

Typical middleware responsibilities:

- Logging
- Authentication
- Authorization
- Parsing request bodies
- Validation
- Error handling
- CORS

```js
app.use((request, response, next) => {
  console.log(`${request.method} ${request.url}`);
  next();
});
```

## 18. REST API Basics

Common HTTP methods:

| Method | Purpose |
| --- | --- |
| GET | Retrieve a resource |
| POST | Create a resource |
| PUT | Replace a resource |
| PATCH | Update part of a resource |
| DELETE | Remove a resource |

Common status codes:

| Code | Meaning |
| --- | --- |
| 200 | OK |
| 201 | Created |
| 204 | No content |
| 400 | Bad request |
| 401 | Unauthenticated |
| 403 | Forbidden |
| 404 | Not found |
| 409 | Conflict |
| 500 | Internal server error |

## 19. Scaling and Clustering

A Node.js process uses one main JavaScript thread. The `cluster` module can run one worker per CPU core.

```js
const cluster = require("node:cluster");
const os = require("node:os");

if (cluster.isPrimary) {
  for (let i = 0; i < os.availableParallelism(); i++) {
    cluster.fork();
  }

  cluster.on("exit", (worker) => {
    console.log(`Worker ${worker.process.pid} exited`);
    cluster.fork();
  });
} else {
  startServer();
}
```

Other scaling options include PM2, containers, orchestration, load balancers, worker queues, and multiple replicas.

## 20. Security Basics

- Validate and sanitize user input.
- Use parameterized database queries.
- Hash passwords with bcrypt or Argon2.
- Store secrets in environment variables or a secret manager.
- Set secure HTTP headers.
- Enable CORS only for trusted origins.
- Protect against brute-force attacks and abuse.
- Use HTTPS.
- Update dependencies regularly.
- Never place secrets in client-side code.
- Limit request body size and implement rate limiting.

## 21. Testing

```js
const test = require("node:test");
const assert = require("node:assert/strict");

test("adds two numbers", () => {
  assert.equal(2 + 3, 5);
});
```

Run tests with:

```bash
node --test
```

Testing levels include unit tests, integration tests, API tests, end-to-end tests, and load tests.

---

# Important Interview Questions and Answers

### 1. What is Node.js?

Node.js is an asynchronous, event-driven JavaScript runtime built on V8. It is commonly used to build APIs, web applications, real-time systems, and command-line tools.

### 2. Is Node.js single-threaded?

JavaScript application code normally runs on the main event-loop thread. Node.js internally uses libuv and a thread pool for operations such as file I/O, DNS operations, and cryptography. CPU-heavy work can use worker threads or separate processes.

### 3. What is the event loop?

The event loop continuously schedules and executes asynchronous callbacks. It allows a single JavaScript thread to coordinate many I/O operations without blocking.

### 4. What is libuv?

libuv is the C library that provides Node.js with an event loop, asynchronous I/O, thread pools, networking support, and cross-platform abstractions.

### 5. What is non-blocking I/O?

Non-blocking I/O starts an operation and returns control to the application immediately. A callback, promise, or event informs the application when the operation is complete.

### 6. What is the difference between blocking and non-blocking code?

Blocking code waits for an operation to finish before continuing. Non-blocking code schedules the operation and continues executing; it later handles the result through callbacks, promises, or events.

### 7. What is callback hell?

Callback hell occurs when many asynchronous callbacks are nested and become difficult to read, test, and maintain. Promises and `async`/`await` reduce nesting.

### 8. What is callback-based error handling?

In Node.js convention, callbacks usually receive an error as the first argument:

```js
callback(error, result);
```

### 9. What is the difference between promises and async/await?

Promises represent eventual completion or failure of an asynchronous operation. `async`/`await` is syntax that makes promise-based code easier to read and resembles synchronous control flow.

### 10. What is `process.nextTick()`?

`process.nextTick()` queues a callback in the next-tick queue, which Node.js processes before continuing to the next event-loop phase.

### 11. What is `setImmediate()`?

`setImmediate()` schedules a callback to run during the check phase of the event loop.

### 12. What is the difference between `setImmediate()` and `setTimeout(..., 0)`?

Their order can vary depending on the execution context. Timers execute in the timers phase, while `setImmediate()` executes in the check phase. Inside an I/O callback, `setImmediate()` often runs before a zero-delay timer.

### 13. What is CommonJS?

CommonJS is Node.js's traditional module system. It uses `require()` and `module.exports` or `exports`.

### 14. What is the difference between CommonJS and ES modules?

CommonJS is synchronous, runtime-based, and uses `require()`. ES modules are statically analyzed, use `import`/`export`, and support features such as top-level `await`.

### 15. What is middleware?

Middleware is code that processes requests before or after route handlers. In Express, middleware receives `request`, `response`, and `next`.

### 16. What are streams?

Streams let Node.js process continuous data in chunks instead of loading the entire dataset into memory.

### 17. What is a Buffer?

A Buffer is a fixed-size memory view for handling binary data. It can contain bytes read from files or received over networks.

### 18. What is the difference between `__dirname` and `process.cwd()`?

In CommonJS, `__dirname` is the absolute directory containing the current module. `process.cwd()` is the directory from which the Node.js process was started.

### 19. How does Node.js handle errors in asynchronous code?

Callbacks use error-first arguments, promises use rejection and `catch()`, and `async`/`await` commonly uses `try/catch`. Uncaught exceptions and unhandled rejections should be logged and usually terminate the process safely.

### 20. What are the most important HTTP methods?

GET, POST, PUT, PATCH, and DELETE. GET retrieves data, POST creates data, PUT replaces data, PATCH partially updates data, and DELETE removes data.

### 21. What is CORS?

CORS is a browser security mechanism that controls whether a web page may access a resource from another origin. The server declares allowed origins and methods using HTTP headers.

### 22. What is clustering?

Clustering allows a Node.js application to create multiple worker processes, usually one per CPU core. This lets the application serve concurrent work and continue if a worker crashes.

### 23. How can you improve Node.js performance?

- Avoid blocking operations
- Reuse database connections
- Use caching
- Use streams for large data
- Compress responses when appropriate
- Use worker threads for CPU-heavy tasks
- Scale with clusters or replicas
- Profile and optimize bottlenecks
- Avoid memory leaks

### 24. What is a memory leak in Node.js?

A memory leak occurs when allocated memory remains referenced and cannot be reclaimed by garbage collection. Common causes include global collections, stale event listeners, timers, caches, and closures.

### 25. What is `worker_threads`?

The `worker_threads` module runs JavaScript in worker threads for CPU-intensive work that should not block the main event loop.

```js
const { Worker } = require("node:worker_threads");

const worker = new Worker("./heavy-task.js");

worker.on("message", (result) => {
  console.log(result);
});

worker.on("error", console.error);
```

### 26. What is the difference between authentication and authorization?

Authentication verifies identity. Authorization verifies whether the authenticated identity has permission to perform an action or access a resource.

### 27. How should passwords be stored?

Passwords should be hashed using a strong password-hashing algorithm such as Argon2 or bcrypt. Never store plaintext passwords or use a general-purpose fast hash such as MD5 or SHA-256 alone.

### 28. What is dependency injection?

Dependency injection provides an object or function's dependencies from outside instead of creating them internally. It improves testing, modularity, and reusability.

### 29. What is npm?

npm is the Node.js package manager and registry. It manages packages, dependencies, scripts, and package metadata.

### 30. What is `package-lock.json`?

It records the exact dependency tree and versions installed for an application. It helps create reproducible installations.

### 31. How do you handle environment variables?

Read them with `process.env` and provide fallback values or fail fast for missing required variables.

```js
const port = Number(process.env.PORT) || 3000;
const databaseUrl = process.env.DATABASE_URL;

if (!databaseUrl) {
  throw new Error("DATABASE_URL is required");
}
```

### 32. What is the difference between `PUT` and `PATCH`?

PUT replaces a resource or is defined as a complete representation replacement. PATCH applies partial modifications to a resource.

### 33. What is idempotency?

An operation is idempotent when repeating it has the same final result as performing it once. GET, PUT, and DELETE are generally designed to be idempotent.

### 34. What is a circular dependency?

A circular dependency occurs when module A depends on B and module B depends on A. Circular references can produce partially initialized exports, especially in CommonJS, so module structure should be simplified or dependencies inverted.

### 35. How do you prevent SQL injection?

Use parameterized queries or an ORM. Never concatenate untrusted input directly into SQL.

```js
await database.query(
  "SELECT * FROM users WHERE email = $1",
  [email]
);
```

### 36. What should happen when an HTTP server cannot handle a request?

The server should log the error, avoid exposing sensitive details, return an appropriate status code, and use centralized error middleware where possible.

### 37. What is graceful shutdown?

Graceful shutdown stops accepting new work, closes existing resources, and lets active tasks finish before terminating the process.

```js
process.on("SIGTERM", () => {
  server.close(() => {
    console.log("Server closed");
  });
});
```

### 38. What is backpressure in streams?

Backpressure occurs when a data source produces faster than the destination consumes. Writable streams signal this with a return value or `drain` event, and `pipeline()` helps manage flow control.

### 39. What is the difference between `fork()` and `spawn()`?

Both create child processes. `fork()` is optimized for Node.js processes and supports an IPC channel. `spawn()` starts external commands and is more general.

### 40. What is a microtask?

A microtask is a short asynchronous task queued by promises or `queueMicrotask()`. Microtasks run after the current JavaScript task and before the event loop moves to the next phase.
