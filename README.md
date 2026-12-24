# Multithreaded HTTP Server in C++ (thread pool + Lua scripting)

An HTTP/1.1 server in modern **C++** that serves static websites and **Lua-scripted endpoints backed by SQLite**, made concurrent with a custom **thread pool**.

## My contribution: concurrency

The networking layer started from a course framework; I made the server concurrent:

- **Thread pool** (`ThreadPool.hpp/.cpp`): fixed set of workers sized to `std::thread::hardware_concurrency()`, a task queue protected by a `std::mutex` and `std::condition_variable`, and a generic `enqueue()` that wraps any callable in a `std::packaged_task` and returns a `std::future` with its result.
- **Dedicated threads** for connection management and data transfer, while the main loop dispatches request handlers to the pool.
- **Non-blocking handler dispatch**: each connection's handler runs in the pool and is polled with `future.wait_for(0)`, so slow requests never block other clients.
- **Safe shutdown and timeouts**: shared connection state guarded by mutexes; idle connections are closed by timeout *unless* their handler is still running in the pool, avoiding use-after-free.
- **Lua worker thread**: Lua is not thread-safe, so all scripted endpoints are serialized through their own worker thread and task queue.

## Features

- Static file server with MIME type detection (`examples/static-website`)
- Lua routing API (`server.route("GET", "/hello", ...)`) with SQLite access (`examples/lua-server/main.lua`)
- Graceful stop with signal handling

## Build & run

1. Open the Visual Studio 2026 solutions in `network-library/projects` and `http-server/projects`.
2. Build and run `http-server`; it listens on port 80.
3. Open `http://localhost/` (static site) or `http://localhost/hello` (Lua endpoint).

> Base networking classes (sockets, HTTP parsing, Lua and SQLite bindings) © Ángel Rodríguez, provided for the Concurrent Programming course at UDIT.

---
Laura Gallego Fernández — [GitHub](https://github.com/penterrin) · [LinkedIn](https://es.linkedin.com/in/laura-gallego-fernandez)
