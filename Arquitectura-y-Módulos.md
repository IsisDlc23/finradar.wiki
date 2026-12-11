# Arquitectura y Módulos — FinRadar Panamá S.A.

Este proyecto está organizado en módulos en Python para separar la carga de datos, el modelo del dominio, el acceso a base de datos, el análisis y la exportación de resultados.

## Estructura de Carpetas y Archivos

- **`domain/`**: define las entidades y reglas centrales del dominio.
  - `customer.py`: modela la entidad cliente.
  - `transaction.py`: modela la entidad transacción y conversión desde documentos.
  - `exceptions.py`: excepciones personalizadas del dominio (por ejemplo, errores de repositorio, exportación o carga de datos).
- **`repositories/`**: maneja la persistencia y consultas en MongoDB.
  - `mongo_transaction_repository.py`: encapsula el acceso a la colección `transactions` mediante `MongoTransactionRepository` (`find_by_filter`, `count`, `total_amount_by_category`).
- **`analysis/`**: contiene las estrategias y fábricas de análisis.
  - `analysis_strategy.py` y `analysis_result.py`: base de estrategias y estructura de resultados.
  - `fraud_detection_strategy.py`: estrategia para detectar movimientos sospechosos/fraude.
  - `monthly_trend_strategy.py`: estrategia para tendencias mensuales.
  - `rfm_segmentation_strategy.py`: estrategia de segmentación RFM.
  - `strategy_factory.py`: fábrica para crear/seleccionar estrategias.
- **`services/`**: coordina los flujos del sistema y la salida de resultados.
  - `analysis_service.py` y `report_service.py`: servicios de análisis y reportes.
  - `result_writer.py`: exportadores de resultados (`ResultWriter`, `CsvWriter`, etc. para CSV/JSON).
- **`utils/`**: utilidades transversales.
  - `csv_data_loader.py`: `CsvDataLoader` para leer CSV en UTF-8 y convertir tipos (`amount` a `float`, `transaction_date` a fecha, `is_fraud` a `int`) manejando `DataLoadError`.
- **`scripts/`**: scripts de apoyo para generación de datos y exploración.
  - `generar_dataset_finradar.py`: genera datos de prueba para el proyecto.
  - `eda.py`: análisis exploratorio de datos.
- **`config/`**: archivos de configuración del proyecto.
- **`docs/`**: documentación técnica, imágenes (`img/`), análisis exploratorio (`eda.md`) y dashboard (`finradar_dashboard.pbix`).
- **`main.py` y `requirements.txt`**: punto de entrada principal y dependencias de Python.

## Flujo General del Sistema
1. Se generan o cargan datos transaccionales (mediante script de dataset y `CsvDataLoader`)[cite: 3, 4, 10].
2. Las transacciones se almacenan y consultan en MongoDB a través de `MongoTransactionRepository`[cite: 3, 8].
3. Los servicios y estrategias en `analysis/` y `services/` procesan los datos (fraude, tendencia mensual, RFM)[cite: 5, 9].
4. Los resultados se exportan (CSV/JSON) o se revisan mediante EDA y dashboard[cite: 6, 9].