---
description: Registro da preparação e configuração do projeto.
preparacao: concluido
configuracao_tecnica: pendente
ambiente_local:
  compose: infra/compose/compose.local.yml
  porta: null
  host: null
  ferramentas: .pbai4devs/tools/
documentos:
  readme: README.md
  contribuicao: null
  changelog: null
  seguranca: null
  adrs: docs/adr
  prd: docs/PRD.md
  ux_ui: docs/UX-UI.md
  design: docs/DESIGN.md
  roadmap: docs/ROADMAP.md
  releases: docs/releases
  specs: docs/specs
  tarefas: docs/tasks
---

# Configuração do projeto

## Documentos existentes

- Inventário e leitura inicial: executado via `.pbai4devs/scripts/inspecionar-projeto/SCRIPT.mjs` em `2026-12-01` (`mode: agentes-sem-aplicacao`, `README.md` e `docs/PRD.md` identificados).
- Caminhos e papéis reaproveitados: `README.md` (raiz) e `docs/PRD.md` (PRD inicial do produto).
- Lacunas e complementos acordados:
  - `docs/README.md` para índice da documentação.
  - `docs/UX-UI.md` para jornadas e interface da aplicação Web.
  - `docs/DESIGN.md` para arquitetura técnica híbrida e decisões de stack.
  - `docs/ROADMAP.md` para planejamento dos incrementos e futuras specs em `docs/specs/`.

## Preparação

- Evidências e pendências:
  - AgentDevKit v0.0.45 instalado para cliente `antigravity` (`purpose: product`, `lang: pt`).
  - `agentdevkit doctor` e `agentdevkit sync --check` executados sem erros (`ok: true`, `issues: []`).
  - Pendente: aprovação explícita de `docs/PRD.md`, `docs/UX-UI.md` e `docs/DESIGN.md` antes da criação das specs em `docs/specs/`.
- README da raiz e entradas dos agentes: `AGENTS.md`, `GEMINI.md` e `README.md` alinhados à fase atual de descoberta/planejamento.

## Configuração técnica

- SO/arquitetura, versões e ferramentas obtidas: pendente (aguarda aprovação do Design Doc e das specs iniciais).
- Serviços, imagens/versões, portas e volumes: a definir após aprovação do Design Técnico.
- Estrutura obrigatória e comandos Makefile: pendente (`src/`, `tests/`, `infra/`, `Makefile`, `.gitignore`, `.editorconfig`, `.gitattributes`, `.dockerignore` ainda ausentes).
- Build, saúde, testes e prova funcional: pendente.
- Evidências e pendências: pendente.

## Manutenção da documentação

Registre os caminhos dos documentos criados na fase apropriada. Produto/design precedem specs, e a configuração técnica da stack ocorre após aprovação de PRD, UX/UI, Design e da primeira Spec/Plano.
