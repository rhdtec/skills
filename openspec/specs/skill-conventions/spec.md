# Skill Conventions Specification

## Purpose

Define a consistent, discoverable contract for authoring and safely selecting OpenCode skills in this repository.

## Requirements

### Requirement: Skills are organized by engineering domain
The repository SHALL store each published skill in `skills/<skill-id>/SKILL.md` and list it in `skills/index.json`. Domain SHALL be documented as a catalog classification, not represented by another physical directory level. Applicability SHALL NOT be represented as the top-level directory structure.

#### Scenario: Adding a pattern-bound infrastructure skill
- **WHEN** a contributor adds a Terraform skill that follows a team deployment pattern
- **THEN** the skill is stored at `skills/terraform-state-management/SKILL.md`, listed in `skills/index.json`, and classified as infrastructure in the repository catalog

### Requirement: Skills declare applicability
Each repository skill SHALL declare one `metadata.applicability` value: `cross-project`, `pattern-bound`, or `tool-specific`.

`cross-project` SHALL identify guidance intended to adapt across projects in its domain. `pattern-bound` SHALL identify guidance that requires a stated architecture or operating model. `tool-specific` SHALL identify guidance that requires a named tool or workflow.

#### Scenario: Classifying an adopted platform pattern
- **WHEN** a skill requires a specific state backend and deployment environment model
- **THEN** the skill declares `metadata.applicability: pattern-bound`

### Requirement: Skills state safe applicability boundaries
Each skill SHALL include an English applicability section that identifies its intended context and material assumptions. A pattern-bound or tool-specific skill SHALL identify incompatible contexts in which it MUST NOT be used.

#### Scenario: Preventing incompatible Terraform state guidance
- **WHEN** a user works with Terraform Cloud or an unsupported state backend
- **THEN** the Terraform state-management skill identifies that its AWS S3 deployment model does not apply

### Requirement: Repository documentation exposes skill classification
The repository documentation SHALL catalog each included skill with its domain, applicability classification, and material requirements, and SHALL describe the applicability vocabulary and authoring layout. The README SHALL identify the public raw-GitHub catalog URL and show how to configure OpenCode to consume it.

#### Scenario: Selecting a skill from the catalog
- **WHEN** a team member reviews the repository catalog
- **THEN** they can determine whether a listed skill is cross-project, pattern-bound, or tool-specific before opening its full instructions

#### Scenario: Cataloging the Ionic Vue mobile architecture skill
- **WHEN** the `ionic-vue-mobile-architecture` skill is added to the repository
- **THEN** the catalog identifies it as an engineering, pattern-bound skill and states its Ionic Vue 3, TypeScript, and Composition API requirements

#### Scenario: Configuring OpenCode to consume the catalog
- **WHEN** a user configures OpenCode with `https://raw.githubusercontent.com/rhdtec/skills/main/skills/` as a skills source
- **THEN** the README explains that OpenCode fetches `index.json` from that base URL and resolves each listed file below `<base-url>/<skill-name>/`

### Requirement: Catalog versions track skill file changes
Each remote catalog entry SHALL declare a version and list every file required by the skill. Contributors SHALL increment the entry's version whenever any listed skill file changes, so OpenCode can refresh its cached copy.

#### Scenario: Updating a published skill
- **WHEN** a contributor changes a file listed for a published skill
- **THEN** the contributor increments that skill's version in `skills/index.json` and keeps the entry's file paths relative and inside the skill directory

### Requirement: Repository-local tooling stays outside the remote catalog
The remote catalog SHALL publish only skills listed in `skills/index.json`; repository-local tooling under `.agents/skills/` SHALL NOT be included unless explicitly added as a catalog entry.

#### Scenario: Keeping OpenSpec tooling local
- **WHEN** OpenSpec workflow skills are maintained under `.agents/skills/`
- **THEN** they remain available as repository-local tooling and are not fetched through the public remote catalog
