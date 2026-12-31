[In English](README.md)

# Detección temprana de Alzheimer con análisis multimodal

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)

Este repositorio contiene el código fuente desarrollado para el Trabajo de Fin de Grado (TFG) del Doble Grado en Ingeniería Informática y Matemáticas de la Universidad Complutense de Madrid (UCM), titulado **"Detección temprana de Alzheimer con análisis multimodal"**.

El proyecto propone un sistema de *Machine Learning* capaz de distinguir entre pacientes con demencia y controles sanos a partir del habla espontánea, utilizando la tarea de descripción visual *Cookie Theft* del corpus clínico **DementiaBank** (Pitt Corpus).

## Estructura del Proyecto

El código está organizado en cuatro cuadernos de Jupyter secuenciales que abarcan todo el ciclo de vida del dato, desde la extracción hasta la interpretabilidad clínica:

* **`crear_matrices.ipynb`**: Scripts para el procesamiento inicial del corpus. Comprende la extracción de características lingüísticas (sintácticas y léxicas) a partir de transcripciones CHAT, el procesamiento de características acústicas desde los archivos de audio, y la consolidación de los datos en matrices tabulares.
* **`algoritmia_preprocesado.ipynb`**: Fase 1 (E1 - E3). Comparativa de estrategias de imputación de valores faltantes (Media, Mediana, KNN), evaluación empírica del impacto de diversas técnicas de normalización y análisis de distribución del peso entre los grupos.
* **`algoritmia_experimentos.ipynb`**: Fase 2 (E4 - E9). Búsqueda del mejor clasificador binario. Incluye la evaluación de la contribución por modalidad (Acústica vs. Lingüística), técnicas de selección de características y el ajuste exhaustivo de hiperparámetros.
* **`algoritmia_shap.ipynb`**: Fase 3 (E10 - E11). Análisis de interpretabilidad mediante valores **SHAP** (global y local) y una desagregación estratificada del rendimiento predictivo en función de la severidad cognitiva (evaluada mediante MMSE) para validar la utilidad clínica del modelo final.

## Sobre los Datos (DementiaBank)

Por estrictos motivos de privacidad y cumplimiento de licencias clínicas, **los datos originales de audio y las transcripciones no están incluidos en este repositorio**. 

Para reproducir los experimentos, es necesario solicitar acceso al corpus Pitt de DementiaBank a través del consorcio [TalkBank](https://dementia.talkbank.org/). Una vez concedido el acceso, los archivos de audio e hipertexto deberán ubicarse en las rutas locales correspondientes especificadas en el cuaderno `crear_matrices.ipynb`.

## Requisitos de Ejecución

El código ha sido desarrollado en Python. Para la correcta ejecución de los cuadernos, el entorno debe contar con las principales librerías de análisis de datos y aprendizaje automático del ecosistema científico, destacando:
* `scikit-learn` para el modelado y preprocesamiento.
* `pandas` y `numpy` para la manipulación de las matrices de datos.
* `shap` para el marco de interpretabilidad del modelo.
* Herramientas de extracción de características acústicas y visualización de datos (`matplotlib`, `seaborn`).

## Autoría y Licencia

Este proyecto ha sido desarrollado como Trabajo de Fin de Grado en la Universidad Complutense de Madrid (2026).

El código fuente de este repositorio se distribuye bajo la licencia **MIT**. Se permite su uso, modificación y distribución para fines de investigación o desarrollo, siempre que se cite la autoría original.
