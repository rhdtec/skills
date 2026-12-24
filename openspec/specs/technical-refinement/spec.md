# Technical Refinement Specification

## Purpose

Enable evidence-based technical refinement of a GitHub Project feature into approved, traceable tasks across the repositories responsible for delivering it.

## Requirements

### Requirement: Skill declares GitHub workflow applicability
The catalog SHALL provide an English `technical-refinement` skill classified as tool-specific. Its applicability SHALL identify GitHub Projects and accessible issue and repository context as material requirements and explain that GitHub writes require appropriate permissions.

#### Scenario: Selecting the skill
- **WHEN** a user evaluates the skill for refining a feature outside GitHub Projects
- **THEN** its applicability identifies that the prescribed GitHub workflow does not apply

### Requirement: Feature and project context are identified
The skill SHALL identify the source feature issue, its repository, and the GitHub Project in which the user wants tasks tracked. It SHALL request clarification if the feature or target project cannot be uniquely identified.

#### Scenario: Feature appears in multiple projects
- **WHEN** a feature is associated with more than one GitHub Project and the intended project is unclear
- **THEN** the skill asks the user which project should receive the tasks

### Requirement: Refinement is grounded in available evidence
The skill SHALL examine the feature and relevant available documentation, repository structure, and code to identify impacted repositories and integration boundaries. It SHALL distinguish observed facts from assumptions and ask the user to resolve material uncertainty rather than invent facts.

#### Scenario: An impacted repository is inaccessible
- **WHEN** repository evidence needed for a decision is unavailable
- **THEN** the skill identifies the gap and asks for access or the missing information before relying on an unsupported assumption

### Requirement: Refinement produces repository-owned tasks
The skill SHALL propose GitHub issues of type Task for the work required by the feature. Tasks with a direct repository impact SHALL be assigned to that repository; tasks without a direct code-repository relationship SHALL be assigned to the feature's planning repository.

#### Scenario: Planning work has no code owner
- **WHEN** a necessary task does not directly belong to a code repository
- **THEN** the proposed issue is assigned to the repository containing the feature

### Requirement: API contract modeling belongs to the provider
For each needed API contract or contract change, the skill SHALL propose contract-modeling work in the API provider repository. Refinement SHALL identify the interface and decisions needed without defining endpoint payloads or completing the API contract itself.

#### Scenario: A client consumes a new provider interface
- **WHEN** a feature requires a new API interaction between an app and a provider
- **THEN** the task plan includes contract modeling in the provider repository and identifies the app as a consumer

### Requirement: Endpoint-level splitting is evidence-driven
The skill SHALL split contract, provider implementation, and relevant consumer implementation work by endpoint when distinct endpoints are supported by evidence and the split produces useful independent tasks. It SHALL NOT invent endpoints or force a task for a repository that does not participate.

#### Scenario: Two independently useful endpoints
- **WHEN** evidence identifies two distinct endpoints, both consumed by an app, and per-endpoint tasks are useful
- **THEN** the plan may include separate contract, provider, and consumer tasks for each endpoint

#### Scenario: No evidence of separate endpoints
- **WHEN** the feature description alone does not establish whether multiple endpoints exist
- **THEN** the skill does not claim that they exist merely to create more tasks

### Requirement: Dependencies enable parallel implementation
The skill SHALL make task dependencies explicit, including each implementation's dependency on its applicable agreed contract. It SHALL allow provider and consumer implementation to proceed in parallel once that contract is agreed, while identifying independent work that can start earlier.

#### Scenario: Contract is agreed before implementation
- **WHEN** the contract for an endpoint is agreed
- **THEN** its provider and consumer implementation tasks can proceed in parallel without requiring the provider implementation to finish first

### Requirement: Task plans support downstream OpenSpec cycles
The proposed task plan SHALL include each task's purpose, repository, scope, acceptance criteria, relevant context, and dependencies. It SHALL provide enough context for the responsible repository to conduct its own OpenSpec cycle without initiating that cycle or implementing the feature during refinement.

#### Scenario: A repository takes on an approved task
- **WHEN** a team member opens the resulting task in the affected repository
- **THEN** its context and acceptance criteria support starting a repository-local OpenSpec exploration

