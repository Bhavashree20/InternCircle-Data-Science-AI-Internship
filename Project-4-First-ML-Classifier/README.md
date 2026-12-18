

# Project 4: First Machine Learning Classifier

## Project Overview
This project focuses on building a Machine Learning classification model using the Titanic dataset to predict whether a passenger survived or not. A Decision Tree Classifier is used to train and evaluate the model.

## Objective
To understand the basic Machine Learning workflow, train a classification model, evaluate its performance, and analyze the important features affecting predictions.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Dataset
- **Dataset:** Titanic Dataset
- **Source:** Seaborn built-in dataset
- **Target Variable:** Survived
  - 0 – Not Survived
  - 1 – Survived

## Features Used
- Passenger Class (pclass)
- Sex
- Age
- Fare

## Project Workflow
1. Imported the required Python libraries.
2. Loaded the Titanic dataset.
3. Selected relevant columns.
4. Handled missing values.
5. Converted categorical data into numerical values.
6. Separated features and target variables.
7. Split the dataset into training and testing sets.
8. Calculated baseline accuracy.
9. Trained a Decision Tree Classifier.
10. Predicted passenger survival.
11. Evaluated model performance.
12. Generated a confusion matrix and classification report.
13. Compared different tree depths.
14. Analyzed feature importance.

## Machine Learning Algorithm
**Decision Tree Classifier**

## Evaluation Metrics
- Accuracy
- Confusion Matrix
- Precision
- Recall
- F1-Score

## Results
The model performance was evaluated using the testing dataset and compared with the baseline accuracy. Feature importance and tree depth analysis were also performed to understand model behaviour.

## Conclusion
This project provided practical experience in building a supervised Machine Learning classification model using Python and Scikit-learn. It helped understand data preprocessing, model training, prediction, and evaluation.

## Limitations
- The model uses only four input features.
- Missing records were removed during data cleaning.
- The Titanic dataset is relatively small and historical
