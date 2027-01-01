# Prompt — Painel PometCopy (SIM) para o Lovable

Cole o texto abaixo num projeto **novo** do Lovable (Create new project). Não precisa conectar GitHub: o painel lê
o JSON do raw público do repo `arlanmgc1/modelonbakalshi`, pasta `pometcopy/` (mesmo repo do painel Arlan SGP; o
`dados.json` será publicado lá pelo exportador do PometCopy). Enquanto o primeiro `dados.json` não existir, o painel
mostra o estado vazio "aguardando o primeiro alerta". A estrutura é a mesma do painel Arlan SGP (coluna única
1120px, Space Grotesk + Inter, SVG inline sem libs de gráfico), mas com **tema claro** (fundo branco/cinza-claro,
texto escuro) — não usar tema escuro.

---

Crie um dashboard em React + TypeScript + Tailwind (Vite) chamado **PometCopy** — acompanhamento em **PAPEL**
(simulação, sem dinheiro) de um copy trade: alertas de baleias da Polymarket que chegam pelo Telegram (Pomet)
viram compras simuladas pela Polyway. Idioma **pt-BR**, números com vírgula decimal. Tema **claro fixo** (light; sem alternador e sem modo escuro). Sem backend.

## Fonte de dados

`fetch("https://raw.githubusercontent.com/arlanmgc1/modelonbakalshi/main/pometcopy/dados.json?t=" + Date.now())`
a cada **30 s** (repo público, CORS `*`; o `?t=` evita cache). Fallback: `dados.json` local do projeto. Se a busca
falhar e não houver local: estado vazio ("aguardando o primeiro alerta do Pomet").

**Sobre o endereço:** o arquivo mora no mesmo repositório público do painel Arlan SGP (`arlanmgc1/modelonbakalshi`), mas em pasta própria (`pometcopy/`), então não interfere nos dados do SGP (`dados.json` da raiz) — os dois são independentes. Quando o primeiro alerta real do Pomet chegar, o `dados.json` passa a ter números; até lá os valores vêm zerados.

O JSON tem:

- `marcas`: `{nome: "PometCopy", produto: "PometCopy · SIM"}`
- `updated`: ISO; `updated_label`: ex. "2 jan 2027 · 18:00"
- `config`: `{stake_usd, drift_max_pct, fee_rate, liquidez_min_usd, min_para_comecar_min, odd_min, odd_max, latencia_alvo_s}`
- `hoje`: `{data, alertas, copiados, filtrados, abertos, liquidados, greens, reds, lucro_liquido_usd, stake_liquidado_usd, roi_liquido_pct}` — o dia somando as 3 frentes
- `frentes`: objeto com as 3 chaves `a`, `b`, `c`. Cada frente tem:
  - `nome`: `"Frente A · Pré-jogo"` | `"Frente B · Ao vivo"` | `"Frente C · Tênis"`; `rotulo` (frase curta) e `regra` (texto)
  - `resumo`: `{desde, ate, alertas, copiados, filtrados, fill_pct, liquidados, greens, reds, abertos, stake_total_usd, stake_liquidado_usd, lucro_bruto_usd, lucro_liquido_usd, roi_bruto_pct, roi_liquido_pct, ic95_lo_pct, ic95_hi_pct, drift_med_pct, drift_p90_pct, latencia_med_s, latencia_p90_s, odd_media}`
  - `hoje`: mesmo formato de `resumo` (sem `desde`/`ate`)
  - `por_dia[]`: `{date, datebr, n, fill, liquidados, greens, reds, pendentes, stake_usd, lucro_liquido_usd, roi_liquido_pct, drift_med_pct}`
  - `curva[]` (acumulado por fill liquidado, em ordem cronológica): `{i, ts, data, trader, mercado, selecao, esporte, balde, odd, preco_fill, cotas, usd, fee_usd, resultado, pnl_bruto_usd, pnl_liquido_usd, cum_bruto_usd, cum_liquido_usd}`
  - `abertas[]`: `{id, ts, trader, titulo, selecao, esporte, balde, jogo_ts, mins_para_jogo, preco_fill, odd, cotas, usd, preco_atual, pnl_nao_realizado_usd}`
  - `alertas[]` (últimos ~50, mais recentes primeiro): `{id, ts_sinal, ts_recebido, ts_clique, trader, titulo, selecao, esporte, evento_slug, jogo_ts, mins_para_jogo, balde, preco_alerta, preco_snap_bid, preco_snap_ask, liquidez_usd, preco_polyway_clique, preco_fill, odd, drift_pct, latencia_s, confirmacao_s, acao, motivo, stake_usd, cotas, fee_usd, resultado, pnl_liquido_usd}`
    - `balde`: `"pre"` (≥30 min antes) | `"janela"` (0–30 min) | `"vivo"` (jogo em andamento)
    - `acao`: `"copiado"` | `"filtrado"` | `"sem_token"` | `"sem_livro"` | `"erro"`; `motivo`: texto curto quando não copiado (ex. "drift 6,2% > 5%", "liquidez $3,1k < $10k")
    - `resultado`: `"green"` | `"red"` | `null` — P/L sempre em **USD**
  - `por_trader[]`: `{trader, n_alertas, n_copiados, fill_pct, liquidados, greens, reds, lucro_liquido_usd, roi_liquido_pct, drift_med_pct, odd_media}`
  - `funil[]`: `{etapa, n}` — ordem: Alertas → Reconhecidos → Mercado achado → Passou filtros → Copiados
  - `drift_hist[]` e `latencia_hist[]`: `{bin, n}` (ex. "0–1%", "1–2%", … e "0–3s", "3–6s", …)
  - `baldes`: `{pre: {…resumo}, janela: {…resumo}, vivo: {…resumo}}` — usado no sub-seletor da Frente C
