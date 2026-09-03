# Skill Conventions Specification

## Purpose

Define a consistent, discoverable contract for authoring and safely selecting OpenCode skills in this repository.

## Requirements

### Requirement: Skills are organized by engineering domain
The repository SHALL organize skills below `.opencode/skills/` by their engineering domain. Applicability classification SHALL NOT be represented as the top-level directory structure.

#### Scenario: Adding a pattern-bound infrastructure skill
- **WHEN** a contributor adds a Terraform skill that follows a team deployment pattern
- **THEN** the skill is placed in the infrastructure domain rather than in a directory named for its applicability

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
The repository documentation SHALL catalog each included skill with its domain, applicability classification, and material requirements. The documentation SHALL describe the applicability vocabulary for future skill authors.

#### Scenario: Selecting a skill from the catalog
- **WHEN** a team member reviews the repository catalog
- **THEN** they can determine whether a listed skill is cross-project, pattern-bound, or tool-specific before opening its full instructions

#### Scenario: Cataloging the Ionic Vue mobile architecture skill
- **WHEN** the `ionic-vue-mobile-architecture` skill is added to the repository
- **THEN** the catalog identifies it as an engineering, pattern-bound skill and states its Ionic Vue 3, TypeScript, and Composition API requirements
