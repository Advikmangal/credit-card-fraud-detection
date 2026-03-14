# Credit Card Fraud Detection using Machine Learning

This project builds a machine learning model to detect fraudulent credit card transactions.
Fraud detection is an important real-world application of machine learning used by banks and financial institutions to identify suspicious transactions.

The goal of this project is to analyze transaction data and classify whether a transaction is **fraudulent or legitimate** using machine learning algorithms.

---

## Dataset

The dataset used in this project contains credit card transactions made by European cardholders.

Dataset link:
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

Dataset characteristics:

* **284,807 transactions**
* **31 features**
* **Class column**

  * `0` → Legitimate transaction
  * `1` → Fraudulent transaction

The dataset is **highly imbalanced**, meaning fraudulent transactions are very rare compared to legitimate ones.

---

## Project Workflow

The project follows a typical machine learning pipeline:

1. Import libraries
2. Load and inspect dataset
3. Data exploration
4. Visualize class distribution
5. Handle imbalanced data using sampling
6. Split dataset into training and testing sets
7. Feature scaling
8. Train machine learning models
9. Evaluate model performance
10. Compare multiple models
11. Visualize results using confusion matrices

---

## Machine Learning Models Used

Two machine learning models were trained and compared:

### Logistic Regression

A commonly used algorithm for binary classification problems.

### Random Forest

An ensemble learning algorithm that builds multiple decision trees and combines their predictions.

---

## Model Evaluation

The models were evaluated using the following metrics:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

These metrics help measure how effectively the model detects fraudulent transactions.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Project Structure

```
credit-card-fraud-detection
│
├── fraud_detection.ipynb
├── creditcard.csv
└── README.md
```

---

## Key Insights

* Fraud detection datasets are **highly imbalanced**, which requires special handling.
* Sampling techniques help create a balanced dataset for model training.
* Comparing multiple models improves understanding of model performance.

---

## Conclusion

This project demonstrates how machine learning can be used to detect fraudulent credit card transactions.
By training and evaluating different models, we can identify patterns in transaction data that help detect suspicious activities.

Machine learning plays an important role in improving **financial security and fraud prevention systems**.

---

## Author

Advik Mangal
