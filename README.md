# AI-Assisted Retail Sales Analysis & Interactive Dashboard (Power BI)

![Retail Sales Performance Dashboard Mockup](report/charts/dashboard_mockup.png)

> **Individual Data Analytics Project (FY 2025)** — End-to-end retail sales analysis using **Microsoft Power BI Desktop**, **Excel**, **Power Query**, and **AI-assisted analytics (Google Gemini / ChatGPT)**.

---

## Executive KPI Summary (FY 2025 — Verified)

| Metric | Value | Notes |
|---|---:|---|
| **Total Sales** | `$76,252.45` | 350 verified orders (cleaned from 362 raw rows) |
| **Total Profit** | `$24,463.95` | `32.08%` overall gross profit margin |
| **Total Quantity** | `831` | Units sold across 20 unique SKUs |
| **Total Orders** | `350` | `$217.86` average order value (AOV) |

---

## Key Business Insights

1. **Revenue Leader ≠ Profit Leader:** **Electronics** leads revenue (`$33,117.68`, `43.43%` share), but **Furniture** generates more total profit (`$8,185.91` vs. `$8,146.68`). **Office Supplies** achieves the highest margin (`46.71%`) and highest unit volume (`347` units).
2. **Sharp Q4 Seasonality:** **Q4 (Oct–Dec)** contributes `$25,546.37` (`33.5%` of annual sales). **December peaks at `$10,226.61`**, which is **2.34× June's trough (`$4,362.51`)**.
3. **Regional Concentration:** **West (`$26,553.61`)** and **North (`$22,775.90`)** drive **`64.69%`** of revenue, while **South lags at `$10,127.44` (`13.28%`, `58` orders)** — `61.9%` below West.

### Top Recommendations
- **Bundle high-margin Office Supplies** (`46.7%` margin) with flagship Electronics & Furniture SKUs to lift blended basket margin.
- **Rebalance promos toward Q2 (Apr–Jun)** and audit South-region discounting/reach to lift orders from `58` toward East's `81` (`~+$4,000` incremental revenue potential).

---

## Repository Structure

```text
retail-sales-powerbi-project/
├── data/
│   ├── Retail_Sales_Dataset.xlsx     # Raw Excel dataset (Sales, Products, Data_Dictionary)
│   ├── Sales.csv                     # Raw Sales CSV backup (362 rows -> 350 clean)
│   ├── Products.csv                  # Raw Products CSV backup (21 rows -> 20 clean)
│   └── verified_metrics.json         # Independently validated KPI & breakdown totals
├── powerbi/
│   ├── PowerQuery_and_DAX.md         # Copy-paste M code, Star Schema, DAX & layout guide
│   └── Retail_Analytics_Theme.json   # Importable Power BI visual theme (JSON)
├── dashboard/
│   └── Interactive_Dashboard_Preview.html  # Live browser preview with working slicers
├── report/
│   ├── Project_Report.md             # Full submission report & 5 documented AI prompts
│   ├── Project_Report.html           # Print-to-PDF-ready executive report
│   └── charts/                       # High-res charts generated from verified data
└── Retail_Sales_Dashboard.pbix       # <-- Save final .pbix here from Power BI Desktop
```

---

## Quick Interactive Preview & Report
- **Live Interactive Dashboard:** Open [`dashboard/Interactive_Dashboard_Preview.html`](dashboard/Interactive_Dashboard_Preview.html) in any browser to test the **Region** and **Product Category** slicers.
- **Full Written Report & AI Prompt Log:** Read [`report/Project_Report.md`](report/Project_Report.md) or open [`report/Project_Report.html`](report/Project_Report.html) (`Ctrl+P → Save as PDF`).
- **Build the `.pbix` in Power BI Desktop:** Follow [`powerbi/PowerQuery_and_DAX.md`](powerbi/PowerQuery_and_DAX.md) (copy-paste M code + DAX + import [`powerbi/Retail_Analytics_Theme.json`](powerbi/Retail_Analytics_Theme.json)).

---

## Data Cleaning & Model Summary
- **Power Query Cleaning:** Removed `8` exact duplicate rows (`Sales`) and `1` duplicate product (`P012`), filtered `4` null `Region` rows, trimmed/capitalized `Region` (`6` cells) & `Product Category` (`2` cells), fixed text data types (`Order Date`, `Unit Price`), and recalculated `4` missing `Sales Amount` cells via `Quantity * Unit Price`.
- **Star Schema Relationship:** `Sales[Product ID]` (`*`) → `Products[Product ID]` (`1`), Single cross-filter direction, Active.
- **DAX Measures:** `Total Sales`, `Total Profit`, `Total Quantity`, `Total Orders` (`DISTINCTCOUNT` — verified after catching `COUNT` limitation in AI output), plus bonus `Profit Margin %` and `Average Order Value`.

---

## Submission Rubric Checklist (100 Marks)
- [x] Business Understanding & Data Import (10)
- [x] Data Cleaning & Transformation in Power Query (15)
- [x] Data Modeling & Relationships (10)
- [x] DAX Calculations & KPIs (15)
- [x] Data Visualization & Interactive Dashboard — 4 KPIs, 3 charts, 2 slicers (20)
- [x] AI-Assisted Analytics & Responsible AI — 5 documented & verified prompts (15)
- [x] Business Insights & Recommendations — 3 insights, 2 recommendations (10)
- [x] Report Design & Presentation Quality (5)
- [ ] Add final `Retail_Sales_Dashboard.pbix` saved from Power BI Desktop
