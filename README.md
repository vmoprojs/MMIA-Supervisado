## 20. README sugerido para GitHub

El repositorio puede incluir un archivo `README.md` con la siguiente estructura:

```markdown
# Predicción de discontinuidad empresarial en Ecuador usando Machine Learning

Este proyecto utiliza información financiera de empresas ecuatorianas reportadas en Supercias entre 2018 y 2023 para predecir la salida permanente del panel observado.

## Objetivo

Predecir si una empresa presente en 2018 deja de aparecer en los años posteriores 2019--2023.

## Variable objetivo

`salida_permanente = 1` si la empresa aparece en 2018 y no vuelve a aparecer entre 2019 y 2023.

`salida_permanente = 0` si la empresa aparece al menos una vez entre 2019 y 2023.

## Modelos comparados

- Regresión logística regularizada
- XGBoost

## Métrica principal

F1-score, complementada con accuracy, precision, recall, ROC-AUC y PR-AUC.

## Validación

Repeated Stratified K-Fold cross-validation con 10 folds y 10 repeticiones.

## Fuente de datos

Datos leídos desde:
https://github.com/vmoprojs/DataLectures/blob/master/ML/datos_supercias_limpios_2018_2023.zip

## Nota metodológica

La salida permanente del panel no debe interpretarse automáticamente como quiebra legal, sino como un proxy de discontinuidad empresarial observada.
```