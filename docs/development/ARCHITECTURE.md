# Engine Architecture & Subsystems

This document explains the internal architecture of the Templar framework for core contributors and subsystem maintainers.

---

## 1. System Overview

```text
                  Incoming HTTP Request
                            │
                            ▼
                  ┌───────────────────┐
                  │   TemplarServer   │ (Threaded HTTPServer)
                  └─────────┬─────────┘
                            │
                 Middleware Lifecycle Pipeline
          (Session, Csrf, Auth)
                            │
                            ▼
                  ┌───────────────────┐
                  │      Router       │
                  └─────────┬─────────┘
                            │
              Route Resolution & Parameter Extraction
                            │
                            ▼
                  ┌───────────────────┐
                  │     Renderer      │
                  └─────────┬─────────┘
                            │
              Template Execution & Element Tree
                            │
                            ▼
                  ┌───────────────────┐
                  │    HTML Output    │
                  └───────────────────┘
```

---

## 2. Core Subsystems

### `TemplarServer.py`
The HTTP engine is built on Python's `ThreadingHTTPServer`. It handles socket binding, TLS negotiation, request body parsing, streaming, and connection keep-alive.
- **Thread Safety:** Request-scoped database bindings and render state use context-local state; server-specific resources are owned per server.
- **Strict Framing:** Rejects all `Transfer-Encoding` request headers and conflicting `Content-Length` values, and rejects ambiguous duplicate `Host` headers.

### `Router.py`
Stores explicit route patterns and matches named parameters for routes
registered with `router.add()`. The `templar run` and `templar routes`
commands discover `*.templar.py` files and register their literal paths before
merging routes from `app.py`.

### `Renderer.py`
Loads and executes the `render(**kwargs)` function exported by page templates. Coordinates element serialization into valid, indented HTML and injects dynamic theme styles, CSS assets, and JavaScript bundles.

### `db/` Subsystem
- **`Database.py`:** Thread-safe facade serializing access to one provider connection, with transaction blocks (`with db.transaction():`) and named migration locks (`with db.migration_lock("migration_name"):`).
- **`Models.py` & `ModelMeta.py`:** Active Record ORM base class with dynamic query builder chaining (`Model.objects().filter().first()`).
- **`migrations/`:** Schema version runner tracking applied migrations in `_templar_migrations`.

### `auth/` Subsystem
- **`User.py`:** Core user model with identity validation, JSON-encoded roles and permissions, and password hash isolation.
- **`PasswordManager`:** Secure hashing and verification routines.
- **`Session.py`:** Server-side session storage referenced by a signed cookie, with TTL expiry.

### `cache/` Subsystem
Unified cache interface (`CacheManager`, `CacheProvider`) supporting `MemoryCache`, `FileCache`, `RedisCache`, and `NullCache` with key namespacing.
