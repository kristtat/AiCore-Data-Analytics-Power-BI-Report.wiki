Task description: Import the Data into Power BI

# Task 1

Create Azure Windows VM for Mac and Linux. Not completed, project completed on a Windows computer.

# Task 2

Loaded and Transformed the Orders table.

Imported orders_powerbi table containing information about each order, including the order and shipping dates, the customer, store and product IDs for associating with dimension tables, and the amount of each product ordered. 

Made following changes in Power Query Editor:
* delete the column named [Card Number] to ensure data privacy
`= Table.RemoveColumns(dbo_orders_powerbi,{"Card Number"})`
* used Split Column feature to separate the [Order Date] and [Shipping Date] columns into two distinct columns each: one for the date and another for the time
`= Table.RemoveColumns(dbo_orders_powerbi,{"Card Number"})`
* filtered out and removed any rows where the [Order Date] column has missing or null values to maintain data integrity
`= Table.SplitColumn(#"Removed Columns", "Order Date", Splitter.SplitTextByDelimiter(" ", QuoteStyle.Csv), {"Order Date.1", "Order Date.2"})`
* rename the columns in your dataset to align with Power BI naming conventions, ensuring consistency and clarity in your report
![image](https://github.com/user-attachments/assets/decd96b1-2dad-4abe-b82f-3ccf335fd753)


# Task 3

Imported and Transformed Products Dimension table.

Downloaded Products.csv file. The table contains information about each product sold by the company, including the product code, name, category, cost price, sale price, and weight.

Made following changes in Power Query Editor:
* removed duplicates on the product_code column to ensure each product code is unique
`= Table.Distinct(#"Changed Type", {"product_code"})`
* rename the columns in your dataset to match Power BI naming conventions, ensuring a consistent and clear presentation in your report

![image](https://github.com/user-attachments/assets/e2db8cb3-adb8-4ed3-9f7a-430fded4ab0a)


# Task 4

Imported and transformed Stores dimension table.

Imported Azure Blob Storage of Stores table. The Stores table contains information about each store, including the store code, store type, country, region, and address.

Encountered an issue where data was not showing properly. This was resolved by expanding table column:
![image](https://github.com/user-attachments/assets/58f41c0b-a5e2-4b5a-96fc-ef4ad3619877)

Renamed columns:
![image](https://github.com/user-attachments/assets/7d55545c-b3ce-44cb-b80c-1cadc504cdd3)

# Task 5

Imported and transformed Customers table.

Downloaded .zip file of three csv files of customers in separate regions, used Folder data connector to combine files. Navigated to folder, and selected Combine and Transform to import the data.

Made following changes in Power Query Editor:

* created a Full Name column by combining the [First Name] and [Last Name] columns

![image](https://github.com/user-attachments/assets/204debc7-acf0-4567-9893-cea2f64c3bef)

* deleted any obviously unused columns and renamed the remaining columns to align with Power BI naming conventions

![image](https://github.com/user-attachments/assets/4722ed4d-7b6f-47ec-b8f4-47aa2cddcea0)
