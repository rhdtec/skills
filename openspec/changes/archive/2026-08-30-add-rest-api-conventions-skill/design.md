## Context

The repository catalogs reusable OpenCode skills under engineering domains. See `proposal.md` for the motivation and `specs/rest-api-conventions/spec.md` for the required behavior.

## Goals / Non-Goals

**Goals:**
- Deliver one readable, framework-independent skill with normative API contracts and examples.
- Make the skill discoverable through the repository catalog and compliant with the existing skill-authoring convention.
- Give users a compact endpoint-design workflow that results in complete OpenAPI documentation.

**Non-Goals:**
- Provide a JSON:API resource-envelope implementation.
- Prescribe application authorization, persistence, framework libraries, or OpenAPI tooling.
- Define asynchronous-operation resources, HTTP caching, bulk operations, or domain-specific deletion retention.

## Decisions

### Place a cross-project skill in the engineering domain

Create `.opencode/skills/engineering/rest-api-conventions/SKILL.md` with `metadata.applicability: cross-project`. REST conventions are applicable across languages and frameworks, while framework integration remains repository-specific.

Alternative considered: make the skill pattern-bound. Rejected because its contract does not require a specific backend architecture or runtime platform.

### Use simple resource bodies with JSON:API-inspired errors

Success responses use direct resource objects and collections use `{ "items": [], "page": {} }`. Errors retain the useful JSON:API `errors` shape, sources, and metadata without adopting JSON:API's resource envelopes.

Alternative considered: adopt JSON:API fully. Rejected because the requested API payloads intentionally avoid its `data`, relationship, and inclusion conventions.

### Use client IDs plus Idempotency-Key for POST creation

POST creation accepts a client-generated UUID in the body and requires a UUID `Idempotency-Key` header. The skill defines observable replay and conflict behavior but leaves idempotency-record storage and retention configuration to each application.

Alternative considered: PUT to a client-known resource URL. Rejected because POST is the chosen creation convention and a separate idempotency key distinguishes request replay from resource identity.

### Protect resource mutations with strong ETags

Individual reads and successful mutations return strong ETags. PATCH and DELETE require `If-Match`, yielding `428` when missing and `412` when stale. The skill keeps ETag generation opaque so applications can use an entity version or other safe representation mechanism.

Alternative considered: field-level automatic merging. Rejected because it obscures conflicts across arrays, derived values, authorization, and domain invariants.

### Restrict PATCH to a safe RFC 6902 subset

PATCH accepts `application/json-patch+json` and supports `add`, `remove`, and `replace`. It is atomic, has an explicit deny-list for server-controlled attributes, uses `remove` to clear optional fields, and permits null only for explicit domain meaning.

Alternative considered: allow the full RFC 6902 operation set. Rejected because `move`, `copy`, and `test` add surface area not required by the convention.

### Use OpenAPI as the documentation contract

The skill directs users to document each endpoint's resource contract, query controls, mutation preconditions, response headers, errors, and examples in OpenAPI. It defines the required documentation content but not a particular generator or specification version.

## Risks / Trade-offs

- [Offset pagination can shift results as collections change] → Require deterministic ordering and document that offset pagination is not a consistency snapshot.
- [Counting every collection can be expensive] → Make `page.total` optional and require consumers to tolerate its absence.
- [Mandatory preconditions add client work] → Return consistent `428` and `412` errors and document ETag headers in OpenAPI.
- [Idempotency replay storage has operational cost] → Keep retention configurable per application while requiring the configured duration to be documented.
- [A broad API convention can conflict with an established public API] → Require inspection of existing API and OpenAPI contracts before proposing a migration; do not infer breaking changes automatically.

## Migration Plan

1. Add the skill and catalog entry without modifying existing skills.
2. Validate the skill's metadata, applicability section, and documented contracts against the repository conventions.
3. Apply the skill prospectively. For an existing API, inspect its routes and OpenAPI contract, present compatibility gaps, and obtain approval before changing published behavior.
4. Roll back by removing the new skill and its catalog entry if it is not adopted; no runtime behavior or stored data is changed by this repository change.
