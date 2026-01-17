# Cuisine Classification using Machine Learning

## Problem Statement
The objective of this task is to build a machine learning model that classifies restaurants into cuisine categories using available restaurant attributes.

## Dataset
A restaurant dataset containing information such as city, pricing details, service availability, and cuisine type.

## Approach
- Data cleaning and preprocessing
- Removal of entries with missing cuisine information
- Selection of frequently occurring cuisines to reduce class imbalance
- Encoding of categorical features
- Train–test split for evaluation
- Cuisine classification using a Random Forest classifier

## Model Used
- Random Forest Classifier

## Results
The model achieved an overall classification accuracy of approximately **32%** across the top cuisine categories.

## Key Observations
- Cuisine classification is challenging due to overlapping restaurant characteristics and the presence of multi-cuisine establishments.
- The model performed better on frequently occurring cuisines and struggled with less represented classes.
- Class imbalance significantly impacted classification performance.

## Limitations
- Restaurants offering multiple cuisines were treated as single-label entries.
- Limited feature representation for distinguishing cuisine types.
- Imbalanced class distribution across cuisine categories.

## Future Work
- Apply multi-label classification for restaurants with multiple cuisines
- Incorporate text-based features from menu descriptions or reviews
- Perform hyperparameter tuning to improve classification performance

## Tools & Libraries
Python, Pandas, NumPy, Scikit-learn, Google Colab
