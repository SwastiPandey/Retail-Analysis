# Retail Sales Data Analysis Project

## Overview
This project involves analyzing a retail sales dataset using SQL and Python. The dataset was downloaded from Kaggle, processed using Pandas, and then loaded into SQL Server for querying and insights extraction. The goal was to derive business insights such as top-selling products, revenue trends, and profit growth using SQL queries.

## Data Processing Steps
1. **Dataset Acquisition**  
   - Downloaded the dataset using the Kaggle API.  
   - Extracted the content from the ZIP file.  

2. **Data Cleaning and Transformation (Python - Pandas)**  
   - Read the dataset into a Pandas DataFrame.  
   - Handled null values appropriately.  
   - Renamed column names: converted them to lowercase and replaced spaces with underscores.  
   - Derived new columns: `discount`, `sale_price`, and `profit`.  
   - Converted `order_date` from an object data type to a datetime format.  
   - Dropped unnecessary columns: `cost_price`, `list_price`, and `discount_percent`.  

3. **Data Loading into SQL Server**  
   - Loaded the cleaned dataset into SQL Server using the `REPLACE` option.  
   - Appended additional records using the `APPEND` option.  

## SQL Queries for Analysis
1. **Top 10 Highest Revenue-Generating Products**
   ```sql
   SELECT TOP 10 product_id, SUM(sale_price) AS sales 
   FROM df_orders 
   GROUP BY product_id 
   ORDER BY sales DESC;
   ```

2. **Top 5 Highest Selling Products in Each Region**
   ```sql
   WITH cte AS (
       SELECT region, product_id, SUM(sale_price) AS sales
       FROM df_orders
       GROUP BY region, product_id
   )
   SELECT * 
   FROM (
       SELECT *, ROW_NUMBER() OVER (PARTITION BY region ORDER BY sales DESC) AS rn 
       FROM cte
   ) ranked_data
   WHERE rn <= 5;
   ```

3. **Month-wise Sales Analysis**
   ```sql
   SELECT YEAR(order_date) AS year, MONTH(order_date) AS month, SUM(sale_price) AS total_sales
   FROM df_orders
   GROUP BY YEAR(order_date), MONTH(order_date)
   ORDER BY year, month;
   ```

4. **Sub-category with the Highest Profit Growth (2023 vs. 2022)**
   ```sql
   WITH yearly_profit AS (
       SELECT sub_category, YEAR(order_date) AS year, SUM(profit) AS total_profit
       FROM df_orders
       GROUP BY sub_category, YEAR(order_date)
   )
   SELECT sub_category, 
          (MAX(CASE WHEN year = 2023 THEN total_profit ELSE 0 END) - 
           MAX(CASE WHEN year = 2022 THEN total_profit ELSE 0 END)) AS profit_growth
   FROM yearly_profit
   GROUP BY sub_category
   ORDER BY profit_growth DESC
   LIMIT 1;
   ```

## Tools and Technologies Used
- **Python (Pandas)**: Data cleaning, preprocessing, and transformation.  
- **SQL Server**: Data storage and querying for insights.  
- **Kaggle API**: Dataset acquisition.  

## Insights and Learnings
- Successfully extracted, cleaned, and transformed a retail sales dataset using Python.  
- Leveraged SQL for advanced data analysis, including window functions and aggregate queries.  
- Identified key business trends such as revenue-driving products and seasonal sales patterns.  
- Improved query optimization techniques for handling large datasets efficiently.  

## Future Enhancements
- Automate data pipeline using Python scripts and SQL stored procedures.  
- Implement data visualization using Power BI or Matplotlib for better insights representation.  
- Extend analysis by integrating additional business KPIs.  
