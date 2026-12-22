### Prueba en simulacion — Fibonacci 1m con confirmacion (sin ordenes)

- Datos de Capital.com: 24,097 velas 1m, 25/11 05:29 → 22/12 00:51 (hora El Salvador), 24 dias de mercado, 9 huecos de datos.
- Spread real: mediana $0.50, percentil 90 $0.75, 22 % del tiempo mayor a $0,50.

| Variante | Ops | Ops/dia | Acierto | $/oz por op (IC 95 %) | En R | PF | $10 al 5 % (1:200) | $10 al 5 % (1:20) |
|---|---|---|---|---|---|---|---|---|
| Sin filtro de spread | 63 | 2.6 | 27 % | +0.25 (-0.82 a +1.42) | +0.10R | 1.13 | $10.57 (caida 43 %) | $10.45 |
| Solo si spread ≤ $0,50 | 49 | 2.0 | 33 % | +0.76 (-0.58 a +2.15) | +0.30R | 1.45 | $16.65 (caida 30 %) | $11.90 |

**Veredicto:** faltan datos (49 de 100 operaciones). Backtest de referencia: ~3.5 ops/dia, acierto ~31 %, ~+0.5R por operacion.

Ultimas operaciones simuladas (hora El Salvador):

| Entrada | Lado | Precio | Salida | Motivo | $/oz | Spread |
|---|---|---|---|---|---|---|
| 21/12 23:51 | VENTA | 3,602.72 | 3,605.22 | stop | -2.50 | 0.50 |
| 21/12 22:45 | VENTA | 3,599.30 | 3,601.80 | stop | -2.50 | 0.50 |
| 21/12 18:14 | VENTA | 3,623.98 | 3,618.82 | objetivo | +5.16 | 0.50 |
| 21/12 13:42 | VENTA | 3,618.33 | 3,613.92 | objetivo | +4.41 | 0.50 |
| 18/12 09:15 | VENTA | 3,632.37 | 3,634.87 | stop | -2.50 | 0.50 |
| 18/12 05:59 | VENTA | 3,649.47 | 3,651.97 | stop | -2.50 | 0.50 |
| 17/12 08:31 | COMPRA | 3,670.06 | 3,667.56 | stop | -2.50 | 0.50 |
| 17/12 06:47 | COMPRA | 3,684.85 | 3,682.35 | stop | -2.50 | 0.50 |
