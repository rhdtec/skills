---
name: project-organization
description: Organize software repositories into application and Infrastructure as Code areas. Use when creating a project layout or assessing a repository structure.
license: MIT
compatibility: Any software repository; GitHub Actions workflows remain in the GitHub-required path.
metadata:
  applicability: cross-project
---

# Project Organization

Use this skill to establish or assess a language-independent project layout. It separates application development from Infrastructure as Code without prescribing frameworks, languages, or internal directories.

## Applicability

Use this skill for software repositories that need the team's standard top-level layout. Adapt the contents below the required directories to the target repository's language, framework, and tooling conventions.

Do not use this skill to infer a migration for an existing repository without first inspecting its layout and obtaining the user's explicit approval for proposed file moves.

## Required Layout

Every organized repository MUST have these top-level directories:

```text
repository/
├── 01-application/
└── 02-infrastructure/
```

`01-application/` contains everything needed primarily to develop, test, run locally, and package the application. This includes application source code, tests, application-local configuration, the application's `Dockerfile`, and Docker Compose files used for local development.

`02-infrastructure/` contains only Infrastructure as Code and its supporting configuration. Examples include Terraform, Kubernetes manifests, and Ansible. Do not place application source code, local-development Compose files, application Dockerfiles, or CI/CD workflows there.

## Root Exceptions

Keep GitHub Actions workflows in `.github/workflows/`; GitHub requires this path. CI/CD automation is not Infrastructure as Code for the purpose of this layout.

Repository metadata may remain at the root, including `README.md`, `.gitignore`, license files, and platform-required configuration directories.

## Workflow

### New or Empty Repositories

When asked to establish the layout in a new or empty repository:

1. Create `01-application/` and `02-infrastructure/`.
2. Place application artifacts in `01-application/`.
3. Place IaC artifacts in `02-infrastructure/` only when the project has them.
4. Keep GitHub Actions workflows in `.github/workflows/`.

Do not invent language-specific subdirectories or infrastructure tooling that the project does not need.

### Existing Repositories

When asked to apply the layout to a repository that already has files:

1. Inspect the existing structure and identify application artifacts, local-development tooling, IaC, root metadata, and platform-required paths.
2. Present a concrete proposed mapping before making any structural change.
3. Wait for explicit user confirmation before creating directories, moving files, or changing paths referenced by scripts, documentation, CI/CD, or tooling.
4. After approval, make the approved moves and update affected references together.

If an artifact's responsibility is unclear, ask the user rather than classifying it by file type alone.

## Classification Examples

```text
01-application/
├── src/
├── tests/
├── Dockerfile
├── compose.yaml
└── .env.example

02-infrastructure/
├── terraform/
├── kubernetes/
└── ansible/

.github/
└── workflows/
```

A Docker Compose file that provides a database, queue, or other dependency for local application development belongs in `01-application/`. Kubernetes manifests that describe deployed resources belong in `02-infrastructure/`.
