# E-Cycles Sales Analytics Dashboard

## Overview

This Power BI dashboard analyzes sales order data for an electric cycle company operating across India. The business needed visibility into order distribution across sales channels, geographic regions, and product variants. The dashboard provides a consolidated view of key order metrics to help stakeholders track performance, identify top markets, and understand product mix.

## Dataset Information

**Source:** `EM_Data.csv` — transactional order records from the company's sales operations.

| Attribute | Value |
|-----------|-------|
| Total Records | **6,436 orders** |
| Columns | **6** |
| Missing Values | None (complete data) |
| Time Period | FY 2023-24 to early FY 2025-26 (inferred from `order_id` prefixes) |

**Columns:**

| Column | Data Type | Description | Role |
|--------|-----------|-------------|------|
| `order_id` | String (Categorical) | Unique order identifier with period/channel encoding | Dimension |
| `ecom_type` | String (Categorical) | Sales platform/channel (Amazon, Flipkart, B2B, Website, etc.) | Dimension |
| `pin_code` | Integer | Postal/ZIP code of delivery location | Dimension |
| `state` | String (Categorical) | Delivery state (40 states/UTs) | Dimension |
| `city_name` | String (Categorical) | Delivery city (1,122 unique cities) | Dimension |
| `product_name` | String (Categorical) | Product variant name (112 unique variants) | Dimension |

**Key Business Dimensions (Top Values):**

| Dimension | Top Values |
|-----------|------------|
| Sales Channels | Amazon (67.3%), Flipkart (20.2%), B2B (4.8%), Website (3.2%), End Customer (3.8%) |
| States | Maharashtra (857), Karnataka (790), West Bengal (726), Tamil Nadu (495), UP (469) |
| Cities | Bangalore (507), Pune (301), Mumbai (249), Hyderabad (153), Delhi (147) |
| Product Series | X1 Series (51.6%), T-Rex Series (19.3%), X2 Series (10.7%), Doodle (6.4%), Lil E (4.6%) |

> **Note:** The dataset contains order metadata only (no revenue, quantity, pricing, or customer fields). All analysis is based on **order counts** aggregated across dimensions.

## Data Processing

> **Assumption:** Since the `.pbix` file is a live-connection report (connected to a cloud-hosted dataset), the exact Power Query steps are not locally available. The following processing steps are inferred from column references in the report layout JSON and from analysis of the raw CSV.

| Step | Description |
|------|-------------|
| **Data Import** | CSV loaded into Power Query; table named `Sheet1` by default |
| **Product Model Extraction** | Derived `Product_Model` column from `product_name` (e.g., "X1", "X2", "T-Rex", "Doodle V4", "Lil E") |
| **Color Category Extraction** | Derived `Colour` column from `product_name` (e.g., "Cool", "Bright", "Dark", "Light" categories) |
| **City Name Normalization** | Derived `New_city_name` — possibly cleaned/standardized city names for map visual |
| **State Name Standardization** | Minor inconsistencies found in raw data: `ODISHA`/`ORISSA`, `JAMMU AND KASHMIR`/`JAMMU & KASHMIR` — likely standardized during import |
| **Data Type Assignment** | String columns cast as text; `pin_code` as integer |
| **Duplicate Handling** | 84 duplicate `order_id` entries exist (possible multi-item orders) — handled via distinct count or row-level filtering |

## Power BI Development Process

### 1. Data Import
- CSV file imported into Power BI Desktop as the source table.
- Table auto-named `Sheet1` in the data model.

### 2. Data Cleaning in Power Query
- Inferred column extraction: `Product_Model`, `Colour`, and `New_city_name` added using string parsing functions on `product_name`.
- State name inconsistencies resolved.
- Duplicate `order_id` entries reviewed (84 found, representing ~1.3% of data).

### 3. Data Modeling
- The report connects to a **cloud-hosted dataset** (published to Power BI Service), not a local model.
- No additional relationships required — single-table model.
- Created from Power BI Service release **2024.07**.

### 4. DAX Calculations
- No custom DAX measures were found in the local report file; all aggregations use implicit measures (auto-generated Count, CountNonNull) from the dataset.

### 5. KPI Creation
KPIs are implemented as **Card visuals** with implicit aggregations:
- **Total Orders:** `Count(order_id)` = 6,436
- **Cities Covered:** `Count(city_name)` 
- **Product Models:** `Count(Product_Model)` 

### 6. Visualization Design
- Layout structured with a top banner (title + KPI cards with icons), followed by the geographic map, bar charts, and a pie chart.
- Theme: **CY24SU06** (Power BI default modern theme, June 2024).
- Font: **Times New Roman** used consistently across visuals.
- Drop shadows enabled on charts for visual depth.

