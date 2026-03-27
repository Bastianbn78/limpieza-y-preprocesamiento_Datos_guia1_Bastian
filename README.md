# limpieza-y-preprocesamiento_Datos_guia1_Bastian



Guía 1: Limpieza y Preprocesamiento de Datos

Este repositorio contiene mi desarrollo de la Guía 1.
El objetivo fue trabajar con un dataset de notas de estudiantes, limpiarlo y dejarlo listo para su análisis usando Python y Pandas.

Objetivo

A partir de un archivo con problemas de calidad de datos, se busca:

Obtener un dataset limpio
Generar un resumen general de rendimiento
Calcular promedios por carrera
Estructura del proyecto
preprocesamiento_datos_guia1_BastianV/
├── data/
│   └── notasdeestudiantes.csv
├── notebooks/
│   └── analisis.ipynb
├── outputs/
│   └── limpio.csv
├── src/
│   ├── limpieza.py
│   └── analisis.py
└── README.md
Limpieza de datos

En el módulo de limpieza se realiza lo siguiente:

Se estandarizan los nombres de columnas (minúsculas y sin espacios extra)
Se valida que existan las columnas necesarias
Se limpian los textos en nombre y carrera
Se normalizan las carreras usando equivalencias
Se convierten las notas a formato numérico (corrigiendo comas por puntos)
Se eliminan valores fuera del rango válido (1.0 a 7.0)
Se calcula el promedio de notas por estudiante
Se eliminan registros duplicados
Se filtran outliers usando el método IQR
Se completan valores faltantes con el promedio general
Análisis

En el módulo de análisis se generan:

Resumen general:

Total de estudiantes
Promedio general
Nota mínima
Nota máxima

Promedio por carrera:

Promedio de notas agrupado por carrera
Resultados

Al ejecutar el notebook se obtiene:

Dataset limpio en outputs/limpio.csv
Resumen general de notas
Promedios por carrera
