# portafolio-ciencia-datos
Portafolio para el diplomado en ciencia de datos UADY

# Consideraciones eticas
* **Origen y periodo:** Dataset histórico de ventas minoristas (`sales data`, 9,800 registros de transacciones) correspondiente al periodo de enero de 2015 a diciembre de 2018.
* **Datos personales:** Incluye identificadores y ubicación de clientes (`Customer ID`, `Customer Name`, `City`, `Postal Code`); en un entorno real en México bajo la **LFPDPPP vigente (DOF, 20 de marzo de 2025)**, supervisada por la **Secretaría Anticorrupción y Buen Gobierno**, aplicaría el principio de **minimización (art. 12)** y la atención a **derechos ARCO en un máximo de 20 días hábiles (art. 31)**.
* **Quién falta:** No registra clientes potenciales que no concretaron compra ni devoluciones o cancelaciones posteriores.
* **Sesgo conocido:** Fuerte concentración en el segmento `Consumer` y en la categoría `Office Supplies`, además de marcada estacionalidad en el último trimestre (septiembre–diciembre) que puede distorsionar promedios anuales si no se desagrega por mes.
* **No usarlo para:** Evaluar individualmente el desempeño de vendedores o sucursales sin ajustar por tamaño de mercado, ni publicar la tabla cruda sin disociar o eliminar `Customer Name`, `Customer ID`, `City` y `Postal Code`.
