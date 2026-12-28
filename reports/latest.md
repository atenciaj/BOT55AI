# BOT55AI · Revisión diaria 2026-12-28 (00:00 UTC)

## 1. Resumen ejecutivo
- Cuenta: **971.10 USDT** · 95 operaciones cerradas · acierto 43.2% · PF **0.91** · PnL **-17.64 USDT** · DD máx 4.69%.
- Posición abierta: no · régimen bear_volatile · estado 22 · ε 0.1553.
- Cambio aplicado: **sl_1.15** — multiplicar todos los stops por 1.15.
- Backtest: 12959 velas 5m (2026-11-13 → 2026-12-27); corte train/test 2026-12-12T10:20 UTC.

## 2. Operaciones en vivo
- Totales: n=95, ganadas=41, acierto=43.2%, PF=0.91, PnL=-17.64, media=-0.186/op, DD=4.69%.
- **Exploración (q_action=0)**: n=19, PnL=2.80, acierto=47.4%.
- **Aprendidas (q_action≠0)**: n=76, PnL=-20.44, acierto=42.1%.
- **Contra-tendencia** (SHORT en bull_* o LONG en bear_*): n=3, PnL=-4.84, acierto=33.3%.
- Vetos por comisiones (max_fee_r): **19** entradas omitidas en el log.

### Por régimen (peor primero)
| Régimen | n | PnL | Acierto |
|---|---:|---:|---:|
| transition | 28 | -70.58 | 14.3% |
| bull_normal | 8 | -14.54 | 25.0% |
| volatile_range | 8 | -7.31 | 37.5% |
| bear_calm | 1 | -6.48 | 0.0% |
| bull_calm | 1 | 1.39 | 100.0% |
| quiet_range | 4 | 5.84 | 50.0% |
| bear_normal | 1 | 7.99 | 100.0% |
| bear_volatile | 22 | 28.34 | 59.1% |
| bull_volatile | 22 | 37.69 | 68.2% |

### Por lado / motivo
| Lado | n | PnL | Acierto | | Motivo | n | PnL | Acierto |
|---|---:|---:|---:|---|---|---:|---:|---:|
| SHORT | 43 | -37.51 | 32.6% | | stop_loss | 53 | -201.11 | 0.0% |
| LONG | 52 | 19.87 | 51.9% | | signal_close | 3 | 1.87 | 66.7% |
|  |  |  | % | | take_profit | 39 | 181.6 | 100.0% |

### Últimas operaciones
| Entrada (UTC) | Lado | Régimen | Estado | Entrada | Salida | PnL | Motivo | q_action |
|---|---|---|---:|---:|---:|---:|---|---:|
| 12-27 09:24 | LONG | bull_volatile | 97 | 49,844.60 | 49,698.67 | -3.90 | stop_loss | -1.050 |
| 12-27 09:34 | LONG | transition | 93 | 49,671.70 | 49,923.35 | 3.87 | take_profit | 0.502 |
| 12-27 12:19 | LONG | transition | 46 | 49,836.90 | 49,679.20 | -3.83 | stop_loss | 0.698 |
| 12-27 14:00 | SHORT | transition | 73 | 49,567.30 | 49,753.03 | -3.67 | stop_loss | -0.606 |
| 12-27 14:59 | LONG | bull_volatile | 94 | 49,817.50 | 50,150.93 | 4.09 | take_profit | 0.335 |
| 12-27 18:25 | LONG | transition | 51 | 50,189.80 | 50,022.82 | -3.77 | stop_loss | 0.686 |
| 12-27 21:14 | SHORT | bear_volatile | 20 | 49,818.00 | 49,543.04 | 3.94 | take_profit | -0.120 |
| 12-27 21:35 | SHORT | bear_volatile | 17 | 49,598.70 | 49,804.80 | -3.60 | stop_loss | -0.833 |
| 12-27 22:19 | SHORT | bear_volatile | 21 | 49,857.00 | 49,560.60 | 4.01 | take_profit | 0.257 |
| 12-27 22:30 | SHORT | bear_volatile | 20 | 49,606.40 | 49,276.64 | 4.11 | take_profit | -1.034 |

## 3. Q-Table viva
- Filas con memoria: 27/100 · celdas no nulas: 37 · ε=0.1553 · episodios=118.
- Filas más marcadas (HOLD, BUY, SELL, CLOSE):
  - estado 20: [0.0, -0.283, -1.315, 0.0]
  - estado 98: [0.0, -1.241, -0.158, 0.0]
  - estado 22: [0.0, -0.163, -0.695, 0.0]
  - estado 87: [0.0, 0.686, 0.0, 0.0]
  - estado 21: [0.0, -0.021, -0.677, 0.0]
  - estado 99: [0.0, -0.601, -0.279, 0.0]
  - estado 97: [0.0, 0.554, 0.0, 0.0]
  - estado 15: [0.0, -0.271, -0.55, 0.0]

