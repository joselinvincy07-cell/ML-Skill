#  Machine Learning – Week 3
## Customer Segmentation Using K-Means Clustering

###  Project Overview

Customer Segmentation is a Machine Learning project that focuses on grouping customers based on their annual income and spending behaviour.

This project uses the **Mall Customers Dataset** and applies the K-Means Clustering algorithm to identify different customer groups.

The main objective is to understand customer spending patterns and help businesses identify different types of customers.

###  Objectives

- Load and explore the Mall Customers dataset.
- Perform Exploratory Data Analysis (EDA).
- Check missing values and duplicate records.
- Analyze annual income and spending scores.
- Select relevant features for clustering.
- Standardize the selected features.
- Apply the K-Means Clustering algorithm.
- Visualize customer segments.
- Evaluate clustering performance using the Silhouette Score.

###  Dataset Information

**Dataset Name:** Mall_Customers.csv

- Total Records: 200
- Total Columns: 5
- Selected Features: 2

**Dataset Columns:**

| Column | Description |
|---|---|
| CustomerID | Unique customer identification |
| Gender | Customer gender |
| Age | Customer age |
| Annual Income (k$) | Customer's annual income |
| Spending Score (1-100) | Customer spending score |

###  Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

###  Project Workflow

**1. Import Libraries**

Import the required libraries, including Pandas, NumPy, Matplotlib, Seaborn and Scikit-learn.

**2. Load Dataset**

Load the Mall Customers dataset using Pandas.

**3. Data Exploration**

Explore the dataset using:
- `head()`
- `shape`
- `info()`
- `describe()`

**4. Data Cleaning**

- Check missing values.
- Check duplicate records.
- Examine the dataset for basic data quality.

**5. Exploratory Data Analysis (EDA)**

Analyze customer annual income and spending scores using:
- Histograms
- Box plots
- Descriptive statistics

**6. Feature Selection**

Select the following two features for customer segmentation:

- Annual Income (k$)
- Spending Score (1-100)

**7. Feature Scaling**

Apply StandardScaler to standardize the selected features before clustering.

**8. K-Means Clustering**

Apply the K-Means algorithm with the following parameters:

- Number of Clusters: 5
- Random State: 42
- Number of Initializations: 10
- Algorithm: Lloyd

**9. Customer Segmentation**

Assign each customer to one of the five clusters based on their annual income and spending score.

**10. Data Visualization**

Create a scatter plot to visualize the five customer clusters and their centroids.

**11. Model Evaluation**

Use the Silhouette Score to evaluate the quality of customer clustering.

**12. Cluster Analysis**

Calculate the average annual income and spending score for each cluster and classify customers based on their income and spending behaviour.

###  Algorithm Used

**K-Means Clustering**

K-Means is an unsupervised Machine Learning algorithm used to group similar data points into clusters.

In this project, customers are divided into five clusters based on:

- Annual Income
- Spending Score

The algorithm groups customers with similar characteristics into the same cluster.

###  Customer Segmentation Results

The five customer segments are:

| Cluster | Customer Category |
|---|---|
| Cluster 0 | Low Income – Low Spending / Moderate Spending |
| Cluster 1 | High Income – High Spending |
| Cluster 2 | Low Income – High Spending |
| Cluster 3 | High Income – Low Spending |
| Cluster 4 | Low Income – Low Spending |

###  Model Evaluation

**Silhouette Score: 0.5547**

The Silhouette Score is used to evaluate how well the customers are grouped into clusters.

A higher Silhouette Score generally indicates better-separated and more cohesive clusters.

###  Project Structure

```text
ML-Week-3/
│
├── ML Week-3.ipynb
├── Mall_Customers.csv
└── README.md
```

### How to Run the Project

**Step 1:** Clone or download this GitHub repository.

**Step 2:** Install the required libraries.

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

**Step 3:** Keep the Jupyter Notebook and CSV dataset in the same folder.

**Step 4:** Open the notebook using Jupyter Notebook.

**Step 5:** Run all the cells sequentially.

###  Learning Outcomes

- Understanding Unsupervised Machine Learning.
- Learning Exploratory Data Analysis.
- Understanding feature selection and feature scaling.
- Implementing K-Means Clustering.
- Visualizing customer segments.
- Understanding cluster centroids.
- Evaluating clustering using the Silhouette Score.
- Analyzing customer spending behaviour.


