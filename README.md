# BlobTrack Celular

BlobTrack Celular é um **instrumento audiovisual**: ele usa a câmera do celular ou do computador para ver movimento, transforma esse movimento em manchas (blobs) e usa essas manchas para controlar **efeitos visuais** e **som**.

Em linguagem simples: **você se mexe, o app enxerga o movimento e responde com imagem e som**.

- **Link oficial:** https://blobtrak.vercel.app/
- **Cache offline atual:** `blobtrack-celular-00-v119`
- **Plataforma:** navegador (PWA), com versão Android WebView no projeto `android/`.

> Não use espelhos nem links com sufixo de prova (`?v=...final`). O link oficial é o de cima.

---

## 1. Para quem é este README

Este guia foi escrito para pessoas comuns e também para quem vai fazer manutenção manual no projeto. A ideia é explicar:

- o que o app faz;
- como rodar e testar;
- onde fica cada pasta e arquivo;
- o que pode mexer e o que não pode;
- como funciona o som e o rastreio de movimento;
- como mudar com cuidado, pensando no desempenho de celular.

---

## 2. Como usar o app (passo a passo)

1. Abra `https://blobtrak.vercel.app/` no celular ou rode localmente (seção 4).
2. Toque em **Iniciar câmera** e permita o acesso à câmera.
3. O app aprende o fundo nos primeiros instantes. Fique parado um pouco, depois se mova.
4. Os movimentos viram **blobs** (manchas). Eles aparecem como efeitos visuais.
5. No painel, você pode ligar/desligar efeitos visuais, som, ritmo, eco, espaço, coro etc.
6. Para gravar, use o botão de gravação e depois salve o vídeo.

### Dicas rápidas

- **Boa luz ajuda.** O app enxerga diferença entre movimento e fundo.
- **Fundo parado ajuda.** Se o fundo mexe muito, o rastreio pode confundir.
- **Celular fraco precisa de cuidado.** Muitos efeitos juntos podem pesar.
- **PWA:** no navegador compatível, dá para instalar na tela inicial.

---

## 3. Como o app funciona (explicação simples)

Pense no BlobTrack como uma cadeia:

```text
Câmera
  ↓
O app pega um quadro (uma foto rápida do vídeo)
  ↓
Transforma em brilho (claro/escuro)
  ↓
Compara com o fundo aprendido
  ↓
Onde mudou bastante, vira "máscara" de movimento
  ↓
Pixels vizinhos viram manchas (blobs)
  ↓
O app acompanha cada blob entre quadros (ID, posição, velocidade)
  ↓
Os blobs controlam imagem e som
```

### O que é um blob?

Blob é uma **mancha de movimento**. Não é uma pessoa identificada, não é rosto, não é esqueleto. É só uma região que mudou em relação ao fundo.

### O que o blob controla?

- **Visual:** pontos, linhas, janelas, efeitos, guias, rede, distâncias.
- **Som:** altura/nota, intensidade, ritmo/gota d’água, conforme o movimento e as configurações.

---

## 4. Como rodar o projeto no computador

## 4.1 Requisitos

- **Node.js 20+** (para testes).
- **Python** (para servidor local simples) ou outro servidor estático.
- Navegador moderno (Chrome/Edge/Android). Câmera precisa de `localhost` ou `https`.

## 4.2 Rodar localmente (Windows)

Na pasta do projeto:

```powershell
python -m http.server 8000 --bind 127.0.0.1
```

Depois abra:

```text
http://localhost:8000
```

Atalhos prontos:

- Windows: `start-local.bat`
- macOS/Linux: `start-local.sh`

## 4.3 Rodar testes

```powershell
npm test
```

## 4.4 Checagens úteis antes de publicar

```powershell
node --check src/app.js
node --check src/audio-processor.js
node --check src/render/render.js
node --check src/domain/blobTrackerCore.js
node --check sw.js
git diff --check
node scripts/bench-blobtrack.js
```

O benchmark deve ser repetido 3 vezes na mesma máquina. Se houver ruído ambiental, repetir e registrar com honestidade.

## 4.5 Build Android (APK debug)

```powershell
cd android
.\build-apk.ps1
```

O APK é copiado para `dist/BlobTrack-Celular-00-debug.apk`. É build de desenvolvimento, não Play Store. Veja `android/README.md`.

## 4.6 Emulador Android (teste rápido, não substitui celular real)

```powershell
.\start-emulador.bat
```

Útil para fluxo básico. **Não mede** bateria, calor, GPU real, câmera real e comportamento de iPhone.

---

## 5. Mapa de pastas e arquivos (o que tem aqui)

## Raiz do projeto

