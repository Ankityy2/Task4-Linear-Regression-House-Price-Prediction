# House Price Prediction using Linear Regression

## Project Overview

This project demonstrates the implementation of a Linear Regression model for predicting house prices using the House Price India dataset. The objective is to estimate property prices based on various housing features such as number of bedrooms, bathrooms, living area, location, condition, and other property attributes.

## Dataset

* Dataset: House Price India Dataset
* Records: 14,620
* Features: 22 Independent Variables
* Target Variable: Price

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* Matplotlib
* Google Colab

## Project Workflow

### 1. Data Loading

The dataset was imported and explored using Pandas.

### 2. Feature Selection

The target variable (Price) was separated from the independent variables.

### 3. Train-Test Split

The dataset was divided into:

* Training Set (80%)
* Testing Set (20%)

### 4. Model Training

A Linear Regression model was trained using Scikit-Learn.

### 5. Prediction

The trained model generated predictions on unseen test data.

### 6. Model Evaluation

Performance was evaluated using:

* Root Mean Squared Error (RMSE)
* R² Score

### 7. Visualization

A scatter plot was created to compare actual and predicted house prices.

## Results

* RMSE: 187162.35
* R² Score: 0.7514

The model successfully explained approximately 75% of the variation in house prices, demonstrating good predictive performance for a baseline Linear Regression model.

## Conclusion

The Linear Regression model effectively predicted house prices based on property characteristics. The project demonstrates the practical application of supervised machine learning techniques for real-world price prediction problems.

## Author

Ankit Yadav

