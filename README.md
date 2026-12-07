<h1 align="center">Best Buy Laptop Catalog: Data Cleaning</h1>
 
<p align="center">
  Cleaning and restructuring a raw laptop catalog extract (specs and shelf prices) into an analysis-ready dataset for pricing and assortment analytics.
</p>
 
---
## Overview
 
The raw extract contains **1,303 laptop listings** with mixed formats, missing values, duplicates and implausible entries. This project cleans it into **1,243 listings with 16 fields**, ready for pricing analysis, catalog-quality checks or a price-prediction model.
 
All prices are in **Egyptian Pounds (EGP)** and were used exactly as they appear in the source (no conversion or rounding).
 
| | Raw file | Clean file |
|---|---|---|
| Rows | 1,303 | 1,243 |
| Columns | 12 (including an index column) | 16 |
| Missing values | 30 fully empty rows | 0 |
| Price range | EGP 9,271 to 324,955 | unchanged |
 
## Repository contents
 
| File | Description |
|---|---|
| `data-cleaning-notebook_BestBuy.ipynb` | Full cleaning notebook with exploration, issue log and every fix |
| `laptopData.csv` | Raw catalog extract (input) |
| `laptop_clean_dataset.csv` | Cleaned dataset (output) |
| `BestBuy_Laptop_Data_Cleaning_Report.pdf` | 5-page report with results and a summary of the work |
| `best_buy.webp` | Logo used in this README |
 
## What was cleaned
 
Issues were handled in this order: completeness, structure, validity, accuracy, consistency.
 
| Area | Issue | Action |
|---|---|---|
| Completeness | 30 fully empty rows, 29 exact duplicates | Removed |
| Completeness | Storage value `?` | Set to 1TB HDD after a manual spec check |
| Validity | Screen size `?` | Set to 15.6 in after a manual spec check |
| Validity | Weight of 0.0002 kg, five weights far above the real spec, one `?` | Replaced with verified values; `?` filled with the median weight for the same screen size |
| Accuracy | RAM values that conflict with the model spec | Corrected after a manual check |
| Consistency | Company `Vero` (an Acer model line) | Relabelled Acer |
| Consistency | `Netbook` type | Merged into Notebook |
| Consistency | Screen sizes entered in cm | Converted to inches |
| Consistency | One Android listing on a Lenovo 2-in-1 | Row removed |
| Consistency | OS versions (`Windows 10`, `Mac OS X`, ...) | Reduced to the OS family |
| Structure | Mixed text in screen resolution, CPU and memory | Split into separate numeric and categorical columns |
 
## Clean dataset schema
 
| Column | Type | Description |
|---|---|---|
| `Company` | text | Laptop brand |
| `TypeName` | category | Notebook, Ultrabook, Gaming, 2 in 1 Convertible, Workstation |
| `Inches` | float | Screen size in inches |
| `Weight` | float | Weight in kg |
| `screen_resolution` | text | For example `1920x1080` |
| `display_type` | text | HD, Full HD, Quad HD or 4K |
| `processor_speed` | float | CPU clock speed in GHz |
| `processor_brand` | text | Intel, AMD or Samsung |
| `processor_type` | text | For example `Core i5 7200U` |
| `ssd_storage`, `hdd_storage`, `flash_storage`, `hybrid_storage` | int | Storage in GB per type (TB converted) |
| `ram` | int | RAM in GB |
| `os` | text | windows, macos, linux, chrome or no |
| `Price` | float | Shelf price in EGP |
 
## Key findings
 
- **Entry-level dominates:** Notebooks are 57% of listings, with a median price of EGP 36,763 versus EGP 79,920 for Ultrabooks.
- **Memory is the strongest price signal:** price correlates 0.74 with RAM and 0.67 with SSD capacity.
- **Display quality moves price sharply:** median price rises from EGP 26,102 (HD) to EGP 59,567 (Full HD) and EGP 121,203 (4K).
- **Concentrated range:** Lenovo, Dell, HP and Asus make up 78% of the catalog; 86% of laptops ship with Windows.
 
See the PDF report for charts and the full brand breakdown.
 
## How to run
 
```bash
pip install pandas numpy jupyter
jupyter notebook data-cleaning-notebook_BestBuy.ipynb
```
 
Keep `laptopData.csv` in the same folder as the notebook. Running all cells writes `laptop_clean_dataset.csv` next to it. The first cell lists files under `/kaggle/input`; it prints nothing outside Kaggle and can be ignored.
 
## Known open items
 
These are left as they are in the data and recommended for review at the source:
 
- Three weights above 5 kg (5.8, 6.2 and 11.1 kg); the 11.1 kg Asus Ultrabook is probably 1.11 kg.
- Four screen sizes that convert to 9.4 to 10.7 inches look like typos.
- One duplicate pair (Toshiba Notebook, 13.3 in) was not caught by the duplicate step.
- A code comment says one Acer notebook should have 8 GB of RAM, but the code sets 4 GB.
- GPU is explored in the notebook but is not part of the 16 output fields.
 
## Tools
 
Python, pandas, NumPy, regular expressions, Jupyter.
 
## Disclaimer
 
This is a portfolio and sample project. Best Buy and the Best Buy logo are trademarks of their respective owner; this project is not affiliated with or endorsed by Best Buy. Corrections for weight, RAM and screen size were made by looking up published model specs and should be re-verified before any business use.
