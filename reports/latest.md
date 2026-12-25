# BOT55AI · Revisión diaria 2026-12-25 (00:00 UTC)

## 1. Resumen ejecutivo
- Cuenta: **968.68 USDT** · 73 operaciones cerradas · acierto 42.5% · PF **0.87** · PnL **-20.06 USDT** · DD máx 4.69%.
- Posición abierta: no · régimen bull_calm · estado 82 · ε 0.1734.
- Cambio aplicado: **skip_volatile_range** — no abrir nuevas entradas en volatile_range (negativo en train).
- Backtest: 12959 velas 5m (2026-11-10 → 2026-12-24); corte train/test 2026-12-09T10:20 UTC.

## 2. Operaciones en vivo
- Totales: n=73, ganadas=31, acierto=42.5%, PF=0.87, PnL=-20.06, media=-0.275/op, DD=4.69%.
- **Exploración (q_action=0)**: n=16, PnL=4.82, acierto=50.0%.
- **Aprendidas (q_action≠0)**: n=57, PnL=-24.88, acierto=40.4%.
- **Contra-tendencia** (SHORT en bull_* o LONG en bear_*): n=3, PnL=-4.84, acierto=33.3%.
- Vetos por comisiones (max_fee_r): **61** entradas omitidas en el log.

### Por régimen (peor primero)
| Régimen | n | PnL | Acierto |
|---|---:|---:|---:|
| transition | 22 | -56.18 | 13.6% |
| bull_normal | 8 | -14.54 | 25.0% |
| volatile_range | 7 | -3.77 | 42.9% |
| bull_calm | 1 | 1.39 | 100.0% |
| quiet_range | 4 | 5.84 | 50.0% |
| bear_volatile | 16 | 15.21 | 56.2% |
| bull_volatile | 15 | 31.99 | 73.3% |

### Por lado / motivo
| Lado | n | PnL | Acierto | | Motivo | n | PnL | Acierto |
|---|---:|---:|---:|---|---|---:|---:|---:|
| SHORT | 33 | -44.96 | 27.3% | | stop_loss | 41 | -154.84 | 0.0% |
| LONG | 40 | 24.9 | 55.0% | | signal_close | 3 | 1.87 | 66.7% |
|  |  |  | % | | take_profit | 29 | 132.9 | 100.0% |

### Últimas operaciones
| Entrada (UTC) | Lado | Régimen | Estado | Entrada | Salida | PnL | Motivo | q_action |
|---|---|---|---:|---:|---:|---:|---|---:|
| 12-24 08:49 | LONG | bull_volatile | 93 | 47,960.00 | 48,260.10 | 4.06 | take_profit | 0.473 |
| 12-24 09:44 | LONG | bull_normal | 88 | 48,205.00 | 48,482.22 | 4.01 | take_profit | 0.392 |
| 12-24 13:15 | LONG | transition | 46 | 48,522.50 | 48,354.75 | -3.77 | stop_loss | 0.603 |
| 12-24 14:45 | LONG | transition | 98 | 48,456.70 | 48,674.58 | 3.96 | take_profit | 0.038 |
| 12-24 15:25 | LONG | transition | 41 | 49,442.50 | 49,056.02 | -3.30 | stop_loss | -0.646 |
| 12-24 18:25 | SHORT | bear_volatile | 16 | 48,849.80 | 48,503.57 | 4.38 | take_profit | 0.018 |
| 12-24 18:55 | SHORT | transition | 79 | 48,605.70 | 48,930.59 | -3.37 | stop_loss | -0.283 |
| 12-24 22:35 | LONG | bull_normal | 88 | 49,229.90 | 49,062.11 | -6.29 | stop_loss | 0.000 |
| 12-24 22:40 | LONG | bull_normal | 87 | 49,059.20 | 48,882.60 | -6.17 | stop_loss | 0.000 |
| 12-24 22:45 | LONG | bull_normal | 83 | 48,900.10 | 49,258.99 | 8.29 | take_profit | 0.362 |

## 3. Q-Table viva
- Filas con memoria: 24/100 · celdas no nulas: 34 · ε=0.1734 · episodios=96.
- Filas más marcadas (HOLD, BUY, SELL, CLOSE):
  - estado 20: [0.0, -0.283, -0.966, 0.0]
  - estado 98: [0.0, -0.854, -0.158, 0.0]
  - estado 22: [0.0, -0.163, -0.695, 0.0]
  - estado 87: [0.0, 0.686, 0.0, 0.0]
  - estado 97: [0.0, 0.678, 0.0, 0.0]
  - estado 21: [0.0, -0.021, -0.606, 0.0]
  - estado 15: [0.0, -0.271, -0.55, 0.0]
  - estado 16: [0.0, 0.0, -0.53, 0.0]

