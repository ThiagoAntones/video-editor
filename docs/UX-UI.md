---
description: Jornadas do usuário, fluxos de interface e critérios de experiência da aplicação Web.
status: rascunho
---

# UX e UI

## Referência ao PRD

- Produto: [PRD — Sistema de Clipagem e Edição Automática de Lives (9:16)](PRD.md)
- Escopo coberto: Aplicação Web completa (upload/VOD, acompanhamento de processamento, curadoria ranqueada, ajuste fino `9:16` e exportação).

## Usuários e jornadas

### Personas
1. **Streamer / Criador Solo:** Busca enviar uma live e exportar 3–5 clipes verticais em poucos minutos, usando presets prontos e mínimo ajuste manual.
2. **Editor / Canal de Cortes:** Precisa triar 10–20 sugestões por live, ajustar início/fim com precisão, padronizar área da webcam entre vários clipes do mesmo projeto e exportar em lote.

### Jornadas principais

1. **Novo Projeto (Ingestão)**
   - Entrada: Botão `+ Nova Live` na tela inicial.
   - Opções:
     - **Upload de arquivo** (drag-and-drop com progresso de envio e retomada ou cancelamento) **ou** **URL de VOD** (Twitch/YouTube).
     - **Configurações iniciais opcionais:** Nome do projeto, idioma principal (`pt-BR` padrão, `en`), preset de layout esperado (*Auto-detectar*, *Gameplay + Webcam*, *Just Chatting / Facecam*), dicionário opcional de termos/nicks para melhorar a transcrição e upload/link de chat (quando não vier automático pela URL).
   - Feedback: Validação imediata de formato/URL antes de criar o job e redirecionamento para a tela do projeto.

2. **Acompanhamento do Pipeline (Processamento Assíncrono)**
   - Timeline de etapas visíveis em tempo real (SSE):
     1. *Ingestão & Mídia* (download/extração de áudio e proxy `480p`)
     2. *Transcrição* (`Faster-Whisper / WhisperX`)
     3. *Análise Multimodal* (áudio, chat e visão)
     4. *Curadoria IA* (ranqueamento semântico e geração de títulos)
   - Estados: Barra de progresso por etapa, tempo decorrido, botão de cancelar e mensagem acionável caso ocorra erro em uma etapa (permitindo tentar novamente a partir dos artefatos já em cache).

3. **Curadoria e Ranking de Clipes**
   - Layout em duas colunas (Desktop):
     - **Esquerda (Lista Ranqueada):** Cards ordenados por `Score (0–100)` contendo título sugerido, duração estimada, badges dos sinais fortes (ex: *Gancho forte*, *Pico de áudio*, *Chat explodiu*), justificativa resumida da IA e checkbox para seleção em lote / status (*Sugerido*, *Aprovado*, *Descartado*, *Exportado*).
     - **Direita (Estúdio de Preview e Ajuste Rápido):** Player vertical `9:16` instantâneo com sobreposição visual em tempo real (sem esperar renderização FFmpeg a cada ajuste).

4. **Ajuste Fino no Estúdio 9:16**
   - **Player Vertical Interativo:**
     - Toggle de visualização de **Safe Zones** (overlay semitransparente mostrando áreas ocupadas por UI/descrição/botões do TikTok, Reels e Shorts para garantir que legenda e rosto não fiquem cobertos).
     - Preview em tempo real do reenquadramento selecionado (*Split Gameplay+Webcam*, *Full Facecam*, *Blur Background*) e das legendas dinâmicas sincronizadas.
   - **Controles de Edição Rápida:**
     - **Trim:** Sliders/alças de início e fim sobre a transcrição/waveform com preview do ponto de corte.
     - **Layout / Webcam BBox:** Seletor de modo e botão `Ajustar área da webcam` (retângulo arrastável sobre o frame original 16:9, com opção *Aplicar este recorte da webcam a todos os clipes do projeto*).
     - **Áudio / Ritmo:** Toggle `Remover silêncios automaticamente` (com prévia da nova duração estimada).
     - **Legendas:** Toggle on/off, lista de blocos/palavras clicáveis para correção rápida de texto (ex: gírias/nomes) e seleção de preset visual (cor de destaque da palavra ativa, tamanho e altura vertical).

5. **Exportação (Individual e Lote)**
   - Ação: `Exportar este clipe` ou `Exportar selecionados (N)`.
   - Feedback: Painel/drawer de fila de renderização com progresso de encoding `1080x1920`, botão de download `.mp4` individual ou `.zip` para lote concluído.

## Interface e acessibilidade

- **Tema e Foco Visual:** Interface escura (*dark-first*) para conforto visual em revisão de vídeo e contraste adequado das prévias `9:16`.
- **Responsividade:** Otimizada para desktop (`>= 1280px` para lista + preview lado a lado), com adaptação funcional em telas médias (`>= 768px` empilhando player e controles).
- **Atalhos de Teclado no Estúdio:**
  - `Espaço`: Play / Pause no preview.
  - `J` / `L` ou `←` / `→`: recuar/avançar 1s ou 5s.
  - `↑` / `↓`: navegar entre clipes sugeridos na lista.
  - `A` / `R`: aprovar ou descartar clipe selecionado.
- **Acessibilidade e Contraste:** Labels explícitos em controles de formulário, foco visível via teclado, `aria-live` para mudanças de status da fila de processamento e contraste mínimo WCAG AA em textos de interface e presets padrão de legenda (contorno/sombra forte).
- **Estados Obrigatórios:**
  - *Vazio inicial* (onboarding simples para primeira live),
  - *Processando* (progresso granular + possibilidade de fechar e voltar depois),
  - *Sem clipes acima do limiar* (opção de reduzir sensibilidade do filtro ou visualizar candidatos de menor score),
  - *Erro recuperável* (mensagem clara + botão *Reprocessar etapa*).

## Validação e pendências

- **Critérios de validação no navegador (pós-implementação):**
  - Fluxo completo em navegador real: criar projeto via arquivo de teste, acompanhar progresso em tempo real, alternar layout Split/Facecam, editar uma palavra da legenda, ajustar trim, exportar `.mp4` e validar reprodução do arquivo final.
  - Inspeção visual das *Safe Zones* e ausência de overflow horizontal em `1280x800` e `1440x900`.
- **Pendências para decisão com o usuário:**
  - Confirmar se o tema *dark-first* atende à preferência para o MVP.
  - Confirmar se os 3 presets de layout (*Split Gameplay+Cam*, *Full Facecam*, *Blur*) cobrem os formatos das lives alvo.

## Aprovação

Pendente.
