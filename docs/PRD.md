---
description: Requisitos de produto do sistema de clipagem e edição automática de lives (9:16).
status: rascunho
---

# PRD — Sistema de Clipagem e Edição Automática de Lives (9:16)

**Versão:** 1.0 (MVP)  
**Data:** 2026-12-01  
**Status:** Rascunho para Revisão  

---

## 1. Visão Geral e Problema

### 1.1 Contexto
Criadores de conteúdo e canais de cortes produzem dezenas de horas semanais de transmissões ao vivo (lives na Twitch, YouTube, Kick, etc.). Transformar essas lives de 2 a 8 horas em clipes curtos verticais (`9:16`) de alta retenção para TikTok, Instagram Reels e YouTube Shorts exige assistir ao VOD inteiro, identificar momentos com potencial viral, cortar pausas mortas, reenquadrar webcam/gameplay e legendar palavra por palavra.

### 1.2 Problema
O processo manual atual é:
- **Lento e caro:** 1 live de 4 horas pode levar de 2 a 5 horas de triagem e edição para extrair de 5 a 10 bons clipes.
- **Inconsistente:** A seleção de trechos depende da fadiga e subjetividade do editor, frequentemente perdendo bons momentos ou publicando trechos sem gancho inicial (*hook*).
- **Repetitivo:** Tarefas mecânicas (remoção de silêncios, crop 9:16, sincronização de legendas dinâmicas) consomem a maior parte do tempo de edição.

### 1.3 Proposta de Valor
Uma **aplicação Web completa (Front-end + Back-end)** com um **motor híbrido de análise multimodal e edição automática** que ingere uma gravação de live (arquivo ou URL de VOD), detecta e ranqueia automaticamente os trechos com maior potencial de engajamento e retenção, aplica edição vertical automática (`9:16`) e permite ao usuário revisar, ajustar rapidamente e exportar os clipes prontos para publicação.

---

## 2. Objetivos e Métricas de Sucesso (KPIs)

| Objetivo | Métrica (KPI) | Meta do MVP |
| :--- | :--- | :--- |
| **Redução de tempo operacional** | Tempo total do usuário (upload à exportação de 5 clipes) | < 15 minutos por live de 3h |
| **Qualidade da curadoria (Precision@K)** | % dos Top 10 clipes sugeridos considerados aproveitáveis pelo usuário | ≥ 60% sem rejeição |
| **Qualidade de edição automática** | % de clipes exportados sem necessidade de refazer corte ou legenda em editor externo | ≥ 75% |
| **Eficiência de processamento** | Razão entre tempo de processamento e duração do vídeo original (com GPU de entrada/média) | ≤ 0.25x (ex: 1h de vídeo em ≤ 15 min) |
| **Estabilidade do pipeline** | Taxa de conclusão de jobs sem falhas fatais | ≥ 98% |

---

## 3. Público-Alvo e Personas

1. **Streamer / Criador Solo ("O Produtor sem Tempo")**
   - Faz lives frequentes, não tem equipe de edição e quer extrair 3–5 Shorts/Reels por transmissão sem precisar rever a própria live.
2. **Editor / Gestor de Canal de Cortes ("O Curador de Volume")**
   - Acompanha múltiplos streamers, precisa filtrar rapidamente os momentos mais fortes de VODs longos e padronizar legendas e enquadramento em escala.

---

## 4. Escopo do Produto

### 4.1 No Escopo do MVP (Foco: Clipagem de Lives)
- **Ingestão:** Upload de arquivo local (`.mp4`, `.mkv`, `.mov`) ou download via URL de VOD (YouTube/Twitch via `yt-dlp`), com ingestão opcional de histórico do chat quando disponível na URL.
- **Detecção Multimodal de Clipes:** Fusão de sinais de áudio, transcrição + análise semântica via LLM, chat (quando disponível) e análise visual básica (cenas/rostos).
- **Edição Automática 9:16:**
  - Remoção automática de silêncios e pausas mortas (*jump cuts*).
  - Reenquadramento inteligente: modo *Full Facecam* (centralização dinâmica no rosto) e modo *Split Screen* (gameplay + webcam).
  - Legendas dinâmicas automáticas palavra por palavra com destaque (estilo Shorts/TikTok), respeitando *safe zones* das plataformas.
