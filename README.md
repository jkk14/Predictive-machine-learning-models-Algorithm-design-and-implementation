# Applied Machine Learning: Classification, Clustering, and Regression

## Overview
This project demonstrates the application of core machine learning techniques to data-driven analytical problems using Python. It combines **supervised and unsupervised learning methods** to show how different models can be used to explain decisions, discover structure, and identify trends in data.

The analysis covers three main machine learning tasks:
- Decision tree classification
- K-means clustering
- Regression modelling

Each method addresses a different analytical objective while contributing to a broader understanding of machine learning as a flexible analytical toolkit.

---

## Methods Used

### 1. Decision Tree Classification
A decision tree classifier was applied to categorical data to explain binary decision outcomes.  
The analysis focused on **entropy and information gain** to:
- Measure uncertainty in the decision variable
- Identify the most informative attributes for splitting
- Demonstrate that attribute selection is not always unique when multiple variables reduce uncertainty equally

This approach highlights the interpretability of decision trees in decision-support contexts.

---

### 2. K-means Clustering
K-means clustering was used as an unsupervised learning method to segment numerical data based on similarity.
Key steps included:
- Feature selection and standardisation
- Determining the optimal number of clusters using the elbow method
- Visualising clusters using a two-dimensional projection of standardised features

The clustering analysis illustrates how unsupervised learning can reveal latent structure without labelled outcomes.

---

### 3. Regression Analysis
Regression models were applied to analyse the relationship between portfolio risk and return.
The following models were compared:
- Linear regression
- Polynomial regression (degree 2 and degree 3)
- Random Forest regression

Model evaluation used metrics such as R², MAE, and RMSE.  
Polynomial regression (degree 3) provided the best balance between flexibility and interpretability, revealing a **non-linear trend** where returns increase with risk at lower levels but diminish as risk becomes higher.

---

## Key Takeaways
- Different machine learning models serve different purposes and should be selected based on the analytical objective.
- More complex models do not always outperform simpler ones, especially with small datasets.
- Interpretability is an important consideration alongside predictive performance.
- Combining classification, clustering, and regression provides a more complete understanding of data.

---

## Tools and Libraries
- Python
- NumPy
- pandas
- scikit-learn
- matplotlib

---

## Notes
This project was developed as part of an applied machine learning coursework exercise and is intended to demonstrate understanding of core machine learning concepts, model selection, and interpretation rather than production-level deployment.

