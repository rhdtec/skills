# Tasks

## 1. Technical refinement skill

- [x] 1.1 Create `skills/technical-refinement/SKILL.md` with matching frontmatter, English description, tool-specific applicability, and GitHub access boundaries; verify it meets `docs/skill-authoring.md`.
- [x] 1.2 Describe feature/project identification, evidence-based inspection of relevant repositories, focused clarification, and handling inaccessible context; verify the multiple-project and missing-repository scenarios against the skill instructions.
- [x] 1.3 Define task ownership and a task-plan format with scope, acceptance criteria, context, dependencies, and downstream OpenSpec handoff; verify code-owned and planning-owned examples.
- [x] 1.4 Define provider-owned contract tasks, evidence-based endpoint splitting, and per-contract dependencies that enable parallel implementation without designing payloads; verify both two-endpoint and uncertain-endpoint scenarios.
- [x] 1.5 Define the approval gate and post-approval GitHub publication, including Task type, feature association, same-project membership, dependency links, capability checks, partial failures, and retry reconciliation; verify rejection, unsupported type, project-add failure, and retry scenarios.

## 2. Catalog publication

- [x] 2.1 Add the skill and all required files to `skills/index.json` with an initial version; parse the JSON and verify all indexed paths exist beneath the skill directory.
- [x] 2.2 Add the skill's domain, tool-specific classification, and GitHub requirements to the README catalog; verify consistency with the skill frontmatter and applicability section.

## 3. Integration verification

- [x] 3.1 Review the complete skill against every scenario in `specs/technical-refinement/spec.md`, including the no-write-before-approval boundary and preserving separate repository OpenSpec cycles; record any gaps and fix them.
- [x] 3.2 Validate the OpenSpec change and catalog consistency using available local checks; confirm no unrelated skills or published contract files were changed.
