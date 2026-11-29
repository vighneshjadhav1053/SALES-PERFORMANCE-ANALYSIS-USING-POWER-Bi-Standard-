# SALES-PERFORMANCE-ANALYSIS-USING-POWER-Bi-Standard-



**📊 Sales Performance Analysis Using Power BI**


Standard Level Power BI Project


**📌 Project Overview**

This project focuses on analyzing sales performance using Microsoft Power BI. The objective is to transform raw sales data into meaningful insights through data cleaning, transformation, data modeling, DAX calculations, and interactive visualizations.

The project uses customer, product, sales, and regional target datasets to analyze business performance and support data-driven decision-making.


**🎯 Project Objectives**

- Analyze overall sales performance.
- Understand customer and product sales.
- Compare regional sales performance.
- Identify top-performing customers and products.
- Calculate key business performance metrics.
- Build an interactive Power BI dashboard.


**🛠️ Tools & Technologies **
- Microsoft Power BI Desktop
- Power Query Editor
- DAX (Data Analysis Expressions)
- CSV Dataset
- Data Modeling
- Data Visualization
- 

**📂 Dataset Description**

The project uses the following datasets:

Dataset| Description
Customers| Customer details
Products| Product information
Sales_Jan_Jun| Sales data for January to June
Sales_Jul_Dec| Sales data for July to December
Regional_Targets| Regional sales targets


**⚙️ Tasks Performed**

**1. Data Loading**

- Imported Customers, Products, Sales_Jan_Jun, Sales_Jul_Dec, and Regional_Targets CSV files into Power BI.


**2. Append Queries**

- Combined Sales_Jan_Jun and Sales_Jul_Dec using Append Queries.
- Created a new table named "Sales_Append".


**3. Merge Queries**

- Merged Sales_Append with Customers using CustomerID.
- Expanded CustomerName, City, Region, and Segment.
- Merged Sales_Append with Products using ProductID.
- Expanded ProductName and Category.
- 

**4. Data Modeling & Relationships**

Created relationships using common keys:

- Sales_Append[CustomerID] → Customers[CustomerID]
- Sales_Append[ProductID] → Products[ProductID]


**5. Group By Operations**

Performed Group By operations in Power Query:

- Grouped sales by Region and calculated total SalesAmount.
- Grouped sales by Category and calculated total Quantity and SalesAmount.
- Grouped sales by CustomerID and calculated total sales and order count.


**6. DAX Calculations **

Created the following DAX measures:

Total Sales

Total Sales =
SUM(Sales_Append[SalesAmount])

Total Quantity

Total Quantity =
SUM(Sales_Append[Quantity])

Average Order Value

Average Order Value =
DIVIDE(
    [Total Sales],
    DISTINCTCOUNT(Sales_Append[OrderID])
)


**7. Calculated Columns Using IF**

Order Size

Order Size =
IF(
    Sales_Append[SalesAmount] >= 50000,
    "High Value",
    "Regular"
)

Discount Flag

Discount Flag =
IF(
    Sales_Append[Discount] > 0,
    "Discounted",
    "No Discount"
)


**8. Ranking Using RANKX**

Customer Sales Rank

Customer Sales Rank =
RANKX(
    ALL(Customers[CustomerName]),
    [Total Sales],
    ,
    DESC,
    DENSE
)

Product Sales Rank

Product Sales Rank =
RANKX(
    ALL(Products[ProductName]),
    [Total Sales],
    ,
    DESC,
    DENSE
)

Regional Sales Rank

Regional Sales Rank =
RANKX(
    ALL(Customers[Region]),
    [Total Sales],
    ,
    DESC,
    DENSE
)


**9. Data Visualization & Dashboard**

Created the following visualizations:

1. Clustered Column Chart – Month vs Total Sales.
2. Bar Chart – Product Name vs Total Sales.
3. Donut Chart – Sales by Category.
4. Map / Filled Map – Sales by City.
5. KPI Cards – Total Sales, Total Quantity, Average Order Value.
6. Matrix – Region, Segment, Total Sales, and Customer Sales Rank.
7. Regional Target Comparison – Actual Sales vs Regional Targets.


**📊 Key Business Analysis**

The dashboard helps analyze:

- Overall sales performance.
- Monthly sales trends.
- Best-performing products.
- Category-wise sales distribution.
- City-wise sales performance.
- Customer sales ranking.
- Regional sales performance against targets.


**📁 Project Structure**

SALES-PERFORMANCE-ANALYSIS/
│
├── Data Set/
│   ├── Customers.csv
│   ├── Products.csv
│   ├── Sales_Jan_Jun.csv
│   ├── Sales_Jul_Dec.csv
│   └── Regional_Targets.csv
│
├── Images/
│
├── PowerBI_Tasks.txt
│
├── Standard Project power bi.pbix
│
└── README.md


**💡 Skills Gained**

- Data Import and Transformation
- Append and Merge Queries
- Data Modeling and Relationships
- Power Query Group By
- DAX Measures and Calculated Columns
- IF and RANKX Functions
- Business Intelligence
- Dashboard Development


**👨‍💻 Project Information**

Project Name: Sales Performance Analysis Using Power BI

Project Level: Standard

Tool: Microsoft Power BI

Project Type: Data Analytics / Business Intelligence

Created by: Vighnesh Jadhav

---
