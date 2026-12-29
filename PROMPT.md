# Prompt final — Painel Arlan SGP (v2, 29/12/2026)

Cole o bloco abaixo em um projeto do Lovable (Create new project). Não precisa conectar o GitHub: os dados vêm do
raw público do repo `arlanmgc1/modelonbakalshi`.

---

Crie um dashboard em React + TypeScript + Tailwind (Vite) chamado **Arlan SGP** — acompanhamento de uma simulação de SGPs (parlays do mesmo jogador) na Kalshi, método próprio do Arlan. Idioma pt-BR, números com vírgula decimal. Tema **escuro fixo**. Sem backend.

## Fontes de dados

1. **Entradas e histórico** — `fetch("https://raw.githubusercontent.com/arlanmgc1/modelonbakalshi/main/dados.json?t=" + Date.now())` a cada **30 s** (repo público, CORS `*`; o `?t=` evita cache). Fallback: `dados.json` local do projeto. Formato:
   - `marcas`: `{nome: "Arlan", produto: "Arlan SGP"}`
   - `updated_label`: string ex. "29 dez 2026 · 01:10"
   - `today`: `{n, stake, ev_avg, odd_avg, ev_expected, liquidados, greens, reds, lucro, stake_liq, roi, vivos, aguardando, data}` — `lucro` em unidades (pode ser negativo), `roi` em %, `stake_liq` = unidades já liquidadas, `vivos` = SGPs com jogo em andamento.
   - `games[]`: `{key, short, away, home, away_abbr, home_abbr, away_logo, home_logo, away_color, home_color, n, ev_avg, odd_avg, state, desc, clock, period, score:[away, home], espn_event}` — `away/home` = nome oficial; `away_logo/home_logo` = URL PNG (ESPN); `away_color/home_color` = hex do time; `state` = `pre`/`in`/`post`; `score` = strings.
   - `picks[]` (ordenados por EV desc, `rank` 1..n): `{id, rank, player, player_id, game, odd, ev, n, fav, unit, data, resultado, pg, pl, sit, state, desc, clock, score, espn_event, ok, min, legs[]}`
     - `player_id` = id ESPN → foto `https://a.espncdn.com/i/headshots/nba/players/full/{player_id}.png` (se vazio, círculo com a inicial)
     - `pg` = lucro esperado em u se bater (unidade × (odd − 1)); `pl` = P/L real quando liquidado (u); `resultado` = `green`/`red`/`null`
     - `sit` = `VIVO` / `GREEN!` (jogo em andamento e todas as pernas já batidas) / `GREEN` / `RED` / `AGUARDANDO`; `ok` = pernas batidas
     - `legs[]`: `{stat, line, ask, ticker, player, need, got, met}` — `stat`: PTS/REB/AST/3PT/STL/BLK; `ask` em %; `need` = número da linha (15+ pts → 15); `got` = valor ao vivo (null se não começou); `met` = bool
   - `nosso`: `{n, liquidados, greens, reds, abertos, stake, lucro, roi, odd_avg, ev_avg, desde, ate, hist[], picks[]}` — **histórico do nosso modelo** (SGP montado por nós, out-of-sample, desde 28/12): `hist[]` = por dia `{date, datebr, n, liquidados, greens, reds, stake, lucro, odd_avg, ev_avg, cum}`; `picks[]` = cada SGP registrado `{data, player, odd, ev, res, unidade, pg, pl}`.
   - `igux`: `{n, greens, reds, stake, lucro, roi, odd_avg, rotulo, hist[]}` — **backtest** do filtro de favoritas aplicado aos blocos do Igux (16–27/12, in-sample; campo legado — não confundir com o desempenho do nosso modelo). `hist[]`: `{n, date, datebr, mid, odd, res, pnl, cum, u, fav, legs}` — curva acumulada em ordem de data.

