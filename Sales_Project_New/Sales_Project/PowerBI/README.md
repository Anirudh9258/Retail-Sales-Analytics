# Power BI rebuild
1. Run `python build.py` in `Source/` to produce `detail.csv`.
2. In Power BI Desktop: Get data > Text/CSV > `detail.csv`, name the table **Retail**.
3. Add the measures from `Measures.dax`.
4. Build: 5 KPI cards (Sales, Orders, Customers, Average order, Lines); line chart (month_start x Sales);
   bar chart Top 10 product_name by `Top sales`; region bar chart with drill-down region > state;
   slicers: region, category, segment, year (from order_date).
5. Clear all slicers and confirm 9,800 lines and $2,261,536.78, then save as `Retail.pbix`.
Status: unverified until run on a machine with Power BI Desktop.
