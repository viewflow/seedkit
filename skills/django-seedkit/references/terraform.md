# Terraform for AWS deployments

Use with `references/deploy-ecs.md`. For an existing project, reuse its provider constraints, state backend, naming and network modules. Ask which resources the operator manages and reference those by ID or ARN. Keep each environment in its own state.

## Layout

Use two independent root modules under `deploy/ecs/`. The `task` root registers a candidate image. The `service` root accepts a task definition ARN only after the migration for that exact revision succeeds. Give each root a separate state key. Include this in each root's `versions.tf`.

```hcl
terraform {
  required_version = ">= 1.10, < 2.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
  backend "s3" {}
}

provider "aws" {
  region = var.region
}

variable "region" {
  type = string
}
```

Use an existing private, versioned state bucket with encryption and locking. Write an example backend file for each root. Replace the environment and root in the key. Use a separate IAM role per environment with temporary credentials. Grant access to the state object and its lock file.

```hcl
bucket       = "example-terraform-state"
key          = "shop/production/task/terraform.tfstate"
region       = "us-east-1"
encrypt      = true
use_lockfile = true
```

Keep application secrets in Secrets Manager. Pass only secret ARNs into Terraform. A `sensitive` variable still enters state. Ignore these files in Git and in the Docker build context.

```gitignore
**/.terraform/
**/*.tfstate*
**/*.tfvars
**/*.tfvars.json
**/*.tfplan
**/*.backend.hcl
```

Commit each root's `.terraform.lock.hcl` and example inputs with non-secret placeholders. List the required outputs from the existing network, IAM and database stacks in the README.

## Local checks

From `deploy/ecs/`, use [backend-free validation](https://developer.hashicorp.com/terraform/cli/commands/validate). Initial provider installation needs the registry or a provider mirror.

```sh
set -eu
terraform fmt -check -recursive
for root in task service; do
    terraform -chdir="$root" init -backend=false -input=false
    terraform -chdir="$root" validate
done
```

## Operator release

Initialize each root with its own `terraform -chdir=task init -reconfigure -backend-config=prod.backend.hcl` or equivalent for `service`. Review a saved plan for the task root first. Apply that plan, run the migration gate in `references/deploy-ecs.md`, then review the service plan and verify its exact task ARN before applying it. Serialize releases across both roots. Keep saved plans private and discard them after use.