- **Aplicação Web de Revisão e Exportação:**
  - Dashboard de projetos e acompanhamento em tempo real do processamento.
  - Lista de clipes sugeridos ordenados por **Score de Engajamento**, com tags/motivo da escolha pela IA e transcrição.
  - Player de preview `9:16`, ajuste fino de início/fim (*trim*), seleção de template de layout (Split / Facecam / Blur) e edição rápida de texto das legendas.
  - Exportação individual ou em lote em `MP4` (`1080x1920`, H.264, AAC, áudio normalizado).

### 4.2 Fora do Escopo do MVP (Pós-MVP)
- Publicação automática direta via APIs de TikTok/Reels/Shorts e agendamento.
- Suporte a vídeos roteirizados genéricos (vlogs multi-câmera, podcasts com 4+ falantes, tutoriais complexos com B-roll generativo).
- Multi-tenancy SaaS com cobrança/assinatura, workspaces de equipe e permissões avançadas.
- Dublagem automática em outros idiomas ou clonagem de voz.

---

## 5. Jornada do Usuário (Fluxo Principal)

1. **Criação de Projeto:** O usuário acessa a aplicação Web, cria um novo projeto enviando um arquivo de vídeo ou colando a URL de um VOD (e, opcionalmente, selecionando idioma e estilo de live: *Gameplay + Cam*, *Just Chatting*, *Podcast/IRL*).
2. **Processamento em Background:** A UI exibe o progresso em etapas claras (*Download/Extração → Transcrição → Análise de Sinais → Ranqueamento IA → Pronto para Revisão*).
3. **Curadoria e Revisão:** Ao concluir, o usuário vê um ranking de clipes candidatos (ex: Top 10–20) com:
   - Pontuação (0–100) e breakdown dos sinais (Semântica, Áudio, Chat, Visão).
   - Título sugerido, justificativa do gancho (*hook*) e duração estimada.
4. **Ajuste Fino (Opcional):** No editor simplificado do clipe, o usuário pode:
   - Dar play no preview vertical `9:16`.
   - Ajustar ponteiros de início/fim ou desmarcar trechos.
   - Alternar o modo de reenquadramento (ex: ajustar a região da webcam se a detecção automática precisar de correção) e ativar/desativar remoção de silêncios.
   - Corrigir alguma palavra transcrita errada na legenda (ex: gírias ou nicks).
5. **Exportação:** O usuário clica em **Exportar Clipe** ou **Exportar Selecionados**, acompanha a renderização final em alta qualidade e baixa os arquivos `.mp4` (ou `.zip` em lote).

---

## 6. Arquitetura do Algoritmo de Detecção e Edição (Core Engine)

A abordagem é **Híbrida**: processamento pesado de mídia, visão e transcrição rodando **localmente** (custo zero por minuto de vídeo), combinado com **LLM via API** apenas para avaliação semântica de trechos candidatos.

```
[Vídeo Longo + Chat Opcional]
        │
        ▼
(1) Pré-processamento (FFmpeg: áudio 16kHz + vídeo proxy 480p)
        │
        ├──► (2A) Sinais de Áudio (RMS/dBFS, z-score picos, Silero VAD)
        ├──► (2B) Transcrição (Faster-Whisper + WhisperX word-level timestamps)
        ├──► (2C) Sinais de Chat (mensagens/s, densidade de emotes/keywords)
        └──► (2D) Sinais Visuais (SceneDetect + MediaPipe/YOLO Face & Movimento)
                    │
                    ▼
(3) Fusão Temporal & Geração de Candidatos (Janelas 15s–75s + Fronteiras de Frase)
                    │
                    ▼
(4) Ranqueamento Semântico via LLM API (Hook, Arco Narrativo, Emoção, Autonomia)
                    │
                    ▼
(5) Deduplicação (NMS Temporal) ──► Ranking Final + Metadados
                    │
                    ▼
(6) Pipeline de Edição Automática 9:16 (Jump-cut + Smart Reframing + Legendas ASS)
                    │
                    ▼
            [Renderização MP4 1080x1920]
```

