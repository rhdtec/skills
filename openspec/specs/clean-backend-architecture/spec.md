# clean-backend-architecture Specification

## Purpose

Define a reusable backend-architecture convention that gives teams and coding agents explicit, domain-centered boundaries without binding them to a framework or a literal architectural literature.

## Requirements

### Requirement: Skill declares a modern, pattern-bound backend convention
The repository SHALL provide an English `clean-backend-architecture` skill in the engineering domain. The skill SHALL identify itself as a pattern-bound convention inspired by Clean Architecture, tactical DDD, Hexagonal Architecture, and Dependency Injection, rather than as a literal implementation of any one source.

The skill SHALL state its core model as: "Domain decides. Application orchestrates. Interface Adapters translate. Infrastructure implements. Bootstrap assembles."

The skill SHALL identify contexts in which it MUST NOT be applied, including backends that cannot adopt its dependency boundaries or migrations that have not received explicit approval.

#### Scenario: Selecting the skill for a compatible backend
- **WHEN** a team designs a backend that accepts domain-centered dependency boundaries and a Composition Root
- **THEN** the skill provides the convention as pattern-bound guidance independent of a specific language or framework

#### Scenario: Assessing an incompatible backend
- **WHEN** a backend cannot adopt the defined layer direction or the requested migration is unapproved
- **THEN** the skill identifies that it MUST NOT be applied as an automatic restructuring rule

### Requirement: Skill defines the dependency direction and layer responsibilities
The skill SHALL define Domain as the business-decision core and Application as the layer that orchestrates an application intention through inner-owned abstractions. Interface Adapters and Infrastructure SHALL be permitted to depend on inner layers, while Domain and Application SHALL NOT depend on Interface Adapters or Infrastructure. Bootstrap SHALL be defined as the Composition Root that can know all required parts to assemble the application.

The skill SHALL distinguish inbound adapters from outbound implementations and SHALL state that adapters implement application-owned ports and are connected through Dependency Injection in Bootstrap.

#### Scenario: Defining an outbound dependency
- **WHEN** an application use case requires persistence, an external provider, messaging, notification, storage, or identity capability
- **THEN** the skill directs the contract to Application ports, the concrete implementation to Infrastructure, and the binding to Bootstrap

#### Scenario: Defining an inbound entrypoint
- **WHEN** a synchronous controller, asynchronous consumer, or scheduled job invokes an application intention
- **THEN** the skill places protocol translation at the Interface Adapters boundary and keeps framework details out of Domain and Application

### Requirement: Skill defines the demand-driven directory convention
The skill SHALL describe the possible backend locations `00-shared`, `01-domain`, `02-application`, `03-interface_adapters`, `04-infrastructure`, and `05-bootstrap`, including the specified subareas for domain modeling, ports, policies, feature-oriented use cases, interface translation, concrete implementations, and composition.

The skill SHALL state that the directory map is a set of possible destinations, not a requirement to create empty directories. It SHALL require `00-shared` to remain initially flat and contain only generic, business-independent, framework-independent, cross-layer utilities. It SHALL prohibit using shared as an unclassified-code destination.

The skill SHALL define semantic numbering: lower numbers indicate closer architectural proximity only where that relation is meaningful. It SHALL number Interface Adapter subareas accordingly and SHALL NOT number parallel Infrastructure categories.

#### Scenario: Introducing a new use case
- **WHEN** a use case is added for a feature
- **THEN** the skill organizes its input, output, and use case artifacts together by feature and use case rather than requiring global DTO directories

#### Scenario: Adding an infrastructure implementation
- **WHEN** an implementation for persistence, messaging, storage, identity, or an external integration is added
- **THEN** the skill places it in an unnumbered parallel Infrastructure category and does not create unrelated empty categories

### Requirement: Skill provides decision criteria for architectural elements
The skill SHALL distinguish Entities, Value Objects, Domain Services, Specifications, and Domain Events by their domain responsibility. It SHALL distinguish input validation, application policies, and domain invariants by whether they assess input shape, contextual permission, or valid business state.

The skill SHALL define Application use cases as intention-specific orchestrators that accept input, use ports, load domain objects, invoke domain behavior, persist outcomes, and produce output without knowing HTTP, ORMs, messaging platforms, or provider SDKs.

The skill SHALL state that Domain Events are business facts and SHALL NOT contain transport-specific concepts such as brokers, topics, queues, headers, or serialization.

#### Scenario: Modeling a constrained business value
- **WHEN** a value has behavior or invariants that primitives cannot represent adequately
- **THEN** the skill directs it to a Value Object responsible for those invariants

#### Scenario: Evaluating an operation request
- **WHEN** a request is evaluated for structure, contextual permission, and business-state validity
- **THEN** the skill distinguishes input validation, Application policy, and Domain behavior rather than merging all checks into a controller

### Requirement: Skill avoids ceremonial intermediates and framework leakage
The skill SHALL make layer boundaries mandatory while making intermediate abstractions conditional on a concrete responsibility. It SHALL prohibit pass-through parsers, formatters, or other components created only to satisfy the directory map.

The skill SHALL state that explicit framework dependency is nearly absent in Domain and Application, limited in Interface Adapters, and expected in Infrastructure and Bootstrap.

#### Scenario: Translating a simple request
- **WHEN** an external request maps directly to a use-case input and output without a distinct translation responsibility
- **THEN** the skill does not require parser, presenter, view-model, or formatter artifacts solely for ceremony

### Requirement: Skill supports safe adoption and discoverability
For a new backend, the skill SHALL permit creating only the justified portions of the convention. For an existing backend, it SHALL require inspection of the current layout and a concrete proposed mapping before creating directories, moving files, or altering references; it SHALL require explicit user approval before those changes.

The repository catalog SHALL list the skill with its engineering domain, pattern-bound classification, and material architectural assumptions.

#### Scenario: Applying the convention to an existing backend
- **WHEN** a user asks to reorganize an established backend according to this convention
- **THEN** the skill requires an inventory and proposed mapping followed by explicit approval before structural changes occur

#### Scenario: Browsing the skill catalog
- **WHEN** a repository user reviews the catalog
- **THEN** they can identify `clean-backend-architecture` as an engineering, pattern-bound skill before opening its instructions
