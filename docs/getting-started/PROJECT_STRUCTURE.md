# Project Structure

When you initialize a project using `templar create <name>`, Templar generates a clean, modular workspace. The layout below includes runtime-created directories as well as scaffolded files.

```text
my-app/
├── app.py                   # Main application entry point & server setup
├── templar.config.yml       # Multi-environment configuration file
├── requirements.txt         # Project Python dependencies
├── .env.example             # Template for local environment secrets
│
├── templates/               # Page templates (*.templar.py)
│   ├── index.templar.py     # Home page route (/)
│   └── about.templar.py     # About page route (/about)
│
├── static/                  # Static assets served at /static/
│   ├── css/                 # Custom CSS stylesheets
│   ├── js/                  # Client-side JavaScript scripts
│   └── images/              # Images, icons, and media files
│
├── themes/                  # UI theme definitions
│   ├── light.templar.py     # Light mode theme colors & styling
│   └── dark.templar.py      # Dark mode theme colors & styling
│
├── components/              # Reusable application and UI components
├── utilities/               # Reusable project helper modules
├── forms/                   # Form schemas and validation classes (optional)
├── models/                  # Active Record database models (optional)
├── data/                    # Created as needed for the local SQLite database
├── migrations/              # Version-controlled database migrations
│
└── logs/                    # Created as needed for server runtime and error logs
```

---

## Key Files & Directories

### 1. `app.py`
The primary entry point. Initializes configuration, configures optional explicit routes, binds custom middleware or user loaders, and starts the `TemplarServer`.

```python
from templar.Config import Config
from templar.Router import Router
from templar.Renderer import Renderer
from templar.TemplarServer import TemplarServer
from templar.cli.CliOutput import CliOutput
from pathlib import Path

config = Config()
active = config.get_active_config()
project_root = Path.cwd()
templates_dir = Path(active.get("templates_dir", project_root / "templates")).resolve()
themes_dir = Path(active.get("themes_dir", project_root / "themes")).resolve()
static_dir = Path(active.get("static_dir", project_root / "static")).resolve()
router = Router(config)
router.add("/", "index")
router.add("/about", "about")
renderer = Renderer(config, templates_dir, themes_dir, static_dir)

server = TemplarServer(
    config=config,
    output=CliOutput(),
    router=router,
    renderer=renderer,
    templates_dir=templates_dir,
    themes_dir=themes_dir,
    static_dir=static_dir,
)

if __name__ == "__main__":
    server.start()
```

### 2. `templar.config.yml`
Declarative multi-environment configuration file defining server parameters, database connections, caching backends, security flags, and session settings for `dev`, `prod`, and `test` environments.

### 3. `templates/`
Directory containing page templates (`*.templar.py`). `templar run` discovers
these files and registers literal URL routes based on their relative paths.
Dynamic path parameters require explicit routes registered through `Router` in
`app.py`.

### 4. `static/`
Contains public static files such as images, stylesheets, fonts, and scripts. Files in this directory are served directly under the `/static/` URL prefix.

### 5. `themes/`
Contains theme definitions (`light.templar.py`, `dark.templar.py`) providing cohesive design tokens, palette variables, and element styling.

### 6. `data/` & `migrations/`
The generated project config stores its local SQLite database at
`data/app.db`. Timestamped migration files are created in the configured
`migrations_dir`, which defaults to the project-root `migrations/` directory.

### Marketplace package installation
`templar marketplace install` keeps a downloaded copy of each package version
in the project's local `templar_packages/<name>/<version>/` cache, including
its `manifest.json`. It also copies the package files into the matching active
project directory based on the manifest's `type`:

| Type | Project directory | How the project uses it |
| :--- | :--- | :--- |
| `template` | `templates/` | `templar run` discovers `*.templar.py` files here and maps them to routes. |
| `theme` | `themes/` | Templar loads the theme selected in project configuration. |
| `component` | `components/` | Import and use the component from application or template code. |
| `utility` | `utilities/` | Import and use the helper from application code. |

Package file paths are relative to the selected destination directory; do not
repeat the destination directory name inside the package. The cache is a local
package/version copy, while the type-specific project directories contain the
files the application uses.
