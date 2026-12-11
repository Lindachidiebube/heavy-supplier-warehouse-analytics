# Strategy and Recommendations

Heavy Supplier and Warehouse Analytics, Week 12  
Prepared by Chidiebube Linda, Data Analyst

## Purpose

The brief describes a business that reacts to problems instead of planning for them, which leads to excess stock, stockouts, poor use of space and late decisions. This document turns the 22 verified KPIs into actions on six themes: inventory optimisation, warehouse improvement, supplier strategy, customer retention, cost reduction and an operational efficiency plan.

Every number below comes from a KPI result that was checked in Colab, and the KPI is named after each statement. The actions are directions for the owner to decide on.

## At a glance

| Theme | First action | KPIs |
|---|---|---|
| Inventory optimisation | Pause new purchase orders for all 180 product-branch pairs | 5, 8, 9, 10, 18, 19 |
| Warehouse improvement | Record every order line in the stock ledger and reverse cancelled-order movements | 11, 12, 20, 21 |
| Supplier strategy | Replace the stored reliability score with measured late share and real wait | 13, 19 |
| Customer retention | Contact the 28 valuable customers who have been silent for more than twice their usual gap | 14, 15, 17 |
| Cost reduction and cash | Collect the oldest unpaid invoices first | 3, 4, 10, 16 |
| Operational efficiency | Review each branch by its risk profile every month | 20, 21, 22 |

## Inventory optimisation

**What the results show**

- 22,387,123 units were bought and 1,234,939 were sold, so 18.13 units were bought for every 1 sold (KPI 5).
- Order records show 21,185,215 units in stock across the 180 product-branch pairs (KPI 8).
- Stock above three months of sales is worth 294,576,746,335, which is 94.41% of the 312,027,429,108 spent on purchases (KPI 10).
- The excess value grew in every year, from 46.5 billion at the end of 2019 to 291.8 billion at the end of 2024 (KPI 10).
- Inventory turnover fell from 0.114 in 2019 to 0.010 in 2024 (KPI 9).
- No pair is at or below its reorder point, and the closest pair holds 745.7 times its reorder point (KPI 19).
- The stored reorder level is below the computed reorder point in 175 of the 180 pairs (KPI 19).
- Five products (P015, P014, P021, P004 and P019) hold 58.58% of the excess value (KPI 10).
- Forecasts at product and year level miss by 5.18%, while forecasts at pair and month level miss by 32.20%; the 2025 forecast is 205,823 units (KPI 18).

**What to do**

- Pause new purchase orders for all 180 pairs, and restart a pair only when its stock reaches its computed reorder point.
- Review the five products that hold most of the excess value first.
- Replace the stored reorder levels with the computed reorder points.
- Plan purchases at product and year level from the forecast, and do not plan at pair and month level.

## Warehouse improvement

**What the results show**

- Units per sq ft rose in every year in every branch, and the order of the branches is the same in every year; at the end of the data KOL001 holds 115.0 and DEL001 holds 79.5 (KPI 12).
- Units in are 94.77% of all units moved, so incoming stock is almost all of the warehouse traffic (KPI 11).
- 8,338 of 237,230 stock records (3.51%) are flagged as odd, and the share stays between 3.50% and 3.65% in each year from 2020 to 2024 (KPI 20).
- 2,237,884 purchase units and 123,341 sales units are missing from the stock ledger, and ledger rows tied to cancelled orders add 248,556 units in and 13,234 units out (KPI 21).
- 33,464 units were written off and 33,526 were added, a net of +62 units, and no difference in the write-off rate was found between branches (p 0.4993) (KPI 21 and KPI 22).

**What to do**

- Record every order line in the stock ledger, and reverse the movements of cancelled orders.
- Count the physical stock once and compare it with the order records, because the stock shown here is rebuilt from orders and has not been counted.
- Review the flagged stock records every month on the Warehouse efficiency page.
- Track units per sq ft by branch every month.

## Supplier strategy

**What the results show**

- 3,267 of 21,630 received orders were late, 17,392 arrived on the promised day and 971 arrived early (KPI 13).
- The late share is between 14.67% and 15.80% for every supplier and does not differ between suppliers (p 0.9702) (KPI 13).
- The average real wait runs from 10.50 days (Qingdao) to 28.49 days (Tianjin) (KPI 13).
- The stored supplier reliability score is not supported by the deliveries (KPI 13).

**What to do**

