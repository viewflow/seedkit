# AWS ECS Fargate with Terraform

Use `references/docker.md` and `references/terraform.md`. Target an existing VPC with an ECS cluster, two private subnets, a TLS Application Load Balancer listener, a PostgreSQL database and ECR. Ask for their IDs, the region, public hostname, listener rule priority, execution role and application role. Publish a Linux image for the selected architecture and supply its digest.

Allow TCP 8000 to the task security group only from the ALB security group. Permit database traffic from the task group. Private subnets need NAT or VPC endpoints for ECR, S3, CloudWatch Logs and Secrets Manager. The [execution role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_execution_IAM_role.html) pulls images, writes logs and reads the named secrets. Give the application role only the access Django needs, such as its media bucket. Use an external cache and persistent object storage for uploads.

## deploy/ecs/task/main.tf

Use the provider and backend from `references/terraform.md` in both roots. Replace `shop-prod` with a short environment-specific name. Pass a map of environment variable names to Secrets Manager ARNs for `DATABASE_URL`, `DJANGO_SECRET_KEY` and required add-on credentials. Include `DJANGO_ALLOWED_HOSTS`, `DJANGO_CSRF_TRUSTED_ORIGINS` and non-secret add-on settings in the environment. Use `config.settings` for a single file.

```hcl
variable "image" {
  type = string
  validation {
    condition     = can(regex("^.+@sha256:[0-9a-f]{64}$", var.image))
    error_message = "Supply an image pinned by SHA-256 digest."
  }
}
variable "execution_role_arn" { type = string }
variable "task_role_arn" { type = string }
variable "secret_arns" { type = map(string) }
variable "hostname" { type = string }

resource "aws_cloudwatch_log_group" "app" {
  name              = "/ecs/shop-prod"
  retention_in_days = 30
}

resource "aws_ecs_task_definition" "web" {
  family                   = "shop-prod"
  requires_compatibilities = ["FARGATE"]
  network_mode             = "awsvpc"
  cpu                      = "512"
  memory                   = "1024"
  execution_role_arn       = var.execution_role_arn
  task_role_arn            = var.task_role_arn
  skip_destroy             = true
  container_definitions = jsonencode([{
    name         = "web"
    image        = var.image
    essential    = true
    portMappings = [{ containerPort = 8000, protocol = "tcp" }]
    environment = [
      { name = "DJANGO_SETTINGS_MODULE", value = "config.settings.production" },
      { name = "DJANGO_DEBUG", value = "False" },
      { name = "DJANGO_ALLOWED_HOSTS", value = var.hostname },
      { name = "DJANGO_CSRF_TRUSTED_ORIGINS", value = "https://${var.hostname}" },
      { name = "DJANGO_ALB_HEALTH_CHECK", value = "True" },
      { name = "DJANGO_BEHIND_PROXY", value = "True" }
    ]
    secrets = [for name, arn in var.secret_arns : { name = name, valueFrom = arn }]
    logConfiguration = {
      logDriver = "awslogs"
      options = {
        awslogs-group         = aws_cloudwatch_log_group.app.name
        awslogs-region        = var.region
        awslogs-stream-prefix = "django"
      }
    }
  }])
}

output "candidate" { value = aws_ecs_task_definition.web.arn }
```

The default task architecture is Linux x86_64. For ARM64 set `runtime_platform` on the task and publish an ARM64 image. Retain rollback revisions when cleaning up ECR images and old task definitions.

## deploy/ecs/service/main.tf

Use an [IP target group for Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-task-networking.html). The following configuration assumes the health endpoints in §6.2. If declined, agree on an existing read-only path and expected status for the probe.

