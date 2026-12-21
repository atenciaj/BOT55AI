# BOT55AI · Revisión diaria 2026-12-21 (00:00 UTC)

## 1. Resumen ejecutivo
- Cuenta: **987.19 USDT** · 39 operaciones cerradas · acierto 43.6% · PF **0.98** · PnL **-1.55 USDT** · DD máx 2.21%.
- Posición abierta: sí ({'side': 'SHORT', 'qty': 0.014987, 'entry': 46341.4, 'sl': 46539.0066, 'tp': 46012.0557, 'entry_time': 1797810300000, 'entry_ts': 1797810610619, 'state': 17, 'action': 2, 'regime': 'bear_volatile', 'sl_mult': 1.5, 'tp_mult': 2.5}) · régimen transition · estado 43 · ε 0.2056.
- Cambio aplicado: **skip_bull_volatile** — no abrir nuevas entradas en bull_volatile (negativo en train).
- Backtest: 12959 velas 5m (2026-11-06 → 2026-12-20); corte train/test 2026-12-05T10:20 UTC.

## 2. Operaciones en vivo
- Totales: n=39, ganadas=17, acierto=43.6%, PF=0.98, PnL=-1.55, media=-0.040/op, DD=2.21%.
- **Exploración (q_action=0)**: n=11, PnL=12.68, acierto=54.5%.
- **Aprendidas (q_action≠0)**: n=28, PnL=-14.23, acierto=39.3%.
- **Contra-tendencia** (SHORT en bull_* o LONG en bear_*): n=3, PnL=-4.84, acierto=33.3%.
- Vetos por comisiones (max_fee_r): **21** entradas omitidas en el log.

### Por régimen (peor primero)
| Régimen | n | PnL | Acierto |
|---|---:|---:|---:|
| transition | 12 | -26.09 | 16.7% |
| bull_normal | 2 | -7.08 | 0.0% |
| volatile_range | 4 | 0.78 | 50.0% |
| bear_volatile | 9 | 1.09 | 44.4% |
| bull_calm | 1 | 1.39 | 100.0% |
| quiet_range | 4 | 5.84 | 50.0% |
| bull_volatile | 7 | 22.52 | 85.7% |

### Por lado / motivo
| Lado | n | PnL | Acierto | | Motivo | n | PnL | Acierto |
|---|---:|---:|---:|---|---|---:|---:|---:|
| SHORT | 20 | -35.7 | 20.0% | | stop_loss | 21 | -75.44 | 0.0% |
| LONG | 19 | 34.15 | 68.4% | | signal_close | 3 | 1.87 | 66.7% |
|  |  |  | % | | take_profit | 15 | 72.02 | 100.0% |

### Últimas operaciones
| Entrada (UTC) | Lado | Régimen | Estado | Entrada | Salida | PnL | Motivo | q_action |
|---|---|---|---:|---:|---:|---:|---|---:|
| 12-19 21:24 | LONG | transition | 41 | 47,250.00 | 47,111.88 | -4.02 | stop_loss | 0.894 |
| 12-20 03:00 | SHORT | bear_volatile | 20 | 46,646.90 | 46,408.03 | 4.00 | take_profit | -0.762 |
| 12-20 03:50 | SHORT | transition | 68 | 46,408.00 | 46,595.89 | -3.74 | stop_loss | -0.436 |
| 12-20 13:10 | LONG | transition | 99 | 47,322.20 | 47,064.87 | -2.06 | stop_loss | 0.265 |
| 12-20 13:15 | LONG | bull_volatile | 99 | 47,081.10 | 47,307.62 | 4.13 | take_profit | 0.024 |
| 12-20 13:35 | LONG | bull_volatile | 98 | 47,299.00 | 47,058.10 | -3.58 | stop_loss | 0.275 |
| 12-20 13:59 | LONG | transition | 21 | 47,057.30 | 46,823.80 | -3.58 | stop_loss | 0.512 |
| 12-20 14:10 | SHORT | bear_volatile | 21 | 46,494.00 | 46,152.74 | 4.49 | take_profit | 0.417 |
| 12-20 15:40 | SHORT | quiet_range | 63 | 46,387.10 | 46,634.60 | -3.54 | stop_loss | -0.644 |
| 12-20 23:10 | SHORT | bear_volatile | 17 | 46,165.60 | 46,393.25 | -3.58 | stop_loss | -0.862 |

