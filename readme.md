# Stock Prediction Analysis Project

## Overview

This project implements a predictive analysis system on stock data to classify items as 'SM' (a specific category) based on various features. The project compares three different machine learning algorithms: Logistic Regression, Naive Bayes, and Support Vector Machine (SVM) to determine which performs best for this classification task.

## Purpose

The goal of this project is to build a classification model that can accurately predict whether a stock item belongs to the 'SM' category based on its attributes. This could help in inventory management, stock categorization, and decision-making processes in a retail or warehouse setting.

## Dataset

The project uses a CSV file (`sheet1.csv`) containing stock data with various attributes including:
- Stock levels at different dates
- Material descriptions
- Store item classifications
- Opening and closing stock values

The target variable is derived from the 'SM' column, indicating whether an item belongs to the 'SM' category.

## Requirements

- Python 3.x
- pandas
- numpy
- scikit-learn
- matplotlib

## Installation

1. Clone this repository
2. Install the required packages using pip:
```
pip install pandas numpy scikit-learn matplotlib
```

## Usage

1. Place your `sheet1.csv` file in the appropriate directory (update the path in the code if necessary)
2. Run the Jupyter notebook or Python script
3. The code will:
   - Load and preprocess the data
   - Split the data into training and testing sets
   - Train three different classification models
   - Evaluate each model using various metrics
   - Display confusion matrices for each model
   - Plot ROC curves to compare model performance

## Methodology

1. **Data Preprocessing**:
   - Created a binary target variable 'is_SM' from the 'SM' column
   - Removed unnecessary columns that don't contribute to the prediction
   - Split the data into training (70%) and testing (30%) sets
   - Applied feature scaling using StandardScaler

2. **Models Implemented**:
   - Logistic Regression
   - Naive Bayes (Gaussian)
   - Support Vector Machine (SVM) with RBF kernel

3. **Evaluation Metrics**:
   - Accuracy
   - Precision
   - Recall
   - F1 Score
   - AUC (Area Under the ROC Curve)
   - Confusion Matrix

## Results

The project evaluates and compares the performance of all three models using:
- Confusion matrices for visualizing classification performance
- ROC curves to compare the models' ability to distinguish between classes
- Various quantitative metrics to assess model performance

The best-performing model can be determined based on the evaluation metrics, particularly the AUC score which provides a comprehensive measure of model performance.

## Future Improvements

1. Feature engineering to create more informative predictors
2. Hyperparameter tuning for each model
3. Implementation of additional classification algorithms
4. Cross-validation for more robust model evaluation
5. Handling of class imbalance if present
6. Integration with a database for real-time predictions

## Contributing

Feel free to submit pull requests or open issues if you find any bugs or have suggestions for improvements.

## License

This project is licensed under the MIT License.
