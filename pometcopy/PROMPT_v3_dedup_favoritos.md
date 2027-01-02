# Spec para o Lovable — v3 do painel PometCopy: frente D (Favoritos Pomet), 1 posição por token e último dia fechado

Cole este texto no chat do **mesmo projeto** Lovable do PometCopy (o do `PROMPT.md` + `PROMPT_v2_stake.md`). O painel
continua lendo `https://raw.githubusercontent.com/arlanmgc1/modelonbakalshi/main/pometcopy/dados.json?t=` a cada 30 s
e com o tema claro. **Não mexa em layout, cores ou seções existentes** — só o que está descrito abaixo. Os campos
novos podem faltar (`frentes.d`, `dia_fechado`, `regra_efetiva`, `favoritos_pomet`, `resumo.repetidas`): se faltarem,
o painel tem que continuar funcionando como está hoje.

## 1. Frente D · Favoritos Pomet (novo bloco `frentes.d`)

O JSON ganhou a chave **`d`** em `frentes` (mesmo schema de `a`, `b`, `c`: `nome`, `rotulo`, `regra`, `resumo`, `hoje`,
`por_dia`, `curva`, `abertas`, `alertas`, `por_trader`, `funil`, `drift_hist`, `latencia_hist`, `baldes`).
Ela usa **os mesmos fills das frentes A e B, mas só dos 10 traders favoritados no Pomet** (o Pomet só deixa 10
favoritos) — mesmo simulador, mesma stake por confiança, mesma regra de 1 posição por token.

- **Seletor de frente**: acrescentar o 4º botão `● Frente D · Favoritos Pomet` (cor roxa `#7c3aed`, wash
  `rgba(124,58,237,.10)`), ao lado de A (âmbar), B (azul) e C (verde-água). Trocar para D troca tudo abaixo do
  seletor usando `frentes.d`, exatamente como nas outras frentes (hero, KPIs, critérios, posições abertas, alertas,
  funil, histogramas, calendário, curva, por trader). Sem sub-seletor de balde (o da C continua só na C).
- **`favoritos_pomet`**: lista `[{nome, carteira}]` com os 10 favoritos. Na frente D (só nela), logo abaixo da barra
  de contexto da regra de stake, mostrar em 12px cinza os nomes como chips discretos (ex.
  `Favoritos: Machiavelli- · thirdt1me · jup11 · Po1yamory · dweebyhare3214 · Parkan312 · boobytracey · 0x1bdd0465… · pluckybobcat7488 · ax2026`).
- **Comparativo das frentes**: passar de 3 para **4 cards** lado a lado (D com borda esquerda `#7c3aed`, mesmos
  campos) e o gráfico para **A vs B vs C vs D** (linha D `#7c3aed`). Os cards continuam clicáveis (trocam a frente).
- **Critérios de virada**: `criterios.por_frente.d` já vem no JSON — mostrar o bloco normalmente quando a frente D
  estiver ativa.

## 2. 1 posição por token (regra de 02/01/2027) — o que mudou nos dados

Desde 02/01/2027 o simulador abre **no máximo 1 posição por token em cada frente** (C e D também: o 1º fill do token
vale para o livro inteiro daquela frente). Alertas repetidos do mesmo token — a mesma baleia recomprando, várias
baleias no mesmo lado, o mesmo trade chegando pelo bot do Pomet e pelo vigia — **não viram posição**: entram como
`acao: "filtrado"` com `motivo` começando por `"1 posição por token"` (ex. `"1 posição por token (já copiado 1×; cópia repetida)"`).
O histórico anterior a 02/01/2027 também foi reprocessado com a regra.

