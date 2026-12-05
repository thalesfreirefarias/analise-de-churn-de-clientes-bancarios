# 📊 Banking Customer Churn Analysis

### Business Analytics | Customer Retention | Financial Analytics

An exploratory data analysis project focused on understanding customer attrition in the banking industry and identifying patterns that can support customer retention strategies.

## 🎯 Business Problem

Customer churn represents a significant challenge for financial institutions, affecting revenue, profitability and long-term customer relationships.

This project explores customer characteristics and behavioral patterns associated with attrition.

## 💡 Business Objectives

- Calculate the overall customer churn rate.
- Identify customer segments with higher attrition rates.
- Analyze customer engagement and product relationships.
- Compare churn behavior across countries.
- Generate insights to support customer retention strategies.

## 📊 Key Findings

| Indicator | Result |
|---|---|
| Overall churn rate | 20.37% |
| Customer retention rate | 79.63% |
| Customer engagement | Higher churn among inactive customers |
| Age | Higher attrition among older customers |
| Geographic analysis | Germany presents the highest churn rate in the dataset |

## 📈 Data Visualizations

### Customer Churn Distribution

Analysis of customers who remained with or left the bank.

### Customer Demographics

Exploration of age and estimated salary by churn status.

### Customer Engagement

Comparison of churn behavior between active and inactive customers.

### Product Analysis

Analysis of the relationship between product ownership and customer attrition.

### Geographic Analysis

Comparison of churn rates across Germany, Spain and France.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Analytical programming |
| Pandas | Data processing and aggregation |
| NumPy | Numerical analysis |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Google Colab | Development environment |
| GitHub | Version control |

## 🏗️ Analytical Workflow

Banking Dataset
→ Data Exploration
→ Customer Segmentation
→ KPI Calculation
→ Data Visualization
→ Business Insights

## 📂 Dataset Features

- Customer ID
- Credit score
- Country
- Gender
- Age
- Customer tenure
- Account balance
- Number of banking products
- Credit card ownership
- Active membership
- Estimated salary
- Churn status

## 💼 Business Recommendations

Based on the exploratory analysis, financial institutions could investigate the following retention initiatives:

- Proactive engagement with inactive customers.
- Personalized retention campaigns.
- Monitoring customer product relationships.
- Geographic segmentation of retention strategies.
- Development of customer attrition monitoring indicators.

## ⚠️ Analytical Limitations

- Results are specific to the dataset analyzed.
- Statistical associations do not establish causation.
- The analysis does not represent the entire banking industry.
- Predictive machine learning models have not yet been implemented.

## 🗺️ Future Improvements

- [ ] Predictive churn modeling
- [ ] Logistic regression
- [ ] Model evaluation and validation
- [ ] Customer risk segmentation
- [ ] Interactive Streamlit dashboard
- [ ] Automated analytical reporting

## 🎓 Professional Competencies

- Business Analytics
- Financial Analytics
- Exploratory Data Analysis
- Customer Retention
- Customer Segmentation
- KPI Development
- Statistical Visualization
- Data-Driven Decision Making

## 👨‍💻 Author

**Thales Freire Farias**

Business Analytics | Process Automation | Business Intelligence

MBA in Software Engineering — USP

[LinkedIn](https://www.linkedin.com/in/thalesfreirefarias/)

[GitHub](https://github.com/thalesfreirefarias)

---

## 💻 How to Run the Project

### Step 1 — Open Google Colab

https://colab.research.google.com/

### Step 2 — Download the project files

Download the notebook:

analise_de_churn_de_clientes_bancarios.ipynb

Download the dataset:

Bank Customer Churn Prediction.csv

### Step 3 — Open the notebook

Upload the .ipynb file to Google Colab.

### Step 4 — Upload the dataset

Upload the CSV file using the Google Colab file manager.

### Step 5 — Import the libraries

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

### Step 6 — Load the dataset

```python
df = pd.read_csv("Bank Customer Churn Prediction.csv")
df.head()
```

### Step 7 — Calculate the churn rate

```python
churn_rate = df["churn"].mean()
print(f"Churn rate: {churn_rate:.2%}")
```

### Step 8 — Run the analysis

Execute the remaining notebook cells in sequence to generate the charts and analytical results.
