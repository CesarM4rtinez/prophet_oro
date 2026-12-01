### Prueba en simulacion — Fibonacci 1m con confirmacion (sin ordenes)

- Datos de Capital.com: 4,968 velas 1m, 25/11 05:29 → 01/12 01:03 (hora El Salvador), 6 dias de mercado, 2 huecos de datos.
- Spread real: mediana $0.50, percentil 90 $0.75, 15 % del tiempo mayor a $0,50.

| Variante | Ops | Ops/dia | Acierto | $/oz por op (IC 95 %) | En R | PF | $10 al 5 % (1:200) | $10 al 5 % (1:20) |
|---|---|---|---|---|---|---|---|---|
| Sin filtro de spread | 16 | 2.7 | 44 % | +1.92 (-0.63 a +4.65) | +0.77R | 2.36 | $16.65 (caida 14 %) | $11.58 |
| Solo si spread ≤ $0,50 | 15 | 2.5 | 47 % | +2.21 (-0.36 a +4.90) | +0.89R | 2.66 | $17.50 (caida 14 %) | $11.73 |

**Veredicto:** faltan datos (15 de 100 operaciones). Backtest de referencia: ~3.5 ops/dia, acierto ~31 %, ~+0.5R por operacion.

Ultimas operaciones simuladas (hora El Salvador):

| Entrada | Lado | Precio | Salida | Motivo | $/oz | Spread |
|---|---|---|---|---|---|---|
| 30/11 20:31 | VENTA | 3,597.98 | 3,600.48 | stop | -2.50 | 0.50 |
| 30/11 15:40 | COMPRA | 3,627.06 | 3,631.87 | objetivo | +4.81 | 0.50 |
| 30/11 12:19 | COMPRA | 3,638.31 | 3,635.81 | stop | -2.50 | 0.50 |
| 30/11 11:40 | COMPRA | 3,632.56 | 3,642.24 | objetivo | +9.68 | 0.50 |
| 29/11 22:27 | COMPRA | 3,667.99 | 3,674.91 | objetivo | +6.92 | 0.50 |
| 29/11 19:18 | COMPRA | 3,688.01 | 3,685.51 | stop | -2.50 | 0.50 |
| 27/11 05:17 | COMPRA | 3,676.61 | 3,674.11 | stop | -2.50 | 0.50 |
| 27/11 00:42 | COMPRA | 3,648.29 | 3,659.40 | objetivo | +11.11 | 0.50 |
