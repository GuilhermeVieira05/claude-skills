---
name: design-produto-frontend
description: Use ao criar landing pages, sites de produto e protótipos de SaaS ou B2B (dashboards, login, fluxos). Define o processo (referências, direção, construção, verificação visual) e a receita de uma página de produto com painel em 3D, seção que troca de tela ao rolar e mini-interfaces. Para portfólios e sites editoriais, veja a seção "Quando usar o modo editorial".
---

# Design de produto para frontend

O erro mais comum de uma página gerada é parecer uma documentação: título enorme, parágrafos, caixas iguais e nenhum produto à vista. Esta skill existe para evitar isso. A página precisa mostrar o produto funcionando, e quem lê precisa entender o que ele faz em cinco segundos, sem ler um parágrafo.

## 1. Antes de desenhar

1. **Entenda o produto pelo uso, não só pelo texto.** Se houver site de referência ou concorrente, abra-o de verdade (screenshot, não só texto extraído) e anote: quais telas aparecem, que dados mostram, que sinais de confiança usam.
2. **Pergunte só o que muda o resultado.** No máximo quatro perguntas, de uma vez: perfis de usuário, diferencial a defender, preferência visual, ritmo de entrega (por etapas ou tudo). Se o usuário já deu direção, comece.
3. **Peça referências visuais** (2 ou 3 sites de que ele gosta) quando a reação ao primeiro resultado for negativa. Não adivinhe o gosto pela segunda vez.
4. **Escolha o tipo de página.** Produto/SaaS usa esta skill inteira. Portfólio, marca autoral e editorial usam o modo editorial (fim do arquivo).

## 2. Regras de conteúdo

- **Mostre, não descreva.** Cada seção precisa de um visual ou de uma interação. Seção só com título e parágrafos está errada.
- **Dados reais e específicos.** Nomes brasileiros, valores em R$, datas, CNPJs formatados, termos do ofício (DAS, CNAE, NFS-e, remessa). Nunca lorem ipsum, nunca logos de clientes inventados, nunca métricas de impacto inventadas.
- **Texto curto.** Título de seção com no máximo 6 palavras, uma frase de apoio de até 20 palavras, e só. Parágrafos longos viram uma mini-interface.
- **Título principal diz o que é.** Duas linhas no máximo em qualquer largura, tamanho moderado (veja tipografia).
- **Escreva em voz ativa e pelo lado do usuário.** O botão diz o que acontece ("Gerar remessa"). Erro diz o que houve e como corrigir. Sem aposto entre travessões, sem "não é X, é Y".
- **Protótipo é protótipo.** Marque nome, preços e textos provisórios na página. Não afirme prazos, integrações ou validade jurídica que o produto ainda não tem. Prefira "a ideia é" e "a meta é".

## 3. Estrutura de uma página de produto

Ordem recomendada, adaptando ao produto:

1. **Hero:** título curto à esquerda (duas linhas), uma frase, botão principal, até três fatos em lista curta. À direita, o **painel do produto em 3D** (receita abaixo) com 2 ou 3 cartões flutuando à frente.
2. **Seção fixa que troca de tela ao rolar** (sticky story): o fluxo principal do produto em 3 ou 4 passos. A tela do painel muda a cada passo.
3. **Grade de mini-interfaces** (bento): 4 a 6 recursos, cada um com uma miniatura real do produto, não um ícone. Pelo menos uma é interativa.
4. **Demonstração interativa:** o gesto principal do produto, que o visitante executa (aprovar, arrastar, calcular). Em faixa de cor de destaque.
5. **Preço:** calculadora ou tabela simples. Deixe claro que é ilustrativo se ainda não está definido.
6. **Perguntas frequentes:** 5 itens, resposta curta.
7. **Fecho e rodapé:** convite final, links, aviso de protótipo.

Cada seção tem composição diferente da vizinha. Títulos de seção ficam em linha própria, de ponta a ponta, nunca espremidos numa coluna estreita (por isso quebram em três linhas).

## 4. Tipografia

- **Uma família só.** Sans-serif legível e comum (Manrope, Inter, Plus Jakarta Sans, Hanken Grotesk). Evite faces de display "estranhas" em produto B2B: elas passam a sensação de brinquedo.
- **Escala curta:** título principal `clamp(34px, 4.6vw, 66px)`, título de seção `clamp(28px, 3.5vw, 50px)`, texto 17 a 19px, detalhe 14 a 15px. Texto dentro de mockups pode ser 10 a 12px porque faz parte da imagem.
- Título com `letter-spacing` entre -0.03em e -0.04em e `line-height` perto de 1.05, `text-wrap: balance`.
- Números em colunas: `font-variant-numeric: tabular-nums`.
- Corpo nunca abaixo de 16px fora de mockups. Medida do texto corrido: até 65 caracteres.
- Carregue a fonte pelo Google Fonts (único host de fonte permitido em artifacts) e declare uma pilha de fallback.