| Caminho | Para que serve | Pode mexer? |
|---|---|---|
| `index.html` | Estrutura da página/app (botões, painéis, canvas, textos base). | 🟡 Com cuidado |
| `sw.js` | Service Worker: cache offline/PWA. | 🟡 Só com cuidado; ao mudar app, subir cache |
| `manifest.webmanifest` | Configuração de instalação PWA (nome, ícones, cores). | 🟡 Com cuidado |
| `package.json` | Configuração do projeto Node/testes. | 🟡 Com cuidado |
| `README.md` | Este guia. | 🟢 Sim |
| `start-local.bat` / `start-local.sh` | Atalhos para rodar servidor local. | 🟡 Com cuidado |
| `start-emulador.bat` | Atalho para emulador Android. | 🟡 Com cuidado |
| `vercel.json` / `.vercelignore` | Configuração de deploy Vercel. | 🟡 Com cuidado |
| `teste.html` / `teste.css` / `teste.js` | Arquivos soltos de teste/manual. Não fazem parte do app principal. | 🟡 Evitar usar em produção |

## `src/` (código principal do app)

| Caminho | Função | Pode mexer? |
|---|---|---|
| `src/app.js` | Cérebro da interface: estado, câmera, loop, áudio, gravação, UI, métricas. | 🟡 Sim, com cuidado |
| `src/app.css` | Estilo visual do app. | 🟢 Sim |
| `src/blob-tracker.js` | Ponte entre vídeo/canvas e o núcleo de rastreio. | 🔴 Contrato sensível |
| `src/domain/blobTrackerCore.js` | Núcleo puro de detecção/rastreio de blobs. | 🔴 Contrato congelado |
| `src/audio-processor.js` | Processador de áudio (AudioWorklet): gera som/ritmo/gota. | 🟡 Sim, com teste de áudio |
| `src/recorder.js` | Lógica de gravação. | 🟡 Sim, testar gravação |
| `src/recording-canvas.js` | Monta o frame de gravação. | 🟡 Sim, testar gravação |
| `src/recording-export.js` | Exporta/compartilha gravação. | 🟡 Sim, testar gravação |
| `src/video-crop.js` | Recorte/composição de vídeo. | 🟡 Sim, com cuidado |
| `src/preferences.js` | Salva/carrega preferências do usuário. | 🟡 Com cuidado |

## `src/audio/`

| Arquivo | Função | Pode mexer? |
|---|---|---|
| `audio.js` | Inicialização de áudio, AudioContext, worklet, bus de sinais. | 🟡 Com cuidado |
| `scales.js` | Escalas/notas musicais. | 🟡 Sim, testar som |
| `scale-router.js` | Escolhe/roteia escala conforme contexto. | 🟡 Sim, testar som |

## `src/core/`

| Arquivo | Função | Pode mexer? |
|---|---|---|
| `deviceProfile.js` | Perfil do dispositivo e ajustes de qualidade. | 🟡 Medir impacto |
| `qualityController.js` | Ajusta qualidade/resolução para manter desempenho. | 🟡 Medir impacto |
| `roiMask.js` | Máscara/região de interesse (ROI). | 🟡 Com cuidado |
| `utils.js` | Funções utilitárias. | 🟡 Com cuidado |

## `src/render/`

| Arquivo | Função | Pode mexer? |
|---|---|---|
| `render.js` | Desenha efeitos visuais, overlay, pontilhado, P&B, janelas etc. | 🟡 Sim, medir FPS/custo |

## `src/ui/`

| Arquivo | Função | Pode mexer? |
|---|---|---|
| `ui/i18n/*.js` | Textos em pt-BR, es, en, fr. | 🟢 Sim (atualizar os 4 idiomas) |
| `ui/navigation.js` | Navegação/abas/painéis. | 🟡 Com cuidado |
| `ui/scales-ui.js` | UI de escalas musicais. | 🟡 Com cuidado |

## `src/session/` e `src/platform/`

| Arquivo | Função | Pode mexer? |
|---|---|---|
| `session/sessionLock.js` | Evita conflito de sessão/câmera. | 🔴 Sensível |
| `platform/wakeLock.js` | Mantém tela acordada quando suportado. | 🟡 Com cuidado |

## Outras pastas importantes

| Pasta | Para que serve | Pode mexer? |
|---|---|---|
| `docs/` | Documentação, diagnósticos, histórico, benchmarks. | 🟢 Sim |
| `tests/` | Testes automatizados. | 🟡 Atualizar quando comportamento muda; não enfraquecer contrato |
| `scripts/` | Scripts de benchmark/QA/utilidades. | 🟡 Com cuidado |
| `icons/` | Ícones do PWA. | 🟡 Com cuidado |
| `android/` | Projeto Android WebView/APK debug. | 🔴 Só com leitura de `android/README.md` |
| `dist/` | Saídas geradas (ex.: APK). | 🟡 Normalmente gerado |

---

## 6. Semáforo de manutenção (regra simples)

