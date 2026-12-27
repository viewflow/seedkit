# Billing — Stripe

Docs: <https://docs.stripe.com/api?lang=python> · <https://dj-stripe.dev/>

Two options. Ask the user which one.

- **`stripe` (raw SDK)** — the official Stripe Python client, no Django ORM sync. You store the Stripe customer ID on the User model and call the Stripe API directly. Stripe-hosted Checkout and the Customer Portal handle the subscription UI so you write almost no billing UI yourself. Pick for simple cases: one-time payments, or subscriptions where Stripe manages the plan-switching / cancellation UI.
- **`dj-stripe`** — syncs Stripe objects (Customer, Subscription, Price, Product, Invoice) into local Django models. Lets you query billing state with the ORM, filter users by plan, and react to billing events via Django signals. Pick when you need to display subscription status in your own UI, gate features by plan in Python code, or run billing queries in the DB.

---

## Option A — raw `stripe` SDK

### Install

```sh
uv add 'stripe>=17.2.0'
```

### Settings

```python
# config/settings/base.py
import stripe as _stripe

STRIPE_PRICE_IDS = env.list("STRIPE_PRICE_IDS", default=[])
STRIPE_PUBLISHABLE_KEY = env("STRIPE_PUBLISHABLE_KEY", default="")
STRIPE_SECRET_KEY = env("STRIPE_SECRET_KEY", default="")
STRIPE_WEBHOOK_SECRET = env("STRIPE_WEBHOOK_SECRET", default="")

_stripe.api_key = STRIPE_SECRET_KEY
```

### .env.example

```
STRIPE_PRICE_IDS=
STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
```

### Store the customer ID on the User model

Add fields to whatever model represents a user (or a `Profile`):

```python
stripe_customer_id = models.CharField(max_length=255, blank=True, default="")
is_subscribed = models.BooleanField(default=False)
billing_revision = models.PositiveBigIntegerField(default=0, editable=False)
```

Run `makemigrations` and `migrate` after adding the fields. The webhook updates `is_subscribed` and `billing_revision` together.

Create or retrieve the Stripe customer on first checkout:

```python
import stripe
from django.conf import settings

def get_or_create_customer(user):
    if user.stripe_customer_id:
        return user.stripe_customer_id
    # Stripe's idempotency key turns concurrent first-checkout requests for
    # the same user into a no-op upsert: the second call returns the same
    # customer instead of creating a duplicate. No DB row lock is held
    # across the network round-trip — that pattern stalls workers and risks
    # deadlocks if the Stripe call is slow.
    customer = stripe.Customer.create(
        email=user.email,
        idempotency_key=f"customer:user:{user.pk}",
    )
    user.stripe_customer_id = customer.id
    user.save(update_fields=["stripe_customer_id"])
    return customer.id
```

### Checkout and portal

Set `STRIPE_PRICE_IDS` to a comma-separated allowlist of recurring Price IDs on the server. An empty list disables checkout. Configure payment methods and the customer portal in the Stripe dashboard. For this single-subscription example enable Stripe's [limit to one subscription](https://docs.stripe.com/payments/checkout/limit-subscriptions) for separate browser tabs. One form submission and its retries share an [idempotency key](https://docs.stripe.com/api/idempotent_requests).

```python
# billing/views.py
from uuid import UUID, uuid4

import stripe
from django.conf import settings
from django.contrib.auth.decorators import login_required
from django.http import HttpResponse
from django.shortcuts import redirect, render
from django.urls import reverse
from django.views.decorators.http import require_POST


@login_required
def billing_home(request, outcome=""):
    return render(
        request,
        "billing.html",
        {
            "prices": settings.STRIPE_PRICE_IDS,
            "attempt": uuid4(),
            "outcome": outcome,
        },
    )


@login_required
@require_POST
def create_checkout_session(request):
    price_id = request.POST.get("price_id", "")
    if not price_id or price_id not in settings.STRIPE_PRICE_IDS:
        return HttpResponse("Unknown plan", status=400)
    try:
        attempt = UUID(request.POST.get("attempt", ""))
    except ValueError:
        return HttpResponse("Invalid checkout attempt", status=400)

    customer_id = get_or_create_customer(request.user)
    # This shop sells one subscription per customer. Check Stripe even if the
    # webhook updating the local access flag has not arrived yet.
    subscriptions = stripe.Subscription.list(customer=customer_id, limit=100)
    if any(
        s.status not in ("canceled", "incomplete_expired") for s in subscriptions.auto_paging_iter()
    ):
        return _portal(request, customer_id)

    session = stripe.checkout.Session.create(
        customer=customer_id,
        line_items=[{"price": price_id, "quantity": 1}],
        mode="subscription",
        success_url=request.build_absolute_uri(reverse("billing-success")),
        cancel_url=request.build_absolute_uri(reverse("billing-cancel")),
        idempotency_key=f"checkout:{customer_id}:{attempt}",
    )
    assert session.url
    return redirect(session.url)


def _portal(request, customer_id):
    session = stripe.billing_portal.Session.create(
        customer=customer_id,
        return_url=request.build_absolute_uri(reverse("billing-home")),
    )
    assert session.url
    return redirect(session.url)


@login_required
@require_POST
def customer_portal(request):
    if not request.user.stripe_customer_id:
        return redirect("billing-home")
    return _portal(request, request.user.stripe_customer_id)
```