## 5. Cor

- **Um fundo, uma tinta, um acento**, mais as cores semânticas (verde, âmbar, vermelho) só para estado. Neutros com leve viés de matiz do acento, nunca cinza puro.
- **Decida o tema.** Ou a página é só clara (declare `color-scheme: light` e não inclua blocos escuros), ou projeta os dois temas com tokens completos. Nunca deixe o modo escuro do sistema virar um preto genérico por acidente.
- Use cor escura cheia (azul-marinho, não preto) em no máximo duas faixas, para ritmo.
- A janela do produto no mockup tem paleta própria e fixa (como uma captura de tela), independente do tema da página.
- Contraste mínimo 4,5:1 para texto, 3:1 para componentes. Confira o texto branco sobre o acento.
- Evite os clichês: creme com terracota, preto com verde-ácido, gradiente roxo no hero, tudo centralizado.

## 6. Receita do painel em 3D

O painel é HTML real (não imagem), desenhado numa janela de **720 x 450 px** e escalado para caber.

```
.stage3d  { position: relative; aspect-ratio: 720/450; perspective: 2000px; }
.scaler   { position: absolute; left: 0; top: 0; width: 720px; height: 450px;
            transform-origin: 0 0; transform-style: preserve-3d;
            transform: scale3d(var(--s), var(--s), var(--s)); }
.device   { position: absolute; inset: 0; transform-style: preserve-3d; will-change: transform;
            transform: translate3d(0, var(--ty), 0) rotateX(var(--rx)) rotateY(var(--ry)); }
.win      { position: absolute; inset: 0; /* janela com sidebar, KPIs, tabela, gráfico */ }
.fl       { position: absolute; transform: translateZ(var(--z)); /* cartão flutuante */ }
```

- `--s` = largura do `.stage3d` dividida por 720, atualizada por `ResizeObserver`.
- `--rx`, `--ry`, `--ty` seguem o mouse e a rolagem com interpolação (lerp ~0,12) num `requestAnimationFrame` que para quando converge. Valores de partida: `rotateX(6deg) rotateY(-14deg)`.
- Cartões flutuantes em `translateZ` de 90 a 170px, com animação lenta de flutuar (5s, `translateY` de -9px). Em telas estreitas, reduza largura e mantenha dentro da área para não gerar rolagem lateral (`overflow-x: clip` no hero).
- A janela mostra **dados plausíveis**: sidebar com seções reais do produto, 4 KPIs, tabela de 5 linhas com chips de status, gráfico de barras com valores rotulados. Nada de barras cinza sem significado.
- O HTML do painel pode ser gerado por funções JS (uma função por tela) para reutilizar no hero, na seção fixa e no login.
- `prefers-reduced-motion`: sem interpolação, sem flutuar, sem scan.

## 7. Seção fixa que troca de tela

```
.story    { height: 440vh; }                       /* ~110vh por passo */
.story-in { position: sticky; top: calc(var(--hh) + env(safe-area-inset-top, 0px));
            height: calc(100svh - var(--hh) - env(safe-area-inset-top, 0px));
            display: grid; grid-template-columns: 5fr 7fr; align-items: center; }
```

- Progresso `p = clamp(-rect.top / (altura - viewport), 0, 1)`. Passo ativo = `floor(p * n)`.
- A cada passo: troca a `.screen` visível (opacidade + 12px de `translateY`), destaca o item da sidebar, mostra o cartão flutuante do passo e gira o dispositivo (`rotateY` de -18° a +8°).
- Lista de passos à esquerda, **botões** (acessíveis por teclado). O passo ativo mostra a descrição; clicar rola até o ponto correspondente.
- Em celular, o grid vira uma coluna e o dispositivo fica abaixo do texto, centralizado na altura.
- Se houver cabeçalho fixo, desconte a altura dele no `top` e na `height` do sticky.

## 8. Animação de entrada ao rolar

Use CSS puro, sem observer:

```
@supports (animation-timeline: view()) {
  .rise { animation: rise linear both; animation-timeline: view(); animation-range: entry 0% cover 26%; }
  @keyframes rise { from { opacity: .3; transform: translateY(56px) scale(.97); } to { opacity: 1; transform: none; } }
}
```

Sem suporte, tudo fica visível. Nunca deixe conteúdo em `opacity: 0` esperando JavaScript. Use `transform` e `opacity` em animações. Nunca `transition: all`.

## 9. Mini-interfaces e interações

