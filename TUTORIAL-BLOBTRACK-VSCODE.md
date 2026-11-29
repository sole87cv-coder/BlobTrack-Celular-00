# Tutorial BlobTrack no Visual Studio Code — como criar um app que transforma movimento em som e imagem

Este arquivo é um roteiro/tutorial em texto, pensado como se fosse um **tutorial de YouTube**, mas feito para quem vai trabalhar no **Visual Studio Code (VS Code)**.

**O que é o BlobTrack?**  
É um instrumento audiovisual: a câmera vê movimento, o app transforma esse movimento em manchas (blobs), e essas manchas controlam efeitos visuais e som.

> Linguagem simples, passo a passo. O foco é você conseguir fazer no VS Code, mesmo sem ser expert.

---

## Antes de começar (preparar o VS Code)

## 1) Instalar o que você precisa

- **Visual Studio Code**: https://code.visualstudio.com/
- **Node.js 20+**: https://nodejs.org/ (para rodar testes)
- **Python 3**: https://www.python.org/ (para servidor local simples)
- **Navegador**: Chrome ou Edge (bom para testar câmera e áudio)

## 2) Extensões úteis no VS Code (opcionais, mas ajudam)

Abra o VS Code → ícone de extensões (quadradinhos) ou `Ctrl+Shift+X` e procure:

- **Live Server** (Ritwick Dey) — para abrir o site local com 1 clique.
- **Error Lens** — mostra erros direto na linha.
- **Prettier** — organiza o código (opcional).
- **ESLint** — ajuda a achar problemas em JS (opcional).

> Você não precisa de todas. Para começar, VS Code + Live Server já ajuda muito.

## 3) Abrir a pasta do projeto no VS Code

1. Crie uma pasta no seu computador, ex.: `blobtrack-celular`.
2. Abra o VS Code.
3. Clique em **File > Open Folder...** (Arquivo > Abrir Pasta).
4. Selecione a pasta `blobtrack-celular`.

Agora essa pasta é seu “projeto”.

## 4) Conhecer o VS Code rapidinho

- **Explorer (lado esquerdo):** seus arquivos e pastas.
- **Editor (meio):** onde você escreve código.
- **Terminal (embaixo):** onde roda comandos. Abra com `Ctrl+'` ou **Terminal > New Terminal**.
- **Problems/Output:** erros e mensagens.

## Regra de ouro

> **Uma coisa por vez.** Crie, salve, teste. No celular, desempenho importa.

---

# Capítulo 1 — A base do projeto e a câmera no VS Code

**Objetivo:** criar a estrutura do app, abrir no navegador e fazer a câmera funcionar.

## Passo 1.1 — Criar arquivos e pastas

No Explorer do VS Code, crie:

```text
blobtrack-celular/
  index.html
  src/
    app.js
    app.css
```

Como fazer no VS Code:
- Clique com botão direito na pasta > **New File** / **New Folder**.
- Ou use os ícones de “Novo arquivo” e “Nova pasta”.

## Passo 1.2 — Criar o HTML básico

Abra `index.html` e coloque:

```html
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>BlobTrack</title>
  <link rel="stylesheet" href="./src/app.css" />
</head>
<body>
  <main>
    <h1>BlobTrack</h1>
    <video id="camera" autoplay playsinline muted></video>
    <canvas id="visual"></canvas>
    <button id="startButton">Iniciar câmera</button>
    <p id="status">Pronto para iniciar.</p>
  </main>

  <script type="module" src="./src/app.js"></script>
</body>
</html>
```

**Por quê?** 
- `<video>` recebe a câmera.
- `<canvas>` é onde vamos desenhar os efeitos.
- `<script type="module">` permite organizar JS em arquivos.

Salve com `Ctrl+S`.

## Passo 1.3 — Criar o CSS básico

Abra `src/app.css`:

```css
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #111;
  color: #fff;
}

main {
  max-width: 900px;
  margin: 0 auto;
  padding: 16px;
}

#camera {
  width: 100%;
  max-height: 240px;
  object-fit: cover;
  display: none; /* podemos esconder depois */
}

#visual {
  width: 100%;
  background: #000;
  border-radius: 12px;
  display: block;
}

button {
  margin-top: 12px;
  padding: 12px 16px;
  font-size: 16px;
  border-radius: 8px;
  border: none;
  cursor: pointer;
}
```

