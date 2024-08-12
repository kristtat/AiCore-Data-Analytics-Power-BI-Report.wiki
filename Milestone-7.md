# Milestone 7: Create a Product Detail page.

## Task 1 
Added gauge visuals for current vs target quarterly orders, revenue and profit. 
Created metrics for current quarter, for quarterly target for each area and one for the gap.

Current quarter example
`Current Quarter Orders = 
CALCULATE(   
    [Total Orders],
    DATESINPERIOD(
        'Date'[Date], STARTOFQUARTER(LASTDATE('Date'[Date])), 1, QUARTER))`

Quarterly target example
`Target Orders = [Current Quarter Orders] * 1.10`

Gap example
`Orders Gap = [Current Quarter Orders] - [Target Orders]`

Changed titles and centred text.

Aligned gauges horizontally.



## Task 2 
Added filter state cards with rectangles as background.

Changed font size and removed background.

Created new measures for filtering by category and country:

`Category Selection = IF(ISFILTERED(Products[Category]), SELECTEDVALUE(Products[Category], "No Selection"), "No Selection")`

`Country Selection = IF(ISFILTERED(Stores[Country]), SELECTEDVALUE(Stores[Country],"No Selection")`

Done in preparation for inserting slicers.

![image](https://github.com/user-attachments/assets/066dff8f-65dc-4522-b4c4-b87e74808423)

## Task 3 
Added area chart of revenue by product category. X axis Dates[Start of Quarter], Y axis Total Revenue and Legend Products[Category].

Aligned with left side of middle gauge.

Removed X axis titles to save space - these are visible when hovering over the chart.

![image](https://github.com/user-attachments/assets/2d1ee146-2ddc-4943-9a66-0c4fea81ebc9)

## Task 4

Created top 10 table for products. Includes Product Description, Total Revenue, Total Customers, Total Orders, and Profit per Order.

Created new measure for Profit per Order.
`Profit per Order = 
DIVIDE(
    [Total Profit],
    [Total Orders],
    0
)`

Added data bars to total revenue.
Changed widths of categories to remove horizontal scroll bar.
Added title "Top 10 Products".

![image](https://github.com/user-attachments/assets/ff11cf1d-0e26-43f1-9c4e-1e60b37b7824)

## Task 5

Created scatter graph for quantity sold vs profit per item.

Created calculated column called [Profit per Item] in Products table:
`Profit per Item = Products[Sale Price] - Products[Cost Price]`

Added a new Scatter chart as below:
Values = Products[Description]
X-Axis = Products[Profit per Item]
Y-Axis = Orders[Total Quantity]
Legend = Products[Category]

![image](https://github.com/user-attachments/assets/7083257d-a82f-46ae-8f5d-d5b0a57285f2)





To Do:
* Milestone 7, task 1 and 2: These do not work currently.
* Milestone 7, task 3: Apply conditional formatting to the callout value (the number in the middle of the gauge), so that it shows as red if the target is not yet met, and black otherwise. You will need to use the gap measures for this. You may use different colours if it first better with your colour scheme.
* *ADD SCREENSHOT AT END*

