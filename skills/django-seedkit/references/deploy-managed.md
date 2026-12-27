# Deploy — Managed (Fly.io / Railway / Render)

Docs: <https://fly.io/docs/django/> · <https://docs.railway.com/> · <https://render.com/docs>

## Fly.io

### fly.toml

```toml
app = "{project_slug}"
primary_region = "iad"

[build]
  dockerfile = "Dockerfile"

[env]
  PORT = "8000"
  DJANGO_SETTINGS_MODULE = "config.settings.production"  # single file uses config.settings
  DJANGO_BEHIND_PROXY = "True"        # Fly's edge terminates TLS

# Required prod settings come from `fly secrets set` (below) — do NOT
# hardcode here:
#   DJANGO_SECRET_KEY        — generate with secrets.token_urlsafe
#   DJANGO_ALLOWED_HOSTS     — your fly.dev hostname + custom domain.
#                              Without it ALLOWED_HOSTS=[] and DEBUG=False
#                              return 400 for every request.
#   DJANGO_CSRF_TRUSTED_ORIGINS — https://<host> for each allowed host
#   DATABASE_URL             — auto-set by `fly mpg attach`
#   DJANGO_MAIL_HOST          — see references/email.md
#   SENTRY_DSN               — if error-reporting wired

[deploy]
  # `python` not `uv run`: the multi-stage Dockerfile's runtime stage
  # (python:3.X-slim-trixie) has no uv binary — only the venv at /opt/venv
  # with /opt/venv/bin on PATH per the Dockerfile, so `python` resolves there.
  release_command = "python manage.py migrate"

[[services]]
  internal_port = 8000
  protocol = "tcp"
  # With [processes] below, bind this service to the web process:
  #   processes = ["web"]

  [[services.ports]]
    port = 80
    handlers = ["http"]
    force_https = true

  [[services.ports]]
    port = 443
    handlers = ["tls", "http"]

  # Gate rollouts on readiness when health endpoints exist (references/healthcheck.md):
  [[services.http_checks]]
    interval = "15s"
    timeout  = "2s"
    path     = "/readyz"
    [services.http_checks.headers]
      Host = "example.com"
```

### Per-process env (multi-process apps)

`[env]` applies to every process in `[processes]`. To set a different `DJANGO_SETTINGS_MODULE` (or any other var) for one process — e.g. when `references/rest-bolt.md` is in scope and the `bolt` process needs `config.settings.bolt` — inline the var on the command line; Fly's command runner is a plain shell:

```toml
[processes]
  web    = "gunicorn config.wsgi --bind 0.0.0.0:8000"
  worker = "celery -A config worker -l info"
  bolt   = "env DJANGO_SETTINGS_MODULE=config.settings.bolt python manage.py runbolt --port 8002"
```

### Commands

For a new app only, replace `example.com` in the health check and environment with the same public hostname. Use the region in `fly.toml` for the database. Skip database creation and attachment when an external `DATABASE_URL` is already configured. Set the secret key once and keep it across releases.

```sh
fly launch --no-deploy
fly mpg create --region iad
# Set CLUSTER_ID to the cluster ID printed above.
fly mpg attach "$CLUSTER_ID" --hide-connection-string
fly secrets set \
    DJANGO_SECRET_KEY=$(python -c 'import secrets; print(secrets.token_urlsafe(50))') \
    DJANGO_ALLOWED_HOSTS=example.com \
    DJANGO_CSRF_TRUSTED_ORIGINS=https://example.com \
    DJANGO_MAIL_HOST=smtp.example.com \
    DJANGO_MAIL_USERNAME="$SMTP_USERNAME" \
    DJANGO_MAIL_PASSWORD="$SMTP_PASSWORD"
```

Run the following for the first and all subsequent releases. Keep the existing database, hostname and secrets on repeat deployments.

```sh
fly deploy
```

## Railway / Render

Point at `Dockerfile`. Set `DJANGO_SETTINGS_MODULE=config.settings.production` (single file uses `config.settings`) in the dashboard for both the release and web processes. Run `python manage.py migrate` on release. With S3 use the release command from `references/storage-s3.md`.