- `criterios`: `{n_apostas, fill_min_pct, drift_max_pct, ic95_min_pct, por_frente: {a: {n_liquidados, n_ok, fill_pct, fill_ok, drift_med_pct, drift_ok, roi_liq_pct, ic95_lo_pct, edge_ok, pronto}, b: {…}, c: {…}}}`
  - critérios de virada para dinheiro real: ~100 apostas liquidadas, fill ≥ 90%, drift mediano < 3%, ROI líquido > 0 com IC95 inferior > 0; `pronto = n_ok && fill_ok && drift_ok && edge_ok`

## Layout

Coluna única max 1120px, gutter 16px, fundo `#f5f6f8`, superfícies `#ffffff`/`#f0f2f5`, bordas `rgba(15,23,42,.08)`,
texto `#111827`/`#4b5563`/`#8a919c`, verde `#16a34a`, vermelho `#dc2626`, grade `#e5e7eb`. Fontes Google:
**Space Grotesk** (títulos e números) + **Inter** (texto). `tabular-nums` em números. Abas **Hoje** e **Histórico**
(ou seções empilhadas), como no painel Arlan SGP.

**Topo**: marca `◇ POMETCOPY`, pill `● SIMULAÇÃO · PAPEL`, `atualizado {updated_label}`.
**Seletor de frente** (logo abaixo do topo): segmentado com 3 botões —
`● Frente A · Pré-jogo` (âmbar `#d97706`), `● Frente B · Ao vivo` (azul `#2563eb`), `● Frente C · Tênis` (verde-água `#0d9488`).
Botão ativo com fundo `#ffffff` e texto escuro + sombra sutil; inativo transparente e cinza; `aria-pressed`. Ao lado, em 12px cinza,
o `rotulo` da frente ativa. Trocar a frente **troca tudo** abaixo do seletor (hero, KPIs, critérios, posições,
alertas, funil, calendário, curva, por trader) usando `frentes[key]`. Na **Frente C** (e só nela), abaixo do seletor,
um sub-seletor `Tudo · Pré-jogo · Ao vivo` que filtra pelos `baldes` (Ao vivo = janela + vivo).

