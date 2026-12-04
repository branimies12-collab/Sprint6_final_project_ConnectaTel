# Sprint6_final_project_ConnectaTel
Versión final: Analisis y segmentación de clientes ConnectaTel

1. Objetivo del proyecto

Analizar la información de clientes y sus registros de uso para comprender los patrones de consumo de llamadas y mensajes, identificar segmentos de usuarios y detectar posibles valores atípicos. A partir de los resultados, se plantean oportunidades y recomendaciones comerciales para ConnectaTel.

2. Datasets utilizados
El análisis utiliza 3 conjuntos de datos:
- plans: planes ofrecidos por la empresa
- users: información de los clientes
- usage: registros de uso de los servicios

3. Etapas del análisis
- Exploración inicial: revisión de dimensiones, columnas, tipos de datos y estadísticas descriptivas de los conjuntos de datos.
- Limpieza y preparación: identificación de valores faltantes, marcadores de datos inválidos y fechas fuera del rango esperado.
- Datos por usuario: cálculo de la cantidad de mensajes, cantidad de llamadas y minutos totales de llamadas para cada usuario.
- Relación de información: combinación de los datos de clientes con las métricas de uso para construir el DataFrame user_profile.
- Visualización: elaboración de histogramas por distribución de edad, mensajes, llamadas y minutos de llamadas, diferenciando por plan.
- Detección de valores atípicos: utilización de diagramas de caja (boxplots) y del método del rango intercuartílico (IQR) para identificar los valores extremos.
- Segmentación de clientes: clasificación de los usuarios por nivel de uso (Bajo uso, Uso medio y Alto uso) y por edad (Joven, Adulto y Adulto Mayor).
- Conclusiones y recomendaciones: interpretación de los segmentos y patrones encontrados, junto con propuestas para optimizar los planes, mejorar la retención y evaluar la rentabilidad.

4. El proyecto fue cargado en GitHub, pero puede ser visualizado también desde Google Collab

5. Guía breve de reproducción

Para reproducir el análisis:
- Preparar los 3 datasets originales (plans, users y usage).
- Abrir el notebook y ejecuta las importaciones de bibliotecas y la carga de datos.
- Ejecutar secuencialmente las etapas importación de librerias, exploración, limpieza, integración, generación de gráficos, límites IQR y creación de columnas de segmentación (edad y nivel de uso).
- Revisar las conclusiones y recomendaciones generadas a partir de los resultados.