## 🟢 Pode mexer com segurança

- Textos de documentação (`README.md`, `docs/`).
- Estilos visuais em `src/app.css`.
- Textos i18n em `src/ui/i18n/*.js` (mudar os 4 idiomas juntos).
- Ajustes visuais pequenos sem quebrar contrato.

## 🟡 Pode mexer, mas medir e testar

- `src/app.js`, `src/render/render.js`, `src/audio-processor.js`, `src/audio/*`.
- `src/core/deviceProfile.js`, `src/core/qualityController.js`.
- Gravação (`src/recorder.js`, `src/recording-canvas.js`, `src/recording-export.js`).
- `sw.js`: **pode mudar o número do cache** quando houver mudança de runtime. Não mexer na estratégia sem necessidade.
- `tests/`: atualizar quando comportamento muda de propósito.

## 🔴 Contrato congelado / alto risco

- `src/domain/blobTrackerCore.js`: núcleo de detecção. Não mudar assinatura/comportamento sem entender testes e benchmark.
- `src/blob-tracker.js`: ponte do ciclo de quadro.
- Testes de contrato: não apagar para “fazer passar”.
- `src/session/sessionLock.js`: sessão/câmera.
- `android/`: tratar como projeto separado.

---

## 7. Como funciona o BlobTrack (rastreamento)

Arquivo principal: `src/domain/blobTrackerCore.js`.

### Passo a passo interno

1. **Recebe pixels** do quadro (baixa resolução para desempenho).
2. **Calcula luminância** (quão claro/escuro cada pixel é).
3. **Aprende o fundo** (calibração inicial e adaptação).
4. **Compara quadro atual com fundo** para achar movimento.
5. **Cria máscara**: pixel de movimento vira 1, resto 0.
6. **BFS (busca em largura)** agrupa pixels vizinhos em componentes.
7. **Filtra por área**: remove manchas pequenas demais ou grandes demais.
8. **Associa blobs novos com blobs antigos** para manter IDs estáveis.
9. **Gera saída**: posição, área, velocidade, caixa, zonas, sinais.

### Contratos importantes (não quebrar)

- `minAreaRatio = 0.00025` (com piso de 6 px).
- `maxAreaRatio = 0.72`.
- Previsão S3: até 3 frames sem detecção, com velocidade.
- Absorção S9: app usa `calibrateFrames: 8, stationaryAbsorbFrames: 8`; fundo 0.02; 1 px/frame de reset.

Se mexer nisso sem cuidado, o app pode: perder blobs, tremer IDs, engolir movimento parado, ou ficar lento.

---

## 8. Como funciona o som

Arquivos principais: `src/audio-processor.js`, `src/audio/audio.js`, `src/audio/scales.js`, `src/audio/scale-router.js`, `src/app.js`.

### Ideia simples

O som não é “tocado por teclado”. Ele é controlado pelo movimento:

- blob se move → gera sinal;
- posição/tamanho/velocidade → influenciam som;
- modo Ritmo ligado → gotas d’água no movimento;
- modo Ritmo desligado → frequência/tom contínuo conforme configuração.

### Cadeia do áudio

```text
BlobTracker detecta movimento
  ↓
app.js monta sinais (energy, speed, zones, blobs...)
  ↓
audio bus envia sinais ao AudioWorklet
  ↓
audio-processor.js gera áudio em tempo real
  ↓
saída no alto-falante
```

### Pontos sensíveis

- **Áudio roda em tempo real.** Se ficar pesado, pode estalar/engasgar.
- **Não criar objetos pesados por amostra/quadro** sem necessidade.
- **Celular fraco sofre primeiro no áudio.** Por isso existe `deviceLimit`/ajustes de qualidade.
- **Mudou comportamento de som?** Teste com `npm test` e teste auditivo real.

---

## 9. Como funciona o visual/render

Arquivo principal: `src/render/render.js`.

O render desenha no canvas: vídeo, efeitos, blobs, overlays, janelas, pontilhado, P&B, guias, rede, distâncias etc.

### Regras práticas

- **Não alocar coisas por frame** sem necessidade.
- Evitar `getImageData`/operações pesadas repetidas se der para reaproveitar.
- Efeitos visuais podem parecer simples, mas custam CPU/GPU no celular.
- Mudança visual pedida pelo usuário é ok; mudança visual acidental não.

### Efeitos principais

- **Inverter:** inverte cores.
- **Preto e Branco:** estilo P&B com linhas/halftone e vídeo conforme configuração atual.
- **Pontilhado:** pontos pretos formando a imagem (contrato importante).

---

## 10. Desempenho em celular: como pensar antes de mexer

Celular tem menos folga que PC. O app precisa fazer tudo ao mesmo tempo: câmera, rastreio, render, áudio, UI, às vezes gravação.

