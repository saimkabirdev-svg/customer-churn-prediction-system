# Customer Churn Prediction | Machine Learning

A beginner-level Machine Learning project focused on analyzing customer churn patterns and building a classification model using Python and Scikit-learn.

## Overview

Customer churn occurs when customers stop using a company's products or services.

The objective of this project is to explore customer data, understand patterns associated with churn, and build a Machine Learning model to predict customer churn.

This project is part of my practical learning journey in Machine Learning, with a focus on data preprocessing, exploratory data analysis, feature scaling, and supervised learning.

## Technologies & Libraries

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Joblib
- Jupyter Notebook

## Dataset

The dataset contains customer information, including:

- Age
- Gender
- Tenure
- Monthly Charges
- Contract Type
- Internet Service
- Tech Support
- Total Charges
- Churn

**Target Variable:** Churn

- `0` = No Churn
- `1` = Churn

**Dataset Source:** Kaggle

## Project Workflow

### 1. Data Loading and Exploration

- Loaded the dataset using Pandas.
- Inspected dataset structure and data types.
- Examined statistical summaries.

### 2. Data Cleaning

- Checked for missing values.
- Handled missing values in the `InternetService` column.
- Checked for duplicate records.

### 3. Exploratory Data Analysis (EDA)

- Analyzed customer churn distribution.
- Explored relationships between churn and monthly charges.
- Examined tenure and age patterns.
- Investigated monthly charges across contract types.
- Created visualizations using Matplotlib.

### 4. Data Preprocessing

- Selected relevant features.
- Converted categorical values into numerical representations.
- Separated independent variables (`X`) and target variable (`y`).
- Split the dataset into training and testing sets.

### 5. Feature Scaling

Applied `StandardScaler` from Scikit-learn to standardize numerical features.

### 6. Model Training

Implemented Logistic Regression as the initial classification algorithm.

### 7. Model Evaluation

Evaluated the model using:

- Accuracy Score
- Confusion Matrix

## Initial Model Results

**Algorithm:** Logistic Regression

**Test Accuracy:** 87.5%

The initial confusion matrix revealed an important limitation: the model struggled to correctly identify the minority class.

This highlighted the impact of class imbalance on classification performance and the limitations of relying on accuracy alone.

## Key Learnings

Through this project, I explored and practiced:

- Data exploration and cleaning using Pandas.
- Exploratory Data Analysis (EDA).
- Numerical and categorical feature handling.
- Train-test splitting.
- Feature scaling using StandardScaler.
- Logistic Regression.
- Model evaluation using accuracy and confusion matrices.
- Understanding class imbalance in classification problems.

## Current Limitations & Future Improvements

This is an initial implementation, and there is room for improvement.

Planned improvements include:

- Better categorical feature encoding.
- Including additional relevant features.
- Evaluating models using precision, recall, and F1-score.
- Experimenting with class imbalance handling techniques.
- Comparing different classification algorithms.
- Hyperparameter tuning using GridSearchCV.
- Saving and reusing the complete trained model and preprocessing pipeline.

## Repository Structure

```text
customer-churn-prediction-system/
│
├── README.md
├── app.py
├── customer_churn_data.csv
├── customer_churn_notebook.ipynb
└── scaler.pkl
```

**Note:** The dataset file should only be included if its license permits redistribution.

## Project Status

**Status:** Initial Implementation Completed | Further Learning and Improvements Planned

This project represents one of my first practical steps into supervised Machine Learning. My focus is on understanding the complete ML workflow and improving my ability to build, evaluate, and interpret machine learning models.

---

**Author:** Muhammad Saim

**GitHub:** [saimkabirdev-svg](https://github.com/saimkabirdev-svg)

**Field of Interest:** Artificial Intelligence | Machine Learning | ML Research