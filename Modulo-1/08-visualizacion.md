# Visualización y Comunicación de Hallazgos 

## 1. Evolución anual de ventas (2015–2018)
* **Pregunta que responde:** ¿Cómo han evolucionado las ventas totales de la tienda a lo largo de los cuatro años analizados?
* **Tipo de gráfico elegido:** Gráfico de **barras verticales** (permite comparar la magnitud total alcanzada en cada año discreto).
* **Título con el hallazgo:** *Crecimiento sostenido año con año hasta alcanzar $21.2M en 2018*

### Antes (Gráfico por defecto de Excel)
Incluye botones grises de tabla dinámica (`Suma de Sales`, `Años`), título genérico (`Total`) y una leyenda redundante a la derecha:

![Gráfico anual antes de limpiar](imgs/grafico_ventas_per_year.png)

### Después (Versión limpia)
Se eliminaron los botones de campo y la leyenda redundante, se aplicó gris neutro a los años previos y se destacó en naranja el año récord (2018) con un título que comunica la conclusión:

![Crecimiento sostenido año con año hasta alcanzar $21.2M en 2018](imgs/grafico_ventas_per_year_formato_mejorado.png)

---

## 2. Estacionalidad mensual de ventas
* **Pregunta que responde:** ¿En qué meses del año se disparan los ingresos y cuál es la brecha entre la temporada alta y la baja?
* **Tipo de gráfico elegido:** Gráfico de **barras horizontales** ordenadas de mayor a menor (facilita la lectura rápida del ranking mensual).
* **Título con el hallazgo:** *Noviembre lidera las ventas anuales y cuadruplica los ingresos de febrero*

### Antes (Gráfico por defecto de Excel)
Muestra los botones de filtro, título descriptivo sin conclusión (`Meses de mayor venta`) y todas las barras del mismo color azul:

![Gráfico mensual antes de limpiar](imgs/meses_mayo_venta.png)

### Después (Versión limpia)
Se quitaron los botones de tabla dinámica, se reescribió el encabezado con el hallazgo principal, se acomodaron las barras de mayor a menor venta y se utilizó color preatentivo naranja únicamente en el mes líder (noviembre):

![Noviembre lidera las ventas anuales y cuadruplica los ingresos de febrero](imgs/meses_mayor_venta_formato_mejorado.png)

---

## 3. Comparativa anual por categoría de producto
* **Pregunta que responde:** ¿Conviene enfocar la inversión comercial en una categoría específica frente al resto de departamentos?
* **Tipo de gráfico elegido:** Gráfico de **barras agrupadas** (permite contrastar las tres categorías año tras año).
* **Título con el hallazgo:** *Office Supplies sostiene el crecimiento anual y triplica los ingresos de Technology y Furniture*

### Antes (Gráfico por defecto de Excel)
Carece de título, mantiene botones grises en ambos ejes y utiliza cuatro colores saturados distintos para cada año sin jerarquía visual:

![Gráfico por categoría antes de limpiar](imgs/ventas_offices.png)

### Después (Versión limpia)
Se invirtió la agrupación por año para facilitar la lectura temporal, se asignaron tonos grises a `Technology` y `Furniture` y se resaltó `Office Supplies` en naranja junto con un título orientado a la decisión de negocio:

![Office Supplies sostiene el crecimiento anual y triplica los ingresos de Technology y Furniture](imgs/ventas_office_formato.png)