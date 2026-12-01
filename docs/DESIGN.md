---
description: Design técnico da arquitetura híbrida, pipeline de clipagem e aplicação Web.
status: rascunho
---

# Design técnico

## Referências ao PRD e UX/UI

- Produto: [PRD — Sistema de Clipagem e Edição Automática de Lives (9:16)](PRD.md)
- Experiência e Interface: [UX e UI](UX-UI.md)

## Contexto e requisitos

O sistema deve ingerir gravações longas de lives (2h–8h, via arquivo ou URL de VOD), detectar trechos com alto potencial de engajamento e retenção usando **processamento local de mídia/IA + análise semântica via LLM**, permitir revisão e ajuste fino em uma **aplicação Web** sem esperar renderização pesada a cada edição, e exportar clipes finais em `MP4` `1080x1920`.

Principais direcionadores arquiteturais:
- **Baixo custo variável:** Transcrição, VAD, picos acústicos, visão computacional e renderização rodam localmente; apenas os trechos candidatos pré-filtrados são enviados à LLM via API.
- **Processamento longo não bloqueante:** Jobs podem levar minutos; a API deve responder rápido e delegar execução a workers assíncronos com cache intermediário em disco.
- **Preview instantâneo vs Render final:** O navegador faz preview usando o vídeo *proxy* (`480p`) + overlays CSS/Canvas (layout Split/Facecam e legendas sincronizadas); o `FFmpeg` pesado só roda na exportação dos clipes aprovados.
- **Portabilidade de GPU/CPU:** Suporte a CUDA (`faster-whisper` GPU + `h264_nvenc`) com fallback automático para CPU (`int8`/`libx264`).

## Arquitetura e tecnologia

### Visão geral dos componentes

```
┌─────────────────────────┐      HTTP / REST + SSE       ┌──────────────────────────┐
│   Web App (Next.js)     │ ◄──────────────────────────► │   API Server (FastAPI)   │
│  Upload, Curadoria,     │      Range Video Proxy       │  Projetos, Clipes, SSE,  │
│  Preview 9:16 + SafeZ   │                              │  Streaming de Mídia      │
└─────────────────────────┘                              └────────────┬─────────────┘
                                                                      │ Enfileira Jobs
                                                                      ▼
┌─────────────────────────┐                              ┌──────────────────────────┐
│   Armazenamento Local   │ ◄──────────────────────────► │   Redis (Fila / PubSub)  │
│  storage/projects/{id}/ │                              └────────────┬─────────────┘
│  (raw, proxy, wav, json)│                                           │ Consome
└────────────▲────────────┘                                           ▼
             │                                           ┌──────────────────────────┐
             └───────────────────────────────────────────┤  Media & AI Worker       │
                                                         │  FFmpeg, WhisperX, VAD,  │
                                                         │  MediaPipe, LLM Client   │
                                                         └──────────────────────────┘
```

### Stack tecnológica definida (proposta para aprovação)

| Camada | Tecnologia | Justificativa |
| :--- | :--- | :--- |
| **Front-end** | Next.js (App Router), React, TypeScript, Tailwind CSS | Produtividade alta para dashboard, player HTML5 customizado, controle de timeline/crop e suporte nativo a SSE. |
| **Back-end API** | Python 3.11+ com **FastAPI** e Pydantic v2 | Integração direta com o ecossistema de vídeo/ML em Python, tipagem forte de contratos e suporte nativo a streaming/SSE. |
| **Fila e Eventos** | **Redis** + **ARQ** (ou Celery) | Arquitetura leve em `asyncio` (ARQ) ou madura (Celery) para jobs longos, retries, cancelamento e publicação de progresso via Redis Pub/Sub. |
| **Persistência** | **SQLite** (MVP local via SQLAlchemy + Alembic) | Zero fricção de setup no MVP local; abstração via ORM permite migrar para PostgreSQL sem reescrever domínio. |
| **Mídia / Edição** | **FFmpeg / FFprobe** (subprocesso seguro sem shell) | Padrão de indústria para extração de áudio, geração de proxy, filtros `crop`/`boxblur`/`vstack`, queima de `.ass` e `loudnorm`. |
| **Ingestão VOD/Chat** | `yt-dlp` + `chat-downloader` | Cobertura consolidada para VODs e chats de Twitch e YouTube. |
| **Transcrição** | `faster-whisper` + `whisperx` | Execução local rápida (CTranslate2) com alinhamento forçado em nível de palavra, essencial para legendas karaoke e jump-cuts limpos. |
| **Sinais de Áudio** | `silero-vad` + `numpy`/`scipy` | Detecção precisa de fala/silêncio e cálculo local de picos de energia RMS/z-score com baixo consumo de memória. |
| **Sinais Visuais** | `opencv-python` + `mediapipe` (Face Detection) + `scenedetect` | Leve, roda bem em CPU e GPU, suficiente para detectar posição da webcam, rastrear rosto no modo Facecam e detectar cortes de cena. |
| **Análise Semântica** | Interface `LLMProvider` (Gemini / OpenAI / Anthropic compatível) | Evita acoplamento a um único fornecedor; permite trocar modelo por custo/qualidade via variável de ambiente. |

