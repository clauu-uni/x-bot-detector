# AutentiX — Modelación Estadística y Machine Learning

![R](https://img.shields.io/badge/R-4.3+-276DC3?style=flat&logo=r)
![RStudio](https://img.shields.io/badge/RStudio-75AADB?style=flat&logo=rstudio&logoColor=white)
![Statistical Modeling](https://img.shields.io/badge/Models-GLM%20%7C%20GLMM%20%7C%20GAM%20%7C%20GAMM-orange.svg)

Este directorio contiene el desarrollo estadístico, la validación y los objetos serializados de los modelos predictivos utilizados en **AutentiX** para la detección de cuentas automatizadas (bots) en X (Twitter).

---

## Contenido de la Carpeta

* **`AutentiX_modelos.Rmd`**: Documento principal en R Markdown con el análisis exploratorio, comprobación de asunciones, entrenamiento paso a paso, cálculo de métricas de validación y matrices de confusión.
* **`AutentiX_modelos.html`**: Informe compilado y listo para visualizar en cualquier navegador sin necesidad de ejecutar código en R.
* **`all_models.rds`**: Archivo consolidado que agrupa los modelos entrenados (`modelo2`, `modelo3`, `modelo4` y `modelob2c`) para evitar tiempos de entrenamiento de horas al compilar el informe.
* **`metrics.rds`**: Archivo serializado con todas las métricas precalculadas (tabla `AIC`, valores `BSS` por bootstrap/holdout y valores `AUC`).

> **Nota sobre el Modelo 5 (`modelo5b.rds`):** Debido al elevado peso del objeto GAMM completo (~2.89 GB), este archivo no se incluye en el repositorio de GitHub por superar el límite de 100 MB por archivo. No obstante, sus métricas de evaluación (`tabla_aic`, `BSS5`, `AUC_modelo5gam` y `AUC_modelo5mer`) sí están almacenadas dentro de `metrics.rds`.

---

## Evolución y Comparativa de Modelos

El estudio parte de una base de datos de **37.438 observaciones** (`datos_b2b.csv`) y evoluciona iterativamente para resolver los problemas detectados en el diagnóstico de cada modelo:

1. **Modelo 1 (`GLM` Base):** Regresión logística con variables en escala original. Detectó problemas severos de multicolinealidad (`VIF > 10` entre variables redundantes como `has_language`/`has_description` y `statuses_count`/`average_tweets_per_day`) y falta de linealidad por la dispersión extrema de los datos en redes sociales (Ley de Potencias).
2. **Modelo 2 (`Elastic Net` + `GLM` depurado):** Incorporación de transformaciones logarítmicas (`log1p`) y selección de variables mediante regularización. Mejoró notablemente el ajuste respecto al modelo base.
3. **Modelo 3 (`GLMM`):** Modelo lineal generalizado mixto con efecto aleatorio en el intercepto por idioma `(1 | lang)` para capturar la variabilidad entre comunidades lingüísticas.
4. **Modelo 4 (`GAM` — Modelo Final B2B):** Modelo Aditivo Generalizado con funciones de suavizado (*splines*) sobre las variables numéricas transformadas. Captura con precisión las relaciones no lineales con la probabilidad de ser bot, alcanzando un **AUC de ~0.893** y un **BSS corregido de ~0.449**.
5. **Modelo 5 (`GAMM`):** Combinación de suavizados no lineales con efectos aleatorios por idioma agrupado `(1 | lang_grp)`. Ofrece un rendimiento predictivo similar al Modelo 4 (`AUC ~0.895`), pero con un coste computacional significativamente mayor.
6. **Modelo B2C (`GAM` Ligero):** Variante optimizada del Modelo 4 en la que se prescinde de la variable `favourites_count` para adaptarse a los datos accesibles en tiempo real desde la extensión de Google Chrome.

---

## Cómo Ejecutar y Reproducir el Análisis

### 1. Requisitos previos
Asegúrate de tener instalados **R** y **RStudio**, junto con los paquetes utilizados en el script:

```r
install.packages(c(
  "tidyverse", "readr", "readxl", "forcats", "car", "caret",
  "lme4", "mgcv", "gamm4", "glmnet", "DHARMa", "performance",
  "ggeffects", "gridExtra", "corrplot", "repmod", "clickR"
))
