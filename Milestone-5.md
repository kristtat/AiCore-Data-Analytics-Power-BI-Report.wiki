Task description: Build the Customer Detail page

# Task 1

Created headline card visuals. Created two rectangle backgrounds, on top of which added card visuals. 
Total Customers, renamed to Unique Customers, card:
![image](https://github.com/user-attachments/assets/5b3d5274-e3f5-4619-aa23-e6eef6e45434)


Created new measure for Revenue per Customer (Total revenue/total customers):
`Revenue per Customer = DIVIDE([Total Revenue] , [Total Customers], 0)`

Revenue per Customer card:
![image](https://github.com/user-attachments/assets/37a756c9-ab4e-4cad-9239-e214a7247248)

# Task 2
Created summary charts.

Donut Chart visual showing the total customers for each country, using the Users[Country] column to filter the [Total Customers] measure:
![image](https://github.com/user-attachments/assets/968fec09-fee3-40d8-ac8c-a37fd8b631bb)

Donut Chart visual showing the number of customers who purchased each product category, using the Products[Category] column to filter the [Total Customers] measure:
![image](https://github.com/user-attachments/assets/f08371cf-6f1f-4d09-8052-29a5f3a5ca54)


# Task 3

Created line chart showing [Total Customers] on the Y axis, and the Date Hierarchy on the X axis. Allowed drill down to the month level, but not to weeks or individual dates.

![image](https://github.com/user-attachments/assets/ba90c18a-19fa-4fdb-b62c-4f6206a855e1)

NB task asks to add a trend line, and a forecast for the next 10 periods with a 95% confidence interval. Task not completed as these options are not available:
![image](https://github.com/user-attachments/assets/1d05aa43-7587-44c0-bec3-425de9c08231)


# Task 4

Created Top 20 Customers table filtered by revenue and displays each customer's full name, revenue, and number of orders. Added data bars for revenue values:

![image](https://github.com/user-attachments/assets/242758f8-0d96-4379-ae97-72cf5793c048)

# Task 5

Created the Top Customer cards visualising the top customer's name, the number of orders made and total revenue generated:


# Task 6

Added a date slicer to allow users to filter the page by year, using the between slicer style.

![image](https://github.com/user-attachments/assets/88d985f7-4194-4057-b0f6-423564cab3e5)
