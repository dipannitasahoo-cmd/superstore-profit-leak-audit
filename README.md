# Superstore Profit Leak Audit (Excel)

**Question:** Where is profit being lost, and what should change?

![Dashboard](Dashboard.png)

**[⬇️ Download the Excel workbook](https://github.com/dipannitasahoo-cmd/superstore-profit-leak-audit/raw/main/Superstore_MIS.xlsx)** (GitHub can't preview Excel files)

## Key findings and actions
| Finding | Action |
|---|---|
| Tables lost about $18K, with a 26% average discount | Test a lower discount limit |
| Central's margin is 8%, against 12% overall; its discounts average 24% | Review Central's discounting |
| One 70% discounted printer sale lost about $6,600 | Require approval for large discounts |
| 41% of First Class order lines were late | Check dispatch and confirm promised times |
| 23% of products generate 80% of sales | Keep them stocked and check their profit |
| A 20% discount limit could add up to $219K (best case) | Test it in one region first |

## What's in the workbook
Data cleaning, dashboard with slicers, what-if analysis, target vs achievement, order search and MIS report.

## Assumptions
- Targets are 2016 sales plus 10%.
- Late means more than: Same Day 0, First Class 2, Second Class 4, Standard 5 days.
- The discount estimate assumes quantity stays the same.

## Tools
Excel: Power Query, pivot tables, SUMIFS, XLOOKUP, LET

## Data
[Superstore dataset on Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) (fictional retail data). Refreshing needs this CSV and an updated file path in Power Query.
