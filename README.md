# Preterm Infant Risk Prediction

Machine learning-based predictive risk assessment for preterm infants using clinical parameters including tidal volume, PEEP, PIP, oxygenation, and FiO2.

## Overview

This project builds and compares multiple classification models to predict high-risk vs low-risk status for preterm infants based on ventilator and respiratory parameters.

## Pipeline

### 1. Data Generation & Balancing (`notebooks/Data.ipynb`)
- Generates synthetic clinical data with realistic parameter distributions
- Balances classes using sampling and introduces controlled misclassification
- Exports cleaned dataset

### 2. Exploratory Data Analysis (`notebooks/EDA.ipynb`)
- Univariate and bivariate analysis
- Correlation heatmap across clinical parameters
- Feature importance using Random Forest

### 3. Model Training & Evaluation (`notebooks/Model.ipynb`)
- **Models compared:**
  - Random Forest Classifier
  - Gradient Boosting Classifier
  - AdaBoost Classifier
  - Artificial Neural Network (ANN)
- **Evaluation metrics:** Accuracy, Confusion Matrix, Classification Report, ROC-AUC
- K-fold cross-validation for robust evaluation

## Tools & Libraries
- Python 3, Pandas, NumPy
- Scikit-learn (Random Forest, GradientBoost, AdaBoost)
- TensorFlow/Keras (ANN)
- Matplotlib, Seaborn

## Structure
```
Preterm-Infant-Risk-Prediction/
├── notebooks/
│   ├── Data.ipynb
│   ├── EDA.ipynb
│   └── Model.ipynb
├── README.md
└── .gitignore
```
