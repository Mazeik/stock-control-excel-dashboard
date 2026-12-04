# Stock Control Excel Dashboard

[Leia em português](README.pt-BR.md)

A sample Excel workbook for a small home & hardware store: a messy inventory export is cleaned, every fix is logged, and a one-page dashboard tells the owner **what to order and where cash is stuck**.

> **All data is fictional.** Built to show the kind of work I offer: cleaning spreadsheets and creating simple Excel dashboards.

![Dashboard](docs/dashboard.png)

## What the owner gets

- **Order list:** items to order, with supplier, days left, quantity, cost and a suggested action. Out-of-stock items first, then top sellers.
- **Order budget by supplier:** how much money each supplier needs this week.
- **Cash tied up:** the largest overstock and no-sales items, with a suggested action (pause purchases, clearance or return).
- **Summary and chart:** stock value, cash tied up, stockouts, days of stock, and value by category.

## Sheets

| Sheet | Purpose |
|---|---|
| Dashboard | One-page summary, order list, supplier budget, cash tied up |
| Stock Data | Clean item list (200 items) with calculated columns |
| Raw Data | The messy export, exactly as received |
| Cleaning Log | Every fix: what was found, how many rows, what was done |
| Notes | Settings (yellow cells), status rules, how to update |

## Cleaning (Raw Data to Stock Data)

217 rows received, 200 items delivered. Fixed: blank and total rows, duplicates, extra spaces, inconsistent categories and units, numbers and dates stored as text. Missing costs, negative stock and a suspicious price are **flagged, not guessed**. The Cleaning Log has the full list and a row-count check.

## How the logic works

- **Reorder point** = daily sales x (supplier lead time + safety days)
- **Days left** = stock on hand / daily sales
- **Status:** Check, Stockout, No sales, Reorder, Excess or OK (rules in the Notes sheet)
- **Order quantity** = reorder point + 1 month of sales - stock on hand
- **ABC class** by yearly sales at cost: A = first 80%, B = next 15%, C = the rest
- Safety days, overstock limit, clearance rule and ABC cut-offs are settings you can change.

The dashboard lists are built with `SMALL`/`LARGE` + `MATCH` + `INDEX`, so they update by themselves, with no macros and no pivot tables.

## How to use

1. Download `Stock_Control_Sample.xlsx` (Excel 2016 or newer; built in Microsoft 365).
2. Paste your own export into the dark blue columns of **Stock Data**. The green columns calculate by themselves.
3. Set **Data as of** on the Notes sheet.

## Notes

- Made with the help of AI tools; I only deliver work I can explain and support.
- Open to small Excel cleaning and dashboard jobs on Fiverr.
