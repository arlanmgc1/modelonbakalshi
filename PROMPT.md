# Prompt para o Lovable — Painel Igux SGP (versão ao vivo + dados do GitHub)

Cole o bloco abaixo inteiro no Lovable (Create new project), com o repositório `arlanmgc1/modelonbakalshi` conectado
(GitHub → Connect to GitHub → selecionar `modelonbakalshi`). O repo já tem `dados.json`, `public/dados.json` e `public/dados.js`.

---

Crie um dashboard em React + TypeScript + Tailwind (Vite) chamado **Painel Igux SGP** — acompanhamento de uma simulação de SGPs (parlays do mesmo jogador) na Kalshi. Idioma pt-BR, números com vírgula decimal. Tema **escuro fixo**. Sem backend.

## Fontes de dados (importante)

1. **Entradas e histórico**: `fetch("https://raw.githubusercontent.com/arlanmgc1/modelonbakalshi/main/dados.json", {cache: "no-store"})` a cada **60 s** (o repo é público, CORS `*`, cache ~5 min → some `?t=${Date.now()}` na URL para não pegar cache). Fallback: `dados.json` local do projeto. Formato:
   - `today`: `{n, stake, ev_avg, odd_avg, ev_expected}`
   - `games[]`: `{key, away, home, short, tip, date, n, ev_avg, odd_avg}`
   - `picks[]`: `{rank, player, game, odd, ev, n, fav, unit, legs[]}` onde `legs[]` = `{stat, line, ask, ticker, player}` (`stat`: PTS/REB/AST/3PT/STL/BLK; `ask` em %; `ticker` ex. `KXNBAPTS-26DEC28NOPTOR-NOPMPORTER17-15`; `game` = código tipo `NOPTOR` = 3 letras do time visitante + 3 do mandante)
   - `igux`: `{n, greens, reds, stake, lucro, roi, odd_avg, hist[]}` — `hist[]`: `{n, date, datebr, mid, odd, res, pnl, cum, u, legs}`
2. **Tempo real (ao vivo)**: API pública do ESPN, CORS `*` — chamar direto do navegador a cada **15 s**:
   - `https://site.api.espn.com/apis/site/v2/sports/basketball/nba/scoreboard?dates=YYYYMMDD` → `events[]` com `id`, `name`, `status.type.state` (`pre`/`in`/`post`), `status.displayClock`, `status.period`, `competitions[0].competitors[]` (`homeAway`: home/away, `team.abbreviation`, `score`).
   - `https://site.api.espn.com/apis/site/v2/sports/basketball/nba/summary?event=<id>` → `boxscore.players[]`: para cada time, `statistics[0].names` (MIN, PTS, FG, 3PT, FT, REB, AST, TO, STL, BLK, …) e `athletes[]` com `athlete.displayName`, `didNotPlay`, `stats[]` (na mesma ordem de `names`; `3PT` vem `"2-5"` → pegar antes do hífen).
   - Casamento jogador ↔ boxscore: comparar nomes sem acento/ponto (normalize NFD, minúsculas).
   - Jogo do pick ↔ evento ESPN: pelo código do jogo no ticker (`26DEC28NOPTOR` → data 2026-12-28, abreviações NOP e TOR) e pelo time do jogador (o boxscore contém o jogador).
   - Para cada perna: comparar o valor ao vivo (`PTS`, `REB`, `AST`, `3PT` made, `STL`, `BLK`) com o número da linha (`"15+ pts"` → 15).
   - Situação do SGP: **GREEN** se todas as pernas bateram (com jogo em andamento marcar como "green!" e parar de atualizar); **VIVO** se o jogo está `in` e ainda dá; **AGUARDANDO** se `pre`; **RED** se `post` e alguma perna não bateu. Mostrar também a quantidade de pernas batidas (ex. 3/4) e o relógio/placar do jogo.

## Layout

Coluna única max 1120px, gutter 16px, fundo `#0d0e11`, superfícies `#14161b`/`#1b1e25`, bordas `rgba(255,255,255,.07)`, texto `#f3f1ec` / `#a6a7ad` / `#6f7178`, destaque âmbar `#f2a33a` (EV), verde `#4fc46b` (green), vermelho `#e2574c` (red). Fontes Google: **Space Grotesk** (títulos e números) + **Inter** (texto). Abas no topo: **Hoje** e **Histórico** (ou seções empilhadas — mais simples).

**Topo**: marca `◇ IGUX SGP`, pill `● SIMULAÇÃO · PAPEL`, `atualizado {updated_label}`.
**Hero**: eyebrow `SGP do dia · {data} · {n jogos}`, número gigante `+{ev_avg}%` (o `+` em âmbar), subtítulo explicando o EV; à direita 4 KPIs: Entradas hoje, Em jogo (u), Odd média, EV esperado (u).
**Jogos de hoje**: cards clicáveis (abreviação, horário, `Cidade × Cidade`, `N entradas · EV +x%`, mini-barra de EV) que filtram a lista; mostrar também placar ao vivo e período quando `in`/`post` (ex. `75-96 · Q4 6:13`).
**Entradas de hoje**: busca por jogador (ignora acento), chips de filtro por jogo, contagem `N de N entradas`. Cada linha:
- rank, jogador, `NOP @ TOR · 4 pernas · 4 fav`
- tags das pernas com stat, linha e ask% (o código da stat em âmbar quando ask ≥ 60)
- odd do SGP (`4,16×`)
- **medidor de EV** (barra âmbar, largura = ev / maior ev) + valor `+59%`
- **status ao vivo**: pill `VIVO 3/4`, `GREEN!`, `AGUARDANDO`, `RED` + para cada perna o valor ao vivo `8/15` com ✓ quando bateu.
No celular (≤900px) a linha empilha: nome+odd / tags / EV / ao vivo. Sem scroll horizontal em 390px.
**Histórico · filtro Igux**: 5 stat tiles (Blocos 29, Greens 7 de 29, Lucro +27,9u, ROI +192%, Odd média 15,2); card com **gráfico de linha/área SVG** do acumulado (`hist[].cum` vs `n`): eixo y −5/0/10/20/30 com linha zero mais forte, grade hairline `#23262d`, linha âmbar 2px, área até o zero em gradiente âmbar 22%→2%, pontos green `#4fc46b` (r 3,5, anel 2px na cor da superfície), último ponto maior com rótulo `+27,9u`, crosshair + tooltip (bloco #, data, mid, odd, resultado, P/L, acumulado); legenda `— acumulado (u) · ● green · demais = red`; `<details>` com tabela dos 29 blocos.
**Rodapé "Como ler"**: `EV = P(combo) × odd − 1, com P(combo) pela curva de calibração das favoritas (real 73–79% onde o ask mostra 64–76%) e cópula gaussiana ρ 0,15. Odd do SGP = 1/cópula dos asks. Preço = ask do livro; odd estimada, não cotada. Simulação em papel, 0,5u por SGP, 1 por jogador.`

## Técnico

- Dados: `fetch` do raw (`https://raw.githubusercontent.com/arlanmgc1/modelonbakalshi/main/dados.json?t=${Date.now()}`) a cada 60 s, com fallback no `dados.json` local do projeto. Repo é público (CORS `*`).
- Sem libs de gráfico (SVG inline). Ícones SVG inline. `aria-pressed` nos chips/botões, `role="img"` no gráfico. `prefers-reduced-motion` respeitado.
- Testar em 1280px e 390px. Números `font-variant-numeric: tabular-nums`.
