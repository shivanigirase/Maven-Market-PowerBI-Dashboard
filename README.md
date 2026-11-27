# Maven Market Retail Business Intelligence Dashboard

## Project Overview

This project analyzes Maven Market's retail sales data for 1997 and 1998 using **Microsoft Power BI**.

The objective is to understand business performance through interactive dashboards covering sales, profitability, customer demographics, product performance, and regional analysis.

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- CSV Dataset

## Dataset

The project uses eight CSV files:

1. Transactions 1997
2. Transactions 1998
3. Customers
4. Products
5. Stores
6. Regions
7. Calendar
8. Returns 1997–1998

**Data Period:** January 1997 to December 1998.

The 1997 and 1998 transaction datasets were appended into one Transactions table using Power Query.

## Data Cleaning and Preparation

The following steps were performed using Power Query:

- Appended the 1997 and 1998 transaction datasets.
- Corrected date columns using the appropriate data locale.
- Changed Product SKU data type to Text.
- Replaced missing values in the Recyclable and Low_fat binary flag columns with 0.
- Checked data quality, including valid values, errors, and empty values.
- Loaded the prepared tables into Power BI.

## Data Modeling

The data model contains two fact tables:

- Transactions
- Returns

The dimension tables include:

- Customers
- Products
- Stores
- Regions
- Calendar

The model follows a **Fact Constellation (Galaxy Schema)**, where the Transactions and Returns fact tables share relevant dimension tables.

## Dashboard Pages

The Power BI report contains six interactive pages:

### 1. DAX Analysis
- KPI calculations
- Monthly sales analysis
- Previous Month Sales
- Month-over-Month (MoM) Sales Growth
- Year-to-Date (YTD) Sales
- Previous Year Sales
- Year-over-Year (YoY) Sales Growth

### 2. Executive Overview
- Overall business performance
- Total Sales
- Total Profit
- Profit Margin
- Total Customers
- Return Rate
- Total Stores
- Monthly Sales Trend
- Sales by Region
- Top 5 Product Brands by Sales

### 3. Sales Analysis
- Sales by Product Brand
- Sales by Store
- Sales by City
- Monthly Sales Trend

### 4. Profit Analysis
- Profit by Product Brand
- Profit by Region
- Profit by Store
- Monthly Profit Trend

### 5. Customer Analysis
- Customer Distribution by Yearly Income
- Customer Distribution by Education
- Customer Distribution by Occupation
- Customer Distribution by Gender
- Customer Distribution by Marital Status
- Customer Age Analysis

### 6. Regional Analysis
- Sales by Region
- Profit by Region
- Sales by City
- Sales by State

## Key Business Metrics

| Metric | Result |
|---|---:|
| Total Sales | 1.76M |
| Total Cost | 711.73K |
| Total Profit | 1.05M |
| Profit Margin | 59.67% |
| Total Customers | Approximately 9K |
| Total Stores | 24 |
| Total Quantity Sold | Approximately 833K |
| Total Returned Quantity | Approximately 8K |
| Return Rate | 0.99% |

## DAX Measures

Some of the important DAX measures created in this project:

- Total Sales
- Total Cost
- Total Profit
- Profit Margin
- Total Customers
- Total Purchase Records
- Total Quantity Sold
- Unique Products Sold
- Total Returned Quantity
- Return Rate
- Previous Month Sales
- MoM Sales Growth
- YTD Sales
- Previous Year Sales
- YoY Sales Growth
- Revenue per Customer
- Average Order Value
- Average Items per Purchase
- Average Revenue per Item

## Interactive Features

- Page navigation across six report pages.
- Year slicers for time-based analysis.
- Interactive charts and KPI cards.
- Cross-filtering between relevant visuals.
- Monthly and yearly performance comparisons.

## Dashboard Screenshots

### 1. Executive Overview
![Executive Overview](01_Executive_Overview.png)

### 2. Sales Analysis
![Sales Analysis](02_Sales_Analysis.png)

### 3. Profit Analysis
![Profit Analysis](03_Profit_Analysis.png)

### 4. Customer Analysis
![Customer Analysis](04_Customer_Analysis.png)

### 5. Regional Analysis
![Regional Analysis](05_Regional_Analysis.png)

### 6. DAX Analysis
![DAX Analysis](06_DAX_Analysis.png)

## Important Data Limitations

- The dataset contains historical retail data from 1997–1998 and does not represent current market conditions.
- Average Order Value is calculated using transaction records because a unique order identifier was not available.
- Yearly income is stored as categorical ranges rather than numeric values.
- Customer demographic information is static and is not necessarily affected by transaction year filtering.

## Project Outcome

This project demonstrates practical experience in:

- Data cleaning and transformation
- Data modeling and relationships
- DAX calculations and measures
- KPI development
- Interactive dashboard creation
- Business and sales performance analysis

## Project Files

- `Maven_Market_Business_Intelligence.pbix` – Complete Power BI report.
- Six PNG files – Dashboard screenshots.
- `README.md` – Project documentation.
