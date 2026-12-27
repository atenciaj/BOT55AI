# BOT55AI · Revisión diaria 2026-12-27 (00:00 UTC)

## 1. Resumen ejecutivo
- Cuenta: **969.85 USDT** · 85 operaciones cerradas · acierto 42.4% · PF **0.90** · PnL **-18.89 USDT** · DD máx 4.69%.
- Posición abierta: no · régimen quiet_range · estado 43 · ε 0.1633.
- Cambio aplicado: **skip_bear_calm** — no abrir nuevas entradas en bear_calm (negativo en train).
- Backtest: 12959 velas 5m (2026-11-12 → 2026-12-26); corte train/test 2026-12-11T10:20 UTC.

## 2. Operaciones en vivo
- Totales: n=85, ganadas=36, acierto=42.4%, PF=0.90, PnL=-18.89, media=-0.222/op, DD=4.69%.
- **Exploración (q_action=0)**: n=19, PnL=2.80, acierto=47.4%.
- **Aprendidas (q_action≠0)**: n=66, PnL=-21.69, acierto=40.9%.
- **Contra-tendencia** (SHORT en bull_* o LONG en bear_*): n=3, PnL=-4.84, acierto=33.3%.
- Vetos por comisiones (max_fee_r): **96** entradas omitidas en el log.

### Por régimen (peor primero)
| Régimen | n | PnL | Acierto |
|---|---:|---:|---:|
| transition | 24 | -63.18 | 12.5% |
| bull_normal | 8 | -14.54 | 25.0% |
| volatile_range | 8 | -7.31 | 37.5% |
| bear_calm | 1 | -6.48 | 0.0% |
| bull_calm | 1 | 1.39 | 100.0% |
| quiet_range | 4 | 5.84 | 50.0% |
| bear_normal | 1 | 7.99 | 100.0% |
| bear_volatile | 18 | 19.88 | 55.6% |
| bull_volatile | 20 | 37.5 | 70.0% |

### Por lado / motivo
| Lado | n | PnL | Acierto | | Motivo | n | PnL | Acierto |
|---|---:|---:|---:|---|---|---:|---:|---:|
| SHORT | 38 | -42.3 | 28.9% | | stop_loss | 48 | -182.34 | 0.0% |
| LONG | 47 | 23.41 | 53.2% | | signal_close | 3 | 1.87 | 66.7% |
|  |  |  | % | | take_profit | 34 | 161.57 | 100.0% |

### Últimas operaciones
| Entrada (UTC) | Lado | Régimen | Estado | Entrada | Salida | PnL | Motivo | q_action |
|---|---|---|---:|---:|---:|---:|---|---:|
| 12-25 09:34 | LONG | bull_volatile | 99 | 50,102.20 | 50,437.76 | 4.12 | take_profit | 0.252 |
| 12-25 10:15 | LONG | bull_volatile | 91 | 50,383.80 | 50,136.94 | -3.52 | stop_loss | -0.854 |
| 12-25 11:10 | LONG | volatile_range | 16 | 50,162.00 | 49,927.77 | -3.53 | stop_loss | 0.000 |
| 12-25 13:20 | SHORT | bear_volatile | 21 | 49,521.30 | 49,776.59 | -3.46 | stop_loss | -0.966 |
| 12-25 14:15 | SHORT | bear_normal | 16 | 49,804.70 | 49,512.43 | 7.99 | take_profit | 0.000 |
| 12-25 14:39 | SHORT | bear_volatile | 20 | 49,487.40 | 49,183.24 | 8.14 | take_profit | -0.530 |
| 12-25 15:39 | SHORT | bear_calm | 7 | 49,282.90 | 49,435.60 | -6.48 | stop_loss | 0.000 |
| 12-25 22:00 | LONG | bull_volatile | 99 | 49,794.90 | 50,129.16 | 4.14 | take_profit | 0.480 |
| 12-25 22:30 | LONG | transition | 40 | 49,802.60 | 49,533.65 | -3.47 | stop_loss | 0.869 |
| 12-26 04:14 | SHORT | transition | 53 | 48,919.80 | 49,156.90 | -3.52 | stop_loss | -1.149 |

## 3. Q-Table viva
- Filas con memoria: 27/100 · celdas no nulas: 37 · ε=0.1633 · episodios=108.
- Filas más marcadas (HOLD, BUY, SELL, CLOSE):
  - estado 20: [0.0, -0.283, -1.315, 0.0]
  - estado 98: [0.0, -1.05, -0.158, 0.0]
  - estado 22: [0.0, -0.163, -0.695, 0.0]
  - estado 87: [0.0, 0.686, 0.0, 0.0]
  - estado 93: [0.0, 0.686, -0.188, 0.0]
  - estado 21: [0.0, -0.021, -0.606, 0.0]
  - estado 99: [0.0, -0.601, -0.279, 0.0]
  - estado 15: [0.0, -0.271, -0.55, 0.0]

