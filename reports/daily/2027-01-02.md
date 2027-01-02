# BOT55AI · Revisión diaria 2027-01-02 (00:00 UTC)

## 1. Resumen ejecutivo
- Cuenta: **961.54 USDT** · 122 operaciones cerradas · acierto 42.6% · PF **0.90** · PnL **-27.20 USDT** · DD máx 4.95%.
- Posición abierta: sí ({'side': 'SHORT', 'qty': 0.008872, 'entry': 47389.0, 'sl': 47714.1446, 'tp': 46847.0923, 'entry_time': 1798845300000, 'entry_ts': 1798845607186, 'state': 21, 'action': 2, 'regime': 'bear_volatile', 'sl_mult': 1.5, 'tp_mult': 2.5}) · régimen bear_volatile · estado 16 · ε 0.1356.
- Cambio aplicado: **skip_transition** — no abrir nuevas entradas en transition (negativo en train).
- Backtest: 12959 velas 5m (2026-11-18 → 2027-01-01); corte train/test 2026-12-17T10:20 UTC.

## 2. Operaciones en vivo
- Totales: n=122, ganadas=52, acierto=42.6%, PF=0.90, PnL=-27.20, media=-0.223/op, DD=4.95%.
- **Exploración (q_action=0)**: n=19, PnL=2.80, acierto=47.4%.
- **Aprendidas (q_action≠0)**: n=103, PnL=-30.00, acierto=41.7%.
- **Contra-tendencia** (SHORT en bull_* o LONG en bear_*): n=3, PnL=-4.84, acierto=33.3%.
- Vetos por comisiones (max_fee_r): **120** entradas omitidas en el log.

### Por régimen (peor primero)
| Régimen | n | PnL | Acierto |
|---|---:|---:|---:|
| transition | 31 | -82.36 | 12.9% |
| bull_normal | 8 | -14.54 | 25.0% |
| volatile_range | 12 | -11.75 | 33.3% |
| quiet_range | 7 | -4.57 | 28.6% |
| bear_calm | 2 | -2.51 | 50.0% |
| bull_calm | 1 | 1.39 | 100.0% |
| bear_normal | 2 | 4.37 | 50.0% |
| bull_volatile | 30 | 40.25 | 63.3% |
| bear_volatile | 29 | 42.51 | 62.1% |

### Por lado / motivo
| Lado | n | PnL | Acierto | | Motivo | n | PnL | Acierto |
|---|---:|---:|---:|---|---|---:|---:|---:|
| SHORT | 54 | -30.05 | 37.0% | | stop_loss | 69 | -256.48 | 0.0% |
| LONG | 68 | 2.84 | 47.1% | | signal_close | 3 | 1.87 | 66.7% |
|  |  |  | % | | take_profit | 50 | 227.41 | 100.0% |

### Últimas operaciones
| Entrada (UTC) | Lado | Régimen | Estado | Entrada | Salida | PnL | Motivo | q_action |
|---|---|---|---:|---:|---:|---:|---|---:|
| 12-31 01:24 | LONG | bull_volatile | 97 | 51,508.80 | 51,124.81 | -3.28 | stop_loss | -1.675 |
| 12-31 01:35 | LONG | quiet_range | 10 | 51,051.70 | 50,660.65 | -3.26 | stop_loss | 0.022 |
| 12-31 16:15 | SHORT | bear_volatile | 20 | 49,535.00 | 48,954.95 | 4.39 | take_profit | -1.315 |
| 12-31 17:34 | SHORT | quiet_range | 53 | 49,139.20 | 49,413.68 | -3.41 | stop_loss | -0.160 |
| 01-01 14:50 | SHORT | bear_volatile | 21 | 48,859.90 | 49,050.22 | -3.62 | stop_loss | -0.922 |
| 01-01 15:14 | SHORT | transition | 48 | 49,009.00 | 49,189.87 | -3.65 | stop_loss | -0.353 |
| 01-01 21:15 | SHORT | bear_volatile | 20 | 48,410.10 | 48,128.10 | 3.95 | take_profit | -1.115 |
| 01-01 21:24 | SHORT | bear_volatile | 21 | 47,744.70 | 47,993.65 | -3.42 | stop_loss | -0.755 |
| 01-01 21:54 | SHORT | bear_volatile | 21 | 47,742.90 | 47,240.72 | 4.31 | take_profit | -0.604 |
| 01-01 22:54 | SHORT | bear_volatile | 21 | 47,592.30 | 47,058.83 | 4.36 | take_profit | -0.284 |

