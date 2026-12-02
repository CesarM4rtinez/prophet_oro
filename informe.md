### Prueba en simulacion — Fibonacci 1m con confirmacion (sin ordenes)

- Datos de Capital.com: 5,967 velas 1m, 25/11 05:29 → 01/12 23:55 (hora El Salvador), 6 dias de mercado, 3 huecos de datos.
- Spread real: mediana $0.50, percentil 90 $0.75, 22 % del tiempo mayor a $0,50.

| Variante | Ops | Ops/dia | Acierto | $/oz por op (IC 95 %) | En R | PF | $10 al 5 % (1:200) | $10 al 5 % (1:20) |
|---|---|---|---|---|---|---|---|---|
| Sin filtro de spread | 21 | 3.5 | 33 % | +0.87 (-1.10 a +3.01) | +0.35R | 1.52 | $12.92 (caida 30 %) | $10.83 |
| Solo si spread ≤ $0,50 | 16 | 2.7 | 44 % | +1.92 (-0.63 a +4.65) | +0.77R | 2.36 | $16.65 (caida 14 %) | $11.58 |

**Veredicto:** faltan datos (16 de 100 operaciones). Backtest de referencia: ~3.5 ops/dia, acierto ~31 %, ~+0.5R por operacion.

Ultimas operaciones simuladas (hora El Salvador):

| Entrada | Lado | Precio | Salida | Motivo | $/oz | Spread |
|---|---|---|---|---|---|---|
| 01/12 20:21 | VENTA | 3,578.75 | 3,581.25 | stop | -2.50 | 0.37 |
| 30/11 20:31 | VENTA | 3,597.98 | 3,600.48 | stop | -2.50 | 0.50 |
| 30/11 15:40 | COMPRA | 3,627.06 | 3,631.87 | objetivo | +4.81 | 0.50 |
| 30/11 12:19 | COMPRA | 3,638.31 | 3,635.81 | stop | -2.50 | 0.50 |
| 30/11 11:40 | COMPRA | 3,632.56 | 3,642.24 | objetivo | +9.68 | 0.50 |
| 29/11 22:27 | COMPRA | 3,667.99 | 3,674.91 | objetivo | +6.92 | 0.50 |
| 29/11 19:18 | COMPRA | 3,688.01 | 3,685.51 | stop | -2.50 | 0.50 |
| 27/11 05:17 | COMPRA | 3,676.61 | 3,674.11 | stop | -2.50 | 0.50 |
