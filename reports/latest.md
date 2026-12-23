# BOT55AI · Revisión diaria 2026-12-23 (00:00 UTC)

## 1. Resumen ejecutivo
- Cuenta: **962.28 USDT** · 58 operaciones cerradas · acierto 39.7% · PF **0.79** · PnL **-26.46 USDT** · DD máx 3.97%.
- Posición abierta: no · régimen bull_volatile · estado 91 · ε 0.1869.
- Cambio aplicado: **skip_bull_normal** — no abrir nuevas entradas en bull_normal (negativo en train).
- Backtest: 12959 velas 5m (2026-11-08 → 2026-12-22); corte train/test 2026-12-07T10:20 UTC.

## 2. Operaciones en vivo
- Totales: n=58, ganadas=23, acierto=39.7%, PF=0.79, PnL=-26.46, media=-0.456/op, DD=3.97%.
- **Exploración (q_action=0)**: n=13, PnL=13.27, acierto=53.8%.
- **Aprendidas (q_action≠0)**: n=45, PnL=-39.73, acierto=35.6%.
- **Contra-tendencia** (SHORT en bull_* o LONG en bear_*): n=3, PnL=-4.84, acierto=33.3%.
- Vetos por comisiones (max_fee_r): **46** entradas omitidas en el log.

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
- Hay 46 entradas vetadas por comisiones (max_fee_r=0.35): si el edge bruto es positivo, relajar max_fee_r podría aumentar muestra; se prueba en backtest.
- Peor régimen en vivo: transition (18 ops, -49.71 USDT).

## 5. Backtests (simulador fiel, 45 días 5m)
Criterio de aceptación: mejora de PF y PnL en **train y test** frente al baseline, ≥15 ops en test, y PnL total superior. Todo lo demás se rechaza.

| Variante | n train | PF train | PnL train | n test | PF test | PnL test | DD test | n full | PnL full | Veredicto |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| base | 266 | 0.79 | -136.69 | 116 | 0.69 | -76.46 | 8.57% | 382 | -213.15 | BASE |
| explore_trend | 266 | 0.79 | -136.69 | 116 | 0.69 | -76.46 | 8.57% | 382 | -213.15 | no |
| block_countertrend | 266 | 0.79 | -136.69 | 116 | 0.69 | -76.46 | 8.57% | 382 | -213.15 | no |
| fee_0.35 | 266 | 0.79 | -136.69 | 116 | 0.69 | -76.46 | 8.57% | 382 | -213.15 | no |
| fee_0.50 | 322 | 0.70 | -249.03 | 125 | 0.81 | -51.54 | 6.48% | 447 | -300.57 | no |
| trend+block | 266 | 0.79 | -136.69 | 116 | 0.69 | -76.46 | 8.57% | 382 | -213.15 | no |
| trend+fee0.35 | 266 | 0.79 | -136.69 | 116 | 0.69 | -76.46 | 8.57% | 382 | -213.15 | no |
| block+fee0.35 | 266 | 0.79 | -136.69 | 116 | 0.69 | -76.46 | 8.57% | 382 | -213.15 | no |
| sl_0.85 | 249 | 0.78 | -140.25 | 105 | 0.58 | -105.54 | 12.78% | 354 | -245.78 | no |
| tp_0.85 | 288 | 0.91 | -58.57 | 114 | 0.67 | -86.78 | 9.64% | 402 | -145.35 | no |
| sl_1.15 | 260 | 0.84 | -98.57 | 125 | 0.92 | -21.15 | 4.17% | 385 | -119.71 | PASA |
| tp_1.15 | 241 | 0.78 | -140.68 | 112 | 0.50 | -140.61 | 14.34% | 353 | -281.28 | no |
| skip_bear_volatile | 147 | 0.70 | -138.35 | 82 | 1.15 | 26.43 | 3.16% | 229 | -111.91 | no |
| skip_bull_volatile | 232 | 0.86 | -84.21 | 94 | 0.60 | -99.25 | 11.65% | 326 | -183.46 | no |
| skip_bear_normal | 254 | 0.76 | -149.39 | 118 | 0.89 | -25.43 | 4.85% | 372 | -174.82 | no |
| skip_bull_normal | 243 | 0.99 | -6.61 | 113 | 0.89 | -28.40 | 4.77% | 356 | -35.01 | PASA |
| skip_transition | 259 | 0.83 | -112.10 | 115 | 0.76 | -62.59 | 8.1% | 374 | -174.69 | PASA |
| skip_bull_calm | 250 | 0.81 | -113.26 | 104 | 0.54 | -117.79 | 13.15% | 354 | -231.05 | no |
| skip_bear_calm | 260 | 0.84 | -99.55 | 117 | 0.76 | -60.63 | 7.02% | 377 | -160.18 | PASA |
| skip_quiet_range | 265 | 0.82 | -113.91 | 112 | 0.70 | -76.35 | 9.68% | 377 | -190.26 | PASA |
| skip_bad_all | 0 | — | 0.00 | 0 | — | 0.00 | 0.0% | 0 | 0.00 | no |

## 6. Cambios y verificación
- Modo: REVIEW-ONLY (bot congelado).
- Config aplicada: {"ai": {"skip_regimes": ["bull_normal"]}}
- Tests: OK — ['Ran 25 tests in 4.917s', '', 'OK']
- Git: commit local OK · push OK 
- Reinicio: omitido (review-only)

## 7. Próximos pasos / hipótesis a vigilar
- Seguir comparando cada día el forward con el backtest; si el PF forward cae por debajo de 0.85 durante 3 revisiones seguidas, replantear la exploración y el sizing.
- Revisar mañana si las operaciones contra-tendencia o exploratorias cambian tras el ajuste.

