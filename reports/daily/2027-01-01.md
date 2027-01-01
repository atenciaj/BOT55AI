# BOT55AI · Revisión diaria 2027-01-01 (00:00 UTC)

## 1. Resumen ejecutivo
- Cuenta: **959.60 USDT** · 116 operaciones cerradas · acierto 42.2% · PF **0.88** · PnL **-29.14 USDT** · DD máx 4.93%.
- Posición abierta: no · régimen transition · estado 37 · ε 0.1398.
- Cambio aplicado: **skip_bear_volatile** — no abrir nuevas entradas en bear_volatile (negativo en train).
- Backtest: 12959 velas 5m (2026-11-17 → 2026-12-31); corte train/test 2026-12-16T10:20 UTC.

## 2. Operaciones en vivo
- Totales: n=116, ganadas=49, acierto=42.2%, PF=0.88, PnL=-29.14, media=-0.251/op, DD=4.93%.
- **Exploración (q_action=0)**: n=19, PnL=2.80, acierto=47.4%.
- **Aprendidas (q_action≠0)**: n=97, PnL=-31.94, acierto=41.2%.
- **Contra-tendencia** (SHORT en bull_* o LONG en bear_*): n=3, PnL=-4.84, acierto=33.3%.
- Vetos por comisiones (max_fee_r): **93** entradas omitidas en el log.

### Por régimen (peor primero)
| Régimen | n | PnL | Acierto |
|---|---:|---:|---:|
| transition | 30 | -78.71 | 13.3% |
| bull_normal | 8 | -14.54 | 25.0% |
| volatile_range | 12 | -11.75 | 33.3% |
| quiet_range | 7 | -4.57 | 28.6% |
| bear_calm | 2 | -2.51 | 50.0% |
| bull_calm | 1 | 1.39 | 100.0% |
| bear_normal | 2 | 4.37 | 50.0% |
| bear_volatile | 24 | 36.93 | 62.5% |
| bull_volatile | 30 | 40.25 | 63.3% |

### Por lado / motivo
| Lado | n | PnL | Acierto | | Motivo | n | PnL | Acierto |
|---|---:|---:|---:|---|---|---:|---:|---:|
| SHORT | 48 | -31.98 | 35.4% | | stop_loss | 66 | -245.79 | 0.0% |
| LONG | 68 | 2.84 | 47.1% | | signal_close | 3 | 1.87 | 66.7% |
|  |  |  | % | | take_profit | 47 | 214.78 | 100.0% |

### Últimas operaciones
| Entrada (UTC) | Lado | Régimen | Estado | Entrada | Salida | PnL | Motivo | q_action |
|---|---|---|---:|---:|---:|---:|---|---:|
| 12-30 03:00 | LONG | volatile_range | 46 | 48,211.30 | 47,945.10 | -1.98 | stop_loss | 0.283 |
| 12-30 06:24 | LONG | bull_volatile | 92 | 48,760.70 | 48,563.06 | -3.58 | stop_loss | -1.546 |
| 12-30 15:14 | LONG | volatile_range | 41 | 48,916.80 | 48,603.95 | -1.93 | stop_loss | 0.256 |
| 12-30 21:55 | LONG | bull_volatile | 99 | 48,816.80 | 49,158.29 | 4.08 | take_profit | 0.003 |
| 12-30 23:19 | LONG | bull_volatile | 99 | 49,783.70 | 50,209.13 | 4.22 | take_profit | 0.256 |
| 12-31 00:59 | LONG | bull_volatile | 99 | 51,026.70 | 51,620.91 | 4.39 | take_profit | -0.601 |
| 12-31 01:24 | LONG | bull_volatile | 97 | 51,508.80 | 51,124.81 | -3.28 | stop_loss | -1.675 |
| 12-31 01:35 | LONG | quiet_range | 10 | 51,051.70 | 50,660.65 | -3.26 | stop_loss | 0.022 |
| 12-31 16:15 | SHORT | bear_volatile | 20 | 49,535.00 | 48,954.95 | 4.39 | take_profit | -1.315 |
| 12-31 17:34 | SHORT | quiet_range | 53 | 49,139.20 | 49,413.68 | -3.41 | stop_loss | -0.160 |

## 3. Q-Table viva
- Filas con memoria: 27/100 · celdas no nulas: 37 · ε=0.1398 · episodios=139.
- Filas más marcadas (HOLD, BUY, SELL, CLOSE):
  - estado 98: [0.0, -1.779, -0.158, 0.0]
  - estado 20: [0.0, -0.283, -0.922, 0.0]
  - estado 22: [0.0, -0.163, -0.695, 0.0]
  - estado 87: [0.0, 0.686, 0.0, 0.0]
  - estado 18: [0.0, 0.0, 0.683, 0.0]
  - estado 15: [0.0, -0.271, -0.55, 0.0]
  - estado 94: [0.0, -0.545, 0.0, 0.0]
  - estado 93: [0.0, 0.487, -0.188, 0.0]

