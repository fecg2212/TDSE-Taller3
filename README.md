# Taller: Análisis y Diseño de Redes Neuronales Convolucionales

## Contexto y Motivación

En este taller abordamos las **redes neuronales convolucionales (CNN)** no como cajas negras, sino como **componentes arquitectónicos** cuyas decisiones de diseño influyen directamente en el rendimiento, la escalabilidad y la interpretabilidad de los modelos.

El foco principal está en las **capas convolucionales**, analizándolas como un ejemplo concreto de cómo se introduce *inductive bias* en los sistemas de aprendizaje automático. En lugar de seguir una receta predefinida, se propone un enfoque exploratorio y razonado.

A lo largo del trabajo, se seleccionará un **dataset real de imágenes** y se diseñará una arquitectura convolucional desde cero, justificando cada decisión tomada.

---

## Objetivo General

El objetivo de este taller es comprender **por qué y cómo** funcionan las capas convolucionales, compararlas con arquitecturas no convolucionales y evaluar su impacto en problemas de datos visuales.

---

## Enfoque del Trabajo

Durante el desarrollo del taller se trabajará en los siguientes ejes:

- Exploración básica de un dataset de imágenes (EDA orientado a redes neuronales).
- Construcción de un modelo base **sin capas convolucionales** como punto de comparación.
- Diseño intencional de una **arquitectura CNN**, evitando modelos copiados de tutoriales.
- Experimentación controlada sobre decisiones clave de la capa convolucional.
- Análisis e interpretación de los resultados obtenidos desde una perspectiva arquitectónica.
- Entrenamiento y despliegue del modelo utilizando **AWS SageMaker**.

---

## Dataset

Cada estudiante seleccionará de manera autónoma un dataset público adecuado para redes convolucionales, justificando su elección en función de las características de los datos y del problema a resolver.

---

## Nota

Este repositorio documenta tanto el **proceso de razonamiento** como los resultados experimentales. La claridad en las decisiones arquitectónicas y su justificación es tan importante como el desempeño final del modelo.
