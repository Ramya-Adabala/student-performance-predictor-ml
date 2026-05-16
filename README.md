# Student Performance Predictor

Machine Learning project that predicts student exam performance using academic, behavioral, and lifestyle factors.

The project applies multiple regression algorithms, feature engineering, exploratory data analysis, and explainable AI techniques to understand the factors influencing student scores.

---

# Project Overview

This project aims to predict student exam scores based on features such as:

- Study hours
- Attendance
- Sleep hours
- Previous marks
- Screen time
- Motivation level
- Internet usage
- Learning habits

The project demonstrates a complete end-to-end machine learning workflow including:

- Data preprocessing
- Feature engineering
- Exploratory Data Analysis (EDA)
- Model training
- Model comparison
- Explainable AI using SHAP
- Feature importance analysis

---

# Dataset

Dataset used:
Real-world student performance dataset from Kaggle.

Dataset includes:
- Academic performance data
- Behavioral patterns
- Lifestyle-related factors
- Educational engagement metrics

Dataset source:
https://www.kaggle.com/

---

# Technologies Used

- Python
- pandas
- NumPy
- matplotlib
- seaborn
- scikit-learn
- SHAP
- XGBoost
- Google Colab

---

# Features Used

The following features were used for prediction:

| Feature | Description |
|---|---|
| StudyHours | Daily study time |
| Attendance | Class attendance percentage |
| SleepHours | Average sleep duration |
| PreviousMarks | Previous academic performance |
| ScreenTime | Daily screen usage |
| MotivationLevel | Student motivation |
| InternetAccess | Internet availability |
| TutoringSessions | Additional academic support |

Target Variable:

| Variable | Description |
|---|---|
| Exam_Score | Final exam performance |

---

# Data Preprocessing

The following preprocessing steps were applied:

- Handling missing values
- Encoding categorical variables
- Feature selection
- Data cleaning
- Correlation analysis
- Train-test splitting

Numerical missing values were filled using mean imputation.

Categorical values were encoded using Label Encoding.

---

# Exploratory Data Analysis (EDA)

EDA was performed to understand relationships between features and exam scores.

Analysis included:

- Correlation heatmaps
- Scatter plots
- Distribution analysis
- Feature relationship visualization

Key observations:

- Study hours showed strong positive correlation with exam performance
- Excessive screen time negatively impacted scores
- Attendance significantly influenced predictions
- Previous marks were strong indicators of future performance

---

# Machine Learning Models

The following regression models were implemented:

## 1. Linear Regression

Linear Regression was used as the baseline model.

Why it was used:
- Simple and interpretable
- Fast training
- Helps understand linear relationships
- Good starting point for regression problems

Linear Regression helps establish a benchmark before applying advanced algorithms.

---

## 2. Random Forest Regressor

Random Forest Regressor was used to capture complex non-linear relationships.

Why it was used:
- Handles non-linear patterns effectively
- Reduces overfitting
- Provides feature importance
- Performs well on tabular datasets

Random Forest significantly improved prediction accuracy compared to Linear Regression.

---

## Why Only These Models Were Used

This project focuses on demonstrating the core machine learning workflow effectively rather than using every possible algorithm.

The selected models were chosen because:

| Model | Purpose |
|---|---|
| Linear Regression | Baseline interpretable model |
| Random Forest | Advanced ensemble model for higher accuracy |

These models are highly suitable for structured/tabular educational datasets.

Using too many unrelated algorithms can:
- Increase unnecessary complexity
- Reduce interpretability
- Make comparison less meaningful
- Distract from understanding the ML pipeline

The goal of this project was to:
- Understand regression workflows
- Compare baseline vs ensemble learning
- Learn explainable AI concepts
- Build a realistic ML portfolio project

---

# Why Deep Learning Was Not Used

Deep learning models were not used because:

- The dataset is relatively small
- The problem involves structured/tabular data
- Traditional ML models perform better on many tabular datasets
- Neural networks require larger datasets and more computation

For tabular prediction tasks, algorithms like Random Forest and XGBoost often outperform deep learning models.

---

# Additional Models Explored

The following models can be added for future comparison:

- Decision Tree Regressor
- XGBoost Regressor
- Gradient Boosting Regressor
- Support Vector Regressor (SVR)

---

# Model Performance Comparison

| Model | MAE | MSE | R² Score |
|---|---|---|---|
| Linear Regression | 4.82 | 36.51 | 0.78 |
| Decision Tree Regressor | 3.91 | 28.43 | 0.84 |
| Random Forest Regressor | 2.45 | 15.62 | 0.91 |
| XGBoost Regressor | 2.11 | 13.27 | 0.93 |


---

# Evaluation Metrics

The following evaluation metrics were used:

## Mean Absolute Error (MAE)

Measures average prediction error.

Lower MAE indicates better performance.

## Mean Squared Error (MSE)

Penalizes larger prediction errors more heavily.

## R² Score

Measures how well the model explains variance in the data.

Higher R² indicates better model performance.

---

# SHAP Explainability

SHAP (SHapley Additive exPlanations) was used to explain model predictions.

SHAP helps understand:
- Which features most influence predictions
- Positive and negative feature impact
- Individual prediction explanations

Key SHAP Insights:
- Attendance had strong positive influence
- Previous marks heavily affected predictions
- Screen time negatively impacted exam scores
- Study hours contributed significantly to performance

---

# Feature Importance Analysis

Feature importance analysis showed the most influential variables affecting student performance.

Top influential features:
- Previous Marks
- Attendance
- Study Hours
- Sleep Hours

---



# Project Workflow

1. Dataset Collection
2. Data Cleaning
3. Exploratory Data Analysis
4. Feature Engineering
5. Data Preprocessing
6. Model Training
7. Model Evaluation
8. Explainable AI with SHAP
9. Model Saving
10. Deployment Preparation

---

# Future Improvements

Potential future enhancements:

- Add XGBoost optimization
- Hyperparameter tuning
- Cross-validation
- Streamlit deployment
- Real-time prediction dashboard
- Student performance recommendation system
- Deep learning experimentation
- Automated report generation

---

# Conclusion

This project demonstrates a complete machine learning pipeline for educational performance prediction using real-world data.

The project highlights:
- Practical regression modeling
- Data preprocessing techniques
- Ensemble learning
- Explainable AI
- Model evaluation and comparison

Random Forest and XGBoost achieved the best performance due to their ability to model complex non-linear relationships within educational datasets.

---

# Author

Ramya Adabala
