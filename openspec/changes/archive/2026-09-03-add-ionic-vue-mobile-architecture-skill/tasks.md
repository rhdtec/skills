## 1. Skill Contract

- [x] 1.1 Inspect existing engineering skill metadata and author `.opencode/skills/engineering/ionic-vue-mobile-architecture/SKILL.md` with the required English, pattern-bound applicability contract; verify its metadata and incompatible-context boundaries match repository conventions.
- [x] 1.2 Document demand-driven feature-first ownership, the shared/app boundaries, and typed shared-component prop/emit/slot contracts; verify the skill does not require empty directories or a single route-view placement.
- [x] 1.3 Document the decision criteria for component state, composables, Pinia, `provide/inject`, transport, Capacitor access, and device persistence; verify the guidance prohibits using tree depth alone to justify a store and requires an explicit cache policy.

## 2. Mobile Cross-Cutting Guidance

- [x] 2.1 Add Ionic lifecycle guidance that distinguishes Vue mount from page visibility and covers retained-page refresh behavior; verify the skill directs visibility-driven work to evaluate Ionic lifecycle hooks.
- [x] 2.2 Add session and authentication boundaries covering secure credential storage, restoration, HTTP credential application, coordinated refresh, and logout cleanup; verify the skill keeps credentials and token handling outside UI components.
- [x] 2.3 Add push-notification guidance that separates native receipt, payload interpretation, and feature reaction for foreground, background, and terminated states; verify navigation is guarded by restored and authorized session state.

## 3. Existing Application Adoption

- [x] 3.1 Add an assessment checklist for feature ownership, state, transport, Capacitor usage, session security, lifecycle, and local data; verify it requires a current-to-target mapping before structural changes.
- [x] 3.2 Add incremental migration guidance requiring explicit approval before file moves or broad restructuring and limiting functional changes to their affected boundary by default; verify the skill distinguishes functional work from migration work.

## 4. Discoverability And Validation

- [x] 4.1 Update `README.md` to catalog `ionic-vue-mobile-architecture` as an engineering, pattern-bound skill with Ionic Vue 3, TypeScript, and Composition API requirements; verify the catalog remains consistent with the existing applicability vocabulary.
- [x] 4.2 Validate the change with `openspec validate add-ionic-vue-mobile-architecture-skill --strict` and inspect the completed skill and catalog entry for the specified behavior.
