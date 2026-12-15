### Prueba en simulacion — Fibonacci 1m con confirmacion (sin ordenes)

- Datos de Capital.com: 17,593 velas 1m, 25/11 05:29 → 15/12 06:49 (hora El Salvador), 18 dias de mercado, 8 huecos de datos.
- Spread real: mediana $0.50, percentil 90 $0.75, 25 % del tiempo mayor a $0,50.

| Variante | Ops | Ops/dia | Acierto | $/oz por op (IC 95 %) | En R | PF | $10 al 5 % (1:200) | $10 al 5 % (1:20) |
|---|---|---|---|---|---|---|---|---|
| Sin filtro de spread | 46 | 2.6 | 30 % | +0.63 (-0.77 a +2.13) | +0.25R | 1.36 | $14.45 (caida 42 %) | $11.30 |
| Solo si spread ≤ $0,50 | 34 | 1.9 | 35 % | +1.12 (-0.54 a +2.84) | +0.45R | 1.69 | $17.78 (caida 23 %) | $11.95 |

**Veredicto:** faltan datos (34 de 100 operaciones). Backtest de referencia: ~3.5 ops/dia, acierto ~31 %, ~+0.5R por operacion.

Ultimas operaciones simuladas (hora El Salvador):

| Entrada | Lado | Precio | Salida | Motivo | $/oz | Spread |
|---|---|---|---|---|---|---|
| 14/12 15:18 | VENTA | 3,662.32 | 3,664.82 | stop | -2.50 | 0.50 |
| 11/12 08:16 | COMPRA | 3,722.93 | 3,720.43 | stop | -2.50 | 0.50 |
| 10/12 12:19 | VENTA | 3,725.60 | 3,715.00 | objetivo | +10.60 | 0.50 |
| 10/12 11:41 | VENTA | 3,726.10 | 3,728.60 | stop | -2.50 | 0.50 |
| 09/12 12:44 | COMPRA | 3,777.94 | 3,783.71 | objetivo | +5.77 | 0.50 |
| 09/12 08:39 | COMPRA | 3,787.52 | 3,785.02 | stop | -2.50 | 0.50 |
| 09/12 07:58 | COMPRA | 3,779.91 | 3,787.11 | objetivo | +7.20 | 0.50 |
| 09/12 07:29 | COMPRA | 3,777.23 | 3,774.73 | stop | -2.50 | 0.50 |
