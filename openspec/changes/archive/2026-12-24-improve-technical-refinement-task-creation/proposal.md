# Proposal

## Why

The `technical-refinement` skill already asks for GitHub Task issues and feature associations, but it does not prescribe stable task titles or require a final end-to-end verification that each issue has the intended parent relationship and required content and metadata. This can leave tasks inconsistently ordered or only partially published while appearing complete.

## What Changes

- Define task title identifiers that inherit a feature code when present and otherwise use a task-only sequence, ordered to suggest execution while preserving parallel work where dependencies allow.
- Require an explicit post-publication audit of issue type, title, content, parent feature relationship, project membership, dependencies, and applicable required metadata; report unresolved or failed checks rather than claiming completion.
- Update the published skill catalog version when the skill file changes.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `technical-refinement`: Specify task title identifiers and sequencing, native sub-issue association, and explicit verification of created task content and attributes.

## Impact

- `skills/technical-refinement/SKILL.md`: task naming and ordering guidance, plus publication verification requirements.
- `skills/index.json`: increment the `technical-refinement` version from `1` to `2` when the listed skill file changes.
- `openspec/specs/technical-refinement/spec.md`: requirements and scenarios for the refined task creation and verification behavior.
