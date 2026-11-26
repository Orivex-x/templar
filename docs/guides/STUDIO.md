# Templar Studio

Templar Studio is a browser-based project inspector for the current Templar
workspace. It is useful during local development for checking configuration,
routes, request logs, and database state. It is not currently a general-purpose
project editor.

## Launch Studio

Run this command from the project directory:

```bash
templar studio
```

This is a separate command from `templar shell`: Studio opens a browser-based
project inspector, while `templar shell` opens an interactive Python REPL in
the terminal.

Studio starts a Templar server and prints its URL, normally
`http://127.0.0.1:8765/studio`. The port comes from `studio_port` in the active
configuration and defaults to `8765`. Studio uses the active configuration's
`host` setting for its network bind; the generated development configuration
uses `127.0.0.1`. Check this setting before launching Studio with another
environment, since a host such as `0.0.0.0` listens on all network interfaces.
Run Studio with the development profile. Its startup message currently uses
`http://` even when the active server configuration enables TLS, so do not rely
on that printed URL under a TLS-enabled profile. Stop the server with Ctrl+C.

Studio reads the project configuration and uses the `templates/`, `themes/`,
and `static/` directories relative to the current working directory.

## Pages

| Page | Current behavior |
| --- | --- |
| Overview | Shows the discovered route count. Its project-health diagnostics are not connected yet. |
| Config | Displays settings grouped by environment. Sensitive configuration keys are redacted by the configuration command. |
| Routes | Summarizes discovered routes, including default, dynamic, and missing-template routes, and shows template status. |
| Requests | Parses the configured request log and shows up to 80 recent application requests, responses, and errors. Studio, static-asset, and development-tool traffic is filtered out. |
| Templates | Placeholder: template inspection is not connected and no templates are shown. |
| Database | Connects to the configured database and shows table names, row counts, and a preview of columns. Its **Run migrations** button executes all pending migrations when clicked. Review the pending migrations before using it. |
| Project Doctor | Placeholder: project-health diagnostics are not connected. |

## Data and safety

Studio is intended for a trusted development environment. The database page
displays the configured database URI, and the Requests page may show
application request/response details and tracebacks from the configured log.
Treat the Studio URL and those logs as potentially sensitive. Do not expose
Studio to an untrusted network, and review pending schema changes before using
**Run migrations**.

The Config page uses the CLI configuration command's default redaction for
sensitive keys; it does not make other Studio pages or project data safe to
share.
