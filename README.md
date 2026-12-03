# Pizza Delivery Performance Dashboard

Why are some pizza deliveries late? An Excel analysis of 1,004 orders.

**Concept Work** - Created as a practice project to demonstrate my skills.

![Pizza Delivery Performance Dashboard built in Excel](pizza-dashboard.jpg)

Workbook: [Pizza-Delivery-Performance-Dashboard.xlsx](Pizza-Delivery-Performance-Dashboard.xlsx) (download and open in Excel so the slicers and PivotTables work).

## 1. Problem
About 1 in 5 pizza deliveries (20.9%) arrived late, defined as over 30 minutes. The question was what drives the delays: distance, traffic, pizza size or restaurant.

## 2. My role
I did the whole project alone: data cleaning, analysis, PivotTables and the dashboard.

## 3. Solution
Cleaned and prepared the 1,004-order dataset (no missing values or duplicate order IDs found; state names mapped; added helper columns such as delay in minutes, late flag, delivery efficiency (min/km), order hour/month, weekend and payment category). Built PivotTables (grouped by distance band, traffic level, pizza size, restaurant, state, payment method, order hour and month/year) and an interactive Excel dashboard with KPI cards, 4 charts and slicers (restaurant, year).

## 4. Tools
Excel, PivotTables, Pivot Charts, Slicers, Excel formulas, Data Cleaning, Dashboard Design.

## 5. Result
- 20.9% of orders were late. Average delivery was 29.5 min over an average 4.9 km.
- Lateness rises sharply with distance: 0% of orders under 4 km, 9% at 4-6 km, 32% at 6-8 km, and 100% over 8 km (114 orders). 78.1% of all late deliveries were on trips over 6 km.
- Under high traffic 50% of orders were late, versus 11% under medium traffic and under 1% under low traffic. Traffic is tied to distance (high-traffic orders average 6.5 km vs 3.2 km in low traffic), so distance is the main driver.
- Larger pizzas are late more often: Small 2%, Medium 9%, Large 35%, XLarge 41%.
- Peak-hour orders: 22% late vs 2% off-peak (only 55 of the 1,004 orders were off-peak).

## Caveat
All 2026 orders have exactly 30 min delivery time, so 2026 is not comparable. Findings describe this dataset only.
