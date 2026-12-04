# Detección de fraude con tarjetas de crédito 💳

Modelo de Machine Learning para detectar transacciones fraudulentas en un
dataset altamente desbalanceado (0,17% de fraudes), optimizando el costo
total para el banco.

## Resultados principales
- Random Forest con PR-AUC de 0,873 (frente a 0,743 del modelo base).
- Ajuste del umbral de decisión según costos de negocio: **reducción del 40% del costo total**.
- Detección de 86 de 98 fraudes con solo 34 falsas alarmas en ~57.000 transacciones.

## Qué aprendí
- Por qué el accuracy engaña en problemas desbalanceados.
- Diferencia entre mejorar la capacidad del modelo (PR-AUC) y mover el umbral.
- Cómo evitar la fuga de datos (escalado y elección del umbral sin usar el conjunto de prueba).
- Traducir métricas técnicas a costos de negocio.

## Tecnologías
Python · pandas · scikit-learn · matplotlib · Google Colab

## Cómo ejecutarlo
Abrí el notebook en Google Colab y ejecutá todas las celdas.
Los datos se descargan automáticamente desde Kaggle.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/facundo-silva/deteccion-fraude-tarjetas/blob/main/deteccion_fraude_tarjetas.ipynb)

Datos: [Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) (Kaggle, ULB)
