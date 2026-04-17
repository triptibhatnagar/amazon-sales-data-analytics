# 📊 Amazon Sales Data Analytics Project

## 📌 Overview
This project is a beginner-friendly end-to-end data analytics pipeline built using Python and SQL on a real-world Amazon sales dataset.  
The goal is to clean raw data, perform analysis, generate business insights, and visualize key metrics such as revenue, category performance, and return trends.

---

## 🎯 Objectives
- Clean and preprocess raw e-commerce dataset
- Perform exploratory data analysis (EDA)
- Create basic business metrics (revenue, return rate)
- Analyze product categories and geographic performance
- Use SQL (SQLite) for additional analytical queries
- Visualize insights using charts

---

## 🧰 Tech Stack
- Python
- Pandas
- Matplotlib
- SQLite (SQL in Python)
- Jupyter Notebook

---

## 📂 Dataset
- Amazon Sales dataset (CSV file from Kaggle)
- Contains order-level transaction data such as:
  - Order ID
  - Category
  - Amount
  - Status
  - Ship State / City
  - Quantity

---

## 🔄 Project Workflow

### 1. Data Loading
- Imported CSV dataset using Pandas
- Inspected structure and missing values

### 2. Data Cleaning
- Removed unnecessary columns
- Handled missing values in key fields like Amount and location columns
- Standardized dataset for analysis

### 3. Feature Engineering
- Created revenue column from Amount
- Created return/cancellation flag based on order status

### 4. Exploratory Data Analysis (EDA)
- Revenue by product category
- Top states by sales
- Return/cancellation rate by category

### 5. Data Visualization
- Bar charts for category revenue
- Bar charts for top states
- Return rate analysis chart
- Monthly trend line chart

### 6. SQL Analysis (SQLite)
- Loaded cleaned dataset into SQLite database
- Performed SQL queries such as:
  - Revenue by category
  - Revenue by state
  - Cancellation rate by category

---

## 📊 Key Insights
- Revenue distribution varies across product categories
- Certain states contribute significantly higher sales
- Return/cancellation rates differ across categories
- Data shows clear differences in regional performance

---

## 📈 Visualizations
All generated charts are stored in: outputs/charts/

Includes:
- Category Revenue
- Top States Revenue
- Return Rate Analysis
- Monthly Revenue Trend

---

## 🧠 Key Learnings
- Data cleaning and preprocessing using Pandas
- Feature engineering from raw transactional data
- Basic business analytics thinking
- SQL queries for data aggregation
- Data visualization using Matplotlib
- End-to-end analytics workflow in a single project

---

## 🚀 How to Run This Project
```bash
git clone https://github.com/your-username/amazon-sales-data-analytics.git
cd amazon-sales-data-analytics
pip install pandas matplotlib
```
Then open:
```bash
notebooks/analysis.ipynb
```
---
## 📌 Project Structure
```bash
fake-ecommerce-pipeline/
│
├── data/                  (ignored in git)
├── notebooks/
│   └── analysis.ipynb
├── outputs/
│   └── charts/
├── README.md
└── .gitignore
```
---
## 📌 Note

Large dataset and database files are not included in this repository due to GitHub size limitations.
All analysis steps are reproducible from the notebook.
