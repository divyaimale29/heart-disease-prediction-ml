Heart Disease Prediction (Machine Learning Project)
Overview

This project predicts the presence of heart disease using patient medical attributes from the UCI Heart Disease dataset.
It includes:

Exploratory Data Analysis (EDA)

Data cleaning & missing value imputation

Outlier handling

Feature engineering

Model training (Logistic Regression, KNN, Random Forest)

ROC curve, AUC, confusion matrix

Interpretability using feature importance

Best Model Performance
Model	Accuracy	AUC
Logistic Regression	83.7%	0.88–0.90
Random Forest	81.5%	0.85
KNN	81.5%	0.80

✔ Logistic Regression is selected as the final model.

Insights

Higher oldpeak and ca (number of major vessels) increase risk.

Higher thalach (max heart rate) reduces risk.

Chest pain type (cp) and slope of ST segment are strong predictors.

Project Structure
Heart Disease Predictions ML/
│
├── notebook/
│   └── heart_disease.ipynb
│
├── data/
│   └── heart_disease_uci.csv
│
├── models/
│   └── heart_disease_logreg_model.pkl
│
├── README.md
│
└── requirements.txt

How to Run
pip install -r requirements.txt
jupyter notebook notebook/heart_disease_prediction.ipynb

Future Work

Deploy using Streamlit

Add SHAP explainability

Build a REST API

Completed By
Divya