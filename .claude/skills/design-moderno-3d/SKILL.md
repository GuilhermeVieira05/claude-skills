---
name: design-moderno-3d
description: >-
  Use ao criar sites, portfólios e landing pages modernos em tema escuro com objetos 3D (Three.js),
  vidro e gradientes. Cobre direção visual, renders 3D com sentido, herói ao vivo em WebGL e
  publicação em artifact Design (.dc.html).
---

# Design moderno com 3D

Objetivo: página limpa, moderna e que chama atenção, sem cara de template nem de "indie". O 3D é o protagonista e precisa significar algo.

## Antes de desenhar
1. Abra 4 a 6 referências reais (screenshot, não só texto) e anote onde ficam os CTAs, a promessa do topo e a prova social. Se o usuário reagir mal ao primeiro resultado, peça 2 ou 3 sites de que ele gosta.
2. Não publique sem olhar renderizado (1440 e 390 no mínimo). Diga o que foi e o que não foi conferido.

## Direção visual (o que funcionou)
- Fundo quase preto e texto quase branco, os dois com leve viés do matiz do acento (nunca `#000` nem `#FFF` puros). Texto de apoio um degrau abaixo do principal. Brilhos desfocados nas cores do acento atrás do herói.
- **A paleta não é fixa.** Escolha o acento a partir do assunto e da marca do projeto (logo, produto, referências do usuário). Sem nada disso, proponha 2 ou 3 opções e deixe o usuário escolher antes de construir. Um acento só, em gradiente suave entre dois tons vizinhos da mesma família, e uma cor de apoio usada apenas em detalhes dos objetos 3D.
- Defina a paleta como tokens (`--bg`, `--text`, `--text-muted`, `--accent`, `--accent-2`, `--glass-rgb`, este último um tom um pouco mais claro que o fundo, escrito como `R, G, B`) e use só eles no CSS e na cena 3D, para trocar tudo num lugar. Confira o contraste com o acento escolhido: 4,5:1 no texto, 3:1 em componentes.
- Fonte única geométrica (Manrope) por Google Fonts. Título `clamp(40px,5.6vw,80px)`, letter-spacing -.045em, parte do título em gradiente.
- Vidro: `background:rgba(var(--glass-rgb),.62); backdrop-filter:blur(16px); border:1px solid rgba(255,255,255,.12); border-radius:20px`.
- Navegação flutuante em pílula de vidro. Botão principal em gradiente com brilho; secundário em vidro.
- Menos é mais: sem bordas grossas, sem blocos de estatística decorativos, uma seção = uma ideia, no máximo 6 seções na home.
- CTA repetido: menu, herói, cada serviço, bloco final e barra fixa de WhatsApp no celular.
- Cartões de projeto: janela do produto inclinada em perspectiva (`rotateX(14deg) rotateY(-12deg)`) que se alinha no hover.
- `prefers-reduced-motion` desliga flutuação e rotação. Foco visível em tudo.

## 3D que faz sentido
Cada imagem 3D representa o conteúdo ao lado. Exemplos: janela de navegador para site, sacola para loja, engrenagens para sistema sob medida, nós ligados por tubos para automação, cabeça de robô para agente de IA, pilha de documentos com lupa para RAG, balão de chat para contato. Formas abstratas (nó, anéis) só quando não há tema. Nunca repita o mesmo objeto genérico em seções diferentes. O herói pode juntar vários desses objetos numa cena equilibrada.

## Pipeline de render
1. `npm i three` numa pasta de trabalho; servir com `python3 -m http.server`.
2. Página com importmap para `three` e `three/addons/`. `WebGLRenderer({alpha:true,preserveDrawingBuffer:true})`, `RoomEnvironment` como `scene.environment`, duas PointLights (cor do acento e cor de apoio, lidas dos tokens), `MeshPhysicalMaterial` com `clearcoat:1`, `roughness:.1`, `iridescence`. Formas: `RoundedBoxGeometry`, `TorusKnotGeometry`, `ExtrudeGeometry` (engrenagem, sacola trapezoidal), `TubeGeometry`/`CylinderGeometry` (conexões).
3. Playwright Python com `executable_path='/usr/bin/google-chrome'` e args `--no-sandbox --use-gl=angle --use-angle=swiftshader --enable-unsafe-swiftshader --ignore-gpu-blocklist`; `screenshot(omit_background=True)` em 1400x1400; esperar `window.__done`.
4. Pillow: cortar no `getbbox()` e reduzir para até 640 a 900px. Confira numa folha de contato antes de usar (uma "sacola" que parece cadeado acontece).
5. Herói ao vivo: `esbuild --bundle --minify --format=iife` com Three.js e uma cena que gira seguindo o ponteiro, desenhando num `<canvas id="hero3d">`. Mantenha a imagem renderizada como reserva (escondida quando o canvas liga). Carregue com `<script src="assets/hero3d.js" defer>` no helmet. Use o mesmo módulo de cena para o render estático e para o ao vivo.

## Armadilhas no artifact Design (.dc.html)
- `publish_files` exige `as` começando com `project/` (ex.: `project/assets/knot.png`).
- `src="{{var}}"` dinâmico em `<img>` não carregou; use `<img src="assets/x.png">` estático (repita o bloco em vez de `sc-for`).
- `sc-for` envolve cada item num elemento; não estilize `.pai span` genérico, senão os itens ficam com pílula dentro de pílula. Use classe própria no item.
- Reset de margem com `.site :where(p,h1,h2,h3,ul,ol){margin:0}` e botões com `.site .btn` para ganhar de `button{color:inherit}`.
- Para ver o celular, faça um board 390x844 do mesmo componente; no play em tela cheia a largura é a da janela.

## Conteúdo
Nada de logos, depoimentos ou números inventados. Prazos e preços só os que o dono confirmou. Placeholders (foto, PDF do currículo, prints) devem estar marcados e listados no resumo final.