### Requirement: User approval precedes GitHub mutations
The skill SHALL present the complete proposed task plan, target repositories, project, feature links, and dependency relationships for explicit approval. It MUST NOT create or modify issues, links, or project items before that approval, and material changes to the approved plan require renewed approval.

#### Scenario: User requests revisions
- **WHEN** the user asks to change the proposed task breakdown instead of approving it
- **THEN** the skill revises the plan and requests approval before making GitHub changes

### Requirement: Approved tasks are linked and added to the project
After approval, the skill SHALL create each Task issue in its approved repository, associate it with the source feature using a native parent-child sub-issue relationship, add it to the same selected GitHub Project, and represent dependencies where supported. Tasks in other repositories SHALL also be added to that project.

#### Scenario: Task is owned by a different repository
- **WHEN** an approved app task is created outside the feature's repository
- **THEN** the task is natively associated with the feature as a sub-issue and added to the feature's selected GitHub Project

### Requirement: Unsupported operations and partial results are visible
The skill SHALL verify available issue types, native feature sub-issue associations, project operations, dependency operations, required issue fields, and permissions rather than assume they exist. It SHALL report created issue links and successful and failed operations; when a required operation or field is unavailable, it SHALL NOT claim completion or silently substitute another issue type or relationship.

#### Scenario: Task issue type is unavailable
- **WHEN** the target repository cannot create an issue of type Task
- **THEN** the skill reports the limitation and requests guidance rather than silently creating a different type

#### Scenario: Issue created but project addition fails
- **WHEN** an approved issue is created but cannot be added to the selected project
- **THEN** the skill reports the issue link and failed project addition and does not claim full completion

#### Scenario: Native sub-issue association is unavailable
- **WHEN** an approved task cannot be linked to the feature using a native parent-child sub-issue relationship
- **THEN** the skill reports the created issue and missing relationship, requests guidance, and does not claim the task plan is fully published

### Requirement: Repeated refinement avoids duplicate work
The skill SHALL check existing feature-linked and project tasks relevant to the proposed work and surface possible duplicates before requesting approval or retrying failed operations. It SHALL NOT create duplicates silently after partial completion.

#### Scenario: A prior run partially succeeded
- **WHEN** the user resumes after some tasks were created but associations failed
- **THEN** the skill identifies the existing tasks and proposes completing missing operations instead of creating duplicates

### Requirement: Task titles identify the feature and suggest execution order
Each task title SHALL begin with `[Tnn]` when the feature has no explicit code, or `[<feature-code>-Tnn]` when it does. The sequence SHALL place prerequisites earlier as a suggested execution order, but SHALL NOT imply dependencies or prevent parallel execution where the explicit dependency graph allows it.

#### Scenario: Feature has an explicit code
- **WHEN** a feature is identified by the code `F01`
- **THEN** its task titles begin with identifiers such as `[F01-T01]` and `[F01-T02]` in suggested execution order

#### Scenario: Feature has no explicit code
- **WHEN** a feature has no explicit code
- **THEN** its task titles begin with identifiers such as `[T01]` and `[T02]` in suggested execution order

#### Scenario: Independent tasks can run in parallel
- **WHEN** two tasks have no dependency path between them in the approved task graph
- **THEN** their sequence numbers suggest review or execution order without making either task dependent on the other

### Requirement: Published tasks pass an explicit final verification
After publication, the skill SHALL verify each created issue against the approved plan and target repository and project conventions, including Task type, title identifier, required description content and metadata, native parent sub-issue association, project membership, and dependencies. It SHALL report any unmet or unverified check and SHALL NOT claim completion until all required checks pass.

#### Scenario: All required task details are verified
- **WHEN** every created task matches the approved plan and all required fields and relationships are confirmed
- **THEN** the skill reports the verified issue type, title, content, required metadata, feature association, project membership, and dependency outcome for each task

#### Scenario: A required field or relationship is missing
- **WHEN** a required task field or relationship is absent, unsupported, or cannot be verified
- **THEN** the skill reports the issue and the specific missing or unverified check and does not claim full completion
