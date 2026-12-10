# 🛍️ Myntra Sales & Product Analytics Dashboard — Power BI

An end-to-end, **3-page interactive Power BI Business Intelligence Dashboard** built on **1,80,000+ Myntra order transactions** and **2,500+ product SKUs** (`01-Jan-2023` to `01-May-2025`). Designed with a modern **Neon Dark Glassmorphism UI**, the report transforms raw, inconsistent e-commerce CSV exports into executive-ready sales, inventory, brand, and regional insights.

🔗 **GitHub Repository:** [priyal-24/Myntra-Dashboard](https://github.com/priyal-24/Myntra-Dashboard)

## 🎥 Dashboard Demo Video

> *GitHub par `.mp4` recording embed karne ke liye apni video file ko GitHub README editor me drag-and-drop karein, ya repo me upload karke neeche link update karein:*

https://github.com/priyal-24/Myntra-Dashboard/blob/main/Myntra_Dashboard_Demo.mp4

## 📌 Table of Contents

1. [Project Objectives](#project-objectives)
2. [Dataset Overview](#dataset-overview)
3. [Data Cleaning & Power Query (ETL)](#data-cleaning--power-query-etl)
4. [Data Modeling (Star Schema)](#data-modeling-star-schema)
5. [Key DAX Measures](#key-dax-measures)
6. [Dashboard Walkthrough](#dashboard-walkthrough)
7. [Key Business Insights](#key-business-insights)
8. [Tools & Skills Demonstrated](#tools--skills-demonstrated)
9. [Project Folder Structure](#project-folder-structure)
10. [How to Use](#how-to-use)
11. [Author](#author)

## 🎯 Project Objectives

* **Unify & Clean Multi-Source Retail Data:** Resolve inconsistent brand casing/whitespace, mixed international date formats, and wide-format size inventory columns.

* **Track Executive Sales KPIs:** Monitor total order volume, net revenue (`₹ Cr`), month-over-month (MoM) momentum, and city-tier penetration.

* **Analyze Product & Inventory Health:** Evaluate SKU distribution across categories, size-wise stock availability (`XS`–`XL`), brand-level revenue leadership, order fulfillment split, and top-performing products.

* **Deliver Intuitive UX:** Provide seamless cross-page navigation between `Home Page`, `Sales Overview`, and `Product Analysis` with synchronized multi-select slicers.

## 📂 Dataset Overview

| File Name | Records | Granularity & Purpose | 
| ----- | ----- | ----- | 
| `myntra_orders_master.csv` | 1,80,000 | Master order-level transactions (`Order_ID`, `SKU`, `Brand_Name`, `Category`, `Gender`, `Order_Date`, `Delivered_Date`, `City`, `City_Tier`, `Order_Status`, `Quantity`, `GMV`, `Discount`, `Net_Revenue`, `Payment_Mode`) | 
| `myntra_product_catalog.csv` | 2,500 | Master SKU catalog with `Base_Price`, `Season`, and size-wise inventory (`XS`, `S`, `M`, `L`, `XL`) | 
| `myntra_web_catalog.csv` | 2,500 | Online customer engagement metrics (`Web_Rating`, `Review_Count`) mapped by `SKU` | 
| `myntra_summer_orders.csv` / `winter` / `festive` | 45,000 each | Seasonal order subsets already consolidated within `myntra_orders_master.csv` (validated to prevent double-counting) | 

## 🧹 Data Cleaning & Power Query (ETL)

Before building visuals, raw data anomalies were resolved in **Power Query Editor**:

1. **Brand Name Standardization (`myntra_orders_master`)**

   * Raw data contained 28 inconsistent brand variants (e.g., `" Adidas "`, `"ADIDAS"`, `"Levis"`).

   * Applied **Trim** → **Capitalize Each Word** → **Replace Values** (`Hrx` → `HRX`, `H&m` → `H&M`, `Levis` → `Levi's`, `Us Polo` → `US Polo`) to cleanly consolidate into **10 canonical brands**.

2. **Multi-Format Date Parsing (`Order_Date`)**

   * `Order_Date` contained three mixed formats (`YYYY-MM-DD`, `MM/DD/YYYY`, and `DD-MM-YYYY`), causing locale conversion errors.

   * Built a lossless custom Power Query M formula achieving **100% Valid / 0% Error** across all 1,80,000 rows:

     ```
     if Text.Contains([Order_Date], "/") then Date.FromText([Order_Date], "en-US")
     else if Text.Length([Order_Date]) = 10 and Text.At([Order_Date], 2) = "-" then Date.FromText([Order_Date], "en-IN")
     else Date.FromText([Order_Date])
     
     
     
     
     ```

3. **Size-Wise Inventory Unpivoting (`Product_Sizes`)**

   * Duplicated `myntra_product_catalog` into `Product_Sizes` and applied **Unpivot Columns** across `XS`, `S`, `M`, `L`, `XL` → creating `Size` and `Inventory_Units` (`Whole Number`) while keeping `SKU` unique in the master product dimension.

### 📸 Power Query (ETL) Preview
![Power Query ETL Preview](Output/power_query.png)

## 🗂️ Data Modeling (Star Schema)


A clean **1-to-Many Star Schema** connects dimensions to fact tables, ensuring slicers filter the relevant report pages accurately:

* **`myntra_product_catalog[SKU]` (1)** ➔ **`myntra_orders_master[SKU]` (\*)**

* **`myntra_product_catalog[SKU]` (1)** ➔ **`Product_Sizes[SKU]` (\*)**

* **`DateTable[Date]` (1)** ➔ **`myntra_orders_master[Order_Date]` (\*)**

A dedicated **`DateTable`** was generated via DAX (`CALENDAR(DATE(2023, 1, 1), DATE(2025, 5, 31))`) with `Year`, `MonthYear`, and `MonthStart` columns for chronological continuous trendlines.

### 📸 Data Model (Star Schema)
![Data Model Star Schema](Output/data_model.png)

## 📐 Key DAX Measures (`_Measures`)

```
Total Orders = COUNTROWS(myntra_orders_master)

Total Orders Label = FORMAT([Total Orders], "#,##0")

Total Revenue = SUM(myntra_orders_master[Net_Revenue])

Revenue Cr = DIVIDE([Total Revenue], 10000000)

Total Products = DISTINCTCOUNT(myntra_product_catalog[SKU])

Total Products Label = FORMAT([Total Products], "#,##0")

Total Inventory = SUM(Product_Sizes[Inventory_Units])

Orders MoM Label =
VAR Curr = CALCULATE([Total Orders], DateTable[MonthStart] = DATE(2025, 4, 1))
VAR Prev = CALCULATE([Total Orders], DateTable[MonthStart] = DATE(2025, 3, 1))
VAR Pct = DIVIDE(Curr - Prev, Prev)
RETURN "vs Mar-2025: " & IF(Pct >= 0, "▲ ", "▼ ") & FORMAT(ABS(Pct), "0.0%")




```

## 📊 Dashboard Walkthrough

### 🏠 Page 1: `HOME PAGE`
![Myntra Dashboard Home Page](Output/Home.png)

* **Dashboard Welcome Section:** Introduces the Myntra Data Intelligence Dashboard with a branded welcome banner and the tagline *Explore. Analyze. Grow.*

* **Executive KPI Cards:** Shows Total Orders (`180,000`), Total Revenue (`₹ 118.90 Cr`), Total Products (`2,500`), and Total Customers (`1,80,000`), along with the displayed growth indicators.

* **Section Previews:** Provides visual introductions to `Sales Overview` and `Product Analysis`.

* **Sidebar Navigation:** Provides navigation areas for Home, Sales Overview, Product Analysis, and Filters.

* **Key Insights Strip:** Highlights the top customer (Mark Carter), most units sold (Bookshelf), highest-revenue product (Laptop), top region (East), top category (Electronics), and average transaction (`$916.77`).

### 🔹 Page 2: `SALES OVERVIEW`
![Sales Overview Dashboard](Output/Sales_Overview.png)

* **Interactive Left Slicers:** Multi-select checkbox filters for **Brand**, **Category**, and **City Tier** with a translucent dark-glass finish.

* **KPI & Sparkline Cards:**

  * **Total Orders (`180,000`)** with MoM indicator (`vs Mar-2025: ▼ 4.8%`) and a continuous monthly purple area sparkline.

  * **Total Revenue (`₹ 118.90 Cr`)** with MoM indicator (`vs Mar-2025: ▼ 3.2%`) and a continuous monthly green area sparkline.

* **Orders by City Tier (Donut Chart):** Visualizes order volume distribution across Tier 1, Tier 2, and Tier 3 cities.

* **Orders by Category (Clustered Column Chart):** Ranks all 13 product categories by order count.

* **Orders by Brand (Clustered Bar Chart):** Compares order volume across all 10 brands.

### 🔹 Page 3: `PRODUCT ANALYSIS`
![Product Analysis Dashboard](Output/Product_Analysis.png)

* **Product Distribution (Donut Chart):** Highlights SKU share across top categories alongside a **`Total Products: 2,500`** KPI card.

* **Size-Wise Inventory (Clustered Column Chart):** Tracks total stock units across `M`, `L`, `S`, `XS`, and `XL`.

* **Brand Performance — Revenue (Clustered Bar Chart):** Ranks top brands by net revenue in `₹ Cr`.

* **City Tier Analysis — Revenue (Clustered Column Chart):** Compares revenue contribution across `Tier 2`, `Tier 1`, and `Tier 3`.

* **Top 10 Products by Revenue (Table Visual):** Uses a `Top N = 10` visual filter sorted descending by `Total Revenue`, paired with a **neon pill `← Back to Sales Overview` navigation button**.

* **Order Status Distribution (Donut Chart):** Breaks down fulfillment health across `Delivered`, `Shipped`, `Returned`, and `Cancelled` with a **`Total Orders: 180,000`** summary card.

## 💡 Key Business Insights

1. **Tier 2 Cities Drive Nearly Half of Business:**

   * **Tier 2** leads with **49.97%** of orders (`89,951` orders | `₹ 59.33 Cr`), followed by **Tier 1** at **37.46%** (`67,425` orders | `₹ 44.64 Cr`) and **Tier 3** at **12.57%** (`22,624` orders | `₹ 14.93 Cr`).

2. **Kids & Footwear Dominate Order Volume:**

   * **Kids Wear** (`23.9K` orders) and **School Shoes** (`21.8K` orders) are the #1 and #2 highest-volume categories, ahead of **Face Wash** (`15.9K`) and **Lipstick** (`14.0K`).

3. **Nike Leads Both Volume & Revenue:**

   * **Nike** ranks #1 in orders (`19.6K`) and #1 in net revenue (`₹ 13.32 Cr`), closely followed by **Puma** (`₹ 12.54 Cr`), **HRX** (`₹ 12.50 Cr`), and **US Polo** (`₹ 12.45 Cr`).

4. **Core Size Demand Concentration:**

   * **Size M** holds the largest inventory (`497K` units), followed by **L** (`377K`) and **S** (`372K`), outpacing **XS** (`250K`) and **XL** (`249K`) across `1.75M` total catalog units.

5. **High Return & Cancellation Opportunity:**

   * Order statuses are evenly split (\~25% each across `Delivered`, `Shipped`, `Returned`, and `Cancelled`), signaling a major revenue-recovery opportunity by reducing the **\~50% combined return/cancellation rate**.

6. **Top Revenue-Generating SKUs:**

   * Individual high-value performers like **Face Wash Product 17 (Adidas)** (`160` orders, `₹ 19,61,809`) and **Perfume Product 391 (Roadster)** (`148` orders, `₹ 16,19,247`) anchor SKU-level revenue.

## 🛠️ Tools & Skills Demonstrated

* **Power BI Desktop** — Multi-page report design, custom neon glassmorphism UI, page navigation actions, Top-N visual filtering, dynamic card formatting.

* **Power Query (M)** — Multi-format date parsing, text normalization, column unpivoting, duplicate-free data consolidation.

* **DAX** — Star-schema calendar table, time-intelligence MoM % variance, formatted dynamic KPI labels.

## 📁 Project Folder Structure

```
02 - Myntra Dashboard/
├── Dataset/
│   ├── myntra_orders_master.csv
│   ├── myntra_product_catalog.csv
│   ├── myntra_web_catalog.csv
│   ├── myntra_summer_orders.csv
│   ├── myntra_winter_orders.csv
│   └── myntra_festive_orders.csv
├── Sample Dashboard Images/
├── Output/
│   ├── Home.png
│   ├── power_query.png
│   ├── data_model.png
│   ├── Sales_Overview.png
│   └── Product_Analysis.png
├── Myntra_Dashboard.pbix
├── Myntra_Dashboard_Demo.mp4
├── myntra_logo.png
└── Background.png
├── bar_chart.png
├── cube.png
├── filter.png
└── README.md



```

## 🚀 How to Use

1. Clone this repository:

   ```
   git clone https://github.com/priyal-24/Myntra-Dashboard.git
   
   
   
   ```

2. Open `Myntra_Dashboard.pbix` in **Power BI Desktop**.

3. Use the left sidebar (**Home Page / Sales Overview / Product Analysis**), **Brand / Category / City Tier** slicers, and the page-navigation controls (`Ctrl + Click` in Power BI Desktop) to explore the interactive report.

## 👩‍💻 Author

🔗 **GitHub:** <https://github.com/priyal-24/Myntra-Dashboard>

**Priyal Patel**

*Data Analytics Enthusiast | Power BI 

⭐ *If you found this project helpful, feel free to star the repository!*