
# Sales & Revenue Analytics | Power BI

## End-to-End Business Intelligence Project

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-2563EB?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power_Query-087F8C?style=for-the-badge)

## Project Overview

This project demonstrates an end-to-end Business Intelligence
solution developed using Microsoft Power BI.

The objective is to analyse sales performance, product
profitability, customer purchasing behaviour, regional
performance, sales channels and order efficiency.

The project transforms 10,000 synthetic transaction records
into five interactive analytical dashboards and actionable
business recommendations.

## Business Objectives

- Monitor overall revenue and profitability.
- Analyse monthly and yearly sales trends.
- Identify high-performing products and categories.
- Evaluate customer purchasing behaviour.
- Compare regional and channel performance.
- Analyse order cancellations and returns.
- Identify business improvement opportunities.
- Support data-driven management decisions.

## Dataset Overview

| Attribute | Details |
|---|---|
| Source | Microsoft Excel |
| Dataset Type | Synthetic Retail Sales Data |
| Reporting Period | January 2024 - December 2025 |
| Transaction Records | 10,000 |
| Unique Orders | 8,184 |
| Purchasing Customers | 1,494 |
| Products Sold | 30 |
| Product Categories | 5 |
| Sales Regions | 4 |
| Sales Channels | 3 |
| Payment Methods | 4 |

## Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Revenue | INR 13.79 Crore |
| Total Profit | INR 3.74 Crore |
| Profit Margin | 27.11% |
| Total Orders Placed | 8,184 |
| Completed Orders | 7,540 |
| Cancelled Orders | 246 |
| Returned Orders | 398 |
| Total Customers | 1,494 |
| Repeat Customers | 1,451 |
| Repeat Purchase Rate | 97.12% |
| Average Order Value | INR 18,289.81 |
| Total Quantity Sold | 24,320 |
| Average Discount | 8.82% |
| Order Completion Rate | 92.13% |
| Cancellation Rate | 3.01% |
| Return Rate | 4.86% |

## Project Workflow

1. Business requirement analysis
2. Data collection and preparation
3. Data cleaning using Power Query
4. ETL and data transformation
5. Star schema data modelling
6. DAX measure development
7. Interactive dashboard creation
8. Data quality validation
9. Business insights and recommendations
10. Report testing and documentation

## Data Model

The project uses a star schema architecture with a central
Sales fact table and three dimension tables.

- Sales - Fact Table
- Customers - Customer Dimension
- Products - Product Dimension
- Calendar - Date Dimension
- Sales Measures - Centralised DAX Measures

Supporting disconnected tables:

- Customer Type
- Business Recommendations
- Performance Targets

![Data Model](screenshots/06_Data_Model.png)

## Dashboard 1 - Executive Sales Overview

Provides a consolidated view of revenue, profit, orders,
customers, sales trends and business performance.

![Executive Overview](screenshots/01_Executive_Overview.png)

## Dashboard 2 - Product & Profitability Analytics

Analyses product revenue, profitability, discount behaviour,
category performance and dynamic product rankings.

![Product Analysis](screenshots/02_Product_Analysis.png)

## Dashboard 3 - Customer & Regional Analytics

Analyses customer purchasing behaviour, repeat customers,
customer segments and geographical sales performance.

![Customer Analysis](screenshots/03_Customer_Analysis.png)

## Dashboard 4 - Sales Channel & Order Analytics

Evaluates order completion, cancellations, returns, payment
preferences and sales channel performance.

![Order Analysis](screenshots/04_Order_Analysis.png)

## Dashboard 5 - Business Insights & Recommendations

Presents dynamic analytical insights, strategic recommendations,
priority classification and business performance targets.

![Business Insights](screenshots/05_Business_Insights.png)

## Key Business Findings

- Electronics contributes 52.72% of total revenue.
- Laptop generates approximately INR 3.50 crore in revenue.
- South is the leading sales region with INR 6.09 crore.
- Online contributes approximately 50.37% of total revenue.
- The Consumer segment generates INR 5.93 crore.
- 1,451 customers placed multiple completed orders.
- Marketplace has the highest channel profit margin.
- Marketplace also has the highest return rate of 5.30%.
- 644 orders were cancelled or returned.

## Strategic Recommendations

| Business Area | Recommended Action |
|---|---|
| Profitability | Review low-margin product pricing and costs |
| Product Strategy | Maintain availability of high-revenue products |
| Order Quality | Investigate marketplace product returns |
| Customer Growth | Test single-order customer reactivation |
| Regional Growth | Evaluate lower-revenue regional markets |
| Payment Experience | Improve checkout reliability |
| Channel Growth | Test product bundles and cross-selling |

## Proposed Performance Targets

| Metric | Actual | Proposed Target |
|---|---:|---:|
| Profit Margin | 27.11% | 30.00% |
| Completion Rate | 92.13% | 95.00% |
| Cancellation Rate | 3.01% | 2.00% |
| Return Rate | 4.86% | 3.00% |

These targets are hypothetical business improvement objectives
for portfolio demonstration.

## Technical Implementation

### Power Query

- Data cleaning and transformation
- Data type standardisation
- Data preparation
- ETL workflows

### Data Modelling

- Star schema architecture
- Fact and dimension tables
- One-to-many relationships
- Single-direction cross-filtering
- Dedicated Calendar dimension
- Disconnected analytical tables

### DAX

- Revenue and profit calculations
- Time intelligence
- Year-over-Year analysis
- Month-over-Month analysis
- Year-to-Date calculations
- Dynamic rankings
- Customer segmentation
- Percentage contributions
- Dynamic business narratives
- Performance gap analysis

### Interactive Features

- Five interconnected report pages
- Automatic page navigation
- Synchronised slicers
- Reset Filters buttons
- Cross-filtering interactions
- Conditional formatting
- Dynamic KPI cards
- Business performance scorecard

## Data Quality Validation

The project includes an internal data quality audit covering:

- Transaction and unique order counts
- Order status reconciliation
- Missing identifier checks
- Customer classification reconciliation
- Profit margin validation
- Average order value validation
- Order rate reconciliation
- Multiple order status checks

## Project Files

- [Power BI Report](powerbi/Sales_and_Revenue_Analytics.pbix)
- [Excel Dataset](dataset/Sales_Dataset.xlsx)
- [Professional Portfolio PDF](documentation/Tejas_HR_Sales_Analytics_Corporate_Portfolio.pdf)
- [Dashboard Screenshots](screenshots/)

## How to Use This Project

1. Download the repository or clone it.
2. Download and install Microsoft Power BI Desktop.
3. Open the PBIX file from the powerbi folder.
4. Update the Excel data source path if required.
5. Refresh the dataset.
6. Explore the five interactive dashboard pages.

## Tools & Technologies

- Microsoft Power BI Desktop
- Microsoft Excel
- Power Query
- DAX
- Data Modelling
- Business Intelligence
- Exploratory Data Analysis
- Data Visualisation

## Project Limitations

- The dataset is synthetic and used for portfolio purposes.
- Business findings represent simulated transactions.
- Repeat purchase rate is measured within the reporting
  period and is not a cohort retention metric.
- Detailed return and cancellation reasons are unavailable.
- Proposed business recommendations have not been
  implemented in a real commercial environment.

## Author

**Tejas HR**

Data Analyst | Business Analyst | Business Intelligence

[LinkedIn](https://www.linkedin.com/in/tejas-h-r/)

[GitHub](https://github.com/Tejas-HR)

---

Turning data into insights and insights into business decisions.
