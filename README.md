# 🛍️ Retail Sales and Inventory Management Analysis

## 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [Business Problem](#-business-problem)
3. [Tech Stack & Tools](#️-tech-stack--tools)
4. [Dataset](#-dataset)
   - [Data Preparation](#data-preparation)
   - [Analytical Assumptions and Limitations](#analytical-assumptions-and-limitations)
5. [Methodology / Workflow](#-methodology--workflow)
6. [SQL Implementation](#️-sql-implementation)
7. [Dashboard Preview](#️-dashboard-preview)
   - [Executive Overview](#executive-overview)
   - [Sales Performance](#sales-performance)
   - [Inventory Analysis](#inventory-analysis)
   - [Business Insights](#business-insights)
8. [Key Results / Insights](#-key-results--insights)
9. [Recommendations](#-recommendations)
10. [How to Reproduce](#️-how-to-reproduce)
11. [Future Improvements](#-future-improvements)
12. [License and Data Attribution](#-license-and-data-attribution)

## 📌 Project Overview

This retail data analysis project aims to uncover insights into sales performance, profitability, and inventory management using the Mexico Toy Sales dataset, which contains sales and inventory information across multiple products and stores from January 2022 to September 2023.

My primary goal is to explore the dataset through data profiling, cleaning, and analysis to identify sales trends, top-performing products and stores, and potential inventory risks. Using Python, SQL Server, and Power BI, I transform raw retail data into meaningful insights that can support better business decisions and improve inventory planning.

## 🎯 Business Problem

Retail managers often struggle to balance maximizing sales with maintaining healthy inventory levels. This dashboard addresses critical questions:

Which product categories drive the most revenue vs. the most profit?

Which stores are top performers, and which are lagging?

Where are the inventory risks (low stock/out of stock) located?

## 🛠️ Tech Stack & Tools

*   **Python (Pandas, NumPy):** Profiled missing values and performed data cleaning. 
*   **SQL Server:** Data extraction, aggregation, validation, calculation of sales metrics and inventory status classification through reusable SQL views. Stock status thresholds are defined as: 0 = Out of Stock, 1–10 = Low Stock, and above 10 = In Stock.
*    **Power BI:** Data modelling, DAX measures and interactive dashboard design.

## 📊 Dataset

- **Source:** [Maven Analytics – Mexico Toy Sales Dataset](https://mavenanalytics.io/data-playground)
- **Date range:** January 2022 – September 2023.
- **Size:** 4 CSV files containing Products, Stores, Sales and Inventory data. 
- The project utilizes four main tables. Data preparation included profiling missing values and cleaning data in Python before ingesting into SQL Server.

- **Sales:** 829,262 records, 5 columns (Transaction-level sales data)
- **Inventory:** 1,593 records, 3 columns (Current stock levels by store and product)
- **Products:** 35 records, 5 columns (Product hierarchy and cost data)
- **Stores:** 50 records, 5 columns (Store locations and types)

### Data Preparation

Data profiling and preparation were performed using Python (Pandas) before importing the cleaned datasets into SQL Server.

Preparation included:

- Inspected dataset dimensions, column data types, missing values and duplicate records.
- Checked primary-key fields and potential duplicate identifiers.
- Standardised whitespace in text columns, including product names, categories, store names, cities and locations.
- Converted sales dates and store opening dates into appropriate datetime formats.
- Checked numerical fields and data types to support accurate calculations.
- Exported the prepared datasets as separate CSV files for SQL Server import.
- Performed SQL data-quality checks for missing identifiers, duplicate keys, invalid numerical values and referential integrity.

### Analytical Assumptions and Limitations

- Revenue = Units Sold × Product Price.
- Cost of Goods Sold = Units Sold × Product Cost.
- Gross Profit = Revenue − Cost of Goods Sold.
- Gross Profit Margin = Gross Profit ÷ Revenue.
- Low stock is defined as 10 units or fewer.
- High sales are defined as more than 100 units sold.
- Inventory analysis reflects the available stock-on-hand snapshot, not historical stock movements.
- The dataset does not provide purchase orders, replenishment history, returns or stock movement records; therefore, true inventory reconciliation and historical stock-out analysis are outside the scope of this project.

## 🔄 Methodology / Workflow

1. Imported raw retail sales and inventory data.
2. Cleaned and prepared the datasets in Python, including text standardisation, date conversion and data type checks.
3. Used SQL Server to perform data-quality checks, calculate sales and inventory metrics, and create reusable analytical views.
4. Connected Power BI to SQL Server, configured the data model and developed DAX measures.
5. Designed interactive dashboards for executive overview, sales performance and inventory analysis.
6. Documented business insights and recommendations.

## 🗄️ SQL Implementation

The project uses SQL Server to manage retail data and
prepare reusable analytical datasets.

Key implementations include:

- Relational database design with primary keys and linked sales/inventory records.
- Data-quality checks for missing identifiers and duplicate records.
- Sales performance analysis by product, category and store.
- Inventory status classification and stock-level analysis.
- Reusable SQL views for Power BI reporting.

### SQL Views

| View | Purpose |
|---|---|
| `vw_SalesSummary` | Combines sales, product and store information with revenue, cost and profit calculations. |
| `vw_InventoryStatus` | Classifies current inventory into stock availability categories. |
| `vw_SalesInventory` | Compares accumulated sales with current inventory by store and product. |
| `vw_MonthlySales` | Aggregates sales performance by month. |

## 🖥️ Dashboard Preview

### Executive Overview

<img width="1148" height="650" alt="Executive Overview Dashboard" src="https://github.com/user-attachments/assets/59392aea-7fcf-4757-a336-dafc9176a57c" />

*Executive Overview Dashboard – Consolidated business KPIs for performance monitoring and decision support.*

### Sales Performance

<img width="1136" height="650" alt="Sales Performance Dashboard" src="https://github.com/user-attachments/assets/1ef79b79-576a-47ac-ac57-83a334c7c684" />

This dashboard examines retail sales performance through multiple dimensions, including the top 10 products by revenue, profit by product category, revenue and profit across stores, category-level profit margins, and monthly revenue and profit trends. It enables users to identify high-performing products and stores, compare category profitability, and monitor financial performance over time.

**Key visualisations:**
- Top 10 products by revenue
- Profit by product category
- Revenue and profit by store
- Profit margin by product category
- Revenue and profit by product category
- Monthly revenue and profit trends

### Inventory Analysis

<img width="1146" height="592" alt="Inventory Analysis Dashboard" src="https://github.com/user-attachments/assets/216e2c56-2830-4b46-815d-6c8ee38703e2" />

This dashboard provides an overview of inventory value, stock availability and inventory distribution across product categories and store locations. It highlights low-stock and out-of-stock records, compares stock levels between stores, and identifies where inventory requires attention. The analysis supports stock monitoring and informed replenishment planning.

**Key visualisations:**
- Inventory value records
- Stock on hand records
- Low-stock records
- Out-of-stock records
- Inventory status distribution
- Inventory value by product category
- Stock on hand by store
- Low-stock records by store

### Business Insights

<img width="1100" height="618" alt="Business Insights Dashboard" src="https://github.com/user-attachments/assets/b5b442b5-d65e-4111-b8a6-356a8a6fff5d" />

This section translates the sales and inventory analysis into practical business insights. It evaluates category performance, compares store performance, examines sales trends and highlights inventory management opportunities. The findings inform recommendations aimed at improving business performance monitoring and inventory management.

**Key focus areas:**
- Category performance
- Store performance
- Sales trends
- Inventory management

## 💡 Key Results / Insights

- **Category Performance:** Toys generated the highest overall revenue ($5.09M) and gross profit ($1.08M) with a 21.19% margin. However, Electronics achieved the highest gross profit margin at 44.57%.
- **Store performance:** Maven Toys Ciudad de Mexico 2 was the top-performing store, generating approximately $550K in revenue and $170K in gross profit (30.91% gross margin).
- **Sales Trends:** Revenue peaked in April 2022 ($681,073) and again in March 2023 ($883,516). During this same timeframe, profit increased from $190,099 to $231,909.
- **Inventory Management:** Inventory risks are highly localized. Low-stock records (10 units or fewer) were highest at Maven Toys Ciudad de Mexico 1 and Saltillo 1 (19 records each). Out-of-stock records were highest at La Paz 1 and Mexicali 2 (5 records each). Maven Toys Guanajuato 1 had the lowest total stock on hand (367 units).

## ✅ Recommendations

- Investigate High-Margin Categories: Investigate the pricing and product mix for Electronics to understand its high margin, while continuing to grow Toy sales without sacrificing overall profitability.
- Replicate Top Store Success: Investigate the product mix, sales patterns, and inventory practices at Maven Toys Ciudad de Mexico 2 to identify strategies that can be replicated across other stores.
- Leverage Seasonal Trends: Investigate the factors behind the March 2023 peak (e.g., product demand, promotions, seasonality) and use these historical trends to support future sales, staffing, and inventory planning.
- Prioritize Inventory Replenishment: Prioritize product-level stock reviews at stores with low or zero inventory (especially La Paz 1, Mexicali 2, Saltillo 1, and Ciudad de Mexico 1). Align replenishment decisions with sales demand to reduce potential stock shortages.

## ▶️ How to Reproduce

### Prerequisites

- Python 3.9+
- SQL Server
- SQL Server Management Studio (SSMS)
- Power BI Desktop

### 1. Clone the repository

```bash
git clone https://github.com/KAT2165/Retail-Sales-Inventory-Analysis.git
cd Retail-Sales-Inventory-Analysis
```

### 2. Obtain the dataset

Download the Mexico Toy Sales dataset from [Maven Analytics – Mexico Toy Sales Dataset](https://mavenanalytics.io/data-playground)

Place the required CSV files in the appropriate data directory, following the instructions in `data/README.md`.

### 3. Prepare the data

Run the Python scripts in the `python/` directory in sequence:

- Data profiling
- Data cleaning
- Data quality checks
- Reporting pipeline

### 4. Execute the SQL scripts

Open SQL Server Management Studio and execute the SQL scripts in the `sql/` directory in the documented order.

These scripts create the database tables, perform data-quality checks, conduct sales and inventory analysis, and generate reusable analytical views.

### 5. Open the Power BI dashboard

Open the `.pbix` file in the `powerbi/` directory.

Update the SQL Server connection settings to match your local environment and refresh the data.

## 🚀 Future Improvements

- Add demand forecasting to predict future inventory needs.
- Integrate automated low-stock and replenishment alerts.
- Include real-time or near-real-time inventory data feeds.
- Expand analysis with customer segmentation or market basket analysis.

## 📄 License and Data Attribution

### Project Code
The original code, SQL scripts, analysis workflows and documentation in this repository are licensed under the MIT License.

### Dataset Attribution
This project uses the Mexico Toy Sales dataset provided by Maven Analytics.

The dataset remains the property of its respective owner or rights holder and is subject to its original licensing and usage terms.

This repository does not claim ownership of the original dataset. Please refer to the original dataset source for access, attribution and redistribution requirements.

### Disclaimer
This project was developed for educational and portfolio purposes. The analysis and recommendations are based on the available dataset and should not be interpreted as actual business performance reports from any company.