- **Leitura por IA:** documento com campos destacados e uma faixa de varredura animada.
- **Medidor/risco:** checkboxes que movem uma barra (`transform: scaleX`) e trocam título e orientação.
- **App móvel:** celular inclinado em 3D que endireita ao passar o mouse.
- **Gráfico:** barras com valor e rótulo em cada uma, desenhadas na mesma escala.
- **Demonstração principal:** itens clicáveis (`aria-pressed`) que alimentam um resultado ao lado, com mensagem em `role="status"`.
- **Calculadora:** `input type=range`, formatação com `Intl.NumberFormat('pt-BR')`, regra de mínimo explicada.
- Interações devolvem o foco ao elemento certo depois de re-renderizar.

## 10. Protótipo com várias telas

- Roteamento por hash simples (`#entrar`, `#demonstracao`, `#inicio`); âncoras de seção usam tokens simples (`#precos`). Em artifacts, só `#token` com letras e números chega ao `location.hash`.
- Cabeçalho fixo e simples, com marca, 3 a 5 links, "Entrar" e botão de ação. Em celular, esconda os links de seção mas **mantenha "Entrar"** e o botão (`white-space: nowrap`).
- Formulários: rótulo em todo campo, `autocomplete` e `inputmode` corretos, validação inline com mensagem que diz como corrigir, foco no primeiro erro, estado de envio com reticências ("Entrando…"), sem bloquear colar. Marque claramente "protótipo: nada é enviado".
- Se o produto tem perfis (empresa e prestador, comprador e vendedor), o login alterna o contexto e o texto de ajuda.

## 11. Verificação obrigatória (antes de mostrar)

Não entregue sem olhar a página renderizada. Com Playwright disponível:

1. Gere screenshots em **1440, 820 e 390 px**, claro e escuro quando houver os dois temas.
2. Meça: `scrollWidth === innerWidth` (sem rolagem lateral) e o número de linhas de cada título (máx. 2).
3. Role a seção fixa em 4 pontos de progresso e tire screenshot de pelo menos dois.
4. Role a página inteira em passos de ~500px antes do screenshot de página completa, para as animações de entrada terminarem.
5. Leia as imagens e corrija: textos cortados ou sobrepostos, vazios maiores que meia tela, botões quebrando em duas linhas, cartões flutuantes fora da tela, contraste.
6. Rode a revisão do guidelines de interface (foco visível, rótulos, `touch-action`, movimento reduzido, `color-scheme`, sem `transition: all`, imagens com dimensões) e liste o que faltou.

Observação: em ambientes sem internet, a fonte do Google Fonts falha ao carregar nos screenshots e o erro `ERR_TUNNEL_CONNECTION_FAILED` é esperado. Os títulos podem quebrar diferente com a fonte real; deixe folga.

Diga ao usuário, no resumo, **o que foi e o que não foi conferido** (por exemplo, "não revisei o tablet").

## 12. Erros que esta skill existe para evitar

- Página que parece documento: parágrafos sem visual, caixas idênticas empilhadas, FAQ como lista de cards iguais sem hierarquia.
- Título gigante (acima de ~66px) ou fonte de display excêntrica em produto sério.
- Metade da tela vazia ao lado de um bloco pequeno; blocos pequenos num fundo enorme.
- Título de seção numa coluna estreita (três linhas) em vez de em linha própria.
- Tema escuro acidental, preto puro, gradiente roxo, creme com terracota.
- Logos, depoimentos e números inventados apresentados como reais.
- Ícone em cima de cada cartão como substituto de conteúdo.
- Animar tudo: uma ou duas coreografias fortes (3D do hero e a seção fixa) valem mais que dez efeitos pequenos.
- Entregar sem olhar o resultado.

## Quando usar o modo editorial

Para portfólio, marca autoral, página de evento ou conteúdo que se lê, vale a linha minimalista: sem sombras, sem cartões, tipografia grande como protagonista, um acento só, composições assimétricas, uma ideia visual tirada do assunto. Nesse caso o título pode ser grande e o painel de produto não se aplica. Mesmo assim valem as seções 2 (conteúdo real), 5 (decida o tema), 8 (nada escondido) e 11 (verificação).

## Checklist final

- [ ] Tipo de página decidido e referências olhadas
- [ ] Hero com título de até 2 linhas e produto à vista (3D)
- [ ] Toda seção tem visual ou interação; nenhuma é só texto
- [ ] Títulos de seção em linha própria, até 2 linhas nas 3 larguras
- [ ] Uma família de fonte, escala curta, texto de corpo 16px ou mais
- [ ] Tema decidido (claro fixo ou dois temas completos)
- [ ] Sem rolagem lateral; cartões flutuantes dentro da tela
- [ ] Animações respeitam `prefers-reduced-motion`; nada fica invisível sem JS
- [ ] Formulários com rótulo, validação e foco corretos
- [ ] Screenshots em 3 larguras revisados; seção fixa testada em 4 pontos
- [ ] Resumo diz o que foi e o que não foi conferido
