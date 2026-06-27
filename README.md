# ☕ Brew Insights — Coffee Shop Sales EDA

An end-to-end **Exploratory Data Analysis (EDA)** project on coffee shop transaction data, covering data cleaning, feature engineering, and visual analysis to uncover sales trends, peak hours, and top-performing products/locations.

---

## 📌 Project Overview

This project analyzes ~149,000 transaction records from a coffee shop chain operating across **3 store locations in New York** (Lower Manhattan, Hell's Kitchen, and Astoria) over a 6-month period (Jan–Jun 2023). The goal is to clean raw transactional data and extract actionable business insights — such as revenue trends, peak sales hours/days, top-selling products, and category-wise performance — using Python.

---

## 🎯 Objective

- Clean and prepare a raw, real-world retail dataset for analysis
- Engineer time-based features (month, weekday, hour, time-of-day) to enable trend analysis
- Calculate key business metrics (Total Revenue, Total Orders, AOV)
- Visualize sales patterns across time, location, and product category
- Identify the best-selling products and peak business hours to support data-driven decisions

---

## 🗂️ Dataset

| Detail | Description |
|---|---|
| Source | [Coffee Shop Sales dataset](https://www.kaggle.com/) (Kaggle) |
| Raw file | `Coffee_Shop_Sales.csv` |
| Cleaned file | `cleaned_coffee_sales_dataset.csv` |
| Rows | ~149,116 transactions |
| Time period | Jan 1, 2023 – Jun 30, 2023 |
| Locations | Lower Manhattan, Hell's Kitchen, Astoria |
| Categories | Coffee, Tea, Bakery, Drinking Chocolate, Flavours, Loose Tea, Coffee Beans, Packaged Chocolate, Branded |

**Original columns:** `transaction_id`, `transaction_date`, `transaction_time`, `transaction_qty`, `store_id`, `store_location`, `product_id`, `unit_price`, `product_category`, `product_type`, `product_detail`

---

## 🛠️ Tools & Libraries Used

- **Python** — Pandas, NumPy
- **Matplotlib / Seaborn** — Data visualization
- **Jupyter Notebook** — Analysis environment

---

## 🧹 Data Cleaning & Preparation

1. Checked the dataset for null values
2. Dropped redundant identifier columns (`product_id`, `store_id`)
3. Renamed columns for clarity and consistency (e.g. `transaction_qty` → `quantity`, `store_location` → `location`)
4. Checked for and handled duplicate rows
5. Converted the date column to proper `datetime` format
6. Engineered a `sales` column (`quantity × unit_price`)
7. Extracted new time-based features from the date/time fields:
   - `month` (full month name)
   - `day`, `year`
   - `weekday` (day name)
   - `hour`
   - `time_of_day` (Morning / Afternoon / Evening / Night)
8. Exported the cleaned dataset as `cleaned_coffee_sales_dataset.csv`

---

## 📊 Exploratory Data Analysis & Key Metrics

The notebook calculates the following KPIs and visualizes them with bar charts:

| Metric | Description |
|---|---|
| 💰 Total Revenue | Sum of all sales |
| 🧾 Total Orders | Count of unique transactions |
| 📈 Average Order Value (AOV) | Revenue ÷ Orders |
| 📍 Peak Sales Location | Store generating the highest revenue |
| 📅 Sales by Month | Monthly revenue trend |
| 🏬 Sales by Location | Revenue comparison across stores |
| 🏆 Top 10 Products by Revenue | Best-performing products |
| 🥤 AOV by Product Category | Average spend per category |
| ⭐ Most Popular Category | Category with highest order count |
| ⏰ Peak Hour | Hour of day with most orders |
| 📆 Peak Day | Day of week with most orders |
| ☕ Coffee Type Distribution | Breakdown of orders within the Coffee category |

### Headline numbers
- **Total Revenue:** ~$698,812
- **Total Orders:** ~149,116
- **Time Span:** 6 months (Jan–Jun 2023)
- **Store Locations Analyzed:** 3

---

## 📁 Repository Structure

```
coffee-shop-sales-eda/
│
├── Coffee_Shop_Sales.csv              # Raw dataset
├── cleaned_coffee_sales_dataset.csv   # Cleaned dataset after preprocessing
├── EDA.ipynb                          # Jupyter notebook (cleaning + EDA + visualizations)
└── README.md                          # Project documentation
```

---

## 💡 Key Insights

- Coffee is the most frequently ordered category, followed by Tea and Bakery items
- Sales peak during **morning hours**, consistent with typical coffee shop customer behavior
- One store location consistently outperforms the others in total revenue
- Average Order Value varies meaningfully across product categories, with packaged/branded items commanding a higher average spend than single-serve drinks

---

## 👤 Author

**Dalip Kumar**
B.Tech Student, UIET Chandigarh

