# Milestone 8

Task description: The regional managers have requested a report page that allows them to easily check on the stores under their control, allowing them to see which of the stores they are responsible for are the most profitable, as well as which are on track to reach their quarterly profit and revenue targets.

## Task 1

Added map visual. Did not have maps enabled, changed this.

Set style to Greyscale, set Show Labels to On. Set Auto-Zoom on, Zoom buttons off and Lasso button off.

Assigned Geography hierarchy to Location field, and ProfitYTD to the Bubble size field.

![image](https://github.com/user-attachments/assets/6c8d10ff-23c8-4159-b200-c56e5505406e)


## Task 2

Added slicer, set to Stores[Country], set the slicer style as Tile and settings to Multi-select with Ctrl/Cmd and Show "Select All".

![image](https://github.com/user-attachments/assets/7a870091-e7eb-4a1a-9422-11285a4dffa8)


## Task 3

Create a new page named Stores Drillthrough, set Page type to Drillthrough, set Drill through when to Used as category, set Drill through from to country region.

Created the below elements:
1. A table showing the top 5 products, with columns: Description, Profit YTD, Total Orders, Total Revenue. 

![image](https://github.com/user-attachments/assets/ad79b64f-a310-4cef-a4d3-847eace47e96)

2. A column chart showing Total Orders by product category for the store.

![image](https://github.com/user-attachments/assets/f6b585bd-c52d-4ca6-9a11-2b8a1c7a1fd2)

3. Gauges for Profit YTD against a profit target of 20% year-on-year growth vs. the same period in the previous year. The target should use the Target field, not the Maximum Value field, as the target will change as we move through the year.

Created Profit Goal and Revenue Goal, which are a 20% increase on the previous year's year-to-date profit or revenue at the current point in the year:

`Last Year Profit YTD = CALCULATE([Profit YTD], SAMEPERIODLASTYEAR('Date'[Date]))`
`Last Year Revenue YTD = CALCULATE([Revenue YTD], SAMEPERIODLASTYEAR('Date'[Date]))`
`Profit Goal = [Last Year Profit YTD] * 1.20`
`Revenue Goal = [Last Year Revenue YTD] * 1.20`

This was done to facilitate region managers checking on the progress of a given store. The drillthrough page summarises each store's performance.

4. A Card visual showing the currently selected store

![image](https://github.com/user-attachments/assets/878d9db3-74be-4f56-b02b-9cd9a586a697)

## Task 4

Created a custom tooltip page, copied over the profit gauge visual, and set the visual's tooltip to the custom tooltip page. This was done so that it is possible to see each store's year-to-date profit performance against the profit target by hovering the mouse over a store on the map. 

![image](https://github.com/user-attachments/assets/47eb22df-a004-4ff1-94be-721d25713f75)


![image](https://github.com/user-attachments/assets/71790b05-7b1f-471c-8f4b-fed54608b26c)


