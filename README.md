# Amazon Sales Analysis using Python

## Project Overview

This project analyzes Amazon sales data using Python to uncover business insights related to sales performance, customer purchasing patterns, promotions, fulfilment methods, and cancellations.

The project demonstrates the complete data analysis workflow including:

- Data Cleaning
- Data Preprocessing
- Exploratory Data Analysis (EDA)
- Data Visualization
- Business Insights

---

## Objectives

The analysis answers the following business questions:

1. Which product category generates the highest revenue?
2. Which states contribute the highest sales?
3. Do promotions increase average order value?
4. Which fulfilment method performs better?
5. What is the monthly sales trend?
6. Which product categories have the highest cancellation rate?

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Dataset

Amazon Sales Report Dataset

Columns include:

- Order ID
- Date
- Category
- Amount
- Quantity
- State
- Fulfilment
- Promotion
- Status
- Courier Status

---

## Data Cleaning

Performed the following preprocessing steps:

- Removed unnecessary columns
- Converted Date to datetime format
- Converted Amount to numeric
- Converted Postal Code to numeric
- Handled missing values
- Removed invalid records where necessary

---

## Project Workflow

```
Load Dataset
      ↓
Data Cleaning
      ↓
Handle Missing Values
      ↓
Data Type Conversion
      ↓
Exploratory Data Analysis
      ↓
Visualization
      ↓
Business Insights
```

---

## Visualizations

The project includes visualizations for:

- Revenue by Product Category
- Top Revenue Generating States
- Promotion vs Average Order Value
- Revenue by Fulfilment Method
- Monthly Revenue Trend
- Cancellation Rate by Category

---

## Key Insights

### 1. Product Category

- Set category generated the highest revenue among all product categories.

### 2. State-wise Revenue

- Maharashtra contributed the highest revenue.

### 3. Promotion Analysis

- Orders with promotions showed higher average order value.

### 4. Fulfilment

- Amazon Fulfilment generated higher revenue and processed more orders.

### 5. Monthly Sales

- Revenue peaked during April, indicating seasonal demand.

### 6. Cancellation Analysis

- Cancellation rates vary across categories, highlighting opportunities for operational improvement.

---

## Project Structure

```
amazon-sales-analysis/
│
├── data/
├── notebooks/
├── images/
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Future Improvements

- Build an interactive Power BI Dashboard
- Build a Streamlit Dashboard
- Perform Customer Segmentation
- Forecast future sales using Machine Learning
- Create KPI Dashboard

---

## Author

Bhumi

B.Sc. Computer Science Student

Aspiring AI & Data Analytics Engineer
