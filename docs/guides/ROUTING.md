# Routing & URL Resolution Guide

Templar combines **file-based route registration** by `templar run` with
**explicit route configuration** in `app.py`.

---

## 1. File-Based Routing (Conventions)

Templar automatically maps `.templar.py` files in your `templates/` directory to URL paths:

| File Path | Mapped URL | Description |
| :--- | :--- | :--- |
| `templates/index.templar.py` | `/` | Root home page |
| `templates/about.templar.py` | `/about` | Static page |
| `templates/contact.templar.py` | `/contact` | Static page |
| `templates/blog/index.templar.py` | `/blog/index` | Nested page |
| `templates/blog/archive.templar.py` | `/blog/archive` | Sub-path route |

---

## 2. Explicit Route Registration

File-based routes are literal paths; dynamic URL parameters are registered
explicitly in `app.py` using the `Router`:

```python
from templar.Config import Config
from templar.Router import Router

config = Config()
router = Router(config)

# Map URLs to template names (relative to templates/)
router.add("/", "index")
router.add("/company/about-us", "about")
router.add("/articles/<slug>", "blog/article")
router.add("/users/<username>", "users/profile")
```

### Route Parameter Syntax in Explicit Routes
Parameters inside angle brackets `<name>` are extracted and passed to the
template as keyword arguments:
- `/posts/<id>` matches `/posts/42` -> `kwargs["id"] == "42"`
- `/shop/<category>/<item_id>` matches `/shop/electronics/99` ->
  `kwargs["category"] == "electronics"` and `kwargs["item_id"] == "99"`

---

## 3. Inspecting Registered Routes

Use the Templar CLI to list file-discovered and explicitly configured routes:

```bash
templar routes
```

The output includes each compiled route pattern, its target template, and
whether that template exists. Explicit route parameters appear as regular
expression groups in the pattern.

---

## 4. Redirects and Route Responses

Set the response status and `Location` header on the request context to issue a
redirect:

```python
from templar.core.elements.Main import Main
from templar.core.elements.Heading import Heading

def render(**kwargs):
    request = kwargs.get("request")
    user = kwargs.get("user")
    
    if not user:
        request.set_status(302)
        request.set_header("Location", "/login")
        
    return Main([Heading("Protected Dashboard")])
```
