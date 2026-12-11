# Base de Datos

**FinRadar Panamá S.A.** utiliza una arquitectura NoSQL en MongoDB para almacenar y consultar grandes volúmenes de transacciones financieras de forma escalable.

## Configuración y Almacenamiento

- **Motor de base de datos:** MongoDB Atlas (clúster en la nube).
- **Base de datos:** `finradar`.
- **Colección principal:** `transactions` (almacena millones de registros transaccionales).
- **Capa de acceso (`repositories/`):** gestionada mediante `MongoTransactionRepository` en `mongo_transaction_repository.py`, encapsulando filtros, conteos y totales por categoría (`find_by_filter`, `count`, `total_amount_by_category`).

## Ingesta y Validación

- **Carga masiva:** los datos generados o importados desde CSV en UTF-8 se procesan fila por fila mediante `CsvDataLoader` (`utils/csv_data_loader.py`).
- **Tipado y control de errores:** se validan tipos de datos (`float`, `int`, fechas ISO) antes de persistir, capturando inconsistencias mediante `DataLoadError`.
- **Seguridad:** las credenciales de conexión se gestionan en `config/` fuera del control de versiones.