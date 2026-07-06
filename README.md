
# Heart Disease Prediction Using Decision Tree and Random Forest

## Project Overview

This project demonstrates the implementation of Decision Tree and Random Forest algorithms for heart disease prediction using machine learning. The objective is to classify whether a patient is likely to have heart disease based on various medical attributes.

## Dataset

The dataset used is the Heart Disease Dataset (`heart.csv`), which contains patient health information such as age, sex, chest pain type, cholesterol level, maximum heart rate, and other medical factors.

## Tools and Libraries

* Python
* Pandas
* Scikit-learn
* Matplotlib

## Steps Performed

### 1. Data Loading and Preprocessing

* Loaded the Heart Disease dataset using Pandas.
* Separated features (X) and target variable (y).

### 2. Train-Test Split

* Split the dataset into training and testing sets using an 80:20 ratio.

### 3. Decision Tree Classifier

* Trained a Decision Tree model.
* Evaluated model accuracy on the test dataset.
* Visualized the decision tree structure.

### 4. Overfitting Analysis

* Controlled overfitting by limiting the maximum depth of the tree.
* Compared performance before and after depth restriction.

### 5. Random Forest Classifier

* Trained a Random Forest model with multiple decision trees.
* Compared its accuracy with the Decision Tree model.

### 6. Feature Importance Analysis

* Identified the most important features influencing heart disease prediction.
* Visualized feature importance using a bar chart.

### 7. Cross Validation

* Applied 5-fold cross-validation to evaluate model reliability.
* Calculated the average accuracy across all folds.

## Results

* Decision Tree successfully classified heart disease cases.
* Limiting tree depth reduced overfitting.
* Random Forest achieved better generalization and accuracy compared to a single Decision Tree.
* Cross-validation provided a reliable estimate of model performance.