## 4. Conjeturas automáticas
- Las operaciones contra el régimen dominante acumulan -4.84 USDT en 3 ops; candidato: `block_countertrend`.
- Hay 19 entradas vetadas por comisiones (max_fee_r=0.35): si el edge bruto es positivo, relajar max_fee_r podría aumentar muestra; se prueba en backtest.
- Peor régimen en vivo: transition (28 ops, -70.58 USDT).

## 5. Backtests (simulador fiel, 45 días 5m)
Criterio de aceptación: mejora de PF y PnL en **train y test** frente al baseline, ≥15 ops en test, y PnL total superior. Todo lo demás se rechaza.

| Variante | n train | PF train | PnL train | n test | PF test | PnL test | DD test | n full | PnL full | Veredicto |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| base | 278 | 0.79 | -149.82 | 111 | 0.94 | -13.97 | 4.95% | 389 | -163.79 | BASE |
| explore_trend | 278 | 0.79 | -149.82 | 111 | 0.94 | -13.97 | 4.95% | 389 | -163.79 | no |
| block_countertrend | 278 | 0.79 | -149.82 | 111 | 0.94 | -13.97 | 4.95% | 389 | -163.79 | no |
| fee_0.35 | 278 | 0.79 | -149.82 | 111 | 0.94 | -13.97 | 4.95% | 389 | -163.79 | no |
| fee_0.50 | 334 | 0.72 | -248.83 | 118 | 0.64 | -93.75 | 11.64% | 452 | -342.58 | no |
| trend+block | 278 | 0.79 | -149.82 | 111 | 0.94 | -13.97 | 4.95% | 389 | -163.79 | no |
| trend+fee0.35 | 278 | 0.79 | -149.82 | 111 | 0.94 | -13.97 | 4.95% | 389 | -163.79 | no |
| block+fee0.35 | 278 | 0.79 | -149.82 | 111 | 0.94 | -13.97 | 4.95% | 389 | -163.79 | no |
| sl_0.85 | 252 | 0.83 | -108.43 | 102 | 0.77 | -55.50 | 8.87% | 354 | -163.93 | no |
| tp_0.85 | 291 | 0.85 | -101.48 | 98 | 0.85 | -28.58 | 5.17% | 389 | -130.06 | no |
| sl_1.15 | 286 | 0.82 | -122.04 | 123 | 0.97 | -7.46 | 4.74% | 409 | -129.50 | PASA |
| tp_1.15 | 250 | 0.80 | -132.37 | 103 | 0.81 | -43.78 | 7.04% | 353 | -176.14 | no |
| skip_bull_volatile | 241 | 0.77 | -152.87 | 78 | 0.86 | -24.99 | 5.58% | 319 | -177.86 | no |
| skip_bear_volatile | 178 | 0.76 | -133.32 | 78 | 0.97 | -5.44 | 3.29% | 256 | -138.76 | no |
| skip_bull_normal | 257 | 0.80 | -119.77 | 110 | 0.77 | -52.79 | 6.05% | 367 | -172.56 | no |
| skip_transition | 272 | 0.82 | -120.56 | 114 | 0.74 | -65.78 | 9.69% | 386 | -186.34 | no |
| skip_bear_normal | 252 | 0.86 | -83.60 | 109 | 0.73 | -65.96 | 7.84% | 361 | -149.56 | no |
| skip_bull_calm | 259 | 0.76 | -155.44 | 114 | 0.79 | -50.16 | 5.14% | 373 | -205.61 | no |
| skip_bear_calm | 266 | 0.80 | -129.84 | 119 | 0.94 | -15.07 | 5.83% | 385 | -144.91 | no |
| skip_bad_all | 0 | — | 0.00 | 0 | — | 0.00 | 0.0% | 0 | 0.00 | no |

## 6. Cambios y verificación
- Modo: REVIEW-ONLY (bot congelado).
- Config aplicada: {"ai": {"sl_scale": 1.15}}
- Tests: OK — ['Ran 25 tests in 4.598s', '', 'OK']
- Git: commit local OK · push OK 
- Reinicio: omitido (review-only)

## 7. Próximos pasos / hipótesis a vigilar
- Seguir comparando cada día el forward con el backtest; si el PF forward cae por debajo de 0.85 durante 3 revisiones seguidas, replantear la exploración y el sizing.
- Revisar mañana si las operaciones contra-tendencia o exploratorias cambian tras el ajuste.

