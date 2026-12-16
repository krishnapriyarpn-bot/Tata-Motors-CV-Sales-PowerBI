# Tata Motors Commercial Vehicle Sales Intelligence (Power BI)

![Dashboard Preview](dashboard_preview.png)

## Project Overview
An interactive Power BI dashboard analyzing **Tata Motors Limited's** monthly Commercial Vehicle (CV) sales performance across **August – November (2025 vs. 2026 YoY)**, built directly from official NSE India monthly press releases.

## Key Business Insights
- **Overall Growth:** Combined CV volume grew from **139K units** (Aug–Nov 2025) to **185K units** (Aug–Nov 2026), representing a **~33.1% YoY expansion**.
- **Peak Momentum:** Monthly sales peaked in **September 2026 at 51K units** (up from 36K in September 2025).
- **Segment Leadership:** **SCV Cargo & Pickup** remained the primary volume driver (115K units across the tracked periods, ~35% share), followed by **HCV Trucks** (87K units, ~27% share).

## Data Engineering & Power Query Workflow
- **PDF Extraction:** Extracted structured sales tables from multi-month NSE press release PDFs.
- **Data Normalization:** Filtered out subtotal rows (`Total CV Domestic`, `Total CV`) to prevent double-counting, unpivoted monthly columns into a unified vertical schema (`vehicle`, `months_year`, `sales_units`), and standardized column headers across queries.
- **Date Parsing & Deduplication:** Split and reconstructed text month-year labels into proper `Date` types and removed overlapping comparative rows across sequential press releases.

## Tools Used
- **Power BI Desktop** (Power Query M, Data Modeling, Interactive Visuals)
- **Data Source:** National Stock Exchange of India (NSE) Corporate Filings

## Disclaimer
This dashboard is an independent, non-commercial portfolio project created solely for educational and data visualization demonstration purposes. All underlying sales figures are sourced from publicly available National Stock Exchange of India (NSE) corporate filings. The Tata Motors name, logo, and trademarks belong to Tata Motors Limited / Tata Sons Private Limited; this project is not affiliated with, endorsed by, or sponsored by Tata Motors.

*Designed & Developed by Krishna Priya R*
