Manual de Usuario — FinRadar Panamá S.A.
Este manual explica de forma sencilla cómo preparar los datos, ejecutar los análisis y consultar los resultados del sistema.

1. Antes de Empezar
Verifica que tengas conexión a internet y acceso a la base de datos configurada.

Asegúrate de contar con los datos de prueba generados o cargados antes de revisar reportes.

2. Tareas Principales
Cómo generar datos de prueba
Abre la terminal en la carpeta del proyecto.

Ejecuta el script de generación de datos (scripts/generar_dataset_finradar.py).

Espera a que el proceso termine y confirme las filas generadas.

Cómo ejecutar los análisis de transacciones
Verifica que la base de datos y los archivos de entrada estén listos.

Ejecuta el programa principal (main.py).

Revisa los resultados generados en consola o en los archivos exportados (CSV o JSON).

Cómo consultar el análisis exploratorio y el dashboard
Abre docs/eda.md para ver el resumen estadístico, gráficos y hallazgos del análisis exploratorio.

Si necesitas visualización interactiva, abre docs/finradar_dashboard.pbix en Power BI Desktop.

3. Preguntas Frecuentes (FAQ)
¿Qué hago si ocurre un error al cargar el archivo CSV? Revisa que el archivo exista en la ruta esperada, esté codificado en UTF-8 y tenga los formatos correctos en monto (amount), fecha (transaction_date) e indicador de fraude (is_fraud).

¿Qué hago si falla la conexión con la base de datos? Comprueba tu conexión a internet y verifica que los datos de conexión en la configuración sean correctos.

¿Por qué no veo los archivos CSV en GitHub? Por configuración del repositorio (.gitignore), los datasets y exportaciones generadas localmente no se suben al control de versiones.