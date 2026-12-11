# Descripción General — FinRadar Panamá S.A.

**FinRadar Panamá S.A.** es una solución de ingeniería y análisis de datos desarrollada en Python y MongoDB para el procesamiento, almacenamiento y evaluación de grandes volúmenes de transacciones financieras.

## Problema y Objetivo

El manejo manual o aislado de registros transaccionales dificulta identificar anomalías a tiempo, entender el comportamiento de compra de los clientes y evaluar tendencias comerciales. El objetivo del sistema es centralizar los datos en una base NoSQL y ejecutar estrategias automatizadas de análisis para apoyar la toma de decisiones.

## Alcance del Sistema

- **Ingesta y validación:** lectura y transformación tipada de registros transaccionales desde archivos CSV hacia MongoDB.
- **Almacenamiento escalable:** gestión de millones de transacciones en la colección `transactions` dentro de la base de datos `finradar`.
- **Analítica financiera:** aplicación de detección de fraude, análisis de tendencias mensuales y segmentación de clientes (RFM).
- **Visualización y reportes:** exportación estructurada de resultados (CSV/JSON), análisis exploratorio (EDA) y tablero interactivo en Power BI.