### Prueba en simulacion — Fibonacci 1m con confirmacion (sin ordenes)

- Datos de Capital.com: 18,592 velas 1m, 25/11 05:29 → 16/12 01:02 (hora El Salvador), 19 dias de mercado, 8 huecos de datos.
- Spread real: mediana $0.50, percentil 90 $0.75, 25 % del tiempo mayor a $0,50.

| Variante | Ops | Ops/dia | Acierto | $/oz por op (IC 95 %) | En R | PF | $10 al 5 % (1:200) | $10 al 5 % (1:20) |
|---|---|---|---|---|---|---|---|---|
| Sin filtro de spread | 49 | 2.6 | 29 % | +0.44 (-0.89 a +1.80) | +0.18R | 1.25 | $12.42 (caida 42 %) | $10.87 |
| Solo si spread ≤ $0,50 | 36 | 1.9 | 33 % | +0.92 (-0.65 a +2.64) | +0.37R | 1.55 | $16.08 (caida 23 %) | $11.65 |

**Veredicto:** faltan datos (36 de 100 operaciones). Backtest de referencia: ~3.5 ops/dia, acierto ~31 %, ~+0.5R por operacion.

Ultimas operaciones simuladas (hora El Salvador):

| Entrada | Lado | Precio | Salida | Motivo | $/oz | Spread |
|---|---|---|---|---|---|---|
| 15/12 13:08 | COMPRA | 3,715.01 | 3,712.51 | stop | -2.50 | 0.50 |
| 15/12 09:06 | VENTA | 3,688.76 | 3,691.26 | stop | -2.50 | 0.50 |
| 14/12 15:18 | VENTA | 3,662.32 | 3,664.82 | stop | -2.50 | 0.50 |
| 11/12 08:16 | COMPRA | 3,722.93 | 3,720.43 | stop | -2.50 | 0.50 |
| 10/12 12:19 | VENTA | 3,725.60 | 3,715.00 | objetivo | +10.60 | 0.50 |
| 10/12 11:41 | VENTA | 3,726.10 | 3,728.60 | stop | -2.50 | 0.50 |
| 09/12 12:44 | COMPRA | 3,777.94 | 3,783.71 | objetivo | +5.77 | 0.50 |
| 09/12 08:39 | COMPRA | 3,787.52 | 3,785.02 | stop | -2.50 | 0.50 |
