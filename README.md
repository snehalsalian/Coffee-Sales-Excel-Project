# ☕ Coffee Sales Dashboard — Excel Data Analysis Project
 
An end-to-end Excel data analysis project built on a dataset of 1,000+ coffee orders spanning multiple years and 3 countries. The project involved multi-sheet data integration, formula-driven transformation, pivot-based aggregation, and an interactive dashboard — built entirely within Excel without any external tools or scripts.
 
---
 
## 🗂️ Dataset Overview
 
The raw data was structured across 3 relational sheets, mirroring a normalized database schema:
 
- **Orders** — 1,000 transactional records containing Order ID, Date, Customer ID, Product ID, and Quantity. The majority of analytical fields were unpopulated and required formula-driven population.
- **Customers** — 1,000 customer records including Name, Email, Country, and Loyalty Card status, keyed by Customer ID.
- **Products** — 48 product records across 4 coffee types, 3 roast types, and 4 size variants, keyed by Product ID.
 
---
 
## 🔧 Data Integration & Transformation
 
### XLOOKUP — Customer Data Retrieval
Used `XLOOKUP` to perform exact-match lookups against the `customers` sheet using `Customer ID` as the key, dynamically populating:
- Customer Name
- Email
- Country
- Loyalty Card status
 
### INDEX-MATCH — Product Data Retrieval
Used `INDEX-MATCH` combinations to retrieve product attributes from the `products` sheet using `Product ID` as the lookup key, populating:
- Coffee Type (abbreviated code)
- Roast Type (abbreviated code)
- Size
- Unit Price
 
`INDEX-MATCH` was chosen over `VLOOKUP` here due to its ability to look up values in any column regardless of position, making the formula more robust to column order changes in the source data.
 
### Derived Columns & Calculated Fields
- **Sales** — Computed as `Quantity × Unit Price` across all 1,000 rows
- **Coffee Type Name** — Used `IF` logic to map abbreviated coffee type codes (e.g., `Rob`, `Exc`, `Ara`, `Lib`) to their full names (Robusta, Excelsa, Arabica, Liberica)
- **Roast Type Name** — Similarly mapped roast type abbreviations (`L`, `M`, `D`) to Light, Medium, and Dark
 
---
 
## 📊 Pivot Table Analysis
 
Three pivot tables were constructed to enable multi-dimensional analysis of the cleaned dataset:
 
### 1. Total Sales Over Time

- Rows: Year and Month (Order Date)
- Columns: Coffee Type Name
- Values: Sum of Sales
- Enables time-series analysis of revenue trends broken down by product category across the full date range in the dataset

![Dashboard Page ](/images/TotalSales.png)
 
### 2. Sales by Country
- Aggregated total sales across 3 markets: United States, Ireland, and United Kingdom
- Used as the data source for a bar chart visualization on the dashboard

![Dashboard Page ](/images/CountrySales.png)
 
### 3. Top 5 Customers
- Ranked customers by total lifetime spend using pivot table sorting
- Highlights high-value customer segments useful for loyalty and retention analysis

![Dashboard Page ](/images/CustomerSales.png)
 
---
 
## 📈 Interactive Dashboard
 
The dashboard consolidates all three pivot table analyses into a single-page view, with the following components:

![Dashboard Page ](/images/Dashboard.png)
 
- **Line Chart** — Sales over time broken down by coffee type, revealing seasonal and annual trends
- **Bar Chart** — Country-level sales comparison
- **Bar Chart** — Top 5 customers by revenue
- **Slicers** — Connected to all pivot tables simultaneously, enabling cross-filtered, real-time exploration of the data across dimensions including:
  - Roast Type
  - Size
  - Loyalty Card status
 
All charts dynamically update in response to slicer selections, allowing non-technical users to explore the data across multiple dimensions without interacting with raw data or formulas.

 
---
 
## 🛠️ Excel Features & Techniques Used
 
- `XLOOKUP` for dynamic single-column lookups across sheets
- `INDEX-MATCH` for flexible multi-column product attribute retrieval
- `IF` statements for label mapping and data enrichment
- Pivot Tables with multi-level row grouping (Year → Month)
- Pivot Charts linked to pivot table data sources
- Slicers with cross-filtering across multiple pivot tables
- Structured data cleaning across a 1,000-row relational dataset
 
---