Salve.

## Passo 1.4 — Criar o JS para ligar a câmera

Abra `src/app.js`:

```js
const video = document.getElementById('camera');
const canvas = document.getElementById('visual');
const startButton = document.getElementById('startButton');
const status = document.getElementById('status');
const ctx = canvas.getContext('2d');

startButton.addEventListener('click', async () => {
  try {
    status.textContent = 'Pedindo acesso à câmera...';
    const stream = await navigator.mediaDevices.getUserMedia({
      video: { facingMode: 'environment' },
      audio: false
    });
    video.srcObject = stream;
    await video.play();
    canvas.width = video.videoWidth || 640;
    canvas.height = video.videoHeight || 480;
    status.textContent = 'Câmera ligada!';
    draw();
  } catch (err) {
    console.error(err);
    status.textContent = 'Não consegui abrir a câmera. Veja o console.';
  }
});

function draw() {
  ctx.drawImage(video, 0, 0, canvas.width, canvas.height);
  requestAnimationFrame(draw);
}
```

Salve.

## Passo 1.5 — Rodar no VS Code

### Opção A: Live Server (mais fácil)

1. Instale a extensão **Live Server**.
2. Clique com botão direito no `index.html`.
3. Clique em **Open with Live Server**.
4. O navegador abre, normalmente em `http://127.0.0.1:5500`.

### Opção B: Terminal do VS Code com Python

1. Abra o terminal: `Ctrl+'`.
2. Verifique se está na pasta do projeto.
3. Rode:

```powershell
python -m http.server 8000 --bind 127.0.0.1
```

4. Abra no navegador: `http://localhost:8000`.

> **Importante:** câmera não funciona bem abrindo com `file://`. Use servidor local.

## Passo 1.6 — Testar

1. Clique em **Iniciar câmera**.
2. Permita o acesso à câmera.
3. Você deve ver a imagem no canvas.

Se der erro, abra o DevTools do navegador (`F12`) e veja a aba **Console**.

## Erros comuns no Capítulo 1

- **Permissão negada:** permita a câmera no navegador.
- **Nada aparece:** confira se `video.play()` funcionou e se o canvas tem largura/altura.
- **Erro de módulo/CORS:** você abriu como `file://`; use Live Server ou Python.
- **Câmera ocupada:** feche outro app que esteja usando a câmera.

---

# Capítulo 2 — Detectar movimento (BlobTrack) no VS Code

**Objetivo:** transformar a imagem da câmera em blobs (manchas de movimento).

## Passo 2.1 — Criar arquivo do rastreador

No VS Code, crie:

```text
src/
  blob-tracker.js
```

Isso deixa a lógica de rastreio separada do `app.js`.

## Passo 2.2 — Criar um canvas de análise pequeno

No `app.js`, adicione um canvas escondido para análise:

```js
const analysisCanvas = document.createElement('canvas');
const analysisCtx = analysisCanvas.getContext('2d', { willReadFrequently: true });
```

Use resolução pequena, por exemplo 320px de largura:

```js
const w = 320;
const h = Math.round(320 * video.videoHeight / video.videoWidth);
analysisCanvas.width = w;
analysisCanvas.height = h;
analysisCtx.drawImage(video, 0, 0, w, h);
const image = analysisCtx.getImageData(0, 0, w, h);
```

**Por quê?** Menos pixels = mais leve para celular.

## Passo 2.3 — Calcular luminância

Para cada pixel (R,G,B,A), calcule brilho:

```js
const luma = (r * 0.2126 + g * 0.7152 + b * 0.0722) / 255;
```

Guarde em um array `Float32Array` ou `Uint8Array` normalizado.

## Passo 2.4 — Aprender o fundo

Nos primeiros frames, salve o fundo. Você pode fazer uma média simples.

```js
if (!background) {
  background = new Float32Array(luma.length);
  luma.forEach((v, i) => background[i] = v);
}
```

Depois compare o frame atual com `background`.

## Passo 2.5 — Criar máscara de movimento

```js
const mask = new Uint8Array(w * h);
for (let i = 0; i < luma.length; i++) {
  const diff = Math.abs(luma[i] - background[i]);
  mask[i] = diff > threshold ? 1 : 0;
}
```

