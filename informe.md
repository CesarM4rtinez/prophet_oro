### Prueba en simulacion — Fibonacci 1m con confirmacion (sin ordenes)

- Datos de Capital.com: 19,636 velas 1m, 25/11 05:29 → 16/12 19:27 (hora El Salvador), 19 dias de mercado, 8 huecos de datos.
- Spread real: mediana $0.50, percentil 90 $0.75, 24 % del tiempo mayor a $0,50.

| Variante | Ops | Ops/dia | Acierto | $/oz por op (IC 95 %) | En R | PF | $10 al 5 % (1:200) | $10 al 5 % (1:20) |
|---|---|---|---|---|---|---|---|---|
| Sin filtro de spread | 52 | 2.7 | 27 % | +0.27 (-0.96 a +1.56) | +0.11R | 1.15 | $10.70 (caida 42 %) | $10.50 |
| Solo si spread ≤ $0,50 | 39 | 2.1 | 31 % | +0.66 (-0.81 a +2.26) | +0.26R | 1.38 | $13.81 (caida 30 %) | $11.20 |

**Veredicto:** faltan datos (39 de 100 operaciones). Backtest de referencia: ~3.5 ops/dia, acierto ~31 %, ~+0.5R por operacion.

Ultimas operaciones simuladas (hora El Salvador):

| Entrada | Lado | Precio | Salida | Motivo | $/oz | Spread |
|---|---|---|---|---|---|---|
| 16/12 10:16 | VENTA | 3,624.79 | 3,627.29 | stop | -2.50 | 0.50 |
| 16/12 08:15 | VENTA | 3,636.44 | 3,638.94 | stop | -2.50 | 0.50 |
| 16/12 03:26 | VENTA | 3,655.05 | 3,657.55 | stop | -2.50 | 0.50 |
| 15/12 13:08 | COMPRA | 3,715.01 | 3,712.51 | stop | -2.50 | 0.50 |
| 15/12 09:06 | VENTA | 3,688.76 | 3,691.26 | stop | -2.50 | 0.50 |
| 14/12 15:18 | VENTA | 3,662.32 | 3,664.82 | stop | -2.50 | 0.50 |
| 11/12 08:16 | COMPRA | 3,722.93 | 3,720.43 | stop | -2.50 | 0.50 |
| 10/12 12:19 | VENTA | 3,725.60 | 3,715.00 | objetivo | +10.60 | 0.50 |
