# Used Ford Car Price Prediction Project

This repository contains a complete data science project focused on predicting used Ford car prices.

## Files
- `data.csv` — raw dataset used for the project
- `analysis.ipynb` — Jupyter Notebook with cleaning, EDA, modeling, and Ridge grid search
- `chat.txt` — AI chat documentation for the project

## Project Goals
- clean and inspect the dataset
- perform exploratory data analysis with visualizations
- analyze outliers
- compare three regression models:
  - Linear Regression
  - Polynomial Regression
  - Ridge Regression
- compare single-variable and multi-variable approaches
- tune Ridge Regression with GridSearchCV

## Dataset
Original dataset reference:
https://www.kaggle.com/datasets/adhurimquku/ford-car-price-prediction

Columns included:
- model
- year
- price
- transmission
- mileage
- fuelType
- tax
- mpg
- engineSize

## How to Run
1. Open the project folder in Jupyter Notebook or VS Code.
2. Install dependencies if needed:
   ```bash
   pip install pandas numpy matplotlib scikit-learn notebook
   ```
3. Run `analysis.ipynb` from top to bottom.

## Notes
This project is organized to be easy to follow and reproducible for portfolio use and class submission.