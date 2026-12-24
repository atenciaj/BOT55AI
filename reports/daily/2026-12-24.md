# BOT55AI · Revisión diaria 2026-12-24 (00:00 UTC)

## 1. Resumen ejecutivo
- Cuenta: **962.28 USDT** · 58 operaciones cerradas · acierto 39.7% · PF **0.79** · PnL **-26.46 USDT** · DD máx 3.97%.
- Posición abierta: no · régimen quiet_range · estado 52 · ε 0.1869.
- Cambio aplicado: **tp_1.15** — multiplicar todos los objetivos por 1.15.
- Backtest: 12959 velas 5m (2026-11-09 → 2026-12-23); corte train/test 2026-12-08T10:20 UTC.

## 2. Operaciones en vivo
- Totales: n=58, ganadas=23, acierto=39.7%, PF=0.79, PnL=-26.46, media=-0.456/op, DD=3.97%.
- **Exploración (q_action=0)**: n=13, PnL=13.27, acierto=53.8%.
- **Aprendidas (q_action≠0)**: n=45, PnL=-39.73, acierto=35.6%.
- **Contra-tendencia** (SHORT en bull_* o LONG en bear_*): n=3, PnL=-4.84, acierto=33.3%.
- Vetos por comisiones (max_fee_r): **52** entradas omitidas en el log.

### Por régimen (peor primero)
| Régimen | n | PnL | Acierto |
|---|---:|---:|---:|
| transition | 18 | -49.71 | 11.1% |
| bull_normal | 4 | -14.38 | 0.0% |
| volatile_range | 7 | -3.77 | 42.9% |
| bull_calm | 1 | 1.39 | 100.0% |
| quiet_range | 4 | 5.84 | 50.0% |
| bear_volatile | 15 | 10.83 | 53.3% |
| bull_volatile | 9 | 23.34 | 77.8% |

### Por lado / motivo
| Lado | n | PnL | Acierto | | Motivo | n | PnL | Acierto |
|---|---:|---:|---:|---|---|---:|---:|---:|
| SHORT | 31 | -45.98 | 25.8% | | stop_loss | 34 | -124.62 | 0.0% |
| LONG | 27 | 19.52 | 55.6% | | signal_close | 3 | 1.87 | 66.7% |
|  |  |  | % | | take_profit | 21 | 96.28 | 100.0% |

### Últimas operaciones
| Entrada (UTC) | Lado | Régimen | Estado | Entrada | Salida | PnL | Motivo | q_action |
|---|---|---|---:|---:|---:|---:|---|---:|
| 12-21 16:50 | LONG | volatile_range | 71 | 45,370.10 | 45,216.67 | -3.86 | stop_loss | 0.504 |
| 12-21 17:10 | LONG | volatile_range | 16 | 45,127.40 | 44,943.27 | -3.69 | stop_loss | 0.362 |
| 12-22 02:45 | LONG | bull_volatile | 98 | 45,530.80 | 45,854.02 | 4.23 | take_profit | -0.036 |
| 12-22 03:55 | LONG | bull_normal | 91 | 45,783.10 | 45,588.44 | -3.66 | stop_loss | 0.177 |
| 12-22 06:05 | SHORT | transition | 33 | 44,767.30 | 44,983.17 | -3.57 | stop_loss | -0.759 |
| 12-22 08:45 | LONG | bull_normal | 92 | 45,488.90 | 45,296.07 | -3.64 | stop_loss | 0.000 |
| 12-22 15:55 | LONG | transition | 46 | 45,496.80 | 45,295.52 | -3.60 | stop_loss | -0.128 |
| 12-22 16:15 | SHORT | transition | 46 | 45,244.10 | 45,386.57 | -4.50 | stop_loss | 0.640 |
| 12-22 16:30 | SHORT | transition | 97 | 45,302.60 | 45,437.40 | -4.54 | stop_loss | 0.258 |
| 12-22 20:30 | LONG | bull_volatile | 99 | 46,587.60 | 46,322.64 | -3.40 | stop_loss | 0.225 |

## 3. Q-Table viva
- Filas con memoria: 21/100 · celdas no nulas: 31 · ε=0.1869 · episodios=81.
- Filas más marcadas (HOLD, BUY, SELL, CLOSE):
  - estado 20: [0.0, -0.283, -0.966, 0.0]
  - estado 22: [0.0, -0.163, -0.695, 0.0]
  - estado 21: [0.0, -0.021, -0.606, 0.0]
  - estado 15: [0.0, -0.271, -0.55, 0.0]
  - estado 98: [0.0, -0.4, -0.158, 0.0]
  - estado 87: [0.0, 0.362, 0.0, 0.0]
  - estado 10: [0.0, 0.0, 0.358, 0.0]
  - estado 48: [0.0, -0.126, -0.313, 0.0]

