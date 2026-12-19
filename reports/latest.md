# BOT55AI · Revisión diaria 2026-12-19 (00:00 UTC)

## 1. Resumen ejecutivo
- Cuenta: **985.18 USDT** · 25 operaciones cerradas · acierto 44.0% · PF **0.93** · PnL **-3.56 USDT** · DD máx 2.21%.
- Posición abierta: sí ({'side': 'LONG', 'qty': 0.031659, 'entry': 45691.4, 'sl': 45535.8096, 'tp': 46002.5808, 'entry_time': 1797633000000, 'entry_ts': 1797633311672, 'state': 87, 'action': 1, 'regime': 'bull_normal', 'sl_mult': 1.0, 'tp_mult': 2.0}) · régimen quiet_range · estado 77 · ε 0.2206.
- Cambio aplicado: **skip_bull_normal** — no abrir nuevas entradas en bull_normal (negativo en train).
- Backtest: 12959 velas 5m (2026-11-04 → 2026-12-18); corte train/test 2026-12-03T10:20 UTC.

## 2. Operaciones en vivo
- Totales: n=25, ganadas=11, acierto=44.0%, PF=0.93, PnL=-3.56, media=-0.142/op, DD=2.21%.
- **Exploración (q_action=0)**: n=9, PnL=-0.23, acierto=44.4%.
- **Aprendidas (q_action≠0)**: n=16, PnL=-3.33, acierto=43.8%.
- **Contra-tendencia** (SHORT en bull_* o LONG en bear_*): n=3, PnL=-4.84, acierto=33.3%.
- Vetos por comisiones (max_fee_r): **236** entradas omitidas en el log.

### Por régimen (peor primero)
| Régimen | n | PnL | Acierto |
|---|---:|---:|---:|
| transition | 6 | -13.38 | 16.7% |
| bull_normal | 2 | -7.08 | 0.0% |
| bear_volatile | 6 | -3.83 | 33.3% |
| volatile_range | 4 | 0.78 | 50.0% |
| quiet_range | 2 | 0.99 | 50.0% |
| bull_calm | 1 | 1.39 | 100.0% |
| bull_volatile | 4 | 17.57 | 100.0% |

### Por lado / motivo
| Lado | n | PnL | Acierto | | Motivo | n | PnL | Acierto |
|---|---:|---:|---:|---|---|---:|---:|---:|
| SHORT | 14 | -29.51 | 14.3% | | stop_loss | 13 | -47.52 | 0.0% |
| LONG | 11 | 25.95 | 81.8% | | signal_close | 3 | 1.87 | 66.7% |
|  |  |  | % | | take_profit | 9 | 42.09 | 100.0% |

### Últimas operaciones
| Entrada (UTC) | Lado | Régimen | Estado | Entrada | Salida | PnL | Motivo | q_action |
|---|---|---|---:|---:|---:|---:|---|---:|
| 12-17 23:35 | SHORT | bear_volatile | 15 | 44,905.20 | 44,636.81 | 8.21 | take_profit | 0.000 |
| 12-17 23:55 | SHORT | bear_volatile | 21 | 44,826.70 | 45,087.86 | -3.49 | stop_loss | -0.267 |
| 12-18 00:10 | SHORT | bear_volatile | 22 | 45,157.80 | 45,426.54 | -3.47 | stop_loss | -0.133 |
| 12-18 01:25 | SHORT | volatile_range | 68 | 45,363.00 | 45,516.32 | -4.48 | stop_loss | 0.208 |
| 12-18 02:40 | SHORT | transition | 38 | 44,536.30 | 44,799.12 | -3.45 | stop_loss | -0.278 |
| 12-18 13:25 | SHORT | bear_volatile | 22 | 44,005.60 | 44,174.55 | -3.70 | stop_loss | 0.000 |
| 12-18 14:25 | SHORT | transition | 73 | 44,180.30 | 44,369.45 | -3.61 | stop_loss | -0.399 |
| 12-18 15:00 | LONG | bull_volatile | 98 | 44,745.90 | 45,318.80 | 4.48 | take_profit | -0.285 |
| 12-18 15:30 | LONG | bull_volatile | 99 | 45,100.50 | 45,696.32 | 4.51 | take_profit | 0.008 |
| 12-18 16:35 | LONG | quiet_range | 89 | 45,489.10 | 46,111.47 | 4.54 | take_profit | 0.273 |

