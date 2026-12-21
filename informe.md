### Prueba en simulacion — Fibonacci 1m con confirmacion (sin ordenes)

- Datos de Capital.com: 23,632 velas 1m, 25/11 05:29 → 21/12 17:06 (hora El Salvador), 23 dias de mercado, 9 huecos de datos.
- Spread real: mediana $0.50, percentil 90 $0.75, 22 % del tiempo mayor a $0,50.

| Variante | Ops | Ops/dia | Acierto | $/oz por op (IC 95 %) | En R | PF | $10 al 5 % (1:200) | $10 al 5 % (1:20) |
|---|---|---|---|---|---|---|---|---|
| Sin filtro de spread | 60 | 2.6 | 28 % | +0.38 (-0.74 a +1.64) | +0.15R | 1.21 | $12.30 (caida 42 %) | $10.82 |
| Solo si spread ≤ $0,50 | 46 | 2.0 | 33 % | +0.81 (-0.56 a +2.31) | +0.32R | 1.48 | $16.70 (caida 30 %) | $11.89 |

**Veredicto:** faltan datos (46 de 100 operaciones). Backtest de referencia: ~3.5 ops/dia, acierto ~31 %, ~+0.5R por operacion.

Ultimas operaciones simuladas (hora El Salvador):

| Entrada | Lado | Precio | Salida | Motivo | $/oz | Spread |
|---|---|---|---|---|---|---|
| 21/12 13:42 | VENTA | 3,618.33 | 3,613.92 | objetivo | +4.41 | 0.50 |
| 18/12 09:15 | VENTA | 3,632.37 | 3,634.87 | stop | -2.50 | 0.50 |
| 18/12 05:59 | VENTA | 3,649.47 | 3,651.97 | stop | -2.50 | 0.50 |
| 17/12 08:31 | COMPRA | 3,670.06 | 3,667.56 | stop | -2.50 | 0.50 |
| 17/12 06:47 | COMPRA | 3,684.85 | 3,682.35 | stop | -2.50 | 0.50 |
| 17/12 06:04 | COMPRA | 3,678.37 | 3,685.89 | objetivo | +7.52 | 0.50 |
| 17/12 03:12 | COMPRA | 3,677.12 | 3,686.69 | objetivo | +9.57 | 0.50 |
| 16/12 10:16 | VENTA | 3,624.79 | 3,627.29 | stop | -2.50 | 0.50 |
