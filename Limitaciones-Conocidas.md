# Limitaciones Conocidas

Durante el desarrollo y pruebas de **FinRadar Panamá S.A.**, se identificaron las siguientes consideraciones técnicas y operativas:

## Restricciones Técnicas y de Datos

- **Datos sintéticos de prueba:** el volumen actual de transacciones (1,000,000 de registros) se genera mediante `scripts/generar_dataset_finradar.py` para fines académicos y de simulación, por lo que no corresponde a operaciones bancarias reales en producción.
- **Archivos excluidos del repositorio:** por configuración de `.gitignore`, los datasets CSV generados y los archivos exportados (CSV/JSON) no se almacenan en GitHub y deben generarse o cargarse localmente.
- **Dependencia de conectividad externa:** el acceso a los datos requiere conexión a internet estable y credenciales válidas hacia el clúster en MongoDB Atlas.
- **Validación estricta de formato CSV:** `CsvDataLoader` exige codificación UTF-8, fechas en formato ISO y tipos numéricos válidos (`amount`, `is_fraud`), deteniendo la carga con `DataLoadError` ante registros mal formados.
- **Ejecución por consola:** el procesamiento principal (`main.py`) opera mediante línea de comandos y archivos exportados, sin una interfaz web en tiempo real integrada.