- Novo campo **`resumo.repetidas`** (e `hoje.repetidas`): quantos alertas foram filtrados por essa regra.
- **Fill** (mudou a fórmula): `fill_pct` agora é **copiados ÷ `candidatos`**, onde `candidatos` = alertas − cópias
  repetidas (novo campo `resumo.candidatos`, `hoje.candidatos`). Antes era copiados ÷ alertas; com a regra de 1 posição
  por token isso cairia para ~20% artificialmente (a cópia repetida nem chega a ser candidata). O KPI **Fill** deve
  mostrar: valor `{fill_pct}%`, subtexto `N copiados de {candidatos} alertas · {repetidas} cópias repetidas fora`.
  O hero (`{copiados} fills hoje de {alertas} alertas`) passa a usar `{candidatos}` no lugar de `alertas` e acrescentar
  `· {repetidas} repetidas` no fim.
- **Funil de filtros**: sob "Passou filtros"/"Copiados", mostrar a linha discreta
  `cópias repetidas (1 posição por token): {resumo.repetidas} alertas` quando `repetidas > 0`.
- **Alertas**: as linhas filtradas por essa regra já aparecem com pill `FILTRADO` + `motivo` — nada a mudar.

## 3. P/L líquido sem taxa dupla

O `pnl_liquido_usd` foi corrigido: no red o P/L líquido agora é **−stake** (a taxa de entrada já está dentro do stake;
antes a taxa era descontada duas vezes). No green continua `(cotas − custo) − taxa`. Nada muda no formato.

## 4. Último dia fechado (novo bloco `dia_fechado`)

`dia_fechado`: `{date, datebr, por_frente: {a|b|c|d: {nome, lucro_liquido_usd, roi_liquido_pct, stake_liquidado_usd, liquidados, abertos, copiados}}, universo_unico_ab: {nome, ...mesmos campos}}`
— o resultado do **último dia local completo** (ontem) em cada frente, e o total **A+B universo único** (cada token
uma vez só, como a frente D).

- No Histórico, acima do calendário "Resultado por dia", um **card discreto "Último dia fechado · {datebr}"** com uma
  linha por frente: nome, P/L líquido (verde/vermelho com sinal), ROI líquido %, liq./abertas — e no rodapé do card
  `Universo único A+B: P/L {x} · ROI {y}%`. O dia de hoje fica no card "Total do dia".
- O card **"Total do dia (3 frentes)"** passa a se chamar **"Total do dia · universo único A+B"** (o `hoje` agora já
  conta cada token uma vez só; A e B são o mesmo universo, C e D são espelhos). Mostre `hoje.copiados`,
  `hoje.liquidados`, `hoje.lucro_liquido_usd`, `hoje.roi_liquido_pct` como hoje, e a linha `cópias repetidas: {hoje.repetidas}`.

## 5. `regra_efetiva` (novo)

`{unidade_usd: 17.5, modo_stake: "confianca", stake_por_confianca: {alta, media, baixa, probe}, dedup_token: true, dedup_janela_min: 0, regra_1_posicao_por_token: true, desde_dedup: "2027-01-02", fee_red_corrigida: true}`.
A barra de contexto da regra de stake (v2, item 2) pode ser montada daqui (em vez de `config.*`); se faltar, use
`config.*` como hoje. Se `regra_1_posicao_por_token` for `true`, acrescentar ao final da mesma linha: `· 1 posição por token`.

## Rodapé "Como ler" — acrescentar

"**1 posição por token (desde 02/01/2027):** em cada frente o simulador abre no máximo uma posição por token; as
cópias seguintes do mesmo token (a mesma baleia recomprando, outras baleias no mesmo lado, o mesmo trade pelo bot do
Pomet e pelo vigia) entram como FILTRADO com o motivo '1 posição por token'. **Taxa:** 0,05·p·(1−p) por lado,
descontada uma vez — no green o P/L líquido é (cotas − custo) − taxa; no red é −stake (a taxa já está dentro do
stake). **Frente D · Favoritos Pomet:** os mesmos fills das frentes A e B restritos aos 10 traders favoritados no
Pomet (o Pomet só permite 10 favoritos)."

## Técnico

Manter tudo o que já existe. Campos novos podem faltar — use `undefined`-safe e não quebre. Responsivo: 4 botões no
seletor e 4 cards no comparativo empilham ≤900px sem scroll horizontal. Sem mudanças fora destes itens.
