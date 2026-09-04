---
name: rest-api-conventions
description: Establish consistent RESTful HTTP API contracts for resources, pagination, errors, idempotent creation, and conditional mutation. Use when designing, documenting, reviewing, or changing a resource-oriented HTTP API.
license: MIT
compatibility: Resource-oriented HTTP APIs documented with OpenAPI; language- and framework-independent.
metadata:
  applicability: cross-project
---

# REST API Conventions

Use this skill to establish or assess a consistent, resource-oriented HTTP API contract. It defines observable HTTP behavior while adapting authentication, authorization, validation, persistence, and framework mechanisms to the target repository.

## Applicability

Use this skill for HTTP APIs organized around resources. Inspect an existing API and its OpenAPI contract before proposing compatibility changes; identify breaking behavior and obtain approval before changing a published version.

Do not use this skill for GraphQL, RPC-style APIs, streaming protocols, or WebSocket interfaces. Asynchronous-operation resource design and HTTP cache policy are outside this skill's scope.

## Resource URLs And Versions

Expose the major API version in every resource URL:

```text
/v1/purchase-orders
/v1/purchase-orders/663ba471-0400-4079-aa95-501eaf43ecbf
```

- URLs MUST use plural, kebab-case resource names.
- URLs MUST model resources, not transport actions. Use `/purchase-orders`, not `/getPurchaseOrders`.
- Resource IDs MUST be canonical lowercase, hyphenated UUIDs.
- Compatible additive changes MAY remain in the current major version.
- Removing or renaming fields, changing a field type or meaning, or changing observable behavior is breaking and MUST use a new major URL version.

Model business actions as resources when they need their own lifecycle. For example, use `POST /v1/purchase-orders/{id}/cancellation-requests` rather than an action URL such as `/cancel`.

## JSON Representations

Return direct JSON representations for individual resources. Do not use JSON:API `data`, `relationships`, or `included` envelopes.

```json
{
  "id": "663ba471-0400-4079-aa95-501eaf43ecbf",
  "status": "draft",
  "createdAt": "2026-08-30T14:25:11Z",
  "dueDate": "2026-09-15"
}
```

- JSON attributes MUST use camelCase.
- Instants MUST use RFC 3339 / ISO-8601 with an explicit offset. Use UTC `Z` unless another offset has domain meaning.
- Civil dates MUST use `YYYY-MM-DD` without a time.
- Never emit a timestamp without an offset, such as `2026-08-30T14:25:11`.
- Optional response attributes whose value is null MUST be omitted.
- A request value of null is valid only when null has explicit domain meaning. Otherwise reject it as semantically invalid.
- In JSON Patch, use `remove` to clear an optional attribute rather than replacing it with null.

## Collections And Queries

Every collection endpoint MUST paginate with JSON:API-style page parameters:

```http
GET /v1/purchase-orders?page[number]=1&page[size]=20&filter[status]=draft&sort=-createdAt
```

```json
{
  "items": [
    {
      "id": "663ba471-0400-4079-aa95-501eaf43ecbf",
      "status": "draft",
      "createdAt": "2026-08-30T14:25:11Z"
    }
  ],
  "page": {
    "number": 1,
    "size": 20,
    "total": 183
  }
}
```

- Collection responses MUST contain `items` and `page`.
- Use `page[number]` and `page[size]`; each application defines its permitted page-size limit.
- `page.total` is optional. Consumers MUST tolerate its absence, including on pages after the first.
- Use `filter[attribute]` only for documented filterable attributes.
- Use `sort` for documented sortable attributes. A leading `-` means descending order.
- Every collection MUST have deterministic ordering, including `id` as a tie-breaker.
- Offset pagination is not a consistency snapshot. Inserts and deletes can shift later pages.

Reject malformed or invalid query parameters with `400` and identify the parameter in `source.parameter`.

## Convenience Endpoints

Convenience endpoints are read-only `GET` routes that resolve a resource from request context or expose a stable named domain view. They MUST NOT introduce a new response envelope, mutation alias, or alternative to canonical resource URLs.

- A convenience endpoint that returns one resource MUST return the direct resource representation and follow the individual-resource GET contract, including a strong ETag.
- A convenience endpoint that returns a collection MUST return the standard `items` and `page` representation and follow every collection-query requirement, including pagination, documented filters and sorting, query validation, and deterministic ordering.
- Creation, PATCH, and DELETE MUST use canonical resource URLs, not convenience endpoints.

Use a named collection convenience endpoint only when it expresses a stable, documented domain view whose membership cannot be represented by a trivial canonical-collection query. Do not create one as an alias for a single `filter[attribute]` value, sort order, or other simple collection subset.

The endpoint documentation MUST define the view's membership rule, authentication and authorization expectations, and permitted supplemental query parameters. Those parameters MAY narrow or order the predefined view, but MUST NOT redefine its membership.

Examples:

```http
GET /v1/users/me
```

This resolves the authenticated caller's user resource. It MUST document its authentication and authorization requirements, return the direct user representation, and include the strong ETag required for an individual resource GET.

```http
GET /v1/expense-requests/pending?page[number]=1&page[size]=20&filter[costCenter]=engineering&sort=-createdAt
```

This is appropriate only when `pending` means a caller-specific operational view, such as expense requests that require an action from the authenticated caller based on workflow state, assignment, and authorization. It MUST NOT mean only `filter[status]=pending`; use the canonical collection filter in that case. Its response MUST contain `items` and `page`, and its documented filters and sorting MUST only narrow or order the pending view with deterministic ordering, including `id` as a tie-breaker.