- Stop using the stored reliability score, and track late share and real wait for each supplier from the order data.
- Use each supplier's real wait in the reorder points, as KPI 19 does.
- Review the two longest waits first: Tianjin at 28.49 days and Hangzhou at 26.55 days.

## Customer retention

**What the results show**

- 70 customers are valuable but quiet and hold 16.81% of revenue, and 28 of them have been silent for more than twice their usual gap between orders (KPI 14).
- 67 customers count as quiet at the cut-off of 1 January 2025, 25 customers have been silent for more than 180 days, and every customer ordered in 2024 (KPI 17).
- Quiet customers do not pay differently from other customers (late rate p 0.93, not fully paid p 0.28, outstanding share p 0.36); finding no difference is not proof that there is none (KPI 17).
- The quiet count depends on the cut-off date: 42, 67, 125, 201 and 494 at the five dates tested (KPI 17).
- Revenue is spread across customers: the top 10 hold 3.23% and the top 100 hold 26.63% (KPI 15).

**What to do**

- Contact the 28 valuable quiet customers first, then the rest of the 70.
- Fix one cut-off rule and report the quiet count every month.

## Cost reduction and cash

**What the results show**

- Money still owed is 5,804,303,956.73, and 5,497 of 18,033 invoices (30.48%) are not fully paid (KPI 3 and KPI 16).
- 88.01% of the unpaid money sits on invoices older than a year (KPI 16).
- 7,655 of 18,445 payments (41.5%) arrive late, with a median of 17 days late (KPI 4).
- The late rate falls as the due period gets longer, from 78.57% (15 days) and 57.40% (30 days) to 34.04% (45 days) and 7.16% (60 days), while customers pay at the same pace, with a median of 34 to 36 days (KPI 16).
- The 100 most valuable customers hold 26.03% of the unpaid money against 26.74% of billing (p 0.34), so valuable customers are not riskier (KPI 16).
- The 20 valuable customers who owe the most hold 7.96% of the unpaid money (KPI 16).

**What to do**

- Collect the oldest invoices first, starting with the 4,710 open invoices that are older than a year.
- Review the 15-day and 30-day payment terms.
- Work through the priority list of the 20 valuable customers who owe the most.
- Release money from excess stock by following the inventory actions above.

## Operational efficiency plan

**What the results show**

- The late payment rate and the years of cover differ between branches by more than chance (p below 0.000001), while the flagged share (p 0.1089) and the write-off rate (p 0.4993) show no difference (KPI 22).
- CHN001 has the highest late rate in every due year from 2019 to 2025, and HYD001 has the highest years of cover (KPI 22).
- The branch risk ranking is not stable: HYD001 ranks first in 59.8% of 10,000 random weight sets, CHN001 in 24.9%, KOL001 in 8.5% and PUN001 in 6.9% (KPI 22).

| Branch | Late payment rate % | Years of cover | Flagged share % | Write-off rate % | Risk score | Rank |
|---|---|---|---|---|---|---|
| HYD001 | 38.20 | 129.36 | 3.66 | 0.1615 | 105.13 | 1 |
| PUN001 | 43.15 | 117.61 | 3.66 | 0.1378 | 101.55 | 2 |
| CHN001 | 48.61 | 88.87 | 3.37 | 0.1619 | 99.95 | 3 |
| DEL001 | 37.72 | 113.98 | 3.56 | 0.1499 | 98.67 | 4 |
| KOL001 | 39.74 | 94.02 | 3.46 | 0.1752 | 98.63 | 5 |
| AHM001 | 39.61 | 110.66 | 3.42 | 0.1466 | 97.55 | 6 |

**What to do**

- Read each branch by its profile and not by its rank alone.
- Finance lead: start the collections review at CHN001, which has the highest late payment rate.
- Procurement lead: start the stock review at HYD001, which has the highest years of cover.
- Warehouse manager: review the flagged records and the ledger gaps in every branch every month.
- Hold one monthly review on the five dashboard pages and update the numbers from the same export.

## Order of work

- First: pause new purchase orders, and start collecting the oldest invoices.
- Then: fix the stock ledger recording, count the physical stock once, and replace the reorder levels and the supplier score.
- After that: contact the quiet customers and begin the monthly branch review.

## Limits

- The stock figures are rebuilt from order records and have not been counted.
- No money saving is estimated in this document, because no test for one was run.
- Finding no difference between groups is not proof that no difference exists.
- The branch risk ranking depends on the weights, and the quiet customer count depends on the cut-off date.
- The actions are directions from the data, and the owner decides which to follow and in what order.
