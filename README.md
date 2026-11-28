## Amazon India Sales Analysis | Python, SQL & Power BI

## 1. Project Overview

This project presents an end-to-end analysis of Amazon India sales data to understand sales performance, customer purchasing patterns, product category performance, geographical distribution, and order fulfilment.

The analysis was carried out using Python for data cleaning and exploratory data analysis, SQL (DuckDB) for business-focused data analysis, and Power BI for interactive dashboard development.

The objective was to transform raw sales data into meaningful insights that can support business understanding and data-driven decision-making.

## 2. Purpose of the Project

The main purpose of this project was to explore sales data and answer important business questions, such as:

- Which product categories generate the highest revenue?
- How does sales revenue change over time?
- Which states and cities contribute the most to sales?
- What is the distribution of orders across different statuses?
- How do Amazon and Merchant fulfilment methods perform?
- What is the difference between B2B and B2C sales?
- What are the cancellation and return patterns?

## 3. Dataset Information

| Description | Details |
|---|---|
| Dataset | Amazon India Sales |
| Total Records | 128,017 |
| Total Columns | 17 |
| Unique Orders | 120,229 |
| Analysis Period | March–June 2022 |
| Currency | Indian Rupee (INR) |

The dataset contains information about order dates, order status, fulfilment methods, sales channels, product categories, quantities, amounts, shipping locations and customer types.

## 4. Tools & Technologies

- **Python:** Data cleaning and exploratory data analysis
- **Pandas & NumPy:** Data manipulation and processing
- **Matplotlib & Seaborn:** Data visualization
- **SQL:** Business data analysis
- **DuckDB:** SQL query execution
- **Power BI:** Interactive dashboard development
- **Google Colab:** Python and SQL analysis environment

## 5. Project Workflow

### Phase 1 – Data Cleaning (Python)

The raw dataset was inspected and prepared for analysis.

Key activities:
- Dataset loading and structural inspection
- Missing-value analysis
- Duplicate and data-quality checks
- Data type validation and correction
- Standardization of categorical values
- Data preparation for further analysis

**Output:** Cleaned dataset containing 128,017 records and 17 columns.

### Phase 2 – Exploratory Data Analysis (Python)

Exploratory analysis was performed to understand sales patterns and identify important trends.

Key analysis areas:
- Sales and revenue distribution
- Product category performance
- Monthly sales trends
- State-wise and city-wise revenue
- Order status distribution
- Fulfilment method analysis
- B2B and B2C sales comparison

**Output:** Statistical summaries, visualizations and business insights.

### Phase 3 – SQL Analysis (DuckDB)

SQL queries were used to perform structured business analysis and validate key findings.

Key analysis areas:
- Total revenue and order analysis
- Revenue by product category
- Monthly sales performance
- Top-performing states and cities
- Order status analysis
- Fulfilment performance
- B2B versus B2C revenue analysis

**Output:** SQL-based analytical results supporting the findings from Python.

### Phase 4 – Power BI Dashboard

An interactive dashboard was developed to present the major findings in a clear and accessible format.

**Key Performance Indicators (KPIs):**
- Total Revenue
- Total Orders
- Average Order Value (AOV)
- Cancellation Rate
- Return Rate
- Cancelled Orders

**Dashboard Visualizations:**
- Monthly Sales Revenue Trend
- Revenue by Product Category
- Top 10 States by Sales Revenue
- Order Status Distribution
- Unique Orders by Courier Status
- Revenue by Fulfilment Method
- B2B vs B2C Sales Revenue
- Top 10 Cities by Sales Revenue

**Interactive slicers:**
- Month
- Fulfilment Method
- Product Category

## 6. Key Findings

### Overall Sales Performance

- Total recorded revenue: **₹78,179,803.88 (₹78.18M)**
- Total unique orders: **120,229**
- Cancellation rate: approximately **14.28%**
- Return rate: approximately **1.54%**

### Product Category Performance

| Product Category | Revenue |
|---|---:|
| T-shirt | ₹39,074,570.36 |
| Shirt | ₹21,127,971.29 |
| Blazer | ₹11,141,538.83 |
| Trousers | ₹5,328,406.30 |
| Perfume | ₹787,818.66 |
| Wallet | ₹452,367.18 |
| Watch | ₹610.00 |

T-shirts generated the highest revenue, followed by Shirts and Blazers. These three categories contributed the largest share of recorded revenue.

### Monthly Sales Performance

| Month | Revenue |
|---|---:|
| March 2022 | ₹101,683.85 |
| April 2022 | ₹28,627,458.79 |
| May 2022 | ₹26,105,818.34 |
| June 2022 | ₹23,344,842.90 |

April recorded the highest revenue among the analyzed months. March represents only a partial month because the available data begins on March 31.

### Geographical Performance

**Top 5 States by Revenue**

| State | Revenue |
|---|---:|
| Maharashtra | ₹13,261,933.90 |
| Karnataka | ₹10,421,496.02 |
| Telangana | ₹6,880,035.27 |
| Uttar Pradesh | ₹6,798,644.08 |
| Tamil Nadu | ₹6,477,109.53 |

**Top 5 Cities by Revenue**

| City | Revenue |
|---|---:|
| Bengaluru | ₹8,032,281.47 |
| Hyderabad | ₹5,572,456.97 |
| Mumbai | ₹4,261,651.73 |
| New Delhi | ₹3,935,046.20 |
| Chennai | ₹3,589,421.13 |

Maharashtra and Karnataka were the leading states by revenue, while Bengaluru and Hyderabad were the leading cities.

### Fulfilment Performance

| Fulfilment Method | Revenue |
|---|---:|
| Amazon | ₹54,082,212.00 |
| Merchant | ₹24,097,591.88 |

Amazon fulfilment contributed the larger share of recorded revenue.

### B2B vs B2C Performance

| Customer Type | Revenue |
|---|---:|
| B2C | ₹77,590,831.09 |
| B2B | ₹588,972.79 |

B2C transactions accounted for the majority of recorded revenue.

## 7. Business Insights & Recommendations

Based on the analysis:

- Focus on high-performing product categories while monitoring the performance of smaller categories.
- Use state-wise and city-wise revenue patterns to identify important sales markets.
- Monitor cancellation and return rates to identify opportunities for improving order completion.
- Evaluate fulfilment performance to understand the contribution of different fulfilment methods.
- Analyze B2B sales separately to identify opportunities for business-customer growth.
- Monitor monthly revenue trends to support sales planning.

## 8. Dashboard Preview

The Power BI dashboard brings together the main KPIs, sales trends, product performance, geographical insights and fulfilment analysis in one interactive report.

**Dashboard Screenshot:** To be added.

## 9. Project Structure

```text
amazon-india-sales-analysis/
│
├── README.md
├── Amazon_Sales_Analysis.ipynb
├── PowerBI_Dashboard.pbix
│
└── images/
    └── dashboard.png
```

The notebook contains the Python and SQL analysis across the three project phases.

## 10. Conclusion

This project demonstrates an end-to-end data analytics workflow, starting from raw data cleaning and exploratory analysis to SQL-based business analysis and interactive dashboard development.

By combining Python, SQL and Power BI, the project converts raw sales records into meaningful business insights and demonstrates practical skills in data preparation, analysis, visualization and reporting.
