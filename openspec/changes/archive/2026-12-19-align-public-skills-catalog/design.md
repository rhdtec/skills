# Design

## Context

See `proposal.md` for the motivation and scope. The repository is a public GitHub repository on `main`, with remote skills at `skills/<skill-id>/SKILL.md` and an HTTP catalog manifest at `skills/index.json`. OpenCode resolves files in each entry relative to `<catalog-base>/<entry-name>/`. Repository-local OpenSpec tooling is stored under `.agents/skills/` and is not part of the published index.

## Goals / Non-Goals

**Goals:**
- Make the README and authoring guide describe the existing remote-catalog layout and the raw-GitHub OpenCode configuration accurately.
- Keep the remote index, authoring rules, and active `skill-conventions` spec consistent.
- Make the root MIT license explicit and preserve local OpenSpec tooling outside the remote index.

**Non-Goals:**
- Move or rewrite skill contents, add skills to the public index, or modify OpenSpec workflow skills.
- Add automation or dependencies to generate or validate the catalog.
- Commit an OpenCode consumer configuration to this repository; document the configuration for users instead.

## Decisions

### Use the raw GitHub directory as the OpenCode catalog base

Document `https://raw.githubusercontent.com/rhdtec/skills/main/skills/` as the base URL in the README and show it in the `skills` array of an OpenCode config. Explain that OpenCode fetches `index.json` at that base and then fetches each entry's files under `<base-url>/<entry-name>/`.

Alternative considered: linking directly to `index.json`. Rejected because OpenCode expects the catalog base URL, not the index file URL, in the configuration.

### Keep published skill directories flat

Use `skills/<skill-id>/SKILL.md`, matching each index entry's `name`. Preserve domain as a classification in the README rather than adding a domain directory level. This keeps the catalog's file resolution unambiguous and avoids changing skill IDs or index paths.

Alternative considered: nesting files under `skills/<domain>/<skill-id>/`. Rejected because it does not match the current index contract (`<base-url>/<entry-name>/<file>`) and would require special path conventions for each entry.

### Treat catalog version bumps as part of skill authoring

Update the authoring guide to require incrementing an entry's `version` whenever any listed skill file changes. Keep each entry's file paths relative to its skill directory and list all required files. This is a contributor-maintained contract; validation automation is outside scope.

### Keep `.agents/skills` local and declare repository-wide MIT licensing

Retain OpenSpec workflow skills in `.agents/skills/` for contributors working in this repository, but do not add them to `skills/index.json`. Add the MIT license at the repository root for the whole repository, with the copyright notice `Copyright (c) 2026 RHD Consultoria em Tecnologia da Informação LTDA`, consistent with the user's decision and current skill frontmatter.

## Risks / Trade-offs

- [The `main` branch URL changes as the repository evolves] -> Keep the catalog URL centralized in the README and use index version increments to tell OpenCode when cached skill content changes; users needing a fixed snapshot can substitute a tag or commit URL.
- [Manual index maintenance can drift from files] -> Make index completeness and version increments explicit in the authoring guide and tasks; automated validation remains a possible later enhancement.
- [The root MIT license also covers repository-local OpenSpec tooling] -> Apply the confirmed repository-wide MIT decision consistently; do not imply that `.agents/skills` is downloadable from the remote catalog.
