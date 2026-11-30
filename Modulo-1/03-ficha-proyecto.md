# Ficha de Proyecto — Módulo 1

## 1. Información General y Fuente del Dataset
* **Nombre del dataset:** Sales Dataset of USA 
* **Enlace a la fuente:** [https://www.kaggle.com/datasets/sulaimanahmed/sales-dataset-of-usa-updated/data](https://www.kaggle.com/datasets/sulaimanahmed/sales-dataset-of-usa-updated/data)

## 2. Validación de Requisitos Mínimos 
* Tamaño: 9,800 transacciones
* Incluye una columna de fecha, más de dos columnas categoricas y numéricas.

## 3. Pregunta del Proyecto y Tipo 

### Pregunta principal
> **¿Las ventas suelen dispararse en ciertas fechas? ¿Conviene más invertir en alguna categoria en especifica en vez de tener muchos departamentos?**

### Tipo de pregunta
*  **Exploratoria: buscamos un patron en las ventas de ciertas fechas**

---

## 4. Variables Principales del Estudio

| `Order Date` | Fecha (`DD/MM/YYYY`) | Fecha en que se realizó el pedido (2015–2018). \
| `Ship Mode` | Categórica (4 valores) | Modalidad de envío (*Standard*, *Second*, *First Class*, *Same Day*). \
| `Segment` | Categórica (3 valores)  | Tipo de cliente (*Consumer*, *Corporate*, *Home Office*). \
| `Category` | Categórica (3 valores) | Línea principal (*Office Supplies*, *Furniture*, *Technology*). \
| `Sub-Category` | Categórica (17 valores) | Detalle de producto (*Binders*, *Chairs*, *Phones*, etc.). \
| `Quantity` | Numérica | Unidades vendidas \
| `Cost` y `Price` | Numérica | Costo unitario y precio de venta unitario del producto.\
| `Sales` | Numérica | Ingreso total generado por la línea de pedido. 


## 5. Público Objetivo e Impacto en la Toma de Decisiones

### ¿A quién le sirve la respuesta?
* **Gerencia Comercial y de Compras (Inventory & Category Managers):** Responsables de planificar el abastecimiento, negociar con proveedores y definir el mix de productos.

### ¿Qué decisiones concretas apoya?
* **Planeación de inventario y capital de trabajo:** Anticipar picos estacionales de demanda por categoría para evitar tanto quiebres de stock en temporada alta como sobreinventario en meses de baja rotación.
