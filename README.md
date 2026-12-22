
# Análisis de sentimientos con Machine Learning

Proyecto académico de procesamiento de lenguaje natural (NLP)
orientado a la clasificación de sentimientos en reseñas de películas.

## Objetivo

Clasificar reseñas cinematográficas en dos categorías:
sentimiento positivo y sentimiento negativo.

## Tecnologías utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset

IMDB Movie Reviews.

El notebook selecciona hasta 5,000 reseñas positivas
y 5,000 negativas para construir una muestra balanceada.

## Metodología

1. Carga y exploración del conjunto de datos.
2. Selección de reseñas positivas y negativas.
3. División de datos en entrenamiento (67%) y prueba (33%).
4. Vectorización del texto mediante TF-IDF.
5. Exclusión de palabras comunes del idioma inglés.
6. Entrenamiento de un clasificador SVM con kernel lineal.
7. Predicción de sentimientos.
8. Evaluación del rendimiento del modelo.

## Modelo de clasificación

Support Vector Machine (SVM) mediante SVC de Scikit-learn,
configurado con un kernel lineal.

## Métricas de evaluación

- Accuracy.
- F1-score.
- Classification Report.
- Matriz de confusión.

## Instalación de dependencias

    pip install numpy pandas matplotlib seaborn scikit-learn jupyter

## Ejecución

El conjunto de datos debe estar disponible en:

    data/IMDB Dataset.csv

Abrir el notebook mediante:

    jupyter notebook 1_analisis_sentimiento.ipynb

## Estado del proyecto

El notebook contiene el flujo de procesamiento,
entrenamiento y evaluación del modelo.

Los resultados numéricos están pendientes de verificación,
ya que el archivo no contiene salidas de ejecución guardadas.

## Contexto académico

Proyecto correspondiente a la formación en Ingeniería
en Desarrollo de Inteligencia Artificial en Hybridge Education.

Repositorio original:
https://github.com/PinedaAlan/analisis_de_sentimientos
