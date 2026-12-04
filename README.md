## MAVEN TOY SALES
This project is to investigate the sales trends for Maven Toys, a chain of toy stores in Mexico. Downloaded dataset and followed the structure loosely to the guided project from Maven Analytics to practice a real world project given by an employer: 

https://app.mavenanalytics.io/guided-projects/331595bf-f741-4894-b9c6-1c047c33e8ad#projectBrief

------------------------------------------------------------------------------------------------------------------------------

## MY STEPS:
- Imported every table of data that we will need using geta Data > Text/CSV.
- Calendar came premade, however, I know that I could've created my own using the calendar creation template:
    Calendar =
    ADDCOLUMNS(
        CALENDAR(
            MIN(Sales[OrderDate]), //References the start of the table with the earliest date entry in our sales table
            MAX(Sales[OrderDate]) //References the last date in our sales table
        ),
        "Year", YEAR([Date]), //Extracts the year
        "Quarter", "Q" & QUARTER([Date]), //Creates the Quarter it belongs to, starting with name of column, adds Q to Q1, Q2.., and Quarter extracts the number.
        "Month Number", MONTH([Date]), //Returns month number, helps keep month sorting correct
        "Month", FORMAT([Date], "MMMM"), //Extracts the full month name
        "Year-Month", FORMAT([Date], "YYYY-MM"), //Combines year with month number
        "Day Name", FORMAT([Date], "DDDD"), //Name of the weekday
        // Optional columns 
        "Month Short", FORMAT([Date], "MMM"), //Abbreviated month name
        "Day", DAY([Date]), //Day number of the month
        "Weekday Number", WEEKDAY([Date], 2), //Number of the weekday
        "Week Number", WEEKNUM([Date], 2) //Number of the week in the year
    ) 
- Made sure to mark the calendar table as a date table, by going to data view and checking Mark as date table, and then checked Date column.
- Loaded each table first, then went into Power Query to transform and clean data.
- Looked at each table to familarize myself with the data and what it means and represents.
- Saw no data type issues in any of the tables.
- Column quality showed no errors or emptys in any column throughout each table.
- Column profile didn't suggest any issues, min and max all looked normal and didn't appear to have any outliers.
- Column distribution didn't have any duplicates for product id or name which suggests that there are no duplicates in the sales table. Date also appears once each date.
- Data appears to be ordered correctly, and does not need to be pivoted. Each column is distinct in values and not represented across multiple columns.
- I believe the data is clean and ready.
- Questions asked:
    How many transactions were recorded? - Changed column profile to include entire dataset and max sales id shows 829,262.
    How many stores does Maven Toys operate? - Column profile on entire dataset shows max 50 rows for store id in both sales and stores.
    What are the lowest and highest priced products? - COlumn profile on entire dataset shows min of 2.99 and max of 39.99 for product price in products.
- Asked to add calculated columns in the calendar table for ‘start of month’ and ‘start of week’. With calendar table highlighted and the date column selected, clicked Add  column at the top and then clicked date and chose start of month and start of week.
- Close & apply.

- Created relationships between tables:
    Sales is our fact table, and products, stores, and calendar are our dimension tables. 
    Product_id and Sales_id were already recognized as active relationships.
    Added an active relationship from calendar date to sales date.
- Asked to create a date hierarchy containing the ‘start of month’, ‘start of week’, and ‘date’ fields.
    Right clicked on Date in calendar and selected create hierachy. Then right clicked the other ones and added to hierachy.

- Asked to create calculated columns in the sales table to pull in ‘cost’ and ‘price’ from the products table, then use those fields to calculate revenue and profit for     each transaction: 
    Used RELATED() to reference the cost and price columns from the products table to fill in the columns in sales.
        Cost = RELATED(products[Product_Cost])
        Price = RELATED(products[Product_Price])
    Revenue = Revenue = sales[Units] * sales[Price] //Formatted to currency, with 2 decimal
    Profit = sales[Revenue] - sales[Cost] //Formatted to currency, with 2 decimal
- Asked to create measures to calculate the count of orders (‘total orders’), sum of revenue (‘total revenue’) and sum of profit (‘total profit’)
    Created a measures table: _measures = 
    dist_count_orders = DISTINCTCOUNT(sales[Sale_ID]) //Added a temporary card to report view to double check, got 829K. Checks out, as our max number earlier was 829,262.
    total_revenue = SUM(sales[Revenue]) // Added card, formatted to 2 decimals. Got $14.44M
    total_profit = SUM(sales[Profit]) // Added card, formatted to 2 decimals. Got $6.17M
BONUS: Define new measures to calculate total revenue and profit without referencing the calculated columns in the sales table:
    sumx_revenue = SUMX(sales, sales[Units] * sales[Price]) //Added new card to compare and make sure my measure was correct
    sumx_profit = SUMX(sales, sales[Revenue] - sales[Cost]) //Added new card to compare and make sure my measure was correct
    //Calculated columns add a new column and performs it's formula for each row and adds the data to that column. SUMX is used to perform that same formula but to get you the entire sum total of that column without needing to save answer to each equation for each row. It still performs the math on each row and then adds it all up at once to get the same result as summing the entire column would have.
    //Removed those, chose to keep my columns.

- Asked to add KPI cards for ‘total orders’, ‘total revenue’ and ‘total profit’ for the current month, along with monthly trends for each metric.
    KPI's added with my measures in the value and start of month in the axis. Power Bi makes sure the number represents the latest months data.
    Used a table to make sure it was correctly showing latest month.
- Asked to add a slicer to filter the report page by store location
    Slicer with store location. Kept it as checkbox
- Asked to add a bar chart showing ‘total orders’ by product category, and a line chart showing ‘total revenue’ with the date hierarchy on the x-axis
    Bar Chart: Total count measure by product category
    Line Chart: Total revenue measure by date hierachy

Final Question:
- What was the total revenue for Arts & Crafts products in February 2023? $187,713.10

------------------------------------------------------------------------------------------------------------------------------

## My additional further analysis:
Steps I chose to take on my own to practice further investigating the data.

- Added a new product category page to inspect sales trends by categories
- Added drill through to allow drilling into the new page when right clicking on our bar chart in overview
- Added a bar chart to see total revenue of each product in that category, as well as a line chart with the date hierachy and the products on the legend to see a complete overview of the categories sales at once with each product, allowing a further deep dive into each product individually when selecting the bar chart.
- Added a dynamic title that changes based on the category selected.
- Hid the category overview page so it can only be accessed with drill through features.
- Added a drill button and text box by the overview bar chart to let the user know they can drill through by category. Removed the default button in the top left corner.
- Changed theme color to something closer to what I wanted for a toy report
- Updated text box with Upper(). Liked the capitalization better.
- Went to data view, stores, changed data category for store_city to city.
- Added a few more visual touches to the graphics
- Added a pie chart, bar chart, table and filter for store locations to inspect contribution by region. 
- Edited interactions with the filter to not change the pie chart.
- Added date to the KPIs so you can see what month is being reflected.

------------------------------------------------------------------------------------------------------------------------------

## Updates:

12/4:
- Fixed my profit formula to include quantity - Profit = sales[Revenue] - (sales[Cost] * sales[Units])
- Fixed a couple more visuals themes on overview
- Changed store name to location bar chart and edited interactions with table so when a city is selected the bar chart shows total revenue from the stores in that city.
- Edited filters so the revenue percentage doesn't change


