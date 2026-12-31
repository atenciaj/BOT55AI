# BOT55AI · Revisión diaria 2026-12-31 (00:00 UTC)

## 1. Resumen ejecutivo
- Cuenta: **956.56 USDT** · 110 operaciones cerradas · acierto 41.8% · PF **0.86** · PnL **-32.18 USDT** · DD máx 4.93%.
- Posición abierta: sí ({'side': 'LONG', 'qty': 0.011242, 'entry': 49783.7, 'sl': 49528.4424, 'tp': 50209.1294, 'entry_time': 1798672500000, 'entry_ts': 1798672794451, 'state': 93, 'action': 1, 'regime': 'bull_volatile', 'sl_mult': 1.5, 'tp_mult': 2.5}) · régimen bull_volatile · estado 98 · ε 0.144.
- Cambios: **ninguno** (ninguna variante superó al baseline en train y test).
- Backtest: 12959 velas 5m (2026-11-16 → 2026-12-30); corte train/test 2026-12-15T10:20 UTC.

## 2. Operaciones en vivo
- Totales: n=110, ganadas=46, acierto=41.8%, PF=0.86, PnL=-32.18, media=-0.293/op, DD=4.93%.
- **Exploración (q_action=0)**: n=19, PnL=2.80, acierto=47.4%.
- **Aprendidas (q_action≠0)**: n=91, PnL=-34.98, acierto=40.7%.
- **Contra-tendencia** (SHORT en bull_* o LONG en bear_*): n=3, PnL=-4.84, acierto=33.3%.
- Vetos por comisiones (max_fee_r): **87** entradas omitidas en el log.

### Por régimen (peor primero)
| Régimen | n | PnL | Acierto |
|---|---:|---:|---:|
| transition | 30 | -78.71 | 13.3% |
| bull_normal | 8 | -14.54 | 25.0% |
| volatile_range | 12 | -11.75 | 33.3% |
| bear_calm | 2 | -2.51 | 50.0% |
| bull_calm | 1 | 1.39 | 100.0% |
| quiet_range | 5 | 2.09 | 40.0% |
| bear_normal | 2 | 4.37 | 50.0% |
| bear_volatile | 23 | 32.55 | 60.9% |
| bull_volatile | 27 | 34.92 | 63.0% |

### Por lado / motivo
| Lado | n | PnL | Acierto | | Motivo | n | PnL | Acierto |
|---|---:|---:|---:|---|---|---:|---:|---:|
| SHORT | 46 | -32.96 | 34.8% | | stop_loss | 63 | -235.84 | 0.0% |
| LONG | 64 | 0.78 | 46.9% | | signal_close | 3 | 1.87 | 66.7% |
|  |  |  | % | | take_profit | 44 | 201.79 | 100.0% |

### Últimas operaciones
| Entrada (UTC) | Lado | Régimen | Estado | Entrada | Salida | PnL | Motivo | q_action |
|---|---|---|---:|---:|---:|---:|---|---:|
| 12-28 15:44 | LONG | volatile_range | 67 | 48,617.40 | 48,463.65 | -4.46 | stop_loss | 0.359 |
| 12-28 17:00 | LONG | quiet_range | 31 | 48,628.40 | 48,465.67 | -3.75 | stop_loss | 0.327 |
| 12-28 23:49 | LONG | bull_volatile | 97 | 49,123.90 | 48,946.92 | -3.68 | stop_loss | -0.286 |
| 12-29 00:10 | LONG | bull_volatile | 98 | 48,918.60 | 49,223.67 | 4.01 | take_profit | 0.007 |
| 12-29 01:20 | LONG | transition | 46 | 49,078.50 | 48,879.99 | -3.59 | stop_loss | -1.401 |
| 12-29 09:04 | SHORT | bear_calm | 5 | 48,747.40 | 48,459.52 | 3.97 | take_profit | 0.482 |
| 12-30 03:00 | LONG | volatile_range | 46 | 48,211.30 | 47,945.10 | -1.98 | stop_loss | 0.283 |
| 12-30 06:24 | LONG | bull_volatile | 92 | 48,760.70 | 48,563.06 | -3.58 | stop_loss | -1.546 |
| 12-30 15:14 | LONG | volatile_range | 41 | 48,916.80 | 48,603.95 | -1.93 | stop_loss | 0.256 |
| 12-30 21:55 | LONG | bull_volatile | 99 | 48,816.80 | 49,158.29 | 4.08 | take_profit | 0.003 |

