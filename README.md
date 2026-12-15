# Loan Prediction

A small machine learning project that predicts whether a loan application will be approved or not.

## Dataset
Loan Prediction Problem Dataset from Kaggle (614 applications, columns like income, loan amount, credit history and property area).

## What I did
- Removed the Loan_ID column and filled missing values (most common value for category columns, median for LoanAmount)
- Converted text columns into numbers using one-hot encoding
- Split the data 80/20 into train and test sets
- Trained Logistic Regression and Random Forest models

## Results
- Logistic Regression: about 78.9% accuracy
- Random Forest: about 78.0% accuracy
- Both models approve most applicants correctly, but they miss many rejected ones, because the data has more approved loans than rejected ones.

## Tools
Python, Pandas, Scikit-learn, Google Colab

## How to run
Open the notebook in Google Colab, upload the Kaggle train file and run the cells in order.
