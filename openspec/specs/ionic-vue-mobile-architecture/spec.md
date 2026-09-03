# Ionic Vue Mobile Architecture Specification

## Purpose

Define reusable, safe architectural guidance for agents working on Ionic Vue mobile applications with TypeScript and the Composition API.

## Requirements

### Requirement: Skill declares a pattern-bound Ionic Vue convention
The repository SHALL provide an English `ionic-vue-mobile-architecture` skill in the engineering domain. The skill SHALL declare `metadata.applicability: pattern-bound` and require Ionic with Vue 3, TypeScript, and the Composition API using `<script setup>`.

The skill SHALL identify incompatible contexts in which it MUST NOT be applied automatically, including projects using a different frontend framework, the Vue Options API, or a requested restructuring of an existing application without approval.

#### Scenario: Selecting the skill for a compatible application
- **WHEN** an agent architects or changes an Ionic Vue 3 application using TypeScript and the Composition API
- **THEN** the skill supplies a pattern-bound mobile architecture convention

#### Scenario: Assessing an incompatible application
- **WHEN** a project does not use the required Ionic Vue and Composition API stack
- **THEN** the skill identifies that its convention MUST NOT be applied as an automatic restructuring rule

### Requirement: Skill defines feature-first ownership and UI boundaries
The skill SHALL define features as the primary ownership boundary and SHALL distinguish feature-local artifacts from shared UI, shared infrastructure, and application bootstrap artifacts. It SHALL describe the directory map as demand-driven and SHALL NOT require empty directories or a single mandatory placement for all route views.

The skill SHALL require reusable shared components to receive data through typed props and composition slots and to communicate semantic user intentions through typed emits. Shared components SHALL NOT depend directly on routing, Pinia stores, HTTP clients, or Capacitor plugins.

#### Scenario: Adding a feature-specific screen
- **WHEN** an agent adds a screen and its supporting UI for one product capability
- **THEN** the skill directs the artifacts to the owning feature unless they have demonstrated cross-feature reuse

#### Scenario: Adding a shared UI component
- **WHEN** an agent adds a component intended for reuse outside its originating feature
- **THEN** the skill keeps it independent of feature routing, state stores, transport clients, and native plugins

### Requirement: Skill provides state and data-boundary decision criteria
The skill SHALL distinguish component-local UI state, feature-local composable state, and Pinia state shared across independent consumers or with a deliberate application-wide lifecycle. It SHALL NOT treat component-tree depth alone as a reason to create a Pinia store.

The skill SHALL place HTTP transport, device storage, and Capacitor plugin access behind feature or shared boundaries outside reusable UI components. It SHALL require agents to define ownership, lifetime, invalidation, security classification, and logout behavior before persisting data on a device.

#### Scenario: Choosing state for a single feature flow
- **WHEN** reactive state is only consumed inside one feature flow
- **THEN** the skill directs the agent to prefer component or composable ownership rather than automatically creating a global store

#### Scenario: Persisting cacheable profile data
- **WHEN** an agent proposes device persistence for profile imagery or a slowly changing entity list
- **THEN** the skill requires an explicit source of truth, invalidation policy, sensitivity classification, and account-cleanup behavior

### Requirement: Skill addresses mobile lifecycle, authentication, and notifications
The skill SHALL direct agents to account for Ionic page lifecycle semantics rather than assuming component mount and page visibility are equivalent. It SHALL distinguish native push receipt, payload interpretation, and application reaction, including foreground, background, and terminated application states.

The skill SHALL require authentication credentials and sensitive session material to use appropriate secure device storage rather than browser local storage. It SHALL define centralized session restoration, credential application, concurrent token refresh coordination, and logout cleanup as cross-cutting responsibilities rather than component responsibilities.

#### Scenario: Refreshing a retained Ionic page
- **WHEN** a page becomes visible again from the Ionic navigation stack
- **THEN** the skill directs the agent to evaluate Ionic view lifecycle hooks instead of relying only on component mount hooks

#### Scenario: Handling a notification that opens the application
- **WHEN** a notification interaction occurs while the application is backgrounded or terminated
- **THEN** the skill requires session restoration and payload authorization to be considered before navigation is performed

### Requirement: Skill supports assessment and incremental adoption
For an existing application, the skill SHALL require inspection of the current feature ownership, state, transport, platform, security, and local-data boundaries before proposing structural changes. It SHALL require a concrete mapping and explicit user approval before file moves or broad restructuring.

The skill SHALL favor behavior-preserving, feature-by-feature migration and SHALL distinguish a structural migration from a functional change in its plan.

#### Scenario: Assessing a legacy Ionic Vue application
- **WHEN** a user asks to apply the convention to an established application
- **THEN** the skill produces an architectural assessment and proposed incremental migration before structural changes are made

#### Scenario: Changing a feature during migration
- **WHEN** an agent changes behavior in an application that does not yet follow the convention
- **THEN** the skill limits alignment work to the affected boundary unless the user approves a broader migration
