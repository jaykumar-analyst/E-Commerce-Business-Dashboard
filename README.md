# E-Commerce Business Dashboard | Power BI

An interactive Power BI report for exploring e-commerce performance across products, customers, sales, and geography. The report is organized into six pages to help users navigate different business perspectives.

## Project Overview

This project uses a set of six CSV files to build an interactive business intelligence report. It brings together sales, customer, product, store, and exchange-rate data to support visual analysis and business reporting.

**Tools:** Microsoft Power BI, DAX, CSV

## Report Pages

| Page | Focus |
|---|---|
| Executive Overview | High-level business performance |
| Product Analysis | Product, category, and brand performance |
| Customer Analysis | Customer-focused analysis |
| Sales Analysis | Sales trends and performance |
| Geography | Geographic performance |
| Report & Insight | Consolidated reporting and findings |

## Dashboard Features

- KPI cards for at-a-glance monitoring
- Revenue and profit trend visuals
- Top 10 analysis
- Product, category, brand, and country breakdowns
- Interactive slicers and filters
- Page navigation for exploring the report

## Screenshots

### 1. Executive Overview
![Executive Overview](images/Screenshot%202026-12-09%20114700.png)

### 2. Product Analysis
![Product Analysis](images/Screenshot%202026-12-09%20114732.png)

### 3. Customer Analysis
![Customer Analysis](images/Screenshot%202026-12-09%20114754.png)

### 4. Sales Analysis
![Sales Analysis](images/Screenshot%202026-12-09%20114816.png)

### 5. Geography
![Geography](images/Screenshot%202026-12-09%20114836.png)

### 6. Report & Insight
![Report & Insight](images/Screenshot%202026-12-09%20114858.png)

## Data Files

The repository includes these six CSV files:

| File | Purpose |
|---|---|
| [Customers.csv](data/Customers.csv) | Customer records |
| [Data_Dictionary.csv](data/Data_Dictionary.csv) | Field and table definitions |
| [Exchange_Rates.csv](data/Exchange_Rates.csv) | Currency exchange-rate data |
| [Products.csv](data/Products.csv) | Product details |
| [Sales.csv](data/Sales.csv) | Sales transaction data |
| [Stores.csv](data/Stores.csv) | Store details |

The data is the [Global Electronics Retailer dataset from Maven Analytics](https://mavenanalytics.io/data-playground/global-electronics-retailer), sourced from Microsoft. Maven describes the business as fictitious and lists the dataset licence as Public Domain. The CSV files include customer names, locations, and birthdays as part of the fictional sample records. Keep the original source attribution when reusing the dataset.

## Download and Open the Report

[Download the Power BI report (.pbix)](project.pbix)

GitHub does not render PBIX files in the browser. Download the report and open it using Microsoft Power BI Desktop. If prompted, confirm the CSV file locations and refresh the data connections.

## Analysis Workflow

1. Review the supplied CSV files and data dictionary.
2. Load the data into Power BI.
3. Review table relationships and prepare the data model.
4. Create DAX measures for business calculations.
5. Build report pages for executive, product, customer, sales, and geographic analysis.
6. Add slicers, filters, and navigation to support interactive exploration.
7. Review the visuals and communicate findings through the report.

## Repository Structure

```
E-Commerce-Business-Dashboard/
├── data/
│   ├── Customers.csv
│   ├── Data_Dictionary.csv
│   ├── Exchange_Rates.csv
│   ├── Products.csv
│   ├── Sales.csv
│   └── Stores.csv
├── images/
│   └── dashboard screenshots
├── project.pbix
├── .gitignore
└── README.md
```

## What This Project Demonstrates

- Building an interactive Power BI report
- Organizing and exploring multiple related data tables
- Creating DAX-based business calculations
- Presenting KPIs and trends through visualizations
- Designing report navigation and interactive filters
- Communicating business performance from multiple perspectives

## Author

**Jaykumar Patel**  
Aspiring Data Analyst  
[GitHub Profile](https://github.com/jaykumar-analyst)