2. **Tempo real (ao vivo)** — API pública do ESPN, CORS `*`, chamar direto do navegador a cada **15 s** e sobrepor ao retrato do `dados.json`:
   - `https://site.api.espn.com/apis/site/v2/sports/basketball/nba/scoreboard?dates=YYYYMMDD` → `events[]`: `id`, `status.type.state` (`pre`/`in`/`post`), `status.displayClock`, `status.period`, `competitions[0].competitors[]` (`homeAway`, `team.abbreviation`, `team.displayName`, `team.logo`, `team.color`, `score`).
   - `https://site.api.espn.com/apis/site/v2/sports/basketball/nba/summary?event=<id>` → `boxscore.players[]`: `statistics[0].names` (MIN, PTS, FG, 3PT, FT, REB, AST, TO, STL, BLK…) e `athletes[]` (`athlete.displayName`, `didNotPlay`, `stats[]` na mesma ordem; `3PT` = "2-5" → pegar antes do hífen).
   - Casamento: jogador pelo nome sem acento/ponto (NFD, minúsculas); jogo pelo `espn_event` do `dados.json` ou pelo código do ticker (`26DEC28NOPTOR` → 2026-12-28 + abreviações, com mapa ESPN→Kalshi: GS→GSW, NO→NOP, NY→NYK, SA→SAS, UTAH→UTA, WSH→WAS).
   - Situação por perna: `got >= need` → ✓; situação do SGP: `GREEN!` se em andamento e todas ✓; `VIVO` se em andamento; `GREEN`/`RED` se encerrado; `AGUARDANDO` se `pre`.

## Layout

Coluna única max 1120px, gutter 16px, fundo `#0d0e11`, superfícies `#14161b`/`#1b1e25`, bordas `rgba(255,255,255,.07)`, texto `#f3f1ec`/`#a6a7ad`/`#6f7178`, destaque âmbar `#f2a33a` (EV), verde `#4fc46b`, vermelho `#e2574c`, grade `#23262d`. Fontes Google: **Space Grotesk** (títulos e números) + **Inter** (texto). `tabular-nums` em números. Abas **Hoje** e **Histórico** (ou seções empilhadas).

