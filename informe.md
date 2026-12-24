### Prueba en simulacion — Fibonacci 1m con confirmacion (sin ordenes)

- Datos de Capital.com: 27,484 velas 1m, 25/11 05:29 → 24/12 11:20 (hora El Salvador), 26 dias de mercado, 9 huecos de datos.
- Spread real: mediana $0.50, percentil 90 $0.75, 21 % del tiempo mayor a $0,50.

| Variante | Ops | Ops/dia | Acierto | $/oz por op (IC 95 %) | En R | PF | $10 al 5 % (1:200) | $10 al 5 % (1:20) |
|---|---|---|---|---|---|---|---|---|
| Sin filtro de spread | 70 | 2.7 | 29 % | +0.25 (-0.79 a +1.34) | +0.10R | 1.14 | $10.85 (caida 48 %) | $10.56 |
| Solo si spread ≤ $0,50 | 56 | 2.2 | 34 % | +0.71 (-0.49 a +1.99) | +0.28R | 1.43 | $17.17 (caida 30 %) | $12.04 |

**Veredicto:** faltan datos (56 de 100 operaciones). Backtest de referencia: ~3.5 ops/dia, acierto ~31 %, ~+0.5R por operacion.

Ultimas operaciones simuladas (hora El Salvador):

| Entrada | Lado | Precio | Salida | Motivo | $/oz | Spread |
|---|---|---|---|---|---|---|
| 24/12 05:34 | COMPRA | 3,646.59 | 3,644.09 | stop | -2.50 | 0.50 |
| 24/12 02:40 | COMPRA | 3,654.95 | 3,659.57 | objetivo | +4.62 | 0.50 |
| 24/12 01:22 | COMPRA | 3,654.32 | 3,651.82 | stop | -2.50 | 0.50 |
| 23/12 23:36 | COMPRA | 3,647.10 | 3,650.00 | objetivo | +2.90 | 0.50 |
| 23/12 22:12 | COMPRA | 3,635.00 | 3,639.72 | objetivo | +4.72 | 0.50 |
| 23/12 09:49 | VENTA | 3,579.97 | 3,582.47 | stop | -2.50 | 0.50 |
| 22/12 04:53 | VENTA | 3,587.55 | 3,590.05 | stop | -2.50 | 0.50 |
| 21/12 23:51 | VENTA | 3,602.72 | 3,605.22 | stop | -2.50 | 0.50 |
