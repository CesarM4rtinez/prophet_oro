### Prueba en simulacion — Fibonacci 1m con confirmacion (sin ordenes)

- Datos de Capital.com: 25,221 velas 1m, 25/11 05:29 → 22/12 20:36 (hora El Salvador), 24 dias de mercado, 9 huecos de datos.
- Spread real: mediana $0.50, percentil 90 $0.75, 22 % del tiempo mayor a $0,50.

| Variante | Ops | Ops/dia | Acierto | $/oz por op (IC 95 %) | En R | PF | $10 al 5 % (1:200) | $10 al 5 % (1:20) |
|---|---|---|---|---|---|---|---|---|
| Sin filtro de spread | 64 | 2.7 | 27 % | +0.20 (-0.88 a +1.39) | +0.08R | 1.11 | $10.05 (caida 45 %) | $10.32 |
| Solo si spread ≤ $0,50 | 50 | 2.1 | 32 % | +0.70 (-0.54 a +2.06) | +0.28R | 1.41 | $15.82 (caida 30 %) | $11.75 |

**Veredicto:** faltan datos (50 de 100 operaciones). Backtest de referencia: ~3.5 ops/dia, acierto ~31 %, ~+0.5R por operacion.

Ultimas operaciones simuladas (hora El Salvador):

| Entrada | Lado | Precio | Salida | Motivo | $/oz | Spread |
|---|---|---|---|---|---|---|
| 22/12 04:53 | VENTA | 3,587.55 | 3,590.05 | stop | -2.50 | 0.50 |
| 21/12 23:51 | VENTA | 3,602.72 | 3,605.22 | stop | -2.50 | 0.50 |
| 21/12 22:45 | VENTA | 3,599.30 | 3,601.80 | stop | -2.50 | 0.50 |
| 21/12 18:14 | VENTA | 3,623.98 | 3,618.82 | objetivo | +5.16 | 0.50 |
| 21/12 13:42 | VENTA | 3,618.33 | 3,613.92 | objetivo | +4.41 | 0.50 |
| 18/12 09:15 | VENTA | 3,632.37 | 3,634.87 | stop | -2.50 | 0.50 |
| 18/12 05:59 | VENTA | 3,649.47 | 3,651.97 | stop | -2.50 | 0.50 |
| 17/12 08:31 | COMPRA | 3,670.06 | 3,667.56 | stop | -2.50 | 0.50 |
