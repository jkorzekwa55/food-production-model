# Food Production Prediction

This project explores global **food production data** and builds a machine learning model to predict future production trends.

## 📊 Dataset
The dataset comes from Kaggle:  
[World Food Production](https://www.kaggle.com/datasets/rafsunahmad/world-food-production/data)  
It contains historical records of food production for various countries and food categories.

## Steps in the Notebook
1. Data Preprocessing: Converting the dataset from a wide format to a long format to analyze production by specific crop and entity.
2. Time-Series Modeling with Prophet:
 - Splitting data into training (pre-2010) and testing (post-2010) sets.
 - Configuring Prophet with linear growth to estimate future production trajectories.
 - Evaluating performance using MAPE (Mean Absolute Percentage Error).
3. Forecasting: Generating predictions for future years.

## Goals
- Understand global food production patterns  
- Build predictive models to forecast food production  
