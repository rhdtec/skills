# Skill Authoring Guide

## Purpose

This guide defines the minimum conventions for skills maintained in this private team repository.

## Placement

Place each skill below `.opencode/skills/<domain>/<skill-name>/SKILL.md`. Choose the domain based on the engineering work the skill supports, such as `infrastructure`, `engineering`, or `workflow`.

Do not organize skills by how broadly they apply. Applicability is an attribute of a skill, not a domain.

## Required Frontmatter

Every skill must use a lowercase, hyphen-separated `name` that matches its directory name. It must include an English `description` that states what the skill does and when it should be used.

Add one of the following values to `metadata.applicability`:

- `cross-project`: Applies across projects in the domain and adapts to repository conventions.
- `pattern-bound`: Requires a stated architecture, platform pattern, or team operating model.
- `tool-specific`: Requires a named tool or workflow.

Use `compatibility` to name material runtime or tool requirements. Add further metadata only when it provides stable, useful context.

## Applicability Section

Every skill must include an English `## Applicability` section near the beginning of its body.

For a `cross-project` skill, state how it incorporates repository-specific conventions.

For a `pattern-bound` or `tool-specific` skill, state:

- The intended context and material assumptions.
- Contexts in which the skill must not be used.
- Any required tools, platforms, or operating models that are not obvious from the skill name.

## Examples

### Cross-project

```yaml
metadata:
  applicability: cross-project
```

Use for a code-review skill that follows the target repository's language, test, and style conventions.

### Pattern-bound

```yaml
metadata:
  applicability: pattern-bound
```

Use for a Terraform state-management skill that requires an AWS S3 backend and a branch-derived Kubernetes deployment model.

### Tool-specific

```yaml
metadata:
  applicability: tool-specific
```

Use for an OpenSpec workflow skill that requires the OpenSpec CLI.
