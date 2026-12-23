# Design

## Context

The catalog publishes flat `skills/<id>/SKILL.md` directories through a versioned `skills/index.json` and documents classification and requirements in the README. Existing REST guidance is scoped to resource-oriented APIs and OpenAPI; it cannot be assumed for every integration. No GitHub integration or product repositories are present in this catalog, so runtime access and repository structure must be discovered in the target environment.

## Goals / Non-Goals

**Goals:**
- Define a portable agent workflow that turns an identified GitHub Project feature into reviewable cross-repository task proposals and then approved GitHub changes.
- Preserve independent OpenSpec cycles in each task's repository and make contract dependencies visible without constraining implementation sequencing unnecessarily.
- Make permissions, partial publication, retry behavior, and uncertainty explicit.

**Non-Goals:**
- Implement the feature, start per-repository OpenSpec workflows, or create a contract with detailed payloads during refinement.
- Require a fixed repository topology, prescribe a particular API protocol, or assume a specific authentication design.
- Build a GitHub integration service or add a new runtime dependency to this catalog.

## Decisions

### Use one GitHub-specific skill with explicit phases

Publish `technical-refinement` as a tool-specific skill. Its phases are: identify the feature and target project; collect evidence and resolve blocking questions; design an appropriately granular task graph; present it for approval; and publish and verify the approved plan. The skill uses available GitHub capabilities and local or accessible repository evidence rather than mandating one client. If the feature belongs to multiple projects, ask which one to use. This preserves portability while being honest that the workflow requires GitHub.

Alternative: publish a generic interviewer plus a separate GitHub wrapper. That adds indirection and overlaps with existing exploration tooling without delivering the requested end-to-end outcome.

### Use a task graph organized by responsibility

Each proposed task records a stable draft identifier, repository, objective, scope, acceptance criteria, evidence or relevant context, and predecessor identifiers. Tasks without a direct code-repository owner go to the feature repository. Identify the API provider, consumers, and any relevant endpoint boundaries from evidence; model each contract in the provider repository. Split by endpoint and responsibility when this produces independently actionable work, not by mechanically multiplying all tasks.

The contract task must make clear that its outcome is an agreed interface. Dependent provider and consumer implementation tasks can then proceed concurrently, using mocks or stubs where appropriate; independent preparatory work need not wait. Dependencies are not assertions about a finished implementation.

Alternative: one task per repository is simpler but obscures contract ownership, blocks useful parallelism, and can leave work too large. Fully specifying interfaces during refinement intrudes on the provider task's OpenSpec cycle.

### Separate planning, approval, and publication

Show the complete task graph and target project before any GitHub mutation. Explicit approval covers the presented plan; revise and reapprove material changes. After approval, create Task issues in the selected repositories, associate them with the feature, add each to the selected project, and record dependencies using available supported GitHub mechanisms. Check capabilities and permissions; do not silently substitute types or links. If a necessary operation is not supported, report it and obtain guidance rather than claiming success.

Alternative: automatically create issues during discovery. This risks publishing incomplete assumptions and conflicts with the user's OpenSpec-inspired approval gate.

### Treat publication as a resumable sequence

GitHub operations can partially succeed. Inspect existing feature/project work before proposing additions and before retrying; retain or report created issue links and per-operation outcomes, and propose completing missing associations rather than recreating issues. When a relationship cannot be expressed natively, report the limitation and request guidance rather than asserting the relationship exists. Never assume a write succeeded without checking its result.

Alternative: assume all operations form a transaction. Cross-repository issue and project operations cannot safely be treated as atomic.

### Integrate without coupling to other skills

Reference existing REST and repository conventions when applicable and available, but make the refinement workflow understandable on its own. Adapt the upstream grilling idea to evidence-first, focused decisions instead of importing wrappers or requiring automatic glossary/ADR edits. If substantial third-party text is reused, preserve its license and attribution; otherwise author original instructions.

## Risks / Trade-offs

- [Unavailable repositories or missing access can lead to incorrect ownership] → Identify evidence gaps, request access or clarification, and do not invent facts.
- [GitHub issue types, project membership, cross-repository links, or permissions vary] → Verify capabilities and report unsupported operations or partial success without silently changing the requested model.
- [Oversplitting creates dependencies without value] → Split only along real endpoints and participants when tasks are independently useful.
- [Contract-first can become a blanket implementation blocker] → Express dependencies per interface and distinguish preparatory work from work needing an agreed contract.
- [Similar or partially created tasks can be duplicated] → Inspect existing work and reconcile issue links on retry.
