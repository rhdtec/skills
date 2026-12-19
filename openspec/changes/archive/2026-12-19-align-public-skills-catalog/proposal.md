# Proposal

## Why

The repository has moved its publishable skills to a remote OpenCode catalog, but its README, authoring guide, and active skill-conventions spec still describe the former layout or omit how consumers configure the catalog. Aligning these contracts will make the public raw-GitHub catalog discoverable and prevent future skills from being authored outside the indexed layout.

## What Changes

- Document the catalog as public and show the OpenCode `skills` configuration using `https://raw.githubusercontent.com/rhdtec/skills/main/skills/`, including how OpenCode resolves `index.json` and skill files.
- Align the authoring guide with `skills/<skill-id>/SKILL.md` and `skills/index.json`; explain that domain is catalog metadata/classification, not a physical directory level, and that catalog versions must increase when skill files change.
- Update the active `skill-conventions` capability to define the remote catalog layout and discovery expectations.
- Add a root MIT license, consistent with the skills' existing `license: MIT` frontmatter.
- Keep `.agents/skills` as repository-local OpenSpec tooling, outside the remote catalog index.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `skill-conventions`: Define the flat remote-catalog layout and ensure its authoring and discovery contract matches the repository structure.

## Impact

- Documentation: `README.md` and `docs/skill-authoring.md`.
- OpenSpec: the `skill-conventions` capability.
- Repository metadata: add `LICENSE` at the root.
- Catalog: `skills/index.json` remains the remote manifest; `.agents/skills` remains local tooling and is not added to it.
- No runtime dependencies or application behavior change.