## 4. Conjeturas automáticas
- Las operaciones contra el régimen dominante acumulan -4.84 USDT en 3 ops; candidato: `block_countertrend`.
- Hay 52 entradas vetadas por comisiones (max_fee_r=0.35): si el edge bruto es positivo, relajar max_fee_r podría aumentar muestra; se prueba en backtest.
- Peor régimen en vivo: transition (18 ops, -49.71 USDT).

## 5. Backtests (simulador fiel, 45 días 5m)
Criterio de aceptación: mejora de PF y PnL en **train y test** frente al baseline, ≥15 ops en test, y PnL total superior. Todo lo demás se rechaza.

| Variante | n train | PF train | PnL train | n test | PF test | PnL test | DD test | n full | PnL full | Veredicto |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| base | 270 | 0.79 | -138.18 | 114 | 0.75 | -62.39 | 7.62% | 384 | -200.57 | BASE |
| explore_trend | 270 | 0.79 | -138.18 | 114 | 0.75 | -62.39 | 7.62% | 384 | -200.57 | no |
| block_countertrend | 270 | 0.79 | -138.18 | 114 | 0.75 | -62.39 | 7.62% | 384 | -200.57 | no |
| fee_0.35 | 270 | 0.79 | -138.18 | 114 | 0.75 | -62.39 | 7.62% | 384 | -200.57 | no |
| fee_0.50 | 334 | 0.67 | -294.59 | 113 | 0.66 | -88.04 | 12.44% | 447 | -382.62 | no |
| trend+block | 270 | 0.79 | -138.18 | 114 | 0.75 | -62.39 | 7.62% | 384 | -200.57 | no |
| trend+fee0.35 | 270 | 0.79 | -138.18 | 114 | 0.75 | -62.39 | 7.62% | 384 | -200.57 | no |
| block+fee0.35 | 270 | 0.79 | -138.18 | 114 | 0.75 | -62.39 | 7.62% | 384 | -200.57 | no |
| sl_0.85 | 247 | 0.78 | -145.74 | 111 | 0.79 | -53.48 | 6.55% | 358 | -199.22 | no |
| tp_0.85 | 295 | 0.83 | -112.95 | 102 | 0.77 | -52.74 | 7.0% | 397 | -165.68 | PASA |
| sl_1.15 | 274 | 0.81 | -123.69 | 124 | 0.88 | -33.95 | 6.03% | 398 | -157.64 | PASA |
| tp_1.15 | 239 | 0.89 | -69.72 | 117 | 0.96 | -10.24 | 5.73% | 356 | -79.96 | PASA |
| skip_bull_volatile | 232 | 0.77 | -144.38 | 89 | 0.56 | -100.75 | 11.36% | 321 | -245.14 | no |
| skip_bear_normal | 249 | 0.85 | -90.02 | 95 | 0.93 | -13.80 | 3.39% | 344 | -103.82 | PASA |
| skip_volatile_range | 262 | 0.77 | -146.63 | 109 | 0.68 | -81.61 | 9.1% | 371 | -228.24 | no |
| skip_bull_normal | 261 | 0.97 | -17.21 | 99 | 0.83 | -38.32 | 4.88% | 360 | -55.53 | PASA |
| skip_bull_calm | 267 | 0.83 | -105.49 | 112 | 0.82 | -43.91 | 5.86% | 379 | -149.39 | PASA |
| skip_bear_calm | 257 | 0.86 | -83.02 | 105 | 0.53 | -122.25 | 12.3% | 362 | -205.27 | no |
| skip_quiet_range | 260 | 0.88 | -77.11 | 118 | 0.84 | -44.08 | 7.17% | 378 | -121.19 | PASA |
| skip_bad_all | 158 | 1.04 | 13.15 | 68 | 0.50 | -85.01 | 9.29% | 226 | -71.85 | no |

## 6. Cambios y verificación
- Modo: REVIEW-ONLY (bot congelado).
- Config aplicada: {"ai": {"tp_scale": 1.15}}
- Tests: OK — ['Ran 25 tests in 4.532s', '', 'OK']
- Git: commit local OK · push OK 
- Reinicio: omitido (review-only)

## 7. Próximos pasos / hipótesis a vigilar
- Seguir comparando cada día el forward con el backtest; si el PF forward cae por debajo de 0.85 durante 3 revisiones seguidas, replantear la exploración y el sizing.
- Revisar mañana si las operaciones contra-tendencia o exploratorias cambian tras el ajuste.