**Topo**: marca `◇ ARLAN SGP`, pill `● SIMULAÇÃO · PAPEL`, `atualizado {updated_label}`.
**Hero**: eyebrow `SGP do dia · {data} · 4 jogos`; número gigante `+{ev_avg}%` (`+` âmbar); subtítulo do EV. KPIs à direita (5):
- **Entradas hoje** `30`
- **Lucro hoje** `+0,56u` (verde se >0, vermelho se <0; subtexto "5 greens · 9 reds · 14 liquidados · ROI +8,0%")
- **Em jogo/aberto** `15,0u` (subtexto "16 vivos" ou "N aguardando")
- **Odd média** `4,34×`
- **EV esperado** `+4,91u` (âmbar)
**Jogos de hoje**: 4 cards clicáveis que filtram a lista; cada um com **os dois escudos** (`away_logo`, `home_logo` 28–30px), `away_abbr @ home_abbr`, nome oficial (`Golden State Warriors × Phoenix Suns`), `N entradas · EV +x%`, mini-barra de EV, e estado: `Final` + placar (`120-134`), ou `AO VIVO` + placar + período/cronômetro (`97-109 · Q4 0:06`), ou horário. Pode usar `away_color/home_color` num traço/borda sutil.
**Entradas de hoje**: busca por jogador (ignora acento), chips de filtro por jogo (sincronizados com os cards), contagem `N de N entradas`. Cada linha (grid no desktop: foto+nome+odd | EV + lucro esperado | status + barras; empilha no celular ≤900px):
- **foto** redonda 36px (`headshot`, fallback inicial) + nome (600) + `GSW @ PHX · 4 pernas · 4 fav`
- tags das pernas: `PTS 15+ pts · 70%` etc. (código da stat em âmbar quando `ask >= 60`)
- odd `4,16×`
- **EV**: medidor âmbar (largura = ev / maior ev) + `+59%`; ao lado **lucro esperado** `+1,75u se bater` (do `pg`); se `resultado`/`pl` definidos, mostrar o P/L real (`+1,33u` verde / `−0,5u` vermelho)
- **status**: pill `VIVO 2/4` (âmbar), `GREEN!` (verde), `GREEN`, `RED` (vermelho), `AGUARDANDO` (cinza) + placar/hora do jogo (`97-109 Q4 0:06`)
- **barras de progresso por perna** (altura 4px, trilho `#1b1e25`, preenchimento âmbar → verde `#4fc46b` quando `met`), com label `PTS 8/15`, `REB 0/6`, `AST 1/2`, `3PT 2/2 ✓`; largura = min(1, got/need)×100%; `got=null` → barra vazia + `—`.
No celular as barras e o status vão para baixo do nome, sem scroll horizontal em 390px.
**Histórico** — duas seções separadas, na ordem:
1. **Nosso modelo · out-of-sample (desde 28/12)** — usar `nosso`: tiles `Picks 30`, `Liquidados 14`, `Greens 5 de 14` (verde), `Lucro +0,55u` (verde/vermelho), `ROI +7,9%`, `Odd média 4,34×`, `EV médio +32,7%`; e a **curva acumulada do nosso modelo** (por dia, `nosso.hist[].cum` vs `n`), com o mesmo estilo do gráfico. É o desempenho real desde que começamos o teste — ainda com 1 dia apenas.
2. **Backtest · filtro de favoritas nos blocos do Igux (16–27/12, in-sample)** — usar `igux`: cabeçalho "blocos de 16–27/12 · ≥2 pernas pct ≥60 · 0,5u na odd anunciada · já encerrados" e nota "datas = dia de cada bloco, em ordem; é a evidência que originou o modelo, não o desempenho do nosso". 5 stat tiles: `Blocos liquidados 29`, `Greens 7 de 29` (verde), `Lucro +27,9u` (âmbar), `ROI +192%` (âmbar), `Odd média 15,2`. Card com **gráfico SVG de linha/área** do acumulado (`igux.hist[].cum` vs `n`): eixo y −5/0/10/20/30 com linha zero mais forte, grade hairline `#23262d`, linha âmbar 2px, área até o zero em gradiente âmbar 22%→2%, pontos green `#4fc46b` (r 3,5, anel 2px na cor da superfície) nos greens, último ponto maior com rótulo `+27,9u`, crosshair + tooltip (bloco #, data, mid, odd, resultado, P/L, acumulado), legenda `— acumulado (u) · ● green · demais = red`, e `<details>` com tabela dos 29 blocos (#, data, mid, odd, pernas, resultado, P/L, acumulado). Hover no celular: tooltip fixo perto do toque.
**Rodapé "Como ler"**: `EV = P(combo) × odd − 1, com P(combo) pela curva de calibração das favoritas (real 73–79% onde o ask mostra 64–76%) e cópula gaussiana ρ 0,15. Odd do SGP = 1/cópula dos asks. Preço = ask do livro; odd estimada, não cotada. Simulação em papel, 0,5u por SGP, 1 por jogador. O "Nosso modelo" é o SGP montado por nós desde 28/12 (out-of-sample); o "Backtest" é o filtro de favoritas nos blocos de 16–27/12 do Igux.`

## Técnico

- Sem libs de gráfico (SVG inline). Ícones SVG inline (lupa). `aria-pressed` nos chips/botões, `role="img"` e `aria-label` no gráfico, foco visível, `prefers-reduced-motion` respeitado.
- `img` com `referrerPolicy="no-referrer"` e `loading="lazy"`; fallback com onError → inicial.
- Testar em 1280px e 390px. Números `font-variant-numeric: tabular-nums`.
