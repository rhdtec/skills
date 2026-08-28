## Why

The repository needs a lightweight, consistent way to communicate whether a skill is broadly reusable, tied to an adopted operating pattern, or requires a specific tool. Without this convention, users can apply a skill outside its assumptions and contributors have no shared authoring model.

## What Changes

- Define a skill classification convention based on applicability: `cross-project`, `pattern-bound`, and `tool-specific`.
- Require skills to state their intended applicability and the assumptions that determine whether they can be used safely.
- Establish a domain-first repository organization under `.opencode/skills/`, keeping applicability as metadata rather than a top-level directory axis.
- Classify and clarify the existing `terraform-state-management` skill as a pattern-bound, high-risk infrastructure skill.
- Add English repository documentation that catalogs skills and explains the authoring convention for this private team repository.

## Capabilities

### New Capabilities
- `skill-conventions`: Defines how skills are organized, classified, documented, and evaluated for applicability.

### Modified Capabilities

- None.

## Impact

- Affects the repository README and skill documentation conventions.
- Affects frontmatter and applicability guidance in `.opencode/skills/infrastructure/terraform-state-management/SKILL.md`.
- Establishes a reusable pattern for future OpenCode skills without adding runtime dependencies or changing OpenCode configuration.
