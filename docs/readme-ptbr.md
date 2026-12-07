[Read in English](../README.md)

# hermes-one-dark

Preset do tema Atom **One Dark Pro** para o **Hermes Desktop / Webapp** (`apps/desktop/`) — **camada exclusivamente visual**.

Este é um repositório independente e enxuto contendo apenas os arquivos do tema, patches Git para integração no Hermes Desktop, documentação de arquitetura (`.ai/`) e skills específicas do projeto (`.agents/skills/`).

**Escopo (ADR 0003):** o tema é exclusivamente camada de personalização visual — paleta, backgrounds, bordas, contraste, cores de texto/seleção, accent e estados visuais. Estrutura, layout, navegação, menus, comportamento do terminal e zoom pertencem ao upstream Hermes e estão FORA do escopo aqui. Correções funcionais (desescalamento de CSS `zoom`, ancoragem de saída do terminal, preservação de scrollback/boot-gap) estão intencionalmente **excluídas** e ficam para uma contribuição separada.

Integração upstream atual: [NousResearch/hermes-agent#160350](https://github.com/NousResearch/hermes-agent/pull/160350) (head `4eb7cf16b9`, branch `theme/one-dark-restore`). A branch contém a `main` upstream atual (`ada538d862`, verificado por ancestralidade após dois merges de sincronização), então a PR não lista conflitos; o maintainer validou visualmente e aprovou o resultado; a revisão upstream segue pendente, então o tema **não** está oficialmente incorporado ao Hermes Agent ainda.

## O que está incluído

- **Tema e Testes (`apps/desktop/src/themes/`):**
  - `one-dark.ts` — Política de tokens Atom One Dark Pro (proveniência em runtime `Symbol('one-dark-pro')`), superfícies escuras exatas (`#282c34` chrome/sidebar, `#21252b` editor/cards/popovers/terminal, `#1d1f23` inputs/composer, `#181a1f` bordas) e paletas xterm `terminal`/`darkTerminal` de alto contraste WCAG AA (`#d7dae0` com contraste **10.99:1** sobre `#21252b`; todas as cores ANSI legíveis >= **4.82:1**).
  - `one-dark.ts` também carrega `ONE_DARK_CSS` — o CSS exclusivo de renderização do tema, entregue como **`customCSS`** do tema (o padrão da própria skin Portal embarcada: o `themes/context` injeta e limpa um `<style>` por tema). Escopado em `:root[data-hermes-palette='one-dark']`: as superfícies One Dark Pro do redesign (janela/canvas `#21252b`, stage/páginas `#282c34`, cards/popovers/painéis, grounds de artwork, fill do composer `#1d1f23`), a borda de acento único do composer (sem o arco-íris), a escada neutra de linha selecionada, fio contínuo `#181a1f` na sidebar, inputs/popovers opacos, tipografia Markdown (`#e06c75` títulos, `#d19a66` negrito, `#61afef` links, `#abb2bf` marcadores de lista, `#c678dd` checkboxes), `::selection` (`rgba(97, 175, 239, 0.4)` / `#e6e6e6`), contraste dos botões de ferramenta do titlebar (`--dt-muted-foreground: #9da5b4`, ~4.5:1 blended) e onda "Thinking" (`od-sun` com fallback para `prefers-reduced-motion`). Nenhum arquivo de folha de estilos é embarcado — o guard de tokens do desktop upstream (`scripts/check_desktop_design_tokens.py`) reporta **0 findings** com baseline vazio.
  - `one-dark.test.ts` e `one-dark-input.test.tsx` — Testes unitários e de regressão CSSOM.
  - **Sistema de estados da área Chats** (também dentro do `ONE_DARK_CSS`): os cards de agente
    leem por um **slot de 2px na base**, nunca por fill — fundo transparente (o anel interno,
    a textura CRT e o fill do card upstream saem sob o marcador de paleta exata), slot
    transparente no repouso, `--portal-stroke-strong` no hover e `--pane-tab-active-accent`
    (salmão `#e06c75`) no agente selecionado — o mesmo padrão bottom-only que as abas de
    conversa já usam; o retângulo SVG WAAPI upstream (`.portal-agent-outline`) é desligado
    (o raio rx=9 dele destoava do shell); presença fica nos dots (verde online, neutro
    offline); os orbes mantêm a identidade por agente remapeada à paleta One Dark; foco por
    teclado intocado; zero deslocamento de layout entre estados.
- **Patches de Integração no Hermes (`patches/`):**
  - `0012-one-dark-pr-160350-head-4eb7cf16b9.patch` — **a integração atual, somente tema**
    (o diff completo, aprovado pelo maintainer, da
    [#160350](https://github.com/NousResearch/hermes-agent/pull/160350), head `4eb7cf16b9`,
    contra a `main` upstream `ada538d862`; verificado aplicando limpa num checkout `ada538d862`
    intocado — suítes de tema e tokens verdes lá, 20 arquivos / 198 testes, guard de tokens
    com 0 findings). Conecta o preset em
    `context.tsx`, `skin.ts`, `retint.ts`, `persist-accent.ts`, `user-themes.ts`, `styles.css`,
    `pane-tab.tsx`, `search-field.tsx`, sidebar, `message-parts.tsx`, `appearance-settings.tsx`,
    os tokens/CSS do redesign e a store de accents do "Make it yours"
    (`portal-accent.ts`, Atom incluído).
  - `0001`–`0008` — **série histórica** da contribuição pré-divisão (era #159253). Mantida como
    registro: `0002`–`0004` são correções *funcionais* do terminal e `0007`–`0008` são de CSS
    `zoom` — todas fora do escopo visual do tema (ADR 0003), fora da #160350 e desnecessárias
    para aplicar o tema. Não aplique junto com a `0012`.
  - `0009` / `0010` / `0011` — patches de sync superados, mantidos como registro (`0012` absorve todos).
- **Documentação e Skills:**
  - [`.ai/adr/`](../.ai/adr/) — Architecture Decision Records (`0001-one-dark-pro-theme.md`,
    `0002-terminal-css-zoom.md`, `0003-visual-only-boundary.md`).
  - [`.ai/pitfalls.md`](../.ai/pitfalls.md) — Armadilhas reais e comportamentos conhecidos (incluindo CSS `zoom`, espaço residual em `125%` e seleção de mouse upstream do xterm).
  - [`.ai/regras.md`](../.ai/regras.md) e [`.ai/teto.md`](../.ai/teto.md) — Regras técnicas e limites de escopo.
  - [`.agents/skills/README.md`](../.agents/skills/README.md) — 7 skills adaptadas ao Hermes nas frentes de Código/Infra, Design e Segurança/Performance.

## Como Aplicar no Hermes Agent

A partir do seu checkout local do `hermes-agent` (em uma branch dedicada, nunca na `main`):

```bash
# 1. Copie os arquivos standalone do tema One Dark Pro e seus testes
cp -a /caminho/para/hermes-one-dark/apps/desktop/src/themes/one-dark* apps/desktop/src/themes/

# 2. Valide e aplique o patch final de integração (somente tema)
git apply --check /caminho/para/hermes-one-dark/patches/0012-one-dark-pr-160350-head-4eb7cf16b9.patch
git apply /caminho/para/hermes-one-dark/patches/0012-one-dark-pr-160350-head-4eb7cf16b9.patch
```

A série histórica `0001`–`0008` é apenas de referência (veja a nota de escopo acima).

## Capturas de tela

Card de agente selecionado na sidebar Chats (One Dark Pro, cards por estados — sem fill, slot de 2px salmão apenas na base):

![Estados da sidebar Chats](screenshots/one-dark-chats-states.png)
![Zoom do card selecionado](screenshots/one-dark-selected-card-zoom.png)

## Como Buildar e Testar (Dentro do `hermes-agent`)

Use o runtime Node/pnpm compatível com `pm/lock.json` (`--no-install` reutiliza `.build/webapp-workspace`):

```bash
export PATH="$HOME/.hermes/tools/pnpm-12.15.0-linux-x64:$HOME/.hermes/tools/node-26.12.1-linux-x64/bin:$PATH"

# Build de produção do webapp (sem instalar dependências)
node apps/desktop/scripts/build-webapp.mjs --no-install

# Suítes Vitest do tema (suítes de terminal são código upstream no escopo visual-only)
cd .build/webapp-workspace/apps/desktop
./node_modules/.bin/vitest run src/themes
```
