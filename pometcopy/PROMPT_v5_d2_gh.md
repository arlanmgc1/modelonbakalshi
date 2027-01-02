# Spec para o Lovable — v5 do painel PometCopy: frente D2 (Favoritos FM) e frentes G/H (faixas de odd), favoritos Pomet atualizados

Cole no **mesmo projeto** Lovable do PometCopy (o do PROMPT.md + v2 + v3 + v4). O painel continua lendo o mesmo
`dados.json` a cada 30 s, tema claro. **Não mexa em layout, cores ou seções existentes** — só o que está abaixo.
Campos novos podem faltar (`frentes.d2`, `frentes.g`, `frentes.h`, `favoritos_fm`, `gh_desde`, `faixa_odd_g`,
`faixa_odd_h`): se faltarem, esconda os botões e o painel continua como está.

## 1. Três frentes novas (o JSON agora tem 9: a, b, c, d, e, f, d2, g, h)

- **Frente D2 · Favoritos FM** (cor índigo `#4f46e5`, wash `rgba(79,70,229,.10)`): mesmos fills de A e B, restritos
  aos **7 traders do bot do FM** (lista `favoritos_fm`: `0x382202`, `HyugaPS`, `Kyn008`, `ax2026`, `Po1yamory`,
  `DolphinBaller`, `CyberScore.live`) — stake por confiança como a D; **tem histórico desde 01/01** (não começa em
  bake). A **Frente D · Favoritos Pomet** agora mostra a lista nova (`favoritos_pomet` tem 10 nomes: entraram
  DolphinBaller, CyberScore.live e 0x382202; saíram thirdt1me, dweebyhare3214, boobytracey). Na frente D (e só nela),
  os chips de favoritos vêm de `favoritos_pomet` (o mesmo componente da v3) — só re-renderiza a lista nova.
- **Frente G · Odd < 3,0** (verde-limão `#65a30d`, wash `rgba(101,163,10,.10)`): cobertura ampla (base = F), 1u
  fixa, **só alertas com odd < 3,00 no fill** (preço > 0,333). O resto fica `FILTRADO` com motivo começando por
  "odd … (longshot …)". Faixa em `faixa_odd_g` = `{odd_min: null, odd_max: 3.0}`.
- **Frente H · Odd 1,40–2,60** (ciano `#0891b2`, wash `rgba(8,145,178,.10)`): idem F, 1u fixa, **só odd entre 1,40 e
  2,60**; fora fica filtrado ("odd … (fora da faixa …)"). Faixa em `faixa_odd_h` = `{odd_min: 1.4, odd_max: 2.6}`.
- **G e H começam em `gh_desde`** (bake de 02/01/2027, ~17h50): resumo/curva só com dados a partir daí (estado
  vazio normal enquanto não há liquidação: "em simulação desde {gh_desde (HH:MM)}").
- `frentes.d`, `e`, `f` e as demais também vêm no JSON — nada mais muda nelas.

## 2. Seletor e comparativo

- **Seletor**: 9 botões (A, B, C, D, D2, E, F, G, H) — use flex-wrap em 2–3 linhas ≤900 px, sem scroll horizontal;
  rótulo curto: `A · Pré-jogo`, `B · Ao vivo`, `C · Tênis`, `D · Fav. Pomet`, `D2 · Fav. FM`, `E · Ao vivo 1u`,
  `F · Cobertura 1u`, `G · Odd < 3,0`, `H · Odd 1,40–2,60`. Cores: A `#d97706`, B `#2563eb`, C `#0d9488`,
  D `#7c3aed`, D2 `#4f46e5`, E `#ea580c`, F `#db2777`, G `#65a30d`, H `#0891b2`. O rótulo ativo ao lado mostra `rotulo`.
- **Comparativo**: 9 cards (mesmos campos; borda esquerda na cor da frente; D2/G/H clicáveis) e o **gráfico A…H**
  (uma linha por frente com `resumo.liquidados > 0`; G/H começam do zero em `gh_desde`). Cards zerados: "—".
- **Total do dia** continua **A+B universo único** (`hoje`); `dia_fechado.por_frente` agora pode ter d2 (histórico) e
  g/h (só dias a partir do bake).
- **Critérios de virada**: `criterios.por_frente` já traz d2, g e h — esconda o card de critérios das frentes com
  `n_liquidados < 20` (mostre "em simulação").

## 3. Hero de G/H

Subtítulo extra (12 px cinza), como na v4 para E/F: `experimento de 02/01/2027 · desde {gh_desde (HH:MM)} · stake
fixa 1u = US$ {stake_fixa_usd} · faixa de odd: {regra da faixa}` (ex.: `odd < 3,00` ou `odd 1,40–2,60`).

## Rodapé "Como ler" — acrescentar

"**Frente D2 · Favoritos FM (02/01/2027):** os mesmos fills das frentes A e B restritos aos 7 traders do bot do FM
(`favoritos_fm`), stake por confiança como a D. **Frentes G e H (02/01/2027):** cobertura ampla (base da F, 1u fixa)
com filtro de odd no fill — G só odd < 3,00; H só odd 1,40–2,60; as cópias fora da faixa ficam FILTRADO. Começam em
{gh_desde}. **Favoritos Pomet (D) atualizados em 02/01/2027:** {favoritos_pomet nomes}."

## Técnico

`frentes.d2/g/h` podem faltar → renderize os botões só se existirem. `favoritos_fm`, `gh_desde`, `faixa_odd_g/h`
podem faltar → esconda as linhas correspondentes. Sem mudanças fora destes itens.
