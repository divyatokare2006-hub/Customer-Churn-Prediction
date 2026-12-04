# Customer Churn Prediction Using Machine Learning

## 1. Project Overview

**Project Name:** Customer Churn Prediction

**Domain:** Machine Learning / Data Analytics

**Programming Language:** Python

**Framework:** Streamlit

**Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn (confirm actual usage)

**Project Type:** Machine Learning Classification

## 2. Introduction

Customer Churn Prediction is a machine learning project designed to predict whether a customer is likely to stop using a company's products or services.

Customer churn is a major challenge for businesses because losing existing customers can affect revenue and business growth.

This project uses historical customer data and machine learning algorithms to identify customers who are likely to churn.

The trained model is integrated into a Streamlit application where users can enter customer information and receive a churn prediction.

## 3. Problem Statement

Businesses often struggle to identify customers who may discontinue their services.

Without proper analysis, companies may fail to identify customers at risk of leaving.

The main problem addressed by this project is:

**How can machine learning help businesses identify customers who are likely to churn so that they can take appropriate retention measures?**

## 4. Project Objectives

- Understand customer data through data analysis.
- Clean and preprocess the dataset.
- Perform Exploratory Data Analysis (EDA).
- Identify important patterns in customer behaviour.
- Train multiple machine learning classification models.
- Evaluate and compare model performance.
- Save the selected trained model.
- Develop a user-friendly Streamlit application for predictions.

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

*Confirm which libraries were actually used in the final implementation.*

## 6. Project Workflow

Customer Dataset  
↓  
Data Cleaning  
↓  
Exploratory Data Analysis (EDA)  
↓  
Feature Engineering  
↓  
Train-Test Split  
↓  
Model Training  
↓  
Model Evaluation  
↓  
Model Selection and Saving  
↓  
Streamlit Prediction Application

## 7. Dataset Description

The project uses a customer churn dataset stored as:

`customer_churn.csv`

The dataset contains customer-related information used to train a classification model.

The target variable represents whether a customer churned or did not churn.

The exact number of rows, columns, feature names and target encoding should be documented after checking the actual CSV file.

## 8. Data Preprocessing

Data preprocessing prepares the dataset for machine learning.

The workflow includes:

- Checking missing values.
- Checking duplicate records.
- Understanding data types.
- Handling categorical and numerical variables.
- Preparing features and target variables.
- Splitting the dataset into training and testing sets.

Only the preprocessing steps actually implemented should be included in the final technical report.

## 9. Exploratory Data Analysis (EDA)

EDA helps understand the dataset and identify useful patterns.

The analysis focuses on:

- Customer distribution.
- Churn and non-churn distribution.
- Numerical feature distributions.
- Relationships between customer attributes and churn.
- Patterns that may help predict customer churn.

## 10. Machine Learning Models

Three classification algorithms were experimented with:

### A. Logistic Regression

Logistic Regression is a supervised machine learning algorithm used for classification.

It estimates the probability of a customer belonging to a particular class.

### B. Decision Tree Classifier

A Decision Tree makes predictions using a tree-like structure of conditions.

It divides the dataset into smaller groups based on feature values.

### C. Random Forest Classifier

Random Forest is an ensemble learning algorithm that combines multiple decision trees to make predictions.

It can capture more complex patterns than a single decision tree.

## 11. Model Evaluation

The following evaluation metrics were recorded during the project:

| Metric | Logistic Regression | Decision Tree | Random Forest |
|---|---:|---:|---:|
| Accuracy | 75% | 100% | 50% |
| Precision | 50% | 100% | 33% |
| Recall | 100% | 100% | 100% |
| F1 Score | 67% | 100% | 50% |
| ROC-AUC | 1.00 | 1.00 | 0.50 |

### Understanding the Metrics

- **Accuracy:** Measures the percentage of correct predictions.
- **Precision:** Measures how many predicted churn cases were actually churn cases.
- **Recall:** Measures how many actual churn cases were correctly identified.
- **F1 Score:** Combines precision and recall.
- **ROC-AUC:** Measures the model's ability to distinguish between the two classes.

**Important observation:** The Decision Tree achieved perfect recorded scores. However, this does not automatically mean it is the best model. The results should be checked for data leakage, dataset size, class distribution and overfitting before claiming excellent real-world performance.

## 12. Model Saving

After model training and evaluation, the selected model was saved as a pickle file:

`models/customer_churn_model.pkl`

This allows the Streamlit application to load the trained model without training it again every time the application runs.

The exact selected algorithm should be confirmed from the training code.

## 13. Streamlit Application

A web application was developed using Streamlit.

The application allows users to:

1. Enter customer information.
2. Submit the information for prediction.
3. Receive the predicted customer churn status.
4. View the churn probability.

### Sample Prediction Result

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

The project involved several important learning challenges:

- Understanding and preparing customer data.
- Performing data analysis and preprocessing.
- Understanding different classification algorithms.
- Comparing multiple models using evaluation metrics.
- Connecting the trained model with a Streamlit application.
- Loading a saved model for real-time predictions.

These are areas to discuss in an interview only if they reflect the actual work performed.

## 16. Applications

This project can be useful in:

- Telecom companies.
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

The Customer Churn Prediction project demonstrates how machine learning can be used to identify customers who may discontinue a company's services.

By using data preprocessing, exploratory data analysis, classification algorithms and a Streamlit application, the project provides an end-to-end demonstration of a basic machine learning workflow.

It also provides practical experience in Python programming, machine learning, model evaluation and application development.

## 19. Resume Project Description

**Customer Churn Prediction | Python, Pandas, Scikit-learn, Streamlit**

- Developed a machine learning classification project to predict customer churn.
- Performed data preprocessing and exploratory data analysis.
- Trained and evaluated Logistic Regression, Decision Tree and Random Forest models.
- Compared model performance using accuracy, precision, recall, F1-score and ROC-AUC.
- Integrated the trained model into a Streamlit application for interactive customer churn predictions.
