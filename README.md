# Business Intelligence

Portafolio de proyectos académicos de Inteligencia de Negocios realizados en 2025, enfocados en modelado dimensional, integración de datos, análisis multidimensional y visualización de indicadores de negocio.

## Proyectos

| Proyecto | Descripción |
| --- | --- |
| [Bike Z](./bike-z/) | Solución de BI para el análisis comercial de una empresa ficticia, desde el sistema transaccional hasta la visualización de ventas en Power BI. |
| [Modelo dimensional de viajes](./travel-dimensional-model/) | Diseño conceptual de un esquema estrella para el análisis de servicios turísticos contratados por clientes. |

## Bike Z

Proyecto colaborativo que abarca el diseño de un Data Warehouse mediante la metodología de Kimball, procesos ETL en SSIS, un cubo OLAP en SSAS y un dashboard de ventas con conexión en vivo a Analysis Services.

**Flujo de datos:** OLTP → SSIS → Data Warehouse → SSAS (OLAP) → Power BI.

El modelo dimensional organiza las ventas a nivel de ítem vendido, con una tabla de hechos (`Fact_Ventas`) y cinco dimensiones: producto, cliente, vendedor, territorio y tiempo.

| Componente | Contenido |
| --- | --- |
| [Base de datos](./bike-z/database/) | Respaldo original de SQL Server (`BikeZ.bak`). |
| [ETL](./bike-z/etl/) | Solución y paquete de Integration Services para la carga de dimensiones y hechos. |
| [Cubo OLAP](./bike-z/olap-cube/) | Proyecto multidimensional de Analysis Services, dimensiones, medidas, particiones y origen de datos. |
| [Power BI](./bike-z/power-bi/BIKEZ.pbix) | Dashboard con indicadores comerciales y análisis por distintas dimensiones. |
| [Documentación](./bike-z/documentation/) | Informes técnicos, modelo dimensional y presentación del proyecto. |

### Documentación técnica

- [EA1 — Modelo dimensional y solución BI inicial](./bike-z/documentation/BikeZ_EA1.pdf).
- [EA2 — ETL incremental y validaciones](./bike-z/documentation/BikeZ_EA2.docx).
- [EA3 — Cubo OLAP, MDX y dashboard](./bike-z/documentation/BikeZ_EA3.docx).
- [Examen transversal — Informe final](./bike-z/documentation/BikeZ_ET.docx).
- [Presentación final](./bike-z/documentation/BikeZ_Presentacion.pptx).
- [Esquema estrella](./bike-z/documentation/BikeZ_Modelo.pdf).

## Modelo dimensional de viajes

Diseño conceptual con una tabla de hechos de viajes y seis dimensiones: cliente, tiempo, ciudad de origen, ciudad de destino, servicio y compañía. Considera métricas de pasajeros, valor neto, impuestos, comisiones y valor total.

- [Documento del modelo](./travel-dimensional-model/Travel_Model.pdf).
- [Diagrama dimensional](./travel-dimensional-model/Travel_Diagram.png).

## Tecnologías y competencias

| Área | Herramientas y técnicas |
| --- | --- |
| Bases de datos | SQL Server, T-SQL, SQL Server Management Studio (SSMS) |
| Integración | SQL Server Integration Services (SSIS), ETL, controles de calidad y carga incremental documentada |
| Modelado | Metodología Kimball, Data Warehouse, esquemas estrella, granularidad y claves sustitutas |
| Análisis multidimensional | SQL Server Analysis Services (SSAS), OLAP, MDX, dimensiones y jerarquías |
| Visualización | Power BI, indicadores de negocio (KPI), análisis comercial |
| Desarrollo | Visual Studio y SQL Server Data Tools (SSDT) |

## Reproducción y alcance

Para explorar la implementación de Bike Z se requiere un entorno de SQL Server, Visual Studio con las extensiones SSIS y SSAS multidimensional, y Power BI Desktop. Es necesario restaurar el respaldo, ajustar las conexiones, revisar y ejecutar el paquete ETL, desplegar y procesar el cubo y configurar la conexión del dashboard al servidor y al cubo disponibles.

Los archivos de implementación conservados corresponden a la EA1; la documentación posterior describe mejoras, entre ellas la carga incremental y los indicadores MDX. El archivo Power BI corresponde a la EA3 y puede requerir ajustes para conectarse al cubo de la EA1. No se ha validado nuevamente la ejecución integral de estas versiones. El indicador denominado ticket promedio en la documentación posterior divide los ingresos por las unidades vendidas, por lo que representa el ingreso medio por unidad, no necesariamente por transacción.

El modelo de viajes corresponde a un diseño conceptual, sin implementación de base de datos adjunta. Se conservan las entregas académicas y sus resultados históricos; no representan un despliegue productivo.
