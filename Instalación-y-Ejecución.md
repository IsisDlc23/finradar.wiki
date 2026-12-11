Instalación y Ejecución
Requisitos Previos
Python 3 instalado en el equipo.

Acceso a MongoDB (clúster configurado con la base de datos finradar y la colección transactions).

Git y acceso al repositorio del proyecto.

Pasos de Instalación
Clonar el repositorio y cambiar a la rama de trabajo correspondiente (develop o main).

Instalar las dependencias del proyecto desde la raíz ejecutando:
pip install -r requirements.txt

Configurar los parámetros de conexión a MongoDB en config/ (manteniendo credenciales sensibles fuera del repositorio).

Cómo Ejecutar el Proyecto
Generar datos de prueba: ejecutar scripts/generar_dataset_finradar.py desde la terminal (los archivos CSV y exportaciones se mantienen fuera de Git según .gitignore).

Revisar exploración de datos (EDA): ejecutar scripts/eda.py y consultar el reporte en docs/eda.md.

Ejecutar la aplicación principal: correr main.py para ejecutar la carga de datos, repositorios, estrategias de análisis y exportación de resultados.}



Se realizó la comprobación del total de registros insertados y coinciden.

<img width="1600" height="725" alt="WhatsApp Image 2026-12-11 at 10 48 06 AM" src="https://github.com/user-attachments/assets/64596784-4455-415b-9406-8495cac4a56a" />


<img width="1600" height="583" alt="WhatsApp Image 2026-12-11 at 11 04 53 AM (1)" src="https://github.com/user-attachments/assets/8340dd45-d6e3-4bf2-a24e-a6491e762d44" />
