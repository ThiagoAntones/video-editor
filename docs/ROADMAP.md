---
description: Planejamento de fases, incrementos (specs) e dependências do MVP.
status: rascunho
---

# Roadmap

## Objetivos e prioridades

Entregar o MVP de clipagem e edição automática de lives (`9:16`) em incrementos verticais verificáveis, priorizando primeiro a qualidade do algoritmo de detecção e corte automático e, em seguida, a experiência completa na aplicação Web.

### Critério de liberação para criação de Specs
Conforme o fluxo do projeto, a criação das specs em `docs/specs/<slug>/SPEC.md` e a configuração técnica da stack aguardam a aprovação explícita de:
- [PRD](PRD.md) (`status: rascunho`)
- [UX e UI](UX-UI.md) (`status: rascunho`)
- [Design Técnico](DESIGN.md) (`status: rascunho`)

## Etapas e dependências

### Fase 1 — Fundação do Pipeline e Detecção Básica
- [ ] `01-ingestao-midia-e-transcricao` — Ingestão de vídeo local/VOD (`yt-dlp`), extração de áudio `16kHz`, vídeo proxy `480p` e transcrição com alinhamento por palavra (`Faster-Whisper` + `WhisperX`).
  - Dependências: nenhuma (após configuração técnica inicial).
- [ ] `02-sinais-multimodais-e-scoring` — Extração de sinais de áudio (`Silero VAD` + picos RMS/z-score), sinais de chat (`chat-downloader`) e visão básica, fusão temporal, ranqueamento semântico via LLM e NMS temporal.
  - Dependências: `01-ingestao-midia-e-transcricao`.

### Fase 2 — Motor de Edição Automática 9:16
- [ ] `03-edicao-jumpcut-e-reframing` — Remoção automática de silêncios (*jump-cuts*) com remapeamento temporal determinístico e *Smart Reframing* (*Split Gameplay+Webcam*, *Full Facecam* suavizado e *Blur*).
  - Dependências: `01-ingestao-midia-e-transcricao`, `02-sinais-multimodais-e-scoring`.
- [ ] `04-legendas-dinamicas-e-exportacao` — Gerador de legendas `.ass` palavra por palavra com *safe zones*, normalização `-14 LUFS` e exportação final `1080x1920` (individual e lote).
  - Dependências: `03-edicao-jumpcut-e-reframing`.

### Fase 3 — Aplicação Web e Orquestração Assíncrona
- [ ] `05-api-workers-e-progresso-sse` — API FastAPI, fila Redis + Worker assíncrono, persistência SQLite, cache de artefatos e stream SSE de progresso + endpoint HTTP Range para proxy.
  - Dependências: `01-ingestao-midia-e-transcricao`, `02-sinais-multimodais-e-scoring`, `04-legendas-dinamicas-e-exportacao`.
- [ ] `06-web-curadoria-e-estudio-9-16` — Interface Next.js com criação de projeto, acompanhamento em tempo real, lista ranqueada, player vertical `9:16` com *Safe Zones*, ajuste de trim/webcam/legendas e exportação.
  - Dependências: `05-api-workers-e-progresso-sse`.

### Fase 4 — Calibração e Polimento do MVP
- [ ] `07-calibracao-e-performance` — Calibração de pesos com lives reais de diferentes formatos, suporte a aceleração GPU (`NVENC`/CUDA) e ajustes de qualidade/latência.
  - Dependências: `06-web-curadoria-e-estudio-9-16`.

## Entregas e pendências

- **Specs criadas:** nenhuma ainda (aguarda aprovação de PRD, UX/UI e Design Técnico).
- **Releases planejadas:** a definir após conclusão da Fase 1 ou aprovação da sequência do MVP.
- **Pendências abertas:**
  - Aprovação de [PRD.md](PRD.md), [UX-UI.md](UX-UI.md) e [DESIGN.md](DESIGN.md).
  - Respostas às questões de [UX-UI.md](UX-UI.md#validação-e-pendências) e [DESIGN.md](DESIGN.md#validação-e-pendências) (provedor LLM, GPU local vs Docker, limites de duração/upload).
