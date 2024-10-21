## Task 3: Create a Date Model 
After importing and transforming all the tables,I created a date table which started from the earliest date in the Orders['Order Date'] column to the end of the year containg the latest date in the Orders['Shipping Date'] (pic 2). After this I created the following columns (Day of Week, Month Number (i.e. Jan = 1, Dec = 12 etc.), Month Name, Quarter, Year, Start of Year, Start of Quarter, Start of Month & Start of Week) in the Date Table. Futhermore, I also created relationships between the tables by clicking on the model view tab in the left pane and created the following relationships (Products[product_code] to Orders[product_code], Stores[store code] to Orders[Store Code], Customers[User UUID] to Orders[User ID], Date[date] to Orders[Order Date], Date[date] to Orders[Shipping Date] & Orders[Order Date] to Date[Date] (pic 3). Enursing that the last relationship is the active relationship and that all relationships are set at all-to-many. Within this Task I also created a measures table for the creation of key measures which include (Total Orders, Total Profit, Total Revenue, Total Customers, Total Quantity, Profit YTD & Revenue YTD). Finally, I created two hierarcies (Date & Geography) the date hierarchy consisted of Start of Year, Start of Quarter, Start of Month, Start of Week & Date and was created by right clicking on start of Year and selecting new hierarchy then draging the rest of the column onto the hierarchy. The Geography hierarchy was created in the same way but with World Region, Country & Country Region. I also created two new columns in the stores table one that creates a full country name for each row based on stores country code and another that creates a geographical name for the store based on the Stores[Country Region], and Stores[Country] columns.





## Picture 2 
A picture of the DateTable code 
![datetable code](https://github.com/user-attachments/assets/86ff3ba7-b75a-4bd4-92e8-ba2296dfd6b1)

## Picture 3 
A picture of a relationship between two tables 
![Relationships screenshot](https://github.com/user-attachments/assets/2f550194-4587-4c99-a6ff-61e66e3906cf)