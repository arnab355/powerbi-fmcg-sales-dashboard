# FMCG Sales Performance Dashboard (Power BI)

An interactive Power BI sales intelligence report built for a live analytics assessment, analyzing distributor sales value, tonnage, pricing, regional territories, and brand mix.

![Sales Dashboard Overview](assets/sales-dashboard.png)

## Key Highlights
- **Total Sales Value:** 298.10M
- **Total Sales Volume:** 676.32 Tons
- **Average Price / Ton:** 440.77K
- **Interactive Slicers:** Area (`area_name`), Territory (`teritorry_name`), Brand (`brand_name`), and Category (`category_name`)

## Dashboard Breakdown
- **KPI Cards:** Total Sales Value, Total Sales Ton, and Average Price Per Ton.
- **Time-Series Visuals:** Daily sales column and line charts to spot volume dips, peaks, and short-term trends.
- **Brand & Category Views:** Bar and donut breakdowns highlighting leaders such as **DIPLOMA** (181.13M / 60.76%) and **HAPPY COW** (31.05M / 10.42%).
- **Geographic View:** Territory ranking led by **Feni**, **Cumilla**, **Shantinagar**, and **Khilgaon**.

## Repository Contents
- `fmcg-sales-dashboard.pbix` — Power BI report file with data model, measures, and visuals.
- `assets/sales-dashboard.png` — Dashboard preview screenshot.
- `README.md` — Project documentation.

## Notes & Data Caveats
- Source column naming retains the dataset's original spelling (`teritorry_name`).
- If you still need to finish any remaining live-test deliverables (such as a dedicated forecast view or Excel/PivotTable parity checks), add them as separate pages or a `docs/` checklist.
