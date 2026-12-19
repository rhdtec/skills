---
name: ionic-vue-mobile-architecture
description: Establish or assess a feature-first Ionic Vue mobile architecture with TypeScript, Composition API, deliberate Pinia state, secure sessions, push notifications, and selective device caching.
license: MIT
compatibility: Ionic Vue 3 applications using TypeScript and the Vue Composition API with <script setup>.
metadata:
  applicability: pattern-bound
---

# Ionic Vue Mobile Architecture

Use this skill to design, assess, or incrementally evolve an Ionic Vue mobile application with explicit feature ownership, UI boundaries, mobile lifecycle handling, and device integration boundaries.

> Features own capabilities. Shared code earns reuse. UI expresses intent. Coordinators manage state and effects. Platform code stays at the edge.

## Applicability

Use this skill for Ionic Vue 3 applications written in TypeScript with the Composition API and `<script setup>`. Adapt naming, test tooling, and the exact directory layout to the target repository while preserving the ownership and boundary rules below.

Do not use this skill as an automatic restructuring rule for an existing application. Inspect the current layout, routes, state, transport, Capacitor usage, session handling, and build paths; present a concrete mapping; then wait for explicit approval before moving files, creating a new directory tree, or changing references.

Do not use this skill for Vue Options API projects, applications using a different frontend framework, or applications that cannot maintain the stated feature, UI, and platform boundaries. Do not claim offline-first behavior unless synchronization, consistency, and conflict handling are explicitly designed.

## Core Model

```text
                    user intention
                           |
                           v
                 feature coordinator
          (view, composable, or scoped store)
                    /              \
                   v                v
          feature/shared API   feature/shared device adapter
                   |                |
                   v                v
               backend          Capacitor/native platform
                           ^
                           |
             typed props, slots, and semantic emits
                           |
                    reusable UI component
```

- A feature owns one product capability and its feature-specific UI, state, API translation, types, and optional device behavior.
- Shared code contains demonstrated cross-feature UI or technical infrastructure, not code that has not yet found an owner.
- UI components render state and emit semantic intentions. Reusable UI does not perform routing, HTTP, session mutation, or Capacitor access.
- A coordinator owns a flow's reactive state and effects. A simple route view can coordinate; a larger flow can use a composable or a deliberately scoped Pinia store.
- API clients, storage, and native plugins are boundaries. Keep their concrete details outside reusable UI.

## Directory Convention

This is a demand-driven ownership map, not a directory creation checklist. Create a directory only when code needs it. Do not move an existing route-oriented project merely to make this diagram literal.

```text
src/
  app/
    router/
    bootstrap/
    providers/
  features/
    <feature>/
      api/
      components/
      composables/
      stores/
      types/
      views/
  shared/
    api/
    components/
    device/
    storage/
    types/
    utils/
  theme/
```

- `features/<feature>/` is the default home for capability-specific artifacts. Keep API mapping, feature components, reactive coordination, and feature types close when they change together.
- `shared/components/` is only for UI reused by independent features. It is not a holding area for a feature that has not yet been organized.
- `shared/api/`, `shared/device/`, and `shared/storage/` contain cross-feature technical boundaries such as an authenticated HTTP client, a Capacitor adapter, or storage primitives.
- `app/` owns application assembly, routing, global providers, and global navigation composition. It does not own feature business behavior.
- A new project may colocate route views under a feature. An existing project may retain root `views/` when its router already owns that structure.

## UI Contracts And Coordination

### Shared Components

Shared components expose a typed public contract:

- Receive data and configuration through typed props.
- Use slots for layout/content composition when the component does not own the rendered content.
- Emit typed, semantic intentions such as `select`, `retry`, `dismiss`, or `submit`.
- Keep visual-only interaction state, such as an expanded accordion, local when no other owner needs it.

Shared components MUST NOT import or call the router, Pinia stores, HTTP clients, session APIs, or Capacitor plugins. Do not use an ambiguous `click` event when the component can express the user intention more clearly.

Feature-specific components may use feature-local composables when that keeps a cohesive local concern together. Do not enforce a container/presentational split at every level: pass-through props and events are ceremony unless a component owns a real composition or translation responsibility.

### State Decision

Choose state by ownership and lifetime, not component-tree depth:

| Need | Default owner |
| --- | --- |
| Visual interaction used by one component | Component-local `ref` or `computed` |
| Reactive data and actions for one feature flow | Feature composable |
| State observed or coordinated by independent features/routes, or deliberately app-lifecycle state | Pinia store |
| Context shared within one composed subtree | `provide/inject`, slots, or local composition |

Do not create a Pinia store merely because an event crosses three components. First evaluate whether composition can be simplified, whether the state is feature-local, and whether `provide/inject` represents a local context more accurately. A store must have an explicit owner, consumers, and lifecycle; it is not a global data cache.

### Data And Effects

