# Estructura del Proyecto

El código y la documentación de **FinRadar Panamá S.A.** están separados por responsabilidad para facilitar el mantenimiento y el trabajo en equipo.

## Carpetas y Archivos Principales

- **domain/:** entidades (`customer.py`, `transaction.py`) y excepciones del dominio (`exceptions.py`).
- **repositories/:** acceso y consultas a MongoDB mediante `mongo_transaction_repository.py`.
- **analysis/:** estrategias de análisis (`fraud_detection_strategy.py`, `monthly_trend_strategy.py`, `rfm_segmentation_strategy.py`), base/resultados y `strategy_factory.py`.
- **services/:** coordinación de flujos (`analysis_service.py`, `report_service.py`) y exportación (`result_writer.py`).
- **utils/:** utilidades como `csv_data_loader.py` para lectura en UTF-8 y conversión de tipos.
- **scripts/:** scripts de apoyo como `generar_dataset_finradar.py` y `eda.py`.
- **config/:** parámetros y configuración del proyecto.
- **docs/:** documentación técnica, imágenes (`img/`), análisis exploratorio (`eda.md`) y dashboard (`finradar_dashboard.pbix`).
- **main.py y requirements.txt:** punto de entrada principal y dependencias de Python.