```hcl
variable "vpc_id" { type = string }
variable "listener_arn" { type = string }
variable "priority" { type = number }
variable "hostname" { type = string }
variable "cluster_arn" { type = string }
variable "subnets" { type = list(string) }
variable "security_group_id" { type = string }
variable "task_arn" { type = string }

resource "aws_lb_target_group" "web" {
  name_prefix = "web-"
  port        = 8000
  protocol    = "HTTP"
  vpc_id      = var.vpc_id
  target_type = "ip"
  health_check {
    path    = "/readyz"
    matcher = "200"
  }
  lifecycle { create_before_destroy = true }
}

resource "aws_lb_listener_rule" "web" {
  listener_arn = var.listener_arn
  priority     = var.priority
  action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.web.arn
  }
  condition {
    host_header { values = [var.hostname] }
  }
}

resource "aws_ecs_service" "web" {
  name                  = "shop-prod"
  cluster               = var.cluster_arn
  task_definition       = var.task_arn
  desired_count         = 2
  launch_type           = "FARGATE"
  wait_for_steady_state = true
  depends_on            = [aws_lb_listener_rule.web]
  network_configuration {
    subnets          = var.subnets
    security_groups  = [var.security_group_id]
    assign_public_ip = false
  }
  load_balancer {
    target_group_arn = aws_lb_target_group.web.arn
    container_name   = "web"
    container_port   = 8000
  }
  deployment_circuit_breaker {
    enable   = true
    rollback = true
  }
}
```

## ALB readiness

The load balancer sends the private task IPv4 address and port as Host. With the security group restricted to the load balancer, normalize that header only for the read-only readiness check. Set `DJANGO_ALLOWED_HOSTS` to the public hostname. Keep `/readyz` exempt from HTTPS redirects.

```python
# config/middleware.py
from ipaddress import IPv4Address

from django.conf import settings


def alb_readiness(get_response):
    def middleware(request):
        if request.method == "GET" and request.path_info == "/readyz":
            host, _, port = request.META.get("HTTP_HOST", "").partition(":")
            if port == "8000":
                try:
                    address = IPv4Address(host)
                except ValueError:
                    pass
                else:
                    if address.is_private:
                        request.META["HTTP_HOST"] = settings.ALLOWED_HOSTS[0]
        return get_response(request)

    return middleware
```

```python
# Production settings, before SecurityMiddleware handles a request
if env.bool("DJANGO_ALB_HEALTH_CHECK", default=False):
    MIDDLEWARE = ["config.middleware.alb_readiness", *MIDDLEWARE]
```

## Migration gate

Save as `deploy/ecs/release.sh`. Run from `deploy/ecs/` after applying the reviewed candidate plan. Use the same region and hostname in both roots. Put the service inputs except `task_arn` in `service/prod.tfvars.json`. For S3, replace the override command with `["sh","-ec","python manage.py migrate --noinput && python manage.py collectstatic --noinput"]`.

```bash
#!/usr/bin/env bash
set -euo pipefail
inputs=service/prod.tfvars.json
region=$(jq -er '.region' "$inputs")
cluster=$(jq -er '.cluster_arn' "$inputs")
network=$(jq -ce '{awsvpcConfiguration:{subnets:.subnets,securityGroups:[.security_group_id],assignPublicIp:"DISABLED"}}' "$inputs")
arn=$(terraform -chdir=task output -raw candidate)
ecs() { aws ecs "$@" --region "$region" --output json; }
run=$(ecs run-task --cluster "$cluster" --launch-type FARGATE --count 1 \
    --task-definition "$arn" --network-configuration "$network" \
    --overrides '{"containerOverrides":[{"name":"web","command":["python","manage.py","migrate","--noinput"]}]}')
id=$(jq -er 'select((.failures | length) == 0) | .tasks[0].taskArn' <<<"$run")
ecs wait tasks-stopped --cluster "$cluster" --tasks "$id"
ecs describe-tasks --cluster "$cluster" --tasks "$id" |
    jq -e --arg arn "$arn" '(.failures | length) == 0 and
        .tasks[0].taskDefinitionArn == $arn and
        any(.tasks[0].containers[]; .name == "web" and .exitCode == 0)'
terraform -chdir=service plan -input=false -var-file=prod.tfvars.json \
    -var="task_arn=$arn" -out=release.tfplan
```

Use a fresh release workspace. Apply the new service plan only after a successful gate and plan review. Verify the service's PRIMARY deployment reports the candidate ARN and `COMPLETED`, then probe the public HTTPS endpoint. A stable service can be the result of an automatic rollback. For a manual rollback, plan the prior compatible ARN and retain the database schema. Give each selected worker a separate task and service without an ALB, using the same image digest and migration gate.