### Regras de ouro

1. **Não faça trabalho pesado por pixel em todo frame.**
2. **Reaproveite buffers/arrays.** Não crie `new` dentro do loop quente sem motivo.
3. **Prefira resolução de análise menor** quando possível.
4. **Meça antes e depois.** `node scripts/bench-blobtrack.js` (3x).
5. **Teste em celular real.** Emulador não mede calor, bateria, GPU real.
6. **Se mexeu no runtime, suba cache do `sw.js`.** Senão o celular pode usar versão antiga.

### Sinais de problema

- FPS cai quando liga efeito.
- Áudio estala/trava.
- Gravação falha ao salvar.
- UI fica lenta ao tocar.

---

## 11. Como mudar parâmetros com segurança

## Antes de mudar

1. Entenda qual arquivo controla o comportamento.
2. Veja se o arquivo é 🟢, 🟡 ou 🔴.
3. Faça **uma mudança por vez**.
4. Rode `npm test`.

## Depois de mudar

1. Rode `node --check` nos arquivos JS principais tocados.
2. Rode `git diff --check`.
3. Se mexeu em rastreio, rode bench 3x.
4. Se mexeu em runtime, suba `CACHE` no `sw.js` e referências de cache.
5. Teste no navegador. Se possível, teste no celular real.

## O que registrar

- O que mudou.
- Por que mudou.
- O que foi testado.
- O que **não foi medido** (ex.: Realme C67, iPhone, bateria).

---

## 12. Tutorial passo a passo: fazer uma mudança segura

### Exemplo A — mudar um texto da interface

1. Abra `src/ui/i18n/pt-BR.js`, `en.js`, `es.js`, `fr.js`.
2. Altere a mesma chave nos 4 idiomas.
3. Rode `npm test`.
4. Recarregue o app.

### Exemplo B — ajustar visual de um efeito

1. Abra `src/render/render.js`.
2. Mexa só no trecho do efeito desejado.
3. Rode `node --check src/render/render.js`.
4. Rode `npm test`.
5. Teste no navegador e no celular.
6. Se publicar, suba cache do `sw.js`.

### Exemplo C — ajustar som

1. Abra `src/audio-processor.js` (ou `src/audio/*`).
2. Faça mudança pequena.
3. Rode `node --check src/audio-processor.js`.
4. Rode `npm test`.
5. Teste com fone/alto-falante, volume baixo e médio.
6. Valide no celular real: estalo, atraso, peso.

### Exemplo D — mexer no BlobTrack

1. Leia `docs/diagnostico-cirurgico.md` e testes de contrato.
2. Entenda o risco: isso pode quebrar rastreio.
3. Mexa o mínimo possível.
4. Rode `npm test` e `node scripts/bench-blobtrack.js` 3x.
5. Não publique sem validar.

---

## 13. Publicação (checklist)

Quando uma mudança de runtime for publicada:

1. `npm test` passando.
2. `node --check` nos arquivos principais tocados.
3. `git diff --check` limpo.
4. `node scripts/bench-blobtrack.js` 3x; se ruidoso, rerun e registrar.
5. Bump do cache em `sw.js` e referências.
6. Atualizar `README.md`/docs com o que mudou e o que não foi medido.
7. Commit, push, verificar `https://blobtrak.vercel.app/`.

---

## 14. Onde ler mais

- `docs/INDICE.md` — índice da documentação.
- `docs/diagnostico-atual.md` — estado atual e histórico recente.
- `docs/diagnostico-cirurgico.md` — contratos e decisões cirúrgicas.
- `docs/blobtrack-benchmark.md` — benchmark do núcleo.
- `docs/device-matrix.md` — matriz de aparelhos e pendências.
- `docs/gravacao.md` — gravação.
- `docs/historico/` — histórico antigo.

---

## 15. Resumo rápido

- **BlobTrack é um instrumento audiovisual.**
- **Câmera vê movimento → blobs → imagem + som.**
- **Não identifica pessoas.**
- **Celular é o limite principal:** desempenho importa.
- **Mude uma coisa por vez, teste, e registre o que não foi medido.**

---

## 16. Créditos, licença e autoria

- **Autor:** Sol Emanuel Calderón Vargas (@V1su4rt)
- **Ano de criação:** 2026
- **Licença:** MIT (código aberto/open source) — veja `LICENSE`.
- **Créditos:** veja `CREDITS.md`.

Você pode usar, modificar e distribuir o projeto, **mantendo o aviso de copyright e a licença MIT**. Ao reutilizar ou divulgar, dê crédito ao autor criativo: *Sol Emanuel Calderón Vargas (@V1su4rt) — BlobTrack Celular (2026)*.

A marca d'água/assinatura **@V1su4rt** identifica o trabalho do autor no app e nos materiais do projeto.
