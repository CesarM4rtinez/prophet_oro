### Prueba en simulacion — Fibonacci 1m con confirmacion (sin ordenes)

- Datos de Capital.com: 11,440 velas 1m, 25/11 05:29 → 08/12 12:48 (hora El Salvador), 12 dias de mercado, 6 huecos de datos.
- Spread real: mediana $0.50, percentil 90 $0.75, 25 % del tiempo mayor a $0,50.

| Variante | Ops | Ops/dia | Acierto | $/oz por op (IC 95 %) | En R | PF | $10 al 5 % (1:200) | $10 al 5 % (1:20) |
|---|---|---|---|---|---|---|---|---|
| Sin filtro de spread | 34 | 2.8 | 29 % | +0.52 (-1.00 a +2.22) | +0.21R | 1.30 | $12.22 (caida 42 %) | $10.81 |
| Solo si spread ≤ $0,50 | 25 | 2.1 | 36 % | +1.18 (-0.70 a +3.21) | +0.47R | 1.74 | $15.70 (caida 22 %) | $11.51 |

**Veredicto:** faltan datos (25 de 100 operaciones). Backtest de referencia: ~3.5 ops/dia, acierto ~31 %, ~+0.5R por operacion.

Ultimas operaciones simuladas (hora El Salvador):

| Entrada | Lado | Precio | Salida | Motivo | $/oz | Spread |
|---|---|---|---|---|---|---|
| 08/12 12:14 | COMPRA | 3,772.80 | 3,770.30 | stop | -2.50 | 0.16 |
| 04/12 09:08 | COMPRA | 3,721.92 | 3,719.42 | stop | -2.50 | 0.50 |
| 04/12 06:56 | VENTA | 3,650.69 | 3,639.85 | objetivo | +10.84 | 0.50 |
| 04/12 03:40 | VENTA | 3,638.56 | 3,641.06 | stop | -2.50 | 0.50 |
| 03/12 14:03 | COMPRA | 3,761.76 | 3,759.26 | stop | -2.50 | 0.50 |
| 02/12 21:32 | COMPRA | 3,668.53 | 3,666.03 | stop | -2.50 | 0.50 |
| 02/12 14:51 | COMPRA | 3,667.33 | 3,664.83 | stop | -2.50 | 0.50 |
| 02/12 12:30 | COMPRA | 3,652.93 | 3,658.46 | objetivo | +5.53 | 0.50 |