## 4. Conjeturas automáticas
- Las operaciones contra el régimen dominante acumulan -4.84 USDT en 3 ops; candidato: `block_countertrend`.
- Hay 93 entradas vetadas por comisiones (max_fee_r=0.35): si el edge bruto es positivo, relajar max_fee_r podría aumentar muestra; se prueba en backtest.
- Peor régimen en vivo: transition (30 ops, -78.71 USDT).

## 5. Backtests (simulador fiel, 45 días 5m)
Criterio de aceptación: mejora de PF y PnL en **train y test** frente al baseline, ≥15 ops en test, y PnL total superior. Todo lo demás se rechaza.

| Variante | n train | PF train | PnL train | n test | PF test | PnL test | DD test | n full | PnL full | Veredicto |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| base | 286 | 0.83 | -125.21 | 99 | 0.90 | -19.70 | 5.16% | 385 | -144.90 | BASE |
| explore_trend | 286 | 0.83 | -125.21 | 99 | 0.90 | -19.70 | 5.16% | 385 | -144.90 | no |
| block_countertrend | 286 | 0.83 | -125.21 | 99 | 0.90 | -19.70 | 5.16% | 385 | -144.90 | no |
| fee_0.35 | 286 | 0.83 | -125.21 | 99 | 0.90 | -19.70 | 5.16% | 385 | -144.90 | no |
| fee_0.50 | 370 | 0.87 | -133.61 | 119 | 0.59 | -128.88 | 15.45% | 489 | -262.49 | no |
| trend+block | 286 | 0.83 | -125.21 | 99 | 0.90 | -19.70 | 5.16% | 385 | -144.90 | no |
| trend+fee0.35 | 286 | 0.83 | -125.21 | 99 | 0.90 | -19.70 | 5.16% | 385 | -144.90 | no |
| block+fee0.35 | 286 | 0.83 | -125.21 | 99 | 0.90 | -19.70 | 5.16% | 385 | -144.90 | no |
| sl_0.85 | 281 | 0.82 | -138.09 | 87 | 0.92 | -13.86 | 5.67% | 368 | -151.95 | no |
| tp_0.85 | 300 | 0.84 | -109.34 | 111 | 0.95 | -10.55 | 5.05% | 411 | -119.89 | PASA |
| sl_1.15 | 289 | 0.83 | -117.15 | 96 | 0.75 | -52.82 | 7.2% | 385 | -169.96 | no |
| tp_1.15 | 258 | 0.81 | -132.94 | 90 | 0.77 | -45.17 | 7.14% | 348 | -178.11 | no |
| skip_bull_volatile | 238 | 0.80 | -128.71 | 74 | 0.98 | -3.88 | 8.02% | 312 | -132.58 | no |
| skip_bear_volatile | 190 | 0.92 | -47.86 | 72 | 1.19 | 28.59 | 2.66% | 262 | -19.27 | PASA |
| skip_transition | 282 | 0.83 | -121.70 | 96 | 0.78 | -43.20 | 8.43% | 378 | -164.91 | no |
| skip_bull_calm | 265 | 0.82 | -120.75 | 96 | 0.93 | -14.46 | 4.33% | 361 | -135.20 | no |
| skip_bear_normal | 260 | 0.91 | -59.23 | 109 | 0.86 | -30.94 | 7.36% | 369 | -90.16 | no |
| skip_bull_normal | 257 | 0.80 | -126.27 | 94 | 0.87 | -22.70 | 3.61% | 351 | -148.98 | no |
| skip_volatile_range | 281 | 0.79 | -151.46 | 96 | 0.99 | -1.96 | 3.96% | 377 | -153.42 | no |
| skip_bear_calm | 260 | 0.84 | -106.57 | 98 | 1.06 | 10.28 | 4.67% | 358 | -96.30 | PASA |
| skip_bad_all | 0 | — | 0.00 | 0 | — | 0.00 | 0.0% | 0 | 0.00 | no |

## 6. Cambios y verificación
- Modo: REVIEW-ONLY (bot congelado).
- Config aplicada: {"ai": {"skip_regimes": ["bear_volatile"]}}
- Tests: OK — ['Ran 25 tests in 3.933s', '', 'OK']
- Git: commit local OK · push OK 
- Reinicio: omitido (review-only)

## 7. Próximos pasos / hipótesis a vigilar
- Seguir comparando cada día el forward con el backtest; si el PF forward cae por debajo de 0.85 durante 3 revisiones seguidas, replantear la exploración y el sizing.
- Revisar mañana si las operaciones contra-tendencia o exploratorias cambian tras el ajuste.

