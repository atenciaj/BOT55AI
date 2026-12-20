# BOT55AI · Revisión diaria 2026-12-20 (00:00 UTC)

## 1. Resumen ejecutivo
- Cuenta: **994.64 USDT** · 30 operaciones cerradas · acierto 46.7% · PF **1.10** · PnL **5.91 USDT** · DD máx 2.21%.
- Posición abierta: no · régimen quiet_range · estado 52 · ε 0.2151.
- Cambios: **ninguno** (ninguna variante superó al baseline en train y test).
- Backtest: 12959 velas 5m (2026-11-05 → 2026-12-19); corte train/test 2026-12-04T10:20 UTC.

## 2. Operaciones en vivo
- Totales: n=30, ganadas=14, acierto=46.7%, PF=1.10, PnL=5.91, media=0.197/op, DD=2.21%.
- **Exploración (q_action=0)**: n=11, PnL=12.68, acierto=54.5%.
- **Aprendidas (q_action≠0)**: n=19, PnL=-6.78, acierto=42.1%.
- **Contra-tendencia** (SHORT en bull_* o LONG en bear_*): n=3, PnL=-4.84, acierto=33.3%.
- Vetos por comisiones (max_fee_r): **266** entradas omitidas en el log.

### Por régimen (peor primero)
| Régimen | n | PnL | Acierto |
|---|---:|---:|---:|
| transition | 9 | -16.72 | 22.2% |
| bull_normal | 2 | -7.08 | 0.0% |
| bear_volatile | 6 | -3.83 | 33.3% |
| volatile_range | 4 | 0.78 | 50.0% |
| bull_calm | 1 | 1.39 | 100.0% |
| quiet_range | 3 | 9.39 | 66.7% |
| bull_volatile | 5 | 21.97 | 100.0% |

### Por lado / motivo
| Lado | n | PnL | Acierto | | Motivo | n | PnL | Acierto |
|---|---:|---:|---:|---|---|---:|---:|---:|
| SHORT | 15 | -33.34 | 13.3% | | stop_loss | 15 | -55.36 | 0.0% |
| LONG | 15 | 39.24 | 80.0% | | signal_close | 3 | 1.87 | 66.7% |
|  |  |  | % | | take_profit | 12 | 59.4 | 100.0% |

### Últimas operaciones
| Entrada (UTC) | Lado | Régimen | Estado | Entrada | Salida | PnL | Motivo | q_action |
|---|---|---|---:|---:|---:|---:|---|---:|
| 12-18 13:25 | SHORT | bear_volatile | 22 | 44,005.60 | 44,174.55 | -3.70 | stop_loss | 0.000 |
| 12-18 14:25 | SHORT | transition | 73 | 44,180.30 | 44,369.45 | -3.61 | stop_loss | -0.399 |
| 12-18 15:00 | LONG | bull_volatile | 98 | 44,745.90 | 45,318.80 | 4.48 | take_profit | -0.285 |
| 12-18 15:30 | LONG | bull_volatile | 99 | 45,100.50 | 45,696.32 | 4.51 | take_profit | 0.008 |
| 12-18 16:35 | LONG | quiet_range | 89 | 45,489.10 | 46,111.47 | 4.54 | take_profit | 0.273 |
| 12-18 22:35 | LONG | quiet_range | 89 | 45,691.40 | 46,002.58 | 8.40 | take_profit | 0.000 |
| 12-19 01:05 | LONG | bull_volatile | 99 | 46,288.40 | 46,693.85 | 4.40 | take_profit | 0.702 |
| 12-19 01:30 | LONG | transition | 83 | 46,788.30 | 47,276.39 | 4.51 | take_profit | 0.000 |
| 12-19 18:20 | SHORT | transition | 47 | 46,693.00 | 46,864.78 | -3.83 | stop_loss | -0.521 |
| 12-19 21:24 | LONG | transition | 41 | 47,250.00 | 47,111.88 | -4.02 | stop_loss | 0.894 |

## 3. Q-Table viva
- Filas con memoria: 19/100 · celdas no nulas: 29 · ε=0.2151 · episodios=53.
- Filas más marcadas (HOLD, BUY, SELL, CLOSE):
  - estado 21: [0.0, -0.021, -0.762, 0.0]
  - estado 22: [0.0, -0.163, -0.644, 0.0]
  - estado 20: [0.0, -0.283, -0.529, 0.0]
  - estado 98: [0.0, 0.512, -0.158, 0.0]
  - estado 93: [0.0, 0.504, -0.188, 0.0]
  - estado 46: [0.0, -0.309, 0.417, 0.0]
  - estado 87: [0.0, 0.362, 0.0, 0.0]
  - estado 10: [0.0, 0.0, 0.358, 0.0]

