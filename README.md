# Diabetes Risk Predictor

An AIML mini project that estimates diabetes risk from eight clinical measurements, using the Pima Indians Diabetes Database (768 patients).

## Live demo

https://YOUR-USERNAME.github.io/diabetes-risk-predictor/

## What it does

- Cleans the data by treating impossible zeros (glucose, blood pressure, skin thickness, insulin, BMI) as missing and filling them with the column median
- Splits the data 80/20, stratified by outcome
- Trains logistic regression (scaled features) and a random forest (200 trees)
- Evaluates with accuracy, a classification report, a confusion matrix and feature importances
- Includes a web page with a risk calculator. The calculator uses a simplified logistic formula, so its numbers differ slightly from the notebook's random forest

## Files

- `index.html`: the project website
- `diabetes_risk_prediction.ipynb`: the Google Colab notebook

## Run the notebook

1. Open the notebook in [Google Colab](https://colab.research.google.com)
2. Choose Runtime, then Run all
3. The dataset loads from a public URL, so there is nothing to download

## Built with

Python, pandas, scikit-learn, matplotlib

## Data

Pima Indians Diabetes Database, National Institute of Diabetes and Digestive and Kidney Diseases.

## Disclaimer

This is a classroom project. It cannot diagnose anyone and is not medical advice.
