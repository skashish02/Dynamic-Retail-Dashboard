# Dynamic-Retail-Dashboard
The Dynamic Retail Dashboard is an interactive and data-driven tool built in Excel to visualize and analyze retail data. It connects to datasets hosted on GitHub, uses Power Query for data transformation, and presents insights through dynamic charts and KPIs. The dashboard solves key business questions, enabling informed decision-making.

Datasets Used
1. Orders Table
The Orders table contains details of customer orders, including product, shipping, and financial metrics.

Sample Data:
Category	Sub-Category	Product Name	Sales	Quantity	Discount	Profit	Shipping Cost	Order Priority
Technology	Accessories	Plantronics CS510 - Over-the-Head monaural Wireless Headset System	2309.65	7	0	762.1845	933.57	Critical
Furniture	Chairs	Novimex Executive Leather Armchair, Black	3709.395	9	0.1	-288.765	923.63	Critical
Technology	Phones	Nokia Smart Phone, with Caller ID	5175.171	9	0.1	919.971	915.49	Medium
Technology	Phones	Motorola Smart Phone, Cordless	2892.51	5	0.1	-96.54	910.16	Medium
Technology	Copiers	Sharp Wireless Fax, High-Speed	2832.96	8	0	311.52	903.04	Critical
Technology	Phones	Samsung Smart Phone, with Caller ID	2862.675	5	0.1	763.275	897.35	Critical
Furniture	Chairs	Novimex Executive Leather Armchair, Adjustable	1822.08	4	0	564.84	894.77	Critical
Furniture	Tables	Chromcraft Conference Table, Fully Assembled	5244.84	6	0	996.48	878.38	High
Office Supplies	Binders	Fellowes PB500 Electric Punch Plastic Comb Binding Machine with Manual Bind	5083.96	5	0.2	1906.485	867.69	

<img width="1627" height="241" alt="image" src="https://github.com/user-attachments/assets/2b366d85-a80b-46d6-b984-7938408ee46d" />


2. Returns Table
Tracks orders that have been returned, along with the associated markets.

Sample Data:
Returned	Order ID	Market
Yes	MX-2013-168137	LATAM
Yes	US-2011-165316	LATAM
Yes	ES-2013-1525878	EU
Yes	CA-2013-118311	United States
Yes	ES-2011-1276768	EU
Yes	MX-2013-131247	LATAM
Yes	ID-2011-20975	APAC
Yes	IN-2014-58460	APAC
Yes	ES-2011-3028321	EU


<img width="345" height="241" alt="image" src="https://github.com/user-attachments/assets/99165a70-4f55-4c95-8a61-e86d38f0b128" />

3. People Table
Contains details about sales representatives and their respective regions.

Sample Data:
Person	Region
Anna Andreadi	Central
Chuck Magee	South
Kelly Williams	East
Matt Collister	West
Deborah Brumfield	Africa
Larry Hughes	AMEA
Nicole Hansen	Canada
Giulietta Dortch	Caribbean
Nora Preis	Central Asia

<img width="275" height="241" alt="image" src="https://github.com/user-attachments/assets/dc69f86f-858b-4eac-9396-97c92f3af2e4" />

Problem Statements Solved with Steps
1. Key Performance Indicators (KPIs)
Objective: Calculate and display Total Sales, Total Profit, Total Quantity, Number of Orders, and Profit Margin dynamically.

Steps:
1. Import the Orders Table into Excel using Power Query.
2. Create calculated columns for:
3. Profit Margin = Profit / Sales.
4. Total Orders = Count of Order ID.
5. Use Excel formulas to calculate:
6. Total Sales = =SUM(Sales).
7. Total Profit = =SUM(Profit).
8. Total Quantity = =SUM(Quantity).
9. Build a dynamic KPI table and use symbols to enhance visual appeal.
<img width="847" height="82" alt="image" src="https://github.com/user-attachments/assets/a29fcfd5-1c4d-4e07-9304-ae690617de88" />

2. Sales and Profit Analysis
Objective: Visualize sales and profit trends over time to identify patterns.

Steps:
1. Create a Pivot Table with Order Date grouped by Year and Month.
2. Add Sales and Profit as values.
3. Create a Line Chart to display trends for Sales and Profit.
4. Apply slicers to filter by category, market, or region dynamically.
<img width="837" height="148" alt="image" src="https://github.com/user-attachments/assets/d11e6634-4d85-4f65-ae94-b7cb20737ce1" />

3. Category-Wise Profit
Objective: Analyze profitability across product categories.

Steps:
1. Create a Pivot Table using Category as rows and Profit as values.
2. Sort the table in descending order of Profit.
3. Create a Bar Chart to visualize category-wise profit.
4. Add slicers for interactivity.
<img width="402" height="372" alt="image" src="https://github.com/user-attachments/assets/1549a07c-55af-4b31-993b-8cbd3d51dfab" />

4. Segment-Wise Sales Share (%)
Objective: Display the proportion of sales for each customer segment.

Steps:
1. Create a Pivot Table with Segment as rows and Sales as values.
2. Calculate percentage share using =Sales / Total Sales * 100.
3. Create a Pie Chart or Donut Chart to display the sales share.
4. Add labels to show percentage values dynamically.
<img width="392" height="363" alt="image" src="https://github.com/user-attachments/assets/03c282d4-8ee9-4905-8f51-be451a2d66a8" />

5. Sales by Country
Objective: Analyze sales performance by country.

Steps:
1. Create a Pivot Table with Country as rows and Sales as values.
2. Sort the table in descending order of Sales.
3. Use conditional formatting or a Heatmap to highlight top-performing countries.
<img width="588" height="367" alt="image" src="https://github.com/user-attachments/assets/c62de514-51e6-4b37-a02e-a634ac9f2fda" />

6. Top 5 Subcategories
Objective: Identify the top 5 performing subcategories.

Steps:
1. Create a Pivot Table with Sub-Category as rows and Sales as values.
2. Sort the table in descending order of Sales.
3. Filter to display the top 5 Sub-Categories.
4. Use a Column Chart to visualize results.
<img width="392" height="352" alt="image" src="https://github.com/user-attachments/assets/0e9d49c1-c9eb-47d9-a7fa-2b743a7d3d78" />

7. Bottom 5 Subcategories
Objective: Identify the bottom 5 subcategories.

Steps:
1. Create a Pivot Table with Sub-Category as rows and Sales as values.
2. Sort the table in descending order of Sales.
3. Filter to display the bottom 5 Sub-Categories.
4. Use a Column Chart to visualize results.
<img width="402" height="352" alt="image" src="https://github.com/user-attachments/assets/f16c094f-c338-4e8f-8cc6-04ed957585cb" />

8. Year wise Total orders
Objective: Identify the total orders year wise
Steps:
1. Create a Pivot Table with years as rows and orders as values.
2. Using the scatter plot to visulaize results

Dynamic Features
The dashboard includes:

Dynamic Charts: Update in real-time based on slicer inputs.
Power Query Integration: Automates data cleaning and transformation.
KPI Table: Highlights critical metrics at a glance.
Next Steps for Extension
Additional insights to enhance the dashboard:

Return Analysis: Investigate return rates by market or product category.
Top and Bottom Customers: Identify most and least profitable customers.
Market Analysis: Compare performance across different markets.
Product Analysis: Evaluate individual product contributions.

Significance
This dashboard empowers retail businesses to:

Track performance through KPIs.
Understand category, segment, and geographic trends.
Make data-driven decisions to optimize operations.
Visuals
This repository includes:
Visual examples for each solved problem statement.
Snapshots of the final dashboard with all components.





