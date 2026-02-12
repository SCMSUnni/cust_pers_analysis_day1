# 📊 Marketing Campaign Data Analysis

## 📌 Project Overview

This project focuses on Exploratory Data Analysis (EDA) and Data
Cleaning of a Marketing Campaign dataset using Python. The objective is
to understand customer behavior, identify data inconsistencies, and
prepare the dataset for further analysis or machine learning tasks.

The notebook demonstrates practical data preprocessing steps that are
essential before building predictive models.

------------------------------------------------------------------------

## 🛠️ Tech Stack

-   Python 3.x
-   Pandas
-   NumPy
-   Google Colab

------------------------------------------------------------------------

## 📂 Dataset Description

-   File Name: `marketing_campaign.csv`
-   Total Records: 2240 rows (before cleaning)
-   Separator: Tab (`\t`)

### Key Columns

-   `Income` -- Customer yearly income
-   `Dt_Customer` -- Date of customer enrollment
-   `Kidhome`, `Teenhome` -- Number of children/teenagers at home
-   `MntWines`, `MntFruits`, etc. -- Spending on different product
    categories

------------------------------------------------------------------------

## 🔎 Project Workflow

### 1️⃣ Data Loading

``` python
import pandas as pd
customer = pd.read_csv("marketing_campaign.csv", sep='\t')
```

### 2️⃣ Data Exploration

-   Checked dataset shape
-   Inspected data types
-   Identified missing values
-   Verified duplicate records

### 3️⃣ Data Cleaning

✔ Removed missing values in `Income` column (24 rows -- 1.07% of
dataset)

``` python
customer = customer.dropna(subset=['Income'])
```

✔ Converted `Dt_Customer` to datetime format

``` python
customer['Dt_Customer'] = pd.to_datetime(customer['Dt_Customer'], format='%d-%m-%Y')
```

### 4️⃣ Feature Engineering

Extracted new features:

-   `Join_Year`
-   `Join_Month`

``` python
customer['Join_Year'] = customer['Dt_Customer'].dt.year
customer['Join_Month'] = customer['Dt_Customer'].dt.month
```

------------------------------------------------------------------------

## 📈 Key Insights

-   Only a small portion (1.07%) of records had missing income data.
-   Date conversion enables time-based analysis.
-   Dataset is clean and ready for advanced analytics or machine
    learning.

------------------------------------------------------------------------

## 🚀 How to Run

1.  Clone the repository:

``` bash
git clone <your-repository-link>
```

2.  Navigate into the project folder:

``` bash
cd your-project-folder
```

3.  Install dependencies:

``` bash
pip install pandas numpy
```

4.  Run Jupyter Notebook:

``` bash
jupyter notebook
```

------------------------------------------------------------------------

## 🔮 Future Enhancements

-   Data visualization (Matplotlib / Seaborn)
-   Customer Segmentation
-   RFM Analysis
-   Predictive Modeling
-   Marketing Campaign Response Prediction
