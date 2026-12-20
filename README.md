# RetailPulse - Sales & Revenue Intelligence

An interactive five-page Power BI dashboard that analyses retail sales, profit, regions, products, time trends and discounting. Built end to end in **Power BI Desktop** (Power Query + DAX) from a single CSV file.

> **Status:** Dashboard completed, data validated, all five dashboard screenshots captured, and project documentation finalized.

---

## 1. Business problem

A retail company sells products across categories, regions, states and customer segments. Management wants to know:

- How much revenue and profit are we making?
- Which products and regions perform well or badly?
- How do sales change over time?
- Does discounting go together with lower profit?
- Which categories and segments contribute most?

RetailPulse answers these questions in one interactive report.

## 2. Objectives

1. Analyse total sales, profit and profit margin.
2. Identify top and bottom products by sales, profit and quantity.
3. Compare categories and sub-categories.
4. Analyse region and state performance (with a map).
5. Show monthly, yearly and seasonal patterns, with month-over-month and year-over-year growth.
6. Evaluate how discount levels relate to profit.
7. Identify loss-making products and states.
8. Turn the results into recommendations.

## 3. Dataset and attribution

- **Superstore Dataset - Final** by *vivek468* on Kaggle: [Dataset link](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- 9,994 rows and 21 columns at import; **9,993 rows and 20 columns after cleaning**.
- 5,009 distinct orders, order dates from 2014 to 2017, US retail data.
- The CSV is **not** included in this repository. Download it from Kaggle and check the licence terms on that page.
- The dataset has no cost column, so profit is used as provided.

## 4. Tools

- Microsoft Power BI Desktop
- Power Query Editor
- DAX

## 5. Data cleaning (Power Query)

| Step | Why |
|---|---|
| Promoted headers, checked types | Make sure every column has a correct type |
| Removed `Row ID` | System counter with no analytical value; removed before de-duplication so the 20 real columns are compared |
| Removed 1 exact duplicate row | Order US-2014-150119 appeared twice (9,994 to 9,993 rows) |
| Parsed dates with **Change Type Using Locale (English - United States)** | Dates were text and the PC uses day-first settings; plain conversion would swap day and month |
| Set `Postal Code` to Text | Postal codes are labels, not numbers |
| Renamed `Sub-Category` to `Sub Category` | Cleaner field name for DAX and visuals |
| **Kept all negative-profit rows** | They are valid loss-making sales and are central to the analysis |

Final types: Order Date and Ship Date = Date; Sales, Discount, Profit = Decimal; Quantity = Whole number; IDs, names, categories, Postal Code = Text.

## 6. Data model

- **Orders** (fact table) and **Calendar** (DAX date table, 1 Jan 2014 to 31 Dec 2017, 1,461 rows, marked as the date table).
- One relationship: `Calendar[Date]` (one) to `Orders[Order Date]` (many), single direction, active. Ship Date is not related.
- Calendar columns: Date, Year, Month Number, Month (sorted by Month Number), Year-Month, Quarter, plus a Year > Quarter > Month hierarchy.
- **No separate Product or Customer table.** Product ID and Product Name are not one-to-one (1,862 IDs, 1,850 names, 1,894 unique pairs), so products are analysed by **Product Name**.

```
Calendar[Date] 1 ------> * Orders[Order Date]
```

## 7. DAX measures

```DAX
Calendar =
ADDCOLUMNS(
    CALENDAR(DATE(YEAR(MIN(Orders[Order Date])), 1, 1),
             DATE(YEAR(MAX(Orders[Order Date])), 12, 31)),
    "Year", YEAR([Date]), "Month Number", MONTH([Date]),
    "Month", FORMAT([Date], "mmm"), "Year-Month", FORMAT([Date], "yyyy-mm"),
    "Quarter", "Q" & QUARTER([Date]))

Total Sales          = SUM(Orders[Sales])
Total Profit         = SUM(Orders[Profit])
Total Orders         = DISTINCTCOUNT(Orders[Order ID])
Total Quantity Sold  = SUM(Orders[Quantity])
Average Order Value  = DIVIDE([Total Sales], [Total Orders])
Profit Margin        = DIVIDE([Total Profit], [Total Sales])
Average Discount     = AVERAGE(Orders[Discount])

Previous Month Sales = CALCULATE([Total Sales], DATEADD('Calendar'[Date], -1, MONTH))
MoM Sales Growth     = DIVIDE([Total Sales] - [Previous Month Sales], [Previous Month Sales])
Previous Year Sales  = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Calendar'[Date]))
YoY Sales Growth     = DIVIDE([Total Sales] - [Previous Year Sales], [Previous Year Sales])

Sales Contribution %  = DIVIDE([Total Sales],  CALCULATE([Total Sales],  ALLSELECTED()))
Profit Contribution % = DIVIDE([Total Profit], CALCULATE([Total Profit], ALLSELECTED()))
Sales Rank by Product = RANKX(ALLSELECTED(Orders[Product Name]), [Total Sales], , DESC, Dense)
Top 10 Products       = IF([Sales Rank by Product] <= 10, [Total Sales])
Loss-Making Products  = COUNTROWS(FILTER(VALUES(Orders[Product Name]), [Total Profit] < 0))

-- Calculated column on Orders
Discount Band = SWITCH(TRUE(),
    Orders[Discount] = 0,   "0% (No discount)",
    Orders[Discount] <= 0.2, "1-20%",
    Orders[Discount] <= 0.4, "21-40%",
    Orders[Discount] <= 0.6, "41-60%",
    "Above 60%")
```

Notes:
- `Total Orders` uses `DISTINCTCOUNT` because one order has several rows (order lines). Counting rows would show 9,993 instead of 5,009.
- `Average Discount` is a simple average over order lines, not weighted by sales.
- All divisions use `DIVIDE()` to avoid divide-by-zero errors.

## 8. Dashboard pages

| Page | Purpose | Main visuals |
|---|---|---|
| 1. Executive Overview | Company-wide health | 5 KPI cards, monthly sales trend, sales vs profit by year, sales by region, sales by category |
| 2. Product Analysis | Best and worst products | Top 10 by sales / profit / quantity, bottom 10 by profit, profit by sub category, sales by category, sales vs profit scatter |
| 3. Regional Analysis | Region and state performance | Sales and profit by region, region summary table, top 10 states by sales and profit, bottom 10 states by profit, filled map |
| 4. Time-Based Analysis | Growth and seasonality | Monthly sales and profit trends, yearly comparison, YoY and MoM growth, seasonal line chart, month-by-year heatmap, date range slicer |
| 5. Discount & Profitability | Discounts and losses | Discount vs profit scatter, average discount and margin by category, sales/profit/margin by discount band, loss-making products tables |

**Interactivity:** synced slicers (Region, Category, Segment, Year), page-specific slicers (Sub Category, Date range), cross-filtering with edited interactions, drill-down on Yearly Sales Comparison, drill-through to a hidden **Product Details** page, a custom **Product Tooltip** page, page navigator, and a Reset Filters bookmark button.

## Dashboard screenshots

### 1. Executive Overview

![Executive Overview](screenshots/01_Executive_Overview.png)

### 2. Product Analysis

![Product Analysis](screenshots/02_Product_Analysis.png)

### 3. Regional Analysis

![Regional Analysis](screenshots/03_Regional_Analysis.png)

### 4. Time-Based Analysis

![Time-Based Analysis](screenshots/04_Time_Based_Analysis.png)

### 5. Discount & Profitability

![Discount and Profitability](screenshots/05_Discount_Profitability.png)

---

## 9. Business insights

All figures come from the dashboard with every filter cleared. Dollar values use standard grouping (for example $2,296,919).

### Headline numbers

| Sales | Profit | Orders | Quantity | Profit margin |
|---|---|---|---|---|
| $2,296,919 | $286,409 | 5,009 | 37,871 | 12.47% |

### Insight 1 - Technology brings the most revenue, Furniture the least margin

- **What happened:** Technology has the largest sales share, but Furniture earns very little profit per dollar sold.
- **What the data shows:** Sales share is Technology 36.4%, Furniture 32.29%, Office Supplies 31.3%. Profit margin is Technology 17.40%, Office Supplies 17.04%, Furniture 2.49%. Furniture sales are $741,718 with profit of $18,463.
- **Why it might be happening:** Furniture also has the highest average discount (17.39%), which may squeeze its margin. The dataset has no cost data, so product costs and pricing cannot be checked. This is a lead to investigate, not a proven cause.
- **What management should do:** Review Furniture pricing, discount rules and the product mix inside Furniture before pushing more Furniture volume.
- **Category profit (verified):** Technology $145,455 (17.40% margin), Office Supplies $122,491 (17.04% margin), Furniture $18,463 (2.49% margin). The three add up to total profit of $286,409.

### Insight 2 - West leads, Central lags

- **What happened:** West has the highest sales and profit; Central has the lowest profit and margin.
- **What the data shows:**

| Region | Sales | Profit | Margin | Orders |
|---|---|---|---|---|
| West | $725,458 | $108,418 | 14.94% | 1,611 |
| East | $678,500 | $91,535 | 13.49% | 1,401 |
| South | $391,722 | $46,749 | 11.93% | 822 |
| Central | $501,240 | $39,706 | 7.92% | 1,175 |

  South has the lowest sales, but Central has the lowest profit and margin. Inside Furniture alone, Central loses $2,871 (margin -1.75%).
- **Why it might be happening:** Possible factors include discounting, product mix or state-level issues. The data here does not prove which one applies.
- **What management should do:** Run a focused review of Central (by category and by state) and compare its discount patterns with West.

### Insight 3 - A few states appear in both the sales leaders and the profit losers

- **What happened:** Large sales do not guarantee profit at state level.
- **What the data shows:** The worst states by profit are Texas, Ohio and Pennsylvania. Texas, Pennsylvania, Florida, Illinois and Ohio appear in both the Top 10 by sales and the Bottom 10 by profit.
- **Why it might be happening:** High-volume states may carry more discounted or low-margin products. This needs a deeper product-by-state check.
- **What management should do:** Review product mix and discounts in these five states first.

### Insight 4 - Profit falls as discount level rises (association only)

- **What happened:** Margin drops steadily across discount bands and turns negative above 20%.
- **What the data shows:**

| Discount band | Sales | Profit | Margin |
|---|---|---|---|
| 0% (no discount) | $1,087,908 | $320,988 | 29.51% |
| 1-20% | $846,522 | $100,785 | 11.91% |
| 21-40% | $233,857 | -$35,805 | -15.31% |
| 41-60% | $71,048 | -$28,944 | -40.74% |
| Above 60% | $57,584 | -$70,614 | -122.63% |

  Order lines with discounts above 20% make up about 15.8% of sales (about $362,489) but together lose about $135,363 (calculated from the three bands above).
- **Why it might be happening:** Deep discounts may be applied to items with thin margins. **This is an association; the data does not prove that discounts caused the losses.** For example, the High Speed Automatic Electric Letter Opener lost $262 at an average discount of only 6.67%, and Office Supplies has a higher average discount than Technology (15.73% vs 13.23%) with almost the same margin.
- **What management should do:** Test a discount approval rule above 20% on a pilot basis and measure the effect on profit.

### Insight 5 - Loss-making products

- **What happened:** 299 products lose money.
- **What the data shows:** Their combined loss is $77,068 on $550,383 of sales (about 24% of total sales). The worst three by profit are Cubify CubeX 3D Printer Double Head Print (-$8,880), Lexmark MX611dhe Monochrome Laser Printer (-$4,590) and Cubify CubeX 3D Printer Triple Head Print (-$3,840). Three of the four largest product losses are Technology items with average discounts between 40% and 53%.
- **High sales but negative profit:**

| Product | Sales | Profit | Avg discount |
|---|---|---|---|
| Cisco TelePresence System EX90 | $22,638 | -$1,811 | 50.00% |
| GBC DocuBind P400 Electric Binding System | $17,965 | -$1,878 | 45.00% |
| High Speed Automatic Electric Letter Opener | $17,030 | -$262 | 6.67% |
| Lexmark MX611dhe Monochrome Laser Printer | $16,830 | -$4,590 | 40.00% |

- **Why it might be happening:** Deep discounts on expensive Technology items are one candidate, but the Letter Opener shows that discounts do not explain every loss.
- **What management should do:** Review each loss-making product: reprice, reduce discounts, bundle, or drop it.

### Insight 6 - Seasonality and growth

- **What happened:** Sales are strongly seasonal and the business grew after a small dip.
- **What the data shows:** Sales by year were $483,966 (2014), $470,533 (2015), $609,206 (2016) and $733,215 (2017). Year-over-year growth was -2.78% in 2015, +29.47% in 2016 and +20.36% in 2017. September, November and December are the three highest months in every year; November 2017 ($118,448) is the highest of all 48 months. February is the lowest month in 2014, 2015 and 2017 (January in 2016). March beats both February and April in all four years.
- **Why it might be happening:** The late-year peak may match seasonal buying; the data does not show the reason.
- **What management should do:** Plan stock, staffing and campaigns ahead of September to December, and test promotions for the slow January and February months.

### Insight 7 - Valuable customer segments

- **What happened:** Consumer is the largest segment on sales, profit and orders. Home Office has the highest margin but the smallest sales.
- **What the data shows:**

| Segment | Sales | Profit | Orders | Margin |
|---|---|---|---|---|
| Consumer | $1,161,401 | $134,119 | 2,586 | 11.55% |
| Corporate | $706,146 | $91,979 | 1,514 | 13.03% |
| Home Office | $429,372 | $60,311 | 909 | 14.05% |

  The three segments add up to the total sales ($2,296,919), profit ($286,409) and orders (5,009). Consumer makes about 50.6% of sales and 46.8% of profit, but has the lowest margin of the three.
- **Why it might be happening:** The dataset does not show why. Consumer has the most orders, so its lower margin could relate to pricing or discounting, but this is not proven.
- **What management should do:** Check whether Consumer orders carry deeper discounts than the other segments before changing prices. Look at Home Office growth, since it earns the highest margin.

## 10. Recommendations (summary)

1. Review Furniture pricing and discounting (margin 2.49%).
2. Pilot a discount approval rule for discounts above 20%.
3. Review the 299 loss-making products; start with the top 10 losses.
4. Run a Central region review, and a product-mix review in Texas, Ohio, Pennsylvania, Florida and Illinois.
5. Prepare for the September to December peak; test promotions for January and February.
6. Add product cost data in a future version to explain margins properly.

## 11. Limitations

- The dataset has no cost data; no cause is proven from correlation.
- Average Discount is a simple average over order lines.
- Product ID and Product Name are not one-to-one; products are ranked by Product Name.
- Total year-over-year growth across all years is not meaningful (four years vs three), so totals are hidden for YoY.
- The data covers 2014 to 2017 only.

## 12. Future enhancements

- Add product cost data and a profit-after-cost view.
- Add a forecast for the next months.
- Add a customer analysis page (repeat customers, lifetime value).
- Publish to Power BI Service with scheduled refresh and row-level security.
- Add a data dictionary page to the report.

## 13. How to open

1. Install Power BI Desktop (Windows).
2. Download `RetailPulse_Sales.pbix` from this repository.
3. If prompted, point the `Orders` query to your local copy of the Kaggle CSV (Home > Transform data > Data source settings).

## 14. Project completion checklist

- [x] Category profit figures verified and reconciled.
- [x] Customer segment figures verified and reconciled.
- [x] All five dashboard screenshots captured and uploaded.
- [x] README documentation updated.
- [x] Power BI PBIX file uploaded to GitHub.
- [x] GitHub repository created and published.
- [ ] Confirm the Kaggle dataset licence before redistributing any dataset files. The CSV is not included in this repository.

---

*Dataset: Superstore Dataset - Final, Kaggle (vivek468). Project built as a learning and portfolio project.*
