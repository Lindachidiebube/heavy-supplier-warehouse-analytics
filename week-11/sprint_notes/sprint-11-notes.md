# Sprint 11 Notes

## Sprint Goal

Bring all 22 KPIs together in one dashboard and write the KPI Framework Design that explains how the pages, KPIs and visuals fit together.

## Work Completed

- Built a Colab export notebook (Week11 Dashboard Data Export) that rebuilds each KPI table from the source data and saves it as a csv file. The export holds 67 csv files. A read-back cell found all 67, found none missing, found no row-count differences, and returned True for all 20 key totals.
- Built one Power BI file (Heavy Supplier Warehouse Dashboard.pbix) with five report pages: Warehouse efficiency (KPI 11, 12, 20, 22), Inventory health (KPI 1, 6, 8, 9, 10, 19, 21), Product (KPI 5, 7, 18), Supplier (KPI 13) and Customer and billing (KPI 2, 3, 4, 14, 15, 16, 17). Together the pages hold 25 cards, 22 charts and 1 table, and every KPI has at least one card.
- Checked every card and chart against the number printed in Colab. All numbers matched on all five pages.
- Took a screenshot of each page and saved the five PNG files with the pbix in week-11/dashboards.
- Wrote the KPI Framework Design document: the five-page table, a register of all 22 KPIs with their dashboard numbers, the chart rules, 14 tested statements and the known limits.

## Blockers & Resolutions

- The first flagged-share export for KPI 22 gave 52,771 rows (22.24%) against 8,338 rows (3.51%) in KPI 20. The cell compared each ledger row with the summed order-line units, while KPI 20 compares the ledger quantity summed per order and product. The corrected cell gave 8,338 rows (3.51%), the wrong file was overwritten, and the numbers now equal KPI 20.
- The first KPI 5 export stopped at the label count because the label column was stored as a category. The column was converted to text, the whole cell was run again, and the numbers equal the KPI 5 notes.
- The KPI 5 median pair ratio printed 18.52 against 18.55 in the Week 3 notes. A line added to the KPI 7 cell printed 18.55 on one decimal, so the two figures agree.
- The KPI 3 headline is 30.48% (5,497 of 18,033). Earlier notes show 30.49%, which is the sum of the two rounded shares 10.19 and 20.30 (by hand). The dashboard uses 30.48%.
- Four KPI 11 figures differ by 0.1 from the KPI 11 notes (in per employee for HYD001 and KOL001, in per 1 out for CHN001 and HYD001), because the export divides unrounded averages and the notes divided rounded ones (by hand). The dashboard uses the unrounded values.
- The KPI 2 export has no column naming invoices and payments, so KPI 2 has two cards (393 and 403) and no chart.

## Next Sprint Focus

- Turn the findings into recommendations (inventory, warehouse, supplier, customers, cost and efficiency) and prepare the final presentation.
