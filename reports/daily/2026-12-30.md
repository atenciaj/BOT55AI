# BOT55AI · Revisión diaria 2026-12-30 (00:00 UTC)

## 1. Resumen ejecutivo
- Cuenta: **959.97 USDT** · 106 operaciones cerradas · acierto 42.5% · PF **0.88** · PnL **-28.76 USDT** · DD máx 4.69%.
- Posición abierta: no · régimen quiet_range · estado 26 · ε 0.147.
- Cambio aplicado: **skip_bear_calm** — no abrir nuevas entradas en bear_calm (negativo en train).
- Backtest: 12959 velas 5m (2026-11-15 → 2026-12-29); corte train/test 2026-12-14T10:20 UTC.

## 2. Operaciones en vivo
- Totales: n=106, ganadas=45, acierto=42.5%, PF=0.88, PnL=-28.76, media=-0.271/op, DD=4.69%.
- **Exploración (q_action=0)**: n=19, PnL=2.80, acierto=47.4%.
- **Aprendidas (q_action≠0)**: n=87, PnL=-31.57, acierto=41.4%.
- **Contra-tendencia** (SHORT en bull_* o LONG en bear_*): n=3, PnL=-4.84, acierto=33.3%.
- Vetos por comisiones (max_fee_r): **71** entradas omitidas en el log.

### Por régimen (peor primero)
| Régimen | n | PnL | Acierto |
|---|---:|---:|---:|
| transition | 30 | -78.71 | 13.3% |
| bull_normal | 8 | -14.54 | 25.0% |
| volatile_range | 10 | -7.83 | 40.0% |
| bear_calm | 2 | -2.51 | 50.0% |
| bull_calm | 1 | 1.39 | 100.0% |
| quiet_range | 5 | 2.09 | 40.0% |
| bear_normal | 2 | 4.37 | 50.0% |
| bear_volatile | 23 | 32.55 | 60.9% |
| bull_volatile | 25 | 34.42 | 64.0% |

### Por lado / motivo
| Lado | n | PnL | Acierto | | Motivo | n | PnL | Acierto |
|---|---:|---:|---:|---|---|---:|---:|---:|
| SHORT | 46 | -32.96 | 34.8% | | stop_loss | 60 | -228.35 | 0.0% |
| LONG | 60 | 4.19 | 48.3% | | signal_close | 3 | 1.87 | 66.7% |
|  |  |  | % | | take_profit | 43 | 197.71 | 100.0% |

### Últimas operaciones
| Entrada (UTC) | Lado | Régimen | Estado | Entrada | Salida | PnL | Motivo | q_action |
|---|---|---|---:|---:|---:|---:|---|---:|
| 12-28 01:55 | SHORT | bear_volatile | 15 | 48,823.70 | 48,454.11 | 4.20 | take_profit | -0.677 |
| 12-28 13:55 | LONG | bull_volatile | 92 | 48,644.70 | 48,438.58 | -3.60 | stop_loss | -1.241 |
| 12-28 14:44 | LONG | transition | 97 | 48,539.50 | 48,397.61 | -4.55 | stop_loss | 0.554 |
| 12-28 14:49 | LONG | volatile_range | 98 | 48,484.10 | 48,701.67 | 3.93 | take_profit | 0.179 |
| 12-28 15:44 | LONG | volatile_range | 67 | 48,617.40 | 48,463.65 | -4.46 | stop_loss | 0.359 |
| 12-28 17:00 | LONG | quiet_range | 31 | 48,628.40 | 48,465.67 | -3.75 | stop_loss | 0.327 |
| 12-28 23:49 | LONG | bull_volatile | 97 | 49,123.90 | 48,946.92 | -3.68 | stop_loss | -0.286 |
| 12-29 00:10 | LONG | bull_volatile | 98 | 48,918.60 | 49,223.67 | 4.01 | take_profit | 0.007 |
| 12-29 01:20 | LONG | transition | 46 | 49,078.50 | 48,879.99 | -3.59 | stop_loss | -1.401 |
| 12-29 09:04 | SHORT | bear_calm | 5 | 48,747.40 | 48,459.52 | 3.97 | take_profit | 0.482 |

## 3. Q-Table viva
- Filas con memoria: 27/100 · celdas no nulas: 37 · ε=0.147 · episodios=129.
- Filas más marcadas (HOLD, BUY, SELL, CLOSE):
  - estado 98: [0.0, -1.545, -0.158, 0.0]
  - estado 20: [0.0, -0.283, -1.315, 0.0]
  - estado 22: [0.0, -0.163, -0.695, 0.0]
  - estado 87: [0.0, 0.686, 0.0, 0.0]
  - estado 18: [0.0, 0.0, 0.683, 0.0]
  - estado 99: [0.0, -0.601, -0.279, 0.0]
  - estado 15: [0.0, -0.271, -0.55, 0.0]
  - estado 94: [0.0, -0.545, 0.0, 0.0]

