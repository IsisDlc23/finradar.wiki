# Futuras Mejoras

A partir de la arquitectura modular actual de **FinRadar Panamá S.A.**, se plantean las siguientes mejoras técnicas y funcionales para futuras iteraciones:

## Mejoras Técnicas y Funcionales

- **Procesamiento en tiempo real:** incorporar colas de mensajes o flujos de eventos para analizar transacciones al momento de registrarse, complementando la carga por lotes desde CSV.
- **Modelos predictivos de fraude:** integrar algoritmos de aprendizaje automático (machine learning) junto con las reglas actuales en `fraud_detection_strategy.py` para mejorar la precisión de detección.
- **Interfaz web o API REST:** exponer los servicios de `analysis_service.py` y `report_service.py` mediante endpoints para consultar resultados sin depender únicamente de consola o archivos exportados.
- **Automatización de pruebas:** ampliar la cobertura de pruebas unitarias e integración para validadores CSV, consultas en MongoDB y estrategias de análisis.
- **Actualización dinámica del dashboard:** conectar Power BI directamente a vistas o exportaciones automatizadas para evitar actualizaciones manuales.