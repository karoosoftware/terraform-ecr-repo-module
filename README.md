# AWS ECR Repository Module

This module creates a single AWS ECR repository with optional image retention cleanup.

Current module version path: `modules/aws/ecr-repo/0.1.0`

## What This Module Creates

- 1 ECR repository
- Optional lifecycle policy to expire images by count (`max_image_count > 0`)

## Usage

```hcl
module "ecr" {
  source = "git::ssh://git@github.com:karoosoftware/terraform-ecr-repo-module.git?ref=<commit-sha>"

  name                 = "margana-${var.environment}"
  max_image_count      = 30
  scan_on_push         = true
  image_tag_mutability = "MUTABLE"
  encryption_type      = "AES256"
}
```

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|----------|
| `name` | ECR repository name | `string` | n/a | yes |
| `image_tag_mutability` | `MUTABLE` or `IMMUTABLE` | `string` | `"MUTABLE"` | no |
| `scan_on_push` | Enable basic image scan on push | `bool` | `true` | no |
| `encryption_type` | `AES256` or `KMS` | `string` | `"AES256"` | no |
| `kms_key_arn` | KMS key ARN when `encryption_type = "KMS"` | `string` | `null` | no |
| `max_image_count` | Expire images beyond this count (`0` disables lifecycle policy) | `number` | `30` | no |

## Outputs

| Name | Description |
|------|-------------|
| `arn` | ARN of the ECR repository |
| `name` | Name of the ECR repository |
| `repository_url` | Repository URL used for docker login/tag/push |

## Notes

- `kms_key_arn` must be set when `encryption_type = "KMS"`.
- GitLab OIDC inputs and repository policy inputs were removed to keep this module focused and minimal.

## Release Process

- Open a pull request and let the Terraform validation workflow pass.
- Merge the change to `main`.
- Create and push a version tag, for example:

```bash
git tag v1.0.0
git push origin v1.0.0
```

- Pushing the tag triggers the release workflow and creates the GitHub release.
- Consume released versions from other Terraform repos by pinning the module source with `?ref=v1.0.0`.

## Prerequisites

- Terraform 1.x
- AWS provider configured in the root module
- IAM permissions to create ECR repositories and lifecycle policies
