# Assignment 6 – Linear Regression

## Overview

Mobile price prediction using Linear Regression based on hardware specifications such as RAM, PPI, Internal Memory, and Rear Camera.

## Tasks Performed

- Data loading and dataset inspection
- Statistical summary and correlation analysis
- Correlation heatmap
- Identification of top 4 features correlated with Price
- Scatter plot visualization
- Feature selection and train-test split
- Linear Regression model building and training
- Price prediction and model evaluation using R², MAE, and MSE

## Key Findings

- Dataset contains **161 rows and 14 columns**.
- No missing values were found in the dataset.
- **RAM, PPI, Internal Memory, and Rear Camera** were the top 4 features correlated with Price.
- **RAM** showed the strongest positive correlation with Price (**0.897**).
- The dataset was split into **80% training** and **20% testing** data.
- Linear Regression achieved an **R² Score of 0.8528**.
- The model achieved an **MAE of 246.326** and **MSE of 83466.3354**.
- The model provides a reasonably good prediction of mobile prices.
