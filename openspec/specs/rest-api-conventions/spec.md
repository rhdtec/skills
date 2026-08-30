# rest-api-conventions Specification

## Purpose

Define a reusable REST API convention that gives teams and coding agents a consistent, safe HTTP contract without requiring JSON:API resource envelopes.

## Requirements

### Requirement: Skill declares a cross-project REST API convention
The repository SHALL provide an English `rest-api-conventions` skill in the engineering domain with `metadata.applicability: cross-project`. The skill SHALL apply its conventions to resource-oriented HTTP APIs while adapting framework, authentication, authorization, and validation mechanisms to the target repository.

The skill SHALL identify GraphQL APIs, RPC-style APIs, streaming protocols, asynchronous-operation resource design, and HTTP cache policy as outside its initial scope.

#### Scenario: Selecting the skill for an HTTP resource API
- **WHEN** a team designs or changes an HTTP API organized around resources
- **THEN** the skill provides the defined REST API contract without requiring a particular language or framework

#### Scenario: Assessing an out-of-scope interface
- **WHEN** a user asks to apply the skill to a GraphQL, RPC, or streaming interface
- **THEN** the skill identifies that the interface is outside its scope

### Requirement: APIs use versioned resource URLs and UUID identities
The skill SHALL require APIs to expose their major version in the URL path as `/v<major>/`, use plural kebab-case resource names, and avoid action verbs in resource URLs. Resource identifiers SHALL be UUIDs in canonical lowercase hyphenated form.

The skill SHALL treat breaking contract changes, including removals, renames, type changes, semantic changes, and observable behavior changes, as requiring a new major URL version. Additive compatible changes SHALL remain in the current major version.

#### Scenario: Designing a collection URL
- **WHEN** an API exposes purchase orders at major version one
- **THEN** the collection URL is `/v1/purchase-orders` and an individual resource URL appends its UUID

#### Scenario: Evolving a compatible representation
- **WHEN** an API adds a compatible optional response attribute
- **THEN** the API keeps the existing major URL version

### Requirement: APIs use simple JSON representations and unambiguous dates
The skill SHALL require success responses to use direct JSON resource representations rather than JSON:API `data`, `relationships`, or `included` envelopes. JSON attribute names SHALL use camelCase.

Instants SHALL use RFC 3339 / ISO-8601 timestamps with an explicit offset and SHALL use UTC `Z` unless a different offset is required by the domain. Civil dates SHALL use `YYYY-MM-DD` without a time. Timestamps without an offset SHALL be prohibited. Optional response attributes whose values are null SHALL be omitted.

#### Scenario: Returning a resource with temporal attributes
- **WHEN** an API returns a resource created at an instant and due on a civil date
- **THEN** it represents the instant as `2026-08-30T14:25:11Z` and the date as `2026-09-15`

#### Scenario: Returning an unset optional attribute
- **WHEN** an optional resource attribute has a null value
- **THEN** the response omits that attribute rather than serializing it as null

### Requirement: Collection queries use documented offset pagination, filters, and sorting
The skill SHALL require collection endpoints to paginate using JSON:API-style `page[number]` and `page[size]` query parameters. Collection responses SHALL contain `items` and `page` objects. Each application SHALL define its own permitted page-size limit. The `page.total` attribute SHALL be optional, and consumers SHALL tolerate its absence.

The skill SHALL use `filter[attribute]` for documented filters and `sort` for documented ordering, with a leading `-` denoting descending order. Each collection SHALL have deterministic ordering, including an identifier tie-breaker. Endpoints SHALL explicitly document permitted filters and sortable attributes.

#### Scenario: Reading a paginated collection
- **WHEN** a client requests `/v1/purchase-orders?page[number]=1&page[size]=20&sort=-createdAt`
- **THEN** the API returns an `items` array and a `page` object containing `number` and `size`, and may include `total`

#### Scenario: Applying a stable order
- **WHEN** multiple collection members have the same requested sort value
- **THEN** the API applies the documented identifier tie-breaker to preserve deterministic pagination

### Requirement: Resource creation is idempotent and returns its representation
The skill SHALL use POST collection endpoints for resource creation. A creation payload SHALL include the client-generated UUID `id`, and every POST request SHALL include an `Idempotency-Key` header containing a UUID. Each application SHALL configure the retention period for idempotency records.

