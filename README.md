# Sales Performance & Target Analysis Dashboard

## Project Overview

This project presents an interactive Power BI dashboard designed to analyze sales performance, monthly targets, target variance, and outstanding receivables.

The dashboard transforms raw sales register data into actionable business insights using Excel, Power Query, data modelling, and DAX.

## Dashboard Preview

![Sales & Receivables Dashboard](Screenshots/Sales_Receivables_Dashboard.png)

## Business Objective

The objective of this project was to build a reporting solution that enables business users to:

- Monitor overall sales performance
- Compare actual sales against monthly targets
- Identify target achievement gaps
- Analyze monthly sales trends
- Compare sales performance across cities
- Monitor outstanding receivables using ageing buckets
- Analyze customer-level sales details through drill-through reporting

## Key KPIs

- **Total Sales:** ₹13,47,550
- **Total Target:** ₹59,00,000
- **Target Variance:** -₹45,52,450
- **Open Invoices:** 8

## Dashboard Features

- Sales and target KPI cards
- Monthly sales trend analysis
- Actual sales vs target comparison
- City-wise sales performance
- Receivables ageing analysis
- Year, month, city, and customer slicers
- Customer-level drill-through reporting
- Interactive cross-filtering

## Data Preparation

The raw sales register data was cleaned and standardized before dashboard development.

Key data preparation steps included:

- Standardizing inconsistent customer and city names
- Cleaning numeric sales fields
- Removing currency symbols and formatting inconsistencies
- Validating null and duplicate records
- Preparing monthly target data
- Transforming data using Power Query

## Data Modelling

A structured Power BI data model was created to support interactive reporting and DAX calculations.

The model includes:

- Sales transaction data
- Date table
- Monthly target data
- Relationships for time-based analysis and filtering

## DAX Measures

Key measures created for the dashboard include:

- Total Sales
- Total Target
- Target Variance
- Month-over-Month Sales Trend
- Open Invoice Count
- Outstanding Receivables

Example:
Total Sales = 
SUM('Sales Data'[Sales Amount])

## Receivables Ageing
Outstanding invoices were categorized into ageing buckets:
- 0–30 Days
- 31–60 Days
- 61–90 Days
- 90+ Days
This enables users to identify overdue receivables and monitor outstanding payment exposure.

## Customer Drill-Through Analysis
- The dashboard includes a dedicated customer detail page that allows users to drill through from summary visuals and analyze customer-level sales performance.

## Tools & Technologies
- Power BI
- Microsoft Excel
- Power Query
- DAX
- Data Modelling
- Data Cleaning
- KPI Reporting

## Key Insights
- Total sales of ₹13.47 lakh were significantly below the ₹59 lakh sales target.
- Pune recorded the highest sales contribution among the analyzed cities.
- February showed the strongest monthly sales performance.
- Receivables are distributed across all ageing buckets, including significant outstanding amounts beyond 90 days.
- The dashboard highlights a substantial negative target variance requiring performance investigation.

## Repository Structure

```text
Sales-Performance-Target-Analysis-Dashboard/
│
├── Dataset/
│   └── Sales_Data.xlsx
│
├── Power BI Dashboard/
│   └── Sales_Performance_Target_Analysis.pbix
│
├── Screenshots/
│   ├── Sales_Receivables_Dashboard.png
│   └── Customer_Detail.png
│
└── README.md
```

## Author

**Nikheel Patil**

Aspiring Data Analyst | SQL | Excel | Power BI | Python
