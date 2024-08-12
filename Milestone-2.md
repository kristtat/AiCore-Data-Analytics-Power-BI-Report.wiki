Milestone 2: Created Data Model
Created Date table: Date = CALENDAR( DATE(YEAR(MIN(Orders[Order Date])), 1, 1), DATE(YEAR(MAX(Orders[Shipping Date])), 12, 31) )
Added all relevant date elements such as day of week, year and start of quarter using Power BI DAX formulas.
Created relationships between the tables to form a star schema.
Created Measures table to contain all relevant measures.
Created initial measures such as Total Orders, Total Revenue, and Total Quantity with DAX formulas. These measures will be used later in the report.
Created date and geography hierarchies through a combination of calculated columns and ordering different elements into a hierarchical structure.