### 6.1 Fase 1 — Ingestão e Pré-processamento
- Extração de trilha de áudio em `WAV 16kHz mono` para análise acústica e transcrição.
- Geração opcional de vídeo *proxy* (ex: `480p @ 10-15fps`) para acelerar detecção de cena e rastreamento facial em 4x–8x sem perda relevante de precisão espacial.

### 6.2 Fase 2 — Extração de Sinais Multimodais

#### A. Sinais de Áudio
- **VAD (Voice Activity Detection):** Uso de `Silero VAD` para mapear com precisão intervalos de fala vs silêncio.
- **Picos de Energia e Emoção Acústica:** Cálculo de energia RMS por janelas (ex: 500ms) e *z-score* relativo à linha de base dos últimos 60–120s do próprio streamer (para adaptar-se a microfones altos ou baixos), capturando gritos, gargalhadas, sustos e mudanças abruptas de ritmo.

#### B. Transcrição com Alinhamento Fino
- **Motor:** `Faster-Whisper` + alinhamento forçado (`WhisperX` ou `wav2vec2` para PT-BR/EN) garantindo **timestamps em nível de palavra**.
- *Por que isso é crítico:* Permite cortar exatamente entre palavras (sem "engolir" sílabas no jump-cut) e sincronizar legendas dinâmicas com precisão de milissegundos.

#### C. Sinais de Chat (Quando Disponível)
- Extração via `chat-downloader` (ou importação de JSON do chat).
- Cálculo de taxa de mensagens por segundo (`msg/s`) normalizada pela média móvel da live.
- Detecção de densidade de reações típicas (ex: `KKK`, `LUL`, `OMEGALUL`, `CLIP`, `?`, `POG`, `F`, caixa alta).
- *Nota de compensação:* O chat costuma ter um *delay* de 3 a 10 segundos em relação ao evento real na live; o algoritmo deve aplicar um deslocamento (*lag offset*) negativo na janela de busca do clipe.

#### D. Sinais Visuais
- **Detecção de Faces e Layout:** Detecção periódica para identificar se há webcam em sobreposição (PIP) nos cantos/bordas ou tela cheia no apresentador.
- **Mudança de Cena / Ação:** Variação de histograma/fluxo óptico e cortes de cena (`PySceneDetect`) para detectar transições bruscas de gameplay, telas de vitória/derrota ou reação visual intensa.

### 6.3 Fase 3 — Fusão de Sinais e Ranqueamento Semântico (LLM)

1. **Geração de Regiões de Interesse (ROIs):**
   - Um mapa de "calor multimodal" por segundo combina os sinais locais normalizados:
     $$H(t) = w_a \cdot S_{\text{audio}}(t) + w_c \cdot S_{\text{chat}}(t + \Delta_{\text{lag}}) + w_v \cdot S_{\text{visual}}(t)$$
   - Quando o chat não está disponível, $w_c = 0$ e os pesos restantes são redistribuídos automaticamente.
   - Os picos de $H(t)$ são expandidos para janelas candidatas de 20s a 75s, sempre ajustando o início e o fim para **fronteiras completas de sentença** (via transcrição).
   - *Cobertura complementar:* Trechos com alta densidade verbal sem picos de grito (ex: uma boa história contada com calma ou opinião polêmica) também são amostrados em blocos semânticos para evitar viés exclusivo para "gritaria".

2. **Avaliação Semântica via LLM (API):**
   - Para reduzir custo e latência em lives de 4h+, envia-se à LLM a transcrição segmentada das janelas candidatas (com metadados de intensidade de áudio/chat) solicitando saída estruturada (JSON):
     - **Hook Score (0–10):** Os primeiros 3 segundos despertam curiosidade, choque ou riso?
     - **Completude Narrativa (0–10):** O trecho tem começo, meio e clímax/punchline compreensível sem assistir à live inteira?
     - **Potencial de Retenção/Engajamento (0–10):** Gera emoção, identificação, polêmica saudável ou humor?
     - **Ponto ideal de início e fim (timestamps sugeridos):** Refinamento fino para começar direto no gancho e encerrar logo após o clímax.
     - **Metadados gerados:** Título curto sugestivo, justificativa da seleção e 3–5 hashtags.

