# Middleware Pipeline Guide

Middleware provides request and response hooks for session handling, authentication, CSRF validation, and custom request processing.

---

## 1. Middleware Lifecycle

Every incoming HTTP request passes through registered before-request hooks
before reaching the template `render()` function. Registered after-request
hooks run when the response is ready.

```text
Incoming Request
   │
   ▼
┌─────────────────────────────────┐
│ SessionMiddleware               │
│ CsrfMiddleware                  │
│ AuthMiddleware                  │
│ Custom Application Hooks       │
└─────────────────────────────────┘
   │
   ▼
Page Template render()
   │
   ▼
Response Processing (after_request)
   │
   ▼
Client Response
```

---

## 2. Built-in Middleware

Templar comes pre-configured with essential security and state middleware:

- **`SessionMiddleware`:** Manages signed session cookies and server-side session data, restoring session dictionaries onto `request.session`.
- **`CsrfMiddleware`:** Generates and verifies session-bound CSRF tokens for `POST` requests.
- **`AuthMiddleware`:** Validates session credentials, loads active user identity, and attaches `request.user`.

---

## 3. Writing Custom Middleware

Register callback functions on the server's `middleware` manager. Before hooks
receive a `TemplarContext`; after hooks receive the context and response body.

```python
# app.py
import time
from templar.Config import Config
from templar.TemplarServer import TemplarServer
from templar.cli.CliOutput import CliOutput
from rich.console import Console

def start_timer(ctx):
    ctx.middleware_started_at = time.perf_counter()

def add_timing_header(ctx, response_body):
    started_at = getattr(ctx, "middleware_started_at", None)
    if started_at is None:
        return
    elapsed_ms = (time.perf_counter() - started_at) * 1000
    ctx.set_header("X-Request-Duration-Ms", f"{elapsed_ms:.2f}")

server = TemplarServer(config=Config(), output=CliOutput(Console()))
server.middleware.add_before(start_timer)
server.middleware.add_after(add_timing_header)

if __name__ == "__main__":
    server.start()
```

Before hooks can return a non-`None` value to short-circuit request handling.
Hook exceptions are logged and propagated to the HTTP boundary.