`threshold` é a sensibilidade. Comece com algo como `0.2` e ajuste.

## Passo 2.6 — Agrupar pixels em blobs (BFS)

Crie uma BFS/flood fill: quando achar um pixel `1`, visite vizinhos conectados e some área, posição média, caixa.

**Regra simples:** blob = grupo de pixels vizinhos de movimento.

Pseudoideia:

```js
if (mask[i] === 1 && !visited[i]) {
  // abre fila BFS
  // visita vizinhos 4 ou 8
  // calcula área, centro, bounding box
}
```

## Passo 2.7 — Filtrar blobs ruins

- muito pequeno = ruído.
- muito grande = luz mudou ou cena inteira mexeu.

```js
if (area < minArea || area > maxArea) ignore;
```

## Passo 2.8 — Desenhar blobs no canvas

No `draw()`, depois de detectar, desenhe retângulos ou círculos:

```js
ctx.strokeStyle = 'lime';
for (const blob of blobs) {
  ctx.strokeRect(blob.left, blob.top, blob.width, blob.height);
}
```

## Teste do Capítulo 2

No navegador (Live Server):
- fique parado: poucos blobs.
- mexa a mão: blob aparece.
- mude luz bruscamente: pode gerar blob grande (isso é normal no começo).

## Erros comuns no Capítulo 2

- **Muitos blobs:** threshold baixo ou ruído de luz.
- **Nenhum blob:** threshold alto ou fundo mal calculado.
- **Lento:** análise em resolução alta demais.
- **Blob some:** filtro de área muito agressivo.

## Dica de VS Code

Use `console.log(blobs.length)` no `app.js` e veja no Console do navegador (`F12`). No VS Code, você também pode usar comentários TODO para voltar depois.

---

# Capítulo 3 — Som e interação no VS Code

**Objetivo:** transformar movimento em som e criar controles.

## Passo 3.1 — Criar a pasta de áudio

No VS Code, crie:

```text
src/
  audio/
    audio.js
  audio-processor.js
```

Essa separação ajuda: `audio.js` cuida de iniciar áudio; `audio-processor.js` gera o som.

## Passo 3.2 — Iniciar AudioContext com clique do usuário

Navegadores só deixam tocar áudio depois de interação. Use o botão “Iniciar”.

```js
const audioContext = new AudioContext();
await audioContext.resume();
```

## Passo 3.3 — Carregar AudioWorklet

```js
await audioContext.audioWorklet.addModule('./src/audio-processor.js');
const node = new AudioWorkletNode(audioContext, 'blobtrack-audio');
node.connect(audioContext.destination);
```

No `audio-processor.js`, registre o processor:

```js
class BlobTrackAudioProcessor extends AudioWorkletProcessor {
  process(inputs, outputs) {
    // gerar áudio aqui
    return true;
  }
}
registerProcessor('blobtrack-audio', BlobTrackAudioProcessor);
```

## Passo 3.4 — Enviar sinais leves do movimento

Não mande imagem para o áudio. Mande dados pequenos:

```js
node.port.postMessage({
  type: 'signals',
  energy,
  speed,
  blobCount: blobs.length,
  blobs: blobs.map(b => ({ id: b.id, x: b.x, y: b.y, speed: b.speed, size: b.area }))
});
```

## Passo 3.5 — Mapear movimento para som

Exemplo simples:

- mais movimento = mais volume/energia;
- blob mais alto = nota mais aguda;
- blob mais baixo = nota mais grave.

Para “gota d’água”, use um envelope curto: ataque rápido, caindo em frequência.

## Passo 3.6 — Criar controles no HTML

Adicione inputs:

```html
<label>Volume <input id="volume" type="range" min="0" max="1" step="0.01" value="0.8"></label>
<label>Sensibilidade <input id="threshold" type="range" min="0.05" max="0.6" step="0.01" value="0.2"></label>
```

No JS, leia os valores quando mudarem.

## Passo 3.7 — Testar som com cuidado

Use volume baixo no começo. Sons errados podem ser altos/agudos.

**Teste:**
- sem movimento: silêncio ou som calmo.
- com movimento: som responde.
- sem clique/estalo estranho.

## Erros comuns no Capítulo 3

