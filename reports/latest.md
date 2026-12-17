# BOT55AI · Revisión diaria 2026-12-17 (00:00 UTC)

## 1. Resumen ejecutivo
- Cuenta: **985.65 USDT** · 15 operaciones cerradas · acierto 46.7% · PF **0.89** · PnL **-3.09 USDT** · DD máx 1.63%.
- Posición abierta: no · régimen transition · estado 36 · ε 0.2319.
- Cambio aplicado: **trend+fee0.35** — exploración con tendencia + max_fee_r 0.35.
- Backtest: 12959 velas 5m (2026-11-03 → 2026-12-17); corte train/test 2026-12-02T06:00 UTC.

## 2. Operaciones en vivo
- Totales: n=15, ganadas=7, acierto=46.7%, PF=0.89, PnL=-3.09, media=-0.206/op, DD=1.63%.
- **Exploración (q_action=0)**: n=7, PnL=-4.74, acierto=42.9%.
- **Aprendidas (q_action≠0)**: n=8, PnL=1.65, acierto=50.0%.
- **Contra-tendencia** (SHORT en bull_* o LONG en bear_*): n=3, PnL=-4.84, acierto=33.3%.
- Vetos por comisiones (max_fee_r): **230** entradas omitidas en el log.

### Por régimen (peor primero)
| Régimen | n | PnL | Acierto |
|---|---:|---:|---:|
| bull_normal | 2 | -7.08 | 0.0% |
| transition | 4 | -6.32 | 25.0% |
| quiet_range | 1 | -3.55 | 0.0% |
| bear_volatile | 2 | -1.37 | 50.0% |
| bull_calm | 1 | 1.39 | 100.0% |
| volatile_range | 3 | 5.26 | 66.7% |
| bull_volatile | 2 | 8.58 | 100.0% |

### Por lado / motivo
| Lado | n | PnL | Acierto | | Motivo | n | PnL | Acierto |
|---|---:|---:|---:|---|---|---:|---:|---:|
| SHORT | 7 | -15.52 | 14.3% | | stop_loss | 7 | -25.31 | 0.0% |
| LONG | 8 | 12.43 | 75.0% | | signal_close | 3 | 1.87 | 66.7% |
|  |  |  | % | | take_profit | 5 | 20.35 | 100.0% |

### Últimas operaciones
| Entrada (UTC) | Lado | Régimen | Estado | Entrada | Salida | PnL | Motivo | q_action |
|---|---|---|---:|---:|---:|---:|---|---:|
| 12-16 16:49 | LONG | bear_volatile | 22 | 42,676.10 | 42,918.10 | 2.10 | signal_close | -0.184 |
| 12-16 17:59 | SHORT | volatile_range | 16 | 42,971.50 | 42,692.01 | 4.33 | take_profit | 0.000 |
| 12-16 18:39 | SHORT | quiet_range | 37 | 42,638.30 | 42,841.28 | -3.55 | stop_loss | 0.000 |
| 12-16 20:19 | LONG | bull_calm | 83 | 43,532.10 | 43,708.70 | 1.39 | signal_close | 0.000 |
| 12-17 01:10 | LONG | bull_volatile | 99 | 44,604.40 | 45,043.99 | 4.39 | take_profit | 0.118 |
| 12-17 11:00 | LONG | bull_volatile | 99 | 45,408.40 | 45,724.24 | 4.20 | take_profit | 0.368 |
| 12-17 11:25 | LONG | bull_normal | 91 | 45,769.80 | 45,563.70 | -3.61 | stop_loss | 0.000 |
| 12-17 15:45 | LONG | volatile_range | 93 | 45,512.10 | 45,837.80 | 4.43 | take_profit | 0.000 |
| 12-17 16:55 | LONG | transition | 99 | 45,776.00 | 46,020.03 | 3.00 | take_profit | 0.587 |
| 12-17 17:15 | SHORT | bull_normal | 93 | 46,111.20 | 46,386.36 | -3.47 | stop_loss | 0.000 |

## 3. Q-Table viva
- Filas con memoria: 17/100 · celdas no nulas: 25 · ε=0.2319 · episodios=38.
- Filas más marcadas (HOLD, BUY, SELL, CLOSE):
  - estado 93: [0.0, 0.702, -0.188, 0.0]
  - estado 46: [0.0, -0.309, 0.417, 0.0]
  - estado 48: [0.0, -0.126, -0.313, 0.0]
  - estado 92: [0.0, 0.0, -0.31, 0.0]
  - estado 98: [0.0, -0.285, -0.158, 0.0]
  - estado 16: [0.0, 0.0, -0.283, 0.0]
  - estado 20: [0.0, -0.283, -0.278, 0.0]
  - estado 99: [0.0, 0.0, -0.279, 0.0]