For a new idempotency key and available resource ID, the API SHALL return `201 Created`, the created resource in the body, a `Location` header, and an ETag header. A repeated request with the same idempotency key and matching request identity SHALL return the original outcome. Reuse of an idempotency key with a different endpoint or request identity SHALL return `422` with code `idempotency_key_reused`. A request using an existing resource ID with a different idempotency key SHALL return `409` with code `resource_already_exists`.

#### Scenario: Retrying a successful creation
- **WHEN** a client retries the same POST with the same idempotency key after a network timeout
- **THEN** the API returns the original creation outcome without creating another resource

#### Scenario: Reusing an idempotency key for a different request
- **WHEN** a client sends an idempotency key previously used for a different request identity or endpoint
- **THEN** the API responds with `422` and code `idempotency_key_reused`

### Requirement: APIs return structured errors with consistent HTTP semantics
The skill SHALL require error responses to use a top-level `errors` array modeled after JSON:API. Every error object SHALL include string `status`, `code`, `title`, and `detail` attributes. Errors associated with body content or query parameters SHALL use `source.pointer` or `source.parameter`, respectively. Error responses SHALL include `meta.requestId`, and APIs SHALL also emit the identifier in the `X-Request-Id` response header when a response body is not available.

The skill SHALL define the following HTTP status semantics: `400` for malformed or uninterpretable requests; `401` for unauthenticated requests; `403` for unauthorized requests; `404` for unavailable resources or routes; `409` for state conflicts; `412` for an unsatisfied supplied precondition; `415` for unsupported content types; `422` for semantically invalid input; `428` for missing required preconditions; `429` for rate limiting; `500` for unexpected failures; and `503` for temporary unavailability.

#### Scenario: Reporting a validation error
- **WHEN** a request contains a syntactically valid but semantically invalid email attribute
- **THEN** the API responds with `422` and an error object containing `source.pointer` for that attribute

#### Scenario: Reporting a malformed pagination parameter
- **WHEN** a client sends an invalid `page[number]` query value
- **THEN** the API responds with `400` and an error object containing `source.parameter` set to `page[number]`

### Requirement: Mutations use ETags and restricted atomic JSON Patch
The skill SHALL require individual resource GET responses to return strong ETags. PATCH and DELETE operations SHALL require an `If-Match` precondition. A missing precondition SHALL return `428`, and an ETag that no longer matches SHALL return `412`.

PATCH requests SHALL use `application/json-patch+json` and RFC 6902 documents. They SHALL support only `add`, `remove`, and `replace`, and SHALL apply atomically. The API SHALL reject changes to server-controlled attributes, including `id`, `createdAt`, `updatedAt`, version attributes, and permissions, with `422`. `remove` SHALL clear an optional attribute. A null value SHALL be permitted only where it has an explicit domain meaning.

#### Scenario: Updating with a current ETag
- **WHEN** a client sends a valid RFC 6902 PATCH with a matching `If-Match` header
- **THEN** the API atomically applies the permitted changes and returns the updated resource with a new ETag

#### Scenario: Updating with a stale ETag
- **WHEN** a client sends PATCH using an ETag from an older representation
- **THEN** the API responds with `412` and does not apply any operation

#### Scenario: Patching a server-controlled attribute
- **WHEN** a PATCH document attempts to replace `/id` or another server-controlled attribute
- **THEN** the API responds with `422` and identifies the invalid patch operation through `source.pointer`

### Requirement: Deletion has uniform external semantics
The skill SHALL require DELETE operations to use `If-Match` and return `204 No Content` upon success. Whether deletion is logical or physical SHALL remain an internal implementation choice. A successfully deleted resource SHALL no longer appear in collections, and a subsequent individual read SHALL return `404`.

#### Scenario: Deleting a resource
- **WHEN** a client sends DELETE with the resource's current ETag
- **THEN** the API returns `204 No Content` and subsequent reads of the resource return `404`

### Requirement: Endpoints are documented in OpenAPI
The skill SHALL require each endpoint to be documented in OpenAPI with its method, versioned URL, authentication and authorization expectations, path and query parameters, request schema, validation rules, response schemas, success headers, applicable ETag preconditions, filters, sorting, pagination, mutable PATCH attributes, error statuses and codes, and examples.

#### Scenario: Documenting a mutable collection resource
- **WHEN** a team documents a collection endpoint and its individual resource endpoint
- **THEN** the OpenAPI contract identifies creation idempotency, pagination, permitted query controls, ETag behavior, PATCH restrictions, and possible errors
