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



To Do:
* Milestone 7, task 1 and 2: These do not work currently.
* Milestone 7, task 3: Apply conditional formatting to the callout value (the number in the middle of the gauge), so that it shows as red if the target is not yet met, and black otherwise. You will need to use the gap measures for this. You may use different colours if it first better with your colour scheme.
* *ADD SCREENSHOT AT END*

