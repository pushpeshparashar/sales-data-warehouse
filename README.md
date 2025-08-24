# Sales Data Warehouse Project

## 📌 Overview
This project demonstrates how to build a **Data Warehouse** for sales data using a **Star Schema** design.  
The pipeline extracts raw sales data, transforms it, and loads it into fact and dimension tables for analytics.  

## 🏗️ Tech Stack
- Python (Pandas, SQLAlchemy)
- SQL (Star Schema, Analytics Queries)
- PostgreSQL / Snowflake / Redshift / BigQuery
- Apache Airflow (for ETL orchestration)
- Tableau / Power BI (for dashboards)

## 📊 Schema Design
Star schema with:
- **Fact Table:** `fact_sales`
- **Dimension Tables:** `dim_customer`, `dim_product`, `dim_date`

![Schema](screenshots/schema.png)

## 🚀 Features
- ETL pipeline for sales data
- Star schema design for analytics
- SQL queries for business insights
- Dashboard for visualization

## ⚡ Example SQL Queries
### Total Sales by Month
```sql
SELECT d.year, d.month, SUM(f.total_amount) AS monthly_sales
FROM fact_sales f
JOIN dim_date d ON f.date_id = d.date_id
GROUP BY d.year, d.month
ORDER BY d.year, d.month;
