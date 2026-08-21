# Task 11 – Used Car Data Preprocessing

This project performs a complete data preprocessing workflow on a Used Car Resale dataset as part of Day 12 preprocessing concepts.

## Overview

The notebook demonstrates how raw used-car data can be prepared for machine learning by:

- Inspecting the dataset and checking data quality
- Handling missing values and duplicates where applicable
- Identifying and handling numerical outliers using the IQR method
- Separating features and the target variable
- Encoding categorical variables using suitable ordinal and nominal encoding
- Splitting the data into training and testing sets
- Applying feature scaling using standardization
- Fitting preprocessing transformations only on the training data to avoid data leakage
- Verifying the final processed data

## Dataset

The dataset contains used-car information such as vehicle specifications, condition, mileage, accident history, ownership details, and resale price.

The target variable used for preprocessing is:

`Resale_Price_Lakh`

## Preprocessing Approach

The workflow follows a train-test-first approach so that preprocessing parameters are learned only from the training data.

### Outlier Handling
The IQR method is used for appropriate continuous numerical variables. Legitimate discrete/count variables are not unnecessarily removed as outliers.

### Categorical Encoding
- `Condition` is treated as an ordinal variable because its categories have a natural order.
- Other categorical variables are treated as nominal variables and one-hot encoded.

### Feature Scaling
Standardization is applied to numerical features so that their values are on a comparable scale.

### Data Leakage Prevention
The preprocessing transformations are fitted on the training set and then applied to the test set. This prevents information from the test set from influencing the preprocessing process.

## Files

- `Used_Car_Preprocessing.ipynb` – Jupyter/Google Colab notebook containing the complete preprocessing workflow.
- `Day12_Used_Car_Preprocessing_Dataset.csv` – Original dataset.
- `preprocessed_used_car_dataset.csv` – Final preprocessed dataset.

The separate training/test feature and target CSV files are intermediate outputs and are not required for the main GitHub submission.

## Tools & Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook / Google Colab

## Result

The final dataset is transformed into a machine-learning-ready format with encoded categorical variables, scaled numerical features, and handled outliers, while maintaining a leakage-free preprocessing workflow.