3. **Score Final e Deduplicação:**
   - Cálculo de `Score_Final (0–100)` combinando o score da LLM e os sinais multimodais.
   - **Non-Maximum Suppression (NMS) Temporal:** Clipes candidatos com sobreposição temporal > 30% mantêm apenas o de maior pontuação.

### 6.4 Fase 4 — Edição Automática e Renderização (9:16)

1. **Remoção Automática de Silêncios (*Jump-Cuts*):**
   - Silêncios detectados pelo VAD com duração maior que o limiar configurável (padrão MVP: `600ms`) são removidos ou encurtados, preservando uma margem de respiro (`100ms–150ms` antes/depois da fala) para evitar cortes robóticos.
   - Preservação de risadas ou sons não verbais de reação acima de um limiar de energia para não cortar o *timing* cômico.

2. **Reenquadramento Inteligente (*Smart Reframing*):**
   - **Modo A — Split Screen (Gameplay + Webcam):** Identifica a caixa delimitadora (*bounding box*) da webcam e a região principal de gameplay (16:9). Empilha verticalmente em `1080x1920` (ex: webcam recortada nos 35–40% superiores, gameplay centralizada/zoomada nos 60–65% inferiores, ou configurável).
   - **Modo B — Full Facecam (Just Chatting / IRL):** Aplica crop `9:16` centrado dinamicamente no rosto ativo, utilizando filtro de suavização temporal (EMA / média móvel exponencial com zona morta) para evitar tremedeira de câmera.
   - **Modo C — Fallback / Blur Background:** Caso nenhuma webcam seja detectada, centraliza a ação principal em `16:9` sobre fundo desfocado (`boxblur`) preenchido em `9:16`.
   - O usuário pode sobrescrever a detecção automática no editor Web caso o layout da live seja atípico.

3. **Legendas Dinâmicas Automáticas:**
   - Geração de arquivo `.ass` (Advanced SubStation Alpha) a partir dos timestamps por palavra.
   - Agrupamento em blocos curtos (2 a 4 palavras por linha) com destaque colorido na palavra falada no momento (*karaoke/active highlight*), fonte legível com contorno/sombra forte e posicionamento na *Safe Zone* central-inferior (acima dos overlays de UI do TikTok/Reels/Shorts).

4. **Acabamento de Áudio e Vídeo:**
   - Normalização de loudness para `-14 LUFS` (padrão de redes sociais) com limiter para evitar clipping.
   - Exportação em `1080x1920`, `30fps` ou `60fps` (herdando ou limitando à origem), codec `H.264` (aceleração por hardware `NVENC`/`QSV`/`AMF` quando disponível, fallback `libx264`).

---

## 7. Requisitos Funcionais (RF)

| ID | Requisito | Prioridade |
| :--- | :--- | :--- |
| **RF-01** | Permitir criar um projeto via upload de arquivo de vídeo local ou URL de VOD (Twitch/YouTube). | Alta |
| **RF-02** | Permitir ingestão automática ou manual de log de chat vinculado ao VOD. | Média |
| **RF-03** | Executar transcrição automática com timestamps em nível de palavra (suporte prioritário a PT-BR e EN). | Alta |
| **RF-04** | Calcular sinais de áudio (VAD e picos de energia), sinais visuais (cenas e detecção facial) e sinais de chat. | Alta |
| **RF-05** | Integrar com LLM via API para avaliar, pontuar, refinar timestamps e gerar título/justificativa dos clipes. | Alta |
| **RF-06** | Exibir fila de jobs e barra de progresso por etapa em tempo real na interface Web. | Alta |
| **RF-07** | Listar os clipes detectados ordenados por Score (0–100) com preview em player vertical `9:16`. | Alta |
| **RF-08** | Permitir ajuste manual de início/fim (*trim*) de cada clipe na UI Web. | Alta |
| **RF-09** | Aplicar e permitir alternar o modo de reenquadramento (Split Gameplay+Cam, Full Facecam, Blur) com ajuste manual da área da webcam se necessário. | Alta |
| **RF-10** | Aplicar remoção automática de silêncios com opção de ativar/desativar por clipe. | Alta |
| **RF-11** | Gerar legendas dinâmicas sincronizadas com opção de editar o texto transcrito e escolher estilo básico (cor de destaque/posição) antes de exportar. | Alta |
| **RF-12** | Renderizar e permitir download de clipes individuais ou em lote (`MP4 1080x1920`). | Alta |

