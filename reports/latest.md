# BOT55AI · Revisión diaria 2026-12-26 (00:00 UTC)

## 1. Resumen ejecutivo
- Cuenta: **976.84 USDT** · 83 operaciones cerradas · acierto 43.4% · PF **0.93** · PnL **-11.90 USDT** · DD máx 4.69%.
- Posición abierta: sí ({'side': 'LONG', 'qty': 0.010896, 'entry': 49802.6, 'sl': 49533.6543, 'tp': 50250.8428, 'entry_time': 1798237500000, 'entry_ts': 1798237802573, 'state': 97, 'action': 1, 'regime': 'bull_volatile', 'sl_mult': 1.5, 'tp_mult': 2.5}) · régimen quiet_range · estado 92 · ε 0.1649.
- Cambio aplicado: **tp_1.15** — multiplicar todos los objetivos por 1.15.
- Backtest: 12959 velas 5m (2026-11-11 → 2026-12-25); corte train/test 2026-12-10T10:20 UTC.

## 2. Operaciones en vivo
- Totales: n=83, ganadas=36, acierto=43.4%, PF=0.93, PnL=-11.90, media=-0.143/op, DD=4.69%.
- **Exploración (q_action=0)**: n=19, PnL=2.80, acierto=47.4%.
- **Aprendidas (q_action≠0)**: n=64, PnL=-14.70, acierto=42.2%.
- **Contra-tendencia** (SHORT en bull_* o LONG en bear_*): n=3, PnL=-4.84, acierto=33.3%.
- Vetos por comisiones (max_fee_r): **70** entradas omitidas en el log.

### Por régimen (peor primero)
| Régimen | n | PnL | Acierto |
|---|---:|---:|---:|
| transition | 22 | -56.18 | 13.6% |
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
| SHORT | 37 | -38.78 | 29.7% | | stop_loss | 46 | -175.34 | 0.0% |
| LONG | 46 | 26.88 | 54.3% | | signal_close | 3 | 1.87 | 66.7% |
|  |  |  | % | | take_profit | 34 | 161.57 | 100.0% |

### Últimas operaciones
| Entrada (UTC) | Lado | Régimen | Estado | Entrada | Salida | PnL | Motivo | q_action |
|---|---|---|---:|---:|---:|---:|---|---:|
| 12-25 07:55 | LONG | bull_volatile | 98 | 50,108.00 | 49,868.64 | -3.51 | stop_loss | -0.355 |
| 12-25 08:14 | LONG | bull_volatile | 93 | 49,705.80 | 50,147.61 | 4.28 | take_profit | 0.678 |
| 12-25 09:34 | LONG | bull_volatile | 99 | 50,102.20 | 50,437.76 | 4.12 | take_profit | 0.252 |
| 12-25 10:15 | LONG | bull_volatile | 91 | 50,383.80 | 50,136.94 | -3.52 | stop_loss | -0.854 |
| 12-25 11:10 | LONG | volatile_range | 16 | 50,162.00 | 49,927.77 | -3.53 | stop_loss | 0.000 |
| 12-25 13:20 | SHORT | bear_volatile | 21 | 49,521.30 | 49,776.59 | -3.46 | stop_loss | -0.966 |
| 12-25 14:15 | SHORT | bear_normal | 16 | 49,804.70 | 49,512.43 | 7.99 | take_profit | 0.000 |
| 12-25 14:39 | SHORT | bear_volatile | 20 | 49,487.40 | 49,183.24 | 8.14 | take_profit | -0.530 |
| 12-25 15:39 | SHORT | bear_calm | 7 | 49,282.90 | 49,435.60 | -6.48 | stop_loss | 0.000 |
| 12-25 22:00 | LONG | bull_volatile | 99 | 49,794.90 | 50,129.16 | 4.14 | take_profit | 0.480 |

## 3. Q-Table viva
- Filas con memoria: 27/100 · celdas no nulas: 37 · ε=0.1649 · episodios=106.
- Filas más marcadas (HOLD, BUY, SELL, CLOSE):
  - estado 20: [0.0, -0.283, -1.149, 0.0]
  - estado 98: [0.0, -1.05, -0.158, 0.0]
  - estado 97: [0.0, 0.869, 0.0, 0.0]
  - estado 22: [0.0, -0.163, -0.695, 0.0]
  - estado 87: [0.0, 0.686, 0.0, 0.0]
  - estado 93: [0.0, 0.686, -0.188, 0.0]
  - estado 21: [0.0, -0.021, -0.606, 0.0]
  - estado 99: [0.0, -0.601, -0.279, 0.0]