### 7. Dashboard Optimization
- Top N filters applied: states limited to top 5 (with >200 orders threshold), products limited to top 3.
- Drill-filtering enabled for cross-visual interactions.
- Grayscale map theme used for clean geographic presentation.

## Dashboard Features

| Feature | Description |
|---------|-------------|
| **Title Header** | "E-Cycles Sales Dashboard" with brand-aligned typography |
| **KPI Cards** | Three metric cards with contextual icons: Orders, Cities, Models |
| **Geographic Map** | State-wise order distribution with bubble sizing |
| **State Performance** | Horizontal bar chart — top 5 states by order volume |
| **Product Analysis** | Horizontal bar chart — top 3 product models by orders |
| **Category Breakdown** | Pie/donut chart — order share by color category (Cool, Bright, Dark, Light) |
| **Cross-Filtering** | Clicking any visual filters all others dynamically |

## Visualizations Used

| Visualization | Purpose |
| ------------- | ------- |
| Card | Display **Total Orders** count (6,436) |
| Card | Display **Cities Covered** metric |
| Card | Display **Product Models** metric |
| Map | Show **Sales Distribution by State** — bubble size = order volume |
| Clustered Bar Chart | Highlight **Top 3 States Sales** (top 5 states filtered to orders > 200) |
| Clustered Bar Chart | Highlight **Top 3 Products by Sales** (top 3 product models) |
| Pie/Donut Chart | Show **Sales Share By Category** — percentage split by color category |
| Image | Decorative icons for KPI cards (clipboard, cityscape, bicycle) |
| Text Box | Dashboard title header |

## Key Insights

Based on the dataset analysis and dashboard visualizations:

1. **Amazon Dominance** — Two-thirds of all orders (4,333 / 67.3%) come through Amazon, across multiple sub-channels. Flipkart accounts for another 20.2%. B2B and direct sales make up the remaining ~12%.

2. **Geographic Concentration** — The top 5 states (Maharashtra, Karnataka, West Bengal, Tamil Nadu, Uttar Pradesh) account for ~52% of all orders. Bangalore alone contributes 7.9% of nationwide volume.

3. **X1 Series Leads Product Portfolio** — The X1 series represents over half (51.6%) of all orders. The single variant "X1 Ocean Blue" alone accounts for ~30% of total orders.

4. **Wide Geographic Reach** — Orders span 40 Indian states/UTs and 1,122 cities, including remote regions (Lakshadweep, Andaman & Nicobar, Ladakh) and international (Bhutan — 9 orders), indicating broad distribution capability.

5. **Color Preference Variation** — The pie chart shows distinct preferences across color categories (Cool, Bright, Dark, Light), which can guide inventory planning and marketing.

6. **Data Quality Considerations** — Inconsistent state naming (Odisha vs Orissa), duplicate order IDs (84), and product name formatting inconsistencies suggest room for process improvement at the data entry level.

## Tech Stack

- **Power BI Desktop** (Version 2.131.57.0, June 2024)
- **Power Query** (M Language) — data transformation and column derivation
- **Power BI Service** — dataset hosting and report distribution
- **DAX** — implicit and explicit aggregation measures
- **CSV Dataset** — source data in flat file format

## Project Structure

```text
ElectricCycleSalesDashboard/
│
├── EM_Data_Analytics.pbix   # Power BI report (live connection to cloud dataset)
├── EM_Data.csv              # Raw order dataset (6,436 records, 6 columns)
└── README.md                # Project documentation
```

## How to Use

1. **Open the PBIX file** in Power BI Desktop (requires Power BI Desktop installed).
2. The report connects to a **published cloud dataset** — you will need appropriate workspace access or replace the data source with the local CSV.
3. To use the local CSV instead:
   - Go to **Home > Transform Data > Data Source Settings**
   - Change the source to point to `EM_Data.csv` in this folder
   - Reapply any Power Query transformations as needed
4. Navigate the single-page dashboard — all visuals are cross-filter enabled.
5. Click any data point to filter other visuals dynamically.

## Screenshots

<!-- Add screenshots below once available -->

### Dashboard Overview
<!-- ![E-Cycles Sales Dashboard Overview](screenshots/dashboard_overview.png) -->

*Replace the placeholder path with an actual screenshot of the dashboard for your portfolio.*

## Future Improvements

- Integrate **revenue and pricing data** to move from order-count analysis to revenue/sales value analysis.
- Add a **time-series component** by extracting dates from `order_id` to show order trends over months/quarters.
- Create **drill-through pages** for state-level and product-level deep dives.
- Implement **AI visuals** (decomposition tree, key influencers) to identify drivers of order volume.
- Add a **slicer panel** for dynamic filtering by channel, state, and product series.
- Publish to **Power BI Service** with scheduled refresh for real-time monitoring.
- Build a **mobile-optimized layout** for on-the-go access by field sales teams.
