# Características Principales

El sistema de **FinRadar Panamá S.A.** reúne las funciones principales para preparar datos, guardarlos en MongoDB y obtener análisis financieros.

## Funciones Clave

- **Generación y carga de datos:** creación de conjuntos de prueba y lectura de archivos CSV en UTF-8 con conversión de tipos y manejo de errores.
- **Persistencia en MongoDB:** almacenamiento y consulta de transacciones en la colección `transactions` de la base de datos `finradar`.
- **Detección de fraude:** identificación de operaciones sospechosas o marcadas para revisión.
- **Segmentación RFM y tendencias mensuales:** agrupación de clientes y seguimiento de comportamientos a lo largo del tiempo.
- **Exportación y visualización:** generación de salidas en CSV o JSON, análisis exploratorio (`eda.md`) y tablero en Power BI.