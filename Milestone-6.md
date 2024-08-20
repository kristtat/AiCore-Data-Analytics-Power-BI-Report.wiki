Task description: Build the Executive Summary Page

# Task 1

Created three cards for Total Revenue, Total Orders and Total Profit measures. Changed the decimal settings to ensure no more than 2 decimal places in for the revenue and profit cards, and only 1 decimal place for the Total Orders.

![image](https://github.com/user-attachments/assets/fa52f001-4900-441c-8753-3fa256866cf8)


# Task 2

Added revenue trending line chart with X-axis as Date Hierarchy (only Start of Year, Start of Quarter and Start of Month and Y-axis as Total Revenue.

![image](https://github.com/user-attachments/assets/19b73a3f-a6b2-4e19-87af-08123134445e)


# Task 3

Added a two donut charts, showing Total Revenue broken down by Store[Country] and Store[Store Type] respectively. Unselected blank as option for Store[Country].

![image](https://github.com/user-attachments/assets/62e1e344-e8de-4bc6-938a-678e971138c0)


# Task 4

Added a bar chart showing number of orders by product category.

![image](https://github.com/user-attachments/assets/ad5d1be2-da8d-49e3-86db-b1b5f5cc4cce)

# Task 5

Created KPIs for Quarterly Revenue, Orders and Profit. 
First created the below measures:

Previous Quarter Profit + Target

`Previous Quarter Profit = CALCULATE([Total Profit], PREVIOUSQUARTER('Date'[Date]))`

`Target Profit = [Previous Quarter Profit] * 1.05`

Previous Quarter Revenue + Target

`Previous Quarter Revenue = CALCULATE([Total Revenue], PREVIOUSQUARTER('Date'[Date]))`

`Target Revenue = [Previous Quarter Revenue] * 1.05`

Previous Quarter Orders

`Previous Quarter Orders = CALCULATE(SUM(Orders[Product Quantity]), PREVIOUSQUARTER('Date'[Date]))`

`Target Orders = [Previous Quarter Orders] * 1.05`


Added new KPIs for the above. Set trend axis 'On' and set the below:

The Value:Total Revenue/Profit/Orders
The Trend Axis: Start of Quarter
The Target: Target Revenue/Profit/Orders
Direction : High is Good
Bad Colour : red
Transparency : 15%
Callout Value:1 decimal place


![image](https://github.com/user-attachments/assets/2838b8a3-2bb1-44f6-8b93-e5b1fea09671)