## Creation And Idempotency

Create resources with POST to the collection URL. The payload MUST include a client-generated UUID `id`, and every POST request MUST include an `Idempotency-Key` header containing a UUID.

```http
POST /v1/purchase-orders
Idempotency-Key: 8a1eea3d-0f01-48d0-9bdc-8c342c0067b3
Content-Type: application/json
```

```json
{
  "id": "663ba471-0400-4079-aa95-501eaf43ecbf",
  "description": "Purchase for September"
}
```

For a new request, respond with the created resource and:

```http
HTTP/1.1 201 Created
Location: /v1/purchase-orders/663ba471-0400-4079-aa95-501eaf43ecbf
ETag: "purchase-order-1"
```

- Each application MUST configure and document its idempotency-record retention period.
- A retry with the same idempotency key and matching request identity MUST return the original outcome without creating another resource.
- Reuse of a key for a different endpoint or request identity MUST return `422` with code `idempotency_key_reused`.
- Reuse of an existing resource ID with a different idempotency key MUST return `409` with code `resource_already_exists`.

The idempotency key identifies a request replay. The payload `id` identifies the resource. Do not treat them as interchangeable.

## Errors

Return errors in a JSON:API-inspired top-level `errors` array. This does not make success payloads JSON:API documents.

```json
{
  "errors": [
    {
      "status": "422",
      "code": "invalid_format",
      "title": "Invalid attribute",
      "detail": "Must be a valid email address.",
      "source": {
        "pointer": "/email"
      }
    }
  ],
  "meta": {
    "requestId": "01J4PBRSC5N567N95Z8N1TKR5G"
  }
}
```

- Every error object MUST include string `status`, `code`, `title`, and `detail` attributes.
- Use `source.pointer` for invalid request-body content and `source.parameter` for invalid query parameters.
- Error responses MUST include `meta.requestId`.
- Responses without an error body, including `204`, MUST expose the request ID in `X-Request-Id`.
- Do not expose stack traces, storage details, or provider error messages.

Use status codes consistently:

| Status | Meaning |
| --- | --- |
| `400` | Malformed or uninterpretable request, including invalid query parameters |
| `401` | Missing or invalid authentication |
| `403` | Authenticated caller lacks permission |
| `404` | Resource or route is unavailable |
| `409` | Valid request conflicts with current resource state |
| `412` | Supplied precondition does not match current state |
| `415` | Unsupported content type |
| `422` | Well-formed request is semantically invalid |
| `428` | Required precondition is missing |
| `429` | Rate limit exceeded |
| `500` | Unexpected server failure |
| `503` | Temporary service unavailability |

## ETags And Conditional Mutation

Individual resource GET responses MUST return a strong ETag. Successful resource creation and PATCH responses MUST return the current ETag. Treat the ETag as opaque; clients must not infer a storage version or format from it.

PATCH and DELETE requests MUST require `If-Match`:

```http
PATCH /v1/purchase-orders/663ba471-0400-4079-aa95-501eaf43ecbf
If-Match: "purchase-order-1"
Content-Type: application/json-patch+json
```

- A mutation without `If-Match` MUST return `428` with code `precondition_required`.
- A mutation with a stale ETag MUST return `412` with code `precondition_failed` and MUST NOT make a change.
- Do not attempt automatic field-level merges after an ETag conflict. Reload the resource and re-evaluate the intended change.

## JSON Patch

PATCH MUST use RFC 6902 with `Content-Type: application/json-patch+json`. Support only `add`, `remove`, and `replace` operations.

```json
[
  { "op": "replace", "path": "/status", "value": "approved" },
  { "op": "remove", "path": "/notes" }
]
```

- A Patch document MUST be atomic. If any operation is invalid, apply none of them.
- Each endpoint MUST document its permitted mutable paths.
- Reject modification of server-controlled attributes, including `id`, `createdAt`, `updatedAt`, version attributes, and permissions, with `422`.
- Reject unsupported operations with `422`.
- For an invalid Patch operation, use `source.pointer` to identify the operation, such as `/0/path`.
- Return `415` when the content type is not `application/json-patch+json`.

## Deletion

DELETE MUST require `If-Match` and return `204 No Content` on success.

```http
DELETE /v1/purchase-orders/663ba471-0400-4079-aa95-501eaf43ecbf
If-Match: "purchase-order-2"
```

Whether deletion is logical or physical is an internal implementation detail. After a successful deletion, the resource MUST not appear in collections and an individual read MUST return `404`.

## OpenAPI Contract Checklist

Document every endpoint in OpenAPI. For each endpoint, include:

- Method and versioned URL.
- Authentication and authorization expectations.
- Path and query parameters, including permitted filters, sortable fields, and pagination.
- Request schemas, validation rules, and nullable-field semantics.
- Response schemas, success status codes, headers, and examples.
- `Idempotency-Key`, `Location`, and ETag behavior where applicable.
- `If-Match` requirements and `428` / `412` responses for mutations.
- Permitted RFC 6902 paths and operations for PATCH.
- Every applicable error status and stable error code.

## Adoption Workflow

### New API

Apply the contract from the first endpoint. Define the OpenAPI document alongside the endpoint behavior and expose only the query controls and mutation paths that the resource supports.

### Existing API

1. Inspect current routes, response representations, error bodies, and OpenAPI contracts.
2. Identify differences from this convention and classify every client-visible difference as compatible or breaking.
3. Present a migration and versioning plan for breaking changes.
4. Obtain explicit approval before altering published API behavior.
