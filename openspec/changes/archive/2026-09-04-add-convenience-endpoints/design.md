## Context

The REST API conventions currently prescribe canonical resource URLs, individual representations, and paginated collection responses. See `proposal.md` for the motivation. The skill needs a narrow route category that accommodates authenticated context and named operational views without treating every query parameter value as its own endpoint.

## Goals / Non-Goals

**Goals:**

- Add a self-contained convenience-endpoint section after the collection-query rules.
- Make the response contract derive from the endpoint cardinality: one resource or a collection.
- Give API designers a testable criterion for deciding whether a named collection view is warranted.

**Non-Goals:**

- Define mutation aliases, action URLs, new authorization behavior, or caching policy.
- Replace canonical collections and their filters with named routes.
- Change existing API contracts.

## Decisions

### Classify endpoints by cardinality

Document two forms:

- A single-resource convenience lookup, such as `GET /v1/users/me`, resolves a resource from request context and returns the normal direct resource representation. It retains individual-read behavior, including a strong ETag.
- A collection convenience endpoint, such as `GET /v1/expense-requests/pending`, returns the normal `{ items, page }` collection representation and follows the existing pagination, query-validation, filtering, sorting, and deterministic-ordering requirements.

This reuses established response contracts rather than introducing endpoint-specific envelopes. An alternative that gives convenience endpoints their own response format was rejected because it adds client branching without domain value.

### Restrict named collection views to non-trivial domain semantics

A named collection endpoint is permitted only when it expresses a stable, documented domain view that cannot be represented as a trivial canonical-collection query. The documentation must define its membership rule.

`/v1/expense-requests/pending` is acceptable only when it means something such as requests requiring an action from the authenticated caller, combining workflow state, assignment, and authorization. If it means only `filter[status]=pending`, the canonical collection filter is required instead.

This prevents endpoint proliferation while allowing clients to consume a server-owned operational view. An alternative allowing arbitrary named aliases was rejected because aliases become an unbounded, inconsistent parallel query language.

### Keep convenience endpoints read-only and canonical routes authoritative

The new guidance limits convenience endpoints to `GET`. Creation, PATCH, and DELETE continue to use canonical URLs. Query parameters on a collection convenience endpoint may only narrow or order its predefined membership; they cannot redefine the named view.

This avoids duplicate mutation surfaces and keeps the named view's domain predicate server-owned. Allowing mutations through aliases was rejected because it duplicates conditional-mutation semantics and obscures the canonical resource location.

## Risks / Trade-offs

- [A vague view name conceals material business rules] -> Require the endpoint documentation to state membership semantics, authorization expectations, and permitted supplemental query parameters.
- [A view may later collapse into a simple filter] -> Prefer the canonical collection until a distinct, stable domain predicate exists; deprecate the alias through normal API versioning if its observable behavior must change.
- [A caller-relative collection can surprise cache or client implementations] -> Mark its authentication and caller context in the endpoint's OpenAPI contract; caching policy remains outside this skill.

## Migration Plan

Add the guidance and examples to the skill as an additive documentation change. No existing endpoint needs migration. If the guidance is adopted by a published API, assess its current routes individually before modifying behavior, following the skill's existing API adoption workflow.
