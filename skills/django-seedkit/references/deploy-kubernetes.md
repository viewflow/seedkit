# Kubernetes on an existing cluster

Use the production image from `references/docker.md`. Ask for the namespace, registry, public hostname, ingress or gateway, secret source and managed PostgreSQL connection. Replace `shop` with a DNS-safe app name and `shop.example.com` with the user's host. Keep release names short enough for Kubernetes to append a suffix. Use a separate namespace per environment.

The operator supplies `shop-runtime` through the cluster's secret manager. Document its keys in the README using the selected add-ons. Include `DJANGO_SETTINGS_MODULE=config.settings.production` (single file uses `config.settings`), `DJANGO_DEBUG=False`, `DJANGO_SECRET_KEY`, `DJANGO_ALLOWED_HOSTS=shop.example.com`, `DATABASE_URL` and the trusted HTTPS origin. Use external storage for uploads and a shared cache when required. Keep secret values out of manifests. Configure image pull credentials on the workload service account when needed.

## deploy/kubernetes/web.yaml

Use the image's default command for WSGI or ASGI. Set resources for the selected worker count. The probes below assume §6.2 is enabled. When declined, use TCP probes on the web port and document that they only test the listener.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
    rollingUpdate: {maxUnavailable: 0, maxSurge: 1}
  selector:
    matchLabels: {app: shop, component: web}
  template:
    metadata:
      labels: {app: shop, component: web}
    spec:
      automountServiceAccountToken: false
      terminationGracePeriodSeconds: 45
      containers:
        - name: web
          image: "${IMAGE}"
          envFrom: [{secretRef: {name: shop-runtime}}]
          ports: [{name: http, containerPort: 8000}]
          securityContext:
            allowPrivilegeEscalation: false
            capabilities: {drop: [ALL]}
          resources:
            requests: {cpu: 250m, memory: 256Mi}
            limits: {memory: 512Mi}
          startupProbe:
            httpGet: &live
              path: /healthz
              port: http
              httpHeaders: [{name: Host, value: shop.example.com}]
            periodSeconds: 3
            failureThreshold: 30
          livenessProbe:
            httpGet: *live
            timeoutSeconds: 3
          readinessProbe:
            httpGet:
              path: /readyz
              port: http
              httpHeaders: [{name: Host, value: shop.example.com}]
            timeoutSeconds: 3
            periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: shop
spec:
  type: ClusterIP
  selector: {app: shop, component: web}
  ports: [{port: 80, targetPort: http}]
```

Route the existing TLS gateway to `shop:80`. If generating an Ingress, use the cluster's ingress class, the same hostname and a provisioned TLS secret. Enable `DJANGO_BEHIND_PROXY` only behind a trusted gateway that replaces forwarded headers. Restrict direct pod access accordingly.

## deploy/kubernetes/migrate.yaml

Run one [Job](https://kubernetes.io/docs/concepts/workloads/controllers/job/) per release before rolling the web pods. For S3, replace the command with `["sh", "-ec", "python manage.py migrate --noinput && python manage.py collectstatic --noinput"]`.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  generateName: shop-migrate-
spec:
  backoffLimit: 0
  activeDeadlineSeconds: 600
  ttlSecondsAfterFinished: 3600
  template:
    spec:
      automountServiceAccountToken: false
      restartPolicy: Never
      containers:
        - name: migrate
          image: "${IMAGE}"
          envFrom: [{secretRef: {name: shop-runtime}}]
          command: ["python", "manage.py", "migrate", "--noinput"]
          securityContext:
            allowPrivilegeEscalation: false
            capabilities: {drop: [ALL]}
```

## Release from the project root

Save as `deploy/kubernetes/release.sh`. Serialize releases per environment. Publish the image first and set `IMAGE` to its immutable registry digest. Use `envsubst` from gettext. Require an explicit context and namespace before contacting a cluster.

```bash
#!/usr/bin/env bash
set -euo pipefail
: "${KUBE_CONTEXT:?}" "${NAMESPACE:?}" "${IMAGE:?}"
[[ "$IMAGE" =~ ^[a-zA-Z0-9._:/-]+@sha256:[a-f0-9]{64}$ ]] || exit 2
export IMAGE
k=(kubectl --context "$KUBE_CONTEXT" -n "$NAMESPACE")
render() { envsubst '${IMAGE}' < "deploy/kubernetes/$1.yaml"; }
job=$(render migrate | "${k[@]}" create -f - -o name)
if ! "${k[@]}" wait --for=condition=complete --timeout=620s "$job"; then
    "${k[@]}" logs "$job" || true
    exit 1
fi
render web | "${k[@]}" apply -f -
"${k[@]}" rollout status deployment/shop --timeout=300s
```

Give Celery workers a separate Deployment with `component: worker` and the same image and environment. Switch workers only after migration. Use one scheduler replica with a Recreate strategy. Keep migrations backward compatible during a rolling update. For rollback, reapply the previous web and worker manifests with their original digest after checking schema compatibility. Leave the database schema in place.
