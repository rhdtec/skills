## Why

APIs HTTP desenvolvidas por diferentes projetos podem divergir em URLs, payloads, paginação, erros e concorrência, elevando o custo de clientes e manutenção. O catálogo precisa de uma skill reutilizável que estabeleça um contrato RESTful prático sem impor JSON:API como formato de recurso.

## What Changes

- Add a cross-project `rest-api-conventions` engineering skill for resource-oriented HTTP APIs.
- Define conventions for versioned URLs, UUID resource identifiers, camelCase JSON representations, and ISO-8601 date values.
- Define collection pagination, filtering, sorting, response payloads, and JSON:API-inspired error responses.
- Define safe mutation contracts: idempotent POST creation, ETags, conditional writes, RFC 6902 JSON Patch, and deletion semantics.
- Require OpenAPI endpoint documentation and update the repository skill catalog.
- Exclude asynchronous-operation resources and HTTP caching guidance from the initial skill scope.

## Capabilities

### New Capabilities
- `rest-api-conventions`: Provide a reusable REST API convention covering resource design, representations, requests, responses, errors, mutation safety, and endpoint documentation.

### Modified Capabilities

- None.

## Impact

- Adds a skill under `.opencode/skills/engineering/` and exposes it in `README.md`.
- Adds no runtime dependencies, application APIs, or changes to existing skills.