## 3. Q-Table viva
- Filas con memoria: 19/100 · celdas no nulas: 29 · ε=0.2056 · episodios=62.
- Filas más marcadas (HOLD, BUY, SELL, CLOSE):
  - estado 22: [0.0, -0.163, -1.06, 0.0]
  - estado 21: [0.0, -0.021, -0.682, 0.0]
  - estado 46: [0.0, -0.309, 0.64, 0.0]
  - estado 20: [0.0, -0.283, -0.529, 0.0]
  - estado 93: [0.0, 0.504, -0.188, 0.0]
  - estado 87: [0.0, 0.362, 0.0, 0.0]
  - estado 10: [0.0, 0.0, 0.358, 0.0]
  - estado 48: [0.0, -0.126, -0.313, 0.0]

## 4. Conjeturas automáticas
- Las operaciones contra el régimen dominante acumulan -4.84 USDT en 3 ops; candidato: `block_countertrend`.
- Hay 21 entradas vetadas por comisiones (max_fee_r=0.35): si el edge bruto es positivo, relajar max_fee_r podría aumentar muestra; se prueba en backtest.
- Peor régimen en vivo: transition (12 ops, -26.09 USDT).

## 5. Backtests (simulador fiel, 45 días 5m)
Criterio de aceptación: mejora de PF y PnL en **train y test** frente al baseline, ≥15 ops en test, y PnL total superior. Todo lo demás se rechaza.

| Variante | n train | PF train | PnL train | n test | PF test | PnL test | DD test | n full | PnL full | Veredicto |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| base | 248 | 0.96 | -20.17 | 127 | 0.65 | -127.51 | 14.73% | 375 | -147.67 | BASE |
| explore_trend | 248 | 0.96 | -20.17 | 127 | 0.65 | -127.51 | 14.73% | 375 | -147.67 | no |
| block_countertrend | 248 | 0.96 | -20.17 | 127 | 0.65 | -127.51 | 14.73% | 375 | -147.67 | no |
| fee_0.35 | 248 | 0.96 | -20.17 | 127 | 0.65 | -127.51 | 14.73% | 375 | -147.67 | no |
| fee_0.50 | 301 | 0.75 | -185.93 | 142 | 0.68 | -116.01 | 12.6% | 443 | -301.95 | no |
| trend+block | 248 | 0.96 | -20.17 | 127 | 0.65 | -127.51 | 14.73% | 375 | -147.67 | no |
| trend+fee0.35 | 248 | 0.96 | -20.17 | 127 | 0.65 | -127.51 | 14.73% | 375 | -147.67 | no |
| block+fee0.35 | 248 | 0.96 | -20.17 | 127 | 0.65 | -127.51 | 14.73% | 375 | -147.67 | no |
| sl_0.85 | 215 | 0.87 | -65.66 | 119 | 0.67 | -109.13 | 12.49% | 334 | -174.78 | no |
| tp_0.85 | 238 | 0.81 | -99.38 | 142 | 0.71 | -97.37 | 10.74% | 380 | -196.75 | no |
| sl_1.15 | 248 | 0.85 | -83.71 | 139 | 0.64 | -128.48 | 13.26% | 387 | -212.19 | no |
| tp_1.15 | 215 | 0.90 | -51.07 | 127 | 0.63 | -137.30 | 14.19% | 342 | -188.37 | no |
| skip_bear_volatile | 109 | 0.74 | -86.96 | 102 | 0.76 | -69.55 | 10.28% | 211 | -156.51 | no |
| skip_bull_volatile | 195 | 0.97 | -15.46 | 123 | 0.68 | -123.24 | 13.86% | 318 | -138.71 | PASA |
| skip_bull_normal | 220 | 1.03 | 13.50 | 118 | 0.61 | -130.67 | 14.21% | 338 | -117.17 | no |
| skip_bad_all | 45 | 0.81 | -33.61 | 56 | 0.83 | -35.30 | 7.07% | 101 | -68.91 | no |

## 6. Cambios y verificación
- Modo: REVIEW-ONLY (bot congelado).
- Config aplicada: {"ai": {"skip_regimes": ["bull_volatile"]}}
- Tests: OK — ['Ran 25 tests in 5.935s', '', 'OK']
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

