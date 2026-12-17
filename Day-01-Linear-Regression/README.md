# Diabetes Progression Prediction Using Linear Regression

## Project Overview

This project implements a Simple Linear Regression model to explore the relationship between Body Mass Index (BMI) and a quantitative diabetes progression measure using Python and Scikit-learn.

The project demonstrates the complete beginner-level Machine Learning workflow, including data exploration, visualization, model training, evaluation, baseline comparison, and cross-validation.

## Business Problem

The objective is to investigate whether BMI can help predict a quantitative diabetes progression score and understand the limitations of using a single feature for prediction.

This is an educational machine learning exercise and is not intended for clinical diagnosis or treatment decisions.

## Dataset

- **Source:** Scikit-learn Diabetes Dataset
- **Samples:** 442
- **Input Feature:** BMI
- **Target:** Quantitative disease progression measure

The dataset contains additional clinical and demographic features, but this project starts with BMI to demonstrate the fundamentals of Simple Linear Regression.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Machine Learning Workflow

1. Load and understand the dataset.
2. Perform Exploratory Data Analysis.
3. Check missing values and duplicates.
4. Visualize the relationship between BMI and the target.
5. Split the dataset into training and testing sets.
6. Establish a baseline using DummyRegressor.
7. Train a Linear Regression model.
8. Evaluate using MAE, RMSE, and R².
9. Compare model performance with the baseline.
10. Perform cross-validation.
11. Experiment with Ridge Regression and hyperparameter tuning.
12. Analyze predictions and residuals.

## Model Evaluation

The models are evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

Actual evaluation results are recorded in the notebook after execution.

## Key Learnings

- Understanding supervised learning and regression.
- Implementing Linear Regression from Scikit-learn.
- Exploring feature-target relationships.
- Understanding prediction errors and evaluation metrics.
- Establishing a baseline model.
- Preventing data leakage.
- Applying cross-validation and hyperparameter tuning.
- Understanding the limitations of single-feature prediction.

## Limitations

BMI alone is insufficient to explain all variations in diabetes progression. The model may underfit the data and should not be used for clinical prediction.

## Future Improvements

- Extend the model to multiple features.
- Compare Linear Regression, Ridge, and Lasso.
- Evaluate additional feature engineering strategies.
- Investigate nonlinear regression approaches.
- Improve model evaluation and interpretation.

## Author

Machine Learning Portfolio Project | Day 01

Built as part of a practical Machine Learning learning journey using Python and Scikit-learn.
