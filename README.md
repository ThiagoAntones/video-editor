---
description: Apresentação e estado atual do projeto video-editor.
status: rascunho
fase: descoberta
---

# video-editor

Sistema Web com motor híbrido de detecção multimodal e edição automática para transformar lives longas em clipes verticais (`9:16`) com alto potencial de engajamento e retenção (TikTok, Instagram Reels e YouTube Shorts).

## Estado

- **Fase atual:** Descoberta e planejamento de produto (`PRD`, `UX/UI`, `Design Técnico` e `Roadmap` em rascunho para aprovação).
- **Aplicação:** Ainda não implementada (sem código de aplicação ou infraestrutura técnica configurada).
- **Documentos vigentes:**
  - [PRD](docs/PRD.md)
  - [UX e UI](docs/UX-UI.md)
  - [Design Técnico](docs/DESIGN.md)
  - [Roadmap](docs/ROADMAP.md)
  - [Índice de documentação](docs/README.md)

## Pré-requisitos

### Gestão do fluxo de agentes (já ativo)
- **Node.js 24+ (LTS) ou Node.js 18+ com bootstrap local** (testado com Node `v22.14.0` + runtime `v24.23.0` gerenciado pelo AgentDevKit): [nodejs.org](https://nodejs.org/).
- **Git** (para versionamento): [git-scm.com](https://git-scm.com/).

### Stack da aplicação (planejada no Design Técnico — pendente de configuração técnica)
- A definição final será confirmada após aprovação de [docs/DESIGN.md](docs/DESIGN.md) (previstos: Python 3.11+, FFmpeg, Node.js para Next.js, Redis/Docker Compose).

## Começar

1. Revisar e aprovar os documentos de produto e arquitetura: [PRD](docs/PRD.md), [UX-UI](docs/UX-UI.md), [Design](docs/DESIGN.md) e [Roadmap](docs/ROADMAP.md).
2. Após aprovação, criar as specs em `docs/specs/<slug>/SPEC.md` e executar a configuração técnica do ambiente.

Para consultar o próximo passo pelo kit de agentes:

```console
npx --yes --ignore-scripts --package=@pathbit/agentdevkit@0.0.45 agentdevkit next --intent product --lang pt
```

## Estrutura e documentação

- `AGENTS.md` / `GEMINI.md`: instruções compartilhadas para agentes de código (Antigravity).
- `.pbai4devs/`: hub de skills, regras, templates e scripts do AgentDevKit.
- `.agents/`: apontamentos nativos gerados para o cliente Antigravity.
- `docs/`: documentação de produto, UX/UI, arquitetura e roadmap ([docs/README.md](docs/README.md)).

## Verificar e operar

- Verificação da estrutura de agentes:

```console
npx --yes --ignore-scripts --package=@pathbit/agentdevkit@0.0.45 agentdevkit doctor --lang pt
npx --yes --ignore-scripts --package=@pathbit/agentdevkit@0.0.45 agentdevkit sync --check --lang pt
```

- Testes e execução da aplicação permanecem pendentes até o início da implementação.

## Próximos passos

Revisar e aprovar [docs/PRD.md](docs/PRD.md), [docs/UX-UI.md](docs/UX-UI.md) e [docs/DESIGN.md](docs/DESIGN.md) para liberar a criação das primeiras specs a partir de [docs/ROADMAP.md](docs/ROADMAP.md).
