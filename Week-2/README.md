#  Machine Learning – Week 2
## Customer Churn Prediction Using Logistic Regression

###  Project Overview

Customer Churn Prediction is a Machine Learning project that focuses on identifying customers who are likely to stop using a company's services.

This project uses the **Telco Customer Churn Dataset** to understand customer behaviour and predict customer churn using the Logistic Regression algorithm.

The dataset contains customer information such as tenure, monthly charges, total charges, contract type, and internet service.

###  Objectives

- Understand and explore the Telco Customer Churn dataset.
- Identify important customer features.
- Perform data preprocessing.
- Handle missing values in the dataset.
- Convert categorical data into numerical format.
- Split the dataset into training and testing sets.
- Understand Logistic Regression for churn prediction.

###  Dataset Information

**Dataset Name:** WA_Fn-UseC_-Telco-Customer-Churn.csv

- Total Records: 7,043
- Total Columns: 21
- Target Variable: Churn
- Prediction Type: Binary Classification

**Target Variable:**
- Yes (1) – Customer has churned.
- No (0) – Customer has not churned.

###  Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Scikit-learn

###  Project Workflow

**1. Import Libraries**

Import the required libraries such as NumPy, Pandas, train_test_split, LogisticRegression, and accuracy_score.

**2. Load Dataset**

Load the Telco Customer Churn dataset using Pandas.

**3. Data Exploration**

Explore the dataset using `head()` to understand its structure and customer information.

**4. Feature Selection**

Select the following features:

- Tenure
- MonthlyCharges
- TotalCharges
- Contract
- InternetService

**5. Data Preprocessing**

- Convert TotalCharges into numeric format.
- Handle missing values using the median.
- Convert categorical variables into numerical values using One-Hot Encoding.
- Convert Churn values into binary format (Yes = 1, No = 0).

**6. Train-Test Split**

Split the dataset into:

- 80% Training Data
- 20% Testing Data

Use `random_state=42` for reproducibility.

**7. Machine Learning Algorithm**

Use Logistic Regression as the classification algorithm for customer churn prediction.

###  Algorithm Used

**Logistic Regression**

Logistic Regression is a supervised Machine Learning algorithm used for classification problems.

In this project, it is intended to classify customers into two categories:

- Churn (Yes)
- No Churn (No)

###  Model Evaluation

Accuracy Score is imported from Scikit-learn to evaluate the prediction performance.

The final accuracy score will be calculated after training the Logistic Regression model and predicting the test data.

###  Project Structure

```text
ML-Week-2/
│
├── ML Week-2.ipynb
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
└── README.md
```

###  How to Run the Project

1. Download or clone this repository.
2. Install the required Python libraries.

```bash
pip install numpy pandas scikit-learn jupyter
```

3. Keep the Jupyter Notebook and CSV dataset in the same folder.
4. Open the notebook using Jupyter Notebook.
5. Run the cells sequentially.

###  Learning Outcomes

- Understanding customer churn prediction.
- Learning data preprocessing techniques.
- Handling missing values.
- Performing One-Hot Encoding.
- Understanding binary classification.
- Learning train-test splitting.
- Understanding Logistic Regression.