- **Sem som:** AudioContext não iniciou com clique.
- **Estalo:** ataque muito seco; use envelope suave.
- **Áudio travando:** processamento pesado no worklet.
- **Som não combina:** mapeamento de parâmetros ruim — ajuste aos poucos.

## Dica de VS Code

Abra dois arquivos lado a lado: `app.js` e `audio-processor.js`. No VS Code, arraste a aba para dividir a tela. Isso ajuda muito.

---

# Capítulo 4 — Acabamento e finalização no VS Code

**Objetivo:** deixar o app pronto para uso, teste e publicação.

## Passo 4.1 — Organizar pastas

Uma organização boa:

```text
src/
  app.js
  app.css
  blob-tracker.js
  audio-processor.js
  audio/
  render/
  core/
  ui/
docs/
tests/
```

**Por quê?** Quando o projeto cresce, organização evita bagunça.

## Passo 4.2 — Melhorar o visual

No `render.js` ou na parte de desenho, adicione efeitos:

- Inverter cores;
- Preto e branco;
- Pontilhado.

Faça um efeito por vez e teste.

## Passo 4.3 — Adicionar gravação (opcional avançado)

Use um canvas de gravação e `MediaRecorder`. Teste:

- iniciar gravação;
- parar;
- baixar arquivo;
- abrir arquivo gravado.

## Passo 4.4 — Criar PWA

Adicione:

- `manifest.webmanifest`
- `sw.js`
- ícones

No `index.html`:

```html
<link rel="manifest" href="./manifest.webmanifest">
```

No `app.js` (opcional):

```js
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('./sw.js');
}
```

**Importante:** mudou código? Atualize a versão do cache no `sw.js`.

## Passo 4.5 — Testar no VS Code

No terminal do VS Code (`Ctrl+'`):

```powershell
npm test
```

Se tiver scripts:

```powershell
node --check src/app.js
node --check src/audio-processor.js
node --check src/render/render.js
git diff --check
```

## Passo 4.6 — Checklist de desempenho mobile

Antes de dizer “terminado”, teste:

- [ ] roda no celular?
- [ ] câmera abre?
- [ ] blobs aparecem?
- [ ] som responde?
- [ ] não estala?
- [ ] não trava ao ligar efeitos?
- [ ] gravação salva (se tiver)?

## Passo 4.7 — Publicar

Opções simples:

- **Vercel** para web estática.
- **GitHub Pages** (se configurar direito).
- **APK Android WebView** para teste interno.

No VS Code, use o terminal para git:

```powershell
git add .
git commit -m "feat: minha versão do BlobTrack"
git push
```

## Passo 4.8 — Roteiro para gravar seu tutorial de YouTube

### Capítulo 1 no vídeo
“Hoje vamos criar o BlobTrack no VS Code. Primeiro, a base e a câmera.”

### Capítulo 2 no vídeo
“Agora o app vai enxergar movimento e criar blobs.”

### Capítulo 3 no vídeo
“Agora o movimento vira som. O app vira um instrumento.”

### Capítulo 4 no vídeo
“Vamos dar acabamento: efeitos, testes, PWA e publicação.”

**Dica:** grave a tela do VS Code + o navegador lado a lado. Mostre o código, salve, atualize o navegador e mostre o resultado.

---

## Apêndice — Checklist rápido no VS Code

- [ ] Abrir pasta no VS Code.
- [ ] Criar `index.html`, `src/app.js`, `src/app.css`.
- [ ] Rodar com Live Server ou Python.
- [ ] Câmera funcionando.
- [ ] Análise em resolução pequena.
- [ ] Máscara de movimento.
- [ ] Blobs detectados.
- [ ] Áudio iniciado por clique.
- [ ] Sinais de movimento chegando no AudioWorklet.
- [ ] Testes/checks rodando no terminal.
- [ ] Cache atualizado antes de publicar.

## Glossário simples

- **VS Code:** editor de código.
- **Terminal integrado:** lugar no VS Code para rodar comandos.
- **Live Server:** extensão que abre seu HTML como servidor local.
- **Blob:** mancha de movimento.
- **Máscara:** onde tem movimento (1) e onde não tem (0).
- **AudioWorklet:** processador de áudio em tempo real.
- **PWA:** app web instalável.
- **Cache:** arquivos guardados para abrir rápido/offline.