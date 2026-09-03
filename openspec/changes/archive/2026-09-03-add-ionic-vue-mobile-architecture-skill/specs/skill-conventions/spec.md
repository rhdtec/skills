## MODIFIED Requirements

### Requirement: Repository documentation exposes skill classification
The repository documentation SHALL catalog each included skill with its domain, applicability classification, and material requirements. The documentation SHALL describe the applicability vocabulary for future skill authors.

#### Scenario: Selecting a skill from the catalog
- **WHEN** a team member reviews the repository catalog
- **THEN** they can determine whether a listed skill is cross-project, pattern-bound, or tool-specific before opening its full instructions

#### Scenario: Cataloging the Ionic Vue mobile architecture skill
- **WHEN** the `ionic-vue-mobile-architecture` skill is added to the repository
- **THEN** the catalog identifies it as an engineering, pattern-bound skill and states its Ionic Vue 3, TypeScript, and Composition API requirements
