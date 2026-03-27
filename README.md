# 🧹 Limpieza y Preprocesamiento de Datos — Guía 1  
**Autor:** Bastian  

---

## 📌 Descripción
Este repositorio contiene el desarrollo de la **Guía 1: Limpieza y Preprocesamiento de Datos**.  
El objetivo fue trabajar con un **dataset de notas de estudiantes**, corregir problemas de calidad y dejarlo listo para análisis utilizando **Python** y **Pandas**.

---

## 🎯 Objetivo
A partir de un archivo con problemas de calidad de datos, se busca:

- ✅ Obtener un **dataset limpio**
- ✅ Generar un **resumen general de rendimiento**
- ✅ Calcular **promedios por carrera**

---

## 🧰 Tecnologías usadas
- **Python**
- **Pandas**
- Jupyter Notebook (para ejecutar y visualizar resultados)

---

## 🗂️ Estructura del proyecto
```text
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
```

---

## 🧼 Limpieza de datos
En el módulo de limpieza se realiza lo siguiente:

- Estandarización de nombres de columnas (minúsculas y sin espacios extra)
- Validación de columnas necesarias
- Limpieza de textos en **nombre** y **carrera**
- Normalización de carreras usando equivalencias
- Conversión de notas a formato numérico (corrigiendo comas por puntos)
- Eliminación de valores fuera del rango válido (**1.0 a 7.0**)
- Cálculo del promedio de notas por estudiante
- Eliminación de registros duplicados
- Filtrado de outliers usando el método **IQR**
- Completar valores faltantes con el promedio general

---

## 📊 Análisis
En el módulo de análisis se generan:

### Resumen general
- Total de estudiantes
- Promedio general
- Nota mínima
- Nota máxima

### Promedio por carrera
- Promedio de notas agrupado por carrera

---

## ✅ Resultados
Al ejecutar el notebook se obtiene:

- 📄 Dataset limpio en: `outputs/limpio.csv`
- 📈 Resumen general de notas
- 🏫 Promedios por carrera

---
