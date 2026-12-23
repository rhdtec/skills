# Proposal

## Why

Features tracked in GitHub Projects can span multiple repositories, but this catalog has no reusable workflow for turning them into coordinated, appropriately sized technical tasks. Teams need contract-first decomposition that makes parallel implementation possible without prematurely designing API payloads or replacing repository-local OpenSpec cycles.

## What Changes

- Add a `technical-refinement` skill that examines a feature and available repository evidence, identifies affected boundaries, and interviews the user about material unresolved decisions.
- Propose repository-owned GitHub Task issues, including contract-modeling tasks in API provider repositories, and split work by endpoint when evidence and useful independence justify it.
- Review the complete task plan with the user and obtain explicit approval before creating issues or modifying GitHub Project items and links.
- After approval, create and associate tasks with their feature and the same GitHub Project, recording dependencies and reporting any incomplete operations.
- Publish the skill through the existing remote catalog and README without changing existing skill behavior.

## Capabilities

### New Capabilities

- `technical-refinement`: Evidence-based, contract-first decomposition of a GitHub Project feature into approved, traceable tasks across repositories.

### Modified Capabilities

None.

## Impact

- New published skill under `skills/technical-refinement/`, a versioned entry in `skills/index.json`, and an entry in the README catalog.
- The skill relies on available GitHub access and permissions for reading feature context and, only after approval, creating and connecting issues and project items. It must surface access or platform limitations.
- Existing `rest-api-conventions` guidance may inform applicable REST work; the skill does not require REST, design API payloads, or execute downstream OpenSpec changes.
