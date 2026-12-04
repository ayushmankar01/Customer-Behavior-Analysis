# Customer Behavior Analysis

An end-to-end retail analytics project using **Python, MySQL and Power BI** to understand customer purchasing behavior, revenue performance, subscription adoption and seasonal product trends.

## Project Overview

This project transforms customer shopping data into actionable business insights through data preparation, SQL analysis and interactive reporting. It explores 3,900 customer records through 20 business-driven SQL queries and a single-page Power BI dashboard.

## Dashboard Preview

![Customer Behavior Analytics Dashboard](dashboard/dashboard_preview.png)

## Business Objectives

- Understand revenue distribution across product categories and customer demographics.
- Segment customers based on previous purchases and evaluate subscription adoption.
- Identify high-value customers and potential subscription opportunities.
- Analyze product performance, discounts, customer ratings and seasonal demand.
- Present key performance indicators through an interactive dashboard.

## Technology Stack

| Tool | Purpose |
| --- | --- |
| Python, Pandas | Data cleaning, exploration and feature engineering |
| Jupyter Notebook | Data preparation and analysis |
| SQLAlchemy, MySQL Connector | Python-to-MySQL integration |
| MySQL 8.0+ | Business analysis and advanced SQL queries |
| Power BI, DAX | Data modeling, KPI calculations and visualization |

## Dataset Overview

| Metric | Value |
| --- | ---: |
| Customer records | 3,900 |
| Columns after preparation | 19 |
| Product categories | 4 |
| Products | 25 |
| Locations | 50 |
| Missing values after preparation | 0 |
| Duplicate rows after preparation | 0 |

The dataset includes customer demographics, purchase amounts, product categories, previous purchases, subscription status, discounts, shipping preferences, payment methods and review ratings.

## Project Workflow

```mermaid
flowchart LR
    A[Raw dataset] --> B[Python: Cleaning and EDA]
    B --> C[Feature engineering]
    C --> D[MySQL database]
    D --> E[20 SQL business queries]
    D --> F[Power BI and DAX]
    F --> G[Interactive dashboard]
    E --> H[Business insights]
    G --> H
```

### 1. Data Preparation — Python

- Inspected dataset structure, missing values and duplicate records.
- Prepared consistent column names and analytical fields.
- Created age groups and numerical purchase frequency features.
- Exported the cleaned dataset and loaded it into MySQL using SQLAlchemy.

### 2. Business Analysis — MySQL

The SQL analysis uses joins, subqueries, conditional aggregations, common table expressions (CTEs), window functions and ranking techniques, including `ROW_NUMBER()`, `DENSE_RANK()`, `NTILE()` and `CUME_DIST()`.

| No. | Business Question |
| --- | --- |
| 1 | What is the total revenue by gender? |
| 2 | Which customers used discounts but spent at least the average purchase amount? |
| 3 | Which five products have the highest average ratings? |
| 4 | How does average spending compare across standard and express shipping? |
| 5 | How do subscribers and non-subscribers compare in spending and revenue? |
| 6 | Which five products have the highest discount usage rates? |
| 7 | How many customers belong to the New, Returning and Loyal segments? |
| 8 | Which three products are most purchased within each category? |
| 9 | How are repeat buyers distributed by subscription status? |
| 10 | What is the revenue contribution of each age group? |
| 11 | Who are the top 10% of customers by purchase amount? |
| 12 | What percentage of customers contributes at least 80% of revenue? |
| 13 | Which products rank in the top three by revenue within each category? |
| 14 | How does individual spending compare with the corresponding age-group average? |
| 15 | Which locations generate above-average revenue per customer? |
| 16 | Which high-value customers have not subscribed? |
| 17 | What percentage of total revenue comes from each product category? |
| 18 | Which high-volume products have below-average ratings? |
| 19 | How do customer segments rank by subscription rate and average spending? |
| 20 | Which season generates the most revenue within each category? |

### 3. Dashboard Development — Power BI

Connected Power BI directly to MySQL and developed an interactive dashboard featuring:

