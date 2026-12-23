# Ética, Privacidad y Marco Legal — Módulo 1

## Checklist ético aplicado al proyecto

| 1 | **¿Contiene datos personales y/o sensibles?** | Contiene datos personales identificables (`Customer ID`, `Customer Name`, `City`, `Postal Code`), pero no incluye datos sensibles. | \
| 2 | **¿Se podría reidentificar a alguien cruzando columnas?** | Sí, al cruzar **`City` + `Postal Code` + `Order Date`** junto con el producto comprado permitiría identificar al comprador. | \
| 3 | **¿Qué grupos están sub o sobrerrepresentados?** | `Office Supplies` concentra cerca del **60 %** de las ventas y el segmento `Consumer` junto con las principales ciudades contienen la mayor parte de los registros. | \ 
| 4 | **¿Alguna variable es proxy de un atributo sensible?** | Sí, `Postal Code` y `City` pueden actuar indirectamente como proxies del nivel socioeconómico de los clientes según la zona geográfica. | \
| 5 | **¿Quién podría salir perjudicado por una decisión tomada con mi dashboard?** | Sí, Regiones, sucursales o encargados de departamentos con menor volumen (`Furniture` o `Technology`) podrían sufrir recortes de presupuesto o inventario si son evaluadas solo por ventas brutas sin considerar su contexto local. |\
| 6 | **¿Podría explicarle el resultado a esa persona?** | Sí, todas las métricas del tablero (`SUM`, `AVERAGE`, `DIVIDE`) son transparentes y trazables hasta cada registro individual de venta. |\
| 7 | **Si se automatizara, ¿a cuántas personas afectaría?** | Afectaría directamente a los 793 clientes únicos registrados en las 9,800 transacciones y a los equipos operativos de las 4 regiones comerciales. |\
| 8 | **¿Habría forma de corregir un error o apelar?** | Sí, al ser un tablero descriptivo de apoyo y no un sistema de decisión automatizada, cualquier error en los datos puede corregirse en el origen y revisarse. |\

---

## Parte 2. Análisis de un caso 

Los programas de **vigilancia predictiva** (*predictive policing*) utilizan registros históricos de delitos y llamadas de emergencia para indicarle a la policía en qué zonas y horarios patrullar. Aunque se presentan como herramientas objetivas, generan un **ciclo que se confirma solo**: al enviar más patrullas a ciertos barrios, los agentes detectan y registran más faltas menores en esos mismos lugares; luego esos nuevos datos alimentan al algoritmo, que "confirma" que la zona es peligrosa y vuelve a concentrar ahí la vigilancia.

Este caso reúne los tres rasgos de lo que Cathy O'Neil denomina un **arma de destrucción matemática**:

* **Opacidad:** Los criterios exactos y los pesos con los que el software calcula el "riesgo" de una zona suelen ser propietarios y secretos; los ciudadanos afectados no pueden auditar por qué su colonia fue marcada ni cuestionar la calidad de los datos históricos usados.
* **Escala:** El sistema se despliega sobre ciudades enteras, influyendo en la asignación diaria de recursos policiales y afectando a miles o millones de habitantes de forma simultánea.
* **Daño:** Al sobrerrepresentar faltas menores en comunidades ya vigiladas, perpetúa la sobrepoliciación, deteriora la confianza social y aumenta la probabilidad de detenciones desproporcionadas para personas inocentes.

*Este mismo fenómeno aplica en nuestro caso: si un modelo constantemente asigna más stock a una sola sucursal o categoría, esa vende más por tener disponibilidad, y el modelo "confirma" que debe seguir quitándole inventario a las demás.*

**Cambio para hacerlo menos dañino:** Limitar el algoritmo exclusivamente a **delitos graves reportados por víctimas** (evitando faltas menores sujetas al sesgo de patrullaje), publicar sus criterios de asignación para permitir auditorías externas y exigir **revisión humana obligatoria** antes de redistribuir recursos en una comunidad.
