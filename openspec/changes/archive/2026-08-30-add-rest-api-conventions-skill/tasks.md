## 1. REST API Convention Skill

- [x] 1.1 Create the cross-project `rest-api-conventions` skill under the engineering domain with required metadata and applicability boundaries, and verify its frontmatter and `## Applicability` section satisfy `docs/skill-authoring.md`.
- [x] 1.2 Document the versioned resource URL, UUID, simple JSON representation, date, null-handling, pagination, filtering, and sorting contracts, and verify every required convention has a normative rule and example.
- [x] 1.3 Document POST idempotency, creation responses, JSON:API-inspired errors, ETags, RFC 6902 PATCH, and DELETE semantics, and verify the documented headers, status codes, and error codes match the specification.
- [x] 1.4 Add an endpoint-design and OpenAPI documentation checklist, including applicable query controls, preconditions, mutable fields, success headers, errors, and examples; verify it covers every required OpenAPI contract item.

## 2. Discoverability

- [x] 2.1 Add `rest-api-conventions` to the repository skill catalog with its engineering domain, cross-project classification, and material requirements, and verify the README entry matches the skill metadata.

## 3. Validation

- [x] 3.1 Review the skill against `openspec/specs/skill-conventions/spec.md` and `openspec/specs/rest-api-conventions/spec.md`, and verify its scope excludes asynchronous-operation resources and HTTP caching guidance.
- [x] 3.2 Run `openspec validate add-rest-api-conventions-skill --strict` and resolve any validation failures.
