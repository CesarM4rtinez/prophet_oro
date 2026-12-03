### Prueba en simulacion — Fibonacci 1m con confirmacion (sin ordenes)

- Datos de Capital.com: 6,966 velas 1m, 25/11 05:29 → 03/12 01:51 (hora El Salvador), 8 dias de mercado, 4 huecos de datos.
- Spread real: mediana $0.50, percentil 90 $0.75, 22 % del tiempo mayor a $0,50.

| Variante | Ops | Ops/dia | Acierto | $/oz por op (IC 95 %) | En R | PF | $10 al 5 % (1:200) | $10 al 5 % (1:20) |
|---|---|---|---|---|---|---|---|---|
| Sin filtro de spread | 26 | 3.2 | 31 % | +0.53 (-1.06 a +2.45) | +0.21R | 1.31 | $11.73 (caida 36 %) | $10.61 |
| Solo si spread ≤ $0,50 | 20 | 2.5 | 40 % | +1.44 (-0.63 a +3.76) | +0.57R | 1.96 | $15.84 (caida 14 %) | $11.46 |

**Veredicto:** faltan datos (20 de 100 operaciones). Backtest de referencia: ~3.5 ops/dia, acierto ~31 %, ~+0.5R por operacion.

Ultimas operaciones simuladas (hora El Salvador):

| Entrada | Lado | Precio | Salida | Motivo | $/oz | Spread |
|---|---|---|---|---|---|---|
| 02/12 21:32 | COMPRA | 3,668.53 | 3,666.03 | stop | -2.50 | 0.50 |
| 02/12 14:51 | COMPRA | 3,667.33 | 3,664.83 | stop | -2.50 | 0.50 |
| 02/12 12:30 | COMPRA | 3,652.93 | 3,658.46 | objetivo | +5.53 | 0.50 |
| 02/12 10:31 | COMPRA | 3,646.63 | 3,644.13 | stop | -2.50 | 0.50 |
| 01/12 20:21 | VENTA | 3,578.75 | 3,581.25 | stop | -2.50 | 0.37 |
| 30/11 20:31 | VENTA | 3,597.98 | 3,600.48 | stop | -2.50 | 0.50 |
| 30/11 15:40 | COMPRA | 3,627.06 | 3,631.87 | objetivo | +4.81 | 0.50 |
| 30/11 12:19 | COMPRA | 3,638.31 | 3,635.81 | stop | -2.50 | 0.50 |
