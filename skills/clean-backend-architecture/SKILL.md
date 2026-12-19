---
name: clean-backend-architecture
description: Establish a modern, opinionated backend architecture with domain-centered layers, ports, adapters, and a Composition Root. Use when designing a new backend or assessing an approved backend migration.
license: MIT
compatibility: Language- and framework-independent; requires adoption of the defined dependency boundaries and a Composition Root.
metadata:
  applicability: pattern-bound
---

# Clean Backend Architecture

Use this skill to establish or assess a modern backend convention with explicit dependency direction, tactical domain modeling, external boundaries, and application composition.

This is a convention inspired by Clean Architecture, tactical DDD, Hexagonal Architecture, and Dependency Injection. It is not a literal implementation of any one source.

> Domain decides. Application orchestrates. Interface Adapters translate. Infrastructure implements. Bootstrap assembles.

## Applicability

Use this skill for a backend that can adopt a domain-centered dependency direction and an explicit Composition Root. Adapt language syntax, framework mechanisms, and testing tools to the target repository without relaxing the architectural boundaries.

Do not use this skill to automatically restructure an existing backend. Inspect the current layout, dependencies, entrypoints, framework registration, and build paths first; present a proposed mapping; then wait for explicit approval before creating directories, moving files, or changing references.

Do not use this skill where Domain or Application must directly depend on Interface Adapters, Infrastructure, or framework details, or where the project deliberately uses a different architectural model that cannot preserve these boundaries.

## Core Model

```text
Domain decides.
    ^
Application orchestrates.
    ^
Interface Adapters translate.       Infrastructure implements.
          \                           /
           \---- Bootstrap assembles -/
```

### Dependency Rule

- Domain is the innermost business core.
- Application may depend on Domain and shared generic abstractions.
- Interface Adapters and Infrastructure may depend on inner layers.
- Domain and Application MUST NOT depend on Interface Adapters or Infrastructure.
- Bootstrap is the Composition Root. It may know every concrete part needed to assemble the application.

Framework dependency increases toward the edge:

```text
Domain               nearly zero
Application          nearly zero
Interface Adapters   limited
Infrastructure       expected
Bootstrap            expected
```

## Directory Convention

This map defines possible locations. Create a directory only when implemented code justifies it; never create empty directories merely to mirror the map.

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
    repositories/
    gateways/
    publishers/
    notifiers/
    storage/
    auth/
  02-policies/
  03-use_cases/
    <feature>/
      <use_case>/
        <use_case>.input
        <use_case>.output
        <use_case>.usecase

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
  persistence/
  integrations/
  messaging/
  cache/
  storage/
  identity/
  observability/
  web/

05-bootstrap/
  01-config/
  02-di/
  03-modules/
  04-main/
