# 📊 Retail Sales & Inventory Dashboard (Excel)

**Tools:** Microsoft Excel · SUMIFS · INDEX/MATCH · conditional formatting · charts

An Excel workbook that tracks sales, profit margin and stock levels for a four-branch Kenyan retail chain (Nairobi, Mombasa, Kisumu, Nakuru), July–December 2025.

> Data is **simulated** for portfolio use.

![Dashboard sheet](images/dashboard.png)

## What's inside
| Sheet | Purpose |
|---|---|
| Dashboard | KPI cards (revenue, profit, margin, transactions, items to reorder) + 3 charts |
| Sales | 900 transactions; product, price, revenue, cost and profit fill in by formula |
| Products | Price list, unit cost, opening stock, reorder levels |
| Inventory | Closing stock = opening + received − sold, with REORDER / OUT OF STOCK flags |
| Summary | Monthly revenue by branch, profit and margin; revenue by category |

Everything is formula-driven: add a sale or update stock received and every sheet updates.

## Highlights
- KES 856K revenue, 17.3% gross margin over six months
- Nairobi brings in ~43% of revenue
- Automatic stock alerts: 4 products flagged for reorder or out of stock
