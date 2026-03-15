# Global Sales Performance & Revenue Intelligence Dashboard

## 📊 Project Overview
This Power BI project provides a comprehensive analysis of sales performance for a global B2B company. The dashboard transforms raw sales pipeline data into actionable insights, allowing stakeholders to track revenue trends, agent efficiency, and market penetration across different industry sectors.

## 🚀 Key Insights
- **Revenue Growth:** Analyzed $21M in total revenue with a deep dive into yearly growth trends.
- **Top Performers:** Identified lead sales agents and managers driving the highest volume and value.
- **Market Segmentation:** Discovered that the **Retail** and **Medical** sectors are the primary revenue drivers.
- **Product Analysis:** Evaluated the performance of different product series (GTX vs. MG), identifying the "GTX Pro" as the high-value flagship product.

## 🛠️ Technical Stack
- **Tool:** Power BI Desktop
- **Data Modeling:** Star Schema (Fact table connected to 3 Dimension tables).
- **DAX Measures:** 
  - `Total Revenue = SUMX('sales_pipeline', RELATED('products'[sales_price]))`
  - `Average Order Value = DIVIDE([Total Revenue], [Order Volume], 0)`
  - `Order Volume = COUNTROWS('sales_pipeline')`
- **Data Cleaning:** Power Query (Transforming data types, promoting headers, and cleaning geographic locations).

## 📐 Data Model (Star Schema)
The project utilizes a robust Star Schema involving:
- **Fact Table:** `sales_pipeline` (Sales transactions and dates).
- **Dimension Tables:** `accounts` (Sectors and locations), `products` (Prices and series), and `sales_teams` (Agents and managers).

## 🖼️ Dashboard Preview
<p align="center">
  <img src="dashboard_preview.png" width="800" title="Sales Dashboard Preview">
</p>

## 📂 Project Structure
- `Sales_Performance_Intelligence.pbix`: The main Power BI file.
- `Data/`: Folder containing the raw CSV datasets used for the analysis.
- `Screenshots/`: Visual previews of the dashboard.

## 💡 How to Use
1. Download the `.pbix` file.
2. Open it using [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
3. Use the **Date Slicer** and **Manager Slicer** on the right sidebar to interact with the data.
