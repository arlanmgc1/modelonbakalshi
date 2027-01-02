# Spec para o Lovable — v2 do painel PometCopy: unidade (1u) e stake por nível de confiança

Cole este texto no chat do **mesmo projeto** Lovable do PometCopy (o do `PROMPT.md`). O painel continua lendo
`https://raw.githubusercontent.com/arlanmgc1/modelonbakalshi/main/pometcopy/dados.json?t=` a cada 30 s e com o tema
claro. **Não mexa em layout, cores ou seções existentes** — só o que está descrito abaixo.

## 1. Dados novos que já estão no `dados.json`

- `config.unidade_usd`: valor da nossa unidade em USD (**17,5** = R$ 100). Toda a stake do SIM sai em múltiplos disso.
- `config.modo_stake`: `"confianca"` (padrão) ou `"ao_vivo"`.
- `config.stake_por_confianca`: `{alta, media, baixa, probe}` em USD — hoje `{alta: 26.25, media: 17.5, baixa: 8.75,
  probe: 4.375}` (= 1,5u · 1u · 0,5u · 0,25u).
- `alertas[].nivel_conf` (novo, pode ser `null` nos fills antigos): `"alta" | "media" | "baixa" | "probe"`.
  Cada `alertas[].stake_usd`, `cotas`, `usd`, `fee_usd`, `pnl_liquido_usd` continua em **USD** e já é o valor desse fill.

## 2. Barra de contexto da regra de stake (linha discreta, 12px, cinza, logo abaixo do seletor de frente)

Texto gerado dos dados, ex.:
`Regra da stake: 1u = US$ 17,50 (R$ 100) · nível de confiança: alta 1,5u (US$ 26,25) · média 1u (US$ 17,50) · baixa 0,5u (US$ 8,75) · carteira desconhecida 0,25u (US$ 4,38)`
— calcule os múltiplos de `config.stake_por_confianca[n] / config.unidade_usd` (mostre com 2 casas quando não for
inteiro) e formate em US$ com vírgula decimal. Se `config.modo_stake === "ao_vivo"`, troque por:
`Regra da stake: 1u = US$ 17,50 · distribuidor ao vivo: stake = ticket da baleia ÷ ticket típico dela, limitado a 0,25u–2u`.

## 3. Chip do nível de confiança nas linhas de alerta e de posição aberta

Na linha de cada alerta (`alertas[]`) e de cada posição aberta (`abertas[]` — esse campo não tem `nivel_conf`, mostre
só onde existir), **antes do nome do trader**, um selo pequeno (11px, caixa alta, raio 999px, capitalização normal):

- `alta` → fundo `rgba(22,163,74,.12)`, texto `#15803d`, borda `rgba(22,163,74,.35)`, rótulo **`ALTA · 1,5u`**
- `media` → fundo `rgba(37,99,235,.10)`, texto `#1d4ed8`, borda `rgba(37,99,235,.30)`, rótulo **`MÉDIA · 1u`**
- `baixa` → fundo `#f0f2f5`, texto `#4b5563`, borda `rgba(15,23,42,.12)`, rótulo **`BAIXA · 0,5u`**
- `probe` → fundo `#f0f2f5`, texto `#8a919c`, borda tracejada `rgba(15,23,42,.18)`, rótulo **`PROBE · 0,25u`**
  (carteira desconhecida; com `title`/`aria-label` "carteira fora da tabela de confiança")
- `nivel_conf` ausente/`null` → sem selo.

Os múltiplos (`1,5u` etc.) saem de `config.stake_por_confianca[nivel] / config.unidade_usd`; o texto do rótulo deve
acompanhar o JSON se a tabela mudar. Ao lado do selo, o stake do fill já aparece no restante da linha como hoje
(`US$ 26,25`) — não duplicar.

## 4. KPI "Stake médio por fill" (opcional, discreto)

Nos tiles do histórico/resumo de cada frente, acrescente um tile pequeno **Stake médio** =
`resumo.stake_total_usd / resumo.copiados` (ex. `US$ 19,40`) com subtítulo `N fills · 1u = US$ 17,50`. Só se
couber sem quebrar a grade; senão ignore.

## Como ler (acrescentar uma frase no rodapé)

"**Stake:** 1u = US$ 17,50 (R$ 100). Cada fill usa o tamanho do nível de confiança do trader naquele esporte — alta
1,5u, média 1u, baixa 0,5u, carteira desconhecida ('probe') 0,25u (níveis fixados em 01/01/2027 pelas métricas do
histórico completo de cada baleia). O nível aparece no selo antes do nome de cada alerta."

## Técnico

Mantenha tudo o que já existe (tema claro, SVG inline, tabular-nums, pt-BR com vírgula, `aria` e foco). Campos novos
podem faltar (`config.modo_stake`, `config.stake_por_confianca`, `alertas[].nivel_conf`): use os padrões acima se
`undefined` e não quebre. Sem mudanças fora destes itens.
