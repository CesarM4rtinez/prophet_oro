### Prueba en simulacion — Fibonacci 1m con confirmacion (sin ordenes)

- Datos de Capital.com: 26,213 velas 1m, 25/11 05:29 → 23/12 13:08 (hora El Salvador), 25 dias de mercado, 9 huecos de datos.
- Spread real: mediana $0.50, percentil 90 $0.75, 21 % del tiempo mayor a $0,50.

| Variante | Ops | Ops/dia | Acierto | $/oz por op (IC 95 %) | En R | PF | $10 al 5 % (1:200) | $10 al 5 % (1:20) |
|---|---|---|---|---|---|---|---|---|
| Sin filtro de spread | 65 | 2.6 | 26 % | +0.16 (-0.92 a +1.31) | +0.06R | 1.09 | $9.55 (caida 48 %) | $10.20 |
| Solo si spread ≤ $0,50 | 51 | 2.0 | 31 % | +0.63 (-0.65 a +2.09) | +0.25R | 1.37 | $15.05 (caida 30 %) | $11.60 |

**Veredicto:** faltan datos (51 de 100 operaciones). Backtest de referencia: ~3.5 ops/dia, acierto ~31 %, ~+0.5R por operacion.

Ultimas operaciones simuladas (hora El Salvador):

| Entrada | Lado | Precio | Salida | Motivo | $/oz | Spread |
|---|---|---|---|---|---|---|
| 23/12 09:49 | VENTA | 3,579.97 | 3,582.47 | stop | -2.50 | 0.50 |
| 22/12 04:53 | VENTA | 3,587.55 | 3,590.05 | stop | -2.50 | 0.50 |
| 21/12 23:51 | VENTA | 3,602.72 | 3,605.22 | stop | -2.50 | 0.50 |
| 21/12 22:45 | VENTA | 3,599.30 | 3,601.80 | stop | -2.50 | 0.50 |
| 21/12 18:14 | VENTA | 3,623.98 | 3,618.82 | objetivo | +5.16 | 0.50 |
| 21/12 13:42 | VENTA | 3,618.33 | 3,613.92 | objetivo | +4.41 | 0.50 |
| 18/12 09:15 | VENTA | 3,632.37 | 3,634.87 | stop | -2.50 | 0.50 |
| 18/12 05:59 | VENTA | 3,649.47 | 3,651.97 | stop | -2.50 | 0.50 |
