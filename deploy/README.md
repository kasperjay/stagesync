# Private Docker deployment

Deploy the current concert-screening and approval workflow behind an authenticated
nginx gateway. The app is not published directly; nginx binds only to loopback.
Use an existing private HTTPS reverse proxy or Tailscale Serve, never Funnel.
The web UI does not launch the watcher daemon or automatic uploads.

## Runtime layout

Keep the checkout in a source directory with its parent holding private runtime
files, outside Git:

- state/ — local writable SQLite database and credentials/ (UID/GID 1000)
- cache/ — writable video and derived-media cache (or set STAGESYNC_CACHE_DIR to a
  separately mounted private NAS directory in deploy/.env; verify the mount and permissions)
- runtime.env — mode 0600, optional provider API keys / OAuth settings
- gateway.htpasswd — generated local-only nginx HTTP Basic Auth file

The gateway requires Basic Auth on every route, and HTTPS must terminate at the
private reverse proxy. Provision the above directories and auth file before
starting the stack. Run Docker Compose with deploy/compose.yml from the checkout.
The app uses private YouTube visibility as the default and does not auto-publish.
Authenticate Google Drive and YouTube separately using the documented CLI OAuth
flow; provider credentials, existing catalogs and media are not included.

## Checks and rollback

Confirm the app container reports healthy, the gateway denies anonymous and
incorrect credentials, the authenticated root/status/workflow endpoints respond,
and the private HTTPS route works without changing any public routes. Verify
the persistent database and writable cache; exercise real import/review/publish
separately. Keep consistent SQLite backups (including live WAL state via online
SQLite backup), credentials in a protected recovery store, and a restore test.
To roll back, remove only this service's private reverse-proxy route and stop
this Compose project; preserve state and cache. Never use down -v to reset data.

The deployment was verified with 224 isolated unit/integration/frontend tests;
Node is required for the frontend test suite. No real provider calls, media
imports or uploads were part of that test.
