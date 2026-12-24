### Prueba en simulacion — Fibonacci 1m con confirmacion (sin ordenes)

- Datos de Capital.com: 26,983 velas 1m, 25/11 05:29 → 24/12 02:59 (hora El Salvador), 26 dias de mercado, 9 huecos de datos.
- Spread real: mediana $0.50, percentil 90 $0.75, 22 % del tiempo mayor a $0,50.

| Variante | Ops | Ops/dia | Acierto | $/oz por op (IC 95 %) | En R | PF | $10 al 5 % (1:200) | $10 al 5 % (1:20) |
|---|---|---|---|---|---|---|---|---|
| Sin filtro de spread | 68 | 2.6 | 28 % | +0.23 (-0.82 a +1.33) | +0.09R | 1.13 | $10.47 (caida 48 %) | $10.45 |
| Solo si spread ≤ $0,50 | 54 | 2.1 | 33 % | +0.69 (-0.54 a +1.94) | +0.28R | 1.42 | $16.54 (caida 30 %) | $11.91 |

**Veredicto:** faltan datos (54 de 100 operaciones). Backtest de referencia: ~3.5 ops/dia, acierto ~31 %, ~+0.5R por operacion.

Ultimas operaciones simuladas (hora El Salvador):

| Entrada | Lado | Precio | Salida | Motivo | $/oz | Spread |
|---|---|---|---|---|---|---|
| 24/12 01:22 | COMPRA | 3,654.32 | 3,651.82 | stop | -2.50 | 0.50 |
| 23/12 23:36 | COMPRA | 3,647.10 | 3,650.00 | objetivo | +2.90 | 0.50 |
| 23/12 22:12 | COMPRA | 3,635.00 | 3,639.72 | objetivo | +4.72 | 0.50 |
| 23/12 09:49 | VENTA | 3,579.97 | 3,582.47 | stop | -2.50 | 0.50 |
| 22/12 04:53 | VENTA | 3,587.55 | 3,590.05 | stop | -2.50 | 0.50 |
| 21/12 23:51 | VENTA | 3,602.72 | 3,605.22 | stop | -2.50 | 0.50 |
| 21/12 22:45 | VENTA | 3,599.30 | 3,601.80 | stop | -2.50 | 0.50 |
| 21/12 18:14 | VENTA | 3,623.98 | 3,618.82 | objetivo | +5.16 | 0.50 |
