# Funciones de Excel y Hoja Resumen — Módulo 1

## 1. Cinco métricas clave y qué pregunta responden

* **Ventas Totales (`$63,738,454.20` — `=SUMA(TablaVentas[Sales])`)**: Responde cuál es el volumen total de ingresos brutos generados por el negocio.

* **Venta Promedio General de ventas (`$6,503.92` — `=PROMEDIO(TablaVentas[Sales])`)**: Responde cuál es el ingreso medio que genera cada pedido.

* **Desviación Estándar de Ventas (`$5,614.16` general; `$5,781.05` en `Technology`, `$5,581.69` en `Office Supplies` y `$5,558.58` en `Furniture` — `=DESVEST.M(...)`)**: Responde qué tan dispersos o variables son los montos de venta entre transacciones respecto a su promedio.
* **Promedio de Unidades por Ticket (`12.97 unidades` — `=PROMEDIO(TablaVentas[Quantity])`)**: Responde cuántos artículos adquiere en promedio un cliente en cada línea de orden.

* **Ventas y Ganancias Totales por Categoría (`Office Supplies`: `$38,217,413.62` en ventas / `$35,243,959.57` en ganancias; `Furniture`: `$13,446,725.00` / `$12,398,753.00`; `Technology`: `$12,074,316.00` / `$11,180,526.30` — `=SUMAR.SI.CONJUNTO(...)` y `=PROMEDIO.SI.CONJUNTO(...)`)**: Responde cómo se distribuyen los ingresos, utilidades y tickets promedio entre las tres categorías del catálogo e identifica cuál lidera las ventas y ganancias.

![Hoja resumen ](imgs/Resumen.png)