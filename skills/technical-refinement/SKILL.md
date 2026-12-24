---
name: technical-refinement
description: Refine a GitHub Project feature into approved, contract-first technical tasks across repositories. Use when decomposing a feature into linked GitHub Task issues for independent repository-level delivery.
license: MIT
compatibility: GitHub Projects and accessible feature, issue, and relevant repository context; GitHub writes require appropriate permissions.
metadata:
  applicability: tool-specific
---

# Technical Refinement

Refine a feature into a reviewable, contract-first task plan and, after explicit approval, register the plan in GitHub.

## Applicability

Use for a feature represented by an issue in a GitHub Project, including work spanning multiple repositories. Read the feature, project, and available repository context using the GitHub capabilities and local or remote repository access available in the environment. Creating issues, links, and project items requires the corresponding GitHub permissions.

Do not use this workflow for features tracked outside GitHub Projects or when the required GitHub context is unavailable. Surface missing access or unsupported capabilities instead of assuming they exist. This skill does not require a particular API protocol or a specific GitHub client.

## Identify The Feature And Gather Evidence

1. Identify the source feature issue, its repository, and the GitHub Project that will contain the tasks. If the feature or project is ambiguous, ask the user; if the issue belongs to multiple projects, ask which one to use. Treat the feature issue's repository as the planning repository.
2. Read the feature's description, acceptance criteria, comments, existing linked issues, and relevant project items. Find candidate repositories from that context and accessible project documentation; inspect relevant repository documentation, structure, existing interfaces, and code. Follow existing project and repository conventions.
3. Map affected providers, consumers, other repositories, and integration boundaries. Distinguish observed facts, proposed decisions, and unresolved assumptions. Identify already existing tasks and possible duplicates before proposing new work.
4. Investigate facts using available read-only tools instead of asking the user for information you can verify. Ask focused questions about decisions, working through prerequisites before dependent details; recommend an option when evidence supports it. Do not invent endpoints, repository ownership, or system behavior.
5. If relevant code or GitHub context is inaccessible, name the gap and request access or the missing information. Do not rely on an unsupported assumption or present an unverified task plan as complete. Pause if the missing evidence blocks refinement.

## Build The Task Plan

Propose issues of GitHub issue type **Task**, sized for independent delivery where practical. Assign work with a direct code-repository impact to that repository. Assign work with no direct code-repository relationship to the planning repository containing the feature. For example, an app change belongs to the app repository; a cross-team planning activity without a code owner belongs to the feature repository.

Give every draft task a stable local identifier. Use an explicit feature code found in the feature title or established project convention when present, and prefix task titles with `[<feature-code>-Tnn]` (for example, `[F01-T01]`). If the feature has no explicit code, prefix titles with `[Tnn]` (for example, `[T01]`); do not treat the GitHub issue number as a feature code. Use a zero-padded sequence with at least two digits.

Assign task numbers in a deterministic topological order, placing prerequisites before dependent tasks. Numbers suggest execution order only: the dependency graph is authoritative, and tasks with no dependency path between them may run in parallel even when their identifiers differ.

Include:

- Title, objective, and target repository.
- Scope and relevant feature, evidence, and repository context, with links where available.
- Observable acceptance criteria and any relevant exclusions.
- Prerequisite task identifiers and the specific conditions they unblock; identify independent work that can start earlier.
- A handoff for the owning repository's OpenSpec cycle, without prescribing its implementation.

Keep the feature, target project, task ownership, and dependency graph visible in the overall plan. Provide enough context for each repository to run its own OpenSpec explore, propose, apply, and related steps. Do not start those cycles, implement the feature, or change code as part of refinement.

## Decompose Contract-First

- Identify the API provider, actual consumers, and the interface or change needed. For each necessary contract, propose a modeling task in the provider repository, with agreement on the contract as its outcome. Identify decisions that task must resolve; do not define payloads or complete the contract during refinement.
- When evidence supports distinct endpoints and the split makes independently useful work, propose separate contract-modeling and provider-implementation tasks per endpoint, plus consumer-implementation tasks for each actual consumer. Do not force a task for a repository that does not participate, or claim endpoints exist without evidence.
- Record each implementation's dependency on its applicable agreed contract. Provider and consumer implementations can then proceed in parallel; the consumer need not wait for a finished provider and can use mocks or stubs. Distinguish preparatory work that can begin earlier from work that needs the agreement.
- If evidence establishes two independently useful endpoints consumed by the app, the plan can contain six tasks: modeling, provider implementation, and app implementation for each endpoint, with dependencies scoped to each contract. If it does not establish two endpoints, investigate or ask instead of manufacturing that split.
- Consult `rest-api-conventions` if available and applicable to a resource-oriented REST API, and respect existing interface conventions. Do not require REST or assume OpenAPI for other protocols.

## Review And Approval

Present the complete proposed plan to the user: source feature and planning repository, selected GitHub Project, each task's title and full task details, target repository, feature association, and dependency graph. Show evidence gaps, assumptions, possible duplicate issues, and any known capability or permission limitations. Make the intended GitHub mutations explicit.

Ask for explicit approval of that plan and wait. Do not create or modify issues, links, or project items before approval. A request for revisions is not approval: revise and present the plan again. If a material change is needed after approval, present it and obtain renewed approval before carrying it out. Do not substitute a different issue type, repository, project, or relationship silently.

## Publish And Verify

After approval, use the GitHub tools available in the environment. Verify the available Task issue type, target repository and project permissions, native parent-child sub-issue support for each feature/task repository pair, and dependency operations rather than assuming support. If a required operation or permission is unavailable, report it and request guidance; never silently replace the Task type or a required native relationship with a textual reference or alternative.

1. Reconcile the approved plan with existing feature-linked and project issues before creating anything. Identify likely duplicates and ask the user to resolve uncertainty; on retry, reuse confirmed existing issues rather than creating them again.
2. Create each approved issue with type **Task** in its approved repository and include the approved task context, acceptance criteria, feature reference, and dependencies. Keep a mapping from draft identifiers to created issue links. Do not create an unapproved substitute if the Task type is unavailable.
3. Associate each issue with the source feature using a native parent-child sub-issue relationship, add every issue to the selected GitHub Project regardless of repository, and record the approved dependency relationships using supported GitHub operations. Do not treat a textual mention as proof of the native parent-child relationship.
4. Check the result of each operation and verify that the native parent-child relationship persisted. Report each issue link, repository, issue type, feature association, project membership, and dependency outcome. If an issue was created but a later operation failed, explicitly report both the created issue and the failure; do not claim the plan is complete.
5. For partial results, preserve the issue mapping and identify missing operations for a safe retry. Recheck existing issues and links before retrying. Request guidance when a required relationship cannot be expressed; never recreate a task merely because its project addition or link failed.
6. Before declaring publication complete, re-read every created issue and compare its persisted state with the approved plan and target repository/project conventions. For each task, verify:
   - Issue type is **Task**, title and task identifier match the approved plan, and repository is correct.
   - The description includes the approved objective, scope, relevant feature and repository context/evidence, acceptance criteria, exclusions where relevant, dependencies, and owning-repository OpenSpec handoff.
   - Every required repository or project field and metadata value is set as approved. Discover required fields and allowed values from the actual conventions; do not assume labels, assignees, priority, iteration, or milestone are universally required, and do not invent values.
   - The native parent-child sub-issue relationship to the feature exists, the issue is in the selected project, and approved dependencies are recorded where supported.

   Report the result of each check with the issue link. If a required value or relationship is missing or cannot be verified, identify it, request guidance when needed, and do not claim full completion.