- Place request/response translation and HTTP concerns in feature `api/` when they belong to one feature, or `shared/api/` when genuinely shared.
- Keep reusable UI independent of transport. A coordinator calls the API and gives the UI data, loading, errors, and actions through its public contract.
- Keep Capacitor plugin calls in `feature/.../device/` or `shared/device/`, depending on ownership. Do not scatter plugin calls through views and components.
- Introduce a TypeScript interface only when a real alternative implementation, external boundary, or test seam needs one. Do not add interfaces as mandatory ceremony.

## Ionic Lifecycle

Ionic navigation can retain a Vue page in the stack. Component mount does not necessarily mean that a page is becoming visible, and unmount does not necessarily mean that it has left the user's navigation history.

- Evaluate `onIonViewWillEnter`, `onIonViewDidEnter`, `onIonViewWillLeave`, and `onIonViewDidLeave` for work tied to page visibility.
- Use Vue lifecycle hooks for component allocation and teardown, not as the only signal for refresh-on-return behavior.
- Complete Ionic UI lifecycles such as refresh controls on both success and failure paths.
- Protect against stale asynchronous responses after navigation, refresh, account changes, or cancellation.

## Session And Authentication

Session behavior is cross-cutting. UI components request authenticated actions; they do not own token storage, token refresh, or logout cleanup.

```text
app startup -> session restoration -> route decision
                       |
                       v
secure credential storage <- session coordinator -> authenticated HTTP client
                       |
                       v
            logout clears session and account-bound caches
```

- Store credentials and sensitive session material in platform-appropriate secure storage, never browser `localStorage`.
- Centralize session restoration before access-controlled navigation proceeds.
- Centralize authorization-header application and normalize authentication failures in the HTTP boundary.
- Coordinate concurrent refresh requests so several expired requests do not trigger several token refreshes.
- On logout or account switch, clear in-memory session state, persisted credentials, and account-bound cached data.
- Router guards control route access. Component-level checks improve UX but are not the only authorization barrier.

## Push Notifications

Treat push notifications as a platform integration with three distinct steps:

```text
Capacitor/provider receipt -> payload interpretation -> feature reaction
```

- `shared/device/` owns permission requests, registration, native token receipt, and listener registration when shared across features.
- The notifications feature translates provider payloads into application-level notification intentions; feature payload contracts must not leak through generic UI.
- A feature reaction may refresh state, show an in-app indication, or request navigation. It must evaluate authorization and availability of the referenced resource.
- Consider foreground, background, and terminated application states separately.
- When a notification opens a backgrounded or terminated app, restore the session and evaluate authorization before navigation. Queue the intent if startup is not ready; do not navigate from a native listener directly.

Provider setup, server-side delivery, and a specific push vendor are outside this convention unless the project already selects them.

## Device Persistence And Cache

Selective device caching is not offline-first architecture. The server remains the source of truth unless an explicit feature design says otherwise.

Before persisting any data, document:

- Source of truth and expected fallback behavior when remote data is unavailable.
- Owner and scope, including whether data is account-bound.
- Lifetime: TTL, version, validator, or other invalidation rule.
- Security classification and suitable storage mechanism.
- Logout/account-switch cleanup behavior.

Profile images and low-volatility reference lists can be cache candidates when their invalidation behavior is explicit. Credentials require secure storage. Do not persist sensitive or transactional data by default. Do not introduce cache-first synchronization, queued writes, or conflict resolution under this skill without an approved offline-first design.

## Adoption Workflow

### New Ionic Vue Application

1. Create only the feature, shared, and app boundaries justified by the first capability.
2. Keep shared components independent and put feature coordination near its feature.
3. Define session, push, and device persistence boundaries as the application begins to use them.
4. Prefer the smallest design that preserves the rules above.

### Existing Ionic Vue Application

1. Inspect current routes and views; feature ownership; stores and composables; HTTP and error handling; Capacitor usage; session security; push listeners; local data; and lifecycle assumptions.
2. Produce an assessment identifying unclear ownership, leaked platform dependencies, broad global state, insecure storage, and cache risks.
3. Present a concrete mapping from current files and responsibilities to the proposed feature/shared/app boundaries, including behavior and build risks.
4. Wait for explicit approval before moving files, creating directories for a migration, or changing references broadly.
5. Migrate feature by feature, preserving behavior and verifying navigation, authentication, and device behavior after each boundary change.

When implementing a functional change in a partially migrated application, align only the affected boundary unless the user explicitly approves broader migration work. Keep structural migration tasks separate from functional behavior changes.

## Assessment Checklist

Before proposing a migration, answer:

- Which capability owns each route, component, request, and reactive state?
- Which state is local, feature-scoped, shared, or incorrectly global?
- Where do HTTP transport, error translation, and credentials enter the application?
- Which views or components call Capacitor directly?
- How are session restoration, refresh, logout, and account changes coordinated?
- How are push payloads received, interpreted, authorized, and routed in every app state?
- What data persists on-device, who owns it, when does it expire, and how is it cleared?
- What exact file and dependency mapping can be changed incrementally without altering observable behavior?

Present the answers and proposed mapping for approval. Do not begin structural changes before that approval.
