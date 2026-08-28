## Why

The repository lacks reusable guidance for structuring backend applications with clear dependency direction, domain modeling boundaries, and composition rules. Teams and coding agents need one explicit convention that is inspired by established architectural practices without requiring a literal implementation of any one of them.

## What Changes

- Add the `clean-backend-architecture` engineering skill in English.
- Define the domain-centered layer model, Dependency Rule, ports and adapters, and Bootstrap as the Composition Root.
- Define a demand-driven backend directory map, semantic numbering rules, and LLM-oriented naming and navigability conventions.
- Describe responsibilities and decision criteria for domain elements, application policies and use cases, interface adapters, infrastructure implementations, and Bootstrap wiring.
- Define safe behavior for new backends and assessment-first, approved migration behavior for existing backends.
- Add the skill to the repository catalog with its pattern-bound applicability and material assumptions.

## Capabilities

### New Capabilities
- `clean-backend-architecture`: A reusable, opinionated backend architecture skill defining its layer boundaries, organization conventions, applicability limits, and safe adoption workflow.

### Modified Capabilities

- None.

## Impact

- Adds `.opencode/skills/engineering/clean-backend-architecture/SKILL.md`.
- Updates `README.md` to catalog the new engineering skill.
- Adds no application runtime dependencies, APIs, or changes to consumer repositories.
