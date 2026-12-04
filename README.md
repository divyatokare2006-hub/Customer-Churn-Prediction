# Customer Churn Prediction Using Machine Learning

A machine learning classification project that predicts whether a customer is likely to discontinue a company's products or services. The project includes data preprocessing, exploratory data analysis, model training, evaluation, and an interactive Streamlit prediction application.

## 1. Project Overview

| Detail | Description |
|---|---|
| Project Name | Customer Churn Prediction |
| Domain | Machine Learning / Data Analytics |
| Programming Language | Python |
| Framework | Streamlit |
| Project Type | Machine Learning Classification |
| Dataset | Customer Churn Dataset |

## 2. Introduction

Customer churn occurs when customers stop using a company's products or services. It can negatively affect business revenue and growth.

This project uses historical customer data and machine learning algorithms to identify customers who may be likely to churn.

A Streamlit application allows users to enter customer information and receive a churn prediction along with the predicted churn probability.

## 3. Problem Statement

Businesses often struggle to identify customers who may discontinue their services.

The main problem addressed by this project is:

**How can machine learning help businesses identify customers who are likely to churn so that appropriate customer retention strategies can be considered?**

## 4. Project Objectives

- Understand customer data through data analysis.
- Clean and preprocess the dataset.
- Perform Exploratory Data Analysis (EDA).
- Identify patterns in customer behaviour.
- Train multiple machine learning classification models.
- Evaluate and compare model performance.
- Save the trained prediction pipeline.
- Develop a Streamlit application for interactive predictions.

## 5. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Scikit-learn | Machine learning |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Streamlit | Web application |
| Pickle | Model serialization |
| Jupyter Notebook | Data analysis and experimentation |
| Git & GitHub | Version control |

## 6. Project Workflow

```text
Customer Dataset
       |
       v
  Data Cleaning
       |
       v
Exploratory Data Analysis
       |
       v
 Feature Engineering
       |
       v
   Train-Test Split
       |
       v
   Model Training
       |
       v
  Model Evaluation
       |
       v
Model Selection and Saving
       |
       v
Streamlit Prediction App
```

## 7. Dataset Description

The project uses a customer churn dataset stored in:

`customer_churn.csv`

The dataset contains customer-related information used to train a classification model.

The target variable represents whether a customer churned or did not churn.

## 8. Data Preprocessing

Data preprocessing prepares the dataset for machine learning.

The project workflow includes:

- Checking missing values.
- Checking duplicate records.
- Understanding data types.
- Handling categorical and numerical variables.
- Preparing feature and target variables.
- Splitting the dataset into training and testing sets.

## 9. Exploratory Data Analysis (EDA)

Exploratory Data Analysis helps understand the dataset and identify patterns that may be useful for predicting customer churn.

The analysis focuses on:

- Customer distribution.
- Churn and non-churn distribution.
- Numerical feature distributions.
- Relationships between customer attributes and churn.
- Patterns in customer behaviour.

## 10. Machine Learning Models

Three classification algorithms were experimented with.

### A. Logistic Regression

A supervised machine learning algorithm used for classification. It estimates the probability of a customer belonging to a particular class.

### B. Decision Tree Classifier

A classification algorithm that uses a tree-like structure of conditions to make predictions by splitting data based on feature values.

### C. Random Forest Classifier

An ensemble learning algorithm that combines multiple decision trees to make predictions.

## 11. Model Evaluation

The models were evaluated using the following performance metrics:

| Metric | Logistic Regression | Decision Tree | Random Forest |
|---|---:|---:|---:|
| Accuracy | 75% | 100% | 50% |
| Precision | 50% | 100% | 33% |
| Recall | 100% | 100% | 100% |
| F1 Score | 67% | 100% | 50% |
| ROC-AUC | 1.00 | 1.00 | 0.50 |

### Understanding the Evaluation Metrics

- **Accuracy:** Percentage of correctly classified predictions.
- **Precision:** How many predicted churn cases were actually churn cases.
- **Recall:** How many actual churn cases were correctly identified.
- **F1 Score:** Harmonic mean of precision and recall.
- **ROC-AUC:** Measures how well a model distinguishes between the two classes.

### Important Observation

The Decision Tree achieved perfect recorded evaluation scores. However, perfect scores do not automatically indicate strong real-world performance.

The results should be investigated for possible data leakage, small dataset size, class distribution issues, and overfitting before drawing conclusions about model performance.

## 12. Model Saving

The trained prediction pipeline is saved as:

`models/customer_churn_model.pkl`

The saved pipeline uses Logistic Regression with preprocessing.

Pickle allows the Streamlit application to load the saved model without retraining it every time the application runs.

## 13. Streamlit Application

A web application was developed using Streamlit to make customer churn predictions interactive.

### Application Features

- Enter customer information.
- Submit customer details for prediction.
- View the predicted churn status.
- View the predicted churn probability.

### Sample Prediction

**Prediction:** Customer is likely to CHURN.

**Churn Probability:** 71.77%

This is an example prediction generated by the application, not a guarantee of actual customer behaviour.

## 14. Project Structure

```text
Customer_Churn_Prediction/
│
├── app.py
│
├── data/
│   ├── Customer_churn.csv
│   └── app.py
│
├── models/
│   └── customer_churn_model.pkl
│
├── notebook/
│   └── customer_churn_analysis.ipynb
│
├── logs/
│   └── .gitkeep
│
└── .gitignore
```

## 15. Challenges Faced

Some of the important learning areas in this project included:

- Understanding and preparing customer data.
- Performing data analysis and preprocessing.
- Understanding different classification algorithms.
- Comparing models using evaluation metrics.
- Connecting the trained model with a Streamlit application.
- Loading a saved model for predictions.

## 16. Applications

Customer churn prediction can be useful in:

- Telecommunications.
- Banking and financial services.
- E-commerce platforms.
- Subscription-based businesses.
- Customer relationship management.

## 17. Future Improvements

- Use a larger and more diverse dataset.
- Improve model generalization.
- Perform hyperparameter tuning.
- Add feature importance analysis.
- Improve the user interface.
- Add customer churn analytics dashboards.
- Test the model on unseen real-world data.

## 18. Conclusion

The Customer Churn Prediction project demonstrates how machine learning can be applied to identify customers who may discontinue a company's services.

Through data preprocessing, exploratory data analysis, classification algorithms, model evaluation, and a Streamlit application, the project demonstrates an end-to-end machine learning workflow.

It also provides practical experience with Python programming, machine learning, model evaluation, and application development.

## 19. Resume Project Description

**Customer Churn Prediction | Python, Pandas, Scikit-learn, Streamlit**

- Developed a machine learning classification project to predict customer churn.
- Performed data preprocessing and exploratory data analysis.
- Trained and evaluated Logistic Regression, Decision Tree, and Random Forest models.
- Compared model performance using accuracy, precision, recall, F1-score, and ROC-AUC.
- Integrated the trained prediction pipeline into a Streamlit application for interactive customer churn predictions.

---

**Author:** Divya Tokare

**GitHub:** https://github.com/divyatokare2006-hub
