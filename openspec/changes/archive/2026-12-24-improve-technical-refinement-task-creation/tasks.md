# Tasks

## 1. Strengthen task planning and publication guidance

- [x] 1.1 Update `skills/technical-refinement/SKILL.md` to prefix titles with `[Tnn]` when the feature has no explicit code or `[<feature-code>-Tnn]` when it does; order identifiers topologically as a suggestion, keep dependencies authoritative, and verify both formats and parallel-work guidance are stated.
- [x] 1.2 Require the skill to create and verify a native parent-child sub-issue relationship to the feature, check support and permissions, and report partial publication without treating text mentions as a substitute; verify these behaviors are explicit for unsupported or failed associations.
- [x] 1.3 Add an explicit post-publication checklist comparing each issue with the approved plan and actual repository/project conventions, including Task type, title, required body content and metadata, repository, sub-issue parent, project membership, and dependencies; verify missing or unverified required items prevent a completion claim and are reported with the issue link.

## 2. Update the published catalog and verify the change

- [x] 2.1 Increment only the `technical-refinement` version in `skills/index.json` from `1` to `2`; parse the JSON and verify all indexed files exist and other skill entries remain unchanged.
- [x] 2.2 Validate the change with `openspec validate improve-technical-refinement-task-creation --strict` and review every scenario in the delta against the updated skill and catalog version; verify the skill file and index entry are consistent and no unrelated files changed.
