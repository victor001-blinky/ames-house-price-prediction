House Price Prediction

Predicting house prices using Linear Regression with thorough data cleaning, feature engineering, and preprocessing.

Project Overview:

This project aims to predict house sale prices using machine learning techniques. The dataset contains numerical and categorical features related to properties, including size, location, condition, and amenities.

The key steps in this project include:

1. Data Cleaning & Missing Value Handling
	Filled missing numeric and categorical values with median, mode, or placeholder values.
	Handled inconsistencies in features like Garage and MasVnr.

2. Feature Engineering
	Filtered features based on correlation with SalePrice.
	Applied log-transform to skewed numerical features.
	Winsorized numeric features to reduce extreme outliers.
	One-hot encoded categorical features with high correlation to the target.

3. Feature Scaling
	Applied Min-Max scaling to numeric features to normalize the range.
4. Target Transformation
	Log-transformed SalePrice to stabilize variance and reduce skew.

5. Modeling
	Trained a Linear Regression model on preprocessed data.

Evaluated performance using RMSE, MAE, and R² metrics.
Metric	Value
RMSE	23,368
MAE	13,768
R²	0.913

The preprocessing and feature engineering dramatically improved model performance compared to a baseline unprocessed model.