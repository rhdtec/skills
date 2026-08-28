## 1. Establish Repository Documentation

- [x] 1.1 Replace the placeholder README with an English private-team skill catalog that lists each current skill, its domain, applicability, and material requirements; verify every discovered `SKILL.md` is represented.
- [x] 1.2 Add an English skill-authoring guide that defines the applicability vocabulary, domain-first placement, required frontmatter, and applicability-section expectations; verify it distinguishes all three classifications with examples.

## 2. Apply the Convention to Existing Skills

- [x] 2.1 Add applicability metadata and an applicability section to `terraform-state-management`, classifying it as pattern-bound and naming unsupported backend contexts; verify its existing state-safety contract remains intact.
- [x] 2.2 Classify the existing OpenSpec workflow skills as tool-specific and add any missing applicability guidance; verify each skill retains valid OpenCode frontmatter and an English description.

## 3. Verify the Catalog Contract

- [x] 3.1 Review the `.opencode/skills/` tree against the catalog and authoring guide; verify all skills use a domain path and exactly one permitted applicability value.
- [x] 3.2 Validate the planned change with `openspec validate establish-skill-conventions --strict`; verify the command completes without validation errors.