## 4. Conjeturas automáticas
- Las operaciones contra el régimen dominante acumulan -4.84 USDT en 3 ops; candidato: `block_countertrend`.
- Hay 71 entradas vetadas por comisiones (max_fee_r=0.35): si el edge bruto es positivo, relajar max_fee_r podría aumentar muestra; se prueba en backtest.
- Peor régimen en vivo: transition (30 ops, -78.71 USDT).

## 5. Backtests (simulador fiel, 45 días 5m)
Criterio de aceptación: mejora de PF y PnL en **train y test** frente al baseline, ≥15 ops en test, y PnL total superior. Todo lo demás se rechaza.

| Variante | n train | PF train | PnL train | n test | PF test | PnL test | DD test | n full | PnL full | Veredicto |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| base | 263 | 0.83 | -113.37 | 110 | 0.77 | -58.04 | 10.92% | 373 | -171.42 | BASE |
| explore_trend | 263 | 0.83 | -113.37 | 110 | 0.77 | -58.04 | 10.92% | 373 | -171.42 | no |
| block_countertrend | 263 | 0.83 | -113.37 | 110 | 0.77 | -58.04 | 10.92% | 373 | -171.42 | no |
| fee_0.35 | 263 | 0.83 | -113.37 | 110 | 0.77 | -58.04 | 10.92% | 373 | -171.42 | no |
| fee_0.50 | 314 | 0.76 | -200.37 | 137 | 0.60 | -132.25 | 16.56% | 451 | -332.62 | no |
| trend+block | 263 | 0.83 | -113.37 | 110 | 0.77 | -58.04 | 10.92% | 373 | -171.42 | no |
| trend+fee0.35 | 263 | 0.83 | -113.37 | 110 | 0.77 | -58.04 | 10.92% | 373 | -171.42 | no |
| block+fee0.35 | 263 | 0.83 | -113.37 | 110 | 0.77 | -58.04 | 10.92% | 373 | -171.42 | no |
| sl_0.85 | 251 | 0.83 | -114.45 | 119 | 0.71 | -83.93 | 13.76% | 370 | -198.38 | no |
| tp_0.85 | 285 | 0.83 | -114.75 | 106 | 0.94 | -13.29 | 5.48% | 391 | -128.04 | no |
| sl_1.15 | 275 | 0.79 | -141.36 | 111 | 0.82 | -42.12 | 7.82% | 386 | -183.48 | no |
| tp_1.15 | 249 | 0.81 | -124.09 | 104 | 0.80 | -47.89 | 7.75% | 353 | -171.98 | no |
| skip_bear_volatile | 172 | 0.72 | -152.50 | 87 | 1.08 | 15.00 | 3.34% | 259 | -137.50 | no |
| skip_bull_volatile | 236 | 0.80 | -136.33 | 87 | 1.02 | 4.21 | 5.29% | 323 | -132.11 | no |
| skip_bear_normal | 265 | 0.82 | -118.20 | 108 | 0.91 | -20.13 | 4.57% | 373 | -138.33 | no |
| skip_bull_calm | 249 | 0.71 | -180.38 | 108 | 1.00 | 0.45 | 3.67% | 357 | -179.93 | no |
| skip_bull_normal | 243 | 0.80 | -122.42 | 101 | 0.75 | -52.67 | 7.79% | 344 | -175.09 | no |
| skip_transition | 260 | 0.83 | -113.47 | 114 | 0.82 | -46.31 | 7.67% | 374 | -159.79 | no |
| skip_bear_calm | 260 | 0.88 | -74.61 | 104 | 0.84 | -36.39 | 7.26% | 364 | -111.00 | PASA |
| skip_bad_all | 0 | — | 0.00 | 0 | — | 0.00 | 0.0% | 0 | 0.00 | no |

## 6. Cambios y verificación
- Modo: REVIEW-ONLY (bot congelado).
- Config aplicada: {"ai": {"skip_regimes": ["bear_calm"]}}
- Tests: OK — ['Ran 25 tests in 5.270s', '', 'OK']
- Git: commit local OK · push NO (To https://github.com/atenciaj/Bot55AI.git
 ! [rejected]        HEAD -> main (non-fast-forward)
error: failed to push some refs to 'https://github.com/atenciaj/Bot55AI.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. If you want to integrate the remote changes,
hint: use 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.)
- Reinicio: omitido (review-only)

## 7. Próximos pasos / hipótesis a vigilar
- Seguir comparando cada día el forward con el backtest; si el PF forward cae por debajo de 0.85 durante 3 revisiones seguidas, replantear la exploración y el sizing.
- Revisar mañana si las operaciones contra-tendencia o exploratorias cambian tras el ajuste.

