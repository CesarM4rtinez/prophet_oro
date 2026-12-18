### Prueba en simulacion — Fibonacci 1m con confirmacion (sin ordenes)

- Datos de Capital.com: 22,167 velas 1m, 25/11 05:29 → 18/12 14:39 (hora El Salvador), 21 dias de mercado, 8 huecos de datos.
- Spread real: mediana $0.50, percentil 90 $0.75, 23 % del tiempo mayor a $0,50.

| Variante | Ops | Ops/dia | Acierto | $/oz por op (IC 95 %) | En R | PF | $10 al 5 % (1:200) | $10 al 5 % (1:20) |
|---|---|---|---|---|---|---|---|---|
| Sin filtro de spread | 58 | 2.8 | 28 % | +0.36 (-0.79 a +1.62) | +0.15R | 1.20 | $11.91 (caida 42 %) | $10.75 |
| Solo si spread ≤ $0,50 | 45 | 2.1 | 31 % | +0.73 (-0.66 a +2.19) | +0.29R | 1.42 | $15.37 (caida 30 %) | $11.63 |

**Veredicto:** faltan datos (45 de 100 operaciones). Backtest de referencia: ~3.5 ops/dia, acierto ~31 %, ~+0.5R por operacion.

Ultimas operaciones simuladas (hora El Salvador):

| Entrada | Lado | Precio | Salida | Motivo | $/oz | Spread |
|---|---|---|---|---|---|---|
| 18/12 09:15 | VENTA | 3,632.37 | 3,634.87 | stop | -2.50 | 0.50 |
| 18/12 05:59 | VENTA | 3,649.47 | 3,651.97 | stop | -2.50 | 0.50 |
| 17/12 08:31 | COMPRA | 3,670.06 | 3,667.56 | stop | -2.50 | 0.50 |
| 17/12 06:47 | COMPRA | 3,684.85 | 3,682.35 | stop | -2.50 | 0.50 |
| 17/12 06:04 | COMPRA | 3,678.37 | 3,685.89 | objetivo | +7.52 | 0.50 |
| 17/12 03:12 | COMPRA | 3,677.12 | 3,686.69 | objetivo | +9.57 | 0.50 |
| 16/12 10:16 | VENTA | 3,624.79 | 3,627.29 | stop | -2.50 | 0.50 |
| 16/12 08:15 | VENTA | 3,636.44 | 3,638.94 | stop | -2.50 | 0.50 |