## 3. Q-Table viva
- Filas con memoria: 27/100 · celdas no nulas: 37 · ε=0.1356 · episodios=145.
- Filas más marcadas (HOLD, BUY, SELL, CLOSE):
  - estado 98: [0.0, -1.779, -0.158, 0.0]
  - estado 20: [0.0, -0.283, -0.957, 0.0]
  - estado 22: [0.0, -0.163, -0.695, 0.0]
  - estado 87: [0.0, 0.686, 0.0, 0.0]
  - estado 18: [0.0, 0.0, 0.683, 0.0]
  - estado 15: [0.0, -0.271, -0.55, 0.0]
  - estado 94: [0.0, -0.545, 0.0, 0.0]
  - estado 93: [0.0, 0.487, -0.188, 0.0]

## 4. Conjeturas automáticas
- Las operaciones contra el régimen dominante acumulan -4.84 USDT en 3 ops; candidato: `block_countertrend`.
- Hay 120 entradas vetadas por comisiones (max_fee_r=0.35): si el edge bruto es positivo, relajar max_fee_r podría aumentar muestra; se prueba en backtest.
- Peor régimen en vivo: transition (31 ops, -82.36 USDT).

## 5. Backtests (simulador fiel, 45 días 5m)
Criterio de aceptación: mejora de PF y PnL en **train y test** frente al baseline, ≥15 ops en test, y PnL total superior. Todo lo demás se rechaza.

| Variante | n train | PF train | PnL train | n test | PF test | PnL test | DD test | n full | PnL full | Veredicto |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| base | 301 | 0.91 | -69.06 | 102 | 0.74 | -59.58 | 7.05% | 403 | -128.63 | BASE |
| explore_trend | 301 | 0.91 | -69.06 | 102 | 0.74 | -59.58 | 7.05% | 403 | -128.63 | no |
| block_countertrend | 301 | 0.91 | -69.06 | 102 | 0.74 | -59.58 | 7.05% | 403 | -128.63 | no |
| fee_0.35 | 301 | 0.91 | -69.06 | 102 | 0.74 | -59.58 | 7.05% | 403 | -128.63 | no |
| fee_0.50 | 371 | 0.91 | -94.98 | 110 | 0.66 | -96.46 | 11.16% | 481 | -191.45 | no |
| trend+block | 301 | 0.91 | -69.06 | 102 | 0.74 | -59.58 | 7.05% | 403 | -128.63 | no |
| trend+fee0.35 | 301 | 0.91 | -69.06 | 102 | 0.74 | -59.58 | 7.05% | 403 | -128.63 | no |
| block+fee0.35 | 301 | 0.91 | -69.06 | 102 | 0.74 | -59.58 | 7.05% | 403 | -128.63 | no |
| sl_0.85 | 279 | 0.86 | -101.63 | 86 | 0.74 | -48.26 | 5.56% | 365 | -149.89 | no |
| tp_0.85 | 327 | 0.90 | -74.05 | 94 | 0.85 | -27.47 | 5.33% | 421 | -101.52 | no |
| sl_1.15 | 304 | 0.82 | -134.46 | 104 | 0.86 | -27.50 | 4.31% | 408 | -161.96 | no |
| tp_1.15 | 282 | 0.91 | -70.34 | 86 | 0.93 | -12.30 | 5.04% | 368 | -82.65 | no |
| skip_bear_volatile | 192 | 0.75 | -148.60 | 62 | 1.11 | 13.04 | 2.73% | 254 | -135.56 | no |
| skip_bear_normal | 282 | 0.83 | -120.25 | 89 | 0.95 | -8.44 | 3.66% | 371 | -128.69 | no |
| skip_volatile_range | 298 | 0.86 | -104.77 | 102 | 0.74 | -56.38 | 6.41% | 400 | -161.15 | no |
| skip_transition | 290 | 0.94 | -41.59 | 94 | 0.93 | -12.75 | 4.83% | 384 | -54.35 | PASA |
| skip_bear_calm | 283 | 0.74 | -185.37 | 85 | 1.14 | 19.27 | 2.18% | 368 | -166.10 | no |
| skip_bad_all | 122 | 0.91 | -29.83 | 60 | 0.95 | -5.94 | 3.39% | 182 | -35.77 | PASA |

## 6. Cambios y verificación
- Modo: REVIEW-ONLY (bot congelado).
- Config aplicada: {"ai": {"skip_regimes": ["transition"]}}
- Tests: OK — ['Ran 25 tests in 4.207s', '', 'OK']
- Git: commit local OK · push OK 
- Reinicio: omitido (review-only)

## 7. Próximos pasos / hipótesis a vigilar
- Seguir comparando cada día el forward con el backtest; si el PF forward cae por debajo de 0.85 durante 3 revisiones seguidas, replantear la exploración y el sizing.
- Revisar mañana si las operaciones contra-tendencia o exploratorias cambian tras el ajuste.

