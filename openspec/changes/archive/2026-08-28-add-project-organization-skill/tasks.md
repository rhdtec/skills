## 1. Add the Skill

- [x] 1.1 Create the cross-project repository-organization skill under `.opencode/skills/engineering/` with compliant frontmatter and an English applicability section; verify its location, name, and `metadata.applicability` follow `docs/skill-authoring.md`
- [x] 1.2 Document the required `01-application/` and `02-infrastructure/` boundaries, application-local Docker tooling, IaC-only infrastructure, and GitHub workflow exception; verify every scenario in `specs/project-organization/spec.md` is addressed
- [x] 1.3 Add safe new-repository and existing-repository guidance that requires inventory and confirmation before migration; verify the skill does not authorize unconfirmed moves in established repositories

## 2. Catalog and Validate

- [x] 2.1 Add the new engineering skill to the README skill catalog with its cross-project applicability and material requirements; verify the entry matches the skill frontmatter
- [x] 2.2 Validate the change artifacts with `openspec validate add-project-organization-skill --strict` and resolve any reported issues
