## Context

The repository already maintains domain-organized OpenCode skills with frontmatter, applicability metadata, an English applicability section, and a README catalog entry. See `proposal.md` for motivation and `specs/project-organization/spec.md` for the behavioral contract.

## Goals / Non-Goals

**Goals:**

- Add a reusable, language-independent skill that makes the two required project boundaries explicit.
- Keep the instructions safe for both empty and established repositories.
- Preserve externally required repository paths such as `.github/workflows/`.

**Non-Goals:**

- Prescribing a programming language, framework, IaC tool, or internal layout below either required directory.
- Moving files, creating a project layout, or making any repository change without a user request and confirmation when migration is involved.
- Replacing GitHub Actions conventions with a directory under `02-infrastructure/`.

## Decisions

### Place the skill in the engineering domain

Create the skill under `.opencode/skills/engineering/` with `metadata.applicability: cross-project`.

This classifies the work as an engineering practice that adapts across languages rather than as an infrastructure-only pattern. An infrastructure domain placement was considered, but would incorrectly imply that `01-application/` is outside its concern.

### Make the two numbered directories mandatory and their contents responsibility-based

The skill will state that `01-application/` contains everything needed to develop, test, run locally, and package the application. `02-infrastructure/` contains only IaC and its supporting configuration.

This preserves the required top-level contract without imposing framework-specific child directories. A type-based model that places all Docker assets in infrastructure was rejected because local Compose configuration directly supports application development.

### Treat platform paths as explicit exceptions

The skill will list `.github/workflows/` as the GitHub-required home for CI/CD and permit root metadata files. It will explicitly prohibit classifying GitHub workflows as IaC merely because they automate delivery.

### Separate creation from migration behavior

For a new or empty repository, the skill may establish the layout directly when asked. For an existing repository, it must first inventory relevant files, describe the proposed mapping, and wait for explicit approval before moving anything.

This avoids destructive or surprising structural changes. Fully automatic migration was rejected because file ownership and existing deployment conventions cannot be inferred safely.

## Risks / Trade-offs

- [A broad definition of application-local tooling can cause inconsistent placement] -> Define the decision criterion as whether the artifact is needed primarily to develop, test, run locally, or package the application.
- [Infrastructure tools vary by project] -> Name Terraform, Kubernetes, and Ansible as examples rather than an exhaustive allowlist.
- [Existing repositories may have valid platform-specific root paths] -> Require inspection and approval before migration, and retain platform-required paths as exceptions.

## Migration Plan

1. Add the engineering-domain skill with the agreed frontmatter and applicability boundary.
2. Add the skill to the repository catalog.
3. Review the skill text against the specification scenarios.
4. No migration of consumer repositories is part of this change; future uses of the skill assess each repository individually.
