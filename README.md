# Team Skills

An internal catalog of reusable OpenCode skills for software engineering workflows.

Skills live under `.opencode/skills/` and are organized by engineering domain. Each skill declares its applicability so users can determine whether its operating assumptions match their project before relying on it.

## Skill Catalog

| Skill | Domain | Applicability | Material Requirements |
| --- | --- | --- | --- |
| `terraform-state-management` | Infrastructure | Pattern-bound | Terraform, externally managed AWS S3 state bucket, branch-derived Kubernetes deployment model |
| `clean-backend-architecture` | Engineering | Pattern-bound | Backend that adopts the defined domain-centered dependency boundaries and Composition Root |
| `ionic-vue-mobile-architecture` | Engineering | Pattern-bound | Ionic Vue 3, TypeScript, and Composition API with `<script setup>` |
| `project-organization` | Engineering | Cross-project | Software repository; GitHub Actions workflows remain in `.github/workflows/` |
| `rest-api-conventions` | Engineering | Cross-project | Resource-oriented HTTP API documented with OpenAPI; excludes GraphQL, RPC, streaming, asynchronous-operation resources, and HTTP cache policy |
| `openspec-apply-change` | Workflow | Tool-specific | OpenSpec CLI |
| `openspec-archive-change` | Workflow | Tool-specific | OpenSpec CLI |
| `openspec-explore` | Workflow | Tool-specific | OpenSpec CLI |
| `openspec-propose` | Workflow | Tool-specific | OpenSpec CLI |
| `openspec-sync-specs` | Workflow | Tool-specific | OpenSpec CLI |
| `openspec-update-change` | Workflow | Tool-specific | OpenSpec CLI |

## Applicability

- **Cross-project**: Guidance that adapts across projects within its engineering domain.
- **Pattern-bound**: Guidance that requires a stated architecture or team operating model.
- **Tool-specific**: Guidance that requires a named tool or workflow.

Read a skill's `Applicability` section before using it. Pattern-bound and tool-specific skills identify assumptions and incompatible contexts there.

## Authoring

See [the skill authoring guide](docs/skill-authoring.md) before adding or revising a skill.
