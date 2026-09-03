## Context

See `proposal.md` for motivation. Existing engineering skills establish a pattern-bound convention, an English applicability section, demand-driven directory guidance, safe adoption rules, and repository-catalog discoverability. This skill needs the same contract while addressing mobile-specific Ionic and Capacitor boundaries.

## Goals / Non-Goals

**Goals:**
- Provide agents with a concise decision framework for feature ownership, UI boundaries, state placement, data access, and device integrations.
- Make security, lifecycle, push-notification, and device-cache decisions explicit rather than incidental implementation details.
- Support assessment and incremental alignment of existing applications without authorizing unbounded rewrites.

**Non-Goals:**
- Prescribe visual design, a component library, API contract style, backend architecture, or an offline-first synchronization system.
- Require every feature to contain every directory, every use case to have a Pinia store, or every external dependency to have an interface.
- Provide application boilerplate or migrate an application as part of this change.

## Decisions

### Place the skill in the engineering domain and classify it as pattern-bound

The implementation will add `.opencode/skills/engineering/ionic-vue-mobile-architecture/SKILL.md` with the repository's required metadata and an English applicability section. It will require Ionic Vue 3, TypeScript, and Composition API with `<script setup>`.

The pattern-bound classification makes the intended stack and architectural assumptions discoverable before agents apply it.

Alternative considered: classify it as `cross-project`. Rejected because the Ionic lifecycle, Capacitor boundary, Pinia conventions, and TypeScript/Composition API requirements are material constraints.

### Use feature-first as an ownership map, not a mandatory literal tree

The skill will present `features/`, `shared/`, and `app/` as possible destinations. Features own capability-specific UI, reactive coordination, API translation, types, and optional state. `shared/` holds demonstrated cross-feature UI and infrastructure; `app/` owns bootstrap and global route composition. Route views may remain root-level in an existing route-oriented project or be colocated within features in new work.

The skill will require extraction based on ownership and reuse rather than creating all folders in advance.

Alternative considered: global folders by technical type (`components/`, `stores/`, `services/`). Rejected because a feature requires navigation across unrelated directories and ownership becomes progressively unclear as the application grows.

### Teach state selection by ownership and lifetime

The skill will use a decision sequence: component-local state for visual interaction, composables for feature-local reactive coordination, and Pinia only for genuinely shared or application-lifecycle state. It will call out `provide/inject`, slots, and local composition as alternatives to creating a store solely to avoid deep prop flow.

Alternative considered: require stores for all server state. Rejected because it makes shared mutable state the default and obscures feature ownership.

### Separate UI, transport, device, and orchestration boundaries

Reusable components will be treated as typed prop/emit/slot contracts that do not import router, store, HTTP, or Capacitor dependencies. Feature coordinators, composables, or deliberately scoped stores may respond to semantic component intentions. HTTP and device integrations will be placed in feature or shared boundaries according to ownership.

The skill will avoid a universal "view is always smart" rule: a route view is a valid coordinator for a simple flow, while larger feature flows can place coordination in a composable or store.

Alternative considered: enforce container/presentational separation at every component level. Rejected because it introduces pass-through events and components without a distinct responsibility.

### Treat mobile lifecycle, session, and push as cross-cutting concerns

The guidance will distinguish mounted Vue components from visible Ionic pages and direct agents to evaluate Ionic lifecycle hooks for visibility-driven work. Authentication guidance will centralize session restoration, secure credential persistence, HTTP credential application, coordinated token refresh, and logout cleanup.

Push guidance will separate Capacitor receipt and permission handling from payload interpretation and the eventual feature reaction. It will require consideration of foreground, background, and terminated states, including delayed navigation until session restoration and authorization complete.

Alternative considered: document these only as feature implementation details. Rejected because dispersed lifecycle and credential behavior causes security and navigation defects across unrelated features.

### Define device persistence as selective cache policy, not offline-first

The skill will require explicit source of truth, TTL or invalidation, security classification, user/account ownership, failure behavior, and logout cleanup for persisted data. It will distinguish secure credentials from ordinary preference or cache storage and identify image and low-volatility reference data as examples of selective caching.

Alternative considered: prescribe a cache-first repository layer. Rejected because that implies consistency, synchronization, and conflict semantics outside this skill's offline-first scope.

### Require assessment before restructuring existing applications

For existing projects, the skill will direct agents to inventory feature ownership, state, transport, Capacitor usage, session security, local data, and lifecycle assumptions. It will require a concrete current-to-target mapping and explicit approval before structural moves. Functional work will align only the touched boundary unless a broader migration is approved.

Alternative considered: mandate complete migration to the target tree. Rejected because it increases risk, conflicts with concurrent feature work, and makes behavior verification difficult.

## Risks / Trade-offs

- [Guidance becomes too broad to apply consistently] -> Use decision tables and explicit non-goals; avoid code templates and framework tutorials.
- [Feature-first is misread as a forced directory migration] -> State that the map is demand-driven and require approval plus mapping for existing projects.
- [Security guidance overstates a particular Capacitor storage plugin] -> Specify storage properties and boundaries, not a single plugin dependency.
- [Push handling varies by installed provider] -> Keep provider setup out of scope while defining state and navigation concerns that apply to all providers.
- [Agents interpret cached data as offline-first support] -> Require cache policies and expressly exclude synchronization and conflict-resolution design.

## Migration Plan

1. Add the skill document under the engineering domain.
2. Update the repository skill catalog with its classification and material requirements.
3. Validate the new skill's metadata, catalog entry, and documented applicability against repository conventions.

Rollback consists of removing the new skill and its catalog entry; no runtime systems or existing application layouts are changed.
