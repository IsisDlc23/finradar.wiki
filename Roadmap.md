# Roadmap

Evolución por etapas del desarrollo de **FinRadar Panamá S.A.** y proyección de próximas entregas:

## Fase 1 — Diseño y Modelado Base (Completada)
- Definición de entidades del dominio (`Transaction`, `Customer`) y excepciones personalizadas.
- Estructuración modular del repositorio (`domain/`, `repositories/`, `analysis/`, `services/`, `utils/`, `scripts/`, `config/`, `docs/`).

## Fase 2 — Carga de Datos y Persistencia (Completada)
- Implementación de `CsvDataLoader` para ingesta tipada en UTF-8 y manejo de errores (`DataLoadError`).
- Generación de dataset de prueba de 1,000,000 de registros y carga en MongoDB Atlas (`finradar.transactions`).
- Implementación de consultas y agregaciones en `MongoTransactionRepository`.

## Fase 3 — Analítica, Reportes y Documentación (Completada)
- Desarrollo de estrategias de detección de fraude, tendencias mensuales y segmentación RFM.
- Exportación de resultados en CSV/JSON, análisis exploratorio (`eda.md`) y dashboard en Power BI.
- Documentación completa del proyecto en la Wiki del repositorio.

## Fase 4 — Evolución y Escalabilidad (Planificada)
- Incorporación de modelos predictivos de fraude basados en machine learning.
- Exposición de servicios mediante API REST e integración continua de pruebas automatizadas.