## 3. Q-Table viva
- Filas con memoria: 27/100 · celdas no nulas: 37 · ε=0.144 · episodios=133.
- Filas más marcadas (HOLD, BUY, SELL, CLOSE):
  - estado 98: [0.0, -1.675, -0.158, 0.0]
  - estado 20: [0.0, -0.283, -1.315, 0.0]
  - estado 22: [0.0, -0.163, -0.695, 0.0]
  - estado 87: [0.0, 0.686, 0.0, 0.0]
  - estado 18: [0.0, 0.0, 0.683, 0.0]
  - estado 99: [0.0, -0.601, -0.279, 0.0]
  - estado 15: [0.0, -0.271, -0.55, 0.0]
  - estado 94: [0.0, -0.545, 0.0, 0.0]

## 4. Conjeturas automáticas
- Las operaciones contra el régimen dominante acumulan -4.84 USDT en 3 ops; candidato: `block_countertrend`.
- Hay 87 entradas vetadas por comisiones (max_fee_r=0.35): si el edge bruto es positivo, relajar max_fee_r podría aumentar muestra; se prueba en backtest.
- Peor régimen en vivo: transition (30 ops, -78.71 USDT).

## 5. Backtests (simulador fiel, 45 días 5m)
Criterio de aceptación: mejora de PF y PnL en **train y test** frente al baseline, ≥15 ops en test, y PnL total superior. Todo lo demás se rechaza.

| Variante | n train | PF train | PnL train | n test | PF test | PnL test | DD test | n full | PnL full | Veredicto |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| base | 288 | 0.88 | -88.34 | 103 | 1.09 | 19.61 | 3.2% | 391 | -68.73 | BASE |
| explore_trend | 288 | 0.88 | -88.34 | 103 | 1.09 | 19.61 | 3.2% | 391 | -68.73 | no |
| block_countertrend | 288 | 0.88 | -88.34 | 103 | 1.09 | 19.61 | 3.2% | 391 | -68.73 | no |
| fee_0.35 | 288 | 0.88 | -88.34 | 103 | 1.09 | 19.61 | 3.2% | 391 | -68.73 | no |
| fee_0.50 | 355 | 0.81 | -178.72 | 130 | 0.82 | -59.37 | 7.98% | 485 | -238.09 | no |
| trend+block | 288 | 0.88 | -88.34 | 103 | 1.09 | 19.61 | 3.2% | 391 | -68.73 | no |
| trend+fee0.35 | 288 | 0.88 | -88.34 | 103 | 1.09 | 19.61 | 3.2% | 391 | -68.73 | no |
| block+fee0.35 | 288 | 0.88 | -88.34 | 103 | 1.09 | 19.61 | 3.2% | 391 | -68.73 | no |
| sl_0.85 | 267 | 0.83 | -120.89 | 111 | 0.67 | -83.78 | 10.08% | 378 | -204.67 | no |
| tp_0.85 | 300 | 0.89 | -75.73 | 98 | 0.72 | -59.67 | 8.15% | 398 | -135.40 | no |
| sl_1.15 | 291 | 0.86 | -93.39 | 110 | 0.73 | -66.57 | 8.32% | 401 | -159.95 | no |
| tp_1.15 | 245 | 0.97 | -17.20 | 106 | 0.87 | -32.64 | 6.71% | 351 | -49.84 | no |
| skip_bear_volatile | 171 | 0.68 | -173.87 | 88 | 0.85 | -28.81 | 4.69% | 259 | -202.68 | no |
| skip_bull_volatile | 251 | 0.81 | -134.33 | 77 | 0.70 | -54.98 | 7.03% | 328 | -189.31 | no |
| skip_bear_normal | 264 | 0.89 | -71.43 | 93 | 0.87 | -23.95 | 4.39% | 357 | -95.38 | no |
| skip_transition | 274 | 0.83 | -122.00 | 103 | 0.98 | -4.63 | 2.88% | 377 | -126.63 | no |
| skip_bull_calm | 254 | 0.81 | -119.14 | 106 | 0.85 | -33.99 | 4.69% | 360 | -153.13 | no |
| skip_bear_calm | 267 | 0.92 | -52.83 | 100 | 0.61 | -99.44 | 11.07% | 367 | -152.27 | no |
| skip_bad_all | 56 | 0.85 | -30.91 | 23 | 0.95 | -3.65 | 4.1% | 79 | -34.55 | no |

## 6. Cambios y verificación
- Modo: REAL.
- Config aplicada: {}
- Tests: OK — ['Ran 25 tests in 5.044s', '', 'OK']
- Git: commit local OK · push OK 
- Reinicio: omitido (review-only)

## 7. Próximos pasos / hipótesis a vigilar
- Seguir comparando cada día el forward con el backtest; si el PF forward cae por debajo de 0.85 durante 3 revisiones seguidas, replantear la exploración y el sizing.
- Revisar mañana si las operaciones contra-tendencia o exploratorias cambian tras el ajuste.

