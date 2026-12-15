# Retail Analytics: Superstore Sales Performance Dashboard (2015-2018)

**Author:** Anirudh God, B.Tech CSE, ABES Engineering College

**Business question:** Which regions, products and months generate the most sales, with multi-line orders never counted twice?

## Folder layout
| Path | Purpose |
|---|---|
| `Source/build.py` | Cleans `train.csv`, builds dimension tables, validates via SQLite, writes CSVs and `Dashboard.html` |
| `Source/template.html` | Dashboard template (filters, KPIs, monthly trend, top 10 products, region drill-down) |
| `Source/schema.sql`, `views.sql` | Oracle tables and the `sales_detail` view |
| `Source/load.py` | Loads the CSVs into Oracle and verifies 9,800 lines / 22,615,367,827 ten-thousandths |
| `Source/queries.sql` | KPI reconciliation, top 10, monthly change, regional drill-down |
| `PowerBI/Measures.dax`, `README.md` | DAX measures and rebuild steps |

## Data
Download `train.csv` from Rohit Sahoo's *Superstore Sales Dataset* on Kaggle and place it in `Source/` (not committed).

## Run
```bash
cd Sales_Project/Source
python -m pip install -r requirements.txt
python build.py          # writes detail.csv, monthly.csv, ranking.csv, regional.csv, exceptions.csv, audit.txt, Dashboard.html
python load.py           # optional: Oracle load (fresh schema)
```
Then run `queries.sql` in SQL Developer and compare with the CSV outputs.

## Expected results (from the report)
9,800 lines, $2,261,536.78 sales, 4,922 orders, 793 customers, average order $459.48.
West leads ($710,220); 2018 sales $722,052 (+20.3% on 2017); Nov 2018 peak $117,938.

## Status
Python + SQLite verified locally. Oracle and Power BI: unverified until run.