**Hero**: eyebrow `{nome} · {data} · {copiados} fills hoje de {alertas} alertas`; número gigante = **ROI líquido**
`{roi_liquido_pct}` com sinal e na cor da frente; subtítulo "ROI líquido sobre o stake liquidado (já com taxa
0,05·p·(1−p) por lado)". KPIs à direita (5):
- **Lucro líquido** `+US$ x,xx` (verde/vermelho; subtexto "bruto US$ X · taxa US$ Y")
- **Liquidadas** `N` (subtexto "G greens · R reds · A abertas")
- **Fill** `{fill_pct}%` (subtexto "N copiados de M alertas")
- **Drift mediano** `{drift_med_pct}%` (verde se ≤ 3%, vermelho se > 5%; subtexto "p90 X%")
- **Latência mediana** `{latencia_med_s}s` (subtexto "p90 X s · alerta → clique"; na Frente A mostrar também "livro no recebimento")

**Critérios de virada (dinheiro real)**: card branco (superfície `#ffffff`) com os 4 itens de `criterios.por_frente[key]` — cada um numa
linha com barra de progresso (ex. liquidadas/100), ✓ verde quando ok ou ○ cinza quando pendente, e o valor atual
ao lado ("48 de 100", "fill 96,1% ≥ 90%", "drift 1,8% < 3%", "IC95 −3,2% a +23,6%"). Quando `pronto`, selo
`PRONTO PARA O REAL` em verde na cor da frente; senão `EM SIMULAÇÃO`.

**Posições abertas** (`abertas[]`): lista compacta — trader, mercado (título) + seleção, pill do balde (`pré`/`janela`/`vivo`),
esporte, "faltam N min" (ou "em andamento"), preço de fill → preço atual, stake USD, P/L não realizado (cor de sinal).

**Alertas e fills de hoje** (`alertas[]`): busca por trader/mercado (ignora acento) e chips `todos · copiados ·
filtrados · liquidados`; contagem `N de M alertas`. Cada linha: hora do recebimento (`ts_recebido`), trader,
mercado + seleção, pills do balde e do esporte, `alerta → clique → fill` (ex. `55,0% → 56,2% → 56,2%`, drift
`+2,2%` em âmbar/vermelho se > limite), latência `6,4 s`, e o status: pill `COPIADO` (verde) com P/L líquido se
liquidado (`+US$ 19,38` verde / `−US$ 25,00` vermelho) ou `EM ABERTO` (cinza); `FILTRADO` (cinza) com o `motivo`
em texto pequeno; `SEM LIVRO`/`SEM TOKEN`/`ERRO` (âmbar/vermelho). Empilha no celular ≤900px, sem scroll horizontal.

**Funil de filtros**: barras horizontais de `funil[]` (Alerta → Reconhecidos → Mercado achado → Passou filtros →
Copiados) com o N e o % em relação à etapa anterior (a queda de cada filtro em vermelho suave). Ao lado, dois
histogramas de barras em SVG/CSS: **Drift no clique (%)** (`drift_hist`) com linha vertical no limite
`config.drift_max_pct`, e **Latência alerta → clique (s)** (`latencia_hist`) com linha no `latencia_alvo_s`.

**Resultado por dia** (dentro do Histórico): calendário mensal no mesmo desenho do painel Arlan SGP v4 — grade de
7 colunas `DOM SEG TER QUA QUI SEX SÁB`, célula com o P/L líquido do dia em USD (`+US$ 12,50` verde / `−US$ 5,00`
vermelho), `N ap.` e `G · R`, dia de hoje com contorno interno na cor da frente, célula sem dados com contorno
tracejado, hover/toque com tooltip (data, entradas, fill, liquidadas, greens/reds, pendentes, stake, lucro, ROI,
drift mediano), navegação `‹ mês ›`, legenda. Cada dia é a data do sinal.

**Curva acumulada (líquida)**: gráfico SVG inline — linha 2px na cor da frente do acumulado líquido
(`cum_liquido_usd`), área até o zero em gradiente da cor da frente, pontos verdes (`#16a34a`) nos greens, último
ponto maior com rótulo `+US$ x,xx`; linha tracejada cinza fina do acumulado bruto (`cum_bruto_usd`) para mostrar
o peso da taxa; eixo zero mais forte, grade hairline `#e5e7eb`, crosshair + tooltip (nº, data, trader, mercado,
odd, resultado, P/L líquido, acumulado), legenda `— líquido · ┄ bruto · ● green`, `<details>` com tabela dos fills
liquidados. Vazio: "Nenhum fill liquidado ainda — a curva aparece quando os mercados resolverem."

