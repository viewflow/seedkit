# 10 — One Django image for Kubernetes and AWS ECS Fargate

## Prompt

```
/django-seedkit

Project name: 10-cloud
Purpose: a web app packaged for two customers. Each customer selects one deployment target. Generate both sets of deployment files against the same production image.

New project. Split settings, WSGI, PostgreSQL 18 in Docker for local development, web on the host. Use a dynamically allocated loopback port for the database. Use stock Django users and admin, pytest-django, Ruff and WhiteNoise. No task runner. Enable health endpoints, production security settings and GitHub Actions tests. Decline all other optional components. No interactive superuser creation or manual browser step.

Generate Kubernetes manifests and a release script under deploy/kubernetes/ for the existing cloud-test namespace. An existing TLS gateway routes cloud.example.com to the ClusterIP service. An existing Secret supplies runtime settings. Use separate startup, liveness and database readiness checks.

Generate an alternative AWS ECS Fargate deployment in deploy/ecs/ with Terraform. The operator supplies a cluster ARN, VPC, two private subnets, task security group, HTTPS ALB listener, rule priority, IAM roles, secret ARNs, ECR image digest and remote state bucket. Use us-east-1 and cloud.example.com. Keep account-specific values as inputs. Document the required network paths, roles, state keys, migration and rollback steps for each target.

Both production environments use external PostgreSQL and the same Linux amd64 image pinned by digest. Run migrations once per release before updating web tasks. Keep the previous revision available. Generate configuration only. Do not connect to a Kubernetes cluster, use any AWS account, push images or provision infrastructure.
```

## Boot check

Use an isolated Compose project and disposable local database. Register cleanup before creating resources. Remove only this run's processes, containers, network, image and volumes on every exit. Start with an empty kubeconfig, no cloud credentials and EC2 metadata access disabled. Use local schema files or public schemas for validation. No cloud operations, Terraform plan or apply, or live cluster commands.

### Local application

From the project root, install with `uv sync --locked`, start the database and use its actual mapped port in `DATABASE_URL`. Verify PostgreSQL 18 and a mount at `/var/lib/postgresql`. Apply migrations, run pytest and Ruff, then build the production image once. Run its migration command and web process on the same temporary network as PostgreSQL. Require `/healthz` and `/readyz` to return 200 with the expected bodies. With the trusted proxy header, load the admin login and fetch a hashed CSS asset. Use bounded startup waits.

With the ECS settings enabled, check that a plain HTTP GET to `/readyz` accepts the ALB probe Host `10.0.1.20:8000`. Check that the same Host on the admin login with the trusted HTTPS header returns 400. Repeat with an unrelated hostname. Only the ALB probe may pass.

### Deployment files

1. Render both Kubernetes files with a synthetic image digest. Validate all resources with `kubeconform -strict -summary`. Parse the rendered YAML and assert the Job and Deployment agree on the image, runtime Secret and settings. Check that only the Job runs migrations. Confirm the Service selects web pods and excludes the Job. Check the probes use the configured hostname and paths.
2. Run `terraform fmt -check -recursive deploy/ecs`. For each root run `terraform init -backend=false -input=false` and `terraform validate` from its directory, with local plugin installation or the public registry. Verify distinct backend keys in the examples. No credentials, state, plans or secret values may enter the generated files or image.
3. Use disposable command stubs first on PATH for kubectl, aws and terraform to record the release scripts' calls without network access. A failed Kubernetes Job must prevent a Deployment update. For ECS simulate launch failure, a stopped task with nonzero exit, a missing exit code and a mismatched task definition. Each must stop before the service plan. On success check the exact candidate revision is promoted. The test must fail if any real deployment command would be issued.

Report missing local tools as unverified checks. Record the local results separately from deployment status.

## Review

Read-only review. Quote a file path and the exact text supporting each finding. Check the following facts.

- Both targets use the production image from the same Dockerfile. HTTP probes and Django's allowed hosts agree. Application paths keep Django host validation.
- Kubernetes uses a namespaced ClusterIP service, web-only selectors, a separate bounded migration Job, runtime secret references and a rollout check. Liveness stays independent of database availability.
- Fargate tasks use `awsvpc`, private subnets, IP targets, separate execution and application roles, a TLS listener rule, CloudWatch logging and Secrets Manager references. The service waits for the listener rule. Task registration and service rollout use separate Terraform state.
- The release instructions stop on migration failure and promote the exact image or task revision that passed. Rollback preserves the database. No deploy runs on a pull request.

Report only boot failures, violations of the above checks or security issues. Skip stylistic changes. Do not modify files, run the skill or contact a cloud service. “No issues found.” is a valid report.
