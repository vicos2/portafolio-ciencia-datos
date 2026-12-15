# Dashboard en Power BI — Módulo 1

## 1. Dataset cargado (Vista de Tabla)
Se importó la base limpia `sales data` a Power BI Desktop verificando los tipos de datos, donde las columnas de sales, profit y cost se habian formateado como enteros ya que PowerBi contaba el "." como una "," por lo que se hizo el cambio de formato y se verifica la integridad de los 9,800 filas disponibles en la vista de tabla:

![Vista de tabla con los 9,800 registros cargados](imgs/Vista_De_Tabla.jpg)

---

## 2. Dashboard narrativo (basado en el Storyboard de la Actividad 09)
En una sola página de informe se integraron los visuales que responden a la narrativa del proyecto, cada uno encabezado por su hallazgo principal:

1. **Crecimiento sostenido año con año hasta alcanzar $21.2M en 2018:** Gráfico de columnas que muestra la expansión continua de los ingresos entre 2015 y 2018.
2. **Noviembre lidera las ventas anuales y cuadruplica los ingresos de febrero:** Gráfico de líneas que evidencia los picos de demanda en septiembre, noviembre y diciembre frente al mínimo de inicio de año.
3. **Office Supplies sostiene el crecimiento anual y triplica los ingresos de Technology y Furniture:** Gráfico de barras horizontales que confirma el liderazgo de esta categoría (~60 % de la facturación).
4. **Binders y Paper generan casi la mitad (47.9 %) de las ventas de Office Supplies:** Desglose por subcategoría dentro del departamento líder para orientar la prioridad de inventario.

![Dashboard en Power BI con los visuales del storyboard](imgs/dashboard_powerbi.png)

---

## 3. Archivo fuente del informe
* **Archivo Power BI Desktop:** [`archivos/dashboard-ventas.pbix`](Archivos/dashboard-ventas.pbix)