# Maven Market Retail Business Intelligence Dashboard

## Project Overview
This project analyzes Maven Market's retail sales data for 1997 and 1998 using Microsoft Power BI. The goal is to understand sales performance, profitability, customer demographics, product performance, and regional business performance through interactive dashboards.

## Tools Used
- Microsoft Power BI Desktop
- Power Query for data cleaning and transformation
- DAX for calculated measures and analysis
- CSV files as the data source

## Dataset
The project uses eight CSV files:

- Transactions (1997)
- Transactions (1998)
- Customers
- Products
- Stores
- Regions
- Calendar
- Returns (1997–1998)

The transaction data from 1997 and 1998 was combined into one Transactions table.

**Data period:** January 1997 to December 1998.

## Data Cleaning and Preparation
The following preparation steps were performed using Power Query:

- Appended the 1997 and 1998 transaction tables.
- Corrected date data types using the appropriate locale.
- Changed Product SKU to Text.
- Replaced missing values in the Recyclable and Low_fat binary flag columns with 0.
- Checked data quality for errors, empty values, and valid records.
- Loaded the cleaned tables into Power BI.

## Data Model
The model contains two fact tables:

- Transactions
- Returns

They share relevant dimension tables, including Products, Stores, and Calendar. Customers is connected to Transactions, while Regions is connected to Stores.

This structure follows a fact constellation (galaxy) schema.

## Dashboard Pages

1. **DAX Analysis:** KPI calculations and monthly sales analysis, including MoM growth, YoY growth, and YTD sales.
2. **Executive Overview:** Overall business performance and key metrics.
3. **Sales Analysis:** Sales performance by product brand, store, city, and month.
4. **Profit Analysis:** Profitability by product brand, region, store, and month.
5. **Customer Analysis:** Customer distribution by income, education, occupation, gender, marital status, and age.
6. **Regional Analysis:** Sales and profit performance across regions, cities, and states.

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
| Return Rate | 0.99% |

## Key DAX Measures
Some of the measures created for this project include:

- Total Sales
- Total Cost
- Total Profit
- Profit Margin
- Total Customers
- Total Purchase Records
- Total Quantity Sold
- Total Returned Quantity
- Return Rate
- Previous Month Sales
- MoM Sales Growth
- Previous Year Sales
- YoY Sales Growth
- YTD Sales
- Revenue per Customer
- Average Order Value

## Interactive Features
- Page navigation between six report pages.
- Year slicers for time-based analysis.
- Interactive charts and KPI cards.
- Cross-filtering between relevant visuals.

## Important Data Limitations
- The dataset represents historical sales from 1997–1998 and should not be treated as current retail market data.
- Average Order Value is calculated using transaction records because a unique order identifier was not available in the transaction data.
- Yearly income is stored as categorical ranges, not numeric income values.
- Customer demographic visuals represent customer profile information and are not necessarily affected by the transaction year slicer.

## Project Folder Structure

PowerBI_Business_Intelligence_Project/
│
├── 01_Raw_Dataset/
├── 02_Cleaned_Dataset/
├── 03_PowerBI_File/
├── 04_Dashboard_Screenshots/
└── 05_Project_Documentation/

## Project Outcome
This project demonstrates practical skills in data cleaning, data modeling, DAX calculations, KPI development, and interactive dashboard creation using Power BI.
