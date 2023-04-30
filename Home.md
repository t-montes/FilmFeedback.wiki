# Introducción

Desarrollo del proyecto del curso Inteligencia de Negocios.

## Enunciado

El enunciado del proyecto se puede encontrar [aquí](../tree/master/Proyecto_anal%C3%ADtica%20de%20textos_202310.pdf)

**Contexto:** Análisis de sentimientos en reseñas de películas

## Autores

- Tony Santiago Montes
- Luccas Rojas
- Brian Manuel Rivera

# Entregables - Proyecto 1, Parte 2

## Aplicación

Para el desarrollo de una aplicación en la cuál se pudiera utilizar el mejor modelo obtenido en la etapa 1, se tomaron tanto el [archivo de utilidades](../tree/master/utils.py) como el [mejor modelo](../tree/master/best_model.joblib) (en formato `.joblib`) obtenidos al final de la etapa 1. Ya con estos archivos, se desarrolló un proyecto en Django que implementa un API que permite una interacción mucho más sencilla con el modelo y un Front web, que permite la interacción natural de un usuario con el modelo.

Para poder hacer uso de la aplicación, se deben instalar todos los requerimientos y posteriormente, ya se puede correr la aplicación django; es decir correr estos dos comandos:

```bash
$ pip install -r requirements.txt
$ py manage.py runserver
```

## Documentación

Se creó un archivo de documentación con la descripción de la etapa 2 del proyecto, la justificación de cada una de las decisiones que se tomaron (tanto a nivel de software como a nivel de resultados), así como la aplicación resultante al final.

El documento se puede encontrar en [este enlace](../tree/master/docs_P2/Proyecto1BI-documentacion2.pdf).

Adjunto al archivo de documentación presentado, se creó un video explicativo en el que se demuestra en funcionamiento la aplicación, así como se explican las decisiones de Software que se tomaron.

El video del funcionamiento se puede encontrar en [este enlace](https://youtu.be/3d27hOW2ZQ8).


# Entregables - Proyecto 1, Parte 1

## Código

Todo el desarrollo del proyecto se realizó en un archivo Jupyter que contiene tanto el código desarrollado en cada una de las etapas, como descripciones específicas que acompañan el código en cada sección. Para poder ejecutar este archivo correctamente, se debe correr en una máquina con Python instalado y haber instalado correctamente todas las librerías del código (`$ pip install ...`).

El código Jupyter se puede encontrar en [este enlace](../tree/master/docs_P1/Proyecto1BI.ipynb).

Como resultado de las etapas de entendimiento y prefilamiento de los datos, se obtuvo un conjunto de datos limpios y listos para ser ingresados a los 3 algoritmos de Machine Learning implementados (Regresión logística, Naive Bayes y SVC).

El conjunto de datos limpios se puede encontrar en [este enlace](../tree/master/docs_P1/data/data_cleaned.csv).

Finalmente, después del análisis de los 3 modelos realizados y sus métricas, se seleccionó el mejor modelo y se exportó como modelo Joblib, listo para ser utilizado por el cliente con nuevos datos.

El archivo joblib del mejor modelo se puede encontrar en [este enlace](../tree/master/best_model.joblib).

## Documentación

Se creó un archivo de documentación con la descripción de la primera etapa del proyecto, la justificación de cada una de las decisiones que se tomaron, así como los resultados y todo lo requerido.

El documento se puede encontrar en [este enlace](../tree/master/docs_P1/Proyecto1BI-documentacion.pdf).

Adjunto al archivo de documentación presentado, se creó un video explicativo en el que se explican los aspectos y las decisiones más relevantes del proyecto, así como los resultados obtenidos y las conclusiones del desarrollo del proyecto.

El video se puede encontrar en [este enlace](https://youtu.be/0pDxSlsQr38).

## Prueba

Finalmente, y de caracter *adicional*, se presenta también un código de prueba para ilustrar cómo el cliente podría utilizar el modelo Joblib exportado, con el fin de que este proceso sea mucho más claro, ya que se requiere de un preprocesamiento que está incluido en un archivo de [utilidades](../tree/master/utils.py).

El archivo de ejemplo para importar y utilizar el modelo joblib obtenido, se puede encontrar en [este enlace](../tree/master/usage_example.py).
