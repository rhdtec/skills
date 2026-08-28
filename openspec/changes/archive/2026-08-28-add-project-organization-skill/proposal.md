## Why

Repositories do time precisam de uma separacao previsivel entre o que permite desenvolver a aplicacao e o que provisiona ou configura ambientes. Sem essa fronteira, IaC, automacoes de plataforma e ferramentas locais tendem a ser organizadas de forma inconsistente entre linguagens e projetos.

## What Changes

- Adicionar uma skill cross-project para organizar repositorios novos e orientar avaliacoes de repositorios existentes.
- Estabelecer `01-application/` como a area para codigo, testes, empacotamento e ferramentas de desenvolvimento local da aplicacao, incluindo `Dockerfile` e Docker Compose.
- Estabelecer `02-infrastructure/` como a area exclusiva para Infrastructure as Code, como Terraform, Kubernetes e Ansible.
- Declarar `.github/workflows/` como local permitido para CI/CD por ser um caminho exigido pelo GitHub.
- Exigir avaliacao e confirmacao antes de uma skill recomendar ou executar a migracao estrutural de um repositorio existente.

## Capabilities

### New Capabilities
- `project-organization`: Orienta a estrutura e a classificacao de arquivos de repositorios independentes de linguagem.

### Modified Capabilities

- Nenhuma.

## Impact

- Nova skill em `.opencode/skills/` e sua entrada na documentacao de catalogo de skills.
- Nenhuma dependencia externa, API de aplicacao ou mudanca em projetos consumidores.
