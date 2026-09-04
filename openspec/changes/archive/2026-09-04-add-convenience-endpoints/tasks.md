## 1. Update REST API Guidance

- [x] 1.1 Add a convenience-endpoints section to the REST API conventions skill, defining read-only single-resource and collection forms; verify it preserves the existing individual and collection response contracts.
- [x] 1.2 Document the eligibility rule for named collection views and the prohibition on aliases equivalent to a trivial canonical filter; verify `/v1/expense-requests/pending` is described as a caller-specific operational view rather than `status=pending`.
- [x] 1.3 Add the `/v1/users/me` and `/v1/expense-requests/pending` examples, including their applicable authentication, ETag, pagination, filter, sort, and deterministic-ordering rules; verify the examples are consistent with the surrounding conventions.

## 2. Validate Documentation Change

- [x] 2.1 Run `openspec validate --change "add-convenience-endpoints"` and verify the change artifacts validate successfully.
