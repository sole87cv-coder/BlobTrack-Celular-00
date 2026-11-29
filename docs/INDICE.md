# Índice da documentação

Este índice ajuda a encontrar o documento certo sem abrir tudo. A documentação não roda no app; mudar docs não altera o instrumento.

## Comece por aqui

| Documento | Para que serve |
|---|---|
| [`../README.md`](../README.md) | **Guia principal (didático).** O que é o BlobTrack, como rodar, mapa de pastas/arquivos, semáforo do que pode mexer, como funciona som/rastreio e como cuidar do desempenho no celular. |
| [`tutorial-youtube-blobtrack.md`](tutorial-youtube-blobtrack.md) | **Tutorial passo a passo no VS Code**, em 4 capítulos, no estilo roteiro de YouTube: base/câmera, detecção de blobs, som/interação e acabamento/publicação. |
| [`diagnostico-atual.md`](diagnostico-atual.md) | Estado atual, validações, pendências de aparelho real e histórico recente de mudanças. |
| [`diagnostico-cirurgico.md`](diagnostico-cirurgico.md) | Contratos congelados e correções cirúrgicas (detecção, IDs, ROI, absorção, orçamento). |

## Operação e manutenção

| Documento | Para que serve |
|---|---|
| [`blobtrack-benchmark.md`](blobtrack-benchmark.md) | Como rodar e interpretar o benchmark do núcleo. |
| [`device-matrix.md`](device-matrix.md) | O que foi testado em emulador e o que falta testar em aparelhos reais. |
| [`gravacao.md`](gravacao.md) | Fluxo de gravação/exportação. |
| [`perf-antes-depois.md`](perf-antes-depois.md) | Comparações históricas de desempenho. |
| [`faxina-inventario.md`](faxina-inventario.md) | Inventário de arquivos e limpeza. |

## Histórico

| Documento | Para que serve |
|---|---|
| [`historico/`](historico/) | Relatórios antigos, encerrados. Úteis como contexto, não como instrução principal. |

## Convenção rápida

- 🟢 Pode mexer: documentação, textos, CSS.
- 🟡 Meça e teste: app.js, render, áudio, gravação, perfil de qualidade, cache do `sw.js`.
- 🔴 Contrato congelado: `src/domain/blobTrackerCore.js`, `src/blob-tracker.js`, testes de contrato, `sessionLock`, estratégia de cache/PWA e `android/`.

Regra prática: **uma mudança por vez, `npm test`, `git diff --check`, e registre o que não foi medido no aparelho real.**