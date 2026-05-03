# ML Supervisado — Clasificación Cardiovascular y Regresión de Precios

Two ML pipelines: (A) cardiac risk classification on Framingham Heart Study + cyberbullying detection in tweets (NLP); (B) house price regression. ROC curves, AUC, R².

---

## Descripción

Pipeline A: clasificación riesgo coronario (Framingham) + cyberbullying en tweets (NLP básico). Pipeline B: regresión de precio de vivienda. Curvas ROC, AUC, R².

## Resultados y hallazgos clave

- **Clasificación (Framingham):** Logistic Regression AUC=0.74 vs Random Forest AUC=0.81
- **NLP:** detección de cyberbullying en tweets (TF-IDF + clasificador)
- **Regresión vivienda:** Linear Regression R²=0.72 vs Gradient Boosting R²=0.87
- Feature selection por correlación e importancia de variables
- Análisis curvas ROC y selección de umbral óptimo

## Archivos

Datasets: `framingham.csv`, `cyberbullying_tweets.csv`, `houses.csv`

## Tecnologías

`Python` `scikit-learn` `classification` `regression` `NLP` `ROC` `machine-learning`

---

*Proyecto de análisis de datos · [Ver portfolio completo](https://github.com/silviagarcialara05-cloud)*
