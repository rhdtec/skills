## Why

The REST API conventions define resource and collection endpoints, but do not state when context-specific convenience endpoints are appropriate. Without a boundary, API designs can add aliases for trivial filters and dilute the canonical collection contract.

## What Changes

- Define convenience endpoints as read-only, context-aware resource lookups or named domain views.
- Distinguish the response and HTTP-contract rules for convenience endpoints returning one resource from those returning collections.
- Require collection convenience endpoints to preserve the standard collection contract, including pagination, documented filters, sorting, and deterministic ordering.
- Prohibit convenience collection endpoints that are equivalent to a trivial canonical collection filter.
- Document `/v1/users/me` and a non-trivial, caller-specific `/v1/expense-requests/pending` as examples.

## Capabilities

No capability specs are changed. This is documentation for an engineering skill rather than a behavioral change to an application API.

## Impact

- Affects `.opencode/skills/engineering/rest-api-conventions/SKILL.md`.
- Provides API designers with criteria for adding read-only convenience routes.