---

## 8. Requisitos Não-Funcionais (RNF)

- **RNF-01 (Processamento Assíncrono):** Nenhuma operação pesada (download, transcrição, análise ou renderização) pode bloquear a thread principal da API Web; deve rodar em workers dedicados com fila persistente.
- **RNF-02 (Resiliência e Retomada):** Etapas intermediárias (áudio extraído, transcrição JSON, sinais detectados) devem ser cacheadas em disco por projeto para evitar reprocessamento em caso de falha ou re-ranqueamento.
- **RNF-03 (Uso de Memória em Vídeos Longos):** O processamento de vídeo e áudio de lives de até 8 horas não deve carregar o vídeo inteiro em RAM (streaming por chunks via FFmpeg/OpenCV).
- **RNF-04 (Portabilidade de Hardware):** O sistema deve funcionar com aceleração CUDA (GPU NVIDIA) para alta velocidade e possuir fallback funcional em CPU.
- **RNF-05 (Abstração de LLM):** O provedor de LLM deve ficar atrás de uma interface configurável (suportando troca fácil entre modelos como Gemini, OpenAI, Anthropic ou endpoint compatível).
- **RNF-06 (Observabilidade):** Logs estruturados por `project_id` e `job_id`, além de estimativa de custo de tokens LLM consumidos por vídeo.

---

## 9. Arquitetura Técnica Sugerida

### 9.1 Stack Tecnológica
- **Front-end:** Next.js (React + TypeScript) + Tailwind CSS.
  - Player de vídeo HTML5 customizado com overlay interativo de *Safe Zones* e preview de legendas em tempo real (antes mesmo do render final pesado).
  - Comunicação de status via Server-Sent Events (SSE) ou WebSockets.
- **Back-end (API):** Python com **FastAPI** (integração direta com bibliotecas de ML/áudio/vídeo).
- **Workers / Fila:** **Celery + Redis** (ou `ARQ`/`RQ` para setup mais leve no MVP local).
- **Motor de Mídia e IA Local:**
  - `FFmpeg` / `FFprobe` (manipulação, corte, filtros de crop/blur, queima de legenda `.ass`, normalização `loudnorm`).
  - `yt-dlp` + `chat-downloader` (ingestão de VOD e chat).
  - `faster-whisper` + `whisperx` (transcrição e alinhamento de palavras).
  - `silero-vad` + `librosa`/`numpy` (VAD e picos acústicos).
  - `opencv` + `mediapipe` / `ultralytics` (detecção facial e análise visual).
  - `scenedetect` (cortes de cena).
- **Banco de Dados & Armazenamento:**
  - MVP: `SQLite` (ou `PostgreSQL`) via SQLAlchemy + armazenamento local em disco organizado por `projects/{project_id}/`.

### 9.2 Estrutura Conceitual de Dados
- **`Project`**: `id`, `title`, `source_type` (upload/url), `source_url`, `file_path`, `duration_sec`, `status`, `layout_preset`, `created_at`.
- **`ProcessingJob`**: `id`, `project_id`, `stage`, `progress_pct`, `status`, `error_message`, `metrics_json` (tempo gasto, tokens LLM).
- **`ProjectArtifacts`**: caminhos cacheados para `audio_wav`, `proxy_video`, `transcript_json`, `signals_json`, `chat_json`.
- **`ClipCandidate`**: `id`, `project_id`, `start_sec`, `end_sec`, `score_total`, `score_breakdown_json`, `title`, `hook_reason`, `status` (suggested/approved/rejected/exported).
- **`ClipEditConfig`**: `clip_id`, `trim_start_sec`, `trim_end_sec`, `layout_mode` (split/facecam/blur), `webcam_bbox_json`, `remove_silences` (bool), `captions_enabled` (bool), `caption_overrides_json`, `caption_style_json`.
- **`ExportedClip`**: `id`, `clip_id`, `output_path`, `file_size_bytes`, `render_time_sec`, `created_at`.

---

## 10. Riscos Técnicos e Mitigações

