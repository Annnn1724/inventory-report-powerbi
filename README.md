# 📦 Inventory Report – Power BI

An interactive Power BI report that monitors inventory value, stock quantity and inventory turnover across warehouses, products and vendors **(01/06/2015 – 12/31/2017)**.

## 🎯 Business problem
Management needs one place to answer:
- How much capital is tied up in inventory, and in which warehouse?
- Which items sell fast relative to their stock (stockout risk), and which move slowly (overstock risk)?
- Which vendors account for the most value and the most inventory?

## 🗂️ Dataset & data model
- **Source:** Khóa học Gitiho
- **Tables:** `Sales Data`, `Inventory Stock Control`, `Products`, `Customers`, `Warehouse Codes`, `Dates`
- **Measures table:** `Key Measure` – stores all DAX measures in one place

<img width="907" height="401" alt="image" src="https://github.com/user-attachments/assets/97c0bfa6-8ae3-4aeb-a8d8-97f70ed3be3c" />


## 📊 Dashboard

### Page 1 – Inventory Overview

<img width="774" height="435" alt="image" src="https://github.com/user-attachments/assets/169af69c-67f8-4988-a0a3-b8258608a4c8" />

- KPI cards: cumulative revenue, total inventory value, stock quantity, number of warehouses
- Inventory mix by warehouse and by product status (active vs. discontinued)
- Top 5 vendors by value and by inventory
- Item-level table with status icons for stock quantity
- Filters: date range, [tên slicer "All"]

### Page 2 – Inventory, Sales & Turnover Detail

<img width="769" height="434" alt="image" src="https://github.com/user-attachments/assets/11d0dff0-e246-4ee9-b3af-87ad23db9e68" />

- Treemap of inventory value by warehouse
- Item-level table: 90-day sales, inventory value, inventory turnover (color scale)

## 🧮 Key measures (DAX)

All measures are stored in the `Key Measure` table.

### 1. Doanh thu lũy kế – Revenue
Total revenue within the selected filter context (date range, product, vendor...).
```DAX
Doanh thu lũy kế = SUM('Sales Data'[Revenue])
```

### 2. Doanh số 90 ngày – Last 90-day sales
Revenue over the 90 days up to the end of the selected period.
It is capped at the last actual sales date, so the window never falls into dates with no transactions.
```DAX
Doanh số 90 ngày =
VAR NgayBanCuoi =
    CALCULATE(MAX('Sales Data'[OrderDate]), ALL('Sales Data'))
VAR NgayCuoi =
    MIN(MAX(Dates[Date]), NgayBanCuoi)
RETURN
CALCULATE(
    [Doanh thu lũy kế],
    DATESBETWEEN(Dates[Date], NgayCuoi - 90, NgayCuoi)
)
```

### 3. Tổng tồn kho – Inventory value (at cost)
Row-by-row stock quantity × unit cost, summed with `SUMX`.
```DAX
Tổng tồn kho =
SUMX(
    'Inventory Stock Control',
    'Inventory Stock Control'[Stock Quantity] * 'Inventory Stock Control'[Cost Per Item]
)
```

### 4. Số lượng tồn kho – Stock quantity
```DAX
Số lượng tồn kho = SUM('Inventory Stock Control'[Stock Quantity])
```

### 5. Số kho – Number of warehouses
```DAX
Số kho = DISTINCTCOUNT('Warehouse Codes'[WarehouseCode])
```

### 6. Vòng quay HTK – Inventory turnover (90-day)
90-day sales relative to current inventory value. `DIVIDE` returns 0 instead of an error when inventory is 0.
```DAX
Vòng quay HTK = DIVIDE([Doanh số 90 ngày], [Tổng tồn kho], 0)
```

## 💡 Key insights
- **Total inventory value is $2,159,922** (12,103 units across 4 warehouses), against **$22,375,805** cumulative revenue.
- **Inventory is concentrated:** GUT930 (33.1%) and NXH382 (29.8%) hold ~63% of inventory value; FLR025 holds only 13.5%.
- **5.3% of inventory value belongs to discontinued products**. This is a candidate for clearance to free up working capital.
- **Overall turnover is 1.75**, but it varies widely by item:
  - Cinder block or concrete block (25.45), Veneer/plastic laminate (13.89) and Finish carpentry (10.43) sell fast relative to stock → **stockout risk, review reorder points**.
  - Items with high inventory value but low turnover → **overstock risk, review purchasing**.
- **ALK-Abello Corp** ranks #1 by inventory and #2 by value; **Macoven Group** ranks #1 by value but #4 by inventory.

## ⚠️ Limitations
- **Turnover mixes two bases:** the numerator is revenue (selling price), the denominator is inventory at cost. This inflates the ratio versus the textbook formula (COGS ÷ average inventory). It is used here to **rank items**, not to benchmark against industry ratios.
- **Turnover is a 90-day figure, not annualized**, and uses current inventory instead of average inventory.
- The 90-day window (`NgayCuoi - 90` → `NgayCuoi`) actually covers 91 days because both ends are included. `NgayCuoi - 89` would give exactly 90 days.

## 🛠️ Tools
Power BI Desktop · Power Query · DAX · Data modeling (star schema)

## 📁 Files
- `inventory-report.pbix` – open with Power BI Desktop
