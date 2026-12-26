# Cafe Sales: Cleaning 10,000 Dirty Rows + Excel Dashboard

A cafe sales file with 10,000 rows full of `ERROR`, `UNKNOWN` and empty cells in every column. The goal was a table I could trust first, and a dashboard on top of it second.

**Tools:** Excel, Power Query, Power Pivot (Data Model), PivotTables and slicers
**Data:** [Cafe Sales - Dirty Data for Cleaning Training](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training) on Kaggle (public training data)

![Cafe Sales Dashboard](images/dashboard.png)

## The problem

Every column had bad values. Item names, prices, quantities, totals, payment methods, locations and dates were missing or written as `ERROR` / `UNKNOWN`. Any total you calculated from the raw file was wrong.

## How I cleaned it (Power Query)

1. **Turned every bad value into a real null first**, before setting column types, so nothing failed silently.
2. **Recovered missing values from the data itself instead of guessing.** Each item has one fixed price, so:
   - price fills a missing item, and item fills a missing price (merge with an Item / Price lookup)
   - total = quantity x price, and a missing quantity = total / price
3. **Did not invent anything.** Payment method and location have no source to recover from, so they stay `Unknown`.
4. **Checked the result.** No duplicate transactions, and quantity x price = total in every row.

| Column | Missing before | Recovered |
|---|---|---|
| Item | 969 | 489 (480 still unknown) |
| Total Spent | 502 | 479 |
| Quantity | 479 | 456 |
| Price Per Unit | 533 | 527 |
| Payment Method | ~32% | stays Unknown |
| Location | ~40% | stays Unknown |

Every problem, the fix, what was recovered and what is still missing is documented in the **Issues Log** sheet.

![Issues Log](images/issues_log.png)

## The dashboard (Excel + Power Pivot)

Built on the Data Model from the cleaned table:

- **4 KPI cards:** Total Sales $89,096 · Average Spend $8.93 · 10,000 transactions · 30,180 items sold
- **Sales by Item** and **Sales by Month**
- **Transactions by Payment Method** and **Items Sold by Product**
- **Slicers** for location, payment method and month, connected to every visual and tested by hand

## What the numbers say

- **Sales are flat across the year.** Monthly totals stay within about 5% of each other. February has the lowest total, but per day it is not the weakest month.
- **Salad brings in the most money, coffee sells the most units.** Price matters as much as volume.
- **Payment methods split almost evenly (about a third each).** The real finding is that 31% of transactions have no recorded payment method, and 40% have no location. That is a data collection problem worth fixing at the point of sale, not something to fill in with guesses.

## Files

- `P2_Cafe Sales.xlsx` - cleaned table, Issues Log and dashboard
- `images/` - screenshots

## How I worked

I used AI (Claude) as an assistant for drafting and for a second pair of eyes on the logic. Every recovered value and every number above was checked against the data before it went into this README.
