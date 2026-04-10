*Read this in [English](README.md).*

# Dashboard de Análisis de Transacciones Financieras y Riesgos 📊💳

Este proyecto consiste en un dashboard interactivo construido en **Power BI**, diseñado para analizar un volumen masivo de transacciones financieras, demografía de usuarios y emisión de tarjetas de crédito y débito.

El objetivo es proporcionar a la gerencia una herramienta para la toma de decisiones basada en datos limpios, métricas de rendimiento interanual (YoY) y detección de anomalías.

## 🛠️ Tecnologías y Herramientas
* **Power BI Desktop:** Modelado de datos, diseño de esquemas relacionales y visualización UI/UX.
* **DAX Avanzado:** Creación de medidas dinámicas, formato condicional, inteligencia de tiempo y etiquetas personalizadas (ej. auto-formato de Miles/Millones según el contexto del filtro).
* **Limpieza de Datos:** Resolución de problemas de integridad referencial (Date vs Datetime) para eliminar registros huérfanos o en blanco.
* **Integración de IA (Claude + MCP):** Uso de Claude a través del Model Context Protocol (MCP) para iterar sobre medidas DAX complejas, interactuar con el modelo semántico y automatizar eficientemente los flujos de exploración de datos.

## 💡 Hallazgos Clave (Insights)
1. **Usuarios y Demografía:** Existe una fuerte presión de deuda (ratio deuda/ingreso del 139.4%) específicamente crítica en el segmento de jóvenes de 26 a 35 años.
2. **Emisión de Tarjetas:** Se identificaron picos históricos de emisión alrededor de 2010, seguidos por un aumento masivo a partir del año 2020.
3. **Riesgo Transaccional:** El canal de transacciones Online presenta la tasa de error más alta (2.28%) en comparación con las transacciones físicas ("Swipe" con 1.49%), lo que sugiere la necesidad de optimizar las pasarelas de pago digitales.

## 📂 Estructura del Repositorio
* `Financial_Transactions_Analysis.pbix`: Archivo principal del proyecto en Power BI.
* `/Screenshots`: Capturas en alta resolución de las pestañas del dashboard (Transactions, Cards, Users).

---
*Proyecto creado como parte de mi portafolio para la posición de Business & Data Analyst.*