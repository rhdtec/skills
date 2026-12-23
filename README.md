# Team Skills

A public catalog of reusable OpenCode skills for software engineering workflows.

Published skills live at `skills/<skill-id>/SKILL.md` and are listed in `skills/index.json`. The domain shown in the catalog is a classification, not a directory level. Each skill declares its applicability so users can determine whether its operating assumptions match their project before relying on it.

## Skill Catalog

| Skill | Domain | Applicability | Material Requirements |
| --- | --- | --- | --- |
| `terraform-state-management` | Infrastructure | Pattern-bound | Terraform, externally managed AWS S3 state bucket, branch-derived Kubernetes deployment model |
| `clean-backend-architecture` | Engineering | Pattern-bound | Backend that adopts the defined domain-centered dependency boundaries and Composition Root |
| `ionic-vue-mobile-architecture` | Engineering | Pattern-bound | Ionic Vue 3, TypeScript, and Composition API with `<script setup>` |
| `project-organization` | Engineering | Cross-project | Software repository; GitHub Actions workflows remain in `.github/workflows/` |
| `rest-api-conventions` | Engineering | Cross-project | Resource-oriented HTTP API documented with OpenAPI; excludes GraphQL, RPC, streaming, asynchronous-operation resources, and HTTP cache policy |
| `technical-refinement` | Engineering | Tool-specific | GitHub Projects, accessible feature and relevant repository context; GitHub writes require appropriate permissions |

## Using the remote catalog

Add the catalog base URL to the `skills` array in your OpenCode `opencode.json` configuration (project or user configuration):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "skills": [
    "https://raw.githubusercontent.com/rhdtec/skills/main/skills/"
  ]
}
```

OpenCode fetches `index.json` from that base URL. For each entry, it downloads the listed files from `<base-url>/<skill-name>/<file>`, for example `.../skills/rest-api-conventions/SKILL.md`. When a published skill file changes, increment that entry's `version` in `skills/index.json` so OpenCode refreshes its cached copy.

## Applicability

- **Cross-project**: Guidance that adapts across projects within its engineering domain.
- **Pattern-bound**: Guidance that requires a stated architecture or team operating model.
- **Tool-specific**: Guidance that requires a named tool or workflow.

Read a skill's `Applicability` section before using it. Pattern-bound and tool-specific skills identify assumptions and incompatible contexts there.

## Authoring

See [the skill authoring guide](docs/skill-authoring.md) before adding or revising a skill.
