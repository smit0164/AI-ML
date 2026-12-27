# Penguin Species Classification 🐧
 
## Overview
 
This project focuses on predicting the species of penguins using Machine Learning classification algorithms. The Palmer Penguins dataset is used to explore the data, perform preprocessing, train different classification models, and evaluate their performance.
 
The main objective of this project is to understand how different Machine Learning algorithms work and compare their results on the same dataset.
 
## Dataset
 
The project uses the Palmer Penguins dataset, which contains information about penguins from different species.
 
- **Dataset:** Palmer Penguins
- **Total Samples:** 344
- **Features:** 6 input features (excluding the target and the unused `year` column)
- **Target Variable:** `species`
- **Problem Type:** Multiclass Classification
 
### Features
 
| Feature | Description |
|---|---|
| `island` | Island where the penguin was observed |
| `bill_length_mm` | Bill length in millimeters |
| `bill_depth_mm` | Bill depth in millimeters |
| `flipper_length_mm` | Flipper length in millimeters |
| `body_mass_g` | Body mass in grams |
| `sex` | Sex of the penguin |
| `species` | Penguin species (target variable) |
 
### Target Classes
 
The model predicts one of the following species:
 
- Adelie
- Chinstrap
- Gentoo
 
 
## Machine Learning Models Implemented
 
The following classification algorithms have been implemented:
 
### 1. Logistic Regression
 
A classification algorithm that estimates the probability of a sample belonging to a particular class.
 
### 2. K-Nearest Neighbors (KNN)
 
A distance-based algorithm that predicts the class of a sample based on the majority class among its nearest neighbors.
 
### 3. Decision Tree Classifier
 
A tree-based algorithm that makes predictions by splitting the dataset using feature conditions.
 
## Data Preprocessing
 
The following preprocessing steps were performed:
 
1. Explored the dataset using Pandas.
2. Checked and handled missing values.
3. Removed the unnecessary `year` column.
4. Separated input features (`X`) and target (`y`).
5. Converted categorical features into numerical values using One-Hot Encoding.
6. Split the dataset into training and testing sets.
7. Applied feature scaling using `StandardScaler` for distance-based and linear models.
 
## Model Evaluation
 
The models are evaluated using the following metrics:
 
| Metric | Description |
|---|---|
| Accuracy | Measures the overall percentage of correct predictions |
| Precision | Measures how many predicted samples of a class are actually correct |
| Recall | Measures how many actual samples of a class are correctly identified |
| F1-Score | Harmonic mean of Precision and Recall |
| Confusion Matrix | Shows correct and incorrect predictions for each class |
 
## Technologies Used
 
- Python
- Pandas
- NumPy
- Seaborn
- Scikit-learn
## Conclusion
 
This project provides practical experience with Machine Learning classification algorithms using the Palmer Penguins dataset. By implementing multiple models, the project helps develop an understanding of how different algorithms learn from data and how their performance can be evaluated and compared.
 
