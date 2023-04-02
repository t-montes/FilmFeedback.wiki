# Introducción

Desarrollo del proyecto del curso Inteligencia de Negocios.

## Enunciado

El enunciado del proyecto se puede encontrar [aquí](../../tree/master/Proyecto_anal%C3%ADtica%20de%20textos_202310.pdf)

**Contexto:** Análisis de sentimientos en reseñas de películas

## Autores

- Tony Santiago Montes
- Luccas Rojas
- Brian Manuel Rivera

# Entregables - Proyecto 1

## Jupyter

Todo el desarrollo del proyecto se realizó en un archivo Jupyter que contiene tanto el código desarrollado en cada una de las etapas, como descripciones específicas que acompañan el código en cada sección. Para poder ejecutar este archivo correctamente, se debe correr en una máquina con Python instalado y haber instalado correctamente todas las librerías del código (`$ pip install ...`).

El código Jupyter se puede encontrar en [este enlace](../../tree/master/Entregables_P1/Proyecto1BI.ipynb).

Como resultado de las etapas de entendimiento y prefilamiento de los datos, se obtuvo un conjunto de datos limpios y listos para ser ingresados a los 3 algoritmos de Machine Learning implementados (Regresión logística, Naive Bayes y SVC).

El conjunto de datos limpios se puede encontrar en [este enlace](../../tree/master/Entregables_P1/data/data_cleaned.csv).

Finalmente, después del análisis de los 3 modelos realizados y sus métricas, se seleccionó el mejor modelo y se exportó como modelo Joblib, listo para ser utilizado por el cliente con nuevos datos.

El archivo joblib del mejor modelo se puede encontrar en [este enlace](../../tree/master/Entregables_P1/best_model.joblib).

## Documentación

Se creó un archivo de documentación con la descripción de cada una de las etapas desarrolladas en el proyecto, la justificación de cada una de las decisiones que se tomaron, así como los resultados y todo lo requerido.

El documento se puede encontrar en [este enlace](../../tree/master/Entregables_P1/Proyecto1BI-documentacion.pdf).

Adjunto al archivo de documentación presentado, se creó un video explicativo en el que se explican los aspectos y las decisiones más relevantes del proyecto, así como los resultados obtenidos y las conclusiones del desarrollo del proyecto.

El video se puede encontrar en [este enlace](https://youtu.be/0pDxSlsQr38).

# Prueba

Finalmente, y de caracter *adicional*, se presenta también un código de prueba para ilustrar cómo el cliente podría utilizar el modelo Joblib exportado, con el fin de que este proceso sea mucho más claro, ya que se requiere de un preprocesamiento que está incluido en un archivo de [utilidades](../../tree/master/Entregables_P1/utils.py).

El archivo de ejemplo para importar y utilizar el modelo joblib obtenido, se puede encontrar en [este enlace](../../tree/master/Entregables_P1/usage_example.py).