## 3. Q-Table viva
- Filas con memoria: 18/100 · celdas no nulas: 27 · ε=0.2206 · episodios=48.
- Filas más marcadas (HOLD, BUY, SELL, CLOSE):
  - estado 93: [0.0, 0.702, -0.188, 0.0]
  - estado 22: [0.0, -0.163, -0.644, 0.0]
  - estado 20: [0.0, -0.283, -0.529, 0.0]
  - estado 21: [0.0, -0.021, -0.521, 0.0]
  - estado 98: [0.0, 0.512, -0.158, 0.0]
  - estado 46: [0.0, -0.309, 0.417, 0.0]
  - estado 10: [0.0, 0.0, 0.358, 0.0]
  - estado 48: [0.0, -0.126, -0.313, 0.0]

## 4. Conjeturas automáticas
- Las entradas por exploración (q_action=0) acumulan -0.23 USDT en 9 ops: la exploración aleatoria está costando dinero; candidato: `explore_with_trend_only`.
- Las operaciones contra el régimen dominante acumulan -4.84 USDT en 3 ops; candidato: `block_countertrend`.
- Hay 236 entradas vetadas por comisiones (max_fee_r=0.35): si el edge bruto es positivo, relajar max_fee_r podría aumentar muestra; se prueba en backtest.
- Peor régimen en vivo: transition (6 ops, -13.38 USDT).

## 5. Backtests (simulador fiel, 45 días 5m)
Criterio de aceptación: mejora de PF y PnL en **train y test** frente al baseline, ≥15 ops en test, y PnL total superior. Todo lo demás se rechaza.

| Variante | n train | PF train | PnL train | n test | PF test | PnL test | DD test | n full | PnL full | Veredicto |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| base | 205 | 0.79 | -97.23 | 153 | 0.74 | -99.34 | 10.49% | 358 | -196.57 | BASE |
| explore_trend | 205 | 0.79 | -97.23 | 153 | 0.74 | -99.34 | 10.49% | 358 | -196.57 | no |
| block_countertrend | 205 | 0.79 | -97.23 | 153 | 0.74 | -99.34 | 10.49% | 358 | -196.57 | no |
| fee_0.35 | 205 | 0.79 | -97.23 | 153 | 0.74 | -99.34 | 10.49% | 358 | -196.57 | no |
| fee_0.50 | 284 | 0.66 | -245.57 | 155 | 0.86 | -49.09 | 6.75% | 439 | -294.66 | no |
| trend+block | 205 | 0.79 | -97.23 | 153 | 0.74 | -99.34 | 10.49% | 358 | -196.57 | no |
| trend+fee0.35 | 205 | 0.79 | -97.23 | 153 | 0.74 | -99.34 | 10.49% | 358 | -196.57 | no |
| block+fee0.35 | 205 | 0.79 | -97.23 | 153 | 0.74 | -99.34 | 10.49% | 358 | -196.57 | no |
| sl_0.85 | 196 | 0.86 | -64.48 | 139 | 0.79 | -79.45 | 11.68% | 335 | -143.92 | PASA |
| tp_0.85 | 204 | 0.77 | -99.33 | 169 | 0.76 | -98.80 | 10.77% | 373 | -198.13 | no |
| sl_1.15 | 225 | 0.82 | -90.12 | 140 | 0.76 | -85.84 | 8.97% | 365 | -175.96 | PASA |
| tp_1.15 | 198 | 0.89 | -53.48 | 159 | 0.84 | -71.59 | 8.85% | 357 | -125.06 | PASA |
| skip_bull_volatile | 177 | 0.94 | -26.91 | 135 | 0.71 | -121.96 | 14.05% | 312 | -148.87 | no |
| skip_bear_volatile | 100 | 0.77 | -64.92 | 119 | 0.64 | -132.60 | 16.33% | 219 | -197.53 | no |
| skip_volatile_range | 209 | 1.02 | 8.73 | 158 | 0.86 | -59.08 | 9.32% | 367 | -50.35 | PASA |
| skip_bull_normal | 192 | 0.90 | -40.83 | 151 | 0.87 | -49.64 | 11.48% | 343 | -90.47 | PASA |
| skip_bad_all | 29 | 0.64 | -43.67 | 73 | 0.62 | -109.43 | 12.41% | 102 | -153.10 | no |

## 6. Cambios y verificación
- Modo: REVIEW-ONLY (bot congelado).
- Config aplicada: {"ai": {"skip_regimes": ["bull_normal"]}}
- Tests: OK — ['Ran 25 tests in 3.301s', '', 'OK']
- Git: commit local OK · push OK 
- Reinicio: omitido (review-only)

## 7. Próximos pasos / hipótesis a vigilar
- Seguir comparando cada día el forward con el backtest; si el PF forward cae por debajo de 0.85 durante 3 revisiones seguidas, replantear la exploración y el sizing.
- Revisar mañana si las operaciones contra-tendencia o exploratorias cambian tras el ajuste.

