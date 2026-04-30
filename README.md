Dragon Real Estate Price Predictor
Project Overview
This is a Machine Learning project developed for Dragon Real Estates. The goal is to predict house prices based on various input features such as crime rate, number of rooms, property tax, and student-teacher ratio in the area. This tool helps the agency automate price estimation with high accuracy.

Key Technical Features
Data Imputation: Handled missing values using SimpleImputer with the median strategy.

Feature Scaling: Standardized all features using StandardScaler to ensure the model treats all inputs equally.

Pipeline Construction: Created a streamlined Scikit-Learn pipeline for automated data preprocessing.

Model Evaluation: Compared Linear Regression, Decision Tree, and Random Forest models using Cross-Validation.

The Final Model: Random Forest Regressor
After extensive testing, the Random Forest Regressor was selected as the final model due to its superior performance:

Cross-Validation Mean RMSE: ~3.58

Final Test RMSE: 3.00

Observation: The model outperformed human experts who typically had an error rate of ~25%.

Technologies Used
Languages: Python

Libraries: Scikit-Learn, Pandas, NumPy, Joblib

Environment: VS Code / Jupyter Notebook

How to Use
Clone this repository.

Ensure you have the required libraries installed (pip install scikit-learn pandas numpy joblib).

Load the trained model using joblib.load('Dragon.joblib').

Run Testing_Model.py to see predictions on new data.