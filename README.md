# Superstore Sales Analysis | Data Analytics Project using Python

## Project Overview

This project analyzes Superstore sales data using Python and Exploratory Data Analysis (EDA).

The goal is to uncover business insights related to:

- Sales Performance
- Profitability
- Customer Behavior
- Product Performance
- Regional Performance
- Discount Impact

The analysis helps identify opportunities to improve sales and maximize profits through data-driven decision-making.

---

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Dataset Information

The dataset contains retail transaction data including:

| Column | Description |
|----------|-------------|
| Order Date | Date of Order |
| Region | Sales Region |
| Category | Product Category |
| Product Name | Product Name |
| Customer Name | Customer Name |
| Sales | Sales Amount |
| Profit | Profit Earned |
| Quantity | Quantity Sold |
| Discount | Discount Applied |

---

## Data Preprocessing

The following preprocessing steps were performed:

- Loaded and inspected dataset
- Checked data types
- Verified missing values
- Converted date columns
- Extracted Year and Month information
- Prepared data for trend analysis

---

# Exploratory Data Analysis (EDA)

## Correlation Analysis

![Heatmap](images/heatmap.png)

Key Observation:

- Sales and Profit show a positive correlation.
- Higher discounts tend to reduce profitability.

---

## Monthly Sales Trend

![Monthly Sales](images/monthly_sales.png)

Insights:

- Sales fluctuate throughout the year.
- Strong growth is observed during the final months.

---

## Monthly Profit Trend

![Monthly Profit](images/monthly_profit.png)

Insights:

- Profit increases significantly during the final quarter.
- Some months generate high sales but relatively lower profit.

---

## Sales vs Profit Analysis

![Sales vs Profit](images/sales_vs_profit.png)

Insights:

- Higher sales generally lead to higher profits.
- Some high-sales transactions still result in losses.

---

## Sales Distribution

![Sales Distribution](images/sales_distribution.png)

Insights:

- Sales data is right-skewed.
- Most transactions involve lower sales values.

---

## Profit by Region

![Profit by Region](images/profit_by_region.png)

Insights:

- Identifies the most profitable regions.
- Helps businesses focus resources on high-performing markets.

---

## Profit Distribution

![Profit Distribution](images/profit_distribution.png)

Insights:

- Most orders generate small profits.
- A few orders generate very large profits or losses.

---

## Sales by Category

![Sales by Category](images/sales_by_category.png)

Insights:

- Technology generates the highest sales.
- Furniture and Office Supplies contribute significantly as well.

---

## Sales by Region

![Sales by Region](images/sales_by_region.png)

Insights:

- West region generated the highest sales.
- South region generated the lowest sales.

---

## Top 10 Products by Sales

![Top Products](images/top_products.png)

Insights:

- A small number of products contribute significantly to revenue.
- These products should be prioritized for inventory and marketing.

---

## Top 10 Customers by Sales

![Top Customers](images/top_customers.png)

Insights:

- A few customers contribute a large portion of sales.
- Retaining high-value customers is important for business growth.

---

# Key Findings

- Sales and profit are positively related.
- Discounts negatively affect profitability.
- West region is the strongest performing region.
- Technology category generates the highest sales.
- Certain products and customers contribute disproportionately to revenue.
- Sales and profits increase significantly toward the end of the year.

---

# Business Recommendations

- Reduce excessive discounting to improve profitability.
- Focus marketing efforts on high-performing regions.
- Increase inventory for top-selling products.
- Develop loyalty programs for high-value customers.
- Investigate loss-making transactions to identify root causes.

---

# Project Structure

```text
Superstore-Sales-Analysis/
│
├── data/
│   └── Superstore-sales-dataset.csv
│
├── images/
│   ├── heatmap.png
│   ├── monthly_profit.png
│   ├── monthly_sales.png
│   ├── pairplot.png
│   ├── profit_by_region.png
│   ├── profit_distribution.png
│   ├── sales_by_category.png
│   ├── sales_by_region.png
│   ├── sales_distribution.png
│   ├── sales_vs_profit.png
│   ├── top_customers.png
│   └── top_products.png
│
├── notebook/
│   └── SalesAnalysis.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

# Future Improvements

- Build an interactive dashboard using Streamlit
- Create Power BI visualizations
- Perform customer segmentation analysis
- Forecast future sales using Machine Learning
- Develop sales prediction models

---

# Conclusion

This project demonstrates a complete Data Analytics workflow using Python.

By analyzing sales, profit, customer behavior, products, and regional performance, valuable business insights were generated that can help improve profitability and support strategic decision-making.

---

## Author

**Sudhishna Mallavarapu**

Aspiring Data Analyst | Machine Learning Enthusiast

### Skills Demonstrated

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Data Cleaning
- Data Analysis
- Data Visualization
- Business Analytics