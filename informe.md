### Prueba en simulacion — Fibonacci 1m con confirmacion (sin ordenes)

- Datos de Capital.com: 13,701 velas 1m, 25/11 05:29 → 10/12 04:31 (hora El Salvador), 14 dias de mercado, 6 huecos de datos.
- Spread real: mediana $0.50, percentil 90 $0.75, 24 % del tiempo mayor a $0,50.

| Variante | Ops | Ops/dia | Acierto | $/oz por op (IC 95 %) | En R | PF | $10 al 5 % (1:200) | $10 al 5 % (1:20) |
|---|---|---|---|---|---|---|---|---|
| Sin filtro de spread | 38 | 2.7 | 32 % | +0.68 (-0.83 a +2.23) | +0.27R | 1.40 | $14.07 (caida 42 %) | $11.21 |
| Solo si spread ≤ $0,50 | 30 | 2.1 | 37 % | +1.17 (-0.53 a +3.01) | +0.47R | 1.74 | $17.14 (caida 23 %) | $11.77 |

**Veredicto:** faltan datos (30 de 100 operaciones). Backtest de referencia: ~3.5 ops/dia, acierto ~31 %, ~+0.5R por operacion.

Ultimas operaciones simuladas (hora El Salvador):

| Entrada | Lado | Precio | Salida | Motivo | $/oz | Spread |
|---|---|---|---|---|---|---|
| 09/12 12:44 | COMPRA | 3,777.94 | 3,783.71 | objetivo | +5.77 | 0.50 |
| 09/12 08:39 | COMPRA | 3,787.52 | 3,785.02 | stop | -2.50 | 0.50 |
| 09/12 07:58 | COMPRA | 3,779.91 | 3,787.11 | objetivo | +7.20 | 0.50 |
| 09/12 07:29 | COMPRA | 3,777.23 | 3,774.73 | stop | -2.50 | 0.50 |
| 09/12 05:24 | COMPRA | 3,779.76 | 3,777.26 | stop | -2.50 | 0.50 |
| 09/12 04:18 | COMPRA | 3,784.48 | 3,781.98 | stop | -2.50 | 0.50 |
| 04/12 09:08 | COMPRA | 3,721.92 | 3,719.42 | stop | -2.50 | 0.50 |
| 04/12 06:56 | VENTA | 3,650.69 | 3,639.85 | objetivo | +10.84 | 0.50 |
