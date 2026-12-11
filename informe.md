### Prueba en simulacion — Fibonacci 1m con confirmacion (sin ordenes)

- Datos de Capital.com: 14,700 velas 1m, 25/11 05:29 → 10/12 23:58 (hora El Salvador), 14 dias de mercado, 6 huecos de datos.
- Spread real: mediana $0.50, percentil 90 $0.75, 25 % del tiempo mayor a $0,50.

| Variante | Ops | Ops/dia | Acierto | $/oz por op (IC 95 %) | En R | PF | $10 al 5 % (1:200) | $10 al 5 % (1:20) |
|---|---|---|---|---|---|---|---|---|
| Sin filtro de spread | 41 | 2.9 | 32 % | +0.76 (-0.69 a +2.33) | +0.31R | 1.45 | $15.32 (caida 42 %) | $11.44 |
| Solo si spread ≤ $0,50 | 32 | 2.3 | 38 % | +1.35 (-0.48 a +3.28) | +0.54R | 1.86 | $19.68 (caida 23 %) | $12.25 |

**Veredicto:** faltan datos (32 de 100 operaciones). Backtest de referencia: ~3.5 ops/dia, acierto ~31 %, ~+0.5R por operacion.

Ultimas operaciones simuladas (hora El Salvador):

| Entrada | Lado | Precio | Salida | Motivo | $/oz | Spread |
|---|---|---|---|---|---|---|
| 10/12 12:19 | VENTA | 3,725.60 | 3,715.00 | objetivo | +10.60 | 0.50 |
| 10/12 11:41 | VENTA | 3,726.10 | 3,728.60 | stop | -2.50 | 0.50 |
| 09/12 12:44 | COMPRA | 3,777.94 | 3,783.71 | objetivo | +5.77 | 0.50 |
| 09/12 08:39 | COMPRA | 3,787.52 | 3,785.02 | stop | -2.50 | 0.50 |
| 09/12 07:58 | COMPRA | 3,779.91 | 3,787.11 | objetivo | +7.20 | 0.50 |
| 09/12 07:29 | COMPRA | 3,777.23 | 3,774.73 | stop | -2.50 | 0.50 |
| 09/12 05:24 | COMPRA | 3,779.76 | 3,777.26 | stop | -2.50 | 0.50 |
| 09/12 04:18 | COMPRA | 3,784.48 | 3,781.98 | stop | -2.50 | 0.50 |