## 4. Conjeturas automáticas
- Las operaciones contra el régimen dominante acumulan -4.84 USDT en 3 ops; candidato: `block_countertrend`.
- Hay 61 entradas vetadas por comisiones (max_fee_r=0.35): si el edge bruto es positivo, relajar max_fee_r podría aumentar muestra; se prueba en backtest.
- Peor régimen en vivo: transition (22 ops, -56.18 USDT).

## 5. Backtests (simulador fiel, 45 días 5m)
Criterio de aceptación: mejora de PF y PnL en **train y test** frente al baseline, ≥15 ops en test, y PnL total superior. Todo lo demás se rechaza.

| Variante | n train | PF train | PnL train | n test | PF test | PnL test | DD test | n full | PnL full | Veredicto |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| base | 279 | 0.81 | -132.49 | 111 | 0.80 | -48.70 | 6.62% | 390 | -181.19 | BASE |
| explore_trend | 279 | 0.81 | -132.49 | 111 | 0.80 | -48.70 | 6.62% | 390 | -181.19 | no |
| block_countertrend | 279 | 0.81 | -132.49 | 111 | 0.80 | -48.70 | 6.62% | 390 | -181.19 | no |
| fee_0.35 | 279 | 0.81 | -132.49 | 111 | 0.80 | -48.70 | 6.62% | 390 | -181.19 | no |
| fee_0.50 | 321 | 0.68 | -280.09 | 142 | 0.81 | -54.21 | 7.28% | 463 | -334.30 | no |
| trend+block | 279 | 0.81 | -132.49 | 111 | 0.80 | -48.70 | 6.62% | 390 | -181.19 | no |
| trend+fee0.35 | 279 | 0.81 | -132.49 | 111 | 0.80 | -48.70 | 6.62% | 390 | -181.19 | no |
| block+fee0.35 | 279 | 0.81 | -132.49 | 111 | 0.80 | -48.70 | 6.62% | 390 | -181.19 | no |
| sl_0.85 | 267 | 0.95 | -31.11 | 100 | 0.80 | -50.46 | 6.99% | 367 | -81.56 | no |
| tp_0.85 | 274 | 0.80 | -128.45 | 119 | 0.63 | -98.58 | 10.19% | 393 | -227.03 | no |
| sl_1.15 | 289 | 0.94 | -38.92 | 114 | 0.71 | -87.22 | 9.85% | 403 | -126.15 | no |
| tp_1.15 | 252 | 0.83 | -112.22 | 106 | 0.76 | -60.14 | 7.64% | 358 | -172.36 | no |
| skip_bull_volatile | 237 | 0.82 | -112.13 | 93 | 0.67 | -82.50 | 10.3% | 330 | -194.63 | no |
| skip_volatile_range | 281 | 0.94 | -42.42 | 101 | 0.90 | -24.55 | 6.7% | 382 | -66.97 | PASA |
| skip_bear_normal | 264 | 0.88 | -74.96 | 103 | 0.69 | -72.18 | 8.81% | 367 | -147.15 | no |
| skip_bull_normal | 262 | 0.94 | -38.02 | 113 | 0.89 | -27.54 | 4.46% | 375 | -65.56 | PASA |
| skip_transition | 273 | 0.93 | -46.18 | 115 | 0.84 | -44.27 | 7.54% | 388 | -90.44 | PASA |
| skip_bull_calm | 259 | 0.85 | -93.17 | 102 | 0.62 | -95.37 | 10.73% | 361 | -188.55 | no |
| skip_bear_calm | 277 | 0.86 | -93.09 | 109 | 0.74 | -63.88 | 7.25% | 386 | -156.97 | no |
| skip_bad_all | 145 | 0.94 | -16.06 | 65 | 0.50 | -78.16 | 8.34% | 210 | -94.22 | no |

## 6. Cambios y verificación
- Modo: REVIEW-ONLY (bot congelado).
- Config aplicada: {"ai": {"skip_regimes": ["volatile_range"]}}
- Tests: OK — ['Ran 25 tests in 4.839s', '', 'OK']
- Git: commit local OK · push NO (To https://github.com/atenciaj/Bot55AI.git
 ! [rejected]        HEAD -> main (non-fast-forward)
error: failed to push some refs to 'https://github.com/atenciaj/Bot55AI.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. If you want to integrate the remote changes,
hint: use 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.)
- Reinicio: omitido (review-only)

## 7. Próximos pasos / hipótesis a vigilar
- Seguir comparando cada día el forward con el backtest; si el PF forward cae por debajo de 0.85 durante 3 revisiones seguidas, replantear la exploración y el sizing.
- Revisar mañana si las operaciones contra-tendencia o exploratorias cambian tras el ajuste.

