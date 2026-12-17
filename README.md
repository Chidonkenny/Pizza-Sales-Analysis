# Pizza Sales Analysis

An interactive Excel dashboard that analyses pizza sales performance across revenue, orders, categories, sizes, time of day, day of week, months and quarters, with insights and recommendations for the business.

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Business Questions](#-business-questions)
- [Key Metrics](#-key-metrics-kpis)
- [Key Insights](#-key-insights)
- [Recommendations](#-recommendations)
- [Dashboard Features](#-dashboard-features)
- [Workbook Structure](#-workbook-structure)
- [Tools and Techniques](#tools-and-techniques)
- [How to Use](#-how-to-use)
- [Author](#-author)

## 📌 Project Overview

This project turns raw pizza order data into clear, actionable insights. The dashboard has two views: one for KPIs, category and revenue performance, and one for time-based trends (hour, day, month and quarter). Slicers let the viewer filter everything by quarter, category and size.

<img width="1563" height="830" alt="KPI and Product performance dashborad" src="https://github.com/user-attachments/assets/68bb3d54-bd68-4e64-ba44-854428df4967" />
<img width="1560" height="825" alt="Sales and Performance dashboard" src="https://github.com/user-attachments/assets/a7d6a5ce-3d13-4c38-a64f-39c4569e4be6" />

## ❓ Business Questions

1. How much revenue is the business generating, and from how many orders?
2. Which pizza categories and individual pizzas perform best?
3. When do customers order the most (hour, day of week, month, quarter)?
4. How evenly is demand spread across categories and sizes?
5. Where are the opportunities to grow sales?

## 📊 Key Metrics (KPIs)

| Metric | Value |
|---|---|
| Total Revenue | **$817,860** |
| Total Orders | **48,620** |
| Average Order Value | **$38.31** |
| Average Pizzas per Order | **2.3** |
| Total Pizzas Sold | **49,574** |
| Average Pizzas Sold per Day | **138** |

## 🔍 Key Insights

### 1. Revenue and category performance
- **Classic is the strongest category.** It leads on revenue (**$220,053**) and on revenue share (**26.91%**), and it also has the highest average price at **$35.95**.
- **Supreme ($208,197) and Chicken ($195,920)** follow. The gap between first and third is about **$24,000 (~11%)**, so the categories are competitive rather than one dominating.
- **Category mix is balanced.** Revenue shares are Classic 26.91%, Supreme 25.46%, Chicken 23.96% and Veggie 23.68%. No category is below 23%, which means the menu is not over-reliant on one type.
- **Veggie contributes the smallest share** of revenue even though it sells in similar volumes to the others.

### 2. Best-selling pizzas
- **The Barbecue Chicken Pizza (2,372)** and **The California Chicken Pizza (2,302)** are the top two pizza types and are well ahead of third place, **The Greek Pizza (1,406)**.
- Demand falls sharply after the top two: The Italian Vegetables Pizza (975) and The Brie Carre Pizza (480) sell far less, showing a long tail of lower performers.

### 3. When customers order
- **Peak hours:** orders spike at **12:00–13:00** (lunch), with a second smaller peak at **17:00–18:00** (evening). Activity is very low late at night and early morning.
- **Busiest day:** **Friday averages 165 orders per day**, the highest of the week. Thursday and Saturday follow at 144 each.
- **Slowest day:** **Sunday averages 116 orders**, about **30% below Friday**.
- **Seasonality:** **July is the best month (1,935 pizzas)** and **October the weakest (1,646)**, a gap of about **18%**. Sales are fairly steady across the rest of the year.
- **Quarters:** Q3 (5,437) and Q2 (5,425) lead; **Q4 is lowest (5,118)**, about 6% below Q3.

### 4. Order behaviour
- Customers buy **2.3 pizzas per order** and spend **$38.31 per order** on average, which indicates mostly group or family purchases rather than single-pizza orders.

## 💡 Recommendations
<img width="1525" height="837" alt="Insight and recommendation" src="https://github.com/user-attachments/assets/a3a5a0f2-71ba-4b5a-ac06-d2afd18604c6" />

### Revenue and menu
1. **Double down on Classic.** It is the top revenue and volume category with the highest price point. Feature it in combo deals and on the front of the menu.
2. **Promote the stars.** Barbecue Chicken and California Chicken are the best sellers. Use them as hero items in ads and bundles to attract new customers.
3. **Review the long-tail pizzas.** Items like The Brie Carre Pizza sell much less than the leaders. Consider repositioning, reducing the number of low performers to simplify kitchen operations, or testing a limited-time promotion before removing them.
4. **Give Veggie a lift.** It has the lowest revenue share. Try a "Veggie Day" offer, new premium veggie toppings, or bundle a Veggie pizza with a best seller.

### Timing and staffing
5. **Staff for the peaks.** Schedule more kitchen and delivery staff for **12:00–13:00** and **17:00–18:00**, and for **Fridays**, to reduce wait times.
6. **Run lunch offers.** Since lunch is the biggest peak, targeted office or lunch combos can increase volume even further.
7. **Fill the quiet periods.** Use off-peak discounts or "happy hour" pricing on **Sundays** and late-night hours to lift low-traffic times.

### Seasonality
8. **Prepare for peak season.** Stock up and increase staffing ahead of **July**, and plan a campaign for **Q4 / October**, when sales dip, such as loyalty rewards, seasonal pizzas or holiday bundles.

### Order value
9. **Grow average order value.** With 2.3 pizzas per order, there is room for upsells such as sides, drinks and desserts, or "buy 3, get a discount" bundles.

### Further analysis
10. **Dig deeper next.** Analyse performance by pizza **size** and by **ingredient**, calculate profit margins (not just revenue), and track customer repeat rates to guide pricing and promotions.

## 🧩 Dashboard Features

- **KPI cards** for revenue, orders, average order value, pizzas per order, total pizzas sold and daily average.
- **Interactive slicers** for **Quarter**, **Category** (Chicken, Classic, Supreme, Veggie) and **Size** (S, M, L, XL, XXL). They filter every chart at once.
- **Navigation buttons** to move between sheets.
- **Visuals included:**
  - Category-wise distribution
  - Top 5 pizza types
  - Top 3 pizza categories by revenue
  - Category percentage contribution (pie chart)
  - Revenue trend line with cumulative revenue
  - Quantity sold per pizza category
  - Peak ordering hour
  - Average number of orders per day
  - Quantity sold by month
  - Top 10 pizzas sold
  - Peak order day
  - % order placed contribution
  - Quarterly distribution (donut chart)

## 🗂️ Workbook Structure

| Sheet | Description |
|---|---|
| **Dataset** | The cleaned raw pizza sales data |
| **Dashboard** | KPI and category/revenue overview |
| **Trend Dashboard** | Time-based analysis (hour, day, month, quarter) |
| **Performance Metrics Pivot** | Pivot tables for the KPI calculations |
| **Product Performance Pivot** | Pivot tables for pizza and category performance |
| **Sales Trend Pivot** | Pivot tables for time-based trends |

## Tools and Techniques
<img width="1599" height="875" alt="DAX" src="https://github.com/user-attachments/assets/250e63c3-36f5-4698-9e81-d336f3295da0" />


- **Microsoft Excel**
- Pivot Tables & Pivot Charts
- Power Query
- Power Pivot for DAX
- Slicers for interactive filtering
- Data cleaning and preparation
- Dashboard design and visual formatting

## Functions
``` Excel
Cummularive Rev:=CALCULATE([Revenue Generated], FILTER(ALL(Main_table[order_date]), Main_table[order_date] <= MAX(Main_table[order_date])))
```
```
Avg Order Value:=DIVIDE([Revenue Generated], DISTINCTCOUNT(Main_table[order_id]))
```
```
Cat % of Total:=DIVIDE([Quantity sold], CALCULATE([Quantity sold],ALL(Main_table[category])))
```
```
Avg per day:=DIVIDE(SUM(Main_table[quantity]), DISTINCTCOUNT(Main_table[order_date]))
````

## 🚀 How to Use

1. Download the Excel file from this repository.
2. Open it in Microsoft Excel (desktop version recommended so slicers and navigation buttons work fully).
3. Use the **Quarter**, **Category** and **Size** slicers to filter the dashboard.
4. Use the buttons on the right-hand side to move between sheets.

## 📁 Repository Structure

```
├── Pizza_Sales_Analysis.xlsx    
├── images/
│   ├── dashboard-overview.png
│   └── dashboard-trends.png
└── README.md
```

## 👤 Author

**Nnamani Chimaobi Kenneth**
Data Analyst | Excel • Power Query • Power Pivot • Power BI • SQL

- GitHub: [Chidonkenny](https://github.com/Chidonkenny)
- LinkedIn: [Chimaobi Nnamani](https://www.linkedin.com/in/chimaobi-nnamani-353514280)

---

⭐ If you found this project useful, feel free to star the repository!

