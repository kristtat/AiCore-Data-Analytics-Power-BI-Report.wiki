## Task description

Create Metrics for Users Outside the Company Using SQL

### Task 1

Connected to PostgreSQL server hosted on Azure, to run below queries on VSCode.

### Task 2

Checked table and column names through printing a list of tables and columns in each table and saved these into csv files.

### Task 3

Wrote SQL queries to answer the following questions, saved each as both a csv file and a SQL file. 

#### Q1. How many staff are there in all of the UK stores?

Tried to save query but only saved results, learned that I have to highlight the query in order for this to work.
Learned that as the "staff numbers" column has a space that this has to be in citation marks for the query to execute. 

`SELECT SUM("staff numbers")
FROM dim_stores
WHERE country_code = 'GB';`

#### Q2. Which month in 2022 has had the highest revenue?

Tried to use EXTRACT() initially but could not get this to work and ended up using TO_CHAR().
Tried to use TO_CHAR("Order Date"::DATE, 'YYYY') AS year, and reference this in WHERE clause but this caused an error due to the order of processing of queries.

`SELECT 
    TO_CHAR("Order Date"::DATE, 'YYYY-MM') AS top_revenue_month,
    SUM(sale_price * "Product Quantity") AS total_revenue
FROM 
    orders_powerbi
INNER JOIN 
    dim_products ON orders_powerbi.product_code = dim_products.product_code
WHERE 
    TO_CHAR("Order Date"::DATE, 'YYYY') = '2022'
GROUP BY 
    top_revenue_month
ORDER BY 
    total_revenue DESC
LIMIT 
    1;`

#### Q3. Which German store type had the highest revenue for 2022?

Checked Germany country code which was 'DE'. Initially used double quotes and the query did not run - changed to single quotes.

`SELECT 
    dim_stores.store_type AS top_store_type,
    SUM(sale_price * "Product Quantity") AS total_revenue
FROM 
    orders_powerbi
INNER JOIN 
    dim_products ON orders_powerbi.product_code = dim_products.product_code
INNER JOIN 
    dim_stores ON orders_powerbi."Store Code" = dim_stores."store code"
WHERE 
    TO_CHAR("Order Date"::DATE, 'YYYY') = '2022'
    AND dim_stores.country_code = 'DE'
GROUP BY 
    dim_stores.store_type
ORDER BY 
    total_revenue DESC
LIMIT 
    1;`

#### Q4. Create a view where the rows are the store types and the columns are the total sales, percentage of total sales and the count of orders

Added DROP VIEW IF EXISTS and SELECT * FROM to enable me to see and fix issues with the view.
No order_id column identified in orders_powerbi table, used USER_ID instead

Looked up how to find percentage of total sales:
`SUM(sale_price * "Product Quantity") * 100.0 / NULLIF(SUM(SUM(sale_price * "Product Quantity")) OVER (), 0) AS percentage_of_total_sales,`

SUM(sale_price * "Product Quantity") * 100.0 calculates total sales through summing up each row for the current group (store_type).
*100.0 converts to percentages.
NULLIF(..., 0) returns null if dividing by 0.
SUM OVER calculates the total sales across the entire dataset without partitioning or grouping (current group's total sales divided by this number to get percentage).

Added an ORDER BY to make clear the order of which types of stores had the highest sales by percentage.

DROP VIEW IF EXISTS sales_summary_by_store;

`CREATE VIEW sales_summary_by_store AS`
`SELECT `
    `dim_stores.store_type,`
    `SUM(sale_price * "Product Quantity") AS total_sales,`
    `SUM(sale_price * "Product Quantity") * `
    `100.0 / NULLIF(SUM(SUM(sale_price * "Product Quantity")) OVER (), 0) `
    `AS percentage_of_total_sales,`
    `COUNT("User ID") as count_of_orders`

`FROM orders_powerbi`

`INNER JOIN `
    `dim_products ON orders_powerbi.product_code = dim_products.product_code`
`INNER JOIN`
    `dim_stores ON orders_powerbi."Store Code" = dim_stores."store code"`

`GROUP BY`
    `dim_stores.store_type`
`ORDER BY `
    `percentage_of_total_sales DESC;`

`SELECT * FROM sales_summary_by_store;`

#### Q5. Which product category generated the most profit for the "Wiltshire, UK" region in 2021?

Changing search from 'UK' to 'GB' was the simplest solution as this the country code for UK.

`SELECT 
    CONCAT(country_region, ', ', country_code) AS merged_region,
    dim_products.category AS top_category,
    SUM(sale_price * "Product Quantity") AS total_profit
FROM 
    orders_powerbi
INNER JOIN 
    dim_products ON orders_powerbi.product_code = dim_products.product_code
INNER JOIN 
    dim_stores ON orders_powerbi."Store Code" = dim_stores."store code"
WHERE 
    TO_CHAR("Order Date"::DATE, 'YYYY') = '2021'
    AND CONCAT(country_region, ', ', country_code) = 'Wiltshire, GB'
GROUP BY 
    top_category,
    merged_region
ORDER BY 
    total_profit DESC
LIMIT 
    1;`