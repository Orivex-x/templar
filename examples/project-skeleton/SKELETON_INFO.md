# Templar Project Skeleton

This is a reference project showing a Templar application structure. It is
not the source used by `templar create`; that command copies the packaged
skeleton from `src/templar/skeleton/`.

## What is This?

Use this example to understand common project files and directories. New
projects created with `templar create` use the packaged skeleton, which includes:

- Proper directory structure
- Configuration files
- Sample templates
- Example code
- Documentation

## Directory Structure

```
skeleton/
├── app.py                   # Main application entry point
├── requirements.txt         # Python dependencies
├── .env.example            # Environment variables template
├── .gitignore              # Git ignore rules
├── templar.config.yml      # Templar configuration
├── README.md               # Project documentation
├── templates/              # Page templates
│   ├── index.templar.py    # Home page
│   └── about.templar.py    # About page
├── themes/                 # Theme definitions
│   ├── light.templar.py    # Light theme
│   └── dark.templar.py     # Dark theme
├── migrations/             # Database migrations
│   └── example_migration.py
└── static/                 # Static assets (CSS, JS, images)
```

## Files

### app.py
Main application file with:
- Configuration loading
- Router setup
- Renderer initialization
- Server startup

### templar.config.yml
Configuration file for:
- Server settings (host, port, mode)
- Database connection
- Cache backend
- Session settings
- Logging configuration

### templates/
Page templates written in Python using Templar elements:
- `index.templar.py` - Home page with example components
- `about.templar.py` - About page example

### themes/
Theme files defining CSS and styling:
- `light.templar.py` - Light color theme
- `dark.templar.py` - Dark color theme

### migrations/
Example database migration file showing how to create migrations.

### static/
Placeholder for CSS, JavaScript, and image files.

## Creating a Project

Create a project with:
```bash
templar create my-project
```

The CLI copies `src/templar/skeleton/` from the installed Templar package.
Changes to this reference project do not alter the scaffold.

## Customizing the Skeleton

To modify what new projects look like:

1. **Update `app.py`** to change the default application code
2. **Modify `templar.config.yml`** to change default configuration
3. **Edit templates** in `templates/` to change default pages
4. **Update `requirements.txt`** to change default dependencies
5. **Modify `README.md`** to change project documentation

To change the scaffold, update the packaged skeleton at `src/templar/skeleton/`.

## Example: Adding Authentication

To make all new projects have authentication by default:

1. Add auth templates to `templates/auth/`
2. Update `app.py` to include auth routes
3. Add database migration for users table
4. Include models directory with User model
5. Update `README.md` with auth instructions

All new projects will then include these features automatically.

---

This reference project provides a runnable starting point. Review its
configuration, secrets, database settings, and deployment topology before
using it in production.
