# BOT55AI · Revisión diaria 2026-12-22 (00:00 UTC)

## 1. Resumen ejecutivo
- Cuenta: **984.96 USDT** · 50 operaciones cerradas · acierto 44.0% · PF **0.96** · PnL **-3.78 USDT** · DD máx 2.21%.
- Posición abierta: no · régimen transition · estado 77 · ε 0.1946.
- Cambio aplicado: **skip_bull_calm** — no abrir nuevas entradas en bull_calm (negativo en train).
- Backtest: 12959 velas 5m (2026-11-07 → 2026-12-21); corte train/test 2026-12-06T10:20 UTC.

## 2. Operaciones en vivo
- Totales: n=50, ganadas=22, acierto=44.0%, PF=0.96, PnL=-3.78, media=-0.076/op, DD=2.21%.
- **Exploración (q_action=0)**: n=12, PnL=16.91, acierto=58.3%.
- **Aprendidas (q_action≠0)**: n=38, PnL=-20.69, acierto=39.5%.
- **Contra-tendencia** (SHORT en bull_* o LONG en bear_*): n=3, PnL=-4.84, acierto=33.3%.
- Vetos por comisiones (max_fee_r): **34** entradas omitidas en el log.

### Por régimen (peor primero)
| Régimen | n | PnL | Acierto |
|---|---:|---:|---:|
| transition | 14 | -33.51 | 14.3% |
| bull_normal | 2 | -7.08 | 0.0% |
| volatile_range | 7 | -3.77 | 42.9% |
| bull_calm | 1 | 1.39 | 100.0% |
| quiet_range | 4 | 5.84 | 50.0% |
| bear_volatile | 15 | 10.83 | 53.3% |
| bull_volatile | 7 | 22.52 | 85.7% |

### Por lado / motivo
| Lado | n | PnL | Acierto | | Motivo | n | PnL | Acierto |
|---|---:|---:|---:|---|---|---:|---:|---:|
| SHORT | 28 | -33.37 | 28.6% | | stop_loss | 27 | -97.7 | 0.0% |
| LONG | 22 | 29.6 | 63.6% | | signal_close | 3 | 1.87 | 66.7% |
|  |  |  | % | | take_profit | 20 | 92.05 | 100.0% |

### Últimas operaciones
| Entrada (UTC) | Lado | Régimen | Estado | Entrada | Salida | PnL | Motivo | q_action |
|---|---|---|---:|---:|---:|---:|---|---:|
| 12-21 00:55 | SHORT | bear_volatile | 18 | 45,972.70 | 46,149.09 | -3.75 | stop_loss | -0.289 |
| 12-21 02:24 | SHORT | bear_volatile | 21 | 46,073.60 | 45,752.00 | 4.23 | take_profit | 0.000 |
| 12-21 02:45 | SHORT | bear_volatile | 20 | 45,848.90 | 45,518.82 | 4.27 | take_profit | -0.682 |
| 12-21 03:10 | SHORT | transition | 53 | 45,705.20 | 45,919.58 | -3.63 | stop_loss | -0.356 |
| 12-21 11:59 | SHORT | transition | 68 | 45,140.20 | 45,306.87 | -3.79 | stop_loss | 0.085 |
| 12-21 14:25 | SHORT | bear_volatile | 20 | 45,018.90 | 44,678.26 | 4.29 | take_profit | -1.060 |
| 12-21 14:45 | SHORT | bear_volatile | 22 | 44,699.10 | 44,931.08 | -3.55 | stop_loss | -0.529 |
| 12-21 15:45 | LONG | volatile_range | 93 | 45,088.90 | 45,322.30 | 2.99 | take_profit | 0.210 |
| 12-21 16:50 | LONG | volatile_range | 71 | 45,370.10 | 45,216.67 | -3.86 | stop_loss | 0.504 |
| 12-21 17:10 | LONG | volatile_range | 16 | 45,127.40 | 44,943.27 | -3.69 | stop_loss | 0.362 |

## 3. Q-Table viva
- Filas con memoria: 20/100 · celdas no nulas: 30 · ε=0.1946 · episodios=73.
- Filas más marcadas (HOLD, BUY, SELL, CLOSE):
  - estado 20: [0.0, -0.283, -0.759, 0.0]
  - estado 22: [0.0, -0.163, -0.695, 0.0]
  - estado 46: [0.0, -0.309, 0.64, 0.0]
  - estado 21: [0.0, -0.021, -0.606, 0.0]
  - estado 15: [0.0, -0.271, -0.55, 0.0]
  - estado 87: [0.0, 0.362, 0.0, 0.0]
  - estado 10: [0.0, 0.0, 0.358, 0.0]
  - estado 48: [0.0, -0.126, -0.313, 0.0]

