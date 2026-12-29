# FMCG Sales Performance Dashboard (Power BI)

An interactive Power BI sales intelligence report analyzing distributor sales value, tonnage, pricing, territory rankings, and brand mix across unfiltered and cross-filtered views.

## Summary Comparison

| View / Filter | Total Sales Value | Total Sales Ton | Avg Price Per Ton | Key Standout |
| :--- | ---: | ---: | ---: | :--- |
| **Unfiltered Overview** | 298.10M | 676.32 | 440.77K | DIPLOMA leads (181.13M / 60.76%), followed by HAPPY COW (31.05M / 10.42%) |
| **Area: Cumilla** | 84.62M | 195.34 | 433.21K | DIPLOMA accounts for 51.47M (60.82%); Feni & Cumilla lead territories |
| **Cumilla \| Laksham \| BISCUIT** | 346.53K | 1.47 | 236.24K | BELLEAME-HD (175.93K / 50.77%), BELLEAME-SD (127.12K / 36.68%) |

## Dashboard Previews

### 1. Full Overview (Unfiltered)
![Sales Dashboard Overview](assets/sales-dashboard.png)

### 2. Regional View — Area: Cumilla
![Sales Dashboard — Cumilla](assets/sales-dashboard-cumilla.png)

### 3. Drill-Down View — Area: Cumilla | Territory: Laksham | Category: BISCUIT
![Sales Dashboard — Laksham & Biscuit](assets/sales-dashboard-laksham-biscuit.png)

## Interactive Slicers & Visuals
- **Slicers:** `area_name`, `teritorry_name`, `brand_name`, `category_name`
- **KPI Cards:** Total Sales Value, Total Sales Ton, Avg Price Per Ton
- **Charts:** Daily sales column and line charts, brand bar & donut charts, and territory bar chart

## Repository Structure
- `fmcg-sales-dashboard.pbix` — Power BI report, data model, and DAX measures
- `assets/sales-dashboard.png` — Unfiltered dashboard capture
- `assets/sales-dashboard-cumilla.png` — Cumilla-filtered capture
- `assets/sales-dashboard-laksham-biscuit.png` — Laksham + Biscuit drill-down capture
- `README.md` — Project documentation

## Notes & Caveats
- Source column names retain the dataset's original spelling (`teritorry_name`).
- Raw source workbooks (`.xlsx`) are excluded from the repository to keep it lightweight.
