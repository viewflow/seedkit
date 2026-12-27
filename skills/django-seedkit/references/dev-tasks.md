# Dev task runner

One short name per workflow step so the README can show `mise run dev` instead of `uv run manage.py runserver`, `just test` instead of `uv run pytest`, etc.

## Pick the runner

Ask the user. Default: **mise** (recommended). If unsure what's installed, detect with `command -v mise just make poe` and offer the first hit.

| Runner | File written | Install |
| --- | --- | --- |
| mise | `mise.toml` | `curl https://mise.run \| sh` |
| just | `justfile` | `brew install just` |
| make | `Makefile` | ships with most systems |
| poe | `[tool.poe.tasks]` in `pyproject.toml` | `uv add --dev poethepoet` |
| none | — | skip the whole reference |

Mise is the recommended pick because it also pins the Python toolchain (`[tools] python = "3.13"`), so the project gets one tool instead of `pyenv` + `just`.

## Task list

Generate one task per command the README would otherwise spell out. Include only the tasks for add-ons the project actually applied. The bodies below assume the host dev loop; for the container loop see "Container dev loop" further down.

| Task | Command |
| --- | --- |
| `install` | `uv sync` |
| `dev` | `uv run manage.py runserver` |
| `migrate` | `uv run manage.py migrate` (see the SQLite cache variant below) |
| `makemigrations` | `uv run manage.py makemigrations` |
| `shell` | `uv run manage.py shell` |
| `superuser` | `uv run manage.py createsuperuser` |
| `test` | `uv run pytest` *(or `uv run manage.py test`)* |
| `lint` | `uv run ruff check .` *(ruff = yes)* |
| `fmt` | `uv run ruff format .` *(ruff = yes)* |
| `typecheck` | `uv run pyright` *(pyright = yes)* |
| `collectstatic` | `uv run manage.py collectstatic --noinput` |
| `worker` | `DJANGO_SETTINGS_MODULE=config.settings.local uv run celery -A config worker -l info` *(celery)* |
| `tailwind` | `uv run manage.py tailwind runserver` *(tailwind)* |
| `deploy-migrate` | one-shot `docker compose … run --rm web python manage.py migrate` *(plain VPS only)* |
| `deploy` | choose the command below for the target picked in §6.6 |

The four runner examples below show **plain VPS** deploy tasks. Replace those tasks when the target differs.

- **VPS** — `deploy` depends on `deploy-migrate`, then runs Compose with `--env-file deploy/.env.prod`. For SQLite + Litestream, omit `deploy-migrate` because the entrypoint owns migrations.
- **GitHub SSH** — define only `deploy` as `sh deploy/release.sh deploy` in the server checkout. Omit `deploy-migrate` and its dependency in every runner. The script selects the checked-out revision, migrates, recreates Caddy and checks readiness (`references/deploy-github-ssh.md`).
- **Fly.io** — define only `deploy` as `fly deploy`.
- **Kubernetes** — run `bash deploy/kubernetes/release.sh` with the operator-supplied image digest, context and namespace.
- **ECS Fargate** — document the task, migration and service plan stages in the README. Keep Terraform apply separate from local tasks.
- **Railway, Render or no deploy target** — omit both tasks.

## Container dev loop

When `manage.py` runs in a `web` container (`references/docker.md`), every task body changes: `uv run <cmd>` becomes `docker compose exec -T web <cmd>`, and `python` replaces `uv run` inside the container. Three tasks change shape rather than prefix — `install` builds the image, `dev` runs the stack in the foreground, and `worker` / `tailwind` disappear because those are sibling services the stack already starts.

```just
dc := "docker compose exec -T web"

install:
    docker compose build

dev:
    docker compose up

migrate:
    {{dc}} python manage.py migrate

test:
    {{dc}} pytest

shell:
    docker compose exec web python manage.py shell

superuser:
    docker compose exec web python manage.py createsuperuser
```

`-T` on every scripted task: without it `exec` demands a TTY and fails wherever there is none — CI, a hook, a `just` recipe run from an editor. `shell` and `createsuperuser` are the exceptions; both need the TTY they would otherwise be denied.

mise, make and poe take the same bodies. Neither mise nor make has `just`'s variable interpolation, so write the prefix out in each task, or set it once — `[env] DC = "docker compose exec -T web"` in `mise.toml`, `DC = docker compose exec -T web` in a `Makefile` — and use `$DC`.

## SQLite cache

With the SQLite cache, use this `migrate` task in mise. Use the same command in just and make. For poe use `migrate = { shell = "python manage.py migrate && python manage.py createcachetable --database cache" }`.

```toml
[tasks.migrate]
run = "uv run manage.py migrate && uv run manage.py createcachetable --database cache"
```

## GitHub SSH deploy task

Use this replacement for the VPS tasks in `mise.toml`. Use the same command as the entire `deploy` recipe in just, make or poe.

```toml
[tasks.deploy]
run = "sh deploy/release.sh deploy"
```

## mise.toml

```toml
[tools]
python = "3.13"

[tasks.install]
run = "uv sync"

[tasks.dev]
run = "uv run manage.py runserver"

[tasks.migrate]
run = "uv run manage.py migrate"

[tasks.test]
run = "uv run pytest"

[tasks.deploy-migrate]
run = "docker compose --env-file deploy/.env.prod -f deploy/docker-compose.prod.yml run --rm web python manage.py migrate"

[tasks.deploy]
depends = ["deploy-migrate"]
run = "docker compose --env-file deploy/.env.prod -f deploy/docker-compose.prod.yml up -d"
```

Run with `mise run dev`. First-time setup: `mise trust && mise install`.

## justfile

```just
install:
    uv sync

dev:
    uv run manage.py runserver

migrate:
    uv run manage.py migrate

test:
    uv run pytest

deploy-migrate:
    docker compose --env-file deploy/.env.prod -f deploy/docker-compose.prod.yml run --rm web python manage.py migrate

deploy: deploy-migrate
    docker compose --env-file deploy/.env.prod -f deploy/docker-compose.prod.yml up -d
```

Run with `just dev`. `just --list` enumerates tasks.

## Makefile

Indent with **tabs**, not spaces. Every target is `.PHONY` because none produce a file matching the target name.

```make
.PHONY: install dev migrate test deploy-migrate deploy

install:
	uv sync

dev:
	uv run manage.py runserver

migrate:
	uv run manage.py migrate

test:
	uv run pytest

deploy-migrate:
	docker compose --env-file deploy/.env.prod -f deploy/docker-compose.prod.yml run --rm web python manage.py migrate

deploy: deploy-migrate
	docker compose --env-file deploy/.env.prod -f deploy/docker-compose.prod.yml up -d
```

## poethepoet

```sh
uv add --dev poethepoet
```

```toml
[tool.poe.tasks]
install = "uv sync"
dev     = "python manage.py runserver"
migrate = "python manage.py migrate"
test    = "pytest"
deploy-migrate = { shell = "docker compose --env-file deploy/.env.prod -f deploy/docker-compose.prod.yml run --rm web python manage.py migrate" }
deploy = { sequence = ["deploy-migrate", { shell = "docker compose --env-file deploy/.env.prod -f deploy/docker-compose.prod.yml up -d" }] }
```

Poe strips `uv run` because it executes inside the venv. Run with `uv run poe dev`.

## README

Replace the `uv run …` block in the README with the chosen runner's commands. Keep one fallback line at the bottom for users who don't want to install the runner — point them at `uv run manage.py <cmd>`.