- Five KPI cards: total revenue, total customers, average purchase value, subscription rate and average review rating.
- Revenue by category, customer segmentation and subscription rates by segment.
- Average spending by age group and top five products by revenue.
- Seasonal revenue matrix with conditional formatting.
- Dropdown filters for gender, age group, category, subscription status and season.
- Reset Filters button using bookmarks.

## Key Performance Indicators

| KPI | Value |
| --- | ---: |
| Total Revenue | $233,081 |
| Total Customers | 3,900 |
| Average Purchase Value | $59.76 |
| Subscription Rate | 27.0% |
| Subscribers | 1,053 |
| Non-Subscribers | 2,847 |
| Average Review Rating | 3.75 |

## Key Insights

- **Category performance:** Clothing generated $104,264, approximately 44.7% of total revenue, followed by Accessories at $74,200.
- **Customer loyalty:** Approximately 79.9% of customers belong to the Loyal segment, based on more than 10 previous purchases.
- **Subscription opportunity:** 73% of customers are not subscribed, while Loyal customers have a higher subscription rate than New and Returning customers.
- **Spending behavior:** Non-subscribers spend an average of $59.87, compared with $59.49 for subscribers. Subscription status alone does not indicate higher purchase value.
- **Revenue concentration:** The highest-spending 2,504 customers (64.21%) account for at least 80% of total revenue.
- **Demographics:** Young Adults have the highest average purchase value ($60.45), although spending differences across age groups are small.
- **Data limitation:** All recorded subscribers are male. This unusual distribution should be investigated before drawing broader demographic conclusions.

## Business Recommendations

- Test targeted subscription offers for high-value non-subscribers.
- Explore loyalty benefits and onboarding campaigns to encourage subscription adoption.
- Prioritize inventory planning for high-revenue categories using seasonal demand patterns.
- Investigate high-volume products with below-average ratings to identify potential quality or customer experience issues.
- Evaluate subscription campaigns using conversion and revenue metrics rather than assuming subscribers spend more.

These are proposed actions based on descriptive analysis, not experimentally validated business outcomes.

## My Contributions

Building on the original guided project, I extended the analysis through:

- Ten additional advanced SQL queries (Q11–Q20) covering revenue concentration, percentile-based customer analysis, product ranking, geographic benchmarking and seasonal performance.
- A redesigned Power BI dashboard with a consistent visual theme, expanded KPIs and additional analytical visualizations.
- Customer segmentation and subscription penetration analysis.
- Interactive filtering and bookmark-based reset functionality.

## Repository Structure

```text
Customer-Behavior-Analysis/
├── data/
│   └── customer_behavior_cleaned.csv
├── python/
│   └── Customer_Behavior_Analysis.ipynb
├── sql/
│   └── Customer_Behavior_SQL_Queries.sql
├── dashboard/
│   ├── Customer_Behavior_Dashboard.pbix
│   └── dashboard_preview.png
├── .gitignore
└── README.md
```

## Getting Started

1. Clone or download this repository.
2. Install Python dependencies:

   ```bash
   pip install pandas sqlalchemy mysql-connector-python jupyter
   ```

3. Create a MySQL database named `customer_behavior`.
4. Run the Jupyter Notebook to prepare and load the data into the `customer` table. Enter your own MySQL credentials when prompted. Alternatively, import the cleaned CSV into the table with appropriate data types.
5. Execute the SQL script using MySQL Workbench.
6. Open the `.pbix` file in Power BI Desktop. Configure your local MySQL connection and credentials before refreshing the data. Install the required MySQL connector if prompted.

## Project Reference

This project was developed using the [original Customer Behavior Analysis tutorial](https://youtu.be/5PrZvPeUw60) as a foundation and extended with additional SQL analysis and dashboard enhancements. Credit to the original creator for the guided workflow and dataset reference.

## Author

**Ayush Mankar** — Data Analyst | Python · SQL · Power BI · Excel

[GitHub](https://github.com/ayushmankar01) · [Portfolio](https://ayushportfolioweb.lovable.app)
