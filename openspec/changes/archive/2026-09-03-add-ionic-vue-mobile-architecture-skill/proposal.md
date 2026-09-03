## Why

Os agentes não têm hoje uma convenção para arquitetar ou evoluir aplicações mobile Ionic com Vue de forma consistente. Isso incentiva estado global indiscriminado, dependências de plataforma espalhadas pela UI e migrações estruturais amplas e arriscadas em projetos existentes.

## What Changes

- Adicionar uma skill de engenharia para arquitetura mobile com Ionic, Vue 3 e TypeScript.
- Definir uma organização feature-first, com limites claros entre UI compartilhada, features, infraestrutura de API, armazenamento e adaptadores Capacitor.
- Definir critérios para escolher estado local, composables e stores Pinia sem transformar a store em estado global genérico.
- Estabelecer orientação para ciclo de vida Ionic, autenticação, notificações push e cache local seletivo, sem assumir uma arquitetura offline-first.
- Incluir um fluxo seguro de assessment e migração incremental para projetos existentes.
- Catalogar a skill e sua classificação de aplicabilidade na documentação do repositório.

## Capabilities

### New Capabilities
- `ionic-vue-mobile-architecture`: orientação pattern-bound para agents arquitetarem, avaliarem e evoluírem aplicações mobile Ionic com Vue 3, Composition API e TypeScript.

### Modified Capabilities
- `skill-conventions`: registrar a nova skill no catálogo de habilidades e sua classificação de aplicabilidade.

## Impact

- Novas instruções em `.opencode/skills/engineering/`.
- Atualização do catálogo de skills do repositório.
- Nenhuma alteração em aplicações Ionic existentes, APIs externas ou dependências de runtime nesta mudança.
