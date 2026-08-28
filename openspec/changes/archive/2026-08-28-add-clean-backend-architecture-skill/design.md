## Context

The repository's skill conventions require domain placement, English frontmatter and applicability guidance, explicit applicability metadata, and catalog discoverability. `project-organization` already governs repository-level separation; this change defines a backend-internal architecture convention. See `proposal.md` for motivation and `specs/clean-backend-architecture/spec.md` for the capability contract.

## Goals / Non-Goals

**Goals:**
- Provide one self-contained, language-independent instruction set for new backend design and approved assessment of existing backends.
- Make dependency direction and ownership of abstractions unambiguous for both developers and LLM-assisted changes.
- Preserve pragmatic adoption by distinguishing mandatory boundaries from optional intermediate artifacts.
- Use a stable directory and naming convention that supports direct navigation to an architectural responsibility.

**Non-Goals:**
- Enforce a literal implementation of Clean Architecture, DDD, or Hexagonal Architecture.
- Require NestJS, TypeScript, any ORM, a message broker, or a DI library.
- Generate boilerplate, empty directories, or a fixed request-processing pipeline.
- Migrate an existing consumer repository as part of this change.

## Decisions

### Place the skill in the engineering domain as a pattern-bound convention

Create `.opencode/skills/engineering/clean-backend-architecture/SKILL.md` with `metadata.applicability: pattern-bound`. Its applicability section will make explicit that the convention requires the defined dependency boundaries and cannot be mechanically applied to incompatible or unapproved migrations.

`cross-project` was rejected because the convention intentionally constrains the architecture rather than adapting its central layer model to every repository. `tool-specific` was rejected because it does not require a named tool.

### Describe a five-part responsibility model rather than a source-literature implementation

The skill will lead with the phrase:

```text
Domain decides. Application orchestrates. Interface Adapters translate.
Infrastructure implements. Bootstrap assembles.
```

It will show that Domain is the innermost business core; Application depends only inward; Interface Adapters and Infrastructure may depend inward; and Bootstrap is the only Composition Root permitted to know all concrete pieces. It will attribute the origins of layer, tactical-modeling, port-boundary, and DI decisions separately.

This preserves the useful source concepts while avoiding false claims that every directory, term, or workflow is canonical Clean Architecture, DDD, or Hexagonal Architecture.

### Publish a possible-location directory map with semantic numbering

The skill will document this map as demand-driven locations:

```text
00-shared/
01-domain/
  01-entities/
  02-value_objects/
  03-domain_services/
  04-specifications/
  05-events/
02-application/
  01-ports/
  02-policies/
  03-use_cases/<feature>/<use_case>/
03-interface_adapters/
  01-view_models/
  02-presenters/
  03-input_parsers/
  04-output_formatters/
  05-input_validators/
  06-security/
  07-controllers/
  08-consumers/
  09-jobs/
04-infrastructure/
  persistence/ integrations/ messaging/ cache/ storage/ identity/ observability/ web/
05-bootstrap/
  01-config/
  02-di/
  03-modules/
  04-main/
```

Numbered child categories communicate distance from the core only where that ordering carries architectural meaning. Parallel Infrastructure categories deliberately remain unnumbered. `00-shared` remains flat until a justified generic, framework-independent, business-independent utility requires it.

An unnumbered, conventional directory layout was rejected because it loses an important navigational cue for LLMs. Requiring every directory was rejected because it turns the convention into scaffolding ceremony.

### Define decision rules at the places where classification errors occur

The skill will give concise positive and negative examples for:

- Entity, Value Object, Domain Service, Specification, and Domain Event.
- Input validator, Application policy, and Domain invariant.
- Application port, Infrastructure implementation, and Bootstrap binding.
- Input parser, presenter, view model, and output formatter.

These boundaries will include the explicit separation of Domain Events from Integration Events and state that the latter's transport concerns never enter Domain.

Keeping only the directory listing was rejected because it would leave common classification decisions to inference and make agent output less consistent.

### Require responsibility before intermediate abstraction

The skill will state that architectural layers are mandatory boundaries but parsers, formatters, presenters, view models, DTO-like objects, factories, and modules exist only when they add a concrete translation, representation, validation, or composition responsibility. It will preserve the distinction between Interface Adapters and Infrastructure even when a DI container removes manual factory code.

A mandatory request-to-response pipeline was rejected because simple endpoints would gain components with no behavior and unclear ownership.

### Separate new-project setup from existing-project migration

For new backends, the skill will create only locations justified by actual implementation. For existing backends, it will first inspect the current structure, identify dependencies and entrypoints, provide a proposed mapping, and await explicit approval before restructuring or changing references.

Direct reorganization was rejected because architecture migrations can silently break framework registration, imports, build paths, deployment configuration, and runtime composition.

## Risks / Trade-offs

- [The name could imply an authoritative Clean Architecture implementation] -> State near the beginning that the skill is an inspired convention and map individual decisions to their origins.
- [The comprehensive directory map could encourage boilerplate] -> Repeat the demand-driven rule and include examples of components that must not exist only for structural compliance.
- [The `shared` area can become a dumping ground] -> Define strict inclusion criteria and list prohibited, business- or framework-specific examples.
- [Language-neutral advice can be too abstract] -> Use a NestJS binding and module only as a clearly marked example of the broader Bootstrap rule.
- [Existing backends may have valid framework-specific constraints] -> Require assessment and approval before any migration action.

## Migration Plan

1. Add the pattern-bound engineering skill with the required frontmatter and English applicability section.
2. Add the catalog entry with its classification and material architecture assumptions.
3. Review the resulting skill against the capability scenarios, the repository authoring guide, and the existing `project-organization` boundary.
4. Do not modify consumer repositories; apply the skill's assessment-and-approval process when it is used later.
