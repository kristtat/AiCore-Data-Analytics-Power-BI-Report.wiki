Task description: Create the Data Model

# Task 1

Created a date table.
`Date = 
CALENDAR(
    DATE(YEAR(MIN(Orders[Order Date])), 1, 1),
    DATE(YEAR(MAX(Orders[Shipping Date])), 12, 31)
)`

Added all relevant date elements such as day of week, year and start of quarter using Power BI DAX formulas.

![image](https://github.com/user-attachments/assets/e80e2d5e-2260-41eb-b1d9-410c0e222f0c)


# Task 2

Built a star schema model as below:

Products[product_code] to Orders[product_code]
Stores[store code] to Orders[Store Code]
Customers[User UUID] to Orders[User ID]
Date[date] to Orders[Order Date]
Date[date] to Orders[Shipping Date]

Marked relationship between Orders[Order Date] and Date[date] as the active relationship, and made all relationships one-to-many, with a single filter direction flowing from the dimension table side to the fact table side.

![image](https://github.com/user-attachments/assets/4ed60f92-a4c9-4f61-8b9c-f1e76e945524)


# Task 3

Created Measures table to contain all relevant measures.

# Task 4

Created initial measures such as Total Orders, Total Revenue, and Total Quantity with DAX formulas. These measures will be used later in the report.

Total number of orders:
`Total Orders = COUNTROWS(Orders)`

Total revenue, i.e. sale price and product quantity multiplied and each row summed together:
`Total Revenue = SUMX(Orders, Orders[Product Quantity] * RELATED(Products[Sale Price]))`

Total profit, i.e. subtract cost price from sale price, multiply this by product quantity and then sum each row together.

Used RELATED for the below as the function iterates through the Product and Orders tables which are related and the function did not work without it.

`Total Profit = SUMX(Orders, (RELATED(Products[Sale Price]) - RELATED(Products[Cost Price])) * Orders[Product Quantity])`

Total number of customers:

Used DISTINCTCOUNT rather than COUNTROWS as this measure needed to work with filtering of Orders table. 

`Total Customers = DISTINCTCOUNT(Orders[User ID])`

Total quantity of products sold:

`Total Quantity = SUM(Orders[Product Quantity])`

Profit YTD, i.e. profit made in the current Year to Date:

`Profit YTD = TOTALYTD([Total Profit], 'Date'[Date])`

Revenue YTD, i.e. revenue made in the current Year to Date:

`Revenue YTD = TOTALYTD([Total Revenue], 'Date'[Date])`



# Task 5

Created date and geography hierarchies to enable drilling down into data and to perform granular analysis within the report. This was achieved through a combination of calculated columns and ordering different elements into a hierarchical structure.

Dates hierarchy:
Created to enable drilling down of line charts later on in project.

![image](https://github.com/user-attachments/assets/c7dd66a8-b043-4aff-bdfb-d325b944861e)


Geography hierarchy:
Created to enable filtering data by different geographical elements.

Created new calculated column with full name for the country on each row based on country code:
`Country = SWITCH(
    Stores[Country Code],
    "GB", "United Kingdom",
    "US", "United States",
    "DE", "Germany",
    "Unknown" 
)`

Created a Geography column (to ensure mapping accurate) with country region and country:
`Geography = Stores[Country Region] & ", " & Stores[Country]`

Changed data categories as below:

World Region : Continent
Country : Country
Country Region : State or Province

Example: 
![image](https://github.com/user-attachments/assets/7589b08a-fa22-4b2b-b066-3a4d4b24317e)

Created Geography hierarchy:

![image](https://github.com/user-attachments/assets/e0514096-0296-4555-af8f-b935f5f7b94e)
