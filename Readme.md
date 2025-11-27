# Diabetes Prediction - Logistic Regression from Scratch (see the Ru version below)

## Project Overview
This project implements Logistic Regression from scratch for diabetes prediction using the Pima Indians Diabetes dataset. Includes comprehensive EDA, data preprocessing, and comparison with scikit-learn implementation.
## Dataset
Pima Indians Diabetes Database
- Source: https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database
- Download and place in `data/` folder before running
## Key Features
- Custom Logistic Regression implementation with gradient descent
- Comparative analysis with scikit-learn
- Extensive EDA and data cleaning
- Feature importance analysis
- Model performance evaluation

## Results
- Custom Model Accuracy: 73.38%
- Sklearn Model Accuracy: 70.13%
- Custom model detects 8 more diabetes cases
- Top 3 most important features: Glucose, BMI, Pregnancies

## Project Structure
- Data analysis and preprocessing
- Custom model implementation
- Sklearn model comparison
- Feature importance analysis

## Installation
```bash
git clone [repository-url]
cd diabetes-prediction
pip install -r requirements.txt
jupyter notebook
```
## Note
### Based on Modeling Results:
- Most Important Features: Glucose, BMI, Pregnancies  
- In multivariate analysis, number of pregnancies proved more significant than age
- The model revealed hidden relationships between features

## Why Different Methods Show Different Results?

- Correlation measures pairwise relationships between features
- Logistic Regression considers all features simultaneously  
- When we analyze all factors together, it turns out that:
  - Pregnancies better predict diabetes
  - Age is partially "overlapped" by other features
#

#   Предсказание диабета - Реализация логистической регрессии с нуля  
## Обзор проекта
Проект по машинному обучению, в котором реализована логистическая регрессия с нуля для предсказания диабета на основе датасета Pima Indians Diabetes. Проект включает полный анализ данных, предобработку и сравнение собственной реализации с библиотечной версией из scikit-learn.
## Датасет
Pima Indians Diabetes Database
- Источник: https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database
- Скачайте и поместите в папку `data/` перед запуском
## Основные возможности
- Реализация логистической регрессии с градиентным спуском с нуля
- Сравнительный анализ с реализацией из scikit-learn
- Расширенный исследовательский анализ данных (EDA)
- Обработка пропущенных значений и очистка данных
- Анализ важности признаков для предсказания диабета
- Оценка и сравнение производительности моделей

## Результаты
- Точность кастомной модели: 73.38%
- Точность sklearn модели: 70.13%
- Кастомная модель обнаруживает на 8 случаев диабета больше
- Топ-3 наиболее важных признака: Уровень глюкозы, BMI, Количество беременностей
- Улучшение точности на 3.25% по сравнению с sklearn

## Структура проекта
- Анализ и предобработка данных
- Реализация модели с нуля
- Сравнение с sklearn
- Анализ результатов

## Технологии
- Python 3.x
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn
- Jupyter Notebook

## Установка и запуск
```bash
git clone [ссылка-на-репозиторий]
cd diabetes-prediction
pip install -r requirements.txt
jupyter notebook
```
## Примечание
### По итогам моделирования:
- Самые важные признаки: Glucose, BMI, Pregnancies  
- В многомерном анализе количество беременностей оказалось значимее возраста
- Модель выявила скрытые взаимосвязи между признаками

### Почему разные методы показывают разные результаты?

- Корреляция измеряет попарные связи между признаками
- Логистическая регрессия учитывает все признаки одновременно
- Когда мы анализируем все факторы вместе, оказывается что:
  - Беременности лучше предсказывают диабет
  - Возраст частично "перекрывается" другими признаками