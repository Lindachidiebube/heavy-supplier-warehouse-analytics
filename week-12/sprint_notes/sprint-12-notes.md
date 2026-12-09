# Sprint 12 Notes

## Sprint Goal

Turn the 22 verified KPIs into recommendations across six themes (inventory, warehouse, supplier, customers, cost and efficiency), and prepare the final presentation from the dashboard.

## Work Completed

- Wrote the Strategy and Recommendations document. It covers six themes: inventory optimisation, warehouse improvement, supplier strategy, customer retention, cost reduction and cash, and an operational efficiency plan. Each theme has a "What the results show" list with the KPI named after every statement, and a "What to do" list. The document also has an at-a-glance table with the first action and KPIs for each theme, an order of work, and a Limits section.
- Kept every figure in the document tied to a KPI result checked in Colab. The headline figures are 18.13 units bought for every 1 sold (KPI 5), excess stock worth 294,576,746,335 or 94.41% of purchases (KPI 10), 5,804,303,956.73 still owed with 30.48% of invoices not fully paid (KPI 3 and 16), and 3,267 of 21,630 supplier orders late (KPI 13).
- Wrote the order of work: first pause new purchase orders and collect the oldest invoices; then fix the stock ledger recording, count the physical stock once and replace the reorder levels and the supplier score; then contact the quiet customers and begin the monthly branch review.
- Built the final presentation in 8 slides, saved as PDF and PowerPoint. It has a title slide, a slide on how the work was done, one slide for each of the five dashboard pages (Inventory health, Product, Warehouse efficiency, Supplier, Customer and billing) and a closing slide with the first action for each theme. Each dashboard slide shows the page screenshot beside three headline figures, and every slide has speaker notes.
- Wrote the final section of the README and updated the progress table to show all 12 weeks.

## Blockers & Resolutions

- The branch risk ranking could not point to one branch to start with. HYD001 ranks first in only 59.8% of 10,000 random weight sets, with CHN001 at 24.9%, KOL001 at 8.5% and PUN001 at 6.9%. The recommendation reads each branch by its profile and not by its rank alone, and gives each lead a starting branch: finance starts the collections review at CHN001 (highest late payment rate in every due year from 2019 to 2025), procurement starts the stock review at HYD001 (highest years of cover), and the warehouse manager reviews every branch.
- "Contact the quiet customers" had no fixed list, because the quiet count changes with the cut-off date (42, 67, 125, 201 and 494 at the five dates tested). The action names the 28 valuable quiet customers first, then the rest of the 70, and recommends fixing one cut-off rule and reporting the quiet count every month.
- The stock figures could not be written up as real stock levels, because they are rebuilt from order records and have not been counted. The Limits section says so, and the warehouse action asks for one physical count to compare with the order records.

## Next Sprint Focus

- This is the last sprint, so there is no next sprint.
