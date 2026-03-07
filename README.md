# Banknote Authentication using Machine Learning

## Project Overview
This project uses machine learning to classify banknotes as **genuine or forged** based on statistical features extracted from banknote images.

The goal is to build a classification model that can accurately detect counterfeit banknotes.

---

## Dataset
The dataset contains statistical features extracted from banknote images:

- Variance
- Skewness
- Kurtosis
- Entropy

Each observation represents a banknote and the target variable indicates whether the banknote is genuine or forged.

Dataset source: UCI Machine Learning Repository

---

## Exploratory Data Analysis
During the exploratory data analysis phase:

- Checked dataset structure
- Visualized feature distributions
- Analyzed feature correlations
- Identified patterns between genuine and forged notes

---

## Machine Learning Model
The following model was used:

**Random Forest Classifier**

The dataset was split into training and testing sets to evaluate model performance.

---

## Results
The model successfully classifies banknotes with high accuracy.

Evaluation metrics used:
- Accuracy
- Confusion Matrix

---

## Technologies Used

Python  
Pandas  
NumPy  
Matplotlib  
Seaborn  
Scikit-learn  

---

## How to Run the Project

1. Clone the repository
2. Install required libraries
3. Run the Jupyter notebook
