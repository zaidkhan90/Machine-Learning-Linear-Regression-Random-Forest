# Predicting aqueous solubility (logS) of chemical compounds based on molecular descriptors.

Project Overview

This project is my first step into Machine Learning using Python.
I worked on predicting aqueous solubility (logS) of chemical compounds based on molecular descriptors.
The dataset is taken from Delaney Solubility dataset available on GitHub.

The goal was to:

Understand the end-to-end ML workflow.

Apply Linear Regression and Random Forest Regressor models.

Evaluate model performance using MSE (Mean Squared Error) and R² Score.

Compare models and visualize predictions.

Dataset

Source: Delaney Solubility Dataset

Features: Molecular descriptors of compounds

Target: logS (Solubility in water)

Workflow

Data Preparation

Loaded dataset using pandas.

Separated features (X) and target (y).

Split dataset into training and test sets using train_test_split.

Model Building

Linear Regression (baseline model).

Random Forest Regressor with max_depth=2.

Model Evaluation

Metrics used:

Mean Squared Error (MSE)

R² Score (goodness of fit)

Results:

Model	Train MSE	Train R²	Test MSE	Test R²
Linear Regression	1.00	0.76	1.02	0.78
Random Forest	(calculated)	(calculated)	(calculated)	(calculated)

Visualization

Scatter plot between experimental LogS vs predicted LogS.

Fitted regression line added for better interpretation.

Technologies Used

Python 

Pandas

Scikit-learn

Matplotlib / Numpy

Key Learnings

✅ How to prepare data for ML
✅ How to apply regression models
✅ Importance of evaluating models using metrics
✅ How visualization helps in comparing predictions
