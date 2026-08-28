## Context

The repository currently contains OpenSpec workflow skills and one infrastructure skill in the OpenCode-native `.opencode/skills/` tree. The Terraform skill is deliberately coupled to an AWS S3, branch-derived Kubernetes deployment pattern, while future skills may be broadly applicable across projects. See `proposal.md` for motivation.

## Goals / Non-Goals

**Goals:**
- Make a skill's applicability evident before it is used.
- Preserve domain-first discovery in the OpenCode skill tree.
- Establish a small, English-language authoring convention using the Terraform skill as the first pattern-bound example.
- Document the repository as a private team skill catalog.

**Non-Goals:**
- Support agent runtimes other than OpenCode.
- Add installation automation, publishing infrastructure, or external contribution processes.
- Generalize the existing Terraform operating model to other state backends or CI systems.
- Create a validator or enforcement tooling for skill metadata.

## Decisions

### Keep domain as the directory hierarchy

Skills remain under domain paths such as `infrastructure/` and `workflow/`. Applicability is orthogonal to the work domain, so it is recorded in frontmatter and documentation rather than used as a folder category. This makes skill discovery align with the task a user is performing.

Alternative considered: top-level `universal/` and `opinionated/` directories. Rejected because contributors would have to classify a skill before they could locate it by subject.

### Use a constrained applicability vocabulary

The convention defines three values: `cross-project`, `pattern-bound`, and `tool-specific`. The vocabulary is intentionally small so the catalog stays readable and classifications do not become subjective labels.

Alternative considered: a Boolean `universal` marker. Rejected because it cannot distinguish platform conventions from tool requirements and suggests portability stronger than the skill may actually have.

### Put applicability limits inside every skill

Each skill has an `Applicability` section near the beginning. Pattern-bound and tool-specific skills explicitly name unsupported contexts; cross-project skills state how repository conventions are incorporated. The frontmatter supports cataloging, while the body supplies operational detail at invocation time.

Alternative considered: catalog-only boundaries. Rejected because users and agents can invoke a skill without reading repository-level documentation.

### Establish the Terraform skill as the initial reference implementation

The Terraform skill is classified as `pattern-bound` and high-risk. Its applicability section makes its S3 backend, branch-environment, and namespaced Kubernetes assumptions explicit without broadening its operational contract.

Alternative considered: splitting generic Terraform safety guidance immediately. Rejected because no second backend or deployment pattern is currently in scope; premature abstraction would add documentation without validated use.

## Risks / Trade-offs

- [Classification drift as skills grow] -> Keep the vocabulary small and document the selection criteria in the authoring guide.
- [A metadata label is overlooked] -> Repeat material applicability limits in the skill body and repository catalog.
- [The Terraform skill is mistaken for universal Terraform guidance] -> State its pattern-bound classification and incompatible backend contexts prominently.
- [Future public distribution needs more governance] -> Keep this private-team convention minimal and revisit licensing, contribution rules, and packaging only when publication is planned.

## Migration Plan

1. Add the initial repository documentation and authoring guidance.
2. Classify the Terraform state-management skill and add its applicability boundaries.
3. Catalog existing OpenSpec workflow skills as tool-specific where applicable.
4. Apply the convention to each new skill as it is added.

Rollback consists of reverting the documentation and skill metadata changes; no runtime configuration or persisted data is changed.
