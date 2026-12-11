#  Machine Learning – Week 1

##  Project Overview
This project focuses on implementing a **Machine Learning model using Linear Regression** with the Sample Superstore dataset.

The main objective is to understand the relationship between Quantity, Discount, and Sales and predict sales values using a Linear Regression model.

##  Objectives
- Load and explore the Superstore dataset.
- Understand the dataset structure and data types.
- Select independent and dependent variables.
- Split the dataset into training and testing sets.
- Build a Linear Regression model.
- Predict sales values.
- Evaluate model performance using MAE and R² Score.

##  Dataset Information
**Dataset:** Sample Superstore

- Total Rows: 9,994
- Total Columns: 21
- Target Variable: Sales
- Input Features: Quantity, Discount

### Selected Features

| Feature | Description |
|---|---|
| Quantity | Number of products ordered |
| Discount | Discount applied to products |
| Sales | Total sales amount (Target) |

##  Technologies Used
- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

##  Project Workflow

1. Import the required Python libraries.
2. Load the Sample Superstore dataset using Pandas.
3. Explore the dataset using `head()`, `shape`, and `dtypes`.
4. Select Quantity and Discount as input features.
5. Select Sales as the target variable.
6. Split the dataset into 80% training and 20% testing data.
7. Create and train the Linear Regression model.
8. Predict sales values using test data.
9. Evaluate the model using MAE and R² Score.

##  Machine Learning Algorithm

**Linear Regression**

Linear Regression is a supervised machine learning algorithm used to predict continuous numerical values by identifying the relationship between input features and a target variable.

In this project:
- X = Quantity, Discount
- Y = Sales
- Training Data = 80%
- Testing Data = 20%

##  Model Evaluation

The model performance is evaluated using:

- **Mean Absolute Error (MAE):** Measures the average absolute difference between actual and predicted sales.
- **R² Score:** Measures how well the model explains the variation in sales.

### Results

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 274.98 |
| R² Score | 0.0363 |

##  Project Structure

```text
ML-Week-1/
│
├── ML Week -1.ipynb
├── Sample_-_Superstore[1].csv
└── README.md
```

##  How to Run the Project

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install numpy pandas matplotlib scikit-learn
```

3. Keep the Jupyter Notebook and CSV dataset in the same folder.
4. Open the notebook using Jupyter Notebook.
5. Update the dataset path in the `pd.read_csv()` statement to match your CSV filename.
6. Run all the cells sequentially.

##  Learning Outcomes

- Understanding Machine Learning fundamentals.
- Learning data loading and exploration using Pandas.
- Understanding independent and dependent variables.
- Performing train-test splitting.
- Implementing Linear Regression.
- Evaluating machine learning model performance.

