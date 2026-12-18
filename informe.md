### Prueba en simulacion — Fibonacci 1m con confirmacion (sin ordenes)

- Datos de Capital.com: 21,437 velas 1m, 25/11 05:29 → 18/12 02:29 (hora El Salvador), 21 dias de mercado, 8 huecos de datos.
- Spread real: mediana $0.50, percentil 90 $0.75, 23 % del tiempo mayor a $0,50.

| Variante | Ops | Ops/dia | Acierto | $/oz por op (IC 95 %) | En R | PF | $10 al 5 % (1:200) | $10 al 5 % (1:20) |
|---|---|---|---|---|---|---|---|---|
| Sin filtro de spread | 56 | 2.7 | 29 % | +0.47 (-0.71 a +1.80) | +0.19R | 1.26 | $13.18 (caida 42 %) | $11.05 |
| Solo si spread ≤ $0,50 | 43 | 2.0 | 33 % | +0.88 (-0.55 a +2.44) | +0.35R | 1.52 | $17.00 (caida 30 %) | $11.93 |

**Veredicto:** faltan datos (43 de 100 operaciones). Backtest de referencia: ~3.5 ops/dia, acierto ~31 %, ~+0.5R por operacion.

Ultimas operaciones simuladas (hora El Salvador):

| Entrada | Lado | Precio | Salida | Motivo | $/oz | Spread |
|---|---|---|---|---|---|---|
| 17/12 08:31 | COMPRA | 3,670.06 | 3,667.56 | stop | -2.50 | 0.50 |
| 17/12 06:47 | COMPRA | 3,684.85 | 3,682.35 | stop | -2.50 | 0.50 |
| 17/12 06:04 | COMPRA | 3,678.37 | 3,685.89 | objetivo | +7.52 | 0.50 |
| 17/12 03:12 | COMPRA | 3,677.12 | 3,686.69 | objetivo | +9.57 | 0.50 |
| 16/12 10:16 | VENTA | 3,624.79 | 3,627.29 | stop | -2.50 | 0.50 |
| 16/12 08:15 | VENTA | 3,636.44 | 3,638.94 | stop | -2.50 | 0.50 |
| 16/12 03:26 | VENTA | 3,655.05 | 3,657.55 | stop | -2.50 | 0.50 |
| 15/12 13:08 | COMPRA | 3,715.01 | 3,712.51 | stop | -2.50 | 0.50 |