### Pipeline de processamento e algoritmo de corte

1. **Estágio 1 — Ingestão e Proxy (`media_ingest`):**
   - Validação de mídia com `ffprobe` (duração, streams, resolução, fps).
   - Extração de áudio `16kHz mono PCM WAV` e geração de proxy `480p` (`h264` leve com keyframe frequente, ex: `g=30`, para seek instantâneo no player Web).
   - Download/parse de chat quando aplicável (normalizado para lista de `{timestamp_sec, author, text, emotes_count}`).
2. **Estágio 2 — Extração de Sinais (`feature_extraction`):**
   - **Áudio:** Silero VAD gera intervalos `[speech_start, speech_end]`. Cálculo de RMS em janelas de `500ms` e z-score deslizante (`window=90s`) para detectar picos de reação.
   - **Transcrição:** `faster-whisper` + `whisperx` produzem palavras com `[word, start, end, confidence]` e agrupamento em sentenças.
   - **Visão (sobre proxy):** Amostragem (ex: 2 fps) para detecção de faces e inferência de layout dominante (*webcam fixa em PIP* vs *facecam cheia* vs *sem webcam*), além de detecção de mudança de cena.
3. **Estágio 3 — Fusão Temporal e Candidatos (`candidate_generation`):**
   - Construção de série temporal por segundo com pesos configuráveis:
     $$H(t) = w_a \cdot S_{\text{audio}}(t) + w_c \cdot S_{\text{chat}}(t + \Delta_{\text{lag}}) + w_v \cdot S_{\text{visual}}(t)$$
   - Se o chat estiver ausente, $w_c = 0$ e os demais pesos são renormalizados.
   - Picos locais de $H(t)$ geram janelas de 20s–75s ajustadas às fronteiras de sentenças da transcrição.
   - Adição de janelas por densidade/estrutura verbal (chunking semântico) para não ignorar boas histórias ou opiniões ditas em tom calmo.
4. **Estágio 4 — Ranqueamento Semântico via LLM (`llm_scoring`):**
   - Envio em lotes das janelas candidatas (texto com timestamps + dicas de intensidade acústica/chat).
   - Saída estruturada (JSON Schema validado): `hook_score`, `narrative_score`, `emotion_score`, `autonomy_score`, `refined_start_sec`, `refined_end_sec`, `title`, `hook_reason`.
   - Score composto final (0–100) + **NMS Temporal** (remove candidatos com IoU > 0.30 mantendo o maior score).
5. **Estágio 5 — Edição Automática e Exportação (`clip_render`):**
   - **Jump-cuts (remoção de silêncios):** Calculados sobre os intervalos VAD com padding de respiro (`120ms`). Gera uma tabela de mapeamento temporal `T_original → T_editado` para que:
     1. O vídeo/áudio seja concatenado de forma determinística e sincronizada (via `trim`/`atrim` + `concat` no `filter_complex`).
     2. Todos os timestamps das palavras da legenda sejam remapeados para a nova timeline editada antes de gerar o arquivo `.ass`.
   - **Smart Reframing:**
     - *Split:* crop da webcam (`webcam_bbox`) no topo (ex: `1080x720`) + gameplay centralizada/cropada embaixo (`1080x1200`) compondo `1080x1920`.
     - *Facecam:* crop `9:16` seguindo centro facial suavizado por EMA (`alpha=0.15`) com deadzone para evitar micro-oscilações.
     - *Blur:* vídeo `16:9` centralizado sobre cópia ampliada com `boxblur` preenchida em `1080x1920`.
   - **Legendas e Áudio:** Filtro `ass` para queima da legenda dinâmica em *Safe Zone* + `loudnorm=I=-14:TP=-1.5:LRA=11`.

### Contratos principais de API (FastAPI)

