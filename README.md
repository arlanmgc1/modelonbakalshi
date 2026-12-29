# Modelo NBA Kalshi — Painel Igux SGP

Painel de acompanhamento da simulação de SGPs (parlays do mesmo jogador) na Kalshi, seguindo o canal Igux NBA Big Odds.

## O que é

- **Entradas do dia** (`dados.json`): SGPs montados pela modelo a partir dos mercados abertos das séries de props da Kalshi (KXNBAPTS, KXNBAREB, KXNBAAST, KXNBA3PT, KXNBASTL, KXNBABLK). Regra: mesmo jogador, 3–4 pernas (P+R+A + extra 3pt/roubo/toco) com ≥2 pernas "favoritas" (ask 60–90%) e as demais médias (ask 20–55%); escolhe a combinação de maior EV pela curva calibrada de favoritas e cópula ρ 0,15; odd = 1/P. 0,5u por SGP.
- **Histórico do filtro Igux**: blocos do canal com ≥2 pernas pct ≥60 — 29 blocos liquidados, 7 greens, +27,9u, ROI +192%.
- **Dados** (`dados.json`, `public/dados.js`, `public/dados.json`): atualizados por um script local do dono (agendável) que faz commit neste repositório.

## Estrutura

```
dados.json          dados atuais (entradas do dia + histórico)
public/dados.js     mesmo JSON como window.DADOS (para carregar via <script>)
public/dados.json   cópia para fetch("/dados.json")
```

## Campos de `dados.json`

- `today`: `{n, stake, ev_avg, odd_avg, ev_expected}` — resumo do dia
- `games[]`: `{key, away, home, short, tip, date, n, ev_avg, odd_avg}`
- `picks[]`: `{rank, player, game, odd, ev, n, fav, unit, legs[]}` — `legs[]`: `{stat, line, ask, ticker, player}` (ask em %, 0–100)
- `igux`: `{n, greens, reds, stake, lucro, roi, odd_avg, hist[]}` — `hist[]`: `{n, date, datebr, mid, odd, res, pnl, cum, u, legs}`

## Tempo real

O placar ao vivo dos jogos vem da API pública do ESPN (CORS `*`), consultada pelo site a cada ~15 s:
`https://site.api.espn.com/apis/site/v2/sports/basketball/nba/scoreboard?dates=YYYYMMDD` e
`https://site.api.espn.com/apis/site/v2/sports/basketball/nba/summary?event=<id>` (boxscore com PTS/REB/AST/3PT/STL/BLK por jogador).
