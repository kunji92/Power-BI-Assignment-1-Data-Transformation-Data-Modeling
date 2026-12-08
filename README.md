# Power-BI-Assignment-1-Data-Transformation-Data-Modeling
1. Import Data

Open Power BI Desktop and select Home > Get data > Text/CSV.
Load List of Orders.csv and click Transform Data (instead of Load) to open the Power Query Editor.
Inside Power Query Editor, import the remaining two datasets via Home > New Source > Text/CSV:

Order Details.csv

Sales target.csv

2. Data Transformation

A. Restrict List of Orders to the First 500 Rows

List of Orders.csv includes 60 trailing empty rows at the bottom of the file.
Select the List of Orders query.
Go to Home > Keep Rows > Keep Top Rows.
Enter 500 and click OK.

B. Set Order Date to Date Data Type

Because Order Date is stored as DD-MM-YYYY (for example, 01-04-2018), changing the type directly on a US-locale system can raise errors or swap days and months.
Right-click the Order Date column header > Change Type > Using Locale...
Set Data Type to Date and Locale to English (India) then click OK.

C. Convert Amount and Target to Fixed Decimal Number

In Order Details, click the data type icon next to Amount and choose Fixed decimal number.
In Sales target, click the data type icon next to Target and choose Fixed decimal number.

D. Format CustomerName in Proper Case

In List of Orders, select the CustomerName column.
Go to Transform > Format > Capitalize Each Word.

E. Merge State and City into Location (City, State)

Select  State and City and Merge column into Location 
In List of Orders, select City first, then hold Ctrl and select State (selection order sets the output order).
Go to Add Column > Merge Columns.
Set Separator to Custom, enter ,  (comma + space), name the column Location, and click OK.

F. Create Custom Column Profit Margin

In Order Details, go to Add Column > Custom Column.
Name the column Profit Margin and enter:
[Profit] / [Amount]* 100
Click OK and set the column data with a Decimal Number type.

G. Create Conditional Column Profit Status

In Order Details, go to Add Column > Conditional Column.
Name the column Profit Status and define the rules:
If Profit is less than 0 → Loss
Else If Profit equals 0 → Break-Even
Else → Profit
Click OK. 

3. Merging Data (Joins)

Use Merge Queries as New so List of Orders and Order Details stay intact for the Data Model.
Select List of Orders, then go to Home > Merge Queries (dropdown) > Merge Queries as New.
Select Order ID in List of Orders (top) and Order ID in Order Details (bottom).
Set Join Kind to Left Outer and click OK (produces 1,500 matched rows).
Rename the new query to Orders Data.
Click the expand icon on the Order Details column, uncheck Order ID and Use original column name as prefix, then click OK.

4. Handling Missing & Duplicate Data

Enable View > Column quality, Column distribution, and Column profile to audit all queries.
Findings in this dataset:
Missing values: All 60 blank rows in List of Orders.csv were eliminated by keeping the top 500 rows. No nulls remain in any of the three tables.
Duplicates: There are 0 duplicate Order IDs in List of Orders (top 500 rows) and 0 exact duplicate rows in Order Details or Sales target.
Recommended cleanup steps (for future refreshes):
Use Home > Remove Rows > Remove Blank Rows to strip empty rows.
Use Transform > Replace Values (or column filters) to handle unexpected nulls.
Select key columns (such as Order ID) and use Home > Remove Rows > Remove Duplicates to enforce uniqueness.

5. Sorting and Filtering Data

Open the Orders Data query.
Sort descending by date: Click the Order Date dropdown > Sort Descending to inspect the most recent orders first.
Filter by state: Click the State dropdown, uncheck (Select All), select Tamil Nadu, and click OK.
Tip: Duplicate Orders Data before filtering if you want to keep an unfiltered version for your report.

6. Grouping and Aggregating Data

A. Order Details Aggregations

Right-click Order Details > Duplicate for each summary view you want to keep, then use Home > Group By > Basic:
Order Count by Order ID: Group by Order ID, New column Count of Each Order ID, Operation Count Rows.
Average Profit by Category: Group by Category, New column Avg Profit, Operation Average, Column Profit.
Total Amount by Sub-Category: Group by Sub-Category, New column Total Amount, Operation Sum, Column Amount.

B. Sales target Aggregation

Right-click Sales target > Duplicate and rename it Sales Target - Monthly.
Go to Home > Group By > Basic.
Group by Month of Order Date, name the new column Total Target, set Operation to Sum, set Column to Target, and click OK.
Click Home > Close & Apply to load all queries into Power BI Desktop.

7. Data Modeling

Switch to Model view using the left navigation bar.
Create List of Orders ↔ Order Details relationship:
Drag Order ID from List of Orders onto Order ID in Order Details.
Confirm Cardinality is One to many (1:*) and Make this relationship active is checked.
Create Order Details ↔ Sales target relationship:
Drag Category from Order Details onto Category in Sales target.
Because Category repeats in both tables, set Cardinality to Many to many (*:*) and confirm the cross-filter direction.