## 4. Conjeturas automáticas
- Las operaciones contra el régimen dominante acumulan -4.84 USDT en 3 ops; candidato: `block_countertrend`.
- Hay 70 entradas vetadas por comisiones (max_fee_r=0.35): si el edge bruto es positivo, relajar max_fee_r podría aumentar muestra; se prueba en backtest.
- Peor régimen en vivo: transition (22 ops, -56.18 USDT).

## 5. Backtests (simulador fiel, 45 días 5m)
Criterio de aceptación: mejora de PF y PnL en **train y test** frente al baseline, ≥15 ops en test, y PnL total superior. Todo lo demás se rechaza.

| Variante | n train | PF train | PnL train | n test | PF test | PnL test | DD test | n full | PnL full | Veredicto |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| base | 284 | 0.88 | -80.66 | 97 | 0.82 | -40.20 | 5.83% | 381 | -120.86 | BASE |
| explore_trend | 284 | 0.88 | -80.66 | 97 | 0.82 | -40.20 | 5.83% | 381 | -120.86 | no |
| block_countertrend | 284 | 0.88 | -80.66 | 97 | 0.82 | -40.20 | 5.83% | 381 | -120.86 | no |
| fee_0.35 | 284 | 0.88 | -80.66 | 97 | 0.82 | -40.20 | 5.83% | 381 | -120.86 | no |
| fee_0.50 | 353 | 0.81 | -179.11 | 128 | 0.79 | -68.50 | 10.17% | 481 | -247.62 | no |
| trend+block | 284 | 0.88 | -80.66 | 97 | 0.82 | -40.20 | 5.83% | 381 | -120.86 | no |
| trend+fee0.35 | 284 | 0.88 | -80.66 | 97 | 0.82 | -40.20 | 5.83% | 381 | -120.86 | no |
| block+fee0.35 | 284 | 0.88 | -80.66 | 97 | 0.82 | -40.20 | 5.83% | 381 | -120.86 | no |
| sl_0.85 | 281 | 0.97 | -21.21 | 98 | 0.70 | -73.53 | 8.73% | 379 | -94.75 | no |
| tp_0.85 | 301 | 0.80 | -137.15 | 103 | 0.61 | -86.54 | 9.44% | 404 | -223.69 | no |
| sl_1.15 | 283 | 0.82 | -121.67 | 113 | 0.86 | -30.58 | 5.19% | 396 | -152.25 | no |
| tp_1.15 | 275 | 0.92 | -60.82 | 109 | 1.07 | 17.98 | 3.9% | 384 | -42.84 | PASA |
| skip_bull_volatile | 262 | 0.91 | -63.92 | 78 | 0.68 | -71.49 | 9.57% | 340 | -135.41 | no |
| skip_volatile_range | 279 | 0.84 | -108.07 | 110 | 0.70 | -74.93 | 9.38% | 389 | -183.00 | no |
| skip_transition | 289 | 0.94 | -45.68 | 100 | 0.80 | -48.45 | 6.2% | 389 | -94.13 | no |
| skip_bull_normal | 265 | 0.86 | -91.02 | 100 | 0.84 | -32.81 | 4.03% | 365 | -123.83 | no |
| skip_bull_calm | 291 | 0.90 | -68.71 | 98 | 0.71 | -67.69 | 7.47% | 389 | -136.41 | no |
| skip_bear_calm | 276 | 0.88 | -77.97 | 112 | 0.82 | -45.13 | 7.6% | 388 | -123.10 | no |
| skip_bad_all | 164 | 1.09 | 30.74 | 76 | 0.63 | -75.38 | 8.78% | 240 | -44.65 | no |

## 6. Cambios y verificación
- Modo: REVIEW-ONLY (bot congelado).
- Config aplicada: {"ai": {"tp_scale": 1.15}}
- Tests: OK — ['Ran 25 tests in 5.109s', '', 'OK']
- Git: commit local OK · push OK 
- Reinicio: omitido (review-only)

## 7. Próximos pasos / hipótesis a vigilar
- Seguir comparando cada día el forward con el backtest; si el PF forward cae por debajo de 0.85 durante 3 revisiones seguidas, replantear la exploración y el sizing.
- Revisar mañana si las operaciones contra-tendencia o exploratorias cambian tras el ajuste.

