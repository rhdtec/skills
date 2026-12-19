# Tasks

## 1. Public catalog documentation

- [x] 1.1 Update `README.md` to describe this as a public OpenCode skill catalog, show the raw-GitHub base URL `https://raw.githubusercontent.com/rhdtec/skills/main/skills/` in an OpenCode `skills` configuration example, and explain how `index.json` resolves skill files; verify the URL ends at the catalog directory, not at `index.json`.
- [x] 1.2 Update `docs/skill-authoring.md` to require `skills/<skill-id>/SKILL.md` and an entry in `skills/index.json`, describe domain as a catalog classification rather than a folder level, and require a `version` increment whenever a listed skill file changes; verify all five current entries and paths conform.

## 2. Skill-conventions contract

- [x] 2.1 Merge the `skill-conventions` delta into `openspec/specs/skill-conventions/spec.md`, retaining the applicability and classification requirements while aligning the layout, remote consumption, versioning, and `.agents/skills` boundary; verify `openspec validate align-public-skills-catalog --strict` passes.

## 3. Public license and integration checks

- [x] 3.1 Add the standard MIT `LICENSE` at the repository root with `Copyright (c) 2026 RHD Consultoria em Tecnologia da Informação LTDA`; verify the copyright notice, year, and full MIT terms are present.
- [x] 3.2 Validate `skills/index.json` as JSON and verify every remote entry resolves to an existing `skills/<name>/<file>`, all five published skills remain indexed, and no `.agents/skills` entry is added.
