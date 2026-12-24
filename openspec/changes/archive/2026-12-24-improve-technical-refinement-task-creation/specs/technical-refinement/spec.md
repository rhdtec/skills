# Spec Delta

## MODIFIED Requirements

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

## ADDED Requirements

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
