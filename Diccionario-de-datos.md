[Diccionario de Datos.md](https://github.com/user-attachments/files/34457061/Diccionario.de.Datos.md)


Diccionario de Datos — FinRadar Panamá S.A.

Este diccionario resume las entidades, campos y reglas principales de los datos transaccionales y de clientes en el proyecto.

Entidades y Campos Principales

Transaction (transacciones financieras): modela cada operación financiera y su conversión desde documentos o archivos CSV.

amount: monto de la transacción (convertido a número decimal / float en la carga CSV).

transaction_date: fecha de la transacción (convertida a fecha desde formato ISO).

merchant_category: categoría del comercio (usada en agrupaciones y cálculos por categoría).

is_fraud: indicador numérico entero (int) para identificar transacciones marcadas como fraude o sospechosas.

Customer (clientes): modela los datos del cliente y su relación con las transacciones y análisis como segmentación RFM.

Almacenamiento y Carga de Datos

MongoDB: base de datos finradar, colección transactions, consultada mediante MongoTransactionRepository (filtros, conteo y totales por categoría).

Carga CSV (CsvDataLoader): lee archivos en codificación UTF-8, convierte tipos de datos fila por fila y maneja errores de carga con DataLoadError.

Archivos generados o exportados (CSV / JSON): se mantienen fuera del control de versiones según .gitignore.