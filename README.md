# CodeAlpha_Diabetes_Prediction

This project is part of my internship at **CodeAlpha**. The goal was to build a machine learning model to predict the presence of diabetes in patients based on medical diagnostic measurements.

## 🚀 Project Overview
The model uses the [Pima Indians Diabetes Dataset](https://www.kaggle.com/datasets/sahilmohsinshah/pima-indians-diabetes). I performed data cleaning (handling hidden zero-values), feature scaling, and used **XGBoost/Random Forest** optimized with **Optuna**.

## 🛠 Tech Stack
- **Languages:** Python
- **Libraries:** Pandas, NumPy, Scikit-learn, XGBoost, Optuna, Matplotlib, Seaborn
- **Environment:** Kaggle Notebooks

## 📊 Methodology
1. **Data Preprocessing:** Replaced invalid '0' values with `NaN` in medical indicators and filled them using `SimpleImputer` (median strategy).
2. **Feature Engineering:** Used `RobustScaler` to normalize numerical data.
3. **Hyperparameter Tuning:** Conducted 500 trials using **Optuna** with 5-fold Stratified Cross-Validation to maximize ROC-AUC.
4. **Evaluation:** Used ROC-AUC, F1-macro score, Confusion Matrices, and Permutation Importance for model interpretability.

## 📈 Key Results
- **Test ROC-AUC:** 0.82
- **Test F1-macro:** 0.71
- **Top Feature:** Glucose level proved to be the most influential predictor for diabetes diagnosis.

## 📁 Repository Structure
- `Diabetes_Prediction.ipynb`: Complete code for data cleaning, modeling, and visualization.

---
*Created as part of the Data Science Internship program at CodeAlpha.*