## 4. Conjeturas automáticas
- Las entradas por exploración (q_action=0) acumulan -4.74 USDT en 7 ops: la exploración aleatoria está costando dinero; candidato: `explore_with_trend_only`.
- Las operaciones contra el régimen dominante acumulan -4.84 USDT en 3 ops; candidato: `block_countertrend`.
- Hay 230 entradas vetadas por comisiones (max_fee_r=0.35): si el edge bruto es positivo, relajar max_fee_r podría aumentar muestra; se prueba en backtest.
- Peor régimen en vivo: bull_normal (2 ops, -7.08 USDT).

## 5. Backtests (simulador fiel, 45 días 5m)
Criterio de aceptación: mejora de PF y PnL en **train y test** frente al baseline, ≥15 ops en test, y PnL total superior. Todo lo demás se rechaza.

| Variante | n train | PF train | PnL train | n test | PF test | PnL test | DD test | n full | PnL full | Veredicto |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| base | 155 | 0.73 | -90.77 | 167 | 0.73 | -94.72 | 11.69% | 322 | -185.49 | BASE |
| explore_trend | 144 | 0.81 | -61.23 | 116 | 1.01 | 2.61 | 4.23% | 260 | -58.61 | PASA |
| block_countertrend | 132 | 0.69 | -90.54 | 134 | 0.95 | -14.88 | 7.26% | 266 | -105.42 | no |
| fee_0.35 | 250 | 0.71 | -162.01 | 203 | 1.09 | 40.29 | 5.62% | 453 | -121.72 | no |
| fee_0.50 | 359 | 0.51 | -408.14 | 166 | 0.61 | -103.13 | 11.23% | 525 | -511.27 | no |
| trend+block | 144 | 0.81 | -61.23 | 116 | 1.01 | 2.61 | 4.23% | 260 | -58.61 | PASA |
| trend+fee0.35 | 207 | 0.91 | -41.87 | 167 | 0.92 | -36.76 | 9.15% | 374 | -78.63 | PASA |
| block+fee0.35 | 234 | 0.80 | -100.40 | 162 | 0.55 | -176.84 | 19.42% | 396 | -277.24 | no |
| sl_0.85 | 125 | 0.57 | -124.39 | 129 | 0.85 | -43.84 | 8.74% | 254 | -168.22 | no |
| tp_0.85 | 162 | 0.66 | -114.93 | 162 | 0.85 | -46.94 | 10.02% | 324 | -161.86 | no |
| sl_1.15 | 185 | 0.74 | -100.32 | 161 | 0.46 | -202.29 | 21.1% | 346 | -302.61 | no |
| tp_1.15 | 147 | 0.83 | -55.47 | 137 | 0.91 | -28.79 | 8.52% | 284 | -84.26 | PASA |
| skip_volatile_chaos | 151 | 1.09 | 27.17 | 163 | 0.76 | -97.35 | 11.5% | 314 | -70.18 | no |
| skip_bear_volatile | 90 | 0.61 | -81.64 | 136 | 0.63 | -122.82 | 12.59% | 226 | -204.45 | no |
| skip_bull_volatile | 147 | 0.61 | -134.72 | 138 | 0.96 | -13.00 | 5.81% | 285 | -147.72 | no |
| skip_transition | 136 | 0.81 | -52.95 | 115 | 0.65 | -96.87 | 12.19% | 251 | -149.82 | no |
| skip_bad_all | 31 | 0.50 | -49.89 | 80 | 0.75 | -58.75 | 7.41% | 111 | -108.64 | no |

## 6. Cambios y verificación
- Modo: REAL.
- Config aplicada: {"ai": {"explore_with_trend_only": true}, "max_fee_r": 0.35}
- Tests: OK — ['Ran 25 tests in 1.848s', '', 'OK']
- Git: commit local OK · push OK 
- Reinicio: reiniciado

## 7. Próximos pasos / hipótesis a vigilar
- Seguir comparando cada día el forward con el backtest; si el PF forward cae por debajo de 0.85 durante 3 revisiones seguidas, replantear la exploración y el sizing.
- Revisar mañana si las operaciones contra-tendencia o exploratorias cambian tras el ajuste.

