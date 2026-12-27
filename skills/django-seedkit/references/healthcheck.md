# Health check endpoint

Reverse proxies, container platforms, and uptime monitors expect `/healthz` (or similar) to return 200 cheaply. Stock Django doesn't ship one — every prod-ready deploy needs to expose this themselves.

We don't pull in `django-health-check`. Two trivial views beat a dependency that adds 8 backends and a settings block.

Put the views in `config/views.py`. If a suitable app already exists (a `core` app, an existing landing-page app), put them there instead — don't add a new app just for these views.

## `config/views.py`

```python
from django.db import connection
from django.db.utils import OperationalError
from django.http import HttpResponse


def liveness(_request):
    """Process is alive. No external checks — must never block."""
    return HttpResponse('ok', content_type='text/plain')


def readiness(_request):
    """Process can serve traffic — DB reachable."""
    try:
        with connection.cursor() as cur:
            cur.execute('SELECT 1')
    except OperationalError:
        return HttpResponse('db down', status=503, content_type='text/plain')
    return HttpResponse('ready', content_type='text/plain')
```

## `config/urls.py`

```python
from django.urls import path
from config.views import liveness, readiness

urlpatterns = [
    # ...
    path('healthz', liveness, name='healthz'),
    path('readyz', readiness, name='readyz'),
]
```

No trailing slash — kubelets / Caddy / Fly probes call exactly `/healthz`.

## Deploy wiring

- **Caddy / nginx** (`references/deploy-vps.md`): `health_uri /healthz` block on the upstream.
- **Fly.io** (`references/deploy-managed.md`): a `[[services.http_checks]]` block in `fly.toml` with `path = "/readyz"`.
- **Kubernetes** (`references/deploy-kubernetes.md`) — use `/healthz` for startup and liveness, `/readyz` for readiness. Set a matching Host header.
- **ECS Fargate** (`references/deploy-ecs.md`) — target group checks use `/readyz` and a task IP as Host.
- **GitHub Actions deploy** (`references/deploy-github-ssh.md`): post-deploy curl `/readyz` before declaring success.

If any deploy reference is applied, **also** add the matching probe wiring there. Don't leave the endpoint dangling.

## Probe hosts

Keep `ALLOWED_HOSTS` limited to the application's domains and any loopback hosts used for local checks. Set the HTTP probe's Host header to an allowed domain on Fly and Kubernetes. For an AWS load balancer that sends a task IP, use the readiness-only middleware in `references/deploy-ecs.md`.