```

### Numbering Rule

Numbering is semantic, not decorative. Where a meaningful proximity relation exists, lower numbers are closer to the core and higher numbers are closer to the outer edge. For example, views and presenters precede controllers, consumers, and jobs because the latter are inbound entrypoints at the outer edge of Interface Adapters.

Do not number parallel categories when there is no dependency-direction relationship. `persistence`, `messaging`, and `storage` are peers, so Infrastructure categories stay unnumbered.

## Shared

Keep `00-shared` deliberately flat at first. It may contain only elements that are all of the following:

- Generic.
- Business-independent.
- Framework-independent.
- Reusable across layers.

Acceptable examples include `Result`, `Either`, `Clock`, UUID abstractions, base errors, and genuinely generic types.

Do not place `jwtHelper`, `apiErrorHandler`, `userHelper`, `orderUtils`, or other poorly classified code in shared. Reclassify it according to its actual responsibility instead.

## Domain

Domain expresses business meaning and protects valid business state. It does not know HTTP, database libraries, brokers, queues, provider SDKs, or framework annotations.

### Entities

Use `01-entities` for domain objects with identity and lifecycle, such as `User`, `Order`, `Account`, and `Invoice`. Put behavior that owns a business rule on the Entity whenever it has a natural owner there.

### Value Objects

Use `02-value_objects` for value-defined, normally immutable objects that own their invariants. Examples include `Email`, `Money`, `CPF`, `CNPJ`, `DateRange`, `Percentage`, and `Address`.

Introduce a Value Object when a value has behavior or rules that primitives cannot represent adequately. Do not create one solely because a field has a name.

### Domain Services

Use `03-domain_services` for genuine domain rules that do not naturally belong to one Entity or Value Object. Do not create a Domain Service merely because logic is reused by multiple use cases; first prefer moving the behavior to its natural domain owner.

### Specifications

Use `04-specifications` for explicit, reusable, testable, and potentially combinable boolean domain rules, especially concepts such as `is eligible for`, `can receive`, `qualifies for`, and `satisfies criteria`. Do not create Specifications for trivial conditions just for ceremony.

### Domain Events

Use `05-events` for business facts that have already happened, such as `UserRegistered`, `OrderCreated`, `PaymentApproved`, and `SubscriptionExpired`.

Domain Events MUST NOT know Kafka, SQS, topics, queues, headers, or serialization. A Domain Event and an Integration Event are different concepts: transport-specific messages belong outside Domain.

## Application

Application orchestrates an intention using Domain behavior and abstractions it owns. It does not know HTTP, ORM APIs, brokers, queues, SDKs, or concrete provider implementations.

### Ports

Use `01-ports` for contracts through which Application depends on the outside world. Application owns the contract; Infrastructure implements it; Bootstrap binds the abstraction to the implementation through Dependency Injection.

Examples include `UserRepository`, `PaymentGateway`, `EventPublisher`, `Notifier`, `Storage`, and `IdentityProvider`.

```text
UserRepository        <- Application port
PrismaUserRepository  <- Infrastructure implementation
Bootstrap             <- DI binding
```

Adapters remain conceptually meaningful even if a DI container eliminates a manual factory. Do not say that DI removes adapters. Say that adapters implement ports and Bootstrap connects them through Dependency Injection.

### Policies

Use `02-policies` for application or contextual rules such as `CanUserEditResource`, `CanCancelOrder`, and `IsEmailAvailable`.

Keep these questions distinct:

```text
Input Validator  -> Is the external input well formed?
Policy           -> Can this operation happen in this context?
Domain           -> Is this business state valid?
```

### Use Cases

Use `03-use_cases` to orchestrate one application intention. A use case receives input, obtains dependencies through ports, loads domain objects, invokes domain behavior, persists results, and produces output.

Organize by feature and use case. Keep a use case's input, output, and implementation adjacent instead of creating global DTO directories.

## Interface Adapters

Interface Adapters translate between external protocols and Application. They own boundary concerns, not business decisions.

- `01-view_models`: Representations tailored to a client or interface.
- `02-presenters`: Semantic transformations from `UseCaseOutput` to `ViewModel`.
- `03-input_parsers`: Translations from external input to `UseCaseInput`.
- `04-output_formatters`: Final protocol translations from a View Model to an HTTP response, message payload, or equivalent when needed.
- `05-input_validators`: Structural and syntactic input validation, such as required fields, JSON shape, types, and string formats.
- `06-security`: Boundary security, such as JWT parsing, authentication guards, principal extraction, middleware, and coarse role checks.
- `07-controllers`: Synchronous inbound entrypoints, such as HTTP, gRPC, or applicable GraphQL resolvers.
- `08-consumers`: Asynchronous inbound entrypoints, such as Kafka, RabbitMQ, SQS, or EventBridge consumers.
- `09-jobs`: Internally or temporally triggered entrypoints, such as cron jobs, schedulers, workers, and scheduled jobs.

Keep business authorization in Application policies or Domain behavior. Security at this edge authenticates and translates the caller context; it does not decide business legitimacy.

Do not create a parser, presenter, View Model, or formatter that merely passes data through unchanged. Create each only when it owns a real translation or representation responsibility.

## Infrastructure

Infrastructure contains concrete implementations of Application ports and framework-specific technical details.

- `persistence`: Repository implementations and database concerns.
- `integrations`: Concrete external-service clients and gateways.
- `messaging`: Publishers, subscribers, and broker integration.
- `cache`: Cache implementations.
- `storage`: Concrete object or file storage implementations.
- `identity`: Concrete identity-provider implementations.
- `observability`: Logging, metrics, tracing, and monitoring implementations.
- `web`: Outbound web clients and server technology details that do not belong to an inbound Interface Adapter.

Examples:

```text
EventPublisher       <- Application port
SQSEventPublisher    <- Infrastructure implementation

Storage              <- Application port
S3Storage            <- Infrastructure implementation
```

## Bootstrap

Bootstrap is the Composition Root. It assembles the application without owning business rules.

- `01-config`: Global configuration needed for assembly, such as environment variables, `PORT`, `DATABASE_URL`, `AWS_REGION`, `JWT_ISSUER`, and feature flags. Keep technology-specific configuration close to the relevant implementation.
- `02-di`: Bindings from ports to concrete implementations.
- `03-modules`: Framework-level logical composition, where applicable.
- `04-main`: Entrypoint and startup.

For example, a NestJS binding may connect an Application token to an Infrastructure provider; a NestJS module may compose controllers and providers; `main` may create and start the app. These are examples of Bootstrap responsibilities, not framework requirements. Modules MUST NOT contain business rules.

## Pragmatism

Layers are mandatory architectural boundaries. Intermediate abstractions are not mandatory boilerplate.

Do not enforce a ceremonial pipeline such as:

```text
Request -> Validator -> Parser -> DTO -> Use Case -> Output
        -> Presenter -> View Model -> Formatter -> Response
```

Each component exists only when it has a concrete responsibility. Prefer the smallest boundary-preserving design.

## Decision Origins

- Clean Architecture informs layers, the Dependency Rule, use cases, controllers, presenters, and Entities as the core.
- Tactical DDD informs rich Entities, Value Objects, Domain Services, Specifications, and Domain Events.
- Hexagonal Architecture informs ports, inbound and outbound boundaries, and adapters at external boundaries.
- Dependency Inversion, DI, and Composition Root inform inner-owned abstractions, concrete bindings, and Bootstrap assembly.
- This convention adds semantic numbering, unnumbered parallel Infrastructure categories, a flat shared area, `input_parsers` and `output_formatters` naming, feature-oriented use cases, and demand-driven directories for navigability in LLM-assisted development.

## Adoption Workflow

### New Backend

Create only the portions of the convention that actual implementation needs. Preserve the dependency direction from the first feature; do not pre-create a full tree.

### Existing Backend

1. Inspect the current layout, dependency direction, entrypoints, framework registration, build paths, and runtime composition.
2. Identify the relevant domain, application, adapter, infrastructure, and composition responsibilities.
3. Present a concrete mapping from current files to the proposed locations and call out risks or unclear ownership.
4. Wait for explicit approval.
5. Only then create directories, move files, or update references. Migrate incrementally and keep the application composition functional at each step.
