# Command-Line Interface (CLI) Reference

The `templar` executable provides project generation, runtime servers, database migrations, configuration inspection, and deployment tools.

---

## Command Overview

| Command | Description | Example |
| :--- | :--- | :--- |
| `templar create <name>` | Generate a new project workspace from the skeleton | `templar create my-site` |
| `templar new <name>` | Alias for `templar create` | `templar new my-site` |
| `templar run` | Start the development or production server | `templar run --port 8080` |
| `templar routes` | Display table of all registered and discovered routes | `templar routes` |
| `templar config <action>` | Inspect, update, or activate configuration profiles | `templar config activate prod` |
| `templar migrate <action>` | Manage database migrations (status, run, rollback, create) | `templar migrate run` |
| `templar marketplace <action>` | Pack, publish, or install Marketplace packages | `templar marketplace install widgets` |
| `templar studio` | Launch the browser-based project inspector | `templar studio` |
| `templar preview <template>` | Render a template directly in the terminal | `templar preview index` |
| `templar shell` | Launch an interactive Python REPL in the terminal | `templar shell` |
| `templar deploy` | Automated deployment via Docker or SSH providers | `templar deploy --provider docker` |
| `templar install-completion` | Install shell autocompletion for Bash, zsh, Fish, PowerShell | `templar install-completion --shell zsh` |
| `templar help [cmd]` | Display detailed help for a specific command | `templar help migrate` |

See the [Templar Studio guide](STUDIO.md) for its pages, current limitations,
network binding, and data-safety notes.

---

## 1. Project Creation & Execution

### `templar create <project_name>`
Scaffolds a new project directory with templates, themes, static assets, configuration, and `app.py`.

```bash
templar create my-blog
cd my-blog
```

### `templar run [options]`
Starts the HTTP server.

**Options:**
- `--host <ip>`: Bind IP address (default: from config)
- `--port <int>`: Bind port number (defaults to the active profile; the generated dev profile uses `8000`)
- `--prod`: Select the `prod` configuration profile for this run; debug behavior follows that profile
- `--theme <name>`: Override the active profile's theme with a theme available in the configured themes directory

```bash
# Run locally on custom port
templar run --port 3000

# Run in production mode using the configured production profile
templar run --prod
```

Configure the production profile for direct TLS or a loopback-bound
TLS-terminating proxy before running this command; do not expose a plaintext
production bind.

---

## 2. Route Inspection

### `templar routes`
Scans the `templates/` folder and `app.py` router definitions, displaying each route pattern, its target template, whether it is the default route, and whether the template exists.

```bash
templar routes
```

---

## 3. Configuration Management

### `templar config show [env]`
Displays configuration for active or specified environment. Sensitive secrets are masked as `[REDACTED]` by default.

```bash
# Show active profile
templar config show active

# Reveal secret values (trusted terminal only)
templar config show active --show-secrets

# Show specific environment
templar config show prod
```

### `templar config activate <env>`
Changes the `active` environment profile in `templar.config.yml`.

```bash
templar config activate prod
```

### `templar config set <key> <val> [--env <env>]`
Updates a configuration key in `templar.config.yml` atomically.

```bash
templar config set port 8080 --env prod
templar config set debug false --env dev
```

---

## 4. Database Migrations

### `templar migrate status`
Lists all applied and pending schema migrations.

```bash
templar migrate status
```

### `templar migrate create <name> [--type <type>]`
Creates a new migration file in the configured `migrations_dir` (default:
`migrations/` in the project root).

```bash
templar migrate create add_users_table --type create_table
```

### `templar migrate run`
Executes one pending migration by default. Use `--step N` to execute up to
`N` pending migrations in chronological order.

```bash
templar migrate run --step 10
```

### `templar migrate rollback [--step <int>]`
Rolls back the latest migration batch by default. `--step N` rolls back that
batch and the preceding `N - 1` batches.

```bash
templar migrate rollback --step 1
```

### `templar migrate user-schema [--model <path>]`
Applies compatibility updates and indexes to user tables.

```bash
templar migrate user-schema
```

---

## 5. Interactive Shell

### `templar shell`
Launches an interactive Python shell with `renderer`, `router`, `config`,
`templates_directory`, `themes_directory`, and `static_directory` available.
It does not load a database connection or `User` models automatically.

```bash
templar shell
```

---

## 6. Marketplace Packages

Templar publishes and installs packages through its built-in marketplace
API. The CLI has the marketplace API URL built in
(`http://127.0.0.1:8080/api`), so no marketplace URL setting is required in
`templar.config.yml`. Package sources are directories containing
`manifest.json` and the files to install.
The manifest must declare a `type`: `template`, `utility`, `theme`, or
`component`. Install keeps each downloaded release in the project's
`templar_packages/<name>/<version>/` cache, including its manifest, and also
copies the package files into the active project directory selected by type:
`templates/`, `utilities/`, `themes/`, or `components/`. The cache is for the
downloaded package copy; the type-specific directory is where the project uses
the files. For example, `templar run` discovers `*.templar.py` templates as
routes, Templar loads the configured theme from `themes/`, and components and
utilities can be imported and used by application code. Place package files
relative to the destination (for example, put `dark.templar.py` at the package
root for a theme package), not inside a repeated `themes/` or other destination
folder.

```bash
templar marketplace pack ./my-package ./dist/my-package.json
templar marketplace publish ./dist/my-package.json
```

Install a package and its dependencies with:

```bash
templar marketplace install my-package --version 1.0.0
```

Publishing requires a marketplace account. The CLI prompts for your username
and password for each publish and does not save the password. Ownership and
release immutability are registry-side policies; this client does not enforce
them. The Templar
package supplies the registry endpoint internally; application users do not
need to configure a marketplace URL. Hosted registries use HTTPS;
localhost development registries may use HTTP.
To use a different hosted registry, set `TEMPLAR_MARKETPLACE_API_URL` in the
environment to its HTTPS API base URL; this is an environment override, not a
project YAML setting.

The Templar package does not scan releases itself. For remote packages, the
CLI relies on scan metadata from the registry and refuses a download unless
the registry reports a clean result; it reports the scan engine, timestamp,
and static-review findings. Locally cached packages without a configured
remote have no remote scan report to verify. Confirm the scanning policy with
the registry provider. Malware detection and static checks are not a guarantee
that package code is safe.

### Marketplace command list

| Command | Purpose |
| :--- | :--- |
| `templar marketplace pack SRC_DIR OUTPUT` | Build an artifact from a package directory. |
| `templar marketplace publish PKG_FILE [--username USER]` | Sign in and publish an artifact to the built-in registry. |
| `templar marketplace install NAME` | Install a package and its dependencies into directories selected by manifest type. |

Use `templar marketplace <command> --help` for command options. The previous
hyphenated spellings, such as `templar marketplace-install`, remain supported
as aliases.
