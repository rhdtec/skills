# Design

## Context

See `proposal.md` for the motivation and `specs/technical-refinement/spec.md` for the behavior contract. The current skill already requires GitHub Task issues, feature associations, project membership, dependency tracking, and reporting partial publication. The repository has no GitHub client or product repository; the skill must use capabilities available in the invoking environment and inspect the target project's actual conventions.

## Goals / Non-Goals

**Goals:**
- Make task titles traceable to their source feature and useful as a suggested execution ordering.
- Preserve dependency-based parallelism and native GitHub parent-child sub-issue relationships.
- Make publication completion depend on checking persisted issue content, required metadata, and relationships.
- Keep the remote skill catalog cache version synchronized with the changed skill file.

**Non-Goals:**
- Require sequential execution of tasks whose dependency graph allows parallel work.
- Invent repository-wide metadata requirements or use textual mentions as substitutes for native issue relationships.
- Change unrelated catalog entries, README descriptions, GitHub integrations, or repository-local OpenSpec behavior.

## Decisions

### Derive title identifiers from explicit feature codes

Use an explicit code present on the feature according to its title or established project convention. Prefix each task title with `[<feature-code>-Tnn]`; when no feature code exists, use `[Tnn]`. The task sequence is zero-padded to at least two digits. Do not treat the GitHub issue number as a feature code when the feature has no explicit code.

Assign numbers in a deterministic topological ordering so every prerequisite appears earlier. The numeric order is a suggestion, not a dependency: the approved dependency graph remains authoritative, and independent tasks may execute concurrently. If a material plan revision changes the ordering or identifiers after approval, present the revised titles and obtain renewed approval before publication.

Alternative: use only GitHub issue numbers. Rejected because they do not express the requested feature-to-task code relationship or suggested order, and may not correspond to a feature's own identifier.

### Require a native sub-issue relationship and verify it

Create and verify the feature-to-task association as a native parent-child sub-issue relationship. A textual feature URL or mention in the task body is useful context but does not prove that relationship. Since repositories and available GitHub operations can differ, check support and permissions for the actual feature and target repositories before relying on the operation. If native association is unavailable or fails, report the issue link and missing relationship, request guidance, and keep publication marked partial rather than silently substituting another relationship.

Alternative: accept a body reference or project membership as equivalent. Rejected because neither establishes the requested parent-child relationship.

### Audit persisted issue state against the approved plan

Before declaring publication complete, inspect each created task after creation and relationship operations. Compare its Task type, title identifier, body content, repository, native parent, project membership, dependency links, and applicable required metadata against the approved plan and target repository/project conventions. Discover required fields and allowed values from the actual project and repository configuration or ask the user; do not assume fields such as labels, assignees, priority, iteration, or milestone are universally required. Do not invent missing values. Report each unchecked or failed requirement with the issue link, and request guidance when a required value or operation is unavailable.

Alternative: treat successful mutation responses as sufficient. Rejected because a successful create does not prove later updates or relationships persisted, and publication can partially succeed.

### Increment only the changed skill's catalog version

When `skills/technical-refinement/SKILL.md` changes, increment only the `technical-refinement` entry's version in `skills/index.json` from `1` to `2`, consistent with `docs/skill-authoring.md`. Leave the README catalog description unchanged unless the skill's applicability or material requirements change; this proposal changes operational behavior, not those catalog facts.

## Risks / Trade-offs

- [Feature-code extraction may be ambiguous] -> Use an explicit identifier or established project convention; ask rather than infer a code from an issue number or arbitrary title text.
- [A valid topological order may make independent tasks appear serial] -> State in the skill that sequence numbers are hints only and keep dependencies explicit as the sole source of blocking relationships.
- [Native sub-issue support or permissions may vary, especially across repositories] -> Verify capability and persisted relationship; report partial publication without a textual substitute.
- [Project-specific required fields may not be discoverable] -> Inspect project and repository conventions, request missing values, and report incomplete verification instead of inventing metadata.
- [Partial updates can leave tasks created but not fully linked or populated] -> Preserve issue links and per-field results, reconcile existing tasks on retry, and avoid recreating issues.

## Migration Plan

No data migration is required. Update the skill instructions and increment its catalog manifest version together. Roll back by restoring the prior skill behavior and version if the revised workflow proves unsuitable.
