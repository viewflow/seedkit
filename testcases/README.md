# Seedkit test cases

End-to-end checks for the `seedkit` skill. Each test case is a single self-contained prompt that fully specifies every answer the skill would otherwise ask for, so the agent can run it without stopping for clarification.

The point is to catch drift between the skill's references and reality (Django version bumps, uv flags, Docker quirks, package renames) by running real builds.

## How a test case is structured

Each test case is one `.md` file with three sections — four when it exercises a production artefact. The harness (`train/run-tests.sh` in the [seedkit-examples](https://github.com/viewflow/seedkit-examples) repo) extracts them by heading, so the names are exact:

```
# <Title>

## Prompt
<Fenced block: the literal `/django-seedkit` invocation plus every answer. No open
questions. The harness also prepends this block to the generated project's
README.md, so it doubles as the reproduction record.>

## Boot check
<Fenced `sh` block the build agent runs after scaffolding. Boots the project,
asserts endpoints, tears down. Auto-fixes are expected when one fails — the
goal is a project that boots.>

## Deploy check   (optional)
<Fenced `sh` block exercising the production image: gunicorn, DEBUG=False,
collectstatic, security headers. Catches what dev-mode boot can't.>

## Review
<Prompt for the independent reviewer — a fresh `claude -p` with read-only
tools, run from the generated project dir with no knowledge of how the build
went. Lists the structural facts to verify, then the standard filter.>
```

### Boot-check rules

- Capture the PID of anything backgrounded (`RUNSERVER_PID=$!`) and `kill` that. `kill $(jobs -p)` doesn't work — the harness runs the snippet in a non-interactive shell with no job control.
- Use `--noreload` on `runserver` so the PID you captured is the process serving requests, not an autoreloader parent.
- A readiness poll must report its own failure. `for i in …; do curl -sf … && break; sleep 1; done` exits 0 even when the server never came up. Set a flag inside the loop and test it after:

```sh
for i in 1 2 3 4 5; do curl -sf http://127.0.0.1:8000/admin/login/ > /dev/null && up=1 && break; sleep 1; done
[ -n "$up" ] || { echo "BOOT CHECK FAILED"; kill "$RUNSERVER_PID"; exit 1; }
```

- `pre-commit run` takes an explicit `--files` list, never `--all-files`. Generated projects have no `.git` of their own — they sit inside the examples repo — so `--all-files` resolves the repo root upward and lints every sibling project, reporting their failures as this case's.
- Run a formatting hook twice: the first pass rewrites files and exits non-zero by design, so allow it to fail (`|| true`) and assert on the second. A second-pass failure means a broken hook id or `rev:`, which is the thing worth catching.

### Review-section rules

The reviewer prompt is short and identical across cases: verify the listed structural facts quoting the literal substring read, report only boot-blockers / assertion violations / security holes, no nitpicks, `"No issues found."` is a valid report.

Don't add per-case lists of the skill's intentional design decisions. The quote-the-substring rule and the boot-blocker filter already keep the reviewer off them, and such lists go stale faster than the skill does.

### Comparing a skill change with the baseline

When a reference changes a generated package or framework API, put the resulting observable contract in the case's `## Boot check`. Both `run-tests.sh` and `run-baseline.sh` execute that block, so the result is arm-neutral. Do not put it only in `## Review`: the independent review is deliberately a skill-arm phase.

Run the affected case in both arms with the same CLI and compare boot outcome, score, and build repairs. Do not claim the skill is better until both results exist. For the Django CSP migration, cases 07–09 require the built-in middleware and settings and reject the obsolete `django-csp` dependency.

## Requirements for the test set

Coverage rules. Use these to regenerate the suite when the skill changes.

1. **Test case 1 is the minimal example.** SQLite, single-file settings, no lint, no add-ons, no production. This is the smallest path that boots a working project. If this fails, nothing else matters.

2. **Group orthogonal answers into the smallest number of test projects** that still touches every option at least once. Do not enumerate the full Cartesian product. Pairwise coverage across the variation dimensions below is the target.

3. **Variation dimensions to cover** (every value of each must appear in at least one test case):

   **Foundation**
   - Settings layout: `single` / `split`
   - Database: `sqlite` / `postgres`
   - Request handling: `wsgi` / `asgi` / `asgi+channels`
   - Postgres location (only when `postgres`): `host` / `docker-db-only`
   - Dev loop: `host` (default) / `container` — `container` appears in case 03 only, where it also covers the worker and beat as sibling services
   - Custom user model (`AUTH_USER_MODEL`): `yes` / `no`
   - Lint (Ruff): `yes` / `no`
   - Test runner: `pytest` / `manage.py test` (default)
   - Type check (pyright): `yes` / `no` (default)
   - Pre-commit hooks: `yes` / `no` (default) — `yes` appears in cases 02 (with templates, so the HTML formatters fire) and 07 (without)
   - i18n (`gettext`): `yes` / `no` (default)
   - Task runner: `mise` / `just` / `make` / `poe` / `none` (mise + just appear in cases 02 / 03)

   **Add-ons** (each at least once across the suite, but not in the minimal case)
   - Auth: `django-allauth` / `django-mail-auth` / `none`
   - Debug: `django-orbit` / `django-silk` / `none`
   - Browser auto-reload (`django-browser-reload`): `yes` / `no` (yes appears in case 02)
   - Cache backend: `sqlite` / `redis` / `locmem` / `none` (sqlite appears in case 07, redis in case 03)
   - Redis: `yes` / `no`
   - Storage: `whitenoise` / `s3` / `none`
   - Tasks: `celery` / `django.tasks` / `none`
   - Email: `console` / `smtp` / `mailpit` / `anymail` / `none`
   - Structured logging (`structlog`): `yes` / `no`
   - Analytics: `goatcounter` / `umami` / `shynet` / `ga4` / `none`
   - CORS: `yes` / `no` (default no)
   - Database safety: `zeal` / `migration-linter` / `test-migrations` / `none` (each independently; all three appear in case 06)
   - Billing: `stripe` (raw SDK) / `dj-stripe` / `none` (raw stripe appears in case 02)

   **Production** (separate test cases focused on deploy)
   - Security settings: applied / not applied
   - Error reporting: `bugsink` / `sentry` / `glitchtip` / `none`
   - GDPR: `yes` / `no`
   - CI: `yes` / `no`
   - Deploy target: `vps` / `managed` / `github-ssh` / `kubernetes` / `ecs`
   - Production Dockerfile: multi-stage by default (uv builder → slim runtime) — `references/docker.md`

4. **Respect dependencies between options.** If the skill requires Redis for Celery, the test case must enable Redis. Don't write impossible combinations.

5. **Each prompt must be self-contained.** The AI should never need to ask follow-up questions. Phrase the prompt as a complete spec: project name, purpose, every choice listed explicitly.

6. **Each test case must run end-to-end**, including `migrate` and the boot check (admin login). Commands run on the host (`uv run manage.py …`), except in the container dev loop where they run through `docker compose exec -T web python manage.py …`. Postgres / Redis / Mailpit / MinIO services come from `docker compose up -d --wait`. Add-on-specific checks (e.g. "enqueue and consume a Celery task") belong in the `## Boot check` block.

7. **The reviewer is a separate phase and never sees the build.** `run-tests.sh` runs `## Review` as a fresh `claude -p` from the generated project dir, read-only tools, no skill access, no build context — so file and content assertions live there and the build agent can't game them. Never let the model that built the project grade its own output.

8. **Keep the suite small.** Aim for ~6–10 test cases total. Beyond that, maintenance cost outweighs coverage value. Drop a case before adding a redundant one.

## Running a test case

The runner lives in the sibling [seedkit-examples](https://github.com/viewflow/seedkit-examples) checkout, which reads these files from here. From inside `seedkit-examples/train/`:

```sh
./run-tests.sh              # every case
./run-tests.sh 02 07        # specific cases
```

The build, review and scorecard phases share one log per case under `seedkit-examples/logs/`. Each phase starts a fresh agent. Generated projects land in `seedkit-examples/`. `train/review-logs.sh` can apply fixes based on those logs.

`train/agents.sh` defines the model defaults for all runners. Choose the same CLI and `MODEL` for both arms with `BUILD_CLI` and `BASELINE_CLI`. Set `REVIEW_MODEL` or `SCORECARD_MODEL` to override the Claude review or scoring model.

## When to regenerate

Regenerate the suite (delete current test files and rewrite from this README) whenever:

- A new variation dimension is added to the skill.
- A reference file is split or merged in a way that changes the question flow.
- Multiple test cases end up reporting the same fix — that's a signal the suite is redundant.

## Acceptance coverage inside the existing cases

The suite has ten cases. Case 10 covers two deployment targets for one project. Put new acceptance checks in `###` subsections inside `## Boot check` so both build arms receive the same checks; do not put runtime acceptance only in the read-only review.

| Case | Additional acceptance |
|------|-----------------------|
| 02 | Reconcile delayed Stripe events against current subscriptions and retry failed lookups. |
| 03 | A real Celery worker returns its active settings module; all container dev processes use local settings. |
| 05 | Add WhiteNoise to an existing single-file project, preserve data and source, repeat without duplicate configuration, and load the admin page and its hashed CSS from the production image. |
| 06 | Execute generated CI with `DEBUG=False`, security declined, migration linting enabled, and tests collected. |
| 07 | Verify the local migration task initializes a fresh cache. Boot the production Compose stack, preserve data across restart, and restore a known SQLite record from a disposable Litestream replica. |
| 08 | Execute the release command with the generated environment, check default AWS endpoints and S3 static/media operations, and exercise production web and Bolt processes. |
| 09 | Verify the task runner uses the same revision as the release script. Check backup integration upgrades with a user edit, loss of DB readiness, and web/worker/config rollback. Inspect image layers for fake env secrets, deploy two local releases, roll back, and restore a database backup into an empty database. |
| 10 | Validate Kubernetes and Terraform files locally. Check both release scripts with command stubs, including failed migrations. |

For every case, run fenced shell checks with `set -eu` and initialize readiness flags before polling. Register cleanup before starting background processes or creating containers; cleanup must run on failure as well as success. Use unique resource names and remove only resources created by that run. Run each section from the directory it specifies; later sections without `cd` start at the generated project root.

The baseline runner currently skips standalone `## Deploy check` sections. Keep the new production checks inside `## Boot check` until both runners support that section. The existing case 02 deploy section remains skill-arm-only.

The numbered deployment checks are executable instructions for the build agent: resolve project-specific paths, write a temporary script, and execute every assertion. Include commands, exit statuses, and cleanup outcomes in the run log. Failed assertions must stay failures until the generated project is repaired; do not weaken tests, accept pytest exit 5, or substitute a different command for the generated workflow/release command. Use only the infrastructure and test-environment substitutions explicitly allowed by each case.

Use local disposable infrastructure for deployment and recovery checks. A successful local check does not establish that Fly, GitHub Actions, SSH credentials, or a public TLS endpoint work. Report any check that could not run as unverified.

The published SSH example also has an independent Compose regression drill. From `seedkit-examples`, run `uv run --script train/verify-ssh-release.py` to exercise Git checkout, multi-process rollback and the readiness gate outside the generation sandbox.