## 4. Conjeturas automáticas
- Las operaciones contra el régimen dominante acumulan -4.84 USDT en 3 ops; candidato: `block_countertrend`.
- Hay 266 entradas vetadas por comisiones (max_fee_r=0.35): si el edge bruto es positivo, relajar max_fee_r podría aumentar muestra; se prueba en backtest.
- Peor régimen en vivo: transition (9 ops, -16.72 USDT).

## 5. Backtests (simulador fiel, 45 días 5m)
Criterio de aceptación: mejora de PF y PnL en **train y test** frente al baseline, ≥15 ops en test, y PnL total superior. Todo lo demás se rechaza.

| Variante | n train | PF train | PnL train | n test | PF test | PnL test | DD test | n full | PnL full | Veredicto |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| base | 220 | 0.92 | -42.79 | 152 | 0.88 | -46.98 | 11.51% | 372 | -89.77 | BASE |
| explore_trend | 220 | 0.92 | -42.79 | 152 | 0.88 | -46.98 | 11.51% | 372 | -89.77 | no |
| block_countertrend | 220 | 0.92 | -42.79 | 152 | 0.88 | -46.98 | 11.51% | 372 | -89.77 | no |
| fee_0.35 | 220 | 0.92 | -42.79 | 152 | 0.88 | -46.98 | 11.51% | 372 | -89.77 | no |
| fee_0.50 | 303 | 0.67 | -267.17 | 141 | 0.68 | -98.38 | 12.35% | 444 | -365.55 | no |
| trend+block | 220 | 0.92 | -42.79 | 152 | 0.88 | -46.98 | 11.51% | 372 | -89.77 | no |
| trend+fee0.35 | 220 | 0.92 | -42.79 | 152 | 0.88 | -46.98 | 11.51% | 372 | -89.77 | no |
| block+fee0.35 | 220 | 0.92 | -42.79 | 152 | 0.88 | -46.98 | 11.51% | 372 | -89.77 | no |
| sl_0.85 | 210 | 0.87 | -64.96 | 142 | 0.92 | -27.84 | 7.12% | 352 | -92.81 | no |
| tp_0.85 | 238 | 0.83 | -87.57 | 159 | 0.88 | -45.00 | 7.83% | 397 | -132.57 | no |
| sl_1.15 | 234 | 0.93 | -38.71 | 144 | 0.88 | -45.01 | 8.43% | 378 | -83.73 | no |
| tp_1.15 | 190 | 0.75 | -117.50 | 140 | 0.95 | -17.96 | 5.12% | 330 | -135.47 | no |
| skip_bear_volatile | 106 | 0.76 | -77.58 | 110 | 0.73 | -91.02 | 10.95% | 216 | -168.60 | no |
| skip_bear_normal | 222 | 0.93 | -34.46 | 137 | 0.78 | -78.38 | 8.57% | 359 | -112.85 | no |
| skip_bull_volatile | 191 | 0.88 | -55.96 | 129 | 0.79 | -80.94 | 11.57% | 320 | -136.90 | no |
| skip_transition | 207 | 0.88 | -57.58 | 128 | 0.78 | -73.38 | 11.31% | 335 | -130.96 | no |
| skip_bear_calm | 215 | 0.93 | -32.82 | 139 | 0.63 | -143.61 | 16.57% | 354 | -176.43 | no |
| skip_bad_all | 22 | 0.57 | -41.94 | 64 | 0.85 | -34.16 | 6.68% | 86 | -76.10 | no |

## 6. Cambios y verificación
- Modo: REAL.
- Config aplicada: {}
- Tests: OK — ['Ran 25 tests in 5.418s', '', 'OK']
- Git: sin commit · push NO 
- Reinicio: pendiente

## 7. Próximos pasos / hipótesis a vigilar
- Seguir comparando cada día el forward con el backtest; si el PF forward cae por debajo de 0.85 durante 3 revisiones seguidas, replantear la exploración y el sizing.
- Revisar mañana si las operaciones contra-tendencia o exploratorias cambian tras el ajuste.

