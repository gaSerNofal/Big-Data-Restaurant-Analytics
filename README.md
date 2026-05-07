# Restaurant Big Data Analytics Platform

## Project Overview

This project is an end-to-end Big Data Analytics solution built for a restaurant business using Databricks, Apache Spark SQL, Delta Lake, and Power BI.

The platform transforms raw restaurant transaction data into a scalable analytics environment that supports business intelligence, operational monitoring, customer behavior analysis, and sales optimization.

The project follows modern Data Engineering and Analytics best practices using the Medallion Architecture (Bronze, Silver, Gold).

---

# Business Problem

Restaurant management teams often struggle with:

- Understanding customer behavior
- Identifying top-performing products
- Monitoring branch performance
- Measuring discount effectiveness
- Detecting peak operational hours
- Analyzing revenue trends
- Tracking customer satisfaction

Without a centralized analytics platform, decision-making becomes slow and inefficient.

---

# Business Objectives

The project aims to:

- Build a centralized analytics platform
- Improve business decision-making using data
- Monitor restaurant sales and operations
- Analyze customer purchasing behavior
- Measure branch and product performance
- Detect peak sales periods
- Evaluate discount impact on revenue

---

# Databricks Notebook

- [Notebook link](https://dbc-783a3802-e8ce.cloud.databricks.com/editor/notebooks/4148639926117857?o=7474657267051693)

# Technology Stack

| Technology       | Purpose                         |
| ---------------- | ------------------------------- |
| Databricks       | Big Data Processing Platform    |
| Apache Spark SQL | Data Transformation & Analytics |
| Delta Lake       | Storage Layer                   |
| Power BI         | Data Visualization              |
| GitHub           | Version Control                 |
| CSV / JSON       | Data Sources                    |

---

# Dataset Description

The dataset contains restaurant transactional data.

## Main Columns

| Column         | Description                   |
| -------------- | ----------------------------- |
| order_id       | Unique order identifier       |
| order_date     | Order date                    |
| hour           | Order hour                    |
| category       | Product category              |
| item_name      | Product name                  |
| price          | Product price                 |
| quantity       | Ordered quantity              |
| discount       | Discount amount               |
| total_amount   | Original total amount         |
| branch         | Restaurant branch             |
| payment_method | Payment type                  |
| order_type     | Dine-in / Delivery / Takeaway |
| customer_id    | Customer identifier           |
| rating         | Customer rating               |
| is_weekend     | Weekend indicator             |

---

# Project Architecture

The project follows the Medallion Architecture:

```text
Raw Files (CSV / JSON)
        ↓
Bronze Layer
        ↓
Silver Layer
        ↓
Gold Layer
        ↓
Power BI Dashboards
```

---

# Data Engineering Workflow

## 1. Data Ingestion (Bronze Layer)

Raw CSV and JSON files were loaded into Databricks without modifications.

### Tasks

- Load CSV files
- Load JSON files
- Store raw tables in Delta format

### Example

```sql
CREATE TABLE bronze_restaurant
USING CSV
OPTIONS (
  path '/FileStore/restaurant.csv',
  header 'true',
  inferSchema 'true'
);
```

---

# 2. Data Cleaning & Transformation (Silver Layer)

The Silver layer standardizes and cleans the data.

## Cleaning Operations

- Handle missing values
- Remove duplicates
- Standardize schemas
- Convert data types
- Create calculated metrics

## Feature Engineering

New columns were created:

| Column     | Formula            |
| ---------- | ------------------ |
| revenue    | price \* quantity  |
| net_amount | revenue - discount |

### Example

```sql
CREATE OR REPLACE TABLE silver_restaurant AS
SELECT *,
       (price * quantity) AS revenue,
       ((price * quantity) - discount) AS net_amount
FROM bronze_restaurant;
```

---

# Data Modeling Approach

Instead of splitting the data into fact and dimension tables, the project uses a centralized analytics table for faster dashboard development and simplified DirectQuery integration with Power BI.

A separate Date Table was created in Power BI using DAX to support:

- Time Intelligence
- Year-over-Year Analysis
- Monthly Trends
- Weekend vs Weekday Analysis
- Drill-down Capabilities

---

# Databricks Optimization

## Delta Optimization

```sql
OPTIMIZE silver_restaurant;
```

---

## Z-Ordering

```sql
OPTIMIZE silver_restaurant
ZORDER BY (item_name, customer_id);
```

---

# Power BI Integration

The transformed table from Databricks was connected to Power BI using DirectQuery.

A dedicated Date Table was created using DAX for time-based analytics and relationships.

---

# Power BI Data Model

The data model in Power BI consists of three components:

- **gold_restaurant** — the main fact table containing all transactional fields (branch, category, customer_id, discount, hour, is_weekend, item_name, net_amount, order_date, order_id, order_type, payment_method, price, quantity, rating, revenue, total_amount)
- **Date** — a calculated date dimension table created with DAX, containing fields such as Date, DateAsInteger, DayOfWeek, DayOfWeekNumber, DayOfWeekShort, MonthNameLong, MonthNameShort, Monthnumber, Quarter, Year, YearMonthnumber, YearMonthShort, YearQuarter
- **\_Dax Measures** — a dedicated measures table containing all KPI calculations: Avg Order Value, Avg Rating, No of Branches, No of Customers, Total Orders, Total Quantity, Total Revenue

![Power BI Data Model](screenshots/img_model.png)

---

# Dashboard Design

All dashboards share a consistent set of top-level KPIs:

| KPI             | Value  |
| --------------- | ------ |
| Total Revenue   | 3.06bn |
| Total Orders    | 11M    |
| No of Branches  | 6      |
| Avg Rating      | 3.70   |
| Avg Order Value | 276    |

Each dashboard supports filtering by **Branch** and **Year** (2020–2025).

---

## 1. Overview Dashboard

The executive-level summary dashboard provides a high-level view of overall business performance.

![Overview Dashboard](screenshots/img_overview.png)

### Key Visuals

- **Revenue Trend (2020–2025):** Revenue fluctuated between ~509M and ~512M per year, with a noticeable dip in 2022 (509.3M) and a peak in 2024 (511.2M), followed by a slight decline in 2025 (509.1M).
- **Revenue by Branch:** Cairo branch leads with 1.07bn, followed by Giza and Alexandria (0.61bn each), while Aswan is the lowest at 0.15bn.
- **Top 5 Products:** Kebab is the top revenue product at 0.53bn, followed by Roast Chicken (0.34bn) and Kofta (0.32bn).
- **Revenue by Order Type:** Dine-in accounts for 39.99%, Takeaway 30.03%, and Delivery 29.99% — nearly equal distribution across order types.

---

## 2. Sales Analysis Dashboard

An in-depth view of sales performance by category, item, and time.

![Sales Analysis Dashboard](screenshots/img_sales.png)

### Key Visuals

- **Revenue Trend:** Mirrors the overview trend (509M–512M range across years).
- **Revenue by Category:** Beverages (مشويات) lead at 1.07bn, followed by Grills (طواجن) at 0.85bn, Seafood (محاشي) at 0.57bn, Appetizers (مقبلات) at 0.36bn, and Drinks (مشروبات) at 0.21bn.
- **Top 8 Revenue by Items:** Kebab (0.53bn), Roast Chicken (0.34bn), Kofta (0.32bn), Mulukhiyah Chicken (0.26bn), Okra Chicken (0.26bn), Stuffed Grape Leaves (0.23bn), Stuffed Zucchini (0.23bn), Shawarma (0.21bn).
- **Top 8 Quantity Sold:** Mango Juice leads at 4.3M units, followed by Feteer and Kebab at 3.6M each, with other items ranging between 2.1M–2.8M.

---

## 3. Customer Insights Dashboard

Analysis of customer behavior, order patterns, and satisfaction scores.

![Customer Insights Dashboard](screenshots/img_customer.png)

### Key Visuals

- **Customer Table:** Shows 12 tracked customers with per-customer metrics including Total Revenue, Avg Rating, Total Orders, Avg Order Value, and Total Quantity. Total aggregates: 3,062,420,493 revenue, 3.70 avg rating, 11,110,000 orders, 276 avg order value, 35,614,410 total quantity.
- **No of Customers per Branch:** Cairo, Alexandria, and Giza each have approximately 200K customers; Tanta and Mansoura ~199K; Aswan 188K.
- **Customers Review:** Rating distribution: rating 4 has the highest count (199,996), rating 3 follows (199,763), rating 5 at 160,747, rating 2 at 63,129, and rating 1 at only 254 — indicating generally positive customer satisfaction.
- **No of Customers by Order Type:** Evenly distributed at 33.33% each across Delivery, Takeaway, and Dine-in.

---

## 4. Branch Performance Dashboard

Comparison of all 6 branches across revenue, orders, ratings, and product categories.

![Branch Performance Dashboard](screenshots/img_branch.png)

### Key Visuals

- **Orders by Branch:** Cairo dominates with 3.9M orders, followed by Giza and Alexandria (2.2M each), Mansoura and Tanta (1.1M each), and Aswan (0.6M).
- **Revenue by Branch:** Cairo 1.07bn → Giza & Alexandria 0.61bn each → Mansoura & Tanta 0.31bn each → Aswan 0.15bn.
- **Avg Rating by Branch:** Cairo leads with 4.0, Alexandria 3.8, Giza 3.6, Mansoura 3.4, Tanta 3.3, Aswan 3.1.
- **Branch vs Category:** Each branch shows a consistent mix of product categories (Grills, Seafood, Beverages, Drinks, Appetizers), with the same proportional breakdown across all branches.

---

## 5. Time Analysis Dashboard

Analysis of sales patterns by hour, day of week, and weekday vs weekend.

![Time Analysis Dashboard](screenshots/img_time.png)

### Key Visuals

- **Sales by Hour:** Revenue is fairly flat from hour 10–24, ranging between 175M–244M, with the highest values (~243M–244M) occurring during midday to early evening hours (12–20).
- **Peak Hours vs Orders:** Order counts fluctuate between 791.9K–795.1K across hours 10–24, with the peak at approximately hour 17–18 (795.1K orders).
- **Sales Heatmap (by Day):** Saturday (288.12M) and Sunday (288.07M) are the highest revenue days, confirming the weekend sales surge. Friday (287.47M) is close. Weekdays (Mon–Wed–Tue) are lower at approximately 211M–212M.
- **Weekend vs Weekday Split:** Near-equal: weekday (1) accounts for 50.51% and weekend (0) for 49.49% of total sales.

---

# Business Insights

The project generated multiple insights:

- Top-selling products are not always the most profitable
- Some branches achieve high ratings but lower sales (e.g., Cairo has the highest rating and highest sales, but Aswan has the lowest on both)
- Weekend sales significantly increase — Saturday and Sunday generate ~288M each vs ~211M on weekdays
- Peak operational hours occur between 12:00–20:00
- Delivery, Dine-in, and Takeaway orders are nearly equally distributed (~33% each)
- Customer satisfaction is skewed positive — ratings 3 and 4 dominate with very few rating 1s (only 254 out of 11M+ orders)
- Cairo branch drives a disproportionate share of revenue (35% of total) and orders (3.9M out of 11M)

---

# Example SQL Analysis Queries

## Total Revenue

```sql
SELECT SUM(net_amount) AS total_revenue
FROM silver_restaurant;
```

---

## Top Products

```sql
SELECT item_name,
       SUM(net_amount) AS revenue
FROM silver_restaurant
GROUP BY item_name
ORDER BY revenue DESC
LIMIT 10;
```

---

## Peak Hours

```sql
SELECT hour,
       COUNT(*) AS total_orders
FROM silver_restaurant
GROUP BY hour
ORDER BY total_orders DESC;
```

---

# Challenges Faced

## Large Dataset Processing

Working with multiple CSV and JSON files introduced challenges related to:

- Data consistency
- Schema standardization
- Query optimization
- DirectQuery performance

## Solution

- Used Databricks for scalable processing
- Applied Delta Optimization
- Reduced unnecessary transformations
- Optimized SQL queries
- Created calculated metrics during transformation phase

---

# Future Improvements

Possible future enhancements include:

- Real-time streaming analytics
- Machine learning sales forecasting
- Customer segmentation (RFM Analysis)
- Recommendation systems
- Fraud detection
- Inventory optimization

---

# Repository Structure

```text
restaurant-bigdata-analytics/
│
├── notebooks/
│   ├── 01_bronze_layer.sql
│   ├── 02_silver_layer.sql
│   ├── 03_analysis_queries.sql
│
├── dashboards/
│   ├── Restaurant Report.pbix
│
├── screenshots/
│   ├── img_model.png
│   ├── img_overview.png
│   ├── img_sales.png
│   ├── img_customer.png
│   ├── img_branch.png
│   ├── img_time.png
│
├── README.md
│
└── data/
```

---

# Key Skills Demonstrated

- Big Data Analytics
- Apache Spark SQL
- Databricks
- ETL Pipelines
- Delta Lake
- Power BI
- Business Intelligence
- Data Visualization
- SQL Optimization
- Data Cleaning & Transformation
- Dashboard Design

---

# Conclusion

This project demonstrates the complete lifecycle of a Big Data Analytics solution starting from raw data ingestion to business intelligence dashboards.

The platform provides scalable analytics capabilities for restaurant businesses while following modern industry standards in data engineering and analytics architecture.

The Power BI report consists of 5 interactive dashboards (Overview, Sales Analysis, Customer Insights, Branch Performance, Time Analysis) covering 6 branches across Egypt, 11M+ orders, and 3.06bn in total revenue — all filterable by branch and year (2020–2025).

# Big-Data-Restaurant-Analytics
