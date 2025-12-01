
## E-Commerce Sales Analysis (Python & Pandas)

A complete end-to-end data analysis project using Olist Brazilian E-commerce dataset.

📌 Project Overview

E-Commerce Sales Analysis is a Python-based data analysis project where multiple raw datasets were merged, cleaned, and explored to uncover insights into customer behavior, product categories, sales performance, and delivery timelines.

This project replicates a real-world data analyst workflow using Python and Pandas.

🎯 Objectives

- Import and clean multiple raw CSV datasets
- Merge all tables into a single master dataset
- Perform Exploratory Data Analysis (EDA)
- Identify key business insights
- Prepare data for BI dashboards (Power BI / Tableau)

📁 Dataset

This project uses the publicly available Olist E-commerce dataset containing:

- Customers
- Orders
- Order Items
- Products
- Payments
- Reviews
- sellers
- All datasets were merged using keys such as order_id, product_id, customer_id, seller_id.

🧹 Data Cleaning Steps

Removed duplicates

- Handled missing values
- Converted date columns to datetime
- Standardized column names
- Fixed inconsistent data types
- Exported final clean dataset:
✔ master_olist_clean.csv

🔗 Data Merging

All datasets were merged into a single DataFrame using:

master_df = orders \
    .merge(customers, on='customer_id', how='left') \
    .merge(order_items, on='order_id', how='left') \
    .merge(products, on='product_id', how='left') \
    .merge(payments, on='order_id', how='left') \
    .merge(reviews, on='order_id', how='left') \
    .merge(sellers, on='seller_id', how='left')

📊 Exploratory Data Analysis (EDA)

Analysis includes:

1. Sales Analysis

- Monthly revenue
- Best-performing months
- Seasonal trends

2. Product Analysis

- Top categories
- Price distribution
- Most reviewed products

3. Customer Insights

- Total orders per customer
- Repeat vs one-time buyers
- Customer location distribution

4. Payment Insights

- Payment method popularity
- Multi-installment payment patterns

5. Delivery Performance

- Actual vs expected delivery time
- State-wise delivery insights

⭐ Key Insights (Sample)

Credit cards are the dominant payment method.
Electronics & Home categories have the highest order volume.
Delivery time varies heavily by region (some > 20 days).
Around 50%+ customers order only once.

🛠️ Tools & Technologies

Python

- Pandas, NumPy
- Matplotlib, Seaborn
- Jupyter Notebook

📂 Project Structure
E-Commerce-Sales-Analysis-Python-Pandas/

│── data/

│├── raw CSV files

│└── master_olist_clean.csv

│── notebooks/

│├── data_cleaning.ipynb

│├── eda.ipynb

│── README.md

🚀 Future Enhancements

Build an interactive Power BI dashboard
Add sales forecasting using Prophet / ARIMA
Create a product recommendation engine
Deploy insights to a Streamlit web app

🤝 Contributions
Contributions, issues, and feature requests are welcome!
