# BOT55AI · Revisión diaria 2026-12-29 (00:00 UTC)

## 1. Resumen ejecutivo
- Cuenta: **959.25 USDT** · 102 operaciones cerradas · acierto 42.2% · PF **0.87** · PnL **-29.48 USDT** · DD máx 4.69%.
- Posición abierta: sí ({'side': 'LONG', 'qty': 0.016261, 'entry': 49123.9, 'sl': 48946.9235, 'tp': 49418.8608, 'entry_time': 1798501500000, 'entry_ts': 1798501790369, 'state': 94, 'action': 1, 'regime': 'bull_volatile', 'sl_mult': 1.5, 'tp_mult': 2.5}) · régimen bull_volatile · estado 93 · ε 0.1499.
- Cambio aplicado: **skip_transition** — no abrir nuevas entradas en transition (negativo en train).
- Backtest: 12959 velas 5m (2026-11-14 → 2026-12-28); corte train/test 2026-12-13T10:20 UTC.

## 2. Operaciones en vivo
- Totales: n=102, ganadas=43, acierto=42.2%, PF=0.87, PnL=-29.48, media=-0.289/op, DD=4.69%.
- **Exploración (q_action=0)**: n=19, PnL=2.80, acierto=47.4%.
- **Aprendidas (q_action≠0)**: n=83, PnL=-32.29, acierto=41.0%.
- **Contra-tendencia** (SHORT en bull_* o LONG en bear_*): n=3, PnL=-4.84, acierto=33.3%.
- Vetos por comisiones (max_fee_r): **40** entradas omitidas en el log.

### Por régimen (peor primero)
| Régimen | n | PnL | Acierto |
|---|---:|---:|---:|
| transition | 29 | -75.12 | 13.8% |
| bull_normal | 8 | -14.54 | 25.0% |
| volatile_range | 10 | -7.83 | 40.0% |
| bear_calm | 1 | -6.48 | 0.0% |
| bull_calm | 1 | 1.39 | 100.0% |
| quiet_range | 5 | 2.09 | 40.0% |
| bear_normal | 2 | 4.37 | 50.0% |
| bear_volatile | 23 | 32.55 | 60.9% |
| bull_volatile | 23 | 34.09 | 65.2% |

### Por lado / motivo
| Lado | n | PnL | Acierto | | Motivo | n | PnL | Acierto |
|---|---:|---:|---:|---|---|---:|---:|---:|
| SHORT | 45 | -36.93 | 33.3% | | stop_loss | 58 | -221.08 | 0.0% |
| LONG | 57 | 7.45 | 49.1% | | signal_close | 3 | 1.87 | 66.7% |
|  |  |  | % | | take_profit | 41 | 189.73 | 100.0% |

### Últimas operaciones
| Entrada (UTC) | Lado | Régimen | Estado | Entrada | Salida | PnL | Motivo | q_action |
|---|---|---|---:|---:|---:|---:|---|---:|
| 12-27 21:35 | SHORT | bear_volatile | 17 | 49,598.70 | 49,804.80 | -3.60 | stop_loss | -0.833 |
| 12-27 22:19 | SHORT | bear_volatile | 21 | 49,857.00 | 49,560.60 | 4.01 | take_profit | 0.257 |
| 12-27 22:30 | SHORT | bear_volatile | 20 | 49,606.40 | 49,276.64 | 4.11 | take_profit | -1.034 |
| 12-28 00:45 | SHORT | bear_normal | 18 | 49,056.10 | 49,258.20 | -3.62 | stop_loss | 0.140 |
| 12-28 01:55 | SHORT | bear_volatile | 15 | 48,823.70 | 48,454.11 | 4.20 | take_profit | -0.677 |
| 12-28 13:55 | LONG | bull_volatile | 92 | 48,644.70 | 48,438.58 | -3.60 | stop_loss | -1.241 |
| 12-28 14:44 | LONG | transition | 97 | 48,539.50 | 48,397.61 | -4.55 | stop_loss | 0.554 |
| 12-28 14:49 | LONG | volatile_range | 98 | 48,484.10 | 48,701.67 | 3.93 | take_profit | 0.179 |
| 12-28 15:44 | LONG | volatile_range | 67 | 48,617.40 | 48,463.65 | -4.46 | stop_loss | 0.359 |
| 12-28 17:00 | LONG | quiet_range | 31 | 48,628.40 | 48,465.67 | -3.75 | stop_loss | 0.327 |

## 3. Q-Table viva
- Filas con memoria: 27/100 · celdas no nulas: 37 · ε=0.1499 · episodios=125.
- Filas más marcadas (HOLD, BUY, SELL, CLOSE):
  - estado 98: [0.0, -1.401, -0.158, 0.0]
  - estado 20: [0.0, -0.283, -1.315, 0.0]
  - estado 22: [0.0, -0.163, -0.695, 0.0]
  - estado 87: [0.0, 0.686, 0.0, 0.0]
  - estado 99: [0.0, -0.601, -0.279, 0.0]
  - estado 15: [0.0, -0.271, -0.55, 0.0]
  - estado 18: [0.0, 0.0, 0.482, 0.0]
  - estado 11: [0.0, 0.0, -0.382, 0.0]

