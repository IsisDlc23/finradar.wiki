# Instalación y Ejecución

## Requisitos Previos
- Python 3 instalado en el equipo.
- Acceso a MongoDB (clúster configurado con la base de datos `finradar` y la colección `transactions`).
- Git y acceso al repositorio del proyecto.

## Pasos de Instalación
1. Clonar el repositorio y cambiar a la rama de trabajo correspondiente (`develop` o `main`).
2. Instalar las dependencias del proyecto desde la raíz:

```bash
pip install -r requirements.txt

3. Configurar los parámetros de conexión a MongoDB en `config/` (manteniendo credenciales sensibles fuera del repositorio).

## Cómo Ejecutar el Proyecto

1. **Generar datos de prueba:** ejecutar `scripts/generar_dataset_finradar.py` desde la terminal (los archivos CSV y exportaciones se mantienen fuera de Git según `.gitignore`).
2. **Revisar exploración de datos (EDA):** ejecutar `scripts/eda.py` y consultar el reporte en `docs/eda.md`.
3. **Ejecutar la aplicación principal:** correr `main.py` para ejecutar la carga de datos, repositorios, estrategias de análisis y exportación de resultados.