Add `templates/billing.html` and link it from the account page. Keep the same UUID for all retries of a form. The return pages only show status. Only the webhook grants access.

```html
{% if outcome == "success" %}<p>Waiting for subscription confirmation.</p>{% endif %}
{% if outcome == "cancel" %}<p>Checkout canceled.</p>{% endif %}
<form method="post" action="{% url 'billing-checkout' %}">
  {% csrf_token %}
  <input type="hidden" name="attempt" value="{{ attempt }}">
  {% for price in prices %}
    <button type="submit" name="price_id" value="{{ price }}">Subscribe ({{ price }})</button>
  {% endfor %}
</form>
<form method="post" action="{% url 'billing-portal' %}">
  {% csrf_token %}
  <button type="submit">Manage subscription</button>
</form>
```

### Webhook

Verify the signature on the raw request body. [Stripe can deliver events out of order](https://docs.stripe.com/webhooks#event-ordering). On each subscription change, check the customer’s current subscriptions across all pages. A failed lookup or concurrent update returns 503 so Stripe can retry.

```python
# billing/views.py
import stripe
from django.conf import settings
from django.http import HttpResponse
from django.views.decorators.csrf import csrf_exempt
from django.views.decorators.http import require_POST

@csrf_exempt
@require_POST
def stripe_webhook(request):
    payload = request.body
    sig_header = request.META.get("HTTP_STRIPE_SIGNATURE", "")
    try:
        event = stripe.Webhook.construct_event(
            payload, sig_header, settings.STRIPE_WEBHOOK_SECRET
        )
    except (ValueError, stripe.SignatureVerificationError):
        # `stripe.error.SignatureVerificationError` is a deprecated compat shim
        # in stripe-python ≥7. Use the top-level name.
        return HttpResponse(status=400)

    if event["type"] in (
        "customer.subscription.created",
        "customer.subscription.updated",
        "customer.subscription.deleted",
        "customer.subscription.paused",
        "customer.subscription.resumed",
    ):
        try:
            synced = _sync_subscription(event["data"]["object"]["customer"])
        except stripe.StripeError:
            return HttpResponse(status=503)
        if not synced:
            return HttpResponse(status=503)

    return HttpResponse(status=200)


def _sync_subscription(customer_id: str) -> bool:
    from users.models import User

    if not customer_id:
        return True
    try:
        user = User.objects.get(stripe_customer_id=customer_id)
    except User.DoesNotExist:
        return True

    subscriptions = stripe.Subscription.list(customer=customer_id, limit=100)
    subscribed = any(
        sub.status in ("active", "trialing") for sub in subscriptions.auto_paging_iter()
    )
    # Retry if another delivery finished while the Stripe request was in flight.
    updated = User.objects.filter(
        pk=user.pk, stripe_customer_id=customer_id, billing_revision=user.billing_revision
    ).update(is_subscribed=subscribed, billing_revision=user.billing_revision + 1)
    return updated == 1
```

### URLs

```python
# config/urls.py
from billing import views as billing_views

urlpatterns += [
    path("billing/", billing_views.billing_home, name="billing-home"),
    path("billing/success/", billing_views.billing_home, {"outcome": "success"}, name="billing-success"),
    path("billing/cancel/", billing_views.billing_home, {"outcome": "cancel"}, name="billing-cancel"),
    path("billing/checkout/", billing_views.create_checkout_session, name="billing-checkout"),
    path("billing/portal/", billing_views.customer_portal, name="billing-portal"),
    path("billing/webhook/", billing_views.stripe_webhook, name="stripe-webhook"),
]
```

Register `https://yourdomain.com/billing/webhook/` in Stripe Dashboard → Developers → Webhooks. For local dev use the Stripe CLI:

```sh
stripe listen --forward-to localhost:8000/billing/webhook/
```

The CLI prints a webhook signing secret (`whsec_...`) — use it as `STRIPE_WEBHOOK_SECRET` in `.env` during development.

---

## Option B — `dj-stripe`

### Install

```sh
uv add dj-stripe
```

### Settings

```python
# config/settings/base.py
INSTALLED_APPS = [
    ...
    "djstripe",
]

STRIPE_PRICE_IDS = env.list("STRIPE_PRICE_IDS", default=[])
STRIPE_LIVE_MODE = env.bool("STRIPE_LIVE_MODE", default=False)
STRIPE_TEST_SECRET_KEY = env("STRIPE_TEST_SECRET_KEY", default="")
STRIPE_LIVE_SECRET_KEY = env("STRIPE_LIVE_SECRET_KEY", default="")
```

Webhook secrets live in the database per endpoint (see the webhook section below) — there is no `DJSTRIPE_WEBHOOK_SECRET` setting on current dj-stripe (2.9+).

### .env.example

```
STRIPE_PRICE_IDS=
STRIPE_LIVE_MODE=False
STRIPE_TEST_SECRET_KEY=sk_test_...
STRIPE_LIVE_SECRET_KEY=sk_live_...
```

### Migrate

```sh
uv run manage.py migrate
```

dj-stripe ships ~30 migrations that create local mirror tables for all Stripe objects.

### Sync existing Stripe data

After connecting to an account for the first time, pull existing objects into the local DB:

```sh
uv run manage.py djstripe_sync_models
```

### URLs (webhook)

```python
# config/urls.py
import djstripe.urls

urlpatterns += [
    path("stripe/", include("djstripe.urls", namespace="djstripe")),
]
```

Webhook endpoints are database rows, created via the Django admin: dj-stripe → Webhook endpoints → Add webhook endpoint (`/admin/djstripe/webhookendpoint/add/`). Set the base URL to the public site URL; saving registers the endpoint on Stripe itself and stores the signing secret in the row. The endpoint URL gets a UUID suffix (`/stripe/webhook/<uuid>/`) so it can't be guessed. No Stripe-Dashboard registration step.

### Querying subscription state

```python
from djstripe.models import Subscription

def user_is_subscribed(user):
    return Subscription.objects.filter(
        customer__subscriber=user,
        status__in=["active", "trialing"],
    ).exists()
```

Gate a view:

```python
from django.contrib.auth.decorators import login_required
from django.shortcuts import redirect

def subscription_required(view_func):
    @login_required
    def wrapper(request, *args, **kwargs):
        if not user_is_subscribed(request.user):
            return redirect("billing-upgrade")
        return view_func(request, *args, **kwargs)
    return wrapper
```

### Checkout with dj-stripe

Use Option A’s checkout, portal, template and five page routes with the same `STRIPE_PRICE_IDS` allowlist. Keep the dj-stripe webhook URL above. Replace the customer helper and the portal view with these versions. Set `stripe.api_key = djstripe_settings.STRIPE_SECRET_KEY` once at module scope in `billing/views.py` after the imports.

```python
from djstripe.models import Customer
from djstripe.settings import djstripe_settings

stripe.api_key = djstripe_settings.STRIPE_SECRET_KEY


def get_or_create_customer(user):
    customer, _ = Customer.get_or_create(subscriber=user)
    return customer.id


@login_required
@require_POST
def customer_portal(request):
    return _portal(request, get_or_create_customer(request.user))
```

Use `user_is_subscribed(request.user)` for access checks.

### Reacting to billing events

dj-stripe fires Django signals after syncing incoming webhook events:

```python
# billing/signals.py
from djstripe.event_handlers import djstripe_receiver

@djstripe_receiver("customer.subscription.created")
def on_subscription_created(sender, event, **kwargs):
    subscription = event.data["object"]
    # subscription is a Stripe dict; also available as djstripe.models.Subscription
    ...
```

Connect signals in `billing/apps.py`:

```python
from django.apps import AppConfig

class BillingConfig(AppConfig):
    name = "billing"

    def ready(self):
        import billing.signals  # noqa: F401
```

### Local dev

Create a test-mode webhook endpoint in the admin first, then forward to its UUID URL:

```sh
stripe listen --forward-to localhost:8000/stripe/webhook/<uuid>/
```

`stripe listen` prints its own `whsec_...` — paste it into that endpoint row's secret field in the admin, otherwise signature validation rejects every CLI-forwarded event.
