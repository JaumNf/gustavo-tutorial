# DESIGN.md — eleva (área de estudo)

Desde 7 dez 2026 o site usa a identidade da eleva: o símbolo da marca, a fonte Sora nos títulos, o fundo #0A0A0A e o verde-limão #C8FF3D (os mesmos do site da eleva, em C:\PROJETOS\eleva). A estrutura é a do redesenho de setembro de 2026. As referências foram motion.dev e
gsap.com: tipografia grande fazendo o papel da imagem, uma cor só, grades de fio fino e movimento que
explica em vez de enfeitar. Tudo mora em `estilo.css`; os valores abaixo são os tokens de lá.

## Princípios

1. **O título é o desenho.** Página de área e hub não têm ilustração, glifo nem rótulo acima do
   título: o `<h1>` grande, em Sora 800, é a peça visual.
2. **Um acento só.** O verde-limão da eleva (`--accent`) é a única cor de destaque do site inteiro, galeria de Modelos
   inclusive (`--m-destaque`). A área (Estudar/Trabalhar) aparece só na pílula ativa do topo.
   As cores de linguagem (`--html`, `--css`, `--js`) existem apenas para marcar código.
3. **Fio, não caixa.** Listas de itens são grades de fio de 1px (motion.dev), sem sombra, sem cartão
   flutuante, sem faixa colorida na lateral.
4. **Mono é dado.** JetBrains Mono só para código, números de percurso, contagens e metadados.
5. **Movimento com motivo.** Entrada ao rolar, varredura no botão, seta que anda — nada em loop.

## Cor

| Token           | Claro     | Escuro    | Uso                                   |
|-----------------|-----------|-----------|---------------------------------------|
| `--ground`      | `#F5F5F0` | `#0A0A0A` | fundo da página                       |
| `--surface`     | `#FFFFFF` | `#141414` | campos, painéis                       |
| `--ink`         | `#0A0A0A` | `#FFFFFF` | texto e títulos                       |
| `--ink-soft`    | `#3A3A36` | `#CFCFCF` | texto corrido secundário              |
| `--muted`       | `#5E5E5A` | `#999999` | metadados, números                    |
| `--line`        | `#DCDCD5` | `#262626` | fios das grades                       |
| `--line-soft`   | `#EBEBE5` | `#1A1A1A` | divisórias leves                      |
| `--accent`      | `#4F7D00` | `#C8FF3D` | a cor de destaque, links, foco        |
| `--on-accent`   | `#FFFFFF` | `#0A0A0A` | texto sobre fundo de acento (limão pede tinta escura) |
| `--accent-soft` | `#EEF4DC` | `#1B2208` | fundo de realce                       |
| `--code-bg`     | `#141414` | `#0F0F0F` | blocos de código e palcos de vitrine  |

O **hub** é um palco escuro nos dois temas: `--hub-fundo #0A0A0A`, `--hub-tinta #FFFFFF`,
`--hub-fraco #999999`, `--hub-teal #C8FF3D` (o nome ficou, a cor é o limão), fio `rgb(255 255 255 / .14)`. A `theme-color` segue:
`#0A0A0A` no hub, `#F5F5F0` no resto (gerada pelo `navmenu.mjs`).

O tema escuro vem de `prefers-color-scheme` e do `data-theme` no `<html>`, que o botão de tema grava.

## Tipografia

| Papel        | Família               | Onde                                             |
|--------------|-----------------------|--------------------------------------------------|
| Display      | Sora                  | títulos, nomes de trilha, botões, menu           |
| Leitura      | Source Serif 4        | corpo, leads (`.area__lead`, `.hub__lead`)        |
| Dado/código  | JetBrains Mono        | código, `.percurso__num`, `.area__meta`, contagens |

Escala dos títulos grandes, sempre `font-weight: 800`, `letter-spacing: -.04em` (o piso — nunca mais
fechado que isso):

- `.hub__titulo` — `clamp(60px, 12.4vw, 188px)`, `line-height: .88`, `max-width: 11ch`
- `.area__titulo` — `clamp(58px, 9.6vw, 124px)`, `line-height: .9`
- `.parte` h2 nas trilhas — `clamp(42px, 7vw, 76px)`
- `.percurso__nome` — 21px, 700, `-.02em`

## Forma

- `--radius: 3px` para campos e blocos de código. Botões (`.cta`) são retos.
- Fios de 1px em `--line`. Grade de fio se faz com borda, não com `gap` sobre fundo: `border-top`
  e `border-left` na lista, `border-right` e `border-bottom` em cada item — assim linha incompleta
  não vira bloco cinza.

## Componentes

- **`.cta`** — Bricolage 700 16px, reto, com a cor em `--cta-cor`. O fundo é um `::before` que varre
  com `scaleX`; `.cta--cheio` começa cheio e esvazia no hover. A seta (`.cta__seta`, SVG) anda.
- **`.area`** — topo das páginas de área: `h1.area__titulo`, `p.area__lead` (serif),
  `p.area__meta` (mono, "14 trilhas · 106 partes · 510 tópicos"), `.area__acoes` com um `.cta` e um
  `.area__link`.
- **`.percurso`** — grupos (`.percurso__grupo`, cabeça à esquerda) e `ol.percurso__lista` em grade de
  fio `auto-fill, minmax(250px, 1fr)`. Cada `.percurso__item`: número mono, nome, descrição, meta;
  o `app.js` acrescenta `.percurso__progresso` com `--feito` (0–1).
- **`.fase-grupo` / `.ferr-card`** — o mesmo desenho do percurso para as ferramentas, por fase.
- **Hub** — `.hub__topo` (marca, `.hub__nav`, tema), `.hub__palco` (título e lead) e `.hub__base`
  (busca como barra principal + as duas `.hub__porta`).
- **Topo** — 48px, vidro (`backdrop-filter`), some ao descer. Painel do menu fixo, centralizado com
  `margin-inline: auto` e `width: fit-content`, em três colunas.
- **Sumário no celular** (≤900px) — barra fixa que diz "Parte N" e tem `.sumario__lido`, uma linha
  que enche com `scaleX` conforme a rolagem.
- **Ícones** — SVG em linha, traço `currentColor`, classe `.ico`. Nunca caractere Unicode no lugar de
  ícone.
- **Rodapé** — `.rodape__marca` e `.rodape__nav` (Estudar, Trabalhar, Modelos, Patch notes, Colofão),
  gerado em toda página.

## Movimento

- Curvas: `cubic-bezier(.23, 1, .32, 1)` para resposta a interação e `cubic-bezier(.22, 1, .36, 1)`
  para aparecer. Hover de cor em `.15s ease`.
- Só `transform`/`translate`/`opacity`. A entrada ao rolar (`main[data-revelar]`) usa `translate` e
  `opacity`, nunca `transform`, para não brigar com hover; o título entra palavra por palavra em
  `.rv-mascara`.
- Tudo desliga com `prefers-reduced-motion`: a classe `js-revela` só entra sem ela.

## O que não fazer

- Rótulo/"olho" acima do título, linha de números em destaque no hero.
- Segunda cor de destaque, ou pintar o cabeçalho pela área.
- Borda lateral colorida com mais de 1px como enfeite.
- Mono em texto corrido.
- `transition: width` ou `height` em coisa nova — use `scaleX`/`scaleY`.
