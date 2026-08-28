## 1. Skill Authoring

- [x] 1.1 Create `.opencode/skills/engineering/clean-backend-architecture/SKILL.md` with the required English frontmatter, `pattern-bound` applicability metadata, and applicability limits; verify its name matches its directory and it conforms to `docs/skill-authoring.md`.
- [x] 1.2 Document the five-part responsibility model, Dependency Rule, ports-and-adapters distinction, and Bootstrap Composition Root; verify the skill includes the exact core summary phrase and no inner layer depends on adapters or infrastructure.
- [x] 1.3 Document the demand-driven directory map, semantic numbering, flat `00-shared` constraints, and feature-oriented use-case organization; verify Infrastructure categories remain unnumbered and the skill does not require empty directories.
- [x] 1.4 Document classification criteria for domain elements, policies, validation, interface translation, ports, implementations, and Domain Events; verify the skill distinguishes Domain Events from transport-specific Integration Events.
- [x] 1.5 Document framework-boundary guidance, anti-ceremony rules, and safe new-backend versus existing-backend adoption workflows; verify the migration guidance requires inventory, proposed mapping, and explicit approval.

## 2. Discoverability And Validation

- [x] 2.1 Add `clean-backend-architecture` to the README skill catalog with Engineering, Pattern-bound, and its material assumptions; verify the catalog entry matches the skill frontmatter.
- [x] 2.2 Review the skill against `openspec/specs/skill-conventions/spec.md`, `docs/skill-authoring.md`, and the change delta; verify every specified requirement and scenario is covered.
- [x] 2.3 Run `openspec validate add-clean-backend-architecture-skill --strict` and resolve any validation failures; verify the command exits successfully.