## 4. Conjeturas automáticas
- Las operaciones contra el régimen dominante acumulan -4.84 USDT en 3 ops; candidato: `block_countertrend`.
- Hay 40 entradas vetadas por comisiones (max_fee_r=0.35): si el edge bruto es positivo, relajar max_fee_r podría aumentar muestra; se prueba en backtest.
- Peor régimen en vivo: transition (29 ops, -75.12 USDT).

## 5. Backtests (simulador fiel, 45 días 5m)
Criterio de aceptación: mejora de PF y PnL en **train y test** frente al baseline, ≥15 ops en test, y PnL total superior. Todo lo demás se rechaza.

| Variante | n train | PF train | PnL train | n test | PF test | PnL test | DD test | n full | PnL full | Veredicto |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| base | 274 | 0.80 | -137.57 | 104 | 0.72 | -63.17 | 8.05% | 378 | -200.74 | BASE |
| explore_trend | 274 | 0.80 | -137.57 | 104 | 0.72 | -63.17 | 8.05% | 378 | -200.74 | no |
| block_countertrend | 274 | 0.80 | -137.57 | 104 | 0.72 | -63.17 | 8.05% | 378 | -200.74 | no |
| fee_0.35 | 274 | 0.80 | -137.57 | 104 | 0.72 | -63.17 | 8.05% | 378 | -200.74 | no |
| fee_0.50 | 356 | 0.78 | -206.28 | 121 | 0.81 | -50.63 | 10.19% | 477 | -256.91 | no |
| trend+block | 274 | 0.80 | -137.57 | 104 | 0.72 | -63.17 | 8.05% | 378 | -200.74 | no |
| trend+fee0.35 | 274 | 0.80 | -137.57 | 104 | 0.72 | -63.17 | 8.05% | 378 | -200.74 | no |
| block+fee0.35 | 274 | 0.80 | -137.57 | 104 | 0.72 | -63.17 | 8.05% | 378 | -200.74 | no |
| sl_0.85 | 244 | 0.79 | -133.39 | 118 | 0.75 | -65.92 | 8.53% | 362 | -199.31 | no |
| tp_0.85 | 308 | 0.82 | -130.18 | 109 | 0.75 | -56.91 | 8.5% | 417 | -187.08 | PASA |
| sl_1.15 | 271 | 0.75 | -166.35 | 122 | 0.80 | -49.17 | 8.46% | 393 | -215.52 | no |
| tp_1.15 | 259 | 0.87 | -87.38 | 105 | 0.81 | -47.81 | 5.88% | 364 | -135.20 | PASA |
| skip_bear_volatile | 171 | 0.73 | -143.32 | 80 | 1.25 | 43.23 | 3.08% | 251 | -100.08 | no |
| skip_bull_volatile | 232 | 0.79 | -139.28 | 83 | 0.90 | -18.10 | 6.21% | 315 | -157.38 | no |
| skip_bull_normal | 255 | 0.82 | -114.01 | 114 | 1.02 | 4.12 | 3.74% | 369 | -109.89 | PASA |
| skip_transition | 274 | 0.91 | -58.75 | 120 | 1.27 | 65.12 | 2.11% | 394 | 6.37 | PASA |
| skip_bull_calm | 261 | 0.84 | -103.74 | 104 | 0.75 | -59.06 | 6.59% | 365 | -162.80 | PASA |
| skip_bear_normal | 253 | 0.84 | -98.56 | 104 | 0.80 | -44.91 | 5.89% | 357 | -143.48 | PASA |
| skip_volatile_range | 255 | 0.82 | -119.96 | 119 | 0.88 | -30.47 | 6.08% | 374 | -150.43 | PASA |
| skip_quiet_range | 274 | 0.83 | -118.08 | 121 | 0.79 | -56.59 | 7.87% | 395 | -174.67 | PASA |
| skip_bad_all | 14 | 0.87 | -8.56 | 4 | 0.00 | -25.85 | 2.59% | 18 | -34.41 | no |

## 6. Cambios y verificación
- Modo: REVIEW-ONLY (bot congelado).
- Config aplicada: {"ai": {"skip_regimes": ["transition"]}}
- Tests: OK — ['Ran 25 tests in 5.439s', '', 'OK']
- Git: commit local OK · push OK 
- Reinicio: omitido (review-only)

## 7. Próximos pasos / hipótesis a vigilar
- Seguir comparando cada día el forward con el backtest; si el PF forward cae por debajo de 0.85 durante 3 revisiones seguidas, replantear la exploración y el sizing.
- Revisar mañana si las operaciones contra-tendencia o exploratorias cambian tras el ajuste.

