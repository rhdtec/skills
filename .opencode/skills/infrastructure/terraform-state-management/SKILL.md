---
name: terraform-state-management
description: Manage Terraform remote state with an AWS S3 backend, branch-derived environments, and Kubernetes namespaces. Use when working on Terraform backends, state keys, terraform init, state operations, GitHub Actions deployment configuration, or namespaced Kubernetes infrastructure.
license: MIT
compatibility: Requires Terraform with S3 backend support and an externally managed S3 state bucket.
metadata:
  applicability: pattern-bound
  stateBackend: aws-s3
  locking: s3-native-lockfile
  risk-level: high
---

# Terraform State Management

Use this skill for Terraform state configuration and operations. It defines a safe, branch-aware remote-state contract that can be reused by projects deploying namespaced Kubernetes resources.

## Applicability

Use this skill only for Terraform repositories that use an externally managed AWS S3 state bucket, native S3 lockfiles, branch-derived environments, and namespaced Kubernetes deployments.

Do not use this skill for Terraform Cloud, Terraform Enterprise, non-S3 backends, DynamoDB-based state locking, Terraform workspaces, cluster-wide infrastructure, or deployment models that do not derive an environment from a Git branch.

## Scope

This Terraform repository manages Kubernetes resources from the application namespace onward:

- `namespace`: namespace, RBAC, resource quotas, limit ranges, and application service accounts.
- `application`: namespaced application resources, such as deployments, services, ingress, config maps, referenced secrets, and autoscaling.

Do not manage the following here:

- AWS accounts, credentials, or the S3 state bucket.
- Kubernetes clusters, nodes, networking, storage classes, ingress controllers, or other cluster-wide add-ons.

The S3 bucket is a pre-existing external dependency. Its access is supplied by the repository's CI secret and identity management.

## Backend Contract

Declare the backend with no values in Terraform code:

```hcl
terraform {
  backend "s3" {}
}
```

Do not commit the backend bucket, key, region, credentials, or environment-specific backend configuration in `.tf` files, committed `.tfvars` files, or backend config files.

Every automated initialization MUST use `-reconfigure` and pass all backend values explicitly:

```bash
terraform init -reconfigure \
  -backend-config="bucket=${TF_STATE_BUCKET}" \
  -backend-config="key=${APPLICATION_NAME}/${ENVIRONMENT}/${COMPONENT}/terraform.tfstate" \
  -backend-config="region=${AWS_REGION}" \
  -backend-config="encrypt=true" \
  -backend-config="use_lockfile=true"
```

Use native S3 locking only. Do not configure or introduce a DynamoDB lock table. Do not use Terraform workspaces: the state key is the sole environment-selection mechanism.

## State Key Contract

Every state key MUST use this format:

```text
<application-name>/<environment>/<component>/terraform.tfstate
```

For this repository, examples are:

```text
falamiudo-api/main/namespace/terraform.tfstate
falamiudo-api/main/application/terraform.tfstate
falamiudo-api/feature-acme-<hash>/namespace/terraform.tfstate
falamiudo-api/feature-acme-<hash>/application/terraform.tfstate
```

`COMPONENT` is an explicit, stable boundary. The supported initial values are `namespace` and `application`. Never combine unrelated components into an existing state merely to avoid creating another state file.

Apply `namespace` before `application` for the same application and environment. Each component retains its own state and S3 lock.

## Branch-Derived Environments

Keep the Git branch and deployment environment distinct:

- `BRANCH_NAME` is the original Git branch, for example `feature/acme`.
- `ENVIRONMENT` is the normalized, DNS-safe deployment identifier.
- `KUBERNETES_NAMESPACE` is `${ENVIRONMENT}-${APPLICATION_NAME}`.

`main` and `develop` map directly to `main` and `develop`. All other branches MUST:

1. Convert to lowercase.
2. Replace one or more non-alphanumeric characters with `-`.
3. Remove leading and trailing `-` characters.
4. Append `-` and the first eight hexadecimal characters of the SHA-256 hash of the original branch name.
5. Truncate the readable prefix so `${ENVIRONMENT}-${APPLICATION_NAME}` remains a valid Kubernetes DNS label of at most 63 characters.

The hash prevents collisions. For example, `feature/acme`, `feature_acme`, and `feature-acme` share a readable prefix but MUST resolve to different environments.

