# Datos Ordenados y Limpieza Inicial — Módulo 1

## 1. Captura del antes (Dataset original sin procesar)
Archivo `sales data.csv` recién descargado, sin estructura de tabla oficial y con inconsistencias de formato y valores faltantes:

![Dataset antes de limpiar](imgs/Datos-Antes.png)

---

## 2. Tres problemas encontrados y cómo se corrigieron

* **Valores nulos en `Postal Code` (Burlington, Vermont)**: Se localizaron 11 celdas vacías correspondientes a la ciudad de Burlington y se rellenaron con su código postal real (`05401`).
* **Pérdida de ceros iniciales en `Postal Code`**: Se transformó el formato de número a texto de 5 dígitos mediante `=TEXTO([@[Postal Code]], "00000")` para conservar los ceros a la izquierda (por ejemplo, `06824`).
* **Cálculo de `Profit` inconsistente con las ventas totales**: Se recalculó la ganancia mediante la fórmula `=[@Sales]-[@Cost]` para considerar el ingreso total de la orden en lugar del precio unitario, corrigiendo los márgenes negativos artificiales.

### Evidencia visual de los hallazgos y correcciones

* **Hallazgo 1 — Valores nulos en códigos postales (`Valores Nulos.jpg`)**:
  ![Valores nulos en Postal Code](imgs/Valores%20Nulos.jpg)

* **Hallazgo 2 — Formato de texto para conservar ceros iniciales (`Error Postales.png`)**:
  ![Corrección de ceros iniciales en Postal Code](imgs/Error%20Postales.png)

* **Hallazgo 3 — Valores negativos en `Profit` original vs. `Profit` recalculado (`Error Profit.png` y `Profit formulado.png`)**:
  ![Profit original con valores negativos](imgs/Error%20Profit.png)
  ![Profit recalculado con fórmula](imgs/Profit%20formulado.png)

---

## 3. Captura del después (Tabla de Excel con nombre)
Dataset estructurado como tabla oficial de Excel con filtros activos, formato estandarizado y columnas corregidas:

![Dataset después de limpiar](imgs/Profit%20formulado.png)

---

## 4. Pregunta sencilla respondida ordenando y filtrando

* **Pregunta:** ¿Cuál fue la línea de pedido con el mayor monto individual de venta (`Sales`) dentro de la categoría `Office Supplies` y en qué estado se registró?
* **Procedimiento en la tabla de Excel:** Se filtró la columna `Category` dejando únicamente **`Office Supplies`** y posteriormente se ordenó la columna `Sales` **de mayor a menor**.
* **Respuesta:** El pedido **`CA-2016-102260`** realizado en **Franklin, Tennessee** (cliente *Sanjit Jacobs*), correspondiente a **25 unidades** de *Pressboard Data Binder, Crimson, 12" X 8 1/2"* (subcategoría `Binders`), con un monto de venta de **$24,973.49 USD**.