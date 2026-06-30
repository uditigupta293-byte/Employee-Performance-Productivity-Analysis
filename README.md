# Employee-Performance-Productivity-Analysis
Employee Performance &amp; Productivity Analysis using Machine Learning | End-to-end Data Science project involving EDA, Feature Engineering, Predictive Modeling, and Business Insights to identify key drivers of employee productivity.
# Employee Performance & Productivity Analysis using Machine Learning

## Project Overview

Employee productivity is one of the most critical factors influencing organizational success. This project aims to analyze employee performance patterns, identify the key factors affecting productivity, and build machine learning models capable of predicting employee performance scores.

The project combines exploratory data analysis, feature engineering, statistical analysis, and predictive modeling to provide actionable business insights for workforce management and HR analytics.

---

## Problem Statement

Organizations often struggle to understand:

- Which factors influence employee productivity the most?
- How do workload, training, experience, overtime, and absenteeism impact performance?
- Can employee performance be predicted accurately using historical employee data?

This project addresses these challenges by building a data-driven employee performance prediction system.

---

## Objectives

- Analyze employee performance and productivity trends.
- Identify important productivity drivers.
- Engineer business-relevant features.
- Compare multiple machine learning models.
- Evaluate model performance using various metrics.
- Generate actionable HR and workforce insights.

---

## Dataset Features

The dataset includes employee-related information such as:

- Employee demographics
- Experience
- Salary
- Department
- Training hours
- Overtime hours
- Workload
- Sick days
- Productivity score
- Performance ratings

---

## Project Workflow

### 1. Data Collection & Understanding
- Loaded employee productivity dataset
- Performed initial exploration
- Identified missing values and duplicates

### 2. Data Cleaning & Preprocessing
- Handled missing values
- Removed duplicate records
- Encoded categorical variables
- Applied feature scaling

### 3. Feature Engineering
Created several business-oriented features, including:

- Experience × Salary interaction
- Workload intensity
- Overtime work ratio
- Sick days ratio
- Rolling average performance metrics

### 4. Exploratory Data Analysis (EDA)
Performed detailed analysis on:

- Training vs Performance
- Workload vs Productivity
- Sick leaves vs Productivity
- Department-wise performance
- Employee productivity distributions

### 5. Machine Learning Modeling

The following regression models were implemented and compared:

| Model | Purpose |
|--------|---------|
| Linear Regression | Baseline prediction model |
| Random Forest Regressor | Capture complex non-linear relationships |
| Gradient Boosting Regressor | Improve predictive accuracy through boosting |

---

## Model Evaluation Metrics

Models were evaluated using:

- R² Score
- Adjusted R²
- RMSE
- MAE
- MAPE

---

## Key Findings

- Employee experience significantly impacts productivity.
- Training hours positively affect performance.
- Excessive overtime negatively influences productivity.
- Workload intensity is one of the strongest predictors.
- Ensemble models outperform traditional regression techniques.

---

## Best Performing Model

🏆 **Random Forest Regressor**

The Random Forest model achieved the highest predictive performance by effectively capturing non-linear relationships and feature interactions.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

---

## Project Structure
