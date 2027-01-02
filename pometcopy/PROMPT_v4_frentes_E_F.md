# Spec para o Lovable — v4 do painel PometCopy: frentes E e F (testes de stake fixa 1u)

Cole no **mesmo projeto** Lovable do PometCopy (o do PROMPT.md + v2 + v3). O painel continua lendo o mesmo
`dados.json` a cada 30 s, tema claro. **Não mexa em layout, cores ou seções existentes** — só o que está abaixo.
Os campos novos podem faltar (`frentes.e`, `frentes.f`, `ef_desde`, `stake_fixa_usd`): se faltarem, esconda os botões
novos e o painel continua como está hoje.

## 1. Duas frentes novas (experimento de 02/01/2027, a partir de `ef_desde` = "2027-01-02T16:11:02")

O JSON ganhou **`frentes.e`** e **`frentes.f`** com o mesmo schema de a/b/c/d (`nome`, `rotulo`, `regra`, `resumo`,
`hoje`, `por_dia`, `curva`, `abertas`, `alertas`, `por_trader`, `funil`, `drift_hist`, `latencia_hist`, `baldes`):

- **Frente E · Ao vivo 1u fixa** — mesmos alertas, fills e regra da frente B (ao vivo), mas **stake fixa de 1u =
  US$ 17,50 em todo mundo** (sem o 1,5u do nível "alta"). Mede o efeito de tirar o 1,5u.
- **Frente F · Cobertura ampla 1u** — **todos os alertas** (qualquer trader/esporte, pré ou ao vivo), fill da frente
  de origem (A ou B), stake fixa de 1u. É o baseline do universo inteiro, sem seleção.

As duas **começam em `ef_desde`** (não têm histórico antes disso: o `resumo` pode vir zerado e o `por_dia` só tem o
dia corrente). `stake_fixa_usd` = 17,5 (valor da 1u usada nelas).

### Seletor de frente
7 botões no segmentado: `● A · Pré-jogo` (âmbar `#d97706`), `● B · Ao vivo` (azul `#2563eb`), `● C · Tênis`
(verde-água `#0d9488`), `● D · Favoritos Pomet` (roxo `#7c3aed`), `● E · Ao vivo 1u` (laranja `#ea580c`, wash
`rgba(234,88,12,.10)`), `● F · Cobertura 1u` (rosa `#db2777`, wash `rgba(219,39,119,.10)`). O rótulo ativo ao lado
mostra `rotulo` da frente. Em telas ≤900px o seletor quebra em 2–3 linhas (flex-wrap), sem scroll horizontal.
Trocar para E ou F troca tudo abaixo do seletor como nas outras (hero, KPIs, critérios, abertas, alertas, funil,
histogramas, calendário, curva, por trader).

### Hero/estado vazio das E/F
Como elas começam em `ef_desde`, o calendário e a curva só terão o dia corrente (e dias seguintes); se a frente
estiver zerada, mostre o estado vazio normal ("nenhum fill ainda"). No Hero das E/F, subtítulo adicional (12px cinza):
`experimento de 02/01/2027 · desde {ef_desde (HH:MM)} · stake fixa 1u = US$ {stake_fixa_usd}`.

### Comparativo
- **4 → 6 cards** no comparativo das frentes (mesmos campos; E com borda `#ea580c`, F com `#db2777`), clicáveis.
  Cards com `resumo.liquidados = 0` mostram "—" e "em andamento desde {ef_desde}".
- **Gráfico A vs B vs C vs D vs E vs F** (linhas E `#ea580c`, F `#db2777`), mesma mecânica (eixo x = índice do fill
  liquidado). As E/F começam do zero em `ef_desde`.
- O bloco **"Total do dia"** continua só **A+B universo único** (E é espelho da B com stake fixa e F é espelho de
  A/B — não somar de novo). O `dia_fechado.por_frente` agora tem as chaves e e f (elas só aparecem nos dias em que
  tiverem dados).

### Critérios de virada
`criterios.por_frente.e` e `.f` já vêm no JSON (esconda o card de critérios das E/F enquanto `n_liquidados` for
muito baixo, ex. < 20, mostrando "em simulação desde {ef_desde}").

### Rodapé "Como ler" — acrescentar
"**Frente E · Ao vivo 1u fixa (experimento 02/01/2027):** o mesmo universo da B (ao vivo, 1 posição por token), mas
com stake fixa de 1u = US$ 17,50 em todo alerta — sem o 1,5u do nível 'alta'. **Frente F · Cobertura ampla 1u:**
todos os alertas (qualquer trader e esporte, pré-jogo ou ao vivo), com o fill da frente de origem (A ou B) e stake
fixa de 1u — o baseline sem seleção. As duas começam em {ef_desde}."

## Técnico
`frentes.e` / `frentes.f` podem não existir em dados antigos — use `frentes.e?.resumo?.liquidados ?? 0` etc. e não
quebre. `stake_fixa_usd` pode faltar → use 17,5. `ef_desde` pode faltar → esconda a linha de subtítulo. Sem mudanças
fora destes itens.