## 4. Conjeturas automáticas
- Las operaciones contra el régimen dominante acumulan -4.84 USDT en 3 ops; candidato: `block_countertrend`.
- Hay 96 entradas vetadas por comisiones (max_fee_r=0.35): si el edge bruto es positivo, relajar max_fee_r podría aumentar muestra; se prueba en backtest.
- Peor régimen en vivo: transition (24 ops, -63.18 USDT).

## 5. Backtests (simulador fiel, 45 días 5m)
Criterio de aceptación: mejora de PF y PnL en **train y test** frente al baseline, ≥15 ops en test, y PnL total superior. Todo lo demás se rechaza.

| Variante | n train | PF train | PnL train | n test | PF test | PnL test | DD test | n full | PnL full | Veredicto |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| base | 285 | 0.89 | -81.80 | 100 | 0.78 | -50.27 | 5.38% | 385 | -132.07 | BASE |
| explore_trend | 285 | 0.89 | -81.80 | 100 | 0.78 | -50.27 | 5.38% | 385 | -132.07 | no |
| block_countertrend | 285 | 0.89 | -81.80 | 100 | 0.78 | -50.27 | 5.38% | 385 | -132.07 | no |
| fee_0.35 | 285 | 0.89 | -81.80 | 100 | 0.78 | -50.27 | 5.38% | 385 | -132.07 | no |
| fee_0.50 | 346 | 0.72 | -258.76 | 138 | 0.71 | -88.65 | 9.41% | 484 | -347.41 | no |
| trend+block | 285 | 0.89 | -81.80 | 100 | 0.78 | -50.27 | 5.38% | 385 | -132.07 | no |
| trend+fee0.35 | 285 | 0.89 | -81.80 | 100 | 0.78 | -50.27 | 5.38% | 385 | -132.07 | no |
| block+fee0.35 | 285 | 0.89 | -81.80 | 100 | 0.78 | -50.27 | 5.38% | 385 | -132.07 | no |
| sl_0.85 | 281 | 0.83 | -128.76 | 104 | 0.79 | -49.70 | 8.86% | 385 | -178.46 | no |
| tp_0.85 | 313 | 0.88 | -85.87 | 100 | 0.98 | -4.72 | 4.34% | 413 | -90.59 | no |
| sl_1.15 | 307 | 0.85 | -115.29 | 107 | 0.77 | -56.12 | 7.0% | 414 | -171.41 | no |
| tp_1.15 | 256 | 0.88 | -78.38 | 100 | 0.72 | -70.91 | 8.93% | 356 | -149.29 | no |
| skip_bear_normal | 262 | 0.85 | -97.45 | 96 | 0.80 | -40.22 | 5.08% | 358 | -137.66 | no |
| skip_bull_volatile | 245 | 0.76 | -164.20 | 87 | 0.79 | -42.45 | 6.43% | 332 | -206.65 | no |
| skip_volatile_range | 282 | 0.86 | -101.91 | 101 | 0.92 | -17.59 | 3.78% | 383 | -119.50 | no |
| skip_transition | 282 | 0.90 | -67.98 | 98 | 0.67 | -78.76 | 10.06% | 380 | -146.74 | no |
| skip_bull_normal | 277 | 0.93 | -45.77 | 94 | 0.73 | -58.78 | 7.06% | 371 | -104.55 | no |
| skip_bull_calm | 282 | 0.87 | -88.51 | 92 | 0.71 | -62.52 | 7.22% | 374 | -151.03 | no |
| skip_bear_calm | 281 | 0.97 | -18.19 | 114 | 1.08 | 20.66 | 6.49% | 395 | 2.46 | PASA |
| skip_bad_all | 151 | 1.05 | 14.53 | 60 | 0.37 | -101.47 | 10.6% | 211 | -86.94 | no |

## 6. Cambios y verificación
- Modo: REVIEW-ONLY (bot congelado).
- Config aplicada: {"ai": {"skip_regimes": ["bear_calm"]}}
- Tests: OK — ['Ran 25 tests in 4.989s', '', 'OK']
- Git: commit local OK · push OK 
- Reinicio: omitido (review-only)

## 7. Próximos pasos / hipótesis a vigilar
- Seguir comparando cada día el forward con el backtest; si el PF forward cae por debajo de 0.85 durante 3 revisiones seguidas, replantear la exploración y el sizing.
- Revisar mañana si las operaciones contra-tendencia o exploratorias cambian tras el ajuste.