GitHub Actions runners use Bash and provide `sha256sum`. The following reference implementation computes a consistent namespace-safe environment:

```bash
normalize_dns_label() {
  printf '%s' "$1" \
    | tr '[:upper:]' '[:lower:]' \
    | sed -E 's/[^a-z0-9]+/-/g; s/^-+//; s/-+$//'
}

APPLICATION_NAME="$(normalize_dns_label "${APPLICATION_NAME:?APPLICATION_NAME is required}")"
BRANCH_NAME="${BRANCH_NAME:?BRANCH_NAME is required}"

if [[ -z "${APPLICATION_NAME}" || ${#APPLICATION_NAME} -gt 61 ]]; then
  printf '%s\n' 'APPLICATION_NAME must be a DNS-safe label of 1 to 61 characters.' >&2
  exit 1
fi

if [[ "${BRANCH_NAME}" == "main" || "${BRANCH_NAME}" == "develop" ]]; then
  ENVIRONMENT="${BRANCH_NAME}"
else
  readable_name="$(normalize_dns_label "${BRANCH_NAME}")"
  readable_name="${readable_name:-branch}"
  branch_hash="$(printf '%s' "${BRANCH_NAME}" | sha256sum | cut -c1-8)"
  max_prefix_length=$((63 - ${#APPLICATION_NAME} - 10))

  if (( max_prefix_length < 1 )); then
    printf '%s\n' 'APPLICATION_NAME leaves no room for an environment identifier.' >&2
    exit 1
  fi

  ENVIRONMENT="${readable_name:0:max_prefix_length}-${branch_hash}"
fi

KUBERNETES_NAMESPACE="${ENVIRONMENT}-${APPLICATION_NAME}"

if [[ ${#KUBERNETES_NAMESPACE} -gt 63 ]]; then
  printf '%s\n' 'KUBERNETES_NAMESPACE must not exceed 63 characters.' >&2
  exit 1
fi
```

Use the same computed `ENVIRONMENT` and `KUBERNETES_NAMESPACE` throughout the deployment. Do not independently normalize the branch in Terraform, shell scripts, or Kubernetes manifests.

For GitHub Actions, provide `BRANCH_NAME` explicitly from the deployment branch. Do not accidentally use a pull-request merge reference as an environment identity.

## Required S3 Preconditions

The external state bucket MUST provide:

- Versioning, so a previous state version can be recovered.
- Server-side encryption and `encrypt=true` during backend initialization.
- HTTPS-only access.
- IAM least privilege scoped to the application's permitted key prefixes.
- Permissions for S3 native lockfiles next to the permitted state keys.

Do not attempt to create, modify, or destroy this bucket from this repository's Terraform.

## Safe Operations

Before `plan` or `apply`, verify all of the following:

- `APPLICATION_NAME`, `ENVIRONMENT`, and `COMPONENT` are non-empty.
- `COMPONENT` is an allowed component.
- The resulting key matches the state key contract.
- The resulting namespace is DNS-safe and no longer than 63 characters.
- The initialized backend corresponds to the intended application, branch-derived environment, and component.

Do not run concurrent `apply` operations against the same state key. S3 locking prevents unsafe writes but does not make concurrent deployment intent safe.

Treat `terraform state mv`, `terraform state rm`, `terraform import`, and `terraform force-unlock` as exceptional operations. Before any of them:

1. Inspect the initialized backend and current state with read-only commands.
2. Explain the resource addresses, target state key, expected result, and recovery path.
3. Save a state snapshot to a secure, untracked location. Never print it or upload it as a CI artifact because state can contain sensitive values.
4. Obtain explicit user approval before the mutating command.
5. Run `terraform plan` or equivalent verification immediately afterward.

Never use `force-unlock` merely to bypass an active deployment. Confirm that the original operation is no longer running and identify the exact lock before removing it.

## Branch Environment Lifecycle

Branch-derived environments are disposable only after their workloads are deliberately removed. Before deleting a branch environment:

1. Select its exact computed `ENVIRONMENT`; do not reconstruct it approximately.
2. Destroy or remove the intended namespaced resources through the relevant component state.
3. Confirm that the Kubernetes namespace and application resources are gone when deletion is intended.
4. Retain the versioned S3 state unless an approved retention policy explicitly permits removal.

Never point a new branch at an old branch's state key. A branch rename or replacement is a new environment unless an explicit, reviewed state migration is required.
