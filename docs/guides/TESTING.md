# Testing Guide

This guide covers testing practices and patterns for applications built with the Templar framework.

## Project Test Structure

A standard test structure for a Templar application:

```text
my-app/
├── app.py
├── templates/
│   ├── index.templar.py
│   └── user.templar.py
├── forms/
│   └── contact.py
├── models/
│   └── item.py
└── tests/
    ├── conftest.py              # Shared fixtures and setup
    ├── test_templates.py        # Template rendering tests
    ├── test_forms.py            # Form validation tests
    ├── test_routes.py           # Route resolution tests
    └── test_models.py           # Database model tests
```

---

## Testing Templates and Components

Templar templates export a `render()` function that returns UI elements (such as `Div`, `Heading`, or `Paragraph`). You can test templates directly by invoking `render()` with mock contexts or arguments:

```python
import importlib.util
from pathlib import Path

template_path = Path("templates/index.templar.py")
spec = importlib.util.spec_from_file_location("project_index", template_path)
module = importlib.util.module_from_spec(spec)
spec.loader.exec_module(module)

def test_index_template_renders():
    element = module.render()
    html = element.render()
    assert "Build better web apps." in html
```

---

## Testing Forms and Validation

Forms can be instantiated with dictionary payloads to verify field validation, constraints, and error messages:

```python
from templar.forms import Form, TextField, EmailField, Required, Length, Email

class ContactForm(Form):
    name = TextField(label="Name", required=True, validators=[Required(), Length(min=2)])
    email = EmailField(label="Email", required=True, validators=[Required(), Email()])

def test_contact_form_valid():
    form = ContactForm(data={"name": "Alice", "email": "alice@example.com"})
    assert form.validate() is True
    assert len(form.errors) == 0

def test_contact_form_invalid_email():
    form = ContactForm(data={"name": "Alice", "email": "not-an-email"})
    assert form.validate() is False
    assert "email" in form.errors
```

---

## Testing Routes and Resolution

Explicit routes and path parameter parsing can be verified using the `Router`:

```python
from templar.Config import Config
from templar.Router import Router

def test_route_resolution():
    config = Config()
    router = Router(config)
    router.add("/profile/<username>", "user_profile")

    route, params = router.match("/profile/johndoe")
    assert route == "user_profile.templar.py"
    assert params["username"] == "johndoe"
```

---

## Testing Database Models

Active record models and queries can be tested using an in-memory SQLite database or test database fixtures:

```python
import pytest
from templar.db import create_database, db
from templar.db.Models import Model

class User(Model):
    _table = "users"
    _fields = {
        "id": int,
        "username": str,
        "email": str,
    }

@pytest.fixture(autouse=True)
def setup_test_db(monkeypatch):
    database = create_database({"db_engine": "sqlite", "db_uri": ":memory:"})
    monkeypatch.setattr(db, "_default_database", database)
    yield
    database.close()

def test_user_creation_and_query():
    user = User(username="alice", email="alice@example.com")
    user.save()

    retrieved = User.objects().filter(username="alice").first()
    assert retrieved is not None
    assert retrieved.email == "alice@example.com"
```

---

## Running the Test Suite

Execute tests using `pytest` from your project root:

```bash
# Run all tests
pytest tests/ -v

# Run with coverage report
pytest tests/ --cov=. --cov-report=term-missing
```

---

## Continuous Integration (CI)

For automated testing in CI pipelines, projects can run `pytest` against pull requests and commits. Example GitHub Actions workflow (`.github/workflows/tests.yml`):

```yaml
name: Tests

on:
  push:
    branches: [ master, main ]
  pull_request:
    branches: [ master, main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"
          cache: "pip"

      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install pytest pytest-cov

      - name: Run pytest
        run: |
          pytest tests/ -v
```
