# GitHub Actions — Tests

Docs: <https://docs.github.com/en/actions> · <https://github.com/astral-sh/setup-uv>

The workflow below runs `uv run pytest`. If pytest wasn't picked at foundation time, swap `uv run pytest` for `uv run manage.py test` (the workflow itself stays the same). Test runner setup — `pytest`, `pytest-django`, `pytest.ini` — lives in `references/pytest.md`.

## .github/workflows/test.yml

```yaml
name: test

on:
  push:
    branches: [main]   # bare `push:` + `pull_request:` double-runs every PR commit
  pull_request:
  workflow_call:       # lets deploy.yml run this workflow as its test gate

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest

    services:
      # Drop this block when DB=SQLite — the sqlite `DATABASE_URL` below
      # needs no service container.
      postgres:
        image: postgres:18
        env:
          POSTGRES_PASSWORD: postgres
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 5s
          --health-timeout 5s
          --health-retries 5
      # Add this block only when Redis is wired (cache or Celery).
      redis:
        image: redis:8
        ports:
          - 6379:6379
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 5s
          --health-timeout 5s
          --health-retries 5

    env:
      # For SQLite, swap the URL — never drop the var. `base.py` requires
      # DATABASE_URL once `DJANGO_DEBUG=False`, so the workflow fails import
      # at the first `manage.py` / `pytest` step without it.
      DATABASE_URL: postgres://postgres:postgres@localhost:5432/postgres
      # DATABASE_URL: sqlite:////tmp/ci.sqlite3
      # 50+ chars, 5+ unique, no `django-insecure-` prefix — a short key or
      # that prefix trips security.W009 at the `check --deploy` step below.
      DJANGO_SECRET_KEY: ci-placeholder-secret-key-not-a-real-secret-0123456789-abcxyz
      DJANGO_DEBUG: "False"
      DJANGO_ALLOWED_HOSTS: "*"
      # `DEBUG=False` triggers the gated `env.NOTSET` branch on every
      # required env var. Provide safe placeholders so settings load:
      DJANGO_MAIL_HOST: localhost
      DEFAULT_FROM_EMAIL: test@example.com
      SERVER_EMAIL: test@example.com
      REDIS_URL: redis://localhost:6379       # only when Redis or Celery is wired
      POSTMARK_SERVER_TOKEN: ci-placeholder   # only when django-anymail[postmark] is wired
      ANYMAIL_WEBHOOK_SECRET: ci-placeholder  # only when the Anymail webhook URL is wired
      AWS_ACCESS_KEY_ID: ci-placeholder       # S3 storage or django-dbbackup
      AWS_SECRET_ACCESS_KEY: ci-placeholder   # S3 storage or django-dbbackup
      AWS_STORAGE_BUCKET_NAME: ci-placeholder # S3 storage
      DBBACKUP_BUCKET: ci-placeholder         # only when django-dbbackup is wired

    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false

      - uses: astral-sh/setup-uv@36300bab3f61b84e19f32b6bd26b7897f3c7e951  # v10.4.2
        with:
          enable-cache: true

      - run: uv sync --locked

      # Only when security settings were applied (`references/security.md`).
      # Catches security-setting regressions (SSL_REDIRECT without proxy,
      # missing HSTS, etc.) at CI time instead of first-deploy. Without those
      # settings the check fails with security.W004/W008/W011/W016 — swap this
      # step for a plain `uv run manage.py check` then.
      - run: uv run manage.py check --deploy --fail-level WARNING
        env:
          DJANGO_SETTINGS_MODULE: config.settings.production  # single file uses config.settings

      # Fails when a model change landed without its migration.
      - run: uv run manage.py makemigrations --check --dry-run

      - run: uv run pytest        # or `uv run manage.py test` if pytest wasn't chosen
```

Don't add a `manage.py migrate` step before tests. `pytest-django` and Django's own test runner each build a `test_<dbname>` database from migrations on every run — a pre-step migrate touches the service DB, doesn't affect the test DB at all, and pollutes state for any later step that reuses the same connection.