- `POST /api/projects` — Cria projeto (multipart upload ou JSON com `source_url`, `language`, `layout_preset`, `whisper_prompt`).
- `GET /api/projects` / `GET /api/projects/{id}` — Lista e detalha projeto, status e artefatos.
- `GET /api/projects/{id}/events` — Stream **SSE** de progresso do job (`stage`, `progress_pct`, `message`, `status`).
- `POST /api/projects/{id}/reprocess` — Reexecuta a partir de uma etapa aproveitando cache em disco.
- `GET /api/projects/{id}/media/proxy` — Serve vídeo proxy com suporte a `HTTP 206 Partial Content` (seek rápido no player).
- `GET /api/projects/{id}/clips` — Lista clipes ordenados por score com config de edição e palavras da transcrição.
- `PATCH /api/clips/{clip_id}` — Atualiza `trim_start_sec`, `trim_end_sec`, `layout_mode`, `webcam_bbox`, `remove_silences`, `captions_enabled`, `caption_overrides`, `status`.
- `POST /api/projects/{id}/webcam-bbox/apply-all` — Propaga ajuste manual de webcam para todos os clipes do projeto.
- `POST /api/projects/{id}/export` — Enfileira renderização de 1 ou N clipes selecionados.
- `GET /api/exports/{export_id}/download` — Download do `.mp4` ou `.zip` em lote.

### Estrutura de repositório planejada (para futura configuração técnica)

```text
video-editor/
├── apps/
│   ├── api/                 # FastAPI + Workers + Pipeline Python
│   │   ├── src/
│   │   └── tests/
│   └── web/                 # Next.js (Front-end)
│       ├── src/
│       └── tests/
├── infra/
│   └── compose/
│       └── compose.local.yml
├── storage/                 # Git-ignored (arquivos locais de projetos e exports)
├── docs/
└── Makefile
```

### Segurança e execução local

- **Proteção contra SSRF e URLs maliciosas:** Validar esquemas (`https://` apenas) e domínios permitidos na ingestão de VODs (Twitch/YouTube no MVP), bloqueando IPs privados/loopback antes de acionar `yt-dlp`.
- **Segurança de subprocessos:** Todas as chamadas a `ffmpeg`, `ffprobe` e `yt-dlp` devem usar lista de argumentos (`subprocess.run([...], shell=False)`), nunca interpolação em string de shell.
- **Limites e uploads:** Limite configurável de tamanho de arquivo, validação de MIME/header via `ffprobe` e sanitização estrita de caminhos (prevenção contra *path traversal* ao servir downloads/proxies).
- **Segredos:** Chaves de API da LLM exclusivamente em variáveis de ambiente (`.env` ignorado pelo Git), jamais logadas ou retornadas ao front-end.

## Alternativas, riscos e qualidade

| Decisão | Alternativa considerada | Escolha e justificativa |
| :--- | :--- | :--- |
| **Fila de jobs** | `BackgroundTasks` em memória do FastAPI vs `Redis + ARQ/Celery` | **Redis + ARQ/Celery**: tarefas de transcrição/renderização duram minutos e não podem ser perdidas se a API reiniciar. |
| **Banco de dados** | PostgreSQL obrigatório desde o dia 1 vs SQLite no MVP | **SQLite (via SQLAlchemy)** no MVP local simplifica setup; troca para Postgres via `DATABASE_URL` é direta quando houver escala multiusuário. |
| **Preview de edição** | Renderizar preview via FFmpeg a cada ajuste vs Preview no browser com proxy | **Preview no browser (HTML5 + CSS/Canvas)**: resposta instantânea ao usuário ao arrastar trim/webcam/legenda; reduz uso de CPU/GPU em > 90%. |
| **Execução do Worker com GPU** | Worker dentro de container Linux vs Worker nativo no host (opcional no Compose) | No Windows/local, suportar execução nativa do worker Python ou via Docker Compose com NVIDIA Container Toolkit para não perder aceleração CUDA/NVENC. |

### Estratégia de testes e qualidade
- **Unitários (Python):** Cálculo de picos RMS/z-score, fusão de sinais com/sem chat, NMS temporal, algoritmo de remapeamento de timestamps pós *jump-cut* e gerador de legendas `.ass`.
- **Integração de Mídia (FFmpeg real):** Fixtures curtas (10s–30s) geradas programaticamente via `ffmpeg` (`testsrc` + áudio sintético com silêncio + fala/tom) para validar corte, crop Split/Facecam, queima de legenda e áudio `-14 LUFS` sem depender de vídeos grandes no Git.
- **E2E Web (Navegador):** Testes reais de fluxo no navegador (Playwright) subindo API + Web contra fixture curta e validando preview `9:16` e exportação final.

## Validação e pendências

- **Decisões pendentes para confirmar com o usuário antes das Specs:**
  1. **Provedor padrão de LLM:** Qual API você prefere usar inicialmente na etapa semântica (ex: Gemini API, OpenAI API ou outra)?
  2. **Ambiente de execução local:** Você pretende rodar localmente em Windows com GPU NVIDIA (CUDA/NVENC) ou prefere priorizar execução via Docker Compose?
  3. **Limite operacional no MVP:** Qual a duração máxima esperada de live por job (ex: até 4h ou 8h) e tamanho máximo de upload local (ex: 10 GB)?

## Aprovação

Pendente.
