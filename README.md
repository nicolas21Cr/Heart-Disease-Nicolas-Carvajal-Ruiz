# Análisis probabilístico de Heart Disease

**Autor:** Nicolás Carvajal Ruiz  
**Asignatura:** Aprendizaje de Máquina No Supervisado

## Objetivo

Analizar el conjunto Cleveland Heart Disease para identificar qué señales clínicas modifican la probabilidad de enfermedad cardíaca, aplicando fundamentos probabilísticos del Machine Learning.

## Dataset

Se utilizó el conjunto Heart Disease de UCI Machine Learning Repository, compuesto por 303 pacientes y 14 variables clínicas.

Fuente: https://archive.ics.uci.edu/dataset/45/heart+disease

## Principales resultados

- La prevalencia de enfermedad fue del 45,87 %.
- La probabilidad aumentó al 72,92 % en pacientes con dolor de pecho asintomático.
- Con angina inducida por ejercicio, la probabilidad posterior fue del 76,77 %.
- La frecuencia cardíaca máxima fue menor en pacientes con enfermedad.
- El colesterol, por sí solo, mostró poca capacidad para distinguir los grupos.

## Recomendación

Combinar diferentes señales clínicas para priorizar pacientes y evitar tomar decisiones basadas únicamente en una variable como el colesterol.

## Ejecución

El archivo `Proyecto_Heart_Disease.ipynb` puede abrirse en Google Colab. Después se debe seleccionar:

`Entorno de ejecución → Ejecutar todas`