## 4. Conjeturas automáticas
- Las operaciones contra el régimen dominante acumulan -4.84 USDT en 3 ops; candidato: `block_countertrend`.
- Hay 34 entradas vetadas por comisiones (max_fee_r=0.35): si el edge bruto es positivo, relajar max_fee_r podría aumentar muestra; se prueba en backtest.
- Peor régimen en vivo: transition (14 ops, -33.51 USDT).

## 5. Backtests (simulador fiel, 45 días 5m)
Criterio de aceptación: mejora de PF y PnL en **train y test** frente al baseline, ≥15 ops en test, y PnL total superior. Todo lo demás se rechaza.

| Variante | n train | PF train | PnL train | n test | PF test | PnL test | DD test | n full | PnL full | Veredicto |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| base | 250 | 0.94 | -35.25 | 135 | 0.71 | -104.85 | 13.8% | 385 | -140.10 | BASE |
| explore_trend | 250 | 0.94 | -35.25 | 135 | 0.71 | -104.85 | 13.8% | 385 | -140.10 | no |
| block_countertrend | 250 | 0.94 | -35.25 | 135 | 0.71 | -104.85 | 13.8% | 385 | -140.10 | no |
| fee_0.35 | 250 | 0.94 | -35.25 | 135 | 0.71 | -104.85 | 13.8% | 385 | -140.10 | no |
| fee_0.50 | 320 | 0.72 | -225.99 | 133 | 0.77 | -69.57 | 8.4% | 453 | -295.55 | no |
| trend+block | 250 | 0.94 | -35.25 | 135 | 0.71 | -104.85 | 13.8% | 385 | -140.10 | no |
| trend+fee0.35 | 250 | 0.94 | -35.25 | 135 | 0.71 | -104.85 | 13.8% | 385 | -140.10 | no |
| block+fee0.35 | 250 | 0.94 | -35.25 | 135 | 0.71 | -104.85 | 13.8% | 385 | -140.10 | no |
| sl_0.85 | 232 | 0.94 | -31.39 | 116 | 0.69 | -95.57 | 13.84% | 348 | -126.97 | no |
| tp_0.85 | 265 | 0.90 | -59.21 | 122 | 0.77 | -70.56 | 8.89% | 387 | -129.77 | no |
| sl_1.15 | 247 | 0.82 | -103.30 | 124 | 0.74 | -73.54 | 9.15% | 371 | -176.83 | no |
| tp_1.15 | 222 | 0.88 | -63.08 | 116 | 0.80 | -61.20 | 8.52% | 338 | -124.28 | no |
| skip_bear_volatile | 114 | 0.70 | -105.79 | 97 | 0.95 | -11.42 | 5.8% | 211 | -117.21 | no |
| skip_bull_volatile | 215 | 0.77 | -123.67 | 110 | 0.78 | -65.01 | 8.48% | 325 | -188.67 | no |
| skip_transition | 247 | 0.96 | -21.43 | 131 | 0.79 | -73.39 | 8.94% | 378 | -94.82 | PASA |
| skip_bull_calm | 244 | 1.01 | 6.06 | 118 | 0.87 | -36.36 | 6.96% | 362 | -30.31 | PASA |
| skip_bad_all | 66 | 0.68 | -85.92 | 76 | 0.82 | -47.63 | 7.05% | 142 | -133.55 | no |

## 6. Cambios y verificación
- Modo: REVIEW-ONLY (bot congelado).
- Config aplicada: {"ai": {"skip_regimes": ["bull_calm"]}}
- Tests: OK — ['Ran 25 tests in 5.227s', '', 'OK']
- Git: commit local OK · push OK 
- Reinicio: omitido (review-only)

## 7. Próximos pasos / hipótesis a vigilar
- Seguir comparando cada día el forward con el backtest; si el PF forward cae por debajo de 0.85 durante 3 revisiones seguidas, replantear la exploración y el sizing.
- Revisar mañana si las operaciones contra-tendencia o exploratorias cambian tras el ajuste.