| Risco | Impacto | Mitigação |
| :--- | :--- | :--- |
| **Custo/limite de tokens LLM em lives de 6h+** | Alto custo por análise ou perda de contexto | Pré-filtragem local via picos (áudio/chat/visão) + chunking inteligente com resumo/sobreposição, enviando à LLM apenas janelas de maior potencial ou blocos compactados. |
| **Variedade de layouts de streamers** (webcam muda de lado, sobreposição de alertas, sem webcam) | Corte errado no modo Split ou Facecam | Amostragem de múltiplos frames no início + heurística de confiança; na UI Web, permitir que o usuário arraste/ajuste a caixa da webcam uma vez e aplique a todos os clipes do projeto. |
| **Dessincronia após remoção de silêncios (*jump-cuts*)** | Áudio e vídeo fora de sincronia ou legendas atrasadas | Operar *jump-cuts* via `select`/`aselect` ou concatenação de segmentos exatos em keyframes/re-encode limpo, recalculando os timestamps das legendas `.ass` sobre a nova timeline editada. |
| **Erros de transcrição em gírias PT-BR e nomes próprios** | Legendas com palavras erradas | Permitir dicionário de termos customizados (*initial_prompt* no Whisper com nome do streamer/jogo) + edição rápida inline da legenda na UI Web. |
| **Lentidão de renderização sem GPU dedicada** | Má experiência de espera na exportação | Executar análise no proxy `480p` e usar preview instantâneo no navegador (HTML5 video + CSS/Canvas overlay) para que o render pesado com FFmpeg aconteça apenas nos clipes aprovados na exportação final. |

---

## 11. Roadmap de Implementação Sugerido

### Fase 1 — Fundação do Pipeline (Backend Core)
- Setup do projeto Python (FastAPI + Worker + FFmpeg).
- Ingestão de vídeo (arquivo local e `yt-dlp`), extração de áudio e geração de proxy.
- Integração com `Faster-Whisper` / `WhisperX` e extração de sinais de áudio (`Silero VAD` + picos RMS).
- Protótipo de algoritmo de geração de candidatos + chamada estruturada à LLM para ranqueamento.
- Exportação básica de corte seco `9:16` para validação de qualidade dos trechos escolhidos.

### Fase 2 — Inteligência de Edição Automática
- Implementação da remoção de silêncios (*jump-cut*) com remapeamento de timestamps.
- Implementação do *Smart Reframing* (detecção facial, modo Split Gameplay+Webcam, modo Facecam com suavização, fallback Blur).
- Gerador de legendas dinâmicas `.ass` palavra por palavra com *safe zones*.
- Integração de sinais de chat (`chat-downloader`) e detecção visual de cena.

### Fase 3 — Aplicação Web (Front-end + Integração Completa)
- Interface Web (Next.js) com upload/URL, dashboard de projetos e barra de progresso em tempo real (SSE/WS).
- Tela de curadoria com ranking de clipes, justificativas da IA e player de preview `9:16` em tempo real (sem precisar renderizar a cada ajuste).
- Controles de ajuste fino: trim na timeline, troca de layout/webcam bbox, toggle de silêncios e edição de texto das legendas.
- Fila de exportação final (individual e em lote).

### Fase 4 — Calibração e Polimento
- Testes com lives reais de diferentes gêneros (FPS/MOBA, Just Chatting, IRL, Podcast).
- Ajuste fino dos pesos do algoritmo com base nos clipes aprovados vs rejeitados pelos usuários.
- Otimizações de performance (aceleração GPU NVENC, paralelismo de chunks).

---

## 12. Critérios de Pronto do MVP (Definition of Done)
O MVP será considerado pronto quando um usuário conseguir, pela interface Web:
1. Submeter uma live gravada (ex: 1h–3h em `.mp4` ou link de VOD).
2. Acompanhar o processamento automático sem intervenção manual.
3. Visualizar uma lista ranqueada de clipes sugeridos com preview vertical `9:16`, legendas dinâmicas e reenquadramento aplicado.
4. Ajustar rapidamente o corte, layout ou texto de um clipe e exportá-lo em `.mp4` `1080x1920` pronto para upload no TikTok/Reels/Shorts.

---

## 13. Aprovação

Pendente de aprovação explícita do usuário após revisão final de escopo e prioridades.
