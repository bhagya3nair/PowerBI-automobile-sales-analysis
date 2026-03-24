Project Overview:

This project analyzes automobile sales data using Power BI to uncover insights related to revenue trends, vehicle performance, customer behavior, and regional sales distribution.
The goal of the project is to transform raw sales data into interactive business intelligence dashboards that help businesses understand key performance indicators and support data-driven decision making.
The final solution includes three analytical dashboards built using Power BI, Power Query, and DAX.
________________________________________
📊 Dashboards:

1️⃣ Sales Overview Dashboard

This dashboard provides a high-level summary of business performance.

Key Metrics
•	Total Sales: 6.78M 
•	Total Profit: 1.98M 
•	Profit Margin: 29.19% 
•	Total Customers: 14 

Key Insights
•	The company generated 6.78M in total revenue. 
•	A profit margin of 29% indicates strong profitability. 
•	Revenue is concentrated among a small group of high-value customers. 

Visuals Included
•	KPI Cards 
•	Monthly Sales Trend 
•	Sales by Brand 
•	Vehicle Type Distribution 
•	Sales by Country 
________________________________________
🚘 Vehicle Performance Dashboard:

This dashboard focuses on product performance and profitability.

Key Insights
•	Coupe vehicles generate the highest sales share. 
•	Models such as XK, DB7, and Camargue drive the majority of revenue. 
•	The profit vs sales analysis shows a positive relationship between revenue and profitability. 

Visuals Included
•	Profit vs Sales Scatter Plot 
•	Top 5 Selling Models 
•	Sales by Color 
•	Sales vs Profit Trend 
•	Sales by Country & Vehicle Type Heatmap 
________________________________________
🌍 Customer & Regional Analysis Dashboard:

This dashboard analyzes customer contribution and geographic performance.

Key Insights
•	Bright Orange is the highest revenue-generating customer. 
•	A small number of customers contribute the majority of total sales. 
•	United Kingdom is the strongest regional market. 
•	Most automobile sales occur in the 35K–45K price range. 

Visuals Included
•	Sales by Customer 
•	Sales by Region Map 
•	Average Sales per Customer KPI 
•	Sales Price Distribution 
________________________________________
🧹 Data Preparation:

Data preparation was performed using Power Query Editor.

Steps included:
•	Cleaning and transforming raw data 
•	Removing unnecessary columns 
•	Replacing inconsistent values 
•	Creating calculated columns 
•	Preparing the dataset for analysis 
A Calendar table was created to enable time-based analysis.
________________________________________
🧮 Data Modeling & DAX:

Key DAX measures implemented in the project:
Total Sales-
Total Sales = SUM(Automobile[SalePrice])
Profit-
Profit =
SUM(Automobile[SalePrice]) -
SUM(Automobile[CostPrice] +
Automobile[SpareParts] +
Automobile[DeliveryCharge])
Profit Margin-
Profit Margin % =
DIVIDE([Profit], [Total Sales])
Average Sales per Customer-
Avg Sales per Customer =
DIVIDE([Total Sales],
DISTINCTCOUNT(Automobile[ClientName]))
________________________________________
📈 Key Business Insights:

From the analysis, several important insights were discovered:
•	The company generated 6.78M in revenue with a strong profit margin of 29%. 
•	Coupe vehicles dominate the sales category. 
•	Top vehicle models drive the majority of total revenue. 
•	The United Kingdom is the most profitable market. 
•	Revenue is highly concentrated among a few key customers. 
•	Most vehicles sold fall within the mid-price luxury range (35K–45K). 
________________________________________
🛠 Tools & Technologies Used:

•	Power BI 
•	Power Query 
•	DAX 
•	Data Modeling 
•	Data Visualization

🎯 Project Outcome:

This project demonstrates how Power BI can transform raw data into meaningful business insights through interactive dashboards and analytical visualizations.

The dashboards help stakeholders:
•	Monitor business performance 
•	Identify top-performing products 
•	Understand customer and regional trends 
•	Support data-driven decision making 
________________________________________
📷 Dashboard Screenshots:


Automobile Sales Overview:

<img width="662" height="369" alt="Automobile Sales Overview_dashboard" src="https://github.com/user-attachments/assets/493cfd02-ee4b-4def-8c2f-f0bd20a777ec" />


Vehicle Performance Dashboard:

<img width="662" height="373" alt="Vehicle Performance_dashboard" src="https://github.com/user-attachments/assets/d21f3d7e-1207-4ec6-acf1-32613b7bceeb" />


Customer & Regional Sales Analysis:

<img width="661" height="371" alt="Customer   Regional Sales Analysis_dashboard" src="https://github.com/user-attachments/assets/525168ab-80aa-4795-acd7-386c7f89ad78" />


Author: 

Bhagyalaxmi Nair

