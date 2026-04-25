# Gym Chain Revenue Dashboard – Power BI

## Overview
Power BI dashboard designed to monitor and analyze revenue performance 
across a gym chain with multiple branches. Provides a clear view of 
total collection, member behavior, branch comparison and monthly trends.

## Features
- Total revenue and active member count
- Monthly revenue trend with decline detection
- Branch performance comparison (Palermo, Belgrano, Caballito)
- Revenue breakdown by membership plan (Premium vs Basic)
- Top member ranking by payment status
- Detailed transaction table filterable by month and branch

## Tools
- Power BI Desktop
- CSV files (data source)

## How to use
1. Download the full repository
2. Place all files in the same folder
3. Open the `.pbix` file in Power BI Desktop
4. If prompted, reconnect the data sources to the `.csv` files in your folder
5. Refresh the data

## Files
- `gimnasio_dashboard.pbix` — Power BI report
- `fechas.csv` — Date table
- `pagos.csv` — Payment transactions
- `socios.csv` — Members dataset
- `sucursales.csv` — Branches dataset
- `gimnasio_preview.pdf` — Dashboard preview (no Power BI required)

## Preview
![Summary](resumen_preview.png)
![Detail](detalle_preview.png)