**Por trader** (`por_trader[]`): tabela ordenável por qualquer coluna (padrão: ROI líquido desc) — trader, alertas,
copiados, fill %, liquidadas, greens/reds, lucro líquido, ROI líquido, drift mediano, odd média. Linhas com fundo
âmbar suave quando o trader está em 3+ frentes não é necessário; só a tabela.

**Comparativo das frentes**: 3 cards lado a lado (empilham ≤900px), clicáveis (trocam a frente ativa), borda
esquerda 3px na cor da frente. Cada card: nome, `rotulo`, e grade 4×2 com Liquidadas, Greens, Lucro líquido, ROI
líquido, IC95, Fill %, Drift mediano, Odd média. Abaixo, **gráfico A vs B vs C**: três linhas do acumulado líquido
em USD por fill liquidado (eixo x = índice do fill liquidado de cada frente, não data): A âmbar `#d97706`, B azul
`#2563eb`, C verde-água `#0d9488`, legenda, rótulos no último ponto de cada série; frente sem liquidados aparece
esmaecida ("sem fills liquidados ainda").

**Total do dia (3 frentes)**: card discreto com `hoje` geral — alertas, copiados, liquidadas, lucro líquido e ROI
líquido do dia somando A+B+C.

**Rodapé "Como ler"**: "**Simulação em papel (sem dinheiro):** cada alerta do Pomet no Telegram vira um fill
simulado de US$ {stake_usd} na Polymarket, com taxa 0,05·p·(1−p) por lado. **Frente A · Pré-jogo:** só alertas com
≥30 min para o jogo começar; o fill usa o livro no instante do recebimento. **Frente B · Ao vivo:** alertas na janela
de 0–30 min ou com o jogo em andamento; simula a latência real (alerta → clique de 4–10 s) e a confirmação
'delayed' da Polyway, medindo drift e slippage. **Frente C · Tênis:** só mercados de tênis (ATP/WTA/ITF/UTR), com o
mesmo simulador, mostrado separado em pré-jogo e ao vivo. **Drift** = variação do preço entre o alerta e o clique.
**ROI líquido** = Σ P/L líquido ÷ stake liquidado. **IC95** = bootstrap do ROI por aposta. **Critérios de virada:**
~100 liquidadas, fill ≥ 90%, drift mediano < 3%, ROI líquido > 0 com IC95 > 0."

## Cores e técnico

Tema **claro** fixo: fundo da página `#f5f6f8`, cards `#ffffff` com borda `rgba(15,23,42,.08)` e raio 14px, superfície
secundária (trilhos, hover, chips inativos) `#f0f2f5`, tinta `#111827`/`#4b5563`/`#8a919c`, verde `#16a34a`,
vermelho `#dc2626`, grade `#e5e7eb`. Cores das frentes (versões para fundo claro): A âmbar `#d97706`
(wash `rgba(217,119,6,.12)`), B azul `#2563eb` (wash `rgba(37,99,235,.10)`), C verde-água `#0d9488`
(wash `rgba(13,148,136,.10)`). Texto colorido (verde/vermelho/âmbar/azul) só sobre branco com contraste AA; nunca
texto claro sobre cor clara. Tooltips: fundo `#111827` com texto branco. `<meta name="color-scheme" content="light">`
e sem variante dark (`dark:` do Tailwind não usado). Números `font-variant-numeric: tabular-nums`, pt-BR com vírgula decimal e sinal de
menos "−" (`−US$ 3,50`, `+US$ 3,50`). Sem libs de gráfico (SVG inline). Campos ausentes/nulos mostram "—" e não
quebram. Responsivo: seletor, cards e comparativo empilham ≤900px; sem scroll horizontal em 390px (tabelas viram
listas no celular). `prefers-reduced-motion` respeitado, `aria-pressed` nos botões/chips, `role="img"` e
`aria-label` nos gráficos, foco visível.
