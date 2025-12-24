# Santander Customer Transaction Prediction - Random Forest

# Dataset:
```
Name: Santander Customer Transaction Prediction Dataset
Link: https://www.kaggle.com/datasets/lakshmi25npathi/santander-customer-transaction-prediction-dataset
```
## Overview
Complete machine learning pipeline for binary classification using Random Forest on Santander dataset with 200 anonymized features.

## Features
- Comprehensive EDA with 15+ visualizations
- Data preprocessing and StandardScaler normalization
- Random Forest classifier with balanced class weights
- 5-fold cross-validation
- Performance metrics: ROC-AUC, precision, recall, F1-score
- Feature importance analysis
- Confusion matrix visualization
- Test set predictions

## Usage
Upload train.csv and test.csv to Google Colab, then run:
```python
%run santander_random_forest.py
```

All visualizations display automatically in Colab without saving files.

## Output
Submission DataFrame with prediction probabilities ready for evaluation.
